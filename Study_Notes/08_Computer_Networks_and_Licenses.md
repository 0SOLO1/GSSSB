# B5. Hardware & Software Licenses + B6. Computer Networks

---

# Part 1 — Hardware and Software Licenses

## 1. Software Licensing Basics
- **Software license** = legal agreement jo batata hai software ko kaise use/copy/distribute kar sakte hain. Software **khareedte nahi**, use karne ka **license** lete hain.

| License type | Meaning | Example |
|---|---|---|
| **Proprietary / Commercial** | Source code closed, paid, restrictions | MS Windows, MS Office, Adobe Photoshop |
| **Freeware** | Free use, source code closed | Adobe Acrobat Reader, Skype |
| **Shareware** | Trial period, phir pay | WinRAR, trial antivirus |
| **Open Source** | Source code available, modify & redistribute | Linux, LibreOffice, Firefox |
| **Public Domain** | Koi copyright nahi | SQLite |
| **Freemium** | Basic free, premium paid | Zoom, Canva |

**Licensing models:**
- **Perpetual** — ek baar pay, hamesha use
- **Subscription** — monthly/yearly (Microsoft 365, Adobe Creative Cloud) — SaaS model
- **Per-user / Named user**, **Per-device**, **Concurrent / Floating** (ek waqt me N users)
- **Site license** — ek location ke saare users
- **Volume license** — bulk (organisations/government)
- **OEM license** — hardware ke saath (pre-installed Windows); transfer nahi hota
- **Retail (FPP)** license — transferable
- **CAL** (Client Access License) — server access ke liye
- **Enterprise Agreement**
- License compliance / **Software Asset Management (SAM)**; **software piracy** = illegal copy (Copyright Act 1957 + IT Act)

## 2. EULA (End User License Agreement) — Basic Concept
- Software vendor aur end user ke beech **legal contract**
- Install ke time "I Agree" — **click-wrap** agreement; packaging khol kar accept — **shrink-wrap**; website use karke — browse-wrap
- **Typical clauses:** permitted use, number of installations, **no reverse engineering**, no redistribution/resale, warranty disclaimer ("as is"), **limitation of liability**, termination, data collection/privacy, governing law
- EULA ownership transfer nahi karta — sirf right to use

## 3. Open-Source Software (OSS)
- **OSI (Open Source Initiative)** — open source definition; **FSF (Free Software Foundation)** — **Richard Stallman (1985)**, GNU Project (1983)
- **"Free" = freedom, not price** ("free as in speech, not as in beer")
- **4 Freedoms (FSF):** 0 – run for any purpose, 1 – study & modify (source), 2 – redistribute copies, 3 – distribute modified versions

### Copyleft vs Permissive
| | **Copyleft** | **Permissive** |
|---|---|---|
| Rule | Modified/derived work bhi **same license** me release karna padega | Modify karke **closed-source** bhi bana sakte ho |
| Examples | **GNU GPL**, AGPL, LGPL (weak copyleft) | **MIT**, **Apache 2.0**, BSD |

### Key licenses
| License | Type | Key points |
|---|---|---|
| **GNU GPL** (v2 – 1991, v3 – 2007) | **Strong copyleft** | Distribute karo to **source code dena zaroori**; derived work bhi GPL. **Linux kernel = GPL v2** |
| **LGPL** | Weak copyleft | Library ko proprietary software link kar sakta hai |
| **AGPL** | Network copyleft | SaaS/server par chalane par bhi source dena |
| **MIT** | **Permissive (simplest)** | Kuch bhi karo, bas **copyright notice + license text** rakho; no warranty. (React, Node.js, jQuery) |
| **Apache 2.0** (2004) | Permissive | MIT jaisa + **explicit patent grant**, changes ka notice (NOTICE file), trademark use nahi. (Android, Kubernetes, Apache projects) |
| BSD (2/3-clause) | Permissive | MIT jaisa; 3-clause me endorsement restriction |
| Creative Commons | Content (not code) | CC BY, CC BY-SA, CC0 |

