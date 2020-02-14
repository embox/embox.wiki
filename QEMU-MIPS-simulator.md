<img src="https://github.com/embox/embox/wiki/images/platforms/mips-qemu.jpg" width="320" height="240" align="right">

### Description
Embox run on 'qemu-system-mips' 'mipssim' machine by default. 'mips/qemu' template contains network with 'mipsnet' netcard.

### Build

For building:

```
  make confload-mips/qemu
  make
```

### Run

```
  ./scripts/qemu/auto_qemu
```

### Testing

* You can types some commands in console.
* You can connect with telnet

```
  telnet 10.0.2.16
```
* You can test 'httpd' with default web site set in browser command line 

```
  http://10.0.2.16
```
