### Quake3
Embox uses [ioquake3](ttps://ioquake3.org/) project to run Quake3 game. It demonstrates OpenGL API which based on [[Mesa3D]].

#### Configure and build
 Use `make confload-project/quake3/x86_qemu` for configure and `make` for build
 
#### Prepare hda image with data for quake3
You need data from original CD. The follow files is reuired:
```./baseq3/pak8.pk3
./baseq3/pak7.pk3
./baseq3/pak6.pk3
./baseq3/pak5.pk3
./baseq3/pak4.pk3
./baseq3/pak3.pk3
./baseq3/pak2.pk3
./baseq3/pak1.pk3
./baseq3/pak0.pk3
```
You also need to install qemu-utils `sudo apt install qemu-utils`

```
# Create qcow2-image
qemu-img create -f qcow2 quake.img 1G

sudo modprobe nbd max_part=63

# format qcow2-image to ext4
sudo qemu-nbd -c /dev/nbd0 quake.img
sudo mkfs.ext4 /dev/nbd0
sudo mount /dev/nbd0 /mnt
# write reqired files from baseq3
sudo cp -r <path to instaleled q3>/baseq3 /mnt
sync
sudo umount /mnt
sudo qemu-nbd -d /dev/nbd0
```

#### Run
Use auto_qemu script with hda option `./scripts/qemu/auto_qemu -hda quake.img`

[Short demonstration video](https://www.youtube.com/watch?v=t6k_FSF-py0&t=2s)
