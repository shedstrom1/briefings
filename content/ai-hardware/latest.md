# AI Hardware & Local Models Brief — 2026-12-23 07:45 EST

Window: 2026-12-22 17:45 EST → 2026-12-23 07:45 EST (2026-12-22T22:45:00Z → 2026-12-23T12:45:00Z). New items only; the underlying event date anchors each item.

## TL;DR
- TernaryNet published a 105.17GB, 1.99-bpw ternary GGUF of NemoChonk Flash 422B; the publisher reports 92.1 versus 78.3 on six benchmarks and 68 tok/s decode on 2× RTX PRO 6000, but it requires a custom llama.cpp fork.
- Samsung and SK hynix are extending memory LTAs from five to seven years, with supply locked through 2033; this is a new contract-term milestone, not a repeat of earlier 2027 sold-out coverage.
- SGLang merged an opt-in ASM MLA decode path for gfx1250 (publisher-reported 1,781→2,056 tok/s at concurrency 64) and a deterministic DSA correctness fix; vLLM merged two KV-offload correctness fixes.
- frugl v0.5.13 and a CodeV-T1-32B-RL GGUF ladder are new local-training/quant artifacts; no new base-weight flagship was verified.

## AI hardware and silicon

**Samsung and SK hynix extend memory LTAs to seven years**
Event: 2026-12-23 17:08 KST (03:08 EST).
Samsung and SK hynix have signed new seven-year long-term supply agreements or extended existing five-year agreements by two years at Big Tech customers' request; the contracts remain renewable annually and can lock supply through 2033. Samsung reports LTAs with 10 large customers plus 10 more in negotiation, with up to 70% of production capacity secured through 2030; SK hynix reports 14 customers and more than 50% of 2027–2028 production capacity secured. TechPowerUp independently carried the same report.
Why it matters: hyperscalers are reserving HBM and conventional DRAM through 2033, which can tighten supply and keep contract pricing firm for AI servers and workstations. This is a contract-term change, not an immediate tok/s or price change.
Local inference: HBM/DRAM supply for AI servers and high-end workstations; no single-GPU benchmark or device-specific VRAM change is claimed.
Source: Seoul Economic Daily (Korean), 2026-12-23 17:08 KST (03:08 EST) — https://www.sedaily.com/article/20130367
Source: Seoul Economic Daily English, 2026-12-23 17:09:03 KST (03:09:03 EST) — https://en.sedaily.com/business/2026/12/23/samsung-sk-hynix-extend-memory-supply-contracts-to-seven
Source: TechPowerUp, 2026-12-23 (corroborating report) — https://www.techpowerup.com/356069/samsung-and-sk-hynix-extend-maximum-memory-contract-terms-to-seven-years

## Model releases

No new base-weight model release was verified in the window. CodeV-T1-32B-RL itself was created on 2026-12-21 (pre-window); only its in-window GGUF ladder is listed below.

## Community spins and quantizations

**T-NemoChonk-Flash-422B ternary GGUF and custom runtime**
Event: HF repository created 2026-12-23 07:28:54 UTC (02:28:54 EST); runtime tag created 2026-12-23 06:53:13 UTC (01:53:13 EST).
TernaryNet released three GGUF shards totaling 105.17GB at 1.99 bits per weight, with 87.3% of weights stored as ternary. The publisher reports a six-benchmark average of 92.1 versus 78.3 for IQ1_M and 68 versus 65 tok/s decode on 2× RTX PRO 6000; the original model averages 93.6, so this is not a claim of beating full precision. The files require TernaryNet's llama.cpp fork, and stock llama.cpp cannot load them.
Why it matters: this is a substantially smaller footprint for a 422B MoE, but the custom runtime and 110.6GB of GPU memory across two cards limit practicality.
Local inference: 2× NVIDIA RTX PRO 6000 Blackwell Server Edition, with 110.6GB GPU memory across both cards at a 131,072-token context; the one-GPU/CPU-expert path is pending, not verified.
Source: Hugging Face model card, createdAt 2026-12-23 07:28:54 UTC — https://huggingface.co/TernaryNet/T-NemoChonk-Flash-422B-A24B-Preview-GGUF
Source: Hugging Face API, createdAt 2026-12-23 07:28:54 UTC — https://huggingface.co/api/models/TernaryNet/T-NemoChonk-Flash-422B-A24B-Preview-GGUF
Source: TernaryNet/llama.cpp tag t-nemochonk-v1.0-ce0c72e, tagged 2026-12-23 06:53:13 UTC — https://github.com/TernaryNet/llama.cpp/releases/tag/t-nemochonk-v1.0-ce0c72e

