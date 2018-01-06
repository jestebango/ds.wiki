Los dataset de partida son los siguientes:

* [_cneos_fireball_data.csv_](https://github.com/jestebango/ds/blob/master/datos/cneos_fireball_data.csv): datos de meteoros (bolas de fuego/bólidos)
* [_cneos_sentry_removed_objects.csv_](https://github.com/jestebango/ds/blob/master/datos/cneos_sentry_removed_objects.csv) :datos de asteroides eliminados desde el inicio de la misión
* [_cneos_sentry_summary_data.csv_](https://github.com/jestebango/ds/blob/master/datos/cneos_sentry_summary_data.csv) (asteroides PHA: con peligro de impacto potencial)

Los dataset validados son:

* [_asteroidesRFA.csv_](https://github.com/jestebango/ds/blob/master/datos/asteroidesRFA.csv): con información de asteroides
* [_meteorosRFA.csv_](https://github.com/jestebango/ds/blob/master/datos/meteorosRFA.csv): con información de meteoros (distintas variables)

Para la realización de la práctica se han generado otros datasets relacionados, que pueden generarse con los scripts (no incluidos). Estos son subconjuntos de los originales (sin outliers, sin NAs, etc).

Los scripts generados durante la práctica se han desglosado en 3 ficheros a los que se han añadido las librerías requeridas:

* [_EDA.R_](https://github.com/jestebango/ds/blob/master/scripts/EDA.R): exploración inicial para formular los objetivos y el alcance
* [_transform.R_](https://github.com/jestebango/ds/blob/master/scripts/transform.R): Limpieza y validación de los datos. Creación de subconjuntos para observar la influencia de outliers, NAs
* [_analysis.R_](https://github.com/jestebango/ds/blob/master/scripts/analysis.R): Análisis de los datos y gráficas de resultados.


