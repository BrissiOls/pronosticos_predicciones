# 🤖 Modelado Predictivo y Estrategia de Retención de Clientes ($\text{Churn}$) - Model Fitness

## 🎯 Contexto del Proyecto

El objetivo principal fue desarrollar una estrategia de retención de clientes para la cadena de gimnasios **Model Fitness** para mitigar la **pérdida de clientes ($\text{Churn}$)**. La tarea se centró en tres áreas clave:

1.  Aprender a **predecir la probabilidad de $\text{Churn}$** para el próximo mes para cada cliente.
2.  Elaborar **retratos de usuarios típicos** (segmentación) para estrategias dirigidas.
3.  Analizar los **factores de mayor impacto** en la cancelación.

**Mi Responsabilidad:** Liderar el **Análisis Exploratorio de Datos ($\text{EDA}$)**, la construcción de modelos de **clasificación binaria** y la aplicación de algoritmos de **clustering** para la segmentación de la base de clientes.

## 🛠️ Herramientas y Técnicas Aplicadas

| Tecnología/Librería | Propósito |
| :--- | :--- |
| **Python** (`pandas`, `numpy`) | Preprocesamiento y normalización de los datos de características (variables demográficas, de uso y de contrato). |
| **Modelado Predictivo (scikit-learn)** | Implementación y entrenamiento de modelos de **Regresión Logística** y **Bosque Aleatorio** para la clasificación binaria de $\text{Churn}$. |
| **Clustering (K-Means)** | Aplicación de K-Means y **Análisis Jerárquico** (`dendrogram`, `linkage`) para identificar 5 clústeres de usuarios y sus perfiles de riesgo/lealtad. |
| **Métricas ML** | Evaluación de los modelos mediante **Exactitud**, **Precisión** y **Recall** para seleccionar el algoritmo óptimo (Bosque Aleatorio). |
| **EDA** (`seaborn`, `matplotlib`) | Análisis exploratorio de datos, matriz de correlación e histogramas de distribución de características por grupo. |

## 📊 Análisis y Resultados Clave

El proyecto proporcionó modelos y segmentación para la intervención proactiva:

* **Modelo Predictivo Superior:** El modelo de **Bosque Aleatorio** ofreció las mejores métricas de desempeño ($\text{Accuracy}$, $\text{Precision}$ y $\text{Recall}$) en la predicción del $\text{Churn}$, siendo el recomendado para su implementación.
* **Factores Clave de Riesgo:** El **análisis de correlación** y los valores medios por clúster confirmaron que la **frecuencia media de visitas en el mes actual** y el **tiempo restante hasta el fin del contrato** son los factores más influyentes en la predicción de la cancelación.
* **Segmentación Estratégica:** El *clustering* por K-Means identificó perfiles con claras diferencias en la tasa de $\text{Churn}$:
    * **Clúster Leal:** Usuarios con **mayor "Contract\_period"** (contratos a largo plazo) y la **menor tasa de $\text{Churn}$**.
    * **Clúster de Alto Valor:** Usuarios con alto **"Avg\_additional\_charges\_total"** (alto gasto en servicios adicionales, ej. entrenadores, suplementos).
    * **Clúster de Interacción:** Usuarios con mayor participación en **"Group\_visits"** y una tasa de $\text{Churn}$ inferior.

## ✅ Conclusiones y Recomendaciones Estratégicas

Las conclusiones se orientan a tres acciones específicas basadas en la segmentación de clientes:

1.  **Incentivar Contratos a Largo Plazo:** Se sugiere enfáticamente incentivar la suscripción de **contratos más largos** (6 meses o 1 año) mediante descuentos o promociones, dado que contratos más largos tienen una correlación directa con una menor tasa de $\text{Churn}$.
2.  **Monetización y Fidelización de Alto Valor:** Promocionar el *upselling* de **servicios *premium*** (entrenamientos personalizados, membresías $\text{VIP}$) al clúster de alto gasto para incrementar su $\text{LTV}$ (Valor de Vida del Cliente).
3.  **Fomentar la Comunidad y Visitas Grupales:** Crear competencias internas, retos o actividades sociales, ya que la **socialización** (**"Group\_visits"**) es un factor de retención clave para el clúster identificado.