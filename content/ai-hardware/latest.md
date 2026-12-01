# AI Hardware & Local Models Brief — Nemotron 4 Opens Up, EKA-1 Weights Land, Whittle Shrinks a VLM to 2 GB

**Window:** 2026-11-30 17:45 EST → 2026-12-01 09:14 EST (07:45 fire, running late; "new items only", deduped against the running ledger)

**TL;DR**
- **NVIDIA opened the Nemotron 4 family at GTC Washington** — a new open-weight frontier model family for coding and agents, with an 8B "Decision" model due mid-December that runs on-premise; the flagship Super arrives early 2027 with a claimed 5× throughput gain.
- **Soket AI released the open weights of EKA-1**, a 26B sparse hybrid MoE (3.6B active) built in India under Apache-2.0 — 64K context, 30.49 GB in BF16, day-one vLLM patch and llama.cpp tags.
- **Literal Labs shipped Whittle 9B**, a ternary 1.58-bit vision-language model in a ~2 GB file that keeps 97% of Qwen3.5-9B's average score and hits 46.6 tok/s on an iPhone 18 Pro.
- **Memory and local boxes moved:** CXMT entered volume production of 32 Gb DDR5 dies (up to 192 GB per MRDIMM, 3 TB per 16-channel Venice CPU), and BIM Computing opened orders for the NanoNode, a Xeon + Tesla V100 32 GB local inference station from £799 that runs Qwen3.8 Flash-Next.
- **NVIDIA also took Vera Rubin to orbit:** Kyber Galaxy packs 72 Rubin GPUs and 36 Vera CPUs into a space-qualified NVL72 for a 2027 SpaceX launch.

---

## AI hardware and silicon

**NVIDIA Kyber Galaxy brings Vera Rubin NVL72 to orbit (GTC Washington)**
*Event date: 2026-12-01*
NVIDIA announced "Space Computing," a full-stack platform whose Kyber Galaxy infrastructure is codesigned with SpaceX. It packs 72 Rubin GPUs and 36 Vera CPUs into one NVLink-connected, radiation-tolerant, cableless system at one-third the size of its terrestrial counterpart, with solar power and deployable radiators for heat rejection. The reference architecture targets orbital agentic inference and geospatial processing, with TensorRT-LLM, cuDNN and the new GeoNeMo / cuGeo / cuRF libraries carried over; launch is targeted for 2027.
**Why it matters:** It is the first time NVIDIA has specified a space-qualified NVL72 configuration, signaling that inference-capacity planning now extends to orbital power and cooling budgets — a physical constraint as real as a datacenter's.
**Local inference:** Not a local box — a rack-scale orbital system. No VRAM/price point published; CNBC reports the terrestrial equivalent links 72 Rubin GPUs, far beyond Spark/5060 Ti class.
**Source:** "NVIDIA Launches Vera Rubin NVL72 Space Computing Platform in Partnership With SpaceX," NVIDIA Newsroom, Dec 1, 2026 — https://nvidianews.nvidia.com/news/nvidia-launches-vera-rubin-nvl72-space-computing-platform-in-partnership-with-spacex ; "Nvidia unveils Kyber Galaxy, a 72-GPU system for data centers in orbit," CNBC, Dec 1, 2026 (5:15 AM EST) — https://www.cnbc.com/2026/12/01/nvidia-kyber-galaxy-spacex-space.html

