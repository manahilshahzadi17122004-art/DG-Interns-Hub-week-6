# Vulnerability - Test Payload or Technique - Tool - Fix

| # | Vulnerability | Test Payload / Technique | Tool | Fix |
|---|---|---|---|---|
| 1 | SQL Injection (in-band) | `1' OR '1'='1` | Browser / Burp / sqlmap | Prepared statements / parameterized queries |
| 2 | SQL Injection (blind boolean) | `1' AND '1'='1` vs `1' AND '1'='2` | Burp Repeater / sqlmap `--technique=B` | Prepared statements, generic error messages |
| 3 | SQL Injection (time-based) | `1' AND SLEEP(5)-- -` | sqlmap `--technique=T` | Prepared statements, query timeouts |
| 4 | Reflected XSS | `<script>alert('XSS')</script>` | Browser / Burp | Output encoding, CSP |
| 5 | Stored XSS | `<script>alert('Stored XSS')</script>` | Browser / Burp | Output encoding on save & display, CSP |
| 6 | DOM-based XSS | `#<img src=x onerror=alert(1)>` in URL fragment | Browser DevTools | Avoid `innerHTML` with untrusted data, use DOMPurify |
| 7 | CSRF | Auto-submitting hidden form to sensitive endpoint | Burp / manual HTML PoC | Anti-CSRF tokens, SameSite cookies |
| 8 | OS Command Injection | `127.0.0.1 && whoami` | Browser / Burp | Avoid shell calls with user input, use safe APIs |
| 9 | Local File Inclusion (LFI) | `?file=../../../../etc/passwd` | Browser / Burp | Whitelist filenames, disable path traversal |
| 10 | Unrestricted File Upload | `shell.php` containing `<?php system($_GET['cmd']); ?>` | Browser / Burp | Validate file type/content, store outside web root |
| 11 | Brute Force / Weak Lockout | Dictionary attack on login form | Hydra | Account lockout, rate limiting, CAPTCHA |
| 12 | Weak Session Management | Inspect `PHPSESSID` for predictability, missing flags | Burp / Browser DevTools | HttpOnly, Secure, SameSite flags; strong random session IDs |
| 13 | Security Misconfiguration | Check for default creds / debug mode / directory listing | Nikto / manual | Harden configs, disable debug mode in production |
| 14 | Vulnerable Components | Identify outdated library/CVE | Nmap `-sV`, manual research | Patch management, dependency scanning |
