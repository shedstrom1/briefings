# Cybersecurity News Briefing — 22 December 2026, 07:20 EST

Window: 2026-12-21 17:20 EST → 2026-12-22 07:20 EST (previous fire → now; new items only).

## TL;DR

- **Ivanti ITSM cloud remains offline.** New in-window reporting adds that disaster-recovery failover is not an option and that geographic restrictions may lock Neurons agents in Singapore, Beijing, Hong Kong and Shanghai; stolen integration credentials were used against customer Microsoft environments.
- **Fourteen new ransomware leak-site postings** appeared in the window, concentrated in healthcare, legal and manufacturing. These are operator claims, not confirmed breaches.
- **No new in-window vulnerability/patch or defensive-tool release was verified.** Several high-profile items were pre-window or already in the ledger.
- **Just missed:** PopSQL/Tiger Cloud's detailed incident update was posted at 17:18 EST, two minutes before the window opened.

## Vulnerabilities and patches

No new in-window vulnerability or urgent-patch disclosures were verified.

## Attacks and campaigns

### **Update on previously reported: Ivanti ITSM cloud suspension (`ivanti-itsm-suspension`)**

**Event date:** Original activity began 17 December; the cloud suspension occurred 20–21 December. New containment-impact reporting was published 22 December at 06:26 EST.

Ivanti says attackers accessed a database of customer integration credentials and used them against a limited number of customer environments. The Register reports that disaster-recovery infrastructure cannot be used because of the attack's nature, and that geographic IP restrictions may also lock Neurons agents in Singapore, Beijing, Hong Kong and Shanghai. SecurityWeek says at least one customer environment was compromised; Ivanti says only a handful of customers may have had data affected and has contacted them.

**Why it matters:** Trusted third-party application credentials can authenticate without a user password or MFA prompt, allowing reconnaissance, mailbox searches and persistence. Patching alone does not remove access already granted to a service principal.

**Action:** Rotate potentially exposed secrets, review service-principal sign-ins and Microsoft Graph activity from 17 December onward, check for unauthorized credential additions, disable Anonymous User functionality and preserve sign-in/audit logs. Severity: **Not specified by source**.

**Sources:**
- Ivanti Cloud Status, ITSM incident updates through 2026-12-22 10:07 UTC (05:07 EST): https://status.ivanti.com/
- The Register, “Ivanti down and out: Pulls IT service management cloud offline after AI-powered attack,” published 2026-12-22 11:26 UTC (06:26 EST): https://www.theregister.com/security/2026/12/22/ivanti-down-and-out-pulls-it-service-management-cloud-offline-after-ai-powered-attack/5318108
- SecurityWeek, “Ivanti Halts ITSM Cloud in Response to AI-Assisted Cyberattack,” published 2026-12-22 04:44 ET: https://www.securityweek.com/ivanti-halts-itsm-cloud-in-response-to-ai-assisted-cyberattack/
- BleepingComputer, “Ivanti shuts down ITSM cloud services after AI-driven cyberattack,” published 2026-12-22 06:11 ET: https://www.bleepingcomputer.com/news/security/ivanti-suspends-itsm-cloud-environments-after-ai-powered-cyberattack/
- Context (pre-window): Microsoft Threat Intelligence, Storm-3429 post, 2026-12-21 22:10:15 UTC (17:10:15 EST): https://x.com/MsftSecIntel/status/2135135786915807389

### **Ransomware leak-site postings: 14 new claims in the window**

**Event dates:** 2026-12-21 17:21 EST through 2026-12-22 04:17 EST.

Ransomware.live's timestamped list contains 14 new postings after three backdated or re-listed entries were excluded. The postings span healthcare, legal, manufacturing and technology targets and are attributed to Dark Project, Vortex, Qilin, Obsoft, Redwire, INC Ransom, Space Bears, Spirals, Rhysida, RunSomeWares and Morpheus. These are operator claims, not independently confirmed attacks.

**Why it matters:** Leak-site activity can precede victim confirmation, but the claims also show continued extortion pressure on healthcare, legal and industrial organizations. A listing alone does not establish data theft or compromise.

**Action:** Monitor for victim or regulator confirmation; if an organization is notified, rotate exposed credentials and review relevant logs. Severity: **Not specified by source**.

