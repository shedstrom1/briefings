# AI News Briefing — December 2, 2026, 5:00 PM ET

**Window:** 2026-12-02 12:00 → 17:00 EST (17:00–22:00 UTC), from the previous fire of this job to now. New items only — every story below was first disclosed inside this window; anything already in the reported ledger is suppressed unless it is a material update.

## TL;DR

- **Google's real-time audio gets a Gemini 4 upgrade.** Gemini 4 Live cuts time-to-first-audio to 0.39 seconds (over 3× faster than 3.8 Live) and adds "proactive video"; Live Translate halves translation startup to under two seconds across 70+ languages.
- **Meta is in talks to rent roughly 375 MW of Google TPUs** from Crux AI, a Blackstone–Alphabet joint venture, in a five-year deal worth tens of billions of dollars — plus a separate, similarly sized Google Cloud capacity package.
- **Claude can now run fully on-premises** through AWS AI Factories: inference stays in the customer's own data center on Trainium or Nvidia silicon, with prompts and outputs never leaving the building.
- **Cognition gives its Devin coding agent a physical NVIDIA T4** per cloud session, with zero-trust VRAM scrubbing between users and GPU-side H.264 desktop streaming.
- **Anthropic says simple agentic code review beats fuzzing** for logic bugs: Claude Code rediscovered 11 of 21 historical bugs and surfaced new 0-days in Caliptra, macOS, eBPF and the Rust compiler.

## Models and local inference

**Google ships Gemini 4 Live and Gemini 4 Live Translate — 0.39-second audio, "proactive video"**
*Event date: December 2, 2026*

Google launched two closed-weight, native real-time audio models, replacing Gemini 3.8 Live and 3.5 Live Translate. Gemini 4 Live drops time-to-first-audio from over a second to 0.39 seconds and lifts Tau-Voice v2 accuracy from 65.1% to 79.6%, with configurable "thinking levels" and parallel tool calls that acknowledge the caller immediately. Proactive Video lets a developer toggle a live camera or screen feed so the model speaks up when the scene changes — Aira is testing it for low-vision users. Live Translate cuts initial translation latency from over three seconds to 1.83 seconds across 70+ languages, with 2,000+ developer voice presets, custom voice replication for Tier 3 projects, and SynthID watermarking on every stream. Launch partners report roughly $0.023 per minute of active audio, undercutting ElevenLabs by 3.5×; but independent specs still put Phonic AI ahead on complex agentic tasks.
**Why it matters:** This is a price-and-speed offensive on the speech-to-speech stack, not a frontier-reasoning release — it reshapes the economics of voice agents heading into 2027. No local-inference angle: both models are closed-weight and API/app-only, rolling out in the Gemini app, Search Live, Google Translate, Google Meet, AI Studio and the Gemini Live API, with smart-glasses support on December 10.
- Source: Google, "Introducing Gemini 4 Live and Gemini 4 Live Translate" (Dec 2, 2026) — https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/
- Source: Ars Technica, "Google reveals Gemini 4 Live and Gemini 4 Live Translate with a major speed boost" (Dec 2, 2026, 2:21 pm ET) — https://arstechnica.com/ai/2026/12/google-reveals-gemini-4-live-and-gemini-4-live-translate-with-a-major-speed-boost/
- Source: VentureBeat, "Google unveils Gemini 4 Live and Live Translate... by 3x" (Dec 2, 2026, 10:31 am PT) — https://venturebeat.com/technology/google-unveils-gemini-4-live-and-live-translate-undercutting-elevenlabs-and-flagship-openai-voice-models-by-3x

**Meta nears a five-year lease of ~375 MW of Google TPUs from Crux AI — tens of billions**
*Event date: December 2, 2026*

Bloomberg reports Meta is close to renting AI chips from Crux AI, a computing venture backed by Blackstone and Alphabet, in a transaction expected to total tens of billions of dollars — roughly 375 MW of Google TPU capacity over five years. A separate Google Cloud capacity deal, also potentially worth tens of billions, is near closing. Neither Meta, Google nor Blackstone confirmed the terms on the record. The move adds to a wave of Meta compute commitments and comes the same day Jeff Dean's startup pledged $1.2B to automate research.
**Why it matters:** It signals hyperscalers are renting third-party accelerator capacity at infra-scale rather than only buying own-silicon, and it deepens the Google–Meta compute relationship.
- Source: Bloomberg, "Meta Nears Deal to Lease AI Chips From Google-Blackstone Venture" (Dec 2, 2026, 7:06 PM UTC) — https://www.bloomberg.com/news/articles/2026-12-02/meta-nears-deal-to-lease-ai-chips-from-google-blackstone-venture
- Source: Techmeme, afternoon river (Dec 2, 2026) — https://www.techmeme.com/261202/p3

**AWS and Anthropic let enterprises run Claude entirely on-premises via AWS AI Factories**
*Event date: December 2, 2026 (re:Invent)*

