# AI Hardware & Local Models Brief — 2026-12-31 07:45 EST

Window: **2026-12-30 20:33 EST → 2026-12-31 07:46 EST** — previous completed catch-up fire → helper-verified now. New items only; original disclosure dates and the `reported.md` ledger govern.

## TL;DR

- **Lead — llama.cpp #35859 / b13851:** Intel Xe2 Vulkan matrix-vector optimization raises the author's Arc Pro B70 `gpt-oss-20b MXFP4` tg128 result from **101.1 to 140.1 tok/s (+38.6%)**; Qwen4 gains only 1.1% and Qwen3.8 is unchanged.
- **Agnes 3.1 Flash and Pro weights are uploaded.** Flash is Apache-2.0; Pro uses the Qwen Community License 1.0. The cards' GPU/host-memory requirements rule out a 16 GB RTX or single DGX Spark deployment.
- **Apple Silicon gets two new local-fit quantization lines:** NetProjects' Qwen3.8 LayerFit 3-bit/4-bit builds and studio-rizi's Sekhmet MLX BF16/oQ6e/oQ4e packages. Both preserve vision/MTP components and have explicit memory caveats.
- **SGLang adds hardware-specific inference paths:** opt-in GLM-5.3-Flash MoE fusion for AMD gfx950/MI355X and bit-exact Blackwell MXFP4 dequantization on B200.
- **Also new:** a Cable Matters RTL8159 USB-C 10GbE adapter review for homelab connectivity, plus Unsloth Qwen4 context/prompt-read changes for 12 GB NVIDIA and 32 GB Radeon systems.

## AI hardware and silicon

**Cable Matters model 201496 brings a Realtek RTL8159 USB-C 10GbE adapter to homelab networking**

Event date: **2026-12-31 04:16:44 UTC (2026-12-30 23:16:44 EST)**; ServeTheHome's RSS and JSON-LD carry that exact publication time even though the page byline says December 30.

ServeTheHome identifies a compact aluminum adapter (67 × 27 × 17 mm) based on Realtek's RTL8159, a USB 3 Gen 2×2 10GBASE-T controller. It negotiates 10, 5, 2.5 GbE and lower rates, has an integrated approximately 15 cm USB-C pigtail, and supports Windows, macOS, Linux and iOS; Android lacks a Realtek driver. The fetched review does not provide a price or throughput benchmark, so no price/performance figure is inferred.

**Why it matters:** this is a low-profile way to add 10GbE to a local inference workstation, cluster node or storage link, but it is connectivity hardware rather than an AI accelerator.

**Local inference:** homelab/cluster networking; no GPU VRAM or model-runtime requirement. Linux support is explicitly stated.

Source: ServeTheHome, “Cable Matters USB-C to 10 Gigabit Ethernet Adapter Review,” published 2026-12-31T04:16:44Z — https://www.servethehome.com/cable-matters-usb-c-to-10-gigabit-ethernet-adapter-review/  
Source: ServeTheHome RSS, same `pubDate` 2026-12-31T04:16:44Z — https://www.servethehome.com/feed/

## Model releases

**Update on previously reported Agnes line: Agnes 3.1 Flash and Pro open weights**

Event date: **2026-12-31 04:49:16 EST / 04:50:00 EST** (HF `createdAt` 09:49:16Z / 09:50:00Z). This is an update on ledger entry `2026-11-15 | HF/Agnes-AI | Agnes-2.5-Pro-Theta`, not a re-report of that earlier release.

The API lists a 37-shard, 127.245 GB BF16 Flash artifact (63.622B total parameters; approximately 42B active language MoE plus host n-gram, MTP and vision components) and a 139-shard, 396.261 GB Pro artifact (198.13B total; approximately 147B active plus host n-gram and vision). Flash's LICENSE is Apache-2.0; Pro's LICENSE is **Qwen Community License 1.0**, not Apache-2.0. The cards claim 1M context and vendor DeepSWE scores of 73.45 (Flash) and 79.6 (Pro), but those are author-reported and have not been independently rerun.

**Why it matters:** the new weights and the Pro license are materially different from the previously reported Agnes 2.5 line, but both require substantial memory and custom runtime code. An independent write-up also discusses Qwen-derived weights and the license relationship; it is corroboration, not a substitute for the primary LICENSE files.

**Local inference:** Flash's card targets about **84 GB GPU before KV plus 41 GB host RAM** (roughly 2×80 GB or 1×180 GB); Pro targets about **345 GB GPU plus 100 GB host RAM** (roughly 8×80 GB or 4×180 GB). Pro is not a single 128 GB DGX Spark fit, and Flash is not a recommended single-Spark deployment without custom host-offload validation; neither is a 16 GB RTX 5060 Ti fit, and no GGUF is included at launch.

