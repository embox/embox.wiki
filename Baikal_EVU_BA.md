Documentation for Baikal-U MCU [https://www.baikalelectronics.ru/about/press-center/news/4905/](https://www.baikalelectronics.ru/about/press-center/news/4905/)
 
## configuration
```
make confload-platform/baikal/evu_ba
```

## openocd
```
cd <path to SDK>/mcu-sdk-linux-1.3/Tools/OpenOCD/
./bin/openocd -f ./share/openocd/scripts/board/bmcu_evu-ba.cfg
```
## gdb
### connect
```
tar ext:3336
```

### load
```
monitor bmcu_clocks_25mhz
monitor bmcu_flash_erase
load
```

### breakpoints
hardware breakpoints are used
```
hb
```
