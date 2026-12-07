Week 9 covers firewalls and intrusion detection/prevention systems: closed vs. open networks, the three basic firewall functions (packet filtering, stateful filtering, application proxies), the IPv4 and TCP header fields firewalls check, firewall rules, deployment architectures (bastion host, DMZ, multiple firewalls), best practices, and IDS/IPS types, detection methods, responses, and deployment modes.

*Sources: Mod 10 – Firewalls (slides, PDF); Firewalls + IDS/IPS (slides, PowerPoint, Chapters 10 and 11 of* The InfoSec Handbook*); my existing Week 9 notes.*

## Contents

1. [Recap: Network Security](#1-recap-network-security)
2. [Closed vs. Open Networks](#2-closed-vs-open-networks)
3. [Security Device Analogies](#3-security-device-analogies)
4. [Firewalls 101](#4-firewalls-101)
5. [Packet Filtering](#5-packet-filtering)
   - [What Packet Filters Check](#what-packet-filters-check)
   - [Firewall Rules](#firewall-rules)
   - [Pros and Cons](#packet-filtering-pros-and-cons)
6. [Stateful Packet Filtering](#6-stateful-packet-filtering)
7. [Application-Level Gateways (Proxies)](#7-application-level-gateways-proxies)
8. [Firewall Deployment Architectures](#8-firewall-deployment-architectures)
9. [Firewall Best Practices](#9-firewall-best-practices)
10. [IDS & IPS](#10-ids--ips)
    - [Alert Outcomes](#alert-outcomes)
    - [Host-Based vs. Network-Based IDS](#host-based-vs-network-based-ids)
    - [Detection Methods](#detection-methods)
    - [IDS Architecture](#ids-architecture)
    - [How an IPS Responds](#how-an-ips-responds)
    - [Deploying an IDS/IPS](#deploying-an-idsips)
11. [Sources & Credits](#11-sources--credits)

---

# 1. Recap: Network Security

The goal of network security (and all security, really) is to:

- **Protect confidentiality**
- **Maintain integrity**
- **Ensure availability**

From [last week](./Week-8:-Network-Security#5-how-networks-are-attacked), the things affecting CIA in network security were:

- **Network access attacks**
- **DoS/DDoS attacks**
- **Reconnaissance attacks**

So, how do we protect a network?

---

# 2. Closed vs. Open Networks

<img src="images/week-9/closed-network.png" alt="Closed network: remote and partner sites connect to the corporate LAN only through private leased line services (X.25 or Frame Relay) and a router" width="500">

**Historically, networks were "closed."** Only known organizations and employees could get in, usually over **private leased lines** (like X.25 or Frame Relay) to known machines.

<img src="images/week-9/open-network.png" alt="Open network: the corporate LAN connects over the internet to telecommuters, mobile users, remote sites through an internet-based intranet VPN, and partner sites through an internet-based extranet VPN" width="500">

**Today, networks are "open."** They allow flexible connections over the **Internet**: telecommuters, mobile users, remote sites (an **intranet VPN**), partner sites (an **extranet VPN**), web apps, and so on. More flexibility means **more ways in**, so we need more layers of defense.

---

# 3. Security Device Analogies

| Real-world security | Network security device |
| --- | --- |
| Doorman, lock & key | **Firewall** |
| Password + VISA (ID checks) | **Access cards, biometrics** |
| Surveillance | **IDS/IPS** |
| Guards | **IDS/IPS** |
| Escorting guests to your lab | **VPN** |

**Pro tip:** these layers of defense are vital in industry, competitions, *and* home networks!

---

# 4. Firewalls 101

A **firewall (FW)** is meant to **stop unauthorized users from accessing resources and services.** It sits between an **untrusted network** (the Internet) and a **trusted network** (your LAN).

### The 3 basic firewall functions

| Function | How it works | Remembers connections? | OSI layers inspected |
| --- | --- | --- | --- |
| **Packet filtering** | Inspects the headers of each packet entering or leaving and decides, packet by packet, whether to **allow or deny** it | ❌ No (**stateless**) | 3–4 (network, transport) |
| **Stateful packet filtering** | Goes beyond packet filtering by keeping track of the **state of connection flows** in both directions, and of all currently connected IP addresses | ✅ Yes (**stateful**) | 3–4, plus connection state |
| **Application-level gateway (proxy)** | Also inspects **application-level protocols**, so it has to understand specific applications | ✅ Yes | Up to 7 (application) |

> **Correction:** The PDF says a proxy looks at "almost all transport layers, where the others look only at layers 2 and 3." The PowerPoint version is correct: packet filters work at the **network and transport layers (3 and 4)**, and an application proxy inspects **all the way up to the application layer (7)**.

---

# 5. Packet Filtering

- The firewall inspects **each IP packet** and **compares it to a set of filter rules.**
- Each packet is **allowed, denied, or dropped.**
- Works at the **network and transport layers.**
- It **doesn't remember the network state** (more on that below), so it's called a **stateless firewall.**

<img src="images/week-9/packet-filter-data-flow.png" alt="Packet filter data flow: a packet enters and is checked at the transport and network layers (TCP and IP) of the OSI and TCP/IP models before passing through" width="500">

### How a packet filtering firewall works

<img src="images/week-9/packet-filter-flowchart.png" alt="Packet filtering flowchart: read the packet header, read a filtering rule, check whether the rule matches; if it matches, log the details and either forward the packet (allow) or drop it (deny); if not, check the next rule, and drop the packet if no rules are left" width="360">

1. Read the **packet header.**
2. Read the first **filtering rule.**
3. **Does the rule match?**
   - **Yes:** log the packet details, then **forward** it (if the rule says allow) or **drop** it (if the rule says deny).
   - **No:** is there another rule? If yes, check it. If **no rules are left, drop the packet** (the default is deny).

*(Same "top to bottom, first match wins, deny at the end" logic as router ACLs in [Week 3](Week-3-‐-Access-Controls#network-acls).)*

## What Packet Filters Check

Packet filters permit or deny traffic based on:

- **Source and destination IP addresses**
- **Protocol** (TCP, UDP, or ICMP)
- **Source and destination TCP/UDP ports**
- **IP fragmentation flag**
- **Direction** of the packet (inbound or outbound)
- **Physical network interface**

*This means we really have to know our TCP and IPv4 protocols...*

### IPv4 header

<img src="images/week-9/ipv4-header.png" alt="IPv4 header layout with fields: version, header length, type of service, total length, identification, flags, fragment offset, time to live, protocol, header checksum, source address, destination address, options and padding; arrows point at the protocol, source address and destination address fields" width="560">

The IPv4 header has **3 key pieces of information** for packet filtering:

| Field | Size | Meaning |
| --- | --- | --- |
| **Source address** | 4 bytes | Where the packet came from (e.g., `192.168.2.34`) |
| **Destination address** | 4 bytes | Where it's going |
| **Protocol** | 1 byte | Whether it carries **TCP**, **UDP**, or **ICMP** |

*Learn from the source: [RFC 791](https://www.rfc-editor.org/rfc/rfc791) (IP).*

### TCP header

<img src="images/week-9/tcp-header.png" alt="TCP header layout with fields: source port, destination port, sequence number, acknowledgment number, offset, reserved, flags (URG, ACK, PSH, RST, SYN, FIN), window, checksum, urgent pointer, options and padding; arrows point at the source and destination ports and the flags are highlighted" width="560">

| Field | Size | Meaning |
| --- | --- | --- |
| **Source port** | 2 bytes | The application process this packet belongs to |
| **Destination port** | 2 bytes | The application process it has to reach (e.g., 443 for HTTPS) |
| **Flags** | 6 bits (classic) | Connection info: **SYN** (start), **ACK** (acknowledge), **FIN** (finish), **RST** (reset), **PSH**, **URG** |

*Learn from the source: [RFC 793](https://www.rfc-editor.org/rfc/rfc793) (TCP).*

> **Modern note:** RFC 793 was replaced by **RFC 9293** in 2022, which collects 40 years of TCP fixes into one document. The header layout is the same.

## Firewall Rules

**Example:** allow traffic between an external host (**162.22.34.56**) and the internal network (**10.x.x.x**, a private range).

<img src="images/week-9/packet-filter-rules-example.png" alt="Example packet filtering rules table with columns for rule, direction, source address, destination address, application (TCP port), filter set and action" width="600">

| Rule | Direction | Source address | Destination address | Application (TCP port) | Filter set | Action |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Inbound | Trusted external host (162.22.34.56) | Internal (10.\*) | HTTP | Any | **Permit** |
| 2 | Outbound | Internal | Trusted external host (162.\*) | SMTP | Any | **Permit** |
| 3 | Inbound or outbound | Any | Any | TFTP | Any | **Deny** |

> **Clarification:** The slide's text says this example allows "all IP traffic" between the external host and internal host 10.1.1.2. The table actually allows only **HTTP inbound** and **SMTP outbound**, and blocks **TFTP** everywhere. Read the table as the real example.

### Class exercise

How might you create packet filtering rules to:

1. Allow email and HTTP (web) services, but block services such as TFTP and Telnet?
2. Block all incoming connections from outside systems except SMTP connections (so you can receive email)?
3. Allow port 443 for all service destination addresses?
4. Allow port 80 for all service destination addresses?

*Hint:* use the same columns as the table above. You'll need these default ports: **SMTP 25** (TCP), **HTTP 80** (TCP), **HTTPS 443** (TCP), **Telnet 23** (TCP), **TFTP 69** (UDP). Remember that rules are read **top to bottom**, and end with a default deny.

## Packet Filtering: Pros and Cons

| Pros | Cons |
| --- | --- |
| Simple rules to create individually: **allow or deny** | Needs the right **strategy** to configure it correctly overall |
| A well-placed packet filter can protect an **entire network** | Once configured, it's **hard to test** that every rule works correctly |
| Widely available in routers as **Access Control Lists (ACLs)** | **Stateless:** doesn't remember earlier packets, so it's **vulnerable to spoofing** |

---

# 6. Stateful Packet Filtering

The **main disadvantage** of basic packet filtering is that it's **stateless.** It doesn't remember the state of an HTTP or FTP connection that's already set up, or the client's source port.

> *Joe Speak™:* "Hi, I am packet... and if I get past a check of packet filtering FW rules... nothing checks me again nor keeps checking on me while I'm doing my network thing..."

**Stateful firewalls fix this:**

- They keep a **state table** of the connection flows of every packet, in **both directions**, entering and leaving the firewall at all times.
- They **only allow packets that belong to an allowed session.**

*Example:* you visit a website. The stateful firewall records "Your PC:51000 ↔ Website:443, connection established." When the reply comes back, it matches that entry and is allowed. An unsolicited packet pretending to be a "reply" that doesn't match any entry gets **dropped**.

---

# 7. Application-Level Gateways (Proxies)

- Inspects packets **all the way up to the application layer**, then decides whether to allow or deny them.
- Offers **higher security** than packet filtering, because inspecting up to the application makes it "smarter."

<img src="images/week-9/application-gateway-data-flow.png" alt="Application level gateway data flow: data goes up through all seven OSI layers, from physical to application, and back down before leaving" width="450">

<img src="images/week-9/application-gateway-network.png" alt="Application gateway network: users on the internet connect through a firewall to an application gateway, which relays HTTPS and web traffic to the web server, app server and database on the corporate LAN" width="300">

The proxy sits **in the middle**: outside users talk to the proxy, and the proxy talks to the internal servers for them. **The outside never connects directly to the inside.**

| Pros | Cons |
| --- | --- |
| **No direct connections** between internal and external hosts | Uses **more CPU and RAM** |
| Supports **user-level authentication** | **Slower** than packet filtering |
| Inspects the full **application data payload** | **Doesn't support every** application protocol |
| | Every **new application** needs a new proxy |

> **Modern note:** Today's **next-generation firewalls (NGFWs)** combine stateful filtering, application awareness, and built-in IPS in one device. **Web application firewalls (WAFs)** are specialized proxies for websites that block attacks like the SQL injection and XSS from [Week 4](Week-4-‐-Software-Security#3-common-attacks-on-web-applications).

---

# 8. Firewall Deployment Architectures

### Option 1: Bastion host

<img src="images/week-9/bastion-host-architecture.png" alt="Bastion host architecture: one firewall between the untrusted network (internet) and the trusted network" width="450">

- The basic option: **one firewall** between the internal and external networks.
- A **single boundary...** *yikes!* If that one firewall is breached, everything behind it is exposed.

> **Clarification:** The slides and handbook use "bastion host" for this single-firewall setup. In wider industry use, a **bastion host** usually means a single **hardened server** that's deliberately exposed to the Internet (like a jump box admins log in through). Either way, the idea is one heavily defended point.

### Option 2: Staging area (DMZ)

<img src="images/week-9/dmz-architecture.png" alt="DMZ architecture: one firewall with three connections, to the untrusted network, the trusted network and a separate staging area (DMZ)" width="420">

- A **DMZ (demilitarized zone)** hosts the servers that **face the Internet directly** (web, mail, DNS, etc.) and keeps them separate from the trusted network.
- **No single boundary:** the internal network is kept away from DMZ traffic, so if a public server is hacked, the attacker still isn't inside the LAN.

### Option 3: Multiple firewalls

<img src="images/week-9/multiple-firewalls-architecture.png" alt="Multiple firewalls: an outer firewall between the internet and the DMZ (web server and mail server), and an inner firewall between the DMZ and the trusted corporate LAN" width="500">

- Creates **different levels of access** through separate network zones. The network is **much more controlled and secure.**
- An attacker has to get through the **outer** firewall to reach the DMZ, and the **inner** firewall to reach the LAN. Using firewalls from **two different vendors** means one flaw can't open both.

| Architecture | Firewalls | Single point of failure? | Security |
| --- | --- | --- | --- |
| Bastion host | 1 | Yes | Basic |
| DMZ | 1 (with 3 interfaces) | Partly | Better |
| Multiple firewalls | 2+ | No | Best |

---

# 9. Firewall Best Practices

- **Block inbound traffic** from non-authenticated systems.
- **Block inbound ICMP** traffic.
- **Block inbound or outbound traffic from private addresses** at the Internet edge.
- **Block inbound SNMP.**
- **Deny all traffic by default**, and enable only the services you need.
- **Logging and monitoring...** *duh.*
- **Test + test + test + test** those rules!

> **Clarification:** Blocking traffic "from private addresses" means at the **Internet-facing edge**: packets arriving from the Internet with a source like 10.x.x.x or 192.168.x.x must be **spoofed**, since those addresses can't be routed on the Internet. Inside your own network, private addresses are normal.

> **Modern note:** Blocking **all** ICMP can break things, like **Path MTU Discovery** (which uses ICMP "packet too big" messages), and it makes troubleshooting harder. Current practice is to block risky ICMP types but allow the essential ones. For IPv6 this is required, since IPv6 can't work without ICMPv6.

---

# 10. IDS & IPS

**Watchers + doers.** When bad cyber things get past our firewalls (and they will!), we need **intrusion detection and prevention systems** to complement the firewall setup.

| | Firewall | IDS | IPS |
| --- | --- | --- | --- |
| **Job** | Checks traffic against **rules** | **Inspects** traffic and payloads for attacks and **alerts** | Inspects traffic and **blocks** attacks |
| **Analogy** | Doorman, lock & key | Surveillance camera | Guard who stops the intruder |
| **Placement** | In-line | Usually passive (watches a copy) | In-line |

## Alert Outcomes

<img src="images/week-9/ids-alert-outcomes.png" alt="IDS alert outcomes: true positive (true attack, alarm generated), false positive (no attack, alarm generated), true negative (no attack, no alarm), false negative (true attack, no alarm)" width="450">

| | **Attack happening** | **No attack** |
| --- | --- | --- |
| **Alarm raised** | ✅ **True positive:** a real attack is detected | ⚠️ **False positive:** an alarm, but nothing is wrong |
| **No alarm** | ❌ **False negative:** a real attack is **missed** | ✅ **True negative:** no attack, no alarm |

> **Clarification:** The PowerPoint describes true negatives and false negatives as "alerts that something is right." A negative means **no alert at all**. A **false negative is the most dangerous** outcome: an attack is happening and nobody knows. **False positives** are the most annoying: too many, and analysts start ignoring alerts ("alert fatigue").

## Host-Based vs. Network-Based IDS

<img src="images/week-9/host-based-ids.png" alt="IDS placement: host IDS agents installed on an application server, web server and DNS server on the corporate LAN, behind a firewall connected to the untrusted internet" width="550">

| | Host-based IDS (HIDS) | Network-based IDS (NIDS) |
| --- | --- | --- |
| **Watches** | A **single system** | The **network** |
| **How** | A **software agent** on the host alerts on system attacks, unauthorized activity, etc. | **Sensor devices** sniff traffic and report to a central IDS |
| **Pros** | Sees what happens *on* the host, including encrypted traffic after it's decrypted | **Much larger and deeper visibility** across the network |
| **Cons** | **Single point of failure** on each host; **uses the host's resources** | Uses **more network bandwidth**; takes time to "tune" (weed out false positives); can't see inside encrypted traffic |

> **Correction:** The PDF lists "far larger, greater visibility" as a **con** of network-based IDS, and "same set-up as host-based" and "sensor devices alert via central IDS device" as **pros**. Greater visibility is actually its main **pro**, and the sensors just describe how it works. The PowerPoint gets this right.

## Detection Methods

### Signature-based

- Looks for a **known threat or pattern** (a "signature," like a fingerprint of known malware).
- The **simplest** method, but it needs **constant updates.**
- *Re-read this:* it can **only detect known threats**, so it's not effective against **unknown (zero-day)** threats.
- If an attack or piece of malware is **even a little different**, no signature will catch it.

### Anomaly-based

- Detects system or network behavior that's **abnormal compared to a baseline.**

<img src="images/week-9/anomaly-detection-baseline.png" alt="Anomaly-based detection: an IDS behind the firewall has a baseline of TCP 100 packets/sec, UDP 112/sec and ICMP 43/sec, and raises an alert when UDP jumps to 425 packets/sec" width="500">

*Example from the slide:* the normal **baseline** is TCP = 100 packets/sec, UDP = 112/sec, ICMP = 43/sec. When UDP suddenly jumps to **425 packets/sec**, the IDS raises an **alert!**

**What makes an anomaly-based IDS effective:** a **robust baseline profile** that covers the whole organization's network and its segments (*this takes time!*). Example profiles:

- A web app logged into remotely by a **specific set of users**
- An app with a **specific acceptable password design**
- Traffic during **peak and non-peak hours**
- **Connectivity patterns** from an external partner network
- **Mobile devices** connecting to the database server

### Types of anomaly

| Type | What it looks for | Examples |
| --- | --- | --- |
| **Protocol anomaly** | Bad protocol **format or behavior** according to the RFCs | Unusual TCP segmentation and flag combinations; corrupt checksums; incorrect IP fragmentation and reassembly flags; illegal protocol commands; a protocol on a **non-standard port**; **shellcode** in unexpected protocol fields; misuse of a protocol or service |
| **Statistical anomaly** | **Traffic volumes** that break the normal baseline | A DoS/DDoS causes a burst of traffic, which a baseline of normal flow can catch |

| | Signature-based | Anomaly-based |
| --- | --- | --- |
| **Detects** | Known attacks only | Known **and unknown** attacks |
| **False positives** | Low | Higher |
| **Setup** | Simple, but needs constant signature updates | Needs time to build a baseline |
| **Example tools** | Snort, Suricata (rule sets) | Behavior analytics, machine-learning tools |

## IDS Architecture

<img src="images/week-9/ids-architecture.png" alt="IDS architecture: sensors report to a management console with a graphical interface, which stores data in a database for reports, gets signature updates over SSL from a signature update server and lab, sends alerts by mobile SMS and to third parties, reports SNMP faults and syslog to a network management console, and is used by a system administrator over SSL" width="550">

| Component | Role |
| --- | --- |
| **Sensors (IDS/IPS)** | Watch the traffic and report to the console |
| **Management console (GUI)** | The central control point the administrator uses (connected over SSL) |
| **Database + reports** | Stores events for reports and analysis |
| **Signature update server + signature lab** | The vendor pushes new signatures over the Internet (via SSL) |
| **Alerts** | Sent by mobile/SMS, to third parties, and as SNMP faults and syslog to a network management console |

## How an IPS Responds

When an IPS detects an intrusion, it can:

- **Block or deny** the next packet
- **Reset the connection** to end the network session
- **Drop** packets from the source
- **Reconfigure the firewall** with new rules

## Deploying an IDS/IPS

### Detection / passive / SPAN mode

<img src="images/week-9/ids-span-mode.png" alt="IDS in SPAN mode: an external network connects through a router to LAN switches; the IDS/IPS sensor watches a copy of traffic from the switches' SPAN ports" width="480">

The sensor **sits and watches** a copy of the traffic through a switch **SPAN port** (port mirroring). It can only **detect and alert**, not block, but if it fails, the network keeps running.

### Tap mode

<img src="images/week-9/ids-tap-mode.png" alt="IDS in tap mode: a network TAP between the router and the LAN switch copies all traffic to the IDS/IPS sensor" width="480">

The sensor **watches through a network TAP**: a hardware device placed on the cable that copies **all** traffic to the sensor. More reliable than SPAN, which can drop packets when the switch is busy.

### In-line mode

<img src="images/week-9/ids-inline-mode.png" alt="IPS in in-line mode: two parallel paths, each with a router, an in-line IDS/IPS sensor and a LAN switch, connecting the external network to internal computers" width="550">

The sensor sits **directly in the path** of network traffic, so it can actually **block** attacks (this is how an IPS works). The trade-off: if the device fails or is overloaded, traffic can be slowed or stopped.

**Question: why the 2 in-line devices?** *Hint:* think about what happens to the network if a single in-line device fails, and about the "single point of failure" from the bastion host setup.

| Mode | Sees traffic via | Can block? | If the sensor fails |
| --- | --- | --- | --- |
| SPAN (passive) | Switch port mirroring | No | Network unaffected |
| Tap | Hardware tap | No | Network unaffected |
| In-line | Directly in the path | **Yes** | Traffic can stop (unless it "fails open") |

---

# 11. Sources & Credits

**Class materials**

- *Mod 10 – Firewalls*, SEC-250 slides (PDF)
- *Firewalls + IDS/IPS*, SEC-250 slides (PowerPoint), based on Chapters 10 and 11 of *The InfoSec Handbook* (Rao & Nayak, Apress Open, 2014)
- The slides cite [RFC 791](https://www.rfc-editor.org/rfc/rfc791) (IP) and [RFC 793](https://www.rfc-editor.org/rfc/rfc793) (TCP)

**Added for notes**

- [RFC 9293: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293)

<details>
<summary><b>Image credits (from the course slides)</b></summary>

- All network, header, flowchart, architecture and deployment diagrams: *The InfoSec Handbook*, Chapters 10 and 11 (Rao & Nayak, Apress Open), as used in the course slides

</details>
