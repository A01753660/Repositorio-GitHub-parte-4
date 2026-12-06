# Cardiac: brazalete IoT de monitoreo fisiológico

**Equipo 9** · Implementación del Internet en las cosas · Tecnológico de Monterrey, Campus Estado de México

| Integrante | Matrícula | Rol principal |
|---|---|---|
| Stephanie Herrera Cervantes | A01798249 | Diseño de conexiones, base de datos y documentación |
| Alan Farid Hernández Sanmartín | A01753660 | Hardware, soldadura, carcasa 3D y pruebas |

---

## Descripción general

Cardiac es un wearable para el antebrazo basado en un **ESP32 DevKit V1** que mide **frecuencia cardiaca, SpO₂, temperatura de la piel y movimiento**. El ESP32 publica cada cinco segundos un mensaje JSON por **MQTT** en un broker público (**HiveMQ**). En la computadora, un programa en Python recibe esos mensajes y, por medio de archivos **PHP**, los guarda en una base de datos **MySQL**. Un **dashboard en Python** consulta la base y grafica los datos en tiempo real. Cuando una medición sale de rango o se detecta un movimiento brusco, el propio ESP32 envía una **alerta al celular con Notify**.

## Objetivo

Desarrollar un sistema IoT funcional que integre un dispositivo físico (sensores y microcontrolador) con una base de datos, programas en Python y un servicio de alertas, para recopilar, transmitir, almacenar y visualizar variables fisiológicas de forma automática. Está orientado al monitoreo remoto de personas vulnerables y adultos mayores.

---

## Arquitectura

```mermaid
flowchart LR
    S["Sensores<br/>MAX30102 · DS18B20 · MPU9250"] --> E["ESP32<br/>lee y arma el JSON"]
    E -- "MQTT · TCP 1883 · QoS 1<br/>(red Tec-IoT)" --> B["Broker MQTT<br/>HiveMQ público"]
    B --> P["puente_mqtt.py<br/>suscrito al tópico"]
    P -- "HTTP POST" --> PHP["PHP en XAMPP<br/>iniciar_sesion · registrar"]
    PHP --> DB[("MySQL<br/>cardiac_equipo9")]
    DB --> D["dashboard_cardiac.py<br/>consultas SQL + gráficas"]
    E -- "HTTPS POST" --> N["Notify<br/>alerta al iPhone"]
```

**¿Por qué un broker público?** En la red Tec-IoT solo está dada de alta la MAC del ESP32, así que la computadora con la base de datos no puede conectarse a esa misma red. Con el broker HiveMQ, el ESP32 y la computadora se comunican por internet desde redes distintas.

| Bloque | Qué hace |
|---|---|
| **1. Sensores** | Capturan las señales fisiológicas y el movimiento. |
| **2. ESP32** | Lee los sensores (núcleo 1), calcula FC y SpO₂, arma el JSON y lo publica por MQTT (núcleo 0). Envía las alertas a Notify. |
| **3. Broker HiveMQ** | Recibe los mensajes y los reparte a quien esté suscrito al tópico del equipo. |
| **4. Puente + PHP + MySQL** | `puente_mqtt.py` recibe cada mensaje y lo manda a los PHP, que lo guardan en las tablas. |
| **5. Dashboard** | Consulta la base con SQL y grafica FC, SpO₂, temperatura y aceleración. |

---

## Hardware

| Componente | Variable | Conexión al ESP32 | Costo (MXN) |
|---|---|---|---|
| ESP32 DevKit V1 | Microcontrolador con Wi-Fi (2.4 GHz) | — | $200 |
| MAX30102 | Frecuencia cardiaca y SpO₂ | I²C: SDA GPIO21, SCL GPIO22, 3V3, GND | $110 |
| MPU9250 (chip MPU6500) | Aceleración en X, Y, Z | I²C: SDA GPIO21, SCL GPIO22, 3V3, GND | $279 |
| DS18B20 | Temperatura de la piel | One-Wire: DATA GPIO4 con pull-up de 4.7 kΩ a 3V3 | $108 |
| Carcasa impresa en 3D | Diseñada en SolidWorks | — | $200 |
| | | **Total de materiales** | **$897** |

Los diagramas de protoboard, el esquemático, la propuesta de PCB y el modelo 3D están en [`docs/`](docs/).

---

## Mensaje JSON

El ESP32 publica en el tópico `cardiac-eq09-no99jwxn/data` cada 5 segundos:

