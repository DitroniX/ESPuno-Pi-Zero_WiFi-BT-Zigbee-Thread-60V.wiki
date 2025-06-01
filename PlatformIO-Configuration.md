PlatformIO Framework for the ESP32-C6 can now support either Arduino, or ESPIDF, using the updated ESP32 Driver: https://github.com/pioarduino/platform-espressif32

## Versions

Currently Espressif Arduino 3.2.0 and IDF 5.4.1   

_Many thanks to Jason, and the pioarduino team, for all this background work to achieve this._

If you have already compiled previous ESP32-CD6 code, then you can simply jump to [Final Configuration](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/wiki/PlatformIO-Configuration/_edit#final-configuration)

## Simple Changes to platformio.ini

Simply change platformio.ini:

	`[env:esp32-c6-devkitm-1]`
	`platform = espressif32`
	`board = esp32-c6-devkitm-1`
	`framework = espidf`


to 

	`[env:esp32-c6-devkitm-1]`
	`platform = https://github.com/pioarduino/platform-espressif32/releases/download/stable/platform-espressif32.zip`
	`board = esp32-c6-devkitm-1`
	`framework = arduino`

***

platform = https://github.com/pioarduino/platform-espressif32/releases/download/stable/platform-espressif32.zip

***

### Final Configuration

Once the PlatformIO has installed and updated, you can revert to the below:

	`[env:esp32-c6-devkitm-1]`
	`platform = espressif32`
	`board = esp32-c6-devkitm-1`
	`framework = arduino`

### COM Serial Port Monitor

_NB. A super Windows utility can be found [here](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/wiki/COM-Serial-Port-Monitor), which will automatically monitor the com serial port(s) and display any changes._