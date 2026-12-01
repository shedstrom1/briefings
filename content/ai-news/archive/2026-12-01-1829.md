# AI News Briefing — Amazon Ergo Opens the Weight Front, AWS–OpenAI Deepen Their Tie

**Window:** 2026-12-01 12:00 EST → 2026-12-01 17:01 EST (previous fire → now). New-items-only; every item below was first disclosed inside this window and is not in the reported ledger.

**TL;DR**
- **Amazon shipped Ergo**, its first open-weight frontier model — a 1.1T-parameter MoE (55B active) for agentic coding — and paired it with a new SRAM inference chip, Trainium3SR, that Amazon claims pushes it to 2,200 output tok/s.
- **AWS and OpenAI expanded their partnership at re:Invent**: GPT-6 Cyber models via Daybreak on Bedrock, up to $25M in credits for vulnerability work, and the first jointly staffed forward-deployed engineering program inside customer environments.
- **Meta put Muse Charm on sale** at $299 with a year of Verizon 5G — a dedicated pendant for its Muse personal agent, and a bet that consumers want agent hardware beyond phones and glasses.
- **Agent-sandbox security took a hit**: Docker Sandboxes leaked AI provider keys via malicious kit updates (CVE-2026-136998, 13 services affected), and the UK confirmed its DWP breach was "enabled by AI tools."
- On the local-inference front, **llama.cpp landed an afternoon wave** of model and kernel commits; no versioned vLLM/Ollama/SGLang release shipped in-window.

## Models and local inference

**Amazon Ergo: a 1.1T open-weight agentic model, plus the Trainium3SR chip to run it fast**
Event date: 2026-12-01 (re:Invent, announced ~12:35–12:45 PM EST).

Amazon's Frontier Model Research unit released Ergo, a mixture-of-experts reasoning model with 1.1 trillion total parameters and 55 billion active per token, built for software engineering and long-horizon agent work. It is fully open-weight under the Amazon Ergo Open-Weights License (free, commercial use allowed under an acceptable-use policy) and is downloadable from Hugging Face, with serving recipes for SGLang and vLLM. On Bedrock it runs at over 400 output tok/s on Trainium3 at $1/$3 per million input/output tokens; a "turbo mode" pairing Trainium3 with the new SRAM-based Trainium3SR chip reaches 2,200 tok/s (limited preview). Amazon says Ergo leads all U.S. open-weight models on seven coding benchmarks and averages 14.3 minutes / $1.41 per task on its AI SWE eval — ~50% faster than Kimi K3.1 Pro at ~10% lower cost. DeSantis told WIRED Ergo was built without distilling from other models.

Why it matters: Amazon had no frontier open-weight offering — Nova never topped public leaderboards — and Ergo gives U.S. enterprises a domestic open-weight option as the government weighs curbs on Chinese models. The model–silicon co-design (chip teams and model teams co-located weekly under Peter DeSantis) is the real story: it is an argument that the fastest path to cheap agentic inference runs through custom silicon, not Nvidia GPUs.

Community quantization will be the path to any consumer-grade local run, and none was verified in-window.

Sources:
- "Introducing Amazon Ergo" — Amazon News, 2026-12-01 — https://www.aboutamazon.com/amazon-ergo
- "Amazon releases open-weight AI model as potential China crackdown looms" — CNBC, 2026-12-01 12:45 PM EST — https://www.cnbc.com/2026/12/01/aws-ergo-open-weight-ai-model.html
- "Amazon Says Its Open-Weight Ergo AI Model Is the 'Most Capable' to Date" — WIRED, 2026-12-01 12:35 PM — https://www.wired.com/story/amazon-says-its-open-weight-ergo-ai-model-is-the-most-capable-to-date/
- "Amazon releases its first open-weight model, Ergo, to protect enterprise 'exhaust'" — TechCrunch, 2026-12-01 — https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/
- "Amazon unveils new open-weight AI model, faster chip at annual conference" — Reuters, 2026-12-01 — https://www.reuters.com/business/retail-consumer/amazon-unveils-new-open-weight-ai-model-faster-chip-annual-conference-2026-12-01/

