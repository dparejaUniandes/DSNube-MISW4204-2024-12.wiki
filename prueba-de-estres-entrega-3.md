
![image](https://github.com/dparejaUniandes/DSNube-MISW4204-2024-12/assets/6401129/9464b454-79a1-41b4-92b0-723a521308a2)

Disponible: https://github.com/dparejaUniandes/DSNube-MISW4204-2024-12/blob/main/tester/comparison_time_per_request.png

1. Carga de video:
* En la implementación v1, se observa que la tasa de solicitudes por segundo (Requests per second) es significativamente mayor en comparación con la v2, que utiliza autoscaling, balanceador de carga y Google Cloud Storage. Esto se debe a que las pruebas para la v1 se realizaron en un entorno local (ya que teniamos error en el tester para este escenarios, no teníamos valores para este escenario en especifico), lo que generalmente proporciona un rendimiento más rápido debido a la falta de latencia de red y la sobrecarga adicional introducida por los componentes de la nube.
* Sin embargo, es importante tener en cuenta que las pruebas locales no reflejan con precisión el rendimiento en un entorno de producción real, donde la escalabilidad y la capacidad de manejar cargas variables son críticas.
* En la v2, se observa que la tasa de solicitudes por segundo es más baja en comparación con la v1, pero se mantiene relativamente estable a medida que aumenta el número de solicitudes y la concurrencia. Esto sugiere que la arquitectura de la v2, con autoscaling y balanceo de carga, puede manejar de manera más eficiente las cargas crecientes.
* Además, el tiempo por solicitud (Time per request) es mayor en la v2 en comparación con la v1, lo que se puede atribuir a la latencia adicional introducida por los componentes de la nube y la comunicación de red.
2. Inicio de sesión:
* Tanto en la v1 como en la v2, se observa que la tasa de solicitudes por segundo se mantiene relativamente estable a medida que aumenta el número de solicitudes y la concurrencia.
* El tiempo por solicitud es mayor en la v2 en comparación con la v1, lo que sugiere que la arquitectura de la nube introduce cierta sobrecarga adicional.
* Sin embargo, la v2 muestra una tasa de solicitudes por segundo más consistente y un tiempo por solicitud más estable en comparación con la v1, lo que indica una mejor capacidad para manejar cargas crecientes.
3. Registro:
* En la v1, se observa una tasa de solicitudes por segundo más alta en comparación con la v2, pero también una mayor variabilidad en el rendimiento a medida que aumenta la carga.
* La v2 muestra una tasa de solicitudes por segundo más estable y consistente, lo que sugiere una mejor capacidad para manejar cargas crecientes.
* El tiempo por solicitud es mayor en la v2 en comparación con la v1, lo que se puede atribuir a la sobrecarga adicional introducida por los componentes de la nube.

## Resultados de las pruebas de estrés:

1. Carga de video: La tasa de solicitudes por segundo se mantiene estable alrededor de 9 solicitudes por segundo, con un tiempo por solicitud que aumenta a medida que se incrementa la carga.
1. Inicio de sesión: La tasa de solicitudes por segundo se mantiene estable alrededor de 9 solicitudes por segundo, con un tiempo por solicitud que aumenta gradualmente con el aumento de la carga.
1. Registro: La tasa de solicitudes por segundo se mantiene estable alrededor de 8-9 solicitudes por segundo, con un tiempo por solicitud que aumenta a medida que se incrementa la carga.

### Factores a considerar:

1. Escalabilidad: GCP ofrece servicios de autoscaling y balanceo de carga que permiten que la aplicación se adapte automáticamente a las fluctuaciones en la demanda. Esto significa que la capacidad puede ajustarse dinámicamente según las necesidades, lo que brinda flexibilidad y eficiencia en el uso de recursos.
1. Almacenamiento: Al utilizar Google Cloud Storage para almacenar los videos, se aprovecha la escalabilidad y durabilidad del almacenamiento en la nube. Esto permite manejar grandes volúmenes de datos y garantiza la disponibilidad de los videos para los usuarios.
1. Tolerancia a fallos: GCP ofrece características de alta disponibilidad y redundancia, lo que significa que la aplicación puede seguir funcionando incluso si ocurren fallos en algunos componentes. Esto es crucial para garantizar la continuidad del servicio y evitar interrupciones para los usuarios.

![image](https://github.com/dparejaUniandes/DSNube-MISW4204-2024-12/assets/6401129/d0d0d373-de88-499e-bce9-e618efc8bd10)

### Análisis de capacidad:
Basándonos en los resultados de las pruebas de estrés, podemos hacer las siguientes observaciones sobre la capacidad de la "v2" en GCP:

* La aplicación puede manejar una carga de trabajo sostenida de alrededor de 9 solicitudes por segundo para la carga de video, el inicio de sesión y el registro. Esto proporciona una base para estimar la capacidad máxima de la aplicación.
* Gracias a las capacidades de autoscaling y balanceo de carga de GCP, la aplicación puede escalar automáticamente para manejar picos de tráfico y garantizar un rendimiento consistente. Esto permite que la aplicación se adapte a las fluctuaciones en la demanda sin comprometer la calidad del servicio.
* Aunque el rendimiento es aceptable, hay oportunidades para optimizarlo y mejorar los tiempos de respuesta, especialmente a medida que aumenta la carga. Se pueden explorar técnicas de optimización a nivel de implementación tecnica.

## Conclusiones
Como conclusión podemos decir que la v2, con su arquitectura mejorada que incluye autoscaling, balanceo de carga y almacenamiento en la nube, muestra una mayor estabilidad y consistencia en el manejo de cargas crecientes, aunque con cierta sobrecarga adicional en términos de tiempo por solicitud. Es fundamental considerar que la escalabilidad, la capacidad de manejar cargas variables y la tolerancia a fallos son aspectos críticos en un entorno de producción en la nube. La v2 parece estar mejor equipada para abordar estos desafíos, lo que la convierte en una opción más adecuada para un sistema en producción.