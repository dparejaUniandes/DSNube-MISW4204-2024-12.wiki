# Plan de Análisis de Capacidad - FPV Enthusiast Tour

## Objetivo

* Realizar pruebas de carga para medir la capacidad de procesamiento, tiempos de respuesta y utilización de recursos cuando se emiten peticiones con diferentes cargas de trabajo, con el fin de comprender cómo la aplicación web y su infraestructura responden a diversos volúmenes de usuarios, considerando el uso de autoscaling en el webserver y el worker, y el servicio Pub/Sub de GCP para la comunicación entre ellos.

## Descripción

Para FPV Enthusiast Tour – IDRL, es esencial que los pilotos de drones puedan realizar diferentes operaciones que les permitan dar a conocer sus habilidades y competir en un escenario internacional. Una de las funcionalidades fundamentales que debe prestar la plataforma es permitir la carga de vídeos de los competidores para que posteriormente sean procesados de forma asíncrona. Este procesamiento es una tarea pesada, por lo que resulta indispensable someter a la aplicación a diferentes cargas de trabajo para determinar si, al variar las cargas, la aplicación continúa respondiendo rápidamente y poder determinar el volumen de usuarios que puede atender con la infraestructura aprovisionada.

Se espera que, al ir incrementando las cargas de trabajo:

* Inicialmente, la relación tienda a ser lineal con baja carga.
* A medida que la carga aumenta, se produzca un comportamiento no lineal.
* El tiempo de respuesta crezca a razón de la cantidad de procesos en cola y, como consecuencia, se aminore la capacidad de procesamiento y se afecte la experiencia de usuario.

### Entorno de pruebas

Para la correcta ejecución del proyecto, se plantea la utilización de instancias en Google Cloud Platform (GCP) para desplegar las aplicaciones, aprovechando el autoscaling tanto en el webserver como en el worker. Además, se utilizará el servicio Pub/Sub de GCP para la comunicación entre el webserver y el worker en el procesamiento de los vídeos.

Las pruebas de carga se lanzarán desde las computadoras personales de cada miembro del equipo hacia las instancias en GCP utilizando Apache Benchmarks.

### ¿Cuáles son los escenarios de prueba? 

**Consideraciones**

Se ejecutó en local el [script](https://github.com/dparejaUniandes/DSNube-MISW4204-2024-12/blob/develop/tester/readme) que permite realizar el procesamiento de un archivo de vídeo de tamaño 2 MB, este procesamiento tardó alrededor de 15 segundos en un sistema operativo Windows sin la ejecución de un contenedor docker, según la documentación de celery, se pueden ejecutar por defecto hasta 4 workers en simultáneo, esto significa que se podrían procesar alrededor de 4 archivos en 15 segundos, pero como son 2 CPU, esto se podría duplicar, es decir, se pueden procesar 8 archivos en 15 segundos, por lo que en un minuto se podrían procesar alrededor de 32 archivos, sin embargo, al ser una ejecución en la nube con contenedores docker y teniendo en cuenta que se debe almacenar como primera medida el archivo subido por el usuario en una carpeta, se debe enviar un mensaje a Redis y se debe almacenar una tarea y que la ejecución entre los diferentes contenedores puede llevar un tiempo adicional, se espera procesar 30 archivos por minuto. 

Dado que es necesario enviar el token de autenticación al momento de realizar la solicitud para subir un vídeo, es necesario primero registrarse, luego iniciar sesión para obtener el token de acceso y posteriormente enviar el vídeo con los parámetros requeridos, por cada petición recibida, se realizará el cargue del vídeo con los pasos anteriormente mencionados, esto se pretende lograr con un script intermediario que coordine el proceso, este script expondrá un nuevo endpoint que recibirá los datos para el inicio de sesión, de esta manera, con Apache Benchmarking se envían peticiones con un JSON que contenga la siguiente información: 

 
`{ `

`"username": "hernan12", `

`"password1": "12345dddA", `

`"password2": "12345dddA", `

`"email": "hernan@gmail.com" `

`} `

1. Escalabilidad: GCP ofrece servicios de autoscaling y balanceo de carga que permiten que la aplicación se adapte automáticamente a las fluctuaciones en la demanda. Esto significa que la capacidad puede ajustarse dinámicamente según las necesidades, lo que brinda flexibilidad y eficiencia en el uso de recursos.
1. Almacenamiento: Al utilizar Google Cloud Storage para almacenar los videos, se aprovecha la escalabilidad y durabilidad del almacenamiento en la nube. Esto permite manejar grandes volúmenes de datos y garantiza la disponibilidad de los videos para los usuarios.
1. Tolerancia a fallos: GCP ofrece características de alta disponibilidad y redundancia, lo que significa que la aplicación puede seguir funcionando incluso si ocurren fallos en algunos componentes. Esto es crucial para garantizar la continuidad del servicio y evitar interrupciones para los usuarios.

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

