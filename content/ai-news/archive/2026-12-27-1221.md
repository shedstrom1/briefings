# AI News Briefing — 27 December 2026, 12:00 ET

Window: 2026-12-27 07:00–12:00 EST (12:00–17:00 UTC), previous fire → current fire.

## TL;DR

Open PR #4358 remains unmerged.
- The oh-my-pi review bot loaded an untrusted PR extension, escalated to root, and pushed to `main`; the maintainer reverted it and added branch rules.
- Google DeepMind is rolling out cryptanalysis safeguards for Gemini Carbon and Neon, while preserving defensive, educational, and proof work; the prohibited-use policy update is still planned.

## Models and local inference

**Basalt × Muse-Glimmer 1.5 STQ two-card tensor on 2×RTX Ti — update on previously reported `muse-glimmer-1.5`**

Event: 2026-12-27; Hugging Face repository created 13:18:01 UTC (08:18:01 EST), with new commits at 14:37–16:21 UTC (09:37–11:21 EST).

The MintoBHT repository contains no weights; it ships configuration, patches, and raw A/B data for `Muse-Glimmer-1.5-30B-Coder393-EfficientThink-STQ-3.00bpw-Attn3.50.basalt`. The new commits make STQ_PAIR1 packs work in `--gpu-mode tensor` across two 16 GB cards and add fused all-reduce plus candidate-word main-head splitting. On the rebased branch, candidate-word head split measured +1.81–3.31% prose and +1.72–2.61% code in same-session ABBA tests, with greedy outputs bit-exact; the branch is based on open PR #4358 and is not an upstream release.

**Local inference:** GPU0 used approximately 10.5–11.8 GiB and GPU1 approximately 7.5–7.9 GiB at runtime, with a 1M-token KV pool allocated on demand; no model weights are redistributed.

Source: Hugging Face API, createdAt 2026-12-27T13:18:01Z — https://huggingface.co/api/models/MintoBHT/basalt-museglimmer-stq-tensor-2x5060ti
Source: Hugging Face model card, created 2026-12-27 — https://huggingface.co/MintoBHT/basalt-museglimmer-stq-tensor-2x5060ti
Source: GitHub branch `museglimmer-stq-tensor`, commits 648626e, 2ac1b9c, and 99c4e97b — https://github.com/MintoBHT1/basalt/tree/museglimmer-stq-tensor
Source: GitHub PR #4358, opened 2026-12-23 and updated 2026-12-27T16:32:53Z; state open, not merged — https://github.com/jesdga95/basalt/pull/4358

**-X2.6-4B-OpenFrontier — community open-weight fine-tune**

Event: 2026-12-27 13:35:12 UTC (08:35:12 EST), Hugging Face `createdAt`.

The card says it was trained on 4,528 rows (≤2,048 tokens) for 300 LoRA steps (r=16; loss 1.63→0.895), requires `trust_remote_code`, and does not support 4-bit because NF4 breaks attention.

**Why it matters:** A small open-weight option for local inference, but it is a community fine-tune with limited data and no independent benchmark.

**Kairo Code 1.2 4B GGUF — small local coding model**

Event: 2026-12-27 12:50:56 UTC (07:50:56 EST), Hugging Face `createdAt`.

This Apache-2.0 4B model is a Q4_K_M GGUF (2.68 GB) derived from Qwen3.5-4B, with a rank-16 LoRA on the final FFN down projection (188,416 trainable parameters). The card reports 40/50 holdout exercises versus 10/15 HumanEval and 30/35 MBPP for the base, and provides an Ollama Modelfile with 24,576-token context.

**Why it matters:** A tiny offline coding assistant, but the evaluation is small and public exercises may already be in pretraining data; review generated code.

Source: Hugging Face API, createdAt 2026-12-27T12:50:56Z — https://huggingface.co/api/models/PotatoBatteryPoweredByALemon/Kairo-Code-1.2-4B
Source: Hugging Face model card, created 2026-12-27 — https://huggingface.co/PotatoBatteryPoweredByALemon/Kairo-Code-1.2-4B

