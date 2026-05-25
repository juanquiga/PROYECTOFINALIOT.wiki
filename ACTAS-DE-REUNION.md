ACTAS DE REUNIÓN — CHALLENGE IoT CALIDAD DEL AIRE

Integrantes:
• Nikol Carrillo
• Juan Quitian

════════════════════════════════════════════════════════════

ACTA DE REUNIÓN N° 1

Fecha:
05 de mayo de 2026

Hora:
4:00 PM – 6:00 PM

Tema:
Inicio del Challenge IoT y análisis de requerimientos

Objetivos de la reunión:
• Analizar el documento oficial del Challenge IoT.
• Comprender los requerimientos técnicos y funcionales.
• Definir la arquitectura inicial del sistema.
• Distribuir responsabilidades entre los integrantes.

Temas tratados:
• Se realizó lectura completa y análisis técnico del challenge relacionado con monitoreo de calidad del aire.
• Se identificaron los principales requerimientos:
  ○ Uso obligatorio de ESP32.
  ○ Uso de Raspberry Pi como Gateway.
  ○ Comunicación mediante protocolo MQTT.
  ○ Base de datos local.
  ○ Dashboard local y remoto.
  ○ Integración IoT.
  ○ Programación concurrente.
  ○ Implementación de inteligencia artificial.
• Se planteó inicialmente utilizar:
  ○ ESP32 DevKit v1.
  ○ Raspberry Pi 5.
  ○ Mosquitto MQTT.
  ○ SQLite.
  ○ Flask.
  ○ Ubidots.
• Se discutieron posibles sensores ambientales para medir:
  ○ PM2.5.
  ○ PM10.
  ○ Temperatura.
  ○ Humedad.
  ○ Calidad del aire.
• Se acordó trabajar la Raspberry Pi completamente por terminal Linux sin entorno gráfico.

Conclusiones:
• El equipo comprendió el alcance general del proyecto.
• Se estableció una planificación preliminar de trabajo.
• Se inició investigación individual de tecnologías.

Compromisos:
• Investigar MQTT.
• Preparar entorno Raspberry Pi.
• Revisar programación ESP32.
• Analizar sensores compatibles.

════════════════════════════════════════════════════════════

ACTA DE REUNIÓN N° 2

Fecha:
08 de mayo de 2026

Hora:
5:00 PM – 7:00 PM

Tema:
Diseño de arquitectura IoT y flujo de comunicación

Objetivos:
• Diseñar la arquitectura lógica del sistema.
• Definir el flujo de datos entre dispositivos.
• Establecer tópicos MQTT.

Temas tratados:
• Se diseñó la arquitectura principal:
  ○ ESP32 como dispositivo IoT.
  ○ Raspberry Pi 5 como Gateway.
  ○ Mosquitto como broker MQTT.
  ○ SQLite para persistencia de datos.
  ○ Flask como dashboard local.
  ○ Ubidots como dashboard cloud.
• Se definieron tópicos MQTT:
  ○ iot/aire/pm25
  ○ iot/aire/pm10
  ○ iot/aire/temperatura
  ○ iot/aire/humedad
  ○ iot/alarma/control
• Se discutió el uso de FreeRTOS para programación concurrente en ESP32.
• Se propuso integrar APIs de inteligencia artificial para recomendaciones automáticas.

Conclusiones:
• La arquitectura cumplía conceptualmente los requisitos del challenge.
• Se definió el flujo de comunicación IoT.

Compromisos:
• Instalar Raspberry Pi OS.
• Configurar entorno Python.
• Preparar pruebas MQTT.

════════════════════════════════════════════════════════════

ACTA DE REUNIÓN N° 3

Fecha:
11 de mayo de 2026

Hora:
3:00 PM – 6:00 PM

Tema:
Configuración inicial Raspberry Pi y entorno Linux

Objetivos:
• Configurar Raspberry Pi 5.
• Habilitar acceso remoto SSH.
• Instalar dependencias necesarias.

Temas tratados:
• Instalación Raspberry Pi OS.
• Configuración inicial mediante terminal Linux.
• Habilitación SSH.
• Configuración inicial de red WiFi.
• Instalación de:
  ○ Python3.
  ○ Mosquitto.
  ○ SQLite.
  ○ Flask.
  ○ Librerías MQTT.
• Verificación inicial de conectividad.

Conclusiones:
• La Raspberry Pi logró conectarse inicialmente a la red.
• SSH funcionó correctamente durante las primeras pruebas.
• El entorno base del Gateway quedó parcialmente listo.

Compromisos:
• Configurar Mosquitto.
• Crear scripts Python iniciales.
• Validar MQTT.

════════════════════════════════════════════════════════════

ACTA DE REUNIÓN N° 4

Fecha:
14 de mayo de 2026

Hora:
4:00 PM – 7:00 PM

Tema:
Configuración MQTT y almacenamiento local

Objetivos:
• Configurar broker MQTT.
• Crear estructura SQLite.
• Implementar lógica Gateway.

Temas tratados:
• Configuración Mosquitto MQTT.
• Creación de usuarios y autenticación.
• Diseño de base de datos SQLite.
• Desarrollo inicial de gateway.py.
• Diseño de lógica de alertas ambientales.
• Pruebas iniciales de publicación y suscripción MQTT.

