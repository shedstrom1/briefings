# AI Hardware & Local Models Brief — Fri Dec 11, 2026 · 12:45–17:45 EST

**Window:** 2026-12-11 12:45 → 17:45 EST (5-hour since-last-fire window). New-items-only; event date anchors, not article freshness.

**TL;DR**
- ServeTheHome details a **dual Intel Arc Pro B70 (2×32GB = 64GB VRAM) local-AI rackmount build for ~$5,054–5,254** — the cheapest published path to 64GB of inference VRAM, pitched against the $16k+ RTX PRO 6000.
- **UkisAI ships self-contained Basalt engine packs for Swift-Qwen4-35B-A3B** (NVFP4 34.4GB / MXFP8 61.9GB, Blackwell sm_120) and a community quant wave follows the same reasoning-efficient Qwen4 derivative — APEX MiniPlus 14.39GiB and MicroPlus 9.94GiB tiers land on 16GB/12GB cards.
- A quiet **merge wave across SGLang (18), TensorRT-LLM (12), vLLM (9), llama.cpp (4), Ollama and ComfyUI** — FP4-KV disaggregation transfer, Inkling-2-Small served through trtllm-serve, and Apple-Silicon Qwen4 PLE host-staging — with **no release tags** in-window.
- **AmpUp Memory** (Show HN, 11 pts) open-sources a local-first Rust agent-memory server that learns from successful runs and can route model calls through Ollama.
- No new open-weight **base** weights landed in-window; GPT-6.3 Astra (856 pts HN) is closed/cloud and out of scope.

---

## AI hardware and silicon

**ServeTheHome builds a dual Intel Arc Pro B70 64GB-VRAM local-AI machine for ~$5K**
*Event date: 2026-12-11 14:58 EST (published).*

Patrick Kennedy documents a Micro Center–sponsored livestream build (Austin, TX) of a rackmount local-inference server mirroring Jeff Geerling's dual-Radeon-R9700 system, but with Intel's Battlemage workstation cards. Two blower-style Arc Pro B70 32GB cards — an Intel unit ($1,699.99, single 8-pin, 230W cap) and an ASUS UGen unit ($1,599.99, 12V-2×6, 312W cap) — give **64GB of VRAM split across two cards** (not coherent like a single 96GB RTX PRO 6000). The system runs a Ryzen 9 9950X on an ASUS ProArt X870E-Creator WiFi board (CPU PCIe x8/x8, 10GbE + 2.5GbE + Wi-Fi 7), in a PowerSpec LL04401 4U chassis with a Lian Li SX1200P 1200W Platinum PSU and Samsung 990 2TB. Dated estimate (Micro Center Austin, Dec 10 pricing): **$5,253.91 pre-tax**, dropping to **$5,053.91** with a 1TB SSD and two ASUS cards. Intel's `xpu-smi` is the nvidia-smi analogue for management.

**Why it matters:** This is the cheapest published route to 64GB of local-inference VRAM right now — roughly a third of the cost of a single RTX PRO 6000 Blackwell (96GB, $16–17k) — and it puts Intel Battlemage squarely in the budget local-AI conversation. The 10GbE NIC is a practical touch for loading large models from a NAS. The caveat is the split VRAM: two 32GB pools need tensor/pipeline parallelism or expert offload rather than one coherent allocation.

**Local inference:** 64GB VRAM (2×32GB, split) targets large MoE/dense models via parallelism or offload at a ~$5K price point; 10GbE for NAS-backed model storage; x8/x8 PCIe for dual-GPU bandwidth.

Source: ServeTheHome — "Building a Dual Intel Arc Pro B70 64GB Local AI Machine on a Budget," Patrick Kennedy, 2026-12-11 14:58 EST — https://www.servethehome.com/building-a-dual-intel-arc-pro-b70-64gb-local-ai-machine-on-a-budget/

---

## Community spins and quantizations

