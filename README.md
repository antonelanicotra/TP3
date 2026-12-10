# TP3

### Objetivo del proyecto: ###
Construir y evaluar modelos capaces de clasificar automáticamente tweets según su sentimiento.

### Descripción del proyecto: ###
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
Training Dataset: training.1600000.processed.noemoticon.csv
Contiene:
- 1.600.000 tweets
- 800.000 negativos (0)
- 800.000 positivos (4)
Test Dataset: testdata.manual.2009.06.14.csv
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

### Instrucciones para reproducir el entorno y ejecutar el código: ###
Ejecutar las notebooks en el siguiente orden: 
- 01_lectura_y_calidad.ipynb
- 02_eda.ipynb
- 03_procesamiento.ipynb
- 04_modelo_naive_bayes.ipynb
- 05_modelo_regresion_logistica.ipynb
- 06_modelos_preentrenados.ipynb
- 07_modelado_de_topicos_Bertopic.ipynb
- 08_comparacion_y_conclusiones.ipynb
Cada notebook utiliza los resultados generados en la etapa anterior utilizando la instruccion %run. Por eso, los nombres de archivos y variables deben mantenerse consistentes.

<img width="540" height="906" alt="AdobeExpressPhotos_ea55d667fc1a408cb870f79f0e15762b_CopyEdited" src="https://github.com/user-attachments/assets/4b6fad6d-66e9-48ae-aace-40219a9d095f" />

### Explicación de la estructura de archivos ###
Estructura de Archivos:
- DATOS/Originales:	Archivos originales del dataset
- DATOS/Outputs: Conjuntos de entrenamiento y prueba procesados
- DATOS/Outputs/TF-IDF:	Vectorizador TF-IDF, matrices generadas para entrenamiento y evaluación y representaciones vectorizadas de los tweets.
- DATOS/Outputs/NB:	Modelo Naive Bayes entrenado y serializado.
- DATOS/Outputs/BT:	Modelo BERTopic persistido junto con sus configuraciones y embeddings

Notebooks:<br />
01_lectura_y_calidad.ipynb: Se realizó la carga del dataset, la inspección de variables, la verificación de valores nulos, duplicados y consistencia de los datos, con el objetivo de garantizar que el dataset fuera adecuado para las etapas posteriores de análisis y modelado.<br />
<br />
02_eda.ipynb: Se desarrolló el análisis exploratorio del conjunto de datos mediante estadísticas descriptivas y visualizaciones, con el objetivo de comprender las características generales del corpus antes del modelado.
Entre los análisis realizados se incluyen:
- Distribución de la variable objetivo
- Boxplot de Longitud de tweet por sentimiento
- Boxplot de Cantidad de palabras por sentimiento
- Palabras mas Frcuentes por Sentimiento
- WordCloud por sentimiento
- Top 15 de palabras mas frecuentes (expcluyendo terminos tipicos) por sentimiento
- Top 20 de Hashtags
- Hashtags por sentimiento
- Top 20 de Usuarios mencionados
- Comparacion de Signos de puntuacion (exclamacion, Interrogacion) con sentimiento
- Usuarios mas activos
- Usuarios más activos vs sentiemientos
- Histograma de cantidad de palabras<br />
<br />
03_procesamiento_TF-IDF_similitud_coseno.ipynb: Se aplicaron técnicas de limpieza y normalización de texto:
- Conversión a minúsculas.
- Reemplazo de URLs y menciones.
- Eliminación de caracteres especiales.
Posteriormente se generó la representación TF-IDF y se aplicó Similitud Coseno para identificar tweets semánticamente cercanos, con el objetivo de transformar texto no estructurado en representaciones numéricas aptas para algoritmos de Machine Learning.<br />
<br />
04_modelo_naive_bayes_matriz_confusion.ipynb: Se entrenó un modelo de clasificación utilizando Naive Bayes sobre las representaciones TF-IDF, con el objetivo de construir una línea base eficiente para la clasificación de sentimientos.
La evaluación incluyó:
- Accuracy.
- Precision.
- Recall.
- F1-Score.
- Matriz de Confusión.<br />
<br />
05_modelo_regresion_logistica.ipynb: Se entrenó un modelo de Regresión Logística sobre el mismo conjunto de características generado mediante TF-IDF.
La evaluación se realizó utilizando las mismas métricas empleadas para Naive Bayes, con el objetivo de comparar el desempeño de un modelo lineal frente al enfoque probabilístico de Naive Bayes.<br />
<br />
06_modelos_preentrenados_groq.ipynb: Se evaluaron enfoques que no requieren entrenamiento específico sobre el dataset:
- TextBlob.
- Modelos de lenguaje a través de Groq.
Se compararon los resultados obtenidos con los modelos supervisados desarrollados anteriormente, con el objetivo de analizar las ventajas y desventajas de modelos preentrenados frente a modelos entrenados localmente.<br />
<br />
07_modelado_de_topicos_bertopic.ipynb: Se utilizó BERTopic para identificar automáticamente temas recurrentes dentro de los tweets, con el objetivo de complementar el análisis de sentimiento mediante una perspectiva temática que permitiera comprender de qué hablan los usuarios.
Las actividades incluyeron:
- Generación de embeddings.
- Agrupamiento de documentos.
- Extracción de tópicos.
- Interpretación de resultados.<br />
<br />
08_comparacion_y_conclusiones.ipynb: Se consolidaron los resultados obtenidos en todos los modelos evaluados, con el objetivo de identificar el enfoque más adecuado para el problema analizado y extraer conclusiones finales sobre el desempeño de cada técnica.
Se compararon:
- Naive Bayes.
- Regresión Logística.
- TextBlob.
- Groq.

