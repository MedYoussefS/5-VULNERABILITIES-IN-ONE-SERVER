# Security Research — Vulnerability Findings & Proof of Concept

**Signalé par :** Mohamed Youssef
**Date :** 28-11-2026
**Contact :** medyoussef.it@gmail.com
 
This repository documents five vulnerabilities discovered during independent security research on externally-facing systems, reported through responsible disclosure. Identifying details (hostnames, IP addresses, organization names) have been redacted from this public writeup; unredacted reports with full target details were sent directly to the affected parties.
 
**Disclosure stance:** every finding below was verified with the minimum interaction necessary to confirm the issue. No data was exfiltrated, retained, or shared beyond what was needed to demonstrate the problem to the affected organization. No destructive or write actions were performed where write access was found to be possible.
 
---
 
## Summary
 
| # | Finding | Vulnerability Class | Severity | Status |
|---|---------|---------------------|----------|--------|
| 1 | Groupware directory database exposed, auth bypass | Broken Access Control / Authentication Bypass | High | Reported |
| 2 | Unauthenticated internal business app (read/write) | Missing Authentication | Critical | Reported |
| 3 | Default vendor credentials on production app | Default Credentials | Critical | Reported |
| 4 | Pre-production site publicly reachable | Security Misconfiguration | Low | Reported |
| 5 | Internal system login portals reachable from internet | Attack Surface / Network Exposure | Medium | Reported |
 
---
 
## Finding 1 — Authentication Bypass on Groupware Directory Database (Lotus/HCL Domino)
 
**Target:** `[TARGET-1]` — a Domino/HCL mail server, plus 13 additional domains found to share the same misconfiguration (several resolving to common shared-hosting infrastructure)
**Severity:** High
 
### What I Found
 
The Domino Directory database (`names.nsf`) was reachable without authentication, even though the server's normal login flow (e.g. its `/traveler` endpoint) correctly prompted for credentials.
 
**The vulnerability:** requesting the root of the server triggers a proper login page — authentication is clearly configured and active at the server level. But requesting the directory database URL directly bypasses that login entirely: the database opens with no credentials and exposes the internal address book (employee names, job titles, and email addresses), along with some server configuration views depending on what's available in that database.
 
This is not a server-wide lack of authentication — it's an access-control setting specific to the `names.nsf` database that doesn't inherit the same rules as the rest of the server.
 
Ten of the fourteen affected domains resolved to the same IP address, suggesting a shared mail-hosting provider serving multiple unrelated organizations, all with the same misconfiguration.
 
### Proof of Concept
 
**Step 1 — Confirm the server does enforce auth somewhere**
```
https://[TARGET-1]/traveler
```
→ A login page is displayed, confirming authentication is active on this server.
 
**Step 2 — Request the directory database directly**
```
https://[TARGET-1]/names.nsf
```
→ No login prompt. The database opens directly.
 
**Step 3 — Browse the directory**
Directory views (names, job titles, email addresses) are freely browsable with no credentials.
 
**Step 4 — Repeat across affected domains**
The identical bypass reproduces on each of the other 13 domains found affected.
 
### Impact
- Full internal directory (names, roles, emails) exposed to any unauthenticated internet user.
- Issue replicated across 14 separate organizations, indicating a systemic misconfiguration (likely a shared template or hosting default) rather than an isolated mistake.
- Enables targeted phishing/social engineering using real internal names and roles.
### Remediation
1. In the Domino Directory ACL, remove `Anonymous` access (or set it to `No Access`) unless public access is explicitly required.
2. Review the `-Default-` ACL entry and all other ACL entries; apply least privilege.
3. Check extended ACLs and Internet/LDAP access settings for rules that silently re-enable anonymous directory access.
4. Audit every affected domain/server individually — shared-hosting setups need to be checked and fixed per-tenant.
5. Review Domino server logs for anonymous or unusual access to the database.
6. Validate the fix from an external network: an unauthenticated request to `/names.nsf` should no longer return views or documents.
### References
- HCL Domino — *Setting overall access levels in the Domino Directory ACL*: https://help.hcl-software.com/domino/12.0.2/admin/conf_settingoverallaccesslevelsinthedominodirectoryacl_t.html
- HCL Domino — *Planning directory access control*: https://help.hcl-software.com/domino/12.0.0/admin/plan_planningdirectoryaccesscontrol_c.html
- OWASP — *Authorization Cheat Sheet*: https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
---
 
## Finding 2 — Unauthenticated Internal Business Application (Read & Write Access)
 
**Target:** `[TARGET-2]:5566` — internal inventory/pricing management tool
**Severity:** Critical
 
