
### Description
Embox run on 'qemu-system-arm' 'integrator-cp' machine by default. 'arm/qemu' template contains network with 'lan91c111' netcard.

### List of supported machines
  * qemu - Integrator-cp
  * sabrelite

### Build
For building:

```
  make confload-arm/qemu
  make
```

If you see issues like 
```
EMBOX_GCC_LINK=full /media/oldhome/kakadu/prog/embox/mk/extbld/arch-embox-gcc /media/oldhome/kakadu/prog/embox/mk/extbld/toolchain_test.c -o /media/oldhome/kakadu/prog/embox/build/base/obj/toolchain_test
/usr/lib/gcc/arm-none-eabi/9.2.1/../../../arm-none-eabi/bin/ld: section .ARM.exidx LMA [0000000000000000,0000000000000007] overlaps section .text LMA [0000000000000000,00000000000af1f3]
/usr/lib/gcc/arm-none-eabi/9.2.1/../../../arm-none-eabi/bin/ld: /media/oldhome/kakadu/prog/embox/build/base/obj/toolchain_test: section .text lma 0 adjusted to 0x8
/usr/lib/gcc/arm-none-eabi/9.2.1/../../../arm-none-eabi/bin/ld: /media/oldhome/kakadu/prog/embox/build/base/obj/toolchain_test: section .ARM.extab lma 0x8 adjusted to 0xaf1fc
/usr/lib/gcc/arm-none-eabi/9.2.1/../../../arm-none-eabi/bin/ld: /media/oldhome/kakadu/prog/embox/build/base/obj/toolchain_test: section .bss lma 0x5c000 adjusted to 0xaf1fc
collect2: error: ld returned 1 exit status
```
It's recommended to try GCC 9.3 instead of GCC 9.2

### Run

```
  ./scripts/qemu/auto_qemu
```

### Testing

* You can types some commands in console.
* You can connect with telnet

```
  telnet 10.0.2.16
```
* You can test 'httpd' with default web site set in browser command line 

```
  http://10.0.2.16
```
