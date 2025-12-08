## 🌆 Análisis del mercado inmobiliario en Madrid — Business Analytics Project

Este proyecto consiste en el análisis exploratorio del mercado inmobiliario en Madrid, utilizando datos reales de alojamientos turísticos. El objetivo es comprender el comportamiento del mercado, evaluar la relación entre precios, ubicación, capacidad del inmueble y otros atributos relevantes, para identificar oportunidades de inversión y patrones que permitan tomar decisiones inteligentes basadas en datos.

El flujo completo del análisis abarca desde la comprensión del negocio, construcción de un datamart analítico, preparación de datos y generación de insights accionables para el sector inmobiliario y alquiler turístico.

---

## 🎯Objetivo del Proyecto

Responder a la pregunta central:

¿Qué zonas, tipologías de alojamientos y características ofrecen mayor potencial de rentabilidad dentro del mercado inmobiliario en Madrid?

---

## 📑 Datos Utilizados

- |---------- Dataset / Archivo ----------| ---------- Tipo de Información ----------    | ---------- Descripción ----------|

- listings.csv -------> Datos completos de propiedades ofertadas -------> Precios, ubicación, capacidad, reviews, tipo de alojamiento
- listings-1.csv ------> Complemento / versión alternativa del dataset principal -------> Validación y coherencia de atributos
- neighbourhoods.csv -------> Información de barrios y zonas administrativas -------> Unión con propiedades para análisis territorial
- neighbourhoods.geojson -------> Geometrías para visualización geoespacial -------> Mapas interactivos y análisis geográfico

--- 

## 🧩 Metodología

Pipeline aplicado de forma end-to-end:
	
1. Data Understanding
   - Inspección del dataset, identificación de atributos clave y definición del contexto del negocio.
3. Limpieza y tratamiento de datos
   - Manejo de valores faltantes, estandarización de formatos y filtrado de campos irrelevantes.
5. Modelado & Datamart
   - Integración de listings + barrios para análisis eficiente y consultable.
7. Feature Engineering
   - Transformaciones como precio medio por zona, capacidad, ocupación estimada, ranking de distritos.
9. Análisis Exploratorio(EDA)
    - Visualización de correlaciones, distribución de precios, comparaciones entre barrios.
11. Insights accionables
    - Identificación de oportunidades de inversión y patrones de mercado.

---

## 🔎 KPIs del Negocio

- Precio medio por alojamiento (€)
- Precio por persona / capacidad
- Ranking de barrios por rentabilidad potencial
- Densidad de alojamientos por zona
- Relación precio vs valoración media
- Precio estimado por noche (turismo)

---

## 📸 Insights hallados

Ver el notebook de Análisis e Insights para un obtener todos los detalles de los insights encontrados. Algunos a mencionar son:

- Pueden existir inmuebles con un valor regular residual pero con alto valor en momentos puntuales por acontenicimientos deportivos o espectáculos.
- Existen ciertos barrios que apriori pueden maximizar la relación coste-ingresos y además podemos segmentarlo por el tipo calidad del inmueble en el que nos interes invertir.
- El número óptimo de huéspedes está en 3, ya el precio de los inmuebles para acomodar 3 es el mismo que para acomodar 1 o 2. A partir de 4 el piso necesita ser mayor y el precio de compra se incrementa bastante

--- 

## 🛠️ Herramientas usadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Folium
- GeoJSON
- Jupyter Notebook
