# Análisis de viajes de Ecobici – Buenos Aires (2024)

## Descripción del proyecto

Este proyecto analiza los viajes realizados a través del sistema público de bicicletas compartidas Ecobici de la Ciudad Autónoma de Buenos Aires durante 2024.

El objetivo es explorar los patrones de uso del sistema, analizar el comportamiento de los recorridos y observar la distribución de la actividad según variables temporales, estaciones, características de los viajes y tipo de bicicleta.

## Herramientas utilizadas

- **Python:** exploración, limpieza y preparación de los datos.
- **Pandas y NumPy:** manipulación y análisis de datos.
- **Matplotlib y Seaborn:** visualización exploratoria.
- **Power BI:** construcción de un dashboard interactivo.

## Fuente de datos

Los datos fueron obtenidos del portal oficial de datos abiertos de la Ciudad de Buenos Aires:

[Datos abiertos de Buenos Aires – Bicicletas públicas](https://data.buenosaires.gob.ar/dataset/bicicletas-publicas)

El conjunto de datos contiene registros de viajes realizados durante 2024.

## Proceso de trabajo

1. Exploración inicial del conjunto de datos.
2. Análisis de calidad de los datos: valores faltantes, duplicados, inconsistencias y posibles valores atípicos.
3. Limpieza y preparación de los datos para el análisis.
4. Creación de variables derivadas para el análisis temporal y de duración.
5. Desarrollo de un dashboard interactivo en Power BI.

## Dashboard interactivo

El informe completo puede descargarse desde Google Drive:

[Descargar dashboard de Ecobici 2024 (.pbix)](https://drive.google.com/file/d/1CLrO0m0lv-IcylYzgjmXQM9CQP3MMawN/view?usp=drive_link)

**Requisito:** para abrir e interactuar con el informe es necesario tener instalado Power BI Desktop.

## Resumen dashboard

El informe de Power BI está organizado en cuatro páginas:

- **Resumen general:** indicadores principales y evolución temporal de los viajes.
- **Estaciones:** análisis de salidas, llegadas y balance de recorridos por estación.
- **Características de los recorridos:** análisis según modelo de bicicleta, género registrado y duración.
- **Patrones temporales:** distribución de los viajes por día de la semana y hora, y análisis de la duración promedio.

  ### Resumen general
![Resumen general](01-dashboard-resumen.png)

### Estaciones
![Estaciones](02-dashboard-estaciones.png)

### Características de los recorridos
![Características de los recorridos](03-dashboard-caracteristicas.png)

### Patrones temporales
![Patrones temporales](04-dashboard-temporal.png)

## Consideraciones metodológicas

Se eliminó un registro duplicado exacto. Los registros con duraciones iguales a cero, superiores a 24 horas o con inconsistencias entre las fechas y la duración registrada fueron identificados para su análisis, sin eliminarlos automáticamente del conjunto de datos.

Los valores faltantes y las posibles anomalías se conservaron cuando no existía fundamento suficiente para corregirlos o descartarlos.

## Estructura del repositorio

- 01_ecobici_data_exploration.ipynb : notebook de exploración y preparación de datos.
- 01-dashboard-resumen.png / 02-dashboard-estaciones.png / 03-dashboard-caracteristicas.png / 04-dashboard-temporal.png :
  capturas de pantalla del dashboard realizado en PowerBI
- `README.md`: documentación del proyecto.
