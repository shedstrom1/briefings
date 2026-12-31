# Cybersecurity News Briefing — glib\*hit public root PoC; eight CVEs added to KEV (catch-up retry)

**Window:** 2026-12-30 07:21 EST → 2026-12-30 19:51 EST (ET; new-items-only). This is the catch-up retry of the missed 17:20 edition; the window starts at the last completed-fire ledger boundary and ends at the helper's `now_et` reading.

## TL;DR

- **Public one-click `glib*hit` exploit released:** a new GitHub repository claims root on a calibrated Ubuntu 22.04 aarch64 build via CVE-2026-136270. This is a material update to an already reported glibc flaw, not a new CVE; the claim was not independently reproduced. **CVSS v3.1 7.8 High.**
- **CISA added eight vulnerabilities to its Known Exploited Vulnerabilities catalog** at 10:51 EST: three Trellix HX flaws (including a CVSS v4.0 10.0 Critical chain), one Broadcom vCenter command-injection flaw, and four PaperCut flaws. The PaperCut subset is an update to the earlier PaperCut event.
- **Zoho confirmed a customer-record breach** after social engineering of two employees. The notice says contact, billing, contract, subscription and sales/support records may have been copied; app data, credentials, payment-card numbers and bank-account numbers were not affected.
- **Italy reported a sharp rise in confirmed-impact cyber incidents:** 1,422 from October 1 through December 28, versus 137 in the comparable 2025 period.
- **Singapore's Maybank incident has a new root-cause update:** MAS/CSA reportedly identified authentication and second-factor weaknesses. Separately, Reuters reported that Anthropic detected and foiled intrusion attempts without evidence that models, weights or customer data were stolen.

## Vulnerabilities and patches

### **Public one-click `glib*hit` root PoC targets specific Ubuntu 22.04 builds**

**Event date:** 2026-12-30. GitHub repository `0xSalik/glibchit` was created at **17:32:45 UTC (12:32:45 EST)**; its initial commit was **17:37:50 UTC (12:37:50 EST)** and the repository was updated at **19:40:05 UTC (14:40:05 EST)**, all inside the window.

The repository publishes `oneclick.py` and `exploit.py` for **CVE-2026-136270 / GLIBC-SA-2026-0033**. Its README claims a working local-root exploit on a calibrated Ubuntu 22.04 LTS **aarch64** system with glibc `2.35-0ubuntu3.15` and util-linux `2.37.2`, including a reported root result after 1,985 attempts in 7.18 seconds. That is the author's claim, not an independent validation; the repository specifically requires a German translation catalog and names the affected package versions, so it should not be generalized to every Linux installation.

**Severity:** CVE record **CVSS v3.1 7.8 High**. **Why it matters:** a public one-click local-privilege-escalation path lowers the barrier on unpatched systems, but this is an exploit release on a previously disclosed CVE—not evidence of new active exploitation. **Action:** install the glibc fix containing commit `360590d3`; for Ubuntu 22.04, the repository states `2.35-0ubuntu3.19` or later is fixed (`3.20` is also mentioned as available). Do not run untrusted PoC code in production or downgrade glibc to reproduce it; use an authorized, isolated lab if testing is necessary.

**Sources:**
- GitHub repository and README, created **2026-12-30T17:32:45Z**: https://github.com/0xSalik/glibchit and repository metadata: https://api.github.com/repos/0xSalik/glibchit
- Initial commit metadata, **2026-12-30T17:37:50Z**: https://api.github.com/repos/0xSalik/glibchit/commits?per_page=10
- Hacker News submission, **2026-12-30T21:56:54Z (16:56:54 EST)**, “Working PoC for Glib\*Hit”: https://news.ycombinator.com/item?id=51125024
- Original CVE record, published **2026-12-08T17:48:26Z**, CVSS v3.1 7.8 High: https://cveawg.mitre.org/api/cve/CVE-2026-136270
- Original Wakefield research background (updated Dec 29; earlier phase): https://wakefield.co/research/glibc-local-privilege-escalation

### **CISA added eight actively exploited flaws to KEV; patching and compromise checks are urgent**

**Event date:** 2026-12-30. CISA's KEV JSON reports `catalogVersion: 2026.12.30`, `dateReleased: 2026-12-30T15:51:05Z (10:51:05 EST)`, and `count: 1882`.

