This page describes how to work with Embox on ['MT143.05'](https://www.module.ru/products/2-moduli/133-14305-basis-bridge-a-devkit) dev-board based on [1888BC048 (Basis Bridge-A)](https://www.module.ru/products/1/59-1888048-basis-bridge-a).

### Embox
#### Building

Use template 'platform/module/mt143_05'
  ```
  make confload-platform/module/mt143_05
  make
  ```

#### Run
You can use u-boot to load Embox image from SD-card with folloing command
  ```
  ext4load mmc 0:2 0x80000000 /boot/embox; bootelf 0x80000000
  ```
