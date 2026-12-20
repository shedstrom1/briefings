# AI News Briefing: OpenAI Loan Squeeze, AI Bug Deluge, vLLM SM12x & Bob v1.0 (Dec 20, 2026 Noon ET)

**Window:** Sunday, December 20, 2026, 07:00 EST → 12:00 EST (`2026-12-20T12:00:00Z` → `2026-12-20T17:00:00Z`) · **New-items-only rolling brief**

## TL;DR

- **OpenAI lender squeeze tightens (update):** Following Wednesday's report of bank pushback on expanding its $5.2B revolver, the *Financial Times* (via Reuters and *The Decoder*) reports Sunday that lenders are pushing OpenAI toward **3-year loans instead of 5-year terms** and requiring full payoff by lease expiry.
- **AI bug reports turn valid — and overwhelm OSS maintainers:** *The Guardian* reports curl, Node.js/OpenJS, and HackerOne have moved past "AI slop" into a flood of real AI-found vulnerabilities ("exposure debt"): **90,000 valid HackerOne reports** in the trailing 12 months (+11% YoY), 45 in a single morning at curl, and a **7× jump** at Node.js.
- **Developer backlash to Anthropic escalates:** `LEXUGE/robotic` — nftables and Cloudflare WAF blocklists targeting Anthropic ASNs and crawler IPs — surged to **#1 on Hacker News (934 pts, 399 comments)** in direct response to Anthropic's Dec 18 pretraining-research block.
- **Agent tooling & hardening:** **`Bndrwe/bob` v1.0** shipped a 1.12 MB zero-dependency 3D/path-tracing engine for AI agents written in Anthropic's Rattle language, while **Pydantic AI** landed `with_authority()` tool gating (`#18471`) and non-retried unknown-outcome handling (`#18818`). **No new closed- or open-weight frontier model launches** occurred in this quiet Sunday morning window.

---

## Models and local inference

**1. vLLM switches SM12x defaults to Humming kernels and adds RTX 4090 to Muse-Glimmer-1.5-30B NVFP4 (mixed new + update)**
*Event date: 2026-12-20 (`12:44Z–16:52Z` / 07:44–11:52 EST) · Partial update on ledger `update:muse-glimmer-1.5` (2026-12-20 AM)*

Thirteen commits landed on `vllm-project/vllm` inside the 5-hour window, led by two SM12x kernel-selection shifts and an Ada consumer recipe addition. Separately, PR `#71093` moves `--moe-backend auto` on SM12x from Marlin to **Humming** for `gpt-oss` MXFP4 MoE (GB10 `gpt-oss-20b`, CUDA 13, `humming-kernels 0.1.19`, locked 2000 MHz: **prefill −8% at 512 tokens, −12% at 2048 tokens; decode +1.5% at bs=1 and +3–4% at bs=8; GSM8K 0.895 → 0.900**), and PR `#65676` prefers Humming over Marlin for int4 symmetric group-128 mixed-precision linear layers on SM12x (RTX PRO 6000 SM120: **11–17% lower prefill time, 1.6–3.5% faster decode** on Qwen3.5-4B and Qwen3.8-27B; GB10 SM121: **14.7% / 13.3% lower 4K/16K prefill latency** on 4B, neutral-to-slightly-faster decode). The same wave also landed direct-filesystem KV `BlockStored` event publishing (`#75986`), cascading-prefix KV drain fixes (`#75630`, `#75972`, `#75956`), encoder data parallelism for Pixtral and Mistral 3+ (`#71968`), and Moondream3 `mm_device_do_normalize` (`#75516`).

