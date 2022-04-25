### PJSIP on Embox
PJSIP is an open source multimedia communication library written in C language implementing standard based protocols such as SIP, SDP, RTP, STUN, TURN, and ICE. PJSIP is used in Embox for desing SIP (VoIP) phone.

There are two demos 'simple_pjsua' and 'sip_nuklear'. 'simple_pjsua' is a simple phone application from PJSIP project. 'sip_nuklear' is an application with GUI. Both demos run on follow platfroms:
* x86-qemu
* [[PJSIP on STM32]]

You can watch the video with sip_nuklear on STM32 [here](https://youtu.be/fJ-HNopjQkM).

### Configure and build Embox
* Choose a supported platform:
  * run simple_pjua
    * on qemu-system-i386 `make confload-project/pjsip/x86-qemu`.
    * on 32F746GDISCOVERY `make confload-project/pjsip/stm32f746g-discovery`.
    * on 32F769IDISCOVERY `make confload-project/pjsip/stm32f769i-discovery` .
  * run sip_nuklear
    * on qemu-system-i386 `make confload-project/pjsip/x86-qemu-sip-nuklear`.
    * on 32F769IDISCOVERY `make confload-project/pjsip/stm32f769i-discovery-sip-nuklear` 
* Set up wished network setting with editing 'network' and 'resolv.conf' files in rootfs ('conf/rootfs')
``` 
        iface eth0 inet static
        	address 192.168.2.128
        	netmask 255.255.255.0
        	gateway 192.168.2.1
        	hwaddress aa:bb:cc:dd:ee:02

        iface eth0 inet dhcp
```
* Set up your SIP account options in 'conf/simple_pjsua_sip_account.inc':

``` 
           #define SIP_DOMAIN     "SIP server address"
           #define SIP_USER       "username"
           #define SIP_PASSWD     "password"
```
   where `server` is SIP server address (e.g. `sip.linphone.org`), `username` and `password` are your account on the specified server.

* build the image
  `make`

#####  Run simple_pjua
###### Run as a listener
  In Embox console type "simple_pjsua_imported". After command execution, you will see something the following:
```
    00:00:12.870    pjsua_acc.c  ....SIP outbound status for acc 0 is not active
    00:00:12.884    pjsua_acc.c  ....sip:alexk2222@sip.linphone.org: registration success, status=200 (Registration succes
    00:00:12.911    pjsua_acc.c  ....Keep-alive timer started for acc 0, destination:91.121.209.194:5060, interval:15s
```
  After that calling to your sip account is available (`sip:alexk2222@sip.linphone.org` in this axample)
###### Calling to another sip account
  You can make a call from Embox using a SIP phone (simple_pjsua, pjsua or another, see [NOTE: Linphone](https://github.com/embox/embox/wiki/AUDIO-on-STM32/#note-linphone) below if you are using linphone).
Insert speakers to CN10 out and speak to the MEMS microphones (Micro Left and Micro Right located beside the display).

   For example, to make a call from to some linphone account do:
```
     simple_pjsua_imported sip:some_account@sip.linphone.org
```
#####  Run sip_nuklear
   Run 'sip_nuklear' as a listener calling 'sip_nuklear' command from Embox console with an input device ('/dev/stm32-ts' for STM32 and '/dev/ps-mouse' for x86/qemu)
```
     sip_nuklear /dev/stm32-ts
```

#### NOTE: Linphone
   If you are using linphone, probably you will need some of the following things:
   * Set up UDP (SIP)
   * If you cannot register on a SIP server due to you are behind NAT, use `Behind NAT/ Firewall (use uPnP)`, read more [here](http://www.linphone.org/news/13/26/Linphone-UPnP.html).
   * Disable all codecs except PCMU and PCMA

#### Troubleshooting
* If a connection to SIP server was not established, please make sure DNS is configured correctly in Embox:
```
# ping google.com
```

If ping doesn't work, then check your conf/mods.conf and check if there is correct nameserver in 'conf/rootfs/resolv.conf'.
* If you connected to SIP server but doesn't hear anything, please make sure Audio can be recorded and played well on your board, use 'play' and 'record' command for this.

