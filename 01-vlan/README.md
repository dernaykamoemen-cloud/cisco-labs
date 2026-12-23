# Lab 01 – VLAN Configuration

## Objective
Split one switch into two VLANs
(network 192.168.1.0/24).

| PC | IP address | Switch port | VLAN |
|---|---|---|---|
| PC0 | 192.168.1.1 | Fa0/1 | 2 (Marketing) |
| PC1 | 192.168.1.2 | Fa1/1 | 2 (Marketing) |
| PC2 | 192.168.1.3 | Fa2/1 | 3 (Accounting) |
| PC3 | 192.168.1.4 | Fa3/1 | 3 (Accounting) |

## Configuration
```
enable
configure terminal
hostname SW2
vlan 2
 name Marketing
vlan 3
 name Accounting
interface range fa0/1, fa1/1
 switchport mode access
 switchport access vlan 2
interface range fa2/1, fa3/1
 switchport mode access
 switchport access vlan 3
end
show vlan brief
```
## Results
- Same VLAN: ping succeeds.
- Different VLANs: ping fails.
