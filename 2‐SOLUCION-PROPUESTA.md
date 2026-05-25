
 SECCIÓN 2. SOLUCIÓN PROPUESTA                                            


La solución propuesta fue diseñada utilizando una arquitectura distribuida
basada en Internet de las Cosas, permitiendo adquisición, procesamiento,
almacenamiento y visualización de datos ambientales en tiempo real.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

ARQUITECTURA GENERAL DEL SISTEMA

El sistema está compuesto por tres niveles principales:

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

NIVEL 1 — DISPOSITIVO IoT

Implementado utilizando un ESP32 DevKit V1.

Funciones principales:

• Lectura de sensores ambientales.
• Procesamiento local de variables.
• Publicación MQTT.
• Activación de alarmas físicas.
• Visualización local mediante servidor web.

Variables monitoreadas:

• PM2.5.
• PM10.
• Temperatura.
• Humedad.
• Presión atmosférica.
• Gases contaminantes.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

NIVEL 2 — GATEWAY IoT

Implementado sobre Raspberry Pi 5.

Funciones principales:

• Recepción de datos MQTT.
• Ejecución de Mosquitto Broker.
• Almacenamiento local en SQLite.
• Lógica de fusión de señales.
• Integración con Inteligencia Artificial.
• Dashboard local mediante Flask.
• Retransmisión hacia plataforma IoT global.

La Raspberry Pi fue operada completamente mediante terminal Linux y acceso SSH.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

NIVEL 3 — PLATAFORMA IoT GLOBAL

Funciones:

• Visualización remota desde cualquier ubicación.
• Monitoreo histórico.
• Acceso para autoridades.
• Gestión de alertas globales.
• Análisis remoto de datos ambientales.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

COMUNICACIÓN MQTT

El protocolo MQTT fue seleccionado debido a:

• Bajo consumo de recursos.
• Alta eficiencia para IoT.
• Comunicación en tiempo real.
• Facilidad de integración.
• Arquitectura Publisher/Subscriber.

Flujo de comunicación:

ESP32 → Mosquitto → Raspberry Pi → Plataforma IoT

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

ALMACENAMIENTO LOCAL

La Raspberry Pi almacena los datos en SQLite antes de transmitirlos hacia
la nube, cumpliendo con las restricciones establecidas en el documento.

Ventajas de SQLite:

• Bajo consumo de recursos.
• Fácil integración.
• Operación local.
• Almacenamiento histórico.
• Consultas rápidas.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

LÓGICA DE FUSIÓN DE SEÑALES

Uno de los componentes más importantes del sistema corresponde al análisis
conjunto de múltiples variables ambientales para generar alertas inteligentes.

Ejemplos de reglas implementadas:

• PM2.5 alto + humedad elevada = riesgo crítico.
• Gases contaminantes altos = alerta inmediata.
• Incremento simultáneo de partículas y temperatura = alerta ambiental.

Niveles de alerta definidos:

• Bajo.
• Medio.
• Alto.
• Crítico.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

ALARMAS “IN SITU”

El sistema incorpora:

• Buzzer de alerta sonora.
• LED indicador visual.
• Visualización local de variables.
• Activación automática ante riesgo crítico.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SERVIDOR WEB LOCAL

El ESP32 incorpora un servidor web embebido accesible desde la WLAN local.

Funciones:

• Visualización de variables en tiempo real.
• Consulta de alertas.
• Estado del sistema.
• Acceso desde navegador web.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

INTEGRACIÓN CON INTELIGENCIA ARTIFICIAL

El sistema contempla integración con APIs externas de IA para:

• Generación de recomendaciones.
• Predicción de condiciones ambientales.
• Clasificación de riesgo.
• Apoyo a autoridades ambientales.

Herramientas consideradas:

• ChatGPT.
• Gemini.
• Claude.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SEGURIDAD DEL SISTEMA

Medidas planteadas:

• Usuarios y contraseñas MQTT.
• Protección de servicios Flask.
• Restricción de acceso local.
• Control de autenticación básica.