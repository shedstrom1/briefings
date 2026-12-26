# AI Hardware & Local Models Brief — 2026-12-26 12:45 EST

Window: 2026-12-26 07:45 EST → 2026-12-26 12:45 EST (2026-12-26 12:45Z → 17:45Z). New items only; the event date governs, not a later re-coverage.

## TL;DR

- Four new community artifacts matter for local inference: a four-V100 DeepSeek build with host-RAM experts, a DGX Spark UltraMTP optimization stack, a 2-bit Inkling-2-Mini pack for the RTX 5060 Ti 16 GB, and a zero-training Inkling-2-Mini “Thinkingless” edit with GGUF tiers.
- Apple M5 Ultra, Neutrino-2, and GLM-5.4 also received new draft/quantization artifacts; these are community releases, not new official base weights.
- vLLM and SGLang merged correctness and scheduling changes: NemoChonk weight-reload fixes, an AITER zero-expert fix, and an SM103 longest-KV-first scheduler with author-reported long-context gains.
- No new official open-weight base model or silicon/GPU/NPU/HBM/workstation announcement was verified in this window.

## AI hardware and silicon

No new in-window silicon, GPU, NPU, HBM, workstation, mini-PC, or driver announcement was verified. Vendor newsrooms and hardware indexes were swept; the ADATA CES 2027 item was already tagged `missed:` in the ledger and was not repeated.

## Model releases

No new official open-weight base-model release was verified. In particular, the in-window `jdugi5/Qwen3.8-2.4T-A95B` repository is a mirror of the official `Qwen/Qwen3.8-2.4T-A95B` repository, whose `createdAt` is 2026-08-08, so it is not a new release.

## Community spins and quantizations

**Volta 4X AmPLIfy — DeepSeek-V4.1-Flash-1214 on four V100s with host-RAM experts (update on the previously reported DeepSeek-V4.1-Flash-1214 line)**

Event: 2026-12-26 15:55:52 UTC (10:55:52 EST); Hugging Face card created 16:00:05 UTC.

The new Apache-2.0 engine and conversion scripts serve all 15,360 routed experts at DeepSeek’s own 4-bit values, with the experts held in host memory and about two fifths also resident on four V100-SXM2 32 GB cards. The author reports 114–133 tok/s for one chat, a 128K prompt read in 19 seconds, and three concurrent chats at up to 524,288 tokens each; the full 429 GB download/conversion was not run end-to-end. The card also reports 96.3% same-first-token agreement on 38 texts.

**Why it matters:** This is a concrete way to run a very large MoE on older Volta hardware by using CPU memory for experts that do not fit on the cards. It is a new engine/recipe on the previously reported 1214 model line, not a new base checkpoint; results are author-reported and require a large host-memory and storage budget.

**Local inference:** Four Tesla V100-SXM2 32 GB cards on one NVLink board, 308 GiB RAM (411 GiB recommended), eight AVX2 cores, and about 890 GB storage; experts are host-RAM backed with partial GPU residency.

Source: GitHub, “Volta 4X AmPLIfy,” created 2026-12-26 15:55:52 UTC, https://github.com/ProprietaryLegal/Volta-4X-AmPLIfy-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-4xV100-SXM2-TP4
Source: Hugging Face, model card created 2026-12-26 16:00:05 UTC, https://huggingface.co/ProprietaryLegal/Volta-4X-AmPLIfy-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-4xV100-SXM2-TP4

**Zoli2k DGX Spark UltraMTP — INT4 overlays and speculative-decoding stack for a 125B MoE (new community optimization stack)**

Event: 2026-12-26 14:12:45 UTC (09:12:45 EST).

This Apache-2.0 repository adds non-destructive INT4-g32 overlays for all 300 target side layers and the MTP drafter, online FP8 HyperConnections, a sliced draft vocabulary, and batch-adaptive speculative depth. Its final ablation reports 108.03 tok/s at 16K context with two concurrent requests and 154.16 tok/s at 8K with five; the card also reports capacity for 1,069,932 FP8 KV tokens. These are author-reported measurements using a custom `vllm-node-b12x`/`sparkrun` stack, not stock vLLM.

**Why it matters:** The overlays reduce memory traffic without modifying the roughly 70 GB base checkpoint, making a 125B MoE more practical on one DGX Spark. The custom kernels and recipes are the new artifact; the underlying Orca checkpoint is a separate upstream model.

**Local inference:** One NVIDIA DGX Spark GB10 (`sm_121a`) with 121 GiB unified LPDDR5X; the repository contains 1.82 GB of side-layer overlays and 1.56 GB of MTP overlays in addition to the base checkpoint.

