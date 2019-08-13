This article describes minimal requirements for Embox to start on a new architecture. It's not finished yet; if some details are unclear you can refer to existing architectures as examples (or contact developers directly).

## Creating modules for a new platform

Let's assume that the new arch name is `newarch`.

1. Create directory for it like this: `mkdir src/arch/newarch/`
2. Create `src/arch/newarch/embox.lds.S`, this file should describe memory map for a kernel
3. Create more subdirectories in `src/arch/newarch/` as you need them to build more modules, probably you will need a `kernel` sub-directory. Module system is **not** mapped to directory structure, but it's better to follow the structure of other architectures.
4. Create `src/arch/newarch/Mybuild` and fill it with stubs for basic arch-dependent modules of the system.

```
package embox.arch.newarch

module arch extends embox.arch.arch {
	/* This module is supposed to implement functions like
	 * arch_init(), arch_idle() and some others */
}

module interrupt extends embox.arch.interrupt {
	/* This module should provide ipl_impl.h with handlers
	 * for interrupt lock/unlock functions:
	 * ipl_init(), ipl_save(), ipl_restore() */
}

module locore extends embox.arch.locore {
	/* This module should provide platform-specific entry
	 * to setup platform-specific registers, zero .bss and
	 * copy .data, also handle syscalls and so on */
}

module mem_barriers extends embox.arch.mem_barriers {
	/* Module name speaks for itself */
}
```

## Drivers

You need a serial port driver to communicate with system, so you either should pick something from `src/drivers/serial` if it's supported by your target platform or implement a new serial driver from scratch.

There are all chances that Embox doesn't support interrupt controller and timers for a new platform, but you can give it a try, look at available drivers in `src/drivers/interrupt/` and `src/drivers/clock/`

## Assembly-specific code

The first thing you should implement is a loader. Basic steps of loader should be:
1. Setup exception table base, turn off MMU and stuff like that
2. Write zeroes to `.bss` section
3. Copy `.data` from ROM to RAM if image is stored in ROM
4. Jump to `kernel_start`, that's platform-independent part of kernel start

Of course you need more platform-dependent parts (context switch/exception handlers/etc), but for now you can leave them as stubs.

## Creating a template

`mods.conf` contains list of included modules

`build.conf` contains cross-compiler and build options. Example:

```
TARGET = embox
ARCH = newarch
CROSS_COMPILE = newarch- /* newarch-gcc newarch-ld etc will
                          * be called during compilation */
CFLAGS += -O0 -g
LDFLAGS += -N -g
```

`lds.conf` contains info about sections (RAM/ROM/their size etc.). Make sure to check correct base address, system won't start otherwise (control flow usually is passed to some specific address). Example:
```
RAM (0x40000000, 256M) /* 256 MiB starting at 0x4000_0000 */
ROM (0x50000000, 1024M) /* 1GiB starting at 0x5000_0000 */

text   (ROM)
rodata (ROM)
data   (RAM)
bss    (RAM)
```