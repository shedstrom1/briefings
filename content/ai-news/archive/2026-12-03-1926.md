# AI News Brief — December 3, 2026, 17:00 ET: One-GPU inference milestones, a free agent terminal, and robot-ethics rules

**Window:** 2026-12-03 12:00 EST → 17:00 EST (previous fire → now; new items only).

**TL;DR**
- **A 748B model on one RTX 4090:** Axel Labs served the unmodified 510.3 GB DeepSeek-V4.1-Flash checkpoint at release precision on a single 24 GB card plus ~468 GiB of host RAM, sustaining ~79 tok/s decode — with a filmed proof packet.
- **Obit Mallard 1.0-27B** cut the KV cache of Qwen3.8-27B by 5.2×, fitting the full 262K-token context in ~21 GB at 4-bit weights, with GGUFs for llama.cpp.
- **Rex, a free self-hostable terminal built to be driven by agents**, dropped its waitlist and opened to everyone; the launch drew 529 points on Hacker News.
- **China's MIIT proposed mandatory humanoid-robot standards** barring deliberate emotional dependence and requiring machine self-identification plus a user opt-out.
- **Post-quantum work moved from pledge to shipping code** — Tailscale shipped PQC key exchange in v1.106 and Let's Encrypt published its algorithm-transition plan.

## Models and local inference

**Unmodified 748B DeepSeek-V4.1-Flash runs on one RTX 4090**
*Event date: 2026-12-03 (afternoon ET).*
Axel Labs reports serving the full 748-billion-parameter DeepSeek-V4.1-Flash at its release FP8 + MXFP4 precision — a 510.3 GB checkpoint — on one machine with a single 24 GB RTX 4090 and one AMD EPYC 9534 socket. The Axel Engine held 468.1 GiB of resident host RAM. On a filmed request the model emitted 6,862 tokens in 91.61 seconds (78.76 tok/s decode, 74.91 tok/s end to end); a separate 127,993-token needle-retrieval test returned three exact values with thinking enabled. A proof packet publishes the exact prompt, output and checksums. This is a vendor demonstration, not an independent benchmark.
**Why it matters:** It shows a frontier-scale open model can be served interactively on one consumer GPU if you trade VRAM for a large host-memory pool — a concrete data point for CPU-offload builds.
**Local inference:** The 24 GB GPU handles the hot path while capacity comes from ~468 GiB of system RAM; this is a host-RAM-bound recipe, not a 24 GB-only trick.
Source: Axel Labs, "Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090," 2026-12-03 — https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090
Source: Hacker News story (surfaced 15:30 EST, 84 points), 2026-12-03 — https://news.ycombinator.com/item?id=50751970

**Obit Mallard 1.0-27B: Qwen3.8-27B with a 5.2× smaller KV cache**
*Event date: 2026-12-03 (early afternoon ET).*
Obit Research published Mallard 1.0-27B, an Apache-2.0 conversion of Qwen/Qwen3.8-27B that leaves the 48 Gated-DeltaNet layers bit-identical and rewrites the 16 full-attention layers with multi-head latent attention, DeepSeek Sparse Attention (top-4,096) and on-policy distillation. The KV cache at 262,144 tokens is 3.32 GB versus 17.18 GB for the f16 original, and weights-plus-cache at 4-bit is ~21 GB versus ~35 GB. Paired benchmarks show MMLU-Pro 83.4 vs 80.8 and HumanEval+ 94.51 vs 91.46; IFEval strict falls 4.5 points, and hard math and science need an ~80K thinking budget. GGUFs span UD-Q2_K_XL to BF16 for llama.cpp. Self-published; agentic tool use and safety were not measured.
**Why it matters:** Cache size, not weight size, is often the binding constraint for long-context local inference; a 5.2× reduction makes 262K context practical on 24 GB-class hardware.
Source: Hugging Face model card, 2026-12-03 — https://huggingface.co/obitresearch/Obit-Mallard-1.0-27B
Source: Hacker News "Show HN" (13:18 EST), 2026-12-03 — https://news.ycombinator.com/item?id=50750116

