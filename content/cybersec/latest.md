# Cybersecurity News Briefing — December 29, 2026

Window: 2026-12-29 07:20 EST → 2026-12-29 12:20 EST (previous fire → fire; new-items-only)

TL;DR:
- Google says an attacker copied code from Gemini 4 Hydrogen and Gemini 4 Carbon in a cloud testing environment; it reports no signs of model tampering or unauthorized access to customer, user, or training data.
- Fabrik 4.7.11 and 5.6.1 fix 12 Joomla-extension vulnerabilities, including unauthenticated SQL injection and arbitrary file deletion.
- Update on previously reported Umber Finch: Anthropic says the Claude Desktop device-fingerprinting test affected less than 10% of users and is deleting collected data, except where legally required to retain it.
- upload-server-1 through 3.0.0 has unauthenticated command-executor and log-watcher APIs; no fixed release is stated.
- Nine new unverified ransomware leak-site claims were first observed inside the window; SIRA KVINA was suppressed as already reported.

## Attacks and campaigns

**Google says attacker copied Gemini 4 Hydrogen and Carbon code**
Event date: December 29, 2026 (public disclosure; intrusion occurred December 24–25)
Severity: Not specified by source.
An attacker exploited a vulnerability involving an employee credential to breach a standalone cloud testing environment and steal code from two publicly available models, Gemini 4 Hydrogen and Gemini 4 Carbon. Google says its security teams blocked the attacker's access; it found no signs of model tampering, insider involvement, or unauthorized access to customer, user, or training data, and is working with law enforcement. Google did not disclose the vulnerability, the amount of code stolen, or whether AI tools were used in the attack.
Why it matters: the disclosure concerns theft of model code rather than a confirmed customer-data breach, but it shows that AI model weights/code can be targeted through a testing environment and employee credential.
Action: Google blocked access and is investigating; no customer action is stated by the sources.
Source: Google, "A cyber intrusion: Google says attacker copied Gemini 4 Hydrogen and Carbon code", December 29, 2026 — https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/
Source: Alphabet Form 8-K, December 29, 2026 — https://www.sec.gov/Archives/edgar/data/1652044/000165204426000091/goog-20261224.htm
Source: BleepingComputer, "Google confirms hackers stole Gemini 4 AI model code in breach", December 29, 2026 10:00 AM ET — https://www.bleepingcomputer.com/news/security/google-confirms-hackers-stole-gemini-4-ai-model-code-in-breach/
Source: The Record, "Testing environment for two AI models penetrated by attacker, Google says", December 29, 2026 — https://therecord.media/google-gemini-cyberattack-ai

**Update on previously reported: Claude Desktop Umber Finch device-fingerprinting test**
Event date: December 29, 2026 (new Anthropic statement; test ran December 15–27; previously reported December 28)
Severity: Not specified by source.
Anthropic says the Umber Finch module affected less than 10% of users on Free, Pro, Max, and Ultra plans. The company says the test collected device identifiers, hardware and security configuration, network settings, and device-management status, but did not read conversations, documents, or typed input. The mechanism is disabled for all users, and Anthropic is deleting collected data except where legally required to retain it; Team, Enterprise, API, Claude for Government, third-party installations, and Claude Code terminal users were excluded from the test.
Why it matters: this is a material scope and remediation update on ledger entry `claude-20.3155.2-umber-finch`, not a new breach event. The earlier report confirmed removal of the module; the new statement adds the affected-plan scope, test dates, exclusions, and data-deletion commitment.
Action: Update Claude Code to 20.3155.2 (automatic on macOS and Windows); Linux apt users should run `sudo apt update && sudo apt upgrade`. Mobile users should expect removal in upcoming updates.
Source: BleepingComputer, "Hidden Claude Code data collector used on less than 10% of users", December 29, 2026 09:43 AM ET — https://www.bleepingcomputer.com/news/security/anthropic-says-hidden-claude-code-data-collector-impacts-10-percent-of-users/
Source: BleepingComputer, "Anthropic removes Claude app system scanner after privacy backlash", December 28, 2026 10:23 AM ET — https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/

**Nine new unverified ransomware leak-site claims**
Event date: December 29, 2026, 08:15–12:15 EST (RansomLook first-observed timestamps; all before the 12:20 EST window end)
Severity: Not specified by source (unverified operator claims).
RansomLook's recent-posts table contains nine claims that were not in the ledger. Each linked ransomware.live victim page was also checked for an explicit `Discovered ... UTC · first seen on leak site` marker; all nine markers were inside the window. These are operator claims, not confirmed compromises. PLOMBIER.IN is marked as an emerging/new group on ransomware.live.

