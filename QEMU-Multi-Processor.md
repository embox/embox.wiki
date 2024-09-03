Running Multi-Processor on Embox based on the QEMU environment which you can find in [QEMU x86 emulator](https://github.com/embox/embox/wiki/QEMU-x86-emulator).

- When things set up, Start with configuration

```
$ make confload-x86/smp
```

- By default there are **2** cores, it can be configured by editing `conf/mods.conf` You can modify option `cpu_count` to total cpu number you want, but the Max CPU number by now is **8**.

For example if you want 4 cpus

```
@Runlevel(2) include embox.arch.x86.kernel.smp(max_supported_cores=4)
@Runlevel(2) include embox.arch.x86.kernel.cpu(cpu_count=4)
```

- Then start compiling and running. **Take care of the `-smp N` option, N is the number of total cores**

```
$ make
$ sudo ./scripts/qemu/auto_qemu -smp N
```
