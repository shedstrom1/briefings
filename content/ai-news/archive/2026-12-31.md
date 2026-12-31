# AI News Briefing — December 31, 2026, 07:00 EST

Window: December 30, 2026, 17:00 EST → December 31, 2026, 07:00 EST (22:00 UTC → 12:00 UTC). New items only; the underlying event date governs. Helper anchor: 2026-12-31 07:01 EST.

## TL;DR

- **SC117 released three FIT-GGUF tiers for MiniCPM-o 5.5**, with official audio/vision/TTS companions and a detailed publisher evaluation. The smallest LLM tier is 14.44 GiB; with companions it is not a single-16 GB-GPU deployment.
- **Rebut v1.0.0 shipped a stable Rust verification gate for AI-written tests**, while inference merges added batch-invariant Hopper and Blackwell NVFP4 work. SGYAL AI also published a self-described local-AI Research Beta with an offline audit tool.
- **A researcher reported a Claude Desktop Sift Science beacon sending plaintext private-chat titles, account IDs and device fingerprints.** The evidence files do not include message bodies; this remains a researcher-reported disclosure, not an independent Anthropic finding.
- **Updates:** Dario Amodei made security a top priority and backed compute-milestone legislation; Woolworths put a A$1 billion sales-impact figure on its previously reported cyber incidents; LLaDA3.0-Live received Jetson NVFP4 weights and runtime archives.

## Models and local inference

**SC117 releases MiniCPM-o 5.5 FIT-GGUF v3.5 with three quantization tiers**

Event date: the repository was initialized at 2026-12-31 01:01:42 UTC (December 30, 20:01:42 EST). The Q4_K_S, Q4_K_M and Q3_K_M weights were uploaded at 01:59:38, 02:52:38 and 03:24:32 UTC respectively, followed by the model card at 03:28:09 UTC and Q8_0 companion modules at 10:46:56 UTC—all inside the window. A later Q5_K_M upload at 12:06:09 UTC (07:06:09 EST) is after the fire and is excluded.

SC117’s independent, unaffiliated research release provides 19.68, 17.13 and 14.44 GiB LLM tiers for the Apache-2.0 MiniCPM-o 5.5 backbone, plus 3.26 GiB of official audio, vision, TTS and Token2Wav companions. The publisher reports lower KL divergence and improved tool scores for its FIT allocation, but its evaluation is limited to 18 held-out text rows, deterministic tool/QA fixtures and single-run speed/VRAM measurements; it is not an independent multimodal benchmark.

**Why it matters:** This gives local users a choice between fidelity and footprint without changing the underlying model family. The exact per-tensor recipes and SHA-256 manifest are useful for reproducibility, but the claimed quality gains should be treated as publisher-reported until independently reproduced.

**Local inference:** The evaluation used one 32 GiB GPU.

- Source: Hugging Face, SC117/MiniCPM-o-5_5-FIT-GGUF model page and commit history (weights 2026-12-31 01:59:38Z, 02:52:38Z, 03:24:32Z; companions 10:46:56Z): https://huggingface.co/SC117/MiniCPM-o-5_5-FIT-GGUF and https://huggingface.co/api/models/SC117/MiniCPM-o-5_5-FIT-GGUF/commits/main
- Source: SC117 README, publisher evaluation and limitations (read in full): https://huggingface.co/SC117/MiniCPM-o-5_5-FIT-GGUF/blob/main/README.md
- Source: SC117 TECHNICAL.md, recipes and verification scope (read in full): https://huggingface.co/SC117/MiniCPM-o-5_5-FIT-GGUF/blob/main/TECHNICAL.md

**Harsha001 publishes MiniCPM-o 5.5 ROCmFPX GGUF packs**

Event date: initial commit 2026-12-31 11:32:44 UTC (06:32:44 EST); the 2-bit weights followed at 11:36:28 UTC, Q4 weights at 11:41:29 UTC and the model card at 11:42:10 UTC—all before the 07:00 EST fire.

The community release contains a 20.8 GB Q4 file and an 11.4 GB IQ2_XXS_ROCMIQ file for OpenBMB’s 35B omni model, with official F16 audio/vision/TTS companions. The card reports KL divergence of 0.068 (Q4) and 0.226 (2-bit), same-top-token rates of 94.7% and 86.7%, and 82 tokens/s text generation on a Strix Halo Radeon 8060S under Windows/Vulkan. Text/code/tool and picture tests in `llama-server` are explicitly marked untested; the voice tests use recorded clips rather than a live microphone or camera.

