# Cybersecurity News Briefing — Catch-up Retry (2026-12-24 09:36 EST)

**Window:** 2026-12-23 17:20 EST → 2026-12-24 09:36 EST (previous fire → now; new-items-only). This is a catch-up retry for the missed 2026-12-24 07:20 edition.

**TL;DR**
- **PaperCut NG/MF:** PaperCut says AI-assisted, multi-step attacks are targeting internet-facing servers; fixes 26.0.8/25.0.15 are scheduled for December 28 at 23:00 UTC, so interim isolation is essential.
- **Movable Type:** Six Apart added a December 24 exploitation warning for CVE-2026-139968 (CVSS v4.0 9.3 Critical; CVSS v3.0 9.8 Critical), a remote unauthenticated Perl code-injection flaw.
- **PartyLine/QuickFetch:** The previously reported WebRTC card-skimming operation has expanded to 300+ payment pages in eight countries, including government and social-service portals.
- **Also noted:** A CEO's business phone number was moved to an attacker's SIM through carrier social engineering; insurers remain divided on whether AI-driven vulnerability discovery will produce more breaches.

## Vulnerabilities and patches

**PaperCut NG/MF servers targeted in AI-assisted zero-day attacks**  
**Event date:** December 24, 2026 (vendor advisory; BleepingComputer 08:02 EST). **Severity:** Not specified by source — PaperCut disclosed no CVE or CVSS.
PaperCut says "complex AI generated multi-step attacks" are being developed and used, and that it is aware of targeted exploitation of internet-facing NG and MF servers. Recently released 26.0.7 and 25.0.14 are affected; fixes 26.0.8 and 25.0.15 are scheduled for December 28 at 23:00 UTC. Versions 24 and earlier cannot be backported; PaperCut Hive, Pocket, Mobility Print and Print Deploy are not impacted.
**Why it matters:** PaperCut says automated bots can reverse-engineer and weaponize fixes within 24–48 hours, so waiting for the scheduled release leaves exposed print servers vulnerable.
**Action:** Block all internet access to PaperCut NG/MF servers, check for rogue admins, unexpected configuration/plugin changes, missing logs and suspicious outbound connections, and prepare to apply updates immediately. If compromise is suspected, activate incident response and wipe/rebuild from clean backups.
**Source:** BleepingComputer, “PaperCut NG, MF servers targeted in AI-assisted zero-day attacks,” December 24, 2026 08:02 EST — https://www.bleepingcomputer.com/news/security/papercut-ng-mf-servers-targeted-in-ai-assisted-zero-day-attacks/

**Update on previously reported Movable Type KEV batch: new exploitation of CVE-2026-139968**  
**Event date:** December 24, 2026 15:00 JST (01:00 EST) vendor addendum; JVN last updated December 24. **Severity:** CVSS v4.0 9.3 Critical; CVSS v3.0 9.8 Critical (CVE record).
Six Apart says attacks have now been observed for CVE-2026-139968, a code-injection flaw that lets a remote unauthenticated attacker execute arbitrary Perl code. JVN's update history confirms that exploitation information for this CVE was added on December 24. Fixes are in Movable Type 9.3.3, 9.0.13 and 8.8.9, and Movable Type Premium 9.3.3, 9.0.13 and 2.21; this is an update on the previously reported Movable Type KEV batch, not a new unrelated event. The CVE record itself was published December 23, but the December 24 exploitation addendum is the new development.
**Why it matters:** The flaw is remotely exploitable without authentication when the Admin Panel or Data API is internet-accessible, and EOL Movable Type 5.1+ versions are also affected.
**Action:** Upgrade immediately, or disable the Data API and restrict `mt.cgi` and `mt-data-api.cgi` to trusted IP addresses; review access logs for suspicious requests.
**Sources:** Six Apart, Movable Type security update addendum, December 24, 2026 15:00 JST — https://www.sixapart.jp/movabletype/news/2026/12/22-1100.html ; JVN#87281170, last updated December 24, 2026 — https://jvn.jp/en/jp/JVN87281170/ ; SecurityWeek, “Three Movable Type Vulnerabilities Exploited in Attacks,” December 24, 2026 07:25 ET — https://www.securityweek.com/three-movable-type-vulnerabilities-exploited-in-attacks/ ; CVE record — https://cveawg.mitre.org/api/cve/CVE-2026-139968

## Attacks and campaigns

