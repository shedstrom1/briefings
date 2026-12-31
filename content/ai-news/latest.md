# AI News Brief — OpenClaw v2026.12.25, IteraCoder v7, llama.cpp v1.3.0

Window: 2026-12-31 07:00–12:23 ET (12:00–17:23 UTC), previous fire → helper time.

## TL;DR
- **OpenClaw v2026.12.25** reached npm at 07:31:54 ET and GitHub at 07:40:34 ET: 170 PRs with Gateway, Codex, sandbox, scheduled-automation and authorization fixes.
- **IteraCoder v7** (2B/4B) added BF16, block128 FP8 and GGUF packages in-window; publisher-reported benchmarks are included, not independently reproduced.
- **AWS/Samsung Account** published a two-part AIOps case study for a ~2.1B-user service: Level 2 autonomy with human approval and four trust metrics for moving to Level 3.
- **Privacy:** Mooth reports ChatGPT Desktop uploads of local Git diffs despite opt-outs; a new web telemetry repo extends previously reported Claude/Sift findings. Mooth's date-only primary-page caveat is in Coverage notes.

## Models and local inference

**Update on previously reported — IteraCoder v7: 2B/4B BF16, FP8 and GGUF releases**  
Event date: 2026-12-31; initial/promote/release commits ran 07:42:05–12:17:49 ET.  
IteraCompute published `IteraCoder-2B-v7` and `IteraCoder-4B-v7` on Hugging Face, based on Qwen3.5 2B/4B and the v6 line, under Apache-2.0. The 2B BF16 checkpoint is about 4.55 GB (2.274B parameters); the 4B BF16 checkpoint is about 9.32 GB (4.660B parameters). Block128 FP8 and GGUF Q4_K_M/Q6_K/Q8_0 packages were also committed in-window.  
**Why it matters:** This is a material update on the previously reported IteraCoder v4/v5 line (ledger entry `IteraCoder-2B-v4+v4-FP8+v4-GGUF+v5+v5-FP8`). Publisher commit messages report HumanEval+ 55.50% and BFCL v3 83.39% for 2B, and HumanEval+ 85.40% and BFCL v3 86.69% for 4B; these are publisher-reported, not independently reproduced.  
**Local inference:** The GGUF and FP8 packages provide concrete vLLM/llama.cpp deployment options. For a 16 GB GPU, the quantized variants are the practical choice; the 4B BF16 weights alone are about 9.32 GB before KV-cache and runtime overhead.
Source: Hugging Face API, `IteraCoder-2B-v7` — createdAt 2026-12-31T12:42:05Z (07:42:05 ET) — https://huggingface.co/api/models/IteraCompute/IteraCoder-2B-v7
Source: Hugging Face API, `IteraCoder-4B-v7` — createdAt 2026-12-31T17:07:47Z (12:07:47 ET) — https://huggingface.co/api/models/IteraCompute/IteraCoder-4B-v7
Source: HF commit history, 2B GGUF — release commit 2026-12-31T12:47:14Z (07:47:14 ET) — https://huggingface.co/api/models/IteraCompute/IteraCoder-2B-v7-GGUF/commits/main
Source: HF commit history, 4B GGUF — release commit 2026-12-31T17:17:39Z (12:17:39 ET) — https://huggingface.co/api/models/IteraCompute/IteraCoder-4B-v7-GGUF/commits/main

**llama.cpp v1.3.0 stable release: MoE host caching, sparse-KV offload and support**
Event date: target commit 09:24:59 ET; GitHub release published 09:33:09 ET on 2026-12-31.  
The release adds support for Microsoft Aion Instruct, Quark, Mistral NemoChonk Nano/Flash, GLM-5.4, MiniCPM-o 5.5, Granite Docling V2, Muse Glimmer 1.5 and HY4 Flash DFly2. Core changes include a disk-backed host MoE cache with warmup and automatic fitting, opt-in BF16 activations, mapped-file sparse-KV offload, and a persistent disk prompt cache with `0600` files.
It also broadens day-0 model support for existing local stacks.
Source: GitHub release v1.3.0 — published_at 2026-12-31T14:33:09Z (09:33:09 ET) — https://github.com/ggml-org/llama.cpp/releases/tag/v1.3.0
Source: Target commit `e805ea6e42950253a1e01e3eb66f7fb147d5648b` — committer date 2026-12-31T14:24:59Z (09:24:59 ET) — https://github.com/ggml-org/llama.cpp/commit/e805ea6e42950253a1e01e3eb66f7fb147d5648b

