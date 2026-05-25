
 2. SOLUCIÓN PROPUESTA                                                      


La arquitectura del sistema fue dividida en tres capas principales para
garantizar modularidad, escalabilidad y facilidad de mantenimiento.


CAPA 1 — PERCEPCIÓN


Esta capa está conformada por los sensores ambientales y el ESP32.

Sensores utilizados:
• MQ-135 → detección de gases contaminantes
• GP2Y1010AU → detección de partículas PM2.5
• DHT22 → temperatura y humedad
• BMP280 → presión atmosférica

El ESP32 realiza:
• Lectura periódica de sensores
• Procesamiento de datos
• Cálculo del AQI
• Activación de alertas físicas
• Publicación MQTT

El sistema utiliza FreeRTOS con multitarea:
• Core 0 → sensado ambiental
• Core 1 → comunicación MQTT


CAPA 2 — GATEWAY IoT


La Raspberry Pi 5 funciona como núcleo central del sistema.

Funciones principales:
• Broker MQTT Mosquitto
• Procesamiento de mensajes
• Almacenamiento SQLite
• Dashboard Flask
• Comunicación con Ubidots
• Integración IA Gemini

El Gateway recibe los datos desde el ESP32 mediante MQTT y posteriormente:
1. Valida la información
2. Almacena registros históricos
3. Genera visualizaciones
4. Envía información a la nube
5. Consulta recomendaciones IA


CAPA 3 — CLOUD E INTELIGENCIA ARTIFICIAL


Ubidots fue utilizado para:
• Dashboard global
• Visualización remota
• Widgets en tiempo real
• Históricos ambientales
• Alertas automáticas

Gemini API fue integrada como módulo IA para:
• Predicción de tendencias
• Recomendaciones ambientales
• Interpretación contextual
• Soporte a decisiones

Ejemplo:
La IA podía detectar aumentos progresivos de PM2.5 y recomendar alertas
preventivas para población sensible antes de alcanzar niveles críticos.