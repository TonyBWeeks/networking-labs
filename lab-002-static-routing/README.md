# Lab 002 — Static Routing Between Two LANs

**Platform:** Cisco Packet Tracer  
**Devices:** Two Cisco 2911 routers, two Cisco 2960-24TT switches, and two PCs  
**Status:** Verified bidirectional end-to-end ICMP connectivity (4/4 packets received in each direction)  
**Project file:** [week1_lab2_staticrouting.pkt](../week1_lab2_staticrouting.pkt) (uploaded to this repository)

## Objective

Connect two distinct IPv4 LANs over a point-to-point routed link, configure reciprocal IPv4 static routes on both routers, and verify traffic can traverse the routed topology in both directions. Use Cisco IOS interface and route displays plus PC `ipconfig` and `ping` to demonstrate the result.

## Topology

![Lab 002 Packet Tracer topology](../lab002_topology.png)


```text
PC0 --- Switch0 --- Router0 ===== Router1 --- Switch1 --- PC1
 |                    |              |                    |
192.168.10.10     Gi0/0: .10.1   Gi0/0: 10.0.0.2     192.168.20.10
GW 192.168.10.1   Gi0/1: 10.0.0.1 Gi0/1: .20.1       GW 192.168.20.1

LAN 1: 192.168.10.0/24 | Router link: 10.0.0.0/30 | LAN 2: 192.168.20.0/24
```

The original topology screenshot supplied during the exercise shows all visible links with green status indicators. The diagram above is schematic; it does not assert switch port numbers.

## Addressing

| Device | Interface | IPv4 address | Subnet mask | Default gateway |
|---|---|---|---|---|
| PC0 | FastEthernet0 | `192.168.10.10` | `255.255.255.0` | `192.168.10.1` |
| Router0 | GigabitEthernet0/0 | `192.168.10.1` | `255.255.255.0` (from route table) | N/A |
| Router0 | GigabitEthernet0/1 | `10.0.0.1` | `255.255.255.252` (from route table) | N/A |
| Router1 | GigabitEthernet0/0 | `10.0.0.2` | `255.255.255.252` (from route table) | N/A |
| Router1 | GigabitEthernet0/1 | `192.168.20.1` | `255.255.255.0` (from route table) | N/A |
| PC1 | FastEthernet0 | `192.168.20.10` | `255.255.255.0` | `192.168.20.1` |

Router interface addresses and up/up states were captured with `show ip interface brief`. Interface subnet masks are consistent with the subnet lengths displayed by `show ip route`. Gi0/2 and VLAN1 were unassigned and administratively down on both routers.

## Router0 — routing evidence

![Router0 interfaces and routing table](../lab002_router0_interfaces_routes.png)


```text
GigabitEthernet0/0  192.168.10.1  up  up
GigabitEthernet0/1  10.0.0.1      up  up

C 10.0.0.0/30       is directly connected, GigabitEthernet0/1
L 10.0.0.1/32       is directly connected, GigabitEthernet0/1
C 192.168.10.0/24   is directly connected, GigabitEthernet0/0
L 192.168.10.1/32   is directly connected, GigabitEthernet0/0
S 192.168.20.0/24   [1/0] via 10.0.0.2
```

The **S** route sends traffic for LAN 2 to Router1 (`10.0.0.2`).

## Router1 — routing evidence

![Router1 interfaces and routing table](../lab002_router1_interfaces_routes.png)


```text
GigabitEthernet0/0  10.0.0.2      up  up
GigabitEthernet0/1  192.168.20.1  up  up

C 10.0.0.0/30       is directly connected, GigabitEthernet0/0
L 10.0.0.2/32       is directly connected, GigabitEthernet0/0
S 192.168.10.0/24   [1/0] via 10.0.0.1
C 192.168.20.0/24   is directly connected, GigabitEthernet0/1
L 192.168.20.1/32   is directly connected, GigabitEthernet0/1
```

The **S** route sends traffic for LAN 1 back to Router0 (`10.0.0.1`). Both routing tables stated that no gateway of last resort was set; that is acceptable for this lab because each remote LAN has a specific static route.

### Reproducing the routes

The following commands **express the static route entries verified in the routing tables**. The original configuration-entry session was not captured, so these are not presented as a verbatim CLI transcript.

```cisco
! Router0
ip route 192.168.20.0 255.255.255.0 10.0.0.2

! Router1
ip route 192.168.10.0 255.255.255.0 10.0.0.1
```

## End-to-end verification

**PC0 address and gateway:**

![PC0 ipconfig output](../lab002_pc0_ipconfig.png)

**PC0 to PC1:**

![PC0 successful ping to PC1](../lab002_pc0_ping.png)

**PC1 address, gateway and reverse ping:**

![PC1 ipconfig and ping to PC0](../lab002_pc1_ipconfig_ping.png)


| Source | Destination | ICMP packets | Result |
|---|---|---|---|
| PC0 `192.168.10.10` | PC1 `192.168.20.10` | 4 sent / 4 received | **Pass — 0% loss** |
| PC1 `192.168.20.10` | PC0 `192.168.10.10` | 4 sent / 4 received | **Pass — 0% loss** |

Both ping captures returned four replies, each with `TTL=126` and reported response times below 1 ms in the simulation. The TTL is consistent with two router hops when the responding host starts with a TTL of 128; this is contextual interpretation, not an independent traceroute.

## Troubleshooting experience

During this exercise, I encountered a connectivity failure between the two networks. As I worked through the problem, I returned to Router0's IP addressing, identified an incorrect router address, and corrected it. I then verified the final interface addresses and static routes, and confirmed successful connectivity with ping tests in both directions.

**What I did not capture:** I did not save the original incorrect address, the failed-ping output, or the exact correction command. I have therefore documented the fault and the verified result without guessing at those missing details.

### Lessons learned

- I learned that an active physical link does not guarantee end-to-end IP connectivity.
- I used `show ip interface brief` and `show ip route` to review interface addressing and routing information.
- I confirmed that static routing between LANs requires a forward route and a return path.
- I verified the PCs' IP settings and tested connectivity from both endpoints.
- In future labs, I will capture the initial failed state to document my troubleshooting process more precisely.

## Verification commands

```text
Router0 / Router1: show ip interface brief
Router0 / Router1: show ip route
PC0 / PC1:       ipconfig
PC0:             ping 192.168.20.10
PC1:             ping 192.168.10.10
```

---

**Scope:** Cisco Packet Tracer simulation. The above interface, routing, PC configuration, and ping results come from screenshots supplied during the completed exercise; no physical or production deployment is claimed.
