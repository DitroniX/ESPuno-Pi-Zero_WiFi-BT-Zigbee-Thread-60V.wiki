# Board devices and interfaces diagram

Graphical device, interface, and power overviews for the board revisions below. Each variant is checked against its own schematic.

[Board devices and functions](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/wiki/Board-Devices-and-Functions) is the canonical device and firmware reference. [Schematic diagrams](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/wiki/Schematic-Diagrams) provide the component-level wiring.

## ESPuno Pi Zero — 1.2505.105

<a href="https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/blob/main/Datasheets%20and%20Information/Diagrams/espuno-pi-zero-Board-Devices-and-Interfaces-1.2505.105-r2.pdf" target="_blank" rel="noopener noreferrer">Printable PDF — ESPuno Pi Zero — A3 landscape</a> · <a href="https://raw.githubusercontent.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/main/Datasheets%20and%20Information/Diagrams/espuno-pi-zero-Board-Devices-and-Interfaces-1.2505.105-r2.svg" target="_blank" rel="noopener noreferrer">Vector SVG</a>

<a href="https://raw.githubusercontent.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/main/Datasheets%20and%20Information/Diagrams/espuno-pi-zero-Board-Devices-and-Interfaces-1.2505.105-r2.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/main/Datasheets%20and%20Information/Diagrams/espuno-pi-zero-Board-Devices-and-Interfaces-1.2505.105-r2.png" alt="ESPuno Pi Zero board devices and interfaces diagram" /></a>

**Click the image to open it full size in a new tab.** The PDF is one A3 landscape page with 8 mm print margins; scale it to the paper size selected in your print dialog.

- MCU GPIO and PCA9671 ports are distinct.
- Pi / Grove expansion uses board voltage selection.
- SSP9481 → 5 V; NCP167 → 3.3 V.

Schematic source: **ESPuno Pi Zero 1.2505.105.sch**, 1 sheet. The source fingerprint is recorded in the coverage file. Assembly options and user-added peripherals are not automatically fitted.

<details>
<summary>Schematic-to-diagram coverage — 135 physical parts</summary>

Every packaged part in the reviewed schematic is accounted for below. Named devices appear on the diagram; resistors, capacitors, protection devices, connectors, and test points may be grouped in a functional block or supporting-circuit detail. Drawing frames and supply symbols are not physical devices.

