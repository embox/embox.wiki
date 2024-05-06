## Build embox with vostok_vg015_dev template
```
make confload-platform/vostok/vostok_vg015_dev; make
```

## Flash the firmware

1. Build [openocd-k1921vk](https://github.com/DCVostok/openocd-k1921vk)

2. Run openocd

```
cd ~/git/openocd-k1921vk/tcl/
sudo ../src/openocd  -f board/vostok_vg015_dev.cfg
```
3. Run riscv64-unknown-elf-gdb
In 'embox' folder 
```
riscv64-unknown-elf-gdb build/base/bin/embox
```

## Start serial terminal 
Use `/dev/ttyUSB0`

```
picocom /dev/ttyUSB0 -b 115200 --omap delbs
```
or
```
minicom -D /dev/ttyUSB0
```

