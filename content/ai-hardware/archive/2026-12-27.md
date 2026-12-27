# AI Hardware & Local Models Brief — 2026-12-27 07:45 ET

Window: 2026-12-26 17:45 EST → 2026-12-27 07:45 EST (previous fire → this fire; new items only).

**TL;DR**
- SK hynix moved 8-High 32GB HBM4E into early mass production, with >16Gbps/pin and >20% better power efficiency; customer qualification is the immediate milestone, not a volume shipment date.
- inclusionAI's Uni-Merge-Qwen4-35B-A3B-General-10in1 combines 10 Apache-2.0 specialists into one BF16 checkpoint and ships official GGUFs; Q4_K_M is 41.10GiB plus vision.
- buncha.ai v0.2.1 is a substantial self-hosted inference-router release for pooling llama.cpp/oMLX/Strata/Basalt/vLLM engines.
- Also: Open-IOV's GeForce in-kernel proposal was rejected (update on the previously reported project), and two new Qwen4 quant packages target 16–24GB local setups.

## AI hardware and silicon

**SK hynix starts early mass production of 8-High 32GB HBM4E**
Event date: 2026-12-27 (Seoul); Reuters syndication originally published 2026-12-26 at 7:12 PM.
SK hynix says it completed HBM4E development and started mass production of the 8-High 32GB stack: eight 32Gb dies, >16Gbps per pin and >20% better power efficiency than HBM4, using 1c DRAM, a 12nm base die and Advanced MR-MUF. The immediate purpose is production-grade units for customer qualification; SK hynix did not give a large-volume shipment date.
Why it matters: earlier HBM4E availability can accelerate AI accelerator/Rubin Ultra qualification and intensify Samsung competition; Omdia's quoted view is that actual volume depends on the later Rubin Ultra platform.
Local inference: HBM4E is AI-accelerator/data-center memory, not a consumer-GPU upgrade; no direct RTX 5060 Ti or DGX Spark fit is stated.
Source: SK hynix Newsroom, “SK hynix Completes Development and Begins Mass Production of ‘HBM4E’,” December 27, 2026 — https://news.skhynix.com/en/mass-production-hbm4e/
Source: Reuters via News Observer, “SK Hynix starts HBM4E chip production as Samsung rivalry intensifies,” originally published December 26, 2026 at 7:12 PM — https://www.newsobserver.com/news/business/article318741966.html

