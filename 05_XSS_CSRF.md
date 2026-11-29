# Q5. XSS (Reflected, Stored, DOM) and CSRF

## Cross-Site Scripting (XSS)

XSS occurs when an application includes untrusted user input in a web page without properly encoding it, allowing attacker-supplied JavaScript to execute in a victim's browser.

## Cross-Site Request Forgery (CSRF)

CSRF tricks an authenticated user's browser into submitting a request to a site they're logged into, without their knowledge, performing an action (change password, transfer funds) using the victim's existing session.

## Comparison Table

| Attack Type | How It Works | Mitigation |
|---|---|---|
| **Reflected XSS** | Malicious script is part of the request (e.g., a URL parameter) and is immediately reflected back in the server's response without sanitization. The victim must click a crafted link. Payload used in lab: `<script>alert('XSS')</script>` submitted in the "name" field, executed instantly. | Output encoding (HTML-entity encode all user input before rendering), Content Security Policy (CSP), input validation. |
| **Stored XSS** | Malicious script is saved permanently in the application's database (e.g., a comment, guestbook entry, profile field) and executes every time any user views that stored content — no victim click needed. Payload used in lab: `<script>alert('Stored XSS')</script>` submitted via the guestbook, persisted, and fired again on page reload. | Sanitize/encode input both on save and on display, CSP, strip or escape `<script>` tags server-side. |
| **DOM-based XSS** | The vulnerability exists entirely in client-side JavaScript: the script reads data from the DOM (e.g., `location.hash`, `document.URL`) and writes it back to the page (e.g., via `innerHTML`) without sanitization — the server may never see the payload. | Avoid unsafe sinks like `innerHTML`/`document.write` with untrusted data; use `textContent`; apply client-side sanitization libraries (e.g., DOMPurify); CSP. |
| **CSRF** | Victim is logged into a site. Attacker hosts a page with a hidden auto-submitting form (or image tag) pointing to the victim site's sensitive action URL. The victim's browser automatically attaches their session cookie, and the action executes as the victim. | Anti-CSRF tokens (unique, unpredictable token per session/request validated server-side), SameSite cookie attribute (`Lax`/`Strict`), re-authentication for sensitive actions, checking the `Origin`/`Referer` header. |

## Key Mitigation Details

- **Output encoding:** Convert special characters (`<`, `>`, `"`, `'`, `&`) to their HTML entities before rendering any user-supplied data.
- **Content Security Policy (CSP):** An HTTP response header (`Content-Security-Policy`) that restricts which sources of scripts/styles the browser is allowed to execute, blocking inline/injected scripts even if XSS is present.
- **Anti-CSRF tokens:** A hidden, random, per-session token embedded in every state-changing form; the server rejects requests without a matching valid token, since an attacker's page cannot know or guess it.

## Summary

XSS attacks the **victim's browser** through the trusted site; CSRF abuses the **victim's authenticated session** to perform unwanted actions. Both exploit the trust relationship between a user's browser and a web application, but defenses are different: XSS needs encoding/CSP, CSRF needs tokens/SameSite cookies.
