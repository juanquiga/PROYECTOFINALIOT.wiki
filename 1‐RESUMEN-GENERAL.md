╔══════════════════════════════════════════════════════════════════════════════╗
║                   SISTEMA IoT DE MONITOREO DE CALIDAD DEL AIRE             ║
║                               SABANA CENTRO                                ║
║                     Challenge #3 — Internet de las Cosas                   ║
║                    Universidad de La Sabana · 2026-1                       ║
╠══════════════════════════════════════════════════════════════════════════════╣
║ Integrantes:                                                               ║
║ • Juan Quitian                                                             ║
║ • Nikol Carrillo                                                           ║
╚══════════════════════════════════════════════════════════════════════════════╝


╔══════════════════════════════════════════════════════════════════════════════╗
║ 1. RESUMEN GENERAL                                                         ║
╚══════════════════════════════════════════════════════════════════════════════╝

El proyecto desarrollado consiste en un sistema IoT distribuido para el
monitoreo de calidad del aire en la región Sabana Centro, utilizando
sensores ambientales conectados a un ESP32 y una Raspberry Pi 5 como
Gateway central.

La motivación principal nace debido a los altos índices de contaminación
atmosférica presentes en Colombia y específicamente en la Sabana de Bogotá,
donde múltiples estudios han evidenciado riesgos para la salud pública
relacionados con partículas PM2.5, PM10 y gases contaminantes.

La solución propuesta permite:

• Monitoreo ambiental en tiempo real
• Detección temprana de contaminación
• Generación automática de alertas
• Visualización local y remota de datos
• Integración con inteligencia artificial
• Escalabilidad mediante arquitectura IoT

El sistema implementa una arquitectura moderna basada en:

ESP32 → MQTT → Raspberry Pi → SQLite → Dashboard → Cloud → IA

Tecnologías principales:
• ESP32 WROOM-32
• Raspberry Pi 5
• MQTT (Mosquitto)
• SQLite
• Flask
• Ubidots
• Gemini API
• Wokwi

El objetivo general fue demostrar que es posible construir una solución
de monitoreo ambiental inteligente de bajo costo, escalable y aplicable
a entornos reales utilizando tecnologías IoT modernas.