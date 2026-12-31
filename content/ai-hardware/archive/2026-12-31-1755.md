# AI Hardware & Local Models Brief — Dec 31, 2026 (17:45 ET)
Window: 2026-12-31 12:45 EST → 2026-12-31 17:45 EST

TL;DR
- Unsloth merged a Qwen4-35B-A3B expert-cache fix that reads long prompts about 4.0× faster on a Tesla T4 with ≤16 GB RAM and writes 1.4–2.1× faster.
- Unsloth also enabled faster llama.cpp kernels for NemoChonk Nano 95B on a single Radeon AI PRO R9700 (32 GB, ROCm): about 17% faster generation, 88.4→105.1 tok/s on short questions.
- SGLang shipped Blackwell decode gains (+10.48% on one B200, Qwen3-8B) and B300 DeepEP dispatch tuning, plus gfx950 tuned BF16 GEMM tables for gpt-oss TP4 and Muse Spark TP2.
- New local weights landed: a 44.1 GB Muse-Glimmer-1.5-30B Pi-Coder Sec RLVR safetensors set, IteraCoder-4B v8 GGUF/FP8, and a 54.0 GB NemoChonk EXL3 4.14 bpw package.

## Inference software and benchmarks

**Unsloth: Qwen4 Q4 reads long prompts about 4× faster on Tesla T4 / low-RAM Linux PCs**
Event date: 2026-12-31 (merged 19:40:24Z)
Qwen4-35B-A3B UD-Q4_K_XL previously started without an expert cache on a Linux PC with 16 GB of RAM or less and a Tesla T4, reading prompts in 512-token batches and re-reading missing experts from disk every batch. Studio now adds the expert cache and reads prompts in 1,024-token batches (`LLAMA_MOE_CACHE_MAP_FIT`). On a cloud Tesla T4 with 13 GB RAM and a slow disk, 8K prompts fell from 643/730 s to 158/183 s (4.0×), 32K prompts from 2,023 s to 548/560 s (3.7×), and post-prompt generation rose 3.8/3.5 → 5.4/5.1 tok/s.
Why it matters: this moves a 20.4 GB expert file from disk-bound prefill to cache-assisted prefill on hardware that cannot hold the experts in RAM — a real fit change for low-RAM local inference, not just a kernel micro-opt.
Local inference: Tesla T4 (16 GB) + ≤16 GB host RAM; Qwen4-35B-A3B UD-Q4_K_XL.
Source: Unsloth PR #29159, merged 2026-12-31T19:40:24Z — https://github.com/unslothai/unsloth/pull/29159

**Unsloth: NemoChonk Nano 95B writes about 17% faster on Radeon AI PRO R9700 (ROCm)**
Event date: 2026-12-31 (merged 20:33:40Z)
Studio now turns on several faster llama.cpp writing kernels for NemoChonk Nano 95B UD-IQ2_XXS with the Q8_0 MTP file and 2 drafts on one Radeon AI PRO R9700 (32 GB, Linux/ROCm). Short questions went 88.4→105.1 tok/s (1.19×), chat 85.4→102.4 (1.20×), and rewriting 130.2→155.0 (1.19×); overall 1.175× at temperature 0 and 1.158× at 0.7, with prompt speed unchanged (0.99–1.00×).
Why it matters: a single 32 GB AMD card now fits a 95B MoE at usable generation speed without multi-GPU plumbing.
Local inference: Radeon AI PRO R9700 32 GB (ROCm); NemoChonk Nano 95B UD-IQ2_XXS.
Source: Unsloth PR #29166, merged 2026-12-31T20:33:40Z — https://github.com/unslothai/unsloth/pull/29166

**Unsloth: Qwen4 UD-Q4_K_XL writes 12% faster on Linux 16 GB RTX 50 cards**
Event date: 2026-12-31 (merged 20:49:58Z)
On Linux with one 16 GB RTX 50 card behind PCIe 4 x16, PCIe 5 x8 or faster, Qwen4-35B-A3B UD-Q4_K_XL now writes about 1.12× as fast and reads prompts about 1.10× as fast at the same 65,536-token context, chat count and drafter. Chat memory now starts at 8,192 tokens and lends the rest to the expert cache (`LLAMA_KV_LEND`), returning it after a long chat.
Why it matters: the gain comes from reclaiming KV memory for expert cache on exactly the 16 GB class most local users have, not from a new quant tier.
Local inference: RTX 5070 Ti-class 16 GB (PCIe 4 x16+); Qwen4-35B-A3B UD-Q4_K_XL.
Source: Unsloth PR #29139, merged 2026-12-31T20:49:58Z — https://github.com/unslothai/unsloth/pull/29139

