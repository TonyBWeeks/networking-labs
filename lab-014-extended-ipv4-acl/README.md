# Lab 014 — Extended IPv4 ACLs

## Objective
Configure protocol- and destination-specific IPv4 traffic filtering in Cisco Packet Tracer. Rebuild the network, establish baseline connectivity, apply an extended ACL and verify the security policy.

## Topology and addressing
Cisco 2911 R1 connects two Cisco 2960 switches. SW1 connects Admin and Guest; SW2 connects Staff and Web Server. All links use copper straight-through cables.

| Device | IPv4 address | Gateway |
|---|---|---|
| R1 G0/0 | 192.168.10.1/24 | — |
| R1 G0/1 | 192.168.20.1/24 | — |
| Admin | 192.168.10.10/24 | 192.168.10.1 |
| Guest | 192.168.10.20/24 | 192.168.10.1 |
| Staff | 192.168.20.10/24 | 192.168.20.1 |
| Web Server | 192.168.20.100/24 | 192.168.20.1 |

## Configuration
```cisco
conf t
int g0/0
 ip address 192.168.10.1 255.255.255.0
 no shut
exit
int g0/1
 ip address 192.168.20.1 255.255.255.0
 no shut
exit
access-list 110 permit tcp host 192.168.10.20 host 192.168.20.100 eq 80
access-list 110 permit tcp host 192.168.10.20 host 192.168.20.100 eq 443
access-list 110 deny ip host 192.168.10.20 192.168.20.0 0.0.0.255
access-list 110 permit ip any any
int g0/0
 ip access-group 110 in
end
```

## Verification
Baseline ICMP, HTTP, HTTPS and FTP connectivity was demonstrated before applying the ACL. Initial remote ping timeouts were consistent with ARP resolution.

| Test | Expected | Observed |
|---|---|---|
| Guest to gateway ping | Allow | Pass |
| Guest to Admin ping | Allow | Pass |
| Guest to Staff ping | Deny | Pass |
| Guest to Server ping | Deny | Pass |
| Guest to Server FTP | Deny | Pass |
| Guest to Server HTTP | Allow | Pass |
| Guest to Server HTTPS | Allow | Pass |
| Admin to Staff ping | Allow | Pass |
| Admin to Server ping | Allow | Pass |
| Admin to Server FTP connection | Allow | Pass |
| Staff to Server ping | Allow | Pass |

FTP connectivity was verified to the login prompt, not by authenticated file transfer.

### ACL counters
| Sequence | Matches |
|---|---:|
| 10 — HTTP permit | 5 |
| 20 — HTTPS permit | 5 |
| 30 — Guest subnet deny | 32 |
| 40 — Remaining IP permit | 15 |

Verification commands: `sh ip int br`, `sh ip route`, `sh ip int g0/0`, `sh access-lists`.

## Lessons learned
Extended ACLs can match source, destination, protocol and ports. First-match processing requires specific permits before broader denies. Placement near the source avoids forwarding unwanted traffic. Local switched traffic bypasses the router ACL. This stateless policy is not a complete guest isolation or stateful firewall solution.

## Project files
Packet Tracer project, topology and verification screenshots are to be uploaded separately.

This lab uses simulated infrastructure.
