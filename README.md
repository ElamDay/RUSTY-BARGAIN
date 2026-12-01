# Predicción de precios de vehículos usados — Rusty Bargain

Proyecto de **Machine Learning (Sprint 15 de TripleTen)**. El objetivo es estimar el valor de mercado de automóviles usados y comparar algoritmos considerando **calidad predictiva, tiempo de entrenamiento y velocidad de predicción**.

**Estado académico:** aprobado.

## Datos

Se utiliza el conjunto `car_data.csv` de anuncios de vehículos usados, con **354,369 registros iniciales**. La variable objetivo es `Price`, expresada en euros.

- Fuente: [descargar `car_data.csv`](https://practicum-content.s3.us-west-1.amazonaws.com/datasets/car_data.csv)
- El conjunto de datos **no está incluido en este repositorio**.
- En el entorno de TripleTen el notebook lee `/datasets/car_data.csv`. Para ejecutarlo localmente, actualiza esa ruta a la ubicación donde descargues el CSV.

## Metodología

1. Exploración de valores ausentes, registros anómalos y duplicados.
2. Limpieza conservadora: exclusión de precios iguales a cero y marcado de años o potencias inverosímiles como faltantes.
3. División agrupada en entrenamiento (~60 %), validación (~20 %) y prueba (~20 %) para evitar compartir perfiles idénticos entre los conjuntos.
4. Entrenamiento y comparación de cuatro enfoques: regresión lineal, árbol de decisión, bosque aleatorio y **LightGBM**.
5. Ajuste de hiperparámetros con datos de validación, comparación de tiempos y evaluación final del modelo seleccionado.

## Resultados

| Modelo | RECM de validación (€) |
|---|---:|
| Regresión lineal | 2,720.79 |
| Árbol de decisión | 1,992.51 |
| Bosque aleatorio | 1,806.52 |
| **LightGBM** | **1,684.03** |

**LightGBM** fue el modelo seleccionado entre las configuraciones evaluadas. Entrenado finalmente con los conjuntos de entrenamiento y validación, obtuvo:

- **RECM en prueba:** 1,672.15 €
- **MAE en prueba:** 1,020.30 €
- **Vehículos en prueba:** 68,522

Los tiempos de entrenamiento y predicción se muestran en las salidas del notebook porque varían según el entorno de ejecución. LightGBM resultó más lento para predicciones por lotes que los otros modelos comparados.

## Archivos

- `rusty_bargain.ipynb`: análisis, preparación de datos, entrenamiento, evaluación y conclusiones.
- `requirements.txt`: bibliotecas principales utilizadas.
- `.gitignore`: exclusión de datos, archivos temporales y entornos locales.

## Cómo ejecutar

1. Descarga el conjunto de datos desde la fuente indicada.
2. Instala las dependencias de `requirements.txt` en un entorno de Python compatible.
3. Coloca los datos en `/datasets/car_data.csv` o modifica **una línea** del notebook para usar la ruta local:
   ```python
   df = pd.read_csv('car_data.csv')
   ```
4. Abre `rusty_bargain.ipynb` con Jupyter y ejecuta las celdas en orden.

## Limitaciones

Se excluyeron los anuncios cuyo precio era cero. Se conservaron duplicados exactos y se marcaron ciertos valores fuera de rango como desconocidos. La división evita perfiles de características idénticos en conjuntos diferentes, pero no demuestra que correspondan a vehículos físicos distintos. El modelo no se validó con datos externos ni con anuncios posteriores al conjunto original.

La exploración utilizó la mediana de precios de los tres conjuntos como comprobación descriptiva; la selección de modelos e hiperparámetros no utilizó las métricas predictivas del conjunto de prueba.
