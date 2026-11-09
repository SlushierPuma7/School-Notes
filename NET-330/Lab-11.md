# Lab 11-1: Cisco Access-List Assignment
## What was done
- Access Lists were configured to allow and deny traffic to or from a destination. Nothing else noteworthy

## Issues
- None

## Code
NOTE: Configuration for all routers was already completed, the commands below are a reference for access-list

R3:
```
enable
configure terminal
ip access-list standard STND-1
deny 192.168.11.0 0.0.0.255
permit any
exit
interface serial 0/0/0
ip access-group STND-1 in
end
```

R2:
```
enable
configure terminal
ip access-list extended EXTEND-1
deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1
permit ip any any
exit
interface serial 0/0/0
ip access-group EXTEND-1 out
end
```

R1:
```
# VTY configs even though we're not told to, here as a reference
enable
configure terminal
ip access-list standard STND-2
permit 10.2.2.0 0.0.0.3
permit 192.168.30.0 0.0.0.255
exit
line vty 0 4
access-list STND-2 in
end

# BONUS
## ISP configuration
configure terminal
ip access-list extended ISP-IN
deny ip any host 192.168.20.210
permit ip any any
exit
interface serial 0/2/0
ip access-group ISP-IN in
exit

## Mail and Web server service allowance only
ip access-list extended SERVERS
permit tcp any host 192.168.20.200 eq 25   # Mail
deny ip any host 192.168.20.200
permit tcp any host 192.168.20.201 eq 80   # Web
deny ip any host 192.168.20.201
permit ip any any
exit
interface fastethernet 0/0
ip access-group SERVERS out
end
```
