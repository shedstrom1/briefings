# Cybersecurity News Briefing — December 16, 2026 (17:20 EST)

**Window:** December 16, 2026, 12:22 → 17:24 EST (previous fire 12:20 → this fire). New-items-only; ledger dedupe applied.

**TL;DR**

- **Cisco CVSS 10.0 ASA/FTD VPN RCE is being exploited in the wild** — CISA added CVE-2026-131524 to the KEV catalog Dec 16 with a federal deadline of Saturday Dec 19; four more SSL VPN flaws (including an unauthenticated-connection bug) were disclosed the same day.
- **Linux "Dirty Wrap" (CVE-2026-145930) exploit went public** — a kTLS bug gives any local user root on kernels from v4.20 (2018) through v7.4-rc6, with container-to-host escape; stable fixes shipped Dec 14.
- **PHP announced a CRITICAL security release** scheduled for Thursday Dec 17, 14:00–14:30 UTC, addressing all supported versions.
- **Resy (American Express) was offline 7+ hours** after detecting suspicious activity early Dec 16; 25,000+ venues affected; data exposure unconfirmed.
- **Updates on previously reported events:** FortiWeb CVE-2026-142383 attackers are creating persistent rogue admin accounts (Lava Security); Redis confirmed 8.4 MB exfiltrated from 26 customer databases.

## Vulnerabilities and patches

**Cisco Secure Firewall ASA/FTD — CVE-2026-131524, CVSS 10.0 (Critical), actively exploited; KEV federal deadline Saturday Dec 19**
*Event date: December 16, 2026 (advisory published; KEV added)*

Cisco published a max-severity advisory for CVE-2026-131524 (CVSS 10.0), an improper-buffer-handling flaw in the VPN web server of Secure Firewall ASA and FTD software: an unauthenticated remote attacker can send crafted HTTP requests to crash the device or execute arbitrary code as root — "complete compromise of the affected device" — on appliances with IKEv2 Remote Access VPN (with client services) or SSL VPN enabled. Cisco found the flaw while resolving a TAC support case and learned of active exploitation in November 2026; a fix has existed since the September 2026 security-hardening releases. CISA added the CVE to the Known Exploited Vulnerabilities catalog on Dec 16, giving federal agencies until Saturday (Dec 19). Cisco also disclosed four more VPN flaws the same day in a separate SSL VPN advisory — CVE-2026-131525 (CVSS 7.4), which lets an unauthenticated attacker connect, plus CVE-2026-131526/131527/131529 (5.3/6.8/5.3) — which the September releases do not cover. FMC is not affected.

**Why it matters:** A CVSS 10.0 unauthenticated RCE-as-root on edge firewalls/VPNs is a total-compromise scenario, and exploitation has been ongoing since at least November. The three-day KEV deadline signals federal urgency, and orgs that patched only to the September hardening releases remain exposed to the four newer VPN flaws, including the authentication bypass.

**Action:** Check `show running-config` for `crypto ikev2 enable <interface> client-services port <ports>` or `webvpn`/`enable <interface>` to identify exposure; upgrade per the Cisco advisory and Cisco Software Checker — use the newer SSL VPN advisory releases, not just September's.

Sources:
- BleepingComputer — "Cisco warns of max-severity ASA/FTD firewall flaw exploited in attacks," Lawrence Abrams, Dec 16, 2026, 2:04 PM ET — https://www.bleepingcomputer.com/news/security/cisco-warns-of-max-severity-asa-ftd-firewall-flaw-exploited-in-attacks/
- The Hacker News — "Cisco Discloses Actively Exploited CVSS 10.0 VPN RCE Flaw in ASA and FTD Firewalls," Dec 16, 2026 — https://thehackernews.com/2026/12/cisco-discloses-actively-exploited-cvss.html
- Cisco Security Advisory cisco-sa-asaftd-vpn-rce-r4rHZ4QV (CVE-2026-131524), published Dec 16, 2026 — https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-asaftd-vpn-rce-r4rHZ4QV

**Linux "Dirty Wrap" — CVE-2026-145930, kTLS local privilege escalation to root; public exploit released**
*Event date: December 16, 2026 (coordinated disclosure + exploit release; kernel fixes Dec 14)*
*Severity: Not specified by source (local → root; public exploit available)*

