# MAiX BiT

[MAix BiT](https://www.seeedstudio.com/Sipeed-MAix-BiT-for-RISC-V-AI-IoT-p-2872.html) is based on Kendryte K210 microcontroller (RISCV64 dual core SoC).

## how to flash and run

- Install [kflash](https://github.com/kendryte/kflash.py)
```sh
$ sudo pip3 install kflash
```

- flash binary

```sh
$ objcopy --input-target=elf64-little --output-target=binary firmware.elf firmware.bin
$ kflash -p /dev/tty<XXX> firmware.bin
```

When you connect Maix bit to PC, two serial port will appear.
One of them is the K210 and the other is ESP32 module.
You need to specify the K210 port.

E.g.
```sh
$ ls /dev/ttyUSB*
/dev/ttyUSB0  /dev/ttyUSB1
$ kflash -p /dev/ttyUSB0 firmware.bin
```