**Why it matters:** A 2-bit option could matter for memory-constrained local deployments, but the fidelity/speed numbers are self-reported and several modality paths remain unverified.

**Local inference:** The 2-bit file is aimed at 16 GB-class GPUs and 32 GB machines, with additional context, vision and voice memory still required.

- Source: Hugging Face, Harsha001/MiniCPM-o-5_5-ROCmFPX commit history (initial commit 2026-12-31 11:32:44Z; weights and model card through 11:42:10Z): https://huggingface.co/Harsha001/MiniCPM-o-5_5-ROCmFPX and https://huggingface.co/api/models/Harsha001/MiniCPM-o-5_5-ROCmFPX/commits/main
- Source: Harsha001 README, hardware table and test limitations (read in full): https://huggingface.co/Harsha001/MiniCPM-o-5_5-ROCmFPX/blob/main/README.md
- Source: ROCmFPX `minicpm-o-55` branch referenced by the card: https://github.com/HV3002/ROCmFPX/tree/minicpm-o-55

**Runedia adds an unofficial MiniCPM-o 5.5 NVFP4 Basalt pack**

Event date: initial commit 2026-12-30 23:37:51 UTC (18:37:51 EST), the 20.83 GiB pack at 23:39:00 UTC and the hardware/limitations card at 23:41:57 UTC.

The `.basalt` file supports text and image input with text output, but excludes audio, video and the drafter. It requires a custom Basalt fork and a Blackwell main card; there is no system RAM offload. The card says one 16 GB card does not work and that quality has not been measured against BF16; a private 257-question test produced stray characters in 4–5 answers.

The custom runtime and absence of RAM offload are material deployment constraints.

- Source: Hugging Face, Runedia/MiniCPM-o-5.5-Basalt commit history (2026-12-30 23:37:51Z–23:41:57Z): https://huggingface.co/Runedia/MiniCPM-o-5.5-Basalt and https://huggingface.co/api/models/Runedia/MiniCPM-o-5.5-Basalt/commits/main
- Source: Runedia README, hardware table and known limits (read in full): https://huggingface.co/Runedia/MiniCPM-o-5.5-Basalt/blob/main/README.md
- Source: GitHub, Runedia/basalt-minicpm-o-5.5 fork and commits: https://github.com/Runedia/basalt-minicpm-o-5.5

**Inference and agent-runtime merge wave (also noted)**

Event date: merges from 2026-12-30 22:46:36 EST through 2026-12-31 05:44:15 EST. vLLM #78510 adds a batch-invariant Qwen3-30B FP8 configuration for Hopper; the PR reports up to +20% output throughput at concurrency 32 and +52% total throughput in one 4096-input/1-output test on one H100 SKU, with one accuracy run per arm. SGLang #63408 adds a Blackwell MXFP4 dequantization path with bit-exact parity tests and reported 1.4–1.76× kernel speedups; #63253 adds packed NVFP4 PLE embedding support with a fused Triton lookup. OpenCode #77621 fixes aliased direct tool-call schema repair, and Pydantic AI #20109 adds `PeerMessagePart.from_message` plus `ToolSearch`/`Peers` documentation.

**Why it matters:** Batch invariance and Blackwell/NVFP4 kernel work affect reproducible serving and local performance, while the agent-framework fixes address tool correctness and untrusted peer-message handling. These are merge-level changes, not stable GA releases.

- Source: GitHub, vLLM PR #78510, merged 2026-12-31 10:44:15Z: https://github.com/vllm-project/vllm/pull/78510
- Source: GitHub, SGLang PR #63408, merged 2026-12-31 09:29:36Z: https://github.com/sgl-project/sglang/pull/63408
- Source: GitHub, SGLang PR #63253, merged 2026-12-31 10:15:37Z: https://github.com/sgl-project/sglang/pull/63253
- Source: GitHub, OpenCode PR #77621, merged 2026-12-31 03:46:36Z: https://github.com/anomalyco/opencode/pull/77621
- Source: GitHub, Pydantic AI PR #20109, merged 2026-12-31 10:07:12Z: https://github.com/pydantic/pydantic-ai/pull/20109

**Update on previously reported: LLaDA3.0-Live receives Jetson NVFP4 weights and runtime archives**

Event date: initial commits and weight uploads occurred from 2026-12-31 03:00:20Z through 03:39:07Z (December 30, 22:00:20–22:39:07 EST). This is a material packaging update on ledger entry `mlx-community/LLaDA3.0-Live-8bit`, not a new base-model announcement.

