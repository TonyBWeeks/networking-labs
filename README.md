![Tony Weeks — Network Engineering Labs](assets/portfolio-banner.jpg)

[IT Equipment Coordinator Labs](https://github.com/TonyBWeeks/it-equipment-coordinator-labs) · [Tony Weeks](https://github.com/TonyBWeeks)

# Networking Labs

I document my hands-on Cisco Packet Tracer routing, switching, TCP/IP, subnetting, and troubleshooting exercises here. Each lab has its own folder so project files, screenshots, and technical notes stay together.

## Lab Portfolio

| Lab | Topic | Documentation |
|---|---|---|
| 001 | Router-on-a-Stick / Inter-VLAN Routing | [Lab 001](lab-001-router-on-a-stick/README.md) |
| 002 | Static Routing Between Two LANs | [Lab 002](lab-002-static-routing/README.md) |
| 003 | OSPF Dynamic Routing Across Three Routers | [Lab 003](lab-003-ospf/README.md) |
| 004 | Centralized DHCP and DHCP Relay | [Lab 004](lab-004-dhcp-relay/README.md) |
| 005 | Single-Area OSPF, Troubleshooting, and Failover | [Lab 005](lab-005-ospf-single-area/README.md) |
| 006 | Layer 3 Switching and Inter-VLAN Routing | [Lab 006](lab-006-layer3-switching-intervlan-routing/README.md) |
| 007 | VLAN Trunking with 802.1Q | [Lab 007](lab-007-vlan-trunking-8021q/README.md) |
| 008 | Extended ACL Network Security | [Lab 008](lab-008-extended-acl-network-security/README.md) |
| 009 | IPv4 Subnetting and VLSM | [Lab 009](lab-009-vlsm/README.md) |
| 010 | Spanning Tree Protocol and Layer 2 Failover | [Lab 010](lab-010-stp/README.md) |
| 011 | EtherChannel with LACP and Link Failover | [Lab 011](lab-011-etherchannel/README.md) |
| 012 | Inter-VLAN Routing and DHCP | [Lab 012](lab-012-inter-vlan-routing-dhcp/README.md) |
| 013 | Standard IPv4 ACLs | [Lab 013](lab-013-standard-ipv4-acl/README.md) |
| 014 | Extended IPv4 ACLs | [Lab 014](lab-014-extended-ipv4-acl/README.md) |
| 015 | NAT Overload and Port Address Translation | [Lab 015](lab-015-nat-pat/README.md) |

## IT Equipment Coordinator Portfolio

| Lab | Topic | Documentation |
|---|---|---|
| IT 001 | Equipment Inventory and Deployment | [IT Lab 001](it-lab-001-asset-inventory/README.md) |

## Networking lab results

### Lab 003 result

I configured three routers to exchange routes using OSPF area 0. I verified FULL OSPF neighbors, learned remote networks, successful ping tests between PC0 and PC1 in both directions, and a four-hop traceroute. During troubleshooting, I corrected endpoint IP settings and a default gateway mistakenly entered in the DNS server field.

### Lab 005 result

I configured a redundant three-router OSPF Area 0 topology. I diagnosed incorrect cabling, swapped PC addressing, and an incorrect OSPF wildcard mask. After verifying full neighbor adjacencies and end-to-end connectivity, I shut down the direct R0–R2 interface, verified an alternative route through R1, then restored the interface and verified the lower-cost route returned.

### Lab 006 result

I configured a Cisco 3560 multilayer switch with three SVIs and directly connected routes for VLANs 10, 20, and 30. I tested inter-VLAN communication, diagnosed an incorrect PC IPv4 address and a misassigned access port on the Servers switch, and saved the configurations on all four switches.

### Lab 008 result

I built a three-VLAN network with router-on-a-stick routing and inbound extended ACL filtering for Employee VLAN traffic. I verified employee HTTP access to the server while employee pings to the server and Administration network were blocked. I also troubleshot an administratively shut router interface that initially prevented trunk operation.

### Lab 015 result

I verified that three PCs shared one outside address while accessing the same web server. The [PAT translation table](lab-015-nat-pat/README.md#what-the-router-recorded) shows how R1 kept the three connections separate.

### Repository organization

Each lab's documentation is maintained in its numbered folder. Historical files and the original root-level READMEs from earlier work have been preserved to avoid accidental loss while I consolidate project files and screenshots into their corresponding folders.

These labs use simulated networks in Cisco Packet Tracer and simulated IT equipment records, not production infrastructure.
