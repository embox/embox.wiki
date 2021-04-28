# Running Qt on STM32F7Discovery

You can try `moveblocks` and `animatedtiles` Qt applications with [STM32F7 Discovery boards](https://github.com/embox/embox/wiki/STM32F7DISCOVERY).

## Getting OpenOCD
You will need **OpenOCD >= 0.11.0**. You can download it [here](http://openocd.org/getting-openocd/).

## Configure and build Qt

#### 32F769IDISCOVERY:
```
$ make confload-project/qt4/stm32f769i_discovery
$ make -j$(nproc)
```
#### 32F746GDISCOVERY:
```
$ make confload-project/qt4/stm32f746g_discovery
$ make -j$(nproc)
```

## Run

Start OpenOCD. If you built OpenOCD from sources:
```
$ cd openocd/tcl
$ sudo ../src/openocd -f board/stm32f769i-disco.cfg
```

Run GDB:
```
$ ./scripts/gdb_run_stm32f7_qspi.sh
```