- **Why it matters:** Humming's move ahead of Marlin in `--moe-backend auto` makes double-digit prefill reductions the zero-flag default on SM12x Blackwell hardware — with the explicit caveat from `#65676` that Humming outputs are **not bit-identical across runs**, unlike Marlin, which matters for regression-pinned evals.
- **Source:** vLLM PR `#75957` (merged `2026-12-20T13:48:40Z`) — https://github.com/vllm-project/vllm/pull/75957
- **Source:** vLLM PR `#71093` (merged `2026-12-20T13:48:20Z`) — https://github.com/vllm-project/vllm/pull/71093
- **Source:** vLLM PR `#65676` (merged `2026-12-20T12:47:21Z`) — https://github.com/vllm-project/vllm/pull/65676
- **Source:** vLLM PRs `#75986` (`16:52:50Z`), `#75630` (`16:39:49Z`), `#71968` (`13:12:22Z`), `#75516` (`14:31:58Z`) — https://github.com/vllm-project/vllm/pull/75986 · https://github.com/vllm-project/vllm/pull/75630 · https://github.com/vllm-project/vllm/pull/71968 · https://github.com/vllm-project/vllm/pull/75516

**2. llama.cpp merges CUDA MMQ `IQ2_XS` → `Q8_0` re-quantization on load (up to +17.95% prefill)**
*Event date: 2026-12-20 (`12:14Z–16:58Z` / 07:14–11:58 EST)*

`ggml-org/llama.cpp` merged three commits in-window (five automated CI-bot prereleases `b13544–b13548` excluded as versioned releases). Headlining is PR `#35243`, which re-quantizes 16-value `IQ2_XS` blocks to 32-value `Q8_0` blocks on load for the CUDA MMQ kernel to unlock faster dot products at negligible quality cost (KLD vs. FP16 `0.576342` → `0.578906`; "same top-p" `68.027%` → `68.015%`). On `llama 8B IQ2_XS` (`2.3125 bpw`, `pp2048`), the author reports **RTX 3090** (locked 1200 MHz) gains of **+2.17% (bs=32), +7.15% (bs=64), +13.08% (bs=128), +17.95% (bs=256), and +9.60% (bs=512)** (with −0.46% at bs=16), and **RTX 4090** (locked 2310 MHz) gains of **+16.37% (bs=16), +7.55% (bs=32), +4.35% (bs=64), and +9.7%+ (bs=128)**. Supporting merges added `__launch_bounds__` to `rms_norm_f32` (`#34667`, fixing register-limit launch failures on `sm_50` cards like Tesla M10) and switched GPT-NeoX to default `GELU_ERF` while persisting hidden-activation metadata (`#33441`).

- **Why it matters:** Aggressive 2-bit quants (`IQ2_XS`) are the main route for cramming large MoE/dense models onto single consumer cards; absorbing a one-time load conversion to `Q8_0` removes a persistent prefill/batching tax with effectively flat KLD.
- **Source:** llama.cpp PR `#35243` (merged `2026-12-20T13:02:20Z`) — https://github.com/ggml-org/llama.cpp/pull/35243
- **Source:** llama.cpp PRs `#34667` (`12:14:35Z`) & `#33441` (`16:58:54Z`) — https://github.com/ggml-org/llama.cpp/pull/34667 · https://github.com/ggml-org/llama.cpp/pull/33441

---

## Agent tools

**3. Bob v1.0 ships as a 1.12 MB zero-dependency 3D/path-tracing engine for AI agents — written in Anthropic's Rattle**
*Event date: 2026-12-20 (`16:07:01Z` / 11:07 EST)*

`Bndrwe/bob` (MIT, 2,196 stars) reached **v1.0**, shipping a single static 64-bit Linux binary (**1,121,888 bytes**, zero runtime dependencies; Docker/QEMU on macOS and WSL on Windows) accessible via shell or **MCP server**. Bob gives coding agents a compact ~1,000-token scripting language (`bob spec`) paired with deterministic mesh diagnostics (watertightness, non-manifold edges, genus, bounding box, near-touch warnings) and exports GLB, STL, OBJ, PNG, GIF, and Y4M; **v1.0** adds ~25% faster path tracing (**63.2 s vs 84.7 s** across 24 example scenes, byte-identical output), **0.05 s vs 184 s** beveling on a 4-hole plate, OBJ/STL import (`#42`), Blender 5 physical-sky import (`#70`), and Windows MCP timeout/cancel test fixes (`#57`). Notably, Bob is built entirely in **Anthropic's formally verified Rattle language** (`.rt`), proving operators, indexes, casts, and float ops safe under `bazel build //:bob_proved` plus proved closed-solid and GLB-container contracts in `kernel/`. On the author's 31-part benchmark set (small parts dominated by Blender's 413 ms cold start vs. Bob's 0.95 ms), whole runs averaged 192× faster than Blender 4.0.2 and ~7× faster on a 62-mesh scene.

