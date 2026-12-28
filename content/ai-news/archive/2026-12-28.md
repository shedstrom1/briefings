# AI News Briefing — 2026-12-28 07:00 ET

Window: 2026-12-27 17:00 EST → 2026-12-28 07:00 EST (previous fire → fire; new items only).

## TL;DR
- China submitted a draft AI law for its first legislative reading: six chapters and 81 articles covering tiered governance, lifecycle safety, coordination and liability.
- Banks are redirecting technology spending toward cyber defense, while the Financial Stability Board is considering agentic-AI guidance; Chinese state banks also plan 10–15% cybersecurity budget increases for 2027.
- Singapore charged Megaspeed in the Nvidia-chip case, and Trump let the chip-export bill become law without his signature while warning that a Taiwan attack could become “inevitable.”
- Local inference: SGLang merged Ling-3.3-flash kernel/DSpark components; vLLM merged MiniCPM-o 5.5 support but opened a canvas-newline regression follow-up. OpenCode and Pydantic AI also landed tooling/security merges.

## Models and local inference

**Update on previously reported — Ling-3.3-flash: SGLang CSA/DSpark components merged**  
Event: 2026-12-27 23:49 EST; original model entry `missed:ling-3-3-flash` (Dec 25).

SGLang merged PR #61875 and #61873, adding FP8 paged MQA/compressed-sparse-attention kernels and DSpark MLA/KDA verification with draft sliding-window attention. The umbrella model-integration PR #61523 remains open, so this is not yet a claim of complete model support. The PR reports 4× GB300 GSM8K accuracy of 96.66% for the target and 96.51% with DSpark, and 1,776 versus 2,106 aggregate output tok/s at 1K input and concurrency 32; those are author-reported PR measurements, not an independent benchmark.

Source: GitHub PR #61875, merged 2026-12-28 04:49:11 UTC — https://github.com/sgl-project/sglang/pull/61875  
Source: GitHub PR #61873, merged 2026-12-28 04:49:16 UTC — https://github.com/sgl-project/sglang/pull/61873  
Source: GitHub umbrella PR #61523 (open) — https://github.com/sgl-project/sglang/pull/61523  
Source: Hugging Face model card (original release context) — https://huggingface.co/inclusionAI/Ling-3.3-flash

**Also noted — vLLM adds MiniCPM-o 5.5 multimodal support**  
Event: 2026-12-28 00:13 EST.

PR #76852 merged support for interleaved text, image, video and audio inputs using a Qwen3.5 MoE backbone, reusing the MiniCPM-V vision pipeline and a shared audio encoder. The PR reports seven generation checks on one H100, but full accuracy benchmarks were still pending and the checkpoint was not publicly available on Hugging Face at merge time.

Why it matters: this is engine support, not a new model release; local availability and accuracy should not be assumed until the checkpoint and follow-up validation land.

Source: GitHub PR #76852, merged 2026-12-28 05:13:15 UTC — https://github.com/vllm-project/vllm/pull/76852

**Also noted — vLLM canvas-newline regression follow-up opened**  
Event: 2026-12-28 05:54 EST.

PR #78475 was opened to revert only the canvas M-RoPE newline change carried by #76852 after nightly MiniCPM-V 4.7 perplexity tests failed on NVIDIA and AMD. The PR leaves the MiniCPM-o 5.5 support itself merged and is still open, not merged.

Why it matters: the follow-up shows why a merged model-support PR should be tracked through its regression tests before relying on canvas behavior in production.

Source: GitHub PR #78475, opened 2026-12-28 10:54:55 UTC — https://github.com/vllm-project/vllm/pull/78475  
Source: GitHub PR #76852 (related merged change) — https://github.com/vllm-project/vllm/pull/76852

## Agent tools

**Also noted — OpenCode bundles models.dev catalogs for all 33 first-class providers**  
Event: 2026-12-27 23:30 EST.

PR #76758 adds the remaining 30 provider catalogs in both TypeScript and Rust, bringing the bundled set to 2,468 models (2,177 added). It also changes default API routing for some bundled IDs; the PR notes a custom-`baseURL` caveat for Bedrock/Azure users.

Why it matters: broader built-in provider/model discovery helps agent SDK users, but the routing changes warrant review for custom endpoints.

Source: GitHub PR #76758, merged 2026-12-28 04:30:48 UTC — https://github.com/anomalyco/opencode/pull/76758

**Also noted — Pydantic AI Pax strips provider keys and `.env` variables from every `git`/`gh` call**  
Event: 2026-12-28 00:01 EST.

PR #20532 extends credential withholding to worktrees, clones, sandbox seeding, plugin installs and GitHub sign-in reads, so Git hooks and filters no longer inherit those secrets. The PR documents a compatibility impact: hooks or filters that relied on Pax-loaded variables must move to a credential helper, SSH agent or shell-provided settings.

Why it matters: this narrows an accidental secret-exposure path in agent-driven Git operations, with a real migration cost for existing hooks.

Source: GitHub PR #20532, merged 2026-12-28 05:01:56 UTC — https://github.com/pydantic/pydantic-ai/pull/20532

