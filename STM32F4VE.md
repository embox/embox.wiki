[STM32F4VE](https://stm32-base.org/boards/STM32F407VET6-STM32-F4VE-V2.0.html) is the evaluation board based on [STM32F407VET6](https://www.st.com/en/microcontrollers-microprocessors/stm32f407ve.html) microcontroller and includes 8MHz (HSE) and 32768Hz (LSE) quartz oscillators, Lithium DR 220 3V battery for RTC, flash ROM chip W25Q16 and several connectors: GPIO, JTAG, serial(TTL-UART), SD-card, USB, ILI9341 TFT 320x240 LCD and [nRF24L01 module](https://stm32-base.org/boards/STM32F407VET6-STM32-F4VE-V2.0.html#nRF24L01-module-header).

<img src="https://stm32-base.org/assets/img/boards/STM32F407VET6_STM32_F4VE_V2.0-1.jpg" width="320" align="right">

You can run and test Embox on this board after a few quite simple steps:

  * Prepare some hardware environment:

    * Power up your board with USB-A-USB-mini-B cable;
    * This board needs some external debugger to upload and debug programm. You have to properly connect it (SWCLK, SWDIO, GND) to JTAG connector;
    * To communicate with Embox connect USB-serial (TTL) cable to 4-pin serial connector (use Tx, Rx and GND).

  * Configure and compile with `platform/stm32/f4/stm32f4ve` template:
```
$ make confload-platform/stm32/f4/stm32f4ve
$ make
```
  * Connect with OpenOCD:

In case of using ST-LINK V2 dongle command line will look as follows (in new terminal window)
 ```
 $ openocd -f interface/stlink.cfg -f target/stm32f4x.cfg
 ```
 * Start new terminal and connect with board stdio
 ```
 $ sudo minicom -D /dev/ttyACM0
```

 * Load Embox with usual gdb commands
 ```
 $ arm-none-eabi-gdb build/base/bin/embox
 (gdb) target remote :3333
 (gdb) monitor reset halt
 (gdb) load
 (gdb) continue
 ```
  * Enjoy

You can refer our How-to-flash [guide](https://github.com/embox/embox/wiki/How-to-flash-and-run-STM32-boards) for more details.
