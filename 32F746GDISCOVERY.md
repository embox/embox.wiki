[32F746GDISCOVERY](https://www.st.com/en/evaluation-tools/32f746gdiscovery.html) has STM32F746NGH6 microcontroller featuring 1 Mbytes of Flash memory and 340 Kbytes of RAM.

<img src="https://www.st.com/content/ccc/fragment/product_related/rpn_information/board_photo/group0/ea/c4/6d/73/c3/f5/46/e2/stm32f746g-disco/files/stm32f746g-disco.jpg/_jcr_content/translations/en.stm32f746g-disco.jpg" width="320" align="right">

The board has integrated debugger that allows to program it with single USB-A-USB-mini-B wire. You can run and test Embox after a few quite simple steps.

 * Configure and compile with `arm/stm32f7cube` template.
 * Connect with OpenOCD:
 ```
 $ sudo openocd -f /usr/share/openocd/scripts/board/stm32f7discovery.cfg
 ```
 * Load Embox with usual gdb commands
 ```
 $ arm-none-eabi-gdb build/base/bin/embox
 (gdb) target extended-remote :3333
 (gdb) monitor halt
 (gdb) load
 (gdb) monitor reset
 ```

Since this board has a virtual COM port integrated with mini-USB power supply port, you even don't need serial port cable. Just plug connect with minicom:

```
sudo minicom -D /dev/ttyACM0
```

You can refer our How-to-flash [guide](https://github.com/embox/embox/wiki/How-to-flash-and-run-STM32-boards) for more details.

### POSIX support

As for any other template in Embox, you are able to use POSIX libraries, e.g. pthreads. You can refer to our [Quick Start guide](https://github.com/embox/embox/wiki/Quick-Start) to get started with development under Embox.

### Networking

You are able to use `ping`, `telnetd` and `httpd` with this template. Just plug in Ethernet cable in the board and your PC. You can also edit `conf/start_script.inc` and re-build Embox to set up another IP address of the board if required.

### Sound
We have ported [PJSIP](https://www.pjsip.org/) to Embox, so you can try to call through the server or directly to your PC. Read more about PJSIP and audio playing/recording [here](https://github.com/embox/embox/wiki/AUDIO-on-STM32).

### Graphics
You can use [Nuklear](https://github.com/vurtun/nuklear) gui library. Try template `platform/nuklear/stm32f7`.
