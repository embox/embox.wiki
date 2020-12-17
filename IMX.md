Embox supports several boards on i.MX6 chips. You can try on qemu with 'sabrelite' machine without any hardware boards. You need configure with 'platform/imx/imx6/sabrelite' template, build and execute in usual way:
```
make confload-platform/imx/imx6/sabrelite
make
./scripts/qemu/auto_qemu
```

