# B9. Cyber Security & Network Security

> Ye Part B ka sabse bada topic hai. Indian bodies (CERT-In, NCIIPC, I4C) aur laws (IT Act, DPDP Act) zaroor yaad karo.

---

## 1. Cyber Security Fundamentals

### CIA Triad — Information Security ke 3 principles
| Principle | Meaning | Kaise ensure karein | Attack example |
|---|---|---|---|
| **Confidentiality** | Sirf authorized log hi data dekh sakein | **Encryption**, access control, MFA | Eavesdropping, data breach |
| **Integrity** | Data **badla na jaaye** (accurate & complete) | **Hashing**, digital signatures, checksums | Tampering, MITM |
| **Availability** | Authorized users ko zaroorat par data/system mile | Redundancy, backups, **DDoS protection**, HA | **DoS/DDoS**, ransomware |
- Extended: **Authenticity**, **Non-repudiation** (koi apne action se mukar na sake – digital signature), **Accountability** → **Parkerian Hexad** (+ Possession, Utility)
- **AAA:** **Authentication, Authorization, Accounting**

### Key Concepts
- **Asset** — jo protect karna hai (data, systems)
- **Vulnerability** — **kamzori / weakness** (unpatched software, weak password)
- **Threat** — potential danger jo vulnerability ka fayda utha sake (hacker, malware, natural disaster)
- **Exploit** — vulnerability ka fayda uthane wala code/technique
- **Risk = Threat × Vulnerability × Impact** (likelihood × impact)
- **Zero-day** — vulnerability jiska patch abhi tak nahi aaya (vendor ko pata nahi)
- **Attack surface**, **Attack vector**
- **Risk treatment:** **Avoid, Mitigate (reduce), Transfer (insurance), Accept**
- **Defense in Depth** — multiple security layers (physical, network, host, application, data)
- **Principle of Least Privilege (PoLP)** — sirf zaroori access
- **Separation of duties**, **Need-to-know**
- **CVE** (Common Vulnerabilities and Exposures – ID list), **CVSS** (severity score 0–10), CWE
- Threat actors: script kiddies, hacktivists, cybercriminals, insiders, **nation-state (APT – Advanced Persistent Threat)**
- Hackers: **White hat** (ethical), **Black hat** (malicious), **Grey hat** (beech me)

---

## 2. Cyber Threats & Attacks

### Malware (Malicious Software)
| Type | Behaviour |
|---|---|
| **Virus** | Host file se attach, **user action se spread** (file run karne par) |
| **Worm** | **Self-replicating**, network se khud spread — user action nahi chahiye (WannaCry, Stuxnet, ILOVEYOU) |
| **Trojan Horse** | **Legitimate software jaisa dikhta hai**, andar malicious (backdoor) |
| **Ransomware** | Files **encrypt** karke **ransom (fees, often crypto)** maangta hai |
| **Spyware** | Chupke se user activity monitor (Pegasus) |
| **Keylogger** | **Keystrokes record** (passwords chori) |
| **Adware** | Unwanted ads |
| **Rootkit** | Deep system access + **apne aap ko chupata hai** (kernel level) |
| **Backdoor** | Normal authentication bypass ka hidden raasta |
| **Botnet** | Infected devices (**bots/zombies**) ka network, **C&C (Command & Control)** server se control — DDoS, spam (Mirai – IoT botnet) |
| **Logic bomb** | Specific condition/date par trigger |
| **Fileless malware** | Memory me rehta hai, disk par file nahi (PowerShell) |
| **Cryptojacking** | Victim ke device se cryptocurrency mining |
| **RAT** | Remote Access Trojan |

### Ransomware
- Famous: **WannaCry (May 2017)** — Windows SMB vulnerability (**EternalBlue**), 150+ countries; NotPetya (2017); Ryuk; LockBit; **AIIMS Delhi attack (Nov 2022)**
- **Double extortion** — encrypt + data leak ki dhamki
- **RaaS** (Ransomware as a Service)
- Prevention: **offline/immutable backups**, patching, email filtering, least privilege, EDR, user awareness
- Ransom **pay nahi karna** (recommended) — CERT-In ko report

### Phishing & Social Engineering
- **Social engineering** = insaan ko manipulate karke information/access lena (human weakness — "weakest link")
| Attack | Medium / Target |
|---|---|
| **Phishing** | Fake **email** jo bank/company jaisa dikhe → link/attachment |
| **Spear phishing** | **Specific person/organisation** ko targeted |
| **Whaling** | **Senior executives** (CEO, CFO) ko target |
| **Vishing** | **Voice call** (fake bank/KYC call) |
| **Smishing** | **SMS** (fake links) |
| **Pharming** | DNS manipulate karke fake website par redirect |
| **Pretexting** | Fake scenario/identity banake info lena |
| **Baiting** | Infected USB chhod dena |
| **Tailgating / Piggybacking** | Authorized person ke peeche physically andar ghusna |
| **Quid pro quo** | Kuch dene ke badle info |
| **Watering hole** | Target jo website visit karte hain use infect karna |
| **BEC** (Business Email Compromise) | Fake CEO/vendor email se payment fraud |
| **Shoulder surfing** | Kandhe ke upar se password dekhna |
| **Dumpster diving** | Kachre me documents dhoondhna |
- Indian context frauds: **"Digital arrest" scam**, fake KYC, OTP fraud, **SIM swap**, sextortion, fake job/investment scams, UPI collect request fraud