**UkisAI ships Basalt engine packs for Swift-Qwen4-35B-A3B; community quant wave follows**
*Event date: 2026-12-11 15:37 EST (Basalt repo created; FP8 17:09 EST; community quants 13:15–17:24 EST).*

UkisAI's **Swift-Qwen4-35B-A3B** — a reasoning-efficient derivative of Qwen4-35B-A3B (base released Dec 7, out of this window) that cuts thinking tokens by **54.2% median / 48.2% mean on Terminal-Bench 2.1 while beating the base** (~+7.0pp TB2.1, +7.1pp LiveCodeBench 65.03→72.16, +1.3pp AIME 2026 94.00→95.33, Apache-2.0) — now has self-contained **Basalt engine packs** (`ukisai/Swift-Qwen4-35B-A3B-Basalt`, created 15:37 EST, 10 likes, the top in-window HF repo). The **NVFP4 pack (34.4GB / 32.02GiB)** carries NVFP4-calibrated experts (GPTQ error-feedback, weighted UE4M3 scales), int8 dense/output-head, IQ4_NL n-gram table, BF16 vision tower, and the MTP + RadixArk DFlash-2 drafters; it **fits all experts on a 32GB Blackwell card** (sm_120), with 16GB cards keeping remaining experts in RAM. The **MXFP8 pack (61.9GB / 57.62GiB)** is the 8-bit tier for 96GB cards. UkisAI's Basalt Quality Suite reports KLD mean 0.06564, top-1 agreement 93.71%, PPL ratio 1.0457 vs Swift BF16. A first-party **FP8** repo followed at 17:09 EST.

The community wave hit the same base in-window: **IsValorum's VAL-APEX** ladder (MiniPlus 14.39GiB / NanoPlus 11.58GiB / MicroPlus 9.94GiB, plus abliterated MiniPlus/MicroPlus variants, 14:05–16:10 EST); **MLX oQ quants with the MTP head kept** (mlx-community oQ8e-mtp 14:27, scottlowry oQ4e-mtp 14:10, ngutech21 oQ4e-mtp 17:24); **Hugme06's Qwen4 NVFP4-GGUF** (14:15, from the RadixArk NVFP4 base); **Rawhide256's abliterated UD GGUF** (14:56); **swarmagents' Bonsai GGUF** (13:58); and **voves' Ungarbled RU-EN FP8** (13:15).

**Why it matters:** Swift-Qwen4 is the reasoning-efficiency play on the now-ubiquitous Qwen4-35B-A3B MoE, and the Basalt packs make it a single-file, drafter-included Blackwell deployment. The APEX MiniPlus/MicroPlus tiers are the actionable ones for this reader's hardware class — sub-16GB and sub-10GB footprints for a 5060 Ti / 12GB card respectively, with the MTP draft head preserved for speculative decoding.

**Local inference:** NVFP4 Basalt pack → all experts resident on a 32GB Blackwell (RTX 5090 / PRO 6000 class) or experts-in-RAM on 16GB cards (RTX 5060 Ti / 5080); MXFP8 → 96GB card; APEX MiniPlus 14.39GiB → 16GB cards, MicroPlus 9.94GiB → 12GB cards; MLX oQ tiers → Apple Silicon unified memory.

Sources: Hugging Face — ukisai/Swift-Qwen4-35B-A3B-Basalt, created 2026-12-11 15:37 EST — https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B-Basalt ; Hugging Face — IsValorum/Swift-Qwen4-35B-A3B-VAL-APEX-MiniPlus-V3-GGUF, created 2026-12-11 14:05 EST — https://huggingface.co/IsValorum/Swift-Qwen4-35B-A3B-VAL-APEX-MiniPlus-V3-GGUF

---

## Inference software and benchmarks

**In-window merge wave across the inference stacks (no release tags)**
*Event date: 2026-12-11 12:51–17:44 EST (commits 17:51–22:44Z on default branches).*

