PlatformIO Framework for the ESP32-C6 can now support either Arduino, or ESPIDF, using the updated ESP32 Driver: https://github.com/pioarduino/platform-espressif32

## Versions

Currently Espressif Arduino 3.2.0 and IDF 5.4.1   

_Many thanks to Jason, and the pioarduino team, for all this background work to achieve this._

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


Once the PlatformIO has installed and updated, you can revert to the below:

	`[env:esp32-c6-devkitm-1]`
	`platform = espressif32`
	`board = esp32-c6-devkitm-1`
	`framework = arduino`