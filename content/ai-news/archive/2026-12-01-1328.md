# AI News Briefing — Open Deep-Research Agents, CellGemma, and AWS Agent Guardrails

**Window:** 2026-12-01 07:00 → 12:18 EST (rolling five-hour window since the morning fire). New items only; events already covered in earlier editions are excluded unless there is a material new development.

**TL;DR**
- **Ai2 released DR Tulu 2**, a fully open 4B-parameter deep-research agent plus the DR-Anything environment builder, claiming state-of-the-art results among open agents on 9 of 10 benchmarks with search costs of $17.52 versus $4,548 on the live web.
- **Google DeepMind released CellGemma**, an Apache-2.0 cell-response foundation model built on Gemma 4 E4B that runs on a single workstation GPU — and lab work found drugs that sensitized resistant tumors to CAR T therapy.
- **At AWS re:Invent, Matt Garman's keynote** introduced Greenlight (automated-reasoning agent guardrails), Bedrock Gateway dollar caps and smart routing (~40–50% lower cost), an Athena rebuild on DuckDB, and AWS Context going GA.
- **Jensen Huang told a closed-door House panel** he did not believe Alice Huang was a Chinese spy and did not share secrets — the first time his account has been given under oath (update on the long-running Megaspeed saga).
- Also noted: Hut 8 signed an 18-year, $7.2B AI data-center lease.

## Models and local inference

**Ai2 ships DR Tulu 2: a 4B open deep-research agent trained entirely in simulated search** — Event date: 2026-12-01 (in-window coverage ~11:20–11:40 EST)
Ai2 released DR-Tulu2-4B with its weights, methodology, DR-Anything training infrastructure, and simulated environments all open. The 4B model is trained with reinforcement learning from Qwen3.5-4B, no distillation, a 128,000-token context window, and up to 150 tool calls per attempt. On a ten-benchmark average it scores 49.3 — beating the strongest open DR baseline (Tongyi DeepResearch + summarizer) by 9.7 points and an agent built on Nemotron 3 Super 120B-A12B by more than 8 points, and coming within 0.9 of Qwen3.5-397B-A17B. The training trick is moving search offline: DR-Anything serves collected documents locally via BM25, cutting search-API cost from $4,548 to $17.52 per run and average search wait from 186s to 0.8s, with no observed sim-to-real gap. Results are Ai2's own and Ai2 notes a 30B summarizer still lifts baselines.
Source: "Introducing DR Tulu 2" — Ai2 (2026-12-01), https://allenai.org/blog/dr-tulu2 ; Hugging Face blog (2026-12-01), https://huggingface.co/blog/allenai/dr-tulu2 ; Runtime Wire (~11:27 EST), https://runtimewire.com/article/ai2-dr-tulu-2-open-deep-research-agent-simulated-environments

**Google DeepMind opens CellGemma, a single-GPU cell-response model verified in the lab** — Event date: 2026-12-01 (in-window coverage ~11:35–11:45 EST)
CellGemma is an Apache-2.0 open foundation model built on the Gemma 4 E4B architecture, trained on 564M+ cell states to predict how human cells respond to small-molecule drugs, cytokines, CRISPR edits, and real patient treatments. With nearly 20,000 dedicated gene tokens and a "cell sentence" representation, DeepMind says it captures ~50% more true biological signal than a simple average — at one-sixth the size of last year's 27B model — and runs on one modern workstation GPU rather than a cloud cluster. In collaboration with academic partners, CellGemma prioritized drugs that raised GPNMB surface levels and sensitized previously CAR-T-resistant thyroid cancer cells, a result confirmed by live-cell microscopy.
**Why it matters:** An open, permissively licensed biology model that fits on one GPU brings large-scale virtual drug screening to labs without big compute budgets, and the lab-validated CAR-T result moves it past pure benchmark modeling.
Source: "CellGemma: Predicting cell responses..." — Google DeepMind Blog (2026-12-01), https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/ ; SiliconANGLE (~11:37 EST), https://siliconangle.com/2026/12/01/google-deepmind-launches-lightweight-cellgemma-model-to-accelerate-cancer-treatment-research/

## Agent tools

