# AI Hardware & Local Models Brief — Monday, November 30, 2026 (07:45 edition)

**Window:** 2026-11-29 17:45 EST → 2026-11-30 08:55 EST (previous fire → this fire; the 07:45 slot ran late). Times are ET unless tagged GMT/UTC.

**TL;DR**
- **nvdriver**, a clean-room Rust Linux driver for NVIDIA GPUs, broke onto the HN front page and landed its largest capability commit in-window: V100 HBM2 clocks unlocked to 1,041.7 GB/s (+26.2%), with llama.cpp pp512 +12.3% versus NVIDIA's proprietary 580.178.04.
- AMD's next-generation mobile APU names leaked as **Ryzen AI 9 575 / Ryzen AI 7 555**, Zen 6 "Medusa Point" — evidence AMD keeps the Ryzen AI (NPU) brand rather than renaming it.
- **No new base weights in-window.** GLM-5.4 (Nov 23), China Mobile's Xing4.1-Preview (Nov 22, and already reported here), and Samsung's 500-layer NAND (Nov 26) all predate the window; in-window articles about them are re-coverage.
- The community-quant lane stayed busy: **53 in-window GGUF uploads from mradermacher**, highlighted by the looped-transformer **OFL-26B-Uncensored**, **Kimi-Linear-48B-A3B-Think**, and an MTP-head-preserving **Qwen3.8-27B** heretic spin.
- Overnight inference-stack waves: ~16 in-window llama.cpp commits, ~40 vLLM, ~70 SGLang, ~30 TensorRT-LLM — mostly Blackwell/Rubin kernels, KV-cache and spec-decode plumbing.

---

## AI hardware and silicon

### nvdriver: clean-room Rust NVIDIA kernel driver gets its biggest subsystem port — and a front-page moment
**Event date:** in-window capability commit 2026-11-30 08:33 EST (13:33 UTC); HN front page 07:24 EST; VideoCardz coverage 06:41 EST. (Project repo first went public Nov 27 and v0.1.0 landed Nov 29 03:22 UTC — both pre-window; reported here on the strength of the in-window commit and breakout coverage.)

QuixiAI's `nvdriver` (`nvidia_rs.ko`) is a `#![no_std]` Rust Linux kernel driver written as a drop-in replacement for NVIDIA's proprietary kernel module. It runs unmodified CUDA/PyTorch/cuDNN/NCCL/llama.cpp userspace and unmodified stock companion modules, and removes product-tier gates: PCIe/BAR1 P2P, Resizable BAR1 by default, GPUDirect RDMA, unrestricted NVENC, and unprivileged profiling. The in-window commit `f002da3` ports Tier 1 and Tier 2 of the 580.178.04 subsystems — PMU stack, HWPM/UVM_TOOLS, InfoROM, live IRQ, MPS/dmabuf, Video, Display, and MIG/IMEX/GSP-RM — broadening support from its validated Volta base toward Turing through Rubin. On 8× Tesla V100-SXM2-32GB the authors report 77/77 CUDA parity checks, 8.33 TB/s aggregate HBM2 STREAM Triad, and per-card HBM2 clocks raised from 877.5 to 1107 MHz (V100S factory spec).

**Why it matters:** This is driver-level capability change, not a paper. The tensor-rate unlocks that community tools previously delivered through separate patches are being folded into a drop-in kernel module, and the P2P/NVLink work directly affects how affordably a multi-GPU local-inference box can be wired.

**Local inference:** Targets discrete PCIe NVIDIA GPUs from Maxwell/Pascal/Volta (native, non-GSP) through Turing, Ampere, Hopper, Ada, Blackwell and Rubin (GSP-RM). Validated hardware is 8× V100 32GB; Jetson/Tegra SoCs are explicitly unsupported. FP16 GEMM on V100 measured 107.17 TFLOPS vs 97.69 proprietary (+9.7%); llama.cpp pp512 34,884 vs 31,067 tok/s. These are author-reported on own hardware.

