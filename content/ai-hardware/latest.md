# AI Hardware & Local Models Brief — January 1, 2027 (17:45 ET)

Window: 2027-01-01 12:45 EST → 2027-01-01 17:45 EST (previous fire → now). New-items-only; ledger-deduped against reported.md.

## TL;DR
- SGLang made Muse Glimmer 1.5's SM120 defaults FA4/CUTLASS FP4/Humming W4A16, with author-reported GSM8K throughput rising from ~742–742 tok/s to ~1,713–1,687 tok/s on one RTX 5090.
- llama.cpp merged aligned 32-bit MXFP4 loads for CUDA MMVQ/MMq paths, targeting Blackwell-class 4-bit expert work.
- Unsloth shipped two distinct Qwen4-35B-A3B local-inference paths for 12 GB RTX cards: one for 64 GB+ RAM prompt throughput and one for fast-CPU generation.
- TensorRT-LLM merged a Qwen MTP row-picking change, with only a small author-reported median gain.
- A local-agent load balancer surfaced on HN for Mac/Windows agent work.

## Inference software and benchmarks

### SGLang: Muse Glimmer 1.5 SM120 defaults now FA4, CUTLASS FP4, and Humming W4A16
**Event date:** 2027-01-01 (merged 20:20:08Z / 15:20 EST)
SGLang PR #61997 changed the default backend selection for Muse Glimmer 1.5 on SM120 GPUs. The change limits automatic FA4 and Humming selection to exact SM120, preserves DGX Spark's previous Marlin setting, and handles quantization sidecars for local paths and Hub IDs. In the author's GSM8K evaluation on one RTX 5090 with real DFlash acceptance, output throughput rose from 742 to 1,713 tok/s on the full set and from 703 to 1,687 tok/s on the 200-question subset, while correctness changed by −0.23 ± 0.27 percentage points on the full set.
**Why it matters:** This is a default-path change for a 30B local model on RTX 50-series hardware, not a one-off benchmark tweak. It also keeps explicit backend choices taking precedence.
**Local inference:** RTX 5090 (SM120) class; DGX Spark explicitly keeps the previous automatic Marlin setting.
Source: SGLang PR #61997, merged Jan 1, 2027 (20:20Z) — https://github.com/sgl-project/sglang/pull/61997

### llama.cpp: aligned 32-bit MXFP4 loads for CUDA MMVQ and MMQ
**Event date:** 2027-01-01 (merged 19:41:07Z / 14:41 EST)
PR #36172 replaced byte-by-byte MXFP4 loading with a shared aligned 32-bit load helper for CUDA MMVQ and MMQ paths. The change moves NVIDIA CUDA MXFP4 MMVQ to vdr=4, matching NVFP4/IQ4_XS handling, and simplifies W4A8 and Blackwell W4A4 tile loading. The author verified correctness on RTX PRO 5000 72GB Blackwell (sm_120a) and A10 (sm_86).
**Why it matters:** MXFP4 expert loading is a common bottleneck for local MoE inference; aligned loads reduce redundant scale work without changing the quant format.
**Local inference:** NVIDIA CUDA GPUs, including RTX PRO 5000 Blackwell and A10-class cards; AMD/HIP MXFP4 stayed at vdr=2.
Source: llama.cpp PR #36172, merged Jan 1, 2027 (19:41Z) — https://github.com/ggml-org/llama.cpp/pull/36172

### Unsloth: Qwen4 prompt groups for 12 GB RTX 40 cards with 64 GB+ RAM
**Event date:** 2027-01-01 (merged 18:17:53Z / 13:17 EST)
PR #29573 extends a Qwen4-35B-A3B UD-Q4_K_XL Studio launch for Linux systems with 64 GB or more RAM. On an RTX 4070 Ti 12 GB with PCIe 3.0 x16, prompt throughput rose from 1,751 to 2,759 tok/s at 16K tokens and from 1,959 to 2,936 tok/s at 32K tokens, with writing essentially unchanged. At least 477 MiB of graphics memory stayed free in the tested configuration.
**Why it matters:** This is a RAM-tier-specific launch path, not a universal speedup claim; the 64 GB+ condition is central to the result.
**Local inference:** One 12 GB RTX 40 card, PCIe 3.0 x16 or faster, Linux x86-64, 64 GB+ RAM.
Source: Unsloth PR #29573, merged Jan 1, 2027 (18:17Z) — https://github.com/unslothai/unsloth/pull/29573

