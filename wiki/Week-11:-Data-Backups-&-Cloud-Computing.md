Week 11 covers data backups and cloud computing: the four ways to categorize backups (timing, contents, location, automation), full vs. incremental vs. differential, RAID levels, other fault-tolerance mechanisms, backup and restoration strategy (3-2-1, RPO and RTO), backup security and best practices, then cloud computing: service models (SaaS, PaaS, IaaS), deployment models (private, public, community, hybrid), benefits, and cloud security.

*Sources: Mod 11 – Data Backups & Cloud Computing (slides, PDF); Data Backups & Cloud Computing (slides, PowerPoint, Chapter 13 of* The InfoSec Handbook*).*

## Contents

1. [Why Backups Matter](#1-why-backups-matter)
2. [Types of Backups](#2-types-of-backups)
   - [Category 1: Timing](#category-1-timing)
   - [Category 2: What Gets Backed Up](#category-2-what-gets-backed-up)
   - [Category 3: Where Backups Are Stored](#category-3-where-backups-are-stored)
   - [Category 4: Automation](#category-4-automation)
3. [RAID](#3-raid)
4. [Other Fault-Tolerance Mechanisms](#4-other-fault-tolerance-mechanisms)
5. [Backup Strategy](#5-backup-strategy)
   - [The 3-2-1 Rule](#the-3-2-1-rule)
   - [Restoration Strategy: RPO & RTO](#restoration-strategy-rpo--rto)
6. [Backup Security & Best Practices](#6-backup-security--best-practices)
7. [Cloud Computing](#7-cloud-computing)
   - [Service Models: SaaS, PaaS, IaaS](#service-models-saas-paas-iaas)
   - [Cloud Benefits](#cloud-benefits)
   - [Deployment Models](#deployment-models)
8. [Cloud Security](#8-cloud-security)
9. [Sources & Credits](#9-sources--credits)

---

# 1. Why Backups Matter

This week focuses on the **A in CIA: availability.**

- **Backups are the first line of defense** for crashed systems, lost data, **e-discovery** (producing records for legal cases), and **recovery after breaches and malware attacks.**
- Backup technology has changed over the years, but **backups are still needed.**
- With **ransomware** on the rise, backups matter more than ever: they make sure a copy of the data is always ready and accessible.
- **Cloud computing** now plays a big role in backing up data, and has also made apps cheaper and faster to deploy.

> **Note:** The slides' *#AtlantaTooSoon?* joke refers to the **2018 SamSam ransomware attack on the City of Atlanta**, which knocked out city services for weeks and cost millions to recover from. It's a classic example of what happens when backups and recovery plans fall short.

*(Backups vs. redundancy also came up in my [Week 3 notes](Week-3-‐-Access-Controls#9-my-class-discussion-notes), and ransomware in [Week 5](./Week-5:-Malware#2-malware-attack-types).)*

---

# 2. Types of Backups

Backups are grouped into **four categories**, each answering a different question:

| Category | Defined by | Types |
| --- | --- | --- |
| **1** | **Time delay** between current data and saved data | Online, near-line, offline |
| **2** | **What data** is saved | Full, incremental, differential |
| **3** | **Where** backups are stored | On-site, off-site |
| **4** | **How automated** backups are | Highly automated, scheduled & automated, manual |

## Category 1: Timing

| Type | How current? | How it works | Examples |
| --- | --- | --- | --- |
| **Online** | **Real time** | Provides **high availability** and high redundancy | Server mirroring, remote journaling |
| **Near-line** | **Near** real time (but not real time) | Copied often, with a short delay | Electronic vaulting |
| **Offline** | A **point in time** | Dumped to **tape or external disks**, often on a schedule when no transactions are happening. Captures a known good state. | Nightly tape backups |

The slides call offline backups the **most common** form. **Offline backups also protect against online attacks**: ransomware can't encrypt a tape sitting on a shelf.

## Category 2: What Gets Backed Up

| Type | What's copied | Backup speed / size | To restore you need |
| --- | --- | --- | --- |
| **Full** | **Everything**, no matter when it last changed or when the last backup ran | Slowest, largest | Just the full backup |
| **Incremental** | Only what changed **since the last backup** (full *or* incremental) | Fastest, smallest | The full backup **+ every incremental** since, in order |
| **Differential** | Only what changed **since the last full backup** | Grows each day | The full backup **+ the latest differential** only |

<img src="images/week-11/incremental-backup.png" alt="Incremental backup: after a full backup, each day's backup holds only that day's changes (Day 1, Day 2, Day 3), so each one is small" width="400"> <img src="images/week-11/differential-backup.png" alt="Differential backup: after a full backup, each day's backup holds all changes since the full backup, so it grows each day (Day 1, Days 1–2, Days 1–3)" width="400">

*Example:* a full backup on Sunday, then daily backups. Restoring on Thursday:

| | Monday backup holds | Tuesday | Wednesday | Thursday restore needs |
| --- | --- | --- | --- | --- |
| **Incremental** | Mon changes | Tue changes | Wed changes | Sunday full + Mon + Tue + Wed |
| **Differential** | Mon changes | Mon–Tue changes | Mon–Wed changes | Sunday full + Wed |

> **Note:** The Thursday example is mine. Trade-off in one line: **incremental = fast backups, slow restores; differential = slower backups, fast restores.**

## Category 3: Where Backups Are Stored

| Type | Where | Protects against |
| --- | --- | --- |
| **On-site** | In the same place as the original data | Disk failure, accidental deletion. Fast to restore. |
| **Off-site** | An **alternate location**, owned by the business or not (data vaults, co-location facilities, the cloud) | **Physical incidents** on-site: fire, flood, theft |

Backups can be made on-site and then moved off-site, either **physically** (carrying tapes) or **automatically** (data transfer).

## Category 4: Automation

| Type | How | Examples |
| --- | --- | --- |
| **Highly automated** | Continuous, online methods | RAID levels 1, 15, and 51; server mirroring |
| **Scheduled & automated** | Runs on a schedule by itself | Tape libraries, network storage devices |
| **Manual** | Someone has to remember to do it, by calendar | Copying files to a USB drive |

> **Note:** RAID 15 and 51 are "nested" levels (RAID 1 and RAID 5 combined), and they're rarely used. Also, as the next section explains, RAID is technically **redundancy, not a backup**.

---

# 3. RAID

**RAID: Redundant Array of Inexpensive Disks.** Data is stored across an **array of disks** in different **RAID levels**. *Pro tip: easy interview questions!*

<img src="images/week-11/server-room-disk-arrays.jpg" alt="Rows of server racks filled with disk arrays in a data center" width="400">

| Term | Meaning |
| --- | --- |
| **Striping** | Splitting data into blocks spread across disks, so they can be read or written **in parallel** (speed) |
| **Mirroring** | Writing an identical **copy** to another disk (safety) |
| **Parity** | Extra calculated data that can **rebuild** a failed disk's contents |

### RAID 0: Stripe

<img src="images/week-11/raid-0-striping.png" alt="RAID 0: data blocks a through p striped across 4 disks so they can be read from all 4 disks at once; best performance but no safety" width="480">

Data is **striped across disks**: **best performance but no safety.** If **any one** disk fails, **all** the data is lost.

### RAID 1: Mirror

<img src="images/week-11/raid-1-mirroring.png" alt="RAID 1: disk 2 is an exact mirror of disk 1, so data is safe from a single disk failure" width="420">

Every block is written to **two disks.** If one disk fails, there's a copy, but you only get **half** the total capacity.

### RAID 4 and RAID 5: Stripes with parity

<img src="images/week-11/raid-4-and-5-parity.png" alt="RAID 4 stores parity for each stripe on one dedicated parity disk; RAID 5 spreads the parity blocks across all disks in the volume" width="520">

Data is striped, plus a **parity** block for each stripe:

- **RAID 4:** all parity goes on **one dedicated parity disk**, which can become a bottleneck.
- **RAID 5:** parity is **spread across all disks**, so there's no bottleneck.

Either survives **one** disk failure. The missing data is rebuilt from the parity.

*How parity works (XOR):* if three disks hold `1011`, `0110`, and `1100`, the parity is `1011 ⊕ 0110 ⊕ 1100 = 0001`. If disk 2 dies, XOR the survivors with the parity: `0001 ⊕ 1011 ⊕ 1100 = 0110`, which is disk 2's data, back again.

### RAID 1+0 (RAID 10): Striping mirrored pairs

<img src="images/week-11/raid-10-mirrored-stripes.png" alt="RAID 1+0: data striped across 4 pairs of mirrored disks in 2 enclosures; if one disk fails there is a copy, and if one enclosure fails the data is safe in the other" width="520">

**Pairs of mirrored disks, with data striped across the pairs:** the **best performance and safety.** In the slide's example, the mirrors are split across **two enclosures**, so even a whole enclosure can fail.

### RAID summary

| Level | How | Min. disks | Survives | Usable capacity (4 × 2 TB disks) | Speed / safety | Best for |
| --- | --- | --- | --- | --- | --- | --- |
| **RAID 0** | Striped, no mirror, no parity | 2 | **0** failures | 8 TB (100%) | Fastest / ❌ none | Scratch disks (video/photo editing) |
| **RAID 1** | Mirrored | 2 | 1 disk (per pair) | 2 TB with 2 disks (50%) | Slower writes / ✅ safest | Critical data where speed isn't the issue |
| **RAID 4** | Striped + dedicated parity | 3 | 1 disk | 6 TB (75%) | Fast reads / ✅ | Large files |
| **RAID 5** | Striped + distributed parity | 3 | 1 disk | 6 TB (75%) | Fast / ✅ | General use, large files |
| **RAID 6** | Striped + **two** distributed parity blocks | 4 | **2** disks | 4 TB (50%) | Slightly slower writes / ✅✅ | When two failures must be survivable |
| **RAID 1+0** | Mirrored and striped | 4 | 1 disk per mirrored pair | 4 TB (50%) | Fastest *and* safest | Businesses needing high performance and reliability |

> **Note:** The capacity column is mine (calculated for four 2 TB disks; RAID 1 uses two). The rest comes from the slides' RAID charts.

| RAID pros | RAID cons |
| --- | --- |
| **Redundancy against hardware failure:** a disk can die without downtime | **No protection from ransomware, accidental deletion, or corruption.** RAID copies the damage to every disk instantly. |

> **Clarification:** That's why **RAID is not a backup.** It keeps you running through a dead disk, but you still need separate backups. Also, today the "I" in RAID usually stands for **"Independent"** rather than "Inexpensive."

---

# 4. Other Fault-Tolerance Mechanisms

<img src="images/week-11/server-clustering.png" alt="Clustered servers: several client computers connected to a group of servers that share the workload" width="480">

| Mechanism | How it works | Requirements |
| --- | --- | --- |
| **Server clustering** | A **group of servers** working together for performance and redundancy. If one fails, the rest keep going, maybe a bit slower, often without users noticing. | Multiple servers |
| **Electronic vaulting** | Data is copied to another system, usually **off-site**, in **batches** (near-line) | — |
| **Remote journaling** | Like electronic vaulting, but **online and in real time**, so the remote system can **take over** if the main one fails | High-speed link |
| **Server mirroring** | Like disk mirroring, but for **entire servers** | High-speed link between the primary and secondary server |

### Cloud and database backups

- **Cloud infrastructure** offers an easy, **low-cost** backup option for organizations of any size. Prices keep getting more competitive as new providers enter the market, and the cloud can also provide **automatic replication** and **disaster recovery.**
- **Database backups:** most database systems have their own backup options, including **cold (offline)** backups, with the database stopped, and **hot (online)** backups, while it's running. Each has pros and cons. *Tip:* back up the **database and its stored data**, not just regular files and profiles. **And test, test, test.**

---

# 5. Backup Strategy

**Well, it depends...** A backup strategy is based on:

- The **systems** in use
- **Criticality to the business**
- **Criticality to system function**
- **Criticality of the data** stored
- **Tolerance for data loss**

Some organizations have **low to no tolerance** for data loss: banks, e-commerce, reservation booking, city governments. *#AtlantaStillTooSoon?*

**Backups cost money!** Hardware, software, media, personnel, and storage.

<img src="images/week-11/backup-strategy-types.png" alt="Backup strategy elements around 'types of backup': full backup, incremental backup, offsite backup policy, passive backup policy, active backup policy, and encrypted backup" width="380">

## The 3-2-1 Rule

| Number | Rule | Why |
| --- | --- | --- |
| **3** | **Three copies** of the data, including the original | One failure doesn't wipe you out |
| **2** | On **2 different types of storage media** | If one kind of media fails or is lost, the other is unaffected |
| **1** | **One copy off-site** | Survives a physical incident on-site (fire, flood, theft) |

> **Modern note:** Because ransomware now hunts for and encrypts backups too, many organizations use **3-2-1-1-0**: add **1** copy that's **offline or immutable** (can't be changed or deleted, even by an admin), and **0** errors, verified by testing restores.

## Restoration Strategy: RPO & RTO

**Restoring from backups may not work** if there are problems with the backup devices, or if there isn't enough time to finish. Restoration strategies check that backups actually meet the organization's requirements *(read: compliance and auditing)*.

| Metric | Stands for | Meaning | Measured in | Slide example |
| --- | --- | --- | --- | --- |
| **RPO** | Recovery Point Objective | The **maximum amount of data** the business can tolerate losing | **Time** | **RPO = 15 minutes:** the company can lose 15 minutes of transactions without major consequences |
| **RTO** | Recovery Time Objective | The **maximum time** core applications can be down without major consequences | **Time** | **RTO = 1 minute:** the company has 1 minute to get the system back online |
| **RCO** | Recovery Cost Objective | How much **money** the business is willing to spend on backup and disaster recovery | **Currency** | — |
| **MTTF** | Mean Time To Failure | How long a system is expected to run before an unrepairable failure | **Time** | — |

**How to remember RPO vs. RTO:**

- **RPO looks backward:** how far back is your last good copy? This decides **how often** you back up. An RPO of 15 minutes means backing up at least every 15 minutes.
- **RTO looks forward:** how fast must you be running again? This decides **how** you recover. An RTO of 1 minute basically requires automatic failover (mirroring or clustering), not restoring from tape.

> **Clarification:** The slide says "RTO should be low." It should be as low as the business **needs**: lower RPOs and RTOs cost more (that's what RCO measures). A small shop might accept an RTO of a day, while a bank's trading system might need seconds.

---

# 6. Backup Security & Best Practices

### Security considerations

- **Encrypt backups... just do it!** A stolen backup tape is a data breach.
- **Don't miss backups.**
- **Verify** backups are **complete and correct** (integrity).
- **Protect** them from physical threats: fire, water, moisture, dust, electromagnetic fields.
- **Transfer them safely** between hot and cold sites.
- **All media has an end of life!** Know your media's shelf life.

### Backup testing

Testing your backups:

- Ensures **data integrity**
- Assesses **disaster readiness**
- Identifies **issues**: bottlenecks, problems with the data, problems with the hardware
- Ensures **compliance** with standards

### Best practices

| Practice | Why (in the slides' words) |
| --- | --- |
| **Plan:** backups and restores take **LOTS of time** | Set time frames for backups and restores |
| **Have policies and procedures handy** | When things go boom (and they will), you'll be thankful later! |
| **Test, test, test, test, test... and test again** | *"So we have a backup, just not sure what's on it or when..."* |
| **Inventory backup media** | *"Where's last week's backup tape?!"* |
| **Compliance and auditing** | *"We don't do backups because we like fines."* |

---

# 7. Cloud Computing

*Changing gears... with all these hardware backup devices, what about the cloud?*

<img src="images/week-11/cloud-deployment-models.png" alt="Cloud deployment models as overlapping clouds: public cloud (service over the internet, utility model, OpEx, multiple tenants), private cloud (CapEx, single tenant), community cloud (shared by a community, federated), and hybrid cloud (two or more combined)" width="450">

**Cloud computing** means using **applications, platforms, and infrastructure from a third party**, not your own hardware.

- Accessible from **browsers, smartphones, tablets, and hosts.**
- Mostly **pay-as-you-go** (pay for what you use).
- **Usually cheaper** than building your own infrastructure for the same work.
- Great for **testing and development**, as well as production.

> *"The cloud is just someone else's computer."* A meme from the slides, and the right way to think about cloud security.

## Service Models: SaaS, PaaS, IaaS

| Model | You get | You manage | Vendor manages | Slide examples |
| --- | --- | --- | --- | --- |
| **SaaS** (Software as a Service) | A **finished application** | Just your data and users | Everything else | Salesforce, Zoho Office, JustCloud, Dropbox |
| **PaaS** (Platform as a Service) | A **platform** to build, develop, and test your own apps | Your apps and data | OS, runtime, servers, network | Google Apps (see correction) |
| **IaaS** (Infrastructure as a Service) | **Virtual servers, storage, and networking**: a data center for rent | OS, apps, data | Physical hardware, virtualization | AWS, Rackspace, BlueVM, DigitalOcean, Ravello |

- **SaaS:** a software vendor offers its software to the masses. Often **cheaper** than running your own servers for the same software in-house.
- **PaaS:** organizations rent design, development, and testing platforms at a much lower cost, usually pay-as-you-go. This puts tools within reach of organizations that couldn't afford them before.
- **IaaS:** turns big **data center costs** into a more affordable budget. Customers usually have **limited control over networking.**

> **Correction:** The slides give **Google Apps** (Gmail, Docs, Calendar, the "Google Suite") as the main PaaS example. Those are **SaaS**: finished apps you just use. Google's PaaS is **Google App Engine** (part of Google Cloud). Other PaaS examples: **Heroku, Azure App Service, AWS Elastic Beanstalk.**

> **Modern note:** Some IaaS examples on the slides are dated. **Ravello** was bought by Oracle and folded into Oracle Cloud. The big three IaaS providers today are **AWS, Microsoft Azure, and Google Cloud.**

### Pizza as a Service

<img src="images/week-11/pizza-as-a-service.png" alt="Pizza as a Service 2.0: comparing homemade (traditional on-premises), communal kitchen (IaaS), bring your own (containers), takeaway (PaaS), restaurant (functions), and party (SaaS), showing which layers you manage and which the vendor manages" width="600">

| Model | Pizza version | You manage | Vendor manages |
| --- | --- | --- | --- |
| **Traditional on-premises** | **Homemade** | Everything: electric/gas, oven, fire, pizza, beer, friends, conversation | Nothing |
| **IaaS** | **Communal kitchen** | Fire, pizza, beer, friends, conversation | Electric/gas, oven |
| **Containers (CaaS)** | **Bring your own** | Pizza, beer, friends, conversation | Electric/gas, oven, fire |
| **PaaS** | **Takeaway** | Beer, friends, conversation | Electric/gas, oven, fire, pizza |
| **Functions (FaaS)** | **Restaurant** | Friends, conversation | Everything up to the beer |
| **SaaS** | **Party** | Just the conversation | Everything else |

The pizza layers map to IT layers: electric/gas = **hardware**, oven = **virtualization**, fire = **OS**, pizza = **runtime**, beer = **scaling**, friends = **functions**, conversation = **configuration.**

## Cloud Benefits

| Traditional | Cloud |
| --- | --- |
| Big **upfront CAPEX** (capital expenses: buying hardware) | **Pay-as-you-use OPEX** (operating expenses) |
| Fixed capacity | **Elasticity:** scale up and down as needed |
| You need specialized staff and do the maintenance | **Reduced specialized resources and maintenance... for you** |
| Well-planned, time-consuming ramp-up | **On-demand, self-service** |
| Single point of failure (SPoF) | **Redundancy and resilience** built in |
| Expensive traditional DR and business continuity | **Cheaper cloud DR/BC** |

Plus **ease of use** in the cloud environment... once everything is there.

## Deployment Models

| Model | Who uses it | Pros | Cons | Best for |
| --- | --- | --- | --- | --- |
| **Private** | **One** organization (single tenant) | Meets unique **high-security** needs; full control | **High CAPEX** (hardware, network, high-bandwidth Internet); extra infrastructure needed for high availability | Organizations with strict security or compliance requirements |
| **Public** | **Everyone** (multiple tenants) | **Cheapest**; huge shared infrastructure | Many tenants on the same systems make monitoring hard, so **high security is harder to assure** | Start-ups and small organizations |
| **Community** | Organizations in a particular **community** (healthcare, government, social services) | **Costs shared** across the community | Harder to secure: *"too many cooks in the kitchen"*; only as good as the organizations supporting it | Groups with shared needs and regulations |
| **Hybrid** | A **mix** of the above | Put each workload where it fits best | More complex to manage | Most real organizations |

*Hybrid example:* sensitive, high-security data on a **private** cloud, less important apps on the **public** cloud, and collaborative projects on a **community** cloud.

> **Note:** These definitions of the three service models and four deployment models come from **NIST SP 800-145**, the standard definition of cloud computing.

---

# 8. Cloud Security

*"Cloud security"... really?* Cloud apps and data require lots of **trust, faith, privacy,** and **Service Level Agreements (SLAs)**. You're running on someone else's environment.

### Cloud-specific concerns

| Concern | Why it matters |
| --- | --- |
| **Compliance** | Can you prove your data meets regulations (HIPAA, GDPR, PCI DSS) when it's on someone else's hardware, maybe in another country? |
| **Lack of segregation of duties** | The provider's admins may have broad access *(see separation of duties in [Week 3](Week-3-‐-Access-Controls#administrative-controls))* |
| **Complexity** | Cloud systems are complicated, and complexity leads to misconfigurations |
| **Shared multi-tenant environment** | Different organizations' data sits on the **same hardware** |
| **Internet-facing applications** | Everything is reachable from the Internet by default |

### The usual issues... just bigger consequences

- Vulnerabilities, threats, and attacks
- Patching and hardening
- Encryption
- Logging and auditing
- Access control
- **Physical security is still a thing!** (It's just the provider's data center now.)

The PDF's **cloud security framework** groups these into five areas: **cloud security** (core protection of cloud assets), **data security** (integrity and confidentiality), **access controls** (user access and permissions), **monitoring** (continuous surveillance for threats), and **network security** (protecting traffic and communication).

> **Note: the shared responsibility model.** Security in the cloud is **split** between the provider and the customer, and the split depends on the service model. The provider always secures the physical data center. With **IaaS**, you secure the OS, apps, data, and access. With **SaaS**, you mostly just manage your users and data. Most cloud breaches come from the **customer's side**, like misconfigured storage buckets left public or stolen credentials, not from the provider being hacked.

### Backups & cloud at a glance

| Concept | Remember |
| --- | --- |
| Incremental | Changes since the **last backup**: fast backup, slow restore |
| Differential | Changes since the **last full** backup: slower backup, fast restore |
| RAID 0 / 1 / 5 / 6 / 10 | Speed only / mirror / 1-disk parity / 2-disk parity / mirror + stripe |
| RAID ≠ backup | It doesn't protect against ransomware, deletion, or corruption |
| 3-2-1 | 3 copies, 2 media types, 1 off-site |
| RPO / RTO | How much data you can lose / how long you can be down |
| SaaS / PaaS / IaaS | Use an app / build on a platform / rent infrastructure |
| Private / public / community / hybrid | One org / everyone / a group / a mix |
| Shared responsibility | Provider secures the cloud; you secure what you put in it |

---

# 9. Sources & Credits

**Class materials**

- *Mod 11 – Data Backups & Cloud Computing*, SEC-250 slides (PDF)
- *Data Backups & Cloud Computing*, SEC-250 slides (PowerPoint), based on Chapter 13 of *The InfoSec Handbook* (Rao & Nayak, Apress Open, 2014)

**Added for notes**

- [NIST SP 800-145: The NIST Definition of Cloud Computing](https://csrc.nist.gov/pubs/sp/800/145/final)

<details>
<summary><b>Image credits (from the course slides)</b></summary>

- Pizza as a Service 2.0: Paul Kerrison ([paulkerrison.co.uk](http://www.paulkerrison.co.uk)), as shown on the image
- Differential backup diagram: watermark shows binbert.com
- RAID 0, 1, 4/5 and 1+0 diagrams, incremental backup, server room photo, clustered servers, cloud deployment models and backup strategy diagrams: uncredited on the slides

</details>