```json
{
  "device_id": "eq09",
  "ts": 523,
  "spo2": 97.0,
  "hr": 72,
  "temp_c": 36.60,
  "accel_x": 0.191,
  "accel_y": -0.055,
  "accel_z": 1.008,
  "alarm": false
}
```

| Campo | Unidad | Descripción |
|---|---|---|
| `device_id` | — | Identificador del brazalete |
| `ts` | s | Segundos desde que se encendió el ESP32 |
| `spo2` | % | Saturación de oxígeno estimada (`null` si la señal no es confiable) |
| `hr` | lpm | Frecuencia cardiaca (`null` si hay movimiento o mala señal) |
| `temp_c` | °C | Temperatura de piel calibrada |
| `accel_x/y/z` | g | Aceleración por eje |
| `alarm` | bool | `true` si algún valor está fuera de su rango normal |

Además, se publica `online` / `offline` en `cardiac-eq09-no99jwxn/status`. El estado `offline` lo publica el broker con *Last Will* si el brazalete se desconecta de golpe.

## Alertas (Notify)

| Alerta | Condición | Envío |
|---|---|---|
| SpO₂ baja | < 90 % | 3 lecturas seguidas (15 s), máximo una cada 5 min |
| Frecuencia cardiaca baja / alta | < 60 o > 100 lpm | 3 lecturas seguidas (15 s), máximo una cada 5 min |
| Temperatura baja / alta | < 36.1 o > 37.2 °C | 3 lecturas seguidas (15 s), máximo una cada 5 min |
| Posible caída o golpe | Aceleración total > 3 g | Inmediata, máximo una por minuto |

El ESP32 envía cada alerta con un **HTTPS POST** a la API `notify-json` de la app *Notify – Web & Script Notifier*. El destino se identifica con el ID del dispositivo y la autenticación se hace con un token de API. Cada alerta también se guarda en la tabla `alerta`, junto con el resultado del envío.

---

## Base de datos

Base de datos `cardiac_equipo9` (MySQL/MariaDB en XAMPP):

| Tabla | Contenido |
|---|---|
| `usuario` | Persona que usa el brazalete |
| `brazalete` | Dispositivo, identificado por su MAC |
| `sesion` | Une un usuario con un brazalete; inicio, fin y actividad |
| `temperatura`, `pulso`, `oxigenacion`, `movimiento` | Una fila por lectura, ligada a la sesión |
| `alerta` | Criterio, umbral, canal y estado; apunta a la medición que la causó |

En el reporte final están el diagrama Entidad-Relación, el modelo relacional y las consultas SQL de ejemplo. Las consultas también están en [`base_de_datos/consultas.sql`](base_de_datos/).

---

## Estructura del repositorio

```text
cardiac-eq09/
├── README.md
├── esp32/
│   └── Cardiac_Brazalete_eq09/
│       └── Cardiac_Brazalete_eq09.ino   # sketch del brazalete (Arduino IDE)
├── servidor/
│   └── cardiac/                         # se copia a C:\xampp\htdocs\cardiac
│       ├── conexion.php
│       ├── iniciar_sesion.php
│       ├── registrar.php
│       └── datos_iniciales.sql          # usuario 1 y brazalete con su MAC
├── base_de_datos/
│   ├── cardiac_equipo9.sql              # esquema completo
│   └── consultas.sql                    # consultas del reporte
├── python/
│   ├── puente_mqtt.py                   # MQTT -> PHP -> MySQL
│   ├── dashboard_cardiac.py             # gráficas en tiempo real e historial
│   └── requirements.txt
└── docs/
    ├── Reporte_Final_Equipo_9.pdf
    ├── arquitectura/                    # diagramas de arquitectura
    ├── conexiones/                      # protoboard, esquemático, PCB
    ├── modelado_3d/                     # carcasa en SolidWorks
    └── evidencias/                      # capturas del dashboard, Notify, phpMyAdmin
```

---

## Cómo ponerlo en marcha

### 1. Base de datos (XAMPP)
1. Inicia **Apache** y **MySQL** en el panel de XAMPP.
2. En phpMyAdmin, crea la base `cardiac_equipo9`, **selecciónala** e importa `base_de_datos/cardiac_equipo9.sql`.
3. Con la misma base seleccionada, importa `servidor/cardiac/datos_iniciales.sql`. Antes de importarlo, cambia la MAC por la que imprime tu ESP32 al arrancar.
4. Copia la carpeta `servidor/cardiac` a `C:\xampp\htdocs\cardiac`.
5. Para comprobarlo, abre `http://localhost/cardiac/iniciar_sesion.php`. Debe responder un JSON. Si Apache usa otro puerto, agrégalo a la URL, por ejemplo `localhost:8081`.

