RS-485 is a form of serial communications protocol, similar to RS-232 but with the major difference.

**RS-485:**
* Typically uses only two wires (but can use four), balanced electrical signaling, typically twisted using a twisted pair cable
* Is not the protocol but specifies the electrical characteristics such as voltage and signals
* Allows for many devices to be connected on the same two wires, or ‘bus’
* Connected devices each have a separate address
* Is much more robust and can reliably transmit data between devices, even when signals are degraded
* Is an industry standard 
* Is used in many Energy monitoring devices such as meters, inverters, solar chargers etc
* Provides typically half-duplex multi-point communications (full duplex is four wires)
* Has a cable distance limit of up to 1200 metres, or 4000 feet
* Has a data rate speed of up to 10 Mbit/s but as the baud rate (data transmission speed) increases, the maximum achievable distance obviously decreases
* Normally 9,600 Bit/s (Baud), is used but could be up to 19,200 Bit/s (Baud)
* Ground should not be used as a reference due to differences in ground potentials between balanced signal nodes
* Requires a termination resistor at both ends of the line.  This minimises signal reflection and is typically 120 ohms each end
* Devices in-between the two end devices, do not a termination resistor fitted
* Correct name for the standard is actually TIA-485-A, but it is commonly known as RS-485
* May be used with many different protocols, such as Modbus or ASCII
* Uses symmetric signaling
* Typical connections are marked A and B and the wires are not crossed over.  It is important that all device A’s are connected to the same electrical wire and equally it is important that B’s are all connected to the same electrical wire

**Half and Full Duplex**

Half Duplex essentially means that data can only pass in one direction at a time. In this configuration both TX and RX signals share a single pair of wires. This can save in installation costs and is the most popular method used.

Full Duplex essentially means that data can pass simultaneously both to, and from, the connected devices. In this configuration, it requires two pairs (4 wires).  One pair to Transmit and one pair to Receive. The computer, or master, alone controls the TX transmit line. It sends out a message which includes a 'device address'. The addressed device alone replies by driving the RX line.

**Cable reflections.** 

When a signal is sent down a cable there will be a reflection voltage which returns along the cable. This reflection increases in level as signal edges get faster and cable lines get longer. This can be minimised by terminating the ends of the line with the characteristic impedance of the system. This is 120 ohm at each end, for RS485.

**Interface**

The **ESPuno Pi Zero** has a [RS-485 Interface](https://ditronix.github.io/projects/espuno-pi-zero/ESPuno-Pi-Zero-RS%E2%80%90485.html) included, in order to allow easy interfacing to a wide range of products, both within Consumer Electronics, Industry, Farming, Manufacturing and Energy Monitoring Systems.

## Related board reference

[Board devices and functions](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/wiki/Board-Devices-and-Functions) connects the devices with their purpose, interfaces, and firmware references.
