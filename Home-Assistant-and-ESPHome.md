_Preliminary Information_

The **ESPuno Pi Zero** board can be easily integrated into [Home Assistant](https://www.home-assistant.io/), using [ESPHome](https://esphome.io/).

_NB. The below guide is not definitive and are the steps I used to create, edit, compile and upload a BIN file.  I am new to Home Assistant too, so still learning and listening.  Any feedback on the below is always welcomed._

## Install Home Assistant

[Install](https://www.home-assistant.io/installation/) Home Assistant(on a Raspberry Pi or Computer)

## Install ESPHome Add-On

[Install](https://esphome.io/guides/getting_started_hassio) ESPHome Add-On in Home Assistant

Home Assistant > Settings > Add-On > ESPHome

* Enable Watchdog
* Show in Sidebar
* Click [Start]

## Configure for ESPuno Pi Zero

ESPHome unfortunately does not yet recognise the ESP32-C6 chip yet, even though the ESP32-C6 has been around for a few moons.

A simple workaround has been detailed below which will enable you to easily use the **ESPuno Pi Zero** in ESPHome.

### Setup YAML for ESP32-C6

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

## WiFi

It is advisable to setup your WiFi Access Point or Router in the 'Secrets' area.  This will make coding so much easier and quicker.

From the ESPHome Builder page, simply Click [Secrets] in the top right corner and complete the information.

Then in your code all you need to do is ensure that the below is included.

	wifi:
	ssid: !secret wifi_ssid
	password: !secret wifi_password

## Compiling and Flashing

You can compile your yaml code within ESPHome.

Ensure you have Saved your code.
* In top right of the editor, click [SAVE]

You now want to compile your code into a .bin file which can then be flashed to the ESPuno Pi Zero.
* In top right of the editor, click [INSTALL]
* Click [Manual Download]

This will compile your code and enable a manual install using the '[Web-ESPHome](https://web.esphome.io/?dashboard_install)' Flashing tool.

Once successfully compiled, you will be asked 'What version do you want to download?  
* Select [Factory Format]

This will then download a file, such as *test.bin* into your computer *Downloads Folder.*
* Bottom right corner, click [Close]

### Flashing the BIN

You now need to:

* Click [HERE](https://web.esphome.io/?dashboard_install) to open Web Installer

Ensure your **ESPuno Pi Zero** is connected to your computer (use right hand Type C socket). This should then open up a COM port.

* In ESPHome Web, click [Connect]
* Highlight (click), the COM Port of the **ESPuno Pi Zero** board.
* Click the [Connect] Button
* Click the [Install] Link , to install the downloaded *test.bin* file.
* Click [Choose File] and select the downloaded *test.bin* file.
* Click [Install]
 
The connecting 'circle' will then show and should automatically start to upload the file to the board.
In the event it taking a long time:

* Simply press and hold the [left] button, on the board
* Briefly press the [right] reset button for a second
* Let go of the [left] button 

This will force the board in to flashing mode.  Installing will take around 2 minutes.

*NB: The ESPHome web installer can sometimes take 20-30 seconds to initiate the erasing and flashing sequence.*

### WiFi Flashing (OTA)
Once the board has been flashed, you should be able to:

* Edit the YAML
* Click [Save]
* Click [Install]
* Click [Wirelessly]

Upon compilation, if configured correctly, the installer should then automatically flash the ESPuno Pi Zero.


## View the **ESPuno Pi Zero** Web Page.

In the ESPHome Builder, on the code dash, you will see a [Visit] button.

Clicking this should open up the web page running on the board.  If not, then the board may not have connected to your WiFi.   Please recheck the code.

_The below is an example using the ESPuno Pi Zero Test Code_

![ESPuno Pi Zero Test Code](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/blob/main/Datasheets%20and%20Information/ESPuno%20Pi%20Zero%20-%20Home%20Assistant%20Web%20Page.png)

![ESPuno Pi Zero Test Code](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/blob/main/Datasheets%20and%20Information/ESPuno%20Pi%20Zero%20-%20ESPHome%20Capture%201.png)

![ESPuno Pi Zero Test Code](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/blob/main/Datasheets%20and%20Information/ESPuno%20Pi%20Zero%20-%20ESPHome%20Capture%202.png)

## View the Board in Dashboard

*NB. In ESPHome web installer, following flashing the board, you may need to press reset button to force a board reset.*  

In Home Assistant:

* Click the [Settings] Link (Bottom Left of screen)
* Click [Devices and Services]

This should show the discovered page.





##  Example Code

Some example code will be posted into the [code area](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/tree/main/Code).

[DitroniX Home Assistant and ESPHome documentation](https://ditronix.github.io/projects/home-assistant/)
