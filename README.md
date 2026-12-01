# Cisco Network Labs

Hands-on networking labs built in GNS3 and Cisco Packet Tracer while preparing for network engineering roles. Each lab has its own folder with a README, the router configurations, packet captures and a written report.

**About me:** Cisco CCNA (200-301) certified. [LinkedIn](https://www.linkedin.com/in/yannick-hue-6008a3390/)

## Labs

| # | Lab | Topics | Folder |
|---|---|---|---|
| 01 | PPP WAN with CHAP authentication | PPP, CHAP vs PAP, OSPF, Wireshark analysis | [`01-ppp-chap-authentication`](01-ppp-chap-authentication) |
| 02 | GRE tunnel between two sites | GRE, OSPF over a tunnel, NAT/PAT, simulated ISP, Wireshark analysis | [`02-gre-tunnel-ospf`](02-gre-tunnel-ospf) |
| 03 | IPsec site-to-site VPN (Packet Tracer) | IKE, ESP, crypto ACL, crypto map, simulated ISP | [`03-ipsec-site-to-site-vpn`](03-ipsec-site-to-site-vpn) |
| 04 | IPsec site-to-site VPN on c7200 (GNS3) | IKE + ESP, DH group 14, PFS, NAT exemption, Wireshark analysis | [`04-ipsec-vpn-gns3`](04-ipsec-vpn-gns3) |

## How each lab is organized

```
NN-lab-name/
├── README.md        goal, topology, configuration highlights, verification, results
├── report.pdf       full written report (labs 01-02)
├── topology.png     GNS3 topology with interfaces and addresses
├── configs/         cleaned router configurations
└── captures/        Wireshark screenshots (and capture files)
```

## Tools

GNS3 with the GNS3 VM, Cisco Packet Tracer, Cisco IOS routers, VPCS, Wireshark.

Cisco IOS images are not included in this repository. All credentials in the configurations are lab-only values.
