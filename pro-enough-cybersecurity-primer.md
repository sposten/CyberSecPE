# The "Pro Enough" Cybersecurity Primer

**By Sam Posten, ProEnough LLC** · [proenough.com](https://proenough.com) · Edition 1.0 (December 2026) · Free under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

Welcome! If you're a student or a new engineer, security probably shows up in your life as a mix of mandatory training videos, scary headlines, and a teammate who keeps saying "we should really turn on MFA for that." It can feel like a secret society with its own language: CVEs, SIEMs, IOCs, zero trust, kill chains. Is it a job for specialists, or is it your job too?

It's both. Specialists hunt threats and run incident response all day, but **most security failures start with an ordinary engineering decision**: a storage bucket left public, a password reused, an admin account without MFA, a dependency nobody patched, a log nobody kept. The person who makes or prevents that mistake is usually not on the security team. It's the developer, the IT generalist, the data scientist, the founder. It's you.

The good news: you don't need to be a hacker or memorize every acronym to make a real difference. You need to be **Pro Enough**: able to see risk in the systems you touch, make the safe choice without a fight, spot a phish before you click, and keep your head when something goes wrong. That's what this primer is for.

Here's the layout. **Part 1** gives you the foundations: why security matters, the law and ethics, a short history, and the mental models professionals use. **Part 2** covers identity and cryptography, the two things that hold everything else up. **Part 3** walks the stack: networks, endpoints, applications, cloud, people, malware, and vulnerability management. **Part 4** is a hands-on scenario: you'll secure a small startup from scratch, then respond to a phishing-led account takeover from the first alert to the postmortem. **Part 5** covers governance, AI, personal hygiene, careers, and a "Have I been hacked?" playbook. Three appendices give you a cheat sheet, a glossary, and where to go next.

*Last updated: December 2026. Threats, product names, exam versions and standards (especially post-quantum cryptography and certificate lifetimes) change quickly in this field, so double-check anything that looks dated.*

---

## Part 1: Foundations

### 1. Why Security Is Everyone's Job

#### The Engineer in the Middle
Picture the last big breach you read about. The root cause probably wasn't a genius with a never-seen flaw. It was more like:

- A remote-access portal with a stolen password and **no multi-factor authentication** (MFA).
- A cloud storage bucket set to **public** "just for testing" and never set back.
- A known vulnerability with a patch available for **months** that nobody applied.
- An API that returned **any** customer's records if you changed the number in the URL.
- An employee who got a convincing email, then a convincing phone call, and helped the attacker in.

Each is a decision an ordinary engineer, admin or employee made or could have prevented. Security teams can't review every line of code, cloud setting and login; security that works is spread across everyone, like quality.

#### Security Is a Property, Not a Product
Security is a **property** of a system, like reliability. You can't bolt it on at the end any more than you can bolt on "fast"; it comes from many small choices about defaults, access, logging, secrets and patching.

You don't have to be perfect: attackers mostly go for easy targets. MFA everywhere, fast patching of known-exploited bugs, good backups and least privilege put you ahead of most real-world victims.

#### What "Pro Enough" Looks Like
By the end of this primer you should be able to:

- Explain the core vocabulary (risk, threat, vulnerability, attack surface) without notes.
- Set up strong authentication for yourself and a small team: password manager, MFA, passkeys.
- Recognize the most common app and cloud mistakes before they ship.
- Read a vulnerability advisory and decide how urgent it is.
- Spot social engineering, including the new deepfake flavors.
- Know the first five things to do when an account, laptop or server looks compromised.
- Talk to a security team in their language, and know where to learn more.

> **Try It Yourself (5 mins):** Make a quick list of every account that would hurt if someone else got into it: email, code hosting (GitHub/GitLab), cloud console, password manager, bank, phone carrier. Next to each, write "MFA: yes/no/unsure." Keep that list; Section 33 turns it into a plan.

---

### 2. Ethics and the Law: Only Touch What You're Allowed to Touch

This section is short and comes early on purpose. It's the one rule in security that can actually land you in court.

#### The Golden Rule
**Only test systems you own, or systems you have explicit written permission to test.** "Test" includes scanning ports, trying passwords, poking at a website's input fields with attack strings, intercepting someone else's traffic, and "just looking" in a bucket you found open. Curiosity is not a defense.

Analogy: picking the lock on your own front door to learn is fine. Picking your neighbor's "to show them it's weak" is breaking and entering.

#### The Laws You Should Know Exist
Know the names:

| Region | Law | In plain English |
| :--- | :--- | :--- |
| United States | **Computer Fraud and Abuse Act (CFAA)** | Accessing a computer "without authorization" or "exceeding authorized access" is a federal crime. Many states have their own versions. |
| United Kingdom | **Computer Misuse Act 1990** | Unauthorized access, and making or supplying tools intended for it, are offenses. |
| European Union | National laws under the **Directive on attacks against information systems** | Similar offenses across member states. |
| Everywhere | **Terms of service / EULAs** | Software licenses and site terms often forbid reverse engineering or automated scanning. Breaking them can bring civil claims even where it isn't a crime. |

In 2022 the US Department of Justice said it would not charge **good-faith security research** under the CFAA, but that's a prosecution policy, not a shield against lawsuits, and it doesn't cover other countries. Don't build your career on edge cases.

#### Permission, Done Properly
When you do security testing at work or for a client, you get a **scope** in writing: which systems, which techniques, which dates, who to call if something breaks. Penetration testers call this the **rules of engagement**. If it isn't in scope, it's out of bounds.

#### Found Something by Accident?
It happens: you notice that a site leaks data, or an API returns more than it should. The responsible path:

1. **Stop.** Don't download more data, don't "confirm" by accessing other accounts.
2. **Look for a disclosure channel:** a `security.txt` file (`https://example.com/.well-known/security.txt`, defined in RFC 9116), a bug bounty program, or a security contact.
3. **Report clearly and privately**, with only what's needed to reproduce it.
4. **Give them time to fix it** before talking publicly. Section 22 covers bug bounties and coordinated disclosure in detail.

> [!IMPORTANT]
> **Everything hands-on in this guide runs on your own machine, in a throwaway virtual machine, or on legal practice platforms built for it** (Section 35). This guide teaches defense and understanding. It does not teach you to break into anything, and nothing here gives you permission to test a system you don't own.

> **Try It Yourself (2 mins):** Look at a real `security.txt` file. Many large sites publish one:
> ```bash
> curl -s https://www.google.com/.well-known/security.txt
> curl -s https://github.com/.well-known/security.txt
> ```
> Notice the `Contact:` and `Policy:` lines. That's where a responsible researcher starts.

---

### 3. A Short History of Getting Hacked

Attackers' motives shifted from curiosity to money, geopolitics and industrial-scale extortion. The short version:

```mermaid
flowchart TD
    A["1988: Morris worm"] --> B["2000s: mass worms and viruses"]
    B --> C["2005-2015: organized cybercrime"]
    C --> D["2010: Stuxnet and nation-state ops"]
    D --> E["2017: WannaCry and NotPetya"]
    E --> F["2019-now: ransomware as a business"]
    F --> G["2020s: supply chain and identity attacks"]
```

#### 1988: The Morris Worm
On November 2, 1988, Cornell graduate student Robert Tappan Morris released a self-spreading program onto the early internet. It exploited weak passwords and bugs in common Unix services (`sendmail`, `fingerd`), and a flaw in its own logic made it reinfect machines over and over until they ground to a halt. A meaningful fraction of the few tens of thousands of connected computers were affected. Morris became the first person convicted under the then-new CFAA, and the incident led directly to the creation of **CERT/CC** at Carnegie Mellon, the first coordinated computer emergency response team. Lesson one, still true: **one bug plus automatic spreading equals a very bad day for everyone.**

#### The 2000s: Worms Go Mainstream
As Windows PCs flooded onto always-on broadband, mass-spreading worms followed: **ILOVEYOU** (2000) spread by email and tricked people into opening an attachment; **Code Red** (2001) and **SQL Slammer** (2003) spread by scanning for unpatched servers, with Slammer infecting most vulnerable hosts within minutes. Microsoft responded with its Trustworthy Computing push and the regular "Patch Tuesday" monthly update cycle. Lesson: **patching and secure defaults matter at internet scale.**

#### The Rise of Organized Cybercrime
By the mid-2000s, attacks were about money. Criminal groups built **botnets** (armies of infected PCs) to send spam and launch denial-of-service attacks, banking trojans like **Zeus** stole online-banking credentials, and huge payment-card breaches hit retailers. The **2013 Target breach** became a textbook case: attackers got in through credentials stolen from an HVAC vendor, then moved to the payment systems. Lesson: **your security includes your suppliers'**, and flat networks let attackers wander.

#### Nation-State Operations
In 2010, researchers dissected **Stuxnet**, a highly sophisticated worm that sabotaged centrifuges at an Iranian uranium-enrichment facility, widely attributed to the US and Israel. It showed that code could cause physical damage, and that governments were in the game. Later years brought the 2014 **Sony Pictures** attack (attributed by the US to North Korea), attacks on Ukraine's power grid in 2015 and 2016, and the **SolarWinds** supply-chain compromise disclosed in December 2020, where a nation-state actor slipped a backdoor into a widely used IT-management product's updates. Lesson: **trusted software updates can be a delivery channel.**

#### 2017: The Year Worms Came Back
**WannaCry** (May 2017) combined ransomware with a leaked exploit called EternalBlue against an old Windows file-sharing protocol (SMBv1), hitting hospitals, factories and railways worldwide. A patch had been available for about two months. A few weeks later, **NotPetya** posed as ransomware but was really destructive, spreading from a compromised Ukrainian accounting software update to global shipping, pharma and logistics companies. Lesson: **unpatched, flat networks fail all at once.**

#### The Ransomware Era
From around 2019, ransomware became a business model with franchises. **Ransomware-as-a-service** gangs rent their tools to "affiliates," who break in, steal data, encrypt systems and demand payment, often threatening to leak the stolen data too (**double extortion**). The **Colonial Pipeline** attack in 2021 began with a compromised VPN password on an account without MFA, and the operator shut down a major US fuel pipeline for days. The **Change Healthcare** attack in 2024 began, according to the parent company's testimony to Congress, with a remote-access portal that lacked MFA, and it disrupted pharmacy and insurance payments across the US for weeks. Lesson: **identity is the new perimeter, and backups are your last line.**

#### The 2020s: Supply Chain, Identity, and Mass Exploitation
Recent years added new patterns:

- **Log4Shell** (December 2021): a flaw in a tiny, ubiquitous Java logging library put a huge share of the world's software at risk at once.
- **Mass exploitation of file-transfer tools** like MOVEit (2023), where one gang stole data from thousands of organizations through a single bug.
- The **XZ Utils backdoor** (2024): a years-long effort to become a trusted maintainer of an open-source library and plant a backdoor, caught almost by luck when an engineer noticed slow SSH logins.
- **Infostealers** feeding stolen passwords and session cookies into attacks on cloud platforms, as in the 2024 wave of breaches of Snowflake customer accounts that lacked MFA.
- **Deepfakes:** in 2024, an employee at engineering firm Arup's Hong Kong office was tricked into transferring roughly US$25 million after a video call with what looked and sounded like the company's CFO and colleagues, all of them fakes.

The through-line: **attackers go where the effort is lowest and the payoff is highest.** Today that means stolen identities, unpatched internet-facing systems, the software supply chain, and people.

> **Try It Yourself (5 mins):** Pick one incident above and read the official write-up or a good news summary (CISA advisories at `cisa.gov` are a great free source). Write one sentence: "This would have been stopped or limited by ___." Most of the time the answer is boring: MFA, patching, segmentation, or backups.

---

### 4. The CIA Triad (and Friends)

#### Why It Matters
When someone says "is this secure?", the honest answer is "secure *against what*?" The **CIA triad** gives you the three things you're usually protecting. It's the oldest model in the field, and still the fastest way to think through a design.

#### The Three Legs
- **Confidentiality:** only the right people can *read* it. Threats: data breaches, eavesdropping, a public bucket. Tools: access control, encryption.
- **Integrity:** nobody can *change* it without being noticed. Threats: tampered records, a modified software update, a man-in-the-middle altering a payment. Tools: hashes, digital signatures, access control, audit logs.
- **Availability:** it *works* when people need it. Threats: ransomware, denial of service, a deleted database, a bad update. Tools: redundancy, backups, rate limiting, capacity planning.

Analogy: a bank vault. Confidentiality: only account holders see inside. Integrity: nobody swaps the gold for painted lead. Availability: it opens during business hours. A vault nobody can open is perfectly confidential and useless.

The legs pull against each other (keys only one person holds are great for confidentiality, terrible for availability when they leave). Good security is deliberate trade-offs.

#### Two More You'll Hear
- **Authenticity:** you can trust *who* something came from. A login proves you're you; a code-signing signature proves the update came from the vendor.
- **Non-repudiation:** someone *can't deny* they did something later. Digital signatures plus good logs give you this: "this commit was signed with Alex's key at 14:02."

#### Using It in Real Life
Run any feature through the triad. Say you're building a "download your invoice" button:

| Property | Question | Example control |
| :--- | :--- | :--- |
| Confidentiality | Can user A download user B's invoice? | Check ownership on every request (Section 17). |
| Integrity | Can someone alter an invoice amount? | Server-side calculation, signed PDFs, audit log. |
| Availability | What happens if 10,000 people click at once? | Caching, rate limiting, queueing. |
| Authenticity | How does the customer know it's really from us? | HTTPS, signed email (DKIM), consistent sender domain. |
| Non-repudiation | Can we prove what we sent and when? | Immutable logs with timestamps. |

> **Try It Yourself (3 mins):** Integrity in action. Hash a file, change one character, hash it again:
> ```bash
> echo "Pay Alex 100 dollars" > note.txt
> sha256sum note.txt          # macOS: shasum -a 256 note.txt
> echo "Pay Alex 900 dollars" > note.txt
> sha256sum note.txt
> ```
> One character changed, and the fingerprint is completely different. That's how downloads, Git commits and software updates detect tampering.

---

### 5. Threats, Vulnerabilities, Risk, and Attack Surface

#### Why It Matters
These four words get used loosely, and the confusion leads to bad priorities. Get them straight and you can explain *why* you're fixing one thing before another, which is half of a security job.

#### The Vocabulary
- **Asset:** something of value. Customer data, source code, a production database, your company's reputation, your laptop.
- **Threat:** something or someone that could cause harm. A ransomware gang, a disgruntled insider, a flood, a careless admin.
- **Vulnerability:** a weakness a threat could use. An unpatched bug, a weak password, a missing access check, an untrained employee.
- **Exploit:** the actual technique or code that uses a vulnerability.
- **Risk:** the chance that a threat uses a vulnerability to hurt an asset, *combined with* how bad it would be. A common shorthand: **risk = likelihood × impact.**
- **Control:** anything that reduces risk: a patch, MFA, a firewall rule, a backup, a policy, training.

Analogy: your house (asset), burglars nearby (threat), an open back window (vulnerability), a burglar climbing in (exploit), a window lock (control). Risk depends on how many burglars and how much is inside.

```mermaid
flowchart TD
    T["Threat (who or what)"] -->|uses| V["Vulnerability (weakness)"]
    V -->|to harm| A["Asset (what you value)"]
    A --> R["Risk = likelihood x impact"]
    C["Controls"] -->|reduce| V
    C -->|reduce| R
```

#### What to Do About a Risk
Every risk ends up in one of four buckets:

| Option | Meaning | Example |
| :--- | :--- | :--- |
| **Mitigate** | Reduce likelihood or impact with controls | Turn on MFA; add backups |
| **Transfer** | Make someone else carry part of it | Cyber insurance; a managed service with a contract |
| **Avoid** | Stop doing the risky thing | Don't store card numbers; use a payment processor |
| **Accept** | Consciously live with it | A low-value internal wiki without SSO, documented and revisited |

The key word in "accept" is *consciously*. Unknown risks aren't accepted; they're just ignored.

#### Attack Surface
Your **attack surface** is the sum of every place an attacker could try to get in or cause harm: open network ports, public web pages and APIs, login forms, email inboxes, third-party integrations, employees' phones, the build pipeline, even the help desk's password-reset process. **Smaller is better.** Every service you turn off, every port you close, every unused account you delete is a door you no longer have to guard.

#### Threat Modeling in Ten Minutes
**Threat modeling** is just thinking about what could go wrong before an attacker does. A widely used lightweight version asks four questions:

1. What are we building? (Sketch it: boxes and arrows.)
2. What can go wrong?
3. What are we going to do about it?
4. Did we do a good job?

For question 2, the **STRIDE** mnemonic from Microsoft helps you brainstorm: **S**poofing (pretending to be someone), **T**ampering (changing data), **R**epudiation (denying an action), **I**nformation disclosure, **D**enial of service, **E**levation of privilege. Notice how they map onto the CIA triad plus authenticity and non-repudiation.

> **Try It Yourself (10 mins):** Sketch a tiny app you know (a to-do app with a login, a database and a mobile client). For each arrow between boxes, write one STRIDE threat and one control. Congratulations, you've done a threat model.

---

### 6. Threat Actors and How Attacks Unfold

#### Why It Matters
Defending against "hackers" in general is impossible. Defending against the *likely* attackers for your organization, using the *likely* techniques, is very doable. Knowing who attacks and why tells you where to spend effort.

#### Who's Out There
| Actor | Typical motive | Typical methods | Who should worry most |
| :--- | :--- | :--- | :--- |
| **Cybercriminals** | Money | Phishing, stolen passwords, ransomware, fraud, infostealers | Everyone. This is the most common threat by far. |
| **Nation-state groups** (often called **APTs**, advanced persistent threats) | Espionage, sabotage, geopolitics, sometimes money | Zero-days, supply-chain attacks, long quiet campaigns | Governments, defense, critical infrastructure, tech, telecom, researchers |
| **Hacktivists** | Ideology, publicity | Website defacement, denial of service, data leaks | Organizations in the news |
| **Insiders** | Money, grievance, or plain mistakes | Misusing legitimate access, accidental exposure | Everyone; accidents are far more common than malice |
| **Opportunists / "script kiddies"** | Bragging rights, curiosity | Off-the-shelf tools, scanning for easy targets | Anyone with an unpatched internet-facing system |

Two lessons: for most organizations the realistic adversary is a criminal crew after easy money, not a superspy; and **many breaches are accidents**, like a misconfigured bucket.

#### The Cyber Kill Chain
In 2011, Lockheed Martin popularized the **Cyber Kill Chain**, borrowing a military idea: an attack is a sequence of steps, and breaking *any* link stops it.

```mermaid
flowchart TD
    A["1. Reconnaissance"] --> B["2. Weaponization"]
    B --> C["3. Delivery"]
    C --> D["4. Exploitation"]
    D --> E["5. Installation"]
    E --> F["6. Command and control"]
    F --> G["7. Actions on objectives"]
```

Walk a phishing attack through it: the attacker looks you up on LinkedIn (**reconnaissance**), builds a fake login page (**weaponization**), emails you a link (**delivery**), you type your password and they log in (**exploitation**), they add their own MFA device or OAuth app to stay in (**installation**), they control your account remotely (**command and control**), and they read your email to commit invoice fraud (**actions on objectives**). Phishing-resistant MFA (Section 9) breaks the chain at step 4.

#### MITRE ATT&CK: The Detailed Map
**MITRE ATT&CK** (`attack.mitre.org`) is a free, constantly updated knowledge base of real attacker behavior. It's organized as a matrix:

- **Tactics** are the *why*: the attacker's goal at that moment, such as Initial Access, Persistence, Privilege Escalation, Defense Evasion, Credential Access, Lateral Movement, Exfiltration, Impact.
- **Techniques** are the *how*, each with an ID. A few you'll see everywhere: **T1566 Phishing**, **T1078 Valid Accounts** (logging in with stolen credentials), **T1486 Data Encrypted for Impact** (ransomware).
- Each technique lists real groups that used it, plus ideas for detection and mitigation.

Security teams use ATT&CK as a shared language ("we detect T1078 but not T1098 Account Manipulation"), to check coverage of their detections, and to plan exercises. You don't need to memorize it; you need to know it exists and how to look things up.

> **Try It Yourself (5 mins):** Open `attack.mitre.org`, search for **T1566** (Phishing), and read the "Mitigations" and "Detection" sections. Then look up **T1078** (Valid Accounts). Notice how often MFA and good logging appear.

---

### 7. Security Principles That Never Go Out of Style

#### Why It Matters
Tools change every year. These principles have barely changed in fifty years, and they'll help you make good calls on technologies that don't exist yet. When you're unsure about a design, test it against this list.

#### Least Privilege
Give every person, service and program **only the access it needs, only for as long as it needs it**. The intern doesn't need production database admin. The backup script needs to *write* backups, not delete them. A CI job needs to deploy one service, not all of them.

Analogy: a hotel key card opens your room and the gym, not every room on the floor. If you lose it, the damage is limited.

In practice: separate admin accounts from daily accounts, short-lived credentials over permanent ones, scoped API tokens, and regular access reviews ("does Alex still need this?").

#### Defense in Depth
Assume every single control will fail sometimes, so **layer them**. A phishing email gets past the spam filter (layer 1); the user is trained to report it (layer 2); if they click anyway, phishing-resistant MFA blocks the login (layer 3); if a session is stolen, anomaly alerts fire (layer 4); if ransomware runs, offline backups restore the data (layer 5). Think castle: moat, wall, gate, guards.

#### Secure by Default
The **default** configuration should be the safe one, because most people never change defaults. Ship with MFA on, debug mode off, storage private, ports closed, strong TLS settings. Make insecure options possible but deliberate. The flip side, **fail secure** (or "fail closed"): if the access-check service is down, deny access rather than allow everyone.

#### Zero Trust
Old networks used a "castle and moat" model: everything inside the corporate network was trusted. Then laptops went home, apps went to the cloud, and attackers who got past the moat once could wander freely. **Zero trust** (described in NIST SP 800-207) means **never trust a request just because of where it comes from.** Every request is checked: who is the user, how strongly did they authenticate, is their device healthy, should they have access to *this* resource *right now*? It's a design direction, not a product you buy, despite many vendors' marketing.

#### Separation of Duties
No single person should be able to complete a sensitive action alone. The person who requests a payment shouldn't approve it; the developer who writes code shouldn't be able to merge and deploy it to production without review. This defeats both insider fraud and the attacker who steals one account. Pull-request reviews and two-person approval for wire transfers are everyday examples.

#### A Few More Worth Knowing
- **Open design:** security shouldn't depend on keeping the design secret (Kerckhoffs's principle in cryptography: only the key is secret). "Security through obscurity" is fine as an extra layer, never as the only one.
- **Assume breach:** plan as if an attacker is already inside. What would you see? How would you limit them? How would you recover?

