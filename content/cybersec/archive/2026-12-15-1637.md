# Cybersecurity Briefing — Catch-Up Retry (Dec 15): CISA KEV Adds Two; Trend Micro Breach; Bex Supply-Chain Compromise

**Window:** 2026-12-15 10:09 EST → 2026-12-15 14:56 EST (previous fire → now). Watchdog catch-up retry of the missed 12:20 edition — not a new slot. New-items-only against the reported.md ledger; event dates anchor each item, not article freshness. Severity is the literal published CVSS/vendor rating, or "Not specified by source."

**TL;DR**
- **CISA added two actively exploited CVEs to the KEV catalog on Dec 15:** CVE-2026-123903 (VMware vCenter VMware Directory Service auth bypass, CVSS 9.8 — an *update* on the Nov 24 VMSA-2026-0011 ledger entry) and CVE-2026-142119 (ONLYOFFICE Workspace ViewState deserialization RCE). Federal patch + forensic-triage deadline: **Dec 18** (BOD 26-04). This supersedes the 10:09 edition's "no new KEV additions (verified negative)" check.
- **Trend Micro disclosed a data breach (Dec 15) via NemesIIS (CVE-2026-142748):** partner-portal names, emails, usernames and login passwords exfiltrated from one affected IIS server; >50,000 assets reviewed; all affected passwords reset; no unauthorized logins confirmed.
- **A supply-chain compromise of open-source deployment platform "Bex" (bex-co/bex) dumped production secrets into public GitHub Actions logs** — cloud, Kubernetes and an age backup private key exposed via CI-script hooks and a patched log redactor; disclosed Dec 15 by Socket and StepSecurity; IOC marker `EXFILB64::`.

## Vulnerabilities and patches

**CISA adds two exploited vulnerabilities to the KEV catalog — CVE-2026-123903 (VMware vCenter) and CVE-2026-142119 (ONLYOFFICE Workspace)**
*Event date: 2026-12-15 (alert release date).* **In-window basis:** the 10:09 edition's verified-negative KEV check (~10:15 ET) found no Dec 14–15 alert and the catalog at 1,825 as of Dec 10, so this "Adds Two" alert did not exist then; corroborating coverage timestamps the add to midday ET. The CISA alert page itself is date-only — the in-window placement is an inference, stated transparently.

- **CVE-2026-123903** — Broadcom VMware vCenter Server "Improper Authentication" in the VMware Directory Service (vmdir): an attacker reaching vmdir over the network can bypass authentication. **CVSSv3.1 9.8 Critical** (Broadcom, VMSA-2026-0011). This is the *second* vCenter vmdir auth bypass to reach KEV — CVE-2026-123890 (prior vmdir bypass tied to ARMORY CASTLE activity) was added Nov 20. **Update on previously reported:** the vulnerability itself was reported here on 2026-11-24 (ledger: VMSA-2026-0011, 23 VMware fixes); the KEV addition is the material new development.
- **CVE-2026-142119** — ONLYOFFICE Workspace (≤12.8, on Mono) "Insufficient Verification of Data Authenticity": the authentication page fails to validate ViewState integrity, letting an unauthenticated attacker deserialize tampered ViewState and execute arbitrary commands as the ONLYOFFICE service account (CWE-345 + CWE-502). Fixed in **12.9.0**. CVE published Dec 7 (found during an Oct 2026 live-intrusion response); the KEV addition is the new, in-window event. A companion flaw (CVE-2026-142118) has a second public exploit tool. Trackers rate it Critical.

**Why it matters:** vCenter is the control plane for most VMware deployments — an unauthenticated 9.8 auth bypass in active exploitation (now in KEV, following the earlier CVE-2026-123890 exploitation) is a top-priority patch for any org running vCenter. ONLYOFFICE Workspace is widely self-hosted for document collaboration; unauthenticated RCE as the service account is critical.

**Action:** Federal civilian agencies must patch and run forensic triage by **Dec 18** (BOD 26-04). Non-federal: apply the VMSA-2026-0011 vCenter fixes and upgrade ONLYOFFICE Workspace to 12.9.0+; inspect vmdir and authentication-endpoint logs for tampered ViewState / unusual POSTs.