- **Government of India – Policy on Adoption of Open Source Software (2015)** — MeitY; govt organisations ko OSS prefer karne ki salah

## 4. Hardware — Warranty & AMC
- **Warranty:** manufacturer ka commitment — fixed period (usually 1–3 yrs) me defect ho to **free repair/replace**; purchase ke saath milti hai
  - Types: Standard/limited, Extended warranty, On-site vs Carry-in (depot), **Comprehensive** (parts + labour)
- **AMC (Annual Maintenance Contract):** warranty khatam hone ke baad yearly contract — preventive maintenance + repair
  - **Comprehensive AMC (CAMC):** parts + labour dono covered (costly)
  - **Non-comprehensive AMC:** sirf labour/service, parts extra
- **SLA (Service Level Agreement):** response time, resolution time, uptime % (e.g., 99.9%), penalties
- **Warranty vs Guarantee:** guarantee me usually replacement/refund; warranty me repair
- **MTBF** (Mean Time Between Failures), **MTTR** (Mean Time To Repair)
- Govt procurement: **GeM (Government e-Marketplace)**

## 5. Hardware Lifecycle (IT Asset Lifecycle)
1. **Planning / Requirement** (need assessment, budget)
2. **Procurement** (tender/GeM, purchase)
3. **Deployment** (install, configure, asset tagging, inventory)
4. **Operation & Maintenance** (monitoring, patches, warranty/AMC, upgrades)
5. **Retirement / Disposal** (data wiping/sanitization, **e-waste** — **E-Waste (Management) Rules 2022**, recycling, buy-back)
- Typical refresh cycle: desktops/laptops **3–5 years**, servers **5–7 years**
- **TCO (Total Cost of Ownership)** = purchase + operation + maintenance + disposal
- **EOL (End of Life)** / **EOS (End of Support)** — vendor support band

## 6. BIOS & UEFI
- **Firmware** — computer start hone par sabse pehle chalta hai, hardware initialize karke OS load karta hai
- **Boot process:** Power on → **POST** (Power-On Self-Test) → firmware (BIOS/UEFI) → boot device dhoondhta hai → **bootloader** (GRUB / Windows Boot Manager) → OS kernel
- **BIOS (Basic Input/Output System)** — legacy; stored in ROM/EEPROM/flash on motherboard; **CMOS** battery settings (date/time) save karta hai
- **UEFI (Unified Extensible Firmware Interface)** — modern replacement

| | **BIOS** | **UEFI** |
|---|---|---|
| Mode | 16-bit | 32/64-bit |
| Partition scheme | **MBR** (Master Boot Record) | **GPT** (GUID Partition Table) |
| Max boot disk | **2 TB** | **9.4 ZB** (practically unlimited) |
| Partitions | **4 primary** | **128** (Windows) |
| Interface | Text, keyboard only | **Graphical, mouse support** |
| Boot speed | Slower | **Faster** |
| Security | — | **Secure Boot** (sirf signed bootloaders) |
| Networking | Limited | Network boot, drivers |

- **Secure Boot** — malware/rootkits ko boot time par rokta hai; Windows 11 ke liye UEFI + Secure Boot + **TPM 2.0** zaroori
- **TPM (Trusted Platform Module)** — hardware security chip (keys store, BitLocker)
- BIOS setup keys: **F2, Del, F10, Esc** (manufacturer dependent)

---

# Part 2 — Computer Networks

## 1. Fundamentals

### Types of Networks (by area)
| Type | Range | Example |
|---|---|---|
| **PAN** | ~10 m | Bluetooth, USB |
| **LAN** | Building/campus (up to ~1 km) | Office network, Ethernet |
| **CAN** | Campus | University |
| **MAN** | City (up to ~50–100 km) | Cable TV network, city Wi-Fi |
| **WAN** | Country/world | **Internet**, GSWAN |
| SAN | Storage network | Data centre |
| **VPN** | Virtual private over public | |