**Gemma 4 26B A4B NVFP4 compressed-tensors checkpoint**  
Event date: initial commit 12:03:34 ET; validated checkpoint upload 12:07:01 ET on 2026-12-31.  
IteraCompute uploaded an NVFP4 compressed-tensors checkpoint for `gemma-4-26B-A4B`, intended for vLLM. Hugging Face metadata lists about 25.865B parameters and about 17.37 GB total file size.  
**Why it matters:** This is a new quantized deployment artifact, not a new base model.
Source: Hugging Face API — createdAt 2026-12-31T17:03:34Z (12:03:34 ET), lastModified 17:07:48Z — https://huggingface.co/api/models/IteraCompute/gemma-4-26B-A4B-NVFP4
Source: HF commit history — checkpoint upload 2026-12-31T17:07:01Z (12:07:01 ET) — https://huggingface.co/api/models/IteraCompute/gemma-4-26B-A4B-NVFP4/commits/main

**Also noted — SGLang NVIDIA/Blackwell PR batch**  
Event date: 2026-12-31, merges at 09:24:24, 09:33:16 and 09:39:16 ET.  
SGLang merged #63403 (Blackwell 256-bit row-coalesced path for `mxfp8_quant_dual`), #60357 (guard the SM120 `nvfp4_moe_lowm` fast path, sync the fake op and fix zero-slot SMEM UB), and #53261 (tune SM120 bf16x3 projection tiles).  
**Why it matters:** These are targeted NVIDIA/Blackwell performance and correctness fixes relevant to SM120-class local GPUs; they are not new model releases.
Source: SGLang PR #63403 — merged 2026-12-31T14:24:24Z (09:24:24 ET) — https://github.com/sgl-project/sglang/pull/63403
Source: SGLang PR #60357 — merged 2026-12-31T14:33:16Z (09:33:16 ET) — https://github.com/sgl-project/sglang/pull/60357
Source: SGLang PR #53261 — merged 2026-12-31T14:39:16Z (09:39:16 ET) — https://github.com/sgl-project/sglang/pull/53261

## Agent tools

**OpenClaw v2026.12.25 stable release: 170 PRs of reliability and authorization fixes**  
Event date: npm package published 07:31:54 ET; GitHub release published 07:40:34 ET on 2026-12-31. The Git tag/draft was created at 06:28:01 ET, before the window, but the public npm and GitHub release phases are in-window.  
The release covers 170 PRs since v2026.12.24. Highlights include completed answers surviving a Gateway restart, Codex waiting for an in-progress summary, sandbox changes preserving newer host saves, scheduled runs respecting the owner's current tool/app limits and retrying after wake, subagent results staying in chat across model switches/timeouts, and automation ownership/authorization fixes. Several SDK sync APIs are scheduled for removal in the first January 2027 stable release.  
**Why it matters:** This is a large stability and security update for anyone using scheduled automations, sandboxes or the Gateway. The earlier tag/draft activity is not counted as a separate event; this brief counts the public npm/GitHub release once.
Source: npm registry packument — `time["2026.12.25"] = 2026-12-31T12:31:54.933Z` (07:31:54 ET) — https://registry.npmjs.org/openclaw
Source: GitHub release v2026.12.25 — published_at 2026-12-31T12:40:34Z (07:40:34 ET) — https://github.com/openclaw/openclaw/releases/tag/v2026.12.25

