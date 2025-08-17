
# Predicción de Churn en Telecom X

## 📌 Descripción del Proyecto
Este proyecto aborda el problema de la **cancelación de clientes (churn)** en la empresa ficticia **Telecom X**.  
El objetivo principal es **identificar los factores que impulsan la fuga de clientes** y construir modelos predictivos robustos para anticipar qué clientes tienen mayor probabilidad de abandonar la empresa.  

## 🎯 Objetivos
- Analizar las características de los clientes y sus servicios contratados.  
- Construir un pipeline de machine learning para predecir la cancelación de clientes.  
- Evaluar diferentes modelos predictivos y seleccionar el más adecuado.  
- Proponer insights que permitan a la empresa tomar acciones preventivas de retención.  

## 🗂️ Datos
- **Registros:** 7,267 clientes  
- **Variables:** 21 columnas con información demográfica, servicios contratados, historial de pagos y estado de churn  
- **Variable objetivo:** `churn` (Yes/No)  

## ⚙️ Metodología
1. **Ingesta y limpieza de datos**  
   - Normalización de nombres de columnas.  
   - Tratamiento de valores faltantes.  
   - Conversión de variables categóricas y numéricas.  

2. **Análisis exploratorio**  
   - Clientes con contrato "Month-to-month" presentan mayor churn.  
   - Antigüedad menor a 12 meses incrementa 3 veces la probabilidad de churn.  
   - No contar con servicios adicionales (OnlineSecurity, TechSupport, DeviceProtection) aumenta el riesgo.  
   - El método de pago "Electronic check" tiene la tasa de churn más alta (~34%).  
   - Internet por "Fiber optic" presenta más churn que DSL.  

3. **Modelado**  
   - Modelos probados: Regresión Logística, Random Forest, XGBoost.  
   - Se usó validación cruzada y métricas de precisión, recall y AUC.  

## 📊 Resultados
- **Mejor modelo:** Random Forest  
- **Métricas principales:**  
  - Accuracy: ~80%  
  - Recall (para churn): ~72%  
  - AUC: ~0.85  

Estos resultados muestran una buena capacidad del modelo para detectar clientes con riesgo de cancelación.  

## ✅ Conclusiones
- Los factores más relevantes para el churn están relacionados con el **tipo de contrato, servicios adicionales y método de pago**.  
- La empresa debería enfocar estrategias de retención en:  
  - Clientes con contrato mensual.  
  - Clientes con pocos meses de antigüedad.  
  - Aquellos sin servicios adicionales de seguridad o soporte.  
  - Clientes que pagan con "Electronic check".  

Con este modelo, Telecom X puede **anticipar la fuga de clientes y diseñar campañas de retención más efectivas**, reduciendo la pérdida de ingresos.  
