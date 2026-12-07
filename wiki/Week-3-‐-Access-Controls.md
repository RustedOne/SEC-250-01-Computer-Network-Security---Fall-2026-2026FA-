Week 3 covers access control: what it protects against, who accesses data, how integrity is protected, the three layers of access control (administrative, technical, physical), the four access control strategies (DAC, MAC, RBAC, ABAC), ACLs and file permissions, AAA, and Identity and Access Management (IDAM).

*Sources: Mod 3 – Access Controls (slides, PDF); SEC-250 Access Controls, Week 3 (slides, PowerPoint version, Chapter 4 of* The InfoSec Handbook*); my own class notes, including my notes from 9/10/2026.*

## Contents

1. [What Access Control Is](#1-what-access-control-is)
   - [Examples of Access Control](#examples-of-access-control)
   - [CIA and Access Control](#cia-and-access-control)
2. [Who Can Access the Data?](#2-who-can-access-the-data)
   - [Methods for Protecting Data Integrity](#methods-for-protecting-data-integrity)
3. [What Gets Access Control](#3-what-gets-access-control)
4. [The Layers of Access Control](#4-the-layers-of-access-control)
   - [Administrative Controls](#administrative-controls)
   - [Technical Controls](#technical-controls)
   - [Physical Controls](#physical-controls)
5. [Access Control Strategies](#5-access-control-strategies)
   - [DAC: Discretionary Access Control](#dac-discretionary-access-control)
   - [MAC: Mandatory Access Control](#mac-mandatory-access-control)
   - [RBAC: Role-Based Access Control](#rbac-role-based-access-control)
   - [ABAC: Attribute-Based Access Control](#abac-attribute-based-access-control)
   - [Group Case Study](#group-case-study)
6. [Implementation: ACLs](#6-implementation-acls)
   - [File System Permissions](#file-system-permissions)
   - [Network ACLs](#network-acls)
7. [AAA: Authentication, Authorization, Accounting](#7-aaa-authentication-authorization-accounting)
8. [Identity and Access Management (IDAM)](#8-identity-and-access-management-idam)
9. [My Class Discussion Notes](#9-my-class-discussion-notes)
10. [Sources & Credits](#10-sources--credits)

---

# 1. What Access Control Is

How do we control access to **computers**, to **data**, and to **networks**?

**Access control (AC)** secures information against:

| Threat | By unauthorized... |
| --- | --- |
| **Access** to info | persons, programs, or devices |
| **Modification** of info | persons, programs, or devices |
| **Destruction** of info | persons, programs, or devices |

**This means any type of access to info needs to be protected.**

Access control can be implemented in many ways:

- **Locking your stuff:** computers, rooms, data centers, buildings
- **Logins and passwords** on all the things
- **Encryption**
- **Digital signatures**

## Examples of Access Control

| Situation | How access is controlled |
| --- | --- |
| Entering a data center | Physical key, fingerprint (**biometric**) authentication, or keying in an access code |
| Accessing computing resources | User prompted for username and password |
| Accessing the network **remotely** from outside the organization | Remote user prompted for username and password |
| Trying to open confidential files without proper permissions | User **denied** access |
| Trying to view personnel details | User **denied** access |

## CIA and Access Control

**Class exercise:** for each example, which part of CIA (Confidentiality, Integrity, Availability) does it fall under?

| Example | C | I | A |
| --- | --- | --- | --- |
| User denied access to business details they aren't authorized to view | | | |
| User prompted for username and password when accessing computing resources | | | |
| User can enter data but not change it | | | |
| Entering a server room/data center using a physical key | | | |

*Hint:* ask yourself what each control stops: someone **seeing** data (C), someone **changing** it (I), or someone **disrupting or destroying** it (A). Some examples can protect more than one. *(CIA is covered in [Week 2](Week-2-‐-Key-Concepts-and-Principles#6-the-cia-triad--the-parkerian-hexad).)*

---

# 2. Who Can Access the Data?

Different types of users access data within an organization:

| Role | Responsibility |
| --- | --- |
| **Data owner** | Owns the data and decides how it should be protected |
| **Data administrator** | Maintains the storage of data and who has access to it |
| **Data architect** | Designs the methods by which data is stored and accessed |
| **Vendor(s)** | Sellers of data (or of the systems that store it) |

How this works with CIA:

- **Confidentiality:** making sure only the people intended to see the data can.
- **Integrity:**
  - For **data administrators**, it means ensuring the data being *entered* is accurate and consistent.
  - For a **vendor**, it means the *stored* data stays accurate and consistent. Between any two transactions and updates, data shouldn't be altered, and there should be proper error checking and validation routines.

## Methods for Protecting Data Integrity

| Method | How it works |
| --- | --- |
| **Checksums / hashes** | A hashing algorithm computes a fixed-length value from the data. If the hash is the **same** at the origin and the destination (before and after transmission or download), the file wasn't modified. Many download sites publish an **MD5** or **SHA-1** checksum for this. |
| **File integrity monitoring** | Software checks **who, how, and when** files were accessed or modified, and can **alert** you when an unauthorized user tries to access a file. |
| **Encryption** | Stops people from reading files, and so from deliberately changing them in a meaningful way. |

Example: checking a download's hash on Linux and Windows.

```bash
sha256sum ubuntu.iso
```

```powershell
Get-FileHash .\ubuntu.iso -Algorithm SHA256
```

| Part | Meaning |
| --- | --- |
| `sha256sum` / `Get-FileHash` | Computes the file's hash (Linux / PowerShell) |
| `ubuntu.iso` | The downloaded file to check |
| `-Algorithm SHA256` | Picks SHA-256 (PowerShell's default too) |

Compare the output to the hash published on the download page. If even one character is different, the file was changed or corrupted.

> **Modern note:** **MD5 and SHA-1 are broken** for security purposes. Researchers can create two different files with the same hash (a **collision**): MD5 since 2004, and SHA-1 since Google's "SHAttered" attack in 2017. They still catch accidental corruption, but use **SHA-256** or stronger to detect deliberate tampering. *(More in [Week 6](./Week-6:-Crypto).)*

> **Clarification:** The slide says "encryption ensures both the integrity and confidentiality of data." Encryption by itself only guarantees **confidentiality**. An attacker can sometimes flip bits in encrypted data without being able to read it. Integrity needs a **hash, MAC, or digital signature**, or an **authenticated encryption** mode like AES-GCM, which does both.

---

# 3. What Gets Access Control

There are three main components to access control:

| Component | What it covers | Requirement |
| --- | --- | --- |
| **Network access** | Getting onto the network at all | Must be restricted, protected, and monitored |
| **System access** | Servers, printers, or any other shared device on the network | Restricted to those who need them |
| **Data access** | Accessing and modifying files, documents, and databases | Must be restricted, protected, and monitored |

---

# 4. The Layers of Access Control

<img src="images/week-3/access-control-layers.png" alt="Access control layers from the handbook: Administrative Policies and Controls drive Technical Controls and Physical Access Controls; the technical and physical controls complement each other and support the administrative layer" width="500">

1. Access must **first** be granted by **administrative policies**,
2. **then** by **technical controls**,
3. **and finally** by **physical controls**.

Administrative policies **drive** the other two layers. Technical and physical controls **complement each other** and **support** the policies.

## Administrative Controls

- The **main driver** for access control in an organization.
- Ensured through **policies and procedures.**
- Requires an appropriate and accurate **description of roles and responsibilities.**
- **Separation (segregation) of duties** is necessary: no one person should control every step of a sensitive process. *For example, the person who approves a payment shouldn't also be the one who sends it.*
- The access control strategies in [Section 5](#5-access-control-strategies) support this.

### Access rights

| Access right | Who needs it |
| --- | --- |
| **Read** | People who only need to *see* information to be aware of it, without changing it |
| **Update / modify** | People who need to read **and** change existing content |
| **Write / create / delete** | People who need to add new information to organizational repositories, or remove it |

Access can be defined for **individuals** or **groups**, based on jobs and responsibilities.

### Policy examples

| Policy | Access control role |
| --- | --- |
| **Hiring** | Background checks; deciding what access a new role needs |
| **Disciplinary** | Restricting access when someone breaks the rules |
| **Employee termination** | **Removing all access immediately** when someone leaves |
| **User registration / account setup** | The formal process for creating accounts and granting access |

## Technical Controls

A small sample:

- **Passwords**
- **Smart cards**
- **Encryption**
- **Network access:** routers, switches, and cables
- **System access:** operating systems + applications + services + data

## Physical Controls

| Control | Example |
| --- | --- |
| **Network segregation** | An IT service provider works for **two competing banks**. Information for one bank must not be accessed, accidentally or intentionally, by staff who work for the other. Keeping their networks physically separate prevents that. |
| **Perimeter security** | Electric fences, microwave barriers, CCTV cameras, and sensor-based intrusion detection systems |
| **People & identity** | Security guards, badges and IDs, biometrics |

---

# 5. Access Control Strategies

| Strategy | Short version (from the slides) | Who decides access? |
| --- | --- | --- |
| **DAC:** Discretionary Access Control | *"You specifically"* | The **data owner** |
| **MAC:** Mandatory Access Control | *"Government said so"* | A **higher authority**, based on clearance and classification |
| **RBAC:** Role-Based Access Control | *"All of these jobs"* | The **role** you hold |
| **ABAC:** Attribute-Based Access Control | *"Anyone doing this"* | **Rules** based on attributes of the user, the resource, and the environment |

## DAC: Discretionary Access Control

- Access is based on the **data owner's discretion**: the owner of a resource decides **who** gets access and **what** permissions they get.
- The **most common model** in Windows, macOS, and Linux. When you share a file and pick who can edit it, that's DAC.
- Permissions should only go to those who need access, on a **"need-to-know"** basis.
- **Access Control Lists (ACLs)** are an example of DAC in practice.

## MAC: Mandatory Access Control

- Access rules are created and maintained by **someone with higher authority**. The data owner has **no choice** about the level of access.
- Often based on **clearance level** and the **classification** of information.
- *Example:* "Top Secret" documents are only available to people with Top Secret clearance. Employees with lower clearance can't access more highly classified information.

<img src="images/week-3/mandatory-access-control.png" alt="Example of mandatory access control: Level 2 Public Information (lowest secrecy), Level 1 Confidential Information, and Level 0 Top Secret Information (highest secrecy)" width="420">

| Level | Classification | Secrecy |
| --- | --- | --- |
| Level 2 | Public information | Lowest |
| Level 1 | Confidential information | |
| Level 0 | Top secret information | Highest |

> **Note:** Real MAC systems include U.S. government classification (Confidential, Secret, Top Secret) and OS features like **SELinux**, where even the root user can't override the policy.

## RBAC: Role-Based Access Control

- Access is granted based on the **roles and responsibilities** needed for the job.
- A **"need-to-do"** or **"need-to-use"** basis.
- *Example:* an engineer's role is limited to design documents and software. They can add, delete, or modify their own data, but can't access project-level or production data, and have no access to HR or financial data.
- **RBAC is the best system for a company with high employee turnover:** when someone joins or leaves, you just add them to or remove them from a role. You don't have to set permissions one by one.

<img src="images/week-3/role-based-access-control.png" alt="Role-based access control: an HR head has complete access to HR data, an HR employee has selective access, an IT manager has complete access to systems and data, a system administrator has operating system access but no data access, an application developer can only reach the development environment, and the data owner has access to the production database" width="520">

| Role | Access |
| --- | --- |
| HR Head | Complete access to HR data |
| HR Dept. Employee | Selective access to HR data |
| IT Manager | Complete access to systems and data |
| System Administrator | Operating system access; **no** access to data |
| Application Developer | Access to the development environment only |
| Data Owner | Access to the production database |

## ABAC: Attribute-Based Access Control

ABAC decides access using **attributes**:

| Attribute type | Examples |
| --- | --- |
| **Subject attributes** | Identity, role, department, clearance |
| **Object attributes** | Device names, key fobs, file type, data classification |
| **Environment conditions** | Location, time of day, even heat or pressure |

<img src="images/week-3/abac-mechanism.png" alt="ABAC access control mechanism: a subject requests access; the policy decision and enforcement point checks the access control policy, environment conditions, object attributes and subject attributes, then grants or denies access to the object" width="600">

How it works:

- Access isn't attached directly to subjects (users) **or** to roles.
- The system **dynamically checks rules** based on the subject, the object, and other attributes and conditions.
- Policies decide **what operations** are allowed, for **which type of subject**, on **which type of object**, and **under what conditions**.
- *Example rule:* "Nurses (subject) may read patient records (object) for patients on their own ward, during their shift, from a hospital device (environment)."
- **ABAC is not simple or straightforward to implement.**

### Strategies at a glance

| | DAC | MAC | RBAC | ABAC |
| --- | --- | --- | --- | --- |
| **Access based on** | Owner's choice | Clearance vs. classification | Job role | Attributes and rules |
| **Basis** | Need-to-know | Clearance level | Need-to-do / need-to-use | Policy conditions |
| **Flexibility** | High | Very low | Medium | Very high |
| **Typical use** | Windows/macOS/Linux file sharing | Military, government, SELinux | Businesses, especially with high turnover | Cloud, zero trust, complex policies |
| **Main weakness** | Owners may over-share | Rigid, heavy to manage | "Role explosion" as roles multiply | Complex to design and implement |

## Group Case Study

> Your **faculty advisor** has access to student records. What access control strategy should be used (DAC, MAC, RBAC, ABAC) and why?

*Hint:* think about whether access should depend on the advisor's **job** alone, or also on **which** students they advise. Also, who should decide: the advisor, the college, or the law? (FERPA, from [Week 1](Week-1-‐-Introductions#6-standards-laws--frameworks), applies here.)

---

# 6. Implementation: ACLs

An **Access Control List (ACL)** determines which **users and processes** are allowed to access a resource, and what they can do with it.

## File System Permissions

**File system permissions are an ACL:** **R**ead, **W**rite, and e**X**ecute (or modify).

<img src="images/week-3/linux-ls-l-permissions.png" alt="Linux terminal showing the output of ls -l in /var, listing directories with their permission strings, owners, groups, sizes, dates and names" width="500">

```bash
ls -l
```

Each line of the output shows something like:

```text
drwxr-xr-x  2 root root  4096 Apr 19 12:09 backups
```

| Part | Meaning |
| --- | --- |
| `d` | File type: `d` = directory, `-` = regular file, `l` = symbolic link |
| `rwx` | **Owner** permissions: read, write, execute |
| `r-x` | **Group** permissions: read and execute, no write |
| `r-x` | **Others** (everyone else): read and execute, no write |
| `2` | Number of links |
| `root root` | Owner user and owner group |
| `4096` | Size in bytes |
| `Apr 19 12:09` | Last modified |
| `backups` | Name |

Each permission set is also written as a number: **r = 4, w = 2, x = 1**, added together.

| Permissions | Number | Used for |
| --- | --- | --- |
| `rwxr-xr-x` | **755** | Programs and directories everyone can use but only the owner changes |
| `rw-r--r--` | **644** | Normal files: owner edits, everyone else reads |
| `rwxr-x---` | **750** | Owner full access, group can use, others nothing |

```bash
chmod 755 script.sh
```

| Part | Meaning |
| --- | --- |
| `chmod` | "Change mode": change permissions |
| `755` | Owner rwx (7), group r-x (5), others r-x (5) |
| `script.sh` | The file to change |

> **Note:** The screenshot also shows two special permissions. `tmp` is `drwxrwxrwt` (**1777**): everyone can write, but the **sticky bit** (`t`) means you can only delete your own files. `crash` and `metrics` are `drwxrwsrwt` (**3777**): the **setgid** bit (`s`) makes new files inherit the folder's group, plus the sticky bit.

> **Note:** On Windows, NTFS permissions (Full control, Modify, Read & execute, Read, Write) are also ACLs. Right-click a file → *Properties → Security* to see them.

## Network ACLs

<img src="images/week-3/network-acl-example.png" alt="Example network ACL: the Internet connects through an ACL router (S0 at 21.2.2.10, e0 at 10.0.0.100) to the corporate LAN with hosts 10.0.0.121 and 10.0.0.122, and two simplified access-list rules" width="560">

- Acts as a **network filter** that filters out undesired traffic.
- **Not as sophisticated** as a firewall or other network security devices.
- Can be as simple as **permitting or denying hosts** inside the organizational network.
- Normally configured on **routers or switches.**
- When a packet arrives, the router checks the ACL rules, and the packet is **permitted or denied (dropped)**.
- ACLs are implemented at the **network layer** of TCP/IP.

The slide's simplified example:

```text
access-list 101 10.0.0.*   21.2.2.* permit tcp
access-list 102 10.0.0.121 21.2.2.* deny tcp
```

| Rule | Meaning |
| --- | --- |
| `access-list 101 ... permit tcp` | Allow TCP traffic from any host on the 10.0.0.x LAN to the 21.2.2.x network |
| `access-list 102 ... deny tcp` | Block TCP traffic from host **10.0.0.121** to the 21.2.2.x network |

> **Clarification:** The slide's rules are pseudocode, not real router syntax. On a Cisco router, both rules would go in **one** extended ACL, with the **specific deny first**:
>
> ```text
> access-list 101 deny   tcp host 10.0.0.121 21.2.2.0 0.0.0.255
> access-list 101 permit tcp 10.0.0.0 0.0.0.255 21.2.2.0 0.0.0.255
> ```
>
> ACLs are read **top to bottom and the first match wins**, so if the broad permit came first, 10.0.0.121 would match it and never reach the deny. Every ACL also ends with an invisible **"deny all"**. The `0.0.0.255` is a **wildcard mask** meaning "any value in the last number." Basic ACLs filter on IP addresses (network layer). **Extended** ACLs can also check protocols and port numbers (transport layer).

*(Firewalls get their own week: [Week 9](./Week-9:-Firewalls).)*

---

# 7. AAA: Authentication, Authorization, Accounting

**AAA** is a framework for **controlling access** to computer resources, **enforcing policies**, **auditing usage**, and providing the information needed to **bill for services.**

| | Authentication | Authorization | Accounting |
| --- | --- | --- | --- |
| **Question** | *Who are you?* | *What are you allowed to do?* | *What did you do?* |
| **Definition** | Identifying and verifying users by their profile | Enforcing policies and access: deciding which activities, resources, or services are permitted | Measuring the resources a user consumes during an authorized session |
| **Implemented with** | Names, passwords, phone numbers, digital signatures, digital certificates | Time restrictions, resource access, restrictions, multiple or single access | Amount of system time, amount of data sent and received, logging of session statistics and usage |

Accounting data is used for authorization control, **billing**, trend analysis, resource utilization, and **capacity planning.**

<img src="images/week-3/aaa-configuration.png" alt="AAA configuration: a remote user connects to a network access server, which checks with AAA servers (RADIUS, TACACS+) and a remote server before allowing access to the corporate LAN" width="550">

AAA uses protocols like **RADIUS, TACACS+,** and **Kerberos** to manage access control. *Spoiler: we get into these deeper later in the program!*

| Protocol | Quick description |
| --- | --- |
| **RADIUS** | Remote Authentication Dial-In User Service. Common for Wi-Fi (WPA2/3-Enterprise) and VPN logins. Uses UDP. |
| **TACACS+** | Terminal Access Controller Access-Control System Plus. A Cisco protocol, mostly for administrators logging in to network devices. Uses TCP and encrypts the whole session. |
| **Kerberos** | Ticket-based authentication. It's what Windows Active Directory uses when you log in to a domain. |

> **Note:** The protocol descriptions are mine, added as a preview. The slides only name the protocols.

---

# 8. Identity and Access Management (IDAM)

**IDAM** (often just **IAM**) is a framework of **processes, technologies, and policies** for managing **digital identities** and providing **authentication and authorization** controls that ensure data integrity.

- Enables a **single ID** across partner organizations and networks.
- Helps protect resources from unauthorized access and **comply with security regulations.**
- Provides the **right info to the right user at the right time.**
- Made up of **people, processes, and technology** for managing user IDs and access.

Related technologies:

| Technology | What it does |
| --- | --- |
| **Active Directory (AD)** | Microsoft's directory of users, groups, and computers in a Windows network |
| **Single Sign-On (SSO)** | Log in once, access many systems |
| **Password manager** | Stores unique strong passwords for every site |
| **Security Token Service (STS)** | Issues security tokens that prove who you are to other services |
| **OAuth / OpenID** | Standards for "Sign in with Google/Microsoft" and for granting apps limited access to your accounts |
| **RBAC** | Role-based permissions *(see [Section 5](#rbac-role-based-access-control))* |

<img src="images/week-3/idam-framework.png" alt="The IDAM framework: Identity Management on top (user management with passwords, roles and admin privileges; application and data), Access Management on the bottom (authentication with SSO, session management and strong authentication; authorization that is role, rule and attribute based, plus remote authorization), and IDAM in the center giving the right access to the right user at the right time" width="450">

| Area | Includes |
| --- | --- |
| **Identity management: user management** | Passwords, roles and responsibilities, administrator privileges |
| **Identity management: application & data** | Applications, directories, files, data |
| **Access management: authentication** | Single sign-on (SSO), session management, strong authentication |
| **Access management: authorization** | Role-based, rule-based, attribute-based, remote authorization |

### Access control at a glance

| Concept | One-line summary |
| --- | --- |
| Access control | Stops unauthorized access, modification, and destruction of info |
| Layers | Administrative → technical → physical |
| DAC / MAC / RBAC / ABAC | Owner decides / authority decides / role decides / rules decide |
| ACL | A list of who can do what to a resource (files or network traffic) |
| AAA | Who are you, what can you do, what did you do |
| IDAM | The whole framework for managing identities and access |

---

# 9. My Class Discussion Notes

*My own notes from class (including 9/10/2026), lightly cleaned up. Slide content has been merged into the sections above.*

**Personal data & privacy**

- Checking whether I've been "pwned" on sites, for my email and stuff, is a good idea. *(Use [Have I Been Pwned](https://haveibeenpwned.com).)*
- Only one of my passwords was breached; nice. Check in now and then from now on.
- You can steal someone's password and then reset everything.
- OSINT is becoming more common, as data brokers sell info to most people.
- I'm worth 95 cents lol.
- You can opt out of a lot of these systems, but the info can still exist anywhere.
- Only one image exists of me on the internet.
- Honey is bad; they were selling information to everyone, and hackers got in. Big womp womp.
- More privacy laws for us.
- Net neutrality is no longer a thing.

> **Clarification (Honey):** The big Honey scandal was about money, not a hack. In December 2024, the YouTuber MegaLag accused the extension of swapping in its own affiliate link at checkout, so Honey got the commission instead of the creator who sent the shopper, even when Honey found no coupon. It was also accused of hiding better coupons from shoppers. Creators filed class action lawsuits, and PayPal disputes the claims. I couldn't find any report that hackers broke into Honey.

> **Note (net neutrality):** The FCC brought back net neutrality rules in 2024, but a federal appeals court (the Sixth Circuit) struck them down in January 2025. There are no *federal* net neutrality rules now, though some states, like California, have their own.

**Hashing & data**

- Hashing can cause major damage if it isn't handled properly. Hashes are what protect stored passwords, and if you can tell that several hashes in a group are the same, you can figure out around 60% of them.
- You can "technically" have two hashes collide, but it's super rare.
- Data is classified in three states: **at rest, in transit,** and **in use.**
- Different levels of data can be stolen, from stuff on a hard drive to the data flowing over the local network.
- Information exists in many forms; you have to be creative to protect it.
- Have backups. **Redundancy and backups are not the same thing.**
- Companies often don't know what data they have.

> **Clarification (hashing):** Passwords are **hashed, not encrypted**. A hash is one-way and can't be decrypted, but identical passwords produce identical hashes, so cracking one cracks them all. That's why systems add a random **salt** to each password before hashing, so the same password gives a different hash every time. Slow hash functions like **bcrypt** or **Argon2** make guessing much harder. The "around 60%" figure is from class discussion; I couldn't confirm a source for it.

> **Clarification (collisions):** For strong hashes like SHA-256, accidental collisions are practically impossible. But for **MD5 and SHA-1**, researchers can create collisions *on purpose*, so they're no longer safe for security. *(See the [note above](#methods-for-protecting-data-integrity).)*

> **Note (backups vs. redundancy):** **Redundancy** (like RAID or a second server) keeps things running if hardware fails, but it copies mistakes, deletions, and ransomware instantly. A **backup** is a separate copy from an earlier point in time that you can restore from. A common rule is **3-2-1**: 3 copies of your data, on 2 types of media, with 1 off-site.

**Attacks & threats**

- You must assume tools like **Stuxnet** will get out of your hands and cause damage.
- Industrial units are super fine-tuned; any disruption can cause major damage.
- You can corrupt hard drives.
- Rootkits are super mega bad.
- You can pretend to be someone's boss; the easiest people to pretend to be are jerks.
- Unlocking network closets is very bad.
- AI uses sites to spread information to other AI instances. Spiral cult.

> **Note (Stuxnet):** Stuxnet was a computer worm discovered in 2010 that sabotaged Iran's uranium enrichment centrifuges by secretly changing their speed. It was widely reported to be a U.S.–Israeli operation, though neither country has confirmed it. It was meant to stay inside the target facility but spread to computers around the world, which is exactly the point above. *(More on malware in [Week 5](./Week-5:-Malware).)*

**Access control models (9/10 class)**

- Physical security needs to be updated.
- Hackers don't always hack to do damage; sometimes they need a place to chat.
- Python is Ginter kryptonite.
- Role-based access control is not used as much today.
- Single sign-on gives you access to a lot of systems with only one sign-in. It's token-based, though, which makes it vulnerable if the right steps aren't taken to secure it.
- Everyone should be using attribute-based access control.
- You can add unusual stuff to hardware to make it do things the user doesn't want.
- China is doing a lot of shady stuff with our tech.

> **Clarification (RBAC):** RBAC is still extremely common. Active Directory groups, Microsoft 365 admin roles, and cloud IAM roles (AWS, Azure) are all RBAC. The trend is toward **mixing** RBAC with ABAC rules (like "admins, but only from a company device"), which is the attribute-based approach above.

> **Note (SSO):** If an attacker steals an SSO **session token** (for example, with info-stealer malware or a phishing proxy), they can get into every connected app without the password, and sometimes without MFA. That's why short token lifetimes and phishing-resistant MFA matter.

---

# 10. Sources & Credits

**Class materials**

- *Mod 3 – Access Controls*, SEC-250 slides (PDF) and *SEC-250 Access Controls, Week 3* (PowerPoint), based on Chapter 4 of *The InfoSec Handbook* (Rao & Nayak, Apress Open, 2014)
- The slides cite TechTarget, [*Authentication, authorization, and accounting (AAA)*](http://searchsecurity.techtarget.com/definition/authentication-authorization-and-accounting)

**Added for corrections and notes**

- [PayPal Honey (Wikipedia)](https://en.wikipedia.org/wiki/PayPal_Honey)
- [Have I Been Pwned](https://haveibeenpwned.com)

<details>
<summary><b>Image credits (from the course slides)</b></summary>

- Access control layers (Figure 4-1), mandatory access control (Figure 4-2), role-based access control (Figure 4-3), ABAC mechanism (Figure 4-4), network ACL example (Figure 4-6), AAA configuration (Figure 4-7) and IDAM framework (Figure 4-8): *The InfoSec Handbook*, Chapter 4 (Rao & Nayak, Apress Open)
- Linux `ls -l` screenshot: uncredited on the slides

</details>
