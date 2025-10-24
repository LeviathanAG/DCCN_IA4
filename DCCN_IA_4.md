# DCCN IA4

## Question A

- run this command in a pc other than pc0 since pc0 ip : `192.168.1.10`
```bash
ping 192.168.1.10
```


response : 

```
Cisco Packet Tracer PC Command Line 1.0
C:\>ping 192.168.1.10

Pinging 192.168.1.10 with 32 bytes of data:

Reply from 192.168.1.10: bytes=32 time<1ms TTL=128
Reply from 192.168.1.10: bytes=32 time=5ms TTL=128
Reply from 192.168.1.10: bytes=32 time<1ms TTL=128
Reply from 192.168.1.10: bytes=32 time<1ms TTL=128

Ping statistics for 192.168.1.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 5ms, Average = 1ms

C:\>
C:\>
```


## Question B

- go to `server 0` and note down ip.

- go to services > http method > edit last index.html with with SCE regno and name.

- go to a pc and access the web browser and query the server ip as the url.

## Question C

- go to each router and go to `CLI` mode.

- click `enter` once to start typing

- use the `enable` command to enable `exec mode`

- use command `ip show route` to display routing table of router_n where n - [0,4]
  
### router outs 

#### output for router0

```bash
Cisco Packet Tracer PC Command Line 1.0
C:\>ping 192.168.1.10

Pinging 192.168.1.10 with 32 bytes of data:

Reply from 192.168.1.10: bytes=32 time<1ms TTL=128
Reply from 192.168.1.10: bytes=32 time=5ms TTL=128
Reply from 192.168.1.10: bytes=32 time<1ms TTL=128
Reply from 192.168.1.10: bytes=32 time<1ms TTL=128

Ping statistics for 192.168.1.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 5ms, Average = 1ms

C:\>
C:\>
```

#### output for router1

```bash
Router1>enable
Router1#show ip route
Codes: C - connected, S - static, I - IGRP, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     10.0.0.0/30 is subnetted, 5 subnets
C       10.0.1.0 is directly connected, Serial0/0/0
C       10.0.2.0 is directly connected, Serial0/0/1
R       10.0.3.0 [120/1] via 10.0.2.2, 00:00:05, Serial0/0/1
R       10.0.4.0 [120/2] via 10.0.1.1, 00:00:21, Serial0/0/0
                 [120/2] via 10.0.2.2, 00:00:05, Serial0/0/1
R       10.0.5.0 [120/1] via 10.0.1.1, 00:00:21, Serial0/0/0
R    192.168.1.0/24 [120/1] via 10.0.1.1, 00:00:21, Serial0/0/0
C    192.168.2.0/24 is directly connected, FastEthernet0/0
R    192.168.3.0/24 [120/1] via 10.0.2.2, 00:00:05, Serial0/0/1
R    192.168.4.0/24 [120/2] via 10.0.2.2, 00:00:05, Serial0/0/1

```

### output for router2

```bash
Router2>enable
Router2#show ip route
Codes: C - connected, S - static, I - IGRP, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     10.0.0.0/30 is subnetted, 5 subnets
R       10.0.1.0 [120/1] via 10.0.2.1, 00:00:26, Serial0/0/0
C       10.0.2.0 is directly connected, Serial0/0/0
C       10.0.3.0 is directly connected, Serial0/0/1
R       10.0.4.0 [120/1] via 10.0.3.2, 00:00:16, Serial0/0/1
R       10.0.5.0 [120/2] via 10.0.3.2, 00:00:16, Serial0/0/1
                 [120/2] via 10.0.2.1, 00:00:26, Serial0/0/0
R    192.168.1.0/24 [120/2] via 10.0.2.1, 00:00:26, Serial0/0/0
R    192.168.2.0/24 [120/1] via 10.0.2.1, 00:00:26, Serial0/0/0
C    192.168.3.0/24 is directly connected, FastEthernet0/0
R    192.168.4.0/24 [120/1] via 10.0.3.2, 00:00:16, Serial0/0/1

Router2#
```

#### output for router3

```bash
Router3>enable
Router3#show ip route
Codes: C - connected, S - static, I - IGRP, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     10.0.0.0/30 is subnetted, 5 subnets
R       10.0.1.0 [120/2] via 10.0.4.2, 00:00:03, Serial0/0/1
                 [120/2] via 10.0.3.1, 00:00:02, Serial0/0/0
R       10.0.2.0 [120/1] via 10.0.3.1, 00:00:02, Serial0/0/0
C       10.0.3.0 is directly connected, Serial0/0/0
C       10.0.4.0 is directly connected, Serial0/0/1
R       10.0.5.0 [120/1] via 10.0.4.2, 00:00:03, Serial0/0/1
R    192.168.1.0/24 [120/2] via 10.0.4.2, 00:00:03, Serial0/0/1
R    192.168.2.0/24 [120/2] via 10.0.3.1, 00:00:02, Serial0/0/0
R    192.168.3.0/24 [120/1] via 10.0.3.1, 00:00:02, Serial0/0/0
C    192.168.4.0/24 is directly connected, FastEthernet0/0

Router3#
```


#### output for router 4

```bash
Router4>enable
Router4#show ip route
Codes: C - connected, S - static, I - IGRP, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     10.0.0.0/30 is subnetted, 5 subnets
R       10.0.1.0 [120/1] via 10.0.5.2, 00:00:22, Serial0/0/1
R       10.0.2.0 [120/2] via 10.0.5.2, 00:00:22, Serial0/0/1
                 [120/2] via 10.0.4.1, 00:00:23, Serial0/0/0
R       10.0.3.0 [120/1] via 10.0.4.1, 00:00:23, Serial0/0/0
C       10.0.4.0 is directly connected, Serial0/0/0
C       10.0.5.0 is directly connected, Serial0/0/1
R    192.168.1.0/24 [120/1] via 10.0.5.2, 00:00:22, Serial0/0/1
R    192.168.2.0/24 [120/2] via 10.0.5.2, 00:00:22, Serial0/0/1
R    192.168.3.0/24 [120/2] via 10.0.4.1, 00:00:23, Serial0/0/0
R    192.168.4.0/24 [120/1] via 10.0.4.1, 00:00:23, Serial0/0/0

Router4#
```



## Question D

theory question


## Question E