### DoS & DDoS
- **DoS (Denial of Service)** — ek source se system ko flood karke unavailable banana
- **DDoS (Distributed DoS)** — **multiple sources (botnet)** se
- Types: **Volumetric** (UDP flood, ICMP flood, DNS amplification), **Protocol** (**SYN flood** – half-open connections, Ping of Death, Smurf), **Application layer (Layer 7)** (HTTP flood, Slowloris)
- Mitigation: rate limiting, **CDN**, scrubbing centres, WAF, anti-DDoS services (Cloudflare, Akamai), traffic filtering
- **Availability** ko target karta hai

### Password Attacks
| Attack | Method |
|---|---|
| **Brute force** | Har possible combination try |
| **Dictionary attack** | Common words/password list se try |
| **Credential stuffing** | Leaked username-password doosri sites par try (password reuse) |
| **Password spraying** | Ek common password (e.g., "Password@123") bahut saare accounts par |
| **Rainbow table** | Precomputed hash tables → defense: **salting** |
| **Keylogging**, **phishing**, shoulder surfing | |
| **Pass-the-hash** | Hash churakar authenticate |
- Defense: strong passwords, **MFA**, account lockout, **salted hashing (bcrypt, Argon2, PBKDF2)**, CAPTCHA, password managers

### Other Attacks
- **MITM (Man-in-the-Middle)** — communication beech me intercept (public Wi-Fi, ARP spoofing, SSL stripping) → defense: HTTPS/TLS, VPN, HSTS
- **Spoofing** — IP, email, DNS, ARP, caller ID
- **Session hijacking**, **Eavesdropping/Sniffing** (Wireshark)
- **SQL Injection**, **XSS**, **CSRF** (see OWASP section)
- **Supply chain attack** (SolarWinds 2020)
- **Insider threat**, **APT**
- **Evil twin** — fake Wi-Fi access point
- **Juice jacking** — public USB charging ports se data chori

---

## 3. Data & Network Security

### Encryption (Cryptography)
- **Plaintext → (encryption + key) → Ciphertext → (decryption + key) → Plaintext**
| | **Symmetric** | **Asymmetric (Public Key)** |
|---|---|---|
| Keys | **Ek hi key** (shared secret) | **Key pair: public + private** |
| Speed | **Fast** | Slow |
| Problem | **Key distribution** | — |
| Algorithms | **AES** (128/192/256-bit – current standard), DES (56-bit – broken), **3DES**, Blowfish, RC4, ChaCha20 | **RSA**, **ECC** (Elliptic Curve), **Diffie-Hellman** (key exchange), DSA, ElGamal |
| Use | Bulk data encryption | Key exchange, **digital signatures** |
- Asymmetric: **public key se encrypt → private key se decrypt** (confidentiality); **private key se sign → public key se verify** (digital signature)
- **Hybrid** — TLS me asymmetric se session key exchange, phir symmetric (AES) se data
- **TLS/SSL** — HTTPS; SSL deprecated, **TLS 1.2 / 1.3** current
- Encryption: **at rest** (disk – BitLocker, TDE), **in transit** (TLS, VPN), **in use** (confidential computing)
- **End-to-End Encryption (E2EE)** — WhatsApp, Signal (Signal protocol)
- **Post-quantum cryptography** — quantum computers se safe algorithms (NIST 2024: ML-KEM/Kyber, ML-DSA/Dilithium)

### Hashing
- **One-way function** — data → **fixed-length** digest; reverse nahi ho sakta; **Integrity** ke liye
- Same input → same hash; chhota change → bilkul alag hash (**avalanche effect**)
| Algorithm | Output size | Status |
|---|---|---|
| **MD5** | **128-bit** | **Broken** (collisions) |
| **SHA-1** | **160-bit** | **Deprecated** |
| **SHA-256** (SHA-2 family) | **256-bit** | Secure — **Bitcoin** uses |
| SHA-3 | Variable | Secure |
| bcrypt, scrypt, **Argon2** | | Password hashing (slow by design) |
- **Salt** — password ke saath random value → rainbow table attacks fail
- **HMAC** — hash + secret key → integrity + authenticity
- **Encryption vs Hashing vs Encoding:** Encryption reversible with key; Hashing irreversible; Encoding (Base64) reversible without key — **not security**

