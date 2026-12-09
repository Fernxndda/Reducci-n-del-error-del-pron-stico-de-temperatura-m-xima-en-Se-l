# Reducción del error del pronóstico de temperatura máxima en Seúl

Proyecto final de Estadística Avanzada. Licenciatura en Ciencia de Datos, Escuela Superior de Cómputo (ESCOM), Instituto Politécnico Nacional. Diciembre de 2026.

Equipo: García García María Fernanda y Salceda Zerón Ingrid Yanik

## De qué trata

La agencia meteorológica de Corea pronostica la temperatura con el modelo numérico LDAPS. En los veranos de 2013 a 2017, ese pronóstico tuvo un error (RMSE) de 1.85 °C al predecir la máxima del día siguiente en Seúl, y en el 65 % de los registros se quedó corto. En este proyecto usamos los métodos del curso para reducir ese error y comparamos cuáles funcionan mejor.

El mejor modelo fue mínimos cuadrados ponderados con dummies de estación. Bajó el error a 1.525 °C en veranos que no vio al entrenar, casi 18 % menos que el pronóstico original.

## Datos

Usamos el conjunto [Bias correction of numerical prediction model temperature forecast](https://archive.ics.uci.edu/dataset/514/bias+correction+of+numerical+prediction+model+temperature+forecast) del UCI Machine Learning Repository (DOI [10.24432/C59K76](https://doi.org/10.24432/C59K76)). Tiene licencia Creative Commons Attribution 4.0 (CC BY 4.0), así que se puede compartir citando la fuente. El archivo está en `datos/Bias_correction_ucl.csv` tal como se descarga de UCI.

| Dato | Valor |
|---|---|
| Estaciones meteorológicas | 25, en Seúl |
| Periodo | Del 30 de junio al 30 de agosto, de 2013 a 2017 (62 días por verano) |
| Registros | 7,750 (el archivo trae 7,752 renglones; los dos últimos son el mínimo y el máximo de cada columna) |
| Registros con algún faltante | 162 (2.1 %), que quitamos |
| Registros usados | 7,588 |
| Respuesta | Next_Tmax, la temperatura máxima del día siguiente |
| Predictoras | 21: la máxima y la mínima medidas hoy, 14 pronósticos de LDAPS y 5 variables del lugar |

## Cómo validamos

Cada renglón es una estación en un día. Las 25 estaciones de un mismo día comparten el 84 % de la variación de los errores, y el sesgo de LDAPS cambia mucho de un verano a otro (de 0.19 °C en 2013 a 1.16 °C en 2016). Por eso usamos validación cruzada de K grupos con K = 5, donde cada grupo es un verano completo: entrenamos con cuatro veranos y medimos el error en el quinto. Todos los errores de este README son RMSE medidos así.

Si los grupos se forman al azar, el error sale demasiado optimista: con MCO y las 21 variables da 1.464 °C, contra 1.587 °C por año.

## Temas del curso

| Sección del notebook | Tema | Para qué lo usamos |
|---|---|---|
| 1 | Pronóstico sin corregir | Medir el punto de partida: RMSE de 1.85 °C y sesgo de +0.62 °C |
| 2 | Maldición de la dimensionalidad | Comprobar con una simulación que en muchas dimensiones todos los puntos quedan casi a la misma distancia |
| 3 | Componentes principales | Ver cómo se relacionan las 21 variables y probar regresión sobre componentes |
| 4 | Regresión lineal múltiple e inferencia | Regresión simple y múltiple, dummies de estación, una interacción y revisión de supuestos |
| 5 | Validación cruzada | K grupos, leave-one-out con su atajo, GCV y la validación por año |
| 6 | Mínimos cuadrados ponderados | Dar menos peso a los días nublados, donde el error varía más |
| 7 | Modelos con base en expansión | Polinomios, splines y una base con todas las interacciones (245 columnas) |
| 8 | Regresión Ridge | Camino de los coeficientes, Ridge en la base expandida y Ridge con kernel |
| 9 | Selección clásica de variables | Mejor subconjunto, selección hacia adelante y hacia atrás, Cp y AIC |
| 10 | Garrote no negativo y LASSO | Seleccionar columnas en la base expandida |
| 11 | Modelo lineal generalizado | Regresión logística para días de calor (33 °C o más), estimada por máxima verosimilitud |
| 12 | Comparación | Juntar el error de todos los modelos |

## Resultados

MCO es mínimos cuadrados ordinarios y MCP, mínimos cuadrados ponderados.

| Modelo | RMSE por año (°C) |
|---|---|
| MCP con estación | 1.525 |
| MCO con estación e interacción | 1.530 |
| Polinomio con estación | 1.535 |
| Spline con estación | 1.537 |
| MCO con estación | 1.541 |
| LASSO con base expandida | 1.548 |
| Ridge con base expandida | 1.549 |
| Mejor subconjunto (11 variables) | 1.550 |
| Garrote no negativo | 1.556 |
| Ridge con 21 variables | 1.585 |
| Componentes principales | 1.587 |
| MCO con 21 variables | 1.587 |
| Pronóstico LDAPS sin corregir | 1.850 |
| MCO con base expandida (245 columnas) | 1.969 |

Ridge con kernel no está en la tabla porque se evaluó de otra forma: entrenamos con una muestra de 1,500 registros de 2013 a 2016 y probamos en 2017. Ahí el kernel lineal dio 1.709 °C, MCO con la misma muestra 1.719 °C y LDAPS 1.870 °C.

Para los días de calor, la regresión logística acertó en el 88.8 % de los registros y avisó el 68 % de los días que de verdad llegaron a 33 °C. La regla de avisar cuando LDAPS pronostica 33 °C o más acertó en el 87.5 % y solo avisó el 51 %. A cambio, la logística se equivocó en el 24 % de sus avisos, contra el 16 % de la regla.

## Conclusiones

La mayor parte de la mejora viene de la regresión múltiple, que corrige el sesgo del pronóstico y suma la información de las mediciones de hoy y de la nubosidad. Las dummies de estación, la interacción y los pesos agregan mejoras más pequeñas.

Con 245 columnas, mínimos cuadrados quedó peor que no corregir el pronóstico. Ridge y LASSO lo rescataron, y LASSO lo hizo con solo 49 columnas.

La lección más importante fue sobre cómo validar. Validar al azar, con leave-one-out o con GCV da errores demasiado optimistas, y Cp y AIC eligieron modelos más grandes de lo necesario. Separar por verano mide lo que importa: qué tan bien corrige el modelo un verano que no ha visto.

## Cómo correr el notebook

Se necesita R (lo corrimos con la versión 4.3.3), los paquetes glmnet y leaps, y Jupyter con el kernel de R:

```r
install.packages(c("glmnet", "leaps", "IRkernel"))
IRkernel::installspec()
```

Después, desde la carpeta principal del repositorio:

```bash
jupyter notebook Proyecto_Estadistica_Avanzada.ipynb
```

El notebook lee los datos de `datos/`, así que hay que abrirlo desde la carpeta principal. Tarda alrededor de un minuto en correr completo. La semilla está fijada en 2026, así que los resultados salen iguales cada vez.

## Estructura

```
pronostico-temperatura-seul/
├── README.md
├── Proyecto_Estadistica_Avanzada.ipynb
├── datos/
│   └── Bias_correction_ucl.csv
└── presentacion/
    └── Presentacion_Estadistica_Avanzada.pptx
```

## Referencias

Bias correction of numerical prediction model temperature forecast [conjunto de datos]. (2020). UCI Machine Learning Repository. https://doi.org/10.24432/C59K76

Cho, D., Yoo, C., Im, J. y Cha, D. H. (2020). Comparative assessment of various machine learning-based bias correction methods for numerical weather prediction model forecasts of extreme air temperatures in urban areas. Earth and Space Science, 7(4), e2019EA000740. https://doi.org/10.1029/2019EA000740

