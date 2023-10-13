## Get cross-compiler
### Linux
You can download prebuild cross-compiler (aarch64-none-elf) for Linux from:
* https://developer.arm.com/-/media/Files/downloads/gnu-a/8.3-2019.03/binrel/gcc-arm-8.3-2019.03-x86_64-aarch64-elf.tar.xz

or
* https://developer.arm.com/downloads/-/arm-gnu-toolchain-downloads

or
* https://disk.yandex.ru/d/FLAy5nBxZ6a3Kg

## Configure and Build Embox
```
make confload-aarch64/qemu
```

```
make
```

## Run Embox
```
./scripts/qemu/auto_qemu
```
