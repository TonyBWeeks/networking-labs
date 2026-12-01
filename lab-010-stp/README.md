# Lab 010 – Spanning Tree Protocol (STP)

**Completed:** December 1, 2026  
**Platform:** Cisco Packet Tracer  
**Status:** Passed

## Objective

I built a redundant Layer 2 network to demonstrate how Spanning Tree Protocol prevents switching loops, elects a root bridge, and restores connectivity following a link or root bridge failure.

## Equipment and topology

- Three Cisco 2960-24TT switches (S1, S2, S3)
- Two PCs (Admin and Sales)
- Three inter-switch links forming a triangle
- VLAN 1 on all devices

Admin connects to S2 and Sales connects to S3.

| Device | IPv4 address | Subnet mask |
|---|---|---|
| Admin | 192.168.10.10 | 255.255.255.0 |
| Sales | 192.168.10.20 | 255.255.255.0 |

No default gateway is required for communication within this subnet.

## STP configuration

| Switch | Configured priority | Effective VLAN 1 priority | Role |
|---|---:|---:|---|
| S1 | 4096 | 4097 | Primary root |
| S2 | 8192 | 8193 | Secondary root |
| S3 | 32768 | 32769 | Default priority |

I configured the switch hostnames and used PVST for VLAN 1. STP selects the lowest bridge ID, comparing priority first and MAC address when priorities are equal. The displayed priority includes the VLAN system ID extension.

## Verification and test results

| Test | Observed result |
|---|---|
| Initial redundant topology | STP blocked a redundant port to prevent a Layer 2 loop. |
| Baseline connectivity | Admin successfully pinged Sales; 4/4 replies. |
| Normal traffic path | Admin → S2 → S1 → S3 → Sales. |
| S1–S2 link disconnected | STP converged and restored the path through S2 → S3; 4/4 ping replies after convergence. |
| Root bridge reachability | S1 remained root via S3; S2 root path cost increased from 19 to 38. |
| S1 powered off | S2 became root with effective priority 8193. |
| S1 restored and link reconnected | S1 reclaimed root with priority 4097; S2 root path cost returned to 19. |

The successful post-convergence ping demonstrates restored connectivity, not necessarily uninterrupted service during convergence.

## Commands used

```text
enable
show spanning-tree
show running-config
copy running-config startup-config
```

## Lessons learned

- STP operates at Layer 2 and does not use IP addresses for root elections.
- A blocked redundant link can become forwarding when an active path fails.
- Losing a direct connection to the root bridge does not require a new root election if another path to it exists.
- A backup root takes over when the primary root becomes unreachable.
- A restored switch with a lower bridge ID automatically becomes root again.
- Unique hostnames and verification commands make troubleshooting easier.

## Project artifacts

The associated lab materials are the Packet Tracer topology, topology screenshot, and switch configuration screenshots. The configuration screenshots capture the visible portions of the running configurations.

## Skills demonstrated

Layer 2 switching, STP/PVST, bridge priorities, port roles and states, redundant network design, connectivity testing, failover verification, and Cisco IOS configuration documentation.

This exercise was performed in a simulated Cisco Packet Tracer environment.
