# Lab 03 - IPsec Site-to-Site VPN

Two sites connected through a simulated ISP, with all traffic between the LANs protected by an IPsec tunnel (IKE + ESP). Built in Cisco Packet Tracer on 2911 routers.

![Topology](topology.png)

| Device | Interface | Address |
|---|---|---|
| Site-A | Gi0/0 (LAN) | 192.168.10.1/24 |
| Site-A | Se0/3/0 (to ISP) | 203.0.113.2/30 |
| ISP | Se0/3/0 / Se0/3/1 | 203.0.113.1/30 / 203.0.113.5/30 |
| Site-B | Se0/3/0 (to ISP) | 203.0.113.6/30 |
| Site-B | Gi0/0 (LAN) | 192.168.20.1/24 |

## Goal

Make PC1/PC2 (192.168.10.0/24) and PC3/PC4 (192.168.20.0/24) communicate across an ISP that has **no route to either LAN**, so the encrypted tunnel is the only possible path.

## Design

| Phase | Setting |
|---|---|
| IKE Phase 1 (ISAKMP) | AES-256, SHA-1, pre-shared key, Diffie-Hellman group 5 |
| IPsec Phase 2 | ESP with AES-256 and SHA-HMAC, tunnel mode |
| Traffic selector | Crypto ACL `IP-SEC`: LAN-A <-> LAN-B (exact mirror on each router) |
| Binding | Crypto map `VPN-MAP` applied to the ISP-facing serial interface |
| Routing | Default route to the ISP only; no routing protocol, nothing advertised to the ISP |

Configs: [`Site-A`](configs/Site-A.txt), [`Site-B`](configs/Site-B.txt), [`ISP`](configs/ISP.txt). The pre-shared key is redacted.

## Verification

**1. Phase 1 is up.** `show crypto isakmp sa` on Site-B:

```
dst             src             state          conn-id slot status
203.0.113.2     203.0.113.6     QM_IDLE           1089    0 ACTIVE
```

**2. Phase 2 is up and traffic is encrypted.** `show crypto ipsec sa` on Site-A, after both routers were reloaded to apply AES-256:

- `transform: esp-aes 256 esp-sha-hmac`, tunnel mode, both SAs `ACTIVE`
- `#pkts encaps/encrypt: 8`, `#pkts decaps/decrypt: 7` (traffic flows both ways)
- outbound SPI `0xD309DE09`

**3. The ISP cannot see the LANs.** `show ip route` on the ISP contains only its own two /30 links. No 192.168.x.x route exists, so the sites can only reach each other through the tunnel.

**4. On the wire it is ESP.** Simulation-mode capture of an ICMP echo at the ISP:

![ESP packet at the ISP](captures/esp-packet-at-isp.png)

The outer IP header is 203.0.113.2 -> 203.0.113.6 with protocol `0x32` (50, ESP). The ESP SPI is `3540639241` (`0xD309DE09`), matching Site-A's outbound SPI above. The original ICMP packet and the LAN addresses are inside the encrypted payload and are not visible to the ISP.

## What I fixed along the way

- Transform-set name in the crypto map did not match the one defined.
- Crypto map entry was missing `ipsec-isakmp`.
- The ACL on Site-B must be the mirror of Site-A's.
- An SA built before a transform-set change keeps its old settings. Packet Tracer has no `clear crypto` commands, so a reload was needed to renegotiate with AES-256.
- Removed OSPF: with no network statement on the serial link it formed no adjacency and only added noise.

## Limits and notes

- Packet Tracer supports DH groups 1, 2 and 5 only. Group 14 or higher is recommended on real equipment.
- The pre-shared key is a lab value. Use a long random key in production.
- No NAT is configured. With PAT on the edges, VPN traffic would need to be exempted from translation.
