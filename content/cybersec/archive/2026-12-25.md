# Cybersecurity News Briefing — 2026-12-25 07:21 EST

**Window:** 2026-12-24 17:21 EST → 2026-12-25 07:21 EST (2026-12-24 22:21 UTC → 2026-12-25 12:21 UTC; previous completed fire → now; new items only).

**TL;DR**
- **VotingWorks disclosed four unpatched VxSuite issues**, including an unauthenticated voter check-in API, sync-event forgery, unsigned election-package installation and script execution in ballot design. No CVE or fix was available at disclosure.
- **wolfSSL researchers demonstrated three client-certificate authentication bypasses**, each with a researcher-proposed CVSS 3.1 score of 9.1. Update to wolfSSL 5.9.6 or a build containing all three fixes.
- **South Korea's customs agency said a suspected AI-powered hack exposed data on an estimated 860,000 travelers**, including names, birth dates and partial passport numbers.
- **Calif demonstrated a zero-click AirDrop chain on iOS 27.3 despite Contacts Only.** This is a material update to the previously reported CVE-2026-114015; update every device on the Apple Account.
- **Ransomware.live recorded six new leak-site postings** in the window. These are unverified operator claims, not confirmed breaches.

## Vulnerabilities and patches

**VotingWorks VxSuite: four unpatched issues in voter check-in and ballot design**  
**Event date:** December 25, 2026, 00:40 EST (oss-sec disclosure; issues were reported to the vendor in August). **Severity:** No CVE/CVSS assigned; VotingWorks rates issues 1–2 Low, closes issue 3 as designed, and calls issue 4's impact modest.  
The disclosure covers VxPollbook, the networked voter check-in component, and VxDesign, the hosted ballot-design application. The local API on port 3001 lacks authorization and can list voters or check them in; sync events are not bound to their sender and can suppress check-ins from other pollbooks; an unconfigured pollbook can download an unsigned election package from a peer; and VxDesign can execute script through `contest.description` in headless Chromium. None of the four is in the scanning or tabulation code, and all remained present on `main` as of December 22, with no fix available.  
**Why it matters:** The mesh requires IPsec certificates, but the published policy does not restrict peers by component or jurisdiction. A compromised or diverted VxSuite machine could therefore affect other pollbooks, while the unsigned-package path could replace an election definition and voter list. No exploitation was reported.  
**Action:** Tighten the mesh firewall and carry authentication into the application. VotingWorks intends to fix the VxDesign issue; the other issues had no released fix at disclosure.  
**Source:** Abhinav Agarwal, “[No CVE] VotingWorks VxSuite: missing authorization, sync event forgery and unsigned configuration in VxPollbook; script execution in VxDesign,” oss-security, December 25, 2026 00:40:39 EST (December 24, 21:40:39 -0800) — https://www.openwall.com/lists/oss-security/2026/12/25/2

**wolfSSL: three client-certificate authentication bypasses; researcher proposes CVSS 9.1**  
**Event date:** December 25, 2026, 00:47 EST (oss-sec disclosure). **Severity:** Researcher-proposed CVSS 3.1 9.1 for each bypass; no dedicated CVE for these three, and no vendor rating specified.  
Agarwal reproduced three bypasses with nginx 1.28.1 and `ssl_verify_client on`: a client-supplied CA remained trusted after a failed connection until the worker was replaced; certificates from the server's own chain became trusted client issuers; and a resumed TLS 1.3 session accepted a client certificate without proof of the matching private key. Two issues were fixed in wolfSSL 5.9.4 and the remaining trust-store issue in 5.9.6. No production exploitation was reported, and exposure depends on the application integration and configuration.  
**Why it matters:** wolfSSL is used in servers and embedded devices where mutual TLS is a security boundary. Fixes without dedicated CVEs can be missed by CVE-driven scanners, and a stock 5.9.4 build still carries the remaining trust flaw.  
**Action:** Move affected services to wolfSSL 5.9.6 or a build containing all three fixes, rebuild applications and container images that link wolfSSL statically, and restart workers so old processes exit.  
**Sources:** Abhinav Agarwal, “wolfSSL <= 5.9.4: client certificate authentication bypasses and out-of-bounds writes fixed without CVE; wolfCrypt FIPS 140-3 conformance,” oss-security, December 25, 2026 00:47:42 EST (December 24, 21:47:42 -0800) — https://www.openwall.com/lists/oss-security/2026/12/25/3  
The Hacker News, “Researcher Finds 3 wolfSSL Client Certificate Bypasses, All Patched With No CVEs to Track,” December 25, 2026 04:15 EST — https://thehackernews.com/2026/12/researcher-finds-3-wolfssl-client.html  
Crypto Briefing, “Researcher reveals three client certificate bypasses in wolfSSL,” December 25, 2026 05:45 EST — https://cryptobriefing.com/wolfssl-client-certificate-bypasses-mtls/

