# Networking Labs

I document my hands-on Cisco Packet Tracer routing, switching, TCP/IP, subnetting, and troubleshooting exercises here. Each lab has its own folder so project files, screenshots, and technical notes stay together.

## Lab Portfolio

| Lab | Topic | Documentation |
|---|---|---|
| 001 | Router-on-a-Stick / Inter-VLAN Routing | [Lab 001](lab-001-router-on-a-stick/README.md) |
| 002 | Static Routing Between Two LANs | [Lab 002](lab-002-static-routing/README.md) |
| 003 | OSPF Dynamic Routing Across Three Routers | [Lab 003](lab-003-ospf/README.md) |

### Lab 003 result

I configured three routers to exchange routes using OSPF area 0. I verified FULL OSPF neighbors, learned remote networks, successful ping tests between PC0 and PC1 in both directions, and a four-hop traceroute. During troubleshooting, I corrected endpoint IP settings and a default gateway mistakenly entered in the DNS server field.

### Repository organization

Each lab's documentation is maintained in its numbered folder. Historical files and the original root-level READMEs from earlier work have been preserved to avoid accidental loss while I consolidate project files and screenshots into their corresponding folders.

These labs use simulated networks in Cisco Packet Tracer, not production infrastructure.
| 004 | Centralized DHCP and DHCP Relay | [Lab 004](lab-004-dhcp-relay/README.md) |
