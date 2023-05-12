# Running iperf

## Set up iperf configuration

***x86_qemu:***

```shell
$ make confload-project/iperf/x86_qemu
```

## Build and run Embox

***x86_qemu:***

```shell
$ make
$ ./scripts/qemu/auto_qemu
```

## Run iperf server

```
root@embox:/#iperf -i 1 -s
------------------------------------------------------------
Server listening on TCP port 5001
TCP window size: 16.0 KByte (default)
------------------------------------------------------------
```

## Run iperf client

```shell
$ iperf -m -i 1 -t 10 -c 10.0.2.16
------------------------------------------------------------
Client connecting to 10.0.2.16, TCP port 5001
TCP window size: 45.0 KByte (default)
------------------------------------------------------------
[  3] local 10.0.2.10 port 37392 connected with 10.0.2.16 port 5001 (MSS=536)
[ ID] Interval       Transfer     Bandwidth
[  3] 0.0000-1.0000 sec  24.4 MBytes   204 Mbits/sec
[  3] 1.0000-2.0000 sec  25.0 MBytes   210 Mbits/sec
[  3] 2.0000-3.0000 sec  24.4 MBytes   204 Mbits/sec
[  3] 3.0000-4.0000 sec  24.6 MBytes   207 Mbits/sec
[  3] 4.0000-5.0000 sec  25.6 MBytes   215 Mbits/sec
[  3] 5.0000-6.0000 sec  19.9 MBytes   167 Mbits/sec
[  3] 6.0000-7.0000 sec  24.6 MBytes   207 Mbits/sec
[  3] 7.0000-8.0000 sec  25.1 MBytes   211 Mbits/sec
[  3] 8.0000-9.0000 sec  25.2 MBytes   212 Mbits/sec
[  3] 9.0000-10.0000 sec  25.1 MBytes   211 Mbits/sec
[  3] 10.0000-10.0016 sec   256 KBytes  1.28 Gbits/sec
[  3] 0.0000-10.0016 sec   244 MBytes   205 Mbits/sec
