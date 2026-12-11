# AI Hardware & Local Models Brief — Catch-Up Retry: Fri Dec 11, 2026 (window Dec 10 17:45 → Dec 11 10:20 EST)

**Window:** 2026-12-10 17:45 EST → 2026-12-11 10:20 EST (previous fire → now). This edition is a **catch-up retry** of the failed 2026-12-11 07:45 slot; it covers the missed overnight window plus the morning gap through this fire. Deduped against the reported.md ledger — no item below repeats a prior disclosure.

**TL;DR**
- A precision-tiered 4-bit Qwen4-35B-A3B quant ("Golden-Qwen4") landed with a fully documented 8GB-VRAM launch stack — 60–80 tok/s on an 8GB laptop GPU, 262K context, native MTP spec-decode, SHA-256-sealed release manifest.
- OpenFace, a volunteer BitTorrent-v2 + WebSeed permanent archive for open-weight models with a drop-in `HF_ENDPOINT` mirror, hit the Hacker News front page (242 pts) — censorship-resistant weights distribution for the local-AI community.
- Pioupiou JEPA 1.8: a non-transformer, CPU-only JEPA model claims 94× faster and 80× less energy than Mistral 7B Q4_K_M at an equal 64.7/100 local benchmark index (author-measured, Apple M6 16GB).
- Microsoft released MoGe-3 pretrained weights (monocular depth / 3D geometry, ViT-G) under CC BY-NC-SA — a new open-weight vision release.
- Inference stacks kept moving: vLLM extended the NVFP4 KV cache to Ampere/Ada (SM80/SM86), SGLang landed core Day-0 Amazon Ergo support plus a training-free looped transformer, llama.cpp shipped b13159–b13171 (RISC-V RVV F16/F8_E4M3 dot products; Vulkan LIGHTNING_INDEXER without fp16) and native Cohere Transcribe 2.0 mtmd support.
- No verified in-window silicon/hardware launches — the hardware-adjacent candidates fell out-of-window or out-of-scope (see Coverage notes).

## AI hardware and silicon

No verified in-window hardware/silicon items this window. The nearest candidates were excluded: Phoronix's EPYC 9996 / 9686F 1P benchmark review published 2026-12-10 11:44 EST (~6h before window start); Open-IOV 1.0 (open-source clean-room NVIDIA vGPU virtualization running stock drivers in VMs with CUDA/vLLM) dated 2026-12-09 (Phoronix); and the Nvidia regional-cloud "supervised systems" / hardware-rentals cluster (The Register / Bloomberg / TrendForce, Dec 10–11), which is export-control/governance and out of scope for this brief. Details in Coverage notes.

## Model releases

**Microsoft MoGe-3 pretrained weights (ViT-G) — monocular depth / 3D geometry**
Event date: 2026-12-11 (Hugging Face repo created 02:53 UTC).
Microsoft published MoGe-3 pretrained weights for monocular geometry estimation (depth / 3D scene understanding), the ViT-G (largest) variant, hosted at `microsoft/moge-3-vitg`. Source code is MIT (DINOv2 modules Apache-2.0), but the **weights are CC BY-NC-SA 4.0 — non-commercial, share-alike** — and the card flags that training mixed in research-only datasets (Waymo Open Dataset, Argoverse 2, ARKitScenes, ScanNet++, SYNTHIA, Synscapes), so upstream dataset terms still apply. This is a new open-weight release in the 3D-vision niche rather than an LLM.
**Why it matters:** it extends the open-weight "geometry from a single image" line (MoGe → MoGe-2 → MoGe-3) with a frontier-scale ViT-G checkpoint from a major lab — useful for local 3D reconstruction, robotics, and photogrammetry pipelines that previously had to rent cloud depth APIs. The non-commercial license is the catch for commercial local deployment.
**Local inference:** runs on a single consumer GPU via the `microsoft/MoGe` repo (no special hardware); ViT-G is the heavyweight tier. Weights are non-commercial (CC BY-NC-SA), so this is for research/hobbyist local use, not production.
Source: microsoft/moge-3-vitg model card, Hugging Face, created 2026-12-11T02:53:07Z — https://huggingface.co/microsoft/moge-3-vitg

## Community spins and quantizations

