# AI News Briefing — December 28, 2026, 12:00 EST

**Window:** 2026-12-28 07:00–12:00 EST (12:00–17:00 UTC), previous fire → now. New items only; the underlying event date governs, not a later article or social re-post.

**TL;DR**
- Intel AI published a 234 GB NVFP4 AutoRound checkpoint of Qwen3.5-397B-A17B, with single-run accuracy results and a native vLLM/NVFP4 serving path for an eight-GPU SM120 test host.
- vLLM merged a temporary MiniCPM-V canvas-newline fix, restoring perplexity parity after the previously reported MiniCPM-o 5.5 support change.
- Pydantic AI and Hermes Agent landed main-branch fixes for telemetry redaction, tenant scoping, secret handling and approval boundaries; these are not stable releases.
- BKAI released a small Vietnamese ASR checkpoint with ONNX INT8, Candle/CUDA and Qualcomm NPU formats under a research/non-commercial license.

## Models and local inference

**Intel AI publishes an NVFP4 AutoRound checkpoint for Qwen3.5-397B-A17B**  
**Event date:** 2026-12-28 11:24:44 EST (Hugging Face `createdAt` 16:24:44Z).

Intel's `intel-ai` repository is a standard NVFP4 W4A4 quantization of the 397B-total/17B-active-parameter MoE model. Only routed-expert projections are quantized; the vision tower, MTP, attention and other components remain BF16. The card reports 234 GB of weights versus 792 GB for BF16, and single-run EvalScope results averaging 92.03% versus 92.77% for the NVIDIA ModelOpt reference. Testing used eight RTX 6000D GPUs, vLLM's native FlashInfer NVFP4 MoE path and static FP8 KV cache; the small AIME/MRCR/RULER samples and kernel dependence are explicit caveats.

**Why it matters:** this is an Intel/AutoRound alternative to NVIDIA's existing NVFP4 checkpoint for multi-GPU serving, not a new foundation model. Treat accuracy as backend- and configuration-dependent.

Sources:
- Intel AI, *Qwen3.5-397B-A17B-NVFP4-AutoRound*, Hugging Face `createdAt` 2026-12-28T16:24:44Z (11:24:44 EST) — https://huggingface.co/intel-ai/Qwen3.5-397B-A17B-NVFP4-AutoRound
- Intel AI model card, read in full (quantization scope, serving setup and evaluation caveats) — https://huggingface.co/intel-ai/Qwen3.5-397B-A17B-NVFP4-AutoRound/raw/main/README.md
- Hugging Face API timestamp — https://huggingface.co/api/models/intel-ai/Qwen3.5-397B-A17B-NVFP4-AutoRound
- NVIDIA reference model card, comparison only; `createdAt` 2026-02-16T19:27:14Z, not a new item — https://huggingface.co/nvidia/Qwen3.5-397B-A17B-NVFP4

**BKAI releases Gipformer RS, a compact Vietnamese ASR model and runtime**  
**Event date:** 2026-12-28 11:54:06 EST (Hugging Face `createdAt` 16:54:06Z); companion GitHub repository created 10:57:41 EST.

The 68.6M-parameter Zipformer2 transducer accepts 16 kHz mono audio and produces lower-case Vietnamese text. The package includes safetensors (266 MB), ONNX FP32 (272 MB), ONNX INT8 (79 MB) and Qualcomm QCS6490 NPU formats (about 325 MB), with WER, latency and memory tables. It is licensed CC BY-NC 4.0 for research and non-commercial use, and builds on an existing August base model rather than introducing a new foundation model.

**Why it matters:** a small open-weight ASR option for edge and self-hosted workflows, with an explicit non-commercial license restriction.

