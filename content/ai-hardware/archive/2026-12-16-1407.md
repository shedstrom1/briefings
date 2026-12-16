# AI Hardware & Local Models Brief — December 16, 2026 (12:45 fire)

**Window:** 2026-12-16 07:45 → 12:51 EST (12:45 slot). Note: the 07:45 slot fired late at 09:06 and covered 2026-12-15 17:45 → 2026-12-16 09:06 EST; this edition reports items first disclosed 09:06 → 12:51 EST and is deduped against the full ledger.

**TL;DR**
- Samsung is raising its Texas AI-chip investment from $37B to up to $133B — ~$75B for three new 2nm-or-better fabs at Taylor plus in-house HBM base-die production; Fab 1 mass production targeted 2027.
- Apple and Micron are committing ~$8.5B to American-made memory: the first US-produced LPDDR5X on Micron's 1α node at Manassas, VA for Apple's in-house 5G cellular modems, production from 2028 through beyond 2030.
- Open-weight DeepSeek-V4.1-Flash-1214 tied Claude Sonnet 5.5 and GPT-6 Astra on Requesty's 129-task Go-backend coding benchmark — 113/129 solved at $0.13 per solved task, 7.7–30× cheaper than the top three.
- llama.cpp shipped three post-GA builds this afternoon (b13375/b13377/b13378) including a Qwen4-35B-A3B DFlash2 fix and moe-cache per-device expert binding; vLLM bumped NIXL to 1.6.0 and warmed the DeepSeek-V4.1 MXFP4 indexer on ROCm.
- Small-model watch: ATHR-OCR-v1 (0.8B Arabic document OCR, CC BY-NC 4.0, 1.71 GB), Jinen-2B (1.97B JA/EN recurrent MoE, 2.81 GiB VRAM, 363.7 tok/s on RTX 4090), Blink-4.3M (4.3M-param livestream privacy filter, Core ML p95 <30 ms/frame on M5 Pro).

## AI hardware and silicon

**Samsung lifts Texas investment to $133B — three new 2nm fabs at Taylor, HBM base dies in-house**
Event date: December 16, 2026.
Samsung Electronics announced it is expanding its Texas semiconductor investment from more than $37B to as much as $133B. Roughly $75B of that funds three new fabs at its Taylor site producing logic at 2 nanometers or better, alongside in-house production of base dies for advanced HBM and advanced packaging. The first Taylor fab is already operational with mass production targeted for 2027; the second is under construction with production targeted for 2030, and Samsung is upgrading process and infrastructure work at Austin. The company employs ~4,900 people in Texas across design, manufacturing and packaging. US Commerce Secretary Howard Lutnick and Young Hyun Jun (vice chairman/CEO, device solutions division) were quoted in the announcement. Per CNBC, Tesla remains the anchor customer under a $16.5B deal running through 2033, Samsung has confirmed it will make HBM base dies at Taylor, and Korean media report AMD and Nvidia among prospective customers; Samsung has secured land for up to 11 fabs and says it has invested more than $100B in US facilities over five decades.
Why it matters: putting HBM base-die production — the logic layer every HBM stack sits on — on US soil at the same site as 2nm-and-better logic is a verticalization move with no US precedent: Samsung becomes the only memory maker producing leading-edge AI accelerator logic, HBM base dies and packaging in one country. The 2027/2030 production dates land squarely in the next accelerator generation's ramp, and yesterday's TSMC Brazos County announcement ($22.6B, ledger 2026-12-15) now has a second anchor in the same county's industrial base.
Local inference: no consumer-facing product in-window; relevance is the AI accelerator supply chain — 2nm logic + HBM base dies + packaging for 2027+ AI silicon, with Texas land banked for 11 fabs.
Sources:
- Samsung Newsroom, "Samsung Electronics to Expand Advanced Semiconductor Manufacturing Investment in Texas to US$133 Billion," December 16, 2026 — https://semiconductor.samsung.com/sas/local-news/samsung-electronics-to-expand-advanced-semiconductor-manufacturing-investment-in-texas-to-us133-billion/
- CNBC, "Samsung to invest up to $133 billion in Texas chip expansion," published December 16, 2026, 10:15 AM EST — https://www.cnbc.com/2026/12/16/samsung-texas-chip-fab-expansion.html
- Bloomberg via Transport Topics, "Samsung to build three more Texas chip plants in $133 billion AI push," December 16, 2026, 11:17 AM EST — https://www.ttnews.com/articles/samsung-133b-texas-plants-chips

