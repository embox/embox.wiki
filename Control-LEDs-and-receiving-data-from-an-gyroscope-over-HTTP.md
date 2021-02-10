This example demonstrates how the HTTP server works with CGI scripts. It uses Server Side Events (SSE) technology which allows to use keep-alive connections. A client side of the site has been developed with AngularJS.

Screenshot a demo tab
![](https://raw.githubusercontent.com/wiki/embox/embox/images/website_demo_tab.png)

You can see the full video which demonstrates on STM32F4-DIscovery: control LEDs through HTTP, getting data from a gyroscope, getting date and process list in real time, and so on.

Watch the video on [Youtube](https://www.youtube.com/watch?v=_BpWQCtW02M)

You can reproduce the results
* On Linux enviroment
* On arm-qemu with Embox
* On STM32F4-discovery with Embox

First, you have to get source of Embox

### Run on Linux
Move into 'project/website/cmds/http_admin' folder
```
  cd project/website/cmds/http_admin
```
Create `leds.txt` file:
```
  echo -n "1,0,1,0" > cgi-bin/leds.txt
```
Run python built-in HTTP server with the site
```
  python3 -m http.server --cgi -d .
```
Open site in a browser on 'localhost'

### Run on arm-qemu
Move Embox root folder and configure it with 'project/website/arm_qemu' template
```
  make confload-project/website/arm_qemu
```
build Embox
```
  make
```
run Embox
```
  ./scripts/qemu/auto_qemu
```
Open site in a browser on '10.0.2.16'


### Run on STM32F4-Discovery
Move Embox root folder and configure it with 'project/website/stm32f4_discovery' template
```
  make confload-project/website/stm32f4_discovery
```

Set up wished network settings in 'conf/rootfs/netfork' file

Build Embox
```
  make
```
Flash and run Embox as described on [[How-to-flash-and-run-STM32-boards]]

