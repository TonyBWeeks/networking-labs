# Lab 012 — Inter-VLAN Routing and DHCP

## Objective
Build and validate a three-VLAN network using Cisco Packet Tracer, 802.1Q trunks, router-on-a-stick, and router-hosted DHCP.

## Topology
- Cisco 2911 router (Router0)
- Cisco 2960 distribution switch (Switch0)
- Two Cisco 2960 access switches (Switch1, Switch2)
- Four PCs (PC0–PC3)
- Router0 G0/0 ↔ Switch0 Fa0/1; Switch0 Fa0/2 ↔ Switch1 Fa0/1; Switch0 Fa0/3 ↔ Switch2 Fa0/1

![Lab 012 topology](lab-012-Topology.webp)

## VLANs and IP addressing

| VLAN | Name | Network | Gateway | Endpoint |
| --- | --- | --- | --- | --- |
| 10 | ADMIN | 192.168.10.0/24 | 192.168.10.1 | PC0 (.21), PC3 (.22) |
| 20 | OPERATIONS | 192.168.20.0/24 | 192.168.20.1 | PC1 (.21) |
| 30 | IT | 192.168.30.0/24 | 192.168.30.1 | PC2 (.21) |

Each DHCP pool excludes addresses .1–.20, supplies the VLAN gateway and 8.8.8.8 as a demonstration DNS address. No internet connectivity was configured.

## Configuration overview

### Distribution switch
```cisco
vlan 10
 name ADMIN
vlan 20
 name OPERATIONS
vlan 30
 name IT
interface range fa0/1 - 3
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
```

### Access switch port assignments
- Switch1 Fa0/1: trunk; Fa0/2: access VLAN 10 (PC0); Fa0/3: access VLAN 20 (PC1).
- Switch2 Fa0/1: trunk; Fa0/2: access VLAN 30 (PC2); Fa0/3: access VLAN 10 (PC3).

### Router-on-a-stick
```cisco
interface gigabitEthernet0/0
 no shutdown
interface gigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface gigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
interface gigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
```

### DHCP
```cisco
ip dhcp excluded-address 192.168.10.1 192.168.10.20
ip dhcp excluded-address 192.168.20.1 192.168.20.20
ip dhcp excluded-address 192.168.30.1 192.168.30.20
ip dhcp pool ADMIN
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8
ip dhcp pool OPERATIONS
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 dns-server 8.8.8.8
ip dhcp pool IT
 network 192.168.30.0 255.255.255.0
 default-router 192.168.30.1
 dns-server 8.8.8.8
```

## Verification

| Test | Observed result |
| --- | --- |
| Switch trunks | All three Switch0 trunks forwarded VLANs 10, 20, 30 |
| Router interfaces | G0/0 and all three subinterfaces up/up |
| Router routes | Three directly connected /24 routes |
| PC0 DHCP | 192.168.10.21/24, gateway 192.168.10.1 |
| PC1 DHCP | 192.168.20.21/24, gateway 192.168.20.1 |
| PC2 DHCP | 192.168.30.21/24, gateway 192.168.30.1 |
| PC0 → PC3 | 4/4 ICMP replies, 0% loss (same VLAN) |
| PC0 → PC1 | 4/4 replies, 0% loss (inter-VLAN) |
| PC1 → PC2 | 4/4 replies, 0% loss (inter-VLAN) |
| PC2 → PC0 | 4/4 replies, 0% loss (inter-VLAN) |

## Troubleshooting lessons
1. The router cable initially used a switch GigabitEthernet port while the FastEthernet0/1 trunk was configured. The switch showed **administrative trunk** but **operational down**. Moving the cable to Fa0/1 corrected the mismatch.
2. Switch2's trunk initially showed no allowed VLANs. Explicitly setting `switchport trunk allowed vlan 10,20,30` restored VLAN forwarding.
3. `show interfaces trunk`, `show interfaces fa0/1 switchport`, `show ip interface brief`, `show ip route`, and PC `ipconfig /all` and `ping` were used to validate each layer.

## Files
- `Lab-012-Inter-VLAN-Routing-DHCP.pkt` — Cisco Packet Tracer project (upload separately).
- `lab-012-Topology.webp` — topology screenshot (upload separately).

All testing used a simulated Packet Tracer network.