### Unsloth: Qwen4 generation path restored for fast CPUs on 12 GB RTX 30 cards
**Event date:** 2027-01-01 (merged 20:51:23Z / 15:51 EST)
PR #29589 restores the processor path for fast CPUs when running Qwen4-35B-A3B UD-Q4_K_XL on a 12 GB RTX 3080 Ti with 32 GB RAM. Generation in a code chat rose from 86.4 to 109.5 tok/s, while prompt reading fell from 2,613 to 1,927 tok/s at 32K tokens. The change applies only to systems with at least 12 real cores with AVX-512 VNNI and hyper-threading.
**Why it matters:** The trade-off is explicit: generation improves, prefill gets slower. It is a CPU-class-specific tuning decision rather than a blanket performance claim.
**Local inference:** RTX 3080 Ti 12 GB, Ryzen 9 7900X-class fast CPU, 32 GB RAM.
Source: Unsloth PR #29589, merged Jan 1, 2027 (20:51Z) — https://github.com/unslothai/unsloth/pull/29589

### Unsloth: native Windows vision training about 1.3x faster after CPU helper threads rest
**Event date:** 2027-01-01 (merged 21:57:53Z / 16:57 EST)
PR #29604 reduced OpenMP helper-thread spin-waiting from 200 ms to 1 ms while Unsloth prepares batches on native Windows. On an RTX 5090 with Qwen3 VL 2B in 4-bit LoRA training, median step time fell from 260 ms to 192 ms, and busy CPU cores fell from 18–19 to 1.2–1.7.
**Why it matters:** The gain is training-side, not inference-side, and the author measured picture batches only; long text batches were unchanged.
**Local inference:** Native Windows, NVIDIA GPU, RTX 5090 tested; picture-batch training via Trainer.train().
Source: Unsloth PR #29604, merged Jan 1, 2027 (21:57Z) — https://github.com/unslothai/unsloth/pull/29604

### TensorRT-LLM: Qwen MTP row-picking merged, small author-reported gain
**Event date:** 2027-01-01 (merged 18:27:36Z / 13:27 EST)
PR #24957 enables compact row selection at step 0 for Qwen3-Next and Qwen3.5 MTP-Eagle by default, limited to BF16, TP=1, PP=1, CP=1, and no attention DP. The author reported +0.754% median videos/s across three paired runs, with an earlier comparison showing −0.06% and a TP2 MoE draft loop about 3.7% slower in diagnostics.
**Why it matters:** The effect is marginal and guard-limited; this is a stability/API change more than a headline speedup.
**Local inference:** NVIDIA TensorRT-LLM, BF16 TP1/PP1/CP1 Qwen MTP paths.
Source: TensorRT-LLM PR #24957, merged Jan 1, 2027 (18:27Z) — https://github.com/NVIDIA/TensorRT-LLM/pull/24957

## Community / local tooling

### HN: aheno load balancer for local AI agents
**Event date:** 2027-01-01 (HN story 20:51:59Z / 15:51 EST)
The HN submission describes a load balancer/scheduler for local agents so multiple Claude Code/Codex-style jobs take turns rather than overheating a Mac. The GitHub README says Mac support is complete, Windows is experimental, and the tool uses less than 1% of one core while running in the background on Mac. The author notes numbers came from one 8 GB MacBook Air and that speed is not promised.
**Why it matters:** This is a local multi-agent scheduling tool, not a model release; it addresses contention when several local agents run heavy builds/tests concurrently.
**Local inference:** Mac primarily; Windows experimental. No GPU/VRAM requirement stated.
Source: HN story 51152014, Jan 1, 2027 (20:51Z) — https://news.ycombinator.com/item?id=51152014; GitHub repo — https://github.com/farilyaz/ahenobarbus

## Also noted
- vLLM PR #78717 upgraded FlashInfer to 0.7.8.post1 (merged 17:58Z / 12:58 EST). Source: https://github.com/vllm-project/vllm/pull/78717
- Ollama PR #21209 preserved chat logprobs across split thinking tags (merged 21:07Z / 16:07 EST). Source: https://github.com/ollama/ollama/pull/21209

## Coverage notes
- Verified items: 8 (6 main + 2 also-noted).
- Ledger dedupe: 1 candidate suppressed as already reported (MAGI-2 lastModified 14:36Z, pre-window and already in ledger).
- r/LocalLLaMA returned HTTP 404; HF trending was used only as a lead screen, with individual API timestamps checked for candidates.
- No hardware/silicon news verified in this 5-hour window; the verified set is inference software and local tooling.