**Apple and Micron pledge ~$8.5B for first US-made LPDDR5X — for Apple's in-house 5G modems**
Event date: December 16, 2026 (HN surfaced 09:29 EST — 252 points, 98 comments, in-window).
Apple and Micron announced an expanded partnership with $8.5B in direct financial commitments funding memory product purchases from Micron's Manassas, Virginia facility. Apple's in-house 5G cellular modems will be built there on Micron's 1α (1-alpha) process — "the first production of LPDDR5X in the United States and the most advanced low-power DRAM ever manufactured domestically" — with production starting in 2028 and lasting beyond 2030. Micron is expanding at Manassas, bringing its total Virginia investment to more than $3B and adding 3,100 direct manufacturing and community jobs. The deal supports Apple's American Manufacturing Program ($600B commitment to US economy); quotes came from Apple's John Ternus and Micron chairman/CEO Sanjay Mehrotra.
Why it matters: LPDDR5X is the memory class of edge AI devices — phones and on-device inference boxes live or die by its capacity and bandwidth. Securing first US-produced 1α LPDDR5X with an $8.5B purchase commitment through 2028+ is a bet that domestic low-power DRAM can anchor an AI-device supply chain, and it gives Micron a demand floor for advanced-node US fab utilization.
Local inference: LPDDR5X is the unified/edge memory class (mobile and Apple-Silicon-style packages); no direct consumer SKU in-window — significance is 2028+ US-made supply for AI devices.
Source:
- Apple Newsroom, "Micron and Apple expand partnership with American-made memory," press release December 16, 2026 — https://www.apple.com/newsroom/2026/12/micron-and-apple-expand-partnership-with-american-made-memory/

## Model releases

**ATHR-OCR-v1 — 0.8B Arabic document OCR, open weights under CC BY-NC 4.0**
Event date: December 16, 2026 (card: "Released 2026-12-16"; HF repo created 09:58 EST per catalog API — in-window).
saai-sa released ATHR-OCR-v1, a 0.8-billion-parameter image-text-to-text model for reading Arabic documents, fine-tuned from OvisOCR3 (Apache-2.0 base). Per the card it beats the base on Misraj-DocOCR MARS (77.4 vs 74.x), KITAB tables TEDS (94.x vs 86.x) and MDPBench (89.x vs 88.x; Arabic subset 94.x vs 91.x), and matches on OmniDocBench v1 (96.x). Weights are 1.71 GB; the repo is gated (access request, then `hf auth login`) and licensed CC BY-NC 4.0. Benchmarks ran on 4× NVIDIA RTX PRO 5000 Blackwell with vLLM.
Why it matters: Arabic document AI has been thin in open weights, and a sub-2 GB model beating its Apache-2.0 base on Arabic handwriting/manuscript benchmarks makes on-prem, self-hosted Arabic OCR deployable on a single consumer GPU — with the non-commercial license string attached for anyone evaluating it commercially.
Local inference: 1.71 GB of weights → fits any 8 GB+ GPU (RTX 3060 12GB class is ample); vLLM or transformers; card numbers measured on RTX PRO 5000 Blackwell.
Source:
- HF model card — https://huggingface.co/saai-sa/ATHR-OCR-v1 (December 16, 2026)

