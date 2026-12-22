# Cybersecurity News Briefing — December 22, 2026 (12:00 ET edition)

Window: 2026-12-22 07:20–12:20 EST (previous fire → now; new items only).

## TL;DR
- Ivanti's ITSM cloud remains offline; its latest advisory says all credentials shared with ITSM are compromised and must be rotated, with attempted exploitation reported by hundreds of customers.
- Abstract launched Agentic Detection and Response with in-stream detection and new Agentic DFIR, A-UEBA and ASE offerings.
- Airia added verified agent identity and signed delegation controls; UK ministers were told to accelerate cyber resilience.
- Five new ransomware leak-site postings (operator claims unverified). Apple's Dec 21 update also fixed two additional CVEs (just missed).

## Vulnerabilities and patches
**No new in-window vendor patch or CISA KEV addition verified**
CISA refreshed its KEV catalog at 10:13 EST (catalogVersion 2026.12.22; dateReleased 15:13:22 UTC). The count remained 1,861, and the GitHub diff against Dec 18 showed metadata/text changes only—no new CVE additions.
Source: CISA KEV JSON, Dec 22, 2026 15:13:22 UTC — https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
Source: cisagov/kev-data compare, Dec 22, 2026 15:31:45 UTC — https://api.github.com/repos/cisagov/kev-data/compare/b1ef00331a9d0310564b42d15796615e02b73a28...6ba7e640667f144c11e811dee3f5c51846c9d487

## Attacks and campaigns
**Update on previously reported: Ivanti ITSM credential compromise**
Event date: Dec 22, 2026, 07:45 MT (09:45 EST) advisory update; CyberScoop at 10:46 EST.
Ivanti says credentials customers shared with ITSM should be considered compromised and rotated for all commercial customers. It has received reports from hundreds of customers seeing attempted exploitation and says inbound ITSM/service-principal traffic should be treated as malicious and prohibited. Ivanti said it had not seen ticket-data compromise for all but one customer and was contacting that customer; it does not believe a zero-day is being used.
Why it matters: stolen application secrets can mint service-principal tokens with existing permissions, enabling Microsoft Graph reconnaissance, mailbox searches and persistent access. Rotation must be paired with log review and secret reissue after service restoration.
Action: Rotate the credentials relevant to your environment now; block suspected IPs/Tencent traffic; review Entra ID service-principal and Microsoft Graph logs from Dec 20 onward; reissue secrets when ITSM returns.
Source: Ivanti IT Service Management Security Incident, change log Dec 22, 2026 07:45 MT (09:45 EST) — https://hub.ivanti.com/s/article/Ivanti-IT-Service-Management-Security-Incident?language=en_US
Source: CyberScoop, Dec 22, 2026 10:46 EST — https://cyberscoop.com/ivanti-itsm-cloud-offline-artex-ai-attack-storm-3429/

**Ransomware leak-site postings (5)**
Event date: Dec 22, 2026, 08:45–11:52 EST (site timestamps read as UTC).
The new listings are Kangra Coal (EclipseEnergy, 16:52 UTC), Pollak Food & Medical Distributors (Aoqin, 16:50 UTC), douglascounty-ne.gov (incransom, 15:11 UTC), Dragasur C.A (Aoqin, 14:20 UTC), and Premier Medical Laboratory, Inc (incransom, 13:45 UTC). These are operator claims, not independently confirmed attacks.
Why it matters: healthcare, government, energy/utilities and food distribution are affected; Aoqin and incransom account for four of the five postings (two each).
Action: Validate any claimed victim and monitor leak-site activity; no vendor action is stated.
Source: Ransomware.live Latest victims, fetched Dec 22, 2026 12:20 EST — https://ransomware.live/

## Defensive tools and advisories
**Abstract launches Agentic Detection and Response**
Event date: Dec 22, 2026, 08:55 ET.
Abstract launched a platform that detects attacks in the data stream before storage and uses Astro AI to investigate and contain them within customer policies. New Agentic DFIR, A-UEBA and ASE services are available now; Abstract says its in-stream test detected an intrusion in under a second versus tens of minutes for scheduled search tools.
Why it matters: the offering targets machine-speed agentic attacks where collect-store-search workflows are too slow, and it works alongside existing security tools without migration.
Action: Evaluate in-stream detection and Agentic DFIR for incident response; the vendor says the offerings are available now.
Source: Abstract Security Inc / PRNewswire, Dec 22, 2026 08:55 ET — https://www.prnewswire.com/news-releases/abstract-launches-agentic-detection-and-response-to-detect-and-stop-ai-attacks-as-ai-driven-attacks-outpace-incident-responders-302973241.html

**Airia expands AI control plane with agent identity and delegation controls**
Event date: Dec 22, 2026, 08:33 EST (Help Net Security RSS).
Airia binds each model and tool call to a verified agent identity using Entra ID, Okta, OAuth 2.0 Token Exchange, ID-JAG or DPoP. It digitally signs handoffs between agents, enforces permissions at runtime and records the agent, person and decision behind each action.
Why it matters: this addresses delegated authority and revocation across agent chains, rather than only human login identity.
Action: Use verified agent identity and signed delegation; revoke an agent's authority without disrupting unrelated agents.
Source: Help Net Security, Dec 22, 2026 08:33 EST — https://www.helpnetsecurity.com/2026/12/22/airia-ai-agent-identity/

**Also noted: UK PM tells ministers to move faster on cyber defense**
Event date: Dec 22, 2026, 11:20 EST.
Prime Minister Andy Burnham asked ministers to strengthen the resilience of government departments and critical national infrastructure at the first Cabinet Committee on Artificial Intelligence meeting. No implementation plan has been published.
Why it matters: this is a policy signal for AI-driven cyber risk, not a new technical control.
Source: The Record, Dec 22, 2026 11:20 EST — https://therecord.media/uk-prime-minister-urges-faster-ai-cyberdefense-development

## Just missed the window
- **Apple iOS/iPadOS 27.3.1 additional fixes (released Dec 21)** — Apple also fixed CVE-2026-114015 in BoringSSL (CVSS 8.1 per CyberScoop; a privileged network position could intercept traffic) and CVE-2026-145443 in WebKit (severity not specified by source; Private Relay IP disclosure). These fixes were released Dec 21, outside the window; the previously reported MobileBackup CVE-2026-145459 is not repeated.
  Source: Apple Support, released Dec 21, 2026 — https://support.apple.com/en-us/150281
  Source: CyberScoop, Dec 22, 2026 12:06 EST (in-window re-coverage) — https://cyberscoop.com/apple-patches-ios-27-3-1-zero-day-cve-2026-145459-mobilebackup/

## Coverage notes
- Verified: 9 in-window developments (1 update on a previously reported incident + 8 new items, including 5 leak-site postings), plus a no-new-KEV-additions check. Two additional Apple CVEs are footnoted as just missed.
- Ledger dedupe: 8 candidates suppressed as already reported (Nestlé, Apple MobileBackup, GPT-6.2 Cyber, two Woolworths incidents, Australia Post, Monash IVF, and the initial Ivanti suspension). The new Ivanti credential-rotation update is included as an update, not a new item.
- Out-of-window re-coverage not promoted: HMRC, Russian pharmacy chains, Yazio, USPS, PyMilvus, Yodeck, ClickDimensions, and the Australia attribution briefing.
- Coverage limitations: Help Net Security WP API failed twice (500/504), so RSS was used instead. Reddit's anonymous feed returned HTTP 404; HN Algolia was checked. The BleepingComputer Vercel skills.sh article URL could not be resolved after multiple attempts and was excluded. CISA's advisories index had no new items after Dec 18.
