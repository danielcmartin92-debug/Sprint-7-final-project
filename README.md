# Sprint-7-final-project
Proyecto de análisis y limpieza de datos desarrollado en Python y Pandas.
# Proyecto ConnectaTel

## Objetivo del proyecto

El objetivo de este proyecto es realizar un análisis exploratorio y de limpieza de datos de los usuarios de ConnectaTel, con el propósito de identificar patrones de uso, segmentar a los clientes según su comportamiento y detectar valores atípicos que puedan ser relevantes para la toma de decisiones comerciales.

## Datasets utilizados

El proyecto utiliza dos conjuntos de datos principales:

- `users`: contiene información de los clientes, como `user_id`, nombre, edad, ciudad, fecha de registro, plan contratado y fecha de cancelación.
- `usage`: contiene los registros históricos de uso de los usuarios, incluyendo llamadas y mensajes, así como la duración de las llamadas y longitud de los mensajes.

## Etapas del análisis

El análisis se realizó mediante las siguientes etapas:

1. **Exploración y limpieza de datos**
   - Identificación y tratamiento de valores sentinels.
   - Reemplazo de valores inválidos en `age` y `city`.
   - Corrección de fechas fuera del periodo de análisis.
   - Revisión de valores nulos en las variables de uso.

2. **Agregación de información**
   - Cálculo del número de mensajes por usuario.
   - Cálculo del número de llamadas por usuario.
   - Cálculo de los minutos totales de llamadas.
   - Integración de la información de uso con los datos de los usuarios.

3. **Análisis estadístico**
   - Obtención de estadísticas descriptivas de las variables numéricas.
   - Análisis de la distribución de los planes Básico y Premium.
   - Visualización de la distribución de edad y variables de uso.

4. **Detección de outliers**
   - Elaboración de boxplots.
   - Identificación de valores extremos mediante el método IQR.
   - Evaluación de la relevancia de conservar los valores atípicos.

5. **Segmentación de clientes**
   - Clasificación de usuarios según su nivel de uso: Bajo uso, Uso medio y Alto uso.
   - Clasificación por grupos de edad: Joven, Adulto y Adulto Mayor.
   - Visualización de los segmentos identificados.

6. **Conclusiones y recomendaciones**
   - Identificación de segmentos de mayor interés para ConnectaTel.
   - Análisis de patrones de consumo.
   - Propuesta de recomendaciones para mejorar y personalizar la oferta de planes.

Jupyter Notebook
1. Instalar Python y Jupyter Notebook.
2. Colocar el notebook y los datasets en el directorio de trabajo.
3. Abrir Jupyter Notebook.
4. Ejecutar las celdas en orden.

## Guía breve de reproducción

Para reproducir el análisis:

1. Descargar o disponer de los datasets `users` y `usage`.
2. Abrir el notebook del proyecto.
3. Ejecutar primero las importaciones de las librerías necesarias.
4. Cargar los datasets.
5. Ejecutar las etapas de limpieza y transformación.
6. Generar la tabla agregada de uso por usuario.
7. Integrar los datos mediante `user_id`.
8. Ejecutar el análisis estadístico y las visualizaciones.
9. Realizar la detección de outliers mediante IQR.
10. Ejecutar la segmentación por nivel de uso y edad.
11. Revisar las conclusiones y recomendaciones finales.

## Librerías principales

El análisis utiliza principalmente:

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Resultado esperado

Al finalizar el notebook se obtiene un perfil consolidado de los usuarios de ConnectaTel, incluyendo sus características demográficas, plan contratado y comportamiento histórico de uso. Además, se identifican segmentos de clientes, valores atípicos y oportunidades para mejorar la oferta comercial.
