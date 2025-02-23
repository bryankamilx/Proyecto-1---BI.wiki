# Etapa 1 Pregrado ISIS-3301 – Inteligencia de Negocios

## Primer Proyecto Semestre: 2025-10

### Introducción
En esta primera etapa, los estudiantes asumen el rol de científicos de datos. La tarea principal es seguir un proceso replicable y de calidad para comprender los datos, prepararlos, construir un modelo analítico y evaluarlo tanto a nivel cuantitativo como cualitativo. 

El problema a resolver consiste en la detección de noticias falsas mediante el análisis de noticias recolectadas de múltiples fuentes en línea, enriquecidas con información de noticias falsas. El objetivo es identificar palabras clave dentro de estas noticias que permitan guiar a los usuarios en la toma de acciones para mitigar su propagación.

---

## Sección 1: Documentación del proceso de aprendizaje automático

Esta sección documenta el proceso de aprendizaje automático a través del Canvas de Machine Learning, basado en **OWNML MACHINE LEARNING CANVAS** y el marco **CRISP-ML(Q)**. El Canvas describe el tipo de aprendizaje, las fuentes de datos utilizadas, la conversión de resultados en decisiones procesables, el impacto de las decisiones, la ingeniería de características y otros aspectos clave.

![image](https://github.com/user-attachments/assets/e5e28ee0-e61f-4b72-8457-cce7c26087d0)

---

## Sección 2: Entendimiento y preparación de los datos

En esta sección se aborda el perfilamiento y análisis de calidad de los datos. Se identifican los problemas en la estructura de los datos, se aplican técnicas de limpieza y transformación, y se preparan los datos de acuerdo con el dominio y los algoritmos de Machine Learning seleccionados.

### **Actividades realizadas:**
- Exploración inicial de los datos (perfilamiento y análisis estadístico).
- Identificación y tratamiento de valores nulos y atípicos.
- Normalización y vectorización de texto.
- Creación de características adicionales para mejorar el modelo.

**Más información:** Ver el código en `proyecto_1.ipynb` y el documento en el repositorio disponibles en el siguiente [enlace](https://github.com/bryankamilx/Proyecto-1---BI).

---

## Sección 3: Modelado y evaluación

Se implementan y comparan al menos tres algoritmos de aprendizaje supervisado para la detección de noticias falsas. La evaluación del desempeño de cada modelo se realiza utilizando métricas clave como precisión, recall y F1-score.

### **Algoritmos explorados:**
1. **Naïve Bayes** - Modelo basado en probabilidades condicionales para clasificación de texto.
2. **Random Forest** - Modelo basado en árboles de decisión para mejorar la predicción.
3. **Transformers (BERT)** - Modelo de NLP basado en redes neuronales profundas.

### **Métricas utilizadas:**
- Precisión (Precision)
- Exhaustividad (Recall)
- Puntuación F1 (F1-score)
- Matriz de confusión

**Más información:** Código disponible en `proyecto_1.ipynb` y el documento en el repositorio disponibles en el siguiente [enlace](https://github.com/bryankamilx/Proyecto-1---BI).

---

## Sección 4: Resultados

### **Resumen de hallazgos:**
- Se identificaron patrones clave en las noticias falsas mediante técnicas de NLP.
- Se analizaron palabras relevantes que pueden indicar una noticia falsa.
- Se compararon modelos y se seleccionó el de mejor desempeño basado en F1-score.
- Se generó un archivo de salida con las predicciones del modelo final.

**Más información:** Ver `proyecto_1.ipynb`, el documento en el repositorio y el archivo de salida `fake_news_test_withlabels.csv`.

**Video explicativo:** Se encuentra disponible en el siguiente [enlace](https://www.youtube.com/watch?v=mw86DoznM7c),
 con un resumen del proyecto y sus hallazgos.

---

## Sección 5: Trabajo en equipo

### **Roles y tareas:**
- **Líder de proyecto:** Coordinación del grupo, gestión de entregables.
- **Líder de datos:** Manejo y preprocesamiento de datos.
- **Líder de analítica:** Validación y evaluación de modelos.

### **Reuniones clave:**
1. **Lanzamiento y planeación:** Definición de roles y metodología.
2. **Ideación:** Definición de enfoque empresarial y usuarios beneficiados.
3. **Seguimiento semanal:** Revisión de avances y solución de bloqueos.
4. **Cierre y evaluación:** Revisión final de resultados y mejoras futuras.

**Más información:** Documentación en el reporte disponible en el repositorio disponible en el siguiente [enlace](https://github.com/bryankamilx/Proyecto-1---BI).

---

## Conclusión
Este documento proporciona una guía detallada sobre la primera etapa del proyecto en *Inteligencia de Negocios*, enfocada en la detección de noticias falsas. Cada sección detalla las actividades realizadas, herramientas utilizadas y entregables generados.

**Recomendaciones para la siguiente etapa:**
- Explorar más técnicas de preprocesamiento de texto.
- Evaluar modelos adicionales con embeddings personalizados.
- Ajustar hiperparámetros para mejorar rendimiento en predicciones.

**Más información:** Documentación en el reporte disponible en el siguiente [enlace](https://github.com/bryankamilx/Proyecto-1---BI).