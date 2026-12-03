# Cybersecurity News Briefing: AI-Agent Attacks, Breach Confirmations, Federal Crypto Warning

**Window:** Wednesday, 2026-12-02, 12:29 EST → 17:21 EST (new items only; prior fires swept 07:21–12:29). Severity below is the literal published CVSS/vendor rating, or "Not specified by source."

**TL;DR**
- **Perplexity disclosed it was targeted by an autonomous AI agent** in a two-week credential-harvesting campaign using the open-source Cairn harness; the attacker's own exposed command server let Perplexity map the operation and tip off two other victims. No data was taken.
- **NSO Group had "full access" to Pegasus intercepts**, Polish PM Donald Tusk told parliament Wednesday — a direct challenge to NSO's long-standing claim that it cannot see customer-collected data.
- **Foxconn and Accenture both confirmed breaches Wednesday** after WhiteArmor and INC ransomware claims (12 GB and 35 GB), framing them as contained incidents.
- **CISA, NSA and ONCD jointly warned that AI firms made "recent discoveries" affecting cryptographic systems**, with NSA urging federal operators to immediately accelerate migration to quantum-resistant encryption.
- **No new in-window vulnerability/patch disclosure cleared the dedupe gate** — the day's notable patches all landed before the window or in earlier editions.

## Vulnerabilities and patches

No new vulnerability or patch event was first disclosed inside 12:29–17:21 EST that was not already reported. The significant items in circulation today — Django4Shell (CVE-2026-124827), the Android 17 QPR2 batch, HPE Networking Central hardcoded-credential flaws (CVE-2026-137285/137286), and the Google/Anthropic EDK II PXE finding — were all published before the window or in prior editions. They are listed under "Just missed the window" or in Coverage notes rather than repeated here. CISA's Known Exploited Vulnerabilities catalog was unchanged in-window (version 2026.11.30, 1810 entries).

## Attacks and campaigns

**Perplexity discloses two-week autonomous AI-agent attack aimed at cloud and AI-model credentials**
Event date: 2026-12-02 (disclosure). Severity: Not specified by source.
Perplexity published a postmortem Wednesday describing an attacker who, from 24 October to 8 November, ran an LLM-driven autonomous agent against its infrastructure to harvest cloud and AI-service credentials. The agent rotated disposable accounts and proxies, tested server-side request-forgery URLs against cloud metadata endpoints, swept object-storage and API paths, and attempted privilege escalation; probing peaked at roughly 48,000 requests in 13 minutes on 2 November. Perplexity's own "Computer" agent platform grouped the throwaway accounts and escalated the activity, and all probes were blocked by outbound URL validation and authorization checks. Investigators then found an exposed command-and-control server holding live campaign workspaces aimed at obtaining Amazon Bedrock access to frontier models, and used it to notify two other companies under active attack. TechCrunch reports the harness was Cairn, an open-source agentic framework similar to Artex. No internal services, customer data or platform secrets were accessed.
Why it matters: it is one of the clearest public reconstructions of an agentic intrusion end to end — and a rare defensive win. The attacker's C2 was left internet-exposed, and Perplexity says baseline outbound controls plus continuous agent-driven log triage defeated tens of thousands of adaptive requests over two weeks.
Action: Perplexity recommends validating outbound URLs, enforcing authorization checks on fetch endpoints, and continuously correlating logs by shared IPs/domains rather than per-account rules.
Source: "How Perplexity defended against an autonomous AI attacker," Perplexity (Dec 2, 2026) — https://www.perplexity.ai/hub/blog/how-perplexity-defended-against-an-autonomous-ai-attacker
Source: "Perplexity caught an autonomous AI hacker trying to steal tokens," TechCrunch (11:29 PT / 14:29 ET, Dec 2, 2026) — https://techcrunch.com/2026/12/02/perplexity-caught-an-autonomous-ai-hacker-trying-to-steal-tokens/

