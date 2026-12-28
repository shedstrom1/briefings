# AI Hardware & Local Models Brief — 2026-12-28 17:45 EST

Window: 2026-12-28 12:45 EST → 17:45 EST (17:45–22:45 UTC). New items only; previous fire: 12:45 EST.

## TL;DR
- Intel is projected to remain the largest customer for ASML High-NA EUV systems through 2029, with eight systems in the schedule and future EXE:5200C/D deliveries for 14A/10A.
- NVIDIA released an official Dory2.0-4B NVFP4 GGUF: a 4B looped model with a 256K context and a ~4.64 GB file for local llama.cpp use.
- Inferrax published `.rax` Apple Silicon packages for Inkling-2-Mini, Muse Glimmer 1.5, Qwen4-35B-A3B and Mistral Large 5 95B-A7B, with bounded expert residency and bundled speculative decoding.
- llama.cpp merged CUDA few-row MMQ for FP8 MoE, with kernel-level gains up to 6.48× on Blackwell; SGLang made EAGLE draft D2H asynchronous on the PP local-result path, cutting TTFT by up to ~11% in the author's 8×H200X test.
- Community quant wave: Kintsugi2-35B-A3B, spellbreak's uncensored NemoChonk Nano, FrugalSDCPP INT4 image/video files, and a provenance-caveated Broken-Rei-24B ladder.

## AI hardware and silicon

**Intel projects eight High-NA EUV systems through 2029**

Event date: 2026-12-28 14:25 ET (TechPowerUp).

ProcessWindow projections have Intel remaining the largest customer for ASML High-NA EUV lithography through 2029, with eight systems in the schedule. Two EXE:5000 machines were delivered in Q4 2024 and one EXE:5200B in Q4 2025; five more are expected through 2029, beginning with EXE:5200C in Q2 2027 for D1X Mod 3, another in Q1 2028 for Fab 27 Mod 1 in Ohio, and three EXE:5200D machines in Q3 2029 across Fab 27 Mod 1/2 and D1X Mod 4 in Oregon. The current four systems support 18A and 14A work; the projections extend through 14A research and the planned 10A node. Samsung is expected to account for six machines, TSMC four, SK hynix and Micron one each, plus one each for NanoTech Albany and Elon Musk's TeraFab.

**Why it matters:** this is advanced-node capacity for future AI accelerators, not a consumer or local-inference product launch. It matters to the supply chain for next-generation AI silicon and to anyone tracking where High-NA capacity will be installed.

**Local inference:** no direct device or VRAM target; this concerns advanced-node AI accelerator/fab capacity (18A/14A/10A), not a 16 GB-class consumer card.

Source: TechPowerUp, “Intel to Remain the Biggest Buyer of High-NA EUV Systems Through 2029,” 2026-12-28 14:25 ET — https://www.techpowerup.com/356200/intel-to-remain-the-biggest-buyer-of-high-na-euv-systems-through-2029

## Model releases

**NVIDIA releases Dory2.0-4B NVFP4 GGUF for llama.cpp**

Event date: HF repository created 2026-12-28 18:57:24Z; release commit 19:18:10Z (14:18:10 ET). This is an update on the previously reported Dory2.0-4B BF16 GGUF conversion.

NVIDIA's official 4B looped hybrid Gated DeltaProduct model is now available as an NVFP4 GGUF with up to 256K context and OpenMDW-1.1 licensing. The GGUF file is 4,640,014,976 bytes (~4.64 GB). The model card says loop count can be adjusted per request: at four loops, AIME25 rises from 74.8 to 94.6 and SWE-bench Verified from 47.1 to 65.5; last-loop KV caching keeps the cache at the one-loop footprint, and the same checkpoint can draft at one loop and verify at a higher loop count.

**Why it matters:** this gives local users an official small-footprint NVFP4 option with adjustable inference compute, rather than relying only on community conversions.

**Local inference:** the ~4.64 GB GGUF fits a single 16 GB GPU or Apple Silicon/CPU with llama.cpp; no multi-GPU requirement is stated.

Sources: Hugging Face model card, release date 2026-12-28 — https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-NVFP4-GGUF ; HF tree API, release commit 2026-12-28 19:18:10Z — https://huggingface.co/api/models/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-NVFP4-GGUF/tree/main?recursive=true&expand=true

## Community spins and quantizations

**Inferrax publishes `.rax` Apple Silicon packages for four models**

Event date: initial release commits 2026-12-28 22:21:20–24Z (17:21:20–24 ET). These are custom `.rax` v1 checkpoints with bundled DFlash2/DSpark and persistent SSD prefix caching; the benchmarks below are author-reported on an Apple M5 Max with 64 GiB unified memory, not independent measurements.

