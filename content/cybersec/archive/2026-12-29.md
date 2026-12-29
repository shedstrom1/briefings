# Cybersecurity News Briefing — December 29, 2026

Window: 2026-12-28 17:20 EST → 2026-12-29 07:20 EST (previous fire → now, new-items-only)

TL;DR:
- Citrix confirms attackers stole customer data via Apache Axis CVE-2026-90436 and urges every Endpoint Management cloud customer to rotate credentials.
- PaperCut ships urgent 26.0.8 / 25.0.15 patches after AI-assisted attackers chained up to four flaws for remote code execution.
- ByteDance UI-TARS CVE-2026-81735 (CVSS 10.0) is actively exploited and still unpatched in three npm packages.
- mailcow 2026-12b fixes an actively exploited SOGo flaw that can expose every mailbox on a server.
- Microsoft Defender for Endpoint Web Protection blocks are bypassed on iOS 27 by Connectivity Assist.
- Ransomware leak sites added a batch of unverified claims overnight.

## Vulnerabilities and patches

**Citrix Endpoint Management breach via CVE-2026-90436 — credential rotation urged**
Event date: December 29, 2026
An attacker exploited Apache Axis 1.4 flaw CVE-2026-90436 (CVSS 9.8 per CISA) to take over a Citrix Endpoint Management cloud server, reach customer databases and backup data, and steal customer data. Citrix revoked attacker access, rebuilt the service, patched the component, and told all cloud customers to rotate every credential configured through the service — API keys, Apple VPP/DEP tokens, certificates including APNs, Active Directory and Entra ID credentials, and Wi-Fi/VPN passwords — and to review devices for unrecognized activity since December 24, 2026. Self-hosted XenMobile Server customers need 10.15 Rolling Patch 15 Hotfix or 10.16 Rolling Patch 10 Hotfix or later.
Why it matters: the flaw was public since November 6 and added to CISA KEV on November 18, yet the hosted service was still exposed 36 days later; customer-configured secrets are treated as exposed even if encrypted.
Action: Rotate all credentials configured through Citrix Endpoint Management; install the XenMobile hotfix if self-hosted.
Source: The Hacker News, "Citrix Says Hacker Stole Customer Data in Endpoint Management Cloud Breach, Urges Credential Rotation", December 29, 2026 — https://thehackernews.com/2026/12/citrix-says-hacker-stole-customer-data.html
Source: BleepingComputer, "Citrix discloses breach, urges customers to rotate credentials", December 29, 2026 03:14 AM — https://www.bleepingcomputer.com/news/security/

**PaperCut urgent patches: 26.0.8 and 25.0.15**
Event date: December 29, 2026
PaperCut released NG/MF versions 26.0.8 and 25.0.15 fixing seven vulnerabilities, including two vendor-rated CVSS 4.0 9.2 critical flaws (CVE-2026-160619 MF deserialization RCE; CVE-2026-160620 NG/MF privilege escalation via normalized usernames). Attackers chained up to four flaws to obtain remote code execution on internet-facing servers; the company describes the attacks as AI-assisted, citing Anthropic Threats detection. All NG/MF versions on Windows, Linux and macOS are affected; sites on 24.x or earlier have no fix and must move to 26.0.8; Linux/macOS sites should prefer 26.0.8. Patching alone does not remediate an existing compromise — suspected-compromise servers need wipe-and-rebuild from a clean pre-incident backup.
Why it matters: print-management servers are internet-facing and privilege-escalation via username normalization can turn a registered account into admin.
Action: Install 26.0.8 (or 25.0.15 on Windows only), keep unpatched servers off inbound internet access, and check for the listed compromise signs (mimic-admin accounts, unexpected scan actions, unexpected .jar files).
Source: The Hacker News, "PaperCut Ships Urgent Patches After Attackers Chain Up to 4 Flaws for Remote Code Execution", December 29, 2026 — https://thehackernews.com/2026/12/papercut-ships-urgent-patches-after.html

**ByteDance UI-TARS CVE-2026-81735 actively exploited, unpatched on npm**
Event date: December 29, 2026
Pluto Security reports active exploitation of CVE-2026-81735 (CVSS 10.0), missing authentication on UI-TARS MCP servers in HTTP mode, allowing arbitrary command execution. ByteDance merged a GitHub patch but never ported it to npm; vulnerable packages still ship (mcp-http-server 1.2.4; @agent-infra/mcp-server-commands and mcp-server-filesystem 1.2.29), with 11,481 and 12,721 downloads respectively between August 27 and December 26, 2026. A second DNS-rebinding flaw (GHSA-h392-jwjc-v348, CVSS 9.6) can reach localhost-only servers. No fix is available for npm installs.
Why it matters: MCP servers expose run_command/run_script tools — unauthenticated HTTP mode is effectively remote shell for anyone who can reach the server.
Action: Remove the project, bind with --host 127.0.0.1 and set Host explicitly, and check for unexpected child processes.
Source: The Hacker News, "Hackers Exploit CVSS 10.0 ByteDance UI-TARS Flaw Still Unpatched in 3 npm Packages", December 29, 2026 — https://thehackernews.com/2026/12/hackers-exploit-cvss-100-bytedance-ui.html