### Network Topologies
| Topology | Structure | Pros | Cons |
|---|---|---|---|
| **Bus** | Single backbone cable | Cheap, easy | Backbone fail = network down; collisions |
| **Star** | Central hub/switch | Easy troubleshoot, ek node fail par baaki chalte | **Central device = single point of failure** |
| **Ring** | Circle, token passing | No collisions | Ek break → poora ring (dual ring solves) |
| **Mesh** | Har node har node se | **Most reliable, redundant** | Costly; **links = n(n−1)/2** |
| **Tree** | Hierarchical star | Scalable | Root dependent |
| **Hybrid** | Mix | Flexible | Complex |

- **Most common today: Star** (Ethernet LAN)

### Transmission modes
- **Simplex** (one-way – TV, keyboard), **Half-duplex** (both ways, ek waqt me ek – walkie-talkie), **Full-duplex** (dono ek saath – telephone)

### Network Devices
| Device | OSI Layer | Kaam |
|---|---|---|
| **NIC** (Network Interface Card) | 1–2 | Computer ko network se jodta hai; unique **MAC address** (48-bit) |
| **Repeater** | **1 (Physical)** | Signal **regenerate/amplify** karke distance badhata hai |
| **Hub** | **1** | Sab ports ko **broadcast** — "dumb", ek collision domain |
| **Bridge** | **2 (Data Link)** | Do LAN segments jodta hai, MAC se filter |
| **Switch** | **2** (L3 switch bhi hota hai) | **MAC address** dekh kar sirf sahi port par bhejta hai — "intelligent hub"; har port alag collision domain |
| **Router** | **3 (Network)** | Alag networks jodta hai, **IP address** se best path (routing table) |
| **Modem** | 1 | **Mo**dulator-**Dem**odulator — digital ↔ analog (DSL, cable) |
| **Gateway** | All layers (often 4–7) | **Different protocols** wale networks jodta hai (protocol converter) |
| **Access Point / Wi-Fi** | 2 | Wireless devices ko wired LAN se jodta hai |
| **Firewall** | 3–7 | Rules ke basis par traffic allow/block |
| Brouter | 2–3 | Bridge + Router |

- **Hub vs Switch:** Hub broadcast karta hai (half-duplex), Switch unicast (full-duplex) → switch faster & secure

## 2. Network Transmission

### Wired vs Wireless
- **Guided (wired):** Twisted pair, Coaxial, Optical fiber
- **Unguided (wireless):** Radio waves, Microwaves (line-of-sight, satellite), Infrared (short range, TV remote)

### Transmission Media
| Media | Details | Speed / Distance | Use |
|---|---|---|---|
| **Twisted Pair** — UTP (Unshielded) / STP (Shielded) | Copper wire pairs twisted → **crosstalk/EMI kam**; connector **RJ-45** (telephone RJ-11) | Cat5e – 1 Gbps; Cat6 – 1–10 Gbps; Cat6a – 10 Gbps; **max ~100 m** | LAN, telephone |
| **Coaxial Cable** | Central copper core + insulator + braided shield + jacket; connector **BNC**, F-type | Better than TP; ~500 m | Cable TV, old Ethernet (10Base2/10Base5) |
| **Optical Fiber** | **Light pulses**, glass/plastic core + cladding; **Total Internal Reflection** principle | **Highest bandwidth, longest distance** (km), **EMI immune**, secure | Backbone, BharatNet, FTTH |

- **Fiber types:** **Single-mode** (thin core ~9 µm, laser, **long distance**) vs **Multi-mode** (thick core 50/62.5 µm, LED, short distance)
- Fiber connectors: SC, LC, ST

