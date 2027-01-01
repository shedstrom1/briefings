# AI News Briefing — January 1, 2027 (12:00 ET fire)

Window: 2027-01-01 07:00 EST → 2027-01-01 12:00 EST (previous fire → now, 5 hours).

## TL;DR
- **44 AI laws took effect across 13 states on January 1** — Colorado's replacement ADMT law and Chatbot Safety Act, plus Illinois's frontier-developer disclosure regime, joined New York's RAISE Act reported at the 07:00 fire.
- **llama.cpp shipped four builds in-window** (b13882–b13885, published 09:06–09:56 ET), with CUDA MoE and Flash Attention fixes; SGLang merged 12 PRs and vLLM 2 PRs in the same window.
- **Two new local/open-weight releases landed on Hugging Face** in the window: a 12.8M-parameter prompt-injection detector (11:58 ET) and ONNX-quantized TinyASR packs down to ~48–49 MB int4 (11:54 ET).

## Models and local inference

**llama.cpp b13882–b13885 — four builds in-window**
Event date: 2027-01-01 (published 14:06–14:56 UTC / 09:06–09:56 EST). No b13881 release existed; the four prerelease tags were published in sequence. In-window merged PRs included CUDA MoE kernels for Q4_K/Q5_K experts, Q8_1 tile scales in FP32, Vulkan split-k matmul on Intel Xe2, and a WebGPU Flash Attention f16-overflow fix. This is the routine local-inference cadence, not a feature release.
*Why it matters:* MoE kernel and Flash Attention fixes affect decode speed and stability on consumer GPUs, including Blackwell-class hardware.
*Local inference:* Directly relevant — llama.cpp is the primary CPU/consumer-GPU engine; these builds are the ones local users pull.
Source: GitHub releases, published_at 2027-01-01T14:06:00Z–14:56:25Z — https://github.com/ggml-org/llama.cpp/releases

**SGLang 12 merges + vLLM 2 merges — inference engine wave**
Event date: 2027-01-01 (merged 12:00–17:00 UTC / 07:00–12:00 EST). SGLang merges included MAGI-2 diffusion refiner attention on B300, NVLink EP2/4/8 MoE workspace reuse, Step3-VL/Kimi-K2.5 prefix fixes, and gpt-oss FA4 attention on SM120. vLLM merged GC refreeze for clean shutdown and a ROCm int4 W4A16 fused-MoE fast path. Ollama had no new release in-window (latest v0.40.26 was Dec 24).
*Why it matters:* Diffusion and MoE serving performance is where most of the in-window work landed; no model release, only engine improvements.
Source: GitHub merged-PR search, 2027-01-01T12:00:00Z–17:00:00Z — https://github.com/search?q=repo%3Asgl-project%2Fsglang+is%3Apr+is%3Amerged+merged%3A2027-01-01T12%3A00%3A00Z..2027-01-01T17%3A00%3A00Z&type=pullrequests and https://github.com/search?q=repo%3Avllm-project%2Fvllm+is%3Apr+is%3Amerged+merged%3A2027-01-01T12%3A00%3A00Z..2027-01-01T17%3A00%3A00Z&type=pullrequests

**litetune/tinyasr-onnx — ONNX TinyASR packs, int4 down to ~48–49 MB**
Event date: 2027-01-01 (createdAt 16:54:51 UTC / 11:54 EST). Converts Telegram's TinyASR (Apache-2.0) into ONNX Runtime packs for CPU and WebGPU, in fp32/fp16/int8/int4. The en-ru-uk int4 CPU pack is 49 MB and the Korean int4 pack 48 MB; clips up to 30 seconds at 16 kHz, no WER clearly higher than the original in the author's tests.
*Why it matters:* Speech transcription that runs entirely on-device at phone-sized weights, useful for offline voice tools.
*Local inference:* CPU and WebGPU variants — no server needed.
Source: Hugging Face API createdAt 2027-01-01T16:54:51.000Z — https://huggingface.co/litetune/tinyasr-onnx

## Agent tools

**shivavinodkumar/injection-detector — beta prompt-injection classifier**
Event date: 2027-01-01 (createdAt 16:58:22 UTC / 11:58 EST). A 12.8M-parameter BERT-based model (Apache 2.0) that flags hidden commands in emails, web pages and documents. On a held-out Agent Injection Twins test (3,000 pairs): 89.5% catch rate on English attacks with 0.4% false flags, but only 56.4% on other languages and 30.5% on BIPIA-style ordinary-looking requests. A ~9 MB browser build runs locally.
*Why it matters:* A small, local first-line filter for agent inputs — explicitly a beta, not a sole protection.
Source: Hugging Face API createdAt 2027-01-01T16:58:22.000Z — https://huggingface.co/shivavinodkumar/injection-detector

## AI security and governance

**Colorado ADMT + Chatbot Safety Act take effect January 1**
Event date: 2027-01-01 (effective date). SB 26-189 repeals and reenacts Colorado's automated decision-making technology law: developers/deployers of ADMT used in consequential decisions must provide technical documentation and adverse-decision notice/correction rights, with final AG rules filed Dec 9, 2026. HB 26-1263 (Chatbot Safety Act, signed July 1, 2026) requires conversational-AI operators to disclose AI identity, estimate user age, protect teen users, and run suicide/self-harm response protocols.
*Why it matters:* Colorado is the first state to replace its 2024 ADMT regime with enforceable rules on both decision systems and chatbots.
Source: Colorado Attorney General — https://coag.gov/ai/ (law effective January 1, 2027; final rules filed Dec 9, 2026)

**Illinois Artificial Intelligence Safety Measures Act takes effect January 1**
Event date: 2027-01-01 (effective date). Beginning January 1, large frontier developers operating in Illinois must have a current disclosure statement on file with IEMA-OHS (430 ILCS 185/18), renewed annually or on ownership transfer or material change. Registered entities receive reporting instructions; the agency is building intake mechanisms.
*Why it matters:* A second frontier-developer regime alongside New York's RAISE Act, focused on disclosure rather than incident reporting in this first phase.
Source: IEMA-OHS — https://iemaohs.illinois.gov/hs/ai-safety-measures-act.html (law goes into effect January 1, 2027)

## Also noted
- The 44-law wave was catalogued as 44 laws across 13 states (California 24, New York 4, Colorado 3), with Illinois SB 315 and New York RAISE both imposing 72-hour critical-safety-incident reporting for >10^26-FLOP frontier models. (AIFOD, Dec 31, 2026; AI Laws by State, accessed Jan 1, 2027 — https://af.net/realtime/44-ai-laws-take-effect-across-13-us-states-on-january-1/)

## Just missed the window
- **Nvidia to buy AI21 Labs for $3B** — Reuters reported Dec 30, 2025; HN surfaced it 07:23 ET today, after the original disclosure. Not counted.

## Coverage notes
- Verified items: 6 (4 lead/also-noted units + 2 HF releases; counting unit = one entry per event).
- Ledger dedupe: candidates suppressed as already reported = 0 new suppressions this fire; the Nvidia AI21 story was already footnoted in prior coverage patterns and is listed once here as missed. No ledger entries were re-listed.
- Dead ends: Amazon Ergo (Dec 1), SkyCUA (end of December), Meta Stem Fission (Dec 26), Videoo rollout (Dec 31) — all pre-window originals. Hugging Face's newest-50 list was dominated by obscure community repos created 16:48–17:03 UTC; only two were substantive enough to verify and cite.
- Indexes used: GitHub releases/merged-PR search, Hugging Face API (createdAt), HN Algolia, multi-angle web search (5+ outlets).
