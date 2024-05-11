# Análisis de resultados de pruebas de estrés con Apache Benchmark

Antes de analizar los resultados, es importante tener en cuenta que el cambio en la función de prueba de carga podría haber afectado significativamente los resultados, especialmente en la carga de videos. 

![image](https://github.com/dparejaUniandes/DSNube-MISW4204-2024-12/assets/6401129/d5e407b3-fe1c-40e9-a79d-0f6481b6b5c2)
Imagen 1. Nueva implementación en tester de AB.

## Observaciones sobre el ajuste en el tester:
* Se realizó un ajuste en la función run_load_test para manejar correctamente la carga de archivos de video en las pruebas de carga.
* En la versión anterior, no se estaba cargando el archivo de video de manera adecuada, lo cual afectaba los resultados de las pruebas.
* Además, se detectó que Apache Benchmark (AB) no estaba considerando los errores 400 como fallos, lo que también influía en los resultados obtenidos.

## Análisis de los resultados por endpoint:

![image](https://github.com/dparejaUniandes/DSNube-MISW4204-2024-12/assets/6401129/258c6b05-8b17-4b02-957c-699056dccfc9)

Imagen 2. Graficos comparativos versión 1 (anterior) y versión 2 (nueva implementación) de resultados generados por AB.

### **Carga de Video:**

1. En la versión anterior, se observa que la aplicación podía manejar hasta 400 solicitudes concurrentes, con una tasa de solicitudes por segundo que oscilaba entre 5.77 y 9.43.
1. Aclarando que fue mejorado el tester y para esta versión el video se esta enviado correctamente, en la versión nueva, se evidencia una disminución significativa en el rendimiento (como era de esperarse). La tasa de solicitudes por segundo se reduce drásticamente, llegando a valores entre 0.35 y 0.40.
1. A partir de 200 solicitudes concurrentes, la plataforma experimentó errores y no pudo procesar las solicitudes correctamente.
1. Esto sugiere que la carga de video es un proceso que consume muchos recursos y que la aplicación tiene dificultades para manejar altas cargas de trabajo en este endpoint.


### **Inicio de Sesión:**

1. En la versión nueva, se observa una ligera disminución en el rendimiento, pero aún se mantienen tasas de solicitudes por segundo aceptables, entre 4.74 y 9.29.
1. A medida que aumenta el número de solicitudes concurrentes, se evidencia un incremento en el tiempo por solicitud, llegando a valores superiores a 60 segundos con 300 y 400 solicitudes concurrentes.
1. En ambas versiones, el rendimiento se mantiene estable hasta cierto punto, pero a medida que aumenta la concurrencia, el tiempo por solicitud aumenta considerablemente. Sin embargo, en la versión nueva, se observa una mayor variabilidad en los resultados, lo que puede indicar una mayor sensibilidad a la carga.


### **Registro:**

1. En la versión anterior, la aplicación mostraba un rendimiento estable, con tasas de solicitudes por segundo entre 6.08 y 9.12.
1. En la versión nueva, se observa una mejora en el rendimiento con cargas de trabajo más bajas (10 y 50 solicitudes concurrentes), pero a medida que aumenta la concurrencia, el rendimiento disminuye.
1. A partir de 400 solicitudes concurrentes, se observa una disminución en la tasa de solicitudes por segundo y un aumento en el tiempo por solicitud.


![image](https://github.com/dparejaUniandes/DSNube-MISW4204-2024-12/assets/6401129/6bb3ecfa-6039-40fc-92e4-36fb8e160b6d)
Imagen 3. Graficos de consumo grupo de auto scaling del worker, donde se evidencia el limite superior para auto scaling de 400 mensajes.

![image](https://github.com/dparejaUniandes/DSNube-MISW4204-2024-12/assets/6401129/3f9bbedc-dbf0-48d3-92ba-ec807abb9dbb)
Imagen 4. Grafico de consumo grupo de auto scaling del webserver.

## Conclusiones:

* La carga de video es el endpoint más crítico en términos de rendimiento.
* Tanto el inicio de sesión como el registro muestran un rendimiento aceptable en general, pero se evidencia una disminución en el rendimiento a medida que aumenta la concurrencia. Se sugiere realizar pruebas adicionales y ajustes en la aplicación para mejorar su escalabilidad en estos endpoints.
* Es necesario realizar un análisis más detallado de los errores encontrados durante las pruebas, especialmente en la carga de video y el registro con altas cargas de trabajo, para identificar y solucionar los cuellos de botella y problemas de rendimiento.