### IAM / IDAM (Identity & Access Management)
- Right person ko right resource ka right access right time par
- Components: **Identification** (username) → **Authentication** (prove – password, OTP) → **Authorization** (permissions) → **Accountability/Auditing** (logs)
- Features: user provisioning/deprovisioning, **SSO**, MFA, **PAM** (Privileged Access Management – admin accounts), directory services (**Active Directory, LDAP**), federation (SAML, OIDC)
- India: **IDAM** term used in govt (NIC **Jan Parichay**, Aadhaar-based auth)

### Authentication vs Authorization
| Authentication | Authorization |
|---|---|
| **Who are you?** | **What can you do?** |
| Pehle hota hai | Authentication ke baad |
| Password, OTP, biometric | Permissions, roles, ACL |
| Error 401 | Error 403 |

### MFA / 2FA — Authentication Factors
| Factor | Type | Example |
|---|---|---|
| **Something you know** | Knowledge | Password, PIN, security question |
| **Something you have** | Possession | **OTP** (SMS), phone, hardware token, smart card, **authenticator app (TOTP)** |
| **Something you are** | Inherence (biometric) | Fingerprint, face, iris, voice |
| Somewhere you are | Location | GPS, IP |
| Something you do | Behaviour | Typing pattern |
- **2FA** = exactly 2 **different** factors; **MFA** = 2 or more. (Password + PIN = **single factor**, dono "know")
- **Passkeys / FIDO2 / WebAuthn** — passwordless, phishing-resistant
- Biometric errors: **FAR** (False Acceptance Rate), **FRR** (False Rejection Rate), CER (crossover)

### Access Control Models
| Model | Who decides | Example |
|---|---|---|
| **DAC** (Discretionary) | **Owner** of resource | Windows file permissions, Linux chmod |
| **MAC** (Mandatory) | **System/central authority** via **labels** (Top Secret, Secret, Confidential) | Military, govt |
| **RBAC** (Role-Based) | **Role** ke basis par (clerk, manager, admin) | Most organisations |
| **ABAC** (Attribute-Based) | Attributes (user dept, time, location) | Cloud, fine-grained |
| Rule-based | Rules (firewall ACL) | |
- **ACL (Access Control List)**

### Firewalls
- Network traffic ko **predefined rules** ke basis par allow/deny karta hai — trusted (internal) aur untrusted (internet) network ke beech
| Type | Layer | Details |
|---|---|---|
| **Packet filtering** | 3–4 | IP, port, protocol check (stateless) — fast, basic |
| **Stateful inspection** | 3–4 | Connection state track karta hai |
| **Proxy / Application-level gateway** | 7 | Application traffic inspect |
| **NGFW (Next-Generation Firewall)** | 3–7 | **Deep Packet Inspection (DPI)**, IPS, app awareness, user identity, threat intel |
| **WAF (Web Application Firewall)** | 7 | **Web apps** ko SQLi, XSS se bachata hai |
| Host-based vs Network-based | | Windows Defender Firewall vs hardware appliance |
- **DMZ (Demilitarized Zone)** — public-facing servers (web, mail) ke liye alag network segment

### IDS / IPS
| **IDS** (Intrusion Detection System) | **IPS** (Intrusion Prevention System) |
|---|---|
| **Detect + alert** (passive) | **Detect + block** (active, inline) |
| Out-of-band (copy of traffic) | Inline |
- Types: **NIDS/NIPS** (network), **HIDS/HIPS** (host)
- Detection methods: **Signature-based** (known attacks pattern – zero-day miss) vs **Anomaly-based** (baseline se deviation – false positives zyada)
- Tools: **Snort**, Suricata, Zeek, OSSEC
- **Honeypot** — fake vulnerable system attackers ko fasane/study karne ke liye

### VPN — (see Networks file) IPsec (AH – integrity, **ESP – encryption**; Transport & Tunnel mode), SSL VPN

### Endpoint Security
- Laptops, desktops, mobiles, servers (endpoints) ki suraksha
- **Antivirus/Anti-malware**, **EDR** (Endpoint Detection & Response), **XDR** (Extended – endpoint + network + cloud), **MDM** (Mobile Device Management), patch management, device encryption, application whitelisting, USB control, **DLP** (Data Loss Prevention)
- **BYOD** (Bring Your Own Device) policy

### Wi-Fi Security
- **WEP** (broken) → **WPA** (TKIP) → **WPA2** (AES-CCMP, 2004) → **WPA3** (2018, **SAE** – brute force protection, forward secrecy)
- **WPA2-Personal (PSK)** vs **WPA2/3-Enterprise (802.1X + RADIUS)**
- Best practices: SSID default change, strong passphrase, **WPS disable**, guest network separate, router firmware update, MAC filtering (weak), rogue AP detection
- Threats: evil twin, KRACK (WPA2), war driving, deauth attack

### Zero Trust Security
- **"Never trust, always verify"** — network ke andar ho ya bahar, kisi par default trust nahi
- Term: **John Kindervag (Forrester, 2010)**; standard **NIST SP 800-207**
- **Principles:** verify explicitly (har request par identity, device, location check), **least privilege access**, **assume breach**, **micro-segmentation**, continuous monitoring
- **ZTNA** (Zero Trust Network Access) — VPN ka modern alternative
- Old model = "castle-and-moat" (perimeter security)

