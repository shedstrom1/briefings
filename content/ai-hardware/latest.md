# AI Hardware & Local Models Brief — Dec 20, 2026 (17:45 EST)

**Window:** `2026-12-20 12:45 EST` → `2026-12-20 17:45 EST` (`2026-12-20T17:45:00Z` → `2026-12-20T22:45:00Z`) · **Scope:** AI hardware/silicon, open-weight model releases, community spins/quantizations, and local inference software/benchmarks · **Editions:** Email-only (voice disabled, hero banners paused).

## TL;DR

- **Strata v0.2.36 ships across all major backends** with NemoChonk-Nano-95B-A7B DMTP-5 speeds reaching **367.8 tok/s** on RTX 5090 (345.9 at 1M ctx), **118.5 tok/s** on RX AI PRO R9700, **85.3 tok/s** on RTX 5060 Ti 16GB, **83.28 tok/s** on Intel Arc Pro B70 Linux, and **46.4 tok/s** on DGX Spark GB10 — plus 4-tier dynamic expert caching and 1M-context elastic VMM growth.
- **CXL 3.0 Back-Invalidate ("BI") and HDM-DB** hit the Linux 7.5 pull request queue, paving the way for device-driven coherent memory sharing across Type-2 accelerators and Type-3 memory expanders with lower CPU/P2P overhead.
- **Consumer & workstation quant breakthroughs land on Hugging Face:** `abliter8-ai` posts a 3.16 bpw flagship EXL3 + Basalt v8 mixed-width packs (102–117.5 tok/s on 16GB RTX 5070 Ti), `Potato-ClariST` hits 103.2 tok/s Qwen4-35B on RX 9070 XT via Spud, `tensorninja2` packs Muse Glimmer 1.5 into 16.58 GiB NInfer-4090 (175.6 tok/s DFlash-2, 1.04M ctx), and `doth4580` ships VeloQ2-4.00bpw Qwen4 for DGX Spark.
- **FastFlowLM boosts XDNA 2 NPU prefill 3.6×** for Qwen3.5-9B / Ornith-1.5-9B on Strix Point (`425 → 1,544 tok/s` at 2K; 32K TTFT `74.0s → 20.6s`, coming in v1.0.17), while **Basalt v0.10.0** posts new community benchmarks from RTX 5070 Ti Laptop up to RTX PRO 5000 48GB (`854.0 tok/s` Qwen4).
- **Zero major-lab open-weight flagships** dropped in the 5-hour window; the sole notable from-scratch base is indie 340M `Petrel4-340M-15hr` (trained in 14.9 hours on one RTX 5090). Engine waves added SGLang Hy4+DFly and DSv4.1 Hopper MegaMoE (`11,415 out tok/s` 8×H200), `llama.cpp` Quark + Adreno 850 OpenCL, and InferenceX UCCL-EP 5.2× H200 speedup.

---

## AI hardware and silicon

**CXL 3.0 Back-Invalidate ("BI") and HDM-DB queued for Linux 7.5**
- **Event date:** 2026-12-20 (reported 15:02 EST)
- The Compute Express Link (CXL) subsystem updates submitted ahead of the Linux 7.5 merge window add support for CXL 3.0 Back-Invalidate (BI) snooping and Host-managed Device Memory with Device-attached Coherency (HDM-DB). BI lets CXL devices snoop host caches to update or invalidate cache lines for multi-host shared memory, while HDM-DB allows Type-2 accelerators and Type-3 memory expanders to act as the final coherence arbiter for addresses they own instead of routing coherency through the host CPU.
- **Why it matters:** CXL 2.0 pooled memory has lacked hardware-efficient multi-host sharing and accelerator-owned coherency, limiting its value for disaggregated KV caches and host-RAM expert pools. Mainline Linux 7.5 BI + HDM-DB support lays the kernel groundwork for lower CPU overhead and faster peer-to-peer memory accesses as CXL 3.x switches and Type-2/Type-3 hardware deploy.
- **Local inference:** Datacenter / multi-socket workstation class (CXL 3.0-capable server CPUs, Type-3 memory expanders, Type-2 accelerators; no consumer desktop impact yet).
- **Source:** Phoronix, *"CXL 3.0's Back-Invalidate 'BI' & HDM-DB Features Ready For Linux 7.5"*, 2026-12-20 15:02 EST — https://www.phoronix.com/news/CXL-3.0-Back-Invalidate-Linux

---

## Model releases

*No major-lab open-weight base-model flagships were released in this window. One indie from-scratch small base model cleared verification:*

**Petrel4-340M-15hr — Apache-2.0 small base trained in 14.9 hours on one RTX 5090**
- **Event date:** 2026-12-20 (16:25 EST)
- Independent researcher `hudsongouge` released `Petrel4-340M-15hr`, a 341.7M-parameter English base model (403.1M including ~60M hashed bigram embeddings; 13 layers, 1,152 width, 18Q/6KV GQA, 32K vocab, 2,048 ctx) trained from scratch on 23.84B tokens in 14.9 hours on a single RTX 5090 (NVFP4 → FP8, released in BF16, 0.76 GiB repo). Using Token Superposition Training (arXiv:2605.06546) plus standard next-token phases with a NorMuon–Aurora optimizer hybrid, it averages 47.0% on the author's `urm.benchmarks` harness (HellaSwag 43.5, ARC-E 58.6, ARC-C 32.6, PIQA 70.8, OpenBookQA 34.2, BLiMP 83.3, GSM8K-Plat 5.9) vs. SmolLM2-360M (50.8%), LFM2.5-350M-Base (51.6%), and Olmicro-275M-base (44.4%).
- **Why it matters:** A reproducible single-consumer-GPU pretraining datapoint showing NVFP4-phase training and token superposition reaching SmolLM2-135M+/Olmicro-275M territory inside 15 hours on a 32 GB card — useful as a research/ablation base, though not a chat model.
- **Local inference:** Runs anywhere (0.76 GiB BF16, sub-250 MB at 4-bit; phone, CPU, or entry GPU; `transformers>=5` with `trust_remote_code=True`).
- **Source:** Hugging Face, `hudsongouge/Petrel4-340M-15hr`, created 2026-12-20T21:25:19Z (16:25 EST) — https://huggingface.co/hudsongouge/Petrel4-340M-15hr

---

## Community spins and quantizations

