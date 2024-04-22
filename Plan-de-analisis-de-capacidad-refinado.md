## Objetivo

* Realizar pruebas de carga con el fin de medir la capacidad de procesamiento, tiempos de respuesta y utilización de recursos cuando se emiten peticiones con diferentes cargas de trabajo, con el fin de comprender cómo la aplicación web y su infraestructura responden a diversos volúmenes de usuarios. 

## Descripción

Para FPV Enthusiast Tour – IDRL es esencial que los pilotos de drones puedan realizar diferentes operaciones que les permita dar a conocer sus habilidades y poder competir en un escenario internacional, para esto, una de las funcionalidades fundamentales que debe prestar la plataforma es permitir la carga de vídeos de los competidores para que posteriormente de forma asíncrona sean procesados, este procesamiento es una tarea pesada, por lo que resulta indispensable someter a la aplicación a diferentes cargas de trabajo con el fin de determinar si variando las cargas de trabajo la aplicación continúa respondiendo rápidamente y poder determinar cuál es el volumen de usuarios que puede atender la aplicación con la infraestructura que se va a aprovisionar. 

Al ir incrementando las cargas de trabajo, se espera que: 

* Inicialmente, la relación tienda a ser lineal con baja carga 

* A medida que la carga aumenta, se produzca un comportamiento no-lineal. 

* El tiempo de respuesta crezca a razón de la cantidad de procesos en cola y, como consecuencia, se aminore la capacidad de procesamiento y se afecta la experiencia de usuario. 

### ¿Cuál es el entorno de pruebas?

Para la correcta ejecución del proyecto, se plantea la ejecución de las siguientes herramientas y servicios: 

El equipo optó por la utilización de instancias en Google Cloud Plataform (GCP) para desplegar las aplicaciones, creando 3 instacías de computing engine: webserver, worker y servidor NFS; para este despliegue tambien se utilizo Cloud SQL para hostear la base de datos.

Según la documentación de Celery, cada worker puede procesar hasta 4 mensajes de forma predeterminada, se recomienda dejar la configuración por defecto para que no haya un desbalance en la ejecución de tareas en caso tal de programar varios workers. 

* [Celery - Workers](https://docs.celeryq.dev/en/latest/userguide/configuration.html#worker-prefetch-multiplier) 

En base a la documentación oficial de Google Cloud Platform, el equipo piensa seleccionar una máquina virtual con las siguientes características: 

* Referencia [Serie de máquina E2](https://cloud.google.com/compute/docs/general-purpose-machines?hl=es-419#e2-shared-core) 

Características máquina virtual: 

**Nombre:** E2 

**Región:** us-central1 (lowa) 

**Tipo de máquina:** e2-small (Número de CPUs = 2, Memoria = 2GB) 

**Sistema operativo:** Ubuntu Server 

Para la ejecución de las pruebas de carga, se lanzarán peticiones desde local con Apache Benchmarks, es decir, desde la computadora personal de cada miembro del equipo hacia la máquina virtual creada en GCP.

### ¿Cuáles son los criterios de aceptación? 

Definición de objetivos 

**Nota:** Las razones que representan cada objetivo planteado se ahondarán en la sección de los escenarios de pruebas 

Para las pruebas de carga, se busca evaluar tres aspectos que cumplan con lo siguiente: 

* El tiempo de respuesta obtenido cuando un usuario realice la petición de subir un vídeo al sistema no debe superar 1 segundo 

* El rendimiento para el procesamiento de archivos que estén en estado uploaded debe ser de 30 archivos por minuto 

* Aprovechar al máximo los recursos disponibles del sistema, para esto, se deben utilizar las dos CPU y memoria en un 90% 

* El procesamiento de los vídeos debe poderse realizar el 99% de las veces. 

 

### ¿Cuáles son los escenarios de prueba? 

**Consideraciones**

Se ejecutó en local el [script](https://github.com/dparejaUniandes/DSNube-MISW4204-2024-12/blob/develop/tester/readme) que permite realizar el procesamiento de un archivo de vídeo de tamaño 2 MB, este procesamiento tardó alrededor de 15 segundos en un sistema operativo Windows sin la ejecución de un contenedor docker, según la documentación de celery, se pueden ejecutar por defecto hasta 4 workers en simultáneo, esto significa que se podrían procesar alrededor de 4 archivos en 15 segundos, pero como son 2 CPU, esto se podría duplicar, es decir, se pueden procesar 8 archivos en 15 segundos, por lo que en un minuto se podrían procesar alrededor de 32 archivos, sin embargo, al ser una ejecución en la nube con contenedores docker y teniendo en cuenta que se debe almacenar como primera medida el archivo subido por el usuario en una carpeta, se debe enviar un mensaje a Redis y se debe almacenar una tarea y que la ejecución entre los diferentes contenedores puede llevar un tiempo adicional, se espera procesar 30 archivos por minuto. 

Dado que es necesario enviar el token de autenticación al momento de realizar la solicitud para subir un vídeo, es necesario primero registrarse, luego iniciar sesión para obtener el token de acceso y posteriormente enviar el vídeo con los parámetros requeridos, por cada petición recibida, se realizará el cargue del vídeo con los pasos anteriormente mencionados, esto se pretende lograr con un script intermediario que coordine el proceso, este script expondrá un nuevo endpoint que recibirá los datos para el inicio de sesión, de esta manera, con Apache Benchmarking se envían peticiones con un JSON que contenga la siguiente información: 

 
`{ `

`"username": "david22", `

`"password1": "12345dddA", `

`"password2": "12345dddA", `

`"email": "david@gmail.com" `

`} `

  

Teniendo en cuenta lo anterior, se pretende realizar cargas de 1000 solicitudes distribuidas de la siguiente manera: 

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

* [Cloud Monitoring](https://cloud.google.com/monitoring/?hl=es_419) 

### ¿Cuáles son los parámetros de configuración? 

Para lograr que la aplicación Flask en Python pueda recibir correctamente las peticiones con el despliegue en la nube de GCP, se debe considerar la instalación de la herramienta Gunicorn, esta herramienta la podemos integrar como se especifica en la documentación de GCP: 

* [Gunicorn GCP](https://cloud.google.com/run/docs/quickstarts/build-and-deploy/python?hl=es-419) 

En la sección de donde identificamos el entorno de pruebas, se menciona las características que debe poseer la máquina virtual, por lo que esta configuración se realizará directamente desde la interfaz gráfica provista por GCP para la gestión de servicios. 

* [Creación máquina virtual GCP](https://cloud.google.com/compute/docs/instances/create-start-instance?hl=es-419) 

Se hará uso de la herramienta Apache Benchmark para la obtención de métricas de capacidad de procesamiento y tiempo de respuesta, se siguen las instrucciones brindadas en el curso. 

* [Apache Benchmark](https://misovirtual.virtual.uniandes.edu.co/codelabs/tutorial-analisis-capacidad/index.html?index=..%2F..software-en-la-nube#6) 

Realizaremos las gráficas de los resultados arrojados por Apache Benchmark con Gnuplot, nos basaremos en las instrucciones que el curso nos suministra para tal fin. 

* [Gnuplot](https://misovirtual.virtual.uniandes.edu.co/codelabs/tutorial-analisis-capacidad/index.html?index=..%2F..software-en-la-nube#8) 

Para estar al tanto de las métricas de utilización, optaremos por utilizar el servicio de Cloud Monitoring de GCP, por lo cual necesitamos considerar la creación de paneles para la medición de memoria, CPU y disco. 

* [Paneles Cloud Monitoring GCP](https://cloud.google.com/monitoring/dashboards?hl=es-419)