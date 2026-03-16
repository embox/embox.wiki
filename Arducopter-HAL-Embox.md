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
make confload-ext_project/ArdupilotEmbox/embox_arm_qemu
```

#### Build Embox in [ArduPilot venv](#Activate-ArduPilot-venv)
```shell
make -j$(nproc)
```

## Run ArduCopter (mavproxy)

#### Run Embox on Qemu
```shell
./scripts/qemu/auto_qemu
```

#### Run mavproxy in [ArduPilot venv](#Activate-ArduPilot-venv)
```
mavproxy.py --master udp:10.0.2.10:14550 --console
```

## Run ArduCopter (QGroundControl)

#### Download QGroundControl
https://docs.qgroundcontrol.com/master/en/qgc-user-guide/getting_started/download_and_install.html

#### Run Embox on Qemu
```shell
./scripts/qemu/auto_qemu
```

#### Run QGroundControl
```
./QGroundControl-x86_64.AppImage
```
