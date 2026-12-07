# AI News Briefing — Monday, December 7, 2026 (5:00 PM EST fire)

Window: 2026-12-07 12:00 → 17:00 EST (previous fire → now). New items only; deduped against the reported.md ledger.

**TL;DR**
- NVIDIA published open weights for Halos Safety Reasoner, a 9.4B Qwen3.5-9B-based vision-language model that reviews recorded driving simulations for at-fault collisions and road departures — the first open-weight model card from NVIDIA's Halos functional-safety stack.
- Subquadratic's SubQ Snap 1.3 took #1 on the Artificial Analysis Decision Index (77) at 136 ms/task, raising per-call limits 16x on questions and ~10x on options.
- TechCrunch reported DeepSeek said it used technology subject to a non-public agreement between Nvidia and Chinese regulators (tied to the $6.9B Mellanox approval) to train a frontier LLM in 2024 — putting the deal back under scrutiny. (Full-text retrieval blocked; details per search snippets + category listing + syndicated summary, flagged below.)
- Suno announced a human-involvement label and "Liner Notes" links as streaming platforms harden stances against fully-AI music.
- Engines: llama.cpp shipped six in-window builds (CUDA sparse-FA decode for q8_0 KV, Metal F8_E4M3 optimizations); vLLM 17 merges; SGLang 13 merges; Ollama quiet.

## Models and local inference

**NVIDIA publishes Halos Safety Reasoner open weights** — December 7, 2026

NVIDIA made Halos Safety Reasoner downloadable on Hugging Face on December 7 (model card release date 12/07/2026; repo last-modified 14:47 ET). The 9.4B-parameter image-text-to-text model is a fine-tune of Qwen3.5-9B (27-layer vision encoder + 32-layer language decoder) under OpenMDW-1.1, and it reviews recorded driving simulations offline: for each rollout it issues a verdict — confirmed / uncertain / not_observed — on at-fault collision and off-road departure, plus an explanation citing inspectable evidence IDs. On 7,381 closed-loop NuRec simulation runs drawn from San Francisco, Dallas, and Munich driving logs it reached 71.05% macro-F1 on at-fault collision and 79.81% on offroad (75.43% average); in a 758-rollout human-review comparison, pairing the model with existing simulator flags caught one additional confirmed collision and sent 15 more runs to reviewers (RuntimeWire: 145 of 155 confirmed events). NVIDIA tested on an H100 80GB (Transformers example) and an RTX A6000 48GB (vLLM 0.19.1 BF16 serving). Training inventory: 137,265 simulated event records in the final stage across 3.53M camera/BEV image occurrences.

Why it matters: this is the first open-weight model from NVIDIA's Halos functional-safety stack — the same stack gating its AV and robotics deployments — handing simulation teams an inspectable triage reviewer instead of a black box. The evidence-citation design (verdicts must cite frame IDs and measurements a reviewer can check) is a template for auditable safety AI.

NVIDIA's own desktop reference was a 48GB RTX A6000.

Sources:
- nvidia/Halos-Safety-Reasoner · Hugging Face model card, release date December 7, 2026 (repo last-modified 14:47 ET) — https://huggingface.co/nvidia/Halos-Safety-Reasoner
- RuntimeWire, "NVIDIA's model adds 15 referrals to catch one extra simulated collision," December 7, 2026, 4:41 PM ET — https://runtimewire.com/article/nvidia-s-open-weight-crash-reviewer-finds-one-extra-collision-for-15-extra

**Subquadratic's SubQ Snap 1.3 tops the Artificial Analysis Decision Index** — December 7, 2026

Subquadratic released Snap 1.3 on December 7, scoring 77 on AA's independent Decision Index v2.1 — up four points from Snap 1.2 (November 11) and one point ahead of Liquid AI's d1.3-ultra and Base Labs' Bison 31B (both 76) — at 136 ms per task, ~18% faster than Snap 1.2 (166 ms) and the fastest model on the chart scoring above 70. Per-call limits jumped: questions 16→256 (16x), options 255→2,500 (~10x), images 4→16 (4x), so one request can rank a full candidate set or check a contract against 100 criteria without splitting across calls. A new post-training calibration stage cut KL divergence to the true posterior to 0.071 across 385 synthetic decision problems (vs 0.101 for d1.3-ultra, 0.081 for Jev 1.14). JevBench: 90.48 (tying d1.3-ultra, ahead of Jev 1.14's 87.88); Enterprise-16 average 75.7. Pricing stays $0.04/M text input, output free, $0.08/M image input; 384K context; free for seven days via subq.ai. Weights are not published — closed, API-only, running on Subquadratic's proprietary Subquadratic Sparse Attention (linear-scaling SSA).