[Download coverage CSV](https://raw.githubusercontent.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/main/Datasheets%20and%20Information/Diagrams/espuno-pi-zero-Board-Devices-and-Interfaces-1.2505.105-r2-coverage.csv) · [Coverage JSON and source fingerprint](https://raw.githubusercontent.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/main/Datasheets%20and%20Information/Diagrams/espuno-pi-zero-Board-Devices-and-Interfaces-1.2505.105-r2-coverage.json)

| Reference | Device / value | Schematic sheet | Diagram block or associated detail |
| --- | --- | --- | --- |
| U10 | TMP102 | 1 | I²C devices |
| C30 | 100n 10V | 1 | Supporting circuitry and interconnect |
| S1 | TS-1010 | 1 | Serial interfaces and programming |
| C2 | 100n 10V | 1 | Serial interfaces and programming |
| !PGM | TP | 1 | Serial interfaces and programming |
| !RST | TP | 1 | Serial interfaces and programming |
| D8 | 150V 1A | 1 | Supporting circuitry and interconnect |
| DTR | TP | 1 | Serial interfaces and programming |
| RTS | TP | 1 | Serial interfaces and programming |
| J2 | TYPE C | 1 | Serial interfaces and programming |
| R16 | 5K1 | 1 | Supporting circuitry and interconnect |
| R19 | 5K1 | 1 | Supporting circuitry and interconnect |
| U3 | UMH3N | 1 | Serial interfaces and programming |
| U2 | TPD4E1U06DCKR | 1 | Serial interfaces and programming |
| C15 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C20 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C13 | 100n 10V | 1 | Supporting circuitry and interconnect |
| U11 | P24C64C | 1 | I²C devices |
| C21 | 100n 10V | 1 | Supporting circuitry and interconnect |
| R31 | 5K1 | 1 | I²C devices |
| R28 | 5K1 | 1 | I²C devices |
| R36 | 5K1 | 1 | Serial interfaces and programming |
| R14 | 5K1 | 1 | Serial interfaces and programming |
| R22 | 5K1 | 1 | Controller and host |
| C26 | 12pF | 1 | Supporting circuitry and interconnect |
| C18 | 12pF | 1 | Supporting circuitry and interconnect |
| X1 | 32.768kHz | 1 | Controller and host |
| U5 | ESP32-C6 | 1 | Controller and host |
| J4 | Pi Header | 1 | I²C devices |
| U9 | PCA9671 | 1 | I²C devices |
| U6 | SSP9481 | 1 | Supply and power distribution |
| L1 | 15u 850mA | 1 | Supporting circuitry and interconnect |
| R24 | 124K | 1 | Supporting circuitry and interconnect |
| R23 | 23K7 | 1 | Supporting circuitry and interconnect |
| C29 | 100n 10V | 1 | Supporting circuitry and interconnect |
| D9 | 150V 1A | 1 | Supporting circuitry and interconnect |
| C11 | 100n 100V | 1 | Supporting circuitry and interconnect |
| R25 | 124K | 1 | Supporting circuitry and interconnect |
| TB2 | 12A-TB | 1 | Supporting circuitry and interconnect |
| C22 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C24 | 22u 10V | 1 | Supporting circuitry and interconnect |
| D11 | Red | 1 | Supporting circuitry and interconnect |
| R44 | 5K1 | 1 | Supporting circuitry and interconnect |
| F1 | 500mA/1A | 1 | Supporting circuitry and interconnect |
| D5 | 150V 1A | 1 | Supporting circuitry and interconnect |
| U4 | CH343P | 1 | Serial interfaces and programming |
| R8 | 124K | 1 | Supporting circuitry and interconnect |
| R37 | 5K1 | 1 | Supporting circuitry and interconnect |
| D10 | Red | 1 | Supporting circuitry and interconnect |
| C4 | 10u 100V | 1 | Supporting circuitry and interconnect |
| C9 | 10u 100V | 1 | Supporting circuitry and interconnect |
| C6 | 10u 100V | 1 | Supporting circuitry and interconnect |
| C16 | 22u 10V | 1 | Supporting circuitry and interconnect |
| D2 | Red | 1 | Supporting circuitry and interconnect |
| R1 | 5K1 | 1 | Supporting circuitry and interconnect |
| C31 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C23 | 100n 10V | 1 | Supporting circuitry and interconnect |
| J1 | TYPE C | 1 | Controller and host |
| R18 | 5K1 | 1 | Supporting circuitry and interconnect |
| R17 | 5K1 | 1 | Supporting circuitry and interconnect |
| U1 | TPD4E1U06DCKR | 1 | Serial interfaces and programming |
| D7 | 150V 1A | 1 | Supporting circuitry and interconnect |
| R11 | 5K1 | 1 | Controller and host |
| D1 | WS2812B | 1 | GPIO, analogue, and local control |
| C1 | 100n 10V | 1 | Supporting circuitry and interconnect |
| S2 | TS-1010 | 1 | Serial interfaces and programming |
| C25 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C3 | 100n 10V | 1 | Serial interfaces and programming |
| C17 | 100n 100V | 1 | Supporting circuitry and interconnect |
| C19 | 22u 10V | 1 | Supporting circuitry and interconnect |
| R9 | 5K1 | 1 | Controller and host |
| R20 | 5K1 | 1 | Controller and host |
| R10 | 5K1 | 1 | Controller and host |
| J3 | Grove HY-4A | 1 | I²C devices |
| C10 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C8 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C32 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C33 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C7 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C14 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C12 | 100n 10V | 1 | Supporting circuitry and interconnect |
| R33 | 5K1 | 1 | I²C devices |
| R34 | 5K1 | 1 | I²C devices |
| R35 | 5K1 | 1 | I²C devices |
| R32 | 5K1 | 1 | I²C devices |
| R29 | 5K1 | 1 | I²C devices |
| SJ102 | PAD-SJ1W | 1 | I²C devices |
| SJ107 | PAD-SJ1W | 1 | I²C devices |
| SJ108 | PAD-SJ1W | 1 | I²C devices |
| X16 | TP | 1 | I²C devices |
| H3 | DNP | 1 | Supporting circuitry and interconnect |
| H1 | DNP | 1 | Supporting circuitry and interconnect |
| H4 | DNP | 1 | Supporting circuitry and interconnect |
| H2 | DNP | 1 | Supporting circuitry and interconnect |
| U8 | CS48520D/AD | 1 | Serial interfaces and programming |
| SJ105 | PAD-SJ2W-CLOSED | 1 | Controller and host |
| SJ106 | PAD-SJ2W-CLOSED | 1 | Controller and host |
| R12 | 5K1 | 1 | Controller and host |
| R15 | 5K1 | 1 | Supporting circuitry and interconnect |
| R30 | 5K1 | 1 | Serial interfaces and programming |
| U7 | NCP167BMX330 | 1 | Supply and power distribution |
| R21 | 120R * | 1 | Serial interfaces and programming |
| SJ101 | PAD-SJ1W-CLOSED | 1 | Serial interfaces and programming |
| R26 | 5K1 | 1 | Serial interfaces and programming |
| R27 | 5K1 | 1 | Serial interfaces and programming |
| D6 | SM712 | 1 | Serial interfaces and programming |
| TB1 | 3P | 1 | Serial interfaces and programming |
| SJ103 | PAD-SJ2W-CLOSED | 1 | Controller and host |
| SJ104 | PAD-SJ2W-CLOSED | 1 | Controller and host |
| R41 | 124K | 1 | Controller and host |
| R42 | 124K | 1 | Controller and host |
| R43 | 124K | 1 | Controller and host |
| R38 | 124K | 1 | Controller and host |
| R39 | 124K | 1 | Controller and host |
| R40 | 124K | 1 | Controller and host |
| R7 | 124K | 1 | Supporting circuitry and interconnect |
| R6 | 124K | 1 | Supporting circuitry and interconnect |
| R5 | 5K1 | 1 | Supporting circuitry and interconnect |
| C5 | 100n 10V | 1 | Supporting circuitry and interconnect |
| R13 | 5K1 | 1 | Controller and host |
| 60V | 60V | 1 | Supporting circuitry and interconnect |
| 5V | 5V | 1 | Supporting circuitry and interconnect |
| 3V3 | 3V3 | 1 | Supporting circuitry and interconnect |
| D3 | Red | 1 | Serial interfaces and programming |
| RS485_EN | TP | 1 | Controller and host |
| VDC | VDC | 1 | Supporting circuitry and interconnect |
| R3 | 5K1 | 1 | Supporting circuitry and interconnect |
| GP2 | TP | 1 | Controller and host |
| GP3 | TP | 1 | Controller and host |
| C28 | 100n 10V | 1 | Controller and host |
| C27 | 100n 10V | 1 | Controller and host |
| R4 | 5K1 | 1 | Supporting circuitry and interconnect |
| SJ100 | PAD-SJ1W-CLOSED | 1 | Supporting circuitry and interconnect |
| D4 | Red | 1 | Supporting circuitry and interconnect |
| R2 | 5K1 | 1 | Controller and host |

</details>

## Related references

- [Board devices and functions](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/wiki/Board-Devices-and-Functions)
- [Schematic diagrams](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/wiki/Schematic-Diagrams)
