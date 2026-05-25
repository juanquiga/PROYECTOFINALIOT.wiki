CONCLUSIONES

• El desarrollo del proyecto permitió comprender de manera práctica los conceptos fundamentales relacionados con arquitecturas IoT, protocolos de comunicación MQTT, administración de servicios Linux y sistemas embebidos utilizando ESP32 y Raspberry Pi 5.

• Durante el proceso se realizó la planeación completa de una solución IoT orientada al monitoreo de calidad del aire, definiendo componentes de hardware, estructura de comunicación, almacenamiento local, integración cloud y posibles mecanismos de alertas inteligentes.

• El proyecto permitió fortalecer conocimientos relacionados con:
  ○ Configuración de redes IoT.
  ○ Administración Linux por terminal.
  ○ Configuración de Mosquitto MQTT.
  ○ Programación en Python y ESP32.
  ○ Bases de datos SQLite.
  ○ Comunicación entre dispositivos embebidos.
  ○ Servicios systemd.
  ○ Arquitecturas Gateway.
  ○ Automatización de procesos.

• Se diseñó una arquitectura funcional donde el ESP32 actuaría como dispositivo de adquisición de datos ambientales y la Raspberry Pi 5 como Gateway central encargado de procesamiento, almacenamiento y transmisión de información hacia servicios externos.

• También se planteó la integración de inteligencia artificial mediante APIs externas con el objetivo de generar recomendaciones automáticas basadas en los niveles de contaminación detectados por los sensores ambientales.

• A nivel académico, el challenge permitió comprender la importancia de la interoperabilidad entre hardware, software, redes y servicios cloud dentro de soluciones IoT modernas.

• Sin embargo, durante la etapa de implementación y validación final se presentaron múltiples inconvenientes técnicos relacionados con la conectividad y estabilidad del entorno de trabajo, especialmente en la Raspberry Pi 5 utilizada como Gateway principal.

• El principal problema ocurrió después de una desconexión abrupta de la alimentación eléctrica de la Raspberry Pi sin realizar previamente un apagado seguro mediante terminal Linux, situación que afectó el funcionamiento normal de los servicios de red del sistema operativo.

• Posteriormente, la Raspberry Pi dejó de responder correctamente dentro de la red local, impidiendo el acceso remoto mediante SSH y generando errores constantes de tipo “Connection timed out” durante los intentos de conexión desde los equipos del grupo.

• El equipo realizó distintos procedimientos de diagnóstico y recuperación relacionados con:
  ○ Verificación de conectividad.
  ○ Búsqueda de nuevas direcciones IP.
  ○ Reinicio de servicios de red.
  ○ Reconfiguración WiFi.
  ○ Validación de interfaces de red.
  ○ Pruebas SSH.
  ○ Revisión de configuración NetworkManager.

• A pesar de los intentos realizados, no fue posible recuperar completamente la conectividad de la Raspberry Pi dentro del tiempo disponible para la entrega del challenge, lo que impidió ejecutar de forma integral la arquitectura IoT planteada inicialmente.

• Debido a esta situación, el challenge no pudo completarse funcionalmente en su totalidad ni demostrarse completamente en ambiente real de ejecución.

• No obstante, el proceso permitió identificar problemáticas reales presentes en entornos IoT relacionados con:
  ○ Tolerancia a fallos.
  ○ Dependencia de conectividad.
  ○ Administración de sistemas Linux.
  ○ Persistencia de servicios.
  ○ Recuperación ante errores de infraestructura.

• El incidente evidenció la importancia de implementar mecanismos preventivos en futuros proyectos, tales como:
  ○ Configuración de IP estática.
  ○ Reinicio automático de servicios críticos.
  ○ Protección eléctrica mediante UPS.
  ○ Backups de configuración.
  ○ Monitoreo remoto de disponibilidad.
  ○ Políticas de apagado seguro.

• Aunque no fue posible finalizar completamente el challenge, el trabajo desarrollado permitió adquirir experiencia práctica en el diseño de soluciones IoT y en el análisis técnico de problemas reales de infraestructura y conectividad.

• Finalmente, el proyecto permitió comprender que el desarrollo de sistemas IoT no depende únicamente de la programación de dispositivos, sino también de la estabilidad de red, administración adecuada de hardware y capacidad de diagnóstico frente a fallos inesperados dentro de arquitecturas distribuidas.