[NUCLEO-F207ZG](https://www.st.com/en/evaluation-tools/nucleo-f207zg.html) is an STM32F2 Nucleo board featuring 1-MiB Flash memory and 128-Kbyte RAM.

<img src="https://www.st.com/bin/ecommerce/api/image.PF262651.en.feature-description-include-personalized-no-cpn-large.jpg" width="320" align="right">

The board has an integrated debugger that allows to program it with single USB-A-USB-mini-B wire. You can run and test Embox after a few quite simple steps.

 * Configure and compile with `platform/stm32/f2/nucleo_f207zg` template.
 * Open a terminal with /dev/ttyACM0 and baudrate 115200 for example minicom:
 ```
 sudo minicom -D /dev/ttyACM0
 ```
 * Connect with OpenOCD:
 ```
 $ sudo ../src/openocd -f interface/stlink-v2-1.cfg -f target/stm32f2x.cfg
 ```
 * Load Embox with usual gdb commands
 ```
 $ arm-none-eabi-gdb build/base/bin/embox
 (gdb) target remote :3333
 (gdb) monitor reset halt
 (gdb) load
 (gdb) continue
 ```

You can refer our How-to-flash [guide](https://github.com/embox/embox/wiki/How-to-flash-and-run-STM32-boards) for more details.

The default configuration includes `ping`, `telnetd` and `httpd`. You need to modify network settings for your subnet to use it.
