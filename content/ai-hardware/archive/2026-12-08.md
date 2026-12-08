# AI Hardware & Local Models Brief — Nova Lake NPU 4.1x leak, vLLM v0.35.0, llama.cpp built-in MCP (Dec 8 catch-up)

Window: 2026-12-07 18:03 EST → 2026-12-08 12:53 EST. Catch-up fire: this run's 07:45 slot failed on an inactivity timeout and produced no report, so the window is anchored mechanically to the end of the last recorded fire (2026-12-07 18:03 EST), per ledger precedent.

TL;DR
- Intel's 28-core Nova Lake-S Core Ultra 9 4950K surfaced in Geekbench AI with a sixth-generation NPU scoring ~4.1x Arrow Lake's quantized throughput (67,918 vs 16,451) — a large jump in desktop-NPU local-AI headroom ahead of an early-2027 Core Ultra 4000 / LGA-1954 launch.
- vLLM v0.35.0 landed (1,709 commits): Python 3.14 / CUDA 13.2 / ROCm 10.1 defaults, Kimi K3.1 Pro + Tencent HY4 + Inkling 2 fully servable, and a large NVIDIA/AMD decode-speedup series.
- llama.cpp made MCP a built-in extension and added server-side agent tools (--agent) — local inference stacks grow native tool/agent plumbing without external harnesses — alongside six in-window builds (b13070–b13077).
- A heavy community quantization wave hit Hugging Face in-window (~30 GGUF repos): Qwen4-35B-A3B spins (nokeepai Unbound, richardyoung Rebel tiers, OpenThai2.2) plus ladders of internlm Sage-Evolve-35B (MIT), zgcagi ZGCM-1.5-27B, Mubit SecOps-CTI-8B, and Baidu OfficeRL-9B.
- HiSilicon's Hi3403V100 4K AI-vision SoC (10.4 TOPS INT8) surfaced via CNX, with Orange Pi's $119 AIFLY drone SBC coming.

No new base-weight model releases verified in-window; the model activity is community quants/spins of pre-window bases (covered under Community spins).

## AI hardware and silicon

**Intel Core Ultra 9 4950K (Nova Lake-S) appears in Geekbench AI — sixth-gen NPU ~4.1x Arrow Lake quantized** — Dec 8, 2026

Intel's unreleased 28-core Nova Lake-S desktop chip (Core Ultra 9 4950K: 8 P-cores + 16 E-cores + 4 LPE, 36 MB L3, 3.4 GHz base / 5.4 GHz boost, 125 W) showed up in Geekbench AI 1.8.0 run on the OpenVINO NPU backend, paired with an unannounced MSI PRO Z990-S WIFI7 (MS-7F11) board. It scored 12,006 single-precision, 38,300 half-precision and 67,918 quantized versus the Core Ultra 9 285K's 9,870 / 10,542 / 16,451 on the same benchmark — +22% / +263% / +313%, i.e. roughly 4.1x the Arrow Lake flagship's quantized NPU throughput. VideoCardz notes Intel is moving desktop to a sixth-generation NPU rated at 77 peak TOPS versus Arrow Lake-S's 13 TOPS (~6x), with Core Ultra 4000 + LGA-1954 expected early 2027.

Why it matters: the desktop NPU is becoming a first-class local-AI inference target, and a ~4–6x quantized jump would put meaningful INT8/FP8 on-device throughput on mainstream sockets without a discrete GPU. Caveat: two separate systems produced the comparison, so treat the deltas as preliminary.

Local inference: targets future Nova Lake desktops (early 2027, LGA-1954/Z990); 77 TOPS NPU via OpenVINO for quantized (INT8/FP8) on-device models — no discrete GPU required.

