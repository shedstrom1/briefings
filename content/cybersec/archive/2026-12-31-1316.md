# Cybersecurity News Briefing — 2026-12-31 12:23 EST

Window: 2026-12-31 07:00 EST → 2026-12-31 12:23 EST (previous scheduled fire → current fire; new items and material updates only).

## TL;DR
- **Lead — d0wnp0ur:** Report URI and iVerify’s in-window research describes an actively developed iOS 27 Safari exploit kit, with at least 449 changes over 55 hours; patch guidance is iOS/iPadOS 27.3 or iPadOS 26.7.4 for older iPads.
- **Urgent update — Halo2Shell:** CISA’s Dec. 31 KEV catalog lists CVE-2026-160777, and Halo posted a new status update at 09:56 EST. Severity: **CVSS-B 9.3 CRITICAL** (VulnCheck CNA; NVD assessment not provided).
- **France:** the Interior Ministry characterized a France Titres data compromise and suspended services; a separate Parcoursup information-site claim and official acknowledgment are also new in-window disclosures.
- **Bittensor:** an in-window analyst review says its modified RISC Zero fork missed a Critical patch; the upgrade PR was opened Dec. 30 and remained open when fetched.

## Vulnerabilities and patches

**Bittensor’s forked RISC Zero integration missed a Critical security update**
Event/research date: 2026-12-31 (Vadim’s posts at 07:46 EST; crypto.news at 09:22 EST). Severity: GitHub advisory **Critical**; CVSS **Not specified by source**.

Vadim says Bittensor copied RISC Zero into its own project and modified seven source files, including proof-verification code, so normal upstream update alerts did not cover the fork. He says the RISC Zero 3.2.0 upgrade PR #3607 changes 52 files (19,629 additions and 19,340 deletions), was opened Dec. 30 after the attack, and was still open when fetched. Crypto.news reports that the Dec. 30 attack drained approximately 230,000 TAO and that the feature was disabled and the unauthorized key removed before processing resumed.

**Why it matters:** A vendored or heavily modified dependency can conceal a known vulnerable version from Dependabot and make remediation a large manual change. The qualifying in-window phase is the new analyst review; the Dec. 15 advisory, Dec. 30 attack, and Dec. 30 PR are context, not separate new items.

**Action:** Keep forks in separately tracked repositories, monitor upstream advisories directly, and disable an affected feature immediately when a security warning arrives rather than waiting for a routine dependency alert.

Source: Vadim on X, “Bittensor missed the security fix…” — 2026-12-31 12:46:37 UTC (07:46:37 EST) — https://x.com/zacodil/status/2138617823748354148
Source: crypto.news, “Bittensor hack puts missed RISC Zero patch under scrutiny after $37m theft” — 2026-12-31 14:22 UTC (09:22 EST) — https://crypto.news/bittensor-hack-risc-zero-missed-security-patch/
Source: GitHub advisory GHSA-2hwm-f3w3-mqh4, “Forged receipts in RISC Zero zkVM 3.1.0 and earlier…” — published 2026-12-15 (pre-window context; Critical; fixed in risc0-zkvm 3.2.0) — https://github.com/risc0/risc0/security/advisories/GHSA-2hwm-f3w3-mqh4
Source: RaoFoundation/subtensor PR #3607, “Upgrade PQ migration proofs to RISC Zero 3.2” — opened 2026-12-30 (pre-window context; open at fetch) — https://github.com/RaoFoundation/subtensor/pull/3607

## Attacks and campaigns

**d0wnp0ur: researchers observe an iOS 27 exploit kit being built in real time**
Event/research date: 2026-12-31 (Report URI published 10:00:06 EST; Reuters/CTV at 11:13 EST). Severity: **Not specified by source**.

Report URI and iVerify say their crawlers first encountered d0wnp0ur on Dec. 28 and recorded at least 449 changes over the next 55 hours as attackers deployed new versions to infrastructure serving compromised websites. The kit targets a Safari vulnerability Apple had patched two weeks earlier; in testing, iVerify demonstrated reliable extraction of Safari cookies after a minor modification to the kit.

Report URI cautions that exposure is not evidence of successful compromise and that the number of affected visitors is unknown. Reuters coverage attributed to the researchers says stolen sessions could be used to access accounts without passwords or completing 2FA/passkey challenges; crypto.news repeats an estimate that roughly a third of iPhones were on older, potentially vulnerable iOS versions, not a confirmed infection count.

**Why it matters:** The delivery path is simply visiting a compromised website on a vulnerable iPhone or iPad. Stolen session cookies can enable account takeover even when the victim has a password, 2FA, or a passkey.

