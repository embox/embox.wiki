## DE0-Nano-SoC Kit/Atlas-SoC Kit FPGA Example

<img src="https://www.terasic.com.tw/attachment/archive/941/image/image_76_thumb.jpg" width="320" height="240" align="right">

This page describes how to run Embox on DE0 Nano SoC board.

You need a mini-USB cable for UART console and an ethernet cable for loading image over TFTP. You also need an installув TFTP server.

If you don't have Embox, get it from GitHub or elsewhere and install the enviroment to build it (cross-compiler etc.).

You can see two variant of demo with and without FPGA control. If you want to use FPGA control it needs `HPS_CONTROL_FPGA_LED.rbf` which can be obtained from [terasic website](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=205&No=941&PartNo=4) (you need "CD-ROM", make sure to pick correct board revision).
You need the folloing steps:
* Prepare active template based on platform/altera/de0_nano_socfpga

  ```
  make confload-platform/altera/de0_nano_socfpga
  ```

  It needs `HPS_CONTROL_FPGA_LED.rbf` in Embox root file system if you want to use it. Copy it into the 'folder conf/rootfs/'

  ```
  cp path/to/HPS_CONTROL_FPGA_LED.rbf conf/rootfs/
  ```

  Note: If you are going to work with network you have to check network options in 'conf/rootfs/network'

* Build Embox

   `make`
   
* Copy build/base/bin/embox.bin into your TFTP server folder

* Connect to the board with terminal (/dev/ttyUSB0)

* Power on the board

* Enter to U-Boot console
  * Press any key during the board start
  * Select "U-boot console" menu item
* Enable HPS-to-FPGA bridge if it needs
  `run bridge_enable_handoff`
* Load and run Embox
   `tf 0 embox.bin; go 0`
* You can use console or telnet to enter command in Embox.

You also can open demo site in web-browser. Run `adxl345` to see how adxl345 on-board sensor work. You can use I2C, SPI, MMC etc.
To see 'HPS_CONTROL_FPGA_LED' demo enter:
   ```
   root@embox:/#fpga load HPS_CONTROL_FPGA_LED.rbf
   root@embox:/#hps_control_fpga_led
   ```
   
Now 8 FPGA green LEDs should turn on and off with 0.1 sec interval and `LED ON`/`LED OFF` lines are printed to UART.

_P. S. If you have any problems with any steps above, first make sure you have installed all the dependencies from [README](https://github.com/embox/embox/blob/master/README.md), and if you still have a problem, feel free to create issue in this repository._