**Unsloth: Qwen4 writes faster on Windows when a desktop uses part of a 32 GB RTX 50 card**
Event date: 2026-12-31 (merged 18:15:49Z)
On Windows with a 32 GB RTX 50 card, Qwen4-35B-A3B UD-Q4_K_XL writes 1.05×–1.12× as fast when other programs leave about 27,800–28,672 MiB free. On an RTX 5090 (28,000 MiB free, 160,512-token context, MTP drafter, 8-bit K/V), short-text generation rose 374→394 tok/s, three-turn chat 360→396 tok/s, and post-16K-prompt generation 283→318 tok/s; 261 of 261 replies matched.
Why it matters: this closes the "desktop uses part of the card" gap — previously eight write settings were missing in that regime.
Local inference: RTX 5090 32 GB class (Windows, shared desktop); Qwen4-35B-A3B UD-Q4_K_XL.
Source: Unsloth PR #29141, merged 2026-12-31T18:15:49Z — https://github.com/unslothai/unsloth/pull/29141

**Unsloth: NemoChonk context now fits on RTX Spark, Strix Halo and other unified-RAM PCs**
Event date: 2026-12-31 (merged 19:57:18Z)
Auto previously planned 1,048,576 tokens for NemoChonk Nano 95B on an RTX Spark but counted only 41 GiB while the start needed about 49 GiB, leaving Windows only 3 GiB to give. The fix counts the score table beside the attention mask and llama.cpp's host mask copy (8 GiB instead of 2 GiB at 1,048,576 tokens, model + drafter). Planned context on RTX Spark 64 GB fell to 759,040 and on Strix Halo 64 GB to 933,888 (ROCm) / 823,552 (Vulkan); 128 GB systems keep 1,048,576.
Why it matters: unified-memory PCs were over-committing context and failing at load; this is a fit fix, not a speed claim.
Local inference: RTX Spark / Strix Halo / DGX Spark unified-RAM GPUs; NemoChonk Nano 95B UD-IQ2_XXS.
Source: Unsloth PR #29174, merged 2026-12-31T19:57:18Z — https://github.com/unslothai/unsloth/pull/29174

**llama.cpp: SYCL DPAS Flash Attention stops at the last valid K/V row — Arc Pro B60 prefill +15–23%**
Event date: 2026-12-31 (merged 18:20:00Z)
During Qwen4 sparse-attention prefill, each group of eight tokens shares one K/V row list. The SYCL DPAS Flash Attention kernel now stops at each list's last valid entry, skipping redundant trailing-padding work. Qwen4-35B-A3B UD-Q4_K_M prefill (`pp1024`) on an Arc Pro B60 rose from 1,257→1,499 tok/s (q8_0, depth 0), 1,160→1,422 (depth 4096), and 1,106→1,274 (depth 32768); decode was unchanged within noise.
Why it matters: Intel Arc prefill for Qwen4 sparse attention gets a double-digit gain with no output change.
Local inference: Intel Arc Pro B60; Qwen4-35B-A3B UD-Q4_K_M.
Source: llama.cpp PR #36074, merged 2026-12-31T18:20:00Z — https://github.com/ggml-org/llama.cpp/pull/36074

**SGLang: small-batch BF16 GQA decode pipelined on Blackwell — +10.5% on one B200**
Event date: 2026-12-31 (merged 20:49:22Z)
Grouped GQA decode now uses five Triton pipeline stages instead of two on SM100/SM103 for BF16 batches of up to four requests with ≥4 query heads per KV head and head dimension 128. On one B200 with Qwen3-8B (TP1, 19,154 input tokens), output rose 65.75→72.63 tok/s (+10.48%) and 65.87→72.56 (+10.15%) across two workloads.
Why it matters: small-batch decode was waiting on indirect K/V loads; the pipeline change recovers about a tenth of throughput on Blackwell.
Local inference: B200 (SM100); Qwen3-8B TP1.
Source: SGLang PR #61058, merged 2026-12-31T20:49:22Z — https://github.com/sgl-project/sglang/pull/61058

