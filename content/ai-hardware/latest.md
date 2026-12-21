# AI Hardware & Local Models Brief — December 21, 2026

Window: 2026-12-20 17:45 EST → 2026-12-21 08:16 EST. New items first disclosed in this interval; the underlying event date, not article freshness, governs.

## TL;DR
- **PALIT enters Strix Halo with XTR Station 395/ELITE:** 64GB or 128GB unified memory, 120W TDP, and a vendor-reference 31.7 tok/s for Q4 Qwen3.8 125B (6B active) on the ELITE. Pricing and availability are still TBA.
- **Unsloth v0.1.940-beta ships “Compaction Improvements”:** adjustable context compaction, Claude Desktop connection, and small-GPU fixes; its notes claim about 2x faster NemoChonk replies on 16GB NVIDIA Windows systems with 64GB+ RAM.
- **Two new Glimmer techniques need custom engines:** KVQSA sparse attention and EXL3-KFC calibrated quantization. Both are author-reported, not independently replicated.
- **Electra-Micro V3 adds vision/OCR to a 2B edge model:** approximately 1.38GiB of core plus vision artifacts, with a card-reported 97.7 tok/s on a 4GB Vulkan GPU.
- **NemoSand v0.1.0 releases cross-model Engram grafting:** the repository predates the window by 28 minutes, but the full distribution release is in-window and targets DGX Spark.

## AI hardware and silicon

**PALIT XTR Station 395 and ELITE bring Strix Halo mini-PCs with 64/128GB unified memory**  
Event date: 2026-12-21 05:58 EST (VideoCardz 10:58 GMT).

PALIT announced two Ryzen AI Max+ 395 systems: a standard XTR Station 395 with 64GB LPDDR5X and a 1TB SSD, and an ELITE with 128GB and a 2TB SSD. Both use 16 Zen 5 cores, Radeon 8060S graphics with 40 RDNA 3.5 compute units, a 120W TDP, three PCIe 4.0 x4 M.2 slots, dual 40Gbps USB4 ports, dual 2.5GbE, and Wi-Fi 7. PALIT lists up to 126 TOPS overall and 50 NPU TOPS; its ELITE reference table reports 31.7 tok/s for Q4 Qwen3.8 125B (6B active), while the standard model’s table reports 66.34 tok/s for Qwen3.5-35B-A3B Q4_K_M. Pricing and availability have not been announced.

**Why it matters:** This is a new compact, high-unified-memory option for local inference and USB4 clustering of large models. The token rates are PALIT reference results, not independent benchmarks.

**Local inference:** ELITE targets large MoE and long-context workloads with 128GB unified memory; standard targets 64GB-class deployments. The 50-TOPS NPU and Radeon 8060S provide on-device acceleration. Vendor-reference figures are 31.7 tok/s for the 125B Q4 model on ELITE and 66.34 tok/s for the 35B-A3B Q4_K_M model on standard; price is TBA.

Sources:
- Source: VideoCardz, “PALIT returns to AMD hardware after 17 years with Ryzen AI Max+ 395 mini-PCs,” 2026-12-21 10:58 GMT — https://videocardz.com/newz/palit-returns-to-amd-hardware-after-17-years-with-ryzen-ai-max-395-mini-pcs
- Source: PALIT, XTR Station 395 official specification page (undated product page; announcement timestamp above) — https://www.palit.com/minipc/xtr395/index.php
- Source: PALIT, XTR Station 395 ELITE official specification page (undated product page; announcement timestamp above) — https://www.palit.com/minipc/xtr395elite/index.php
- Source: ArabHardware, “Palit XTR Station 395 Mini PC: Two Versions, Up to 128GB RAM,” 2026-12-21 (independent corroboration) — https://arabhardware.net/en/news/palit-xtr-station-395-elite

## Model releases

**Electra-Micro V3 adds native vision and OCR to a 2B edge model**  
Event date: Hugging Face createdAt 2026-12-20 23:24:25 UTC = 18:24:25 EST.

raymerjacque/MakuluLinux published the Electra-Micro V3 Q4_K_M GGUF (about 1.02GiB) with a separate F16 multimodal projector (about 361MiB). The card describes a 2.0B vision-and-text model for Linux desktop screenshots, OCR, tool calling, and coding, trained through SFT, verification DPO, and sandbox RLVR/GRPO; it replaces the earlier text-only 1.7B build. The card lists an LFM 1.0/“other” license and reports 23/24 vision/OCR tests, 24/25 tool-calling tests, and 97.7 tok/s on an RX 5500M with 4GB VRAM using Vulkan—author-reported results.

**Why it matters:** It is a small multimodal option for older laptops and 2–4GB GPUs, rather than another server-class model. The vision projector is separate, so text-only and vision deployments have different footprints.