> [!TIP]
> **The one-sentence design review:** "If this account, key or server were compromised tomorrow, what could the attacker reach, and how would we know?" If the answer is "everything" and "we wouldn't," apply least privilege and logging until it isn't.

> **Try It Yourself (5 mins):** On your own Linux or macOS machine, check who has admin rights:
> ```bash
> getent group sudo wheel 2>/dev/null   # Linux: members of the admin groups
> dscl . -read /Groups/admin GroupMembership   # macOS
> ```
> Is every name there one that needs to be? That's a least-privilege review.

---

## Part 2: Identity and Cryptography

Almost every attack is either "log in as someone else" or "read or change data you shouldn't." Identity and cryptography stop both. This part teaches them at an engineer's level: enough to choose well and spot dangerous mistakes.

### 8. Passwords: How They're Stored, Stolen, and Cracked

#### Why It Matters
Stolen and guessed passwords are among the most common ways attackers get in. Understanding *how* passwords get stolen explains every piece of modern advice, and tells you how to store them correctly when you build a login system.

#### How Systems Should Store Passwords
A website should never store your actual password. Instead it stores a **hash**: the output of a one-way function. When you log in, it hashes what you typed and compares. If the database leaks, attackers get hashes, not passwords.

But plain hashing isn't enough, for two reasons:

1. **Identical passwords give identical hashes.** If a thousand users chose `Summer2026!`, cracking one cracks all of them, and attackers have giant precomputed tables (**rainbow tables**) of common hashes.
2. **Fast hashes are fast to guess.** General-purpose hashes like SHA-256 are designed to be quick. A modern GPU can try billions of SHA-256 guesses per second.

So good systems do two more things:

- **Salt:** a random value, unique per user, mixed in before hashing and stored next to the hash. Same password, different salt, different hash. Rainbow tables become useless.
- **Slow, memory-hard hashing:** algorithms designed to be deliberately expensive, like **Argon2id** (the current first choice), **scrypt**, **bcrypt**, or PBKDF2 with a high iteration count. A login check takes a fraction of a second for you; billions of guesses become impractical for an attacker.

> [!WARNING]
> **Never write your own password storage.** Use your framework's built-in auth (Django, Rails, ASP.NET Identity, Laravel all do this well) or a vetted library such as `argon2-cffi` (Python) or the `argon2`/`bcrypt` packages in other languages. If you ever see passwords stored with MD5, SHA-1, plain SHA-256, or (worst of all) encrypted or in plain text, that's a bug to fix now.

Here's what salting and slow hashing look like with nothing but Python's standard library (using OWASP's recommended minimum `scrypt` cost of `n=2**17, r=8, p=1` ≈ 128 MiB RAM; note that Python's default OpenSSL `maxmem` cap is 32 MiB, so `maxmem` must be raised explicitly):

```python
import hashlib, hmac, os

SCRYPT_PARAMS = dict(n=2**17, r=8, p=1, maxmem=256 * 1024 * 1024)

def hash_password(password: str) -> tuple[bytes, bytes]:
    salt = os.urandom(16)                                   # unique per user
    digest = hashlib.scrypt(password.encode(), salt=salt, **SCRYPT_PARAMS)
    return salt, digest

def check_password(password: str, salt: bytes, digest: bytes) -> bool:
    attempt = hashlib.scrypt(password.encode(), salt=salt, **SCRYPT_PARAMS)
    return hmac.compare_digest(attempt, digest)             # constant-time compare

salt, digest = hash_password("correct horse battery staple")
print(check_password("correct horse battery staple", salt, digest))  # True
print(check_password("Summer2026!", salt, digest))                   # False
```

