# Regresión lineal simple: horas de estudio y nota final

Proyecto de Machine Learning donde predigo la nota final de un estudiante a partir de las horas de estudio semanales. Exploré y limpié un dataset de 5000 registros, armé un modelo de regresión lineal simple con scikit-learn, evalué qué tan bueno es el ajuste y lo usé para hacer una predicción puntual.

## Dataset

El archivo `dataset_regresion_lineal_s.csv` tiene 5000 registros con tres columnas.

| Columna | Descripción |
|---|---|
| `id` | Identificador del estudiante |
| `horas_estudio` | Horas de estudio semanales |
| `nota_final` | Nota final del estudiante (de 0 a 100) |

## Qué hice

1. **Exploración inicial.** Revisé la forma del dataset, los tipos de datos, las estadísticas descriptivas y los posibles problemas de calidad.
2. **Detección de problemas.** Encontré datos faltantes, notas imposibles y registros con 0 horas de estudio.
3. **Limpieza.** Eliminé los registros con valores nulos y las notas fuera del rango válido.
4. **Análisis exploratorio.** Calculé la correlación entre las horas de estudio y la nota final.
5. **Modelado.** Dividí los datos en entrenamiento (80%) y prueba (20%) y entrené una regresión lineal simple.
6. **Evaluación.** Medí el ajuste con R² y con el error cuadrático medio sobre los datos de prueba, y grafiqué la recta sobre la nube de puntos.
7. **Predicción.** Estimé la nota esperada para 11 horas de estudio semanales.

## Problemas encontrados en los datos

- **Datos faltantes.** Había 20 registros sin horas de estudio y 20 sin nota final.
- **Notas inválidas.** Encontré 82 notas mayores a 100, algo imposible en una escala de 0 a 100.
- **Horas en cero.** Había 4 registros con 0 horas de estudio. Decidí conservarlos porque sus notas son consistentes con un esfuerzo bajo, así que los traté como casos válidos.

Después de la limpieza el dataset quedó con **4879 registros**.

## Resultados

| Métrica | Valor |
|---|---|
| Correlación entre horas y nota | 0,817 |
| Ecuación de la recta | `nota = 2,42 · horas + 40,65` |
| R² en datos de prueba | 0,700 |
| Error cuadrático medio (MSE) | 87,40 |
| Nota predicha para 11 horas | 67,32 |

La pendiente indica que, en promedio, cada hora extra de estudio semanal suma unos 2,4 puntos a la nota final.

### Interpretación

El modelo explica cerca del 70% de la variabilidad de las notas, lo que me parece un buen ajuste para un modelo con una sola variable. Sirve para estimaciones generales del rendimiento, pero no para predecir con exactitud la nota de un estudiante en particular. El 30% restante se debe a otros factores que el modelo no tiene en cuenta, como la calidad del estudio, los conocimientos previos, la motivación y el contexto personal.

## Tecnologías

- Python
- Pandas
- Matplotlib
- scikit-learn
- Jupyter Notebook

## Cómo ejecutarlo

1. Cloná el repositorio.
2. Instalá las dependencias con `pip install pandas matplotlib scikit-learn jupyter`.
3. Dejá el archivo `dataset_regresion_lineal_s.csv` en la misma carpeta que el notebook.
4. Abrí `regresion_lineal_horas_estudios.ipynb` y ejecutá las celdas en orden.

## Estructura del proyecto

```
.
├── regresion_lineal_horas_estudios.ipynb
├── dataset_regresion_lineal_s.csv
└── README.md
```