**CXMT starts volume production of 32 Gb DDR5 dies**
*Event date: 2026-12-01*
Chinese DRAM maker CXMT has begun mass production of 32 Gb (4 GB) DDR5 dies, moving from 24 Gb parts on a ~17 nm DUV-immersion process at a claimed ~90% yield — only 2–3 points below Samsung's 10 nm-class DDR5. That enables RDIMMs from 32 GB to 128 GB at 5,600–8,000 MT/s and MRDIMMs of 128–192 GB at up to 12,800 MT/s; one MRDIMM per channel on a 16-channel EPYC "Venice" yields roughly 3 TB of DDR5 per CPU. The capacity push is explicitly tied to AI workloads on Venice and Xeon 7 "Diamond Rapids."
**Why it matters:** Cheap, high-density server DRAM is the feedstock for CPU-offload inference — the 128–256 GB RAM rigs that host 125B–774B MoE experts in system memory. More GB per channel at 12,800 MT/s changes the prefill/decode economics of that class of rig.
**Local inference:** Server/CPU-offload tier, not a 16 GB GPU part; the readout is for large-RAM local hosts rather than DGX Spark or 5060 Ti 16 GB.
**Source:** "CXMT Starts 32 Gb DDR5 Memory Volume Production," TechPowerUp, Dec 1, 2026 (02:54 EST) — https://www.techpowerup.com/355352/cxmt-starts-32-gb-ddr5-memory-volume-production?type=News

**BIM Computing opens orders for the NanoNode local inference station**
*Event date: 2026-12-01*
The NanoNode is a refurbished-Xeon + ECC RAM + Tesla V100 32 GB box in an aluminium chassis, running BIM OS (Ubuntu-based) with Windows/Android/macOS VMs and preinstalled Open WebUI, Ollama, llama.cpp, ComfyUI, vLLM and LM Studio. BIM's own published benchmarks put Qwen3.8 Flash-Next (177B MoE) at 53.0 tok/s decode at 32K prompt on one V100 32 GB + RAM via Strata, Qwen3.6-35B-A3B at 85.1 tok/s, and Qwen3.8-27B at 43.1 tok/s. Orders start at £799 (€999) with 6–12 week delivery; higher tiers target "frontier intelligence" with expert weights held in RAM.
**Why it matters:** It prices a reclaimed-datacenter-V100 + large-RAM MoE rig as a turnkey 24/7 home server — a concrete, benchmarked alternative to buying new 24–32 GB GPUs for the same 177B-class models.
**Local inference:** Directly on-target: V100 32 GB + host RAM, Qwen3.8 Flash-Next at 53 tok/s. Above the 5060 Ti 16 GB class but well below DGX Spark pricing.
**Source:** "BIM Computing Launches NanoNode, a Personal AI Inference Station Starting at £799," TechPowerUp, Dec 1, 2026 (09:02 EST) — https://www.techpowerup.com/355367/bim-computing-launches-nanonode-a-personal-ai-inference-station-starting-at-gbp-799 ; vendor benchmarks — https://nanonode.bim-computing.com/ai.html

**GIGAIPC launches Core Ultra Series 3 industrial boards with 50 TOPS NPU**
*Event date: 2026-12-01*
GIGAIPC introduced a range of industrial boards built on Intel's 18A Core Ultra Series 3, including the QBiP-366A 3.5-inch SBC pairing a 16-core CPU with an NPU rated up to 50 TOPS for edge AI inference. The line spans embedded motherboards, SDMs and systems with dual 2.5 GbE, PCIe 5.0 M.2 and quad-display support for machine vision and automation.
**Why it matters:** 50 TOPS-class NPUs on 18A are moving into fanless, small-form-factor edge boards — the segment where a quantized 3–9B model can run in a fixed installation without a discrete GPU.
**Local inference:** Edge/NPU tier (50 TOPS, ~28 GB shared-memory class for larger MoEs); below discrete-GPU throughput but fitting where a 16 GB card cannot.
**Source:** "GIGAIPC Introduces New Industrial Computing Products Powered by Intel Core Ultra Series 3 Processors," TechPowerUp, Dec 1, 2026 (07:21 EST) — https://www.techpowerup.com/355361/gigaipc-introduces-new-industrial-computing-products-powered-by-intel-core-ultra-series-3-processors

---

## Model releases

