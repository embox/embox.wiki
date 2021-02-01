# Running Qt on STM32F7Discovery

You can try `moveblocks` and `animatedtiles` Qt applications with [STM32F7 Discovery boards](https://github.com/embox/embox/wiki/STM32F7DISCOVERY).

### 32F769IDISCOVERY
#### Configure
```
make confload-project/qt4/stm32f769i_discovery
```
By default tftp loading version is used. You need to set up your network settings. Modify conf/rootfs/network for this purpose
```
iface eth0 inet static
	address 192.168.2.128
	netmask 255.255.255.0
	gateway 192.168.2.1
	hwaddress aa:bb:cc:dd:ee:02
```
Also you need to set up tftp server in the conf/system_start.inc file; To do this you have to modify follow string:
```
"qspi_loader qt.bin 192.168.2.1",
```

#### Build Embox with Qt:
```
make -j$(nproc)
```

#### Prepare Qt image (qt.bin)
Split embox ELF file into **embox_qt.elf** and **qt.bin**.
```
./conf/qt_bin_create.sh
```

You may see `warning: Empty loadable segment detected`, but it's normal.

#### Flash Embox
[Flash `embox_qt.elf`](https://github.com/embox/embox/wiki/How-to-flash-and-run-STM32-boards) with openOCD.

#### Flash Qt image
 Insert Ethernet cable and run start your board. Embox will load and flash Qt image (qt.bin) into QSPI flash, and then started 'animationtiles'

#### Run Qt image without tftpboot
Commented or deleted the line
```
//"qspi_loader qt.bin 192.168.2.1",
```
rebuild Embox
```
make
```
and flash it with OpenOCD again.

### 32F746GDISCOVERY

Watch the video on [Youtube](https://www.youtube.com/watch?v=_BpWQCtW02M).

Brief instruction:

1. Build Embox with Qt:
```
 	make confload-project/qt4/stm32f746g_discovery
 	make -j$(nproc)
```
2. Split embox ELF file into embox_qt.elf and qt.bin, which will be automatically copied to your TFTP folder:
```
./conf/qt_bin_create.sh
```

You may see `warning: Empty loadable segment detected`, but it's normal.

3. Now load `qt.bin` to QSPI memory:
* Build another Embox and use it to flash QSPI with `qt.bin`:
  * Clone Embox once more to some another folder - `git clone https://github.com/embox/embox ~/git/embox_loader`
  * `cd ~/git/embox_loader`.
  * Compile and flash Embox as usual (`make confload-arm/stm32f764g-discovery && make`). Refer to this [guide](https://github.com/embox/embox/wiki/How-to-flash-and-run-STM32-boards) for more details.
* Load `qt.bin` to QSPI. Refer to this [guide](https://github.com/embox/embox/wiki/STM32F7DISCOVERY#loading-files-to-qspi) for more details. Exit after qt.bin will be loaded to QSPI.

3. [Flash `embox_qt.elf`](https://github.com/embox/embox/wiki/How-to-flash-and-run-STM32-boards)  with openOCD.
4. Insert Ethernet cable and run start your board.