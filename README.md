# DBSC — Cisco Packet Tracer Lab (Multi-Site Banking Network)

A complete Packet Tracer implementation for **Digital Banking Service Company (DBSC)** connecting HQ (Amman) with six remote offices (Istanbul, Riyadh, Dubai, London, Beirut, Cairo) plus an Amman remote office. The project demonstrates multi-site LAN/WAN design, OSPF routing, core services (DHCP/DNS/HTTPS/FTP/Email), and a verification plan. :contentReference[oaicite:0]{index=0}

**Tested with:** Cisco Packet Tracer 8.2 (as required in the brief) :contentReference[oaicite:1]{index=1}  
**Primary file:** `lab/DBSC.pkt` (place your .pkt here)  
**Topology image:** `topology/topology.png` (exported from Packet Tracer)

---
**At a glance**
- **Sites:** HQ (Amman DC) + Amman RO + Cairo + Beirut + Istanbul + London + Riyadh + Dubai (8 total). :contentReference[oaicite:2]{index=2}
- **WAN:** Ring of point-to-point serial links using /30 subnets from **100.0.0.0/24** (see table). :contentReference[oaicite:3]{index=3}
- **LAN:** One /26 per site from **172.20.0.0/16** to support up to ~62 hosts each; printers and gateways are static, clients via DHCP. :contentReference[oaicite:4]{index=4}
- **Routing:** **OSPF** on all routers. :contentReference[oaicite:5]{index=5}
- **Core services @ HQ DC:** DHCP, DNS, HTTPS (web), FTP, Email (one service per server). :contentReference[oaicite:6]{index=6}
- **Wireless:** AP per remote office (no Wi-Fi in the data center). :contentReference[oaicite:7]{index=7}
- **Loopback (last-resort):** 30.0.0.1/30. :contentReference[oaicite:8]{index=8}

---

## IP addressing

### LAN subnets (/26 each)

| Branch        | Subnet (CIDR)   | Gateway (Router Gi0/0/0) |
|---|---|---|
| **Amman HQ (DC)** | 172.20.0.0/26   | 172.20.0.1 |
| **Cairo RO**      | 172.20.0.64/26  | 172.20.0.65 |
| **Beirut RO**     | 172.20.0.128/26 | 172.20.0.129 |
| **Istanbul RO**   | 172.20.0.192/26 | 172.20.0.193 |
| **London RO**     | 172.20.1.0/26   | 172.20.1.1 |
| **Riyadh RO**     | 172.20.1.64/26  | 172.20.1.65 |
| **Dubai RO**      | 172.20.1.128/26 | 172.20.1.129 |
| **Amman RO**      | 172.20.1.192/26 | 172.20.1.193 |

All client devices use **DHCP**; printers, gateways, and servers use static IPs. :contentReference[oaicite:9]{index=9}

### WAN ring (/30 per link)

| Link | Subnet | IPs |
|---|---|---|
| **HQ ↔ Cairo**       | 100.0.0.0/30  | .1 / .2 |
| **Cairo ↔ Beirut**   | 100.0.0.4/30  | .5 / .6 |
| **Beirut ↔ Istanbul**| 100.0.0.8/30  | .9 / .10 |
| **Istanbul ↔ London**| 100.0.0.12/30 | .13 / .14 |
| **London ↔ Riyadh**  | 100.0.0.16/30 | .17 / .18 |
| **Riyadh ↔ Dubai**   | 100.0.0.20/30 | .21 / .22 |
| **Dubai ↔ Amman RO** | 100.0.0.24/30 | .25 / .26 |
| **Amman RO ↔ HQ**    | 100.0.0.28/30 | .29 / .30 |

Full /30 details (network, first, last, broadcast) appear in the design notes. :contentReference[oaicite:10]{index=10}

---

## Devices & addressing snapshots

Below are the key per-site highlights (see design notes for full device tables). :contentReference[oaicite:11]{index=11}

### Data Center (HQ Amman)
- **Router:** Gi0/0/0 `172.20.0.1`, S0/1/0 `100.0.0.1`, S0/1/1 `100.0.0.30` (static).  
- **Servers (static):** HTTPS `172.20.0.2`, DNS `172.20.0.3`, Email `172.20.0.4`, FTP `172.20.0.5`, DHCP `172.20.0.6`.  
- **Clients (DHCP):** PC1 `172.20.0.7`, PC2 `172.20.0.8`. :contentReference[oaicite:12]{index=12}

### Branch examples
- **London:** Router Gi0/0/0 `172.20.1.1`, S0/1/0 `100.0.0.17`, S0/1/1 `100.0.0.14`; printer `172.20.1.2` (static); clients via DHCP. :contentReference[oaicite:13]{index=13}  
- **Riyadh:** Router Gi0/0/0 `172.20.1.65`, S0/1/0 `100.0.0.18`, S0/1/1 `100.0.0.21`; printer `172.20.1.66` (static); clients via DHCP. :contentReference[oaicite:14]{index=14}  
- **Dubai:** Router Gi0/0/0 `172.20.1.129`, S0/1/0 `100.0.0.25`, S0/1/1 `100.0.0.22`; printer `172.20.1.130` (static); clients via DHCP. :contentReference[oaicite:15]{index=15}  
- **Istanbul:** Router Gi0/0/0 `172.20.0.193`, S0/1/0 `100.0.0.10`, S0/1/1 `100.0.0.13`; printer `172.20.0.194` (static); clients via DHCP. :contentReference[oaicite:16]{index=16}  
(Identical pattern for **Cairo**, **Beirut**, and **Amman RO** as listed in the tables.) :contentReference[oaicite:17]{index=17}

