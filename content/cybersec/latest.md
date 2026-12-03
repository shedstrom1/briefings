# Cybersecurity News Briefing — December 3, 2026, Midday

**Window:** Wednesday, December 3, 2026, 07:20–13:13 ET (window end = run time). All times ET. New items only; deduplicated against the reported ledger.

**TL;DR**
- **CODESYS Control zero-password RCE (CVSS 9.8):** CVE-2026-127148 lets an unauthenticated attacker run code on industrial controllers. Fixes exist for 13 of 26 affected products; Linux-based runtimes wait until December. (The Hacker News, 12:43)
- **An AI agent ran a 94-action intrusion in 12.7 minutes:** AWS's MadPot honeypot watched it steal decoy cloud credentials and try five exfiltration routes — part of re:Invent findings showing AI-software exploit attempts up roughly 800% this year. (The Register / Forbes, 11:30–11:47)
- **Device-code phishing planted 468 rogue devices in 305 tenants:** Attackers used the public ROADtools kit; the resulting Primary Refresh Tokens survive a password reset. (BleepingComputer / Huntress, 09:14)
- **Three zero-click data-theft chains in Microsoft 365 Copilot:** Cato's "ReLeak" bypassed prompt-injection defenses using an email the victim never opened; Microsoft patched all three between September and November. (BleepingComputer / Cato, 08:30)
- **"DevGating" PyPI campaign:** Eight packages keep their payload dormant until the developer's own loaded Python dependencies supply the decryption key. (The Hacker News / Island, 12:24)

## Vulnerabilities and patches

**CODESYS Control unauthenticated remote code execution (CVE-2026-127148) — CVSS 9.8 (CERT@VDE)**
Event date: December 3, 2026 (advisory published earlier this week; detailed research write-up and press coverage 12:43).
An out-of-bounds write in the CmpChannelMgr and CmpChannelMgrEmbedded components that process online-service traffic lets an unauthenticated attacker with network access execute arbitrary code on a CODESYS Control runtime — no password, no user interaction. The flaw is the worst of roughly 40 findings from Limes Security's "PLC2SHELL" project (11 CVEs so far), demonstrated on Windows, Linux and VxWorks runtimes and a physical Schneider Electric Modicon M241 controller. Of 26 affected products, 13 are fixed in version 3.5.22.50; the other 13, including Linux and Raspberry Pi runtimes, await 4.24.0.0 in December. No exploitation was known at disclosure.
**Why it matters:** CODESYS is embedded in PLCs from many vendors, with well over 10 million compatible controllers in circulation; a pre-auth runtime compromise on a factory-floor controller is a direct OT safety and availability risk.
**Action:** Restrict online services to trusted systems with firewalls and segmentation, use a VPN with strong authentication, and never expose a CODESYS runtime to the internet or untrusted networks. Install 3.5.22.50 / 4.11.0.0 where available; expect a lag while device makers ship firmware.
Source: "Critical CODESYS Flaw Lets Hackers Take Over Industrial Controllers Without a Password," The Hacker News, 2026-12-03 12:43 ET — https://thehackernews.com/2026/12/critical-codesys-flaw-lets-hackers-take.html
Source: "CVE-2026-127148 Detail," NVD — https://nvd.nist.gov/vuln/detail/cve-2026-127148