A modest afternoon of merges, no version tags:
- **SGLang (18 commits):** FP4 KV-cache scale transfer in PD disaggregation (#55381), DFlash fused-KV workspace fix (#57105), MoE LoRA routes built beside the base gate/up stage for SM90/SM100 decode (#56169), kimi_k3 EPLB redundant experts (#57195), AMD carv2 fused all-reduce+add+RMSNorm (#49506), nemotron-decision LoRA adapters (#51365), GPU KV-eviction age in `/v1/loads` (#57368), Qwen-VL image features kept on GPU (#56128).
- **TensorRT-LLM (12 commits):** Inkling-2-Small served through the LLM API and trtllm-serve with a GSM8K gate (#22628), new TP layouts for K3.1 (#23751), GLM-5.2 NVFP4 high-throughput warmup restored (#23608), a shared TRTLLM-Gen NVFP4 core piloted for V1 + Modeling V2 (#23418), logprobs for spec-decode with ADP (#22982), Muse Spark Open drafter through the multimodal wrapper (#TRTLLM-17994).
- **vLLM (9 commits):** Mamba state added to KV checksums (#72933), encoder-decoder echo fix (#71408), spec-decode `refill_draft_budget` crash fix (#73722), Cohere v2 `thinking.token_budget` honored (#72911), Ergo tool-call args streamed as generated (#72841), flash-attn bump (#72532).
- **llama.cpp (4 commits):** non-backtracking flint pre-tokenizer handlers (#33222), ggml scheduler grown in place instead of recreated (#34398), OpenCL Adreno A7x perf-regression fix (#34339), server rejects RANK pooling on `/embeddings` (#30068).
- **Ollama:** mlxrunner stages Qwen4 and 3.8 Flash-Next PLE rows from host files off the MLX thread (#20343), plus Teams/docs churn. **ComfyUI:** ACE Music loop_depth raised 3→20 (#18386) + low-VRAM crash fix (#18385), Seed3D 3.0 reverted (#18383), templates v0.11.133/134.

**Why it matters:** Nothing headline, but the through-line is memory plumbing for the current model generation — FP4-KV movement in disaggregated serving, MoE LoRA on the newest SM targets, and Apple-Silicon PLE host-staging that matters for running Qwen4's large n-gram table on unified memory. TRT-LLM adding Inkling-2-Small to trtllm-serve extends first-party NVIDIA serving to the 594B/17B MoE.

**Local inference:** SM90/SM100 = Hopper/Blackwell datacenter; Adreno = Snapdragon X Elite/Plus laptops; mlxrunner Qwen4 PLE staging = Apple Silicon unified memory; Inkling-2-Small via TRT-LLM = Blackwell.

Sources: GitHub — sgl-project/sglang, NVIDIA/TensorRT-LLM, vllm-project/vllm, ggml-org/llama.cpp, ollama/ollama, comfyanonymous/ComfyUI default-branch commits 2026-12-11 17:51–22:44Z (PR numbers as cited above).

---

## Also noted

- **AmpUp Memory** (A79-ai/ampup-memory, Show HN 2026-12-11 13:12 EST, 11 pts): a local-first Rust agent-memory server, Apache-2.0, that learns advice from successful runs — ORCA-bench root-cause accuracy 6.3%→35.2% (+28.9 pts) at 26.3% lower cost/task on Claude Haiku 5.5. Runs on a laptop (`serve --local`, 127.0.0.1:8080) or as Apache Iceberg tables in your own bucket; Claude Code plugin; model calls route through Claude Code, OpenRouter, **Ollama**, or any OpenAI-compatible endpoint. *Local inference:* laptop-hosted; LLM calls can target a local Ollama model. — https://github.com/A79-ai/ampup-memory · https://news.ycombinator.com/item?id=50856791

---

## Just missed the window

- **TU/e designs a complete brain-inspired chip with AI agents on its own supercomputer** — Eindhoven University of Technology + EAISI used open-weight models running entirely on-prem (Spike-1: 4× NVIDIA DGX B200, 32 Blackwell GPUs) to design a neuromorphic chip end-to-end: a RISC-V RV32I core plus a 64×64×64 asynchronous spiking-neural-network accelerator, on IHP 130nm SG13S, DRC/LVS-clean with gate-level timing passed; tape-out planned early 2027; full design re-run/verify in <3 hours vs months for a human. Article dated **2026-12-10** (pre-window); HN surfaced in-window 14:05 EST. — https://www.tue.nl/en/news-and-events/news-overview/10-12-2026-tue-designs-a-complete-brain-inspired-chip-with-ai-agents-on-its-own-supercomputer

---

## Coverage notes

**Verified report units: 4** (1 hardware lead read full, 1 community-spin lead read full, 1 inference-software merge bundle, 1 also-noted tool) **+ 1 one-time footnote** (TU/e chip). **0 re-listed** events. **0 new open-weight base weights** in-window (the Swift-Qwen4 family's base landed Dec 7; only engine packs/quants are in-window).

**Dedupe — ~25 candidates suppressed** as already-reported / out-of-window / out-of-scope: GPT-6.3 Astra + system card + Artificial Analysis writeup (closed/cloud, out of scope — biggest HN story at 856 pts); MiniMax M4 on Ascend 950DT 1,589 tok/s (Tom's/hwbusters/dataconomy, event Dec 7–8, out of window); Grafana O11y-1 Flash / Gavel-1 open-weight models (PR dated Dec 10, out of window); STH Arc Pro B70 *review* (Dec 10 19:09 EST — already `missed:`-footnoted, never re-listed; the in-window *build* article above is a distinct event); DDR5/DDR4 spot-price decline (Dec 9, out of window; memory-supercycle already footnoted Dec 9); "NVIDIA confirms RTX Spark desktops need not be mini" (Dec 9, out of window); RTX 3070 Ti production restart (Dec 10, gaming, out of scope); Nova Lake-S 4950K Geekbench-AI NPU (Dec 8, already reported); Intel Arc Pro B65 Super 260W (Dec 4, already reported); Wildcat Lake-R (Dec 6, already reported); Bilge-9B Turkish quant wave (Dec 11 10:20, already reported); PromptMate (Dec 10, already reported; in-window HN re-surfacing); Amazon Ergo (Dec 1, already reported; comparison article); china-gpu-tracker / 90 B300s-by-UUID (repo created Dec 10 23:34 EST out of window; governance angle out of scope; 1 pt); Broadcom AI-XPU analysis (Dec 9 earnings event, footnoted Dec 10); TACC Sagebrush cluster (Dec 8 article, out of window); Samsung NanoQuant sub-1-bit (ICML Feb-2026 repo, HN re-surfacing — event far out of window); Fireworks No-GPU serve / OpenAI persistent-reasoning (cloud, out of scope); xAI Arizona datacenter (policy, out of scope); GFX13 SGPR driver intel, Discord-Rust, various melted-cable/GIGABYTE/fake-9800X3D/GTX-970-mod/GTA-VI items (gaming or no-AI-angle, out of scope).

**Index status / dead ends:** r/LocalLLaMA dead (403/captcha on both lanes); VideoCardz /newz listing carries unreliable relative dates and was captcha-prone; TechPowerUp/Register hardware feeds returned no new in-window AI-hardware items; web_search ~30–40% fail (DDGS no-results on several queries); HF createdAt sweep **single page, boundary reached — 714 in-window model records captured (FULL window coverage 17:45–22:45Z)**; GitHub commit/release payloads under cap (no release tags found in-window for any stack); HN river 51 in-window stories, heavy on the closed GPT-6.3 Astra cluster and governance. Minor in-window HF uploads not individually itemized (≤2 likes, no traction): JibayAi/jibay-embedding-1-medium (Persian/EN embeddings), Hackwithhassan/whisper-tiny-hindi (from-scratch Hindi ASR), Kipina/Valo-1-Kajo (qwen3_next SLM). Audio disabled fleet-wide (--no-audio).