---

## 4. Security Operations & Incident Management

- **SOC (Security Operations Centre)** — 24×7 team + technology jo threats **monitor, detect, analyze, respond** kare
  - Tiers: L1 (triage/alert monitoring), L2 (investigation), L3 (threat hunting, advanced)
- **SIEM (Security Information and Event Management)** — saare sources (firewall, servers, apps) ke **logs collect + correlate + analyze + alert** — real-time
  - Tools: **Splunk**, IBM QRadar, Microsoft Sentinel, ArcSight, ELK/Elastic, Wazuh
- **SOAR** (Security Orchestration, Automation and Response) — playbooks se automated response
- **Threat Intelligence** — IoCs (Indicators of Compromise: malicious IPs, hashes, domains)

### Incident Response (NIST SP 800-61 — 4 phases)
1. **Preparation** (IR plan, team – CSIRT, tools)
2. **Detection & Analysis**
3. **Containment, Eradication & Recovery**
4. **Post-Incident Activity** (lessons learned)
- **SANS 6 steps:** **P**reparation → **I**dentification → **C**ontainment → **E**radication → **R**ecovery → **L**essons learned ("**PICERL**")
- **India: CERT-In ko cyber incidents 6 hours ke andar report karna mandatory** (CERT-In Directions, **28 April 2022**); logs **180 days** India me maintain; NTP sync with NIC/NPL servers

### Digital Forensics
- Digital evidence ko **identify, preserve, collect, analyze, present** (court me admissible)
- Process: **Identification → Preservation → Collection/Acquisition → Examination → Analysis → Reporting/Presentation**
- **Chain of custody** — evidence kisne, kab handle kiya ka record (integrity ke liye zaroori)
- **Write blocker** (original evidence modify na ho), **forensic imaging** (bit-by-bit copy), **hash verification** (MD5/SHA-256)
- **Order of volatility:** CPU registers/cache → RAM → network state → disk → backups (most volatile pehle collect)
- Types: computer, network, mobile, memory, cloud, email forensics
- Tools: **EnCase, FTK**, Autopsy/Sleuth Kit, Volatility (memory), Cellebrite (mobile), Wireshark
- India: **Section 79A IT Act** — Examiner of Electronic Evidence; **BSA 2023 (Section 63)** – electronic records admissibility (earlier Evidence Act Section 65B); **CFSL**, **NFSU (National Forensic Sciences University – Gandhinagar, Gujarat, 2020)**

### VAPT (Vulnerability Assessment & Penetration Testing)
| **Vulnerability Assessment (VA)** | **Penetration Testing (PT)** |
|---|---|
| Vulnerabilities **identify & list** karna | Vulnerabilities ko **actually exploit** karke impact dikhana |
| Automated scanning, broad | Manual + automated, deep |
| "What could be exploited?" | "What can an attacker actually do?" |
| Tools: **Nessus, OpenVAS, Qualys**, Nikto | **Metasploit, Burp Suite**, Nmap, sqlmap |
- **PT types:** **Black box** (koi info nahi), **White box** (full info – code, architecture), **Grey box** (partial)
- External vs internal, network/web app/mobile/wireless/social engineering
- **Red team** (attack), **Blue team** (defend), **Purple team** (dono milke)
- **Bug bounty** programs
- India: **CERT-In empanelled auditors** se security audit karwana govt websites ke liye zaroori; **STQC**

### Ethical Hacking (Basics)
- **Authorized** hacking — written permission ke saath, weaknesses report karna
- **5 Phases:** 1. **Reconnaissance** (footprinting – passive/active info gathering) → 2. **Scanning** (ports, services – **Nmap**) → 3. **Gaining access** (exploit) → 4. **Maintaining access** → 5. **Covering tracks** (ethical hacker report karta hai, tracks cover nahi karta — **Reporting**)
- Certifications: **CEH** (EC-Council), OSCP, CompTIA Security+/PenTest+, CISSP, CISA, CISM
- Tools: **Kali Linux**, Nmap, Wireshark, Metasploit, Burp Suite, John the Ripper, Hydra, Aircrack-ng

---

## 5. Cyber Security Governance (India) ⭐

