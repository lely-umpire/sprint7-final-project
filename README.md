# sprint7-final-project
# Análisis ConnectaTel

## Objetivo del proyecto

Este proyecto analiza el comportamiento de clientes de ConnectaTel, una empresa de telecomunicaciones con operaciones en México y Colombia. El objetivo es identificar patrones de uso, detectar valores atípicos y segmentar clientes según edad y nivel de uso de llamadas y mensajes.

## Datasets utilizados

Se utilizaron tres archivos principales:

- `plans.csv`: contiene información de los planes actuales, precios, minutos incluidos, GB incluidos y costos extra.
- `users_latam.csv`: contiene información de los clientes, como edad, ciudad, fecha de registro, plan contratado y churn.
- `usage.csv`: contiene el detalle del uso real de los servicios, incluyendo llamadas, mensajes, duración y longitud.

## Etapas del análisis

1. Carga y exploración inicial de los datasets.
2. Revisión de estructura, tipos de datos y valores nulos.
3. Detección de valores inválidos y sentinels.
4. Limpieza básica de datos.
5. Creación de métricas agregadas por usuario.
6. Visualización de distribuciones y detección de outliers.
7. Segmentación de clientes por edad y nivel de uso.
8. Elaboración de insights ejecutivos y recomendaciones comerciales.

## Principales hallazgos

- La mayoría de los clientes pertenece al segmento de uso medio.
- El grupo de adultos representa la mayor parte de la base de clientes.
- Se detectaron valores inválidos como edad `-999`, ciudad `"?"` y fechas futuras.
- Los outliers de uso no necesariamente representan errores, sino usuarios con consumo intensivo que pueden ser relevantes para decisiones comerciales.

## Recomendaciones

- Corregir o marcar los valores inválidos antes de cualquier análisis final.
- Mantener los outliers de uso para estudiar clientes de alto consumo.
- Crear ofertas diferenciadas para clientes de alto uso.
- Diseñar estrategias de retención para clientes de bajo uso.
- Analizar la relación entre tipo de plan y comportamiento de consumo.

## Cómo ejecutar el notebook

1. Abrir el notebook en Jupyter Notebook o Google Colab.
2. Cargar los archivos CSV en la carpeta `/datasets/`.
3. Ejecutar las celdas en orden desde el inicio.
4. Revisar los gráficos, tablas e insights generados.

## Autor
Lely Marjorie Ocampo
