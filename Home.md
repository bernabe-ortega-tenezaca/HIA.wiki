Proyecto de Análisis de Energía Renovable y Predicción de Producción Solar en Brasil
1. Introducción
Breve descripción del proyecto.

Objetivo principal: Analizar datos sobre energía renovable a nivel global y desarrollar un modelo predictivo para la producción de energía solar (Production (GWh)) en Brasil, junto con una aplicación web para su consumo.

Motivación: Comprender las tendencias en energías renovables, explorar la viabilidad de predecir la producción basándose en diversos factores y proporcionar una interfaz para interactuar con el modelo.

Repositorio de GitHub: https://github.com/bernabe-ortega-tenezaca/HIA

2. Marco Teórico de las Tecnologías/Librerías Usadas
Descripción de las herramientas clave y su propósito en el proyecto.

Python: Lenguaje de programación principal.

Pandas: Librería para la manipulación y análisis de datos tabulares (DataFrames). Usada para cargar, limpiar, combinar y transformar los datos.

SQLite3: Módulo para trabajar con bases de datos SQLite. Usado para crear una base de datos a partir de un script SQL y extraer datos.

Matplotlib & Seaborn: Librerías para la visualización de datos. Usadas para generar gráficos exploratorios y de evaluación del modelo.

Scikit-learn: Librería de Machine Learning.

StandardScaler: Para la estandarización de características numéricas.

PCA (Principal Component Analysis): Para la reducción de dimensionalidad.

train_test_split: Para dividir los datos en conjuntos de entrenamiento y prueba.

GradientBoostingRegressor: Algoritmo de ensamble basado en árboles de decisión utilizado para la regresión.

mean_squared_error, r2_score: Métricas para evaluar el rendimiento del modelo de regresión.

Joblib: Para serializar (guardar) y deserializar (cargar) objetos de Python (modelos entrenados, scalers, etc.).

Flask: Microframework web para Python, utilizado para desarrollar la aplicación que consume el modelo de predicción.

AdminLTE: Plantilla de panel de administración y dashboard basada en Bootstrap, utilizada para la interfaz de usuario de la aplicación Flask.

Jupyter Notebook / Google Colab: Entorno de desarrollo interactivo utilizado para escribir y ejecutar el código de análisis y modelado.

3. Descripción del Dataset Usado
Detalles sobre los datos.

Fuentes de Datos:

Archivo SQL (renewable_energy_dump.sql): Contiene datos históricos sobre energía renovable.

Archivo CSV (renewable_energy_part2.csv): Contiene datos complementarios sobre energía renovable.

Ambos archivos obtenidos de [Enlace a la ubicación de los datos en tu repo, si es diferente al repo principal].

Combinación: Los datos de ambas fuentes se combinaron en un DataFrame único (df_combined).

Estructura: El dataset combinado final (df_combined) contiene [Número total de filas antes de filtrar para Brasil] filas y 56 columnas.

Columnas Relevantes (ejemplos, puedes listar las más importantes):

country, year, energy_type

production_(gwh) (variable objetivo para el modelo)

installed_capacity_(mw), investments_(usd)

population, gdp

Indicadores económicos, sociales, ambientales y políticos.

Dataset para el Modelo (df_brasil_solar): Para el modelo predictivo, se filtró df_combined para obtener únicamente los registros correspondientes a country == 'Brazil' y energy_type == 'Solar'.

4. Descripción de los Pasos Realizados en el Proyecto
4.1. Adquisición y Carga de Datos
Descarga de los archivos renewable_energy_dump.sql y renewable_energy_part2.csv desde GitHub.

Creación de una base de datos SQLite en memoria (renewable_energy.db).

Ejecución del script SQL para poblar la base de datos.

Lectura de la tabla renewable_energy de la base de datos a un DataFrame de pandas (df).

Lectura del archivo renewable_energy_part2.csv a un DataFrame de pandas (df_csv).

4.2. Preprocesamiento y Limpieza de Datos
Combinación de df y df_csv en un DataFrame único df_combined.

Estandarización de los nombres de las columnas de df_combined (minúsculas, reemplazo de espacios por guiones bajos).

Para el subconjunto df_brasil_solar (usado en el modelo):

Selección de características (X) y variable objetivo (y: production_(gwh)).

Imputación de valores nulos en las características X utilizando la mediana de cada columna.

4.3. Análisis Exploratorio de Datos (EDA)
Nota: El EDA inicial se realizó sobre el DataFrame df (datos del SQL).

Estadísticas Descriptivas: Cálculo de df.describe(), df.dtypes(), y df.isnull().sum() para entender la distribución, tipos de datos y valores faltantes en los datos iniciales.

4.3.1. Visualizaciones Generadas:

Distribución por Tipo de Energía: Gráfico de barras mostrando la frecuencia de los diferentes tipos de energía (energy_type) en df. Permite ver qué tipos de energía son más comunes en esa porción del dataset.

(Puedes insertar la imagen o un enlace a ella aquí)

Tendencia de Inversiones en Energía Renovable por Año: Gráfico de líneas mostrando la suma total de investments_(usd) a lo largo de los años (year) en df. Útil para identificar patrones de inversión.

(Puedes insertar la imagen o un enlace a ella aquí)

Producción Total de Energía Renovable por País: Gráfico de barras mostrando la production_(gwh) total por country en df. Ayuda a identificar los países líderes en producción dentro de ese subconjunto de datos.

(Puedes insertar la imagen o un enlace a ella aquí)

4.4. Desarrollo del Modelo de Machine Learning (Predicción de Producción Solar en Brasil)
Preparación de Características:

Estandarización de las características (X_scaled) usando StandardScaler.

Reducción de dimensionalidad aplicando PCA (X_pca), conservando 10 componentes principales.

División de Datos: Separación de X_pca e y en conjuntos de entrenamiento (80%) y prueba (20%).

Entrenamiento del Modelo:

Se utilizó un GradientBoostingRegressor.

El modelo se entrenó con los datos de entrenamiento (X_train, y_train).

Evaluación del Modelo:

Predicciones (y_pred) realizadas sobre el conjunto de prueba (X_test).

Cálculo de métricas:

Error Cuadrático Medio (MSE): [Valor del MSE, ej: 454538886.85]

Coeficiente de Determinación (R²): [Valor del R², ej: -0.611]

Análisis del R²: Un R² negativo indica que el modelo tiene un rendimiento inferior a un modelo que simplemente predice la media de la variable objetivo. Esto sugiere que el modelo actual no captura adecuadamente la variabilidad de la producción solar en Brasil con las características y preprocesamiento utilizados.

Importancia de Componentes PCA: Visualización de la proporción de varianza explicada por cada componente principal para entender su contribución.

(Puedes insertar la imagen o un enlace a ella aquí)

4.5. Persistencia del Modelo
El modelo entrenado (GradientBoostingRegressor), el objeto StandardScaler y el objeto PCA fueron guardados en archivos .pkl utilizando joblib en la carpeta model/.

model/modelo_brasil_solar.pkl

model/modelo_brasil_scaler.pkl

model/modelo_brasil_pca.pkl

4.6. Creación de Aplicación Web para Consumo del Modelo (Flask)
Se desarrolló una aplicación web utilizando el microframework Flask para permitir la interacción con el modelo de predicción entrenado.

Propósito: La aplicación proporciona una interfaz de usuario donde se pueden ingresar los valores de las características necesarias para predecir la producción de energía solar en Brasil.

Carga de Modelos: Al iniciarse, la aplicación Flask carga los modelos serializados (modelo_brasil_solar.pkl, modelo_brasil_scaler.pkl, modelo_brasil_pca.pkl) desde el directorio model/.

Interfaz de Usuario: Se utilizó la plantilla AdminLTE para construir la interfaz, ofreciendo un diseño responsivo y profesional. Se definieron plantillas HTML (home.html, modelo.html) para las diferentes vistas de la aplicación.

Endpoint de Predicción (/predict):

Esta ruta (preferiblemente accesible vía método POST) recibe los datos de las características ingresadas por el usuario en formato JSON.

Preprocesamiento en la App: Antes de realizar la predicción, los datos de entrada son:

Convertidos a un array NumPy.

Transformados utilizando el scaler cargado (para estandarizarlos).

Transformados utilizando el objeto pca cargado (para aplicar la reducción de dimensionalidad).

Predicción y Respuesta: El modelo GradientBoostingRegressor cargado realiza la predicción sobre los datos preprocesados. La predicción resultante se devuelve al cliente en formato JSON.

Se implementó un manejo básico de errores para informar al usuario en caso de problemas durante el proceso.

Ejecución: La aplicación Flask se ejecuta localmente para pruebas y demostración.

5. Conclusiones
El proyecto logró establecer un flujo de trabajo completo, desde la adquisición y análisis de datos de energía renovable hasta el desarrollo y despliegue (local) de un modelo de Machine Learning a través de una aplicación web.

Se realizó un análisis exploratorio inicial que reveló tendencias en tipos de energía, inversiones y producción por país sobre una parte de los datos.

Se desarrolló un modelo de GradientBoostingRegressor para predecir la producción de energía solar en Brasil. Sin embargo, la evaluación del modelo arrojó un R² negativo (-0.611), lo que indica un rendimiento deficiente del modelo predictivo en su estado actual.

La aplicación Flask desarrollada permite una interacción práctica con el modelo, demostrando cómo se pueden consumir los artefactos de Machine Learning.

Posibles Razones del Bajo Rendimiento del Modelo y Pasos Futuros:

Cantidad de datos para el subconjunto: El DataFrame df_brasil_solar podría ser demasiado pequeño para entrenar un modelo robusto.

Selección de Características / Ingeniería de Características: Las 10 componentes principales podrían no capturar la información más relevante, o se podrían necesitar características adicionales/transformadas. Considerar el impacto de cada una de las 53 características originales.

Hiperparámetros del Modelo: El GradientBoostingRegressor fue usado con parámetros por defecto. Un ajuste de hiperparámetros (ej. usando GridSearchCV o RandomizedSearchCV) podría mejorar el rendimiento.

Complejidad del Problema: La producción de energía puede depender de factores no presentes o no bien representados en el dataset.

Explorar otros modelos: Probar con diferentes algoritmos de regresión (ej. Random Forest, SVM, Redes Neuronales).

Validación Cruzada: Implementar una validación cruzada más robusta durante el entrenamiento para obtener una estimación más fiable del rendimiento del modelo.

A pesar del resultado del modelo, el proyecto sienta las bases para futuras mejoras y exploraciones más profundas. La aplicación web es un componente valioso para la demostración y prueba de iteraciones futuras del modelo.

6. Bibliografía
[Documentación de Pandas](https://pandas.pydata.org/pandas-docs/stable/)

[Documentación de Scikit-learn](https://scikit-learn.org/stable/documentation.html)

[Documentación de Matplotlib](https://matplotlib.org/stable/contents.html)

[Documentación de Seaborn](https://seaborn.pydata.org/api.html)

[Documentación de Flask](https://flask.palletsprojects.com/)

[AdminLTE](https://adminlte.io/)