**CodeV-T1-32B-RL static GGUF quant ladder**
Event: HF repository created 2026-12-23 12:15:08 UTC (07:15:08 EST); the base model was created 2026-12-21 11:48:25 UTC (pre-window).
mradermacher published static GGUF quants for revy1/CodeV-T1-32B-RL, a 32.76B-parameter Qwen3-based RTL/EDA fine-tune. The ladder includes Q4_K_M at 19.9GB and Q8_0 at 34.9GB, with a 40,960-token context and Apache-2.0 license.
Why it matters: local RTL and coding users get a quant option without waiting for imatrix quants. The base weights predate the window, so this is a quant release, not a new base model.
Local inference: Q4_K_M is roughly 20GB of weights and suits a 24GB-class GPU before KV cache; Q8_0 is roughly 35GB and needs a 48GB-class GPU or CPU offload. A 16GB RTX 5060 Ti requires offload or a lower quant.
Source: Hugging Face model card, createdAt 2026-12-23 12:15:08 UTC — https://huggingface.co/mradermacher/CodeV-T1-32B-RL-GGUF
Source: Hugging Face API, createdAt 2026-12-23 12:15:08 UTC — https://huggingface.co/api/models/mradermacher/CodeV-T1-32B-RL-GGUF
Source: Base model card, createdAt 2026-12-21 11:48:25 UTC — https://huggingface.co/revy1/CodeV-T1-32B-RL

**LocalSpark Lossless FLARE runtime recipe for NemoChonk Nano**
Event: HF repository created 2026-12-23 11:36:05 UTC (06:36:05 EST).
timbuksu published a LocalSpark Lossless FLARE runtime-core recipe for NemoChonk Nano, with patches and publisher metadata rather than a ready-to-download weight file. The card targets a single 96GiB Blackwell SM120/gb202 GPU and claims 61.31GiB loaded and 6,504,448 KV tokens; these are publisher-reported experimental claims.
Why it matters: if the recipe works, it points toward fully VRAM-resident single-GPU serving for large MoE models, but the repository currently contains patches rather than a complete model package.
Local inference: single 96GiB NVIDIA Blackwell SM120/gb202; it is not a fit for a 16GB RTX 5060 Ti without major offload.
Source: Hugging Face model card, createdAt 2026-12-23 11:36:05 UTC — https://huggingface.co/timbuksu/NemoChonk-Nano-95B-A7B-Preview-LocalSpark-Lossless-FLARE
Source: Hugging Face API, createdAt 2026-12-23 11:36:05 UTC — https://huggingface.co/api/models/timbuksu/NemoChonk-Nano-95B-A7B-Preview-LocalSpark-Lossless-FLARE

## Inference software and benchmarks

