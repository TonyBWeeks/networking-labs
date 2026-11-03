# Lab 006 — Layer 3 Switching and Inter-VLAN Routing

## Objective
I built a three-VLAN enterprise-style network in Cisco Packet Tracer using a Cisco 3560 multilayer core switch, three Cisco 2960 access switches, and three PCs. I configured switched virtual interfaces (SVIs) as default gateways, enabled IPv4 routing, and verified connectivity between the networks.

## Topology and addressing
| Segment | VLAN | Network | Core SVI / default gateway | Host |
|---|---:|---|---|---|
| Management | 10 | 192.168.10.0/24 | 192.168.10.1 | 192.168.10.10 |
| Servers | 20 | 192.168.20.0/24 | 192.168.20.1 | 192.168.20.10 |
| Users | 30 | 192.168.30.0/24 | 192.168.30.1 | 192.168.30.10 |

Core/access links:
- CORE-SW1 Gi0/1 ↔ SW1 Gi0/1 — VLAN 10.
- CORE-SW1 Fa0/1 ↔ SW2 Gi0/1 — VLAN 20.
- CORE-SW1 Fa0/2 ↔ SW3 Gi0/1 — VLAN 30.
- Management PC ↔ SW1 Fa0/1; Servers PC ↔ SW2 **Fa0/2**; Users PC ↔ SW3.

These uplinks are configured as **access links**, not 802.1Q trunks. Trunking is planned for the next lab.

## Configuration highlights
On CORE-SW1 I created VLANs 10, 20, and 30, assigned each uplink to the correct VLAN, and configured these SVIs:
```cisco
interface vlan 10
 description MANAGEMENT_GATEWAY
 ip address 192.168.10.1 255.255.255.0
 no shutdown
!
interface vlan 20
 description SERVER_GATEWAY
 ip address 192.168.20.1 255.255.255.0
 no shutdown
!
interface vlan 30
 description USER_GATEWAY
 ip address 192.168.30.1 255.255.255.0
 no shutdown
!
ip routing
```
Each access switch was configured with the appropriate access VLAN on the uplink and attached PC port.

## Verification
- `show vlan brief`: VLAN 10 on CORE-SW1 Gi0/1, VLAN 20 on Fa0/1, VLAN 30 on Fa0/2.
- `show cdp neighbors`: verified each physical uplink and corrected an earlier incorrect port assumption.
- `show ip interface brief`: SVI interfaces operational (`up/up`).
- `show ip route`: all three VLAN subnets shown as directly connected (`C`) routes.
- Successful pings: Management → VLAN 10 gateway; Management → Servers; Management → Users; Servers → Users.
- Saved `running-config` to `startup-config` on all four switches.

## Troubleshooting notes
**Issue 1 — Management couldn't ping its gateway.** I verified physical ports, VLAN membership, STP forwarding, MAC learning, and ARP using Packet Tracer Simulation Mode. The fault was an incorrect digit in the Management PC's IPv4 address: `19.168.10.10` instead of `192.168.10.10`. I corrected the address and verified four successful replies to `192.168.10.1`.

**Issue 2 — VLAN 20 unreachable.** The Servers PC was physically connected to SW2 Fa0/2, while VLAN 20 had been assigned to Fa0/1. I identified this through `show interfaces status`, reassigned the access VLAN to Fa0/2, and verified successful connectivity.

**Lesson learned:** Validate endpoint addressing octet by octet and confirm actual connected switch ports before changing higher-layer configurations.

## Skills practiced
VLAN segmentation, Cisco IOS CLI, SVI/default gateway setup, Layer 3 switching, directly connected routing, CDP, STP, ARP, MAC address learning, systematic fault isolation, and configuration persistence.

## Artifacts
- [Cisco Packet Tracer project](lab-006-layer3-switching-intervlan-routing.pkt) — saved working topology and device configurations.
- [Topology](screenshots/topology.png)
- [Routing table](screenshots/routing-table.png)
- [Management gateway ping](screenshots/management-gateway-ping.png)
- [Servers-to-Users ping](screenshots/servers-to-users-ping.png)

### Visual verification

![Lab 006 topology](screenshots/topology.png)

![Inter-VLAN routing table](screenshots/routing-table.png)

![Gateway ping](screenshots/management-gateway-ping.png)

![Inter-VLAN ping](screenshots/servers-to-users-ping.png)

*All infrastructure in this project is simulated in Cisco Packet Tracer.*
