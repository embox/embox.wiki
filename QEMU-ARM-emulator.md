
### Description
Embox run on 'qemu-system-arm' 'integrator-cp' machine by default. 'arm/qemu' template contains network with 'lan91c111' netcard.

### List of supported machines
  * qemu - Integrator-cp
  * sabrelite

### Build
For building:

```
  make confload-arm/qemu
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
