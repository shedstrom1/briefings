# AI News Briefing — December 30, 2026, 07:00 ET edition

Window: December 29, 2026, 20:06 ET → December 30, 2026, 07:01 ET. The 20:06 catch-up fire is the previous completed fire; the scheduled 17:00 edition was already covered by that retry. New items only; the underlying event date governs.

## TL;DR

- IteraCompute shipped the IteraCoder-2B-v4/v5 line with GGUF and FP8 packages for local coding and tool-use experiments.
- MLX community released an 11.94 GB LLaDA3.0-Live-8bit Apple-silicon voice package; Ciru also released a 34.4 GB CVQ pack for Mistral 5 Nano on 48 GB Macs, with self-published and projected benchmarks.
- Pydantic AI merged a dedicated Sarvam provider, adding nine chat models plus embeddinggemma-2 and model-specific reasoning and file-input handling.
- LiteRT community published a Mac-GPU SmolSwarm-9B package; Sync-Strata also released a custom FITQ Qwen3.8-Flash-Next pack with substantial hardware constraints.
- Singapore’s Association of Banks pledged cyber-incident compensation and possible transaction limits or service suspensions in a new December 30 statement.

## Models and local inference

**IteraCompute releases the IteraCoder-2B-v4/v5 line with GGUF and FP8 packages**

Event date: v4 BF16 was created at 2026-12-30 04:15:10 UTC (December 29, 23:15:10 ET); v4-FP8 at 04:16:49 UTC (23:16:49 ET); v4-GGUF at 04:41:51 UTC (23:41:51 ET), with weights uploaded at 04:42:52 UTC; v5 BF16 at 10:50:43 UTC (December 30, 05:50:43 ET); v5-FP8 at 10:52:47 UTC (05:52:47 ET).

IteraCompute’s v4 and v5 are successive 2.27-billion-parameter, Apache-2.0 coding/reasoning checkpoints derived from Qwen3.5-2B; v5 adds SFT, ORPO and KL-GRPO-RLVR training. The publisher’s self-reported Tesla T4 benchmarks put v4 at 56.70% EvalPlus HumanEval+ and 84.60% BFCL v3, and v5 at 50.60% and 83.87%, respectively; these are not independent results. The FP8 packages are 2.96 GiB (3.18 GB), 30.1% smaller than BF16, and report 31.55 dB mean weight-reconstruction SQNR. The v4-GGUF package adds Q4_K_M (1.23 GiB), Q6_K (1.50 GiB) and Q8_0 (1.93 GiB) files for llama.cpp/Ollama/LM Studio; the FP8 cards explicitly say the headline scores are for the BF16 parent, not an end-to-end FP8 evaluation.

- Source: Hugging Face, IteraCoder-2B-v4 model card, created 2026-12-30 04:15:10 UTC (23:15:10 ET): https://huggingface.co/IteraCompute/IteraCoder-2B-v4
- Source: Hugging Face, IteraCoder-2B-v5 model card, created 2026-12-30 10:50:43 UTC (05:50:43 ET): https://huggingface.co/IteraCompute/IteraCoder-2B-v5
- Source: Hugging Face, v5 benchmark JSON, generated 2026-12-30 10:50:18 UTC: https://huggingface.co/IteraCompute/IteraCoder-2B-v5/raw/main/official_benchmark_comparison.json
- Source: Hugging Face, IteraCoder-2B-v4-FP8 model card, created 2026-12-30 04:16:49 UTC (23:16:49 ET): https://huggingface.co/IteraCompute/IteraCoder-2B-v4-FP8
- Source: Hugging Face, IteraCoder-2B-v4-GGUF model card and weight-upload commit, created 2026-12-30 04:41:51 UTC (23:41:51 ET); weights committed 04:42:52 UTC: https://huggingface.co/IteraCompute/IteraCoder-2B-v4-GGUF
- Source: Hugging Face, IteraCoder-2B-v5-FP8 model card, created 2026-12-30 10:52:47 UTC (05:52:47 ET): https://huggingface.co/IteraCompute/IteraCoder-2B-v5-FP8
- Source: Hugging Face, FP8 quantization manifest, created 2026-12-30 10:52:30 UTC: https://huggingface.co/IteraCompute/IteraCoder-2B-v5-FP8/raw/main/quantization-run.json

**Update on previously reported: DT-OCR-1.0 NVFP4 and MXFP4 packages**

Event date: NVFP4 was created at 2026-12-30 06:13:28 UTC (01:13:28 ET); MXFP4 at 06:15:02 UTC (01:15:02 ET). This is a material update to ledger entry `missed:dt-ocr-1.0`, not a new base-model announcement.

