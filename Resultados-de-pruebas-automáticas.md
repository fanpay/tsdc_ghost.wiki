# Descripción  de resultados

A continuación se realiza una descripción  de los resultados obtenidos luego de ejecutar monkey-cypress y RIPuppet sobre el aplicativo GHost:

## Análisis de [RIPuppet](https://github.com/TheSoftwareDesignLab/RIPuppetCoursera) en Ghost
La configuración usada para la ejecucion de la herramienta fue la siguiente:

`{
    "url": "http://localhost:2368/ghost/#/site",
    "headless": false,
    "depthLevels": 10,
    "inputValues": true,
    "values": {"ember8": "user@email.com",
    "ember10": "Qwertyuiop" },
    "browsers": ["chromium"]
}`

La siguiente imagen es el resultado obtenido por la herramienta RIPuppet después de realizar la ejecución sobre el proyecto Ghost, como se observa en el grafo se presentaron 19 eventos, de los cuales 4 presentaron un error. 

Los cuatro errores presentados fueron relacionados a nivel del navegador, en esta ocasión la prueba se ejecutó sobre el navegador Chromium; el error mencionado es el siguiente: peticiones de funciones relacionadas con la carga perezosa nativa de imágenes e iframes mediante el atributo "loading".

Con la herramienta RIPuppet los eventos generados con exito fueron capturados con imagenes y con la secuencia numerica de la ejecución, lo cual permite un seguimiento con detelle por la memoria y la heuristica que nos provee la herramienta.

| Grafico | Imagen |
|-|-|
| Resultados | ![image](https://user-images.githubusercontent.com/20799651/235280410-7a4a7645-2cd9-4d19-8a84-8df511b5c692.png) |
| Error |![image](https://user-images.githubusercontent.com/20799651/235281034-6247d2b1-5ddb-412f-9cff-4c69d4d1e377.png)|
| Evento |![image](https://user-images.githubusercontent.com/20799651/235281900-d3c7ae16-f1cf-4704-8a1d-9ff593b9c6fb.png)|


# Pros/Contras de las herramientas. 

## [monkey-cypress](https://github.com/TheSoftwareDesignLab/monkey-cypress)
### Contra
### Pros


## [RIPuppet](https://github.com/TheSoftwareDesignLab/RIPuppetCoursera)
### Contra
* El uso de Playwright limita el uso de los navegadores según el dispositivo host que ejecute la herramienta (como por ejemplo en Mac se limita el uso Webkit) 
* El reporte gráfico de los nodos debería representar una secuencia de las decisiones que tomo el Ripper
### Pros
* Fácil configuración de los parámetros a usar durante la ejecución de la prueba.
* Fácil interpretación del reporte generado
* Está documentado el código fuente lo que permite la modificabilidad del código.
* Hacer una depuración del código resulta muy intuitivo para el diseñador de la prueba.