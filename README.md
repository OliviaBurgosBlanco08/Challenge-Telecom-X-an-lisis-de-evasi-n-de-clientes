 # Proyecto Telecom X – Análisis de Evasión de Clientes (Churn)

Este repositorio contiene un análisis exploratorio y tratamiento de datos para detectar patrones asociados a la evasión de clientes (churn) en Telecom X. El objetivo es comprender qué variables influyen en la cancelación del servicio y construir una base sólida para futuros modelos predictivos.

---

## 📁 Estructura del Proyecto

```
📦 TelecomX_Churn
│
├── TelecomX_Data.json                # Datos originales descargados desde la API (formato JSON)
├── notebook_analisis.ipynb           # Notebook principal con análisis, limpieza y visualización
├── TelecomX_datos_limpios_es.csv     # Versión limpia y renombrada en español (uso exploratorio/reporte)
├── TelecomX_modelo_escalado.csv      # Dataset totalmente numérico y estandarizado (listo para ML)
├── README.md                         # Archivo de documentación (este archivo)
```

---

## 🎯 Propósito del Proyecto

Este análisis busca responder a la pregunta:

> ¿Qué características tienen los clientes que se dan de baja y cómo podemos disminuir la evasión?

Para ello se realizó:
- Limpieza de datos
- Transformación de columnas anidadas
- Conversión de datos categóricos
- Análisis estadístico y visual
- Creación de métricas como *Cuentas Diarias*
- Insights accionables para el área de retención

---

## 📊 Ejemplos de Insights Obtenidos

✔ Los clientes que abandonan el servicio tienen, en promedio, la **mitad del tiempo de permanencia** en comparación con los clientes que se quedan.

✔ Los clientes con **contrato mensual (Month-to-month)** muestran una tasa mucho mayor de evasión que aquellos con contratos anuales.

✔ El **método de pago Electronic Check** tiene niveles significativamente más altos de churn.

✔ Variables numéricas como **Facturación Mensual** o **Cuentas Diarias** son más altas en clientes que cancelan, lo que puede indicar percepción de alto costo.

---

## 📉 Ejemplo de Visualización

```
# Distribución de Evasión
plt.figure(figsize=(5,4))
sns.countplot(x='Evasion', data=df_es)
plt.title('Clientes Evadidos vs No Evadidos')
```

---

## 🛠 Cómo ejecutar el proyecto

1. Clona este repositorio o descarga los archivos.
2. Abre el notebook `notebook_analisis.ipynb` con Jupyter Notebook o Google Colab.
3. Asegúrate de instalar las dependencias necesarias:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

4. Ejecuta las celdas del notebook en orden. Puedes modificar los gráficos o filtros según tus necesidades.
5. Los datasets procesados (`TelecomX_datos_limpios_es.csv` y `TelecomX_modelo_escalado.csv`) estarán disponibles en la misma carpeta al finalizar la ejecución del notebook.

---

## ✅ Próximos Pasos (Sugerido)

- Entrenar modelos predictivos de churn (Logistic Regression, RandomForest, XGBoost)
- Construir un dashboard con Power BI o Tableau
- Generar alertas de posibles clientes en riesgo

---

## 🙌 Contribución

Este proyecto fue desarrollado como desafío de análisis de datos de Telecom X para identificar patrones de retención de clientes. ¡Siéntete libre de contribuir o sugerir mejoras!

---

## © Autor

Realizado por: *Olivia Burgos*
Fecha: 2025
