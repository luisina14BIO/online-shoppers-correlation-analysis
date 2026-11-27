# Online Shoppers Correlation Analysis

## Descripción del proyecto

Proyecto de análisis exploratorio y estadístico orientado a estudiar las relaciones entre variables asociadas al comportamiento de los consumidores en tiendas online.

Se utilizan los coeficientes de correlación de **Pearson, Spearman y Kendall** para identificar asociaciones entre variables, comparar sus resultados y evaluar qué método resulta más apropiado según la distribución y naturaleza de los datos.

El análisis se desarrolla en Python mediante Jupyter Notebook.

## Pregunta de negocio

¿Qué comportamientos de navegación están asociados con un mayor nivel de interacción de los consumidores dentro de una tienda online?

El análisis busca identificar patrones relacionados con la cantidad de páginas visitadas, el tiempo de navegación y las tasas de rebote y salida, que puedan aportar información sobre el comportamiento de los usuarios.

## Dataset

Se utiliza el dataset **Online Shoppers Purchasing Intention**, disponible en UCI Machine Learning Repository.

- Registros originales: 12.330 sesiones de navegación.
- Variables: 18.
- Valores faltantes: 0.
- Registros duplicados exactos detectados: 125.
- Registros después de eliminar duplicados: 12.205.

Cada registro representa una sesión de navegación e incluye información sobre las páginas visitadas, el tiempo dedicado a cada categoría, las tasas de rebote y salida, el tipo de visitante y si la sesión terminó en una compra.

**Fuente:** [UCI Machine Learning Repository – Online Shoppers Purchasing Intention Dataset](https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset)

El archivo CSV debe descargarse desde la fuente original y colocarse en `data/raw/`.

## Estructura del proyecto

```text
online-shoppers-correlation-analysis/
│
├── data/
│   └── raw/
│       └── online_shoppers_intention.csv
│
├── notebooks/
│   └── analisis_correlacion_consumidor.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Metodología

El análisis se desarrolla en las siguientes etapas:

1. **Preparación del entorno:** importación de librerías y carga del dataset.
2. **Exploración inicial:** revisión de dimensiones, tipos de datos, valores faltantes y registros duplicados.
3. **Análisis de distribuciones:** exploración visual de las variables cuantitativas mediante histogramas.
4. **Detección de outliers:** aplicación del método del rango intercuartílico (IQR).
5. **Análisis de correlación:** cálculo y comparación de Pearson, Spearman y Kendall.
6. **Visualización:** diagramas de dispersión y mapas de calor (heatmaps).
7. **Conclusiones:** interpretación estadística de los resultados y selección del método más adecuado.

### Métodos de correlación

- **Pearson:** mide la intensidad y dirección de las relaciones lineales.
- **Spearman:** mide asociaciones monotónicas mediante rangos.
- **Kendall:** evalúa la concordancia entre pares de observaciones.

### Variables analizadas

Se seleccionaron tres pares de variables para comparar los métodos:

| Variables | Relación investigada |
|---|---|
| ProductRelated / ProductRelated_Duration | Cantidad de páginas de productos visitadas y tiempo dedicado. |
| BounceRates / ExitRates | Asociación entre las tasas de rebote y salida. |
| Administrative / Administrative_Duration | Cantidad de páginas administrativas visitadas y tiempo dedicado. |

## Principales resultados

Los resultados obtenidos muestran asociaciones positivas en los tres pares analizados.

| Relación | Pearson | Spearman | Kendall |
|---|---:|---:|---:|
| ProductRelated / ProductRelated_Duration | 0.8603 | 0.8792 | 0.7143 |
| BounceRates / ExitRates | 0.9021 | 0.5894 | 0.4816 |
| Administrative / Administrative_Duration | 0.6005 | 0.9393 | 0.8230 |

Entre los principales hallazgos se destacan:

- La relación entre las páginas de productos visitadas y su duración presenta una asociación positiva fuerte según los tres métodos.
- La relación entre las tasas de rebote y salida muestra diferencias importantes entre Pearson y los métodos basados en rangos.
- La cantidad de páginas administrativas y su duración presentan una asociación monotónica muy fuerte, identificada especialmente por Spearman y Kendall.

Debido a las distribuciones asimétricas, la presencia de valores extremos potenciales y la naturaleza de las variables, Spearman se considera el método más apropiado como medida principal para este análisis.

Kendall se utiliza como medida complementaria, mientras que Pearson permite evaluar específicamente las asociaciones lineales.

## Visualizaciones

El notebook incluye:

- Histogramas para explorar las distribuciones de las variables.
- Diagramas de dispersión para visualizar las relaciones seleccionadas.
- Heatmaps para comparar las matrices de correlación de Pearson, Spearman y Kendall.

## Instalación y ejecución

### 1. Clonar el repositorio

```bash
git clone https://github.com/luisina14BIO/online-shoppers-correlation-analysis.git
```

### 2. Ingresar a la carpeta

```bash
cd online-shoppers-correlation-analysis
```

### 3. Crear un entorno virtual (opcional)

```bash
python -m venv venv
```

Activar el entorno en Windows:

```bash
venv\Scripts\activate
```

### 4. Instalar las dependencias

```bash
pip install -r requirements.txt
```

### 5. Descargar el dataset

Descargar el archivo desde UCI Machine Learning Repository y guardarlo en:

```text
data/raw/online_shoppers_intention.csv
```

### 6. Ejecutar el notebook

Iniciar JupyterLab:

```bash
jupyter lab
```

Abrir:

```text
notebooks/analisis_correlacion_consumidor.ipynb
```

Ejecutar las celdas en orden.

## Herramientas utilizadas

- Python
- Pandas
- NumPy
- SciPy
- Matplotlib
- Seaborn
- JupyterLab

## Consideraciones finales

El análisis de correlación permite identificar asociaciones estadísticas entre variables, pero no demuestra relaciones de causalidad.

Los resultados deben interpretarse considerando la distribución de los datos, la naturaleza de las variables y las limitaciones propias del conjunto de datos.

---

**Proyecto desarrollado con fines educativos y de práctica en análisis estadístico y Data Science.**
