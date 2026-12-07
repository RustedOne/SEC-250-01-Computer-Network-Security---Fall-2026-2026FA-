Week 10 covers Virtual Private Networks (VPNs): why organizations need them, leased vs. shared lines, how VPNs support CIA, remote access vs. site-to-site VPNs, VPNs with firewalls, what VPN protocols must provide (tunneling, authentication, integrity, encryption, anti-replay), and the protocols themselves: PPP, PPTP, L2TP, and IPsec (AH, ESP, transport and tunnel modes, Security Associations, and IKE).

*Sources: Mod 8 – Virtual Private Networks (slides, PDF); Virtual Private Networks (slides, PowerPoint, Chapter 12 of* The InfoSec Handbook*); my existing Week 10 notes.*

## Contents

1. [Securing Networks: Data in Motion](#1-securing-networks-data-in-motion)
2. [Leased Lines vs. Shared Lines](#2-leased-lines-vs-shared-lines)
3. [What a VPN Is](#3-what-a-vpn-is)
   - [The CIA of VPNs](#the-cia-of-vpns)
   - [VPN Advantages](#vpn-advantages)
4. [Types of VPN](#4-types-of-vpn)
   - [Remote Access VPN (Host-to-Site)](#remote-access-vpn-host-to-site)
   - [Site-to-Site VPN](#site-to-site-vpn)
5. [VPNs & Firewalls](#5-vpns--firewalls)
6. [VPN Protocols](#6-vpn-protocols)
   - [What a VPN Protocol Must Provide](#what-a-vpn-protocol-must-provide)
   - [Protocol Overview](#protocol-overview)
7. [PPP, PPTP & L2TP](#7-ppp-pptp--l2tp)
8. [IPsec](#8-ipsec)
   - [Authentication Header (AH)](#authentication-header-ah)
   - [Encapsulating Security Payload (ESP)](#encapsulating-security-payload-esp)
   - [Transport vs. Tunnel Mode](#transport-vs-tunnel-mode)
   - [Internet Key Exchange (IKE)](#internet-key-exchange-ike)
9. [Final Thoughts & Modern VPNs](#9-final-thoughts--modern-vpns)
10. [Sources & Credits](#10-sources--credits)

---

# 1. Securing Networks: Data in Motion

Over the past few weeks, the course has covered attacks (web-based, backdoors, network attacks) and protections: [access controls](Week-3-‐-Access-Controls), [cryptography](./Week-6:-Crypto), [software security](Week-4-‐-Software-Security), and [firewalls, DMZs, and IDS/IPS](./Week-9:-Firewalls). Most of those protections are **endpoint-specific**, or guard the network's edge.

**But how do we protect our data while it's moving across a WAN?**

---

# 2. Leased Lines vs. Shared Lines

<img src="images/week-10/organization-wan-connections.png" alt="An organization's wide area network connecting headquarters, a remote branch office, a partner office, a home office, a mobile service center and mobile employees through routers" width="450">

Organizations need to connect their networks to **outside partners and vendors** and to **internal but remote staff**. There are 2 main ways:

<img src="images/week-10/leased-line-vs-shared-line.jpg" alt="Leased line vs. shared line: several houses share one line to the telephone exchange, while one building has its own dedicated leased line" width="450">

| | Dedicated leased line | Shared line |
| --- | --- | --- |
| **What it is** | A **non-shared, physically private** WAN connection | A **public** WAN connection shared with others (the Internet) |
| **Cost** | **Expensive** | Cheap |
| **Availability** | Not always available as an option | Everywhere |
| **Privacy** | Private by design | **Not private**: anyone along the path could see the traffic |

**Question:** so how do we make sure our traffic keeps its **confidentiality** (the C in CIA) over a publicly shared WAN? → **VPNs.**

---

# 3. What a VPN Is

A **Virtual Private Network (VPN)** creates a **"virtual" tunnel** through the Internet from a company's trusted network to a remote office or workstation. Data travels over a **public** network, but the VPN makes it act like a **private link** between the two parties or networks.

<img src="images/week-10/vpn-tunnels-over-internet.png" alt="VPN tunnels carrying encrypted data across the internet between the corporate network, remote offices and mobile employees" width="450">

<img src="images/week-10/vpn-encrypted-tunnel-visibility.png" alt="Encrypted VPN tunnel: the VPN client encrypts data, which passes encrypted through the ISP to the VPN server, then unencrypted to online services; before connecting, third parties see your real IP address, and after connecting they only see the VPN server's IP" width="450">

What a VPN hides, and from whom:

| Who's watching | Without VPN | With VPN |
| --- | --- | --- |
| Your ISP, Wi-Fi owner, or a hacker on the same network | Can see where you connect and any unencrypted data | Sees only **encrypted traffic to the VPN server** |
| The websites and services you visit | See your **real IP address** | See the **VPN server's IP address** |
| The VPN provider (or your company's VPN server) | — | **Can see your traffic after it leaves the tunnel** |

> **Note:** That last row matters. A VPN doesn't make you invisible, it **moves the trust** from your ISP to the VPN operator. Traffic between the VPN server and the website is only protected if it's also encrypted (HTTPS).

## The CIA of VPNs

| CIA | How a VPN supports it |
| --- | --- |
| **Confidentiality** | The VPN **encrypts data** before sending it through the tunnel |
| **Integrity** (and **authenticity**) | The VPN **verifies both parties** while setting up the tunnel, and checks that data isn't **modified** in transit |
| **Availability** | The slides say a VPN **doesn't impact** availability |

> **Clarification:** A VPN doesn't *add* availability, but it can **affect** it. The VPN gateway becomes a single point of failure, encryption adds some overhead, and VPN appliances are popular attack targets. Several major breaches in recent years started with unpatched VPN gateways.

## VPN Advantages

| Advantage | Why |
| --- | --- |
| **Cost savings** | Much cheaper than dedicated lines, and easily scalable |
| **Seamless integration** | Works with existing network infrastructure |
| **Secure remote access** | The same secure connectivity whether network-to-network, host-to-host, client-to-server, or home office/mobile users |
| **Extranet connections** | Secure connections between partners, so even proprietary information can be shared |
| **Low maintenance** | Once set up, eliminates much of the day-to-day key management and network management |

The PDF's graphic also lists four consumer-style advantages: **securing your network, hiding your private information, preventing data throttling,** and **avoiding bandwidth throttling.**

---

# 4. Types of VPN

VPNs support **2 main types** of communication:

| Type | Connects | Also called |
| --- | --- | --- |
| **Remote access** | One **user** to a LAN | Host-to-site, client-to-site |
| **Site-to-site** | One **LAN** to another LAN | Intranet or extranet VPN |

## Remote Access VPN (Host-to-Site)

<img src="images/week-10/remote-access-vpn.png" alt="Remote access VPN: a home user's VPN client connects through a VPN gateway, across the internet, to another VPN gateway at the corporate LAN" width="550">

Remote employees connect to the Internet, then use their **VPN client** to connect to the corporate LAN:

1. The **VPN client** connects to the **VPN gateway** (server), which **authenticates** the user.
2. A **"virtual" tunnel** is created between the remote host and the gateway.
3. The channel becomes **secured** (encrypted).
4. The remote host can now reach any **allowed** resource on the trusted LAN.

## Site-to-Site VPN

<img src="images/week-10/site-to-site-vpn-gateways.png" alt="Site-to-site VPN: two LANs connected across the internet through a VPN gateway at each end" width="550">

<img src="images/week-10/site-to-site-vpn-three-offices.png" alt="Site-to-site VPN connecting Office A, Office B and Office C, each with its own VPN gateway, through the internet" width="380">

Connects **one LAN to another LAN** over the Internet:

- The tunnel is created **between two VPN gateways.**
- Hosts **don't need VPN clients**; they just send normal traffic, and the gateways handle it.
- The VPN gateways are responsible for **authentication, encryption,** and **integrity.**
- When a gateway receives encrypted data, it **strips the headers, decrypts the content,** and **relays the unencrypted data** to the target host inside the trusted LAN.

### Types of site-to-site VPN

| Type | What it does |
| --- | --- |
| **Intranet-based** | Joins one organization's different locations and LANs into a **"single internal LAN"** |
| **Extranet-based** | **Multiple organizations** create additional, but **limited**, access between their networks to share certain resources |

**Most organizations use both**, plus remote access:

<img src="images/week-10/site-to-site-and-client-to-site-ssl-vpn.png" alt="Site-to-site SSL VPN (a mesh connecting headquarters, a branch office and a factory over multiple routes) alongside client-to-site SSL VPN (remote access for an employee at home, a business traveler at an airport and a business partner at an internet cafe)" width="550">

---

# 5. VPNs & Firewalls

<img src="images/week-10/vpn-and-firewalls.png" alt="Two LANs connected by a VPN tunnel across the internet, with a firewall and VPN gateway on each side" width="550">

- **Combining VPNs and firewalls** ensures only **authorized apps and users** can access information.
- A VPN firewall makes sure malicious traffic is stopped and only **authentic traffic** enters the VPN.
- They can be deployed separately; normally the **VPN is deployed after (behind) the firewall.**
- **Traffic hits the firewall first:** the firewall does the policy and access checks, then lets the traffic through to the VPN.

---

# 6. VPN Protocols

VPNs support secure communication over public networks. To transmit securely, each party has to know:

- **How** they communicate securely
- **How** they encrypt data
- **How** they exchange decryption keys

### Two phases of a VPN connection

<img src="images/week-10/vpn-connection-tls-handshake.png" alt="Timeline of a VPN connection: a TCP handshake (SYN, SYN-ACK, ACK), then a TLS handshake (Client Hello, Server Hello with certificate, client key exchange and key generation, cipher exchange finished)" width="500">

1. **Setup:** both parties **prove they're genuine** and **exchange keys** for encryption, decryption, and integrity.
2. **Data transfer:** data is sent **encrypted**, and only the two parties know the keys.

*(The diagram shows an SSL/TLS VPN: first the TCP handshake from [Week 8](./Week-8:-Network-Security#the-tcp-3-way-handshake), then the TLS handshake where certificates and keys are exchanged, as in [Week 6](./Week-6:-Crypto#8-pki--digital-certificates).)*

## What a VPN Protocol Must Provide

| Service | Meaning |
| --- | --- |
| **Tunneling** | **Encapsulating** one packet inside another packet, of the same or a different protocol, and sending it between the VPN client and server. *Example:* an IP packet wrapped inside PPTP. |
| **Data authentication** | Guarantees the **two parties are who they claim to be**, and that data really came from the genuine sender |
| **Data integrity** | Guarantees data **wasn't modified** in transit |
| **Data encryption** | Keeps the data **confidential** |
| **Anti-replay** | The receiver **rejects duplicate or late packets**, to stop **replay attacks** |

**How are the I and A of CIA fulfilled?** *Hint:* think back to [Week 6](./Week-6:-Crypto#9-hash-functions): what crypto tool proves a message wasn't changed *and* came from someone who holds a shared key?

**Anti-replay** is usually done by giving each encrypted packet a **unique sequence number**. In a replay attack, an attacker records a valid packet (like a login or a "transfer $100" command) and **sends it again later**. If the receiver has already seen that sequence number, it drops the copy.

> **Correction:** My earlier note (from the PDF wording) said anti-replay "prevents adversaries from intercepting and **changing** packets." Stopping *changes* is **integrity**. Anti-replay stops an attacker from **re-sending** captured packets that haven't been changed at all.

## Protocol Overview

The slides list which protocols are used for each type of VPN:

| Site-to-site | Remote access |
| --- | --- |
| **IPsec** (Internet Protocol Security) | **PPTP** (Point-to-Point Tunneling Protocol) |
| **GRE** (Generic Routing Encapsulation) | **L2TP** (Layer 2 Tunneling Protocol) |
| **MPLS** (Multiprotocol Label Switching) | **Cisco L2F** (Layer 2 Forwarding) |
| | **SSL/TLS** |

> **Correction:** The PDF's table calls PPTP the "Point to Point **Transport** Protocol" and L2TP the "Layer Two Protocol." The correct names are Point-to-Point **Tunneling** Protocol and Layer 2 **Tunneling** Protocol.

> **Clarification:** **GRE** and **MPLS** don't encrypt anything on their own. GRE just wraps packets (and is often run **inside IPsec** for encryption), and MPLS is a carrier technology for routing traffic privately across a provider's network.

<img src="images/week-10/types-of-vpn-protocols.png" alt="Types of VPN protocols: PPTP (legacy, low security), L2TP/IPsec (strong but slower), OpenVPN (TLS-based, reliable), IKEv2/IPsec (stable mobile VPN), WireGuard (modern, high speed), SSTP (runs over HTTPS), SoftEther (multi-method), and SSL/TLS VPN (browser-based)" width="550">

| Protocol | Summary (from the PDF graphic) | Status |
| --- | --- | --- |
| **PPTP** | Legacy fast tunneling, low security | ❌ Broken, don't use |
| **L2TP/IPsec** | Tunnel + IPsec encryption; strong but slower | ⚠️ Still works, but being phased out |
| **OpenVPN** | TLS-based; reliable and flexible | ✅ Widely used |
| **IKEv2/IPsec** | Stable mobile VPN; fast reconnection | ✅ Common on phones |
| **WireGuard** | Modern, lightweight, very fast | ✅ The modern favorite |
| **SSTP** | Runs over HTTPS, so it gets past blocks | Microsoft-specific |
| **SoftEther** | Multi-protocol, high compatibility | Niche |
| **SSL/TLS VPN** | Browser-based; easy remote access | ✅ Common for enterprise remote access |

> **Note:** The "status" column is mine.

---

# 7. PPP, PPTP & L2TP

*Achtung! This gets into some tech weeds, so best take notes...*

### Point-to-Point Protocol (PPP)

<img src="images/week-10/ppp-operation.png" alt="Point-to-Point Protocol operation states: Idle, Establish, Authenticate, Network, Terminate, with failures in Establish or Authenticate leading to Terminate" width="420">

- Designed for simple links that carry packets between **two points.**
- Links are **full-duplex** (both sides can send and receive at the same time) and packets arrive **in order.**
- A common, easy way to connect many kinds of hosts, bridges, and routers.
- A **Layer 2** protocol, originally designed for **ISPs to serve dial-up lines.** It had to assign addresses to both ends (home and ISP) and **authenticate** paying users with **PAP** or **CHAP**.
- *Learn from the source: [RFC 1661](https://www.rfc-editor.org/rfc/rfc1661).*

| PPP state | What happens |
| --- | --- |
| **Idle** | No connection |
| **Establish** | The link is set up (if it fails → Idle) |
| **Authenticate** | The user proves who they are (if it fails → Terminate) |
| **Network** | The network layer is configured and data flows |
| **Terminate** | The link is closed, then back to Idle |

**How do we get PPP across various ISP networks using TCP/IP?** → tunnel it.

### PPTP: Point-to-Point Tunneling Protocol (RFC 2637)

<img src="images/week-10/pptp-tunnel.png" alt="PPTP tunnel: a VPN client using PPTP connects through a PPTP tunnel across the internet to a VPN gateway on the LAN" width="450">

- Lets **PPP be tunneled through an IP network**, with flow control, congestion control, and **encryption** for PPP packets.
- PPTP itself handles user authentication, data integrity, and encryption/decryption.

**RIP PPTP.** Microsoft made its own version of PPTP, which naturally became the most popular one. Over the years it turned out to have **many vulnerabilities** in its authentication (**MS-CHAPv2**) and encryption (**MPPE**). These are **unfixable**, and can be cracked in hours. *Ergo, there be dragons there: please do not use it!* PPTP is considered **obsolete.**

### L2TP: Layer 2 Tunneling Protocol

<img src="images/week-10/l2tp-networking.png" alt="L2TP networking: remote users and traveling employees connect through a dial-up network and NAS (LAC) across the internet to the LNS at headquarters, forming an L2TP tunnel and a virtual private dial-up network (VPDN)" width="500">

- **L2TP** is an extension of **PPP** and the replacement for PPTP. It tunnels almost any **Layer 2 traffic** across IP networks.
- An L2TP connection has **2 parts:**

| Part | Job |
| --- | --- |
| **Tunnel** | Reliable transport between the 2 L2TP endpoints; carries only **control** packets (manages the session) |
| **Session** | Carries the **data** |

- ⚠️ **While L2TP tunnels and connects, it does *not* authenticate or encrypt data...** *#RutRoh*

> **Clarification:** The PDF says L2TP is an extension of **PPTP**; the PowerPoint says **PPP**. Technically, L2TP **carries PPP** traffic, and it was created by **merging** Microsoft's PPTP with Cisco's **L2F**, so both are partly true. What matters: L2TP **replaced** PPTP, and it needs IPsec for security.

**Need some crypto, STAT!** → L2TP is paired with **IPsec** (**L2TP/IPsec**).

---

# 8. IPsec

<img src="images/week-10/ipsec-architecture.png" alt="IPsec architecture: the AH and ESP protocols use authentication and encryption algorithms, which feed into the Domain of Interpretation (DOI), with IKE for key management, all governed by the security policy" width="450">

**IPsec (Internet Protocol Security)** runs at **Layer 3 (network layer)** of the OSI model. *(Guess what layer? Network!)*

- Main functions: **authentication, encryption,** and **key management.**
- IPsec is a **protocol suite**: a bunch of protocols packaged together. It often gets messy and trips up pros, so the class focuses on the fundamentals.

**Security Architecture for IP ([RFC 4301](https://www.rfc-editor.org/rfc/rfc4301)):**

| Part | What it covers |
| --- | --- |
| **Security protocols** | **AH** (Authentication Header) and **ESP** (Encapsulating Security Payload) |
| **Security Associations (SAs)** | The agreed settings (algorithms, keys, lifetimes) for a connection: what they are, how they work, how they're managed |
| **Key management** | Manual, or automated with **IKE** (Internet Key Exchange) |
| **Cryptographic algorithms** | For authentication and encryption |

**IPsec at a glance:**

| | **2 security protocols** | | **2 modes** |
| --- | --- | --- | --- |
| **AH** | Authentication + integrity | **Transport** | Host-to-host; protects the **payload** |
| **ESP** | Encryption (+ optional authentication) | **Tunnel** | Gateway-to-gateway; protects the **whole original packet** |

<img src="images/week-10/ipsec-ah-vs-esp.png" alt="AH vs. ESP: AH inserts an AH header between the IP header and TCP data and authenticates the whole packet; ESP adds an ESP header, trailer and auth field, encrypting the TCP data and trailer and authenticating from the ESP header to the trailer" width="480">

Together, AH and ESP provide IPsec's full set of security features, configured in a data structure called a **Security Association (SA).**

## Authentication Header (AH)

- Provides **authentication of the origin** and **integrity** of each datagram between two systems, plus optional **anti-replay.**
- Uses a special hashing algorithm, an **HMAC** (Hashed Message Authentication Code), with a **unique key known only to the sender and receiver.**
- That key is exchanged when the connection is first set up, and the **SA** defines how to compute the HMAC with it, which no other system can do.
- ⚠️ AH does **not** encrypt. Anyone can still read the data.

<img src="images/week-10/ipsec-ah-transport-vs-tunnel.png" alt="IPsec AH: in transport mode, the AH header (protocol 51) is inserted after the original IPv4 header and the whole packet is authenticated; in tunnel mode, a new IPv4 header and AH are added in front of the original IPv4 header and packet" width="550">

| Mode | What happens |
| --- | --- |
| **Transport** | The source IP header **isn't changed**; the AH is inserted **after the original IP header** |
| **Tunnel** | A **new IPv4 header** is added, and the whole original packet (including its IP header) goes inside |

> **Note:** In the diagram, "Protocol 51" in the IP header means "an AH follows" (ESP is protocol **50**). "Next Header 6" means TCP is inside, and "Next Header 4" means a whole IPv4 packet is inside (tunnel mode).

## Encapsulating Security Payload (ESP)

- Can be used **alone or with AH.**
- The encryption algorithm is chosen in the **SA** during the negotiation phase.
- Designed for **symmetric** encryption algorithms. The slides list DES, 3DES, RC5, RC4, and AES.
- Uses a **shared key** for encrypting and decrypting, exchanged between the two parties.

<img src="images/week-10/esp-packet-format.png" alt="ESP packet format: IP header, ESP header (security parameter index and sequence number), transport layer payload, ESP trailer (padding, pad length, next header) and authentication data; the payload and trailer are encrypted, and everything from the ESP header to the trailer is authenticated" width="560">

| ESP field | Purpose |
| --- | --- |
| **Security Parameter Index (SPI)** | Says which **SA** (settings and keys) to use for this packet |
| **Sequence number** | Used for **anti-replay** |
| **Payload** | The **encrypted** data |
| **Padding, pad length, next header** (trailer) | Pads the data to the cipher's block size; says what protocol is inside |
| **Authentication data** | The integrity check value (the HMAC) |

> **Correction:** The slides call it the "Encapsulat*ion* Security *Protocol*." The official name is **Encapsulating Security Payload** (RFC 4303).

> **Modern note:** Of the slide's algorithm list, only **AES** should be used today. DES and RC4 are broken, 3DES is retired *(see [Week 6](./Week-6:-Crypto#popular-symmetric-algorithms))*, and RC4 and RC5 aren't standard ESP options. Modern IPsec uses **AES-GCM** (which encrypts *and* authenticates) or **ChaCha20-Poly1305**. Also, **AH is rarely used now**: it breaks when traffic passes through **NAT** (because NAT changes the IP header that AH authenticates), and ESP with authentication covers integrity anyway.

## Transport vs. Tunnel Mode

<img src="images/week-10/ipsec-esp-transport-vs-tunnel.png" alt="IPsec ESP: in transport mode, an ESP header and trailer wrap the data and the original IPv4 header stays in front; in tunnel mode, a new IPv4 header and ESP header wrap the entire original packet, which is encrypted" width="550">

| | Transport mode | Tunnel mode |
| --- | --- | --- |
| **Used for** | **Host-to-host** (end to end) | **Gateway-to-gateway** (site-to-site VPNs) and remote access |
| **ESP encrypts** | Only the **payload**; the original IP header stays readable | The **entire original IP packet**, including its header |
| **New IP header?** | No | **Yes**: the outer header has the gateways' addresses |
| **Hides internal addresses?** | No | **Yes** |

> **Clarification:** In ESP tunnel mode, the **new outer IP header isn't covered** by ESP's authentication (it has to be readable for routing). The original packet inside is both encrypted and authenticated.

## Internet Key Exchange (IKE)

- Before secure transmission can start, the sender and receiver have to **agree on keys**, which are defined in the **Security Association.**
- AH is used for authentication and integrity, and ESP for privacy, so both parties need to exchange **"secret" keys.**
- That exchange happens through **IKE** ([RFC 2409](https://www.rfc-editor.org/rfc/rfc2409)).

**In summary: IKE uses asymmetric keys to set up a secure connection, then uses that connection to exchange a shared symmetric key for IPsec.** *Mind = blown.* 🤯

**Asymmetric keys to get symmetric keys?** Yes, and it's the same trick HTTPS uses *(see [Week 6](./Week-6:-Crypto#7-asymmetric-public-key-crypto))*:

| Step | Crypto used | Why |
| --- | --- | --- |
| 1. Authenticate each other | **Asymmetric**: certificates or pre-shared keys | Prove who's on the other end |
| 2. Agree on a shared secret | **Asymmetric**: Diffie-Hellman key exchange | Create a secret over an open network without ever sending it |
| 3. Encrypt the actual data | **Symmetric**: AES | Asymmetric crypto is too slow for bulk data; symmetric is fast |

> **Modern note:** RFC 2409 (IKEv1) was replaced by **IKEv2** ([RFC 7296](https://www.rfc-editor.org/rfc/rfc7296)), which is simpler, faster, and handles mobile devices switching networks. That's the "IKEv2/IPsec" in the protocol table above.

---

# 9. Final Thoughts & Modern VPNs

- **Most mid- to large-sized organizations have VPNs**, so you need to know them.
- If you **work remotely or travel** in any capacity, VPNs are a must.
- **Like privacy?** Then VPNs are for you!
- **FYI: VPNs inside VPNs are a thing.** The network slows down a bit, but it's "more securer!"

> **Modern note:** Many organizations are moving from traditional VPNs toward **Zero Trust Network Access (ZTNA)**. Instead of putting a remote user "inside" the whole network, ZTNA checks every request and gives access to **one app at a time** (similar to the ABAC idea in [Week 3](Week-3-‐-Access-Controls#abac-attribute-based-access-control)). Personal "privacy VPN" services are also a different thing from corporate VPNs: they hide your traffic from your ISP or the local Wi-Fi, but you're trusting the VPN company with it instead.

### VPNs at a glance

| Concept | Remember |
| --- | --- |
| VPN | An encrypted tunnel over a public network that acts like a private link |
| Remote access | User → LAN (needs a VPN client) |
| Site-to-site | LAN → LAN (gateways do the work) |
| Tunneling | A packet wrapped inside another packet |
| Anti-replay | Sequence numbers stop re-sent packets |
| PPTP | Broken; don't use |
| L2TP | Tunnels, but no encryption, so pair it with IPsec |
| IPsec | Layer 3 suite: AH (auth/integrity) + ESP (encryption) |
| Transport vs. tunnel | Payload only vs. the whole packet |
| SA | The agreed settings and keys for an IPsec connection |
| IKE | Uses asymmetric crypto to set up symmetric keys |

---

# 10. Sources & Credits

**Class materials**

- *Mod 8 – Virtual Private Networks*, SEC-250 slides (PDF)
- *Virtual Private Networks*, SEC-250 slides (PowerPoint), based on Chapter 12 of *The InfoSec Handbook* (Rao & Nayak, Apress Open, 2014)
- The slides cite [RFC 1661](https://www.rfc-editor.org/rfc/rfc1661) (PPP), RFC 2637 (PPTP), [RFC 4301](https://www.rfc-editor.org/rfc/rfc4301) (IPsec architecture), and [RFC 2409](https://www.rfc-editor.org/rfc/rfc2409) (IKE), plus an H Online article on the end of PPTP

**Added for notes**

- [RFC 4303: IP Encapsulating Security Payload (ESP)](https://www.rfc-editor.org/rfc/rfc4303)
- [RFC 7296: Internet Key Exchange Protocol Version 2 (IKEv2)](https://www.rfc-editor.org/rfc/rfc7296)

<details>
<summary><b>Image credits (from the course slides)</b></summary>

- L2TP networking diagram: Palo Alto Networks (as credited on the slide)
- ESP packet format: ResearchGate (as credited on the slide)
- WAN connections, VPN tunnels, remote access, site-to-site, VPN and firewalls, PPTP tunnel, AH and ESP mode diagrams: *The InfoSec Handbook*, Chapter 12 (Rao & Nayak, Apress Open)
- Leased vs. shared line, VPN visibility, TLS handshake, VPN protocol types, PPP operation, AH vs. ESP, IPsec architecture and SSL VPN diagrams: uncredited on the slides

</details>