**SGLang adds opt-in ASM MLA decode for gfx1250 (#47193)**
Event: merged 2026-12-23 10:05:55 UTC (05:05:55 EST).
The PR adds an opt-in ASM MLA decode path for gfx1250 with FP8 KV cache and page size 64; the default auto path is unchanged. The publisher reports single-run output throughput at concurrency 64 rising from 1,781 to 2,056 tok/s (TPOT 33.94→29.07ms), with GSM8K scores of 0.936 versus 0.933.
Why it matters: this is a meaningful ROCm/aiter decode gain for large MoE serving on gfx1250, but it is opt-in and the gfx1250 path had only manual validation.
Local inference: 8× gfx1250 TP8 with Kimi-K2-Thinking MXFP4 and FP8 KV; this is not a consumer RTX 5060 Ti path.
Source: SGLang PR #47193, merged 2026-12-23 10:05:55 UTC — https://github.com/sgl-project/sglang/pull/47193

**SGLang fixes deterministic DSA silent incorrectness (#59563)**
Event: merged 2026-12-23 10:06:15 UTC (05:06:15 EST).
The PR fixes DSA becoming silently non-deterministic under `--enable-deterministic-inference`, especially once sequences pass 2,048 tokens, by pinning kernels and schedules and canonicalizing top-k index order.
Why it matters: reproducible local serving on Blackwell with DSA matters for evaluations and benchmark correctness; no throughput claim is made.
Local inference: CUDA Blackwell DSA with FP8 or BF16 KV cache.
Source: SGLang PR #59563, merged 2026-12-23 10:06:15 UTC — https://github.com/sgl-project/sglang/pull/59563

**vLLM lists sliding-window CPU chunk blocks in KV events (#76556)**
Event: merged 2026-12-23 11:47:31 UTC (06:47:31 EST).
The PR makes self-describing KV events include per-block hashes for sliding-window CPU chunks, fixing llm-d router block matching when `blocks_per_chunk` is greater than one.
Why it matters: this is a correctness fix for multi-tier KV offload and disaggregated serving, not a performance claim.
Local inference: vLLM CPU offload with an llm-d router on multi-GPU/CPU systems.
Source: vLLM PR #76556, merged 2026-12-23 11:47:31 UTC — https://github.com/vllm-project/vllm/pull/76556

**vLLM rejects invalid KV-offload options at startup (#76968)**
Event: merged 2026-12-23 11:46:51 UTC (06:46:51 EST).
The PR rejects zero or negative block sizes, string-valued booleans, negative budgets, and invalid tracker configurations at startup with a named ValueError instead of allowing later request-time crashes.
Why it matters: misconfigured offload no longer fails mid-request, which is useful for homelab and cluster deployments.
Local inference: vLLM KV offload on CPU and multi-tier systems; no hardware-specific speed change is claimed.
Source: vLLM PR #76968, merged 2026-12-23 11:46:51 UTC — https://github.com/vllm-project/vllm/pull/76968

**frugl v0.5.13 improves CPU training and GGUF export**
Event: published 2026-12-23 11:28:57 UTC (06:28:57 EST), non-prerelease; the release tag commit was authored by Ambuj A. at 09:37:22 UTC.
The release adds CPU training speedups, fixes NaN gradients for `sqrt` and `pow` at zero, and makes `frugl export --gguf` always write a context length so llama.cpp can load the file. It also hardens handling of damaged or hostile model and data files.
Why it matters: the changes improve local fine-tuning and GGUF interoperability on laptop-class hardware.
Local inference: Mac Apple Silicon, Linux x86_64/arm64, and NVIDIA CUDA; the release notes do not state a single VRAM requirement.
Source: frugl v0.5.13 release, published 2026-12-23 11:28:57 UTC — https://github.com/ambujone/frugl/releases/tag/v0.5.13
Source: frugl release API, published 2026-12-23 11:28:57 UTC — https://api.github.com/repos/ambujone/frugl/releases/tags/v0.5.13
Source: Release tag commit, authored 2026-12-23 09:37:22 UTC — https://github.com/ambujone/frugl/commit/9933fc2aac0f3625f00c737669fae03e2a6e9a2e

**Also noted: Ollama chat JSON save/load and Qwen 3.5 2B test fix**
Event: PRs merged 2026-12-23 00:05:50 UTC and 00:07:00 UTC (2026-12-22 19:05:50 and 19:07:00 EST).
`ollama run -x` can now save and load chats as JSON, and Qwen 3.5 2B chat tests use model-default temperature instead of forcing 0.1, avoiding the 8,192-token thinking limit seen in tests.
Local inference: any Ollama-supported hardware; the test change covers Qwen 3.5 2B standard and NVFP4 variants.
Source: Ollama PR #20819, merged 2026-12-23 00:05:50 UTC — https://github.com/ollama/ollama/pull/20819
Source: Ollama PR #20784, merged 2026-12-23 00:07:00 UTC — https://github.com/ollama/ollama/pull/20784

## Coverage notes
- Verified count: 10 report units (1 hardware, 0 new base-weight, 3 community/quant, 6 inference/bench) = 9 new + 1 update on the previously reported NemoChonk Flash family. Leading items were read in full; benchmark numbers are publisher-reported unless independently corroborated.
- Ledger dedupe: 0 exact event matches among selected items; 2 candidates suppressed as already reported (Qwen4-35B-A3B and Muse-Glimmer re-uploads); 4 pre-window re-coverages excluded (Nova Lake FP8, VROOOM, NVDRIVER benchmark, Meshmog); 0 repeat `missed:` footnotes.
- Dead ends and limitations: Reddit anonymous backend returned HTTP 404; one guessed TechPowerUp URL returned Post not found; the Tom's Hardware TrendForce article URL was unresolved; the HF Local LLM Leaderboard primary announcement was not verified; Phoronix RSS showed AMD EPYC scheduler and IOMMU items but canonical article URLs were not resolved, so they were not cited; llama.cpp b13656 was an automated prerelease and was excluded. The HF newest-models API was partial/capped, so targeted HF and GitHub queries were used instead.
- No new GPU/NPU product launch or new base-weight flagship was verified.
