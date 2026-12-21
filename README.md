# Trabajo Final Integrador — Análisis de Ventas por Sucursal

* **Autor:** Cristian Lostes
* **Curso:** Curso de Herramientas básicas para el Análisis de Datos — Centro de e-Learning UTN.BA
* **Cohorte:** 2026

---

## Objetivo y Preguntas de Análisis

Desarrollar un flujo de análisis de datos *end-to-end* integrando **Python** (`pandas`, `matplotlib`, `seaborn`), **Power BI** y **GitHub** sobre un dataset transaccional de ventas minoristas por sucursal (año 2025).

* **Pregunta principal:** ¿Cómo evolucionaron las ventas mensuales por categoría, sucursal y canal de venta durante 2025, y qué productos concentran la mayor facturación?
* **Subpregunta (KPIs):** ¿Cuál es el volumen de facturación total, la cantidad de operaciones y las unidades vendidas una vez depurados los datos?

---

## Dataset y Limpieza de Datos (Python)

Se utilizó el dataset de transacciones [dataset_ventas_sucursales.csv](data/raw/dataset_ventas_sucursales.csv) (1.050 registros y 12 columnas). En el notebook [Data_set_cargado.ipynb](notebooks/Data_set_cargado.ipynb) se ejecutaron las siguientes etapas:

1. **Auditoría:** detección de 30 registros duplicados (`id_venta`), valores nulos en variables categóricas y numéricas, inconsistencias de mayúsculas/minúsculas y valores atípicos (*outliers*) mediante el método **IQR**.
2. **Estandarización y exportación:** normalización de fechas (`anio_mes`), limpieza de textos y generación del archivo listo para análisis en [dataset_ventas_sucursales_corregido.csv](data/processed/dataset_ventas_sucursales_corregido.csv).

---

## Exploración Visual e Insights (EDA)

En el notebook se construyeron 4 gráficos analíticos con Matplotlib y Seaborn:

* **Facturación por categoría:** *Herramientas* y *Construcción* concentran el mayor volumen de ingresos.
* **Evolución mensual:** se observan variaciones a lo largo de 2025 con picos marcados en determinados meses.
* **Top 8 productos:** un grupo reducido de productos de mayor ticket impulsa una proporción clave de la facturación.
* **Sucursal y canal de venta:** el canal *Salón* y *Venta Online* lideran la recaudación en la mayoría de las sucursales.

---

## Dashboard Interactivo (Power BI)

El tablero [Proyecto_UTN_PBi.pbix](dashboard/Proyecto_UTN_PBi.pbix) sintetiza el análisis con:

* **3 KPIs:** Facturación Total, Cantidad de Ventas y Unidades Vendidas.
* **4 visualizaciones:** Facturación por Categoría, Evolución Mensual, Facturación por Producto y Facturación por Sucursal y Canal.
* **Panel de filtros:** segmentadores interactivos por Sucursal, Canal de Venta y Categoría.

---

## Estructura del Repositorio

* [`/data/raw/`](data/raw/dataset_ventas_sucursales.csv) — Dataset original sin procesar.
* [`/data/processed/`](data/processed/dataset_ventas_sucursales_corregido.csv) — Dataset procesado para Power BI.
* [`/notebooks/`](notebooks/Data_set_cargado.ipynb) — Notebook de auditoría, limpieza y EDA en Python.
* [`/dashboard/`](dashboard/Proyecto_UTN_PBi.pbix) — Archivo de Power BI Desktop (`.pbix`).
* [`README.md`](README.md) — Documentación principal del proyecto.

---

## Referencias

* [Documentación oficial de pandas](https://pandas.pydata.org/docs/)
* [Matplotlib](https://matplotlib.org/stable/index.html) y [Seaborn](https://seaborn.pydata.org/)
* [Microsoft Power BI Documentation](https://learn.microsoft.com/es-es/power-bi/)
