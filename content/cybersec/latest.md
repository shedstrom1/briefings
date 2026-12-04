# Cybersecurity News Briefing — December 4, 2026 (Midday)

**Coverage window:** 2026-12-04 07:20 → 12:46 EST (previous fire → now; new-items-only). A story is included only when it was first disclosed inside this window; earlier events re-covered today are excluded or footnoted.

**TL;DR**
- **OpenEMR under active attack:** VulnCheck logged 1,053 exploiting requests against eight flaws in the open-source electronic health record platform, starting one day after disclosure — credential theft and PHP webshells in under four minutes.
- **Roblox-themed infostealer at scale:** 820 YouTube videos across 253 channels (≈3 million views) pushed eight malicious Chrome extensions stealing cookies, credentials and form data, including ChatGPT, Claude and Gemini sessions.
- **CJDoor passive backdoor:** JPCERT/CC documented a Linux implant that never beacons, hiding its command channel inside the encrypted cjdns mesh and tied to UAT-7810's LapDogs relay network.
- **Polish public health institute restricts IT access** after a November 30 cyber incident, disconnecting partner systems as a precaution.
- **"Vibe hacking" analysis** from Gen Digital warns that AI agents let novices tamper with devices while often leaving security updates blocked and debug access open.

## Vulnerabilities and patches

**OpenEMR electronic health record flaws exploited within 24 hours of disclosure**
*Event: 2026-12-04 (VulnCheck report). Severity: Not specified by source for the individual CVEs.*
Threat actors began exploiting eight OpenEMR vulnerabilities on November 9, one day after five CVEs were issued. VulnCheck's canaries captured 1,053 OpenEMR-specific attacks through November 27 from 14 IPs in seven countries, led by CVE-2026-124469 fee-sheet SQL injection (594 attacks), CVE-2026-124450 arbitrary file read/write (168) and CVE-2026-124490 (105). Post-exploitation was mostly credential theft and PHP shell deployment in under four minutes; one IP used CVE-2026-124469 plus CVE-2026-32238 OS command injection to drop a multi-architecture implant with an SSH backdoor. More than 100,000 providers use OpenEMR, serving an estimated 200 million patients. The flaws were not in CISA's KEV catalog as of publication.
**Why it matters:** Fast exploitation of a healthcare EHR platform puts patient records and clinic operations at direct risk, and the absence of a KEV entry means federal-mandated patch prioritization will not flag it.
**Action:** Upgrade to OpenEMR 8.5.0 (fixes all eight); if that is not immediate, restrict internet access to affected systems and hunt for webshells and added SSH keys on any previously exposed instance.
Source: BleepingComputer, "OpenEMR healthcare software bugs exploited for credential theft," 2026-12-04 08:05 EST — https://www.bleepingcomputer.com/news/security/openemr-healthcare-software-bugs-exploited-for-credential-theft/

**Zoho ManageEngine December batch fixes 11 flaws including CVSS 9.8 RCE**
*Event: 2026-12-04 (security bulletin coverage). Severity: CVSS 9.8 for CVE-2026-121827.*
Zoho patched 11 ManageEngine vulnerabilities, led by a CVSS 9.8 remote code execution flaw in Applications Manager tracked as CVE-2026-121827. Updated builds are available. No in-the-wild exploitation was reported with the bulletin.
**Why it matters:** ManageEngine products sit in privileged management planes; a maximum-severity unauthenticated RCE there is a high-value foothold even without current exploitation evidence.
**Action:** Apply the December builds to Applications Manager and other affected ManageEngine products.
Source: Daily Security Online (SecurityOnline.info) feed, 2026-12-04 16:23 UTC — https://securityonline.info/feed/

## Attacks and campaigns

