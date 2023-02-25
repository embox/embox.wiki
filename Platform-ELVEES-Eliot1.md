This page describes how to work with Embox on 'ELIoT_MO' dev-board based on [Eliot MCU](https://elvees.ru/chip/processors-multicore/eliot).

=== Enviroment ===
==== openocd ====
You need special 'openocd' to work with this board. To get it you can downloads SDK
 * Windows: https://box.elvees.com/index.php/s/WaQg2dZ2dN7Rykw
 * Linux: https://box.elvees.com/index.php/s/zZHrCaKbbdWc5AN

You can find the binary version in 'ELVEES-Eliot1.SDK/openocd' folder

to run 'openocd' move into 'ELVEES-Eliot1.SDK/openocd' folder and use the following line:
```
./bin/openocd -f interface/cmsis-dap.cfg -f board/eliot1.cfg
```

==== privite bootloader ====
It needs to flash security bootloader to work with 'embox' on this board. You can find it in 'ELVEES-Eliot1.SDK/devices/eliot1/gcc/simple_bootloader' folder 

=== Embox ===
==== Building ====

Use template 'platform/elvees/eliot1'
  ```
  make confload-platform/elvees/eliot1
  make
  ```

==== Flashing ====
You can use the openocd and arm-none-eabi-gdb as usual for flashing Embox image.
 * run 'openocd'
   ```
   ./bin/openocd -f interface/cmsis-dap.cfg -f board/eliot1.cfg
   ```

 * in another console run gdb with embox image
   `arm-none-eabi-gdb build/base/bin/embox`
 * connect gdb to openocd
   `tar ext:3333`
 * flash the image
   ```
   monitor reset halt
   load
   ```
 * run embox
   `continue`

