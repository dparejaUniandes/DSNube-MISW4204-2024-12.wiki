# Análisis de resultados de pruebas de estrés con JMeter

Antes de analizar los resultados, es importante comentar que la anterior herramienta se vio limitada al momento de trabajar con el certificado SSL, el cual por defecto lo agrega GCP. Por consiguiente, como equipo tomamos la opción de cambiar la herramienta, experimentando con JMeter.

![image](https://github.com/dparejaUniandes/DSNube-MISW4204-2024-12/assets/6401129/d338b030-c3e7-49ea-ba97-9638432b0c4b)
Imagen 1. Nueva implementación del tester con JMeter.

## Observaciones sobre el ajuste en el tester:
* Se migró de Apache Benchmark (AB) a JMeter debido a las limitaciones de AB para manejar correctamente el certificado SSL proporcionado por GCP.
* JMeter ofrece una mayor flexibilidad y capacidad para realizar pruebas de carga en aplicaciones con certificados SSL.
* La nueva implementación en JMeter permite una configuración más precisa de las pruebas de carga, incluyendo la simulación de diferentes escenarios y la recopilación de métricas adicionales.

## Análisis de los resultados por endpoint:

![image](https://github.com/dparejaUniandes/DSNube-MISW4204-2024-12/assets/6401129/258c6b05-8b17-4b02-957c-699056dccfc9)

Imagen 2. Graficos comparativos versión 1 (anterior) y versión 2 (nueva implementación) de resultados generados por JMeter.

### **Carga de Video:**

### **Inicio de Sesión:**

### **Registro:**

![image](https://github.com/dparejaUniandes/DSNube-MISW4204-2024-12/assets/6401129/9935ed76-510f-42dc-adae-bba21d266c32)
Imagen 3. Grafico de mensajes para el procesamiento de los videos.
