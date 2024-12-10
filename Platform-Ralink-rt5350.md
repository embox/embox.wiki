This page describes platform Ralink RT5350

## Build
```
make confload-platform/ralink/rt5350
make
```
## Loading
Use following commands in bootloader console
* For 'breed' bootloader
```
wget http://192.168.1.2/embox.bin
boot raw 0x80000000
```
* For u-boot
```
tftpload 80000000
go 80000000
```


