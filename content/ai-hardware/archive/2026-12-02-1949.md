# AI Hardware & Local Models Brief — Dec 2, 2026, 17:45 ET

**Window:** 2026-12-02 12:45 → 17:45 EST (previous fire → this fire). Report written after the fire time; the window was not stretched. **8 verified report units; 0 re-listed.**

- **Interconnect lead:** Ayar Labs + MediaTek taped out a portfolio of optical engines on TSMC's COUPE platform — OCI-MSA-aligned and 200 Gbps-per-wavelength variants aimed at co-packaged/near-packaged optics for AI scale-up (16:00 EST).
- **On-prem frontier inference:** AWS and Anthropic made Claude available on-premises through AWS AI Factories, with inference running in the customer's own data center on Trainium and NVIDIA hardware behind Nitro v7 isolation (13:41 EST).
- **Community quantization wave:** a focused burst of Inkling-2-Mini spins — a 12 GB Ampere tier that decodes ~11% faster, vision-capable AMD Loom packages for Strix Halo, and new MLX/EXL tiers. No new base-weight flagship.
- **Inference software:** steady in-window merges across vLLM (Humming WNA16 1.1–3.4× E2E), SGLang, TensorRT-LLM (Inkling-2 Modeling V2 day-0) and llama.cpp (builds b12928–b12931). No new silicon or MLPerf result.

---

## AI hardware and silicon

**Ayar Labs and MediaTek tape out optical engines on TSMC's COUPE platform**
*Event date: 2026-12-02 (announcement 16:00 EST / 21:00 UTC).*
The two companies announced a successful tape-out of a jointly developed portfolio of optical engines built on TSMC's COUPE (Compact Universal Photonic Engine) platform, which hybrid-bonds electronic and photonic integrated circuits. The portfolio spans OCI-MSA Gen1-aligned engines (optimized for low power/high switch radix), Gen2-targeting engines for the next SerDes generation, and a 200 Gbps-per-wavelength PAM4/CWDM variant targeting IEEE P802.3dj and future bidirectional links. MediaTek contributes SerDes/ASIC design, Ayar the optical engine and high-volume manufacturing; all target near-packaged (NPO) and co-packaged (CPO) integration for custom XPUs and high-radix switches. This is a tape-out / first-silicon milestone for customer evaluation — TokenPost explicitly notes no commercial production or customer orders are established yet. Ayar is backed by AMD, Intel, MediaTek, NVIDIA and Wiwynn, and won TSMC's Demo of the Year at the 2026 North America Technology Symposium.
**Why it matters:** optical I/O is the main escape route from copper's reach/energy-per-bit ceiling in rack-scale AI. COUPE is already proven in NVIDIA's Spectrum-X/Quantum-X CPO switches, so a second merchant source (MediaTek XPUs) broadens the supply chain for multi-rack scale-up and disaggregated compute.
**Local inference:** datacenter/scale-up interconnect — no direct fit on 16 GB-class desktop cards; relevant only to cluster and switch-build planning, not single-GPU serving.
Sources:
- "Ayar Labs and MediaTek Collaborate to Tape Out Portfolio of Optical Engines on TSMC's COUPE Platform," Business Wire, 2026-12-02 16:00 EST — https://www.businesswire.com/news/home/20261202454491/en/Ayar-Labs-and-MediaTek-Collaborate-to-Tape-Out-Portfolio-of-Optical-Engines-on-TSMCs-COUPE-Platform
- "Ayar and MediaTek say TSMC is all ready to start cranking out next-gen optical engines," The Register (Tobias Mann), 2026-12-02 21:00 UTC — https://www.theregister.com/networks/2026/12/02/ayar-and-mediatek-say-tsmc-is-all-ready-to-start-cranking-out-next-gen-optical-engines/5314080
- "Ayar Labs, MediaTek Develop Optical Engines With TSMC for AI Chips," TokenPost, 2026-12-02 16:16 EST — https://www.tokenpost.com/news/technology/67210

