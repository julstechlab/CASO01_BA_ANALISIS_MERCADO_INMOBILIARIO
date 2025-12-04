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

---

## 📂 Estructura del proyecto

```bash
├── 01_Diseño del proyecto.ipynb
├── 02_Analisis de ficheros y preparacion del caso.ipynb
├── 03_Creacion del datamart analitico.ipynb
├── 04_Preparacion de datos.ipynb
├── 05_Analisis e insights.ipynb
└── README.md

---
01_Diseño del proyecto.ipynb
	- Planteamiento del caso de negocio (empresa inmobiliaria, alquiler turístico en Madrid).
	- Definición de objetivo, palancas y KPIs.
	- Enfoque metodológico de Discovery y técnicas de Business Analysis.
	- Justificación de por qué el caso es extensible a otros escenarios basados en ubicación (tiendas, franquicias, etc.).
---
02_Analisis de ficheros y preparacion del caso.ipynb
	- Uso de datos reales de Airbnb (Inside Airbnb – Madrid).
	- Análisis de los ficheros disponibles (listings, etc.).
	- Selección de tablas relevantes:
	- listings.csv / listings.csv.gz como tabla principal.
	- Carga de datos a una base de datos relacional usando sqlalchemy (ej. SQLite) para simular un entorno empresarial.
	- Primer entendimiento de estructura y contenido de las tablas.
---
03_Creacion del datamart analitico.ipynb
	- Conexión a la base de datos con sqlalchemy.
	- Revisión estructural (dimensiones/medidas) con inspect.
	- Descarga de datos externos de Idealista (precio de vivienda por distrito) y creación del fichero precios_idealista.csv.
	- Limpieza de esta fuente externa:
	    - Quitar unidades de precio.
	    - Eliminar separadores de miles.
	    - Conversión a tipo numérico.
	- Integración de:
	    - Datos de Airbnb.
	    - Datos de precio por m² de vivienda.
	- Construcción del datamart analítico alineado con el objetivo de negocio.
---
04_Preparacion de datos.ipynb
	- Creación de variables de análisis (KPIs y features):
	    - Revisión y transformación de price (precio por noche).
	    - Transformación de availability_365 en % de ocupación.
	    - Cálculo de ingreso total anual estimado (precio × ocupación).
	     - Enriquecimiento con precio estimado del inmueble usando:
	        - metros cuadrados
	        - precio por m² del distrito (Idealista).
	- Reglas de imputación de calidad de datos:
	    - Asignación de número de habitaciones en función del número de camas (matriz camas ↔ habitaciones).
  - Generación de variables adicionales:
	    - Ejemplo: distancia a la Puerta del Sol como proxy de centralidad.
	- Preparación de un dataset listo para análisis y visualización.
---
05_Analisis e insights.ipynb
	- Análisis exploratorio orientado a negocio:
	    - Distribución de precios, rangos por distrito y barrio.
      - Rankings de distritos y barrios por precio medio de alquiler.
	    - Relación entre precio de compra y precio de alquiler.
	    - Efecto del número de habitaciones, camas y huéspedes admitidos.
	    - Efecto de la distancia a puntos de interés (Puerta del Sol).
	- Creación de mapas interactivos con Folium:
	    - Visualización de inmuebles en distritos específicos (ej. San Blas).
	    - Codificación por rango de precios mediante colores.
