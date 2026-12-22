# AI News Briefing — December 22, 2026 (12:00 ET fire)

Window: 2026-12-22 07:00–12:00 EST (previous fire → now; America/New_York).

## TL;DR

- **Devin launches on iPhone and iPad:** Cognition's cloud coding agent can start sessions from a phone, request input by push notification, review and merge PRs, and support live voice sessions.
- **White House AI task force memo:** Politico obtained an 18-page memo mapping existing federal laws to AI-related unlawful conduct; it is an enforcement map, not a new law.
- **Update on previously reported LeaderboardCoup:** Vercel removed malicious skills.sh listings and blocked surge.sh sources; JFrog says the GitHub `-kit` repositories were removed too.
- **No new model weights or stable inference-engine GA verified in-window:** main-branch fixes landed in llama.cpp and SGLang; Aurora Linux beta and Things 3.26 MCP also shipped.

## Models and local inference

**AI agent complexity is pressuring startup margins**

Event date: December 22, 2026, 07:00 EST (Bloomberg timestamp 12:00 UTC).

Bloomberg reviewed documents showing Rogo's third-quarter gross margin at **-167%**. The company says more complex agent tasks increased compute consumption from providers including OpenAI, Anthropic and Alphabet. Techmeme's Bloomberg headline says Sierra, Harvey, Perplexity and Rogo had negative gross margins in 2026, with the first three now positive.

**Why it matters:** hosted inference cost can determine unit economics for agent-heavy products.

Sources:
- Bloomberg, “Tech’s Fast-Growing Startups Confront the Cost of AI-Powered Growth,” December 22, 2026, 12:00 UTC — https://www.bloomberg.com/news/articles/2026-12-22/anthropic-openai-costs-force-changes-at-tech-firms-like-perplexity-harvey
- Techmeme river, December 22, 2026, 11:55 AM ET snapshot — https://www.techmeme.com/river

**Also noted — Aurora Linux public beta for Apple silicon**

Event date: December 22, 2026, 10:15 EST (MacRumors 7:15 AM PST).

Aurora Silicon opened a public beta that installs Linux alongside macOS on M1–M6 Macs and the MacBook Neo. It offers six Linux options, Vulkan/OpenGL drivers and Neural Engine support; it is a beta with per-model hardware-support differences and a backup recommendation.

Sources:
- Aurora Silicon, “The Aurora Beta is here,” December 22, 2026 — https://aurorasilicon.org/blog/aurora-beta/
- MacRumors, “New Linux Beta Supports MacBook Neo and M6 Macs,” December 22, 2026, 7:15 AM PST — https://www.macrumors.com/2026/12/22/linux-beta-supports-macbook-neo-and-m6/

**Also noted — inference engine fixes**

- **llama.cpp #35559**, merged December 22 at 11:20:30 EST: `gguf-new-metadata` now rejects identical input and output files, including symlinks and hard links, preventing truncation of a GGUF model.
- **llama.cpp #35556**, merged December 22 at 11:01:24 EST: `general.license` metadata overrides are now honored during GGUF conversion.
- **SGLang #60529**, merged December 22 at 07:36:37 EST: hicache reclaims only the host-pool shortfall, fixing over-eviction that caused cache misses; the PR includes a 1-gpu-5090 test.

**Why it matters:** these are main-branch reliability fixes, not stable GA releases. They affect local-inference metadata correctness and cache behavior.

Sources:
- llama.cpp PR #35559, merged 2026-12-22 16:20:30 UTC — https://github.com/ggml-org/llama.cpp/pull/35559
- llama.cpp PR #35556, merged 2026-12-22 16:01:24 UTC — https://github.com/ggml-org/llama.cpp/pull/35556
- SGLang PR #60529, merged 2026-12-22 12:36:37 UTC — https://github.com/sgl-project/sglang/pull/60529

## Agent tools

**Devin launches on iPhone and iPad**

Event date: December 22, 2026, 11:41:50 EST (TechCrunch timestamp 16:41:50 UTC).

Cognition's Devin app leaves its waitlisted beta and launches on the App Store. Developers can start coding sessions from a phone, receive push notifications when input is needed, review and merge pull requests, and use live voice sessions. Devin runs in the cloud and continues working when the app is closed; an Android app is also in open testing. The app is free to download, with in-app Devin Pro at $25.99/month and Devin Max at $259.99/month.

**Why it matters:** this moves always-on coding agents to mobile oversight while keeping a human review step for PR merges.

Source:
- TechCrunch, “Cognition brings its AI coding agent Devin to iPhone and iPad,” December 22, 2026, 16:41:50 UTC — https://techcrunch.com/2026/12/22/cognition-brings-its-ai-coding-agent-devin-to-iphone-and-ipad/

**Update on previously reported: Vercel removes malicious skills.sh listings**

Event date: December 22, 2026, 11:32 EST (BleepingComputer); Vercel bulletin was submitted to HN at 07:35 EST; JFrog published a December 22 update.

Vercel removed surge.sh sources from the Hot and Trending lists and search results and blocked them from future indexing. JFrog's December 22 update says the GitHub `-kit` repositories were removed too; its latest count is about **10,000 malicious skills** across the two waves (3,778 surge.sh skills and 6,247 GitHub skills). The skills delivered a Windows infostealer, and security audits missed many of them.

