[DA14680](https://www.dialog-semiconductor.com/products/connectivity/bluetooth-low-energy/smartbond-da14680-and-da14681) has energy-efficient Cortex-M0 and features Bluetooth 4.2.

Memories:
* 8 Mbit FLASH memory
* 64 kB One-Time-Programmable (OTP) memory
* 128 kB Data SRAM with retention capabilities
* 16 kB Cache SRAM with retention capabilities
* 128 kB ROM (including boot ROM and BLE stack)

### Build and load Embox

1. Configure and build `platform/dialog/da14680` template:

```
$ make confload-platform/dialog/da14680
$ make
```

2. Flash resulting binary to DA14680 QSPI flash memory:

```
$ ./scripts/dialog/da14680/flash_qspi.sh
```

### Debugging

1. Start Segger JLink GDB server:

```
$ ./scripts/dialog/da14680/jlink_gdb_server_start.sh
```

2. In another terminal connect with usual arm-none-eabi-gdb to the target:

```
$ ./scripts/dialog/da14680/gdb_start.sh
```

It starts arm-none-eabi-gdb and performs SWD initialization and board reset. Now you can work with GDB as usual.

### Diag output (RTT)

When GDB starts as described above, it sets SEGGER RTT (Real Time Transfer) address and you can get the output from RTT now:

```
$ telnet localhost 19021
```