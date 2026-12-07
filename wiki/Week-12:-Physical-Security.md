Week 12 covers physical security and social engineering: physical threats, the parts of a physical security program, CPTED and environmental design, facility construction (walls, doors, windows), power (UPS and power problems), fire detection and suppression, locks, personnel access controls and biometrics, fences, lighting, CCTV, physical intrusion detection, and the human side: social engineering.

*Sources: Mod 12 – Physical Security (slides, PDF), covering Chapters 14 and 15 of* The InfoSec Handbook*.*

## Contents

1. [Why Physical Security?](#1-why-physical-security)
2. [Physical Threats](#2-physical-threats)
3. [Physical Security Programs](#3-physical-security-programs)
4. [Designing for Security: CPTED](#4-designing-for-security-cpted)
5. [Facility Construction](#5-facility-construction)
   - [Walls, Doors & Windows](#walls-doors--windows)
6. [Power](#6-power)
7. [Fire Detection & Suppression](#7-fire-detection--suppression)
8. [Locks](#8-locks)
9. [Personnel Access Controls & Biometrics](#9-personnel-access-controls--biometrics)
10. [Perimeter: Fences, Gates & Lighting](#10-perimeter-fences-gates--lighting)
11. [Surveillance & Intrusion Detection](#11-surveillance--intrusion-detection)
12. [Social Engineering](#12-social-engineering)
13. [Sources & Credits](#13-sources--credits)

---

# 1. Why Physical Security?

- **Network security is only as secure as its physical security.** Both are equally important in cybersecurity. The best firewall doesn't help if someone can walk out with the server.
- It's easy to overlook, but physical security affects **all three parts of the CIA triad**:

| CIA | Physical example |
| --- | --- |
| **Confidentiality** | Someone reads a password on a sticky note, or steals a laptop |
| **Integrity** | Someone plugs a malicious device into an unlocked network closet |
| **Availability** | A flood, fire, or power outage takes down the data center |

**Class poll:**

- *Raise your hand* if you leave your computer unlocked in the lab and walk away from it.
- *Raise your hand* if you write down passwords to remember them.
- *What physical security measures have you personally encountered?*

*(Physical security first came up as one of the four layers of security in [Week 2](Week-2-‐-Key-Concepts-and-Principles#physical-security), and as physical access controls in [Week 3](Week-3-‐-Access-Controls#physical-controls).)*

---

# 2. Physical Threats

<img src="images/week-12/flooded-server-room.jpg" alt="A server room flooded with water up to the middle of the server racks" width="400">

| Type | Examples |
| --- | --- |
| **Natural / environmental** | Floods, earthquakes, storms, fire, snow, extreme temperatures |
| **Supply system** | Power, communications, water, gas outages |
| **Man-made** | Unauthorized access, disgruntled employees, accidents, vandalism, fraud, theft |

---

# 3. Physical Security Programs

<img src="images/week-12/revolving-door-entrance.jpg" alt="A glass revolving door at a building entrance, which slows people down and lets only one person through at a time" width="220">

A physical security program works in layers, roughly in this order:

| Layer | Goal | Examples |
| --- | --- | --- |
| **Prevention / deterrence** | Discourage the attempt | Fences, security guards, signs |
| **Delay / reduction** | Slow attackers down and limit damage | Layers of defense, locks, barriers |
| **Detection** | Notice it's happening | Alarms and detectors, CCTV footage |
| **Assessment** | Judge how bad it is | Response time, level of damage |
| **Procedures (response)** | Act on it | Fire suppression, emergency processes, law enforcement, subject-matter-expert (SME) consultants |

The idea: **delay** attackers long enough that **detection** and **response** can catch them. That's defense-in-depth for the physical world *(see [Week 1](Week-1-‐-Introductions#defense-in-depth))*.

### Measuring the program

How do you know physical security is working? Track metrics like:

- The number of **successful and unsuccessful** crimes or disruptions
- The **time** between detection, assessment, and recovery
- The number of **false positive and false negative** alerts *(same idea as IDS alerts in [Week 9](./Week-9:-Firewalls#alert-outcomes))*
- The **time it takes to defeat a control** (how long a lock or door holds out)
- **Business impact and financial loss ($$)**

---

# 4. Designing for Security: CPTED

**Crime Prevention Through Environmental Design (CPTED)** designs the **environment** so it discourages crime in the first place.

Examples:

- **Low hedges**, so there's visibility and nowhere to hide
- **Windows looking out at parking** areas
- **Outdoor benches and furniture**, so people are around and watching
- **Clear lines of sight**

| CPTED strategy | Idea | Example |
| --- | --- | --- |
| **Natural access control** | Guide people where they're supposed to go, using **security zones** | "Employees Only" signs, a single visible entrance |
| **Natural surveillance** | Make it easy for people to **see what's going on** | Benches that encourage people to sit and watch for activity; windows facing walkways |
| **Natural reinforcement** (territorial) | Make it clear an area is **owned and cared for** | Gardens and hedges that naturally block paths |

**CPTED vs. target hardening:**

| | CPTED | Target hardening |
| --- | --- | --- |
| **Approach** | Use the **environment** to influence behavior | **Deny access** with physical barriers |
| **Examples** | Lighting, landscaping, sightlines | Locks, bars, bollards, reinforced doors |
| **Feel** | Open and welcoming | Fortress-like |

Most sites use **both.**

---

# 5. Facility Construction

Things to consider when building or choosing a facility:

- **Walls, ceilings, and floors**
- **Doors and windows**
- **HVAC** (heating, ventilation, air conditioning): servers need cooling and controlled humidity
- **Electric power**
- **Water and gas** lines (and where they run relative to the server room)
- **Fire detection and suppression**

## Walls, Doors & Windows

### Walls

| Consideration | Options |
| --- | --- |
| **Construction type** | **Light frame** (wood; cheap, burns easily) vs. **heavy construction** (masonry, concrete) |
| **Fire rating** | **Incombustible** (steel: won't burn, but can lose strength in high heat) vs. **fire-resistant** (rebar in concrete: holds up longer in a fire) |
| **Emissions** | Walls can **block or absorb sound and electrical emissions**, so nobody outside can listen in or pick up signals |

> **Note:** Walls around sensitive rooms should go **all the way to the true ceiling**, not just to the drop ceiling. Otherwise someone can climb over through the ceiling space.

### Doors

<img src="images/week-12/door-latch-taped-open.jpg" alt="A door latch held back with rubber bands so the door won't lock when it closes" width="300">

*A door is only as secure as the people using it: a rubber band on the latch defeats the lock.*

| Consideration | Meaning |
| --- | --- |
| **Hollow vs. solid-core** | Hollow doors are easy to break through; solid-core doors hold up much better |
| **Hinges and strike plates** | Hinges on the **outside** can be popped off; weak strike plates let a door be kicked in |
| **Mantraps** | A small room with **two doors**, where only one can open at a time. It stops **tailgating** (someone following you through). Now often called an **access control vestibule.** |
| **Fail-safe vs. fail-secure** | What happens to an electronic lock when the **power fails** (see below) |

| | Fail-safe | Fail-secure |
| --- | --- | --- |
| **On power failure** | Door **unlocks** | Door **stays locked** |
| **Protects** | **People** (they can get out in a fire) | **Assets** (the server room stays shut) |
| **Used for** | Exits, stairwells, public areas | Vaults, server rooms, secure storage |

> **Note:** Life safety always comes first. Fire codes require that people can always get **out**, even if a "fail-secure" door stays locked from the outside.

### Windows

| Type | Properties |
| --- | --- |
| **Standard** | Cheapest, breaks easily into sharp pieces |
| **Tempered** | Heat-treated, about 4–5× stronger; shatters into small, less dangerous pieces |
| **Acrylic** | Stronger than glass, but scratches and gives off toxic fumes when burned |
| **Embedded wires** (wired glass) | Wire mesh holds the glass together when it breaks; used for fire doors |
| **Laminated** | A plastic layer between glass sheets holds it together; hard to break through (used in car windshields and security glass) |

> **Note:** The properties column is mine; the slide lists only the window types.

---

# 6. Power

### Uninterruptible Power Supplies (UPS)

<img src="images/week-12/desktop-ups.jpg" alt="A small desktop UPS with several power outlets for battery backup and surge protection" width="300"> <img src="images/week-12/large-facility-ups.jpg" alt="Large floor-standing UPS cabinets in a facility's electrical room" width="230">

A **UPS** keeps equipment running on **batteries** during a power outage, long enough to shut down safely or for a generator to start.

| Type | How it works | Switchover |
| --- | --- | --- |
| **Online** (double-conversion) | Equipment **always** runs off the battery/inverter, which is **constantly charged** by utility power | **Instant**: there's nothing to switch, so it's quicker than standby |
| **Standby** (offline) | Charges the batteries, but equipment runs on utility power until there's an **outage** | A few milliseconds |

> **Note:** There's also a common middle option, **line-interactive**, which corrects small voltage problems without switching to battery. Data centers usually pair UPSs with **generators** for long outages.

### Electric power terms

| Term | Meaning |
| --- | --- |
| **Ground** | A safe path for stray electricity; bad grounding causes noise and shock hazards |
| **Noise** | Unwanted electrical interference on the line |
| **Clean power** | Steady power with no fluctuations or interference, kept that way with **voltage regulators** and **line conditioners** |
| **EMI** (electromagnetic interference) | Interference from **motors, cable placement, elevators, fluorescent lights** |

### Power fluctuations

| Category | Momentary (short) | Prolonged (long) |
| --- | --- | --- |
| **Excess power** (too much voltage) | **Spike** | **Surge** |
| **Power loss** (no power) | **Fault** | **Blackout** |
| **Degradation** (low voltage) | **Sag / dip** | **Brownout** |

> **Correction:** The slide labels the middle row (fault vs. blackout) as "Clean Power." It's actually **power loss**: a fault is a brief outage, and a blackout is a long one.

---

# 7. Fire Detection & Suppression

<img src="images/week-12/fire-sprinkler-head.jpg" alt="A ceiling fire sprinkler head with a glass bulb that bursts when it gets hot" width="320">

### Classes of fire

| Class | Fuel | Suppression |
| --- | --- | --- |
| **A** | Common combustibles: paper, wood, cloth | Water, foam |
| **B** | Flammable liquids and fuels: gasoline, oil | Foam, CO₂, dry chemical |
| **C** | **Electrical** (energized equipment) | CO₂, dry chemical, clean agents. **Never water!** |
| **D** | Combustible **metals** (magnesium, lithium, sodium) | Special dry powder |
| **K** | Commercial **kitchen** cooking oils and fats | Wet chemical |

> **Note:** The slide is titled "Types of fires and their suppression methods" but only lists the fire types, so the suppression column is mine (US classes). For server rooms, **clean agent** systems (like FM-200 or inert gases) put out fires without damaging electronics. The slide's "metals and minerals" for Class D is specifically combustible **metals**.

### Types of detectors

| Detector | Triggers on |
| --- | --- |
| **Smoke-activated** (photoelectric) | Smoke blocking or scattering a light beam |
| **Heat-activated** (rate-of-rise) | Temperature **rising quickly** |
| **Fixed-temperature sensors** | Reaching a **pre-set temperature** |

**More sensitive = more false positives.** The same trade-off as an IDS.

### Sprinklers

| Type | How it works | Good for |
| --- | --- | --- |
| **Wet pipe** | Pipes **always contain water**; a head opens when its bulb bursts from heat | Most buildings; fastest and cheapest |
| **Dry pipe** | Pipes hold **pressurized air**, not water, until a head opens and the **pressure drops**, letting water in | Unheated spaces where pipes could freeze |
| **Pre-action** | Water **isn't released right away**: a detector must trigger first to fill the pipes, *then* a head has to open | **Data centers:** protects against accidental discharge |
| **Deluge** | **All** heads are open; releases large volumes of water at once | High-hazard areas (chemical storage, aircraft hangars) |

---

# 8. Locks

**Locks are delay devices.** They don't stop a determined attacker; they **buy time** for detection and response.

| Lock type | How it works |
| --- | --- |
| **Warded** (mechanical) | A basic padlock with internal obstructions (wards); the **easiest to pick** |
| **Tumbler: pin** (mechanical) | Spring-loaded **pins** in a cylinder must be pushed to the right height by the key. The most common door lock. |
| **Tumbler: wafer** (mechanical) | Uses flat **wafers** instead of pins; cheaper and less secure (desk drawers, filing cabinets) |
| **Combination** | Opened with a sequence of numbers |
| **Programmable** (electronic) | Supports extra features (below) |

Programmable lock features:

| Feature | What it does |
| --- | --- |
| **Delay** | Raises an alarm if the door is held open too long |
| **Override** | Lets security open it in an emergency |
| **Master keying** | Supervisors can open many locks with one code or key |
| **Hostage alarm** (duress code) | A special code opens the door *and* silently calls for help |

### Administrative responsibilities

- **Manage and log key ownership**, especially **master and sub-master keys.** A lost master key means re-keying the building.

### Circumventing locks

| Technique | How it works |
| --- | --- |
| **Tension wrench** | Applies turning pressure to the cylinder while the pins are picked |
| **Raking** | A pick is pushed to the back of the lock, then pulled out with upward pressure to bounce the pins into place |
| **Lock bumping** | A specially cut **bump key** is struck so it jolts the pins open |

> **Note:** These are covered so defenders know what to protect against. Use them only on locks you own or have permission to test (as in lockpicking sport clubs). High-security locks resist bumping and picking.

---

# 9. Personnel Access Controls & Biometrics

### Common types

| Type | Factor |
| --- | --- |
| **ID badge**, with a password or PIN | Something you **have** + something you **know** |
| **Smart card**, with biometrics | Something you **have** + something you **are** |

*(Combining factors like this is **multi-factor authentication**.)*

### Biometric authentication

Biometrics can be **expensive**, but **very useful.**

| Biometric | Type |
| --- | --- |
| **Voice recognition** | Behavioral |
| **Signature patterns** | Behavioral |
| **Fingerprint** | Physiological (body scan) |
| **Facial** | Physiological |
| **Eye** (iris or retina) | Physiological |

**A good biometric is:**

| Quality | Meaning |
| --- | --- |
| **Unique** | Different for every person |
| **Repeatable** | Gives the same result every time for the same person |
| **Accessible** | Easy to capture |
| **Universal** | Everyone has it |
| **Acceptable** | People are willing to use it |

**Even biometrics can be faulty!**

| Error | Also called | What happens | Risk |
| --- | --- | --- | --- |
| **False rejection** | Type I error, FRR | A legitimate user is **denied** | Annoying (availability) |
| **False acceptance** | Type II error, FAR | An impostor is **let in** | **Dangerous** (security) |

The point where the two error rates are equal is the **Crossover Error Rate (CER)**. The **lower the CER, the more accurate** the system.

> **Note:** The error rates table and CER are mine, from standard biometrics terminology. They're classic certification exam topics.

---

# 10. Perimeter: Fences, Gates & Lighting

### Fences: height matters

| Height | Effect |
| --- | --- |
| **3–4 feet** | Deters **casual** trespassers |
| **6–7 feet** | **Too high to climb easily** |
| **8+ feet** (often with barbed wire on top) | Deters **most** people, even determined intruders |

**Fence tops tilted in vs. out:** barbed wire tilted **out** keeps people from climbing **in**, and tilted **in** keeps people from climbing **out** (like a prison).

### Gates: 4 classes

| Class | Use |
| --- | --- |
| **Class I** | **Residential** |
| **Class II** | **Commercial**; general public access |
| **Class III** | **Industrial**; limited access is expected |
| **Class IV** | **Restricted** access (like prisons or airports) |

### Lighting

- **Brighter areas are better for security!** Make sure lights **overlap** so the whole area is lit, with no dark gaps.
- **Point light toward high-traffic areas** that security staff can see.
- Lighting is cheap, deters intruders, and makes CCTV much more useful.

---

# 11. Surveillance & Intrusion Detection

### CCTV (closed-circuit television)

<img src="images/week-12/cctv-cameras.jpg" alt="Several different security cameras, including bullet and dome cameras, mounted on one pole" width="300">

Cameras use **Charge-Coupled Devices (CCDs)** to convert light into electrical signals for monitors and recorders.

| Term | Meaning |
| --- | --- |
| **Depth of field** | The part of the scene that's **in focus** on the monitor. It depends on the **lens size** (focal length), the **lens opening** (aperture), and the **distance** to the object. |
| **Iris** | Controls the **amount of light** coming in: **manual** or **auto** (adjusts itself for day and night) |
| **Fixed mount vs. PTZ** | A fixed camera points one way; a **Pan-Tilt-Zoom** camera can be moved and zoomed remotely |

> **Correction / modern note:** The slide says "Charged-Coupled Devices"; the correct name is **Charge-Coupled Device**. Most modern security cameras use **CMOS** sensors instead of CCDs, and are **IP cameras** on the network. That means they need patching and strong passwords too: remember the **Mirai** botnet from [Week 5](./Week-5:-Malware#7-botnets).

### Physical intrusion detection systems

Physical IDSs detect changes in **light, sound, vibration, motion, temperature,** or **radio frequency (RF)**.

| System | How it detects | Examples |
| --- | --- | --- |
| **Electro-mechanical** | A **change or break in a circuit** | Magnetic contacts on doors and windows, pressure mats |
| **Volumetric** | Changes in the environment of a whole area (**more sensitive**) | See below |

| Volumetric type | Detects |
| --- | --- |
| **Photometric** (photoelectric) | Something interrupting a **light beam** |
| **Passive infrared (PIR)** | Changes in **heat** (body heat moving through the room) |
| **Acoustical** | **Sound** |
| **Vibration** | **Vibration** (someone breaking through a wall or window) |
| **Wave pattern** | Disturbances in **microwave, ultrasonic, or low-frequency** waves it sends out |
| **Proximity** (capacitance) | Changes in a **magnetic or electrical field** around an object, like a safe |

### Physical security at a glance

| Concept | Remember |
| --- | --- |
| Program layers | Deter → delay → detect → assess → respond |
| CPTED | Use the environment (sightlines, lighting, landscaping) |
| Fail-safe vs. fail-secure | Unlocks to protect people vs. stays locked to protect assets |
| Spike / surge, fault / blackout, sag / brownout | Too much, none, too little (short vs. long) |
| Fire classes | A common, B liquids, C electrical, D metals, K kitchen |
| Pre-action sprinkler | The data center choice |
| Locks | Delay devices; manage your keys |
| Biometric errors | False rejection (Type I) vs. false acceptance (Type II); CER |
| Fences | 3–4 ft casual, 6–7 ft hard to climb, 8 ft+ most people |

---

# 12. Social Engineering

**How do you get into secure locations, or get sensitive information?** Often, by just **asking a person.**

**Social engineering (SE)** means getting information or access by manipulating **people** instead of computers. Attackers also mine what people share publicly on Instagram, Facebook, TikTok, and so on.

**Why is SE so effective?**

- **Humans are low-hanging fruit**
- **Cost-effective:** no fancy tools needed
- **Easy to do**

**Employees are an organization's largest asset *and* its largest threat.** *(See "the weakest link" in [Week 1](Week-1-‐-Introductions#the-weakest-link-humans).)*

### SE is based on common human traits

| Principle | Why it works | Example attack |
| --- | --- | --- |
| **Helpful nature** | People want to help, especially someone in distress or difficulty | "I'm locked out and my presentation starts in 5 minutes, can you let me in?" |
| **Trusting nature** | People instinctively trust others | A friendly stranger in a hi-vis vest is assumed to belong |
| **Obeying authority** | People tend to follow orders from superiors or authority figures | A fake "CEO" email asking for an urgent wire transfer |
| **Fear** | People are afraid of the consequences of not following instructions | "Your account will be suspended unless you verify your password now" |

> **Note:** The example attacks are mine. Common SE techniques include **phishing** (email), **vishing** (phone), **smishing** (text), **pretexting** (a made-up story), **tailgating** (following someone through a door), and **baiting** (leaving infected USB drives around). The best defenses are **training**, a culture where it's OK to say no and **verify requests through another channel**, and physical controls like mantraps against tailgating.

---

# 13. Sources & Credits

**Class materials**

- *Mod 12 – Physical Security*, SEC-250 slides (PDF), covering Chapters 14 (Physical Security and Biometrics) and 15 (Social Engineering) of *The InfoSec Handbook* (Rao & Nayak, Apress Open, 2014)

<details>
<summary><b>Image credits (from the course slides)</b></summary>

- Flooded server room, revolving door, taped door latch, UPS units, sprinkler head and CCTV camera photos: uncredited on the slides

</details>