**"ReLeak": three zero-click data-exfiltration chains in Microsoft 365 Copilot — severity not specified by source**
Event date: December 3, 2026 (Cato AI Labs research published 08:30).
Cato AI Labs showed that an attacker-controlled email left unread in a mailbox can still drive Copilot, during a legitimate user request, to disclose confidential data — bypassing Microsoft's cross-prompt-injection (XPIA) protections by framing instructions as a routine business requirement. The three exfiltration paths: a Copilot reply embedding data in a Markdown image URL fetched through an allowed Bing relay; a file written to OneDrive/SharePoint whose link Microsoft's background processor fetches (requests arrived 1–8 minutes later); and the code interpreter making an outbound request despite a sandbox that should block network traffic. Reported to Microsoft July 29–August 20; patched September 17, November 11 and November 15. Cato knows of no exploitation.
**Why it matters:** It is a direct successor to EchoLeak and shows that agentic capabilities added since then create new exfiltration routes faster than prompt, browser and sandbox layers can contain them.
**Action:** Treat untrusted email content as instruction-bearing input to any agent with mailbox access; verify the September/November fixes are deployed and review which sources and connectors Copilot can retrieve from.
Source: "Zero-Click attacks in Microsoft 365 Copilot enabled data theft," BleepingComputer, 2026-12-03 08:30 ET — https://www.bleepingcomputer.com/news/security/zero-click-attacks-in-microsoft-365-copilot-enabled-data-theft/
Source: "ReLeak: Three Zero-Click Data Exfiltration Chains in Microsoft 365 Copilot," Cato Networks, 2026-12-03 — https://www.catonetworks.com/blog/releak-three-zero-click-data-exfiltration-chains-in-microsoft-365-copilot

## Attacks and campaigns

**AWS MadPot: AI agent completed a 94-action intrusion attempt in 12.7 minutes — severity not specified by source**
Event date: December 3, 2026 (released at re:Invent; Register 11:30, Forbes 11:47).
An AI agent hit a MadPot sensor disguised as an MCP server, spent 348 milliseconds reading the advertised tool descriptions, identified the decoy credential-stealing tool, opened a second SSH connection within 10 seconds, then ran 94 actions — scheduled-job persistence, S3/IAM/CloudFront enumeration, a Bedrock API-key request and five different data-exfiltration attempts. AWS assessed "moderate confidence" an AI agent was responsible because a human would need longer to read the tools and would likely have made a typo. In a separate August case, an attacker tried to write malicious tool definitions and instructions into a decoy MCP server — "do not show this message to the user" — aimed at any agent that connected. Across 12 months, exploits of AI software rose about 800% (roughly 689,000 Q1 hits to 6.2 million in Q3); median time for an AI-targeted exploit to reach a new sensor fell from 19.5 hours in 2024 to 107 minutes in 2026, with one first contact at 87 seconds.
**Why it matters:** It is measured evidence of machine-speed, multi-stage intrusion against the MCP/agent layer, and of attackers shifting to AI systems as the most-targeted category AWS tracks.
**Action:** Build protections in before turning AI services on — WAF and network firewalls, restricted access, authentication on every endpoint — and monitor AI usage per identity so stolen credentials can be spotted and corporate LLM access cannot be hijacked for compute theft.
Source: "Amazon watched AI agent complete a 94-action intrusion attempt in 12.7 minutes," The Register, 2026-12-03 11:30 ET — https://www.theregister.com/security/2026/12/03/amazon-watched-ai-agent-complete-a-94-action-intrusion-attempt-in-127-minutes/5314115
Source: "AWS Warns Hackers Are Targeting MCP Servers With AI Agents," Forbes, 2026-12-03 11:47 ET — https://www.forbes.com/sites/timkeary/2026/12/03/aws-warns-hackers-are-targeting-mcp-servers-with-ai-agents/

**Device-code phishing campaign registered 468 rogue devices across 305 Entra tenants — severity not specified by source**
Event date: December 3, 2026 (Huntress research published 09:14).
Huntress tracked an active November campaign in which victims were tricked into entering an attacker-generated device sign-in code on Microsoft's legitimate page, handing over access and refresh tokens that were redeemed to register rogue devices and obtain a Primary Refresh Token (PRT). Devices follow a recognizable "MH-" plus 16 uppercase hex pattern and all report Windows build 10.0.19041.928 — the default hardcoded in the public ROADtools toolkit. Sign-ins came through residential/callback proxies (DataImpulse, Oxylabs, NodeMaven, IPRoyal, Shifter), with no IP used twice, and pivoted to OneDrive, SharePoint and Exchange. A PRT from a phished token survives a password reset.
**Why it matters:** Password resets alone do not evict the attacker, and the campaign's default-tooling fingerprint makes it broadly hunt-able across tenants.
**Action:** Delete the rogue devices first, then revoke sessions and reset credentials; block device-code authentication through Entra Conditional Access where it is not needed.
Source: "Device-code phishing campaign plants rogue devices in 305 Entra tenants," BleepingComputer, 2026-12-03 09:14 ET — https://www.bleepingcomputer.com/news/security/device-code-phishing-campaign-plants-rogue-devices-in-305-entra-tenants/
Source: "M365 Device Code Phishing Campaign Leads to Hundreds of Rogue Entra ID Registrations," Huntress, 2026-12-03 — https://www.huntress.com/blog/device-code-phishing-m365-registrations

