Week 2 covers the key concepts and principles of information security: what infosec protects, the four layers of security, defense-in-depth, threats, security frameworks, people/process/technology and policies, the CIA triad (plus the Parkerian Hexad), the security implementation cycle from risk assessment to crisis management, and NIST's eight principles of information security.

*Sources: Mod 2 – Key Concepts and Principles (slides, PDF); Week 2 – Key Concepts and Principles (slides, PowerPoint version of the same deck); *The InfoSec Handbook*, Chapter 3 "Key Concepts and Principles" (Rao & Nayak, Apress Open, 2014), assigned as homework; my own class notes.*

## Contents

1. [What Information Security Is](#1-what-information-security-is)
   - [Objectives of InfoSec](#objectives-of-infosec)
   - [Consequences of Inadequate InfoSec](#consequences-of-inadequate-infosec)
   - [How the Requirements Changed](#how-the-requirements-changed)
2. [The Layers of Security](#2-the-layers-of-security)
   - [Communications Security](#communications-security)
   - [Physical Security](#physical-security)
   - [Software Security](#software-security)
   - [Human/Personnel Security](#humanpersonnel-security)
   - [Comprehensive Security: Defense-in-Depth](#comprehensive-security-defense-in-depth)
3. [Security Threats](#3-security-threats)
4. [Security Architecture & Frameworks](#4-security-architecture--frameworks)
   - [Controls at Each Layer](#controls-at-each-layer)
   - [Key Terms](#key-terms)
   - [Security Frameworks](#security-frameworks)
   - [Scenario: Go Live in 1 Hour](#scenario-go-live-in-1-hour)
5. [People, Procedures & Technology](#5-people-procedures--technology)
6. [The CIA Triad & the Parkerian Hexad](#6-the-cia-triad--the-parkerian-hexad)
7. [The Security Implementation Cycle](#7-the-security-implementation-cycle)
   - [Risk Assessment](#risk-assessment)
   - [Planning and Architecture](#planning-and-architecture)
   - [Mind the Gap Analysis](#mind-the-gap-analysis)
   - [Implementation and Deployment](#implementation-and-deployment)
   - [Operations](#operations)
   - [Monitoring](#monitoring)
   - [Legal Compliance and Audit](#legal-compliance-and-audit)
   - [Crisis Management](#crisis-management)
8. [Principles of Information Security (Homework)](#8-principles-of-information-security-homework)
9. [My Class Discussion Notes](#9-my-class-discussion-notes)
10. [Sources & Credits](#10-sources--credits)

---

# 1. What Information Security Is

**Information security** refers to the processes and methodologies that are designed to protect sensitive information or data from **unauthorized access, use and misuse, disclosure, modification, destruction, or disruption.**

- It also covers the **validity or genuineness** of the information, and the **rejection of false information** received from others.
- The terms **"information security," "computer security," "data security,"** and **"information assurance"** are frequently used interchangeably.
- Their common goal is to protect the **Confidentiality, Integrity, and Availability (CIA)** of data.

*(This builds on the definitions in [Week 1](Week-1-‐-Introductions#definition--scope).)*

## Objectives of InfoSec

1. What is the purpose of information security?
2. What are we trying to protect?

The objective of infosec is to protect:

- **Information**
- **People**
- **Systems**
- **Hardware** that stores, transmits, and processes data
- **Resources**

## Consequences of Inadequate InfoSec

What happens if a system is breached? The questions you ask depend on *what* was breached:

| What was breached | Questions to ask |
| --- | --- |
| **Just a password?** | Whose was it? What access does that account have? Is the account still active? |
| **An entire corporate database?** | What data populates it? Who/what has access? Is it encrypted? |
| **An electrical facility?** | *How fast do I have to drive away?!* |

## How the Requirements Changed

- The requirements of information security have changed a lot in the last few decades.
- Security used to be mostly about **physical access**: guarded rooms, locked security cabinets, etc.
- Now, **automated tools** are a necessity for protecting data as it is **stored, transmitted, and processed.**

---

# 2. The Layers of Security

The handbook splits information security into four layers:

| Layer | Includes |
| --- | --- |
| **Communications** (Network) | Network security, data in transit |
| **Physical** | Buildings, rooms, hardware security |
| **Software** | Operating systems, applications, utilities and tools |
| **People** (Human/Personnel) | Awareness, motivation, training |

<img src="images/week-2/four-security-layers-controls.png" alt="Diagram of the four security layers, surrounded by Human or Personnel Security, with Network, Physical and Software Security layers inside and the controls for each listed" width="600">

| Layer | Example controls (from the diagram) |
| --- | --- |
| **Human or personnel security** (wraps everything) | Awareness, training, knowledge, observation and vigilance, understanding errors, following policies and processes |
| **Network security** (including communication security) | Network equipment hardening, correct configuration, secure protocols, strong passwords and encryption keys, firewalls and network IDS/IPS, NAC |
| **Physical security** (including hardware security) | Security staff, physical access control systems (like HID badges and biometrics), visitor control, CCTV monitoring, host/platform hardening, host IDS/IPS, temperature/humidity/water leak controls, fire detection and prevention, antivirus software |
| **Software security** (including OS and application security) | Strong authentication, correct configuration, secure coding, validated inputs, correct processing, regular patching, driver/software updates, database and web server controls, encryption |

The slide also shows a popular industry version with **seven** layers:

<img src="images/week-2/seven-layers-of-cybersecurity.png" alt="The 7 layers of cybersecurity as nested arches: the human layer, perimeter security, network security, endpoint security, application security, data security, and mission-critical assets at the center" width="550">

1. The human layer
2. Perimeter security
3. Network security
4. Endpoint security
5. Application security
6. Data security
7. Mission-critical assets (what everything else protects)

## Communications Security

- **TCP/IP:** since it connects all the things...
- **Network security** became extremely important for protecting data that is being transmitted, and for guaranteeing it isn't **tampered with** in transit. (Protocols like **SSL/TLS** encrypt it.)

## Physical Security

- Physical security is still a significant part of any security system and **cannot be ignored.**
  - Examples of failures: insecure server room doors, keys, IDs, no timeout on systems, network devices left open in a classroom...
- **Hardware security** mostly falls under physical security, even though some hardware components also fall under other layers, such as network security.

## Software Security

- Covers **operating system security, application security,** and **software utilities/tools,** *including the very tools used to provide information security!*
- **More devices == more software == more things that can/do go boom.**
- In practice, **secure design + development + deployment is lagging behind** significantly. *"I'm looking at you, Java..."*

<img src="images/week-2/secure-sdlc.png" alt="Secure Software Development Life Cycle (SSDLC): Requirements (risk assessment), Design (threat modeling and design review), Development (static analysis), Testing (security testing and code review), and Deployment (static assessment and secure configuration)" width="500">

| SSDLC phase | Security activity |
| --- | --- |
| **Requirements** | Risk assessment |
| **Design** | Threat modeling and design review |
| **Development** | Static analysis |
| **Testing** | Security testing and code review |
| **Deployment** | Static assessment and secure configuration |

*(More in [Week 4](Week-4-‐-Software-Security).)*

## Human/Personnel Security

| Factor | The problem, in the users' words |
| --- | --- |
| **Awareness of risks** | *"But I always get .exe's as attachments..."* |
| **Motivation** | *"We have a good security team, so I click stuff..."* |
| **Training** | *"What's a malware?"* |

## Comprehensive Security: Defense-in-Depth

- An effective information security architecture should **consider all layers without omitting any of them.**
- It should also consider their **effectiveness** and have an **integrated view** of all of them.
- **This is defense-in-depth.** *(Introduced in [Week 1](Week-1-‐-Introductions#defense-in-depth).)*

<img src="images/week-2/defense-in-depth-model.png" alt="Detailed defense-in-depth model: layered arches of perimeter, network, endpoint, application and data security around mission-critical assets, with policy management and prevention controls on one side and monitoring and response operations on the other" width="650">

| Layer | Example controls (from the diagram) |
| --- | --- |
| **Perimeter** | Firewall, IDS/IPS, DMZ, VPN, 2FA/MFA, WAF, honeypot, DDoS prevention, web content filter |
| **Network** | Internal firewall, internal IDS/IPS, NAC, network device hardening, wireless and VoIP security |
| **Endpoint** | NGAV/EDR/MDR, endpoint firewall, patch management, disk encryption, file integrity monitoring |
| **Application** | Vulnerability scanning, static and dynamic app testing, WAF, database security |
| **Data** | Data classification, encryption, DLP, PKI, data integrity monitoring, data wiping |
| **Policy management & prevention** | Security policies and compliance, risk management, awareness training, business continuity and disaster recovery plans |
| **Monitoring & response** | SIEM, 24x7 SOC/NOC monitoring, CSIRT, digital forensics, penetration testing, threat intelligence |

---

# 3. Security Threats

*What are some threats? <class erupts with suggestions>*

<img src="images/week-2/external-threats.png" alt="External threats to information security grouped around a center circle: human, physical, legal, other, social and economic, software, communication, and network security threats" width="420">

The handbook groups threats by **origin**: **external** (from outside the organization) and **internal** (from inside, like employees). External threat categories:

| Category | Examples |
| --- | --- |
| **Human** | Social engineering, hackers |
| **Physical** | Theft, fire, flood, power failure |
| **Network** | Eavesdropping, DoS attacks, rogue access points |
| **Communication** | Interception or tampering with data in transit |
| **Software** | Malware, unpatched vulnerabilities |
| **Legal** | Lawsuits, regulatory penalties |
| **Social & economic** | Economic downturns, social unrest |
| **Other** | Natural disasters and anything that doesn't fit elsewhere |

> **Note:** The example threats in this table are mine, added to illustrate each category from the slide's diagram.

---

# 4. Security Architecture & Frameworks

## Controls at Each Layer

<img src="images/week-2/security-architecture-layers.png" alt="Concentric security architecture layers: Physical on the outside, then Access Control, Application, Network, and the Host/Platform security layer at the center" width="380">

| Layer | Controls |
| --- | --- |
| **Access/User** | Authentication/authorization, security clearance |
| **Application** | Controls over web servers, databases, encryption, identity management |
| **Network** | Firewall, IDS, IPS |
| **Platform/Host** | IDS/IPS, antivirus, hardening of servers |
| **Physical** | Locks, fire protection |

## Key Terms

| Term | Definition |
| --- | --- |
| **Authentication** | The process that confirms that only the right people, services, and apps with the right permissions can get organizational resources. *(Proving **who you are.**)* |
| **Authorization** | The right or permission granted to a system entity to access a system resource. *(What you're **allowed to do.**)* |
| **IDS** (Intrusion Detection System) | A network security tool that monitors network traffic and devices for known malicious activity, suspicious activity, or security policy violations. It **detects and alerts.** |
| **IPS** (Intrusion Prevention System) | Identifies malicious traffic and **blocks it** from entering the organization's network. |
| **Hardening of servers** | Reducing a server's **attack surface** (removing unneeded services, closing ports, patching, changing defaults) to guard against ransomware, malware, and other threats. |
| **Access control** | A data security process that lets organizations manage who is authorized to access corporate data and resources. |

*(Access control gets its own week: [Week 3](Week-3-‐-Access-Controls).)*

## Security Frameworks

| Framework | What it is |
| --- | --- |
| [**ISO/IEC 27001:2013**](https://en.wikipedia.org/wiki/ISO/IEC_27001) | Specifies a **management system** meant to bring information security under management control, with specific requirements |
| [**NIST SP 800-39**](https://csrc.nist.gov/pubs/sp/800/39/final) | *Managing Information Security Risk* |
| [**NIST SP 800-53 Rev. 4**](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) | *Security and Privacy Controls for Federal Information Systems and Organizations*, a huge catalog of controls |
| [**SABSA**](https://en.wikipedia.org/wiki/Sherwood_Applied_Business_Security_Architecture) | A *"methodology for developing business-driven, risk and opportunity focused Security Architectures at both enterprise and solutions level that traceably support business objectives"* |

**Pro Tip:** none of them use the same layers, but they all have core layering concepts in common.

> **Modern note:** **ISO/IEC 27001:2022** replaced the 2013 version, and organizations had until October 2025 to move their certifications over. **NIST SP 800-53 Revision 5** (2020) replaced Rev. 4. Rev. 5 drops "Federal" from the title because it's meant for any organization.

## Scenario: Go Live in 1 Hour

<img src="images/week-2/scenario-new-network.png" alt="Network diagram for the scenario: about 20 workstations, three servers, a router or firewall and a connection to the cloud" width="450">

> Imagine you have a brand new network with **20 computers, a web server, a database server, and an email server.** There is no security on any system other than **default passwords.** The boss says you go live in **1 hour.**
>
> - What do you do in that hour?
> - What are the next things you will try to do?

**Things to think about:** with only an hour, focus on what attackers try first. Default passwords are the first thing they guess, and anything facing the Internet gets scanned within minutes. Then think about what can wait until tomorrow and what can't.

---

# 5. People, Procedures & Technology

<img src="images/week-2/people-process-technology.png" alt="Triangle of People, Policies and Processes, and Technology, all connected around Information Security in the center" width="380">

If any one of these isn't **supported and enforced**, then none of them are effective. The best firewall fails if nobody follows the policy, and the best policy fails if people aren't trained on it.

### Policies, Procedures & Processes... Oh My!

Just a few policies an organization might have:

| Policy | Covers |
| --- | --- |
| Information Security Management Systems Policy | The overall security program |
| Access Control Policy | Who gets access to what |
| Information Classification and Handling Policy | Labeling data (public, internal, confidential...) and how to treat each level |
| Physical and Environmental Security Policy | Buildings, rooms, power, fire, climate |
| Acceptable Use of Assets Policy | What you can and can't do with company equipment |
| Clear Desk and Clear Screen Policy | No sensitive papers left out; lock your screen |
| Privacy and Protection of PII Policy | Personally identifiable information |
| Mobile Devices and Teleworking Policy | Phones, laptops, remote work |
| Backup Policy | What's backed up, how often, where |
| Restrictions on Software Installations and Use Policy | Who can install what |
| Protection from Malware Policy | Antivirus, email filtering, etc. |
| Management of Technical Vulnerabilities Policy | Scanning and patching |
| Information Transfer Policy | Sending data outside the organization |
| Communications Security Policy | Network and messaging security |
| Cryptographic Controls Policy | When and how to use encryption, and key management |
| Policy on Supplier Relationships | Security requirements for vendors |

**Procedures and processes** describe **how** the intent of the policies is carried out. *(See the policy/standard/procedure pyramid in [Week 1](Week-1-‐-Introductions#the-role-of-a-security-program).)*

**Question: what's the point of all these policies?** *Hint:* think about consistency, accountability (who's responsible when something goes wrong), and compliance. Most of these policy names line up with the controls in ISO/IEC 27001.

---

# 6. The CIA Triad & the Parkerian Hexad

*CIA... and not the government agency kind.*

| Principle | What it means | Scenarios from the handbook |
| --- | --- | --- |
| **Confidentiality** | Some information is secret, sensitive, or restricted. Disclosing it to the wrong people can compromise a nation's security or strategic installations, or cost a business opportunities, its **first-mover advantage**, its **intellectual property rights**, or people's **privacy.** | Patient medical records are stolen and made public; an admin password is compromised and confidential data stolen |
| **Integrity** | Information is useful and reliable **only if it's accurate and not modified** against the intentions of its originator. Protected by appropriate **authentication, routing protocols, system configuration,** and **application security.** | A fake letter "from a customer" asks you to send information to a supplier; you're given only *part* of the information, which leads you to the wrong decision |
| **Availability** | Information is stored in systems, databases, storage, and the cloud. In a fast-paced world where opportunities are lost quickly, **crucial information must be available at all times.** | Email or the Internet is down when you need to reach a customer; the database you need is down |

The slide illustrates what **losing** each one looks like:

| Loss of... | Example from the slide |
| --- | --- |
| **Confidentiality** | An attacker sniffs confidential data between two users: *"WOW!! Lots of useful data."* |
| **Availability** | **Distributed Denial of Service (DDoS):** an attacker uses many hijacked "slave" computers to flood a server: *"Oh! We are under attack! Nothing works."* |
| **Integrity** | **Unauthorized data modification:** an attacker alters credit ratings on their way from a credit bureau to a bank: *"WOW!! I updated credit ratings of all my friends."* |

<img src="images/week-2/digital-signature-integrity.png" alt="How a digital signature checks integrity: the data is hashed, the signature is decrypted with the signer's public key, and the two hashes are compared" width="320">

One way to protect **integrity** is a **digital signature**. The receiver hashes the data, decrypts the signature with the signer's **public key** to get the original hash, and compares the two. If they match, the data wasn't changed. *(More in [Week 6](./Week-6:-Crypto).)*

The handbook also gives official definitions:

| | U.S. law (44 U.S.C. § 3542, via NIST SP 800-100) | ISO/IEC 27000 |
| --- | --- | --- |
| **Confidentiality** | "Preserving authorized restrictions on information access and disclosure, including means for protecting personal privacy and proprietary information" | "Property that information is not made available or disclosed to unauthorized individuals, entities, or processes" |
| **Integrity** | "Guarding against improper information modification or destruction," including **non-repudiation** and **authenticity** | "Property of protecting the accuracy and completeness of assets" |
| **Availability** | "Ensuring timely and reliable access to and use of information" | "Property of being accessible and usable upon demand by an authorized entity" |

> **Correction:** The handbook cites this as "Chapter 44, Title 35, Subchapter III, Section 3542 of the U.S.C." The law is **Title 44 of the U.S. Code, Chapter 35, § 3542**. Since FISMA was updated in 2014, these definitions are at **44 U.S.C. § 3552**.

**All three must be protected.** Focusing on one at the cost of the others makes an organization less effective. For example, locking data down so tightly that nobody can get to it destroys availability.

### The Parkerian Hexad

**Donn B. Parker** added three more properties to the CIA triad, making six. He pairs them up:

| Pair | Property | Meaning |
| --- | --- | --- |
| 1 | **Confidentiality** | Private or secret; known only to a limited few |
| | **Possession (Control)** | Having control of the information, even if nobody has read it. *A stolen encrypted laptop is a loss of possession, not confidentiality.* Possession can lead to blackmail, extortion, or sabotage. |
| 2 | **Integrity** | Complete and unchanged from its original condition |
| | **Authenticity** | Genuine, valid, and really from who it claims to be from. Parker treats this (and non-repudiation) as separate from integrity. |
| 3 | **Availability** | Accessible and usable right away |
| | **Utility** | Actually *useful*. *Data encrypted with a lost key is still "available" but has no utility.* |

> **Note:** The two italic examples (the stolen encrypted laptop and the lost key) are the standard textbook illustrations of the hexad. They aren't from the slides.

---

# 7. The Security Implementation Cycle

<img src="images/week-2/security-implementation-cycle.png" alt="Security implementation cycle: Risk Assessment, Planning and Architecture, Gap Analysis, Integration and Deployment, Operations, Monitoring and Forensic Analysis, Legal Compliance and Audit, Crisis Management, then back to Risk Assessment" width="420">

This is similar to other design and implementation cycles: software development, network design, architecture.

**Risk Assessment → Planning & Architecture → Gap Analysis → Integration & Deployment → Operations → Monitoring & Forensic Analysis → Legal Compliance & Audit → Crisis Management → (repeat)**

## Risk Assessment

There are many risk management methodologies:

| Methodology | From |
| --- | --- |
| [**ISO 31000:2009**](https://en.wikipedia.org/wiki/ISO_31000), *Risk Management – Principles and Guidelines* | International Organization for Standardization |
| [**OCTAVE**](https://www.sei.cmu.edu/library/introducing-octave-allegro-improving-the-information-security-risk-assessment-process/) (Operationally Critical Threat, Asset, and Vulnerability Evaluation) | Carnegie Mellon's Software Engineering Institute |
| **NIST** [SP 800-30](https://csrc.nist.gov/pubs/sp/800/30/r1/final), [SP 800-39](https://csrc.nist.gov/pubs/sp/800/39/final) & [SP 800-53](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) | National Institute of Standards and Technology |
| **Risk IT** framework | ISACA (the makers of [COBIT](https://en.wikipedia.org/wiki/COBIT)) |

<img src="images/week-2/iso-31000-risk-management.png" alt="ISO 31000 risk management diagram: Principles (clause 3), Framework (clause 4) with mandate, design, implementation, monitoring and improvement, and Process (clause 5) with context, risk identification, analysis, evaluation and treatment" width="550">

> **Clarification:** The slide says "NIST (SP 30, 39 & 53)." Their full names are **SP 800-30** (*Guide for Conducting Risk Assessments*), **SP 800-39**, and **SP 800-53**. It also lists "Risk IT framework by ISACA (COBIT)." Risk IT and COBIT are both ISACA frameworks, but they're separate ones.

> **Modern note:** ISO 31000 was updated in **2018** (*Risk management – Guidelines*).

No matter the method, risk assessment has to be done **methodically and effectively**. It looks at:

- Risks in the context of the **entire organization**
- **Vulnerabilities and threats** to information assets
- **Current controls** already in place
- **Quantification** of the risk, to understand the organization's risk exposure

<img src="images/week-2/purpose-of-risk-assessment.png" alt="Purpose of a cybersecurity risk assessment: protecting digital assets, reducing the risk of breaches and attacks, ensuring compliance, enhancing incident response, allocating resources to high-priority risks, and building trust with stakeholders" width="450">

## Planning and Architecture

- In an **existing organization**, planning may start with planning an effective risk assessment, involving all the relevant stakeholders.
- In a **new organization**, planning can follow the steps suggested by an appropriate framework or methodology.

Plans should:

- Identify the **owners** of activities, roles, and responsibilities.
- Have **schedules** with clear timelines that account for dependencies and constraints.
- Use an **integrated, methodical, well-coordinated approach**, not an ad-hoc one that causes side effects or makes the implementation ineffective.

A good security architecture provides **ease of use** and gives **confidence** to all stakeholders, including business users.

## Mind the Gap Analysis

- **Reveals unknown vulnerabilities.**
  - *Example:* Bob used to work in accounting, but now works in sales. He's still authorized to access the accounting system. *(This is called **privilege creep**.)*
- **Ensures protection systems keep working after changes.**
- Periodic gap analysis checks:
  - Implementation of policies, procedures, and processes
  - Effectiveness of existing protective mechanisms
- This can be done through **periodic risk reassessments**, which lead to new controls through new **risk treatment plans**.

## Implementation and Deployment

- Implementation done in **silos**, rather than organization-wide, **does not provide adequate protection.**
- Security efforts need to be **integrated**, involving all the relevant stakeholders.
- Controls are implemented **based on their dependencies.**

Discussion questions:

- What would be the impact of requiring Champlain **students** to change their password every month?
- What would be the impact of requiring Champlain **staff** to change their password every month?
- Are the risks different for these situations?

> **Modern note:** Monthly password changes are now considered bad practice: people respond by picking weaker passwords or just bumping a number (*Summer2026!* → *Fall2026!*). NIST's final **SP 800-63B Revision 4** (August 2025) keeps rejecting periodic expiration and only calls for a password change after a compromise. Some standards, such as PCI DSS, still require periodic changes.

## Operations

- **Operations** are the day-to-day activities, carried out according to established policies, procedures, and processes.
- **Violations to speed things up, or ignorance,** can have serious consequences.

| Example shortcut | What goes wrong |
| --- | --- |
| Backups are taking up too much space, so the person responsible switches from **nightly to weekly** backups | Up to a week of data can be lost |
| At a big box store, it's easier to keep **one person logged in** than to re-login every time a new cashier takes over | No accountability: you can't tell which cashier did what |

## Monitoring

- Monitoring is an integral part of any activity, business or security.
  - Monitoring threats lets us react to them **effectively and on time.**
  - It's time-consuming: finding all intruder activity manually through logs is a **humongous** job. *#Ugh!*
  - Many tools can monitor, filter, detect, and/or alert:
    - **Firewalls and IDS/IPS** (the slide shows **Snort**, a popular open-source IDS)
    - **Resource usage monitoring**
- If monitoring isn't done on time, systems may become unusable or unavailable.
- **Log analysis** helps us understand causes better and can lead to new defenses.

## Legal Compliance and Audit

**One of the biggest threats to an organization's existence is non-compliance with legal requirements.** Organizations can be **permanently shut down** if the non-compliance is severe!

<img src="images/week-2/compliance-frameworks.png" alt="Cybersecurity compliance frameworks wheel: SOC 2, HIPAA, PCI, ISO 27001, CCPA and GDPR" width="350">

- Laws against misusing IT have to be followed, and understanding them in an IT context may take special skills.
- **Periodic audits** by knowledgeable independent or internal experts are needed.

Compliance checks find problems like these:

- The context changes, but the policies and processes aren't updated.
- New employees join but aren't trained on policies and processes.
- Implementing policies and processes gets low priority.

Organizations should have **strong periodic internal audits**, plus occasional **external audits by independent experts.** Management needs to keep the focus on this, so that if the organization drifts off course, it gets brought back.

*(The specific laws and standards are covered in [Week 1](Week-1-‐-Introductions#6-standards-laws--frameworks).)*

## Crisis Management

- **Crisis Management Plan, Business Continuity Plan (BCP),** and **Disaster Recovery Plan (DRP)** are often used interchangeably.
- Crises can come from **natural disasters,** mistakes by **employees** or **senior management,** or **external attacks** like hackers.
- Organizations need to respond effectively and **restore the business to normal.**
- Every organization should have a well-planned business continuity and crisis management plan, and DR/BC should be part of the planning process.

Key steps:

| Step | What it involves |
| --- | --- |
| **Business Impact Analysis (BIA)** | Identify the **critical business functions** that must continue, and how long the organization can **tolerate** them being down |
| **Business continuity plan** | Clearly identify the **roles and responsibilities** of all stakeholders |
| **Training & testing** | Train stakeholders and **test the plan**, so it actually works when it's needed |
| **Crisis declaration** | Not every event is a crisis. **Empower a senior person** with the maturity and knowledge to declare one. |

> **Clarification:** The terms overlap but aren't identical. A **BCP** keeps the *business* running during a disruption, a **DRP** restores the *IT systems and data*, and **crisis management** covers leadership, communication, and decision-making during the event.

### Implementation cycle at a glance

| Phase | Key question |
| --- | --- |
| Risk assessment | What could go wrong, and how bad would it be? |
| Planning & architecture | Who does what, when, and how does it fit together? |
| Gap analysis | What's missing or no longer working? |
| Implementation & deployment | Are we rolling it out organization-wide, in the right order? |
| Operations | Are people following the procedures day to day? |
| Monitoring | What's happening on our systems right now? |
| Legal compliance & audit | Are we meeting the law and our own policies? |
| Crisis management | Can we survive and recover when it goes wrong? |

---

# 8. Principles of Information Security (Homework)

*Homework: read Chapter 3 and review the section "Principles of Information Security."*

The handbook takes these eight principles from **NIST SP 800-14** (1996), *Generally Accepted Principles and Practices for Securing Information Technology Systems*. They're the minimum expectations for any system, whatever its size.

| # | Principle | In plain words |
| --- | --- | --- |
| 1 | **Computer security supports the mission of the organization** | Security exists to help the organization reach its goals, not for its own sake. |
| 2 | **Computer security is an integral element of sound management** | Ignoring security puts the whole organization at risk, so it's part of good management. |
| 3 | **Computer security should be cost-effective** | Don't buy a control just because it's excellent. Its benefits should outweigh its cost *(see the ROI formula in [Week 1](Week-1-‐-Introductions#the-economics-of-cyber))*. |
| 4 | **Systems owners have security responsibilities outside their own organizations** | Customers and outside users of your systems have a right to expect them to be secure. |
| 5 | **Computer security responsibilities and accountability should be made explicit** | Clear roles, responsibilities, and authority, so incidents are handled with speed and clarity. Negligence can't be excused. |
| 6 | **Computer security requires a comprehensive and integrated approach** | All parts of the business and its protections must work together *(defense-in-depth)*. |
| 7 | **Computer security should be periodically reassessed** | Things change, so reassess regularly *(gap analysis)*. |
| 8 | **Computer security is constrained by societal factors** | Security can conflict with things like privacy (for example, logging user activity), so a balance is needed. |

The handbook notes that **NIST SP 800-27 Rev. A**, *Engineering Principles for Information Technology Security*, builds on these principles.

> **Modern note:** NIST has since withdrawn both SP 800-14 and SP 800-27 Rev. A. Their ideas live on in newer guidance like **SP 800-160** (*Systems Security Engineering*) and the **NIST Cybersecurity Framework**. The eight principles are still a good summary of the basics.

---

# 9. My Class Discussion Notes

*My own notes from class, lightly cleaned up. Slide content from these classes has been merged into the sections above.*

**Threats are everywhere**

- Threats aren't just true hackers; they can come from the environment itself, like a basement flooding or a car coming through your window.
- There will always be vulnerabilities at home.
- We're making our homes more vulnerable with all the smart tech we put in them, like Roombas and wireless security cameras.
- *"My lightbulbs are mining crypto."*
- **Botnets** are groups of automated systems that have been hijacked and are used remotely by hackers and other groups, who use their processing power to do things they're not supposed to.
- A **supply chain attack** can be used to target a different person or group; you might not be the intended victim.
- **APTs** (Advanced Persistent Threats) are a major threat, but most people aren't big or important enough to register on their radar.
- Geopolitical stuff must be taken into account with this stuff.

**CIA**

- **C, I, A** stands for **Confidentiality, Integrity, Availability.** This is super important, because these labels can be used in a variety of ways to identify and classify risks.

**Class activity: phone security**

| | My answers |
| --- | --- |
| **Threats** | Open access to the phone, unsecured Wi-Fi, water, EMP, solar flares, dormant virus |
| **Vulnerabilities** | No case, unprotected communication, no security features, no lock screen, unverified apps |
| **Attacks** | Phishing, hacking, spyware, malicious apps, bad websites |
| **Protective measures** | Phone case, encrypted calls, HTTPS, security protocols |

**Other notes**

- Data rots, and we own nothing. (This is why I frequent second-hand stores.)
- You cannot set traps in your home; it's illegal.
- "Vibe coding" (letting AI write code you don't review) is becoming an issue.
- Don't work three jobs in one company; that's a bad idea and will burn you out.
- Don't make things on the company's time. They will try to take it from you, as it belongs to them.
- I'm going to get radicalized, lmao.
- A lot of companies are trying to become the next Netflix; this is NOT a long-term solution.

> **Correction:** My original note said home traps are illegal "due to entrapment laws." The real reason is different. Setting **booby traps** (spring guns, etc.) is illegal because you can't use deadly force to protect *property*. The classic case is ***Katko v. Briney*** (Iowa, 1971), where a homeowner was held liable after a spring gun shot an intruder. **Entrapment** is something else: a legal defense when *police* trick someone into committing a crime they wouldn't otherwise have committed.

> **Note:** On "don't make things on the company's time": most employment contracts include an **invention assignment** clause, which says work you create on company time or with company equipment belongs to the employer. Some states, such as California, limit how far these clauses can reach into your personal time.

---

# 10. Sources & Credits

**Class materials**

- *Mod 2 – Key Concepts and Principles*, SEC-250 slides (PDF) and *Week 2 – Key Concepts and Principles* (PowerPoint)
- Umesh Hodeghatta Rao & Umesha Nayak, *The InfoSec Handbook*, Chapter 3 "Key Concepts and Principles" (Apress Open, 2014)

**Added for corrections and modern notes**

- [NIST SP 800-63B-4, *Digital Identity Guidelines: Authentication and Authenticator Management*](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
- [ISO/IEC 27001 (Wikipedia)](https://en.wikipedia.org/wiki/ISO/IEC_27001)

<details>
<summary><b>Image credits (from the course slides)</b></summary>

The slides don't list sources for most images. Credits visible on the images:

- 7 Layers of Cybersecurity: Mindsight ([gomindsight.com](https://www.gomindsight.com))
- Defense-in-Depth Model: Hivelocity
- Purpose of cybersecurity risk assessment: Secureframe
- Cybersecurity compliance frameworks wheel: CloudDefense.AI
- Four security layers, external threats, security architecture layers, people/process/technology and security implementation cycle diagrams: *The InfoSec Handbook*, Chapter 3 (Rao & Nayak, Apress Open)
- ISO 31000 risk management diagram: based on ISO 31000:2009
- Secure SDLC, digital signature and scenario network diagrams: uncredited on the slides

</details>
