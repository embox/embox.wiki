#### Running PJSIP on STM32F7Discovery

Embox is able to run PJSIP on the following boards:
* [32F746GDISCOVERY](https://www.st.com/en/evaluation-tools/32f746gdiscovery.html) board with 340 Kb RAM and 1 Mb ROM.
* [32F769IDISCOVERY](https://www.st.com/en/evaluation-tools/32f769idiscovery.html) board with 512 Kb RAM and 2 Mb ROM.

Demo video  is [here](https://www.youtube.com/watch?v=W6wuEIZJf8o).

##### Configure and Build Embox
 1. Configure Embox with 
     * `make confload-platform/pjsip/stm32f746g-discovery` for 32F746GDISCOVERY.
     * `make confload-platform/pjsip/stm32f769i-discovery` for 32F769IDISCOVERY.
 2. Set up some options for Embox modules. Open configuration file `conf/mods.config` 
     * Set up your SIP account optoins changing the following line:
       ```
        include platform.pjsip.cmd.simple_pjsua_imported(
          sip_domain="server",
          sip_user="username",
          sip_passwd="password"
        )
       ```
       where `server` is SIP server address (e.g. `sip.linphone.org`), `username` and `password` are your account on the specified server.
    * Set up you dns address changing the line:
      ```
       include embox.net.lib.dns_fixed(nameserver="8.8.8.8")
      ```
 3. Set up some IP address. Open configuration file `conf/start_script.inc` and set up IP address staticaly
     ```
      "ifconfig eth0 192.168.2.128 netmask 255.255.255.0 hw ether AA:BB:CC:DD:EE:02 up",
      "route add 192.168.2.0 netmask 255.255.255.0 eth0",
      "route add default gw 192.168.2.1 eth0",
    ```
  4. Build Embox with `make`

#####  Load Embox image into STM32F7-Discovery
   You can see how to load Embox into STM32 board [here](https://github.com/embox/embox/wiki/Running-Embox-on-STM32xxDiscovery).

#####  Run PJSIP

 1. Run as a listener
  In Embox console type "simple_pjsua_imported". After command execution, you will see something the following:
  ```
  00:00:12.870    pjsua_acc.c  ....SIP outbound status for acc 0 is not active
  00:00:12.884    pjsua_acc.c  ....sip:alexk2222@sip.linphone.org: registration success, status=200 (Registration succes
  00:00:12.911    pjsua_acc.c  ....Keep-alive timer started for acc 0, destination:91.121.209.194:5060, interval:15s
  ```
  After that calling to your sip account is available (`sip:alexk2222@sip.linphone.org` in this axample)
 2. Calling to another sip account
  You can make a call from Embox using a SIP phone (simple_pjsua, pjsua or another, see [NOTE: Linphone](https://github.com/embox/embox/wiki/AUDIO-on-STM32/#note-linphone) below if you are using linphone).
Insert speakers to CN10 out and speak to the MEMS microphones (Micro Left and Micro Right located beside the display).

   For example, to make a call from to some linphone account do:
   ```
    embox>simple_pjsua_imported sip:some_account@sip.linphone.org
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

If ping doesn't work, then check your conf/mods.config and check if `include embox.net.lib.dns_fixed(nameserver="192.168.0.1")` has correct nameserver.
* If you connected to SIP server but doesn't hear anything, please make sure Audio can be recorded and played well on your board, the tutorial is [here](https://github.com/embox/embox/wiki/AUDIO-on-STM32).