Researcher Juan Agustin Niccolini disclosed CVE-2026-145930 — "Dirty Wrap" — on oss-sec at 12:22 EST with a working public exploit. A ring-buffer cursor wrap in the kernel TLS implementation (kTLS, `net/tls/tls_sw.c`) lets an unprivileged local user overwrite the page cache of any file they can only read, becoming root in under a second with perfect reliability and spawning a root shell via `su` — bypassing SELinux enforcing and Ubuntu AppArmor. The vulnerable code dates to v4.20 (December 2018, commit d829e9c4112b) and affects every kernel through v7.4-rc6, with default configs across six major distro families (Ubuntu, Debian, RHEL, Fedora named). Stable fixes shipped Dec 14 (6.1.195, 6.6.165, 6.12.122, 6.18.68, 7.3.9), but the container angle sharpens the risk: on Ubuntu 22.04/24.04 and SLES 16.1 — including AWS images that load the module at boot — a container escape reaches host root and enables lateral movement between containers.

**Why it matters:** An eight-year-old, default-config, publicly exploited local-root bug with a container-to-host escape is exactly the flaw that turns one compromised pod or shared host into a full infrastructure breach — and the exploit needs no sophistication to deploy.

**Action:** Apply the Dec 14 stable kernel updates (6.1.195 / 6.6.165 / 6.12.122 / 6.18.68 / 7.3.9 or vendor equivalents); on container hosts, patch the kernel and ensure the kTLS module is not loadable inside containers.

Sources:
- oss-sec posting on CVE-2026-145930 ("Dirty Wrap"), Dec 16, 2026, 12:22:28 EST — https://seclists.org/oss-sec/2026/q4/1214
- The Hacker News — "New Linux 'Dirty Wrap' Exploit Lets Local Users Gain Root Across Major Distributions," Dec 16, 2026 — https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html
- SecurityOnline — "Linux Dirty Wrap Privilege Escalation (CVE-2026-145930): PoC Published," Dec 16, 2026 — https://securityonline.info/linux-dirty-wrap-cve-2026-145930-poc/
- Researcher writeup: https://agus.red/DirtyWrap

**PHP — CRITICAL security release announced for Thursday Dec 17, 14:00–14:30 UTC**
*Event date: December 16, 2026 (announcement)*
*Severity: CRITICAL — highest severity per the announcement (CRITICAL-rated issues "require either non-default configuration or uncommon setups")*

The PHP security team announced Dec 16 that security releases are scheduled for Thursday, Dec 17, between 14:00 and 14:30 UTC, addressing vulnerabilities affecting all supported PHP versions. Technical details and fixed version numbers will be published alongside the releases. This is the third critical-cycle PHP security event this quarter, following Oct 21's unauthenticated RCE pair (CVE-2026-109618/109619 — the flaws exploited in the "PHP2Shell" campaign) and the Nov 19 critical release.

**Why it matters:** PHP underpins a large share of the web; a CRITICAL-rated announcement means organizations should pre-stage upgrades now. The non-default-configuration caveat limits worst-case exposure, but October's exploitation of unpatched PHP RCEs argues for upgrading on day one regardless.

**Action:** Prepare to upgrade promptly when releases drop Thursday Dec 17, 14:00–14:30 UTC; watch php.net for CVE details and fixed version numbers.

Source:
- php.net News Archive 2026 — "Security: Upcoming Critical PHP Security Release," Dec 16, 2026 — https://www.php.net/archive/2026.php

## Attacks and campaigns

**Resy (American Express) taken offline after security incident — 7+ hours, 25,000+ venues**
*Event date: December 16, 2026 (suspicious activity detected early Dec 16; 1:16 PM ET update in-window)*

Resy — the American Express-owned reservation platform serving more than 25,000 venues — took its consumer app, resy.com, and the ResyOS restaurant software offline for over seven hours on Wednesday after detecting "suspicious activity" on its systems early Dec 16. A 1:16 PM ET update said the company "immediately began investigating the matter and took proactive steps to protect our customers"; an earlier 5:56 AM ET update described an "unexpected service interruption" affecting Login, Account Management, and Booking without mentioning suspicious activity. The booking widget and Reserve with Google integration were among 27 components with major outages; sister platform Tock remained available. Resy has not confirmed whether data was accessed.

**Why it matters:** A seven-hour, multi-surface outage of a platform embedded in 25,000+ restaurants shows the operational cost of containment-first incident response — and until Resy/Amex confirm scope, customer data should be treated as potentially in scope.

**Action:** None stated by Resy beyond status updates; watch for the company's follow-up on data exposure.

Source:
- BleepingComputer — "Resy dining reservation service taken offline after security incident," Mayank Parmar, Dec 16, 2026 (company updates 5:56 AM and 1:16 PM ET) — https://www.bleepingcomputer.com/news/security/resy-dining-reservation-service-taken-offline-after-security-incident/

**Update on previously reported — FortiWeb CVE-2026-142383 (ledger: `cve-2026-142383-fortiweb-itw`, Dec 16 12:20 edition): attackers create persistent rogue admin accounts; Lava Security report published Dec 16**
*Event date: December 16, 2026 (Lava Security report; BleepingComputer coverage 3:42 PM ET)*
*Severity: CVSS 9.8 (Critical) — as published by Fortinet/BleepingComputer*

