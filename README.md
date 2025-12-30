# 🎮 Análisis de Ventas de Videojuegos

## 📌 Descripción del Proyecto
Este proyecto tiene como objetivo analizar las ventas globales de videojuegos con el fin de identificar tendencias por **región**, **plataforma**, **género** y **publisher**, así como comprender el comportamiento del mercado a lo largo del tiempo.

El análisis busca responder preguntas clave de negocio que podrían ser útiles para áreas como **marketing**, **estrategia comercial** y **planeación de lanzamientos**.

---

## 🎯 Objetivos
- Analizar la evolución de las ventas de videojuegos a lo largo de los años.
- Identificar los videojuegos y publishers más exitosos.
- Comparar el desempeño de ventas por región (NA, EU, JP, Other).
- Determinar los géneros y plataformas más rentables.
- Extraer insights accionables a partir de los datos.

---

## 🧰 Herramientas Utilizadas
- **Python** (pandas, matplotlib) – Limpieza y análisis exploratorio
- **Looker Studio** – Dashboard interactivo
- **GitHub** – Control de versiones y documentación

---

## 📂 Dataset
- **Fuente:** Video Game Sales Dataset
- **Formato:** CSV
- **Registros:** +16,000 videojuegos
- **Periodo:** 1980 – 2016

### 📑 Diccionario de Datos
| Columna | Descripción |
|-------|------------|
| Rank | Ranking global por ventas |
| Name | Nombre del videojuego |
| Platform | Plataforma de lanzamiento |
| Year | Año de lanzamiento |
| Genre | Género del videojuego |
| Publisher | Empresa publicadora |
| NA_Sales | Ventas en Norteamérica (millones) |
| EU_Sales | Ventas en Europa (millones) |
| JP_Sales | Ventas en Japón (millones) |
| Other_Sales | Ventas en otras regiones (millones) |
| Global_Sales | Ventas globales totales (millones) |

---

## 🧹 Limpieza de Datos
- Conversión de columnas numéricas y fechas
- Tratamiento de valores nulos en `Year`
- Validación de ventas globales vs suma regional
- Revisión de duplicados

---

## 📊 Análisis Exploratorio (EDA)
Algunos análisis realizados:
- Ventas globales por año
- Top 10 videojuegos por ventas globales
- Ventas por género
- Ventas por plataforma
- Comparación de ventas por región
- Participación de mercado por publisher

---

## 📈 KPIs Principales
- Ventas Globales Totales
- Ventas por Región
- Ventas por Plataforma
- Ventas por Género
- Top Publishers por ingresos
- Crecimiento de ventas por año

---

## 📊 Dashboard
El dashboard incluye:
- KPIs generales
- Tendencia de ventas por año
- Ventas por región
- Top videojuegos y publishers
- Distribución por género y plataforma

🔗 **Link al dashboard en Looker Studio:**  
https://lookerstudio.google.com/reporting/08b89ab7-2d58-4e03-b85d-39b01e13ca5c

---

## 🧠 Insights Destacados
- Nintendo domina las ventas históricas a nivel global.
- Los géneros **Action** y **Sports** concentran la mayor cantidad de ventas.
- Norteamérica es el principal mercado, seguido por Europa.
- Las ventas alcanzaron su punto máximo entre 2006 y 2010.
- Algunas plataformas tienen alto impacto en ventas pese a tener pocos títulos.

---

## 🚀 Conclusiones
El análisis muestra cómo factores como la plataforma, el género y la región influyen significativamente en el desempeño comercial de un videojuego. Estos insights pueden ser utilizados para:
- Definir estrategias de lanzamiento
- Priorizar mercados regionales
- Optimizar portafolios de productos

---

## 📁 Estructura del Proyecto
📦 video-game-sales-analysis
┣ 📂 data
┣ 📂 notebooks
┣ 📂 sql
┣ 📂 dashboards
┣ 📂 docs
┗ 📄 README.md

---

## 👤 Autor
**Bryan Hernandez Solis**  
Data Analyst Jr  
| SQL | Looker Studio | Excel