The `manateelazycat` NVFP4+FP8 unified checkpoint occupies about 9.96 GB and targets native C++20/CUDA inference on NVIDIA Jetson AGX Thor and Jetson AGX Orin 64 GB. A companion repository publishes Thor, Orin JP6/JP7 and control-plane runtime archives. The sources describe the precision layout and deployment targets but provide no independent end-to-end benchmark.

- Source: Hugging Face, manateelazycat/LLaDA3.0-Live-NVFP4 commits (2026-12-31 03:01:16Z–03:37:56Z) and README: https://huggingface.co/manateelazycat/LLaDA3.0-Live-NVFP4 and https://huggingface.co/api/models/manateelazycat/LLaDA3.0-Live-NVFP4/commits/main
- Source: Hugging Face, manateelazycat/LLaDA3.0-Live-Runtime commits (2026-12-31 03:00:20Z–03:39:07Z) and README: https://huggingface.co/manateelazycat/LLaDA3.0-Live-Runtime and https://huggingface.co/api/models/manateelazycat/LLaDA3.0-Live-Runtime/commits/main

## Agent tools

**Rebut v1.0.0 ships a stable Rust verification kernel for AI-written tests**

Event date: tag commit `83c4271` at 2026-12-31 09:29:14 UTC (04:29:14 EST); GitHub release v1.0.0 published at 10:00:45 UTC (05:00:45 EST), with binaries at 10:00:33 UTC. The HN launch submission followed at 10:43:51 UTC (05:43:51 EST).

Rebut is a single deterministic Rust binary intended to sit outside a coding agent’s write boundary. It provides AST anti-tamper checks, diff-scoped mutation testing, RLVR environment certification and offline-verifiable Ed25519 DSSE (`in-toto` v1) receipts, with native support for Python, TypeScript/JavaScript, Rust and Go plus an open JSON runner protocol. The README claims a roughly 300 ms PR gate and 11 MiB RAM; its precision, mutant-kill and latency figures are publisher-reported and were not independently validated here.

**Why it matters:** AI-written tests can be silently deleted or weakened while CI remains green. A vendor-neutral verification gate and cryptographic receipts could make agent-generated changes easier to audit in CI and RLVR pipelines, although the tool does not replace sandboxing or human review.

- Source: GitHub, Rebut v1.0.0 release, published 2026-12-31 10:00:45Z: https://github.com/tensegral/rebut/releases/tag/v1.0.0
- Source: GitHub, tag commit `83c427147504fd7180833a26cfba613883dabd8a`, 2026-12-31 09:29:14Z: https://github.com/tensegral/rebut/commit/83c427147504fd7180833a26cfba613883dabd8a
- Source: Rebut README, capabilities and publisher benchmarks (read in full): https://github.com/tensegral/rebut
- Source: Hacker News launch item 51131030, submitted 2026-12-31 10:43:51Z: https://news.ycombinator.com/item?id=51131030

**SGYAL AI publishes Research Beta v0.4.22 (also noted)**

Event date: the release manifest says `published_at` 2026-12-31 03:19:23 UTC (December 30, 22:19:23 EST); the HN submission followed at 03:31:53 UTC (22:31:53 EST).

The free research beta offers macOS, Linux and Windows desktop/CLI builds for private local AI, plus an offline security audit and “DeClaude” workflow. The publisher claims 24.4 tokens/s on a 16 GB M1 Pro and 54.6 tokens/s on a 24 GB M5 Pro, with less than 7.5 GB memory footprint. These are self-published product claims, not independent benchmarks, and the audit/DeClaude framing should be reviewed before relying on it for forensic or security work.

**Why it matters:** It is a new local-first alternative with evidence-preservation features, but independent security and performance validation is absent.

- Source: SGYAL AI release manifest, `published_at` 2026-12-31 03:19:23Z: https://sgyal.ai/releases/latest.json
- Source: SGYAL AI homepage and download claims: https://sgyal.ai/
- Source: SGYAL AI offline audit page: https://sgyal.ai/audit/
- Source: Hacker News launch item 51128256, submitted 2026-12-31 03:31:53Z: https://news.ycombinator.com/item?id=51128256

## AI security and governance

**Researcher reports Claude Desktop Sift Science beacon exposing private-chat titles and device data**

Event date: David Bellamy’s primary X post is timestamped 2026-12-31 02:12:53 UTC (December 30, 21:12:53 EST, decoded from status ID `2138458339247833340`). HN carried the disclosure and evidence repository later in the window; The Hacker News and Arageek published follow-ups on December 31.

