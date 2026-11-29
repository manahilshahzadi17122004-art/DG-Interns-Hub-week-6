# Q3. OWASP Top 10 (2021 Edition)

> Note: Labs in this exercise use the OWASP Top 10:2021 list. OWASP periodically updates this list (check owasp.org for the current edition at time of reading).

| Category | Example | Impact | Fix |
|---|---|---|---|
| **A01: Broken Access Control** | A regular user changes a URL parameter (`?id=123` → `?id=124`) and views another user's account. | Unauthorized access to data/functions belonging to other users or admins. | Enforce access control server-side on every request; deny by default; use role-based checks. |
| **A02: Cryptographic Failures** | Passwords stored in plaintext or with weak hashing (MD5); sensitive data sent over HTTP. | Data breach, credential theft, compliance violations. | Use strong hashing (bcrypt/argon2) with salt, enforce TLS everywhere, encrypt sensitive data at rest. |
| **A03: Injection** | SQL injection: `' OR '1'='1` bypasses login or dumps a database. | Data theft, data manipulation, authentication bypass, full database compromise. | Use parameterized queries / prepared statements, input validation, ORM frameworks. |
| **A04: Insecure Design** | An application has no rate limiting on a password reset feature, allowing abuse by design. | Systemic weaknesses that can't be patched without redesign. | Threat modeling during design phase, secure design patterns, abuse-case testing. |
| **A05: Security Misconfiguration** | Default admin credentials left active; directory listing enabled; verbose error messages leaking stack traces. | Easy entry point for attackers, information disclosure. | Harden configurations, disable unnecessary features, automate secure config checks. |
| **A06: Vulnerable and Outdated Components** | A web app uses an old version of a library with a known public CVE. | Attackers use public exploits against known component vulnerabilities. | Maintain an inventory of components, patch regularly, remove unused dependencies. |
| **A07: Identification and Authentication Failures** | Weak session IDs, no account lockout allowing brute force, missing MFA. | Account takeover, credential stuffing success. | Strong password policy, MFA, secure session management, account lockout/rate limiting. |
| **A08: Software and Data Integrity Failures** | Application auto-updates from an untrusted source without signature verification. | Malicious code injected into trusted pipeline (supply chain attack). | Verify digital signatures, use trusted repositories, CI/CD integrity checks. |
| **A09: Security Logging and Monitoring Failures** | Login attempts and admin actions are not logged, so a breach goes undetected for months. | Delayed breach detection, inability to investigate incidents. | Centralized logging, real-time alerting, regular log review, retain logs securely. |
| **A10: Server-Side Request Forgery (SSRF)** | An app fetches a user-supplied URL server-side, which is abused to reach internal-only services (e.g., cloud metadata endpoint). | Internal network/service access, cloud credential theft. | Validate/allow-list outbound destinations, disable unused URL schemas, network segmentation. |

## Summary

The OWASP Top 10 is a standard awareness document representing the most critical web application security risks, based on real-world data. It is used as a baseline checklist in almost every VAPT engagement, and every vulnerability found in this lab (SQL Injection, XSS, Command Injection, File Upload, Broken Authentication) maps directly to one of these categories.
