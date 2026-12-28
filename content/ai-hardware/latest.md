# AI Hardware & Local Models Brief — 2026-12-28 07:45 ET

Window: 2026-12-27 17:45 EST → 2026-12-28 07:46 EST (07:45 ET scheduled fire; helper clock 07:46 EST). New items only: the underlying event date, not a later re-coverage, governs.

## TL;DR
- **Lablup released MIR-11B-preview/base**, an early from-scratch diffusion-LM checkpoint with AR, block-diffusion and self-speculative modes. It is Blackwell-datacenter-only in the validated setup; the card reports ~12 GB NVFP4/FP8 or ~24 GB BF16 weights plus kernels/KV, and a 5.9× code-decode result on one B200.
- **SK hynix reportedly names 3D-stacked DRAM “sHBM” and installs test equipment at Cheongju P&T6.** This is a material update to the previously reported 3D-DRAM roadmap, not a shipping product or a new concept.
- **SGLang merged Ascend NPU prefill optimizations for Qwen3.8-27B**, with author-reported TTFT gains around 17–24% but mixed P95/early-wave results. It also merged an in-place FP8 MoE requantization path that saves 1.5–7.0 GiB/GPU on large weight loads.
- Also verified: a 600 W Dynatron SP7 cooler, Biostar’s Wildcat Lake edge-AI motherboard, ConeML 1.38B, PrismDev-v3-9B + GGUF, and several ROCm/GB300 inference fixes.

## AI hardware and silicon

**SK hynix reportedly names 3D-stacked DRAM “sHBM” and installs test equipment**
- **Event:** Korean report 2026-12-28 15:01 KST (01:01 EST); TechPowerUp coverage 07:09 EST.
- Hankyung says SK hynix has chosen the name “sHBM” for 3D-stacked DRAM and is installing experimental equipment at its Cheongju P&T6 packaging plant. TechPowerUp describes DRAM stacked directly on compute dies and names DensityAI, Samsung and Micron efforts. This is an **update on previously reported 2026-11-25 `skhynix-3d-dram-2031-100layer`**, not a new concept or a shipping product.
- **Why it matters:** direct memory-compute integration could reduce data movement and change accelerator packaging and bandwidth economics. No customer, tapeout, production date or validated performance is given.
- **Local inference:** future data-center/accelerator packaging; no current RTX 5060 Ti 16 GB or DGX Spark fit and no consumer availability.
- Source: Hankyung, “[단독] SK하이닉스, ‘3D 적층 디램’ 넥스트 HBM으로 낙점…삼성과 정면 승부,” input 2026.12.28 15:01 KST — https://www.hankyung.com/article/202612285925i?login=B
- Source: TechPowerUp, “SK hynix Explores 3D DRAM Stacked Directly on Compute Dies as HBM Successor,” 2026-12-28 07:09 EST — https://www.techpowerup.com/356188/sk-hyn...ssor
- Source: The Hardware Signal, “The memory beside AI chips may not stay there,” 2026-12-28 — https://hardwaresignal.substack.com/p/255-the-memory-beside-ai-chips-may

**Dynatron J25 4U air cooler targets 600 W AMD SP7 Venice CPUs**
- **Event:** ServeTheHome feed 2026-12-27 22:55:06 UTC (17:55:06 EST).
- STH’s quick look describes a 4U tower air cooler rated 600 W at 30°C ambient, weighing 1,230 g, measuring 120.0 × 103.6 × 129 mm, with six heatpipes and a 102 mm fan, plus SP7 mounting hardware. It is intended for EPYC 9006 Venice SKUs rated up to 600 W, which STH says are hotter than the top Turin chips.
- **Why it matters:** high-TDP AI/server processors need adequate cooling; this is hardware enablement for dense inference racks and workstations, not a performance benchmark.
- **Local inference:** 4U server/rack cooling; no direct desktop-GPU fit.
- Source: ServeTheHome, “Dynatron J25 4U AMD SP7 Cooler Quick Look,” 2026-12-27 — https://www.servethehome.com/dynatron-j25-4u-amd-sp7-cooler-quick-look/
- Source: ServeTheHome feed, pubDate Sun, 27 Dec 2026 22:55:06 +0000 — https://www.servethehome.com/feed/