**Source:** GitHub repository and README (repo created 2026-11-27T20:42:34Z; in-window commit 2026-11-30T13:33:37Z) — https://github.com/QuixiAI/nvdriver
**Source:** Hacker News, "Nvdriver is a clean-room, open-source Rust Linux kernel driver for Nvidia GPUs" (posted 2026-11-30T12:24:47Z, 161 points, front page) — https://news.ycombinator.com/item?id=50698903
**Source:** VideoCardz, "Reverse-engineered NVDRIVER Linux driver targets Maxwell through Rubin GPUs" (2026-11-30 10:41 GMT) — https://videocardz.com/?s=NVDRIVER

### AMD Ryzen AI 9 575 / Ryzen AI 7 555: Zen 6 "Medusa Point" names leak
**Event date:** 2026-11-30 08:38 EST (13:38 GMT).

Leaker HXL surfaced the first model names for AMD's Zen 6-based Medusa Point mobile APUs: Ryzen AI 9 575 (MDS1 LP) and Ryzen AI 7 555 (MDS2 LP), positioned as successors in the Ryzen AI 500 series. VideoCardz notes the "AIR" spelling in the leak is likely a registered-trademark marker from a plain-text conversion rather than a new brand, and that Microsoft's processor roadmap has already referenced the Ryzen AI 500 series. Core counts, clocks, iGPU and NPU TOPS are all still TBC.

**Why it matters:** It is an early read on the 2027-onward local-AI laptop roadmap: AMD appears to be keeping the Ryzen AI/NPU franchise and Zen 6's mobile path rather than rebranding around "AIR". Treat as a rumor until AMD confirms.

**Local inference:** These are mobile APU targets with on-package NPUs and Radeon iGPUs; no VRAM or NPU TOPS figures were in the leak, so no hardware-fit claim can be made yet. Current comparison point in the same VideoCardz table: Ryzen AI 9 HX 475, 12C/24T, Radeon 890M 16CU, 60 TOPS NPU.

**Source:** VideoCardz, "AMD Ryzen AI 9 575 and Ryzen AI 7 555 Zen 6 'Medusa Point' processors appear in new leak" (2026-11-30 13:38 GMT) — https://videocardz.com/newz/amd-ryzen-ai-9-575-and-ryzen-ai-7-555-zen-6-medusa-point-processors-appear-in-new-leak

---

## Model releases

**No verified new base-weight release in this window.** The models that dominated open-weight feeds today all have original disclosure dates outside it: GLM-5.4 (Z.ai, Nov 23, looped transformer, weights held back), Xing4.1-Preview (China Mobile, Nov 22 — already in this job's ledger, and today's Register piece is re-coverage), and the "best open-weight model built entirely with Chinese tech" framing in The Register (2026-11-30 00:09 UTC) restates that Nov 22 Xing4.1 event. Xing4.1 is 285B total/17B active, 1M context, trained on 8,192 Ascend 910C chips with MindSpore; it is not re-listed here. Samsung's 500+-layer 1.5Tb NAND story (Tom's Hardware, 2026-11-30 12:30 UTC) traces to a Seoul Economic Daily disclosure on Nov 26.

---

## Community spins and quantizations

### mradermacher's overnight GGUF ladder: 53 uploads, looped and linear-attention architectures to the fore
**Event date:** 2026-11-29 23:55 EST → 2026-11-30 08:55 EST (HF `createdAt` 05:55–13:55 UTC; 53 repos).

