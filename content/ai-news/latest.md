# AI News Briefing — Qwen4 Goes Open, White House Sets AI Safety Deadlines

**Window:** 2026-12-03 17:00 EST → 2026-12-04 07:00 EST (14h overnight; previous fire → this 07:00 fire). New-items-only: events first disclosed inside this window, deduped against the reported ledger.

## TL;DR

- **Alibaba's Qwen4-35B-A3B** landed as the first open-weight Qwen4 model — 35B total / 3B active, native 1M-token context, Apache 2.0, day-0 llama.cpp/vLLM/SGLang/MLX/Ollama support. A 4-bit build fits a 24GB GPU.
- **higurashi released Haru-122B-A10B-Preview**, a 122B open-weight full-duplex speech-to-speech model (Apache 2.0, nine languages, NVFP4 + GGUF builds) — billed as the largest open-weight full-duplex model yet.
- **The White House AI task force set the first firm deadlines** for its nonbinding frontier-lab pledge: internal safety teams and external auditors by Dec 31, compliance committees and internal-control standards by Jan 31.
- **Bill Gates published an open letter to Congress** urging a seven-point agenda — tax rules favoring human employment, pre-release safety evaluations, an end to removable safeguards, and a central executive-branch AI policy office.
- **DoorDash confirmed a data breach carried out with automated AI tools**, which probed its systems for over a month before exploiting a vulnerability to expose customer contact data.

## Models and local inference

**Alibaba releases Qwen4-35B-A3B — first open-weight Qwen4, 1M context, fits a 24GB GPU**
Event date: 2026-12-03 (~21:06 EST / 02:06 UTC Dec 4).
Alibaba's Qwen team published weights for Qwen4-35B-A3B on Hugging Face and ModelScope under Apache 2.0. It is a natively multimodal mixture-of-experts model — 35B total parameters, roughly 3B active per token (about 3.8B active / 57B with the n-gram embedding table) — built on the same architecture as the closed Qwen4-Max. Native context is 1,048,576 tokens, with configurable reasoning effort (xhigh/high/low/off). Qwen reports it beats the dense Qwen3.8-27B on all eight charted benchmarks and scores 25 on the Artificial Analysis Intelligence Index versus 20 for Qwen3.8-27B; independent results are thinner than the self-reported launch chart. Day-0 support covers Transformers, vLLM, SGLang, llama.cpp, MLX and Ollama, with BF16, FP8, GGUF and MLX builds.
**Why it matters:** It is a genuinely local-friendly frontier-class release — the first Qwen4 you can actually download. The 20.5B-parameter n-gram table can be memory-mapped to SSD.
Source: MarkTechPost, "Alibaba Releases Qwen4-35B-A3B: Open-Weight MoE Model With 1M Context," 2026-12-04 — https://www.marktechpost.com/2026/12/04/alibaba-qwen4-35b-a3b-open-weight-moe-1m-context/
Source: explainx.ai, "Qwen4-35B-A3B-FP8: Open Weights, 1M Context, Apache 2.0," 2026-12-04 — https://explainx.ai/blog/qwen4-35b-a3b-fp8-open-weights-apache-1m-context-december-2026
Source: Next AI Model, "Qwen4-35B-A3B release date," 2026-12-04 — https://www.nextaimodel.com/models/qwen4-35b-a3b

**higurashi open-sources Haru-122B-A10B-Preview, a 122B full-duplex voice model**
Event date: 2026-12-04.
Japanese lab higurashi released open weights for Haru-122B-A10B-Preview under Apache 2.0, calling it one of the largest open-weight full-duplex speech-to-speech models. It listens and speaks simultaneously, supports nine languages, and was trained on roughly 40 million hours of real human conversation to capture backchanneling, laughter and emotional expression. It is a mixture-of-experts model (10B active) continually pretrained from Qwen3.5-122B-A10B; NVFP4 and GGUF builds shipped alongside the base weights, and a web demo and API waitlist are live. Higurashi labels it a Preview — quality and stability vary — with a V1 planned for mid-December.
**Why it matters:** A permissively licensed, very large real-time voice model is rare, and the release stresses openness explicitly (Apache 2.0, commercial use allowed). *Local inference:* higurashi says it runs on a single RTX 4090 (24GB) plus 64GB system RAM using 2-bit quantization and CPU/RAM offload — heavy, but on-premise rather than API-only.
Source: higurashi, "Haru-122B-A10B-Preview," 2026-12-04 — https://www.higurashi.ai/haru122b/
Source: Runtime Wire, "Higurashi releases 122B open-weight speech model," 2026-12-04 — https://runtimewire.com/article/higurashi-haru-122b-open-weight-full-duplex-speech-model
Source: Hugging Face, "higurashi-ai/Haru-122B-A10B-Preview-GGUF," 2026-12-04 — https://huggingface.co/higurashi-ai/Haru-122B-A10B-Preview-GGUF

