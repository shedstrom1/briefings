# AI Hardware & Local Models Brief — Nov 29, 2026 (early edition)

**Window:** 2026-11-28 17:45 EST → 2026-11-29 08:38 EST (previous fire → now; overnight Sat→Sun). New-items-only against the reported ledger.

- **Browser local inference gets a real upgrade:** llama.cpp merged a WebGPU weight-scale epilogue that finally runs the NVFP4 experts of Inkling 2 Mini and the Q8_0 experts of Gemma 4 26B on the GPU instead of dumping them on the CPU — with CUDA-matching perplexity.
- **AMD's MI325X gets a validated Kimi-K3.1-Pro serving path:** a vLLM recipe adds TP8 + decode-context-parallel 8 and shows INT6 all-reduce matching BF16 accuracy while cutting TTFT 4.6% and raising output throughput 2.8%.
- **MiniCPM5-15B-A2.5B lands in vLLM:** native BF16 + GPTQ INT4 (W4A16) MoE support with DSpark draft-head export, validated on H800 at TP2/TP4.
- **TensorRT-LLM adds Kimi K3.1 Pro modeling_v2 targets** for GB300 (MXFP4) and Vera Rubin (NVFP4), with DFlash2 spec-decode and Helix context-parallel generation.
- **Community quant wave (overnight):** bartowski shipped GameDojo-4B and GemClone-31B imatrix ladders; mradermacher put out a Heretic-abliterated S5-nano vision quant. No new silicon was disclosed in-window.

## Inference software and benchmarks