- **Trellix HX Console — CVE-2026-13403, CVE-2026-107101, CVE-2026-107105.** Published ratings are **CVSS v4.0 10.0 Critical, 9.2 Critical and 9.2 Critical**, respectively. Trellix describes a chained SSRF and authentication-bypass path capable of enabling unauthenticated arbitrary command execution on affected HX deployments. The earlier vendor disclosures and hotfixes predate this window; the new event is the Dec 30 KEV addition. Trellix says to install the latest Security Content (`999.108`/`999.208`, or the model-specific later variant), restrict WebUI/SSH and internet exposure, hunt the published IOCs, and rotate PKI keys/redeploy agents where compromise is suspected.
- **Broadcom VMware vCenter — CVE-2026-149566.** Published rating **CVSS v3.1 7.2 High**; Broadcom labels the advisory **Important**. It is an authenticated sendmail command-injection flaw. Fixed versions are **9.1.2.0100, 9.0.2.0400 and 8.0 U3n**; Broadcom gives no workaround. The earlier advisory was published Dec 17–18; only the KEV addition is new here.
- **PaperCut NG/MF — CVE-2026-94182, CVE-2026-160616, CVE-2026-160618, CVE-2026-160619.** Published ratings are **CVSS v4.0 9.3 Critical, 7.1 High, 5.9 Medium and 9.2 Critical**, respectively. This is an **update on the previously reported PaperCut urgent-patch event**, not a new breach. PaperCut says to upgrade to **26.0.8 or 25.0.15**, keep internet access blocked until upgraded, and check the published IOCs.

**Why it matters:** CISA's KEV additions mark known exploitation, and the Trellix/PaperCut chains can turn exposed management or print infrastructure into an initial foothold. Patching does not itself remove an existing compromise. **Action:** prioritize the fixed versions and compromise assessment above; KEV due dates are in CISA's KEV JSON.

**Sources:**
- CISA alert, **2026-12-30**; KEV machine-readable release **2026-12-30T15:51:05Z**: https://www.cisa.gov/news-events/alerts/2026/12/30/cisa-adds-eight-known-exploited-vulnerabilities-catalog and https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
- Trellix advisory (original post Dec 14; last updated Dec 16; earlier phase): https://www.trellix.com/trust/security-update-for-trellix-hx-appliances/
- Broadcom VMSA-2026-0012 (initial publication Dec 17; updated Dec 18; earlier phase): https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39937
- PaperCut bulletin (initial Dec 29; updated Dec 30; earlier phase): https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/
- CVE records for published scores: https://cveawg.mitre.org/api/cve/CVE-2026-13403 ; https://cveawg.mitre.org/api/cve/CVE-2026-107101 ; https://cveawg.mitre.org/api/cve/CVE-2026-107105 ; https://cveawg.mitre.org/api/cve/CVE-2026-149566 ; https://cveawg.mitre.org/api/cve/CVE-2026-94182 ; https://cveawg.mitre.org/api/cve/CVE-2026-160616 ; https://cveawg.mitre.org/api/cve/CVE-2026-160618 ; https://cveawg.mitre.org/api/cve/CVE-2026-160619

## Attacks and campaigns

### **Zoho confirms customer records were copied through employee social engineering**

**Event date:** 2026-12-30. Zoho's security notice was published at **23:05:33 +0530 (10:05:33 EST)**.

Zoho says two employees were targeted through social engineering and one account copied customer records. The exposed records can include names, job titles, email addresses, phone numbers, company and mailing addresses, subscription/renewal, invoice, payment and contract details, and sales/support interactions. Zoho says app data, payment-card numbers, bank-account numbers and user credentials were not affected. A second outlet published the same disclosure at **2026-12-31T00:33:15Z (19:33:15 EST)**, still inside the window.

**Severity:** Not specified by source. **Why it matters:** the notice identifies real invoice, renewal and contact data, creating a credible targeted payment-phishing and supplier-impersonation risk even without credential theft. **Action:** verify payment requests through known contacts, ignore suspicious communications, and use Zoho's breach-notification channel (`breach-notification@zohocorp.com`) or its published regional support numbers rather than links in the message.

**Sources:**
- Zoho primary notice, published **2026-12-30T23:05:33+0530**: https://www.zoho.com/blog/general/security-notice.html
- SecurityOnline second report, published **2026-12-31T00:33:15Z**: https://securityonline.info/zoho-data-breach/
- Softoholic second report, updated **2026-12-30T20:58:28Z**: https://softoholic.com/zoho-security-incident/

