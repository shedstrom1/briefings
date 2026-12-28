# Cybersecurity News Briefing — 2026-12-28 17:20 EST

**Window:** 2026-12-28 12:20 EST → 2026-12-28 17:20 EST (previous fire → helper now; new items only).

## TL;DR

- **CISA added three exploited vulnerabilities to its KEV catalog** in a batch released at 13:50:03 EST: Rocket RTE Web (new to this brief), SonicWall SMA1000 and Six Apart Movable Type (updates to earlier reports). All three have a 2026-12-31 due date.
- **HaloPSA/Halo2Shell gained a newly published CVE in-window:** CVE-2026-160778 was published at 16:25 EST and is rated **CVSS 4.0 9.2 Critical / CVSS 3.1 8.1 High** by VulnCheck. Fixed builds are available; self-hosted customers need to patch and run Halo's new IOC checks.
- **Eleven new ransomware leak-site claims were posted in-window.** They are verified as postings only; the underlying breaches and data claims remain unverified operator claims.
- **No new standalone defensive-tool release was verified in-window.** Several high-profile December 28 stories were pre-window re-covers and were excluded rather than repeated.

## Vulnerabilities and patches

### **CISA KEV addition: Rocket Terminal Emulator Web Edition — CVE-2026-155261**

**Event date:** 2026-12-28 (KEV addition; due 2026-12-31).  
**Severity:** CISA CNA — **CVSS 4.0 6.9 Medium; CVSS 3.1 7.2 High**; NVD assessment not yet provided.

Rocket Software says RTE Web has a missing-authentication flaw that lets a remote, unauthenticated attacker use the application as a proxy to open WebSocket TCP connections to addresses reachable from the vulnerable server, including otherwise unreachable networks and hosts. All 10.* RTE Web versions are affected. Rocket's 2026-12-22 update says RTE Web **10.3.1.5** and WDM **10.3.1.5** fix the vulnerabilities, that exploitation has been reported, and that customers should immediately upgrade, change mainframe credentials stored in sessions, and review access/network logs.

**Why it matters:** this is an unauthenticated network-pivot primitive, not merely a configuration error. The in-window event is the KEV addition; the CVE's original public date (2026-12-16), CVE publication (2026-12-18), and vendor fix update (2026-12-22) predate the window and are not counted as new events.

**Action:** upgrade RTE Web and WDM to 10.3.1.5, rotate stored mainframe credentials, and review logs for unusual connections. Follow CISA's BOD 26-04 guidance for the KEV listing.

**Source:** CISA alert — Release Date December 28, 2026 — https://www.cisa.gov/news-events/alerts/2026/12/28/cisa-adds-three-known-exploited-vulnerabilities-catalog  
**Source:** CISA KEV JSON — catalogVersion 2026.12.28; dateReleased 2026-12-28T18:50:03.3861Z — https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json  
**Source:** NVD — NVD Published Date December 18, 2026; Last Modified December 28, 2026 — https://nvd.nist.gov/vuln/detail/CVE-2026-155261  
**Source:** Rocket Software advisory — UPDATE 12/22/2026 — https://community.rocketsoftware.com/rocket-host-access-24/rocket-te-web-rte-web-and-rocket-web-deployment-manager-wdm-security-vulnerability-36712

### **Update on previously reported: SonicWall SMA1000 — CVE-2026-152654**

**Event date:** 2026-12-28 (KEV addition; due 2026-12-31).  
**Severity:** **CVSS v3 9.8 Critical** (SonicWall PSIRT and NVD/CISA-ADP).

This is an **update on previously reported ledger entry `CVE-2026-152654`** (2026-12-18): CISA has now added the SonicWall SMA1000 management-console REST API authentication bypass to the KEV catalog. The flaw affects SMA1000 models 6210, 7210 and 8200v on firmware 12.4.x; an unauthenticated attacker reaching the management interface can read or change security-relevant configuration and, where SSH is reachable, may take control of the underlying operating system. Fixed firmware is **12.4.3-04052 or higher**.