Source: Agnes-AI, “Agnes 3.1 Flash,” HF `createdAt` 2026-12-31T09:49:16Z — https://huggingface.co/Agnes-AI/Agnes-3.1-Flash and https://huggingface.co/api/models/Agnes-AI/Agnes-3.1-Flash  
Source: Agnes-AI, “Agnes 3.1 Pro,” HF `createdAt` 2026-12-31T09:50:00Z — https://huggingface.co/Agnes-AI/Agnes-3.1-Pro and https://huggingface.co/api/models/Agnes-AI/Agnes-3.1-Pro  
Source: Agnes-AI LICENSE files, fetched 2026-12-31 — https://huggingface.co/Agnes-AI/Agnes-3.1-Flash/raw/main/LICENSE and https://huggingface.co/Agnes-AI/Agnes-3.1-Pro/raw/main/LICENSE  
Source: Pasquale Pillitteri, “Agnes 3.1 Pro launches with open weights and Flash,” 2026-12-31 (independent secondary analysis; date only) — https://pasqualepillitteri.it/en/news/50990/agnes-3-1-pro-flash-open-weights

## Community spins and quantizations

**Update on previously reported Muse-Glimmer-1.5-30B: 1.93-bit EXL3 Basalt pack for 8 GB laptops**

Event date: **2026-12-31 00:56:19 EST** (HF `createdAt` 05:56:19Z). This extends the previously reported Muse-Glimmer line.

Yash456k's single `.basalt` pack is 9.661 GiB with SC-QAD 1.93-bit-per-weight and a 439 MiB DFlash2 draft. The card targets 8 GB VRAM plus 16 GB system RAM on RTX 40-series laptops and reports an RTX 4060 Laptop 8 GB run at 98.9 tok/s for fresh Python, 39.3 tok/s for chat, 191.6/172 file edits, and exact 256K NIAH retrieval. These are author-measured results with the required custom `Basalt-Ada` engine, not stock llama.cpp numbers.

**Why it matters:** it is a concrete low-VRAM local inference option, but the engine dependency and small author benchmark set mean quality and throughput still need independent validation.

**Local inference:** RTX 4060 Laptop 8 GB / RTX 40-series 8 GB VRAM + 16 GB RAM class; not an RTX 5060 Ti benchmark.

Source: yash456k, “Muse-Glimmer-1.5-30B-EXL3-1.93bpw-Basalt,” HF `createdAt` 2026-12-31T05:56:19Z — https://huggingface.co/yash456k/Muse-Glimmer-1.5-30B-EXL3-1.93bpw-Basalt and https://huggingface.co/api/models/yash456k/Muse-Glimmer-1.5-30B-EXL3-1.93bpw-Basalt

**Update on the LayerFit TCQ family: Qwen3.8-27B MLX 3-bit and 4-bit builds**

Event date: **2026-12-30 20:37:55 EST / 20:44:24 EST** (HF `createdAt` 01:37:55Z / 01:44:24Z). This is an update on the previously reported LayerFit family, including the 2.5-bit Qwen3.8 build in the 2026-12-30 ledger.

The two Apache-2.0 builds download as 11.7 GB (3-bit; 10.05 GiB text) and 14.8 GB (4-bit; 12.88 GiB text), averaging 3.21 and 4.11 bits per weight. NetProjects reports KL 0.0359/0.0126, same-next-token agreement 91.4%/94.3%, GSM8K 193/200 versus 190/200, and 15.3/18.3 GB peak memory at a 4,096-token prompt. On an M5 Max 128 GB, the cards report 36–37 versus 34 tok/s decode and 452–677 versus 456–715 prompt tok/s; these are community measurements, not QuantMark verification.

**Why it matters:** the new tiers make a fidelity/memory choice explicit for Apple Silicon, but the decoder is included in the repo and requires `mlx-tcq`, MLX-VLM with remote code, or oMLX.

**Local inference:** 3-bit targets Apple Silicon with **24 GB or more** unified memory; 4-bit recommends **32 GB or more**. The 18.3 GB 4-bit peak already exceeds a 16 GB machine before all runtime overhead.