**Update on `abliter8-ai/NemoChonk-Nano-95B-A7B-GSQ-RCO-EXL3`: 3.16 bpw flagship + Basalt v8 mixed-width packs + 2.22 MiB LoRAs**
- **Event date:** 2026-12-20 (14:35–15:14 EST)
- Extending the 12:45 entry (`2.18bpw`/`3.02bpw` EXL3), `abliter8-ai` shipped three afternoon updates under the Mistral 5 Ecosystem Open-Weight License: (1) flagship **`3.16bpw`** (`39.35 GiB`, zero `<2.5 bpw` cold experts, 6-bit `lm_head`, embedded BF16 `s125` MTP, 3.47 bpw active read), beating uniform `sc_3.12bpw` on WikiText-2 PPL (`6.7038` vs `6.7057`), median KLD (`-20.6%` ID / `-22.1%` Wiki2), Python `pass@1` (`8/10` vs `7/10`), and TensorFold speed on RTX PRO 6000 (`220.0` vs `189.9 tok/s` thinking; `204.2` vs `184.0 tok/s` code); (2) **`Basalt v8` bucketed mixed-width EXL3 packs** (`2.18bpw` `28.78 GiB` and `3.02bpw` `37.87 GiB`, requiring `abliter8-ai/basalt` `f71d20b18+`) reaching **102.0–117.5 tok/s** (`2.18bpw`) and **73.3–83.0 tok/s** (`3.02bpw`) on a single **RTX 5070 Ti 16GB** + DDR4 Ryzen 7 5800X with zero-duplication per-request `--ablate-mode request`; and (3) exact **2.22 MiB rank-3 abliteration LoRAs** for the `2.18bpw` and `3.02bpw` checkpoints.
- **Why it matters:** Eliminating `<2.5 bpw` tail experts cuts P99 KLD 30–31% vs `3.02bpw` while beating uniform EXL3 on both quality and TensorFold throughput; the Basalt v8 packs unlock >100 tok/s 95B-class MoE inference on 16 GB Blackwell cards.
- **Local inference:** `3.16bpw` targets 48–96 GB NVIDIA GPUs (`41.50 GiB` TensorFold / `38.17 GiB` ExLlamaV3 @32K); `2.18bpw.basalt` (`28.78 GiB`) targets 16–24 GB Blackwell (`sm_120`/`sm_121`) + 32–64 GB RAM (`15.1 GiB` VRAM used).
- **Sources:**
  - `abliter8-ai/NemoChonk-Nano-95B-A7B-GSQ-RCO-EXL3-3.16bpw`, 2026-12-20T19:35:19Z — https://huggingface.co/abliter8-ai/NemoChonk-Nano-95B-A7B-GSQ-RCO-EXL3-3.16bpw
  - `abliter8-ai/NemoChonk-Nano-95B-A7B-GSQ-RCO-EXL3-Basalt`, 2026-12-20T19:52:39Z — https://huggingface.co/abliter8-ai/NemoChonk-Nano-95B-A7B-GSQ-RCO-EXL3-Basalt
  - `abliter8-ai/NemoChonk-Nano-95B-A7B-GSQ-RCO-EXL3-2.18bpw-Abliteration-LoRA` (20:14:19Z) — https://huggingface.co/abliter8-ai/NemoChonk-Nano-95B-A7B-GSQ-RCO-EXL3-2.18bpw-Abliteration-LoRA
  - `abliter8-ai/NemoChonk-Nano-95B-A7B-GSQ-RCO-EXL3-3.02bpw-Abliteration-LoRA` (20:13:59Z) — https://huggingface.co/abliter8-ai/NemoChonk-Nano-95B-A7B-GSQ-RCO-EXL3-3.02bpw-Abliteration-LoRA

**Update on `nxtlvltech/Muse-Glimmer-1.5-30B-B-Line-DBlaze`: Phase 8 full-weight 2.77B DFlash-2 drafter + GGUF**
- **Event date:** 2026-12-20 (15:35 EST)
- Succeeding Phase 7 LoRA (12:45 ledger), `DBlaze-P8` unfreezes all **2.77B parameters** across all 5 DFlash-2 layers (`32.4×` more trainable params than P7), trained purely in VRAM on **8× Intel Arc Pro B70 32GB** over 6,000 zero-overlap prompts (Apache-2.0). It ships both B-Line `safetensors` and native `llama.cpp` `arch=dflash` GGUFs (`5.2 GiB bf16` / `2.8 GiB q8_0`, structurally verified; live `llama.cpp` throughput not yet measured). On B-Line `v1.4.0-rc2`, 1× B70 `tw23` (`temp=1.0`) hits **165.4 / 164.7 tok/s** (+4.5% vs Meta stock `158.5/157.6`), and 2× B70 HTTP greedy `tw15` hits **295.4 / 302.6 tok/s median** (+11.6% vs stock `271.2`; CLI peak `524.3 tok/s`, 8.90 tok/step).
- **Why it matters:** Demonstrates sustained community speculative-drafter training on non-NVIDIA Intel Arc Pro B70 hardware while shipping a drop-in GGUF drafter ready for `llama.cpp` once Muse DFlash support is tested.
- **Local inference:** Targets 1–4× Intel Arc Pro B70 32GB (`b-line`) or `llama.cpp` builds with Muse-Glimmer DFlash (`2.8 GiB q8_0` drafter overhead alongside target 30B quant).
- **Source:** Hugging Face, `nxtlvltech/Muse-Glimmer-1.5-30B-B-Line-DBlaze-P8`, created 2026-12-20T20:35:02Z (15:35 EST) — https://huggingface.co/nxtlvltech/Muse-Glimmer-1.5-30B-B-Line-DBlaze-P8

**`tensorninja2/Muse-Glimmer-1.5-30B-NInfer` (+ `decision-1` adapter): 175.6 tok/s DFlash-2 & 1.04M ctx on 1× RTX 4090**
- **Event date:** 2026-12-20 (13:37–13:47 EST)
- Bit-exact `.ninfer` container repack (`16.58 GiB`, Apache-2.0) of Meta's INT4 QAT `Muse-Glimmer-1.5-30B` (`13.38 GiB` text, `1.63 GiB` DFlash-2, `1.54 GiB` vision) for single-GPU **RTX 4090** (`sm_89`) under `NInfer-4090` with `fq4g32` KV cache (`0.0733` KLD, `89.99%` top-1 vs FP32 QAT reference). Measured at 480W: **7,880 / 6,720 tok/s** prefill (4K/32K code), **60.3 tok/s** AR decode, **175.6 tok/s** single-stream DFlash-2 (`n=15`), **1,085.6 tok/s** 8-stream aggregate (`n=7`), and **46.7 tok/s** text-only at **1.04M context** (1,199 tok/s prefill). A companion `216 MB` rank-16 pointer-head LoRA (`muse-glimmer-1.5-30b-decision-1`) beat `qwen4-35b-a3b-decision-1` by +3.3 pp and `qwen3.8-27b-decision-2` by +6.0 pp on 1,083 hard dev questions (while trailing `qwen3.8-27b-decision-2` by 2.5 pp on devtools).
- **Why it matters:** Sets a concrete single-card 24 GB bar for dense 30B multimodal models with 1M context and native 8-stream speculative serving — zero cloud offload required.
- **Local inference:** 1× RTX 4090 24GB (`sm_89`, Linux, CUDA 12.8+, `~2.2 GiB` free host RAM for dynamic vision/token table; NInfer-only, not GGUF).
- **Sources:**
  - `tensorninja2/Muse-Glimmer-1.5-30B-NInfer`, 2026-12-20T18:37:33Z — https://huggingface.co/tensorninja2/Muse-Glimmer-1.5-30B-NInfer
  - `tensorninja2/muse-glimmer-1.5-30b-decision-1`, 2026-12-20T18:47:43Z — https://huggingface.co/tensorninja2/muse-glimmer-1.5-30b-decision-1

