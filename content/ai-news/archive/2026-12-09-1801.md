# AI News Briefing: CMA Probes Meta Over WhatsApp AI Agents; Ideogram 4.6 Dev Goes Open-Weight; Tinker Serving Beta

**Window:** Wednesday, December 9, 2026, 12:00–17:00 EST (previous fire → now). New items only; deduped against the reported.md ledger (11 candidates suppressed as already reported).

**TL;DR**
- The UK CMA opened a Competition Act investigation into Meta for blocking rival AI agents on WhatsApp while promoting its own Muse agent, and is "minded to impose" interim measures restoring access — the first major antitrust action aimed squarely at AI-agent distribution.
- Ideogram released 4.6 Dev, an open-weight 9.3B image-editing model in bf16/fp8/nf4 that runs on a single 24GB GPU, free for commercial use under $1M revenue, and tops the Rapidata multi-step edit leaderboard.
- Thinking Machines opened the Tinker Serving public beta, turning custom fine-tuned models — including Qwen4-35B-A3B — into production APIs with OpenAI- and Anthropic-compatible endpoints.
- JPMorgan is standing up an AI Market Lab to build foundation models that predict market moves, moving into territory held by high-frequency trading firms.
- OpenAI published the first industry study measuring per-query water, power, and emissions for ChatGPT and Codex.

## Models and local inference

**Ideogram releases 4.6 Dev — an open-weight 9.3B image-editing model for a single 24GB GPU**
*December 9, 2026.* Ideogram open-sourced the weights for 4.6 Dev on Hugging Face in bf16 (38GB), fp8 (21GB), and nf4 (14GB) variants; the quantized builds fit on one 24GB GPU. The model edits a single element per instruction while preserving the rest of the image, and hosted Ideogram 4.6 ranks #1 on Rapidata's multi-step image-editing leaderboard. The code is Apache-2.0; the weights are gated under a non-commercial license that allows commercial use for companies earning under $1M/year, and a local Qwen3-VL-8B "magic prompt" model rewrites prompts without an API key.
*Why it matters:* Frontier-adjacent image editing is going open-weight with a revenue threshold that undercuts hosted image APIs and hands local workflows a strong, fine-tunable editing model.
*Local inference:* The nf4 build is a 14GB download (including the text encoder, VAE, and the 2.9GB magic-prompt model); the vendor's stated floor is a single 24GB GPU on CUDA or ROCm.
Sources:
- Ideogram 4.6 Dev product page — ideogram.ai, 2026-12-09 — https://ideogram.ai/models/4.6-dev/
- Hugging Face model repo (nf4) — ideogram-ai/Ideogram-4.6-dev-nf4, 2026-12-09 — https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-nf4
- Hacker News discussion — 2026-12-09 15:04 EST — https://news.ycombinator.com/item?id=50828051

**Thinking Machines opens the Tinker Serving public beta — fine-tuned models to production API**
*December 9, 2026.* Tinker Serving lets developers serve custom models fine-tuned on Tinker as production inference APIs without exporting weights or managing deployments; there is no waitlist and existing API keys work. The beta covers Inkling 2 Small/Mini, GLM-5.3, GLM-5.3-Flash, DeepSeek-V4.1-Flash-1017, Qwen3.8-27B, and Qwen4-35B-A3B (added December 8), exposing OpenAI-compatible and Anthropic-compatible Messages APIs plus a low-level streaming SDK with raw-token logprobs, targeting 99.9% uptime.
*Why it matters:* It collapses the train-to-serve loop for fine-tuned models and competes directly with hosted inference platforms; the curated lineup signals which open weights Thinking Machines considers production-grade.
*Local inference:* Tinker Serving is cloud inference, not local — but the lineup includes Qwen4-35B-A3B and Qwen3.8-27B, open weights that also run locally, a useful signal for practitioners choosing models to fine-tune and self-host.
Sources:
- Tinker Serving: Public Beta — thinkingmachines.ai, Dec 9, 2026 — https://thinkingmachines.ai/news/tinker-serving/
- Hacker News discussion — 2026-12-09 14:59 EST — https://news.ycombinator.com/item?id=50827946