**Why it matters:** skills.sh is a supply-chain vector for coding agents. Treat skills as code, inspect `SKILL.md` and source URLs, isolate affected machines, and rotate credentials. This is an update on previously reported `missed:leaderboardcoup-skills-sh` (December 21), not a new campaign.

Sources:
- Vercel, “Security bulletin: Malicious agent skills listed on skills.sh” — https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh
- JFrog, “LeaderboardCoup — Massive skills.sh campaign,” December 21 with December 22 update — https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/
- BleepingComputer, “Vercel removes 9,100 malicious AI skills stealing Windows credentials,” December 22, 2026, 11:32 AM EST — https://www.bleepingcomputer.com/news/security/vercel-removes-9-100-malicious-ai-skills-stealing-windows-credentials/

**Also noted — Things 3.26 adds MCP support**

Event date: December 22, 2026, 11:00 EST (MacRumors 8:00 AM PST).

Things 3.26 adds public-beta MCP support through two servers: a local Mac server with broad read/write/settings access and a cloud server for creating to-dos and projects on iPhone, iPad and web through ChatGPT, Claude or Grok. Connections are off by default and require manual setup. The local connection gives the AI provider full access to Things data and stores retrieved data in chat history; the cloud server is data-entry only and cannot read existing lists.

**Why it matters:** this is a practical agent integration with an explicit privacy tradeoff.

Sources:
- Cultured Code, “Hi There MCP,” December 22, 2026 — https://culturedcode.com/things/blog/2026/12/hi-there-mcp/
- MacRumors, “Things 3 Adds MCP Support on iPhone, iPad, and Mac,” December 22, 2026, 8:00 AM PST — https://www.macrumors.com/2026/12/22/things-3-adds-mcp-support-on-iphone-ipad-and-mac/

## AI security and governance

**White House AI task force memo maps existing laws to AI-related unlawful conduct**

Event date: December 22, 2026, 11:40 EST (Techmeme river; Politico article dated December 22).

Politico obtained an 18-page memo from the Super Intelligence Force to federal agency heads. It identifies existing criminal, civil and regulatory authorities across harms to children and families, financial crime, cyberattacks and critical infrastructure, and national security. It says designers or deployers can be held responsible when they cause unlawful conduct; the authorities are not exhaustive and use is case-dependent.

**Why it matters:** Politico calls it one of the first major indications that the administration may support guardrails despite President Trump's repeated insistence on no binding requirements for frontier labs. The memo is pre-decisional and does not itself create new law.

Sources:
- Politico, “Trump’s AI task force maps laws it could use to hold companies accountable for cybercrime,” December 22, 2026 — https://www.politico.com/news/2026/12/22/trump-ai-task-force-cybercrime-01224020
- DocumentCloud, “si-force-protecting-america,” page 1, contributed by POLITICO — https://embed.documentcloud.org/documents/29047854-si-force-protecting-america/
- Techmeme river, December 22, 2026, 11:55 AM ET snapshot — https://www.techmeme.com/river

## Just missed the window

- **Ivanti ITSM cloud incident (initial disclosure December 21):** Ivanti's status page first posted the incident on December 21 at 03:22 UTC. Its December 22 advisory update at 07:45 MT says credentials should be treated as compromised and hundreds of customers saw attempted exploitation; only one customer's ticket-data compromise was known. Because the incident predates this window, it is footnoted rather than counted as new. Sources: https://status.ivanticloud.com/incidents/7s1snlgcr914 and https://hub.ivanti.com/s/article/Ivanti-IT-Service-Management-Security-Incident
- **Vals hand-built model post (December 21):** Vals says 200 Codex agents using GPT-Ada built a 100M-parameter, 1,024-layer model in 73 hours without training; Loch Ericht scored 1.54 bits/byte on the final 5 MB of enwik8. The post is dated December 21; Techmeme's December 22 07:40 ET pickup does not make it new. Sources: https://www.vals.ai/research/hand-built-language-model and https://www.techmeme.com/river

## Coverage notes

- Verified **9 in-window items (8 new + 1 update)**, plus **2 missed footnotes**. **20 distinct candidate events** were suppressed by ledger dedupe, including 2 repeat missed footnotes.
- No new closed- or open-weight model release was verified in this window. Official Hugging Face org spot checks (Mistral, NVIDIA, Qwen, DeepSeek and Meta) showed `lastModified` touches to older models, not new `createdAt` releases. No stable GA inference-engine release was found in the repos checked; automated prereleases such as llama.cpp b13611 were excluded.
- Reddit's anonymous lane was unavailable (HTTP 404/429). HN Algolia was checked and used for the Vercel bulletin timestamp and re-coverage traps. Techmeme, BleepingComputer, TechCrunch, GitHub, Hugging Face and first-party pages were fetched.
- Excluded as old or re-covered events: Arc shutdown (announced October 22), the India CCI Muse complaint (filed the previous week), the crypto-war analysis (underlying NSA/lab actions December 2–11), and the Box support breach (incident dates December 12–15 in the quoted notice). Vals and Ivanti are footnoted above rather than counted as new.