**llama.cpp adds Qwen4 mainline support; vLLM, Ollama and SGLang quiet**
*Event date: 2026-12-03 (afternoon ET).*
The llama.cpp release river added several builds in the window, headlined by b12969 ("model: qwen4", #33626) and a Vulkan pool1d subgroup shader (#33221); b12971 fixed an RPC allocation-cache overrun that could reuse a small-src size for a larger tensor (#33611). No versioned vLLM, Ollama or SGLang GA landed in-window.
**Why it matters:** Mainline Qwen4 support is the local-runtime precondition for the open-weight Qwen4 models Alibaba has promised.
Source: GitHub releases page (timestamps as displayed), accessed 2026-12-03 — https://github.com/ggml-org/llama.cpp/releases

## Agent tools

**Rex opens to everyone: a free, self-hostable terminal that agents can drive**
*Event date: 2026-12-03 (12:20 EST surfacing).*
Superlogical removed the waitlist for Rex, a terminal that pairs a native front end with a multiplexer back end and is designed to be driven by agents and scripts via a CLI (`rex run`, `rex wait`, `rex capture`) and Lua. Two months of beta sent invitations to just under 140,000 people; the team says Rex is now a daily driver for tens of thousands. Clients cover macOS, iPhone and iPad, with a Rex server for Linux, Windows and FreeBSD; sessions survive disconnects, crashes and reboots. It is free, needs no account, self-hosts, and ships with no telemetry. The launch drew 529 points and 201 comments on Hacker News.
**Why it matters:** Agent tooling is moving down to the terminal layer where long-running jobs actually live; a durable, scriptable session substrate is directly useful for coding agents and remote workflows.
Source: Superlogical, "Rex is now available to everyone," 2026-12-03 — https://www.superlogical.com/updates/rex-available-to-everyone
Source: Hacker News story (12:20 EST, 529 points), 2026-12-03 — https://news.ycombinator.com/item?id=50749139

**Also noted (agent tools):** OpenLune, "AI Development Environments as Code" (Show HN, 16:45 EST) — https://news.ycombinator.com/item?id=50752911 — and Zmb-audit, a zero-dependency Python AST auditor for AI-generated dead code (16:51 EST) — https://news.ycombinator.com/item?id=50752974. Both are self-published early releases.

## AI security and governance

**Update on previously reported (PQC-8-company-pledge): post-quantum work moves from pledge to shipping code**
*Event date: 2026-12-03 (afternoon ET).*
Tailscale shipped post-quantum key exchange in v1.106 (Hacker News, 232 points); Let's Encrypt published "Cryptographic Algorithm Plans and Recommendations"; and The Guardian framed the eight-company joint statement as "no longer a drill." Separately, a claim that a frontier AI found a classical attack on elliptic-curve discrete log circulated on X — unverified, and consistent with the earlier, still-unsubstantiated lattice-crypto claims in this saga. The primary Tailscale page could not be fetched from this host, so that release detail rests on the Hacker News listing.
**Why it matters:** The cryptography story is shifting from a policy pledge to concrete implementation choices that operators now have to make.
Source: Hacker News story (13:29 EST, 232 points), 2026-12-03 — https://news.ycombinator.com/item?id=50750276
Source: Let's Encrypt, "Cryptographic Algorithm Plans and Recommendations," 2026-12-03 — https://letsencrypt.org/2026/12/03/crypto-algorithms
Source: The Guardian, "'No longer a drill': OpenAI, Anthropic and Microsoft call for urgent switch," 2026-12-03 — https://www.theguardian.com/technology/2026/dec/03/microsoft-google-apple-anthropic-open-ai-joint-statement-urge-to-switch-to-advanced-encryption
Source: Hacker News story on the ECDLP claim (13:50 EST), 2026-12-03 — https://news.ycombinator.com/item?id=50750600

**China's MIIT proposes mandatory humanoid-robot ethics standards**
*Event date: 2026-12-03 (consultation opens Thursday).*
Citing the Financial Times and Xinhua, The Independent reports that China's ministry of industry and information technology published draft mandatory national standards requiring humanoid robots to identify themselves as machines, to avoid encouraging emotional dependence, and to let users switch off emotional features — including active confirmation before intimate physical interaction. The proposals also require encrypted biometric storage, time-limited data retention, irreversible data destruction at end of life, and an unalterable unique device ID. A separate science-and-technology-ministry guideline issued Monday targets emotional manipulation of children, older people and people with disabilities. Public consultation runs one week.
**Why it matters:** This is among the first concrete regulatory proposals aimed at AI companionship and embodied agents, in a sector Beijing expects to exceed 100,000 units in 2026.
Source: The Independent, "China proposes rules to stop people falling in love with humanoid robots," 2026-12-03 — https://www.independent.co.uk/asia/china/china-rules-people-love-humanoid-robots-b3096103.html
Source: Hacker News story (16:03 EST), 2026-12-03 — https://news.ycombinator.com/item?id=50752450

## Just missed the window

- A coordinated **morning wave of model releases disclosed before 12:00 EST**, which belongs to the prior fire's window and is footnoted once rather than re-listed: **MiniMax M4** (2.74T/66B-active MoE, 1M context, MSA2 sparse attention with SSD KV offload, weights "within a few weeks"; 364 points on HN), **Ai2 Molmo 3** (open 4B/8B VLMs for 3D grounding), **Black Forest Labs FLUX 3.1 Image** (3-second 1 MP generation, 4K editing), and **Microsoft MAI-Transcribe 2.5** (65 languages, $0.10/hour of audio).

## Coverage notes

- Verified in-window items: 6 substantive — two model/local-inference leads, one engine note, one agent-tools lead and two governance/security items — drawn from roughly ten independently fetched sources. This is a genuinely thin afternoon window; no padding added.
- Ledger dedupe: 20 candidates were suppressed as already reported (including one repeat "Just missed" footnote, EU-DSA-Meta-scamads, already footnoted at the 12:00 fire). Heavily re-covered items held back include the post-quantum pledge, the Huang/Megaspeed testimony, Gemini 4 Live and the Meta–Crux TPU lease.
- Dead ends and limitations: Reddit's public lanes failed on both paths in this run — `search.rss` 404'd for "MiniMax M4" in r/LocalLLaMA and the `sub ... --sort new` listings returned 404 for r/LocalLLaMA and r/singularity — so the community lane is unavailable this edition, not a negative finding. The Hacker News timestamped river was used instead to anchor disclosure times. The Eastside Watch Redmond surveillance story (153 points) and BleepingComputer's 21-year-old Linux firewall flaw were excluded as out-of-window or non-AI events. The Tailscale blog, workerd.dev and two Microsoft AI news pages could not be fetched from this host; those items are labeled accordingly.
