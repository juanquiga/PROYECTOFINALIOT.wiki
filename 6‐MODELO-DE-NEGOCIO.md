## 2.7 Modelo de Negocio — IoT AirGuard

El sistema **AirGuard** fue diseñado no solo como prototipo académico, sino como una solución con potencial real de escalabilidad y comercialización. A continuación se presenta el modelo de negocio estructurado bajo el marco Canvas.

---

### Segmentos de Clientes

AirGuard está dirigido a cuatro segmentos principales:

- **Hogares y oficinas:** Personas que desean monitorear la calidad del aire en espacios cerrados de manera accesible y sin depender de conexión a internet.
- **Instituciones educativas y clínicas:** Entornos donde la calidad del aire impacta directamente la salud y el rendimiento de estudiantes, pacientes y personal médico.
- **Pequeñas industrias:** Empresas que requieren monitoreo básico de emisiones para cumplimiento regulatorio (Res. 2254/2017) o gestión ambiental interna.

---

### Propuesta de Valor

AirGuard ofrece cuatro ventajas diferenciadoras frente a las soluciones existentes:

1. **Monitoreo de calidad del aire en tiempo real:** Medición continua de PM2.5, gases contaminantes y variables meteorológicas con visualización inmediata en dashboard web y display OLED.
2. **Alertas inmediatas in-situ:** Sistema de notificación con LED multicolor y buzzer que actúa independientemente de la conectividad a internet, garantizando respuesta local ante niveles peligrosos.
3. **Acceso desde celular sin internet:** El servidor web embebido en el ESP32 permite consultar el tablero de control desde cualquier dispositivo conectado a la WLAN local, sin necesidad de internet ni aplicación instalada.
4. **Sistema económico, fácil de usar y orientado a la prevención de riesgos en salud:** Costo por nodo de ~$483 000 COP frente a los millones que cuesta una estación meteorológica oficial.

---

### Actividades Clave

| Actividad | Descripción |
|---|---|
| Desarrollo del sistema (ESP32 + web) | Programación del firmware con FreeRTOS, servidor web embebido y lógica de fusión AQI |
| Programación y pruebas | Validación de sensores, publicación MQTT, almacenamiento SQLite y pruebas de integración |
| Integración hardware-software | Conexión de sensores (DHT22, BMP280, MQ-135, GP2Y1010), actuadores (LEDs, buzzer) y comunicación WiFi |
| Diseño de la interfaz (dashboard) | Dashboard local Flask y tablero global en Ubidots con autenticación y gráficas históricas |
| Validación del sistema | Pruebas funcionales en Wokwi, entorno de desarrollo local y hardware real |

---

### Recursos Clave

| Recurso | Detalle |
|---|---|
| **ESP32 + sensores de calidad del aire** | Hardware principal: ESP32 WROOM-32, MQ-135, GP2Y1010AU, DHT22, BMP280 |
| **Software embebido** | Firmware FreeRTOS, servidor web HTTP, cliente MQTT con reconexión automática |
| **Interfaz web** | Dashboard Flask (local) + Ubidots (global) + servidor embebido ESP32 |
| **Conocimiento en IoT** | Expertise del equipo en protocolos MQTT, sistemas embebidos Linux (RPi) e integración cloud |

---

### Asociados Clave

- **Tiendas electrónicas locales:** Proveedores de componentes (ESP32, sensores, resistencias, PCB) a bajo costo en el mercado colombiano.
- **Plataformas de desarrollo (Arduino, ESP32):** Ecosistema open-source que reduce el tiempo de desarrollo y facilita el soporte comunitario.
- **Comunidad open-source:** Librerías públicas (PubSubClient, Adafruit, Flask, Paho MQTT) que aceleran la implementación y reducen costos de desarrollo.

---

### Canales

| Canal | Descripción |
|---|---|
| **Dashboard web (celular)** | Acceso directo desde navegador móvil a la WLAN local del dispositivo, sin app adicional |
| **Venta directa / Tiendas tecnológicas** | Distribución del hardware ensamblado a través de canales físicos y online |
| **Plataformas online** | Ubidots como canal de visualización global para usuarios remotos autorizados |

---

### Relación con los Clientes

- **Interacción automática mediante dashboard:** El sistema opera de forma autónoma y notifica proactivamente ante eventos críticos, sin intervención del usuario.
- **Sistema intuitivo (autoservicio):** Interfaz web simple y responsiva, sin necesidad de formación técnica para el usuario final.
- **Soporte básico digital:** Documentación completa en GitHub Wiki y guías de instalación paso a paso.
- **Alertas en tiempo real:** Notificaciones inmediatas vía dashboard local, Ubidots y alarma física, garantizando respuesta oportuna de las autoridades.
- **Experiencia simple y rápida:** Desde encender el dispositivo hasta visualizar datos en el celular en menos de 2 minutos.

---

### Estructura de Costos

| Categoría | Detalle |
|---|---|
| **Componentes electrónicos** | ESP32, sensores, actuadores, PCB: ~$133 000 COP/nodo |
| **Desarrollo del software** | Tiempo de desarrollo del equipo (amortizado en escala) |
| **Producción del dispositivo** | Ensamblaje, pruebas de calidad, carcasa de protección |
| **Mantenimiento** | Calibración periódica de sensores, actualizaciones de firmware OTA |
| **Distribución** | Logística de entrega y soporte técnico post-venta |

---

### Vías de Ingreso

| Fuente | Modelo |
|---|---|
| **Venta del dispositivo (hardware)** | Venta directa del nodo AirGuard ensamblado y calibrado (~$483 000 COP/unidad) |
| **Suscripción (servicios avanzados)** | Acceso a dashboard global Ubidots, historial extendido, predicciones con IA Gemini, alertas SMS/email |
| **Soporte técnico** | Mantenimiento preventivo, recalibración de sensores, actualizaciones de firmware |
| **Análisis de datos** | Venta de reportes ambientales anonimizados a municipios, CAR, IDEAM o grupos de investigación |

---

### Impacto Proyectado

Un despliegue de **10 nodos AirGuard** en puntos críticos de Sabana Centro cubriría aproximadamente **500 km²** con una resolución espacial **10 veces superior** a las estaciones oficiales existentes, a un costo total estimado de **$4.83 millones COP**, frente a los **>$50 millones** que costaría una red equivalente de estaciones meteorológicas certificadas.

> *Modelo de negocio elaborado por Nikol Carrillo y Juan Quitian — Challenge #3 · Internet de las Cosas · Universidad de La Sabana · 2026-1*