IteraCompute released two compressed-tensors quantizations of inclusionAI/DT-OCR-1.0: NVFP4 is 0.92 GiB with 20.469 dB mean weight-reconstruction SQNR, while MXFP4 is 0.91 GiB with 18.934 dB mean SQNR. Both preserve the vision encoder, DeltaNet state gates, embeddings and output layers in BF16; the cards call for end-to-end OCR/table/LaTeX evaluation in the target runtime rather than treating weight SQNR as downstream accuracy.

**Local inference:** The cards describe 2 GB edge-GPU targets; that is a publisher deployment claim, not a measured 16 GB consumer-GPU result.

- Source: Hugging Face, DT-OCR-1.0-NVFP4 model card, created 2026-12-30 06:13:28 UTC (01:13:28 ET): https://huggingface.co/IteraCompute/DT-OCR-1.0-NVFP4
- Source: Hugging Face, DT-OCR-1.0-MXFP4 model card, created 2026-12-30 06:15:02 UTC (01:15:02 ET): https://huggingface.co/IteraCompute/DT-OCR-1.0-MXFP4
- Source: Hugging Face, base DT-OCR-1.0 API metadata: https://huggingface.co/api/models/inclusionAI/DT-OCR-1.0?expand[]=createdAt&expand[]=lastModified

**LiteRT community packages SmolSwarm-9B for Mac-GPU agents**

Event date: Hugging Face createdAt 2026-12-30 11:28:32 UTC (06:28:32 ET), with the model commit at 11:31:52 UTC. This is a new conversion package, not a new base model; the base HuggingFaceSwarms/SmolSwarm-9B was created December 15.

The package is a 4-bit, 4.89 GB LiteRT-LM file with a 32,768-token context, intended for LiteRT-LM 0.21.0 or later on a Mac GPU. Its self-tests report about 63–157 tokens/s across the published Mac hardware and speculative-decoding modes, with the look-ahead layer coming from Qwen3.5-9B rather than SmolSwarm; the card also documents text-only operation, no CPU support and no Windows/Linux testing.

**Local inference:** Mac GPU is the only tested target; Windows, Linux and NVIDIA hardware are explicitly untested.

- Source: Hugging Face, SmolSwarm-9B for LiteRT-LM model card, created 2026-12-30 11:28:32 UTC (06:28:32 ET): https://huggingface.co/litert-community/SmolSwarm-9B
- Source: Hugging Face, SmolSwarm-9B commit history, latest commit 2026-12-30 11:31:52 UTC: https://huggingface.co/api/models/litert-community/SmolSwarm-9B/commits/main
- Source: Hugging Face, base SmolSwarm-9B API metadata, created 2026-12-15 11:02:48 UTC: https://huggingface.co/api/models/HuggingFaceSwarms/SmolSwarm-9B?expand[]=createdAt&expand[]=lastModified

**MLX community releases LLaDA3.0-Live-8bit for Apple silicon**

Event date: the repository was created at 2026-12-30 04:03:47 UTC (December 29, 23:03:47 ET); Talker weights were uploaded at 04:57:09 UTC (23:57:09 ET), and Thinker weights at 05:17:31 UTC (December 30, 00:17:31 ET).

The package is an 8-bit affine MLX conversion of inclusionAI/LLaDA3.0-Live for English/Chinese full-duplex speech and text-to-speech, with a 9.09 GB Thinker, 2.86 GB Talker and 11.94 GB total weights; the waveform decoder remains FP32 and the converter uses group size 64. It requires macOS with Python 3.11 or later and the `llada3-live-mlx` runtime, and uses greedy autoregressive decoding rather than executing external tasks.

**Why it matters:** This is a new local voice-agent package with actual weights, not a new base model; the base LLaDA3.0-Live repository was created December 28. No independent accuracy or speed result is supplied.

- Source: Hugging Face, LLaDA3.0-Live-8bit model card, created 2026-12-30 04:03:47 UTC (23:03:47 ET): https://huggingface.co/mlx-community/LLaDA3.0-Live-8bit
- Source: Hugging Face, LLaDA3.0-Live-8bit weight-upload commits, Talker 2026-12-30 04:57:09 UTC and Thinker 05:17:31 UTC: https://huggingface.co/api/models/mlx-community/LLaDA3.0-Live-8bit/commits/main
- Source: Hugging Face, base LLaDA3.0-Live API metadata, created 2026-12-28 14:18:33 UTC: https://huggingface.co/api/models/inclusionAI/LLaDA3.0-Live?expand[]=createdAt&expand[]=lastModified

