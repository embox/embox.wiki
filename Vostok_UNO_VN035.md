## Build embox with vostok_uno_vn035 template
```
make confload-platform/vostok/vostok_uno_vn035; make
```

## Flash the firmware

### Method #1: Flash with builtin bootloader

1. Create a Python virtual environment and install [k1921vkx_flasher](https://github.com/DCVostok/k1921vkx_flasher) in it
```
python -m venv ~/venv_k1921vkx_flasher
source  ~/venv_k1921vkx_flasher/bin/activate
pip install "k1921vkx_flasher @ git+https://github.com/DCVostok/k1921vkx_flasher.git"
```
2. Flash embox
```
k1921vkx_flasher -cwvE -f mflash -n main -F 0x00000000 -p /dev/ttyUSB0 -b 460800 --file build/base/bin/embox.bin
```
*Note:* If you don't have write access to `/dev/ttyUSB0` run `sudo chmod 666 /dev/ttyUSB0`

### Method #2: Flash with st-link

1. Install [openocd-k1921vk](https://github.com/DCVostok/openocd-k1921vk)

2. Erase bootloader according to [Activate_JTAG](https://github.com/DCVostok/vostok-1-frmwrk-vn-arduino/blob/main/doc/Activate_JTAG.md)

3. Flash embox
```
sudo openocd -f interface/stlink-v2.cfg -f target/k1921vk035.cfg -c "transport select hla_swd; program {build/base/bin/embox} 0x00000000 verify reset; shutdown;"
```

## Start serial terminal 
```
picocom /dev/ttyUSB0 -b 115200 --omap delbs
```

You should see the embox welcome message and diagnostic info:
```
[info] Interrupt controller: cortexm_nvic
[info] Embox kernel start
[info] runlevel: init level is 0
[info] unit: initializing (null).(null)
[info] unit: initializing (null).(null)
[info] unit: initializing (null).(null)
[info] unit: initializing (null).(null)
[info] unit: initializing (null).(null)
[info] runlevel: init level is 1
[info] unit: initializing (null).(null)
[info] unit: initializing (null).(null)
[info] unit: initializing (null).(null)
[info] runlevel: init level is 2
[info] unit: initializing (null).(null)


Started shell [diag_shell] on device [diag]
loading start script:

Welcome to Embox
embox>
```

If you do not see this message, reset the board using the reset button without closing the serial terminal.

## Example usage: blink with the onboard led 
```
pin GPIOB 5 blink
```
