# FAQ - Questions and Answers

## What is the Maximum DC Voltage the ESPuno Pi Zero can run from?

The SMPS (Switch Mode Power Supply), is rated at a absolutely maximum of 80V.  

With the Low Voltage Directive in mind, the maximum working voltage is 75V DC.

In order to provide, or maintain, some headroom, the ESPuno Pi Zero is advertised from 5V to 60V DC.

## As the ESPuno Pi Zero can operate from up to 60V, are the GPIO's capable of supporting this?

No.  The board MCU and interfaces all run at 3V3.  The PCA9671 GPIO's are all 5V Tolerant.

## Can a Raspberry PiHat be used with the ESPuno Pi Zero?

Yes.  The I2C and SPI bus are directly connected to the ESP32-C6.

The GPIO's are connected to the PCA9671 GPIO Expander, which means the GPIOs are controlled from the ESP32-C6.

You are able to write Arduino or ESP32 code to communicate with PiHats, in much the same way as on a Raspberry Pi.

## What voltage does the RS-485 Interface run at?

The RS-485 UART is powered from 3V3.  The [RS-485 Interface](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/wiki/ESPuno-Pi-Zero-RS%E2%80%90485) itself, is capable of working with external devices from -7V to +12V.

## What is the RS-485 Ground for?

RS-485 operates on a 'floating' differential pair (A and B), which means it has no reference to ground.

The RS-485 ground is simply for connecting any cable shields to ground, where needed.  Typically this is for DMX for example.

## Grove Interface Voltages

The Grove Ecosystem interface operates at 3V3 only.   The I2C interface directly connects to the ESP32-C6.

## RGB LED Colours

The WS2812 RGB LED can be driven to provide a full colour range, not just Reg, Green and Blue.

## What is the User Button used for?

The User button is connected to a GPIO 9 and can be used to force the board into programming/flashing mode, or be used a general User Button.  

It can also be used for initiate OTA (Over The Air), updates, depending on the firmware flashed.

## Are the Mounting Holes Grounded?

All of the mounting holes are connected to the boards ground.

## Do I need an interface to connect my DMX lights to the board?

No you do not.  You can directly wire the RS-485 interface (A and B), to the DMX XLR Interface.  [Further information.](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/wiki/DMX-Lighting-Control)

## Can I power the ESPuno Pi Zero from 3V3?

Yes you can power the board directly from an external 3V3, to either:

 - The Grove Interface connector 
 - Pi Header. 3V3, pins 1 or17

The only component which will not function, is the RGB LED, as this needs 5V power.

## Can I power the ESPuno Pi Zero from 5V?

Yes you can power the board directly from 5V, to either:

 - The High Voltage DC input 
 - Either Type C USB inputs 
 - The Pi Header 5V, pins 2 or 4

Using either the Grove Interface connector or the Pi Header, you power the board directly from an external 3V3. 

## How may SPI connections do I have?

The SPI interface uses MOSI, MISI, SCLK, and a separate Chip Select per device.

By default, the ESPuno Pi Zero has TWO Chip Selects which are /CE0 and /CS1.  These are Pi Header pins 24 and 26.

As the Chip Select is in effect a GPIO, you could use any of the other spare GPIOs as a chip select.

Depending on your design, you could interface up to 17 SPI devices from the available GPIOs.

## Is the Grove Interface I2C on the same bus as the on-board devices?

Yes, the board has a common I2C bus.

## Can I use the IPEM PiHat, or IPEM PiHat Lite, on the ESPuno Pi Zero?

Yes you can.

You can directly plug in the IPEM PiHat, or multiple IPEM PiHat Lite's, onto the Pi Header.

A variant of the FLiX firmware is being developed, which can be used as a basic for controlling the IPEM PiHat or IPEM PiHat Lite boards.

This can be found on my GitHub pages.

## Is the RS-485 ESD and Transient Voltage Protected

The [RS-485 interface UART](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/wiki/ESPuno-Pi-Zero-RS%E2%80%90485) is protected up to ± 20 kV.

It also has a secondary protection TVS (Transient Voltage Suppressor), connected directly across the A and B, to the Ground Connection.  This provides a current peak pulse protection of 17A at 10/1000us.

## Is the RS-485 Interface Short Circuit Protected?

The [RS-485 interface](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/wiki/ESPuno-Pi-Zero-RS%E2%80%90485) UART provides Open, Short and Idle Bus Protection.

## Does the Pi Header have any noise filters on the GPIOs

The ESP32-C6 chip features built-in hardware filters to remove unwanted glitch pulses from the input GPIO. This can help reduce false triggering of the interrupt and equally prevent a noise being routed to the peripheral side.

Not all Raspberry Pi pins are connected to the ESP32-C6 GPIOs, so only those that do, can make use of the glitch filter.

ESP32-C6 provides 8 flexible glitch filters, any of the GPIO’s can be configured to a glitch filter.  This is disabled by default and has to be enabled by calling [gpio_glitch_filter_enable()](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c6/api-reference/peripherals/gpio.html#_CPPv425gpio_glitch_filter_enable27gpio_glitch_filter_handle_t).

## Do I need Pull-Ups on the Grove I2C Interface?

The I2C bus on he ESPuno Pi Zero also ready has pull up resistors to 3V3, so you do not need to add any more. to your Grove accessory boards.

## Do I need Pull-Ups on the Pi Header SPI Interface?

The SPI bus, and Chip Select Lines, on the ESPuno Pi Zero also ready has pull up resistors to 3V3, so you do not need to add any more.

## Can I Plug the USB into my computer and still power the ESPuno Pi Zero from a higher voltage DC input?

You can safely use either, or both Type C USBs, and also power the board from an external higher voltage DC input.  Each DC path (5V), is protected via a Schottky barrier diode

## Will a U.FL version of the ESP32-C6 be available?

In short yes.  

The ESP32-C6-MINI-1U-H4 version of the ESPuno Pi Zero board, is now available.   This is supplied complete with a IPEX **MHF4 **to SMA pigtail and antenna.

If you wish, you can use the pigtail cable to connect to your own 2.4 GHz antenna via a SMA coax connector.

_**NB. The IPEX MHF3 is a SMALL U.FL connector and not the standard U.FL.**_

## What are the differences between the 2 different antenna types on the ESPUno Pi Zero?

Both versions of the board are functionally exactly the same.  However, depending on your eventual application, you require different wireless functionality and ranges.

* **ESPuno Pi Zero (Standard PCB Antenna)**
 - This is ideal for local projects that are for example, in the home or office.  All relatively local the the wireless access point or router.

* **ESPuno  Pi Zero (U.FL/IPEX MHF4 Antenna)**
 - This variant is intended for projects where you may put the ESPuno Pi Zero board in a metal enclosure, or need greater range to the wireless access point or router.

 - The small pigtail U.FL/IPEX to SMA cable can be chassis, or enclosure, mounted, so allowing you to attach the small antenna away from the board, or connect low loss coax to another external antenna.

## What makes this SDK stand-out from other dev kits?

* Ability to directly, and safely, powered from High Voltage DC, other that having to be 3V3 or 5V
* A compact ESP32-C6 SDK with powerful Radio module
* Included RS-485 Interface
* Included Grove Interface
* Included Pi Header to take advantage of other existing PiHat's
* Ability to have a U.FL/IPEX version of the board, to facilitate an external antenna for metal enclosures, or increased wireless operating range

