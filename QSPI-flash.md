## Adding flash device functionality for MX25R6435F 8MB flash chip on QSPI bus of the STM32L475E_IOT01 board

There is very useful "memory mapped mode" in QSPI functionality of STM32 series, so, after system start, 8MB of flash memory represented at 0x90000000..0x907fffff of STM32 address space, but only for read. To realize write operations, a flash device functionality was added to stm32l4_qspi flash driver. Write and erase functions was realized in addition to main memory mapped mode. So, before write or erase, QSPI leave memory mapped mode and then return back. Unfortunately, the 100 ms pause after sector erase occurs necessary.

Flash driver functions list includes flash_copy, it realized as a stub with log_error and returns -1.

To check new functionality
- add in mods.conf then make embox:
```
include embox.driver.flash.stm32l4_qspi
include embox.cmd.testing.block_dev_test
include embox.fs.driver.dfs(block_size=0x1000, page_size=256, minimum_file_size=0x1000)
```
(you can use `include embox.driver.flash.stm32l4_qspi(flash_cut=0x8000)` to reduce used flash size)
- use `block_dev_test -l` to list all available block devices,

or `block_dev_test qspiflash0` to verify flash chip integrity

or `mkdir -v /flash`

and`mount -t DumbFS /dev/qspiflash0 /flash` to use flash chip as file storage
