# Cybersecurity News Briefing — December 28, 2026

**Window:** 2026-12-25 17:20 EST (previous completed fire) → 2026-12-28 07:20 EST (new-items-only; event/disclosure date governs).

## TL;DR
- **Apache ActiveMQ CVE-2026-149118** is a critical pre-authentication RCE when a WebSocket connector is reachable; fixed releases are 5.19.13 and 6.4.1.
- **Halo2Shell** gave unauthenticated attackers a path to SYSTEM on HaloPSA servers. Hosted instances were patched and restored by 06:25 UTC on December 28; self-hosted operators still need the fixed build and compromise checks.
- **Blackboard's global LMS outage, Samsung's vendor-linked breach, and AI-assisted attacks on more than 50 Chinese payment firms** dominated the holiday breach/campaign sweep.
- **Mistral disclosed a November Vibe sandbox intrusion**, while the **University of Arizona** restricted Microsoft 365, learning, and other systems after a December 24 incident.
- Defensive releases included **Pathbreak's AWS IAM scanner** and **Google DeepMind's Gemini cryptanalysis safeguards**. CISA's KEV catalog remained at version 2026.12.23 with 1,867 entries.

## Vulnerabilities and patches

### **Apache ActiveMQ: critical unauthenticated RCE through reachable WebSocket connectors**
**Event:** Apache advisory 2026-12-26 12:19 (ASF mailing-list timestamp); THN coverage 2026-12-27 23:16 EST (metadata 2026-12-28 04:16 UTC).  
**Severity:** Critical (Apache); CVSS: Not specified by source.

CVE-2026-149118 affects ActiveMQ 5.14.0–5.19.12 and 6.0.0–6.4.0. A crafted HTTP upgrade request can make a broker invoke unintended transport factories and load attacker-controlled configuration before authentication, potentially executing code with the broker process's privileges. Fixed releases are 5.19.13 and 6.4.1; WebSocket transport is disabled in the standard configuration, but older configuration files can leave a connector enabled. THN found no public exploitation reports or KEV entry at publication.

**Why it matters:** This is a pre-authentication path into a message broker, with potential access to internal data and lateral movement. The effective connector configuration matters more than the version number alone.

**Action:** Upgrade to 5.19.13 or 6.4.1; disable or restrict unneeded WS/WSS connectors and review retained configuration files.

