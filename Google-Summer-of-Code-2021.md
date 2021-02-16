# Introduction
This page is for students who whould like to take part in Embox GSoC 2021 initiative. Embox took part in [[Google Summer of Code 2020]] we described our experience in [an article](https://anton-bondarev.medium.com/embox-participating-in-gsoc2020-f130815368ed)

1. Write an e-mail to one or more mentors: Tell us a bit about yourself: your name, education, GitHub account, e-mail address and other contacts.
  Why are you interested in Embox project? What do you want to achieve during GSoC? You may pick a topic from ideas list or come up with your own ideas! Also, feel free to ask questions and discuss things in the telegram chat - https://t.me/embox_chat_en
2. Select one of the [issues](https://github.com/embox/embox/issues?q=is%3Aissue+is%3Aopen+label%3A%22Good+First+Issue%22) labeled with `good first issue`, which you would like to solve. It is required to make you feel more comfortable in the project. Discuss the selected issue with one or more mentors (in telegram or email). After discussing you can start to work on the issue.

     _We are still on updating the good first issues list, but you can already choose issues for yourself._

     **Note**: Please pay attention to our [workflow](https://github.com/embox/embox/wiki/Contributing%3A-Git-workflow) and [code style](https://github.com/embox/embox/wiki/Code-Style) while preparing your pull request. We value quality more than speed.
               

4. We will notify you about results through email (GSOC [timeline](https://summerofcode.withgoogle.com/how-it-works/#timeline): March 31, 2020 - May 4, 2020, but we will send an email to all of you with dates when results will be announced).

5. If you were accepted for GSOC you can start discussing your task listed below with your mentor(s).

### About proposals

* We do not have strict requirements about your proposals and do not provide any template. You are free to prepare your proposal in the form you like, but please pay attention to general recommendations first - https://google.github.io/gsocguides/student/writing-a-proposal. You should make sure your proposal contains all fields suggested by https://google.github.io/gsocguides/student/writing-a-proposal#elements-of-a-quality-proposal before submitting your proposal.
* We ask all students to complete "good first issue" as stated in [Introduction](https://github.com/embox/embox/wiki/Google-Summer-of-Code-2020#introduction) above if you have not done yet. In case if you did not completed "good first issue" your proposal most likely will be rejected.

# Mentors list

* Anton Bondarev (anton.bondarev2310[at]gmail.com)
* Alexander Kalmuk (alexkalmuk[at]gmail.com)
* Denis Deryugin (deryugin.denis[at]gmail.com)

# Ideas list
## Porting to Raspberry Pi
We have already started [porting to Raspberry Pi](https://github.com/embox/embox/issues/705), you may check out current progress as shown on [corresponding wiki page](https://github.com/embox/embox/wiki/Running-Embox-on-QEMU-emulated-Raspberry-Pi).
Currently, Embox lacks of driver for [ethernet card](https://github.com/embox/embox/issues/704) which is usb-net device, so [usb-driver](https://github.com/embox/embox/issues/827) have to be implemented too.
#### Related issues
* [porting to Raspberry Pi](https://github.com/embox/embox/issues/705)
* [usb-driver](https://github.com/embox/embox/issues/827)
* [ethernet card](https://github.com/embox/embox/issues/704)

#### Requirements
C, general knowledge of computer architecture, reading specifications

#### Skill level
Intermediate

#### Mentor
Anton Bondarev (anton.bondarev2310[at]gmail.com)

## Power PC

Embox partially supports ML507 platform. However, [MMU module](https://github.com/embox/embox/issues/706) is not implemented. [Ethernet driver](https://github.com/embox/embox/issues/707) is not implemented as well.

We expect the following results:
* MMU module working in simple 1-1 mapping mode
* Support for any ethernet card available for PowerPC QEMU.

#### Related issues
* https://github.com/embox/embox/issues/707
* https://github.com/embox/embox/issues/706

#### Requirements
C, understanding basic concepts of virtual memory, reading specifications

#### Skill level
Intermediate

#### Mentor
Anton Bondarev (anton.bondarev2310[at]gmail.com)


## SPARC net card driver
Embox supports Leon CPU, currently, it's the only supported processor for SPARC. QEMU doesn't provide any net driver. You should choose another SPARC platform which has an Ethernet driver and add support for it.

#### Requirements
C, reading specifications

#### Skill level
Intermediate

#### Mentor
Anton Bondarev (anton.bondarev2310[at]gmail.com)

## MIPS MMU
Embox supports MIPS32 architecture (mipssim platform for qemu-system-mips). You should implement the MMU module for MIPS.

#### Requirements
C, understanding basic concepts of virtual memory, reading specifications

#### Skill level
Intermediate

#### Mentor
Denis Deryugin (deryugin.denis[at]gmail.com)


## USB host driver for STM32

Implement USB host driver for one of STM32 development boards (e.g. STM32F4-Discovery or STM32F7-Discovery) boards and integrate it into the Embox USB stack.

Suggested steps for this task will be:
* Learn how to use QEMU to pass through the host USB devices to Embox
* Implement USB host driver for STM32
* Make a plugged USB flash drive to appear in `lsusb` 
* Make sure that flash drive functionals normally as a block device

As a result, it should be possible to use USB devices with STM32 boards.

#### Requirements
C, reading specifications, reading other's code, having access to STM32 development boards

#### Skill level
Intermediate, advance

#### Mentor
Alexander Kalmuk (alexkalmuk[at]gmail.com)

## QT 5
Embox supports QT 4.8.3 and there are some examples for QEMU and [STM32F7](https://github.com/embox/embox/wiki/Qt-on-STM32). However, this version is a bit outdated and it would be nice to have a newer version of QT. To port QT 5 it's necessary to examine and improve current QPA (QT Platform Abstraction) implementation for QT 4, which enables QT applications on Embox. Another thing to do is improving `emboxfb` plugin, which allows QT to access Embox frame buffer. There will be three major milestones for this task:
* Running QT 4.8.3 with some plugins
* Write scripts and config files to integrate QT5. During this step, it will become clear what exactly do you need to do with QPA
* Adopting `vnc` and `fb` plugins for QT5

As a result, there would be some examples for QT5 running on ARM QEMU with `fb` and `vnc` plugins.

#### Requirements
C, reading other's code

#### Skill level
Beginner, intermediate

#### Mentor
Anton Bondarev (anton.bondarev2310[at]gmail.com)

## GDB server
Some development boards do not have an on-board debugger, so it would be great to have a gdb server in Embox. Implementation of gdb server for hardware can be difficult, so it's recommended to start with QEMU. QEMU already has its own gdb server, and Embox can be debugged as it is described [here](https://github.com/embox/embox#debugging). But for this task, it is required to implement the gdb server as a module inside Embox kernel. Probably, gdb server will be a process which communicates with GDB client through one of the available protocols (uart, ethernet). 

Probable milestones for this task will be:

* Learn about `gdb client <-> gdb server` communication on Linux: at first, how to `set breakpoint` for example,  using `BKPT` instruction in memory
* Implement corresponding set of gdb server features for Embox
* An interface of gdb server in Embox will be finally created

As result, we will have in Embox gdb server, breakpoints, memory reading, and step into. You can connect to it through usual GDB client, and execute:
```
(gdb) tar remote :3333
(gdb) b kernel_start
(gdb) continue
(gdb) info registers
```

#### Requirements
C, basic assembly language, reading other's code 

#### Skill level
Advanced

#### Mentors
Alexander Kalmuk (alexkalmuk[at]gmail.com),

Denis Deryugin (deryugin.denis[at]gmail.com)

## MPU subsystem
MPU (Memory Protection Unit) allows to protect some memory regions from read, write or execution. It's less complex than MMU (Memory Management Unit) and doesn't support address spaces. MPU is mostly used in low-power hardware, for example, in STM32 chips. 

At first, you may implement MPU for one of ARMv7-M QEMU platforms as Embox supports this architecture. If you have corresponding development board too (for example, STM32F4-Discovery or STM32F7-Discovery), you can skip QEMU and implement a driver for hardware MPU module.

With created MPU mechanics you should create the interface for stack protection.

#### Requirements
C, reading other's code

#### Skill level
Beginner, intermediate

#### Mentor
Alexander Kalmuk (alexkalmuk[at]gmail.com)

## Memory profiling

One of the significant OS features is memory management. It's especially important for real-time and resource-constrained systems where additional limitations (like fixed time memory allocation) take place. For large systems like Linux there are profilers like `Valgrind`, but such heavy tools are not available for small microcontrollers. It would be useful to have a very simple memory profiler which can obtain runtime memory map, object time allocation, free memory etc. Specifically, there are several memory management algorithms in Embox: `malloc()` implementations, pools for static object allocation. These modules maintain their own information about objects, so we should get this information, aggregate it and then show the result to a user.

#### Requirements
C, reading other's code

#### Skill level
Beginner, intermediate

#### Mentor
Denis Deryugin (deryugin.denis[at]gmail.com)