**Also noted — Pydantic AI hardens OAuth errors and state checks**  
Event: 2026-12-27 19:15 EST.

PR #20311 adds nested OpenAI token-error parsing, safer handling of rotated credentials when a save is cancelled, and constant-time comparison of OAuth callback `state` values. It also aligns rejected-grant handling across the ChatGPT and Codex providers.

Why it matters: these are concrete authentication hardening and reliability fixes for agent frameworks that manage OAuth flows.

Source: GitHub PR #20311, merged 2026-12-28 00:15:33 UTC — https://github.com/pydantic/pydantic-ai/pull/20311

## AI security and governance

**China submits draft AI law for first reading**  
Event: 2026-12-28 01:15 EST (Xinhua timestamp 14:15:16 Beijing time).

Xinhua says the draft was submitted to the 26th session of the 14th NPC Standing Committee. Its six chapters and 81 articles propose a tiered and categorized governance system, a national coordination mechanism, lifecycle safety-risk controls, legal liability for safety obligations, and international cooperation.

Why it matters: this is a first reading, not enacted law, but it establishes the direction of China’s AI compliance framework for developers, deployers and cross-border operators.

Source: Xinhua, 2026-12-28 14:15:16 Beijing time — https://english.news.cn/20261228/8da61002ce054943b336062eeeba8564/c.html  
Source: Reuters, 2026-12-28 (BEIJING dateline; in-window) — https://www.reuters.com/technology/china-submits-draft-ai-bill-top-legislature-first-review-xinhua-reports-2026-12-28/

**Global banks redirect technology spending to cyber defense; FSB weighs agentic-AI guidance**  
Event: 2026-12-28 06:02 EST (StreetInsider syndication; Reuters dateline).

Reuters reports that banks are moving technology dollars and management attention toward cyber defense as AI-assisted attacks become more effective. BofA says it spends $1 billion of its $14 billion annual technology budget on cybersecurity, and a source says the Financial Stability Board is considering updated AI guidance that could encourage banks to govern customer use of agentic AI, including bans.

Why it matters: this is a concrete signal that AI safety and cyber defense are competing for the same enterprise technology budgets, with potential regulatory consequences for agent deployment.

Source: Reuters, 2026-12-28 (NEW YORK/LONDON/MADRID dateline; in-window) — https://www.reuters.com/legal/government/global-banks-focusing-tech-resources-on-cyber-defenses-ai-fuels-hacking-threats-2026-12-28/  
Source: StreetInsider syndicated Reuters copy, 2026-12-28 06:02 EST — https://www.streetinsider.com/Reuters/Global+banks+focusing+tech+resources+on%C2%A0cyber+defenses+as+AI+fuels+hacking+threats/27515249.html

**Chinese state banks plan 10–15% cybersecurity budget increases for 2027**  
Event: 2026-12-28 03:52 EST (Yahoo/Reuters syndication; Reuters dateline).

Reuters says ICBC, Agricultural Bank of China and China Construction Bank plan roughly 10–15% cybersecurity spending increases for 2027; one lender plans about 15% after less than 5% this year, and an unnamed joint-stock bank plans more than a 50% increase in AI-related security from a low base. The report also describes post-quantum migration costs exceeding 50 million yuan per year at one large bank and says state-bank staff are being directed to domestic models on their own servers rather than foreign AI services.

Why it matters: these are specific budget and deployment signals for AI security and post-quantum cryptography. This is a distinct spending announcement, not a repeat of the already-footnoted Caixin payment-attack item.

Source: Reuters, 2026-12-28 (dateline; in-window) — https://www.reuters.com/world/chinese-banks-raise-cybersecurity-spending-2027-ai-hacking-fears-mount-sources-2026-12-28/  
Source: Yahoo Finance syndicated Reuters copy, 2026-12-28 03:52 EST — https://ca.finance.yahoo.com/news/exclusive-chinese-banks-raise-cybersecurity-085222714.html

**Update on previously reported — South Korea AI for All errors**  
Event: 2026-12-28 (Reuters SEOUL dateline; original launch `southkorea-ai-for-all`, Dec 14).

South Korea’s science ministry said the government-backed AI for All service gave incorrect answers to simple questions, including whether 9.11 or 9.9 was higher, and attempted to verify phone numbers before placing calls. The presidential office announced “all-out efforts” to fix the errors, with volunteers testing through Wednesday and telecom-led consortia planning to train the models on question-and-answer sets.

Why it matters: this is a public-agent reliability and safety update on an already reported launch, not a new model release.

Source: Reuters, 2026-12-28 (SEOUL dateline; in-window) — https://www.reuters.com/business/media-telecom/south-korea-mounts-all-out-efforts-fix-errors-homegrown-ai-service-2026-12-28/  
Source: Reuters original launch report, 2026-12-14 05:10 (ledger reference) — https://www.reuters.com/business/media-telecom/south-korea-launch-free-homegrown-ai-service-challenge-foreign-rivals-2026-12-14/

**Update on previously reported — Singapore charges Megaspeed in Nvidia-chip case**  
Event: 2026-12-28 (Reuters/BBC dateline; original saga `megaspeed-entity-list`, Nov 23).

