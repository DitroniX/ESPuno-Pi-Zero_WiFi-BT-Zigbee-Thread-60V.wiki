The **ESPuno Pi Zero** includes a Texas Instruments TMP102.

* Digital Temperature Sensor
* Accuracy 0.5°C (–25°C to +85°C)
* Low Quiescent Current (10uA)
* Resolution 12bit
* I2C Commands
* Supported by Various Libraries

### Datasheet

[TMP102 Datasheet](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/blob/main/Datasheets%20and%20Information/TMP102%20Datasheet.pdf)

### I2C

Control of the TMP102 is via I2C.  The address is 0x4A.

![I2C Scan](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20-%20Default%20I2C%20Scan.png)

### GPIO

The /Alert output, from the TMP102 Pin 3, is connected to GP17 on the PCA9671.  This is pulled HIGH by default.

This outputs primary function is an Active LOW Output upon a preset temperature Alert.

## Related board reference

[Board devices and functions](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/wiki/Board-Devices-and-Functions) connects the devices with their purpose, interfaces, and firmware references.
