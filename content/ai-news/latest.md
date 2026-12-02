# AI News Briefing — 2 December 2026, 12:00 ET

**Window:** 2026-12-02 07:00 EST → 2026-12-02 12:00 EST (previous fire → this fire). New items only; the event date, not article freshness, governs.

**TL;DR**
- **SubQ Savant launched at 10:39 AM ET**: a closed-weight reasoning model with a 4-million-token context window, priced $0.10/$0.50 per million tokens — the company claims ~20x lower cost than Sonnet on long-context work. No weights; API-only.
- **AWS detailed Trainium3SR in-window**: a Trainium3-plus-SRAM decode system with 512 GB of SRAM and 41 PB/s aggregate bandwidth, said to run the new Ergo open-weight model >5x faster than Trainium3 alone.
- **Sanders declared AI a national emergency** on the Senate floor, calling for a pause on advanced AI and a ban on superintelligence — the existential-risk frame moves into 2028 campaign politics.
- **Instagram made unlabeled realistic AI content ineligible for recommendations**, expanding mandatory disclosure to photorealistic images; repeat offenders can lose profile-wide reach.
- **Apple is building its online store for AI shopping agents**, hiring "agentic experience" staff to make products discoverable and purchasable inside third-party assistants.

---

## Models and local inference

**Subquadratic ships SubQ Savant — a 4M-token closed-weight reasoning model at $0.10/$0.50 per million**
*Event date: 2026-12-02 (Business Wire 10:39 AM EST; SubQ product post dated Dec 2)*

SubQ Savant is an API-only reasoning model built on the company's proprietary Subquadratic Sparse Attention (SSA) architecture, which the company says avoids the quadratic cost of dense attention. It reports 92.6% on RULER at 4M tokens, 84.5% on AA-LCR (multi-document reasoning) and 68% on LongBench V2; first-token latency is quoted at 45.00 seconds at 4M tokens and 10.28 seconds at 1M. Pricing is $0.10/M input, $0.01/M cached input and $0.50/M output — roughly 20x cheaper than Sonnet 5.5 ($2/$0.10/$10) per the vendor's own comparison table. CEO Alex Whedon frames it as removing the quality/cost/speed/context tradeoff for repository-scale coding, long-running agents and document archives. The model ID is `subq-savant-1.4`, served through an OpenAI-compatible endpoint.

**Why it matters:** A 4M-token window at commodity pricing changes the economics of agent memory — teams can keep full histories, repo contents and document sets in-context instead of building lossy retrieval pipelines. It is a closed-weight API play, so it does not put weights on local hardware; that makes the pricing claim a competitive signal to open-weight vendors rather than a local-deployment option.

The interesting local angle is architectural: SSA-style sparse attention is the same direction local engines (llama.cpp, SGLang) are pushing with KV offloading and sparse decode.

Source: "Subquadratic Releases SubQ Savant, Bringing 4-Million-Token Reasoning to Enterprise AI at Practical Cost," Business Wire, 2026-12-02 10:39 AM EST — https://www.businesswire.com/news/home/20261202242554/en/Subquadratic-Releases-SubQ-Savant-Bringing-4-Million-Token-Reasoning-to-Enterprise-AI-at-Practical-Cost
Source: "Subquadratic — Efficiency is Intelligence" (product/benchmarks/pricing), 2026-12-02 — https://subq.ai/

**AWS's Trainium3SR decode engine: 512 GB SRAM, 41 PB/s, >5x faster Ergo decode**
*Event date: 2026-12-02 (The Next Platform, 13:22 UTC / 08:22 EST)* — *Update on previously reported re:Invent coverage (ledger `reInvent-garman-keynote`, 12-01 12:00 fire)*

In-window technical detail on the Trainium3SR chip AWS unveiled at re:Invent: it pairs Trainium3 with a new SRAM-based compute chip for the decode phase of disaggregated inference. Lead architect Ron Diamant said a system carries 512 GB of SRAM at 41 PB/sec aggregate memory bandwidth, with the architecture carrying over to a Trainium4SR line. Peter DeSantis's keynote slide showed the new Ergo open-weight model running more than 5x faster than on Trainium3 alone. The chip entered limited preview on December 1 and will reach Bedrock inference in coming months; it is not yet a standalone instance type. The Next Platform notes this may reduce AWS's reliance on its March Cerebras deal (Trainium3 prefill + CS-3 decode).

**Why it matters:** SRAM-near-compute decode is the hardware answer to agent-speed latency, and 41 PB/s is an order-of-magnitude-class figure aimed squarely at Groq-style LPUs. For the local-inference reader it validates disaggregated prefill/decode as the next frontier, but nothing here is purchasable or applicable to a workstation GPU.

**Local inference:** Datacenter-only; no local path. The transferable idea is that decode — not prefill — is now the bottleneck that specialist silicon targets.

