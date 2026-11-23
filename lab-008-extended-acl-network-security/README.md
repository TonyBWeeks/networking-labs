# Lab 008 — Extended ACL Network Security

## Objective

In this Cisco Packet Tracer lab, I built a three-VLAN small-business network and used a numbered extended IPv4 access control list (ACL 110) to control employee access. My goal was to allow web traffic to a server while blocking employee access to the Administration network and other IP services on the server.

## Topology and addressing

I used one Cisco 2911 router, one Cisco 2960 switch, two Administration PCs, two Employee PCs, and one web server. The router connects to switch Gi0/1 over an 802.1Q trunk and routes between VLANs through subinterfaces on Gi0/0.

| VLAN | Department | Network | Default gateway | Switch access ports |
|---|---|---|---|---|
| 10 | Administration | 192.168.10.0/24 | 192.168.10.1 | Fa0/1–2 |
| 20 | Employees | 192.168.20.0/24 | 192.168.20.1 | Fa0/3–4 |
| 30 | Servers | 192.168.30.0/24 | 192.168.30.1 | Fa0/5 |

I configured the end devices as follows:

| Device | IPv4 address |
|---|---|
| ADMIN-PC1 | 192.168.10.10 |
| ADMIN-PC2 | 192.168.10.11 |
| EMP-PC1 | 192.168.20.10 |
| EMP-PC2 | 192.168.20.11 |
| WEB-SERVER | 192.168.30.10 |

All endpoints use a /24 mask and the default gateway of their own VLAN.

![Lab 008 network topology](screenshots/01-network-topology.png)

## Configuration summary

I created VLANs 10, 20, and 30, assigned the switch access ports, and configured switch Gi0/1 as a trunk with allowed VLANs 10, 20, and 30. On router Gi0/0, I enabled the physical interface and built three 802.1Q-tagged subinterfaces:

```text
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
 ip access-group 110 in
interface GigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
```

I then configured ACL 110 to filter packets arriving *inbound* from VLAN 20. The rules are evaluated in order, with the first match determining the action:

```text
access-list 110 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
access-list 110 permit tcp 192.168.20.0 0.0.0.255 host 192.168.30.10 eq 80
access-list 110 permit tcp 192.168.20.0 0.0.0.255 host 192.168.30.10 eq 443
access-list 110 deny ip 192.168.20.0 0.0.0.255 host 192.168.30.10
access-list 110 permit ip 192.168.20.0 0.0.0.255 any
```

These rules block Employee-to-Administration IPv4 traffic, allow Employee-to-Web-Server TCP ports 80 and 443, deny other Employee-to-Web-Server IPv4 traffic, and permit remaining Employee traffic to other destinations. They do not constitute a stateful firewall or apply to traffic entering from other VLANs.

## Validation and results

I tested connectivity before applying ACLs so I could separate routing issues from ACL issues. After applying the final ACL, I verified the following behavior:

| Test | Observed result |
|---|---|
| EMP-PC1 ping to ADMIN-PC1 (192.168.10.10) | Blocked, 4/4 unsuccessful |
| EMP-PC1 ping to WEB-SERVER (192.168.30.10) | Blocked, 4/4 unsuccessful |
| EMP-PC1 HTTP browser to http://192.168.30.10 | Webpage loaded |
| ADMIN-PC1 ping to WEB-SERVER | Successful, 4/4 replies |
| Router ACL match counters | 4 matches on Administration deny, 5 on HTTP permit, 4 on server deny |

I verified the ACL assignment with `show ip interface gigabitEthernet0/0.20` and reviewed the counters with `show access-lists 110`. The HTTPS permit statement was present, but an HTTPS connection was **not** separately tested.

## Troubleshooting

Initially, `show interfaces trunk` on the switch did not show an active trunk. I checked `show interfaces gigabitEthernet0/1 status` and found `notconnect`. On the router, `show ip interface brief` showed Gi0/0 as `administratively down`. I enabled it with `no shutdown`, then verified that the router interface was up/up and that switch Gi0/1 was connected and trunking with VLANs 10, 20, and 30 allowed.

I also saw an initial ping timeout during baseline inter-VLAN testing; subsequent replies succeeded, consistent with initial address resolution in the simulation.

## What I learned

This exercise reinforced the difference between a VLAN tag (Layer 2) and an IP default gateway (Layer 3). I practiced placing extended ACLs near the traffic source, ordering deny and permit entries correctly, filtering by TCP destination port, and validating the actual behavior rather than assuming a configuration is working.

I saved the running configurations on both the router and switch with `copy running-config startup-config`.

## Files

- [Packet Tracer project](lab-008-extended-acl-network-security.pkt)
- [Network topology](screenshots/01-network-topology.png)
- [Router configuration screenshot — part 1](screenshots/02-router-config-1.png)
- [Router configuration screenshot — part 2](screenshots/03-router-config-2.png)
- [Switch configuration screenshot — part 1](screenshots/04-switch-config-1.png)
- [Switch configuration screenshot — part 2](screenshots/05-switch-config-2.png)

*All work was performed in Cisco Packet Tracer, a simulated environment.*