At re:Invent, AWS and Anthropic announced enterprises can run the Claude family inside their own data centers through AWS AI Factories, with inference on AWS-managed Nitro-v7-isolated infrastructure using Trainium and Nvidia GPUs. "Claude is served through Amazon Bedrock inside the AWS AI Factory, with inference running entirely on AI infrastructure in the customer's own data center, so inputs and outputs stay on premises," Anthropic said — a technical barrier stronger than a zero-data-retention promise. Claude Managed Agents also come to Bedrock. Alongside it, Bedrock AgentCore gained a Managed Knowledge Base, Web Search for agents, WAF AI-traffic monetization, and "temporal policies" written in the Dogwood language that track an agent's action history; AWS says customers built 2× more agents in Q3 than the prior three quarters combined.
**Why it matters:** It removes the main objection to sending proprietary prompts and context to a model vendor — relevant to regulated and sovereign-deployment buyers.
- Source: The Register, "AWS will let you run Claude on-prem so you don't have to trust Anthropic with your data" (Dec 2, 2026, 18:41 UTC) — https://www.theregister.com/ai-and-ml/2026/12/02/aws-will-let-you-run-claude-on-prem-so-you-dont-have-to-trust-anthropic-with-your-data/5314063
- Source: Techmeme, "AWS and Anthropic say enterprise customers will be able to run Claude in their own data centers" (Dec 2, 2026) — https://www.techmeme.com/261202/p2

## Agent tools

**Jeff Dean's Discovery Loop closes a $1.2 billion seed to automate research**
*Event date: December 2, 2026*

Discovery Loop — founded in August by Jeff Dean with Sanjay Ghemawat, Oriol Vinyals and Quoc Le — announced an oversubscribed $1.2B seed led by Radical Ventures and Khosla Ventures, with Lightspeed, Kleiner Perkins, Doerr Capital and Alphabet, plus 200+ individual investors including Geoffrey Hinton, Yann LeCun, John Hennessy, Jennifer Doudna, Fei-Fei Li and Vint Cerf. The public-benefit corporation has 43 staff and says it has run more than 5,000 automated improvement loops, claiming at least 10× per-person productivity. Its agents propose experiments, run them and learn from the results, starting with its own ML work before science and engineering; valuation was not disclosed (Business Insider had reported ~$10B talks in August).
**Why it matters:** It is the largest AI-research-automation seed to date and a bet that agent-driven experiment loops, not just coding assistants, become the next leverage point. No local-inference angle.
- Source: Discovery Loop, "Our Seed Round" by Jeff Dean (Dec 2, 2026) — https://www.discoveryloop.com/blog/our-seed-round/
- Source: The Next Web, "Jeff Dean's Discovery Loop raises a $1.2B seed to automate research" (Dec 2, 2026, 4:54 pm GMT) — https://thenextweb.com/news/discovery-loop-1-2b-seed-jeff-dean-automate-research

**Cognition gives Devin a physical NVIDIA T4 — with zero-trust GPU scrubbing between sessions**
*Event date: December 2, 2026*

Cognition launched GPU support for Devin's cloud VMs: each graphics-heavy session gets a dedicated NVIDIA T4 passed through via VFIO/IOMMU, so the guest sees a real card with standard drivers. Because a returned T4 still holds 16 GB of VRAM and on-chip state, Cognition marks cards dirty on claim, resets them, then boots a network-isolated verification VM that runs a PTX kernel to zero shader memory, allocates and writes zeros across all VRAM in the prior ECC layout, and fails closed on any mismatch or retired page. It also replaced VNC with an H.264/NVENC stream (NvFBC capture on-card), cutting worst-1% frame gaps from ~34 ms to ~21 ms and CPU use from over a core to a few percent.
**Why it matters:** It's a concrete reference design for giving autonomous agents safe, dedicated GPU access — the isolation and verification steps matter more than the T4 itself.
- Source: Cognition/Devin, "Devin Gets a GPU" (Dec 2, 2026) — https://devin.ai/blog/devin-gets-a-gpu
- Source: Hacker News (story 50733034, Dec 2, 2026, 18:12 UTC) — https://news.ycombinator.com/item?id=50733034

## AI security and governance

**Anthropic: Claude Code agentic review finds logic bugs that fuzzing and symbolic execution miss**
*Event date: December 2, 2026*

Anthropic published a study of four LLM methods for finding logic bugs — code violations of implicit invariants that general-purpose "bug oracles" like sanitizers cannot detect. On a 21-bug benchmark (SQLite, zstd, brotli, image-png), simple agentic code review in Claude Code rediscovered 11 of 21 bugs blind, with no hints, while fuzzing-oracle and symbolic-execution approaches rediscovered none. Running the same review on four target programs surfaced previously unknown logic bugs in Caliptra (an open-source silicon root of trust), macOS, eBPF (a verifier flaw enabling local privilege escalation) and the Rust compiler. The recommendation to defenders: apply agentic review and informal correctness proofs first, before investing in specialized tooling.
**Why it matters:** It reframes LLM bug-finding away from brute-force fuzzing toward reasoning about intent, and it puts autonomous agents in the discovery role for security-critical code. No local-inference angle.
- Source: Anthropic, "Finding logic bugs without general-purpose bug oracles" (Dec 2, 2026) — https://www.anthropic.com/research/finding-logic-bugs
- Source: Hacker News (story 50733069, Dec 2, 2026, 18:14 UTC) — https://news.ycombinator.com/item?id=50733069

