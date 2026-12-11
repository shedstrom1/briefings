# Cybersecurity News Briefing — Friday, December 11, 2026 (12:20–17:20 EST)

**Window:** December 11, 2026, 12:20 → 17:20 EST (previous fire 12:20 → this fire 17:20). New-items-only; the reported.md ledger dedupe gate was applied to every candidate.

**TL;DR**
- Ryanair disclosed a breach at payment processor **APEXX** affecting ~500,000 passengers — names, contact details and booking references exposed, no payment data; APEXX processing is suspended and online booking changes are restricted.
- The **Czech Interior Ministry** shut down its entire interconnected network after a "very serious and powerful" cyberattack; the Citizen Portal, eDoklady and passport/ID/driving-licence services are offline nationwide, and the Czech National Bank blocked foreign traffic.
- **Deloitte** confirmed a US cyber incident involving personal information in internal employee payroll records; no client systems were affected, and Bloomberg reports the intrusion dates to September.
- **Maryland became the first state to declare a cyber state of emergency** amid the AI-driven unemployment-system attack wave (update on previously reported).
- **Trump ordered a federal civilian cybersecurity review** and will require grant-receiving states to meet basic security protocols.

---

## Attacks and campaigns

**Ryanair breach at payment processor APEXX hits ~500,000 passengers**
Event date: disclosed December 11, 2026; unauthorized access to APEXX occurred on or around December 3, 2026.
Ryanair confirmed that an unauthorized third party accessed the database of its third-party payment service provider APEXX, exposing the names, contact information and flight booking references of approximately 500,000 passengers. No payment information was compromised and Ryanair's own IT systems were not affected. The airline has suspended payment processing through APEXX, disabled online modification of affected bookings (name/date/route changes now require customer service), and reported the incident to Ireland's Data Protection Commission; APEXX says independent specialists have verified containment.
*Why it matters:* Third-party payment-processor breaches are a fast-growing supply-chain exposure for airlines, and exposed booking references are directly usable for credible, targeted phishing (the airline explicitly warned about impersonation using flight details).
*Action:* Ryanair says it will never ask for a full card number or security code by email, text or phone — be cautious of unexpected booking communications, especially those asking you to click links or provide personal information.
Severity: Not specified by source.
Sources:
- BleepingComputer — "Ryanair data breach at payment provider impacts 500,000 passengers," December 11, 2026, 3:16 PM EST — https://www.bleepingcomputer.com/news/security/ryanair-data-breach-at-payment-provider-impacts-500-000-passengers/
- The Guardian — "Ryanair data breach exposes details of half a million passengers," December 11, 2026 — https://www.theguardian.com/business/2026/dec/11/ryanair-data-breach-exposes-details-of-half-a-million-passengers
- Sky News — "Half a million Ryanair passengers hit by data breach," December 11, 2026 — https://news.sky.com/story/half-a-million-ryanair-passengers-hit-by-data-breach-13622764

**Czech Interior Ministry shuts down entire network after "very serious and powerful" cyberattack**
Event date: attack detected Thursday, December 10, 2026; nationwide shutdown and press conference Friday, December 11, 2026.
The Czech Interior Ministry described the attack as "very serious and powerful" and carried out a preventive shutdown of all interconnected systems rather than isolating individual ones, rendering the Citizen Portal (portalobcana.gov.cz), the Public Administration Portal (PVS) and the eDoklady digital-ID app unavailable. All population-registration, identity-card, travel-document and driving-licence procedures were suspended; the Czech National Bank blocked foreign traffic to its website, and police and fire-service sites also went down (emergency services kept functioning). Interior Minister Lubomír Metnar said there was no concrete information on the attacker's source and that he believed the rapid disconnection prevented data theft; Deputy Minister Lukáš Klučka said the basic government registries were not directly targeted. Separately, Poland's Digital Affairs Minister said an attack on the business portal had been "identified and halted," and Greece reported 20,000 intrusion attempts from 1,300 computers in 15 minutes on December 9 with an AI-like pattern.
*Why it matters:* A whole-of-network preventive shutdown of a national interior ministry is an unusually forceful defensive posture and shows the escalating scale and speed of AI-assisted attacks against European public services; the parallel Poland and Greece incidents suggest a coordinated regional wave.
*Action:* No specific public remediation was stated; citizens were directed to watch for restoration updates, and a police/cyber-authority/intelligence investigation is underway.
Severity: Not specified by source.
Sources:
- BleepingComputer — "Czech government shuts down IT systems to contain cyberattack," December 11, 2026, 1:20 PM EST — https://www.bleepingcomputer.com/news/security/czech-government-shuts-down-it-systems-to-contain-cyberattack/
- CNA / Reuters — "Czech ministry pulls services after serious cyberattack, but retains control of systems," December 11, 2026 (05:13, updated 22:13) — https://www.channelnewsasia.com/business/czech-ministry-pulls-services-after-serious-cyberattack-retains-control-systems-6708871
- The Record — "Cyberattack on Czech Interior Ministry disrupts public services nationwide," December 11, 2026 — https://therecord.media/

