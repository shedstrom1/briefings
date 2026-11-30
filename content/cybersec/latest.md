# Cybersecurity News Briefing — November 30, 2026

**Window:** Friday 2026-11-27 17:20 EST → Monday 2026-11-30 07:21 EST (weekend sweep; new items only, deduped against the reported ledger).

**TL;DR**
- **RuneScape breached.** Jagex says attackers may have accessed player emails, hashed passwords and authenticator-token data; login servers were pulled offline and all auth tokens reset on Nov 28.
- **College Board confirms a breach** of its account-creation and CSS Profile financial-aid systems. Attackers triggered unauthorized password resets; the nonprofit blames "sophisticated AI tools" and has forced one-time codes on every sign-in.
- **Kenya's eCitizen portal:** hackers began publishing identity records for a reported 32,128,394 Kenyans on the dark web — national IDs, passport copies, fingerprints and KRA PINs. The government disputes the scale.
- **21 cryptographers formed the Cryptography Incident Review Group (CIRG)** on Nov 29 as rumors spread that an AI lab had cracked RSA-2048. No practical break has been publicly demonstrated.
- **Cook County Circuit Court went paper-only** on Nov 30 after a Thanksgiving cyberattack downed its case-management system; the clerk says no personal data was compromised.

## Vulnerabilities and patches

**No new in-window CVE or vendor advisory cleared verification this weekend.** The most consequential flaw disclosed nearby — the RubyGems.org registry RCE (CVSS 4.0 **9.0**, GHSA-7h7w-m82c-x2xg) — was published Nov 26, just outside the window; it is footnoted below. No new CISA KEV additions landed over the weekend (catalog still 2026.11.27, 1,808 entries).

**Unverified underground claim: a tool that silently freezes Microsoft Defender updates — event dated Nov 30, 2026 (report coverage)**
Seller advertising, not a confirmed vulnerability: a tool allegedly leaves Defender enabled and apparently working while pinning signature and platform components at the versions present when it ran. Bi.ZONE, whose forum/marketplace monitoring ran January–October 2026, found Microsoft products in 32% of listings, RCE in 34% and local privilege escalation in 27%; offers to weaken security tools made up 7%. The report names no CVE, affected builds or required privilege, and does not show the tool used in attacks. Severity: **Not specified by source**.
*Why it matters:* A fleet can look green on a "Defender enabled" dashboard while its detection signatures silently age out — a blind spot worth checking directly.
*Action:* BI.ZONE recommends tracking the last successful Defender update and installed signature version alongside the on/off status, and investigating devices whose signatures trail comparable systems.
`Source:` "Hackers Advertise Windows Exploit That Claims to Silently Stop Microsoft Defender Updates," Cyber Security News / cyberpress, 2026-11-30 — https://cyberpress.org/exploit-claims-defender-update-blocking/

## Attacks and campaigns

**Jagex confirms breach of RuneScape and Old School RuneScape — event dated Nov 28, 2026**
Jagex detected unauthorized access to some of its systems on Nov 28, pulled both games' login servers offline as a precaution, and reset every authentication token. Potentially accessed data: player email addresses, hashed passwords and authenticator-token information; Jagex says its initial investigation found no exposure of game information, payment details or other sensitive data. Verification-code emails were delayed by provider throttling (Yahoo/AIM/AOL) and Jagex extended code expiry. Severity: **Not specified by source**.
*Why it matters:* Exposed emails plus hashed passwords plus token data is a phishing-and-credential-stuffing kit; the token reset means authenticator-app users must re-enroll via email verification.
*Action:* Change your Jagex password (and any reused password), re-enable your preferred MFA after logging in, and go directly to the site rather than following links — Jagex is warning players to expect phishing.
`Source:` "November 28 Downtime: Act & Keep Your Account Safe," Jagex/RuneScape, 2026-11-28 — https://secure.runescape.com/m=news/november-28-downtime
`Source:` "RuneScape dev discloses breach, warns players to change passwords," BleepingComputer, 2026-11-30 — https://www.bleepingcomputer.com/news/security/runescape-devs-warn-players-to-change-their-passwords-after-breach/
`Source:` "RuneScape maker Jagex confirms breach, resets authentication tokens," Help Net Security, 2026-11-30 — https://www.helpnetsecurity.com/2026/11/30/runescape-disruption-data-breach/

