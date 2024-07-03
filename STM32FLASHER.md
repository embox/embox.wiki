This page describes an example how to reflash an Embox's image on STM32 remotely

This example uses an 'nucleo-f767zi' board and its high 1MB of in-chip flash.

We created an block device (flash) with fixed address and stm32_flasher command and added them in into *platform/stm32/f7/nucleo_f767zi*
```
include embox.driver.flash.stm32cube_fix_addr(log_level="LOG_DEBUG",
						flash_start_addr=0x08100000, flash_end_addr=0x08200000)
						
						
```

The instraction 
* build the image
   ```
     make confload-platform/stm32/f7/nucleo_f767zi
     make
   ```
* flash the image to the board with openocd as usual
* run Embox
* get Embox's version
  ```
   version
  ```
* rebuild the embox's image and load it to your tfrp server
*  in embox's terminal call following commands
  * erase high 1Mb in-chip: `flash_erase /dev/flash_fix1`
  * load the new image: `tftp -g -o /dev/flash_fix1 embox.bin 192.168.2.1`
  * reflash the main image from the image on /dev/flash_fix1: `stm32_flasher`
