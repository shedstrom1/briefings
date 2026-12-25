# AI News Briefing — December 25, 2026, 17:00 ET

Window: 2026-12-25 12:00–17:00 EST (previous fire → current fire; 17:00–22:00 UTC).

## TL;DR
- Minico M1.1 is a 354M-parameter public-weight update with GGUF, MLX and ONNX/WebGPU variants, aimed at small local and edge inference deployments.
- Software Factory v0.3.0 adds a no-key scripted-agent demo, command/diff guardrails and CI exit codes; v0.3.1 adds release-tag and citation metadata.
- SixanAI Fast 1.1 is an Apache-2.0 Gemma 4 E2B merge with a 3.43 GB Q4_K_M GGUF and an Ollama Modelfile.
- Atlas Library v1.4.9 updates on-device AI, offline Wikipedia search and warmed-model startup on Apple devices.
- LFM3-1.7B-AppSec-v2 is an experimental 1.73B local AppSec model, but its own card reports an 86.4% false-positive rate.

## Models and local inference

**Minico M1.1: 354M-parameter public-weight update with GGUF, MLX and ONNX**
Event date: 2026-12-25 16:40:13 EST (21:40:13 UTC).
Mincofficial released Minico M1.1, a fine-tune of Minico M1 1105 built on LiquidAI LFM2.5-350M. Public weights are under the LFM Open License v1.0, with GGUF, MLX and ONNX/WebGPU variants published inside the window. The card reports GSM8K 45.0 with thinking off versus 37.8 for M1 1105, MATH-500 25.0 with thinking on versus 13.5, and IFEval 72.8 versus 61.5; it also warns that thinking-on replies can fail to finish and that tool results regressed to 28/31 from 31/31.
Commercial use needs a license review because the LFM license has a revenue threshold.
Source: Hugging Face model card, created 2026-12-25 21:40:13 UTC (16:40:13 EST) — https://huggingface.co/Mincofficial/Minico-M1.1
Source: Hugging Face model API, createdAt 2026-12-25T21:40:13Z — https://huggingface.co/api/models/Mincofficial/Minico-M1.1
Source: GGUF repository API, createdAt 2026-12-25T21:41:32Z (16:41:32 EST) — https://huggingface.co/api/models/Mincofficial/Minico-M1.1-GGUF

**SixanAI Fast 1.1: 3.43 GB GGUF local-model update**
Event date: 2026-12-25 14:30:09 EST (19:30:09 UTC).
SixanAI released Fast 1.1, an Apache-2.0 linear merge (alpha 0.85) of SixanAI Fast 1 with google/gemma-4-E2B-it. The card reports IFEval prompt-strict 70.61 versus 63.77 for Fast 1, but GSM8K 67.93 versus 68.01 and MMLU 40.89 versus 44.14, so the update is not a uniform quality gain. It ships a 3.43 GB Q4_K_M GGUF, a 10.25 GB BF16 model and an Ollama Modelfile.
Source: Hugging Face model card, dated 2026-12-25 — https://huggingface.co/SixanAI/SixanAI-Fast-1.1
Source: Hugging Face model API, createdAt 2026-12-25T19:30:09Z (14:30:09 EST) — https://huggingface.co/api/models/SixanAI/SixanAI-Fast-1.1?expand[]=createdAt

**Atlas Library v1.4.9: on-device AI and offline Wikipedia update**
Event date: 2026-12-25 15:26:28 EST (20:26:28 UTC).
Apple's App Store lookup API shows Atlas Library v1.4.9 released at 20:26:28 UTC. The update improves on-device voice selection, browsing, warmed-model startup and Gemma model management. Atlas supports offline Wikipedia search (up to one million articles), Apple's on-device model or an optional Gemma 4 model, and local calculations without an account.
Source: Apple iTunes Lookup API, currentVersionReleaseDate 2026-12-25T20:26:28Z — https://itunes.apple.com/lookup?id=6849308820&country=at
Source: App Store page, version 1.4.9 — https://apps.apple.com/at/app/atlas-library/id6849308820
Source: Hacker News item 51054102, submitted 2026-12-25 21:23:34 UTC (16:23:34 EST) — https://news.ycombinator.com/item?id=51054102

## Agent tools