**Jinen-2B — 1.97B JA/EN recurrent-MoE model trained from scratch for $339**
Event date: December 16, 2026 (HF createdAt 11:18–11:19 EST — in-window).
Independent researcher tsuza released Jinen-2B and Jinen-2B-Base, a 1.97B-parameter recurrent mixture-of-experts bilingual (Japanese/English) instruct + function-calling model trained from scratch on 11.76B tokens for ~$339. It selects loop depth R∈{1,2,3} at runtime (~0.32B active params per pass), holds steady-state GPU VRAM at 2.81 GiB with engram offload, and decodes at 363.7 tok/s on an RTX 4090. Benchmarks are modest — BFCL v3 35–36%, HumanEval 7.9% — this is a research-grade architecture demo (TALA-MLA + FoX cache), not a frontier contender; the license is an intersection of upstream terms for non-competing research use.
Why it matters: a from-scratch 2B MoE with a published $339 training budget is a reproducibility data point for the small-model/local community, and a 2.81 GiB steady-state footprint means it runs on nearly any modern consumer GPU or Apple Silicon box.
Local inference: ~2.8 GiB steady-state VRAM with offload; 363.7 tok/s measured on RTX 4090 — sub-4 GB class, function-calling capable.
Source:
- HF model card — https://huggingface.co/tsuza/Jinen-2B (December 16, 2026; Base: https://huggingface.co/tsuza/Jinen-2B-Base)

**Blink-4.3M — 4.3M-parameter on-device privacy filter for livestreams and screen shares**
Event date: December 16, 2026 (HF createdAt 09:53 EST — in-window; top in-window release by likes, 13).
Igorblinkk released Blink-4.3M, a 4.3-million-parameter vision model (17.5 MB of weights) for real-time on-device privacy filtering: it detects stream keys, login codes and addresses directly in video frames from livestreams and screen shares, using visual context and screen layout to separate private information from ordinary text. On an M5 Pro with Core ML, p95 detection time was under 30 ms per frame in both runs of a 720p clip at 30 fps; the card reports StreamBench evaluation. Access is gated (request-based).
Why it matters: a 4.3M-param model doing real-time frame-level redaction under 30 ms on a laptop is a template for on-device privacy tooling that never ships frames to the cloud — small model, real job, measurable latency.
Local inference: 17.5 MB weights; Apple M5 Pro Core ML path measured at p95 <30 ms/frame @720p30; gated ONNX/line weights for other runtimes.
Source:
- HF model card — https://huggingface.co/Igorblinkk/Blink-4.3M (December 16, 2026)

## Update on previously reported

**DeepSeek-V4.1-Flash-1214 — independent coding benchmark: tied frontier at $0.13/solved task** (ledger: 2026-12-14 1214 base release + quant/derivative waves)
Event date: December 16, 2026 (Requesty blog published Dec 16; HN surfaced 11:53 EST, 51 points — in-window; benchmark runs conducted Dec 15).
Requesty (Thibault Jaigu) published a coding benchmark of 129 real Go-backend tasks — router, billing, provider adapters, analytics — graded by hidden tests across easy→xtreme difficulty tiers, same agent harness and tools for every model. DeepSeek-V4.1-Flash-1214 solved 113/129 (87.6%), tying for #4 of 36 models with Claude Sonnet 5.5 and GPT-6 Astra, at $0.132 per solved task ($14.86 total) — 7.7–30× cheaper than the top three (Opus 5.5 $1.01, Fable 5.1 $3.90, Gemini 4 Argon $2.43). It is a 15-point jump over the 1017 revision (72.9%, rank 23): xhard 83.3% vs 46.7%, xtreme 55.6% vs 27.8%, median output 261 tok/s vs 162. The 1214 weights are open and already have an active local quant ecosystem (GGUF/EXL3/MLX tiers in the ledger; Magnitude offload numbers reported Dec 15).
Why it matters: an open-weights Flash-class model matching frontier agentic coding at ~1/8 the cost per solved task is the strongest cost-per-capability datapoint yet for the 1214 family — and because the weights are open, the cost curve is reproducible on owned hardware. Caveat: the benchmark is Requesty-run through its API router; costs are Requesty-billed, not list prices.
Local inference: the 1214 base is 763B (~510 GB at FP8 per the ledger) — local fit is via trellis/offload quants documented in prior editions (RTX 3090 12 / M5 Pro 15 / RTX 5090 27 / DGX Spark 42 tok/s); the benchmark itself is API-routed.
Sources:
- Requesty blog, "New DeepSeek Flash beats Sonnet 5.5 and GPT-6 Astra on our coding benchmark," December 16, 2026 — https://www.requesty.ai/blog/deepseek-v4-1-flash-1214-coding-benchmark
- HN surfacing 11:53 EST, 51 points, 17 comments (in-window).

