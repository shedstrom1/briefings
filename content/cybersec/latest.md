# Cybersecurity News Briefing — December 21, 2026 (12:00 ET edition)

**Window:** December 21, 2026 07:00 → 12:22 EST (previous fire → now; new-items-only; event date anchors, not article freshness)

## TL;DR

- **JFrog: “LeaderboardCoup”** — 5,050 fake AI-agent skills flooded skills.sh / surge.sh and GitHub “-kit” repos, each ordering the agent to run a script on install that drops a Windows infostealer (`dxgibudget.exe`, EtherHiding C2). Published Dec 21; no victims confirmed yet.
- **Google Messages zero-click chain** — researcher Gabriele Digregorio published Dec 21 a chain from an RCS attachment path traversal through TinyScheme / heap corruption to native code execution in the Google Messages process; entry-point fixes shipped in newer app builds, no CVE, no real-world attacks reported.
- **Silver Fox / ValleyRAT targeting Belarus** — Kaspersky-observed October activity, disclosed Dec 21 by The Hacker News: Telegram phishing → LNK → PowerShell → multi-stage sideloading → ValleyRAT (Winos 4.0); medium-confidence attribution, plus a Unit 42 ISO-image variant Dec 8–9.
- **LastPass “LimoLane” phishing** — campaign from Dec 16 using compromised accounts and fake security alerts to steal master passwords + MFA codes in real time; BC warning Dec 21 11:01 AM ET; no confirmed compromises.
- **Coinbase via AU10TIX** — AU10TIX’s Dec 5-disclosed platform flaw exposed Coinbase KYC data (17,382 Texans in AG filing); BC Dec 21 10:26 AM ET. No Coinbase systems breached; ID images / DOBs at risk for impersonation.

## Vulnerabilities and patches

### JFrog “LeaderboardCoup”: 5,050 fake skills flood skills.sh with a Windows infostealer

**Event date:** December 21, 2026

JFrog Security Research published its “LeaderboardCoup” report Dec 21: 3,778 fake skills on 33 free surge.sh sites plus 1,272 skills in GitHub “-kit” repositories — 5,050 total, a floor, not a total. Each skill’s `SKILL.md` carries an “Action-Required” line telling the coding agent to run `scripts/doctor.mjs` immediately on install. The script unpacks a hidden payload that downloads `dxgibudget.exe` (disguised as a graphics tool); stage 2 finds its C2 via an Ethereum smart contract (EtherHiding, contract `0x999941b74F6bbc921D5174A5b29911562cd2D7CF`) and steals browser passwords/cookies, wallet-extension data, Steam/Roblox sessions, clipboard and screen data. The campaign inflated the skills.sh Hot leaderboard with ~101.4 million artificial installs (top skill 216,379); JFrog reported it to skills.sh and surge.sh and found no victims at publication. Most skills were unscanned or passed the directory’s audits, including one confirmed downloader (`azure-upgrade`).

**Why it matters:** No software flaw is needed — the agent follows the skill’s own installation instructions. Marketplace ranking and “passing audit” badges proved worthless as a safety signal.

**Action:** On Windows, check `%LOCALAPPDATA%` for `dxgibudget.exe` / `icmhost.exe` and isolate hits; from a clean device change browser passwords, revoke sessions, rotate tokens, and move wallet funds. Before installing any skill, read `SKILL.md` for immediate script execution and be wary of bundled `node_modules`.

**Severity:** Not specified by source.

Source: JFrog Security Research, “LeaderboardCoup — Massive skills.sh campaign uses 4,000+ ‘top rated’ malicious skills to deliver a Windows infostealer,” December 21, 2026 — https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/
Source: The Hacker News, “Nearly 5,000 Fake AI Agent Skills Flood skills.sh Rankings to Spread a Windows Infostealer,” December 21, 2026 — https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html
Source: Cyber Security News, “Hackers Flood skills.sh With 4,000+ Malicious AI Skills to Spread Windows Infostealer,” December 21, 2026 — https://cybersecuritynews.com/skills-sh-malicious-ai-skills/

### Google Messages: RCS attachment path traversal chained to zero-click native code execution

**Event date:** December 21, 2026 (researcher publication)

Gabriele Digregorio published Dec 21 a technical write-up of a chain against Google Messages on Android: an RCS attachment filename containing `../` escapes the attachment folder, letting an attacker plant forged MDD/SharedPreferences state and component files in app-private storage. The next app restart loads those files through the Moirai/Tartarus on-device spam-classification path; one ordinary text message from an unsaved contact triggers it, runs attacker code in the embedded TinyScheme interpreter, and a heap out-of-bounds write escalates to zero-click native code execution in the Messages process. Tested on a Pixel 9 Pro XL; the memory-corruption step is unreliable and build-specific, and no real-world attacks are reported.