**NVIDIA unveils the open-weight Nemotron 4 family at GTC Washington**
*Event date: 2026-12-01*
NVIDIA announced Nemotron 4, a family of open, frontier multimodal models for long-running coding and knowledge-work agents, in Ultra / Super / Lightning sizes. Super debuts first in early 2027 with a new architecture NVIDIA claims delivers up to 5× higher throughput on coding, math and multilingual benchmarks; the coalition includes Mistral, NAVER, Nous Research, Perplexity, Baseten and H Company. Alongside it, **Nemotron 3.5 Decision** — a compact 8B post-trainable decision model for routing, tool selection and escalation — is due "later this month" with open weights runnable on-premise or in the cloud. CodonFM 5B (digital biology), GR00T 2 (robotics world-action), Alpamayo 2 Edge (industrial autonomous mobility), Kumo Transaction and a Microsoft-backed Model Risk Bench round out the launch.
**Why it matters:** This is NVIDIA's answer to the Chinese open-weight labs, and the 8B Decision model is a directly useful local component — a tiny router that can cut token spend in a multi-model home stack. The open-weight commitment is a reversal of the uncertainty during Huang's 11-day absence as CEO.
**Local inference:** The 8B Decision model fits a 16 GB-class card or DGX Spark with room to spare; Nemotron 4 Super/Ultra are frontier-scale and their VRAM footprint has not been published.
**Source:** "NVIDIA Open Models Advance Frontier for Enterprises and Industries," NVIDIA Newsroom, Dec 1, 2026 — https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries ; "Nvidia announces Nemotron 4 with open-model champion Huang back at the helm," CNBC, Dec 1, 2026 (5:00 AM EST) — https://www.cnbc.com/2026/12/01/nvidia-nemotron-4-open-models.html

**Soket AI releases open weights of EKA-1, a 26B Indian MoE**
*Event date: 2026-12-01*
Bengaluru-based Soket AI launched the open weights of EKA-1, a 26B-parameter sparse hybrid MoE (about 3.6B active) trained from scratch on 7.5T tokens with its own RALSNet architecture — 52 layers mixing attention, recurrent and expert layers. It has a 64K context window, covers 100+ Indian, Global-South and programming languages, and ships Apache-2.0 on Hugging Face with a vLLM 0.31 kernel patch and llama.cpp tags; the AIKosh listing reports a 30.49 GB download. The launch accompanies a $27M seed round led by India's IndiaAI Mission. Note: EKA-1 was first announced by MeitY on Nov 3; today's event is the weights release, not the model's first disclosure.
**Why it matters:** A from-scratch, permissively licensed 26B MoE with tool calling and a 256K-token, Indic-optimized tokenizer is a real addition to the self-hostable mid-tier — especially where non-English coverage and air-gapped on-premise deployment matter.
**Local inference:** 30.49 GB in BF16 — a 32–48 GB card or a 64 GB Mac unquantized; 24 GB-class cards via 4-bit GGUF/AWQ once community quants arrive.
**Source:** "Soket AI raises $27M Seed Round to build frontier AI from India," Soket AI, Dec 1, 2026 — https://soket.ai/news/eka-1-launch-and-seed-round ; "EKA-1-26B," AIKosh, updated Dec 1, 2026 — https://aikosh.indiaai.gov.in/home/models/details/eka_1_26b_1.html ; weights — https://huggingface.co/soketlabs/EKA-1