### Bandwidth & Data Transmission
- **Bandwidth** = max data rate (bps – bits per second); Kbps → Mbps → Gbps → Tbps
- **Throughput** = actual data rate achieved
- **Latency** = delay (ms); **Jitter** = latency variation; **Packet loss**
- 1 Byte = **8 bits**; 1 KB = 1024 B
- **Analog vs Digital signals**; **Modulation:** AM, FM, PM; digital: ASK, FSK, PSK, QAM
- **Multiplexing:** FDM (frequency), TDM (time), WDM (wavelength – fiber), CDM (code)
- **Switching:** **Circuit switching** (dedicated path – old telephone), **Packet switching** (Internet), Message switching
- **Shannon capacity:** C = B log₂(1 + S/N); **Nyquist:** 2B log₂L

## 3. IP Addressing & Internet Basics

### IPv4
- **32-bit**, 4 octets, dotted decimal (e.g., 192.168.1.10); total ~4.3 billion (2³²)

| Class | First octet | Default mask | Use |
|---|---|---|---|
| **A** | **1–126** | 255.0.0.0 (/8) | Large networks |
| **B** | **128–191** | 255.255.0.0 (/16) | Medium |
| **C** | **192–223** | 255.255.255.0 (/24) | Small |
| D | 224–239 | — | **Multicast** |
| E | 240–255 | — | Experimental/research |

- **127.x.x.x** = **Loopback** (127.0.0.1 = localhost)
- **Private IP ranges (RFC 1918)** — internet par route nahi hote:
  - **10.0.0.0 – 10.255.255.255** (/8)
  - **172.16.0.0 – 172.31.255.255** (/12)
  - **192.168.0.0 – 192.168.255.255** (/16)
- **APIPA:** 169.254.x.x (DHCP na mile to)
- **Subnet mask & CIDR:** /24 → 256 addresses, **254 usable hosts** (network + broadcast address hata ke)
  - **Usable hosts = 2ⁿ − 2** (n = host bits)
  - /26 → 64 addresses, 62 hosts; /30 → 4 addresses, 2 hosts (point-to-point links)
- **Public vs Private IP**, **Static vs Dynamic** IP
- **MAC address:** 48-bit, hexadecimal (e.g., 00:1A:2B:3C:4D:5E) — physical/hardware address; **ARP** IP → MAC

### Internet basics
- **ARPANET (1969)** — internet ka predecessor (US DoD); **TCP/IP** adopted 1 Jan 1983
- **Vint Cerf & Bob Kahn** = Fathers of the Internet (TCP/IP)
- **ISP** (Internet Service Provider) — Tier 1, 2, 3
- **ICANN** — domain names & IP allocation globally; **IANA**; India: **IRINN** (via NIXI) – IP allocation; **NIXI** – National Internet Exchange of India
- Domain: `.in` registry = NIXI; `.gov.in` = **NIC**
- India me internet: **VSNL, 15 Aug 1995**

## 4. Network Models & Protocols

### OSI Model (7 Layers) — ISO, 1984
Mnemonic (top → bottom): **"All People Seem To Need Data Processing"**
(bottom → top: **"Please Do Not Throw Sausage Pizza Away"**)

| # | Layer | Function | PDU | Protocols / Devices |
|---|---|---|---|---|
| 7 | **Application** | User services | Data | HTTP, HTTPS, FTP, SMTP, POP3, IMAP, DNS, DHCP, SNMP, Telnet, SSH |
| 6 | **Presentation** | **Encryption, compression, translation** (format) | Data | SSL/TLS, JPEG, MPEG, ASCII |
| 5 | **Session** | Session establish/maintain/terminate, sync, dialog control | Data | NetBIOS, RPC, PPTP |
| 4 | **Transport** | **End-to-end delivery**, segmentation, flow & error control, **port numbers** | **Segment** (TCP) / Datagram (UDP) | **TCP, UDP** |
| 3 | **Network** | **Logical addressing (IP), routing** | **Packet** | IP, ICMP, IGMP, ARP*, OSPF, BGP, RIP; **Router** |
| 2 | **Data Link** | **Physical (MAC) addressing, framing**, error detection (CRC); sub-layers **LLC & MAC** | **Frame** | Ethernet, PPP, HDLC, Wi-Fi (802.11); **Switch, Bridge** |
| 1 | **Physical** | Bits transmission, cables, signals | **Bit** | **Hub, Repeater**, cables, NIC |