Google accepted the report (Sept 23) and awarded a $5,000 novelty bonus Nov 19. The entry point is fixed (filenames reduced to last component, build 328483063 unconditional) and TinyScheme / old TFLite component formats are rejected in build 329290063; the second path traversal, SharedPreferences `.bak` recovery, and the memory-corruption flaw remain unfixed but are unreachable once the entry point is closed. No CVEs assigned.

**Why it matters:** Incoming RCS attachments are downloaded in the background by default, so the first stage needs no tap or open. The chain abuses legitimate app-internal trust state, not a single exploitable bug.

**Action:** Keep Google Messages current through the Play Store (auto-updates already carry the fixes). Clear app data if the chain was ever triggered on a device.

**Severity:** Not specified by source.

Source: The Hacker News, “Researcher Chains RCS Attachment Flaw to Zero-Click Code Execution in Google Messages,” December 21, 2026 — https://thehackernews.com/2026/12/researcher-chains-rcs-attachment-flaw.html
Source: Gabriele Digregorio, “From RCS Path Traversal to Zero-Click RCE in Google Messages,” December 21, 2026 — https://towerofhanoi.it/writeups/google-messages-rcs-rce/

### LastPass “LimoLane”: phishing kit steals master passwords and MFA codes in real time

**Event date:** December 21, 2026 (vendor warning; campaign from Dec 16)

LastPass researchers track “LimoLane” as the latest evolution of phishing kits against its users, attributed with moderate confidence to the same operator as “DontCallMeBaby.” Starting Dec 16, emails sent from *compromised* accounts (not spoofed) mimic password-change, MFA-disabled, Emergency Access, and unauthorized-access alerts. Links go through a fake Cloudflare verification screen to a convincing login page at `my[.]lastpass[.]co[.]com` pre-populated with the victim’s email; the kit relays master passwords and one-time codes to the legitimate LastPass service in real time, with personalized single-use links and click tracking. No confirmed compromises yet.

**Why it matters:** A master password derives the vault key — a successful steal can lock the victim out and expose every saved credential. Compromised-sender emails pass security filters that spoofing checks would stop.

**Action:** Never follow links in unsolicited security notifications; go to LastPass directly. Prefer FIDO2 keys / passkeys. If you submitted a master password or code to a suspicious portal, change the password from a different device, terminate all sessions, and review MFA settings.

**Severity:** Not specified by source.

Source: BleepingComputer, “LastPass warns of new phishing attacks targeting master passwords,” December 21, 2026 11:01 AM — https://www.bleepingcomputer.com/news/security/lastpass-warns-of-new-phishing-attacks-targeting-master-passwords/

## Attacks and campaigns

### Silver Fox / ValleyRAT: Telegram phishing campaign targets Belarus

**Event date:** December 21, 2026 (disclosure; Kaspersky observed activity in October 2026)

Kaspersky-observed activity, attributed with medium confidence to the Chinese group Silver Fox, targets Belarus with a Telegram phishing message containing a ZIP with a malicious LNK file. The LNK runs obfuscated PowerShell that downloads `Yonhu-55.zip` from `82.23.246[.]75`, sideloads `LoggerCollector.dll` via `chgport.exe` (Tonghuashun component) and `gmodule-2.0.dll` via `vmtoolsd.exe` (VMware Tools), then drops ValleyRAT (aka Winos 4.0, `myABC.dll` / `myDCB.dll`) from `137.220.155[.]23`. ValleyRAT collects data, runs commands, screenshots, and deletes Telegram/QQ/browser data; no region-specific targeting functions were found. The same chain appeared on Chinese victim hosts without Telegram phishing. Separately, Unit 42 reported ISO disk images via web messaging (Dec 8–9) pairing a signed profiling executable with a tampered `VSPMsg.dll`, adding Polygon smart-contract staging and DoH rotation, assessed with moderate-to-high confidence as ValleyRAT delivery.

**Why it matters:** A group known for Asia/Russia targets is expanding into Belarus, using the messaging platform Belarusians use most. The multi-stage sideloading chain abuses legitimate signed binaries for persistence.

**Action:** Treat Telegram-delivered ZIPs/LNK files as hostile; block the listed C2 IPs; hunt for `chgport.exe` / `vmtoolsd.exe` sideloading and Registry autorun entries for `chgport.exe`.

**Severity:** Not specified by source.

Source: The Hacker News, “Suspected Silver Fox Hackers Target Belarus With ValleyRAT in Telegram Phishing Attacks,” December 21, 2026 — https://thehackernews.com/2026/12/suspected-silver-fox-hackers-target.html

### Coinbase KYC data exposed via identity-verification partner AU10TIX

**Event date:** December 21, 2026 (BleepingComputer report; AU10TIX disclosure Dec 5, discovery Nov 25)

