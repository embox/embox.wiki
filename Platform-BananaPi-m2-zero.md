This page describes image building process that will boot Embox on BananaPi m2 zero.
If you want to run on real hardware, refer SD section. If you are looking for simulator, refer to QEMU.

#### Building

Use template 'platform/banana_pi/bpi_m2_zero'
  ```
  make confload-platform/banana_pi/bpi_m2_zero
  make
  ```

#### Run
You can use u-boot to load Embox image from SD-card with folloing command
  ```
  load mmc 0:1 0x43008000 /boot/embox.bin; go 0x43008000
  ```
