# Cybersecurity News Briefing — December 31, 2026, 07:21 EST

Window: **2026-12-30 19:51 EST → 2026-12-31 07:21 EST** (America/New_York). New items and material updates only; previously reported events are not re-listed as new.

## TL;DR

- **ICP DAS U-7526M firmware:** 17 newly published CVEs, including 16 at **CVSS v4.0 10.0 Critical** and one at **9.3 Critical**; fixed version **16.0.3.0**. SecurityOnline reported no confirmed exploitation at the time of writing.
- **Woolworths:** a new financial update puts the sales impact of two December cyberattacks at about **A$1 billion**, including **A$860 million** in Australian Food.
- **Brunello Cucinelli:** Reuters and Investing.com report a payment demand and corporate data theft; the company says there is no evidence of tampering and operations remain normal.
- **ASN Bank:** halted new account and insurance applications following an NCSC warning about AI-assisted account-onboarding attacks.
- Also noted: researcher-published Claude Desktop cache evidence involving a Sift Science tracker, plus two **unverified** ransomware.leak-site claims.

## Vulnerabilities and patches

### **ICP DAS publishes 17 critical U-7526M firmware CVEs; 16.0.3.0 is the fixed release**

**Event date:** CVE record `datePublic` **2026-12-31 04:00 UTC** (2026-12-30 23:00 EST); NVD publication **2026-12-31 07:18 UTC** (02:18 EST).

The U-7526M firmware batch spans **CVE-2026-128800 through CVE-2026-128816**. Sixteen CVEs carry **CVSS v4.0 10.0 Critical**, while CVE-2026-128800 is **9.3 Critical**; the descriptions include unauthenticated remote command execution and other management-API flaws. SecurityOnline identified fixed firmware **16.0.3.0** and said no exploitation was confirmed at the time of writing.

**Why it matters:** this is a large, single-vendor batch with a concrete fixed release. The severity and exposed management endpoints make patching and network restriction urgent even before any exploitation is observed.

**Action:** upgrade U-7526M to **16.0.3.0** and restrict access to its management API. SecurityOnline reports no confirmed exploitation at the time of writing.

Source: Mitre CVE Services, *CVE-2026-128801 CVE record*, `datePublic` 2026-12-31T04:00:00Z — https://cveawg.mitre.org/api/cve/CVE-2026-128801  
Source: SecurityOnline.info, *ICP DAS U-7526M firmware vulnerabilities disclosed*, data checked 2026-12-31 11:13 UTC — https://securityonline.info/cve-watchtower/cve-2026-128801/  
Source: NVD CVE API, window-filtered query; 17 U-7526M records published 2026-12-31 07:18 UTC — https://services.nvd.nist.gov/rest/json/cves/2.0?pubStartDate=2026-12-31T00%3A51%3A00.000Z&pubEndDate=2026-12-31T12%3A21%3A00.000Z&resultsPerPage=2000

## Attacks and campaigns

### **Update on previously reported Woolworths cyberattacks: sales impact estimated at A$1 billion**

**Event date:** Reuters X post **2026-12-31 04:00:48 UTC** (2026-12-30 23:00:48 EST); BBC/Yahoo copy **2026-12-31 01:56 EST**.

Woolworths said the two December cyberattacks reduced sales by about **A$1 billion between December 8 and December 30**, including **A$860 million in Australian Food**. BBC's copy adds **A$80 million** for Big W and **NZ$90 million** for New Zealand food, with recovery expected by the end of January. This is a material financial update to incidents already in the ledger (`woolworths-14m-breach`, `woolworths-online-shutdown-2nd-incident`, and the `woolworths-180m-sales-loss` missed footnote), not a new breach disclosure.

**Why it matters:** the estimated impact is substantially larger than the earlier A$180 million figure and quantifies the operational cost of the previously reported incidents.