## Community spins and quantizations

**In-window quant/spin wave — 851 HF repos created 09:06→12:51 EST (9-page catalog sweep, 900 records, span 14:03Z→18:07Z)**
Notable in-window uploads (all createdAt-verified via the HF catalog API; likes ≤5 unless noted):
- DeepSeek-V4.1-Flash-1214 derivative tiers: Jundot/…-oQ2h-ngram-mtp (5 likes, 10:24 EST) and rariruluis/…-DERISKED-EXL3-2xRTX-PRO-6000-hybrid (09:18 EST) — new quant tiers on the reported 1214 family.
- Platform ports: sparerlemming/caramel-2-windows (11:31 EST — Windows/CUDA port extending the Dec 15 MLX ledger entry), ghotriw/koro-kokoro-coreml (11:34 EST — Kokoro-82M CoreML port for Apple ANE), lllzt/cohere-transcribe-2-hexagon-v75 (12:09 EST — Qualcomm Hexagon v75 NPU ASR port).
- Qwen4-35B-A3B churn: nonsonpratico GSQ-RCO-IQ3_XXS-Strata-Metal + OMK derivative (11:27/11:40 EST), grapeV-ai PLE-GGUF (09:42 EST), nectec Pathumma-llm Thai GGUF (11:17 EST), mradermacher Qwen4-27B-A3B-Coder-GGUF (10:53 EST).
- Xylolabs QC wave continues: LFM2.5-VL-1.6B-QC (12:04 EST) — extends the ledger's 1216-am vision-encoder entry.
- Routine quant churn: mradermacher i1 GGUFs (Sundance-26B-A4B-it-qat 10:47 EST; Qwen3-14B-uncensored-abliterated 11:41 EST), scratchery MLX 4-bit (Nemotron-3-Nano-30B-A3B-4bit 12:05 EST; gpt-oss-20b-OptiQ-4bit 11:04 EST).
Why it matters: churn is concentrated on already-reported families (1214, Qwen4-35B-A3B, Sundance) plus platform ports extending those models to new device classes — Windows/CUDA PCs, Apple ANE (CoreML), Qualcomm Hexagon v75 handsets, Apple Silicon MLX. The sweep found no major base-model release in-window: the top in-window repo by likes is Blink-4.3M at 13.
Local inference: the ports matter most — Kokoro CoreML and Caramel-2 Windows bring the two TTS stacks this brief tracks to ANE and CUDA-PC paths respectively; the Hexagon port puts ASR on Snapdragon-class NPUs; 1214/Qwen4 tiers keep 16GB-class and 2×RTX-PRO-6000-class boxes in play.

## Inference software and benchmarks