Hugging Face's creation feed shows 53 in-window GGUF repos from mradermacher, with no in-window uploads from bartowski (newest 2026-11-29 05:47 EST) or Unsloth (newest Nov 24). The most consequential: **OFL-26B-Uncensored** (OpenferenceLabs; `inkling2_loop` / looped-transformer MoE, NVFP4+MXFP8 tags, Apache-2.0 — GGUF 06:13 EST, i1 08:40 EST), **Kimi-Linear-48B-A3B-Think** (08:15 EST), **PrismAgent-27B** and **PrismAgent-8B** (RLVR/GRPO tool-calling agents on qwen3_5/qwen3 bases, JSON-schema + text-to-SQL — 08:55/01:55 EST and 11:18/06:55 EST), and **Qwen3.8-27B-Uncensored-Heretic-Native-MTP-Preserved-v2** (02:34 EST), which keeps the MTP draft head intact. Also in-window: Gemma-4-26B-A4B Arabic-Max-It, the Velary 2.0-alpha 2.6B dense and 8B-A3B MoE Russian/bilingual pair, Inkling-2-Mini ARA-heresy, and gemma-4-31B heretic v1/v2 static and imatrix tiers.

**Why it matters:** The looped-transformer and linear-attention quant tiers are arriving almost as fast as the architectures themselves, and preserving MTP heads in a heretic spin means speculative decoding still works on a community model — a real throughput win for single-card setups.

**Local inference:** All are GGUF for llama.cpp-class runtimes. The `inkling2_loop` tiers require a recent llama.cpp build with Inkling-2 arch support (landed late November); 27B Gemma-4 MoE tiers fit 24–32GB-class cards at low bit rates, while the 48B and 31B full models need larger VRAM or CPU/offload configurations. Exact file sizes were not checked per tier.

**Source:** Hugging Face models API, author=mradermacher sorted by creation date (fetched 2026-11-30 09:3x EST; `createdAt` values 2026-11-29T23:55:55Z–2026-11-30T13:55:55Z) — https://huggingface.co/api/models?author=mradermacher&sort=createdAt&direction=-1&limit=60
**Source:** model cards — https://huggingface.co/mradermacher/OFL-26B-Uncensored-i1-GGUF , https://huggingface.co/mradermacher/Kimi-Linear-48B-A3B-Think-GGUF , https://huggingface.co/mradermacher/Qwen3.8-27B-Uncensored-Heretic-Native-MTP-Preserved-v2-GGUF

### Weights-as-code: Gemini 4 wrote the compiler for 97% of a small LM's initial weights
**Event date:** HN front page 2026-11-30 08:00 EST (13:00 UTC); project page undated.

A project that hit the HN front page demonstrates a 103M-parameter language model whose initial weights are mostly frozen tables generated by a program that Gemini 4 Neon wrote from corpus statistics (~31.8B FineWeb-Edu tokens), with gradient descent training only the rest. The authors report lower perplexity than a same-size, same-token baseline, improving tables with more entries, and an external record-based edit layer that applied 10,000 WikiBigEdit facts without the catastrophic forgetting seen in weight editing — about 12 ms per fact on one T4. Treat the numbers as author-reported; the work is a research prototype, not a drop-in model release.

**Why it matters:** It is the sharpest example yet of the "code-as-weights" / external-memory branch of the weight-space-programming trend already showing up in local-model experiments: keep knowledge in editable frozen structures, train a small backbone, and get cheap fact injection without retraining.

**Local inference:** 103M trained parameters plus frozen tables; edit timing measured on a single T4 GPU. Small enough for consumer GPUs or CPU inference, but no GGUF or runtime artifact was published.

**Source:** Hacker News, "I built an LLM where Gemini 4 wrote the initial weights as code (97% of bytes)" (posted 2026-11-30T13:00:19Z, 96 points) — https://news.ycombinator.com/item?id=50699217
**Source:** project page — https://weights-as-code.pages.dev/

---

## Inference software and benchmarks

### llama.cpp overnight: CUDA sparse attention, Vulkan FA tiling, SYCL FP8 conversion
**Event date:** 2026-11-29 18:02 EST → 2026-11-30 09:36 EST (16 in-window commits).

