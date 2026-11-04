# Lab 005 — Single-Area OSPF, Troubleshooting, and Failover

**Platform:** Cisco Packet Tracer  
**Equipment:** Three Cisco 2911 routers, three Cisco 2960 switches, and three PCs  
**Routing:** OSPFv2 process 1, Area 0  
**Status:** Lab completed in simulation; OSPF failover and route restoration verified.

## Objective

I built a three-router triangular topology with a separate LAN behind each router. I configured single-area OSPF, checked learned routes and neighbor adjacencies, verified end-to-end PC connectivity, and deliberately shut down a router-to-router link to test whether traffic could use an alternate path. After restoring the interface, I verified that OSPF returned to its lower-cost direct route.

## Topology

```text
                  R1
                 /  \
                /    \
              R0------R2
              |        |
             SW0      SW1
              |        |
             PC0      PC1

R1 G0/0 ---- SW2 ---- PC2
```

![Completed Lab 005 topology](screenshots/lab-005-topology.png)

[Open Packet Tracer project](lab-005-ospf-single-area.pkt)

## Addressing plan

| Device | Interface | Address / mask | Connection |
|---|---|---|---|
| R0 | G0/0 | `192.168.10.1/24` | Switch0, PC0 LAN |
| R0 | G0/1 | `10.0.0.1/30` | R1 G0/1 |
| R0 | G0/2 | `10.0.0.9/30` | R2 G0/2 |
| R1 | G0/0 | `192.168.20.1/24` | Switch2, PC2 LAN |
| R1 | G0/1 | `10.0.0.2/30` | R0 G0/1 |
| R1 | G0/2 | `10.0.0.5/30` | R2 G0/1 |
| R2 | G0/0 | `192.168.30.1/24` | Switch1, PC1 LAN |
| R2 | G0/1 | `10.0.0.6/30` | R1 G0/2 |
| R2 | G0/2 | `10.0.0.10/30` | R0 G0/2 |
| PC0 | Ethernet | `192.168.10.10/24` | Gateway `192.168.10.1` |
| PC1 | Ethernet | `192.168.30.10/24` | Gateway `192.168.30.1` |
| PC2 | Ethernet | `192.168.20.10/24` | Gateway `192.168.20.1` |

I used /30 networks on the three router-to-router links and /24 networks on the LANs. The PC numbers reflect the physical positions I selected in Packet Tracer rather than consecutive router numbers.

## OSPF configuration

I configured OSPF process 1 with a unique router ID on each router. I advertised the three connected networks per router into Area 0. The LAN interfaces are passive: their networks are advertised without attempting OSPF neighbor discovery toward PCs.

**R0**
```cisco
router ospf 1
 router-id 1.1.1.1
 passive-interface GigabitEthernet0/0
 network 10.0.0.0 0.0.0.3 area 0
 network 10.0.0.8 0.0.0.3 area 0
 network 192.168.10.0 0.0.0.255 area 0
```

**R1**
```cisco
router ospf 1
 router-id 2.2.2.2
 passive-interface GigabitEthernet0/0
 network 10.0.0.0 0.0.0.3 area 0
 network 10.0.0.4 0.0.0.3 area 0
 network 192.168.20.0 0.0.0.255 area 0
```

**R2**
```cisco
router ospf 1
 router-id 3.3.3.3
 passive-interface GigabitEthernet0/0
 network 10.0.0.4 0.0.0.3 area 0
 network 10.0.0.8 0.0.0.3 area 0
 network 192.168.30.0 0.0.0.255 area 0
```

These are the relevant OSPF sections from my verified final configuration; they are not full running configurations.

## Verification: Before failover

I used `show cdp neighbors`, `show ip interface brief`, `show ip ospf neighbor`, `show ip route ospf`, ping, and traceroute to verify the physical topology, local interfaces, OSPF relationships, and end-to-end connectivity.

- All three router-to-router links successfully passed ping testing (5/5 replies each).
- PC0 reached both remote PC networks (4/4 replies to `192.168.30.10` and `192.168.20.10`).
- I verified an additional successful ping between remote PCs (4/4 replies).
- R2 established FULL adjacencies with R0 and R1.
- R0 learned `192.168.30.0/24` via `10.0.0.10` with OSPF cost 2.
- My baseline traceroute from PC0 to `192.168.30.10` followed `192.168.10.1 → 10.0.0.10 → 192.168.30.10`.

I also observed equal-cost OSPF routes to the transit network `10.0.0.4/30` from R0, one through R1 and the other through R2.

## Failover experiment

To simulate failure of the direct R0–R2 link, I entered:

```cisco
R0(config)#interface GigabitEthernet0/2
R0(config-if)#shutdown
```

Cisco reported that the G0/2 link went down and the OSPF neighbor `3.3.3.3` changed from FULL to DOWN.

R0's route to R2's LAN changed:

| Condition | R0 next hop for `192.168.30.0/24` | OSPF cost | Route |
|---|---|---:|---|
| Link operational | `10.0.0.10` | 2 | R0 → R2 |
| R0 G0/2 shut down | `10.0.0.2` | 3 | R0 → R1 → R2 |
| Link restored | `10.0.0.10` | 2 | R0 → R2 |

After convergence, PC0 successfully pinged `192.168.30.10` (4/4 replies). The failover traceroute showed `192.168.10.1 → 10.0.0.2 → 10.0.0.6 → 192.168.30.10`.

I restored the interface using `no shutdown`. Both OSPF neighbors returned to FULL on R0, the lower-cost route via `10.0.0.10` returned, and the traceroute again used the direct R0–R2 path.

**Measurement limitation:** My ping test demonstrates reachability after OSPF convergence; it does not measure convergence duration or packets lost during the transition.

## Troubleshooting I performed

**Cabling mismatch.** Initially, the switch facing PC0 was connected to the wrong router interface, even though the links appeared operational. I used `show cdp neighbors` to identify actual port-to-port connections and rewired the topology to match my addressing plan. I also discovered and connected a missing R0–R2 link.

**PC addressing mix-up.** I initially had the PC1 and PC2 LAN addresses reversed relative to their physical router connections. After correcting their static IP addresses and default gateways, all three PCs successfully reached their local gateways.

**OSPF wildcard mask error.** R2's G0/1 was up/up but missing from `show ip ospf interface brief`. Checking `show running-config | section router ospf` exposed `network 10.0.0.4 0.0.0.0 area 0`, an exact-match statement that did not match G0/1's `10.0.0.6` address. I replaced it with `network 10.0.0.4 0.0.0.3 area 0` and verified both R2 OSPF adjacencies reached FULL.

**IOS command modes and syntax.** I encountered some invalid-input messages while learning command modes and entering the OSPF configuration. I corrected the command entries, exited configuration mode before using EXEC-only commands, and saved the configuration successfully.

## What I learned

I learned the operational difference between manually configured static routes and routes dynamically calculated by OSPF. When I disabled R0's direct connection to R2, OSPF found an alternate route via R1 without needing a new static route. When I restored the connection, OSPF preferred the lower cumulative cost again. I also reinforced that **static versus DHCP-assigned IP addresses** is different from **static versus dynamic routing**.

I learned to check interface status with `show ip interface brief`, physical Cisco neighbors with `show cdp neighbors`, OSPF adjacencies with `show ip ospf neighbor`, and learned routes and next hops with `show ip route ospf`. The lab also helped me recognize that an interface can be up/up but connected to the wrong device, and that a wrong OSPF wildcard mask can exclude an otherwise functional interface from OSPF.

---

**Scope:** Cisco Packet Tracer simulation. The results above are based on recorded CLI screenshots and tests performed during this exercise, not a production network.