**Biostar BIWCL-IHT brings Wildcat Lake to thin Mini-ITX edge-AI systems**
- **Event:** TechPowerUp 2026-12-28 05:24 EST.
- The board supports Intel Wildcat Lake, multi-display outputs (HDMI, DisplayPort, USB-C and LVDS/eDP), dual 2.5GbE, three M.2 slots, 64 GB DDR5-6400 SO-DIMM, TPM 2.0, 9–24 V DC input and 0–60°C operation in a 170 × 170 mm Thin Mini-ITX form factor. TechPowerUp and Biostar’s product page corroborate the expansion and edge-use cases.
- **Why it matters:** a compact platform for kiosks, signage, industrial automation/HMI and local inference without a large workstation.
- **Local inference:** thin Mini-ITX edge box; CPU/iGPU/NPU class depends on the Wildcat Lake SKU, with no discrete GPU required for small models. No benchmark is supplied.
- Source: TechPowerUp, “Biostar Introduces the BIWCL-IHT Thin Mini-ITX Industrial Motherboard,” 2026-12-28 05:24 EST — https://www.techpowerup.com/356185/biostar-introduces-the-biwcl-iht-thin-mini-itx-industrial-motherboard
- Source: Biostar, BIWCL-IHT product page — https://www.biostar.com.tw/app/en/ipc/introduction.php?S_ID=111

## Model releases

**Lablup releases MIR-11B-preview/base: from-scratch diffusion LM with three decode modes**
- **Event:** Hugging Face `createdAt` 2026-12-28 12:29:19 UTC (base) and 12:30:10 UTC (preview), i.e. 07:29/07:30 EST.
- The 11.86B-parameter block-diffusion model was trained from random initialization on 64 B200 GPUs with 287.7B tokens, then post-trained with SFT and DPO. It supports autoregressive, block-diffusion and self-speculative decoding. Weights are Apache-2.0, but the repositories are gated-auto and explicitly early research checkpoints with no safety tuning.
- **Why it matters:** a reproducible from-scratch dLLM baseline with lossless self-speculative decoding could matter for inference research; it is not a frontier or production-ready assistant.
- **Local inference:** the card specifies ~12 GB NVFP4/FP8 or ~24 GB BF16 weights, plus ~5 GB FFN megakernel weights and FP8 KV cache. Validation is only on NVIDIA Blackwell B200/B300 with vLLM 0.28.0 and the bundled extension, not RTX 50xx, Hopper or older GPUs. Author-reported on one full B200: 849.1 tok/s code versus 143.4 BF16 AR (5.9×), and 406.2 chat tok/s versus 143.9 (2.8×).
- Source: Lablup, MIR-11B-preview model card — https://huggingface.co/lablup/MIR-11B-preview
- Source: Lablup, MIR-11B-base-preview model card — https://huggingface.co/lablup/MIR-11B-base-preview
- Source: Hugging Face API, preview `createdAt` 2026-12-28T12:30:10Z — https://huggingface.co/api/models/lablup/MIR-11B-preview
- Source: Hugging Face API, base `createdAt` 2026-12-28T12:29:19Z — https://huggingface.co/api/models/lablup/MIR-11B-base-preview

## Community spins and quantizations

**ConeML 1.38B Experimental: tiny from-scratch CPU/edge chat checkpoint**
- **Event:** Hugging Face `createdAt` 2026-12-28 07:18:09 UTC (02:18:09 EST).
- This is the first of two planned pretraining legs, at SFT checkpoint 6,130: 1.385B stored parameters and about 500M active per token, English-first, CC BY-NC 4.0. The Q8_0 GGUF is 1.37 GiB; the card reports 66.95 tok/s on four Ryzen 9 7950X threads and 4.47–7.37 tok/s on an earlier 4 GB Raspberry Pi 4B build.
- **Why it matters:** a small local model for short, checkable answers and CPU/edge experimentation; the second pretraining leg and quality limitations remain.
- **Local inference:** CPU and 4 GB-class edge use, with Q8_0 fitting small RAM; training used one RTX 5090. This is a research checkpoint, not a production model.
- Source: ConeML, 1.38B Experimental model card — https://huggingface.co/ConeML/coneml-1.38b-experimental
- Source: Hugging Face API, `createdAt` 2026-12-28T07:18:09Z — https://huggingface.co/api/models/ConeML/coneml-1.38b-experimental

**PrismDev-v3-9B: 23-engine DevOps LoRA plus 5.29 GB Q4_K_M GGUF**
- **Event:** adapter `createdAt` 2026-12-28 12:23:56 UTC; GGUF `createdAt` 12:26:10 UTC (07:23/07:26 EST).
- The fine-tune starts from Qwen3.5-9B and covers 23 cloud, IaC, compiler and SRE engines using 34,500 execution-verified tasks. The author reports macro pass@1 rising from 33.74% to 68.61% (+34.87 points), with Apache-2.0 licensing. The standalone Q4_K_M GGUF is 5.29 GB with 262K context.
- **Why it matters:** a local coding/DevOps assistant with compiler-validated tasks; the evaluation uses synthetic held-out tasks and is author-reported, not an independent leaderboard.
- **Local inference:** 5.29 GB of weights, practical on 8–16 GB GPU/CPU systems with llama.cpp or Ollama; no independent tokens/sec measurement is supplied.
- Source: Flintglass, PrismDev-v3-9B adapter card — https://huggingface.co/flintglass/PrismDev-v3-9B
- Source: Flintglass, PrismDev-v3-9B-GGUF card — https://huggingface.co/flintglass/PrismDev-v3-9B-GGUF
- Source: Hugging Face API, GGUF `createdAt` 2026-12-28T12:26:10Z — https://huggingface.co/api/models/flintglass/PrismDev-v3-9B-GGUF

