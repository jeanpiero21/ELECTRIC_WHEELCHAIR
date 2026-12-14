# FreeWheels — Silla de ruedas eléctrica controlada con el torso

**2.º lugar mundial · Volting Cup, IROS 2025 (China)** · UTEC, en colaboración con el LISV (Université Paris-Saclay)

🏆 [Ver certificado](#reconocimiento) · 📄 [Reporte técnico](FreeWheels___IROS.pdf)

Silla de ruedas eléctrica que se maneja **sin las manos**: un IMU en la espalda mide la inclinación del torso y la silla avanza, retrocede o gira según hacia dónde se incline el usuario. Se validó con una rutina completa de Marinera en silla de ruedas, con el piloto usando las manos para el pañuelo.

Este repositorio contiene el **software y firmware de control**: la Raspberry Pi estima la orientación del torso y el Arduino la convierte en comandos de motor con capas de seguridad.

## Mi rol

Desarrollé **todo el código de este repositorio**:

- **Firmware del Arduino (C++):** lazo de control de motores (zona muerta, control proporcional, mezcla diferencial, rampa e inversión segura de giro), el watchdog de comunicación, el protocolo JSON por UART y la telemetría hacia la Raspberry.
- **Software de la Raspberry Pi (Python):**
  - Integré el IMU usando el **SDK de MetaWear** (MbientLab): configuración del acelerómetro y el giroscopio, suscripción a sus señales y remapeo de ejes.
  - Implementé el **filtro complementario** que fusiona acelerómetro y giroscopio, la **calibración de la postura neutra** al arrancar y el lazo que envía los ángulos al Arduino cada 10 ms.
  - **Mejoré la lógica de reconexión BLE:** la conexión fallaba casi siempre al primer intento, así que agregué hasta 10 reintentos con espera creciente, limpieza de la sesión fallida y un tiempo de estabilización tras conectar.
  - Programé los **LEDs del MetaMotion** para que parpadeen y cambien de color según la etapa (conectado, calibrando, transmitiendo), como retroalimentación visual para el usuario.
- **Trabajo remoto sobre Linux embebido:** configuré y depuré la Raspberry Pi desde otra computadora por **SSH** y por escritorio remoto, sin tener que conectarle monitor ni teclado a la silla.

---

## Arquitectura

```
IMU MetaMotionRL ──BLE 50 Hz──► Raspberry Pi 3 ──UART 115200, JSON cada 10 ms──► Arduino Uno ──PWM──► 2× IBT-2 (BTS7960) ──► 2× motor hub 24 V
 acelerómetro + giroscopio      filtro complementario                            zona muerta, mezcla diferencial,
                                pitch / roll                 ◄──telemetría JSON cada 200 ms──  rampa, watchdog
```

| Carpeta | Dispositivo | Lenguaje | Qué hace |
|---|---|---|---|
| [`main_raspberry`](main_raspberry) | Raspberry Pi 3 | Python 3 | Conexión BLE con el IMU, estimación de pitch/roll y envío por UART |
| [`arduino_main`](arduino_main) | Arduino Uno | C++ (Arduino) | Lazo de control de motores, seguridad y telemetría |

---

## Raspberry Pi — estimación de la inclinación (`main_raspberry`)

**1. Detección automática del puerto serie.** Prueba `/dev/ttyACM0`, `/dev/ttyACM1`, `/dev/ttyUSB0` y `/dev/ttyUSB1` hasta encontrar el Arduino. Si no lo encuentra, sigue funcionando en modo solo IMU para poder depurar el sensor.

**2. Conexión BLE robusta.** Se conecta al MetaMotionRL con hasta 10 intentos y espera creciente entre ellos (`connect_con_intentos`), cierra la sesión fallida antes de reintentar y espera 2 s tras conectar para estabilizar el enlace. Configura parámetros de conexión BLE de 7.5 ms.

**3. Configuración del sensor con el SDK de MetaWear.** Acelerómetro a 50 Hz y ±4 g; giroscopio a 50 Hz y ±1000 °/s. Los datos llegan por callbacks y se guardan en buffers compartidos protegidos con `threading.Lock`. Como el IMU va en la espalda, los ejes se reordenan a un marco silla/persona: X hacia el frente, Y a la izquierda, Z hacia arriba.

**4. Secuencia de inicialización con indicadores LED** (`secuencia_inicializacion`). El LED del MetaMotion le muestra al usuario en qué etapa está el sistema:

| Etapa | LED del MetaMotion | Qué pasa |
|---|---|---|
| Conexión exitosa | 🟢 Verde fijo, 2 s | El BLE quedó conectado |
| Verificación del sensor | Apagado | Espera hasta 10 s a que la aceleración medida esté entre 0.5 g y 2 g; si no, aborta y sugiere revisar batería y distancia |
| Calibración | 🔵 Azul parpadeando (500 ms) | El usuario se queda quieto en su postura neutra; se promedian ~100 muestras en 2 s para obtener el offset de pitch y roll |
| Operación | 🔴 Rojo parpadeando rápido (200 ms) | Se están transmitiendo ángulos al Arduino |

**5. Filtro complementario** (`ComplementaryFilterWithPitchRollOffset`):
- Ángulos por acelerómetro con `atan2`: `roll = atan2(ay, √(ax² + az²))`, `pitch = atan2(−ax, √(ay² + az²))`.
- Integración del giroscopio y fusión con α = 0.98: el giroscopio da respuesta rápida y el acelerómetro corrige la deriva.
- Al resultado se le resta el offset de la calibración, así el cero es la postura natural de cada usuario y no una posición fija.

**6. Transmisión y telemetría.** Cada 10 ms envía los ángulos al Arduino:

```json
{"pitch": 12.35, "roll": -3.10}
```

Un hilo aparte recibe la telemetría JSON del Arduino, y cada 500 ms la consola muestra los ángulos, el PWM de cada motor, el modo de movimiento y el número de mensajes enviados.

## Arduino — control de motores y seguridad (`arduino_main`)

Cada mensaje JSON recibido pasa por esta cadena (`procesarAngulos`):

| Etapa | Implementación | Para qué |
|---|---|---|
| Validación | `deserializeJson` + verificación de campos `pitch` y `roll` | Descarta mensajes corruptos sin mover los motores |
| Corrección de montaje | `SIGN_PITCH`, `SIGN_ROLL` | Invertir ejes sin tocar el código de control |
| Zona muerta | ±10° por eje, con salida continua desde el borde (`deadbandSigned`) | Ignora respiración y micro-movimientos sin saltos al salir de la zona |
| Control proporcional | Ganancia distinta para avanzar (0.8) y retroceder (1.5); giro 1.2 PWM/° | Ajustar la sensibilidad de cada movimiento por separado |
| Mezcla diferencial | `L = base − giro`, `R = base + giro` | Avanzar y girar al mismo tiempo |
| Saturación | Comando limitado a ±160 y escalado a 0–255 del driver | Limitar la velocidad máxima |
| Rampa | Cambio máximo de 8 unidades por ciclo (`applySlew`) | Arranques y frenadas suaves, sin picos de corriente |
| Inversión segura | Si el motor cambia de sentido yendo rápido, se suelta (*coast*) 30 ms antes de invertir | Proteger drivers y motores |

**Capas de seguridad**
- **Watchdog de comunicación:** si pasan más de 1 s sin un comando válido, los motores se detienen, el sistema queda inactivo y el LED parpadea.
- **Arranque seguro:** al encender, los drivers quedan deshabilitados y con PWM en 0.
- **Paro de emergencia físico** (tipo hongo) en la línea de potencia, independiente del software.

**Telemetría.** Cada 200 ms el Arduino envía su estado a la Raspberry:

```json
{"pwm_izq": 64, "pwm_der": 80, "modo": "ADELANTE", "timestamp": 152340, "activo": true}
```

`modo` puede ser `NEUTRO`, `ADELANTE`, `ATRAS`, `IZQUIERDA` o `DERECHA`.

---

## Hardware

| Componente | Detalle |
|---|---|
| IMU | MetaMotionRL (MbientLab), en arnés torácico con carcasa impresa en PLA+ |
| Computadora | Raspberry Pi 3 |
| Microcontrolador | Arduino Uno |
| Drivers | 2× IBT-2 (BTS7960) |
| Motores | 2× motor hub 24 V, ~250 W |
| Energía | Batería Li-ion 24 V; regulador LM2596 24 V → 5 V para la lógica |
| Seguridad | Paro de emergencia tipo hongo |

**Pines del Arduino**

| Señal | Driver izquierdo | Driver derecho |
|---|---|---|
| RPWM | 5 | 9 |
| LPWM | 6 | 10 |
| R_EN | 7 | 11 |
| L_EN | 8 | 12 |

LED de estado: pin 13.

## Cómo ejecutarlo

**Arduino**
1. Instala desde el gestor de librerías **ArduinoJson v6**, **Adafruit GFX** y **Adafruit SSD1306**.
2. Copia `arduino_main` a un sketch `arduino_main/arduino_main.ino`, ábrelo y cárgalo al Arduino Uno.

**Raspberry Pi**
```bash
pip install metawear pyserial
python3 main_raspberry
```
Antes de correrlo, ajusta en el script la MAC del sensor (`SENSOR_MAC`). El puerto serie del Arduino se detecta solo. Al arrancar, mantente quieto en tu postura neutra mientras el LED parpadea en azul.

**Parámetros principales**

| Parámetro | Archivo | Valor |
|---|---|---|
| Periodo de envío | Raspberry | 10 ms |
| Peso del giroscopio (`ALPHA`) | Raspberry | 0.98 |
| Zona muerta (`DEAD_PITCH_DEG`, `DEAD_ROLL_DEG`) | Arduino | 10° |
| Ganancias (`KP_PITCH_FWD`, `KP_PITCH_REV`, `KP_ROLL`) | Arduino | 0.8 / 1.5 / 1.2 |
| Saturación (`PWM_MAX_CMD`) | Arduino | 160 |
| Rampa (`PWM_SLEW`) | Arduino | 8 por ciclo |
| Timeout (`COMMAND_TIMEOUT_MS`) | Arduino | 1000 ms |

## Pruebas

Se hizo una prueba de campo con una rutina de Marinera de unos 2 minutos: arranques suaves, giros de 180° y 360° sin sobrepaso, frenadas sincronizadas con la música y sin usar el paro de emergencia. Los usuarios se sintieron cómodos con el control tras menos de 5 minutos de práctica.

## Mejoras futuras

**Software y firmware**
- **Recuperación ante desconexiones del BLE:** hoy el script reintenta la conexión al arrancar; falta reconectar automáticamente durante la operación (mientras tanto, el watchdog del Arduino detiene la silla).
- **Interfaz TFT** para que el usuario vea el estado de la silla e interactúe con ella.

**Electrónica**
- **Protección eléctrica:** fusibles y protección contra sobrepicos para los drivers.
- **PCB compacta** que integre microcontrolador, drivers y alimentación en una sola tarjeta.

**Sensores y autonomía**
- **Sensores de distancia** ultrasónicos o infrarrojos para detectar obstáculos y frenar por seguridad.
- **Encoders** en las ruedas para control de velocidad en lazo cerrado. Ya se diseñó y validó un encoder óptico; falta integrarlo.
- **Cámara** para navegación autónoma; quedó planteada pero no se llegó a integrar.

## Equipo

Proyecto del equipo FreeWheels de UTEC, supervisado por el Prof. Jhedmar Callupe-Luna, en colaboración con el Prof. Eric Monacelli (LISV, Université Paris-Saclay).

## Reconocimiento

**🥈 Segundo lugar — Volting Cup, IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS 2025)**
Hangzhou, China · 19–25 de octubre de 2025

<p align="center">
  <a href="certificado.jpg"><img src="certificado.jpg" alt="Certificado de segundo lugar en la Volting Cup, IROS 2025" width="480"></a>
</p>