### Resumen de los experimentos realizados, pruebas, intentos y cambios tomados a lo largo del desarrollo ###
Inicialmente se realizó una inspección del dataset para verificar la existencia de valores nulos, registros duplicados y posibles inconsistencias<br />
Se realizaron análisis descriptivos sobre la distribución de clases, la longitud de los tweets y la frecuencia de palabras para conocer las características antes de definir estrategias de preprocesamiento. <br />
Se evaluó la necesidad de transformar el texto en una representación numérica lo que permitió una representación capaz de obtener información relevante para distinguir sentimientos positivos y negativos.<br />
Una vez generadas las representaciones TF-IDF, se realizaron experimentos utilizando Similitud Coseno, para poder incorporar una medida de similitud para verificar si documentos cercanos compartían características semánticas similares. <br />
Se entrenaron y evaluaron dos algoritmos clásicos de Machine Learning: Naive Bayes y Regresión Logística. La idea fue comenzar con modelos simples y utilizados en NLP. <br />
Se construyeron matrices de confusión para cada modelo supervisado y se complemento con Accuracy, Precision, Recall y F1-Score para permitir analizar los errores de clasificación.<br />
Se incorporaron modelos que no requieren entrenamiento específico sobre el dataset: TextBlob y Groq, esto servia para comparar modelos tradicionales entrenados sobre los datos con soluciones basadas en conocimiento previamente aprendido. <br />
Para complementar el análisis de sentimiento identificando automáticamente los temas predominantes, se realizó modelado de tópicos mediante BERTopic. Se obtuvieron agrupaciones temáticas facilitaron la interpretación del contenido de los tweets y permitieron relacionar ciertos tópicos con determinadas polaridades.<br />
Finalmente se consolidaron todos los experimentos realizados en una comparación de los distintos enfoques utilizando un conjunto común de métricas.

### Conclusiones ###

Este proyecto permitió comparar distintos enfoques para el análisis de sentimiento sobre el dataset mediante técnicas de NLP y Machine Learning. 
la ampliacion del análisis exploratorio permitió relacionar directamente las distintas características con la variable objetivo. Aunque la longitud de los tweets es similar entre clases, el análisis de palabras frecuentes, hashtags, signos y usuarios muestra patrones útiles para comprender cómo se expresan los sentimientos en el dataset.<br />
<br />
Entre los modelos supervisados, tanto Naive Bayes (**80,31% en Train y 79,61% en Test**) como Regresión Logística (**82,70% en Train y 81,76% en Test**) obtuvieron resultados satisfactorios, destacándose la Regresion Logistica por su mejor desempeño en general. Asimismo, las matrices de confusión permitieron comprender con mayor detalle los errores de clasificación y las limitaciones de cada modelo.<br />
<br />
Por su parte, TextBlob y Groq demostraron una mayor capacidad para interpretar el contexto y las relaciones semánticas presentes en los textos.<br />
Finalmente, BERTopic complementó el análisis al identificar los principales temas recurrentes y relacionarlos con la polaridad, aportando una interpretación temática que las métricas de clasificación por sí solas no proporcionan.<br />
<br />

En conjunto, los resultados muestran que los modelos tradicionales constituyen una solución eficiente y reproducible para el análisis de sentimiento, mientras que los modelos basados en LLM ofrecen una comprensión más profunda del lenguaje y del contexto de los mensajes.

### Limitaciones ###

- La fecha original no pudo incorporarse al análisis temporal final porque la conversión produjo valores faltantes; una mejora futura es conservar la cadena original y parsear explícitamente la zona horaria del formato original.
- La evaluación de Groq depende del tamaño y composición de las muestras, además de la disponibilidad y costo de la API.
