# AI Hardware & Local Models Brief — December 3, 2026 (12:45 edition)

**Window:** 2026-12-03 08:50 EST → 13:26 EST (previous fire → now; 12:45 slot running late). New items only, deduped against the job's `reported.md` ledger.

**TL;DR**
- Google's **MedGemma 2** is generally available: a 26B MoE (4B active) for server/local hosting and an E4B for on-device use, with day-0 first-party GGUFs — E4B lands at 5.65 GB in Q4_K_M.
- **llama.cpp merged native Qwen4 architecture support** (PR #33626, 13:18 EST) matching this morning's Transformers support; still no official Qwen4 weights, so this is preemptive runtime plumbing.
- Midday inference merges: **vLLM** Elastic-EP CuteDSL accuracy fix plus ROCm per-channel FP8; **TensorRT-LLM** MXFP8 fused FC12 and MegaMoE one-kernel decode staging; **SGLang** KV-prefix sharing for VLM requests with different media.
- **GIGABYTE listed 0.47 L BRIX Wildcat Lake mini PCs** — 15–17 TOPS NPUs and up to 96 GB DDR5 in one SO-DIMM; no price or ship date yet.
- HF quant wave: roughly 70 GGUF uploads in-window, led by first-party MedGemma 2 conversions, MiniCPM5-15B-A2.5B tiers and an abliterated Flint-v1.1.

## AI hardware and silicon

**GIGABYTE lists 0.47-litre BRIX Wildcat Lake mini PCs** — Event date: 2026-12-03 (~11:57 EST)
Three SKUs: GB-BRC3-304 (Core 3 304), GB-BRC5-320 and GB-BRC7-350 (both 6 cores/6 threads, 4.6 and 4.8 GHz, 15 W). NPUs are rated 15 / 16 / 17 TOPS — below the 40-TOPS Copilot+ line — so the local-inference story is memory, not NPU: one DDR5 SO-DIMM slot taking up to 96 GB at 6400 MT/s (or 64 GB CSO-DIMM at 7200), necessarily single-channel. Front I/O has a 40 Gbps USB4 Type-C with DP 2.1 Alt Mode; rear has dual HDMI 2.1, 2.5GbE and Wi-Fi 7; 90 W adapter. Windows 11 24H2/25H2/26H1 and Ubuntu 26.04 are listed. Pricing and availability unannounced.
**Why it matters:** 96 GB of single-slot RAM in a sub-half-litre box is a credible CPU/iGPU offload host for large-quant MoEs, even though the NPU itself is weak.
**Local inference:** targets CPU/iGPU-offload serving within a 96 GB RAM envelope; no discrete GPU, single-channel memory will bound prefill.
Source: VideoCardz (X post, 2026-12-03 16:57:35 UTC) — https://x.com/VideoCardz/status/2128534121483735251 ; PCVenus, 2026-12-03 — https://pcvenus.com/gigabyte-brix-mini-pcs-listed-with-wildcat-lake-cpus-and-96gb-ram/

## Model releases

**Google releases MedGemma 2 open weights with day-0 first-party GGUFs** — Event date: 2026-12-03 (GA announcement; gated base repos created 2026-12-01)
Built on Gemma 4, MedGemma 2 adds native tool calling and source grounding for clinical workflows. The 26B is a Mixture-of-Experts that activates 4B parameters per token, aimed at server and local hosting; the E4B is tuned for phones, tablets and laptops running fully offline. Google reports relative accuracy gains over Gemma 4 of 6% (26B) and 9% (E4B) on MedAgentBench, and 10% / 56% on MedCalc-Bench. Weights are on Hugging Face under a health-AI-developer license, and the announcement list includes llama.cpp, Ollama, MLX, Unsloth and LiteRT-LM on day one. The first-party `ggml-org` GGUF conversions landed inside this window (E4B at 11:18 EST, 26B-A4B at 11:11 EST); the E4B ladder is BF16 15.1 GB, Q8_0 8.00 GB, Q4_K_M 5.65 GB, plus a 560 MB Q8_0 mmproj, with 128K context and 18 shared-KV layers.
**Why it matters:** a 5.65 GB multimodal model with tool calling is a genuine fit for 8–16 GB cards and Apple-silicon laptops, and the day-0 GGUFs mean no community wait.
**Local inference:** E4B at Q4_K_M ≈ 5.7 GB weights fits an 8 GB card or 8–16 GB unified-memory device; 26B-A4B (25.8B total, 4B active) is the 24 GB-and-up option.
Source: Google blog, 2026-12-03 — https://blog.google/innovation-and-ai/technology/health/medgemma-2/ ; Google Research blog, 2026-12-03 — https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/ ; GGUF card — https://huggingface.co/ggml-org/medgemma-2-E4B-it-GGUF ; base repos — https://huggingface.co/google/medgemma-2-26B-A4B-it

## Community spins and quantizations

In-window HF GGUF uploads (feed partial, ~70–100 record cap): first-party `ggml-org` MedGemma 2 conversions (above) were the headline; `orcarouter/Flint-v1.1-abliterated-GGUF` (13:11 EST) adds an uncensored imatrix tier of the 39.8B-A2.5B coding MoE; `prithivMLmods/MiniCPM5-15B-A2.5B-GGUF` (12:44 EST) and `WhiskyAKM/MiniCPM5-15B-A2.5B-NVFP4-GGUF` (12:19 EST) bring the on-device MoE to llama.cpp/NVFP4; `mradermacher/EgoChem-VL-9B-GGUF` (13:19 EST) is a chemistry visual-grounding VLM; `mradermacher/StreamAPD-4B-GGUF` (13:08) and `-8B-GGUF` (11:53) cover proactive streaming-video models; `mradermacher/TMin-27B-GGUF` (12:45) is a terminal-agent RL spin; `AlGe/Swift-1.5-Qwen3.8-27B-GSQ-RCO-IQ3_S-*` variants (12:22) keep the MTP draft head.
**Local inference:** E4B/MiniCPM5/StreamAPD-4B tiers are 6–18 GB class (16 GB cards or Apple silicon); Flint-v1.1 and TMin-27B quants are 24 GB-class; the NVFP4 tier targets SM120 Blackwell.
Source: HF GGUF feed — https://huggingface.co/api/models?sort=createdAt&direction=-1&limit=100&filter=gguf ; example card — https://huggingface.co/ggml-org/medgemma-2-26B-A4B-it-GGUF

## Inference software and benchmarks

**llama.cpp adds native Qwen4 support** — Event date: 2026-12-03, 13:18 EST
PR #33626 ("model: qwen4", merged 18:18:55 UTC) adds the Qwen4 architecture to llama.cpp, explicitly matching upstream Transformers PR #51678 (reported at the 08:50 fire). Conversion, server and model labels ship with it; 25 of 26 checks passed. No official Qwen4 open weights exist yet, so this is runtime readiness rather than an immediately runnable model.
**Why it matters:** it removes the engine-side blocker for the promised open-weight Qwen4 27B/Flash tiers when they land.
**Local inference:** architecture support is backend-agnostic; expect GGUF tiers sized for 16–24 GB cards once weights appear.
Source: https://github.com/ggml-org/llama.cpp/pull/33626

**Midday merge wave (08:50–13:26 EST)** — llama.cpp: `gguf-py` F64/integer tensor support in `gguf_convert_endian` (#33575, 12:39 EST) and a Hexagon conv2d-dw 5×5 fast path (#32979). vLLM: Elastic-EP CuteDSL accuracy fix after scaling (#71423, 13:13 EST), ROCm per-channel FP8 `kFp8StaticChannelSym` for FBGEMM/ModelOpt (#69390, 12:54 EST), SWA `skip_page_size_padded` guard (#70961) and HiSparse residency-scatter contiguity fix (#71267). TensorRT-LLM: MXFP8 fused FC12 with one SM table (#23192, 11:40 EST) and MegaMoE CuteDSL one-kernel decode staging with dropped padding rows (#22099). SGLang: VLM KV-prefix sharing across requests with different media (#54426, 11:44 EST), MoE runner added to weight-cache compatibility checks (#54060), and grouped attention for late HiDream-O1 steps on SM100 (#54887).
**Why it matters:** mostly correctness and bandwidth fixes, but the MXFP8/MegaMoE and CuteDSL work is where Blackwell throughput gains come from.
**Local inference:** ROCm FP8 fixes target RDNA/CDNA cards; SGLang/SM100 work is datacenter Blackwell; llama.cpp GGUF changes are universal.
Source: https://github.com/vllm-project/vllm/commits?since=2026-12-03T13:50:00Z&until=2026-12-03T18:26:00Z ; https://github.com/sgl-project/sglang/commits?since=2026-12-03T13:50:00Z&until=2026-12-03T18:26:00Z

## Just missed the window

- Obit Mallard 1.0-27B — a Qwen3.8-27B conversion with a 5.2× smaller KV cache (3.32 GB at 262K) and day-0 UD-Q4 quants (~20.7 GB with full context) surfaced on HN in-window (13:18 EST), but the HF repo was created 2026-11-30 and last modified 2026-12-01, so the disclosure predates the window. Footnoted once; never repeat. https://huggingface.co/obitresearch/Obit-Mallard-1.0-27B
- "Transferring human thoughts into Qwen" — a <1%-parameter adapter injecting brain recordings into Qwen2.5-7B layers (21/100 verbatim, 62/100 meaning) posted to HN at 08:20 EST, 30 minutes before this window opened. Research piece, not a hardware or weights release. https://ruxytrace.com/research/thought-transfer/

## Coverage notes

- **Verified report units:** 5 (1 hardware, 1 model release, 1 quant roundup, 2 inference-software items) plus 2 one-time just-missed footnotes. No padding.
- **Dedupe:** candidates suppressed as already reported from prior fires included Qwen4 Transformers support (#51678, 08:50 fire), Kyber Galaxy space (Dec 1), Micron 1γ 64 GB CUDIMM and Zen6/Papermaster leaks (Dec 2 fires), and the Wildcat Lake Shuttle NB10U footnote. Qwen4 support in llama.cpp is reported as a distinct engine-level development, not a re-list.
- **Dead ends / limitations:** r/LocalLLaMA anonymous RSS returned HTTP 404 and the sub listing returned 404 — community lane unavailable (two strikes, no third attempt); HF `createdAt` feed capped near 100 records so the quant wave is partial and earlier in-window hours are unobserved; The Register hardware section failed to fetch; several VideoCardz article deep-links 404'd, so the BRIX item cites the publisher's X post and a secondary outlet. Broad-discovery searches returned mostly evergreen comparison roundups rather than timestamped reporting.
