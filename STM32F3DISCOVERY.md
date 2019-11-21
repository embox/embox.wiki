[STM32F3DISCOVERY](https://www.st.com/en/evaluation-tools/stm32f3discovery.html) has STM32F303VCT6 microcontroller featuring 256-Kbyte Flash memory, 48-Kbyte RAM.

<img src="https://www.st.com/content/ccc/fragment/product_related/rpn_information/board_photo/8e/9b/f4/fd/3f/3b/4a/e7/stm32f3discovery.jpg/files/stm32f3discovery.jpg/_jcr_content/translations/en.stm32f3discovery.jpg" width="320" align="right">

The board has integrated debugger that allows to program it with single USB-A-USB-mini-B wire. You can run and test Embox after a few quite simple steps.

 * Configure and compile with `arm/stm32f3-discovery` template.
 * Connect with OpenOCD:
 ```
 $ sudo openocd -f /usr/share/openocd/scripts/board/stm32f3discovery.cfg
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

### POSIX support

As for any other template in Embox, you are able to use POSIX libraries, e.g. pthreads. You can refer to our [Quick Start guide](https://github.com/embox/embox/wiki/Quick-Start) to get started with development under Embox.

### More examples

You can also try templates `platform/stm32f3_agents` and `platform/stm32f3_sensors` to see how to use sensors (gyro, accelerometer, etc.) and control servo and motors with Embox.
