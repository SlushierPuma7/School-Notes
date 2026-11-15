# Lab 12-1 IPv6 PT Lab

## What was done
- IPv6 routing setup on 3 routers.
- IPv6 is not automatically routing like IPv4 in CISCO Packet Tracer. Need to use `ipv6 unicast-routing`
- Can set IPv6 on hosts to automatic for configuration
- ISP configured on 2 routers by going into their interfaces and doing IPv6 autoconfig. This only works as VTEL was set up with `eui-64`.
- Lastly, RIP was enabled on every interface that was utilizing IPv6. Needs to be enabled on the interfaces.

## Issues
- Only one. When setting up RIP on the routers, I was trying to do it from normal config and not interface config.

## Code used

Champlain Router:
```
enable
configure terminal
ipv6 general-prefix champ-pre 2620:E4:C000::/64
interface fastethernet 0/1
ipv6 address 2620:E4:C000::1/64
no shutdown
exit
ipv6 unicast-routing
interface fastethernet 0/0
ipv6 address autoconfig
no shutdown
exit
ipv6 rip process1 enable
interface fastethernet 0/1
ipv6 rip process1 enable
exit
interface fastethernet 0/0
ipv6 rip process1 enable
exit
```

Middlebury Router:
```
enable
configure terminal
ipv6 general-prefix middle-pre 2001:1890:139D::/64
interface fastethernet 0/1
ipv6 address 2001:1890:139D::1/64
no shutdown
exit
ipv6 unicast-routing
interface fastethernet 0/0
ipv6 address autoconfig
no shutdown
exit
interface fastethernet 0/1
ipv6 rip process1 enable
exit
interface fastethernet 0/0
ipv6 rip process1 enable
exit
```

VTEL Router:
```
enable
configure terminal
ipv6 general-prefix vtel-pre 1800:2200:185::/64
interface fastethernet 0/0
ipv6 address 1800:2200:185::/64 eui-64
no shutdown
exit
ipv6 unicast-routing
interface fastethernet 0/0
ipv6 rip process1 enable
exit
```