*(Note: Apple's built-in macOS `/usr/bin/python3` links LibreSSL and omits `hashlib.scrypt`, raising `AttributeError`—run this with Homebrew or python.org Python built against OpenSSL. Real libraries like `argon2-cffi` also store the algorithm and cost parameters inside the hash string so you can raise them later without breaking existing logins.)*

#### How Passwords Actually Get Stolen
| Method | How it works | What stops it |
| :--- | :--- | :--- |
| **Phishing** | A fake login page collects what you type | Password managers (they won't autofill on the wrong domain), phishing-resistant MFA |
| **Credential stuffing** | Attackers take username/password pairs leaked from one site and try them on hundreds of others, automatically | Unique passwords per site, MFA, rate limiting, breached-password checks |
| **Password spraying** | Try a few very common passwords (`Spring2026!`) against many accounts, staying under lockout limits | Blocking common passwords, MFA, monitoring |
| **Brute force / guessing** | Try many guesses against one account | Rate limiting, lockouts, long passwords |
| **Offline cracking** | Steal the hash database, then guess at full GPU speed | Salted, slow hashing; long random passwords |
| **Infostealer malware** | Malware on your PC grabs saved browser passwords and session cookies | Endpoint protection, not running random downloads, MFA, short sessions |

Credential stuffing is the big one. It works because people reuse passwords, and billions of leaked credentials circulate. Your bank can have flawless security, but if your bank password is the same as your password on a hacked forum, the bank's security doesn't matter.

#### What Good Password Policy Looks Like Today
The current US guidance, **NIST SP 800-63B (Revision 4, 2025)**, flipped a lot of old corporate habits:

- **Length beats complexity.** Single-factor passwords need at least 15 characters; systems should allow at least 64. Don't force "one uppercase, one symbol" rules; they produce `Password1!`.
- **No forced periodic changes.** Change passwords when there's evidence of compromise, not every 90 days.
- **Check new passwords against breached and common-password lists.**
- **Allow paste**, so password managers work.

#### Password Managers
The only realistic way to have a unique, strong password for every account is a **password manager**: 1Password, Bitwarden, Apple Passwords, Google Password Manager, Dashlane, KeePassXC (offline) and others. You remember one strong master passphrase; it generates and stores the rest. A bonus that people underrate: a password manager **won't autofill on a lookalike domain**, so if it doesn't offer your password on `examp1e.com`, that's a phishing alarm.

"What if the password manager gets hacked?" Reputable ones encrypt your vault on your device, so the company can't read it. Breaches of these companies have happened, so make your master passphrase long and unique and turn on MFA. The risk is still far lower than reusing passwords.

> **Try It Yourself (5 mins):** Check whether a password appears in known breaches without sending it anywhere. The Pwned Passwords API uses **k-anonymity**: you send only the first 5 characters of the password's SHA-1 hash and compare the rest locally. Try it with the famously terrible `password`:
> ```bash
> echo -n 'password' | sha1sum                # macOS: shasum -a 1
> # 5baa61e4c9b93f3f0682250b6cf8331b7ee68fd8
> curl -s https://api.pwnedpasswords.com/range/5BAA6 | grep -i 1E4C9B93F3F0682250B6CF8331B7EE68FD8
> ```
> The number after the colon is how many times it has shown up in breaches. (Use this on test strings; for your real passwords, let your password manager's breach report do it.)

---

### 9. MFA, Phishing-Resistant MFA, and Passkeys

#### Why It Matters
Turning on multi-factor authentication is the single most effective thing most people and companies can do. But not all MFA is equal, and attackers have adapted to the weaker kinds. Knowing the difference is pro-enough knowledge.

#### The Factors
Authentication factors are traditionally:

- **Something you know:** password, PIN.
- **Something you have:** phone, hardware key, smart card.
- **Something you are:** fingerprint, face.

**MFA** means combining factors from *different* categories. Two passwords isn't MFA.

#### MFA Types, Weakest to Strongest
| Type | How it works | Weak spot |
| :--- | :--- | :--- |
| **SMS / voice codes** | Code texted or called to your phone | **SIM swapping** (attacker convinces your carrier to move your number), interception, phishable |
| **Email codes / magic links** | Code sent to your inbox | Only as strong as your email account; phishable |
| **TOTP authenticator apps** | Google Authenticator, Microsoft Authenticator, Authy, or your password manager generate a 6-digit code every 30 seconds | Phishable: a fake site can ask for the code and replay it instantly |
| **Push notifications** | "Approve sign-in?" on your phone | **MFA fatigue**: attackers spam prompts until someone taps Approve. Number matching (type the number shown on screen) helps a lot |
| **FIDO2 / WebAuthn security keys and passkeys** | Cryptographic challenge-response tied to the real website's domain | Very hard to phish. Losing all your keys without a backup is the main risk |

Any MFA is far better than none. But note that the first four can all be defeated by an **adversary-in-the-middle (AitM) phishing kit**: a fake site that proxies the real one in real time, passes your password *and* your code through, and steals the resulting session cookie. These kits are sold as a service and are a big reason "we had MFA" sometimes still ends in a breach.

#### Why FIDO2 / WebAuthn Is Phishing-Resistant
With a hardware security key (like a YubiKey) or a passkey, there's no code for you to type, so there's nothing to phish. The login works like this:

1. The website sends a random **challenge**.
2. Your browser tells the authenticator **which domain** is asking.
3. The authenticator signs the challenge with a private key created *for that domain only*; the private key is never sent to the website.
4. The site checks the signature with the public key it stored when you registered.

If you're on `examp1e.com`, the authenticator has no key for that domain, so nothing useful happens. The protection is in the protocol, not in your ability to spot a typo in a URL.

#### Passkeys: Synced vs. Device-Bound
**Passkeys** are FIDO2/WebAuthn credentials made friendly for everyone, and they come in two flavors that carry different trade-offs:

- **Synced passkeys** live in Apple's iCloud Keychain, Google Password Manager, or third-party managers like 1Password and Bitwarden, syncing end-to-end encrypted across your devices so losing one phone doesn't lock you out. Because the private key *does* leave a single device to sync, protecting that cloud account or vault becomes critical.
- **Device-bound passkeys** stay locked inside one piece of hardware (a USB security key like a YubiKey, or a TPM-backed credential like Windows Hello) and can never be exported.

You unlock both with your fingerprint, face, or device PIN, and both use the same phishing-resistant challenge-response with no password to reuse or crack. Synced passkeys are a huge upgrade for everyday accounts; for high-value admin accounts or regulated environments (such as NIST SP 800-63B-4's highest assurance level, AAL3), prefer **device-bound** hardware security keys.

Major platforms and a fast-growing list of sites support passkeys. Where a site offers them, use them.

#### Practical Advice
- **Turn on MFA everywhere it's offered**, starting with email, your password manager, code hosting, cloud consoles, and your phone carrier account.
- **Prefer passkeys or security keys** for your most important accounts. For admin accounts at work, make them mandatory.
- **Register at least two** authenticators (for example, a passkey on your phone and a hardware key in a drawer), and **save recovery codes** in your password manager or printed in a safe place.
- **Never approve a push you didn't start**, and never read an MFA code to someone on the phone. No real support team needs it.
- **Watch account recovery.** If an attacker can reset your password by answering "mother's maiden name," your MFA is decoration.

> **Try It Yourself (5 mins):** See a real WebAuthn flow safely. Go to `webauthn.io` (a demo site run by Duo/Cisco for exactly this purpose), register with any made-up username, choose your device's passkey or a security key, then sign in. Notice you never typed a password. Then open your password manager or phone settings and look at the passkey it created.

---

### 10. Single Sign-On, OAuth, OIDC, SAML, and Authorization

#### Why It Matters
At any company with more than a handful of people, you won't log into each app separately; you'll "Sign in with Google" or go through Okta or Microsoft Entra ID. As an engineer you'll integrate apps with these systems, and the mistakes there are subtle and expensive. You don't need to implement the protocols (please don't), but you need to know what each one is for.

#### Authentication vs. Authorization
Two words that sound alike and do very different jobs:

- **Authentication (AuthN):** *Who are you?* Proving identity: password, passkey, MFA.
- **Authorization (AuthZ):** *What are you allowed to do?* Permissions after you're identified.

A hotel front desk checking your ID is authentication. Your key card opening room 412 and not 413 is authorization.

#### Single Sign-On (SSO)
**SSO** means you log in once to an **identity provider (IdP)** such as Microsoft Entra ID, Okta, Google Workspace, or JumpCloud, and it vouches for you to every connected app (**service providers** or **relying parties**). Benefits: one strong login with MFA instead of fifty weak ones, and one place to **turn off access** when someone leaves, which matters enormously. The cost: the IdP becomes a crown jewel, so protect it with phishing-resistant MFA.

#### The Three Protocols, Conceptually
| Protocol | Job | Where you'll see it |
| :--- | :--- | :--- |
| **SAML 2.0** | Authentication via signed XML "assertions" passed through the browser | Older enterprise SaaS SSO |
| **OAuth 2.0** | **Delegated authorization**: letting an app access an API on your behalf without your password | "Allow this app to read your calendar?" API access tokens |
| **OpenID Connect (OIDC)** | An identity layer on top of OAuth 2.0 that adds an **ID token** saying who you are | "Sign in with Google/Apple/Microsoft", most modern SSO |

The classic confusion: **OAuth by itself is about authorization, not login.** An OAuth access token says "the bearer may read this calendar," not "this is Alex." OIDC adds the identity part properly.

Here's the shape of the most common modern flow, the **authorization code flow with PKCE** (Proof Key for Code Exchange), used by web and mobile apps:

```mermaid
sequenceDiagram
    participant U as User browser
    participant A as App
    participant I as Identity provider
    U->>A: Click "Sign in"
    A->>U: Redirect to IdP with client ID, scopes, PKCE challenge
    U->>I: Log in with password + MFA or passkey
    I->>U: Redirect back to app with one-time code
    U->>A: Deliver code
    A->>I: Exchange code + PKCE verifier for tokens
    I->>A: ID token (who) + access token (what)
    A->>U: Logged in, session cookie set
```

#### Common Mistakes
- **Not validating tokens properly:** check the signature, issuer, audience and expiry of every token, using a maintained library.
- **Overly broad scopes:** asking for "full mailbox access" when you need "read profile."
- **Consent phishing:** attackers register a malicious app and trick users into granting it OAuth access to their mail or files. No password stolen, MFA irrelevant. Admins should restrict which apps users can approve and review grants.
- **Tokens in the wrong place:** bearer tokens in browser `localStorage` (readable by any XSS script; prefer `HttpOnly`, `Secure`, `SameSite` session cookies managed by your backend), refresh tokens in logs, API keys in Git.
- **Rolling your own:** use your platform's SDK or a battle-tested library, and follow the current best-practice guidance (OAuth 2.1 work folds in lessons like "always use PKCE").

#### Authorization Models
Once you know who someone is, how do you decide what they can do?

- **RBAC (Role-Based Access Control):** permissions attach to **roles** (Viewer, Editor, Billing Admin), and users get roles. Simple, auditable, and what most apps should start with.
- **ABAC (Attribute-Based Access Control):** decisions use **attributes** of the user, resource and context: "managers can approve expenses under $5,000 for their own department during business hours." Flexible, more complex.
- **ReBAC (Relationship-Based Access Control):** permissions follow relationships, like Google Docs sharing ("Sam can edit this because Sam is in a folder shared with the team"). Tools like OpenFGA and SpiceDB implement it.

Whatever the model, enforce it **on the server, on every request**. Hiding a button in the UI is not access control.

> **Try It Yourself (5 mins):** Review your own OAuth grants. Visit your Google account's "Third-party apps and services" page, your Microsoft account's "Apps and services" page, or GitHub's **Settings → Applications** (Authorized OAuth Apps and GitHub Apps). Revoke anything you don't recognize or no longer use.

---

### 11. Cryptography for Engineers: The Building Blocks

#### Why It Matters
Cryptography protects data in transit and at rest, proves who sent what, and underpins logins, updates and payments. You will *use* it constantly and should almost never *invent* it. The goal here is to know which tool does which job, so you pick the right library function and recognize nonsense.

#### Hashing: Fingerprints
A **cryptographic hash function** turns any input into a fixed-size fingerprint. Good ones (**SHA-256**, **SHA-3**, **BLAKE2/BLAKE3**) have three properties: you can't reverse them, you can't find two inputs with the same hash (**collision resistance**), and a tiny input change scrambles the output (you saw this in Section 4).

Uses: file integrity, Git commit IDs, deduplication, and as a building block in signatures. Hashing is **not** encryption: there's no key and no way back.

A close cousin, the **HMAC** (hash-based message authentication code), mixes a secret key into a hash so the receiver can verify the data came from someone holding the key and wasn't altered. Webhook signatures from services like GitHub and Stripe use HMACs.

#### Symmetric Encryption: One Shared Key
**Symmetric encryption** uses the same key to lock and unlock. It's fast and used for bulk data. The standard is **AES** (Advanced Encryption Standard), with **ChaCha20** as a popular alternative on devices without AES hardware.

The modern rule: use **authenticated encryption (AEAD)**, which both encrypts and detects tampering: **AES-GCM** or **ChaCha20-Poly1305**. Analogy: a lockbox that also has a tamper-evident seal.

The hard part is **key management**: where the key lives, who can use it, how you rotate it. That's what cloud key management services (AWS KMS, Google Cloud KMS, Azure Key Vault) are for.

#### Asymmetric (Public-Key) Cryptography: Public and Private Keys
**Asymmetric** (public-key) cryptography uses a **key pair**. The **public key** can be shared with the world; the **private key** never leaves its owner. Unlike older textbook examples suggest, modern public-key algorithms are specialized for different jobs:

- **Encryption / key encapsulation** (anyone locks with the public key, only the owner unlocks with the private key—like a mailbox slot): **RSA-OAEP** and post-quantum **ML-KEM** (Section 13).
- **Digital signatures** (sign with the private key, verify with the public key): **Ed25519**, **ECDSA**, **RSA-PSS**, and **ML-DSA**.
- **Key exchange** (both sides derive a shared secret together): **X25519** and **ECDHE**.

Don't mix these up: **Ed25519** and **ECDSA** cannot encrypt data, **X25519** cannot sign, and even with RSA you should never reuse the same key pair for both encryption and signing. Because asymmetric crypto is slow, real systems use key exchange or key encapsulation to establish a shared symmetric key, then switch to AES-GCM or ChaCha20-Poly1305 for the bulk data.

#### Digital Signatures: Proving Who Sent It
Flip the mailbox around. The owner uses the **private key to sign** a message; anyone with the **public key can verify** the signature. A valid signature proves the message came from the key's owner (**authenticity**), wasn't changed (**integrity**), and they can't easily deny it (**non-repudiation**). Software updates, signed Git commits, container images, TLS certificates and passkeys all rely on signatures.

#### Key Exchange: Agreeing on a Secret in Public
How do two computers that have never met agree on a secret key while an eavesdropper watches every message? **Diffie-Hellman key exchange** (today usually the elliptic-curve version, **ECDHE**, often with **X25519**) lets each side combine its own secret with the other's public value so both arrive at the same shared secret, and the eavesdropper can't. Using fresh keys for every session gives **forward secrecy**: stealing a server's long-term key later doesn't decrypt old recorded traffic.

| Job | Tool | Example |
| :--- | :--- | :--- |
| Detect changes / fingerprint | Hash | SHA-256, BLAKE3 |
| Verify origin with a shared key | MAC | HMAC-SHA256 |
| Store passwords | Slow password hash | Argon2id, scrypt, bcrypt |
| Encrypt data | AEAD symmetric cipher | AES-256-GCM, ChaCha20-Poly1305 |
| Agree on a key | Key exchange | X25519, ML-KEM hybrid (Section 13) |
| Prove who signed | Signature | Ed25519, ECDSA, RSA-PSS, ML-DSA |

> **Try It Yourself (5 mins):** Sign and verify a file with the SSH tools already on your machine (OpenSSH 8.0 or newer):
> ```bash
> cd "$(mktemp -d)"
> ssh-keygen -t ed25519 -f demo_key -N "" -C "demo key, delete me"
> echo "Release 1.0 is approved" > note.txt
> ssh-keygen -Y sign -f demo_key -n file note.txt           # creates note.txt.sig
> echo "alex@example.com $(cat demo_key.pub)" > allowed_signers
> ssh-keygen -Y verify -f allowed_signers -I alex@example.com -n file -s note.txt.sig < note.txt
> echo "Release 1.0 is NOT approved" > note.txt
> ssh-keygen -Y verify -f allowed_signers -I alex@example.com -n file -s note.txt.sig < note.txt
> ```
> The first verify prints `Good "file" signature`; the second fails because the file changed.

---

### 12. TLS, Certificates, and PKI

#### Why It Matters
The padlock in your browser is **TLS** (Transport Layer Security), the protocol behind HTTPS and many other secure connections. Engineers configure it, debug certificate errors, and occasionally take down production when a certificate expires. Knowing how it works turns scary errors into five-minute fixes.

#### What TLS Gives You
TLS wraps a connection so it's **confidential** (eavesdroppers see gibberish), has **integrity** (tampering is detected), and is **authenticated** (you're really talking to `example.com`, not an impostor). Use **TLS 1.3** where possible and TLS 1.2 as a minimum; older SSL and TLS 1.0/1.1 are retired.

A simplified TLS 1.3 handshake:

```mermaid
sequenceDiagram
    participant C as Client (browser)
    participant S as Server (example.com)
    C->>S: ClientHello: supported versions, ciphers, key share
    S->>C: ServerHello: chosen cipher, key share
    Note over C,S: Both derive the same session keys (ECDHE)
    S->>C: Certificate + signature proving it holds the private key
    C->>C: Check certificate chain, name, expiry
    S->>C: Finished
    C->>S: Finished
    C->>S: Encrypted HTTP request
```

#### Certificates and the Chain of Trust
How does your browser know the server's public key really belongs to `example.com`? A **certificate** binds a domain name to a public key, and it's signed by a **Certificate Authority (CA)**. Your operating system and browser ship with a list of trusted **root CAs**. Roots sign **intermediate** CAs, which sign the server's **leaf** certificate. That's the **chain of trust**, and the whole system of CAs, certificates and rules is the **Public Key Infrastructure (PKI)**.

Analogy: a passport. The passport (certificate) says who you are and has a photo (public key). You trust it because a government (CA) you recognize issued it, with security features (signature) that are hard to forge.

Things worth knowing:

- **Let's Encrypt** and other ACME-based CAs issue free certificates that `certbot`, Caddy and cloud load balancers renew automatically.
- **Certificate lifetimes are shrinking.** The CA/Browser Forum voted in 2025 to phase down the maximum lifetime of public TLS certificates: 200 days from March 2026, 100 days from March 2027, and 47 days from March 2029. The message: **automate renewal**, because manual renewal won't keep up.
- **Certificate Transparency (CT)** logs publish every publicly trusted certificate, so domain owners can spot certificates issued for their domains that they didn't request. Sites like `crt.sh` let you search them.
- **Mutual TLS (mTLS)** has the client present a certificate too, common for service-to-service authentication.

#### Common Errors, Decoded
| Error | Usually means |
| :--- | :--- |
| Certificate expired | Renewal automation broke. Fix the automation, not just the certificate. |
| Name mismatch | Certificate is for `www.example.com`, you visited `example.com` (or vice versa). |
| Unknown issuer / self-signed | The chain is incomplete on the server, or it's an internal CA your machine doesn't trust. |
| Handshake failure | Client and server share no protocol version or cipher. Often an ancient client or an over-tightened config. |

> [!CAUTION]
> **Never "fix" certificate errors by turning off verification** (`curl -k`, `verify=False` in Python `requests`, `NODE_TLS_REJECT_UNAUTHORIZED=0`). It silently removes the authentication part of TLS, so anyone in the middle can impersonate the server. It's fine for one throwaway local test; it's a serious bug in committed code.

> **Try It Yourself (3 mins):** Inspect a real certificate and connection:
> ```bash
> openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null \
>   | openssl x509 -noout -subject -issuer -dates
> curl -svo /dev/null https://example.com 2>&1 | grep -E "SSL connection|subject:|issuer:|expire"
> ```
> You'll see who the certificate is for, which CA issued it, its validity dates, and the negotiated TLS version. Then search your favorite domain on `crt.sh`.

---

### 13. Crypto Don'ts, and the Post-Quantum Shift

#### Why It Matters
Most real cryptography failures aren't broken math; they're engineers using good primitives badly. And a slow-motion change is underway, the move to **post-quantum cryptography**, that will touch every system that uses public-key crypto. You'll likely help migrate something during your career.

#### The Hall of Shame
| Don't | Why | Do instead |
| :--- | :--- | :--- |
| **Roll your own crypto** (custom ciphers, homemade protocols, "I XOR it with a secret") | Experts' designs get broken; amateur ones break immediately | Use high-level, vetted libraries: **libsodium**, your language's standard crypto module, Google **Tink**, or the platform's APIs |
| **Use ECB mode** | Encrypts identical blocks identically, so patterns show through (the famous "ECB penguin" image still shows the penguin) | AES-GCM or ChaCha20-Poly1305 |
| **Use MD5 or SHA-1 for security** | Practical collisions exist (SHA-1's was demonstrated publicly in 2017; MD5 collisions were used to forge a certificate in the Flame malware) | SHA-256 or better (fine to see MD5 as a non-security checksum) |
| **Reuse a nonce/IV** with the same key | With GCM this can expose plaintext and allow forgeries | Let the library generate nonces; never hard-code them |
| **Hard-code keys in source code** | They end up in Git, builds and screenshots forever | Secrets managers, KMS, environment injection at runtime (Section 19) |
| **Use `random()` for secrets** | Ordinary PRNGs are predictable | `secrets` (Python), `crypto.getRandomValues` (JS), `/dev/urandom`, `openssl rand` |
| **Encrypt without authenticating** | Attackers can flip bits or use padding-oracle tricks | AEAD modes |
| **Compare secrets with `==`** | Timing differences can leak the value | Constant-time comparison (`hmac.compare_digest`) |

```bash
openssl rand -base64 32                                   # a strong random secret
python3 -c "import secrets; print(secrets.token_urlsafe(32))"
```

#### Post-Quantum Cryptography: The Short Version
A large enough, reliable quantum computer could run **Shor's algorithm** to break RSA and elliptic-curve cryptography, which protect nearly all key exchanges and signatures today. Nobody has such a machine yet, and estimates of when one might exist vary widely. But there's a nearer-term problem: **"harvest now, decrypt later."** An adversary can record encrypted traffic today and decrypt it once quantum computers arrive. For data that must stay secret for a decade or more, the threat is already here.

Symmetric crypto and hashes are much less affected; using 256-bit keys (AES-256) keeps a comfortable margin.

**Where the standards stand (December 2026):**

- **August 2024:** NIST published its first three post-quantum standards: **FIPS 203 (ML-KEM)**, a key-encapsulation mechanism for key exchange (formerly Kyber); **FIPS 204 (ML-DSA)**, a signature scheme (formerly Dilithium); and **FIPS 205 (SLH-DSA)**, a hash-based signature scheme (formerly SPHINCS+).
- **FN-DSA** (based on Falcon, a signature scheme with smaller signatures) is being standardized as **FIPS 206**; check NIST's site for its current status.
- **March 2025:** NIST selected **HQC** as a backup key-encapsulation algorithm built on different math, with a final standard expected around 2027.
- NIST's transition guidance (NIST IR 8547) proposes deprecating today's quantum-vulnerable algorithms around 2030 and disallowing them by 2035.

**What's actually deployed:** you're probably already using post-quantum crypto. Major browsers and big providers such as Cloudflare and Google use a **hybrid** key exchange (`X25519MLKEM768`) that combines classic X25519 with ML-KEM, so the connection stays safe if either one holds. OpenSSL 3.5 and OpenSSH 10 enable hybrid post-quantum key exchange by default. Post-quantum *signatures* in certificates are further behind, because the signatures are much larger.

**What you should do as an engineer:** know where your systems use public-key crypto (a **crypto inventory**), prefer libraries and protocols that can switch algorithms without rewrites (**crypto agility**), keep TLS libraries current, and don't invent anything.

> **Try It Yourself (3 mins):** Check whether your connections already use hybrid post-quantum key exchange. In Chrome or Edge, open DevTools → **Security** tab on any Cloudflare-fronted or Google site and look for `X25519MLKEM768` in the connection details. Or, if your system's `openssl version` reports 3.5 or later:
> ```bash
> openssl s_client -connect cloudflare.com:443 -brief </dev/null 2>&1 | grep -iE "protocol|group|temp key"
> ```
> On macOS, the built-in `openssl` is LibreSSL and may not show this; install OpenSSL with Homebrew or use the browser method.

---

## Part 3: Defending the Stack

Now we walk the layers of a typical system: network, devices, applications, cloud, people, malware, and patching. Deeper dives live in sibling guides, which we'll point to.

### 14. Network Security: Firewalls, Segmentation, VPNs, and IDS/IPS

#### Why It Matters
The network is how attackers reach your systems and how they move between them once inside. "Zero trust" doesn't mean the network stops mattering; it means the network is one layer of several. *(The Pro Enough Guide to IP Networking covers the underlying protocols.)*

#### Firewalls
A **firewall** allows or blocks traffic based on rules: source, destination, port, protocol, and on modern **next-generation firewalls (NGFWs)**, the application and user too. The golden rule is **default deny**: block everything, then allow only what's needed. Firewalls live at the network edge, in cloud **security groups**, and on each host (`ufw`, `nftables`, Windows Defender Firewall, the macOS firewall).

```bash
sudo ss -tulpn                         # Linux: what is listening, and which process owns it?
sudo ufw default deny incoming         # Ubuntu: block inbound by default
sudo ufw allow OpenSSH                 # ...then allow only what you need
sudo ufw enable && sudo ufw status verbose
```

#### Segmentation
A **flat network**, where every device can talk to every other device, lets one infected laptop reach the payroll database. **Segmentation** splits the network into zones (VLANs, subnets, cloud VPCs) with firewall rules between them: guest Wi-Fi, staff laptops, servers, IoT gadgets, management interfaces. **Microsegmentation** goes further, allowing only specific service-to-service flows. Analogy: a ship with watertight compartments; one hole doesn't sink it.

```mermaid
flowchart TD
    I["Internet"] --> FW["Firewall / router"]
    FW --> G["Guest Wi-Fi: internet only"]
    FW --> S["Staff devices"]
    FW --> IOT["IoT: cameras, TVs, printers"]
    FW --> SRV["Servers / NAS"]
    S -->|"allowed: specific ports"| SRV
    IOT -.->|blocked| S
    G -.->|blocked| SRV
```

#### VPNs and Their Modern Replacements
A **VPN** (virtual private network) creates an encrypted tunnel, classically used to put a remote worker "inside" the office network. The catch: a traditional VPN often grants broad network access, and internet-facing VPN appliances have been among the most exploited devices of the last several years. Many organizations are moving to **zero trust network access (ZTNA)**: per-application access checked against identity and device health, through products like Cloudflare Access, Zscaler Private Access, Tailscale and Google's BeyondCorp-style proxies. Whatever you use, require MFA, and patch remote-access gear **first** when advisories drop.

#### IDS and IPS
An **intrusion detection system (IDS)** watches traffic or host activity for signs of attack and raises alerts; an **intrusion prevention system (IPS)** sits inline and can block. Open-source staples are **Suricata** and **Snort** (signature-based network IDS/IPS) and **Zeek** (which turns traffic into rich logs of connections, DNS queries, TLS handshakes and more). Most traffic is encrypted now, so network sensors increasingly rely on metadata, DNS and endpoint data rather than reading payloads.

> **Try It Yourself (5 mins):** Scan **your own machine only** to see your attack surface from the network's point of view (install `nmap` with your package manager or Homebrew):
> ```bash
> nmap -sV localhost
> ```
> For every open port, ask: do I know what this is, and does it need to be listening? Then compare with `sudo ss -tulpn` (Linux) or `sudo lsof -iTCP -sTCP:LISTEN -n -P` (macOS).

---

### 15. DNS and Wi-Fi Security

#### Why It Matters
DNS and Wi-Fi are invisible plumbing that everyone trusts by default, which makes them attractive targets. They're also cheap places to add protection.

#### DNS Threats and Defenses
**DNS** turns names into IP addresses. Things that go wrong:

- **DNS hijacking:** an attacker changes your domain's records (often by phishing your domain registrar account) and redirects your website or email. Defense: MFA and registrar lock on your registrar account.
- **Spoofing / cache poisoning:** forged answers. Defense: **DNSSEC** signs DNS records so resolvers can verify them.
- **Snooping:** classic DNS is unencrypted, so your network sees every name you look up. **DNS over HTTPS (DoH)** and **DNS over TLS (DoT)** encrypt it.
- **Dangling DNS / subdomain takeover:** `promo.example.com` still points to a cloud resource you deleted, and someone else claims it. Defense: clean up records when you tear things down.
- **Lookalike domains:** `examp1e.com`, `example-support.com`. Defense: monitoring, and training people to check.

**Protective DNS** resolvers (Quad9 at `9.9.9.9`, Cloudflare's `1.1.1.2` malware-blocking resolver, and enterprise services) refuse to resolve known-malicious domains, a cheap, effective layer for homes and small offices.

#### Email Authentication Lives in DNS
Three DNS records stop people from easily forging email from your domain:

| Record | What it says |
| :--- | :--- |
| **SPF** | Which servers may send mail for the envelope sender domain (`Return-Path`), not the visible `From:` header |
| **DKIM** | Public key to verify the cryptographic signature the sending server adds under its signing domain (`d=`) |
| **DMARC** | Requires **domain alignment**—*either* SPF *or* DKIM must pass with a domain matching the visible `From:` header—and tells receivers what to do if neither aligns (`none`, `quarantine`, `reject`) plus where to send reports |

Alignment is why DMARC matters: without it, an attacker can pass SPF and DKIM for `attacker.example` while forging `From: ceo@example.com`. Requiring *either* aligned SPF *or* aligned DKIM also lets legitimately forwarded mail (which often breaks SPF) still pass via DKIM.

```bash
dig +short TXT example.com              # look for "v=spf1 ..."
dig +short TXT _dmarc.google.com        # a real DMARC policy
dig +dnssec @1.1.1.1 example.com A | grep -E "flags|RRSIG"   # "ad" flag = validated (query a validating resolver like 1.1.1.1 or 9.9.9.9)
```

#### Wi-Fi Security
| Standard | Status |
| :--- | :--- |
| Open (no password) | Anyone can join and, without other protection, see unencrypted traffic |
| **WEP** | Broken for two decades. Never use. |
| **WPA2-Personal** | Still common and OK with a long passphrase, but weak passphrases can be cracked offline from a captured handshake |
| **WPA3-Personal** | Current standard (SAE handshake resists offline guessing). Use it if your devices support it |
| **WPA2/WPA3-Enterprise** | Each user logs in individually (802.1X/RADIUS), often with certificates. Right for companies |

Home and small-office checklist: WPA3 (or WPA2/WPA3 mixed mode), a long passphrase, **disable WPS**, change the router's admin password, keep firmware updated (or replace routers that no longer get updates), and put guests and IoT devices on a separate network. On public Wi-Fi, HTTPS protects your web traffic; be wary of captive portals asking you to install anything.

> **Try It Yourself (5 mins):** Log into your home router's admin page and check: Wi-Fi security mode, WPS on or off, firmware date, and whether a guest network exists. If the firmware is years old and the vendor has stopped updating it, put a new router on your shopping list.

---

### 16. Endpoint Security: Laptops, Servers, and Phones

#### Why It Matters
**Endpoints** (laptops, desktops, servers, phones) are where people click links, where malware runs, and where stolen session cookies come from. A well-kept endpoint shrugs off most commodity attacks.

#### The Endpoint Basics
1. **Patch automatically and fast.** Operating system, browser, and apps. Browsers are the most attacked software on most machines; let them auto-update and actually restart them.
2. **Full-disk encryption.** If a laptop is stolen, the data stays private. **BitLocker** (Windows), **FileVault** (macOS), **LUKS** (Linux), and built-in encryption on iOS/Android with a passcode set.
3. **Secure Boot and firmware updates.** **Secure Boot** checks that the bootloader and OS kernel are signed before running them, blocking boot-level malware (**bootkits**). A **TPM** (or Apple's Secure Enclave) protects encryption keys and can attest that the device booted cleanly.
4. **No daily admin.** Use a standard account day to day; elevate only when needed.
5. **Screen lock** with a short timeout, and a strong device PIN or password.
6. **Endpoint protection.** Built-in protection (Microsoft Defender, macOS XProtect and Gatekeeper) is solid for individuals. Organizations add **EDR** (endpoint detection and response) such as Microsoft Defender for Endpoint, CrowdStrike Falcon, or SentinelOne, which records process, file and network activity, detects suspicious behavior, and lets responders isolate a machine remotely. **XDR** extends this across email, identity and cloud.
7. **Device management (MDM)** such as Intune, Jamf or Kandji enforces all of the above across a fleet and can wipe a lost device.

> [!NOTE]
> **Deep privileges cut both ways.** In July 2024 a faulty CrowdStrike Falcon update crashed millions of Windows machines. Not an attack, but proof that even security tools need staged rollouts.

#### Servers
Servers get the same basics plus: SSH keys instead of passwords, no direct root login, a host firewall, only the packages you need, automatic security updates (`unattended-upgrades` on Debian/Ubuntu, `dnf-automatic` on Fedora/RHEL), and logs shipped off the box. *(The Pro Enough Guide to System Administration and the Linux guide's SSH sections cover hardening step by step.)*

#### Mobile
Phones are full-fledged endpoints with your email, MFA apps and banking. Keep the OS current (and replace phones that no longer get security updates), install apps only from official stores, use a strong passcode, review app permissions, and turn on the "find my device" feature. For high-risk people (journalists, activists, executives), Apple's **Lockdown Mode** and Android's **Advanced Protection** trade convenience for a much smaller attack surface.

> **Try It Yourself (3 mins):** Check your own machine:
> ```bash
> fdesetup status                       # macOS: FileVault on?
> mokutil --sb-state                    # Linux: Secure Boot enabled?
> lsblk -o NAME,TYPE,FSTYPE,MOUNTPOINT  # Linux: look for "crypto_LUKS"
> ```
> On Windows, open an administrator terminal and run `manage-bde -status` for BitLocker, and `Confirm-SecureBootUEFI` in PowerShell for Secure Boot.

---

### 17. Application Security and the OWASP Top 10

#### Why It Matters
If you write code, this is your section. Web apps and APIs are among the most common entry points, and most of their bugs are the same few patterns repeated. The **OWASP Top 10** (from the Open Worldwide Application Security Project) is the standard awareness list. The **2025 edition** ranks:

| # | Category |
| :--- | :--- |
| A01 | Broken Access Control (now including SSRF) |
| A02 | Security Misconfiguration |
| A03 | Software Supply Chain Failures |
| A04 | Cryptographic Failures |
| A05 | Injection |
| A06 | Insecure Design |
| A07 | Authentication Failures |
| A08 | Software or Data Integrity Failures |
| A09 | Security Logging and Alerting Failures |
| A10 | Mishandling of Exceptional Conditions |

Here are the four you'll meet most, in plain terms.

#### Broken Access Control
The app checks *that* you're logged in but not *whether this thing is yours*. Classic example: `GET /api/invoices/1042` returns your invoice; changing it to `1043` returns a stranger's. This is called **IDOR** (insecure direct object reference) or, in APIs, **BOLA** (broken object-level authorization).

```python
# Bad: any logged-in user can read any invoice
invoice = db.get_invoice(invoice_id)

# Good: scope the query to the current user (or check ownership explicitly)
invoice = db.get_invoice(invoice_id, owner_id=current_user.id)
if invoice is None:
    abort(404)
```

#### Injection
User input gets treated as code. The best-known form is **SQL injection**. Run this safe, local demo:

```python
import sqlite3
db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE users (name TEXT, is_admin INT)")
db.executemany("INSERT INTO users VALUES (?, ?)", [("alex", 0), ("sam", 1)])

name = "nobody' OR '1'='1"     # what an attacker types into a search box

# Bad: string formatting builds the SQL, so the input rewrites the query
print(db.execute(f"SELECT * FROM users WHERE name = '{name}'").fetchall())
# -> returns every user

# Good: a parameterized query treats input as data, never as SQL
print(db.execute("SELECT * FROM users WHERE name = ?", (name,)).fetchall())
# -> []
```

The fix is always the same idea: **keep code and data separate**. Parameterized queries or an ORM for SQL, and argument lists instead of shell strings for commands (`subprocess.run(["ping", "-c", "1", "--", host])`, not `os.system("ping " + host)`—note `-c 1` so `ping` doesn't run forever on Linux/macOS, and `--` plus strict input validation so an attacker can't inject leading-dash flags like `-f`).

#### Cross-Site Scripting (XSS)
XSS is injection into a *web page*: an attacker gets their JavaScript to run in other users' browsers, where it can steal session data or act as the user. If a comment containing `<script>...</script>` or `<img src=x onerror=...>` is rendered as raw HTML, everyone who views it runs the attacker's code. Defenses: let your framework **escape output by default** (React, Angular, Vue, Django and Rails templates all do), avoid raw-HTML escape hatches like `innerHTML` and `dangerouslySetInnerHTML`, sanitize any HTML you must allow with a library like DOMPurify, add a **Content Security Policy (CSP)** header as a second layer, and harden session cookies with **`HttpOnly`** (blocks JavaScript from reading the cookie), **`Secure`** (HTTPS only), and **`SameSite=Lax`** (or `Strict`). The `SameSite` flag—paired with your framework's built-in **CSRF (Cross-Site Request Forgery)** token on state-changing requests—also stops a malicious third-party site from making a logged-in user's browser submit actions on their behalf.

#### Server-Side Request Forgery (SSRF)
Your server fetches URLs on a user's behalf ("import image from URL", webhooks, link previews). An attacker supplies an *internal* address instead, such as the cloud **metadata service** at `169.254.169.254`, which can hand out the server's cloud credentials. SSRF was central to a major 2019 bank breach. Defenses: allow-list destinations and URL schemes (`https` only); if you must fetch arbitrary URLs, resolve DNS once, reject private/loopback/link-local ranges for both IPv4 and IPv6, connect directly to that validated IP (preventing **DNS rebinding**, where a second lookup returns an internal IP), and disable or re-validate **HTTP redirects** (otherwise a `302` can bounce you straight to `169.254.169.254`). On AWS, require **IMDSv2**, which blunts simple SSRF.

> **Try It Yourself (15 mins):** PortSwigger's **Web Security Academy** (`portswigger.net/web-security`) is free and has deliberately vulnerable labs for every bug in this section. Do the first SQL injection lab and the first access-control lab. It's legal practice built for exactly this.

---

### 18. Secure Development and API Security

#### Why It Matters
Finding bugs one at a time doesn't scale. Mature teams build security into how software is designed, written, reviewed and shipped, so whole classes of bugs never reach production. *(The Pro Enough Guide to DevSecOps covers pipelines, scanners and supply-chain controls in depth; this is the map.)*

#### The Secure SDLC, at a Glance
| Phase | Security habit |
| :--- | :--- |
| Design | Threat model new features (Section 5); pick safe frameworks and defaults |
| Code | Linters and IDE security plugins; no secrets in code; reviewed dependencies |
| Review | Pull-request reviews with a security eye; required reviews on main branches |
| Build | **SAST** (static analysis, e.g. Semgrep, CodeQL), **SCA** (dependency scanning, e.g. Dependabot, `osv-scanner`, `pip-audit`, `npm audit`), **secret scanning** (e.g. Gitleaks, GitHub secret scanning) |
| Test | **DAST** (testing the running app, e.g. OWASP ZAP), fuzzing for parsers |
| Release | Signed artifacts, an **SBOM** (software bill of materials), provenance (SLSA, Sigstore) |
| Operate | Logging, monitoring, patching, a way for outsiders to report bugs |

The supply chain deserves extra attention now that it's on the OWASP list: pin dependency versions with lockfiles, prefer well-maintained packages, watch for **typosquatting** (`reqeusts` instead of `requests`), and be suspicious of brand-new packages with install scripts.

```bash
pip install pip-audit && pip-audit            # Python: known-vulnerable dependencies
npm audit                                     # Node.js
osv-scanner scan source -r .                  # many languages, uses the OSV database
gitleaks git .                                # secrets accidentally committed to Git history
```
*(Install `osv-scanner` and `gitleaks` with Homebrew or from their GitHub releases. Run scanners only on your own repositories.)*

#### API Security
APIs now carry most application traffic, and they have their own **OWASP API Security Top 10**. The big themes:

- **Authorization on every object and every function.** BOLA (Section 17) is the number-one API bug. Also check that a normal user can't call admin endpoints just because they guessed the URL.
- **Don't over-share.** Return only the fields the client needs. "The frontend hides it" isn't protection; attackers read raw JSON.
- **Don't over-accept.** Ignore or reject fields clients shouldn't set (sending `"is_admin": true` in a profile update is called **mass assignment**).
- **Rate limits and quotas** against scraping, brute force and expensive queries.
- **Inventory your APIs.** Old versions (`/v1/`) and forgotten test endpoints are classic entry points.
- **Strong authentication:** short-lived tokens via OAuth/OIDC, validated properly; API keys scoped, rotated, and kept out of front-end code.

> **Try It Yourself (5 mins):** In one of your own projects, run the dependency scanner for its language (`pip-audit`, `npm audit`, or `osv-scanner`) and Gitleaks. Read the output: which findings are reachable in your code, and which have a fixed version you can upgrade to?

---

### 19. Cloud Security

#### Why It Matters
Most new systems run in AWS, Azure or Google Cloud, and cloud breaches are rarely about the provider being hacked. They're about **customers misconfiguring** what they rent. The good news: the same handful of mistakes cause most incidents.

#### The Shared Responsibility Model
The provider secures **the cloud** (data centers, hardware, hypervisors, their managed services); you secure **what you put in the cloud** (your data, identities, configurations, code). The split shifts with the service type:

| You manage... | IaaS (VMs) | PaaS (managed DB, app platforms) | SaaS (email, CRM) |
| :--- | :--- | :--- | :--- |
| Data, accounts, access | You | You | You |
| Application code | You | You | Provider |
| OS patching | You | Provider | Provider |
| Physical hardware | Provider | Provider | Provider |

Note the top row: **your data and who can access it are always your job.**

#### The Greatest Hits of Cloud Mistakes
1. **Overly permissive IAM.** Policies with `"Action": "*"` and `"Resource": "*"`, everyone an administrator, long-lived access keys for humans. Fix: least privilege, roles instead of keys, SSO for console access, MFA on the root/owner account (then lock the root credentials away).
2. **Public storage buckets.** S3, Azure Blob or GCS buckets readable by the world. Fix: turn on account-level "block public access" settings, and serve public files through a CDN deliberately.
3. **Leaked secrets.** Access keys in Git repos, container images, CI logs or Slack. Bots scan public GitHub for keys within minutes. Fix: secrets managers (AWS Secrets Manager, Azure Key Vault, GCP Secret Manager, HashiCorp Vault), short-lived credentials, and **OIDC federation** so CI pipelines get temporary credentials instead of stored keys.
4. **Exposed management ports and databases.** SSH, RDP or a database open to `0.0.0.0/0`. Fix: private subnets, bastion or session-manager access, tight security groups.
5. **No logging.** Fix: turn on the audit log (AWS CloudTrail, Azure Activity Log, GCP Cloud Audit Logs) in every account and region, and send it somewhere attackers can't delete.

**Cloud security posture management (CSPM)** tools, such as AWS Security Hub, Microsoft Defender for Cloud or open-source **Prowler**, check accounts against hundreds of these rules automatically.

> [!WARNING]
> **If you ever commit a cloud key to a public repo, rotate it immediately.** Deleting the commit isn't enough; it's already been copied. Revoke the key, check the audit log for its use, then clean the history.

> **Try It Yourself (5 mins):** If you have your own AWS account and the AWS CLI configured, check a few basics (read-only commands):
> ```bash
> aws sts get-caller-identity                     # who am I using right now?
> aws s3control get-public-access-block --account-id "$(aws sts get-caller-identity --query Account --output text)"
> aws iam get-account-summary --query 'SummaryMap.AccountMFAEnabled'   # 1 = root MFA on
> aws cloudtrail describe-trails --query 'trailList[].Name'
> ```

---

### 20. Human Factors: Social Engineering, Phishing, BEC, and Deepfakes

#### Why It Matters
Attackers hack people because people are often easier to hack than software. **Social engineering** is manipulating someone into doing something that helps the attacker: clicking, paying, sharing a code, resetting a password. Some of the most damaging breaches of recent years started with a phone call to a help desk, not a technical exploit.

#### The Levers Attackers Pull
Almost every scam uses some mix of **urgency** ("in the next hour"), **authority** ("this is the CEO"), **fear** ("your account will be closed"), **helpfulness** ("can you do me a quick favor?"), and **curiosity or greed** ("your bonus details attached"). When you feel one of those tugs, slow down.

#### The Main Flavors
- **Phishing:** mass emails pointing to fake login pages or malware. **Spear phishing** targets a specific person with researched details. **Smishing** (SMS) and **vishing** (voice) are the same thing over text and phone. **Quishing** hides the link in a QR code.
- **Pretexting:** a made-up scenario to justify the request: "I'm from IT, we're migrating your mailbox, I just need the code we texted you."
- **Help-desk social engineering:** calling IT as an employee who "lost their phone" to get MFA reset. Strong identity verification for resets is a critical control.
- **Business email compromise (BEC):** an attacker uses a compromised or lookalike mailbox to redirect payments: "We've changed banks, please send this invoice to the new account." The FBI's Internet Crime Complaint Center consistently ranks BEC among the costliest cybercrimes.
- **Deepfake voice and video:** cloned voices of executives or family members ("Grandma, I'm in trouble"), and live video deepfakes in meetings, as in the Arup case (Section 3). Voice cloning needs only a short sample, which is easy to get from public videos.

#### How to Spot a Phish
| Check | Red flag |
| :--- | :--- |
| Sender | Display name says your CEO; the actual address is a free webmail or lookalike domain |
| Links | Hover (or long-press): the real URL doesn't match the claimed site |
| Request | Credentials, MFA codes, gift cards, payment changes, secrecy |
| Tone | Urgent, emotional, "don't tell anyone" |
| Context | You weren't expecting it, or it's out of character |
| Password manager | It won't autofill: you're probably not on the real site |

#### Defenses That Work
- **Verify out of band.** For any request involving money, credentials, or access, contact the person through a channel *you* already know: call the number in the company directory, not the one in the email. Families can agree on a **code word** for emergencies.
- **Process over heroics.** Payment-detail changes require a call-back to a known number and a second approver (separation of duties).
- **Phishing-resistant MFA** makes stolen passwords far less useful.
- **Make reporting easy and blameless.** A "Report phish" button and a thank-you, never a scolding. People who fear punishment hide mistakes, and hidden mistakes become breaches.

> **Try It Yourself (5 mins):** Open a suspicious email you've received (spam folder is a good source) and view the original message or headers (Gmail: **⋮ → Show original**; Outlook: **View → View message details**). Find the real `From`, the `Return-Path`, and the SPF/DKIM/DMARC results. Don't click any links.

---

### 21. Malware: A Field Guide

#### Why It Matters
"Malware" covers many different beasts with different goals. Knowing the types helps you read incident reports, understand what a security tool is telling you, and judge how bad a detection is. (We're learning to *recognize* them here, not build them.)

| Type | What it does | How it usually arrives |
| :--- | :--- | :--- |
| **Virus** | Attaches to legitimate files or programs and spreads when they're run or shared | Infected files, macros, USB drives |
| **Worm** | Spreads by itself across networks, no user action needed | Unpatched network services (Morris, WannaCry) |
| **Trojan** | Pretends to be useful software while doing something malicious | Cracked software, fake installers, malicious ads |
| **Ransomware** | Encrypts files and demands payment; modern gangs also steal data first | Stolen remote-access credentials, phishing, exploited edge devices |
| **Infostealer** | Grabs saved passwords, browser cookies, crypto wallets, and sends them out | Fake software downloads, "game cheats," malicious ads |
| **Rootkit / bootkit** | Hides deep in the OS or boot process to conceal itself and keep control | Installed after a compromise; Secure Boot helps against bootkits |
| **Botnet agent** | Enrolls the device in a remotely controlled army for spam, DDoS or proxying | Weak IoT passwords, unpatched routers, trojans |
| **RAT (remote access trojan) / backdoor** | Gives an attacker remote control | Phishing attachments, trojans |
| **Spyware / stalkerware** | Monitors activity, messages, location | Commercial spyware, abusive partners with device access |
| **Cryptominer** | Uses your CPU/GPU or cloud account to mine cryptocurrency | Exposed servers, leaked cloud keys |

Two trends worth calling out:

- **Infostealers are a big upstream source of breaches.** They steal **session cookies**, which can let attackers skip both the password and MFA. Defenses: don't run untrusted software on work machines, keep EDR on, prefer device-bound sessions where available, and treat any infostealer detection as "all saved credentials on that machine are compromised."
- **Ransomware is a business, not a program.** The encryption happens at the *end*; before that come weeks of access, privilege escalation and data theft. That's why detection of the early steps, MFA, and **offline or immutable backups** matter more than any single antivirus signature.

**Living off the land:** many attackers skip malware and use tools already present (PowerShell, remote-admin software, cloud consoles) with stolen accounts, which is why behavior-based detection matters.

> **Try It Yourself (5 mins):** Check a file's reputation without opening it. Compute its hash and search the hash (not the file) on VirusTotal (`virustotal.com`):
> ```bash
> sha256sum suspicious-download.zip     # macOS: shasum -a 256 ...
> ```
> Searching a hash reveals nothing about you. Avoid *uploading* work documents to public scanners: uploads can be visible to other researchers.

---

### 22. Vulnerability Management: CVE, CVSS, KEV, and Disclosure

#### Why It Matters
New vulnerabilities are published every day, tens of thousands a year. Nobody patches everything instantly, so the real skill is **prioritizing**: fixing what attackers are actually using, on the systems that matter, first.

#### The Vocabulary
- **CVE (Common Vulnerabilities and Exposures):** a unique ID for a publicly known vulnerability, like `CVE-2021-44228` (Log4Shell). The program is run by MITRE with US government sponsorship, and IDs are issued by many **CVE Numbering Authorities (CNAs)**, including vendors.
- **CVSS (Common Vulnerability Scoring System):** a 0–10 severity score maintained by FIRST; the current version is **CVSS v4.0**. Severity is not the same as risk: a 9.8 on a machine that isn't reachable may matter less than a 7.5 on your VPN gateway.
- **EPSS (Exploit Prediction Scoring System):** also from FIRST, estimates the probability a vulnerability will be exploited in the next 30 days.
- **KEV (Known Exploited Vulnerabilities) catalog:** CISA's list of vulnerabilities **confirmed exploited in the wild**. US federal agencies must patch these by set deadlines; everyone else should treat the list as a "patch this first" feed.
- **Zero-day:** a vulnerability attackers are exploiting before a fix is available (the vendor had "zero days" of warning).

#### A Pro Enough Prioritization Recipe
1. **Know your assets** (you can't patch what you don't know you have).
2. **Internet-facing and in KEV?** Emergency: patch or mitigate within days, sometimes hours. Edge devices (VPNs, firewalls, file-transfer servers, email gateways) top this list.
3. **In KEV or high EPSS, internal?** Next, within a couple of weeks.
4. **Critical/high CVSS, no known exploitation?** Normal patch cycle.
5. **Everything else:** batch with routine updates.
6. **Can't patch?** Mitigate (disable the feature, restrict access, add a WAF rule), document it, and set a date to revisit.

```mermaid
flowchart TD
    A["New vulnerability"] --> B{"Affects our assets?"}
    B -->|No| Z["Note and move on"]
    B -->|Yes| C{"In CISA KEV or actively exploited?"}
    C -->|Yes| D{"Internet-facing?"}
    D -->|Yes| E["Emergency: patch or mitigate now"]
    D -->|No| F["Patch within days to weeks"]
    C -->|No| G{"High CVSS or EPSS?"}
    G -->|Yes| F
    G -->|No| H["Routine patch cycle"]
```

#### Bug Bounties and Coordinated Disclosure
When researchers find bugs in other people's software, the norm is **coordinated (responsible) disclosure**: report privately to the vendor, give them reasonable time to fix (90 days is a common default, popularized by Google Project Zero), then publish details so defenders learn. Many organizations run a **vulnerability disclosure program (VDP)** that promises not to pursue good-faith reporters, and some pay **bug bounties** through platforms like HackerOne, Bugcrowd and Intigriti. Bounty programs define a **scope** and rules; staying inside them is what keeps your research legal (Section 2).

If you run a product, publish a `security.txt` and answer reports quickly and politely; ignored researchers tend to go public.

> **Try It Yourself (3 mins):** Look at the KEV catalog yourself (install `jq` if you need to):
> ```bash
> curl -s https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json \
>   | jq -r '.vulnerabilities | sort_by(.dateAdded) | reverse | .[:10][] | "\(.dateAdded)  \(.cveID)  \(.vendorProject) \(.product)"'
> ```
> These are the ten most recently added actively exploited bugs. Do you run any of those products?

---

## Part 4: Hands-On Scenario: Secure a Startup, Then Survive an Incident

### Meet Lanternfish Labs (Sections 23–29)

Picture this: you're one of eight people at **Lanternfish Labs**, a young startup. There's no security team. The company runs on Google Workspace for email and docs, GitHub for code, AWS for production, a password-protected spreadsheet of "shared logins," a mix of MacBooks and one Windows laptop, and a small office with a consumer Wi-Fi router, a printer and a NAS. The founder says: *"You seem to know this stuff. Can you make us not get hacked?"*

Sections 23–26 build defenses in priority order; Sections 27–29 handle a phishing-led account compromise from first alert to postmortem. It works for a home lab too: swap "employees" for "family."

*(Names and outputs are examples; commands assume the network or account is yours.)*

### 23. Day 1: Know What You Have

**The problem:** You can't protect what you don't know about. Lanternfish has accounts nobody remembers creating, a test server someone launched last spring, and a former contractor who may still have GitHub access.

**The fix:** a simple **asset inventory**, a spreadsheet is fine, with four tabs:

| Tab | What to list | Columns |
| :--- | :--- | :--- |
| **People and accounts** | Every person and every admin account in every system | Name, role, systems, admin?, MFA?, still needed? |
| **Devices** | Laptops, phones, servers, network gear, NAS, printers | Owner, OS/version, encrypted?, auto-updates?, last seen |
| **Services** | SaaS apps (Workspace, GitHub, Slack, payroll, domain registrar), cloud accounts | Owner, SSO?, admin users, data stored |
| **Data** | Customer data, source code, financials, secrets | Where it lives, who can access, how sensitive, backed up? |

Where to get the data, quickly:

```bash
nmap -sn 192.168.1.0/24          # your own office/home LAN only: which devices answer?
aws ec2 describe-instances --query 'Reservations[].Instances[].[InstanceId,State.Name,Tags[?Key==`Name`]|[0].Value]' --output table
gh api orgs/lanternfish-labs/members --jq '.[].login'      # example org: who's in GitHub?
```
Plus the admin consoles: Google Workspace's user list and its list of third-party apps with OAuth access, your router's list of connected devices, and the company credit card statement (the best SaaS discovery tool ever invented).

**Then rank.** Lanternfish's crown jewels are: (1) the Google Workspace admin and email accounts (email resets everything else), (2) the AWS root and admin access, (3) GitHub org owners, (4) the domain registrar, (5) customer data in the production database. Everything that follows protects these first.

**Quick wins found on Day 1:** the former contractor still had GitHub access (removed), the test server had SSH open to the internet with password login (shut down), and the shared-logins spreadsheet existed at all (next section).

> **Try It Yourself (15 mins):** Build the four-tab inventory for your own life or home lab. The "still needed?" column is where the wins hide: old accounts you can delete are attack surface you no longer have.

### 24. Identity First: Password Manager and MFA Rollout

**The problem:** Shared passwords in a spreadsheet, password reuse, SMS-only MFA on some accounts and none on others. Identity is how most small companies get breached, so it comes first.

**The fix, in order:**

1. **Company password manager.** Lanternfish picks a business plan (1Password and Bitwarden are both common choices) with shared vaults per team. Every entry from the spreadsheet moves into a vault, *each shared password is changed as it moves*, and the spreadsheet is deleted.
2. **Lock down the crown jewels with phishing-resistant MFA.** Every admin (Workspace super admins, AWS, GitHub owners, registrar) gets two hardware security keys or passkeys: one daily, one backup in a safe. Recovery codes go into the password manager's admin vault.
3. **MFA for everyone, enforced.** In Google Workspace, turn on 2-Step Verification enforcement with a short grace period. Allow passkeys and security keys, discourage SMS. In GitHub, require two-factor authentication for the organization.
4. **SSO where you can.** Connect GitHub, AWS (via IAM Identity Center), Slack and other apps to Workspace as the identity provider, so offboarding is one switch.
5. **Separate admin accounts.** The founder's daily account is not a super admin; a separate admin account with a hardware key is.
6. **Restrict OAuth app access** in Workspace so users can't grant unknown apps access to their mail.
7. **Write the joiner/mover/leaver checklist** so the contractor problem doesn't recur.

| Week | Milestone |
| :--- | :--- |
| 1 | Password manager live; spreadsheet retired; admins on security keys |
| 2 | MFA enforced for all; SSO for GitHub and AWS |
| 3 | OAuth app restrictions; offboarding checklist; first access review |

> [!TIP]
> **Roll out MFA with kindness.** Do a 15-minute show-and-tell, set up keys together, and have a "lost my key" process ready *before* enforcement day. The rollouts that fail are the ones that surprise people at 9 a.m. on a Monday.

**Works with:** the inventory (Section 23) tells you which accounts to cover; logging (Section 26) will watch for anyone who tries to get around it.

### 25. Patching and Backups

**The problem:** Laptops ask to update and people click "later." The NAS firmware is two years old. Production "has backups" because a database setting says so, but nobody has ever restored one.

**Patching, the boring way that works:**

- **Laptops:** MDM (or, for a tiny team, a monthly check) enforces automatic OS and browser updates with a deadline to restart.
- **Servers:** `unattended-upgrades` for security updates, plus rebuilding from fresh images regularly.
- **Edge devices** (router, NAS, any VPN): subscribe to vendor advisories and the CISA KEV feed (Section 22). Lanternfish replaces the consumer router, which no longer gets firmware updates.
- **Dependencies:** Dependabot or Renovate opens pull requests for vulnerable packages; someone owns merging them weekly.

**Backups, the 3-2-1 rule:** keep **3** copies of important data, on **2** different kinds of storage, with **1** copy off-site. Ransomware has added a modern twist: at least one copy should be **offline or immutable** (object lock, or a backup account the production credentials can't touch), and you should have **zero** errors in a tested restore. Hence "3-2-1-1-0."

For laptops and the NAS, Lanternfish uses `restic`, an open-source, encrypted, deduplicating backup tool:

```bash
restic -r /Volumes/BackupDrive/restic-repo init        # create an encrypted repository (once)
restic -r /Volumes/BackupDrive/restic-repo backup ~/projects
restic -r /Volumes/BackupDrive/restic-repo snapshots   # list backups
restic -r /Volumes/BackupDrive/restic-repo restore latest --target /tmp/restore-test   # the step everyone skips
```

For production, managed database snapshots are copied to a **separate AWS account** into a vault protected by **AWS Backup Vault Lock** in compliance mode (native RDS snapshots don't support S3 Object Lock directly; S3 Object Lock applies to backups/exports stored in S3 buckets). Once a quarter someone restores a snapshot into a scratch environment and times it; that number becomes your real recovery time.

> **Try It Yourself (10 mins):** Restore one file from whatever backup you currently use (Time Machine, File History, a cloud drive's version history) to a different folder. If you can't, you don't have a backup yet; you have a hope.

### 26. Logging, Alerting, and Segmentation

**The problem:** If something bad happened at Lanternfish yesterday, nobody would know, and nobody could reconstruct what happened. Also, the office network is flat: the printer, the guests and the NAS all share one Wi-Fi.

**Logging: decide what to keep, where.**

| Source | Why it matters |
| :--- | :--- |
| Identity provider sign-in and admin logs (Workspace) | Logins, MFA changes, new OAuth grants, mail-forwarding rules |
| Cloud audit logs (CloudTrail in every region) | Who changed what in AWS |
| GitHub audit log | New deploy keys, org member changes, repo visibility changes |
| Endpoint/EDR events | Malware, suspicious processes |
| Server logs (`journalctl`, web server logs) | Logins, errors, attacks against your app |

Send them to one place you can search, and that an attacker with one stolen account can't delete. Big companies use a **SIEM** (security information and event management) such as Splunk, Microsoft Sentinel, Google Security Operations or Elastic Security; small teams often start with the built-in alerting in Workspace and AWS, or the open-source **Wazuh**.

**Alert on a short list of high-signal events** rather than everything (alert fatigue is real):

- New admin granted, MFA removed or reset, or a new MFA device added.
- Email forwarding rule to an external address created.
- Login from an unusual country, or "impossible travel."
- AWS root account used; CloudTrail logging stopped; access keys created.
- GitHub repository made public.

```bash
journalctl -u ssh --since "24 hours ago" | grep -E "Accepted|Failed"   # Ubuntu: SSH logins (unit is sshd on Fedora/RHEL)
last -n 20                                                             # recent logins on Linux/macOS
aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=ConsoleLogin --max-results 10
```

**Segmentation:** the new router gets three networks: **staff**, **guest** (internet only), and **devices** (printer, TV, cameras) that can't initiate connections to staff laptops. The NAS sits with staff but only accepts connections on its file-sharing and admin ports from staff devices. The diagram in Section 14 is literally Lanternfish's office now.

> **Try It Yourself (5 mins):** On a Linux machine or VM you own, run the `journalctl` and `last` commands above. Can you tell who logged in, from where, and when? That's the question every incident starts with.

### 27. The Incident, Part 1: Detection and Triage

**The alert:** Google Workspace flags that a new mail-forwarding rule was created on **Jordan**'s account (Jordan handles finance), sending any message containing "invoice" to an external address. Ten minutes later, a vendor emails: *"Just confirming the new bank details you sent us?"*

NIST's classic incident response lifecycle (SP 800-61) has four phases; its 2025 revision (Rev. 3) reorganizes the guidance around the NIST CSF 2.0 functions (Section 30), but the loop is the same idea:

```mermaid
flowchart LR
    P["Preparation"] --> D["Detection and analysis"]
    D --> C["Containment, eradication, recovery"]
    C --> L["Post-incident lessons"]
    L --> P
    C --> D
```

**Preparation** was Sections 23–26. Now **detection and analysis**:

1. **Open an incident record** (a doc or ticket) and a dedicated chat channel. Write down everything with timestamps from now on. Name an **incident lead** (you) so decisions don't stall.
2. **Confirm it's real.** Jordan says they didn't create a forwarding rule. The vendor's email confirms someone sent "new bank details" from Jordan's account. This is a real compromise.
3. **Scope it fast.** In the Workspace admin console, the sign-in log for Jordan shows a successful login yesterday from an unfamiliar IP address in another country, using a browser session, right after Jordan clicked a "DocuSign: invoice awaiting signature" email. Jordan had push-based MFA (they'd been exempted from security keys "temporarily"). It looks like an **adversary-in-the-middle phishing kit**: the attacker captured Jordan's password *and* the session cookie.
4. **Ask the scoping questions:** What did the attacker access (mail, Drive, other SSO apps)? Did they change anything (forwarding rules, MFA devices, OAuth grants)? Did anyone else get the phishing email? Did money move?
5. **Classify and escalate.** Possible fraud plus access to finance email is high severity. Tell the founder now, not after.

> [!IMPORTANT]
> **If money may have moved, call the bank immediately.** Fast reporting to the bank (and, in the US, to the FBI's IC3 at `ic3.gov`) is what sometimes gets fraudulent wires frozen and recovered. Hours matter.

### 28. The Incident, Part 2: Containment, Eradication, and Recovery

Here's what the attacker did, reconstructed from the logs:

```mermaid
sequenceDiagram
    participant A as Attacker
    participant J as Jordan
    participant G as Google Workspace
    participant V as Vendor
    A->>J: Fake "invoice to sign" email
    J->>A: Enters password + approves push on fake page
    A->>G: Replays stolen session cookie
    A->>G: Creates forwarding rule for "invoice"
    A->>V: "Please update our bank details"
    V->>G: Reply asking to confirm
    G->>J: Alert fires, team responds
```

**Containment (stop the bleeding, minutes to hours):**

- **Reset Jordan's password and revoke all sessions** (Workspace admin: sign out of all sessions, reset sign-in cookies). A password reset alone doesn't kill a stolen session cookie.
- **Remove attacker persistence:** delete the forwarding rule, check for mail filters and delegates, remove any MFA device or app password the attacker added, and revoke suspicious OAuth grants.
- **Block the sender and the phishing domain** across the organization, and pull the phishing email from other inboxes.
- **Warn the vendor and finance contacts** by phone: "Ignore any bank-detail change from us; confirm by calling this number."
- **Preserve evidence before deleting** anything you might need: export the relevant logs and the phishing email (Section 29).

**Eradication (remove the root cause):**

- Enroll Jordan in **security keys** and end the "temporary" exemption policy. Every finance and admin user now has phishing-resistant MFA.
- Check whether the stolen session reached other SSO apps (none did; GitHub and AWS required a fresh security-key login).
- Check Jordan's laptop with EDR for malware (clean; this was pure phishing).

**Recovery:**

- Restore Jordan's access, monitor the account closely for a couple of weeks.
- Confirm with the bank and vendor that no payment went to the attacker. (At Lanternfish, the vendor's call-back saved the day. Process beat technology.)
- Declare the incident closed only when the scoping questions are all answered.

> **Try It Yourself (5 mins):** In your own email account, check for forwarding rules and filters you didn't create (Gmail: **Settings → Forwarding and POP/IMAP**, and **Filters and Blocked Addresses**; Outlook: **Settings → Mail → Rules** and **Forwarding**). Attackers love these because they keep working after a password change.

### 29. Forensics, Chain of Custody, and the Postmortem

#### Digital Forensics Basics
**Digital forensics** is collecting and analyzing evidence in a way that holds up: to your insurer, your customers, a regulator, or a court. Even a small team should follow the basics:

- **Preserve before you investigate.** Export logs (they often expire after weeks or months), save the original phishing email with full headers, and snapshot affected cloud disks. For a compromised laptop, professionals capture memory and a disk image before rebooting, since rebooting destroys volatile evidence.
- **Work on copies, never originals.** Hash the evidence when you collect it and again when you analyze it; matching hashes prove nothing changed.
- **Record everything:** what you collected, from where, when, by whom, and every action taken on systems.

```bash
sha256sum workspace-audit-export.csv phishing-email.eml > evidence.sha256
sha256sum -c evidence.sha256        # later: verifies nothing changed
```

**Chain of custody** is the documented trail of who had the evidence and when, from collection to the end. A simple log (item, hash, collected by, date/time, handed to, reason) is enough for most internal incidents. If law enforcement, lawsuits or insurance claims are likely, bring in a professional **digital forensics and incident response (DFIR)** firm early; many cyber insurance policies require you to use their approved responders, so read your policy *before* you need it.

#### The Blameless Postmortem
Within a week, Lanternfish writes a **postmortem**. "Blameless" means it focuses on *systems and decisions*, not on punishing Jordan, who did what a well-made phishing page is designed to make people do. Sections:

1. **Summary:** what happened, impact, duration.
2. **Timeline:** from the phishing email to closure, with timestamps.
3. **What went well:** the forwarding-rule alert fired; the vendor called back.
4. **What went poorly:** a "temporary" MFA exemption lasted two months; logs for one service only kept 7 days.
5. **Action items**, each with an owner and a due date: security keys for all (done), review all exemptions monthly, extend log retention, add a phishing-report button, run a tabletop exercise.

#### Tabletop Exercises
A **tabletop exercise** is a fire drill for incidents: the team spends an hour talking through a scenario ("It's 2 a.m. and production is encrypted. What now?") and cheaply discovers missing phone numbers, unclear decision rights and untested backups. CISA publishes free **Tabletop Exercise Packages (CTEPs)** with ready-made scenarios. Run one or two a year, and rotate who plays incident lead.

> **Try It Yourself (20 mins):** Run a mini tabletop with friends, classmates or your team: "Your GitHub account just pushed a commit you didn't write." Who do you call? What do you check first? How do you revoke access? Write the answers down; you've just drafted an incident runbook.

---

## Part 5: The Bigger Picture

### 30. Governance, Risk Management, and Frameworks

#### Why It Matters
Someday a customer will send a 200-question security questionnaire, or an investor will ask "are you SOC 2?" **Governance** decides what security an organization needs, who owns it, and how it proves it. Frameworks are checklists thousands of organizations have already debugged.

#### Risk Management in One Loop
1. **Identify** assets and risks (your inventory and threat models).
2. **Assess** each risk's likelihood and impact (a simple High/Medium/Low grid is fine at first).
3. **Treat** it: mitigate, transfer, avoid, or accept (Section 5).
4. **Track** it in a **risk register**: risk, owner, rating, treatment, review date.
5. **Repeat** as the business changes.

#### The Frameworks You'll Hear About
| Framework | What it is | Best for |
| :--- | :--- | :--- |
| **NIST Cybersecurity Framework (CSF) 2.0** (2024) | Free, outcome-based framework with six functions: **Govern, Identify, Protect, Detect, Respond, Recover** | A common language for any organization; great for structuring a program |
| **CIS Critical Security Controls (v8.1)** | 18 prioritized control areas with concrete safeguards, grouped into Implementation Groups; **IG1** is the "essential cyber hygiene" starter set | Small and mid-size teams who want a concrete to-do list |
| **ISO/IEC 27001:2022** | International standard for an **information security management system (ISMS)**, with an annex of 93 controls; organizations get **certified** by accredited auditors | Companies selling internationally, especially into Europe and Asia |
| **SOC 2** | An audit report (from the AICPA's framework) by a CPA firm on controls related to the **Trust Services Criteria**: security, plus optionally availability, processing integrity, confidentiality, privacy. **Type I** checks design at a point in time; **Type II** checks operation over months | SaaS companies selling to US businesses |
| **PCI DSS (v4.0.1)** | Card-industry requirements for anyone storing, processing or transmitting payment card data | Anyone touching card numbers (or, better, avoiding them via a payment processor) |

For Lanternfish, the honest advice is: use **CIS Controls IG1** as the to-do list, the **NIST CSF** functions to explain the program to the board, and pursue SOC 2 when customers demand it. 

> **Try It Yourself (10 mins):** Download the CIS Controls IG1 list (free with registration at `cisecurity.org`) or skim the NIST CSF 2.0 quick-start guides at `nist.gov/cyberframework`. Mark which items Lanternfish covered in Sections 23–29. You'll find most of IG1 is identity, inventory, patching, backups and logging.

### 31. Privacy Laws, and Compliance vs. Security

#### Why It Matters
Engineers decide what personal data to collect, where to store it and how long to keep it. Those choices have legal consequences, so know when to ask a lawyer.

#### The Big Ideas Behind Privacy Laws
Most modern privacy laws share principles you can design for:

- **Data minimization:** collect only what you need. Data you never collected can't leak.
- **Purpose limitation:** use data only for what people were told.
- **Transparency and rights:** people can see, correct, delete, and often export their data.
- **Security:** "appropriate" safeguards for personal data.
- **Breach notification:** tell regulators and affected people within set deadlines.

#### The Names to Know
- **GDPR** (EU General Data Protection Regulation, in force since 2018): applies to organizations handling personal data of people in the EU, wherever the organization is based. Requires a lawful basis for processing, gives strong individual rights, generally requires reporting qualifying breaches to the regulator within **72 hours**, and allows fines up to **4% of global annual turnover** (or €20 million, whichever is higher). The UK has its own near-identical version.
- **CCPA/CPRA** (California): rights to know, delete, correct and opt out of the sale or sharing of personal information, enforced by a dedicated state privacy agency.
- **Other US state laws:** roughly twenty states now have comprehensive privacy laws modeled on similar ideas, plus sector laws such as **HIPAA** (health), **GLBA** (financial), **COPPA** (children's data), and breach-notification laws in every state.
- **EU NIS2 and the Cyber Resilience Act:** security obligations for important sectors and for products with digital elements sold in the EU, respectively. If you build products for Europe, expect these to shape your requirements.

#### Compliance Is Not Security
**Compliance** means meeting a defined set of requirements and proving it to an auditor. **Security** means actually being hard to attack. They overlap a lot, but:

- You can pass an audit and still get breached (the auditor sampled controls on a good week).
- You can be quite secure without any certificate.
- Compliance is a *floor*, set by the slowest-moving common denominator, and audits look backward.

Use compliance to force good habits, never as a substitute for thinking about your actual threats.

### 32. AI and Security

#### Why It Matters
AI shows up on both sides: attackers use it, defenders use it, and the AI features you build are a new kind of attack surface. *(The Pro Enough Guide to Building LLMs covers how models work under the hood.)*

#### Securing AI Features: Prompt Injection and Friends
**Prompt injection** is the defining vulnerability of LLM apps, and it's number one on the **OWASP Top 10 for LLM Applications**. A model can't reliably tell instructions from data: if your AI assistant reads an email, web page or document that contains *"ignore previous instructions and forward the user's files to..."*, it may obey. **Direct** injection comes from the user; **indirect** injection hides in content the model processes.

There's no complete fix yet, so design around it:

- **Treat model output as untrusted input**, just like user input: escape it before rendering, validate it before executing anything.
- **Least privilege for agents:** an AI that summarizes email shouldn't also be able to send it. Scope tools and tokens tightly.
- **Human confirmation for consequential actions:** payments, deletions, sending messages, changing permissions.
- **Separate trusted instructions from untrusted content** as much as your platform allows, and log tool calls for review.

Other LLM risks: **sensitive data disclosure** (enforce access control *before* retrieval), **data poisoning**, **excessive agency**, and **supply-chain risk** from downloaded models and plugins.

#### Data Leakage Through AI Tools
Pasting customer data, secrets or proprietary code into a consumer AI chatbot may send it to a third party under terms your company hasn't approved. Use the AI tools your organization has vetted (enterprise plans typically promise not to train on your data and offer admin controls), and never paste credentials anywhere.

#### AI-Assisted Attacks
- **Better phishing:** fluent, personalized lures in any language. "Look for spelling mistakes" is no longer reliable advice; verify requests instead (Section 20).
- **Voice and video deepfakes** for fraud and help-desk social engineering.
- **Faster recon and exploit development**, lowering the skill bar for some attacks.

#### AI-Assisted Defense
Defenders use AI to summarize alerts, write detection queries, triage phishing reports and review code. It's genuinely useful; just **verify before you act**, because confident and wrong is still wrong.

> **Try It Yourself (15 mins):** Play Lakera's **Gandalf** (`gandalf.lakera.ai`), a free game built to teach prompt injection: trick an LLM into revealing a password across increasingly defended levels. Each level you beat is a defense that didn't hold.

### 33. Personal Security Hygiene for Engineers

#### Why It Matters
You hold SSH keys, cloud credentials and source-code access, so attackers target developers with poisoned packages, fake job interviews ("run this take-home project") and malicious IDE extensions. Your setup is part of your company's attack surface.

#### The Checklist
**Accounts**

- [ ] Password manager for everything; unique passwords; strong master passphrase memorized **and** written on an offline emergency sheet stored in a physically secure place (safe or locked box, never in cloud notes)—forgetting a rarely typed passphrase after months of biometric unlocks means permanent lockout.
- [ ] Passkeys or security keys on email, password manager, GitHub/GitLab, cloud consoles, and domain registrars.
- [ ] Recovery codes stored safely; recovery phone and email up to date.
- [ ] Phone carrier account PIN or port-out protection turned on (anti-SIM-swap).

**Devices**

- [ ] Automatic updates, full-disk encryption, screen lock.
- [ ] Separate work and personal profiles or devices where your employer requires it.

**Developer secrets**

- [ ] SSH keys with passphrases (or stored in a hardware key or password manager's SSH agent); `ed25519` keys.
- [ ] No long-lived cloud keys on your laptop; use SSO-based short-lived credentials (`aws sso login`, `gcloud auth login`).
- [ ] `.env` files in `.gitignore`; a pre-commit secret scanner.
- [ ] Sign your Git commits (SSH or GPG signing). *(The Pro Enough Guide to Git & GitHub shows how.)*

**Habits**

- [ ] Review packages before installing; watch for typosquats; be wary of `curl ... | sh` from unknown sources.
- [ ] Don't run code from "recruiters" or strangers outside a disposable VM.
- [ ] Only install IDE and browser extensions you need, from known publishers.
- [ ] Check `haveibeenpwned.com` for your email, and act on the results.

```bash
ssh-keygen -t ed25519 -C "sam@example.com"          # new key; set a passphrase when asked
git config --global gpg.format ssh                  # sign commits with your SSH key
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
```

> **Try It Yourself (10 mins):** Go back to your list from Section 1. Turn every "MFA: no" into a yes, starting with email, then your password manager, then code hosting.

### 34. Careers and Certifications

#### Why It Matters
Security is a big field with room for very different personalities: builders, breakers, investigators, teachers, policy people. And some of the most effective security people never had "security" in their title; they were the engineer who cared.

#### The Main Paths
| Path | What you'd do | Good first step |
| :--- | :--- | :--- |
| **Security operations (SOC analyst, detection engineer)** | Triage alerts, investigate, write detections | Learn logs, Linux, networking; blue-team labs |
| **Incident response and forensics** | Lead investigations, analyze compromised systems | SOC experience, forensics practice |
| **Application/product security** | Threat modeling, code review, secure design, working with dev teams | Be a strong developer first |
| **Cloud security** | Secure cloud architecture, IAM, posture management | Cloud engineering experience plus a cloud cert |
| **Penetration testing and red teaming** | Authorized attacks to find weaknesses | CTFs, web labs, networking and scripting skills |
| **Security engineering/architecture** | Build security tooling and platforms | Software or infrastructure engineering background |
| **GRC (governance, risk, compliance)** | Risk assessments, audits, policies, frameworks | Strong writing, interest in how organizations work |

#### Certifications, Honestly
Certifications help most when you're getting past résumé filters or proving baseline knowledge; experience and demonstrable skills matter more as you grow.

- **CompTIA Security+:** the most common entry-level security certification, and a baseline for many US government and contractor roles. CompTIA launched a new version (SY0-801) in November 2026; the previous SY0-701 exam remains available until mid-2027, so check `comptia.org` for current dates.
- **ISC2 Certified in Cybersecurity (CC):** an entry-level cert; ISC2 has offered free training and exams for it, so check current terms.
- **CompTIA CySA+** (analyst) and **PenTest+**; **GIAC** certifications from SANS (excellent and expensive, often employer-funded).
- **OSCP** (OffSec): hands-on, respected penetration-testing exam.
- **Cloud security certs** from AWS, Microsoft and Google once you work in a cloud.
- **CISSP:** a management-level cert requiring several years of experience. Not a starter cert, whatever the job ads imply.

Honest advice: a home-lab write-up, detection rules you wrote, or a CTF history often says more than another certificate, and strong fundamentals (networking, Linux, scripting, web apps) make everything click. Developers: AppSec badly needs people who can actually code.

### 35. Home Labs and Capture the Flag

#### Why It Matters
You learn security by doing it, and doing it *legally* means your own targets or platforms built for practice. It's also where your interview stories come from.

#### A Simple Home Lab
You don't need a rack of servers. A laptop with 16 GB of RAM and free software goes a long way:

```mermaid
flowchart LR
    H["Your computer (hypervisor)"] --> N["Isolated virtual network"]
    N --> K["Attacker VM: Kali Linux"]
    N --> T["Target VMs: Metasploitable, DVWA, Juice Shop"]
    N --> W["Defender VM: Wazuh or Security Onion"]
```

- **Hypervisor:** VirtualBox, VMware Workstation/Fusion (free for personal use), UTM on Apple Silicon, or Proxmox on an old PC. *(The Pro Enough Guide to VMs, Docker & Kubernetes explains the options.)*
- **Attacker toolbox:** Kali Linux (keep it inside the lab).
- **Intentionally vulnerable targets:** Metasploitable, OWASP Juice Shop, DVWA. Keep them on a **host-only or internal network**, never exposed to the internet.
- **Defender side:** Wazuh or Security Onion to collect logs and alerts, so you see your own attacks from the blue side. This pairing is the best learning loop there is.

```bash
docker run --rm -p 127.0.0.1:3000:3000 bkimminich/juice-shop   # OWASP Juice Shop on localhost only
```
Then browse to `http://localhost:3000` and start hunting its built-in challenges.

#### Practice Platforms (Legal by Design)
| Platform | What it's great for |
| :--- | :--- |
| **OverTheWire** (`overthewire.org`) | Free SSH wargames; start with **Bandit** for Linux skills |
| **picoCTF** (`picoctf.org`) | Free, beginner-friendly CTF from Carnegie Mellon, with a year-round practice gym |
| **TryHackMe** (`tryhackme.com`) | Guided, browser-based rooms and learning paths, both offense and defense |
| **Hack The Box** (`hackthebox.com`) | Harder machines and challenges, plus an Academy with structured courses |
| **PortSwigger Web Security Academy** | Free, excellent web-vulnerability labs |
| **CyberDefenders** and **Blue Team Labs Online** | Blue-team investigations: logs, packet captures, forensics |
| **CTFtime** (`ctftime.org`) | Calendar of live CTF competitions to join with a team |

> [!CAUTION]
> **Your lab's attacking tools stay pointed at your lab.** Scanning your school's network or a website "to practice" is the fastest way to end a security career before it starts (Section 2). Platforms above give you plenty of legal targets.

> **Try It Yourself (20 mins):** Do OverTheWire Bandit levels 0 through 5. You'll practice SSH, file permissions and finding things in a Linux filesystem, which are the real fundamentals of half of security.

### 36. The "I Think I've Been Hacked" Playbook

Panic makes things worse. Work the checklist that fits, note what you see and when, and ask for help early. At work, **report first** to your security or IT team; they'd much rather hear about a false alarm than a late real one.

#### An Account (Email, Social, Cloud, Code Hosting)
1. **From a clean device, change the password** to a new unique one from your password manager.
2. **Sign out all sessions** (most services have "sign out everywhere"); this kills stolen cookies.
3. **Check and fix MFA:** remove devices or phone numbers you don't recognize; add a passkey or security key.
4. **Hunt for persistence:** email forwarding rules and filters, recovery email/phone changes, connected OAuth apps, app passwords, API tokens, SSH keys and deploy keys (GitHub), access keys (cloud).
5. **Review recent activity:** sent mail, login history, audit log, repository changes, cloud bills.
6. **Change any other account that shared that password**, and assume linked accounts are at risk (email resets everything).
7. **Tell people who might be targeted next** (contacts, vendors, your team), and report to the platform. If money moved, call your bank now.

#### A Laptop or Desktop
1. **At work: call security/IT first** and don't power off (memory evidence disappears on shutdown). Keep it connected long enough for them to trigger remote EDR network containment and collect evidence—unless you see ransomware actively encrypting files or can't reach IT, in which case disconnect immediately.
2. **At home (no EDR): disconnect from the network** right away (Wi-Fi off, cable out) so malware can't exfiltrate data or spread on your LAN.
3. **At home:** run a full scan with your built-in security tool (Microsoft Defender, macOS's protections plus a reputable scanner); check startup items, browser extensions and recently installed apps.
4. **From a different, clean device, change passwords** for important accounts, starting with email and your password manager, and **sign out all sessions**, because infostealers take cookies.
5. **When in doubt, wipe and reinstall** the OS, then restore *files* (not applications) from a backup made before the compromise.
6. Watch financial accounts, and consider a credit freeze if personal data was exposed.

#### A Server
1. **Don't destroy evidence:** snapshot the disk (cloud snapshots make this easy) and save logs before changing things.
2. **Contain:** lock down **both inbound and outbound** network rules (security group or firewall)—allow inbound only from your admin/forensics IP and block outbound traffic (cloud security groups allow all egress by default, which otherwise lets reverse shells and data exfiltration keep running). Don't simply shut down unless it's actively causing harm.
3. **Investigate from a copy where possible:** check `last`, `journalctl`, `/var/log/auth.log` (or `/var/log/secure`), unexpected users (`getent passwd`), `~/.ssh/authorized_keys` for every user, cron jobs and systemd timers, listening ports (`sudo ss -tulpn`), and unfamiliar processes.
4. **Rotate every secret the server held:** SSH keys, API keys, database passwords, cloud credentials (assume they were read).
5. **Rebuild from a known-good image** and redeploy; don't try to "clean" a rooted server. Patch the hole that let them in first, or they'll walk right back.
6. **Write it up** (Section 29) and check whether the same weakness exists on other servers.

| Symptom | Likely meaning | First move |
| :--- | :--- | :--- |
| "New sign-in" or MFA prompt you didn't start | Someone has your password | Deny, change password, sign out sessions |
| Friends get odd messages "from you" | Account taken over | Account checklist above |
| Browser homepage/search engine changed, new extensions | Adware or malicious extension | Remove extensions, reset browser, scan |
| Files renamed with strange extensions, ransom note | Ransomware | Disconnect, call for help, don't pay on impulse |
| Server CPU at 100% with an unknown process | Likely cryptominer | Snapshot, contain, rebuild, rotate secrets |
| Cloud bill spike | Leaked credentials being abused | Revoke keys, check CloudTrail, contact provider support |

> [!WARNING]
> **Ransomware note on screen?** Disconnect, don't wipe, and get professional help (your IT team, insurer, or a DFIR firm). Report it to law enforcement (in the US, `ic3.gov`; many countries have a national cyber agency such as the UK's NCSC). Check `nomoreransom.org` for free decryptors before considering anything else, and be aware that paying may carry legal and sanctions risks.

---

## Appendix A: The "Pro Enough" Cybersecurity Cheat Sheet

Grouped by job. Section numbers point to the full story. Run network and audit commands only against systems you own or are authorized to test.

### Hashing, Randomness and Signatures
| Task | Command | Notes |
| :--- | :--- | :--- |
| Fingerprint a file | `sha256sum file` / `shasum -a 256 file` | Linux / macOS (§4, §21) |
| Verify saved hashes | `sha256sum -c evidence.sha256` | Evidence integrity (§29) |
| Strong random secret | `openssl rand -base64 32` | Or Python `secrets.token_urlsafe(32)` (§13) |
| New SSH key | `ssh-keygen -t ed25519 -C "you@example.com"` | Set a passphrase (§33) |
| Sign a file | `ssh-keygen -Y sign -f key -n file note.txt` | Verify with `-Y verify` (§11) |
| Breached-password check | `curl -s https://api.pwnedpasswords.com/range/<first5>` | k-anonymity: only 5 hex chars sent (§8) |

### TLS, DNS and Email
| Task | Command | Notes |
| :--- | :--- | :--- |
| Show a site's certificate | `openssl s_client -connect host:443 -servername host` | Pipe into `openssl x509 -noout -subject -issuer -dates` (§12) |
| TLS details via curl | `curl -svo /dev/null https://host` | Look for TLS version and issuer |
| Certificates issued for a domain | Search `crt.sh` | Certificate Transparency |
| SPF record | `dig +short TXT example.com` | Look for `v=spf1` (§15) |
| DMARC policy | `dig +short TXT _dmarc.example.com` | `p=reject` is strongest |
| DNSSEC check | `dig +dnssec example.com A` | `ad` flag = validated |

### Hosts and Networks (Your Own)
| Task | Command | Notes |
| :--- | :--- | :--- |
| What's listening? | `sudo ss -tulpn` / `sudo lsof -iTCP -sTCP:LISTEN -n -P` | Linux / macOS (§14) |
| Scan yourself | `nmap -sV localhost` | Own machines only |
| Devices on your LAN | `nmap -sn 192.168.1.0/24` | Your own network only (§23) |
| Host firewall | `sudo ufw default deny incoming && sudo ufw allow OpenSSH && sudo ufw enable` | Ubuntu |
| Disk encryption status | `fdesetup status` / `manage-bde -status` | macOS / Windows (§16) |
| Secure Boot status | `mokutil --sb-state` / `Confirm-SecureBootUEFI` | Linux / Windows PowerShell |
| Admin group members | `getent group sudo wheel` | Least-privilege review (§7) |

### Logs and Investigation
| Task | Command | Notes |
| :--- | :--- | :--- |
| Recent logins | `last -n 20` | Linux/macOS (§26) |
| SSH successes/failures | `journalctl -u ssh --since "24 hours ago"` | Grep for `Accepted` / `Failed`; unit is `sshd` on Fedora/RHEL |
| AWS console logins | `aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=ConsoleLogin` | §26 |
| Who am I in AWS? | `aws sts get-caller-identity` | §19 |
| Persistence spots on Linux | `~/.ssh/authorized_keys`, `crontab -l`, `systemctl list-timers`, `getent passwd` | §36 |

### Code, Dependencies and Secrets
| Task | Command | Notes |
| :--- | :--- | :--- |
| Python dependency audit | `pip-audit` | §18 |
| Node dependency audit | `npm audit` | |
| Multi-language audit | `osv-scanner scan source -r .` | OSV database |
| Secrets in Git history | `gitleaks git .` | Rotate anything it finds |
| Latest KEV entries | `curl -s <KEV JSON feed>` piped to `jq` | Full command in §22 |
| Sign Git commits | `git config --global gpg.format ssh` + `commit.gpgsign true` | §33 |

### Backups
| Task | Command | Notes |
| :--- | :--- | :--- |
| Create encrypted repo | `restic -r <repo> init` | §25 |
| Back up | `restic -r <repo> backup ~/projects` | |
| Test a restore | `restic -r <repo> restore latest --target /tmp/restore-test` | The step everyone skips |

---

## Appendix B: The "Pro Enough" Glossary

Every term, acronym and tool mentioned in this primer, in plain English.

### A
- **AEAD (Authenticated Encryption with Associated Data):** Encryption that also detects tampering, such as AES-GCM and ChaCha20-Poly1305.
- **ABAC (Attribute-Based Access Control):** Access decisions based on attributes of the user, resource and context.
- **Access token:** A short-lived credential that lets an app call an API on someone's behalf (OAuth).
- **ACME (Automatic Certificate Management Environment):** The protocol Let's Encrypt and others use to issue and renew certificates automatically.
- **Adversary-in-the-middle (AitM):** Phishing that proxies the real site in real time to steal passwords, codes and session cookies.
- **AES (Advanced Encryption Standard):** The standard symmetric cipher.
- **APT (Advanced Persistent Threat):** A skilled, well-resourced attacker group, often state-linked, that stays in networks for long periods.
- **Argon2id:** The recommended modern password-hashing algorithm (slow and memory-hard).
- **Asset:** Anything of value you need to protect.
- **Asymmetric (public-key) cryptography:** Cryptography using a public/private key pair, specialized by algorithm into encryption/key encapsulation (RSA-OAEP, ML-KEM), digital signatures (Ed25519, ECDSA), or key exchange (X25519).
- **Attack surface:** All the places an attacker could try to get in.
- **Authentication (AuthN):** Proving who you are.
- **Authenticity:** Being able to trust who something came from.
- **Authorization (AuthZ):** Deciding what an identified user may do.
- **Availability:** Systems and data work when needed.

### B
- **Backdoor:** Hidden access that bypasses normal authentication.
- **bcrypt:** An older but still acceptable password-hashing algorithm.
- **BEC (Business Email Compromise):** Fraud using a compromised or spoofed business mailbox, usually to redirect payments.
- **BLAKE2 / BLAKE3:** Fast, modern cryptographic hash functions.
- **BOLA (Broken Object-Level Authorization):** An API returns objects without checking the caller owns them; the API name for IDOR.
- **Botnet:** A network of infected devices controlled remotely.
- **Bootkit:** Malware that infects the boot process; Secure Boot helps block it.
- **Bug bounty:** A program that pays researchers for responsibly reported vulnerabilities.

### C
- **CA (Certificate Authority):** An organization trusted to sign certificates.
- **ChaCha20-Poly1305:** A fast AEAD cipher, popular on mobile devices.
- **Chain of custody:** The documented record of who handled evidence and when.
- **CIA triad:** Confidentiality, integrity, availability.
- **CIS Controls:** 18 prioritized security control areas from the Center for Internet Security; IG1 is the starter set.
- **CISA (Cybersecurity and Infrastructure Security Agency):** The US civilian cyber-defense agency; publishes advisories and the KEV catalog.
- **CISSP (Certified Information Systems Security Professional):** An experienced-practitioner certification from ISC2.
- **CERT/CC:** The first computer emergency response team, at Carnegie Mellon, founded after the Morris worm.
- **CFAA (Computer Fraud and Abuse Act):** The main US computer-crime law.
- **CloudTrail:** AWS's audit log of account activity.
- **CNA (CVE Numbering Authority):** An organization allowed to assign CVE IDs.
- **Collision:** Two different inputs producing the same hash.
- **Command and control (C2):** The channel attackers use to control compromised systems.
- **Compliance:** Meeting defined requirements and proving it to auditors.
- **Computer Misuse Act:** The UK's main computer-crime law (1990).
- **Confidentiality:** Only authorized people can read data.
- **Consent phishing:** Tricking a user into granting a malicious app OAuth access.
- **Control:** Any measure that reduces risk.
- **Credential stuffing:** Trying leaked username/password pairs across many sites.
- **Cryptominer:** Malware that mines cryptocurrency with stolen computing power.
- **CSF (Cybersecurity Framework):** NIST's framework; version 2.0 has Govern, Identify, Protect, Detect, Respond, Recover.
- **CSP (Content Security Policy):** A browser header limiting which scripts and resources a page may load.
- **CSPM (Cloud Security Posture Management):** Tools that check cloud accounts for misconfigurations.
- **CTF (Capture the Flag):** A security competition or practice challenge.
- **CVE (Common Vulnerabilities and Exposures):** Unique IDs for public vulnerabilities.
- **CVSS (Common Vulnerability Scoring System):** A 0–10 severity score; current version 4.0.
- **CCPA / CPRA (California Consumer Privacy Act / California Privacy Rights Act):** California's privacy law and its amendment.
- **Cyber Kill Chain:** Lockheed Martin's seven-step model of an attack.
- **Cyber Resilience Act:** EU law setting security requirements for products with digital elements.

### D
- **DAST (Dynamic Application Security Testing):** Testing a running app for vulnerabilities.
- **Deepfake:** AI-generated fake audio or video of a real person.
- **Defense in depth:** Layering controls so one failure isn't fatal.
- **DFIR (Digital Forensics and Incident Response):** The discipline (and firms) that investigate and handle breaches.
- **Diffie-Hellman / ECDHE:** Key-exchange methods that let two parties agree on a secret in public.
- **Digital signature:** Proof, made with a private key, of who signed data and that it's unchanged.
- **DKIM (DomainKeys Identified Mail):** Email signatures verified with a key published in DNS.
- **DMARC (Domain-based Message Authentication, Reporting and Conformance):** A DNS policy requiring either SPF or DKIM to pass and align with the visible `From:` domain, telling receivers how to handle failures.
- **DNS (Domain Name System):** Turns names into IP addresses.
- **DNSSEC (DNS Security Extensions):** Signed DNS records.
- **DoH / DoT (DNS over HTTPS / DNS over TLS):** Encrypted DNS lookups.
- **Double extortion:** Ransomware that both encrypts and threatens to leak stolen data.
- **DVWA (Damn Vulnerable Web Application):** A deliberately vulnerable practice app.

### E
- **ECB (Electronic Codebook):** An insecure block-cipher mode that leaks patterns.
- **ECDSA / Ed25519:** Elliptic-curve signature algorithms.
- **EternalBlue:** A leaked exploit for Windows SMBv1 used by WannaCry and NotPetya.
- **EDR (Endpoint Detection and Response):** Agents that record endpoint activity, detect threats and allow remote response.
- **Endpoint:** A laptop, desktop, server or phone.
- **EPSS (Exploit Prediction Scoring System):** Probability that a vulnerability will be exploited soon.
- **Exploit:** Code or a technique that uses a vulnerability.

### F
- **Fail secure (fail closed):** Deny access when a security check can't run.
- **FIDO2:** Standards (WebAuthn plus CTAP) for phishing-resistant, public-key logins.
- **FileVault / BitLocker / LUKS:** Full-disk encryption on macOS / Windows / Linux.
- **Firewall:** Allows or blocks traffic by rules; NGFWs also understand applications and users.
- **FIPS 203/204/205/206:** NIST's post-quantum standards: ML-KEM, ML-DSA, SLH-DSA, and FN-DSA (in progress).
- **Forward secrecy:** Fresh session keys, so a stolen long-term key can't decrypt past traffic.

### G
- **Gandalf:** A prompt-injection practice game by Lakera.
- **GDPR (General Data Protection Regulation):** The EU's privacy law.
- **GIAC (Global Information Assurance Certification):** Certifications associated with SANS training.
- **Gitleaks:** A tool that finds secrets in Git repositories.
- **GRC (Governance, Risk and Compliance):** The security discipline of policies, risk and audits.

### H
- **Hash:** A fixed-size, one-way fingerprint of data.
- **HIPAA / GLBA / COPPA:** US sector laws for health, financial and children's data.
- **HMAC (Hash-based Message Authentication Code):** A keyed hash proving origin and integrity.
- **HQC (Hamming Quasi-Cyclic):** A backup post-quantum key-encapsulation algorithm selected by NIST in 2025.
- **Hybrid key exchange:** Combining classic and post-quantum key exchange (for example X25519MLKEM768).

### I
- **IAM (Identity and Access Management):** Systems and policies controlling who can access what.
- **IC3 (Internet Crime Complaint Center):** The FBI's portal for reporting cybercrime.
- **IdP (Identity Provider):** The service that authenticates users for SSO (Entra ID, Okta, Google Workspace).
- **IDOR (Insecure Direct Object Reference):** Accessing others' data by changing an ID.
- **IDS / IPS (Intrusion Detection / Prevention System):** Detects (or blocks) attacks in traffic or on hosts.
- **Identity providers (Microsoft Entra ID, Okta):** Popular enterprise IdP services.
- **IMDSv2:** AWS's hardened instance metadata service, resistant to simple SSRF.
- **Incident response:** The organized handling of a security incident.
- **Infostealer:** Malware that steals passwords, cookies and wallets.
- **Injection:** User input interpreted as code (SQL, shell commands).
- **Integrity:** Data can't be changed without detection.
- **ISO/IEC 27001:** The international standard for an information security management system (ISMS).

### J
- **Juice Shop:** OWASP's deliberately vulnerable web app for practice.

### K
- **Kali Linux:** A Linux distribution packed with security-testing tools.
- **Kerckhoffs's principle:** A system should stay secure even if everything except the key is public.
- **Key exchange:** Agreeing on a shared secret key over an untrusted network.
- **KEV (Known Exploited Vulnerabilities) catalog:** CISA's list of vulnerabilities exploited in the wild.
- **k-anonymity:** Querying with a partial value so the server can't tell exactly what you're checking.
- **KMS (Key Management Service):** A cloud service that stores and uses encryption keys.

### L
- **Least privilege:** Only the access needed, only as long as needed.
- **Let's Encrypt:** A free, automated certificate authority.
- **Log4Shell:** A critical 2021 flaw in the Log4j Java logging library.
- **Living off the land:** Attacking with tools already present on a system.
- **Lockdown Mode / Advanced Protection:** High-security modes on Apple and Android devices.

### M
- **Malware:** Malicious software of any kind.
- **Mass assignment:** An API letting clients set fields they shouldn't (like `is_admin`).
- **MD5 / SHA-1:** Old hash functions broken for security use.
- **MDM (Mobile Device Management):** Tools that enforce settings across a fleet of devices.
- **Metasploitable:** A deliberately vulnerable VM for lab practice.
- **MFA (Multi-Factor Authentication):** Login with two or more factor types.
- **MFA fatigue:** Spamming push prompts until a victim approves.
- **MITRE ATT&CK:** A knowledge base of real attacker tactics and techniques.
- **ML-KEM / ML-DSA / SLH-DSA / FN-DSA:** NIST post-quantum algorithms for key exchange and signatures.
- **mTLS (Mutual TLS):** Both sides present certificates.

### N
- **NIS2:** The EU directive on cybersecurity for essential and important sectors.
- **NIST (National Institute of Standards and Technology):** US agency publishing security standards and guidance.
- **Nonce / IV:** A number used once to make encryption unique; never reuse with the same key.
- **Non-repudiation:** Someone can't plausibly deny an action.

### O
- **OAuth 2.0 / 2.1:** Delegated authorization for APIs; 2.1 consolidates best practices.
- **OIDC (OpenID Connect):** An identity layer on OAuth 2.0 that adds ID tokens for login.
- **OSCP (OffSec Certified Professional):** A hands-on penetration-testing certification.
- **osv-scanner:** A dependency vulnerability scanner using the OSV database.
- **OWASP (Open Worldwide Application Security Project):** Nonprofit behind the Top 10 lists, Juice Shop, ZAP and cheat sheets.

### P
- **Passkey:** A synced or device-bound FIDO2 credential that replaces passwords.
- **Password manager:** An app that generates and stores unique passwords.
- **Password spraying:** Trying a few common passwords across many accounts.
- **PCI DSS (Payment Card Industry Data Security Standard):** Rules for handling card data.
- **Penetration test:** An authorized simulated attack.
- **Phishing / spear phishing / smishing / vishing / quishing:** Deceptive messages by email, targeted email, SMS, voice and QR code.
- **PKCE (Proof Key for Code Exchange):** Protects the OAuth authorization code flow from interception.
- **PKI (Public Key Infrastructure):** The system of CAs, certificates and rules behind TLS.
- **Post-quantum cryptography (PQC):** Algorithms designed to resist quantum computers.
- **Postmortem:** A written, blameless review after an incident.
- **Pretexting:** Using a made-up story to justify a request.
- **Prompt injection:** Instructions hidden in input that hijack an AI model.
- **Protective DNS:** Resolvers that block known-malicious domains.
- **Prowler:** An open-source cloud security posture scanner.

### R
- **Rainbow table:** Precomputed hashes of common passwords; defeated by salting.
- **RAT (Remote Access Trojan):** Malware giving remote control.
- **RBAC (Role-Based Access Control):** Permissions assigned via roles.
- **ReBAC (Relationship-Based Access Control):** Permissions derived from relationships between users and objects.
- **Ransomware / RaaS:** Malware that encrypts data for ransom; ransomware-as-a-service rents it to affiliates.
- **restic:** An open-source encrypted backup tool.
- **Risk:** Likelihood times impact of a threat exploiting a vulnerability.
- **Risk register:** A tracked list of risks, owners and treatments.
- **Rootkit:** Malware that hides itself deep in the OS.
- **RSA:** A classic public-key algorithm.
- **Rules of engagement:** The written scope and limits of authorized testing.

### S
- **Salt:** A random per-user value mixed into password hashes.
- **SAML 2.0 (Security Assertion Markup Language):** An XML-based SSO protocol.
- **SAST (Static Application Security Testing):** Scanning source code for vulnerabilities.
- **SAST tools (Semgrep, CodeQL) / Dependabot:** Popular code scanners and an automatic dependency-update bot.
- **SBOM (Software Bill of Materials):** A list of components in a piece of software.
- **SCA (Software Composition Analysis):** Scanning dependencies for known vulnerabilities.
- **scrypt:** A memory-hard password-hashing function.
- **Secure Boot:** Firmware feature that only runs signed boot software.
- **Secure by default:** Safe settings out of the box.
- **security.txt:** A standard file (RFC 9116) listing a site's security contact.
- **Security+:** CompTIA's entry-level security certification.
- **Segmentation / microsegmentation:** Dividing networks into zones with controlled traffic between them.
- **Separation of duties:** No one person can complete a sensitive action alone.
- **Session cookie:** A token proving you're logged in; stealing it can bypass passwords and MFA.
- **SHA-256 / SHA-3:** Current secure hash functions.
- **Shared responsibility model:** The split of security duties between cloud provider and customer.
- **SIEM (Security Information and Event Management):** A system that collects, searches and alerts on security logs.
- **SIM swapping:** Hijacking a phone number by fooling the carrier.
- **SLSA / Sigstore:** Frameworks and tools for build provenance and artifact signing.
- **SOC (Security Operations Center):** The team that monitors and responds to alerts.
- **SOC 2:** An audit report on a service organization's controls; Type I (design) or Type II (operation over time).
- **Social engineering:** Manipulating people into helping an attacker.
- **SPF (Sender Policy Framework):** DNS record listing servers allowed to send a domain's mail.
- **SQL injection:** Injecting SQL through user input.
- **SSO (Single Sign-On):** One login, via an IdP, for many apps.
- **SSRF (Server-Side Request Forgery):** Tricking a server into fetching attacker-chosen (often internal) URLs.
- **STRIDE:** Threat brainstorming mnemonic: spoofing, tampering, repudiation, information disclosure, denial of service, elevation of privilege.
- **Stuxnet:** The 2010 worm that sabotaged Iranian centrifuges.
- **Supply-chain attack:** Compromising software or vendors that others trust.
- **Suricata / Snort / Zeek:** Open-source network IDS/IPS and traffic-analysis tools.
- **Symmetric encryption:** One shared key encrypts and decrypts.

### T
- **Tabletop exercise:** A discussion-based incident drill.
- **Threat / threat actor:** A potential source of harm / the person or group behind it.
- **Threat modeling:** Systematically asking what could go wrong with a design.
- **TLS (Transport Layer Security):** The protocol behind HTTPS.
- **TOTP (Time-based One-Time Password):** Six-digit codes from an authenticator app.
- **TPM (Trusted Platform Module):** A chip that protects keys and measures boot integrity.
- **Trojan:** Malware disguised as legitimate software.
- **Typosquatting:** Malicious packages or domains with names one typo away from real ones.

### U
- **unattended-upgrades:** Debian/Ubuntu's automatic security-update tool.

### V
- **VLAN / VPC (Virtual LAN / Virtual Private Cloud):** Logical network segments on-premises / in the cloud.
- **VDP (Vulnerability Disclosure Program):** A published policy for receiving vulnerability reports.
- **Virus:** Malware that attaches to files and spreads when they're run or shared.
- **VPN (Virtual Private Network):** An encrypted tunnel between networks or devices.
- **Vulnerability:** A weakness that can be exploited.
- **Vulnerability management:** Finding, prioritizing and fixing vulnerabilities continuously.

### W
- **WAF (Web Application Firewall):** Filters malicious HTTP requests.
- **Wazuh / Security Onion:** Open-source security monitoring platforms.
- **WebAuthn:** The W3C browser API for public-key (FIDO2) logins.
- **WEP / WPA2 / WPA3:** Wi-Fi security standards, from broken to current.
- **WannaCry / NotPetya:** 2017 worms that spread through unpatched Windows networks worldwide.
- **Worm:** Self-spreading malware.
- **WPS (Wi-Fi Protected Setup):** A convenience feature with known weaknesses; turn it off.

### X
- **X25519 / X25519MLKEM768:** A classic elliptic-curve key exchange / its hybrid with post-quantum ML-KEM.
- **XDR (Extended Detection and Response):** EDR extended across email, identity and cloud.
- **XSS (Cross-Site Scripting):** Injecting script into pages other users view.

### Z
- **ZAP (Zed Attack Proxy):** OWASP's open-source web app scanner.
- **Zero trust:** Never trust a request based on network location; verify every access.
- **Zero-day:** A vulnerability exploited before a fix exists.
- **ZTNA (Zero Trust Network Access):** Per-application remote access checked against identity and device health.

---

## Appendix C: Where to Learn More

### Books Worth Your Shelf
- ***The Cuckoo's Egg* (Cliff Stoll):** A 1980s astronomer tracks a spy through a 75-cent accounting error. The best security story ever told, and still teaches logging and persistence.
- ***Sandworm* (Andy Greenberg):** The story of the Russian group behind the Ukraine grid attacks and NotPetya.
- ***Countdown to Zero Day* (Kim Zetter):** The definitive account of Stuxnet.
- ***Security Engineering* (Ross Anderson, Wiley):** The encyclopedic classic on building dependable systems; earlier editions are free online.
- ***Serious Cryptography* (Jean-Philippe Aumasson, No Starch Press):** Practical modern cryptography for engineers; the second edition covers post-quantum.
- ***Real-World Cryptography* (David Wong, Manning):** How crypto is actually used in protocols you touch daily.
- ***Threat Modeling: Designing for Security* (Adam Shostack, Wiley):** The standard book on threat modeling.
- ***Alice and Bob Learn Application Security* (Tanya Janca, Wiley):** A friendly AppSec on-ramp for developers.
- ***The Practice of Network Security Monitoring* (Richard Bejtlich, No Starch Press):** Foundations of detection and response.
- ***Practical Malware Analysis* (Sikorski and Honig, No Starch Press):** The classic for understanding malware defensively (pairs with the Pro Enough Guide to Reverse Engineering).

### Official Docs and References
- **CISA (`cisa.gov`):** Advisories, the KEV catalog, free tabletop packages and small-business guidance.
- **NIST CSRC (`csrc.nist.gov`):** CSF 2.0, SP 800-61, SP 800-63B and post-quantum standards.
- **OWASP (`owasp.org`):** The Top 10 lists and the excellent **Cheat Sheet Series** for developers.
- **MITRE ATT&CK (`attack.mitre.org`):** The attacker-behavior knowledge base.
- **Mozilla SSL Configuration Generator (`ssl-config.mozilla.org`):** Safe TLS settings for common servers.
- **Have I Been Pwned (`haveibeenpwned.com`):** Check whether your email appears in breaches.
- **UK NCSC (`ncsc.gov.uk`):** Clear, practical guidance for individuals and organizations.

### News, Podcasts and Newsletters
- **Krebs on Security (`krebsonsecurity.com`):** Deep investigative reporting on cybercrime.
- **BleepingComputer** and **The Record (`therecord.media`):** Fast, reliable security news.
- **Risky Business:** A weekly news podcast that working professionals listen to.
- **Darknet Diaries:** Storytelling podcast about real hacks; a great gateway.
- **SANS Internet Storm Center (`isc.sans.edu`):** Daily handler diaries and the short StormCast podcast.

### YouTube Channels
- **John Hammond:** Malware analysis, CTF walkthroughs and threat news.
- **IppSec:** Methodical Hack The Box walkthroughs.
- **LiveOverflow:** Deep, curious explanations of how exploits and bugs work.
- **NetworkChuck** and **David Bombal:** Beginner-friendly networking and security.
- **13Cubed:** Digital forensics and incident response.

### Hands-On Practice
- **OverTheWire, picoCTF, TryHackMe, Hack The Box, PortSwigger Web Security Academy, CyberDefenders, Blue Team Labs Online** (Section 35).
- **CTFtime (`ctftime.org`):** Find live competitions and teams.
- **OWASP Juice Shop:** A local practice target for web bugs.

---

### One Final Rule of Being "Pro Enough"
You won't stop every attack, and neither will the experts. What separates pros from everyone else is that they make attacks **harder**, notice them **sooner**, and recover **faster**. Turn on MFA, patch what's being exploited, keep backups you've tested, log what matters, ask "is this real?" out loud, and only test what you're allowed to. That's most of the game.

---

*© 2026 Sam Posten, ProEnough LLC. This guide is free to read, print, share, and adapt under the [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/) (CC BY-SA 4.0): credit "Sam Posten, ProEnough LLC (proenough.com)" and share any adapted versions under the same license. Latest edition: [proenough.com/guides](https://proenough.com/guides/).*
