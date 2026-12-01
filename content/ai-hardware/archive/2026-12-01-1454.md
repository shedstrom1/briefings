# AI Hardware & Local Models Brief — Amazon Ergo Open Weights, Trainium3SR, ASUS 8-GPU Vera Server

**Window: 2026-12-01 09:14 EST → 2026-12-01 13:59 EST** (previous fire → this fire; new items only, deduped against the reported ledger).

- **Amazon released Ergo, a 1.1-trillion-parameter open-weights coding/agent MoE** at re:Invent — weights on Hugging Face, day-0 vLLM and SGLang recipes, 55B active per token.
- **Trainium3SR pairs a Trainium3 with a new SRAM decode chip**, pushing Ergo to 2,200 output tok/s in "Turbo" limited preview — a direct shot at Groq/Cerebras-style inference silicon.
- **ASUS unveiled the XA P8N-E2X**, a 4U dual-Vera server with up to eight RTX PRO 6000 Blackwell GPUs and ConnectX-9 networking, at GTC Washington.
- **Inference-stack commits stayed busy**: vLLM KV-offload layout + retention leases, llama.cpp RDNA flash-attention and Vulkan quant-table changes, SGLang Inkling-2 MTP kernel folding — all inside the window.

## AI hardware and silicon

**ASUS XA P8N-E2X: 4U Vera RTX PRO server with eight Blackwell workstation GPUs** — Event date: 2026-12-01 (10:46 ET). ASUS revealed the XA P8N-E2X at booth #527 at GTC Washington, built on NVIDIA's MGX reference design. It pairs two Vera CPUs (88 Olympus cores / 176 threads each, up to 2x agentic performance vs x86) with up to eight dual-slot RTX PRO 6000 Blackwell Server Edition GPUs at 600 W apiece, second-generation NVLink-C2C at 1.8 TB/s CPU-to-CPU, SOCAMM LPDDR5X, and eight 400 Gb/s ConnectX-9 ports (3,200 Gb/s aggregate) with PCIe 6.0 integrated into the NIC. ASUS says the Vera CPUs handle sandboxed code execution, tool use and orchestration so GPUs stay on training and high-throughput inference.

**Why it matters:** It is a concrete, orderable-class implementation of the Vera + RTX PRO agentic stack — marketing claims from the keynote turned into a 4U reference design, and the ConnectX-9/PCIe-6 choice signals where multi-node agent inference is heading.

**Local inference:** Data-center/4U class, not a desktop: eight RTX PRO 6000 cards means up to 768 GB of GPU memory (96 GB each) for self-hosted frontier open models; relevant to homelab readers only as a high-end ceiling, not a DGX Spark or 5060 Ti 16 GB fit.

Source: "ASUS Unveils NVIDIA Vera RTX PRO Server with New XA P8N-E2X for Agentic AI at NVIDIA GTC Washington, D.C. 2026", Business Wire / Yahoo Finance, 2026-12-01 10:46 ET — https://finance.yahoo.com/technology/ai/articles/asus-unveils-nvidia-vera-rtx-154600078.html?fr=sycsrp_catchall
Source: "ASUS Unveils NVIDIA Vera RTX PRO Server with New XA P8N-E2X at NVIDIA GTC 2026", TechPowerUp, 2026-12-01 — https://www.techpowerup.com/355382/asus-unveils-nvidia-vera-rtx-pro-server-with-new-xa-p8n-e2x-at-nvidia-gtc-2026

**Amazon Trainium3SR: SRAM decode chip targets 2,200 tok/s for Ergo** — Event date: 2026-12-01 (~12:45 ET keynote). Announced alongside Ergo at re:Invent, Trainium3SR pairs a Trainium3 (which reads the prompt) with a second, specialized chip that holds the entire model in on-chip SRAM during token generation, removing the memory round-trip that normally gates decode. Amazon says Ergo runs at over 400 output tokens/s on Trainium3 alone and up to 2,200 tok/s on the combined "Ergo Turbo" system — about 5.5x — with the SRAM approach explicitly compared to Groq and Cerebras. Trainium3SR is in limited preview with more capacity over the next few months; Amazon also plans to sell Trainium3 outside AWS in 2027.

