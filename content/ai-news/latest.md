# AI News Briefing — 2026-12-05 17:00 ET: FBI widens agentic-attack warning

**Window:** 2026-12-05 12:00 EST → 2026-12-05 17:01 EST (previous fire → now; new-items-only, deduped against `reported.md`).

**TL;DR**
- **FBI escalates from one tool to a whole attack class:** a Saturday public service announcement says autonomous AI frameworks have been hitting government, law-enforcement and critical-infrastructure targets since at least October; CISA names five agentic offensive frameworks (ARTEX, Cairn, PentAGI, HexStrike, Cyber Strike AI). This extends the already-reported ARTEX FLASH and AOF alert.
Community result, self-published, numbers disclosed in full.
- **Codex shipped three alpha builds inside the window** (v0.176.0-alpha.19/.20/.21) with no documented feature notes — a fast pre-release cadence, not a stable change.
- **Engine afternoon wave:** vLLM added Nemotron-3.5-Transcribe ReplaySSM and an RDNA3 W4A16 MoE WMMA prefill path; SGLang added NPU LIM/CopySFA KV offload and changed router defaults; llama.cpp landed two model-list/UI builds; Ollama was quiet.
- **Thin window, honestly reported:** the afternoon's loudest topics (joint crypto statement, MI6 Doha remarks, YouTube AI-music royalties, Macron's IAEA-style AI body) were already reported by earlier fires or had out-of-window event dates. No new closed-weight frontier model was disclosed in this window.

## Models and local inference

### Sub-1-bit Qwen4-35B-A3B served natively on one — 5.01 GiB of weights, but a real quality cost
**Event date:** 2026-12-05 (Aitherium post dated Dec 5; HN submission 16:25 EST).

Aitherium published a clean-room, 58×-scale run of the LittleBit-2 sub-1-bit recipe on Qwen4-35B-A3B, compressing only the routed experts to **0.736 bits per weight** (rank 480 on gate/up, rank 288 on down; ~2.76 GiB of binary low-rank expert tensors). Quality is the catch: the sub-1-bit student passed **171/343 agentic tasks**, against 250/345 for the 1.75-bit AitherZeal-35B v2 and 204/341 for the original; the authors say plainly "it isn't good enough yet," and note they skipped their own 8B reproduction gate. Training cost was $231.45 on a rented 8×A100 80 GB node for 9.07 hours plus $11.85 in teacher API calls; weights are published as overlays on v2, but the native binary low-rank kernel is not yet in the public `awzeal-core` repo.

Source: Aitherium, "Sub-1-Bit Qwen4-35B-A3B: It Runs Natively at 0.74 Bits. It Isn't Good Enough Yet" — 2026-12-05, https://blog.aitherium.com/blog/sub-1-bit-qwen4-35b-littlebit2-awzeal
Source: Hacker News, story 50777996 — 2026-12-05 21:25 UTC (16:25 EST), https://news.ycombinator.com/item?id=50777996

## Agent tools

### OpenAI pushes three Codex alpha releases in about 3½ hours
**Event date:** 2026-12-05 (release timestamps 17:13, 17:39 and 20:46 UTC = 12:13, 12:39 and 15:46 EST).

OpenAI's `openai/codex` repository published `rust-v0.176.0-alpha.19` at 17:13 UTC, `.20` at 17:39 UTC and `.21` at 20:46 UTC (feed updated 20:52 UTC), all inside this window. The release records carry only the line "Release 0.176.0-alpha.NN" — no changelog, no feature or security notes — and the tagged artifacts are pre-release builds (the `.21` set includes a new `argument-comment-lint` binary alongside the platform installers). Earlier alphas `.17` and `.18` landed at 12:18 and 14:34 UTC, i.e. just before the window, so the alpha channel shipped five builds in one day.

**Why it matters:** rapid alpha cadence is normal for a pre-release channel, but with no published notes there is nothing here a stable-channel user should act on. Flagging it so the version numbers are not mistaken for a documented feature or security change.

Source: GitHub releases API, `openai/codex` — 2026-12-05 20:46:36 UTC, https://api.github.com/repos/openai/codex/releases/tags/rust-v0.176.0-alpha.21
Source: GitHub releases Atom feed — 2026-12-05 20:52:03 UTC, https://github.com/openai/codex/releases.atom

## AI security and governance

### Update on previously reported (CISA-AOF-warning, Countershift): FBI broadens its warning from ARTEX to the entire agentic-attack class
**Event date:** 2026-12-05 (Bloomberg 17:27 UTC = 12:27 EST; The Hacker News 17:28 UTC).

