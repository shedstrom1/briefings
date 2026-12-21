# AI Hardware & Local Models Brief

**Window:** 2026-12-21 14:34 → 17:45 EST (previous fire, the delayed 12:45-slot run at 14:34 → this fire; 19:34–22:45 UTC)  
**Verified items:** 8 in-window report units (6 lead + 2 also-noted items) and 3 one-time “Just missed the window” footnotes. No new AI-silicon or base-weight releases were verified.

## TL;DR

- **ISTA-DASLab’s Muse Glimmer 1.5 GSQ-RCO GGUFs** bring four non-uniform quantization tiers from 2.50 to 3.24 bits/weight; IQ3_XXS retains 99.7% of the base model’s task average with 9.94 GB of GPU weights.
- **Basalt community benchmarks** report a best-of-10 RTX 5070 NVFP4 decode of 470.9 tok/s (mean 458.8) with expert offload, plus a small RTX 5060 Ti refresh.
- **vLLM** landed HiSparse QSA paged-input support, compressed-tensors Ergo NVFP4 support, and B12X MXFP4 fixes relevant to DGX Spark.
- **Unsloth Studio** extended the 24 GB DeepSeek expert-first plan to fixed 128K–189K contexts; **llama.cpp** corrected Apple MoE-cache memory accounting.

## AI hardware and silicon

No new GPU, NPU, accelerator, memory-module, workstation, mini-PC, or single-board announcement was verified inside the window. Hardware-looking HN items were re-surfaces of older disclosures; see Coverage notes.

## Model releases

No new open-weight base-model release was verified inside the window. Apple FLiTo was resurfaced on HN, but its checkpoint repository and early coverage predate this window; it is footnoted below rather than counted as a new release.

## Community spins and quantizations

### **ISTA-DASLab releases four GSQ-RCO GGUF tiers for Muse Glimmer 1.5**

**Event date:** 2026-12-21; Hugging Face repository created at 16:54:26 EST and last modified at 17:26:20 EST.

ISTA-DASLab released non-uniform, per-tensor GGUF quantizations of the 29.6B-parameter dense multimodal Muse Glimmer 1.5 using its GSQ and RCO methods. The four language-model builds are IQ2_XS (2.50 bpw), IQ2_S (2.75), IQ3_XXS (3.00), and IQ3_S (3.24). The BF16 token embedding remains in system memory and is separate from the GPU-weight figures below; the vision projector and DFlash-2 draft are also separate files.

| Build | GPU weights | GGUF file size | Task-average recovery vs BF16 |
|---|---:|---:|---:|
| IQ2_XS | 8.30 GB | 10.99 GB | 95.9% |
| IQ2_S | 9.12 GB | 11.81 GB | 98.1% |
| IQ3_XXS | 9.94 GB | 12.63 GB | 99.7% |
| IQ3_S | 10.75 GB | 13.44 GB | 98.8% |

The card reports a 2.69 GB embedding, a 2.06 GB Q8_0 or 3.85 GB BF16 vision projector, and a 1.65 GB DFlash-2 draft. Its AIME25/GPQA-Diamond/LiveCodeBench task average is author-measured; the single-run DeepSWE results are explicitly noisy and are not part of that average.

**Why it matters:** This is a meaningful low-bit option for a dense multimodal model that can be evaluated on more than just perplexity. IQ3_XXS is the quality-led tier, while IQ2_S offers a smaller footprint with 98.1% recovery.

**Local inference:** Hardware-fit guide, not a guarantee: text-only IQ3_XXS needs 9.94 GB of GPU weights plus the 2.69 GB CPU-resident embedding; adding the Q8_0 projector and draft brings GPU-resident weights to about 13.65 GB before KV cache (the total download is larger because the embedding stays on CPU). A 16 GB-class card with host RAM is therefore plausible depending on context and projector choice; the BF16 projector needs 3.85 GB.

Source: ISTA-DASLab model card and API, created 2026-12-21 21:54:26 UTC (16:54:26 EST), updated 2026-12-21 22:26:20 UTC (17:26:20 EST) — https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF  
Source: full model-card README read for sizes, methods, and evaluations — https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF/raw/main/README.md  
Source: HF API timestamp record — https://huggingface.co/api/models/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF

## Inference software and benchmarks

