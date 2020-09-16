[Nuklear project](https://github.com/vurtun/nuklear) can be used in Embox as light-weight GUI. There are some platforms for demo Nuklear: x86/qemu, stm32f769i-discovery, stm32f746g-discovery. qemu template uses a mouse as an input device, and stm32 use a touchscreen.

### x86/qemu

Configure, build and run Embox
```
  make confload-project/nuklear/x86_qemu
  make
  ./scripts/qemu/auto_qemu
```

run demo app in Embox console:
```
  grfx_rawfb ps-mouse
```

### STM32

[Video with 32F746GDISCOVERY rendering widget at 60 FPS.](https://www.youtube.com/watch?v=VUN0Hqvytks)

Configure
```
  make confload-project/nuklear/stm32f769i-discovery
```
or
```
  make confload-project/nuklear/stm32f746g-discovery
```

build
```
  make
```

run Embox on stm32 board as described [here](https://github.com/embox/embox/wiki/How-to-flash-and-run-STM32-boards)

run demo app in Embox console:
```
  grfx_rawfb stm32-ts
```
Use the touchscreen as an input device