Source: "AWS Forges Its Own SRAM-Heavy AI Compute Engine For Decode," The Next Platform, 2026-12-02 13:22 UTC — https://www.nextplatform.com/compute/2026/12/02/aws-forges-its-own-sram-heavy-ai-compute-engine-for-decode/5313987
Source: "Introducing Amazon Ergo" / Trainium3SR re:Invent announcement, Amazon News, 2026-12-01 (background, previously reported) — https://www.aboutamazon.com/news/aws/

**Also noted — in-window engine housekeeping:** llama.cpp merged an OpenVINO 2026.5 update (15:54 UTC / 10:54 EST) adding MoE-on-NPU for Qwen3.6-35B-A3B, Qwen3.5/Gemma4 image inputs and folded-MoE-weight-scale support (Gemma 4 26B-A4B prefill 65→1179 tok/s on an Arc B390), plus an ARM SVE q6_K/q8_K gemv kernel. vLLM merged a ROCm gfx950 `aiter.mqa_logits` sparse-indexer prefill path, an image-size validation fix and CI changes in-window. No versioned GA release from llama.cpp, vLLM, SGLang or Ollama in the window.

Source: llama.cpp commits since 2026-12-02T12:00Z — https://api.github.com/repos/ggml-org/llama.cpp/commits?since=2026-12-02T12:00:00Z&until=2026-12-02T17:00:00Z
Source: vLLM commits since 2026-12-02T12:00Z — https://api.github.com/repos/vllm-project/vllm/commits?since=2026-12-02T12:00:00Z&until=2026-12-02T17:00:00Z

---

## Agent tools

**Apple is building its online store to be shopped by AI agents**
*Event date: 2026-12-02 (MacRumors 08:06 PST / 11:06 EST, citing Axios)*

Apple has posted — and in one case removed — a cluster of retail job listings that explicitly target agentic commerce: an "agentic experience strategist" to "ideate, launch, and manage Apple's retail presence on emerging agentic surfaces," an "agentic experience intelligence lead" to measure how the online store performs inside agent platforms, and a product manager for agentic platform integration. The listings say the store "is building the commerce infrastructure for a world where AI agents shop on behalf of people." MacRumors situates this alongside Amazon blocking Meta's Muse agent from its store since September and suing Perplexity over Comet. This follows separate November job listings describing a proactive, app-using Apple AI agent; the new roles are specifically about the storefront channel.

**Why it matters:** It is a concrete signal that agentic commerce is now a distribution channel that retailers must engineer for — and that the control points (credential capture, scraping, shelf placement) are contested. Apple's unusually direct wording suggests the work is further along than its usual silent AI posture.

Source: "Apple Preparing Online Store for AI Agent Integration," MacRumors, 2026-12-02 08:06 PST (11:06 EST) — https://www.macrumors.com/2026/12/02/apple-job-listings-sell-products-via-ai-agents/

**Also noted:** Show HN "Constellation, least-permissioned MCP for 100+ services" (11:33 EST) — a local MCP proxy that holds the service keys and enforces per-endpoint parameter/path policy so the agent never sees credentials; self-published, unverified. Show HN "Ippon — run decision models on Mac GPUs and Neural Accelerators" (09:55 EST) — a community runtime for typed-decision models on Apple silicon; self-published.

Source: Show HN, 2026-12-02 16:33 UTC — https://github.com/madelinecameron/constellation
Source: Show HN, 2026-12-02 14:55 UTC — https://github.com/sqwishai/ippon/

---

## AI security and governance

**Sanders declares AI a national emergency; calls for advanced-AI pause and superintelligence ban**
*Event date: 2026-12-02 (formal announcement ~11:23 AM ET; Axios scoop of prepared remarks earlier)*

Sen. Bernie Sanders (I-Vt.) said on X and on the Senate floor Wednesday that "artificial intelligence poses an unprecedented threat to our economy, our society and the future of humanity," calling AI a national emergency and demanding a pause on advanced AI plus a ban on superintelligence. Prepared remarks shared first with Axios cite Geoffrey Hinton and Yoshua Bengio on extinction risk and name Dario Amodei, Elon Musk, Alexandr Wang and Paul Christiano among industry figures who warn about loss of control. He intends to reintroduce the Ban Artificial Superintelligence Act in 2027 — an immediate development pause until a cabinet-level federal regulator exists, with up to 20-year sentences and corporate dissolution for violations — and frame it for the 2028 field. He also points to midterm voters' discontent with AI and data centers.

**Why it matters:** This moves the existential-risk argument from lab essays and safety institutes into a named legislative vehicle with a 2028 electoral audience. Combined with the AI-data-center moratorium plank, it gives progressives a coherent AI platform that any 2028 candidate must answer.

