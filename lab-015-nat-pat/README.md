# Lab 015 — NAT overload with three clients

I configured Port Address Translation (PAT), also called Network Address Translation (NAT) overload, on R1 in Cisco Packet Tracer. Three PCs reached the same web server through one outside address, `203.0.113.1`.

[Download the Packet Tracer project](./Lab-015-NAT-PAT.pkt?raw=true) · [Back to the lab index](../README.md)

## What the router recorded

![R1 translation table with three TCP connections to 198.51.100.10 on port 80](./pat-translations.png)

All three browsers picked source port 1025. R1 preserved that port for PC1 and assigned different ports to PC2 and PC3. These are the actual Transmission Control Protocol (TCP) connections from my test.

| Client | Inside local | Inside global | Web server |
|---|---|---|---|
| PC1 | 192.168.10.10:1025 | 203.0.113.1:1025 | 198.51.100.10:80 |
| PC2 | 192.168.10.11:1025 | 203.0.113.1:1024 | 198.51.100.10:80 |
| PC3 | 192.168.10.12:1025 | 203.0.113.1:1026 | 198.51.100.10:80 |

For example, when the server replied to `203.0.113.1:1024`, R1 used its translation table to rewrite the destination to `192.168.10.11:1025` and forward the packet to PC2. Port 80 identified the server’s HTTP service. The translated ports distinguished the clients.

## Topology and addressing

![PC1, PC2 and PC3 connect through switch S1 to R1, the ISP router and the public web server](./Lab-015-NAT-PAT-Topology.webp)

| Device | Interface | IPv4 address | Gateway or next hop |
|---|---|---|---|
| PC1 | Fa0 | 192.168.10.10/24 | 192.168.10.1 |
| PC2 | Fa0 | 192.168.10.11/24 | 192.168.10.1 |
| PC3 | Fa0 | 192.168.10.12/24 | 192.168.10.1 |
| R1 | G0/0, inside | 192.168.10.1/24 | Directly connected |
| R1 | G0/1, outside | 203.0.113.1/30 | 203.0.113.2 |
| ISP | G0/0 | 203.0.113.2/30 | Directly connected |
| ISP | G0/1 | 198.51.100.1/24 | Directly connected |
| Web server | Fa0 | 198.51.100.10/24 | 198.51.100.1 |

The /30 transit subnet provides two usable addresses, one for each router. The outside networks use documentation ranges to simulate internet access.

## R1 configuration

From privileged EXEC mode, I configured the inside and outside interfaces, the default route and the translation rule.

```text
configure terminal
interface GigabitEthernet0/0
 description INSIDE-LAN
 ip address 192.168.10.1 255.255.255.0
 ip nat inside
 no shutdown
 exit
interface GigabitEthernet0/1
 description OUTSIDE-ISP
 ip address 203.0.113.1 255.255.255.252
 ip nat outside
 no shutdown
 exit
ip route 0.0.0.0 0.0.0.0 203.0.113.2
access-list 1 permit 192.168.10.0 0.0.0.255
ip nat inside source list 1 interface GigabitEthernet0/1 overload
end
copy running-config startup-config
```

Access control list 1 selects the private source addresses eligible for translation. The wildcard mask matches the entire /24. The `overload` keyword lets those clients share the address on G0/1.

## Troubleshooting

| Symptom | What I checked and corrected |
|---|---|
| R1 could not ping the ISP router. | I compared `show ip interface brief` on both routers. The ISP interface was unassigned and administratively down. I assigned its address and enabled it with `no shutdown`. |
| The ISP router could not reach the server. | I compared the server settings with G0/1 and corrected the interface address from 192.51.100.1 to 198.51.100.1. I then tested 198.51.100.10 in both directions with the ISP router. |
| PC1 could ping R1 but could not reach the server. The translation table was empty. | R1 could already reach the server. On PC1, `ipconfig` showed a gateway of 0.0.0.0. The local ping worked because R1 was on the same subnet. Setting the gateway to 192.168.10.1 allowed remote traffic to reach R1 for translation. |

## Repeat the verification

1. On each PC, run `ipconfig` and ping `192.168.10.1` to check the local path.
2. Run `ping 198.51.100.10` from each PC. Each received four replies in my final tests.
3. Open `http://198.51.100.10` in each PC’s browser. All three loaded the Packet Tracer web page.
4. Immediately run `show ip nat translations` on R1. Look for three inside local addresses sharing one inside global address. Port numbers can change between runs.
5. Run `show ip nat statistics` to check interface roles and translation counters. If the entries have expired, refresh all three browsers and check again.