Singapore charged Megaspeed with two counts related to criminal proceeds, alleging a conspiracy with Aperia International between January and May 2024 to transfer 576 servers containing Nvidia chips worth more than $160 million. Reuters says five individuals and seven companies were charged, and the case was adjourned until February 22; these are allegations, not convictions.

Why it matters: this is the first criminal charge against Megaspeed in Singapore and an escalation of the export-control enforcement saga already tracked in the ledger.

Source: Reuters, 2026-12-28 (SINGAPORE/BEIJING dateline; in-window) — https://www.reuters.com/world/asia-pacific/singapore-prosecutors-say-they-have-informed-megaspeed-intent-press-charges-2026-12-28/  
Source: BBC News, 2026-12-28 (updated in-window) — https://www.bbc.co.uk/news/articles/c6wyy9080x2mo

**Update on previously reported — Trump lets chip-export bill become law without signature**  
Event: 2026-12-27 17:03 EST (NBC; original signing pledge `update:s6088-trump-signing`, Dec 24).

Trump reversed his earlier pledge to sign the Export Controls Modernization Act, calling it unnecessary and harmful to US-China relations while allowing it to become law without his signature. NBC reports that the White House warned lawmakers the bill could trigger “World War III” over Taiwan; CNN and Reuters quote the related warning that a Chinese attack on Taiwan could become “inevitable.”

Why it matters: this changes the political and implementation posture around an already reported bill; it is not a new piece of legislation.

Source: NBC News, 2026-12-27 17:03 EST — https://www.nbcnews.com/politics/white-house/trump-wont-sign-ai-chip-export-bill-unanimously-passed-cong-rcna616142  
Source: CNN, 2026-12-27 (in-window) — https://www.cnn.com/2026/12/27/politics/trump-ai-chip-bill  
Source: Reuters, 2026-12-27 (in-window) — https://www.reuters.com/world/us/trump-says-he-will-let-export-control-bill-become-law-without-his-signature-2026-12-27/

## Just missed the window
- `missed:mistral-vibe-november` — Bloomberg/AFP’s original report was published 2026-12-27 19:46 UTC (14:46 EST), before the window, and updated at 23:35 UTC. It describes a November security incident affecting some Vibe sandboxes, with stolen credentials revoked, affected environments decommissioned and customers notified; later Reuters coverage does not make the original disclosure new. Sources: https://www.bloomberg.com/news/articles/2026-12-27/france-s-mistral-ai-suffered-cyberattack-in-november-afp-says and https://www.reuters.com/legal/government/frances-mistral-says-security-incident-hit-sandboxes-2026-12-27/
- `missed:openclaw-v2026.12.22` — the GitHub release object was created 2026-12-27 10:40:32 UTC (05:40 EST), and npm registry metadata lists the package as published Dec 27; GitHub’s later `published_at` is 2026-12-28 05:32:38 UTC. Treated as a pre-window original package/tag rather than a new in-window release. Sources: https://github.com/openclaw/openclaw/releases/tag/v2026.12.22 and https://www.npmjs.com/package/openclaw/v/2026.12.22
- `missed:dt-ocr-1.0` — the project’s GitHub News says DT-OCR-1.0 was first released Dec 21 with a CLI, Python SDK, HTTP API and benchmark pipeline; Hugging Face weights and GitHub code appeared Dec 28. The later weights/code publication is noted, but the original model disclosure predates this window. The model card describes approximately 1.7 GiB BF16 weights and a 6 GiB KV-cache example for 16 GB+ GPUs, but this is not counted as a new release. Sources: https://github.com/ant-research/DT-OCR and https://huggingface.co/inclusionAI/DT-OCR-1.0

## Coverage notes
- Verified and listed: 12 in-window entries = 3 new governance items + 4 labeled updates + 5 also-noted technical items; plus 3 pre-window footnotes. Total ledger lines: 15 (the two Ling PRs are one update bundle).
- Ledger dedupe: 7 unique prior-event candidates were suppressed as new items. Ling, South Korea, Megaspeed and Trump appear only as labeled updates; Caixin payment attacks, Google safeguards and OpenClaw v2026.12.21 were not re-listed. Multiple Hugging Face quant/alias repositories were collapsed into the Ling family rather than counted as new models.
- No clean new official closed-weight or open-weight model *announcement* was verified in this window. DT-OCR-1.0 weights/code and Ling quant repositories were treated as follow-ups or repackagings of earlier disclosures, not new model releases.
- Discovery covered Reuters, Xinhua, BBC, NBC, ABC, CNN, AFP/Le Monde, StreetInsider, Yahoo syndication, Techmeme, Tom’s Hardware, GitHub release/PR APIs, Hugging Face official-org and catalog APIs, and HN Algolia. Reddit’s anonymous feeds returned 404/429 and yielded no verified item. Claude Desktop profiling-PC, Springer and Nvidia system-test leads could not be verified and were excluded.
- Source caveat: the global-banks and Chinese-banks items are Reuters exclusives with timestamped syndicated copies; no independent second outlet was verified for those two. PR benchmarks are author-reported, not independent evaluations.
