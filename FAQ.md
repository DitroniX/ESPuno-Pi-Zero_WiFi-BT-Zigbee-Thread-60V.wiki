# FAQ - Questions and Answers

## What is the Maximum DC Voltage the ESPuno Pi Zero can run from?

The SMPS (Switch Mode Power Supply), is rated at 80V.  With the Low Voltage Directive in mind, the maximum working voltage is 75V DC.

In order to provide, or maintain, some headroom, the ESPuno Pi Zero is advertised from 5V to 60V DC.

## As the ESPuno Pi Zero can operate from up to 60V, are the GPIO's capable of supporting this?

No.  The board MCU and interfaces all run at 3V3.  The PCA9671 GPIO's are all 5V Tolerant.

## What voltage does the RS-485 Interface run at?

The RS-485 UART is powered from 3V3.  The [RS-485 Interface](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/wiki/ESPuno-Pi-Zero-RS%E2%80%90485) itself, is capable of working with external devices from -7V to +12V.

## What is the RS-485 Ground for?

RS-485 operates on a 'floating' differential pair (A and B), which means it has no reference to ground.

The RS-45 ground is simply for connecting any cable shields to ground, where needed.  Typically this is for DMX for example.

## Grove Interface Voltages

The Grove Ecosystem interface operates at 3V3 only.   The I2C interface directly connects to the ESP32-C6.

## RGB LED Colours

The WS2812 RGB LED can be driven to provide a full colour range, not just Reg, Green and Blue.

## What is the User Button used for?

The User button is connected to a GPIO 9 and can be used to force the board into programming/flashing mode, or be used a general User Button.  It can also be used for initiate OTA (Over The Air), updates, depending on the firmware flashed.

## Are the Mounting Holes Grounded?

All of the mounting holes are connected to the boards ground.

## Do I need an interface to connect my DMX lights to the board?

No.  You can directly wire the RS-485 interface to the DMX Interface.  [Further information.](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/wiki/DMX-Lighting-Control)