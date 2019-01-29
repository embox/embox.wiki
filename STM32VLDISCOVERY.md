[STM32VLDISCOVERY](https://www.st.com/en/evaluation-tools/stm32vldiscovery.html) has STM32F100RBT6B microcontroller, 128 KB Flash memory, 8 KB RAM.

<img src="https://github.com/embox/embox/wiki/images/platforms/stm32discovery.jpg" width="320" height="240" align="right">

The board has integrated debugger that allows to program it with single USB-A-USB-mini-B wire. You can run and test Embox after a few quite simple steps.

 * Configure and compile with `arm/stm32_vl` template.
 * Connect with OpenOCD:
 ```
 $ sudo openocd -f /usr/share/openocd/scripts/board/stm32vldiscovery.cfg
 ```
 * Load Embox with usual gdb commands
 ```
 $ arm-none-eabi-gdb build/base/bin/embox
 (gdb) target extended-remote :3333
 (gdb) monitor halt
 (gdb) load
 (gdb) monitor reset
 ```

You can refer our How-to-flash [guide](https://github.com/embox/embox/wiki/How-to-flash-and-run-STM32-boards) for more details.
