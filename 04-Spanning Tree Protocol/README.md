# Lab 04 – Spanning Tree Protocol (STP)

## Objective
Observe how STP elects a root bridge and blocks ports to prevent loops.

## Topology
6 switches (2960-24TT) connected with crossover cables. Switch5 was added last, linked to Switch0 and Switch1.

| Switch | MAC address | Port roles |
|---|---|---|
| Switch0 | 0003.E406.1543 | Fa0/4 Root; Fa0/1, Fa0/2, Fa0/3 Designated |
| Switch1 | 00E0.B0AE.52D3 | Fa0/3 Root; Fa0/1, Fa0/2 Designated |
| Switch2 | 000C.85B3.6998 | Fa0/2 Root; Fa0/1 Alternate (blocked) |
| Switch3 | 0001.C9DB.627E | Fa0/1 Root; Fa0/2 Designated; Fa0/3 Alternate (blocked) |
| Switch4 | 00E0.F991.ACB0 | Fa0/1 Root; Fa0/2 Alternate (blocked) |
| Switch5 | 0001.C930.C022 | Root bridge; Fa0/1, Fa0/2 Designated |

## Commands
```
enable
show version
show spanning-tree
```
## Root Election
All switches have the same priority (32769), so the lowest MAC address wins. Switch5 has the lowest MAC, so it is the root bridge. Without Switch5, the root would be Switch3.

## Forcing a Root Bridge
```
configure terminal
spanning-tree vlan 1 priority 4096
end
show spanning-tree
```
The priority must be a multiple of 4096. The lowest value wins.