**AWS and Anthropic bring Claude on-premises via AWS AI Factories**
*Event date: 2026-12-02 (announced at re:Invent, 13:41 EST).*
Enterprises can now run the Claude model family on-premises through AWS AI Factories, with inference running entirely on infrastructure in the customer's own data center so prompts and outputs never leave the site. AWS AI Factories are managed racks relying on Nitro v7 workload isolation with "Zero Operator Access," using AWS Trainium and NVIDIA GPUs; Claude is served through Amazon Bedrock inside the factory. Anthropic framed it as a technical barrier rather than a zero-data-retention promise; Akbank, Forlex and Petrobras were named as customers.
**Why it matters:** this is a hardware-sizing data point for on-prem inference — frontier-class weights are moving into customer-owned racks with guaranteed operator isolation, which is the same requirement driving self-hosted stacks. It is a closed model, not open weights; no quantization or downloadable checkpoint is involved.
**Local inference:** requires an AWS AI Factory rack (Trainium/NVIDIA) — not a self-hostable model release; no VRAM/GGUF fit.
Sources:
- "AWS will let you run Claude on-prem so you don't have to trust Anthropic with your data," The Register (Thomas Claburn), 2026-12-02 18:41 UTC — https://www.theregister.com/ai-and-ml/2026/12/02/aws-will-let-you-run-claude-on-prem-so-you-dont-have-to-trust-anthropic-with-your-data/5314063
- "AWS and Anthropic bring Claude on-premises via AI Factories," About Amazon, 2026-12-02 — https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents

