[NUCLEO-H745ZI-Q](https://www.st.com/en/evaluation-tools/nucleo-h745zi-q.html) is an STM32H7 Nucleo board with dual core STM32H745ZI MCU

<img src="https://www.st.com/bin/ecommerce/api/image.PF265554.en.feature-description-include-personalized-no-cpn-large.jpg" width="320" align="right">

The board has an integrated debugger that allows to program it with single USB-A-USB-mini-B wire. You can run and test Embox after a few quite simple steps.

 * Configure and compile with `platform/stm32/h7/nucleo_h745zi_q` template.
 * Connect with OpenOCD:
 ```
 $ sudo openocd -f /usr/share/openocd/scripts/board/st_nucleo_h745zi.cfg
 ```
   If there is no 'st_nucleo_h745zi.cfg' in your OpenOCD. You should get a newer version or build from sources as described in [guide](https://github.com/embox/embox/wiki/How-to-flash-and-run-STM32-boards) 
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

