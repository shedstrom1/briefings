# Cybersecurity Brief — Fri Dec 18 (07:00–12:23 EST): Quiet Window; LiteLLM, State Dept & Samba Just Missed

**Window:** Friday, December 18, 2026, 07:00 → 12:23 EST — a five-hour sweep from this job's 07:00 fire. New-items-only; every candidate was deduped against the reported ledger (original disclosure date governs, not article freshness).

**TL;DR**
- Quiet midday window. The period's significant disclosures all broke Dec 17, just before the window opened: LiteLLM's five critical AI-gateway advisories, the U.S. State Department taking systems offline after a "potential security incident," and Samba's 4.25.4 security release (15 flaws, incl. a pre-auth 9.8). All three are flagged "Just missed the window" below.
- One niche CVE published inside the window: an authorization bypass in Eclipse Ankaios (the Eclipse Foundation's Kubernetes-native edge/automotive orchestrator), CVE-2026-149418, CVSS 8.4, fixed in v1.1.1.
- Leak sites were quiet in-window — the newest ransomnews.com listing (Bavacai) predates 07:00 EST; the overnight Bavacai surge (41 listings) is unverified operator claims, mostly pre-window.
- Ledger dedupe: 14 candidates suppressed as already reported / pre-window (SAP NetWeaver, vCenter, Boston Scientific, Bell Canada, Deloitte, 1Password, PHP gb18030, DOJ, ServiceNow, Barracuda ESG, Anthropic PQC, KEV removals, SonicWall, Acronis).

## Vulnerabilities and patches

**Eclipse Ankaios authorization bypass — CVE-2026-149418** · event date: CVE published Dec 18, 2026 (~07:50 EST)

Eclipse Ankaios (versions 1.0.0–1.1.0), the Eclipse Foundation's Kubernetes-native control plane for edge and automotive workloads, has an authorization bypass in the Control Interface authorizer's path-pattern comparison. A wildcard (`*`) in an allow/deny rule matches any value, but the same treatment is not applied when the wildcard appears in the request's own field or update mask — so a workload can bypass a more specific `denyRules` entry by using a wildcarded request mask. Published rating: CVSS 8.4 (High, CVSS v4.0), CWE-863 (Incorrect Authorization); fixed in Ankaios v1.1.1.

*Why it matters:* Ankaios orchestrates edge/OT-adjacent fleets where denyRules are the isolation boundary; a workload that escapes its deny rules can reach agents and containers it should be barred from. The product is niche, but the flaw class — a wildcard mismatch in authorization path-matching — is a common audit target in policy engines.

*Action:* Upgrade to Ankaios v1.1.1; audit Control Interface allow/deny rules for wildcarded request masks.

Sources:
- "CVE-2026-149418: Eclipse Ankaios bypass in Control Interface" — cve.now, published Dec 18, 2026 — https://cve.now/CVE-2026-149418
- "CVE-2026-149418 — Eclipse Ankaios, Incorrect Authorization" — notcve.org, published 2026-12-18 — https://notcve.org/cve/CVE-2026-149418
- Vulners CVE record (wildcard-mechanism description) — https://vulners.com/cve/CVE-2026-149418

## Attacks and campaigns

No new breach or campaign disclosure landed inside the window (Dec 18, 07:00–12:23 EST). The period's major federal incident — the State Department taking systems offline — broke Dec 17 (see "Just missed" below). Leak-site aggregators were quiet in-window: the newest ransomnews.com listing predates 07:00 EST, and the overnight batch was largely carried by the 07:00 edition.

## Defensive tools and advisories

No new in-window defensive-tool release or advisory. (Context: CISA's BOD 26-04 remediation deadline for the recently KEV-added vCenter CVE-2026-123903 and ONLYOFFICE CVE-2026-142119 falls today, Dec 18 — both already in the ledger.)

## Just missed the window (broke Dec 17 — pre-window)

- **LiteLLM proxy — five critical advisories, no CVE IDs.** Disclosed Dec 17 evening (THN + vero.security ~19:30 EST; surfaced on HN 05:37 EST Dec 18) — both before this window. Two critical: a 9.9 credential-exposure flaw where any virtual key (even single-model-scoped) can, via a mixed-case `Content-Type` header, redirect a provider request to an attacker-chosen address and read the proxy's environment — master key, database URL, cloud credentials ("with the master key the caller has full admin access to the proxy") — plus a 9.8; also an 8.8 privilege-escalation chain (spend-log SQL injection → `proxy_admin` user → `custom_code` guardrail sandbox escape → commands as the proxy process), an 8.2 spend-forgery flaw, and a 7.5 MCP SSRF. Fixes: 1.108.33 / 1.112.9 / 1.113.7 / 1.114.1 (the no-key route was closed earlier in 1.108.21 / 1.111.1). Not in the ledger — October's LiteLLM entry is a separate PyPI supply-chain event. Sources: THN https://thehackernews.com/2026/12/critical-litellm-proxy-flaws-enable.html (Dec 18); GHSA-6g5v-v6mm-qqfv; vero.security https://www.vero.security/blog/litellm-api-key-to-rce-on-every-coding-agent

- **U.S. State Department — systems offline after a "potential security incident."** Reuters exclusive: an internal memo seen Thursday Dec 17 says the State Department took some systems offline; no breach or attribution confirmed. It joins the federal-breach run (Treasury, Defense, Justice, Agriculture; the Dec 8 SHIFTS payroll incident). Pre-window (Dec 17). Source: Reuters https://www.reuters.com/world/us/us-state-department-takes-some-systems-offline-following-potential-security-2026-12-17/ (Dec 17)

- **Samba 4.25.4 / 4.24.11 / 4.23.15 — security release.** Released December 17, 2026: 15 flaws across the AD DC + SMB branches, including CVE-2026-135113 (pre-authentication heap overflow in the AD DC LDAP server, 9.8 — "an unauthenticated client can write data of its choice behind the end of a heap buffer"), CVE-2026-125632 (9.8) and CVE-2026-151236 (talloc array truncation). Pre-window (Dec 17). The ledger carries Samba 4.25.3 (Dec 11); 4.25.4 is new. Sources: samba.org https://www.samba.org/samba/history/samba-4.25.4.html (December 17, 2026); securityonline https://securityonline.info/samba-security-updates-15-flaws-cve-2026-135113/

## Coverage notes
- **Verified count:** 1 new in-window item (Eclipse Ankaios CVE-2026-149418) + 3 just-missed footnotes (LiteLLM, State Dept, Samba 4.25.4). Thin day: the five-hour Friday-midday window fell between the Dec 17 disclosure cluster and the next news cycle.
- **Ledger dedupe:** 14 candidates suppressed as already reported / pre-window (listed in the TL;DR). All three just-missed footnotes are first-time `missed:` tags (no repeat footnotes).
- **Abbott Cancer Diagnostics (~14.5M):** not included — the California AG sample breach notice was filed Dec 11 (pre-window, ~1 week ago); notification letters are still going out and the 14,458,982 figure is a recent breach-tracker tally. Pre-window event, not new this cycle.
- **7-Zip ZS PoC (CVE-2026-140112–140116):** securityonline reported Dec 18 that GitHub Security Lab published PoC exploit generators, but the flaws were disclosed Apr 23, 2026 and patched Nov 2, 2026 (v26.05-v1.5.7-R1); PoC-publication timing unconfirmed, and 7-Zip ZS is a niche fork (stock 7-Zip unaffected). Not included.
- **Leak-site landscape (context, not a window event):** ransomnews.com (snapshot 12:26 EST) shows 100+ orgs listed in 24h across 7 operators, led by Bavacai (41); newest listings predate 07:00 EST (overnight); all operator claims (unverified). December totals: 1,456 listings; 11,944 year-to-date (+42.1% YoY); Qilin leads 2026 with 1,288.
- **Search-provider note:** web_search intermittently fell back to the paid provider (DDGS "No results found"); the HN river + BleepingComputer/THN indexes covered the window, so no in-window item was missed as a result.