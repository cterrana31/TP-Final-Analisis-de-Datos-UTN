# 📊 Análisis de Ventas Farmacéuticas (2025 - 2026)

**Trabajo Práctico Integrador** – *Herramientas Básicas para el Análisis de Datos*  
**Autora:** Carmen Terrana  
**Fecha de entrega:** 27/12/2026  

---

## 🎯 Objetivo

Realizar un **Análisis Exploratorio de Datos (EDA)** sobre los registros de ventas de una empresa farmacéutica (**agosto 2025 – julio 2026**) mediante **Python** (Google Colab: *Pandas, NumPy, Matplotlib, Seaborn y Plotly*) y un tablero interactivo en **Power BI**, para responder tres preguntas clave:
1. Evolución y desempeño por sucursal (y meses pico).
2. Comportamiento según cobertura (particular vs. obra social, coberturas y productos líderes).
3. Participación de socios y medios de pago predominantes según rubro y sucursal.

---

## 📂 Dataset

| Característica | Detalle |
| :--- | :--- |
| **Archivos Excel (enlaces)** | [DATASET CARMEN TERRANA.xlsx](https://drive.google.com/drive/folders/1gJSo5prN7Q5cQTQzidMCy38yt7sGWRce?usp=sharing)  |
| **Fuente** | Registros internos del entorno laboral |
| **Notebook** | [Ver Google Colab](https://colab.research.google.com/drive/14AE1sV33VQ-PXrJc94N6cw-0ZHzAW_uH#scrollTo=JVhwyDuKAIJA&printMode=true) |
| **Dimensiones** | `618.716` filas × `24` columnas originales → `618.716` filas × `14` columnas limpias |
| **Período analizado** | 1 de agosto de 2025 al 31 de julio de 2026 (12 meses) |

---

## ⚙️ Pasos Realizados

1. **Diagnóstico inicial:** Carga en Colab, revisión de `shape`, `info()`, `describe()`, nulos y duplicados; detección de valores negativos en `SALDO` (devoluciones).
2. **Limpieza y transformación:**
   * Trabajo sobre `df_copia`, estandarización y renombramiento de columnas (`SALDO` → `CANT. PRODUCTOS VENDIDOS`, `USUARIO` → `VENDEDOR`, `FECHA` → `FECHA VENTA`, `T.VENTA` → `PVP`, `RUBRO 2` → `RUBRO GENERAL`).
   * Eliminación de 11 columnas innecesarias para las preguntas de investigación.
   * Conversión de `PVP` a `float64` (conservando nulos para no sesgar unidades) y mantenimiento de duplicados por múltiples líneas en una misma operación.
   * Normalización de `OBRA SOCIAL` (`0` / `0.0` → `PARTICULAR`) y creación de `FORMA_PAGO_ESTANDAR` (unificación de 36 variantes en 18 categorías).
3. **EDA y visualización:** Gráficos de líneas, barras, dona interactiva (`Plotly`) y mapas de calor (*heatmaps*) de medios de pago en socios (`df_socios`), filtrados por `RUBRO GENERAL` y `SUCURSAL REAL`.
4. **Exportación y BI:** Exportación de `df_copia` a CSV con codificación `utf-8-sig` para alimentar el **Dashboard de Power BI** con KPIs, segmentadores y tablas cruzadas.

---

## 💡 Conclusiones

### Resumen General (Power BI)

| KPI / Indicador | Valor |
| :--- | :--- |
| **Unidades Netas** | `741 mil` |
| **Facturación Total** | `$12,65 mil M` |
| **Precio Promedio** | `$17,06 mil` |
| **Unidades Socios** | `125 mil` (`16,83%` vs. `83,17%` no socios) |
| **Medios de Pago Líderes** | Efectivo (`41,69%`), Visa Débito (`21,86%`), Billetera Digital / QR (`21,00%`) |

### Desempeño por Sucursal

| Sucursal | Unidades / Comportamiento | Observación Principal |
| :--- | :--- | :--- |
| **GLOBAL JBJ** | Volumen alto y estable (`342.363`) | Mejores meses: julio y enero de 2026 |
| **GLOBAL CENTRO** | Volumen alto (`324.517`) | Pico máximo en enero de 2026 (>30.000 u.) |
| **ENVIOS** | Constante: `5.000–6.500` u./mes (`74.178`) | Casi totalidad de pagos en efectivo (`99,88%`) |
| **BATITIENDA** | Marginal (`139` u.) | Sin registros desde septiembre de 2025 (cierre web) |

### Cobertura y Socios
* **Cobertura:** Mayor peso de **PARTICULAR** (`60,62%` en Colab) frente a **OBRA SOCIAL** (`39,38%`, liderada por **PAMI**). Lo particular se inclina a venta libre/agudos (*Omeprazol*, *Dove*, analgésicos) y obra social a crónicos/receta (*Vanator*, *Aspirina Prevent*).
* **Socios y pagos:** En el EDA de Colab los socios representan el `16,08%` (`185.994` unidades). Predominan **Efectivo** y **Visa Débito** (con **QR** en locales físicos), con mayor diversificación y promociones bancarias en **Global Centro** y **Global JBJ**, fuerte concentración en efectivo en **Envíos** y participación marginal en **Batitienda**.
```[cite: 1, 2, 3, 4, 5, 7, 8, 9, 10, 12, 13, 14, 15, 16, 17, 18, 20, 21, 22, 24, 25, 26, 27, 28, 29, 31, 33, 34, 35]

Solo acordate de cambiar `PEGA_AQUI_TU_ENLACE_EXCEL` por la URL real (y si querés eliminar el archivo vacío `DATA` de tu repo para que no quede suelto)[cite: 36].

