# AI News Briefing — December 26, 2026 (12:00 ET)

Window: 2026-12-26 07:00–12:00 EST (12:00–17:00 UTC), previous fire → now.

- No lead stories this window: 2 minor verified items, both agent/MCP tooling; no new model releases or local-inference hardware/software items verified.
- Factorium published a 100-package npm MCP supply-chain snapshot at 10:00 ET, flagging advisories, dependency-tree issues, provenance and install scripts; it is reference data, not an independent audit.
- DataScience+ published an R MCP server for NHANES at 11:56 ET, showing local, survey-weighted tool calls that return aggregates rather than row-level data.

## Models and local inference

No verified new model releases or local-inference hardware/software items in this window after event-date and ledger checks.

## Agent tools

**Also noted — A simple MCP server in R: asking an AI assistant about NHANES data**  
Event date: 2026-12-26 11:56:04 EST (16:56:04 UTC).

DataScience+ published a tutorial for a small MCP server in R with one tool, `nhanes_prevalence`, using NHANES August 2021–August 2023 data. It wraps an R function with `ellmer::tool()` and `mcptools::mcp_server()`, so Claude Code or Claude Desktop can call survey-weighted estimates with confidence intervals. The article shows the assistant answering overall and by age group while keeping 6,337 participant records local; only aggregated JSON results leave the machine.

**Why it matters:** This is a minimal local-first MCP pattern for sensitive data: return summaries, not rows, and put the metric definition in the tool description so the assistant cannot silently change the answer.

**Local inference:** Runs locally with R and an AI assistant; no model weights or GPU are required.

Source: DataScience+, “A simple MCP server in R: asking an AI assistant about NHANES data,” published 2026-12-26 16:56:04 UTC — https://datascienceplus.com/a-simple-mcp-server-in-r-asking-an-ai-assistant-about-nhanes-data/  
Community: HN item 51063497, submitted 2026-12-26 16:59:42 UTC — https://news.ycombinator.com/item?id=51063497

## AI security and governance

**Also noted — Factorium MCP Supply Chain Check: 100 npm MCP servers snapshot**  
Event date: 2026-12-26 10:00:22 EST (15:00:22 UTC; snapshot generated 14:59:10 UTC).

Factorium published public registry facts for the 100 most-downloaded npm-distributed MCP servers: exact-version advisories, dependency-tree audit results, SLSA provenance, install scripts, maintainers, licenses and signed attestations. The page explicitly says it is not a security certification or independent audit; it does not execute packages or test runtime behavior. For example, `@wonderwhy-er/desktop-commander @0.3.9` is listed with 5 dependency-tree advisories (4 high, 1 moderate) and a `postinstall` script.

**Why it matters:** It gives agent developers a quick way to spot packages with known advisories, missing provenance or install scripts before connecting them to agents. Treat the flags as leads for manual review, not proof of compromise.

**Local inference:** Relevant to securing local agent toolchains; no model weights are involved.

Source: Factorium, “MCP Supply Chain Check,” snapshot generated 2026-12-26T14:59:10.841Z, attestations published 2026-12-26T15:00:22.083Z — https://factorium.network/mcp-check  
Community: HN item 51062617, submitted 2026-12-26 16:03:37 UTC — https://news.ycombinator.com/item?id=51062617

## Just missed the window

**InclusionAI Ling-3.3-flash open weights — Dec 25, 17:58 ET (missed footnote; not counted as new).**  
InclusionAI released Ling-3.3-flash under the MIT license: a 560B-parameter hybrid-linear MoE with 25B active parameters, 1M-token context and text/image/video input. The model card reports AA Intelligence Index 41, Terminal-Bench-Science 39.0%, AutomationBench-AA 78.7 and AA-Omniscience hallucinations down to 20.8%.

Source: AI Weekly, published 2026-12-25 22:58 UTC — https://aiweekly.co/alerts/inclusionais-ling-33-flash-560b-moe-25b-active-1m-context  
Primary: Hugging Face model card, dated 2026-12-25 — https://huggingface.co/inclusionAI/Ling-3.3-flash

## Coverage notes

- Verified new items: **2** (both also-noted; **0 lead stories**). Missed-window footnotes: **1** (not counted as new). Ledger-deduped candidates suppressed: **9**, including repeat missed footnotes: Trace Act, the Science medical-advice study, Epoch laptop open models, LeaderboardCoup skills.sh, China NDA data rules, YouGov AI-distrust poll, Korea Customs AI hack, FaceStealer update and Opus protein-data removal.
- Reddit anonymous Atom endpoints returned 404/429; no Reddit items were verified. HN Algolia was used for community discovery with narrow time windows.
Tom’s Hardware’s macOS 27 on Raspberry Pi 5 and Nvidia GPU-sharing-driver items had unresolved canonical URLs (404/search misses).
- ABS Core v6.2.0 docs show 2026-12-26 but no time; changelog/releases URLs returned 404, so an in-window release could not be confirmed. RedactZero and AlderKiln Env Vault store pages lacked exact in-window update timestamps. CNN’s China arts-degrees article was date-only and CNN RSS failed; Newscompass’s robots.txt study was blocked; Japan Today’s AI-toys page returned no content.
- CISA’s advisories index had no new items in this window (latest Dec 23); SecurityWeek’s homepage was latest Dec 25. GitHub releases showed no stable GA in-window for llama.cpp, vLLM, SGLang, Ollama, OpenClaw, Codex, ComfyUI or Pydantic AI. OpenCode had only prerelease `cli-rs-v0.1.0-preview.10` at 12:11 UTC, excluded as a prerelease.
