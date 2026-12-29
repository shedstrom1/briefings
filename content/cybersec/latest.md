# Cybersecurity News Briefing — December 29, 2026

Window: 2026-12-29 12:20 EST → 2026-12-29 17:21 EST (previous fire → helper now; ET anchor; new-items-only)

TL;DR:
- CISA added four exploited vulnerabilities to its KEV catalog in catalog 2026.12.29, released 2026-12-29T17:48:43Z (12:48:43 EST): Validator Nu.Validator, GLPI GenericObject, GLPI pluginimage.send.php, and CAREL boss Supervisors. FCEB remediation due date is 2027-01-01.
- CAREL says predictable credentials for a built-in privileged account in boss HVAC/refrigeration supervisors were exploited in November 2026; its advisory rates the flaw CVSS v4.0 9.3 Critical. Upgrade to Service Pack 1.15.0 (or boss mini hotfix 20260501), preserve/review logs, and restrict management access.
- Nine new unverified ransomware leak-site claims were first seen inside the window, from 12:27 to 17:05 EST. They include Quinault Indian Nation/Rhysida, Company #11/Obsoft, Greater Miami Convention & Visitors Bureau/Rhysida, and six other claims; these are operator claims, not confirmed breaches.
- No new defensive-tool release was verified in this window. Many NVD candidates were excluded because the original disclosure or mandatory fix predated the window, or because the event was already in the ledger.

## Vulnerabilities and patches

**CISA adds four exploited vulnerabilities to the KEV catalog**
Event date: December 29, 2026 — KEV catalog 2026.12.29 released 2026-12-29T17:48:43.0698Z (12:48:43 EST), inside the window. These are in-window KEV additions, not new original vulnerability disclosures; earlier advisory dates are identified below.

- **CVE-2026-161211 — Validator Nu.Validator**
  Severity: CVSS v3.1 9.8 Critical (CVE.org/GitHub); NVD assessment not yet provided.
  Unauthenticated requests to affected checker web services can supply malicious schema or preset locations, resulting in command execution or local-file disclosure. The issue is fixed in 26.12.22; the original GitHub advisory and release tag are from December 22, while the KEV addition is the in-window phase.
  Why it matters: an internet-exposed validation service can become a command-execution and file-reading primitive.
  Action: upgrade to 26.12.22. For public instances, treat the service as potentially compromised, review schema/preset request logs, and rotate credentials the checker user could read.
  Source: CISA, “CISA Adds Four Known Exploited Vulnerabilities to Catalog,” December 29, 2026 — https://www.cisa.gov/news-events/alerts/2026/12/29/cisa-adds-four-known-exploited-vulnerabilities-catalog
  Source: NVD, CVE-2026-161211, published December 28, 2026; KEV date added December 29 — https://nvd.nist.gov/vuln/detail/CVE-2026-161211
  Source: GitHub, GHSA-h42g-x9f9-rgvr, December 22, 2026 — https://github.com/validator/validator/security/advisories/GHSA-h42g-x9f9-rgvr
  Source: Validator 26.12.22 release, tagged December 22, 2026 09:33 — https://github.com/validator/validator/releases/tag/26.12.22

- **CVE-2026-52728 — pluginsGLPI GenericObject**
  Severity: CVSS v4.0 8.9 High (CVE.org/GitHub).
  An authenticated user with permission to update GenericObject object types can inject PHP into generated locale files. CISA says the flaw has been observed chained with a separate authorization weakness to achieve unauthenticated remote code execution. Versions 2.12.0 through 2.14.14 are affected; 2.14.15 fixes it. The original GHSA is from July 24 and the release is from June 25; the KEV addition is the in-window phase.
  Why it matters: a plugin permission boundary can become server-side code execution when chained.
  Action: upgrade GenericObject to 2.14.15 and review object-type update permissions and related logs.
  Source: CISA KEV alert, December 29, 2026 — https://www.cisa.gov/news-events/alerts/2026/12/29/cisa-adds-four-known-exploited-vulnerabilities-catalog
  Source: NVD, CVE-2026-52728, published December 23, 2026; KEV date added December 29 — https://nvd.nist.gov/vuln/detail/CVE-2026-52728
  Source: GitHub, GHSA-6r3j-74pf-v7q5, July 24, 2026 — https://github.com/pluginsGLPI/genericobject/security/advisories/GHSA-6r3j-74pf-v7q5
  Source: GenericObject 2.14.15 release, June 25 — https://github.com/pluginsGLPI/genericobject/releases/tag/2.14.15

