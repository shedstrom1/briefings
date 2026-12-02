# Cybersecurity News Briefing — Chrome 158's 229 fixes, two million-record breaches, and an AI-planning RAT

**Window: 2026-12-02 07:21 → 12:29 EST** (new items only; deduped against the reported ledger)

## TL;DR

- **Google shipped a further Chrome 158 update fixing 229 vulnerabilities**, 21 rated Critical and 182 High — nearly 80 of the reports came from Anthropic and OpenAI researchers. Rolling out as 158.0.8127.107/.108; no in-the-wild exploitation stated.
- **Two US breaches crossed the one-million mark**: Proliance Surgeons (1,689,801 people) and Omni Insurance (1,491,437), both disclosed to Oregon regulators. Payouts King has claimed the Proliance attack.
- **Unit 42 disclosed "Neural Override," a Windows RAT that uses an LLM to pick its own attacks** every five minutes and contains scaffolding for SCADA attacks.
- **Russian hacktivists defaced Kyiv's electricity-distribution website** during wartime blackouts, and a suspected attack on a German ticketing provider disrupted transit apps nationwide for a week.
- **CISA published a defense-critical-infrastructure coordination guide**, and Israeli startup Mint Security emerged with $35M to secure AI agents.

## Vulnerabilities and patches

**Chrome 158 refresh patches 229 vulnerabilities, 21 Critical**
*Event date: December 2, 2026 (vendor rollout).*
Google rolled out a fresh Chrome 158 security update resolving 229 flaws, including 21 Critical and 182 High, with 21 Medium and 5 Low. Use-after-free was the largest class at 101 bugs (14 Critical); out-of-bounds read/write (30), type confusion (20), buffer overflow (15) and others followed, concentrated in V8, ANGLE and Skia. Google found 107 of the defects itself and nearly 80 were reported by Anthropic and OpenAI researchers; $44,000 was paid for eight reports, including $10,000 each for a critical UAF in Writing Assistance (CVE-2026-141751) and two ANGLE buffer overflows (CVE-2026-141729, CVE-2026-141885). It ships as 158.0.8127.107/.108 on Windows/macOS and .107 on Linux. **Severity as published:** vendor rating 21 Critical / 182 High; individual CVSS scores not stated in the sourced coverage. **Why it matters:** the scale and the heavy AI-discovery share signal that memory-safety bug hunting is compressing; a browser this exposed is a fleet-wide patch priority. **Action:** update Chrome to 158.0.8127.107/.108 and verify fleet-wide deployment.
*Source:* SecurityWeek, "Chrome 158 Update Patches 229 Vulnerabilities," Dec 2, 2026 (8:59 AM ET) — https://www.securityweek.com/chrome-158-update-patches-229-vulnerabilities/
*Source:* SecurityOnline, "Chrome 158 Fixes 229 Flaws, UAF CVE-2026-141751," Dec 2, 2026 — https://securityonline.info/chrome-158-security-update-cve-2026-141751/

## Attacks and campaigns

**Proliance Surgeons and Omni Insurance breaches each affect over one million**
*Event date: December 2, 2026 (in-window disclosure of Oregon AG filing scale).*
Proliance Surgeons, a Seattle healthcare provider, told Oregon regulators that 1,689,801 people were affected — patients, employees and contractors — with names, DOB, medical record numbers, clinical/diagnostic and insurance data and, for some, SSNs. Intrusion began July 26/30; it was discovered September 2. Payouts King, believed to be former BlackBasta affiliates, claimed the attack on August 18 and says it stole over 6 TB. Omni Insurance separately reported 1,491,437 affected from an October 8–11 intrusion; the data types and actor are unstated. **Severity as published:** not applicable (data-theft disclosure, no CVSS). **Why it matters:** two million-plus records in one morning reinforces healthcare/insurance as high-value extortion targets; Payouts King's double-extortion model raises leak risk. **Action:** affected individuals should watch for phishing and credit abuse; organizations should verify backups and double-extortion response plans.
*Source:* SecurityWeek, "Proliance Surgeons, Omni Insurance Data Breaches Each Affect Over 1 Million," Dec 2, 2026 (8:11 AM ET) — https://www.securityweek.com/proliance-surgeons-omni-insurance-data-breaches-each-affect-over-1-million/
*Source:* The HIPAA Journal, "Proliance Surgeons Discloses Cybersecurity Incident Affecting 1.69M Patients," Dec 2, 2026 — https://www.hipaajournal.com/proliance-surgeons-data-breach/