Source: Hugging Face, created 2026-12-26 14:12:45 UTC, https://huggingface.co/Zoli2k/Qwen3.8-Flash-Next-125B-A5B-Orca-UltraMTP-DGX-Spark
Source: Hugging Face API, `createdAt` 2026-12-26T14:12:45Z, https://huggingface.co/api/models/Zoli2k/Qwen3.8-Flash-Next-125B-A5B-Orca-UltraMTP-DGX-Spark

**DACSBR Inkling-2-Mini UD-IQ2_XXS for Basalt — 2-bit pack for the RTX 5060 Ti 16 GB (update on the previously reported Inkling-2-Mini quantization line)**

Event: 2026-12-26 16:36:41 UTC (11:36:41 EST).

The 10.6 GB Basalt pack includes the DSpark drafter and is intended to fit whole on a 16 GB card. The author reports 195.5 tok/s decode, 132.1 conversation, 242.3 structured, and 106.4 prose tok/s on one RTX 5060 Ti 16 GB at 180 W, with 3,039/2,605 tok/s prefill at 16K/64K. Quality is explicitly lower: KLD 0.0852 and 87.84% same-top-1 versus 0.0030 and 97.83% for the release pack; the 12 GB-card result is only a simulation with experts in system RAM.

**Why it matters:** This gives the 5060 Ti 16 GB class a compact Basalt option, but the quality tradeoff is substantial and should be compared with the 19.6 GB release pack before choosing it. The new artifact is the 2-bit Basalt conversion, not a new Inkling base model.

**Local inference:** RTX 5060 Ti 16 GB using Basalt `sm_120`; 12 GB cards require host-RAM expert offload and were not tested on real hardware in this report.

Source: Hugging Face, created 2026-12-26 16:36:41 UTC, https://huggingface.co/DACSBR/Inkling-2-Mini-UD-IQ2_XXS-Basalt

**Ash-Eriga Inkling-2-Mini-Thinkingless — zero-training weight-space edit plus 12 GGUF tiers (update on the previously reported Inkling-2-Mini family)**

Event: base repository created 2026-12-26 13:44:42 UTC (08:44:42 EST); GGUF repository created 14:00:11 UTC (09:00:11 EST).

Thinkingless applies a closed-form rank-1 update to five BF16 attention layers while leaving the MoE experts untouched. The card reports that at `high` effort it reduces thinking tokens by about 35% on GPQA and 12% on LiveCodeBench, and at `xhigh` raises LiveCodeBench by 4.0 points while using 22% fewer tokens; these are single-seed, author-run evaluations. The GGUF release keeps the five edited layers in BF16 and offers IQ3_XS through Q8_0, NVFP4, projectors, and a DSpark draft.

**Why it matters:** This is a new way to improve reasoning efficiency without retraining, and the GGUF ladder makes the edit usable on consumer GPUs. The merged checkpoint has not been independently re-benchmarked on GPU, so the quality and speed claims remain author-reported.

**Local inference:** NVFP4 is 16.45 GiB and Q4_K_M is 16.33 GiB, fitting a 24 GB GPU or a 32 GB Mac class system; GGUF use requires llama.cpp `b13721` or newer, while the merged checkpoint can be served by vLLM/SGLang/Transformers.

Source: Hugging Face, base created 2026-12-26 13:44:42 UTC, https://huggingface.co/Ash-Eriga/Inkling-2-Mini-Thinkingless
Source: Hugging Face, GGUF created 2026-12-26 14:00:11 UTC, https://huggingface.co/Ash-Eriga/Inkling-2-Mini-Thinkingless-GGUF

**JMNI Labs NemoChonk-Nano Superalloy — native Metal 4 pack for M5 Ultra (update on the previously reported NemoChonk-Nano family)**

Event: 2026-12-26 14:27:47 UTC (09:27:47 EST).

The Superalloy repository contains actual weights and a native Apple10 Metal 4 runtime for NemoChonk-Nano-95B-A7B-Preview. It reports 51.12 GiB of weights, 229 precompiled PSOs, and 2.93 million live KV tokens at a 74G memory limit on a 96 GB Mac Studio; author benchmarks include 175.8–188.7 tok/s at 8K and 160.2 tok/s at 128K with MTP-3, and 1,155.6 aggregate tok/s at concurrency 32.

**Why it matters:** This targets long-context NemoChonk inference on high-end Apple Silicon with no reported swap growth. It is a custom Apple10 NAX/Metal 4 package, not a standard MLX release, and the throughput figures are author-reported.

**Local inference:** Apple M5 Ultra with 96 GB or more unified memory, macOS 27.x, and a 74G GPU memory limit; the pack is 51.12 GiB.

