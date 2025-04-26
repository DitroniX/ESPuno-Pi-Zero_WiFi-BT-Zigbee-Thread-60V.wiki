_Preliminary Information_

The **ESPuno Pi Zero** board can be easily integrated into [Home Assistant](https://www.home-assistant.io/), using [ESPHome](https://esphome.io/).

### Install Home Assistant

[Install](https://www.home-assistant.io/installation/) Home Assistant(on a Raspberry Pi or Computer)

### Install ESPHome Add-On

[Install](https://esphome.io/guides/getting_started_hassio) ESPHome Add-On in Home Assistant

Home Assistant > Settings > Add-On > ESPHome

* Enable Watchdog
* Show in Sidebar
* Click [Start]

### Configure ESPuno Pi Zero

ESPHome unfortunately does not recognise the ESP32-C6 chip yet, even though it has been around for a few moons.

A simple workaround has been detailed below which will enable you to easily use the **ESPuno Pi Zero** in ESPHome.

- Click [ESPHome Builder]
- Click [Add New Device]
- Click [Continue]
- Enter Config Name [such as 'test']
- Click [Next]
- Select [ESP32]
- Click [SKIP]

This will create a *_test_.yaml* file within ESPHome Builder.
- Click [Edit]

Replace

	esp32:
	board: esp32dev
	framework:
	type: arduino

_With_

	esp32:
	board: esp32-c6-devkitm-1
	flash_size: 4MB
	framework:
	type: esp-idf
	sdkconfig_options:
	CONFIG_ESPTOOLPY_FLASHSIZE_4MB: y

This will give the basic structure to be able to compile the yaml code and be able to flash to the ESPuno Pi Zero board.

### WiFi

It is advisable to setup your WiFi Access Point or Router in the 'Secrets' area.  This will make coding so much easier and quicker.

From the ESPHome Builder page, simply Click [Secrets] in the top right corner and complete the information.

Then in your code all you need to do is ensure that the below is included.

	wifi:
	ssid: !secret wifi_ssid
	password: !secret wifi_password


###  Example Code

Some example code will be posted into the [code area](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/tree/main/Code).
