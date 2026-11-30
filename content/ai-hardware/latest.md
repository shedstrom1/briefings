# AI Hardware & Local Models Brief — 30 Nov 2026 (afternoon)

Window: 2026-11-30 08:55 → 14:23 EST (previous fire → now; 13:55→19:23 UTC). New items only; events already carried in earlier fires are suppressed unless materially updated.

## TL;DR
- **llama.cpp finally lands Vulkan FP8 + scaled matmul (#29791)** — the merged fix pulls ~6 GiB of Inkling-2-Mini expert weights back off the CPU on Radeon: tg128 10.2 → 51.2 tok/s and pp512 35 → 1,765 tok/s on an RX 7900 XTX. The single biggest local-inference change of the window.
- **A fresh Inkling-2-Mini spin wave** on Hugging Face: "LayerFit" mixed-precision MLX tiers down to 2-bit, ROCm FP4 and RDNA-specific GGUFs, and an NVFP4 build targeting Volta/V100 — all 26B-class models in 16 GB or less.
- **AMD's Radeon 960M/940M iGPU benchmarks leak** (RDNA 4m, Zen 6 Medusa Point / Ryzen AI 500): the 960M lands between a 860M and 880M in PassMark; a material update on the previously reported name leak.
- **Two host-side serving wins:** SGLang #54024 cuts per-step sampling host time ~31 µs → ~3 µs; vLLM #70342 enables batch-sharded sampling for Inkling2 (1.03–1.05× throughput at high concurrency on 4× H200/B200).

## AI hardware and silicon

**Radeon 960M / 940M iGPU benchmarks leak — RDNA 4m in Zen 6 "Medusa Point" (Update on previously reported)**
Event: 2026-11-30 12:54 EST (in-window). TechPowerUp published leaked engineering-sample numbers for AMD's next-gen integrated GPUs, slated for the Ryzen AI 500-series "Medusa Point" APUs on Zen 6. The Radeon 960M scored 5,192 in PassMark — between the current 860M (4,883) and 880M (7,592); the DX12 result looks unusually low versus DX11, so a driver fix is expected before launch. The 940M averaged 51.5 FPS in Ashes of the Singularity and 1,467 points / 24 FPS at 25 W in FurMark 2 (Vulkan) — only ~10% behind a 780M from flagship handhelds a few years ago. Leaker @momomo_us also posted three CPU SKUs (8c/16t Ryzen AI 7, 8c/16t Ryzen 5, 6c/12t Ryzen AI 5s), all with quad-channel 9,600 MHz memory. This is a material update on the Ryzen-AI-9-575-7-555 *name* leak carried in the 08:55 fire; the new content is the actual benchmark and memory-subsystem detail. Caveat: unconfirmed leak, clocks/memory not standardized across runs, and commenters call the 960M gain marginal.
- **Why it matters:** RDNA 4m is AMD's first move off the long-lived RDNA 3.5 iGPU. For local inference the interesting signal is the quad-channel 9,600 MHz memory — unified-memory APU bandwidth is the binding constraint on token throughput for 30B-class models.
- **Local inference:** APU-class iGPU with shared system RAM, not a discrete-VRAM part. Treat as a future Strix-Halo-class inference target, not a 16 GB discrete-card replacement; no NPU TOPS or AI benchmarks disclosed.
- Source: TechPowerUp, "AMD Radeon 960M and 940M iGPU Leaked Benchmarks Reveal Promising Performance," 2026-11-30 12:54 EST — https://www.techpowerup.com/355324/amd-radeon-960m-and-940m-igpu-leaked-benchmarks-reveal-promising-performance (corroborating leak roundup: VideoCardz, "AMD Radeon 940M and Radeon 960M graphics spotted in Zen 6 Medusa Point benchmark leaks," https://videocardz.com/newz/amd-radeon-940m-and-radeon-960m-graphics-spotted-in-zen-6-medusa-point-benchmark-leaks).

**Also noted (hardware):** Silicon Motion joined NVIDIA's MGX AI Factory ecosystem with enterprise PCIe NVMe boot-drive SSDs (TechPowerUp PR, 10:51 EST, https://www.techpowerup.com/355323) — storage-side ecosystem news, no AI-accelerator spec change.

## Model releases
No new base weights, license changes, or major version releases first disclosed in this window. The HF "created" river was dominated by community spins and test repos (see below).

## Community spins and quantizations

**Inkling-2-Mini spin wave: LayerFit MLX, ROCm FP4, and a Volta/V100 build**
Event: 2026-11-30 10:32–13:53 EST (in-window HF uploads). Thinking Machines' 26B-class Inkling-2-Mini (~18 GB at 4-bit, 3.5B active looped) is drawing a broad quant/spin cluster: netprojects pushed a "LayerFit" MLX ladder at 2-, 2.5-, 3- and 4-bit (17:14–17:16 UTC) for Apple Silicon, keeping DSpark/MTP spec-decode tags; nativ-community added MLX 4/5/6-bit; kingjones777 uploaded a ROCm FP4 GGUF and Makdok a RDNA3/ROCm "pi-adapted" GGUF; ykarout rebuilt the uncensored merge in Basalt (NVFP4/MXFP8, DFlash2); and fingaz uploaded an NVFP4 "Unbound-AntiLoop" GGUF explicitly tagged for Volta/V100 (sm70) with strata imatrix. jimbothigpen added Caveling GSQ-RCO and abliterated variants.
- **Why it matters:** two-decimal-bit MLX tiers and a working VFP4 path on sm70 are unusual — most FP4 work targets Blackwell/RDNA4. A 2-bit Inkling-2-Mini puts a 26B-class looped model comfortably inside 16 GB, and the RDNA-specific builds give AMD users a native alternative to the Vulkan CPU-fallback problem above.
- **Local inference:** 2-bit MLX ≈ under 12 GB on Apple Silicon; 4-bit ≈ 18 GB; NVFP4/ROCm and V100 quants target 16–32 GB AMD/NVIDIA cards. No independent KLD/perplexity numbers published for the new tiers — treat quality as unverified.
- Source: Hugging Face model cards — https://huggingface.co/netprojects/Inkling-2-Mini-pi-adapted-LayerFit-MLX-2bit , https://huggingface.co/nativ-community/Inkling-2-Mini-4bit , https://huggingface.co/kingjones777/Inkling-2-Mini-ROCmFP4-GGUF , https://huggingface.co/fingaz/Inkling-2-Mini-Unbound-AntiLoop-GGUF (API `createdAt` timestamps 15:32–18:53 UTC, inside window).

**bartowski quant ladder: ZwZ2-27B-Qwen3.8 visual-reasoning VLM**
Event: 2026-11-30 12:49 EST. bartowski uploaded an imatrix GGUF ladder for inclusionAI's ZwZ2-27B-Qwen3.8, a GRPO-trained vision-language reasoning model (arXiv 2610.37037), with mmproj for image input.
- **Why it matters:** day-0 GGUF availability is what makes a VLM actually runnable locally; this one keeps the Qwen3.8 27B architecture that already has mature CUDA/Vulkan/Metal kernels.
- **Local inference:** 27B class — Q4_K_M roughly 16–18 GB plus mmproj, fits a 24 GB card or a 16 GB card at a lower quant tier; no local benchmark numbers yet.
- Source: Hugging Face, https://huggingface.co/bartowski/ZwZ2-27B-Qwen3.8-GGUF (created 17:49 UTC).

**Also noted (spins):** singhabhishekkk/Qwen3.5-4B-OptiQ-matched-GGUF (OptiQ-matched 4B, 13:15 EST); postrational/Mellum2.1-12B-A2.5B-Thinking-v0.2.0-GGUF (13:30 EST); mradermacher/qwen3-1.7b-lovecraft-i1-GGUF (13:31 EST).

## Inference software and benchmarks

**llama.cpp #29791 — Vulkan FP8 + scaled matmul lands, unsticking ~6 GiB of Inkling-2-Mini weights from the CPU**
Event: merged 2026-11-30 13:22 EST (18:22 UTC). After a two-month review, PR #29791 added basic Vulkan support for FP8 and scaled MUL_MAT / MUL_MAT_ID, with FP8 copy pipelines and strided-scale handling. Reviewer testing on an RX 7900 XTX (RADV 26.2.5) with Inkling-2-Mini UD-Q4_K_XL is stark: on master, scaled expert matmuls were rejected and ran on the CPU, producing 90 graph splits, 10.2 tok/s decode and ~35 tok/s prompt; with the fix all 16.3 GiB of weights sit on the Vulkan device, splits drop to 2, tg128 rises to 51.2 tok/s and pp512 to 1,765 tok/s (pp2048 1,741). It closes regressions #33246 (Gemma 4 QAT), #33249 (Nemotron 3.5 Bolt prefill) and #33369.
- **Why it matters:** this is the single largest measured local-inference delta in the window and it is specific to the AMD/Vulkan path — the 5× decode recovery is exactly the "weights quietly on CPU" failure that makes RDNA setups look broken.
- **Local inference:** Android/RDNA/Vulkan GPUs with FP8 support; validated on a 24 GB Radeon. The fix is backend-generic Vulkan, so it also helps Intel/Arm Vulkan drivers.
- Source: GitHub PR, https://github.com/ggml-org/llama.cpp/pull/29791 (merged 18:22 UTC; benchmark table in-thread).

**Other llama.cpp merges (in-window):** #32700 adds an experimental HRX backend (TinyStories-15M) at 11:16 EST; #33187 one-thread-per-row soft_max/sum_rows for short rows (12:32 EST); #32962 fixes a Clef-Flash load crash on ARM CPUs (13:09 EST); #33336 switches jinja modulo to Python semantics (13:15 EST).

**SGLang #54024 — reuse decode sampling rows when batch membership is unchanged**
Event: merged 2026-11-30 14:22 EST (19:22 UTC). A new `DecodeRows` object cached on the running batch avoids re-gathering sampling rows, penalties and logit_bias every decode step. Measured host cost of `_set_sampling_step_state` falls from ~31.5 µs to 2.8 µs (greedy, bs 1) and from 82.4 µs to 6.2 µs with penalties at bs 256; bitwise-differential tests on B300 are identical except for DFlash join-phase rows that are already nondeterministic. End-to-end gain is small under overlap scheduling (~0.005 ms/token) but frees the CPU on CPU-bound steps.
- **Why it matters:** host-side overhead like this is what caps single-stream and small-batch decode; shaving ~28 µs/step matters most to exactly the small-batch interactive workloads local users run.
- **Local inference:** backend-agnostic host optimization — benefits every GPU it supports, including single-card setups; no VRAM change.
- Source: GitHub PR, https://github.com/sgl-project/sglang/pull/54024 (merged 19:22 UTC).

**vLLM #70342 — Inkling2 batch-sharded sampling**
Event: merged 2026-11-30 14:08 EST (19:08 UTC). Adds the 3-line `compute_logits_local` Inkling2 lacked, enabling `--enable-batch-sharded-sampling`: each TP rank samples and verifies only its own requests instead of all-gathering the full 201K-vocab FP32 logits. On 4× H200 at concurrency 64/128 it delivers 1.04×/1.05× TPOT and 1.03×/1.05× output throughput; 4× B200 shows 1.05–1.08× at higher concurrency. GSM8K accuracy unchanged.
- **Why it matters:** removing a full-vocab all-gather from the hot path is a real multi-GPU scaling win, and it lands the same day as the Inkling-2-Mini quant wave.
- **Local inference:** targets TP≥2 datacenter cards (4× H200/B200, 131K ctx, DSpark draft) — well above single 16 GB hardware; no single-GPU benefit claimed.
- Source: GitHub PR, https://github.com/vllm-project/vllm/pull/70342 (merged 19:08 UTC).

**Also noted (inference software, all in-window):** vLLM #70859 fixes the RDNA4 "Octave" build with a GCC host compiler (13:04 EST), #18-era MXFP4 cutlass MoE fixes an experts-quant out-of-bounds read (13:45 EST), and #70224 adds a `GrpcLlm` Rust frontend (12:10 EST). SGLang #52347 defaults SM12.x diffusion attention to cuDNN SDPA (10:25 EST) and #52779 cuts peak GPU memory on large Kimi image downsampling (10:16 EST). TensorRT-LLM #22715 syncs math warps before TMEM free in top-k kernels (10:01 EST) and #19936 makes HF checkpoint prefetch cgroup-aware (09:11 EST). ComfyUI added partner nodes for Tripo H3.5, ByteDance Seed Audio 1.5, Tencent Hunyuan3D 3.6 and Seedream 5.5 auto-sizes, plus Marigold V2 blueprint fixes and workflow templates 0.11.123 (11:06–14:04 EST).

## Just missed the window
- TechPowerUp's "Leaker Says 'Ryzen AIR' Is AMD's Name for Low-Power Medusa Point Parts" (14:38 EST, ~15 min past the wall) clarifies that the low-power Medusa Point parts switch from "Ryzen AI" to "Ryzen AIR" branding (Ryzen AIR 9 575 / AIR 7 555, MDS1 LP / MDS2 LP) — a naming follow-up to the already-reported name leak.

## Coverage notes
- **13 verified report units** (5 leads + 8 also-noted/roundup), 0 new base-model releases, 0 new silicon launches, 1 just-missed footnote. Unit = one underlying event or a labeled multi-commit roundup; the ~40 in-window commits were collapsed into four stack roundups rather than counted individually.
- **Dedupe:** ≥9 candidates from the 08:55 fire suppressed as already reported (nvdriver/Rust NVIDIA driver, Ryzen-AI-9-575-7-555 name leak, 53-repo GGUF ladder, weights-as-code, and the overnight llama.cpp/vLLM/SGLang/TRT-LLM waves); repeat "just missed" items not re-footnoted.
- **Broad discovery:** Tom's Hardware, TechPowerUp, ServeTheHome, The Register, VideoCardz, Hugging Face (createdAt + trending APIs), HN Algolia river (GGUF/GPU/local-LLM/quant queries), GitHub commit APIs for llama.cpp, vLLM, SGLang, TensorRT-LLM, Ollama and ComfyUI, plus multi-angle web searches. Sources spanned vendor outlets, community APIs and repo rivers.
- **Limitations:** r/LocalLLaMA lane dead again (anonymous .rss HTTP 404, 429 on retries); HF trending/createdAt API caps ~40 records so the quant sweep is partial, not exhaustive — quality numbers for the new 2-bit/FP4 tiers are unverified; tech-deal and general-policy items (Cyber Monday roundups, datacenter/policy stories) were out of scope. No single tool failure blocked the report.