**Update on previously reported CVE-2026-114015: Calif demonstrates a zero-click AirDrop chain**  
**Event date:** December 24, 2026, 11:29 PM EST (first located public post; Calif's research page is dated December 24). **Severity:** Underlying CVE-2026-114015 is CVSS 8.1 per The Hacker News/GitHub advisory; no separate CVSS was published for the new AirDrop chain.  
Calif researcher Stefan Esser showed that a malformed leaf certificate can be skipped in Apple's BoringSSL glue code, allowing a nearby attacker to impersonate the device owner. With AirDrop set to Contacts Only, the phone accepted and opened a PDF without a tap; Calif then chained three undisclosed iOS 27.3 exploits to demonstrate full device takeover in the lab. A separate stolen-key path also worked against a patched iOS 27.3.1 device. No attacks in the wild or independent reproduction of the full chain were reported.  
**Why it matters:** Contacts Only does not protect against this path, and one weak device can endanger other devices on the same Apple Account. Patching the TLS flaw does not stop an attacker who has already stolen AirDrop key material.  
**Action:** Update every device on the Apple Account to iOS 27.3.1 or later. Set AirDrop to Receiving Off on devices that cannot be updated; Lockdown Mode blocks automatic acceptance but does not prevent spoofed sender identities. Decline unexpected AirDrop requests.  
**Sources:** Calif, “AirDrop Me If You Can,” December 24, 2026 (time not published; public by 11:29 PM EST) — https://calif.io/research/airdrop  
The Hacker News, “iOS Certificate Flaw Could Let Nearby Attackers Force iPhones to Open AirDrop PDFs Without a Tap,” December 25, 2026 01:53 EST — https://thehackernews.com/2026/12/researchers-exploit-ios-certificate.html  
DailyDarkWeb on X, December 24, 2026 11:29 PM EST (status ID decoded to 2026-12-25 04:29:20 UTC) — https://x.com/DailyDarkWeb/status/2136318352410681468  
Cyber Security News, “Zero-Click AirDrop Attack Lets Hackers Take Over iPhones Even With Contacts Only Enabled,” December 24, 2026 22:56 EST — https://cybersecuritynews.com/zero-click-airdrop-attack/

## Attacks and campaigns

**South Korea Customs Service breach exposes estimated 860,000 travelers' data**  
**Event date:** December 25, 2026 (public disclosure; abnormal access was detected December 22). **Severity:** Not specified by source.  
The Korea Customs Service said a suspected AI-powered hack breached its online traveler declaration system, exposing an estimated 860,000 people's data. Potentially exposed information includes names, dates of birth, the first three characters of passport numbers, customs declaration details, the number of accompanying family members and crew-member status, with data accumulated over about five years. The agency blocked the suspicious access and is investigating the scale and method; it did not identify suspects or explain why AI was suspected.  
**Why it matters:** Partial passport numbers combined with birth dates and travel or crew details can enable identity fraud and targeted phishing. The AI attribution remains unproven, and the full scope is still under investigation.  
**Action:** The agency plans to notify affected people and request a joint security inspection by South Korea's National Intelligence Service and Korea Internet & Security Agency. No additional user remediation step was published.  
**Sources:** Reuters, “South Korea says suspected AI hack exposes data of 860,000 travellers,” December 25, 2026 (exact time not shown in the extracted page) — https://www.reuters.com/world/south-korea-customs-agency-says-suspected-ai-hack-exposed-data-about-860000-2026-12-25/  
The Asahi Shimbun/Reuters, “Suspected AI hack exposes data of 860,000 in South Korea,” December 25, 2026 16:40 JST (02:40 EST) — https://www.asahi.com/ajw/articles/17164913  
UPI/Yonhap, “Data of 860,000 people may have been exposed in AI-assisted hack of S. Korea customs declaration site,” December 25, 2026 3:49 AM — https://www.upi.com/Top_News/World-News/2026/12/25/korea-South-Korea-hack-cyberattack-AI-customs-declaration-site/9531798188088/  
SBS World News, “Customs Declaration Web Breached... Estimated 860,000 Personal Information Leaked,” December 25, 2026 21:17 KST (07:17 EST) — https://news.sbs.co.kr/english/article.do?news_id=N1008909835

**Six new ransomware leak-site postings; claims remain unverified**  
**Event date:** December 24, 2026 18:22 EST through December 25, 2026 03:29 EST (posting times converted from UTC). **Severity:** Not specified by source.  
Ransomware.live recorded six new postings: AAR CORP (Falcon, final deadline), Comcast (TheCabal, 422.1 MB sample), Inbar Hotel (Rhysida, 141 GB claim in a combined DOMAR/Inbar entry), Mantina Quarries and Mantina Concrete (Incransom, confidential business data), Instacart (Emperador, 74.2 MB and a $400,000 demand), and CSX Group (Whitearmor, a $2 million demand and employee/vendor data claims). DOMAR's earlier December 22 posting was already in the ledger and was not counted again. These are operator claims, not confirmed breaches; no independent victim confirmation was found.  
**Why it matters:** If substantiated, the claims would affect education, aerospace and defense, retail, transportation, hospitality and manufacturing, including employee, customer and financial data.  
**Action:** Affected organizations can request review or takedown through Ransomware.live; no victim-confirmed remediation action was published.  
**Sources:**
- AAR CORP / Falcon, December 24, 2026 23:22 UTC — https://www.ransomware.live/id/QUFSIENPUlBARmFsY29u
- Comcast / TheCabal, December 25, 2026 08:29 UTC — https://www.ransomware.live/id/Q29tY2FzdEBUaGVDYWJhbA
- Inbar Hotel / Rhysida (combined DOMAR/Inbar entry), December 25, 2026 08:13 UTC — https://www.ransomware.live/id/RE9NQVIgQ29uc3RydWN0aW9uICYgRGV2ZWxvcG1lbnQgTHRkIGFuZCBJbmJhciBIb3RlbCwgWWVodWQgYW5kIEFyYWRAcmh5c2lkYQ
- Mantina Quarries and Mantina Concrete / Incransom, December 25, 2026 08:10 UTC — https://www.ransomware.live/id/TWFudGluYSBRdWFycmllcyBhbmQgTWFudGluYSBDb25jcmV0ZUBpbmNyYW5zb20
- Instacart / Emperador, December 25, 2026 07:22 UTC — https://www.ransomware.live/id/SW5zdGFjYXJ0QGVtcGVyYWRvcg
- CSX Group / Whitearmor, December 25, 2026 04:29 UTC — https://www.ransomware.live/id/Q1NYIEdyb3VwQFdoaXRlYXJtb3I

## Defensive tools and advisories

No new verified defensive-tool release was found. CISA's KEV JSON remained **catalogVersion 2026.12.23**, released **2026-12-23 17:48:01 UTC**, with **1,867 entries**; the CISA advisories index showed no newer alert. The VotingWorks and wolfSSL disclosures above are vulnerability advisories, not new defensive tools.

## Coverage notes
- **Verified new items:** 4 new event groups plus 1 material update on previously reported CVE-2026-114015. The ransomware group contains 6 new unverified postings. Counting unit: event groups, not individual victims.
- **Ledger dedupe:** 21 candidate groups were suppressed as already reported, including repeat “Just missed” footnotes and ServiceNow, Ivanti and Quantum CatDV re-covers. UniNet was also suppressed as a possible duplicate of the already-reported TUS Network entry. CVE-2026-114015 was recognized as a prior event and used only as the base for the allowed AirDrop update.
- **Pre-window/re-cover exclusions:** Lazarus BLINDINGCAN (Gen primary December 23); Adoptium/Temurin (December 24 morning UTC); anacron (December 24 07:59 UTC); SOURCEKIT (December 23); CorpMDM trucking (December 22); HAECHI VII (December 24 10:30 UTC); CSB Bank, GitHub repository malware traps, six Chrome extensions and WordPress file-upload plugins (all before the window); Microsoft ARTEX 19.25M (December 24 15:30 UTC); KFC Japan (December 24 09:00 EST, with an in-window HN re-cover); IKEA (December 21); and other older items. No new “Just missed the window” footnote was added because the ledger's single missed-footnote slot was already used for ARTEX on December 24.
- **Discovery and limitations:** More than 25 candidates across at least 12 outlets were triaged, including BleepingComputer, The Hacker News, SecurityWeek, Help Net Security, The Record, CyberScoop, Dark Reading, The Register, Techmeme, HN, CISA, Ransomware.live, Infosecurity Magazine, CybersecurityNews, Reuters, UPI, SBS, Asahi and oss-security. VotingWorks had no independent outlet coverage in this pass; ransomware claims have no independent victim confirmation. Reddit anonymous feeds returned HTTP 404/429; Security Affairs was blocked; browser_exec was blocked in cron. CISA KEV showed no new additions.