**Action:** Install the latest software updates: minimum iOS 27.3 or iPadOS 27.3, or iPadOS 26.7.4 for older iPads that cannot upgrade to version 27. Updating prevents exploitation of the patched vulnerability but does not establish whether a device was compromised beforehand.

Source: Report URI, “Discovering d0wnp0ur: A New iOS 27 Exploit Kit in the Wild” — published 2026-12-31T15:00:06Z (10:00:06 EST) — https://blog.report-uri.com/discovering-d0wnp0ur-a-new-ios-27-exploit-kit-in-the-wild/
Source: CTV News/Reuters, “Hackers race to weaponize recently discovered iOS vulnerabilities, researchers say” — published 2026-12-31 11:13 EST — https://www.ctvnews.ca/sci-tech/article/hackers-race-to-weaponize-recently-discovered-ios-vulnerabilities-researchers-say/
Source: crypto.news, “d0wnp0ur exploit puts up to 350 million iPhones at risk” — published 2026-12-31 17:00 UTC (12:00 EST) — https://crypto.news/d0wnp0ur-exploit-350-million-iphones-risk/

**France Titres/ANTS: Interior Ministry confirms a data compromise and suspends services**
Event/update date: 2026-12-31 (ministry characterized the compromise late morning; Franceinfo at 10:13 EST and HuffPost/AFP at 10:06 EST). Severity: **Not specified by source**.

The ministry says personal data from France Titres online services may have been stolen and that a data compromise has been “characterized”; ANSSI has been alerted, and France Titres–ANTS plans a report to the Paris prosecutor. Services will remain inaccessible for as long as technical security work requires, and Franceinfo reports that Interior Ministry public sites are being closed for three days for checks.

The earlier morning statement said an intrusion had been detected without data exfiltration; the later ministry statement supersedes that assessment. OxRuby’s claimed dataset sizes are unverified operator claims, not confirmed theft totals. The Paris prosecutor grouped the related Assembly, cadastre/DGFIP, France Titres, and Parcoursup procedures; the earlier Assembly and cadastre incidents are context, not separate new items.

**Why it matters:** The affected services handle government identity and driving-license workflows, and the uncertainty increases phishing risk while the scope is investigated. The outage is a containment measure, not proof that every claimed dataset was stolen.

**Action:** Follow official ministry/ANSSI updates and keep France Titres–ANTS services offline until the technical security work is complete; verify any breach-related SMS, call, or email through official channels.

Source: franceinfo, “Le ministère de l’Intérieur confirme que ‘des données à caractère personnel’ ont pu être dérobées…” — published 2026-12-31T16:13:36+01:00 (10:13:36 EST) — https://www.franceinfo.fr/internet/securite-sur-internet/cyberattaques/le-ministere-de-l-interieur-confirme-que-des-donnees-a-caractere-personnel-ont-pu-etre-derobees-apres-la-cyberattaque-de-france-titres_8351525.html
Source: HuffPost/AFP, “Parcoursup visé par une cyberattaque…” (includes France Titres update) — published 2026-12-31T16:06:53+01:00 (10:06:53 EST), modified 2026-12-31T17:02:12+01:00 (11:02:12 EST) — https://www.huffingtonpost.fr/france/article/parcoursup-vise-par-une-cyberattaque-le-pirate-du-site-de-l-assemblee-nationale-revendique-un-vol-de-donnees_381318.html

**Parcoursup information site: public intrusion claim and ministry acknowledgment**
Event/disclosure date: 2026-12-31 (public claim and ministry statement; the claimant says the intrusion occurred Dec. 27). Severity: **Not specified by source**.

OxRuby claimed to have breached parcoursup.gouv.fr and to have released its Drupal database; the claim was made Dec. 31, while the alleged intrusion dated to Dec. 27. The ministry said the information site is separate from the candidate application platform, no candidate personal data was affected, and names, first names, and professional email addresses of Parcoursup staff and providers were affected. ANSSI was alerted, a complaint is planned, and the information site was made unavailable as a precaution; the course catalog and application calendar remained unchanged.

The claimed complete database dump remains unverified. The ministry’s statement is the scope described here; the separate candidate platform is not reported as compromised.

**Why it matters:** The infrastructure separation limits the apparent impact on applicants, but staff/provider data and the public information site still require containment and investigation.

**Action:** Follow official ministry updates and do not assume the separate candidate application platform is affected without evidence; affected staff and providers are being notified directly.

