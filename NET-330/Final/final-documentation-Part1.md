# Final Project

## Subnet Table
Private addressing space for VLANs: 172.16.0.0/16

### Main VLAN table
| name | VLAN name | VLAN # | Hosts-needed | network | netmask | Router Address |
| --- | --- | --- | --- | --- | --- | --- |
| Clinic           | clinic   | 10  | 600 | 172.16.0.1 - 172.16.3.264   | /22 | 172.16.0.1  |
| Guest            | guest    | 20  | 600 | 172.16.4.1 - 172.16.7.254   | /22 | 172.16.4.1  |
| building control | shared   | 30  | 400 | 172.16.8.1 - 172.16.9.254   | /23 | 172.16.8.1  |
| Backbone         | backbone | 100 | 150 | 172.16.10.1 - 172.16.10.254 | /24 | 172.16.10.1 |
| Psychiatric      | psych    | 40  | 150 | 172.16.11.1 - 172.16.11.254 | /24 | 172.16.11.1 |
| Counceling       | councel  | 50  | 150 | 172.16.12.1 - 172.16.12.254 | /24 | 172.16.12.1 |
| Production       | prod     | 60  | 150 | 172.16.13.1 - 172.16.13.254 | /24 | 172.16.13.1 |
| Development      | dev      | 70  | 150 | 172.16.14.1 - 172.16.14.254 | /24 | 172.16.14.1 |
| Health Records   | hrec     | 80  | 150 | 172.16.15.1 - 172.16.15.254 | /24 | 172.16.15.1 |

### South VLAN table
| name | VLAN name | VLAN # | Hosts-needed | network | netmask | Router Address |
| --- | --- | --- | --- | --- | --- | --- |
| clinic           | south-clinic | 110 | 150 | 172.16.16.1 - 172.16.16.254 | /24 | 172.16.16.1 |
| guest            | south-guest  | 120 | 150 | 172.16.17.1 - 172.16.17.254 | /24 | 172.16.17.1 |
| building control | south-shared | 130 | 150 | 172.16.18.1 - 172.16.18.254 | /24 | 172.16.18.1 |

### North VLAN table
| name | VLAN name | VLAN # | Hosts-needed | network | netmask | Router Address |
| --- | --- | --- | --- | --- | --- | --- |
| clinic           | north-clinic | 210 | 150 | 172.16.19.1 - 172.16.19.254 | /24 | 172.16.19.1 |
| guest            | north-guest  | 220 | 150 | 172.16.20.1 - 172.16.20.254 | /24 | 172.16.20.1 |
| building control | north-shared | 230 | 150 | 172.16.21.1 - 172.16.21.254 | /24 | 172.16.21.1 |

## What worked and didn't work
1. I had a typo within the OSPF configuration on my Main East Distribution with the router-id in the OSPF configuration, where it was identical to the Main West Distribution. That has been resolved
2. As I was copy/pasting code from below into the multi-layer switches and routers, I had typos in the code that resulted in errors. They were fixed.
3. Overall, building the initial setup was rather simple; if anything, tedious and time-consuming.

## Router/Multi-Layer switch code

Main Border Router:
```
enable
configure terminal
hostname Main-Border-Alex

interface GigabitEthernet0/0
ip address 172.16.10.4 255.255.255.0
ip ospf authentication message-digest
ip ospf message-digest-key 1 md5 Hospital

interface GigabitEthernet0/1
ip address 152.16.10.1 255.255.255.0
no shutdown
exit

ip route 0.0.0.0 0.0.0.0 152.16.10.2
router ospf 1
router-id 4.4.4.4
network 172.16.10.0 0.0.0.255 area 0
area 0 authentication message-digest
default-information originate
exit

write memory
```

