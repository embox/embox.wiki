### Run on arm-qemu

Configure Embox with 'templates/arm/c++_demo' template
```
make confload-arm/c++_demo
```
Add this line to config file 'conf/mods.conf'
```
include third_party.cmd.iperf
```
Build Embox
```
make
```
Run Embox
```
./scripts/qemu/auto_qemu
```
Run iperf in server mode on Embox
```
iperf -s 10.0.2.16
```
Run iperf in client mode on other system
```
iperf -c 10.0.2.16
```