| Organisation | Full form | Under | Role |
|---|---|---|---|
| **CERT-In** | Indian Computer Emergency Response Team | **MeitY** | **National nodal agency for cyber security incident response** (Sec **70B** IT Act); est. **2004**; advisories, vulnerability notes, audits empanelment |
| **NIC-CERT** | NIC Computer Emergency Response Team | **NIC (MeitY)** | NIC ke govt networks/infrastructure (NICNET) ke incidents detect, respond, prevent; est. **2017** |
| **NCIIPC** | National Critical Information Infrastructure Protection Centre | **NTRO** (under **PMO/NSA**) | **Critical Information Infrastructure (CII)** protection — power, banking, telecom, transport, govt, strategic (Sec **70A** IT Act); est. **2014** (notified Jan 2014) |
| **NCCC** | National Cyber Coordination Centre | CERT-In / MeitY | **Real-time cyberspace monitoring**, situational awareness, coordinate agencies; operational **2017** |
| **CSK** | **Cyber Swachhta Kendra** (Botnet Cleaning & Malware Analysis Centre) | CERT-In / MeitY | **Free bot removal tools**, botnet detection & cleaning; launched **Feb 2017**; website csk.gov.in |
| **I4C** | **Indian Cyber Crime Coordination Centre** | **MHA** (Ministry of Home Affairs) | Cyber crime ko coordinated tareeke se tackle; approved **Oct 2018**, inaugurated **Jan 2020**; **National Cyber Crime Reporting Portal – cybercrime.gov.in**; **Helpline 1930**; CyTrain (training), Samanvaya platform; **Cyber Commandos** |
| **Cyber Surakshit Bharat** | — | **MeitY** (with industry, NeGD) | Launched **Jan 2018** — govt departments ke **CISOs** (Chief Information Security Officers) aur IT staff ki **training & awareness**; first PPP model in cyber security |
| **NCSC** | National Cyber Security Coordinator | **NSCS (PMO)** | Top-level national coordination |
| DSCI | Data Security Council of India | NASSCOM | Industry body for data protection |
| Sectoral CERTs | CERT-Fin, CERT-Power... | | Sector-specific |

### National Cyber Security Frameworks (India)
- **National Cyber Security Policy 2013** (see below)
- **Crisis Management Plan (CMP)** for countering cyber attacks & cyber terrorism (CERT-In)
- **CISO** appointment mandatory in govt ministries/departments (MeitY guidelines)
- **Cyber Security Guidelines for Govt Entities (CERT-In, 2023)**
- **RBI Cyber Security Framework** for banks (2016), **SEBI CSCRF** (2024)
- **Cyber Security Audit** (CERT-In empanelled auditors)
- **National Cyber Security Strategy** (draft)
- Gujarat: Gujarat Police **Cyber Crime Cells** (har district), **NFSU – National Forensic Sciences University (Gandhinagar)**, GIL ke through govt ka security audit. *(Gujarat ki latest cyber policy/projects current affairs se verify karo.)*

---

## 6. Cyber Laws & Compliance ⭐

### Information Technology Act, 2000
- Passed **9 June 2000**, **in force 17 October 2000**; based on **UNCITRAL Model Law on Electronic Commerce (1996)**
- **India ka pehla cyber law**; **e-commerce, digital signatures, electronic records** ko legal recognition; cyber crimes define
- **Major amendment: IT (Amendment) Act 2008** (in force 2009) — Sec 66A, 66F (cyber terrorism), 43A, 69, 70B jode
- **Originally 94 sections, 13 chapters, 4 schedules**

| Section | Subject |
|---|---|
| **Sec 3** | Authentication of electronic records (digital signature) |
| **Sec 3A** | Electronic signature |
| **Sec 4** | Legal recognition of electronic records |
| Sec 17–34 | **Controller of Certifying Authorities (CCA)** — licenses CAs |
| **Sec 43** | Damage to computer system (civil – compensation) |
| **Sec 43A** | Body corporate ki negligence se data leak → compensation (now replaced by DPDP Act) |
| **Sec 65** | **Tampering with source code** (3 yrs / ₹2 lakh) |
| **Sec 66** | **Hacking / computer-related offences** (3 yrs / ₹5 lakh) |
| ~~Sec 66A~~ | Offensive messages — **struck down by Supreme Court in Shreya Singhal v. Union of India (2015)** |
| Sec 66B | Receiving stolen computer resource |
| **Sec 66C** | **Identity theft** (password, digital signature misuse) |
| **Sec 66D** | **Cheating by personation** using computer (online fraud) |
| **Sec 66E** | **Violation of privacy** (private images capture/publish) |
| **Sec 66F** | **Cyber terrorism** — **life imprisonment** |
| **Sec 67** | Publishing **obscene** material electronically |
| Sec 67A | Sexually explicit material |
| Sec 67B | **Child sexual abuse material** |
| Sec 69 | Govt power to **intercept, monitor, decrypt** |
| **Sec 69A** | Govt power to **block websites/apps** (e.g., 2020 TikTok/Chinese apps ban) |
| Sec 69B | Monitor traffic data for cyber security |
| **Sec 70** | **Protected systems** |
| **Sec 70A** | **NCIIPC** — national nodal agency for CII |
| **Sec 70B** | **CERT-In** — national agency for incident response |
| Sec 72 | Breach of confidentiality & privacy |
| **Sec 79** | **Intermediary safe harbour** (due diligence ke saath liability se protection) |
| Sec 79A | Examiner of electronic evidence |
| Sec 80 | Police power (Inspector rank) to search |
- **IT (Intermediary Guidelines and Digital Media Ethics Code) Rules, 2021** — social media: grievance officer, **chief compliance officer**, traceability (significant SSMIs: 50 lakh+ users), takedown timelines; baad ke amendments me **synthetically generated content (deepfakes)** ki labelling par focus *(latest status current affairs se check karo)*
- **Cyber Appellate Tribunal** → merged with **TDSAT** (2017)
- **Digital India Act** — proposed replacement of IT Act (draft stage)

