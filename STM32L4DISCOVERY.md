[B-L475E-IOT01A](https://www.st.com/content/st_com/en/products/evaluation-tools/product-evaluation-tools/mcu-mpu-eval-tools/stm32-mcu-mpu-eval-tools/stm32-discovery-kits/b-l475e-iot01a.html) is a STM32L4 Discovery IoT node featurnig 1-MiB Flash memory and 128-Kbyte RAM.

<img src="https://www.st.com/content/ccc/fragment/product_related/rpn_information/board_photo/group0/ef/89/09/fb/4d/4e/4b/1c/image_b-l475e-iot01a/files/b_l475e_iot01a.jpg/_jcr_content/translations/en.b_l475e_iot01a.jpg" width="320" align="right">

The board has integrated debugger that allows to program it with single USB-A-USB-micro-B wire. You can run and test Embox after a few quite simple steps.

 * Configure and compile with `platform/stm32/l4/stm32l4-discovery` template.
 * Connect with OpenOCD:
 ```
 $ sudo openocd -f /usr/share/openocd/scripts/board/stm32l4discovery.cfg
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
