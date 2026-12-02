<h1 align="center">Networkwalks · Week 03</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=2800&pause=900&color=C2410C&center=true&vCenter=true&width=900&lines=JOHN-THE-RIPPER%20%20%C2%B7%20%20PASSWORD-AUDIT%20%20%C2%B7%20%20KALI-LINUX%20%20%C2%B7%20%20SECURITY-LAB" alt="JOHN-THE-RIPPER, PASSWORD-AUDIT, KALI-LINUX, SECURITY-LAB" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/JOHN-THE-RIPPER-171717?style=for-the-badge&labelColor=C2410C" alt="JOHN THE RIPPER" />
  <img src="https://img.shields.io/badge/PASSWORD-AUDIT-171717?style=for-the-badge&labelColor=C2410C" alt="PASSWORD AUDIT" />
  <img src="https://img.shields.io/badge/KALI-LINUX-171717?style=for-the-badge&labelColor=C2410C" alt="KALI LINUX" />
  <img src="https://img.shields.io/badge/SECURITY-LAB-171717?style=for-the-badge&labelColor=C2410C" alt="SECURITY LAB" />
</p>

<p align="center">
  <a href="https://github.com/manivelx">GITHUB</a> · <a href="https://manivelx.github.io">PORTFOLIO</a>
</p>

---

**Networkwalks Academy — Cybersecurity & Ethical Hacking Internship**

![Status](https://img.shields.io/badge/status-complete-brightgreen)
![Internship](https://img.shields.io/badge/internship-Networkwalks%20Academy-blue)
![Tool](https://img.shields.io/badge/tool-John%20the%20Ripper-critical)
![Category](https://img.shields.io/badge/category-Password%20Cracking-orange)
![Modules](https://img.shields.io/badge/modules-2%20core%20%2B%202%20optional-yellow)
![License](https://img.shields.io/badge/license-Educational%20Use-lightgrey)

## Overview

This repo documents Week 3 project deliverables: recovering the passwords of
three encrypted PDFs (`My Locked PDF1/2/3.pdf`) using two required approaches,
plus two optional exercises that pushed the same skill further.

| Module | Task | Tools |
|---|---|---|
| Core | John the Ripper | John + Johnny GUI |
| Core | Networkwalks Tools | Hash Calculator + Password Cracker (browser-based) |
| Optional 1 | AI-assisted cracking | Claude Desktop + HexStrike MCP + JTR |
| Optional 2 | Mediroza patient portal exploit | Burp Suite Intruder + Networkwalks Tools |

Both core modules were required (no choice between them). Both optionals were
also completed.

## Background

Password cracking recovers a password from stored data or a protected file.
When a file (PDF/ZIP/Office doc) is password-locked, the password is stored as
a **hash** — a scrambled representation. To recover it:

1. Extract the hash from the locked file (e.g. via `pdf2john` or a hash extractor tool).
2. Run the hash through a cracking tool that tries candidate passwords (dictionary
   or wordlist attack) until it finds a match.

## Repo structure

```
week3-password-cracking/
├── README.md
├── john-the-ripper/                    # Core module 1 — JTR John + Johnny GUI
│   ├── writeup.md
│   └── 01–06 screenshots
├── networkwalks-tools/                 # Core module 2 — NW Hash Calculator + Cracker
│   ├── writeup.md
│   └── 01–11 screenshots
├── optional-1-ai-assisted-cracking/    # Claude + HexStrike MCP + JTR
│   ├── writeup.md
│   └── 01–03 screenshots
├── optional-2-mediroza-portal-exploit/ # Burp Suite login brute-force + report cracking
│   ├── writeup.md
│   ├── mediroza-patient-records/       # patient reports recovered from the portal
│   └── 01–09 screenshots
└── targets/                            # locked PDFs issued for the lab
    └── My Locked PDF1/2/3.pdf
```

## Results

| Target | Cracked password |
|---|---|
| `My Locked PDF1.pdf` | `password1` |
| `My Locked PDF2.pdf` | `password1` |
| `My Locked PDF3.pdf` | `1qaz2wsx` |
| Mediroza portal login (`admin`) (Optional 2) | `password123` |
| `patient_report_001.pdf` (Optional 2) | `123456` |
| `patient_report_002.pdf` (Optional 2) | `iloveyou` |
| `patient_report_003.pdf` (Optional 2) | `princess` |

## Key takeaways

- Short, common passwords (8 chars or fewer, dictionary words, keyboard
  patterns) can be cracked in seconds to minutes; strong 12+ char mixed
  passwords can take years.
- Hashing is one-way (used to validate); encryption is two-way (used to
  protect and can be reversed with the correct key).
- Wordlist quality matters — most cracks here landed in the first pass
  against a small built-in list or `rockyou.txt`.
- The same technique scales from a single locked file to a real login form
  (Optional 2) and can be handed off to an AI agent calling the cracking
  tool for you (Optional 1) — the underlying idea is identical throughout.

## 🎥 Video Walkthrough

A full video walkthrough of this lab setup is posted on LinkedIn: 🔗 [Watch here](https://lnkd.in/p/gxCawdXF)

## 🙏 Acknowledgements

Special thanks to [**Networkwalks**](https://www.linkedin.com/company/networkwalks/) and my instructor [**Waqas Karim (CCIE)**](https://www.linkedin.com/in/waqaskarim/)
for the guidance throughout this lab.

## 👤 Author

**Manivel R**
Cybersecurity & Ethical Hacking Intern — Networkwalks

## 📌 Project Information

- **Internship:** Cybersecurity Internship
- **Week:** 03
- **Project:** Password Cracking
- **Organization:** Networkwalks
