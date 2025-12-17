## Required QEMU
* https://github.com/espressif/qemu

## Compiling QEMU
Information on how to compile this QEMU can be found at:

https://github.com/espressif/esp-toolchain-docs/tree/main/qemu/esp32 

in the "Compiling QEMU" section.
```
./configure --target-list=xtensa-softmmu,riscv32-softmmu   \
    --enable-gcrypt \
    --enable-slirp \
    --enable-debug \
    --enable-sdl \
    --disable-strip --disable-user \
    --disable-capstone --disable-vnc \
    --disable-gtk
```


## Run

The path must be specified before QEMU, which you downloaded from the link above.

```
make confload-platform/espressif/esp32c3
make
```

run qemu 
```
AUTOQEMU_PREFIX=<path_to_espressif_qemu_dir>/build/ ./scripts/qemu/auto_qemu
```
or
```
~/qemu/build/qemu-system-riscv32 -M esp32c3 -kernel ~/embox/build/base/bin/embox
```

## Run with gdb

The path must be specified before QEMU, which you downloaded from the link above.

First terminal:
```
AUTOQEMU_PREFIX=<path_to_espressif_qemu_dir>/build/ ./scripts/qemu/auto_qemu -s -S
```
or
```
~/qemu/build/qemu-system-riscv32 -M esp32c3 -kernel ~/embox/build/base/bin/embox -nographic -S -gdb tcp::1234
```
Second terminal:
```
gdb-multiarch ./build/base/bin/embox
```

## Installing ESP-IDF
```
git clone https://github.com/espressif/esp-idf.git
```
```
source ~/esp-idf/export.sh
```
```
mkdir -p ~/esp && cd ~/esp
```
```
cp -r $IDF_PATH/examples/get-started/hello_world .
```
```
cd hello_world
```
```
idf.py set-target esp32c3
```
```
idf.py build
```
```
cd build
```
```
esptool --chip esp32c3 merge-bin --pad-to-size 4MB -o flash_image.bin @flash_args
```

## Running ESP-IDF on QEMU

```
~/qemu/build/qemu-system-riscv32 -nographic \
    -machine esp32c3 \
    -drive file=flash_image.bin,if=mtd,format=raw
```
