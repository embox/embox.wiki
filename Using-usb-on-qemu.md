Embox supports some USB host controller for QEMU: 'echi-pci' and 'ohci-pci'. To enable one of then you have to add to the config file `include embox.driver.usb.hc.ehci_pci` or `include embox.driver.usb.hc.ohci_pci`. 'auto_qemu' script recognizes it while starting and add appropriate qemu options. If you want to enable USB storage on 'qemu' you can just call `./scripts/qemu/auto_qemu_with_usb_storage`. It create image disk, format it to vfat and add it to qemu. 

Check how it work can be made with follow:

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