- **Why it matters:** Two trends converge here: **agent-native tool design** (token-compact specs plus structured self-repair checks instead of verbose `bpy` boilerplate) and one of the first high-profile, production-sized open-source artifacts shipped in Anthropic's newly released Rattle verification language — even as Rattle itself remains an unaudited research preview.
- **Source:** GitHub release `Bndrwe/bob v1.0` (`2026-12-20T16:07:01Z`) — https://github.com/Bndrwe/bob/releases/tag/v1.0
- **Source:** `Bndrwe/bob` repository & benchmarks — https://github.com/Bndrwe/bob

**4. Pydantic AI lowers capability tool authority behind a gate tool (`#18471`) and stops auto-retrying crashed tool calls (`#18818`)**
*Event date: 2026-12-20 (`16:44Z–16:45Z` / 11:44–11:45 EST)*

Two breaking-safety PRs landed in `pydantic/pydantic-ai` (`main`, targeting 1.0) within a minute of each other. PR **`#18471`** extends `with_authority()` so that *every* capability below `'operator'` authority — not just MCP capabilities — exposes its tool definitions, descriptions, and schemas through a single gate tool as **framed data** rather than native application-voice tool definitions (closing the `CodeMode` catalog leak noted in `#18184`; warning: capabilities that repurpose `authority` for unrelated values like a login URL will now be downgraded to `'none'`). PR **`#18818`** fixes Pax session recovery when a turn fails, cancels, or crashes mid-tool: in-flight calls without a recorded outcome are now stamped **`Outcome unknown, not run again`** rather than silently re-executing side-effecting actions, surfacing recorded `tool_effects` where available and prompting the user to inspect external effects first.

- **Why it matters:** Both changes tighten real production agent failure modes — **prompt-authority confusion** (untrusted tool schemas masquerading as developer instructions) and **duplicate side effects** on crashed or interrupted tool runs.
- **Source:** Pydantic AI PR `#18471` (merged `2026-12-20T16:45:52Z`) — https://github.com/pydantic/pydantic-ai/pull/18471
- **Source:** Pydantic AI PR `#18818` (merged `2026-12-20T16:44:22Z`) — https://github.com/pydantic/pydantic-ai/pull/18818

---

## AI security and governance

**5. OpenAI faces harsher lender demands — 3-year loans and lease-expiry payoffs, FT reports (Update on `openai-revolver-resistance`)**
*Event date: 2026-12-20 (Reuters published ~07:00 EST, updated ~08:00 EST; *The Decoder* `16:03:37Z` / 11:03 EST) · Update on ledger `openai-revolver-resistance` (2026-12-16)*

Citing people familiar with the matter, the *Financial Times* reported Sunday that OpenAI's lenders are tightening credit terms beyond Wednesday's reported pushback on expanding its $5.2B revolving credit facility. In ongoing talks, **lenders want 3-year loan maturities instead of the usual 5 years** and are demanding that private debt be **repaid in full before OpenAI's data-center leases expire**. Without a credit rating from a major agency, OpenAI remains locked out of public corporate bond markets and faces costlier private debt as *The Information* projects **$45B in 2026 cash burn and $40B in 2027**; one investor told the FT, *"They're in a spot where they either have to show revenue growth inflection, or they have to sell compute capacity. … The current state can't continue."* The FT also reports Broadcom is putting up most of the tens of billions financing OpenAI's custom Jalapeño chip, while OpenAI reportedly targets a spring 2027 IPO after raising ~$11B at a $1.25T valuation last month.

