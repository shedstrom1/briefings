# AI Hardware & Local Models Brief — a from-scratch CPU engine doubles llama.cpp, and a 4.76 MB decision model ships

Window: 2026-12-05 07:45 → 12:47 EST (the 07:45 slot fired at 08:48 and already covered up to that point; only items first surfaced after 08:48 are listed below).

**TL;DR**
- **Qe** is a from-scratch, CPU-only inference engine for Qwen3.8-Flash-Next that a community author benchmarked at ~2× llama.cpp decode (15.3–15.6 vs 7.65 tok/s) on an Intel Core Ultra 7 265 with 128 GB DDR5, no GPU involved.
- **Leaf Ant** shipped a 4.76 MB self-hostable CPU "System 1" decision model for typed choices, scores and yes/no probabilities, with a general 4B text reader and Apache-2.0 source.
- The in-window **quant cluster** was small but on-device-focused: Kvark-Sparkle-2.0-35B-A3B, PhoneAgent 0.8B/1.7B, MiniCPM5-15B-A2.5B and Sico-GUI-9B all gained i1/GGUF tiers, plus a fresh Qwen4-35B-A3B-Uncensored-v2 ladder.
- **Inference-stack merges** landed: a 1.5–1.6× SVE Q5_K decode GEMV on Graviton3 (llama.cpp), qwen4exp control vectors, and ROCm int8 `lm_head` quantization for RDNA4 (vLLM).

## Inference software and benchmarks

**Qe — a hand-tuned CPU-only engine that beats llama.cpp 2× on one specific box**
Event date: 2026-12-05 (Show HN surfacing, 09:41 EST; repo created 2026-11-21, last code push 2026-12-02). A community author presented Qe, a 21-C-file C engine for `qwen4exp` checkpoints whose GGUF reader, quantized kernels, router, attention indexer, draft-head loop, vision tower and HTTP server are all written from scratch — no ggml, no CUDA/Metal/Vulkan/ROCm, only pthread/m/dl. Hand-tuned to one machine (Core Ultra 7 265, 8P+12E cores, 128 GB DDR5-5600, AVX2+AVX-VNNI, AVX-512 fused off), it reports 87–93 tok/s prompt ingestion vs llama.cpp's 51.33 (1.7–1.8×) and 15.3–15.6 tok/s greedy decode vs 7.65 (2.0×); images encode in 1.0 s vs 2.1 s. The gains come from cursor-based row dispatch (ends-of-dispatch barrier tail cut from 32.5 ms to 2.1 ms), int8 activation recoding with `vpdpbssd` for both IQ4_NL dense and routed experts, grouped 10-of-512 expert passes (47.4→27.0 ms), and load-time requantized copies (496 dense matrices to 1.9 GiB IQ4_NL). Weights (87.25 GiB) are mlocked resident before the port opens. Author-reported, host-specific; the README explicitly says the numbers are not portable.
**Why it matters:** It is a clean demonstration that a single-model, single-SKU rewrite can roughly double llama.cpp decode on commodity DDR5 — the kind of headroom that decides whether a 128 GB CPU box is a viable no-GPU inference appliance.
**Local inference:** CPU-only, ~95 GiB RAM free, ~87 GiB weight footprint (Qwen3.8-Flash-Next class); no discrete GPU required.
Source: "Qe – Qwen3.8-Flash-Next wrote its own inference engine, 2x llama.cpp" (Show HN, 2026-12-05 09:41 EST) — https://news.ycombinator.com/item?id=50774037 ; full README https://github.com/haschka/qe

