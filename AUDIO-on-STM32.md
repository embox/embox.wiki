### STM32F7-Discovery

#### PJSIP

1. Configure Embox with `make confload-platform/pjsip/stm32f7cube`.

2. Edit file `platform/pjsip/cmds/Mybuild` and type the following:
```
    option string sip_domain = "server"
    option string sip_user = "username"
    option string sip_passwd = "password"
```
where `server` is SIP server (e.g. sip.linphone.org), `username` and `password` are your account on the specified server.

3. Build Embox with `make` and load into STM32F7-Discovery. You can see how to load Embox into STM32 board [here](https://github.com/embox/embox/wiki/Running-Embox-on-STM32xxDiscovery).

4. In Embox type "simple_pjsua_imported". After command execution, you will something like this:
```
00:00:12.870    pjsua_acc.c  ....SIP outbound status for acc 0 is not active
00:00:12.884    pjsua_acc.c  ....sip:alexk2222@sip.linphone.org: registration success, status=200 (Registration succes
00:00:12.911    pjsua_acc.c  ....Keep-alive timer started for acc 0, destination:91.121.209.194:5060, interval:15s
```

5. Finally, after you can make a call to Embox using a SIP phone (linphone, pjsua, or some other).
Insert headphones to CN10 out and speak to the MEMS microphones (Micro Left and Micro Right located alongside the display) on the board.

#### Record and play your voice

1. `make confload-platform/pjsip/stm32f7cube && make -j4`
2. In Embox type the following to record your voice:
```
record -r 16000 -c 2 -d 10000 -m C0000000
```
This command will create stereo 16000 Hz WAV with 10 s duration.

Play this WAV with:
```
play -m C0000000
```