### Digital Personal Data Protection (DPDP) Act, 2023
- Passed **August 2023** (Presidential assent **11 Aug 2023**); background: **Puttaswamy judgment 2017** (privacy = fundamental right under Art 21), **Justice B.N. Srikrishna Committee (2018)**
- **DPDP Rules, 2025** notified **November 2025** (phased implementation — most obligations ~18 months baad)
- **Applies to:** **digital personal data** (online collected ya offline collected phir digitized), India me processing + India ke logon ko goods/services dene ke liye bahar processing
- **Key terms:**
  - **Data Principal** — jiska data hai (individual); bachche ke case me parent/guardian
  - **Data Fiduciary** — jo processing ka purpose & means decide kare (company/govt)
  - **Significant Data Fiduciary (SDF)** — high volume/sensitive → **DPO (Data Protection Officer)** in India, independent data auditor, **DPIA**
  - **Data Processor** — fiduciary ki taraf se process kare
  - **Consent Manager** — consent manage karne ka registered platform
- **Principles:** lawful, fair, transparent; purpose limitation; data minimisation; accuracy; storage limitation; security safeguards; accountability
- **Consent:** **free, specific, informed, unconditional, unambiguous**, clear affirmative action; **withdraw** kar sakte hain; notice in clear language (English + 22 scheduled languages option)
- **Legitimate uses** (consent ke bina) — voluntarily provided data, state functions/subsidies, legal obligations, medical emergency, employment, etc.
- **Rights of Data Principal:** access information, **correction & erasure**, **grievance redressal**, **nominate** (death/incapacity ke case me)
- **Duties of Data Principal** — false info/frivolous complaint nahi (penalty up to **₹10,000**)
- **Children (< 18 years):** **verifiable parental consent**; tracking, behavioural monitoring, targeted ads **prohibited**
- **Personal data breach** → **Data Protection Board** aur affected Data Principals ko **inform karna zaroori**
- **Cross-border transfer:** allowed **except countries notified (blacklist)** by Central Govt
- **Data Protection Board of India (DPBI)** — adjudicatory body (digital office); appeals → **TDSAT**
- **Penalties:** maximum **₹250 crore** per instance (failure of reasonable security safeguards → data breach); breach not notified / children's obligations → up to ₹200 crore
- **Exemptions:** govt agencies (sovereignty, security, public order), research/archiving/statistics, etc.
- Sec 43A of IT Act **omit** ho gaya

### National Cyber Security Policy, 2013
- Released **July 2013** by **DeitY (now MeitY)**
- **Vision:** secure & resilient cyberspace for citizens, businesses & government
- **Key objectives:**
  - **5 lakh cyber security professionals** train karna in 5 years
  - **24×7 NCIIPC** for critical infrastructure protection
  - National & sectoral CERTs
  - **CISO** in every organisation
  - Indigenous security technologies, testing infrastructure
  - Public-private partnership
  - Global best practices — **ISO 27001**
- New **National Cyber Security Strategy** under preparation (NSCS)

### International Cyber Security Frameworks
| Framework | By | About |
|---|---|---|
| **ISO/IEC 27001** | ISO/IEC | **ISMS (Information Security Management System)** — certifiable standard; latest **2022** (93 controls in Annex A, 4 themes) |
| ISO/IEC 27002 | | Controls guidance |
| ISO/IEC 27701 | | Privacy (PIMS) |
| ISO 22301 | | Business continuity |
| **NIST Cybersecurity Framework (CSF)** | **NIST (USA)** | **CSF 2.0 (Feb 2024)** — 6 functions: **Govern, Identify, Protect, Detect, Respond, Recover** (v1.1 me 5 the – Govern naya) |
| **GDPR** | **European Union** | General Data Protection Regulation — **effective 25 May 2018**; fines up to **€20 million or 4% global turnover** |
| **Budapest Convention** | Council of Europe (2001) | **First international treaty on cybercrime** — **India member nahi hai** |
| **UN Convention against Cybercrime** | UN | Adopted Dec 2024 (UNGA) |
| PCI DSS | Card industry | Payment card data security |
| HIPAA | USA | Health data |
| SOC 2 | AICPA | Service organisations |
| CIS Controls | CIS | 18 prioritized controls |
| COBIT | ISACA | IT governance |
| MITRE ATT&CK | MITRE | Adversary tactics & techniques knowledge base |
| Tallinn Manual | NATO CCDCOE | International law applied to cyber warfare |

---

## 7. Cyber Security Best Practices