**Local inference:** Approximately 1.38GiB combined for the Q4_K_M core and F16 vision projector; the card targets 2–4GB GPUs and reports 97.7 tok/s on a 4GB RX 5500M. Text-only operation uses the approximately 1.02GiB core alone.

Sources:
- Source: Hugging Face, Electra-Micro Q4_K_M model card, createdAt 2026-12-20 23:24:25 UTC — https://huggingface.co/raymerjacque/Electra-Micro-Q4_K_M-GGUF
- Source: Hugging Face API metadata, createdAt 2026-12-20 23:24:25 UTC — https://huggingface.co/api/models/raymerjacque/Electra-Micro-Q4_K_M-GGUF

## Community spins and quantizations

**KVQSA retrofits sparse attention onto Muse Glimmer 1.5 without backbone training**  
Event date: Hugging Face repository createdAt 2026-12-21 05:04:56 UTC = 00:04:56 EST; GitHub repository createdAt 2026-12-20 21:35:16 EST.

kvmem/qsa-glimmer publishes approximately 212MiB of distilled QSA routing heads (55.4M parameters, or 106MiB in FP16) plus a patched llama.cpp engine. The card reports 5.18x decode at 1M context on one A100-80GB (9.21 to 47.71 tok/s, 24.43GB VRAM) and 48.89x in its host-KV mode at 512K. Quality is not free: the card reports 99.3% retention on its 798-question reasoning/coding suite, but long-context performance slips from 72.7% to 72.3% and GPQA Diamond falls 3.03 percentage points. These are author-reported results requiring the custom patch.

**Why it matters:** KVQSA is an attempt to make million-token contexts practical without retraining the backbone, especially when KV cache is moved to host memory. It is not a drop-in stock-llama.cpp feature, and the quality trade-offs should be checked on the target workload.

**Local inference:** GPU-KV benchmarks are on one A100-80GB. Host-KV mode is intended for 8–16GB consumer GPUs with host RAM, but no RTX 5060 Ti measurement is supplied; a patched engine is required.

Sources:
- Source: Hugging Face, kvmem/qsa-glimmer model card, createdAt 2026-12-21 05:04:56 UTC — https://huggingface.co/kvmem/qsa-glimmer
- Source: Hugging Face API metadata, createdAt 2026-12-21 05:04:56 UTC — https://huggingface.co/api/models/kvmem/qsa-glimmer
- Source: GitHub, kvmem/kvqsa repository and engine documentation, createdAt 2026-12-21 02:35:16 UTC — https://github.com/kvmem/kvqsa

**EXL3-KFC 3.35bpw targets high-fidelity Glimmer quantization**  
Event date: Hugging Face createdAt 2026-12-20 23:05:20 UTC = 18:05:20 EST.

spiritbuun’s EXL3-KFC uses two-sided Kronecker-Fisher Block-LDLQ, per-tensor mixed-K bit allocation, and a calibrated 6-bit output head. The 3.35bpw tier has a 13.30GiB core and 14.28GB disk footprint. The card reports median KLD of 0.005726 versus 0.009789 for Unsloth UD-Q3_K_XL, and 46.1 tok/s at tg128 on an RTX 3090 and 89.1 tok/s on an RTX PRO 6000; these are author-reported comparisons, not an independent evaluation.

**Why it matters:** It is a new calibration method aimed at better quality per VRAM than conventional GGUF quants. It requires an EXL3 engine with Glimmer 1.5 and half-bit `mul1` support, so it is not a stock-llama.cpp quantization.

**Local inference:** The card recommends a single 24GB RTX 3090/4090 for the core plus optional vision and DFlash-2 components. The 13.30GiB core leaves limited room on a 16GB card once vision and KV cache are included; no 5060 Ti benchmark is provided.

Sources:
- Source: Hugging Face, Muse-Glimmer-1.5-30B EXL3-KFC 3.35bpw model card, createdAt 2026-12-20 23:05:20 UTC — https://huggingface.co/spiritbuun/Muse-Glimmer-1.5-30B-EXL3-KFC-3.35bpw
- Source: Hugging Face API metadata, createdAt 2026-12-20 23:05:20 UTC — https://huggingface.co/api/models/spiritbuun/Muse-Glimmer-1.5-30B-EXL3-KFC-3.35bpw

## Inference software and benchmarks

**Unsloth v0.1.940-beta adds compaction and small-GPU performance fixes**  
Event date: GitHub published_at 2026-12-21 13:07:47 UTC = 08:07:47 EST.