### TCP/IP Model (4 layers)
| TCP/IP | OSI equivalent |
|---|---|
| Application | Application + Presentation + Session |
| Transport (Host-to-host) | Transport |
| Internet | Network |
| Network Access (Link) | Data Link + Physical |

### TCP vs UDP
| TCP | UDP |
|---|---|
| **Connection-oriented** (**3-way handshake: SYN → SYN-ACK → ACK**) | **Connectionless** |
| **Reliable**, ordered, acknowledgments, retransmission | Unreliable, no guarantee |
| Flow & congestion control | None |
| Slower, header 20 bytes | **Faster**, header 8 bytes |
| HTTP, FTP, SMTP, SSH | **DNS, DHCP, VoIP, video streaming, online gaming, SNMP** |

### Important Port Numbers ⭐
| Protocol | Port | | Protocol | Port |
|---|---|---|---|---|
| FTP (data / control) | **20 / 21** | | **HTTP** | **80** |
| **SSH** / SFTP | **22** | | POP3 | **110** |
| **Telnet** | **23** | | IMAP | **143** |
| **SMTP** | **25** (587 submission) | | SNMP | **161/162** |
| **DNS** | **53** | | **HTTPS** | **443** |
| **DHCP** | **67 (server) / 68 (client)** | | RDP | **3389** |
| TFTP | 69 | | MySQL | 3306 |
| LDAP | 389 | | IMAPS / POP3S | 993 / 995 |

- Port range: **0–1023 well-known**, 1024–49151 registered, 49152–65535 dynamic

### Key Protocols
- **DNS (Domain Name System)** — **domain name → IP address** ("phonebook of internet"); port 53 (UDP mostly, TCP for zone transfer)
  - Hierarchy: Root (.) → **TLD** (.com, .in, .gov) → Second-level (example) → subdomain (www)
  - **Records:** **A** (IPv4), **AAAA** (IPv6), **CNAME** (alias), **MX** (mail server), **NS** (name server), **PTR** (reverse lookup IP → name), TXT, SOA
  - Recursive vs Iterative query; DNS cache; threat: DNS spoofing/cache poisoning → **DNSSEC**
- **DHCP (Dynamic Host Configuration Protocol)** — **automatically IP address** + subnet mask + gateway + DNS assign karta hai
  - Process **DORA**: **Discover → Offer → Request → Acknowledge**
  - **Lease time**
- **NAT (Network Address Translation)** — **private IPs ko public IP me translate** (router par); IPv4 shortage ka solution; security bhi
  - Types: Static NAT (1:1), Dynamic NAT, **PAT (Port Address Translation) / NAT overload** — many private → one public (most common, home routers)
- **VLAN (Virtual LAN)** — ek physical switch ko **logically multiple LANs** me baantna; broadcast domain chhota, security, management
  - Standard **IEEE 802.1Q** (VLAN tagging); trunk ports; VLANs ke beech communication ke liye **router / L3 switch** (inter-VLAN routing)
- **IPv6** — **128-bit**, **hexadecimal**, 8 groups of 4 hex digits separated by **colons**
  - e.g., 2001:0db8:0000:0000:0000:ff00:0042:8329 → **2001:db8::ff00:42:8329** (leading zeros hata, `::` ek baar consecutive zeros ke liye)
  - **2¹²⁸** addresses (~3.4 × 10³⁸)
  - Features: no broadcast (**multicast & anycast**), **no NAT needed**, built-in **IPsec**, auto-configuration (**SLAAC**), simplified header (40 bytes fixed)
  - Loopback **::1**; link-local **fe80::/10**
  - Transition: Dual stack, Tunneling, Translation (NAT64)
