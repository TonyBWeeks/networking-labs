# Lab 013 — Fulfillment Center Network

I built a 32-device fulfillment center in Cisco Packet Tracer. The operational goal was to let staff reach shared printers across departments while restricting switch administration to the Administration subnet.

## Project files

[Download the Cisco Packet Tracer project](Lab-013-Fulfillment-Center-Network.pkt) · [View the full-size topology](Lab-013-Topology.webp)

![Packing, Administration and Shipping switches with six wireless scanners associated to the Administration access point](Lab-013-Topology.webp)

The screenshot shows all six simulated scanners associated with AP ADMIN during the wireless test. The second Packing printer is labeled `PACK_PR-2` in the diagram and uses the DNS name `pack-pr02.fc.test`.

## Network design

One Cisco 2911 router, three 2960-24TT switches, one server, three access points, 12 workstations, six printers and six tablets simulating scanners make up the lab.

| VLAN | Purpose | Subnet | Address assignment |
|---|---|---|---|
| 10 | Administration | 192.168.10.0/24 | DHCP for PCs, static .10 for SRV01 |
| 20 | Packing | 192.168.20.0/24 | DHCP |
| 30 | Shipping | 192.168.30.0/24 | DHCP |
| 40 | Printers | 192.168.40.0/24 | Static .10 through .15 |
| 50 | Wireless scanners | 192.168.50.0/24 | DHCP |
| 99 | Switch management | 192.168.99.0/24 | Static .2 through .4 |

R1 routes between VLANs using 802.1Q subinterfaces on G0/0. Each subnet uses .1 as its gateway. I excluded .1 through .49 from each Dynamic Host Configuration Protocol (DHCP) pool, leaving 205 addresses per pool.

| Local interface | Peer | Function |
|---|---|---|
| S1-Admin Gi0/1 | R1 G0/0 | Router trunk |
| S1-Admin Gi0/2 | S2-Pack Gi0/1 | Packing trunk |
| S1-Admin Fa0/24 | S3-SHIP Fa0/24 | Shipping trunk |
| S1-Admin Fa0/23 | SRV01 | VLAN 10 server |

I verified the neighbors with `show cdp neighbors` and confirmed all six VLANs were forwarding with `show interfaces trunk`. I configured S1 as the preferred spanning-tree root for all six VLANs and verified its root role for VLAN 10. Shipping uses a 100 Mbps uplink, a potential bottleneck compared with Packing's gigabit uplink.

## Validation and troubleshooting

| Observation | Investigation and outcome |
|---|---|
| Shipping PC failed to obtain a lease | Only the Administration pool existed. I tested an Administration PC, added the remaining pools and checked 18 client bindings on R1. |
| Scanner assigned itself a 169.254.x.x address | I corrected the wireless network name from Default to FC-SCANNERS. The scanner received 192.168.50.51 and reached its gateway, a printer and a workstation. |
| Administration access point appeared idle | I disabled the other two radios. All six tablets associated with the remaining access point. One tablet returned four replies each from its gateway and the Packing printer. |
| Printer location needed verification | I matched 192.168.40.10 in R1's ARP table to MAC address 0001.4321.5246, then traced it to S2-Pack Fa0/5 in VLAN 40. All six printer addresses replied to pings. |
| Packing PC had no DNS server | After I added DHCP option 6 and renewed the lease, PC0 received 192.168.10.10. A lookup of ship-pr02.fc.test returned 192.168.40.15. |
| Shipping switch was unreachable from Administration | The VLAN 99 interface was up, but a mistyped gateway command had been rejected. I configured 192.168.99.1 and verified four successful replies on retest. |

## Restricting remote administration

I enabled Secure Shell (SSH) version 2 with local authentication and a five-minute idle timeout. I applied standard access control list 10 to the incoming virtual terminal lines on each switch.

```cisco
access-list 10 permit 192.168.10.0 0.0.0.255
access-list 10 deny any
line vty 0 15
 login local
 transport input ssh
 exec-timeout 5 0
 access-class 10 in
```

Before applying the policy, I confirmed that Packing could log in to S1. I then tested new SSH sessions from three workstations.

| Test source | S1-Admin .99.2 | S2-Pack .99.3 | S3-SHIP .99.4 |
|---|---|---|---|
| Administration PC8 | Logged in | Logged in | Logged in |
| Packing PC0 | Refused | Refused | Refused |
| Shipping PC4 | Refused | Refused | Refused |

All nine outcomes matched the policy. A denied client could still ping S1 because the rule applied to remote terminal sessions. I verified the entries with `show access-lists`. The three switches reported 4, 2 and 2 permit matches respectively, and 32 deny matches each. These counters measure rule matches and can include multiple matches per connection attempt.

## Scope

The simulation demonstrates network reachability, name resolution and management access control. Printer tests verified IP connectivity. The wireless test verified reassociation and sampled connectivity without measuring interruption time.