| Package | Verified package and hardware fit | Source / initial release commit |
|---|---|---|
| [Inkling-2-Mini-rax](https://huggingface.co/Inferrax/Inkling-2-Mini-rax) | 17.64 GiB total, native mixed NVFP4 + MXFP8, DFlash2 and DSpark. Up to 207 tok/s short decode and 150 tok/s at 16K with DFlash2; a 16 GiB Mac mode uses 9.4–10.0 GiB peak RAM at 24.4–25.5 tok/s. | Initial release 2026-12-28 22:21:22Z |
| [Muse-Glimmer-1.5-30B-rax](https://huggingface.co/Inferrax/Muse-Glimmer-1.5-30B-rax) | 21.40 GiB total, native 4-bit affine + DFlash2. Author reports +18–73% decode versus Apple MLX, 87.5 tok/s at 4K and 68.7 tok/s at 131K; plain mode fits 24 GiB Macs at 14.5–17.3 GiB. | Initial release 2026-12-28 22:21:21Z |
| [Qwen4-35B-A3B-rax](https://huggingface.co/Inferrax/Qwen4-35B-A3B-rax) | 30.69 GiB total, native 4-bit affine MoE + vision + DFlash2. Up to 320.6 tok/s short coding decode; 8.0–8.6 GiB at a 4 GiB expert cap or 12–13 GiB at 8 GiB, fitting 16–24 GiB Macs. | Initial release 2026-12-28 22:21:20Z |
| [Mistral-Large-5-95B-A7B-mxfp4-rax](https://huggingface.co/Inferrax/Mistral-Large-5-95B-A7B-mxfp4-rax) | 44.93 GiB total, MXFP4-prepacked shared projections + native MTP. About 23 GiB RAM on 32–36 GiB Macs, up to 160.1 tok/s warm decode at a 28 GiB cap; a 24 GiB Mac uses 16.08 GiB at a 12 GiB cap. | Initial release 2026-12-28 22:21:24Z |

**Why it matters:** these packages change what fits on Apple Silicon by bounding expert residency and streaming prefix state to SSD. They are not stock llama.cpp GGUFs; the custom Inferrax runtime and author benchmarks need independent validation.

**Local inference:** Apple Silicon M1–M5 Macs, with the specific RAM classes listed above. The separate DeepSeek-V4.1-Flash `.rax` package was excluded because its initial release commit was after the window.

**spellbreak releases uncensored NemoChonk Nano GGUF + MTP**

Event date: repository created 2026-12-28 21:52:15Z; model card 22:11:15Z; weights batch 22:40:02Z; sidecars 22:41:00Z.

spellbreak's uncensored attention-only fine-tune of Mistral 5 Nano Preview (NemoChonk-Nano-95B-A7B) is a 95.2B-total / 6.7B-active MoE with a 1M context. The GGUF ladder includes BF16 at 58.02 GB, the recommended MXFP4_MOE at 53.38 GB, Q4_K_M at 61.18 GB, IQ3_XXS at 39.99 GB and IQ2_XXS at 29.29 GB, plus a 3.38 GB vision projector and 3.53 GB MTP sidecar. The author reports 45–63% MTP acceptance and up to 153.2 tok/s single-stream decode on one 96 GB RTX PRO 6000 Blackwell, with tensor verification across all 160 edited attention projections.

**Why it matters:** this is a new fine-tune with a hardware-specific quant ladder, not merely another re-quant of the base model.

**Local inference:** IQ2_XXS targets 32 GB GPUs; IQ3_XXS targets 48 GB GPUs or 64 GB Macs; the full MXFP4 + vision + MTP configuration was tested on a 96 GB RTX PRO 6000.

Sources: Hugging Face model card — https://huggingface.co/spellbreak/NemoChonk-Nano-95B-A7B-Preview-uncensored-GGUF ; HF tree API, weights batch 2026-12-28 22:40:02Z and sidecars 22:41:00Z — https://huggingface.co/api/models/spellbreak/NemoChonk-Nano-95B-A7B-Preview-uncensored-GGUF/tree/main?recursive=true&expand=true

**mradermacher publishes Kintsugi2-35B-A3B GGUF ladder**

Event date: repository created 2026-12-28 21:19:38Z; in-window files through 22:42:06Z. The base checkpoint was created on 2026-12-26 and is therefore pre-window; this is the new quant event.

The static GGUF ladder for Schneewolf Labs' Kintsugi2-35B-A3B Qwen4 MoE fine-tune includes Q2_K at 25.58 GB, Q3_K_S at 27.82 GB, Q3_K_M at 29.48 GB, Q3_K_L at 30.89 GB, Q4_K_S at 35.21 GB, Q4_K_M at 36.58 GB, Q6_K at 51.73 GB and Q8_0 at 60.33 GB, plus multimodal projectors. The license is Apache-2.0 and the GGUF metadata advertises a 1M context. Q5_K_S appeared at 22:55:41Z, after the window, and is excluded.

**Why it matters:** the broad size ladder gives local MoE users a choice between a ~26 GB low-bit build and a ~60 GB high-quality build.

**Local inference:** Q2_K/Q3_K_S need roughly a 32 GB class device or host offload; Q4_K_S/M need roughly a 48 GB class device; Q8_0 needs roughly an 80 GB+ device or host offload.

Sources: Hugging Face model card — https://huggingface.co/mradermacher/Kintsugi2-35B-A3B-GGUF ; HF tree API with per-file upload timestamps — https://huggingface.co/api/models/mradermacher/Kintsugi2-35B-A3B-GGUF/tree/main?recursive=true&expand=true

**FrugalSDCPP ships verified INT4/INT8 image and video quant files**

Event date: verified payload uploads from 2026-12-28 21:34:07Z through 22:43:56Z. These are community conversions, not official releases; some cards carry non-commercial or other license restrictions.

| Package | Verified payload and hardware note | Source / upload timestamp |
|---|---|---|
| [Image-2.1-Turbo-INT8-INT4](https://huggingface.co/FrugalSDCPP/Image-2.1-Turbo-INT8-INT4) | INT4 3.67 GB; requires a 6.88 GB INT4 or 10.43 GB INT8 text encoder and 0.68 GB VAE. Author reports 11 s at 512/1024 on RTX 5060 8 GB and 141 s at 512 on GT 1030 2 GB. | INT4 uploaded 2026-12-28 22:43:51Z |
| [Z-Image-Turbo-ControlNet-INT8-INT4](https://huggingface.co/FrugalSDCPP/Z-Image-Turbo-ControlNet-INT8-INT4) | Tile lite INT4 0.51 GB / INT8 1.01 GB; Union lite INT4 0.51 GB / INT8 1.01 GB; Union 2602 INT8 3.36 GB. Union 2602 INT4 was uploaded after the window and is excluded. CPU-only author timings range from 83 s to 241 s depending on file. | In-window files uploaded 21:46:26Z–22:40:04Z |
| [Wan2.2-TI2V-5B-INT8-INT4](https://huggingface.co/FrugalSDCPP/Wan2.2-TI2V-5B-INT8-INT4) | INT4 2.64 GB; official 6.74 GB text encoder and VAE required. Author reports 46 s for a 2-second video, 1m52s for 5 seconds and 3m10s for 8 seconds on RTX 5060 8 GB. | INT4 uploaded 2026-12-28 22:35:44Z |
| [LTX-2.3-Distilled-INT8-INT4](https://huggingface.co/FrugalSDCPP/LTX-2.3-Distilled-INT8-INT4) | INT4 13.71 GB; requires the 8.05 GB Gemma-3-12B INT4 encoder plus projection/VAE files. Author specifies an 8 GB GPU and about 32 GB RAM; timings are 1.5–8 minutes for 3–15 second videos on RTX 5060 8 GB. | INT4 uploaded 2026-12-28 22:05:58Z |
| [Gemma-3-12B-Text-Encoder-INT8-INT4](https://huggingface.co/FrugalSDCPP/Gemma-3-12B-Text-Encoder-INT8-INT4) | INT4 8.05 GB text encoder for LTX-2.3; not a chat model. | INT4 uploaded 2026-12-28 22:30:27Z |

**Why it matters:** these files bring local image/video generation to small GPUs, but total memory includes the text encoder and VAE, and several licenses are non-commercial.

**Local inference:** RTX 5060 8 GB class for the author benchmarks; GT 1030 2 GB and CPU-only paths are also documented for selected files. Krea-2-Turbo INT4 was uploaded after the window and is excluded; FLUX.2-dev, FLUX.1-Kontext-dev and Qwen-Image-Edit-2511 had no model payload at fetch time and are excluded.

**Broken-Rei-24B GGUF ladder — provenance caveat**

Event date: repository created 2026-12-28 18:30:43Z; in-window file uploads through 22:08:12Z. Q5_K_S was uploaded at 22:46:55Z, after the window, and is excluded.

The new 24B-class ladder contains IQ4_XS at 12.76 GB, Q4_K_S at 13.55 GB, Q4_K_M at 14.33 GB, Q5_K_M at 16.76 GB, Q6_K at 19.35 GB, Q8_0 at 25.05 GB and a 20.1 MB imatrix file. The fetched repository has no README and does not identify a base checkpoint, so provenance is unverified; treat this as a community upload, not an endorsed model release.

**Why it matters:** the IQ4/Q4 tiers are relevant to 16 GB VRAM class systems before runtime overhead, while Q6/Q8 need more VRAM or host offload.

**Local inference:** IQ4_XS/Q4_K_S/Q4_K_M target a 16 GB class device; Q5_K_M is around the 16 GB boundary, and Q6_K/Q8_0 need roughly 24–32 GB+ or host offload.

Sources: Hugging Face repository — https://huggingface.co/Toxic6667/Broken-Rei-24B-GGUF ; HF tree API with per-file sizes and upload timestamps — https://huggingface.co/api/models/Toxic6667/Broken-Rei-24B-GGUF/tree/main?recursive=true&expand=true

## Inference software and benchmarks

**llama.cpp adds CUDA few-row MMQ for FP8 MoE**

Event date: PR #35548 merged 2026-12-28 18:39:09Z.

The PR adds F8_E4M3 `MUL_MAT_ID` few-row MMQ, avoiding the host-synchronized per-expert fallback and restoring CUDA Graph capture. Correctness passed on RTX PRO 5000 Blackwell and A10; the author's kernel-level A/B sweeps reach 6.48× on Blackwell and 2.46× on A10 for 128-expert top-8 shapes, with smaller shapes showing 1.29–4.48× gains.

**Why it matters:** this targets FP8 MoE serving on NVIDIA GPUs, especially Blackwell and DGX Spark-class systems. These are kernel benchmarks, not end-to-end tokens/second claims.

**Local inference:** tested on RTX PRO 5000 72 GB Blackwell and A10; relevant to RTX PRO 6000, DGX Spark and other NVIDIA MoE deployments.

Source: llama.cpp PR #35548, merged 2026-12-28 18:39:09Z — https://github.com/ggml-org/llama.cpp/pull/35548

**llama.cpp processes multiple Intel GATED_DELTA_NET columns per subgroup**

Event date: PR #35987 merged 2026-12-28 21:47:55Z.

Xe2 now uses four columns and Xe1 iGPUs two, sharing q/k loads; Intel also returns to two scalar reductions per token to fix an A770 regression. Author benchmarks show Arc Pro B70 Qwen3.8-27B prefill at 889→972 tok/s (pp512 at d8192), Qwen4-35B-A3B prefill at 2666→2973 tok/s, and Meteor Lake Qwen3.5-0.8B prefill at 1539→1749 tok/s, with decode roughly unchanged.

**Why it matters:** this is a concrete Intel Arc/iGPU prefill improvement for GDN models, rather than a generic Vulkan optimization.

**Local inference:** Arc Pro B70, Meteor Lake iGPU and A770; correctness tests also covered RTX 3090 and Radeon Pro VII.

Source: llama.cpp PR #35987, merged 2026-12-28 21:47:55Z — https://github.com/ggml-org/llama.cpp/pull/35987

**SGLang makes EAGLE draft D2H asynchronous on the PP local-result path**

Event date: PR #60032 merged 2026-12-28 21:53:05Z.

The default Mooncake PP>1 local-result path still performed four blocking CPU copies per prefill batch; the PR completes draft D2H copies asynchronously on the copy stream. On an 8×H200X test with GLM-5.3-Flash FP8, EAGLE/MTP and DSA, TTFT P50 improves by up to 10.8% (508.2→453.4 ms at c16_128), while prefill throughput rises 10.3% (17,171→18,944 tok/s at c8_2k N=40); other workloads range from -3.3% to +2.2%, with low-concurrency cases neutral.

**Why it matters:** this reduces disaggregated prefill/speculative-decoding latency on multi-GPU clusters.

**Local inference:** the author test is 8×H200X with Mooncake RDMA; this is a cluster result, not a single-card speed claim.

Source: SGLang PR #60032, merged 2026-12-28 21:53:05Z — https://github.com/sgl-project/sglang/pull/60032

### Also noted

- **SGLang adds measured MAGI-2 recipes for Ascend 950** — PR #62600 merged 2026-12-28 20:47:17Z. The eight-NPU cookbook covers streamed and resident DiT plus MXFP4 expert options; at 250 frames/100 steps, resident mixed precision takes 395.21 s versus 521.67 s for streamed MXFP8 (~24% faster), with about 88.5 GiB reserved memory. The author notes that quality comparisons are pending and Cache-DiT did not help in the measured runs. **Local inference:** 8× Ascend 950 NPUs for diffusion/video workloads. Source: https://github.com/sgl-project/sglang/pull/62600
- **vLLM allows NIXL pull with partial DCP** — PR #77578 merged 2026-12-28 18:32:01Z. The config gate requiring DCP=1 or DCP=TP is removed, enabling partial topologies such as TP8/DCP4↔TP8/DCP8; routing tests cover TP16, but no end-to-end benchmark is included. **Local inference:** distributed NIXL/Mooncake deployments with heterogeneous TP/DCP, not a single-GPU change. Source: https://github.com/vllm-project/vllm/pull/77578
- **TensorRT-LLM fixes low-latency LayerNorm variance NaN** — PR #24588 merged 2026-12-28 18:16:38Z. The variance calculation changes from squared row sum to squared mean, matching the non-low-latency kernel and fixing potential NaNs in `fused_add_rms_norm_quant` with `use_rms_norm=False`. The author had no GPU locally; CI passed. **Local inference:** NVIDIA low-latency kernels on B200/B300/GB300 CI lanes; this is a correctness fix, not a speed claim. Source: https://github.com/NVIDIA/TensorRT-LLM/pull/24588
- **llama.cpp adds AscendC GDN operator support** — PR #34803 merged 2026-12-28 22:14:24Z. The CANN implementation covers GATED_DELTA_NET on Ascend 910B and 310P with vector/chunk kernels and ACL graph support; operator-level tests pass 104/104 on 910B4 and 98/98 on 310P3, with no end-to-end model benchmark. **Local inference:** Ascend 910B4 and 310P3 NPUs. Source: https://github.com/ggml-org/llama.cpp/pull/34803
- **Kalino 0.2.3 fixes Windows voice-agent listening and stop** — GitHub release published 2026-12-28 18:38:54Z. It fixes Windows os error 997 and `kalino stop` not stopping the agent; macOS and Linux are unchanged from 0.2.2. Kalino 0.2.2 was published at 14:05:53Z, before the window, and is not counted. **Local inference:** Windows x64, Linux x86_64/arm64 and macOS Apple silicon, with self-hosted Qwen4 through an OpenAI-compatible endpoint and on-device speech recognition. Source: https://github.com/anycua/kalino/releases/tag/v0.2.3

## Coverage notes

- **Verified count:** 15 report units (6 lead + 9 also-noted). The Inferrax item contains 4 subpackages; the FrugalSDCPP item contains 5 verified subpackages. Counts are event/package units, not a count of every HF repository or PR.
- **Ledger dedupe:** 1 explicit already-reported candidate group was suppressed (the Uni-Merge-Qwen4-35B-A3B-General-10in1 base/quant group). No repeat “Just missed the window” footnotes were used.
- **Other exclusions (17 candidate groups):** pre-window VZMORE and GMKtec CES announcements, the pre-window underlying statement in Tom's Hardware's AI-chip-restrictions article, Stem Fission's pre-window initial commit/HF creation, Kalino 0.2.2, Inferrax DeepSeek-V4.1-Flash `.rax` (initial release 22:46:42Z), Shiftedx's post-window model-card update, FrugalSDCPP Krea-2-Turbo INT4 and Union 2602 INT4, three FrugalSDCPP repos with no model payload, Kintsugi2 Q5_K_S, Broken-Rei Q5_K_S, Xylolabs Agent-Venus MLX-3bit and Shiftedx AEON4-Cyber (both after the window end). HyperAccel's Bertha 500 CES item appeared in the TechPowerUp archive, but its canonical article could not be resolved after two searches; it is logged as a dead end, not verified.
- **Community lanes:** Reddit's anonymous Atom feed returned HTTP 404 for both the LocalLLaMA listing and search, so no Reddit items were used. HN Algolia was swept for local inference, open weights, AI hardware, llama.cpp and GGUF in the exact window; it surfaced Stem Fission (excluded as pre-window) and Kalino (only the in-window 0.2.3 fix was used), plus an out-of-scope ESP32 radio project.
- **Catalog coverage:** a Hugging Face `createdAt` sweep covered the newest ~1,000 records across the window, yielding 778 unique in-window repositories after dedupe; this is a partial catalog sweep, not a claim that every new HF upload was reviewed. GitHub merged-PR searches covered llama.cpp (31), vLLM (2), SGLang (14) and TensorRT-LLM (2) in the window; only decision-relevant items were elevated.
- **Window discipline:** post-window uploads and model-card updates were excluded rather than pulled into this edition. No audio was rendered; voice is disabled fleet-wide.
