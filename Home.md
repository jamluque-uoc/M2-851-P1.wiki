# M2-851 : Tipología y ciclo de vida de los datos -> P1

### José Ángel Martínez Luque

## Introducción
    Muchas veces se tiene la problemática que para acceder a dataset de los sitios web que publican,
    tienes que ir al sitio y descargarlo
    Realizar un web scraping sobre la web -> datos.gob.es/es/catalogo 
    con parámetros de búsqueda sobre la url para acceder a los diferentes dataset
    tipificados que contiene el catalogo de la web
## Objetivo
    El objetivo que se pretende es tener un dataset actualizado de las ultimas publicaciones
    por los criterios de búsqueda y de cada uno de las lineas de respuesta acceder al
    dataset en csv para su consulta o descarga.
## Ficheros:
- webscrapercovid.py -> fichero de ejecución para realizar el web scraping y creación del csv.
- webscrapercovid.ipynb -> fichero jupyter para la realización de pruebas y validación.
- gob_dataset -> fichero csv del dataset extraido del web scraping sobre la búsqueda de los parámetros:
   + Generalitat+de+Catalunya
   + CSV
   + covid