Source: Hugging Face, created 2026-12-26 14:27:47 UTC, https://huggingface.co/JMNI-Labs/NemoChonk-Nano-95B-A7B-Superalloy
Source: Hugging Face API, `createdAt` 2026-12-26T14:27:47Z, https://huggingface.co/api/models/JMNI-Labs/NemoChonk-Nano-95B-A7B-Superalloy

**Neutrino-2 GGUF — independent packed conversion for a 6 GB laptop GPU**

Event: 2026-12-26 12:57:55 UTC (07:57:55 EST). The underlying Neutrino-2 weights predate this window; this is a new community conversion, not a new base model.

The repository converts the Neutrino-2 server weights into a 5.23 GB packed GGUF plus a 233 MB speculative head. It requires custom Trellis kernels and does not run on stock llama.cpp, Ollama, or LM Studio. On an RTX 3060 Laptop 6 GB, the author reports 53–56 tok/s at 8K, 42.8 tok/s at 32K, and 37.5 tok/s at 64K, with about 5.3 GB VRAM at 32K; the card also notes factual wobble and an 85 °C sustained-load temperature.

**Why it matters:** This brings the 26.4B Neutrino-2 model to a 6 GB laptop GPU through a custom runtime, but it is not a drop-in GGUF for existing tools and has quality and thermal caveats.

**Local inference:** RTX 3060 Laptop 6 GB with 16 GB RAM, using the author’s PolyStrata build or a patched llama.cpp with the required kernels.

Source: Hugging Face, created 2026-12-26 12:57:55 UTC, https://huggingface.co/hirokidesuyo/Neutrino-2-GGUF

**Neutrino-2 Weight-Space Programming — task-routed adapters for the 4.8 GB model**

Event: 2026-12-26 16:55:30 UTC (11:55:30 EST). The base Neutrino-2 weights predate this window; these are new adapter artifacts.

Three signed FADAPT01 rank-16 adapters, each 3.198 MB, target Neutrino-2. The s10 adapter raises weak-3 parallel tool calling from 33.33% to 58.33% (+25 points) but loses 10 points on a 20-task IFEval slice; separately, `effort=low` improves BFCL weak-6 by 16.67 points at 1.8× speed. The card recommends task-routed use rather than an always-on default, and the benchmark slices are small.

**Why it matters:** These adapters provide task-specific tuning without changing the 4.8 GB base weights, which is useful for agent workloads on small Macs and NVIDIA cards. They are not a general quality improvement across every benchmark.

**Local inference:** A 16 GB Apple M5 MacBook Air or an NVIDIA GPU with 6 GB or more (8 GB or more for full speed), using the 4.8 GB Neutrino-2 base and the Fermion runtime.

Source: Hugging Face, created 2026-12-26 16:55:30 UTC, https://huggingface.co/jstarks/Neutrino-2-Weight-Space-Programming

**Kindling AI GLM-5.4 DFlash2 EXLR8 K4 — compact speculative drafter (update on the previously reported GLM-5.4 family)**

Event: 2026-12-26 15:58:44 UTC (10:58:44 EST).

The EXLR8 K4 DFlash2 drafter is 1.225 GB, 68.1% smaller than the 3.84 GB BF16 source drafter, and saves 101 MB per GPU at TP=4. Paired four-boot ABBA tests on four DGX Spark systems report +2.99% end-to-end throughput at C=4 and +3.01% at C=8 over the default INT4 drafter, while full-vocabulary verification remains against the target model.

**Why it matters:** This is a small drafter that can improve speculative decoding on DGX Spark without changing the target GLM-5.4 weights. The gain is author-reported and specific to the EXLR8 target alignment.

**Local inference:** Four NVIDIA DGX Spark systems at TP=4, targeting GLM-5.4 EXLR8 quantized weights; the drafter itself is 1.225 GB.

Source: Hugging Face, created 2026-12-26 15:58:44 UTC, https://huggingface.co/kindlingai/glm-5.4-dflash2-exlr8-k4

## Inference software and benchmarks

**vLLM #77285 — NemoChonk weight-reload correctness fix**

Merged: 2026-12-26 17:15:57 UTC (12:15:57 EST).

The PR keeps CuTe-DSL MXFP4 `alpha` and `clamped_relu2_limit` constants, and Nemotron Shortcut `clamp_limit`, in `kept_constants` across weight reloads. Before the fix, NemoChonk Nano answered 0/64 GSM8K questions after a reload; with the fix it answered 58/64 and then 60/64, with additional dummy-load, layerwise-reload, weight-transfer, and sleep/wake coverage. Some Marlin tests fail on main because of a PTX version issue, not because of this change.

**Why it matters:** This prevents silent wrong answers when serving NemoChonk or Nemotron Shortcut models through live weight reloads on Blackwell. It is a correctness fix, not a throughput feature.

