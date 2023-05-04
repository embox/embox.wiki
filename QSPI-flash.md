## Adding flash device functionality for MX25R6435F 8MB flash chip on QSPI bus of the STM32L475E_IOT01 board

There is very useful "memory mapped mode" in QSPI functionality of STM32 series, so, after system start, 8MB of flash memory represented at 0x90000000..0x907fffff of STM32 address space, but only for read. To realize write operations, a flash device functionality was added to stm32l4_qspi flash driver. Write and erase functions was realized in addition to main memory mapped mode. So, before write or erase, QSPI leave memory mapped mode and then return back. Unfortunately, the 100 ms pause after sector erase occurs necessary.

Flash driver functions list includes flash_copy, it realized as stub with log_error and returns -1.