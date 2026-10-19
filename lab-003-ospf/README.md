# Lab 003 — OSPF Dynamic Routing Across Three Routers

**Platform:** Cisco Packet Tracer  
**Devices:** Three Cisco 2911 routers, two Cisco 2960-24TT switches, two PCs  
**Result:** Verified OSPF adjacency, dynamically learned remote routes, bidirectional ICMP connectivity, and complete traceroute.  
**Date:** October 19, 2026

## Objective

I built a three-router network linking two separate LANs and configured OSPF area 0 so the routers could learn remote networks without manually configured static routes. I then verified neighbor adjacencies, routing tables, host configuration, end-to-end pings, and the traffic path.

## Topology

```text
PC0 -- Switch0 -- Router0 -- Router1 -- Router2 -- Switch1 -- PC1
                10.0.0.0/24       10.0.1.0/24
 LAN 192.168.10.0/24                          LAN 192.168.20.0/24
```

My completed topology screenshot showed all links green. I saved the working [Packet Tracer project](lab-003-ospf.pkt).

![Completed Lab 003 topology](lab003_topology.png)

### Verification screenshots

- [Router0 OSPF settings](lab003_router0_ospf.png)
- [Router1 OSPF settings](lab003_router1_ospf.png)
- [Router1 OSPF adjacency](lab003_router1_neighbor.png)
- [Router2 routing table and OSPF neighbor](lab003_router2_routes.png)
- [Router0 learned routes](lab003_router0_routes.png)
- [PC0 IP configuration](lab003_pc0_ipconfig.png)
- [PC1 IP configuration](lab003_pc1_ipconfig.png)
- [PC0 to PC1 successful ping](lab003_pc0_to_pc1_ping.png)
- [Traceroute from PC0 to PC1](lab003_traceroute.png)

## Addressing

| Device | Interface | IPv4 address | Mask / gateway |
|---|---|---|---|
| PC0 | FastEthernet0 | `192.168.10.10` | `/24`, GW `192.168.10.1` |
| Router0 | GigabitEthernet0/0 | `192.168.10.1` | `/24` |
| Router0 | GigabitEthernet0/1 | `10.0.0.1` | `/24` |
| Router1 | GigabitEthernet0/0 | `10.0.0.2` | `/24` |
| Router1 | GigabitEthernet0/1 | `10.0.1.1` | `/24` |
| Router2 | GigabitEthernet0/0 | `10.0.1.2` | `/24` |
| Router2 | GigabitEthernet0/1 | `192.168.20.1` | `/24` |
| PC1 | FastEthernet0 | `192.168.20.10` | `/24`, GW `192.168.20.1` |

## OSPF configuration

I enabled OSPF process 1 on each router and used wildcard masks to select its connected networks for area 0.

**Router0**
```cisco
router ospf 1
 network 192.168.10.0 0.0.0.255 area 0
 network 10.0.0.0 0.0.0.255 area 0
```

**Router1**
```cisco
router ospf 1
 network 10.0.0.0 0.0.0.255 area 0
 network 10.0.1.0 0.0.0.255 area 0
```

**Router2**
```cisco
router ospf 1
 network 10.0.1.0 0.0.0.255 area 0
 network 192.168.20.0 0.0.0.255 area 0
```

These statements document the configuration entered during the exercise. I verified the advertised network statements using `show ip protocols`.

## Routing verification

On Router1, `show ip ospf neighbor` showed Router0, Router ID `192.168.10.1`, at address `10.0.0.1`, in `FULL/DR` state.

On Router2, the neighbor command showed Router1, Router ID `10.0.1.1`, at address `10.0.1.1`, in `FULL/DR` state.

On Router2, `show ip route` included these OSPF-learned entries:

```text
O 10.0.0.0/24       [110/2] via 10.0.1.1, GigabitEthernet0/0
O 192.168.10.0/24   [110/3] via 10.0.1.1, GigabitEthernet0/0
```

On Router0, `show ip route` confirmed the reverse path:

```text
O 192.168.20.0/24   [110/3] via 10.0.0.2, GigabitEthernet0/1
```

The `O` code identifies OSPF-learned routes; `C` denotes directly connected networks.

## Troubleshooting

I initially encountered an invalid-input error when I entered an interface command at the `Router#` prompt. I corrected my command mode with `configure terminal` before continuing.

During connectivity testing, I found that the PCs initially had incorrect IP settings. I corrected those values, but the cross-network pings still failed. I checked local gateway connectivity and inspected `ipconfig` on both PCs. I ultimately discovered that I had entered PC0's intended default gateway into the DNS server field instead of the default gateway field. I corrected PC0's default gateway to `192.168.10.1`, verified PC1's gateway as `192.168.20.1`, and repeated the tests.

This taught me that a working routing protocol does not compensate for incorrect host addressing. DNS and default gateways have different functions: DNS resolves names, while the gateway forwards packets to remote subnets.

## End-to-end verification

| Test | Observed result |
|---|---|
| PC0 `ping 192.168.20.10` | 4 sent, 4 received, 0% loss |
| PC1 `ping 192.168.10.10` | 4 sent, 4 received, 0% loss |
| PC0 `tracert 192.168.20.10` | Destination reached in four hops |

The traceroute from PC0 showed:

```text
1  192.168.10.1     Router0
2  10.0.0.2         Router1
3  10.0.1.2         Router2
4  192.168.20.10   PC1
```

## Commands practiced

```text
enable
configure terminal
interface gigabitEthernet 0/0
ip address <address> <mask>
no shutdown
router ospf 1
network <network> <wildcard> area 0
show ip interface brief
show ip protocols
show ip ospf neighbor
show ip route
ping <destination>
ipconfig
tracert <destination>
```

## Lessons learned

- I learned the difference between an interface IP address and an OSPF router ID.
- I used OSPF wildcard masks to select interfaces participating in area 0.
- I verified `FULL` OSPF neighbor adjacencies and dynamically learned routes.
- I isolated a host configuration issue rather than assuming the routing protocol had failed.
- I confirmed connectivity in both directions and traced the complete route.

---

**Scope:** Cisco Packet Tracer simulation. All reported outcomes are supported by the CLI screenshots captured during my lab; this is not a production network.
