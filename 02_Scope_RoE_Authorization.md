# Q2. Why Scope, Rules of Engagement (RoE) and Written Authorization Come First

## Why they matter

- **Legal protection:** Without written authorization, actions that are normally illegal (port scanning, exploiting systems, accessing data) are unauthorized computer access under laws such as the Computer Fraud and Abuse Act (and equivalent laws elsewhere). Written authorization is the tester's only legal shield.
- **Prevents damage:** A clearly defined scope stops testers from accidentally hitting production systems, third-party assets, or out-of-scope networks, which could cause outages or legal exposure for the client.
- **Sets expectations:** Both parties (client and tester) agree in advance on what will be tested, how, when, and what happens if something breaks.
- **Enables safe emergency handling:** RoE defines emergency contacts and a stop condition, so if a test causes an unexpected outage, both sides know exactly what to do.
- **Builds trust and professionalism:** A documented RoE shows the engagement is controlled, accountable, and reversible — not a random, uncontrolled attack.

## What Must Be Included in a Rules of Engagement (RoE) Document

An RoE should always be reviewed and signed by an authorized representative of the client before testing begins.

## RoE Template (minimum 8 fields)

| Field | Description |
|---|---|
| 1. Client & Engagement Name | Organization name, project/engagement title, unique reference ID |
| 2. Scope (In-Scope Assets) | Exact IP ranges, domains, applications, and environments authorized for testing |
| 3. Out-of-Scope Assets | Systems explicitly excluded (e.g., production payment systems, third-party vendors) |
| 4. Testing Window / Dates & Times | Start date, end date, allowed hours (e.g., business hours only / after hours only) |
| 5. Testing Types Permitted | e.g., network scanning, web app testing, social engineering, DoS testing (yes/no) |
| 6. Authorized Tester(s) | Names/handles of individuals or the firm performing the test, and their source IP(s) |
| 7. Emergency Contacts | Names, phone numbers, and escalation path for both client and tester if something goes wrong |
| 8. Data Handling Rules | How sensitive data discovered during testing will be stored, reported, and destroyed afterward |
| 9. Legal Authorization Statement | A signed statement from an authorized client representative granting permission for the defined testing |
| 10. Reporting Requirements | Format, deadline, and distribution list for the final report |

## Summary

Scope and RoE are the foundation of an ethical, legal engagement. Testing anything without this documentation — even systems that appear vulnerable — is unauthorized access and a crime in most jurisdictions, regardless of intent.