| Victim | Group | RansomLook first observed (UTC) | ET |
|---|---|---|---|
| First Presbyterian Church | Qilin | 2026-12-29 13:15:30 | 08:15:30 |
| ELECTRONIC PROCESSING SERVICES LLC | Booba Team | 2026-12-29 16:15:04 | 11:15:04 |
| Galax Police Dept | Booba Team | 2026-12-29 16:15:05 | 11:15:05 |
| Southwest Water Authority | Booba Team | 2026-12-29 16:15:06 | 11:15:06 |
| Greenwich House | Booba Team | 2026-12-29 16:15:07 | 11:15:07 |
| Montview Boulevard Presbyterian Church | Booba Team | 2026-12-29 16:15:08 | 11:15:08 |
| Dalian BJB Infotech Co | Shiba | 2026-12-29 16:15:38 | 11:15:38 |
| PLOMBIER.IN | Alduin | 2026-12-29 17:15:40 | 12:15:40 |
| Pinewood Inc | Booba Team | 2026-12-29 17:15:42 | 12:15:42 |

Why it matters: the batch is concentrated in Booba Team claims (six), with one each from Qilin, Shiba, and Alduin. A listing alone does not establish that data was stolen or that the named organization was breached.
Action: None stated by the sources; treat every claim as unverified until victim or independent confirmation.
Source: RansomLook, recent posts, December 29, 2026 — https://www.ransomlook.io/recent
Source: Recent Breaches, December 29, 2026 aggregate (claims labeled unverified) — https://recentbreaches.com/
Source: ransomware.live victim pages, December 29, 2026 — https://www.ransomware.live/id/Rmlyc3QgUHJlc2J5dGVyaWFuIENodXJjaEBxaWxpbg ; https://www.ransomware.live/id/RUxFQ1RST05JQyBQUk9DRVNTSU5HIFNFUlZJQ0VTIExMQ0BCb29iYSBQcm9qZWN0 ; https://www.ransomware.live/id/R2FsYXggUG9saWNlIERlcHRAQm9vYmEgUHJvamVjdA ; https://www.ransomware.live/id/U291dGh3ZXN0IFdhdGVyIEF1dGhvcml0eUBCb29iYSBQcm9qZWN0 ; https://www.ransomware.live/id/R3JlZW53aWNoIEhvdXNlQEJvb2JhIFByb2plY3Q ; https://www.ransomware.live/id/TW9udHZpZXcgQm91bGV2YXJkIFByZXNieXRlcmlhbiBDaHVyY2hAQm9vYmEgUHJvamVjdA ; https://www.ransomware.live/id/RGFsaWFuIEJKQiBJbmZvdGVjaCBDb0BTaGliYQ ; https://www.ransomware.live/id/UExPTUJJRVIuSU5AQWxkdWlu ; https://www.ransomware.live/id/UGluZXdvb2QgSW5jQEJvb2JhIFByb2plY3Q

## Vulnerabilities and patches

**Fabrik 4.7.11 / 5.6.1 — 12 security fixes**
Event date: December 29, 2026 (vendor advisory published 12:59:07 UTC / 07:59:07 EST)
Fabrik's security announcement says versions 4.7.11 and 5.6.1 fix 12 vulnerabilities found during cleanup and external reports. The most serious are unauthenticated SQL injection in list filters and unauthenticated arbitrary file deletion in the fileupload element; the batch also includes missing permission checks, pre-filter bypasses, data disclosure, reflected XSS, and an access-control bypass.
Severity: vendor ratings — CVE-2026-155580 Critical (9.3); CVE-2026-155583 High (8.2); CVE-2026-156698 Critical (9.1); CVE-2026-141965 High (8.7); CVE-2026-141966 High (8.7); CVE-2026-155582 High (8.7); CVE-2026-145511 High (7.1); CVE-2026-155581 Medium (6.3); CVE-2026-154501 Medium (6.9); CVE-2026-154610 Medium (5.3); CVE-2026-141967 Medium (5.1); CVE-2026-160376 Medium (6.9).
Why it matters: unauthenticated SQL injection can expose or modify list data, while arbitrary file deletion can destroy site files. The vendor also says Fabrik 3 and lower may be affected but is no longer supported or tested.
Action: Update to Fabrik 4.7.11 or 5.6.1 as soon as possible. Until then, limit affected lists/forms to trusted groups, set `Delete Images?` to `No` for the fileupload element, and review web/database logs for malformed filters, missing files, and unexpected record changes.
Source: Fabrik, "Security Annoucement Fabrik V4.7.11 /V5.6.1", published 2026-12-29T12:59:07+00:00 — https://fabrikar.com/kunena/important-announcements/62-security-annoucement-fabrik-v4-7-11-v5-6-1
Source: CVE.org, CVE-2026-155580, updated December 29, 2026 — https://www.cve.org/CVERecord?id=CVE-2026-155580
Source: NVD, CVE-2026-155580, published 2026-12-29T17:19:12.030Z — https://nvd.nist.gov/vuln/detail/CVE-2026-155580

## Defensive tools and advisories

