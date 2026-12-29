# Instructor IA — Evaluación automática de ejercicios de cirugía laparoscópica con Gemini

> **Caso de estudio.** El código es propiedad de un cliente y no es público. Este repositorio describe el problema, la arquitectura, las decisiones técnicas y cómo medí la calidad del sistema. Los fragmentos de código son simplificados y no corresponden al código de producción.

**Rol:** diseño, desarrollo, deploy y operación en producción (end to end).
**Stack:** Python · Flask · Gunicorn · Gemini (Vertex AI, `google-genai`) · Cloud Run · Cloud Tasks · Cloud Storage · Cloud Logging · Cloud Build · FFmpeg · Docker

---

## 1. El problema

Una plataforma de formación quirúrgica entrena a residentes y cirujanos en un **simulador laparoscópico**: dos pinzas que entran por aberturas laterales y una cámara fija que entra por el centro. Dentro del simulador se arman ejercicios de destreza, por ejemplo trasladar aros de un pilote a otro pasándolos de una pinza a la otra.

El entorno **no es siempre el mismo**:

- **Los ejercicios cambian:** pilotes y aros, agujas, hilos, entre otros.
- **El escenario cambia:** el fondo y los objetos varían entre un ejercicio y otro.
- **Hay distintos modelos y versiones de simuladores y entornos para un mismo ejercicio**, así que el mismo ejercicio puede verse distinto en cada video.

Cada intento se graba en video y alguien tiene que mirarlo para decir si el alumno **aprobó o no** y **por qué**:

- ¿Usó la pinza correcta en cada fase?
- ¿Respetó el orden de las fases y el estado final del ejercicio?
- ¿Los traspasos fueron aéreos?
- ¿Terminó dentro del tiempo?

Revisar videos a mano no escala y genera devoluciones inconsistentes entre evaluadores. El objetivo fue **evaluar cada intento automáticamente y devolver una devolución útil para el alumno en minutos**, con un sistema que tolere la variedad de entornos sin tener que reentrenar un modelo cada vez que cambia el simulador o se suma un ejercicio.

## 2. La solución

Un servicio que recibe el video de cada intento, lo analiza con un modelo multimodal (Gemini) siguiendo las reglas de cada ejercicio y devuelve a la plataforma un resultado estructurado:

```json
{
  "resultado": "desaprobado",
  "criterios": { "orden_pinzas_ok": true, "fases_ok": false, "tiempo_ok": true },
  "devolucion": "Completaste el ejercicio en 76 s, pero en la fase 2 ..."
}
```

### Arquitectura

![Arquitectura de Instructor IA](docs/arquitectura.svg)

1. **Ingreso.** La plataforma envía el video del intento y el tipo de ejercicio. La API valida el pedido, lo encola y responde enseguida: el análisis tarda minutos y no puede bloquear a la plataforma.
2. **Cola.** Cloud Tasks entrega cada intento al worker, con reintentos y un límite de análisis simultáneos.
3. **Análisis.** El worker descarga el video, lo normaliza con FFmpeg y lo envía a Gemini junto con las instrucciones del ejercicio. Gemini responde en JSON estructurado.
4. **Verificación (solo si hace falta).** Si la respuesta no es consistente, el worker pide otros análisis a un segundo modelo y decide por mayoría.
5. **Resultado.** El resultado y la devolución vuelven a la plataforma por webhook.

### ¿Cuándo se reprocesa un video?

Además del resultado, el modelo devuelve el detalle de lo que observó: cada movimiento con su pinza, origen, destino y tiempo, y el estado del ejercicio al inicio y al final. Con eso, el servicio aplica **chequeos de consistencia** propios de cada ejercicio. Un video se vuelve a analizar si pasa alguna de estas cosas:

- **La cantidad de movimientos no es la esperada.** Por ejemplo, en el traslado de aros tiene que haber 4 movimientos por fase.
- **Los orígenes y destinos no son coherentes** con lo que pide cada fase.
- **El estado final no coincide con los movimientos registrados.** Por ejemplo, la cantidad de aros en cada pilote.
- **El resultado contradice los criterios.** Por ejemplo, "aprobado" con un criterio en falso.
- **El primer análisis marca un error del alumno** (pinza equivocada, fases fuera de orden o un estado inicial incorrecto). Desaprobar por estos motivos tiene más impacto en el alumno, así que se confirma antes de devolverlo.

Cuando hace falta verificar, se corre un segundo análisis con **otro modelo**, que comete errores distintos. Si los dos coinciden, ese es el resultado; si no, se corre un tercero y gana la mayoría. Solo votan las respuestas que pasan los chequeos, y si en un criterio hay empate, se resuelve a favor del alumno.

## 3. Desafíos técnicos

### Un entorno que cambia hoy y va a seguir cambiando
El sistema tiene que funcionar con los simuladores, entornos y ejercicios que existen hoy, pero también con los que se sumen o cambien después: un formato nuevo de simulador, otro fondo, otros objetos. El requisito de fondo fue que el **mantenimiento sea mínimo**: que un cambio en el simulador no obligue a reentrenar un modelo.

A eso se sumó una limitación fuerte al inicio: **había muy pocos videos**. No alcanzaban para entrenar ni validar un modelo propio para cada variante. Hoy se está armando una base de videos más amplia, que va a servir para seguir mejorando el sistema.

La primera versión del proyecto usaba visión por computadora clásica (YOLO, Detectron2, pose estimation) para detectar las pinzas y sus puntos clave. Además de depender de datos anotados y de reentrenar ante cada cambio, necesitaba más tiempo de procesamiento y más recursos, y las reglas de evaluación quedaban fijas en el código. Evaluar un ejercicio tampoco es solo detectar objetos: hay que seguir una secuencia de fases, traspasos y estados.