**llama.cpp: WebGPU weight-scale epilogue puts scaled experts back on the GPU** (2026-11-29, 08:01 EST / 13:01 UTC merge)
Since PR #28898, WebGPU rejected any MUL_MAT/MUL_MAT_ID carrying a weight scale, so scaled-weight layers — notably the NVFP4 experts of Inkling 2 Mini and the Q8_0 experts of Gemma 4 26B — silently fell back to host memory and ran on the CPU. PR #33266 applies the scale in a small epilogue kernel (per-tensor, per-output-channel, per-expert, or per-expert-per-channel) and switches the tiled MUL_MAT_ID accumulation to f32, because the unscaled NVFP4 sums overflowed f16 and produced infinities on real Inkling 2 Mini checkpoints. `test-backend-ops` now passes 18130/18130; both models load fully on WebGPU with perplexity in line with CUDA (Inkling 2 Mini 4.538 vs 4.546). The f32 accumulation costs about 7% of Inkling 2 Mini prompt processing and nothing measurable on Gemma 4 26B.
**Why it matters:** scaled-weight MoE quants — the same families people actually download — could not run on the browser GPU path at all. This closes the gap with Metal (#28898), Vulkan (#29791) and OpenCL (#33240), making WebGPU a legitimate local-inference backend rather than a CPU fallback with extra steps.
**Local inference:** targets WebGPU browsers (Chrome/Edge, including Apple Silicon); the two named beneficiaries are 26B/31B-class MoE VLMs that need roughly 20–24 GB at Q8_K — too big for an 8 GB card but viable in a browser on a 32 GB+ unified-memory Mac or a 24 GB+ discrete card.
Source: [llama.cpp PR #33266](https://github.com/ggml-org/llama.cpp/pull/33266), merged 2026-11-29 08:01 EST (13:01 UTC).

**vLLM: validated Kimi-K3.1-Pro path on 8x MI325X, with INT6 QuickReduce all-reduce** (2026-11-29, 03:33 EST / 08:33 UTC merge)
PR #65958 adds the gfx942 (8x MI325X) configuration to the existing K3.1-Pro recipe: single-node TP8 with decode context parallel size 8 over `a2a`, routed experts requantized to groupwise INT4 at load, and `fp8_ds_mla` KV cache. Its most useful result is a controlled comparison of the prefill all-reduce dtype. Setting `VLLM_ROCM_QUICK_REDUCE_QUANTIZATION=INT6` matched BF16 within GSM8K error bars (0.9773/0.9757 vs 0.9765/0.9750 flexible/strict), held passkey confidence at 32k and 120k, cut TTFT 4.6% at both 32k and 128k input, and added 2.8% output throughput at 32k/1k concurrency 16. INT4 was faster still but broke long-context answer confidence, so the recipe deliberately stops at INT6 Decode all-reduces stay on AITER's BF16 path.
**Why it matters:** this is a primary-source, not vendor-marketing, measurement of how far a quantized collective can be pushed on AMD silicon without hurting long-context accuracy — and it is the first published MI325X K3.1-Pro config with DCP8 (KV span 1.49M → 8.29M tokens).
**Local inference:** datacenter-class — one 8x MI325X node (8x 144 GB HBM3e); not a single-GPU or mini-PC target. The INT6/INT4 tuning lesson applies to any TP setup using quantized all-reduce.
Source: [vLLM PR #65958](https://github.com/vllm-project/vllm/pull/65958), merged 2026-11-29 03:33 EST (08:33 UTC).

**vLLM adds native MiniCPM5-15B-A2.5B support (BF16 + GPTQ INT4, DSpark-ready)** (2026-11-29, 04:51 EST / 09:51 UTC merge)
PR #69127 implements `minicpm5_moe` under vLLM with gated GQA and FP32-sigmoid MoE routing, serving BF16 and GPTQ INT4 W4A16 (AWQ GEMM layout, group size 128) through existing kernels. It exports target hidden states for the DSpark proposer. On H800s, BF16 and INT4 passed all 24 inference requests at TP2 and TP4, with identical token IDs DSpark on and off. The base weights are an OpenBMB release from earlier in the week, so this is the inference-side support landing, not the weight disclosure.
**Why it matters:** a 15B-total / 2.5B-active MoE with a first-class INT4 path and a draft head is exactly the shape that suits a single high-VRAM card or a DGX Spark; day-0 engine support determines whether it is usable locally on release.
**Local inference:** 15B-A2.5B MoE — BF16 needs roughly 30 GB, GPTQ INT4 roughly 9–10 GB, putting the quantized build inside an RTX 5060 Ti 16GB / RTX 3090 class card, with DSpark speculative decoding available if a draft checkpoint is supplied.
Source: [vLLM PR #69127](https://github.com/vllm-project/vllm/pull/69127), merged 2026-11-29 04:51 EST (09:51 UTC).

**TensorRT-LLM: Kimi K3.1 Pro modeling_v2 targets for GB300 and Vera Rubin** (2026-11-28, 19:43 EST / 2026-11-29 00:43 UTC merge)
PR #22660 brings `kimi_k31` into the modeling_v2 family. K3.1 is K3 plus a DeepSeek sparse-attention indexer on its 24 MLA layers, served with the DFlash2 drafter. It defines seven validated targets: MXFP4 for GB300/B300 (SM103) with TEP8/DEP16 and Helix CP, and NVFP4 for Vera Rubin (SM107) with TEP8, DEP16 across four trays and Helix CP8 generation. Routing refuses unvalidated deployments before load; SM100 is refused for both checkpoints, and the NVFP4 default refuses a deployment without DFlash2. Drafter context KV travels with the prompt KV in disaggregated serving.
**Why it matters:** a concrete statement of which parallelism and precision combinations NVIDIA considers production-valid for the next two GPU generations — useful when sizing a deployment or deciding whether a checkpoint will even load.
**Local inference:** GB300/Vera Rubin datacenter targets only (SM103/SM107, 8–32-way TP/EP); no consumer-GPU target is declared, and SM100 (Hopper) is explicitly unsupported for these checkpoints.
Source: [TensorRT-LLM PR #22660](https://github.com/NVIDIA/TensorRT-LLM/pull/22660), merged 2026-11-28 19:43 EST (2026-11-29 00:43 UTC).

## Community spins and quantizations

**bartowski: GameDojo-4B imatrix GGUF ladder (computer-use VLM)** (2026-11-29, 04:47 EST / 09:47 UTC upload)
A full imatrix quant ladder of THUSI-Lab's GameDojo-4B — a Qwen3.5-4B-based image-text model fine-tuned for game-agent/computer-use control (arXiv 2611.30771) — from IQ2_M through Q8_0 and bf16, with Q8_0/f16 mmproj files and per-tensor layout JSONs. The base model was published in late November; this is the community quantization arriving in-window.
**Why it matters:** computer-use VLMs are the current local-agent frontier, and a 4B model with a complete quant ladder is the first version most people can actually run.
**Local inference:** 4B-class Qwen3.5 VLM; at Q4_K_M it fits comfortably in 6–8 GB of VRAM or system memory, and the mmproj keeps vision input usable on the same card.
Source: [bartowski/THUSI-Lab_GameDojo-4B-GGUF](https://huggingface.co/bartowski/THUSI-Lab_GameDojo-4B-GGUF), created 2026-11-29 09:47 UTC.

**mradermacher: S5-nano-heretic GGUF (abliterated Brazilian hybrid-attention vision model)** (2026-11-29, 03:52 EST / 08:52 UTC upload)
A full imatrix ladder (IQ4_XS through f16, plus Q8_0/f16 mmproj) of rodrigomt's Heretic-abliterated S5-nano — Maritaca's Brazilian Portuguese hybrid-attention vision model with MTP support, tagged uncensored. The ladder covers IQ2/IQ3/IQ4/IQ5/IQ6 families for edge deployment.
**Why it matters:** another sign that Heretic-style refusal removal is becoming a standard third-party tier for small regional VLMs, and one of few hybrid-attention vision quants aimed at edge hardware.
**Local inference:** small (nano-class, ~4B) vision model; at 4-bit it is an 8 GB-card or phone/edge-SoC target, with mmproj shipped alongside for image input.
Source: [mradermacher/S5-nano-heretic-GGUF](https://huggingface.co/mradermacher/S5-nano-heretic-GGUF), created 2026-11-29 08:52 UTC.

**bartowski: Ateron Gemma-4-GemClone-31B imatrix GGUF ladder** (2026-11-29, 03:56 EST / 08:56 UTC upload)
A broad imatrix ladder (IQ2_M up to Q8_0, plus a two-shard bf16 and Q8_0/f16 mmproj) of Ateron's Gemma-4 31B "GemClone" any-to-any merge. Layout JSON/tensor-type files are included for each quant.
**Why it matters:** Gemma-4 31B any-to-any merges are becoming a recurring local multimodal base; a documented imatrix ladder is what makes the merge practical outside its author's machine.
**Local inference:** 31B-class any-to-any model — a Q4_K_M build lands in the low-20 GB range, so 24 GB VRAM or 32 GB+ unified memory; the bf16 tier needs a multi-GPU or large-unified-memory host.
Source: [bartowski/Ateron_Gemma-4-GemClone-31B-GGUF](https://huggingface.co/bartowski/Ateron_Gemma-4-GemClone-31B-GGUF), created 2026-11-29 08:56 UTC.

## Also noted

- **SGLang** merged length-aware decode top-k for the Hy4-Flash IndexPool (#52400, 08:23 EST) — an indexer-side perf tweak for the sparse-attention flagship. Source: [commit](https://github.com/sgl-project/sglang/commit/7716b0dece680e29eb0470ae6794b7203f495a3b).
- **TensorRT-LLM** introduced the KDA MTP replay design (#19848, 06:25 EST). Source: [commit](https://github.com/NVIDIA/TensorRT-LLM/commit/de9f286fb5f7577b644bb65579e6a601df1b3b11).
- **SGLang diffusion** replayed prepared MOSS-Image conditioning (#53713, 08:16 EST) and reused tiled VAE posterior moments for repeated MiniMax-H3 image edits (#53645, 05:53 EST), cutting redundant prep on iterative edits.
- **llama.cpp** corrected the Gemma 4 12B model-size label (#33275, 04:39 EST) — a display-only fix.
- **Ollama** bumped its Go toolchain to 1.26.11 and refreshed x/net (#19992, 19:02 EST Nov 28); maintenance, not an AI-capability change.

## Coverage notes

- **Verified: 12 in-window items** (4 lead, 3 community-quant, 5 also-noted), each from a fetched page carrying an in-window timestamp. Counting unit: distinct events/merges, not headings; the MiniCPM5 and K3.1-Pro weight releases are out-of-window events reported here only as in-window engine support.
- **Ledger dedupe: 12 candidates suppressed** as already reported or already footnoted — including Razor Lake 12P bLLC, the Tenet Unslop-v3 35B ladder, llama.cpp #32257, NextSilicon Arbel, the DRAM 2027/2028 price-turn note, the TSMC A14/A16 OIP-Munich roadmap re-coverage, and the Arc B580 EOL/$599 Newegg follow-up.
- **No new AI silicon in-window.** Tom's Hardware, VideoCardz, TechPowerUp and ServeTheHome were on weekend/Cyber-Monday autopilot (deals, the already-covered RDNA5 kernel work, Razor Lake die-size rumors); the only process-node story was a ComputerBase relay of the already-footnoted OIP Munich roadmap. Nothing here merits a new hardware entry.
- **Dead lane:** r/LocalLLaMA was unavailable this run (anonymous Atom feed HTTP 404, then 429). The HN river by-date sweep surfaced only an old (September) arxiv precision-format paper and non-hardware stories; no community benchmark posts verified in-window.
- **Two-strike rule applied:** no third attempts on the dead Reddit lane or the failed BleepingComputer-style slug guesses; no padding with out-of-window Cyber Monday deal posts.
