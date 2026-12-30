# Lab 09 – SNMP

## Objective
Configure SNMP agents on a switch and two routers so they can be managed from a PC.

## Topology
2 routers (2911: R1, Router0), 1 switch (2950-24: SW0) and 1 PC.

| Device | Interface | IP address |
|---|---|---|
| PC1 | NIC | 192.168.10.2/24 (gateway 192.168.10.1) |
| SW0 | VLAN 1 | 192.168.10.4/24 |
| R1 | G0/1 | 192.168.10.1/24 |
| R1 | G0/0 | 200.100.10.1/30 |
| Router0 | G0/0 | 200.100.10.2/30 |

## Configuration

SW0:
```
enable
configure terminal
interface vlan 1
 ip address 192.168.10.4 255.255.255.0
 no shutdown
exit
snmp-server community R1 ro
snmp-server community R1rw rw
end
copy running-config startup-config
```
R1:
```
enable
configure terminal
interface g0/0
 ip address 200.100.10.1 255.255.255.252
 no shutdown
interface g0/1
 ip address 192.168.10.1 255.255.255.0
 no shutdown
exit
snmp-server community R1 ro
snmp-server community R1rw rw
end
copy running-config startup-config
```
Router0:
```
enable
configure terminal
interface g0/0
 ip address 200.100.10.2 255.255.255.252
 no shutdown
exit
ip route 192.168.10.0 255.255.255.0 200.100.10.1
snmp-server community R1 ro
snmp-server community R1rw rw
end
copy running-config startup-config
```
## Community Strings
- R1: read-only access.
- R1rw: read and write access.

## Results
SNMP access from PC1 works on all three devices.
