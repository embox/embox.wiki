This section describes using Qt framework on Embox.

Today Qt4.8.7 is supported in Embox. Also several hardware (and emulated) platforms  are supported. Among them:
* [[Qt on STM32]]
* qemu (arm and x86)
* SECO-Q7-790

There are some Qt standard examples ported on Embox:
* moveblocks
* animatedtiles
* others examples can be ported in a similar way.

These examples can be launched through two Qt plugins
* VNC - standard plugin from Qt
* emboxfb - embox framebuffer analog linuxfb plugin

## Qt on QEMU
### Build
You should choose one of prepared templates for examples:
* project/qt4/arm_qemu - `make confload-project/qt4/arm_qemu`
* project/qt4/x86_qemu - `make confload-project/qt4/x86_qemu`

to choose what plugin you want to use (vnc or emboxfb) you have to keep uncommented one of follow lines:
```
	include third_party.qt.plugin.platform.vnc
	include third_party.qt.plugin.platform.emboxfb
```
in 'conf/mods.conf'

You also have to modify 'conf/system_start.inc' to launch wished example. For example use `"service animatedtiles -platform vnc"` to start animatedtiles through VNC plugin. 'moveblocks' and 'emboxfb' are used by default. You can also remove or commented all lines and start example from command line manually.


After that just build with
```
   make
```

### Run
Start 'auto_qemu' script
```
   ./scripts/qemu/auto_qemu
```

if you have choosen VNC plugin you have to connect to VNC server to 10.0.2.16:5900. For example
```
   xvncviewer 10.0.2.16:5900
```

## Qt on STM32
How to use Qt on stm32 is described on wiki page [[Qt on STM32]]

