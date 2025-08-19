# CHALLENGE_3_TELECOMX_P2

Descripción del Proyecto
Este proyecto se centra en el análisis y la predicción de la cancelación de clientes (churn) para una empresa de telecomunicaciones (TelecomX). El objetivo principal es identificar los factores clave que influyen en la decisión de un cliente de cancelar su servicio y desarrollar modelos de machine learning capaces de predecir la probabilidad de que un cliente cancele.

El análisis incluye la exploración de datos, preprocesamiento, manejo del desbalanceo de clases, construcción y evaluación de varios modelos de clasificación, y la interpretación de los resultados para extraer insights accionables.

Contenido del Repositorio

notebook.ipynb: El cuaderno de Google Colab que contiene todo el código, análisis, visualizaciones y resultados del proyecto.
datos_procesados.csv: El archivo de datos utilizado en el análisis (asumiendo que este es el archivo de entrada).
README.md: Este archivo.
Objetivos
Cargar y explorar el conjunto de datos de clientes de TelecomX.
Limpiar y preprocesar los datos para prepararlos para el modelado.
Manejar el desbalanceo inherente en los datos de cancelación.
Entrenar y evaluar diferentes modelos de clasificación para predecir el churn.
Identificar las variables más relevantes que influyen en la cancelación.
Extraer conclusiones y proponer estrategias de retención basadas en los hallazgos.

Metodología

La metodología seguida en este proyecto incluye las siguientes etapas:
Carga y Exploración de Datos: Carga del archivo CSV y exploración inicial para entender la estructura de los datos y las variables disponibles.

Preprocesamiento de Datos:
Eliminación de columnas irrelevantes (como ID de cliente).
Transformación de variables categóricas a formato numérico utilizando One-Hot Encoding.
Codificación de la variable objetivo ('cancelado') utilizando Label Encoding.
Análisis de Desbalanceo de Clases: Verificación de la proporción de clientes que cancelan y no cancelan.
Balanceo de Clases (Opcional pero Recomendado): Exploración de técnicas como Oversampling (SMOTE) y Undersampling (NearMiss) para mitigar el impacto del desbalanceo en el entrenamiento del modelo.
División de Datos: Separación del conjunto de datos en conjuntos de entrenamiento, validación y prueba (por ejemplo, 80/20 o 70/15/15) utilizando estratificación.

Creación y Evaluación de Modelos:
Entrenamiento de al menos dos modelos de clasificación diferentes (ej: Regresión Logística, Random Forest, KNN).
Aplicación de normalización a los datos para modelos sensibles a la escala (Regresión Logística, KNN).
Evaluación de cada modelo en el conjunto de prueba utilizando métricas clave como Exactitud, Precisión, Recall, F1-score y Matriz de Confusión. Uso de validación cruzada para una evaluación más robusta.
Análisis de Importancia de Variables: Identificación de las variables más influyentes para predecir el churn utilizando métodos como la importancia de características de Random Forest o los coeficientes de Regresión Logística.
Conclusiones y Recomendaciones: Resumen de los hallazgos clave y propuesta de estrategias de retención basadas en el análisis.

Modelos Evaluados
Regresión Logística
Random Forest Classifier
K-Nearest Neighbors (KNN)
Pipelines con técnicas de balanceo (SMOTE, NearMiss)

Resultados Clave
Identificación de variables predictoras significativas (ej: mesesContrato, gastosTotales, tipoContrato, servicioInternet, metodoPago).
Comparación del rendimiento de los modelos en el conjunto de prueba, destacando las métricas relevantes para la detección de churn (Recall, F1-score).
Análisis de la efectividad de las técnicas de balanceo de clases.
(Nota: Los resultados específicos, métricas y visualizaciones detalladas se encuentran en el notebook notebook.ipynb)

Cómo Ejecutar el Código

Clona este repositorio en tu máquina local.
Abre el archivo notebook.ipynb en Google Colab o en tu entorno local con Jupyter Notebook/Lab.
Asegúrate de tener instaladas las librerías necesarias (pandas, numpy, scikit-learn, imbalanced-learn, seaborn, matplotlib, plotly). Puedes instalarlas usando pip:
