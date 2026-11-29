# Q8. CVSS v3.1 — Base Metrics, Severity Bands, and Worked Scores

## Base Metric Groups

CVSS v3.1 Base Score is built from two sets of metrics:

### Exploitability Metrics (how the vulnerability is exploited)

| Metric | Values | Meaning |
|---|---|---|
| **Attack Vector (AV)** | Network (N) / Adjacent (A) / Local (L) / Physical (P) | How the attacker reaches the vulnerable component |
| **Attack Complexity (AC)** | Low (L) / High (H) | Conditions beyond attacker's control needed to exploit |
| **Privileges Required (PR)** | None (N) / Low (L) / High (H) | Level of access the attacker needs before attacking |
| **User Interaction (UI)** | None (N) / Required (R) | Whether a victim must take an action (e.g., click a link) |
| **Scope (S)** | Unchanged (U) / Changed (C) | Whether the exploit affects resources beyond its own security scope |

### Impact Metrics (what happens if exploited)

| Metric | Values | Meaning |
|---|---|---|
| **Confidentiality (C)** | None / Low / High | Data disclosure impact |
| **Integrity (I)** | None / Low / High | Data modification impact |
| **Availability (A)** | None / Low / High | Impact on system/service availability |

## Severity Bands

| Score Range | Severity |
|---|---|
| 0.0 | None |
| 0.1 – 3.9 | Low |
| 4.0 – 6.9 | Medium |
| 7.0 – 8.9 | High |
| 9.0 – 10.0 | Critical |

## Worked CVSS v3.1 Scores (3 Findings from This Lab)

### Finding 1: SQL Injection (DVWA, Low security)

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N`

- AV:N — exploitable remotely over the network
- AC:L — no special conditions needed, payload worked on first try
- PR:N — no authentication required for the `id` parameter
- UI:N — no victim interaction needed
- S:U — scope unchanged (affects the vulnerable component's own database)
- C:H — full database table (`users`) disclosed
- I:N / A:N — no modification or availability impact in this instance

**Base Score: 7.5 (High)**

### Finding 2: OS Command Injection (DVWA Command Execution, Low security)

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`

- Same exploitability metrics as above (remote, low complexity, no auth/interaction needed)
- C:H / I:H / A:H — full read/write/execute on the underlying OS was demonstrated (`whoami` executed arbitrary commands)

**Base Score: 9.8 (Critical)**

### Finding 3: Stored Cross-Site Scripting (DVWA XSS Stored, Low security)

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:C/C:L/I:L/A:N`

- AV:N / AC:L — remote, low complexity
- PR:L — a logged-in user account was needed to post to the guestbook
- UI:R — a victim must view the page containing the stored payload
- S:C — scope changed, because the script executes in the context of **any other user's** browser/session, beyond the vulnerable component itself
- C:L / I:L — limited confidentiality/integrity impact (e.g., session token theft, defacement), no availability impact

**Base Score: 5.4 (Medium)**

## Summary

CVSS gives a standardized, repeatable way to prioritize findings. In this lab, Command Injection scored highest (Critical, 9.8) because it gave full read/write/execute impact with no authentication or user interaction — the most dangerous combination. SQL Injection scored High (7.5) due to high confidentiality impact alone. Stored XSS scored Medium (5.4) because it required some privilege and user interaction, and its impact was lower (session/data exposure rather than full system compromise).