Conclusiones:
• MQTT presentó funcionamiento parcial.
• SQLite quedó estructurado correctamente.
• Se avanzó en la lógica principal del sistema.

Compromisos:
• Continuar integración ESP32.
• Desarrollar dashboard Flask.
• Validar almacenamiento de datos.

════════════════════════════════════════════════════════════

ACTA DE REUNIÓN N° 5

Fecha:
17 de mayo de 2026

Hora:
2:00 PM – 6:00 PM

Tema:
Programación ESP32 y dashboard local

Objetivos:
• Programar tareas concurrentes ESP32.
• Implementar dashboard Flask.
• Continuar integración del sistema.

Temas tratados:
• Programación FreeRTOS en ESP32.
• Lectura conceptual de sensores ambientales.
• Configuración de publicación MQTT.
• Desarrollo inicial dashboard Flask.
• Configuración de rutas API.
• Diseño conceptual de integración Ubidots.

Conclusiones:
• El ESP32 logró ejecutar parcialmente tareas concurrentes.
• Flask quedó estructurado como dashboard local.
• Se realizaron pruebas parciales de comunicación.

Compromisos:
• Continuar integración total.
• Validar pruebas finales.
• Realizar pruebas de estabilidad.

════════════════════════════════════════════════════════════

ACTA DE REUNIÓN N° 6

Fecha:
20 de mayo de 2026

Hora:
5:00 PM – 8:00 PM

Tema:
Pruebas integrales y validación del Gateway

Objetivos:
• Validar arquitectura completa.
• Ejecutar pruebas finales.
• Integrar módulos pendientes.

Temas tratados:
• Pruebas de conexión MQTT.
• Validación SSH.
• Revisión de servicios Linux.
• Verificación Flask y SQLite.
• Integración conceptual IA.
• Monitoreo de conectividad Raspberry Pi.

Problemas identificados:
• Se detectaron fallos de estabilidad de red.
• La Raspberry Pi presentó problemas de reconexión WiFi.
• Algunos servicios dejaron de responder correctamente.

Conclusiones:
• El sistema comenzó a presentar problemas de estabilidad.
• Fue necesario iniciar diagnóstico técnico.

Compromisos:
• Revisar NetworkManager.
• Verificar configuración WiFi.
• Continuar recuperación de servicios.

════════════════════════════════════════════════════════════

ACTA DE REUNIÓN N° 7

Fecha:
22 de mayo de 2026

Hora:
6:00 PM – 10:00 PM

Tema:
Fallo crítico de conectividad Raspberry Pi

Objetivos:
• Recuperar conectividad Gateway.
• Diagnosticar problema SSH.
• Continuar pruebas finales.

Temas tratados:
• La Raspberry Pi fue desconectada abruptamente de la corriente sin apagado seguro.
• Después del reinicio:
  ○ Perdió conectividad WiFi.
  ○ No respondió mediante SSH.
  ○ No respondió dentro de la red local.
• Se realizaron múltiples intentos de recuperación:
  ○ Verificación IP.
  ○ Búsqueda DHCP.
  ○ Revisión NetworkManager.
  ○ Reconexión WiFi.
  ○ Validación SSH.
  ○ Diagnóstico interfaces de red.
• Se obtuvieron errores:
  ○ Connection timed out.
• Se intentó localizar una nueva dirección IP mediante herramientas de red.

Conclusiones:
• No fue posible recuperar completamente la conectividad.
• El Gateway quedó inaccesible remotamente.
• El challenge comenzó a verse comprometido funcionalmente.

Compromisos:
• Documentar el incidente técnico.
• Continuar diagnóstico.
• Registrar evidencias de error.

════════════════════════════════════════════════════════════

ACTA DE REUNIÓN N° 8

Fecha:
24 de mayo de 2026

Hora:
3:00 PM – 7:00 PM

Tema:
Cierre del proyecto y documentación final

Objetivos:
• Finalizar documentación.
• Registrar dificultades técnicas.
• Organizar informe final.

Temas tratados:
• Se realizó documentación detallada del fallo de conectividad.
• Se registraron:
  ○ Errores SSH.
  ○ Problemas de red.
  ○ Limitaciones del Gateway.
  ○ Evidencias de pruebas realizadas.
• Se analizaron posibles causas raíz:
  ○ Desconexión abrupta de energía.
  ○ Fallos NetworkManager.
  ○ Cambio IP DHCP.
  ○ Pérdida de configuración de red.
• Se plantearon mejoras futuras:
  ○ IP estática.
  ○ UPS.
  ○ Reinicio automático de servicios.
  ○ Backups de configuración.
  ○ Reconexión automática WiFi.
• Se concluyó que no fue posible completar funcionalmente el challenge debido a las fallas críticas de conectividad de la Raspberry Pi.

Conclusiones:
• El proyecto no logró completarse funcionalmente.
• El equipo adquirió conocimientos importantes relacionados con:
  ○ IoT.
  ○ MQTT.
  ○ Linux.
  ○ ESP32.
  ○ Raspberry Pi.
  ○ Diagnóstico de redes.
  ○ Troubleshooting.
• Se documentó técnicamente todo el proceso y los problemas encontrados.

Compromisos:
• Entregar documentación final.
• Organizar evidencias.
• Preparar sustentación académica.