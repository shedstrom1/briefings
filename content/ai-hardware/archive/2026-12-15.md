# AI Hardware & Local Models Brief — 2026-12-15 (Catch-Up Edition: 07:45 Slot Retry)

**Window: 2026-12-14 19:16 EST → 2026-12-15 11:14 EST.** This edition is a watchdog catch-up retry of the missed 2026-12-15 07:45 slot (fire failed, no delivery). Per the job's dedupe rules the window is anchored from the last recorded fire in reported.md (2026-12-14 19:16 EST) → now. New items only; ledger dedupe applied. 13 verified report units + 1 "just missed" footnote.

**TL;DR**
- **Nvidia quietly halted China shipments of export-legal AI chips** — L20, RTX Pro 5000, RTX Pro 6000D — and canceled RTX Pro 5500 256-GPU rack servers, putting $35B+ of ByteDance/Alibaba/Tencent orders at risk (Reuters exclusive, Dec 15).
- **Hygon detailed the DCU-4G at HAIC 2026 Beijing**: 288GB memory, 7.2TB/s bandwidth, ~60% of Nvidia B300 compute, 3,000W TDP, MXFP4/NVFP4 support — and Sugon launched the scaleX192 supernode (192 accelerators per cabinet, 1.2 EFLOPS FP4, 55.3TB uniform memory).
- **Kreflux-Reward-9B** (7.94B, Apache 2.0) is the top in-window Hugging Face release (231 likes within hours): a single-pass scalar reward model on Qwen3.5-9B, 75.21 on RewardBench 2, ~14.8GB bf16 → fits a single 24GB GPU.
- **Magnitude's RAM/SSD offloading runs DeepSeek V4.1 Flash's 552B backbone on a single RTX 3090** (12 tok/s), RTX 5090 (27 tok/s) and DGX Spark (42 tok/s) — under 24h after the Dec 14 checkpoint.
- **Samsung will start HBM4E mass production in March 2027**, ~3 months ahead of schedule (Seoul Economic Daily via Tom's Hardware) — a second consecutive generation head start over SK hynix.

## AI hardware and silicon

**Nvidia halts China shipments of export-legal AI chips; cancels planned RTX Pro 5500 rack servers** — Event: December 15, 2026 (Reuters exclusive; customer notifications)

Reuters reports Nvidia has stopped shipments of the L20, RTX Pro 5000 and RTX Pro 6000D — chips still permitted under U.S. export-control rules — with no announced end date, and canceled rack-mounted RTX Pro 5500 servers (256 GPUs, more than $35,000 per card, planned for Q1 2027 delivery) because they would exceed Washington's performance limits. The halt puts the combined ByteDance, Alibaba and Tencent orders — more than three million cards, at least $35 billion sticker — at risk, against a backdrop of Nvidia's China+HK revenue jumping 372% year-over-year to $11.05B in Q3 even as Jensen Huang claims "zero percent" market share in the country. Tom's Hardware adds that Nvidia has also paused AI GPU shipments to Southeast Asian cloud partners (Singapore, Malaysia, Thailand, Taipei) pending U.S. export licenses after the Bureau of Industry and Security closed the cloud-rental loophole; it is unclear whether the 5500 cancellation covers the racks only or the individual GPUs.

Why it matters: an abrupt U-turn on export-legal SKUs signals either imminent rule tightening or compliance panic — Nvidia warned clients about a pending BIS rule change weeks before it was announced, so this could be a harbinger. The China-market workstation inference line (RTX Pro) just lost availability without notice.

Local inference: no direct effect on US/EU local hardware — the RTX PRO 6000-class (96GB) cards anchoring local rigs are not the halted D-variants — but the episode shows how fast GPU supply lines move, and the canceled 5500 racks were datacenter-class rather than local.

Sources:
- Reuters — "Nvidia halts China shipments of AI chips that comply with US export rules, sources say" — December 15, 2026 — https://www.reuters.com/world/china/nvidia-halts-china-shipments-ai-chips-that-comply-with-us-export-rules-sources-2026-12-15/
- Tom's Hardware — "Nvidia suspends China shipments of AI chips permitted under US export rules, cancels planned RTX Pro 5500 servers" — Tue, 15 Dec 2026 11:55:26 UTC — https://www.tomshardware.com/tech-industry/policy/nvidia-suspends-china-shipments-of-ai-chips-permitted-under-us-export-rules-cancels-planned-rtx-pro-5500-servers-move-comes-amid-heightened-scrutiny-on-firms-china-business
- wccftech coverage — December 15, 2026 09:54 UTC (feed); TrendForce same-day coverage.

**Hygon DCU-4G: 288GB / 7.2TB/s accelerator + Sugon scaleX192 supernode detailed at HAIC 2026** — Event: December 15, 2026 (HAIC 2026 conference, Beijing; specification disclosure)

Hygon Information Technology detailed its next-generation flagship accelerator at the HAIC 2026 AI innovation conference in Beijing on December 15 — the December 14 announcement carried no figures — disclosing 288GB of memory, 7.2TB/s bandwidth, native FP16/FP8 plus MXFP4 and NVFP4, a multi-chiplet design with a diamond heat-spreading layer and composite heatsink, and a 3,000W single-chip TDP (Caixin/ZOL). Chairman Li Jun said the chip uses a domestic manufacturing process and delivers about 60% of Nvidia B300's overall compute with interconnect bandwidth "substantially better" than the B300's (National Business Daily); Caixin puts NVFP4-to-FP16 compute at 42–64% of B300 and confirms engineering samples have shipped to some customers. Hygon also released HySwitch 2.0, a chip-to-chip interconnect switch designed for 10,000-card-scale expansion, and Sugon (Hygon's largest shareholder) launched the scaleX192 supernode: 192 accelerators in a single cabinet, one-level all-to-all interconnection, 1.2 EFLOPS FP4, 55.3TB of uniformly addressed memory and 1.38PB/s aggregate bandwidth — with Li setting a goal of 100,000+ card domestic training/inference clusters in 2027.

Why it matters: China's domestic accelerator answer arrives in the same news cycle as Nvidia's China halt — B300-class memory capacity at ~60% of the compute and materially higher power draw, packaged in a 192-chip supernode architecture designed to scale around the per-chip gap.

Local inference: datacenter/supernode class — no local hardware relevance; notable as ecosystem context (vLLM landed Hygon BW1100 DCU support for GLM-5.3 in-window, PR #74011 — the software stack is already tracking Hygon silicon).

Sources:
- Pandaily — "Hygon Unveils DCU-4G Specifications at HAIC 2026 as Sugon Launches scaleX192 Supernode" — Published December 15, 2026 (citing CLS, The Paper, National Business Daily, Caixin, ZOL, TMTPost) — https://pandaily.com/hygon-dcu-4g-specifications-haic-2026-sugon-scalex192-supernode
- wccftech — "Hygon's New DCU-4G AI Chip..." — December 15, 2026 10:50:14 UTC (feed)
- SCMP — "Hygon rolls out new AI chip and supernode design as US curbs push China to replace Nvidia" — December 14–15, 2026 — https://www.scmp.com/tech/tech-war/article/3378141/hygon-rolls-out-new-ai-chip-and-supernode-design-us-curbs-push-china-replace-nvidia

**Samsung reportedly fast-tracks 48GB HBM4E to March 2027 mass production** — Event: December 15, 2026 (Seoul Economic Daily report via Tom's Hardware; partner notifications)

Samsung has told major partners it will begin mass production of HBM4E — 12-high stacks of 48GB each on a logic base die — in March 2027, about three months ahead of schedule, making it the first memory maker to mass-produce HBM4E and a second consecutive generation head start over SK hynix (which targets "2027" with no month given). Samsung rates the part at a stable 14 Gbps per pin (scalable to 16), up to 3.6TB/s per stack, and claims 16% better energy efficiency and more than 14% better thermal resistance versus HBM4 at roughly 15% higher price per bit — built on sixth-generation 10nm-class 1c DRAM with a Samsung Foundry 4nm base die, with production wafers already flowing seven months after May sampling. The move lands amid Rubin Ultra flux: Nvidia's March GTC tray showed 1TB of HBM4E across 16 stacks, SemiAnalysis reported a cut to eight stacks by June (192GB per GPU by September), and Samsung's 12-high HBM4E reportedly passed Nvidia qualification in late September (Hankyung, unconfirmed) — so the March date may serve other buyers as much as Rubin Ultra. Samsung's in-house base die is the edge; for Nvidia's custom NVHBM, all three vendors were required to use TSMC 3nm base dies.

Why it matters: HBM supply is the pacing item for accelerator ramps; a named March date from the #2 HBM vendor (35% of Q3 HBM revenue per Counterpoint, behind SK hynix's 44%) tightens the 2027 memory picture and pressures SK hynix and Micron to follow.

Local inference: no 2026–27 local hardware impact — HBM4E feeds 2027+ datacenter accelerators; the consumer read-through is that tight HBM/base-die capacity keeps upward pressure on DRAM pricing broadly (memoryindex.io has HBM3E 36GB 12-Hi at $2,100, +14% YoY as of December 15).

Sources:
- Tom's Hardware — "Samsung reportedly fast-tracks 48GB HBM4E to March 2027 — second straight head start over SK hynix despite Nvidia's reported Rubin Ultra cuts" — Tue, 15 Dec 2026 11:35:00 UTC — https://www.tomshardware.com/pc-components/dram/samsung-reportedly-fast-tracks-48gb-hbm4e-to-march-2027-second-straight-head-start-over-sk-hynix-despite-nvidias-reported-rubin-ultra-cuts

## Model releases

**Kreflux-Reward-9B: single-pass scalar reward model on Qwen3.5-9B (Apache 2.0)** — Event: December 15, 2026 (HF blog publication; model repo created 00:54:49Z)

Kreflux AI released a 7.94B-parameter (7,936,688,640) text-only sequence-classification reward model built directly on Qwen3.5-9B — vision tower stripped, scalar head (4096→1, no bias) reading the final non-pad token — under Apache 2.0. In a single forward pass (enable_thinking=False, zero generated tokens) it scores (prompt, response) pairs at 26.66 answers/s on one A100 (with flash-linear-attention + causal-conv1d installed; ~3× slower without), hitting 75.21 overall on RewardBench 2 across 1,865 questions — ahead of 8B Llama-3.1 reward models (URM 73.94, Skywork 73.14, Ai2 72.85) and GPT-4.1 as a generative judge (72.32). Training was compact and honest: 7,023 preference pairs (5,866 human-ranked HelpSteer2 + 1,157 order-consistent teacher pairs), rank-32 LoRA, Bradley-Terry loss, 2 epochs, merged back into bf16 — scaling the mixture drove Factuality +11.79 and Safety +7.56 while Precise IF stayed flat at 45.63, which the post attributes to preference-mixture blindness to strict formatting constraints. At ~14.8GB in bf16 (17–19GB VRAM at batch 8 / 4k tokens) it fits a single 24GB GPU; the 262k native context comes from Qwen3.5's hybrid linear attention (24 GatedDeltaNet + 8 full-attention layers).

Why it matters: the top in-window Hugging Face release by engagement (231 likes / 1,086 downloads within hours) and the strongest single-GPU reward-model datapoint of the wave — deterministic single-pass scoring removes the generative-judge throughput bottleneck for RLHF/DPO pipelines, and day-0 derivatives are already landing (DeepFind-AI MLX-4bit quant + collection).

Local inference: ~14.8GB bf16 → single 24GB GPU (RTX 4090/A10G; RTX 5090 32GB comfortable); MLX 4-bit derivative for Apple Silicon; DGX Spark (128GB unified) has ample headroom. New base weights: 0 new base families — this is a new model artifact on the reported Qwen3.5-9B base.

Sources:
- Hugging Face blog — "Kreflux-Reward-9B: A Fast Single-Pass Scalar Reward Model on Qwen3.5-9B" — Published December 15, 2026 — https://huggingface.co/blog/Kreflux/kreflux-reward-9b
- HF model repo — Kreflux-AI/Kreflux-Reward-9B (created 2026-12-15T00:54:49Z; 231 likes, 1,086 downloads at sweep time) — https://huggingface.co/Kreflux-AI/Kreflux-Reward-9B
- Announcement — https://kreflux.com/news/kreflux-reward-9b

## Community spins and quantizations

**Update on previously reported: DeepSeek-V4.1-Flash-1214 derivative wave, second in-window pass** (ledger: 2026-12-14 08:05 base entry; 19:16 quant-wave update) — Event: December 15, 2026 (HF full-window sweep)

The full-window HF sweep (3,214 unique in-window repos) shows derivative velocity on the December 14 1214 checkpoint continuing at pace: xiaobaiyuan666/DeepSeek-V4.1-Flash-1214-uncensored leads at 197 likes (01:11:40Z), followed by 0xSero Obliterated (31 likes, 06:55:38Z), local-inference-lab TrellisMX-2.35bpw-FLARE (10), drowzeys unleashed-diablo (10), mrfakename 8-bit abliterated GGUF (9), Pearcenator YOCO-RCO-IQR-V4-RAD (8 — tagged trellis/radiance/rocm/rdna4/gfx1201, an AMD RDNA4 quant tier), orcarouter abliterated MLX 2/3/4-bit (7), Jundot oQ2.5h-ngram-mtp MLX (6), Tech2wild EXL3-4.0bpw (DGX Spark-tagged) and vanch007 REAP160-3bit-DSpark-Uncensored-oMLX. AtomicChat separately announced a compressed uncensored variant running on 12GB VRAM + 64GB RAM with SSD offload (via the Magnitude coverage below). Qwen4-35B-A3B churn continues alongside: HauhauCS Uncensored-Balanced (42 likes / 6,665 downloads, 01:50:35Z — see ledger 12-12 RC1 entry), LuffyTheFox Genesis GGUF, johnlockejrr AtomicChat Basalt, jakeatx Swift-ATX 24GB 4.6bpw (701 downloads), Corpus-Lab Korean-v2-Basalt (875 downloads).

Why it matters: the 1214 base is producing consumer-GPU-fit quant tiers (RDNA4, MLX, EXL3/DGX Spark, oMLX) within ~24 hours of release — the fastest hardware-fit spread of any base this brief has tracked.

Local inference: 2–3 bit tiers target 12–24GB VRAM + RAM/SSD offload configs; EXL3 4bpw is DGX Spark-tagged; the RDNA4 tier targets RX 9070-class (gfx1201); MLX tiers target Apple Silicon.

Sources:
- HF createdAt sweep (browser, 4 pages, full-window coverage 2026-12-14T20:11Z→2026-12-15T16:14Z; 3,214 unique in-window repos) — https://huggingface.co/api/models?sort=createdAt
- wccftech (AtomicChat/Magnitude coverage) — December 15, 2026 07:17 EST — https://wccftech.com/deepseeks-latest-v4-1-flash-ai-model-can-already-run-on-a-single-rtx-3090-hits-27-tokens-per-second-on-an-rtx-5090-thanks-to-open-source-tool/

**Also noted — flintglass PrismPandas specialist line** (extends the reported PrismShell/PrismSQL family, ledger 19:16): Gemma-4-26B-A4B-PrismPandas-GGUF (03:25:12Z, 942 downloads), Gemma-4-E4B-PrismPandas (00:46Z, 700 downloads) and Inkling-2-Mini-PrismPandas (00:56Z, 655 downloads) — data-science/pandas specialists on the Gemma-4 MoE line. Local inference: 26B-A4B Q4_K_M class ~16GB (RTX 16GB / Spark class); E4B and Mini are smaller. Source: HF sweep.

**Also noted — Fish Audio Realtime1 Mini Thinker gains first-party ggml-org GGUF** (update on the reported fish-audio line, ledger 19:16): ggml-org/Realtime1-Mini-Thinker-GGUF created 00:16:08Z — eight seconds after window start, 3,241 downloads at sweep — plus a prithivMLmods NVFP4 port (11:59:35Z). First-party GGUF means official quantization support on the llama.cpp side. Local inference: small audio model — CPU/entry-GPU class via GGUF; NVFP4 port targets Blackwell GB10/DGX Spark. Source: HF sweep.

**Also noted — Xylolabs Qualcomm Hexagon QNN port batch**: SmolLM2-360M-Instruct-QC (15:15:54Z), bge-reranker-v2-m3-QC (12:14:07Z) and Llama-3.2-3B-Instruct-QC (13:xx) — ONNX/QNN/Hexagon-tagged, continuing the mobile-NPU port wave tracked since December 13 (ledger: dxm1-npu2-port-wave). Local inference: on-device Qualcomm Hexagon NPU (mobile/edge). Source: HF sweep.

## Inference software and benchmarks

**Dari Inference: swarm-built Metal engine hits 110.8 tok/s on Qwen4-35B-A3B (M4 Pro)** — Event: December 15, 2026 (blog publication; HN surfacing 15:03:57Z, 4 points)

dari.dev published the full write-up of Dari Inference (github.com/mupt-ai/dari-inference, alpha) — a Metal inference engine for Qwen4-35B-A3B built by a swarm of coding agents orchestrated via the context-drop CLI with a distributed GPU mutex, running across M3 Max/M4 Pro/M5 Pro Macs, with the speculative drafter fine-tuned on an H100. On an M4 Pro (2,048-token prompt, 256 tokens generated, median of 5 runs, no prompt cache): Dari decodes at 110.8 tok/s / first token 3.29s / total 5.79s versus Ollama 48.5 / 4.31 / 9.56 and mlx-lm 43.8 / 3.14 / 8.98 — 2.3× and 2.5× the established engines on the same model. The DFlash2 drafter (weights released: huggingface.co/dari-ai/Qwen4-35B-A3B-DFlash2-Agent) was trained 6,000 steps against Qwen4's top-32 token probabilities, cutting held-out tool calls from 3.20 to 5.05 tokens per round; per-chip prefill defaults came from chunking sweeps (512→1024: +16% M5 Pro, −27% M4 Pro), and tree verification dropped 52.2→34.0ms on 16 rows. On M5 Pro, 12 coding turns went 15.45s → 11.00s with the swarm setup.

Why it matters: author-reported (single source + HN surfacing — labeled accordingly), but the numbers are specific: an agent-swarm-built engine beating tuned Ollama/mlx-lm by 2.3–2.5× on the exact model class this brief tracks, with open code and open drafter weights. The tool-call-pattern drafter fine-tune is a novel angle for agentic local workloads.

Local inference: Apple Silicon M3 Max/M4 Pro/M5 Pro (36–64GB unified memory); Qwen4-35B-A3B; alpha-quality caveat — no third-party reproduction yet.

Sources:
- dari.dev — "We used a swarm to build a Local Qwen4 Inference Engine" (blog dated December 15, 2026; full read) — https://dari.dev/blog/qwen4-swarm
- HN — https://news.ycombinator.com/item?id=50905803 (2026-12-15T15:03:57Z, 4 points)

**Update on previously reported: Magnitude runs DeepSeek V4.1 Flash on consumer GPUs — RTX 3090 12 tok/s / RTX 5090 27 tok/s / DGX Spark 42 tok/s** (ledger: 2026-12-14 08:05 base entry) — Event: December 15, 2026 (developer X post; wccftech coverage 07:17 EST)

Less than 24 hours after the December 14 checkpoint, Magnitude developer Tom Greenwald posted local-run figures for DeepSeek V4.1 Flash (552B backbone parameters, MoE selecting six of 384 experts per token) across four configurations using an early AtomicChat 2-bit compressed version on a 4,096-token coding prompt: RTX 3090 (24GB VRAM + 64GB RAM) 12 tok/s; Apple Mac mini M5 Pro (48GB unified) 15 tok/s; RTX 5090 (32GB VRAM + 64GB RAM) 27 tok/s; NVIDIA DGX Spark (128GB unified) 42 tok/s. Magnitude (free, GitHub, Windows/Linux/macOS, NVIDIA/AMD/Apple/Intel) keeps frequently-accessed experts in VRAM while predicting and prefetching the rest from system RAM and SSD; Greenwald says RTX 3090 owners on DDR4-3200 should see similar numbers because SSD speed and RAM capacity dominate this workload. AtomicChat separately announced a compressed uncensored variant fitting 12GB VRAM + 64GB RAM with SSD offload, and Greenwald estimates a 12GB-VRAM + 32GB-RAM system would manage ~5 tok/s. Caveats: compressed versions have not independently demonstrated the original's coding capability, and hundreds of GB of SSD storage are required.

Why it matters: a 552B MoE running on a six-year-old gaming GPU plus system RAM/SSD is the clearest datapoint yet that offload stacks — not VRAM alone — now decide what runs where, and with memory prices elevated, RAM+SSD tiering is the affordable path to frontier-class local inference.

Local inference: RTX 3090/5090 + 64GB RAM (12–27 tok/s), Mac mini M5 Pro 48GB (15 tok/s), DGX Spark 128GB (42 tok/s); 12GB-VRAM floor with 64GB RAM (uncensored compressed variant) or ~5 tok/s at 32GB RAM.

Sources:
- wccftech — "DeepSeek's Latest V4.1 Flash AI Model Can Already Run On A Single RTX 3090, Hits 27 Tokens Per Second On An RTX 5090 Thanks To Open-Source Tool" — December 15, 2026 07:17 EST (full read; citing Tom Greenwald's X post, Magnitude GitHub, AtomicChat Reddit) — https://wccftech.com/deepseeks-latest-v4-1-flash-ai-model-can-already-run-on-a-single-rtx-3090-hits-27-tokens-per-second-on-an-rtx-5090-thanks-to-open-source-tool/

**Amazon Ergo 1.1T on a $499 laptop: 0.11–0.21 tok/s, 93 minutes for a 473-word answer** — Event: December 15, 2026 (Burritt Center engineering report via wccftech, 07:51 EST; Ergo base released December 1 — pre-window background)

Developer Ken Rheingans published a seven-page Burritt Center engineering brief detailing an adaptation of his proprietary engine to run Amazon's 1.1-trillion-parameter Ergo on an Acer Aspire Go 15 bought at Costco for $499: Windows 11, four-core Ryzen 5 (Zen 2), 16GB LPDDR5, 1TB internal SSD plus two 1TB external USB SSDs holding identical copies of the 622GB four-bit model (~3.7 GB/s combined read). Leveraging Ergo's MoE (~55B of 1.1T parameters active per token) with a smaller draft model whose predictions Ergo verifies in parallel, he reached 0.11–0.21 tok/s: a 473-word college-level photosynthesis explanation took 93 minutes, a short translation request ~10 minutes, thinking mode disabled — against Amazon's claimed 400+ tok/s on cloud infrastructure. The laptop draws just 44W under load, so Rheingans estimates a small portable solar panel and battery could run it entirely off-grid; his motivation is privacy and independence from cloud services. Results are not yet independently reproduced.

Why it matters: it pushes the "what runs where" floor to its absurd extreme — trillion-parameter-class MoE inference on $499 hardware, usable only with patience — and it is a clean illustration of the enabling stack (MoE sparsity + speculative drafting + parallel SSD streaming) that is making frontier-class local inference possible on commodity machines.

Local inference: $499 / 16GB laptop class (Zen 2 quad-core) + 3× SSD; 0.11–0.21 tok/s — a demonstration floor, not a daily driver.

Sources:
- wccftech — "Developer Runs Amazon's Massive 1.1-Trillion-Parameter AI On A $499 Laptop With Just 16 GB Of RAM, But A 473-Word Answer Takes 93 Minutes" — December 15, 2026 07:51 EST (full read; citing The Burritt Center engineering brief) — https://wccftech.com/developer-runs-amazons-massive-1-1-trillion-parameter-ai-on-a-499-laptop-with-just-16-gb-of-ram-but-a-473-word-answer-takes-93-minutes/

**Engine wave: llama.cpp b13333–b13335 + TensorRT-LLM v1.4.0rc7 tag; vLLM 75 / SGLang 67 / TRT-LLM 47 in-window commits** — Event: December 15, 2026 (GitHub API exact in-window sweep, 00:16Z→16:14Z)

llama.cpp cut three tags (b13333 14:31:53Z, b13334 14:51:36Z, b13335 15:10:16Z) on 35 in-window commits: Hadamard-folded weights for Qwen4-Exp (#34647), erf GELU for Spark+DFlash (#34431), Vulkan native fp8 matmul (#33830), CUDA MoE MMQ tile widening on Blackwell (#34769), BF16 RoPE fusion (#33356), draft-context buffer sharing (#34202), zaya1 convert tokens (#34690), prefill-scratch-as-MoE-decode-cache (#33473) and a Metal FA kv_rows gather fix (#34789). TensorRT-LLM tagged v1.4.0rc7 (06:42:19Z — new in-window tag; the ledger holds rc6 plus a December 14 rc8 bump commit) alongside 47 commits including MiniMax-H3 peer-write Ulysses (#23848), Kimi K3.1 recurrent state (#23623), Glm5Next BF16 weight loading (#23479), Qwen3.5 linear-attention NVFP4 scale preservation (#23925), DSpark SM103 kernels (#23813/#23814) and a BREAKING profiling-API hardening (#23374). vLLM's 75 commits include NVFP4 KV cache for full attention + FP8 sliding-window (#69031), MXFP6 MoE experts via Humming (#73950), LoRA for MoE with data parallelism (#73030), Hygon BW1100 DCU support for GLM-5.3 (#74011 — same-week Hygon tie-in), CUTLASS 4.8.1 SM107 native kernels (#71453), ROCm RDNA4 gfx1150–53 attention tables (#67445) and Qwen4 NVFP4 KV (#74467). SGLang added 67: fp4_e4m3_block16 KV for Qwen4 QSA (#55684), HunyuanVideo-1.5 (#55177), Intel Arc B-Series BMG cookbook configs (#56781/#51354), quark W4A16 AMD MoE (#56025) and SupernodeLinker KV sharing (#56963). MLX: 5 minor commits (linalg diagonal/trace/outer, Metal attention fp16 partials). Ollama: zero in-window commits (rc0 was December 14, reported). ComfyUI: 2 commits (PixVerse V7 nodes) — its v0.49.0 release object published in-window but the tag event was reported at the 19:16 fire (suppressed).

Why it matters: steady multi-engine velocity with Blackwell/RDNA4/Apple/NPU coverage broadening; Hygon DCU support landing in vLLM the same week as the DCU-4G announcement shows software stacks tracking Chinese silicon in real time.

Local inference: Vulkan fp8 matmul (AMD/Intel iGPUs + Vulkan devices), Blackwell MoE widening (RTX 50xx/PRO 6000 class), RDNA4 attention tables (RX 9070 class), NVFP4/fp8 KV-cache formats shrinking VRAM footprints on Qwen4/Qwen3.5.

Sources: GitHub API (`repos/<org>/<repo>/commits?since=2026-12-15T00:16:00Z` + `/releases`) — exact UTC timestamps per repo; sweeps written to scratch (ahb_1215_1114 / gh_sweep_out.txt).

## Also noted

- **Orange Pi 4 Pro as a ~5W network-connected AI accelerator** (CNX Software, December 15, 2026 — full read): Jeremy Ray's TrapCompute v0.1 (Python, MIT, GitHub) turns an Orange Pi 4 Pro SBC (Allwinner A733, 3 TOPS NPU, 4GB RAM) into a networked video-analytics node — a workstation supplies four concurrent RTSP feeds (640×640) and the board handles H.264 decode + YOLOv5s inference: 52.003 FPS aggregate, 31,202 detections, zero frame drops or reconnects, median latency 46.5–52.7ms, peak 70.4°C, 4.850W average (ESP32-S3 + INA219 measurement). The stated goal is a distributed platform of network-connected accelerators across SBC vendors. Local inference: ~$40-class SBC at 4.85W — a networked-accelerator pattern for homelab/edge CV. Source: https://www.cnx-software.com/2026/12/15/orange-pi-4-pro-sbc-used-as-a-5w-network-connected-ai-accelerator/ (HN: https://news.ycombinator.com/item?id=50905059, 2026-12-15T14:07:35Z, 1 point)

## Just missed the window

- **llama.cpp vs Ollama measured on the same 8GB AMD GPU** (kextcache.com, RX 5700 XT 8GB, Vulkan/RADV on Debian 13): llama-server b13171 vs Ollama 0.40.22 on identical GGUFs — Qwen3.5-9B Q4_K_M 51.9 vs 52.0 tok/s generation (llama.cpp +3.8% prompt-read: 523.9 vs 504.6 tok/s), Qwen2.5-7B 64.5 vs 64.3; Ollama 0.40.22 bundles llama-server b13085 (86 commits older), costs +144–229 MiB resident RAM and double-copied 9.7GB via `ollama create`. Article published December 14 ~14:28 EST (00:58 IST Dec 15) — ~4.8h before window start; HN surfacing in-window (December 14 23:14 EST, 3 points). missed: (first use) — https://kextcache.com/llama-cpp-vs-ollama/ (HN: https://news.ycombinator.com/item?id=50900864)

## Coverage notes

- **Verified count: 13 report units** — 7 lead/update items read in full (Nvidia China halt, Hygon DCU-4G, Samsung HBM4E, Kreflux-Reward-9B, Dari Inference, Magnitude update, Ergo laptop run), 1 engine-wave roundup from exact GitHub API data, 4 also-noted one-liners (PrismPandas, Realtime1 GGUF+NVFP4, Xylolabs Hexagon QC, Orange Pi accelerator), plus 1 "just missed" footnote (kextcache benchmark, first missed: use). New base-weight families: 0 (Kreflux-Reward-9B is a new artifact on the reported Qwen3.5-9B base).
- **Ledger dedupe: ~50 candidates suppressed** as already-reported / family churn / out-of-scope: ComfyUI v0.49.0 release object + Ollama rc0 (19:16 entries); DeepSeek Ascend 950DT re-coverage + Rapidus Omniverse re-coverage (footnotes already used); RTX 3070 Ti return + gaming-GPU filler (12-10 gaming suppressions); ASUS QN10 review (11-05 ledger); Qwen4/Swift/HauhauCS/unigilby churn (folded into the update line or suppressed); MiniMax-H3/H3-Image derivatives (base confirmed pre-window: July 31/Aug 3 + Nov 10); mradermacher routine i1 ladders + MyAwesomeModel-TestRepo test cluster (hobby); Backblaze HDD shortage + Samsung UFS 5.0 (storage scope — Solidigm/Seagate precedent); Cloudflare CPU-for-agents + Oracle/Microsoft GPU resale + NVIDIA payment-terms relief (cloud/finance scope); Radeon RX security flaws (cyber scope); NVIDIA Shield TV 2, Intel Nova Lake H910 chipset, Google Antigravity SSD bug, AMD Ryzen AI Developer Platform Linux 7.3 rebase (thin); HN thin items (AMDA, Caudal, Authentic, Freefall, Dedalus, coding-workspace tools); Dec-14-dated research posts (KCert, MLC megakernels); STH MSI PRO MAX EDGE AI+ review (resolved as pre-window: Dec 14 18:16 EST, 1h before window start — closes the 19:16 fire's date-ambiguous note); Register memory-relief piece (Dec 14 URL date).
- **Dead ends / limitations**: r/LocalLLaMA new.rss 404 (dead across runs; the community lane was walked via the HN river instead — 117 in-window stories swept); VideoCardz captcha + TechPowerUp RSS 404 (ledger-known); vendor newsrooms stale (NVIDIA Dec 8, AMD Dec 7 — ledger 19:16); ddgs provider flaked intermittently → nous paid fallback on some queries; Tom's/wccftech feed markdown carries relative link IDs — URLs resolved via exact-headline search per the skill pitfall.
- **HF sweep: full-window coverage this fire** — createdAt pagination (4 pages, browser-side Link-header following) reached past window start (oldest record 2026-12-14T20:11Z); 3,214 unique in-window repos merged with the first 897-record sweep. Prior fires had partial coverage (897 records).
- **GitHub sweeps exact**: 7 repos via `gh api commits?since=2026-12-15T00:16:00Z` + releases API — TRT-LLM 47/48 in-window commits, vLLM 75/77, SGLang 67+, llama.cpp 35+ plus 3 tags, MLX 5, ComfyUI 2, Ollama 0.
- **Unverified leads not chased** (good-enough rule): wccftech related-article claims "Qwen4 at 710 tok/s on RTX 5090" and "Qwen booted from a 16GB USB stick on RTX 3090 at 105 tok/s" (dates unconfirmed; high Qwen4 dedupe risk).
- Audio disabled fleet-wide (--no-audio). Hero: see footer of delivery output. Ledger appended under the 2026-12-15 11:14 heading; no prune needed (oldest entry 2026-10-19, 57 days — inside the 90-day rule).