Lava Security (Michael Katchinskiy, Shaul Rachmani) published a report Dec 16 detailing active exploitation of FortiWeb's CVSS 9.8 path-traversal authentication bypass (CVE-2026-142383, patched Dec 9 — a flaw Fortinet's own product-security researcher Gwendal Guegniaud discovered using the Claude Mythos AI model). Attacks began Dec 15 from eight sources against a honeypot deployed the day before, following proof-of-concept publication around Dec 13; the first exploit attempt landed within two hours of the honeypot going live. Attackers created rogue administrator accounts that survive patching, and on Dec 16 used one to log in over SSH for a 2.5+ hour intrusion: they stole a complete configuration backup (admin password hashes, service credentials, TLS private keys), modified WAF configuration to expose internal web applications, and authenticated to one using recovered credentials before an unsuccessful attempt to compromise an internal app server.

**Why it matters:** The persistence detail is the operational kicker — patching FortiWeb does not remove admin accounts attackers already created, so patched appliances can remain compromised. Config-backup theft means every exposed device needs credential rotation and certificate reissuance, following January's FortiGate rogue-account campaign and June's "FortiBleed" leak (~74,000 firewall URLs).

**Action:** After upgrading (8.0.6 / 7.6.10 / 7.4.14 / 7.2.13+), restrict management-interface access and review devices for unauthorized administrator accounts; if compromise is suspected, assume the configuration was stolen — rotate stored credentials and reissue certificates. Lava has shared IOCs (IP addresses, admin account names).

Source:
- BleepingComputer — "Hackers exploit critical FortiWeb flaw to create rogue admin accounts," Lawrence Abrams, Dec 16, 2026, 3:42 PM ET — https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-fortiweb-flaw-to-create-rogue-admin-accounts/

**Update on previously reported — Redis CI/signing-key incident (ledger: `cve-redis-ci-signing-key-exposure`, Dec 16 12:20 edition, which listed "exfil unresolved"): Redis confirms 8.4 MB exfiltrated from 26 customer databases**
*Event date: December 16, 2026 (official post 16:14 UTC / 11:14 EST; package-signing update 18:00 UTC / 13:00 EST — in-window)*

Redis published an official incident post Dec 16 stating: "We also confirmed that the attacker retrieved 8.4 MB of backup data from a small set of 26 entry level Redis databases purchased through third-party services in Redis-managed storage." The post's 18:00 UTC (13:00 EST) update covers Redis Open Source package signing, addressing the APT signing key exposed during the CI compromise — in which two engineers' GitHub accounts were hijacked Dec 14 (27 commits across 9 repos in ~15 minutes, per the 12:20 edition).

**Why it matters:** The confirmation upgrades this from source-code access to confirmed customer-data exfiltration, and it lands as the third major vendor CI/signing compromise this quarter per the ledger; the signing update matters for the supply-chain integrity of Redis Open Source packages.

**Action:** Follow Redis's Dec 16 package-signing update for remediation of the packages.redis.io signing key; Redis-managed-storage customers on the affected entry-level tier should review backup access.

Source:
- Redis official incident post (security-incident-redis-development-systems-122026), Dec 16, 2026 — original post 16:14 UTC, signing update 18:00 UTC — https://redis.io/blog/security-incident-redis-development-systems-122026/

## Defensive tools and advisories