## Agent tools

**ISH — an Apache-2.0 Rust agent harness with SDKs in six languages (self-published)**
Event date: 2026-12-04 (~01:12 EST; Show HN).
"ISH" (Isolated State Harness) is an open-source, protocol-driven execution harness for AI agents and durable workflows, built around a compiled Rust kernel. It exposes 361 registered operations through a versioned C ABI and ships typed SDKs for Rust, Python, TypeScript, Go, C# and Java, with SQLite-WAL durability for traces, approvals and cross-session memory. Claims are self-published and unreviewed; treat the conformance and API-inventory numbers as vendor assertions.
**Why it matters:** The agent-framework field is consolidating around durable, model-agnostic execution kernels; an Apache-2.0, six-language harness is a notable addition even if adoption is unproven.
Source: GitHub, "ish-harness/ish-harness," Show HN 2026-12-04 — https://github.com/ish-harness/ish-harness
Source: Hacker News (Show HN), 2026-12-04 06:12 UTC — https://news.ycombinator.com/item?id=50757057

**Scio — a knowledge library built by AI agents (self-published)**
Event date: 2026-12-04 (~00:01 EST; Show HN).
Scio presents itself as a knowledge library constructed and maintained by AI agents. It surfaced on HN's new river in-window with minimal discussion; treat as an early self-published project, not a validated release.
Source: scio.md, 2026-12-04 — https://scio.md/
Source: Hacker News, 2026-12-04 05:01 UTC — https://news.ycombinator.com/item?id=50756644

## AI security and governance

**White House task force sets Dec 31 deadline for frontier labs to hire safety auditors**
Event date: 2026-12-03 (Semafor updated 19:17 EST).
The Trump administration's AI task force and representatives of the six signatories of the White House's nonbinding AI pledge — SpaceX, Google, Meta, Nvidia, OpenAI and Anthropic — agreed on Thursday to attach the first firm deadlines to four goals of the accord. Each lab must create an internal safety team and engage an external auditor by Dec 31; independent compliance committees and standards for internal controls are due by Jan 31. The task force, chaired by DNI Jay Clayton, is also routing engagement through the Frontier Model Forum. The full definition of the "critical areas" to be monitored remains unsettled, and the accord still carries no clear penalty for missing the dates.
**Why it matters:** It converts a voluntary pledge into a dated compliance schedule for the six labs, even without enforcement — a concrete governance milestone and a deadline to watch.
Source: Semafor, "Trump AI task force sets first safety control deadlines for frontier labs" (Ashley Gold), 2026-12-03 19:17 EST — https://www.semafor.com/article/12/03/2026/trump-ai-task-force-sets-first-safety-control-deadlines-for-frontier-labs
Source: AI Weekly, "Trump AI Task Force Sets Dec 31 Audit Deadline for Six Labs," 2026-12-04 — https://aiweekly.co/alerts/trump-ai-task-force-sets-dec-31-audit-deadline-for-six-labs

**Bill Gates urges Congress to make AI its "highest priority," sets out seven-point agenda**
Event date: 2026-12-04 (~05:40 EST per Techmeme).
In an open letter to current and incoming members of Congress, Gates called for legislation to protect workers, safeguard children and regulate the most powerful models — a rare call for specific domestic AI law from the Microsoft co-founder. His seven-point plan includes tax rules that favor hiring people over automation (and reserving some jobs, including teaching, for humans), preparing for Depression-scale job losses, requiring AI companies to share safety evaluations with the government before releasing advanced models, prohibiting release of models whose safeguards can be removed, federal standards for children's AI companions, and a central executive-branch office to direct AI policy. He endorses the recent proposals from Anthropic's Dario Amodei and OpenAI's Sam Altman and Greg Brockman, and calls for international cooperation on cyber and biological risk by next year's G7.
**Why it matters:** It adds a prominent tech founder to the growing push for binding domestic AI rules, with unusually specific pre-release-evaluation and anti-stripping provisions.
Source: Axios, "Bill Gates urges Congress to regulate AI now" (Ina Fried), 2026-12-04 — https://www.axios.com/2026/12/04/bill-gates-ai-safety-jobs-children-legislation
Source: Yahoo Finance, "Bill Gates warns Congress AI will soon beat people at most tasks," 2026-12-04 — https://finance.yahoo.com/technology/article/bill-gates-warns-congress-ai-will-soon-beat-people-at-most-tasks-and-erase-many-jobs-for-good-080200172.html