Source: "Bernie Sanders To Demand Immediate Pause On Advanced AI Development," Daily Caller News Foundation, 2026-12-02 11:23 AM ET — https://dailycallernewsfoundation.org/2026/12/02/bernie-sanders-to-demand-immediate-pause-on-ai-development/
Source: "Exclusive: Bernie Sanders to declare AI a national emergency," Axios, 2026-12-02 — https://www.axios.com/2026/12/02/bernie-sanders-ai-national-emergency
Source: "Sanders Plans Senate Speech Declaring AI a National Emergency," Unite.AI, 2026-12-02 — https://www.unite.ai/sanders-plans-senate-speech-declaring-ai-a-national-emergency/

**Instagram makes unlabeled realistic AI content ineligible for recommendations**
*Event date: 2026-12-02 (official creators blog, "starting today"; in-window per AIBriefs index)*

Instagram began rolling out a policy under which AI-generated content that a reasonable person could mistake for a real photo, video or audio recording must carry a label or lose recommendation eligibility. Photorealistic images are newly added to the existing video/audio disclosure requirement; minor edits and clearly stylized or animated content are exempt. Creators whose systems-detectable unlabeled posts are limited can self-disclose or request review; repeat offenders can lose recommendations for the whole profile. Instagram also added a pre-publish AI-signal notice in the Instagram and Edits apps and a "camera capture" label for media it can confirm came from a camera — while conceding its detection "isn't perfect" and can miss content.

**Why it matters:** This is enforcement with a distribution penalty rather than a takedown, and it makes C2PA/IPTC signals operationally relevant to any content pipeline. The admitted detection error rate makes the review path a real due-process question for creators.

Source: "Evolving Our Approach to Labeling AI-Generated Content on Instagram," Instagram for Creators, 2026-12-02 — https://creators.instagram.com/blog/evolving-our-approach-to-labeling-ai-generated-content
Source: "Instagram will stop recommending unlabelled realistic AI posts," TNW, 2026-12-02 16:21 UTC — https://thenextweb.com/news/instagram-ai-label-realistic-images-recommendations

**Also noted — Google commits $17B to Columbia County, Georgia data-center campus (11:52 AM EST):** 450 long-term jobs, 3,358-acre site under construction, $15M in Georgia energy-impact funding, 2,700 new electrical apprentices by 2030 and a pledge to pay 100% of its power and infrastructure costs; the county frames it as a path to eliminating homestead property tax, and an environmental group has asked federal regulators to reject the wetlands permit. The August MOU and July power commitments predate the announcement.

Source: "Google's $17B data center: 450 jobs, tax relief plan, power bill pledge," WRDW, 2026-12-02 11:52 AM EST — https://www.wrdw.com/2026/12/02/google-announces-new-investments-columbia-county-tied-17b-data-center/

---

## Just missed the window

- Superlog **Photon 1.0**, a 44M-parameter Apache-2.0 open-weights log-anomaly model (33M encoder + 11M base layers) that runs on one CPU core at 10 ms/new pattern and matched Claude Opus at 0.989 F1 across four supercomputers it had never seen — blog dated 2026-12-01, outside this window. *(Footnoted once; will not repeat.)* https://superlog.sh/blog/introducing-photon
- Zellige AI **BasinKV**, in-window HN attention but a 2026-11-30 publication: drop-in sparse KV offload to RAM/NVMe for llama.cpp/SGLang/vLLM claiming 256K context on a 24 GB L4 (67.1 tok/s, 84.75 MiB GPU KV) and 2.29x decode at 128K on A100. Out of window; not footnoted. https://zellige.ai/research/basinkv-launch

## Coverage notes

- **Verified items this run: 4 leads + 1 update + 5 also-noted/short items** (counting each distinct event once; the two engine roundups and the MCP/Show-HN lines are also-noted bundles, not leads). Zero open-weight model releases were first disclosed in-window — the open-weight side of the day was re:Invent's Ergo (12-01 17:00 fire, already reported) and community quants under `Amazon-FMR/Ergo-bf16`. Short 5-hour window; no padding.
- **Ledger dedupe: ~14 candidates suppressed** as already reported or already-footnoted — Amazon Ergo, Apple's 481 trade secrets, Amodei's five principles, CellGemma, OpenAI's $20B round struggle, Huang's House testimony/chip-diversion admission, GLM-5.4 API opening, Sones, EU Art. 50 marking deadline, troupekit, NEXCOL/Global Affairs breach, Cerebras+NVIDIA disaggregated inference (already a `missed:` footnote), Project C2 and the Reuters "overwhelmed cyber firms" survey. Re-coverage of re:Invent items did not pull them back in.
- **Dead ends (two-strike):** Reuters' Georgia-DC page failed to fetch; WRDW and Unite.ai syndicated copies supplied the in-window 11:52 AM EST anchor. Instagram's policy had no on-page clock time; the official Dec 2 post and the AIBriefs in-window index establish placement. Web search intermittently rate-limited; community lanes (HN Algolia by-date, 48 in-window stories parsed) and the Business Wire/HN/ABR indexes carried discovery.
- **No index was fully down.** Web search rate-limited intermittently; the HN river carried several self-published tools that were checked but not promoted to leads.
