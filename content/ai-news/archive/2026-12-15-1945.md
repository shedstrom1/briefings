# AI News Briefing — Tuesday, December 15, 2026 (5:58 PM ET fire)

Window: 2026-12-15 14:16 → 17:58 EST (previous fire → this fire; fire time confirmed via now_et.py).

**TL;DR**
- Google released Gemini Decision 2, tying for #1 on Artificial Analysis' Decision Index (79, +13 points over Decision 1) with 120–170 ms end-to-end latency and $0.10/1M input + $0 output pricing.
- Anthropic published seven principles for laws requiring embedded independent evaluators at frontier AI companies — scoped to developers training above 10^25 FLOPs — and says a METR evaluation team is already embedded inside the company.
- OpenAI shipped Codex rust-v0.178.0 as a stable GA: opt-in Seatbelt protection for credential files, per-command proxy-credential revocation, and GPT-6.3 Astra added to the model catalogs.
- Evening engine wave: vLLM merged HiSparse NVFP4 QSA KV-cache support and ROCm MI355X prefill CUDA graphs; SGLang added DeepSeek-V4.1 computer-use cookbook guidance and a native GB300 runner.
- Just missed: OpenAI's runtime-adaptive GPT-6 Cyber NGINX RCE writeup (1:00 PM EST), SemiAnalysis' ~17x perf-per-watt Jalapeño benchmark (Dec 14), and Soniox's undated Omnio launch.

## Models and local inference

**Google releases Gemini Decision 2 — ties for #1 on the Artificial Analysis Decision Index** — December 15, 2026

Google DeepMind released Gemini Decision 2 five weeks after Decision 1, saying it is faster and improves multimodal and long-context accuracy. It scores 79 on Artificial Analysis' Decision Index (+13 points over its predecessor), tying for #1, with 120–170 ms end-to-end latency. Pricing is unchanged at $0.10 per 1M input tokens with $0 output tokens; the model natively handles text, image, audio, video, and PDF, and is available via the Gemini Decisions API in Google AI Studio plus a public preview in Gemini for business.

**Why it matters:** decision models — fast, cheap, multimodal models tuned for routing and choosing rather than open-ended generation — are a category Artificial Analysis only recently began indexing, and Google is treating it as a real product lane. Tying for #1 at 120–170 ms with zero output-token cost makes high-volume agentic decision loops (tool selection, state classification, routing) economically viable, and $0-output pricing effectively charges only for context.

Sources:
- Google — "Gemini Decision 2" (blog.google, December 15, 2026): https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/
- Artificial Analysis — Gemini Decision 2, Decision Index page (fetched): https://artificialanalysis.ai/decision-models/gemini-decision-2
- Techmeme river (fetched; 5:10 PM ET placement): https://www.techmeme.com/river

## AI security and governance

**Anthropic details seven principles for laws requiring embedded independent evaluators at frontier AI companies** — December 15, 2026

Anthropic published policy principles for embedding independent evaluators inside frontier AI companies, covering evaluator access, independence, public reporting, and government action. The framework scopes to the largest developers and models trained with more than 10^25 FLOPs, asks policymakers to pass such laws in 2027, and notes Anthropic has already embedded a METR evaluation team. Evaluators would get access comparable to internal safety staff and could publish findings shared with governments that could act on them.

**Why it matters:** this is a vendor drafting the statutory template for third-party AI evaluation — moving from voluntary safety commitments to embedded, government-escalatable oversight. The METR precedent gives "embedded evaluator" operational meaning, and the 10^25 FLOP threshold draws a computable compliance line. If states adopt the seven principles in 2027, every frontier lab above the threshold hosts independent evaluators with publish rights.

Sources:
- Anthropic — "Policy principles for embedding independent evaluators in frontier AI companies" (anthropic.com, December 15, 2026): https://www.anthropic.com/news/policy-principles-embedded-evaluators
- Techmeme river (fetched; 5:40 PM ET placement): https://www.techmeme.com/river
- Coverage also surfaced at The Circuitry, Cellcog, Unite.AI, and letsdatascience.com (search-returned corroborations).

## Agent tools

**OpenAI ships Codex rust-v0.178.0 as a stable GA** — December 15, 2026, 5:13 PM EST