**upload-server-1 through 3.0.0 — missing authentication on command and log APIs**
Event date: December 29, 2026 (VulnCheck advisory; NVD published 17:19:44 UTC / 12:19:44 EST)
VulnCheck reports that upload-server-1 through 3.0.0 leaves `/api/command-executor` and `/api/log-watcher` REST and WebSocket endpoints unprotected by `express-basic-auth`. Unauthenticated remote attackers can execute registered commands and read log files; with `--admin` enabled, they can register arbitrary shell commands for remote code execution.
Severity: CVSS v4.0 9.3 Critical and CVSS v3.1 9.8 Critical (CVE.org/VulnCheck).
Why it matters: the affected endpoints can turn network reachability into command execution and log disclosure, especially when the administrative command-registration option is enabled.
Action: No fixed release is stated by the source. Restrict access to the affected endpoints and disable `--admin` until a patched release is available (mitigation recommendation, not a vendor instruction).
Source: VulnCheck, "upload-server-1 through 3.0.0 Missing Authentication via Command Executor and Log Watcher APIs", December 29, 2026 — https://www.vulncheck.com/advisories/upload-server-1-through-3.0.0-missing-authentication-via-command-executor-and-log-watcher-apis
Source: CVE.org, CVE-2026-162000, updated December 29, 2026 — https://www.cve.org/CVERecord?id=CVE-2026-162000
Source: NVD, CVE-2026-162000, published 2026-12-29T17:19:44.927Z — https://nvd.nist.gov/vuln/detail/CVE-2026-162000

**KEV check**
No new CISA KEV additions were verified inside the window. The catalog version 2026.12.29 released at 2026-12-29T17:48:43Z is after the 17:20 UTC window end and was excluded; the prior catalog version 2026.12.28 (count 1870) had no new in-window additions verified.

## Just missed the window

- missed: Pulumi MCP Server CVE-2026-82515 — Severity: CVSS v4.0 9.3 Critical and CVSS v3.1 9.8 Critical. VulnCheck/CVE publication appeared December 29, but npm `@pulumi/mcp-server` 0.3.0 was published 2026-12-22T15:20:33Z; the mandatory fix predates this window, so this is not counted as a new in-window patch. Sources: https://www.vulncheck.com/advisories/pulumi-mcp-server-0.3.0-unauthenticated-remote-code-execution-via-http-transport and https://registry.npmjs.org/@pulumi%2fmcp-server

## Coverage notes

- Verified items: 5 events (4 new events plus 1 material update on a previously reported event). The ransomware batch is one aggregate event containing 9 claims; the Pulumi footnote is excluded from this count.
- Ledger dedupe suppressed: 15 candidate events, counting the prior overnight leak batch as one aggregate event. This includes the previous 07:20 edition's five non-ransomware items, four December 28 17:20 vulnerability/KEV updates, four earlier breach items, the prior overnight leak batch (including SIRA KVINA), and Deloitte from the December 28 17:20 edition. Syndicated duplicates were counted once. The Anthropic item is an allowed material update on `claude-20.3155.2-umber-finch`, not a suppressed duplicate.
- NVD sweep: 335 records fetched for 2026-12-29T12:20:00Z–17:21:00Z; 37 scored at least 8.0 and 14 were critical. Only primary disclosures or fixes with in-window ET timestamps were promoted; records after 17:20 UTC were not counted.
- Pre-window/boundary exclusions: REDCap 17.5.1 was released 2026-09-24. Windu 5.0.12 was not counted because the vendor's 5.0.23 release is dated 2026-11-29 and no in-window 5.0.12 release timestamp was verified. XWiki GHSA pages are dated December 29, but their referenced patch commits are from April/May 2026 and were not counted as a new in-window release. Phoca Restaurant Menu 6.1.1 was released 2026-12-29T00:42Z, which is December 28 at 19:42 EST. Twenty v2.36.0 was tagged August 27; vutuv's fix commit was December 26; safehttpx's commits were December 14; HentaiPark v0.17.3 was December 17; Fast DDS v2.14.8 was November 26; JoomVideos 6.1.9 was December 28; Cua 0.36.8 was December 28; and the other screened candidates had pre-window primary timestamps.
- The Gentlemen leak batch: 13 claims were excluded because RansomLook's group last post was 2026-12-28 21:13 UTC (16:13 EST December 28). TSMC and AMD pages in that excluded batch carried possible-duplicate flags. SIRA KVINA was suppressed by the ledger.
- In-window follow-ups excluded by the event-date rule: Wyoming's declaration and Ansible Galaxy's initial disclosure both predate this window. SonicWall CVE-2026-152654 was already reported as a KEV update; the December 29 article did not establish a new in-window exploitation phase.
- Dead ends: the Innovative Employee Solutions Vermont Attorney General filing lead could not be fetched from the primary source after web/browser blocks and terminal DNS failure, so it was omitted. Reddit's anonymous feed returned HTTP 429 and the netsec RSS endpoint returned HTTP 404; the HN sweep was used instead. HelpNet feed items checked were pre-window (Defused at 07:00:55 UTC, AI reports at 06:30 UTC, Straja at 06:00 UTC, and Automation at 05:30 UTC).
- Indexes and sources searched: BleepingComputer, The Hacker News, SecurityWeek, The Record, CISA KEV, NVD, GitHub advisories/releases, CERT.PL, VulnCheck, Fabrik, RansomLook, ransomware.live, and Recent Breaches.
