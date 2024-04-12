[STM32L152C-DISCOVERY](https://www.st.com/en/evaluation-tools/32l152cdiscovery.html?sc=stm32l152c-discovery) is a STM32L1 Discovery kit featuring 256 Kbytes of flash memory and 32 Kbytes of RAM.

<img src="https://www.st.com/bin/ecommerce/api/image.PF258515.en.feature-description-include-personalized-no-cpn-large.jpg" width="320" align="right">

The board has integrated debugger that allows to program it with single USB-A-USB-mini-B wire. You can run and test Embox after a few quite simple steps.

 * Configure and compile with `platform/stm32/l1/stm32l152c_discovery` template.
 * Connect with OpenOCD:
 ```
 $ sudo openocd -f interface/stlink-v2.cfg -f board/stm32ldiscovery.cfg
 ```
 * Load Embox with usual gdb commands
 ```
 $ arm-none-eabi-gdb build/base/bin/embox
 (gdb) target remote :3333
 (gdb) monitor halt
 (gdb) load
 (gdb) monitor reset
 (gdb) continue
 ```

You can refer our How-to-flash [guide](https://github.com/embox/embox/wiki/How-to-flash-and-run-STM32-boards) for more details.

### POSIX support

As for any other template in Embox, you are able to use POSIX libraries, e.g. pthreads. You can refer to our [Quick Start guide](https://github.com/embox/embox/wiki/Quick-Start) to get started with development under Embox.