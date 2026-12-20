# AI News Briefing — OpenAI Weak BSD Claim (Lean-Checked), AMD Venice 1.42 TB/s, OpenCode v2.6.6 & Hermes v1.0.8

**Window:** Saturday, December 19, 2026, 17:00 EST → Sunday, December 20, 2026, 07:00 EST (22:00 UTC → 12:00 UTC). New items only (overnight weekend cycle; deduplicated against `reported.md`, including the 18:40 EST catch-up fire).

## TL;DR

- **OpenAI posted four manuscripts and Lean proofs (`openai/math` PR #10) claiming the weak Birch and Swinnerton-Dyer rank conjecture** over ℚ plus Tate–Shafarevich finiteness and related theorems; MIT's Andrew Sutherland independently ran 40/40 Lean kernel/comparator checks by 05:50 UTC, though no human peer review exists yet and the general leading-coefficient formula remains open.
- **Chips and Cheese measured AMD's dual-IOD Venice EPYC SoCs (`9996`/`9686F`, SP7)** at up to **1.42 TB/s** single-socket read bandwidth (~2.5× Turin), with the 12-core-CCD `9686F` beating **NVIDIA Vera** by +16% INT / +32% FP in NPS1 SPEC CPU2026.
- **Agent-tool releases shipped overnight:** **OpenCode v2.6.6** (GUI plugins on Web and remote servers), **Hermes Agent v1.0.8** (416-PR rollup), and **CrewAI PR #11059** (dropping the official `mcp` SDK for a built-in `httpx` client, 85 → 74 packages).
- **Defensive hardening in inference and agent stacks:** **vLLM** (`#70082`), **SGLang** (`#58838`, `pickle` → MessagePack), and **Pydantic AI** (`#16263`, `#18497`) merged prompt-authority, IPC, and M-RoPE bounds fixes. No active AI-specific zero-days or new regulatory orders broke inside the window.

---

## Models and local inference

**OpenAI Claims Weak Birch and Swinnerton-Dyer Rank Conjecture in `openai/math` PR #10; MIT Checks Pass 40/40 Lean Verdicts**
- *Event date:* December 19, 2026 (`openai/math` PR #10 merged `2026-12-20T01:19:36Z` / 8:19 PM EST; Andrew Sutherland MIT Lean export verification completed `04:00–04:57 UTC` Dec 20, page updated `05:50 UTC` / 12:50 AM EST).
- OpenAI merged **family 386** into `openai/math` via PR #10, adding four manuscripts attributed to an unnamed internal model (23,624 new files, including 23,600 Lean source files; 2,569 pages total per `tomai.uk`):
  1. *On the Birch and Swinnerton-Dyer Conjecture for elliptic curves over ℚ* (896 pp.) — claims rank of E(ℚ) equals the order of vanishing of L(E,s) at 1 (the weak BSD rank statement posed in Andrew Wiles's official Clay problem description); leaves the **leading-coefficient formula undetermined in general**.
  2. *Finiteness of Tate–Shafarevich groups of abelian varieties over number fields* (606 pp.) — formalized for abelian varieties over number fields plus elliptic curves over ℚ.
  3. *The Riemann hypothesis for elliptic curves over ℚ and their symmetric powers* (988 pp.) — Lean covers the elliptic curve case over ℚ; higher symmetric powers are outside the formalization.
  4. *The Tate conjecture for divisors in positive characteristic* (79 pp.) — formalized over finite fields (dim ≤ 2), yielding full BSD over global function fields.
- MIT number theorist **Andrew Sutherland** (assisted by Claude Code) rebuilt the exports from commit `25d68c071b48` on isolated machines against Lean v4.34.1 / Mathlib v4.34.1 (**19,775** modules, **2,937,788** lines / **2,266,284** code lines across all five comparator challenges; weak BSD alone is 14,694 modules / 2,088,968 lines) and reported **40 of 40 checks passing** with only Lean's three standard axioms (`propext`, `Classical.choice`, `Quot.sound`) and zero `sorry` warnings.
- **Caveats:** PR #10 stayed open only **45 seconds** (`01:18:51Z → 01:19:36Z`), and author James R. Lee noted he did not run Lean or Comparator locally. The **natural-language proofs have no independent human reading or peer review yet**; the rank paper relies heavily on its companion manuscripts (~807 of 917 references), and the Clay Mathematics Institute still lists BSD as unsolved (requiring publication plus ≥2 years of global acceptance, with AI-assisted prize eligibility unresolved).
- *Why it matters:* Coming weeks after Anthropic-affiliated Riemann hypothesis claims and OpenAI's earlier `openai/math` drops, this reinforces a rapid shift toward machine-checked Lean exports as the first-pass filter for AI-generated proofs—while widening the verification bottleneck between formal compilation and human mathematical understanding.
- *Sources:*
  - `openai/math` PR #10, merged `2026-12-20T01:19:36Z`: https://github.com/openai/math/pull/10
  - Andrew Sutherland (MIT), *Lean exports of OpenAI's proofs of weak BSD and related results*, updated `2026-12-20 05:50 UTC`: https://math.mit.edu/~drew/openai-bsd
  - The Verge, *OpenAI claims to have solved another prestigious Millennium Prize problem in mathematics*, `2026-12-20 11:59 UTC`: https://www.theverge.com/ai-artificial-intelligence/1059950/openai-solves-another-millennium-prize-mathematics-problem
  - `tomai.uk`, `2026-12-20`: https://tomai.uk/en/articles/openai-birch-swinnerton-dyer-proof-claim-december-2026
  - `explainx.ai`, `2026-12-20`: https://explainx.ai/blog/openai-birch-swinnerton-dyer-rank-conjecture-preprints-claimed-vs-verified-december-2026

**AMD Venice EPYC SoC Deep Dive: 1.42 TB/s Single-Socket Bandwidth, Beats NVIDIA Vera Per Core**
- *Event date:* December 20, 2026 (Chips and Cheese published Dec 20; HN submission `2026-12-20T03:36:13Z` / 10:36 PM EST Dec 19).
- Chips and Cheese benchmarked AMD's dual-IOD SP7 **Venice** processors—**EPYC 9996** (up to 256 cores, 32-core Zen 6c CCDs, 4 links/CCD) and **EPYC 9686F** (12-core Zen 6 CCDs, 3 links/CCD)—equipped with 16 channels of 64 GB MRDIMM-12800 (1,638 GB/s theoretical per socket, ~2.67× Turin DDR5-6400).
- Measured single-socket read bandwidth reached **~1.42 TB/s** (86% of peak) on the 9996 and **~1.25 TB/s** (76% of peak) on the 9686F (limited by its 8 × 3 × 1800 MHz CCD-to-IOD link ceiling of ~1.38 TB/s). Striping across two I/O dies (426 GB/s/direction die-to-die link) adds ~17–18 ns DRAM latency in NPS1 vs. default NPS2; NPS2 lifts SPEC CPU2026 by **+7% INT / +14% FP** on 9996 (+4.5% / +7% on 9686F).
- Against Arm server rivals, the 9686F in NPS1 topped **NVIDIA Vera** by **+16% INT / +32% FP** (~7% / 21% more per core over Olympus), while the 9996 beat **AWS Graviton 5** by >1.4× INT and 1.6× FP in NPS2. Core-to-core cache-line latency regressed vs. Turin (180–265 ns intra-socket CCD-to-CCD vs. ~150 ns; 450–480 ns cross-socket vs. ~290 ns), partly offset by 50–100% larger CCDs.
- *Why it matters:* With Intel's Diamond Rapids not expected until 2027, Venice sets a new host-memory bandwidth bar for CPU-coupled inference servers and agent orchestration nodes, directly challenging Arm-based CPUs (Vera, Graviton 5) on both bandwidth and per-core SPEC throughput.
- *Sources:*
  - Chips and Cheese, *AMD's Venice SoC: Navigating the Data Canals*, `2026-12-20`: https://chipsandcheese.com/p/amds-venice-soc-navigating-the-data
  - Hacker News discussion #50973175, `2026-12-20T03:36:13Z`: https://news.ycombinator.com/item?id=50973175

**Update on Previously Reported (`muse-glimmer-1.5`, Dec 18): vLLM Merges RTX 5090, RTX PRO 6000 & NVFP4 Recipes**
- *Event date:* December 19–20, 2026 (PR `#75897` merged `2026-12-19T23:16:38Z`; PR `#75925` merged `2026-12-20T04:51:55Z`).
- Hours after Meta's Dec 18 Muse Glimmer 1.5 release (29.6B dense VLM, 1M context, BF16/NVFP4/INT4 + DFlash2 drafters), vLLM merged its official serving recipe (`recipes/models/meta-models/Muse-Glimmer-1.5-30B.yaml`) using dedicated preview images (`vllm/vllm-openai:muse-glimmer-15`, amd64/arm64, and ROCm variant) until a release tag carries `#75696`.
- *Why it matters:* Official, end-to-end-verified NVFP4 + DFlash2 recipes turn a day-old 30B Apache-2.0 multimodal model into a turnkey single-GPU deployment rather than a manual flag-tuning exercise.
- *Sources:*
  - `vllm-project/vllm` PR #75925, merged `2026-12-20T04:51:55Z`: https://github.com/vllm-project/vllm/pull/75925
  - `vllm-project/vllm` PR #75897, merged `2026-12-19T23:16:38Z`: https://github.com/vllm-project/vllm/pull/75897

---

## Agent tools

**OpenCode v2.6.6 Brings Experimental GUI Plugins to Web and Remote Servers**
- *Event date:* December 20, 2026 (GA release `2026-12-20T07:28:46Z` / 2:28 AM EST).
- `anomalyco/opencode` (formerly `sst/opencode`) shipped stable **v2.6.6**, extending experimental GUI plugins from local Desktop to **OpenCode Web** and **remote `opencode serve` instances**. Discovery, secrets, live refreshes, and reconnect resyncs are isolated per server while host-server plugins stay loaded across server switches and retain `local` access.
- Core adds optional `include=files` and conditional `revision` query params on `GET /api/plugin/gui` so Web/remote clients cache bundles safely with extension, symlink, and size checks (512 files / 2 MiB per file / 16 MiB total). Desktop adds infinite scroll in the Media panel (48 items/page, cached), refined collapsible sidebar headers, SVG `<text>` rendering with pre-validated default fonts, and off-UI-thread startup streaming.
- *Why it matters:* Following v2.6.0's Rust desktop rewrite (Dec 17), per-server isolated plugin loading closes the gap between local desktop extensions and remote/headless agent servers.
- *Sources:*
  - GitHub release `v2.6.6`, `2026-12-20T07:28:46Z`: https://github.com/anomalyco/opencode/releases/tag/v2.6.6

**Hermes Agent v1.0.8 Rolls Up 416 PRs Across CLI, Desktop, Docker, and Cloud**
- *Event date:* December 20, 2026 (published `2026-12-20T08:07:16Z` / 3:07 AM EST; release header dated Dec 19, 2026).
- Nous Research released **Hermes Agent v1.0.8** (commit `a6a705983d77`), bundling **416 merged PRs** (2,058 non-merge commits across 2,159 files, +121,288 / −20,507) and 154 closed issues since v1.0.7, with updated installers for CLI, macOS/Windows/Linux Desktop, Microsoft Store, Docker, and Hermes Cloud.
- Highlights include shared projects across agents, copying agents onto a Cloud machine alongside existing ones, **opt-in staggered cron start times**, **webhook event queueing into a single run**, **shell hooks waking idle sessions**, custom accent previews, and faster CLI streaming, session search, and compressed-chat resume. Full curated notes ship in v1.1.0; one Linux Desktop E2E test was auto-waived.
- *Why it matters:* Staggered cron starts, idle-session hook wakeups, and webhook coalescing directly address multi-agent scheduling contention and bursty automation workloads.
- *Sources:*
  - GitHub release `v1.0.8`, `2026-12-20T08:07:16Z`: https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.8

**CrewAI Replaces the Upstream MCP SDK with a Built-In `httpx` Client (85 → 74 Packages)**
- *Event date:* December 19–20, 2026 (PR `#11059` merged `2026-12-20T08:50:13Z`; companion dependency-drop PRs `#10979`, `#10977`, `#10978` merged `2026-12-19T22:21Z`–`2026-12-20T03:14Z`).
- CrewAI merged PR `#11059` removing the official `mcp` SDK dependency in favor of its own MCP client built on `httpx` and Python's stdlib, cutting default installed packages from **85 to 74** by dropping the SDK's transitive web-server stack. The change also fixes a protocol hang when tool outputs contain `U+2028`, `U+2029`, or `U+0085` line-separator characters.
- In the same window, CrewAI dropped `jinja2` (`#10979`), `aiofiles`/`aiosqlite` (`#10977`), and `jsonref` (`#10978`).
- *Why it matters:* Agent frameworks are starting to shed heavy transitive SDK trees (and their supply-chain/CVE surface) in favor of thin, stdlib-backed protocol clients—a practical trend after repeated PyPI/MCP supply-chain incidents in 2026.
- *Sources:*
  - `crewAIInc/crewAI` PR #11059, `2026-12-20T08:50:13Z`: https://github.com/crewAIInc/crewAI/pull/11059
  - Dependency-removal PRs: https://github.com/crewAIInc/crewAI/pull/10977 · https://github.com/crewAIInc/crewAI/pull/10978 · https://github.com/crewAIInc/crewAI/pull/10979

---

## AI security and governance

**Overnight Defensive Hardening Across vLLM, SGLang, and Pydantic AI**
- *Event date:* December 19–20, 2026 (all merged in-window; defensive hardening, no active CVEs or exploits reported).
- **`vllm-project/vllm` PR `#70082`** (`2026-12-20T08:11:16Z`, tagged `[Security]`): In disaggregated prefill/decode setups, decode workers now report the smallest loaded M-RoPE table across target and draft models at KV startup so transferred M-RoPE offsets/positions from prefill servers cannot overrun decode-rank local buffers.
- **`sgl-project/sglang` PR `#58838`** (`2026-12-20T01:27:21Z`): Replaced Python `pickle` with `MessagePack` in multimodal LLM IPC, eliminating arbitrary-deserialization exposure on internal multimodal transport channels.
- **`pydantic/pydantic-ai` PRs `#16263` & `#18497`** (`2026-12-20T01:24:12Z` and `2026-12-19T23:55:48Z`): `sanitize_messages(max_authority=...)` now demotes stored `SystemPromptPart` entries above the authority ceiling (default `'user'`) into framed data rather than privileged instructions, and `AnnounceWorkingDirectory` now quotes remote SSH paths as data below operator authority so backticks or newlines in a directory name cannot break out into system instructions.
- *Why it matters:* These commits target real trust-boundary bugs inside multi-node serving (disaggregated KV/M-RoPE, multimodal IPC) and agent memory/shell context injection—precisely the surfaces exploited when agents ingest untrusted repos or shared remote workspaces.
- *Sources:*
  - `vllm-project/vllm` PR #70082, `2026-12-20T08:11:16Z`: https://github.com/vllm-project/vllm/pull/70082
  - `sgl-project/sglang` PR #58838 (commit `867aedc9`), `2026-12-20T01:27:21Z`: https://github.com/sgl-project/sglang/commit/867aedc9
  - `pydantic/pydantic-ai` PR #16263, `2026-12-20T01:24:12Z`: https://github.com/pydantic/pydantic-ai/pull/16263
  - `pydantic/pydantic-ai` PR #18497, `2026-12-19T23:55:48Z`: https://github.com/pydantic/pydantic-ai/pull/18497

---

## Also noted

- **Overnight engine & agent commit sweep (`engines-1220-am`, no versioned GAs; CI prereleases excluded):**
Source: https://github.com/sgl-project/sglang/pull/55118
  - **`vllm-project/vllm` (15 additional commits, excl. `#75897`/`#75925`/`#70082`):** FlashMLA kernels compiled with `--use_fast_math` (`#75355`, sm103 kernel 2872 → 2736 instructions); MoE LoRA fixes for mxfp4/WNA16 Triton (`#75922`); 6 KV-offload/P2P fixes (`#75308`, `#75519`, `#75430`, `#70282`, `#74689`, `#75075`). Source: https://github.com/vllm-project/vllm/pull/75355
  - **`ggml-org/llama.cpp` (13 commits; automated CI tags `b13534–b13543` excluded):** OpenCL Adreno 850 int8 cooperative-matrix flash attention (`#35277`), on-chip global-memory FA (`#34784`), speculative-decode verify path on X2 Elite/Adreno A8X (`#35161`), decode GEMV optimizations (`#35166`), and **Metal `TQ1_0` (1.6875 bpw ternary) matmul** (`#35093`). Sources: https://github.com/ggml-org/llama.cpp/pull/35277 · https://github.com/ggml-org/llama.cpp/pull/35093 · https://github.com/ggml-org/llama.cpp/pull/34784 · https://github.com/ggml-org/llama.cpp/pull/35161
  - **`openclaw/openclaw` (50 commits):** Caller-first audio with **Gemini Live Duplex 1** via Live Interactions API (`#228691`, `11:26Z`). Source: https://github.com/openclaw/openclaw/pull/228691
  - **`openai/codex` (13 commits):** Opt-in deferred context fetch (`#69530`, `additional_context_getter`) and model-selected eager context keys (`#69573`), plus background daemon reconnect (`#69541`). Sources: https://github.com/openai/codex/pull/69530 · https://github.com/openai/codex/pull/69573
  - **`comfyanonymous/ComfyUI` (2 commits):** `conv2d` fallback (`#18594`), Manager 4.7 bump (`#18592`). `ollama/ollama`, `huggingface/transformers`, `langchain-ai/langgraph`, and `modelcontextprotocol/*` had 0 releases or commits in-window.
- **Community reaction note (excluded from qualifying count):** `#DeClaude` / `dumpclaude.com` cancellation-campaign chatter surged across X and HN overnight following Anthropic's Dec 18 pretraining-research block (already logged Dec 19); notable figures amplifying the hashtag include Yann LeCun and Emad Mostaque, though no new Anthropic policy change or verified churn data emerged. Source: https://officechai.com/ai/declaude-anthropic/ (Dec 19–20, 2026).

---

## Just missed the window

*(First-time footnotes only; excluded from qualifying count and tagged `missed:` in ledger.)*

- **Noetra-110B & Noetra-226B-A20B (Dec 18):** Japan's 44-company consortium (Sony, SoftBank, NEC, Honda) released two text-only models limited to qualifying Japanese organizations for non-commercial use; self-reported Qwen3 win lacks named variants, while multimodal/physical models target FY2028–2030. Re-covered by Nikkei Asia/Techmeme Dec 20. https://explainx.ai/blog/noetra-110b-226b-a20b-japan-sovereign-ai-models-qwen3-claim-claimed-vs-verified-december-2026
- **Palo Alto Networks confirms Clutch Security deal (Dec 17; update on Nov 4 `panw-clutch-talks-500m`):** Confirmed intent to acquire the AI-agent/NHI identity startup (Prisma AIRS + Idira integration; fiscal Q3 2027 close; ~$500M reported price unconfirmed). Re-covered Dec 18 (SecurityWeek) and Dec 20 (CTech/Techmeme). https://www.securityweek.com/palo-alto-networks-confirms-clutch-security-deal-following-reported-500m-talks/
- **Tell HN: Opus 5.5 refuses "biology-adjacent" code (Dec 19, 1:29 PM EST — 3.5h pre-window):** 1,528-pt / 475-comment HN thread by a biomedical postdoc reporting Claude for Science `[bio]` safeguards blocking routine healthy-donor ML code and generic bioinformatics grants while Fable 5.2 kept working. https://news.ycombinator.com/item?id=50968353
- **NY Gov. Kathy Hochul vetoes statewide surveillance-pricing ban (Dec 19, ~4:26 PM EST TechCrunch — 34m pre-window):** Collapsed amendment talks killed the statewide bill, inadvertently preserving NYC's separate Dec 12 ban (effective Dec 2027) from preemption. https://techcrunch.com/2026/12/19/kathy-hochuls-veto-looks-like-good-news-for-nyc-surveillance-pricing-ban/
- **Google Research Cogentic math proofs (Dec 18):** Multi-agent Gemini 4 (Argon/Carbon/Neon) system claiming 8 results across number theory, game theory, and combinatorics (Cohen–Lenstra 5-torsion=2, proven L_N[1/3] factoring, 1/5 Nash approx, Erdős–Hajnal for all paths, log-rank barrier, VC sample compression). https://research.google/blog/mathematical-proof-discovery-with-gemini/
- **Google Research Model Specializer (Dec 18):** Experimental autonomous agent system automating data-hygiene checks, SFT, and prompt optimization for domain experts (+11.7pp open-weight / +7.5pp API avg across 5 core benchmarks). https://research.google/blog/beyond-the-bottleneck-rapid-ai-prototyping-with-model-specializer/
- **Grok Build adds parallel runs & beta macOS VMs with Xcode (Dec 18, 1:22 PM EST):** Cloud agents gain Xcode 27.2/26.6 + iOS Simulator VMs (follows Dec 16 Windows VMs and Dec 17 Android app). https://cryptobriefing.com/grok-build-cloud-agents-ios-xcode/
- **Inworld AI Realtime STT-1.5 (Dec 17):** Streaming STT ($0.10/hr, 2.53% conversational EN WER, open-source SAVA turn-taking). https://inworld.ai/blog/introducing-realtime-stt-1-5
- **Kioxia acquires Toshiba's Philippine SSD assembly business TIP (Dec 18):** Takes over data-center SSD assembly plant (estimated ¥30B / ~$186M+ per Nikkei Asia, closing Nov 2027; re-covered Dec 20). https://www.kioxia.com/en-jp/about/news/2026/20261218-1.html

---

## Coverage notes

- **Verified qualifying entries (canonical manifest):** **8** (**7 new** + **1 material update on previously reported**): 3 under *Models and local inference* (1 lead, 1 substantive, 1 update), 3 under *Agent tools*, 1 defensive-hardening cluster under *AI security and governance*, and 1 grouped *Also noted* overnight engineering sweep (`engines-1220-am`, with `#75897`, `#75925`, `#70082`, and `#58838` excluded from its commit counts to avoid double-counting). Excluded from qualifying count: 1 community-reaction note (`#DeClaude`) and 9 first-time `Just missed` footnotes.
- **Window & quiet-period note:** Overnight Saturday-to-Sunday window (14h); major labs (Qwen, DeepSeek, Mistral, Meta, Google, NVIDIA, Nous, MiniMax, Moonshot, Z.ai, LiquidAI, Thinking Machines, Microsoft, ByteDance-Seed) published **no new official Hugging Face model checkpoints** in-window (checked via HF API `lastModified` sorting; `zai-org/SCAIL-2` showed a metadata touch on a June 9 repo).
- **Ledger dedupe count:** **8** previously reported events resurfaced and suppressed (`MITNC-1.0`, `pydantic-ai v2.83.0`, `github-microsoft-fake-fixes-powershell`, `anthropic-safeguards-pretraining-block`, `anthropic-rattle`/`rattle-parser-three-bugs`, `muse-glimmer-1.5` launch, `logic-bugs-agentic-review` Dec 2, `openai-agent-decision-opacity` Dec 18).
- **Stale / non-qualifying exclusions (not in ledger):** **15** candidates rejected by event-date anchoring or promo filtering — OX Security `agent-framework` hijack (actually **Nov 17, 2026**), WAICO Shanghai launch (**Jul 16–17, 2026**), S&P Global India DC water stress (**Sep 15, 2025**), Turntag ICS malware (**Dec 9, 2026**), Valarian/UK MoD (**Dec 1–7, 2026**), Enmacc €75M (**Dec 17, 2026**), Terray Therapeutics $157M (**Dec 16, 2026**), Acronis cPanel CISA KEV (**Dec 18, 2026**), Artem Revenskii sentencing (**Dec 18/19 AM**), Reuters India IT hiring (**Dec 19 02:03 AM**), China grad-exam smart-glasses ban (**Dec 17, 2026**), `rust-blender-mcp` v0.6.0 (**Dec 18, 2026**), Coldniko Strata tweet (`2134318279757865235`, decoded **Dec 19 11:01 AM EST**), `compute.cheap` API pricing promo (**Dec 14** prices), and FT Shenzhen Honghu wastewater feature (existing plant profile, not new disclosure).
- **Source/index gaps:** Anonymous **Reddit** Atom feeds (`reddit.py doctor`) returned **HTTP 404** (no OAuth app configured), so `r/LocalLLaMA` / `r/MachineLearning` could not be swept. **Financial Times**, **NYT**, and **WSJ** articles behind paywalls were corroborated via accessible summaries/second outlets where material. **Techmeme**, **HN Algolia API**, **The Decoder**, **The New Stack**, **The Register**, **Tom's Hardware**, **VideoCardz**, **BleepingComputer**, **The Hacker News**, **SecurityWeek**, **CISA**, **AI Weekly**, **explainx.ai**, **Hugging Face API**, and **GitHub API** (`gh api`) all returned live data.
