# Análisis de viajes en taxi en Chicago — Zuber

Análisis de los viajes en taxi en Chicago para Zuber, una nueva empresa de viajes compartidos: empresas líderes, barrios con más viajes y efecto del clima en la duración de los viajes al aeropuerto. Proyecto del bootcamp de Data Science de TripleTen.

## Resultados principales

- **Flash Cab** lidera el mercado con 19,558 viajes el 15 y 16 de noviembre de 2017, cerca de 70% más que su competidor más cercano.
- Los barrios con más viajes promedio como destino son **Loop**, **River North**, **Streeterville** y **West Loop**; el aeropuerto **O'Hare** aparece en quinto lugar.
- Prueba de hipótesis: la duración promedio de los viajes del Loop al aeropuerto O'Hare **cambia los sábados lluviosos** (prueba t de Welch, p < 0.001).

## Problema de negocio

Zuber quiere entender los patrones de los viajes en taxi en Chicago para preparar su lanzamiento y saber si el clima afecta la duración de los viajes al aeropuerto.

## Datos

Resultados de consultas SQL sobre la base de datos de viajes de Chicago, combinados con datos del clima obtenidos mediante web scraping (ambos pasos se hicieron en la plataforma de TripleTen):

- `project_sql_result_01.csv`: viajes por empresa de taxis (64 empresas).
- `project_sql_result_04.csv`: promedio de viajes por barrio de destino (94 barrios).
- `project_sql_result_07.csv`: viajes del Loop a O'Hare en sábado, con la condición del clima y la duración.

## Metodología

1. **SQL y web scraping:** obtención de los datos del clima y consultas con JOIN, CASE y GROUP BY para agregar los viajes.
2. **Análisis en Python:** revisión de tipos y valores, y gráficos de barras con las 10 empresas y los 10 barrios con más viajes.
3. **Prueba de hipótesis:** H0 = la duración promedio de los viajes Loop → O'Hare es igual los sábados lluviosos y los no lluviosos. Prueba t para muestras independientes (Welch) con α = 0.05.

## Tecnologías

SQL · Python · pandas · Matplotlib · SciPy · Jupyter

## Contenido

- `sprint8empresastaxis.ipynb`: análisis en Python, gráficos y prueba de hipótesis.

**Autor:** David Sandoval Ulloa · [LinkedIn](https://www.linkedin.com/in/david-sandoval-u) · [Portafolio](https://app.notion.com/p/Portafolio-de-Ciencia-de-Datos-David-Sandoval-eb27fd1af3d04d18b05450c5eda5c534)
