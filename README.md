📊 Predicción de Notas Finales de Estudiantes

🔹 Descripción

Este proyecto utiliza Machine Learning para predecir las notas finales de estudiantes a partir de datos académicos y personales.
Incluye:

= Análisis Exploratorio de Datos (EDA): distribuciones, correlaciones y estadísticas.
= Preprocesamiento de datos: manejo de valores nulos, codificación de variables categóricas y escalado de variables numéricas.
= Modelado: regresión lineal para predicción de notas.
= Evaluación: métricas de rendimiento y visualización de predicciones vs valores reales.

📂 Dataset

Variables:

= Numéricas: horas_estudio_semanal, nota_anterior, tasa_asistencia, horas_sueno, edad, nivel_dificultad
= Categóricas: tiene_tutor, horario_estudio_preferido, estilo_aprendizaje

⚙️ Requisitos

= Python 3.11+
= Pandas, NumPy, Matplotlib, Seaborn, scikit-learn

Se recomienda crear un entorno virtual y un requirements.txt para instalar dependencias.

🗂 Estructura del Proyecto
ProyectoNotas/
│
├─ data/                 # Dataset (data.csv)
├─ notebooks/            # Notebooks exploratorios
├─ src/                  # Código fuente
│   ├─ preprocessing.py
│   ├─ model.py
│   └─ visualization.py
├─ main.py               # Script principal
└─ README.md             # Este archivo

🚀 Uso

= Instalar dependencias.
= Ejecutar script principal main.py.
= Revisar métricas de predicción y gráficos generados.

📊 Funcionalidades

= Visualización de distribuciones de variables numéricas.
= Mapas de correlación para análisis de relaciones.
= Preprocesamiento automático de datos.
= Entrenamiento de modelos y predicción de notas.
= Evaluación con métricas: RMSE y R².
= Gráficos comparativos de predicciones vs valores reales.

🔧 Contribuciones

Se aceptan contribuciones para:

= Mejorar preprocesamiento y limpieza de datos.
= Probar otros modelos de Machine Learning (Random Forest, XGBoost, etc.).
= Añadir visualizaciones avanzadas y dashboards interactivos
