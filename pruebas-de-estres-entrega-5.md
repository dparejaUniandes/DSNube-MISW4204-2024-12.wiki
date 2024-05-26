# Análisis de resultados de pruebas de estrés con JMeter

Antes de analizar los resultados, es importante comentar que la anterior herramienta se vio limitada al momento de trabajar con el certificado SSL, el cual por defecto lo agrega GCP. Por consiguiente, como equipo tomamos la opción de cambiar la herramienta, experimentando con JMeter.

![image](https://github.com/dparejaUniandes/DSNube-MISW4204-2024-12/assets/6401129/d338b030-c3e7-49ea-ba97-9638432b0c4b)
Imagen 1. Nueva implementación del tester con JMeter.

## Observaciones sobre el ajuste en el tester:
* Se migró de Apache Benchmark (AB) a JMeter debido a las limitaciones de AB para manejar correctamente el certificado SSL proporcionado por GCP.
* JMeter ofrece una mayor flexibilidad y capacidad para realizar pruebas de carga en aplicaciones con certificados SSL.
* La nueva implementación en JMeter permite una configuración más precisa de las pruebas de carga, incluyendo la simulación de diferentes escenarios y la recopilación de métricas adicionales.

## Análisis de los resultados por endpoint:

![image](https://github.com/dparejaUniandes/DSNube-MISW4204-2024-12/assets/6401129/ee50a916-a77d-4459-b75a-62175a87b127)

Imagen 2. Graficos comparativos versión 1 (anterior) y versión 2 (nueva implementación) de resultados generados por JMeter.

### **Carga de Video:**
* Se observa una mejora significativa en el rendimiento de carga de video en comparación con la versión anterior. La tasa de solicitudes por segundo aumentó considerablemente, pasando de un rango de 0.35 a 0.40 a un rango de 8.12 a 298.92.
* Los tiempos de respuesta se mantienen relativamente estables, con un ligero aumento a medida que se incrementa la concurrencia, pero aún así son mucho menores en comparación con la versión anterior.

### **Inicio de Sesión:**
* Los tiempos de respuesta se mantuvieron consistentemente bajos, con un leve incremento a medida que aumentaba la concurrencia, pero manteniéndo se por debajo de los 130 ms incluso con altas cargas de trabajo.
* La capacidad de manejar altos niveles de concurrencia sin degradación del rendimiento indica una mejora en la escalabilidad de este endpoint.

### **Registro:**

* Los tiempos de respuesta se mantuvieron relativamente bajos, con un leve aumento a medida que se incrementaba la concurrencia, pero manteniéndose por debajo de los 300 ms incluso con altas cargas de trabajo.
* La aplicación ahora es capaz de manejar un mayor número de solicitudes concurrentes de registro sin experimentar degradación significativa en el rendimiento.

# Conclusiones

* La migración de la aplicación a la nueva arquitectura en GCP utilizando servicios como Cloud Run, Cloud SQL, Cloud Storage y Cloud Pub/Sub ha resultado en mejoras significativas en el rendimiento y la escalabilidad.
* El endpoint de carga de video, que anteriormente era el más crítico en términos de rendimiento, ahora es capaz de manejar cargas de trabajo mucho más altas sin experimentar errores.
* Los endpoints de inicio de sesión y registro también muestran una mejora en el rendimiento, con tasas de solicitudes por segundo más altas y tiempos de respuesta bajos, incluso con altos niveles de concurrencia.
