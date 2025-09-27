[milandr-mdr1206fi-dev](https://support.milandr.ru/products/programmno_otladochnye_sredstva/otladochnyy-komplekt-dlya-mikroskhemy-mdr1206fi/) is a developer board for mdr1206fi MCU

## OpenOCD
install prerequisites

`sudo apt-get install automake libtool libusb-1.0-0 libusb-1.0-0-dev`


### Download openocd patches
Download openocd patches for mdr1206fi from ([https://support.milandr.ru/products/mikrokontrollery_i_protsessory/mdr1206fi/](https://support.milandr.ru/products/mikrokontrollery_i_protsessory/mdr1206fi/) )
```
wget -O milandr_openocd.zip https://support.milandr.ru/upload/iblock/039/m3ba46bnbtm4dvhudaxgbt64x4d2dmyh/OpenOCD%20%D0%B4%D0%BB%D1%8F%20M%D0%9A%20%D0%9A1986%D0%92%D0%9A025,%20MDR1206,%20%D0%9A1986%D0%92%D0%9A01%20v0.2.1.zip
```

### Unpack the archive
```
unzip milandr_openocd.zip -d milandr_openocd
```
### Clone OpenOCD
clone original openocd repo

`git clone https://github.com/openocd-org/openocd.git`
### Move to the folder
```
cd openocd
```

### switch to revision v0.12.0

`git checkout tags/v0.12.0`



### Apply patches
```
git apply --verbose  ../milandr_openocd/openocd_mdr_patch/openocd_mdr.patch
```

### Configure

```
   ./bootstrap
   ./configure --disable-werror
```

### build

`make`

### run

move to <openocd dir>/tcl
```
sudo ../src/openocd  -f interface/ftdi/mdr-ft2232hl.cfg -f target/MDR1206FI.cfg
```

## Build embox
```
make confload-platform/milandr/mdr1206fi
make
```

## Load and run
`gdb-multiarch build/base/bin/embox`

In GDB
```
tar ext:3333
monitor reset halt
load
continue
```

Open terminal on /dev/ttyUSB1 with 115200 baudrate
`sudo minicom -D /dev/ttyUSB1 -b 115200`







