The ESP32-C6 chip features built-in hardware filters to remove unwanted glitch pulses from the input GPIO.  This can help reduce false triggering of the interrupt and equally prevent a noise being routed to the peripheral side.

Not all Raspberry Pi pins are connected to the ESP32-C6 GPIOs, so only those that do, can make use of the glitch filter.

ESP32-C6 provides 8 flexible glitch filters, any of the GPIO’s can be configured to a glitch filter.

The glitch filter is disabled by default, and can be enabled by calling [gpio_glitch_filter_enable()](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c6/api-reference/peripherals/gpio.html#_CPPv425gpio_glitch_filter_enable27gpio_glitch_filter_handle_t). 

To ‘recycle’ the filter, you can call [gpio_del_glitch_filter()](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c6/api-reference/peripherals/gpio.html#_CPPv422gpio_del_glitch_filter27gpio_glitch_filter_handle_t). 

Please note, before deleting the filter, you should disable it first by calling [gpio_glitch_filter_disable()](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c6/api-reference/peripherals/gpio.html#_CPPv426gpio_glitch_filter_disable27gpio_glitch_filter_handle_t).
Further examples to follow.

## Related board reference

[Board devices and functions](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/wiki/Board-Devices-and-Functions) connects the devices with their purpose, interfaces, and firmware references.
