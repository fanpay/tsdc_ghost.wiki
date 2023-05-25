# Descripción  de resultados

A continuación se realiza una descripción  de los resultados obtenidos luego de ejecutar monkey-cypress y RIPuppet sobre el aplicativo GHost:

## Análisis de [monkey-cypress](https://github.com/TheSoftwareDesignLab/monkey-cypress) en Ghost
La configuración usada para la ejecución de la herramienta fue la siguiente:

    module.exports = {
      projectId: 'TSDL-Monkey-with-cypress',
      env: {
        appName: 'App prueba',
        events: 70,
        delay: 300,
        seed: 3234,
        pctClicks: 19,
        pctScroll: 17,
        pctSelectors: 16,
        pctKeys: 16,
        pctSpKeys: 16,
        pctPgNav: 16,
      },
      pageLoadTimeout: 1200,
      defaultCommandTimeout: 1200,
      videosFolder: './results',
      e2e: {
        // We've imported your old cypress plugins here.
        // You may want to clean this up later by importing these.
        setupNodeEvents(on, config) {
          return require('./cypress/plugins/index.js')(on, config)
        },
        baseUrl: 'http://localhost:2368/ghost/',
        authTokenUrl: 'http://localhost:2368/ghost/api/v3/admin/session',
        specPattern: './cypress/integration/monkey/monkey-ghost.js',
        usernameTest: 'f.payan@uniandes.edu.co',
        passwordTest: 'Testing123456789.'
      },
    }

El resultado exitoso obtenido por la herramienta `cypress-monkey` después de realizar la ejecución sobre el proyecto Ghost, se realizaron 170 eventos aleatorios durante su ejecución. Este número está especificado en el archivo de configuració.

El error presentado fue relacionado a nivel del navegador. En esta ocasión, la prueba se ejecutó sobre el navegador Electron. El error mencionado se encuentra registrado acá [aquí](https://github.com/fanpay/tsdc_ghost/issues/14). 

Con la herramienta `cypress-monkey`, los eventos generados con éxito fueron capturados con un video detallado y un reporte en formato HTML donde se registran todos los eventos realizados por la herramienta durante su ejecución.

| Grafico | Video | Reporte | Incidencia 
|-|-|-|-|
| Resultado exitoso | [Video](https://uniandes-my.sharepoint.com/:v:/g/personal/e_velandia2164_uniandes_edu_co/EcIXPy9vP_VDiAaGsHeoel0BVddrGZeOGSZ4eF5moIMuOg?e=bMeuya) |[Reporte](https://uniandes-my.sharepoint.com/:u:/g/personal/e_velandia2164_uniandes_edu_co/EcNPi_-GqMVBlR8xPpBSpBUBwmqPqUi9xjH_gvKq0-aP7w?e=XCxqv5)||
| Error| [Video](https://user-images.githubusercontent.com/1879188/235285741-62b83c19-9120-45c0-9fff-60e7722d9471.mp4)|[Reporte](https://uniandes-my.sharepoint.com/:u:/g/personal/e_velandia2164_uniandes_edu_co/EbxtbXVdQThHrrBFc78d2qQBlhAN2ICVlMyAqSDyu2oblw?e=zz4Rg6)|[#14](https://github.com/fanpay/tsdc_ghost/issues/14)|



## Análisis de [RIPuppet](https://github.com/TheSoftwareDesignLab/RIPuppetCoursera) en Ghost
La configuración usada para la ejecución de la herramienta fue la siguiente:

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
* El reporte es difícil de entender o resumir. 
* Es sensible a los parámetros de configuración.
* No genera un reporte de errores adaptado al usuario.
* No tiene memoria de ejecución para controlar los caminos que el monkey ya ha explorado. Hay una alta probabilidad de que ejecute la misma instrucción sin sentido se ejecute varias veces. 
* Cuando un "monkey" se queda "pegado", no se brinda un reporte exacto de su error.

### Pros
* Crea una grabación total de toda la prueba ejecutada
* Fácil configuración de los parámetros a usar durante la ejecución de la prueba.
* La herramienta cuenta con una documentación muy completa llena de ejemplos prácticos.


## [RIPuppet](https://github.com/TheSoftwareDesignLab/RIPuppetCoursera)
### Contra
* El uso de Playwright limita el uso de los navegadores según el dispositivo host que ejecute la herramienta (como por ejemplo en Mac se limita el uso Webkit) 
* El reporte gráfico de los nodos debería representar una secuencia de las decisiones que tomó el Ripper
### Pros
* Fácil configuración de los parámetros a usar durante la ejecución de la prueba.
* Fácil interpretación del reporte generado
* Está documentado el código fuente lo que permite la modificabilidad del código.
* Hacer una depuración del código resulta muy intuitivo para el diseñador de la prueba.