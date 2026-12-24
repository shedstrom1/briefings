# AI News Briefing — 2026-12-24 12:01 ET

Window: 2026-12-24 07:00–12:01 EST (previous scheduled fire 07:00 → helper now 12:01; scheduled 12:00 fire).

## TL;DR
- **Dutch court orders Meta to halt smart-glasses sales in the Netherlands and bar use of Dutch residents' recordings to train AI models.** Fines are €100,000/day from January 18, capped at €10 million; Meta says it will appeal.
- **OpenClaw v2026.12.20 ships:** 156 pull requests, 15 direct commits and 67 contributors, with chat-recovery, Telegram attachment, update and memory-search fixes plus security/privacy hardening and local Ollama fixes.
- **EdgeForager v0.3.0:** a self-hosted market-research agent adds prediction-market watch and guided setup for Linux, macOS and Windows, with local or hosted model choice.
- **ByteDance Seed head Wu Yonghui is leaving** after CEO Liang Rubo took over Seed; ByteDance has not officially announced the departure.
- **OpenNöe launches a hosted MCP project-memory service** for sharing decisions, results, to-dos and handoffs across AI apps.

## AI security and governance

**Dutch court orders Meta to halt smart-glasses sales in the Netherlands**
Event date: 2026-12-24 morning (Reuters river 07:05 EST; AP 07:30 EST; Bloomberg 07:47 EST).

A Dutch court ordered Meta to immediately halt sales of its smart glasses in the Netherlands, ruling that the devices posed an unacceptable privacy threat by enabling widespread covert filming. The court also barred Meta from processing recordings of people living in the Netherlands or using them to train AI models. Non-compliance fines are €100,000 per day starting January 18, capped at €10 million; Meta says it fundamentally disagrees and will appeal.

**Why it matters:** This is a direct AI-governance constraint on training data and a potential precedent for camera-equipped wearables across Europe. It also shows privacy enforcement can reach model-training pipelines, not just device sales.

Source: Reuters, “Meta ordered to halt sales of smart glasses in the Netherlands,” 2026-12-24 (Techmeme river 07:05 EST; article updated later), https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/  
Source: Associated Press via CTV News, “Dutch court bans sales of Meta glasses in the Netherlands, citing privacy concerns,” published 2026-12-24 07:30 EST, https://www.ctvnews.ca/world/article/dutch-court-bans-sales-of-meta-glasses-in-the-netherlands-citing-privacy-concerns/  
Source: Bloomberg, “Meta Smart Glasses Banned in Netherlands Over Privacy Concerns,” 2026-12-24 12:47 UTC (07:47 EST; updated 16:12 UTC), https://www.bloomberg.com/news/articles/2026-12-24/meta-smart-glasses-banned-in-netherlands-over-privacy-concerns-my1k4dgu

## Agent tools

**OpenClaw v2026.12.20 — stable release with recovery, memory and security fixes**
Event date: 2026-12-24 08:03 EST (GitHub published_at 13:03:28 UTC).

OpenClaw's patch release includes 156 pull requests, 15 direct commits and 67 contributors. It improves chat recovery after interruptions, Telegram attachment delivery, updates and memory search; security/privacy changes preserve tool restrictions across chats, stop delegated work when access is lost, and tighten shell approvals and package-source handling. It also fixes local Ollama chats when no API key is configured in settings and keeps local models with single-dot hostnames in the local model list.

**Why it matters:** This is a substantial stable agent-framework release, not a CI prerelease. The recovery and permission fixes matter for long-running agents, while the Ollama changes are directly relevant to local inference setups.

Source: OpenClaw, “v2026.12.20,” published 2026-12-24 13:03:28 UTC (08:03 EST), https://github.com/openclaw/openclaw/releases/tag/v2026.12.20 and https://api.github.com/repos/openclaw/openclaw/releases/tags/v2026.12.20  
Source: OpenClaw release notes, “OpenClaw v2026.12.20,” https://docs.openclaw.ai/releases/2026.12.20  
Source: npm, “openclaw 2026.12.20,” https://www.npmjs.com/package/openclaw/v/2026.12.20

**Also noted — EdgeForager v0.3.0 adds prediction-market watch and guided setup**
Event date: 2026-12-24 10:02 EST (GitHub published_at 15:02:02 UTC).

EdgeForager, a free open-source market-research agent, adds a watch that checks Polymarket and Kalshi contracts every ten minutes and flags relative YES-price moves over 15% when liquidity conditions are met. The guided installer supports Linux, macOS and Windows and recommends a local or hosted model; scheduled research can use NVIDIA OpenShell, while the tool explicitly places no trades and holds no signing keys.