### **Basalt community benchmark wave: RTX 5070 NVFP4 and RTX 5060 Ti**

**Event date:** 2026-12-21; PR #3913 merged at 16:52:20 EST and PR #3930 at 17:13:42 EST. This is an update on the previously reported Basalt v0.10.0 benchmark family.

The RTX 5070 row uses the revised official NVFP4 pack (34.38 GB) on a 12 GiB card at a 250 W limit with 32 GB of RAM. Its submitted best-of-10 result is 470.9 tok/s token-weighted decode (mean 458.8, range 446.1–470.9), with 10,765.7 tok/s prefill at 16K and 12,325.1 tok/s at 64K. The run places 7.0 GiB of routed experts in VRAM and 9.9 GiB in pinned RAM. The earlier December 5 row was 307.5 tok/s, but the pack, engine, and machine state all changed, so this is not a controlled engine-only A/B comparison.

The same community wave refreshed the RTX 5060 Ti row on the same setup: decode moved from 395.0 to 398.4 tok/s, 16K prefill from 9,502.0 to 9,523.7 tok/s, and 64K prefill from 10,554.0 to 10,606.1 tok/s at 180 W.

**Why it matters:** The rows show current Basalt v0.10.0 behavior and revised NVFP4 packaging on 12–16 GB cards with substantial expert offload. They are useful hardware-sizing data, but the RTX 5070 comparison should not be read as a pure engine speedup.

**Local inference:** RTX 5070 12 GB + 32 GB RAM and RTX 5060 Ti 16 GB class; the NVFP4 pack requires host-RAM/NVMe offload for the full model.

Source: Basalt PR #3913, merged commit c999beb79 at 2026-12-21 21:52:20 UTC (16:52:20 EST) — https://github.com/jesdga95/basalt/pull/3913  
Source: Basalt PR #3930, merged commit 33d6bc80c at 2026-12-21 22:13:42 UTC (17:13:42 EST) — https://github.com/jesdga95/basalt/pull/3930

### **vLLM HiSparse QSA now uses standard paged inputs**

**Event date:** 2026-12-21 15:49:34 EST (merge commit 43f860815).

PR #74770 gives QSA kernels the same block-table, position, and request inputs with and without HiSparse, removing custom physical-block modes. That lets PrimTS and FlashInfer run under HiSparse instead of forcing a Triton split-K fallback on B200. In the author’s tests, B200 NVFP4 throughput rose 33% with forced host offload (2,102 vs 1,581 tok/s) and 27% with all KV resident (1,968 vs 1,552 tok/s); H200 FP8 was approximately parity.

**Why it matters:** Sparse-attention KV offload becomes usable across more attention implementations, which is important for long-context serving. The throughput figures are author-reported and should be treated as a targeted result, not a universal benchmark.

**Local inference:** B200/H200-class GPUs running Qwen4-35B-A3B and related sparse-attention workloads; this is high-end cluster hardware, not a 16 GB consumer-card result.

Source: vLLM PR #74770, merged commit 43f860815 at 2026-12-21 20:49:34 UTC (15:49:34 EST) — https://github.com/vllm-project/vllm/pull/74770

### **vLLM adds compressed-tensors Ergo NVFP4 support**

**Event date:** 2026-12-21 16:03:49 EST (merge commit 0122acd15). **Update on previously reported vLLM #74387.**

PR #74510 adds serving support for RedHatAI/Ergo-NVFP4 and its four-layer toy sibling. It fixes stacked-expert transposition and routes the compressed-tensors `experts.` prefix correctly instead of silently loading corrupted expert layouts. A B200 toy checkpoint passed with perplexity 1.0001; the 8× B200 TP8/EP8 validation reported GPQA-Diamond 0.901, MMLU-Pro 0.870, and SWE-bench Verified 0.770, at parity with the other Ergo quantization siblings.

**Why it matters:** A second Ergo NVFP4 checkpoint format is now servable without the earlier expert-layout failure mode. This is a datacenter serving milestone rather than a consumer-GPU launch.

**Local inference:** 8× B200 TP8/EP8 for the full Ergo checkpoint; the toy checkpoint is intended for smaller validation setups.

Source: vLLM PR #74510, merged commit 0122acd15 at 2026-12-21 21:03:49 UTC (16:03:49 EST) — https://github.com/vllm-project/vllm/pull/74510