- **Why it matters:** Shorter maturities matched to lease life shift GPU-depreciation and AI-capex refinancing risk straight back onto OpenAI ahead of its planned IPO — contrasting sharply with Anthropic's public-market balance sheet — and signal credit markets are actively repricing frontier-lab cash burn even after hyperscaler rallies. (Note: Reuters states it could not independently verify the FT report.)
- **Source:** Reuters (`2026-12-20`, ~07:00 EST / updated ~08:00 EST) — https://www.reuters.com/business/finance/openai-faces-harsher-demands-lenders-ft-reports-2026-12-20/
- **Source:** *The Decoder* (`2026-12-20T16:03:37Z` / 11:03 EST, citing FT) — https://the-decoder.com/nervous-lenders-are-reportedly-closing-the-door-on-five-year-loans-for-openai/

**6. AI-generated *valid* bug reports overwhelm open-source maintainers, creating mounting "exposure debt"**
*Event date: 2026-12-20 (Guardian report dated Dec 20; HN surfaced `15:30:00Z` / 10:30 EST)*

An investigative report in *The Guardian* documents an inflection in AI-driven vulnerability reporting: since roughly February 2026, models stopped producing mostly hallucinated "slop" and began generating **real, valid vulnerability reports** on top of ongoing low-quality noise — far harder for maintainers to triage away. curl lead maintainer Daniel Stenberg said his project received **45 new reports in a single morning** (~four work-weeks of triage at four hours each), while **HackerOne CEO Kara Sprague** reported an all-time high of **90,000 valid reports** over the trailing 12 months (**+11% YoY, +33% since 2021**) and coined **"exposure debt"** for the resulting backlog of known-but-unfixed flaws. OpenJS Foundation ED Robin Bender Ginn said Node.js security reports rose **7×** with no team growth; Nextcloud scrapped monetary bounties, Google raised top-tier bars in March and temporarily paused OSS product-vuln rewards on October 1, and Linux security rules now treat AI-found bugs as already public. OpenJS has started splitting partner contributions between bounty payouts and maintainers directly, as Node.js TSC chair Matteo Collina questioned the viability of paying $1,000 bounties for bugs found with ~$200 in tokens.

- **Why it matters:** Asymmetric discovery speed (cheap tokens finding real bugs faster than small maintainer teams can patch and test them) threatens the entire OSS security supply chain that enterprise and AI stacks sit on — pushing bounty economics toward maintainer funding rather than pure researcher payouts. *(Single investigative source; exact Guardian publish hour not exposed in page metadata.)*
- **Source:** *The Guardian* (`2026-12-20`, Joe Marshall) — https://www.theguardian.com/us-news/2026/dec/20/ai-cybersecurity-bug-bounty-hunters

**7. `LEXUGE/robotic` — one-step Anthropic network/crawler blocker — hits #1 on Hacker News amid pretraining-block backlash**
*Event date: 2026-12-20 (GitHub repo created `11:23:33Z`, HN posted `12:37:23Z` / 07:37 EST, `init` commit `13:08:26Z` / 08:08 EST, update `15:59:18Z` / 10:59 EST)*

A new GitHub repo, **`LEXUGE/robotic`** (315 stars, unlicensed), surged to **#1 on Hacker News** Sunday morning (**934 points, 399 comments**) with turnkey `nftables` (`inet block_anthropic`) and Cloudflare WAF/custom IP-list rules blocking registered Anthropic ASNs and published crawler/service addresses (`data/ips.txt`, `data/update.py`). The README explicitly links `the-shop/mitnc` (reported Dec 19) and Anthropic's Dec 18 pretraining-research restriction announcement (`anthropic-safeguards-pretraining-block`, reported Dec 19), arguing builders should not supply code, benchmarks, or prose to a lab that blocks public LLM R&D while keeping internal models uncapped. HN commenters noted an operational caveat — ASN-level blocks also drop user-initiated fetches rather than just training crawlers — while separate Sunday backlash included a viral George Hotz post (*"It's already too late"*, HN `16:41Z`, 32 pts) attacking the restrictions as "pulling up the ladder."

