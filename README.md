# Pronóstico de lesiones pretumorales a partir de expresión génica

Clasificación binaria con 500 pacientes y 200 genes: predecir si una lesión pretumoral vuelve a presentar
hiperplasia. Es el Trabajo Práctico I de Aprendizaje Automático (FCEN, UBA, 2026), hecho en grupo.

Informe completo: [`11_informe.pdf`](11_informe.pdf) · Código: [`11_notebook.ipynb`](11_notebook.ipynb)

## Resultados

Las clases están desbalanceadas (71,8 % negativas). Un clasificador que siempre predice la clase mayoritaria ya tiene
0,72 de accuracy, así que los modelos se compararon por **AUC-ROC** en validación cruzada estratificada de 5 folds.

| Modelo | Mejor configuración | AUC-ROC (CV) |
|---|---|---|
| LDA | por defecto | 0,641 |
| Árbol de decisión | profundidad 5, Gini, `log2` features | 0,674 |
| Naive Bayes | por defecto | 0,738 |
| KNN | k = 21, Manhattan, pesos por distancia | 0,847 |
| **SVM** | **kernel polinómico de grado 2, C = 1000** | **0,859** |

El SVM final, entrenado sobre todo el conjunto de desarrollo, dio **AUC-ROC 0,919 en el held-out** (75 instancias).
Ese valor es más alto que el de validación cruzada. Lo interpretamos como varianza esperable con un conjunto tan chico,
no como una mejora real.

## Hallazgos

- El kernel polinómico de grado 2 gana porque modela **interacciones entre pares de genes** (xᵢ·xⱼ). Al aislar los
  términos, el kernel con términos cruzados llega a 0,94, el lineal queda en 0,72 y el que usa solo términos
  cuadráticos (xᵢ²) baja a 0,60.
- Las mejores configuraciones de KNN y SVM son las que **no escalan** las variables. Eso sugiere que los genes de mayor
  rango son los más informativos. Si el SVM se entrena solo con las 55 variables de mayor varianza, el AUC-ROC sube de
  0,859 a **0,944**.
- La curva de aprendizaje sigue subiendo con todos los datos, así que el modelo se beneficiaría de tener más muestras.

<p align="center"><img src="curva_aprendizaje.png" width="500"></p>

## Metodología

Separación estratificada del held-out (15 %), baseline trivial, búsqueda de hiperparámetros con `RandomizedSearchCV`
(50 iteraciones) en pipelines de scikit-learn con el escalado como hiperparámetro, y curvas de aprendizaje.

## Cómo correrlo

El notebook descarga los datos del [repositorio público de la materia](https://github.com/aprendizaje-automatico-dc-uba-ar/material).
Necesita `pandas`, `numpy`, `scikit-learn` y `matplotlib`.

## Equipo

Iván Agustín Bravo, Delfina Kiss, Eric Lützow Holm, Juan Cruz Mendoza y Marcos Rostan.
