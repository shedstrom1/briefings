# Cybersecurity News Briefing — December 25, 2026

**Window:** 2026-12-25 07:21 EST → 2026-12-25 12:21 EST (previous fire → now; new-items-only)

## TL;DR

- **No new in-window vulnerability/patch or defensive-tool releases verified.** CISA's KEV JSON remains at catalog version 2026.12.23; no December 25 additions were found.
- **29 new ransomware.live postings** appeared in the window, all operator claims and unverified: Ventec Life Systems (Rhysida), PSALM Corporation (Qilin), Greenfield Industries (Incransom), Bayside Auto Group (Qilin), and a 25-posting The Gentlemen burst.
- **Coinbase's corporate-cash bug disclosure just missed the window** at 07:10:49 EST; later coverage is not counted as a new event.

## Vulnerabilities and patches

No new in-window vulnerability or urgent-patch items were verified. Pre-window disclosures and later re-covers were excluded under the event-date rule.

## Attacks and campaigns

### **Ventec Life Systems — Rhysida leak-site claim (unverified)**

**Event:** 2026-12-25 15:51 UTC (10:51 EST). Ransomware.live says Rhysida listed Ventec Life Systems and claims 1,267 files totaling 161 GB, including ERP, quality-system, service-registry, production-test and manufacturing data. The listing is an operator claim, not a confirmed breach; no independent confirmation was found. **Severity: Not specified by source.**

**Why it matters:** If accurate, the claim touches medical-device manufacturing and quality systems, making verification and evidence preservation urgent. **Action:** Not specified by source.

Source: [Ransomware.live — Ventec Life Systems / Rhysida](https://www.ransomware.live/id/VmVudGVjIExpZmUgU3lzdGVtc0ByaHlzaWRh), discovered 2026-12-25 15:51:06 UTC.

### Also noted — operator claims, unverified

- **PSALM Corporation — Qilin:** listed at 2026-12-25 15:49 UTC (10:49 EST) in the Philippines government/defense sector; no breach confirmation. Source: [Ransomware.live victim page](https://www.ransomware.live/id/UFNBTE0gQ29ycG9yYXRpb25AcWlsaW4), 2026-12-25 15:49:51 UTC.
- **Greenfield Industries, Inc. — Incransom:** listed at 2026-12-25 14:48 UTC (09:48 EST), with a claimed deadline of 2026-12-29 14:41 UTC; unverified. Source: [Ransomware.live victim page](https://www.ransomware.live/id/R3JlZW5maWVsZCBJbmR1c3RyaWVzLCBJbmMuQGluY3JhbnNvbQ), 2026-12-25 14:48:28 UTC.
- **Bayside Auto Group — Qilin:** listed at 2026-12-25 14:12 UTC (09:12 EST), with an estimated attack date of 2026-12-22; unverified. Source: [Ransomware.live victim page](https://www.ransomware.live/id/QmF5c2lkZSBBdXRvIEdyb3VwQHFpbGlu), 2026-12-25 14:12:45 UTC.
- **The Gentlemen burst — 25 postings:** 25 additional postings appeared between 14:12 and 14:18 UTC (09:12–09:18 EST), including Lean Industries and Bornquist. Macefield Ventures was excluded because it was already ledgered on December 14. All are unverified operator claims. Sources: [Ransomware.live latest victims](https://www.ransomware.live/), machine-readable `<time>` entries; [Lean Industries](https://www.ransomware.live/id/TGVhbiBJbmR1c3RyaWVzQHRoZWdlbnRsZW1lbg), 14:18:40 UTC; [Bornquist](https://www.ransomware.live/id/Qm9ybnF1aXN0QHRoZWdlbnRsZW1lbg), 14:18:23 UTC.

## Defensive tools and advisories

No new defensive-tool releases or CISA advisories/KEV additions were verified in the window. The [CISA KEV JSON](https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json) reports `catalogVersion: 2026.12.23`, `dateReleased: 2026-12-23T17:48:01.4745Z`, and `count: 1867`; the [CISA advisories index](https://www.cisa.gov/news-events/cybersecurity-advisories) likewise shows no December 25 alert.

## Just missed the window

- **Coinbase corporate-cash bug — 2026-12-25 07:10:49 EST (12:10:49 UTC), before the 07:21 window start.** Coinbase Support said a small amount of corporate cash was taken through a platform bug; the bug was patched, with no access to Coinbase systems/accounts or customer funds, and the company was pursuing recovery. Cointelegraph's 08:31 EST article is later coverage, not a new in-window event. **Severity: Not specified by source.** Sources: [Coinbase Support X post](https://x.com/CoinbaseSupport/status/2136434487609184487), timestamp decoded from status ID; [Cointelegraph](https://cointelegraph.com/news/coinbase-christmas-day-exploit-user-funds-safe), published 2026-12-25 13:31:41 UTC.

## Coverage notes

- **Verified count:** 29 new in-window ransomware.live postings (operator claims, unverified), grouped into five report entries; zero new vulnerability/patch items; zero new defensive-tool/advisory items; one missed-window footnote.
- **Ledger dedupe:** 7 candidates suppressed as already reported: PartyLine, LastPass LimoLane, Erie Indemnity, State Department systems, Orlen/Tauron Poland, SUOMIRAT, and Macefield Ventures. Repeat missed-footnote events were not re-listed.
- Pre-window disclosures and in-window re-covers were excluded by the event-date rule; only the single missed-window footnote above is included.
- HN Algolia was checked for in-window stories. Reddit's anonymous feed returned HTTP 404, so no Reddit items were verified. CISA's advisories index and KEV JSON were checked directly.
