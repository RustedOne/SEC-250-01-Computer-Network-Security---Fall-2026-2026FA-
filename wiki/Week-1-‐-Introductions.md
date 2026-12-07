Week 1 covers what cybersecurity and information security are, why security matters (and what it costs), how it's implemented through defense-in-depth, a quick history of computer security, the standards and laws you'll keep hearing about, the ethics and law of hacking, and the 10 Commandments of Ethical Hacking.

*Sources: Mod 1 – Introductions & Chapter 01 (slides); Unit 1 – Ethics and Legal Issues (slides); 10 Commandments of Ethical Hacking (slides); *The InfoSec Handbook*, Chapter 1 "Introduction to Security" (Umesh Hodeghatta Rao & Umesha Nayak, Apress Open, 2014); my own class notes from 9/3/2026.*

## Contents

1. [Course Overview & What Is Cybersecurity](#1-course-overview--what-is-cybersecurity)
2. [Why Security Matters](#2-why-security-matters)
   - [The Economics of Cyber](#the-economics-of-cyber)
   - [Can You Choose Not to Care?](#can-you-choose-not-to-care)
   - [Security in Day-to-Day Life](#security-in-day-to-day-life)
   - [The Weakest Link: Humans](#the-weakest-link-humans)
3. [How Security Is Implemented](#3-how-security-is-implemented)
   - [Two Major Approaches](#two-major-approaches)
   - [Defense-in-Depth](#defense-in-depth)
4. [A Quick Evolution of Computer & Information Security](#4-a-quick-evolution-of-computer--information-security)
5. [Information Security](#5-information-security)
   - [Definition & Scope](#definition--scope)
   - [The CIA Triad](#the-cia-triad)
   - [Information Security Today](#information-security-today)
   - [The Role of a Security Program](#the-role-of-a-security-program)
   - [Scenario: Is the Security Adequate?](#scenario-is-the-security-adequate)
6. [Standards, Laws & Frameworks](#6-standards-laws--frameworks)
7. [Ethics & Legal Considerations](#7-ethics--legal-considerations)
   - [Ethics vs. Legal](#ethics-vs-legal)
   - [Ethical Dilemmas](#ethical-dilemmas)
   - [The Computer Fraud and Abuse Act](#the-computer-fraud-and-abuse-act)
   - [Cybercrime](#cybercrime)
   - [Compliance Overview](#compliance-overview)
8. [The 10 Commandments of Ethical Hacking](#8-the-10-commandments-of-ethical-hacking)
9. [My Class Discussion Notes](#9-my-class-discussion-notes)
10. [Sources & Credits](#10-sources--credits)

---

# 1. Course Overview & What Is Cybersecurity

**TL;DR of the course:** we'll explore security topics, vulnerabilities, targets, risks, the methods used to exploit vulnerabilities, and the ways to secure systems. Don't sweat unfamiliar terms; they get picked up as the course goes.

**Cybersecurity** is *the method of defending computer systems, networks, and data from illegal access, harm, or utilization.* It isn't just technology. It's made up of:

| Part | Example |
| --- | --- |
| **Methods** | Encrypting data, segmenting a network |
| **Processes** | Patch management, incident response |
| **Tools** | Firewalls, antivirus, SIEM |
| **Behaviors** | Not clicking phishing links, locking your screen |
| **Policies** | Password policy, acceptable use policy |

The slides open with the main categories of recent security events: **data breaches, malware, software vulnerabilities, social engineering,** and **emerging technologies** (AI included).

The handbook opens with two real 2013 examples:

- **BREACH attack (Black Hat 2013).** Researchers showed they could pull secrets out of HTTPS-encrypted web traffic in under 30 seconds by injecting text into requests and watching how the compressed response size changed.
- **NSA undersea cable tapping (Snowden leaks).** The PRISM "direct access" turned out to include tapping the cables between companies' data centers, where traffic was unencrypted. Google, Microsoft, and Yahoo responded by encrypting that internal traffic.

The lesson from both: *even "secure" systems have gaps, and attackers look for the weakest point.*

---

# 2. Why Security Matters

The handbook's core idea: **security is protecting what you (or others) have.** That includes physical assets and non-physical ones like confidential data, intellectual property, research, and the safety of your customers. *"Earning is difficult, but losing is extremely easy."*

Attackers' motives vary: money, revenge, damaging a competitor's reputation, stealing strategy or IP, terrorism, or just the thrill and bragging rights.

> **Note:** The handbook separates a **hacker** (anyone skilled at breaking into systems, including security experts hired to find holes) from a **cracker** (a hacker who breaks in for criminal gain). The same tools, like **Nmap, Nessus, or Metasploit**, harden a network in an auditor's hands and attack it in a cracker's.

## The Economics of Cyber

**Security costs money, but does not generate profit.**

| Cost type | Examples |
| --- | --- |
| **Equipment** | Firewalls, antivirus, Security Information & Event Monitoring (SIEM) |
| **Slows down processing** | Passwords, authentication, the constant process of being "secure" |
| **Personnel** | Production time, expertise, training |

Since it doesn't make money directly, security has to be justified by the losses it prevents. The slide gives the **Return on Investment (ROI)** formula for a security control:

```text
ROI = (reduction in risk "$" − cost of control) / cost of control
```

> **Note (added example):** A control costs **$20,000** and cuts expected losses by **$50,000**. ROI = (50,000 − 20,000) / 20,000 = **1.5, or 150%**. A negative ROI means the control costs more than the risk it removes.

## Can You Choose Not to Care?

*Um . . . no!* Certainly not in this discipline.

| What's at risk | What may be vulnerable |
| --- | --- |
| Identity theft | Email |
| Money ($$$$$$$) | Humans |
| Intellectual property | Security cameras |
| Data integrity | |

The slide also shows a scale of how much we know about the future:

| Level | Meaning |
| --- | --- |
| **Ignorance** | Possible futures are unknown or unimagined |
| **Uncertainty** | Possible futures are known, but we can only assign them subjective possibilities |
| **Risk** | Possible futures are known, and we can assign them scientific probabilities |
| **Certainty** | The future is known |

Security work tries to move threats from *ignorance* and *uncertainty* into *risk*, where they can be measured and managed.

The handbook's list of what happens when you don't care includes stolen debit cards and drained accounts, stolen laptops with proposals on them, overheard and patented ideas, ATMs towed away, ransomware, pirated software, identity theft, phishing, card cloning, fake social media profiles, malicious email attachments and browser add-ons, rogue wireless access points, and misused surveillance cameras. Even poor maintenance of a UPS or cabling counts, because it hurts availability.

## Security in Day-to-Day Life

- Airport **TSA** didn't exist before **2001**.
- **Online shopping** wasn't really a thing before **1995**.

Discussion questions: *Where do you see security in your daily life? What will security look like in 2035?*

## The Weakest Link: Humans

What's the primary "weak factor" in security? **Yep, it's us humans!**

| Problem | Why it matters |
| --- | --- |
| **Passwords** | Weak, reused, or none at all |
| **Training** | Do we even know what "secure" is and how to get there? |
| **Behavior** | Both internal threats (employees) and external threats |

---

# 3. How Security Is Implemented

It varies by the business and its needs:

| What's protected | Typical controls |
| --- | --- |
| **Rooms & buildings** | Locks, alarms, fences, guards, dogs |
| **Stored data** (data at rest) | Firewall, antivirus, encryption, authentication, regular updates |
| **Transient data** (data in transit) | Firewall, encryption, data loss prevention (DLP) |

## Two Major Approaches

Things to live by:

1. **Limit access** to only those that need it. *(Access control. See [Week 3](Week-3-‐-Access-Controls).)*
2. **Transform data** so it's only readable to those who need it. *(Encryption. See [Week 6](./Week-6:-Crypto).)*

## Defense-in-Depth

Really, it's all about **defense-in-depth**:

- Information systems are increasingly complex, with many components operating at many layers.
- Vulnerabilities have been found at every layer.
- So **every layer, device, and communication needs to be secured.**

<img src="images/week-1/multi-layer-information-system.png" alt="Network diagram of several connected sites (public internet, control center, local area networks and SCADA areas) showing how many components and links make up one information system" width="420">

<img src="images/week-1/defense-in-depth-layers.png" alt="Defense-in-depth diagram: concentric rings labeled External Network, Internal Network, Host, Application and Data, with the caption that a multi-layered defense lets a defense succeed even if one or more measures fail" width="550">

| Layer (outside → in) | Example controls |
| --- | --- |
| **External network** | Perimeter firewall, DDoS protection |
| **Internal network** | Segmentation, IDS/IPS |
| **Host** | Antivirus/EDR, patching, host firewall |
| **Application** | Secure coding, input validation, authentication |
| **Data** | Encryption, backups, access control lists |

The idea is that **a multi-layered defense still works if one or more measures fail.** An attacker who gets past the firewall still has to beat the host, the app, and the encryption.

---

# 4. A Quick Evolution of Computer & Information Security

| Era | What happened | Security impact |
| --- | --- | --- |
| **1950s–60s** | Mainframes (used partly for code-breaking after WWII) | Security = **physical**: guards, badges, keys, locked rooms |
| **Mid-1960s** | **Multi-user time-sharing** systems: many users share the same hardware and OS | Users who don't trust each other share a machine, so **file access control** is needed |
| **1964** | **MULTICS** project begins at MIT | Built with security as a requirement; data marked "Confidential," "Classified," etc. |
| **1969** | **ARPANET**, the first wide-area packet-switched network with distributed control | Built for sharing, not security. First nodes: UCLA, Stanford Research Institute, UC Santa Barbara, University of Utah |
| **1969–1973** | **UNIX** written at Bell Labs; rewritten in **C** in 1973 | User IDs and passwords, different levels of access, file-level restrictions |
| **Mid-70s–80s** | Microprocessors lead to **PCs**, LANs, and WANs, most of them proprietary | More connected machines, more complex security |
| **Until mid-90s** | Campuses had only a few machines on the Internet; email over command-line programs, slow serial lines, or phone modems | Viruses spread on **floppy disks**, not the network. *Can you imagine?* |
| **Early 90s** | Tim Berners-Lee at CERN creates the **World Wide Web**; it's opened to the public in April 1993 | The web becomes a huge new attack surface |
| **Mid–late 90s** | Every desktop gets TCP/IP and Internet access | **Each computer is a threat vector**, much like IoT and personal devices today |

> **Correction:** The handbook says MULTICS was sponsored by "Honeywell, GE, and MIT" and that Honeywell dropped out. The original partners were **MIT, General Electric, and Bell Labs**. **Bell Labs** dropped out in 1969, and Honeywell got involved later when it bought GE's computer business in 1970. The book also misspells the UNIX creators' names: they are **Ken Thompson** and **Dennis Ritchie**. UNICS stood for *Uniplexed Information and Computing Service*.

> **Clarification:** The slide says "1973: UNIX written in C; TCP/IP included." UNIX was rewritten in C in 1973, but TCP/IP didn't exist yet. It was standardized in the early 1980s, ARPANET switched to it on January 1, 1983, and BSD UNIX (4.2BSD, 1983) was the version that made it widespread.

<img src="images/week-1/early-mainframe.jpg" alt="Black-and-white photo of a room-sized early mainframe computer made of tall cabinets" width="300">

<img src="images/week-1/time-sharing-os.png" alt="Diagram of a time-sharing operating system: six users connected around one CPU, which serves them in turn through an active link" width="420">

<img src="images/week-1/arpanet-1969-map.png" alt="Map of the ARPANET in December 1969 showing four nodes: SRI, UCSB, UCLA and Utah" width="450">

<img src="images/week-1/unix-family-tree.png" alt="UNIX family tree: UNICS (1969), Fifth, Sixth and Seventh Editions, then the split into System V (1983) and BSD (1979), with commercial versions like SunOS, HP-UX, AIX, IRIX, ULTRIX and NeXTStep" width="320">

<img src="images/week-1/early-personal-computer.jpg" alt="An early beige personal computer with a built-in keyboard, two floppy drives and a small monitor" width="200">

<img src="images/week-1/lan-vs-wan.png" alt="Side-by-side diagram: a LAN connecting a laptop, computer, tablet and phone to one router and the internet, versus a WAN linking several separate networks" width="400">

<img src="images/week-1/early-www-browser.png" alt="Screenshot of the first World Wide Web browser on a NeXT computer, showing CERN's early web pages" width="450">

<img src="images/week-1/tcp-ip-layers.png" alt="TCP/IP model layers with example protocols: Application (HTTP, RDP, DNS, SMTP, Telnet, SNMP), Transport (TCP, UDP), Internet (ICMP, IGMP, ARP, IP, IPsec), Network Access (Ethernet, Token Ring, PPP, Frame Relay)" width="500">

| TCP/IP layer | Example protocols |
| --- | --- |
| **Application** | HTTP, RDP, DNS, SMTP, Telnet, SNMP |
| **Transport** | TCP, UDP |
| **Internet** | ICMP, IGMP, ARP, IP, IPsec |
| **Network Access** | Ethernet (IEEE 802.3), Token Ring, PPP, Frame Relay |

*(TCP/IP and networking get covered in depth in [Week 8](./Week-8:-Network-Security).)*

---

# 5. Information Security

## Definition & Scope

**Information security** protects information and information systems from unauthorized users **accessing, using, modifying, or destroying** the information.

The handbook adds the **Committee on National Security Systems (CNSS)** definition: protecting information and its critical elements, including the systems and hardware that **use, store, and transmit** it. It's achieved through policies, guidelines, procedures, governance, and software.

Information security spans:

- **Technology:** hardware and infrastructure, operating systems, networks, applications, software systems, utilities, and tools.
- **People** (helpful or harmful): employees, contractors, system providers, hackers, and crackers.

> **Note:** The professor's notes on the Ethics slides point out that *information security, computer security, data security,* and *information assurance* are often used interchangeably. They share one goal: protecting the **Confidentiality, Integrity, and Availability (CIA)** of data. Information security also covers whether information is genuine (integrity).

Various tools are developed daily to fight compromises, and many standards and guidelines exist to reduce breaches. The course explores them as it goes.

## The CIA Triad

<img src="images/week-1/cia-triad.png" alt="The CIA triad: a triangle with Confidentiality at the top and Integrity and Availability at the bottom corners, around Information Security in the center" width="400">

| Principle | Meaning | Example attack | Example control |
| --- | --- | --- | --- |
| **Confidentiality** | Only authorized people can read it | Data breach, eavesdropping | Encryption, access control |
| **Integrity** | It hasn't been changed without authorization | Tampering with records | Hashes, digital signatures |
| **Availability** | It's there when authorized users need it | DoS attack, ransomware | Backups, redundancy |

*(Covered in depth in [Week 2](Week-2-‐-Key-Concepts-and-Principles).)*

## Information Security Today

**Information is anything that is communicated in any form.** Any compromise of it can cost the people involved their reputation, money, or more.

**Pro Tip:** *All forms of technology are under attack*: the Internet, credit and debit cards, ATMs, bank portals, cloud services, and the chips in everything from cars to fridges.

Types of data you might need to protect (from the slide): **geographical, cultural, scientific, financial, statistical, meteorological, natural,** and **transport.**

<img src="images/week-1/data-breach-cost-2019-2023.png" alt="Bar chart of the average total cost of a data breach: $3.92M in 2019, $3.86M in 2020, $4.24M in 2021, $4.35M in 2022 and $4.45M in 2023, from IBM's 2023 Cost of a Data Breach Report" width="500">

| Year | Average total cost of a data breach (IBM) |
| --- | --- |
| 2019 | $3.92 million |
| 2020 | $3.86 million |
| 2021 | $4.24 million |
| 2022 | $4.35 million |
| 2023 | $4.45 million |

> **Modern note:** IBM's 2024 report put the global average at **$4.88 million**. The 2025 report shows it falling to **$4.44 million**, the first drop in five years. Meanwhile the **U.S. average hit a record $10.22 million**.

Other points from the handbook:

- **Thieves vs. authorities is a constant race,** and the police often learn a new technique only after criminals have used it. Security staff and attackers are in the same race.
- **Cloud computing** has big benefits but new risks. Users wonder whether their data is safe in the cloud, hackers bet that it isn't, and security specialists have to make sure it is.
- **100% foolproof security isn't possible.** There are always hidden issues. But not fixing the *known* ones is an injustice to your organization, your customers, and everyone else.
- *"An ounce of prevention is worth a pound of cure."* Do risk assessment up front and build security in from the **requirements phase**, through design, development, testing, and deployment (secure coding).
- Organizations also need to understand the **residual risk**, meaning what's left after their controls are in place.

> **Modern note:** The handbook's stats come from the 2013 Norton Report: 63% of people owned smartphones, nearly half skipped basic mobile security, cybercrime cost $113 billion a year, and 49% used personal devices for work. Its claim that "more than 30% of people" are online is also old. The ITU estimated about **5.5 billion people (68% of the world) were online in 2024.**

## The Role of a Security Program

- **Awareness is the number one step** in both physical security and information security. Leaving a laptop visible in a car or using a weak work password are awareness failures.
- Awareness training must cover **everyone** with access: permanent and temporary employees, contractors, vendors, and customers.
- It must be **ongoing**, not one-and-done. New hires need training, and new risks appear as the organization changes.
- *"Knowing but not doing is equivalent to not knowing at all."*
- Back it up with **audits, assessments, and compliance checks** by competent, independent people. A compliance report nobody acts on is as bad as no check at all, and it can even become a liability.

The Tools, Standards & Guidelines slide shows how an organization's security documents fit together:

<img src="images/week-1/policies-standards-procedures-guidelines.png" alt="Pyramid with Policies (why) at the base, then Standards (what), Procedures (how), and Guidelines at the top" width="450">

| Document | Answers | Example |
| --- | --- | --- |
| **Policy** | **Why** we do it (high-level rules from management) | "All company data must be protected from unauthorized access." |
| **Standard** | **What** is required | "Passwords must be at least 14 characters." |
| **Procedure** | **How** to do it, step by step | "To reset a password, open a ticket, verify ID, then..." |
| **Guideline** | Recommended, not mandatory | "Consider using a password manager." |

## Scenario: Is the Security Adequate?

> A hospital provides the security its vendor requires to satisfy government regulations. Records are kept on a server secured with passwords and firewalls. Later, an attacker steals a list of patients and their current medications. It turns out a former employee now works at another hospital that uses the same application, and a flaw in it let her access her previous hospital's records.
>
> - What's the potential damage?
> - Who is liable?

**Things to think about:** meeting the *minimum* required by a vendor or a regulation isn't the same as being secure. Think about patient privacy (HIPAA), the vendor's responsibility for the flaw, and whether the hospital removed the former employee's access.

---

# 6. Standards, Laws & Frameworks

*Just become familiar with them. To level up, start reviewing them!*

| Acronym | Full name | What it covers |
| --- | --- | --- |
| **ISO/IEC 27001** | Information security management systems (ISMS): Requirements | International standard for running a security program; organizations can be certified |
| **PCI DSS** | Payment Card Industry Data Security Standard | Anyone who stores, processes, or transmits credit card data |
| **COBIT** | Control Objectives for Information and Related Technologies | IT governance framework from ISACA |
| **HIPAA** | Health Insurance Portability and Accountability Act (1996) | U.S. health information privacy and security |
| **FISMA** | Federal Information Security Management Act (2002) | Security programs for U.S. federal agencies |
| **FIPS** | Federal Information Processing Standards | NIST standards for federal systems (e.g., FIPS 140 for crypto modules) |
| **FERPA** | Family Educational Rights and Privacy Act (1974) | U.S. student education records |
| **GDPR** | General Data Protection Regulation (EU, 2018) | Personal data of people in the EU, wherever the company is |
| **CCPA** | California Consumer Privacy Act (2018) | California residents' personal data |

The handbook also mentions **PA-DSS** (payment applications), **ISO 20000-1** (IT service management), **SOX** (Sarbanes-Oxley, financial reporting), the **COSO** framework, and **ISO/IEC 15408** (the Common Criteria for evaluating IT security products).

> **Modern note:** Current versions are **ISO/IEC 27001:2022**, **PCI DSS v4.0.1**, and **COBIT 2019**. FISMA was updated in 2014 as the Federal Information Security *Modernization* Act. The CCPA was expanded by the **CPRA** (2020). PA-DSS was retired in 2022 and replaced by the PCI Secure Software Standard.

> **Correction:** The handbook lists "ISO/IEC 18405:2008" for the IT security evaluation method. The correct number is **ISO/IEC 18045**.

---

# 7. Ethics & Legal Considerations

## Ethics vs. Legal

- **Ethics** deals with what is good and bad (right and wrong). It's more **subjective**, based on individual judgment.
- **Legal** means abiding by the existing law in a jurisdiction. It should be more **objective**.

The core ethical values in cybersecurity:

| Value | Meaning |
| --- | --- |
| **Security** | Protection of entities and assets |
| **Privacy** | Freedom from interference or intrusion |
| **Fairness** | Actions and processes that are morally right and equitable |
| **Accountability** | Responsibility for actions taken |

**These values can come into conflict.** That's where ethical dilemmas come from.

| | Ethical | Not ethical |
| --- | --- | --- |
| **Legal** | Authorized penetration test | Slavery before abolition (the slide's example) |
| **Not legal** | Breaking into a social media site to expose violent criminal behavior (the slide's example) | Ransomware attack |

> **Clarification:** The slide says slavery was legal "prior to 1863." The Emancipation Proclamation (1863) only applied to Confederate states. Slavery wasn't abolished nationwide until the **13th Amendment in December 1865**.

## Ethical Dilemmas

| Conflict | Case | The tension |
| --- | --- | --- |
| **Security vs. Privacy** | After the December 2015 San Bernardino terrorist attack, the FBI wanted into one of the shooters' iPhones to see if others were involved. Apple refused to build software that bypasses iPhone security. | Investigating a terror attack vs. protecting every iPhone user's privacy. Privacy is often sacrificed to improve security. |
| **Fairness vs. Privacy** | You have to disclose your income to the government. | You give up some privacy so everyone is taxed fairly. |
| **Accountability vs. Security** | The 2012 Steubenville, Ohio rape case: two football players assaulted a girl and shared it on social media. An Anonymous hacker broke into a team fan site and leaked the material. | Holding attackers accountable vs. the law against breaking into systems. The hacker was punished more harshly than one of the rapists. |
| **Fairness vs. Accountability** | Mandatory minimum sentences | Treating every case the same may not be fair. Robbing someone to buy drugs isn't the same as stealing to feed your kids. |

> **Clarification (San Bernardino):** The FBI wanted access to a single work-issued **iPhone 5C**, not several. A judge ordered Apple to help, and Apple fought it. The Justice Department dropped the case in March 2016 after a third party unlocked the phone without Apple.

> **Clarification (Steubenville):** The slide says officials didn't want to pursue the case. In fact the two players had already been **arrested in August 2012**, and the hack came **four months later**, in December 2012. The players were convicted in juvenile court in 2013 and got **one and two years**. The hacker, Deric Lostutter ("KYAnonymous"), pleaded guilty to conspiracy to access a computer without authorization and lying to the FBI, and got **two years in federal prison** in 2017. His co-conspirator got eight months. So his sentence was longer than one player's and equal to the other's.

## The Computer Fraud and Abuse Act

The **CFAA (18 U.S.C. § 1030)** is the main U.S. federal anti-hacking law.

| Section | What it outlaws |
| --- | --- |
| **§ 1030(a)(1)** | **Computer espionage.** Based on the Espionage Act of 1917, but also covers "foreign relations" info, not just "national defense" |
| **§ 1030(a)(2)** | Computer **trespassing** and taking government, financial, or commerce info |
| **§ 1030(a)(3)** | Trespassing in a **government** computer |
| **§ 1030(a)(4)** | Committing **fraud** with a computer |
| **§ 1030(a)(5)** | **Damaging** a protected computer (including viruses and worms) |
| **§ 1030(a)(6)** | **Trafficking in passwords** of a government or commerce computer |
| **§ 1030(a)(7)** | **Threatening** to damage a protected computer (extortion) |
| **§ 1030(b)** | **Conspiracy** to violate (a) |
| **§ 1030(c)** | **Penalties** |

On top of federal law, there are **state** and **local** statutes too. There's no single U.S. cybersecurity law, just a patchwork.

> **Modern note:** In ***Van Buren v. United States* (2021)**, the Supreme Court narrowed "exceeds authorized access." Misusing data you're *allowed* to reach isn't a CFAA crime by itself. In 2022 the Justice Department also said it won't charge **good-faith security research** under the CFAA. Neither change makes unauthorized testing legal, so **always get written permission** (see Commandment 3 below).

> **Note:** The CFAA traces back partly to the 1983 movie ***WarGames***. President Reagan saw it and asked whether something like that could really happen, which led to the first federal computer security directive (1984) and then the CFAA (1986).

## Cybercrime

Activities generally treated as cybercrime:

- Unauthorized access
- **DoS** (intentionally damaging a system by knowingly transmitting something)
- Phishing
- Infecting IT systems with malware
- Identity theft
- Electronic theft
- **Unsolicited pentesting** (if it causes damage or obtains data)
- Any other activity that harms or threatens the security, confidentiality, integrity, or availability of any IT system, infrastructure, network, device, or data
- **Dubious:** selling or possessing hacking tools

## Compliance Overview

**Compliance** means meeting controls to protect information. The slides (based on Dark Cubed's guide) lay out six steps:

1. **Identify the type of data** and its requirements. Storing credit card data is different from storing student or patient data, and needs different controls.
2. **Put someone in charge**, such as a Chief Information Security Officer (CISO).
3. **Conduct a risk assessment.**
4. **Respond** to the risk assessment with technical controls.
5. **Implement** policies, procedures, and process controls.
6. **Review and test.**

### Ethics & legal at a glance

| Term | Key idea |
| --- | --- |
| Ethics | Good vs. bad, based on individual judgment |
| Legal | Based on law; should be objective |
| Ethical dilemma | A conflict between ethical values |
| Statutes | Federal (like the CFAA), state, and local |
| Cybercrime | Unauthorized access, DoS, phishing, malware, theft... |
| Compliance | Meeting the controls required for your type of data |

---

# 8. The 10 Commandments of Ethical Hacking

*Thou shalt...*

| # | Commandment | What it means |
| --- | --- | --- |
| 1 | **Set goals** | Decide what you want to accomplish (map and fingerprint a network, find rogue wireless access points, pentest a network or a physical location). The goal must be clear between you and your customer. Use a **contract** and a **non-disclosure agreement (NDA)** to protect you both. |
| 2 | **Plan your work** | Identify the networks to test, when testing happens, and the techniques you'll use. **Get the customer's approval of the plan.** |
| 3 | **Obtain permission** | Permission **MUST** be obtained. If you think "asking forgiveness is easier than asking permission," *your request for forgiveness may be from prison.* The contract should authorize you to follow the plan, require any changes in writing, and say the customer will back you in legal action as long as you stick to the contract. |
| 4 | **Work ethically** | Conform to accepted standards of conduct. Keep information confidential (it's sensitive and can't be shared), follow organizational policies and procedures, and ensure legal compliance. |
| 5 | **Keep records** | Log all work, back up your logs, record the time and date of every test, and record data even from tests that fail. |
| 6 | **Respect the privacy of others** | **You** are responsible for the security of the data you collect. Failing to secure and encrypt private info can cause contract and legal problems. Don't collect data outside your contract (**no snooping**). |
| 7 | **Do no harm** | Stick to the plan (or renegotiate it), understand and control your tools, and **practice on a test system, not a client.** |
| 8 | **Use the scientific process** | Set quantifiable goals that can be measured and completed. Use consistent, repeatable testing methods, and explain any discrepancies in results. |
| 9 | **Do not covet others' tools** | Better to be an expert at one tool than a novice at many. Get very good at the tools your job needs. **Don't pirate software**, especially on a client's system. |
| 10 | **Report all findings** | Give periodic (daily or weekly) reports for long tests. Report high-risk vulnerabilities **as soon as you find them**. Don't hide results even if they make you look bad, and don't fabricate results to justify the cost. |

> **Note:** Commandments 1–3 (goals, plan, permission) are what separate an **ethical hacker** from a criminal under the CFAA. The same scan is legal with a signed contract and a crime without one.

---

# 9. My Class Discussion Notes

*My own notes from the 9/3/2026 class, lightly cleaned up. Slide content from that class has been merged into the sections above.*

**General**

- Do further research into **Hugging Face** (a site that hosts AI models and datasets).
- Be worried about AI, as it is super interesting, yet worrying. AI will change a lot. (No kidding.)
- Upgrade to a **DuckDuckGo / Firefox / uBlock Origin** combo for privacy.

> **Note:** uBlock Origin works fully on Firefox. Chrome dropped support for the extension format it relied on, so on Chrome only the reduced "uBlock Origin Lite" is available.

**What are Cyberspace and Cybersecurity**

- Online privacy is becoming a hotter topic.
- The Internet is still the Wild West. It was not designed to be what it is today.
- The **web** is a collection of information that is located through an Internet connection.
- English and Chinese are the biggest languages on the Internet.
- Bigger subnets are forming on the Internet.
- No **R.A.B.I.D.S.** or **Bartmoss** events. VERY BAD.

> **Note:** R.A.B.I.D.S. and Rache Bartmoss come from the *Cyberpunk* universe. In that story, Bartmoss's rogue AI programs wrecked the global NET so badly it had to be walled off. It's a fictional picture of the kind of worst-case cyber event to avoid.

> **Clarification:** The web and the Internet aren't the same thing: the web (pages and links) is one service that runs *on* the Internet (the global network), alongside email, gaming, streaming and more.

> **Clarification:** English and Chinese are the top two languages by **number of Internet users**. By **amount of web content**, English is far ahead and Chinese ranks much lower.

**Malware & threats**

- **WannaCry** was really weird: it skipped some computers and hit others.
- In today's era there are a lot more copycat AIs that can make far more dangerous viruses, worms, etc.
- Screwworms bad.

> **Clarification:** WannaCry (2017) spread through the **EternalBlue** exploit in Windows' old **SMBv1** file-sharing protocol. Computers that had installed Microsoft's March 2017 patch, or had SMBv1 blocked, weren't hit, which is why it looked random. It also stopped spreading once a researcher registered its built-in **"kill switch" domain**. *(More on malware in [Week 5](./Week-5:-Malware).)*

> **Note:** The **New World screwworm** is a flesh-eating fly larva that infests livestock, not a computer worm. Its spread north through Mexico toward the U.S. was in the news in 2025.

**Laws, movies & misc.**

- You can now get arrested for bad-mouthing data centers.
- ***WarGames*** (1983) is more relevant than ever. *(See the note in the [CFAA section](#the-computer-fraud-and-abuse-act).)*
- Resource drain loop with old stuff in electronics.

> **Clarification:** I couldn't find a U.S. law that makes criticizing data centers a crime. This was probably about a specific news story from class, such as protesters arrested for trespassing or other conduct, not for what they said.

**Computer care**

- Computers start acting slow or glitchy when left on too long, because background junk piles up in short-term memory (RAM) and heat builds up inside the case.
- Restart your computer often.

> **Clarification:** The slowdown is real: programs with **memory leaks** and leftover background processes fill RAM, and a restart clears it and installs pending updates. But leaving a computer on doesn't permanently **degrade** it, and restarting doesn't protect the hardware. Good cooling and clean vents are what handle the heat.

**Aviation**

- A plane thinking it is below sea level is very bad. It might also be what happened to the Malaysian flight.

> **Clarification:** Bad altitude readings can be dangerous. But the cause of **Malaysia Airlines Flight 370** (2014) has never been determined, and no official investigation has found that a false altitude reading was involved.

---

# 10. Sources & Credits

**Class materials**

- *Mod 1 – Introductions & Chapter 01*, SEC-250 slides (Champlain College)
- *Unit 1 – Ethics and Legal Issues*, SEC-250 slides. These cite: [Computer Fraud and Abuse Act (Wikipedia)](https://en.wikipedia.org/wiki/Computer_Fraud_and_Abuse_Act); ICLG, [*Cybersecurity Laws and Regulations: USA*](https://iclg.com/practice-areas/cybersecurity-laws-and-regulations/usa); Dark Cubed, *Complete Guide to Cybersecurity Compliance*.
- *10 Commandments of Ethical Hacking*, SEC-250 slides. These cite: [Dummies.com, "Obeying the Ten Commandments of Ethical Hacking"](https://www.dummies.com/programming/networking/obeying-the-ten-commandments-of-ethical-hacking/); [McMaster University CAS Wiki, "Ethical Hacking"](http://wiki.cas.mcmaster.ca/index.php/Ethical_Hacking).
- Umesh Hodeghatta Rao & Umesha Nayak, *The InfoSec Handbook: An Introduction to Information Security*, Chapter 1 (Apress Open, 2014)

**Added for corrections and modern notes**

- [IBM, *Cost of a Data Breach Report 2025*](https://www.ibm.com/think/x-force/2025-cost-of-a-data-breach-navigating-ai)
- [U.S. Attorney's Office, E.D. Kentucky: Lostutter sentencing (2017)](https://www.justice.gov/usao-edky/pr/winchester-man-sentenced-24-months-illegally-hacking-website-and-lying-federal-agents)
- [Apple–FBI encryption dispute (Wikipedia)](https://en.wikipedia.org/wiki/Apple%E2%80%93FBI_encryption_dispute)

<details>
<summary><b>Image credits (from the course slides)</b></summary>

The slides don't list sources for their images. Watermarks visible on the images:

- Time-sharing operating system diagram: BYJU'S
- CIA triad diagram: GeeksforGeeks
- Average cost of a data breach chart: Ekran System, using data from IBM's 2023 Cost of a Data Breach Report
- Defense-in-depth, ARPANET 1969 map, UNIX family tree, TCP/IP layers, LAN vs. WAN, policy pyramid, mainframe, early PC and early web browser images: uncredited on the slides

</details>