- **Why it matters:** Technical enforcement (ASN/WAF blocklists) and retaliatory licenses (`MITNC-1.0`, draft `MIT-AIR-1.0`) signal developer sentiment toward closed frontier labs is hardening from criticism into active infrastructure friction — especially over perceived asymmetric access to AI-assisted research.
- **Source:** `LEXUGE/robotic` (`2026-12-20`, init `13:08:26Z`) — https://github.com/LEXUGE/robotic
- **Source:** Hacker News discussion (`id=50976255`, `2026-12-20T12:37:23Z`) — https://news.ycombinator.com/item?id=50976255
- **Source:** Related in-window commentary: George Hotz (`2026-12-20`) — https://geohot.github.io//blog/jekyll/update/2026/12/20/its-already-too-late.html

---

## Also noted

- **SGLang (7 in-window commits, no release):** `#57453` (`15:12Z`) upgrades Rust frontend Dynamo crates (`dynamo-parsers 13.1.1`, `dynamo-protocols 12.0.0`, `dynamo-renderer 11.4.0`, `dynamo-tokenizers 4.5.1`); `#59736` (`14:22Z`) fixes overlapped PD-decode retraction silently corrupting recurrent state (verified on 2×H200 Mooncake); `#59895` (`16:31Z`) removes 6,300 copy kernels in SenseNova CFG (−1.24% E2E latency, byte-identical PNGs). — https://github.com/sgl-project/sglang/pull/57453 · https://github.com/sgl-project/sglang/pull/59736 · https://github.com/sgl-project/sglang/pull/59895
- **OpenClaw, Hermes Agent, OpenCode, crewAI, LiteLLM & Transformers (no versioned releases):** OpenClaw (66 commits) merged `#228814` (`16:39Z`), extending `before_message_write` redaction plugins to cover hidden runtime context and custom-message metadata (preventing ID persistence across reopen); Hermes Agent (25 commits, `14:58–14:59Z`) added opt-in `recall_scope` and private `/usage`/`/billing`/`/topup` gating in shared chats plus fail-closed `ConfigBackendUnavailable` handling; OpenCode (56 commits) continued desktop/web perf work and added MiniMax H3 Video/Image Console docs (`#73982`, `16:50Z`); crewAI merged an in-house OTLP span encoder (`#11068`, `16:12Z`); LiteLLM fixed `/model_group/info` serving on non-string `model_info.mode` (`#60059`, `16:52Z`); Transformers fixed double-applied manual logits processors (`#52253`, `15:03Z`). — https://github.com/openclaw/openclaw/pull/228814 · https://github.com/anomalyco/opencode/pull/73982 · https://github.com/crewAIInc/crewAI/commit/642b1ad6 · https://github.com/BerriAI/litellm/commit/23ec221e · https://github.com/huggingface/transformers/commit/47bceb7b
- **`LostBee/agent-guard` v0.1.1 (MIT, self-published, created `13:28Z`, released `15:08Z`):** Offline zero-dependency Node CLI, pre-commit hook, and GitHub Action scanning/remediating plaintext secrets in `.claude/`, `.cursor/`, `.codex/`, `.windsurf/`, MCP configs, `.env`, and shell history (1 star at check time). — https://github.com/LostBee/agent-guard
- **`MIT-AIR-1.0` draft license gist (`16:56Z` / 11:56 EST, HN `16:58Z`):** Community-posted "MIT-AI Reciprocal License" requiring models trained on covered software to publish weights, model code, and data provenance; author explicitly notes it was drafted by an LLM and unreviewed by lawyers. — https://gist.github.com/wieslawsoltes/251d7746bb105432e9726fcc0a413c9c

---

## Just missed the window

*(First-time footnotes only — events whose original publication or release predates `2026-12-20 07:00 EST`.)*