**Why it matters:** It is the clearest signal yet that inference is splitting into prefill and decode silicon at the system level (Amazon even expects the industry focus to shift from individual chips to chip combinations over 6–9 months), and that a hyperscaler is now competing on tokens/s rather than alone on price.

**Local inference:** No local/consumer SKU — preview-only data-center system; not purchasable for a home rig, but its 2,200 tok/s figure is the new reference point that local engines will be measured against.

Source: "Introducing Amazon Ergo", Amazon Newsroom (Amazon Frontier Model Research), 2026-12-01 — https://www.aboutamazon.com/amazon-ergo
Source: "Amazon shifts AI strategy with new open-weights Ergo model and faster Trainium3SR system", GeekWire, 2026-12-01 09:45 PT — https://www.geekwire.com/2026/amazon-shifts-ai-strategy-with-new-open-weights-ergo-model-and-faster-trainium3sr-system/
Source: "Amazon Says Its Open-Weight Ergo AI Model Is the 'Most Capable' to Date", WIRED, 2026-12-01 12:35 ET — https://www.wired.com/story/amazon-says-its-open-weight-ergo-ai-model-is-the-most-capable-to-date/
Source: "Amazon to Deploy Faster AI Chip That Competes With Cerebras", Bloomberg, 2026-12-01 17:45 UTC (12:45 ET) — https://www.bloomberg.com/news/articles/2026-12-01/amazon-to-deploy-faster-ai-chip-that-competes-with-cerebras

## Model releases

