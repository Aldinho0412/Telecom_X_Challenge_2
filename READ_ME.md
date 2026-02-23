# Telecom X — Parte 2: Predicción de Cancelación (Churn)

Este proyecto desarrolla un pipeline de Machine Learning para predecir la probabilidad de cancelación de clientes (churn) en Telecom X, incluyendo preprocesamiento, análisis exploratorio dirigido, entrenamiento de modelos y evaluación con métricas robustas para clases desbalanceadas.

---

## Objetivo
Construir modelos predictivos para anticipar qué clientes tienen mayor probabilidad de cancelar el servicio, con enfoque estratégico en maximizar la detección de churn (Recall de la clase 1).

---

## Dataset
- Archivo fuente: `TelecomX_Data.json`
- Muestra: `Muestra Datos televom X.csv` (solo referencia / ejemplo)

**Variable objetivo:**
- `Churn` (0 = No cancela, 1 = Cancela)

---

## Estructura del repositorio

Telecom_X_Challenge_2/
├─ Telecom_ChallengeX_Parte2.ipynb
├─ TelecomX_Data.json
├─ Muestra Datos televom X.csv
└─ README.md


---

## Proceso (resumen técnico)

### 1) Preprocesamiento
- Eliminación de columna irrelevante: `customerID`
- Conversión de `account.Charges.Total` a numérico y tratamiento de nulos
- Encoding:
  - `Churn`: No→0, Yes→1
  - Variables categóricas: One-Hot Encoding (`get_dummies` / `OneHotEncoder`)
- Split con estratificación para mantener proporción de clases:
  - Train/Test con distribución ~73.46% (0) y ~26.54% (1)

### 2) Análisis exploratorio dirigido
- Correlación numérica: `tenure` con `Churn` (negativa moderada)
- Insights clave:
  - Contrato **Month-to-month** presenta churn significativamente mayor
  - Clientes con **tenure bajo** cancelan más
  - `MonthlyCharges` más alto se asocia con mayor churn

### 3) Modelos entrenados
Se entrenaron y evaluaron 3 modelos:

1. **Regresión Logística** (con estandarización de variables numéricas)
2. **Random Forest**
3. **Decision Tree** (max_depth=5)

### 4) Métricas y criterio de selección
Métricas utilizadas:
- Accuracy
- Precision, Recall, F1-score
- Matriz de confusión
- ROC-AUC

**Criterio estratégico principal:** maximizar **Recall** de la clase churn (1).

Se ajustó el umbral de decisión (threshold) para Regresión Logística:

- Threshold operativo adoptado: **0.35**
- Esto incrementa el Recall de churn manteniendo precisión razonable.

---

## Resultado final
**Modelo seleccionado:** Regresión Logística con threshold = **0.35**  
Razones:
- Mejor Recall para clase churn
- Mejor ROC-AUC comparativo
- Alta interpretabilidad (coeficientes y odds ratios)

---

## Principales factores asociados al churn (modelo logístico)
Aumentan churn (ejemplos):
- InternetService = Fiber optic
- PaymentMethod = Electronic check
- PaperlessBilling = Yes

Reducen churn (ejemplos):
- Mayor `tenure`
- Contratos `One year` / `Two year`
- TechSupport = Yes
- OnlineSecurity = Yes

---

## Cómo ejecutar
1. Abrir `Telecom_ChallengeX_Parte2.ipynb` en Google Colab
2. Subir `TelecomX_Data.json` cuando el notebook lo solicite
3. Ejecutar celdas en orden

---

## Notas
- El dataset presenta desbalance moderado (~73/27). Se priorizó Recall (churn=1) por objetivo de negocio.
- El modelo puede ajustarse según costos operativos (falsos positivos vs falsos negativos) cambiando el threshold.