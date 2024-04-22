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
