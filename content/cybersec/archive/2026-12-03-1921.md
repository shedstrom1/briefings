# Cybersecurity News Briefing — December 3, 2026 (Evening)

**Window:** Wednesday, 2026-12-03 13:13 EST → 17:21 EST (previous fire → this fire; new items only). Times below are publication times of the cited pages.

**TL;DR**
- A 21-year-old Linux kernel Netfilter flaw (CVE-2026-139281, CVSS 9.1 per Red Hat) lets crafted IPv6 fragments slip past stateful firewall rules; fixes are out for maintained branches, but Debian and Ubuntu lag.
- The American Bar Association confirms its site has been offline since Nov 24 over "AI-powered malicious activity," as a source alleges a breach and extortion demand — claims the ABA has not confirmed.
- Researchers found at least eight U.S. banks leaking applicants' Social Security numbers to ad platforms including Reddit and X via tracking pixels; only one bank disabled the code.
- The EU Commission's preliminary DSA assessment says Meta likely broke the law by allowing billions of scam-ad impressions on Facebook and Instagram.
- Socket says it has patched every patchable RubyGems CVE, extending automated remediation to the full ecosystem.

## Vulnerabilities and patches

**Critical 21-year-old Linux kernel flaw lets crafted IPv6 packets bypass firewall rules (CVE-2026-139281)**
*Event date: December 3, 2026 (disclosed in-window).*
A flaw in the kernel's Netfilter connection-tracking code (`net/ipv6/netfilter/nf_conntrack_reasm.c`) stores an IPv6 extension-header field position in an 8-bit variable; a long header chain makes it wrap, so conntrack records a different destination than the packet actually reaches. In the published example, a fragmented packet is logged as UDP port 53 (DNS) but delivered to port 9999, letting rules meant to block it pass the traffic. The bug dates to Linux 2.6.15 (January 2006) and requires no credentials or user interaction. Severity: **9.1 (Red Hat, Critical)**. Upstream fix landed in 7.4-rc1 on Nov 1; first fixed releases include 5.10.275, 6.1.193, 6.12.119, 6.18.65 and 7.3.6. No in-the-wild attacks confirmed. The patch carries the trailer "Assisted-by: Codex:gpt-5," but the role of AI is unspecified.
**Why it matters:** This is a stateful-firewall bypass on a nearly ubiquitous code path — where a host's own firewall is the only barrier, exposed services are reachable regardless of rules. The long gap between the public patch (Aug 22) and the CVE this week widens the window for unpatched stable distributions.
**Action:** Red Hat suggests disabling IPv6 where it is not needed; update to a listed fixed kernel when available (Debian stable and Ubuntu kernels were still awaiting fixed packages at publication).
Source: The Hacker News, Dec 3, 2026 13:23 EST — https://thehackernews.com/2026/12/critical-21-year-old-linux-kernel-flaw.html
Source: BleepingComputer, Dec 3, 2026 14:21 EST — https://www.bleepingcomputer.com/news/security/critical-21-year-old-linux-flaw-lets-hackers-bypass-ipv6-firewall-rules/

## Attacks and campaigns

**American Bar Association site offline over "AI-powered malicious activity"; breach and extortion alleged**
*Event date: December 3, 2026 (new claims disclosed in-window).*
The ABA told BleepingComputer it proactively took its website offline on Nov 24 amid what it calls "a high volume of AI-powered malicious activity," and that it remains down for remediation and testing with no restoration date. A source told the outlet on Dec 2 that the association suffered a breach and received an extortion demand, and that its IT team was working around the clock; BleepingComputer says it could not independently verify those claims, and the ABA declined to answer whether its systems were breached. Separately, the State Bar of Texas said its main systems were restored with no evidence of data impact, but disclosed a distinct network incident affecting TexasBarCLE information for about 3,439 Texas customers who purchased in September and October. Severity: **Not specified by source.**
**Why it matters:** A second major U.S. legal body disrupted in the same week, with an unverified extortion claim attached, fits a pattern of professional-services targets and highlights how little technical detail associations disclose while remediating.
**Action:** ABA members should watch for phishing and should not expect membership suspensions while renewals are unavailable; event registration continues via the third-party Cvent platform.
Source: BleepingComputer, Dec 3, 2026 16:39 EST — https://www.bleepingcomputer.com/news/security/american-bar-association-battles-ai-powered-cyberattack/
Source: OSINTSights (re-cover of BleepingComputer), Dec 3, 2026 — https://osintsights.com/american-bar-association-battles-ai-powered-cyberattack

**At least eight U.S. banks leaked applicants' SSNs to Reddit, X and other ad platforms via trackers**
*Event date: December 3, 2026 (research disclosed in-window).*
Researchers Sam Jadali and Subham Chatterjee of Melurna monitored browser traffic while filling out online account applications and found banks sending names, emails, phone numbers, driver's-license numbers and Social Security numbers to advertising and analytics firms in real time — even when the form was never submitted. Northwest Bank shared SSNs and driver's-license numbers with Reddit along with account and routing numbers during an eight-week acquisition campaign, and paused it after being contacted. CIT Bank (First Citizens, >$100B assets) was still sending SSNs to X and analytics firm Acoustic; the researchers notified it in late October and received no reply. Hashes can be reversed, particularly numeric-only SSN hashes, and the FTC has long warned hashing does not anonymize data. Severity: **Not specified by source.**
**Why it matters:** This is server-side exposure of the most sensitive identifiers to third parties under a "hashed, therefore anonymous" assumption that regulators reject — a quiet, large-scale data-supply-chain problem affecting prospective customers who never became customers.
**Action:** Only one of eight notified banks removed the code; others had not responded. Treat "hashed" claims as non-anonymous, and audit third-party trackers on any form collecting regulated identifiers.
Source: TechCrunch, Dec 3, 2026 (surfaced on Hacker News 17:14 EST) — https://techcrunch.com/2026/12/03/us-banks-are-sharing-social-security-numbers-with-advertising-giants-reddit-and-x/

