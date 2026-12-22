# Cybersecurity News Briefing — 2026-12-22 17:20 EST

Window: 2026-12-22 12:20–17:20 EST (previous fire → run time; new items only).

## TL;DR
- CISA added **ServiceNow CVE-2026-138442** (CVSS 4.0 **9.3 Critical**) and **Apple CVE-2026-145459** (CVSS 3.1 **7 High**) to its Known Exploited Vulnerabilities catalog on December 22; both have a **December 25** federal remediation due date.
- The UK Labour Party confirmed that **limited member/supporter personal data was accessed** in its earlier cyber incident; its main membership/donation systems and financial information were not improperly accessed.
- A new **Demon Cookies** adversary-in-the-middle phishing kit was disclosed, using fake Adobe Sign lures and locally generated verification codes to target Microsoft 365 accounts despite MFA.
- Cloudflare announced **Autonomous WAF** in closed beta for stateful/agentic attack detection and published eBPF-based UDP flood protection for Cloudflare Realtime.

## Vulnerabilities and patches

**Update on previously reported: ServiceNow AI Platform sandbox escape added to CISA KEV (CVE-2026-138442)**
- **Event date:** 2026-12-22 (KEV addition; catalog released 12:44 EST). Original vulnerability disclosure: 2026-12-17.
- **Severity:** CVSS 4.0 **9.3 Critical** (ServiceNow CNA).
- ServiceNow says the unauthenticated sandbox escape can bypass script-sandbox restrictions and execute arbitrary code on an affected AI Platform instance. It detected **limited exploitation before remediation** and notified affected customers directly. CISA added the CVE to KEV on December 22 with a **2026-12-25** due date and forensic-triage flag.
- **Why it matters:** This is an update on the previously footnoted ServiceNow issue (`CVE-2026-138442-servicenow-ai-platform`, 2026-12-18), not a new vulnerability. KEV status raises the remediation priority for internet-facing and hosted instances.
- **Action:** Apply the appropriate ServiceNow AI Platform updates or upgrade to a patched release; affected customers were notified directly. Federal agencies have a **2026-12-25** due date.
- **Source:** CISA KEV JSON, catalog 2026.12.22 released 2026-12-22 17:44:22 UTC — https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
- **Source:** NVD CVE-2026-138442, last modified 2026-12-22 — https://nvd.nist.gov/vuln/detail/CVE-2026-138442
- **Source:** ServiceNow KB3241765, last updated 2026-12-22 — https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3241765

**Update on previously reported: Apple MobileBackup flaw added to CISA KEV (CVE-2026-145459)**
- **Event date:** 2026-12-22 (KEV addition). Apple released the fix on 2026-12-21.
- **Severity:** CVSS 3.1 **7 High** (CISA-ADP/NVD; The Hacker News reports 7.0).
- Apple says processing a maliciously crafted SQLite database during MobileBackup may lead to arbitrary code execution. The issue was addressed by restricting folders where SQLite databases are processed during backup. Apple is aware of a report that it **may have been exploited in an extremely sophisticated attack against specific targeted individuals on versions before iOS 27.3**.
- **Why it matters:** This is an update on the previously reported Apple fix (`CVE-2026-145459`, 2026-12-21). The new KEV addition confirms active exploitation and gives federal agencies a **2026-12-25** deadline.
- **Action:** Install **iOS/iPadOS 27.3.1 or later**; federal agencies have a **2026-12-25** due date.
- **Source:** CISA KEV JSON, catalog 2026.12.22 released 2026-12-22 17:44:22 UTC — https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
- **Source:** NVD CVE-2026-145459, last modified 2026-12-22 — https://nvd.nist.gov/vuln/detail/CVE-2026-145459
- **Source:** Apple security content for iOS/iPadOS 27.3.1, released 2026-12-21 — https://support.apple.com/en-us/150281

## Attacks and campaigns

**Update on previously reported: UK Labour Party confirms limited member/supporter data access**
- **Event date:** 2026-12-22 (new confirmation; original incident was footnoted on 2026-12-10 as `labour-party-cyber-incident`).
- **Severity:** Not specified by source.
- Labour told members that some personal data belonging to members and supporters was accessed in the incident that forced digital campaigning and membership tools offline. Its main membership and donation systems, and the financial information they hold, were **not** improperly accessed; some data on other digital party systems was accessed, including a limited amount of personal data previously shared with the party.
- Labour notified the NCSC, the Information Commissioner’s Office and police, and is working with digital forensics specialists. It did not disclose the number affected or the responsible party, and promised fuller details in January.
- **Why it matters:** This is an update on the previously footnoted Labour incident, not a new attack. It moves the disclosure from service disruption to confirmed, limited personal-data access and creates a phishing risk for affected members and supporters.
- **Action:** Affected members should handle unexpected emails, texts or calls cautiously and not click links, sign in, or share passwords, verification codes or recovery codes. Labour said it will write again in January with fuller details.
- **Source:** The Record, 2026-12-22 17:39 UTC (12:39 EST) — https://therecord.media/uk-labor-party-data-breach
- **Source:** Crypto Briefing, 2026-12-22 12:50 EST — https://cryptobriefing.com/uk-labour-party-member-data-breach/