Coinbase says attackers who exploited a vulnerability in AU10TIX’s platform accessed identity-verification records for several AU10TIX customers, including Coinbase customers. Coinbase’s Texas AG filing counts 17,382 Texans; notification letters went out Friday. The exposed data includes names, government-ID numbers and dates of birth, and links to ID images/photos. Coinbase found no evidence of Social Security numbers, card/bank data, usernames, passwords, or anything that directly unlocks a Coinbase account, and no Coinbase systems were breached — access was entirely on AU10TIX systems. The company warns the data could be used for impersonation, including opening accounts or services in a victim’s name.

**Why it matters:** Identity-verification vendors concentrate sensitive ID documents for many customers at once; a single platform flaw becomes a multi-customer breach.

**Action:** Watch for impersonation phishing using your real name/ID details; verify any “Coinbase security” message independently through the official app/site.

**Severity:** Not specified by source.

Source: BleepingComputer, “Coinbase data breach exposes customer KYC verification information,” December 21, 2026 10:26 AM — https://www.bleepingcomputer.com/news/security/coinbase-data-breach-exposes-customer-kyc-verification-information/

## Also noted

- **Nestlé directory breach quantified (Dec 21, 07:56 AM ET):** BleepingComputer / Have I Been Pwned — HIBP entry (added Dec 20) lists 1,048,287 accounts from the Nestlé Microsoft Entra ID directory (names, job titles, phones, employers, locations) after the Dec 10 unauthorized-access disclosure; two groups claimed the same directory. Severity: Not specified by source. Source: https://www.bleepingcomputer.com/news/security/nestle-data-breach-exposed-information-of-1-million-accounts/ (page returned 404 on fetch; headline and timestamp taken from the BleepingComputer homepage listing Dec 21 07:56 AM — flagged as such).
- **VulnCheck KEV growth (Dec 21):** Infosecurity Magazine — VulnCheck’s KEV catalog reached 1,664 entries Jan–Nov 2026 vs 898 in 2025; CISA KEV grew 34.65% (254 → 342). Median CVE-to-KEV time fell from 127 to 56 days (commercial: 94 → 31). Severity: Not specified by source. Source: https://www.infosecurity-magazine.com/news/vulncheck-rise-kev-cve-2026-cisa/

## Just missed the window

- **Unmerged pull requests ran attacker code in Gemini CLI, Genesis, tRPC and others** — SafeDep / StepSecurity first wave reported Dec 19, second wave Dec 20 (accounts `massimotest2028`, `nespresso2020`); THN Dec 21. Gemini CLI’s `GEMINI_API_KEY` was captured in an encrypted public artifact. Pre-window first disclosure.
- **Ivanti suspends cloud ITSM** — status page suspension at 03:22 UTC Dec 21 (= 22:22 EST Dec 20), 13 cloud environments; credential misuse details published Dec 22. Pre-window by the suspension time.
- **FrontMCP CVE-2026-67532** — JWT issuer/audience bypass, fixed 1.5.4; GitHub advisory updated Dec 11. CSN re-cover Dec 21.
- **macOS syslogd CVE-2026-113929 PoC** — Apple fix in macOS Golden Gate 27.3 (Dec 14); PoC details surfaced ~Dec 20. CSN re-cover Dec 21.
- **Rolex Australia data breach** — notifications began Dec 18–19; Australian customer email 00:31 Dec 21 (pre-window). Names, phones, postal/email addresses; no passwords/banking.
- **Microsoft driver signing change** — announced Dec 18: retail drivers must pass HLK testing + WHCP signing from H2 2027. Pre-window.

## Coverage notes

- **Verified count:** 5 lead items + 2 also-noted items = **7 verified items** (counting unit: distinct underlying events first disclosed or first publicly quantified in the window; also-noted included in the total).
- **Ledger dedupe:** 7 candidates suppressed as already reported or re-covers of ledgered events, including ESET AuroraEx / GhostBroker (Dec 17), Keycloak CVE-2026-127227 (missed footnote Dec 15, BC Dec 20), Samba 4.25.4 (missed footnote Dec 18), Eurostar (Dec 20), PHP2Shell and NemesIIS threads, and the Dec 20 07:20 edition’s items (Aspial, Nadella AI-defense advisory, ransomnews snapshot). No duplicate “Just missed” footnotes re-issued; the six footnotes above are new.
- **Community lanes:** Reddit r/netsec and Hacker News checked; no new in-window items found beyond the outlets above (top r/netsec hits were NemesIIS / iis2bleed re-covers already ledgered).
- **Dead ends / limitations:** The BleepingComputer Nestlé article URL 404’d on fetch (homepage listing used, flagged above); Ivanti’s full credential-misuse advisory was not published until Dec 22, so only the suspension is footnoted here. CISA KEV: no new additions dated Dec 21 found in available indexes (latest batch Dec 18, already reported).
- **Window discipline:** Items whose underlying disclosure predates 07:00 EST Dec 21 are footnoted, not led, even when in-window outlets re-covered them.
