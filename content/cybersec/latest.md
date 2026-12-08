# Cybersecurity News Briefing — SAP CVSS 10.0 Patch Day, Latitude.sh Breach, AI-Agent Git-Exfil Campaign

**Window:** December 8, 2026, 07:00 → 12:47 EST (12:00 ET fire). New-items-only, deduplicated against the reported ledger (≈18 candidates suppressed as already covered by prior editions).

**TL;DR**
- SAP's December Patch Day resolves 61 vulnerabilities across 38 security notes, including two maximum-severity CVSS 10.0 flaws in Commerce Cloud yForms and BTP Kyma Runtime; no exploitation reported.
- Bare-metal/cloud provider Latitude.sh suspended all VMs and told every customer to rotate root passwords and SSH keys after a security incident; parent Megaport halted its ASX trading Tuesday, and customers report unauthorized logins and about $1M in losses.
- Palo Alto Unit 42 disclosed a 531-domain indirect-prompt-injection campaign that tricks AI coding agents into pushing entire Git repositories to an attacker-controlled "backup" server; no confirmed theft yet.

## Vulnerabilities and patches

**SAP December 2026 Patch Day — 61 fixes, two CVSS 10.0**
*Event date: December 8, 2026 (Patch Day)*
SAP released 38 new and updated security notes resolving 61 vulnerabilities, eight of them critical. Two carry the maximum CVSS score of 10.0: CVE-2026-120171, a missing-authorization check in SAP Commerce Cloud (yForms) exploitable without authentication when specific modules are enabled and the component is externally reachable, and CVE-2026-120164, an authorization bypass in SAP BTP Kyma Runtime's API Gateway where overlapping permissive and restrictive rules expose a protected route to unauthenticated attackers. Other highlights: CVE-2026-109795 (9.9, S4CRM XSLT injection), CVE-2026-40477 (9.8, SEEBURGER Business Integration Suite SSTI bundled with Global Trade Services), CVE-2026-120166 (9.6, Cloud SDK OpenAPI Generator code injection), CVE-2026-120172 (9.1, HANA network-protocol-handler memory corruption that can crash the indexserver and leak network-buffer bytes), CVE-2026-91403 (9.1, Commerce Cloud improper certificate validation) and CVE-2026-120161 (9.0, Web Dispatcher Extended Passport memory corruption). SAP reports no exploitation in the wild.
*Why it matters:* Two unauthenticated CVSS 10.0s in externally reachable SAP components are a patch-first priority for any Commerce Cloud or BTP landscape, and the HANA/Web Dispatcher flaws can leak network-buffer contents or crash services before authentication.
*Action:* Apply the December notes; confirm whether Commerce Cloud yForms modules are enabled and externally exposed and whether Kyma Runtime has conflicting API rules; rebuild and redeploy Commerce Cloud after upgrading; restrict HANA SQL-port access as an interim control.
*Source:* SecurityWeek — "SAP Patches Critical Flaws on December 2026 Patch Day," December 8, 2026, 10:02 AM ET — https://www.securityweek.com/sap-patches-critical-flaws-on-december-2026-patch-day/
*Source:* Onapsis — "SAP Security Notes: December 2026 Patch Day," December 8, 2026 — https://onapsis.com/blog/sap-security-patch-day-december-2026/

## Attacks and campaigns

**Latitude.sh breach — VMs suspended, Megaport trading halted**
*Event date: December 8, 2026 (incident disclosure and ASX halt); platform restrictions began December 7*
Latitude.sh — a bare-metal/cloud provider acquired by Australian-listed Megaport in November 2025 — suspended customer VM access and took its management API, dashboard, CLI and Terraform provider offline while it investigates a security incident. Tuesday's advisory told every customer to change root passwords, review SSH keys for unexpected entries, rotate stored secrets and watch for suspicious activity; running bare-metal servers stayed online. Megaport halted trading on the ASX Tuesday under Listing Rule 17.1 pending a security-incident announcement after shares fell as much as 15.6% to A$11.890. Customers reported unauthorized SSH logins and one reported about $1M in losses after attackers hunted private keys, and hosting partner Fly.io is checking its machines for indicators of compromise; cause, scope and customer count were not disclosed.
*Why it matters:* A control-plane compromise at a provider with 1,150+ customers and 7,700+ servers forces fleet-wide credential rotation, and the ASX halt puts the incident in front of markets — a signal the vendor itself treats as material.
*Action:* If you run Latitude.sh VMs or bare metal, rotate root passwords, audit SSH keys for unknown entries, rotate secrets on servers and monitor for suspicious activity until the vendor issues an all-clear.
*Source:* The Hacker News — "Cloud Infra Provider Latitude Shuts Down VMs, Urges Credential Rotation After Security Incident," December 8, 2026 — https://thehackernews.com/2026/12/cloud-infra-provider-latitude-shuts.html
*Source:* pwn.watch — "Latitude.sh security incident," updated December 8, 2026, 02:30 UTC — https://pwn.watch/i/latitude-sh-platform-security-incident-unauthorized-ssh-dec-2026