**Why it matters:** the original advisory and fix predate this window, but the KEV addition is a new material development. It raises the priority for any internet-reachable SMA1000 management interface and makes forensic review important.

**Action:** install 12.4.3-04052 or later; restrict management TCP 8443 and SSH TCP 22 to trusted administrative networks; review logs for unauthenticated management API requests, configuration exports, SSH changes and unfamiliar accounts.

**Source:** CISA alert — Release Date December 28, 2026 — https://www.cisa.gov/news-events/alerts/2026/12/28/cisa-adds-three-known-exploited-vulnerabilities-catalog  
**Source:** CISA KEV filtered entry — Date Added 2026-12-28; Due Date 2026-12-31 — https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-152654  
**Source:** SonicWall PSIRT SNWLID-2026-0024 — First Published and Last Updated 2026-12-17; CVSS v3 9.8 — https://psirt.global.sonicwall.com/vuln-detail/SNWLID-2026-0024  
**Source:** NVD — NVD Published Date December 17, 2026; Last Modified December 28, 2026 — https://nvd.nist.gov/vuln/detail/CVE-2026-152654

### **Update on previously reported: Six Apart Movable Type — CVE-2026-139968**

**Event date:** 2026-12-28 (KEV addition; due 2026-12-31).  
**Severity:** JPCERT/CC — **CVSS 4.0 9.3 Critical; CVSS 3.0 9.8 Critical**.

This is an **update on previously reported ledger entry `CVE-2026-139968-movable-type-exploitation-update`** (2026-12-24): CISA has added the Movable Type Listing Framework code-injection flaw to the KEV catalog. The vulnerability allows a remote, unauthenticated attacker to execute arbitrary Perl code. Six Apart and JVN say attacks have been observed and provide fixed releases **Movable Type 9.3.3, 9.0.13 and 8.8.9**, plus Premium **9.3.3, 9.0.13 and 2.21**. Movable Type 5.1 and later, including EOL versions, are affected.

**Why it matters:** the original disclosure and fixes were pre-window; the KEV addition is the new in-window phase. Unpatched internet-facing admin or Data API endpoints remain an immediate remote-code-execution risk.

**Action:** upgrade to a fixed release. If upgrade is not immediately possible, disable the Data API or restrict `mt.cgi` and `mt-data-api.cgi` to trusted IP addresses, and review access logs for suspicious `mt-data-api.cgi` requests.

**Source:** CISA alert — Release Date December 28, 2026 — https://www.cisa.gov/news-events/alerts/2026/12/28/cisa-adds-three-known-exploited-vulnerabilities-catalog  
**Source:** CISA KEV filtered entry — Date Added 2026-12-28; Due Date 2026-12-31 — https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-139968  
**Source:** JVN#87281170 — Published 2026-12-22; Last Updated 2026-12-24; CVSS 4.0 9.3 and CVSS 3.0 9.8 — https://jvn.jp/en/jp/JVN87281170/  
**Source:** Six Apart release notice — Posted December 22, 2026 — https://movabletype.org/news/2026/12/mt-933-released.html  
**Source:** NVD — NVD Published Date December 23, 2026; Last Modified December 28, 2026 — https://nvd.nist.gov/vuln/detail/CVE-2026-139968

## Attacks and campaigns

### **Update on previously reported: Halo2Shell / HaloPSA — CVE-2026-160778**

**Event date:** 2026-12-28; CVE published at **21:25:22 UTC (16:25:22 EST)**.  
**Severity:** VulnCheck CNA — **CVSS 4.0 9.2 Critical; CVSS 3.1 8.1 High**; NVD assessment not yet provided.

This is an **update on previously reported ledger entry `halo2shell-halopsa`** (2026-12-28 07:20 fire). The original public exploit and the first reported exploitation attempts were pre-window. The new in-window phases are Halo's **18:50 UTC (13:50 EST)** vendor update with detailed IOC/check guidance and the **16:25 EST** publication of CVE-2026-160778 for the anonymous **`/api/kbarticle/vote`** endpoint. That endpoint can process additional actions with permission checks skipped, allowing unauthenticated privileged actions on affected configurations. Affected versions are HaloPSA **before 2.250.115** and beta builds **2.251.0 before 2.264.9**; fixed builds are **2.250.115 (stable)** and **2.264.9 (beta)**.

