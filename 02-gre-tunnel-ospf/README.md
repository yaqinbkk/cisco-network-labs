# GRE Tunnel Between Two Sites (GNS3)

Two private LANs that can communicate **only** through a GRE tunnel built between two edge routers across a simulated ISP. OSPF runs over the tunnel, and a Wireshark capture shows the encapsulation.

## What this lab shows

- An ISP router that knows only public addresses and has **no route** to either private LAN.
- Edge routers that use PAT toward the ISP, and the ISP translating toward a NAT node (the real Internet through the GNS3 VM).
- A GRE tunnel between the edge routers' public addresses, with OSPF area 0 over the tunnel.
- Proof that the sites communicate only through the tunnel: shutting it down stops the pings.
- A packet capture of GRE (protocol 47) carrying the private traffic.

## Topology and addressing

![Topology](topology.png)

| Link | Network | Addresses |
|---|---|---|
| Edge-R1 to ISP | 203.0.113.0/30 | Edge-R1 .2, ISP Serial2/0 .1 |
| Edge-R2 to ISP | 203.0.113.4/30 | Edge-R2 .6, ISP Serial2/1 .5 |
| ISP to NAT node | 192.168.42.0/24 | ISP 192.168.42.200 (DHCP), NAT node 192.168.42.1 |
| GRE tunnel (Tunnel1) | 10.0.0.0/30 | Edge-R1 .1, Edge-R2 .2 |
| LAN-A | 192.168.10.0/24 | gateway .1, PC1 .11, PC2 .12 |
| LAN-B | 192.168.20.0/24 | gateway .1, PC3 .11, PC4 .12 |

## How it works

- Each edge router has a default route to the ISP and uses PAT for its own LAN, so private hosts can reach the Internet.
- The ISP has no route to `192.168.10.0/24` or `192.168.20.0/24`. A ping from LAN-A to LAN-B without the tunnel leaves as translated traffic and is dropped.
- The GRE tunnel connects the edge routers' public addresses. OSPF over `Tunnel1` teaches each router the other LAN, so those packets enter the tunnel.
- OSPF advertises only the LANs and the tunnel network (`10.0.0.0/30`), never the public link networks. Otherwise the routers could learn the tunnel destination through the tunnel itself (recursive routing).

## Key configuration (Edge-R1)

```
interface Tunnel1
 ip address 10.0.0.1 255.255.255.252
 tunnel source Serial2/0
 tunnel destination 203.0.113.6
!
router ospf 1
 router-id 1.1.1.1
 passive-interface FastEthernet0/0
 network 10.0.0.0 0.0.0.3 area 0
 network 192.168.10.0 0.0.0.255 area 0
!
ip route 0.0.0.0 0.0.0.0 203.0.113.1
ip nat inside source list 1 interface Serial2/0 overload
access-list 1 permit 192.168.10.0 0.0.0.255
```

Full cleaned configurations: [`configs/ISP.txt`](configs/ISP.txt), [`configs/Edge-R1.txt`](configs/Edge-R1.txt) and [`configs/Edge-R2.txt`](configs/Edge-R2.txt).

## Verification

```
Edge-R1# show ip ospf neighbor
Neighbor ID  Pri  State     Dead Time  Address    Interface
2.2.2.2        0   FULL/  -  00:00:32   10.0.0.2   Tunnel1

Edge-R1# show ip route ospf
Gateway of last resort is 203.0.113.1 to network 0.0.0.0
O  192.168.20.0/24 [110/1001] via 10.0.0.2, 00:02:11, Tunnel1
```

The OSPF cost of 1001 is high because a GRE tunnel interface has a very low default bandwidth, and OSPF derives cost from bandwidth.

**Tunnel-down test.** Shutting down `Tunnel1` on Edge-R1 drops the OSPF neighbor, and the ping from PC1 to PC3 times out. With the tunnel gone the traffic falls back to the default route, and the ISP has no route to a private LAN. After `no shutdown` the adjacency returns and the pings succeed again.

## Packet capture

Captured on the Edge-R1 to ISP link (Serial2/0) while PC1 pinged PC3, filtered with `ip.proto == 47`.

![GRE capture](captures/gre-encapsulation.png)

- **Outer IP header:** 203.0.113.2 to 203.0.113.6, protocol GRE (47). This is what the ISP routes.
- **Inner packet:** 192.168.10.11 to 192.168.20.11 (ICMP), the original private ping.
- The OSPF hellos between 10.0.0.1 and 10.0.0.2 also travel inside GRE.
- The outer packet has TTL 255 while the inner ping shows `ttl=63`. They are two independent packets.

GRE does not encrypt, so the inner traffic is readable in the capture. IPsec would be the next step.

## What I learned

- How a GRE tunnel carries private traffic across a network that has no route to it.
- Why OSPF over a tunnel must not advertise the underlay (public) networks.
- How PAT on both the edge routers and the ISP works together, and what each layer translates.
- How to prove the tunnel is what carries the traffic (tunnel-down test and a capture).

## Files

| Path | Content |
|---|---|
| [`report.pdf`](report.pdf) | Full lab report |
| [`configs/`](configs) | Router configurations (ISP, Edge-R1, Edge-R2) |
| [`captures/`](captures) | Wireshark screenshot |
| [`topology.png`](topology.png) | GNS3 topology with interfaces and addresses |

## Tools

GNS3 (with the GNS3 VM and a NAT node), Cisco c7200 (IOS 15.2), VPCS, Wireshark. IOS images are not included in this repository.