**mailcow 2026-12b fixes actively exploited SOGo flaw exposing every mailbox**
Event date: December 28, 2026 (release)
mailcow released 2026-12b after reports of active exploitation of a SOGo flaw that lets anyone read files inside the SOGo container without signing in, exposing a Dovecot master credential usable to sign in as any mailbox. Earlier December releases 2026-12 and 2026-12a do not contain the fix; both ship SOGo 5.12.14, differing only in container images (sogo-mailcow 5.12.14-2, dovecot-mailcow 2.3.21.1-7). No CVE yet. Alinto has shipped no SOGo fix (latest release 5.12.14, November 24).
Why it matters: one unauthenticated file-read reaches every mailbox via the Dovecot master credential — mailcow's default webmail wiring.
Action: Update to 2026-12b via ./update.sh; if DOVECOT_MASTER_PASS was set manually, change it; if update must wait, set SKIP_SOGO=y or apply the nginx workaround rules.
Source: The Hacker News, "mailcow Warns of Attacks Targeting SOGo Flaw That Can Expose Every Mailbox on a Server", December 29, 2026 — https://thehackernews.com/2026/12/mailcow-warns-of-attacks-targeting-sogo.html

## Attacks and campaigns

**Ransomware leak-site additions overnight (unverified operator claims)**
Event date: December 28–29, 2026
Ransomware.live listed in-window claims including iTalk Global Communications (Wasp, Dec 28 23:00 UTC), KKR (Paradox, Dec 29 00:25 UTC), Standard Insurance (Wasp, 01:02 UTC), a N0N healthcare/professional-services batch (04:54–07:25 UTC), TriHealth and CCDRC (Wasp, 06:04–06:05 UTC), Chewy Inc (Falcon, 08:22 UTC), and SIRA KVINA (SanguisEnergy, 11:56 UTC). All are operator claims, not confirmed attacks.
Why it matters: the overnight batch is heavy on healthcare and professional-services targets; claims alone do not confirm compromise.
Action: None stated by sources; treat as unverified until victim or independent confirmation.
Source: Ransomware.live, homepage listing, December 29, 2026 — https://www.ransomware.live/

## Defensive tools and advisories

**Microsoft Defender Web Protection bypassed on iOS 27**
Event date: December 29, 2026
Microsoft warned that on iOS 27, Apple's Connectivity Assist can switch requests from Wi-Fi to cellular data and open websites blocked by Microsoft Defender for Endpoint Web Protection, so phishing or organization-blocked sites may remain accessible despite Defender reporting them blocked. No fix timeline was given; the workaround is for users to disable Connectivity Assist in Settings → Wi-Fi, at both the device level and per connected network.
Why it matters: a platform feature silently defeats an enterprise web-protection block on managed iPhones.
Action: Disable Connectivity Assist on iOS 27 devices.
Source: BleepingComputer, "Microsoft Defender fails to block malicious sites on iPhones", December 29, 2026 05:56 AM — https://www.bleepingcomputer.com/news/microsoft/microsoft-defender-fails-to-block-malicious-sites-on-iphones/

## Also noted

- None beyond the items above.

## Just missed the window

- None new this run.

## Coverage notes

Verified items: 6 (5 vulnerability/patch or attack items plus 1 advisory; ransomware batch counted as one aggregate item).
Ledger dedupe suppressed: 1 candidate (SonicWall CVE-2026-152654 KEV re-cover, already reported Dec 28 17:20 fire).
Pre-window items excluded: Blackboard LMS (BC Dec 28 16:37 ET), HaloPSA (Dec 28 14:59 ET), Springer Nature (Dec 28 07:23 ET) — all before the 17:20 window start.
Dead end: Japan My Number Portal breach (BC listing Dec 28 17:51 ET) — headline confirmed on the BC security index but no fetchable article URL was resolved after two search attempts; omitted rather than cited from a guess.
Searches covered BleepingComputer, The Hacker News, SecurityWeek, CISA/KEV, and ransomware.live; no new KEV additions were verified in this window beyond already-reported entries.