Source: BBC via Yahoo Finance, *Australian supermarket giant Woolworths says recent cyberattacks hit sales by A$1B*, published 2026-12-31 01:56 EST — https://ca.finance.yahoo.com/news/australian-supermarket-giant-woolworths-says-013905762.html  
Source: Reuters via X, posted 2026-12-31 04:00:48 UTC — https://x.com/Reuters/status/2138485496107893043  
Source: Reuters, *Australia's Woolworths says recent cyberattacks hit sales by A$1B*, 2026-12-31 — https://www.reuters.com/world/asia-pacific/australias-woolworths-says-recent-cyberattacks-hit-sales-by-647-million-2026-12-30/

### **Update on previously reported Brunello Cucinelli incident: payment demand and reported data theft**

**Event date:** Investing.com/Yahoo **2026-12-31 04:28 EST**; FirstPost **2026-12-31 17:26:30 IST** = **11:56:30 UTC** = **06:56:30 EST**.

Reuters reports that Brunello Cucinelli received a payment demand after a cyberattack and that stolen data could include customer, employee, and other personal information. Investing.com reports that technical investigations confirmed corporate files were taken and that additional intrusions were partially contained, while the exact number and content of files remain undetermined. The company says there is no evidence of data tampering and that operations are normal; the report may relate to the earlier Emperador luxury-brand claim already in the ledger (`leak-adds-overnight-1215`).

**Why it matters:** this is a material update to a previously unverified luxury-brand claim, with new details about payment demands and possible personal-data exposure.

**Action:** the company says operations are normal and it found no evidence of tampering; no customer action is stated.

Source: Reuters, *Italy's Brunello Cucinelli receives payment demand after cyberattack*, 2026-12-31 — https://www.reuters.com/legal/government/italys-brunello-cucinelli-receives-payment-demand-after-cyberattack-2026-12-31/  
Source: Investing.com via Yahoo Finance, *Brunello Cucinelli hit with ransom demand after cyberattack*, published 2026-12-31 04:28 EST — https://finance.yahoo.com/technology/ai/articles/brunello-cucinelli-hit-ransom-demand-092836401.html  
Source: FirstPost, *Italy's Brunello Cucinelli says data stolen in cyberattack, receives ransom demand*, published 2026-12-31 17:26:30 IST — https://www.firstpost.com/tech/italys-brunello-cucinelli-says-data-stolen-in-cyberattack-receives-ransom-demand-14070229.html

### **Also noted — researcher-published Claude Desktop cache evidence involving Sift Science**

**Event date:** GitHub evidence repository created **2026-12-31 04:38:19 UTC** (2026-12-30 23:38:19 EST); Clash Report published **2026-12-31 10:52 GMT** (05:52 EST).

A researcher published macOS cache evidence showing that Claude Desktop and the Claude web app loaded a third-party **Sift Science** fraud tracker from `s-cdn.anthropic.com`. The cached traffic included plaintext private chat titles, account/chat IDs, and roughly 75 device-fingerprint fields; message bodies were not shown. No public response had been published by Anthropic or Sift at the time of reporting, and this is distinct from the previously reported Umber Finch issue.

**Why it matters:** the evidence concerns third-party analytics/fraud signals and private session metadata, but it remains researcher-published evidence rather than a confirmed enterprise breach.

Source: GitHub, *claude-desktop-beacon-evidence*, repository created 2026-12-31T04:38:19Z — https://github.com/lgandx/claude-desktop-beacon-evidence  
Source: Clash Report, *Claude Desktop and Claude.ai reportedly embed third-party trackers*, published 2026-12-31 10:52 GMT — https://clashreport.com/claude-desktop-ai-trackers/

### **Appendix — unverified leak-site claims**

**tdk.com / BrainCipher — discovered 2026-12-31 08:21:19 UTC (03:21:19 EST).**  
The ransomware.live listing says BrainCipher posted data for **tdk.com** and claims **315 GB** of European operations data, including employee emails, salary records, client pricing for Bosch and Continental, and intercompany financial transactions. This is an operator claim and is **not independently verified**.

Source: ransomware.live, *tdk.com — BrainCipher*, discovered 2026-12-31 08:21:19 UTC — https://www.ransomware.live/id/dGRrLmNvbUBCcmFpbkNpcGhlcg