The “Compaction Improvements” release adds adjustable auto-compaction thresholds and preserves corrections, plans, and recent tool results across context compaction. It also adds a Claude Desktop connection and several hardware-specific fixes: about 2x faster NemoChonk replies on 16GB NVIDIA Windows systems with 64GB or more RAM and 20% more context, up to 65% faster Inkling-2-Mini replies on 8GB NVIDIA GPUs when experts fit in RAM, and up to 24% faster Strix Halo prompt processing with ROCm on Linux. The release notes are vendor-reported rather than independent benchmarks.

**Why it matters:** Context compaction and small-GPU scheduling changes directly affect local agent usability on 16GB and 8GB cards. The NemoChonk and Inkling figures are especially relevant to RTX 5060 Ti-class and smaller systems.

**Local inference:** 16GB NVIDIA Windows with 64GB+ RAM (RTX 5060 Ti class), 8GB NVIDIA GPUs, and Linux Strix Halo with ROCm. No audio edition was produced.

Sources:
- Source: GitHub, Unsloth v0.1.940-beta “Compaction Improvements,” published 2026-12-21 13:07:47 UTC — https://github.com/unslothai/unsloth/releases/tag/v0.1.940-beta
- Source: GitHub API release metadata, published_at 2026-12-21 13:07:47 UTC — https://api.github.com/repos/unslothai/unsloth/releases/tags/v0.1.940-beta

**NemoSand v0.1.0 releases cross-model Engram grafting toolkit**  
Event date: release published 2026-12-21 07:21:03 EST. The repository was created at 2026-12-20 17:17:08 EST, 28 minutes before the window; the qualifying event is the in-window v0.1.0 distribution release.

NemoSand v0.1.0 packages a Python CLI, a pretrained M4-Sparse adapter (about 133MiB compressed), llama.cpp b13522 patches, and deployment files. It grafts a DeepSeek-V4.1 196.6B Engram lookup table onto a frozen NemoChonk 95B model without modifying either GGUF, adding 153MiB of GPU VRAM. The release reports AA-Omniscience accuracy rising from 14% to 18% and AAII-128 from 60/128 to 71/128, with DGX Spark time per correct answer falling from 123.5s to 116.9s. The project uses an MIT + NO CLAUDE License (MITNC-1.0) and is experimental.

**Why it matters:** It demonstrates cross-tokenizer memory sharing through a host/NVMe sidecar instead of putting the entire donor table in VRAM. It also requires separate donor weights, a patched llama.cpp build, and acceptance of the project’s custom license.

**Local inference:** DGX Spark GB10 with a 56GiB MXFP4 recipient backbone and a 153MiB sidecar. The 208.9GB Q8_0 donor table is accessed through mmap/NVMe rather than resident in GPU memory; no consumer-GPU benchmark is supplied.

Sources:
- Source: GitHub, NemoSand v0.1.0 release notes, published 2026-12-21 12:21:03 UTC — https://github.com/RNA4219/NemoSand/releases/tag/v0.1.0
- Source: GitHub API release metadata, published_at 2026-12-21 12:21:03 UTC — https://api.github.com/repos/RNA4219/NemoSand/releases?per_page=10
- Source: GitHub API repository metadata, createdAt 2026-12-20 22:17:08 UTC — https://api.github.com/repos/RNA4219/NemoSand
- Source: Hacker News discussion, 2026-12-21 12:22:48 UTC (community surfacing, not independent benchmark verification) — https://news.ycombinator.com/item?id=50989593

## Coverage notes

- **Verified count:** 6 in-window report units: 5 new disclosures and 1 material release update on a pre-window repository. KVQSA and EXL3-KFC are new methods on the already-reported Muse Glimmer family; no aggregate quant-churn bundle is counted.
- **Ledger dedupe:** 12 candidate lineages were suppressed as already reported or repeat `missed:` footnotes. Another 6 re-coverages were excluded because the underlying event predated the window (NVIDIA revenue-sharing terms, the Raschka roundup, NOCA v0.0.1, SGLang-Omni v0.3.0, Ampixa tiny TTS, and QuotaAccept).
- **Discovery and verification:** Swept VideoCardz, TechPowerUp, Tom’s Hardware, ServeTheHome, The Register, Techmeme, HN Algolia, Hugging Face, and GitHub, plus multi-angle hardware/model/inference searches. HN yielded 464 in-window stories (40 keyword matches); the Hugging Face createdAt sweep covered 2,326 in-window repositories across 3 pages with the start boundary reached; 20 GitHub repositories were checked.
- **Limitations:** Reddit’s anonymous endpoint returned HTTP 404 and the fallback LocalLLaMA listing also returned HTTP 404. Sage-A1.5-27B returned 401 on both API and README retrieval and was dropped after two strikes. The thrtysxty 30B-on-12GB page was blocked and was not cited. No independent second outlet was found for Unsloth, KVQSA, EXL3-KFC, or Electra-Micro; their primary cards/releases are the evidence. No new official base-weight launch was verified in-window.