**Local inference:** GB200 SM100 test environment; NemoChonk Nano/Flash MXFP4 and Nemotron Shortcut NVFP4 reload paths.

Source: GitHub PR #77285, merged 2026-12-26 17:15:57 UTC, https://github.com/vllm-project/vllm/pull/77285
Source: GitHub merge commit, https://github.com/vllm-project/vllm/commit/6b9904885c0cde4547f3b005db0d92d92fb9ef41

**SGLang #37208 — SM103 longest-KV-first decode scheduling**

Merged: 2026-12-26 17:41:12 UTC (12:41:12 EST).

The PR sorts merged decode batches longest-KV-first only for the SM103 `trtllm_mha` backend, avoiding an in-graph gather/scatter. On four GB300 systems running long-context Qwen3.5-397B-A17B-FP8, the author reports +9.3% output throughput, 14% lower median inter-token latency, and +12.5% decode throughput at 256 running requests; short-context gains were within noise. Accuracy and request-isolation tests passed.

**Why it matters:** This improves long-context serving on GB300 without changing the attention kernel, and is opt-in through the backend’s `prefers_longest_kv_first` setting. The gain is author-reported and workload-dependent.

**Local inference:** Four GB300 SM103 systems at TP=4, including long-context FP8 models such as Qwen3.5-397B-A17B-FP8.

Source: GitHub PR #37208, merged 2026-12-26 17:41:12 UTC, https://github.com/sgl-project/sglang/pull/37208
Source: GitHub merge commit, https://github.com/sgl-project/sglang/commit/814d04f2be9a7ab45f93ef62596cda8022ff748b

**Also noted — vLLM #76867 and llama.cpp #35790**

Merged: vLLM #76867 at 2026-12-26 17:15:42 UTC (12:15:42 EST); llama.cpp #35790 at 16:55:40 UTC (11:55:40 EST).

The vLLM PR fixes AITER zero-expert routing so a token that selects both real expert 0 and a zero/identity expert does not lose expert 0’s output; the MI300X test went from 71/32,256 incorrect MoE outputs to zero. The llama.cpp PR skips residual scale 1.0 in IBM Granite models and reports approximately 1.01× prompt-processing and token-generation speedups on an RTX PRO 5000 Blackwell.

**Why it matters:** The AITER change is a correctness fix for ROCm MoE serving, while the Granite change is a small but real inference optimization for supported models.

**Local inference:** vLLM #76867 was tested on one MI300X gfx942 with AITER; llama.cpp #35790 was tested on a Ryzen Threadripper PRO 9965WX with RTX PRO 5000 Blackwell using Granite 4.2 3B Q4_K_M.

Source: GitHub PR #76867, merged 2026-12-26 17:15:42 UTC, https://github.com/vllm-project/vllm/pull/76867
Source: GitHub PR #35790, merged 2026-12-26 16:55:40 UTC, https://github.com/ggml-org/llama.cpp/pull/35790

## Coverage notes

- **Verified count:** 11 in-window report units: 4 lead community artifacts, 4 also-noted community artifacts, 2 inference-software leads, and 1 inference-software also-noted bundle. No new official base weights or silicon launches were verified.
- **Ledger dedupe:** 7 ledger/missed suppressions were excluded (STH iMac M6 24GB, vLLM v0.36.0, Ollama v0.40.26-rc1, SGLang v1.0.1, Dory2.0 GGUF, Open-IOV, and the repeat ADATA `missed:` footnote). Another 8 candidates were excluded as pre-window re-coverage, empty, or pending: the Neutrino-2 base Tom’s Hardware re-coverage, the `jdugi5` Qwen3.8-2.4T mirror, empty CreeJee unified repositories, `superbolt-labs` EXL3 with no weights, empty `kisi-community` repository, `alder-ai` repository without a model card, `felix86lee` repositories with weights still pending, and the date-only 00:00 Itsy-vs-Pi blog post.
- **Footnotes:** No new “Just missed the window” footnotes were used. ADATA and SGLang v1.0.1 were already tagged `missed:` and were not repeated.
- **Coverage limitations:** Reddit’s anonymous Atom lane returned 404 after a 429, so no Reddit items were verified. NVIDIA, AMD, Intel, Qualcomm, and Apple newsrooms had no new in-window AI hardware item; MLCommons’ latest results were v6.1 from September 16. TechPowerUp’s archive showed December 25 material and the already-footnoted ADATA re-coverage; The Register atom and Techmeme river had no in-scope in-window item. Hugging Face createdAt searches were targeted rather than a full catalog exhaust, and many uploads were empty or pending. Community model cards and PR benchmarks are author-reported unless independently replicated; no independent second-outlet coverage was found for the new community artifacts.
