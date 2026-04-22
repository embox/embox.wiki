# I2C

To use I2C devices, add an I2C bus driver to `mods.conf`. For example, for sabrelight:

```
include embox.driver.i2c.imx_i2c(log_level="LOG_ERR")

@Runlevel(2) include embox.driver.i2c.imx_i2c1(
base_addr=0x21A0000, irq_num=68, i2c_pins_select=0)

@Runlevel(2) include embox.driver.i2c.imx_i2c2(
base_addr=0x21A4000, irq_num=69, i2c_pins_select=1)
```

Then enable the driver in `ardupilot/libraries/AP_HAL/boards/embox.h`. Example:

```
#define AP_BARO_ENABLED 1
#define AP_BARO_BMP280_ENABLED 1
#define AP_BARO_PROBE_EXT_PARAMETER_ENABLED 1
#define HAL_BARO_PROBE_EXT_DEFAULT 7
```

---

# SPI

To use SPI devices, add an SPI bus driver to `mods.conf`. For example, for sabrelight:

```
include embox.driver.spi.imx6_ecspi

/* there is an 'sst25vf016b' flash device on this bus */
@Runlevel(1) include embox.driver.spi.imx6_ecspi1(
base_addr=0x02008000, pins_group=1)

@Runlevel(1) include embox.driver.spi.imx6_ecspi2(
base_addr=0x0200c000, pins_group=1)
```

Then enable the device in `mods.conf`. Example:

```
include embox.driver.spi.spi2_dev0(
cs_port=2, cs_pin=20, dev_name="mpu6000")
```

Make sure to remember the `dev_name`, as it will be used later.

Finally, enable the device in  
`ardupilot/libraries/AP_HAL/boards/embox.h`:

```
#define HAL_INS_PROBE_LIST
PROBE_IMU_SPI(Invensense, "mpu6000", ROTATION_YAW_90);
```

Where:
- The first argument of `PROBE_IMU_SPI` is the driver name from `libraries/AP_InertialSensor/`
- `"mpu6000"` must match the `dev_name`
- The remaining arguments are ArduPilot-specific parameters