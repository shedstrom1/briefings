# AI News Briefing — December 23, 2026 (07:00 ET)

Window: 2026-12-22 17:00 EST → 2026-12-23 07:00 EST (previous fire → now; America/New_York).

## TL;DR
- **Local inference:** SGLang merged XPress speculative decoding (#46539); contributor benchmarks report roughly 24–25% higher output throughput on GSM8K, with a passing RTX 5090 CI job.
- **Agent tools:** Freehands v0.1.0 shipped its initial open-source release with pluggable code modes, stateful notebooks, and multi-agent peering.
- **Governance update:** Trump left the S.6088 AI-chip export-control bill unsigned; congressional passage was earlier, but the signing decision remained pending in-window.
- **Security update:** Microsoft documented Storm-3429 persistence through newly added Ivanti-linked app secrets and certificates.

## Models and local inference

**SGLang merges XPress speculative decoding (#46539)**  
Event: merged 2026-12-22 22:50:27 UTC (17:50:27 EST).

SGLang adds `Qwen3XPressModel` support, loads the published refiner weights, and runs Jacobi refinement with Triton through the DFlash CUDA Graph path. The PR rejects non-CUDA devices, TP > 1, incompatible vocabularies/dtypes, and non-dense target LM heads. Contributor benchmarks on GSM8K report output-throughput gains of 24.6% at concurrency 1, 24.8% at 4, 25.4% at 16, and 23.9% at 32; accept length rises 28.4% on GSM8K and 31.9% on AIME26. CI included a passing `1-gpu-5090` job; 66 of 67 checks passed.

**Why it matters:** This is a serving-path improvement, not a new model-weight release; it can improve interactive local inference when a compatible Qwen3-8B XPress draft/refiner is available. The numbers are contributor-reported, not an independent benchmark.

Sources:
- SGLang PR #46539, merged 2026-12-22 22:50:27 UTC — https://github.com/sgl-project/sglang/pull/46539
- XPress paper, arXiv:2608.02438 (submitted 2026-08-03; revised 2026-10-26; background method, not the in-window event) — https://arxiv.org/abs/2608.02438

**Update on previously reported Ergo work: vLLM adds the Ergo-NVFP4 recipe (#76939)**  
Event: merged 2026-12-22 22:24:21 UTC (17:24:21 EST). Ledger: `Ergo` and `engines-1216-am`.

The recipe now exposes `RedHatAI/Ergo-NVFP4` as an `nvfp4` variant for GB300/GB200/B200/B300, with TP8/EP8, FlashInfer TRT-LLM experts, a vLLM 0.36.0+ floor, and a 782 GB VRAM minimum. Validation cited in the PR is on one 8×B200 node, with parity against MXFP4/MXFP8 siblings on GPQA-Diamond, MMLU-Pro, and SWE-bench Verified.

**Why it matters:** This makes the NVFP4 Ergo checkpoint directly selectable in the recipe; it is a recipe change, not an engine-code or model-weight release.

Source: vLLM PR #76939, merged 2026-12-22 22:24:21 UTC — https://github.com/vllm-project/vllm/pull/76939

**Also noted — SGLang adds SM120 W8A8/W4A8 MoE support via HPC-Ops (#57991)**  
Event: merged 2026-12-23 02:45:01 UTC (2026-12-22 21:45:01 EST). Ledger: `sglang-1220-pm2` (prior SM120 work).

The opt-in `--moe-runner-backend hpc_ops` path extends to RTX PRO Blackwell SM120 for 128-block FP8/MXFP8 and MXFP4 experts. Contributor benchmarks on 4× RTX PRO 5000 report +5.8–14.4% output tok/s versus other runnable backends, with GSM8K accuracy within run-to-run noise.

Source: SGLang PR #57991, merged 2026-12-23 02:45:01 UTC — https://github.com/sgl-project/sglang/pull/57991

**Also noted — llama.cpp fixes Adreno 850 MoE expert matmuls (#35601)**  
Event: merged 2026-12-23 06:55:54 UTC (01:55:54 EST). Ledger: `llamacpp-1220-pm2` (prior Adreno 850 work).

The one-warp `mul_mat_id` tile avoids the shared-memory check that disabled MoE expert matmuls and fell back to CPU on Adreno 850. The contributor reports granite-3b MoE improving from 191 to 638 t/s at pp512 and from 21 to 57 t/s at tg128.

**Why it matters:** This restores GPU execution for MoE expert matmuls on Adreno 850; the speedups are contributor-reported.

Source: llama.cpp PR #35601, merged 2026-12-23 06:55:54 UTC — https://github.com/ggml-org/llama.cpp/pull/35601

## Agent tools

**Freehands v0.1.0 ships its initial open-source release**  
Event: released 2026-12-22 23:02:48 UTC (18:02:48 EST); HN submission 2026-12-23 03:00:31 UTC (2026-12-22 22:00:31 EST).

Freehands is a cross-platform Rust harness with pluggable code modes (including OCaml/Shexp, C++, and SQL/DuckDB), stateful code notebooks, automatic language selection, and a peering protocol for agents sharing a project directory. The author reports roughly 70% fewer tokens and 50% faster completion on DABstep-like SQL tasks, plus faster peered-agent completion in their benchmarks; these are self-reported results, not independent verification.

**Why it matters:** Code-mode languages can reduce harness overhead and let agents operate directly on data or compiled code; shared-directory peering may help local multi-agent workflows but warrants file-lock and permission review.

**Local inference:** Runs locally and can use a GPU, but it is agent tooling rather than a model release or hardware-specific inference engine.

Sources:
- Freehands v0.1.0 “Initial OSS Release,” published 2026-12-22 23:02:48 UTC — https://github.com/zachgrayio/freehands/releases/tag/v0.1.0
- Freehands repository/README — https://github.com/zachgrayio/freehands
- HN “Show HN: Freehands,” submitted 2026-12-23 03:00:31 UTC — https://news.ycombinator.com/item?id=51017780

## AI security and governance

**Update on previously reported S.6088: Trump leaves the AI-chip export bill unsigned**  
Event: CNBC coverage timestamped 2026-12-22 17:15 EST (syndicated copy; CNBC X post 17:22 EST). Ledger: `update:s6088-house-calendar`.

Trump said “We’ll see” when asked whether he would sign the Export Controls Modernization Act of 2026. Congress.gov shows Senate passage on Dec20, House passage 331–0 on Dec21, and presentation to the President on Dec21; the bill was not yet law. The text would require licenses for covered/restricted integrated-circuit exports to countries of concern, 15-day congressional notification before covered licenses, a 60-day rule for remote/cloud access, and security mechanisms for chips sent abroad.

**Why it matters:** The in-window development is the pending signing decision, not the earlier congressional votes. It could affect AI-chip supply chains and remote-access controls, with China and European objections still unresolved.

**Local inference:** No direct local-inference connection; relevant to hardware supply-chain policy.

Sources:
- CNBC, “Trump leaves open whether he’ll sign AI chip export control bill,” 2026-12-22 17:15 EST (syndicated timestamp) — https://www.cnbc.com/2026/12/22/trump-ai-chip-export-controls-bill-china-nvidia.html
- StocksTracker syndicated copy with timestamp — https://www.stockstracker.com/mobile/articles/304898
- The Hill, “Trump caught between Congress and China in high-stakes chip fight,” 2026-12-23 — https://thehill.com/homenews/administration/6298447-trump-chip-export-bill-china/
- Congress.gov S.6088 actions — https://www.congress.gov/bill/119th-congress/senate-bill/6088/actions

**Update on previously reported Ivanti/Storm-3429: Microsoft documents app-secret persistence**  
Event: Microsoft Security Blog published 2026-12-23 03:35:12 UTC (2026-12-22 22:35:12 EST); THN coverage 2026-12-23 08:06:55 UTC (03:06:55 EST). Ledger: `missed:ivanti-itsm-ai-attack`.

Microsoft says Storm-3429 used valid Ivanti-linked app secrets to obtain app-only tokens, then added client secrets and certificates to other applications/service principals between Dec18–21 and later signed in with them. Verified new secrets expire in December 2028 and certificates in January 2027; where applications had Azure access, the actor retrieved storage-account keys and AKS admin credentials and searched mailboxes for passwords, secrets, VPN, SQL, and API-key material.

**Why it matters:** Rotating the original Ivanti credentials alone is insufficient; organizations need to audit app registrations/service principals and preserve relevant Graph and Entra audit logs.

**Local inference:** No direct local-inference connection; relevant to AI-agent and cloud-identity security.

Sources:
- Microsoft Security Blog, “Storm-3429 uses AOFs and targets Ivanti integration credentials…,” published 2026-12-23 03:35:12 UTC — https://www.microsoft.com/en-us/security/blog/2026/12/22/storm-3429-aofs-targets-ivanti-integration-credentials-microsoft-graph-reconnaissance-mailbox-access/
- The Hacker News, “Hackers Behind Ivanti Breach Signed In to Microsoft Tenants Using App Secrets They Created,” 2026-12-23 08:06:55 UTC — https://thehackernews.com/2026/12/hackers-behind-ivanti-breach-signed-in.html

## Coverage notes
- Verified 7 items: 2 new (XPress, Freehands) and 5 material updates on previously reported events (Ergo, SM120, Adreno 850, S.6088, Ivanti). Counting unit: underlying events, not source URLs.
- Ledger dedupe count for candidates encountered in this pass: 5 suppressed as already reported (earlier Ivanti incident, S.6088 congressional passage, METR sabotage assessment, OpenAI safety-cases update, Superhuman settlement). The updates above are labeled and not counted as new.
- Out-of-window exclusions: ServiceNow CVE-2026-138442 (CVE/advisory Dec16–17; KEV added Dec22 12:44 EST), Node.js CVE-2026-143945 (disclosed/fixed Dec17), Anthropic OSS Scanner (primary page Dec22; Unite.ai timestamp 13:24 EST), Epoch AI laptop-open-model analysis (X posts 15:46 EST), Anthropic crypto-notes (repo pushed 14:17 EST), Fireworks Flex/Spot (16:54 EST), and Cloudflare Autonomous WAF (16:12 EST). These were not counted as new.
- No new closed- or open-weight model release was verified in-window; the model-related items are serving/engine updates. NVIDIA Dory2.0 GGUF was created before the window.
- Community/index notes: HN Algolia and GitHub PR/release APIs were used. Reddit RSS attempts returned 404/429, and several general news feeds were unavailable.
