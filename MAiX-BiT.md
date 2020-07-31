# MAiX BiT

[MAix BiT](https://www.seeedstudio.com/Sipeed-MAix-BiT-for-RISC-V-AI-IoT-p-2872.html) is based on Kendryte K210 microcontroller (RISCV64 dual core SoC).

<img src="https://raw.githubusercontent.com/SeeedDocument/Outsourcing/master/Sipeed%20Pic/Sipeed-Bit-intro.jpg" width="400" align="right">

## build & flash

- build

Please use maixbit template(maixbit branch only now).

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
$ kflash -p /dev/tty<XXX> build/base/bin/embox.bin
```

When you connect Maix bit to PC, two serial port will appear.
One of them is the K210 port.
You need to specify the K210 port.

E.g.
```sh
$ ls /dev/ttyUSB*
/dev/ttyUSB0  /dev/ttyUSB1
$ kflash -p /dev/ttyUSB0 build/base/bin/embox.bin
```