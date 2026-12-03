# Cybersecurity News Briefing — December 3, 2026 (07:20 ET edition)

**Window:** 2026-12-02 17:00 → 2026-12-03 07:20 EST (overnight sweep; new items only, deduped against the running ledger).

## TL;DR

- **vBulletin2Shell (CVE-2026-137330):** a public one-request exploit for a pre-auth PHP-object-injection RCE in self-hosted vBulletin forums — CVSS 9.8 (v3.1) / 9.3 (v4.0); no confirmed attacks yet.
- **Netkit telnetd (CVE-2026-141380):** CVSS 9.8 pre-auth environment injection gives remote root on Debian/Ubuntu/Kali/Gentoo builds when one attacker-writable file exists; no fixed package yet.
- **TeamCity (CVE-2026-136858):** CVSS 9.1 unauthenticated build-agent impersonation in all on-premises versions lets an attacker read build secrets and tamper with artifacts; patched builds out.
- **Espionage:** Securelink ties three backdoors (EAGERBEE, ShadowRelay, PhantomNet) to Chinese-speaking operators spying on Russian and Belarusian government, science and education orgs.
- **Disruption:** the European Commission's internal IT/VPN went down Thursday morning with the cause disputed; leak-site operators posted 159 victims on Dec 2, including a fresh wave of brand-bait claims.

---

## Vulnerabilities and patches

**vBulletin2Shell: public exploit for pre-auth RCE in self-hosted forums (CVE-2026-137330)**
*Event: research writeup Dec 1, CVE record Dec 2, broad coverage Dec 3 (in-window).*
A public proof-of-concept is now circulating for an unauthenticated PHP object injection flaw in vBulletin's BBCode attachment parser. A single POST to `/ajax/render/contententry_editor` reaches `unserialize()` with no class restrictions; a gadget chain using built-in vBulletin and Guzzle classes runs OS commands as the web-server user, with output returned in the response. The researcher, Duarte Santos, rates the impact as config-file, database and private-message disclosure. VulnCheck (CNA) scores it **CVSS 9.8 (3.1) / 9.3 (4.0)**; the vendor fixed it silently on Nov 19 as Patch Level 1 for the 6.2.2, 6.2.3 and 6.2.4 branches (6.2.1 and older must upgrade to 6.2.4 PL1). No in-the-wild exploitation is confirmed and it is not in CISA KEV, but a one-call public exploit lowers the bar considerably. Two companion data-leak flaws, CVE-2026-137328 and CVE-2026-137329, are fixed in the same patch levels.
*Why it matters:* self-hosted forums are internet-facing, often run legacy code, and sit on databases of emails and password hashes — an unauthenticated RCE is directly monetizable.
*Action:* install the Patch Level 1 build for your branch now (Cloud is patched automatically). If you cannot, block POSTs to `/ajax/render/contententry_editor` and the `routestring` variant at the WAF as a stopgap, and rotate the database password if abuse is suspected.
*Sources:* The Hacker News, "Critical vBulletin Flaw Gets Public Exploit for Unauthenticated Remote Code Execution," 2026-12-03 — https://thehackernews.com/2026/12/critical-vbulletin-flaw-gets-public.html ; Ostorlab, "vBulletin2Shell: vBulletin BBCode RCE (CVE-2026-137330)," 2026-12-02 — https://blog.ostorlab.co/vbulletin2shell-vbulletin-bbcode-rce-cve-2026-137330.html ; Daily CyberSecurity, 2026-12-03 — https://securityonline.info/cve-2026-137330-vbulletin2shell-rce-poc/

**Netkit telnetd pre-auth root on Debian, Ubuntu, Kali, Gentoo (CVE-2026-141380)**
*Event: oss-security disclosure Dec 2, coverage Dec 3 (in-window).*
Researcher Liad Levy disclosed a pre-authentication environment-injection flaw in the Debian-patched Netkit `telnetd` (patch `124-support_uservar.diff`). During Telnet option negotiation, a remote unauthenticated client can set arbitrary environment variables that the setuid-root `telnetlogin` wrapper forwards to `/bin/login` before authentication. Where the daemon runs as root this yields pre-auth root RCE via `LD_PRELOAD` (**CVSS 3.1 9.8**); where it runs non-root, util-linux login 2.40+ can be made to skip PAM. Both paths need one attacker-writable file on the target. Levy reports verifying a root shell on Debian 13 "Trixie," Ubuntu 25.04/25.10 and Kali Rolling; Gentoo's `net-misc/netkit-telnetd` is also listed. No fixed Debian package exists yet; no attacks in the wild are reported.
*Why it matters:* the flaw bypasses the password check itself and affects broadly shipped Linux distros; a separate local file-write bug becomes full remote root.
*Action:* disable telnetd where unneeded, restrict TCP/23 to trusted management hosts, and watch distribution security notices for a CVE-2026-141380 fix.
*Sources:* Cyber Security News, "Critical Telnet Flaw Lets Hackers Gain Root Access…," 2026-12-03 — https://cybersecuritynews.com/netkit-telnet-vulnerability/ ; CyberStack, published 2026-12-02 — https://cyberstack.org/n/netkit-telnetd-pre-auth-environment-injection-root-cve-2026-141380-20261202