**EU Commission: Meta likely broke the Digital Services Act by allowing scam ads**
*Event date: December 3, 2026 (preliminary finding announced in-window).*
The Commission's initial assessment — not a final ruling and carrying no immediate fine — found Meta repeatedly failed to assess and mitigate scam ads on Instagram and Facebook, with fraudulent ads garnering billions of impressions in the EU. It says Meta overlooked tactics such as AI-generated public figures promoting bogus investments that led to fake sites requesting payment details, and failed to learn across four annual risk assessments. Meta "firmly rejects" the findings and says it removed 16 million scam-linked accounts and 159 million scam ads in the past year. Fines for confirmed DSA breaches can reach 6% of global annual turnover. Severity: **Not specified by source.**
**Why it matters:** It advances a 2024 probe toward a decision and puts AI-generated impersonation scams at the center of a major platform-enforcement action.
**Action:** Meta may respond before a final decision; no immediate compliance step for users beyond vigilance toward investment-style ads.
Source: The Record, Dec 3, 2026 15:18 EST (updated 15:35 EST) — https://therecord.media/ec-says-meta-likely-broke-law-scam-ads

## Defensive tools and advisories

**Socket says it has patched every patchable RubyGems CVE**
*Event date: December 3, 2026 (announced in-window).*
Security firm Socket announced Socket Zero, an automated remediation platform that applies dependency upgrades and code patches across the RubyGems ecosystem, extending earlier work that delivered free patches for all patchable critical CVEs to high-, medium- and low-severity advisories published before Dec 1, 2026. Only critical patches are free; others require the paid add-on. Engineer Mikola Lysenko says ~12% of affected package versions fall outside patching scope (changes that break functionality, malware advisories, prereleases), and that frontier models sometimes refuse security-repair tasks. The company plans to extend the approach to Maven and NuGet, where compiled artifacts complicate patching. Severity: **Not specified by source.**
**Why it matters:** It targets remediation asymmetry — AI has made finding flaws far easier than fixing them — by doing the validation work once for many downstream consumers.
**Action:** RubyGems users can take free critical patches; enterprise teams can evaluate Socket Zero for non-critical advisories.
Source: The Register, Dec 3, 2026 14:08 EST — https://www.theregister.com/security/2026/12/03/socket-polishes-rubygems-to-make-packages-nearly-flawless/5314385

## Also noted

- DoorDash posted an undated help-center notice saying "unauthorized actors used AI tools" in November to access mostly contact data (names, emails, phone numbers, delivery addresses); it says no payment, bank or password data was taken and law enforcement and an outside firm are involved. The notice has no publication timestamp and the incident post-dates the window's discovery period, so it is **not** counted as a verified in-window item — flagged here only because it surfaced on Hacker News at 16:52 EST. https://help.doordash.com/en-us/consumers/article/november-2026-security-incident

## Just missed the window

- CISA added CVE-2026-87887 (Acronis Backup incorrect authorization / info disclosure, actively exploited) to the KEV catalog, raising the count to 1,811 in catalog version 2026.12.03 — released 12:50 EST, 23 minutes before this window opened. Acronis advisory: https://security-advisory.acronis.com/advisories/SEC-12645 (first time footnoted; will not recur).

## Coverage notes

Verified this run: **5 in-window items** (1 vulnerabilities/patches, 2 attacks/campaigns, 2 defensive/advisory — counting the Meta DSA finding under attacks and Socket under defensive), plus 1 just-missed footnote. Counting unit = distinct underlying events, each from a fetched page with an in-window timestamp; lead items (Linux CVE, ABA) were read in full and cross-sourced.
Dedupe: **15 candidates suppressed as already reported** in the ledger (notably Nvidia/Inc Ransom 650GB re-cover — the nvidia.com INC claim was already logged at 07:20; vBulletin2Shell CVE-2026-137330; fake Meta Ads Manager apps; Perplexity AI agent; Wireshark 5.0.0; TeamCity CVE-2026-136858; CODESYS CVE-2026-127148; DevGating PyPI; Lunex stealer; device-code phishing/305 tenants; ReLeak Copilot; ClickFix longer chains; UK ransom-payment ban; Windows PxHlpa64 boot issue), plus ~6 items published before the 13:13 window start (Foxconn, Port of Rotterdam, Autodesk cloud sync, NSA PQC guidance, and other pre-window feed entries).
Limitations: the Reddit community lane was unavailable this fire (both `.rss` listing and search endpoints returned HTTP 404); the HN river was walked and contributed two leads (banks/SSN disclosure; the DoorDash notice). BleepingComputer and the CISA KEV JSON were read through alternate routes (web_extract and feed/catalog reads) because Cloudflare verification blocked direct browser loads. The search backend intermittently returned no results; exact-headline lookups and RSS feeds were used instead.