OpenAI published rust-v0.178.0 as a non-prerelease release at 5:13 PM EST (22:13:51Z UTC), finalizing the 0.178 line that has been shipping alphas since December 12. The release notes enumerate dozens of changes; the ones that matter for agent operators: opt-in Seatbelt protection for credential files (#67262), per-command revocation for proxy file credentials (#67306), GPT-6.3 Astra added to the model catalogs (#67276), a /persistent toggle in the TUI (#67312), a sandboxed V8 Code Mode host built with Bazel (#67412), and Guardian history now excluding parent reasoning ciphertext (#67347).

**Why it matters:** credential-file sandboxing with per-command revocation is real hardening for coding agents that run with live credentials — it shrinks the blast radius of a compromised or prompt-injected session. Astra appearing in the catalogs means the CLI can route to OpenAI's current flagship without a custom endpoint.

Sources:
- GitHub — openai/codex release rust-v0.178.0 (published 2026-12-15T22:13:51Z, fetched via GitHub API): https://github.com/openai/codex/releases/tag/rust-v0.178.0

## Also noted

- **Microsoft Copilot passes 80M weekly commercial users.** A Microsoft EVP (Jacob Andreou) told staff Tuesday that Copilot now has 80M+ weekly commercial users across paid and free tiers, more than double the figure from a year ago; Bloomberg explicitly notes this is not a paid-seat count. (Bloomberg/Brody Ford, December 15, 2026, 3:50 PM ET via Techmeme river; https://www.bloomberg.com/news/articles/2026-12-15/microsoft-s-ai-copilot-passes-80-million-active-weekly-users — paywalled; a marketscreener secondary 404'd.)

- **Evening engine wave (local-inference software).** vLLM merged 12 PRs in-window, headlined by HiSparse support with the NVFP4 QSA KV cache for Qwen4Exp (#74707) and a HiSparse sparse-attention recipe "sized per GPU for the full context" (#74702), Qwen3.8-Flash-Next ROCm prefill CUDA graphs to 16,384 tokens on MI355X (#72942), and Llama 4 multimodal device-normalize (#73302). SGLang merged 6 new in-window PRs: DeepSeek-V4.1 computer-use cookbook + per-checkpoint sampling (#58544), a native non-root GB300 runner (#55503), plus CI/docker housekeeping; (#58301 ergo mxfp4 gfx950 and #58364 dspark SWA verify were already reported in the 2:16 PM fire's sweep — deduped). llama.cpp had zero merges in-window (latest merge #34737 landed 1:41 PM EST, pre-window, and was reported in the 2:16 PM sweep); four CI prereleases (b13346, b13350, b13355, b13356, 4:40–5:43 PM EST) are excluded per convention. Ollama quiet (latest v0.40.23-rc0, Dec 14, pre-window).

The MI355X/GB300 merges widen server-class hardware support rather than local rigs.

## Just missed the window

- **OpenAI — "Dynamic Weird Machine Programming" (GPT-6 Cyber NGINX RCE).** GPT-6 Cyber achieved code execution in every trial where conventional hardcoded exploits failed, driving the NGINX HTTP/2 heap overflow CVE-2026-123007 (found by Ikotas Labs using Codex; patched in NGINX Open Source 1.31.9/1.30.7) with a payload it rewrote at runtime from disclosed heap memory and NGINX source, on a busy Rocky Linux server with and without AVX-512. The post went out at 6:00 PM UTC (1:00 PM EST), before the window opened; OpenAI's ~5:18 PM EST tweet is amplification, not disclosure. (openai.com/index/dynamic-weird-machine-programming/, fetched; page header says Dec 10, body says Dec 15 — AICoder pins 18:00 UTC.)

The SemiAnalysis post is dated Dec 14; Techmeme curated it at 6:05 PM ET, seven minutes past the window close. (inferencex.semianalysis.com/news/2026-12-14-agentx-jalapeno-muse-spark, fetched.)

- **Soniox launches Omnio, a real-time "interaction model."** Fuses speech, text, screen content, and app state into one continuous full-duplex stream with tool use, in 60+ languages at $0.04 per connected minute, handling reasoning and orchestration without an external LLM. The blog post carries no timestamp ("Today we're launching") and its HN submission landed at 5:58:02 PM EST — two seconds past the window close. Unanchorable, so dropped as an item. (soniox.com/blog/introducing-soniox-omnio, fetched.)

## Coverage notes

- **Verified this fire:** 3 new items (Gemini Decision 2; Anthropic embedded-evaluator principles; Codex rust-v0.178.0 GA) + 2 also-noted sweeps (Copilot 80M; engine wave) = 5 report units, plus 3 "just missed" footnotes.
- **Ledger dedupe:** 9 candidates suppressed as already reported — Nemotron 3.5 Decision GA update, SKALA joint disclosure, Trump G20 remarks, Lyria 4, Gemini computer-use free rollout, and Goodfire $200M (all reported in the 2:16 PM fire), plus NYT–Google AI licensing, Irregular $200M, and Aurascape $55M (previously missed-footnoted). Two engine PRs (#58301, #58364) deduped within the sweep.
- **Dead ends and limitations:** Reddit .rss endpoints returned HTTP 404 on every attempt (LocalLLaMA river + search) — community lane down this fire per the two-strike rule. HN Algolia's created_i numeric filter returned 0 hits, so the HN river was walked unfiltered with manual timestamp reads; in-window HN coverage is therefore thin. The Bloomberg Copilot article is paywalled (cited via URL date + Techmeme placement); a marketscreener secondary 404'd. The dnyuz copy of a Pentagon "$50B AI capacity" story returned no relevant content. Non-AI in-window river items (hotd0g iOS zero-day, Coinbase stock perps) were reviewed and set aside as out of scope.
No verifiable new open-weight releases this window.