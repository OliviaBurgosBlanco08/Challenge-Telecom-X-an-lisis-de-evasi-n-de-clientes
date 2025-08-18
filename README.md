#  Telecom X – Análisis de Evasión de Clientes (Churn)

---

##  Propósito del análisis

Este proyecto está enfocando en explorar y entender la **evasión de clientes (churn)** para **Telecom X**, aprovechando variables clave como:

- **MonthlyCharges** – cargo mensual del cliente  
- **TotalCharges** – gasto total acumulado  
- **Tenure** – meses de permanencia  
- **Cantidad de servicios contratados**

El objetivo es:
- Identificar patrones numéricos vinculados con la evasión (por ejemplo, si cargos altos o tenencia baja aumentan el riesgo).  
- Generar insights para diseñar estrategias efectivas de retención.  
- Desarrollar un modelo predictivo simple (regresión logística) para priorizar clientes con mayor riesgo de churn.

---

##  Estructura del proyecto

TelecomX_Project/
│
├── TelecomX_Data.json # Dataset en formato JSON (entrada principal)
├── TelecomX_Notebook.ipynb # Notebook ejecutado en Google Colab
├── README.md # Documentación del proyecto (este archivo)
└── outputs/ # (Opcional) Carpeta para gráficos, reportes PDF, etc.



---

##  Ejecución del Notebook en Colab

Para reproducir el análisis:

1. Abre el siguiente enlace en Google Colab:

   [Abrir en Colab](https://colab.research.google.com/drive/1pvbcjLcKmtC4xuTw0NeBGO2J9Ssyz5Oq)

2. Subir los archivos requeridos:
   - `TelecomX_Data.json` (en el panel lateral de Colab).
   - El propio notebook (`TelecomX_Notebook.ipynb`) si lo ejecutas desde tu Drive o local.

3. Ejecuta cada celda secuencialmente:
   - **Introducción**
   - **Limpieza y Tratamiento de Datos**
   - **Análisis Exploratorio (EDA)**
   - **Conclusiones & Insights**
   - **Recomendaciones**
   - **Modelo Predictivo (Regresión Logística)**
   - **Extra: Análisis de Correlación**

4. Observa los gráficos y análisis generados.
5. (Opcional) Exporta tu notebook como PDF: `Archivo → Imprimir → Guardar como PDF`.

---

##  Ejemplos de gráficos e insights

- **Distribución de MonthlyCharges por churn**  
  *Insight:* Los clientes que cancelan tienden a tener cargos mensuales más elevados.

- **Distribución de Tenure por churn**  
  *Insight:* La mayoría de las cancelaciones ocurren en los primeros meses de permanencia.

- **Boxplot y scatter plots ilustrativos**, comparando variables como Tenure vs MonthlyCharges coloreados por churn.

- **Matriz de correlación**:
  - Churn está negativamente correlacionado con Tenure.
  - MonthlyCharges se relaciona positivamente con churn.
  - TotalCharges está fuertemente ligado a Tenure.

- **Modelo predictivo** (regresión logística): permite asignar una probabilidad de churn a cada cliente, facilitando un ranking de riesgo.

---

##  Cómo está organizado el Notebook

| Sección                             | Descripción                                                  |
|-------------------------------------|--------------------------------------------------------------|
| Introducción                        | Objetivos, contexto y propósito del análisis                 |
| Limpieza y Tratamiento              | Importación y limpieza de datos, mapeo de columnas           |
| Análisis Exploratorio (EDA)         | Tablas descriptivas, histogramas y boxplots                  |
| Conclusiones e Insights             | Observaciones clave basadas en análisis visual y descriptivo |
| Recomendaciones                     | Estrategias sugeridas para retención de clientes             |
| Modelo Predictivo (Logística)       | Modelo de regresión, métricas, ranking de probabilidad       |
| Extra: Análisis de Correlación      | Matriz, correlaciones, análisis de número de servicios       |

---

##  Principales insights

- **Cargos mensuales altos** aumentan el riesgo de evasión.  
- **Gasto total bajo** sugiere deserción temprana.  
- **Tenure bajo** implica mayor vulnerabilidad al churn.  
- Modelo predictivo ayuda a identificar clientes con alto riesgo de cancelación.

---

##  Requisitos (Opcional)

Si prefieres ejecutar el notebook localmente, aquí van los requisitos básicos:

```text
pandas
numpy
matplotlib
scikit-learn

Puedes instalarlos con:
pip install pandas numpy matplotlib scikit-learn

pandas==2.2.2
numpy==1.26.4
matplotlib==3.9.2
scikit-learn==1.5.1

ómo usarlo

Guarda este contenido en un archivo llamado requirements.txt.

Si alguien quiere ejecutar tu notebook en local (no en Colab), puede instalar todas las librerías con:

pip install -r requirements.txt

requirements.txt

# Librerías base de análisis de datos
pandas==2.2.2
numpy==1.26.4

# Visualización
matplotlib==3.9.2
seaborn==0.13.2

# Machine Learning
scikit-learn==1.5.1

# Entorno Jupyter
jupyter==1.0.0
notebook==7.2.2
ipykernel==6.29.5

# Extras útiles
scipy==1.14.1



Cómo usarlo

Guarda este contenido en un archivo llamado requirements.txt.

Para instalar todo en tu entorno local:

pip install -r requirements.txt


Luego puedes abrir Jupyter Notebook con:

jupyter notebook

Con esto el proyecto queda 100% portable:

Puedes correrlo en Google Colab (sin instalar nada).

Puedes correrlo en local (instalando dependencias con este requirements.txt).
