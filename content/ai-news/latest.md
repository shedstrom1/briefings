# AI News Briefing — December 1, 2026 (07:00 ET)

**Window:** 2026-11-30 17:00 EST → 2026-12-01 07:00 EST (14-hour sweep back to the previous fire). New items only; events already in the reported-ledger are suppressed unless there is a material new development.

**TL;DR**
- **Nvidia opened GTC Washington with Nemotron 4**, a new open-weight frontier family for coding/knowledge agents, plus the open 8B Nemotron 3.5 Decision model and a Model Risk Bench — the biggest open-weight announcement of the window.
- **India's Soket AI released EKA-1**, a 26.3B-total / 3.6B-active hybrid MoE under Apache-2.0, alongside a $27M round mostly funded by IndiaAI compute — roughly 25GB makes it a genuine local-inference candidate.
- **Hetzner took its EU-hosted Inference API to GA**, serving open-weight GLM 5.3 / Flash, Kolibri 1 and BGE M3 with zero data retention and OpenAI/Anthropic-compatible endpoints.
- **The FBI launched Countershift**, a 90-day, 55-field-office campaign against AI-accelerated intrusion, while **CISA warned that agentic offensive frameworks are now hitting federal networks**.
- **OpenAI ordered staff to stop using its models on cryptography math**, warning a breakthrough could "melt the internet" — the clearest sign yet of self-restraint at a frontier lab.

## Models and local inference

**Nvidia unveils the Nemotron 4 open-weight family, an open decision model, and Model Risk Bench**
Event date: December 1, 2026 (GTC Washington, D.C.). Nvidia announced Nemotron 4 as a family of open, frontier multimodal models for long-running coding and knowledge-work agents, with a new architecture it says keeps throughput high as context grows. Nemotron 4 Super ships first in early 2027, followed by Ultra and Lightning; Nvidia claims up to 5x higher throughput across coding, math and multilingual benchmarks. Available "later this month" is **Nemotron 3.5 Decision**, a post-trainable 8B model that picks among options, selects tools or models, and decides when to escalate — with open weights for on-premises or cloud deployment. The same announcement bundled a Model Risk Bench built with Microsoft, Hugging Face, MITRE and others, plus GR00T 2, Alpamayo 2 Edge, CodonFM 5B and Kumo models.
- **Why it matters:** Nvidia is the largest corporate backer of open weights, and this is its first new frontier family since Nemotron 3 — arriving with Huang reinstated and Washington weighing open-model restrictions. A purpose-built open decision model is notable for agent stacks that need a cheap router in front of a larger model.
- **Local inference:** All Nemotron 4 models are open weights intended for customers' own infrastructure; Nvidia explicitly pitches local/on-premises deployment for data privacy. No parameter counts or quantization for Nemotron 4 Super were disclosed, so sizing awaits the early-2027 release.
- Source: NVIDIA Newsroom, "NVIDIA Open Models Advance Frontier for Enterprises and Industries," Dec 1, 2026 — https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries
- Source: CNBC, "Nvidia announces Nemotron 4 with open model champion Huang back at the helm," 5:00 AM EST, Dec 1, 2026 — https://www.cnbc.com/2026/12/01/nvidia-nemotron-4-open-models.html

**Soket AI releases EKA-1 open weights with a $27M IndiaAI-backed seed round**
Event date: December 1, 2026. Bengaluru-based Soket AI published the weights of EKA-1, a from-scratch 26.3B-parameter sparse hybrid MoE with 3.6B active parameters, 64K context and coverage of 100+ Indian, Global South and programming languages, under Apache-2.0 metadata (the Hugging Face repo is gated, ~52GB of weight files). The $27M round is roughly $21M in IndiaAI Mission compute and storage — about 1,536 H100s for a year through Yotta — plus $6M from Bajaj Finserv, Pennant Technologies and Finvolve. CEO Abhishek Upperwal told TechCrunch the model runs locally on an M3 MacBook at about 25GB and that Soket has no paying customer yet.
- **Why it matters:** It is a concrete early output of India's sovereign-model program, which previously centered on Sarvam and BharatGen, and it targets agentic workflows in banking, defense and legal work. The benchmarks on the model card are self-reported against Qwen3.8-27B and Sarvam-30B; no reproducible technical report or third-party evaluation has shipped.
- **Local inference:** 3.6B active parameters and an reported ~25GB footprint put EKA-1 within reach of a 24GB-class card or a unified-memory machine, subject to the gated download and quantization assumptions the CEO described.
- Source: TechCrunch, "India leads Soket's $27M round after VCs balked at its AI model ambitions," 6:05 AM EST, Dec 1, 2026 — https://techcrunch.com/2026/12/01/india-leads-sokets-27m-round-after-vcs-doubted-its-ai-model-ambitions/
- Source: The Hindu BusinessLine, "IndiaAI Mission-backed Soket AI raises $27 million seed round," 3:16 PM IST (4:46 AM EST), Dec 1, 2026 — https://www.thehindubusinessline.com/info-tech/indiaai-mission-backed-soket-ai-raises-27-million-seed-round/article71764637.ece

