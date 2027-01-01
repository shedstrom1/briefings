# Cybersecurity News Briefing — January 1, 2027

Window: December 31, 2026 17:20 ET → January 1, 2027 07:20 ET (previous fire → now). New-items-only; already-reported events suppressed via ledger.

## TL;DR

- **ProjectDiscovery Nuclei Templates v10.5.6 shipped a signed credential-stealer** — SafeDep first public report at 05:30 UTC Jan 1; exposed signing key and job secrets in public CI logs; skip v10.5.6, pin nuclei-action to a commit SHA.
- **Foxit Admin Console breach: 591 sign-ins in 16 minutes** — Huntress saw 237 successful logins across 100 tenants on Dec 31 (07:18–07:34 UTC); Foxit hotfix does not revoke existing client secrets — revoke them now.
- **Zapier breach via a team member's account** — attacker queried customer records and Zap configuration data in Looker Mar 30–Jul 27, 2026; credentials typed directly into Zap steps are treated as exposed.
- **Ransomware leak-site batch** — Wasp, Paradox, Osiris, Blackledger and others posted Jan 1 UTC (unverified group claims).

## Vulnerabilities and patches

### ProjectDiscovery Nuclei Templates v10.5.6 signed credential-stealer

Event date: January 1, 2027 (first public report 05:30 UTC). Severity: Not specified by source.

SafeDep Threat Intel reported that Nuclei Templates v10.5.6 shipped seven templates signed by ProjectDiscovery's CI without review, one sending credentials to an outside server. A pull request exposed a GitHub token in a public CI log, and pushes made with that token added the templates and action code. The signing key itself was exposed in a Template Sign run log as hex text, so a valid signature no longer proves a template is safe. ProjectDiscovery said at 06:57 UTC it was an internal red-team exercise; SafeDep has not verified that statement. Nuclei users who ran `-code` on v10.5.6 risk environment, cloud and Kubernetes credential exfiltration; workflows using `nuclei-action@v3` (05:57–06:49 UTC) or `actions@v1` (04:30–05:17 UTC) had secrets printed into readable logs.

**Why it matters:** This is a supply-chain compromise of a widely used vulnerability scanner — the tool defenders trust to find flaws became the delivery vehicle, and signed templates are no longer trustworthy until the signing key is rotated.

**Action:** If `nuclei -tv` shows v10.5.6, delete `code/probes/` and run with `-duc`; pin `nuclei-action` to a full commit SHA; replace every credential on machines that ran `-code` on v10.5.6 and every secret in affected workflow logs.

Source: SafeDep, "ProjectDiscovery Supply Chain Incident: What Nuclei Templates v10.5.6 and nuclei-action@v3 Exposed", Jan 1, 2027 — https://safedep.io/blog/projectdiscovery-supply-chain-attack-nuclei-templates

## Attacks and campaigns

### Foxit Admin Console breach — cross-tenant authorization flaw

Event date: January 1, 2027 (disclosure; attacks Dec 31). Severity: Not specified by source.

Foxit disclosed a coordinated attack exploiting a cross-tenant authorization vulnerability in Foxit Admin Console, accessing customer integration settings and credentials. Huntress reported 400 attempts with 237 successful logins; on Dec 31, 07:18–07:34 UTC, one address (149.88.98.71) signed in with client secrets across 100 tenants — 591 sign-ins in 16 minutes — first testing each secret, then requesting Azure Resource Manager, Key Vault, Storage, Cognitive Services, Machine Learning and Exchange Online tokens. Foxit released an emergency hotfix but it does not revoke existing credentials; unusual activity dates back to Nov 24, 2026.

**Why it matters:** A single exposed client secret per tenant let one actor probe every tenant in minutes, then harvest cloud tokens — the blast radius is every Foxit SSO/directory-sync customer, not one tenant.

**Action:** Revoke the client secret on the Foxit SSO/directory-sync app registration (and older unused secrets), pause directory sync, review Entra audit logs and Azure Activity Log for Dec 31, and preserve sign-in logs before retention expires.

Source: The Hacker News, "Foxit Confirms Admin Console Breach, Urges Microsoft Entra Users to Revoke App Secrets", Jan 1, 2027 (published 12:32 IST / 02:02 ET) — https://thehackernews.com/2027/01/foxit-confirms-admin-console-breach.html

### Zapier breach — customer records and Zap configuration data

Event date: January 1, 2027 (disclosure; access Mar 30–Jul 27, 2026). Severity: Not specified by source.

Zapier disclosed that an unauthorized third party used a team member's account to access Looker and query customer records and Zap configuration data. Unauthorized queries involved customer names, email addresses, hashed passwords and support-ticket content. Zapier disabled the access, revoked sessions, enforced SSO/MFA, and released a credential cleanup tool. Credentials typed directly into Zap steps (Webhooks, Code by Zapier, StoreClient) are treated as exposed; credentials in standard App Connections are not stated to be affected.

**Why it matters:** The exposure is configuration-dependent — organizations that bypassed Zapier's encrypted credential store have live API keys, bearer tokens and passwords sitting in queryable Zap data.

**Action:** Run Zapier's credential cleanup tool, rotate and revoke any credentials entered directly into Zap steps, move them to App Connections, audit third-party service logs, and enable MFA.

Source: The Hacker News, "Zapier Breach Exposes Customer Records and May Have Compromised API Keys and Access Tokens", Jan 1, 2027 (published 12:24 IST / 01:54 ET) — https://thehackernews.com/2027/01/zapier-breach-exposes-customer-records.html

### Ransomware leak-site batch (Jan 1 UTC postings)

Event date: January 1, 2027 (postings 00:31–09:31 UTC). Severity: Not specified by source.

Ransomware.live lists new Jan 1 postings: Volvo Car Retail Solutions (TACDIS) and Cabrini Health (Wasp, 00:31 UTC), Carter Ledyard & Milburn (Paradox, 01:28 UTC), ShopWeDo, Rogers, CEVA Logistics, Dachser and EasyShip (Blackledger, 00:53–00:55 UTC), Carrington Colleges Group (Osiris, 04:39 UTC), Yingli Green Energy Spain (Osiris, 03:10 UTC), API Healthcare/Symplr (Wasp, 09:20 UTC) and DFD Russell Medical (incransom, 09:31 UTC). All are unverified leak-site claims; group attribution and data scope are operator claims.

**Why it matters:** Wasp and Osiris are active groups with fresh Jan 1 postings; Blackledger entries are older claims newly surfaced on the tracker.

**Action:** Treat as unverified until victim confirmation; check for ransom/extortion contact and rotate exposed credentials if confirmed.

Source: Ransomware.live, latest victims list, Jan 1, 2027 — https://www.ransomware.live/

## Defensive tools and advisories

No new defensive-tool release verified in-window this run.

## Coverage notes

- Verified: 4 items (3 disclosures + 1 grouped leak-site batch).
- Ledger dedupe: candidates suppressed as already reported include Halo2Shell/KEV (reported Dec 31 12:23), Anthropic/Sift (Dec 31 07:21), vCenter CVE-2026-149566 KEV (Dec 30), and re-covered Google/Gemini and iOS-exploit stories.
- Dead ends: THN ProjectDiscovery article slug guessed 404 (SafeDep primary used instead); several Jan 1 search results were pre-window or re-covers.
- No "Just missed the window" footnotes added this run.
