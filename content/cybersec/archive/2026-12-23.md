# Cybersecurity News Briefing — 2026-12-23 07:20 EST

Window: 2026-12-22 17:20 EST → 2026-12-23 07:20 EST (previous fire → now; new items only)

## TL;DR
- Microsoft says Storm-3429 used newly added app secrets and certificates to persist in Microsoft Entra tenants after the Ivanti ITSM credential theft; rotating stolen credentials alone is insufficient.
- Ransomware.live indexed 11 new leak-site postings in the window, including large unverified claims against Chesterfield Township Police Department, DVA International and Bridgeway.
- Ransomnews found that 18 of Soul's first 25 victim titles had already appeared under Insomnia 50–210 days earlier, showing why repeated names are not proof of a new attack.
- No new in-window vulnerability/patch disclosures or KEV additions were verified; Sola Security published agentic-attack defensive guidance.

## Attacks and campaigns

**Update on previously reported: Storm-3429 used newly added app secrets to persist in Microsoft Entra tenants**
Event date: 2026-12-22 (new Microsoft disclosure at 22:35:12 EST; observed campaign activity was Dec 18–21). Severity: Not specified by source.
Microsoft says attackers used valid Ivanti-linked client secrets to sign in to Entra tenants, then added client secrets or certificates to other applications and service principals and signed in with those new credentials. In some tenants they searched mailboxes for terms such as “password”, “secret” and “VPN”, retrieved messages, and obtained Azure storage keys or AKS credentials where permissions allowed. Some added secrets were set to expire in December 2028.
Why it matters: this is a material update to the previously reported Ivanti incident. Removing the stolen Ivanti credentials does not remove attacker-created application credentials, and mailbox searches may have exposed additional secrets.
Action: review Entra ID sign-in, audit and Microsoft Graph logs from December 17 onward; inspect every application and service principal for unauthorized secrets, certificates, owners and permissions; remove unauthorized credentials and rotate secrets found in searched mailboxes.
Source: Microsoft Security Blog, “Storm-3429 uses AOFs to target Ivanti integration credentials for Microsoft Graph reconnaissance and mailbox access”, published 2026-12-23 03:35:12 UTC (2026-12-22 22:35:12 EST), https://www.microsoft.com/en-us/security/blog/2026/12/22/storm-3429-aofs-targets-ivanti-integration-credentials-microsoft-graph-reconnaissance-mailbox-access/
Source: The Hacker News, “Hackers Behind Ivanti Breach Signed In to Microsoft Tenants Using Newly Created App Secrets”, published 2026-12-23 03:06:55 EST (RSS 13:36:55 +0530), https://thehackernews.com/2026/12/hackers-behind-ivanti-breach-signed-in.html
Source: Help Net Security, “AI-driven attack forces Ivanti to shut down its cloud ITSM platform”, published 2026-12-23 04:18:56 EST (RSS 09:18:56 UTC), https://www.helpnetsecurity.com/2026/12/23/ivanti-cloud-itsm-ai-attack-stolen-credentials/

**New ransomware leak-site postings — operator claims, not independently confirmed**
Discovery dates: 2026-12-23 04:22–11:59 UTC (2026-12-22 23:22–06:59 EST), all inside the window. Severity: Not specified by source.
- **USRobotics** — Ransomhouse; discovered 2026-12-23 11:59 UTC. Source: https://ransomware.live/id/VVNSb2JvdGljc0ByYW5zb21ob3VzZQ
- **OMS GROUP** — Qilin; discovered 2026-12-23 11:58 UTC. Source: https://ransomware.live/id/T01TIEdST1VQQHFpbGlu
- **Chesterfield Township Police Department** — Rhysida; discovered 2026-12-23 11:04 UTC. The listing claims 114,142 files totaling 1.84 TB, including 65,538 SSN records, 802,241 dates of birth and 245,561 driver licences. Source: https://ransomware.live/id/Q2hlc3RlcmZpZWxkIFRvd25zaGlwIFBvbGljZSBEZXBhcnRtZW50QHJoeXNpZGE
- **DOMOSA Decoraciones, C.A.** — Ransomhouse; discovered 2026-12-23 11:03 UTC; estimated attack date Dec 10. Source: https://ransomware.live/id/RE9NT1NBIERlY29yYWNpb25lcywgQy5BLkByYW5zb21ob3VzZQ
- **DVA International GmbH** — Aurora; discovered 2026-12-23 10:52 UTC. The listing claims a 1.04 TB dataset, including a 979 GB email archive, employee profiles, HR material and financial documents. Source: https://ransomware.live/id/RFZBIEludGVybmF0aW9uYWwgR21iSEBhdXJvcmE
- **BI Management GmbH** — Aurora; discovered 2026-12-23 09:44 UTC. The listing claims approximately 400 GB across five servers, including HR and special-category data. Source: https://ransomware.live/id/QkkgTWFuYWdlbWVudCBHbWJIQGF1cm9yYQ
- **Adecco Group AG** — Falcon; discovered 2026-12-23 09:22 UTC; final deadline Dec 26 at 09:10 UTC. Source: https://ransomware.live/id/QWRlY2NvIEdyb3VwIEFHQEZhbGNvbg
- **Neurocrine Biosciences** — Falcon; discovered 2026-12-23 09:21 UTC; final deadline Dec 26 at 09:10 UTC. Source: https://ransomware.live/id/TmV1cm9jcmluZSBCaW9zY2llbmNlcywgSW5jQEZhbGNvbg
- **Collins Law** — Qilin; discovered 2026-12-23 08:51 UTC. Source: https://ransomware.live/id/Q29sbGlucyBMYXdAcWlsaW4
- **MDFlow Systems** — Spirals; discovered 2026-12-23 04:54 UTC; deadline Dec 29 at 11:01 UTC. Source: https://ransomware.live/id/TURGbG93IFN5c3RlbXNAU3BpcmFscw
- **Bridgeway, Inc. Data Breach** — HYFLOCK; discovered 2026-12-23 04:22 UTC. The listing claims more than 500 GB, including medical/PHI, HR, SQL backup and financial data; deadline Dec 31 at 04:15 UTC. Source: https://ransomware.live/id/QnJpZGdld2F5LCBJbmMuIERhdGEgQnJlYWNoQEhZRkxPQ0s
Why it matters: these are unverified extortion claims, not confirmed breaches. The large claimed datasets warrant monitoring for victim confirmation and related phishing, but the listings alone do not establish that data was stolen.
Action: affected organizations should verify through official channels; no source-stated action.