**llama.cpp: three post-GA builds (b13375, b13377, b13378) + afternoon merge wave** (update on ledger v1.2.0-ga + engine-wave-1216-am)
Event date: December 16, 2026 (tags published 10:30 / 11:19 / 11:34 EST — in-window).
llama.cpp shipped three release tags after this morning's v1.2.0 GA. In-window merges of note: Qwen4-35B-A3B DFlash2 support fix (#33695); the moe-cache pair — per-device cached-expert binding (#34911) and CPU share computed within the graph (#34267); Inkling 2 depth-mix fusion made layout-independent on CUDA (#34883); no_realloc for all decision models (#34579); WebGPU circular PAD/ROLL fix on negative indices (#34825); mmap prefetch disabled for oversized models (#34074); enc-dec GGUF probe skip when the model path is empty (#34879).
Why it matters: the moe-cache and DFlash2 fixes touch MoE offload correctness and speed directly — the mechanism that makes big-MoE models like Qwen4-35B-A3B run on modest VRAM — and three tags in one afternoon is post-GA stabilization tempo.
Local inference: Qwen4-35B-A3B (35B-A3B MoE, the class this brief and the local stack track) gets a DFlash2 fix + per-device moe-cache experts — better offload on RTX 5060 Ti 16GB / DGX Spark class; Inkling 2 CUDA fusion targets the same sub-16GB tier.
Source:
- GitHub releases + commits, ggml-org/llama.cpp — https://github.com/ggml-org/llama.cpp/releases (December 16, 2026)

