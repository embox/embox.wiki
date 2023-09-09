# MAiX BiT

[MAiX BiT](https://www.seeedstudio.com/Sipeed-MAix-BiT-for-RISC-V-AI-IoT-p-2872.html) is based on Kendryte K210 microcontroller (RISCV64 dual core SoC).

<img src="https://raw.githubusercontent.com/SeeedDocument/Outsourcing/master/Sipeed%20Pic/Sipeed-Bit-intro.jpg" width="400" align="right">

## build & flash

- build

Please use maixbit template.

```sh
$ make confload-riscv64/maixbit
$ make
```

- Install [kflash](https://github.com/kendryte/kflash.py)
```sh
$ sudo pip3 install kflash
```

- flash binary

```sh
$ ./scripts/maixbit-flash.sh <K210_PORT>
```

When you connect Maix bit to PC, two serial port will appear.
One of them is the K210 port.
You need to specify the K210 port(default is /dev/ttyUSB0).

E.g.
```sh
$ ls /dev/ttyUSB*
/dev/ttyUSB0  /dev/ttyUSB1
$ ./scripts/maixbit-flash.sh /dev/ttyUSB0
```

## Debug

### openocd

https://github.com/qingpeng9802/build-maix-bit-k210-bare-metal-debug-dev-env

### embox kgdb

* add this to ./conf/mods.conf

```
include embox.arch.riscv.sw_breakpoint_ops
include embox.arch.riscv.gdbstub
include embox.kernel.kgdb
```

* launch GDB

```
$ gdb-multiarch ./build/base/bin/embox
...
(gdb) set serial baud 115200
(gdb) target remote /dev/ttyUSB0
```

## GPIO

GPIO driver is work in progress.
We can use GPIO3(I/O pin 24) and RGB LEDs now.
Now you can use 4 (0..3) GPIO in the PORT0
pin   | function
----------------
0     | Red built-in 
1     | Green built-in
2     | Blue built-in
3     | I/O pin 24

LED connection: I/O pin24 -> LED -> GND

### blink

We can blink LED using `pin` command: `pin GPIO0 <num> blink`
With the following command, you launch blinking Red built-in LED
```
$ pin GPIO0 0 blink
```