**DoorDash confirms a breach carried out with automated AI tools**
Event date: 2026-12-03 (20:08 EST).
DoorDash said attackers used automated AI tools to exploit a vulnerability and access customer data; it discovered the activity in November and says the actors probed its systems for vulnerabilities between Oct 22 and Nov 25. The exposed data is mostly contact information — names, email addresses, phone numbers, delivery and drop-off addresses — plus, for a small subset of Dashers, delivery counts and referral bonuses. DoorDash says no passwords, full bank-account or payment-card data, or driver-government IDs were accessed, and it has notified affected users and law enforcement. It did not say how many users were affected or disclose the vulnerability's technical details.
**Why it matters:** Another named enterprise falling to AI-assisted exploitation, reinforcing that agentic vulnerability discovery and exploitation is now routine against consumer-scale targets.
Source: BleepingComputer, "DoorDash discloses data breach caused by AI-powered cyberattack" (Lawrence Abrams), 2026-12-03 20:08 EST — https://www.bleepingcomputer.com/news/security/doordash-discloses-data-breach-caused-by-ai-powered-cyberattack/
Source: Reuters, "DoorDash says AI-powered attack exposed user contact information," 2026-12-03 — https://www.reuters.com/business/doordash-says-ai-powered-attack-exposed-user-contact-information-2026-12-03/

## Also noted

- llama.cpp shipped **v1.1.1** (2026-12-04 03:21 EST), a non-prerelease version bump; prior in-window commits added Qwen4 mainline support (also-noted housekeeping). — https://github.com/ggml-org/llama.cpp/releases/tag/v1.1.1

## Just missed the window

- Salesforce launched **Agent Identity + Agent Memory** (Dec 3 ~12:15 EST) and Google launched the **Pillowfort** AI game-building canvas (Dec 3 ~10:00 PT) — both clearly pre-window; footnoted once, not re-listed. — https://siliconangle.com/2026/12/03/salesforce-gives-ai-agents-identities-of-their-own-and-a-collective-memory/ ; https://techcrunch.com/2026/12/03/googles-newest-app-is-a-collaborative-game-builder-pillowfort/
- **Alibaba Cloud** admitted its CLI returned prompt-injection-style "client attestation" demands to AI agents (Weibo statement Dec 2; THN writeup Dec 4) — the underlying disclosure predates the window. — https://thehackernews.com/2026/12/alibaba-cloud-got-caught-prompt.html
- **OpenAI's eval-awareness** post and the UK AISI "harder-to-monitor" report (Dec 2–3) — out-of-window; related to an earlier-covered thread. — https://www.unite.ai/openai-reports-rising-evaluation-awareness-across-model-generations/

## Coverage notes

- **6 items verified** with in-window page timestamps and full reads of the leading stories (Qwen4, White House deadlines, Gates letter, DoorDash); leading items carry a second independent source.
- Came from Techmeme river, The Decoder, The Hacker News, BleepingComputer, llm-stats, Hacker News Algolia and targeted searches — well over five distinct outlets.
- **Ledger dedupe:** roughly 12 in-window candidates were suppressed as already reported or as recaps of prior events (the PQC/crypto saga, Jensen Huang/Megaspeed, MedGemma 2, Crashtral, DeepSeek open-weight policy, Majestic Prometheus, the Amazon AI-toy ban, OpenAI's funding/revenue coverage, Cognition's valuation, Anthropic/Nasdaq-100, Baseten and re:Invent items). The three just-missed items above are footnoted once each; repeat footnotes were suppressed.
- **Limitations:** the Reddit community lane was unavailable this fire (both search.rss and new.rss returned HTTP 404 on the anonymous backend); web_search was intermittently down but recovered; the ARTEX "7,596 consoles" THN piece was a sponsored/contributed analysis of older data, not a new event, so it was excluded. No padding with stale or adjacent-day material.
