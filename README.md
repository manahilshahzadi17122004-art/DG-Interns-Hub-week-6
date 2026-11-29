# Week 6 — Web Security and VAPT Basics (DVWA, Metasploitable 2, Kali Linux, OWASP ZAP)
Manahil Shahzadi|DG INTERNS HUB

**Status: Complete ✅**


## Overview

This repository contains the full Week 6 VAPT (Vulnerability Assessment and Penetration Testing) assignment: a hands-on penetration test against Damn Vulnerable Web Application (DVWA) hosted on Metasploitable 2, performed from Kali Linux, entirely within an isolated lab network. It also includes theory notes, a cheat sheet, a formal report, a presentation, and completed lab writeups from PortSwigger Web Security Academy and TryHackMe.

## Lab Environment

| Machine | Role | IP Address |
|---|---|---|
| Kali Linux | Attacker | 192.168.56.102 |
| Metasploitable 2 (running DVWA) | Target | 192.168.56.103 |

Testing was performed on a VirtualBox **Host-only network** (192.168.56.0/24). Isolation was verified by confirming the target could not reach the public internet (ping to 8.8.8.8 failed), satisfying the rule that vulnerable VMs must never be exposed to the internet.

## Repository Structure

```
Week 6/
├── README.md                    This file
├── Notes/                       9 theory question answers, one file each
├── Cheat Sheet/                 Vulnerability – Payload – Tool – Fix quick reference (14 rows)
├── Payloads/
│   └── payloads.txt             Every payload tested, at both Low and Medium DVWA security levels
├── Findings/
│   ├── Findings_Summary.md      All 6 findings: payload, impact, fix, OWASP mapping, CVSS score
│   ├── Medium_Level_Retest.md   SQLi & Reflected XSS re-tested at DVWA Medium security level
│   ├── Scanner_vs_Manual.md     What automated scanning (ZAP) missed vs. manual testing, and why
│   └── (screenshots 01–20, evidence for every finding)
├── Writeups/
│   ├── PortSwigger_SQLi_Lab1.md       SQL injection vulnerability allowing login bypass
│   ├── PortSwigger_SQLi_Lab2.md       SQL injection UNION attack — determining column count
│   ├── TryHackMe_SQLInjection.md      TryHackMe SQL Injection room (100% completed)
│   └── (supporting screenshots)
├── VAPT Report/
│   ├── VAPT_Report_Week6.docx         Full 9-page VAPT report
│   └── VAPT_Presentation_Week6.pptx   8-slide summary presentation
└── LinkedIn/
    ├── Concept_Post.md          Draft: why a scanner alone isn't enough
    └── Weekly_Post.md            Draft: weekly progress post (Command Injection finding)
```

## Vulnerabilities Found (DVWA, Security Level: Low, with key re-tests at Medium)

| # | Vulnerability | OWASP Top 10 (2021) | CVSS v3.1 | Severity |
|---|---|---|---|---|
| 1 | SQL Injection | A03 — Injection | 7.5 | High |
| 2 | Reflected XSS | A03 — Injection | 5.4 | Medium |
| 3 | Stored XSS | A03 — Injection | 5.4 | Medium |
| 4 | OS Command Injection | A03 — Injection | 9.8 | Critical |
| 5 | Unrestricted File Upload (RCE) | A05 / A03 | 9.8 | Critical |
| 6 | Weak Authentication / Brute Force | A07 — Auth Failures | ~5.3 | Medium |

Full detail for every finding — exact payload, evidence screenshot, business impact, and remediation — is in `Findings/Findings_Summary.md`.

## Medium-Level Security Re-test (Key Result)

DVWA's Medium security level blocks the classic quoted SQL injection payload (`1' OR '1'='1`) with a raw MySQL syntax error, but a quote-free payload (`1 OR 1=1`) bypasses it completely and still dumps the full user table. Similarly, the Medium-level XSS filter strips the literal `<script>` tag but does not perform real output encoding. This demonstrates that blacklist/escaping-based defenses are not a substitute for root-cause fixes (prepared statements, proper output encoding). Full detail in `Findings/Medium_Level_Retest.md`.

## External Labs Completed

- ✅ **PortSwigger Web Security Academy** — SQL injection vulnerability allowing login bypass (solved)
- ✅ **PortSwigger Web Security Academy** — SQL injection UNION attack, determining number of columns (solved)
- ✅ **TryHackMe** — SQL Injection room (100% completed, Levels One/Three/Five)

Writeups with payloads, steps, and screenshots for each are in `Writeups/`.

## Tools Used

| Tool | Purpose |
|---|---|
| Kali Linux | Attacker platform |
| Metasploitable 2 + DVWA | Intentionally vulnerable target |
| Nmap | Host discovery, port/service scanning |
| OWASP ZAP | Automated spider/active scan + manual proxy testing |
| Hydra | Brute-force authentication testing |
| Firefox / Browser DevTools | Manual payload testing and inspection |

## Key Takeaways

1. Automated scanning and manual testing are complementary — manual testing confirmed real exploitability (stored XSS persistence, working RCE via file upload) that a scanner alone would under-rate.
2. Severity varies widely by vulnerability type: OS Command Injection and Unrestricted File Upload both scored Critical (9.8) because they allowed unauthenticated, no-interaction remote code execution — the worst-case combination under CVSS v3.1.
3. Partial/blacklist-based input filtering (as seen at DVWA's Medium level) reduces but does not eliminate risk; only structural fixes (prepared statements, full output encoding, strict allow-list validation) provide durable protection.

## Disclaimer

All testing in this repository was performed against intentionally vulnerable applications (DVWA, Metasploitable 2) and PortSwigger/TryHackMe's own authorized training environments, strictly for educational purposes as part of a supervised internship assignment. None of the techniques documented here were used against any system without explicit authorization.
