
## Embox on QEMU emulator
QEMU supports most of the modern popular processor architectures, including supported Embox: i386, MIPS32, PowerPC32, SPARC v8, Microblaze, RISC-V, different ARMs. Also, QEMU supports a lot of different platforms. Except this, QEMU very useful and has own GDB server. So it's a comfortable way to start developing on QEMU with suitable platform.

### Build Embox for running on QEMU

Simplest way to start Embox on QEMU with specific processor arcitecture is using <arch>/qemu templates.

```
make confload-<arch>/qemu
```

for example for arm

```
make confload-arm/qemu
```

After that install required dependecies (for example, on Debian: `sudo apt install gcc-10-multilib qemu-system-x86`) and hit `make`


### Run Embox on QEMU

Simplest way to run Embox on QEMU is using a script:
```
  ./scripts/qemu/auto_qemu
```
The script parses options from ./conf/* which was using during build Embox.
You should check support or not the script your template (hardware in the template)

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

### Debugging
You can use the same script with *-s -S -no-kvm* flags for debugging:
```
$ sudo ./scripts/qemu/auto_qemu -s -S -no-kvm
```
After running that QEMU waits for a connection from a gdb-client. Run gdb in the other terminal:
```
$ gdb ./build/base/bin/embox
...
(gdb) target remote :1234
(gdb) continue
```
The system starts to load.

At any moment in gdb terminal you can type <kbd>ctrl + C</kbd> and see the stack of the current thread (`backtrace`) or set breakpoints (`break <function name>`, `break <file name>:<line number>`).