**Deloitte confirms US cyber incident touching employee payroll records**
Event date: disclosed Friday, December 11, 2026; Bloomberg reports the intrusion occurred in September 2026.
Deloitte said its US business "recently experienced a cyber security incident involving certain personal information relating to internal personnel payroll records," and that no clients or client systems were affected. The firm reported the incident to law enforcement, is notifying regulatory authorities, and is providing support to affected personnel; it did not disclose how many employees were affected or which specific data types were involved. Bloomberg reported that Deloitte LLP was hacked in September and that attackers accessed US payroll records including some staff personal information.
*Why it matters:* A major professional-services firm confirming a long-dwell (September) intrusion into internal payroll systems adds another large organization to the running tally of AI-era breaches, and the employee-PII angle carries direct identity-theft and phishing risk for staff.
*Action:* Affected personnel are being notified and supported directly; no client action is required (no client or client-system impact reported).
Severity: Not specified by source.
Sources:
- Daily Caller News Foundation — "Consulting Giant Hacked, 'Personal Information' In Payroll Records Involved," December 11, 2026, 3:09 PM EST — https://dailycaller.com/2026/12/11/deloitte-us-cybersecurity-incident-payroll-records/
- Reuters (via Traders Union) — "Deloitte's U.S. payroll data affected by cybersecurity incident," December 11, 2026 — https://tradersunion.com/news/companies/show/4675074-deloitte-us-payroll-cybersecurity-incident/
- Bloomberg — "Deloitte US Payroll Data Hacked in September Cyber Incident," December 11, 2026 — https://www.bloomberg.com/news/articles/2026-12-11/deloitte-us-payroll-data-hacked-in-september-cyber-incident

**UPDATE ON PREVIOUSLY REPORTED — Maryland becomes first state to declare a cyber state of emergency (ledger: unemployment-17states-dol-oig)**
Event date: declared Friday, December 11, 2026 (afternoon).
Governor Wes Moore declared a State of Emergency in response to the wave of AI-driven cyber incidents, including the attack on Maryland's Unemployment Insurance system (BEACON), which remains temporarily offline with no estimated restoration time. The executive order authorizes rapid regulatory adaptation, mobilization of state resources, activation of emergency-preparedness plans, and deployment of Maryland National Guard cyber personnel; the state urged residents to distrust unofficial channels and watch for phishing. This is a material escalation of the AI-driven unemployment-system attack wave first footnoted in the ledger on December 10 (17+ states affected since Dec 4, 7+ portals offline). The US Department of Labor told Recorded Future News it is coordinating with multiple state agencies; reported irregularities include unemployment claims filed under deceased individuals' names and unusually high volumes of changes to claimants' banking details and email addresses. AP found sites offline in at least nine states (Kansas, Maryland, Missouri, New Jersey, Pennsylvania, South Carolina, South Dakota, Texas, Wisconsin) at one point.
*Why it matters:* The first gubernatorial state-of-emergency declaration over these attacks marks the point where a multi-state technical incident became a formal whole-of-government emergency response, and the National Guard cyber deployment signals the scale of the labor shortage in incident response.
*Action:* Maryland claimants can call a Claims Agent at 667-207-6520 (Mon–Fri 8am–4pm) or visit the kiosk at 100 S. Charles Street, Baltimore (Mon–Fri 8:30am–3:30pm); the system is temporarily not accepting new claims, and status updates will be posted on the state unemployment insurance website. Employers/third-party agents can call the Employer Call Center at 410-949-0033.
Severity: Not specified by source.
Sources:
- Office of Governor Wes Moore — "Governor Moore Declares State of Emergency to Protect Marylanders Against Recent AI-Driven Cyber Incidents," December 11, 2026 — https://governor.maryland.gov/news/press-releases/governor-moore-declares-state-emergency-protect-marylanders-against-recent-ai-driven-cyber-inc
- The Guardian — "Maryland declares state of emergency as cyber-attacks affect government websites across US," December 11, 2026 — https://www.theguardian.com/us-news/2026/dec/11/maryland-ai-emergency-wes-moore
- The Record — "US Labor Department coordinating with states after cyberattacks on unemployment systems," December 11, 2026 — https://therecord.media/dept-of-labor-coordinating-with-states-unemployment-incident

