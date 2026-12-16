# Cybersecurity News Briefing — Dec 15, 2026: NemesIIS Update #9 Leads; Thin Afternoon Window

Window: 2026-12-15 14:56 → 19:36 EST (previous fire 14:56 → now; the 17:00 edition fired late at 19:33; new-items-only per the reported.md ledger).

**TL;DR**
- **NemesIIS exploitation escalates (Update on previously reported):** Huntress Update #9 (Dec 15, 4:30 PM ET) reports the first observed attempts to steal ASP.NET machine keys from Microsoft Exchange servers, in-memory execution via Cloudflare Quick Tunnels, and a possible Pikabot deployment; the impacted count climbs to ≥3,722 servers across ~3,354 organizations (from 3,395/3,066 at Update #8).
- **Thin afternoon window:** the day's other major disclosures broke before 14:56 and are footnoted — MetLife's SEC 8-K (accepted 6:37 AM ET), Redsys's ~500K-card breach (disclosed late Monday), the unpatched "hotd0g" iOS zero-day, Apple's 347-vulnerability batch (Monday), and Act Security's "PickBucket" S3 flaw.
- **Ransomware leak-site activity remains elevated:** 62 victims added in 24h (+5%), 1,640 in 30d (+52%), 99 active groups; a new "Sanguis" 4-victim cluster and a ~15-victim BrainCipher wave are the latest tracker listings (unverified; site-timezone caveat).
- **Dedup:** 12 discovery candidates suppressed as already reported; KEV re-checked (no new afternoon additions).

## Attacks and campaigns

**Update on previously reported — NemesIIS (CVE-2026-142748): Huntress Update #9 — Exchange servers targeted for machine-key theft; possible Pikabot**

Event date: Dec 15, 2026, 4:30 PM ET (update publication). Ledger: CVE-2026-142748 NemesIIS thread (reported in the Dec 9, 11, 14, and Dec 15 fires).

Huntress's ninth update on the NemesIIS IIS/ASP.NET code-injection→RCE vulnerability reports that exploitation has expanded beyond web servers to Microsoft Exchange. Over the weekend, the only process activity that alerted in the Exchange machine-key-theft attempts was `vbc.exe` (the VB.NET compiler) running under the Exchange Web Services (EWS) application pool — Huntress deployed new detection logic for that behavior, cautioning that a compiler launch alone does not confirm key theft; follow-on general probing saw the IIS worker `w3wp.exe` launch `whoami.exe`. In separate incidents, IIS worker processes launched PowerShell to fetch a `.txt` file from `trycloudflare[.]com` hosts and execute its contents in memory (telemetry did not establish what ran), and on one host, DLL sideloading (`datacheck.js` → legitimate `mcbuilder.exe` → malicious `mrmcoreR.dll`, with persistence via an `UpdateIntegrity` scheduled task that re-runs `datacheck.js` at logon) surfaced strings (`pika.dll`, `pikaLoader`) suggesting a possible — but unconfirmed — Pikabot link. As of Dec 15 19:21 UTC, Huntress counts at least 3,722 servers in about 3,354 organizations under 1,712 partners impacted since the first exploitation observed on Dec 8 — up from 3,395/3,066/1,584 at Update #8 on Dec 12.

**Why it matters:** The campaign has evolved from broad IIS probing to email-infrastructure compromise — stolen Exchange machine keys let attackers forge authentication tokens and persist — and to ransomware-adjacent deployment (Pikabot is a ransomware/banking trojan). Machine-key rotation remains critical: patching alone does not invalidate keys that were already stolen, and the .NET fix does not cover the related CVE-2026-105519, which requires an out-of-band Windows update, a reboot, and key rotation.

**Action:** Apply the relevant security updates and verify impacted servers have restarted; for signs of exploitation, isolate the host, preserve logs and evidence, and rotate ASP.NET machine keys as part of remediation.

Severity: Not specified by source (the Huntress update covers exploitation activity; see the ledgered CVE-2026-142748 thread for the underlying vulnerability).

Source: Huntress, "Exploitation of NemesIIS (CVE-2026-142748) Targets IIS Servers Running ASP.NET" — Update #9, Dec 15, 2026, 4:30 PM ET. https://www.huntress.com/blog/nemesiis-exploitation-iis-aspnet

