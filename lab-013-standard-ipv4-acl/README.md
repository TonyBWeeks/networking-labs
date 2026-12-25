# Lab 013 — Standard IPv4 ACLs

## Objective
Configure and verify source-based IPv4 Access Control List (ACL) filtering in Cisco Packet Tracer.

## Topology
One Cisco 2911 router (R1), two Cisco 2960 switches, three PCs and one server. All six links use copper straight-through cables.

| Device | IPv4 address | Default gateway |
|---|---|---|
| R1 G0/0 | 192.168.10.1/24 | — |
| R1 G0/1 | 192.168.20.1/24 | — |
| Admin | 192.168.10.10/24 | 192.168.10.1 |
| Guest | 192.168.10.20/24 | 192.168.10.1 |
| Staff | 192.168.20.10/24 | 192.168.20.1 |
| Server1 | 192.168.20.100/24 | 192.168.20.1 |

## Configuration
```cisco
configure terminal
interface gigabitEthernet 0/0
 description ADMIN-GUEST-NETWORK
 ip address 192.168.10.1 255.255.255.0
 no shutdown
exit
interface gigabitEthernet 0/1
 description STAFF-SERVER-NETWORK
 ip address 192.168.20.1 255.255.255.0
 no shutdown
exit
access-list 10 deny host 192.168.10.20
access-list 10 permit any
interface gigabitEthernet 0/1
 ip access-group 10 out
end
```

## Verification
Baseline connectivity was established before applying the ACL. Both router interfaces were up/up and both networks appeared as directly connected routes.

| Test | Expected | Observed |
|---|---|---|
| Guest to gateway | Permit | Pass |
| Guest to Admin | Permit | Pass |
| Guest to Staff | Deny | Pass |
| Guest to Server | Deny | Pass |
| Admin to Staff | Permit | Pass |
| Admin to Server | Permit | Pass |

The ACL showed eight deny matches and eight permit matches after testing.

Verification commands:
```cisco
show ip interface brief
show ip route
show ip interface gigabitEthernet 0/1
show access-lists
```

## Lessons learned
- Standard ACLs match source IPv4 addresses and are generally placed near the destination.
- Inbound and outbound directions are relative to the router interface.
- ACL entries are evaluated in order; the first matching entry wins.
- An implicit deny follows the last explicit entry.
- Local switched traffic does not traverse the router ACL.
- Standard ACLs are stateless; this policy can also block Guest replies toward the protected network.

## Project files
Packet Tracer project, topology image and verification screenshots will be uploaded to this folder separately.

This exercise uses simulated infrastructure.
