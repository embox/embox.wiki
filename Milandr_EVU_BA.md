configuration
`make confload-platform/baikal/evu_ba`

openocd

`./bin/openocd -f ~/work/baikal/mcu-sdk-linux-1.3/Tools/OpenOCD/share/openocd/scripts/board/bmcu_evu-ba.cfg`

gdb
connect
`tar ext:3336`

load
```
monitor bmcu_clocks_25mhz
monitor bmcu_flash_erase
load
```

breakpoints
hardware breakpoints are used `hb`
