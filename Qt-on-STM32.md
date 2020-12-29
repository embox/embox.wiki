# Running Qt on STM32F7Discovery

You can try `moveblocks` and `animatedtiles` Qt applications with [STM32F7 Discovery boards](https://github.com/embox/embox/wiki/STM32F7DISCOVERY).

### 32F769IDISCOVERY

1. Build Embox with Qt:
```
make confload-project/qt4/stm32f769i_discovery
make -j$(nproc)
```

2. Split embox ELF file into embox_qt.elf and qt.bin, which will be copied to your TFTP folder:
```
./conf/qt_bin_create.sh
```

You may see `warning: Empty loadable segment detected`, but it's normal.

3. [Flash `embox_qt.elf`](https://github.com/embox/embox/wiki/How-to-flash-and-run-STM32-boards) with openOCD. 
4. Insert Ethernet cable and run start your board.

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