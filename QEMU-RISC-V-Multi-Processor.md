Running Multi-Processor on Embox based on the QEMU environment which you can find in [QEMU RISC V emulator](https://github.com/embox/embox/wiki/QEMU-RISC-V-emulator).

- When things set up, Start with configuration

```
$ make confload-riscv/smp
```

- By default there are **2** cores, it can be configured by editing `conf/mods.conf` You can modify option `cpu_count` to total cpu numbers you want, the maximum is depended on specific implementation. PLIC and CLINT support enough cpus (thoudsands of cpus).

For example if you want 4 cpus

```
include embox.arch.riscv.kernel.cpu(cpu_count=4)
```

- Then start compiling and running. **Take care of the `-smp N` option, N is the number of total cores**

```
$ make
$ sudo ./scripts/qemu/auto_qemu -smp N
```
---
> That's all for using multiple processors in embox. If you interested in how we implement multiprocessors, you can probably find some informations in [[MultiProcessors]] and source code of course!
