# AI Hardware & Local Models Brief — Catch-up Retry

**Window:** 2026-12-23 17:45 EST → 2026-12-24 10:06 EST (previous fire → now; retry of the missed 2026-12-24 07:45 edition).

**TL;DR**
- Loyal Puli 1.5 is a 27.85B-parameter ternary model in a 6.9 GB download, with 131K context and tool calling; the packed runner is CUDA-only for now.
- KVBits v0.1.0 compresses KV caches 64–72× and ships pretrained codecs, with author-reported 99.32% of BF16 LongBench quality and 64 concurrent 32K contexts on one 24 GB L4.
- Inference stacks landed ROCm AITER attention for Muse Glimmer 1.5, Intel Xe2 int8 Vulkan matmul, DFlash target-device gathering, and BF16 fused-MoE configs for four RTX 4090s.
- HY4.1 Flash received new GGUF/EXL3 quant tiers and vLLM support; its base weights predate this window.
- Ollama v0.40.26-rc1 adds a native agent runtime and rewrites Muse Glimmer tool calling.

## AI hardware and silicon

No new hardware/silicon event met both the event-date and ledger gates. MINIX EU738-AI Ultra, NVDRIVER, and other hardware stories were pre-window disclosures or re-coverage; they are not counted as new items.

## Model releases

**Loyal Puli 1.5: 27.85B-parameter ternary model in a 6.9 GB download** — 2026-12-24 07:33:28 EST (HF createdAt 12:33:28Z)
Loyal Puli 1.5 is a ternary build of Meta's Muse Glimmer 1.5 30B, with 131K context, reasoning and tool calls. The card reports 91.0 on Underdog Tool Bench versus 92.0 for the full model, 82.4 on τ²-bench versus 91.0, and about 90% of the 16-bit scores on average across seven tests.
**Why it matters:** Ternary weights cut the download to 6.9 GB while preserving most tool-use capability, making a 30B-class assistant more practical on a single workstation GPU.
**Local inference:** The packed format is 6.9 GB; the documented runner is one CUDA GPU, with a 7.4 GB peak on H200. There is no Mac or GGUF version yet; vLLM requires unpacking to 16-bit and about 56 GB free disk.
Source: Loyal AI, “Loyal Puli 1.5,” 2026-12-24, https://loyal.ai/puli1.5
Source: Hugging Face model card/API, createdAt 2026-12-24T12:33:28Z, https://huggingface.co/LoyalAI/Loyal-Puli-1.5-30B
Source: Hacker News, 2026-12-24T13:33:24Z, https://news.ycombinator.com/item?id=51037432

## Community spins and quantizations

**HY4.1 Flash gets new GGUF and EXL3 quant tiers** — 2026-12-24 01:17–08:17 EST
AngelSlim published five GGUF builds of the Dec22 HY4.1 Flash base, from 125.73 GiB (IQ2_AH) to 156.79 GiB (Q4_K_M), including SPARK-4Bit variants for RTX Spark. Xylolabs followed with a 114.7 GB EXL3 4.0bpw build (84 GB GPU memory, 86 GB with 131K context; the 33 GB n-gram table stays on disk), and Honkware published an 88.1 GB 3.0bpw build with 56.4 GiB VRAM.
**Why it matters:** These tiers move a 220B-parameter MoE into Spark, Apple Silicon, and NVIDIA GPU workflows without changing the base weights.
**Local inference:** RTX Spark 128GB / M5 Max 128GB for GGUF; NVIDIA GPU + ExLlamaV3 for EXL3. The base weights predate the window; these are new quant tiers, not a new base release.
Source: AngelSlim Hugging Face card, createdAt 2026-12-24T06:17:01Z, https://huggingface.co/AngelSlim/Hy4.1-flash-GGUF
Source: Xylolabs Hugging Face card, createdAt 2026-12-24T11:50:49Z, https://huggingface.co/Xylolabs/Hy4.1-flash-EXL3-4.0bpw
Source: Honkware Hugging Face card, createdAt 2026-12-24T13:17:53Z, https://huggingface.co/Honkware/Hy4.1-flash-exl3-3.0bpw
Source: Base model API, createdAt 2026-12-22T12:27:47Z (pre-window), https://huggingface.co/api/models/tencent/Hy4.1-flash