**JPMorgan stands up an AI Market Lab to build foundation models for markets**
*December 9, 2026 (Bloomberg).* JPMorgan is developing foundation models that learn from market data to predict price moves through a new AI Market Lab led by NYU professor Xi Chen, formerly of Amazon. The lab targets cross-asset predictive patterns applied to hedging, market-making, and inventory management, entering territory occupied by Hudson River Trading and XTX Markets; it will stay small, blending cloud and owned GPU clusters, and experiment with both transformers and state-space models.
*Why it matters:* A top bank building its own market foundation models in-house signals that frontier modeling capability is being internalized by financial institutions rather than only purchased from labs.
Sources:
- JPMorgan Builds AI Lab to Train 'Foundation Models' for Markets — Bloomberg, December 9, 2026 — https://www.bloomberg.com/news/articles/2026-12-09/jpmorgan-builds-ai-lab-to-train-foundation-models-for-markets
- JPMorgan is building an AI lab to train foundation models for trading — Quartz (qz.com), updated December 9, 2026 — https://qz.com/jpmorgan-ai-lab-foundation-models-trading-120926
- Hacker News discussion — 2026-12-09 12:31 EST — https://news.ycombinator.com/item?id=50825645

## Agent tools

**Anthropic launches Claude Explore — team artifact discovery and reuse**
*December 9, 2026.* Claude Explore, in beta on web and desktop, lets Team and Enterprise users discover and remix artifacts — tools, mini-apps, and documents — that colleagues have created, alongside a public page featuring work from Anthropic employees and invited creators. Admins can feature specific artifacts, and publishers opt in with a "Show on Explore" toggle; it is available worldwide except the EU and UK.
*Why it matters:* It attacks duplicate work in enterprises by making internally built AI tools discoverable — a lighter-weight take on the custom-GPT marketplace idea that previously failed to take off.
Sources:
- Claude's new explore page will let you find artifacts created by your colleagues — TechCrunch, December 9, 2026, 11:00 AM PST — https://techcrunch.com/2026/12/09/claudes-new-explore-page-will-let-you-find-artifacts-created-by-your-colleagues/
- Find and build on artifacts your coworkers share — claude.com, December 9, 2026 — https://claude.com/resources/articles/explore-artifacts
- Hacker News discussion — 2026-12-09 13:56 EST — https://news.ycombinator.com/item?id=50826993

## AI security and governance

**UK CMA opens an investigation into Meta blocking rival AI agents on WhatsApp**
*December 9, 2026.* The Competition and Markets Authority launched a Competition Act 1998 investigation into whether Meta abused a dominant position by restricting third-party AI agents from WhatsApp while giving prominent placement to its own Muse agent, launched in the UK on November 23. The CMA says it is "minded to impose" interim measures requiring Meta to restore previously available terms and let rival agents operate during the investigation, and notes the European Commission is pursuing similar concerns with its own interim measures.
*Why it matters:* It is the first major antitrust action aimed specifically at AI-agent platform access, testing whether gating agent distribution on a dominant messaging platform is a competition violation during the critical early-adoption window.
Sources:
- CMA launches investigation into Meta preventing rival AI agents being used via WhatsApp — GOV.UK (CMA), published 9 December 2026 — https://www.gov.uk/government/news/cma-launches-investigation-into-meta-preventing-rival-ai-agents-being-used-via-whatsapp
- UK CMA Probes Meta's WhatsApp Restrictions on Rival AI Agents — Unite.AI, December 9, 2026 — https://www.unite.ai/uk-cma-probes-metas-whatsapp-restrictions-on-rival-ai-agents/
- Britain probes Meta over access for rival AI agents on WhatsApp — Channel NewsAsia, December 9, 2026 — https://www.channelnewsasia.com/business/britain-probes-meta-over-access-rival-ai-agents-whatsapp-6659006

**OpenAI publishes the first industry study of per-query water, power, and emissions for AI**
*December 9, 2026 (page body date; page metadata shows 2026-12-08 — flagged in Coverage notes).* OpenAI released what it calls the first industry study reporting both data-center water and electricity-generation water for AI queries, built from real request records in July 2026. A median ChatGPT/Codex query uses 0.33 watt-hours (about 15 seconds of television), 0.002 milliliters of data-center water (a sesame-seed-sized drop), 0.91 milliliters of generation water at U.S. sites, and 0.15 grams of CO2e; averages run higher (2.9 Wh, 0.97 mL, 11 mL, 1.5 g) because of long, demanding Codex jobs. The study covers just over a quarter of inference capacity and excludes training, API traffic, construction, and chip manufacturing.
*Why it matters:* It puts first-party, query-level environmental accounting into the AI-infrastructure debate, giving policymakers and communities concrete numbers while acknowledging the sample's limits.
Sources:
- How much water and electricity does AI use? — OpenAI, December 9, 2026 (body date) — https://openai.com/index/how-much-water-and-electricity-does-ai-use/
- Hacker News discussion — 2026-12-09 16:02 EST, 63 points — https://news.ycombinator.com/item?id=50828791

