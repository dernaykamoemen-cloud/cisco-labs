# Lab 03 – VLAN Communication Across Multiple Switches

## Objective
Study when devices can communicate across switches, before and after configuring a trunk.

## Topology
3 switches (Switch-PT) and 7 PCs, all in network 192.168.1.0/24.

| PC | Switch | Port | VLAN | IP address |
|---|---|---|---|---|
| PC1 | SW1 | Fa0/1 | 1 (default) | 192.168.1.1 |
| PC2 | SW1 | Fa1/1 | 1 (default) | 192.168.1.2 |
| PC3 | SW2 | Fa0/1 | 2 (A) | 192.168.1.3 |
| PC4 | SW2 | Fa1/1 | 3 (B) | 192.168.1.4 |
| PC5 | SW3 | Fa0/1 | 2 (A) | 192.168.1.5 |
| PC6 | SW3 | Fa1/1 | 3 (B) | 192.168.1.6 |
| PC7 | SW3 | Fa3/1 | 1 (default) | 192.168.1.7 |

Links between switches:
- SW1 Fa2/1 to SW2 Fa2/1 (VLAN 1)
- SW2 Fa3/1 to SW3 Fa2/1 (trunk)

## VLAN Configuration (SW2 and SW3)
```
enable
configure terminal
vlan 2
 name A
vlan 3
 name B
interface fa0/1
 switchport mode access
 switchport access vlan 2
interface fa1/1
 switchport mode access
 switchport access vlan 3
end
```
## Trunk Configuration
SW2:
```
configure terminal
interface fa3/1
 switchport mode trunk
end
copy running-config startup-config
```
SW3:
```
configure terminal
interface fa2/1
 switchport mode trunk
end
copy running-config startup-config
```
## Results
| Test | Before trunk | After trunk |
|---|---|---|
| PC3 to PC5 (VLAN A) | Fails | Succeeds |
| PC4 to PC6 (VLAN B) | Fails | Succeeds |
| PC3 to PC4 (A to B) | Fails | Fails |
| PC1 to PC3 (VLAN 1 to A) | Fails | Fails |
| PC1 to PC7 (VLAN 1) | Succeeds | Succeeds |

## Conclusion
A trunk carries several VLANs between switches. Communication between different VLANs still requires routing.