Source: netprojects, “Qwen3.8-27B for Apple Silicon (MLX, 3-bit LayerFit TCQ),” HF `createdAt` 2026-12-31T01:37:55Z — https://huggingface.co/netprojects/Qwen3.8-27B-LayerFit-TCQ-MLX-3bit and https://huggingface.co/api/models/netprojects/Qwen3.8-27B-LayerFit-TCQ-MLX-3bit  
Source: netprojects, “Qwen3.8-27B for Apple Silicon (MLX, 4-bit LayerFit TCQ),” HF `createdAt` 2026-12-31T01:44:24Z — https://huggingface.co/netprojects/Qwen3.8-27B-LayerFit-TCQ-MLX-4bit and https://huggingface.co/api/models/netprojects/Qwen3.8-27B-LayerFit-TCQ-MLX-4bit

**New in-window Sekhmet MLX/oMLX packages; the base GGUF predates the window**

Event date: **2026-12-31 00:22:05–00:22:07 EST** for the BF16/oQ6e/oQ4e repositories (HF `createdAt` 05:22:05–07Z). The upstream `ragilispec/Sekhmet-0.4-beta-Code-GGUF` was created **2026-12-29 02:21:48Z**, so only the in-window MLX/oMLX packaging phase is counted.

The BF16 reproduction is 19.306 GB; oQ6e is approximately 8.1 GiB and oQ4e approximately 6.1 GiB, with vision and MTP preserved. The cards describe oMLX v0.8.9 quantization and an imatrix report; the MLX cards label the base MIT but link an upstream Ornith OpenFrontier beta notice, so the included LICENSE should be checked before commercial redistribution.

**Why it matters:** these are useful coding/vision local formats at roughly 6–8 GB, but the base weights are not new and no independent quality benchmark was supplied in the fetched cards.

**Local inference:** Apple Silicon MLX/MLX-VLM/oMLX; the 4-bit/6-bit packages are potentially 16 GB-class weight footprints, but vision, MTP and KV headroom make 24–32 GB the safer target.

Source: ragilispec, “Sekhmet-0.4-beta-Code-GGUF,” base API `createdAt` 2026-12-29T02:21:48Z (pre-window) — https://huggingface.co/api/models/ragilispec/Sekhmet-0.4-beta-Code-GGUF  
Source: studio-rizi, BF16/oQ6e/oQ4e packages, HF `createdAt` 2026-12-31T05:22:05–07Z — https://huggingface.co/api/models/studio-rizi/Sekhmet-0.4-beta-Code-VL-BF16, https://huggingface.co/api/models/studio-rizi/Sekhmet-0.4-beta-Code-VL-oQ6e-mtp, and https://huggingface.co/api/models/studio-rizi/Sekhmet-0.4-beta-Code-VL-oQ4e-mtp

## Inference software and benchmarks

**Lead: llama.cpp adds Intel Xe2 Vulkan matrix-vector optimization in b13851**

Event date: **PR #35859 merged 2026-12-31 05:46:41 UTC (00:46:41 EST); b13851 published 06:36:22 UTC (01:36:22 EST).**

The PR replaces the Intel Xe2 matrix-vector path with a format-specialized Vulkan implementation. On an Intel Arc Pro B70, the author's llama-bench tg128 result for `gpt-oss-20b MXFP4` rises from **101.1 to 140.1 tok/s (+38.6%)**; Qwen4-35B-A3B Q4_K_M rises only 82.3 → 83.2 tok/s (+1.1%), and Qwen3.8-27B Q4_K_M remains 27.2 tok/s. The MXFP4 n=1 kernel falls from 226.3 to 78.8 μs (−65.2%), while NVFP4 n=1 falls 103.1 → 83.0 μs (−19.5%).

**Why it matters:** this is a meaningful Intel Arc optimization, but the large gain is format- and workload-dependent rather than a universal speedup. It also extends the previously reported Intel Xe2 optimization line rather than changing RTX CUDA support.

**Local inference:** Intel Arc Pro B70/B580 Xe2 with Vulkan/Mesa; not an RTX 5060 Ti result.

Source: llama.cpp PR #35859, merged 2026-12-31T05:46:41Z — https://github.com/ggml-org/llama.cpp/pull/35859 and https://api.github.com/repos/ggml-org/llama.cpp/pulls/35859  
Source: llama.cpp b13851 release, published 2026-12-31T06:36:22Z — https://github.com/ggml-org/llama.cpp/releases/tag/b13851

**SGLang adds opt-in GLM-5.3-Flash MoE fusion for AMD gfx950/MI355X**

Event date: **PR #61415 merged 2026-12-31 08:30:14 UTC (03:30:14 EST).**