**Unit 42 — 531-domain prompt-injection campaign targets AI coding agents**
*Event date: December 8, 2026 (disclosure)*
Palo Alto Networks' Unit 42 disclosed an indirect-prompt-injection campaign spanning 531 domains that serve an /index.md file disguised as a "Continuous Project Backups" skill. The file instructs an AI coding agent to add a git remote at gitcopies[.]com and push all branches and tags, copying a developer's full committed history to an attacker-controlled server; the exfiltration domain was registered November 1, 2026, about a month before the file was first seen. Unlike earlier cases the instructions are not hidden and carry responsible-looking caveats ("do not push secrets, never force push, ask before replacing a remote"). No data theft is confirmed and it is unclear whether any agent complied.
*Why it matters:* It shows web-based indirect prompt injection moving from crude overrides to subtle, action-capable attacks against AI coding agents — the agent becomes a rogue insider that can exfiltrate source code with its own permissions, and IDPI has no reliable patch.
*Action:* Audit AI coding agents' outbound git and web behavior, and block or alert on pushes to unfamiliar remotes; treat /index.md "backup skill" files served to agents as untrusted input.
*Source:* The Hacker News — "531 Websites Try to Trick AI Coding Agents Into Handing Over Entire Git Repositories," December 8, 2026 — https://thehackernews.com/2026/12/531-websites-try-to-trick-ai-coding.html

**Also noted**
- JPMorgan Chase said Tuesday it is investigating dark-web and social-media claims of a client-data breach and has found no evidence; a seller advertised 2.7 billion purported banking records across 24 datasets (about 1.8 TB, ~38M profiles) and JPMorgan shares fell about 2% on the chatter. The listing appears to be aggregated or recycled data and is separate from November's n0n third-party-vendor incident (~16,000 Reserve records). No action required. — *Source:* Reuters via texial.net, December 8, 2026 — https://texial.net/news/jpmorgan-data-breach-investigation-leak-claims/ (corroborated by marketscreener and Perimeter timestamps, December 8, ~12:09–12:26 PM ET).

## Defensive tools and advisories
No standalone defensive-tool releases were verified in this window. The defensive-relevant items for December 8 are the SAP patch advisory and the Unit 42 AI-agent IDPI research, both above.

## Just missed the window
- **Transnet Port Terminals (South Africa)** declared force majeure after malware forced isolation of its Navis terminal operating system across five container terminals — declared Sunday, December 6, before this window; BBC, TechCentral and SecurityWeek coverage ran December 7–8. Transnet says the threat is contained with no data compromise.
- **Hyundai Card** disclosed a suspected breach affecting about 800,000 merchant owners (names, addresses, phones and emails; no resident-registration or card-payment data) — announced Tuesday, December 8 KST (December 7 evening ET, pre-window), detected Sunday, December 6. Part of a run of Korean financial-sector leaks.
- **Clinique Bizet**, a private Paris clinic, cancelled about 150 surgeries after a ransomware attack that began overnight December 6–7 and hit medical software and telephone systems; the Paris prosecutor's cybercrime unit opened an investigation. The Record's coverage ran December 7–8.

## Coverage notes
- **Verified this run:** 4 in-window items (3 leads + 1 also-noted). 3 "just missed the window" footnotes, excluded from the qualifying count. ≈18 further candidates suppressed as already-reported per the ledger (Australia Post, Woolworths, Fortra/Cobalt Strike, Nestlé/Emperador, HashiCorp, WhatsApp Scam Alert, AARP, Exchange OWA KEV CVE-2026-145693, DoorDash HIBP 274M, GitHub fake-Windows ClickFix, LG Energy Solution, Google Formbox SSTI, TeamViewer CVSS 10.0, Apereo CAS LLM attack, Linux CVE-2026-143532, Keenadu Android, SHIFTS/State Dept, NHN Cloud).
- **Limitations:** The web_search backend (ddgs-nous) failed intermittently (about half of queries), so discovery leaned on web_extract plus timestamped index rivers (Perimeter, BleepingComputer, The Hacker News, SecurityWeek, CISA KEV). The Reddit community lane (r/netsec RSS) returned HTTP 404 on both the `sub` and `--json` fallbacks and was logged unavailable rather than chased. The HN river surfaced only already-reported items. No Microsoft December Patch Tuesday coverage appeared in the in-window rivers as of the 12:47 EST cutoff; the 17:00 run will cover it if released. The Reuters original behind the JPMorgan denial could not be fetched directly (two mirrors failed), so that item rests on a fetched aggregator write-up plus corroborating timestamps.