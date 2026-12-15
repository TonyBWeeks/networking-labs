# Lab 011 — EtherChannel with LACP

**Completed:** December 15, 2026

## Objective
Configure and validate redundant Layer 2 switch connectivity using EtherChannel and Link Aggregation Control Protocol (LACP) in Cisco Packet Tracer.

## Practical work
- Configured VLANs and aggregated physical switch links into a logical port-channel using LACP.
- Validated EtherChannel operation and Spanning Tree Protocol (STP) behavior.
- Troubleshot the topology and tested link failover and restoration.
- Verified VLAN isolation and final connectivity.

## Verification results
| Test | Result |
|---|---|
| Same-VLAN endpoint pings | Pass — 0% packet loss |
| Cross-VLAN endpoint pings (isolated VLANs) | Pass — 100% packet loss, as expected |
| EtherChannel and STP validation | Pass |
| Link failover and restoration | Pass |

## Useful Cisco IOS verification commands
| Command | Purpose |
|---|---|
| `show etherchannel summary` | Displays port-channel status and member interface state. |
| `show interfaces trunk` | Displays operational trunks and allowed VLANs. |
| `show spanning-tree` | Displays STP roles and forwarding states. |
| `show lacp neighbor` | Displays LACP partner information on supported devices. |

## Deliverables
- [Download the Cisco Packet Tracer project](Lab-011-EtherChannel.pkt)
- [View the network topology](Lab-011-Topology.png)

![Lab 011 network topology](Lab-011-Topology.png)

## Key takeaway
EtherChannel combines physical links into one logical link, providing redundancy and aggregate bandwidth. STP treats the bundle as a logical interface, while LACP negotiates compatible member links. VLAN isolation remains in place unless inter-VLAN routing is configured.

This exercise uses simulated infrastructure in Cisco Packet Tracer.
