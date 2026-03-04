# TelecomX_chellenge
Este proyecto analiza la evasión de clientes (Churn) en la empresa ficticia TelecomX utilizando técnicas de Análisis Exploratorio de Datos (EDA) con Python.

El objetivo principal es identificar patrones y factores que influyen en que los clientes cancelen su servicio, permitiendo a la empresa desarrollar estrategias de retención de clientes.

Este proyecto forma parte de un desafío de Ciencia de Datos, enfocado en la preparación, limpieza y análisis de datos.

🎯 Objetivos

Analizar el comportamiento de los clientes de TelecomX.

Identificar factores relacionados con la evasión de clientes.

Realizar limpieza y transformación de datos.

Generar visualizaciones para comprender los patrones del churn.

Preparar los datos para futuros modelos de Machine Learning.

🗂️ Estructura del Proyecto
TelecomX-Churn-Analysis
│
├── TelecomX_challenge.ipynb
├── data
│   └── telecomx_data.json
│
├── images
│   └── graficos_churn.png
│
└── README.md
🛠️ Tecnologías Utilizadas

El proyecto fue desarrollado utilizando Python y las siguientes librerías:

Pandas → Manipulación y análisis de datos

Matplotlib → Visualización de datos

Seaborn → Visualización estadística

Plotly → Visualizaciones interactivas

Jupyter Notebook / Google Colab → Desarrollo del análisis

📥 Obtención de los Datos

Los datos se encuentran en formato JSON y contienen información relacionada con:

Datos del cliente

Servicios contratados

Tipo de contrato

Facturación

Servicios de internet

Estado de cancelación (Churn)

Los datos fueron cargados utilizando:

import pandas as pd

df = pd.read_json("telecomx_data.json")
🧹 Limpieza y Preparación de Datos

Durante esta etapa se realizaron varias transformaciones:

Normalización del JSON

Se utilizó:

pd.json_normalize()

para convertir estructuras anidadas en columnas analizables.

Conversión de Variables Categóricas

Variables como:

Yes / No

Male / Female

fueron transformadas a valores numéricos para facilitar el análisis.

Ejemplo:

Valor	Conversión
Yes	1
No	0
Conversión de Tipos de Datos

Algunas columnas fueron convertidas a formato numérico:

pd.to_numeric()

Esto permitió manejar valores inválidos y datos faltantes.

📊 Análisis Exploratorio de Datos (EDA)

Se realizaron diferentes análisis para comprender los factores asociados al churn.

Distribución del Churn

Se analizó la proporción de clientes que:

permanecen en la empresa

cancelan el servicio

Churn por Género

Se evaluó si el género influye en la probabilidad de cancelar el servicio.

Churn por Tipo de Servicio de Internet

Se compararon los siguientes servicios:

DSL

Fiber Optic

No Internet Service

Churn por Tipo de Contrato

Tipos de contrato analizados:

Month-to-month

One year

Two year

Los clientes con contratos mensuales suelen presentar mayor tasa de abandono.

Análisis de Cargos

Se analizaron variables financieras como:

Monthly Charges

Total Charges

para entender su relación con el churn.

📈 Resultados y Conclusiones

El análisis exploratorio permitió identificar algunos factores importantes asociados al churn:

Los clientes con contratos mensuales presentan mayor riesgo de abandono.

Algunos servicios de internet tienen mayor tasa de churn.

Los cargos mensuales y totales pueden influir en la cancelación del servicio.

Las características del cliente también pueden influir en la retención.

Estos hallazgos pueden utilizarse para construir modelos predictivos que ayuden a anticipar la evasión de clientes.