**In-window engine merges: SVE Q5_K GEMV, qwen4exp control vectors, RDNA int8 lm_head**
Event date: 2026-12-05 (commits 13:52–17:08Z). llama.cpp landed a 256-bit SVE path for the Q5_Kx8 repacked GEMV (#31736) — ~1.7–1.8× faster single-thread than NEON on Graviton3 and 1.5–1.6× llama-bench tg128 on Llama-3.1-8B Q5_K_S at 4–8 threads, NRMSE ≤ 5.4e-7 — plus native `qwen4exp` control-vector application (#33786), an f8_e4m3 dot-product arch-guard fix (#33810) and ggml-et inline-asm clobber fixes (#33689). vLLM added ROCm per-channel/per-group-32 int8 `lm_head` quantization for RDNA gfx11/gfx12 (#63402) and a SleepMode `cudaHostAlloc` backup fix (#72037). SGLang added a daily fixed-length Qwen3.5 serving benchmark on MI35x (#54380). TensorRT-LLM and Ollama had no default-branch commits in the new slice.
**Why it matters:** These are the small architecture and quantization changes that move the "what runs where" line — cheaper 5-bit decode on ARM servers, controllable Qwen4 weights, and lower-VRAM AMD consumer cards.
**Local inference:** Graviton3/ARM SVE (Q5_K ≤ 8 GB 8B class); RDNA4 (R9700-class) int8 lm_head; Qwen4-35B-A3B on 24 GB-class cards.
Source: ggml-org/llama.cpp commit feed (https://github.com/ggml-org/llama.cpp/commits/main, 2026-12-05 13:48–17:08Z); vllm-project/vllm commit feed (https://github.com/vllm-project/vllm/commits/main, 15:25–15:57Z); sgl-project/sglang (13:52Z).

## Model releases

**Leaf Ant — 4.76 MB CPU decision model with a 4B general reader**
Event date: 2026-12-05 (Show HN, 09:09 EST). Leaf Ant is a self-hostable "System 1" decision engine that turns text or JSON into typed choices, scores and yes/no probabilities with confidence floors. The released workflow checkpoint is a 4.76 MB fitted CPU model (text features + ridge, structured features + extra-trees) for registered questions in support, invoice, agent-trace and security-alert workflows; a separate general text reader downloads a pinned upstream 4B backbone, with long-context tests at 64K tokens and a cache experiment cutting a 31K-token log from 16.2 s to 0.6 s after an edit. Source is Apache-2.0, weights on HF (`plutosione/leaf-ant`), Python SDK `leafant 0.2.0a2`. The repo was created 2026-12-01 and last pushed 2026-12-04.
**Why it matters:** It fits decision-model routing on a CPU for a few megabytes — the same "small model behind the agent" pattern that has been trending, but packaged as an offline-first, self-hostable service with an OpenAI-compatible surface.
**Local inference:** CPU-only for the workflow specialist (~4.76 MB); the general reader needs the pinned 4B backbone (~8 GB class at 4-bit).
Source: "Show HN: Leaf Ant, a 4.76 MB CPU decision model for structured workflows" (2026-12-05 09:09 EST) — https://news.ycombinator.com/item?id=50773748 ; repo https://github.com/yessthisiskhaleel/leaf-ant

## Community spins and quantizations

**In-window GGUF/I1 cluster: Kvark-Sparkle-2.0, PhoneAgent, MiniCPM5, Sico-GUI, Qwen4 uncensored v2**
Event dates: 2026-12-05 13:57–17:37Z (08:57–12:37 EST). mradermacher uploaded an i1 imatrix ladder for Kvark-Sparkle-2.0-35B-A3B (Egzakta's Qwen4-based reasoning MoE with MTP, Apache-2.0, 15:25Z), PhoneAgent 0.8B and 1.7B i1/GGUF (on-device phone tool-callers, 14:23–15:17Z), MiniCPM5-15B-A2.5B i1 (13:57Z) and Sico-GUI-9B i1 (13:46Z, microsoft GUI/computer-use VLM), and a Qwen4-35B-A3B-Uncensored-v2 GGUF ladder at 17:37Z. No new bartowski or Unsloth uploads landed inside the window (bartowski's newest was 02:20Z; Unsloth's feed was empty).
**Why it matters:** The cluster is overwhelmingly small/on-device and Qwen4-derived — PhoneAgent and Sico-GUI are the day's most hardware-relevant new tiers for phone and 16–24 GB card users.
**Local inference:** PhoneAgent 0.8B/1.7B ≈ 1–2 GB; MiniCPM5-15B-A2.5B ≈ 9–12 GB at 4-bit; Sico-GUI-9B ≈ 6 GB; Kvark-Sparkle/Qwen4-35B-A3B ≈ 20–24 GB at 4-bit.
Source: Hugging Face model API, mradermacher upload feed (https://huggingface.co/mradermacher, createdAt 2026-12-05 13:46–17:37Z).

## Also noted

- ServeTheHome and TechPowerUp re-covered Intel's Arc Pro B65 Super 32 GB launch (18:00Z / 14:34Z, both past the wall) — the underlying launch was already reported; not re-listed.

## Just missed the window

- AtomicChat posted a Qwen4-35B-A3B-Uncensored-MLX-AD-2-bit (4-file MLX-VLM, Apache-2.0) at 18:00Z (13:00 EST), 13 minutes past the fire wall.

## Coverage notes

Verified: 4 report units (1 hand-read community engine, 1 hand-read model release, 1 inference-merge roundup, 1 quant cluster) + 1 just-missed footnote. No new base-weight flagship and no new AI-silicon/driver disclosure in-window (Techmeme was dominated by out-of-scope Nvidia governance/export-control news; Tom's/VideoCardz/Register in-window items were re-coverage, gaming/branding or non-AI). Ledger dedupe suppressed ~20 candidates as already-reported: Qwen4 base/first-party GGUFs/day-0 recipes, Arc Pro B65 Super, CXL-DDR4, AIB shipment drop, PC-shipment forecasts, ai-written-GPU-kernel data races, Micron mobile NAND exit, Marvell UALink, and the prior overnight stack waves. r/LocalLLaMA lane dead (anonymous Atom 404, OAuth unset); web_search backend flaky (several queries empty); Hugging Face `createdAt` feed capped (~100 records/query), so the quant cluster is a partial sweep; TensorRT-LLM and Ollama had no in-window default-branch commits.