The default branch took 16 commits in the window. Highlights: ggml-cuda GCN HIP sparse factored attention (#30370), Vulkan folding verify tokens and GQA heads into one flash-attention row tile (#30190), SYCL converting f32 to f8_e4m3 without `frexpf` in device code (#33035), a Metal one-thread-per-row soft_max for short rows (#33189), Sentence Transformers dense-output-projection support in the bert backend (#33280), shared KV arg parsing between `llama-server` and `llama-bench` (#32831), and Anthropic `/v1/messages` responses including timings (#30244). Housekeeping: Jinja negative-index and replace-filter fixes, stb-image 2.34, a Qwen3-ASR transcription-context placement fix.

**Why it matters:** Several of these are concrete hardware-fit changes — sparse attention and Vulkan FA tiling reduce work on the same card, and the SYCL change widens FP8 path support for Intel GPUs.

**Local inference:** Backend-level, no model-size gating; benefits CUDA/HIP, Vulkan (incl. RDNA), SYCL/Intel Arc and Metal Apple Silicon builds depending on backend. No new benchmark numbers were published with the commits.

**Source:** ggml-org/llama.cpp commit history (window-filtered via GitHub API; commits 5757767 through 0f72a86) — https://github.com/ggml-org/llama.cpp/commits/master

### vLLM: Inkling 2 FP8 KV on Ampere/Ada, Arc Pro B70 config, KV-offload stall fix
**Event date:** 2026-11-29 21:49 EST → 2026-11-30 09:54 EST (~40 in-window commits).

Notable merges: Inkling 2 FP8 (E4M3) KV cache on SM80/86/89 Ampere and Ada (#70581); validated Qwen3.5 GPTQ-Int4 serving configs for Intel Arc Pro B70 (#70598); removal of O(n) heap-compaction stalls in the CPU LRU KV offload policy (#69540); pre-processed INC FP8 and compressed W8A8 INT8 support (#70179, #70161); 64-bit row offsets in the block-FP8 Triton GEMM (#66200); MoRI-IO data transport for the EC CPU connector on ROCm (#63674); FlashInfer bumped to 0.7.6 (#70075); and a shared-memory race fix in Kimi K3's native AttnRes kernel (#70553). A recipe commit adds Iris Cyber Probe and Content Guard to the Beam 1.0 path (#70814).

**Why it matters:** FP8 KV on Ampere/Ada extends the useful context length of older cards, and the LRU stall fix matters for anyone offloading KV to host RAM — precisely the homelab configuration that makes 100B-class models fit.

**Local inference:** SM80/86/89 (A100, 30/40-series), Intel Arc Pro B70, ROCm EC-CPU offload and XPU paths are named. No new tok/s figure in-window; these are capability and correctness changes.

**Source:** vllm-project/vllm commit history (window-filtered via GitHub API) — https://github.com/vllm-project/vllm/commits/main

### SGLang: MiniCPM5 and ERNIE 5.5 day-0 support, Inkling-2 on MI35x, SM120 attention tiles
**Event date:** 2026-11-29 18:25 EST → 2026-11-30 09:47 EST (~70 in-window commits).

The largest wave of the window. Model/architecture: MiniCPM5-15B-A2.5B support (#52071), ERNIE 5.5 serving with Python chat template, FP4 MegaMoE and DSpark FP8 draft (#51236), Inkling-2-Mini and Inkling-2-Small on AMD MI35x (#52751, #50187), GLM-5.3 Flash RoPE0 C8 KV cache on NPU (#52774), and validated Xeon recipes for 23 autoregressive models (#50798). Performance: wider SM120 query tiles for long packed self-attention (#53621), FA4 skipping the hd256 KV copy on SM90 (#52080), an L2 dequant cache for INT4 GEMM/MoE on Intel CPU kernels (#53508), and DSA dense prefill on SM120 (#51473). Diffusion-side: breakable CUDA graphs for Hy-Nomas video replay, Qwen-Image 2.1 reference-VAE reuse, and GroupNorm+SiLU fusion in the SM120 FLUX.2 reference encoder.

**Why it matters:** The AMD and Intel paths got the most attention — MI35x Inkling-2 support and Xeon/ARL kernels mean the "runs on consumer-class hardware" story is expanding beyond NVIDIA.

**Local inference:** SM120 (Blackwell consumer), SM90 (Hopper), AMD MI35x, Intel Xeon/XPU and Ascend NPU are named; consumer 16GB fits are not claimed in these commits.

**Source:** sgl-project/sglang commit history (window-filtered via GitHub API) — https://github.com/sgl-project/sglang/commits/main

### TensorRT-LLM: Rubin MXFP8 decode, GLM-5.2 GEMM fixes, KVCacheManagerV2 quota
**Event date:** 2026-11-29 18:04 EST → 2026-11-30 09:09 EST (~30 in-window commits).

In-window changes include MXFP8 fused FC12 decode optimizations on Rubin (#21706), fixes to the GLM-5.2 TEP4 MXF8 projection GEMM's TMEM release ordering and cluster mailbox waits (#21846, #22713), a fix keeping the largest fitting GPU quota when KVCacheManagerV2 works around external cache bytes (#22952), DFlash2 sampled-verification hook updates (#23041), multimodal encoder data parallelism (#17330), and Modeling V2 documented as the recommended way to write models (#23047). Also: MiniMax-M3 fmha_sm100 kernel prewarming and B300 Helix context-test coverage restoration.

**Why it matters:** Rubin-side decode tuning and correctly synchronized GLM-5.2 kernels are prerequisites for those models to hit their published numbers on B300/Rubin systems; the KV quota fix affects anyone packing multiple models onto one GPU.

**Local inference:** Datacenter-first — Rubin/SM107, B300, GB300 and Helix paths dominate. No consumer GPU configuration was added in-window.

**Source:** NVIDIA/TensorRT-LLM commit history (window-filtered via GitHub API) — https://github.com/NVIDIA/TensorRT-LLM/commits/main

---

## Also noted

- Digital-to-analog of local agent stacks: "Self-hosted software development factory" (HN 18:36 EST, 247 points) details a refurbished Dell OptiPro Micro with i5-13500T and 32GB RAM running Proxmox, VLAN-isolated per-project VMs and agent harnesses over VPN. It uses cloud harnesses, not local weights — https://kudmitry.com/articles/self-hosted-software-development-factory/
- "Looped Models are Fast Multi-Token Predictors" (arXiv 2611.33896, HN 20:08 EST, 115 points) proposes Floodgates, a self-speculative method reaching up to 7.5× lossless acceleration by drafting multiple future tokens from shallow loops. Submitted Nov 25, so it is out-of-window; listed here only as context for the looped-model wave. https://arxiv.org/abs/2611.33896

---

## Coverage notes

- **Verified report units: 9** (2 AI-hardware leads, 1 "no new base weights" determination, 2 community/model items, 4 inference-stack roundups). Counting unit = underlying event, not commit or repo; the mradermacher ladder is one unit covering 53 repos. Zero just-missed footnotes added this run.
- **Dedupe:** at least 8 candidates suppressed as already-reported or out-of-window — GLM-5.4 (Nov 23), Xing4.1-Preview (already reported 2026-11-22), the Register's Xing4.1 re-coverage, Samsung 500-layer NAND (Nov 26), NVIDIA's Q4 gaming-GPU supply cut (Nov 25), Microsoft's idle-GPU AI-training patent (Nov 9, previously suppressed), the looped-models paper (Nov 25), and the SSK/NAND price items previously footnoted.
- **Dead lanes:** r/LocalLLaMA via the reddit-reading skill returned `.rss` HTTP 404 and `search.rss` HTTP 404 under rate-limit (both lanes dead, as in recent runs) — logged as unavailable, not as a negative finding. HF trending/theopenweights pages were undated or generic; the HF creation API and per-author API supplied the quant data. web_search returned several no-result failures; VideoCardz site search and outlet rivers were used instead.
- **Index check:** VideoCardz, ServeTheHome, Tom's Hardware feed, The Register atom and Techmeme river were all harvested; ServeTheHome and Techmeme had no new in-window AI-silicon disclosure. A weekend/Cyber-Monday news cycle kept base-model and silicon announcements thin.
