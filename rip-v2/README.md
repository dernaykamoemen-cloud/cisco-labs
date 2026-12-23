# Lab 05 – Dynamic Routing with RIP v2

## Objective
Configure RIP version 2 so that three networks behind three routers can communicate.

## Topology
3 routers (1841: R1, R2, R3), 3 switches (2960) and 3 PCs.

| Device | Interface | IP address | Default gateway |
|---|---|---|---|
| R1 | Fa0/0 | 172.16.3.1 | - |
| R1 | S0/0/0 | 172.16.2.1 | - |
| R2 | Fa0/0 | 172.16.1.1 | - |
| R2 | S0/0/0 | 172.16.2.2 | - |
| R2 | S0/0/1 | 192.168.1.2 | - |
| R3 | Fa0/0 | 192.168.2.1 | - |
| R3 | S0/0/1 | 192.168.1.1 | - |
| PC0 | NIC | 172.16.3.10 | 172.16.3.1 |
| PC1 | NIC | 172.16.1.10 | 172.16.1.1 |
| PC2 | NIC | 192.168.2.10 | 192.168.2.1 |

Subnet mask: 255.255.255.0 (/24)

## Interface Configuration

R1:
```
enable
configure terminal
hostname R1
interface fa0/0
 ip address 172.16.3.1 255.255.255.0
 no shutdown
interface s0/0/0
 ip address 172.16.2.1 255.255.255.0
 clock rate 64000
 no shutdown
end
```
R2:
```
enable
configure terminal
hostname R2
interface fa0/0
 ip address 172.16.1.1 255.255.255.0
 no shutdown
interface s0/0/0
 ip address 172.16.2.2 255.255.255.0
 no shutdown
interface s0/0/1
 ip address 192.168.1.2 255.255.255.0
 no shutdown
end
```
R3:
```
enable
configure terminal
hostname R3
interface fa0/0
 ip address 192.168.2.1 255.255.255.0
 no shutdown
interface s0/0/1
 ip address 192.168.1.1 255.255.255.0
 clock rate 64000
 no shutdown
end
```
## RIP v2 Configuration

R1:
```
configure terminal
router rip
 version 2
 network 172.16.0.0
end
copy running-config startup-config
```
R2:
```
configure terminal
router rip
 version 2
 network 172.16.0.0
 network 192.168.1.0
end
copy running-config startup-config
```
R3:
```
configure terminal
router rip
 version 2
 network 192.168.1.0
 network 192.168.2.0
end
copy running-config startup-config
```
## Verification
```
show ip interface brief
show ip route
```
## Results
- R1 learns 3 routes through RIP.
- R2 learns 2 routes through RIP.
- R3 learns 172.16.0.0/16 as one summarized route (auto-summary).
- All PCs can ping each other.
