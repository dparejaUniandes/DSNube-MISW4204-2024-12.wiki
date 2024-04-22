# Análisis de resultados de pruebas de estrés con Apache Benchmark

Se realizaron pruebas de carga utilizando Apache Benchmark para una aplicación que permite subir videos, comparando dos versiones de despliegue: la versión 1 (v1) corresponde al despliegue con Docker Compose en un entorno local, mientras que la versión 2 (v2) se refiere al despliegue en instancias de Google Cloud Platform (GCP) utilizando Network File System (NFS). A continuación, se presenta un análisis de los resultados obtenidos:

![image](https://github.com/dparejaUniandes/DSNube-MISW4204-2024-12/assets/6401129/48d21022-6b72-45b8-8220-1597c16c1387)

## Carga de video (v1)

- El rendimiento de la aplicación disminuye a medida que aumenta el número de solicitudes concurrentes.
- La tasa de solicitudes por segundo alcanza un máximo de 124.24 con 300 solicitudes concurrentes, pero luego disminuye a 101.45 con 400 solicitudes concurrentes.
- El tiempo por solicitud aumenta significativamente a medida que aumenta la concurrencia, llegando a 3942.827 ms con 400 solicitudes concurrentes.
- La tasa de transferencia se mantiene relativamente estable, oscilando entre 18.09 y 24.85 Kbytes/sec.

## Carga de video (v2)

- Se experimentaron problemas para ejecutar el comando AB contra la aplicación en la nube lo que impidío el análisis de los resultados.

## Inicio de sesión (v1)

- El rendimiento es generalmente bueno, con tasas de solicitudes por segundo que alcanzan los 842.90 con 300 solicitudes concurrentes.
- El tiempo por solicitud aumenta gradualmente con la concurrencia, pero se mantiene por debajo de 1 segundo, incluso con 400 solicitudes concurrentes.
- La tasa de transferencia es alta, alcanzando un máximo de 226.36 Kbytes/sec con 300 solicitudes concurrentes.

## Inicio de sesión (v2)

- El rendimiento es significativamente inferior en comparación con la v1.
- Las tasas de solicitudes por segundo son muy bajas, oscilando entre 3.68 y 9.79.
- Los tiempos por solicitud son extremadamente altos, llegando a 77181.401 ms con 400 solicitudes concurrentes.
- La tasa de transferencia es muy baja, con un máximo de 2.35 Kbytes/sec.

## Registro (v1)

- El rendimiento es generalmente bueno, con tasas de solicitudes por segundo que alcanzan los 456.24 con 100 solicitudes concurrentes.
- El tiempo por solicitud aumenta con la concurrencia, pero se mantiene por debajo de 1 segundo, incluso con 400 solicitudes concurrentes.
- La tasa de transferencia es alta, alcanzando un máximo de 135.00 Kbytes/sec con 100 solicitudes concurrentes.

## Registro (v2)

- El rendimiento es significativamente inferior en comparación con la v1.
- Las tasas de solicitudes por segundo son muy bajas, oscilando entre 2.50 y 12.17.
- Los tiempos por solicitud son extremadamente altos, llegando a 39966.703 ms con 100 solicitudes concurrentes.
- La tasa de transferencia es muy baja, con un máximo de 2.90 Kbytes/sec.

![image](https://github.com/dparejaUniandes/DSNube-MISW4204-2024-12/assets/6401129/2452d890-48cc-420a-8f9e-c75b313782bd)

## Conclusiones

Es importante tener en cuenta que el rendimiento en el entorno local (v1) era previsiblemente más rápido que en la nube (v2) debido a la ausencia de problemas de latencia. Sin embargo, el rendimiento de la v2 desplegada en instancias de GCP utilizando NFS es significativamente inferior en todas las áreas probadas, con tiempos de respuesta excesivamente largos y tasas de transferencia muy bajas.

Una posible área de mejora es la configuración y optimización de NFS, ya que puede ser un cuello de botella en el rendimiento de la aplicación en la nube, podria utilizarse una estrategia/tecnologia tipo CDN que puede tener impacto positivo tanto en la carga como en la descarga de los videos.

Además, es importante destacar que se experimentaron problemas al realizar las peticiones a la aplicación en la nube durante las pruebas de carga. Estos problemas deben ser identificados y resueltos para garantizar la estabilidad y el rendimiento de la aplicación en el entorno en la nube.