**Hetzner takes its EU-hosted Inference API to general availability**
Event date: December 1, 2026. Hetzner promoted its Inference API from an August experiment to a commercial product, serving open-weight GLM 5.3, GLM 5.3 Flash, Kolibri 1 and BGE M3 exclusively from its own European data centers. It exposes OpenAI-compatible /v1/chat/completions, /v1/responses and /v1/embeddings plus Anthropic-compatible /v1/messages, bills per million tokens with per-token spending caps, and enforces zero data retention by default (GDPR-compliant, ISO 27001-certified). The August prototype saw p99 time-to-first-token near 10 minutes under load, which Hetzner says it fixed by pausing large models before GA.
- **Why it matters:** It gives European developers a low-cost, sovereignty-focused alternative to US and Chinese API providers that is OpenAI-compatible, so migration is a base-URL change. The zero-retention design also means applications must resend conversation history, which is billable.
- Source: Unite.AI, "Hetzner Launches EU-Hosted Inference API With Zero Data Retention," Dec 1, 2026 — https://www.unite.ai/hetzner-launches-eu-hosted-inference-api-with-zero-data-retention/
- Source: Hetzner product page (OpenAI-compatible, zero data retention), Dec 1, 2026 — https://www.hetzner.com/ai/inference-api/

## Agent tools

**Nvidia's Nemotron 3.5 Decision is a purpose-built open router for agent systems**
Event date: December 1, 2026. Announced inside the Nemotron 4 release, Nemotron 3.5 Decision is an 8B open, post-trainable model that selects among a defined set of options — classifying a ticket, choosing a tool or model, or deciding whether to escalate to a larger model or a human. Nvidia says decision models "tell the LLMs not to overthink it," cutting compute on routine agent judgments. It is due later in December 2026.
- **Why it matters:** Decision models are becoming their own category alongside frontier LLMs and reasoning models; an open, 8B, locally runnable router is directly useful to anyone building a multi-model agent harness on consumer hardware.
- Source: CNBC, Dec 1, 2026 — https://www.cnbc.com/2026/12/01/nvidia-nemotron-4-open-models.html
- Source: NVIDIA Newsroom, Dec 1, 2026 — https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries

**Hetzner's API ships with agent-tooling hooks** — the same release exposes OpenAI-compatible endpoints that work with OpenCode, n8n and Open WebUI as drop-in replacements, and documents migration by base-URL and token change. (See Models and local inference for the full item.)

## AI security and governance

**FBI launches Countershift, a 90-day campaign against AI-accelerated attacks**
Event date: November 30, 2026. The FBI began Countershift, running through March 1 across all 55 field offices, structured around six threat "shifts" and matching defensive actions: defend at machine speed, secure machine identities, secure trusted software, secure and harness SI (superintelligence) tools, verify who gets access, and operate through disruption. It draws on FBI, CISA and NSA expertise and is aimed at everyone from Fortune 100 firms to small businesses, utilities and local governments.
- **Why it matters:** It is a whole-of-government acknowledgment that AI has changed attack tempo and identity fraud, and it explicitly tells organizations to require human approval for consequential automated decisions.
- Source: Axios, "Exclusive: New FBI program targets AI cyberattacks," 8:55 PM EST, Nov 30, 2026 — https://www.axios.com/2026/11/30/fbi-program-ai-cyberattacks
- Source: FBI, "Countershift: Deny the Advantage," Nov 30, 2026 — https://www.fbi.gov/investigate/cyber/countershift