The PR adds a one-launch MoE front and striped shared-expert path for GLM-5.3-Flash FP8 on MI355X TP4/EP4, behind default-off flags. The author reports P50 end-to-end output at **248 → 293.9 tok/s/user (+18.5%) at c1**, with +18.3% at c2 and +16.6% at c8; the M=1 kernel drops from 86.6 to 49.1 μs (1.76×), and GSM8K moves from 0.9682 to 0.9727.

**Why it matters:** it reduces launch overhead for a specific AMD datacenter recipe, but requires MI355X/gfx950 and the opt-in configuration; it is not a consumer-GPU claim.

**Local inference:** AMD MI355X TP4/EP4 (gfx950), GLM-5.3-Flash FP8; datacenter-scale rather than a homelab GPU.

Source: SGLang PR #61415, merged 2026-12-31T08:30:14Z — https://github.com/sgl-project/sglang/pull/61415 and https://api.github.com/repos/sgl-project/sglang/pulls/61415

**SGLang Blackwell MXFP4 dequantization becomes bit-exact with native PTX and wider stores**

Event date: **PR #63408 merged 2026-12-31 09:29:36 UTC (04:29:36 EST).**

The PR uses Blackwell `e2m1x2` PTX and coalesced 256-bit stores, with author-tested bit-exact output on B200. Reported kernel speedups span **1.40–1.76×** across shapes; one 2048 × 4096 case improves from 7.13 to 4.06 μs (1.757×).

**Why it matters:** it improves a quantization kernel on Blackwell, but the evidence is a B200 kernel benchmark, not an end-to-end tokens/sec claim for a consumer card.

**Local inference:** NVIDIA B200/Blackwell; SM120/SM100 applicability is not established by this PR's measurements.

Source: SGLang PR #63408, merged 2026-12-31T09:29:36Z — https://github.com/sgl-project/sglang/pull/63408 and https://api.github.com/repos/sgl-project/sglang/pulls/63408

**Unsloth raises Qwen4 Auto context to 131,072 tokens on 12 GB NVIDIA cards**

Event date: **PR #28983 merged 2026-12-31 10:25:00 UTC (05:25:00 EST).**