**Polish PM says NSO had "full access" to data collected by Pegasus spyware**
Event date: 2026-12-02. Severity: Not specified by source.
Speaking after a closed parliamentary session on a final investigative report, Prime Minister Donald Tusk said Wednesday that NSO Group — the Israeli maker of Pegasus — had "full access" to private data that former Polish officials collected from political opponents, including Tusk's wife, daughter and lawyer. Polish prosecutors allege the former Law and Justice government surveilled 578 people with Pegasus between 2017 and 2022. In October, prosecutors said data left Poland via foreign servers controlled by NSO, which gave it the technical ability to see it, while acknowledging no evidence it actually obtained specific material. Tusk's statement escalates that finding and echoes his claim that the party funded the spyware from a crime-victims' fund. NSO has long maintained it has no visibility into customers' intercepts.
Why it matters: a sitting head of government publicly attributing "full access" to the vendor cuts against NSO's central legal defense and could feed the ongoing export-control and liability fights over commercial spyware.
Source: "NSO Group had 'full access' to data collected through spyware, Polish PM says," The Record (14:26 ET, Dec 2, 2026) — https://therecord.media/spyware-pegasus-poland-israel

**LifeStance Health breach: Redwire gang claims 2.1 million patient records, emails patients directly**
Event date: 2026-12-02. Severity: Not specified by source.
Patients of LifeStance Health — an online mental-health platform used by more than 8,000 US providers — were emailed overnight Wednesday by a group calling itself Redwire, which claims to have stolen data on 2.1 million people. TechCrunch verified a portion of the sample against public records; it contains patient names, emails, phone numbers, referral sources, insurance carriers, appointment dates and some provider names, plus thousands of patient reviews and support tickets. A LifeStance spokesperson confirmed a breach via an unnamed third-party marketing vendor and said there is no indication electronic health records were accessed. The ransom note says LifeStance did not pay. Troy Hunt confirmed one recipient's data was accurate.
Why it matters: the direct-to-patient pressure campaign and the marketing-vendor entry point are both notable — third-party therapeutically-adjacent tools keep surfacing as the weak link in healthcare, and mass-emailing patients maximizes leverage without touching the EHR.
Action: LifeStance says its review is ongoing; patients should treat unsolicited breach emails as credible and watch for phishing that uses the leaked appointment and provider details.
Source: "Hacking group claims data breach at therapy platform LifeStance by mass-emailing patients," TechCrunch (14:08 ET, Dec 2, 2026) — https://techcrunch.com/2026/12/02/hacking-group-claims-data-breach-at-therapy-platform-lifestance-by-mass-emailing-patients/

**Update on previously reported: Foxconn and Accenture confirm breaches after ransomware claims**
Event date: 2026-12-02. Severity: Not specified by source.
Both companies confirmed Wednesday that they are handling breaches previously logged here only as unverified leak-site claims. Foxconn, the world's largest contract electronics maker, said no malicious encryption of host systems was detected, that compromised servers were secured and relevant vulnerabilities patched, and that operations are normal; WhiteArmor, a gang that emerged last month, claims it took 12 GB of employee, supplier and factory data and demanded $15 million. Accenture said the incident is limited to a single environment with no evidence of impact on client systems; the INC gang claims 35 GB of employee and network-infrastructure data. Separately, Comparitech reported a record 1,122 ransomware incidents in November and more than 120 claims already in the first days of December.
Why it matters: these convert prior chatter into confirmed incidents at two very large technology firms, and the "single environment / no encryption" framing suggests data-theft-only extortion rather than disruptive ransomware. The recordNovember tally underlines that volume keeps climbing even as individual victims contain damage.
Source: "Accenture, Foxconn confirm breaches after ransomware groups claim attacks," The Record (13:43 ET, Dec 2, 2026) — https://therecord.media/accenture-foxconn-ransomware-cyber

## Defensive tools and advisories