**Update on previously reported — Character.ai's Section 363 auction completes**
*Event date: December 2, 2026*

Following the bankruptcy auction that 42 state attorneys general had sought to block (reported here Nov 25), Character.ai announced the sale is complete: Smirks and Pangs Acquisition LLC, a newly formed firm with undisclosed ownership and financing, won the consumer platform — brand, website, apps and AI models — for over $32 million; Disney separately won a $20 million bid for certain assets and IP licenses. Character.ai says the deal excludes account data for users under 18 and that Smirks and Pangs will keep the platform running. Reuters reports two sales in court documents, valuing the app and business at $24.7 million cash; a bankruptcy judge still must approve the deals at hearings set for December 7–8.
**Why it matters:** It closes the largest consumer-chatbot bankruptcy of the year with the user-data carve-out the AGs demanded only partly resolved. No local-inference angle.
- Source: The Verge, "Character.AI moves to sell its assets despite pushback from state AGs" (Dec 2, 2026, 9:14 PM UTC) — https://www.theverge.com/ai-artificial-intelligence/1049050/character-ai-moves-ahead-with-selling-its-assets-despite-pushback-from-state-ags
- Source: Character.ai, "Character.ai Announces Successful Completion of Section 363 Sales Auction" (Dec 2, 2026) — https://blog.character.ai/character-ai-announces-successful-completion-of-section-363-sales-auction/

## Also noted

- **Truss**, a prototype language from Bret Taylor designed for agent-written software, hit the HN front page: contracts carry formally verified behavior and "providers" ship machine-checkable proofs, trading authoring convenience for correctness (Dec 2, 18:51 UTC) — https://github.com/finiteloop/truss
- **"Rule Rot"** argues long-running AI agents calcify their own instruction files over time (self-published, HN, in-window) — https://oskargroth.com/blog/rule-rot
- **Local-inference community builds:** "Lyra-326M" trained from scratch on one RTX 3060 Ti (CC BY-NC weights, Apache-2.0 training code) and "Mference," a private Mac app wrapping Inkling 2 Mini and Qwen3.8-27B locally — both self-published Show HN posts in-window — https://github.com/luka0x12/Lyra and https://github.com/NeelM0906/Mference
- **AWS Context**, a governed business-meaning graph for agents, was posted to HN at 22:03 UTC — already reported in the Dec 1 12:00 edition; not re-listed.

## Just missed the window

- An NSA/CISA/ONCD joint statement said AI companies disclosed discoveries affecting some cryptography in use, but that there is no "immediate and widespread threat," while urging faster post-quantum migration — surfaced roughly 23 hours before this fire, outside the window and part of the already-covered crypto saga. Not footnoted twice.

## Coverage notes

**Verified items: 6 leads/updates (5 new + 1 material update), plus 4 also-noted.** Sources: Google blog, Ars Technica, VentureBeat, 9to5Google, Bloomberg, Techmeme, The Register, Discovery Loop, The Next Web, Cognition/Devin, Hacker News, Anthropic, The Verge, Character.ai. Each item's page was fetched; lead stories were read in full; second independent sources attached where they exist.

**Dedupe gate:** ledger checked before searching. Candidates suppressed as already reported: SubQ-Savant, Trainium3SR update, apple-agent-store, sanders-ai-national-emergency, instagram-ai-label-recommendations, google-ga-17b-dc, engines-1202-am, constellation-mcp, ippon (12:00 fire); megaspeed-entity-list, GLM-5.4, Sones, EU-A50-marking-deadline, troupekit (07:00 fire); Ergo, reInvent-garman-keynote/Greenlight, AWS-OpenAI-Daybreak-expansion, Muse-Charm-onsale, NEXCOL, crypto-saga-backlash, CellGemma (Dec 1 fires); BasinKV and Qwen-Audio-3.1-TTS (already footnoted/older). Repeat "just missed" suppressions: none added. The Claude Max "5x/20x" lawsuit and the Clay Institute Riemann-prize story were excluded as re-coverage of pre-window events.

**Dead ends / limitations:** web_search (DuckDuckGo) intermittently returned "no results" (2-strike, switched to indexes). Reddit lane unavailable this fire — anonymous Atom feed returned 404 then 429; HN Algolia river used instead as the community lane. The NSA/CISA primary URLs 404'd on fetch (two attempts); the story is out-of-window regardless. Techmeme river items carried no direct article links; canonical URLs resolved by exact-headline web_search and fetched where possible.
