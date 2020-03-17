Embox supports some USB host controllers for QEMU: 'echi-pci' and 'ohci-pci'.  You have to add to the config file `include embox.driver.usb.hc.ehci_pci` or `include embox.driver.usb.hc.ohci_pci` to enable one of them. './scripts/qemu/auto_qemu' script recognizes it while starting and add appropriate qemu options.

## Use image as a usb-mass-storage
If you want to enable USB storage on 'qemu' you can just call `./scripts/qemu/auto_qemu_with_usb_storage`. It creates image disk, formats one to vfat and adds it to qemu. 

You can check that it works correctly with follow:

In Embox shell:

`root@embox:/#lsusb`

`Bus 001 Device 001 ID 46f4:0001`

`root@embox:/#ls /dev `

` /dev/sda`

`root@embox:/#mkdir -v mnt`

`root@embox:/#mount -t vfat /dev/sda mnt`

`root@embox:/#touch mnt/21.txt`

`root@embox:/#umount mnt`

Stop qemu and in host shell:
`$ mkdir tmp`

`$ sudo mount -t vfat usbdisk.img ./tmp`

`$ ls tmp/`

`21.TXT`

`$ sudo umount ./tmp`

`$ rmdir tmp`

#### USB hubs

You can try USB hub with `./scripts/qemu/auto_qemu_with_usb_hub` (only OHCI hubs supported in QEMU). All the things will be working like with `./scripts/qemu/auto_qemu_with_usb_storage`, but additional hub device appears.


## Using real devices
To enable USB-device on qemu start one with following flags:

```./scripts/qemu/auto_qemu -device usb-host,hostbus=n,hostaddr=m```

where:

 _hostbus_ && _hostaddr_ - usb device place which you want to connect. You can show devices list with 'lsusb' command on the host
