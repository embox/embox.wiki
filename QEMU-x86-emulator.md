Before you start, be careful that your **gcc** version matches the **gcc-multilib** version. 

Check **gcc** version by following command:

```bash
$ gcc --version
```

Check if you install the related **gcc-multilib**

```bash
$ apt-cache dumpavail | egrep ^Package | egrep gcc | egrep 'multilib$'
```

If the output didn't match up, Please update your tool-version. Read more in [quick_start](https://github.com/embox/embox/wiki/Quick-Start) 

Then you can run Embox on QEMU i386:

```
$ make confload-x86/qemu
$ make
$ ./scripts/qemu/auto_qemu
```

Read more [here](https://github.com/embox/embox/wiki/Embox-on-QEMU-emulator) about running on QEMU.