**Update on previously reported Open-IOV-RS: GeForce in-kernel GPU sharing rejected**
Event date: 2026-12-26 (Tom's Hardware; feed 12:15 UTC), with second coverage on 2026-12-27.
This is an update on the previously reported Open-IOV-RS project (December 9 VM-scope disclosure), not a new project launch. Nova maintainer Alexandre Courbot rejected Open-IOV's in-kernel proposal for GeForce VMs, saying the feature belongs in user space; Open-IOV's vsp.ko approach virtualizes the GPU System Processor to share a GeForce card without a paid vGPU license. Igor's Lab notes this is not an official Nvidia ban and the standalone project remains experimental.
Why it matters: kernel inclusion would have affected homelab GPU sharing for local inference, but the rejection leaves compatibility and production readiness unresolved.
Local inference: targets GeForce cards in VMs/homelabs; no official support, performance numbers, or DGX Spark/5060 Ti integration is claimed.
Source: Tom's Hardware, “Nvidia engineer rejects free GeForce GPU-sharing driver for the Linux kernel…,” published December 26, 2026 (feed 12:15 UTC) — https://www.tomshardware.com/pc-components/gpu-drivers/nvidia-engineer-rejects-free-geforce-gpu-sharing-driver-for-the-linux-kernel-calls-its-developers-email-nonsensical-llm-word-salad-open-iov-dev-alleges-conflict-of-interest-is-told-to-stop-harassing-this-project
Source: Igor's Lab, “Open-IOV: Nvidia rejects proposal for free GeForce virtualization in the Linux kernel,” December 27, 2026 06:00 — https://www.igorslab.de/en/open-iov-nvidia-rejects-proposal-for-free-geforce-virtualization-in-linux-kernel/

## Model releases

No new base-weight model family was verified in the window. The new checkpoints below are community merges/quants of already-reported model families.

## Community spins and quantizations

**Uni-Merge-Qwen4-35B-A3B-General-10in1 merges 10 Apache-2.0 specialists**
Event date: HF createdAt 2026-12-27T01:32:28Z (2026-12-26 20:32:28 EST).
inclusionAI merged three full BF16 checkpoints and seven LoRA/surgical adapters into a sparse-MoE BF16 model using CalibFlow, with no retraining or inference overhead. The card reports SecEval 60.6→78.0, C-Eval 59.8→76.1, HumanEval+ 87.8→90.9 and LiveCodeBench 48.0→50.9; the 19-benchmark average rises 75.13→77.64. BF16 is 105.9GiB; official Q8_0 is 55.33GiB and Q4_K_M is 41.10GiB plus a 0.86GiB vision file.
Why it matters: this is a training-free way to combine reasoning, coding, agent, security and vision specialists; the card's held-out Q4_K_M perplexity delta versus BF16 is +0.35%.
Local inference: Q4_K_M with per-layer embedding CPU offload targets a single 24GB GPU or Apple Silicon Mac; BF16 needs roughly 106GB (two 48GB GPUs or a 128GB DGX Spark-class system).
Source: Hugging Face model card, 2026-12-27 — https://huggingface.co/inclusionAI/Uni-Merge-Qwen4-35B-A3B-General-10in1
Source: Hugging Face API, createdAt 2026-12-27T01:32:28Z — https://huggingface.co/api/models/inclusionAI/Uni-Merge-Qwen4-35B-A3B-General-10in1

**Agent-Venus-35BA3B gets a Q4_K_XL GGUF**
Event date: HF createdAt 2026-12-27T12:33:13Z (07:33:13 EST).
NetProjects converted Ant Group's Agent-Venus-35BA3B to Q4_K_XL GGUF, including the MTP layer and n-gram table. The card reports a 38.8GB file, 26GB peak memory in its 16K-context test, 48GB Mac fit, KLD 0.063 and 90.6% same-top-token agreement; add the 0.9GB BF16 vision file for images.
Why it matters: it brings the agent/computer-use model to llama.cpp without changing the base weights; the base model's own card reports OSWorld-Verified 83.1 versus Qwen4's 61.2.
Local inference: the quantizer's test fits a 48GB Mac; with lazy mode/SSD offload it needs less memory than the file size, but a Qwen4-capable llama.cpp build is required.
Source: NetProjects GGUF card, made 2026-12-27 — https://huggingface.co/netprojects/Agent-Venus-35BA3B-GGUF
Source: Hugging Face API, createdAt 2026-12-27T12:33:13Z — https://huggingface.co/api/models/netprojects/Agent-Venus-35BA3B-GGUF
Source: inclusionAI base card, 2026-12-24 (base background) — https://huggingface.co/inclusionAI/Agent-Venus-35BA3B

**Also noted: Qwen4-35B-A3B-Uncensored-FITQ2-2.75bpw**
Event date: HF createdAt 2026-12-27T12:19:37Z (07:19:37 EST).
This FITQ 2.0 trellis checkpoint targets 16GB VRAM plus 48–64GB host RAM: 12.77GiB of GPU weights, a 38.15GiB exact host Engram table and 50.94GiB total on disk. The card reports mean KL 0.05324 and 93.25%/99.62% top-1/top-5 agreement over 94,347 scored tokens.
Why it matters: it is a low-bitrate option for 16GB-class cards, but native CUDAXceed v1.1 inference support is still planned; the converter/verifier is available now, so this is not a stock-llama.cpp drop-in.
Local inference: 16GB VRAM + 48–64GB host RAM with exact Engram; custom FITQ/CUDAXceed runtime required.
Source: Hugging Face model card — https://huggingface.co/karwin7664/Qwen4-35B-A3B-Uncensored-FITQ2-2.75bpw
Source: Hugging Face API, createdAt 2026-12-27T12:19:37Z — https://huggingface.co/api/models/karwin7664/Qwen4-35B-A3B-Uncensored-FITQ2-2.75bpw

## Inference software and benchmarks

**buncha.ai v0.2.1: self-hosted inference router release**
Event date: tag v0.2.1 at 2026-12-27T10:17:37Z (05:17:37 EST); Show HN at 2026-12-26T23:33:23Z.
The tag ships routing/admission changes, virtual models and metadata, admin/UI/account updates, and tunnel/SSE fixes. The release notes list 5,935 passing tests, one xfail and three failed stale guards that the author says are not regressions; the project is AGPL-3.0-only.
Why it matters: buncha.ai puts one OpenAI/Anthropic-compatible endpoint in front of llama.cpp, oMLX, Strata, Basalt and vLLM, with warm-model preference, priorities and multi-user hardware sharing for homelabs.
Local inference: runs on a self-hosted box (Docker or Python 3.14) and fronts existing engines; no additional VRAM requirement.
Source: GitHub tag v0.2.1, tagged 2026-12-27T10:17:37Z — https://github.com/boristsr/buncha.ai/releases/tag/v0.2.1
Source: Hacker News Show HN, created 2026-12-26T23:33:23Z — https://news.ycombinator.com/item?id=51068182

## Coverage notes

- 6 verified report units: 2 hardware/driver items, 1 inference-software release and 3 community model/quant items; 0 new base-weight releases.
- Ledger dedupe: 9 candidate groups suppressed as already reported, pre-window or re-coverage, including 2 repeat “Just missed” footnotes (Moore Threads Lushan and ADATA CES 2027). Routine HF upload churn was not itemized.
- Discovery covered Techmeme, TechPowerUp, Tom's Hardware, ServeTheHome, The Register, VideoCardz, Hugging Face, GitHub and HN; 25+ candidates were reviewed across those sources.
- Reddit r/LocalLLaMA anonymous feed returned HTTP 404 (doctor and fallback). VideoCardz /feed was blocked, though the homepage was readable. Direct Reuters and several memory-wire mirrors were blocked; Reuters syndication via News Observer was used instead. FitCheck was not included because its itch.io page lacks an in-window publication timestamp and cron browser metadata inspection is blocked.