**SGLang: B300 DeepEP intranode dispatch tuned for 80 SMs**
Event date: 2026-12-31 (merged 18:15:30Z)
DeepEP normal-mode dispatch/combine previously only matched B200 (SM10.0, 64 SMs); on single-host 8× B300 (SM10.3, 148 SMs) it fell back to a 20-SM default, leaving intranode NVLink dispatch/combine heavily SM-bound (~2.0 ms per MoE layer at M=4096). The new per-arch spec table sets B300 to num_sms=80, nvl_buffer_size=64 (40 channels × 64 = 2,560 NVL slots/rank, same buffer footprint as B200's 32×80).
Why it matters: single-host B300 MoE dispatch was running a B200-shaped config on a larger chip.
Local inference: 8× B300 single-host (SM103); MoE dispatch/combine.
Source: SGLang PR #61136, merged 2026-12-31T18:15:30Z — https://github.com/sgl-project/sglang/pull/61136

**SGLang: tuned gfx950 BF16 GEMM tables for gpt-oss TP4 and Muse Spark TP2**
Event date: 2026-12-31 (merged 19:17:48Z / 19:17:04Z)
On gfx950 (256 CUs), gpt-oss-120b's dense BF16 attention GEMMs missed aiter's tuned table at TP4 and ran the default path; a new 117-row table (99 FlyDSL + 18 torch) covers qkv_proj (M 4–6144) and o_proj (M 80–1280, with/without bias). Muse Spark Open's BF16 QKV projection and three DFlash2 draft GEMMs had no TP2 rows at any decode width; a new 44-row FlyDSL table covers them. Rows were kept only if ≥5% faster than today's path in cache-cold timings with relative L2 error ≤2^-8.
Why it matters: AMD gfx950 serving was falling back to untuned torch.mm for these shapes — now tuned for the TP2/TP4 splits actually used.
Local inference: AMD gfx950 (MI355X-class); gpt-oss-120b TP4, Muse Spark Open TP2.
Source: SGLang PR #63671, merged 2026-12-31T19:17:48Z — https://github.com/sgl-project/sglang/pull/63671
Source: SGLang PR #63664, merged 2026-12-31T19:17:04Z — https://github.com/sgl-project/sglang/pull/63664

**vLLM: Nemotron Shortcut Blackwell perf — one-sided all-to-all, single-graph MTP drafts, fused GDP prefill conv**
Event date: 2026-12-31 (merged 18:06:17Z)
On Blackwell, Nemotron Shortcut now accepts `--all2all-backend flashinfer_nvlink_one_sided` (each token sent only to ranks holding its experts), overlaps one-sided dispatch/combine on a side stream, replays all MTP draft decode steps as one CUDA graph via `update_draft_decode_metadata`, and fuses the GDP prefill conv (causal conv + head split + q/k L2 norm) into one kernel on SM100/SM103. A start-up race under data parallelism was also fixed.
Why it matters: multi-node expert parallelism no longer all-gathers every token to every rank, and draft steps stop rebuilding attention metadata per step.
Local inference: Blackwell multi-node (SM100/SM103); Nemotron Shortcut.
Source: vLLM PR #77301, merged 2026-12-31T18:06:17Z — https://github.com/vllm-project/vllm/pull/77301

**Unsloth: tensor-parallel GRPO about 20% faster — frozen weights gathered once**
Event date: 2026-12-31 (merged 21:49:02Z)
With `UNSLOTH_PARALLEL=tp=2`, GRPO previously gathered the whole model (including frozen base weights) on every GPU before each rollout and re-recorded decoder CUDA graphs at new addresses. Frozen weights now stay on the GPU across rollouts when there is room (with a checksum check before reuse), and LoRA weights are gathered into the same place so graphs stay valid.
Why it matters: repeated gather/teardown of frozen weights was pure overhead in TP GRPO.
Local inference: 2-GPU tensor-parallel GRPO training; any MoE model.
Source: Unsloth PR #29187, merged 2026-12-31T21:49:02Z — https://github.com/unslothai/unsloth/pull/29187

**Unsloth: GTX 16 image models fixed — SDXL Turbo no longer NaNs, Z-Image-Turbo ~3.3× faster**
Event date: 2026-12-31 (merged 21:23:42Z / 21:42:40Z)
On a GTX 1660 Ti (no tensor cores), Studio used 16-bit maths for image matrix products — SDXL Turbo failed with NaN and Z-Image-Turbo Q4_K_M took 663 s per 1024×1024 picture. Studio now does image/video matrix products, convolutions and attention in 32-bit on these chips (models stay in 16-bit in memory): SDXL Turbo 512×512 went from failing to 3.4 s/picture, and Z-Image-Turbo from 84.7 s/step to 22.0 s/step. A second fix makes INT8 products work at 1024×1024 by splitting into 32/64/96-row chunks: INT8 went from failing to 131/113 s per picture.
Why it matters: a whole class of cheap legacy cards (GTX 1630/1650/1660) was unusable for diffusion in Studio.
Local inference: GTX 1660 Ti 6 GB; SDXL Turbo / Z-Image-Turbo Q4_K_M / INT8.
Source: Unsloth PR #29143, merged 2026-12-31T21:23:42Z — https://github.com/unslothai/unsloth/pull/29143
Source: Unsloth PR #29156, merged 2026-12-31T21:42:40Z — https://github.com/unslothai/unsloth/pull/29156

**TensorRT-LLM: BF16 FlashAttention-4 vision-context backend for SM103**
Event date: 2026-12-31 (merged 17:49:37Z)
An opt-in BF16 FA4 vision-context backend (`flash_attn4_context`) targets 16 heads, head dimension 72, full-mask, eager, cache-free requests on SM103, enabled via `TLLM_FMHA_LIBS=+flash_attn4_context`. FA4 generation and shared-prefix libraries are also enabled on SM103, widening scope beyond vision.
Why it matters: SM103 vision attention now has a dedicated FA4 path instead of falling back to generic FMHA selection.
Local inference: SM103 (GB300-class); vision-context workloads.
Source: TensorRT-LLM PR #24956, merged 2026-12-31T17:49:37Z — https://github.com/NVIDIA/TensorRT-LLM/pull/24956

## Model releases

**Muse-Glimmer-1.5-30B Pi-Coder Sec RLVR — new 44.1 GB safetensors set**
Event date: 2026-12-31 (created 22:31:24Z)
A new 12-shard safetensors set (44.12 GB total) tagged muse_glimmer / image-text-to-text, Apache-2.0, with chat template, generation config and 21 files. No benchmark numbers were in the API metadata.
Why it matters: a fresh Muse-Glimmer coding/security RLVR variant with full weights, not just a LoRA.
Local inference: 44.1 GB total — fits 48 GB+ GPU or 64 GB unified-memory Mac with host offload; not a 16 GB card.
Source: Hugging Face — https://huggingface.co/schaoufi/Muse-Glimmer-1.5-30B-Pi-Coder-Sec-RLVR (created 2026-12-31T22:31:24Z)

**IteraCoder-4B v8 — GGUF ladder + FP8 safetensors**
Event date: 2026-12-31 (created 22:13:46Z / 22:18:41Z)
GGUF files: Q4_K_M 2.82 GB, Q6_K 3.56 GB, Q8_0 4.61 GB (10.99 GB total), Apache-2.0, tagged for ollama / LM Studio / llama.cpp. The FP8 safetensors set has a merge manifest and quant chart (22 files).
Why it matters: a 4B coder with a full GGUF ladder plus FP8 — small enough for 8 GB cards at Q4_K_M.
Local inference: 8 GB+ GPU at Q4_K_M (2.82 GB); 16 GB at Q8_0.
Source: Hugging Face — https://huggingface.co/IteraCompute/IteraCoder-4B-v8-GGUF (created 2026-12-31T22:18:41Z)
Source: Hugging Face — https://huggingface.co/IteraCompute/IteraCoder-4B-v8-FP8 (created 2026-12-31T22:13:46Z)

**Agnes-3.1-Flash MXFP4 — update on the Dec 31 07:45 Agnes-3.1-Flash base**
Event date: 2026-12-31 (created 21:08:57Z)
A 47.76 GB MXFP4 safetensors set (11 shards, 44 files), Apache-2.0, with detector/config/encoding scripts — a quantized MXFP4 build of the Agnes-3.1-Flash base reported this morning.
Why it matters: MXFP4 makes the large Agnes Flash weights reachable on multi-GPU or large-unified-memory setups instead of the 127 GB full set.
Local inference: 47.8 GB total — 2×24 GB GPUs or 64 GB+ unified memory; not single 16 GB.
Source: Hugging Face — https://huggingface.co/IteraCompute/Agnes-3.1-Flash-MXFP4 (created 2026-12-31T21:08:57Z)

**Qwen4-35B-A3B FP4 Superalloy — Apple Silicon Metal4 build**
Event date: 2026-12-31 (created 21:20:49Z)
A 17.3 GB total (995 files) FP4 build tagged superalloy / metal4 / apple-silicon / m5-ultra / m5-max, Apache-2.0, with per-layer safetensors and an apple10-metal4-tp1 deployment.
Why it matters: FP4 on Metal4 is the Apple-silicon path for a 35B MoE that would otherwise need ~70 GB in BF16.
Local inference: Apple M5 Max / M5 Ultra (Metal4); 17.3 GB package.
Source: Hugging Face — https://huggingface.co/JMNI-Labs/Qwen4-35B-A3B-FP4-Superalloy (created 2026-12-31T21:20:49Z)

**NemoChonk Nano 95B EXL3 4.14 bpw (SC-H8) — 54.0 GB package with eval**
Event date: 2026-12-31 (created 21:49:41Z)
A 53.97 GB EXL3 package (8 shards, 30 files) with eval JSONs and an h8 recipe, tagged exllamav3 / MTP / mul1.
Why it matters: a higher-bit (4.14 bpw) EXL3 tier for NemoChonk Nano than the FITQ2 2.8 bpw line, with published eval artifacts.
Local inference: 54.0 GB — 2×24 GB GPUs or 64 GB unified memory; EXL3 engine.
Source: Hugging Face — https://huggingface.co/leventct/NemoChonk-Nano-95B-A7B-EXL3-4.14bpw-SC-H8 (created 2026-12-31T21:49:41Z)

**Uraion-2.0-35B MLX oQ5e / oQ3.5e — 41.9 GB MLX quant**
Event date: 2026-12-31 (created 22:18:17Z / 22:42:40Z)
MLX safetensors sets tagged qwen4_moe, 5-bit (oQ5e, 41.89 GB total, 9 shards) and 3-bit (oQ3.5e, 7 shards).
Why it matters: Apple-silicon MLX tiers for a 35B MoE at 3–5 bit.
Local inference: Apple Silicon MLX; 41.9 GB at oQ5e — 48 GB+ unified memory.
Source: Hugging Face — https://huggingface.co/UraionLabs/Uraion-2.0-35B-MLX-oQ5e (created 2026-12-31T22:18:17Z)
Source: Hugging Face — https://huggingface.co/UraionLabs/Uraion-2.0-35B-MLX-oQ3.5e (created 2026-12-31T22:42:40Z)

## Community spins and quantizations

**PrismNumPy-27B GGUF — 16.74 GB Q4_K_M**
Event date: 2026-12-31 (created 22:18:46Z)
A single Q4_K_M GGUF (16.74 GB), Apache-2.0, tagged numpy / scipy / scientific-computing / python / execution-verified.
Why it matters: a 27B scientific-computing spin in a single 16.7 GB file for llama.cpp.
Local inference: 16 GB GPU (Q4_K_M 16.74 GB — tight; 24 GB comfortable).
Source: Hugging Face — https://huggingface.co/flintglass/PrismNumPy-27B-GGUF (created 2026-12-31T22:18:46Z)

**Gemma-4-26B-A4B PrismDev v4 GGUF — 16.8 GB Q4_K_M**
Event date: 2026-12-31 (created 21:39:17Z)
A single Q4_K_M GGUF (16.8 GB), Apache-2.0, tagged llama.cpp / ollama / devops.
Why it matters: a Gemma-4 26B-A4B devops spin in one 16.8 GB file.
Local inference: 16 GB GPU (tight) / 24 GB comfortable.
Source: Hugging Face — https://huggingface.co/flintglass/Gemma-4-26B-A4B-PrismDev-v4-GGUF (created 2026-12-31T21:39:17Z)

**Qwen4-20B-A3B pruned uncensored GGUF — 12.57 GB Q4_K_M + Q8_0 split**
Event date: 2026-12-31 (created 21:49:12Z)
A 12.57 GB Q4_K_M pruned GGUF plus a Q8_0 split pair and a repair LoRA, Apache-2.0, tagged 16GB / prune.
Why it matters: a pruned 20B Qwen4 variant aimed at 16 GB cards.
Local inference: 16 GB GPU at Q4_K_M (12.57 GB).
Source: Hugging Face — https://huggingface.co/PavelH-cz/Qwen4-20B-A3B-Uncensored (created 2026-12-31T21:49:12Z)

## Coverage notes
- Verified count: 22 report units (13 inference-software, 6 model-release, 3 community-spin; Uraion oQ5e+oQ3.5e counted as one unit, GTX16 two PRs counted as one unit). All items have in-window GitHub merged_at or Hugging Face createdAt timestamps; lead stories were read from PR bodies / HF API metadata.
- Ledger dedupe: 1 suppression — Agnes-3.1-Flash MXFP4 is labeled as an update on the Dec 31 07:45 Agnes-3.1-Flash base entry rather than a new item. No other ledger collisions.
- Dead ends / exclusions: Timothy-Wong Agent-Venus-35BA3B-GSQ-RCO-GGUF and wrldsuksgo2mars NemoChonk FITQ2-2.8bpw-auto and mtaelp Agnes-3.1-Pro-NVFP4-Basalt were skeleton repos with no weight files (only README / prof / .gitattributes) — excluded. HF catalog was screened across 400 createdAt-sorted records; most were SLM-Records / test repos. News-site searches (Tom's / VideoCardz / TechPowerUp / Phoronix) returned no in-window hardware items.
- No "Just missed the window" footnotes this run.