Main central:
```
enable
configure terminal
hostname MC-Alex

vlan 10
name clinic
vlan 20
name guest
vlan 30
name shared
vlan 60
name prod
vlan 70
name dev
vlan 80
name hrec
vlan 100
name backbone
exit

interface vlan10
ip address 172.16.0.1 255.255.252.0
no shutdown
interface vlan20
ip address 172.16.4.1 255.255.252.0
no shutdown
interface vlan30
ip address 172.16.8.1 255.255.254.0
no shutdown
interface vlan60
ip address 172.16.13.1 255.255.255.0
no shutdown
interface vlan70
ip address 172.16.14.1 255.255.255.0
no shutdown
interface vlan80
ip address 172.16.15.1 255.255.255.0
no shutdown
interface vlan100
ip address 172.16.10.1 255.255.255.0
ip ospf authentication message-digest
ip ospf message-digest-key 1 md5 Hospital
no shutdown
exit

ip routing
router ospf 1
router-id 1.1.1.1
network 172.16.0.0 0.0.3.255 area 0
network 172.16.4.0 0.0.3.255 area 0
network 172.16.8.0 0.0.1.255 area 0
network 172.16.10.0 0.0.0.255 area 0
network 172.16.13.0 0.0.0.255 area 0
network 172.16.14.0 0.0.0.255 area 0
network 172.16.15.0 0.0.0.255 area 0
area 0 authentication message-digest
passive-interface vlan10
passive-interface vlan20
passive-interface vlan30
passive-interface vlan60
passive-interface vlan70
passive-interface vlan80
exit

write memory
```

Main west:
```
enable
configure terminal
hostname MW-Alex

vlan 10
name clinic
vlan 20
name guest
vlan 30
name shared
vlan 50
name councel
vlan 100
name backbone
exit

interface vlan50
ip address 172.16.12.1 255.255.255.0
no shutdown
interface vlan100
ip address 172.16.10.2 255.255.255.0
ip ospf authentication message-digest
ip ospf message-digest-key 1 md5 Hospital
no shutdown
exit

ip routing
router ospf 1
router-id 2.2.2.2
network 172.16.10.0 0.0.0.255 area 0
network 172.16.12.0 0.0.0.255 area 0
area 0 authentication message-digest
passive-interface vlan50
exit

write memory
```

Main east:
```
enable
configure terminal
hostname ME-Alex

vlan 10
name clinic
vlan 20
name guest
vlan 30
name shared
vlan 40
name psych
vlan 100
name backbone
exit

interface vlan40
ip address 172.16.11.1 255.255.255.0
no shutdown
interface vlan100
ip address 172.16.10.3 255.255.255.0
ip ospf authentication message-digest
ip ospf message-digest-key 1 md5 Hospital
no shutdown
exit

ip routing
router ospf 1
router-id 3.3.3.3
network 172.16.10.0 0.0.0.255 area 0
network 172.16.11.0 0.0.0.255 area 0
area 0 authentication message-digest
passive-interface vlan40
exit

write memory
```

North Distribution:
```
enable
configure terminal
hostname north-dist-Alex

vlan 210
name north-clinic
vlan 220
name north-guest
vlan 230
name north-shared

interface GigabitEthernet0/1
no switchport
ip address 89.25.202.2 255.255.255.0
no shutdown
exit
# GigabitEthernet0/2 set to Trunk

interface vlan210
ip address 172.16.19.1 255.255.255.0
no shutdown
interface vlan220
ip address 172.16.20.1 255.255.255.0
no shutdown
interface vlan230
ip address 172.16.21.1 255.255.255.0
no shutdown
exit

ip route 0.0.0.0 0.0.0.0 89.25.202.1

write memory
```

South Distribution:
```
enable
configure terminal
hostname south-dist-Alex

vlan 110
name south-clinic
vlan 120
name south-guest
vlan 130
name south-shared

interface GigabitEthernet0/1
no switchport
ip address 212.232.16.2 255.255.255.0
no shutdown
exit
# GigabitEthernet0/2 set to Trunk

interface vlan110
ip address 172.16.16.1 255.255.255.0
no shutdown
interface vlan120
ip address 172.16.17.1 255.255.255.0
no shutdown
interface vlan130
ip address 172.16.18.1 255.255.255.0
no shutdown
exit

ip route 0.0.0.0 0.0.0.0 212.232.16.1

write memory
```