Bellamy’s raw Chromium cache files show Sift Science loaded through CNAME cloaking from `s-cdn.anthropic.com` to `b-0.hexagon-cdn.com`, with account/session IDs, chat URLs, roughly 75 hardware/browser fingerprint parameters and plaintext titles of private conversations, including a personal-health query. The cited beacon does not contain message-body text. The cached artifacts date from September and November 2026, so they demonstrate a pre-existing integration rather than a new December telemetry change; Anthropic lists Sift as a subprocessor for fraud and abuse detection. This is a researcher-reported finding, not an independent confirmation by Anthropic.

**Why it matters:** Chat titles and account-linked metadata can reveal sensitive context even when message bodies stay private. The disclosure raises concrete questions about CNAME cloaking, subprocessor transparency, data minimization and user controls in AI desktop products.

- Source: David Bellamy on X, primary disclosure at 2026-12-31 02:12:53Z (decoded status timestamp): https://x.com/DavidRBellamy/status/2138458339247833340
- Source: GitHub, `DavidBellamy/claude-sift-beacon-evidence`, raw cache files and SHA-256 manifest: https://github.com/DavidBellamy/claude-sift-beacon-evidence
- Source: The Hacker News, “Anthropic Also Faced Cyberattack Similar to One That Led to Google’s Gemini 4 Code Theft,” December 31, 2026 (includes Sift update): https://thehackernews.com/2026/12/anthropic-also-faced-cyberattack.html
- Source: Arageek, “Claude Desktop Reportedly Sent Private Chat Titles to Fraud Tracker Sift,” December 31, 2026: https://www.arageek.com/en/researcher-says-claude-desktop-sent-private-chat-titles-to-fraud-tracker-sift-science

**Update on previously reported: Amodei makes security a top priority and backs compute-milestone legislation**

Event date: Dario Amodei’s X post is timestamped 2026-12-30 23:32:52 UTC (18:32:52 EST, decoded from status ID `2138418069097906601`). ET BrandEquity published at 01:40 PM IST on December 31 (03:10 EST), and The Hacker News carried the statement on December 31.

Amodei says Anthropic is reallocating some of its best capabilities staff to security and will increase that prioritization in January. He says the company avoided compromise in this week’s attacks, but argues that a lead is pointless if IP and models can be stolen; he supports legislation tying available AI R&D compute to clear security milestones or standards. This is a material update on ledger entry `anthropic-foiled-intrusion`, not a new breach report.

**Why it matters:** The statement moves the conversation from incident response to industry-wide governance, explicitly accepting slower model development if it improves security. It also links Anthropic’s position to a concrete regulatory mechanism rather than a general safety pledge.

- Source: Dario Amodei on X, primary statement at 2026-12-30 23:32:52Z (decoded status timestamp): https://x.com/DarioAmodei/status/2138418069097906601
- Source: ET BrandEquity/ANI, “Making security top priority,” published December 31, 2026 at 01:40 PM IST: https://brandequity.economictimes.indiatimes.com/news/digital/making-security-top-priority-anthropic-ceo-dario-amodei-says-ai-security-a-must-even-if-development-slows-down/137192764
- Source: The Hacker News, December 31, 2026 follow-up: https://thehackernews.com/2026/12/anthropic-also-faced-cyberattack.html

**Update on previously reported: Woolworths quantifies A$1 billion in cyber-incident sales losses**

Event date: the official ASX update is dated December 31, 2026. The Guardian’s `article:published_time` is 2026-12-31T05:37:00Z (00:37 EST); Reuters and CNA carried the update on December 31, with CNA timestamped 07:19 AM SGT (December 30, 18:19 EST) and updated 10:27 AM SGT (21:27 EST).

Woolworths says its two December cyber incidents reduced group sales by approximately A$1 billion between December 8 and 30: about A$860 million in Australian Food, NZ$90 million in New Zealand Food and A$80 million in BIG W. Reuters converts the figure to US$647.20 million. The company says core retail systems are expected to be operational by the end of January, online shopping in Australia should return before then, and the H1 financial impact will be reconciled for February results. Earlier disclosures exposed records for about 14 million customers.

**Why it matters:** This is a material financial and operational update on ledger entry `update:australia-ai-cyber-wave`, not a new breach. It quantifies the business impact of the previously reported AI-enabled cyberattack wave and shows that recovery timelines remain conditional.