---

## Defensive tools and advisories

**Trump orders federal civilian cybersecurity review as AI-fueled attacks hit states**
Event date: memorandum issued Friday, December 11, 2026 (AP published 5:09 PM EST).
President Trump directed his administration to require states that receive certain federal grants to follow basic security protocols, as part of a presidential memorandum ordering a cybersecurity review across federal civilian agencies. The memo outlines the administration's response to AI-enhanced cyberattacks affecting critical infrastructure, banking systems and widely used digital tools; it directs agencies to use advanced AI tools to shore up their own cybersecurity, upgrade older technology, and consider disconnecting some systems from the internet. It also encourages companies to voluntarily share information and seeks to ensure AI companies do not face antitrust scrutiny for sharing safety information, per a senior administration official.
*Why it matters:* This is the first formal federal directive tying grant eligibility to baseline state/local security protocols, and the consideration of air-gapping legacy systems shows how seriously the administration is weighing the AI-accelerated threat to under-resourced government networks.
*Action:* No direct public action was stated; states receiving certain federal grants will be required to follow basic security protocols under the review.
Severity: Not specified by source.
Sources:
- Associated Press (via Scranton Times-Tribune) — "Trump orders federal cybersecurity review as AI-fueled attacks hit states," December 11, 2026, 5:09 PM EST — https://www.thetimes-tribune.com/2026/12/11/trump-cybersecurity/

---

## Vulnerabilities and patches

**UPDATE ON PREVIOUSLY REPORTED — NemesIIS exploitation reaches "steady state"; SANS ISC lowers Infocon to Green and documents X-Cmd header technique (ledger: CVE-2026-142748)**
Event date: SANS Internet Storm Center diary published December 11, 2026 (~1:57 PM EST).
SANS ISC reported that NemesIIS exploitation campaigns are using an X-Cmd (Cmd-X) HTTP header to supply commands for execution on compromised IIS servers, and that the "NemesIIS," "IIS2Bleed" and related issues have reached a "steady state," prompting ISC to move the Infocon level back to "Green" (with a possible return to "Yellow" if significant new developments emerge). This is a status/technique update on the critical pre-auth IIS/ASP.NET .NET-Framework RCE (CVE-2026-142748) first reported in the ledger on December 9 and updated December 11 at 09:50 (exploitation surged to ~3,247 servers / ~2,945 organizations, with first IIS2Bleed probing). Prior guidance stands: machineKey rotation is required because patching alone does not invalidate stolen keys.
*Why it matters:* The Infocon downgrade is a de-escalation signal that the acute exploitation wave has stabilized, but the newly documented X-Cmd header technique shows attackers refining command-execution tradecraft, and the machineKey-rotation caveat means organizations that patched without rotating keys remain exposed.
*Action:* Continue to rotate IIS machineKey values and apply the cumulative December fixes (NemesIIS + IIS2Bleed); monitor for any return to Infocon "Yellow."
Severity: Previously reported CVE-2026-142748 (critical); not re-rated in this update.
Sources:
- SANS Internet Storm Center (via CyberSecurityNews.us) — "NemesIIS Exploits Using Cmd-X Headers For Command Execution - Moving back to Infocon 'Green'," December 11, 2026, ~1:57 PM EST — https://cybersecuritynews.us/news/nemesiis-exploits-using-cmd-x-headers-for-command-execution-moving-back-to-infocon-green
- SANS Internet Storm Center diary — https://isc.sans.edu/diary.html

---

## Coverage notes