| ET timestamp | Victim | Operator |
|---|---|---|
| 2026-12-21 17:21 EST | Pioneer Drive Baptist Church | Dark Project |
| 2026-12-21 17:36 EST | TAKKION | Vortex |
| 2026-12-21 20:13 EST | ITS InfoCom | Qilin |
| 2026-12-21 20:14 EST | Advanced Communications and Electronics | Qilin |
| 2026-12-21 21:54 EST | Company #9 | Obsoft |
| 2026-12-21 22:00 EST | Crowell & Moring | Redwire |
| 2026-12-21 22:01 EST | Medcare Redwire | Redwire |
| 2026-12-21 22:13 EST | L & Co PLT | INC Ransom |
| 2026-12-21 22:18 EST | Athena Care Homes (UK) Limited | Space Bears |
| 2026-12-21 22:19 EST | Hallmark Luxury Care Homes | Space Bears |
| 2026-12-21 23:00 EST | MediCard \| AIA | Spirals |
| 2026-12-22 03:44 EST | DOMAR Construction & Development Ltd | Rhysida |
| 2026-12-22 03:58 EST | Anderson Industrial Engines Co., Inc. | RunSomeWares |
| 2026-12-22 04:17 EST | Bay Area Community Health | Morpheus |

**Sources:**
- Ransomware.live, “Latest victims” (timestamped entries; times shown in UTC): https://www.ransomware.live/
- Ransomnews, “Ransomware attacks today: 66 victims listed, 22 Dec 2026,” as of 2026-12-22 12:15 UTC: https://ransomnews.com/ransomware-attacks-today/
- Group pages checked for discovery dates: https://www.ransomware.live/group/Qilin , https://www.ransomware.live/group/Dark%20Project , https://www.ransomware.live/group/Vortex , https://www.ransomware.live/group/Redwire , https://www.ransomware.live/group/spacebears , https://www.ransomware.live/group/Morpheus

## Defensive tools and advisories

No new defensive-tool release was verified in the window. The nlip-depsguard paper was submitted 14 December and its repository was pushed 19 December; RedAmon's Help Net Security article was published 21 December at 06:30 UTC, so both are pre-window.

## Just missed the window

### **PopSQL/Tiger Cloud security incident — detailed update at 17:18 EST, two minutes before the window**

**Event date:** Incident identified 20 December; detailed status update posted 2026-12-21 22:18 UTC (17:18 EST).

An unauthorized party created accounts using email addresses on a corporate domain, escalated privileges and accessed PopSQL's production environment. Between approximately 00:45 and 08:00 UTC on 20 December, it decrypted certain saved database credentials and AI provider API keys; integration tokens and saved queries were also exposed. A later update at 2026-12-22 00:43 UTC does not make the original disclosure in-window.

**Why it matters:** Saved AI-provider keys and database credentials can enable LLMjacking and access to customer data or cloud resources. The incident also shows why integration tokens need rotation even when no successful misuse is confirmed.

**Action:** Rotate saved credentials, revoke third-party access, rotate Tiger Cloud database credentials, review logs from 19 December onward and be alert to phishing. Severity: **Not specified by source**.

**Source:** PopSQL status, updates at 2026-12-21 22:18 UTC and 2026-12-22 00:43 UTC: https://popsqlstatus.com

## Coverage notes

- **Verified count:** 15 in-window reportable events (1 update on a previously reported incident + 14 new leak-site postings), plus 1 just-missed footnote. The 14 postings are verified as postings, not as confirmed breaches.
- **Ledger dedupe:** 17 candidates were suppressed as already reported, including repeat “Just missed” footnotes.
- **Backdated/re-listed exclusions:** Castle Biosciences (prior Vortex listing on 17 November), Seneca Insurance (November attack/listing) and Bayawan City (17 December victim date) were not counted as new.
- **Pre-window exclusions:** OpenWrt 25.12.7 (GitHub published 2026-12-21 02:14 UTC), ClickDimensions (pre-window status/Huntress disclosure), Yazio (original disclosure 2 December), IKEA Finland (page dated 19 December), HMRC (ICO action 18 December), Kaspersky Coruna/DarkSword (published 2026-12-21 17:45 UTC), nlip-depsguard (paper 14 December/repository pushed 19 December), RedAmon (published 2026-12-21 06:30 UTC), and Hunt.io's defense-supplier report (pre-window; The Record coverage fell after the 12:20 UTC cutoff).
- **Coverage limitations:** Reddit's anonymous feed returned HTTP 404 after the fallback attempt; no Reddit items were verified. The HN Algolia river was checked. CISA's advisories index showed no new entries after 18 December. Some sources were date-only or published after the cutoff and were excluded rather than stretched into the window.