(No second independent source yet for the Update #9-specific findings — Huntress-original telemetry; the broader NemesIIS exploitation thread is corroborated across multiple ledgered sources.)

## Vulnerabilities and patches

No new in-window items this fire. The day's patch/vulnerability news — Apple's 347-vulnerability batch (including Chrome-exploited CVE-2026-125350) and Act Security's "PickBucket" S3 flaw — broke before the window and are footnoted below.

## Defensive tools and advisories

No new in-window items this fire. KEV re-checked this run: no new afternoon additions (the Dec 15 "Adds Two" — VMware vCenter CVE-2026-123903 + ONLYOFFICE CVE-2026-142119 — were ledgered at the 14:56 fire). CERT-EU's Vigilo open-source AI pentest tool was covered by Help Net Security on Dec 15, but the tool was open-sourced Nov 13 — an out-of-window event.

## Also noted

**Ransomware leak-site activity (unverified; ransomware.live):** 62 victims added in the last 24h (+5% vs. the prior 24h), 468 in 7d (+5%), 1,640 in 30d (+52%); 99 active groups (+27%); 85 countries hit in 30d. The latest tracker listings (site-displayed timestamps; the site's timezone was not independently confirmed — its header date implies UTC/CET) include a 4-victim "Sanguis" cluster (MEDX Jordan Healthcare, PINTU FINTECH, BSH Bahrain Hospital, BIOLAB/PAYFORT — all victim-dated Dec 12, listed within ~3 minutes) and a ~15-victim "BrainCipher" wave across Healthcare/Technology/Retail/Education/Financial Services (listed 18:24–19:27 site time, which appears to predate the window), plus incransom (pmp inc; Avionics Test & Analysis), "play" ×4 (Assured Storm Protection, Nuso, Western Water, A la mode), Spirals (BirdDog Media), Gorgona (megapalacehotel.com), and Aoqin (Grupo Prilux). All are unverified operator claims per standing convention; individual adds are not window-claimed given the timezone ambiguity.

Source: ransomware.live, retrieved Dec 15, 2026 ~19:40 ET. https://ransomware.live/

## Just missed the window

- **MetLife** — SEC Form 8-K (accepted Dec 15 06:37:19 ET; period of report Nov 18, Item 8.01) discloses a security event affecting its U.S. Group Benefits portals, with "certain data" exposed; systems were taken offline for less than a day, outside forensics and law enforcement were engaged, and there is no known fraud or operational/financial impact. The filing landed ~8h before this window and was not carried by the 10:09 fire (whose window included it). Sources: SEC EDGAR accession 0001099219-26-000069; The Record (Dec 15).
- **Redsys** — Spain's main electronic-payments platform disclosed late Monday Dec 14 (Reuters) that a Nov 30 e-commerce-gateway breach exposed about 500,000 card numbers/expiry/CVV (~0.34% of its instruments); exposure is limited to manual card-entry purchases, no fraud has been recorded, and Redsys cites GDPR Art. 34(3)(b) for the delayed notification. BleepingComputer's in-window coverage ran Dec 15 3:53 PM ET; the disclosure event is pre-window.
- **hotd0g iOS zero-day** — GitHub user "lostfnm" published an iOS sandbox-escape chain (a siriactionsd file-bookmark permission flaw plus a PhotosFileProvider path-traversal issue; reportedly iOS 15.0 through 27.3), forfeiting the bug bounty after Apple sat on the Jul 24 report; it remains unfixed in iOS 27.3 stable. The disclosure dates to ~Dec 11–14 (pre-window); The Register's in-window coverage ran Dec 15 4:58 PM ET (21:58 UTC).
- **Apple 347-vulnerability batch** — Apple published 10 advisories Monday Dec 14 covering 347 unique vulnerabilities across iOS/iPadOS, macOS (Golden Gate/Sequoia/Tahoe), visionOS and Safari, including CVE-2026-125350 (libxslt), which Google patched in Chrome on Nov 9 after in-the-wild exploitation; Apple's advisories flag no exploitation against Apple users. Notable Mac bugs include OpenSSH and CUPS remote-code-execution flaws, 20 root-privilege and 9 Gatekeeper-bypass issues, and 3 Xcode flaws. Pre-window release; SecurityWeek coverage Dec 15 7:28 AM ET.
- **PickBucket (Act Security)** — a flaw across 30+ S3-compatible storage implementations (MinIO, Supabase Storage, CoreWeave, Ceph, OpenStack, RustFS, Storj and others) where adding the `x-amz-copy-source` header to a presigned upload link lets an attacker copy private files into their own upload slot and download them; five CVEs have been issued, MinIO (whose open-source repo was archived) and Red Hat OpenShift Data Foundation remain unfixed, and the mitigation is to restrict the signing key. Disclosed Dec 14 (pre-window); Help Net Security / TNW coverage Dec 15.

## Coverage notes

- **Verified count:** 1 in-window item (NemesIIS Update #9 — an update on a ledgered event) + 1 also-noted leak-site aggregate + 5 just-missed footnotes. Counting unit: distinct events.
- **Ledger dedup:** 12 discovery candidates suppressed as already reported — Trend Micro/NemesIIS partner-portal breach, bex supply-chain exfil, Hostile Harbor AiTM kit, Taproot 678-keys study, CISA KEV "Adds Two," DEUTZ SerDia supply-chain, Vite CVE-2026-140097 exploitation, SoftSeal M365 spoofing, Mailbird installer compromise, Woolworths $180M, Deloitte US payroll (Dec 11), and the Ryanair/APEXX five-airlines cluster (Dec 11/14). Four of these (Hostile Harbor, Taproot, DEUTZ, Woolworths) were previously footnoted and are ineligible for re-footnoting. Additional already-ledgered sidebar leads (RadNet, Kazu — both Dec 14) were not re-reported.
- **Limitations:**
  - Thin afternoon window: this is the 17:00 edition firing late (19:33); most of the day's major disclosures broke before 14:56 and were either covered by earlier fires or footnoted above.
  - Reddit lane: r/cybersecurity and r/netsec new.rss both returned HTTP 404 (two-strike; dropped). The HN community lane yielded no in-scope cyber items in-window — the in-window HN stories were an AI model release, an AI-economics essay, and a protein-design research-integrity statement (Institute for Protein Design "Blacklight" findings, Dec 12), all out of scope.
  - Leak-site (ransomware.live): site-displayed timestamps; the site's timezone was not independently verified (its header date implies UTC/CET); individual adds are not window-claimed; all are unverified operator claims per standing convention.
  - Seen but not included: Myanmar scam-compound charges (DOJ/Treasury, Dec 15 — announcement time unconfirmed, likely pre-window; scope borderline as scam-center enforcement); Ukraine SBU call-center bust (Mon Dec 14 announcement — out-of-window, fraud-focused); Doppel $150M Series D and Aurascape $55M (funding rounds, timing likely pre-window, borderline scope); CERT-EU Vigilo (HNS Dec 15 coverage of a Nov 13 release — out-of-window event).
  - Search provider: ddgs intermittently fell back to the paid nous backend; results were acceptable.