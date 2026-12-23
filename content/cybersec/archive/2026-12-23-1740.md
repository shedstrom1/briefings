# Cybersecurity News Briefing — December 23, 2026 (17:00 ET)

Window: 2026-12-23 12:00–17:20 EST (17:00–22:20 UTC); new items only.

- CISA added four exploited vulnerabilities to its Known Exploited Vulnerabilities catalog on December 23: two Six Apart Movable Type flaws and two Quantum CatDV flaws, all with a December 26 federal remediation date. The CatDV pair was already in the ledger as a missed footnote, so this is an update on previously reported.
- Australian agencies are taking precautionary online services offline over the holidays: ASIC suspends registers, portals and transactional services from 5 p.m. December 23 until 9 a.m. January 4, and DEWR takes selected employment and training systems offline from December 24. No government cybersecurity incident was confirmed.
- No new in-window attack or campaign disclosure met the event-date gate. QuickFetch supply-chain skimming was re-covered today but its research report was published December 22, so it is footnoted below rather than counted as new.

## Vulnerabilities and patches

**CISA adds four exploited vulnerabilities to KEV** — Event date: December 23, 2026 (KEV catalog release 12:48 EST).

CISA added the following based on evidence of active exploitation; all have a December 26 due date:

- **CVE-2026-125615 — Six Apart Movable Type OS command injection:** CVSS-B 9.3 CRITICAL. A remote unauthenticated attacker can send a crafted request to `mt-wizard.cgi` and execute an arbitrary OS command.
- **CVE-2026-144980 — Six Apart Movable Type observable discrepancy:** CVSS-B 8.7 HIGH. A remote unauthenticated attacker can obtain sensitive information through Data API list endpoints.
- **CVE-2026-156441 — Quantum CatDV missing authentication for a critical function:** CVSS 9.1 CRITICAL. A remote attacker can create an account, including an administrator account, and obtain authenticated access; CatDV versions before 10.8.1 are affected.
- **CVE-2026-156442 — Quantum CatDV SQL injection:** CVSS 7.7 HIGH (CNA; NVD also lists 8.1 HIGH). Authenticated users can degrade confidentiality and integrity over the network; versions before 10.8.1 are affected.

**Why it matters:** This is an in-window KEV catalog action, not merely another article about old CVEs. The CatDV pair is an **Update on previously reported** (ledger: `missed: squarebox.com + cveawg.mitre.org + quantum.com | CVE-2026-156441+CVE-2026-156442`). The Six Apart vendor fixes were released December 1 and December 22, so those entries are KEV additions rather than new patch releases.

**Action:** Apply the vendor mitigations and updates, and perform the BOD 26-04 forensic triage for affected federal assets. For CatDV, upgrade to 10.8.1 and audit for rogue administrator accounts.

Sources:
- CISA, “CISA Adds Four Known Exploited Vulnerabilities to Catalog,” release date December 23, 2026: https://www.cisa.gov/news-events/alerts/2026/12/23/cisa-adds-four-known-exploited-vulnerabilities-catalog
- CISA KEV JSON, `dateReleased: 2026-12-23T17:48:01.4745Z`: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
- NVD, CVE-2026-125615 (published December 1; CVSS-B 9.3 Critical): https://nvd.nist.gov/vuln/detail/CVE-2026-125615
- NVD, CVE-2026-144980 (published December 23; CVSS-B 8.7 High): https://nvd.nist.gov/vuln/detail/CVE-2026-144980
- NVD, CVE-2026-156441 (published December 21; CVSS 9.1 Critical): https://nvd.nist.gov/vuln/detail/CVE-2026-156441
- NVD, CVE-2026-156442 (published December 21; CNA 7.7 High / NVD 8.1 High): https://nvd.nist.gov/vuln/detail/CVE-2026-156442

## Attacks and campaigns

**Just missed the window — QuickFetch supply-chain card skimming** — Research report date: December 22, 2026; BleepingComputer re-cover: December 23 at 12:40 p.m. EST. This is not counted as a new in-window item.

