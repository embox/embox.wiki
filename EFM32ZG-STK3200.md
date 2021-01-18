[EFM32ZG-STK3200](https://www.silabs.com/development-tools/mcu/32-bit/efm32zg-starter-kit) has EFM32ZG222F32 MCU with 32 KB Flash and 4 KB RAM.

![](https://raw.githubusercontent.com/wiki/embox/embox/images/platforms/efm32zg_stk3200.jpg)

The board has integrated debugger that allows to program it with single USB-A-USB-mini-B wire. You can run and test Embox after a few quite simple steps.

 * Configure and compile with `platform/efm32/efm32zg_stk3200` template:
     * `make confload-platform/efm32/efm32zg_stk3200`
     * `make`
 * Connect with OpenOCD:
 ```
 $ sudo openocd -f /usr/share/openocd/scripts/board/efm32.cfg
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

You can learn more details in [this article](https://anton-bondarev.medium.com/embox-on-efm32zg-stk3200-board-how-to-run-rtos-on-mcu-with-4kb-ram-26a82dc7b9d9)

How it works on the board you can see [in this video](https://www.youtube.com/watch?v=EzKcQYxe1M0)
