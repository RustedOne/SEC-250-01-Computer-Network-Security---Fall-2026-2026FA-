Week 6 covers cryptography fundamentals: a bit of history, transposition and substitution, the three types of algorithms (symmetric, asymmetric, hash functions), how public and private keys give confidentiality and authenticity, PKI and digital certificates, hashing for integrity, and the main crypto attacks.

*Sources: Mod 6 – Cryptography (slides, PDF); Week 6 – Crypto (slides, PowerPoint, Chapter 8 of* The InfoSec Handbook*); my own class notes (including crypto notes that were on my Week 5 page).*

## Contents

1. [Background](#1-background)
2. [Encryption & Its Uses](#2-encryption--its-uses)
3. [Crypto Through History](#3-crypto-through-history)
4. [The Basics](#4-the-basics)
5. [The Three Types of Crypto Algorithms](#5-the-three-types-of-crypto-algorithms)
6. [Symmetric Key Crypto](#6-symmetric-key-crypto)
7. [Asymmetric (Public Key) Crypto](#7-asymmetric-public-key-crypto)
8. [PKI & Digital Certificates](#8-pki--digital-certificates)
9. [Hash Functions](#9-hash-functions)
10. [Crypto Attacks (Cryptanalysis)](#10-crypto-attacks-cryptanalysis)
11. [My Class Notes](#11-my-class-notes)
12. [Sources & Credits](#12-sources--credits)

---

# 1. Background

- There are **a lot of terms and processes** in cryptography, and loads of awesome history.
- This class concentrates on the **fundamentals.** (This topic alone is worth a class or two!)
- **These are often job interview questions**, so focus and let's start digging.

---

# 2. Encryption & Its Uses

Encryption is mainly used to protect the **confidentiality** of data, but not only that. It can also be used for **integrity** and **authentication.**

**Where have we seen encryption used?** Answers from class:

- **2FA** (authenticator codes and security keys rely on cryptography)
- **HTTPS** (the padlock in your browser)
- **Pig Latin** (a fun example of *encoding*, though not real encryption; see the note below)
- Others: Wi-Fi (WPA2/WPA3), messaging apps like Signal and WhatsApp, full-disk encryption (BitLocker, FileVault), VPNs, password managers

> **Note:** Pig Latin is a good example of **obscuring** text, but it isn't true encryption because there's **no secret key**. Once you know the rule, you can decode anyone's Pig Latin. Real encryption stays secure even when everyone knows the algorithm, as long as the **key** is secret. This idea is called **Kerckhoffs's principle**.

---

# 3. Crypto Through History

*Respect our crypto elders!*

| Cipher | Era | How it worked |
| --- | --- | --- |
| **Scytale** | Ancient Sparta | A strip of leather wrapped around a rod of a certain thickness; the message only lined up on a rod of the same size (**transposition**) |
| **Caesar cipher** | Julius Caesar, ~50 BC | Shift every letter a fixed number of places in the alphabet (**substitution**) |
| **Vigenère cipher** | 1500s | Uses a keyword to apply a *different* shift to each letter; called "the indecipherable cipher" for about 300 years |
| **Jefferson disks** | Thomas Jefferson, 1790s | A stack of lettered wheels on an axle; spin them to spell the message, then send a different row |
| **Enigma** | WWII Germany | An electromechanical rotor machine; cracking it (Alan Turing and others at Bletchley Park, building on Polish work) is thought to have shortened the war |

<img src="images/week-6/enigma-machine.jpg" alt="Close-up of the keyboard of a WWII Enigma cipher machine" width="320"> <img src="images/week-6/cylinder-cipher.jpg" alt="A wooden cylinder cipher made of rotating lettered rings, similar to a Jefferson disk" width="380">

**Crypto isn't just a "West" thing:** every society has needed to keep secrets.

- **Middle East:** the Arab scholar **al-Kindi** (9th century) wrote the first known description of **frequency analysis**, the technique that breaks simple substitution ciphers *(see [Section 10](#10-crypto-attacks-cryptanalysis))*.
- **Japan:** Japanese diplomatic and naval ciphers in WWII (like the machine U.S. codebreakers called "Purple") were famously broken by the U.S., which played a big role in the war in the Pacific.

> **Note:** The "how it worked" column and the Middle East/Japan details are mine. The slides only list the names, as links.

---

# 4. The Basics

**Cryptography** is the process of converting plain, readable text (**plaintext**) into secret, unreadable text (**ciphertext**). Encrypting and decrypting are done by **algorithms** (read: math) using **keys**.

<img src="images/week-6/encryption-decryption-basics.png" alt="Plaintext goes through encryption to become scrambled ciphertext, then through decryption back to plaintext" width="600">

| Term | Meaning |
| --- | --- |
| **Plaintext** | The original readable message |
| **Ciphertext** | The scrambled, unreadable result |
| **Encryption** | Plaintext → ciphertext |
| **Decryption** | Ciphertext → plaintext |
| **Algorithm (cipher)** | The math or procedure used |
| **Key** | The secret value that controls the algorithm |

Most algorithms are built on **transposition** or **substitution**, or a mix of both (most modern algorithms mix them):

| Technique | What happens | Example |
| --- | --- | --- |
| **Transposition** | Bits, bytes, or characters are **moved** to another position (transported) | `HELLO` → `LOHEL` (same letters, new order); the scytale |
| **Substitution** | Bits, bytes, or characters are **replaced** with other ones | `HELLO` → `KHOOR` (each letter shifted 3); the Caesar cipher |

---

# 5. The Three Types of Crypto Algorithms

<img src="images/week-6/three-types-of-crypto.png" alt="Three types of cryptography: symmetric uses one key for both encryption and decryption; asymmetric uses one key to encrypt and another to decrypt; a hash function is one-way and only encrypts the plaintext" width="500">

| Type | Keys | Reversible? | Main use |
| --- | --- | --- | --- |
| **Symmetric** | **1** shared key encrypts *and* decrypts | Yes | Encrypting data quickly (files, disks, traffic) |
| **Asymmetric** | **2** keys: public and private | Yes, with the *other* key | Key exchange, digital signatures, certificates |
| **Hash function** | **None** | **No** (one-way) | Integrity checks, password storage |

---

# 6. Symmetric Key Crypto

**Symmetric == same.** One single key encrypts, and the **same** key decrypts. *Throughout human history, this has been our method!*

<img src="images/week-6/symmetric-key-crypto.png" alt="Symmetric key cryptography: the sender encrypts the plaintext with a symmetric key into ciphertext, and the receiver decrypts it with the same key; the same key is shared by both sender and receiver" width="500">

**Example: the Caesar cipher.** The key is how many places each letter shifts in the alphabet.

```python
def caesar(text, key):
    return "".join(
        chr((ord(c) - 65 + key) % 26 + 65) if c.isalpha() else c
        for c in text.upper()
    )

print(caesar("ATTACK AT DAWN", 3))    # DWWDFN DW GDZQ
print(caesar("DWWDFN DW GDZQ", -3))   # ATTACK AT DAWN
```

| Line | Meaning |
| --- | --- |
| `def caesar(text, key):` | Defines the cipher; `key` is the shift amount |
| `ord(c) - 65` | Turns a letter into a number (A=0, B=1, ... Z=25) |
| `+ key` | Shifts it by the key |
| `% 26` | Wraps around, so Z + 1 goes back to A |
| `+ 65` and `chr(...)` | Turns the number back into a letter |
| `if c.isalpha() else c` | Leaves spaces and punctuation alone |
| `caesar(..., -3)` | Decrypting is just shifting back with the **same key** |

> **Note:** With only 25 possible keys, a Caesar cipher falls to **brute force** in seconds. Just try them all.

### Two modes: stream and block

<img src="images/week-6/block-vs-stream-cipher.png" alt="Block cipher: plaintext blocks go through an encryption function with a key to become ciphertext blocks. Stream cipher: a key generator produces a bit stream that is combined with the plaintext bits one by one" width="480">

| Mode | How it works | Examples |
| --- | --- | --- |
| **Stream cipher** | Encrypts data **bit by bit** (or byte by byte), combining it with a stream of key bits | RC4 |
| **Block cipher** | Encrypts data **block by block** (fixed-size chunks, like 128 bits for AES) | DES, 3DES, AES, IDEA, RC5, Blowfish |

### Popular symmetric algorithms

| Algorithm | Type | Key size | Status today |
| --- | --- | --- | --- |
| **RC4** | Stream | Variable | **Broken**; banned from TLS since 2015 |
| **DES** | Block | 56-bit | **Broken**; brute-forced in under a day back in 1999 |
| **3DES** (Triple DES) | Block | 112/168-bit | **Retired**; NIST disallowed it after 2023 |
| **AES** | Block | 128/192/256-bit | ✅ **The current standard**, used almost everywhere |
| **IDEA** | Block | 128-bit | Old; used in early PGP |
| **RC5** | Block | Variable | Rarely used |
| **Blowfish** | Block | Up to 448-bit | Old; replaced by Twofish/AES (but lives on in bcrypt) |

> **Modern note:** The slides call RC4 the most popular stream cipher, which was true for years. Today it's considered broken, and **ChaCha20** is the main modern stream cipher (used in TLS 1.3 and many VPNs). The "status today" column is mine.

> **Note:** Why key size matters: a 56-bit DES key has 2⁵⁶ ≈ **72 quadrillion** possibilities, which modern hardware can try quickly. A 128-bit AES key has 2¹²⁸ ≈ **3.4 × 10³⁸**, far beyond any brute-force attack.

### Symmetric's main issues

**Key management, distribution, and authentication:** how do you get the shared key to the other person **securely**? And if that one key is compromised, **all the data it protects loses confidentiality.** Shared keys left unmanaged with no authentication... *#YoureDoingITWrong*

**Solution: a Key Distribution Center (KDC).**

<img src="images/week-6/key-distribution-center.png" alt="Key Distribution Center: two users each register with the KDC, request a key, receive it and acknowledge it, then exchange ciphertext encrypted with the shared symmetric key" width="450">

1. Both users **register** with the trusted KDC.
2. One user **requests a key** to talk to the other.
3. The KDC sends the **session key** to both, and they acknowledge it.
4. The users exchange **ciphertext encrypted with that symmetric key.**

> **Note:** **Kerberos** (from [Week 3](Week-3-‐-Access-Controls#7-aaa-authentication-authorization-accounting)) is a real-world KDC: it's how Windows Active Directory hands out keys and tickets.

---

# 7. Asymmetric (Public Key) Crypto

**Asymmetric == not the same.** Two **different but mathematically related** keys:

- **Public key:** can be shared freely with everyone.
- **Private key:** must be kept secret at all costs. *You can use my public key, but my private key stays private! #GetOffMyCyberLawn!*
- Also called **Public Key Cryptography (PKC)**, public-private key, or just "public key" in the industry.
- Invented around **1976**, and it changed the tech world in a big way.
- ⚠️ **Achtung!** When one key encrypts, **only the other key** can decrypt, and vice versa.

**Pro tip: look at *whose* key is used *when*.** That's the whole trick.

### Confidentiality: encrypt with the receiver's public key

<img src="images/week-6/asymmetric-confidentiality.png" alt="Asymmetric confidentiality: the sender encrypts with the receiver's public key, and only the receiver's private key can decrypt it" width="500">

The sender encrypts with the **receiver's public key**. Only the **receiver's private key** can decrypt it, so only the receiver can read the message.

### Authenticity: sign with the sender's private key

<img src="images/week-6/asymmetric-authenticity.png" alt="Asymmetric authenticity: the sender encrypts with the sender's own private key, and anyone can decrypt with the sender's public key, proving who sent it" width="500">

The sender "encrypts" (signs) with **their own private key**. Anyone can check it with the **sender's public key**, and since only the sender has that private key, it **proves who sent it.** *Pro tip: this is different from confidentiality. Anyone can read it!*

### Both at once

<img src="images/week-6/asymmetric-confidentiality-and-authenticity.png" alt="Confidentiality and authenticity together: the sender encrypts with their own private key and then the receiver's public key; the receiver decrypts with their private key and then the sender's public key" width="500">

**Confidentiality and authenticity can work at the same time, on the same data:**

1. **Sign** with the **sender's private key** → proves authenticity.
2. **Encrypt** with the **receiver's public key** → keeps it confidential.
3. The receiver decrypts with **their private key**, then verifies with the **sender's public key.**

| Goal | Encrypt / sign with... | Decrypt / verify with... |
| --- | --- | --- |
| **Confidentiality** | Receiver's **public** key | Receiver's **private** key |
| **Authenticity** | Sender's **private** key | Sender's **public** key |

> **Clarification:** Signing is usually described as "encrypting with your private key," which works as a mental model and is roughly how RSA signatures work. In practice, you sign a **hash** of the message, not the whole message, and algorithms like DSA create signatures without encrypting anything. Asymmetric crypto is also **slow**, so real systems use it to swap a **symmetric key**, then encrypt the actual data with AES. That's what HTTPS does.

### Popular asymmetric algorithms

| Algorithm | Used for |
| --- | --- |
| **Diffie-Hellman** (1976) | **Key exchange**: two parties agree on a shared secret over an open channel (it doesn't encrypt messages itself) |
| **RSA** (Rivest, Shamir, Adleman, 1977) | Encryption **and** digital signatures |
| **DSA** (Digital Signature Algorithm) | Digital **signatures only** |

**Popular uses:** SSL/TLS, SSH, PGP, digitally signed documents, and everywhere you see the **"gold lock"** in a browser.

> **Modern note:** **Elliptic Curve Cryptography (ECC)** (like ECDHE and ECDSA) is now more common than plain RSA, because it gives the same security with much smaller keys. Also, Chrome replaced the padlock icon with a neutral "tune" icon in 2023, because people thought the lock meant a site was *trustworthy* when it only means the connection is encrypted *(see [Week 4](Week-4-‐-Software-Security#10-my-class-discussion-notes))*.

### Main advantages of public key crypto

- Only **2** different but mathematically related keys.
- You can't work out the private key from the public key, so there's **no fear in sharing public keys.**
- It provides **confidentiality + authenticity**, and with hashing (below) it adds **integrity and non-repudiation.**

> **Clarification:** The PDF slide says it's "impossible" to work out the private key from the public key. Technically it's **computationally infeasible**: it would take today's computers billions of years. A large enough **quantum computer** could break RSA and ECC, which is why NIST published its first **post-quantum cryptography** standards in 2024.

---

# 8. PKI & Digital Certificates

**How are public and private keys "assured"?** How do you know a public key really belongs to who it says?

**Public Key Infrastructure (PKI):** **Certification Authorities (CAs)** issue **digital certificates** that contain the public key and information about it.

**Analogy: a CA is like the DMV issuing driver's licenses.**

| DMV / driver's license | CA / digital certificate |
| --- | --- |
| You verify your identity to the DMV | You prove your identity (or that you control a domain) to the CA |
| The DMV issues a license with your info + expiration date | The CA issues a certificate with your public key, info + validity dates |
| You use the license for access and identification | Your certificate is used for access and authentication |
| A license can be **revoked, renewed, or lost** | **So can a digital certificate!** |

**Digital certificates** are electronic IDs used for access, resources, and authentication. They prove you are you, via your two keys. The most popular standard format is **X.509**.

### Example: Champlain College's certificate

<img src="images/week-6/champlain-digital-certificate.png" alt="Certificate viewer for *.champlain.edu: issued to Champlain College, issued by DigiCert SHA2 High Assurance Server CA, valid from May 14, 2017 to July 20, 2018, with SHA-256 and SHA-1 fingerprints" width="450">

| Field | Value | Meaning |
| --- | --- | --- |
| **Verified uses** | SSL Client Certificate, SSL Server Certificate | What the certificate can be used for |
| **Issued To: Common Name** | `*.champlain.edu` | A **wildcard** certificate covering any champlain.edu subdomain |
| **Issued To: Organization** | Champlain College | **Identity of the certificate owner** |
| **Serial Number** | 07:E2:67:58:... | The certificate's unique ID from the CA |
| **Issued By** | DigiCert SHA2 High Assurance Server CA (DigiCert Inc) | **Identity of the issuer** (the CA) |
| **Period of Validity** | May 14, 2017 – July 20, 2018 | **Validity dates** |
| **Fingerprints** | SHA-256 and SHA-1 | Hashes of the whole certificate, used to identify it |

You can view any website's certificate by clicking the icon to the left of the address bar.

> **Modern note:** This screenshot is from 2017, when certificates could last over a year. Today the maximum is **398 days**, and the CA/Browser Forum voted in 2025 to cut it step by step to **47 days by 2029**. Free CAs like **Let's Encrypt** issue 90-day certificates automatically.

---

# 9. Hash Functions

Also called **message digests** or **checksums.** A hash is a **one-way function** that assures data **integrity**:

- Any input, of any size, produces a **fixed-length** output.
- **Changing even one character completely changes the hash.**
- You **can't reverse** a hash to get the original data.

```bash
echo -n "hello" | sha256sum
echo -n "Hello" | sha256sum
```

| Input | SHA-256 hash |
| --- | --- |
| `hello` | `2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824` |
| `Hello` | `185f8db32271fe25f561a6fc938b2e264306ec304eda518007d1764826381969` |

| Part | Meaning |
| --- | --- |
| `echo -n "hello"` | Outputs the text with no newline at the end (a newline would change the hash) |
| `\|` | Pipes that text into the next command |
| `sha256sum` | Computes its SHA-256 hash |

One capital letter, and the hash is completely different.

### How hashing checks integrity

<img src="images/week-6/hash-integrity-check.png" alt="Integrity through hashing: the sender hashes the data and sends both; the receiver hashes the received data and compares the two hash values; if they match, integrity is confirmed, otherwise the message was tampered with" width="480">

1. The **sender** hashes the data and sends the data **plus the hash value.**
2. The **receiver** hashes the data they received.
3. They **compare** the two hashes.
   - **Match** → message integrity confirmed ✅
   - **No match** → the message was **tampered with** ❌

*(This is also how download checksums work. See [Week 3](Week-3-‐-Access-Controls#methods-for-protecting-data-integrity).)*

### Popular hashes

| Algorithm | Output size | Status |
| --- | --- | --- |
| **MD5** (Message Digest 5) | 128-bit | **Broken** (collisions); OK only for detecting accidental corruption |
| **SHA-1** | 160-bit | **Broken** (SHAttered collision, 2017) |
| **SHA-2** (SHA-256, SHA-512) | 256/512-bit | ✅ Current standard |
| **SHA-3** | Variable | ✅ Newer standard (2015), built differently from SHA-2 |
| **MAC** (Message Authentication Code) | Varies | See the clarification below |

> **Clarification:** The slides list MD5's "ancestors" as MD1, MD2, MD3, and MD4. Only **MD2** (1989) and **MD4** (1990) were ever published. MD1 and MD3 were never released. Also, a **MAC isn't a hash function** on its own. It's a hash (or cipher) combined with a **secret key**, like **HMAC**. A plain hash proves data wasn't changed *accidentally*, but an attacker can just recompute it. A MAC also proves the data came from someone who **knows the key**.

### Hashes + signatures = integrity + non-repudiation

Combine the two: **hash** the message, then **sign the hash** with your private key. That's a **digital signature**, and it provides:

- **Integrity:** the hash proves nothing changed.
- **Authenticity:** only your private key could have made the signature.
- **Non-repudiation:** you can't later deny sending it.

*(The diagram for this is in [Week 2](Week-2-‐-Key-Concepts-and-Principles#6-the-cia-triad--the-parkerian-hexad).)*

---

# 10. Crypto Attacks (Cryptanalysis)

**Cryptanalysis** is the study of breaking crypto.

| Attack | What the attacker has / does |
| --- | --- |
| **Ciphertext-only** | Has only ciphertext, and tries to get the key from it |
| **Known-plaintext** | Has some plaintext *and* its matching ciphertext, and uses them to find the key |
| **Chosen-plaintext** | Picks their own plaintext, gets it encrypted, then analyzes the results to find the key and decrypt other ciphertext |
| **Brute force** | Tries **every possible key** until one works. Long keys make this impractical. |
| **Frequency analysis** | Looks for **common patterns** in ciphertext. In English, *E, T, A, O* are the most common letters, so the most common symbol in a substitution cipher is probably *E*. |
| **Rubber hose** | Forces the key out of a *person* through threats or coercion. *"Hey... it's an option, possibly effective, and certainly quicker."* |

> **Note:** The rubber hose joke makes a serious point: **people are often the weakest link** *(see [Week 1](Week-1-‐-Introductions#the-weakest-link-humans))*. The strongest encryption doesn't help if someone can be pressured into giving up the key.

### Crypto at a glance

| Concept | Remember |
| --- | --- |
| Symmetric | 1 key, fast, hard to share safely (AES) |
| Asymmetric | 2 keys, slow, solves key sharing (RSA, ECC, Diffie-Hellman) |
| Confidentiality | Encrypt with the **receiver's public** key |
| Authenticity | Sign with the **sender's private** key |
| Hash | One-way fingerprint for integrity (SHA-256) |
| Digital signature | Hash + private key = integrity, authenticity, non-repudiation |
| PKI / CA | Vouches that a public key belongs to someone (like the DMV) |
| Certificate | X.509 ID holding a public key, owner, issuer, and dates |

---

# 11. My Class Notes

*My own notes, lightly cleaned up. These were on my Week 5 page and have been moved here.*

- **Cryptography:** making codes.
- Something as simple as an inside joke can be considered cryptography.
- It's an entire field of study.
- **Ciphers** are methods of encryption that stop outsiders from reading a message.
- CIA is not the feds; it's **Confidentiality, Integrity, and Authentication.**
- **NR (non-repudiation)** is when an action is performed that can't be denied.
- **Multi-factor authentication** isn't just digital; it can be used for physical security too, like a fingerprint or Face ID. (Don't trust the latter.)
- We have to make security for the average person. Not everyone has the best memory.
- Two ways to encrypt things: **symmetric** and **asymmetric** encryption.
- Two common applications: **data-at-rest encryption** and **data-in-transit encryption.**
- Lots of different ciphers have been used throughout history, becoming more common and more complicated over time.
- **Public keys** are for the public, and **private keys** are for yourself.
- **Digital certificates:** they're the public key you use, kind of. An authority that trusts you issues them.
- **Blockchain:** a digital ledger that records transactions.
- **Cryptocurrency:** digital money.

> **Clarification (CIA):** In the CIA triad, the "A" is **Availability**, not Authentication *(see [Week 2](Week-2-‐-Key-Concepts-and-Principles#6-the-cia-triad--the-parkerian-hexad))*. In cryptography specifically, the goals are often listed as **confidentiality, integrity, authentication, and non-repudiation**, which is probably where the mix-up came from.

> **Clarification (certificates):** A **digital certificate** contains your **public key** plus your identity, and is **signed by a Certificate Authority**. The CA doesn't so much "trust you" as **verify** your identity (or that you control a domain) and vouch for it. Your browser trusts the CA, so it trusts the certificate. *(See [Section 8](#8-pki--digital-certificates).)*

> **Note (blockchain):** Blockchains rely on the crypto from this week. Each block contains the **hash** of the previous block (so changing old data breaks the chain), and transactions are approved with **digital signatures** from the owner's private key.

---

# 12. Sources & Credits

**Class materials**

- *Mod 6 – Cryptography*, SEC-250 slides (PDF)
- *Week 6 – Crypto*, SEC-250 slides (PowerPoint), based on Chapter 8 of *The InfoSec Handbook* (Rao & Nayak, Apress Open, 2014)

**Added for notes**

- [NIST Post-Quantum Cryptography project](https://csrc.nist.gov/projects/post-quantum-cryptography)
- [RFC 7465: Prohibiting RC4 Cipher Suites](https://www.rfc-editor.org/rfc/rfc7465)

<details>
<summary><b>Image credits (from the course slides)</b></summary>

- Symmetric, asymmetric, KDC and hash integrity diagrams: *The InfoSec Handbook*, Chapter 8 (Rao & Nayak, Apress Open)
- Champlain College certificate: screenshot from the course slides
- Enigma and cylinder cipher photos, encryption basics, three types of crypto and block/stream cipher diagrams: uncredited on the slides

</details>
