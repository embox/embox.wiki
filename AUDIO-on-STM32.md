### STM32F7-Discovery

#### Record and play your voice

1. `make confload-platform/pjsip/stm32746g && make -j4`
2. In Embox type the following to record your voice:
```
record -r 16000 -c 2 -d 10000 -m 0x60000000
```
This command will create stereo 16000 Hz WAV with 10 s duration and save it at address `0x60000000` (start of SDRAM).

Play this WAV with:
```
play -m 0x60000000
```