- **CVE-2020-15175 — Teclib GLPI pluginimage.send.php**
  Severity: NVD/NIST CVSS v3.1 9.1 Critical; CNA/GitHub CVSS v3.1 7.4 High.
  Crafted parameters to the plugin image endpoint can delete the .htaccess file protecting GLPI’s files directory. This can expose logs, user sessions, and an administrator session token. Versions before 9.5.2 are affected; 9.5.2 is the fix. The original advisory dates to October 7, 2020; the December 29 KEV addition is the in-window phase.
  Why it matters: a legacy file-exposure flaw can lead directly to administrator-session theft.
  Action: upgrade to GLPI 9.5.2 and inspect exposed files, logs, and active session tokens.
  Source: CISA KEV alert, December 29, 2026 — https://www.cisa.gov/news-events/alerts/2026/12/29/cisa-adds-four-known-exploited-vulnerabilities-catalog
  Source: NVD, CVE-2020-15175, published October 7, 2020; KEV date added December 29 — https://nvd.nist.gov/vuln/detail/CVE-2020-15175
  Source: GitHub, GHSA-rm52-jx9h-rwcp, October 7, 2020 — https://github.com/glpi-project/glpi/security/advisories/GHSA-rm52-jx9h-rwcp
  Source: GLPI 9.5.2 release notes, October 7, 2020 — https://www.glpi-project.org/en/glpi-9-5-2/

- **CVE-2026-149358 — CAREL boss Supervisors**
  Severity: CAREL vendor CVSS v4.0 9.3 Critical.
  A built-in privileged service account uses predictable credentials. An unauthenticated remote attacker with access to the web management interface can obtain administrative access, read supervision data, and change set points, schedules, and alarms, potentially disrupting refrigeration and HVAC supervision. CAREL says exploitation was observed in November 2026. Affected products are boss, boss one, and boss micro before Service Pack 1.15.0, and boss mini before Service Pack 1.15.0 hotfix 20260501; software 2.x is not affected. The original advisory was published December 21 at 16:00 CET and updated December 22; the fixes were released in April/May, while the KEV addition is the in-window phase.
  Why it matters: this is an operational-technology credential flaw with a direct path to physical-plant configuration changes.
  Action: upgrade to Service Pack 1.15.0 (boss mini: hotfix 20260501) or later. Preserve and review device logs before and after updating, restrict management access to a VPN and authorized addresses, and if compromise is suspected, isolate the device, factory-reset it, and change all passwords.
  Source: CAREL Security Advisory ID 26073, published 2026-12-21 16:00 CET, updated 2026-12-22 v1.1 — https://cmslr.carel.com/documents/d/global/202673_security_advisory
  Source: CISA KEV alert, December 29, 2026 — https://www.cisa.gov/news-events/alerts/2026/12/29/cisa-adds-four-known-exploited-vulnerabilities-catalog
  Source: CISA KEV JSON, catalog 2026.12.29, released 2026-12-29T17:48:43.0698Z — https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json

## Attacks and campaigns

**Nine new unverified ransomware leak-site claims**
Event dates: December 29, 2026, 17:27–22:05 UTC (12:27–17:05 EST), based on each ransomware.live victim page’s explicit `Discovered … UTC · first seen on leak site` marker. RansomLook’s recent-posts table independently shows the claims being observed in the same window. These are criminal-group operator claims, not confirmed compromises; no victim or independent confirmation was found for the batch.
Severity: Not specified by source (unverified operator claims).

