# Cybersecurity Briefing — Dec 18: SonicWall SMA1000 9.8 Bypass; VMware VM-Escape Patches; Iranian RandApp Espionage

**Window:** Thu 2026-12-17 17:20 → Fri 2026-12-18 07:21 EST (previous fire → now; new-items-only per ledger)

**TL;DR**
- **SonicWall SMA1000 critical auth bypass (CVE-2026-152654, CVSS 9.8)** — patched Thursday amid "suspected exploitation attempts"; upgrade to 12.4.3-04052 and lock down the management interface now.
- **Broadcom ships VMware VMSA-2026-0012** — 13 flaws including three critical (9.3) VM-escape bugs; the vCenter 9.0.x fix is still pending.
- **Iranian "RandApp" espionage campaign (Iru)** — fake Atlantic Council / CBS News lures delivering DotNetAgent (macOS) + umpdc.dll (Windows) backdoors aimed at policy experts.
- **Acronis cPanel & WHM backup plugin exploited again** — third and fourth exploited flaws (CVE-2026-152070 + CVE-2026-152079, 8.8) in "limited, targeted attacks"; fix 1.9.3.1039.
- **Deloitte breach quantified** — Texas AG filing: ~389,450 employees' SSNs + bank-routing numbers exposed (update to the Dec 11 item).

## Vulnerabilities and patches

**SonicWall warns of critical SMA1000 authentication bypass targeted in attacks (CVE-2026-152654)**
Event: advisory SNWLID-2026-0024 + fix published Thu, Dec 17, 2026; BleepingComputer / The Hacker News coverage Dec 18.

SonicWall released fixes for a critical (CVSS 9.8) authentication bypass in the management-console REST API of SMA 1000 Series appliances (6210, 7210, 8200v) running firmware 12.4.x. The vendor advisory (published Dec 17) says it "has been made aware of suspected exploitation attempts targeting this vulnerability. However, exploitation affecting customer systems remains unconfirmed." A remote unauthenticated attacker who can reach the management interface could bypass authentication; the fix is build 12.4.3-04052 (up from the vulnerable 12.4.3-03670).

Why it matters: SMA 1000 units are remote-access / converged-network gateways that are frequently internet-exposed, and a 9.8 unauthenticated management-API bypass is a takeover-grade flaw. SonicWall management interfaces have been a recurring target through 2026, and admins who applied earlier 12.4.3 fix levels (e.g. 03670) remain vulnerable.

Action: upgrade SMA 1000 Series to 12.4.3-04052; restrict management-interface access (TCP 8443, SSH TCP 22) to trusted admins; hunt for signs of suspected exploitation.

Source: "SonicWall warns of critical SMA1000 flaw targeted in attacks" — BleepingComputer (Sergiu Gatlan), Dec 18, 2026
https://www.bleepingcomputer.com/news/security/sonicwall-warns-of-critical-sma1000-flaw-targeted-in-attacks/
Source: Product Notice — SMA 1000 Series 12.4.3 firmware affected by vulnerability (SNWLID-2026-0024) — SonicWall PSIRT, Dec 17, 2026
https://psirt.global.sonicwall.com/vuln-detail/SNWLID-2026-0024
https://www.sonicwall.com/support/notices/product-notice-sma-1000-series-12-4-3-firmware-affected-by-vulnerability/kA1VN000002vTyb0AE

**Broadcom addresses 13 VMware flaws including three critical VM escapes (VMSA-2026-0012)**
Event: advisory released Thu, Dec 17, 2026; coverage Dec 17 evening – Dec 18.

