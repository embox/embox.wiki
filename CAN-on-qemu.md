## Embox

#### Load configuration
```shell
make confload-x86/qemu
```

#### Add CAN drivers and commands to mods.conf (if missing)
```shell
@Runlevel(1) include embox.driver.can.kvaser_pci(dev_id=0)   /* /dev/can0 */
@Runlevel(1) include embox.driver.can.ctucanfd_pci(dev_id=1) /* /dev/can1 */
include embox.cmd.hw.can_utils.candump
include embox.cmd.hw.can_utils.cansend
```

#### Build
```shell
make -j$(nproc)
```

#### Run Embox
```shell
sudo ./scripts/qemu/auto_qemu_with_socketcan
```

#### Receive traffic from can0
```shell
service candump can0
```

#### Receive traffic from can1
```shell
candump can1
```

## Linux (host)

#### Install can-utils
```shell
sudo apt install can-utils
```

#### Send CAN 2.0 frame (vcan0 -> can0)
```shell
cansend vcan0 123#AABBCCDD
```

#### Send CAN FD frame (vcan1 -> can1)
```shell
cansend vcan1 123##011223344556677889900
```