**Literal Labs releases Whittle 9B, a 2 GB ternary vision-language model**
*Event date: 2026-11-30 (repo created 22:52Z) / 2026-12-01 (blog and Show HN)*
Whittle 9B is a 1.58-bit ternary VLM finetuned from Qwen3.5-9B: embeddings, attention/MLP linears, LM head and MTP head all use −1/0/+1 weights. The whittlebin file is 2.08 GB (or 2.47 GB for the alternate packing), with an optional 0.91 GB vision tower and a 262,144-token context. Literal Labs reports 97% of Qwen3.5-9B's average score across 19 benchmarks while being 89% smaller, 46.6 tok/s on an iPhone 18 Pro (72.5 with MTP), and 6.9× faster with 84% less energy per token than BF16 Qwen3.5-9B on an RTX 4090. It runs through a custom llama.cpp fork, MLX, whittle-engine and a browser demo; licensing is a non-production research licence.
**Why it matters:** A ~2 GB VLM that fits a phone with 1.4 GB peak app memory is the sharpest demonstration yet that 1.58-bit quantization can preserve a VLM's quality — it changes which devices can host image understanding offline.
**Local inference:** ~2–3 GB total — any 4 GB+ GPU, Apple Silicon, or a phone; far below 5060 Ti 16 GB. Upstream llama.cpp cannot load the format yet; use the vendor fork.
**Source:** "Hyper-Efficient and Accurate: Whittle 9B, a Ternary LLM for Enterprise and Industry," Literal Labs, Dec 1, 2026 — https://www.literal-labs.ai/benchmarks/whittle-9b-ternary-llm.html ; Show HN, Dec 1, 2026 (08:06 EST) — https://news.ycombinator.com/item?id=50714483 ; weights — https://huggingface.co/literal-labs/whittle-9b

---

## Community spins and quantizations

**In-window GGUF wave clusters around Nemotron, Inkling 2 Mini and Mellum 2.1**
*Event dates: 2026-12-01, 12:26–14:08 UTC (window 22:45Z→14:14Z)*
The HF GGUF feed (partial — the API returns ~40 records per query) shows several in-window tiers: **MachineElves/NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB-abliteration-LoRA** (13:53Z), arriving within hours of NVIDIA's Nemotron announcement; **flintglass/Inkling-2-Mini-PrismSQL** and **PrismVerify** (13:32Z) plus **PrismGuard-9B** (13:13Z) and **PrismSQL-4B/9B** (13:25Z); **mradermacher/Mellum2.1-12B-A2.5B-Thinking-v0.2.0-GGUF** (12:55Z) with an i1 imatrix tier (14:30Z); and **atrezonator/Qwen3.8-40B-Ultimate-Heretic-Uncensored-Turbo-Brilliance-50x-AGI-NEO-GGUF** (13:06Z).
**Why it matters:** The Nemotron and Inkling 2 Mini spins show how fast the community turns a fresh release into abliterated and task-specific quants — the practical route to running new models on consumer VRAM.
**Local inference:** Mostly 9B–40B-class tiers aimed at 16–24 GB cards; Mellum 2.1 at 12B/2.5B-active fits 12–16 GB, the 40B NEO ladder needs 24 GB+.
**Source:** Hugging Face model API (createdAt-sorted) — https://huggingface.co/api/models?sort=createdAt&direction=-1&limit=100&filter=gguf&full=true (e.g. https://huggingface.co/flintglass/Inkling-2-Mini-PrismSQL-GGUF , https://huggingface.co/mradermacher/Mellum2.1-12B-A2.5B-Thinking-v0.2.0-i1-GGUF )

---

## Inference software and benchmarks