**Afternoon engine wave: vLLM 13, SGLang 7, TensorRT-LLM 12, ComfyUI 2 in-window merges** (update on ledger engine-wave-1216-am)
Event date: December 16, 2026 (merges 14:07–17:45Z — in-window).
- vLLM: NIXL bumped to 1.6.0 (#73741); DeepSeek-V4.1 MXFP4 indexer MQA-logits warmup at startup on ROCm (#71572); GatedDeltaNet Triton prefill kernels tuned on gfx942 (#62909); GDN prefill autotune skip to protect cold KV cache (#74616); MLA memory-profile hooks for DeepSeek-V3.2 (#74935); RDMA-MR object-store modularization for RL (#73413); confidence-head spec-decode opt-out (#73818); EC keep-mode pause hang fix (#74203); `--skip-model-name-validation` frontend flag (#71501).
- SGLang: Step5 multi-layer MTP speculative decoding (#56992); glm4v redundant-tokenization/mRoPE skip (#55855); transformers>=5 TP styles (#58616); hicache prefetch-wake fix (#58790); NPU MLA pool dtype init (#58787); sglang.kernels imports restored after SM120 registrations (#58782).
- TensorRT-LLM: SM107 (Vera Rubin-class) MegaMoE prefill workspace reduction (#22921); remote gRPC disaggregation in serve/ with hardened auth (#24056); recurrent-state host overhead via CopyPlan (#23948); Qwen4-Exp hyper_connection Triton int64 fix (#23960); WinoVAE Winograd portable compile on Hopper (#24100); CSA2 SM103 pure-FP32 BlockSelect kernels (#23812).
- ComfyUI: Seed3D 3.0 partner-node commit (#18504 — feature first reported Dec 11, ledger #18374; this is a follow-up land) + Tripo/Tencent empty 3D output fix (#18507).
- MLX and Ollama: zero in-window default-branch commits (Ollama's one fetched commit landed 18:08Z, out-of-window).
Why it matters: ROCm is getting first-class DeepSeek-V4.1/GDN attention — AMD's inference stack is maturing for MoE models — NIXL 1.6.0 moves the disaggregation transport, and TRT-LLM's SM107 MegaMoE work tracks the Vera Rubin generation before launch.
Local inference: ROCm gfx942 (MI300 class) tuning + vLLM DSv4.1 indexer warmup = better AMD open-weight serving; the llama.cpp items above remain the consumer-VRAM story; TRT-LLM SM107 is next-gen datacenter silicon, not local.
Source:
- GitHub commits, vllm-project/vllm, sgl-project/sglang, NVIDIA/TensorRT-LLM, comfyanonymous/ComfyUI (December 16, 2026) — https://github.com/vllm-project/vllm/commits/master

### Also noted

**Callosum launched Arbor, an inference-orchestration system for mixed hardware** — blog dated December 16, 2026 (HN 12:28 EST, 3 points). Arbor "learns how to decompose and place work securely across mixed hardware continuously" and is installable on an existing Kubernetes cluster (waitlist). Vendor-reported numbers: 109 tokens per second per user, 83% more output per kilowatt from a mixed fleet than the reference configuration, and 641 coding-agent sessions in 12 hours vs 164 finished by a stock serving engine (3.9×). Supported accelerators span NVIDIA/AMD/Intel plus Trainium, SambaNova, d-Matrix, Tenstorrent, Axelera, Furiosa and Rebellions. Why it matters: multi-vendor pooling is the MSP/small-team answer to accelerator fragmentation — but every number is vendor-self-reported and single-source. Local inference: targets heterogeneous fleets on K8s, not single-GPU local boxes. Source: https://www.callosum.com/blog/introducing-arbor

## Just missed the window

- bleu.green's M5-NAX playbook (Mitchell Lewis, published December 15 — pre-window; HN-surfaced 12:51:53 EST, seconds past fire): oMLX NAX kernel optimization lessons for DeepSeek-V4.1-Flash and Qwen4-35B-A3B on a 256GB M5 Ultra Mac Studio — 83.2→94.1 tok/s decode via upstream oMLX/llama.cpp PRs. Footnoted once (missed: tag).

## Coverage notes

- **Verified this edition: 9 report units** (2 hardware leads, 3 model releases, 1 update-on-previously-reported, 1 quant/spin bundle covering ~20 createdAt-verified repos, 2 inference-software items, 1 also-noted) **+ 1 just-missed footnote**. Counting unit = report units / ledger rows, not individual repos inside bundles.
- **Ledger dedupe — 9 events suppressed as already reported/footnoted:** Nvidia-China shipment-halt re-coverage (intellinews); Huawei Ascend 950DT re-coverage (missed: used); Grafana O11y-1/Gavel-1 Dec 10 + today's RedHatAI/o11y-1-flash re-host (no verified material development); Jalapeño/Vera-Rubin 17× mlq.ai re-coverage (event tweet Dec 15 14:34 EST pre-window, missed: used); wikimedia-hardware (missed: used at 08:05 fire); Samsung HBM4E March-2027; Samsung CPO IEDM (missed: used); DeepSeek-1214 base re-coverage; Cohere ASR pure-C family (missed: used). ~10 further exclusions on scope/pre-window grounds: Arm+Anthropic MHS (physical-AI/robotics device-control standard, not AI silicon or local inference), Opensky "open-source alternative to OpenAI Skydive" (215p HN 10:19 EST — unfetched at hard stop, scope unverified), Nvidia Shield TV 2 pricing (rumor-tier consumer streaming), "97% of chipmaker revenue from circular financing" (industry finance), policy/business cluster (Google $1B FTC schools settlement, state AI lawsuits, Jeffries bill of rights, Anthropic-trust essay, OpenAI Judgement Bubble, South Korea free AI), robotics/RPi/Tesla-EU cluster, Zen 6 IPC leak (no AI angle), AmphionLive-VoiceControl-9B (card dated 2026-12-08 — pre-window disclosure; in-window MLX/FP8 quants are churn on it), Toronto datacenter moratorium (footnote used).
- **Dead lanes this run:** r/LocalLLaMA (new.json 0 bytes + new.rss "Not Found" — two-strike), Tom's Hardware RSS (166 bytes, empty/blocked — new this run), VideoCardz Cloudflare + TechPowerUp RSS 404 + old.reddit 403 (ledger), web_search flaky (ddgs "No results found" on the DGX Spark/mini-PC query — angle dropped on one strike). ServeTheHome feed healthy but nothing in-window (latest = Phison Pascari X201P 15.36TB U.2 review, Dec 15 18:00 EST — pre-window).
- **Indexes:** HF catalog sweep complete (9 pages / 900 records / 851 in-window, span 14:03:21Z→18:07:24Z covering the full window); HN river parsed (355 in-window hits, pages 1–3); GitHub commits+releases for 7 inference repos (MLX 0 commits, Ollama 0 in-window).
- **Hero:** render FAILED at 13:31:18 EST ("GPU release unverified; deferring media render") — delivered without inline banner per the no-hero path.
- **Audio:** disabled fleet-wide — email-only edition.