| Victim | Group | First seen UTC (ET) | Claim highlight |
|---|---|---|---|
| Quinault Indian Nation | Rhysida | 2026-12-29 17:27 UTC (12:27 EST) | Claims 712,897 files / 1.25 TB, including tribal gaming, HR, finance, and court records. |
| KENSTONE | Qilin | 2026-12-29 18:27 UTC (13:27 EST) | Estimated attack date December 26; no data statement. |
| Company #11 | Obsoft | 2026-12-29 19:23 UTC (14:23 EST) | Claims a behavioral-health insurer with 1,856,831 members with PII and 478,374 with PHI. |
| Vertex | Qilin | 2026-12-29 19:55 UTC (14:55 EST) | No group statement. |
| Greater Miami Convention & Visitors Bureau | Rhysida | 2026-12-29 19:56 UTC (14:56 EST) | Claims Exchange OST and Sage/ERP data from five mailboxes and databases. |
| Howard McCray | Dark Project | 2026-12-29 20:22 UTC (15:22 EST) | Claims more than 247 GB of confidential data. |
| Dorsey Trailer | Dark Project | 2026-12-29 21:21 UTC (16:21 EST) | Claims more than 154 GB of personal data. |
| Oliva & Associates CPAs | Insomnia | 2026-12-29 22:04 UTC (17:04 EST) | Estimated attack date December 8; no data amount stated. |
| blendresorts.com | M3rx | 2026-12-29 22:05 UTC (17:05 EST) | Claims 512 GB / 684,706 files. |

Why it matters: the batch is concentrated in Rhysida, Qilin, Dark Project, Obsoft, Insomnia, and M3rx claims. A leak-site listing alone does not establish that data was stolen or that the named organization was breached; possible duplicates and emerging-group claims require caution.
Action: none stated by the sources. Treat every claim as unverified until victim or independent confirmation; preserve evidence and use official channels if an organization believes it was affected.
Source: RansomLook, recent posts, retrieved December 29, 2026 — https://www.ransomlook.io/recent
Source: ransomware.live, latest victims, retrieved December 29, 2026 — https://www.ransomware.live/
Source: ransomware.live, Quinault Indian Nation, discovered 2026-12-29 17:27 UTC — https://www.ransomware.live/id/UXVpbmF1bHQgSW5kaWFuIE5hdGlvbkByaHlzaWRh
Source: ransomware.live, KENSTONE, discovered 2026-12-29 18:27 UTC — https://www.ransomware.live/id/S0VOU1RPTkVAcWlsaW4
Source: ransomware.live, Company #11, discovered 2026-12-29 19:23 UTC — https://www.ransomware.live/id/Q29tcGFueSAjMTFAT0JTT0ZU
Source: ransomware.live, Vertex, discovered 2026-12-29 19:55 UTC — https://www.ransomware.live/id/VmVydGV4QHFpbGlu
Source: ransomware.live, Greater Miami Convention & Visitors Bureau, discovered 2026-12-29 19:56 UTC — https://www.ransomware.live/id/R3JlYXRlciBNaWFtaSBDb252ZW50aW9uICYgVmlzaXRvcnMgQnVyZWF1QHJoeXNpZGE
Source: ransomware.live, Howard McCray, discovered 2026-12-29 20:22 UTC — https://www.ransomware.live/id/SG93YXJkIE1jQ3JheUBEYXJrIFByb2plY3Q
Source: ransomware.live, Dorsey Trailer, discovered 2026-12-29 21:21 UTC — https://www.ransomware.live/id/RG9yc2V5IFRyYWlsZXJARGFyayBQcm9qZWN0
Source: ransomware.live, Oliva & Associates CPAs, discovered 2026-12-29 22:04 UTC — https://www.ransomware.live/id/T2xpdmEgJiBBc3NvY2lhdGVzIENQQXNAaW5zb21uaWE
Source: ransomware.live, blendresorts.com, discovered 2026-12-29 22:05 UTC — https://www.ransomware.live/id/YmxlbmRyZXNvcnRzLmNvbUBtM3J4

