# Lab 06 – Dynamic Routing with OSPF

## Objective
Configure single-area OSPF so that two LANs behind two routers can communicate.

## Topology
2 routers (2911), 2 switches (2960) and 4 PCs. Router0 G0/1 is connected to Router1 G0/1.

| Device | Interface | IP address | Default gateway |
|---|---|---|---|
| Router0 | G0/0 | 10.1.1.3 | - |
| Router0 | G0/1 | 10.4.4.1 | - |
| Router1 | G0/0 | 10.2.2.3 | - |
| Router1 | G0/1 | 10.4.4.2 | - |
| PC0 | NIC | 10.1.1.1 | 10.1.1.3 |
| PC1 | NIC | 10.1.1.2 | 10.1.1.3 |
| PC2 | NIC | 10.2.2.1 | 10.2.2.3 |
| PC3 | NIC | 10.2.2.2 | 10.2.2.3 |

Subnet mask: 255.255.255.0 (/24)

## Interface Configuration

Router0:
```
enable
configure terminal
interface g0/0
 ip address 10.1.1.3 255.255.255.0
 no shutdown
interface g0/1
 ip address 10.4.4.1 255.255.255.0
 no shutdown
end
```
Router1:
```
enable
configure terminal
interface g0/0
 ip address 10.2.2.3 255.255.255.0
 no shutdown
interface g0/1
 ip address 10.4.4.2 255.255.255.0
 no shutdown
end
```
## OSPF Configuration (both routers)
```
configure terminal
router ospf 1
 network 10.0.0.0 0.255.255.255 area 0
end
copy running-config startup-config
```
The wildcard mask 0.255.255.255 matches every address starting with 10.

## Verification
```
show ip ospf neighbor
show ip route
```
## Results
- The two routers form a neighbor relationship in the FULL state.
- Router0 learns 10.2.2.0/24 and Router1 learns 10.1.1.0/24 through OSPF.
- Ping succeeds between PCs in different networks.
