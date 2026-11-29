# Scanner vs Manual Testing — What ZAP Missed and Why

Automated scanners like OWASP ZAP are excellent at quickly covering a large attack surface: they crawl every discoverable link and form, and fire thousands of known attack signatures against each parameter in minutes — something a human tester could never match in speed. However, during this engagement, several real vulnerabilities confirmed through manual testing would likely be missed or under-rated by an automated-only scan:

1. **Stored XSS requiring a specific workflow.** The ZAP spider can discover the guestbook form, but confirming that a payload actually *persists* and *fires on a second page load for a different session* requires a human (or a more advanced scan policy) to submit, then revisit the page and observe behavior — a pure crawl-and-fuzz pass often flags the reflection but not the persistence/stored nature, which changes the real severity significantly.

2. **Authentication-gated business logic (Brute Force module).** ZAP's active scanner does not perform credential brute forcing by default; that requires a dedicated tool (Hydra) with a wordlist and knowledge of the application's specific failure message, which a scanner would need to be manually configured to recognize.

3. **Command Injection with a non-obvious parameter.** DVWA's Command Execution module expects a plausible-looking IP address; an automated scanner's generic payloads may not always use shell metacharacters (`&&`, `;`, `|`) in a way that matches this specific field's expected input format, so some scanners report it as informational rather than confirmed without a human verifying actual output (e.g., seeing `www-data` returned).

4. **File upload content execution.** A scanner can flag "no file type restriction" as a weakness, but proving *remote code execution* (vs. just an insecure config) requires manually uploading a working payload and invoking it — this step turns a medium "best practice" finding into a critical, exploit-confirmed one.

5. **Context-dependent severity.** A scanner rates findings using generic default severities. Manual testing allows a tester to confirm actual exploitability and business impact (e.g., full user table dump vs. a single harmless header missing), which is essential for accurate CVSS scoring and prioritization in the final report.

**Conclusion:** A scanner alone finds the *candidates*; a human tester confirms *real, exploitable impact*, catches stateful/multi-step vulnerabilities, and correctly prioritizes what actually matters to the business. The two approaches are complementary, not interchangeable — this is why both were used in this engagement.