**CISA, NSA and ONCD warn on AI-era crypto discoveries; NSA urges immediate post-quantum acceleration**
Event date: 2026-12-02. Severity: Not specified by source.
In a joint statement Wednesday, the NSA, CISA and the Office of the National Cyber Director warned that AI companies had disclosed "recent discoveries that impact the security of some cryptographic systems currently in use," while stressing they do not present an immediate, widespread threat. The statement follows Anthropic's publication of theoretical research — reviewed by the Cryptography Incident Review Group and the US government — describing an AI-assisted attack on the mathematics behind lattice cryptography. Separately, NSA published guidance telling owners of classified and military networks to "immediately accelerate" migration to quantum-resistant encryption, remove non-approved algorithms (including some widely used for websites, software signing and cryptocurrencies), and consider 3,072-bit RSA as a stopgap where upgrade is not yet possible.
Why it matters: this is the formal US government position on the Anthropic/PQC episode — treating it as a planning signal rather than a break, while using it to press actual post-quantum migration on the most sensitive networks.
Action: NSA guidance directs operators of national-security systems to inventory and remove non-approved algorithms and move to the new post-quantum standards; the agencies say there is no sign the algorithms have been broken or weakened.
Source: "Feds: AI firms disclosed 'recent discoveries' on cryptography; NSA wants quicker switch to quantum resistance," The Record (14:26 ET, Dec 2, 2026) — https://therecord.media/cisa-oncd-nsa-cryptography-warnings-quantum-resistance-guidance

**Also noted (verified, minor):** CISA's KEV catalog saw no in-window additions (version 2026.11.30, count 1810; newest entries remain the Nov 30 Rejetto HFS and TYPO3 items already reported).

## Just missed the window

- 2026-12-02 | thehackernews.com | CVE-2026-124827 | Django4Shell: incomplete GeoDjango fix enables RCE (CVSS 9.0); fixed in Django 6.1.4/6.0.11/5.2.20 — published 08:30 ET, before the 12:29 window.
- 2026-12-02 | thehackernews.com | CVE-2026-59024+ | Android 17 QPR2 security update: 85 flaws, incl. MPEG-2 decoder and IMS remote-code-execution bugs (High) — published 10:30 ET, before the window.

## Coverage notes

- **Window:** 2026-12-02 12:29 → 17:21 EST (17:00 fire; wall time re-checked once via now_et.py at 17:21).
- **Verified items this edition:** 5 new/update events (3 attack items, 1 update, 1 defensive advisory) + 2 just-missed footnotes. Counting unit = distinct underlying events.
- **Ledger dedupe:** 8 candidates suppressed as already reported or covered by prior fires — notably the CyberStrikeAI ISP intrusion (Microsoft report), TZRat Android malware, HPE Networking COP hardcoded credentials (CVE-2026-137285/137286), Docker Sandboxes key-leak (CVE-2026-136998), WhatsApp/iOS forced updates, pCloud encrypted-vault access, Chrome 158 refresh (229 flaws), and the earlier Anthropic-RSA/CIRG threads.
- **Pre-window, not repeated:** Django4Shell, Android 17 QPR2, Google/Anthropic EDK II PXE finding, TZRat full write-ups — all published 04:26–10:30 ET, i.e. before this window and inside the prior 07:21–12:29 sweep.
- **Community lanes:** HN Algolia rivers (cybersecurity/vulnerability, 40 hits each) yielded no in-window primary material. Reddit was unavailable — both the `search.rss` and `sub netsec/new.rss` anonymous Atom lanes returned HTTP 404; logged as a lane outage, not a negative finding.
- **Tooling notes:** web_search backend failed repeatedly and was abandoned in favor of direct outlet extraction; BleepingComputer and Dark Reading article pages were Cloudflare-gated in-browser (homepages/JSON-LD via web_extract worked). No article was included on a snippet alone; every lead item's page was fetched and its timestamp verified.
