# Networking Labs

Hands-on networking labs covering Cisco routing, switching, TCP/IP, subnetting, and network troubleshooting.

## Lab 001 — Router-on-a-Stick Inter-VLAN Routing

Configured VLAN 10 and VLAN 20, a switch trunk, and router subinterfaces for inter-VLAN routing in Cisco Packet Tracer. Documented physical-link troubleshooting, IOS verification, and a successful PC0-to-PC1 ping (4/4 replies).

- [Lab 001 technical documentation](README_Lab1.md)
- [Network topology screenshot](network-topology.png)
- [Cisco Packet Tracer lab file](week1_lab1_routeronastick.pkt)

These labs use simulated network environments, not production infrastructure.

## Lab 002 — Static Routing Between Two LANs

Two Cisco routers connect separate IPv4 LANs through a 10.0.0.0/30 transit network. Verified reciprocal static routes and successful ping tests in both directions (4/4 replies per direction). The lab includes an addressing-error troubleshooting case.

- [Lab 002 technical documentation](README_Lab2.md)

## Lab 003 — OSPF Dynamic Routing Across Three Routers

Three Cisco routers connect two IPv4 LANs using OSPF area 0. Verified FULL neighbor relationships, learned remote networks, successful two-way PC ping tests (4/4 replies each), and a four-hop traceroute. Documented troubleshooting of initial host addressing and a DNS-field/default-gateway mix-up.

- [Lab 003 technical documentation](README_Lab3.md)