## Inference software and benchmarks

**SGLang optimizes Qwen3.8-27B attention and MTP prefill on Ascend NPU**
- **Event:** merged 2026-12-28 08:05:58 UTC (03:05:58 EST).
- The PR adds an opt-in CANN FlashAttention path and a default-off KV-only MTP prefill path to reduce host synchronization and redundant computation. The author reports P50 TTFT improvements around 17–24% across 16K–128K and +21.1% stable decode spacing, but some P95 and early-wave regressions remain. Accuracy comparisons include GSM8K 96.89% for MXFP8 versus 96.21% for MXFP4 and GPQA Diamond 81.82% versus 76.77%.
- **Why it matters:** long-context NPU inference can improve, but the results are author-reported and not uniform across tail latency.
- **Local inference:** single Ascend 950DT TP1 and two A5 cards for quantization comparisons; this is not a consumer-GPU or DGX Spark result.
- Source: SGLang PR #55497, merged 2026-12-28T08:05:58Z — https://api.github.com/repos/sgl-project/sglang/pulls/55497

**SGLang cuts FP8 MoE requantization memory and time**
- **Event:** merged 2026-12-28 04:31:08 UTC (2026-12-27 23:31:08 EST).
- In-place, bounded-batch UE8M0 requantization removes the duplicate `out_w` allocation, saving 1.5–7.0 GiB/GPU on large MoE weight loads and reloads and about 4.15× grouped requantization on an NVIDIA L4 (SM89), with bit-exact outputs.
- **Why it matters:** lower peak HBM and faster weight reloads for large MoE serving.
- **Local inference:** DeepGEMM UE8M0 path; validation was on NVIDIA L4 (SM89), not Blackwell or a consumer 16 GB measurement.
- Source: SGLang PR #56763, merged 2026-12-28T04:31:08Z — https://api.github.com/repos/sgl-project/sglang/pulls/56763

**vLLM enables AITER custom all-reduce for Ergo on gfx1250**
- **Event:** merged 2026-12-28 08:31:11 UTC (03:31:11 EST).
- The change lets tensor-parallel all-reduces use AITER’s Lamport kernels on gfx1250, with larger inputs falling back to RCCL. The author reports output-throughput gains from +4.7% at concurrency 1 to +11.8% at concurrency 64 and +11.7% at concurrency 128, with GSM8K within noise.
- **Why it matters:** multi-GPU AMD inference can improve without changing the model.
- **Local inference:** Ergo TP8 on gfx1250; author-reported benchmark, not an independent measurement.
- Source: vLLM PR #76965, merged 2026-12-28T08:31:11Z — https://api.github.com/repos/vllm-project/vllm/pulls/76965

**vLLM frees ROCm indexer logits between chunks**
- **Event:** merged 2026-12-28 04:04:14 UTC (2026-12-27 23:04:14 EST).
- The fix deletes logits at each prefill-chunk boundary instead of keeping two chunks alive. On MI355X, the test op peak falls from 1,024 MiB to 512 MiB; DeepSeek-V4.1-Flash TP2 serving peak falls from 153.39 GiB to 152.88 GiB, with top-k selection unchanged.
- **Why it matters:** reduces long-context memory overhead on AMD MI355X and similar ROCm paths.
- **Local inference:** MI355X/gfx950 long-context MoE; not a consumer-GPU result.
- Source: vLLM PR #75548, merged 2026-12-28T04:04:14Z — https://api.github.com/repos/vllm-project/vllm/pulls/75548

**TensorRT-LLM balances plain MXFP8 mHC waves on GB300**
- **Event:** merged 2026-12-28 11:46:38 UTC (06:46:38 EST).
- The PR selects two vectors per thread for measured 16-row multiples from 624 through 912 on a 152-SM GB300, leaving other paths unchanged. The author reports median paired savings of about 1.9–2.1 µs (roughly 1–11% depending on the case) and bit-exact residuals, while production throughput remains unmeasured.
- **Why it matters:** a kernel-level GB300 efficiency improvement for DeepSeek-V4.1 MXFP8.
- **Local inference:** GB300/SM103; no consumer-hardware fit.
- Source: TensorRT-LLM PR #24780, merged 2026-12-28T11:46:38Z — https://api.github.com/repos/NVIDIA/TensorRT-LLM/pulls/24780