## Defensive tools and advisories

**No new defensive-tool release verified in this window**
- The CISA KEV alert and catalog update above are the only new defensive advisory verified in-window.
- Help Net Security’s Defused CEO interview was published 2026-12-29T07:00:55Z (02:00:55 EST), before the window, and was excluded. Source: https://www.helpnetsecurity.com/2026/12/29/simo-kohonen-defused-ai-agent-attacks/
- No new open-source scanner or defensive utility with an in-window primary release timestamp was verified.

## Coverage notes

- Verified events: 2 — one KEV batch containing 4 CVEs and one ransomware aggregate batch containing 9 unverified claims. The 13 underlying units are not double-counted as 13 separate events. No “Just missed the window” footnotes are included.
- Ledger dedupe suppressed: 17 candidate events, counting each prior leak batch as one aggregate event and including the prior Pulumi `missed:` footnote. Suppressed matches included PaperCut, ByteDance UI-TARS, mailcow/SOGo, iOS Defender, Citrix, the Halo2Shell update, Google, the Anthropic Umber Finch update, Fabrik, upload-server, the Pulumi footnote, the SonicWall/Movable Type/Rocket KEV entries, Deloitte, and the two prior leak batches.
- NVD sweep: 187 records fetched for 2026-12-29T17:20:00Z–22:21:00Z. Only the in-window CISA KEV phase was promoted from the vulnerability track. Other high-severity candidates were excluded because their original disclosure or mandatory fix predated the window or matched the ledger. Examples: Netis WF2419E (researcher submission/vendor notification November 13), DrayTek (fix November 6), Omada Controller (fix builds October 13/December 12), NUglify (December 23), S3Proxy (December 27), MikoPBX (October 23), Ruby debug (December 10), NocoBase (December 26/27), dj-rest-auth (December 27), Microweber (November 19), Meteor (November 12), HTML Minifier (December 28), adm-zip (December 28), Vigil (December 29 01:31 UTC), Krayin CRM (November 6), Serialize JavaScript (December 4), FirstWave NMIS (December 17), and Skyvern (December 29 09:59 UTC).
- Pre-window/boundary exclusions also included BunkerBuster (underlying disclosure December 22), QEMU/netcup (article 11:07 EST), Laravel Livewire (07:31 EST), Lantern VPN (23:07 EST December 28), Ansible Galaxy (22:17 EST December 28), Phoenix Contact (03:22 EST), Intel Etherscape (December 11), Wyoming’s declaration (11:32 EST), and the Help Net Security Defused interview (02:00:55 EST).
- Recent Breaches and the Vermont/Oregon AG indexes contained December 29 filing leads, but the available records were date-only or showed earlier notice dates; no exact in-window primary timestamp was verified, so they were not promoted. The Innovative Employee Solutions lead was not retried after the earlier retrieval failure.
- Community/index limitations: Reddit’s anonymous feed returned HTTP 404 and the `--json sub netsec` fallback also returned HTTP 404. The HN Algolia narrow-window query returned three hits, none qualifying as a new in-window event. A browser sweep of BleepingComputer later hit Cloudflare; the initial indexed timestamps were used instead. The Netis GitHub issue URL returned 404, so it was not used as evidence.
- Indexes and sources searched: BleepingComputer, The Hacker News, SecurityWeek, Help Net Security, CISA advisories and KEV JSON, NVD/CVE.org, GitHub advisories/releases, VulnCheck, VulDB, CAREL, RansomLook, ransomware.live, Recent Breaches, HN Algolia, and Reddit.
