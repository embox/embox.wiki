[GY-30](https://okystar.com/product-item/light-sensor-gy-30-oky3457/) is light intensity sensor which you can connect through I2C to your board (sensor [datasheet](http://www.elechouse.com/elechouse/images/product/Digital%20light%20Sensor/bh1750fvi-e.pdf)).

<img src="https://core-electronics.com.au/media/catalog/product/cache/1/image/650x650/fe1bcd18654db18f328c2faaaf3c690a/d/e/device9_1000.jpg" width="320" height="240" align="right">

Here will show how to use this sensor with STM32F4-Discovery board.

* Configure `platform/stm32/f4/stm32f4-discovery` template. Refer to our [guide](https://github.com/embox/embox/wiki/STM32F4DISCOVERY).
* Now edit conf/mods.conf:

   * Add I2C driver: `include embox.driver.i2c.stm32_i2c_f4`

   * Add I2C1 bus to which sensor will be connected: `include embox.driver.i2c.stm32_i2c1`

   * Finally, add `gy_30` command to access gy-30: `include embox.cmd.hardware.sensors.gy_30`

* Build and flash Embox, then connect with minicom. Refer to our [guide](https://github.com/embox/embox/wiki/STM32F4DISCOVERY) again.
* Connect the sensor sensor to I2C1 bus (GND, VCC, SCL, SDA). You can find corresponding pins in the config file `src/drivers/i2c/adapters/stm32/i2c_conf_f4.h`
* Run `gy_30 -h` for help or `gy_30 -s 1 -m continuous_hres` to see value in Lux printing every second on the screen.

