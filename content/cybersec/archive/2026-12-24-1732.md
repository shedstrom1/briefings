# Cybersecurity News Briefing — 2026-12-24 17:21 EST

**Window:** 2026-12-24 12:21 EST → 2026-12-24 17:21 EST (17:21–22:21 UTC; previous completed fire → now; new items only).

**TL;DR**
- **NHG Health and Synapxe disclosed unauthorized access to a CRM system affecting approximately 1.1 million people.** The incident was detected December 22; preliminary findings show three access events in August and September. Exposed data includes names, contact details, NRIC numbers, ages and chronic-disease administrative codes; medical records, credit-card and banking details were in separate systems.
- **Ransomware.live recorded 11 new leak-site postings in the window** across Eclipse, Vexy Ransomware, Interlock, Falcon, Qilin and Whitearmor. These are unverified criminal-group claims, not confirmed breaches.
- **No new verified in-window vulnerability, urgent patch or KEV addition was found.** CISA's KEV catalog remained version 2026.12.23 (1,867 entries).

## Attacks and campaigns

**NHG Health/Synapxe CRM breach exposes approximately 1.1 million people's administrative data**  
**Event date:** December 24, 2026 (public disclosure; detected December 22). **Severity:** Not specified by source.  
NHG Health and Synapxe said preliminary findings showed unauthorized access on three occasions in August and September 2026 through a vendor service supporting customer-experience surveys, with misuse of a session key. The affected CRM was hosted in an external cloud environment physically separated from critical healthcare systems; patient medical records, credit-card details and banking details were not accessed. NHG disabled the affected account and took surveys offline; Singapore's health minister said investigators had found no evidence of data modification or exfiltration and no ransom demand, while AI use remained only a suspicion.
**Why it matters:** NRIC numbers combined with contact details and chronic-disease administrative codes can enable identity fraud and sensitive health inference even without clinical records. The session-key and third-party survey path also shows why administrative systems connected to healthcare operations need the same monitoring as patient systems.
**Action:** NHG advises affected people to watch for identity fraud and phishing, verify unexpected contacts through official channels, and not click suspicious links or share passwords or one-time codes.
**Sources:** NHG Health, “Cybersecurity Incident Involving Customer Relationship Management System,” December 24, 2026 (time not published) — https://www.nhghealth.com.sg/news/CybersecurityIncidentInvolvingCustomerRelationshipManagementSystem  
BleepingComputer, “Singapore healthcare data breach impacts 1.1 million people,” December 24, 2026 3:35 PM EST — https://www.bleepingcomputer.com/news/security/singapore-healthcare-data-breach-impacts-11-million-people/  
AsiaOne, “About 1.1m people affected in NHG Health customer system cyber breach,” December 24, 2026 5:10 PM EST — https://www.asiaone.com/singapore/nhg-data-breach

**Eleven new ransomware leak-site postings; claims remain unverified**  
**Event date:** December 24, 2026, 17:22–21:04 UTC (12:22–16:04 EST). **Severity:** Not specified by source.  
Ransomware.live recorded six operator groups with 11 postings in the window: Eclipse (Adient US LLC, Shanghai Yutian Guanjia Technology/"Mobitech", Carolina Warehousing LLC, ALANOD GmbH & Co. KG and Podt Alplain Group), Vexy Ransomware (TUS Network and Regard Caméra), Interlock (DeQueen Public School), Falcon (Conduent Incorporated), Qilin (Canadian Fruit & Produce), and Whitearmor (Erotikk1.no). The individual pages carry UTC discovery times from 17:22 through 21:04. Specific claims include approximately 415 GB for Adient's HR/payroll and AscentDB estate, 20.02 GiB for TUS Network, 5.66 GiB for Regard Caméra, and full cPanel/database access for Erotikk1.no; these are the groups' assertions, and Ransomware.live expressly says the listings are unverified and do not establish that an organization was breached.
**Why it matters:** If substantiated, the claims would affect manufacturing, logistics, education, professional services, retail and food production, including HR/payroll and student data. No independent victim confirmation or second-outlet coverage was found in this pass.
**Action:** Affected organizations can request review or takedown through Ransomware.live; no victim-confirmed remediation action was published.
**Sources:**
- Eclipse: Adient US LLC (18:23 UTC) — https://www.ransomware.live/id/QWRpZW50IFVTIExMQ0BFY2xpcHNl ; Shanghai Yutian Guanjia Technology ("Mobitech") (18:23 UTC) — https://www.ransomware.live/id/U2hhbmdoYWkgWXV0aWFuIEd1YW5qaWEgVGVjaG5vbG9neSAoIk1vYml0ZWNoIilARWNsaXBzZQ== ; Carolina Warehousing LLC (18:22 UTC) — https://www.ransomware.live/id/Q2Fyb2xpbmEgV2FyZWhvdXNpbmcgTExDQEVjbGlwc2U ; ALANOD GmbH & Co. KG (18:22 UTC) — https://www.ransomware.live/id/QUxBTk9EIEdtYkggJiBDby4gS0dARWNsaXBzZQ ; Podt Alplain Group (18:21 UTC) — https://www.ransomware.live/id/UG9kdCBBbHBsYWluIEdyb3VwQEVjbGlwc2U
- Vexy Ransomware: TUS Network (18:31 UTC) — https://www.ransomware.live/id/VFVTIE5ldHdvcmtAVmV4eSBSYW5zb213YXJl ; Regard Caméra (18:32 UTC) — https://www.ransomware.live/id/UmVnYXJkIENhbcOpcmFAVmV4eSBSYW5zb213YXJl
- Interlock: DeQueen Public School (18:10 UTC) — https://www.ransomware.live/id/RGVRdWVlbiBQdWJsaWMgU2Nob29sQGludGVybG9jaw
- Falcon: Conduent Incorporated (17:22 UTC) — https://www.ransomware.live/id/Q29uZHVlbnQgSW5jb3Jwb3JhdGVkQEZhbGNvbg
- Qilin: Canadian Fruit & Produce (20:14 UTC) — https://www.ransomware.live/id/Q2FuYWRpYW4gRnJ1aXQgJiBQcm9kdWNlQHFpbGlu
- Whitearmor: Erotikk1.no (21:04 UTC) — https://www.ransomware.live/id/RXJvdGlrazEubm9AV2hpdGVhcm1vcg==

