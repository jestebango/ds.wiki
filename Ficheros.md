Los dataset de partida son los siguientes:

* cneos_fireball_data.csv: datos de meteoros (bolas de fuego/bólidos)
* cneos_sentry_removed_objects.csv (datos de asteroides eliminados desde el inicio de la misión)
* cneos_sentry_summary_data.csv (asteroides PHA: con peligro de impacto potencial)

Los dataset validados son:

* asteroidesRFA.csv: con información de asteroides
* meteorosRFA.csv: con información de meteoros (distintas variables)

Para la realización de la práctica se han generado otros datasets relacionados, que pueden generarse con los scripts (no incluidos). Estos son subconjuntos de los originales (sin outliers, sin NAs, etc).

Los scripts generados durante la práctica se han desglosado en 3 ficheros a los que se han añadido las librerías requeridas:

EDA.R: exploración inicial para formular los objetivos y el alcance
* transform.R: Limpieza y validación de los datos. Creación de subconjuntos para observar la influencia de outliers, NAs
* analysis.R: Análisis de los datos y gráficas de resultados.


