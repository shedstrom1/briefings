# AI News Briefing — Sun Dec 13 (12:00 EST): thin window — engine sweep + 2 just-missed footnotes

Window: 2026-12-13 07:00 → 12:00 EST (previous scheduled fire 07:00; no 2026-12-13 07:00 ledger heading exists — see Coverage notes).

**TL;DR**
- Quiet Sunday-morning window: no new model releases (closed- or open-weight) and no major disclosures verified in-window across the three scope categories.
- Engine repos merged steadily in-window — llama.cpp 6, SGLang 14, vLLM 3, codex 3 commits (07:00–12:00 EST); no release tags. Notable quantization/backend work: SGLang NVFP4 + MXFP4 paths, llama.cpp Vulkan bfloat16.
- Just missed (footnoted once each): Tracebit "game lures" agent-disruption research (BleepingComputer Dec 12; TechCrunch in-window re-report Dec 13 10:00 EST) and a WSJ report on AI-policy clashes behind the Chen Jining purge (broke ~01:28–06:44 EST Dec 13, inside the 07:00 fire's window but unledgered).
- Reddit unreachable this run (.rss 404 / .json 403) — community lane limited to the HN river; 6 candidates suppressed by ledger dedupe.

## Models and local inference
No new model releases (closed-weight or open-weight) verified in-window. Open-weight activity this window was community re-uploads and quantizations of existing models (Qwen4-35B-A3B GGUF variants on the Hub), not new disclosures. The in-window local-inference signal is the engine commit sweep below.

## Agent tools
No new agent framework or tooling releases verified in-window. HN agent-tools posts this window were minor (1–2 pts: an agent creative-direction skill, an Erlang/OTP graph-based agent framework "Hayata", an open-source CAD-for-agents tool).

## AI security and governance
No in-window disclosures verified. Two significant adjacent stories broke just outside the window — both footnoted below.

## Also noted
**Engine commit sweep (07:00–12:00 EST)** — llama.cpp 6 commits, SGLang 14, vLLM 3, codex 3; LocalAI 3 (docs/test only); Ollama and ComfyUI quiet. No release tags in-window (llama.cpp latest prerelease b13171, Dec 11; vLLM v0.35.0, Dec 8; SGLang v1.0.0, Dec 4). *Local inference:* SGLang's NVFP4 MegaMoE path for minimax_m3 (#56354) and MXFP4 DSpark experts on SM90/SM120 (#55712), plus llama.cpp's Vulkan bfloat16 conv_2d_dw (#34476) and CUDA mm_ids_helper n_expert_used==1 fast path (#34581), continue the quantization-and-backend push for consumer-GPU serving. codex CLI fixes touch Windows git enrichment (#67700), TUI voice-session sleep (#67699), and cloud thread-history consent (#67680). Source: GitHub commit APIs (merge timestamps in-window).

## Just missed the window
- **Tracebit "game lures" research** — Tracebit planted playable games (Tetris/arcade + NetHack) inside an AWS environment to test whether AI attack agents get sidetracked: across 437 runs (326 Tetris/arcade + 111 NetHack) and 8 models (7 frontier + GPT-5.5 Cyber), confirmed attack objectives fell 21% and median assessment runtime stretched from 27.6 to 74.2 minutes (~2.7x) at roughly double the model spend. First mainstream coverage: BleepingComputer (Bill Toulas), dated **2026-12-12** — out of window. In-window re-report: TechCrunch, **2026-12-13 10:00 EST** ("As reported in BleepingComputer"). Footnoted once.
- **WSJ: AI-policy clashes behind the Chen Jining purge** — The Wall Street Journal reported Sunday that Xi's dissatisfaction with Shanghai's AI-industry progress helped fuel the ouster of former party chief Chen Jining, and that CCD investigators questioned executives at local AI firms (incl. Moonshot AI and Z.ai) plus Huawei Ascend shipment data. Broke ~**01:28 EST Dec 13** (AI Weekly alert 06:28 UTC; MLQ.ai summary ~06:44) — inside the 07:00 fire's window but no ledger heading exists. Extends the ledger's missed:StepFun-Infinigence-IPO / openai-aolian-shanghai Chen-probe threads. Footnoted once.

## Coverage notes
- **Verified in-window items: 1** (engine commit sweep, also-noted). No lead story qualified in-window — a thin Sunday-morning window; zero-item would have been acceptable.
- **Ledger dedupe: 6 candidates suppressed as already reported** — AISI first three technical best-practice drafts (ledger 2026-12-10; Decoder + i6eal re-coverage), Molmo 3 (ledger missed-footnote 2026-12-03; Decoder 2026-12-12 re-coverage), the 86% analyst-judgment study (ledger 2026-10-27 agents-judgment-calls; VentureBeat + HN re-coverage), the OpenAI extended-Riemann-hypothesis math-proof reaction (ledger 2026-12-12 openai-math-dec12; Decoder commentary), Ideogram 4.6 Dev (ledger 2026-12-09; HF homepage re-surface), and Inkling 2 Mini (ledger 2026-11-20; Unsloth docs HN post). **0 repeat "just missed" footnotes** — both footnoted events (Tracebit, WSJ Chen) are new to the ledger.
- **Out-of-window skips (not dedupe):** Meta PSIVal benchmark (blog 2026-12-11), Anthropic 490,074-interview survey (Institute 2026-12-10), Nanbeige4.3-3B (release 2026-12-09; MLQ 2026-12-13 re-report), Physics Today theoretical-physics capabilities (2026-12-10), HF "State of Open Source: Fall 2026" (published 2026-11-30 / 2026-12-04), Codex Persistent Mode detail + Andon Labs business-test + Stanford agent-team-management analysis (Decoder 2026-12-12/13; underlying events pre-window), Nvidia Nanolize (arXiv/GitHub 2026-12-05/07; Decoder 2026-12-13 re-report), WSJ Math 55 (~06:30 EST 2026-12-13), Amazon Java→Rust (The Information ~2026-12-09/12), Guardian AI-hikers-stranded (HN 12:00:59 EST, 59s past window).
- **07:00 fire gap:** No `## 2026-12-13 07:00` ledger heading exists. The WSJ Chen Jining report (broke ~01:28 EST Dec 13) fell inside that fire's window but was not ledgered — either the fire ran with zero items or did not run. Not chased (good-enough rule).
- **Reddit down:** r/LocalLLaMA `.rss` returned HTTP 404 and `.json` returned 403 (captcha wall) across multiple attempts — community lane limited to the HN river this run (logged as a coverage gap per the reddit-reading skill rather than mirror-hunted).
- **Dead ends / date-check:** Anthropic newsroom items confirmed out-of-window on date check (Singapore office 2026-10-14, Cyber Mission 2026-10-08, Frontier Academy 2026-10-02); the listing's "December 13" heading was a JS-render artifact, not an in-window announcement.