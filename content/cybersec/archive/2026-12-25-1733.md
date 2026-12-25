# Cybersecurity News Briefing — December 25, 2026

**Window:** 2026-12-25 12:21 EST → 2026-12-25 17:20 EST (previous fire → now; new-items-only)

## TL;DR
- No new in-window vulnerability/patch or defensive-tool releases were verified; CISA's KEV catalog remains at version 2026.12.23.
- Five new ransomware.live victim events appeared in the window: ESMT (Qilin), Big Star Transportation (Pear), Krypton Chemists (Rhysida), V&A Inc. (Incransom), and Publicis Groupe (N0n). All are operator claims and remain unverified; Publicis was an identity reveal after an anonymous Dec 16 claim.
- The Censys WordPress campaign was re-covered in-window, but its primary report is dated Dec 23; it is included only as a just-missed footnote.

## Vulnerabilities and patches
No new in-window vulnerability or urgent-patch items were verified. Pre-window disclosures and later re-covers were excluded under the event-date rule.

## Attacks and campaigns
### **Five new ransomware.live victim events (operator claims, unverified)**
**Event:** 2026-12-25 17:55–21:08 UTC (12:55–16:08 EST). Ransomware.live added four new victim listings and one victim-identity reveal during the window. These listings reflect criminal-group claims, not confirmed breaches; no independent confirmation was verified in this pass. **Severity: Not specified by source.**

- **ESMT — Qilin:** listed at 21:08 UTC (16:08 EST) in the Taiwan education sector. Source: [Ransomware.live — ESMT / Qilin](https://www.ransomware.live/id/RVNNVCAoaHR0cHM6Ly93d3cuZXNtdC5jb20udHcvZW4pQHFpbGlu), discovered 2026-12-25 21:08 UTC.
- **Big Star Transportation — Pear:** listed at 20:11 UTC (15:11 EST) in US transportation; the estimated attack date is Dec 10. Source: [Ransomware.live — Big Star Transportation / Pear](https://www.ransomware.live/id/QmlnIFN0YXIgVHJhbnNwb3J0YXRpb25AcGVhcg), discovered 2026-12-25 20:11 UTC.
- **Krypton Chemists — Rhysida:** listed at 18:32 UTC (13:32 EST) in manufacturing; the group claims customer, order, accounting and safety-document data. Source: [Ransomware.live — Krypton Chemists / Rhysida](https://www.ransomware.live/id/S3J5cHRvbiBDaGVtaXN0c0ByaHlzaWRh), discovered 2026-12-25 18:32 UTC.
- **V&A Inc. — Incransom:** listed at 18:28 UTC (13:28 EST) in US professional services, with a claimed Dec 30 deadline. Source: [Ransomware.live — V&A Inc. / Incransom](https://www.ransomware.live/id/ViZBIEluYy5AaW5jcmFuc29t), discovered 2026-12-25 18:28 UTC.
- **Publicis Groupe — N0n:** the victim was named at 17:55 UTC (12:55 EST), after an anonymous "Company #401" claim on Dec 16; the group claims consumer audience data files were exposed at a French professional-services organization. Source: [Ransomware.live — Publicis Groupe / N0n](https://www.ransomware.live/id/UHVibGljaXMgR3JvdXBlQE4wbg), victim named 2026-12-25 17:55 UTC.

**Why it matters:** If accurate, the claims span education, transportation, manufacturing, professional services and a major advertising group. Verification and evidence preservation are urgent; the Publicis item is a new identity disclosure, not a new attack date.
**Action:** Not specified by source.

## Defensive tools and advisories
No new defensive-tool releases or CISA advisories/KEV additions were verified. The [CISA KEV JSON](https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json) reports `catalogVersion: 2026.12.23`, `dateReleased: 2026-12-23T17:48:01.4745Z`, and `count: 1867`; the [CISA advisories index](https://www.cisa.gov/news-events/cybersecurity-advisories) shows no December 25 alert.

## Just missed the window
- **Censys WordPress file-upload campaign — primary report 2026-12-23; THN re-cover 2026-12-25 13:28:52 EST.** Censys reported that an operator used an Indonesian university OPNsense firewall to scan 351,366 sites and establish web shells on six sites across five organizations. The in-window THN article does not make the Dec 23 disclosure new. **Severity: Not specified by source.** Sources: [Censys — Operator mass-exploits WordPress file-upload plugins](https://censys.com/blog/operator-mass-exploits-wordpress-file-upload-plugins-university-firewall/), 2026-12-23; [The Hacker News — Attacker Abuses University's Firewall in WordPress Campaign](https://thehackernews.com/2026/12/attacker-abuses-universitys-firewall-in.html), published 2026-12-25 13:28:52 EST (feed timestamp).

## Coverage notes
- **Verified count:** 5 new in-window ransomware.live victim events (four new listings and one identity reveal), all operator claims/unverified; zero new vulnerability/patch items; zero new defensive-tool/advisory items; one out-of-window footnote, not counted as a new item.
- **Ledger dedupe:** 33 candidates suppressed as already reported in the triaged candidate set (30 ransomware.live postings from earlier editions, plus Coinbase, wolfSSL, and iOS AirDrop re-covers). Repeat missed-footnote events were not re-listed.
- Pre-window disclosures and in-window re-covers were excluded by the event-date rule. Indexes checked included BleepingComputer, The Hacker News, SecurityWeek, Help Net Security, The Record, CyberScoop, Dark Reading, The Register, CISA, and Ransomware.live.
- HN Algolia was checked; no new in-window story was verified. Reddit's anonymous feed returned HTTP 404, so no Reddit items were verified.