Broadcom released VMSA-2026-0012 covering 13 vulnerabilities across VMware ESX, vCenter, Workstation, Fusion, and Remote Console. Three critical (CVSS 9.3) flaws could allow a VM escape / arbitrary code execution on the host: CVE-2026-149556 (heap out-of-bounds in the SVGA virtual PCI graphics adapter — requires an attacker with admin privileges inside the VM plus 3D acceleration enabled), CVE-2026-149557 (heap overflow in 9PFS shared folders — 9PFS is off by default), and CVE-2026-149558 (VMXNET3). CVE-2026-149568 (8.8) is an out-of-bounds write affecting Workstation/Fusion and Remote Console. Fixes exist for most builds (ESXi 9.1.2.0-25946735, 9.0.2.0200-25953133, 8.0U3m-25926933, Workstation 26H2); the vCenter 9.0.x fix is still pending. The flaws were reported privately and no exploitation is reported.

Why it matters: a guest-to-host escape compromises every VM on an ESXi host, and the pending vCenter fix leaves a gap in the most common centralized management plane. Telco Cloud 5.0.x/5.1.x is also listed as affected.

Action: apply the ESXi/Workstation/Fusion fixes now; watch for the pending vCenter 9.0.x update; disable 3D acceleration and 9PFS shared folders where not needed as interim mitigations.

Source: "Critical VMware Code Execution Flaws" — CyberSecurityNews, Dec 17, 2026
https://cybersecuritynews.com/critical-vmware-code-execution-flaws/
Source: "VMware VMSA-2026-0012 Fixes 13 Flaws, RCE CVE-2026-149556" — SecurityOnline, Dec 17, 2026
https://securityonline.info/vmware-vmsa-2026-0012-cve-2026-149556-rce/
Source: VMSA-2026-0012 — Broadcom Security Advisory
https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39937

**Acronis confirms third and fourth exploited cPanel backup-plugin flaws (CVE-2026-152070, CVE-2026-152079) — update on previously reported**
Event: CVE records + Canadian Centre for Cyber Security alert Dec 17, 2026; The Hacker News coverage Dec 18.

Acronis says attackers used two more flaws in its Backup plugin for cPanel & WHM in "limited, targeted attacks" this week. CVE-2026-152070 (improper authorization in system-log collection) and CVE-2026-152079 (OS command injection) are each rated 8.8 and are local privilege-escalation bugs — an attacker with a low-privileged account on a shared Linux hosting server can escalate. These are the third and fourth exploited plugin flaws since September (after CVE-2026-87886, KEV Sep 16, and CVE-2026-87887, KEV Dec 3). The fixed build 1.9.3.1039 (HF5) also closes four additional unexploited flaws; a separate Plesk extension update (1.8.13.666) fixes four high-severity Plesk flaws with no exploitation reported. CISA had not added either CVE to KEV as of Dec 18.

Why it matters: cPanel/WHM shared hosting places low-privileged customer accounts on the same servers as Acronis's backup plugin, and a local privilege-escalation chain to root inside a backup agent is a hosting-provider-grade risk. The rapid cadence (four exploited flaws since September) suggests sustained targeting of the plugin.

Action: update the cPanel & WHM plugin to 1.9.3.1039 (requires the Cyber Cloud service + protection agent on C26.11; 1.9.4 users downgrade to 1.9.3); update the Plesk extension to 1.8.13.666; after updating, review protection plans and Backup Options for unexpected pre/post-commands; if compromise is suspected, replace the plugin's local API client credentials (delete the client and re-register with a new client ID/secret).

Source: "Hackers Exploit Two More Acronis Backup Flaws in cPanel Privilege Escalation Attacks" — The Hacker News, Dec 18, 2026
https://thehackernews.com/2026/12/hackers-exploit-two-more-acronis-backup.html
Source: CVE-2026-152070 — Rapid7 Vulnerability Database
https://www.rapid7.com/db/vulnerabilities/cve-2026-152070/

(Update on ledger item acronis-sec-12765-sec-12778-exploited, reported Dec 16.)

## Attacks and campaigns

**Iru discloses "RandApp": Iranian espionage campaign using fake Atlantic Council and CBS News lures**
Event: Iru report dated Thu, Dec 17, 2026; The Hacker News / CyberPress coverage Dec 17 ~19:21 EST, CyberScoop Dec 17.

