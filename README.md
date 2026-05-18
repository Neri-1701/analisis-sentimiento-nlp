# Analisis de Sentimiento con NLP

Actividad de Procesamiento de Lenguaje Natural enfocada en analisis de sentimiento usando resenas etiquetadas de Amazon, IMDB y Yelp.

## Contenido

- Limpieza y tokenizacion de texto.
- Correccion del archivo IMDB para recuperar los 1000 registros esperados.
- Eliminacion de stopwords conservando negaciones.
- Normalizacion con stemming.
- Nubes de palabras por clase.
- Matrices de conteo y TF-IDF.
- Modelos de clasificacion: Regresion Logistica, Random Forest y Naive Bayes.

## Resultado

El mejor modelo final fue Random Forest con matrices de conteo, elegido por su balance entre desempeno y generalizacion.

Accuracy en prueba: 81.56%.

## Dataset

Los datos estan basados en Sentiment Labelled Sentences de UCI Machine Learning Repository:

https://archive.ics.uci.edu/dataset/331/sentiment+labelled+sentences

## Archivos

- `MNA21_NLP_Actividad2_Analisis_de_Sentimiento.ipynb`: notebook principal.
- `amazon_cells_labelled.txt`: resenas de Amazon.
- `imdb_labelled.txt`: resenas de IMDB.
- `yelp_labelled.txt`: resenas de Yelp.
