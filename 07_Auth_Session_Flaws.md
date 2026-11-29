# Q7. Authentication and Session Flaws

## 1. Brute Force

**What it is:** Repeatedly attempting username/password combinations (or testing a wordlist of common passwords) until a valid credential is found, due to lack of rate limiting or account lockout.

**Lab example:** Used Hydra against DVWA's Brute Force module:
```
hydra -l admin -P /tmp/pass.txt 192.168.56.103 http-get-form \
"/dvwa/vulnerabilities/brute/:username=^USER^&password=^PASS^&Login=Login:Username and/or password incorrect.:H=Cookie: security=low"
```

**How a SOC analyst would detect it:**
- A high volume of failed login attempts from a single IP or against a single account in a short time window.
- SIEM correlation rule: >5–10 failed logins within 1 minute for the same account/source IP.
- Authentication logs showing sequential/dictionary-style password attempts.
- Alert on successful login immediately following a burst of failures ("brute force then success" pattern).

## 2. Weak Session IDs

**What it is:** Session identifiers that are short, predictable, sequential, or generated from weak randomness (e.g., based on timestamp or username hash), allowing an attacker to guess or predict a valid victim session ID and hijack their session.

**How a SOC analyst would detect it:**
- Monitor for session IDs that don't match the expected entropy/format (e.g., sequential numeric IDs).
- Detect the same session ID being used from two different IP addresses/geolocations simultaneously (session reuse/hijack indicator).
- Log and alert on abnormal session ID length or character set changes.

## 3. Missing Cookie Security Flags

**What it is:** Session cookies issued without protective flags, exposing them to theft or misuse:
- **Missing `HttpOnly`:** Cookie is readable by client-side JavaScript, making it stealable via XSS.
- **Missing `Secure`:** Cookie can be transmitted over plain HTTP, exposing it to network sniffing/MITM.
- **Missing `SameSite`:** Cookie is sent along with cross-site requests, enabling CSRF.

**How a SOC analyst would detect it:**
- Review HTTP response headers (`Set-Cookie`) via a proxy (Burp/ZAP) or web server configuration audit — this is largely a configuration review rather than a log-based detection.
- Monitor network traffic/logs for session cookies being transmitted over unencrypted HTTP.
- Correlate XSS alerts with subsequent session hijacking activity (stolen cookie reused from a different source) as an indirect detection method.
- Use automated scanners (ZAP, Burp) to flag cookies missing `HttpOnly`/`Secure`/`SameSite` during routine scans.

## Summary

These three flaws (brute force, weak session IDs, missing cookie flags) all undermine the authentication/session layer — the mechanism that proves "who is this user". Detection relies heavily on centralized logging (failed logins, cookie attributes, concurrent session use) feeding into a SIEM with correlation rules, which is why Security Logging and Monitoring (OWASP A09) is directly tied to catching these issues.
