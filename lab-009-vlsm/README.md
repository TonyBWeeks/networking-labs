# Lab 009 – IPv4 Subnetting and VLSM

**Completed:** December 1, 2026  
**Platform:** Cisco Packet Tracer  
**Status:** Passed

## Objective

I designed three non-overlapping IPv4 subnets using variable-length subnet masking (VLSM), assigned each department to a separate VLAN, and configured router-on-a-stick inter-VLAN routing.

## Topology

- One Cisco 2911 router (R1)
- One Cisco 2960-24TT switch (S1)
- Three PCs: Administration, Sales and IT
- S1 Gi0/1 connects to R1 Gi0/0 through an 802.1Q trunk.

## Addressing plan

Parent network: 192.168.50.0/24

| VLAN | Department | Required hosts | Network | Mask | Usable range | Broadcast |
|---|---|---:|---|---|---|---|
| 10 | Administration | 50 | 192.168.50.0/26 | 255.255.255.192 | .1–.62 | .63 |
| 20 | Sales | 25 | 192.168.50.64/27 | 255.255.255.224 | .65–.94 | .95 |
| 30 | IT | 10 | 192.168.50.96/28 | 255.255.255.240 | .97–.110 | .111 |

All abbreviated addresses above share the prefix 192.168.50.

| PC | IP address | Default gateway | Switch port |
|---|---|---|---|
| Administration | 192.168.50.2 | 192.168.50.1 | Fa0/1 |
| Sales | 192.168.50.66 | 192.168.50.65 | Fa0/2 |
| IT | 192.168.50.98 | 192.168.50.97 | Fa0/3 |

I allocated largest subnets first. The three blocks contain 64, 32 and 16 addresses respectively, leaving addresses .112–.255 available for future allocation.

## Configuration and verification

I created VLANs 10, 20 and 30, assigned access ports, and configured S1 Gi0/1 as a trunk allowing all three VLANs. On R1, I enabled Gi0/0 and configured subinterfaces Gi0/0.10, .20 and .30 with matching VLAN tags and gateway addresses.

| Verification command | Observed result |
|---|---|
| show vlan brief | Three active VLANs with correct access ports. |
| show interfaces trunk | Gi0/1 trunking with 802.1Q; VLANs 10, 20 and 30 forwarding. |
| show ip interface brief | All three router subinterfaces up/up. |
| show ip route | All three VLSM networks listed as directly connected routes (C). |

## Connectivity results

| Source | Destination | Replies |
|---|---|---|
| Admin | Admin gateway | 4/4 |
| Admin | Sales | 3/4 |
| Admin | IT | 3/4 |
| Sales | Admin | 4/4 |
| Sales | IT | 4/4 |

The initial inter-VLAN ping timeouts were consistent with ARP resolution. Final tests from Sales to both other departments returned zero packet loss.

## Troubleshooting and lessons learned

- A subnet's full block must be reserved even when fewer hosts are needed.
- Broadcast address equals the next network boundary minus one; last usable host equals that boundary minus two.
- I corrected an invalid VLAN command typo and an incorrectly typed subnet mask.
- An empty trunk status was resolved by enabling the router's physical interface.
- Connected routes appear with code C, whereas O identifies OSPF-learned routes.

## Skills demonstrated

IPv4 addressing, CIDR, VLSM planning, VLAN segmentation, 802.1Q trunking, router subinterfaces, route verification and systematic troubleshooting.

Associated artifacts include the Packet Tracer project, topology screenshot and configuration screenshots. This lab was performed in a simulated environment.
