# AI News Briefing — 27 December 2026, 17:00 ET

Window: 2026-12-27 12:00–17:00 EST (17:00–22:00 UTC), previous fire → current fire. New items only; the event date, not later re-coverage, anchors inclusion.

## TL;DR

- CogCore published Apache-2.0 **4B and 9B Truth** checkpoints with grounding/abstention calibration.
- **CrewAI 1.15.56** is an in-window security update to the previously missed 1.15.55: it hardens schema handling against untrusted schemas, confines Selenium cookies to their own site, and fixes project-file NumPy shadowing.
- **AgentRules & MCP Guard v1.0.0/v1.0.1** adds a local-only, 18-rule linter for AI-agent instruction files and MCP configurations, covering hidden Unicode prompt injection, plaintext secrets, unpinned `npx` packages, insecure endpoints, and broad permissions.
- Compact local-inference artifacts include Xylolabs' 6.13 GB Granite 4.2 8B NVFP4, keypa's 11.4 GB Inkling 2 Mini NoThink GGUF, and Desert Ant Scout's 1.1 GB companion model.
- OpenCode changes Code Mode API-fetch permissions, while SGLang and vLLM land in-window correctness fixes for NVFP4/MXFP4 and Dots3 NOTE serving.

## Models and local inference

**CogCore 1.0 adds 4B and 9B Truth checkpoints for grounded, abstaining local models**

Event: 2026-12-27 13:22:46 EST (18:22:46 UTC) for the 4B and 13:29:41 EST (18:29:41 UTC) for the 9B, both Hugging Face `createdAt` timestamps.

CogCore's 4.02B Truth model is an unpruned Qwen3-4B derivative with a 300-step multi-format calibration for grounded QA, contradictory RAG, numerical grounding, and abstention. Its card reports 7.61 GB BF16 peak VRAM and results including 71.0% ConFiQA context adherence, 73.5% FaithEval-Counterfactual, 47.5% LegalQA F1, and 41.0% fair single-pass 2Wiki F1. The 8.95B Qwen3.5 Truth variant reports 17.9 GB BF16 or approximately 8 GB NF4 VRAM, with 78.5% ConFiQA adherence, 2.7% prior override, and 52.7% TriviaQA. These are publisher-reported evaluations, not independent benchmarks.

**Why it matters:** Grounding and abstention are directly relevant to agents that retrieve documents or use tools, where a fluent but unsupported answer is a failure mode.

**Local inference:** The 4B's 7.61 GB BF16 footprint leaves room for KV cache on a 16 GB card; the 9B's card explicitly gives BF16 and NF4 footprints. Both are Apache-2.0 and have actual safetensors weights.

Source: Hugging Face API, createdAt 2026-12-27T18:22:46Z — https://huggingface.co/api/models/cogcore/CogCore-1.0-4B-Qwen3-Truth
Source: CogCore 1.0 4B model card, 2026-12-27 — https://huggingface.co/cogcore/CogCore-1.0-4B-Qwen3-Truth
Source: Hugging Face API, createdAt 2026-12-27T18:29:41Z — https://huggingface.co/api/models/cogcore/CogCore-1.0-9B-Qwen3.5-Truth
Source: CogCore 1.0 9B model card, 2026-12-27 — https://huggingface.co/cogcore/CogCore-1.0-9B-Qwen3.5-Truth

**Xylolabs Granite 4.2 8B NVFP4 — compact community quantization**

Event: 2026-12-27 15:51:13 EST (20:51:13 UTC), Hugging Face `createdAt`.

This is a new community weights-only NVFP4 artifact for IBM's Granite 4.2 8B, not a new IBM base-model release. All 280 attention and MLP layers use 4-bit weights while embeddings and the output layer remain BF16; the file is 6.13 GB. It explicitly does not compare speed.

Treat the accuracy figures as community measurements, not a speed or quality guarantee.

