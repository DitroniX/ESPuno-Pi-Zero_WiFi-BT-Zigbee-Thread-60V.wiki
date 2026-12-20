## [RS-485](https://ditronix.github.io/projects/espuno-pi-zero/What-is-RS%E2%80%90485.html) Controller

The **ESPuno Pi Zero** uses a ChipAnalog CS485 device, which supports the following features:

* Half-duplex RS-485 transceiver
* 3V3 operation and interface
* Current limited driver
* Thermal shutdown
* ± 20 kV ESD Protection
* Open, short, and idle bus failure protection
* Extended industrial operating temperature range: –40°C to 125°C
* Very low standby current of <5µA
* Glitch-free powerup and power-down

## RS-485 UART

The ESP32-C6 chip has 2 UART controllers (also referred to as port), each featuring an identical set of registers to simplify programming and for more flexibility.   One of these is used for RS-485 or Raspberry Pi header TXD/RXD.   One is used for Type C Communications.

The ESP32-C6 UART 1 is used on the **ESPuno Pi Zero** to interface to the ChipAnalog CS485 for RS-485 communications.  This UART is standard 3V3 TTL levels.

Connections for the RS-485 control are:

* RS-485 RXD	> ESP32-C6 GP04
* RS-485 TXD	 > ESP32-C6 GP05
* RS-485 EN	 > ESP32-C6 GP23

_Example config code for this could be:_

> #define RXLP 4

> #define TXLP 5

> ....

> Serial1.begin(9600, SERIAL_8N1, RXLP, TXLP); 

**Note**: This UART is shared with the Raspberry Pi header TXD (pin 8 Pi GP14) and RXD (pin 10 Pi GP15).  

To enable the Raspberry Pi header connections on the **ESPuno Pi Zero**, you will need to swap the solder pads over on the PCB Pad jumpers.

In order to provide flexibility, the Raspberry Pi header UART connections automatically have the TXD and RXD pull ups disabled when swapping over the solder pads from the RS-485 to the Raspberry Pi Header.  The internal ESP32-C6 GPIO pull-ups could then optionally be used.

## RS-485 Interface

The **ESPuno Pi Zero** features a three-pin header.   This includes the standard RS-485 A and B terminals, plus an optional use, cable screen ground if required.   

All three connections are protected via a dual TVS 7A 150W Bidirectional ESD and Surge Protection diode, SM712.  This device provides additional protection for long distance cables and industrial use, of up to 30 kV.

**Half and Full Duplex**

Half Duplex essentially means that data can only pass in one direction at a time. In this configuration both TX and RX signals share a single pair of wires. This can save in installation costs and is the most popular method used.

Full Duplex essentially means that data can pass simultaneously both to, and from, the connected devices. In this configuration, it requires two pairs (4 wires).  One pair to Transmit and one pair to Receive. The computer, or master, alone controls the TX transmit line. It sends out a message which includes a 'device address'. The addressed device alone replies by driving the RX line.

## RS-485 Line Termination

**Cable reflections** 

When a signal is sent down a cable there will be a reflection voltage which returns along the cable. This reflection increases in level as signal edges get faster and cable lines get longer. This can be minimised by terminating the ends of the line with the characteristic impedance of the system. This is 120 ohm at each end, for RS485.

**Terminating Resistor** 

The **ESPuno Pi Zero** has a built-in end of line 120-ohm termination resistor, fitted as standard.

In normal operation, the **ESPuno Pi Zero** would be expected to be at one end of the line.  However, if this is not the case, you may make use of a PCB Pad jumper, to disable the line resistor.  Simply cut the jumper pad track to disable the resistor, or solder the jumper pad to re-enable the termination resistor.

## Related board reference

[Board devices and functions](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/wiki/Board-Devices-and-Functions) connects the devices with their purpose, interfaces, and firmware references.