Iru researchers disclosed RandApp, a suspected Iranian government-linked espionage campaign targeting think-tank fellows, former officials, and outside experts. It uses lookalike sites — a fake Atlantic Council portal (meet.atlanticcouncil[.]co) with a bogus Cloudflare check that pushes macOS visitors to paste a ClickFix Terminal command, and a fake CBS News guest-registration page (cbsnews[.]date) — to deliver two backdoors: DotNetAgent (macOS, built with .NET Native AOT, persisted via LaunchAgent com.updatechecker.myrandapp on a 300-second interval with a 60–120 second randomized C2 delay) and a Windows C++ backdoor umpdc.dll (persisted via COM hijack registering a scheduled task "Check System Updates" that launches DataExchangeHost.exe every five minutes; DLL sideloading suspected). Iru says it has identified no recipients or victims as of Dec 14; first activity dates to July 2026.

Why it matters: the campaign weaponizes the meeting/guest-booking routines policy-expert targets follow daily — a lure pattern documented since 2021 — and pairs a novel macOS .NET Native AOT backdoor with a Windows implant, complicating signature-based detection. The fake-Cloudflare + ClickFix delivery is a growing technique to defeat user suspicion.

Action: organizations with policy/defense think-tank exposure should hunt for the listed IOCs (LaunchAgent com.updatechecker.myrandapp; scheduled task "Check System Updates"; DataExchangeHost.exe; umpdc.dll; payloads file2.t / aa.b / comdll.b / wsmsvc.b) and warn staff about lookalike Atlantic Council / CBS News booking pages.

Source: "Suspected Iranian Hackers Use Fake Atlantic Council and CBS News Pages to Deploy Backdoors" — The Hacker News, Dec 17–18, 2026
https://thehackernews.com/2026/12/suspected-iranian-hackers-use-fake.html
Source: "RandApp: Iranian Espionage Campaign" — Iru Blog (Cristian Molina), Dec 17, 2026
https://www.iru.com/blog/randapp-iranian-espionage-campaign
Source: "Iranian espionage campaign targeting academics, former officials" — CyberScoop, Dec 17, 2026
https://cyberscoop.com/iranian-hackers-fake-cbs-news-atlantic-council-randapp-dotnetagent/

**1Password root-cause report: fake job interview led to customer account data theft — update on previously reported**
Event: 1Password root-cause reports published Dec 17, 2026; The Hacker News / BleepingComputer coverage Dec 18.

In two reports published Dec 17, 1Password detailed that its November breach began with a fake job interview on LinkedIn (Nov 14): malware on a developer's personal computer enabled an SSH pivot to a corporate Linux device, theft of an employee's corporate GitHub token (Nov 17), and bypass of release-tag review (Nov 19) to push unreviewed code into production backend services. Attackers "downloaded administrative data pertaining to our customers" in the US environment — names, emails, account details — before a rollback. 1Password found no evidence that encrypted vaults or the keys protecting them were accessed. The reports note AI assistance was plausible (an OpenCode user agent appeared), and a separate class action was filed Dec 2. (A distinct "1Leak" finding by Terra on 1Password browser-extension autofill inference was also covered — reported via bug bounty in October, card digits fixed Dec 1, name matching removed in 8.12.50.20 this week; unrelated to the breach.)

Why it matters: the chain shows how a social-engineering lure plus one stolen developer token can reach production data services and exfiltrate customer account metadata, even though vault contents and keys were untouched. The "AI-assisted" detail adds a new dimension to supply-chain social engineering.

Action: no customer vault action required; affected US customers should review account-metadata exposure. Keep 1Password updated (8.12.50.20+ removes autofill name matching); be aware saved emails may still be inferable via the separate 1Leak autofill issue.

