# Description
[MIK32-DEV](https://tellur-el.ru/catalog/razrabotka_i_konstruirovanie_1/otladochnye_platy_1/323392/) is an board based on RISCV MCU (K1948VK018)
<img src="https://tellur-el.ru/upload/iblock/31f/ye1ajon1n25jgqdd1azhwu13pk2lcajz/c96c1c6c_9a86_11ee_b230_000c29da4576_444dae77_ceed_11ee_ae8e_0050568bb3a7.resize1.jpg" width="320" align="right">

## Build embox with mik32_dev template
```
make confload-platform/mikron/mik32; make
```

## Flash the firmware


1. Download [mik32-uploader](https://github.com/MikronMIK32/mik32-uploader)
```
   git clone git@github.com:MikronMIK32/mik32-uploader.git
```

2. Run mik32-uploader (flash the board)
```
./platform/mikron/scripts/uploader_run.sh <OPENOCD> <MIK32-UPLOADER_DIR>
```
where
OPENOCD - openocd on ypur host
MIK32-UPLOADER_DIR - dir where mik32-uploader was downloaded

for example:
```
./platform/mikron/scripts/uploader_run.sh openocd ~/mikron/mik32-uploader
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


## Debuging
### Run openocd
```
./platform/mikron/scripts/openocd_run.sh <OPENOCD> <MIK32-UPLOADER_DIR>
```


3. Run riscv64-unknown-elf-gdb
In 'embox' folder 
```
riscv64-unknown-elf-gdb build/base/bin/embox
```