**Amazon Ergo: 1.1T-parameter open-weights coding/agent MoE** — Event date: 2026-12-01 (~12:45 ET). Ergo is a mixture-of-experts transformer with 1.1T total parameters and 55B active per token, released under the free Amazon Ergo Open-Weights License (run, fine-tune, modify, redistribute, commercial use subject to an acceptable-use policy). Weights are live on Hugging Face, with vLLM and SGLang containers/recipes landing in-window (vLLM #71113 at 18:06Z, SGLang #54468 at 17:55Z). Amazon reports first-among-US-open-weights on all seven coding benchmarks it publishes and 14.3 minutes / $1.41 per AI-SWE task — 50% faster than Kimi K3.1 Pro at ~10% lower cost; on Bedrock it is $1/$3 per million in/out tokens.

**Why it matters:** A US-origin open-weight frontier model at this scale is new competition for the Chinese labs that have dominated the category, and the co-design with Trainium3SR makes it a hardware story as much as a model story. Treat the benchmark numbers as vendor-reported until third-party reproductions land.

**Local inference:** Far outside local range — 1.1T params implies ~2.2 TB at BF16 and roughly 600 GB even at 4-bit; it does not fit an RTX 5060 Ti 16 GB or a single DGX Spark 128 GB. Self-hosting means a multi-node Trainium3/GPU cluster; the day-0 value for local users is the vLLM/SGLang recipes as a recipe template.

Source: "Introducing Amazon Ergo", Amazon Newsroom, 2026-12-01 — https://www.aboutamazon.com/amazon-ergo
Source: "Amazon shifts AI strategy with new open-weights Ergo model and faster Trainium3SR system", GeekWire, 2026-12-01 09:45 PT — https://www.geekwire.com/2026/amazon-shifts-ai-strategy-with-new-open-weights-ergo-model-and-faster-trainium3sr-system/
Source: vLLM PR #71113 "[Recipe] Add Ergo", 2026-12-01 18:06Z — https://github.com/vllm-project/vllm/commit/42e38d2e
Source: SGLang PR #54468 "cookbook: Add Amazon Ergo deployment cookbook and CLI recipes", 2026-12-01 17:55Z — https://github.com/sgl-project/sglang/commit/4a1526a4

## Inference software and benchmarks

**In-window merge wave: KV offload, RDNA attention, Vulkan quant tables, Inkling-2 MTP** — Event dates: 2026-12-01 14:14Z–18:59Z. vLLM added LHBNC KV-cache layout support in OffloadingConnector (#69883, 18:27Z) and best-effort CPU KV hint-retention leases (#70151, 18:26Z), plus an AITER Triton MXFP8 linear kernel for CDNA4 (#64089, 17:26Z). llama.cpp merged the MMA flash-attention kernel for maskless attention on RDNA (#32930, 14:47Z), moved IQ1/IQ2/IQ3 grid tables into a Vulkan storage buffer (#32915, 14:42Z), and fixed silent expert-weight corruption when converting GPT-OSS (#32546, 14:35Z). SGLang folded the Inkling-2 MTP Markov-bias GEMV into the draft-step kernel on SM12x (#53303, 17:35Z) and added Step-5 DSA indexer/sparse-attention kernels (#54038, 15:04Z); Ollama sped up batched Inkling target verification on Metal (#20016, 15:49Z).

**Why it matters:** These are the unglamorous changes that decide which model fits where — CPU-KV retention and LRU-style offload help long-context serving on memory-constrained hosts, the RDNA flash-attention path improves AMD consumer-card decode, and the GPT-OSS converter fix prevents silent quality loss.

**Local inference:** Directly relevant to self-hosters: RDNA attention and Vulkan quant-table changes target AMD dGPU/Vulkan laptops, Inkling-2 MTP work targets SM12x (RTX 50-class/DGX Spark), and the Ollama change is Apple Silicon Metal. No versioned GA release landed in this window — these are individual commits.

Source: vLLM #69883, 2026-12-01 18:27Z — https://github.com/vllm-project/vllm/commit/6b013f57
Source: vLLM #70151, 2026-12-01 18:26Z — https://github.com/vllm-project/vllm/commit/94aad775
Source: llama.cpp #32930, 2026-12-01 14:47Z — https://github.com/ggml-org/llama.cpp/commit/30b90018
Source: llama.cpp #32546, 2026-12-01 14:35Z — https://github.com/ggml-org/llama.cpp/commit/ae2b404f
Source: SGLang #53303, 2026-12-01 17:35Z — https://github.com/sgl-project/sglang/commit/5a6176f6
Source: Ollama #20016, 2026-12-01 15:49Z — https://github.com/ollama/ollama/commit/97e8bebf

## Community spins and quantizations

No new quantized-community spin met the bar inside this short window. The Hugging Face `createdAt` feed was capped at ~40 records and all returned records were newer than the 13:59 ET close, so the quant lane is **partial** this run; nothing is reported rather than padded. The one community item that did verify is an inference-ops tool, below.

**Also noted:** "LLM Systems Manager" (Show HN, 2026-12-01 10:14 ET) — an AGPL-3.0 Python dashboard/routing gateway for llama.cpp, vLLM, LM Studio and stable-diffusion.cpp across NVIDIA, AMD and Apple Silicon, with benchmarking and energy tracking — https://news.ycombinator.com/item?id=50716027

## Just missed the window

NVIDIA's GTC Washington local-AI stack update — OpenShell coming to Perplexity Portable Computer and ServiceNow Arc, DGX Spark clusters scaling to eight systems via Sync Cluster Assistant, and experimental Ubuntu/Omarchy support on RTX Spark laptops — was posted at 2:00 am PT (05:00 ET), before this window opened, and is footnoted once here rather than re-listed — https://blogs.nvidia.com/blog/local-ai-openshell-rtx-spark-gtc-dc/

## Coverage notes

**4 verified report units** (2 hardware, 1 open-weight model, 1 inference-software roundup) plus 1 also-noted community tool and 1 once-only "just missed" footnote. Window 09:14→13:59 ET; every cited page fetched and checked against the window. **Ledger dedupe: ≥14 candidates suppressed as already reported** — chiefly NVIDIA Nemotron-4 family, Kyber space-computing and BIM NanoNode from the 09:14 fire, plus older GTC items (RTX Spark desktops, ProArt GR1X pricing, DGX-Spark-8 cluster) and the Poros 72B-fine-tune story (already reported Nov 24). r/LocalLLaMA was unavailable (HTTP 404 + 429); HN river yielded only the one substantive local-AI item; Hugging Face `createdAt` was capped ~40 records and entirely post-window, so community-quant coverage is partial; Reddit and two outlet searches failed (no results). No padding with pre-window GTC keynote material.
