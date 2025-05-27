1. Enter to a work directory and Prepare source code

```bash
git clone https://source.denx.de/u-boot/u-boot.git
git clone https://github.com/riscv-software-src/opensbi.git
git clone https://github.com/embox/embox.git
```
> Set up alias
```bash
# Change the CROSS_COMPILE environment value to yours
alias rvmake="make ARCH=riscv CROSS_COMPILE=riscv64-unknown-linux-gnu-"
```

2. Compile openSBI
```bash
pushd opensbi
rvmake PLATFORM=generic -j$(nproc)
popd
```

3. Compile u-boot:
```bash
pushd u-boot
export OPENSBI=./opensbi/build/platform/generic/firmware/fw_dynamic.bin
rvmake qemu-riscv64_spl_defconfig
rvmake -j$(nproc)
popd
```

4. Compile embox
```bash
pushd embox
make confload-riscv64/qemu-smode
make -j$(nproc)
popd
```

5. Make a virtual SD image
```bash
pushd embox
sudo ./scripts/mkiso.sh
popd
```

6. Run on riscv64 QEMU
```
qemu-system-riscv64 -m 512M -nographic -machine virt \
    -bios ./u-boot/spl/u-boot-spl.bin \
    -device loader,file=./u-boot/u-boot.itb,addr=0x80200000 \
    -drive file=./embox/embox.img,format=raw,id=hd0,if=none \
    -device virtio-blk-device,drive=hd0

u-boot> load virtio 0 0x80200000 uImage
u-boot> load virtio 0 0x82000000 dummy.dtb
u-boot> bootm 0x80200000 - 0x82000000
```

1. https://docs.u-boot.org/en/latest/board/emulation/qemu-riscv.html
2. https://github.com/riscv-software-src/opensbi/blob/master/docs/platform/qemu_virt.md