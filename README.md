# CyberSecPE — The "Pro Enough" Cybersecurity Primer

A friendly, practical, zero-gatekeeping security primer for students and young engineers, whatever their job.

## Files in This Repository

- **[`pro-enough-cybersecurity-primer.md`](pro-enough-cybersecurity-primer.md)** — Full Markdown source (with Mermaid diagrams, tables, and exercises).
- **[`pro-enough-cybersecurity-primer.html`](pro-enough-cybersecurity-primer.html)** — Standalone, offline, print-ready HTML handout.
- **[`pro-enough-cybersecurity-primer.pdf`](pro-enough-cybersecurity-primer.pdf)** — Ready-to-share PDF version.

## What's Inside

1. **Part 1: Foundations** — Why security is everyone's job, ethics and the law (CFAA, Computer Misuse Act, `security.txt`), a short history from the Morris worm to ransomware-as-a-service and deepfake fraud, the CIA triad plus authenticity and non-repudiation, threats/vulnerabilities/risk and attack surface, threat actors, the Cyber Kill Chain and MITRE ATT&CK, and timeless principles (least privilege, defense in depth, secure defaults, zero trust, separation of duties).
2. **Part 2: Identity and Cryptography** — How passwords are stored, stolen and cracked (salting, Argon2id, credential stuffing, NIST SP 800-63B-4), MFA types and phishing-resistant MFA, passkeys/WebAuthn, SSO with OAuth 2.0/OIDC/SAML, RBAC/ABAC/ReBAC, crypto building blocks, TLS and PKI, crypto don'ts, and the post-quantum shift (FIPS 203/204/205, hybrid ML-KEM).
3. **Part 3: Defending the Stack** — Firewalls, segmentation, VPNs/ZTNA and IDS/IPS; DNS, email authentication and Wi-Fi; endpoints (patching, EDR, encryption, Secure Boot, mobile); the OWASP Top 10:2025 with runnable examples; secure SDLC and API security; cloud shared responsibility and common mistakes; social engineering, BEC and deepfakes; a malware field guide; and vulnerability management with CVE, CVSS, EPSS, CISA KEV and coordinated disclosure.
4. **Part 4: Hands-On Scenario** — Secure an eight-person startup from scratch (asset inventory, password manager and MFA rollout, patching and 3-2-1-1-0 backups, logging and segmentation), then respond to a phishing-led account compromise from detection through containment, forensics, chain of custody and a blameless postmortem.
5. **Part 5: The Bigger Picture** — Governance and frameworks (NIST CSF 2.0, CIS Controls, ISO 27001, SOC 2, PCI DSS), privacy laws and compliance vs. security, AI and security (prompt injection, data leakage, AI-assisted attacks and defense), personal hygiene for engineers, careers and certifications, home labs and CTFs, and an "I think I've been hacked" playbook for accounts, laptops and servers.
6. **Appendix A:** The "Pro Enough" Cybersecurity Cheat Sheet, grouped by job.
7. **Appendix B:** A–Z Glossary of every term and acronym in the guide.
8. **Appendix C:** Where to Learn More (books, official references, news, podcasts, YouTube, and legal practice platforms).

## Read It Online

The latest edition of this guide, and the rest of the series, is free at **[proenough.com/guides](https://proenough.com/guides/)**.

## Suggest a Change

Corrections and improvements are welcome. [Open an issue](../../issues/new/choose) to flag a mistake, or send a pull request that edits `pro-enough-cybersecurity-primer.md` (the HTML and PDF are rebuilt after merging). See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the details.

## Build

```bash
~/Claude/pe-guides-kit/.venv/bin/python ~/Claude/pe-guides-kit/build_guide.py ~/Claude/CyberSecPE/pro-enough-cybersecurity-primer.md
```

Writes the `.html` and `.pdf` next to the `.md` (needs headless Chromium for Mermaid rendering and PDF output).

## License

© 2026 Sam Posten, ProEnough LLC. Licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) (see [`LICENSE`](LICENSE)). You're free to read, print, share, and adapt it, including for classes and workshops, as long as you credit "Sam Posten, ProEnough LLC (proenough.com)" and share adapted versions under the same license.