- **QoS (Quality of Service)** — important traffic (voice, video) ko **priority**; bandwidth, latency, jitter, packet loss manage
  - Techniques: traffic classification/marking (**DSCP**), queuing, traffic shaping/policing
  - Models: Best effort, IntServ (RSVP), **DiffServ**
- **ICMP** — error/diagnostic messages; **ping** (echo request/reply), **traceroute/tracert**
- **ARP** — IP → MAC; **RARP** — MAC → IP
- **Routing protocols:** **RIP** (distance vector, hop count, max 15), **OSPF** (link state, Dijkstra), **EIGRP** (Cisco, hybrid), **BGP** (path vector, **internet ka routing protocol** – between ASes)
- **Email:** **SMTP** (send), **POP3** (download & delete from server), **IMAP** (sync, server par rehta hai)
- **FTP** (file transfer), **SFTP** (over SSH), **TFTP** (trivial, UDP)
- **SSH** (secure remote login) vs **Telnet** (insecure, plain text)
- **SNMP** (network monitoring), **NTP** (time sync, port 123), **LDAP** (directory)

### Useful commands
`ping`, `tracert/traceroute`, `ipconfig` (Windows) / `ifconfig`, `ip a` (Linux), `nslookup`, `dig`, `netstat`, `arp -a`, `route`, `pathping`

## 5. Internet & Web Services

- **Internet** — global public network of networks
- **Intranet** — organisation ka **private** network, internet technologies use karke (sirf employees)
- **Extranet** — intranet ka part jo **authorized outsiders** (partners, suppliers, vendors) ko access diya gaya
- **Web Browser** — client software (Chrome, Firefox, Edge, Safari) — HTML render karta hai; first graphical browser: **Mosaic (1993)**
  - Rendering engines: Blink (Chrome/Edge), Gecko (Firefox), WebKit (Safari)
- **Web Server** — HTTP requests serve karta hai: **Apache, Nginx, IIS, LiteSpeed, Tomcat**
- **Email services** — **MUA** (client – Outlook, Thunderbird), **MTA** (server – transfer), MDA
  - Email format: `user@domain`; attachments via **MIME**
  - Email security: **SPF, DKIM, DMARC** (spoofing rokne ke liye), S/MIME, PGP
  - India govt email: **NIC email (@gov.in / @nic.in)**
- **VPN (Virtual Private Network) — Introduction**
  - Public internet par **encrypted tunnel** — secure remote access, privacy
  - Types: **Remote access VPN** (user → office), **Site-to-site VPN** (office ↔ office)
  - Protocols: **IPsec**, **SSL/TLS VPN**, OpenVPN, **WireGuard**, L2TP/IPsec, PPTP (insecure, obsolete)
  - CERT-In directions (2022) — VPN providers ko user logs 5 saal rakhna

## 6. Emerging Networking Technologies (Overview)
- **IoT (Internet of Things)** — physical devices + sensors + internet; protocols: **MQTT**, **CoAP**, Zigbee, LoRaWAN, NB-IoT, BLE (details → Emerging Tech file)
- **5G Networks** — 3GPP Release 15+; India launch **1 Oct 2022** (IMC, PM Modi)
  - Speed up to **10–20 Gbps** peak, latency **~1 ms**, 1 million devices/km²
  - **3 use cases:** **eMBB** (enhanced Mobile Broadband), **URLLC** (Ultra-Reliable Low-Latency Communication), **mMTC** (massive Machine-Type Communication)
  - Bands: low (<1 GHz), **mid (3.3–3.6 GHz C-band)**, **mmWave (24+ GHz, 26 GHz in India)**
  - Tech: Massive MIMO, beamforming, **network slicing**, small cells, edge computing
  - Modes: NSA (Non-Standalone, 4G core) vs SA (Standalone)
  - India: indigenous 4G/5G stack (BSNL – TCS/C-DOT/Tejas), **Bharat 6G Vision** (March 2023)
