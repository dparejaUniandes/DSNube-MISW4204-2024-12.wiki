# Plan de Análisis de Capacidad

## Objetivo
* Realizar pruebas de carga y estrés sobre la aplicación web desplegada en Google Cloud Run y demás servicios de Google Cloud Platform (GCP) para determinar la cantidad máxima de usuarios concurrentes, transacciones por segundo y archivos que se pueden procesar.

## Descripción
Se ejecutarán pruebas de carga y estrés incrementales sobre los endpoints y funcionalidades principales de la aplicación:

* Registro de usuarios
* Autenticación de usuarios
* Carga (upload) de archivos de video

Las pruebas simularán cargas de trabajo realistas con diferentes niveles de concurrencia para observar cómo responde el sistema en términos de latencia, errores y utilización de recursos. Se utilizarán herramientas como Apache Benchmark, Google Cloud Monitoring y Logging para generar tráfico, recolectar métricas y analizar resultados. 

## Criterios de aceptación
Para las pruebas de carga, se busca evaluar tres aspectos:

* El rendimiento para el procesamiento de archivos en estado uploaded debe ser de 30 archivos por minuto.
* Se debe aprovechar al máximo los recursos disponibles del sistema, utilizando las dos CPU y memoria en un 90%.
* El procesamiento de los vídeos debe poderse realizar el 99% de las veces.

### Escenarios de prueba
Considerando el uso de autoscaling y Pub/Sub, se pretende realizar cargas de hasta 400 solicitudes distribuidas de la siguiente manera:

* Inicialmente se envían cargas concurrentes de 10 peticiones, las cuales no deberían generar dificultades a la aplicación.
* Enviar cargas concurrentes de 50 peticiones, en donde se espera que algunos vídeos no se procesen pasado 1 minuto de procesamiento.
* Enviar cargas concurrentes de 100 peticiones, en esta prueba se espera que la aplicación no pueda procesar la totalidad de las peticiones. 
* Enviar cargas concurrentes de 200 peticiones, en esta prueba se espera que la aplicación no pueda procesar la totalidad de las peticiones. 
* Enviar cargas concurrentes de 300 peticiones, en esta prueba se espera que la aplicación no pueda procesar la totalidad de las peticiones. 
* Enviar cargas concurrentes de 400 peticiones, en esta prueba se espera que la aplicación no pueda procesar la totalidad de las peticiones.  

Si uno de los casos de prueba anterior genera fallos en la aplicación o la denegación de servicios a algunas peticiones, se realizarán tres iteraciones con el fin de cerciorarnos que para x peticiones nuestra aplicación ya no empieza a responder de la mejor manera. 

El objetivo de las pruebas de carga fue evaluar el rendimiento y la capacidad de respuesta de tres endpoints diferentes de una aplicación: registro de usuarios, inicio de sesión y carga de video. Se realizaron pruebas con diferentes niveles de carga y concurrencia para observar cómo se comporta la aplicación bajo diferentes condiciones.

Para graficar los resultados arrojados por Apache benchmark, utilizaremos la herramienta Gnuplot con el fin de graficar fácilmente los resultados.  

Para medir la métrica de utilización, utilizaremos un servicio para el monitoreo del rendimiento de las aplicaciones (APM) con el fin de medir la utilización en recursos como CPU, memoria y disco. En GCP con el servicio Cloud Monitoring se configurará 3 paneles con el fin de medir la utilización en CPU, memoria y disco. 