**820 YouTube videos funnel Roblox players to credential-stealing Chrome extensions**
*Event: 2026-12-04 (Check Point report). Severity: Not applicable (malware campaign).*
Check Point found 820 videos on 253 channels, with at least 3 million combined views, advertising fake Roblox tools — multi-account managers, shaders, game and clothing copiers. They pointed to eight malicious Chrome extensions hosted on Roblox-named domains; all 62 analyzed samples exfiltrated cookies, 14 targeting Roblox cookies only. Targets included email, messaging, social and AI accounts (ChatGPT, Claude, Gemini), and some extensions captured passwords, card data and crypto wallet recovery phrases from web forms. Several supported browser commands from C2, and a Windows launcher used ClickFix to add an infostealer that also hijacked clipboard crypto addresses. About a third of the channels were themselves compromised. The campaign showed signs of AI use, including an AGENTS.md file aimed at coding agents.
**Why it matters:** It industrializes session-cookie theft against a young user base and reuses hijacked legitimate channels, undercutting trust-based detection.
**Action:** Install extensions only from the Chrome Web Store, avoid unofficial game tools, and treat any browser that ran one of these extensions as potentially carrying a persistent cookie stealer.
Source: BleepingComputer, "Hackers use 820 YouTube videos to spread Roblox-themed malware," 2026-12-04 09:15 EST — https://www.bleepingcomputer.com/news/security/hackers-use-820-youtube-videos-to-spread-roblox-themed-malware/

**CJDoor: a passive Linux backdoor that hides in an encrypted mesh**
*Event: 2026-12-04 (JPCERT/CC disclosure). Severity: Not applicable (malware).*
JPCERT/CC found CJDoor in open directories on two servers tied to UAT-7810, the actor Cisco Talos links to the LapDogs operational-relay-box network. Built for 64-bit MIPS devices, the implant reuses the legitimate cjdns project to create an encrypted IPv6 overlay: instead of beaconing outbound it listens on a random UDP port and waits for the operator to connect, giving defenders no periodic C2 traffic, DNS trail or reputation signal. It adds 14 commands including shell execution and reverse shell, plus 24 commands folded into existing cjdns modules, and deletes its config and executable on startup from a saved configuration. Rekoobe and a Linux tunneling driver were found alongside it. JPCERT/CC did not establish the delivery vector or infection scale.
**Why it matters:** Passive, overlay-based C2 defeats egress-based and beaconing detections; ORB nodes also launder attack traffic through compromised residential gear.
**Action:** Baseline Linux and edge-device process inventories, alert on unexpected cjdns/UDP listeners and fc00::/8 traffic, and rebuild confirmed nodes from known-good media.
Source: Cyber Security News, "New Linux Backdoor Could Let Hackers Secretly Control Devices Through Encrypted Networks," 2026-12-04 08:27 EST — https://cybersecuritynews.com/new-linux-backdoor/
Source: Security Arsenal, "CJDoor: Linux Passive Backdoor Abusing cjdns," 2026-12-04 — https://securityarsenal.com/blog/cjdoor-linux-passive-backdoor-abusing-cjdns-detection-and-remediation-guide-for-lapdogs-orb-infrastructure

**Poland's National Public Health Institute restricts IT access after cyber incident**
*Event: 2026-12-04 (institute statement). Severity: Not specified by source.*
The National Institute of Public Health (PZH) said it detected a cyber incident on November 30 and has restricted access to its IT systems and disconnected them from partner institutions' systems as a precaution. CSIRT NASK, CSIRT CeZ and the Central Cybercrime Bureau are investigating. Key services, including patient-facing ones, reportedly continue to operate.
**Why it matters:** An incident at the body that tracks infectious disease and monitors public health raises both data-protection and continuity concerns during an active respiratory season.
**Action:** Partner organizations should verify the integrity of data exchanges with PZH and follow the incident response teams' guidance.
Source: The Record, "Polish public health institute restricts IT access after cyber incident," 2026-12-04 10:13 EST — https://therecord.media/polish-national-public-health-institute-cyber-disruption

**Ransomware leak-site roundup (operator claims, unverified)**
As of 17:50 UTC, 67 organizations had been listed in 24 hours by six operators (M3rx 32, The Gentlemen 5, Inception 4), against 51 the prior day. In-window listings included Banco de San Juan (Argentina), Jure Law Firm (Greece) and Jacobi Group (Sweden) via The Gentlemen; Jackson-Madison County Schools via Interlock; Infor via Everest; and a fresh M3rx wave. A separate tracker counted 84 listings in 24 hours. These are posts by the operators, not confirmed intrusions.
Source: Ransomnews, 2026-12-04 17:50 UTC — https://ransomnews.com/ransomware-attacks-today/ ; Ransomware.live — https://www.ransomware.live/