**Palm Beach County / Wasp — discovered 2026-12-31 03:02:18 UTC (2026-12-30 22:02:18 EST).**  
The listing says Wasp posted data for **Palm Beach County**, with a deadline announced for **2027-01-14 02:10 UTC**. Wasp is flagged as an emerging group; no independently verified breach or data claim is established.

Source: ransomware.live, *Palm Beach County — Wasp*, discovered 2026-12-31 03:02:18 UTC — https://www.ransomware.live/id/UGFsbSBCZWFjaCBDb3VudHlAV2FzcA

## Defensive tools and advisories

### **In-window update: ASN Bank restricts new account and insurance applications after NCSC warning**

**Event date:** DutchNews published **2026-12-31 10:04:04 UTC** (05:04:04 EST); Reuters reported the action on 2026-12-31. The underlying NCSC warning is dated 2026-12-30 and is context only, not counted as a new in-window disclosure.

ASN Bank halted online and branch opening of new accounts and insurance applications after the Dutch National Cyber Security Centre warned about AI-assisted account-registration attacks. Existing customers and mortgages were unaffected, and the bank said there was no known successful access. NCSC-FREP-2026-0039 describes fraudsters using AI to create fake identities and infiltrate bank accounts; the Dutch banks should disable or limit account opening and apply additional controls.

**Why it matters:** this is a concrete defensive response to AI-assisted onboarding fraud and may affect other banks facing similar account-creation attacks.

**Action:** NCSC guidance says banks should disable or limit account opening and implement additional controls; ASN Bank has restricted new applications.

Source: DutchNews, *ASN Bank shuts out new customers over cybercrime threat*, published 2026-12-31T10:04:04Z — https://www.dutchnews.nl/2026/12/asn-bank-shuts-out-new-customers-over-cybercrime-threat/  
Source: Reuters, *Dutch lender ASN Bank limits services after cyber threat warning*, 2026-12-31 — https://www.reuters.com/legal/litigation/dutch-lender-asn-bank-limits-services-after-cyber-threat-warning-2026-12-31/  
Source: NCSC, *Cyber threat to the Dutch financial sector*, dated 2026-12-30 (pre-window context) — https://www.ncsc.nl/nieuws/cyberdreiging-voor-nederlandse-financiele-sector

## Coverage notes

- **Verified count:** 7 event-level entries — 3 new disclosures/actions (ICP DAS, ASN Bank, Sift evidence) and 2 material updates (Woolworths, Brunello Cucinelli), plus 2 unverified leak-site claims. The ICP DAS entry is one event containing 17 CVEs; no CVE or leak-listing count is double-counted.
- **Ledger dedupe:** **26 event-level candidates** were suppressed as already reported, including repeat `missed:` footnotes. This is an event-thread count, not a sum of CVEs or leak listings.
- **Window exclusions:** many NVD records published in-window had pre-window original advisories or fixes. Excluded candidates included 37signals, GitHub Actions, Android post-quantum TLS, NSA cryptographic guidance, Xchanging Italy, CSE/European-banks re-covers, Escudo/Freemasons, BaaRai ARTEX v0.7.3, MikoPBX, Kroki, DRYTRIX, LibreChat, HoosatNetwork, AMD Crash Defender, glib-networking, Chicane, Base Compute SFD, Lupovis HaloPSA/Numa, Spain RFEF, and Dario Amodei's pre-window X acknowledgment. No new defensive-tool release was promoted because Chicane v0.7.0 and Base Compute SFD had pre-window code/release histories.
- **Dead ends/index issues:** Reddit's anonymous doctor and fallback JSON both returned HTTP 404. HN Algolia was queried with an exact `created_at` gate; it produced only a pre-window Freemasons article. The ZUSO advisory index did not expose the ICP DAS entry in fetched HTML, so the CVE record and SecurityOnline were used instead. Reuters raw metadata returned HTTP 401, so syndicated copies with explicit timestamps were used for timing.
