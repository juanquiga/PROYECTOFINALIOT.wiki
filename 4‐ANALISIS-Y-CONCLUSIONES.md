CONCLUSIONES

• El desarrollo del Challenge 3 permitió comprender de manera práctica la complejidad técnica que implica la implementación de arquitecturas IoT distribuidas en entornos reales, especialmente cuando intervienen múltiples dispositivos, protocolos de comunicación y plataformas de monitoreo remoto.

• Durante el proyecto se realizó el análisis de los requerimientos planteados en el documento guía, así como la planeación de una arquitectura basada en ESP32 y Raspberry Pi 5 orientada al monitoreo de calidad del aire mediante sensores ambientales, comunicación MQTT y procesamiento de información en tiempo real.

• A lo largo del desarrollo se lograron avances importantes en la fase de investigación, configuración inicial de servicios y pruebas parciales relacionadas con MQTT, SQLite, Python 3 y ejecución básica de componentes del dashboard Flask. Sin embargo, estos resultados correspondieron únicamente a validaciones parciales de algunos módulos individuales.

• El Challenge NO pudo ser completado en su totalidad. La integración final entre el ESP32, la Raspberry Pi 5, el broker MQTT y los servicios asociados no logró finalizarse correctamente debido a fallos técnicos críticos relacionados principalmente con la pérdida de conectividad del gateway Raspberry Pi 5.

• Uno de los principales problemas ocurrió durante la fase final de validación, cuando la Raspberry Pi 5 fue desconectada abruptamente de la fuente de alimentación sin ejecutar un apagado seguro del sistema operativo Linux. Posteriormente, el dispositivo presentó pérdida total de conectividad WiFi y fallos persistentes en el acceso remoto mediante SSH.

• Como consecuencia de este incidente técnico, no fue posible continuar con la validación integral de los servicios implementados ni completar la comunicación estable entre todos los componentes de la arquitectura IoT propuesta para el challenge.

• Durante múltiples intentos de recuperación se evidenciaron errores de conexión relacionados con pérdida de respuesta del host, cambios de direccionamiento IP y ausencia de acceso remoto, situación que afectó directamente el desarrollo de las pruebas finales y la consolidación funcional del sistema.

• Debido a estas limitaciones, no fue posible demostrar completamente la operación continua del gateway IoT, la automatización de alertas en tiempo real ni la integración total de todos los módulos solicitados en el reto académico.

• A pesar de no completar el challenge, el proyecto permitió adquirir conocimientos importantes relacionados con:
  
  ◦ Configuración básica de servicios Linux en entornos headless
  
  ◦ Implementación inicial de brokers MQTT con Mosquitto
  
  ◦ Comunicación IoT entre dispositivos distribuidos
  
  ◦ Manejo de bases de datos SQLite
  
  ◦ Desarrollo de scripts en Python para automatización
  
  ◦ Uso de Flask para dashboards locales
  
  ◦ Gestión de redes y conectividad en Raspberry Pi
  
  ◦ Arquitecturas Gateway IoT y Edge Computing

• El proceso también permitió identificar múltiples riesgos técnicos presentes en sistemas IoT reales, especialmente aquellos relacionados con:
  
  ◦ Dependencia de la estabilidad de red
  
  ◦ Administración de servicios Linux
  
  ◦ Gestión energética de dispositivos embebidos
  
  ◦ Persistencia de servicios tras reinicios inesperados
  
  ◦ Recuperación remota de dispositivos críticos
  
  ◦ Integración simultánea de hardware y software

• El equipo decidió documentar de manera transparente todas las limitaciones encontradas, los errores presentados y las pruebas realizadas durante el desarrollo, con el objetivo de evidenciar el proceso técnico llevado a cabo y demostrar el análisis realizado frente a los problemas identificados.

• Se concluye que, aunque el sistema no logró finalizarse completamente, el proyecto representó una experiencia importante de aprendizaje práctico sobre el desarrollo de soluciones IoT reales y permitió comprender las dificultades técnicas que pueden surgir durante la implementación de infraestructuras distribuidas de monitoreo inteligente.

• Finalmente, el proyecto queda registrado como un desarrollo parcialmente funcional, con múltiples componentes investigados y configurados, pero sin lograr el cumplimiento total de todos los requerimientos finales exigidos por el Challenge 3.