## Defensive tools and advisories

**"Vibe hacking": AI lowers the barrier to device tampering — and to abuse**
*Event: 2026-12-04 (Gen Digital analysis). Severity: Not applicable.*
Gen Digital describes "vibe hacking," in which a user describes a goal in plain language and an AI agent works out the technical steps. Its examples include a developer who used Claude Code to strip unwanted software from a television and a researcher who used Claude to demonstrate a modified webcam that kept recording with its light off. The risks are operational: projects such as dumbtv block OS updates to preserve modifications, and developer debugging access may be left enabled. The article also notes that copied prompts carry the same trust risk as downloaded scripts, and that AI providers should make consequential agent actions understandable before execution, with a record of changes and a way back.
**Why it matters:** Agent-mediated tampering can silently remove security updates and leave remote management access open, turning a convenience tweak into a durable exposure.
**Action:** Keep changes reversible, confirm security updates still arrive, disable debugging and revoke authorizations when finished, and use pre-execution checking for supported agents.
Source: BleepingComputer / Gen Digital, "Vibe hacking: AI lowers the bar for tinkerers and attackers," 2026-12-04 10:00 EST — https://www.bleepingcomputer.com/news/security/vibe-hacking-ai-lowers-the-bar-for-tinkerers-and-attackers/

**CISA KEV: no additions in window (negative check)**
The KEV catalog remained at version 2026.12.03, count 1,811, released 2026-12-03 17:50 UTC; the newest entry was Acronis CVE-2026-87887 (due 2026-12-17). No new exploited-vulnerability alerts or advisories appeared inside this window.
Source: CISA KEV catalog — https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json

## Just missed the window

- Operation Silent Payout — Hunt.io's report (published 2026-12-03) tied three Chilean SMS-gateway compromises, a Correos de Chile phishing kit and a payment-processor intrusion to roughly CLP 249 million (≈$265,000) in fraudulent payouts via a stolen signing key and mTLS certificate; in-window Security Affairs coverage does not move the underlying disclosure into this window. https://hunt.io/blog/operation-silent-payout-payment-fraud-latin-america
- SEVA laundering service takedown — EU/US operation announced 2026-12-03 (action Dec 1–2): four arrests, 12 million messages and accounting records seized, $620 million in Bitcoin turnover traced; used by Conti, Rhysida and Trickbot. https://www.theregister.com/security/2026/12/04/eurocops-crack-cash-cleaning-platform-used-by-conti-trickbot-arrest-4/5314622
- PhantomScan — LevelBlue SpiderLabs' loader abusing a signed Canon scan utility via DLL sideloading was published 2026-12-03, ahead of the window. https://www.levelblue.com/blogs/spiderlabs-blog/phantomscan-a-multi-stage-malware-loader-abusing-canons-signed-scan-utility
- Texas Commission on Environmental Quality cyber incident — disclosed 2026-12-02; in-window follow-ups only. https://www.texastribune.org/2026/12/02/texas-tceq-technology-outage-cybersecurity/

## Coverage notes

Verified this run: 5 substantive in-window items (4 read in full) plus 3 minor/negative-check items; 4 out-of-window events footnoted once. Ledger dedupe: roughly 30 candidates were suppressed as already reported — notably DoorDash, Woolworths, Acquia, Acronis CVE-2026-87887, TeamCity CVE-2026-136858 exploitation, Meta/DSA, device-code phishing (305 tenants), vBulletin2Shell, UAT-10147, Patchwork, ReLeak Copilot, Netkit, CODESYS, Linux netfilter CVE-2026-139281, DevGating, Chrome P-256 distrust, UK ransom ban, Django4Shell and the EAGERBEE/ShadowCloud re-covers. Both just-missed footnotes and all reported items were checked against the ledger before inclusion.
Dead ends: the Reddit r/netsec lane returned 404 then 429 (anonymous backend unavailable — logged, not chased); CISA alerts RSS and all-guidance pages 404'd, so the KEV JSON was used instead; the web search backend intermittently returned "No results found," so outlet RSS feeds carried discovery. The Hacker News river yielded only re-covers of already-reported items. No padding with out-of-window stories.
