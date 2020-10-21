### USB gadget (device mode) on STM32F4-Discovery

It demonstrates how Embox can be used as a USB device.

1. Build: `make confload-arm/stm32f4-discovery-usb-gadget && make`
2. Flash your STM32F4-Discovery board (more details [here](https://github.com/embox/embox/wiki/How-to-flash-and-run-STM32-boards)).
3. After you started Embox, plug micro-USB cable into the CN5 USB slot and verify new USB device is presented to your host OS:

Using dmesg:

```
$ dmesg | tail
[246842.258557] sd 5:0:0:0: [sdb] Assuming drive cache: write through
[246842.295755]  sdb:
[246842.296917] sd 5:0:0:0: [sdb] Attached SCSI removable disk
[246847.220743] usb 3-2: new full-speed USB device number 89 using xhci_hcd
[246847.468051] usb 3-2: New USB device found, idVendor=dead, idProduct=beaf, bcdDevice= 0.00
[246847.468054] usb 3-2: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[246847.468056] usb 3-2: Product: Embox USB CDC-ECM
[246847.468057] usb 3-2: Manufacturer: Embox
[246847.468058] usb 3-2: SerialNumber: 0123456789
[246847.474037] usb 3-2: can't set config #1, error -32
```
Or lsusb:

```
$ lsusb
***
Bus 003 Device 089: ID dead:beaf Embox Embox USB CDC-ECM
***
```