Por eso pasé a un modelo multimodal, que recibe el video y las reglas del ejercicio en texto. Las reglas son dinámicas: sumar o adaptar un ejercicio es escribir instrucciones y casos de prueba, sin reentrenar nada. Lo aprendido con pose estimation no se perdió: las reglas geométricas para distinguir la pinza izquierda de la derecha hoy son parte de las instrucciones.

**Lo que cuesta:** cada análisis es más caro por video (unos 140.000 tokens) y la respuesta del modelo no es siempre la misma, por eso el sistema necesita controles de consistencia (ver el punto siguiente). La percepción fina, como una toma muy rápida con la pinza equivocada, sigue siendo un límite del modelo.

### El mismo video, respuestas distintas
Un modelo generativo no siempre responde igual. En las primeras pruebas, el mismo video daba resultados distintos en cada corrida y el modelo "completaba" el final del ejercicio con lo que esperaba ver.

Lo encaré en dos frentes:
- **En el prompt:** separé el conocimiento del ejercicio (escena, pinzas, criterios) del procedimiento, y le pedí al modelo que primero registre lo que ve, movimiento por movimiento, y recién después evalúe.
- **En el sistema:** el control de consistencia y la verificación descritos arriba. Una prueba mostró que repetir el análisis con el mismo modelo solo confirmaba el error, porque se equivocaba igual. Por eso la verificación usa otro modelo.

### Cambiar el prompt sin romper producción
Ajustar el comportamiento del sistema significa, casi siempre, cambiar un prompt. Para poder iterar sin riesgo:
- Las instrucciones de cada ejercicio están versionadas y se cargan en tiempo de ejecución, así que cambiarlas no requiere un nuevo deploy.
- Hay un entorno de pruebas con el mismo código, que permite probar otro modelo, otra configuración u otro prompt y ver el análisis completo del modelo.
- Ningún cambio pasa a producción sin medirlo antes contra un set de videos con resultado conocido (acierto y estabilidad).

### Tiempo y costo
Un análisis tarda entre 1 y 4 minutos y cada llamada al modelo tiene costo. Por eso el procesamiento es asíncrono con una cola que limita cuántos análisis corren a la vez, los servicios escalan a cero cuando no hay uso y la verificación solo se paga cuando la respuesta no es consistente. Cada intento queda registrado con su identificador, el modelo usado y los tokens consumidos, para poder auditar resultados y costos.

## 4. Cómo se mide

Un sistema que evalúa alumnos tiene que poder responder una pregunta: **¿cuánto se equivoca, y de qué manera?** Para eso armé un circuito de evaluación propio, separado de producción.

### El método
- **Ground truth revisado a mano:** cada video tiene el resultado real (aprobado o desaprobado) y el valor de cada criterio: orden de pinzas, fases y tiempo. Cuando el sistema falla, se vuelve a mirar el video antes de contar el error, porque a veces el que estaba mal era la etiqueta.
- **Set de validación separado:** los videos con los que se ajustó el prompt no se usan para medir, así la métrica no queda inflada por sobreajuste.
- **Mismo flujo que producción:** cada video pasa por el pipeline completo, con la verificación incluida.
- **Dos niveles de acierto:**
  - *Acierto del resultado:* si aprobado o desaprobado coincide con el real.
  - *Acierto completo:* si coinciden el resultado y el motivo. "Desaprobado por tiempo" y "desaprobado por pinzas" no son lo mismo para el alumno, porque la devolución es distinta.
- **Operación:** tokens, tiempo de procesamiento y porcentaje de intentos que necesitan verificación.

### Resultados (ejercicio de traslado de aros)

Primera medición sobre **13 videos** de tres simuladores distintos, con una corrida por video:

| Métrica | Resultado |
|---|---|
| Acierto del resultado | **92%** (12/13) |
| Acierto completo (resultado y motivo) | **85%** (11/13) |
| Falsos desaprobados | 0 |
| Falsos aprobados | 1 |
| Acierto por criterio | pinzas 100% · fases 82% · tiempo 91% |
| Intentos que necesitaron verificación | 62% |

### Qué aportó la verificación
Si el sistema usara solo el primer análisis, el acierto del resultado bajaría al **69%** (9/13), y 3 alumnos que hicieron bien el ejercicio habrían sido desaprobados. El segundo modelo corrigió esos casos. La verificación tiene un costo (más tokens y unos minutos más por intento), pero la medición muestra que lo justifica.

### Dónde falla
Los dos errores que quedan tienen el mismo patrón: **cuando el final del ejercicio se sale de lo esperado, el modelo lo completa con el final esperado**. En un caso, el alumno toma dos aros juntos, se le caen y el video termina, pero el modelo reporta los ocho movimientos completos y aprueba. En el otro, el último aro se lleva con una sola pinza y el modelo no registra ese movimiento.

Son errores coherentes: la respuesta es consistente en sí misma, así que los chequeos de consistencia no los detectan. Por eso el próximo paso es un chequeo independiente del estado final, basado en el último frame del video.

### Limitaciones de esta medición
- 13 videos con una corrida cada uno: es una primera medición, no un número definitivo. Falta ampliar el set y repetir corridas para medir la estabilidad.
- Algunos criterios no se pudieron etiquetar en todos los videos (por ejemplo, el tiempo en ejercicios incompletos), y esos casos no se cuentan en el acierto por criterio.
- La comparación con el enfoque anterior de visión por computadora clásica sobre los mismos videos está en preparación.
