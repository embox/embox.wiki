 * Install [OpenOCD](https://yip.su/2F8v24).
 * Flash Embox image
* You can use minicom to connect to your board serial port:
```
sudo minicom -D /dev/tty<XXX>
```
E.g. for stm32f7:
```
sudo minicom -D /dev/ttyACM0
```

### Flash and debug with OpenoCD and arm-none-eabi-gdb

 * Install [OpenOCD](https://yip.su/2F8v24).
 * Connect to your board with `openocd`:

 ```
 $ sudo openocd -f /usr/share/openocd/scripts/board/<your stm32 board>.cfg

 ```

 * Load Embox with usual gdb (`arm-none-eabi-gdb` or `gdb-multiarch`) commands:

 ```
 $ arm-none-eabi-gdb build/base/bin/embox
 (gdb) target remote :3333
 (gdb) monitor reset halt
 (gdb) load
 ```
That's all. Now you Embox image loaded and you will be able to use it. For example, connect to a serial port. You can also use gdb for debugging the image.

N.B. ARM gdb packet may have different names in various distributives! Known `gdb` names: gdb-multiarch (Ubuntu) and arm-none-eabi-gdb (Arch).

N.B. You can invoke `openocd` without `sudo` when you are in `plugdev` group.

### Flash with OpenoCD

Short command for uploading of Embox image with openocd (for stm32f1xx and st-link):
```
openocd -f interface/stlink.cfg -f target/stm32<xxx>.cfg -c init -c "reset halt" -c "flash write_image erase build/base/bin/embox"
```
If you have error with st-link error with connecting to target, you can try this (reset st-link):
```
sudo openocd -s /usr/local/share/openocd/scripts/ -f "interface/stlink.cfg" -f "target/stm32f7x.cfg" -c "reset_config srst_only srst_nogate connect_assert_srst"
```
After successful uploading you will see something like this:
```
wrote 125952 bytes from file build/base/bin/embox in 6.773030s (18.160 KiB/s)
```
### Building OpenOCD from sources

First of all, it is required to install the following packages:
```
sudo apt-get install libusb-1.0-0-dev libtool
```

You can get the last OpenOCD version [here](http://openocd.org/getting-openocd/).

* As an archive. Then extract and build:
```
cd <OPENOCD_PATH>
./configure
make
```
* As git cloning:
```
cd <OPENOCD_PATH>
./bootstrap
./configure
make
```

Now you can try OpenOCD:
```
cd <OPENOCD_PATH>/tcl
sudo ../src/openocd -f board/<your stm32 board>.cfg

```
### Troubleshooting with erasing device
Sometimes you can meet troubles with erasing device, it looks like this in gdb:
```
(gdb) load
Error erasing flash with vFlashErase packet
```
or in OpenOCD:
```
Error: Flash sector_erase failed on sector 0
Error: failed erasing sectors 0 to 51
Error: flash_erase returned -902
```
You can solve this problem with stlink-tools:
```
sudo apt install stlink-tools
st-flash erase
st-flash --connect-under-reset erase
```