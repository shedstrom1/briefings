# AI News Briefing — Dec 7: Bitcoin Near 3-Year Low on AI Encryption Fears; Vitalik Maps the AI-Math Wave

Window: Sunday Dec 6, 17:00 EST → Monday Dec 7, 07:00 EST (the 07:00 fire sweeps back to the previous day's 17:00 fire). New items only; events already covered by prior editions are not re-listed.

**TL;DR**

- Bitcoin fell to its lowest level in nearly three years — a $40,952 weekend low, down 46% in 2026 — as the AI-encryption-threat saga hit the markets; Standard Chartered halved its 2027 forecast and Binance launched a $10M defense program.
- Vitalik Buterin published a detailed analysis of the AI-math wave (sub-n-log-n multiplication), arguing P≠NP and that most cryptography gets parameter-bumped rather than fully broken.
- OpenClaw shipped v2026.12.4: safer shared-chat restart recovery, model permissions beyond chat, repo-backed tasks on paired devices, and a bundled Codex app-server 0.174.0.
- Local-inference engines stayed busy with no new models: llama.cpp shipped 8 builds (Vulkan IQ4_NL integer-dot MMQ, Flash-Attention split-K/MLA), vLLM merged ~40 changes and SGLang ~35; Ollama was quiet.
- A community benchmark put Qwen4 within reach of Sol 6.2 on a 64 GB Mac (8 of 9 tasks passed, but 4.3× slower), and a Strix Halo whitepaper repaired a 50%-pruned 35B MoE to beat its unpruned parent.

## Models and local inference

**Community benchmark: Qwen4 closes in on Sol 6.2 for daily knowledge work on a 64 GB Mac**
Event date: Dec 6 (blog); HN surfaced it Dec 6, 18:45 EST.
Thuvarakan Tharmarajasingam ran Qwen4 (56.8B MoE, NVFP4, Ollama 0.40.21 MLX runner, 131k context) against cloud Sol 6.2 on nine day-to-day tasks — a 274-page PDF audit, a million-row CSV forensic pass, an Excel model, a PowerPoint deck, and five software-engineering tasks — on an Apple M5 Pro / 64 GB Mac. Qwen4's saved files passed all automated checks on eight of nine tasks and only six finished before timeout, but the full suite took 4.3× longer than Sol 6.2 (91 minutes vs 21), at 69.6 tok/s decode and 30.3 GB peak memory.
Why it matters: this is the first independent side-by-side putting a local open-weight MoE against a cloud frontier model on real knowledge work rather than leaderboards — the gap is speed and polish, not raw capability.
Local inference: confirms a Qwen4-class 35B/3B-active MoE is genuinely usable for agent knowledge work on a 64 GB consumer machine; the 4.3× slowdown and timeout failures are the practical barrier, not accuracy.
Source: "Local LLMs for Day-to-Day Work #1: Qwen4 vs Sol 6.2," thuva4.com, published Dec 6 2026; HN id 50789144 (Dec 6 18:45 EST). https://thuva4.com/blog/local-llms-for-day-to-day-work-1-qwen4-vs-sol6-2/

**Strix Halo whitepaper repairs a 50%-pruned 35B MoE to beat its unpruned parent**
Event date: Dec 6, 23:50 EST (commit); HN Dec 7, 00:27 EST.
J. Thomas published "Closing the College of Experts Loop," a post-pruned repair-and-enhance training (ppret) recipe that takes a 50%-pruned Qwen3.6-35B-A3B MoE down to a 13.38 GB Python specialist and repairs think-on loop-collapse plus upgrades it on a single consumer AMD Ryzen AI Max Strix Halo APU (Radeon 8060S) in ~4.7 hours under a zero-size-growth constraint. Against the unpruned 22.7 GB parent it wins DS-1000 (34.7 vs 29.3 pass@1, at 2.7× fewer tokens), HumanEval (161 vs 160 of 164) and LiveCodeBench v6 (52.0 vs 29.7 of 75), losing only BigCodeBench (242 vs 273 of 354).
Why it matters: expert-pruning plus cheap repair can make a consumer-hardware MoE specialist out-perform its larger unpruned parent on most coding tasks — a concrete path to local domain specialists instead of monolithic models.
Local inference: runs entirely on one Strix Halo APU (~4.7h training); the 13.38 GB fused GGUF is a drop-in replacement for a 22.7 GB model.
Source: "WHITEPAPER_PPRET_December_2026.md," github.com/JThomas-CoE/College-of-Experts-AI, committed Dec 6 23:50 EST; HN id 50791460 (Dec 7 00:27 EST). https://github.com/JThomas-CoE/College-of-Experts-AI/blob/main/WHITEPAPER_PPRET_December_2026.md

**llama.cpp shipped eight builds (b13036–b13044)**
Event date: Dec 6, 17:33 – Dec 7, 05:40 EST.
Eight tagged builds landed in-window. Notable merges: Vulkan IQ4_NL scalar MMQ integer-dot matmul (#31764), Vulkan flash-attention split-K plus MLA optimizations (#33267), Metal and CUDA F8_E4M3 support for the lightning indexer (#33911 / #33913), a Metal direct mul_mm tensor path for F16/BF16 src0 (#33917), MOE-cache host-expert pinning (#33612), a vocab int32 overflow fix (#33802), and untied lm_head support for command-r / cohere2 (#33896).
Why it matters: steady consumer-GPU kernel work keeps llama.cpp the default local-inference path improving across Vulkan, Metal, CUDA and SYCL backends.
Local inference: the Vulkan IQ4_NL integer-dot MMQ and Metal/CUDA F8_E4M3 lightning-indexer support directly benefit AMD, Intel and Apple local runs.
Source: github.com/ggml-org/llama.cpp releases b13036–b13044, Dec 6 17:33 – Dec 7 05:40 EST. https://github.com/ggml-org/llama.cpp/releases

**vLLM merged ~40 changes; SGLang ~35; Ollama quiet**
Event date: Dec 6, 22:00 – Dec 7, 12:00 UTC.
vLLM's wave is a Rust-frontend registry refactor (MultimodalRegistry #72174, RendererRegistry #72202, ModelRegistry #72173) plus Nemotron Shortcut MXFP8 scale preservation (#71541), FlashAttention-DCP attention sinks (#67206), Mooncake canonical_kv (#71196), a ROCm FlyDSL top-K DSA indexer (#69700), and DCP groups spanning KV heads (#72222). SGLang added Nemotron Decision 8B (#51364), NPU W8A8/W4A8 GMM1+SwiGLU fusion (#53727), hardened marlin FP8/MXFP8 MoE repacking (#55578), K-only short prefill with PCP (#49161), and a prefill-decode disaggregation simulator (#48858). Ollama logged no commits or releases in-window.
Why it matters: both engines keep hardening the Rust/registry frontend and the MoE/quant kernels that production local and cloud serving depend on.
Local inference: vLLM DCP KV-head grouping and SGLang marlin FP8/MXFP8 repacking improve multi-GPU and quantized-MoE serving.
Source: github.com/vllm-project/vllm and github.com/sgl-project/sglang commit logs, Dec 6 22:00 – Dec 7 12:00 UTC. https://github.com/vllm-project/vllm/commits/main

## Agent tools

**OpenClaw v2026.12.4: safer restart recovery, model permissions beyond chat, repo-backed tasks**
Event date: Dec 6, 19:27 EST.
OpenClaw shipped v2026.12.4 with safer restart recovery in shared chats (interrupted work no longer resumes with the session owner's access, #212137), model permissions applied beyond chat to talk, transcription and media generation (#212347), restarts preserving already-accepted work (#211352), agents starting repository-backed tasks on paired devices and cloud workers (#211928), gateway certificate renewal that keeps clients connected (#212012), more reliable Claude/Codex ACP sessions, separate Ollama servers for chat and vision, and a bundled Codex app-server 0.174.0 (#212150).
Why it matters: a maturing agent gateway hardening exactly the multi-user restart, permission and device-pairing surfaces that break long-running agents.
Local inference: separate Ollama chat/vision servers let a local-vision and a local-text model run as distinct pinned endpoints.
Source: "OpenClaw v2026.12.4," github.com/openclaw/openclaw, published Dec 6 19:27 EST. https://github.com/openclaw/openclaw/releases/tag/v2026.12.4

**Codex shipped six alphas (rust-v0.176.0-alpha.28–.33)**
Event date: Dec 6, 19:00 – Dec 7, 05:51 EST.
Six Codex alpha tags landed in-window (.28 through .33); as with prior fires the release records carry no feature or security notes.
Why it matters: fast-moving Codex Rust-frontend churn, but nothing disclosed to assess.
Source: github.com/openai/codex releases rust-v0.176.0-alpha.28–.33, Dec 6 19:00 – Dec 7 05:51 EST. https://github.com/openai/codex/releases

## AI security and governance

**Vitalik Buterin maps the AI-math wave — and predicts cryptography gets parameter-bumped, not broken**
Event date: Dec 7 (essay); HN front page Dec 7, 02:08 EST.
Vitalik Buterin published a detailed technical essay walking through how AI-discovered sub-n-log-n integer multiplication works — parallel k-dimensional Walsh transforms over a prime-width FFT, Rader's algorithm, Bluestein's method — alongside the O(n^9/4) matrix-multiplication result, the disproved exponential-time hypothesis, and a quantum quasi-polynomial lattice attack. His predictions: P≠NP; few deployed cryptographies get fully broken, most get "bumped up parameters"; lattice-based signatures lose concrete efficiency to hash-based ones; and greater algorithmic complexity introduces exponentially bigger constant factors until the gains self-defeat in practice.
Why it matters: this is the most substantive technical reckoning yet with the AI-crypto-threat saga, from a credible outsider, and it reframes the fear from "AI cracks encryption" to "AI forces an expensive parameter migration" — exactly the post-quantum-migration argument regulators and firms are now acting on.
Source: "What AI math is like: a look into the sub-n-log-n multiplication algorithm," vitalik.eth.limo, Dec 7 2026; HN id 50792109 (Dec 7 02:08 EST, front page). https://vitalik.eth.limo/general/2026/12/07/what_ai_math_is_like_a_look_into_the_sub-n-log-n_multiplication_algorithm.html

**Bitcoin near a three-year low as the AI-encryption threat hits the markets**
Event date: Dec 6–7 (reported Dec 6, 23:54 EST / Dec 7 Singapore).
Reuters (via The Business Times) reports Bitcoin trading near its lowest level in nearly three years on Monday, having slumped over the weekend to $40,952.89 — its lowest since January 2024 — and down 46% in 2026 after crypto began tanking Thursday on encryption warnings. Standard Chartered halved its 2027-end Bitcoin forecast to $100,000 from $200,000; Binance launched a $10 million program to help the industry prepare for AI/quantum encryption threats; cybersecurity stocks (Zscaler, CrowdStrike, China's Quantum CTEK / Hillstone / Koal) gained. Anthropic and OpenAI said over the weekend they are accelerating safeguards on their models to prevent crypto attacks.
Why it matters: the AI-encryption-threat narrative — previously a policy and research story — is now repricing assets, with a 46% year-to-date Bitcoin drawdown and forecast cuts turning the saga into a market-and-governance event. (The underlying NSA-restrictions and joint-statement disclosures were reported in earlier editions; this is the new market-reaction milestone.)
Source: "Bitcoin hovers near lowest in almost three years, hurt by AI threat to encryption," The Business Times (Reuters), published Dec 7 12:54 SGT (Dec 6 23:54 EST); Reuters original dated Dec 7 2026; HN id 50790346 (Dec 6 21:37 EST). https://www.businesstimes.com.sg/companies-markets/banking-finance/bitcoin-hovers-near-lowest-almost-three-years-hurt-ai-threat-encryption

## Just missed the window

**PreTrainBench — can agents pre-train language models? (released Dec 4)**
MATS Research, the Tübingen AI Center and ELLIS released PreTrainBench, giving an agent 16 H100 GPUs, 24 hours and the open internet to pre-train the best base language model from scratch — it chooses the data, tokenizer, architecture and recipe, runs its own experiments, and is scored on 22 few-shot benchmarks. Per explainx.ai, Gemini 4 Neon leads at a 35.6 average versus GPT-6.2 Astra at 34.7. The release predates this window (Dec 4); it surfaced on HN in-window (id 50789928, Dec 6 20:34 EST). Footnoted once.
Source: https://www.matsprogram.org/research/pretrainbench (released Dec 4 2026).

**MiniMax Sparse Attention 2 + MFlashKV (arXiv Dec 4 / repo Dec 5–6)**
MiniMax's MSA2 paper (arXiv 2612.07395, submitted Dec 4 12:44 UTC) reports a shared-KV MQA main branch plus a low-precision index branch that cuts the per-token, per-layer KV cache 4× versus MiniMax-M3 and reaches 4.48× / 8.00× the sparse-attention TFLOP/s of the prior generation (FP8 prefill / decode), deployed in every attention layer of MiniMax-M4 with MagiSparse context-parallel training. Its companion MFlashKV repo lets CUDA warps (RoCEv2 / DOCA GPUNetIO) and Ascend 950 AIV (UDMA) read and write 4 KiB NVMe-SSD blocks directly — KV offload to SSD. Both predate the window; HF Daily Papers and HN (id 50792978) surfaced them in-window. Footnoted once.
Source: https://arxiv.org/abs/2612.07395 (Dec 4 2026); https://github.com/MiniMax-AI/MFlashKV (created Dec 5, pushed Dec 6 15:36 UTC).

## Coverage notes

- Window: 2026-12-06 17:00 EST → 2026-12-07 07:00 EST (07:00 fire, previous-fire sweep). Verified 8 in-window items (5 featured — Bitcoin milestone, Vitalik AI-math essay, OpenClaw v2026.12.4, Qwen4-vs-Sol community benchmark, Strix Halo pruned-MoE whitepaper — plus 3 engine/CLI housekeeping also-noted: llama.cpp builds, vLLM/SGLang merges, Codex alphas) and 2 just-missed footnotes (PreTrainBench, MiniMax MSA2/MFlashKV). Counting unit = distinct events; no double-counting of syndicated copies.
- Ledger dedupe: ~9 candidates evaluated and suppressed — already-reported ledger events (US-bank AI-agent limits [banks-ai-agent-ban], the NSA "Eavesdropping" recap [joint-crypto-statement], the FBI 102-IP PSA [aof-fbi-psa], Apple's agent App Store [missed:apple-agent-app-store, footnoted once]), out-of-window recaps (Anthropic bio-weapons misuse [CACM Dec 4, drawing on a September report], ESR's Huang commentary), out-of-scope (stolen HashiCorp release keys — not AI-specific), and timing-ambiguous or minor items (Meta's Australia 1.53M under-16 account removals [aggregator-timed], ProbeLab's Agentic Web survey [Dec 4, 1 point]).
- No new open-weight or closed-weight model releases were disclosed in this overnight window (Qwen4-35B-A3B on Dec 4 and MiniMax M4 on Dec 3 are already reported); the local-inference signal here is engine builds plus community research.
- Dead ends / limitations: the Reddit lane was unavailable (HTTP 404 on both the r/LocalLLaMA listing and the search route) — logged, not treated as a negative finding. The Reuters direct fetch failed on an auth wall; the Business Times Singapore syndicated copy was used for the Bitcoin story. execute_code is blocked in cron runs, so window math and parsing used terminal plus web tools. Several HN items (1–3 points) were self-published tools or essays not pursued under the importance gate.