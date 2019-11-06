Use `./scripts/live-flash` to try bootloaders with Embox on QEMU:

The very basic check can be done with `x86/qemu` template:

Grub2:
```
$ ./scripts/live-flash grub2 grub2.img
$ qemu-system-i386 -hda grub2.img -m 256 -nographic
```

Syslinux:
```
$ ./scripts/live-flash syslinux syslinux.img
$ qemu-system-i386 -hda syslinux.img -m 256 -nographic
```