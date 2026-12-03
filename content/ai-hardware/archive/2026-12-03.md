# AI Hardware & Local Models Brief — Qwen4 lands in transformers, Majestic books $600M, and a 2T-class memory-first server challenges GB300

**Window: 2026-12-02 17:45 EST → 2026-12-03 08:50 EST** (07:45 slot running late; all times ET unless noted). New items only; deduped against the already-reported ledger.

- **Hardware lead:** Majestic Labs booked **over $600M in orders** for Prometheus, its memory-first server (up to **256 TB** memory), claiming **23x** the agents-per-dollar of GB300 NVL72 on 5T-class agentic workloads — a projection, not shipping silicon (Business Wire, 8:00 AM Dec 3).
- **Model-architecture lead:** Hugging Face `transformers` merged native **Qwen4 dense + MoE** support (PR #51678, 08:03 EST) — the clearest signal yet that Qwen4 weights are close, though none shipped in-window.
- **Local-inference economics:** The Register details how Canva cut an open-weight **Qwen3.5-4B** image-review pipeline's LLM cost **~85%** by self-hosting on rented, mostly Lovelace-class GPUs (19:35 EST Dec 2).
- **Benchmark:** An 82-run A100 vLLM study shows **highest draft acceptance was slowest** and EAGLE-3 stops paying at ~112 in flight — plus a 1,289 GB/s INT4 GEMV on RTX PRO 6000 Blackwell.
- **Community:** mradermacher and bartowski shipped a dense in-window GGUF ladder; big overnight merge waves in vLLM (~60), SGLang (~100), llama.cpp (15) and TensorRT-LLM (25).

## AI hardware and silicon

**Majestic Labs books over $600M in Prometheus orders as a 2T-class memory-first server is positioned against GB300**
*Event: 2026-12-03, 8:00 AM EST*
Majestic Labs announced more than **$600 million in customer orders** for Prometheus, its "memory-first" AI server, six months after unveiling it. The company also published an agentic-AI analysis replaying 393 Claude Code sessions from SemiAnalysis's public AgentX benchmark at thousands of concurrent agents, using scaled GPT-OSS-120B stand-ins for 2T- and 5T-parameter models. On its "Effective Agents per $M" five-year-TCO metric, Majestic claims **up to 23x** as many agents as Nvidia's GB300 NVL72 on the 5T model at a 200 tok/s service level, **8.1x** vs Vera Rubin NVL72 at 250 tok/s, and 18x / 8.1x on the 2T model. The server now specs up to **256 TB of high-speed memory** (up from 128 TB at the April unveiling) with custom "Ignite" processing units pairing Arm cores and RISC-V vector/tensor cores in one memory space; the figures are **vendor-model projections, not measured on shipping hardware**, and lead-customer delivery is 2027.
- **Why it matters:** It puts memory capacity — not FLOPs — at the center of the agentic serving conversation, and it is the largest order-book commitment yet for a non-GPU accelerator architecture. Treat the 23x claim as a design target until silicon ships.
- **Local inference:** Server-class, rack-replacing inference appliance, not a desktop part; relevant as a data-center counterpoint to GPU-bound serving. PyTorch, vLLM and Triton compatibility is claimed, so existing model code is intended to carry over.
- **Source:** "Majestic Labs Lands Over $600 Million in Customer Orders as Prometheus Outperforms Leading Servers for Agentic AI Workloads," Business Wire, 2026-12-03 08:00 EST — https://www.businesswire.com/news/home/20261203125247/en/Majestic-Labs-Lands-Over-$600-Million-in-Customer-Orders-as-Prometheus-Outperforms-Leading-Servers-for-Agentic-AI-Workloads ; "Majestic Labs Books Orders for Memory-First Prometheus AI Server," Unite.AI, 2026-12-03 — https://www.unite.ai/majestic-labs-books-orders-for-memory-first-prometheus-ai-server/ ; Bloomberg via Techmeme, 2026-12-03 08:25 EST.

**Canva self-hosts Qwen3.5-4B and cuts image-review LLM cost ~85% on rented GPUs**
*Event: 2026-12-03, 00:35 UTC (19:35 EST Dec 2)*
The Register's exclusive reports that Canva reviews hundreds of thousands of library images a day against 30+ content and quality criteria, and moved that pipeline onto a custom model based on Alibaba's open-weight **Qwen3.5-4B**, running on its own/rented GPUs. Senior ML engineer Sachin Abeywardana says self-hosting cut LLM costs by about **85%** (his LinkedIn cites **~$500k** saved, implying roughly $600k → $90k). The Register adds that a big factor was **renting GPUs by the hour instead of paying per token**, and that Canva deliberately used **2023-era Lovelace-generation Nvidia hardware** for some jobs rather than pricier Blackwell; median production latency fell from **3.5 s to 240 ms**. The underlying cost-savings post went up Monday; the in-window reporting contributes the hardware and latency specifics.
- **Why it matters:** A concrete, production-scale proof that a small open-weight model on last-gen or rented GPUs can replace a per-token frontier API for a well-bounded classification task — the exact self-hosting case local-model advocates make.
- **Local inference:** Qwen3.5-4B fits comfortably on a **single 8–16 GB consumer GPU** at 4-bit; Canva's choice of Lovelace-class rentals shows new silicon is not required for latency-sensitive classification.
- **Source:** "Canva shrinks some AI costs by 85 percent by renting GPUs by the hour instead of paying for tokens," The Register, 2026-12-03 00:35 UTC — https://www.theregister.com/ai-and-ml/2026/12/03/canva-shrinks-some-ai-costs-by-85-percent-by-renting-gpus-by-the-hour-instead-of-paying-for-tokens/5314144 ; corroborated by CryptoBriefing, Mezha and news.lavx.hu (all 2026-12-03).

## Model releases

**Qwen4 dense + MoE support merged into Hugging Face `transformers` — weights still unreleased**
*Event: 2026-12-03, 08:03 EST (merge commit e5f7ee3)*
PR #51678 ("Add Qwen4," by vasqu et al.) landed in `transformers` main, adding a **Qwen4 dense and Qwen4 MoE** modeling implementation with new `en/model_doc/qwen4` and `qwen4_moe` docs; the branch carried 18 commits going back to Nov 24 and passed 116 checks. The architecture tags seen in the wild — speculative attention/MLA, PLE, MTP and `qwen4_exp` — line up with the architecture Qwen3.8-Flash-Next already uses, so this is the framework-side readiness step for a Qwen4 weight drop. **No official Qwen4 base weights were released in this window**; the only Qwen4-named HF artifacts remain community renames/spins (e.g. `gxunda/Qwen4-35B-A3B-Upcycle`, Dec 1) and the earlier closed `qwen4-max-preview`.
- **Why it matters:** First-party transformers support is the usual leading indicator that open weights are imminent, and it unlocks straightforward fine-tuning/inference paths the moment they appear. Do not report Qwen4 as "released" on this basis alone.
- **Local inference:** Architecture support is hardware-agnostic; expect the same tiering as Qwen3.8-Flash-Next spins — small/NVFP4 quints aimed at 16–32 GB cards, larger MoE quant tiers at 128 GB+ unified memory.
- **Source:** "Add qwen4 by vasqu · Pull Request #51678," Hugging Face `transformers`, merged 2026-12-03 13:03Z (08:03 EST) — https://github.com/huggingface/transformers/pull/51678 ; Hugging Face model search for "Qwen4" (no official weights in-window) — https://huggingface.co/api/models?search=Qwen4&sort=createdAt&direction=-1&limit=30 .

## Community spins and quantizations

**mradermacher's in-window GGUF ladder — NVFP4 embeddings, abliterated 120B, streaming VLMs**
*Event: 2026-12-03, 03:49–08:41 EST*
Between 08:49Z and 13:41Z the in-window window filled with mradermacher GGUF uploads: `Nemotron-3.5-Embed-8B-NVFP4-GGUF` and its `i1` imatrix tier, `GPT-OSS-120B-abliterated-v2-bf16` (+ `i1`), `Laguna-S-2.1-Uncensored-Heretic-i1`, `StreamAPD-9B` (streaming video VLM), `Swift-Inkling-2-Mini`, `GAR-Lite-9B`, `Concise-9B-i1`, `judge-GGUF` (Gemma-4 prompt-injection guardrail), plus small Swedish/legal-agent/TTS tiers (`awkweave-7b`, `sedweave-7b`, `Domyn-Edge-4B-Turkish-Legal`, `qwen3-tts-0.6b-mouth-v6`, `vox-mens-qwen3.5-0.8b`). The NVFP4-embedding and abliterated-120B ladders are the ones with the clearest hardware-sizing implications.
- **Why it matters:** The big-quantizer pipeline is active again after a quiet overnight; multimodal embedding and guardrail decision models are the fastest-growing quant categories.
- **Local inference:** `Nemotron-3.5-Embed-8B-NVFP4` targets ~8 GB-class cards; `GPT-OSS-120B` abliterated tiers need 64–128 GB (multi-GPU or unified-memory machines); the sub-1B TTS/agent tiers are CPU/edge-class.
- **Source:** Hugging Face models API (author mradermacher, createdAt 2026-12-03T08:49:43Z–13:41:15Z) — https://huggingface.co/api/models?author=mradermacher&sort=createdAt&direction=-1&limit=60 ; e.g. https://huggingface.co/mradermacher/Nemotron-3.5-Embed-8B-NVFP4-i1-GGUF .

**bartowski GGUFs: MolmoWeb2 web-agent VLMs, a 27B code-image generator, and Vex cyber-agent**
*Event: 2026-12-02, 20:55–23:10 EST / 2026-12-03 06:15 EST*
bartowski published imatrix ladders for AllenAI's **MolmoWeb2 27B/9B/4B** web-agent/computer-use VLMs (the 27B ladder already at **9,673 downloads**), `j4n4/Vex-35B-A3B-CyberAgent` (Qwen3.5-MoE, tool-calling, abliterated), `CodeImageGen/Pictor-27B` (code-as-image text-to-image), and a second imatrix ladder of `RecursiveSI/flint-v1.1` (the first-party GGUF of which was reported earlier) — an update on that already-reported quant.
- **Why it matters:** Web/computer-use VLMs are moving into GGUF quickly; the 4B tier gives a genuine single-GPU browser agent option.
- **Local inference:** MolmoWeb2 4B/9B ladder fits 8–16 GB / 16–24 GB cards; 27B and Vex-35B-A3B land in 24 GB+ territory at Q4_K_M.
- **Source:** Hugging Face models API (author bartowski, createdAt 2026-12-03T01:55:56Z–11:15:25Z) — https://huggingface.co/api/models?author=bartowski&sort=createdAt&direction=-1&limit=50 .

**A 0.5B LLM that acts as a Photoshop on Mac at ~150 tok/s**
*Event: 2026-12-03, 05:26 EST (HN Show)*
`Ziang-Chen/ultimate-svg-metal` uses a 0.5B model to generate and edit SVG graphics natively on Apple Silicon at ~150 tokens/s, shown as a Show HN. It is a small, local-only creative tool — a clean example of sub-1B models doing useful on-device work without a cloud call.
- **Why it matters:** Demonstrates the low end of the local-model curve where Apple's unified memory and Metal path make interaction feel real-time.
- **Local inference:** ~1 GB model; runs on any Apple Silicon Mac, no discrete GPU needed.
- **Source:** Show HN, 2026-12-03 10:26Z — https://github.com/Ziang-Chen/ultimate-svg-metal .

## Inference software and benchmarks

**82 A100 vLLM runs: highest draft acceptance was the slowest; EAGLE-3 stops paying at ~112 in flight**
*Event: 2026-12-03 (published; surfaced on HN 07:50 EST)*
Zuhal Karadavut's HF blog reports 82 closed-loop vLLM 0.33.0 benchmarks on an A100-SXM4-40GB serving Qwen3-8B BF16/FP8 over 1,034 Spider SQL prompts and 80 MT-Bench turns at 1/8/32/128 concurrency. The standalone Qwen3-0.6B drafter had the **highest** acceptance length (3.22 tok/step) yet **slowed every run** (0.39–0.94x; 76→47 tok/s at c1). One-layer EAGLE-3 k=3 hit **2.03x** at c1 (154 vs 76 tok/s), 1.86x at c8, but fell below 1.0x at **~112 in flight**; k=1 still won at c128 (5,011 vs 4,722 tok/s). FP8+EAGLE-3 reached **221 tok/s / 4 ms TPOT** at c1 and shifted the crossover down to ~50. `VLLM_BATCH_INVARIANT=1` removed 100% of speculative token splits (1,034/1,034 greedy parity at c8). A companion hand-written INT4 GEMV kernel hit **1,289 GB/s on RTX PRO 6000 Blackwell** and 182–199 GB/s (2.8–3.0x cuBLAS) on a T4, staying ahead until batch ~8.
- **Why it matters:** Actionable serving guidance from hardware-measured data: match draft length to concurrency, don't optimize acceptance length in isolation, and use batch-invariant kernels for CI parity.
- **Local inference:** A100-40GB is the reference; the FP8/INT4 numbers map onto 16 GB–48 GB cards (T4, RTX PRO 6000) where decode is bandwidth-bound.
- **Source:** "Highest Acceptance Rate Is Not Fastest Serving: 82 A100 vLLM Runs and a 1,289 GB/s Blackwell INT4 CUDA Kernel," Hugging Face blog, 2026-12-03 — https://huggingface.co/blog/ZuhalSicim/speculative-decoding-under-load-a100 ; data/repos at https://huggingface.co/datasets/ZuhalSicim/spec-decode-under-load .

**Overnight merge waves: vLLM ~60, SGLang ~100, llama.cpp 15, TensorRT-LLM 25, Ollama 5, ComfyUI 2**
*Event: 2026-12-02, 17:47–21:15 EST / 2026-12-03, 00:00–08:50 EST*
- **vLLM:** exact Triton top-k/top-p kernel (~3x faster, #66792, 04:04 EST), new `--attention-backend CAKE` (FlashInfer Cake FMHA, #71023), low-latency Kimi K3 TP8×DCP8/DCP16 decode paths (18:07 EST), ROCm UMBP KV-offload support for Qwen4Exp/Qwen3.8-Flash-Next, batch-sharded sampling for "Nemotron Shortcut," and ~200 PRs' worth of KV-offload/Rust-frontend/ROCm/XPU hardening.
- **SGLang:** online NVFP4 for dense linears (#34302), AutoRound W8A16 + mixed W4/W8/W16 (#53351), HiCache/KVShard file-storage backend (#52462), DFlash drafters for Nemotron Bolt E4B (#47279), Qwen3.8-Flash-Next FP8 GDN packing on ROCm, plus a large diffusion-perf series (HiDream, Wan, Qwen-Image 2.1, FLUX.2).
- **llama.cpp:** CUDA float4-vectorized Inkling-2 `depth_mix`, a cut in DeepSeek-V4.1 indexer candidate-mask memory, Vulkan SSM_SCAN + coopmat2, a flat-1D CUDA CONCAT kernel, and UI/MCP/gguf-py fixes across 15 builds.
- **TensorRT-LLM:** HALO-R planner with per-layer dynamic EPLB relay copy, FLUX.3 klein/klein-base added to VisualGen, GVR TopK SM103 long-ISL DSMEM path, and a BREAKING VisualGen quantized-attention API change.
- **Ollama / ComfyUI:** Gemma-4 tool-call JSON parse repair and multi-license UX; ComfyUI's "Dynamic VRAM KV caches, part II" chat-with-Qwen path.
- **Why it matters:** Sampler/attention-kernel rewrites and NVFP4/CAKE backend options are the changes that move real tok/s and memory footprint on consumer and workstation GPUs; the TRT-LLM API break needs downstream attention code updated.
- **Local inference:** llama.cpp/vulkan and Ollama changes are the desktop/Apple/AMD path; the vLLM/SGLang/TRT-LLM work targets data-center GPUs but propagates down via llama.cpp and community engines.
- **Source:** vLLM commits API — https://api.github.com/repos/vllm-project/vllm/commits?since=2026-12-02T22:45:00Z&until=2026-12-03T13:50:00Z ; SGLang — https://api.github.com/repos/sgl-project/sglang/commits?since=2026-12-02T22:45:00Z&until=2026-12-03T13:50:00Z ; llama.cpp — https://api.github.com/repos/ggml-org/llama.cpp/commits?since=2026-12-02T22:45:00Z&until=2026-12-03T13:50:00Z ; TensorRT-LLM — https://api.github.com/repos/NVIDIA/TensorRT-LLM/commits?since=2026-12-02T22:45:00Z&until=2026-12-03T13:50:00Z .

## Also noted

- Hugging Face `transformers` added an AMD Radeon AI Pro R9700 (gfx1201) CI lane (#51583, 06:33 EST) — first-party ROCm coverage for the 32 GB RDNA4 workstation card.
- A head-to-head bug-detection benchmark site (CodeReviewBench) surfaced on HN; interesting methodology, not a hardware/local-model event.
- "A100 vLLM speculative decoding: highest acceptance was slowest" and the HF INT4 GEMV write-up above were the only substantive benchmark posts in-window.

## Just missed the window

- **Nuvacore** — a $200M+ Series A at a $2.2B+ valuation for its Arm-based "WarpCore" AI data-center CPU (Techmeme/Axios, 8:20 AM Dec 3) — underlying funding disclosure was Nov 30–Dec 1, pre-window, and is funding news with no local-model tie. Footnoted once, never again.

## Coverage notes

- **Verified: 12 report units** (2 hardware, 1 model-architecture, 3 community/quant, 6 inference-software/benchmark roundups) + 1 just-missed footnote. Every item's source page was fetched; lead stories read in full; commit timestamps checked against the 22:45Z→13:50Z UTC window.
- **Dedupe count: ~15 candidates suppressed as already reported** — Nemotron-4 Super / Jev-like decision model (Tom's GTC re-coverage, Dec 1 ledger), clean-room Rust NVIDIA driver (Tom's, Nov 30 ledger), Zen 6 "Olympic Ridge" OC leak and Papermaster RAM comment (Dec 2 17:45 ledger), HPE CXL DDR4, AWS Claude on-prem, Ayar/MediaTek optical engines, Qwen4-ids/qwen4-max-preview, Flint-v1.1 first-party GGUF, and prior export-control/CEO items.
- **Lane health:** Reddit dead again (anonymous .rss HTTP 404, search 429); HN river thin on hardware and skewed to post-quantum/crypto; web_search flaky (several DDGS "no results" fallbacks); HF createdAt API capped ~40–100 records per query (partial — treat quant ladders as non-exhaustive); Techmeme, The Register atom, Tom's feed, VideoCardz and TechPowerUp archive all fetched successfully.
- **Ledger:** reported.md was present and consulted before triage; this run's items are appended after writing.