**Research: Soul and Insomnia share 18 names in ransomware claims**
Event date: research published 2026-12-23 00:56:10 EST (Ransomnews feed 05:56:10 UTC). Severity: Not specified by source.
Ransomnews compared 16,837 listings under 241 group names and found that 18 of Soul's first 25 titles (72%) had already appeared under Insomnia 50–210 days earlier, with a median gap of 93 days. Across the dataset, 82 of 155 repeated titles took more than 30 days to appear under a second group name; five organizations had notices predating both listings, and three groups listed “Nephrology Associates” for two different practices.
Why it matters: repeated victim names can reflect copied descriptions, transferred material or a rebrand rather than a second intrusion, and exact-name matching can misattribute victims.
Action: use organization notices and independent evidence before treating a repeated listing as a new attack or assuming the same files are held.
Source: Ransomnews, “Soul and Insomnia share 18 names in ransomware claims”, published 2026-12-23 05:56:10 UTC (2026-12-23 00:56:10 EST), https://ransomnews.com/soul-insomnia-ransomware-claims-2026/

**Just missed the window — ScyllaDB Cloud incident report**
Event date: 2026-12-22 17:06:18 EST (ScyllaDB letter dateModified 22:06:18 UTC), 14 minutes before the window opened. Severity: Not specified by source.
NebuSec's report describes a zero-day SSRF in an internal Jenkins build monitor, bulk credential theft and a second intrusion on Dec 19 using credentials deleted from Jenkins but still valid at their issuers. Review logs from Dec 14 onward and rotate credentials; sources: ScyllaDB letter, https://www.scylladb.com/2026/12/19/scylla-cloud-security-incident/ ; NebuSec report, https://nebusec.ai/research/scylladb-security-incident/ ; THN re-cover published 2026-12-23 05:00:46 EST, https://thehackernews.com/2026/12/scylla-attacker-got-back-in-using.html

## Vulnerabilities and patches

**No new in-window vendor advisories or KEV additions verified.**
CISA KEV remains catalog version 2026.12.22 with 1,863 CVEs, released 2026-12-22 17:44:22 UTC. Apparent Linux kernel, OpenWrt, W3C and PyMilvus stories were re-covers of earlier disclosures and were excluded.
Source: CISA Known Exploited Vulnerabilities JSON, catalog released 2026-12-22 17:44:22 UTC, https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json

## Defensive tools and advisories

**Sola Security publishes a 30-day defensive prioritization plan for agentic attacks — vendor guidance, not a new product release**
Event date: guidance published 2026-12-23 03:08:56 EST (Help Net Security RSS 08:08:56 UTC). Severity: Not specified by source.
Sola Security co-founder and COO Ron Peled recommends connecting existing SIEM, EDR, IAM, SOAR and cloud tools into a coordinated defensive layer, monitoring for machine-speed bursts, and using automated high-confidence, reversible containment such as token revocation, endpoint isolation, IP blocking and restricting vulnerable resources. The plan also calls for external attack-surface hardening, privilege and API-key audits, frequent agentic penetration testing and measurement of mean time to contain.
Why it matters: agentic attacks compress response times, but existing tools can be orchestrated without wholesale replacement; high-impact actions still require human approval.
Action: inventory and lock down exposed assets, audit standing privileges and stale API keys, activate unused high-impact capabilities, and measure mean time to contain.
Source: Help Net Security, “Defending against agentic cyberattacks without replacing your security stack”, published 2026-12-23 08:08:56 UTC (2026-12-23 03:08:56 EST), https://www.helpnetsecurity.com/2026/12/23/sola-security-defending-against-agentic-cyberattacks/

## Coverage notes
- Verified count: 14 qualifying items (1 update on a previously reported event + 13 new items), plus 1 just-missed footnote. Counting unit: one Ivanti update, 11 individual leak-site postings, one Ransomnews research item and one Sola guidance item.
- Ledger dedupe count: 11 event groups suppressed as already reported — ServiceNow, Apple, ShinyHunters, Ivanti's earlier suspension/credential-rotation coverage, Demon Cookies, UK Labour, Airia, Abstract, Node.js JSON.parse, Guitar Center and Erie Indemnity. Repeat just-missed footnotes were not re-listed.
- The new Chesterfield Township Police Department posting was treated as distinct from the previously ledgered Chesterfield Township listing because it is a separate victim page with a different dataset and timestamp.
- Out-of-window re-covers excluded included the Redis update (2026-12-22 15:33 EST), the Linux CVE batch (CVE published 2026-12-22 08:45 EST), W3C/OpenWrt/PyMilvus, Voya/Sompo/Nomad/Dicker/USPS/Yazio, the Google DeepMind blog (2026-12-21) and the existing GHOSTS framework profile.
- Reddit and some search endpoints were rate-limited or unavailable, and MSRC search was under maintenance; the verified items above came from reachable primary sources and security indexes.