- **SDN (Software Defined Networking) — Introduction**
  - **Control plane** (decision – kahan bhejna) ko **data plane** (forwarding) se **alag** karna; centralized **SDN controller** (OpenDaylight, ONOS)
  - Southbound API: **OpenFlow**; Northbound API: apps ke liye
  - Benefits: centralized management, programmability, automation, agility
- **Network Virtualization (Basic)**
  - Physical network resources ko virtual networks me abstract karna — VLAN, VPN, **VXLAN**, virtual switches
  - **NFV (Network Functions Virtualization)** — firewall, router, load balancer jaise functions **software** me commodity servers par (dedicated hardware ki jagah)
  - SDN + NFV = flexible, cost-efficient networks
  - **SD-WAN** — software-defined WAN

## 7. Cellular Technologies
| Gen | Era | Tech | Speed | Feature |
|---|---|---|---|---|
| **1G** | 1980s | **Analog** (AMPS) | 2.4 kbps | Voice only |
| **2G** | 1990s | **Digital – GSM, CDMA** | 64 kbps (GPRS 2.5G ~115 kbps, EDGE 2.75G ~384 kbps) | **SMS, MMS**, digital voice |
| **3G** | 2000s | **UMTS/WCDMA, CDMA2000, HSPA** | 2 Mbps (HSPA+ ~42 Mbps) | Mobile internet, video call |
| **4G** | 2010s | **LTE, LTE-Advanced, WiMAX** | 100 Mbps – 1 Gbps | All-IP, **VoLTE**, HD streaming |
| **5G** | 2020s | **NR (New Radio)** | Up to 10–20 Gbps | IoT, low latency, network slicing |
| **6G** | ~2030 | THz bands | ~1 Tbps (expected) | AI-native, holographic |

- **GSM (Global System for Mobile Communications)** — **TDMA + FDMA**, **SIM card** based, bands 900/1800 MHz; most widely used 2G
  - Architecture: MS (Mobile Station) → BTS → BSC → MSC; HLR, VLR, AuC, EIR databases
- **CDMA (Code Division Multiple Access)** — har user ko unique **code**, same frequency share; spread spectrum; (India me Tata Docomo, Reliance – earlier)
- **Multiple access:** FDMA (1G), TDMA (2G GSM), CDMA (2G/3G), **OFDMA** (4G/5G)
- India: 4G launch 2012 (Airtel, Kolkata); Jio 2016 (VoLTE)
- **IMEI** — 15-digit unique device ID; **Sanchar Saathi** portal (lost phone block – CEIR)

## 8. Common Network Standards
| Standard | Body | Area |
|---|---|---|
| **IEEE 802.3** | IEEE | **Ethernet** (wired LAN) |
| IEEE 802.1Q | IEEE | VLAN tagging |
| IEEE 802.1X | IEEE | Port-based network **authentication** |
| **IEEE 802.11** | IEEE | **Wi-Fi** (WLAN) |
| **IEEE 802.15.1** | IEEE | **Bluetooth** (WPAN) |
| IEEE 802.15.4 | IEEE | **Zigbee** (low-power IoT) |
| **IEEE 802.16** | IEEE | **WiMAX** (WMAN) |
| IEEE 802.5 | IEEE | Token Ring |
| ITU-T, 3GPP | | Telecom, cellular (LTE, 5G) |
| **IETF** | | Internet protocols (**RFCs**) |
| **W3C** | | Web standards (HTML, CSS) |
| **ISO** | | OSI model |
| TEC | India | Telecom Engineering Centre – telecom standards/certification (MTCTE) |
| BIS | India | Bureau of Indian Standards |

- Ethernet speeds: 10BASE-T (10 Mbps), 100BASE-TX (**Fast Ethernet**), 1000BASE-T (**Gigabit**), 10GBASE-T
- Ethernet uses **CSMA/CD** (Collision Detection); Wi-Fi uses **CSMA/CA** (Collision Avoidance)

## 9. Wireless Communication Standards