**Overnight merges across the four local stacks**
*Event dates: 2026-12-01, in-window commits (UTC times)*
- **llama.cpp** (b12874–b12900): Vulkan cm1 int8 MMQ accumulate folding closes part of the AMD shader-compiler gap (#32528, 14:08Z); server gains a repetition_penalty alias (#33439) and background shell-tool tasks (#33391); CUDA optimizes f16 conversion for kv_rows (#33427); Apertus v1.5 text support lands (#32880); Metal keeps MUL_MAT weight scales off skipped MoE slots (#33430).
- **vLLM:** an Inkling 2 SM100 decode-attention mbarrier fix (#70200, 12:21Z), a MiniCPM5-15B-A2.5B deployment recipe (#70990), ROCm block-FP8→int4 re-quantization of MoE experts on gfx942 (#68150), and Rust-frontend metadata-only features (#68274).
- **SGLang:** AMD DSA mla_v_absorb transpose fix (#51489, 13:49Z), FLUX.2 row-reduction/TP-projection overlap (#54028) and offline Hy-Nomas VAE frame encoding (#54099).
- **TensorRT-LLM:** a Blackwell SM100/SM103 MXFP8 fused FC12 MoE kernel (#21707, 12:58Z) and DeepSeek-V4.1 CSA2 small-M "keys-as-M" decode with prefetch (#22368).
- **Ollama:** MLX honors larger declared image budgets for Gemma 4 (#20054); **ComfyUI** advanced toward v0.47.0 with BiRefNet background-removal normalization (#16605).
**Why it matters:** The AMD Vulkan/ROCm fixes and the Blackwell MoE kernels are the kind of backend work that quietly moves consumer and Spark-class tokens/sec without a new model release.
**Local inference:** Vulkan/ROCm changes target RDNA/AMD GPUs; the TRT-LLM kernels target Blackwell data-center GPUs; llama.cpp and Ollama changes flow directly to local 16–32 GB cards and Apple Silicon.
**Source:** GitHub commit APIs (in-window `since=2026-11-30T22:45Z&until=2026-12-01T14:14Z`) — https://github.com/ggml-org/llama.cpp/commits/master , https://github.com/vllm-project/vllm/commits/main , https://github.com/sgl-project/sglang/commits/main , https://github.com/NVIDIA/TensorRT-LLM/commits/main , https://github.com/ollama/ollama/commits/main , https://github.com/Comfy-Org/ComfyUI/commits/master

---

## Also noted

- **Qualcomm reportedly drops LPDDR6 from its next flagship SoC (SM8A75)** — keeping only the LPDDR5X variant at 84.8 GB/s instead of LPDDR6's 113.8 GB/s, a bandwidth cut aimed at cost and supply; relevant to on-device AI memory bandwidth. TechPowerUp, Dec 1, 2026 (04:26 EST).
- **Global DRAM revenue rose 24.5% QoQ to $192.6B in 3Q26**, TrendForce reports, driven by North-American CSPs' additional RDIMM orders after long-term agreements — a pricing signal for anyone budgeting large-RAM inference hosts. TechPowerUp, Dec 1, 2026 (04:40 EST).
- **NVIDIA GeForce 621.47 WHQL** driver appeared in TechPowerUp's "Today's Files" (Dec 1) — no AI-specific changes documented in the window.

**Just missed the window:** None. (No verified out-of-window disclosure worth a once-only footnote surfaced this run.)

---

## Coverage notes

- **Verified report units:** 13 (5 lead stories read in full, 3 hardware/model secondaries, 1 community-quant roundup, 1 multi-stack merge roundup, 3 "also noted"). Two independent sources cited for the Nemotron 4 and Kyber Galaxy events; EKA-1, Whittle 9B, NanoNode and CXMT each rest on a primary source plus vendor/model-card corroboration.
- **Ledger dedupe:** ~15 candidates suppressed as already-reported — chiefly the Nov 30 fire's items (nvdriver Rust NVIDIA kernel driver, Ryzen AI 575/555 + Radeon 940M/960M naming, Ryzen AIR footnote, Silicon Motion MGX, ZwZ2-27B GGUF, vLLM #70342, Vulkan FP8 scaled-matmul #29791, Gorgon Halo EVO-X5-Pro) plus older re-covered stories (GLM-5.4, Xing4.1-Preview, export-control-compliance-expansion). The Jensen Capitol-Hill testimony / Megaspeed items were excluded as policy/export-control rather than hardware or local-model news.
- **Coverage limitations:** r/LocalLLaMA remained captcha/429-walled (as in recent runs); Hugging Face createdAt queries cap at ~40 records, so the quant sweep is partial — new tiers after 14:14Z (e.g. mradermacher/Mellum i1 at 14:30Z, Qntology/zoro-gguf) fall into the next fire. GitHub commit payloads were truncated at ~40k chars per repo, so merge roundups list the leading in-window PRs, not an exhaustive count. ComfyUI v0.47.0 appears as a commit but had no release tag at close. No new base-weight flagship other than EKA-1/Nemotron 4 announcement, and no new GPU silicon launch in-window.