**Why it matters:** It combines self-hosted agent tooling with local-model support and independent verification, but the watch makes many public requests and hosted analysis can incur charges.

Source: GitHub, “EdgeForager v0.3.0 — Prediction market watch and guided desktop setup,” published 2026-12-24 15:02:02 UTC (10:02 EST), https://github.com/weijianzhg/edgeforager/releases/tag/v0.3.0  
Source: HN, “Show HN: EdgeForager is a free open-source AI agent for market research,” submitted 2026-12-24 15:29 UTC (10:29 EST), https://news.ycombinator.com/item?id=51038833

**Also noted — OpenNöe launches hosted MCP project memory**
Event date: 2026-12-24 07:40 EST (HN submission 12:40:07 UTC).

OpenNöe is a free hosted MCP server for storing decisions, results, events, facts, to-dos and handoffs so ChatGPT, Claude, Codex, Cursor and other MCP apps can read and write the same project records. It supports versioned replacements and one-call resume, but it is a pilot hosted in Seoul, with semantic-search text sent to an outside provider and source code not yet published.

**Why it matters:** Shared memory can reduce context loss across agent apps, but the hosted pilot's data location, outside-provider processing and lack of source code are important privacy and reliability caveats.

Source: HN, “Show HN: OpenNöe – A memory layer for all MCP agents and AI-native teams,” submitted 2026-12-24 12:40:07 UTC (07:40 EST), https://news.ycombinator.com/item?id=51036833  
Source: OpenNöe, “Project memory that people and AI agents read together,” https://opennoe.com/

## Models and local inference

**ByteDance Seed head Wu Yonghui leaving after CEO takes over Seed**
Event date: 2026-12-24 08:03 EST (The Information; AI Weekly 08:58 EST).

Wu Yonghui told staff he is leaving ByteDance for “personal reasons,” roughly two weeks after CEO Liang Rubo took direct control of the Seed AI lab. Wu had led Seed since February 2025 and previously worked at Google DeepMind; ByteDance has not officially announced the departure or said what he will do next.

**Why it matters:** The exit is the most senior Seed departure publicly tied to the December restructuring and adds uncertainty around leadership of one of China's major model labs.

Source: AI Weekly, “Wu Yonghui to leave ByteDance weeks after Seed AI handover,” published 2026-12-24 13:58 UTC (08:58 EST), https://aiweekly.co/alerts/wu-yonghui-to-leave-bytedance-weeks-after-seed-ai-handover  
Source: The Information, “ByteDance's Former AI Head to Leave Company,” 2026-12-24 05:03 PST (08:03 EST; original paywalled), https://www.theinformation.com/articles/bytedances-former-ai-head-leave-company  
Source: BigGo Finance, “ByteDance AI Chief Wu Yonghui Tells Staff He Is Leaving, Two Weeks After Stepping Down as Seed Head,” 2026-12-24 (syndicated corroboration), https://finance.biggo.com/news/bc7df125-d604-4521-b57b-89606a2610c0

## Coverage notes
- Verified in-window items: **5** (5 new; 0 material updates). No new closed- or open-weight model release was verified in this window after ledger dedupe.
- Ledger dedupe: **13 unique candidates suppressed as already reported**, including the repeat Epoch laptop-open-models missed footnote: Loyal Puli 1.5; SenseNova Decision 4B community GGUF; Agent-Venus 35B imatrix GGUF and NVFP4; QCon agent guardrails; EIM-1; Microsoft AOF; PaperCut; InfraTrust Pulse; open-source AI coalition in Washington; Redwood/METR critique; Sam Altman federal AI agency principles; Epoch laptop open models.
- Discovery spanned Techmeme, Reuters, Bloomberg, AP/CTV, The Information/AI Weekly/BigGo, GitHub, HN Algolia, BleepingComputer, The Register and Hugging Face.
- Dead ends and limits: Reddit anonymous search and subreddit fallback returned HTTP 404. Stylus's primary site was blocked, so its HN launch was not counted. Freefall for Windows v0.4.0-beta.1 was published at 03:34 EST, before the window. Hy4.1 Flash, GLM-5.4 and SenseNova Q8/Q4 artifacts were earlier events; Loyal Puli and Agent-Venus artifacts were already in the ledger. No stable GA release for vLLM, SGLang, Ollama or ComfyUI was verified in-window; llama.cpp b13693 was a CI prerelease. The Information original was paywalled, so AI Weekly and BigGo supplied the readable corroboration.