**JetBrains TeamCity build-agent takeover (CVE-2026-136858)**
*Event: JetBrains disclosure Dec 2, THN writeup Dec 3 (in-window).*
An authentication bypass in build-agent registration affects all TeamCity On-Premises versions. An unauthenticated attacker who can reach the server over HTTP(S) can impersonate an authorized build agent, receive its builds, read the secrets passed to it, and return falsified results or tampered artifacts that downstream builds then execute. JetBrains scores it **CVSS 3.1 9.1** (CWE-639) and says there is no evidence of active exploitation; TeamCity Cloud is already fixed.
*Why it matters:* build servers hold signing keys, cloud credentials and deployment secrets — hijacking an agent is a direct supply-chain foothold.
*Action:* update to 2026.1.7, 2026.2.3 or 2026.3, or install the no-restart security patch plugin (2021.2+); where you cannot patch immediately, restrict `/app/agents` at the reverse proxy to expected agent IPs.
*Sources:* The Hacker News, 2026-12-03 — https://thehackernews.com/2026/12/critical-jetbrains-teamcity-flaw-lets.html ; JetBrains TeamCity blog, 2026-12-02 — https://blog.jetbrains.com/teamcity/2026/12/cve-2026-136858/

---

## Attacks and campaigns

**EAGERBEE, ShadowRelay and PhantomNet: Chinese-speaking espionage vs Russian and Belarusian government networks**
*Event: Securelist December 2026 investigation, reported Dec 3 (in-window).*
Kaspersky Securelist researchers Anton Kargin and Konstantin Isakov document three linked backdoors used against government, research and educational organizations in Russia and Belarus. EAGERBEE and ShadowRelay appeared at dozens of orgs; the 2026 PhantomNet variant hit fewer than ten, all in Russia. New findings include a previously undocumented in-memory EAGERBEE plugin, HiveMind (52 commands, traced to at least July 2024), and new ShadowRelay command-shell and file-manager plugins. In one documented case a ShadowRelay session installed EAGERBEE as a Windows service in May 2026; operators returned through different implants, so removing one backdoor did not end access.
*Why it matters:* the toolchain targets the same government/science verticals as other China-nexus campaigns, and the layered-implant persistence defeats single-file cleanup.
*Action:* hunt for the published IoCs across nearby hosts, review remote-access and service-creation activity, and treat one discovered implant as a signal to investigate the whole estate.
*Sources:* Cyber Security News, "Chinese-Speaking Hackers Using Hidden Backdoors to Spy on Government Networks," 2026-12-03 — https://cybersecuritynews.com/chinese-speaking-hackers/

**European Commission internal IT and VPN outage — cause disputed**
*Event: Dec 3 morning Brussels time (in-window).*
The European Commission's core internal systems, including the corporate VPN, email and office services, went down Thursday morning, leaving thousands of officials unable to work. A Commission helpdesk notice cited "general slowness impacting several applications"; the Commission told reporters the issue stemmed from internal network maintenance and was not linked to a cyberattack, while several officials told Politico it looked like a major attack and questioned whether remote access was deliberately cut to contain the intrusion first detected in October. The connection, if any, to the earlier ARTEX-linked incident — which exposed EU Academy names and email addresses — is unconfirmed.
*Why it matters:* a prolonged internal outage at an EU institution is operationally significant even if benign, and the "maintenance vs. containment" ambiguity warrants monitoring.
*Action:* treat as developing; watch for an official root-cause statement and confirm the October phishing warning to staff is still in force.
*Sources:* Cyber Security News, 2026-12-03 — https://cybersecuritynews.com/european-commission-it-outage/ ; Yahoo News/Politico, 2026-12-03 03:22 GMT-8 — https://uk.news.yahoo.com/thousands-eu-commission-officials-unable-093421147.html

