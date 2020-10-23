[NUCLEO-L476RG](https://www.st.com/en/evaluation-tools/nucleo-l476rg.html) is an STM32L4 Nucleo board featuring 1-MiB Flash memory and 128-Kbyte RAM.

<img src="https://www.st.com/bin/ecommerce/api/image.PF261636.en.feature-description-include-personalized-no-cpn-large.jpg" width="320" align="right">

The board has an integrated debugger that allows to program it with single USB-A-USB-micro-B wire. You can run and test Embox after a few quite simple steps.

 * Configure and compile with `platform/stm32/l4/nucleo_l476rg` template.
 * Connect with OpenOCD:
 ```
 $ sudo openocd -f /usr/share/openocd/scripts/board/st_nucleo_l476rg.cfg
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