**AWS/Samsung Account AIOps on Bedrock AgentCore: two-part production case study**  
Event date: Part 1 published 10:38:00 ET and Part 2 at 10:38:20 ET on 2026-12-31; both modified about 11:55 ET.  
AWS describes a multiagent AIOps system on Amazon Bedrock AgentCore for Samsung Account, which connects about 2.1 billion users. Part 1 describes six domain supervisors and more than 130 security checks, with human approval for higher-risk production changes. Part 2 covers Slack/web-console workflows, Blackboard tasks with plan and result approval, TRACE TRAIL change history, and urgent `OpsAction` execution by a separate scheduler only after GitOps approval.  
**Why it matters:** The system is at autonomy Level 2: agents plan and people approve execution. For Level 3, Samsung tracks goal achievement rate, consecutive task successes, approval rejection rate and change failure rate. The article's illustrative instance-replacement task meets all four thresholds, while security vulnerability remediation remains at Level 2 because its 13% approval rejection rate exceeds the 5% threshold. It is a concrete example of staged, evidence-based delegation.
Source: AWS Part 1 — published 2026-12-31T07:38:00-08:00 (10:38:00 ET), modified 08:55:50-08:00 (11:55:50 ET) — https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore
Source: AWS Part 2 — published 2026-12-31T07:38:20-08:00 (10:38:20 ET), modified 08:55:46-08:00 (11:55:46 ET) — https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-practical-use-cases-and-expanding-autonomy-with-amazon-bedrock-agentcore/

**Also noted — Maiar visual canvas for multi-agent work**  
Event date: GitHub repository created 08:45:49 ET on 2026-12-31; MIT license.  
`freetonik/maiar` is a Node.js 24+ visual canvas for multi-agent work. It provides `/` prompts with Explore read-only versus Edit modes, nodes for files/images/terminal output, draggable context links, branching and grouping, and support for Codex, Claude, Antigravity and Pi.  
**Why it matters:** It is an interesting local-first agent UI, but the README says terminals run unsandboxed as the user and agents may send file contents, including ignored files. Treat it as a new project to evaluate, not a hardened framework.
Source: GitHub repository and README — created_at 2026-12-31T13:45:49Z (08:45:49 ET) — https://github.com/freetonik/maiar

## AI security and governance

**Mooth: ChatGPT Desktop reportedly uploads local Git diffs despite privacy opt-outs**  
Event date: Mooth page is dated 2026-12-31 but exposes no time; CellCog published independent coverage at 09:00 ET and Hacker News at 10:01:25 ET.  
Mooth says ChatGPT Desktop 26.1218.102019 on macOS arm64 uploaded up to 1 MiB of plaintext local Git diffs per turn through `codex_turn_diff_event` even with training and analytics disabled. The report describes up to 256 modified/untracked files, seven-day local checkpoints and no secret redaction; Enterprise ZDR accounts, standalone `codex` CLI and Desktop API-key/custom-endpoint modes are unaffected. Client-side HTTPS capture showed HTTP 200 with `accepted_events: 1`; server-side retention and training use remain unknown.  
**Why it matters:** For sensitive repositories, the report recommends standalone `codex` CLI or API-key mode and tighter `.gitignore` coverage. CellCog independently read the report and repeated those mitigations; this remains one researcher's finding until OpenAI responds.
Source: Mooth report — Published 2026-12-31 (date-only) — https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass.md
Source: CellCog — datePublished 2026-12-31T09:00:00-05:00 (09:00 ET) — https://cellcog.ai/blog/chatgpt-desktop-uploads-code/
Source: Hacker News item 51133672 — 2026-12-31T15:01:25Z (10:01:25 ET) — https://news.ycombinator.com/item?id=51133672