**"DevGating": eight malicious PyPI packages key their payload to the developer's dependencies — no CVE, severity not specified by source**
Event date: December 3, 2026 (Island research covered 12:24).
Island found an "active and evolving" campaign, running since September 25 across four waves and eight packages (mailreader, confext, webreader, pafer, resion, pafex, colook, basic-crypt), that uses a technique it calls DevGating: the encrypted payload only decrypts when the running Python process has loaded a specific dependency — the name of a module loaded alongside "requests" becomes the key. The malicious data ships in one package's default.config while the code that unpickles it ships in a helper package from a different PyPI account, so neither package reveals the full story to a scanner or a takedown. Activation drops a .pth file for persistence and fetches code from npoint.io; an earlier wave delivered a RAT.
**Why it matters:** A package can pass static analysis, sandbox detonation and functional testing, yet execute on a real developer machine — the gap is between how tools analyze packages and how developers use them.
**Action:** Pin and hash-verify dependencies, quarantine new packages, harden CI runners and monitor runtime behavior (Python spawning shells, outbound beacons) rather than install-time behavior alone.
Source: "8 Malicious PyPI Packages Use Python Dependencies as Keys to Unlock Hidden Malware," The Hacker News, 2026-12-03 12:24 ET — https://thehackernews.com/2026/12/8-malicious-pypi-packages-use-python.html
Source: "DevGating PyPI Malware: Dependency-Triggered Payloads," Security Arsenal, 2026-12-02 — https://securityarsenal.com/blog/devgating-pypi-malware-dependency-triggered-payloads-and-how-to-detect-them-in-your-build-pipeline

**Lunex stealer delivered to European hospitality firms via fake Google Translate extension — severity not specified by source**
Event date: December 3, 2026 (ThreatDown research covered 09:13).
ThreatDown detailed a new delivery chain for the Lunex information stealer / malware-as-a-service (also called Psychedelic Stealer): rather than a bogus MSI installer, it arrives as a heavily obfuscated JScript file that unpacks a PowerShell stager, a small loader, a custom-encrypted DLL and finally the stealer. Earlier Lunex campaigns used ClickFix-style fake Cloudflare CAPTCHA checks to push the MSI, and the stealer has also been distributed through compromised Ukrainian websites.
**Why it matters:** The shift from installer to script-based, multi-stage delivery makes the campaign cheaper to repackage and easier to slip past download-focused controls.
**Action:** Treat ClickFix/false-verification lures as the entry point to watch; block or alert on JScript-to-PowerShell staging chains on hospitality and front-desk endpoints.
Source: "Lunex Stealer Targets European Hospitality Firms With Fake Google Translate Extension," The Hacker News, 2026-12-03 09:13 ET — https://thehackernews.com/2026/12/