Source: "1Password Hack Began With a Fake Job Interview and Led to Customer Account Data Theft" — The Hacker News, Dec 18, 2026
https://thehackernews.com/2026/12/1password-hack-began-with-fake-job.html
Source: "Security Incident: Root Cause and Remediation (November 2026)" — 1Password Blog, Dec 17, 2026
https://1password.com/blog/security-incident-root-cause-remediation-nov-2026
Source: timeline post decoding to Dec 17, 2026 13:33 EST (corroborates report publication timing)
https://x.com/jedisct1/status/2133631691583607214

(Update on ledger item 1password-backend-github-breach, reported Nov 25.)

**Deloitte breach now quantified at ~389,450 employees via Texas AG filing — update on previously reported**
Event: Texas AG filing first flagged Tue, Dec 15, 2026; BleepingComputer coverage Dec 18, 2026 05:20 EST.

A Texas Attorney General filing (first flagged by BreachTally on Dec 15) quantifies the Deloitte US breach at 389,450 affected employees, including 37,296 Texans. Exposed data: names, SSNs, dates of birth, compensation, financial-account and bank-routing numbers, and corporate credit-card numbers (no expiry/CVV). Deloitte says it identified the incident on Sep 21, 2026, and that only internal personnel payroll records of its US arm were affected — "no clients or client systems were affected" (Managing Director Jonathan Gandal) — with law enforcement and regulators notified and no misuse observed. Notification letters went out Friday; no attribution has been made.

Why it matters: the scale (nearly 390k employees) and inclusion of SSNs + bank-routing numbers make this one of the larger US payroll/personnel-data exposures of the quarter, and the Texas AG filing shows state regulators actively forcing quantification.

Action: affected employees should monitor bank and credit accounts for misuse per the notification letters; no client-side action.

Source: "Deloitte breach exposed payroll data of nearly 390,000 employees" — BleepingComputer, Dec 18, 2026 05:20 EST
https://www.bleepingcomputer.com/news/security/deloitte-breach-exposed-payroll-data-of-nearly-390-000-employees/

(Update on ledger item deloitte-us-payroll, reported Dec 11.)

## Defensive tools and advisories

No new defensive-tool releases were verified in this window. The Dec 17 CISA KEV batch completion (PingAM CVE-2026-133146) is noted under "Just missed the window" below.

## Also noted

- **ransomware.live overnight leak adds (partial sweep; operator claims unverified):** four in-window new victim listings visible at the top of the "Latest victims" list, all dated Dec 18 (site timestamps 08:33–11:25, timezone unconfirmed — roughly 03:33–06:25 EST if UTC): Wilshire Law Firm Sub-Rosa (Professional Services), Whitearmor "response regarding the recent CloudSEK article," Shelby County, Indiana (Rhysida, Government & Defense), Théâtre français de Toronto (Wallstreet, Other). The list was truncated below the fold, so the full overnight count is not established.

## Just missed the window

