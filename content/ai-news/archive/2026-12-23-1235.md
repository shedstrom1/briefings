# AI News Briefing — December 23, 2026 (12:00 ET)

Window: 2026-12-23 07:00–12:00 EST (previous fire → current fire; ET).

## TL;DR

- **Local inference:** llama.cpp's GLU in-place merge cuts CUDA compute-buffer memory by 21–23% in contributor tests, with speed unchanged; vLLM also merges a KV-offload scheduling fix.
- **Security:** InfraTrust's December Pulse links AI-agent-assisted campaigns to edge devices and self-hosted infrastructure, with 15 of 22 KEV additions tied to AI-agent campaigns.
- **Governance:** Open-source AI advocates involving Hugging Face, Mozilla and the Finney Foundation are organizing to educate incoming Congress and counter frontier-lab lobbying.
- **Update:** Redwood Research publishes a detailed critique of the already-reported METR Anthropic assessments, including new no-CoT capability claims.

## Models and local inference

**llama.cpp computes GLU in place, reducing CUDA compute-buffer memory**  
Event: merged 2026-12-23 11:48:38 EST (PR #34944; commit `fea8bb7`).

The change lets GLU output reuse its gate input's memory and also fixes the fused CUDA gate/up/GLU path to keep only the matmul inputs alive. In the contributor's RTX 3060 tests, compute-buffer memory fell 21–23% across several 8B and 20B models, while speed was unchanged within noise and outputs remained unchanged.

**Why it matters:** This is a memory-footprint optimization, not a speedup.

Source: llama.cpp PR #34944, merged 2026-12-23 11:48:38 EST — https://github.com/ggml-org/llama.cpp/pull/34944  
Source: merge commit `fea8bb7`, 2026-12-23 16:48:38 UTC — https://github.com/ggml-org/llama.cpp/commit/fea8bb72b5dce8f371f9278e7bb503263f060889

**vLLM merges a KV-offload scheduling fix for blocked requests**  
Event: merged 2026-12-23 11:58:38 EST (PR #75909; commit `c966421`).

The PR skips the offload commit while a CPU-tier hit cannot fit in free GPU blocks and every hit key is readable in CPU, avoiding repeated pin/unpin work on every scheduler step. In the contributor's H200 setup with Qwen3-8B, blocked-request TTFT fell from 86.9 s to 39.8 s for the CPU tier and from 93.7 s to 40.5 s with CPU+P2P; these are contributor-reported results, not independent benchmarks.

**Why it matters:** It reduces scheduler overhead when prefix-cache hits wait for GPU blocks, which is relevant to deployments using CPU KV offload.

Source: vLLM PR #75909, merged 2026-12-23 11:58:38 EST — https://github.com/vllm-project/vllm/pull/75909  
Source: merge commit `c966421`, 2026-12-23 16:58:38 UTC — https://github.com/vllm-project/vllm/commit/c966421b26cc6fbb0bbaffdd97eaf24235f0a099

**llama.cpp overlaps MoE shared-expert work with in-graph cache fills**  
Event: merged 2026-12-23 11:48:10 EST (PR #35512; commit `19941f0`).

The CUDA graph optimizer reorders independent nodes so shared-expert computation can overlap asynchronous cache fills, with a `GGML_CUDA_CACHE_OVERLAP` toggle for A/B testing. Contributor benchmarks on Qwen3.5-35B-A3B showed bit-exact output and gains of about 1.3% at 3300 MiB CPU share and 1.4% at 12000 MiB on an RTX PRO 6000 Blackwell.

**Why it matters:** The change targets MoE inference latency, especially where shared experts are larger or bandwidth is lower, but the author explicitly did not test Windows or larger shared-expert models.

Source: llama.cpp PR #35512, merged 2026-12-23 11:48:10 EST — https://github.com/ggml-org/llama.cpp/pull/35512  
Source: merge commit `19941f0`, 2026-12-23 16:48:10 UTC — https://github.com/ggml-org/llama.cpp/commit/19941f014d1a8c208eaf4524995edd0a113c6fa7

**SGLang merges UMT5/T5 diffusion text-encoder optimizations**  
Event: merged 2026-12-23 11:28:03 EST (PR #60906; commit `34a2721`).

The PR fuses T5 LayerNorm and gate/up projections, extends TP-local relative-bias handling, and batches positive/negative CFG text encoding. It reports bitwise BF16 parity and a contributor-measured text-encoding latency reduction from 63.81 ms to 33.10 ms (about 1.9×) on 2× H200 with Wan2.2.

**Why it matters:** This improves diffusion/multimodal serving paths, but the result is hardware-specific and should not be extrapolated to consumer GPUs.

Source: SGLang PR #60906, merged 2026-12-23 11:28:03 EST — https://github.com/sgl-project/sglang/pull/60906  
Source: merge commit `34a2721`, 2026-12-23 16:28:03 UTC — https://github.com/sgl-project/sglang/commit/34a2721af9f3104a1acdb57d714d85207988ec0d

## Agent tools

No new agent-framework or tooling release met the in-window disclosure and ledger checks. In-window HN submissions for zori and Catervas were re-coverage of releases published before 07:00 EST, so they were excluded.

## AI security and governance

**InfraTrust Pulse December 2026 maps AI-agent-assisted attacks to edge devices**  
Event: report published 2026-12-23; BleepingComputer coverage at 10:00 AM EST.

InfraTrust's December Pulse says its 2026 review covered 141 advisories and 4,499 vulnerabilities, with 15 of 22 KEV additions tied to AI-agent campaigns. It also describes Artex activity against more than 1,000 edge devices, 320 Artifactory servers and 130 aerospace/defense organizations, using four nodes.

**Why it matters:** AI agents are being used to automate reconnaissance and exploitation at scale, making edge devices and self-hosted infrastructure priority targets for defenders.

Source: InfraTrust Pulse, December 2026 — https://pulse.infra-trust.org/december-2026/  
Source: BleepingComputer, 2026-12-23 10:00 AM EST — https://www.bleepingcomputer.com/news/security/ai-powered-artex-attacks-target-us-chipmakers-federal-agencies/

**Open-source AI backers organize for a Washington fight**  
Event: Semafor article published 2026-12-23 10:35 AM EST.

A loose coalition involving Conner Brown and the Finney Foundation, Hugging Face CEO Clément Delangue, the DeFi Education Fund, the Open Intelligence Foundation and Mozilla is organizing to educate incoming Congress and counter frontier-lab lobbying. The article says the group is concerned about bills such as the TRACE Act and antitrust scrutiny of Hugging Face's sale to Nvidia.

**Why it matters:** Open-weight and open-source AI advocates may become a more organized political counterweight as frontier labs lobby on regulation and model access.

Source: Semafor, 2026-12-23 10:35 AM EST — https://www.semafor.com/article/12/23/2026/open-source-ai-backers-are-organizing-for-a-washington-fight  
Source: CryptoBriefing, 2026-12-23 11:15 AM EST — https://cryptobriefing.com/open-source-ai-coalition-lobbies-congress/

**Update on previously reported METR assessment: Redwood publishes a detailed critique**  
Event: Redwood post dated 2026-12-23 (Techmeme timestamp 11:40 AM EST); original METR reports were published 2026-12-22 and are already in the ledger.

Redwood Research's Buck Shlegeris argues that METR's Model 7 assessment shows no-CoT reasoning can solve every December 2026 Putnam problem and produce a working multi-step exploit in 40 out of 40 tries. The post also says Anthropic walked back key claims and disputes parts of METR's interpretation.

**Why it matters:** This is new in-window analysis of a previously reported event, not a new model release; it sharpens the debate over monitoring, control and the reliability of agent evaluations.

Source: Redwood Research, 2026-12-23 — https://blog.redwoodresearch.org/p/my-personal-takes-on-metrs-alignment  
Source: METR, 2026-12-22 — https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/

## Coverage notes

- Verified count: **7 items** — 6 new events and 1 update on a previously reported event. Counting unit: underlying event or merged PR; no syndicated copy is counted separately.
- Ledger dedupe: **7 candidates suppressed as already reported** — S.6088 export package; the two original METR assessment entries; Ivanti/Storm-3429; OpenAI safety cases; Superhuman settlement; and Vercel/LeaderboardCoup skills. The new Redwood critique is included only as an update on the METR entries.
- No new closed-weight or open-weight model release was verified in-window. The local-inference coverage is limited to engine changes.
- Out-of-window re-coverage was excluded, including the Hunt.io aerospace report dated 2026-12-21, zori v0.8.3 at 03:17 EST, Catervas v0.1.12 on 2026-12-22, and the Snyk/Depthfirst reports dated 2026-12-22.
- Reddit's anonymous backend was unavailable (403/404); some search and redirect fetches failed. Contributor benchmarks on GitHub were read but not independently reproduced.