Halo's 13:50 EST update says hosted instances remain patched with no evidence of compromise found to date, but strongly recommends that self-hosted customers take unpatched instances offline, preserve logs and a database backup before upgrading, run the supplied IOC checks even if already patched, review the SQL Server account's `sysadmin` role, and disable `xp_cmdshell`. Earlier reporting described active exploitation attempts against unpatched self-hosted instances; those earlier observations are not counted as new in-window events.

**Why it matters:** HaloPSA is used by MSPs and IT teams and can hold Microsoft 365, RMM, payment and client credentials. A compromised PSA server can become a pivot into downstream customer environments. Patching alone does not remove an attacker who already gained access, which is why Halo now requires evidence-preservation and compromise checks.

**Action:** take unpatched self-hosted instances offline; upgrade to 2.250.115 or 2.264.9 as appropriate; preserve IIS logs, `SentItems` folders and a database backup before upgrading; run Halo's IOC checks, isolate any affected server and contact Halo Support if compromise is suspected.

**Source:** CVE record — datePublished 2026-12-28T21:25:22.085Z; CVSS 4.0 9.2 and CVSS 3.1 8.1 — https://cveawg.mitre.org/api/cve/CVE-2026-160778  
**Source:** VulnCheck advisory — Date 12/28/2026; Severity critical; CVSS 9.2 — https://www.vulncheck.com/advisories/halopsa-2.250.115-and-beta-2.264.9-missing-authorization-via-knowledge-base-article-vote-in-api-kbarticle-vote  
**Source:** Halo Service Solutions status — update December 28, 2026 6:50PM UTC — https://status.haloservicesolutions.com/  
**Source:** Huntress — Published 2026-12-28; Update #2 12/28 @ 11:20am ET — https://www.huntress.com/blog/halo2shell-halopsa  
**Source:** BleepingComputer — December 28, 2026 2:59 PM EST — https://www.bleepingcomputer.com/news/security/halopsa-urges-self-hosted-users-to-go-offline-amid-zero-day-attacks/

### **Also noted: 11 new leak-site claims (operator claims, unverified)**

Ransomware.live indexes claims made by criminal groups. The following pages were fetched and their UTC discovery timestamps fall inside the window. **These are not independently verified breaches or data-theft confirmations.**

- **Viewit / Play** — discovered 2026-12-28 22:11 UTC — https://www.ransomware.live/id/Vmlld2l0QHBsYXk
- **Televere Systems / Play** — discovered 2026-12-28 22:10 UTC — https://www.ransomware.live/id/VGVsZXZlcmUgU3lzdGVtc0BwbGF5
- **Law Offices EJS / Play** — discovered 2026-12-28 22:10 UTC — https://www.ransomware.live/id/TGF3IE9mZmljZXMgRUpTQHBsYXk
- **Backer Landscaping / Play** — discovered 2026-12-28 22:09 UTC — https://www.ransomware.live/id/QmFja2VyIExhbmRzY2FwaW5nQHBsYXk
- **Advision Development / Play** — discovered 2026-12-28 22:09 UTC — https://www.ransomware.live/id/QWR2aXNpb24gRGV2ZWxvcG1lbnRAcGxheQ
- **Deloitte / Wasp** — discovered 2026-12-28 21:50 UTC; source flags a possible duplicate — https://www.ransomware.live/id/RGVsb2l0dGVAV2FzcA
- **Krka Pharma India / Wasp** — discovered 2026-12-28 21:49 UTC; emerging-group caution — https://www.ransomware.live/id/S3JrYSBQaGFybWEgSW5kaWFAV2FzcA
- **Publications (name as listed) / Ivy Glimmer** — discovered 2026-12-28 21:24 UTC; emerging-group caution — https://www.ransomware.live/id/UHVibGljYXRpb25zQEl2eSBHbGltbWVy
- **stoneridgeinsurance.ca / BrainCipher** — discovered 2026-12-28 21:21 UTC — https://www.ransomware.live/id/c3RvbmVyaWRnZWluc3VyYW5jZS5jYUBCcmFpbkNpcGhlcg
- **Franklin Street / Atlas** — discovered 2026-12-28 19:43 UTC; group claims 40.7 GB and an estimated attack date of 2026-12-25; emerging-group caution — https://www.ransomware.live/id/RnJhbmtsaW4gU3RyZWV0QEF0bGFz
- **Alkeme Insurance Services / Atlas** — discovered 2026-12-28 19:42 UTC; group claims 23.7 GB and an estimated attack date of 2026-12-25; emerging-group caution — https://www.ransomware.live/id/QWxrZW1lIEluc3VyYW5jZSBTZXJ2aWNlc0BBdGxhcw

