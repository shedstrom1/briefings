# AI News Briefing — December 19, 2026 catch-up (07:00–17:00 EST)

Window: **2026-12-19 07:00–17:00 EST** (catch-up; the 07:00 edition was already delivered). Event date, not article freshness, governs.

## TL;DR

- **Fake security fixes are circulating through trusted brands:** BleepingComputer reports that fake GitHub CodeQL and Microsoft Security Copilot findings were used to push malicious PowerShell “fixes”; Microsoft says its systems were not compromised. [BleepingComputer](https://www.bleepingcomputer.com/news/security/github-and-microsoft-push-fake-fixes-for-powershell-malware/)
- **A new MITNC-1.0 license targets Anthropic:** The Shop’s repository was created at 08:24 EST and grants MIT-style rights to everyone except Anthropic, PBC, affiliates, and related actors. AI Weekly independently covers the license. [GitHub](https://github.com/the-shop/mitnc) · [AI Weekly](https://aiweekly.co/alerts/the-shop-ships-mitnc-license-barring-anthropic-from-mit-rights)
- **OpenAI/Skydive has a new security warning:** Axios reports that the persistent computer-use agent can publish local changes without explicit review; this is a material update to the previously reported Skydive thread. [Axios](https://www.axios.com/2026/12/19/openai-skydive-security-nightmare)
- **Agent tooling advanced on several fronts:** Pydantic AI v2.83.0 added 12 search/scrape connectors and Ag-UI; AP2’s Rust implementation added explicit payment mandates; EnvGuard published new 3B GRPO verifier-failure results. [Pydantic AI release](https://github.com/pydantic/pydantic-ai/releases/tag/v2.83.0) · [AP2 walkthrough](https://emillindfors.github.io/a2a-rs/news/ap2-v0-2/) · [EnvGuard report](https://github.com/mmalinovski/envguard/blob/main/docs/GRPO_EXPERIMENT_REPORT.md)

## Models and local inference

**Xylolabs publishes a Phi-3 mini QC package for Qualcomm Hexagon NPU**  
 no independent replication of the package was found.
Source: Hugging Face API, created 2026-12-19 15:11 EST — https://huggingface.co/api/models/Xylolabs/Phi-3-mini-4k-instruct-QC  
Source: model card — https://huggingface.co/Xylolabs/Phi-3-mini-4k-instruct-QC

**EnvGuard adds 3B GRPO results showing an unaudited verifier can leave reward at 100%**  
**Event:** December 19, 2026; new results committed at 11:54 EST, with the report surfaced on Hacker News at 11:24 EST. The self-published report says a Qwen 2.5 3B GRPO run reached 100% proxy reward while its evaluator remained unaudited; the earlier 1.5B experiment showed the same failure mode. It includes raw JSONL logs and reproduction scripts and says the runs were stopped rather than trusted. **Why it matters:** verifier integrity is central to agent RL and reward hacking; this is relevant to small-model local training and evaluation, not a new inference runtime or a hardware-benchmark claim. The results are self-reported and not independently replicated.  
Source: EnvGuard GRPO experiment report — https://github.com/mmalinovski/envguard/blob/main/docs/GRPO_EXPERIMENT_REPORT.md  
Source: report commit, December 19, 2026 11:54 EST — https://github.com/mmalinovski/envguard/commit/431ec32bbde9f32542794c7bae7893406d0a6997  
Source: Hacker News item 50966711, December 19, 2026 11:24 EST — https://news.ycombinator.com/item?id=50966711

## Agent tools

**Pydantic AI v2.83.0 adds search/scrape connectors and Ag-UI support**  
**Event:** December 19, 2026, 08:25 EST (GitHub release timestamp 13:25:09Z). The release adds 12 search/scrape connectors—including Websearch, Webcrawler, Brave, Exa, Tavily, Firecrawl, DuckDuckGo, Serper, ScraperAPI, and ZenRows—plus Ag-UI integrations and CLI/background-agent improvements, with 100+ fixes and improvements listed. PyPI requires Python 3.11 or newer. **Why it matters:** it reduces tool-integration glue for agent projects, although the large changelog warrants checking for breaking changes before upgrading.  
Source: GitHub release v2.83.0, December 19, 2026 08:25 EST — https://github.com/pydantic/pydantic-ai/releases/tag/v2.83.0  
Source: PyPI release record — https://pypi.org/pypi/pydantic-ai/2.83.0/json  
Source: NewReleases.io independent release listing, December 19, 2026 — https://newreleases.io/project/pypi/pydantic-ai/release/2.83.0

**AP2 v0.6.0 brings Agent Payments Protocol v0.2 to Rust**  
**Event:** December 19, 2026, 09:33 EST (GitHub release `a2a-ap2-v0.6.0`; crates.io also lists publication on December 19). The release adds payment mandates, scoped spending limits, separate mandate records, escrow/release/cancel flows, and a cancel/refund path, making agent spending authority explicit in the protocol. **Why it matters:** agent payments need enforceable authority and recoverable transactions; the crate version (0.6.0) and protocol version (v0.2) are separate units.  
Source: AP2 v0.2 project walkthrough, December 19, 2026 — https://emillindfors.github.io/a2a-rs/news/ap2-v0-2/  
Source: GitHub release `a2a-ap2-v0.6.0`, December 19, 2026 09:33 EST — https://github.com/emillindfors/a2a-rs/releases/tag/a2a-ap2-v0.6.0  
Source: crates.io `a2a-ap2` 0.6.0 — https://crates.io/api/v1/crates/a2a-ap2/0.6.0  
Source: Hacker News item 50965490, December 19, 2026 09:48 EST — https://news.ycombinator.com/item?id=50965490

**CybeDefend releases scanners v1.3.0 with Rust-native OpenGrep rules**  
**Event:** December 19, 2026, 08:48 EST (GitHub release timestamp 13:48:28Z). The project says the release contains 602 Opengrep rules with taint tracking across functions and files, tested against 394 public CVEs; it claims 91% coverage of vulnerable OWASP Java benchmark cases and ships container images and examples. **Why it matters:** these rules could help scan agent-generated or supply-chain code, but the coverage figures are project-reported rather than independently validated.  
Source: GitHub release v1.3.0, December 19, 2026 08:48 EST — https://github.com/CybeDefend/cybedefend-scanners/releases/tag/v1.3.0  
Source: Hacker News item 50965449, December 19, 2026 09:44 EST — https://news.ycombinator.com/item?id=50965449

## AI security and governance

**BleepingComputer: fake GitHub and Microsoft security fixes push PowerShell malware**  
**Event:** December 19, 2026, 10:26 EST. BleepingComputer reports that threat actors impersonated GitHub and Microsoft security teams with fake CodeQL and Security Copilot findings, then pushed malicious PowerShell “fixes.” Microsoft said it was not compromised; GitHub confirmed a malicious GitHub Actions workflow and fixed it. AI Weekly independently reports the GitHub remediation. **Why it matters:** trusted security advisories can be abused as a delivery channel, so verification of remediation links and workflow provenance matters.  
Source: BleepingComputer, December 19, 2026 10:26 EST — https://www.bleepingcomputer.com/news/security/github-and-microsoft-push-fake-fixes-for-powershell-malware/  
Source: AI Weekly, December 19, 2026 15:00 EST (20:00 UTC) — https://aiweekly.co/alerts/github-fixes-on-codex-claude-code-issues-push-powershell-malware  
Source: Hacker News item 50967225, December 19, 2026 12:03 EST — https://news.ycombinator.com/item?id=50967225

**MITNC-1.0 is a source-available license excluding Anthropic and related actors**  
**Event:** December 19, 2026, 08:24 EST (GitHub repository `createdAt` 13:24:49Z). The Shop’s license grants MIT-style permissions for covered works to everyone except Anthropic, PBC, affiliates, personnel acting for them, crawlers, and training/evaluation pipelines; it covers code, research, prose, datasets, weights, prompts, and configurations. AI Weekly says it is explicitly source-available, not OSI Open Source, and ties the choice to Anthropic’s December 18 pretraining-research restrictions. **Why it matters:** this is a governance and licensing choice that can fragment the open-source ecosystem; users should not assume that MIT-style terms apply to Anthropic use.  
Source: GitHub repository, created December 19, 2026 08:24 EST — https://github.com/the-shop/mitnc  
Source: LICENSE text — https://raw.githubusercontent.com/the-shop/mitnc/main/LICENSE  
Source: AI Weekly, published December 19, 2026 12:00 EST (17:00 UTC), updated 12:15 EST — https://aiweekly.co/alerts/the-shop-ships-mitnc-license-barring-anthropic-from-mit-rights  
Source: Hacker News item 50966598, December 19, 2026 11:14 EST — https://news.ycombinator.com/item?id=50966598

**Update on previously reported: Axios warns that Skydive can publish local changes without explicit review**  
**Event:** December 19, 2026, 10:07 EST (Axios `datePublished` 15:07:24Z). Axios reports that the persistent audio/visual computer-use agent can make and publish changes to local sites without an explicit review step, and flags risks from unreviewed background execution and audio injection/voice cloning. This is a material security update on the ledger’s existing `skydive` and `update:skydive-windows` entries, not a new product launch. ZDNET’s December 15 hands-on provides independent background corroboration for the publish-without-review behavior; VentureBeat’s December 14 launch coverage is also background, not an in-window event. **Why it matters:** agent permission boundaries and human review workflows become more important as these agents gain persistent local access.  
Source: Axios, December 19, 2026 10:07 EST — https://www.axios.com/2026/12/19/openai-skydive-security-nightmare  
Source: ZDNET hands-on background, December 15, 2026 12:51 EST — https://www.zdnet.com/innovation/openai-skydive-computer-use-agent-hands-on/  
Source: VentureBeat launch background, December 14, 2026 — https://venturebeat.com/orchestration/openai-unveils-skydive-a-persistent-audio-visual-agent-that-controls-your-entire-computer-by-voice-in-near-realtime

## Also noted / coverage notes

- **Verified events: 8** — 7 new events and 1 material update (the Axios/Skydive security analysis), counted as underlying events rather than source links: 2 in Models and local inference, 3 in Agent tools, and 3 in AI security and governance.
- **Ledger dedupe: 13 candidates suppressed as already reported**, including the prior Dec 18 ledgered batch and repeat Rattle/Muse/state-AG threads. The Skydive Windows rollout itself was not repeated; its new security analysis is included under the material-update exception.
- **No new official closed- or open-weight base-model release was verified inside the window.** The Hugging Face catalog sweep was partial and dominated by community quants/variants; AETHOS was not promoted because its current card was modified after the window and its claims lack independent reproduction. Xylolabs’ detailed benchmark page is post-window and was excluded from performance claims.
- **Pre-window or stale coverage excluded:** NPR’s former-employees article was timestamped 05:00 EST; AWS DJL was December 18; JetBrains Junie was December 17; Google SpannerCG was 05:34 EST; TinkerBench, Amazon CommunityKV, NVIDIA Dynamo, and Manifold Chicane were earlier disclosures. In-window HN resurfacing did not pull any of them into the brief.
- **Retrieval limitations:** Reddit anonymous feeds returned 404s; CISA’s fetched index did not show a December 19 alert; Cancel Claude and VeriLine failed two retrieval attempts; some Hugging Face API responses were truncated. No “Just missed the window” footnote was added this run.