Sources:
- BKAI, *Gipformer RS*, Hugging Face `createdAt` 2026-12-28T16:54:06Z (11:54:06 EST) — https://huggingface.co/bkai-foundation-models/bkai-gipformer-rs
- BKAI model card, read in full (formats, WER, latency, memory and license) — https://huggingface.co/bkai-foundation-models/bkai-gipformer-rs/raw/main/README.md
- Companion GitHub repository, `createdAt` 2026-12-28T15:57:41Z (10:57:41 EST) — https://github.com/bkai-research/bkai-gipformer-rs
- Hugging Face API timestamp — https://huggingface.co/api/models/bkai-foundation-models/bkai-gipformer-rs

**Update on previously reported: vLLM merges a temporary MiniCPM-V canvas-newline fix**  
**Event date:** merged 2026-12-28 08:49:39 EST (13:49:39Z). This is an update to ledger entry `PR-78475`, following the already reported `PR-76852` MiniCPM-o 5.5 support change.

PR #78475 restores the canvas M-RoPE boundary behavior because every Transformers release currently allowed by vLLM still has the old newline handling. The PR reports the MiniCPM-V 4.7 perplexity difference improving from −1.66% to +0.59% on one MI355X and the canvas unit tests passing again; MiniCPM-o 5.5 support itself remains merged. The fix is explicitly temporary until Transformers #52100 ships and the dependency pin moves.

**Why it matters:** the change prevents visual-canvas position drift and a multimodal perplexity regression for self-hosted MiniCPM-V users. It is a correctness update, not a new model release.

Sources:
- vLLM PR #78475, merged 2026-12-28T13:49:39Z (08:49:39 EST) — https://github.com/vllm-project/vllm/pull/78475
- GitHub merged-PR search for the window — https://api.github.com/search/issues?q=repo:vllm-project/vllm+is:pr+is:merged+merged:2026-12-28T12:00:00Z..2026-12-28T17:00:00Z

**Also noted — inference-engine merges with measured PR claims**  
**Event dates:** vLLM #78488 merged 09:52:52 EST; SGLang #57844 merged 11:08:13 EST; llama.cpp #33248 merged 09:36:37 EST.

- vLLM #78488 reuses Nemotron Shortcut prompt states after long replies and tail edits. The PR reports +28.6% output tokens/s/GPU and −53.1% p90 TTFT on its AIPerf configuration, plus 16/16 prompt-reuse hits versus 0/16 on main for edited prompts under eviction.
- SGLang #57844 optimizes Amazon Ergo 1.1T MXFP4 inference on one eight-H200 SM90 host. The PR reports whole-server output rising from 449.08 to 703.43 tok/s (+56.6%, 1.57×), a 1.78× p50 TTFT reduction and 478 MiB less peak GPU memory.
- llama.cpp #33248 adds a disk-backed host tier for MoE experts. On its RTX PRO 6000 test system, the PR reports Qwen3.5-35B-A3B Q8_0 decode rising from 5.37 to 11.27 t/s with an 8 GiB host tier and 20.06 t/s with 16 GiB; Windows and non-CUDA/Metal backends were not tested.

**Why it matters:** these are concrete serving and memory-hierarchy improvements for local inference, but the numbers are PR-author-reported and configuration-specific, not independent benchmarks. Validate them on the target model, quantization and hardware.