- **Verified count:** 6 entries — 4 new in-window events (Ryanair/APEXX, Czech Interior Ministry, Deloitte, Trump cyber-review memo) + 2 updates on previously reported events (Maryland state of emergency on the unemployment wave; NemesIIS Infocon-Green/X-Cmd). 2 lead stories. Counting unit: one entry per underlying event; syndicated copies collapsed.
- **Ledger dedupe:** ~21 candidates were suppressed as already-reported via the reported.md gate and are NOT re-listed: GitHub 4,300-repo review (Dec 11 09:50), NemesIIS/IIS2Bleed surge (Dec 11 09:50), Avant ~11M (Dec 11 09:50), Intel Etherscape (Dec 11 09:50), Changi Airport 1.7M (Dec 10 12:38), USCYBERCOM breach (Dec 10 missed footnote), Vapor Panda/Artex 290-org campaign (NBC Dec 10, pre-window + ledger ARTEX entries), Principal Financial (Dec 6), Zveare/Nigeria passport breach (Nov 24 "god-mode-border"; NBC Dec 11 6:07 AM coverage is pre-window re-report), Chaos/BlackSuit takedown (Dec 8 announcement; BC Dec 11 12:09 coverage pre-window + ledgered), orjson unpatched flaws (Dec 10 12:38), Windows Hello KB5135566 (Dec 11 09:50), FortiGate-238/Contracon (Dec 10 17:20), PAN-OS CVE-2026-0342 (Dec 9/10), FortiManager CVE-2026-147577 (Dec 9/10), F5 BIG-IP APM + AI Guardrails zero-days (Dec 9 KEV), IIS OOB patch CVE-2026-105519 (Dec 10 17:20), ShinyHunters FBI 100K (Dec 10 missed footnote), Nestlé (Dec 10 12:38), 17-state unemployment wave base event (Dec 10 missed footnote — Maryland SOE is the new update), LawfulRAT (Dec 8).
- **Borderline disclosures NOT counted as verified in-window items (flagged for next sweep):** (1) **PostHog breach** — attacker chained bugs Dec 6–8 and took 329 third-party AI-provider keys (OpenAI/Anthropic/Google); disclosure blog dated Dec 11 but carries no publication time, and first Hacker News visibility was 17:46 EST (just after the 17:20 window close), so in-window timing is unverifiable. (2) **CNN/Infrawatch report** — Chinese-speaking hackers used the Artex AI toolset to breach 80+ US government websites (7 federal agencies, multiple federal courts, 10 state agencies, 45 municipal bodies) with web shells; CNN article dated Dec 11 with no publication time, first HN visibility 17:45 EST (just post-window). Both are dated on the window date but cannot be confirmed inside the 12:20–17:20 slice; the next sweep should verify their exact publication times. (3) **ExamSoft** cyber incident / exam-platform outage surfaced on HN at 16:50 EST (in-window) but only via an aggregator profile whose slug implies a January 2026 incident — primary source and disclosure date unverified, not included. (4) **RadNet** "three cybersecurity incidents" surfaced via an aggregator (TradingView) at 17:15 EST with no primary source located.
- **Pre-window disclosures covered by in-window outlets (not counted; per the always-on rule, the event date anchors):** FL Studio code-execution flaw (Image-Line forum alert Dec 3; BC email-campaign coverage Dec 11 12:30 EST); DHS OIG report on CISA deploying untested CDM tools to 96 federal agencies (report released Wednesday Dec 9; AP/Record coverage Dec 11); UNHCR iRHIS breach, 660,000 people (statement Dec 4–7); Runa/European gift-card breach wave (Runa early Nov, Intersolve Dec 2, Retain24); South Portland ME ransomware attempt (attack Nov 14; forensic follow-up Dec 11); ChristianDatingForFree 3.8M (activity Oct 31 / Nov 6–7).
- **Dead ends / unavailable indexes:** Reddit anonymous-feed lane returned HTTP 404 on both search.rss and new.rss (logged per skill; no third strike attempted, not treated as a negative finding). Reuters/USNews Deloitte fetch was bot-blocked (used Daily Caller, TradersUnion and OkayNews instead); Newsmax Deloitte URL 404'd. Hacker News river (50 most recent stories) walked — no new in-window primary material beyond the borderline items above.
- **KEV negative check:** CISA KEV catalog stands at 1,826 entries; newest addition CVE-2026-140097 (Vite dev-server RCE) was already reported at the 12:20 fire. No new KEV additions inside the 12:20–17:20 window.
- **Community lanes:** Reddit lane unavailable (404); HN river walked (see above). No vendor-catalog negative checks were warranted for this watch scope.
