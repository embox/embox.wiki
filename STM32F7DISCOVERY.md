<img src="https://www.st.com/content/ccc/fragment/product_related/rpn_information/board_photo/group0/ea/c4/6d/73/c3/f5/46/e2/stm32f746g-disco/files/stm32f746g-disco.jpg/_jcr_content/translations/en.stm32f746g-disco.jpg" width="320" align="right">

[32F746GDISCOVERY](https://www.st.com/en/evaluation-tools/32f746gdiscovery.html) has STM32F746NGH6 microcontroller featuring 1 Mbytes of Flash memory and 340 Kbytes of RAM. 
The board has integrated debugger that allows to program it with single USB-A-USB-mini-B wire.

[32F769IDISCOVERY](https://www.st.com/en/evaluation-tools/32f769idiscovery.html) has STM32F769NIH6 microcontroller featuring 2 Mbytes of Flash memory and 520 Kbytes of RAM. 
The board has integrated debugger that allows to program it with single USB-A-USB-micro-B wire.

<img src="https://www.st.com/content/ccc/fragment/product_related/rpn_information/board_photo/group0/5b/1e/e6/2e/d1/1b/45/44/32f769i-disco.jpg/files/stm32f769i-disco.jpg/_jcr_content/translations/en.stm32f769i-disco.jpg" width="320" align="right">




You can run and test Embox after a few quite simple steps.

 * Configure and compile with `platform/stm32/f7/stm32f746g-discovery` for 32F746GDISCOVERY or `platform/stm32/f7/stm32f769i-discovery` for 32F769IDISCOVERY template.
    * **IMPORTANT!** For correct work display on STM32F769i-disco board check your board revision if it is  'mb1166.a09' you have to add
	`include platform.stm32.f7.stm32f769i_discovery.lcd_mb1166_a09` into the your 'mods.conf' file
 * Connect with OpenOCD:
 ```
 $ sudo openocd -f /usr/share/openocd/scripts/board/stm32f7discovery.cfg
 ```
 * Load Embox with usual gdb commands
 ```
 $ arm-none-eabi-gdb build/base/bin/embox
 (gdb) target remote :3333
 (gdb) monitor halt
 (gdb) load
 (gdb) monitor reset
 ```

Since this board has a virtual COM port integrated with mini-USB power supply port, you even don't need serial port cable. Just plug connect with minicom:

```
sudo minicom -D /dev/ttyACM0
```

You can refer our How-to-flash [guide](https://github.com/embox/embox/wiki/How-to-flash-and-run-STM32-boards) for more details.

### POSIX support

As for any other template in Embox, you are able to use POSIX libraries, e.g. pthreads. You can refer to our [Quick Start guide](https://github.com/embox/embox/wiki/Quick-Start) to get started with development under Embox.

### Networking

You are able to use `ping`, `telnetd` and `httpd` with this template. Just plug in Ethernet cable in the board and your PC. You can also edit `conf/start_script.inc` and re-build Embox to set up another IP address of the board if required.

### Sound
We have ported [PJSIP](https://www.pjsip.org/) to Embox, so you can try to call through the server or directly to your PC. Read more about PJSIP and audio playing/recording [here](https://github.com/embox/embox/wiki/AUDIO-on-STM32).

### Graphics
You can use [Nuklear](https://github.com/vurtun/nuklear) gui library. Try template `platform/nuklear/stm32f7`.

### Loading files to QSPI

That's what command `qspi_load` is used for. It uses TFTP protocol to load files via ethernet. This command is included in template `platform/stm32/f7/stm32f746g-discovery`.

#### Configuring host
For most GNU/Linux distributions there are tftpd or tftpd-hpa packages, so just install one of them from your repos, for example
```
    sudo apt install tftpd-hpa
```

Sometimes you have to manually start this service like this:

```
    systemctl start tftpd.service
```
Root directory probably will be /var/lib/tftpboot or /srv/tftp, copy file to this directory.

#### Configuring STM32F7Discovery

1. Load template for `stm32f746g-discovery`:
```
    make confload-platform/stm32/f7/stm32f746g-discovery
```
2. Build it and load to stm32f7 (look start of this page for details)
3. In Embox console execute the following command (assume host has IP 192.168.2.1 and file name is `target_file.bin`)
```
    embox> qspi_loader target_file.bin 192.168.2.1
```

When the command is finished, you can check the content of QSPI memory by the following command
```
    embox> mem 0x90000000
```
