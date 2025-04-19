Examples of native development board drivers which supports ESPuno Pi Zero UART port for flashing and serial terminal:

* Adafruit Feather ESP32-C6
* DFRobot Beetle ESP32-C6
* IOXESP32-C6
* Xiao ESP32C6
* Olimex ESP32-C6 EVB
* ESP32-C6-DevKitM-1 (PIO framework = espidf)

ESPuno Pi Zero can be configured to these enviromnent / board examples
adafruit_feather_esp32c6  or  esp32-c6-devkitm-1

`[env:esp32-c6-devkitm-1]`

`platform = espressif32`

`board = esp32-c6-devkitm-1`

`framework = arduino`

Should you have an older platform install and cannot use the Arduino framework, you can update your platform, using the below example.
Once updated, you can then revert back to the above.

`[env:esp32-c6-devkitm-1]`

`platform = https://github.com/pioarduino/platform-espressif32/releases/download/stable/platform-espressif32.zip`

`board = esp32-c6-devkitm-1`

`framework = arduino`

ESPIDF framework can be used using the below alterative

`[env:esp32-c6-devkitm-1]`

`platform = espressif32`

`board = esp32-c6-devkitm-1`

`Framework = espidf`