# PPP WAN with CHAP Authentication (GNS3)

Securing the serial link between two Cisco routers with PPP authentication, then capturing the handshake in Wireshark and comparing CHAP with PAP.

## What this lab shows

- Two sites (Site-A and Site-B) joined by a PPP serial link, each with its own LAN, running OSPF.
- PPP authentication with **CHAP** on both ends (mutual authentication).
- Wireshark captures of the CHAP handshake and, for comparison, the same exchange with **PAP**, where the credentials are readable in clear text.

## Topology and addressing

![Topology](topology.png)

```
VPC1, VPC2 -- ASW1 -- Site-A ====(203.0.113.0/30)==== Site-B -- ASW2 -- VPC3, VPC4
 192.168.10.0/24                  PPP, CHAP                         192.168.20.0/24
```

| Device | Interface | Address |
|---|---|---|
| Site-A | Serial2/0 | 203.0.113.1/30 |
| Site-A | FastEthernet0/0 | 192.168.10.1/24 |
| Site-B | Serial2/0 | 203.0.113.2/30 |
| Site-B | FastEthernet0/0 | 192.168.20.1/24 |
| VPC1 / VPC2 | | 192.168.10.11 / .12, gateway 192.168.10.1 |
| VPC3 / VPC4 | | 192.168.20.11 / .12, gateway 192.168.20.1 |

Routing: OSPF process 1, area 0 (router IDs 1.1.1.1 and 2.2.2.2). The LAN interfaces are passive.

## Key configuration

On each router, the username is the **other** router's hostname, and the password is the same on both sides:

```
hostname Site-A
username Site-B password ccna
!
interface Serial2/0
 encapsulation ppp
 ppp authentication chap
```

Full, cleaned configurations: [`configs/Site-A.txt`](configs/Site-A.txt) and [`configs/Site-B.txt`](configs/Site-B.txt).

The credential `ccna` is a lab-only value.

## How to verify

```
show interface s2/0          ! Encapsulation PPP, LCP Open, IPCP Open
show ip ospf neighbor        ! adjacency FULL
debug ppp authentication     ! watch CHAP challenge / response / success
```

To watch the handshake, enable the debug on one router, then run `shutdown` and `no shutdown` on the other router's serial interface. Use `logging buffered 8192 debugging` first if you want to read it afterwards with `show logging`. All four VPCs can ping each other once the link is up.

## Packet capture results

Captured on the Site-A to Site-B link after resetting the interface, so the negotiation is included.

**CHAP** (filter: `chap`). Each router sends a Challenge and answers with a Response, then each side gets a Success. The password is never sent, only a hash of it.

![CHAP handshake](captures/chap-handshake.png)

**PAP** (filter: `pap`). The same authentication with PAP shows the username and password in clear text in the Authenticate-Request.

![PAP authentication](captures/pap-authentication.png)

| | CHAP | PAP |
|---|---|---|
| Password on the wire | Never sent, only a hash | Sent in clear text |
| Visible in a capture | Name and hash value | Username and password |

PAP also needs `ppp pap sent-username <name> password <password>` on each router.

## What I learned

- PPP link bring-up order: LCP, then authentication, then IPCP, then routing traffic.
- Why the username must match the peer's hostname, and why the passwords must match on both routers.
- CHAP proves identity without revealing the password. PAP exposes it.
- A capture must include the link coming up to show the authentication packets.

## Files

| Path | Content |
|---|---|
| [`report.pdf`](report.pdf) | Full lab report |
| [`configs/`](configs) | Router configurations |
| [`captures/`](captures) | Wireshark screenshots |
| [`topology.png`](topology.png) | GNS3 topology with interfaces and addresses |

## Tools

GNS3 (with the GNS3 VM), Cisco c7200 (IOS 15.2), VPCS, Wireshark. IOS images are not included in this repository.
