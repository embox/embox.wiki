# Introduction
This page is for students who whould like to take part in Embox GSoC 2021 initiative. Embox took part in [[Google Summer of Code 2020]]. We described our experience in [an article](https://anton-bondarev.medium.com/embox-participating-in-gsoc2020-f130815368ed).

1. Send an e-mail to any mentor from a mentors list. Tell us a bit about yourself: your name, education, GitHub account, e-mail address and other contacts.
  Why are you interested in Embox project? What do you want to achieve during GSoC? You may pick a topic from ideas list or come up with your own ideas! Also, feel free to ask questions and discuss things in the telegram chat - https://t.me/embox_chat_en
2. Select and solve one of [good first issue](https://github.com/embox/embox/issues?q=is%3Aissue+is%3Aopen+label%3A%22Good+First+Issue%22).

     _We are still on updating the good first issues list, but you can already choose issues for yourself._

     **Note**: Please pay attention to our [workflow](https://github.com/embox/embox/wiki/Contributing%3A-Git-workflow) and [code style](https://github.com/embox/embox/wiki/Code-Style) while preparing your pull request. We value quality more than speed.
3. Prepare your proposal on GSoC site

After solving the 'first good issue' it is better if you keep contributing. After all in that case you will better understand of the project. It helps you to prepare the good proposal. And of course it is useful for us after all we will better know you

Don't hesitate to ask us any questions

# Mentors list

* Anton Bondarev (anton.bondarev2310[at]gmail.com)
* Alexander Kalmuk (alexkalmuk[at]gmail.com)
* Denis Deryugin (deryugin.denis[at]gmail.com)

# Ideas list
Here are some posibble ideas for working during GSoC2021. But we will also be glad if you suggest something that you interest in yourself. For example you can suggest port Embox to any popular board not only Raspberry Pi. But of course to suggest something you should go deeper to Embox

## Porting to Raspberry Pi
We have already started [porting to Raspberry Pi](https://github.com/embox/embox/issues/705), you may check out current progress as shown on [corresponding wiki page](https://github.com/embox/embox/wiki/Running-Embox-on-QEMU-emulated-Raspberry-Pi).
Currently, Embox lacks a driver for [ethernet card](https://github.com/embox/embox/issues/704) which is 'usb-net' device, so [usb-driver](https://github.com/embox/embox/issues/827) have to be implemented too.
#### Related issues
* [porting to Raspberry Pi](https://github.com/embox/embox/issues/705)
* [usb-driver](https://github.com/embox/embox/issues/827)
* [ethernet card](https://github.com/embox/embox/issues/704)

#### Requirements
C, general knowledge of computer architecture, reading specifications

#### Skill level
Intermediate

## Porting to a popular platform
There are a lot of popular hardware platforms in the world esp32, beagleboard, orange pi and many others. You can add support one of such platforms to Embox.

#### Requirements
C, general knowledge of computer architecture, reading specifications

#### Skill level
Intermediate

## RISC-V

Embox supports RISC-V architecture. Embox supports maix-bit, sifive-e, sifive-u, qemu (virt) machine. However, there are a lot of unsuported parts. For example MMU, network card for sifive-u etc. You can add them or suggest your own improvement

#### Requirements
C, understanding basic concepts of virtual memory, reading specifications

#### Skill level
Intermediate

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

## SPARC net card driver
Embox supports Leon CPU, currently, it's the only supported processor for SPARC. QEMU doesn't provide any net driver. You should choose another SPARC platform which has an Ethernet driver and add support for it.

#### Requirements
C, reading specifications

#### Skill level
Intermediate

## MIPS MMU
Embox supports MIPS32 architecture (mipssim platform for qemu-system-mips). You should implement the MMU module for MIPS.

#### Requirements
C, understanding basic concepts of virtual memory, reading specifications

#### Skill level
Intermediate

## QT 6
Embox supports QT 4.8.7 and there are some examples for QEMU and [STM32F7](https://github.com/embox/embox/wiki/Qt-on-STM32). However, this version is outdated and it would be nice to have a newer version of QT. To port QT 6 it's necessary to examine and improve current QPA (QT Platform Abstraction) implementation for QT 4, which enables QT applications on Embox. Another thing to do is improving `emboxfb` plugin, which allows QT to access Embox frame buffer. There will be three major milestones for this task:
* Running QT 4.8.7 with some plugins
* Write scripts and config files to integrate QT6. During this step, it will become clear what exactly do you need to do with QPA
* Adopting `vnc` and `fb` plugins for QT6

As a result, there would be some examples for QT6 running on ARM QEMU with `fb` and `vnc` plugins.

#### Requirements
C, reading other's code

#### Skill level
Beginner, intermediate

## GDB server
Some development boards do not have an on-board debugger, so it would be great to have a gdb server in Embox. Implementation of gdb server for hardware can be difficult, so it's recommended to start with QEMU. QEMU already has its own gdb server, and Embox can be debugged as it is described [here](https://github.com/embox/embox#debugging). But for this task, it is required to implement the gdb server as a module inside Embox kernel. Probably, gdb server will be a process that communicates with GDB client through one of the available protocols (uart, ethernet). 

Probable milestones for this task will be:

* Learn about `gdb client <-> gdb server` communication on Linux: at first, how to `set breakpoint` for example,  using `BKPT` instruction in memory
* Implement the corresponding set of gdb server features for Embox
* An interface of gdb server in Embox will be finally created

As result, we will have in Embox gdb server, breakpoints, memory reading, and step into. You can connect to it through the usual GDB client, and execute:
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

## MPU subsystem
MPU (Memory Protection Unit) allows to protect some memory regions from read, write or execution. It's less complex than MMU (Memory Management Unit) and doesn't support address spaces. MPU is mostly used in low-power hardware, for example, in STM32 chips. 

At first, you may implement MPU for one of ARMv7-M QEMU platforms as Embox supports this architecture. If you have a corresponding development board too (for example, STM32F4-Discovery or STM32F7-Discovery), you can skip QEMU and implement a driver for the hardware MPU module.

With created MPU mechanics you should create the interface for stack protection.

#### Requirements
C, reading other's code

#### Skill level
Beginner, intermediate

## Memory profiling

One of the significant OS features is memory management. It's especially important for real-time and resource-constrained systems where additional limitations (like fixed time memory allocation) take place. For large systems like Linux there are profilers like `Valgrind`, but such heavy tools are not available for small microcontrollers. It would be useful to have a very simple memory profiler which can obtain runtime memory map, object time allocation, free memory etc. Specifically, there are several memory management algorithms in Embox: `malloc()` implementations, pools for static object allocation. These modules maintain their own information about objects, so we should get this information, aggregate it and then show the result to a user.

#### Requirements
C, reading other's code

#### Skill level
Beginner, intermediate

## OpenCV with video
Embox supports [[OpenCV]] including STM32 MCU. It is a very powerful computer vision platform. It is able to use video capturing and detecting an object in it. But Embox does not support working with these features. There are two purposes for this idea. First of all, It needs to enable working with video through OpenCV. And then do it on a real bord STM32 MCU or MAiX-BiT

#### Requirements
C, C++, base image processing knowledge, reading other's code

#### Skill level
advanced

## Tensorflow port
Tensorflow is a very popular framework for machine learning. It is useful to port it to Embox and run it on STM32 MCU for example to face detection.

#### Requirements
C, base machine learning knowledge, reading other's code

#### Skill level
intermediate

