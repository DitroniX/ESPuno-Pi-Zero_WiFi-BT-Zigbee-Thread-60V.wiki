Tasmota support for the ESPuno Pi Zero board.

### Firmware

Below is an example using the default tasmota32c6.bin firmware. This will also configure the RGB LED. 

Normal configuration(s) are then required for the boards other devices, as needed.

![](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/blob/main/Datasheets%20and%20Information/ESPuno%20Pi%20Zero%20-%20Tasmota.png)

### Basic template example 

{"NAME":"ESPuno Pi Zero","GPIO":[0,0,4704,4704,9440,9408,640,608,1376,32,0,0,0,0,768,416,3200,3232,704,736,672,768,288,9952,0,0,0,0,0,0,0],"FLAG":0,"BASE":1}

To enter this example template, in the main menu:

* Configuration
* Click on 'Other' and paste the above into the template field.
* Tick 'Activate'
* Click 'Save'

The board will then automatically reboot.

![](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/blob/main/Datasheets%20and%20Information/ESPuno%20Pi%20Zero%20-%20Tasmota%20GPIO.png)

Peripherals examples

* https://tasmota.github.io/docs/MCP230xx/
* https://tasmota.github.io/docs/PCF8574/
* https://tasmota.github.io/docs/PCA9685/
* https://tasmota.github.io/docs/WS2812B-and-WS2813/
* https://tasmota.github.io/docs/Modbus-Bridge/
* https://tasmota.github.io/docs/Zigbee/
* https://tasmota.github.io/docs/Smart-Meter-Interface/
* https://tasmota.github.io/docs/Buttons-and-Switches/
* https://tasmota.github.io/docs/ADC/
* https://tasmota.github.io/docs/ArtNet/