> **Note:** The lab uses the password `Network123` where prompted (console/enable), per the report. :contentReference[oaicite:18]{index=18}

---

## Routing & switching

- **OSPF** runs on all routers across LAN SVIs and WAN serial interfaces. The design favors OSPF for faster convergence and lower AD than RIP. :contentReference[oaicite:19]{index=19}  
- **LAN topology:** Star at each site (access devices to a central switch). **WAN topology:** Ring for redundancy and cost-efficiency. :contentReference[oaicite:20]{index=20}  
- **Media/Protocols:** Ethernet (IEEE 802.3) for wired; Wi-Fi (IEEE 802.11) for wireless laptops. :contentReference[oaicite:21]{index=21}

---

## Services

| Service | Why | Server IP | Key configuration notes |
|---|---|---:|---|
| **DHCP** | Dynamic addressing for all clients | 172.20.0.6 | Pools per site with correct gateway/DNS; service enabled. :contentReference[oaicite:22]{index=22} |
| **DNS** | FQDN resolution for internal services | 172.20.0.3 | Zone contains A-record mapping the bank site to HTTPS server. :contentReference[oaicite:23]{index=23} |
| **HTTPS (Web)** | Secure internal web portal | 172.20.0.2 | HTTPS enabled, HTTP disabled; custom bank page. :contentReference[oaicite:24]{index=24} |
| **FTP** | File sharing between offices | 172.20.0.5 | 16 users created (2 per site) with full permissions and passwords. :contentReference[oaicite:25]{index=25} |
| **Email** | SMTP/POP3/IMAP messaging | 172.20.0.4 | Domain `eis.DBSC.com`; 16 user mailboxes. :contentReference[oaicite:26]{index=26} |

**Ports used:** HTTPS 443, DNS 53, FTP 21, SMTP 25, POP3 110, IMAP 143; DHCP Server 67 / Client 68. :contentReference[oaicite:27]{index=27}

---

## How to open & reproduce

1. Clone the repo and open `lab/DBSC.pkt` in Cisco Packet Tracer 8.2+. :contentReference[oaicite:28]{index=28}  
2. Ensure the topology matches the ring WAN and per-site LANs described above.  
3. Verify services on the HQ servers (see **Verification plan**).

---

## Verification plan (what to test, how, expected)

| What to test | Tool/Command | Expected |
|---|---|---|
| DHCP address assignment | `ipconfig /all` (PC) or set **DHCP** in IP Config | Client receives an address from the correct pool with right gateway/DNS. :contentReference[oaicite:29]{index=29} |
| Inter-site reachability | `ping`, `tracert`/`traceroute` | 4/4 replies; path follows the WAN ring. :contentReference[oaicite:30]{index=30} |
| Routing in routers | `show ip route` | OSPF-learned routes (`O` entries) to all LANs. :contentReference[oaicite:31]{index=31} |
| HTTPS portal | Web Browser → `https://<server-IP>` | Bank web page loads over HTTPS only. :contentReference[oaicite:32]{index=32} |
| DNS resolution | `nslookup` | Name resolves to HTTPS server IP. :contentReference[oaicite:33]{index=33} |
| FTP file transfer | `ftp <server-IP>` | Auth succeeds; upload/download permitted. :contentReference[oaicite:34]{index=34} |
| Email flow | Use Email client | Messages send/receive between sites. :contentReference[oaicite:35]{index=35} |

---

## Maintenance schedule

| Frequency | Tasks |
|---|---|
| **Daily** | Ping critical nodes; monitor latency/bandwidth/loss; spot-check key services (DNS/email/FTP/HTTPS). :contentReference[oaicite:36]{index=36} |
| **Weekly** | Apply OS/app/network-device patches; vulnerability scan; prune/verify user accounts and access. :contentReference[oaicite:37]{index=37} |
| **Monthly** | Inspect/replace damaged cabling; back up configs and key server data. :contentReference[oaicite:38]{index=38} |
| **Yearly** | Replace outdated hardware; perform a full network audit. :contentReference[oaicite:39]{index=39} |

---

## Future enhancements

- Introduce **firewalls** and additional hardening (ACLs, device passwords) for banking-grade security. :contentReference[oaicite:40]{index=40}  
- Add **backup servers / DR** outside HQ to remove single-site dependency. :contentReference[oaicite:41]{index=41}  
- Expand wireless and keep AP firmware current; maintain DHCP to simplify device growth. :contentReference[oaicite:42]{index=42}

---

## Notes

- Logical protocols used: **Ethernet (802.3)** and **Wi-Fi (802.11)**. :contentReference[oaicite:43]{index=43}  
- The project deliberately assigns **one service per server** to avoid multi-service outages on single failure. :contentReference[oaicite:44]{index=44}

---

## Author

Yousif Al Eshari
