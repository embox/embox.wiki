## DE0-Nano-SoC Kit/Atlas-SoC Kit FPGA Example

<img src="https://www.terasic.com.tw/attachment/archive/941/image/image_76_thumb.jpg" width="320" height="240" align="right">

In this article I'll tell you how to write simple FPGA config with Embox on DE0 Nano SoC board.

All you need is mini-USB cable for UART and some way to load Embox to RAM, e.g. ethernet connection or MMC card. Examples will be given for TFTP.

Do following steps to run the example:

0. If you don't have Embox, get it from GitHub or elsewhere.

   `git clone https://github.com/embox/embox && cd embox`

1. Load template

   `make confload-platform/fpga/de0_nano_socfpga`

2. Put FPGA config file to rootfs. We need `HPS_CONTROL_FPGA_LED.rbf` which can be obtained from [terasic website](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=205&No=941&PartNo=4) (you need "CD-ROM", make sure to pick correct board revision).

   `cp path/to/HPS_CONTROL_FPGA_LED.rbf conf/rootfs/`

3. Build Embox

   `make`

4. Prepare `build/base/bin/embox.bin` to be loaded to the board:

   If you use TFTP, copy `embox.bin` to your TFTP server directory, e.g. `/srv/tftp/` (this path may vary in different distros)
   
5. Turn on the board and wait for U-Boot prompt (when you see `"Hit any key to stop autoboot"` you should hit any key :) ). In U-Boot execute `run bridge_enable_handoff` command to enable HPS-to-FPGA bridge.

6. Boot Embox. For TFTP it will be 

   `tf 0 embox.bin; go 0`

7. In Embox prompt enter following commands:
   ```
   root@embox:/#fpga load HPS_CONTROL_FPGA_LED.rbf
   root@embox:/#hps_control_fpga_led
   ```

Now 8 FPGA green LEDs should turn on and off with 0.1 sec interval and `LED ON`/`LED OFF` lines are printed to UART.

_P. S. If you have any problems with any steps above, first make sure you have installed all the dependencies from [README](https://github.com/embox/embox/blob/master/README.md), and if you still have a problem, feel free to create issue in this repository._