**CISA warns agentic offensive frameworks are hitting federal networks**
Event date: December 1, 2026. CISA said it has responded to numerous incidents involving agentic offensive frameworks — LLM-driven tools including ARTEX, Cairn, PentAGI, HexStrike and Cyber Strike AI — across federal civilian agencies, state/local/tribal governments and critical infrastructure. The agency stressed these tools do not introduce new tactics or vulnerabilities but let attackers work at far greater speed and scale; it urged immediate patching of internet-exposed devices, phishing-resistant MFA and least privilege.
- **Why it matters:** This is the first US government advisory to name the framework category and confirm FCEB victims, aligning with warnings from Canada, the UK NCSC, Google's threat group and Microsoft.
- Source: BleepingComputer, "CISA warns of hackers using AI tools to target federal agencies," 5:47 AM EST, Dec 1, 2026 — https://www.bleepingcomputer.com/news/security/cisa-warns-of-hackers-using-ai-tools-to-target-federal-agencies/

**Canada confirms breach of military export-permit system in suspected AI-assisted attack**
Event date: November 30 – December 1, 2026. Foreign Affairs Minister Anita Anand disclosed that Global Affairs Canada took its New Export Controls Online (NEXCOL) portal offline after a breach discovered the previous Wednesday, during weeks of unauthorized activity on federal networks that officials suspect involved AI-enabled tools. The system handles military and strategic export permits; whether data was accessed or stolen has not been confirmed, and other public-facing services may be taken down as a precaution.
- **Why it matters:** It extends the run of government and critical-infrastructure intrusions attributed to AI-assisted actors, and it overlaps with the same tool sets CISA and the FBI are warning about.
- Source: The Hacker News, "Hackers Breach Canada's Military Export Permit System in Suspected AI-Assisted Attack," Dec 1, 2026 — https://thehackernews.com/2026/12/hackers-breach-canadas-military-export.html
- Source: Help Net Security, "Canada warns public websites could go offline after detecting AI cyberattack," Dec 1, 2026 — https://www.helpnetsecurity.com/2026/12/01/canada-ai-cyberattack-nexcol-breach/

**OpenAI restricts internal cryptography research; a "melt the internet" warning**
Event date: disclosed 7:30 PM EST, Nov 30, 2026. The Information reports that OpenAI's chief research officer Mark Chen told staff in November to stop using company models on mathematics that could break encryption — naming integer factorization, discrete logs, lattice problems and SAT — and put such work on a need-to-know basis so defenders learn first. Chen warned a breakthrough could "melt the internet." The report surfaced as Anthropic published four papers with machine-checked proofs showing an unreleased Claude found a faster theoretical attack on structured lattices; an independent 21-member Cryptography Incident Review Group found no practical threat at real key sizes and advised continuing the post-quantum migration.
- **Why it matters:** It is the clearest case of a frontier lab imposing an internal capability restriction in advance of a demonstrated threat, and it shows frontier models are now doing cryptanalysis that warrants formal disclosure review.
- Source: The Information, "OpenAI Tells Researchers to Steer Clear of Cryptography-Breaking Math," 7:30 PM EST, Nov 30, 2026 — https://www.theinformation.com/articles/openai-tells-researchers-steer-clear-cryptography-breaking-math
- Source: The Decoder, Dec 1, 2026 — https://the-decoder.com/openai-warns-an-ai-encryption-breakthrough-could-melt-the-internet-as-anthropics-models-find-a-theoretical-weakness/

**Update on previously reported — NYT investigation: Nvidia's China compliance lapses**
Event date: December 1, 2026. A New York Times investigation found Nvidia favored business as usual over US policy aimed at limiting China, including more than $800M in chips shipped to Megaspeed after it was added to a "block list" in 2025. Reuters the same morning cited internal documents showing Megaspeed logged $13.3B across 110 contract approvals in 2024-25, including a $2.12B Alibaba deposit. This develops the previously reported Megaspeed/entity-list saga (ledger: megaspeed-entity-list, megaspeed-alice-huang).
- **Why it matters:** It adds documentary detail to the compliance failure that briefly cost Huang the CEO role, as he faces closed-door House testimony this week.
- Source: The New York Times, "Nvidia Ignored Warning Signs as Chinese Chip Smuggling Fears Grew," 5:50 AM EST, Dec 1, 2026 — https://www.nytimes.com/2026/12/01/technology/nvidia-huang-china-warning-signs.html