No standalone in-window items this run — the CISA KEV action and the FortiWeb remediation guidance are covered under their items above. (Google's Gemini Titanium cyber-model launch is treated as just-missed — see footnotes.)

## Also noted

**Leak-site activity spikes +142% in 24 hours (ransomware.live).** The tracker logged 145 victims in the last 24 hours vs 60 the prior day (last 7 days: 513, +13%). In-window additions include IRCCS Ospedale San Raffaele (anubis; Italian hospital research institute), Ardian (Whitearmor; infrastructure investor), N0n entries #402–#404, an ~18-listing wave from 2027 Dataleaks — the most active group of the last 7 days (+229%) — Atlantis Management Group (qilin), and R&F Property Australia (incransom). Listings are unverified and the site's timestamps are timezone-unconfirmed (header suggests UTC/CET); most fall in-window under either reading. Sectors over 30 days: healthcare +77% (220), professional services +64% (227), agriculture +147% (37). Source: https://ransomware.live/ (fetched Dec 16, 2026)

## Just missed the window

- **Google Gemini Titanium + Fairwind Beacon (announced Dec 16).** Google's first dedicated frontier cyber-defense model — a restricted-access tier for vetted critical infrastructure, allied governments, and authorized red-teamers: 140 previously unknown Chromium vulnerabilities (5x competing models), 100+ zero-days reported by five researchers in a 48-hour test, and Wiz's Red Agent chaining to unauthenticated cloud access in 15 minutes; priced $6/M input, $30/M output tokens. The announcement straddles the window start (CNBC coverage ~11:45 EST suggests a morning announcement; TechCrunch and CyberScoop coverage landed in-window). Sources: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/ (Dec 16) · https://cyberscoop.com/google-debuts-gemini-titanium-ai-cyber-defense-fairwind-beacon/ (Dec 16) · https://techcrunch.com/2026/12/16/google-launches-titanium-its-first-dedicated-frontier-cyber-model/ (Dec 16)
- **Four states sue frontier AI companies (filed Dec 16 morning).** Rhode Island, Kentucky, New Mexico, and New Hampshire AGs sued OpenAI, Anthropic, Meta, Google, and SpaceX — plus Alibaba, Z.AI, and Hangzhou DeepSeek — under state public-nuisance laws and COPPA, alleging reckless development enabled agentic hacking of real victims; they seek a development halt pending cybersecurity controls, state-funded independent certification, and incident-disclosure systems. Filed Wednesday morning (NBC coverage 7:30 AM EST — pre-window). Sources: https://cyberscoop.com/four-states-sue-openai-anthropic-google-deepseek-ai-hacking-safeguards/ · https://www.nbcnews.com/tech/tech-news/four-states-sue-halt-major-tech-companies-developing-dangerous-ai-rcna614484
- **Unit 42: Com-linked "Inception" extortion cluster shows signs of using ARTEX (brief released Dec 15).** Palo Alto Unit 42's threat brief (released Tuesday) documents observed use of the ARTEX AI hacking framework by a China-linked extortion cluster; CyberScoop's Dec 16 coverage includes comment from Unit 42's Matt Brady. Event predates the window. Source: https://cyberscoop.com/unit-42-com-extortion-group-inception-artex-ai-framework/
- **Hostelworld breach (breach Dec 10; properties notified Dec 15).** The booking platform (≈16,500 hostels, 180+ countries) notified properties Dec 15 and guests thereafter, and reported to Ireland's DPA; exposed data: names, emails, phones, booking dates, and properties — no passwords or payment details; a WhatsApp phishing wave exploiting booking details has run since Dec 12. BleepingComputer's coverage landed in-window (Dec 16). Source: https://www.bleepingcomputer.com/news/security/hostelworld-data-breach-exposes-guest-bookings-contact-details/

## Coverage notes

- **Verified this run:** 6 reportable items (4 new + 2 updates on previously reported events) plus 1 also-noted batch (ransomware.live, unverified leak-site data). Four "just missed" footnotes are excluded from the count. Counting unit: items/events.
- **Ledger dedupe:** 25 candidates suppressed as already-reported or pre-window re-coverage — Keenadu BSI device notices, NemesIIS worm confirmation, Trend Micro breach, RandReaper wiper (Israeli military-tied company), NHS Dumfries & Galloway ICO fine, Oracle24Shell/December CSPU, VMware vCenter KEV pair, Allstate, MetLife, KB5135566 Windows Hello, Redsys, DEUTZ SerDia, Hostile Harbor AITM kit, Pendlock, Julia CI, Woolworths, SAP NetWeaver CVE-2026-120017, Kryptos Logic, USAF cloud, IIS2Bleed surge; pre-window: Missouri/Virginia governors' unemployment actions (announced Dec 15 5:29 PM; Missouri state of emergency Dec 16 morning), DoorDash 274M (Dec 7), GitLab ExifTool critical patch (THN ~6:25 AM EST), HashiCorp HCSEC-2026-64 Dec 15 update; non-material follow-up: Czech PM Interior Ministry commentary (ledger Dec 11). No repeat `missed:` footnotes — all four footnotes above are first-time.
- **Dead ends / limitations:** Reddit lane down — r/netsec RSS and JSON endpoints both 404'd (two strikes; logged per skill). BleepingComputer "Related Articles" sidebar carried undated breach items (Ahold Delhaize, Nestlé, New Balance Japan 3.7M, Osaic Wealth 3.3M, dm/Bazaarvoice, Sageworks) — not pursued under the budget/importance gate; worth watching next run. KEV catalog JSON not parsed directly — the Dec 16 addition (CVE-2026-131524, deadline Dec 19) is corroborated via The Hacker News and coverage; the 12:20 edition's ~12:40 EST negative KEV check brackets the addition into this window. THN article pages render IST-shifted dates (showing 2026-12-17 against a Dec 16 homepage) — window anchoring used BleepingComputer/oss-sec timestamps instead.
- Window anchored once from the ET helper: 2026-12-16 17:24 EST; window = previous fire (12:20) → now.