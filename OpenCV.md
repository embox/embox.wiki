# Using OpenCV on Embox

There is OpenCV port on Embox. It is tested on qemu-system-arm with 'integrator-cp' platform and some STM32F7 boards [[OpenCV on STM]]:
 [STM32F746GDISCOVERY](https://www.st.com/en/evaluation-tools/32f746gdiscovery.html) and [STM32F769IDISCOVERY](https://www.st.com/en/evaluation-tools/32f769idiscovery.html).

'Canny' filter example to detect edges (source code is `project/opencv/cmds/edges.cpp` in Embox) is used by default for all platform. So you should run 
```
   edges fruits.png 20
```
in Embox console if the command is not started automaticaly.

## qemu-system-arm
Use project/opencv/arm-qemu template for testing opencv on qemu

1. Compile this template (it requires a few minutes as it builds libstdc++ and opencv from source)
```
 	make confload-platform/opencv/arm-qemu
 	make
```

2. Run Embox through auto_qemu script
```
 	./scripts/qemu/auto_qemu
```

3. Run `edges fruits.png 20` in Embox console
If everythings is all right you will see
```
root@embox:/#edges fruits.png 20 
Framebuffer: 640x480 32bpp
Image: 512x480; Threshold=20
root@embox:/#
```
And also you will see borders in qemu graphic screen

## [[OpenCV on STM]]
Here you can see how to run [[OpenCV on STM]]
