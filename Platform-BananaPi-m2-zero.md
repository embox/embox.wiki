This page describes image building process that will boot Embox on BananaPi m2 zero.
If you want to run on real hardware, refer SD section. If you are looking for simulator, refer to QEMU.

#### Building

* Use template 'platform/banana_pi/bpi_m2_zero'
  ```
  make confload-platform/banana_pi/bpi_m2_zero
  make
  ```

* Copy the binary to SD card:
  * Mount SD boot partition: `sudo mount /dev/sdX1 /mnt` (so if your SD card is `/dev/sdb` then it should be `sudo mount /dev/sdb1 /mnt`)
  * Copy Embox kernel: `sudo cp -f build/base/bin/embox.bin /mnt/boot/embox.bin`
  * Umount SD card: `sudo umount /mnt`

#### Run
* You can use u-boot to load Embox image from SD-card with folloing command
  ```
  load mmc 0:1 0x43008000 /boot/embox.bin; go 0x43008000
  ```