**vLLM defaults fused shared experts for GLM-5.x MXFP4 on gfx950**
- **Event:** merged 2026-12-28 05:27:00 UTC (00:27:00 EST).
- The change auto-enables AITER’s fused shared-expert path for GLM-5.x MXFP4 when the flag is unset, while an explicit 0 or 1 still wins. The author reports +5–12% output throughput and −5–10% mean TPOT on MI355X TP4, with GSM8K within stderr and MTP acceptance unchanged.
- **Why it matters:** a better default ROCm MoE serving path for GLM-5.x MXFP4.
- **Local inference:** MI355X/gfx950 TP4; author-reported, not an independent measurement.
- Source: vLLM PR #61941, merged 2026-12-28T05:27:00Z — https://api.github.com/repos/vllm-project/vllm/pulls/61941

## Just missed the window

- **DT-OCR-1.0 (missed:)** The original model release was 2026-12-21 with CLI/SDK; Hugging Face weights and open-source code became public on 2026-12-28 at 06:04:19 UTC (01:04:19 EST), inside this window but not a new model event. The 0.8B Qwen3.5-based OCR model is about 1.7 GB BF16, Apache-2.0, with vLLM 0.17.0 and a suggested 6 GiB KV cache for 16 GB+ GPUs; the author reports 97.83 on OmniDocBench and 4.09 pages/s at concurrency 160 on one A800. **Local inference:** 16 GB+ GPU class for the suggested serving setup; smaller GPUs need a reduced KV allocation. Sources: https://huggingface.co/inclusionAI/DT-OCR-1.0 and https://github.com/ant-research/DT-OCR
- **Nvidia frontier-model/rental plan (missed:)** Tom’s Hardware published at 2026-12-27 14:00 UTC (09:00 EST), before this window: Jensen Huang said Nvidia would become a frontier AI model company and rent out AI hardware while monitoring chips for decades. This could affect AI-hardware access and pricing, but it is not an in-window announcement. **Local inference:** potential rental of data-center AI hardware; no consumer product or price is specified. Sources: https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidia-plans-to-become-a-frontier-model-company-will-rent-out-ai-hardware-and-monitor-chips-for-decades-jensen-huang-eyes-massive-recurring-revenue-while-rivaling-top-customers and https://www.tomshardware.com/feeds/all

## Coverage notes

- **Verified count:** 12 new/material report units plus 2 missed footnotes = **14 units**. Lead stories were read in full: MIR model cards, Hankyung/TechPowerUp/Hardware Signal, SGLang #55497, Dynatron, Biostar, ConeML, PrismDev and the cited inference PRs.
- **Ledger dedupe:** 10 candidates were suppressed as already reported, including repeat `missed:` footnotes: SK hynix HBM4E 8-high 32GB, Neutrino-2, Open-IOV-RS, Moore Threads Lushan, Thelio Astra macOS 27, Buncha.ai, zLLM, and three NemoChonk/Muse Glimmer/Agent-Venus family-churn groups. Six additional pre-window, out-of-scope or unverified candidates were excluded: MiniMax M4 55nm, Asus MCIO/MXIO, Linux 7.5 early Strix Halo benchmarks, Intel Core Ultra 4970K/4870K BFC listings, VeXov, and OpenExplorer Qwen3-TTS-1.7B (no weights artifact).
- **Coverage limitations:** Reddit r/LocalLLaMA’s anonymous feed returned HTTP 404/429, so no community posts were verified. VideoCardz’s feed was Cloudflare-blocked; TechPowerUp RSS returned 404. VeXov’s site was blocked and could not be verified. Dynatron’s vendor page timed out. No independent second-outlet coverage was found for MIR, ConeML or PrismDev, and most GitHub PR claims are author-reported rather than independently reproduced.
- Discovery covered Tom’s Hardware, ServeTheHome, TechPowerUp, The Register, Hankyung, Hugging Face, GitHub and Hacker News, with 25+ candidates triaged. The Register’s SC26 retrospective and AI-forensics column were read but not itemized (retrospective/out-of-scope). Routine HF quant churn was not itemized. GitHub stable releases were checked; no human-tagged stable release fell in the window, and llama.cpp b13749 was an automated prerelease and was not itemized. HF catalog pages were sampled rather than exhaustive; large JSON responses were truncated, so no false negative is claimed.