Source: Sud Ouest/AFP, “Parcoursup : le site d’information visé par une cyberattaque, les données des candidats préservées” — published 2026-12-31 15:42 CET (09:42 EST) — https://www.sudouest.fr/ile-de-france/paris/parcoursup-le-site-d-information-vise-par-une-cyberattaque-les-donnees-des-candidats-preservees-32072674.php
Source: Yahoo! Actualités/AFP, “Parcoursup visé par une cyberattaque…” — published 2026-12-31 16:02 UTC (11:02 EST) — https://fr.news.yahoo.com/sport/parcoursup-vis%C3%A9-cyberattaque-pirate-site-150658865.html
Source: La Croix, “Cybercriminalité : le site d’information de Parcoursup ciblé par un vol de données” — dated 2026-12-31 — https://www.la-croix.com/societe/cybercriminalite-le-site-d-information-de-parcoursup-cible-par-un-vol-de-donnees-20261231

## Defensive tools and advisories

**Update on previously reported Halo2Shell: CISA KEV addition and new Halo status update**
Event/update date: 2026-12-31 (Halo status update at 14:56 UTC/09:56 EST; CISA catalog released at 16:00 UTC/11:00 EST). Severity: **CVSS-B 9.3 CRITICAL** (CNA/VulnCheck; NVD assessment not provided).

CISA’s Dec. 31 KEV JSON lists CVE-2026-160777, a HaloPSA authentication bypass involving Slack import flags in `/api/Tickets`, with `dateAdded` 2026-12-31 and a due date of 2027-01-03. NVD describes unauthenticated attackers being able to create an administrator API application, reset administrator passwords, and delete tickets; the vendor identifies 2.250.115 (stable) and 2.264.9 (beta) as fixed versions. This CVE is distinct from the previously ledgered CVE-2026-160778 but belongs to the same Halo2Shell incident.

Halo’s new status update says it is investigating a reported probing incident on one hosted instance and found no evidence of a working token, administrator access, or customer-data access in that instance; it also reports widespread automated scanning. This is an update on the previously reported Halo2Shell event, not a new breach claim.

**Why it matters:** The KEV designation makes remediation urgent for exposed self-hosted HaloPSA instances, while the vendor’s latest update changes containment guidance without confirming a new compromise.

**Action:** Apply vendor mitigations and follow CISA BOD 26-04 guidance by 2027-01-03 for covered stakeholders. Keep anonymous/unauthenticated functionality disabled, enforce SSO/MFA for agents, review and remove unused API applications, and for self-hosted instances preserve logs/backups and run Halo’s IOC checks.

Source: CISA Known Exploited Vulnerabilities JSON, catalog 2026.12.31, count 1,883 — dateReleased 2026-12-31T16:00:00Z (11:00 EST) — https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
Source: NVD, CVE-2026-160777 — CVE published 2026-12-28 (pre-window original); KEV Date Added 2026-12-31, due 2027-01-03 — https://nvd.nist.gov/vuln/detail/CVE-2026-160777
Source: Halo Service Solutions status page, “Zero day vulnerability found in the /api/tickets endpoint” — update 2026-12-31 14:56 UTC (09:56 EST) — https://status.haloservicesolutions.com/pages/incident/63ef45da7ee94905308a1a4a/6b318584f2a4d403d2308306
Source: Halo, “Checking for a Halo2Shell Exploit” — reviewed 2026-12-28 (pre-window context) — https://www.usehalo.com/checking-for-a-halo2shell-exploit

## Coverage notes
- **Verified count:** 5 in-window items — 4 new disclosures/research phases and 1 material update on a previously reported event; 0 “Just missed the window” footnotes.
- **Ledger dedupe:** 3 candidates were suppressed as already reported/prior missed: Zoho customer records (`zoho-customer-records-20261230`), Anthropic’s foiled intrusion (`anthropic-foiled-intrusion-20261230`), and Crypto.com/ScyllaDB (`missed: scylladb-cloud-security-incident`). Halo2Shell was included once as an update naming `halo2shell-halopsa` and `CVE-2026-160778-halo2shell-update`, not counted as new.
- **Pre-window/re-cover exclusions:** Ripio (detection Dec. 27; filings and public acknowledgment Dec. 29), Assembly and cadastre/DGFIP (earlier incidents; only their in-window judicial consolidation is mentioned), Chicane and HelpNet defensive articles (pre-window metadata), and Vail Resorts, ZeroTier, and GitHub Actions items (pre-window events/re-covers). The Milvus Docker advisory was not included after failed full-retrieval attempts.
- **Window/source limitations:** CISA KEV `dateAdded` is date-only; the explicit in-window anchors are Halo’s 14:56 UTC status update and the catalog’s 16:00 UTC release. Reddit RSS was unavailable (404/rate-limit); HN Algolia and official X pages were used for supplemental discovery and timestamp verification. RTL’s 18:30 CET article was after the 12:23 EST fire and was not used as a source.
- No additional qualifying defensive-tool release was verified in this window.