- Source: Woolworths Group official ASX announcement, “Update on Woolworths Group cyber incidents,” December 31, 2026: https://www.woolworthsgroup.com.au/au/en/our-newsroom/media-releases/latest-news/2026/ASX-annoucement-31-dec-update-on-Woolworths-Group-cyber-incidents.html
- Source: The Guardian, “Woolworths announces $1bn in lost sales from cyber-attacks,” `article:published_time` 2026-12-31T05:37:00Z: https://www.theguardian.com/technology/2026/dec/31/woolworths-announces-1bn-in-lost-sales-from-cyber-attacks
- Source: Reuters, “Australia’s Woolworths says recent cyberattacks hit sales by $647 million,” December 31, 2026: https://www.reuters.com/world/asia-pacific/australias-woolworths-says-recent-cyberattacks-hit-sales-by-647-million-2026-12-30/
- Source: Channel NewsAsia/Reuters, December 31, 2026 at 07:19 AM SGT (updated 10:27 AM SGT): https://www.channelnewsasia.com/business/australias-woolworths-loses-647-million-in-sales-cyberattacks-recovery-underway-6743896

## Just missed the window

The package reports an 8.85 GiB checkpoint and 9.91 GiB steady GPU allocation with fused Triton kernels, but it is not counted as an in-window release. Sources: https://huggingface.co/api/models/OctoNodeAI/LLaDA3.0-Live-NVFP4/commits/main and https://github.com/OctoNodeAI/llada3-live-nvfp4
- **SingGuard-RSI-4B — footnoted once as `missed:singguard-rsi-4b`.** The actual weights were uploaded on December 29 at 08:08:57 UTC (03:08:57 EST), before this window. A model card and inference wrapper were added at 2026-12-31 03:26:54 UTC (December 30, 22:26:54 EST), and an X launch post appeared at 08:11:56 UTC (03:11:56 EST), but the later wrapper/launch does not make the base weights a new in-window release. Sources: https://huggingface.co/api/models/inclusionAI/SingGuard-RSI-4B/commits/main and https://x.com/hacken2006/status/2138548697520873742

## Coverage notes

- **Verified:** 10 qualifying report units: seven new event groups and three material updates. Two additional pre-window footnotes are excluded from that count, for 12 ledger entries total. The inference/agent-runtime wave is one combined report unit containing four PRs, not four separate news events.
- **Ledger dedupe:** 16 candidate event/ledger-line units were suppressed as already reported (not outlet copies), including related release-line and repeat `missed:` footnotes: Google code theft; NSA PQC follow-up; CISA KEV batch/PaperCut zero-day line; SpaceX distillation; Anthropic foiled intrusion; Mistral Vibe; Umber Finch; Ansible Galaxy; LLaDA3.0-Live 8-bit; Australia/Woolworths cyber wave; Singapore ABS compensation; DEATH BETS Act; Redwood IP-theft analysis; OpenClaw v2026.12.22/related release line; Xing4.1-Preview NVFP4 refresh; and Mistral-5-Nemochonk. The Anthropic foiled intrusion, LLaDA3.0-Live 8-bit, and Australia/Woolworths entries are represented above only as material updates, not as new items.
- **Release sweep:** No stable GA release was found in-window for llama.cpp, vLLM, SGLang, Ollama, OpenClaw, Pydantic AI, OpenCode, CrewAI, Microsoft Agent Framework or ComfyUI. Automated prereleases were excluded. OpenClaw v2026.12.24 was published on GitHub inside the window, but its tag commit is from December 29, so it was treated as a re-publish rather than a new release.
- **Catalog limits:** A bounded six-page Hugging Face catalog sweep (600 recently modified records) found 210 newly created in-window repositories, mostly duplicate, low-quality or community quantization noise; it is partial, not exhaustive. Official-organization lists and exact commit histories were used to distinguish weights uploads from README-only touches. One candidate repository returned HTTP 401 and was not pursued.
- **Retrieval limitations:** Reddit’s anonymous feed returned HTTP 404 for both the doctor check and the LocalLLaMA fallback. Exact-window HN Algolia sweeps were completed. Realdetector and grrrds could not be fetched (blocked/SSL failures) and were not promoted. FT and The Information river items that could not be fully read or timestamp-anchored were not promoted. Help Net/Secure’s agent-security article was treated as an aggregate of vendor surveys with mixed report dates, not as a new in-window event.
- **Corroboration:** Sift has primary X/evidence-repo citations plus THN and Arageek; Amodei has primary X plus ET BrandEquity and THN; Woolworths has the official ASX update plus Guardian, Reuters and CNA. Rebut has GitHub release/tag evidence plus HN. The community model packs are primary publisher releases; no independent English-language outlet coverage was found for SC117, Harsha001 or Runedia, so their performance and quality claims are explicitly labeled publisher-reported.
