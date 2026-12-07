Week 8 covers network security: networking fundamentals (components, topologies, network types, the OSI model, protocols and RFCs, the TCP handshake), network vulnerabilities and threats, how networks are attacked (recon, DoS/DDoS, ping of death, SYN floods, TTL floods, Smurf attacks, man-in-the-middle, spoofing, tunneling, session hijacking), and how to protect a network.

*Sources: Mod 9 – Network Security (slides, PDF); Network Security (slides, PowerPoint, Chapter 9 of* The InfoSec Handbook*); my existing Week 8 notes.*

## Contents

1. [Networking Fundamentals](#1-networking-fundamentals)
   - [Networking Components](#networking-components)
   - [Network Topologies](#network-topologies)
   - [Network Types](#network-types)
   - [The OSI Model](#the-osi-model)
   - [Protocols & RFCs](#protocols--rfcs)
   - [The TCP 3-Way Handshake](#the-tcp-3-way-handshake)
2. [Network Security Terms](#2-network-security-terms)
3. [Network Vulnerabilities](#3-network-vulnerabilities)
4. [Network Threats](#4-network-threats)
5. [How Networks Are Attacked](#5-how-networks-are-attacked)
   - [Reconnaissance](#reconnaissance)
   - [DoS vs. DDoS](#dos-vs-ddos)
   - [Ping of Death](#ping-of-death)
   - [SYN Floods](#syn-floods)
   - [TTL Floods](#ttl-floods)
   - [Applying Network Knowledge: Smurf Attacks](#applying-network-knowledge-smurf-attacks)
   - [Adversary-in-the-Middle (AITM / MITM)](#adversary-in-the-middle-aitm--mitm)
   - [Spoofing, Tunneling & Session Hijacking](#spoofing-tunneling--session-hijacking)
6. [How to Protect a Network](#6-how-to-protect-a-network)
7. [Sources & Credits](#7-sources--credits)

---

# 1. Networking Fundamentals

**Why do we need network security?** Network security is in every single industry and is one of the most essential parts of an organization's cybersecurity. Networking also connects to lots of other courses and capstones, and it's a **target-rich environment for interview questions!**

**Networking: Level 1.** Before the new terms and tech, keep in mind:

- At its simplest, networking is just **1s and 0s (via electricity, light, or radio) between 2+ devices**, going to someplace, from someplace.
- Data without networking is data that isn't moving. The modern buzz phrase is **data in transit.**
- This is the essence of **client-server architecture.**

<img src="images/week-8/example-home-network.png" alt="Example home network: a router connecting a tablet, phone, laptop, external drive and the internet" width="420">

*A possible example of your network: a router connecting your laptop, phone, tablet, storage, and the Internet.*

## Networking Components

| Component | Meaning |
| --- | --- |
| **Data** (message) | What is being sent |
| **Host** (sender/client) | Where the data is sent **from** |
| **Receiver** (server) | Where the data **goes** |
| **Medium** | How the data is transmitted: **wired** (copper Ethernet, fiber) or **wireless** (Wi-Fi, Bluetooth, cellular) |
| **Protocol** | A set of rules that standardizes how devices communicate |

## Network Topologies

<img src="images/week-8/bus-ring-star-topologies.png" alt="Bus topology with computers on one shared cable, ring topology with computers around a circular network, and star topology with computers connected to one central device" width="500">

<img src="images/week-8/mesh-topology.png" alt="Mesh topology: computers each connected to several others with redundant links" width="380"> <img src="images/week-8/star-ring-hybrid-topology.png" alt="Star-ring hybrid topology: a star of computers around a router, connected to a ring of computers" width="400">

| Topology | How it works | Pros | Cons |
| --- | --- | --- | --- |
| **Bus** | One single cable that all data travels through | Cheap and simple | One cable break takes down everything; everyone sees all traffic |
| **Ring** | The network wraps around in a circle, with traffic flowing in one direction | Orderly, predictable traffic | One failed device or link can break the ring |
| **Star** | A single central device (switch) centralizes traffic | Easy to manage; one cable failure only affects one device | The central device is a single point of failure |
| **Mesh** | Redundant connections between devices | Very reliable; many paths | Expensive, with lots of cabling |
| **Hybrid** | A combination of multiple topologies | Flexible; fits real-world needs | More complex |

*The slide asks: what are the pros and cons of each?* The pros and cons columns are my answers. Most modern LANs are **star** (everything plugs into switches), while the Internet itself is closer to a **mesh**.

## Network Types

| Type | Name | Example |
| --- | --- | --- |
| **PAN** | Personal Area Network | A Bluetooth connection (phone to earbuds) |
| **LAN** | Local Area Network | PC1 to PC2; a home or office network |
| **MAN** | Metropolitan Area Network | The entire city of Burlington |
| **WAN** | Wide Area Network | Multiple LANs connected together; the Internet is the biggest WAN |

## The OSI Model

<img src="images/week-8/osi-model.png" alt="The OSI model's seven layers drawn as colored bands of a network cable, with example protocols for each layer" width="560">

| # | Layer | What it does | Example protocols & tech (from the diagram) |
| --- | --- | --- | --- |
| 7 | **Application** | Network process to application | DNS, HTTP, P2P, email (POP, SMTP), Telnet, FTP |
| 6 | **Presentation** | Data representation and encryption | HTML, DOC, JPEG, MP3, AVI |
| 5 | **Session** | Interhost communication; setting up sessions | Sockets, SIP, RTP, RPC |
| 4 | **Transport** | End-to-end connections and reliability | TCP, UDP, SCTP, SSL, TLS |
| 3 | **Network** | Path determination and **logical addressing** (IP) | IP, IPsec, ICMP, IGMP, OSPF |
| 2 | **Data link** | **Physical addressing** (MAC) | Ethernet, 802.11 (Wi-Fi), MAC/LLC, VLAN, ATM, PPP, Token Ring, ARP |
| 1 | **Physical** | Media, signal, and binary transmission | RS-232, RJ45, 100BASE-TX, DSL, 802.11 radio |

**Memory trick (layer 1 → 7):** *"**P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way."*

> **Note:** The memory trick is mine. The OSI model is a **teaching model**; real networks run on the simpler **TCP/IP model** (four layers, shown in [Week 1](Week-1-‐-Introductions#4-a-quick-evolution-of-computer--information-security)). Some protocols don't fit neatly into one layer. For example, TLS is often placed between layers 4 and 7.

## Protocols & RFCs

**How do I level up in protocols? RFCs: Requests for Comments.**

- Published by the **Internet Engineering Task Force (IETF).**
- Essentially the **technical specification documents** for protocols. TCP, for example, is defined in an RFC.
- Yes, they can get deep, but this is the path to mastering tech. *Plus, you can wow your friends with your newfound knowledge! :)*

**FYI: start mastering protocols!** Use flash cards, build your own Kahoot, or use a whiteboard. For each protocol, learn its:

1. **Name**
2. **RFC #**
3. **Default port number**
4. **TCP or UDP**
5. **Purpose:** what it does, summed up in 5 sentences using its keywords

*Target 2 protocols a week, and you'll have ~30 by the end of a semester.*

| Protocol | RFC # (from the slide) | Default port | TCP/UDP | Purpose |
| --- | --- | --- | --- | --- |
| **HTTP** | 2616 | 80 | TCP | Transfers web pages, **unencrypted** |
| **HTTPS** | 2818 | 443 | TCP | HTTP over **TLS**, encrypted |
| **DNS** | 1035 | 53 | **UDP** (TCP for large replies) | Translates names like `champlain.edu` into IP addresses |
| **SSH** | 4253 | 22 | TCP | Encrypted remote command-line login |
| **SMTP** | 5321 | 25 | TCP | Sends email between mail servers |

| | TCP | UDP |
| --- | --- | --- |
| **Delivery** | **Guaranteed**, in order, with retransmission | **Not guaranteed**; "fire and forget" |
| **Speed** | Slower (more overhead) | **Faster** |
| **Connection** | Sets up a connection first (3-way handshake) | No connection setup |
| **Used for** | Web, email, file transfers, SSH | DNS lookups, streaming, gaming, VoIP |

> **Modern note:** RFC 2616 (HTTP/1.1) and RFC 2818 (HTTPS) have been **replaced**. HTTP is now defined in **RFC 9110** (semantics) and RFC 9112 (HTTP/1.1), from 2022, and HTTPS is covered in RFC 9110 too. RFC 1035 (DNS), RFC 4253 (SSH transport), and RFC 5321 (SMTP) are still current. Also, **HTTP/3** runs over **QUIC**, which uses **UDP**, not TCP. *(See [rfc-editor.org](https://www.rfc-editor.org) to look any RFC up.)*

## The TCP 3-Way Handshake

The 3-way handshake **establishes connection-based communication** between devices:

<img src="images/week-8/tcp-three-way-handshake.png" alt="TCP three-way handshake between a client at 10.0.0.2 and a server at 10.0.0.3: SYN, then SYN/ACK, then ACK, after which the connection is established" width="550">

| Step | Sender | Packet | Meaning |
| --- | --- | --- | --- |
| 1 | PC-1 (client) | **SYN** | "I'd like to connect." (synchronize) |
| 2 | PC-2 (server) | **SYN/ACK** | "OK, I'm open for a connection." (synchronize + acknowledge) |
| 3 | PC-1 (client) | **ACK** | "Great, let's go." The connection begins. |

**SYN → SYN/ACK → ACK.** *(This matters for the SYN flood attack below.)*

---

# 2. Network Security Terms

*Of course, the more devices connected, the more issues we get.*

| Term | Meaning | Examples |
| --- | --- | --- |
| **Vulnerability** | An inherent **weakness** in the network or its devices | Switches, routers, servers, security devices, the protocols themselves |
| **Threat** | **What can go wrong** if vulnerabilities are exploited or assets are attacked | Data theft, unauthorized access or modification |
| **Attack** | An **unauthorized action** meant to damage, hinder, or breach the security of a network | DoS, MITM, spoofing |

---

# 3. Network Vulnerabilities

Network vulnerabilities fall into three groups: **weak policies, weak technology,** and **weak configurations.** They can be in networking devices, security devices, protocols, policies, or configurations.

### Weak policies

| Weakness | What can go wrong? |
| --- | --- |
| **No written security policy** | No enforcement of security across the organization, leading to incidents. Mistakes from ignorance compromise security, and intentional malicious acts can be disguised as ignorance. |
| **No policy for hardware/software installations or updates** | Unauthorized installations lead to stolen information, malware infections, and personal misuse of the network. Unapproved changes make the network unstable and attack-prone, and can eventually crash it. |
| **No disaster recovery or business continuity plans** | Confusion during a disaster; it isn't handled well, leading to reputation, business, or customer loss |
| **No incident response team** | Can't handle security incidents or a crisis, and sometimes makes the situation worse instead of solving it |
| **No policy on use of official assets** | Misuse of official assets, reputation loss, productivity loss, malware infection |
| **No policy on teleworking / working from home** | Personal machines connecting to the network, leading to data theft or infecting the office network |

### Weak technology

| Weakness | Description |
| --- | --- |
| **TCP/IP applications and protocols** | HTTP, FTP, SNMP, SMTP, TCP, IP, and DNS work as their standards say, but those standards have **inherent limitations** that can be exploited (many were designed without security, like sending data in plain text) |
| **Operating systems** | Windows, macOS, UNIX, and others all have security issues |
| **Network devices** | Default passwords left unchanged, no strong password requirements, authentication weaknesses, firewall holes, and user interface weaknesses |

### Weak configurations

| Weakness | Description |
| --- | --- |
| **User accounts** | Accounts stored on devices must be secured; exposed usernames and passwords are a threat |
| **Passwords** | Major devices (servers, routers, databases) should follow the organization's password policy. Default passwords shouldn't stay in use, and passwords must be changed when an administrator leaves. |
| **TCP ports & Internet services** | There should be a policy on which services are allowed and why. A common problem is enabling attack-prone features (like JavaScript or VBScript) or remote services without understanding the risks. |
| **Default settings** | Default passwords are public knowledge, and default permissions give attackers room to work |
| **Misconfigured security and network devices** | Misconfigured firewalls, access lists, or routing protocols cause serious security threats *(see the ACL ordering example in [Week 3](Week-3-‐-Access-Controls#network-acls))* |

> **Modern note:** The weak configurations table says passwords "have to be periodically changed." Current NIST guidance says **not** to force regular changes, only after a compromise or when someone leaves *(see [Week 2](Week-2-‐-Key-Concepts-and-Principles#implementation-and-deployment))*.

---

# 4. Network Threats

| Type | Who | Examples |
| --- | --- | --- |
| **Internal** | Employees and insiders | Access to data and maybe network devices. Could be a **mishap, mistake, or oversight**, or out-of-date security. |
| **External, structured** | Organized, skilled attackers | **Cybercriminals, nation-states**, all-around bad cyber folk |
| **External, unstructured** | Unskilled attackers ("script kiddies") | *"Hey, I found this tool online... I wonder what it does?"* |

---

# 5. How Networks Are Attacked

## Reconnaissance

**It all starts with reconnaissance (recon)!** To launch an effective attack, an attacker needs to know about the target:

- **Network layout:** topology
- **Hardware and software**
- **Configuration settings**
- **Open ports and services**
- **Vulnerabilities**

**"Scan + Sniff"™:**

| Technique | What it finds |
| --- | --- |
| **Scan** | Open ports and services, holes, vulnerabilities (with tools like **Nmap**) |
| **Sniff** | Packet capture to inspect the target's traffic: accounts and passwords, DNS, DHCP, MAC addresses, emails, web traffic, you name it (with tools like **Wireshark**) |

> **Note:** Only scan or sniff networks you **own or have written permission** to test. Scanning someone else's network without permission can break the law *(see the 10 Commandments in [Week 1](Week-1-‐-Introductions#8-the-10-commandments-of-ethical-hacking))*.

## DoS vs. DDoS

**Denial-of-Service attacks** make network or system resources **unavailable** by flooding them with a huge amount of traffic. *They're still crazy effective!* These are attacks on **availability**, the "A" in CIA.

| | DoS | DDoS |
| --- | --- | --- |
| **Sources** | **One** source | **Many** sources (often a **botnet**) |
| **Example** | Ping of death: one oversized packet crashes a system | Thousands of botnet computers requesting a resource at once, past the network's limit |
| **Blocking it** | Easier: block the one source | Hard: traffic comes from everywhere |

*(Botnets like Mirai are covered in [Week 5](./Week-5:-Malware#7-botnets).)*

## Ping of Death

- According to the RFC specification, the maximum size of an IP packet is **65,535 bytes.**
- The attacker uses **ping** to create an IP packet **larger** than that maximum (sent in fragments that get reassembled).
- If the remote system doesn't know how to handle the oversized packet, it may **crash or reboot.**

> **Correction:** The slides say the maximum IP packet size is **65,536** bytes. The IP header's length field is 16 bits, so the maximum is 2¹⁶ − 1 = **65,535** bytes. The slides also list the ping of death as a "DDoS," but it comes from a single source, so it's a **DoS**.

> **Modern note:** The ping of death was mostly a 1990s problem. Operating systems were patched against it long ago, though similar bugs still turn up occasionally (Windows had an IPv6 version in 2020).

## SYN Floods

<img src="images/week-8/syn-flood.png" alt="Hand-drawn SYN flood: an attacker sends many SYN packets to a web server, which responds with SYN/ACKs that are never answered; a valid user's SYN, SYN/ACK, ACK and data request then fail" width="550">

The attacker sends **tons of "junk" SYNs**, with no intention of completing the handshake. The server replies with SYN/ACK to each one and **waits** for an ACK that never comes. Each half-open connection takes up resources, until there's no room left and **legitimate users get blocked.**

> **Note:** A common defense is **SYN cookies**, where the server doesn't save anything until the final ACK arrives, plus rate limiting and DDoS protection services.

## TTL Floods

Every IP packet has a **Time to Live (TTL)** field: a counter that each router lowers by 1. When it hits 0, the packet is dropped, so packets can't loop forever.

**TTL floods:** the attacker manipulates the TTL field in IP headers to help overwhelm a system. The slides add that attackers may also use **shorter TTLs to force frequent routing updates.**

> **Clarification:** The well-documented version of this is a **TTL expiry attack**. The attacker sends a flood of packets with very low TTLs, so they expire at a router. For every expired packet, the router has to create and send back an **ICMP "Time Exceeded"** message, which uses its CPU. With enough packets, the router slows down or stops forwarding normal traffic. I couldn't confirm the slide's point that short TTLs force *routing updates*; TTL doesn't normally trigger routing protocol updates. (The slide's title also says "TLL"; it should be **TTL**.)

## Applying Network Knowledge: Smurf Attacks

The class question:

> Your IP address is **192.168.1.34/24**. What would happen if you could craft a ping request with a **spoofed** source IP of **140.211.115.30**? What if you sent it to the network's **broadcast address**?
>
> **SRC IP = 140.211.115.30, DST = 192.168.1.255**

The next slide answers it: a **Smurf attack.**

<img src="images/week-8/smurf-attack.png" alt="Smurf attack: the attacker sends ICMP packets with a spoofed IP to a network's broadcast address; every computer on that network sends its ICMP response to the victim" width="500">

1. The attacker sends a **ping (ICMP echo request)** to a network's **broadcast address** (`192.168.1.255` means "everyone on 192.168.1.x").
2. The source IP is **spoofed** to be the **victim's** address (`140.211.115.30`).
3. **Every computer** on that network replies to the "sender," which is actually the victim.
4. One small ping turns into **hundreds of replies** flooding the victim. This is called **amplification.**

| Address part | Meaning |
| --- | --- |
| `192.168.1.34/24` | Your IP; `/24` means the first 24 bits (`192.168.1`) are the network part |
| `192.168.1.255` | The **broadcast address** for that network, which goes to every host |
| `140.211.115.30` | The spoofed source: the **victim**, who receives all the replies |

> **Modern note:** Smurf attacks are mostly historical. Since about 1999 (RFC 2644), routers have been configured by default **not to forward pings sent to broadcast addresses**. The same **amplification** idea lives on in modern DDoS attacks that abuse DNS, NTP, or memcached servers.

## Adversary-in-the-Middle (AITM / MITM)

**Adversary-in-the-middle** (or man-in-the-middle) attacks take advantage of **weak or missing encryption** to insert the attacker **between a source and destination.** The attacker intercepts communications and can **read, delete, or alter data** before it reaches its destination.

Common ways attackers get "in the middle": **ARP spoofing** on a local network, rogue or "evil twin" Wi-Fi access points, and **DNS spoofing**. The main defense is strong encryption with certificate checking (**TLS/HTTPS**, [Week 6](./Week-6:-Crypto#8-pki--digital-certificates)), which means the attacker sees only ciphertext.

## Spoofing, Tunneling & Session Hijacking

| Attack | What it is | Examples |
| --- | --- | --- |
| **Spoofing** | A device claims a **fake source and/or destination address** | **IP** spoofing, **ARP** spoofing, **MAC** spoofing, **DNS** spoofing |
| **Tunneling** | **Repackaging** traffic inside a different protocol to get around network controls | Over **HTTP** to get past firewalls; over **SSH**, which is sneaky because it's encrypted; VPNs |
| **Session hijacking** | The attacker **takes over a valid session** between a user and a server | Stealing a session cookie or token *(see [Week 4](Week-4-‐-Software-Security#8-cookies))* |

**Attacks on network equipment:** the equipment itself (routers, switches, firewalls) is a valuable target! Control the router and you control the traffic.

### Network attacks at a glance

| Attack | Targets (CIA) | Key idea |
| --- | --- | --- |
| Recon (scan + sniff) | Confidentiality | Gather info before attacking |
| DoS / DDoS | Availability | Overwhelm with traffic |
| Ping of death | Availability | Oversized packet crashes the system |
| SYN flood | Availability | Half-open connections fill up |
| TTL flood | Availability | Expiring packets overload routers |
| Smurf | Availability | Spoofed broadcast ping amplifies replies |
| MITM | Confidentiality, integrity | Sit between two parties |
| Spoofing | Integrity, authenticity | Fake addresses |
| Tunneling | Bypasses controls | Hide traffic inside other protocols |
| Session hijacking | Confidentiality, integrity | Take over a logged-in session |

---

# 6. How to Protect a Network

### Technical controls

- **Harden all network equipment** with proper configurations and patching, **including firmware updates.**
- **Change default passwords** to strong passwords, and change all default configs.
- **Implement defense in depth**, to stop attacks like session hijacking:
  - **Firewalls**... lots of them *(see [Week 9](./Week-9:-Firewalls))*
  - **Network segmentation**
  - **Subnets**
  - **PKI + digital certificates**
  - **VLANs** (virtual LANs that separate traffic on the same switches)
  - **VPNs** *(see [Week 10](./Week-10:-VPNS))*
  - **Session management and timeouts**
  - **Admin accounts for admin work only**

### Policies and people

- **Create and enforce** easy-to-understand, clear **security policies** (like password requirements).
- **Create awareness** among employees through training.
- **Don't use the same username and password** for every system.
- **Clear cookies, history, and offline content** after sensitive sessions.
- **Don't click suspicious links** in suspicious emails (avoid phishing). **Admins make great targets!**

---

# 7. Sources & Credits

**Class materials**

- *Mod 9 – Network Security*, SEC-250 slides (PDF)
- *Network Security*, SEC-250 slides (PowerPoint), based on Chapter 9 of *The InfoSec Handbook* (Rao & Nayak, Apress Open, 2014)

**Added for notes**

- [RFC Editor](https://www.rfc-editor.org): RFC 9110 (HTTP Semantics), RFC 2644 (Changing the Default for Directed Broadcasts in Routers)

<details>
<summary><b>Image credits (from the course slides)</b></summary>

- OSI model: gargasz.info (watermark on the image)
- Weak policies/technology/configuration tables (typed out above): *The InfoSec Handbook*, Chapter 9 (Rao & Nayak, Apress Open)
- Example network, topology, mesh, hybrid, three-way handshake, SYN flood and Smurf attack images: uncredited on the slides

</details>
