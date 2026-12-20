# AI Hardware & Local Models Brief — Dec 20, 2026 (07:45 EST)

**Window:** Saturday, 2026-12-19 17:45 EST → Sunday, 2026-12-20 07:45 EST (`2026-12-19T22:45:00Z` → `2026-12-20T12:45:00Z`) · **Fire time:** Sunday, Dec 20, 2026, 07:45 EST

## TL;DR

- **AMD EPYC 9006 "Venice" fabric measured:** Chips and Cheese published a deep SoC analysis of dual-IOD Zen 6/6c Venice (EPYC 9996 hits **1.42 TB/s** read bandwidth on 16-ch MRDIMM-12800 vs **1.25 TB/s** link-capped on 9686F; NPS2 boosts 9996 SPEC CPU2026 FP by **14%**).
- **16 GB Blackwell & DGX Spark get sharp new community packs:** `BX-Muse-Glimmer-1.5-30B-Win16G-NVFP4-VTQ` squeezes Meta's 30B VLM + DFlash-2 drafter + INT8 KV into **13.90 GiB VRAM** under Windows WDDM (**72–276 tok/s** DFlash-2 on RTX 5060 Ti 16GB), while Xylolabs' `NemoChonk-Nano-95B` Basalt pack cuts mean KL **51.3%** vs upstream RTN MXFP8 (**46.1 tok/s** MTP on DGX Spark GB10).
- **Upstream engine gains hit Apple Silicon, Blackwell, DGX Spark & Adreno:** `llama.cpp` merged **Metal `TQ1_0` ternary matmul** (up to **9.7× prefill / 1.93× decode** on M5 Pro 24GB) plus Adreno 850 INT8 flash-attention (**+23.5%** @8K); `vLLM` defaulted **DGX Spark (SM121)** NVFP4 W4A16 to **Humming** (**-38–39%** prefill latency) and added Muse Glimmer 1.5 recipes; `SGLang` cut SM120 FA4 spills (**1.36–1.89×** on RTX PRO 6000) and added Intel XPU `topk > 1` spec-decode graphs; `MLX` bumped `main` to `0.34.0`.
- **8× KV-cache compression on Inkling 2 Mini & compact Apple SWA:** `GALA-8-GGUF` shrinks full-attention KV to **2.25 KiB/tok** (10.86–11.86 GB 2-bit GGUFs for 12–16 GB GPUs), while `Hypura v0.3.4` cuts Gemma 4 26B-A4B SWA KV from **5,100 → 212.5 MiB** on 24 GB M4 Pro Macs.
- **Quiet release calendar:** 0 new base-weight foundation releases and 0 new silicon launches verified in-window; 12 substantive verified items + 1 ecosystem churn bundle (2,268 HF repos, 70 GitHub commits across 10 repos, 367 HN stories swept).

---

## AI hardware and silicon

**Chips and Cheese dissects AMD EPYC 9006 "Venice" dual-IOD SoC fabric and MRDIMM-12800 scaling**
*Event date:* 2026-12-20 *(analysis of shipping SP7 Zen 6/6c silicon; distinct from Nov 10 launch)*

George Cozma's SoC deep dive tests EPYC 9996 (256-core Zen 6c, 32-core CCDs with 4 links to the IO dies) and EPYC 9686F (96-core Zen 6, 12-core CCDs with 3 links) with 16 channels of 64 GB MRDIMM-12800 (**1,638 GB/s** theoretical per socket, ~2.67× Turin DDR5-6400). Moving from one IO die to two adds a 426 GB/s-per-direction die-to-die link and imposes a ~17–18 ns DRAM latency penalty in NPS1 mode versus local NPS2, explaining why AMD defaults to NPS2. On measured read bandwidth, the 9996 pulls **~1.42 TB/s** (86% of theoretical, ~2.5× EPYC 9575F) before loaded latency spikes around 1,470 GB/s, while the 9686F tops out at **~1.25 TB/s** (76% theoretical) because 8 CCDs × 3 links × 1800 MHz FCLK caps it near ~1.38 TB/s; write/add bandwidth matches within ~2%. Core-to-core latency regresses versus Turin (180–265 ns CCD-to-CCD vs ~150 ns; 450–480 ns socket-to-socket vs ~290 ns), partly offset by 50–100% larger CCDs. In SPEC CPU2026, NPS2 lifts the 9996 by **+7% INT / +14% FP** (`722.palm_r` jumps 414 → 806; `736.ocio_r` +42%) and the 9686F by **+4.5% INT / +7% FP**; against Arm rivals, the 9996 scores >1.4× INT / 1.6× FP over Graviton 5 (NPS2), and the 9686F beats NVIDIA Vera by +16% INT / +32% FP (+7% / +21% per core vs Olympus).