Sansec says QuickFetch altered scripts used by Barnes & Noble and other retailers on December 21, then found a payment-card skimmer on DigiCert’s shopping cart on December 22 through TransPerfect’s OneLink translation service. The skimmer captured card numbers, expiration dates, CVVs, names, addresses, phone numbers and email addresses, encrypted them with RSA and exfiltrated them over WebRTC. Earlier targets included Fandango, Gap, Lowe’s and Spectrum.

**Why it matters:** Compromising a third-party script can expose many brands at once, and WebRTC exfiltration can evade tools that only inspect HTTP requests. Consumers can use one-time virtual cards or spending limits; defenders should review Sansec’s indicators of compromise.

Sources:
- Sansec, “QuickFetch supply chain attacks hit DigiCert and Barnes & Noble,” published December 22, 2026: https://sansec.io/research/quickfetch-supply-chain-attacks
- BleepingComputer, “DigiCert, Barnes & Noble sites compromised to steal credit cards,” December 23, 2026, 12:40 p.m. EST: https://www.bleepingcomputer.com/news/security/digicert-barnes-and-noble-sites-compromised-to-steal-credit-cards/

## Defensive tools and advisories

**Australian agencies pause online services over the holidays** — Event date: December 23, 2026.

ASIC will suspend its online registers, portals and transactional services from 5 p.m. December 23 until 9 a.m. January 4, 2027. The Department of Employment and Workplace Relations will take selected employment, recruitment, apprenticeship and training systems offline from 11 a.m. December 24 until 9 a.m. January 4 (AEDT). The changes follow an Australian Signals Directorate advisory urging organizations to disconnect non-essential internet-facing systems, lower blocking thresholds and adopt an “assume breach” approach. ASD received 1,089 cyber incident reports between July 1 and December 21, up 70% from 639 in the same period in 2025.

**Why it matters:** The shutdowns are precautionary attack-surface reduction during reduced holiday staffing, not a confirmed breach. BleepingComputer explicitly notes that there were no cybersecurity incidents at Australian government agencies at the time of publication. The trade-off is disruption to business, registry and employment services.

**Action:** Follow the ASIC and DEWR status pages and use the published alternative contacts. ASIC will not take regulatory action or pursue late fees where missed lodgement or annual-review deadlines are solely due to the suspension; DEWR may extend affected vacancy deadlines.

Sources:
- BleepingComputer, “Australian agencies pause online services over holidays to thwart hackers,” December 23, 2026, 3:19 p.m. EST: https://www.bleepingcomputer.com/news/security/australian-agencies-pause-online-services-over-holidays-to-thwart-hackers/
- ASIC, “Statement — Temporary changes to ASIC online services,” December 23 announcement: https://www.asic.gov.au/about-asic/news-centre/news-items/asic-statement-temporary-changes-to-asic-online-services
- DEWR, “Status — Planned service interruption,” December 24, 2026–January 4, 2027: https://www.dewr.gov.au/status
- Australian Signals Directorate, “Get cyber ready before Christmas,” December 17, 2026 (background advisory): https://www.cyber.gov.au/news/get-cyber-ready-before-christmas

## Coverage notes

- **Verified qualifying events: 2** — one CISA KEV batch covering four CVEs, and one Australian precautionary-shutdown advisory. **Near-miss footnotes: 1** (QuickFetch), not counted as a new item.
- **Ledger dedupe: 10 candidate events suppressed as already reported**, including repeat missed footnotes: ServiceNow CVE-2026-138442; Apple CVE-2026-145459; Ivanti/Storm-3429; ShinyHunters indictment; the Yotpo thread including Casio; the CMU AI intrusion; ScyllaDB; Demon Cookies; LeaderboardCoup skills; and the Redis CI breach.
- Additional out-of-window re-covers were excluded rather than promoted: W3C (The Hacker News December 22; BleepingComputer December 23), SyncPress (Netskope research December 22; Dark Reading December 23), the House post-quantum letter (sent December 22; CyberScoop December 23), Trellix HX (advisory December 14), and the Anthropic OSS Scanner update (released December 22).
- Community lanes: Reddit’s anonymous Atom search and subreddit feed returned HTTP 404. The HN Algolia river was checked and produced no additional qualifying in-window security event. The Register’s atom feed had no new in-window cyber item. BleepingComputer’s RSS returned 403, so its HTML index was used instead. One Infosecurity MOTT Botnet lead could not be resolved after two searches and was dropped.