**AWS re:Invent: Garman keynote centers on governing agents, not just building them** — Event date: 2026-12-01, keynote 11:00 EST (8:00 AM PT)
Matt Garman's Tuesday keynote framed the agent problem as trust, cost, and security. AWS Greenlight (preview) turns plain-language rules into deterministic, automated-reasoning constraints enforced outside the agent so it cannot see or alter them — Delta and LoanLogics plan to use it, with Salesforce and ServiceNow integrating. Bedrock Gateway adds per-user/group/role dollar caps with CloudTrail logging, and smart routing sends simple requests to cheaper models (AWS claims 40–50% lower cost at comparable quality; monday.com reported 57%). Athena is being rebuilt on DuckDB (up to 2x faster, 50% cheaper on ≥100GB jobs), AWS Context went GA with free graph creation, and Continuum expanded to inventory and monitor agents. Garman also announced P7 / "Vera Rubin Ultra" EC2 instances available today, Trainium 4 Ultra in H2 2027, and a commitment to deploy 2M+ more Nvidia GPUs.
**Why it matters:** It is a concrete answer to the "agents in production" governance gap — mathematically enforced guardrails and hard spend ceilings rather than prompt-level rules — and the DuckDB move signals that agent workload patterns are reshaping the data stack.
Source: "AWS re:Invent 2026: AI innovations, AWS news and launches" — About Amazon (2026-12-01), https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates ; "AWS re:Invent 2026 keynote: key announcements" — tbreak (2026-12-01), https://tbreak.com/aws-reinvent-2026-keynote-announcements-matt-garman/

## AI security and governance

**Update on previously reported (Megaspeed saga): Huang tells Congress he shared no secrets and did not believe Alice Huang was a spy** — Event date: 2026-12-01 (in-window coverage ~08:15–09:20 EST)
In prepared remarks ahead of a closed-door transcribed interview with the House Foreign Affairs and China Select committees, Jensen Huang said he never provided confidential or sensitive information to Alice Huang, the former Megaspeed executive suspected of being a Chinese intelligence asset, and that he "did not believe" she was a spy when they interacted. He also said Nvidia complied with export controls and that "Megaspeed did not divert chips to China, to the best of my knowledge." Multiple outlets reported the White House did not direct him to invoke executive privilege; some lawmakers worry he may avoid substantive answers. This is the first on-record account from Huang himself in a controversy already covered across prior editions — the board reinstated him as CEO on Nov 23, and New York Times reporting last week said Nvidia shipped $800M+ to Megaspeed after it was block-listed.
**Why it matters:** His testimony is now the central fact-finding event in a saga spanning export control, corporate governance, and national security; whether Congress accepts it will shape the next round of chip-export rules and Nvidia's leadership questions.
Source: "Nvidia's Jensen Huang says he didn't believe Alice Huang was a Chinese spy" — CNBC (~08:18 EST), https://www.cnbc.com/2026/12/01/nvidia-jensen-huang-congress-china-testimony.html ; "Read Jensen Huang's opening statement" — CBS News (~09:18 EST), https://www.cbsnews.com/news/nvidia-jensen-huang-alice-huang-congress-hearing/ ; Reuters (~06:18 EST), https://www.reuters.com/world/china/nvidias-huang-face-congress-after-spy-scandal-triggered-leadership-crisis-2026-12-01/

## Also noted

- **Hut 8 signed an 18-year, $7.2B triple-net lease** with an unnamed frontier-AI developer, funding its first in-house AI data-center build-out (~200 MW, target Q2 2027). Source: The Block (~11:20 EST), https://www.theblock.co/news/business/2026-12-01-bitcoin-miner-hut-8-signs-7-2-billion-data-center-lease-frontier-lab-18-years-448243

## Just missed the window

- Baidu's international Token Exchange delisted 8 OpenAI and 18 Google Gemini models after Semafor asked about the unauthorized listings; the removal appears to have happened Nov 30 / early Dec 1, just before this window. Source: Semafor (2026-12-01), https://www.semafor.com/article/12/01/2026/openai-and-google-models-vanish-from-baidus-new-ai-marketplace

## Coverage notes

Verified items: 4 lead stories (2 Models/local inference, 1 Agent tools, 1 AI security/governance) plus 1 "also noted" and 1 "just missed" footnote, each backed by a fetched in-window page; leading items cross-checked against a second independent outlet. Ledger dedupe: roughly 20 candidates surfaced in the Techmeme/HN rivers and searches were suppressed as already reported — chiefly the 07:00-fire items (Nemotron 4 + 8B Decision, EKA-1, Hetzner Inference API, Kyber Galaxy space datacenter, Countershift, CISA agentic-framework warning, NEXCOL breach, the Anthropic lattice-crypto/CIRG cluster) plus the OpenAI "AI speed limits / human control" principles, which matches the already-reported openai-midterms-blitz and free-will-debate items. Web search returned intermittent backend failures; those queries were replaced with direct page fetches. Source timestamps are as reported by the fetched pages/aggregators; the Ai2 and CellGemma primary posts carry a Dec 1 date with in-window pickup times from secondary outlets.