### **vLLM B12X MXFP4 fixes target DGX Spark**

**Event date:** 2026-12-21; PR #65233 merged at 14:59:50 EST and PR #65240 at 16:25:44 EST.

PR #65233 fixes a b12x warmup failure for W4A8 MXFP4 MoE layers whose per-rank intermediate size is 64 modulo 128, using FlashInfer’s prepared native launchers. PR #65240 adds an optional compressed-scale path for MXFP4 expert scales. On two DGX Spark nodes, the latter reduced reported weights per rank from 83.56 to 80.01 GiB and increased KV capacity from 514,048 to 698,368 tokens (+36%), but single-run decode was 2% slower at concurrency 1 and 4–5% slower at concurrency 4/8, with about 20 seconds more cold startup.

**Why it matters:** The first change restores compact MXFP4 serving on GB10; the second offers a memory/KV-capacity tradeoff rather than a universal speedup. Affected shapes include DeepSeek-V4.1-Flash TP4, MiniMax-M2.x TP8, and Qwen4-35B-A3B TP8.

**Local inference:** DGX Spark GB10/SM121 and other Blackwell systems using b12x MXFP4 MoE.

Source: vLLM PR #65233, merged commit 563128bbcd at 2026-12-21 19:59:50 UTC (14:59:50 EST) — https://github.com/vllm-project/vllm/pull/65233  
Source: vLLM PR #65240, merged commit a60fea0f38 at 2026-12-21 21:25:44 UTC (16:25:44 EST) — https://github.com/vllm-project/vllm/pull/65240

### **Unsloth Studio extends the 24 GB DeepSeek expert-first plan to fixed contexts**

**Event date:** 2026-12-21 14:51:13 EST (merge commit 9fa0717676). **Update on previously reported Unsloth #24828.**

PR #24846 lets 23–24 GiB cards use ngram-mod plus the MoE expert cache instead of the DSpark drafter for fixed contexts from 131,072 through 189,440 tokens, provided at least 23 GiB is free and at least 230 GiB of host memory is available. The previously measured Auto plan on an RTX 4090 improved d0 from 23.5 to 35.7 tok/s (1.52×), d16k from 23.2 to 33.3 tok/s (1.43×), and pp8k from 431 to 564 tok/s (1.31×). Fixed-context launches were not timed, and other cards in the same VRAM window were not run.

**Why it matters:** Fixed-length DeepSeek serving no longer falls back to the slower DSpark plan merely because the user did not choose Auto context. That is a meaningful 24 GB workflow fix, but the fixed-context performance claim remains unmeasured.

**Local inference:** 24 GB NVIDIA cards with at least 230 GB host RAM; RTX 4090 was measured, while RTX 3090/A5000/4090D-class cards were not tested.

Source: Unsloth PR #24846, merged commit 9fa0717676 at 2026-12-21 19:51:13 UTC (14:51:13 EST) — https://github.com/unslothai/unsloth/pull/24846

## Also noted

- **llama.cpp b13583 fixes Apple MoE-cache memory accounting** — published 2026-12-21 15:42:59 EST. On macOS/iOS, `vm_statistics64.free_count` already includes `speculative_count`; subtracting that field prevents overestimating free memory and delaying the 1.2× direct-I/O threshold. **Why it matters:** it corrects MoE-cache/direct-I/O behavior on Apple Silicon without a claimed throughput change. **Local inference:** macOS/iOS Apple Silicon MoE cache and direct I/O. Source: llama.cpp b13583 release, published 2026-12-21 20:42:59 UTC — https://github.com/ggml-org/llama.cpp/releases/tag/b13583

- **Speculative-decoding kernel wave: SGLang DMTP fusion + TensorRT-LLM SM103 DSpark kernels** — SGLang #60312 merged at 17:00:42 EST and TensorRT-LLM #24144 at 16:03:24 EST. SGLang reports 2.97–4.71% lower decode-step time, but full-generation equivalence remains unverified. TensorRT reports 7.5–13.3% lower operator latency, while explicitly reporting no consistent end-to-end generation speedup. **Why it matters:** these are incremental Blackwell/GB300 kernel improvements, not guaranteed consumer-GPU speedups. **Local inference:** SGLang on 4× B200 and TensorRT-LLM on 4× GB300 SM103. Sources: SGLang PR #60312, merged commit 9501f01822 at 2026-12-21 22:00:42 UTC (17:00:42 EST) — https://github.com/sgl-project/sglang/pull/60312; TensorRT-LLM PR #24144, merged commit b66fc5f7a at 2026-12-21 21:03:24 UTC (16:03:24 EST) — https://github.com/NVIDIA/TensorRT-LLM/pull/24144

