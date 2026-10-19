# Lab 001 — Router-on-a-Stick Inter-VLAN Routing

**Platform:** Cisco Packet Tracer  
**Repository:** `TonyBWeeks/networking-labs`  
**Lab file:** [`week1_lab1_routeronastick.pkt`](../week1_lab1_routeronastick.pkt)  
**Status:** Verified — PC0 successfully pinged PC1 (4/4 replies)

## Objective

Configure two VLANs on a Cisco Layer 2 switch and enable communication between them using a single router physical interface and IEEE 802.1Q-tagged subinterfaces (*router-on-a-stick*). Verify the network with Cisco IOS commands and an end-to-end ping test.

## Topology

![Network topology](../network-topology.png)


```text
 PC0 (VLAN 10) ── Fa0/1 ┐
                        │
                    Switch0 (Cisco 2960-24TT)
                        │ Fa0/3 — 802.1Q trunk
 PC1 (VLAN 20) ── Fa0/2 ┘
                        │
                   Router0 (Cisco 2911)
                        Gi0/0
                   ┌─────┴─────┐
                 Gi0/0.10   Gi0/0.20
                  VLAN 10     VLAN 20
```

> The diagram is schematic. See the accompanying Packet Tracer file and topology screenshot for the physical layout.

### Equipment

| Device | Model | Role |
|---|---|---|
| Router0 | Cisco 2911 | Inter-VLAN routing |
| Switch0 | Cisco 2960-24TT | VLAN access ports and 802.1Q trunk |
| PC0 | Packet Tracer PC | Host in VLAN 10 |
| PC1 | Packet Tracer PC | Host in VLAN 20 |

## VLANs and IP Addressing

| Device / Interface | VLAN | IPv4 Address | Subnet Mask | Default Gateway |
|---|---:|---|---|---|
| PC0 / FastEthernet0 | 10 (`users`) | `192.168.10.10` | `255.255.255.0` | `192.168.10.1` |
| PC1 / FastEthernet0 | 20 (`servers`) | `192.168.20.10` | `255.255.255.0` | `192.168.20.1` |
| Router0 / Gi0/0.10 | 10 | `192.168.10.1` | `255.255.255.0` | N/A |
| Router0 / Gi0/0.20 | 20 | `192.168.20.1` | `255.255.255.0` | N/A |

**Switch port assignments (verified):** `Fa0/1` → VLAN 10; `Fa0/2` → VLAN 20; `Fa0/3` → 802.1Q trunk to Router0. The trunk's native VLAN is VLAN 1.

## Router Configuration (verified)

The following interface settings were captured from `show running-config` on Router0:

```cisco
interface GigabitEthernet0/0
 no ip address
 duplex auto
 speed auto
!
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
!
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
```

`show ip interface brief` confirmed that `Gi0/0`, `Gi0/0.10`, and `Gi0/0.20` were **up/up**. Subinterfaces use VLAN tags to distinguish traffic entering and leaving the same physical router interface.

## Switch Verification (verified)

`show vlan brief` confirmed:

- VLAN **10**, named `users`, active on **Fa0/1**.
- VLAN **20**, named `servers`, active on **Fa0/2**.

`show interfaces trunk` confirmed:

- **Fa0/3** was **trunking** with **802.1Q** encapsulation.
- Native VLAN: **1**.
- VLANs **1, 10, 20** were active and in spanning-tree forwarding state on the trunk.

## Routing Table Verification (verified)

`show ip route` on Router0 showed these connected networks:

```text
C 192.168.10.0/24 is directly connected, GigabitEthernet0/0.10
L 192.168.10.1/32 is directly connected, GigabitEthernet0/0.10
C 192.168.20.0/24 is directly connected, GigabitEthernet0/0.20
L 192.168.20.1/32 is directly connected, GigabitEthernet0/0.20
```

`C` indicates a **connected subnet**, and `L` indicates a **local host route** for the router's interface address. No static route is needed between these two directly connected networks.

## End-to-End Connectivity Test (verified)

From **PC0** (`192.168.10.10`):

```text
C:\>ping 192.168.20.10

Reply from 192.168.20.10: bytes=32 time=2ms TTL=128
Reply from 192.168.20.10: bytes=32 time=3ms TTL=128
Reply from 192.168.20.10: bytes=32 time=3ms TTL=128
Reply from 192.168.20.10: bytes=32 time=5ms TTL=128

Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

**Result:** Successful communication from VLAN 10 to VLAN 20. A separate PC1-initiated ping was not captured in this documentation.

## Troubleshooting Experience

**Problem I encountered:** I had a cabling issue affecting connectivity along the path between PC0 and the router through Switch0.

**How I resolved it:** I corrected the cabling issue, checked the configuration, and confirmed inter-VLAN communication with a successful PC0-to-PC1 ping.

**What I learned:** I should check physical connections and interface status (OSI Layer 1) before moving to VLAN assignments, trunking, IP addressing, and Layer 3 routing. I did not preserve the exact original cable error, so I cannot identify a specific cable type or port mismatch from the evidence.

## How Router-on-a-Stick Works

PC0 and PC1 reside in **different VLANs and different IP subnets**. The Layer 2 switch separates their broadcast domains. When PC0 needs to reach PC1, it sends the packet to its default gateway (`192.168.10.1`). The switch forwards the frame on the VLAN 10 trunk to the router. Router0 routes it from subinterface `Gi0/0.10` to `Gi0/0.20`, then sends it back across the trunk tagged for VLAN 20. The switch delivers the frame to PC1 on VLAN 20.

If the switch-to-router cable is disconnected, the two PCs remain connected to the switch but **cannot communicate across VLANs** in this topology because the inter-VLAN routing path is unavailable.

## Skills Practiced

- Creating and validating VLAN segmentation
- Configuring 802.1Q router subinterfaces
- Verifying trunk operation and access-port VLAN membership
- Assigning IPv4 addresses, subnet masks, and default gateways
- Reading Cisco IOS interface and routing-table output
- Testing inter-VLAN reachability with ICMP
- Troubleshooting network connectivity starting with physical links

## Verification Commands Used

```text
Router0: show ip interface brief
Router0: show running-config
Router0: show ip route
Switch0: show vlan brief
Switch0: show interfaces trunk
PC0/PC1: ipconfig
PC0: ping 192.168.20.10
```

---

**Lab notes:** This project records a simulated Cisco Packet Tracer environment. The configurations and output described above were verified through screenshots from the completed lab. No production network or actual organizational infrastructure was involved.