Source: Hugging Face API, createdAt 2026-12-27T20:51:13Z — https://huggingface.co/api/models/Xylolabs/granite-4.2-8b-NVFP4
Source: Xylolabs Granite 4.2 8B NVFP4 model card, 2026-12-27 — https://huggingface.co/Xylolabs/granite-4.2-8b-NVFP4
Source: IBM Granite 4.2 8B base-model card (base released 2026-08-25) — https://huggingface.co/ibm-granite/granite-4.2-8b

**keypa Inkling 2 Mini NoThink GGUF — direct-answer local variant**

Event: 2026-12-27 16:14:46 EST (21:14:46 UTC), Hugging Face `createdAt`.

This community variant edits two output-head rows and the chat template of Thinking Machines' Inkling 2 Mini; it does not train a new base model. The ready-to-run IQ3_S GGUF is 11.4 GB and is intended to suppress thinking blocks. The card reports 12/12 on the same 12 GSM8K questions, 27/28 on 28 held-out GSM8K questions, 23/28 on 28 MMLU-Pro questions, and 24/24 tool requests, while cautioning that samples are small and other quantizations, images, long chats, and code benchmarks were not tested.

**Why it matters:** Direct-answer mode can reduce thinking-token overhead for local agent workflows, but the card itself says hard questions can still ramble and that the tool wording was selected on the same requests used for evaluation.

Only the IQ3_S file was tested.

Source: Hugging Face API, createdAt 2026-12-27T21:14:46Z — https://huggingface.co/api/models/keypa/Inkling-2-Mini-NoThink-GGUF
Source: keypa Inkling 2 Mini NoThink model card — https://huggingface.co/keypa/Inkling-2-Mini-NoThink-GGUF

**Desert Ant Scout v0.1.0 — tiny companion model for local agent workflows**

Event: 2026-12-27 14:29:31 EST (19:29:31 UTC), Hugging Face `createdAt`.

Desert Ant Scout is a 1.10 GB, 4-bit NL4 companion model derived from Qwen3.5-2B under Apache-2.0. It is designed for the Desert Ant CLI to condense noisy tool output, repair edit anchors, and audit workspace changes rather than serve as a general chat model. The card reports 199.6 tok/s on a 32 GB Mac mini M6 at 32K context, a 262,144-token maximum context, and 99.8% overall on 960 held-out examples across its narrow task set.

**Why it matters:** A very small companion can reduce the main model's context burden in local coding workflows, but the published results are self-reported and task-specific. It is not a general-purpose replacement for a primary model.

Source: Hugging Face API, createdAt 2026-12-27T19:29:31Z — https://huggingface.co/api/models/desert-ant-labs/ant-scout
Source: Desert Ant Scout model card — https://huggingface.co/desert-ant-labs/ant-scout
Source: Desert Ant Labs ecosystem page, 2026-12-23 — https://desertant.com

**SGLang in-window NVFP4/MXFP4 correctness and pipeline fixes**

Event: PR #54309 merged 2026-12-27 15:14:14 EST (20:14:14 UTC); PR #53086 merged 15:30:28 EST (20:30:28 UTC); PR #56649 merged 16:39:27 EST (21:39:27 UTC).

PR #53086 fixes the GLM5-next compressed-tensors ignore mapping and shared-experts fusion gate for RedHatAI/GLM-5.3-Flash-NVFP4, addressing a startup crash and silent output corruption. PR #54309 applies `routed_scaling_factor` once under KTransformers and on NVFP4/MXFP4 paths that previously skipped it. PR #56649 adds an opt-in copy-engine pipeline-parallel transport for NVLink domains; its GB300 measurements report p50 TTFT down 11% when combined with async depth 1, but the default remains NCCL and the transport costs two 512 MiB slots per rank.

**Why it matters:** The first two changes affect correctness of quantized MoE serving, while the third is a hardware-specific performance option rather than a universal win.

