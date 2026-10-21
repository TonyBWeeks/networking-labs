# Lab 004 — Centralized DHCP and DHCP Relay

**Platform:** Cisco Packet Tracer  
**Devices:** Two Cisco 2911 routers, two Cisco 2960-24TT switches, two PCs, one Server-PT  
**Status:** Complete — DHCP and end-to-end connectivity verified. Packet Tracer project and topology screenshot are included in this folder.

## Objective

I configured a centralized DHCP service on Server0 so both local LAN clients and remote LAN clients could receive IP addresses automatically. I configured static routing and DHCP relay to allow PC0 to reach the DHCP server on another subnet.

## Topology

```text
PC0 -- Switch0 -- Router0 -- Router1 -- Switch1 -- PC1
                                      |
                                    Server0
```

The completed topology screenshot showed green links throughout.

![Lab 004 completed topology](lab-004%20topology.png)

[Open the Cisco Packet Tracer project](lab-004-dhcp-relay.pkt)

## Addressing plan

| Device / interface | Address | Role |
|---|---|---|
| Router0 G0/0 | `192.168.10.1/24` | LAN A gateway |
| Router0 G0/1 | `10.0.0.1/30` | Router interconnect |
| Router1 G0/0 | `10.0.0.2/30` | Router interconnect |
| Router1 G0/1 | `192.168.20.1/24` | LAN B gateway |
| Server0 FastEthernet0 | `192.168.20.2/24` | Central DHCP server; gateway `192.168.20.1` |
| PC0 | `192.168.10.100/24` | Assigned by DHCP relay; gateway `192.168.10.1` |
| PC1 | `192.168.20.100/24` | Assigned by local DHCP; gateway `192.168.20.1` |

## Static routing

I configured reciprocal static routes between the LANs:

**Router0**
```cisco
ip route 192.168.20.0 255.255.255.0 10.0.0.2
```

**Router1**
```cisco
ip route 192.168.10.0 255.255.255.0 10.0.0.1
```

Both routes appeared with the `S` code in `show ip route`. Router0 successfully pinged Server0 at `192.168.20.2` (5/5 replies).

## DHCP server configuration

I used Server0, Services → DHCP, with two **nonoverlapping** pools:

| Pool | Starting IP | Mask | Gateway | Maximum users |
|---|---|---|---|---|
| `serverPool` (LAN B) | `192.168.20.100` | `255.255.255.0` | `192.168.20.1` | 50 |
| `LAN_A` | `192.168.10.100` | `255.255.255.0` | `192.168.10.1` | 50 |

For this lab, DNS is `0.0.0.0` (not configured).

## DHCP relay on Router0

I added the DHCP helper address on the interface facing the remote client:

```cisco
interface GigabitEthernet0/0
 ip address 192.168.10.1 255.255.255.0
 ip helper-address 192.168.20.2
```

The helper is configured on G0/0 because that interface receives DHCP broadcasts from PC0's subnet. Router0 forwards the request to the DHCP server across the routed network.

## Verification results

- PC1 obtained `192.168.20.100/24` through DHCP, with gateway `192.168.20.1`.
- From PC1, pings to its gateway (`192.168.20.1`) and Server0 (`192.168.20.2`) succeeded, 4/4 each.
- PC0 obtained `192.168.10.100/24` through the remote DHCP service, with gateway `192.168.10.1`.
- From PC0, pings to Router0 (`192.168.10.1`), Server0 (`192.168.20.2`), and PC1 (`192.168.20.100`) all succeeded, 4/4 each.
- In Packet Tracer Simulation Mode, I observed DHCP traffic traveling from PC0 through Switch0, Router0, Router1, and Switch1 to Server0, and then returning along the reverse path. This confirms the observed path; individual DORA messages were not all captured separately.

## Troubleshooting

I encountered some command-entry errors while configuring Router0 and Router1. I corrected a misspelled `no shutdown` command and used `enable` and `configure terminal` to enter the proper IOS command mode. On Router1, I initially assigned the wrong address to G0/1 and left G0/0 administratively down. I corrected the interfaces and verified both were up/up.

I also saw PC1 receive `192.168.20.3` with a gateway of `0.0.0.0`, despite a successful DHCP request. Inspecting Server0's DHCP settings revealed the default `serverPool` still had its original settings and overlapped my intended LAN B pool. I reconfigured `serverPool` for LAN B, removed the redundant overlapping pool, and renewed the lease. PC1 then received the intended `192.168.20.100` address and gateway.

## Lessons learned

- I learned the DHCP DORA sequence: Discover, Offer, Request, Acknowledge.
- I learned that the client initiates DHCP discovery as a broadcast and that routers normally do not forward it between broadcast domains.
- I configured a relay agent to allow DHCP from a remote subnet.
- I reinforced my understanding of /30 network, usable host, and broadcast addresses.
- I learned that a successful DHCP response is not proof of a correct lease; I must inspect the address, subnet mask, and default gateway.
- I verified connectivity from the endpoints after fixing configuration issues.

---

**Scope:** Cisco Packet Tracer simulation. Reported results are based on screenshots from the completed exercise. No production deployment is claimed.
