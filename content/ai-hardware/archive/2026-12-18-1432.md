# AI Hardware & Local Models Brief — Friday, December 18, 2026 (12:45 fire)

**Window:** 2026-12-18 08:19 → 12:47 EST (previous fire → this fire; 12:45 slot fired 12:47 ET).

**TL;DR**
- NemoChonk deployment wave: one RTX PRO 6000 doubles Mistral 5 Nano 95B to 208–210 tok/s (from 107–109), and a four-DGX-Spark Flash 422B recipe goes 26 → 43–44 tok/s — both measured 2026-12-18 and published in-window.
- vLLM merged upstream NemoChonk support (#75326) at 12:29 EST plus GLM-5.3 Hopper specialized decode +15.3% E2E; a fresh EXL3/MXFP4/12GB quant tier wave followed within the hour.
- llama.cpp cut tag b13465 (11:37 EST): HIP device-code compression on by default (~8× shrink) fixes ROCm link failures on 23 GPU targets; CUDA ternary TQ1_0/TQ2_0 kernels landed too.
- Zyphra released FuseAlign v2 (Apache-2.0): word-level forced aligner, 512 MB q8_0 GGUF, halves word-timing error vs v1 on Dutch IFA.

## Community spins and quantizations

**NemoChonk deployment recipes: ~2× tok/s on one RTX PRO 6000, 43 tok/s on four DGX Sparks** — event date 2026-12-18 (repos created 10:12 and 12:32 EST; benchmarks measured same day on the author's own hardware).

willyb23 published two vLLM image recipes for Mistral 5's NemoChonk family, using Mistral's own weights (Apache-2.0 patches). On a single RTX PRO 6000 Workstation Edition (limited to 400 W of its 600 W), NemoChonk Nano 95B-A7B goes from 107–109 to **208–210 tok/s** on one coding request; the Max-Q (300 of 325 W) goes 93–94 → 180–183; both cards as one engine reach 231–242 tok/s, and a six-agent coding loop reaches 518 tok/s total (204 tok/s one agent, 414 six agents on the 400 W card, waits included). The KV cache holds 3.4 million tokens on one card inside a working 262,144-token window, with accuracy checks intact (GSM8K 97.12%, MMLU-Pro 85.03%, 177/188 on long-prompt program-output checks up to 163K tokens). The speed build-up is attributed step by step: b12x MXFP8 kernels 108→130, an NVFP4 draft-only copy of the output layer →161, low-latency router kernels →178, b12x experts at 4-bit weights/8-bit activations →185, MXFP8 linear-attention projections →209.

On **four DGX Sparks** (sm_121) on one RoCE network with ConnectX-7, Flash 422B-A24B goes from 26 to **43–44 tok/s** on one coding request (16 concurrent requests: 179 tok/s total; four prose requests: 64 → 93–98). Per-layer sums between Sparks ride direct RDMA writes at 22 µs where NCCL took 65 µs; BF16 trunk layers convert to MXFP8 at load (reproducing all 40.8 million of Mistral's 8-bit scales) with an NVFP4 output-layer copy for drafting only. The 1,048,576-token window works — longest test prompt 163,000 tokens with 24/24 lookups right — leaving 26–30 GB of memory free on each Spark; a thread-pinning helper (`cool.sh`) keeps node 0 at 74 °C under 16 requests vs 89 °C under four without it.

**Why it matters:** the first measured deployment guides showing NemoChonk at ~2× throughput on workstation-class single cards and on 4× DGX Spark boxes — exactly the box-class hardware this brief tracks — with bundled accuracy scripts and an honest attribution of where every tok/s comes from (and which step changes arithmetic beyond what Mistral ships).

**Local inference:** RTX PRO 6000 96GB Blackwell (sm_120) single or TP2 (workstation class); 4× DGX Spark 128GB (sm_121, ~$3–4K each) + one RoCE network; both run Mistral's official weights under the Mistral 5 Ecosystem Open-Weight License.

Sources:
- willyb23/NemoChonk-Nano-95B-RTX-PRO-6000-vLLM — HF model card, created 2026-12-18 10:12 EST — https://huggingface.co/willyb23/NemoChonk-Nano-95B-RTX-PRO-6000-vLLM
- willyb23/NemoChonk-Flash-422B-four-DGX-Spark-vLLM — HF model card, created 2026-12-18 12:32 EST — https://huggingface.co/willyb23/NemoChonk-Flash-422B-four-DGX-Spark-vLLM

**Update on previously reported — NemoChonk quant wave + Mistral 5 entries (Dec 17 ledger): vLLM upstream support merged; EXL3 ladder and 12GB tier land** — event date 2026-12-18.

vLLM merged "[Model] Add Mistral 5 NemoChonk (Nano and Flash)" (#75326) at **12:29 EST** — upstream engine support for the family that dropped via X magnet links on Dec 17 (the Dec 17 fire reported the llama.cpp day-0, #35028; the vLLM side landed next day). The recipes above build on #75326 plus #75384/#75378/#63161 and FlashInfer-fork b12x kernels (#591/#592/#593). New third-party tiers in-window: the 0xBakeer TandemLLM Nano EXL3 ladder — H2-MXFP4 (10:25 EST), Hybrid-3.14 (10:36), EXL3-3.0 (11:49); bdh79's NemoChonk-Nano-95B-A7B-Uncensored-Q8_0-MXFP4-12GB-GGUF (11:36) tuned for **12GB GPU + 64GB RAM** rigs (OpenUncensored refusal removal, MXFP4, router keeps Mistral's original biases, no experts disabled); kindlingai's mistral-5-nano-95b-dense-exlr8 (12:38).

**Why it matters:** upstream vLLM support turns NemoChonk from a weekend llama.cpp drop into a first-class target across every major engine, and the 12GB+64GB tier pushes a 95B MoE into midrange GPU + system-RAM offload territory.

**Local inference:** vLLM recipes target RTX PRO 6000 96GB / DGX Spark class; the bdh79 GGUF targets 12GB VRAM (RTX 3060 12GB / 5070 class) + 64GB DDR5.

Sources:
- vLLM PR #75326 "Add Mistral 5 NemoChonk (Nano and Flash)" — merged 2026-12-18 12:29 EST — https://github.com/vllm-project/vllm/pull/75326
- bdh79/NemoChonk-Nano-95B-A7B-Uncensored-Q8_0-MXFP4-12GB-GGUF — HF model card, created 2026-12-18 11:36 EST — https://huggingface.co/bdh79/NemoChonk-Nano-95B-A7B-Uncensored-Q8_0-MXFP4-12GB-GGUF
- 0xBakeer/TandemLLM-NemoChonk-Nano-95B-A7B-EXL3-3.0 — HF model card, created 2026-12-18 11:49 EST — https://huggingface.co/0xBakeer/TandemLLM-NemoChonk-Nano-95B-A7B-EXL3-3.0

## Inference software and benchmarks

**llama.cpp b13465 + stack merge wave: HIP compression default-on, CUDA ternary kernels, GLM-5.3 Hopper +15.3%** — event date 2026-12-18.

llama.cpp cut tag **b13465** at 11:37 EST — the only in-window release tag across the tracked stack. Headline: ggml-hip device-code compression (#35094). Since #33180, release builds for 23 GPU targets embedded ~2.1 GB of uncompressed device code in `.hip_fatbin`, growing past the ±2 GiB R_X86_64_PC32 relocation reach and causing "relocation out of range" link failures; `GGML_HIP_OFFLOAD_COMPRESS` (clang `--offload-compress`) is now on by default, shrinking the blob ~8× and mirroring the CUDA backend's `GGML_CUDA_COMPRESSION_MODE`. The 14 in-window llama.cpp commits include CUDA TQ1_0/TQ2_0 ternary support (#31512, 08:34 EST), Metal k-quant MUL_MAT_ID mat-vec (#34822), ggml-cpu tiled VNNI microkernel broadcast (#34472), SpacemiT IME2 F8_E4M3 (#34390/#31677), and a server fix that pauses and recomputes a request when the unified KV cache is full (#33562, 12:45 EST).

vLLM merged 8 commits: GLM-5.3 specialized decode on Hopper for **+15.3% E2E throughput** (#74799, 12:08 EST), LiLiCorr speculator config support (#75008), and source builds now requiring CUDA 12.8+ (#75285). SGLang merged 12: Qwen3-30B-A3B/Qwen3.6-35B-A3B FP8 decode +4% on H100 (#57302), paged-experts fused missing-expert copy for Triton/Marlin (#51471), minimax-m3 SM90 FP8-KV sparse prefill (#55236), persistent breakable prefill CUDA graphs (#54256), plus an AMD FlyDSL/aiter fix cluster. TRT-LLM merged 12: Qwen3.8-Flash-Next NVFP4 shared runtime + Blackwell MoE kernels (#23663), DKV page ownership (#24110), per-layer dynamic EPLB enabling Kimi K3.1 (#23721). transformers added ZONOS3-Mini (#52229) and the ZAC-1 audio codec (#52227) among 20 commits; Ollama landed one (mlxrunner next-block drafting #20590, 12:46:57 EST); ComfyUI added a Seedance 2.6 model node (#18565). MLX: 0 commits in-window (v0.33.0 tagged 02:28 EST — pre-window; see coverage notes).

**Why it matters:** the HIP compression fix unblocks ROCm release builds that failed to link since #33180; CUDA TQ1_0/TQ2_0 extend the 1.58–2.06-bit ternary family (Loyal 6GB, psudo, Whittle) to NVIDIA GPUs; GLM-5.3's +15.3% Hopper decode continues that family's long optimization run.

**Local inference:** ROCm/HIP (23 GPU builds), CUDA ternary quants (VRAM shrink on any CUDA GPU), Metal k-quant (Apple Silicon), VNNI (AVX512-VNNI CPUs), Adreno (Snapdragon), SpacemiT IME2 (RISC-V edge).

Sources:
- llama.cpp b13465 release notes — published 2026-12-18 11:37 EST — https://github.com/ggml-org/llama.cpp/releases/tag/b13465
- vLLM #74799 GLM-5.3 Hopper specialized decode — merged 2026-12-18 12:08 EST — https://github.com/vllm-project/vllm/pull/74799
- vLLM #75326 NemoChonk support — merged 2026-12-18 12:29 EST — https://github.com/vllm-project/vllm/pull/75326

## Model releases

**Zyphra FuseAlign v2: multilingual word-level forced aligner, Apache-2.0, 512 MB GGUF** — event date 2026-12-18 (repo created 11:37 EST).

Zyphra — the lab behind the ZONOS TTS family — released v2 of FuseAlign, a reproduction of the FuseAlign forced aligner (Vaidya et al. 2026) that outputs word timestamps on a **1 ms grid** with presence probabilities. v2 fine-tunes v1 (multilingual noisy-student, ~25,000 hours / 73 languages) on the hand-segmented Dutch IFA Spoken Language Corpus (2,824 sentences / 33,581 words / 3.8 h), then merges back into v1 via WiSE-FT (v1 + 0.75×(finetune−v1)). On the card's eval (words off by >50 ms, lower is better), IFA Dutch drops from v1's 15.96 to **7.19** and TIMIT lands at 7.45; the card benchmarks against Qwen3-ForcedAligner-0.6B. Ships as safetensors (1.34 GB), f32.gguf (1.35 GB) and q8_0.gguf (512 MB) with a C++/ggml CLI; `fusealign_hub` ≥0.2.0 loads it by default.

**Why it matters:** forced alignment is the substrate for STT segmentation, subtitle timing and TTS training-data pipelines — and this is a competitive aligner shipping ggml/GGUF for local, offline use at well under half a gigabyte.

**Local inference:** q8_0 512 MB — runs on CPU or any GPU, no cloud dependency; pairs with local STT (whisperX-style pipelines).

Source:
- Zyphra/zyphra-fusealign-v2 — HF model card + README (read in full), created 2026-12-18 11:37 EST — https://huggingface.co/Zyphra/zyphra-fusealign-v2 (code: https://github.com/Zyphra/fusealign-multilingual; arxiv 2609.33650)

## AI hardware and silicon

**Lemire: Zen 6c (EPYC 9996) sustains 54 cache misses in flight — 29.5 GiB/s single-core vs Clearwater Forest's 11.8** — published 2026-12-18 (HN 09:12 EST).

Daniel Lemire measured AMD's Zen 6c on EPYC 9996 (256 cores, 600 W, 16×64 GB DDR5-8000): **54 memory misses in flight, 29.5 GiB/s, 109 ns latency** — roughly 20% above the AWS Zen 5 result (24.5 GiB/s), while Intel's Clearwater Forest Xeon 6990E+ manages 22 lanes at 11.8 GiB/s and 142 ns; AWS Graviton m9g.large: 19 lanes, 12.0 GiB/s, 96 ns. Source code is available; EPYC 9996 access credited to Erwan Velu.

**Why it matters:** single-core memory-level parallelism is the bottleneck for CPU-side inference — specifically MoE expert streaming where experts live in system RAM; the 12GB-GPU + 64GB-RAM recipe class above leans on exactly this.

**Local inference:** server CPUs for CPU-offload inference rigs (EPYC 9996 class); MLP/bandwidth directly scales expert-offload tok/s.

Source:
- Lemire, "With Zen 6, AMD remains the memory-level parallelism champion" — lemire.me, 2026-12-18; HN 50951729, 09:12 EST — https://lemire.me/blog/2026/12/18/with-zen-6-amd-remains-the-memory-level-parallelism-champion/

## Also noted

- HF in-window sweep: **830 new model repos** 08:19–12:47 EST (1000-record page spans 12:15:26Z–18:05:21Z, so the window is fully covered). Notable churn-tier clusters (all L≤2): ~10 Qwen4-35B-A3B spins (marcelo25 Basalt-Ampere 10:38, chleba breadwen NVFP4-basalt 10:14, SharkQuant Mako Speed/Pro EXL3-4.17bpw ×4 09:30–10:33, dfp-official oQ8e-ngram-mtp, thundron Megazord-Ultra-MLX, helloelwin ot-distill LoRA ×3, StrawberryLabs Cyber-NewDawn 08:19), Gemma-4-E2B/26B-A4B uncensored GGUF+MLX (Xylolabs 11:50–12:34), DSv4.1-Flash-1214 uncensored + REAP128-Coding-EXL3-3.28bpw (cglab 12:34), mradermacher i1 batch (SmolSwarm-9B 12:00, Sentinel-7B-Toolsv2 09:31, Evaryx-Vortex-Coder-7B, Liax-Kryos-1.1-35B-A3B), dwnw Ternary-Bonsai-2-9B LiteRT-LM port 10:39, merve Qwen3.6-35B-A3B dspark speculator GGUF 09:23, mlx-community Relic-Y2K-20B 4/5-bit 11:56–12:31.

## Just missed the window (first-time footnotes)

- **Google EmbeddingGemma for Biomedicine** — announced 2026-12-17 (blog.google post dated Dec 17; @googlegemma tweet decodes to Dec 17 12:00 EST — pre-window). Modular open embedding family on the Gemma 4 architecture: 270M text / 440M text+image / 740M unified (retaining a 300M audio encoder) checkpoints, 768-dim shared space, 8,192-token context; under 200 MB on-device via LiteRT-LM; supported in llama.cpp, Ollama, vLLM, SGLang and MLX; targets private/offline biomedical search plus agentic RAG with MedGemma 2. HF: google/embeddinggemma-biomed. https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/
- **Maincode Matilda-Quokka-1-40B** — HF repo created 2026-12-14 03:04Z, weights lastModified Dec 17 08:03 EST; coverage (sulat, vibehacker, aichatdaily, veriwire, The Neuron honorable mention) Dec 17–18 — all pre-window. 39.07B BF16 Apache-2.0 "retrofit transformer" joining two pretrained Qwen 27B models through a Relay linear map; Maincode claims an 88.1 average across 24 benchmarks (first of 13 open-weight models tested), SWE-bench Verified 73.8%, and ~8,800 GPU-hours on MI355X vs an estimated 2.1–5.1M to train from scratch; 16 shards / 78.25 GB; L227/D1,068. 40B dense → ~24 GB at Q4 (RTX 4090/5090 class). https://huggingface.co/Maincode/Matilda-Quokka-1-40B
- **China memory deals shrink** — The Information (2026-12-17, paywalled; syndicated via eastasiabrief "moved on Dec. 17, 2026", Seeking Alpha, Yahoo): Alibaba, ByteDance and Tencent are cutting multiyear memory-chip commitments with Samsung/SK Hynix and seeking lower prices, per four people — a demand-side signal for the AI memory supercycle this brief tracks.

## Coverage notes

- **Verified: 5 report units** (NemoChonk deployment recipes [new], NemoChonk ecosystem update [update on Dec 17 ledger], llama.cpp b13465 + stack wave [new], Zyphra FuseAlign v2 [new], Zen 6c MLP benchmark [new]) **plus 1 also-noted churn bundle and 3 first-time footnotes.** The update bundles four labeled milestones (vLLM #75326 merge, EXL3 ladder, 12GB GGUF, exlr8 dense) — counted once.
- **Ledger dedupe:** suppressed ~8 already-reported (NemoChonk/Mistral 5 launch + blog + two quant-wave entries Dec 17; 07:45-fire items huawei-2m-ai-chips, engine-wave-1218-am, 360-jepa, pixellm-10m, nemochonk-first-party-quants, ollama-v0.40.24-stable; llama.cpp b13418/b13432-35 tags Dec 17; Amazon Ergo Dec 1), ~6 out-of-scope re-surfaces from the 07:45 fire's list (Inkling Interaction, Perplexity local coding agent, Muse Video 2, Duplex 1, Astra privacy, Anthropic $100M biology — all re-covered in Dec 18 digests), and 1 footnote re-coverage (Relic-Y2K-20B — new MLX quants folded into the churn bundle, not re-footnoted).
- **Out-of-scope (considered, not itemized):** Anthropic Rattle (dependently-typed language + proof assistant; GitHub initial release Dec 17 = pre-window; HN 217p/150c in-window 11:15 EST — event date anchors), OpenAI GPT-Live-1.2 (closed cloud product; HN 199p in-window), NVIDIA Sirius Core GPU-accelerated DuckDB (GPU SQL analytics, not AI inference; HN surfaced 12:47:20 past wall; 1 point), Astra 6.3 "Robert Johnson" (closed-model research), Vercel AI Gateway "96% of US open-weight spend" analysis, CSIS China-AI webcast (policy).
- **Dead ends:** r/LocalLLaMA old.reddit JSON → 403 (standing two-strike); maincode.com research page → blocked ("private or internal network address") — used HF API + syndicated coverage instead; The Information → paywalled — used eastasiabrief syndication; Tensordyne "taped out" surfaced as fresh but the original announcement is 2026-06-15 (tensordyne.ai / EE Times / Forbes / IEEE Spectrum) — dropped as a freshness trap; HN river thin (53 in-window stories, 1 in-scope item).
- **Gap note:** MLX v0.33.0 tagged 2026-12-18 02:28:54 EST (prerelease=false; int8 NAX QMM path, JIT op fusion, CUDA grouped matmul) — pre-window for this fire and unlisted by the 07:45 fire ("zero new stable tags"); recorded here, not itemized.
- Sweeps: HF 1000-record page spans 2026-12-18 12:15:26Z–18:05:21Z → window fully covered, 830 in-window repos. GitHub: 8 repos, server-side since/until filtering with committer-date re-checks.