### **Update on previously reported Maybank Singapore incident: authentication weaknesses identified**

**Ledger reference:** `maybank-singapore-unauthorized-transfers` (Dec 28 edition). **Event date:** 2026-12-30.

Reuters reports that MAS and the Cyber Security Agency of Singapore identified a weakness in Maybank's consumer internet-banking authentication process and another weakness that could bypass second-factor authentication. The earlier incident affected about **1,160 customers** and included **138 customers experiencing unauthorized fund transfers totaling S$227,000**; Maybank2u remains suspended while the bank says both vulnerabilities have been addressed. MAS/CSA checks at other major lenders reportedly found no similar vulnerabilities.

**Severity:** Not specified by source. **Why it matters:** this is a material root-cause update to the earlier incident, showing an authentication control failure rather than only a phishing lead. **Action:** Maybank says the platform remains suspended and the weaknesses are addressed; customers should use official channels and verify any payment or account-change requests independently.

**Sources:**
- Reuters, **2026-12-30**; Reuters Asia social posts at **2026-12-30T18:00:45Z (13:00:45 EST)** and **2026-12-30T20:40:14Z (15:40:14 EST)**: https://www.reuters.com/legal/government/maybank-singapore-cyberattack-caused-by-authentication-flaws-central-bank-says-2026-12-30/
- 933theDrive syndication, published **2026-12-30T15:58:55Z (10:58:55 EST)**, modified **2026-12-30T17:28:21Z (12:28:21 EST)**: https://www.933thedrive.com/2026/12/30/maybank-singapore-cyberattack-caused-by-authentication-flaws-central-bank-says/

### **Reuters exclusive: Anthropic says it foiled intrusion attempts**

**Event date:** 2026-12-30. A syndicated copy was published at **2026-12-30T18:36:33Z (13:36:33 EST)**, and the HN submission appeared at **19:32:25Z (14:32:25 EST)**.

A source familiar with the matter told Reuters that Anthropic detected and foiled attempts to break into its systems, similar to the code theft Google described around December 24–25. Reuters says there was no indication that anything was stolen and no reported impact to Anthropic's source code, customer or employee data, models or weights; Reuters could not establish that the same actor was involved. Anthropic had not commented publicly when the report was published.

**Severity:** Not specified by source. **Why it matters:** this is an attempted-intrusion disclosure, not a confirmed Anthropic breach and not the already reported Google incident. It underscores that AI labs are being targeted for model code and intellectual property. **Action:** none stated; monitor official disclosures.

**Sources:**
- Reuters, **2026-12-30**: https://www.reuters.com/business/media-telecom/anthropic-saw-unsuccessful-hacking-attempts-around-same-time-google-ai-breach-2026-12-30/
- GlobalBanking syndication, published **2026-12-30T18:36:33Z**: https://www.globalbankingandfinance.com/exclusive-anthropic-saw-unsuccessful-hacking-attempts-around/
- Bloomberg Law second outlet: https://news.bloomberglaw.com/ip-law/anthropic-foiled-hacks-similar-to-google-ai-breach-reuters

## Defensive tools and advisories

### **Italy reports 1,422 confirmed-impact cyber incidents in under three months**

**Event date:** 2026-12-30. Euronext's copy was published at **2026-12-30T15:37:55Z (10:37:55 EST)**; Bloomberg's report is timestamped **2026-12-30 at 3:26 PM UTC (10:26 EST)**.

Italian authorities reported **1,422 confirmed-impact cyber incidents from October 1 through December 28**, compared with **137** in the comparable 2025 period. They also reported more than **2,500 data-breach notifications since the start of November**, exceeding all of 2025, and **101 incidents between December 23–28**, versus six in the same period a year earlier. Banks, insurers, energy firms, telecom providers and IT service providers were among the targets; the government convened intelligence and cybersecurity chiefs.

**Severity:** Not specified by source. **Why it matters:** the figures show a national-scale surge and highlight third-party IT-provider concentration and AI-assisted attacks. The reporting does not support an instruction for citizens to withdraw cash. **Action:** the government called for vigilance and coordination; no specific public remediation instruction was stated.

**Sources:**
- Reuters, **2026-12-30**: https://www.reuters.com/legal/litigation/italy-reports-surge-cyberattacks-banks-energy-it-firms-2026-12-30/
- Euronext copy, published **2026-12-30T15:37:55Z**: https://live.euronext.com/en/financial-news/italy-reports-surge-cyberattacks-banks-energy-and-it-firms
- Bloomberg, **2026-12-30 at 3:26 PM UTC**: https://www.bloomberg.com/news/articles/2026-12-30/italy-warns-of-tenfold-surge-in-cyberattacks-ahead-of-election

