# Board devices and functions

<!-- board-diagram:start -->
## Graphical board overview

[Board devices and interfaces diagram](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/wiki/Board-Devices-and-Interfaces-Diagram) · [Board devices and functions](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/wiki/Board-Devices-and-Functions)

<a href="https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/blob/771ae4e0eaaa0131a942d1a257bb1251309f9926/Datasheets%20and%20Information/Diagrams/espuno-pi-zero-Board-Devices-and-Interfaces-1.2505.105-r2.pdf?v=ade4c469a5598b5c" target="_blank" rel="noopener noreferrer">Printable PDF — ESPuno Pi Zero — A3 landscape</a>

<a href="https://raw.githubusercontent.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/771ae4e0eaaa0131a942d1a257bb1251309f9926/Datasheets%20and%20Information/Diagrams/espuno-pi-zero-Board-Devices-and-Interfaces-1.2505.105-r2.png?v=1fa7ab9063234e54" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/771ae4e0eaaa0131a942d1a257bb1251309f9926/Datasheets%20and%20Information/Diagrams/espuno-pi-zero-Board-Devices-and-Interfaces-1.2505.105-r2.png?v=1fa7ab9063234e54" alt="ESPuno Pi Zero board devices and interfaces diagram" /></a>

Open a diagram in a new tab. The browser fits it to the window; click the image there to zoom to 100%. The diagram page also provides vector artwork and the device and interface overview.
<!-- board-diagram:end -->

This is the canonical device reference for **ESPuno Pi Zero**. It explains what the main devices do and how firmware communicates with them. Code READMEs link here rather than maintaining another copy of the inventory.

## Hardware source and revision

Latest local schematic reviewed: **ESPuno Pi Zero 1.2505.105 Production Schematic.pdf** (1 sheet).

The external Raspberry Pi header is an interface option. The board ESP32-C6 and PCA9671 remain distinct devices, with different GPIO access paths.

The fitted components, selected jumpers, and board revision determine the available functions. Optional expansion devices are not automatically fitted.

## Devices and firmware interfaces

| Device or circuit | Purpose | How to communicate with it |
| --- | --- | --- |
| ESP32-C6 | Runs the application and provides the board GPIO and wireless interfaces. | ESP32-C6 framework; peripheral GPIO, I2C, SPI, and UART APIs |
| TMP102 | Measures temperature at the PCB sensor location and provides an alert output. | I2C; TMP102 driver or register access |
| 24C64-family EEPROM | Stores application parameters or other persistent data. | I2C with a 16-bit memory address; EEPROM driver or register transactions |
| PCA9671 GPIO expander | Adds 16 GPIO lines accessed through I2C. Address selection and reset depend on the board configuration. | I2C; PCA9671 port transactions or compatible driver |
| RS-485 transceiver | Connects the MCU serial interface to the differential RS-485 bus. Modbus and DMX are application protocols, not functions implemented by the transceiver alone. | UART plus transmit/receive direction GPIO; protocol code when required |
| USB-to-UART bridge | Provides a host serial connection for flashing and console output. | USB host driver and MCU UART; no separate board application library is normally required |
| WS2812B status LED | Provides an addressable RGB status indication. | LED data GPIO; use the LED driver selected by the example |

## Interface and component references

- [ESPuno Pi Zero RS‐485](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/wiki/ESPuno-Pi-Zero-RS%E2%80%90485)
- [Firmware Development Drivers Framework](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/wiki/Firmware-Development-Drivers-Framework)
- [GPIO Glitch Filter](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/wiki/GPIO-Glitch-Filter)
- [I2C Interface](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/wiki/I2C-Interface)
- [PCA9671 GPIO Expander](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/wiki/PCA9671-GPIO-Expander)
- [Pin Mapping Matrix](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/wiki/Pin-Mapping-Matrix)
- [TMP102 Temperature Sensor](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/wiki/TMP102-Temperature-Sensor)
- [What is RS‐485](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/wiki/What-is-RS%E2%80%90485)

## Firmware and libraries

A board device does not require the same external library in every example. The project source and build configuration determine whether it uses a third-party library, a bundled driver, or framework register access. Power-supply, protection, and simple switching circuitry do not each need a software library.

Start with the [code README](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/blob/main/Code/README.md). Arduino sketches identify their drivers through their includes and local setup instructions. PlatformIO dependency declarations are listed below without implying that every declared library is exercised by every test.

### ESPuno Pi Zero - I2C Device Scanner

[Build configuration](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/blob/main/Code/PlatformIO/ESPuno%20Pi%20Zero%20-%20I2C%20Device%20Scanner/platformio.ini) · [Project README](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/blob/main/Code/PlatformIO/ESPuno%20Pi%20Zero%20-%20I2C%20Device%20Scanner/README.md)

No external `lib_deps` entries are declared in this configuration. Check the source includes and framework for its drivers.

### ESPuno Pi Zero - M5Stack Drum

[Build configuration](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/blob/main/Code/PlatformIO/ESPuno%20Pi%20Zero%20-%20M5Stack%20Drum/platformio.ini) · [Project README](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/blob/main/Code/PlatformIO/ESPuno%20Pi%20Zero%20-%20M5Stack%20Drum/README.md)

- `m5stack/M5UnitSynth @ ^1.0.1`

### ESPuno Pi Zero - M5Stack Piano

[Build configuration](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/blob/main/Code/PlatformIO/ESPuno%20Pi%20Zero%20-%20M5Stack%20Piano/platformio.ini) · [Project README](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/blob/main/Code/PlatformIO/ESPuno%20Pi%20Zero%20-%20M5Stack%20Piano/README.md)

- `m5stack/M5UnitSynth @ ^1.0.1`

### ESPuno Pi Zero - RGB LED Example

[Build configuration](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/blob/main/Code/PlatformIO/ESPuno%20Pi%20Zero%20-%20RGB%20LED%20Example/platformio.ini) · [Project README](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/blob/main/Code/PlatformIO/ESPuno%20Pi%20Zero%20-%20RGB%20LED%20Example/README.md)

- `fastled/FastLED @ ^3.9.15`

### ESPuno Pi Zero - ThingSpeak

[Build configuration](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/blob/main/Code/ThingSpeak/ESPuno%20Pi%20Zero%20-%20ThingSpeak/platformio.ini) · [Project README](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/blob/main/Code/ThingSpeak/ESPuno%20Pi%20Zero%20-%20ThingSpeak/README.md)

- `mathworks/ThingSpeak @ ^2.1.1`
- `fastled/FastLED @ ^3.9.15`
- `sparkfun/SparkFun TMP102 Breakout @ 1.1.2`

<details>
<summary>Power, sleep, and current information</summary>

This section can be extended with source-backed operating modes, software power controls, and measured current. Record the supply voltage, device mode, and evidence for every figure. Chip sleep capability is different from the power behaviour of the assembled board. Datasheet values must remain separate from whole-board measurements. No unverified consumption or system sleep figures are asserted here.

</details>