**Software Factory v0.3.0/v0.3.1: no-key agent demo and safer CI defaults**
Event dates: v0.3.0 at 2026-12-25 15:26:21 EST (20:26:21 UTC); v0.3.1 at 16:34:39 EST (21:34:39 UTC).
Software Factory v0.3.0 is described as the first end-to-end tested release of the Claude software-factory. It adds `factory init`, `doctor`, `demo`, `run`, `add`, `status`, `report` and `pr-body`, a no-key scripted-agent demo, a GitHub Action and Dockerfile, a shell-command guard (42/44 unsafe calls blocked versus 15/26 before, with 34/34 normal calls allowed), a diff gate and CI exit codes. The release reports 92 tests and six CI jobs plus a 100-feature scripted scale run, but explicitly publishes no live-model result. v0.3.1 is a documentation/citation patch that points install instructions at release tags and adds ORCID/Zenodo metadata; 93 tests pass.
Why it matters: The no-key demo and guardrails make agent orchestration easier to evaluate safely, but live-model efficacy remains unverified.
Source: GitHub release v0.3.0, published 2026-12-25T20:26:21Z — https://github.com/itguruhaseeb/software-factory/releases/tag/v0.3.0
Source: GitHub release v0.3.1, published 2026-12-25T21:34:39Z — https://github.com/itguruhaseeb/software-factory/releases/tag/v0.3.1
Source: Zenodo record for v0.3.1, published December 25, 2026 — https://doi.org/10.5281/zenodo.25641571
Source: Hacker News item 51053628, submitted 2026-12-25 20:38:47 UTC (15:38:47 EST) — https://news.ycombinator.com/item?id=51053628

## AI security and governance

**LFM3-1.7B-AppSec-v2: experimental local AppSec model with a high false-positive rate**
Event date: 2026-12-25 13:40:21 EST (18:40:21 UTC).
Hugme06 released an experimental 1.73B-parameter AppSec/code-auditing fine-tune of LiquidAI LFM3-1.7B-Base, with Q4_0, Q4_K_M and Q8_0 GGUF files and a 256K context window under the LFM Open License v1.0. The card claims 86.4% vulnerability recall, 91.2% structured-JSON compliance, 100% unsafe-attack refusal and 100% prompt-injection resistance, but also reports an 86.4% false-positive rate on the PrimeVul paired test and CWE mislabeling. It explicitly recommends high-recall first-pass triage rather than automated blocking.
Why it matters: A small local security model could be useful for private code review, but the self-reported metrics and high false-positive rate make it unsuitable as an automated security gate without independent evaluation.
Source: Hugging Face model card, created 2026-12-25T18:40:21Z (13:40:21 EST) — https://huggingface.co/Hugme06/LFM3-1.7B-AppSec-v2-GGUF
Source: Hugging Face model API, createdAt 2026-12-25T18:40:21Z — https://huggingface.co/api/models/Hugme06/LFM3-1.7B-AppSec-v2-GGUF

## Coverage notes
- Verified count: 5 events (4 model/app releases and 1 agent-tool release line; Software Factory v0.3.0 and v0.3.1 are counted once).
- Ledger dedupe: 8 candidates suppressed as already reported — vLLM v0.36.0, PaperCut NG/MF AI-assisted zero-day, Singapore NHG Health breach, South Korea customs AI hack, Meta Dutch smart-glasses ban, Wu Yonghui ByteDance exit, S.6088 Trump signing, and the related export-controls re-coverage. No repeat “Just missed the window” footnotes.
- Window exclusions: Ling 3.3 Flash base (created December 24), LongTail-TTS (December 23), PixRenderer (paper December 24), Cloudflare TEPD (December 23), Rogue v0.1.1 (December 24), FlowReplay v0.1.0 (00:58 UTC), Jev 1.16 (December 16), and V-AI GGUF (10:34 EST) were excluded because the underlying event predates the window. Adminer GHSA-ppcf-545x-q33p was published at 10:24:24 UTC (05:24:24 EST), and the Anacron item at 10:21 AM EST, so both are outside the window.
- Coverage limitations: Reddit's anonymous feed returned HTTP 404; HN, GitHub, Hugging Face, App Store and the other indexes were used instead. No independent outlet evaluation was found for the three Hugging Face-only model releases; their benchmark claims are self-reported. CISA had no new advisory after December 23, and the GitHub global-advisories index had no in-window AI-specific item.
