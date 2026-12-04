The **ESPuno Pi Zero** has two USB Type C connectors

Both USB Interfaces provide a COM port on the host PC and either can be used for flashing the board.

Either USB Port can also power 5V to the board.

# **UART Com Port**

 - This connection provides a standard Com port and allows for
   development, flashing and serial monitoring
   
 - This port may be used to provide 5V power to the board, as well as
   for flashing applications to the ESP32-C6 chip
   
 - A CH343P UART provides the interface between the ESP32-C6 and the
   UART Com Port
   
 -  Auto control of the Reset and Programming mode is included.  This
   enables you to flash the board, without having to press any buttons

 -  Fast upload speed of 921,600 Baud

   
 -  This port may be used at the same time as an External high voltage DC
   input and is protected by diodes

 -  This **ESPuno Pi Zero** is DEVKIT interface compliant in Arduino IDE and PlatformIO as an [ESP32 C6 DevKitM 1](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32c6/esp32-c6-devkitm-1/user_guide.html#getting-started)

# **ESP32-C6 USB Port**

 - The USB Type-C port on the ESP32-C6 chip compliant with USB 2.0 full speed

 - It is capable of up to 12 Mbps transfer speed

 - This port does not support the faster 480 Mbps high-speed transfer mode

 - This port may be used to provide 5V power to the board, as well as for flashing applications to the ESP32-C6 chip

 - Communication with the ESP32-C6 chip using USB protocols, as well as for JTAG debugging

 - This port may be used at the same time as an External high voltage DC input and is protected by diodes

# **Interfaces**

![ESPuno Pi Zero - Type C USB Interfaces](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/blob/main/Datasheets%20and%20Information/ESPuno%20Pi%20Zero%20Type%20C%20USB%20Interfaces.png)