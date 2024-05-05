### ¿Cuál es el entorno de pruebas?

Para la correcta ejecución del proyecto, se plantea la ejecución de las siguientes herramientas y servicios: 

El equipo optó por la utilización de instancias en Google Cloud Plataform (GCP) para desplegar las aplicaciones, utilizando templates de las instancias ya creadas para crear grupos de autoscaling e implementando balanceadores de carga para repartir el consumo entre las instancias, se elimino el servidor NFS y se recurrio a implementar el servicio de Cloud Storage de GCP, esto significa que las instancias finales fueron Webserver y Worker.

* [Celery - Workers](https://docs.celeryq.dev/en/latest/userguide/configuration.html#worker-prefetch-multiplier) 

En base a la documentación oficial de Google Cloud Platform, el equipo piensa seleccionar una máquina virtual con las siguientes características: 

* Referencia [Serie de máquina E2](https://cloud.google.com/compute/docs/general-purpose-machines?hl=es-419#e2-shared-core) 

Características máquina virtual: 

**Nombre:** E2 

**Región:** us-central1 (lowa) 

**Tipo de máquina:** e2-small (Número de CPUs = 2, Memoria = 2GB) 

**Sistema operativo:** Ubuntu Server 

Para la ejecución de las pruebas de carga, se lanzarán peticiones desde local con Apache Benchmarks, es decir, desde la computadora personal de cada miembro del equipo hacia la máquina virtual creada en GCP.

Teniendo en cuenta lo anterior, se pretende realizar cargas de hasta 400 solicitudes distribuidas de la siguiente manera: 

* Inicialmente se envían cargas concurrentes de 10 peticiones, las cuales no deberían generar dificultades a la aplicación.
* Enviar cargas concurrentes de 50 peticiones, en donde se espera que algunos vídeos no se procesen pasado 1 minuto de procesamiento.
* Enviar cargas concurrentes de 100 peticiones, en esta prueba se espera que la aplicación no pueda procesar la totalidad de las peticiones. 
* Enviar cargas concurrentes de 200 peticiones, en esta prueba se espera que la aplicación no pueda procesar la totalidad de las peticiones. 
* Enviar cargas concurrentes de 300 peticiones, en esta prueba se espera que la aplicación no pueda procesar la totalidad de las peticiones. 
* Enviar cargas concurrentes de 400 peticiones, en esta prueba se espera que la aplicación no pueda procesar la totalidad de las peticiones.  

### Factores a considerar:

1. Escalabilidad: GCP ofrece servicios de autoscaling y balanceo de carga que permiten que la aplicación se adapte automáticamente a las fluctuaciones en la demanda. Esto significa que la capacidad puede ajustarse dinámicamente según las necesidades, lo que brinda flexibilidad y eficiencia en el uso de recursos.
1. Almacenamiento: Al utilizar Google Cloud Storage para almacenar los videos, se aprovecha la escalabilidad y durabilidad del almacenamiento en la nube. Esto permite manejar grandes volúmenes de datos y garantiza la disponibilidad de los videos para los usuarios.
1. Tolerancia a fallos: GCP ofrece características de alta disponibilidad y redundancia, lo que significa que la aplicación puede seguir funcionando incluso si ocurren fallos en algunos componentes. Esto es crucial para garantizar la continuidad del servicio y evitar interrupciones para los usuarios.

![image](https://github.com/dparejaUniandes/DSNube-MISW4204-2024-12/assets/6401129/d0d0d373-de88-499e-bce9-e618efc8bd10)

### Análisis de capacidad:
Basándonos en [los resultados de las pruebas de estrés](https://github.com/dparejaUniandes/DSNube-MISW4204-2024-12/wiki/prueba-de-estres-entrega-3), podemos hacer las siguientes observaciones sobre la capacidad de la "v2" en GCP:

* La aplicación puede manejar una carga de trabajo sostenida de alrededor de 9 solicitudes por segundo para la carga de video, el inicio de sesión y el registro. Esto proporciona una base para estimar la capacidad máxima de la aplicación.
* Gracias a las capacidades de autoscaling y balanceo de carga de GCP, la aplicación puede escalar automáticamente para manejar picos de tráfico y garantizar un rendimiento consistente. Esto permite que la aplicación se adapte a las fluctuaciones en la demanda sin comprometer la calidad del servicio.
* Aunque el rendimiento es aceptable, hay oportunidades para optimizarlo y mejorar los tiempos de respuesta, especialmente a medida que aumenta la carga. Se pueden explorar técnicas de optimización a nivel de implementación tecnica.

## Conclusiones
Como conclusión podemos decir que la v2, con su arquitectura mejorada que incluye autoscaling, balanceo de carga y almacenamiento en la nube, muestra una mayor estabilidad y consistencia en el manejo de cargas crecientes, aunque con cierta sobrecarga adicional en términos de tiempo por solicitud. Es fundamental considerar que la escalabilidad, la capacidad de manejar cargas variables y la tolerancia a fallos son aspectos críticos en un entorno de producción en la nube. La v2 parece estar mejor equipada para abordar estos desafíos, lo que la convierte en una opción más adecuada para un sistema en producción.