### Just missed the window
- **ARTEX campaign against U.S. government networks (pre-window; not counted as a new item):** SOCRadar's campaign tracker is dated December 23, 2026, and CyberScoop describes the research as published Wednesday. The in-window CyberScoop (December 24, 2026 1:55 PM EST) and The Register (2:24 PM EST) articles are therefore treated as re-covers. Sources: SOCRadar, “ARTEX Agents Against U.S. Government Networks,” December 23, 2026 — https://socradar.io/free-tools/campaigns/2077 ; CyberScoop, “Exposed servers reveal how AI agents are going after the US government,” December 24, 2026 18:55:23 UTC — https://cyberscoop.com/exposed-servers-artex-ai-agents-target-us-government-defense-suppliers/ ; The Register, “ARTEX agents posed as an Air Force colonel to self-register on a DoD platform,” December 24, 2026 19:24:22 UTC — https://www.theregister.com/security/2026/12/24/artex-agents-posed-as-an-air-force-colonel-to-self-register-on-a-dod-platform/5318429

## Vulnerabilities and patches
No new verified in-window vulnerability, urgent patch or KEV addition was found. CISA's KEV JSON remained **catalogVersion 2026.12.23**, released **2026-12-23 17:48:01 UTC**, with **1,867 entries**; the CISA advisories index showed no newer alert.

## Defensive tools and advisories
No new verified in-window defensive-tool release or vendor advisory was found. In-window re-covers of older documents and previously reported incidents were excluded.

## Coverage notes
- **Verified new items:** 7 event groups comprising 12 underlying disclosures/postings: 1 NHG Health disclosure and 6 ransomware operator groups containing 11 postings. The NHG disclosure is vendor-confirmed; the 11 ransomware postings are unverified operator claims.
- **Ledger dedupe:** 15 candidate groups suppressed as already reported, including repeat “Just missed” footnotes: PaperCut; Movable Type; PartyLine/QuickFetch; CEO SIM swap; AI-insurer analysis; Redwire; Booba Project; Event USA/GKSS/redacted; Quantum CatDV; ScyllaDB; ServiceNow; Apple MobileBackup; Ivanti ITSM; Australian agency shutdowns; ShinyHunters indictment.
- **Pre-window/re-cover exclusions:** KFC Japan, Microsoft SMB, MongoDB, Trellix HX, OSS Scanner, Pentagon cyber strategy, AI task-force memo, Hugging Face repository research (JFrog dated December 23; activity December 20), and other older incidents. The ARTEX item above is the sole new “Just missed” footnote and is not included in the verified count.
- **Window boundaries:** Conduent at 17:22 UTC is inside this window; Redwire, Booba Project, Event USA, GKSS and the redacted SilentRansomGroup posting preceded the opening and were already ledgered.
- **Discovery and limitations:** More than 25 candidates across at least 10 outlets were triaged, including BleepingComputer, The Hacker News, SecurityWeek, Help Net Security, The Record, CyberScoop, Dark Reading, The Register, Techmeme, HN, CISA, Ransomware.live and SOCRadar. Reddit anonymous feeds returned HTTP 404/429; Security Affairs was blocked; HN's retrieved in-window results yielded no additional verified security item. A guessed CyberScoop Pentagon URL and a SOCRadar DigiCert slug returned 404 and were not chased.