### Also noted

**Sync-Strata releases the Sync-v2-M FITQ v2 expert pack**

Event date: Hugging Face createdAt 2026-12-30 10:45:13 UTC (05:45:13 ET).

The community pack is a 2.25-bpw FITQ v2.0.0 re-quantization of Qwen3.8-Flash-Next for single-consumer-GPU inference with Sync-Strata v0.3.0 or later. Its total payload is 36.27 GB (33.78 GiB), requires 48 GB RAM and shared parts, and is explicitly not a standalone GGUF that loads in llama.cpp or upstream Strata.

- Source: Hugging Face, Sync-v2-M model card, created 2026-12-30 10:45:13 UTC (05:45:13 ET): https://huggingface.co/sync-strata/Sync-v2-M
- Source: Hugging Face, Sync-v2-M API metadata: https://huggingface.co/api/models/sync-strata/Sync-v2-M?expand[]=createdAt&expand[]=lastModified

**Update on previously reported: Ciru CVQ v4.0 pack for Mistral 5 Nano**

Event date: the repository skeleton was created at 2026-12-30 00:43:15 UTC (December 29, 19:43:15 ET), before the window; the initial-release commit `c7ba5e0` at 01:08:14 UTC (20:08:14 ET) is the qualifying in-window phase and includes the weight files. This is a material update to ledger entry `mistral-5-nemochonk`, not a new base-model announcement.

The community package is a 34.4 GB CVQ v4.0 download for Mistral 5 Nano (95.2B total and 6.7B active parameters according to the base card), targeting 48 GB Apple M5 Max or larger M5 Macs with a 262,144-token preset and up to 1M context on larger machines. Its card reports a simulated 48 GB memory plan and live M5 Ultra measurements; physical M5 Max speeds are projected, not measured, and the fidelity/coding figures are self-published.

**Why it matters:** This is a large-MoE compression experiment for Apple Silicon, but it requires Ciru RCS for Mac, Metal 4.1/macOS 27.2 and 48 GB or more RAM; there is no independent validation or NVIDIA runtime result.

- Source: Hugging Face, Ciru M5-Max-48-CVQ-Mistral-5-Nano model card and initial-release commit, 2026-12-30 01:08:14 UTC (20:08:14 ET): https://huggingface.co/ciruai/M5-Max-48-CVQ-Mistral-5-Nano
- Source: Hugging Face, Ciru repository API metadata and commits: https://huggingface.co/api/models/ciruai/M5-Max-48-CVQ-Mistral-5-Nano/commits/main
- Source: Hugging Face, base Mistral 5 Nano NemoChonk Preview model card, repository created 2026-12-16 13:29:19 UTC and initial release documented December 17: https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview

## Agent tools

**Pydantic AI merges SarvamProvider for nine chat models and embeddinggemma-2**

Event date: PR #20895 merged at 2026-12-30 11:49:18 UTC (06:49:18 ET).

The merged feature adds a `sarvam:` provider with per-family profiles for reasoning levels, vision support, context size and file inputs against `api.sarvam.ai/v2`. It is intended to avoid generic OpenAI-compatible-profile reasoning skips and tool-call loops, and includes offline tests for PDF, audio, text and text-only image gating.

**Why it matters:** Developers can select Sarvam models explicitly without changing existing provider defaults; this is a hosted-API integration, not a claim of local weights or local inference.

- Source: GitHub, pydantic/pydantic-ai PR #20895, merged 2026-12-30 11:49:18 UTC (06:49:18 ET): https://github.com/pydantic/pydantic-ai/pull/20895
- Source: GitHub API, PR #20895 merge metadata: https://api.github.com/repos/pydantic/pydantic-ai/pulls/20895

**OpenCode hides “Allow always” on permission requests that cannot be saved**

Event date: PR #77448 merged at 2026-12-30 11:28:21 UTC (06:28:21 ET).

The desktop notification now carries the request’s saveability and omits the persistent-approval button when policy prevents saving it, matching the in-app prompt; stale notification clicks are guarded as well. The PR reports 14/14 desktop guardrails and clean type checks, but notes that live Windows and macOS toast rendering was not tested.

**Why it matters:** This reduces misleading approval UX in agent tooling without changing the public API; it is a small merged fix, not a new OpenCode release.

