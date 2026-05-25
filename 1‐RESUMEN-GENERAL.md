
 SECCIÓN 1. RESUMEN GENERAL, MOTIVACIÓN, JUSTIFICACIÓN Y ESTRUCTURA       
 DE LA DOCUMENTACIÓN       

Juan Quitian
Nikol Carrillo                                               


El presente proyecto corresponde al desarrollo de una solución basada en
Internet de las Cosas orientada al monitoreo inteligente de calidad del aire
en la región Sabana Centro, Cundinamarca. La solución fue desarrollada en el
marco del Challenge #3 de la asignatura Internet de las Cosas de la Facultad
de Ingeniería de la Universidad de La Sabana.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

OBJETIVO GENERAL DEL PROYECTO

Diseñar e implementar un sistema IoT capaz de medir, analizar y transmitir
en tiempo real variables ambientales críticas como material particulado,
gases contaminantes y variables meteorológicas, permitiendo generar alertas
tempranas locales y remotas para apoyar la toma de decisiones.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

PROBLEMÁTICA IDENTIFICADA

La contaminación atmosférica se ha convertido en una problemática crítica
para la salud pública en Colombia y especialmente en zonas cercanas a Bogotá
y la Sabana Centro.

Dentro de los principales riesgos identificados se encuentran:

• Incremento de enfermedades respiratorias.
• Aumento de problemas cardiovasculares.
• Exposición constante a material particulado PM2.5 y PM10.
• Presencia de gases contaminantes en zonas urbanas.
• Deterioro de calidad ambiental en zonas industriales.

Debido a esto, surge la necesidad de implementar soluciones IoT de bajo costo
que permitan monitoreo ambiental continuo y generación de alertas inteligentes.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

JUSTIFICACIÓN DEL PROYECTO

El proyecto busca aportar una solución tecnológica accesible, escalable y
de bajo costo que permita:

• Monitorear variables ambientales en tiempo real.
• Generar alertas “in situ” mediante alarmas físicas.
• Visualizar datos desde un tablero local y global.
• Implementar lógica inteligente de análisis ambiental.
• Facilitar toma de decisiones por autoridades.
• Aplicar conceptos reales de IoT y sistemas distribuidos.

Además, el sistema cumple los requerimientos establecidos en el documento
del Challenge #3 relacionados con:

• Uso de ESP32 como sistema embebido.
• Uso de Raspberry Pi como Gateway IoT.
• Comunicación mediante protocolo MQTT.
• Uso de SQLite para almacenamiento local.
• Visualización local y remota.
• Integración con Inteligencia Artificial.
• Uso de alarmas físicas y notificaciones.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

TECNOLOGÍAS UTILIZADAS

Hardware principal:

• ESP32 DevKit V1.
• Raspberry Pi 5.
• Sensores ambientales.
• Buzzer y LED de alerta.
• Red WiFi WLAN.

Software y servicios:

• Arduino IDE.
• Python 3.
• Flask.
• Mosquitto MQTT Broker.
• SQLite.
• FreeRTOS.
• APIs de Inteligencia Artificial.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

ESTRUCTURA GENERAL DE LA DOCUMENTACIÓN

La documentación técnica fue organizada en diferentes secciones:

1. Resumen general y motivación.
2. Arquitectura y solución propuesta.
3. Configuración experimental y resultados.
4. Autoevaluación del protocolo de pruebas.
5. Conclusiones y trabajo futuro.
6. Anexos técnicos y código fuente.
7. Evidencias de validación y simulación.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

ENFOQUE INGENIERIL DEL PROYECTO

Durante el desarrollo del sistema se aplicaron principios relacionados con:

• Arquitecturas IoT distribuidas.
• Sistemas embebidos.
• Redes y protocolos MQTT.
• Bases de datos locales.
• Automatización de alertas.
• Procesamiento concurrente mediante hilos.
• Integración con Inteligencia Artificial.
• Validación experimental y análisis de fallos.

El proyecto fue desarrollado considerando restricciones técnicas, económicas,
temporales y operativas presentes durante el Challenge académico.