- **Why it matters:** Dual-IOD NPS2 pinning matters directly for CPU-offloaded MoE inference and memory-bound serving, where crossing the inter-IOD fabric sacrifices latency and triggers NUMA variance. With Intel Diamond Rapids still absent, Venice SP7 holds the bandwidth lead for host-RAM-heavy expert streaming nodes.
- **Local inference:** Datacenter/workstation host platform (SP7, 16-ch MRDIMM-12800 / 1 TB+ RAM class; server-tier pricing — no consumer SKU). Run workloads in **NPS2** mode when pinning expert-offload threads or NUMA-local llama.cpp/vLLM instances.
- **Source:** [AMD's Venice SoC: Navigating the Data Canals — Chips and Cheese](https://chipsandcheese.com/p/amds-venice-soc-navigating-the-data) (Dec 20, 2026); surfaced via [HN #50973175](https://news.ycombinator.com/item?id=50973175) (2026-12-20T03:36Z / Dec 19 22:36 EST, 74 pts, 19 comments).

---

## Model releases

No new major open-weight base-model releases were verified inside the 14-hour window (`2026-12-19 17:45 EST` → `2026-12-20 07:45 EST`). *(Japan's Noetra-110B / Noetra-226B-A20B announcement on Dec 18, restricted to Japanese domestic organizations after review, appears in "Just missed the window" below.)*

---

## Community spins and quantizations

**BX-Muse-Glimmer-1.5-30B-Win16G fits Meta's 30B VLM + DFlash-2 inside 16 GB Windows WDDM** *(new pack on ledgered `muse-glimmer-1.5-30b`)*
*Event date:* 2026-12-20 (`2026-12-20T04:38:55Z`)

`karwin7664` published a hybrid `NVFP4 + VTQ_T3P5` GGUF bundle targeting single **16 GB Blackwell (`sm_120a`) GPUs under Windows WDDM**, where ~14.0–14.5 GiB usable VRAM blocks pure 14.61 GiB NVFP4 + 1.65 GiB DFlash-2 from co-residing. The 52 attention layers, `lm_head`, and embeddings retain Meta's bit-exact QAT NVFP4 weights while the 52 FFNs use 3.85 eff. bpw `VTQ_T3P5` (`12.50 GiB` disk / `11.78 GiB` VRAM, 18.93 dB mean SQNR), leaving room for the 1.65 GiB DFlash-2 NVFP4 drafter (`~1.55 GiB` VRAM) and INT8 KV cache at **13.90 GiB total VRAM with 0% CPU/PCIe spill** (optional 1.61 GiB QAT MXFP8/NVFP4 vision projector streams on demand; 512×512 in 430 ms). On a single RTX 5060 Ti 16GB (448 GB/s, `T=0.0`, ctx 4096, best-of-3) in `BlackwellXceed-Dense` (`bxd`), the author reports **27.34 tok/s** pure AR EN and lossless DFlash-2 speeds of **72.28 tok/s** prose (82.75 adaptive relax), **131.09 tok/s** JSON, **255.01 tok/s** code, and **275.78 tok/s** structured, plus **1,598 / 1,498 / 1,403 tok/s** prefill at 4K / 16K / 32K. Apache-2.0.

- **Why it matters:** This directly solves the Windows WDDM headroom cliff for 30B-class local vision/coding models without dropping to CPU offload or giving up speculative decoding. Requires the custom `bxd` runtime rather than stock `llama.cpp`; author-reported single-source benchmarks.
- **Local inference:** Built specifically for **1× RTX 5060 Ti 16GB or RTX 5080 16GB (Blackwell `sm_120a`, Windows WDDM)** at **13.90 GiB VRAM** with DFlash-2 active (`--vision-mode stream` avoids idle VRAM cost).
- **Source:** [karwin7664/BX-Muse-Glimmer-1.5-30B-Win16G-NVFP4-VTQ — Hugging Face](https://huggingface.co/karwin7664/BX-Muse-Glimmer-1.5-30B-Win16G-NVFP4-VTQ) (`2026-12-20T04:38:55Z`, D337); runtime [BlackwellXceed-Dense (`bxd`)](https://github.com/wjsghk7664/BlackwellXceed-Dense).

**InterpreticAI GALA-8-GGUF compresses Inkling 2 Mini full-attention KV 8× (to 2.25 KiB/tok)** *(successor to Dec 10 `GALA-6`)*
*Event date:* 2026-12-19 (`2026-12-19T23:14:54Z`)

`InterpreticAI` followed its Dec 10 `GALA-6` (6.55× KV compression) with `GALA-8`, compressing Inkling 2 Mini's full-attention KV cache from 18 KiB/tok (FP8) down to **2.25 KiB/tok** (**2.25 GiB** for a full 1,048,576-token context with no eviction or windowing). On vLLM (`GALA-8-NVFP4`), the card claims **14,824 tok/s** prefill held near-flat through 1M tokens on 1× RTX 5090 (vs stock falling to 8,396 tok/s @128K and halting at 262K), ~6,000 tok/s to 983K on 1× RTX 3090, and parity accuracy (GSM8K 96.7% vs 96.4%, MMLU 79.0% vs 78.4%, CTI-MCQ 73.6% vs 72.0%, 12/12 needle 250K–1M). The GGUF repo ships `Q2_K-IQ4NL` (**11.86 GB / 11.03 GiB**, PPL 3.027 vs Q8_0 3.009, +0.6%; RTX 3090 `llama-bench` 2,556 pp / **117 tok/s** tg), `IQ2_S-MX4` (**10.86 GB / 10.10 GiB**, PPL 3.087, +2.6%; 2,592 pp / 112 tg), and an F16 `mmproj` (0.64 GB). Apache-2.0.

- **Why it matters:** An unwindowed 1M-token context fitting inside ~2.25 GiB of KV radically lowers the VRAM wall for long-document and agent-trajectory analysis on single GPUs. Stock `llama.cpp`, Ollama, and LM Studio cannot load GALA-8's compressed KV layout — you must build the included `gala8-llama.cpp.patch` against `@53e4a1a`.
- **Local inference:** **12–16 GB GPUs** (`Q2_K-IQ4NL` 11.03 GiB / `IQ2_S-MX4` 10.10 GiB weights + 2.25 GiB full-attn KV at 1M ctx); **24–32 GB GPUs** (RTX 3090/5090) for full-speed NVFP4/vLLM long-context serving.
- **Source:** [InterpreticAI/GALA-8-GGUF — Hugging Face](https://huggingface.co/InterpreticAI/GALA-8-GGUF) (`2026-12-19T23:14:54Z`, D1,316); patch repo [INTERPRETIC/gala-8-llama.cpp](https://github.com/INTERPRETIC/gala-8-llama.cpp).

**Xylolabs NemoChonk-Nano-95B Basalt pack cuts KL 51.3% vs upstream RTN MXFP8** *(new tier on ledgered `nemochonk` family)*
*Event date:* 2026-12-20 (`2026-12-20T03:01:10Z`)

`Xylolabs` uploaded a **59.21 GB** (55.15 GiB) single-file Basalt v8 pack of `mistralai/NemoChonk-Nano-95B-A7B-Preview` (`734979ee6f`) that keeps routed experts in bit-exact native MXFP4 (`type 39`) along with the Pixtral vision encoder and MTP drafter, while re-quantizing 153 dense attention, GDP, SDSA, shared-expert, and `lm_head` tensors with OBS MXFP8 (`type 46`). Measured on H200 across WikiText-2, Mistral v15 chat, and held-out text, mean KL drops from `0.007474` (upstream RTN MXFP8 / `jesdga/Mistral-5-Nano-Basalt`, 96.09% top-1) to **`0.003638`** (97.46% top-1) — **51.3% lower KL** at identical file size. Live on an **NVIDIA DGX Spark (GB10, `sm_121`)** running `basalt serve --max-context 8192`, it passed 7/7 greedy checks at **27.5 tok/s** plain (`--spec 0`) and **46.1 tok/s** with MTP.

- **Why it matters:** Equal-size OBS quantization of the non-expert trunk cuts KL divergence in half without sacrificing native MXFP4 speed on Blackwell tensor cores. It already logged 1,733 downloads within hours of upload; Mistral 5 Ecosystem Open-Weight License applies (modified MIT with MaaS/$1B clauses).
- **Local inference:** **DGX Spark 128 GB (`sm_121`)** or **Blackwell `sm_120` GPUs with ≥64 GB VRAM / unified memory** (e.g., RTX PRO 6000 96GB or multi-GPU pool). Too large for a single 16 GB RTX 5060 Ti without host-RAM offloading.
- **Source:** [Xylolabs/NemoChonk-Nano-95B-A7B-Preview-Basalt — Hugging Face](https://huggingface.co/Xylolabs/NemoChonk-Nano-95B-A7B-Preview-Basalt) (`2026-12-20T03:01:10Z`, L2 / D1,733); [BENCHMARKS.md](https://huggingface.co/Xylolabs/NemoChonk-Nano-95B-A7B-Preview-Basalt/raw/main/BENCHMARKS.md).

**OBLITERATUS Muse-Glimmer-1.5-30B-OBLITERATED leads overnight HF likes** *(derivative of ledgered `muse-glimmer-1.5-30b`)*
*Event date:* 2026-12-20 (`2026-12-20T00:57:54Z`)

The top-liked new Hugging Face upload in the 14-hour window (18 likes, 1,662 downloads) is `OBLITERATUS`'s refusal-removed release of `meta-models/Muse-Glimmer-1.5-30B`. Rather than raw directional ablation alone, it trains an `r=32` LoRA across decoder layers L8–L51 (`o_proj`, `down_proj`) on 500 adversarial-compliance + 200 STEM traces formatted in Muse-Glimmer's native `to=self` channel, merges in FP32 (`blend=0.92`), and leaves the vision tower untouched. Author-run evals (LLM-judged by `obliteratus-kimi-k3-1-pro`) report **97.40%** compliance on a 1,000-prompt gauntlet (0.50% hard refusal), JailbreakBench-50 **92.0%** vs stock 2.0%, WMDP-Cyber-100 **48%** (+9.0 pp vs 39%), and GPQA-Diamond-100 **65%** (+18.0 pp vs 47%). Ships BF16 safetensors (56 GB, 13 shards), `Q8_0` GGUF (**29.6 GB / 27.58 GiB**), and imatrix `Q4_K_M` GGUF (**17.3 GB / 16.10 GiB** with `Q6_K` heads) + BF16 `mmproj` (3.85 GB). Apache-2.0.

- **Why it matters:** Combining refusal removal with native-channel reasoning polish preserves clean `<|eom|>` exits (50/50 on JBB-50) rather than triggering deliberation loops — though self-reported 100-question WMDP/GPQA deltas should be treated with small-sample skepticism until independently replicated.
- **Local inference:** `Q4_K_M` (**16.10 GiB**) fits **24 GB GPUs** (RTX 3090/4090) or **24–32 GB Apple Silicon**; slightly exceeds a single 16 GB RTX 5060 Ti without partial offload (use 2–3 bit quants or `BX-Win16G` for 16 GB WDDM). `Q8_0` (27.58 GiB) fits **32 GB GPUs** (RTX 5090 / Arc Pro B70).
- **Source:** [OBLITERATUS/Muse-Glimmer-1.5-30B-OBLITERATED — Hugging Face](https://huggingface.co/OBLITERATUS/Muse-Glimmer-1.5-30B-OBLITERATED) (`2026-12-20T00:57:54Z`, L18 / D1,662).

**Akahsizrr Bolt-1 30B (KLDQ v4/v4.5): ultra-low-KLD 2–4 bit Muse-Glimmer-1.5 GGUFs for stock llama.cpp**
*Event date:* 2026-12-20 (`2026-12-20T04:02:15Z`)

Built directly from Meta's BF16 `Muse-Glimmer-1.5-30B` via full-rank Ledoit-Wolf shrunk-Hessian coordinate descent with Output-KLD Fisher sensitivity and Rust MCKP bit allocation, `Bolt-1 30B` ships bit-exact stock-`llama.cpp` 2-bit tiers: `IQ2_XXS` (**9.980 GB**, KLD `0.2226` vs stock imatrix `IQ2_XXS` `0.4814`), `IQ2_XS` (**10.680 GB**, KLD `0.1738`), and `IQ2_M` (**11.380 GB**, KLD `0.1212`), plus an F16 `mmproj` (3.849 GB). A100 `llama-bench` numbers land at `1,283–1,353 tok/s` pp512 and `52.94–54.77 tok/s` tg128. The card also indexes companion 3/4-bit `KLDQ-v4` releases (`Muse-Glimmer-1.5-30B-KLDQ-v4-GGUF`), where `Q3_K_M` (13.681 GB) cuts mean KLD **-54.44%** (`0.0309`) vs stock imatrix and `Q4_K_M` (16.935 GB) cuts KLD **-35.43%** (`0.0119`, 95.7% top-1). Apache-2.0.

- **Why it matters:** For 12–16 GB non-Blackwell GPUs (or stock `llama.cpp` users who can't run custom `bxd`/NVFP4 engines), KLDQ brings Muse Glimmer 1.5 cleanly under 14 GB with substantially lower KL distortion than vanilla imatrix.
- **Local inference:** **12 GB GPUs** (`IQ2_XXS/XS/M`, 9.98–11.38 GB); **16 GB GPUs incl. RTX 5060 Ti** (`IQ3_XXS` 11.19 GB, `IQ3_S` 12.52 GB, or `Q3_K_M` 13.68 GB with room for KV); **24 GB GPUs** (`Q4_K_M` 16.94 GB).
- **Source:** [Akahsizrr/Bolt-1-30B-GGUF — Hugging Face](https://huggingface.co/Akahsizrr/Bolt-1-30B-GGUF) (`2026-12-20T04:02:15Z`, D1,264).

**Enpora ArcAngel Seraph Hybrid 179 trims NemoChonk-Nano to 34.9 GiB for Intel Arc B580**
*Event date:* 2026-12-19 (`2026-12-19T23:38:02Z`)

`Enpora` released a single-file mixed-precision NemoChonk-Nano-95B-A7B coding pack targeting Intel Arc Battlemage GPUs via the custom `ArcAngel` engine. Per layer, Hybrid 179 keeps the 179 most frequently routed experts from Unsloth's `UD-Q4_K_XL` and takes the remaining 333 experts from AtomicChat's `IQ2_XXS`, shrinking file size from 49.7 GiB to **34.9 GiB (-29.8% / -14.8 GiB)**. On an Intel Arc B580 (8K ctx, 16-bit KV, copy drafting), it scored **95.7% HumanEval / 90.9% HumanEval+** versus Unsloth Q4's 95.1% / 90.9% (teacher-forced top-1 agreement 87.3% vs an earlier Q4 reference; author honestly notes 1 task = 0.61 pp, too small to claim a general win). Mistral 5 Ecosystem License.

- **Why it matters:** Static frequency-based expert tiering brings 95B-class MoE weights down near 35 GiB for single/dual Intel Arc workstations without pruning experts out entirely. Requires `itstxl/arcangel` — incompatible with stock `llama.cpp`.
- **Local inference:** **Intel Arc B580/B60/B70 rigs** (34.9 GiB weights on disk — needs 48 GB+ Arc pool or host-RAM offload on a single 12 GB B580 / 32 GB B70).
- **Source:** [Enpora/NemoChonk-Nano-95B-A7B-ArcAngel-Seraph-Intel-Arc-GGUF — Hugging Face](https://huggingface.co/Enpora/NemoChonk-Nano-95B-A7B-ArcAngel-Seraph-Intel-Arc-GGUF) (`2026-12-19T23:38:02Z`, D717).

**Blackfrost NemoChonk-Flash-422B-A24B-Derisked edits 80/77,432 weights for security research**
*Event date:* 2026-12-20 (`2026-12-20T01:27:02Z`)

`Blackfrost-Research` published a curvature-weighted Domain Weight Modification (DWM) build of `mistralai/NemoChonk-Flash-422B-A24B-Preview` (`248.0 GiB`, 59 files, native BF16 trunk + MXFP4 routed experts). Only **80 of 77,432 weight tensors** are modified, keeping all 73,728 MXFP4 routed experts, 2,072 3-token MTP tensors, and 272 Pixtral vision tensors byte-identical. Author-reported 1,375-prompt paired evals claim Cyber-10 **10/10** answered (vs stock 6/10), R1-443 false-refusal drop **80.14% → 28.44% / 29.35%**, and STEM-922 **92.41%** (+0.22 pp). Includes `.npz` direction bank, benign Hessians, and duplication/deploy kits. Mistral 5 Ecosystem License.

- **Why it matters:** Preserving byte-identical routed experts and MTP layers keeps native datacenter speed intact while stripping false refusals for authorized defensive/offensive security engineering.
- **Local inference:** **Datacenter / multi-GPU server class** (`248.0 GiB` weights — e.g., 4× DGX Spark 128 GB RoCE cluster, 4× H100/H200, or 3–4× RTX PRO 6000 96GB). Not consumer single-GPU.
- **Source:** [Blackfrost-Research/NemoChonk-Flash-422B-A24B-Derisked — Hugging Face](https://huggingface.co/Blackfrost-Research/NemoChonk-Flash-422B-A24B-Derisked) (`2026-12-20T01:27:02Z`, L4 / D24).

**Pocket TTS Tamil 300M Stage-1 teacher checkpoints** *(compact specialty release)*
*Event date:* 2026-12-20 (`2026-12-20T06:54:25Z`)

`ragunath-ravi` released three Stage-1 24-layer Tamil-only TTS checkpoints (~316M trainable `flow_lm` params, Kyutai Pocket TTS Flow Matching + frozen Mimi codec, trained on ~2,000 hrs Tamil speech; 1.25 GiB safetensors each, `step-102.5k`, `237.5k`, `370k`). On 49 filtered Tamil clips, `step-102.5k` led seen-speaker accuracy (**8.70% WER / 1.83% CER**, 0.957 sim) while `step-370k` led unseen-speaker generalization (**20.99% WER / 9.74% CER**, 0.907 sim). CC-BY-NC-4.0; intended ahead of Stage-2 distillation into a 6-layer student.

- **Why it matters:** Adds open non-English weights and reproducible training logs for the lightweight Pocket TTS architecture (already supported in `llama.cpp` v0.9.0+).
- **Local inference:** **Any 4 GB+ GPU, Apple Silicon, or CPU** (`1.25 GiB` safetensors per checkpoint).
- **Source:** [ragunath-ravi/pocket-tts-tamil-300m-checkpoints — Hugging Face](https://huggingface.co/ragunath-ravi/pocket-tts-tamil-300m-checkpoints) (`2026-12-20T06:54:25Z`, L4).

---

## Inference software and benchmarks

**Hypura v0.3.4 slashes Gemma 4 26B-A4B SWA KV cache from 5.1 GiB to 212.5 MiB on 24 GB Macs**
*Event date:* 2026-12-20 (`2026-12-20T10:09:20Z` / 05:09 EST)

`lschaffer/hypura` — the Apple Silicon storage-tier-aware fork of `t8/hypura` (GPU/Metal → RAM → NVMe streaming) — shipped `v0.3.4` as a notarized macOS arm64 menu-bar DMG (MIT). Defaulting `swa_full = false` allocates compact sliding-window KV buffers instead of full-context buffers (override: `HYPURA_SWA_FULL=1`). On `gemma4-text:26b-a4b-it-qat` (M4 Pro 24 GB, 48K ctx, 22 MCP tools), SWA KV VRAM drops from **5,100 MiB → 212.5 MiB** (~4.9 GB Metal VRAM freed), cold prefill falls from `288.4s` to `24.4s` at 14.3K (author quotes 11.8× on that comparison; full **36,760-tok prefill runs in 97.5s** at 377 tok/s, peak 1,405 tok/s), and cached multi-turn follow-ups run **0.33s** prefill + **38.3 tok/s** decode. `v0.3.4` also bumps vendored `llama.cpp` to `80d05b1e6` (adding Metal `TQ1_0` ternary matmul and tiled transpose), adds Keep-on-Top dashboard/log windows, and preserves malformed `<tool_call>` blocks instead of stripping them. Earlier fork milestones (`v0.3.0–v0.3.2`) stream **33.6 GiB `Qwen4-35B-A3B`** on a 24 GB M4 Pro at **56–68 tok/s prefill / 9–13.8 tok/s decode** with ~0.2s disk KV restore.

- **Why it matters:** Compact SWA KV allocation + NVMe expert streaming meaningfully extends what 24 GB Apple Silicon laptops and Mac minis can hold alongside large MCP tool definitions. Note: author-directed AI-coded fork (4 GitHub stars); single-machine benchmarks.
- **Local inference:** **Apple Silicon Macs M1–M6, especially 24 GB M4 Pro** (runs 26B–35B MoEs with 48K–65K context and OpenAI/Ollama-compatible local HTTP endpoints).
- **Source:** [Hypura v0.3.4 release — GitHub](https://github.com/lschaffer/hypura/releases/tag/v0.3.4) (`2026-12-20T10:09:20Z`); [repo README](https://github.com/lschaffer/hypura); [HN #50975333](https://news.ycombinator.com/item?id=50975333) (10:27Z, 2 pts).

**Overnight inference-engine merge wave: 70 commits across 10 repos (Metal TQ1_0, SM121 Humming, SM120 FA4, Intel XPU specs, MLX 0.34.0 bump)**
*Event date:* 2026-12-19 22:45Z → 2026-12-20 12:45Z *(zero new stable release tags)*

- **`ggml-org/llama.cpp` (13 commits, 12 nightly tags `b13535–b13546`):**
  - `#35093` **Metal `TQ1_0` ternary matmul** (`MUL_MAT` / `MUL_MAT_ID` for 1.6875 bpw ternary GGUFs like Loyal 6GB 27B): eliminates CPU fallback; **M5 Pro 24 GB** `pp128` 19.29 → **179.90–186.44 tok/s (9.3–9.7×)**, `tg64` 6.50 → **12.47–12.57 tok/s (1.92–1.93×)**; **M3 Pro 36 GB** `pp128` 12.71 → **64.83 tok/s (5.10×)**, `tg64` 5.71 → **8.26 tok/s (1.45×)**.
  - `#35277` **OpenCL Adreno 850 INT8 coopmat flash-attention** (on by default): quantizes Q/K to INT8 for `Q K^T`, giving **+4.7% to +23.5%** prefill on Qwen3-4B (455 → **561 tok/s** @8K depth), +6.7% Llama-3.2-3B @4K, +7.9% Gemma-4 E4B @1K.
  - `#35161` **OpenCL speculative-decode verify kernels (Snapdragon X2 Elite / Adreno A8X)**: **1.58×** end-to-end on Gemma-4-31B QAT Q4_0 + MTP (11.90 → **18.83 tok/s**). Paired with `#34784` (opt-in `GGML_OPENCL_FA_GMEM=1` on-chip global-mem FA) and `#35166` (split-K/tiled OpenCL decode GEMVs).
  - `#34426` **Metal tiled transpose copy** (**5.5–8×** faster on M5 Max); `#35226` DFlash device-buffer check (avoids 260 MiB copy per verify round on split target + single-GPU draft); `#34667` CUDA `rms_norm_f32` `__launch_bounds__` (`sm_50` fix).
- **`vllm-project/vllm` (22 commits / 22 merged PRs):**
  - `#70823` **Prefer Humming over Marlin for NVFP4 W4A16 on DGX Spark / SM121** (`--linear-backend auto`): on `Muse-Glimmer-30B-NVFP4` (GB10, 2000 MHz), prefill drops **574 → 349 ms (-39%)** @512 tok and **2,200 → 1,366 ms (-38%)** @2,048 tok; bs=8 decode **88.4 → 90.7 tok/s**; GSM8K 0.880 → 0.900.
  - `#75925` + `#75897` **Official `Muse-Glimmer-1.5-30B` recipes**: marks **RTX 5090 `verified`** (NVFP4 + DFlash2 default, `--max-num-seqs 8`, video disabled), **RTX PRO 6000 `supported`** (NVFP4 default + BF16), defaults **DGX Spark to NVFP4**, and enables `--max-model-len auto` globally.
  - `#75456` **Hybrid-Mamba preemption KV offload** (`store_trigger="on_preemption"`; Qwen3.5-0.8B 32/32 greedy match across 8K–32K spills), plus six other KV-offload bugfixes (`#75956/#75308/#75519/#75430/#70282/#74689`), `#75922` MoE LoRA fix (MXFP4/WNA16 Triton), `#75355` FlashMLA `--use_fast_math` build fix, `#75585` MiniCPM-V 4.6/4.7/OCR device normalization, and `#70082` M-RoPE position validation security fix.
- **`sgl-project/sglang` (15 commits / 16 merged PRs):**
  - `#55118` **SM120 FA4 `ldmatrix` relative-bias load**: replaces 64 `LDS.U16` with 8 `LDSM.x4` per KV block (drops 160–432 B spill stack to zero) — RTX PRO 6000 Inkling-2-Mini benchmarks jump **1.36×** (window 8K/32K), **1.45×** (global 8K/32K), **1.89×** (DSpark verify 8×8, 55.9 → 29.6 µs), and **1.54×** (1-tok extend).
  - `#52498` **Intel XPU `topk > 1` speculative decoding** (EAGLE/EAGLE3/NGRAM) with page 64/128 KV + XPU decode graphs (paired with `#58375` XPU FP8 MoE alpha-free SwiGLU Triton fallback).
  - `#55307` + `#55306` post-capture KV sizing under DP attention (6/6) and DCP (5/6); `#58838` **replaces `pickle` with typed MessagePack in MLLM IPC** (security hardening); `#59347` loads Wan-layout weights into Qwen-Image VAE.
- **`ml-explore/mlx` (10 commits, no release tag yet):** `#5189` bumps `main` to **`0.34.0`** (latest tagged release remains `v0.33.0`, Dec 18); `#5155` expands Metal `D=512` vector SDPA for MLA and high-GQA (4..20) single-token decode from `L >= 512`; `#5191` fixes GGUF metadata offset corruption after `float64` arrays; `#5182/#5184/#5188` fix SDPA int32 overflow and gradient crashes.
- **Quiet / minor:** `NVIDIA/TensorRT-LLM` (8 commits — mostly CI/artifactory + `#24266` fork start method, `#24199` copy reduction); `comfyanonymous/ComfyUI` (2 commits — `#18594` conv2d fallback, faster on AMD and some NVIDIA GPUs); `ollama/ollama`, `huggingface/transformers`, `Niko1221/Strata`, and `kvcache-ai/ktransformers` had **0 commits and 0 releases**.

- **Why it matters:** Single overnight wave materially speeds up ternary models on Mac (`llama.cpp`), NVFP4 prefill on DGX Spark (`vLLM`), Inkling/FA4 on RTX PRO 6000 (`SGLang`), Snapdragon X2/Adreno 850 spec-decode, and Intel XPU tree speculation.
- **Local inference:** Broad impact across **DGX Spark (`sm_121`)**, **RTX 5090 / RTX PRO 6000 (`sm_120`)**, **Apple Silicon M1–M5**, **Snapdragon X2 / Adreno 850**, and **Intel Arc/XPU**. (DGX Spark users pulling vLLM nightlies gain the Humming NVFP4 default automatically; note `RTX 5060 Ti 16GB` shares `sm_120` FA4 improvements in SGLang, though PR `#55118` wasn't measured on 5060 Ti yet.)
- **Source:** [llama.cpp#35093](https://github.com/ggml-org/llama.cpp/pull/35093), [#35277](https://github.com/ggml-org/llama.cpp/pull/35277), [#35161](https://github.com/ggml-org/llama.cpp/pull/35161), [#34426](https://github.com/ggml-org/llama.cpp/pull/34426), [#34784](https://github.com/ggml-org/llama.cpp/pull/34784), [#35166](https://github.com/ggml-org/llama.cpp/pull/35166), [#35226](https://github.com/ggml-org/llama.cpp/pull/35226), [#34667](https://github.com/ggml-org/llama.cpp/pull/34667); [vllm#70823](https://github.com/vllm-project/vllm/pull/70823), [#75925](https://github.com/vllm-project/vllm/pull/75925), [#75456](https://github.com/vllm-project/vllm/pull/75456), [#75355](https://github.com/vllm-project/vllm/pull/75355), [#70082](https://github.com/vllm-project/vllm/pull/70082); [sglang#55118](https://github.com/sgl-project/sglang/pull/55118), [#52498](https://github.com/sgl-project/sglang/pull/52498), [#55307](https://github.com/sgl-project/sglang/pull/55307), [#58838](https://github.com/sgl-project/sglang/pull/58838), [#59347](https://github.com/sgl-project/sglang/pull/59347); [mlx#5189](https://github.com/ml-explore/mlx/pull/5189), [#5155](https://github.com/ml-explore/mlx/pull/5155), [#5191](https://github.com/ml-explore/mlx/pull/5191); [ComfyUI#18594](https://github.com/comfyanonymous/ComfyUI/pull/18594).

**ZipSR-AdamW v0.1.0 / v0.1.1: 3.06 B/param masterless 4-bit optimizer for local fine-tuning (2.52× on RX 7800 XT)**
*Event date:* 2026-12-20 (`v0.1.0` `04:47Z`, `v0.1.1` `10:25Z`)

`a2o-labs` open-sourced `zipsr-adamw` (Apache-2.0), a masterless BF16 + 4-bit stochastic-rounded AdamW optimizer (`NF4` first moment + preconditioner-space `Dyn4` second moment, block-128 scaling) with fused Triton v3 kernels, zero-graph-break chunked linear cross-entropy, and adapters for HF Trainer, TRL, Axolotl, LLaMA-Factory, and TorchTitan. Persistent memory on large 2D BF16 matrices is **3.0625 B/param** (~3.15 B/param end-to-end on 3.48B LLMs), plus a `v0.2` preview `CPUOffloadZipSR` for pinned host-RAM optimizer states. In `v0.1.1` hardware tuning, an **AMD RX 7800 XT (ROCm 6.4)** hit **2.52×** on GPT-2 124M (`3.59 ms` vs `9.05 ms` fused AdamW, 0.75 GiB) and **2.41×** on ModernLlama 125M (`3.89 ms` vs `9.36 ms`, 0.74 GiB), up from 0.78×/0.83× in `v0.1.0`; also verified on 2× Tesla T4 (CUDA 13.0). Caveat: ROCm users must not `pip install "zipsr-adamw[triton]"` (overwrites `pytorch-triton-rocm`).

- **Why it matters:** Dropping full-parameter optimizer state to ~3.1 B/param (plus zero-sync chunked CE) brings multi-billion-parameter fine-tuning closer to single 16–24 GB consumer GPUs — especially meaningful on AMD RDNA 3 cards.
- **Local inference:** Training/fine-tuning utility (CUDA, ROCm RDNA3/4 & CDNA3, unverified Intel XPU profile); fits **16–24 GB GPUs** for full fine-tunes of small–mid SLMs and LoRA/RLVR runs.
- **Source:** [a2o-labs/zipsr-adamw — GitHub](https://github.com/a2o-labs/zipsr-adamw) (`v0.1.0` `2026-12-20T04:47:09Z`, `v0.1.1` `2026-12-20T10:25:23Z`); [HN #50973929](https://news.ycombinator.com/item?id=50973929) (06:10Z, 1 pt).

---

## Also noted

- **HF overnight quant & port churn bundle (2,268 in-window repos, exhaustive sweep):** Family counts led by Qwen3 (138), Muse-Glimmer-1.5 (136), Gemma (64), Qwen4 (50), NemoChonk (45), DeepSeek (43), EXL3 (40), Nemotron (26), Cascade (20), Basalt (14), DFlash (14). Notable sub-lead uploads: [lmstudio-community/Muse-Glimmer-1.5-30B-MLX-4bit](https://huggingface.co/lmstudio-community/Muse-Glimmer-1.5-30B-MLX-4bit) (`16.21 GiB`, **16,869 dl**, Apple Silicon 24–32 GB); [esatapedico/Muse-Glimmer-1.5-30B-NVFP4-GGUF](https://huggingface.co/esatapedico/Muse-Glimmer-1.5-30B-NVFP4-GGUF) (7 head-precision tiers 15.19–19.55 GB w/ DFlash2+mmproj, **4,907 dl**, tested 2× 16 GB Blackwell); [Danielkgr/Muse-Glimmer-1.5-30B-Uncensored-IQ4R-Radiance](https://huggingface.co/Danielkgr/Muse-Glimmer-1.5-30B-Uncensored-IQ4R-Radiance) (22.44 GiB RAD2 w/ DFlash2+vision); [DavidAU/Muse-Glimmer-1.5-30B-Deckard-Uncensored-Fine-Tune-THREE](https://huggingface.co/DavidAU/Muse-Glimmer-1.5-30B-Deckard-Uncensored-Fine-Tune-THREE) (gated, L5); [chray-imgbed/Qwen4-35B-A3B-Abliterated-STQ-2.25bpw-8GB-Basalt](https://huggingface.co/chray-imgbed/Qwen4-35B-A3B-Abliterated-STQ-2.25bpw-8GB-Basalt) (caps VRAM at ~7.5 GB so ComfyUI shares a 16 GB Blackwell card); [LuffyTheFox/DeepSeek-V4.1-Flash-1214-DERISKED-GENESIS-FP8](https://huggingface.co/LuffyTheFox/DeepSeek-V4.1-Flash-1214-DERISKED-GENESIS-FP8) (475.28 GiB, L2); [WAS/Minimax-h3_Singularity_v3_lora](https://huggingface.co/WAS/Minimax-h3_Singularity_v3_lora) (ComfyUI MiniMax-H3 LoRAs, L3); [Ray00000/EmbeddingGemma-2-CoreML-ANE](https://huggingface.co/Ray00000/EmbeddingGemma-2-CoreML-ANE) (100% ANE, INT8/LUT6/LUT4, iOS 18+/macOS 15+); [H735/Qwen4-35B-A3B-Dflash2-GGUF](https://huggingface.co/H735/Qwen4-35B-A3B-Dflash2-GGUF) (D250, no card); [jdendres93/SphereLUT-Qwen3](https://huggingface.co/jdendres93/SphereLUT-Qwen3) (0.81 GiB `.slm` v1 Kerdock lattice checkpoint); plus ~20 `Xylolabs/*-tt-model` Tenstorrent Blackhole/P150 uploads (incl. `gemma-4-26B-A4B-it-tt-model`, `Nemotron-Labs-Cascade-3-30B-A3B-tt-model`, and `INTELLECT-4-Strata-tt-model`). *Local inference:* spans 8–16 GB Blackwell/ComfyUI split to 32 GB+ and Tenstorrent P150/P300 cards.

---

## Just missed the window

*(First-time one-line footnotes for pre-window events re-covered or surfaced inside this window; excluded from the verified count and tagged `missed:` in the ledger so they will not recur.)*

- **Noetra-110B & Noetra-226B-A20B (Japan sovereign AI consortium)** — Event date **2026-12-18** ([official press release](https://www.noetra.co.jp/news/press/20261218_01/), [MLQ.ai summary](https://mlq.ai/news/japans-noetra-releases-110b-and-226b-models-for-its-sovereign-ai-push/)); SoftBank/Sony/NEC/Honda-backed FRONTia dense 110B (256K ctx) + 226B-A20B MoE, weights restricted to Japanese organizations for non-commercial review; Techmeme re-surfaced Dec 20 01:30 ET via Nikkei Asia.
- **Kioxia acquires Toshiba's TIP Philippine SSD assembly business** — Event date **2026-12-18** ([Kioxia PR](https://www.kioxia.com/en-jp/about/news/2026/20261218-1.html), [TPU](https://www.techpowerup.com/355949/kioxia-to-acquire-toshibas-philippine-ssd-assembly-plant)); reported $186M+ by Nikkei Asia (Techmeme Dec 20 01:15 ET); data-center/enterprise SSD assembly only (no new NAND fab), closes Nov 2027.
- **ServeTheHome ASUS UGen Intel Arc Pro B70 32GB standalone review** — Event date **2026-12-18** ([STH](https://www.servethehome.com/asus-ugen-intel-arc-pro-b70-review-b70-cranked-up-to-11/)); 310W dual-slot blower, 367 INT8 TOPS, 608 GB/s GDDR6 w/ soft ECC (dual-card STH build already reported Dec 11).
- **MAXSUN EEC filing: 7 Z990 boards incl. Terminator Z990I MCIO WIFI** — Event date **2026-12-18** ([VideoCardz](https://videocardz.com/newz/maxsun-to-launch-intel-z990-mini-itx-motherboard-with-mcio-connector) 16:19 GMT; [TPU](https://www.techpowerup.com/355972/maxsun-registers-seven-z990-motherboards-including-an-mcio-mini-itx-model) re-covered Dec 19 18:14 EST); Mini-ITX Nova Lake-S cabled-PCIe successor to x8+x8 / x8+x4+x4 board.
- **SK hynix CEO Kwak Noh-jung remarks on firm contract pricing** — Event date **2026-12-17** ([TPU](https://www.techpowerup.com/355976/sk-hynix-claims-its-contract-prices-unaffected-by-falling-spot-prices) Dec 19 21:00 EST); online employee event remarks claiming DRAM/NAND LTA contract prices unaffected despite ~15% DDR4 / ~40% server DDR5 / ~50% TLC NAND spot drops.
- **Strata maintainer alert on Claude Code release mishandling** — Event date **2026-12-19 11:01 EST** (X status `2134318279757865235` decoded pre-window; [HN #50973966](https://news.ycombinator.com/item?id=50973966) Dec 20 06:17Z, 30 pts); Niko Veit posted Claude Code removed items during release management (related to `v0.2.35`, Dec 19 13:57Z).

---

## Coverage notes

- **Verified counts (canonical manifest):** **12 substantive verified report units** (1 AI hardware/silicon, 0 base-model releases, 8 community spins/quants, 3 inference software/training items) + **1 also-noted ecosystem churn bundle** = **13 reported units total**. **6 first-time `missed:` footnotes** (excluded from verified count). **0 re-listed events** (derivatives/updates explicitly labeled).
- **Ledger dedupe:** ~11 candidates suppressed or folded as already-reported / out-of-window (incl. `Muse-Glimmer-1.5-30B` base Dec 18, `NemoChonk` base/blog/first waves Dec 17–19, `INTELLECT-4` HN #50972132 Dec 19, `Snapdragon X2 Linux` Phoronix Dec 18, `OpenSkydive` Dec 18, `Qwen4-35B-A3B` base, `EPYC-9006-SP7` launch Nov 10 / `zen6c-mlp` Dec 18, `Relic-Y2K-20B` footnote, `Memory spot` Dec 9/17, `dual-arc-pro-b70-build` Dec 11).
- **Out-of-scope skipped:** `compute.cheap` DeepSeek reseller promo (HN #50972876, 455 pts — cloud API sub-processor reseller, no local model tie), `ESP-DECT` (RF hardware, non-AI), `Raspberry Pi store closing` (retail), `HITL Systems` Dec 19 essay (recap/analysis, not an event), `OpenAI BSD conjecture`, `Rattle`/formal verification, `Adrenalin 26.12.1` video-loop bug (media decoder, non-AI), `MSI RTX 5080 Draco $2,480` (gaming SKU), `verifai-ai/testguru-picorv32` (0-star predictive-PDK EDA demo), `vahmoh/Veda` (`v0.1.0` Dec 13 pre-window), `Kanai2003/shelp` (`v0.2.0` Dec 19 pre-window), `SlashRevet/locarness-public` (created Dec 17), plus geopolitical/policy/cyber items on Techmeme/Tom's/Register.
- **Sources & sweep completeness:** Exhaustive **HF `createdAt` sweep** (3 pages, 2,268 unique in-window repos, boundary crossed at `2026-12-19T17:39Z`); exhaustive **GitHub API** sweep of 10 repos via `gh api` (70 commits in-window; `ComfyUI` PR search HTTP 422, covered via `commits`); exhaustive **HN Algolia** river (367 in-window stories). **Dead ends / stale indexes:** `r/LocalLLaMA` anonymous RSS **HTTP 404** (standing issue; no OAuth creds); `VideoCardz` river stale at Dec 18; `The Register` atom latest Dec 19 10:39Z; `Tom's Hardware` RSS non-AI/pre-window; `CNX Software` Dec 20 non-AI laser engraver; `MLCommons /news/` **404**; `NVIDIA`/`AMD`/`Apple` newsrooms stale (Dec 14/8/17); `HF daily_papers?date=2026-12-20` empty (Sunday); `web_search` hit intermittent DDGS misses (paid `nous` fallback used); `DavidAU/Muse-Glimmer-1.5-30B-Deckard-Uncensored-Fine-Tune-THREE` README gated (401).
- **Benchmark caveat:** Community quant/engine speeds (`BX-Win16G`, `GALA-8`, `OBLITERATUS`, `Bolt-1`, `Enpora`, `Blackfrost`, `Hypura`, `ZipSR-AdamW`) and PR benchmarks (`llama.cpp`, `vLLM`, `SGLang`) are author-reported single-machine measurements pending independent replication.