- Source: GitHub, anomalyco/opencode PR #77448, merged 2026-12-30 11:28:21 UTC (06:28:21 ET): https://github.com/anomalyco/opencode/pull/77448
- Source: GitHub API, PR #77448 merge metadata: https://api.github.com/repos/anomalyco/opencode/pulls/77448

## AI security and governance

**Singapore banks pledge cyber-incident compensation and possible transaction limits**

Event date: The Association of Banks in Singapore announced the response on Wednesday, December 30, 2026. Business Times published at 15:02 Singapore time (02:02 ET), and Reuters carried the in-window December 30 report.

ABS said banks will compensate customers for account losses caused by breaches of their cybersecurity defenses or those of outsourced providers, while possible safeguards include stronger authentication, lower transaction limits and temporary suspension of online services. The statement also allows case-by-case goodwill payouts for losses not caused by a defense breach. Earlier incidents and the Monetary Authority’s December 3 heightened-alert action are context, not new in-window events.

**Why it matters:** This is a new consumer-protection and operational-risk response to AI-enabled cyber threats, rather than a repeat of the earlier breach disclosures.

- Source: The Business Times, “Singapore banks may lower transaction limits, will compensate customers for cyberattack-related losses: ABS,” published 2026-12-30 15:02 Singapore time (02:02 ET): https://www.businesstimes.com.sg/companies-markets/banking-finance/singapore-banks-may-lower-transaction-limits-will-compensate-customers-cyberattack-related-losses
- Source: Reuters, “Singapore banks pledge compensation for losses from cyberattacks,” dateline December 30, 2026 (in-window report; second source): https://www.reuters.com/legal/transactional/singapore-banks-pledge-compensation-losses-cyberattacks-2026-12-30/

## Just missed the window

- **LiteRT TinyASR conversion package (footnote):** Hugging Face createdAt is 2026-12-30 00:31:09 UTC (December 29, 19:31:09 ET), before the 20:06 catch-up boundary; its later lastModified at 05:55:52 UTC does not make the initial package a new in-window event. This footnote is tagged `missed:litert-tinyasr` in the ledger.
  - Source: Hugging Face, TinyASR API metadata: https://huggingface.co/api/models/litert-community/TinyASR?expand[]=createdAt&expand[]=lastModified

## Coverage notes

- **Verified:** 9 report units covering 14 release/change milestones (IteraCoder combined line = 5; DT-OCR combined update = 2; SmolSwarm, Sync-v2-M, Pydantic, OpenCode, Singapore ABS, LLaDA3.0-Live-8bit and Ciru CVQ = 1 each). The footnote is excluded from the new-item count.
- **Ledger dedupe:** 10 candidate events were suppressed as already reported: Google Gemini code theft/FBI/SEC (`google-gemini-code-exfiltration`); House AI CEO hearing (`house-ai-ceo-hearing-feb9`); Umber Finch (`missed:anthropic-umber-finch-scanner`); Ansible Galaxy (`missed:ansible-galaxy-breach`); PaperCut (`papercut-ng-mf-ai-zero-day`); Mistral Vibe (`missed:mistral-vibe-november`); Ling-3.3-flash (`missed:ling-3-3-flash`); DT-OCR-1.0 base (`missed:dt-ocr-1.0`); CrewAI 1.15.55/56 release line (`missed:crewai-1.15.55` and its update); and Caixin payment AI attacks (`missed:caixin-payment-ai-attacks`). The DT-OCR quantization packages and the Ciru CVQ pack are separately listed as material updates on `missed:dt-ocr-1.0` and `mistral-5-nemochonk`, not suppressed.
- **Notable exclusions:** S180 GPU/Moore Threads, LLaDA3.0-Live, Hayai OCR, Mundus Dev and BunkerBuster/CVE-2026-157642 had pre-window primary disclosures. Reuters Nvidia grip, Oracle/Broadcom financing, India RBI cyber simulation, Chinese payment controls and the Bloomberg Singapore breach roundup were re-coverage of earlier events; the distinct Singapore ABS response is included. Avericaai Gemma repositories are duplicates of ggml-org, the walterego69 Mistral repository is empty, and automated GitHub prereleases are not news.
This is not a claim that no releases occurred.
- **Retrieval limitations:** FT and The Information pages were paywalled or returned wrong content; the Reddit anonymous feed returned HTTP 404; one CISA filtered alert URL returned 404; one GitHub search returned HTTP 422; the Telegram TinyASR base repository returned “Invalid username or password,” so no base-release date claim is made. NVIDIA’s discovered newsroom archive had no December 29/30 entries, and no in-window KEV batch was verified.