**Update on previously reported — Apple expands trade-secret suit against OpenAI**
Event date: November 30, 2026. Bloomberg reported Apple says it has identified 481+ trade secrets allegedly taken by OpenAI in a talent raid, calling them "the tip of the iceberg," and is seeking to amend its countersuit. This develops the previously reported openai-apple-countersuit (ledger: 2026-11-27).
- **Why it matters:** It escalates a rare head-to-head legal fight between two AI giants over hiring and IP, with discovery likely to expose internal model and product details.
- Source: Bloomberg via Techmeme river, 8:15 PM EST, Nov 30, 2026 — https://www.techmeme.com/river

## Also noted

- **Nvidia Kyber Galaxy** — a space-qualified Vera Rubin NVL72 system pairing 72 Rubin GPUs with 36 Vera CPUs over NVLink, to launch with SpaceX in 2027; part of the same GTC announcement. (NVIDIA Newsroom / CNBC, 5:15 AM EST, Dec 1.) https://www.cnbc.com/2026/12/01/nvidia-kyber-galaxy-spacex-space.html
- **llama.cpp in-window commits** — seven merged between 04:01 and 06:51 EST: server_response reader unblock on termination (#33404), Metal MUL_MAT scale fix for skipped MoE slots (#33430), Apertus v1.5 text support (#32880), Vulkan split-K for GQA batches (#32097), jinja function truthiness (#33419), grammar builder crash fix for invalid minItems/maxItems (#29497), and a Vulkan large-ROLL fix. The b12897 prerelease published at 08:18 EST, after the fire. https://github.com/ggml-org/llama.cpp/commits
- **Malaysia asked Washington to name the companies importing Nvidia AI chips**, saying it lacks the information needed to enforce the tighter US restrictions (Bloomberg, 5:45 AM EST, Dec 1).
- **OpenAI is struggling to close a $20B round at a $1.25T valuation**, having cut a $30B target and extended the deadline (Financial Times, 12:41 AM EST, Dec 1) — an update to the previously reported funding saga.
- **Microsoft rolled out new Entra ID MFA checks** aimed at automated fraud against telephony-based MFA accounts (BleepingComputer, 6:56 AM EST, Dec 1).

## Just missed the window

- OpenClaw v2026.12.1-beta.3 was published 15 minutes before the window opened (21:45Z Nov 30 = 16:45 EST), so it is not listed as a new item. https://github.com/openclaw/openclaw/releases/tag/v2026.12.1-beta.3
- Google's granular setting letting users keep Search history while opting out of AI training was announced at 12:50 PM EST Nov 30 — in the prior fire's window, not this one. (TechCrunch.)
- The ARTEX counter-hack research (NebuSec/Baldur/Café) was published late last week; the Dec 1 Hacker News roundup is in-window coverage of an out-of-window disclosure. https://thehackernews.com/2026/12/artex-ai-hacking-tool-used-by.html

## Coverage notes

Verified in-window items: **8 qualifying** (6 new + 2 material updates), plus 5 also-noted and 3 just-missed footnotes. Sources read in full include the NVIDIA newsroom release, CNBC, TechCrunch, BusinessLine, Hetzner/Unite.AI, Axios, the FBI page, BleepingComputer, The Hacker News, Help Net Security and The Decoder; Techmeme's timestamped river, both Hacker News rivers, and the BleepingComputer/THN front pages were used for discovery. Ledger dedupe: **19 candidates were suppressed as already reported** — chiefly repeat coverage of the Anthropic lattice-cryptography/CIRG thread, the Cursor→Grok Build rebrand, Clipstral, Bel-0, AWS Quick, College Board ARTEX, the EU industrial AI blueprint, Nvidia-Israel 200K GPUs, CrowdGPT, Truffle-1 and Sakana depreciation; one prior "just missed" footnote (Seed-Audio-1.5) was not repeated. No versioned GA release of llama.cpp, vLLM, Ollama, SGLang or LangChain landed inside the window (llama.cpp had in-window commits only). The community lane was checked via Hacker News (front page + Algolia by-date) and Reddit; both Reddit lanes returned 404 from this host and are logged as unavailable, not as a negative finding. Several DDG searches failed with a backend error; each failed query was dropped rather than reworded, and the remaining outlets supplied the breadth.
