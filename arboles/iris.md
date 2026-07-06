---
title: "Clasificación con Naive Bayes utilizando el conjunto Iris"
author: "José Bernardino Domínguez Sánchez"
output: html_document
---

```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = TRUE)
```

# Descripción

El algoritmo Naive Bayes es un método de aprendizaje supervisado basado en el Teorema de Bayes. Su principal ventaja es que permite realizar clasificaciones de forma rápida y eficiente, por lo que es ampliamente utilizado en tareas de minería de datos y aprendizaje automático.

# Preparación de los datos y entrenamiento del modelo

```{r}
library(e1071)

data(iris)

set.seed(123)

indices <- sample(1:nrow(iris), size = 0.8 * nrow(iris))

datos_entrenamiento <- iris[indices, ]
datos_prueba <- iris[-indices, ]

clasificador <- naiveBayes(Species ~ ., data = datos_entrenamiento)

predicciones <- predict(clasificador, datos_prueba)

table(predicciones, datos_prueba$Species)

mean(predicciones == datos_prueba$Species)
```

# Evaluación con una muestra de 20 registros

```{r}
set.seed(456)

muestra <- sample(1:nrow(iris), size = 20)

datos_muestra <- iris[muestra, ]

resultado <- predict(clasificador, datos_muestra)

table(resultado, datos_muestra$Species)
```

# Comentarios finales

Los resultados obtenidos muestran que el clasificador Naive Bayes identifica correctamente la mayor parte de las especies del conjunto de datos Iris. La precisión alcanzada demuestra que este algoritmo es una opción adecuada para resolver problemas de clasificación cuando se cuenta con información bien organizada y representativa.