Why it matters: decision models are the routing layer inside agent stacks — which tool to call, which request escalates — and Snap 1.3 moved accuracy and speed axes at once, compressing the moat around fast cheap routing. The 2,500-option single-call limit removes the shortlist bottleneck that forced ranked-candidate systems (search reranking, tool selection, ad placement) to truncate candidates before scoring.

Sources:
- Subquadratic, "SubQ Snap 1.3: A New Pareto Frontier for Decision Models," December 7, 2026 — https://subq.ai/subq-snap-1-3
- CryptoBriefing, "Subquadratic's SubQ Snap 1.3 tops Artificial Analysis Decision Index," December 7, 2026, 12:46 PM ET — https://cryptobriefing.com/subquadratic-subq-snap-1-3-decision-index/

 SGLang merged 13 (MegaMoE RMSNorm fusion for K3.1/M3.1 #55423, diffusion FP8 W8A8 projections for sm89+ #53802). Codex shipped rust-v0.176.0-alpha.36 (3:20 PM ET, no release notes). Ollama quiet — v0.40.22-rc0 remains latest.

## Agent tools

**OneAlert: open-source AI SOC for OT/ICS (also noted, self-published)** — surfaced on HN December 7, 4:16 PM ET

OneAlert is an MIT-licensed open-source "AI blue team" for industrial networks: six specialized agents (detect, triage, hunt, response, purple, compliance) over Suricata/Zeek ingestion, with MITRE ATT&CK mapping, natural-language threat hunting that emits Sigma rules, and governed response — five autonomy levels with human approval gates enforced on Purdue Level 0–3 OT assets. The provider-agnostic AI runtime supports Ollama/vLLM, so it can operate fully local. Self-published (3 HN points); repo claims 1,090+ tests and a live demo with a water-treatment-plant attack scenario.

Why it matters: governed-autonomy patterns (approval gates, agent ledgers, OT safety constraints) are the template the agent-security category is converging on — and local-model support makes it viable for air-gapped OT environments where cloud SOC services can't go.

Source:
- GitHub mangod12/OneAlert (fetched December 7) + HN story 50800779, December 7, 2026, 4:16 PM ET — https://github.com/mangod12/OneAlert

## AI security and governance

**TechCrunch: Nvidia's non-public Beijing agreement helped Chinese labs catch up** — December 7, 2026 (retrieval caveat below)

TechCrunch's Tim Fernholz reported that DeepSeek said it used technology subject to a secret deal between Nvidia and the Chinese government to train a frontier LLM in 2024. Per the syndicated summary, the non-public terms Nvidia accepted to win Chinese approval for its $6.9B Mellanox acquisition may have helped DeepSeek and other Chinese labs work around U.S. export controls; the story resurfaced after Jensen Huang told lawmakers the arrangement was "not a secret — it's a non-public agreement," putting the deal back under scrutiny.

Why it matters: if the full reporting holds, vendor-side technology transfer channeled through regulatory approvals is exactly what Congress's current Nvidia hearings are circling (House committee transcripts, the Megaspeed/Alice Huang probes), and it complicates the "non-public agreement" defense.

Caveat: TechCrunch blocked automated full-text retrieval (two attempts, two-strike rule); details above come from search snippets, the fetched TechCrunch AI category listing (article posted late afternoon December 7, near the window boundary), and a syndicated summary. Read the full article before acting on specifics.

Sources:
- TechCrunch, "Nvidia's secret deal with Beijing regulators helped Chinese AI labs catch up," Tim Fernholz, December 7, 2026 — https://techcrunch.com/2026/12/07/nvidias-secret-deal-with-beijing-regulators-helped-chinese-ai-labs-catch-up/
- zglg.work summary (retrieval timed out; snippet only), December 7, 2026 — https://zglg.work/en/ai/news/2026-12-07-nvidia-s-non-public-beijing-deal-and-how-chinese-ai-labs-caught-up

**Suno introduces human-involvement label and "Linear Notes"** — December 7, 2026

Suno announced Monday it will label tracks by human involvement: songs created with multiple prompts count as having human involvement even if the music is fully AI-generated, while single-prompt tracks will carry a low-effort disclosure. Co-founder/CEO Mikey Shulman said Suno agrees with YouTube's decision to demonetize fully-AI tracks and that "a simple disclosure should be required" for single-prompt songs. A companion "Linear Notes" feature gives read-only links users can share with platforms, labels, or collaborators, though acceptance isn't guaranteed. More than 80% of Suno tracks already use Custom Mode (lyrics/style/title fields). Context: Tidal said it would remove AI music, claiming 94% of such tracks came from Suno; Bandcamp and iHeartRadio have banned AI music; Deezer is building a filter; Suno has watermarking since August after a string of lawsuits.

Why it matters: provenance labeling is becoming the negotiation surface between AI-music platforms and streaming services — Suno is betting that "human-involved" granularity keeps it eligible where fully-AI tracks get demonetized or removed.

Sources:
- TechCrunch, "Suno wants to redefine what counts as AI-generated music with new label," Ivan Mehta, December 7, 2026 (fetched in full) — https://techcrunch.com/2026/12/07/suno-wants-to-redefine-what-counts-as-ai-generated-music-with-new-label/
- AIBriefs December 7 digest (corroboration) — https://aibriefs.news/ai-news-today

## Just missed the window

- OpenAI moved to dismiss the Tumbler Ridge school-shooting lawsuits, arguing no legal duty to warn law enforcement about the shooter's ChatGPT interactions — days after Judge Jacqueline Corley rejected its bid to seal the conversation logs. TechCrunch published late morning December 7 (~20 minutes pre-window); docket tracking dates the motion to Nov 18; no allegations have been proven in court. (missed: openai-tumbler-ridge-motion)

## Coverage notes

- Verified: 6 substantive items (3 leads — Halos Safety Reasoner, SubQ Snap 1.3, Nvidia/Beijing agreement; 1 item — Suno; 2 also-noted — engine builds bundle, OneAlert) + 1 just-missed footnote. Counting unit: one per underlying event; no updates to ledger events this run.
- Ledger dedupe suppressions: 7 candidates — NSA crypto-research pause re-coverage (ledger: joint-crypto-statement, Dec 5–6), Nvidia Teter transcript re-coverage (ledger: congress-Nvidia-hearings, Dec 4), Cohere Transcribe 2 re-coverage (ledger Dec 7 12:00), Amodei SB-1047 "mafia-style threats" re-coverage (ledger missed: amodei-global-pause-sb1047), Apple agent App Store (ledger missed: Dec 6), MiniMax M4 closed-source/encryption (ledger Dec 7 12:00), FBI agentic-attack PSA re-coverage (ledger Dec 5 17:00).
- Out-of-window rejects: EU AI Act probe preparation into OpenAI/Anthropic (Bloomberg Dec 4; TNW Dec 6 re-coverage) — not in ledger but predates window; Google "Commitment tuning" research blog (Dec 4); Tinker inference/training price cuts (X post relative timestamp suggests Dec 6 evening; unverifiable); Qwen-Audio-3.1-ASR Flash (Aliyun docs date it Nov 6; third-party calendar says Dec 7 — contradiction unresolved); Salesforce Agent Identity/Memory (Dec 3–5); JADEPUFFER autonomous-ransomware coverage (Dec 1). Linux kernel TCP-port hijack disclosure was in-window on HN front page (123 pts) but is not AI — out of scope.
- Dead ends: TechCrunch article full-text blocked (2 strikes; Nvidia/Beijing included on category-listing + snippet evidence with caveat); zglg.work summary timed out; CNBC Teter article 404; Reddit anonymous feed 404 on both lanes this fire (community lane covered via HN river instead); DDGS web_search intermittent "No results found" failures (~5 queries).
- Indexes/lanes used: BenchLM December release tracker, thehype.news release calendar, LimitDigest pricing guide, TechCrunch AI category, the-decoder homepage, aibriefs.news digest, aiagentstore weekly, HN Algolia in-window river (45 stories parsed), HuggingFace nvidia org API, GitHub releases + merged-PR search API (llama.cpp, vLLM, SGLang, Ollama, Codex, OpenClaw).