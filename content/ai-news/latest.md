# AI News Briefing — December 26, 2026 (17:00 ET)

Window: 2026-12-26 12:00–17:00 EST (17:00–22:00 UTC), previous fire → now.

- **TL;DR**
  - ARGUS Guard 4B v1.0.0 shipped as an open local prompt-injection/jailbreak guard; its 4.3GB Ollama model is useful, but false alarms and untested server GPUs require caution.
  - vLLM fixed a weight-reload correctness bug affecting Mistral 5 NemoChonk Nano and Nemotron Shortcut NVFP4; llama.cpp merged a Vulkan KDA prefill optimization with RTX 5090/4070 op-level gains.
  - ShipPanda 0.7.0 and Kite 0.6.2 shipped agent tooling updates. CrewAI 1.15.55 missed the window by about two minutes.

## Models and local inference

**Kintsugi2-35B-A3B open weights and GGUF**  
Event date: 2026-12-26 14:36:29 EST (HF API `createdAt` 19:36:29 UTC); GGUF created 16:46:30 EST (21:46:30 UTC). The model card displays 2026-12-25; the API timestamp is used for release timing.

Kintsugi2 is an Apache-2.0 BF16 full fine-tune of Qwen/Qwen4-35B-A3B with image-text-to-text support and a 1M-token context in the GGUF metadata. The Q4_K_M GGUF is 30.7 GiB plus an 861 MiB vision projector and requires a llama.cpp build with qwen4exp and Qwen4 pre-tokenizer support. The card describes a de-censoring/Japanese-script-purity fine-tune and self-reported benchmarks, including destructive-action caution.

Source: Hugging Face API, Kintsugi2-35B-A3B, createdAt 2026-12-26T19:36:29Z — https://huggingface.co/api/models/schneewolflabs/Kintsugi2-35B-A3B  
Source: Hugging Face model card — https://huggingface.co/schneewolflabs/Kintsugi2-35B-A3B  
Source: Hugging Face API, Kintsugi2-35B-A3B-GGUF, createdAt 2026-12-26T21:46:30Z — https://huggingface.co/api/models/schneewolflabs/Kintsugi2-35B-A3B-GGUF  
Source: Hugging Face GGUF card — https://huggingface.co/schneewolflabs/Kintsugi2-35B-A3B-GGUF

