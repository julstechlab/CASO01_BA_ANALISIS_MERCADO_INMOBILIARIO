# 🏙️ Caso Business Analytics – Inversión en alquiler turístico en Madrid

Este proyecto desarrolla un caso completo de **Business Analytics / Data Analytics** para una empresa inmobiliaria interesada en **invertir en inmuebles en Madrid** para alquilarlos como **apartamentos turísticos** (modelo tipo Airbnb).

El objetivo es **identificar los perfiles de inmuebles y las zonas de Madrid que maximizan la rentabilidad del alquiler turístico**, combinando datos de Airbnb con información externa de precios de vivienda.

---

## 🎯 Objetivo de negocio

> **¿Qué tipología de inmuebles y en qué barrios/zonas de Madrid deberían focalizar las inversiones para maximizar la rentabilidad del alquiler turístico?**

### Palancas de rentabilidad

- **Precio de alquiler (por noche)**  
- **Ocupación (días alquilados al año)**  
- **Precio de compra del inmueble**

### KPIs principales

- **Precio por noche (Airbnb)**  
- **% de ocupación anual** (a partir de `availability_365`)  
- **Precio estimado del inmueble**, combinando:
  - metros cuadrados del inmueble  
  - **precio por m² por distrito**, obtenido de datos externos (Idealista)
 
---
## Librerías y tecnologías usadas en el proyecto

- Jupyter Notebook
- Python
- Numpy
- Pandas
- Matplotlib
- Seaborn
- Folium (mapas interactivos)
- SQLite