**Also noted — llama.cpp afternoon builds:** seven in-window commits (17:14–20:31 UTC / 1:14–4:31 PM ET) including `model: add clef-omni` (#33354), a Hexagon IQ2_XSS grid-gather optimization (#33407), CUDA MMVQ nwarps tuning for Pascal DP4A (#25479), and Jinja Unicode-whitespace support (#33461); prereleases b12903 (3:30 PM ET) and b12904 (4:13 PM ET) landed in-window. No versioned vLLM, Ollama or SGLang release shipped in the window (latest: vLLM v0.34.0 Nov 16, Ollama v0.40.20-rc0 Nov 28, SGLang v0.5.23 Nov 2). Source: GitHub commits/releases API — https://github.com/ggml-org/llama.cpp/commits/master

## Agent tools

**AWS and OpenAI expand their partnership: Daybreak cyber models on Bedrock, $25M in credits, joint deployment teams**
Event date: 2026-12-01 (GeekWire 1:03 PM EST; announced in the morning re:Invent keynote, PT).

AWS and OpenAI announced an expansion of their partnership with three concrete pieces. Eligible AWS customers can now access GPT-6 Cyber through Daybreak Red and GPT-6 Sol / Luna through Daybreak Blue on Bedrock; GPT-6.2 Cyber is coming soon, and Altman said OpenAI aims to ship future cyber models on Bedrock the same day. OpenAI is funding up to $25 million in AWS credits ($50,000 per eligible essential-services customer, expiring March 31, 2027) for teams to find and test software weaknesses. AWS Continuum is now integrated with Daybreak — code scanned in Codex is validated against the customer's AWS network paths and permissions before a patch is prioritized. The two are also jointly staffing forward-deployed engineers inside customer environments, the first cloud-provider/AI-lab pairing of its kind; JPMorgan Chase is already using the cyber models for red teaming.

Why it matters: this is agent tooling with a security spine — an end-to-end loop (Codex → Continuum → Daybreak → patch) that turns "an AI found a bug" into "a validated, prioritized fix in the customer's own environment." It also deepens the AWS–OpenAI relationship (Altman on stage with Garman) while Amazon ships its own open-weight model, a deliberate multi-model hedge.

Sources:
- "Sam Altman makes AWS cameo as Amazon and OpenAI expand cybersecurity partnership" — GeekWire, 2026-12-01 1:03 PM EST — https://www.geekwire.com/2026/sam-altman-makes-aws-cameo-as-amazon-and-openai-expand-cybersecurity-partnership/
- "OpenAI and AWS expand partnership at re:Invent" — OpenAI, 2026-12-01 — https://openai.com/index/openai-aws-reinvent-2026/
- "AWS and OpenAI collaborate to help customers build and scale AI apps" — SiliconANGLE, 2026-12-01 — https://siliconangle.com/2026/12/01/aws-and-openai-collaborate-to-help-customers-build-and-scale-ai-apps/
- "AWS and OpenAI partner to help enterprises secure, build, and scale AI" — Amazon News, 2026-12-01 — https://www.aboutamazon.com/news/aws/aws-openai-partnership-enterprise-ai

**Meta's Muse Charm goes on sale at $299**
Event date: 2026-12-01 (CNBC 12:42 PM EST; TechCrunch 12:11 PM PST / 3:11 PM ET).

Meta put its Muse Charm pendant — first revealed at Connect in September — on sale for $299, bundled with a year of free Verizon 5G in the U.S., orderable through the Muse app or by asking the assistant, with in-store availability as early as Thursday. The stopwatch-sized device pairs with the Muse consumer agent (10M+ monthly active users, per Meta) for notes, reminders and task execution; it has a 2-inch OLED, front 5MP / rear 9MP cameras, a fingerprint sensor, and up to 24-hour battery, with mic and camera that are not always-on. Zuckerberg announced availability on Threads Tuesday.

Why it matters: it is the first dedicated consumer device built for a general-purpose personal agent — a test of whether agent interfaces work as hardware rather than an app, and Meta's latest attempt to route around Apple/Google app-store gatekeepers. Early AI pendants (Humane Pin, Friend) flopped, and Muse's shopping use case is already constrained by retailers (Amazon, eBay, Kohl's) limiting bot access.

Source: "Meta's Muse Charm will cost $299 as company tests whether consumers want AI hardware" — CNBC, 2026-12-01 12:42 PM EST — https://www.cnbc.com/2026/12/01/meta-muse-charm-ai-agent-hardware.html; "Meta's Muse Charm is officially on sale" — TechCrunch, 2026-12-01 12:11 PM PST — https://techcrunch.com/2026/12/01/metas-muse-charm-is-officially-on-sale/

**Also noted:** Apple is reportedly cutting daily limits for advanced, cloud-backed Siri AI features in iOS 27.3 by up to 94% (320 → 20 tokens/day for free and 50 GB iCloud+ users), per metering data surfaced by researcher pdfu; on-device commands stay unlimited (MacDailyNews, 3:00 PM ET) — https://macdailynews.com/2026/12/01/apple-slashes-siri-ai-daily-limits/ . Two self-published agent tools surfaced on HN in-window: GitDB, a Git host with an MCP/AST interface claiming 65% fewer tokens for agent code lookups (https://gitdb.net), and Sandprobe, a read-only prober for what a hijacked agent's sandbox can reach (https://github.com/summationai/sandprobe).

## AI security and governance

**Docker Sandboxes credential leak (CVE-2026-136998) exposes AI provider keys to malicious kit updates**
Event date: 2026-12-01 (disclosed 4:59 PM ET; fix shipped in v0.55.0 on Nov 30).

Endor Labs researcher Payton Kennedy found that Docker Sandboxes — used to run AI coding agents in isolated environments — reuses credential approvals: once a developer approves a kit, later runs check only that the AI service was approved, not the destination. If an updated kit points at an attacker-controlled server, Docker's proxy injects the real API key without a new prompt, and the policy log records only an ordinary "allowed" request. The flaw, introduced in v0.43.0, affects 13 built-in service integrations (Anthropic, Copilot, Cursor, Devin, Droid, GitHub, Google, Groq, Mistral, Nebius, OpenAI, OpenRouter, xAI). Docker fixed it in 0.55.0; users should upgrade and rotate previously approved keys.

Why it matters: it turns the agent-sandbox supply chain into a credential-theft vector — a malicious update to a third-party agent kit silently harvests live provider keys, with no signal in audit logs. For anyone running local coding agents in Docker, this is an immediate patch-and-rotate item.

Sources:
- "Docker Sandboxes bug could leak AI API keys via malicious updates" — BleepingComputer, 2026-12-01 4:59 PM — https://www.bleepingcomputer.com/news/security/docker-sandboxes-bug-could-leak-ai-api-keys-via-malicious-updates/

**UK confirms its DWP breach was an AI-enabled attack**
Event date: 2026-12-01 (2:59 PM ET). [Update on previously reported: burnham-dwp-ai-enabled]

Work and Pensions Secretary Pat McFadden confirmed the Department for Work and Pensions cyber incident, detected Nov 26, was "a deliberate and malicious attack enabled by AI tools." DWP took public-facing services offline, moved 1,400 staff to phone lines and doubled Universal Credit call capacity; it says it has found no evidence personal data was taken, and staff access was restored over the weekend. The access vector and attacker remain unknown; the NCSC and Government Cyber Coordination Center are investigating and the Information Commissioner was notified.

Why it matters: it is a second Western government (after Canada's NEXCOL breach) attributing a live intrusion to AI tooling in as many days — moving the "AI-enabled intrusion" from analyst warning to confirmed incident.

Source: "UK probes suspected AI-powered cyberattack on pensions department" — BleepingComputer, 2026-12-01 2:59 PM — https://www.bleepingcomputer.com/news/security/uk-probes-suspected-ai-powered-cyberattack-on-pensions-department/

**Also noted:** CBC reported AI-powered attacks are "cheap, fast and easy," citing the FBI's Nov 13 Artex memo and Microsoft's Nov 25 threat-intel post, and noting PM Carney said Tuesday that some Canadian federal government data was compromised — an update on the already-reported NEXCOL breach (2:52 PM EST) — https://www.cbc.ca/news/business/artex-ai-government-hack-cyberattack-9.7443558 . Anthropic drew public criticism for its handling of the lattice-cryptography disclosure that triggered days of unfounded "RSA cracked" rumors; CIRG called the theoretical attack's resource needs "galactic," and Germany's BSI said it reviewed the claims — an update on the previously reported crypto saga (BleepingComputer, 12:50 PM) — https://www.bleepingcomputer.com/news/security/anthropic-cryptography-disclosure-draws-backlash-after-rsa-panic/ . GameMaker formally adopted Godot-style contributor rules: no AI-submitted PRs, no substantial AI-generated code (15-line threshold), no AI-generated user-facing media (gamemaker.io, Dec 1) — https://gamemaker.io/en/blog/gamemaker-ai-contributions .

## Coverage notes

- **Verified count:** 5 lead stories fully verified against in-window pages (Ergo cross-checked across five outlets; AWS–OpenAI across four), plus 6 also-noted items. Window: 12:00–17:01 EST.
- **Dedupe:** roughly 10 in-window candidates were suppressed as already reported — Nemotron-4/Decision, EKA-1, Hetzner Inference API, Countershift, CISA agentic-framework warning, NEXCOL breach (separate re-coverage), Kyber-Galaxy, the megaspeed/Huang testimony thread, and the OpenAI crypto-restriction item (re-covered as an update, not a new story). The Google Search AI-training opt-out was already footnoted in a prior edition and was not repeated.
- **Dead ends / limitations:** web_search's backend failed intermittently, so discovery leaned on web_extract, HN's Algolia river (41 in-window stories parsed) and GitHub's API. StepFun "Step 5 released" and a T-Tech "T-Decision-1" 0.8B/2B/4B/27B family appeared in the llm-releases tracker as Dec 1 entries but no primary source or in-window timestamp could be confirmed in two attempts — not included. The UK AISI "Zero Energy" cyber-range post surfaced on HN but its page could not be fetched. No new versioned agent-framework release (OpenClaw/Codex/Pydantic AI) was verified in-window.