**vLLM weight-reload correctness fix (#77285)**  
Event date: merged 2026-12-26 12:15:58 EST (17:15:58 UTC).

The PR keeps CuTe-DSL clamped ReLU2 MoE constants and Nemotron Shortcut `clamp_limit` in `kept_constants` across weight reloads, preventing captured CUDA graphs from reading freed tensors. In the Mistral 5 NemoChonk Nano test, main went 60/64 cold then 0/64 after reloads, while the PR went 60/64, 58/64, 60/64.

**Why it matters:** Wrong answers after reloads are a serving/RL correctness issue, not just a performance issue.

Source: vLLM PR #77285, merged 2026-12-26T17:15:58Z — https://github.com/vllm-project/vllm/pull/77285

**llama.cpp Vulkan KDA prefill optimization (#35618 / b13723)**  
Event date: PR merged 2026-12-26 13:28:21 EST; automated prerelease b13723 published 13:47:06 EST.

The change uses one subgroup reduction per token in Vulkan GATED_DELTA_NET and avoids an NVIDIA compiler performance issue. Reported op-level prefill times improve from 150→90 µs (RTX 5090, 16 heads, 256 tokens) and 591→348 µs (4 heads, 1024 tokens); RTX 4070 improves 183→167 µs and 581→450 µs. Kimi-Linear-48B-A3B IQ1_M pp512 rises 9607→9994 t/s on RTX 5090, while tg128 is within noise.

**Why it matters:** This is an op-level Vulkan optimization, not an end-to-end throughput guarantee.

Source: llama.cpp PR #35618, merged 2026-12-26T18:28:21Z — https://github.com/ggml-org/llama.cpp/pull/35618  
Source: llama.cpp automated prerelease b13723, published 2026-12-26T18:47:06Z — https://github.com/ggml-org/llama.cpp/releases/tag/b13723

**Also noted — vLLM #76867 (ROCm zero-expert MoE fix)**  
Event date: merged 2026-12-26 12:15:43 EST (17:15:43 UTC). The AITER routing fix prevents LongCat-Flash from losing expert 0's output when a token also selects a zero expert; the reported wrong-output count fell from 71/32,256 to 0. This is an AMD-specific correctness fix; NVIDIA router output is unchanged.

Source: vLLM PR #76867 — https://github.com/vllm-project/vllm/pull/76867

**Also noted — vLLM #72843 (Mamba ReplaySSM checkpoint fix)**  
Event date: merged 2026-12-26 15:22:00 EST (20:22:00 UTC). The PR zeroes ReplaySSM trackers on detached prefill checkpoints and clamps negative positions, preventing stale tracker state from corrupting later outputs. Regression tests were run on NVIDIA H200.

Source: vLLM PR #72843 — https://github.com/vllm-project/vllm/pull/72843

**Also noted — SGLang #51752 (DSpark simulated-acceptance fix)**  
Event date: merged 2026-12-26 12:18:11 EST (17:18:11 UTC). The stop-token sampling correction applies only when simulated acceptance length is enabled; normal serving is unaffected, and the DeepSeek-V4.1 megakernel path does not benefit.

Source: SGLang PR #51752 — https://github.com/sgl-project/sglang/pull/51752

**Also noted — SGLang SWA cache stack (#60652/#60653/#60828)**  
Event date: merged 2026-12-26 16:14–16:16 EST (21:14:57–21:16:04 UTC). The opt-in flags keep sliding-window-attention resume points device-only under L1-only interior points and reduce L3 backup volume. Default behavior is unchanged.

Sources: SGLang PR #60652 — https://github.com/sgl-project/sglang/pull/60652  
SGLang PR #60653 — https://github.com/sgl-project/sglang/pull/60653  
SGLang PR #60828 — https://github.com/sgl-project/sglang/pull/60828

## Agent tools

**ShipPanda 0.7.0**  
Event date: 2026-12-26 15:02:25 EST (20:02:25 UTC).

`shippanda run` now drives Claude Code in headless mode from a task capsule, with a required hard dollar budget, fresh sessions, and independent re-runs of tests, typecheck, lint and build. It also recovers after crashes or usage limits and requires approval for reviewer commands from repo config.

**Why it matters:** It verifies agent claims and limits token spend while keeping permissions intact. It is a local CLI using your own Claude Code account, not a model download.

Source: ShipPanda v0.7.0 release — https://github.com/nitin33singh/shippanda/releases/tag/v0.7.0  
Community: HN item 51066367, submitted 2026-12-26T20:39:13Z — https://news.ycombinator.com/item?id=51066367

**Kite 0.6.2**  
Event date: 2026-12-26 12:29:09 EST (17:29:09 UTC).

Kite adds Kafka 4.0 client parity: KIP-890 transactions, incremental fetch sessions, SASL OAUTHBEARER/mTLS, SCRAM minimum 4096 iterations, Zstd decoding and producer compression. The single-binary Zig CLI is aimed at scripts, CI and AI agents.

**Why it matters:** It improves event-pipeline tooling and transport security without a JVM or daemon; no model weights are involved.

Source: Kite v0.6.2 release — https://github.com/addisonhuddy/kite/releases/tag/v0.6.2  
Community: HN item 51067065, submitted 2026-12-26T21:42:43Z — https://news.ycombinator.com/item?id=51067065

## AI security and governance

**ARGUS Guard 4B v1.0.0**  
Event date: GitHub release 2026-12-26 13:12:34 EST (18:12:34 UTC). The HF model card was created earlier that morning (09:30:42 EST), so this is the v1.0.0 tooling release, not a new weights drop.

ARGUS Guard is an Apache-2.0, Qwen3-based 4B guard for prompts, agents, MCP tools and APIs. It returns allow/sanitize/block decisions for harmful requests, jailbreaks, prompt injection and attacks hidden in tool output. In the final 900-prompt test, F1 was 79.9 versus 67.3 for Llama Guard 3; attacks caught were 305/400 versus 223/400, but false alarms were 58/500 (11.6%) versus 40/500 (8.0%).

**Why it matters:** It offers an open local guardrail layer, but the project itself says it misses attacks, blocks some safe text, is mostly English-tested, and has not been tested on server GPUs; permissions and human approval remain necessary.

**Local inference:** Ollama lists a 4.3GB, 256K-context model.

Source: ARGUS Guard v1.0.0 release — https://github.com/Jalendar10/argus-guard/releases/tag/v1.0.0  
Source: Hugging Face model card — https://huggingface.co/jalendarreddy/argus-guard-4b  
Source: Hugging Face API, createdAt 2026-12-26T14:30:42Z — https://huggingface.co/api/models/jalendarreddy/argus-guard-4b  
Source: Ollama model page — https://ollama.com/jalendarreddy/argus-guard-4b  
Community: HN item 51065798, submitted 2026-12-26T19:53:25Z — https://news.ycombinator.com/item?id=51065798

## Just missed the window

**CrewAI 1.15.55 — Dec 26, 17:01:52 EST (22:01:52 UTC), after the window.**  
The release adds SSRF guards, credential redaction, NL2SQL read-only fixes and other agent security improvements. It is not counted as a new item in this window.

Source: CrewAI 1.15.55 release — https://github.com/crewAIInc/crewAI/releases/tag/1.15.55

## Coverage notes

- Verified new items: **10** (4 lead, 6 also-noted; Kintsugi2 base+GGUF counted as one model-release event and the SGLang SWA stack as one stacked feature). Missed-window footnotes: **1** (CrewAI 1.15.55), not counted as new.
- Ledger-deduped candidates suppressed: **5** — Science medical-advice study; South Korea customs AI hack; China NDA data rules; Opus protein-data removal; FaceStealer update. Repeat missed footnotes are included in that count. The Model 7 article was not counted because its canonical URL and relationship to the Dec 10 risk-report entry could not be verified.
- Reddit anonymous Atom endpoints returned 404/429; no Reddit items were verified. HN Algolia was used with narrow in-window filters.
TechPowerUp's Moore Threads item had an unresolved timezone; Medium's agent-memory article had no exact publication time.
- CISA had no new advisories in the window; SecurityWeek's latest was Dec 25 and The Register's latest was 08:32 UTC. Ars Technica and AI Weekly feeds were latest Dec 23; Hugging Face blog was latest Dec 21.
- GitHub stable-release checks found no in-window GA for vLLM, SGLang, Ollama, OpenClaw, OpenCode, Pydantic AI, ComfyUI, Microsoft Agent Framework or LangGraph. CrewAI 1.15.55 was after the window. llama.cpp b13722/b13723 were bot prereleases; only PR #35618 was promoted.
- HF catalog sweep found many community forks/quants. Kintsugi2 was promoted using API `createdAt`; OpenFrontier was not promoted because it is an abliterated, non-commercial research release with self-reported math regression. bloodemon and DictionLabs are forks of older models; nanguoyu is a repack of the Dec 5 ISTA-DASLab release.
