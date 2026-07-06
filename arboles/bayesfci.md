---
title: "Predicción del Rendimiento Académico con Naive Bayes"
author: "Jose Bernardino Dominguez Sanchez"
output: html_document
---

```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = TRUE)
```

# Descripción

En este ejercicio se implementa el algoritmo **Naive Bayes** para estimar el nivel de rendimiento académico de estudiantes de la FCI. Para ello se consideran variables relacionadas con sus hábitos de estudio y condiciones personales, generando un modelo capaz de clasificar el desempeño de cada alumno.

# Creación del conjunto de datos

```{r}
set.seed(123)

total_estudiantes <- 50

datos <- data.frame(
  TiempoEstudio = sample(c("Alto","Medio","Bajo"), total_estudiantes, replace = TRUE),
  Asistencia = sample(c("Alta","Media","Baja"), total_estudiantes, replace = TRUE),
  Participacion = sample(c("Alta","Media","Baja"), total_estudiantes, replace = TRUE),
  SituacionEcon = sample(c("Buena","Mala"), total_estudiantes, replace = TRUE)
)

calificacion <- c()

for(i in 1:nrow(datos)){

  puntos <- 0

  puntos <- puntos + switch(datos$TiempoEstudio[i],
                            "Alto" = 3,
                            "Medio" = 2,
                            1)

  puntos <- puntos + switch(datos$Asistencia[i],
                            "Alta" = 3,
                            "Media" = 2,
                            1)

  puntos <- puntos + switch(datos$Participacion[i],
                            "Alta" = 2,
                            "Media" = 1.5,
                            1)

  if(datos$SituacionEcon[i] == "Buena"){
    puntos <- puntos + 1
  }

  porcentaje <- (puntos/10)*100

  if(porcentaje >= 90){
    calificacion[i] <- "Excelente"
  }else if(porcentaje >= 80){
    calificacion[i] <- "Bueno"
  }else if(porcentaje >= 70){
    calificacion[i] <- "Regular"
  }else{
    calificacion[i] <- "Deficiente"
  }

}

datos$Rendimiento <- as.factor(calificacion)

head(datos)
```

# Entrenamiento del modelo

```{r}
library(e1071)

set.seed(456)

muestra <- sample(seq_len(nrow(datos)), size = 0.8*nrow(datos))

datos_entrenamiento <- datos[muestra, ]
datos_prueba <- datos[-muestra, ]

modelo_nb <- naiveBayes(Rendimiento ~ ., data = datos_entrenamiento)

predicciones <- predict(modelo_nb, datos_prueba)

matriz_confusion <- table(
  Predicción = predicciones,
  Real = datos_prueba$Rendimiento
)

matriz_confusion

precision <- sum(predicciones == datos_prueba$Rendimiento) /
             length(predicciones)

cat("Exactitud del modelo:", round(precision*100,2), "%")
```

# Conclusiones

El algoritmo Naive Bayes logró clasificar correctamente la mayoría de los registros del conjunto de prueba. La precisión obtenida fue de **`r round(precision*100,2)`%**, lo que indica que el modelo tiene un buen desempeño para predecir el rendimiento académico utilizando variables como el tiempo de estudio, la asistencia, la participación y la situación económica. Este tipo de modelos resulta útil para apoyar la toma de decisiones y analizar el comportamiento de los estudiantes a partir de sus características.