Source: SGLang PR #54309, merged 2026-12-27T20:14:14Z — https://github.com/sgl-project/sglang/pull/54309
Source: SGLang PR #53086, merged 2026-12-27T20:30:28Z — https://github.com/sgl-project/sglang/pull/53086
Source: SGLang PR #56649, merged 2026-12-27T21:39:27Z — https://github.com/sgl-project/sglang/pull/56649

**vLLM Dots3 NOTE startup crash fix**

Event: PR #78311 merged 2026-12-27 16:02:21 EST (21:02:21 UTC).

The fix sets `use_residual_sequence_parallel = False` for Dots3 NOTE, whose shared forward pass expected an attribute that its custom initialization did not set. The PR says Dots3 NOTE had been unable to run since PR #68074 and that the change restores generation on a small dummy configuration. It also notes that the released checkpoint was not run, no accuracy results are supplied, and CI still lacks a Dots3 forward-pass test.

**Why it matters:** This restores a model path that was broken at startup, but the remaining test gap means the fix should be validated on the actual checkpoint before production use.

Source: vLLM PR #78311, merged 2026-12-27T21:02:21Z — https://github.com/vllm-project/vllm/pull/78311

## Agent tools

**CrewAI 1.15.56 — security update on previously reported `missed:crewai-1.15.55`**

Event: 2026-12-27 16:56:28 EST (21:56:28 UTC), GitHub `published_at`; version-bump PR #11611 merged at 16:41 EST.

The release hardens `create_model_from_schema` against untrusted schemas, fixes SeleniumScrapingTool so cookies are sent only to its own site, and prevents project files from replacing NumPy and other libraries during deployment checks. PR #11611 identifies the schema issue as an RCE reachable through A2A/MCP and also notes that `when` entries in LLM lists are no longer sent to the provider. The release also adds model notes and per-model settings and preserves tool results across planned chat turns.

**Why it matters:** This is a material security update, not merely a version bump: A2A/MCP-reachable schema handling and cookie scope affect agent deployments. It should be treated as an update to the previously footnoted 1.15.55, not as a new unrelated event.

Source: CrewAI 1.15.56 release, published 2026-12-27T21:56:28Z — https://github.com/crewAIInc/crewAI/releases/tag/1.15.56
Source: CrewAI PR #11611, merged 2026-12-27 — https://github.com/crewAIInc/crewAI/pull/11611

**OpenCode Code Mode `opencode://` API fetch gains explicit permission and ships by default**

Event: PR #76081 merged 2026-12-27 13:39 EST (18:39 UTC); PR #76688 merged 14:18 EST (19:18 UTC).

PR #76081 introduces an `opencode_api` permission action for `opencode://` fetch, with pathname-only resource rules and request metadata. PR #76688 removes the feature flag so the API fetch ships by default in local builds, while remaining gated by the `opencode_api` permission, availability checks, and the local-environment check.

**Why it matters:** This changes the agent permission model: existing shell rules for `opencode api` no longer cover `opencode://` calls, and local builds that previously disabled the flag will now have it enabled unless they explicitly deny `opencode_api`. Review permission rules before upgrading.

Source: OpenCode PR #76081, merged 2026-12-27T18:39Z — https://github.com/anomalyco/opencode/pull/76081
Source: OpenCode PR #76688, merged 2026-12-27T19:18Z — https://github.com/anomalyco/opencode/pull/76688

## AI security and governance

**AgentRules & MCP Guard v1.0.0/v1.0.1 — local-only agent and MCP security linter**

Event: repository created 2026-12-27 16:05:49 EST (21:05:49 UTC); v1.0.0 released 16:05:57 EST (21:05:57 UTC); v1.0.1 released 16:39:04 EST (21:39:04 UTC).