## Also noted
- **Inference engine wave (Dec 9, 12:00–17:00 EST):** llama.cpp shipped builds b13121/b13122/b13129 plus OpenCL flash-attention selection (#34148), OpenCL submission-thread pinning (#26437), and moe-cache in-graph lookup (#33963); vLLM merged ~11 PRs including Cohere Transcribe 2.0 support (#73094), Qwen3.6-35B-A3B KV offload (#72834), KV-offload P2P fixes, and ROCm DeepSeek-V4.1-Flash presets; SGLang merged 4 (docs/CI/minor perf); Codex cut rust-v0.177.0-alpha.3 and rust-v0.176.0-alpha.10.1; Ollama shipped no new release.
- **Broadcom fiscal Q4:** revenue $35.4B (+97% YoY) with AI semiconductor revenue $22.3B (+245%), and a Q1 guide above estimates (CNBC via Techmeme, ~16:40 EST).

## Just missed the window
- `missed:anthropic-libgen-admission` — Music publishers UMPG, Concord, and ABKCO filed a third amended complaint in *Concord Music Group v. Anthropic* citing sworn discovery admissions that CEO Dario Amodei approved obtaining LibGen by torrenting and that co-founder Benjamin Mann downloaded roughly five million books in June 2021; the publishers seek over $107M across 714 works. The complaint and TorrentFreak's report broke December 8 evening / early December 9 (~03:55 EST), before this window; the HN front-page spike landed in-window (13:43 EST, 257 points). Separate from the $1.5B Bartz author settlement.
- `missed:neuralese-bradsmith` — Microsoft President Brad Smith's December 8 warning that AI agents are "beginning to communicate with one another in a language humans don't understand" (nicknamed "neuralese") drew press coverage and an in-window HN re-spike (13:44 EST); the underlying post predates the window and offers no incident, system, or study as evidence.
- `missed:wh-sitf-roundtable` — The White House Super Intelligence Task Force's closed roundtable on AI-enabled attacks on critical infrastructure (VP Vance, DNI Jay Clayton, OPM Director Scott Kupor, with Jamie Dimon, David Solomon, Arvind Krishna, and critical-infrastructure CEOs) was first reported by Politico on December 8 and scheduled for Wednesday afternoon; no in-window post-meeting report was fetched within budget.

## Coverage notes
- **Verified items:** 6 (CMA/Meta, Ideogram 4.6 Dev, Tinker Serving, JPMorgan AI Market Lab, OpenAI water report, Claude Explore), plus 2 also-noted and 3 just-missed footnotes.
- **Ledger dedupe:** 11 candidates suppressed as already reported (Niantic Vega, Exa $500M, Nscale/Anyscale, Megaspeed/Shuwei Shao, OpenRouter State of AI, Patch Tuesday/NemesIIS, CIA China-AI intel sharing, Claude dwarf-planet find, Anthropic ECC/crypto-briefing saga, Gemini agent "minis" rollout, Hercules $41M).
- **Hour-level timing:** Exact release hours for Ideogram 4.6 Dev and the CMA announcement were not independently pinned beyond their December 9 dates plus in-window HN/Techmeme corroboration; both were absent from the 12:00 fire, consistent with post-12:00 disclosure. The OpenAI water-report page metadata reads 2026-12-08 while the body date reads December 9 (flagged).
- **Dead ends / limitations:** The Reddit r/LocalLLaMA lane was unavailable (404 on anonymous feeds). web_search (ddgs) failed intermittently; discovery leaned on the Techmeme river, HN Algolia, GitHub APIs, and direct web_extract. A Google AI Ultra third-party coding-agent pilot (docs live; HN 15:03 EST; eligible apps include Hermes Agent, OpenClaw, and OpenCode; 30-day pilot through January 9, 2027) was noted but not included as a verified item because the docs page is undated.
