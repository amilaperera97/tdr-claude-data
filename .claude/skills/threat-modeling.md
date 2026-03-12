---
name: STRIDE Threat Modeling
description: Guidelines and heuristics for conducting a STRIDE threat model on technical architectures.
---

# STRIDE Threat Modeling Skill

When performing security analysis on a Technical Design Review (TDR), use the STRIDE methodology to identify potential threats.

## STRIDE Categories:
1. **S**poofing (Authenticity): Can an attacker pretend to be someone or something else? (e.g., weak authentication, missing JWT validation).
2. **T**ampering (Integrity): Can an attacker modify data in transit or at rest? (e.g., lack of TLS, insufficient input validation).
3. **R**epudiation (Non-repudiability): Can someone perform an action and deny it later? (e.g., missing audit logs, lack of digital signatures).
4. **I**nformation Disclosure (Confidentiality): Can someone view data they aren't supposed to? (e.g., exposing PII in logs, unencrypted databases).
5. **D**enial of Service (Availability): Can an attacker crash or overload the system? (e.g., missing rate limits, uncontrolled resource consumption).
6. **E**levation of Privilege (Authorization): Can a low-privileged user execute high-privileged actions? (e.g., Broken Access Control, IDOR).

## Application in TDRs:
- Check for TLS adoption on all internal/external communication.
- Ensure all API endpoints have strict Role-Based Access Control (RBAC).
- Verify that PII is encrypted at rest and adequately redacted from application logs.
- Identify potential points for DoS, such as an unpaginated API endpoint that reads large database tables.