The initial release provides 18 rules for AI-agent instruction files and MCP configurations, including hidden Unicode bidi/Tag-block prompt injection, plaintext credentials in `mcp.json`, unpinned `npx`/`bunx`/`uvx` packages, insecure HTTP endpoints, broad filesystem or auto-approve permissions, and rule drift. It runs locally with zero telemetry and includes quick-fixes. v1.0.1 adds Pro/Team licensing and a single CLI package, and fixes the generated pre-commit hook's package name and a checkout-address change issue.

**Why it matters:** Coding agents automatically read instruction files and launch MCP servers, making hidden instructions and unpinned packages a supply-chain path. A local linter can catch those risks before execution, but it should complement deterministic egress controls and tool pinning rather than replace them.

Source: AgentRules & MCP Guard repository — https://github.com/yannabadie/agentrules-mcp-guard
Source: v1.0.0 release, published 2026-12-27T21:05:57Z — https://github.com/yannabadie/agentrules-mcp-guard/releases/tag/v1.0.0
Source: v1.0.1 release, published 2026-12-27T21:39:04Z — https://github.com/yannabadie/agentrules-mcp-guard/releases/tag/v1.0.1
Source: HN item 51078585, submitted 2026-12-27T21:53:07Z — https://news.ycombinator.com/item?id=51078585

**OpenCode HTTP header precedence and zero-timeout validation fixes**

Event: PR #76677 merged 2026-12-27 13:18 EST (18:18 UTC); PR #76675 merged 13:19 EST (18:19 UTC).

PR #76675 makes caller `http.headers` override authentication headers and the default JSON content type case-insensitively in both the TypeScript and Rust AI clients, matching the documented contract. PR #76677 rejects zero HTTP timeout durations instead of treating them as unlimited; callers that want to disable a timeout must use `false` or infinity rather than zero.

**Why it matters:** The header change fixes a real precedence bug, while the timeout change prevents accidental unlimited requests but is a breaking change for callers passing zero. Review both before upgrading agent HTTP clients.

Source: OpenCode PR #76677, merged 2026-12-27T18:18Z — https://github.com/anomalyco/opencode/pull/76677
Source: OpenCode PR #76675, merged 2026-12-27T18:19Z — https://github.com/anomalyco/opencode/pull/76675

## Coverage notes

- Verified: 10 report entries, each with an in-window machine-readable event/release timestamp and a fetched source; lead stories were read in full. Related variants and PR clusters are grouped as noted (CogCore 4B+9B is one family entry; SGLang's three PRs are one engine-development entry; AgentRules v1.0.0/v1.0.1 is one launch/update entry).
- Ledger dedupe: 6 candidates suppressed as already reported: Google DeepMind cryptanalysis safeguards (12:00 edition), SK Hynix HBM4E (07:00 edition), Caixin payment attacks (repeat “Just missed” footnote), Z.ai GLM-5.4 (prior ledger entries), DeepSeek V4.1-Flash-1214 (prior ledger entry), and NemoChonk Nano base-model re-covers/derivatives (prior ledger entry).
- Out-of-window or undated leads not counted: Arlen-1 (Dec 22), Mistral Discovery (Dec 22), Max Planck agent-communication research (Dec 22), The Conversation citation experiment (Dec 17), Inferrax v0.1.1 (Dec 26), OpenAI Agents SDK v0.30.0 (Dec 24), ComfyUI v0.50.0 (Dec 23), SubQuad 4M base weights (Dec 24; its in-window GGUF packaging was not counted as a new base model), and the Solmaz probing event (probes preceded the window). OpenCores had no dated release; bellm-31b had no model card/license; TLM v1.0 had no weights uploaded; Gyrfalcon lacked license metadata.
- Retrieval limitations: the FT EU frontier-AI article was paywalled and exact-headline search did not resolve a readable copy; the Axios chip-export text could not be resolved after two exact-headline searches. Reddit's anonymous feed returned 404/429. CISA showed no new advisories after Dec 23. llm-stats `/ai-news` returned a 404 page and The Open Weights had stale/404 entries.
- No new “Just missed the window” footnotes.
