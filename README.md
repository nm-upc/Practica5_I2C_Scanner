# 🔍 I2C Scanner para ESP32-S3 (Práctica 5)

[![PlatformIO](https://img.shields.io/badge/PlatformIO-ESP32--S3-blue)](https://platformio.org/)
[![Framework](https://img.shields.io/badge/Framework-Arduino-00979D)](https://www.arduino.cc/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

Herramienta de diagnóstico para detectar dispositivos conectados al bus **I2C** utilizando un **ESP32-S3**. Este escáner recorre todas las direcciones I2C posibles (1-126) e identifica los dispositivos que responden correctamente.

Ideal para verificar conexiones, encontrar direcciones de módulos desconocidos o depurar problemas de comunicación I2C.

---

## 📋 Tabla de Contenidos

- [Características](#-características)
- [¿Qué es I2C?](#-qué-es-i2c)
- [Requisitos de Hardware](#-requisitos-de-hardware)
- [Conexiones](#-conexiones-i2c)
- [Configuración del Software](#-configuración-del-software)
- [Estructura del Proyecto](#-estructura-del-proyecto)
- [Cómo Funciona](#-cómo-funciona)
- [Cómo Compilar y Cargar](#-cómo-compilar-y-cargar)
- [Uso](#-uso)
- [Ejemplo de Salida](#-ejemplo-de-salida)
- [Solución de Problemas](#-solución-de-problemas)
- [Casos de Uso](#-casos-de-uso)
- [Licencia](#-licencia)

---

## ✨ Características

- **Escaneo completo** de 126 direcciones I2C (0x01 a 0x7E).
- **Detección automática** de dispositivos conectados al bus.
- **Salida formateada** con direcciones en hexadecimal.
- **Manejo de errores**: reporta errores desconocidos (código 4).
- **Bucle continuo**: reescanea cada 5 segundos.
- Código simple y bien comentado.
- Sin dependencias externas (solo `Wire.h`).

---

## 📚 ¿Qué es I2C?

**I2C** (Inter-Integrated Circuit) es un protocolo de comunicación serial síncrono que permite conectar múltiples dispositivos usando solo dos líneas:

| Línea | Nombre | Función |
| :---: | :--- | :--- |
| **SDA** | Serial Data | Línea de datos bidireccional |
| **SCL** | Serial Clock | Señal de reloj generada por el maestro |

**Ventajas de I2C:**
- Solo usa 2 pines del microcontrolador.
- Permite conectar hasta 127 dispositivos en el mismo bus.
- Cada dispositivo tiene una dirección única (7 bits).
- Ideal para sensores, pantallas, memorias, etc.

**¿Por qué usar un escáner?**
- Para descubrir la dirección de un módulo nuevo.
- Para verificar que un dispositivo está correctamente conectado.
- Para detectar conflictos de direcciones.

---

## 🛠️ Requisitos de Hardware

| Componente | Cantidad | Descripción |
| :--- | :---: | :--- |
| **ESP32-S3** | 1 | Placa de desarrollo (probado en RYMCU ESP32-S3 DevKitC-1). |
| **Dispositivo I2C** | 1+ | Cualquier módulo I2C (sensor, pantalla, etc.) para probar. |
| **Cables jumper** | 4 | Para conectar el dispositivo al ESP32-S3. |
| **Cable USB** | 1 | Para alimentación y monitor serie. |

*Nota: Puedes ejecutar el escáner sin dispositivos conectados para verificar que funciona (no encontrará nada).*

---

## 🔌 Conexiones I2C

Conecta tu dispositivo I2C al ESP32-S3 usando los pines por defecto:

| Pin ESP32-S3 | Función I2C | Color Típico |
| :--- | :--- | :--- |
| **GPIO 8** | SDA (Datos) | Azul |
| **GPIO 9** | SCL (Reloj) | Amarillo |
| **3.3V** | VCC (Alimentación) | Rojo |
| **GND** | GND (Tierra) | Negro |

**⚠️ Importante:**
- La mayoría de módulos I2C funcionan a **3.3V**. Verifica la tensión de tu dispositivo.
- Algunos módulos requieren resistencias **pull-up** (4.7kΩ - 10kΩ) en SDA y SCL. El ESP32-S3 tiene pull-ups internos, pero para buses largos se recomiendan externas.
- La dirección I2C del dispositivo debe ser única en el bus.

```
ESP32-S3          Dispositivo I2C
  3.3V ---------- VCC
  GND  ---------- GND
  GPIO8 --------- SDA
  GPIO9 --------- SCL
```

---

## ⚙️ Configuración del Software

### Dependencias (PlatformIO)

Este proyecto **no requiere bibliotecas externas**. Solo usa `Wire.h` que viene incluida en el framework de Arduino.

```ini
[env:rymcu-esp32-s3-devkitc-1]
platform = espressif32
board = rymcu-esp32-s3-devkitc-1
framework = arduino
monitor_speed = 115200
```

### Pines I2C por Defecto

En el ESP32-S3 con Arduino, los pines I2C por defecto son configurables. En este código se usa `Wire.begin()` sin argumentos, lo que utiliza los pines predeterminados de la placa:

| Función | Pin por Defecto |
| :--- | :---: |
| SDA | GPIO 8 |
| SCL | GPIO 9 |

*Para usar otros pines, modifica la línea `Wire.begin()` por:*
```cpp
Wire.begin(SDA_PIN, SCL_PIN);  // Ejemplo: Wire.begin(21, 22);
```

---

## 🗂️ Estructura del Proyecto

```
Practica5_I2C_Scanner/
├── src/
│   └── main.cpp          # Código principal del escáner I2C
├── platformio.ini        # Configuración de PlatformIO
├── .gitignore            # Archivos ignorados por Git
└── README.md
```

---

## 🔬 Cómo Funciona

El escáner utiliza un algoritmo simple pero efectivo:

1. **Inicializa** el bus I2C y el puerto serie.
2. **Recorre** todas las direcciones desde `0x01` hasta `0x7E` (126 direcciones).
3. Para cada dirección:
   - Intenta iniciar una transmisión con `Wire.beginTransmission(address)`.
   - Verifica el resultado con `Wire.endTransmission()`.
   - Si el código de error es `0` → **dispositivo encontrado** ✓
   - Si el código es `4` → **error desconocido** ⚠️
   - Otros códigos → no hay dispositivo en esa dirección.
4. **Muestra** los resultados en el monitor serie.
5. **Espera** 5 segundos y repite el escaneo.

**Códigos de error de `Wire.endTransmission()`:**

| Código | Significado |
| :---: | :--- |
| 0 | Éxito (dispositivo respondió ACK) |
| 1 | Datos demasiado largos para el buffer |
| 2 | NACK en envío de dirección |
| 3 | NACK en envío de datos |
| 4 | Error desconocido |
| 5 | Timeout |

---

## 🚀 Cómo Compilar y Cargar

1.  Instala [Visual Studio Code](https://code.visualstudio.com/) y la extensión [PlatformIO](https://platformio.org/install/ide?install=vscode).
2.  Clona este repositorio:
    ```bash
    git clone https://github.com/bf-upc/Practica5_I2C_Scanner.git
    ```
3.  Abre la carpeta del proyecto en VSCode.
4.  Conecta tu ESP32-S3 al PC mediante USB.
5.  Haz clic en **Upload** (→) en la barra inferior de PlatformIO.
6.  Abre el **Monitor Serie** (botón del enchufe) para ver los resultados.
    - Asegúrate de que la velocidad sea **115200 baudios**.

---

## 🖥️ Uso

1.  Conecta uno o más dispositivos I2C al ESP32-S3.
2.  Carga el programa y abre el Monitor Serie.
3.  Observa la salida:
    - Si hay dispositivos conectados, verás sus direcciones.
    - Cada 5 segundos se realiza un nuevo escaneo.
4.  **Prueba sin dispositivos**: desconecta todo y verifica que aparece "No I2C devices found".
5.  **Prueba con múltiples dispositivos**: conecta varios módulos y comprueba que todos aparecen.

---

## 📊 Ejemplo de Salida

### Con un dispositivo conectado (SSD1306 en 0x3C):

```
I2C Scanner
Scanning...
I2C device found at address 0x3C  !
done

Scanning...
I2C device found at address 0x3C  !
done
```

### Con múltiples dispositivos:

```
I2C Scanner
Scanning...
I2C device found at address 0x27  !   (LCD I2C)
I2C device found at address 0x3C  !   (OLED SSD1306)
I2C device found at address 0x68  !   (RTC DS3231)
done

Scanning...
I2C device found at address 0x27  !
I2C device found at address 0x3C  !
I2C device found at address 0x68  !
done
```

### Sin dispositivos:

```
I2C Scanner
Scanning...
No I2C devices found

Scanning...
No I2C devices found
```

### Direcciones comunes de módulos I2C:

| Dispositivo | Dirección Típica |
| :--- | :---: |
| OLED SSD1306 | 0x3C o 0x3D |
| LCD 16x2/20x4 I2C | 0x27 o 0x3F |
| RTC DS3231 | 0x68 |
| BME280 | 0x76 o 0x77 |
| MPU6050 | 0x68 o 0x69 |
| BMP180 | 0x77 |
| SHT31 | 0x44 |
| AHT10/AHT20 | 0x38 |
| MCP23017 | 0x20-0x27 |
| PCF8574 | 0x20-0x27 (o 0x38-0x3F) |

---

## 🔧 Solución de Problemas

### No encuentra ningún dispositivo

| Posible Causa | Solución |
| :--- | :--- |
| Conexiones incorrectas | Verifica que VCC, GND, SDA, SCL estén bien conectados. |
| Alimentación insuficiente | Asegúrate de que el dispositivo recibe 3.3V (o 5V si lo requiere). |
| Pines I2C incorrectos | Verifica que usas los pines correctos para tu placa ESP32-S3. |
| Faltan resistencias pull-up | Añade resistencias de 4.7kΩ entre SDA-VCC y SCL-VCC. |

### Aparece "Unknown error at address..."

- Puede indicar un problema de conexión intermitente.
- Verifica que los cables no estén sueltos.
- Prueba con cables más cortos.

### El monitor serie no muestra nada

- Verifica que la velocidad es **115200 baudios**.
- Asegúrate de haber seleccionado el puerto COM correcto.
- Presiona el botón **RST** del ESP32-S3 después de cargar el programa.

---

## 💡 Casos de Uso

- **Desarrollo de proyectos**: identifica rápidamente las direcciones de tus módulos I2C.
- **Depuración**: verifica si un sensor está respondiendo correctamente.
- **Educación**: aprende cómo funciona el protocolo I2C a bajo nivel.
- **Test de hardware**: comprueba si un módulo recién comprado funciona.
- **Detección de conflictos**: encuentra si dos dispositivos comparten la misma dirección.

---

⭐ **¿Te fue útil este escáner? ¡Dale una estrella al repositorio!** ⭐

---

## 🔗 Recursos Adicionales

- [Documentación de Wire (Arduino)](https://www.arduino.cc/en/Reference/Wire)
- [Especificación I2C (NXP)](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)
- [Adafruit: I2C Addresses](https://learn.adafruit.com/i2c-addresses)
