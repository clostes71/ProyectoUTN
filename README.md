# 🧹 Limpieza de Datos y Eliminación de Outliers

Proyecto desarrollado para la **Universidad Tecnológica Nacional (UTN)** enfocado en el preprocesamiento de datos, tratamiento de valores atípicos (*outliers*) y preparación de un dataset para análisis posteriores, implementado en **Google Colab**.

---

## 📋 Descripción del Proyecto

En todo flujo de trabajo de Ciencia de Datos, la calidad de los datos de entrada determina la confiabilidad de los resultados. Este proyecto aborda las etapas críticas de limpieza de un conjunto de datos crudo, identificando inconsistencias, valores faltantes, duplicados y registros atípicos que puedan sesgar modelos estadísticos o visualizaciones.

## 🎯 Objetivos

* Explorar la estructura, tipos de datos y distribución inicial del dataset.
* Detectar y tratar valores nulos (`NaN`) y registros duplicados.
* Identificar y eliminar *outliers* mediante métodos estadísticos y visuales.
* Generar un dataset limpio y exportable, listo para etapas de modelado o visualización.

---

## 🛠️ Tecnologías y Librerías

* **Entorno:** Google Colaboratory (Jupyter Notebook en la nube)
* **Lenguaje:** Python 3.x
* **Librerías principales:**
  * `pandas` — Manipulación y análisis de estructuras de datos.
  * `numpy` — Operaciones numéricas y manejo de arreglos.
  * `matplotlib` / `seaborn` — Visualización de distribuciones (Boxplots, histogramas).
  * `scipy` *(opcional)* — Cálculo de puntajes Z (*Z-Score*).

---

## ⚙️ Metodología Aplicada

1. **Carga e Inspección Inicial (EDA):**
   * Lectura del archivo fuente (`.csv` / `.xlsx`).
   * Revisión de dimensiones, tipos de columnas (`info()`) y estadísticas descriptivas (`describe()`).
2. **Limpieza General:**
   * Estandarización de nombres de columnas y formatos (fechas, texto, tipos numéricos).
   * Eliminación de filas duplicadas.
   * Imputación o eliminación de valores faltantes según el criterio definido para cada variable.
3. **Detección y Eliminación de Outliers:**
   * Análisis visual mediante diagramas de caja (*Boxplots*) e histogramas.
   * Aplicación de filtrado estadístico (por ejemplo, **Rango Intercuartílico - IQR** o **Z-Score**).
   * Comparación de métricas y gráficos antes y después del filtrado.
4. **Exportación:**
   * Guardado del dataset procesado en formato `.csv` limpio.

---

## 🚀 Cómo Ejecutar el Proyecto

1. Descargá el archivo `.ipynb` de este repositorio (o abrí el enlace directo a Colab).
2. Ingresá a [Google Colab](https://colab.research.google.com/) y subí el notebook.
3. Cargá el archivo del dataset en el entorno de ejecución (o montá tu Google Drive si el código lo requiere).
4. Ejecutá todas las celdas en orden desde el menú: `Entorno de ejecución > Ejecutar todas` (`Ctrl + F9`).

---

## 📊 Dashboard en Power BI (`Proyecto_UTN_PBi.pbix`)

El dashboard interactivo fue construido en **Power BI Desktop** utilizando el dataset procesado (`dataset_ventas_sucursales_corregido.csv`) e incluye:

* **KPIs principales (Tarjetas):**
  * Facturación Total
  * Cantidad de Ventas
  * Unidades Vendidas
* **Visualizaciones:**
  1. Facturación Total por Categoría (barras horizontales)
  2. Evolución Mensual de la Facturación (líneas por `anio_mes`)
  3. Facturación por Producto (barras horizontales)
  4. Facturación por Sucursal y Canal de Venta (columnas agrupadas)
* **Panel de Filtros (Segmentadores):** Sucursal, Canal de Venta y Categoría.

---

## 📁 Estructura del Repositorio

* `Copia de Data_set_cargado.ipynb` — Notebook de Google Colab con auditoría, limpieza y exploración visual.
* `dataset_ventas_sucursales.csv` — Dataset original.
* `dataset_ventas_sucursales_corregido.csv` — Dataset procesado para Power BI.
* `Proyecto_UTN_PBi.pbix` — Dashboard interactivo de Power BI.
* `README.md` — Documentación del proyecto.

---

## 📊 Resultados

* **Registros iniciales:** `[Completar cantidad]`
* **Registros eliminados (nulos/duplicados/outliers):** `[Completar cantidad]`
* **Registros finales:** `[Completar cantidad]`

---

## 👥 Información Académica

* **Institución:** Universidad Tecnológica Nacional (UTN) — Facultad Regional `[Completar Regional, ej. FRBA / FRC / FRRo]`
* **Materia:** `[Nombre de la materia]`
* **Comisión / Curso:** `[Número de comisión]`
* **Docente(s):** `[Nombre del docente]`
* **Integrantes:**
  * `[Tu Nombre y Apellido]` — Legajo: `[Tu Legajo]`
  * `[Nombre de compañero/a]` *(si corresponde)*