### 2. Programas en Python
```bash
cd python
pip install -r requirements.txt        # pymysql, matplotlib, paho-mqtt

# Puente: recibe del broker y guarda en la base
python puente_mqtt.py --php http://localhost/cardiac

# Dashboard (en otra terminal)
python dashboard_cardiac.py                    # tiempo real
python dashboard_cardiac.py --sesion 3 --minutos 30   # historial de una sesión
python dashboard_cardiac.py --captura          # guarda una imagen de la pantalla
```
En Windows, usa `py` en lugar de `python`.

### 3. ESP32 (Arduino IDE)
1. Placa: **ESP32 Dev Module** (paquete *esp32* de Espressif).
2. Instala estas librerías:
   - SparkFun MAX3010x
   - MPU9250_asukiaaa
   - OneWire
   - DallasTemperature
   - ArduinoJson 7.x
   - ArduinoMqttClient
3. En la sección de configuración del sketch, llena:
   ```cpp
   const char WIFI_NOMBRE[]  = "TU_RED";
   const char WIFI_CLAVE[]   = "TU_CLAVE";
   const char NOTIFY_ID[]    = "TU_ID_DE_NOTIFY";
   const char NOTIFY_TOKEN[] = "TU_TOKEN_DE_NOTIFY";
   const ModoEnvio MODO_ENVIO = ENVIO_MQTT;
   ```
4. Sube el sketch. El LED azul de la placa indica el estado:
   - parpadeo lento: buscando Wi-Fi;
   - parpadeo rápido: hay Wi-Fi, pero todavía no hay conexión con el broker;
   - encendido fijo: todo conectado.

   Con batería, empieza a medir y a enviar solo; no necesita el monitor serie.

> **Modo alternativo:** con `MODO_ENVIO = ENVIO_HTTP`, el ESP32 manda las lecturas directamente a los PHP. En este modo, el ESP32 y la computadora deben estar en la misma red, y `URL_SERVIDOR` debe llevar la IP de la computadora.

---

## Resultados

- Integración de los tres sensores en un solo brazalete con carcasa impresa en 3D.
- Envío de una lectura cada 5 s desde la red Tec-IoT por MQTT y almacenamiento en MySQL, ligada a una sesión.
- Dashboard en Python con gráficas en tiempo real, rangos normales sombreados y alertas marcadas.
- Alertas en el iPhone con Notify. La alerta de golpe llega en menos de un segundo.
- FC y SpO₂ calculadas por autocorrelación y análisis espectral de los canales rojo e IR. No se reportan si hay movimiento, saturación o mala señal.

## Limitaciones

- **Precisión del MAX30102:** en el antebrazo, la FC y la SpO₂ son orientativas y no equivalen a las de un dispositivo médico.
- **Temperatura:** el DS18B20 mide la piel a través de la carcasa. Se calibró con una corrección fija (`TEMP_OFFSET_C`) contra un termómetro, así que el valor es una estimación y necesita unos 5 min para estabilizarse.
- **Red:** como solo el ESP32 está autorizado en Tec-IoT, los datos pasan por un broker público externo.
- **Tamaño:** la distribución actual de los componentes no permitió hacer el brazalete más pequeño.

## Trabajo futuro

- Mejorar la precisión de las mediciones, ya sea con otra ubicación del sensor o con otros sensores.
- Reducir el tamaño del brazalete con una PCB propia.
- Desarrollar una app propia para las alertas y un dashboard móvil.
- Usar un broker privado con TLS (puerto 8883) y autenticación.
- Optimizar el consumo de energía para aumentar la autonomía.

---

## Análisis de costos

| Concepto | Costo (MXN) |
|---|---|
| Materiales y componentes | $897 |
| Diseño y mano de obra (26 h estimadas) | $2,600 |
| **Costo total estimado** | **$3,497** |
| Precio de venta hipotético | $4,500 |
| **ROI estimado** | **28.68 %** |

---

## Documentación y evidencias

- 📄 Reporte final: [`docs/Reporte_Final_Equipo_9.pdf`](docs/Reporte_Final_Equipo_9.pdf)
- 🎥 Video de evidencias: *(pegar aquí el enlace)*
- 📊 Diagrama de Gantt (Jira): *(pegar aquí el enlace)*