## Inference software and benchmarks

**KVBits v0.1.0: 72× smaller KV caches with pretrained codecs** — repo created 2026-12-24 01:44:56 EST; release 05:02:23 EST
KVBits compresses each token's K/V to a shared 2 KB int4 code (64–72×), with a fused Triton kernel that attends directly in code space. On one 24 GB L4, Qwen3-4B retains 99.32% of BF16 LongBench average and 100% on 32k RULER needle tasks; the release supports 64 concurrent 32k contexts, and Llama-3.1-8B retains 98.83% LongBench.
**Why it matters:** Long-context KV memory drops enough to change batching and context-length tradeoffs on a single consumer/datacenter GPU.
**Local inference:** 24 GB NVIDIA L4 class; codecs are 453.8 MB (Qwen3-4B) and 403.4 MB (Llama-3.1-8B). Author-reported, not independently reproduced.
Source: GitHub release, published 2026-12-24T10:02:23Z, https://github.com/hashgrid-labs/kvbits/releases/tag/v0.1.0
Source: Project README, https://github.com/hashgrid-labs/kvbits
Source: Hacker News, 2026-12-24T14:41:22Z, https://news.ycombinator.com/item?id=51038246

**Update on previously reported: ROCm AITER attention for Muse Glimmer 1.5** — merged 2026-12-23 23:22:42 EST (#77283)
This is an update on the 2026-12-18 `muse-glimmer-1.5-30b` ledger entry. The recipe enables `ROCM_AITER_FA` on AMD GPUs and marks MI355X verified. Author benchmarks on one MI355X show short-prompt decode 90→98 tok/s without DFlash2 and 251→291 with it; at 8K with 16 requests, 429→859 without and 386→1,117 with DFlash2.
**Why it matters:** AMD inference gets a model-specific attention path with measured gains rather than a generic ROCm fallback.
**Local inference:** One AMD Instinct MI355X, BF16; MI350X was not tested. Author-reported.
Source: vLLM PR #77283, merged 2026-12-24T04:22:42Z, https://github.com/vllm-project/vllm/pull/77283

**llama.cpp adds Intel Xe2 int8 cooperative-matrix matmul** — merged 2026-12-24 04:46:49 EST (#35560)
The PR extends the RDNA3/4 int8 cm1 matmul shader to Intel Xe2. On Arc Pro B70, author benchmarks show Qwen4-35B-A3B Q4_K_M prefill 2,062→2,609 t/s (+27%) at 512-token settings and 2,496→2,760 (+11%) at 2048; other models gain 1–27%.
**Why it matters:** Intel Xe2 gets a native int8 Vulkan path, improving the hardware fit for quantized local models.
**Local inference:** Intel Arc Pro B70 / Xe2 Vulkan; author-reported on Mesa 27.0.0-devel.
Source: llama.cpp PR #35560, merged 2026-12-24T09:46:49Z, https://github.com/ggml-org/llama.cpp/pull/35560

**llama.cpp gathers DFlash target features on the target device** — merged 2026-12-23 19:53:12 EST (#35642)
This fixes host-copy fallback when a DFlash draft runs on another GPU than a non-split target. The PR reports prefill 1,412→1,605 t/s on an RTX 3090 Ti target + RTX 3080 Ti draft, and 3,874→4,598 t/s on a second CUDA device with Muse Glimmer 1.5 Q8_0 + DFlash2; RPC decode no longer collapses when GET_ROWS is pinned.
**Why it matters:** Multi-GPU speculative decoding avoids a host-copy bottleneck and preserves decode behavior over RPC.
**Local inference:** Multi-GPU CUDA and RPC setups; tensor-split targets retain host copies.
Source: llama.cpp PR #35642, merged 2026-12-24T00:53:12Z, https://github.com/ggml-org/llama.cpp/pull/35642

**vLLM adds BF16 fused-MoE configs for four RTX 4090s** — merged 2026-12-24 01:59:46 EST (#77343)
New TP=4 configs cover Qwen3-30B-A3B, Gemma 4 26B-A4B and Qwen3.5-35B-A3B, which previously fell back to default MoE tiles on four 24 GB RTX 4090s. Synthetic-kernel geomean gains are 1.07–1.09× (up to 1.31×); end-to-end Qwen3-30B serving at concurrency 1 shows about 2% lower TPOT, while GSM8K is effectively unchanged (0.891→0.892 mean).
**Why it matters:** BF16 MoE models get tuned configs on a common four-card consumer setup instead of default tiles.
**Local inference:** Four 24 GB RTX 4090s, TP=4, PCIe Gen4 x16 without NVLink; higher-concurrency gains are not claimed. Author-reported with limitations.
Source: vLLM PR #77343, merged 2026-12-24T06:59:46Z, https://github.com/vllm-project/vllm/pull/77343

## Also noted

**Weightless publishes measured v0.5 SFT results** — 2026-12-23 21:45 EST (results generated; commit 22:16:22 EST)
The new benchmark data shows a 379.4 MiB Q4_K_M artifact with 22/24 verifier passes and 2.24 s p95, versus 20/24 and 16.56 s for Qwen2.5 7B in the same task suite. This is a narrow CLI/JSON/regex/SQL task model, not a general-purpose assistant.
**Local inference:** CPU-only local rig; approximately 47 MiB peak RSS in the candidate row.
Source: benchmarks JSON, generated 2026-12-24T02:45:00Z, https://raw.githubusercontent.com/MT25MB/Weightless/main/docs/data/benchmarks.json
Source: commit 97dcde5, 2026-12-24T03:16:22Z, https://github.com/MT25MB/Weightless/commit/97dcde5aea6e43788736581529d0da4439fd4478

**Ollama v0.40.26-rc1 adds native agent runtime and Muse Glimmer tool-calling rewrite** — published 2026-12-23 23:43:37 EST
The prerelease includes #20443 native agent runtime, #20855/#20728 Muse Glimmer tool-calling changes, blank tool-argument handling, and NemoChonk follow-ups. It is a prerelease, not a stable release.
**Local inference:** Ollama on macOS/Linux/Windows, including MLX runner; no hardware-specific benchmark claimed.
Source: GitHub release, published 2026-12-24T04:43:37Z, https://github.com/ollama/ollama/releases/tag/v0.40.26-rc1

**vLLM adds HY4.1 Flash model support** — merged 2026-12-24 01:11:59 EST (#77374)
The PR adds support for Tencent's HY4.1 Flash, whose base weights were created on Dec22 and therefore predate this window. This is new serving support, not a new base-model release.
**Local inference:** Official vLLM HY4.1 Flash image/recipes; hardware fit depends on the selected quant and GPU setup.
Source: vLLM PR #77374, merged 2026-12-24T06:11:59Z, https://github.com/vllm-project/vllm/pull/77374

## Coverage notes

- **Verified:** 10 report units (7 full items + 3 also-noted), each with an in-window event, merge, or upload timestamp. No “Just missed” footnotes.
- **Ledger dedupe:** 5 explicit matches suppressed: NVIDIA Dory2.0 4B GGUF, Panmnesia CXL Fusion Switch, Biwin M350A, AI-server 2027 forecast, and Olivares AI. Another 18 candidate groups were excluded as pre-window re-coverage or out-of-scope (including Casio USTM-1, Epoch laptop-gap analysis, the 6GB-GPU Substack, MatMul-free LM coverage, GIGABYTE Ryzen AI teaser, MINIX EU738, NVDRIVER, the “Three Great Local LLMs” recap, original Puli/MLX/GGUF uploads, MINISFORUM Ryzen AI Max+ 392, Samsung/SK hynix DRAM coverage, M5 MacBook Air discount coverage, InfiniteGPU, OffRAM, Meshmog, Wolfram Local MCP, CatBox, and Jade). Other in-window HF churn, including Humanlike Writer i1, was not promoted under the importance gate.
- **Dead ends/limits:** Reddit anonymous feed returned HTTP 404 on doctor and sub listing; browser_exec is blocked in cron. MINIX's own site timed out twice, so NotebookCheck/VideoCardz were used instead. Web search had intermittent DDGS timeouts with paid fallback. HF global lastModified sweep was partial (50 records); targeted official-org and model-card checks were used for leads. No new hardware/silicon item passed the window gate.