**Also noted (hardware):** AMD CTO Mark Papermaster said high RAM prices will "free up more memory for servers" as the desktop PC market declines (Tom's Hardware, 21:00 UTC) — a memory-availability comment, not a product or spec change. Separately, a Chiphell leak claims Zen 6 "Olympic Ridge" desktop CPUs will exceed 6 GHz and a firmware teardown revealed "PBO Nitro" with per-chiplet undervolting (TechPowerUp 19:28–20:02 UTC) — OC/leak material with no AI-capability change; treat as rumor.

---

## Model releases

No new base-weight flagship or license change was first disclosed in this window. Trending leaders (Amazon Ergo, Inkling-2-Mini, Ternary-Bonsai 2.5) are all earlier events already covered in prior editions and are not re-listed.

---

## Community spins and quantizations

**Inkling-2-Mini quantization wave — 12 GB Ampere, AMD Loom vision, MLX and EXL tiers**
*Event dates: 2026-12-02, uploads ~16:37–17:43 EST (21:37–22:43 UTC), all inside the window.*
Several distinct community packages landed in the window, all building on Thinking Machines' Inkling-2-Mini (26B MoE / ~3.4B active, 1M ctx, Apache-2.0):
- **jakeatx/Inkling-2-Mini-ATX-v0.8-12GB-GGUF** — a 4.1 bpw, 13.47 GB build for RTX 30-series 12 GB cards, requiring llamAmpere v0.8. Experts stay in system RAM with a VRAM-resident hot-expert cache and 4-bit SJ-KVaRN KV; the author reports ~11% faster decode and ~2.2× faster prompt ingestion than the prior 12 GB file, at KLD 0.0063 / 96.9% top-token match. A sibling 4.4 bpw / 24 GB tier uploaded alongside it.
- **johnlockejrr/caveman-so-Caveling-2-Mini-vision-loom** — an AMD Loom 0.3.0 vision package for Strix Halo built on Caveman's concise-reasoning fine-tune (attention-only; experts, loop gates, vision encoder and MTP drafter byte-identical to base). The card reports 48.5 vs 25.0 tok/s decode over llama.cpp at 32K context.
- **OpenGryd/Qwen3.6-35B-A3B-4BIT-MLX-MTP-NO-CJK**, **lutrafs/SingVL-S1-4B-MLX-4bit/8bit** (typed-decision VLM), **mr-andrey-isachenko/Tenet-Inkling-2-Mini-26B-A3B-Unslop-v3-loom**, **QuaintDrawer/Inkling-2-Mini-Unbound-v3.1-IQ4_XS-GGUF**, and **ebueltemeyer/Swift-1.5-Ornith-9B-openvino** round out the wave.
**Why it matters:** the 12 GB and Strix Halo tiers push a 26B multimodal MoE onto consumer-class memory budgets, and the byte-identical-expert fine-tunes show the ecosystem is learning to trim "overthinking" without touching the routed weights or draft head. Numbers are author-reported; no independent reproduction this window.
**Local inference:** 12 GB Nvidia (Ampere+, llamAmpere required, experts offloaded to RAM); 24 GB tier; AMD Strix Halo via Loom 0.3.0; Apple Silicon via MLX 4/8-bit; Intel via OpenVINO.
Source: Hugging Face model cards, 2026-12-02 (createdAt 21:37–22:43 UTC) — https://huggingface.co/jakeatx/Inkling-2-Mini-ATX-v0.8-12GB-GGUF ; https://huggingface.co/johnlockejrr/caveman-so-Caveling-2-Mini-vision-loom ; https://huggingface.co/OpenGryd/Qwen3.6-35B-A3B-4BIT-MLX-MTP-NO-CJK

---

## Inference software and benchmarks

**Inference-stack merges (in-window), 12:45–17:45 EST**
- **vLLM** — commit `cd1ee5c4` replaces per-forward dequantization with the Humming path for WNA16 linear layers, reported 1.1–3.4× end-to-end throughput improvement (21:11 UTC); `9b17e4f6` routes Muse Spark PTPC FP8 experts through AITER (19:48 UTC); `40e16a24` enables dense prefill for SM120 FlashInfer sparse MLA; `631cab71` folds Gemma4 post-attention residual into pre-FFN RMSNorm. Nine in-window merges total; the notable Kimi K3 TP8×DCP8 decode commit landed after the fire time and is excluded.
- **TensorRT-LLM** — `ef375f87` loads Inkling-2 checkpoints for Modeling V2 targets (19:36 UTC, day-0 support); a release/1.3 branch mass-merge back to main (`ec8184a9`, 20:42 UTC).
- **SGLang** — `1cc128b5` skips prefix rewrite for requests already holding their req_to_token row; `7d8943de` keeps overlap scheduling for custom logit processors at verify; `ccb96bce` keeps tiny per-step H2D copies off the copy engine on PD host-receive; `e47df144` adds a path allowlist for multimodal local media reads. The #50051 "last decode before prefix insert" commit was already reported in the prior edition and is not re-listed.
- **llama.cpp** — builds b12928–b12931 published in-window (17:47–21:19 UTC); `33553` switches jinja input marking to a bitmask. Ollama merged shared response-ID and stream-error preservation fixes (#20080, #20063).
**Why it matters:** the through-line is putting weights and KV where the bandwidth is — Humming/AITER on AMD, WNA16 weight-only paths, and PD-disagg copy-engine hygiene — plus day-0 engine coverage for the Inkling-2 architecture. These are incremental throughput/correctness changes, not a benchmark record.
**Local inference:** direct benefit to consumer and workstation serving (SM120/Ada and RDNA paths); no VRAM-class ceiling change from this window's commits.
Sources: https://github.com/vllm-project/vllm/commits/main ; https://github.com/NVIDIA/TensorRT-LLM/commits/main ; https://github.com/sgl-project/sglang/commits/main ; https://github.com/ggml-org/llama.cpp/commits/master (commit timestamps 17:46–22:41 UTC)

---

## Just missed the window

- **BasinKV — drop-in sparse KV offload to RAM/NVMe for llama.cpp, SGLang and vLLM.** Disclosed 2026-11-30 (HN post 12:05 EST, 40 min before the window opened). Keeps a fixed ~2,048-token GPU KV working set, scores evicted blocks on GPU, and prefetches over PCIe UVA so FlashAttention and full CUDA graphs run unmodified; author reports 256K context decoding flat at 67 tok/s on a 24 GB L4 where stock llama.cpp OOMs from 64K. Substantive, but out of window — footnoted once, never again. https://zellige.ai/research/basinkv-launch

---

## Coverage notes

- **Verified count:** 8 report units (1 interconnect lead, 1 on-prem hardware, 1 hardware also-noted bundle, 0 model releases, 1 community-quant roundup covering ~7 packages, 1 inference-software roundup, 1 just-missed footnote). Counts are by underlying event/roundup, not by individual commit or repo.
- **Dedupe:** candidates suppressed as already reported from the 14:51 and earlier fires included the Mouse Computer dual-R9700 DAIV FM-A9A70 workstation, Micron 1-gamma 64 GB CUDIMM (already footnoted), NAND Q3 +25.2% revenue, SGLang #50051, Ollama #20077, and the Caveling/Ergo/Flint items already carried. Roughly a dozen candidates suppressed; the once-only BasinKV footnote is newly tagged `missed:`.
- **Dead/thin lanes:** r/LocalLLaMA returned captcha/404; HN community river was sparse (mostly Show-HN utilities, no substantive local-AI release in-window); web_search was intermittently down; HF createdAt feed is capped (~100 records/query, partial), so very small uploads may be missed; vLLM's Kimi K3 DCP8 commit and several HF uploads at 22:46–23:15 UTC landed just after the fire time and were excluded.
- **No padding:** no new silicon, no MLPerf/token-per-second record, and no open-weight flagship re-report were available in this window.