**`Potato-ClariST/Qwen4-35B-A3B-Spud`: 103 tok/s decode & 4,215 tok/s prefill on Windows RX 9070 XT 16GB**
- **Event date:** 2026-12-20 (13:32 EST)
- Windows HIP 7 packs for the `Spud 0.2.1` engine targeting AMD RDNA4 (`gfx1201`), shipping `UD-IQ4_XS` (`20.51 GB` main + `21.85 GB` Q8_0 PLE = `42.36 GB`) and `UD-Q4_K_XL` (`24.72 + 21.85 = 46.56 GB`), text-only. On a single uncached 16 GiB **RX 9070 XT** Rust scheduler prompt (29 tool defs), `UD-IQ4_XS` hit **3,168.41 tok/s** prefill / **101.81 tok/s** decode at 8K and **4,214.95 tok/s** / **103.19 tok/s** at 32K (7.78s TTFT), vs. Strata 0.2.35 (`1,453.40/80.77` and `1,843.12/80.22`) and `llama.cpp` b13550 (`246.01/28.52` and `271.89/30.77`). Author caveats: single uncached run per engine; timers, placement, and draft weights differed.
- **Why it matters:** Shows RDNA4 16 GB consumer cards closing the usability gap on tool-heavy Qwen4-35B coding prompts under dedicated Windows HIP kernels, delivering >2× Strata's prefill and ~15× `llama.cpp`'s 32K prefill (author-reported, single run).
- **Local inference:** AMD Radeon RX 9070 XT 16GB (`gfx1201`, Windows 11, HIP 7, AVX2 CPU; `42.36–46.56 GB` disk, custom `.spud`/`.spudple` format).
- **Source:** Hugging Face, `Potato-ClariST/Qwen4-35B-A3B-Spud`, created 2026-12-20T18:32:16Z (13:32 EST) — https://huggingface.co/Potato-ClariST/Qwen4-35B-A3B-Spud

**`0xSero/ERNIE-5.5-Flash-Preview-Obliterated`: native mixed-precision abliterated 280B/14B MoE**
- **Event date:** 2026-12-20 (15:05 EST)
- `v5` refusal-ablated release of `baidu/ERNIE-5.5-Flash-Preview` (280B total / 14B active, 1M ctx, 37 HCA + 6 MLA-DSA, 4-stream mHC, built-in 3-layer DSpark `k=7`, Apache-2.0) built via 397 byte-offset edits directly on native safetensors (`165.88 GB` across 128 shards; `154.54 GiB` HF tree) leaving 140,060 tensors (`96.964%` of bytes, including all MXFP4 experts and DSpark weights) bit-exact. Across 220 harmful prompts, refusals fell from `75.9%` to `3.2%` (`0/50` primary chat and think-high; `0/100` harmless false refusals), while paired MMLU-500 (`88.2%` vs `88.0%`) and GSM8K-100 (`99.0%` vs `98.0%`) held flat (median seq-KL `9.7e-5` nats). Baseline SM120 vLLM+TileLang TP=2 throughput on **2× RTX PRO 6000 96GB**: `292.5 tok/s` C=1 med, `1,016.9 tok/s` C=16 agg, `7,602 tok/s` 32K prefill (`DSpark` `58.8%` acc, `231.7 tok/s` spec20).
- **Why it matters:** Notable technical finding that 4-stream hyper-connection (mHC) models require both reader and writer projections for refusal ablation (writers-only left 36–38% refusals), plus clean SM120 byte-audited native-precision patching without re-quantizing MXFP4 experts.
- **Local inference:** Workstation multi-GPU: 2× RTX PRO 6000 Blackwell 96GB (`sm_120`, 192 GB VRAM total, `165.88 GB` weights, vLLM + TileLang).
- **Source:** Hugging Face, `0xSero/ERNIE-5.5-Flash-Preview-Obliterated`, created 2026-12-20T20:05:56Z (15:05 EST) — https://huggingface.co/0xSero/ERNIE-5.5-Flash-Preview-Obliterated

**`patrickbdevaney/DeepSeek-V4.1-Flash-1214-128GB-384E-Thor`: all 384 experts on 1× 128 GB Jetson AGX Thor**
- **Event date:** 2026-12-20 (15:21 EST)
- MIT-licensed build exposing all **384 routed experts/layer** of `DeepSeek-V4.1-Flash-1214` on one **128 GB NVIDIA Jetson AGX Thor** (`sm_110a`) via a custom CUDA+Rust engine: 297 experts stay in unified memory (`IQ1_M`, NVFP4 spine), 87 coldest experts plus 203 GB Engram row files stream from local NVMe into a 16-slot/layer LRU cache (missing experts are skipped for the triggering token and loaded for subsequent passes; sync mode is unvalidated). Measured medians: **22.9 plain / 28.5 speculative tok/s** at 8K and **21.7 / 24.7 tok/s** at 200K (~320–348 tok/s prefill), cutting top-32 KL vs the prior 312E pruned build (`0.652` vs `0.751`, top-1 `0.744` vs `0.728`) at a 4–11% speed cost.
- **Why it matters:** Trades minor latency to avoid permanent expert pruning on 128 GB edge/embedded unified-memory hardware, with pre-registered pass/fail gates and explicit caveats (no task benchmarks yet; spec output differs slightly from plain due to cache warming).
- **Local inference:** 1× NVIDIA Jetson AGX Thor 128GB (`sm_110a`, CUDA 13 + `liburing`, ~345 GB local NVMe total incl. 203 GB Engram; 5.4–6.0 GiB lowest free RAM at 256K).
- **Source:** Hugging Face, `patrickbdevaney/DeepSeek-V4.1-Flash-1214-128GB-384E-Thor`, created 2026-12-20T20:21:45Z (15:21 EST) — https://huggingface.co/patrickbdevaney/DeepSeek-V4.1-Flash-1214-128GB-384E-Thor

