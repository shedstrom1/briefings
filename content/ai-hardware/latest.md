# AI Hardware & Local Models Brief — one RTX 4090 serves the full 748B DeepSeek; Europe's first sovereign AI server ships

**Window:** 2026-12-03 13:26 EST → 18:14 EST (late 17:45 firing; previous fire 13:26 EST). New items only; deduped against the reported ledger.

- **A single 24 GB RTX 4090 served the unmodified 748B-parameter DeepSeek-V4.1-Flash at release FP8+MXFP4 precision** — 78.76 tok/s decode on a filmed long-generation run, using one EPYC 9534 socket and 468.1 GiB of host RAM. The catch: the price is almost entirely ECC memory, and the engine is closed-source.
- **SiPearl and Axelera AI delivered what they call Europe's first sovereign AI server** — a French Rhea1 Arm CPU paired with four Dutch Europa AI accelerators in PCIe form, first units shipping this week, wider availability in 2027.
- **No qualifying open-weight flagship landed in this window.** Black Forest Labs' FLUX 3.1 Image is API/Studio-only with no weights released, so it is out of scope; the in-window quantization wave was all community GGUF/EXL3 tiers of already-reported models.
- **Overnight merge traffic stayed busy:** ROCm MXFP4 routed-expert capture in vLLM, Blackwell indexer race fixes in TensorRT-LLM, Cosmos3 simulation perf in SGLang, and a Vulkan pool1d shader plus Hexagon conv2d work in llama.cpp.

## AI hardware and silicon

**Europe's first "sovereign" AI server pairs a French CPU with four Dutch AI accelerators**
*Event date: 2026-12-03 (announced at the Tech Creators Summit at the Élysée Palace, Paris; Register published 15:27 EST)*

SiPearl and Axelera AI announced delivery of a system they describe as Europe's first truly sovereign AI server, built from SiPearl's Rhea1 Arm CPU and four Axelera Europa AI accelerators in a PCIe form factor. The Register notes Europa is roughly comparable to a six-year-old Nvidia A100 with about 80% of its memory and a tenth of its memory bandwidth, but draws just 45 W — about a tenth of an A100. The companies argue MoE models shift the burden from FLOPS and bandwidth to memory capacity, and say a future eight-socket Titania system will deliver roughly 20 PFLOPS dense FP8, 1 TB of memory, and 20 TB/s — claiming it can hold a 1.6-trillion-parameter model at FP4. First deliveries are due "over the next week," with wider European and international availability in 2027. The Rhea1 core itself dates to 2020 and powers the CPU partition of Europe's most powerful supercomputer.

**Why it matters:** It is a genuine, shipping non-US inference stack rather than a roadmap slide, and its pitch is squarely about escaping dependence on export-controlled US accelerators. Whether it is "competitive" is another matter — four Europa cards will not challenge an A100, let alone a Rubin, on raw throughput.

**Local inference:** Four Europa PCIe accelerators at 45 W each on a Rhea1 Arm host; aimed at traditional computer-vision ML and, via the Titania roadmap, FP4 MoE inference at ~20 PFLOPS FP8 / 1 TB / 20 TB/s per eight-socket system. No consumer/GPU-class pricing disclosed.

Source: "CPU collab releases sovereign server for European AI," The Register, 2026-12-03 20:27 UTC — https://www.theregister.com/systems/2026/12/03/cpu-collab-releases-sovereign-server-for-european-ai/5314408

## Model releases

No open-weight model release qualified inside this window. The nearest candidate — **FLUX 3.1 Image** from Black Forest Labs, announced 2026-12-03 and surfaced on HN at 13:30 EST — is available only through BFL's Image Studio and API at $0.015–$0.030 per 1 MP image; weights are licensed to enterprises for fine-tuning but were not released or quantized in-window. A cloud-only API launch with no locally runnable weights, it is out of scope for this brief. Reported Qwen4 native support (Transformers #51678, llama.cpp #33626) and MedGemma 2 were covered in the 08:50 and 13:26 firings and are not repeated.

## Community spins and quantizations

**Day-0 quant wave: flint NVFP4, Inkling-2-Mini EXL3, and a fresh i1 ladder**
*Event dates: 2026-12-03, 17:38–18:06 EST (Hugging Face createdAt timestamps)*

The in-window Hugging Face feed was dominated by tiers of previously reported models rather than new base weights. Highlights: **wrenwar/flint-v1.1-nvfp4-gguf** (22:41Z) brings an NVFP4 GGUF of RecursiveSI's 39.8B-A2.5B coding MoE; **needmorevramog/Inkling-2-Mini-exl3-4.0bpw** (22:48Z) adds a 4.0 bpw EXL3 quant of Inkling-2-Mini, joined by **Mananite**'s Caveling-Abliterated Q4/iQ4_XS tier (22:46Z) and **zapabobouj**'s Memory45 MemT episodic-memory adapter GGUF (22:58Z). **mradermacher/Vex-35B-A3B-CyberAgent-i1-GGUF** (22:58Z) and **Andikaasaputraa/viwan-26b-a5b-iq4-nl** (23:06Z) extend the imatrix ladder. Feed coverage is partial (~100-record createdAt cap), so earlier-window uploads may be missing.

**Why it matters:** NVFP4 and 4-bit EXL3 tiers of coding MoEs and small multimodal models are what actually make these models fit on 16–24 GB cards; the absence of new base weights means the news is about bit-width and hardware fit, not capability.

**Local inference:** 4.0 bpw EXL3 and NVFP4 GGUF tiers target 16–24 GB single-GPU cards; iQ4_XS/iQ4_NL tiers and the 4B decision-model GGUF run on CPU/Apple Silicon.

