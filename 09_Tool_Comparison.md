# Q9. Tool Comparison Table

| Tool | Purpose | Manual or Automated | Free or Paid |
|---|---|---|---|
| **Burp Suite** | Intercepting proxy for manual web application testing — inspect/modify HTTP requests, test for injection, auth flaws, logic flaws. Includes a scanner in the paid edition. | Primarily Manual (Community edition); scanning is Automated in the Pro edition | Free (Community Edition) / Paid (Professional & Enterprise editions) |
| **OWASP ZAP** | Open-source web application scanner and intercepting proxy — spidering, automated active/passive scanning, manual exploration via proxy. Used in this lab against DVWA. | Both — supports manual exploration (Manual Explore) and Automated Scan | Free (fully open-source) |
| **Nmap** | Network scanner — host discovery, port scanning, service/version detection (`-sV`), OS fingerprinting. Used in this lab to confirm DVWA/Metasploitable targets. | Automated (scripted via Nmap Scripting Engine, NSE) | Free (open-source) |
| **Nikto** | Web server scanner — checks for outdated software, dangerous files/CGIs, default files, and common misconfigurations. | Automated | Free (open-source) |
| **sqlmap** | Automated SQL injection detection and exploitation tool — identifies injectable parameters and can dump databases, read/write files, or get an OS shell. | Automated | Free (open-source) |
| **Hydra** | Online password brute-forcing/cracking tool supporting many protocols (HTTP forms, SSH, FTP, etc.). Used in this lab against DVWA's Brute Force module. | Automated | Free (open-source) |

## Summary

A typical VAPT workflow combines automated tools (Nmap, ZAP, Nikto, sqlmap, Hydra) for broad, fast coverage with manual tools (Burp Suite, manual browser testing) for deep, context-aware verification. Automated tools are excellent at speed and coverage but generate false positives and miss business-logic flaws; manual testing fills that gap, which is exactly the point explored in the "Scanner vs Manual" task of this lab.