**"Golden-Qwen4-35B-A3B-8GB-GGUF" — precision-tiered 4-bit Qwen4 for 8GB cards**
Event date: 2026-12-11 (HF repo created 04:09 UTC; 17 likes — the most-liked in-window GGUF).
Da7em shipped a calibrated 4.852 bpw / 21.77 GB quant of Qwen/Qwen4-35B-A3B (Apache-2.0 base, reported 2026-12-04) built to run out-of-the-box on **8 GB VRAM + 32 GB RAM + NVMe**. It keeps 424 dense/attention/SSM/Hyper-Connection tensors in Q8_0, embedding + late-layer edge experts in Q6_K, 12 tensors in Q5_K and 45 routed-MoE tensors in Q4_K, calibrated on an A100 80GB with a 774,144-token 10-language "Super-Imatrix." It bundles a custom 96,726-token MTP draft vocabulary, zero-friction Linux/Windows launchers, RAM conversation parking, and optional multimodal vision. On an RTX 4070 Laptop 8GB it sustained 60.8–79.5 tok/s decode (~1,874 tok/s prefill) through a 250K-token generation and a 178-turn / 180-tool-call agent session; head-to-head vs Unsloth UD-IQ4_XS it trades +8.5–11.1% decode speed for higher-precision tensor allocation and competitive multilingual PPL (all 95% CIs cross zero).
**Why it matters:** it's the most hardware-honest Qwen4 release yet — a documented, reproducible path to a 35B MoE on entry-level 8GB GPUs, with release evidence (SHA-256 manifest, benchmark logs) rarely seen in community quants. The Qwen4 n-gram/SSD-offload architecture (20B params streamed from RAM/NVMe) is exactly what makes this feasible on modest hardware.
**Local inference:** NVIDIA RTX 30/40 series ≥8GB VRAM (tested RTX 4070 Laptop 8GB) + ≥32GB RAM + ≥40GB NVMe; 262K NVFP4 context; native MTP spec-decode. Comfortably inside RTX 5060 Ti 16GB class (this brief's reference hardware).
Source: Da7em/Golden-Qwen4-35B-A3B-8GB-GGUF model card, Hugging Face, created 2026-12-11T04:09:30Z — https://huggingface.co/Da7em/Golden-Qwen4-35B-A3B-8GB-GGUF

**OpenFace — permanent, censorship-resistant archive for open-weight models**
Event date: surfaced on Hacker News 2026-12-11 08:57 UTC (242 pts, 63 comments); site live.
OpenFace is a volunteer, MIT-licensed archival/distribution project for open-source AI models and datasets: deterministic BitTorrent v2 swarms + HTTP WebSeeds + a drop-in `HF_ENDPOINT`-compatible mirror, with **zero central model storage** (only kilobyte-scale manifests and .torrent metadata). Every 16 KiB block is SHA-256 Merkle-verified against upstream commits and signed with Ed25519 witness keys. Contributors run a Docker auto-seeder under a disk budget, seed existing HF caches zero-copy, or run zero-disk "witness workers" that hash in RAM. The catalog can be mirrored on a ~$25–50/mo VPS.
**Why it matters:** open-weight availability is the local-AI community's single point of failure (one hub, one CDN). A forkable, P2P, integrity-verified archive is a structural resilience play — and the `HF_ENDPOINT` drop-in means existing local tools can pull archived weights without code changes.
**Local inference:** infrastructure, not a model — runs anywhere (Docker seeder/mirror, no GPU required); the ~250GB-budget example seeder fits a homelab NAS or spare desktop. Directly complements local stacks by guaranteeing weights stay reachable.
Sources: OpenFace site, fetched 2026-12-11 — https://openface.co/ ; Hacker News item 50850418, 2026-12-11T08:57Z (242 pts) — https://news.ycombinator.com/item?id=50850418

**Pioupiou JEPA 1.8 — non-transformer, CPU-only JEPA model**
Event date: 2026-12-11 (HF repo created 00:09 UTC; Show HN 09:17 UTC).
RicuCui released Pioupiou JEPA 1.8, a 2B-parameter JEPA model that predicts the *meaning* of a request rather than the next token — **no transformer, no attention, no next-token prediction**. It runs CPU-only (no GPU, no network) via a provided Rust engine; the .gguf files are just a weight container (`general.architecture = "pioupiou-jepa"`), so llama.cpp/Ollama/LM Studio/vLLM cannot run it. Weights are 1.93 GB (CC BY-NC 4.0), code PolyForm Noncommercial. On the benchmark-ai-local public set (1,700 questions, network off, Apple M6 16GB) it scored 64.7/100 vs Mistral 7B Instruct Q4_K_M (llama.cpp, Metal) at 64.4/100 — author-measured 94× faster (56s vs 5,284s) and 80× less energy (0.38 J vs 30.6 J per question), 9-of-10 answers under 0.13s, 2.5 GB peak memory.
**Why it matters:** it's a concrete, measured counterexample to "you need a transformer for usable local language AI" — a genuinely different architecture hitting parity on a general benchmark while sipping power, aimed at French↔English sovereign/offline use. Caveats: author-reported, French↔English only, and it needs a custom Rust engine (not the llama.cpp ecosystem), so it won't slot into existing local stacks.
**Local inference:** CPU-only, no GPU, ~2.5GB peak RAM — runs on any x86/ARM machine with Rust (tested Apple M6 16GB). French↔English; non-commercial license.
Sources: Ricuicui/pioupiou-jepa-1.8 model card, Hugging Face, created 2026-12-11T00:09:26Z — https://huggingface.co/Ricuicui/pioupiou-jepa-1.8 ; Show HN item 50850581, 2026-12-11T09:17Z — https://news.ycombinator.com/item?id=50850581

**vk-evolve — community Vulkan shader tuning for llama.cpp / whisper.cpp on AMD & Intel**
Event date: Show HN 2026-12-11 10:02 UTC.
AccursedGalaxy published vk-evolve: profiling notes, standalone `git apply` shader patches, and a diagnostics CLI for ggml-vulkan on AMD Radeon / Intel Arc / handheld GPUs, intended for upstream (PR #34153 referenced). Measured on one RX 6800 XT (Mesa RADV): Flash-Attention wave32 scalar patches give pp8192 +18–19%; quantized prefill `mul_mmq` tiles +11–14%; MoE prefill +5–8%; decode (tg128) +5–6% on Q4_K_M/Q4_0. whisper.cpp fused NORM_MUL_ADD cuts base.en bench time 14.1%. Includes RDNA2/RDNA3/Arc/APU guides and a community benchmark-submission channel.
**Why it matters:** consumer AMD/Intel Vulkan is exactly where local inference lives, and single-GPU-measured, upstream-bound shader patches are the kind of concrete win the community can actually apply. Author-reported and single-card so far — the submission channel is how it gets validated on other GPUs.
**Local inference:** AMD RDNA2/3 (RX 6600–7900 XTX), Intel Arc (A770/B580), AMD APUs (780M/890M/Strix Halo), handhelds (Steam Deck); llama.cpp + whisper.cpp Vulkan backends.
Sources: vk-evolve site, fetched 2026-12-11 — https://accursedgalaxy.github.io/vk-evolve/ ; Show HN item 50850890, 2026-12-11T10:02Z — https://news.ycombinator.com/item?id=50850890

**In-window quantization wave (roundup) — 382 GGUF repos, full HF coverage**
Event dates: 2026-12-10 22:45 UTC → 2026-12-11 15:20 UTC (exhaustive HF createdAt sweep; 2,693 in-window records, 382 GGUF repos).
The Qwen4-35B-A3B ecosystem kept compounding (base reported 2026-12-04): new tiers include Tiiny Q4_0-QAT (pure quantization-aware-training Q4_0), ciruai "Ciru-CROWN" (AMD Strix Halo / gfx1151 / loom / DFlash2), Kriicky ATX 24GB llamAmpere 3090, Gabt123 Huihui-abliterated IQ3_XXS NInfer-V3 3090, prabanta-dev UD-IQ1_M Janas (CPU/Janas), Inferoid UD-IQ2_M (Apple Silicon), and DavidAU "Heavy Deckard UNCENSORED Turbo Brilliance 2.0." Also in-window: a ZAYA1.5-8B-Diffusion GGUF wave (mradermacher / prithivMLmods / AtomicChat — base was noted 2026-12-10 as out-of-window), audio-cpp's LongCat-AudioDiT2-GGUF local TTS (Meituan, MIT, 504 dl), a Turkish BİLGEM Bilge-9B wave (multiple GGUF + OpenVINO + MLX tiers, with llama.cpp adding the Bilge pre-tokenizer in-window — see inference-software below), alfonsomartin Qwen3.5-9B-AppSec-v2.1 (645 dl), and mradermacher's DeepSeek-V4.1-Flash-1017-Distill-Qwen-9B-Abliterated (463 dl).
**Why it matters:** the volume (382 GGUF repos in ~16.5h) shows the open-weight ecosystem's quantization layer is now self-sustaining — every notable base immediately spawns hardware-specific tiers (8GB, 24GB, Strix Halo, CPU/Janas, Apple Silicon). Golden-Qwen4 above is the standout of the wave.
**Local inference:** tiers span 8GB VRAM (Golden-Qwen4), 24GB (ATX/llamAmpere), AMD Strix Halo gfx1151, Apple Silicon MLX, and CPU-only Janas — covering essentially the whole local hardware spectrum.
Source: Hugging Face createdAt sweep (exhaustive, full window coverage), 2026-12-10T22:45Z → 2026-12-11T15:20Z — https://huggingface.co/models?sort=createdAt

## Inference software and benchmarks

**llama.cpp — b13159–b13171 + Cohere Transcribe 2.0 mtmd + Bilge pre-tokenizer**
Event dates: 2026-12-11 (releases b13159 05:25 UTC, b13170 05:58 UTC, b13171 06:49 UTC; 8 in-window commits).
llama.cpp shipped three builds plus a steady commit stream: b13159 adds RISC-V RVV dot products for F16 and F8_E4M3 (#33440); b13170 fixes RPC running custom ops on the server (#34302); b13171 enables Vulkan LIGHTNING_INDEXER on devices without fp16 (#33937). Notable merges: native **Cohere Transcribe 2.0 mtmd support** (#34034, 09:12 UTC), a **Bilge pre-tokenizer** for the Turkish BİLGEM model (#34408, 15:11 UTC), Vulkan RMS_NORM_MUL_ROPE write-over-norm (#34092), an OpenCL q4_K gate/up GLU overlap fix (#34337), and server `/models/unload?wait=1` (#34351).
**Why it matters:** the Cohere Transcribe merge plus ggml-org's first-party GGUFs (below) makes a top open-weight ASR model first-class in llama.cpp; the RVV and non-fp16 Vulkan work broadens llama.cpp's reach to RISC-V CPUs and older/lower-precision GPUs.
**Local inference:** general-purpose — CUDA/ROCm/Vulkan/Metal/Hexagon/RISC-V; the b13171 Vulkan change specifically helps GPUs lacking fp16.
Sources: ggml-org/llama.cpp releases + commits (GitHub API, 2026-12-11) — https://github.com/ggml-org/llama.cpp/releases ; commit 7bc9394 (#34034) — https://github.com/ggml-org/llama.cpp/commit/7bc9394

**Cohere Transcribe 2.0 — first-party ggml-org GGUFs (update on previously reported)**
Event dates: 2026-12-11 (ggml-org/cohere-transcribe-2.0-GGUF 09:28 UTC, -nano 09:27 UTC; llama.cpp mtmd support merged 09:12 UTC).
Update on the Cohere Transcribe 2.0 local-ASR line (community GGUFs reported 2026-12-08): the official **ggml-org** org published first-party GGUF quantizations of Cohere Transcribe 2.0 and the nano variant (Apache-2.0), and llama.cpp merged native mtmd support (#34034) the same morning — so a top open-weight ASR model now runs first-party in llama.cpp without third-party conversions.
**Why it matters:** first-party quantization + engine support is the signal that an ASR model has crossed into mainstream local-inference tooling; it also means reproducible, org-maintained weights rather than community re-ups.
**Local inference:** runs via llama.cpp mtmd on CPU/GPU; Cohere Transcribe 2.0 (and nano) ASR, Apache-2.0.
Sources: ggml-org/cohere-transcribe-2.0-GGUF + -nano, Hugging Face, created 2026-12-11T09:27–09:28Z — https://huggingface.co/ggml-org/cohere-transcribe-2.0-GGUF ; llama.cpp #34034 — https://github.com/ggml-org/llama.cpp/pull/34034

**vLLM — 48-commit wave; NVFP4 KV cache extended to Ampere/Ada**
Event dates: 2026-12-10 23:07 UTC → 2026-12-11 14:55 UTC (48 in-window commits).
Highlights: **Qwen4Exp NVFP4 KV cache enabled on SM80/SM86** (#73459) — extending NVFP4 KV beyond Blackwell to Ampere (A100/RTX 30) and Ada (RTX 3090/4090); Ergo specialized decode for several requests (#73069) + specialized global decode attention (#72980) + online MXFP8 shared-expert fused into MegaMoE (#73564); cooperative TopK tuning for SM100/SM90 8-CTA clusters (#70394); ModelOpt W8A16_FP8 (FP8 weights, 16-bit activations) (#71875); Qwen3 DFlash/DSpark draft QK-norm/RoPE/KV-write fusion (#72349); HY4 Flash async Engram prefetch (#70039); ROCm GeluAndMul(tanh)+per-token-FP8 fusion (#70311); plus a large Rust-frontend parity batch.
**Why it matters:** the SM80/86 NVFP4 KV change is a hardware-fit milestone — it brings Blackwell-era KV compression to the very Ampere/Ada cards that dominate homelab and budget local rigs, directly affecting what runs where.
**Local inference:** SM80 (A100/RTX 30) / SM86 (RTX 3090/4090) now get NVFP4 KV for Qwen4Exp; general CUDA/ROCm/XPU serving.
Source: vllm-project/vllm commits (GitHub API, 2026-12-10/11), #73459 — https://github.com/vllm-project/vllm/pull/73459

**SGLang — 99-commit wave; core Day-0 Amazon Ergo + training-free looped transformer**
Event dates: 2026-12-10 22:45 UTC → 2026-12-11 14:56 UTC (99 in-window commits).
Highlights: **core Day-0 support for Amazon Ergo** (#54692, 09:41 UTC — an update on the Dec-1 Ergo entry, deepening the earlier cookbook into core model support); a **training-free looped transformer** layer (#54222); **Ideogram 4.6 diffusion support** (#56757, an update on the Dec-9 Ideogram base); Torch 2.15 + CUDA 13.4 upgrade (#51372); SM120 FlashInfer "cake" MegaMoE prefill for DeepSeek-V4-Flash (#44359); inkling2 SM90 grouped-prefill + compact-decode MoE kernels (#55606); Ascend NPU DSpark DeepSeek-V4.1 compact verify (#52849); Mooncake Elastic EP scale-up (#47859); kimi-k3 fused all-reduce default on SM107 (#55534); and a rust-server hardening batch.
**Why it matters:** SGLang is absorbing the newest architectures (Ergo, looped transformers, Ideogram diffusion) fastest, and the Torch 2.15/CUDA 13.4 bump keeps it current; the SM120 MegaMoE and SM107 work targets Blackwell-class serving.
**Local inference:** NVIDIA SM90/SM107/SM120, AMD gfx950, Ascend NPU, Intel Xeon CI — broad accelerator coverage.
Source: sgl-project/sglang commits (GitHub API, 2026-12-10/11), #54692 — https://github.com/sgl-project/sglang/pull/54692

**TensorRT-LLM — 46-commit wave; engine-v1 serving stack + Rubin prep**
Event dates: 2026-12-10 23:xx UTC → 2026-12-11 14:47 UTC (46 in-window commits).
Highlights: trtllm-serve router skeleton with /health, /version, /v1/models moved into ops.system (#21448); OpenEngine gRPC server with remote trtllm.engine.v1 engines (#23764); closing engine.v1 strict ZeroMQ wire gaps (#22687-series); DeepSeek-V4.1 modeling_v2 multimodal + bounded replay as default target (#23500); MiniMax-M3.1-Flash Rubin (SM107) runtime optimizations mass-merge (#22263); MegaMoE lossless SM103 mainloop/FC2 + NVLink barrier V5/V6 port (#23310); System One + OpenAI Decisions text APIs served (#22954); Qwen4-35B-A3B routed-expert preset added to bench_moe (#23775); tie-heavy GVR top-K decode speedup (#23371).
**Why it matters:** NVIDIA is hardening the engine-v1 serving architecture and pre-positioning Rubin (SM107) optimizations, while folding in the newest open-weight MoE targets (DSv4.1, MiniMax-M3.1, Qwen4).
**Local inference:** NVIDIA GPU serving (Ampere→Rubin); the Rubin SM107 work is forward-looking datacenter, but the MoE/Qwen4 presets validate on consumer Blackwell.
Source: NVIDIA/TensorRT-LLM commits (GitHub API, 2026-12-11), #23500 — https://github.com/NVIDIA/TensorRT-LLM/pull/23500

**Also noted — Ollama + ComfyUI minor in-window work**
Ollama: mlxrunner batched speculative-decoding speedup (#20344) and MLX unused-disk-cache expiry (#20323), both 2026-12-10 ~23:4x UTC (Apple Silicon); no release tag in-window. ComfyUI: CUDA graphs for LTXAV / Qwen Image 2.1 / Krea2 (#17964, 2026-12-11 02:09 UTC) and a PH3 image regression fix (#18368); no release tag in-window.
**Local inference:** Ollama MLX = Apple Silicon; ComfyUI CUDA graphs = consumer NVIDIA video/image generation.
Sources: ollama/ollama + comfyanonymous/ComfyUI commits (GitHub API, 2026-12-10/11).

## Just missed the window

- **AMD ROCm — "Analyzing Speculative Draft Models with UltraQuant on AMD Instinct MI355X: MTP, DSpark, and DFlash2"** (rocm.blogs.amd.com). A 4-bit UltraQuant KV-cache study on MI355X/gfx950 serving Qwen3.8-27B: at high concurrency UQ beats FP8 for all three spec-decode methods (MTP +26.6%/+46.5% at C=32/40, DSpark +15.5%/+56.8%, DFlash2 +5.9%/+19.7%), holds 6.1–6.3M KV tokens vs 3.8–3.9M for FP8, with accuracy within noise. Published 2026-12-10 (rocm-blogs commit 19:19 UTC = 14:19 EST, ~3.4h before this window opened). Footnoted once. — https://rocm.blogs.amd.com/software-tools-optimization/spec-decode-ultraquant/README.html
- **FM-Pochi-32B — "first fully open IMO-medalist LLM"** (arXiv 2612.17241). A fully-open 32B model (weights + training data + code + intermediate checkpoints) on Olmo-3.1-32B-Think that scored 21/42 on IMO 2026 problems (equivalent of a Bronze medal under expert assessment; 28/42 on IMO 2025 = Silver). Submitted 2026-12-10 18:21 UTC = 13:21 EST, ~4.4h before this window opened; surfaced on HN in-window at 1 pt. Footnoted once. — https://arxiv.org/abs/2612.17241

## Coverage notes

- **Verified count:** 12 report units (1 model release, 4 community/ecosystem items incl. the quant-wave roundup, 6 inference-software items incl. 1 update + 1 also-noted bundle) + 2 one-time "just missed" footnotes. Counting unit = underlying event, not headings.
- **Ledger dedupe count:** ~12 candidates suppressed as already-reported / out-of-window / out-of-scope — Samsung DRAM +20% Q4 (reported 2026-12-07), Fujitsu PHOTON 10× re-coverage (reported 2026-12-04), Tom's "Qwen 4 offloads 20B params to SSD/RAM" re-coverage (Qwen4 base reported 2026-12-04), Phoronix EPYC 9996/9686F 1P benchmarks (published 2026-12-10 11:44 EST, out-of-window), Open-IOV 1.0 (2026-12-09, out-of-window), Nvidia regional-cloud/supervised-systems/hardware-rentals cluster (export-control/governance, out-of-scope; excluded on 2026-12-10 fire as "FT rental"), TRACE Act / open-weight KYC / Amodei cluster (policy/regulation, out-of-scope), TensorFlow maintenance-mode (framework news, out-of-scope), MiniMax M4 cryptography-restriction (closed-model safety news, FT/Bloomberg paywalled, out-of-scope), Qwen4 base + ecosystem continuation (folded into roundup/updates, not re-listed), Ergo/Ideogram/Cohere bases (framed as updates), AMD Ryzen AI Halo blog (2026-10-12, out-of-window), and the quesma quantization-knowledge study (2026-08-03, out-of-window).
- **Dead ends / index status:** r/LocalLLaMA both lanes dead (403 / captcha-blocked); VideoCardz feed not reachable this run; HN river was thin on local-AI beyond the footnotes (dominated by governance/policy clusters); Techmeme all-NVIDIA-governance; web_search backend ~30–40% fail (DDGS no-results on several queries); HF createdAt sweep was **exhaustive** this run (full window coverage, 2,693 in-window records — unlike prior partial-cap runs); GitHub commit payloads under the 40k cap. FT and Bloomberg paywalled (MiniMax M4 item not fully readable).
- **No new base-weight flagship and no in-window silicon launch** this window; the edition is community-quant + inference-software heavy.
- Audio disabled fleet-wide (--no-audio); no mp3 rendered or attached.
