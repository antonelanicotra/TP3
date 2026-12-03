# TP3

• Objetivo del proyecto:
Construir y evaluar modelos capaces de clasificar automáticamente tweets según su sentimiento.

• Descripción del proyecto:
Este trabajo tiene como objetivo desarrollar y evaluar distintos enfoques para la clasificación automática de sentimientos en tweets utilizando técnicas de Procesamiento de Lenguaje Natural (NLP) y Machine Learning.
El proyecto compara cuatro enfoques diferentes:
1. Naive Bayes
2. Regresión Logística
3. TextBlob (modelo preentrenado)
4. Groq

Para la evaluación de los modelos se utilizaron métricas de clasificación (Accuracy, Precision, Recall y F1-Score) junto con Matrices de Confusión, que permitieron analizar en detalle los errores de clasificación y comprender cómo cada modelo distinguió entre sentimientos positivos y negativos.

Además, se incorporó la Similitud Coseno sobre representaciones TF-IDF para analizar la cercanía semántica entre tweets y validar la calidad de la representación textual utilizada.

Finalmente, se aplicó BERTopic para el modelado de tópicos, con el objetivo de identificar automáticamente los principales temas presentes en el corpus y complementar el análisis de sentimiento con una perspectiva temática que facilitara la interpretación de los resultados obtenidos.

Para el dataset se utilizaron dos conjuntos de datos:
### Training Dataset: training.1600000.processed.noemoticon.csv
Contiene:
- 1.600.000 tweets
- 800.000 negativos (0)
- 800.000 positivos (4)
### Test Dataset: testdata.manual.2009.06.14.csv
Contiene:
- 497 tweets
- Tweets negativos (0)
- Tweets neutrales (2)
- Tweets positivos (4)

Se definieron las siguientes columnas:
- polarity: Sentimiento del tweet
- tweet_id: Identificador único
- date: Fecha del tweet
- query: Consulta asociada
- user: Usuario
- text:Texto del tweet

• Instrucciones para reproducir el entorno y ejecutar el código:
Ejecutar las notebooks en el siguiente orden: 
- 01_lectura_y_calidad.ipynb
- 02_eda.ipynb
- 03_procesamiento.ipynb
- 04_modelo_naive_bayes.ipynb
- 05_modelo_regresion_logistica.ipynb
- 06_modelos_preentrenados.ipynb
- 07_modelado_de_topicos_Bertopic.ipynb
- 08_comparacion_y_conclusiones.ipynb
Cada notebook utiliza los resultados generados en la etapa anterior utilizando la instruccion %run
<img width="540" height="906" alt="AdobeExpressPhotos_ea55d667fc1a408cb870f79f0e15762b_CopyEdited" src="https://github.com/user-attachments/assets/4b6fad6d-66e9-48ae-aace-40219a9d095f" />

• Explicación de la estructura de archivos

• Resumen de los experimentos realizados, pruebas, intentos y cambios tomados a lo largo del desarrollo

• Conclusiones principales