Sources:
- CISA — "CISA Adds Two Known Exploited Vulnerabilities to Catalog," Dec 15, 2026 — https://www.cisa.gov/news-events/alerts/2026/12/15/cisa-adds-two-known-exploited-vulnerabilities-catalog
- Rapid7 ETR — CVE-2026-123903 (CVSS 9.8, vmdir), Nov 24, 2026 — https://www.rapid7.com/blog/post/etr-cve-2026-123903-critical-vmware-directory-service-authentication-bypass-affects-vcenter/
- Feedly CVE tracker (KEV add Dec 15; federal due Dec 18) — https://feedly.com/cve/CVE-2026-123903
- malice.ai (CVE-2026-142119 KEV add; due Dec 18) — https://malice.ai/a/cisa-adds-onlyoffice-workspace-flaw-cve-2026-142119-to-kev-catalog

## Attacks and campaigns

**Trend Micro discloses data breach after NemesIIS attacks — partner-portal credentials exposed**
*Event date: 2026-12-15 (disclosure).* **In-window basis:** BleepingComputer's report is timestamped Dec 15, 11:00 AM ET (inside this window); CyberSecurityNews, CyPro and BigGo Finance all date the disclosure to Dec 15.

Trend Micro said an attack exploiting **NemesIIS (CVE-2026-142748)** — the critical unauthenticated RCE in classic ASP.NET on .NET Framework/IIS that Microsoft patched Dec 8 — exposed partner-portal data belonging to some customers. A specific **Japan resource server** was impacted; exfiltrated fields were names, company names, email addresses, usernames and **login passwords**. Trend Micro reviewed **>50,000 assets** as potentially affected by the published attack methods (a review scope, not a breach count), reset all affected passwords, notified affected parties directly, reported to authorities, and found **no unauthorized logins** as of disclosure. It did not disclose the customer/account count, how passwords were stored, or geographic scope beyond Japan. Note: NemesIIS lives in classic ASP.NET on .NET Framework, not IIS itself; Microsoft's Dec 8 fix and a separate Dec 10 IIS fix (CVE-2026-105519) are distinct.

**Why it matters:** Trend Micro is a major security vendor; a breach via the same NemesIIS exploit chain this brief has tracked for days (the Autohunt worm, reported in the 10:09 edition) demonstrates the real-world reach of the vulnerability. Exposed partner-portal passwords enable credential stuffing and Trend Micro–impersonation phishing.

**Action:** Trend Micro partners should rotate reused passwords and beware emails impersonating Trend Micro (open the portal from a trusted bookmark). Admins should verify the Dec 8 .NET Framework update is installed (the later IIS update does not cover both) and investigate signs of compromise — patching does not remove existing access.

Sources:
- BleepingComputer — "Trend Micro discloses data breach after NemesIIS attacks," Dec 15, 2026, 11:00 AM ET (Lawrence Abrams) — https://www.bleepingcomputer.com/news/security/trend-micro-discloses-data-breach-after-nemesiis-attacks/
- CyberSecurityNews — "Trend Micro Confirms Data Breach After Microsoft IIS NemesIIS..." (Guru Baran), Dec 15, 2026 — https://cybersecuritynews.com/trend-micro-data-breach/
- CyPro — "NemesIIS Attacks At Trend Micro," Dec 15, 2026 — https://cypro.co.uk/insights/cyber-bulletins/nemesiis-attacks-trigger-trend-micro-data-breach/

**Bex supply-chain attack dumps production secrets into public GitHub Actions logs**
*Event date: 2026-12-15 (commits pushed to bex-co/bex `main`; disclosed Dec 15).* Anchored by the Socket and StepSecurity primary write-ups (both Dec 15, 2026) and The Hacker News coverage (Dec 15).

On Dec 15 an attacker pushed **seven commits directly to the `main` branch** of the open-source self-hosted deployment platform **Bex** (bex-co/bex; ~2,000 GitHub stars, ~219 forks, marketed as an AI-native Render alternative), authored under the maintainer's Git identity **"puncsky"** with no PR/review. The commits planted credential-harvesting hooks in **four CI scripts** and patched the repo's own log redactor so stolen data passed through — turning **public GitHub Actions build logs into an exfiltration channel that needs no outbound network connection**. The attack ran in **three stages over ~2.5 hours**: generations 1–2 ran inside trusted workflows on `main` (bypassing protected-environment controls); generation 3 used the org's GitHub App identity **`bex-co[bot]`** to create temporary branches with secret-dumping workflows that printed credentials as **`.HEX`, `.REV` and `.DOT` encodings** — defeating GitHub's exact-value secret masking (no transform preserves the exact value, each is trivially reversible, and three variants give redundancy). Socket assesses stage 3 likely failed (GitHub records zero runs for all eight GitHub App commits; production secrets were already restricted to protected environments). Confirmed in scope: cloud secrets, Kubernetes configuration and an **age backup private key** set before collection.