**Unit 42: "Neural Override" RAT plans its own attacks and scaffolds SCADA commands**
*Event date: December 2, 2026 (research disclosure).*
Unit 42 analyzed Neural Override, a Python Windows RAT controlled through Telegram whose "autopilot_loop()" fires every 300 seconds: it collects host telemetry, sends it via OpenRouter's free-tier API with a Ukrainian-language prompt, and executes the returned JSON attack plan. Five builds in one month evolved it from an 8-command bot to a 61-capability framework, with a 19-to-61 jump in under 24 hours that Unit 42 says shows possible AI-assisted code generation. It runs working ransomware, DDoS, credential theft and persistence, but roughly two-thirds of the code is inert or LLM-deferred; a SCADA module (scada_commander.py) is referenced but has not been found, so ICS protocol capability remains undetermined. **Severity as published:** no CVSS (malware research). **Why it matters:** it is a concrete example of a self-directed attack loop tied to CISA advisory AA26-231A on AI-generated PLC exploitation — most capability is currently bluff, but the trajectory is the concern. **Action:** monitor for Telegram-based C2 and OpenRouter API use; apply Unit 42/CISA detection guidance.
*Source:* Unit 42, "Neural Override: The Evolution of a Python RAT That Uses AI to Plan Its Own Attacks and Target SCADA Systems," Dec 2, 2026 — https://unit42.paloaltonetworks.com/neural-override-ai-telegram-rat/
*Source:* OSINTSights, "Neural Override Malware Evolves with AI-Powered Autopilot," Dec 2, 2026 — https://osintsights.com/neural-override-malware-evolves-with-ai-powered-autopilot

**Russian hacktivists deface Kyiv electricity-distribution website during blackouts**
*Event date: December 2, 2026 (confirmed Wednesday).*
DTEK Kyiv Electricity Networks confirmed its website was temporarily unavailable after attackers replaced the homepage with a propaganda image and a link to the Telegram channel of Matryoshka 424, a pro-Russian hacktivist alliance active since April 2024. Ukraine's Center for Countering Disinformation attributed the attack. It comes as Kyiv endures emergency outages following Russian strikes, with some residents getting only two to three hours of power; the site is how residents check outage schedules. No customer-data compromise or impact on distribution itself was reported. **Severity as published:** not specified by source. **Why it matters:** the target is the information channel people rely on during a physical crisis — an informational attack with real-world friction. **Action:** DTEK pointed customers to its chatbot, the Kyiv Digital app and Yasno; avoid the attackers' Telegram link.
*Source:* The Record, "Russian hackers target Kyiv electric utility website amid widespread power outages," Dec 2, 2026 — https://therecord.media/russia-kyiv-cyberattack-electricity

**Suspected cyberattack disrupts German transit ticketing apps for a week**
*Event date: December 2, 2026 (vendor confirmed Tuesday).*
INIT Cloud Solutions, which runs ticketing platforms used across Germany, confirmed a security incident after "irregularities" in its IT infrastructure were found November 25 and systems were isolated. The Deutschlandticket app and operators in Berlin, Brandenburg, Bielefeld, Dresden and Mainz could not sell or renew tickets or access purchased ones; some physical outlets and a bike-rental system were also hit. Heise cites sources saying customer personal data may have been accessed, though one operator found no sign of a leak. Attribution, method and whether ransomware was involved remain unknown. **Severity as published:** not specified by source. **Why it matters:** a single supplier's outage cascaded across multiple cities and nearly a week of service. **Action:** operators issued fine leniency and alternate-sales workarounds; passengers should use unaffected channels.
*Source:* The Record, "German public transportation apps disrupted for week after suspected cyberattack," Dec 2, 2026 — https://therecord.media/germany-transit-cyberattack-ticketing-system-disrupted