- ***Washington Post*–Ipsos AI crisis poll** (`2026-12-20`, ~06:00 EST; Dec 4–8 survey, n=2,473, MoE ±2pp; via syndicated DNYUZ full read): ~7 in 10 Americans worry AI will cause a major U.S. crisis within a year (25% "very worried"), 68% say Washington isn't regulating enough, and **53%** view AI negatively for society (down from 57% in Oct — note AI Weekly's summary headline misstated 57%). — https://www.washingtonpost.com/technology/2026/12/20/most-americans-fear-ai-will-cause-major-crisis-want-regulation/ · https://www.dnyuz.com/2026/12/20/most-americans-fear-ai-will-cause-a-major-crisis-in-the-next-year-poll-finds/
- ***Fortune*: local opposition halts 62% of paused U.S. data centers** (`2026-12-20`, 06:00 EST; cites Dec 3/4 Modo Energy dataset): 603 restrictions across 445 U.S. counties (534 in 2026, per Oslo researcher Jason Miklian); 232 paused/canceled/withdrawn projects (≥66 GW, Jan–Nov 2026) — 62% local opposition/moratoria vs. 3% power constraints (87% pre-zoning). — https://fortune.com/2026/12/20/the-race-to-build-ai-is-turning-into-a-race-to-keep-it-in-check/ · https://modoenergy.com/research/en/us-data-center-cancellations-local-opposition-2026
- **Bun v1.5 AOT compiler GA** (`bun-v1.5.0` released `2026-12-18T22:02:22Z`; *The New Stack* Dec 20 09:58 AM): `bun compile` ahead-of-time native compiler behind Claude Code v2.1.339's 40% memory/CPU cut, 20% faster startup, and 22% smaller binary; also integrated `bun check`/`lint`/`fmt` and 16 C/C++ libraries replaced in Rust. — https://bun.com/blog/bun-v1.5 · https://thenewstack.io/bun-javascript-aot-compiler/
- **AMD runs DeepSeek-V4.1-Flash-1214 on 192 GB Ryzen AI Max+ PRO 495** (AMD blog `2026-12-18`; Tom's Hardware Dec 20 07:50 EST pickup): Unsloth `IQ2_XXS` (>170 GB unified RAM + 135 GB NVMe Engram table) hits up to **32 tok/s** on Linux via `hrx-loom 0.3.0`. — https://www.amd.com/en/blogs/2026/run-deepseek-v4-1-flash-ryzen-ai-max-pro-400-agentic-pcs.html
- **UC Santa Cruz / Intel MatMul-free ternary LLMs on Loihi 2** (*Nature Computational Science* DOI `10.1038/s43588-026-01089-4`; TechXplore `2026-12-18`; Tom's Hardware Dec 20 10:10 EST pickup): 370M/1.3B/2.7B MLGRU models generate ~100 tok/s at **2.5 W** (>96% less energy than GPU transformers; 49.9% vs 50.7% 6-benchmark average). — https://techxplore.com/news/2026-12-world-energy-efficient-billion-parameter.html
- **Cambridge + Google Cloud AI Research: Single vs. Multi-Agent Systems** (`arXiv:2612.28759`, submitted `2026-12-17T14:17Z`; *The Decoder* Dec 20 08:15 EST pickup): on Claude Sonnet 5 and Gemini 3.8 Flash, optimized single agents matched or beat every tested multi-agent team at up to **3× lower cost and median latency**. — https://arxiv.org/abs/2612.28759
- **WAICO holds first council plenary & names first secretary-general** (`2026-12-19`, Shanghai; *The Decoder* Dec 20 05:35 EST pickup): China-led World AI Cooperation Organization adopted internal regulations and entered substantive operations. — https://www.chinadailyasia.com/article/644510
- **Stanford RegLab: "The Rise of Benchmark Gag Clauses"** (`2026-12-08`, press Dec 9; *The Decoder* Dec 20 10:54 EST pickup): 1,538 of 30,003 current ToS/licenses (229,368 archived versions) restrict independent testing or publishing results (~70% share increase from 2019–2026). — https://news.cocoloop.cn/en/2026/12/stanford-benchmark-gag-clauses/

---

## Coverage notes

- **Verified event count (canonical manifest):** **7 substantive in-window items** (**5 new**, **1 pure material update** on OpenAI lender terms, **1 combined new + update** on vLLM SM12x Humming defaults + RTX 4090 `Muse-Glimmer-1.5-30B-NVFP4`) + **4 also-noted entries** = **11 qualifying report entries**. **8 first-time "Just missed the window" footnotes** are excluded from the qualifying count.
- **Ledger dedupe count:** **18 distinct ledger-matched candidates suppressed** from re-listing (`openai-math-bsd-pr10`, `commerce-entity-list-47` / 3 Japanese firms, `missed:noetra-110b-226b`, `missed:panw-clutch-confirmed`, `missed:hochul-surveillance-pricing-veto`, `missed:kioxia-tip-ssd-plant`, `anthropic-safeguards-pretraining-block`, `openai-etched-kernels`, `muse-interests-connector`, `MITNC-1.0`, `missed:anthropic-rattle`, `missed:grok-build-macos-vms`, `meta-project-vellum-unsealed`, `faa-ai-high-altitude-control-by-exception`, `neel-nanda-metr-resignation`, `update:muse-glimmer-1.5` prior `#75897`/`#75925` PRs, `missed:opus55-bio-safeguard-tellhn`, `nvidia-neocloud-export-compliance`). Also inspected and excluded as out-of-window or non-AI: Mitel 8 exploited flaws / CISA KEV (Dec 17/18), Russian ICS hacker sentencing (Dec 19/20, non-AI), Libya/Credit Mutuel Arkea cyberattacks (non-AI), EFF "Just the Links" (Dec 11), Group-IB 15.6M-record breach (Nov 26), NJ AG Character.AI protections (Dec 18), Bloomberg Taiwan $27.6B AI hardware fundraising (`11:01Z` / 06:01 EST), and pre-window GitHub repos (`NVIDIA/NOCA`, `eggshell`, `bihaba-serve`, `spannercg`, `awesome-ai-tokenomics`, `cargo-antt` repo created Dec 19 `21:13Z`).
- **Model-release negative check (~12:00 EST / `17:00Z`):** Official Hugging Face org API checks (`sort=lastModified`, checking `createdAt` separately) across `Qwen`, `deepseek-ai`, `mistralai`, `nvidia`, `meta-llama`, `google`, `thinkingmachines`, `zai-org`, `moonshotai`, and `MiniMaxAI` confirmed **zero new official model launches in-window** (latest touch was `zai-org/SCAIL-2` at `06:21Z`, created June 9). Sunday = no new arXiv mailings. `openai.com/news/`, `anthropic.com/news`, and `blog.google/technology/ai/` showed no Dec 20 announcements (note `openai.com/news/` and `anthropic.com/news` returned SPA shell/404 wrappers exposing cards only).
- **Indexes down / dead ends (two-strike rule):**
  - **Reddit (`r/LocalLLaMA`)**: anonymous `.rss` backend returned `HTTP 404` on both `doctor` and `sub LocalLLaMA --sort new`; logged as a community-lane coverage gap (search-indexed fallback yielded no Dec 20 threads).
  - **Nadella "buying fire extinguishers from arsonists" remarks** (*The Decoder* Dec 20 `16:38Z`): primary source/date unresolvable after two searches (returned Dec 6 FT Dimon quote; `muum.ai` mirror was an empty app shell). Excluded.
  - **FT European labor-tax base story** (Techmeme `10:01 AM ET`): paywalled and unresolvable via search. Excluded.
  - **Tom's Hardware 3-Japanese-firms URL**: direct slug returned 404; verified via secondary coverage (`stocktitan.net` / `casrai.org` / X) as the Dec 18 BIS 47-entity rule already in the ledger.
  - **`denybench.ai`** (HN `17:02Z`, 2 min post-window): blocked by `web_extract` private-network guard.
  - **GitHub `openai/codex`, `ollama/ollama`, `comfyanonymous/ComfyUI`, `openai/math`, `anthropics/claude-code`, `langchain-ai/langgraph`, `modelcontextprotocol/modelcontextprotocol`, `microsoft/agent-framework`, `mudler/LocalAI`, `cline/cline`**: all quiet in `12:00Z–17:00Z`.
