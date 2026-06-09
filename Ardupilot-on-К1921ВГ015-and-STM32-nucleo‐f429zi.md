## Prepare ArduPilot

#### Clone ArduPilot repository (Embox fork)
```shell
git clone --recurse-submodules git@github.com:embox/ardupilot.git
```
```shell
cd ardupilot
```
```shell
git rebase origin/embox-master
```
```shell
git submodule update --init --recursive
```

#### Install some required dependencies
```shell
Tools/environment_install/install-prereqs-ubuntu.sh 
```

#### Activate ArduPilot venv
(if you haven't made ArduPilot venv default for python)
```shell
source $HOME/venv-ardupilot/bin/activate
```

## Build Embox

#### Add ArduPilot as an external project
```shell
cd <path_to_Embox>
```
```shell
make ext_conf EXT_PROJECT_PATH=<path_to_ArduPilot>
```

#### Load ArduPilot configuration
```shell
make confload-ext_project/ArdupilotEmbox/embox_vostok_vg015_dev # for vg015
make confload-ext_project/ArdupilotEmbox/embox_nucleo_f429zi # for nucleo-f429zi
```

#### Build Embox in [ArduPilot venv](#Activate-ArduPilot-venv)
```shell
make -j$(nproc)
```

## Run ArduCopter

#### Load Embox on STM:
 * Connect with OpenOCD:
 ```
 $ sudo openocd -f /usr/share/openocd/scripts/board/st_nucleo_f4.cfg
 ```
 * Load Embox with usual gdb commands
 ```
 $ arm-none-eabi-gdb build/base/bin/embox
 (gdb) target remote :3333
 (gdb) monitor halt
 (gdb) load
 (gdb) monitor reset
 (gdb) continue
 ```
#### Load Embox on VG015

[[Vostok_vg015_dev]]

#### Run QGroundControl
```
./QGroundControl-x86_64.AppImage
```
