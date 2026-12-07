Week 4 covers software and web application security: why it matters, the integrity countermeasures software needs, common weaknesses in web apps, browsers and servers, the major attacks (SQL injection, command injection, buffer overflows, cross-site scripting, cookie theft), and how to prevent them.

*Sources: Mod 4 – Software Security (slides, PDF); Software Security (slides, PowerPoint version, Chapter 6 of* The InfoSec Handbook*); my own class notes, including the Week 4 Wireshark discussion.*

## Contents

1. [Why Software Security Matters](#1-why-software-security-matters)
   - [Common Issues](#common-issues)
   - [Countermeasures](#countermeasures)
2. [Web Browsers, Servers & Apps](#2-web-browsers-servers--apps)
   - [Vulnerabilities in Web Applications](#vulnerabilities-in-web-applications)
   - [Vulnerabilities in Web Browsers](#vulnerabilities-in-web-browsers)
   - [Vulnerabilities in Web Servers](#vulnerabilities-in-web-servers)
3. [Common Attacks on Web Applications](#3-common-attacks-on-web-applications)
4. [SQL Injection](#4-sql-injection)
5. [Command Injection](#5-command-injection)
6. [Buffer Overflows](#6-buffer-overflows)
7. [Cross-Site Scripting (XSS)](#7-cross-site-scripting-xss)
8. [Cookies](#8-cookies)
9. [Prevention](#9-prevention)
10. [My Class Discussion Notes](#10-my-class-discussion-notes)
11. [Sources & Credits](#11-sources--credits)

---

# 1. Why Software Security Matters

*Now more technical stuff...* The course has covered the foundational buzzwords, principles, and frameworks. From here on it goes deeper into the technical side, which takes **focus, persistence, and time management**, key skills in the program and in the field.

**Why do we need software security?**

- More and more software and web-based applications run over the Internet, and now on lots of consumer devices (**IoT**).
- Most aren't built with the best practices for **application development** and **infrastructure security.**
- *What can go wrong with software in areas like **medicine** or **aviation**?* A bug there can cost lives, not just data, so security policies have to keep up.

## Common Issues

Just a few:

| Issue | What it means |
| --- | --- |
| **Misconfiguration** | Insecure settings, defaults left on |
| **Non-validated inputs** | The app trusts whatever the user types |
| **Coding errors** | Bugs that create security holes |
| **Man-in-the-middle (MitM) attacks** | An attacker secretly sits between you and the site, reading or changing traffic |
| **Man-in-the-browser attacks** | Malware *inside* your browser changes pages or transactions |
| **Session hijacking** | Stealing a logged-in user's session (often their session cookie) |
| **Weak encryption keys** | Keys short or predictable enough to crack |
| **Weak, default, or no passwords** | Easy to guess or look up |
| **Weak authentication mechanisms** | Single factor, poor password reset, etc. |
| **SQL injection** | See [Section 4](#4-sql-injection) |
| **Buffer overflows** | See [Section 6](#6-buffer-overflows) |

## Countermeasures

Software needs to protect the **integrity** of data at every stage:

<img src="images/week-4/software-security-countermeasures.png" alt="Software application security in the center, surrounded by eight countermeasures: completeness and correctness of inputs, completeness and correctness of processing, completeness and correctness of updates, and preservation of integrity of data in transmission and in storage" width="480">

| Countermeasure | Ensures that... |
| --- | --- |
| **Completeness of inputs** | Nothing important is missing |
| **Correctness of inputs** | The data entered is valid and safe |
| **Completeness of processing** | The system performed **all** the steps |
| **Correctness of processing** | The system performed the steps **correctly** |
| **Completeness of updates** | All updates happened everywhere they should |
| **Correctness of updates** | Updates applied the correct values |
| **Integrity of data in transmission** | Data wasn't lost or altered in transit |
| **Integrity of data in storage** | Data stays accurate, unaltered, and consistent over time |

---

# 2. Web Browsers, Servers & Apps

<img src="images/week-4/web-application-architecture.png" alt="Web application architecture: a web client reaches the web server and web application through the internet and firewalls; the web application connects to a database and operating system behind another firewall" width="520">

A web application has many parts, and **every one can be attacked**: the **browser** (client), the **web server**, the **web application**, the **database**, the **operating system**, and the **network and firewalls** between them.

## Vulnerabilities in Web Applications

- **Misconfiguration**
- **Non-validated (invalid) inputs**
- **Not patching** known vulnerabilities
- **Permissions** set too loosely
- **Downloads** (malicious or unverified files)
- **Login/logout issues** (sessions that never expire, logout that doesn't actually end the session)

## Vulnerabilities in Web Browsers

| Vulnerability | Example |
| --- | --- |
| **Bad configurations** | Insecure settings, outdated browser |
| **Unnecessary or untrusted add-ons** | Extensions (the puzzle piece icon in your browser) that can read everything you do |
| **Pop-ups** | Ads or windows that cover the screen and block the page until you interact with them. Fake "**WARNING! 5 viruses detected!**" pop-ups (scareware) are a classic. |
| **Scripts** | Malicious JavaScript running in the page |
| **Malware/executables can run** | Downloads that run code on your machine |

The slides also show a browser's default **content settings** for cookies, images, and JavaScript:

<img src="images/week-4/browser-content-settings.png" alt="Browser content settings page with options for cookies (allow local data, keep until you quit, block sites, block third-party cookies), images, and JavaScript (allow all sites or block all sites)" width="300">

By default, browsers **allow cookies and allow JavaScript on all sites**. That's convenient, but it's also what makes XSS and cookie theft possible.

## Vulnerabilities in Web Servers

- **Default users/permissions** not changed
- **Sample files/scripts** not removed (demo pages often have known holes)
- **Default configurations** not changed
- **Directory permissions** left at the defaults, or just set up badly
- **No patches.** *What's a patch?* A software update that fixes bugs and security holes.
- **No firewall configuration.** *"Do we need to download more firewall?"* 😄

> *"My other computer is your computer."*: the slide's joke about what an attacker thinks of an unpatched server.

---

# 3. Common Attacks on Web Applications

<img src="images/week-4/web-application-attacks.png" alt="Hexagon diagram of important attacks on web applications: SQL and command injection, buffer overflows, session hijacking, cookie poisoning, password cracking, and cross-site scripting" width="400">

| Attack | One-line description |
| --- | --- |
| **SQL / command injection** | Sneaking commands into input fields so the database or OS runs them |
| **Buffer overflows** | Overfilling memory to crash a program or run attacker code |
| **Cross-site scripting (XSS)** | Injecting scripts that run in *other users'* browsers |
| **Session hijacking** | Taking over a logged-in user's session |
| **Cookie poisoning** | Changing cookie values to impersonate users or bypass checks |
| **Password cracking** | Guessing or brute-forcing passwords |

---

# 4. SQL Injection

**SQL (Structured Query Language)** is a very common language for databases.

| SQL statement | What it does |
| --- | --- |
| `SELECT ROLE FROM USERS WHERE login='jones' AND password='12345';` | Looks up the role of user *jones*, if the password matches |
| `UPDATE USERS SET phone='1-802-865-645' WHERE LNAME='SMITH';` | Changes Smith's phone number |
| `DELETE FROM USERS WHERE LNAME='SMITH';` | Deletes Smith's record |

### How web apps use SQL

Most web apps have a **form for data entry** connected to a **database**. When you search a store for "water filters" or log in, the app builds a SQL query from what you typed:

```sql
SELECT * FROM Products WHERE Description = 'Water Filters';
SELECT ACCTID FROM CUSTOMERS WHERE email = 'jsmith@gmail.com' AND password = 'rover';
```

The slide's "web form to database" example looks up a customer's account and balance after login:

```sql
SELECT FNAME, LNAME, ACCTID, BALANCE FROM CUSTOMER
WHERE ACCTID = (SELECT ACCTID FROM CUSTOMER WHERE email = $email AND password = $password);
```

> **Correction:** The slide versions have a few SQL errors, fixed above. SQL uses a single `=` for comparison, not `==`. The quotes have to match (`"Water Filters'` mixes a double and a single quote). Text values like the phone number need quotes. And a subquery (the `SELECT` inside the `WHERE`) needs parentheses.

### The attack

**SQL injection** happens when the app pastes user input **straight into** the query. If the attacker types SQL instead of normal input, the database runs it. For example, entering this as the email on a login form:

```text
' OR '1'='1' --
```

turns the query into:

```sql
SELECT ACCTID FROM CUSTOMERS WHERE email = '' OR '1'='1' --' AND password = '...';
```

| Part | Effect |
| --- | --- |
| `'` | Closes the email string early |
| `OR '1'='1'` | Adds a condition that's **always true**, so every row matches |
| `--` | Starts a SQL **comment**, so the password check is ignored |

The result: logged in without a password.

**SQL injection is used to:**

- Understand the database **structure and contents**
- **Get data** out of the database
- **Add, modify, or drop (delete)** data
- **Bypass authentication**
- **Execute commands remotely**

### The real fix: parameterized queries

Input validation helps, but the main defense is **parameterized queries** (prepared statements). The query and the data are sent **separately**, so input can never become code:

```python
cursor.execute(
    "SELECT ACCTID FROM CUSTOMERS WHERE email = ? AND password_hash = ?",
    (email, password_hash)
)
```

| Part | Meaning |
| --- | --- |
| `cursor.execute(...)` | Runs a query against the database |
| `?` | A **placeholder** where data goes, never code |
| `(email, password_hash)` | The user's values, sent separately and treated purely as data |
| `password_hash` | Passwords should be stored hashed, never as plain text *(see [Week 3](Week-3-‐-Access-Controls#9-my-class-discussion-notes))* |

> **Note:** The "real fix" section is mine, not from the slides. OWASP lists parameterized queries as the primary defense against SQL injection.

---

# 5. Command Injection

**Command injection** happens when an unsanitized input field lets user data reach the **system shell** along with a legitimate command.

Imagine a web page that pings an IP address you type in. If the app passes your input straight to the shell, you can tack on extra commands:

| Input | What happens |
| --- | --- |
| `168.12.0.28 && dir` | **Windows:** runs the ping, then `dir` lists the directory contents |
| `168.12.0.28; cat /etc/passwd` | **Linux:** runs the ping, then `cat /etc/passwd` shows the system's user accounts |

| Symbol | Meaning |
| --- | --- |
| `&&` | Run the next command if the first one succeeds |
| `;` | Run the next command no matter what |

The slides also show a **SQL injection that runs OS commands** on Microsoft SQL Server, typed into a store's search box:

```sql
Blah';exec master..xp_cmdshell "dir c:\*.* /s > c:\directorylist.txt"--
```

| Part | Meaning |
| --- | --- |
| `Blah'` | Fake search text, then a quote to break out of the query |
| `;` | Ends the original statement and starts a new one |
| `exec master..xp_cmdshell` | Calls SQL Server's built-in procedure that runs Windows commands |
| `dir c:\*.* /s > c:\directorylist.txt` | Lists every file on the C: drive and saves the list to a file |
| `--` | Comments out the rest of the original query |

> **Modern note:** `xp_cmdshell` has been **disabled by default** since SQL Server 2005, precisely because of attacks like this. Admins can still turn it on, though.

> **Note:** `/etc/passwd` doesn't actually contain password hashes on modern Linux (those are in `/etc/shadow`, which only root can read). It still leaks every username on the system, which helps attackers.

---

# 6. Buffer Overflows

### Normal program operation

- A program takes **inputs** and does computations on them. Modern programs **call functions** to perform common tasks.
- Function inputs (**parameters**), local **variables**, and the **return address** (where to go back to when the function finishes) are stored on the **stack**.

### The attack

A **buffer overflow** happens when an application writes **more data to a memory location than it can hold**, overwriting the adjacent memory. It's possible because of a **lack of bounds checking**, meaning no check on the length of inputs.

<img src="images/week-4/stack-buffer-overflow.png" alt="Stack-based buffer overflow from the handbook: before the attack, the stack frame holds parameters, the return address, the base pointer and variables; after the attack, it holds malicious code and a malicious return address pointing to it" width="520">

| | Before the attack | After the attack |
| --- | --- | --- |
| **Parameters** | Parameter 1 to M | Overwritten with **malicious code** |
| **Return address** | Points back to the calling function | Overwritten with a **malicious return address** that points to the attacker's code |
| **Base pointer address** | Normal | Overwritten with arbitrary data |
| **Variables** | Variable 1 to N | Variable N (the buffer that overflowed) |

When the function finishes, the program "returns" to the attacker's address and **runs the attacker's code.**

A classic vulnerable example in C:

```c
char name[8];
gets(name);
```

| Line | Problem |
| --- | --- |
| `char name[8];` | Reserves space for only 8 characters |
| `gets(name);` | Reads input with **no length limit**, so typing 100 characters overwrites whatever comes after `name` on the stack |

> **Modern note:** `gets()` is so dangerous it was **removed from the C language** in C11. Modern systems also add defenses: **stack canaries** (detect overwrites), **ASLR** (randomizes memory addresses), and **DEP/NX** (marks the stack as non-executable). Memory-safe languages like Rust, Go, Java, and Python prevent most buffer overflows entirely.

---

# 7. Cross-Site Scripting (XSS)

- XSS happens because **inputs are not validated.** *#SoundFamiliar?*
- Attackers embed a **script** in a web form field.
- The server can **store** it and later serve it to another, unsuspecting user, whose browser **runs the script.**
- Malicious scripts are easy to embed, and the goal is to get them **executed in other users' browsers.**

### Why JavaScript?

**JavaScript** was one of the first languages to make web pages interactive, and **security wasn't a concern** at the time. Here's a normal script:

```html
<!DOCTYPE html>
<html>
<head>
<script>
function myFunction() {
  document.getElementById("demo").innerHTML = "Paragraph changed.";
}
</script>
</head>
<body>
<h1>JavaScript in Head</h1>
<p id="demo">A Paragraph.</p>
<button type="button" onclick="myFunction()">Try it</button>
</body>
</html>
```

| Line | Meaning |
| --- | --- |
| `<script> ... </script>` | Holds JavaScript code the browser runs |
| `function myFunction()` | Defines a function |
| `document.getElementById("demo").innerHTML = ...` | Finds the element with id `demo` and replaces its contents |
| `<p id="demo">` | The paragraph that gets changed |
| `onclick="myFunction()"` | Runs the function when the button is clicked |

### The attack

A simple script looks like this:

```html
<script>alert('hi')</script>
```

It pops up a box that says "hi." **What happens if someone types this into a web form instead of normal input?** If the site displays it without cleaning it up, the browser **runs it**, and the page shows a pop-up saying "hi." A harmless pop-up proves the site is vulnerable. A real attacker would run something worse, like stealing cookies.

<img src="images/week-4/xss-overview.png" alt="XSS overview: an attacker injects a malicious script into a vulnerable webpage, the server saves it into a database, a victim requests the page, the data containing the script is loaded, and the script runs in the victim's browser and calls back to the attacker" width="600">

1. The attacker **injects a malicious script** into a vulnerable web page.
2. The server **saves** it into a database.
3. A victim **requests** the page.
4. The page loads with the malicious script inside.
5. The script **runs in the victim's browser** and can call back to the attacker.

| Type of XSS | How it works |
| --- | --- |
| **Stored (persistent)** | The script is saved on the server (in a comment, profile, or post) and hits everyone who views it. *This is the one in the slides.* |
| **Reflected** | The script is in a link, and the server "reflects" it back in the response. The victim has to click the attacker's link. |
| **DOM-based** | The page's own JavaScript inserts the attacker's input into the page, without the server being involved. |

> **Note:** The reflected and DOM-based types are added for completeness. The slides only describe stored XSS.

---

# 8. Cookies

**Cookies** are small files a website stores in your browser to maintain your data:

- **Settings / preferences** (language, dark mode)
- **Session utilization** (your shopping cart)
- **Authentication** (keeping you logged in)

**How can they be a security vulnerability?** An **authentication cookie** basically *is* your login. Anyone who steals it can become you on that site, with no password needed.

<img src="images/week-4/stored-xss-cookie-theft.png" alt="Stored XSS attack to steal cookies: 1) the attacker places bad code on a vulnerable website; 2) a user navigates to the site and submits a cookie; 3) the site lets the user log in; 4) the malicious code sends the user's cookie to the attacker" width="300">

1. The attacker places bad code on a vulnerable website.
2. A user navigates to the site and submits their cookie.
3. The website lets the user log on.
4. The malicious code sends the **user's cookie to the attacker.**

**Web applications would be much more secure without JavaScript and/or cookies. But do we want that?** Without them, you'd have to log in on every page, carts wouldn't remember anything, and most modern sites wouldn't work. It's a classic **security vs. usability** trade-off.

> **Note:** Sites can protect cookies with flags. **HttpOnly** stops JavaScript from reading the cookie, which blocks the theft in the diagram. **Secure** sends it only over HTTPS. **SameSite** stops other sites from sending it along with their requests.

---

# 9. Prevention

How can we prevent these attacks?

| Defense | Stops |
| --- | --- |
| **Validate all inputs:** bounds checking plus acceptable values | Injection, XSS, buffer overflows |
| **Configure web applications appropriately** | Misconfiguration, default settings |
| **#PatchAllTheThings!** Web server, app server, database server, browsers... | Known vulnerabilities |
| **Don't save your credentials in a web browser... just... no** | Credential theft from the browser |
| **Log off** when you're done with a web application | Session hijacking on shared or stolen devices |

> **Modern note:** On saving passwords: the slide's advice is about browsers storing passwords insecurely, which used to be a big risk. Today a dedicated **password manager** (or a modern browser's encrypted manager, protected by a strong main password and MFA) is generally recommended over reusing passwords you can remember. Just don't let the browser save passwords on **shared** computers.

> **Note:** Beyond input validation, the main defenses are **parameterized queries** for SQL injection, **output encoding** for XSS (turning `<` into `&lt;` so it shows up as text instead of running), a **Content Security Policy (CSP)** header, and cookie flags like **HttpOnly**. The **OWASP Top 10** is the standard list of the most critical web app risks.

### Authentication + encryption

To protect data further, we make sure the site we connect to is **legitimate** and that data **can't be read** by people who shouldn't see it. *How?* **Digital certificates and TLS** (the "S" in HTTPS). *Pro tip: we dig deep into these in a few weeks, so best prepare! >:)* *(See [Week 6](./Week-6:-Crypto).)*

### Attacks at a glance

| Attack | Root cause | Key defense |
| --- | --- | --- |
| SQL injection | User input treated as SQL code | Parameterized queries |
| Command injection | User input passed to the OS shell | Avoid shell calls; strict allow-lists |
| Buffer overflow | No bounds checking on input length | Bounds checks, safe functions, memory-safe languages |
| XSS | User input shown as HTML/JS | Output encoding, CSP |
| Cookie theft / session hijacking | Stealable session cookies | HttpOnly/Secure flags, HTTPS, log off |

---

# 10. My Class Discussion Notes

*My own notes from class, lightly cleaned up. Slide content has been merged into the sections above.*

**Software & web**

- The people who designed cookies had a lot of foresight.
- Pop-up malware might not even be sophisticated enough to harm a computer or survive a restart; interesting.
- If you try to connect to a web server and it doesn't have anything available, you'll most likely get an error message.
- **HTTP** = no security/encryption.
- **HTTPS** = secure/encrypted.

> **Clarification:** HTTPS means the **connection** is encrypted and the site has a valid certificate for that domain name. It doesn't mean the site itself is **trustworthy**: most phishing sites use HTTPS now too.

**Wireshark**

- Wireshark is like a 3-year-old asking constant questions.
- Each packet has several fields nested inside each other, like Russian dolls.
- The top layer holds the important information; the bottom layer holds the raw data.
- Getting the name of a website is a very useful tool, as it lets you see what's going on.
- Cut the network connection if you believe the network, or something that came over it, was malicious.

> **Clarification:** The Russian doll comparison is spot on. That's called **encapsulation**: each layer wraps the one above it. In Wireshark's **packet details** pane, the list starts with the *lowest* layers (Frame, Ethernet, IP, TCP) and ends with the application data (like HTTP). The **bottom pane** shows the raw bytes in hex. *(Networking is covered in [Week 8](./Week-8:-Network-Security).)*

**Other**

- Check the links in the lessons for malware. Not very smart. Hm.
- Plausible deniability, a good friend to have. (What are we, politicians now?)
- Fake money is very bad.
- The only way to own a farm is to inherit one.

---

# 11. Sources & Credits

**Class materials**

- *Mod 4 – Software Security*, SEC-250 slides (PDF) and *Software Security* (PowerPoint), based on Chapter 6 of *The InfoSec Handbook* (Rao & Nayak, Apress Open, 2014)

**Added for corrections and notes**

- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)

<details>
<summary><b>Image credits (from the course slides)</b></summary>

- Stack-based buffer overflow (Figure 6-7): *The InfoSec Handbook*, Chapter 6 (Rao & Nayak, Apress Open)
- Stored XSS cookie theft diagram: Microsoft Security Intelligence Report (URL cited on the slide)
- Countermeasures, web application architecture, web attacks, XSS overview and browser content settings images: uncredited on the slides

</details>