**College Board confirms breach; attackers forced password resets — first notice Nov 27, confirmed Nov 28, updated Nov 29, 2026**
Students reported unexpected password-change emails on Thanksgiving; the changes traced to a North Bergen, New Jersey device. College Board confirmed attackers reached the systems used to create accounts and submit CSS Profile financial-aid applications, viewed basic registration data (names, email addresses) for a subset of users, and triggered password resets. It says a third-party vendor holding submitted financial-aid data suffered a linked breach at the same time, and attributes the intrusion to "sophisticated AI tools" that found a flaw in the professional-account signup page. New registration and CSS Profile access are suspended; test scores and exam content are said to be untouched. Severity: **Not specified by source**.
*Why it matters:* It hits during application season, with aid deadlines as early as Dec 1 and the Dec 5 SAT — and the same account-creation/reset workflow is being abused for account takeover and phishing.
*Action:* Reset only through CollegeBoard.org, expect a one-time sign-in code, treat unexpected reset emails as a targeting signal, and contact the organization if your account is locked.
`Source:` "College Board confirms data breach after unauthorized password changes," BleepingComputer, 2026-11-28 12:45 — https://www.bleepingcomputer.com/news/security/college-board-confirms-data-breach-after-unauthorized-password-changes/
`Source:` "Hackers trigger password resets in College Board breach," Malwarebytes, 2026-11-30 — https://www.malwarebytes.com/blog/news/2026/11/hackers-trigger-password-resets-in-college-board-breach
`Source:` "College Board, the SAT Exam Provider, Suffers Data Breach and Initiates Password Resets," Cyber Security News, 2026-11-30 — https://cyberpress.org/college-board-data-breach/

**Hackers publish identity records for a reported 32 million Kenyans from eCitizen — event dated Nov 28, 2026**
Hackers began posting eCitizen data on the dark web, and Nation's review of the leaked files found records tied to 32,128,394 people. Reported fields include national ID numbers, passport copies, dates of birth, fingerprints, KRA PINs and Social Health Authority digital health IDs. A actor calling itself ByteToBreach claimed roughly 740 GB (600 GB identity documents, 100 GB database content, 40 GB source code) and access to single-sign-on systems for connected government services. The State Department for Immigration and Citizen Services acknowledged unauthorized access on Nov 24, said eCitizen stays online, and an eCitizen director dismissed the breach reports; Kenya's Data Protection Act requires notification within 72 hours. Severity: **Not specified by source**.
*Why it matters:* A password reset cannot undo an exposed passport or fingerprint; these identifiers are durable material for impersonation and fraud. Government has not confirmed the 32 million figure or which records were taken.
*Action:* The Interior Ministry urged users to change eCitizen passwords, watch for suspicious calls/texts/emails, go directly to the portal, and never share a verification code or M-PESA PIN.
`Source:` "Kenya eCitizen Data Breach – Hackers Reportedly Leak Identity Records of 32 Million Kenyans," Cyber Security News, 2026-11-28 — https://cybersecuritynews.com/kenya-ecitizen-data-breach/
`Source:` "Alleged eCitizen Breach: 32 Million Records Leaked," Techweez, 2026-11-28 — https://techweez.com/2026/11/28/ecitizen-breach-32-million-records-leaked/
`Source:` "eCitizen hackers begin leaking data of 32 million Kenyans on dark web," Nation, 2026-11-28 — https://nation.africa/kenya/news/ecitizen-hackers-begin-leaking-data-of-32-million-kenyans-on-dark-web-5687214

**Cook County Circuit Court switches to paper-only after Thanksgiving cyberattack — announced Nov 30, 2026**
The clerk's office began manually processing "all case types" on Nov 30 after a cyberattack on Thanksgiving Day knocked the court's online case-management system offline. The clerk confirmed users' personal information was not compromised and say the incident is under investigation; no restoration date was given, some filing delays are expected, and all hearings will proceed as scheduled. Severity: **Not specified by source**.
*Why it matters:* It is a live example of paper fallback keeping a large court system functioning — and a reminder that the disruption, not always data theft, is the operational goal.
`Source:` "US county court is now paper-only following cybersecurity incident," The Verge, 2026-11-30 10:35 UTC — https://www.theverge.com/tech/1046182/cyberattack-cook-county-court-paper-only-filings

**Also noted — leak-site roundup (Nov 30):** Ransomnews logged 18 operator claims in the prior 24 hours — INC Ransom (6), Qilin (3), NightSpire (2) — versus 14 on Nov 29 and a seven-day average of 43.3. Listings included Foxconn (Whitearmor, in duplicate) and a Walmart claim from Inception (58 GB / 117,244 files, deadline expired). All are operator claims, not verified incidents. https://ransomnews.com/ransomware-attacks-today/

## Defensive tools and advisories