Sources:
- vLLM PR #78488, merged 2026-12-28T14:52:52Z (09:52:52 EST) — https://github.com/vllm-project/vllm/pull/78488
- SGLang PR #57844, merged 2026-12-28T16:08:13Z (11:08:13 EST) — https://github.com/sgl-project/sglang/pull/57844
- llama.cpp PR #33248, merged 2026-12-28T14:36:37Z (09:36:37 EST) — https://github.com/ggml-org/llama.cpp/pull/33248
- GitHub merged-PR searches: [vLLM](https://api.github.com/search/issues?q=repo:vllm-project/vllm+is:pr+is:merged+merged:2026-12-28T12:00:00Z..2026-12-28T17:00:00Z), [SGLang](https://api.github.com/search/issues?q=repo:sgl-project/sglang+is:pr+is:merged+merged:2026-12-28T12:00:00Z..2026-12-28T17:00:00Z), [llama.cpp](https://api.github.com/search/issues?q=repo:ggml-org/llama.cpp+is:pr+is:merged+merged:2026-12-28T12:00:00Z..2026-12-28T17:00:00Z) (28, 27 and 11 merged PRs respectively).

## Agent tools

**Pydantic AI lands four main-branch fixes for telemetry, tenant scoping, compaction and CI**  
**Event dates:** #20612 merged 07:43:15 EST; #20560 merged 09:24:35 EST; #20620 merged 10:14:06 EST; #20640 merged 11:28:26 EST.

- #20612 adds multi-tenancy and per-run scoping rules to the harness `AGENTS.md`, including authenticated tenant identity and fail-closed handling of invalid resolvers; this is documentation and review-checklist guidance, not a runtime behavior change.
- #20560 redacts the `X-Agent37-Key` header from Pax Logfire exports, including the underscore spelling used by OpenTelemetry header capture.
- #20620 adds a low-speed abort and retry to shallow CI Git checkouts so stalled fetches do not consume whole job time limits.
- #20640 preserves `workspace_ref` on responses left by native compaction so later runs retain the conversation workspace.

**Why it matters:** the telemetry redaction reduces credential exposure, while the scoping and compaction changes address tenant-isolation and workspace-continuity risks in agent harnesses. These are main-branch merges, not a stable release; Pydantic AI v2.85.0 was published after this window and is excluded.

Sources:
- Pydantic AI PR #20612, merged 2026-12-28T12:43:15Z (07:43:15 EST) — https://github.com/pydantic/pydantic-ai/pull/20612
- Pydantic AI PR #20560, merged 2026-12-28T14:24:35Z (09:24:35 EST) — https://github.com/pydantic/pydantic-ai/pull/20560
- Pydantic AI PR #20620, merged 2026-12-28T15:14:06Z (10:14:06 EST) — https://github.com/pydantic/pydantic-ai/pull/20620
- Pydantic AI PR #20640, merged 2026-12-28T16:28:26Z (11:28:26 EST) — https://github.com/pydantic/pydantic-ai/pull/20640
- GitHub merged-PR search for the window — https://api.github.com/search/issues?q=repo:pydantic/pydantic-ai+is:pr+is:merged+merged:2026-12-28T12:00:00Z..2026-12-28T17:00:00Z

**OpenCode adds a lazy `file()` DSL for full Code Mode**  
**Event date:** merged 2026-12-28 11:18:43 EST (16:18:43Z).

PR #76548 replaces model-facing `Bun.file`, `Bun.write` and `Bun.Glob` usage with a lazy `file(path)` API behind the existing `full_codemode` flag. The PR reports real `Bun.*` calls falling from 1,544 to zero, strict pass rate rising from 113/200 to 126/200 (+6.5 percentage points), and steps falling 7.5% in its eight-model test suite. A follow-up remains for streaming `fetch()` response bodies.

**Why it matters:** a smaller, more reliable model-facing file API can reduce hallucinated Bun APIs and improve agent coding workflows; the results are from the PR's own suite and should be reproduced before adoption.

Source:
- OpenCode PR #76548, merged 2026-12-28T16:18:43Z (11:18:43 EST) — https://github.com/anomalyco/opencode/pull/76548
- GitHub merged-PR search for the window (11 merged PRs) — https://api.github.com/search/issues?q=repo:anomalyco/opencode+is:pr+is:merged+merged:2026-12-28T12:00:00Z..2026-12-28T17:00:00Z

## AI security and governance

**Hermes Agent records 219 merged PRs, including security hardening for secrets and approvals**  
**Event date:** merges throughout 07:00–12:00 EST; selected fixes merged at 11:16:09, 11:16:42, 11:22:32 and 11:48:58 EST.

GitHub's merged-PR search returns 219 PRs for Hermes Agent in the window. Selected security-relevant changes are: #176183 keeping plugin-declared secrets out of `execute_code` scripts and other served profiles; #176227 masking array-style query credentials in strict redaction; #176229 preventing a bot's bare “yes” from answering a person's pending command approval; and #176190 withholding managed-config credential names from child environments. These are main-branch changes, not a new stable release; Hermes v1.1.2 was published before the window.

**Why it matters:** the changes tighten the agent runtime's secret boundary and make approval spoofing by another bot harder. The large merge count is development activity, not 219 separate news events; the four examples above are the reportable security unit.

Sources:
- Hermes Agent merged-PR search for the window (`total_count` 219) — https://api.github.com/search/issues?q=repo:NousResearch/hermes-agent+is:pr+is:merged+merged:2026-12-28T12:00:00Z..2026-12-28T17:00:00Z
- Hermes Agent PR #176183, merged 2026-12-28T16:16:09Z (11:16:09 EST) — https://github.com/NousResearch/hermes-agent/pull/176183
- Hermes Agent PR #176227, merged 2026-12-28T16:16:42Z (11:16:42 EST) — https://github.com/NousResearch/hermes-agent/pull/176227
- Hermes Agent PR #176229, merged 2026-12-28T16:22:32Z (11:22:32 EST) — https://github.com/NousResearch/hermes-agent/pull/176229
- Hermes Agent PR #176190, merged 2026-12-28T16:48:58Z (11:48:58 EST) — https://github.com/NousResearch/hermes-agent/pull/176190

**Just missed the window:** Geoffrey Hinton said he would ban open weights on powerful models and test AI like new drugs. The underlying ABC *This Week* interview was Sunday, December 27; Fortune published at 2:41 PM ET that day, and The Next Web's write-up appeared at 11:42 GMT (06:42 EST) on December 28, before this window. Hinton's position is a personal recommendation, not an enacted ban.

Sources:
- The Next Web, *Hinton fears an AI ‘Chernobyl’ in 2027 and wants open weights banned*, 2026-12-28 11:42 GMT (06:42 EST) — https://thenextweb.com/news/geoffrey-hinton-ai-chernobyl-2027-open-weights-ban
- Fortune, *Godfather of AI* interview coverage, 2026-12-27 2:41 PM ET — https://fortune.com/2026/12/27/geoffrey-hinton-godfather-of-ai-only-regret-superintelligence-warning/

## Coverage notes

- **Verified count:** 7 grouped report units — 6 new-item groups and 1 material update on a previously reported item — plus 1 just-missed footnote. Counting unit is a grouped report unit, not an individual PR or syndicated copy.
- **Ledger dedupe:** 14 candidates were suppressed as already reported in `reported.md`, including repeat `missed:` footnotes. The vLLM `PR-78475` merge is included only as a material update, not as a new item.
- **Discovery breadth:** Techmeme, The Register, BleepingComputer, SecurityWeek, Help Net Security, Tom's Hardware, The Verge, TechCrunch, HN Algolia, Hugging Face and GitHub were checked across model, local-inference, agent-tooling and security/governance angles.
- **Community/index limitations:** Reddit's anonymous Atom search and subreddit listing returned HTTP 404 and then 429; HN Algolia was walked instead. CISA's advisory index and KEV catalog were at December 23, with no in-window additions.
- **Notable exclusions:** Aptiv MRC (December 18), AI scribes (Saturday Washington Post coverage), Umber Finch (December 25/27 underlying reports), Springer Nature (December 24 incident), Epoch's EUV analysis (December 22), and PaperCut's patch (scheduled for December 29 at 10:00 AEDT, after this window) were excluded by the event-date rule. Pydantic AI v2.85.0 was published after the window at 12:07:56 EST and was not included.
- **Official-org spot checks:** NVIDIA, Qwen, Mistral, DeepSeek, Moonshot and LiquidAI showed no in-window Hugging Face `createdAt` releases; Intel and BKAI were the verified exceptions found in this pass.
