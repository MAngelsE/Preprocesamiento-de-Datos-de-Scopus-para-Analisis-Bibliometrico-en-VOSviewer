Preprocesamiento de Scopus para Análisis de Co-ocurrencias en VOSviewer 
Este repositorio contiene un script en Python diseñado para limpiar, normalizar y resolver problemas complejos de lematización en metadatos científicos exportados desde **Scopus** (en formato `.csv`). 
El objetivo principal es preparar el corpus textual (Títulos y Autores) para ejecutar análisis de redes y co-ocurrencias bibliométricas en **VOSviewer** sin perder la integridad de n-gramas compuestos y términos médicos/sociales críticos. 

Problemas que resuelve este Script:
1. Inconsistencias de Lematización Estándar:
Unifica variantes que los lematizadores simples no asocian de forma automática por tratarse de n-gramas múltiples o variaciones con guiones (ej. `pre-eclampsia`, `preclampsia` -> `preeclampsia`). 
2. Preservación de Conceptos Metodológicos:
Evita la destrucción de términos como `cohort study` al remover stopwords comunes. 
3. Compatibilidad Estricta con VOSviewer:
Inyecta el texto limpio estructurado mediante delimitadores de punto y coma (`;`) bajo columnas que VOSviewer lee nativamente (`Author Keywords`). 

Instrucciones de uso para co-ocurrencia (con tesauro): 
	1	Coloca tu archivo plano exportado directamente de Scopus en la misma carpeta raíz del script y renómbralo exactamente como scopus_raw.csv.
	2	Ejecuta el archivo de procesamiento de datos: Python_preprocess_scopus
	3	El script generará de forma automática dos archivos clave en tu directorio:
	4	scopus_clean_vosviewer.csv: El dataset enriquecido estructurado para VOSviewer.
	5	thesaurus_vosviewer.txt: El archivo complementario de sinónimos/tesauros en formato de texto plano con codificación UTF-8.
	6	Abre VOSviewer y selecciona Create... -> Create a map based on bibliographic data.
	7	Selecciona Read data from bibliographic database files y elige la pestaña de Scopus. En el buscador carga el archivo modificado scopus_clean_vosviewer.csv.
	8	En el tipo de análisis selecciona Co-occurrence y define la fuente de datos mediante Author Keywords.
	9	PASO CRÍTICO (El archivo de Tesauro): En la ventana donde se ajusta el umbral mínimo de ocurrencia de las palabras, localiza la sección inferior llamada Choose thesaurus file. Selecciona el archivo de texto plano generado automáticamente: thesaurus_vosviewer.txt.
	10	Finaliza el asistente. VOSviewer reemplazará las variaciones gramaticales complejas aplicando de manera exacta el diccionario estructurado.

Instrucciones para Países y Co-autores (Sin Tesauro)
	1	Abre VOSviewer y haz clic en Create...
	2	Elige Create a map based on bibliographic data y presiona Next.
	3	Elige Read data from bibliographic database files y presiona Next.
	4	En la pestaña de Scopus, selecciona tu archivo limpio scopus_clean_vosviewer.csv y presiona Next.
	5	Aquí cambia la configuración según tu objetivo:
	◦	Para Co-autores: En Type of analysis selecciona Co-authorship y en Unit of analysis selecciona Authors.
	◦	Para Países: En Type of analysis selecciona Co-authorship (o Citation) y en Unit of analysis selecciona Countries.
	6	Presiona Next sucesivamente para avanzar por los umbrales de conteo de documentos.
	7	Paso Clave (Omitir el Tesauro): Cuando llegues a la pantalla donde se despliega la lista con el conteo de autores o países, busca en la parte inferior la casilla que dice Choose thesaurus file. Déjala completamente vacía (si hay alguna ruta de archivo escrita ahí, bórrala o desmárcala).


