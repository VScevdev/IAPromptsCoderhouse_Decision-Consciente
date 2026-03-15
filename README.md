# Asistente Inteligente para Toma de Decisiones Conscientes
Autor: Valentín Scévola

Curso: Inteligencia Artificial: Generación de prompts

Proyecto: POC (Prueba de Concepto) - "Idea Alquímica"

## 1. Presentación del problema
En entornos de alta estimulación digital, profesionales como los traders y creativos suelen caer en respuestas automáticas debido al consumo de contenido rápido y la presión de resultados. Esto genera:

Sobreoperativa (Trading): Entrar al mercado por miedo a perderse algo (FOMO).

Bloqueo Creativo: Incapacidad de profundizar en ideas por fatiga cognitiva.

Sesgos Cognitivos: Decisiones basadas en emociones inmediatas en lugar de planes estructurados.

Este proyecto propone una "pausa tecnológica" mediada por IA para transformar impulsos en decisiones conscientes.

## 2. Desarrollo de la propuesta
La solución consiste en un asistente reflexivo implementado mediante la API de Google Gemini. El sistema no solo responde preguntas, sino que audita la intención del usuario antes de que este actúe.

**Modelo:** gemini-flash-lite-latest (Costo $0).

**Interfaz:** Jupyter Notebook para una ejecución interactiva y modular.

## 3. Técnicas de Fast Prompting Aplicadas
Para esta segunda entrega, se implementaron técnicas avanzadas para optimizar la calidad de la respuesta y el consumo de recursos:

**System Instructions (Instrucciones de Sistema):** Se definió el rol del "Asistente Alquímico" a nivel de configuración del modelo. Esto garantiza que la IA no pierda el enfoque profesional y reduce la necesidad de repetir contexto en cada consulta, ahorrando tokens.

**Chain of Thought (Cadena de Pensamiento):** Se instruyó al modelo para que desglose su razonamiento lógico antes de dar la recomendación final, obligando a una "reflexión profunda" de la IA que se transfiere al usuario.

**Few-Shot Prompting (implícito):** El prompt estructura la salida en tres ejes específicos (Sesgos, Razonamiento, Ancla Visual) para asegurar consistencia en todas las respuestas.

4. Metodología y Herramientas
**Seguridad:** Uso de archivos .env y .gitignore para proteger las credenciales de la API.

**Gestión de Dependencias:** Archivo requirements.txt para asegurar la reproducibilidad del entorno.

**Optimización de Costos:** Uso del modelo Flash Lite, optimizado para tareas de alta velocidad con costo $0 en el nivel gratuito de Google AI Studio.

## 5. Cómo ejecutar la POC
Clonar el repositorio.

Instalar dependencias: pip install -r requirements.txt.

Crear un archivo .env con tu GOOGLE_API_KEY.

Ejecutar el archivo entrega_2.ipynb en VS Code o Jupyter.

## 6. Pruebas de Concepto (Ejemplos)
**Input:** "Quiero comprar BTC ya porque está subiendo y no quiero quedar afuera."

**Respuesta esperada:** Análisis de FOMO + Sugerencia de espera + Metáfora visual de una ola rompiendo contra una roca.