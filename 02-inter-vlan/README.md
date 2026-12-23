# Lab 02 – Inter-VLAN Routing (Router-on-a-Stick)

## Objective
Allow two VLANs to communicate through one router, using subinterfaces and an 802.1Q trunk.

## Topology
1 router (2621XM, R1), 1 switch (2960, SW1), 4 PCs.

R1 Fa0/0 is connected to SW1 Fa0/1 (trunk).

| PC | Switch port | VLAN | IP address | Default gateway |
|---|---|---|---|---|
| PC0 | Fa0/2 | 2 (VLAN-A) | 192.168.10.9 | 192.168.10.11 |
| PC1 | Fa0/5 | 2 (VLAN-A) | 192.168.10.10 | 192.168.10.11 |
| PC2 | Fa0/4 | 3 (VLAN-B) | 192.168.10.17 | 192.168.10.19 |
| PC3 | Fa0/3 | 3 (VLAN-B) | 192.168.10.18 | 192.168.10.19 |

Subnet mask: 255.255.255.248 (/29)

## Switch Configuration (SW1)
```
enable
configure terminal
hostname SW1
vlan 2
 name VLAN-A
vlan 3
 name VLAN-B
interface range fa0/2, fa0/5
 switchport mode access
 switchport access vlan 2
interface range fa0/3, fa0/4
 switchport mode access
 switchport access vlan 3
interface fa0/1
 switchport mode trunk
end
copy running-config startup-config
```
## Router Configuration (R1)
```
enable
configure terminal
hostname R1
interface fa0/0
 ip address 192.168.10.1 255.255.255.248
 no shutdown
interface fa0/0.2
 encapsulation dot1Q 2
 ip address 192.168.10.11 255.255.255.248
interface fa0/0.3
 encapsulation dot1Q 3
 ip address 192.168.10.19 255.255.255.248
end
copy running-config startup-config
```
## Verification
```
show vlan brief
show interfaces trunk
show ip interface brief
```
## Expected Results
- Same VLAN: ping succeeds.
- Different VLANs: ping succeeds through the router.

## Key Point
encapsulation dot1Q must be configured before assigning an IP address to a subinterface.
