Embox is a real-time operating system for embedded systems.

Embox is a cross-platform operating system. All arch-dependent code is organized as separate modules. It makes porting process to a new platform easy. Currently, Embox supports following architectures: SPARC, Microblaze, ARM, MIPS, PPC, x86, E2k.

Embox is a multitasking operating system and supports different priority levels, preemptive and cooperative multitasking, priority inheritance and different synchronization primitives. 

Embox provides POSIX-compatible layer, which allows to use a lot of existing Linux software. For example, Qt embedded, SSH server — Dropbear, PJSIP.

Embox development process is usual and pretty common for all platforms including resources restricted platforms such as MCUs because using a standard toolset. Usually, it's only required to change the architecture dependent part in your configuration file.

Embox has low resources requirements in that designed as modular and configurable project. During configure may be chosen which modules will be in a final image.

Embox allows to create secure systems. Statically building ensures that functionalities weren’t included in the target image couldn’t be executed.

Embox is suitable for Internet Of Things (IoT). It has well TCP/IP stack, a rich set of user software, but at the same time, it has low resource requirements.

Embox is suitable for robots. It allows to combine in one system tasks with rich functionalities and real-time tasks.

You can find our old wiki in [ archive](http://web.archive.org/web/20160105031702/https://code.google.com/p/embox/wiki/QuickOverview)
 * [in Russian](http://web.archive.org/web/20160105031702/https://code.google.com/p/embox/wiki/QuickOverview?wl=ru )
 * [in English](http://web.archive.org/web/20160105031702/https://code.google.com/p/embox/wiki/QuickOverview?wl=en )