### **Also noted — unverified leak-site claims (not confirmed breaches)**

These are criminal-group claims indexed by Ransomware.live. Each linked victim page carries an explicit **“Discovered … UTC · first seen on leak site”** timestamp inside the window. The claims are operator-attributed and unverified; possible-duplicate and emerging-group cautions are preserved. This is a selected batch, not an exhaustive leak-site roundup, and is excluded from the confirmed-item count.

- **Qilin — National Beverage:** discovered **2026-12-30 18:22 UTC (13:22 EST)**; Ransomware.live flags a possible duplicate. https://www.ransomware.live/id/TmF0aW9uYWwgQmV2ZXJhZ2VAcWlsaW4
- **Rhysida — Waller County Sheriff Office:** discovered **2026-12-30 15:03 UTC (10:03 EST)**; the group claims extensive law-enforcement data. https://www.ransomware.live/id/V2FsbGVyIENvdW50eSBTaGVyaWZmIE9mZmljZUByaHlzaWRh
- **Rhysida — US Conec:** discovered **2026-12-30 20:39 UTC (15:39 EST)**; the group claims **4.3 TB** including employee, customer and financial material. https://www.ransomware.live/id/VVMgQ29uZWNAcmh5c2lkYQ
- **Payload — Dieckhoff Textilsysteme:** discovered **2026-12-30 22:52 UTC (17:52 EST)**; the group claims **50 GB**. https://www.ransomware.live/id/RGllY2tob2ZmIFRleHRpbHN5c3RlbWVAcGF5bG9hZA
- **CuckLeaks — Openly and Sotheby's:** both discovered **2026-12-30 22:31 UTC (17:31 EST)**; Ransomware.live warns that CuckLeaks is an emerging group and the claims require caution. https://www.ransomware.live/id/T3Blbmx5QEN1Y2tMZWFrcw and https://www.ransomware.live/id/U290aGVieSdzQEN1Y2tMZWFrcw

## Coverage notes

- **Verified count:** 6 event-level entries: 4 new disclosures/advisories (the CISA KEV batch, Zoho, Anthropic and Italy) and 2 material updates (the public glib\*hit PoC and Maybank). The CISA batch contains 8 CVEs; its four PaperCut CVEs are labeled as an update to the earlier PaperCut event and are not double-counted as new. The 5 unverified leak-site batch entries cover 6 victim claims and are separate from the confirmed-item count.
- **Ledger dedupe count:** 9 event-level candidates were suppressed as already reported: the PaperCut patch thread, Coinbase corporate-cash thread, Google Gemini code theft, Citrix CEM breach, Blackboard LMS incident, 1Password breach thread, ARTEX analysis, original glibc CVE-2026-136270 research, and the earlier PQC guidance thread. Where a new in-window phase qualified, it was listed only as an update (PaperCut and glibc).
- **Other exclusions:** 17 candidates were excluded as pre-window re-covers, follow-ups, undated pages, or unverified social claims; these are tracked separately and are not added to the ledger-dedupe count. Notable examples include the Dec 21 Saxo/Xchanging notice, the Dec 29 Unit 42 SynkLoader report, the 07:00 EST PQC statement, the Dec 29 Jamf/iVerify/Group-IB advisories, and follow-ups on the weekend European bank incidents.
- **KEV reconciliation:** catalog `2026.12.23` count **1,867** + 3 Dec 28 additions + 4 Dec 29 additions + 8 Dec 30 additions = **1,882**. The earlier additions were already ledgered and were not re-reported.
- **Discovery and limitations:** candidates came from CISA, GitHub, BleepingComputer, The Hacker News, SecurityWeek, Help Net Security, Techmeme, Hacker News, Reuters, Bloomberg, Euronext, GlobalBanking, SecurityOnline, Softoholic, AsiaOne, WindowsForum and Ransomware.live. Reddit's search and fallback JSON endpoints returned HTTP 404 in this run; HN results were manually gated on exact `created_at` timestamps. Reuters raw metadata requests were blocked, so syndicated copies with explicit UTC timestamps were used for timing. No new defensive-tool release was promoted because the available ScoreSec page had no usable publication timestamp.