### What I Found
 
The application required no authentication whatsoever. Any visitor could not only view the full product list — including photos and prices — but also edit them directly through the UI, with no access control preventing it.
 
### Proof of Concept
 
**Step 1 — Access the application URL**
```
http://[TARGET-2]:5566
```
**Step 2 — Confirm no authentication is requested**
The management interface loads directly, no login prompt.
 
**Step 3 — Confirm write access is possible**
Opening an existing product record surfaces an editable form for price and photo. No changes were saved during verification — reaching the editable form was sufficient to confirm the issue.
 
### Impact
- Any internet user could alter live product prices and images with zero credentials.
- Business/financial integrity risk (price manipulation), plus reputational risk from altered product images.
### Remediation
1. Immediately remove the interface from public access until reliable access control is in place; if remote access is required, put it behind a VPN or secure remote-access solution.
2. Require individual authentication; avoid shared accounts; enable MFA where supported.
3. Enforce server-side authorization on every action — viewing, creating, and editing must be checked server-side, not just hidden in the UI.
4. Apply role-based restrictions — only authorized staff should be able to modify prices/photos.
5. Log all modifications (user, timestamp, item, changed values) and review history for unauthorized changes.
6. Audit current data against a trusted source and restore any altered prices/photos.
7. Validate the fix from an unauthenticated session, and confirm a read-only account cannot write.
### References
- OWASP — *Authorization Cheat Sheet*: https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
- OWASP — *Developer Guide: Enforce Access Controls*: https://devguide.owasp.org/en/04-design/02-web-app-checklist/07-access-controls/
- Cisco — *What Is Secure Remote Access?*: https://www.cisco.com/site/us/en/learn/topics/security/what-is-secure-remote-access.html
---
 
## Finding 3 — Default Vendor Credentials on Production Sales Application
 
**Target:** `[TARGET-3]:8866` — vendor sales/catalog management application
**Severity:** Critical
 
### What I Found
 
The application still accepted the vendor's out-of-the-box default credentials. The `admin` / `admin` pair granted full read and write access to the entire product catalog and pricing.
 
### Proof of Concept
 
**Step 1 — Access the application URL**
```
http://[TARGET-3]:8866
```
**Step 2 — Authenticate with default credentials**
```
Username: admin
Password: admin
```
**Step 3 — Confirm full access**
Login succeeds and exposes the product catalog, with the ability to edit prices and photos. No changes were saved — the successful login was sufficient to confirm the issue.
 
### Impact
- Complete administrative compromise of the catalog/pricing system using publicly documented default credentials.
- No specialized tooling or exploit required — a basic credential list is enough.
### Remediation
1. Immediately change the `admin` account password; replace any default credential with a strong, unique, non-reused secret.
2. Audit all accounts for other default, shared, or unused credentials; disable what isn't needed.
3. Enable MFA if supported; otherwise restrict access to a trusted network/VPN.
4. Reduce privileges — reserve catalog/price/photo edit rights to those who actually need them; use named accounts instead of a shared admin account.
5. Review logs and business history for unrecognized logins, price changes, or photo changes.
6. Verify catalog integrity against reference data and correct any unauthorized changes.
7. Validate the fix: confirm the old credentials no longer work and each role can only perform its authorized operations.
### References
- OWASP — *Insecure Authentication Methods and Default Credentials (ISR07:2024)*: https://owasp.github.io/www-project-top-10-infrastructure-security-risks/docs/2024/ISR07_2024-Insecure_Authentication_Methods_and_Default_Credentials
- OWASP — *Authentication Cheat Sheet*: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
- OWASP — *Multifactor Authentication Cheat Sheet*: https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html
- Cisco — *What Is Secure Remote Access?*: https://www.cisco.com/site/us/en/learn/topics/security/what-is-secure-remote-access.html
---
 
## Finding 4 — Pre-Production Site Publicly Reachable
 
**Target:** `[TARGET-4]:9966` — unpublished pre-launch website
**Severity:** Low
 
### What I Found
 
An unpublished version of a website was reachable at the target address — most likely a staging or pre-production environment put online ahead of its official launch, with no access restriction of any kind (no password, no IP-based protection).
 
### Proof of Concept
 
**Step 1 — Access the URL**
```
http://[TARGET-4]:9966
```
**Step 2 — Confirm no restriction is in place**
The site loads directly, with no login prompt and no access block.
 