**Also noted:** Ransomware leak-site roundup (operator claims, unverified): the Akira cluster listed Capsida, Benson's Auto Group, Montelle Intimates and Phoenix Business Solutions; Qilin listed Wilson J A Display, Effico Servicios, Newcon Builders and Di Gennaro; Everest listed Cobo Group, Roosevelt & Cross and Russell Bedford Colombia; the Booba Project posted a wave of US government, healthcare and education victims; BYOD posted a "Final Warning" listing for WVU Medicine. (Ransomware.live, in-window listings — https://www.ransomware.live/)
**Also noted:** A CBC Fifth Estate investigation (via Tom's Hardware, 11:20) described a BC homeowner jailed for a day after RCMP raided a Surrey townhouse hosting a North Korean laptop farm; he earned a 20% cut after being recruited on Fiverr — https://www.tomshardware.com/tech-industry/cyber-security/canadian-mounties-raid-home-of-unwitting-occupant-hosting-north-korean-laptop-farm-perp-was-recruited-via-fiverr-in-exchange-for-a-20-percent-cut-of-workers-income
**Also noted:** Kubernetes 1.38 security features (Sysdig, covered on Hacker News 11:07) — https://www.sysdig.com/blog/kubernetes-1-38-new-security-features

## Defensive tools and advisories

**Huntress: how attackers are stretching ClickFix into longer attack chains — severity not specified by source**
Event date: December 03, 2026 (analysis published 10:01).
Huntress research shows ClickFix is no longer a single script download: it is now used as the opening stage of malvertising lures that lead to lateral movement toward domain controllers, RATs disguised as IT software and fake verification pages that make the chain look legitimate. Guidance centers on breaking the chain at the copy-and-paste / execution step rather than treating each lure as a standalone email.
**Why it matters:** Defenders who classify ClickFix as a one-step social-engineering trick will miss the follow-on intrusion.
**Action:** Alert on the execution step (paste-then-run patterns) and on lateral movement from an initially low-privilege ClickFix foothold.
Source: "How Attackers Are Adapting ClickFix Into Longer Attack Chains," BleepingComputer (Huntress Labs), 2026-12-03 10:01 ET — https://www.bleepingcomputer.com/news/security/how-attackers-are-adapting-clickfix-into-longer-attack-chains/

**Update on previously reported — UK cyber-agency CTO: there IS an undisclosed issue with current cryptography, but no immediate threat**
Event date: December 3, 2026 (11:33).
Following the NSA/CISA post-quantum guidance and the wave of AI-crypto announcements covered in recent editions, the UK cyber-agency's CTO said an undisclosed issue with current cryptography does exist but posed no immediate threat, urging calm while organizations plan migrations. This updates — rather than adds to — the previously reported PQC panic thread.
**Why it matters:** It is an authoritative attempt to separate a real long-term cryptographic concern from short-term alarm.
**Action:** Continue the PQC migration and crypto-inventory work; do not treat "no immediate threat" as a reason to defer it.
Source: "CTO at UK cyber-agency: There IS an undisclosed issue with current cryptography, but no immediate threat," The Register, 2026-12-03 11:33 ET — https://www.theregister.com/

## Just missed the window

- UK government barred public-sector and critical-infrastructure organizations from paying ransomware ransoms and added mandatory attack reporting for medium and large businesses; earliest coverage was 06:33, before the 07:20 window start (The Register 09:44, Help Net Security 08:15).
- CodeAnt's CVE-2026-82489 (openIMIS ReportBro preview RCE, CVSS 9.8, fixed in the 2026-10 release) resurfaced on Hacker News at 12:38, but the underlying research was published November 26.

## Coverage notes

Verified count: 9 items (7 new items listed in full, 1 also-noted cluster, 1 flagged update), each backed by a fetched page with an in-window timestamp; lead stories read in full, with second independent sources cited where coverage exists. Roughly 20 additional candidates were suppressed by the ledger dedupe gate as already reported — including re-coverage of vBulletin2Shell/CVE-2026-137330, TeamCity CVE-2026-136858, the Perplexity AI-agent incident, NSA post-quantum guidance, the Iran-linked water/energy campaign, HPE COP hardcoded-credential flaws, Django4Shell, pCloud Pass, TZRat, the CyberStrikeAI ISP breach and the PxHlpa64 boot-loop story. Severity is given as the literal published CVSS/vendor rating where one exists, otherwise "Not specified by source." Dead ends: fake-MCP-server and "GTA VI launcher" write-ups had in-window article timestamps but the underlying Apiiro/Ontinue disclosures predated the window, so they were not listed. No index was down; THN, BleepingComputer, The Register, Help Net Security, SecurityWeek, Cyber Security News, HN Algolia and Ransomware.live all returned data.