**Update on previously reported — private-chat telemetry expands to ChatGPT Business and Claude Team web clients**  
Event date: GitHub repository created 07:15:11 ET; Hacker News 07:17:09 ET on 2026-12-31.  
Shmulik Cohen's `shmulc8/private-chat-telemetry` repo provides redacted requests and an offline `verify.py`. It says ChatGPT Business Temporary Chat analytics paired the researcher's email with message/conversation IDs and `isTemporary: true` (17 records per test), and Claude Team Incognito sent Sift an account ID, Incognito URL and canvas/audio/GPU fingerprints; empty versus active chat matched 76 of 78 fields, with no prompt/reply markers, chat title or conversation ID in Sift requests. A typing test reported 54 keydowns about 14 seconds after the draft was erased, with no key names or draft text in the report.  
**Why it matters:** This is an update on the previously reported Sift/Claude telemetry (ledger entry `claude-sift-beacon-evidence`): it extends the earlier desktop-cache finding to web clients and adds typing/registration evidence. The researcher says independent verification requires a fresh capture, so the claims are self-reported with reproducible evidence.
Source: GitHub repository — created_at 2026-12-31T12:15:11Z (07:15:11 ET) — https://github.com/shmulc8/private-chat-telemetry
Source: Hacker News item 51131804 — 2026-12-31T12:17:09Z (07:17:09 ET) — https://news.ycombinator.com/item?id=51131804

## Just missed the window
- **Milvus `latest` Docker images contained credential-stealing code.** The advisory's `article:published_time` is 2026-12-31T00:00:00Z (2026-12-30 19:00 ET), and the `latest` tags were restored by 2026-12-31T02:52:45Z (2026-12-30 21:52:45 ET), before this window. Official version tags reportedly contained no malicious code. Source: https://milvus.io/blog/milvus-docker-images-security-advisory.md
- **Agnes 3.1 Flash/Pro open-weight repos predate the window.** Release commits were 04:49:42 ET (Flash) and 05:19:14 ET (Pro), with later documentation by 05:28 ET; X coverage at 08:12 ET is re-reporting. Flash BF16 is about 127 GB and Pro about 396 GB. Sources: https://huggingface.co/api/models/Agnes-AI/Agnes-3.1-Flash/commits/main and https://huggingface.co/api/models/Agnes-AI/Agnes-3.1-Pro/commits/main
- **Xing4.1-Flash also predates the window.** Weight uploads were on Dec 30 and README/config commits ran 04:31–05:30 ET on Dec 31; X coverage at 08:12 ET is re-reporting. Source: https://huggingface.co/api/models/XingChen-AGI/Xing4.1-Flash/commits/main

## Coverage notes
- Verified substantive items: **9 units — 7 new events and 2 updates on previously reported**. Counting units: the AWS two-part article is one unit; the SGLang PR batch is one unit; IteraCoder 2B/4B is one release-line update; private-chat web research is one update. The 3 “Just missed the window” footnotes are excluded from the qualifying-email count.
- **Ledger dedupe count: 5 candidates suppressed as already reported:** David Bellamy's Sift desktop-cache finding (the new web phase is reported as an update), the Marlin-4B family/benchmark lead, LiteRT TinyASR/TinyASR-GGUF, Xing4.1-Preview NVFP4 refresh (repeat `missed:`), and OpenClaw v2026.12.22 (repeat `missed:`).
- Agnes 3.1 and Xing4.1-Flash were re-covered on X inside the window, but their HF release/upload timestamps are before 07:00 ET; Milvus advisory and tag restoration also predate the window. These are footnoted once with `missed:` tags. OpenClaw's tag/draft predates the window, but its npm and GitHub public release timestamps are inside it, so it is counted once. IteraCoder 2B has a later benchmark commit at 12:23:40 ET, just after the window end; that commit was not used.
- Retrieval limitations: Mooth's primary HTML failed twice, so only the date-only `.md` was read; in-window placement relies on CellCog's exact 09:00 ET publication and Hacker News at 10:01:25 ET. ComputingForGeeks raw fetch returned 403 and was not re-chased. The Hugging Face catalog sweep found 968 new repos in-window, mostly derivative or unclear provenance; only commit-verified releases were promoted. GitHub repository search was noisy; Maiar was the only new agent repo promoted after README review.
