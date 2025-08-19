# Telecom X: Análisis y Predicción de Churn de Clientes

## 1. Resumen del Proyecto

Este proyecto aborda el desafío de predecir la cancelación de clientes (churn) en la empresa de telecomunicaciones ficticia "Telecom X". El objetivo principal es analizar los datos de los clientes para identificar los factores clave que impulsan el churn y construir un modelo de Machine Learning que pueda predecir qué clientes tienen una alta probabilidad de abandonar la compañía. Finalmente, se proponen estrategias de retención basadas en los hallazgos del modelo para ayudar al negocio a reducir la pérdida de clientes de manera proactiva.

Este repositorio ha sido preparado para una evaluación técnica, demostrando un flujo de trabajo completo de ciencia de datos, desde la preparación de datos hasta la interpretación de resultados y la generación de valor de negocio.

## 2. Estructura del Repositorio

- `Challenge3_X_Parte2.ipynb`: Notebook de Jupyter que contiene todo el código del análisis, modelado y visualización.
- `df_telecom_final.csv`: El conjunto de datos limpio utilizado para el análisis.
- `instrucciones.md`: El documento original con las instrucciones y objetivos del desafío.
- `TelecomX_data_dict 1.md`: Diccionario de datos que describe cada una de las variables.
- `README.md`: Este archivo, que resume el proyecto.

## 3. Metodología Aplicada

El proyecto se desarrolló siguiendo un enfoque estructurado en cuatro fases principales:

### Fase 1: Preparación de Datos

- Se cargó el dataset `df_telecom_final.csv`, previamente limpiado.
- Se realizó una revisión de los tipos de datos y se prepararon las variables para el modelado, distinguiendo entre variables numéricas, categóricas y binarias.
- Se constató un desbalance de clases en la variable objetivo `Churn`, lo cual fue un factor clave para la elección de métricas y técnicas de modelado.

### Fase 2: Análisis Exploratorio de Datos (EDA)

El análisis se centró en encontrar relaciones entre las variables y la tasa de churn. Los hallazgos más importantes fueron:

- **Tipo de Contrato**: Los clientes con contratos `mes a mes` tienen una tasa de churn drásticamente superior a los de contratos anuales o de dos años.
- **Antigüedad (Tenure)**: Los clientes nuevos (baja antigüedad) son mucho más propensos a cancelar.
- **Servicio de Internet**: Los clientes con `Fibra Óptica` muestran una mayor tasa de churn, lo que podría indicar problemas de precio, calidad o competencia.
- **Método de Pago**: El pago con `cheque electrónico` está asociado a una mayor tasa de churn.

### Fase 3: Modelado Predictivo

Se evaluaron y compararon varios modelos de clasificación:

1.  **Dummy Classifier**: Usado como línea base para asegurar que los modelos aprendían patrones reales.
2.  **Regresión Logística**: Se optimizó usando `GridSearchCV` para maximizar el `recall`, logrando un 79% en la identificación de churners, aunque con una precisión moderada.
3.  **Random Forest**: Este modelo demostró un rendimiento más equilibrado. Aunque su recall fue menor (48%), su precisión fue superior (65%), lo que reduce el riesgo de contactar a clientes que no iban a cancelar. 

**Se seleccionó el Random Forest como el modelo final** por su robusto rendimiento general y, especialmente, por la interpretabilidad de sus `feature importances`.

### Fase 4: Interpretación y Conclusiones Estratégicas

El análisis de importancia de variables del modelo Random Forest reveló los siguientes **factores clave de churn**:

1.  **`Contract` (Tipo de Contrato)**: El predictor más fuerte. Los contratos a corto plazo son muy riesgosos.
2.  **`tenure` (Antigüedad)**: La lealtad se construye con el tiempo. Los clientes nuevos necesitan más atención.
3.  **`Charges_Total` (Cargos Totales)**: Indicador indirecto de la antigüedad y el valor del cliente.
4.  **`InternetService` (Tipo de Servicio de Internet)**: La fibra óptica es un punto de fricción.

Basado en esto, se recomiendan las siguientes **estrategias de negocio**:

- **Incentivar Contratos a Largo Plazo**: Ofrecer descuentos o beneficios a clientes con contrato mes a mes para que migren a planes anuales.
- **Fortalecer el Onboarding de Clientes Nuevos**: Crear un programa de seguimiento y apoyo durante los primeros meses para construir lealtad.
- **Optimizar la Oferta de Fibra Óptica**: Investigar la causa de la alta tasa de churn en este segmento (precio, calidad, competencia) y actuar en consecuencia.

## 4. Conceptos y Tecnologías Utilizadas

- **Lenguaje**: Python
- **Librerías Principales**:
    - `pandas` para la manipulación de datos.
    - `scikit-learn` para el preprocesamiento, modelado y evaluación (`Pipeline`, `ColumnTransformer`, `GridSearchCV`, `LogisticRegression`, `RandomForestClassifier`).
    - `matplotlib` y `seaborn` para la visualización de datos.
- **Conceptos Clave**: Clasificación binaria, desbalance de clases, pipelines de preprocesamiento, validación cruzada, optimización de hiperparámetros, feature importance, métricas de evaluación (Accuracy, Precision, Recall, F1-Score, Matriz de Confusión).

## 5. Cómo Ejecutar el Proyecto

1.  Clonar o descargar este repositorio.
2.  Asegurarse de tener un entorno de Python con las librerías mencionadas instaladas.
3.  Abrir y ejecutar el notebook `Challenge3_X_Parte2.ipynb` en un entorno como Jupyter Notebook, JupyterLab o Google Colab.


Autor: Bastian Araya Ch.