**Why it matters:** these are leads for victim confirmation and threat monitoring, not proof that the named organizations were breached. The Atlas entries also have estimated attack dates before the window; only their in-window leak-site discovery is counted here.

## Defensive tools and advisories

**No new standalone defensive-tool release was verified in-window.** The actionable advisories are CISA's three-CVE KEV alert and Halo's self-hosted IOC/check guidance described above. Pathbreak Audit, announced earlier on December 28, was already reported in the 07:20 edition and is not repeated.

## Coverage notes

- **Verified count:** 15 units — 4 vulnerability/update items (3 KEV additions: 1 new and 2 updates to earlier reports; 1 HaloPSA update) plus 11 leak-site postings. The CISA alert is one batch announcement covering three CVE units, not three separate alerts. The 11 leak-site items are verified as postings only; their underlying claims are unverified.
- **Ledger dedupe:** 20 distinct candidate events were suppressed as already reported (batches counted once), including repeat `missed:` footnotes: **0**. Suppressed examples include Blackboard, Cacti, Apache ActiveMQ, Vim, Mistral Vibe, Umber Finch, Google cryptanalysis safeguards, Coinbase, Vodafone, Rogers, University of Arizona, PaperCut, CatDV, ScyllaDB, QuickFetch/PartyLine, QS Informatica, Burns & Bynum, GC Biopharma, Geisinger, and the other Movable Type KEV batch.
- **Window exclusions:** Blackboard's latest status update was 08:35 EST (pre-window); University of Arizona's class-delay statement was Sunday evening (pre-window); Starlink/Dishy was presented publicly on 2026-12-27 and its fix dated to March; Swisscom's MT Newswires copy was timestamped 03:21 EST (pre-window), and no in-window primary disclosure was verified; Standard Chartered's outage was explicitly reported as not cybersecurity-related; the Hamburg CCC statement was 2026-12-25 and its article was 12:15 EST; Springer Nature's attack was detected on 2026-12-24; EZTV and Dataflow articles were pre-window; THN's React2Shell, AdalFlow and CryRaster items were pre-window re-covers.
- **KEV reconciliation:** the fetched CISA JSON reported catalogVersion **2026.12.28**, count **1870**, dateReleased **2026-12-28T18:50:03.3861Z**. A filtered check found exactly three records with `dateAdded = 2026-12-28`: CVE-2026-152654, CVE-2026-139968 and CVE-2026-155261.
- **Discovery and limitations:** indexes and multi-angle searches covered BleepingComputer, The Hacker News, SecurityWeek, CISA, The Record, Help Net Security, Dark Reading, CyberScoop, The Register, Reuters, Security Affairs, InfoSecurity Magazine, CybersecurityNews, Ransomware.live/Ransomnews and HN Algolia; 25+ candidates were triaged. Reddit's anonymous feed returned HTTP 404/429, so that lane was unavailable. The React2Shell/Broadcom primary source was not resolved within budget; its THN re-cover was pre-window and was not included. Ransomware.live is a single leak-site aggregator and may contain duplicates or unverified claims.
- **Just missed the window:** no footnotes this run.
