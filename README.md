# Predicción de Abandono de Clientes (Churn) - Interconnect 📡

## 📋 Descripción del Proyecto
Este es el proyecto final de mi certificación en Ciencia de Datos. El objetivo principal es desarrollar un modelo predictivo que identifique a los clientes con mayor probabilidad de cancelar sus servicios de telecomunicaciones en **Interconnect**.

La detección temprana del "churn" permite a la empresa implementar estrategias de retención proactivas, como ofrecer códigos promocionales u opciones de planes especializados, optimizando así la lealtad del cliente y los ingresos de la compañía.

---

### 📊 El Conjunto de Datos
El análisis se basó en múltiples fuentes de datos que incluyen:
* **Información del contrato:** Tipos de planes, métodos de pago e ingresos.
* **Datos demográficos:** Género, estado civil y si el cliente tiene dependientes.
* **Servicios de internet:** Tipo de conexión y servicios adicionales (seguridad, respaldo).
* **Servicios de telefonía:** Uso de múltiples líneas.

---

### 🛠️ Tecnologías y Librerías Utilizadas
* **Lenguaje:** Python 3.x
* **Análisis de Datos:** Pandas, NumPy
* **Visualización:** Seaborn, Matplotlib
* **Machine Learning:** Scikit-learn, XGBoost, CatBoost
* **Herramientas de Evaluación:** AUC-ROC, Accuracy, Matriz de Confusión

---

### ⚙️ Metodología (Flujo de Trabajo)
1. **Preprocesamiento de Datos:**
   * Conversión de tipos de datos (específicamente fechas con `format='mixed'`).
   * Manejo de valores ausentes y reemplazo de valores categóricos ('No' en `EndDate`).
   * Creación de nuevas características: **Duración del contrato** (en días).
2. **Análisis Exploratorio de Datos (EDA):**
   * Identificación de patrones en clientes que abandonan vs. los que permanecen.
   * Análisis de la influencia del tipo de contrato y el método de pago.
3. **Modelado:**
   * Entrenamiento de modelos de clasificación (**Random Forest**, **Regresión Logística**, **CatBoost**).
   * Balanceo de clases para mejorar la detección de la clase minoritaria (clientes que se van).
4. **Optimización:**
   * Ajuste de hiperparámetros mediante `GridSearchCV`.

---

### 🚀 Resultados Clave
* **Métrica Principal (AUC-ROC):** Se alcanzó un valor de **0.85**, superando el objetivo establecido por el negocio.
* **Hallazgo Principal:** Los clientes con contratos "Mes a mes" y conexiones de **Fibra Óptica** presentan la mayor tasa de abandono, sugiriendo la necesidad de revisar la calidad o el costo de estos servicios específicos.

---

### 📂 Estructura del Repositorio
* `interconnect_churn.ipynb`: Notebook principal con todo el proceso de análisis y modelado.
* `data/`: (Opcional) Carpeta con los archivos CSV utilizados.
* `requirements.txt`: Lista de librerías necesarias para replicar el entorno.

---

### 👤 Autor
**Miguel Navarro**
* [LinkedIn](https://www.linkedin.com/in/miguelnavarroromo/)

*"Transformando datos en estrategias de retención."*
