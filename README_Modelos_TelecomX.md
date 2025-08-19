
# 🤖 Telecom X - Parte 2: Predicción de Evasión de Clientes (Churn)

Este repositorio contiene el desarrollo de la segunda parte del desafío de análisis de datos de **Telecom X**, donde el objetivo principal es la **creación de modelos predictivos** que permitan anticipar la cancelación de clientes (churn), utilizando algoritmos de *machine learning*.

---

## 🎯 Propósito del Análisis

Predecir si un cliente cancelará el servicio en función de variables relevantes como tipo de contrato, método de pago, soporte técnico, y características de uso del servicio.

---

## 🗂️ Estructura del Proyecto

```
telecom-x-churn-modelos/
│
├── datos_tratados.csv              # Dataset limpio y transformado desde la Parte 1
├── TelecomX_Modelos.ipynb          # Cuaderno principal con análisis y modelos
├── graficos/                       # Carpeta con visualizaciones del EDA y modelos
└── README.md                       # Este archivo
```

---

## 🧹 Preparación de los Datos

- **Variables categóricas:** fueron codificadas usando One-Hot Encoding y Label Encoding.
- **Variables numéricas:** fueron normalizadas para mejorar la performance de los modelos.
- **División del dataset:** se utilizó `train_test_split()` con un 80% de entrenamiento y 20% de prueba.
- **Eliminación de outliers:** se aplicaron filtros por percentiles en columnas de cargos mensuales y totales.

---

## 🧠 Modelos Aplicados

- Regresión Logística
- K-Nearest Neighbors
- Árbol de Decisión (DecisionTreeClassifier)
- Random Forest
- XGBoost (opcional)
- Validación cruzada (cross_val_score)

### 🎯 Métricas de evaluación

- Accuracy
- Matriz de Confusión
- F1-score
- ROC AUC

---

## 📊 Gráficos e Insights del EDA

- Comparaciones de churn por tipo de contrato, método de pago, servicios adicionales.
- Gráficos de correlación y distribución de churn por cargos mensuales y duración del servicio.
- Importancia de características (*feature importance*) de los modelos de árboles.

---

## ▶️ Cómo Ejecutar

1. Clonar este repositorio:
```bash
git clone https://github.com/tu_usuario/telecom-x-churn-modelos.git
cd telecom-x-churn-modelos
```

2. Instalar dependencias:
```bash
pip install pandas matplotlib seaborn scikit-learn xgboost
```

3. Ejecutar el notebook:
- Usar Jupyter Notebook o Google Colab
- Asegurarse de tener `datos_tratados.csv` en la misma carpeta

---

## 🧠 Referencias Recomendadas

- [Estadística en Python: Medidas y Frecuencias](https://app.aluracursos.com/course/estadistica-python-frecuencias-medidas)
- [Probabilidad y Muestreo](https://app.aluracursos.com/course/estadistica-python-probabilidad-muestreo)
- [Regresión Lineal y Validación](https://app.aluracursos.com/course/regresion-lineal-tecnicas-modelado)
- [Clasificación y Métricas](https://app.aluracursos.com/course/clasificacion-validacion-modelos-metricas-evaluacion)

---

## 🚀 Autor

Ricardo Miranda – Estudiante de Programación y Ciencia de Datos en Alura Latam