Source: Hugging Face models API (createdAt-sorted, in-window entries), 2026-12-03 — https://huggingface.co/api/models?filter=gguf&sort=createdAt&direction=-1&limit=100

## Inference software and benchmarks

**Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090 — 78.8 tok/s, with a filmed receipt**
*Event date: 2026-12-03 (Axel Labs research post; HN 15:30 EST; founder Q&A 16:15 EST)*

Axel Labs published a demo of its closed-source Axel Engine serving the full 748-billion-parameter DeepSeek-V4.1-Flash at its original release precision (510.3 GB of FP8+MXFP4 weights) on one machine with a single active 24 GB RTX 4090 and one AMD EPYC 9534 socket, using 468.1 GiB of resident host RAM. A filmed run generating 6,862 tokens took 91.61 s — 78.76 tok/s decode and 74.91 tok/s end-to-end including a 4.50 s first token; a separate set of 18 short prose and code requests averaged 42.81 tok/s aggregate decode with DSpark speculative decoding enabled. A second test over a 127,993-token log retrieved three exact values with a 196.90 s time-to-first-token. The post includes original-speed video, exact prompt, raw SVG, and SHA-256 checksums. HN reaction was sharply focused on cost: commenters estimated ~$26,000 just for 12×48 GB ECC-registered DDR5, putting the whole machine near $30–35k, with several arguing a 512 GB M5 Ultra Mac Studio would be a faster comparator.

**Why it matters:** It is a careful, receipt-backed demonstration that full-precision 700B-class inference no longer needs a rack of HBM cards — but it moves the bill from GPUs to host memory, and the engine is proprietary, so the result is not reproducible by the community.

**Local inference:** One 24 GB RTX 4090 plus one EPYC 9534 and ~468 GiB of host RAM; ~78.8 tok/s decode on a long run, ~42.8 tok/s on short prompts. Not a 16 GB-card fit.

Source: "Unmodified 748B DeepSeek-v4.1-Flash on one RTX 4090," Axel Labs, 2026-12-03 — https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090
Source: HN thread 50751970 (113 points, founder comments), 2026-12-03 — https://news.ycombinator.com/item?id=50751970

**Overnight engine merges: ROCm MXFP4, Blackwell indexer fixes, Cosmos3 perf, Vulkan pool1d**
*Event dates: 2026-12-03, 13:37–18:12 EST (GitHub commit timestamps)*

In-window default-branch merges: **vLLM** added routed-expert capture on monolithic MXFP4 experts (#70889) and fixed Mooncake KV-store save length counting scheduled spec-decode drafts (#68262), alongside a PP microbatch cap (#70906) and ROCm indexer despecialization (#71149). **TensorRT-LLM** fixed ThrowawayTopK races in the Blackwell DSA/CSA2 indexer with dynamic grid, zero-copy and FP4MQA L2-evict/PDL paths (#23149), refactored Kimi K3 weight loading (#20717), and migrated FLUX 3 to the VC attention config (#23326). **SGLang** landed Cosmos3 simulation-model perf work (#50961), DCP relayout pack-window splitting (#54812), AMD custom-all-reduce expandable-segment support (#49339), and Nemotron-labs diffusion AR/block-diffusion support (#48943). **llama.cpp** merged an RPC stale-alloc-size cache fix (#33611), a Vulkan subgroup shader for pool1d (#33221), and a Hexagon conv2d_dw split with f16/f32 mixed-type support (#32982); nightly b12972 published after the window close.

**Why it matters:** The ROCm and Vulkan/Hexagon changes widen memory-bound MoE and mobile-NPU inference; none is a headline speedup, but together they change what runs where on AMD, Intel-adjacent Vulkan, and Qualcomm Hexagon hardware.

**Local inference:** vLLM MXFP4 MoE (ROCm/MI-series) and TRT-LLM FP4MQA indexer paths are datacenter/Blackwell; llama.cpp Vulkan pool1d and Hexagon conv2d_dw target consumer GPUs and Snapdragon-class NPUs.

Source: GitHub commit APIs (vLLM, TensorRT-LLM, SGLang, llama.cpp), 2026-12-03 — https://github.com/vllm-project/vllm/commits/main · https://github.com/NVIDIA/TensorRT-LLM/commits/main · https://github.com/sgl-project/sglang/commits/main · https://github.com/ggml-org/llama.cpp/commits/master

## Coverage notes

- **4 verified report units** (1 hardware lead, 1 benchmark lead, 1 quant roundup, 1 engine-merge roundup); 0 new base-weight releases; 0 "just missed the window" footnotes added.
- **Ledger dedupe:** ~12 candidates suppressed as already reported — MedGemma 2, Qwen4 support (#51678/#33626), StreamAPD-4B/Flint first-party GGUFs (13:26 fire), the 08:50-fire overnight merge waves, majestic-prometheus, and Canva's Qwen3.5-4B self-host pipeline. ~6 suppressed as out-of-scope or out-of-window: FLUX 3.1 Image (API-only), Jensen/export-control/NSA-crypto policy items, MiniMax M4 (pre-window), and the IDC memory-price story (pre-window).
- r/LocalLLaMA lane dead (anonymous Atom 404 + 429); HN river and Techmeme carried no additional in-window local-AI stories; VideoCardz, Tom's Hardware, ServeTheHome and The Register had no other in-window hardware items. web_search backend returned no results on two of four queries. Hugging Face createdAt feed partial (~100-record cap); GitHub commit JSON capped near 40k chars, so per-repo counts are lower bounds.
