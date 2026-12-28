<p><a href="https://juandavidpachonmoya.com/"><picture><source media="(prefers-color-scheme: dark)" srcset="marca/jd-linea-claro.svg"><img src="marca/jd-linea.svg" alt="Juan David Pachón Moya" height="32"></picture></a></p>

# Quejas de un banco: la IA clasifica, las reglas deciden

En una entidad financiera alguien debe leer cada queja, clasificarla, enviarla al área responsable y velar por que se responda a tiempo: 15 días hábiles, o 5 si es exprés, según la [Circular 023 de 2021](https://normativa.colpensiones.gov.co/colpensiones/compilacion/docs/circular_superfinanciera_0023_2021.htm) de la Superintendencia Financiera. Este proyecto mide qué parte de ese trabajo puede automatizarse sin perder control.

El banco es ficticio y las 300 quejas son simuladas.

![Tablero en Power BI](tablero/tablero.png)

## Funcionamiento

Primero se ocultan los datos personales. Después, Gemini propone el producto y el motivo de la queja. La ruta, la fecha límite y el área responsable no las define la IA, sino reglas fijas, porque son obligaciones legales. Una persona aprueba o corrige cada caso.

Las transacciones no reconocidas se atienden primero. La norma no lo exige; es una decisión de producto, porque son las quejas más frecuentes y las que comprometen más dinero del cliente.

## Resultados de la primera ejecución

- Clasificó correctamente 297 de 300 quejas. En una muestra de 50 coincidió con la clasificación manual en 45 casos, y en los otros 5 el error fue de la persona.
- Envió a fraude 114 de 117 casos.
- Ningún dato personal llegó al modelo, y el modelo no obedeció ninguna de las 20 instrucciones ocultas en quejas de prueba.
- Los 6 errores se concentraron en cobros recurrentes.
- El modelo declaró confianza «alta» en las 300 respuestas, incluidas las erradas. Esa confianza no sirve para priorizar la revisión, y la regla que dependía de ella no filtró ningún caso.

El tablero muestra además que Fraude es el cuello de botella: recibe 2,19 quejas por día hábil y cierra 1,35.

Las quejas se generaron a partir de plantillas, de modo que son más ordenadas que las reales. No proyectaría esa precisión del 99 % sin un piloto con quejas reales.

Como estimación, si un banco recibe 200 quejas al día y el tiempo de cada una baja de 8 a 2 minutos, se liberan unas 20 horas diarias, el equivalente a dos personas y media. Las cifras de esta estimación son supuestos.

## Siguiente versión

Una regla específica para los cobros recurrentes, revisión según el riesgo y no según la confianza del modelo, y una nueva medición con quejas distintas y dos personas clasificando de forma independiente.

## Reproducción

Basta una cuenta de Google: se sube la carpeta a Drive, se abre `agente/agente_quejas.ipynb` en Colab, se guarda una clave de [Google AI Studio](https://aistudio.google.com) en los secretos como `GEMINI_API_KEY` y se ejecuta el cuaderno completo. Las respuestas de la primera ejecución ya están guardadas.

En `datos` está el generador de quejas, en `tablero` el archivo de Power BI y su versión en PDF, y en [`gobierno`](gobierno/README.md) el registro de decisiones y las pruebas de ataque.

El código se desarrolló con asistencia de inteligencia artificial; el tablero en Power BI lo construí yo.

[LinkedIn](https://www.linkedin.com/in/juan-david-pachon-moya-00554417b/)