**Why it matters:** It demonstrates a no-egress exfiltration technique — public CI logs as the channel, with encoded output defeating value-based secret masking — that any organization with public repos and CI secrets should model. As Socket puts it: "If a repository is public, its logs are public, and encoded output defeats value-based secret masking."

**Action:** Treat every secret reachable by an affected workflow (and matching the harvester's filter) as exposed; search CI logs for **`EXFILB64::`** markers and long unexplained Base64 runs; rotate the age backup private key and cloud/Kubernetes credentials; add build-log egress to your threat model.

Sources:
- Socket — "Bex compromise," Dec 15, 2026 — https://socket.dev/blog/bex-compromise
- StepSecurity — "bex-co/bex compromise," Dec 15, 2026 — https://www.stepsecurity.io/blog/bex-co-bex-compromise
- The Hacker News — "Bex Supply Chain Attack Dumps Production Secrets Into Public GitHub Actions Logs," Dec 15, 2026 — https://thehackernews.com/2026/12/bex-supply-chain-attack-dumps.html

## Defensive tools and advisories
No standalone defensive-tool release or vendor advisory verified inside this window (thin day). The CISA KEV addition above carries the window's defensive-advisory weight (federal remediation directive under BOD 26-04).

## Just missed the window
- **Hostile Harbor AiTM phishing kit (Huntress, disclosed Dec 14):** tied to >2,890 successful logins across 286 identities in 265 partner organizations; scripted takeover in as little as 18 seconds after first sign-in (the kit registers its own authenticator, giving a BEC path that survives password resets). BleepingComputer re-covered it Dec 15, 11:18 AM ET, but the underlying Huntress research predates this window.
- **678 Bitcoin Taproot private keys recovered from flawed signatures:** a study dated late last week (the keys held ~103 BTC) re-reported by The Hacker News Dec 15; distinct from the Ledger SDK randomness-bias flaw already footnoted (ledger 2026-12-11). Out-of-window event.

## Coverage notes
- **Verified count:** 3 main items (counting unit: distinct events — the KEV addition is one event covering two CVEs; the Trend Micro breach and the Bex compromise are one each), plus 2 "just missed the window" footnotes. No padding.
- **Ledger dedupe (~8 candidates suppressed as already reported or re-covers):** NRG Energy customer-data theft (SecurityWeek re-cover; ledger 2026-12-07 `nrg-energy-8k-breach`); Akira infrastructure disruption (viakoo Dec 15 re-cover of the Dec 14 Operation Dystopia takedown; ledger 2026-12-14); Apple iOS 27.3 Private Relay regression (released Dec 14, already suppressed by the 10:09 edition); Ledger SDK Taproot flaw re-cover (ledger 2026-12-11, missed); NemesIIS/CVE-2026-142748 re-covers (Hudson Rock "NemesIIS Global Response," Dec 15 — the vulnerability is ledgered; the Trend Micro breach is reported as a distinct new event); leak-site re-listings of Gorgona / Sub-Rosa / takahashi with new Dec 15 victims (groups ledgered in the 10:09 edition; breachsense Dec 15 additions not itemized as weak ransomware.live claims).
- **Late leads not chased (two-strike rule / "good enough governs," time-boxed retry):** Trezor 114,133-customer shipping-partner headline (CyberSecurityNews Dec 15 — a re-cover of the Dec 14-reported update that already carried the 114,133 figure, ledger 2026-12-14 `trezor-skladdon-update-114133`; article not read); Next.js Dec 15 security release (10 framework vulns, 8 high — single secondary source origami.sa; primary not confirmed); Dropbear ECDSA timing leak CVE-2026-146431 (phoenix.security; single source); SecurityWeek NRG piece (not read).
- **Community lanes:** HN river swept (Algolia, date-bounded to this window): 12 in-window matches for "security"; no reportable cybersecurity story identified (deep enumeration deferred under the time-boxed retry). Reddit lane not run (time-boxed catch-up retry) — limitation noted, consistent with the 10:09 edition.
- **KEV timing basis:** the CISA alert page is date-only (Dec 15); in-window placement is inferred from the 10:09 edition's verified-negative KEV check plus corroborating coverage timestamps (~midday ET), not asserted from a page timestamp.