**New Demon Cookies AitM phishing kit targets Microsoft 365 despite MFA**
- **Event date:** 2026-12-22 (kit details disclosed; ZeroBEC identified the underlying campaign on 2026-12-11).
- **Severity:** Not specified by source.
- ZeroBEC described a previously unreported adversary-in-the-middle kit using fake Adobe Sign requests with a funding-agreement PDF and calendar invitation. The lure leads to a fake Adobe sign-in page that generates and validates a nine-digit code locally in the browser, then redirects to a Microsoft 365 lookalike login page rather than a Microsoft-issued verification flow.
- The kit has source-code overlap with DEBULL. ZeroBEC saw two Microsoft 365 sign-ins for one compromised account almost back-to-back; a France-based IP hosted the Demon Cookies v3.5.9 admin panel on port 8443, with six additional panels identified in Turkey, Germany, the Netherlands, Romania, Spain and Singapore. The panel uses Flask/Werkzeug and a six-digit operator authenticator, and a design brief suggests AI-assisted development.
- **Why it matters:** The kit combines AitM account takeover with locally generated verification state, showing how phishing infrastructure can imitate a verification step without Microsoft issuing the code. The distributed panels and possible AI-assisted development increase the need to review sign-ins and device registrations, not just passwords.
- **Action:** Not specified by source.
- **Source:** The Hacker News, 2026-12-22 17:31:20 UTC (12:31:20 EST) — https://thehackernews.com/2026/12/new-demon-cookies-phishing-kit-enables.html

## Defensive tools and advisories

**Cloudflare announces Autonomous WAF in closed beta**
- **Event date:** 2026-12-22 (announced 15:50:57 EST).
- **Severity:** Not specified by source.
- Autonomous WAF is a new Cloudflare WAF capability that analyzes a zone’s traffic roughly every 10 minutes to detect stateful attacks, anomalies and agentic vulnerability scanning. It combines heuristics, a lightweight ML model and independent LLMs, then sends a Suspected Attack alert and recommends a custom WAF rule; it does **not** block or challenge traffic by default, and a human reviews and deploys the rule.
- In the first 65 hours of closed beta, it analyzed 17 enrolled zones, raised 30 alerts grouped into 15 detections on four zones, and reported about 96% of high/critical alerts as real attacks while catching about half of attacks in a held-out benchmark. Cloudflare reported no false alarms across 180+ windows of quiet background traffic.
- **Why it matters:** Per-request signatures can miss scanners that rotate tools, IP addresses and TLS fingerprints. Autonomous WAF is designed to catch those patterns by comparing traffic over time, complementing rather than replacing Managed Rules.
- **Action:** Contact your Cloudflare account team to enroll zones in the closed beta; keep Managed Rules deployed and review any recommended rule before deployment.
- **Source:** Cloudflare, 2026-12-22 20:50:57 UTC (15:50:57 EST) — https://blog.cloudflare.com/autonomous-waf/
- **Source:** Cloudflare RSS, same publication timestamp — https://blog.cloudflare.com/rss/

**Cloudflare publishes eBPF UDP flood protection for Realtime STUN/TURN**
- **Event date:** 2026-12-22 (published 13:28:16 EST).
- **Severity:** Not specified by source.
- Cloudflare describes a network filter using eBPF socket filters at the edge to validate STUN/TURN packet structure and allocation state, alongside per-end-user rate limiting. The work addresses a 2025 incident in which a shared DoS-protection limit caused packet loss for other users.
- Cloudflare says its public STUN server received hundreds of thousands of invalid packets over 72 hours between November 18–21, versus a usual rate of about 20,000 invalid packets per second. Subsequent spikes were not comparable to the 2025 incident.
- **Why it matters:** The filter is intended to drop malformed or abusive UDP traffic before it consumes edge capacity without adding latency to legitimate real-time traffic, which is relevant to STUN/TURN and other UDP-based real-time services.
- **Action:** Cloudflare asks operators of STUN/TURN or other real-time UDP services to share mitigations; no customer action is required.
- **Source:** Cloudflare, 2026-12-22 18:28:16 UTC (13:28:16 EST) — https://blog.cloudflare.com/dos-protection-stun-turn/
- **Source:** Cloudflare RSS, same publication timestamp — https://blog.cloudflare.com/rss/

## Coverage notes
- **Verified:** 6 items — 2 KEV updates on previously reported vulnerabilities, 1 breach update on a previously reported incident, 1 new phishing-kit disclosure, and 2 defensive releases.
- **Ledger dedupe:** 8 candidates were suppressed as already reported, including repeat “Just missed” footnotes. A further 21 candidates were excluded by the event-date/window gate because the underlying disclosure predated the window or was a re-cover. Two retrieval dead ends (Shell2shell and the Codeberg/Forgejo commit) were not included.
- **Community/index checks:** HN Algolia was swept for 343 stories in the window. Reddit’s anonymous feeds returned 404/rate-limit responses, and the InfoSecurity RSS endpoint returned 404. CISA’s advisory index had no new alert after December 18; the KEV JSON catalog was used for the two December 22 additions.
- Out-of-window re-covers and unverified leads were excluded rather than padded into the brief.