### Impact
- Premature exposure of unreleased content/branding.
- Risk is elevated if the staging environment is later found to share data, accounts, or services with production (not confirmed here — only public content was viewed).
### Remediation
1. Restrict access to the unpublished environment: add authentication and, where possible, an IP allow-list or VPN. Don't rely on a hard-to-guess URL alone.
2. Disable public access entirely until launch if the environment isn't currently needed.
3. Keep staging and production separated — verify the test environment has no link to production data, accounts, or secrets.
4. Keep the CMS, plugins, and components patched; secure admin accounts with unique passwords and MFA where available.
5. Review server configuration — disable unnecessary debug/diagnostic features and test files, avoid verbose error output.
6. Review access logs for the exposure window to identify unusual activity.
7. Validate the fix from an external, unauthorized network/account.
### References
- OWASP — *A02:2025 Security Misconfiguration*: https://top10.owasp.org/2025/A02_2025-Security_Misconfiguration/
- OWASP — *Authorization Cheat Sheet*: https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
- Cisco — *What Is Secure Remote Access?*: https://www.cisco.com/site/us/en/learn/topics/security/what-is-secure-remote-access.html
---
 
## Finding 5 — Internal Business-System Login Portals Reachable from the Internet
 
**Target:** `[TARGET-5]` — 7 login portals for internal tools (BI platform, ERP modules, time-tracking system), on the same host, across the following ports/paths
**Severity:** Medium
 
### What I Found
 
Seven login portals for internal business tools were directly reachable from the public internet:
 
```
[TARGET-5]:4248/form              (BI/analytics platform)
[TARGET-5]:24/auth/login/page     (ERP module)
[TARGET-5]:26/auth/login/page     (ERP module)
[TARGET-5]:543/auth/login/page    (ERP module)
[TARGET-5]:7625/auth/login/page   (ERP module)
[TARGET-5]:1025/UserAccount/LogOn (ERP, XRT account login)
[TARGET-5]:8089/LoginPage         (time-tracking system)
```
 
**The issue** in every case was exposure itself — only the login page was observed, no credentials were tested, and no product vulnerability was exploited. A BI tool, ERP, or time-tracking system should not have its login page reachable from the entire internet with no network restriction.
 
### Proof of Concept
 
**Step 1 — Access each URL from an external network**
From a connection outside the organization's network (e.g. mobile data or home internet), request each of the seven portal URLs listed above.
 
**Step 2 — Confirm no network restriction**
Each login page loads with no VPN requirement and no IP-based block.
 
**Step 3 — Stop there**
No login attempt or credential testing was performed — the goal was only to confirm these interfaces are reachable from outside.
 
### Impact
- Expanded attack surface: these portals are now exposed to credential-stuffing, brute-force, and default-credential attacks from anyone on the internet, independent of the strength of the applications themselves.
- Increases likelihood of successful compromise if weak or reused credentials exist on any of these systems.
### Remediation
1. Restrict network access to internal interfaces: allow only networks/users that need it via VPN, Zero Trust access, or IP allow-lists appropriate to the architecture.
2. Avoid direct exposure of application ports: place services behind a firewall or controlled access gateway; block ports that shouldn't be public from the internet.
3. Strengthen authentication: enable MFA where supported, use individual accounts, enforce strong password policy.
4. Rate-limit login attempts; detect and alert on repeated/anomalous login attempts.
5. Keep all affected products patched and remove unused components.
6. Apply least privilege for administrative access.
7. Review logs for unusual login attempts and firewall rules for unrecognized successful connections.
8. Validate the fix from an unauthorized external network, while confirming authorized users retain necessary access.
### References
- Cisco — *Out-of-Band Best Practices*: https://www.cisco.com/c/en/us/solutions/collateral/service-provider/out-of-band-best-practices-wp.html
- Cisco — *What Is Secure Remote Access?*: https://www.cisco.com/site/us/en/learn/topics/security/what-is-secure-remote-access.html
- OWASP — *Authentication Cheat Sheet*: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
- OWASP — *A02:2025 Security Misconfiguration*: https://top10.owasp.org/2025/A02_2025-Security_Misconfiguration/
---
 
## Responsible Disclosure Statement
 
All five issues were discovered while browsing publicly reachable services on the internet. In each case, no data was collected beyond the minimum needed to confirm the issue, no modifications were saved where write access was found, and no further exploitation was performed. Reports were submitted directly and in full (with unredacted target details) to each affected organization, with an offer to assist in reproduction and fix verification, and an openness to a coordinated disclosure timeline.
 
*This document was prepared in good faith for responsible disclosure purposes. No harm was caused, no private data was retained, and no vulnerability was exploited beyond the minimal verification necessary to confirm its existence.*
 
