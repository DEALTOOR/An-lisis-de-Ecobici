Este proyecto consiste en el análisis de uso del sistema Ecobici en CDMX para 2024 y 2025. Los datos se obtuvieron de la página oficial de Ecobici, son los datos abiertos de uso del sistema: https://ecobici.cdmx.gob.mx/datos-abiertos/

El proyecto abarca la obtención de los datos crudos desde la página oficial, el tratamiento y limpieza de los datos, la ingeniería de atributos y la creación de gráficas para visualizar tendencias y mapas de calor, así como la implementación del modelo XGBoost para predecir la demanda, y el modelo K-Means para clasificar las estaciones según la afluencia.

Todo el trabajo se realizó en notebooks de Jupyter, usando Python y las librerías Polars (en lugar de Pandas, debido a la gran catidad de datos a trabajar), Pandas en ciertos notebooks, Numpy, Plotly, sklearn, xgboost, entre otras.
