# Lab 04 - IPsec Site-to-Site VPN on Cisco c7200 (GNS3)

The same VPN as [lab 03](../03-ipsec-site-to-site-vpn), rebuilt from scratch on real IOS (c7200, 15.2) in GNS3, with a stronger design (DH group 14, PFS), a NAT exemption, and a Wireshark capture of the full IKE negotiation followed by ESP.

![Topology](topology.png)

| Device | Interface | Address |
|---|---|---|
| Site-A | Fa0/0 (LAN-A) | 192.168.10.1/24 |
| Site-A | Se2/0 (to ISP) | 203.0.113.2/30 |
| ISP | Se2/0 / Se2/1 | 203.0.113.1/30 / 203.0.113.5/30 |
| ISP | Fa0/0 (GNS3 NAT cloud) | DHCP (192.168.42.0/24) |
| Site-B | Se2/0 (to ISP) | 203.0.113.6/30 |
| Site-B | Fa0/0 (LAN-B) | 192.168.20.1/24 |

## Goal

Let LAN-A and LAN-B talk across an ISP that has no route to either LAN, with the traffic protected by an IPsec tunnel, while the sites still reach the Internet through PAT.

## Design

| Item | Setting |
|---|---|
| IKE Phase 1 | AES-256, SHA-1 (default), pre-shared key, DH group 14 |
| IPsec Phase 2 | ESP AES-256 + SHA-HMAC, tunnel mode |
| PFS | `set pfs group14` (fresh Diffie-Hellman for the IPsec keys) |
| Traffic selector | Crypto ACL `IP-SEC` (LAN-A <-> LAN-B), mirrored on each router |
| NAT | PAT on the serial interface, with LAN-to-LAN traffic **exempted** (ACL `NAT`) |
| Routing | Default route to the ISP only, no routing protocol |
| ISP | Transit router that also NATs the WAN links to the GNS3 NAT cloud |

Configs: [`Site-A`](configs/Site-A.txt), [`Site-B`](configs/Site-B.txt), [`ISP`](configs/ISP.txt). The pre-shared key is redacted.

## Differences from the Packet Tracer lab

- No `license boot` command: IPsec comes with the k9 image.
- DH group 14 and PFS are available (Packet Tracer stops at group 5 and shows no PFS).
- `show crypto ipsec sa` counts HMAC checks (`digest` and `verify` match `encaps` and `decaps`).
- A real capture of the IKE exchange is possible in Wireshark.

## Verification

**Phase 1.** `show crypto isakmp sa` on Site-A:

```
dst             src             state          conn-id status
203.0.113.6     203.0.113.2     QM_IDLE           1001 ACTIVE
```

**Phase 2 with PFS.** `show crypto ipsec sa` on Site-A:

```
#pkts encaps: 4, #pkts encrypt: 4, #pkts digest: 4
#pkts decaps: 4, #pkts decrypt: 4, #pkts verify: 4
#send errors 0, #recv errors 0
PFS (Y/N): Y, DH group: group14
transform: esp-256-aes esp-sha-hmac , in use settings ={Tunnel, }
```

**End-to-end.** PC1 to PC3 works:

```
PC1> ping 192.168.20.11
84 bytes from 192.168.20.11 icmp_seq=1 ttl=62 time=156.828 ms
...
```

The TTL is 62: only Site-A and Site-B decrement it. The ISP forwards the outer ESP packet and never touches the encrypted inner packet, so it does not appear as a hop.

**The ISP cannot route the LANs.** Its routing table holds only its two /30 links, the NAT-cloud network (192.168.42.0/24, not one of the lab LANs) and a default route. There is no 192.168.10.0/24 or 192.168.20.0/24, so the tunnel is the only path between the sites.

## Wireshark capture (Site-A Se2/0 to ISP Se2/0)

Filter: `isakmp || esp`

![IKE and ESP in Wireshark](captures/ike-and-esp-wireshark.png)

In order of appearance:

1. **ISAKMP Informational** messages: the old SAs being torn down when the crypto sessions were cleared before the test.
2. **Phase 1, Main Mode** (6 messages, `Identity Protection`): proposal exchange, Diffie-Hellman key exchange, then authentication, where the last two messages are encrypted.
3. **Phase 2, Quick Mode** (3 messages): negotiates the IPsec SAs. The first two are 476 bytes, noticeably larger than the Main Mode negotiation packets, because PFS adds a fresh key-exchange payload.
4. **ESP**: eight packets, alternating between SPI `0x6f6f8af6` (Site-A to Site-B) and `0x23bc9cbf` (Site-B to Site-A). These are the four ICMP echoes and four replies, with no ICMP visible on the wire.

The capture and the `show` output above come from different negotiations, so their SPI values differ.

## Problems found and fixed

1. **PAT broke the tunnel.** NAT runs before the crypto ACL is checked, so LAN-to-LAN packets were rewritten to the serial address, no longer matched `IP-SEC`, and left unencrypted. Fixed with an extended `NAT` ACL that denies LAN-to-LAN traffic before permitting the rest.
2. **PFS did not appear in `show crypto ipsec sa`** after adding `set pfs group14`. A running SA keeps its old settings, so it only showed up after `clear crypto isakmp` and `clear crypto sa` forced a renegotiation.
3. **Leftover ACL on the ISP** from an earlier GRE lab permitted the customer LANs for NAT. Replaced with a standard ACL that permits only the WAN links (203.0.113.0/29).

## Notes

- The pre-shared key is a lab value and is redacted here. Use a long random key in production.
- The ISP's default route to the NAT cloud only exists to give the sites an Internet path; the VPN does not depend on it.
