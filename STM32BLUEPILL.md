[STM32BLUEPILL](https://stm32-base.org/boards/STM32F051C8T6-Blue-Pill) has STM32F103C8T6 microcontroler, 64KB Flash memory, 20KB SRAM. Some of the BluePill has STM32F103CBT6 mcu, which doubled the Flash to 128KB.

The Original Blue Pill's miniUSB port don't support direct USB communication. But it reserved the function to be implemented by users themselves. The easiest way to flash image into Blue Pill is using a **STLINK** or some other JTAG connector.

Make sure you set **Boot0 and Boot1** to 0. Then you can run embox on stm32-bluepill by the folowing steps:

- Configure the template
  - run `make confload-platform/stm32/f1/stm32f103_bluepill` in the root directory of embox.
  - Modify the `conf/lds.conf` to fit your the storage infomation 
  ```
  /* region (origin, length) */
  ROM (0x08000000, 64K)
  RAM (0x20000000, 20K)
  ```
   - Maybe the board will out of memory when you Flash to a small size board. If so, Modify the compiling option in `conf/build.conf` from `-O2` to `-Os`.
- Compile with command `make`
- Connect the board to computer(e.g: STLINK)
- Connect with OpenOCD(take care of the stlink type):
```bash
sudo openocd -f /usr/share/openocd/scripts/interface/stlink-v2.cfg -f /usr/share/openocd/scripts/target/stm32f1x.cfg 
```
- Load Embox with usual gdb commands(`arm-none-eabi-gdb`or`gdb-multiarch`)
```
arm-none-eabi-gdb build/base/bin/embox
(gdb) target extended-remote :3333
(gdb) monitor reset halt
(gdb) load
(gdb) monitor reset
```
- Before you entry `continue` in gdb, you need to set up UART communication. You need a UART-to-USB adapter or RDC1-USB-UART adapter, then connect them this way:
```
adapter      stm32

GND   <--->   GND
5V    <--->   5V (No need to connect if board has power)
RX    <--->   TXD0/PA9
TX    <--->   RXD0/PA10
```

Whole things similar to this picture:

<img src="https://github.com/embox/embox/wiki/images/platforms/stm32_bluepillconnect.jpg" width="320" height="240">

And then run:
```bash
sudo minicom -d /dev/ttyUSB0
```
- Entry `continue` in previous gdb, you will see output from minicom like this:
```
Started shell [diag_shell] on device [diag]
loading start script:

Welcome to Embox and have a lot
embox>

```

You can refer our How-to-flash [guide](https://github.com/embox/embox/wiki/How-to-flash-and-run-STM32-boards) for more details.
