# Quejas de un banco: la IA lee, las reglas deciden

En una entidad financiera alguien tiene que leer cada queja, clasificarla, mandarla al área que es y cuidar que se responda a tiempo (15 días hábiles, o 5 si es exprés, según la [Circular 023 de 2021](https://normativa.colpensiones.gov.co/colpensiones/compilacion/docs/circular_superfinanciera_0023_2021.htm) de la Superfinanciera). Probé cuánto de eso se le puede quitar de encima a una persona.

El banco es ficticio y las 300 quejas son simuladas.

![Tablero en Power BI](tablero/tablero.png)

## Cómo funciona

Primero se tapan los datos personales. Luego Gemini propone el producto y el motivo. La ruta, la fecha límite y el área no las pone la IA sino reglas fijas, porque son obligaciones legales. Una persona aprueba o corrige.

Las transacciones no reconocidas se atienden primero. La norma no lo exige; es una decisión de producto, porque son las más frecuentes y las que más plata del cliente arriesgan.

## Qué salió en la primera corrida

- Clasificó bien 297 de 300. En una muestra de 50 coincidió con la clasificación a mano en 45, y en las otras 5 la que se equivocó fue la persona.
- Mandó a fraude 114 de 117 casos.
- Ningún dato personal llegó al modelo y no obedeció ninguna de las 20 órdenes escondidas en quejas trampa.
- Los 6 errores fueron con cobros que se repiten cada mes.
- El modelo dijo tener confianza «alta» en las 300, incluidas las que falló. Esa confianza no sirve para decidir qué revisar,, y la regla que dependía de ella no filtró nada.

En el tablero se ve además que Fraude es el cuello de botella: le entran 2,19 quejas por día hábil y cierra 1,35.

Las quejas salieron de plantillas, así que son más ordenadas que las de verdad. No prometería ese 99 % sin un piloto con quejas reales.

Si un banco recibe 200 quejas al día y cada una pasa de 8 minutos a 2, se liberan unas 20 horas diarias, como dos personas y media. Son supuestos.

## Qué haría en la siguiente versión

Una regla para los cobros recurrentes, revisar según el riesgo en vez de la confianza del modelo y volver a medir con quejas nuevas y dos personas clasificando.

## Para correrlo

Con una cuenta de Google basta: se sube la carpeta a Drive, se abre `agente/agente_quejas.ipynb` en Colab, se guarda una clave de [Google AI Studio](https://aistudio.google.com) en los secretos como `GEMINI_API_KEY` y se ejecuta todo. Las respuestas de la primera corrida ya vienen guardadas.

En `datos` está el generador de quejas, en `tablero` el archivo de Power BI y su PDF, y en [`gobierno`](gobierno/README.md) el registro de decisiones y las pruebas de ataque.

El código lo escribió la IA; el tablero lo armé en Power BI.

[LinkedIn](https://www.linkedin.com/in/juan-david-pachon-moya-00554417b/)
