# Lab 007 — VLAN Trunking and IEEE 802.1Q

## Overview
In this Cisco Packet Tracer lab, I built a two-switch network with two VLANs, configured a static 802.1Q trunk, tested VLAN isolation, inspected tagged traffic in Simulation Mode, and diagnosed two connectivity problems.

![Completed lab topology](screenshots/lab-007-topology.png)

## Topology and addressing

| Device | Switch port | VLAN | IPv4 address |
| --- | --- | --- | --- |
| PC1 | SW1 Fa0/1 | 10 (SERVERS) | 192.168.10.10/24 |
| PC2 | SW1 Fa0/2 | 20 (WORKSTATIONS) | 192.168.20.10/24 |
| PC3 | SW2 Fa0/1 | 10 (SERVERS) | 192.168.10.20/24 |
| PC4 | SW2 Fa0/2 | 20 (WORKSTATIONS) | 192.168.20.20/24 |

SW1 Gi0/1 connects to SW2 Gi0/1. No router or default gateway was configured because the exercise tests switching *within* VLANs and isolation *between* VLANs.

## My configuration

On **both Cisco 2960 switches**, I created VLANs 10 and 20:

```cisco
enable
configure terminal
vlan 10
 name SERVERS
exit
vlan 20
 name WORKSTATIONS
exit
interface fastEthernet 0/1
 switchport mode access
 switchport access vlan 10
exit
interface fastEthernet 0/2
 switchport mode access
 switchport access vlan 20
exit
interface gigabitEthernet 0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
end
```

I verified the VLAN assignments with `show vlan brief` and the trunk with `show interfaces trunk`. Both switches reported Gi0/1 operating as an **802.1Q trunk** with VLANs **10 and 20 allowed and forwarding**. The trunk used the default native VLAN 1 in this educational lab.

## Connectivity tests

| Test | Expected | Observed |
| --- | --- | --- |
| PC1 → PC3 (VLAN 10) | Reachable | 4/4 ICMP replies, 0% loss |
| PC2 → PC4 (VLAN 20) | Reachable | 4/4 ICMP replies, 0% loss after correction |
| PC1 → PC2 (VLAN 10 → VLAN 20) | Unreachable without routing | 4/4 timeouts |

I confirmed that devices on different switches could communicate when they were in the **same VLAN and IP subnet**, while traffic between VLANs remained isolated without Layer 3 routing.

## Inspecting 802.1Q in Simulation Mode

In Packet Tracer's Simulation Mode, I filtered for ARP and ICMP. An **outbound PDU at SW1** displayed an **Ethernet 802.1Q** header, including TPID and TCI fields, on the trunk-facing path. At PC3's access-facing interface, the Ethernet frame was untagged. The captured broadcast was an ARP request from PC1 for its own IPv4 address; it demonstrated tagged broadcast forwarding but was **not** an ARP lookup for PC3.

## Troubleshooting I performed

### 1. Incorrect PC IP address

My first PC2-to-PC4 test failed. I checked the switch-port status, VLAN assignments, trunk settings, and host IP configurations instead of rebuilding the working switch configuration. I located an incorrect IP address on **PC2**, corrected it to **192.168.20.10/24**, and verified a successful ping to **192.168.20.20**.

### 2. VLAN removed from the trunk allowed list

I deliberately changed SW1's Gi0/1 trunk to allow only VLAN 10:

```cisco
interface gigabitEthernet 0/1
 switchport trunk allowed vlan 10
```

The VLAN 10 ping still succeeded (**4/4**), but the VLAN 20 ping failed (**4/4 timeouts**). `show interfaces trunk` showed only VLAN 10 allowed. VLAN 20 still existed on both switches, but SW1 was no longer permitted to forward it across the trunk.

I restored the configuration:

```cisco
interface gigabitEthernet 0/1
 switchport trunk allowed vlan 10,20
```

I verified the restored allowed list and obtained **4/4 successful replies** from PC2 to PC4.

## Key takeaways
- An **access port** ordinarily carries traffic for one VLAN without 802.1Q tags on the host-facing link.
- An **802.1Q trunk** carries traffic for multiple VLANs over the same physical link.
- VLANs must both **exist** and be **allowed across the trunk** for end-to-end switched connectivity.
- Layer 2 switching within one VLAN does not require a router; communication between VLANs requires Layer 3 routing.
- My troubleshooting order was: physical/link status → VLAN membership → trunk allowance → host addressing → ping verification.

## Project files
- [Packet Tracer project](lab-007-vlan-trunking-8021q.pkt)
- [Topology screenshot](screenshots/lab-007-topology.png)

*Lab completed using Cisco Packet Tracer. This is a learning topology, not a hardened production switch configuration.*