**Source:** [Apache ASF advisory — CVE-2026-149118](https://lists.apache.org/thread/6lfpmrkq32xy9k93md6k12jyjo7fnltq), 2026-12-26 12:19. [The Hacker News — Critical Apache ActiveMQ Flaw Allows Unauthenticated RCE](https://thehackernews.com/2026/12/critical-apache-activemq-flaw-allows.html), 2026-12-27 23:16 EST (metadata 2026-12-28 04:16 UTC).

### **Halo2Shell: public unauthenticated exploit chain; hosted HaloPSA restored, self-hosted risk remains**
**Event:** Exploit published 2026-12-27 about 20:35 UTC; Halo identified the issue at 21:39 UTC and took hosted instances offline at 22:37 UTC. Halo's status log says all hosted instances were patched and back online by 2026-12-28 06:25 UTC; self-hosted fix files were also uploaded.  
**Severity:** 9.8 Critical per the researcher/Huntress against HaloPSA 2.250.112; no CVE assigned.

The Halo2Shell chain starts with an unauthenticated request to `/api/tickets`, uses SQL access to create an administrator API application, then stages files and abuses `wkhtmltoimage` to execute commands and reach SYSTEM on Windows. A second endpoint, `/api/kbarticle/vote`, was also identified. Huntress had not observed exploitation in its partner environments at publication, but said self-hosted deployments should be treated as potentially vulnerable until affected versions are confirmed.

**Why it matters:** PSA platforms hold client credentials, billing data, and RMM integrations, so one compromised server can become a path into downstream customer environments.

**Action:** Self-hosted operators should take HaloPSA offline until a fixed version is installed, apply Halo's WAF rules for `POST /api/tickets` and `POST /api/kbarticle/vote`, preserve IIS/application/database/endpoint logs, check for unfamiliar `HALOPSA-OP-*` API applications, password resets, files, and processes, and rotate exposed credentials. Hosted customers should monitor the vendor status page.

**Source:** [Huntress — Public Halo2Shell exploit gives unauthenticated attackers SYSTEM access](https://www.huntress.com/blog/halo2shell-halopsa), 2026-12-28. [Halo Service Solutions incident log](https://status.haloservicesolutions.com/pages/incident/63ef45da7ee94905308a1a4a/6b318584f2a4d403d2308306), updates 2026-12-27 21:39 UTC through 2026-12-28 10:20 UTC. [The Hacker News — Halo takes hosted PSA platform offline](https://thehackernews.com/2026/12/halo-takes-its-entire-hosted-psa.html), 2026-12-27 22:49 EST (metadata 2026-12-28 03:49 UTC).

### **Cacti: unauthenticated administrator-account creation on some nginx/PHP-FPM setups**
**Event:** Cacti GitHub advisory 2026-12-27; THN coverage 2026-12-28 00:46 EST (metadata 2026-12-28 05:46 UTC).  
**Severity:** CVSS 9.8 Critical (8.1 if the nginx condition is counted as high attack complexity); no CVE and no patched release.

GHSA-qpc4-4j9q-wc9g affects Cacti 1.2.0 through 1.2.31. When nginx forwards requests to PHP-FPM without checking that the requested PHP file exists, a request such as `/cacti/user_admin.php/logout.php/` can bypass the login check and create a permanent administrator account. The advisory also describes reading a monitored device's SNMP community string without creating an account. A proof of concept is public; THN found no confirmed attacks and explicitly distinguished this issue from the earlier November Cacti flaw.

**Why it matters:** The flaw can produce full administrative control of a monitoring system and expose SNMP credentials, but only in vulnerable web-server configurations.

**Action:** Restrict access to the Cacti web interface, add the advisory's nginx file-existence check (`if (!-f $document_root$fastcgi_script_name) { return 404; }`) or test `cgi.fix_pathinfo=0`, audit user accounts and SNMP strings, and watch for a fixed release.

**Source:** [Cacti GitHub Security Advisory GHSA-qpc4-4j9q-wc9g](https://github.com/Cacti/cacti/security/advisories/GHSA-qpc4-4j9q-wc9g), 2026-12-27. [The Hacker News — Critical Cacti Flaw Lets Attackers Create Admin Accounts](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html), 2026-12-28 00:46 EST (metadata 2026-12-28 05:46 UTC).

### **Vim CVE-2026-160591: crafted file can execute commands when opened in terminal Vim**
**Event:** Vim advisory and oss-security announcement 2026-12-27 23:52:31 +0100 (17:52:31 EST); THN coverage 2026-12-27 22:04 EST (metadata 2026-12-28 03:04 UTC).  
**Severity:** High (Vim); CVSS 8.5 High per THN. NVD had not provided a base score at fetch time.

CVE-2026-160591 affects Vim versions before 9.2.1608 on Unix-like systems running terminal Vim. A modeline can set terminal key codes even with `modelinestrict` enabled, allowing a crafted file to turn terminal responses into key presses and execute commands when the file is opened. The graphical Vim version is not affected. Patch 9.2.1608 fixes this issue; the batch through 9.2.1611 includes five additional medium-severity fixes. No public attacks were reported at publication.

**Why it matters:** Opening an untrusted text file can run commands with the victim's privileges. Disabling modelines alone is not a complete defense because the same gap exists in Vim's sandbox and tags-file handling.

**Action:** Update to 9.2.1608 or later (9.2.1611 or later for the full batch), check distribution advisories, and avoid opening untrusted files or tags files in terminal Vim until patched.

**Source:** [Vim GitHub Security Advisory GHSA-f7c2-f595-5frh](https://github.com/vim/vim/security/advisories/GHSA-f7c2-f595-5frh), 2026-12-27. [oss-security announcement](https://openwall.com/lists/oss-security/2026/12/27/2), 2026-12-27 23:52:31 +0100. [The Hacker News — Vim flaw can run commands when users open a text file](https://thehackernews.com/2026/12/vim-flaw-can-run-commands-when-users.html), 2026-12-27 22:04 EST (metadata 2026-12-28 03:04 UTC). [NVD — CVE-2026-160591](https://nvd.nist.gov/vuln/detail/CVE-2026-160591), published 2026-12-27; NVD base score N/A at fetch time.

## Attacks and campaigns

### **Blackboard: global LMS outage after unauthorized access through an SSO configuration issue**
**Event:** Incident began 2026-12-26 04:47 EST; restoration began the evening of 2026-12-27. SecurityWeek published 2026-12-28 04:04 ET.  
**Severity:** Not specified by source.

Blackboard took its learning management system offline worldwide after hackers accessed the environments of a limited number of customers through a single sign-on configuration issue. Nearly 1,000 institutions in more than 70 countries use the platform. The outage lasted about 35 hours; Blackboard expected most customers to be restored within 24–36 hours, with some requiring configuration changes. The company did not identify the actor, the data involved, or the full number affected. KU Leuven separately said its data was not involved.

**Why it matters:** A global education-platform outage can disrupt teaching and exams across regions, while the SSO issue creates potential customer-data exposure beyond the directly affected institutions.

**Action:** Affected institutions should follow Blackboard's configuration guidance and preserve relevant logs; customers should watch for phishing messages impersonating Blackboard or their institutions.

**Source:** [Blackboard status — Blackboard LMS Service Interruption, Global](https://status.blackboard.com/incidents/c35ypdd8l8zq), incident start 2026-12-26 04:47 EST and subsequent updates. [SecurityWeek — Blackboard Breach Triggers Global Learning Platform Outage](https://www.securityweek.com/blackboard-breach-triggers-global-learning-platform-outage/), 2026-12-28 04:04 ET. [The Next Web — Blackboard confirms unauthorized access](https://thenextweb.com/news/blackboard-outage-security-incident-universities-exams), 2026-12-26 17:45 GMT, updated 2026-12-27 20:00 GMT. [KU Leuven status](https://status.kuleuven.io/posts/01marspn0kj5hpyp4rvk5pf5zs), posted 2026-12-26 10:07, updated 2026-12-28 12:00.

### **Samsung Electronics: vendor-stolen certificate led to cloud access and employee-data exposure**
**Event:** First public breach disclosure found in this pass: lawmaker announcement 2026-12-28. The underlying intrusion was 2026-12-06–08; Samsung says it became aware on December 9, notified the Personal Information Protection Commission on December 11, and the regulator launched a formal investigation on December 23.  
**Severity:** Not specified by source.

A South Korean lawmaker said hackers stole a security certificate from an external vendor linked to Samsung's Device Solutions division and used it to access a Samsung-owned Microsoft cloud system. The exposed records include more than 1,600 telephone numbers and 145 employee names; Mint breaks the records down as 975 mobile numbers (145 with names), 830 mobile numbers without names, 642 company telephone numbers, and seven additional names plus one account ID. Samsung said it found no evidence that semiconductor technology or confidential technical information was breached. The Personal Information Protection Commission is investigating.

**Why it matters:** A compromised supplier certificate bypassed safeguards at a major conglomerate and exposed employee contact data that can support targeted phishing. The public announcement is new in-window even though the intrusion and regulatory timeline began earlier.

**Action:** Samsung replaced the compromised certificate, blocked external logins to the affected system, introduced real-time account monitoring, and notified affected individuals to watch for follow-up scams. The PIPC and Korea Internet & Security Agency investigations remain ongoing.

**Source:** [Reuters — Hackers breached Samsung Electronics' systems by infiltrating vendor, MP says](https://www.reuters.com/legal/government/hackers-breached-samsung-electronics-systems-by-infiltrating-vendor-mp-says-2026-12-28/), 2026-12-28. [Mint — Samsung data breach: vendor certificate used to access employee records](https://www.livemint.com/technology/tech-news/samsung-data-breach-how-hackers-used-a-vendor-to-steal-1-600-employee-phone-numbers-and-145-names-11798431272871.html), published 2026-12-28 09:51 IST.

### **China: AI-assisted attacks hit more than 50 third-party payment firms**
**Event:** Caixin reported the attacks on 2026-12-26; Reuters published 2026-12-27 05:33 (page timestamp). The latest wave occurred on the night of 2026-12-24.  
**Severity:** Not specified by source.

Hackers using AI breached settlement accounts at more than 50 third-party payment firms in China, altered code in internal management systems, and sent transfer orders to banks. One company lost several million yuan (hundreds of thousands of dollars). Caixin described it as the first such mainland case since a global rise in AI-assisted attacks on financial systems began in late September. Most affected links used business-management software from providers including Kingdee and Yonyou; financial regulators reportedly warned institutions on Friday to strengthen defenses.

**Why it matters:** Compromised ERP and bank-connection systems can turn a business account into an unauthorized transfer channel, and AI tooling reduces the time and cost of running the attack at scale.

**Action:** Regulators urged stronger defenses; the report did not provide company-specific remediation. Organizations should review internal management-system and bank-connection controls and transaction monitoring.

**Source:** [Reuters — AI-powered hack hits over 50 Chinese payment firms, Caixin reports](https://www.reuters.com/legal/government/ai-powered-hack-hits-over-50-chinese-payment-firms-caixin-reports-2026-12-27/), 2026-12-27 05:33. [TechCrunch — Asia-Pacific ends 2026 on high cyber alert](https://techcrunch.com/2026/12/27/asia-pacific-ends-2026-on-high-cyber-alert/), 2026-12-27.

### **University of Arizona: campus systems restricted after December 24 cybersecurity incident**
**Event:** Incident occurred 2026-12-24; university public updates 2026-12-26 12:00 and 2026-12-27 19:40. AZFamily and KVOA covered the announcement on 2026-12-26.  
**Severity:** Not specified by source.

The University of Arizona temporarily removed access to systems requiring a NetID and password after a cybersecurity incident. Affected services included Microsoft 365 (Outlook, Teams, SharePoint, OneNote), UAccess, EDGE Learning, Brightspace/D2L, Zoom, Box, and UAWiFi. Winter-session classes were briefly delayed. The December 27 update said a Critical Incident Response Team was assessing potential impact across online education, facilities, residence halls, events, health services, research, dining, enrollment, finance, and HR; no definitive cause, data-compromise finding, or restoration timeline was given.

**Why it matters:** The incident disrupted core identity and collaboration services across a large university, and unexpected Duo prompts or suspicious email create a phishing risk during restoration.

**Action:** Report suspicious email activity or unexpected Duo two-factor prompts to `security@arizona.edu`; use strong passwords and MFA, enable automatic updates, and follow university incident updates.

**Source:** [University of Arizona — Cybersecurity Incident Updates](https://it.arizona.edu/incident), updates 2026-12-26 12:00 and 2026-12-27 19:40. [AZFamily — University of Arizona restricts system access](https://www.azfamily.com/2026/12/26/university-arizona-restricts-system-access-after-cybersecurity-incident/), 2026-12-26. [KVOA — University of Arizona cuts system access](https://www.kvoa.com/news/top-stories/university-of-arizona-cuts-system-access-after-cyber-incident/article_8a33a7cd-ae7c-4ce8-bdf2-f438931716c0.html), 2026-12-26.

### **Mistral AI: November intrusion affected Vibe sandboxes; customer code and secrets exposure unresolved**
**Event:** Public disclosure 2026-12-27; Le Figaro/AFP published 19:26. Affected customers were notified on 2026-12-24; the affected sandboxes were created on 2026-11-03 and 2026-11-04. THN coverage 2026-12-27 23:34 EST (metadata 2026-12-28 04:34 UTC).  
**Severity:** Not specified by source.

Mistral said an unidentified third party accessed a limited number of Vibe sandboxes created on November 3–4 and active during the attack. Depending on the task, a sandbox could have contained customer source code from GitHub repositories, uploaded files, and Vibe session content/history. Mistral said it contained the access within hours, revoked stolen system credentials, decommissioned affected sandboxes, and notified affected customers. It said an independent investigation was conducted with relevant authorities, but did not confirm precisely what data was present or copied, how many customers were affected, or whether any token was used.

**Why it matters:** Vibe sandboxes can hold GitHub tokens that allow repository reads and commits. Reading an already-cloned repository inside a sandbox need not create a new GitHub log event, so a clean GitHub history cannot rule out exposure.

**Action:** Map tasks that ran in sandboxes created on November 3–4, replace credentials and secrets at their issuing services, review Mistral GitHub App grants and available audit logs, and preserve remaining log history.

**Source:** [Le Figaro/AFP — Mistral security incident in November](https://www.lefigaro.fr/secteur/high-tech/ia-incident-de-securite-en-novembre-chez-mistral-qui-a-depuis-renforce-sa-plateforme-20261227), published 2026-12-27 19:26. [Reuters — France's Mistral says security incident hit sandboxes](https://www.reuters.com/legal/government/frances-mistral-says-security-incident-hit-sandboxes-2026-12-27/), 2026-12-27. [The Hacker News — Intruder breached Mistral AI's Vibe sandboxes](https://thehackernews.com/2026/12/intruder-breached-mistral-ais-vibe.html), 2026-12-27 23:34 EST (metadata 2026-12-28 04:34 UTC).

### **Vodafone UK: fewer than 25,000 customers potentially had bank and partial card details exposed**
**Event:** Unauthorized access discovered 2026-12-22; public confirmation 2026-12-27. BleepingComputer published 2026-12-27 11:40 ET; Reuters covered the statement on 2026-12-27.  
**Severity:** Not specified by source.

Vodafone confirmed that an unauthorized third party accessed limited information about some customers. Fewer than 25,000 customers were affected. Potentially exposed data includes email addresses and contact details, bank account numbers and sort codes, partial payment card details, and account information including recent device purchases. Vodafone said PINs, online banking logins, and passwords were not included, and that communication services were unaffected. It notified affected customers directly and reported the incident to UK authorities and regulators.

**Why it matters:** Bank details and partial card information can enable targeted fraud even without passwords, making customer notification and anti-phishing guidance important.

**Action:** Affected customers should follow Vodafone's fraud-prevention guidance and monitor their accounts; Vodafone said it detected no further suspicious activity after the incident.

**Source:** [BleepingComputer — Vodafone data breach exposes banking details of some UK customers](https://www.bleepingcomputer.com/news/security/vodafone-data-breach-exposes-banking-details-of-some-uk-customers/), 2026-12-27 11:40 ET. [Reuters — Vodafone says it was hit by cyberattack before Christmas](https://www.reuters.com/business/media-telecom/vodafone-hit-by-cyberattack-before-christmas-times-reports-2026-12-27/), 2026-12-27. [ISPreview — Vodafone UK confirms data breach](https://www.ispreview.co.uk/index.php/2026/12/vodafone-uk-confirms-data-breach-of-some-customer-details.html), 2026-12-27 12:19 pm, updated 4:15 pm.

### **Rogers: customer contact and account data potentially accessed in internal-system intrusion**
**Event:** Incident detected 2026-12-20; public customer notification/report 2026-12-26. Reuters published 2026-12-26 18:09; Global News posted 2026-12-26 09:44 and updated 17:57.  
**Severity:** Not specified by source.

Rogers said a third party gained unauthorized access to an internal system used by employees serving internet and television customers in Ontario, New Brunswick, and Newfoundland and Labrador. Potentially accessed information includes names, addresses, email addresses, phone numbers, and Rogers account numbers. The company said financial information, credit card numbers, dates of birth, and passwords were not exposed. It secured the platform, engaged law enforcement, and is notifying potentially impacted customers; the number affected and whether data was stolen were not disclosed.

**Why it matters:** Contact and account data can support targeted phishing and identity fraud even when financial data and passwords remain untouched. SecurityWeek described it as Rogers' second data breach of 2026.

**Action:** Rogers advises customers to be vigilant for phishing and impersonation attempts, use strong unique passwords, and update security questions; customers should not click suspicious links or provide sensitive information in response to unsolicited offers.

**Source:** [Reuters — Canada's Rogers says cyber incident hit some internet, TV customers](https://www.reuters.com/legal/litigation/canadas-rogers-says-cyber-incident-hit-some-internet-tv-customers-data-accessed-2026-12-26/), 2026-12-26 18:09. [Global News — Rogers says customer data may have been accessed](https://globalnews.ca/news/12207217/rogers-cyberattack-customer-data/), posted 2026-12-26 09:44, updated 17:57. [BleepingComputer — Rogers warns of data breach](https://www.bleepingcomputer.com/news/security/rogers-warns-of-data-breach-impacting-internet-and-tv-customers/), 2026-12-27 10:37 ET.

### **Maybank Singapore: unauthorized transfers total S$227,000; web banking restricted**
**Event:** Unusual activity detected 2026-12-24; web banking access restricted since 2026-12-25; public notice/update 2026-12-27. Straits Times/Yahoo updated 2026-12-27 15:13 UTC; Reuters covered the incident on 2026-12-28.  
**Severity:** Not specified by source.

Maybank Singapore said approximately 1,160 customers were affected by unauthorized activities, of whom 138 experienced unauthorized fund transfers totaling S$227,000 (about US$174,804). The bank temporarily suspended Maybank2u SG web banking access while mobile banking, cards, ATMs, and self-service terminals remained available. It adjusted transfer limits, contacted affected customers, and said it would reimburse unauthorized transfers. Investigations are underway with the Monetary Authority of Singapore, the Cyber Security Agency of Singapore, and police; the cause and people behind the incident remained unclear.

**Why it matters:** The incident shows how unauthorized account activity can become direct financial loss, and the temporary restrictions and scam warnings are central to safe restoration.

**Action:** Customers should monitor transactions and never disclose banking passwords, PINs, or one-time passwords, including to people claiming to represent Maybank. The bank says affected customers have been contacted and will be reimbursed for unauthorized transfers.

**Source:** [Maybank Singapore — Update on Temporary Banking Service Disruption and Restrictions](https://www.maybank2u.com.sg/en/personal/about_us/important-notices/2026/update-temporary-unavailability-maybank2u-online-banking.page), notice describes restrictions from 2026-12-25 and the 2026-12-27 update. [Straits Times/Yahoo — Maybank Singapore hit by cyberattack](https://sg.news.yahoo.com/maybank-singapore-hit-cyberattack-unauthorised-151300010.html), updated 2026-12-27 15:13 UTC. [Reuters — Malaysia's Maybank restricts web banking in Singapore](https://www.reuters.com/world/asia-pacific/malaysias-maybank-restricts-web-banking-singapore-after-cyberattack-2026-12-28/), 2026-12-28.

### **Belgium's French-speaking regional government: “major cybersecurity incident” disrupts services**
**Event:** Minister-President Elisabeth Degryse statement on the evening of 2026-12-27; Reuters syndicated copy published 2026-12-28 02:35.  
**Severity:** Not specified by source.

Belgium's French-speaking regional government, which runs schools and state-owned culture and sports infrastructure and services, was hit by a “major cybersecurity incident.” Some services were unavailable or difficult to reach. An investigation is underway and security measures were increased, but the statement did not identify the actor, affected data, or specific services.

**Why it matters:** The incident disrupted public services during the holiday period, and the limited public detail makes the scope difficult to assess.

**Action:** Follow official regional-government updates; no specific remediation was stated in the source.

**Source:** [Reuters — Belgium's French speaking region's government hit by major cybersecurity incident](https://www.reuters.com/legal/government/belgiums-french-speaking-regions-government-hit-by-major-cybersecurity-incident-2026-12-28/), 2026-12-28. [WTVB syndicated Reuters copy](https://wtvbam.com/2026/12/28/belgiums-french-speaking-regions-government-hit-by-major-cybersecurity-incident/), 2026-12-28 02:35.

### **Axis Bank: cybersecurity incident disclosed with no reported operational impact**
**Event:** Exchange filing 2026-12-27; Reuters page showed "Published 15 hours ago" at the 2026-12-28 07:20 EST fetch, placing the report in-window.  
**Severity:** Not specified by source.

Axis Bank said it detected a cybersecurity incident and initiated precautionary and remedial measures. The exchange filing said the incident had no impact on operations or business continuity. The bank did not provide details on the vector, affected data, or actor in the fetched report.

**Why it matters:** This is a minor verified disclosure, but the limited detail means the actual scope cannot be assessed from the public statement.

**Action:** Not specified by source.

**Source:** [Reuters — Axis Bank says it detected cybersecurity incident but no impact on operations](https://www.reuters.com/world/india/axis-bank-says-it-detected-cybersecurity-incident-no-impact-operations-2026-12-27/), exchange filing 2026-12-27; Reuters page showed "Published 15 hours ago" at the 2026-12-28 07:20 EST fetch.

### **Update on previously reported: Coinbase deposit-processing exploit and withdrawal reports**
**Event:** Update on ledger entry `coinbase-corporate-cash-bug` (original disclosure 2026-12-25, pre-window). New reporting material appeared on 2026-12-26; BleepingComputer published 10:32 ET and Reuters published 23:05.  
**Severity:** Not specified by source.

Coinbase confirmed that attackers exploited a deposit-processing bug to take “a small amount” of corporate cash, while saying there was no access to Coinbase systems or accounts and no impact to customer funds or corporate operations. The bug was patched, and the company said it was pursuing those responsible and working to recover funds. Blockchain researchers reported approximately $80 million in withdrawals, with Lookonchain later estimating more than $86 million across 40 potentially related wallets; Coinbase did not confirm that those withdrawals were linked to the exploit or disclose the actual loss. A later report said about $604,095 in USDC was transferred to six Bybit deposit addresses, with Bybit coordinating a freeze.

**Why it matters:** This is a material update to the previously footnoted Coinbase event, not a new incident. The discrepancy between on-chain withdrawal estimates and Coinbase's “small amount” statement remains unresolved.

**Action:** Coinbase said it patched the bug and is pursuing recovery; no customer action was stated. Users should rely on official Coinbase updates rather than treating withdrawal estimates as confirmed loss figures.

**Source:** [BleepingComputer — Coinbase confirms Christmas Day exploit after $80 million in crypto withdrawals](https://www.bleepingcomputer.com/news/security/coinbase-confirms-christmas-day-exploit-after-80-million-in-crypto-withdrawals/), 2026-12-26 10:32 ET. [Reuters — Coinbase says hackers exploited bug to steal corporate cash](https://www.reuters.com/legal/government/coinbase-says-hackers-exploited-bug-steal-corporate-cash-2026-12-26/), 2026-12-26 23:05. [Cointelegraph — Coinbase confirms exploit on Christmas](https://cointelegraph.com/news/coinbase-christmas-day-exploit-user-funds-safe), 2026-12-25.

### **New ransomware.live postings — operator claims, unverified**
**Event:** New leak-site postings discovered 2026-12-27 21:11–21:12 UTC and 2026-12-28 01:31–11:49 UTC. These are criminal-group claims, not independently confirmed breaches. **Severity: Not specified by source.**

- **Geisinger — N0n:** victim named at 2026-12-28 01:31 UTC after an anonymous “Company #416” claim on December 21; the group claims patient-portal records and SSO identities. [Source](https://www.ransomware.live/id/R2Vpc2luZ2VyQE4wbg), discovered 2026-12-28 01:31 UTC.
- **GC Biopharma — Incransom:** claimed at 2026-12-28 02:06 UTC; the group claims 1.72 TB comprising 2,391,157 files and 8,252 folders of research and quality documents. [Source](https://www.ransomware.live/id/R0MgQmlvcGhhcm1hQGluY3JhbnNvbQ), discovered 2026-12-28 02:06 UTC.
- **Mercer County Sheriff's Office — Wasp:** claimed at 2026-12-27 21:12 UTC with an estimated attack date of December 24; Wasp is flagged as an emerging group requiring caution. [Source](https://www.ransomware.live/id/TWVyY2VyIENvdW50eSBTaGVyaWZmJ3MgT2ZmaWNlQFdhc3A), discovered 2026-12-27 21:12 UTC.
- **Craig Hospital — Wasp:** claimed at 2026-12-27 21:11 UTC with an estimated attack date of December 25. [Source](https://www.ransomware.live/id/Q3JhaWcgSG9zcGl0YWxAV2FzcA), discovered 2026-12-27 21:11 UTC.
- **Spectrum Insurance Group — Wasp:** claimed at 2026-12-27 21:11 UTC with an estimated attack date of December 25. [Source](https://www.ransomware.live/id/U3BlY3RydW0gSW5zdXJhbmNlIEdyb3VwQFdhc3A), discovered 2026-12-27 21:11 UTC.
- **Burns & Bynum — Osiris:** claimed at 2026-12-28 11:43 UTC; the group claims 80.08 GB of data. [Source](https://www.ransomware.live/id/QnVybnMgJiBCeW51bUBvc2lyaXM), discovered 2026-12-28 11:43 UTC.
- **QS Informatica — Payload:** claimed at 2026-12-28 11:49 UTC; the group claims 54 GB of data. [Source](https://www.ransomware.live/id/UVMgSW5mb3JtYXRpY2FAcGF5bG9hZA), discovered 2026-12-28 11:49 UTC.

**Why it matters:** The claims span healthcare, government, financial services, professional services, and technology, and include a newly emerging group. They should be treated as leads for verification and evidence preservation, not as confirmed compromises.

**Action:** Not specified by source. Ransomware.live explicitly says its listings reflect unverified criminal-group claims.

## Defensive tools and advisories

### **Pathbreak releases free open-source AWS IAM privilege-escalation scanner**
**Event:** Help Net Security published 2026-12-28 06:30:17 UTC (01:30 EST).  
**Severity:** Not specified by source (defensive tool).

`pathbreak-audit` is a free, read-only CLI that finds AWS IAM roles and users with abusable permissions and “toxic combinations,” ranks findings worst first, and supplies a least-privilege fix for each. On its bundled demo account it scanned seven principals, flagged four, and reported six direct findings and three toxic combinations. Its default run flags 81 of 91 paths in its benchmark catalogue, leaving 10 known gaps. It does not resolve service control policies, permission boundaries, policy conditions, or resource scope, and it does not monitor drift or cross-account trust.

**Why it matters:** The tool can prioritize IAM privilege-escalation candidates for defenders, but a finding means a permission could be abused in isolation—not that it is guaranteed to reach administrator access in the account.

**Action:** Install with `pip install -U pathbreak-audit` (or `pip install pathbreak-audit`), run with read-only IAM/STS permissions such as `SecurityAudit`, and validate findings against SCPs, permission boundaries, and resource scope.

**Source:** [Help Net Security — Free open-source scanner finds AWS roles that can make themselves admin](https://www.helpnetsecurity.com/2026/12/28/pathbreak-audit-aws-privilege-escalation/), 2026-12-28 06:30:17 UTC (01:30 EST). [Pathbreak GitHub — pathbreak-audit](https://github.com/pathbreak-io/pathbreak-audit), repository fetched 2026-12-28.

### **Google DeepMind rolls out Gemini safeguards against cryptanalysis misuse**
**Event:** Google DeepMind announcement 2026-12-27 14:50:31 UTC (09:50 EST); TechCrunch published 2026-12-27 11:32 AM PST (14:32 EST).  
**Severity:** Not specified by source.

Google DeepMind began rolling out safeguards on its latest Gemini models, presently Carbon and Neon, to prevent their use in breaking widely used cryptographic schemes, weakening hardness assumptions, or reducing computational-complexity gaps that affect cryptography. It also updated its Generative AI Prohibited Use Policy to make explicit that using models to reduce the security of widely used cryptography is prohibited. Google said defenders can still port code to post-quantum cryptography and use cryptographic libraries, and that the guardrails should affect a limited number of specific requests while false positives are refined.

**Why it matters:** The policy addresses dual-use AI cryptanalysis risk while attempting to preserve defensive security and post-quantum migration work.

**Action:** Follow Google's model and policy updates; the announcement says defensive security reviews, stronger cryptographic libraries, and post-quantum migration remain permitted.

**Source:** [Google DeepMind — Dedicated cryptanalysis safeguards for Gemini](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/), 2026-12-27 14:50:31 UTC (09:50 EST). [TechCrunch — Google says it's adding guardrails to prevent Gemini from weakening cryptography](https://techcrunch.com/2026/12/27/google-says-its-adding-guardrails-to-prevent-gemini-from-weakening-cryptography/), 2026-12-27 11:32 AM PST. [Reuters — Google rolls out Gemini safeguards](https://www.reuters.com/legal/litigation/google-rolls-out-gemini-safeguards-curb-cryptography-risks-2026-12-27/), 2026-12-27.

### **CISA KEV and advisory check**
The [CISA KEV JSON](https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json) reported `catalogVersion: 2026.12.23`, `dateReleased: 2026-12-23T17:48:01.4745Z`, and `count: 1867` at fetch time. The [CISA advisories index](https://www.cisa.gov/news-events/cybersecurity-advisories) showed the latest alert on 2026-12-23. No new in-window KEV additions or CISA advisories were verified.

## Just missed the window
- **Orlando Health ARTEX attack — initial public acknowledgement was pre-window.** The Orlando Sentinel published the initial acknowledgement on 2026-12-24 at 21:21 EST and updated it on 2026-12-25 at 16:28 EST, both before the window opened. BleepingComputer's 2026-12-26 11:49 ET report and ClickOrlando's 2026-12-26 16:54 report re-covered the ARTEX attribution and containment, but do not make the original disclosure new. **Severity: Not specified by source.** Sources: [Orlando Sentinel](https://www.orlandosentinel.com/2026/12/24/orlando-health-acknowledges-ai-enabled-cyberattack-on-health-system/), 2026-12-24 21:21 EST, updated 2026-12-25 16:28 EST; [BleepingComputer](https://www.bleepingcomputer.com/news/security/orlando-health-confirms-ai-powered-artex-cyberattack/), 2026-12-26 11:49 ET; [ClickOrlando](https://www.clickorlando.com/news/local/2026/12/26/orlando-health-says-cyberattack-contained/), 2026-12-26 16:54.

## Coverage notes
- **Verified count:** 23 new in-window events (16 news events plus 7 ransomware.live operator-claim postings), plus 1 material update on a previously reported event and 1 just-missed footnote. The CISA negative check is recorded separately and is not counted as a news event.
- **Ledger dedupe:** 8 candidates were suppressed as already reported, including repeat missed-footnote events for the original Coinbase corporate-cash bug and the Censys WordPress university-firewall campaign. Suppressed items were PaperCut NG/MF, the original Coinbase bug, Korea Customs, NHG Health, Supré/QuickFetch, Censys WordPress, wolfSSL, and the iOS AirDrop chain.
- **Window exclusions (separate from ledger dedupe):** Nexi (initial disclosure December 21; Reuters December 25 16:34), INTERPOL HAECHI VII (official announcement December 21), Springer Nature (incident began December 24), Adminer, Lazarus BLINDINGCAN, Adoptium/Temurin, Google Anacron, Electrolux's original skimmer disclosure, Japan Mynaportal/Japan Post Bank (exact disclosure times not established), and the December 23 aerospace/defense campaign. Pre-window originals were not promoted merely because they were re-covered in-window.
- **Retrieval limitations:** The direct Caixin URL returned 404; Reuters and TechCrunch were fetched and used instead. Reddit's anonymous Atom and JSON subreddit endpoints returned HTTP 404, so no Reddit items were verified. HN Algolia was checked for community leads, but no HN-only item was promoted without primary verification. Belgium's incident has Reuters and a syndicated Reuters copy fetched; no independent non-Reuters corroboration was found within the budget. The ransomware.live review was a selected-page sweep, not a complete leak-site census, and all listed claims remain unverified.
- **Indexes checked:** BleepingComputer, The Hacker News, SecurityWeek, Help Net Security, The Record, CyberScoop, Dark Reading, Techmeme, CISA advisories/KEV, Ransomware.live, Reuters, and HN Algolia. Pre-window disclosures and in-window re-covers were excluded under the event-date rule.