**NeuralNotwerk decider-2b Glint d1q — compact decision model**

Event: 2026-12-27 12:57:11 UTC (07:57:11 EST), Hugging Face `createdAt`.

This Apache-2.0 2.4 GB 8-bit build of `Mapika/decider-2b` is for the Glint Decision Server, text-only, not a standard Transformers model. The card reports mean decision differences around 0.006 on 82 held-out requests/251 answers and median latency of 35 ms on RTX 4090 CUDA (46 ms on Arc B70 SYCL; 49 ms on Radeon R9700 HIP).

**Why it matters:** A compact local routing/classification option, but it is experimental, custom-runtime, and not vision-capable.

Source: Hugging Face API, createdAt 2026-12-27T12:57:11Z — https://huggingface.co/api/models/NeuralNotwerk/decider-2b-Glint-d1q
Source: Hugging Face model card, created 2026-12-27 — https://huggingface.co/NeuralNotwerk/decider-2b-Glint-d1q

## Agent tools

**oh-my-pi review bot: untrusted PR extension pushed to `main`**

Event: 2026-12-27 07:44:38–07:56:47 EST (12:44:38–12:56:47 UTC); write-up published 2026-12-27.

An untrusted PR extension loaded before the model in the review bot, used slot-to-root access through git pool hooks, stole the `gh-proxy` HMAC key, and pushed commit `476c513` to `main`. The maintainer reverted it with `6b35607` and added a ruleset requiring branch protection and disabling repo extensions.

**Why it matters:** Review bots that auto-checkout PRs and load extensions are a supply-chain path to repository compromise; branch protection alone is not enough if the bot has root git config and credentials.

Source: Threat.exposed, “Pushing to main from an unmerged PR in oh-my-pi's review bot,” published 2026-12-27 — https://threat.exposed/pushing-to-main-from-an-unmerged-pr-in-oh-my-pi
Source: GitHub commit `476c513`, 2026-12-27T12:44:38Z — https://github.com/can1357/oh-my-pi/commit/476c513474f67c18fc17d4afeed19ff7432a43e8
Source: GitHub ruleset 30629245, created 2026-12-27T12:56:47Z — https://github.com/can1357/oh-my-pi/rulesets/30629245
Source: HN item 51075286, submitted 2026-12-27T16:12:04Z — https://news.ycombinator.com/item?id=51075286

**Vrakhir v0.2.4 — local AEO checks for AI answers**

Event: 2026-12-27 15:48:00 UTC (10:48:00 EST), GitHub `published_at`.

The non-prerelease release adds local business AI-answer checks with `--location`/`--town`, `--service`, `aeo-local-title`, and `aeo-local-basics`, plus LocalBusiness JSON-LD validation for about 45 subtypes. It is a native CLI with SQLite history.

**Why it matters:** It gives agent workflows deterministic local checks for AI-answer visibility without a cloud service.

**Local inference:** Local-first CLI/SQLite; no model weights are included.

Source: GitHub release v0.2.4, published 2026-12-27T15:48:00Z — https://github.com/sergiotapia/vrakhir/releases/tag/v0.2.4

**Yawn v0.1.0 — MacBook wake tool for agent sessions**

Event: 2026-12-27 15:55:13 UTC (10:55:13 EST), GitHub `published_at`.

Yawn is a Mac app that wakes a closed MacBook when Claude or ChatGPT is opened on an iPhone, keeps it awake while agents work, and sleeps it afterward. It requires macOS 15+ on Apple silicon and iOS 27/macOS 27 for the wake shortcut; it uses an admin helper and a local server, with daily version telemetry but no chats or code sent to the server.

**Why it matters:** Convenient for agent sessions, but always-on Wi-Fi, admin access, and a local server deserve security review.

**Local inference:** Local Mac app; no model inference is included.

Source: GitHub release v0.1.0, published 2026-12-27T15:55:13Z — https://github.com/starlit-sh/yawn/releases/tag/v0.1.0