The FBI issued a public service announcement on Saturday saying hackers have used autonomous AI frameworks against government, law-enforcement and critical-infrastructure organizations since at least October. The advisory still leans on ARTEX — pulled from GitHub on October 8, with 8,427 exposed consoles counted from June 1 to November 24, 7,596 of them first seen after the takedown — but explicitly frames ARTEX as one example of a "broader shift toward SI-driven, largely automated cyberattacks" (the bureau's label: Super Intelligence). It adds law enforcement to the target list, updates IOCs and hardening advice, and names no victims or incident count. CISA's earlier alert names five agentic offensive frameworks (ARTEX, Cairn, PentAGI, HexStrike, Cyber Strike AI) and says it has responded to "numerous" incidents at federal agencies, state/local/tribal governments and critical infrastructure. Defender guidance includes Zero Trust access for internet-facing admin interfaces, phishing-resistant MFA, short-lived machine tokens, and blocking AI tools that read untrusted input from taking sensitive actions without human sign-off. Humans still chose targets and supervised the runs in the documented campaigns.

**Why it matters:** the framing moves from a single named tool to a capability class and an entire sector list, which changes what a defender has to model. It is also a tempo change rather than a technique change — same tactics, parallelized — so rate limits, bulk-access alerts and tamper-resistant logging matter more than a new signature. This is a genuine new development on the already-reported ARTEX/AOF saga, not a fresh attribution.

Source: Bloomberg, "FBI Warns AI Is Helping Hackers Automate Attacks on US Targets" — 2026-12-05 17:27 UTC (12:27 EST), https://www.bloomberg.com/news/articles/2026-12-05/fbi-warns-ai-is-helping-hackers-automate-attacks-on-us-targets
Source: The Hacker News, "FBI Warns Hackers Are Using Autonomous AI to Attack Government and Critical Infrastructure" — 2026-12-05 17:28 UTC, https://thehackernews.com/2026/12/fbi-warns-hackers-are-using-autonomous.html
Background (previously reported): FBI FLASH on ARTEX, 2026-11-13, https://www.ic3.gov/CSA/2026/261113.pdf

## Also noted

- **vLLM, 8 in-window merges (17:00–22:07 UTC):** Nemotron-3.5-Transcribe ReplaySSM support (#65520, 22:07 UTC / 17:07 EST), one NIXL agent per worker across elastic-EP reconfigurations with MI355 scaling test (#63134, 21:44 UTC), RDNA3 W4A16 MoE WMMA prefill path (#72089, 20:09 UTC), and an M-RoPE out-of-bounds fix while capturing breakable CUDA graphs (#70926, 21:21 UTC). Source: https://github.com/vllm-project/vllm/commits?since=2026-12-05T17:00:00Z
- **SGLang, 8 in-window merges:** native LIM and CopySFA KV offload on NPU (#47383, 21:11 UTC), `sgl-router` defaults `--chat-routing` to reorg (#55467, 21:00 UTC), and streamed queued speculative-decode results from the sampling barrier (#55540, 20:47 UTC). Source: https://github.com/sgl-project/sglang/commits?since=2026-12-05T17:00:00Z
- **llama.cpp, 2 in-window builds:** Exa brand-symbol swap for its suggested MCP server (#33795, 21:27 UTC) and a consolidated model list with per-model dictation wiring (#33753, 20:04 UTC); Ollama had no commits in window. Source: https://github.com/ggml-org/llama.cpp/commits?since=2026-12-05T17:00:00Z
- **Community agent tooling (self-published, unverified):** Show HN posts for Kapelle, a terminal chat room that cross-wires multiple agent harnesses (16:36 EST), and Status Pane, a real-time plan/steering pane (14:55 EST); D20 Bench, a code-graded benchmark for LLMs acting as tabletop game masters, hit the HN front page at 16:38 EST. Treat as leads, not validated tools. Sources: https://news.ycombinator.com/item?id=50778093 , https://news.ycombinator.com/item?id=50777205 , https://news.ycombinator.com/item?id=50778122

## Just missed the window

- **None added this run.** The obvious candidates were either already footnoted in a prior fire or too old to count as a near miss; they are logged in Coverage notes instead.

## Coverage notes

- **Verified count (counting unit = underlying event):** 5 qualifying event units — 2 lead stories (FBI PSA, sub-1-bit Qwen4), 1 agent-tool release cluster (Codex alphas), and 2 also-noted clusters (inference-engine merges, community agent tools). No padding; a 5-hour Saturday window is genuinely thin.
- **Ledger dedupe count:** roughly 20 candidates were suppressed as already reported by the 07:00 and 12:00 fires, including the joint Anthropic/OpenAI cryptography statement, MI6's Doha remarks, EU AI Act probes, the exotic-four-spheres proof, Qwen4-35B-A3B, MiniMax M4, Molmo 3, MAI-Transcribe 2.5, Crashtral, MedGemma 2, the UK AISI cyber-range result, the METR redaction fight, and the Artex/CIA-FBI-USDA attribution. Three previously footnoted near-misses (OpenSSH P-384 default, SGLang v1.0.0, Vie McCoy's resignation) were also suppressed as repeat footnotes.
- **Out-of-window, not footnoted:** YouTube's exclusion of fully AI-generated songs from subscription royalties plus its voice-clone detector (blog.youtube 17:10 EST Dec 4, ~24h before this window); Macron's IAEA-style global AI-audit-body proposal (Politico interview Dec 1–2, re-covered in-window); the Brazil ruling against Google over AI "doctors" (Nov 25 ruling, article Dec 4); and the Google Chrome P-256 CA-key distrust plan (announced Dec 4). Underlying events, not in-window re-coverage, govern placement.
- **Dead ends / limitations:** Reddit's anonymous lane returned HTTP 404 on `search.rss` after a 429 throttle, so the community sweep relied on HN Algolia (front page + AI/model/agent rivers) and Google News RSS instead. Web search was intermittently unavailable (multiple `No results found / account unavailable` errors); switched to direct river/index fetches. "Kimi K3.1 Pro Abliterated" and "DeepSeek V4.1 Flash Abliterated" appear on LLM Gateway's own Dec 5 timeline but had no independent in-window coverage or primary release post after two attempts — logged, not reported. The `codex` release bodies were not retrievable (GitHub release page and API payload truncated), so the Codex item reports only what the timestamped release records support.