**21 cryptographers launch CIRG as RSA-2048 "AI break" rumors spread — event dated Nov 29, 2026**
The Cryptography Incident Review Group appeared on Nov 29 when Anthropic security engineer Steve Weis shared its website; it lists 21 members including Dan Boneh, Matthew Green, Yael Tauman Kalai and Vinod Vaikuntanathan, and says it will advise on disclosing a cryptographic break, notifying affected parties and planning resilience. The site lists no founder, charter, founding date or formal authority, and its sole "Forthcoming statement" was still unpublished. Weis said CIRG is independent of Anthropic. As of Nov 30 no practical break of a properly generated RSA-2048 key had been demonstrated; Scott Aaronson said on Nov 27 that an expected theoretical result posed no immediate danger to deployed systems, and Coinbase said on Nov 28 no one had publicly broken a major blockchain's signature scheme. Severity: **Not specified by source**.
*Why it matters:* The gap between "a labs cryptanalysis result" and "deployed RSA is broken" is enormous — polynomial time does not imply a practical attack, and TLS 1.3 forward secrecy limits the damage of a stolen signing key.
*Action:* Act on what is confirmed, not rumor; a claim becomes decision-relevant only with a reproducible method, the affected keys, and the real compute cost.
`Source:` "Cryptographers form review group as RSA-2048 break rumors spread," CyberInsider, 2026-11-30 — https://cyberinsider.com/rsa-2048-break-rumors-cryptographers-review-group/
`Source:` "AI Encryption Break Rumors: 21 Cryptographers Form Review Group With No Stated Authority," Tech Times, 2026-11-30 05:49 EST — https://www.techtimes.com/articles/331791/20261130/ai-encryption-break-rumors-21-cryptographers-form-review-group-no-stated-authority.htm

**Also noted — no CISA KEV additions over the weekend.** The catalog remained at version 2026.11.27 with 1,808 entries; the latest additions (Nov 27) were the already-reported GeoServer and Drupal installer flaws. Negative check only.

## Just missed the window

- **RubyGems.org registry RCE (GHSA-7h7w-m82c-x2xg), CVSS 4.0 9.0** — advisory published Nov 26, before this window. A push-key holder could feed an ignored `!ruby/regexp` YAML tag into gem metadata, getting compiled before ownership checks; chained locally with a Ruby 4.0.9 regex-compiler memory bug to code execution in the upload worker. Hosted service fixed, no evidence of exploitation across 29,100 audited gems; self-hosted operators must update to a fixed commit. https://thehackernews.com/2026/11/critical-rubygems-flaw-could-have-let.html
- **New Balance Japan, 3.74 million customer records via KARTE/PLAID** — notice dated Nov 26. Customer numbers, gender, DOB, purchase names and 120,000 hashed emails; KARTE's breach touched 570 Japanese companies. https://www.bleepingcomputer.com/news/security/new-balance-japan-suffers-breach-exposing-37-million-customer-records/
- **easyDNS AWS-account breach** — disclosed on the company blog Nov 27 at 20:56 UTC (~15:56 EST), roughly 80 minutes before the window opened. Unsalted easyMail password hashes and customer AWS/BYOK keys exposed. https://easydns.com/blog/2026/11/27/easydns-data-breach/

## Coverage notes

- **Verified count:** 5 lead items and 2 "also noted" items inside the window, plus 3 "just missed the window" footnotes (each new to the ledger). Categories: Vulnerabilities and patches (thin — no new in-window CVE), Attacks and campaigns (4 leads + roundup), Defensive tools and advisories (1 lead + negative check).
- **Ledger dedupe:** ~15 in-window candidates were suppressed as already reported (USAF Cloud One, SAP GitHub, UK DWP, pCloud Pass, Boston Scientific vishing, FinCEN, FIFA, Flight Centre, Zodia Custody, 1Password, Todoist, DIGIT SQLi, NoisyTCP/KVM, and the Nov 27 CISA KEV batches). Repeat "just missed" footnotes were not re-listed.
- **Retrieval limits:** Reddit was unavailable — both anonymous lanes returned HTTP 404 (search.rss and sub listings); the HN river and live breach/ransom trackers were used instead. The search backend failed intermittently on several queries; no lead was included on a snippet alone, and every cited page was fetched. RubyGems' GitHub advisory page could not be fetched directly; the advisory's date, CVSS and details were confirmed via two independent write-ups.
- **Dead ends (two strikes each):** a claim about AI coding agents hijacked to steal 77 credentials, a Reykjavík city ransomware claim, and Buda.com's 190,000-client breach could not be pinned to an in-window, fetched source with corroboration — left out rather than padded.