- **IAM** — least privilege, regular access review, MFA, deprovision on exit, PAM for admins
- **Password Management:**
  - Minimum **12+ characters**, mix (upper, lower, number, special), passphrases
  - **Same password reuse mat karo**, password manager use karo
  - MFA enable, default passwords change
  - NIST 800-63B: periodic forced change ki zaroorat nahi (compromise par change), breached-password check
- **Email & Internet Security:** unknown links/attachments mat kholo, sender verify, **SPF/DKIM/DMARC**, spam filters, HTTPS sites, browser updates, pop-up/ad blockers
- **Secure Remote Access:** VPN / ZTNA, MFA, RDP internet par expose mat karo, jump servers/bastion hosts, session timeout
- **Mobile Security:** apps sirf official store se, app permissions check, screen lock/biometric, OS updates, remote wipe, public Wi-Fi avoid, **MDM**; India: **Sanchar Saathi / CEIR** (lost/stolen phone block), **Chakshu** (suspected fraud communication report)
- **Cyber Hygiene:** regular patching/updates, antivirus, backups (3-2-1), strong passwords, logout, USB caution, data classification, secure disposal
- **Security Awareness:** regular training, phishing simulations, posters; India: **ISEA (Information Security Education & Awareness)** project (MeitY), **Cyber Jagrookta Diwas** (har mahine pehla Wednesday), **National Cyber Security Awareness Month – October**, Cyber Dost (MHA)
- **KPI (Key Performance Indicators) in security:** **MTTD** (Mean Time To Detect), **MTTR** (Mean Time To Respond/Recover), number of incidents, % patched systems, phishing click rate, % users trained, vulnerability closure time, compliance score; **KRI** (Key Risk Indicators)
- **Digital Certificates:** see PKI below

### Data Centre Security
- **Physical:** perimeter fencing, guards, **biometric access**, mantraps, CCTV, visitor logs, cage/rack locks
- **IAM** — role-based, MFA for admins, PAM
- **Encryption (basic)** — at rest, in transit, key management (**HSM – Hardware Security Module**, KMS)
- **Network Security Fundamentals** — segmentation (VLAN, micro-segmentation), firewalls, IDS/IPS, DMZ, NAC
- **Zero Trust Architecture (overview)**
- **Monitoring, Logging & Auditing** — centralized logs (SIEM), log retention (CERT-In: **180 days**), audit trails, file integrity monitoring, regular security audits (ISO 27001, CERT-In)

---

## 8. OWASP Top 10, Secure Coding, PKI