Source: VideoCardz — "Intel Core Ultra 9 4950K and MSI PRO Z990-S WIFI7 appear in Geekbench AI," Dec 8, 2026 14:44 GMT (09:44 EST), https://videocardz.com/newz/intel-core-ultra-9-4950k-and-msi-pro-z990-s-wifi7-appear-in-geekbench-ai
Source: TechPowerUp — "28-Core Intel 'Nova Lake-S' Core Ultra 9 4950K Appears in Geekbench AI Testing," Dec 8, 2026 10:18 ET, https://www.techpowerup.com/355580/28-core-intel-nova-lake-s-core-ultra-9-4950k-appears-in-geekbench-ai-testing
(also covered by Tom's Hardware, wccftech, guru3d, windowsforum)

**HiSilicon Hi3403V100 4K AI-vision SoC — 10.4 TOPS INT8, Orange Pi $119 AIFLY board coming** — Dec 8, 2026

CNX Software detailed the HiSilicon Hi3403V100, a quad-Cortex-A55 (1.4 GHz) SoC for 4K AI vision (smart cameras, drones) with a 10.4 TOPS INT8 / 15.2 TOPS INT4 image-analysis engine (two engines: 4.8 + 5.6 TOPS), a dual-core Vision Q6 DSP with stereo-depth and matrix-acceleration units, 4Kp60 H.265/H.264 encode/decode, and up to 8 GB DDR4/LPDDR4x — at 5.2 W typical. Orange Pi's upcoming AIFLY SBC based on it is slated at $119+ (4 GB) / $179+ (8 GB).

Why it matters: edge vision-AI silicon keeps climbing in TOPS-per-watt, and a $119 Orange Pi board puts 10-TOPS-class camera/drone inference within hobbyist reach. (CNX flags the Chinese datasheet contains obvious errors; specs may be imperfect.)

Local inference: edge AI-vision SoC (10.4 TOPS INT8, 5.2 W), not an LLM box; Orange Pi AIFLY SBC $119+/4GB for smart-camera/drone vision models.

Source: CNX Software — "HiSilicon Hi3403V100 4K AI vision SoC offers Cortex-A55 cores, 10.4 TOPS of AI performance, motor control block," Dec 8, 2026, https://www.cnx-software.com/2026/12/08/hisilicon-hi3403v100-4k-ai-vision-soc-offers-cortex-a55-cores-10-4-tops-of-ai-performance-motor-control-block/

## Model releases

No new base-weight model releases were verified in-window. The open-weight activity in this window is community quantization/fine-tune spins of pre-window bases (Sage-Evolve-35B and ZGCM-1.5-27B bases are Dec 3; OfficeRL-9B base is Dec 7; nokeepai Unbound base is Dec 5) — see Community spins below. (Cohere Transcribe 2 / Nano open-weight ASR was disclosed Dec 7 within the previous fire's window and its GGUF ladder is already in the ledger; not re-listed. Meta Muse Ember 1.1 is a closed API model with no local weights — out of scope.)

## Community spins and quantizations

**In-window GGUF wave: Qwen4-35B-A3B spins + ladders of Sage-Evolve-35B, ZGCM-1.5-27B, Mubit SecOps-CTI-8B, OfficeRL-9B** — Dec 8, 2026

Roughly 30 GGUF repos landed across bartowski and mradermacher in-window. Headliners: bartowski's ladder of nokeepai/Qwen4-35B-A3B-Unbound (roleplay/creative fine-tune of Qwen4-35B-A3B, Apache-2.0; an update to the Dec 7 cmod Unbound entry) and of internlm/Sage-Evolve-35B (MIT, Qwen3.5-MoE "self-improvement" post-training, ~35.9B params); mradermacher's i1 tiers of richardyoung's Qwen4-35B-A3B Rebel / Rebel-Think / Rebel-Lite heretic (decensored) series, of MubitLabs/Mubit-Llama-3.1-8B-SecOps-CTI (cybersecurity CTI/CWE/CVSS fine-tune), of baidu-frontier-research/OfficeRL-9B (office-agent RL), and a weight-orthogonalized llama-3-8b abliteration. Also in the wave: zgcagi/ZGCM-1.5-27B (Apache-2.0 multimodal reasoning/code/agent VLM, arXiv 2612.09708), iapp/OpenThai2.2-Qwen4-35b-a3b (Thai), KrynexAI-1.6-350M-Instruct-Mobile (edge), ELISAR-Edge-TARA-Qwen3-1.7B (automotive ISO-21434 threat modeling), Skywalker0410/ZoomLynx (active-perception VLM), MSALabPKU/SAMTok-v2-4B, MobiusQuant/MobiusDM-v2-Pro-4B (quant-finance), himalaya-ocr-0.96b (Nepali OCR), Humanizer-2B, Gleam-30B-Heretic-v2-pruned, Tane-Heretic-Gemma-4-E2B, EEU-Spark-X2.6-4B abliterated, Luro-Nemotron-3.5-Bolt-E4B-Heretic, and catbird-26B-A4B (Gemma-4 heretic).

Why it matters: the Qwen4-35B-A3B spin ecosystem is maturing fast (roleplay, heretic/decensored, Thai-language, cyber-FT tiers within days of the Dec 4 base), and the quant wave keeps widening the runnable-model surface for 16–24 GB cards.

Local inference (VRAM class): Qwen4-35B-A3B / Sage-Evolve-35B / ZGCM-1.5-27B / Unbound tiers — Q4 ≈ 16–22 GB (24 GB-card class; IQ3-class ≈ 14 GB fits a 16 GB RTX 5060 Ti); 8–9B models (Mubit SecOps-CTI, OfficeRL-9B, Orthogonalized llama-3-8b) — Q4 ≈ 5–6 GB (8–12 GB cards / CPU); 350M–1.7B models (KrynexAI, ELISAR, himalaya-ocr) — CPU/edge/phone class.

Source: Hugging Face — bartowski (https://huggingface.co/bartowski) and mradermacher (https://huggingface.co/mradermacher) createdAt feeds, Dec 8, 2026 (in-window repos listed above); base models: https://huggingface.co/internlm/Sage-Evolve-35B , https://huggingface.co/zgcagi/ZGCM-1.5-27B , https://huggingface.co/nokeepai/Qwen4-35B-A3B-Unbound , https://huggingface.co/baidu-frontier-research/OfficeRL-9B

## Inference software and benchmarks

**vLLM v0.35.0 released — Python 3.14 / CUDA 13.2 / ROCm 10.1 defaults, Kimi K3.1 Pro + HY4 + Inkling 2 servable, big decode-speedup series** — Dec 8, 2026 (06:07 EST)

vLLM shipped v0.35.0 (1,709 commits, 571 contributors). Release highlights: Kimi K3.1 Pro fully servable across NVIDIA Blackwell and AMD MI355X (specialized decode, DCP, P/D disaggregation, GQA DSpark drafts); Tencent HY4 / HY4 Flash multimodal with DFly speculative decoding and ROCm MI355X; Thinking Machines Inkling 2 Small (594B-A17B, 1M context) and Mini across Blackwell/Hopper/Ada/Ampere/Rubin; Nemotron Shortcut + Nemotron Labs Diffusion 3B/8B; Liquid AI LFM3-Omni; MiniCPM5-15B-A2.5B; IBM Granite Docling; ShieldGemma 2 for /classify; Base Labs mammoth-1/elephant-1; OmniASR and Youtu-LLM via the Transformers backend; and DeepSeek-V4.1 on A100 (SM80) and H100 (SM90). Defaults move to Python 3.14, CUDA 13.2.1 (FlashInfer 0.7.6.post1) and ROCm 10.1 (AITER 0.1.30.post2, MORI 1.2.4). Performance series: GLM-5.3-Flash latency_specialized default on GB300 (+27.0% E2E), MiniMax-M3.1-Flash CuTe DSL specialized decode 32–33% faster at c=1 on GB300, Qwen4Exp Blackwell FP8 QSA (2.63x decode/verify, 1.37–1.42x prefill), copy-engine pipeline parallel over NVLink by default, and flashinfer_nvlink_one_sided all2all by default on Blackwell/Rubin (+10.5% on Qwen3.5 397B NVFP4 disaggregated serving). AMD: DeepSeek-V4.1-Flash TP8 monokernel 2.16x faster decode at c=1 (1.71x at c=4) on 8xMI300X, Kimi-K3 vanilla MonoKernel +46.2% output throughput at c=1 on MI355X, mxfp4_mla KV cache 3.76x tokens/GiB vs BF16, per-tensor FP8 KV (+12.5% capacity). Engine core adds DSpine speculative decoding, anchor-first DFlash/DFlash2, HiSparse extended to GLM-5.3-Flash (3.4–4.8x more concurrent long requests), GDS KV offloading and cross-engine NVLink/RDMA Engram & PLE pools. 24 security-hardening PRs; breaking removals include Mamba1, lm-format-enforcer, DBRX, TeleChat2/3.

Why it matters: v0.35.0 is the release that makes the current open-weight frontier (Kimi K3.1 Pro, HY4, Inkling 2) servable on both NVIDIA and AMD at once, and the decode-speedup series directly raises tokens/sec on the hardware people actually run.

Local inference: server-class focus (GB300/MI355X/B200/H100/A100); the ROCm 10.1 + monokernel work benefits prosumer AMD (MI300X/MI355X), and DSv4.1-on-A100/H100 widens used-server local serving — consumer RTX relevance is indirect via the Qwen4Exp/NVFP4 kernel work.

Source: GitHub — vllm-project/vllm release v0.35.0, published 2026-12-08T11:07:57Z (06:07 EST), https://github.com/vllm-project/vllm/releases/tag/v0.35.0

**llama.cpp makes MCP a built-in extension and adds server-side agent tools (--agent); six builds b13070–b13077** — Dec 8, 2026

A coherent feature wave merged in-window: MCP became a built-in extension with its client moved to @ggml-org/llama-mcp (#34091), llama-server gained browser/agent tools behind --agent (#34107), Llama Chat got its own tools through the tools extension point (#34112, #33750), and the moe cache became usable with direct I/O (#34038). Hardware support widened with initial Vulkan PowerVR GPU support (#32400), SYCL XMX "complete type support" (#32730), CUDA MMQ stream-k column-tile rework (#32921), a qwen4exp fused-QKV fix (#33853), and Mage-VL base-model convert support (#34077). Six builds shipped: b13070–b13077 (03:29–10:26 EST).

Why it matters: native MCP + server-side tool plumbing turns llama-server into a local agent runtime — tool-using agents on local weights without an external harness — and the PowerVR/SYCL XMX work widens the supported-GPU matrix.

Local inference: runs on llama.cpp's full backend matrix (CUDA / ROCm / Metal / Vulkan / SYCL / Hexagon NPU / OpenCL) — consumer GPU through workstation, Apple Silicon, and edge NPU; the --agent/MCP wave makes llama-server a local tool-agent host.

Source: GitHub — ggml-org/llama.cpp commits #34091/#34107/#34112/#33750/#34038/#32400/#32730/#32921/#33853/#34077 and releases b13070–b13077, Dec 8, 2026, https://github.com/ggml-org/llama.cpp/releases

**In-window merge waves: SGLang, TensorRT-LLM, Ollama, ComfyUI** — Dec 8, 2026

SGLang: PLE host table on transparent huge pages (#51065), router KV-indexer placement + Global KVCM backend (#56248), WeightCache snapshot protocol (#53081), SM80 DeepSeek-V4 fused indexer (#54322/#54279), an AMD dsv41 sparse-attention/engram-staging/prefill-kernel series, a single-GPU Qwen3.8-Flash-Next FP8 AgentX recipe on MI355X (#56171), SemiAnalysis AgentX launch refresh (#56356), B200 Triton 3.8 TMA FP8 MoE configs (#54069), diffusion Light decoders TAESD/TAEHV (#44018), Vidu S3 Avatar (#55987), Intel Xeon CPU recipes (#55956) and XPU unified-memory HiCache (#48600). TensorRT-LLM: Blackwell persistent-GEMM Block-32 Gumbel-Max argmax epilogue (#23189), mHC MoeSharedAdd/MoeCombinePlane fusion (#23187), Kimi K3.1 SM107 DEP16 static expert placement (#23405), DeCo-Attention VisualGen compensation channels (#22970), KVCacheManagerV2 tech blog (#22964) and a Python 3.14 wheel (#23334). Ollama: mlxrunner batch drafting proposals + recurrent replay (#19769), MLX Metal resource-limit handling (#20261), per-model thinking levels (#20186). ComfyUI: Gemini Nano Banana 3 partner nodes (#18295) and BFL nodes moved to Comfy Router (#18276). No new releases in these four (SGLang v1.0.0 / TRT-LLM v1.4.0rc5 / Ollama v0.40.22-rc0 / ComfyUI v0.47.0 all pre-date the window).

Why it matters: the steady merge flow keeps the open-weight serving stack current on new architectures (Kimi K3.1, HY4, Inkling 2, Qwen4) and keeps expanding AMD/Intel-XPU/Apple-Silicon parity.

Local inference: SGLang/TRT-LLM target NVIDIA + AMD datacenter/prosumer GPUs; Ollama's mlxrunner work benefits Apple Silicon local serving; ComfyUI's Nano Banana 3 nodes are a closed-API integration (not local weights).

Source: GitHub — sgl-project/sglang, NVIDIA/TensorRT-LLM, ollama/ollama, Comfy-Org/ComfyUI commit feeds, Dec 7 23:03 UTC → Dec 8 17:53 UTC, https://github.com/sgl-project/sglang/commits/main

## Coverage notes

- 6 verified report units (2 AI-hardware/silicon, 0 new base-weight model releases, 1 community-quantization roundup, 3 inference-software) + 0 formal "just missed" footnotes this run.
- Ledger dedupe: ~20 candidates suppressed as already-reported (Cohere Transcribe 2 GGUF + Samsung DRAM +20% + QNAP QAI-16700 + MSI MS-C931 from the Dec 7 fires; GIGABYTE Wildcat Lake BRIX Dec 3; Arc Pro B65 Super Dec 4; Amazon Ergo Dec 1/4; Fujitsu PHOTON Dec 4; Xing4.1 Preview Nov 22; Canva Qwen3.5-4B Dec 3; Huawei Ascend 950 rental Dec 2; Trainium Dec 1; Kyber Galaxy Dec 1; GMKtec EVO-X5 Pro Nov 30; Wildcat Lake-R Dec 6; NVIDIA Q4 gaming-supply cut Nov 30; MS idle-GPU patent Nov 9; Cerebras-NVIDIA + GPUzilla export-control footnoted Dec 2). 0 re-listed.
- Out-of-scope exclusions: Meta Muse Ember 1.1 (closed API, no local weights), Brazil 7,200-petaflop supercomputer (national DC infrastructure), Ceres silicon-photonics $65M raise (funding), WD TrackFlex UltraSMR (storage), TerraMaster F4-213 NAS (consumer), Qualcomm IPQ9670/IPQ5210 Wi-Fi 8 boards (networking), System76 Meerkat mini-PC (published ~13:00 EST, past the 12:53 window end, and not AI-positioned), GeForce RTX 60 "Rubin" schedule + Q4 supply-cut sidebar (gaming GPU / already reported).
- Out-of-window (disclosed before 2026-12-07 18:03 EST, inside the previous fire's window which did not report them): SamePath deterministic-inference paper (arXiv 2612.11575, submitted Dec 7 12:53 EST), DGX Spark Qwen4-35B-A3B 100.2 tok/s tuning repo (Djordje-Stojanovic/dgx-spark-inferencetune, pushed Dec 7 13:02 EST, HN 15:15 EST), R9700 Qwen4 1M-context bench (HN Dec 7 13:37 EST), speakrail interactive voice agent (HN Dec 7 11:24 EST), entropy-coded trellis quantization (HN Dec 7 17:10 EST).
- Coverage limitations: r/LocalLLaMA unreachable (captcha/404, consistent with prior runs) — community lane covered via the HN Algolia river instead; Hugging Face createdAt feed capped at ~40–100 records (partial, spans only the last ~30 min of the window — author feeds used for the quant wave); web_search backend flaky (several queries failed/returned nothing); The Register /hardware/ and TechPowerUp /news/ deep pages failed to fetch (front pages used); VideoCardz/TechPowerUp deep-link guesses avoided (cited only fetched URLs). No new base-weight flagship and no new silicon launch in-window — a thin hardware day, reported as such.