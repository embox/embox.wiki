[DA14695](https://www.dialog-semiconductor.com/products/da14695-development-kit-usb) ARM
Cortex-M33 and features Bluetooth 5.1.

Memories:
* 32 Mbit FLASH memory
* 512 kB Data SRAM with retention
capabilities
* 4 kB One-Time-Programmable (OTP)
memory
* 16 kB Cache SRAM with retention
capabilities
* 128 kB ROM (including boot ROM and
PKI routines for Flash image
authentication)

### Build and load Embox

1. Configure and build `arm/da14695` template:

```
$ make confload-arm/da14695
$ make
```

2. Flash resulting binary to DA14695 QSPI flash memory:

```
$ ./scripts/dialog/da14695/flash_qspi.sh
```

### Debugging

1. Start Segger JLink GDB server:

```
$ ./scripts/dialog/da14695/jlink_gdb_server_start.sh
```

2. In another terminal connect with usual arm-none-eabi-gdb to the target:

```
$ ./scripts/dialog/da14695/gdb_start.sh
```

It starts arm-none-eabi-gdb and performs SWD initialization and board reset. Now you can work with GDB as usual.

### Diag output (RTT)

When GDB starts as described above, it sets SEGGER RTT (Real Time Transfer) address and you can get the output from RTT now:

```
$ telnet localhost 19021
```