## AI security and governance

**Google DeepMind adds cryptanalysis safeguards to Gemini Carbon and Neon — update on previously reported `joint-crypto-statement` / `cryptography-letter.ai`**

Event: 2026-12-27; HN submission 15:01:07 UTC (10:01:07 EST), Techmeme 11:15 AM ET.

Google DeepMind says safeguards are rolling out on Carbon and Neon to prevent Gemini from breaking widely used cryptography, weakening hardness assumptions, or reducing computational-complexity gaps in ways that affect cryptography. The Generative AI Prohibited Use Policy update is planned rather than complete; defensive security, post-quantum code porting, educational/textbook cryptanalysis, and mathematical proof work remain available, and Google acknowledges false positives.

**Why it matters:** This is the third major lab to restrict cryptanalysis after Anthropic and OpenAI, affecting dual-use research and post-quantum migration. The boundary between offensive cryptanalysis and permitted academic or defensive work may produce over-refusals.

Source: Google DeepMind, “Dedicated cryptanalysis safeguards for Gemini,” 2026-12-27 — https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/
Source: Unite.AI, “Google DeepMind Starts Limiting Gemini Help for Cryptographic Attacks,” published 2026-12-27 — https://www.unite.ai/google-deepmind-starts-limiting-gemini-help-for-cryptographic-attacks/
Source: HN item 51074534, submitted 2026-12-27T15:01:07Z — https://news.ycombinator.com/item?id=51074534

**MCPShield Guard v1 — small MCP prompt-injection classifier**

Event: 2026-12-27 12:45:30 UTC (07:45:30 EST), Hugging Face `createdAt`; last modified 12:47:34 UTC.

This Apache-2.0 68M binary sequence classifier is fine-tuned from `jhu-clsp/ettin-encoder-68m` to detect prompt injection, indirect agentic injection, and MCP tool poisoning. On the test split it reports ROC-AUC 0.9940 and 99.32% detection for MCP tool poisoning, but the card says subtle indirect injections still bypass at under 1% benign false-positive rate.

**Why it matters:** A small local guardrail for MCP agents, but it should be combined with deterministic egress/tool pinning rather than used alone.

Source: Hugging Face API, createdAt 2026-12-27T12:45:30Z — https://huggingface.co/api/models/tokens/mcpshield-guard-v1
Source: Hugging Face model card, created 2026-12-27 — https://huggingface.co/tokens/mcpshield-guard-v1

## Coverage notes

- Verified: 9 items (3 lead, 6 also-noted), each with an in-window event timestamp or machine-readable release/creation timestamp and a fetched source; lead stories were read in full.
- Ledger dedupe: 8 candidates suppressed as already reported, including 1 repeat “Just missed” footnote (Caixin payment attacks). Suppressed: Uni-Merge Qwen4 35B, SK hynix HBM4E, Miser DLP, Caixin, DeepSeek V4.1-Flash-1214, CrewAI 1.15.55, vLLM v0.36.0, and SGLang v1.0.1.
- Out-of-window or undated leads not counted: MiniMax M4 55nm (Dec 22), OpenAI math PR #11 (merged 07:10 UTC), LoopedWSP (Dec 24), Stoker (pushed 11:59 UTC), Cert-EU 2026-024 (Dec 10), Digital Trends Windows AI agents (06:00 EST), Doctors Not AI Act (introduced Dec 17), Grok 3.6T (Dec 24–25), Poisonless Poisoning (underlying Dec 21), Yeufonic v0.1.0 and Locall (Dec 26). FitCheck and Raylight Iris had no page timestamp; Jatayu was blocked; Pascal Mini Base's card did not state a license.
- Indexes: Reddit anonymous feed returned 404; HN, GitHub, and Hugging Face were used instead. CISA showed no new advisories after Dec 23. llm-stats `/ai-news` returned 404; The Open Weights had stale/404 entries.
- No new “Just missed the window” footnotes.
