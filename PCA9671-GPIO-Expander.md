The **ESPuno Pi Zero** features an onboard PCA9671 GPIO Expander.  This provides:

* Pi Header general GPIO's
* 5V tolerant I/O's
* Flexible Interface

### **Overview Information**

The device used is a NXP Semicon, PCA9671 GPIO Expander.

* Part Number: PCA9671BS,118 (HVQFN-24-EP(4x4))
* 16 bit I/O GPIO Expander (Quasi-bidirectional Port)
* 64 I2C Addresses (default address 0x20)
* Each I/O Drive up to 30mA
* Drop in upgrade for the PCF8575 or MCP23017.  Similar libraries.
	* PCA9671 does not include the Configurable Interrupt Output Pins
* Overall Maximum of 400mA Total Sink (Across all 16 I/O's).
* I2C Commands
* Supported by Various Libraries 
	* PCA9671 (https://github.com/RobTillaart/PCA9671)
		* Development, Useable (Work in progress)
	* PCF8575 (https://github.com/RobTillaart/PCF8575)
		* Works but is restricted to addresses 0x20 to 0x27
	* MCP23017 (https://github.com/RobTillaart/MCP23017_RT)
		* Works but is restricted to addresses 0x20 to 0x27

### **Mapping**

The pin mapping between the ESP32-C6 and the PCA9671 GPIO Expander can be found [here](https://ditronix.github.io/projects/espuno-pi-zero/Pin-Mapping-Matrix.html)

The Header Connections and Mapping information, can be found [here](https://ditronix.github.io/projects/espuno-pi-zero/Header-Connections-and-Mapping.html)

### **Stacking**

Using the [PGEZ PCA9671 GPIO Expander Zero](https://github.com/DitroniX/PGEZ-PCA9671-GPIO-Expander-Zero) board, you can stack up to a theoretical 64 x 16 GPIOs (1024 Inputs or outputs).

![PGEZ PCA9671 GPIO Expander Zero on ESPuno Pi Zero](https://github.com/DitroniX/PGEZ-PCA9671-GPIO-Expander-Zero/blob/main/Datasheets%20and%20Information/ESPuno%20Pi%20Zero%20with%20PGEZ%20PCA9671%20Port%20Expander.jpg)

### **Datasheets**

[PCA9671 Datasheet](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/PCA9671%20Datasheet.pdf)

[PCA9671 Datasheet](https://www.nxp.com/docs/en/data-sheet/PCA9671.pdf)

[PCF8575 Datasheet](https://www.nxp.com/docs/en/data-sheet/PCF8575.pdf)

[MCP23017 Datasheet](https://ww1.microchip.com/downloads/aemDocuments/documents/APID/ProductDocuments/DataSheets/MCP23017-Data-Sheet-DS20001952.pdf)

## Related board reference

[Board devices and functions](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/wiki/Board-Devices-and-Functions) connects the devices with their purpose, interfaces, and firmware references.