**Update on previously reported QuickFetch/WebRTC skimming: PartyLine expands to 300+ payment pages**  
**Event date:** December 24, 2026 09:09 EST (The Hacker News); Guardio Labs lists the PartyLine report on December 24. **Severity:** Not specified by source.
Guardio and The Hacker News describe PartyLine as a loader on more than 300 payment pages in eight countries, including parking-fine, utility-bill, county-property-tax, social-security, prison-phone-credit, ticketing and furniture-store portals. The loader uses WebRTC over UDP port 40000 to deliver a skimmer that can capture card number, expiry, CVV and personal details; Guardio recorded 1.69 million loader requests from November 10 to December 18. This is a material expansion of the previously reported QuickFetch/WebRTC skimming activity, not a new unrelated event.
**Why it matters:** Government and payment portals are high-value targets, and WebRTC delivery can evade HTTP-only monitoring and broad CSP rules.
**Action:** Search for the injector, review hosted libraries and scripts, monitor WebRTC connections, pin and verify dependencies, avoid broad CSP permissions and restrict dynamic code execution.
**Sources:** The Hacker News, “Hackers Plant Card-Skimming Loaders on 300+ Payment Pages, Including Tax and Social Security Portals,” December 24, 2026 09:09:37 EST — https://thehackernews.com/2026/12/hackers-plant-card-skimming-loaders-on.html ; Sansec, “QuickFetch supply chain attacks hit DigiCert and Barnes & Noble,” December 22, 2026 (background on the previously reported campaign) — https://sansec.io/research/quickfetch-supply-chain-attacks

**CEO business phone number stolen through carrier social engineering**  
**Event date:** December 24, 2026 08:30 EST. **Severity:** Not specified by source.
InfoLobby CEO Andreas Huttenrauch says a man and woman posing as account holders convinced a carrier agent to move his business number to their SIM and add another line, despite the account PIN. They tried to use the phone as a second factor for his email, but a strong password prevented access; recovering the number took four calls over two days. This is a single-source victim account; the carrier did not explain why the PIN was not enforced.
**Why it matters:** A SIM swap can defeat SMS-based MFA and give attackers a path to email, financial and client accounts.
**Action:** Use strong passwords and MFA that does not rely on SMS; carriers should enforce PIN verification for number transfers.
**Source:** The Register, “Hacker couple stole CEO's business phone number by sweet-talking the carrier's customer service agent,” December 24, 2026 08:30 EST — https://www.theregister.com/security/2026/12/24/hacker-couple-stole-ceos-business-phone-number-by-sweet-talking-the-carriers-customer-service-agent/5318323

## Defensive tools and advisories

**AI vulnerability discovery is not translating into breaches at the same rate, insurers split**  
**Event date:** December 24, 2026 09:00 EST. **Severity:** Not specified by source.
Root Evidence CEO Jeremiah Grossman says his analysis found no evidence that AI is driving a spike in newly exploited vulnerabilities or shortening time to exploit. Marsh says US claim counts through Q3 are up 57% year over year, but not as fast as vulnerability growth; Zurich's Kara Higginbotham instead sees a Q3 spike that could become the new normal.
**Why it matters:** Teams should prioritize exposures using exploitability, access and monetization constraints rather than CVE counts alone, while insurers reassess underwriting and pricing.
**Action:** Continuously prioritize internet-facing exposures, measure remediation, test patches and maintain incident-preparation and basic security hygiene.
**Source:** Dark Reading, “As AI Finds More Flaws, Insurers Debate the Breach Risk,” December 24, 2026 09:00:33 EST — https://www.darkreading.com/cyber-risk/ai-finds-flaws-insurers-debate-breach-risk

## Coverage notes
- **Verified:** 5 items (3 new events and 2 material updates on previously reported events).
- **Ledger dedupe:** 9 re-cover candidates suppressed as already reported, including repeat “Just missed” footnotes: Quantum CatDV KEV batch; original Movable Type KEV batch; ScyllaDB Cloud breach; ServiceNow AI Platform zero-day; Apple MobileBackup zero-day; Ivanti ITSM incident; Australian agency holiday shutdowns; ShinyHunters indictment; and the original QuickFetch DigiCert/Barnes & Noble skimming event. The PartyLine and Movable Type expansions were retained only as labeled updates.
- **Pre-window/re-cover exclusions:** KFC Japan's notice is dated 2026/12/23 JST; MongoDB CVE-2026-155101 was published December 22; Microsoft SMB CVE-2026-126983 was published December 11/12; JFrog's Hugging Face research is dated December 23 00:00 GMT; Trellix HX exploitation was confirmed December 5 and EU KEV additions December 16; OSS Scanner's update was December 22. These were not counted as new items.
- **Retrieval limitations:** Reddit anonymous feeds returned HTTP 404; HN/Reddit provided no additional verified in-window item. Guardio's PartyLine article URL could not be resolved, so The Hacker News article and Sansec's background report are cited. PaperCut's own advisory URL was not independently fetched; the BleepingComputer article was fully read. CISA's index showed no new in-window alert beyond the already-ledgered December 23 KEV batch. No “Just missed the window” footnotes are included this run.
