
 SECCIÓN 3. CONFIGURACIÓN EXPERIMENTAL, RESULTADOS Y ANÁLISIS             


La fase experimental estuvo orientada a validar el funcionamiento modular
del sistema IoT y verificar el cumplimiento de los requerimientos definidos
en el Challenge #3.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

PRUEBAS REALIZADAS EN EL ESP32

Inicialmente se realizaron pruebas relacionadas con:

• Programación del microcontrolador.
• Conectividad WiFi.
• Lectura básica de sensores.
• Publicación MQTT.
• Ejecución concurrente mediante FreeRTOS.
• Activación de alarmas físicas.

Resultados obtenidos:

• El ESP32 logró conectarse correctamente a la WLAN.
• Se realizaron publicaciones MQTT exitosas.
• Se validó el funcionamiento concurrente de tareas.
• El buzzer y LED respondían correctamente a alertas.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

PRUEBAS EN RASPBERRY PI 5

La Raspberry Pi fue configurada como Gateway IoT utilizando únicamente
terminal Linux y acceso remoto SSH.

Servicios implementados:

• Mosquitto Broker.
• SQLite.
• Python 3.
• Flask.
• Scripts MQTT.
• Lógica de alertas.

Resultados alcanzados:

• Recepción correcta de mensajes MQTT.
• Suscripción exitosa a tópicos.
• Inserción de registros en SQLite.
• Ejecución parcial del dashboard Flask.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

VALIDACIÓN DEL ALMACENAMIENTO LOCAL

Se realizaron pruebas relacionadas con:

• Creación automática de tablas SQLite.
• Inserción de mediciones ambientales.
• Consultas SQL.
• Recuperación de registros históricos.

Estas pruebas permitieron validar el requisito del documento relacionado
con almacenamiento local previo a transmisión hacia la nube.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

VALIDACIÓN DEL DASHBOARD LOCAL

Se desarrolló un dashboard básico utilizando Flask.

Funciones implementadas:

• Visualización de variables ambientales.
• Consulta de alertas.
• Monitoreo local desde navegador.
• Acceso mediante red WLAN.

Aunque el dashboard no alcanzó una versión completamente final debido a
problemas posteriores de conectividad, gran parte de la estructura funcional
sí fue desarrollada y validada parcialmente.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

VALIDACIÓN DE LA LÓGICA DE ALERTAS

La lógica de fusión de señales permitió:

• Clasificar niveles de riesgo ambiental.
• Activar alarmas físicas automáticamente.
• Detectar condiciones críticas.
• Generar alertas inteligentes.

Ejemplos evaluados:

• PM2.5 elevado.
• Humedad excesiva.
• Gases contaminantes altos.
• Combinación de múltiples variables.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

PROBLEMA TÉCNICO PRINCIPAL PRESENTADO

Durante la fase final de validación ocurrió uno de los problemas más
importantes del proyecto.

La Raspberry Pi 5 fue desconectada abruptamente de la fuente de alimentación
sin ejecutar un apagado seguro mediante terminal Linux.

Posteriormente se presentó pérdida completa de conectividad WiFi y acceso SSH.

Error observado:

ssh: connect to host 10.30.210.84 port 22: Connection timed out

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

ANÁLISIS TÉCNICO DEL ERROR

Después de realizar diagnóstico y análisis de causa raíz, el equipo identificó
múltiples posibles factores relacionados con el fallo:

• Cambio automático de dirección IP por DHCP.
• Corrupción parcial de servicios de red.
• Falla del servicio NetworkManager.
• Reconexión WiFi incompleta.
• Imposibilidad de acceso físico inmediato.
• Dependencia total del acceso SSH.

El problema afectó directamente la validación integral del Gateway IoT,
debido a que la Raspberry Pi operaba completamente mediante terminal Linux.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

ACCIONES DE MITIGACIÓN IDENTIFICADAS

El equipo propuso múltiples soluciones para trabajo futuro:

• Configuración de IP estática.
• Reinicio automático de red.
• Servicios systemd con Restart=always.
• Uso obligatorio de apagado seguro.
• Monitoreo redundante.
• Backups automáticos de configuración.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

ESTRATEGIAS UTILIZADAS PARA CONTINUAR EL PROYECTO

Con el objetivo de no detener completamente el desarrollo, el equipo aplicó:

• Simulaciones en Wokwi.
• Validaciones parciales previas.
• Capturas de pantalla.
• Logs de terminal.
• Pruebas modulares independientes.
• Documentación detallada del fallo.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

ANÁLISIS INGENIERIL DEL INCIDENTE

Desde el punto de vista ingenieril, el equipo considera que el análisis de
fallos reales constituye una parte fundamental del desarrollo de sistemas IoT.

El incidente permitió identificar:

• Importancia de tolerancia a fallos.
• Dependencia crítica de conectividad.
• Necesidad de redundancia en sistemas distribuidos.
• Importancia de protocolos de apagado seguro.
• Vulnerabilidades operativas en ambientes IoT.

La documentación detallada del error y sus posibles soluciones demuestra
capacidad de análisis técnico y aplicación de metodologías reales de ingeniería.