- **ServiceNow AI Platform critical sandbox-escape RCE (CVE-2026-138442, CVSS 9.3).** ServiceNow shipped updates for three AI Platform flaws — CVE-2026-138442 (unauthenticated script-sandbox escape → arbitrary code execution; PRB2090664), CVE-2026-133518 (access control), and CVE-2026-129922 (XSS). KB3241765 was first published Dec 16 and modified Dec 17; the CVE record was published Dec 17 at 14:46 EST (pre-window — and inside the previous edition's 12:41→17:20 window, though not carried then). The CVE record states "ServiceNow detected limited exploitation of this vulnerability prior to remediation, and customers identified as affected were notified directly," while KB3241765 says "ServiceNow did not identify evidence of malicious exploitation related to these issues" — a conflict reported as published, not reconciled. Updates are deployed to hosted instances; no workaround or IOCs; not in KEV. The Hacker News covered it Dec 18.
  Sources: https://thehackernews.com/2026/12/critical-servicenow-ai-platform-bug.html | https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3241765
- **CISA KEV adds PingAM CVE-2026-133146 (CVSS 9.5) — third of the Dec 17 three-flaw batch.** CISA's Dec 17 alert added three KEV entries: CVE-2026-133146 (Ping Identity PingAM incomplete list of disallowed inputs), CVE-2026-151754 (Barracuda ESG OS command injection), and CVE-2026-154269 (Drupal Core missing authorization). The Dec 17 12:40 edition reported the batch's Barracuda + Drupal additions (ledger kev-dec17-barracuda-esg-drupal-jsonapi) but not PingAM. BOD 26-04 sets federal remediation expectations for KEV entries. The Hacker News covered it Dec 18 (headline references "21 flaws"; the body and CISA confirm three Dec 17 additions).
  Source: https://www.cisa.gov/news-events/alerts/2026/12/17/cisa-adds-three-known-exploited-vulnerabilities-catalog
- **Apache Traffic Server 9.2.17 / 10.2.2 patch 39 flaws, two CVSS 3.1 10.0.** The December 2026 advisory fixes 39 vulnerabilities (Apache rates 5 Important, 33 Moderate, 1 Low), headlined by CVE-2026-150577 (request smuggling via duplicated Transfer-Encoding: chunked header lines) and CVE-2026-150543 (IP access-rule bypass in some 10.2.x configurations), each 10.0 under CVSS 3.1; CVE-2026-150536 scores 9.3/9.2 and affects more releases. Fixes were "released Tuesday" Dec 15 and NVD published the CVE records Dec 17 at 15:24 UTC (10:24 EST) — both pre-window. Not in KEV; no exploitation reported. The Hacker News covered it Dec 18.
  Sources: https://thehackernews.com/2026/12/apache-traffic-server-patches-39.html | https://trafficserver.apache.org/security-2026-12.html

## Coverage notes

- **Verified count:** 6 reported events (3 new items — SonicWall SMA1000, VMware VMSA-2026-0012, Iru RandApp; 3 updates on ledger items — Acronis cPanel, 1Password root cause, Deloitte quantification) + 1 also-noted leak batch + 3 just-missed footnotes (ServiceNow, PingAM KEV, Apache Traffic Server). Counting unit: distinct events.
- **Ledger dedupe:** ~12 candidates suppressed as already reported, including the Dec 18 re-coverage wave for Barracuda ESG CVE-2026-151754 + Drupal CVE-2026-154269 (KEV-batch siblings), FortiWeb CVE-2026-142383, Cisco ASA CVE-2026-131524, the Redis CI breach, NemesIIS, Node.js CVE-2026-143945, Candiru WeChat (BADFRIEND), the jsDelivr skimmer, skill rot-squatting, the PHP Dec 17 release, and IIS2Bleed CVE-2026-145705.
- **Window-boundary (straddle) handling:** four disclosures are dated Dec 17 with no published time (SonicWall SNWLID-2026-0024, the Iru RandApp report, VMware VMSA-2026-0012, and the Acronis CVE records/CCCS alert). Because Dec 17 is partly inside the window (which starts 17:20 EST) and each has a solid in-window coverage wave (The Hacker News / CyberPress / CyberSecurityNews ~Dec 17 19:21 EST; BleepingComputer Dec 18 04:16–05:20 EST), they are reported as items/updates with this caveat rather than footnoted. Items with confirmed pre-window timing (ServiceNow CVE 14:46 EST; the PingAM KEV morning batch; the Apache Dec 15 release / Dec 17 NVD records) are footnoted.
- **Community lanes:** the HN Algolia river was swept for the window — thin on cyber-specific material (mostly general tech/AI). Reddit was not deeply swept this run (budget); noted as a limitation.
- **Dead ends / gaps:** the SecurityWeek PingAM article URL and The Hacker News URLs for SonicWall/VMware/KEV were not retrievable via search (two-strike rule); alternative verified sources are cited for each. The Acronis CVE-ID question (152079 vs. Rapid7's 152074) was resolved from The Hacker News full text: the exploited pair is CVE-2026-152070 + CVE-2026-152079.
- **Conflicting reporting:** ServiceNow exploitation status is reported as published (CVE record vs. KB conflict), not reconciled.