### OWASP Top 10 — **2021** (web application security risks)
| # | Risk | Short note |
|---|---|---|
| **A01** | **Broken Access Control** | #1 risk — users ko unauthorized data/functions access (IDOR, privilege escalation) |
| **A02** | **Cryptographic Failures** | (earlier "Sensitive Data Exposure") — weak/no encryption |
| **A03** | **Injection** | **SQL injection**, command injection, LDAP; **XSS bhi ab isi me** |
| A04 | **Insecure Design** | Design level flaws (new in 2021) |
| A05 | **Security Misconfiguration** | Default configs, open cloud storage, verbose errors (XXE included) |
| A06 | **Vulnerable & Outdated Components** | Old libraries (Log4Shell – Log4j 2021) |
| A07 | **Identification & Authentication Failures** | Weak passwords, session issues |
| A08 | **Software & Data Integrity Failures** | Insecure CI/CD, unsigned updates, insecure deserialization (new) |
| A09 | **Security Logging & Monitoring Failures** | Attacks detect nahi hote |
| A10 | **Server-Side Request Forgery (SSRF)** | Server ko internal resources par request bhejne ke liye trick (new) |
- **OWASP** = **Open Worldwide (earlier Web) Application Security Project** — non-profit
- (Note: OWASP ne **Top 10:2025** bhi release kiya hai — Broken Access Control still #1; "Software Supply Chain Failures" aur "Mishandling of Exceptional Conditions" naye categories. Exam me mostly **2021** list poochi jaati hai.)
- **SQL Injection:** `' OR '1'='1` → login bypass. **Prevention: Parameterized queries / Prepared statements**, input validation, ORM, least privilege DB account, WAF
- **XSS (Cross-Site Scripting):** malicious **JavaScript** inject → victim ke browser me chalta hai (cookie theft). Types: **Stored**, **Reflected**, **DOM-based**. Prevention: **output encoding/escaping**, input validation, **CSP (Content Security Policy)**, HttpOnly cookies
- **CSRF (Cross-Site Request Forgery):** logged-in user se unke bina jaane request karwana. Prevention: **anti-CSRF tokens**, SameSite cookies
- **IDOR** (Insecure Direct Object Reference) — URL me id badal ke doosre ka data

### Secure Coding Practices (OWASP Secure Coding Checklist)
- **Input validation** (whitelist/allow-list approach, server-side bhi)
- **Output encoding**
- **Parameterized queries** (no string concatenation in SQL)
- Authentication & password management (hashed + salted)
- Session management (secure, HttpOnly, SameSite cookies; timeout; regenerate session ID after login)
- Access control checks server side
- **Error handling** — generic error messages, stack trace user ko mat dikhao
- **No hard-coded secrets** (vault use karo)
- Least privilege, secure defaults, **fail securely**
- Logging (sensitive data log mat karo)
- Dependency management (SCA), code review, SAST/DAST
- Cryptography: standard libraries, no custom crypto

### PKI (Public Key Infrastructure) & Digital Certificates
- **PKI** = roles, policies, hardware, software jo **digital certificates create, manage, distribute, revoke** karte hain
- **Components:**
  - **CA (Certificate Authority)** — certificates **issue & sign** karta hai (trusted third party)
  - **RA (Registration Authority)** — identity **verify** karta hai, CA ko forward
  - **Certificate repository / directory**
  - **CRL (Certificate Revocation List)** / **OCSP (Online Certificate Status Protocol)** — revoked certs check
  - Root CA → Intermediate CA → End-entity certificate (**chain of trust**)
- **Digital Certificate** = public key + owner identity ko CA ke digital signature se bind karta hai; standard **X.509**
  - Contents: version, serial number, **subject (owner)**, **issuer (CA)**, **validity period**, **public key**, signature algorithm, **CA's digital signature**, extensions
  - Types: **SSL/TLS** (DV – Domain Validated, OV – Organisation Validated, **EV – Extended Validation**), code signing, email (S/MIME), client certificates, **Wildcard** (*.example.com), SAN/multi-domain
- **Digital Signature** — hash of message ko **sender ki private key** se encrypt; receiver sender ki **public key** se verify → **Authentication + Integrity + Non-repudiation** (confidentiality nahi)
- **India:**
  - **CCA (Controller of Certifying Authorities)** — under **MeitY**, IT Act Sec 17; **Root Certifying Authority of India (RCAI)** operate karta hai (est. 2000)
  - Licensed CAs: **eMudhra**, (n)Code Solutions (GNFC – Gujarat), NSDL, Capricorn, IDRBT, Safescrypt, etc.
  - **DSC (Digital Signature Certificate) classes:** **Class 3** (high assurance — e-tendering, MCA, income tax); Class 2 discontinued (2021); **DGFT** etc.
  - USB **e-token** (crypto token) me DSC store
  - **eSign** — Aadhaar-based online electronic signature (no token needed)

### Security Awareness Lifecycle
1. **Assess** — current awareness level, risks, gaps (surveys, phishing tests)
2. **Plan / Design** — goals, audience, topics, channels
3. **Develop** — content (videos, modules, posters)
4. **Implement / Deliver** — training sessions, e-learning, campaigns
5. **Measure / Evaluate** — metrics (phishing click rate, quiz scores, incident reports)
6. **Improve / Reinforce** — continuous refresh, feedback → repeat
- Awareness → Training → Education (NIST SP 800-50 model)
- Security culture banana — sirf one-time training nahi, continuous

---

## 🎯 Practice MCQs

1. Hashing CIA me kis principle ke liye? → **Integrity**
2. DDoS kis principle par attack? → **Availability**
3. Self-replicating without user action → **Worm**
4. CEO ko target phishing → **Whaling**; SMS se → **Smishing**; Voice → **Vishing**
5. Rainbow table se bachav → **Salting**
6. AES kaunsa encryption? → **Symmetric**; RSA → **Asymmetric**
7. SHA-256 output size → **256 bits**; MD5 → **128 bits**
8. Digital signature verify kis key se? → **Sender ki public key**
9. Password + OTP → **2FA** (know + have)
10. Role ke basis par access → **RBAC**
11. IDS vs IPS — block kaun karta hai? → **IPS**
12. "Never trust, always verify" → **Zero Trust**
13. Logs correlate karke real-time alert → **SIEM**
14. CERT-In ko incident report karna — kitne ghante me? → **6 hours**
15. CERT-In kis section ke under? → **70B**; NCIIPC? → **70A**
16. Cyber crime helpline number → **1930**; portal → **cybercrime.gov.in**
17. I4C kis ministry ke under? → **MHA**
18. Cyber Swachhta Kendra kaam → **Botnet cleaning & malware analysis**
19. Section 66A kis case me struck down? → **Shreya Singhal (2015)**
20. Cyber terrorism section → **66F**; Identity theft → **66C**
21. IT Act kab lagu hua? → **17 October 2000**
22. DPDP Act max penalty → **₹250 crore**
23. DPDP Act me "Data Principal" → **Jiska data hai (individual)**
24. OWASP Top 10 (2021) me #1 → **Broken Access Control**
25. SQL injection ka best prevention → **Parameterized queries**
26. Certificate standard → **X.509**
27. NIST CSF 2.0 me naya function → **Govern**
28. Budapest Convention me India member? → **Nahi**
29. GDPR kab lagu? → **25 May 2018**
30. National Cyber Security Policy → **2013**, 5 lakh professionals target

---

**⏭️ Next:** [11_eGovernance_and_IT_Initiatives.md](11_eGovernance_and_IT_Initiatives.md)
