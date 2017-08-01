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

### Initialize Vagrant VM:
```
$ vagrant up xen
```

If you have no `vagrant-reload` plugin installed, you'll be asked for. In critial case you'll get error regarding `reload` provisioner. You should run 
```sh 
$ vagrant plugin install vagrant-reload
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