**Also noted — leak-site roundup (operator claims, unverified):** ransomware.live logged 37 victims in the 24 hours to early Dec 3 (down from 118 the prior day), while Ransomnews counted 159 listings for Dec 2 led by N0n, Qilin and Inception. Fresh in-window claims include **nvidia.com** (INC Ransom), a **Redwire** healthcare/financial cluster (University of Rochester Medical Center, UChicago Medicine, Liberty Mutual), and an **Inception** brand-bait wave naming Delta Air Lines, Hilton, Vail Resorts, Texas Roadhouse and Roche. Treat all as unconfirmed operator claims; previously reported LifeStance, Foxconn and Accenture claims are excluded here.
*Sources:* ransomware.live, 2026-12-03 — https://www.ransomware.live/ ; Ransomnews, "Ransomware attacks today," 2026-12-03 — https://ransomnews.com/ransomware-attacks-today/

---

## Defensive tools and advisories

**Wireshark 5.0.0 released with process-aware packet capture**
*Event: released Dec 2, reported in-window Dec 3.*
The first stable 5.0 release can record which local process sent or received each packet, via a new `--process-info [basic|full]` capture option and a "Processes" profile with PID and process-name columns. Basic mode stores PID/name/start time; full mode adds executable path, command line, parent process and user. The release also adds Zstandard capture compression, improved HTTP/3 analysis, a theme engine and a Distribution window that counts values across up to four fields.
*Why it matters:* attributing a packet to a specific process closes a common investigative gap when several programs reach the same destination — useful for incident response and for spotting an unexpected updater or background process.
*Action:* for sensitive captures, strip process records with `editcap --discard-process-info` before sharing, since full mode can embed usernames and command-line secrets.
*Sources:* Wireshark release notes, 2026-12-02 — https://www.wireshark.org/news/20261202.html ; Cyber Security News, 2026-12-03 — https://cybersecuritynews.com/wireshark-5-0-released/

**Microsoft confirms Windows 11 boot-loop issue from older disc-burning driver**
*Event: Microsoft confirmation Dec 2, reported in-window Dec 3.*
Microsoft added a known issue noting that Windows 11 updates released on or after Oct 28, 2026 (starting with KB5127936) can cause repeated reboots or a stuck recovery screen on PCs with `PxHlpa64.sys` version 3.1.16 or earlier and virtualization-based security enabled — a driver installed by Photoshop Elements 9 and some Roxio, Corel and Sonic products. Versions 26H2, 26H1, 25H2 and 24H2 are affected; a permanent fix is "coming days" with no date.
*Why it matters:* it is a broad availability regression that can strand users at boot, and the recommended remedy is driver removal/update rather than disabling VBS.
*Action:* check the driver version; update or uninstall the installing program, or rename `PxHlpa64.sys` from the recovery Command Prompt, then resume updates.
*Sources:* Cyber Security News, 2026-12-03 — https://cybersecuritynews.com/windows-11-pcs-keep-restarting/ ; Cyber Press, 2026-12-03 — https://cyberpress.org/microsoft-warns-windows-11-update/

**CISA Known Exploited Vulnerabilities — negative check:** the KEV catalog remained at version 2026.11.30, count 1810 (latest additions TYPO3 CVE-2026-125160 and Rejetto HFS CVE-2026-61500, due Dec 14 and Dec 3), with no new KEV additions inside this window. Source: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json

---

## Just missed the window

- **Gemini CLI GitHub Actions RCE (CVE-2026-85259, CVSS 4.0 10.0):** Google published the CVE on Dec 1; a crafted GitHub issue can run commands on the Actions runner in legacy `run-gemini-cli` triage workflows before the 2026-05-12 fix. The underlying disclosure predates this window. https://blog.ostorlab.co/gemini-cli-github-actions-rce-cve-2026-85259.html

## Coverage notes

- **Verified items this run:** 9 in-window qualifying items (3 vulnerabilities, 3 attack/campaign items including the leak-site roundup, 3 defensive/advisory items including the KEV negative check), plus 1 just-missed footnote.
- **Ledger dedupe count:** 11 candidates were suppressed as already reported in prior editions — Perplexity/Cairn agent attack, NSA/CISA/ONCD post-quantum guidance, Neural Override RAT, Q-Dir/DesktopOK (SoftwareOK) trojans, AI-discovered EDK2 flaw, HPE COP 10.0 flaws, CyberAv3ngers ICS pre-positioning, the LifeStance/Foxconn/Accenture claims, and the industry PQC backing. No repeat "just missed" footnotes were re-listed.
- **Coverage limitations:** the APT29 hotel/conference Wi-Fi credential-theft story surfaced on one outlet's homepage but failed two independent retrieval attempts and was dropped; Reddit (r/netsec) hit CAPTCHA walls, so the community lane was covered via Hacker News Algolia (timestamped) instead. CISA made no KEV additions in-window. All severities are the literal published CVSS/vendor ratings or "Not specified by source."