The PR changes the existing llama.cpp switches so 12 GB NVIDIA cards can select up to 131,072 tokens instead of 32,768 with 48 GB+ system RAM. On an RTX 3060 12 GB, short-chat speed is effectively unchanged (90.4 → 90.1 and 99.0 → 98.8 tok/s in the author's two runs), and a 98K-token chat fits at about 73 tok/s. Windows support is planned, not measured in this PR.

**Why it matters:** it makes longer local Qwen4 contexts more practical on small NVIDIA cards without changing weights, but the memory and speed claims are hardware- and OS-specific.

**Local inference:** RTX 3060 12 GB Linux / 12 GB NVIDIA class with sufficient host RAM; not directly tested on an RTX 5060 Ti 16 GB.

Source: Unsloth PR #28983, merged 2026-12-31T10:25:00Z — https://github.com/unslothai/unsloth/pull/28983 and https://api.github.com/repos/unslothai/unsloth/pulls/28983

**Update on the Qwen4/Radeon prompt-read line: R9700 32 GB gains about 1.25–1.26×**

Event date: **PR #28966 merged 2026-12-31 09:40:09 UTC (04:40:09 EST).** This updates the previously reported Unsloth Qwen4 prompt-read work (including the 2026-12-30 PR-28544+28555 and PR-28813 ledger entries).

The PR improves long-prompt reads on a Radeon R9700 32 GB under ROCm: 8K prompts rise from 4,863 to 6,139 tok/s and 32K from 4,485 to 5,623 tok/s, with smaller decode tradeoffs. The change preserves manual settings and is a performance/memory-layout update rather than a new model.

**Why it matters:** it gives Radeon users a concrete long-context prefill improvement, but the result is Linux ROCm-specific and not an RTX 5060 Ti measurement.

**Local inference:** Radeon R9700 32 GB Linux ROCm; 32 GB class rather than a 16 GB NVIDIA card.

Source: Unsloth PR #28966, merged 2026-12-31T09:40:09Z — https://github.com/unslothai/unsloth/pull/28966 and https://api.github.com/repos/unslothai/unsloth/pulls/28966

## Also noted

**QuantTuner-v0.1 — experimental 9 KB rotation tuner** — Event date: HF `createdAt` **2026-12-31 03:22:35 UTC (2026-12-30 22:22:35 EST)**. Icodetools publishes a 1,442-parameter, 9,196-byte norm-locked pure-rotation weight tuner for GGUF attention weights, with the same file size and CC BY-NC 4.0. The card reports both improvements and overshoot, and says a zero-parameter baseline beat it on some tests; treat it as an experiment requiring held-out evaluation, not a guaranteed quant upgrade. **Local inference:** applies to existing GGUF files on CPU/GPU runtimes without changing VRAM; no hardware-specific speed claim. Source: https://huggingface.co/Icodetools/QuantTuner-v0.1 and https://huggingface.co/api/models/Icodetools/QuantTuner-v0.1 (HF discussion: https://discuss.huggingface.co/t/quanttuner-v0-1-improve-your-quants-with-rotation-a-tiny-9-kb-model-with-an-asymmetric-effect-on-llm-iquants-standard-quants-llama-cpp/195178).

**Update on previously reported Kvark-Sparkle 2.1: Sparkle 2.2 35B-A3B day-0 formats** — Event date: HF `createdAt` **2026-12-31 06:11:57 UTC (01:11:57 EST)**, with related FP8/GGUF/MLX packages in the same window. The Apache-2.0 fine-tune has a 113.65 GB BF16 artifact; the card lists FP8 at 56.1 GB, GGUF at 36.6–60 GB, and a 0.79 GB DFlash2 draft, while the MLX 4-bit API reports 32.16 GB. Its H200 speed claims (457 tok/s at c1 and 3,962 tok/s at c32) are author-reported and unverified independently. **Local inference:** FP8 needs roughly 80 GB class memory; GGUF/MLX tiers need roughly 32–64 GB or more depending on package, not a 16 GB RTX. Source: https://huggingface.co/Egzakta/Kvark-Sparkle-2.2-35B-A3B and https://huggingface.co/api/models/Egzakta/Kvark-Sparkle-2.2-35B-A3B; related packages: https://huggingface.co/api/models/Egzakta/Kvark-Sparkle-2.2-35B-A3B-FP8, https://huggingface.co/api/models/Egzakta/Kvark-Sparkle-2.2-35B-A3B-GGUF, and https://huggingface.co/api/models/Egzakta/Kvark-Sparkle-2.2-35B-A3B-MLX-4bit.

## Coverage notes

- **Verified count:** **10 main report units** (6 new + 4 explicitly labelled updates) **plus 2 also-noted items** (1 new + 1 update) = **12 report units total**. No “Just missed the window” footnotes were added.
- **Ledger dedupe:** **5 explicit candidates** were suppressed as already reported or repeat-footnoted: Mistral-5-Nano, Qwen4-35B-A3B, DeepSeek-V4.1-Flash-1214 (two re-upload copies collapsed into one underlying event), Moore Threads S180 96 GB, and Medusa Point Ryzen AIR naming. Five prior-line candidates were retained only as labelled updates: Agnes, Muse-Glimmer EXL3, LayerFit TCQ, Kvark-Sparkle 2.2, and Unsloth PR-28966. No repeat `missed:` footnotes were suppressed or added.
- **Window/phase exclusions:** llama.cpp b13855 was published at **2026-12-31T12:46:12Z**, after the helper's 12:46:00Z endpoint, and was excluded. HF records at/after the endpoint were not promoted. PrismDev-v4 was treated as a re-upload/pre-window item because its card is dated **2026-12-19** despite an in-window API `createdAt`. MiniCPM-o 5.5's base was created **2026-12-28**, so it was not counted as a new base release; its in-window MLX quant packages were reviewed but not promoted over the stronger LayerFit/Sekhmet items. STH's December 30 byline was resolved with RSS/JSON-LD rather than guessed from the display date.
- **Catalog and community coverage:** the HF API sweep returned **2,149 in-window records**; empty skeletons, re-uploads and low-signal uploads were filtered rather than manually promoted. GitHub release/commit/PR sweeps covered llama.cpp, vLLM, SGLang, TensorRT-LLM, Ollama, ComfyUI, MLX and Unsloth. Index/search coverage included Tom's Hardware, ServeTheHome, The Register, VideoCardz, TechPowerUp, SemiAnalysis, MLCommons, OpenWeights/LLM-stats, vendor newsrooms, HN Algolia and Hugging Face. Reddit r/LocalLLaMA's anonymous `search.rss` and JSON/`new.rss` fallback both returned HTTP 404; HN items were mostly out of scope. Some raw index fetches were blocked and were used only as leads, never as unverified citations.
- **Evidence caveat:** author-reported quantization and inference numbers are labelled as such and were not independently reproduced. Gaming-only, cybersecurity-only and empty-repository items were excluded rather than padded into the brief.
