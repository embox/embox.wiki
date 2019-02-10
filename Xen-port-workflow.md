# Info
Development of Xen port requires access to machine with xen hypervisor installed and dom0 configured. The setup instructions depend on host OS and distribution. For example, Ubuntu's one: https://help.ubuntu.com/community/Xen. To make life easier we've add Vagrant VM definition with hypervisor preinstalled

## Vagrant
Vagrant is common way for distribution of virtual machines targeted for development.
You should have Vagrant (https://www.vagrantup.com) and Virtualbox (https://www.virtualbox.org) installed to proceed.

Despite Vagrant recommends installing latest official version from site, I beleive not-so-fresh Vagrant from distribution repositories will work too. Same applies to Virtualbox.
    
### Xen on Vagrant (via Virtualbox)
Vagrant simplifes synchronization of project tree to VM instance. Last one could use "shared folder" mechanisms of Virtualbox. However, Xen kernels are incompatible with virtualbox guest driver which is responsible for "shared folders". So we more conservative (and least intrusive for host system) rsync method, which is also supported by Vagrant.

# Usage

## Initialization

### First-time initialization
Vagrant provisioner requires `vagrant-reload` plugin installed. To avoid possible issues, install the plugin before running the sequence.
```sh 
$ vagrant plugin install vagrant-reload
```
It's recommended to re-install the plugin after vagrant update.

### Initialize Vagrant VM
Run virtual machine that will host xen hypervisor. It will host Embox for running and debugging.

```
$ vagrant up xen
```

The `vagrant up` will not harm running machine and will start it if it's down for some reason.

### Embox config

Take one of `xen/...` config (at the moment of writing there is `xen/debug`)
```sh
$ make confload-xen/debug
```

## During Development

Suppose you just made confload or made a change, you need to rebuild embox and (re)start it.

```sh
$ make # Build embox
...
Build complete
$ vagrant rsync # Sync the tree to Vagrant instance
$ vagrant ssh # Get into vagrant machine shell
ubuntu@ubuntu-xenial:/embox$ ./scripts/xen/run_xen # Start new xen domain and attach console
Parsing config from /tmp/xen_embox.cfg
... 
# Here should be xen debug output and embox output
# When you need to detach from xen console, press Ctrl + ]
ubuntu@ubuntu-xenial:/embox$ sudo xl destroy embox # Destory still running domain
ubuntu@ubuntu-xenial:/embox$ exit # or press Ctrl + D. Machine will remain running.
```

Typing constantly `vagrant ssh`, `run_xen`, `xl destory` could be tediously, so I'd recommend open vagrant ssh session in separate terminal window and start `
tmux` session there.

### Debugging

Xen domain debugging performed with `gdbsx` that will provide gdb-server (http://www-archive.xenproject.org/files/xensummit_intel09/xen-debugging.pdf)

Vagrant have setup for port forwarding `1234` that should be used for gdbsx.

To pause embox on startup, pass `-p` to `run_xen` (it will be bypassed to `xl create`)

In whole, debugging session looks like
```
# 1st vagrant shell
ubuntu@ubuntu-xenial:/embox$ ./scripts/xen/run_xen -p

# 2nd vagrant shell
ubuntu@ubuntu-xenial:/embox$ gdbsx -a <numeric-dom-id> 32 1234

# host shell
$ gdb build/base/bin/embox
(gdb) target remote :1234
(gdb) cont
```
#### gdbsxloop (convenience debugging script)

Constantly restarting xen and gdbsx can be tedious. There is a convenience script `./scripts/xen/gdbsxloop` that will
1. start `run_xen -p`
2. start gdbsx with proper dom-id
3. wait for exit from xen console (with `Ctrl+P`)
4. stop the domain, kill the gdbsx
4. go to (1.) if there is `gdbsx.lck` in current directory.

#### interrupting the domain
`ctrl+c` in gdb doesn't make domain to interrupt. To get back to debugging section while domain is running, use 
```
# xl pause embox
```
