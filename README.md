#📊 Telecom X – Predicción de Cancelación de Clientes
#📌 Descripción

Este proyecto forma parte del Challenge de Data Science de Alura LATAM y tiene como objetivo desarrollar modelos de Machine Learning capaces de predecir la cancelación de clientes (Churn) en Telecom X.

El proyecto continúa el análisis exploratorio realizado previamente y busca construir un pipeline de modelado que permita identificar clientes con alto riesgo de cancelación.

🎯 Objetivos

Preparar los datos para Machine Learning

Realizar codificación de variables categóricas

Analizar correlaciones entre variables

Entrenar modelos de clasificación

Evaluar el rendimiento de los modelos

Interpretar la importancia de las variables

🛠️ Tecnologías utilizadas

Python

Pandas

NumPy

Scikit-Learn

Matplotlib

Seaborn

Jupyter Notebook

📂 Estructura del proyecto
TelecomX-Churn-Prediction
│
├── TelecomX_tratado.csv
├── TelecomX_ML.ipynb
├── README.md
🤖 Modelos utilizados

Se entrenaron dos modelos de clasificación:

Regresión Logística

Modelo lineal utilizado como baseline.
Se aplicó normalización de datos para mejorar el desempeño.

Random Forest

Modelo basado en árboles de decisión que permite capturar relaciones no lineales entre las variables.

📊 Métricas de evaluación

Los modelos fueron evaluados utilizando:

Accuracy

Precision

Recall

F1 Score

Matriz de confusión

📈 Resultados

El modelo Random Forest obtuvo el mejor desempeño, logrando mayor precisión en la predicción de cancelación de clientes.

Las variables más relevantes fueron:

Tiempo de permanencia (tenure)

Tipo de contrato

Gasto mensual

Servicios adicionales contratados

💡 Conclusiones

El análisis muestra que los clientes con menor tiempo de permanencia y contratos mensuales presentan mayor riesgo de cancelación.

Esto sugiere que Telecom X debería implementar estrategias enfocadas en fidelización temprana y promoción de contratos a largo plazo.

👨‍💻 Autor

Andrés Ayala

Interesado en Data Science, Python y análisis de datos.
