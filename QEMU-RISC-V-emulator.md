## Get cross-compiler
### Linux

**It's highly recommended to install to build from source code [here](https://github.com/riscv-collab/riscv-gnu-toolchain).** To configure with **multilib**.

You can also download prebuild cross-compiler for some Linux distributives from [https://www.sifive.com/software](https://www.sifive.com/software).

### Ubuntu (debian):

`wget https://static.dev.sifive.com/dev-tools/riscv64-unknown-elf-gcc-8.2.0-2019.05.3-x86_64-linux-ubuntu14.tar.gz`

Untar:

`sudo tar -xf riscv64-unknown-elf-gcc-8.2.0-2019.05.3-x86_64-linux-ubuntu14.tar.gz -C /opt`

setup PATH enviroment

`PATH="/opt/riscv64-unknown-elf-gcc-8.2.0-2019.05.3-x86_64-linux-ubuntu14/bin:"$PATH`

### macOS
If you have troubles when builing the source code. Here is the [official installation](https://github.com/riscv-software-src/homebrew-riscv) method using [Homebrew](http://brew.sh/)

## Get QEMU

### Build binary from source code

Get source code:
```
git clone https://github.com/qemu/qemu.git
```

And configure as described on [QEMU wiki page](https://wiki.qemu.org/Documentation/Platforms/RISCV)

`./configure --target-list=riscv32-softmmu,riscv64-softmmu`

build

`make`

### Install pre-build binary on Linux distributions

You can download appropriate version from [https://www.sifive.com/software](https://www.sifive.com/software) section "Prebuilt RISC‑V GCC Toolchain and Emulator" 

or use package management tool. (apt, dnf, pacman .etc)

### Install pre-build binary on macOS
You can install QEMU with support RISC-V as described on [officail qemu site](https://www.qemu.org/download/#macos), which requires to set up PATH environment to where qemu is installed.

or just using **brew** command (which will automaticly install qemu with all archs)
```
brew install qemu
```

qemu-system-riscv32 supports 'sifive_e' from version 4.1.0

## Build Embox

Configure:
`make confload-riscv/qemu-sifive-u`

Build:
`make`

## Run Embox
`AUTOQEMU_PREFIX=/path/to/qemu/directory/qemu-4.2.0/riscv32-softmmu/ ./scripts/qemu/auto_qemu`

