# Patched Qemu
To install qemu with I2C barometet BMP280 and SPI IMU MPU6000 clone it:
```
git clone https://gitlab.com/DmitryPilyuk/qemu.git
```
Setup environment to build Qemu https://www.qemu.org/docs/master/devel/build-environment.html

And build:
```
cd qemu
mkdir build
cd build
../configure
make
```

In ardupilot/libraries/AP_HAL/boards/embox.h uncomment:
```
// #define AP_BARO_BMP280_ENABLED 0
// #define AP_BARO_PROBE_EXT_PARAMETER_ENABLED 0

// Uncomment this to use BMP280 baro
#define AP_BARO_ENABLED 1
#define AP_BARO_BMP280_ENABLED 1
#define AP_BARO_PROBE_EXT_PARAMETER_ENABLED 1
#define HAL_BARO_PROBE_EXT_DEFAULT 7
```
And
```
// Uncomment this to use MPU6000 IMU
#define PROBE_IMU_SPI(driver, devname, args ...) ADD_BACKEND(AP_InertialSensor_ ## driver::probe(*this,hal.spi->get_device(devname),##args))

#define HAL_INS_PROBE_LIST PROBE_IMU_SPI(Invensense, "mpu6000", ROTATION_YAW_90);
```

Configure and build embox:
```
make confload-ext_project/ArdupilotEmbox/embox_sabrelight
make -j16
```
More here [[Arducopter-HAL-Embox]]

Run embox with ardupilot:
```
AUTOQEMU_PREFIX=path/to/qemu/build/ ./scripts/qemu/auto_qemu -device bmp280,bus=i2c-bus.0,address=0x76
```

