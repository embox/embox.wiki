## Get cross-compiler
### Linux
You can download prebuild cross-compiler for some Linux distributives from [https://www.sifive.com/boards](https://www.sifive.com/boards).

For ubuntu (debian):

`wget https://static.dev.sifive.com/dev-tools/riscv64-unknown-elf-gcc-8.2.0-2019.05.3-x86_64-linux-ubuntu14.tar.gz`

Untar:

`sudo tar -xf riscv64-unknown-elf-gcc-8.2.0-2019.05.3-x86_64-linux-ubuntu14.tar.gz -C /opt`

setup PATH enviroment

`PATH="/opt/riscv64-unknown-elf-gcc-8.2.0-2019.05.3-x86_64-linux-ubuntu14/bin:"$PATH`

### macOS
 You should do the same as for Linux, but of cause install appropriate cross-compiler

## Get QEMU

### Build
`wget https://download.qemu.org/qemu-4.1.0.tar.xz`

And configure as described on [QEMU wiki page](https://wiki.qemu.org/Documentation/Platforms/RISCV)

`./configure --target-list=riscv32-softmmu,riscv64-softmmu`

build

`make`

### Install binary on Linux

You can download appropriate version from [https://www.sifive.com/boards](https://www.sifive.com/boards) section "Prebuilt RISC‑V GCC Toolchain and Emulator" 

### Install on macOS

`brew install qemu`

You should set up PATH environment or call qemu with full path:

`/usr/local/Cellar/qemu/4.1.0/bin/qemu-system-riscv32 -nographic -machine sifive_e -kernel build/base/bin/embox`

qemu supports 'risc-v' architecture from version 4.1.0

## Build Embox

Configure:
`make confload-riscv/qemu-sifive-e `

Build:
`make`

## Run Embox
`~/Downloads/qemu-4.1.0/riscv32-softmmu/qemu-system-riscv32 -nographic -machine sifive_e -kernel build/base/bin/embox`

