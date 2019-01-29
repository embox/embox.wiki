The board has integrated debugger that allows to program it with single USB-A-USB-mini-B wire. You can run and test Embox after few quite simple steps. Please, read it all before doing anything.
 * Install OpenOCD v0.6.0 or later (see [here](https://github.com/embox/embox/wiki/Running-Embox-on-STM32xxDIscovery#building-openocd-from-sources)). NOTE: STM32F7 requires OpenOCD >= 0.10.0
 * Configure and compile with *arm/stm32xx* template. Currently supported templates:
    * arm/stm32f7cube for stm32f7discovery
    * arm/stm32f4cube for stm32f4discovery
    * arm/stm32f3cube for stm32f3discovery
    * arm/stm32_vl for stm32vldiscovery
 * In command line run

 ```
 $ sudo openocd -f /usr/share/openocd/scripts/board/stm32XXdiscovery.cfg
 ```

 where XX is 'vl', 'f3', 'f4', 'f7'
 * Load Embox with usual gdb commands

 ```
 $ arm-none-eabi-gdb build/base/bin/embox
 (gdb) target extended-remote :3333
 (gdb) monitor halt
 (gdb) load
 (gdb) monitor reset
 ```

* You can use minicom:
```
sudo minicom -D /dev/tty<XXX>
```

E.g. for stm32f7:
```
sudo minicom -D /dev/ttyACM0
```

N.B. Invoking host `gdb` should be enough for loading embox firmware but for real debuging `gdb-multiarch` (Ubuntu) or `arm-none-eabi-gdb` (Debian, Arch) are required.

N.B. You can invoke `openocd` without `sudo` when you are in `plugdev` group.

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
sudo ../src/openocd -f board/stm32f7discovery.cfg
```