The ESPuno Pi Zero lends itself ideal for MIDI and Music applications.

![](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/blob/main/Datasheets%20and%20Information/ESPuno%20Pi%20Zero%20-%20SAM2695%20M5Stack%20MIDI%20Synth.jpg)

In this Wiki we simply reconfigure the ESP32-C6 UART from the RS-485 to the Pi Header and then connect it to a SAM2695 Synth chip.

_Tip: You could KEEP the RS-485 port active, for example if using DMX control, and use the UART 0 port instead, as either UART can be configured to the Pi GPIO14/15.  Then use the built in Espressif WinUSB Type C port for programming._

**Board Changes**

First you will need to carefully cut two tracks on the bottom of the board and then solder two pads as shown.  This diverts the TXD and RXD from the RS-485 to the Pi Header.

![](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/blob/main/Datasheets%20and%20Information/ESPuno%20Pi%20Zero%20-%20SAM2695%20UART.jpg)

Once this is complete, you need to connect the board.

Pi Header 
Pin
* 2 to SAM2695 5V
* 6 to SAM2695 Ground
* 8 to SAM2695 RXD
* 10 to SAM2695 TXD

**Example Code**

Example code can be found in the [Code Area](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/tree/main/Code/PlatformIO)