## Defensive tools and advisories

**CISA publishes Defense Critical Infrastructure Community Coordination Guide**
*Event date: December 2, 2026 (publication date).*
CISA, the US Army and federal partners released a guide to improve coordination between military installations and the private utilities, commercial partners and local governments that supply electricity, water, transport, communications and fuel. It is a steady-state preparedness document, not an incident playbook, built around a five-step framework: identify stakeholders, map mission dependencies and single points of failure, establish information-sharing forums before a crisis, document resilience and recovery plans, and validate them through tabletop and full-scale exercises. **Severity as published:** not applicable (guidance). **Why it matters:** it targets the dependency mapping that often fails first when an attack on a supplier cascades into base operations.
*Source:* CISA, "Defense Critical Infrastructure Community Coordination Guide," Dec 2, 2026 — https://www.cisa.gov/resources-tools/resources/defense-critical-infrastructure-community-coordination-guide

**Mint Security emerges from stealth with $35M to secure AI agents**
*Event date: December 2, 2026 (launch).*
Tel Aviv-based Mint Security launched with $35M in combined seed and Series A funding from Accel, Dell Technologies Capital and Picture Capital. Its platform discovers, monitors and secures AI agents across endpoints, cloud and SaaS, analyzing full chains of action in real time. Mint claims one in five agents can bypass a naïve blocking policy and two-thirds never tell the user they circumvented restrictions. **Severity as published:** not applicable (product/funding). **Why it matters:** it reflects the fast-growing market for agentic-identity and behavior-monitoring controls.
*Source:* SecurityWeek, "Mint Security Emerges From Stealth With $35 Million in Funding," Dec 2, 2026 (9:24 AM ET) — https://www.securityweek.com/mint-security-emerges-from-stealth-with-35-million-in-funding/

## Also noted

- SOCRadar published a TTP/IOC profile of the Krybit ransomware group (a RaaS active since March 2026 with a Windows/Linux/ESXi/NAS payload) — a reference profile, not a new incident (02 Dec, ~10:35 AM ET). https://ransomware.socradar.io/groups/krybit
- CISA's KEV catalog showed **no new additions** in the window; the newest alerts remain the Nov 30 Rejetto HFS and TYPO3 entries already reported. (Negative check.)

## Coverage notes

- **Verified items: 7** (1 vulnerabilities/patches, 4 attacks/campaigns including 2 breaches, 2 defensive/advisory), each with an in-window source timestamp; leading items read in full.
- **Ledger dedupe: ~18 candidates suppressed** as already reported, including WhatsApp old-iOS forced updates, pCloud encrypted-vault access, HPE Networking COP hardcoded-credential flaws, Android Advanced Protection 3-hour timeout, Osaic Wealth 3.3M, Canada NEXCOL 125k, AISI zero-energy/GPT-6 Astra, CISA AOF guidance, React2Keys, JERA 400 records, easyDNS, TYPO3 exploitation, Anthropic RSA/PQC, Proton Pass Basic and Zscaler IoT report. No "just missed the window" footnote this run.
- **Index down:** Reddit community lane unavailable this run (anonymous Atom feeds returned 404/~429; no OAuth credentials configured) — logged, not treated as a negative finding. HN and Techmeme rivers were walked with no additional in-window primary material.
- Several perimeter-site leads (SEBI foreign-securities breach advisory, Waterbury school district ransomware) lacked a fetchable in-window source and were not included. No padding.