### Wi-Fi (IEEE 802.11) generations
| Standard | Wi-Fi name | Year | Band | Max speed |
|---|---|---|---|---|
| 802.11b | Wi-Fi 1 | 1999 | 2.4 GHz | 11 Mbps |
| 802.11a | Wi-Fi 2 | 1999 | 5 GHz | 54 Mbps |
| 802.11g | Wi-Fi 3 | 2003 | 2.4 GHz | 54 Mbps |
| **802.11n** | **Wi-Fi 4** | 2009 | 2.4 / 5 GHz | 600 Mbps (**MIMO**) |
| **802.11ac** | **Wi-Fi 5** | 2013 | 5 GHz | ~3.5 Gbps (MU-MIMO) |
| **802.11ax** | **Wi-Fi 6 / 6E** | 2019 / 2020 | 2.4/5 (6E: + **6 GHz**) | ~9.6 Gbps (**OFDMA**) |
| **802.11be** | **Wi-Fi 7** | 2024 | 2.4/5/6 GHz | ~46 Gbps (320 MHz channels, MLO) |

- **2.4 GHz** = zyada range, kam speed, zyada interference; **5 GHz** = kam range, zyada speed
- India ne **6 GHz lower band (5925–6425 MHz)** Wi-Fi ke liye delicense kiya (2025)
- **Wi-Fi security:** **WEP** (broken) → **WPA** (TKIP) → **WPA2** (AES-CCMP) → **WPA3** (2018, SAE – most secure)
- **SSID** = network name

### Other wireless
| Tech | Range | Use |
|---|---|---|
| **Bluetooth** (802.15.1) | ~10 m (Class 2), up to 100 m | Audio, peripherals; **BLE** low energy; 2.4 GHz |
| **NFC** (Near Field Communication) | **~4 cm** | Contactless payment, tap-to-pay (13.56 MHz) |
| **RFID** | cm – meters | **FASTag**, inventory, access cards |
| **Zigbee** (802.15.4) | 10–100 m | Smart home, mesh, low power |
| **Infrared (IrDA)** | Short, line-of-sight | TV remote |
| **LoRaWAN** | **Several km** | Long-range low-power IoT (smart city, agriculture) |
| **NB-IoT / LTE-M** | Cellular | IoT over cellular |
| **Li-Fi** | Room | Data via **light** (LED) — Harald Haas |
| **Satellite** | Global | GPS, VSAT, Starlink/OneWeb; India navigation: **NavIC (IRNSS)** |
| WiMAX (802.16) | ~50 km | Wireless broadband (obsolete mostly) |

---

## 🎯 Practice MCQs

1. GPL kis type ka license? → **Copyleft**
2. Patent grant explicitly kis license me? → **Apache 2.0**
3. UEFI kaunsa partition scheme? → **GPT**; BIOS? → **MBR (2 TB limit)**
4. Parts + labour dono covered → **Comprehensive AMC**
5. Router kis layer par? → **Network (Layer 3)**; Switch? → **Data Link (Layer 2)**
6. Encryption/compression kis OSI layer me? → **Presentation**
7. DNS port? → **53**; HTTPS? → **443**; SSH? → **22**
8. DHCP process? → **DORA**
9. IPv6 address size? → **128-bit**
10. Private IP range kaunsi? → **192.168.x.x / 10.x.x.x / 172.16–31.x.x**
11. /24 subnet me usable hosts? → **254**
12. Mesh topology, 6 nodes, links? → **15**
13. Wi-Fi 6 standard? → **802.11ax**
14. Control plane aur data plane alag → **SDN**
15. GSM kis multiple access par? → **TDMA (+FDMA)**
16. Email receive & server par sync rakhe → **IMAP**
17. Partners ko limited access → **Extranet**
18. TCP handshake? → **SYN, SYN-ACK, ACK**

---

**⏭️ Next:** [09_Data_Analytics_and_Data_Centre.md](09_Data_Analytics_and_Data_Centre.md)
