[DA14695](https://www.dialog-semiconductor.com/products/da14695-development-kit-usb) ARM
Cortex-M33 and features Bluetooth 5.1.

Memories:
* 32 Mbit FLASH memory (QSPI)
* 512 kB Data SRAM with retention
capabilities
* 4 kB One-Time-Programmable (OTP)
memory
* 16 kB Cache SRAM with retention
capabilities
* 128 kB ROM (including boot ROM and
PKI routines for Flash image
authentication)

### Build

Configure and build `platform/dialog/da14695` template:

```
$ make confload-platform/dialog/da14695
$ make
```

NOTE1: During this stage, you will be asked to download Dialog SDK and SEGGER RTT.

### Flash

1. Update USB rules:

Create file `/etc/udev/rules.d/99-smartsnippets_studio_common_ftdi_devices.rules` with the following lines:

```
ACTION!="add", SUBSYSTEM!="usb_device", GOTO="smartsnippets_studio_rules_end"

# Make all devices readable and writtable for all users
ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6010", MODE="0666"
ATTRS{idVendor}=="1366", ATTRS{idProduct}=="0101", MODE="0666"
ATTRS{idVendor}=="1366", ATTRS{idProduct}=="0105", MODE="0666"
ATTRS{idVendor}=="1366", ATTRS{idProduct}=="1015", MODE="0666"
ATTRS{idVendor}=="0424", ATTRS{idProduct}=="2512", MODE="0666"

# End
LABEL="smartsnippets_studio_rules_end"
```

2. Flash resulting binary to DA14695 QSPI flash memory:

```
$ ./scripts/dialog/da14695/flash_qspi.sh
```

NOTE2: When you flash for the first time, the basic QSPI init will be started. It will ask to specify flash name, active_image_address and update_image_address. It's an example config:

```
. Using configuration:
. Product ID: DA1469x-00
. Product Header:
. 	active_image_address: 0x2000
. 	update_image_address: 0x2000
. 	flash_name: MX25U3235F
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