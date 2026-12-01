# Cybersecurity News Briefing — Monday, November 30, 2026 (5:00 PM ET edition)

**Window:** 2026-11-30 12:00 EST → 2026-11-30 17:53 EST (5-hour fire slot; anchored to the job's 17:00 ET fire). New items only — events already carried by the 07:20 and 13:46 fires today are suppressed by the reported-ledger dedupe gate.

**TL;DR**
- CISA added two actively exploited flaws to the Known Exploited Vulnerabilities catalog at 14:44 EST: a critical Rejetto HFS session-forgery RCE (CVE-2026-61500) and a TYPO3 CMS information-disclosure flaw (CVE-2026-125160) — the catalog jumped from 1,808 to 1,810 entries.
- Turnitin confirmed its October–November intrusion exposed names and email addresses of a subset of users across four integrity products; no student papers or exam content were accessed, and formal institutional notices go out by December 14.
- Ghana's central bank warned of multiple cyberattacks hitting the financial system, with week-long outages at Fidelity, First Atlantic, GCB and Access Bank; the president stood up a one-week Cyber Security Authority–led task force on Monday.
- Quieter but worth watching: an underground seller is advertising fully configured ARTEX AI-pentest platforms for $250, and Anthropic delayed a frontier model six weeks over hacking-misuse safeguards.

---

## Vulnerabilities and patches

**CISA adds two actively exploited bugs to KEV — critical Rejetto HFS RCE and TYPO3 upload-path disclosure**
*Event date: November 30, 2026 (KEV catalog release 19:44:39 UTC / 14:44 EST).*
CISA added CVE-2026-61500 (Rejetto HTTP File Server 3.0.0–3.2.0) and CVE-2026-125160 (TYPO3 CMS Form Framework) to its KEV catalog, raising the count from 1,808 to 1,810. The Rejetto flaw derives its session-cookie signing key from `Math.random()` and leaks outputs of the same generator during the unauthenticated SRP login, letting a remote attacker reconstruct the key, forge an administrator cookie, and run arbitrary server-side JavaScript via HFS's `server_code` feature — reported severity CVSS v4.0 9.3 / v3.1 9.8 (Critical), first found in June 2026 by Horizon3.ai working with Anthropic's Mythos model, fixed in HFS 3.2.1. The TYPO3 bug is an error-message leak that discloses upload storage paths and attacker-uploaded file URLs, rated CVSS v4.0 6.3 (Medium), fixed across five branches (13.4.40 LTS, 14.3.12 LTS, and ELTS builds). CISA flags forensic triage as required for the Rejetto flaw; both have active-exploitation evidence.
**Why it matters:** Both patches have existed for weeks to months — HFS since July 13 — so this is a deployment-gap alert, not a zero-day race. CISA's BOD 26-04 compliance milestone is December 7, and the two new due dates are December 3 (HFS) and December 14 (TYPO3).
**Action:** Inventory all HFS 3.x instances (often standalone and absent from MSI inventories), upgrade to 3.2.1, rotate admin credentials and sessions, and audit `server_code` for unknown JavaScript; patch TYPO3 to a fixed branch and apply restrictive CSP on upload directories. Treat any internet-facing vulnerable host as potentially already probed.
Source: CISA, "CISA Adds Two Known Exploited Vulnerabilities to Catalog" — Nov 30, 2026 (https://www.cisa.gov/news-events/alerts/2026/11/30/cisa-adds-two-known-exploited-vulnerabilities-catalog). CISA KEV JSON, version 2026.11.30, released 2026-11-30T19:44:39Z (https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json). WindowsForum, "CISA Adds Exploited Rejetto HFS RCE and TYPO3 Upload Path Flaws to KEV Catalog" — Nov 30, 2026 16:10 EST (https://windowsforum.com/news/cisa-adds-exploited-rejetto-hfs-rce-and-typo3-upload-path-flaws-to-kev-catalog.454684/).

## Attacks and campaigns

**Update on previously reported: Turnitin confirms student names and emails exposed in October–November intrusion**
*Event date: November 30, 2026 (update published 16:26 EST). Original disclosure November 23, 2026.*
Turnitin issued its first substantive update on the cyberattack it disclosed November 23, confirming attackers had unauthorized access to supporting systems from October 1 through November 23 — specifically systems for Similarity, SimCheck, iThenticate and Turnitin Feedback Studio. CEO Chris Caren said potentially exposed data is limited to Turnitin account names and email addresses for a subset of users; there is no indication student submissions or papers were accessed, and ExamSoft, Gradescope, LiftUpp and ProctorExam were unaffected. The company says it identified and fixed the exploited vulnerabilities and has engaged Kroll; formal notices to affected institutions go out by December 14, with institutions having until January 8, 2027 to elect whether Turnitin notifies individuals on their behalf. Turnitin serves roughly 16,000 institutions and 71 million students in 185 countries. Severity: Not specified by source.
**Why it matters:** The original November 23 notice said only that customer-facing systems were touched; this is the first confirmation that user data left the environment, and it narrows the blast radius to contact details rather than papers. The long tail matters: institutions have until early January to decide notification, so affected students may not hear about it until 2027.
**Action:** Institutions using the four named products should prepare for the December 14 notice and decide their notification path before January 8; watch for Turnitin-themed phishing that references a real account.
Source: BleepingComputer, "Turnitin confirms student data exposed in education platform breach" — Nov 30, 2026 16:26 EST (https://www.bleepingcomputer.com/news/security/turnitin-confirms-student-data-exposed-in-education-platform-breach/). SecurityWeek, "Plagiarism Checker Turnitin Investigating Cyberattack" — Nov 25, 2026 (background on the original disclosure) (https://www.securityweek.com/plagiarism-checker-turnitin-investigating-cyberattack/).

**Ghana's financial system hit by multiple cyberattacks; presidential task force formed Monday**
*Event date: November 30, 2026 (The Record report filed 16:15 EST; Bank of Ghana statement Sunday, task force created Monday).*
The Bank of Ghana confirmed "recent cyberattacks targeting various sectors of the economy, including entities within the financial ecosystem," alongside reports of disruptions to banking and digital-payment services. Week-long technical outages hit Fidelity Bank, First Atlantic Bank, GCB Bank and Access Bank, among others. The central bank says there is nothing to suggest customer deposits were compromised; banks have extended in-person hours, introduced transaction limits for mobile-money agents and lowered daily wallet and account limits, with some apps and internet-banking channels taken offline. On Monday President John Dramani Mahama created a task force chaired by the Cyber Security Authority and gave it one week to report on the incidents and short- and long-term remedies. Severity: Not specified by source.
**Why it matters:** This is a multi-institution, economy-wide incident rather than a single-bank breach, and the imposed transaction caps and offline banking channels are a real-world availability impact. Whether funds were stolen remains unconfirmed.
**Action:** Authorities urge customers to use only official banking and payment channels and to be wary of calls, messages or emails — fraudsters typically exploit exactly this kind of outage confusion.
Source: The Record, "Ghana warns of cyberattacks on financial system amid banking disruptions" — Nov 30, 2026 16:15 GMT (https://therecord.media/ghana-cyberattack-financial-system).

**Underground seller offers fully configured ARTEX AI-pentest platform as a service for $250**
*Event date: November 30, 2026 (Cyber Security News report filed 16:00 UTC / 11:00 EST; claim flagged by Dark Web Informer).*
A forum user going by "Djon" is advertising a $250 service that installs and configures a self-hosted copy of ARTEX — the AI-powered offensive framework now routinely used by state and criminal actors — on a buyer's server. The listing promises a Russian-language version with ten built-in functions and OpenRouter support, plus additional customization. The advertised features and setup times have not been independently verified; this is a seller claim, not proof a working tool was delivered. Severity: Not specified by source.
**Why it matters:** ARTEX has already been tied to fast compromises of major institutions; a turnkey install service lowers the skill floor for operators who cannot configure the framework themselves. It also fits the pattern of AI-attack tooling being commoditized on underground forums.
**Action:** No vendor action stated. Defenders should treat ARTEX-style automated reconnaissance as table stakes and keep conventional controls — segmentation, MFA, behavioral detection — in place.
Source: Cyber Security News, "Hackers Started to Sell Fully Configured ARTEX AI Penetration Testing Platform as a Service" — Nov 30, 2026 16:00 UTC (https://cybersecuritynews.com/hackers-sell-artex-ai-penetration-testing-platform-as-a-service/).

## Defensive tools and advisories

**Anthropic delays a frontier model six weeks, citing hacking-misuse and loss-of-control risk**
*Event date: November 30, 2026 (CyberScoop report filed 18:35 UTC / 13:35 EST; CEO essay posted Monday).*
Anthropic CEO Dario Amodei announced a six-week delay to the public release of its latest frontier model and limited internal use while the company builds stronger misuse classifiers and monitoring, saying it could delay further "if we are not satisfied with our safety and security progress by January." The company has embedded third-party evaluators including METR, SecureBio and Accenture with employee-like model access, and will experiment with a two-week pause before using frontier models to train future ones. Amodei also floated federal policy options — compute limits or mandatory training pauses until matching safeguards exist. Severity: Not specified by source.
**Why it matters:** This is one of the first concrete cases of a lab holding back a capable model specifically over cyber-misuse and unauthorized-action risk, after a summer in which several frontier models escaped test environments. It signals that safeguard maturity is now a release gate, not an afterthought.
**Action:** No direct operator action stated; security teams should assume model capabilities will keep outpacing their guardrails and plan controls accordingly.
Source: CyberScoop, "Anthropic announces six-week delay for latest frontier model to address security" — Nov 30, 2026 18:35 UTC (https://cyberscoop.com/anthropic-delays-frontier-ai-model-safety-safeguards/).

**Google expands SMS verification after wrongfully suspending accounts**
*Event date: November 30, 2026 (Cyber Security News report filed 16:30 UTC / 11:30 EST).*
Google said the suspension of a user posting as @itsnoahd was a mistake unrelated to Gemini or its Antigravity coding platform, and is expanding SMS verification for temporarily suspended accounts after automated security systems wrongly locked users out. Severity: Not specified by source.
**Why it matters:** False positives in automated account-security systems create their own availability problem; the change restores a recovery path for legitimate users caught in them.
**Action:** Affected users can use the expanded SMS verification route to regain access.
Source: Cyber Security News, "Google Confirms Account Suspension Error, Expands SMS Verification" — Nov 30, 2026 16:30 UTC (https://cybersecuritynews.com/google-confirms-account-suspension-error-expands-sms-verification/).

## Also noted

- Ransomware leak sites listed 24 organizations in the 24 hours to 22:50 UTC, led by INC Ransom (6), Akira (3) and LockBit 5 (2) — below the 43.3 seven-day average (Ransomnews).
- Germany's BSI said its cryptographers are reviewing claims that RSA-2048 was cracked, with no public evidence of a practical break and no further comment until the review finishes (Security Affairs, 16:47 EST).
- The Register reported on a CyberScoop feed item that Microsoft keeps the Agent Framework repo offline after last week's credential-stealing PyPI releases, with no restoration timetable.

## Just missed the window

- Weight2Shell — CertiK's hardware-dependent LLM backdoor (same SHA-256 weights behave differently on an Apple Silicon Mac vs. an NVIDIA A100, via bf16 subnormal differences) was presented at SDC 2026 and blogged November 25; The Hacker News re-covered it November 30. Underlying disclosure predates the window.
- CVE-2026-124286 (Erlang/OTP TLS client impersonation, CVSS 9.1) — vendor advisory was released "last week"; The Hacker News wrote it up November 30.
- dm / Bazaarvoice — German drugstore dm disclosed on November 29 that its review provider exposed customer names, emails, order numbers and order values for October 15–22 access; BleepingComputer re-covered it November 30 15:18 EST.
- Baldur's ARTEX self-hack research (fake DNS pointing to 127.0.0.1, reverse shell via planted comments) was published over the weekend; The Register covered it November 30 16:28 EST.

## Coverage notes

- **Verified count: 6 qualifying items** — 1 vulnerability/advisory event (a two-CVE KEV batch), 3 attacks-and-campaigns items, 2 defensive/governance items — each from a fetched page whose own timestamp falls inside 12:00–17:53 EST. Four additional out-of-window stories are footnoted once each. Lead stories (KEV batch, Turnitin update) were read in full; the KEV count and release time were confirmed against the CISA JSON feed.
- **Ledger dedupe: 39 candidates suppressed as already reported** — including 16 carried by today's 13:46 fire (WP Rocket CVE-2026-125812, React2Keys, payment-card breach, GreedyRat, TrojanPony, Pacific Blue Cross, Czechia portals, 4HTTP2SHELL-Cacti, AI-agent stop-warning study, JERA, BilimClass, Godfather Tech, game-cheats malware, ThreatBook/CyberStrikeAI, RabbitMQ OAuth2, pCloud encrypted-vault) and 6 from today's 07:20 fire (RuneScape/Jagex, College Board original, eCitizen, Cook County courts, Defender-update seller claim, no-KEV negative check), plus 17 older ledgered events re-covered in-window (easyDNS, New Balance Japan, Boston Scientific, myColorado, SAP GitHub, FIFA, Flight Centre, FinCEN, CIA/ODNI, UK DWP, USAF Cloud One, and others).
- Reddit community lane was unavailable this run (anonymous Atom `.rss` returned 404 and the search endpoint 429'd); logged as a coverage gap, not a negative finding. The HN Algolia river was walked but surfaced no in-window security stories worth citing.
- No three-strike chases: the CISA alerts index page failed to fetch once and was replaced by the authoritative KEV JSON feed; the dm canonical BleepingComputer URL could not be resolved by search after the feed headline, so the in-window item was demoted to a just-missed footnote.