**`doth4580/Qwen4-35B-A3B-VeloQ2-4.00bpw` (+ `4.50bpw-bf16ple` / `3.67bpw-rt-bf16ple`): Hessian trellis packs for DGX Spark**
- **Event date:** 2026-12-20 (15:30 EST)
- Apache-2.0 `VeloQ2` quantization series (`L=16` bitshift trellis `Asym-TFQ5`, `CMPQ + JointQ + GHA`) keeping all 1,256 dense/ViT/MTP tensors lossless Gold BF16 on disk (`chalice_dense=false`). Flagship `4.00bpw` uses an `NVFP4` PLE table to shrink to **`32.49 GiB` disk / `~29.4 GiB` runtime weight RAM** (`3.26×` smaller than BF16), scoring **72.45** on Werkbank 0.4.0 (`41/57`, 100% coding, 85.7% security, `81.3 tok/s` live w/ `DWarp-v2-NVFP4` drafter; sibling `4.50bpw-bf16ple` hits **77.51** / `44/57` at `64.6 GiB` disk), Top-20 KL **0.04274**, **96.3%** top-1, `27.95 dB` mean `H_SNR`, and on **1× DGX Spark GB10**: `32K` **6.99s TTFT / 90.7 tok/s** (`C=2` `114.9–117.7 tok/s`). On 4× RTX PRO 6000 TP=4 preview: `465–518` med (`577` peak) tok/s code.
- **Why it matters:** Leaves ~90+ GiB free on a single 128 GB DGX Spark for KV cache and concurrency while matching near-FP8 KL (`0.04274` vs `0.03589` Stock-FP8), offering a strong high-fidelity alternative to standard GGUF/NVFP4 packs.
- **Local inference:** Primary target 1× DGX Spark GB10 (128 GB, `~29.4 GiB` weight RAM) or RTX 5090 / RTX PRO 6000 Blackwell (`velo_inference`, `--ple-offload ssd` supported).
- **Source:** Hugging Face, `doth4580/Qwen4-35B-A3B-VeloQ2-4.00bpw`, created 2026-12-20T20:30:47Z (15:30 EST) — https://huggingface.co/doth4580/Qwen4-35B-A3B-VeloQ2-4.00bpw

**`kingjones777/DeepSeek-V4.1-Flash-1214-Uncensored-Super-Roc-Strix-Halo-GGUF`: 26.2 tok/s code on 1× Strix Halo**
- **Event date:** 2026-12-20 (13:21 EST)
- MIT-licensed Super Roc `E312-P62` mixed-precision GGUF (`95.12 GiB` model weights + `103.01 GiB` lazy-read NVMe Engram = `212.74 GB` disk) targeting **1× AMD Ryzen AI Max+ 395 128 GB** (`gfx1151`, Linux Vulkan RADV via `HV3002/ROCmFPX` fork). Measured at 8K ctx: **162.1 tok/s** prefill (2K), **20.2 prose / 19.5 code tok/s** plain (`23.1 GiB` min free RAM), climbing to **26.2 tok/s code (+34.6%)** with the optional `7.91 GB` Xylolabs DSpark Q8 head (`15.1 GiB` min free; passes 11/12 strict format checks).
- **Why it matters:** Gives AMD Strix Halo 128 GB owners a documented, reproducible ~20–26 tok/s recipe for DeepSeek-V4.1-Flash-1214 over Vulkan without needing HIP Super Roc 0.26.6.
- **Local inference:** AMD Ryzen AI Max+ 395 128 GB UMA (Linux, Vulkan RADV + local NVMe supporting direct I/O; requires 113 GiB available RAM and `ROCmFPX` fork).
- **Source:** Hugging Face, `kingjones777/DeepSeek-V4.1-Flash-1214-Uncensored-Super-Roc-Strix-Halo-GGUF`, created 2026-12-20T18:21:31Z (13:21 EST) — https://huggingface.co/kingjones777/DeepSeek-V4.1-Flash-1214-Uncensored-Super-Roc-Strix-Halo-GGUF

**Update on `eidonix/DeepSeek-V4.1-Flash-1214-VLCE8-2.42bpw-TP2-FLARE`: research preview live for 2× RTX PRO 6000**
- **Event date:** 2026-12-20 (13:04 EST)
- Following the 12:45 preview mention, `eidonix` published the standalone **`VLCE8` 2.42 bpw** signed Flare Core repo (`gb202` revision branch; note top-level `main` tree lists 0.00 GiB because payloads reside on `--revision gb202`, `364.7 GiB` total: `175.8 GiB` device weights TP2 + `188.8 GiB` host-RAM Engram, lossless BF16 spine, `MTP-7` NVFP4 draft head, MIT). Measured on 2× RTX PRO 6000 Blackwell Server (`600W`): **12,913 tok/s** peak cold 8K prefill (`0.64s` TTFT), **136.4 tok/s** C=1 coding (`120.4` C=4 common-span), **5.56M usable KV tokens**, `0.0506` macro KL (`0.0021` median), **92.0%** top-1 across 8 domains.
- **Why it matters:** Compresses the 763B multimodal model down to two 96 GB workstation/server Blackwell cards while retaining >5.5M KV tokens and 12.9K tok/s cold prefill.
- **Local inference:** 2× RTX PRO 6000 Blackwell 96GB (`sm_120`, TP2+DCP2, `>=256 GiB` host RAM, `~370 GiB` NVMe, Stock Flare CLI, CUDA 13.2).
- **Source:** Hugging Face, `eidonix/DeepSeek-V4.1-Flash-1214-VLCE8-2.42bpw-TP2-FLARE`, created 2026-12-20T18:04:05Z (13:04 EST) — https://huggingface.co/eidonix/DeepSeek-V4.1-Flash-1214-VLCE8-2.42bpw-TP2-FLARE