## Just missed the window

- **White Whale v1.5.0** — released at 13:33:49 EST, before this window; the 16:33:10 EST HN post is re-coverage. The release adds decode-KV reuse for DeepSeek V4.1 Flash on two RTX PRO 6000 cards with 128–256 GB host RAM. Sources: https://github.com/theogravity/white-whale/releases/tag/v1.5.0 and https://news.ycombinator.com/item?id=50997745

- **Liquid AI LFM3-DFlash2** — the announcement’s X status ID decodes to 13:57:23 EST, before this window; HN resurfaced it at 16:01:14 EST. The DFlash2 drafters for LFM3-1.7B and LFM3-VL-2B report 1,353 tok/s text on an M5 Max and 178 tok/s on a Galaxy S26 Ultra; the HF cards were created on December 4/15 and modified at 12:10 EST. Sources: https://www.liquid.ai/blog/lfm3-dflash2, https://x.com/liquidai/status/2135087251596202401, and https://news.ycombinator.com/item?id=50997319

- **Apple FLiTo** — HN resurfaced it at 17:10:05 EST, but the HF checkpoint repository was created on December 14 and last modified at 13:18:47 EST; early X coverage also decodes to December 16–17. The one-step image-to-3D checkpoints and Mac demo are therefore not a new December 21 release. Sources: https://huggingface.co/api/models/apple/FLiTo, https://apple-aiml-research.github.io/ml-flito/, and https://news.ycombinator.com/item?id=50998269

## Coverage notes

- **Verified count:** 8 in-window report units (6 lead + 2 also-noted items) and 3 one-time footnotes. The counting unit is a report unit, not a commit: the Basalt wave contains two hardware rows, the B12X unit contains two related PRs, and the speculative-decoding wave contains two PRs. Footnotes are excluded from the qualifying count.
- **Ledger dedupe:** 9 clear candidates were suppressed as already reported or repeat footnotes: 6 event families (NemoChonk Nano, NemoChonk Flash, Muse Glimmer 1.5, DeepSeek V4.1 Flash, Qwen4-35B-A3B, and PALIT XTR Station 395/ELITE) plus 3 repeat “Just missed” footnotes (Nemotron-Labs-Cascade-3-30B-A3B, Loyal Pack-of-Pups, and Relic-Y2K-20B). White Whale, Liquid AI DFlash2, and Apple FLiTo had no prior `missed:` ledger entry and are footnoted once now. vLLM #74770 and #65233 appeared in the prior run only as explicitly excluded post-window items, so they are eligible here.
- **Discovery and verification:** The HF createdAt sweep covered 483 in-window repositories before crossing the window-start boundary; the HN sweep covered 201 in-window stories. GitHub commits/releases were checked across 20 inference repositories. Indexes and searches covered Techmeme, Tom’s Hardware, The Register, ServeTheHome, TechPowerUp, VideoCardz, Hugging Face trending/API, vendor newsrooms, HN, and Reddit, with candidates from more than five independent outlets. Lead items had their primary pages or full model cards/PRs read.
- **Limitations and dead ends:** Reddit r/LocalLLaMA anonymous subreddit/search lanes failed twice (404/429). Moonshi and the MoE-speedup blog were blocked; one empty HF repository had no model card; NVIDIA news and MLCommons news URLs returned 404; browser execution was unavailable in cron. Nativ Community NemoChonk NVFP4 conversions and karwin7664 Llama 70B quantization packs were date/file-verified but not promoted because they had zero downloads and no independent quality evaluation. The aLoRA Dispatch 06 write-up was excluded because its field log dates the checkpoint, evaluation, and live promotion to December 18–19 rather than December 21. oneDNN 3.15 (05:50 EST), GNM (July/December 16–17), TechXplore IntMOSAIC (December 14), and Lanyon AI (December 20) were pre-window re-surfaces and were not included as new items.