**Edge, 16 GB, and AMD/Apple spin bundle (5 verified cards read in full)**
- **Event date:** 2026-12-20 (12:52–17:06 EST)
- **`hadeok/Muse-Glimmer-1.5-30B-FITQ-t4`** (`21:06Z`, + `t3`/`DFlash2-FITQ-t4`, Apache-2.0): text-only `12.980 GiB` active (`15.485 GiB` disk w/ host-RAM BF16 embed) on **RTX 5080 16GB WSL2** via `HDLab Lightning` (`~200–350 MiB` overhead): **52.98 tok/s** B=1, **1,370.67 tok/s** B=32 (`39,104` KV tok), `0.0312` KL, `95.91%` top-1 (https://huggingface.co/hadeok/Muse-Glimmer-1.5-30B-FITQ-t4).
- **`kusuriya-labs/Muse-Glimmer-1.5-30B-EXL3-INT8-4bpw`** (`22:06Z`, + `DFlash2` companion, Apache-2.0): `17.07 GiB` EXL3-INT8 (`mul24=0x00DCD12D`) for **1× Radeon AI PRO R9700 32GB** via `kusuriya-labs/shelf`: **2,891 tok/s** pp2048, **32.40 AR / 85.93 DFlash2** (short) / **63.19** @128K, SQNR `34.40 dB`, `rotg4:k5v4` KV KL `0.0068` (https://huggingface.co/kusuriya-labs/Muse-Glimmer-1.5-30B-EXL3-INT8-4bpw).
- **`g3ortega/Inkling-2-Mini-Abliterated-780M-GGUF`** (`17:53Z`, Apache-2.0): `53.5 MB` attention-only LoRA + `287 MiB` on-policy DFlash-2 `Q4_K_M` drafter tuned for **Radeon 780M (29 GiB UMA, Vulkan `llama.cpp`)**: **15.51 peak code / 16.85 tool / 14.34 long-ctx** @ **256K `q4_0` KV** (`9,882 MB` free RAM, 0 swap; **512K** verified), 7/7 vision (https://huggingface.co/g3ortega/Inkling-2-Mini-Abliterated-780M-GGUF).
- **`tektyman/Inkling-2-Mini-Loom-890M`** (`21:17Z`, MIT): `hrx-loom 0.3.0` package for unmodified `Inkling-2-Mini-UD-Q4_K_XL.gguf` on **AMD Radeon 890M (`gfx1150`, 48GB GTT)**: **32.6 tok/s** decode (+131% vs `llamacpp-rocm/b1406`, 79% roofline), **1,003.0 tok/s** 8K prefill (+352%), **882.6 tok/s** 32K prefill (+687%); note Loom used DFlash depth-7 vs llama.cpp DSpark `n-max 3` (https://huggingface.co/tektyman/Inkling-2-Mini-Loom-890M).
- **`aryasaatvik/Muse-Glimmer-1.5-30B-Abliterated-INT4-ExecuTorch`** (`17:52Z`, Apache-2.0): `17.95 GB` ExecuTorch `.pte` + `pos_embed.bin` with vision/MP4 video/DFlash for **Apple Silicon (tested M4 Max 128 GiB, macOS 26.2+)** via Meta `muse-inference` / `glimmer` CLI; safety warning notes 6/6 direct-harm compliance (https://huggingface.co/aryasaatvik/Muse-Glimmer-1.5-30B-Abliterated-INT4-ExecuTorch).
- **Why it matters:** Covers four distinct non-flagship local targets in one afternoon — 16 GB Blackwell WSL2, RDNA4 32 GB workstation, laptop iGPUs (780M/890M), and Apple Silicon ExecuTorch — pushing 26–30B multimodal models onto everyday hardware.
- **Local inference:** 16 GB RTX 5080 (WSL2), 32 GB RX AI PRO R9700 (ROCm), 29–48 GB UMA AMD iGPUs (Radeon 780M/890M), and Apple Silicon Mac (tested 128 GiB).

**Also noted — HF ecosystem churn bundle (exhaustive 711-repo sweep)**
- **Event date:** 2026-12-20 (12:45–17:45 EST)
- Complete single-page `createdAt` sweep (711 new repos, spanning past window start to `16:12Z`; 88 GGUF, 38 Muse Glimmer 1.5, 25 Qwen4, 23 DFlash/DSpark, 21 Gemma, 16 NemoChonk/Mistral-5, 15 Nemotron, 15 NVFP4, 11 Basalt, 11 DeepSeek/1214, 10 EXL3). Notable secondary uploads: **`Fairforth/align-20m-v2`** (20M 60-lang forced aligner, 81 MB / 27 MB quantized CPU, Apache-2.0, 66% word edges <20ms vs v1 39% — https://huggingface.co/Fairforth/align-20m-v2); **`CodeSnitch/codesnitch-wren-1`** (ModernBERT-large AI-code line detector, CC BY-NC-4.0 — https://huggingface.co/CodeSnitch/codesnitch-wren-1); `SC117/MiniCPM5-15B-A2.5B-abliterated-FIT-GGUF` (L=2, no README); `alecscash/NemoChonk-Nano-95B-A7B-Preview-MXFP4-Basalt` (`55.15 GiB` v2 `.basalt`; sibling `Fable-5-Coding-Distilled` Basalt repos are flagged **incomplete** missing PLE tensor); `geoffsym/OpenUncensored_NemoChonk-Nano-95B-A7B-Uncensored-basalt` (`53.6` tg @131K RTX 5060 Ti 16GB); `nuspy/Swift-Qwen4-35B-A3B-NVFP4-Basalt` (`31.9 GiB` w/ DFlash-2); `AlAIAl/Muse-Glimmer-1.5-30B-abliterated-FLARE` (~20 GB SM120); `sergiogmn/Muse-Glimmer-1.5-30B-Cyber-MLX-4bit` (`19.51 GB`); `mradermacher` i1/static batch (`Muse-Glimmer-1.5-30B-i1`, `Qwen4-35B-A3B-Chiseled-i1`, `Hydra-2.0-Flash`, `Liax-Kryos-1.1-35B-A3B-i1`, `Open-Skydive-Reflex-4B-v5.0`, `Carangas-26B`, `Aion-1.0-Instruct-2.3B-i1`, `Klyra-350M-Support`); `0xBakeer/TandemLLM-Nemotron-Labs-Cascade-3-30B-A3B-EXL3-{4.0,6.0}`; `loveless2001/memsub-artifacts` (NO-SHIP KV-compaction negative result); `JunjieMeng/MoE-MOPD-Qwen3-30B-A3B` (WIP RLVR/GSPO experts); plus ~50 **Xylolabs** hardware ports (Tenstorrent `tt-model`, Mobilint `ARIES`, DEEPX, Qualcomm `QC`, `VoxCPM2-GGUF`) and 8 **litert-community** edge models.
- **Why it matters:** Documents same-day quantization/port saturation for NemoChonk Nano, Muse Glimmer 1.5, Qwen4, and NPU edge targets — no major new uncarded weights missed.
- **Local inference:** Spans 27 MB CPU audio tools (`align-20m-v2`), NPU edge targets, 16–32 GB GPUs, and Apple Silicon MLX.
- **Source:** Hugging Face Models API `createdAt` exhaustive sweep (`https://huggingface.co/api/models?sort=createdAt&direction=-1&limit=1000`, 2026-12-20T17:45Z–22:45Z).

---

## Inference software and benchmarks

**Strata v0.2.36 — major NemoChonk-Nano-95B-A7B speed, 1M-ctx, and cross-vendor release**
- **Event date:** 2026-12-20 (15:52 EST; previous release `v0.2.35` Dec 19 08:57 EST)
- Human-tagged non-prerelease `v0.2.36` (`App 0.2.36`, `Control 0.1.87`, `strata-nemochonk 0.1.87`; other model engines unchanged) introduces a **4-tier dynamic expert engine** (VRAM hot pool + concurrent AVX1/AVX2/AVX-512 CPU misses + async RAM→VRAM promotion + pageable RAM overflow eliminating SSD thrashing), **DMTP-5** bit-exact lossless speculative drafting plus **Fast Partial-MTP** (`-1.11 GiB` VRAM), elastic CUDA VMM `128K → 256K → 512K → 1M` resizing (zero OOMs/SSD reads), **128K context on 8 GB GPUs**, `--vision-mode auto` (`0.00 GiB` VRAM <22 GiB; image prefix reuse), Intel Arc Pro B70 SYCL Wave 2 (0 spills across 220 kernels, **7.73× faster** Level Zero V2 staging), 10-arch AMD HIP unification (RDNA4/3/3.5/2 Windows+Linux), and Metal 4 M3 Max 48 GB fixes. Shipped `S8_K` **Ultra (`47.22 GiB`) / Compact (`35.53 GiB`)** DMTP-5 decode at 128K (vs `v0.2.35` where published):
  - **RTX PRO 6000 96GB:** 344.0 (was 263.6) / 353.1 (was 266.5) tok/s; 1M: 333.6 / 331.2
  - **RTX 5090 32GB:** 326.5 (was 237.8) / 367.8 (was 284.6) tok/s; 32K pp 10,303.9; 1M: 304.8 / 345.9
  - **RTX 4090 24GB / RTX 3090 24GB:** 139.5 / 210.3 · 119.7 / 146.6 tok/s (512K verified)
  - **RTX 5080 16GB / RTX 5060 Ti 16GB:** 109.5 / 146.7 · 58.6 / 85.3 tok/s (512K: 146.8 / 86.0)
  - **M5 Max 128GB:** 108.54 (was 87.1) / 96.22 (was 90.6) tok/s; 1M: 104.40 / 95.13
  - **Radeon AI PRO R9700 32GB (Win HIP):** 101.8 (was 76.9) / 118.5 (was 90.5; 142.5 code); 1M: 57.5 / 96.6
  - **Tesla V100-SXM2 32GB:** 80.1 / 109.3 (125.1 GPU-only) · **Arc Pro B70 Linux / Win:** 64.02 / 83.28 (1M: 58.55) · 53.90 / 64.90
  - **Strix Halo 128GB / DGX Spark GB10 128GB:** 53.1 / 55.8 (1M: 50.5 / 53.5) · 45.5 / 46.4 (1M: 42.9 / 48.3)
  - **RTX 3060 12GB / RTX 3070 8GB / RTX 4060 8GB:** 34.4 / 54.8 · 40.20 plain · 26.85 plain
- **Why it matters:** Single-release jump of +29–34% on flagship NVIDIA/AMD/Intel cards plus genuine 1M-context stability down to 16–32 GB cards and 128K on 8 GB cards makes a 95B-A7B multimodal MoE practical across virtually every local GPU class.
- **Local inference:** 8 GB to 96 GB discrete GPUs (NVIDIA Pascal–Blackwell, AMD RDNA2–4, Intel Arc Pro B70), Apple Silicon (M3–M5 Max), Strix Halo, and DGX Spark GB10 (`128 GB`).
- **Source:** GitHub Release, `Niko1221/Strata` `v0.2.36`, published 2026-12-20T20:52:12Z (15:52 EST) — https://github.com/Niko1221/Strata/releases/tag/v0.2.36

**FastFlowLM `#1604`/`#1606`: 3.5–3.6× faster Qwen3.5-9B & Ornith-1.5-9B prefill on AMD XDNA 2 NPU**
- **Event date:** 2026-12-20 (15:56–16:09 EST)
- Merged PRs `#1604` and `#1606` (slated for `v1.0.17`) route `qwen3.5:9b`, `qwen3.5-dflash2:9b`, and `ornith1.5:9b` prompt processing onto the 4B NPU prefill fast path (`mm_acc16s.xclbin` + `qwen3_5_acc16s.switches`: bfp16 matmuls, chunked gated delta rule, conv1d, and attention in one hardware context; DMA guard rejects >=64 256-wide k-slices). On AMD Ryzen AI 9 HX 370 (Strix Point, 64 GB, Linux, Performance mode, mean of 2 `flm bench` runs): prefill jumped **`401 → 1,434 tok/s`** (1K, **3.6×**), **`425 → 1,544`** (2K, **3.6×**), **`440 → 1,566`** (4K, **3.6×**), **`443 → 1,563`** (8K, **3.5×**), **`450 → 1,616`** (16K, **3.6×**), and **`419 → 1,510`** (32K, **3.6×**). TTFT fell from **`74.0s → 20.6s`** at 32K and **`3.3s → 1.5s`** on a 676-tok image prompt; teacher-forced mean KL vs BF16 improved slightly (`0.026 → 0.021`, 96.2% top-1).
- **Why it matters:** Cuts 32K prompt latency on a laptop NPU by more than 53 seconds with zero accuracy regression, turning 9B hybrid-attention models from decode-viable-only into responsive NPU coding/RAG targets.
- **Local inference:** AMD Ryzen AI 300/Strix Point (XDNA 2 NPU, 32–64 GB shared RAM, Linux/Windows FastFlowLM v1.0.17+).
- **Sources:**
  - `FastFlowLM/FastFlowLM#1604`, merged 2026-12-20T20:56:16Z — https://github.com/FastFlowLM/FastFlowLM/pull/1604
  - `FastFlowLM/FastFlowLM#1606`, merged 2026-12-20T21:09:54Z — https://github.com/FastFlowLM/FastFlowLM/pull/1606

**Update on `V3sr/chonk.cpp`: v1.2.2 adds `--mmproj` vision and safety guards**
- **Event date:** 2026-12-20 (15:08–16:25 EST)
- Updating the Dec 18 `chonk.cpp` entry, tag `v1.2.2` adds `--mmproj` vision support, Issue `#9` borrow/realloc/graph-cache guards, and launcher/FAQ updates (`#7`). Current README notes Linux RTX 3090 24GB decoding of `NemoChonk-Nano-95B-A7B` at **108.2 tok/s** (4K prose) and **119.3 tok/s** (warm short code) with MTP-2 compact rollback.
- **Why it matters:** Closes the multimodal gap for users running the `chonk.cpp` `llama.cpp` CUDA patchset on 24 GB Ampere cards.
- **Local inference:** 1× RTX 3090 24GB + 64 GB DDR5 (Linux/Windows CUDA, `~49.7 GiB` disk).
- **Source:** GitHub commit/tag `V3sr/chonk.cpp` `v1.2.2` (`add252e96` / `e1a238b56`), 2026-12-20T20:08:27Z–21:25:26Z — https://github.com/V3sr/chonk.cpp/commit/add252e96692b4e4f2159255b27bdae42f1f0229

**`jesdga95/Basalt` afternoon wave: 32 commits + v0.10.0 community benchmarks**
- **Event date:** 2026-12-20 (12:55–16:56 EST)
- Following the morning Basalt wave (12:45 ledger), 32 afternoon commits landed generic `core::ExpertTier` multi-class bin-packing & BFS D2D relocation (`#3505`, fixing stranded experts across all 6 MoE architectures), `mistral5` ext-slot shrinking under prompt/vision/KV pressure (`#3308`), draft `#3678` adaptive spec verification, unbound pooled-request wait queues (`#3454`), OS page-cache headroom policy (`17ac51e78`/`9ad5daedf`), and image-name caching. New **v0.10.0** `community-1` benchmark submissions (KV `int8`):
  - **RTX PRO 5000 48GB (Linux, 93 GiB):** Qwen4 Unbound NVFP4 **854.0 tg / 22,861 pp** (64K); Flash-Next NVFP4-DQ8 **400.8 tg / 10,110 pp**; Mistral 5 Nano MXFP4 **337.3 tg / 11,428 pp**.
  - **RTX 5080 16GB:** Qwen4 NVFP4 **448.2 tg / 18,132 pp** (Linux, 62 GiB); Mistral 5 Nano MXFP4 **157.2 tg** (64 GiB Win) / **137.5 tg** (126 GiB Win).
  - **RTX 5060 Ti 16GB:** Qwen4 NVFP4 **369.1 tg** (Win, up from 333.3 on v0.7.3) / **375.6 tg** (Linux); Flash-Next IQ3_S **164.9 tg** (Linux, 149.0 on v0.9.0); Mistral 5 Nano MXFP4 **129.0 tg** (Linux 61 GiB) / **96.9 tg** (Win cold bench). **2× 5060 Ti peer:** **166.5 tg** Mistral 5 Nano / **375.1 tg** Qwen4 / **157.5 tg split** Muse Glimmer 1.5.
  - **RTX 5070 Ti Laptop 12GB (Win, 31 GiB):** Qwen4 NVFP4 **330.1 tg / 8,253 pp** (64K; up from 312.7 on v0.8.0).
- **Why it matters:** Establishes reproducible Blackwell v0.10.0 baselines directly on **16 GB RTX 5060 Ti** and **12 GB laptop** hardware, plus confirms the bin-packing fix preventing large experts from being stranded on CPU after KV lend/shrink cycles.
- **Local inference:** NVIDIA Blackwell (`sm_120`/`sm_121`) 12 GB–96 GB GPUs (`RTX 5070 Ti Laptop` to `RTX PRO 6000`) and DGX Spark.
- **Sources:**
  - `jesdga95/Basalt#3505` (21:42:17Z) — https://github.com/jesdga95/basalt/pull/3505
  - `jesdga95/Basalt#3308` (21:52:44Z) — https://github.com/jesdga95/basalt/pull/3308
  - `jesdga95/Basalt#3454` (21:47:59Z) — https://github.com/jesdga95/basalt/pull/3454
  - Community runs commits: `337301073` / `1062d0f57` / `7ec298a7b` (PRO 5000), `58c86883e` / `9a0da14b3` / `e77f16cd9` (5080), `ca20df2e0` / `5132dd53a` / `ac1f1b81f` / `208b5b203` (5060 Ti), `44ab89ad8` (5070 Ti Laptop) — https://github.com/jesdga95/Basalt/commits/main

**Multi-engine merge wave — SGLang, `llama.cpp`, Unsloth Studio, vLLM, and InferenceX (0 stable tags)**
- **Event date:** 2026-12-20 (12:56–17:41 EST)
- **SGLang (21 commits):** **Hy4 VLM + DFly spec-decode `#51672`**; **DSv4.1-Flash Hopper verify & SM90 MXFP4 MegaMoE `#59930`** (`+11.54%` indexer/mHC, `+19.22%` MegaMoE CPU-Engram, **`11,415 out tok/s`** on 8×H200 @c=200 GPU-Engram); post-capture **CUDA VMM mamba state pool sizing `#59961`**; **MiniMax-H3 zero-copy CUDA VAE tile assembly + 1 MiB ffmpeg pipe `#59782`** (`1.25s → 0.69s`, `−588 MB` on 4×B200; ffmpeg `0.73–0.86s → 0.24s`) & **online AdaLN default `#59951`** (`−24 GiB/GPU`); **Triton 2D NeoX ViT RoPE `#59854`** (replaces 41% of Qwen-VL ViT graph, `+0 MiB` VRAM); SM120 MLA dispatch refactor `#59086`; **`qwen4_exp --language-model-only` `#51663`** + AMD PLE int32 `#46421`; XPU DFly stub `#59963`; CuteDSL GDN chunk states `#59856`; hot-reload prefill graphs `#56484`; SM103 diffusion (`#59403`/`#59229`/`#59376`).
- **`llama.cpp` (10 commits; prerelease CI tags `b13550`–`b13559`):** **`Quark` (`QuarkForCausalLM`, 165M hybrid SWA+conv+GQA) `#34041`**; Adreno 850 OpenCL int8 attn head 512/256 `#35324` (`6.9 → 3.6 ms` @h256); OpenCL chunked GDN prefill + mamba2 row fold `#30183` & residual+`rms_norm` fusion `#30184` (`+8.2–10.3%` Adreno 840 tg); CUDA MMQ `iq2_s → q8_0` re-quant on load `#35307` (RTX 3090 **`+12.6–14.7%`**, RTX 4090 **`+10.2–13.9%`** pp2048 @bs128–512; KLD `0.3447 → 0.3452`); `Relic-Y2K-20B-Chat` convert `#35159`; Hexagon toolchain manifest `#34965`.
- **Unsloth Studio (11 commits):** `r14.2` pin opt-ins `#24696` (grammar index+tiles **`+2.6–10.0%`** RTX 5090, Gemma FA serial KV **`+3.8%`** RTX 3060); smaller `mmproj` GPU fallback before CPU `#24708` (avoids ~2 min/image CPU encode on 24 GB cards); Gemma-4 `GGML_CUDA_FA_Q8_INLINE` `#24710` (**`+7.9%`** d16k Colab L4, KL=0); DeepSeek compaction window fix + 3 local-worker clients `#24707`.
- **vLLM (5 commits):** SDSA indexer cache follows KV dtype + MTP head field `#74061`; MTP draft-input shift barrier fix `#70439`; Inkling2 SM107 Rubin FlashInfer 0.7.6 kernel keys `#73119`; Qwen audio mem cap `#69236`; CLI flag `#70669`.
- **SemiAnalysisAI InferenceX (6 commits):** CollectiveX **UCCL-EP `IBV_ACCESS_RELAXED_ORDERING` on H200 `#5846`** (`10,051/20,606 us → 1,929/2,023 us` p50/p99, **5.2×**); **MI355X MoRI EP16 decode `#5845`** (`340 us` pair period BF16 64 tok/rank; prefill marked unsupported after 6 GiB heap `ENOMEM`); B200 SGLang AgentX image bumps (`#5800` GLM-5.3-Flash, `#5801` DSv4.1-Flash). *(Minor activity: TensorRT-LLM 2 CI/infra, `vllm-omni` 2, `amd/gaia` 5 + `v0.28.2-rc2/rc3` pre, `lemonade` 1, `pytorch` 13 dynamo/inductor.)*
- **Why it matters:** Real single-PR speedups hit consumer GPUs (`llama.cpp` +10–15% IQ2_M prompt processing on 3090/4090, Unsloth Studio GPU `mmproj` fallback, Adreno OpenCL +8–10%) and datacenter fabrics alike (SGLang Hopper MegaMoE, MiniMax-H3 −24 GiB/GPU, H200 UCCL-EP 5.2×).
- **Local inference:** Broad — Snapdragon/Adreno mobile (`llama.cpp` OpenCL), 12–32 GB RTX 30/40/50 cards (`llama.cpp` MMQ / Unsloth Studio), B200/H200/MI355X/Rubin SM107 servers (SGLang/vLLM/InferenceX).
- **Sources:**
  - `sgl-project/sglang`: `#51672` (18:27Z), `#59930` (18:58Z), `#59961` (22:39Z), `#59782` (22:21Z), `#59951` (22:19Z), `#59854` (22:15Z), `#59086` (21:59Z), `#51663` (20:43Z) — https://github.com/sgl-project/sglang/commits/main
  - `ggml-org/llama.cpp`: `#34041` (21:53Z), `#35324` (21:04Z), `#30183` (21:03Z), `#30184` (19:12Z), `#35307` (18:26Z), `#35159` (19:01Z) — https://github.com/ggml-org/llama.cpp/commits/master
  - `unslothai/unsloth`: `#24696` (18:24Z), `#24708` (22:20Z), `#24710` (22:36Z), `#24707` (21:58Z) — https://github.com/unslothai/unsloth/commits/main
  - `vllm-project/vllm`: `#74061` (21:06Z), `#70439` (20:31Z), `#73119` (20:10Z) — https://github.com/vllm-project/vllm/commits/main
  - `SemiAnalysisAI/InferenceX`: `#5846` (18:16Z), `#5845` (18:13Z), `#5800` (22:41Z), `#5801` (21:56Z) — https://github.com/SemiAnalysisAI/InferenceX/commits/main

---

## Just missed the window

- *`missed:`* **Intel Nova Lake-S SoC base clock tuning reportedly locked** (leaker Jaykihn; VideoCardz ~22h pre-window, TechPowerUp re-covered 2026-12-20 17:35 EST) — internal BCLK locked and eCLK limited to compute tile/ring/L3; NPU, iGPU, LP E-cores, and fabrics stay tied to reference clock (Z970 multiplier-only; Z990 for eCLK). https://www.techpowerup.com/355989/intel-nova-lake-reportedly-loses-arrow-lakes-soc-clock-tuning
- *`missed:`* **Harvard MadSys HybridInference / Nimbus** (`arXiv:2612.26123`, submitted 2026-12-16 08:16 UTC; repo created Jul 2025, latest release Dec 18; HN surfaced 2026-12-20 16:47 EST) — open-source local-first gateway offloading burst requests to cloud APIs to preserve SLOs (-87.3% remote cost vs all-cloud, SLO violations 50.3% → 0.23% vs all-local). https://arxiv.org/abs/2612.26123

---

## Coverage notes

- **Manifest tally:** **17 substantive verified units** (1 AI hardware/silicon [new] · 1 indie base-model release [new] · 9 standalone community-spin/quantization items [6 new + 3 updates] + 1 five-item edge/RDNA4/16GB spin bundle [new] · 5 inference-software/benchmark units [4 new + 1 update]) = **13 new + 4 updates**, plus **1 also-noted HF churn bundle** (**18 reported entries** total) and **2 first-time `missed:` footnotes** (excluded from qualifying count). **0 re-listed events.**
- **Ledger dedupe & suppressions:** **18 suppressed** as already-reported, previously-footnoted, pre-window, or out-of-scope — including 6 repeat `missed:` items (AMD Ryzen AI Max+ PRO 495 + SSD Engram Tom's Dec 20 07:50 EST, Kioxia TIP, Noetra, SK hynix CEO, ASUS UGen B70 review, MAXSUN Z990I MCIO), UCSC 2.5W MatMul-free LM / Loihi 2 (Tom's Dec 20 10:10 EST pre-window + older Nature paper), UW-Madison Quail blog (Dec 14), Google Model Specializer blog (Dec 18), DeepSeek 3FS (old repo), GPUDojo (`02:54 UTC` pre-window snapshot), Linux 7.4 kernel release (no major new AI-silicon highlights), Intel SVT-AV2 (video codec), and 5 policy/datacenter-power/runtime items (US Entity List Tokyo firms, Senate AI OVERWATCH/MATCH/Chip Security Acts, CBS chip-diversion cable, SemiAnalysis Inner Mongolia 34GW, Bun v1.5).
- **Index & API coverage:**
  - **Exhaustive:** Hugging Face `createdAt` single-page sweep (1,000 fetched, **711 in-window repos**, oldest `16:12Z` past start); GitHub commits+releases across 51 checked repos (**14 active** with in-window commits/tags: `llama.cpp`, `vllm`, `sglang`, `TensorRT-LLM`, `Strata`, `Basalt`, `unsloth`, `InferenceX`, `chonk.cpp`, `FastFlowLM`, `pytorch`, `vllm-omni`, `amd/gaia`, `lemonade`; 0 commits in 18 named watch repos: `ollama`, `mlx`, `ComfyUI`, `transformers`, `ik_llama.cpp`, `flashinfer`, `exllamav3`, `ktransformers`, `omlx`, `Anemll`, `ROCm/aiter`, `modular`, `mlx-lm`, `mlx-vlm`, `koboldcpp`, `LocalAI`, `whisper.cpp`, `diffusers`; remaining extra aliases returned 404/renamed); HN Algolia API (210 in-window stories, 17 keyword-matched, all walked).
  - **Swept web indexes:** Techmeme river, Tom's Hardware RSS, TechPowerUp news archive, Phoronix, ServeTheHome, The Register Atom, VideoCardz (database page), Chips and Cheese, SemiAnalysis, HF blog/papers/trending, NVIDIA blog, The Open Weights, llm-stats.
  - **Dead ends / limitations:** `r/LocalLLaMA` anonymous Atom feed HTTP 404 (standing two-strike); DuckDuckGo search intermittently empty (`nous` fallback used for `lore.kernel.org` PR check, 0 results — CXL 3.0 PR anchored solely via Phoronix); `eidonix` FLARE payloads reside on `gb202` branch (not `main` tree API).
  - **Zero-change note:** Voice edition disabled (`--no-audio`) and hero banner generation paused per standing directives.
