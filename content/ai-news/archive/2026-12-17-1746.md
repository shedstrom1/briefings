# AI News Briefing — Thursday, December 17, 2026 (12:00–17:00 EST)

**Window:** 2026-12-17 12:00 → 17:00 EST (5 hours since the 12:00 fire; new-items-only, deduped against the reported.md ledger)

**TL;DR**

- **Anthropic launches Claude Conjectures** — an open catalog of hundreds of candidate biology discoveries made by Claude agent teams, plus up to $100M in grants to validate them in the lab.
- **Thinking Machines releases Inkling Interaction** — a full-duplex real-time voice/video/screen interaction model (Inkling 2 family, ~410B total / ~11.6B active) with fork-based parallel agency; free US playground, API waitlist open.
- **Perplexity for Engineering** launches — a coding agent spanning local, remote, and cloud environments that switches frontier models mid-task and tops the Artificial Analysis Coding Agent Index at 60.2.
- **Micron posts record FQ1 2027** — revenue $63.61B (+366% YoY), 86.7% gross margin, and FQ2 guidance of ~$68B as AI memory demand stays red-hot.
- **Nvidia closes +11.75%**, its best day since Huang was reinstated, as traders conclude the Lutnick hearing produced no smoking gun; AG Blanche publicly distances himself from Lutnick's Alice Huang indictment timeline.

## Models and local inference

**Thinking Machines launches Inkling Interaction, a full-duplex model for real-time voice, video, and screen** — Dec 17, 2026

Thinking Machines made Inkling Interaction available to try: a full-duplex interaction model from the Inkling 2 family (~410B total / ~11.6B active parameters) that stays present through live voice, video, and screen sharing while it works. It uses a Perception Encoder for visual tokens, encoder-free dMel audio with the token rate halved from 20Hz to 10Hz, 4x more full-duplex pretraining data (400B tokens of cleaned, channel-separated multi-speaker recordings), and 500B tokens of long-context mid-training spanning video conversation, STEM corpora, agents, and multilingual dialogue. The headline capability is fork-based parallel decoding: the model forks short-lived branches that run agentic tasks and tool calls asynchronously with a stateful harness, merging results back into the main stream while it keeps listening and speaking — effectively a real-time harness for multiple long-horizon agent sessions at once; the fork/streaming-session infrastructure was contributed to SGLang. Access is staged: a free playground for US adults 18+ (15 six-minute sessions/day with voice, camera, and full tools, camera off by default, Inkling 2 Small 594B as the backend model) and an Interaction API in design-partner preview with a public waitlist. Benchmarks pit it against GPT-Live-1+Astra, Gemini 4 Live, Grok Voice 3, and GPT-Realtime-2.1 on the Artificial Analysis Speech-to-Speech Index and voice-agent/reasoning/video categories.

**Why it matters:** This is the most capable real-time interaction model shipped to date outside Google/OpenAI — it competes head-on with GPT-Live-1+Astra, Gemini 4 Live, and Grok Voice 3 — and it treats agency as native to the interaction loop rather than bolted on via scaffolding. The staged release (playground first, sessions recorded for trust & safety, never used for training) is a template other labs will be measured against.

**Local inference:** Closed weights, API/playground only — no local path.

Sources:
- Introducing Inkling Interaction — Thinking Machines Lab, Dec 17, 2026 (page date; full read; surfaced on HN 3:07 PM EST) — https://thinkingmachines.ai/news/inkling-interaction/
- Techmeme river cross-check: no river entry; HN surfacing Dec 17 3:07 PM EST — https://news.ycombinator.com/

**Anthropic opens Claude Conjectures: hundreds of agent-found biology candidates + up to $100M in validation grants** — Dec 17, 2026

Anthropic's molecular biology team released Claude Conjectures, an open catalog of several hundred candidate discoveries — drawn from tens of thousands generated over two months by teams of thousands of Claude agents mining public genomics and protein-structure data — that outside scientists can pursue with up to $100M in grants. The catalog spans the tree of life: genetic codes read eight (or four or sixteen) letters at a time instead of three, a previously overlooked gene active in the human brain, naturally occurring gene editors (about 60 conjectures under "Nature's gene editors"), a form of RNA splicing in human cells that might contribute to postviral autoimmune diseases, and a new shark olfactory-receptor family that might explain their keen smell. Grant terms: $120,000 cash (including up to $20,000 for indirect costs) plus $100,000 in Claude credits per accepted project, for applicants affiliated with academic or nonprofit institutions who have Claude Enterprise or Team access; one grant per conjecture, review starts the first week of January with no fixed deadline, results belong entirely to the lab, and Anthropic asks for public sharing of results — including null results — within six months. Two supporting releases shipped today: VIA-align, an open-source protein shape-matching algorithm that matches the accuracy of slow tools at nearly the speed of fast ones, and a public version of the team's mgdb database (billions of proteins plus surrounding DNA) as a Claude connector; a technical paper posted today reports preliminary lab evidence for four conjectures — the FRIDGE family of RNA-guided DNA-cutting enzymes, the likely role of a bacterial enzyme that has puzzled scientists for 50 years, a DNA-cutting enzyme in corals, and what may be the first described "self-splicing" proteins in animals. Key methods include "genome gazing" (up to 64,000 letters of raw DNA analyzed without specialist software) and an agent pipeline where critics reproduce and grade leads before human scientists refine them into conjectures. The guest-investigators program (8–12 weeks alongside Anthropic scientists) reopens, and the Life Sciences Verification Program gives verified organizations Claude Mythos, Opus, and Sonnet with safeguards adapted for biological research.

**Why it matters:** Anthropic's scientists say they'd "normally be lucky to come up with a handful of comparably strong ideas in a year" — this is the strongest evidence yet that frontier-agent teams generate hypothesis-quality science at catalog scale. Head of life sciences Eric Kauderer-Abrams tells Fortune the work overturns the field's data-scarcity excuse: "we have very clear evidence that we're not data-limited... we are only scratching the surface." The grant design (results belong to grantees, null results requested, no Anthropic say over publication) is a notably clean structure for industry-funded basic science. The competitive backdrop is tightening: Isomorphic Labs — DeepMind's drug-discovery spinout — raised $5B last month without yet putting a drug into human trials, and no regulator has approved an end-to-end AI-discovered drug; cofounder Jack Clark says Dario Amodei now spends much of his time on the life-sciences work because the company must "show up convincingly in the real world." Stanford's Michael Fischbach: "People will look back on this as a moment in time when something important changed."

Sources:
- Introducing Claude Conjectures — Anthropic, Dec 17, 2026 (full read) — https://www.anthropic.com/conjectures
- Anthropic's AI agents make tens of thousands of possible biology discoveries — Fortune (Beatrice Nolan), Dec 17, 2026 12:00 PM ET (full read) — https://fortune.com/2026/12/17/anthropic-claude-ai-agents-biology-discoveries-conjectures-100-million-grants/
- Anthropic releases hundreds of AI biology 'conjectures' — and offers $100 million for testing them — Nature News, Dec 17, 2026 — https://www.nature.com/articles/d41586-026-04156-y
- Techmeme river, Dec 17 12:35 PM ET — https://www.techmeme.com/river

**Micron posts record FQ1 2027: $63.61B revenue, +366% YoY, guides FQ2 above consensus** — Dec 17, 2026

Micron reported record results for its first fiscal quarter of 2027 (quarter ended Dec 3): revenue of $63.61B versus $54.23B the prior quarter and $13.64B a year ago (+366% YoY per CNBC, above the $62.12B estimate), GAAP net income of $47.21B ($41.19 per diluted share), non-GAAP net income of $45.90B ($39.93), gross margin of 86.7%, operating income of $52.76B (82.9%), and operating cash flow of $48.25B. Every business unit posted 83–90% gross margins — Cloud Memory $20.91B, Core Data Center $20.89B (90% GM), Mobile and Client $13.49B, Automotive and Embedded $8.32B. FQ2 guidance is $68.0B ± $1.5B revenue with ~87% gross margin and diluted EPS of $43.15 ± $1.00 GAAP / $43.50 ± $1.00 non-GAAP — above LSEG consensus of $67.64B and $42.33. The board also authorized a $36B increase to the buyback and declared a $0.15 dividend; capex ran $11.73B against $36.52B adjusted free cash flow, with cash and investments at $119.15B. CEO Sanjay Mehrotra tied the quarter to US manufacturing expansion including the new Marcy, NY advanced-packaging facility (announced this morning, already in the ledger) and ~$700M of community investment, and said the company expects another record quarter in FQ2.

**Why it matters:** A quarter in which memory revenue nearly quintupled YoY at 86.7% gross margin is the clearest single datapoint on the AI infrastructure boom's current intensity — and the FQ2 guide (another record, per Mehrotra) says the tightest bottleneck in the AI stack, HBM/advanced memory, is not easing near-term. For the local-inference ecosystem, it underscores that memory supply is being consumed by datacenter accelerators first.

Sources:
- Micron Technology, Inc. Reports Record Results for the First Quarter of Fiscal 2027 — Micron IR / GlobeNewswire, Dec 17, 2026, Boise (full read; conference call 2:30 PM MT = 4:30 PM ET) — https://investors.micron.com/news/press-release/2026/Micron-Technology-Inc--Reports-Record-Results-for-the-First-Quarter-of-Fiscal-2027/default.aspx
- Micron reports Q1 revenue up 366% YoY to $63.61B — CNBC (Katie Tarasov), Dec 17, 2026, Techmeme river 4:35 PM ET — https://www.cnbc.com/2026/12/17/micron-mu-q1-earnings-report-2027.html

**Meta opens Muse Realtime Voice to developers — cheap, close behind Gemini Live, but not full duplex** — Dec 17, 2026

Meta made Muse Realtime Voice, the speech-to-speech model behind its Muse agent, available to developers through the Meta Model API and on LiveKit and Pipecat. Like OpenAI's GPT-Live models, it handles the conversation itself and hands complex work off to a separate model in the background — a Meta Muse language model or a developer-built agent — while the voice model keeps talking, with results surfacing only on its next turn so it doesn't cut the user off. On Artificial Analysis' Speech-to-Speech Index it scores 87 — tying Gemini 4 Live and sitting behind Gemini Live Duplex 1 (91, medium reasoning) and Phonic 1.1/Gemini Live 1/Phonic 1 (89–90, high reasoning) — and 83.8% on τ-Voice 2.0 versus Duplex 1's 84.7% and Gemini Live 1's 86.9%. Limits: it is not full duplex (developers tune pause-wait instead of true barge-in), audio-only (no camera/screen), 200+ voices versus Google's 2,000+, and of 70+ trained languages only 11 are recommended.

**Why it matters:** Meta is buying its way into the voice-agent API market with a price war while the models are still close enough that differentiation is commercial, not benchmark-driven. The delegation architecture (voice model as always-on front, cheaper reasoning backend behind) is converging with what OpenAI and Google ship — and with Inkling Interaction's fork design shipped the same day.

Sources:
- Meta makes the voice model that powers Muse available to developers — The New Stack (Frederic Lardinois), Dec 17, 2026 1:00 PM (full read) — https://thenewstack.io/meta-muse-realtime-voice/
- Techmeme river, Dec 17 2:01 PM ET (#5 on AA Speech-to-Speech Index) — https://www.techmeme.com/river
- Meta Model API product page — https://enterprise.atmeta.com/muse-models/

**Bloomberg: Nvidia pitches non-US clouds a revenue-share deal, keeps the first ~$5/hour of GPU rentals** — Dec 17, 2026

Bloomberg sources say Nvidia is proposing a revenue-share structure to non-US cloud providers: Nvidia takes roughly the first $5/hour of GPU rental revenue, the operator keeps the band between about $5 and $8/hour, and anything above $8/hour is split. The arrangement requires multi-year commitments to deploy Nvidia's latest Vera Rubin 200 chips, with Nvidia retaining legal ownership of the underlying systems rather than selling hardware outright — an ownership shift CEO Jensen Huang previewed in Dec 10 testimony to the House Intelligence Committee ("supply complete, integrated computer systems and retain ownership of them for their entire useful life, giving us visibility into where every system is and who is using it"), framed as a chip-diversion-prevention measure. It is primarily aimed at non-US Vera Rubin shipments, though Nvidia is exploring applying it to some US deployments; details are reportedly still being finalized. It lands the same week Nvidia-backed neoclouds logged setbacks (Firmus's shelved IPO, Nscale halting builds).

**Why it matters:** If it ships, this converts Nvidia's chip-sales model into an infrastructure-annuity model with direct visibility into deployment locations — strategically powerful for export-control enforcement (the scandal that put Commerce Secretary Lutnick before the Senate this very week) and for recurring revenue, but it would squeeze neocloud margins at exactly the moment several of them are struggling.

Sources:
- Nvidia Pitches Revenue Share, Keeps First $5/Hour of GPU Rentals — AI Weekly summary of Bloomberg (Alexis), Dec 17, 2026 2:56 PM EST (full read) — https://aiweekly.co/alerts/nvidia-pitches-revenue-share-keeps-first-5hour-of-gpu-rentals
- Bloomberg original: "Nvidia Floats Multi-Year Revenue-Share With Non-US Clouds, Takes First $5/Hour of GPU Rentals" — Techmeme river, Dec 17 2:05 PM ET — https://www.techmeme.com/river

## Agent tools

**Perplexity launches Perplexity for Engineering — and claims the top Coding Agent Index score via multi-model pairing** — Dec 17, 2026

Perplexity announced Perplexity for Engineering, "a coding agent built for the way engineers want to work, across local development environments, remote machines, and the cloud" — pitched as one "that switches frontier models mid-task, runs on any machine, and keeps working after the laptop closes." Every task runs on the same harness (Code Mode), so context lives outside any single model: an engineer can switch to a different provider's model between two messages and keep the task's history, or pair two models — one writing code, the other reviewing it. Connected Devices links laptops, workstations, and remote Linux/GPU servers (existing SSH configs import), tasks can be tracked from web, Slack, iOS, or Android, and GPU-heavy load tests can be pointed at NVIDIA DGX hardware. Persistent "Teammates" take standing assignments, keep working after the laptop closes, check in via Perplexity or Slack, and take no consequential actions without approval. On the Artificial Analysis Coding Agent Index, Perplexity CLI ranks first at 60.2 — a multi-model configuration with Gemini 4 Carbon writing and Claude Opus 5.5 reviewing (each scores 55 and 58 in its provider's own tool) — and its Terminal-Bench 4.1 pass rates land within two points of native harnesses at cost parity with Antigravity, 21% lower API cost than Codex, and 28% lower than Claude Code. Perplexity says the vast majority of pull requests across its repositories are now authored, reviewed, and merged end-to-end with the product. Available today in the Mac app and the CLI (macOS and Linux) for all Pro and Max plans, with migration paths for Claude Code and Codex chats, skills, and remote MCP servers; enterprise deployments get identity, governance, sharing, and resource-management controls.

**Why it matters:** Perplexity is pushing hard into full coding-agent territory alongside OpenAI's Codex line and Anthropic's Claude Code — and it claims the top independent benchmark score via multi-model pairing rather than one frontier model. The differentiation is orchestration breadth (one harness, many machines, many providers, no lock-in) plus a cost story; mid-task model switching without history loss matters when a task stalls on one provider.

Sources:
- Introducing Perplexity for Engineering — Perplexity blog, Dec 17, 2026 (full read) — https://www.perplexity.ai/hub/blog/introducing-perplexity-for-engineering
- Perplexity launches Perplexity for Engineering — Techmeme river, Dec 17 4:20 PM ET — https://www.techmeme.com/river
- Perplexity turns into coding agent — TestingCatalog, Dec 17, 2026 — https://www.testingcatalog.com/perplexity-turns-into-coding-agent-perplexity-for-engineering/
- Perplexity launches multi-model coding agent — Unite.AI, Dec 17, 2026 — https://www.unite.ai/perplexity-launches-multi-model-coding-agent-for-engineers/

**Anthropic ships quick write (beta): dictate into almost any desktop app, plus live translation on mobile** — Dec 17, 2026

Anthropic launched quick write in beta in the Claude desktop app (Mac, Windows, Linux): click where you want to write, hold a keyboard shortcut, and talk — text appears at the cursor, and Claude tidies self-corrections ("Let's meet at 3, actually, make it 4" becomes "Let's meet at 4"). A second shortcut handles wording help ("Tell him Thursday's fine, but could we do 2?"), and selected text can be rewritten on request. Privacy posture: it only listens while the shortcut is held, takes no screenshots, asks before reading unselected window text unless always-allowed per app/site, doesn't store audio (requests and cleaned dictations are saved as text), and doesn't use dictated content for training unless flagged for safety review. It's in beta on Free/Pro/Max/Ultra plans (not Team/Enterprise yet), doesn't work in terminals or password fields, and may need IT allowlisting. Dictation expands to 60 languages (up from 23) and voice mode to 50 (up from 15). Also new: live translation beta on iPhone/Android (Pro/Max/Ultra, all 50 voice-mode languages — two people can share one phone while Claude translates out loud for both), and voice mode can now execute tasks (a presentation, a document, a spreadsheet update) while the user keeps talking. These join voice conversations in Claude Code, launched in beta earlier this week.

**Why it matters:** System-wide voice dictation turns the desktop client from a window into an OS-level interface layer, and the language expansion plus live translation is a genuine international-user unlock. The privacy design — hold-to-listen, no audio storage, opt-in window reading — is the right pattern and will be the comparison point for every rival voice feature.

Sources:
- Talk instead of type with Claude in more apps and languages — claude.com product update, Dec 17, 2026 (full read) — https://claude.com/resources/articles/talk-instead-of-type
- Use quick write in Claude Desktop — Anthropic Support, Dec 2026 — https://support.claude.com/en/articles/18981055-use-quick-write-in-claude-desktop
- Claude gets quick write — Digital Trends, Dec 17, 2026 — https://www.digitaltrends.com/computing/claude-gets-quick-write-letting-users-dictate-directly-into-almost-any-desktop
- Claude quick write dictation — ZDNet, Dec 17, 2026 — https://www.zdnet.com/innovation/claude-quick-write-dictation-email-voice/
- Techmeme river, Dec 17 2:25 PM ET — https://www.techmeme.com/river

**The Information: Microsoft ended September with ~38M paid Copilot seats and withheld the number as growth slowed** — Dec 17, 2026

Microsoft ended September with about 38 million paid Microsoft 365 Copilot seats, up from roughly 33 million at the end of June — a 15% quarter-over-quarter gain and "the slowest quarterly gain since Microsoft began reporting the figure in January," with net adds of about 5 million versus roughly 13 million the prior quarter. The company did not disclose the number in its October earnings report, breaking a practice followed over the previous three quarters, per The Information's Aaron Holmes. The deceleration lands as Microsoft "faces growing competition from OpenAI, Anthropic and Google in the market for workplace AI tools."

**Why it matters:** Copilot seats are Microsoft's most-watched enterprise AI metric, so the decision to stop citing it mid-cycle is itself a disclosure. Five million net adds a quarter at a 38M base is a maturing market — the enterprise assistant race is shifting from announcement velocity to retention and depth.

Sources:
- Microsoft Withheld 38M Copilot Seat Figure as Growth Slowed — AI Weekly summary of The Information, Dec 17, 2026 1:28 PM EST (full read) — https://aiweekly.co/alerts/microsoft-withheld-38m-copilot-seat-figure-as-growth-slowed
- Microsoft 365 Copilot quarterly subscriber growth slows sharply — Reuters (relaying The Information), Dec 17, 2026 — https://www.reuters.com/business/microsoft-365-copilot-quarterly-subscriber-growth-slows-sharply-information-2026-12-17/
- Techmeme river, Dec 17 12:55 PM ET — https://www.techmeme.com/river

**The Information: Meta CPO Chris Cox's 2027 memo promises Enterprise Muse, WhatsApp business agents, new AI devices** — Dec 17, 2026

An internal memo from Meta chief product officer Chris Cox, obtained by The Information, lays out Meta's 2027 AI agenda: a paid "Muse for Enterprise" for large corporations in H1 2027 (expanding beyond the existing Muse for Small Business tier, with a new sales organization and plans "to work with consulting firms, including Accenture, Deloitte and IBM, to help deploy the technology at large companies"), WhatsApp AI features extended to third-party business agents, "a more business-ready Muse, more WhatsApp products, new AI devices, and a fresh AI model," expanded AI-powered shopping and payments, and more AI wearables. The memo calls for more data-center capacity and "efficiency" work to lower cost per answer, but gives no price, customer list, unit forecast, or confirmed launch date, and contains no direct Cox quote. Separately, Meta is giving employees monthly AI token budgets from January.

**Why it matters:** Meta's consumer-scale distribution (WhatsApp, wearables, feed) is the asset no rival has for agent deployment — but enterprise buying requires a sales motion Meta has never built, hence the Accenture/Deloitte/IBM lifeline. Timing note: the memo lands the same day Meta opened Muse Realtime Voice to developers, weeks after Muse Video 2/Image 2 shipped.

Sources:
- Meta Plans 'Muse for Enterprise' Launch in First Half 2027 — AI Weekly summary of The Information (Jyoti Mann), Dec 17, 2026 2:56 PM EST (full read) — https://aiweekly.co/alerts/meta-cpo-chris-cox-memo-promises-enterprise-muse-whatsapp-ai-agents-and-new-ai
- Meta CPO Chris Cox Memo Promises Enterprise Muse, WhatsApp AI Agents and New AI Devices for H1 2027 — The Information, Dec 17, 2026, Techmeme river 2:45 PM ET — https://www.techmeme.com/river
- Meta plans enterprise version of Muse AI assistant — Reuters (relaying The Information), Dec 17, 2026 — https://www.reuters.com/business/meta-plans-enterprise-version-muse-ai-assistant-first-half-2027-information-2026-12-17/

**Also noted**

- **Ellipsis Health raises $70M Series B** co-led by CVS Health Ventures and Salesforce (with Khosla Ventures, Greensands Equity, AME Cloud Ventures, E12, Mitsui, and Nemours participating) to expand Sage — its AI voice agent that checks in on patients, runs assessments, and handles enrollment and care-management tasks between doctor visits — into more care areas, deeper EHR clinical workflows, and safety/governance infrastructure; 8x growth over the past 12 months. (Businesswire, Dec 17; Axios river 12:11 PM ET) — https://www.businesswire.com/news/home/20261217064709/en/Ellipsis-Health-Raises-$70-Million-Series-B-to-Build-the-AI-C
- **Pocket says it has sold 600K+ AI note-taking devices** — nearly 5x the June figure — with annualized run-rate revenue hitting $200M (up from $100M earlier in 2026) and software now 30–40% of revenue; the YC-backed startup is prepping a work-automation agent for CES. (TechCrunch, Dec 17 12:00 PM EST; river 1:10 PM ET) — https://techcrunch.com/2026/12/17/pocket-says-it-has-sold-600k-devices-as-it-preps-to-launch-an-agent-for-work-automation/
SGLang 6 (SM103 mHC Sinkhorn kernel #59131, Qwen3.8-Flash-Next strict-thinking cookbook #58138, Pi0.5 real-time chunking docs #59136, diffusion frame-rounding docs #59137, CI #58899/#58493). Ollama 9 in-window (openapi docs wave #20387–#20391 + merge #20248, MolmoWeb2 browser actions #20604, mlxrunner qwen4 #20592, Go toolchain #20635; logging cleanup #20639 landed 5:02 PM past close). Codex 20 in-window (--web-search for codex exec #68944, --approvals-reviewer #68935, --service-tier #68914, credential masking #68933, gateway org announcements #68916) + rust-v0.180.0-alpha.3 / rust-v0.179.0-alpha.5.2 alpha tags (CI, not news). ComfyUI 1 (Rodin Rigging/Smart Low-Poly nodes #18544).

## AI security and governance

**Update on previously reported (ledger: lutnick-senate-testimony, Dec 17 12:00 fire): AG Blanche distances himself from Lutnick's "Alice Huang indicted very soon" claim** — Dec 17, 2026

Attorney General Todd Blanche publicly distanced himself from Commerce Secretary Howard Lutnick's Senate testimony that Megaspeed executive Alice Huang and her partner would be indicted "very soon": "He very well could be completely right," Blanche told reporters, "that's not knowledge I have." Lutnick, pressed on whether DOJ had approved his prediction, said he had his sentence cleared but did not specify by whom; a DOJ spokesperson told Axios the department cannot comment on ongoing investigations, and Commerce did not immediately respond. Earlier this month DOJ charged a Chinese executive with helping Megaspeed illegally funnel advanced Nvidia chips to China.

**Why it matters:** A sitting AG contradicting his Cabinet colleague's enforcement timeline on the same day is an unusual public split — and it leaves the chip-diversion prosecution timeline genuinely unresolved heading into the holiday, while the Senate Banking Committee's requested public testimony is still pending.

Sources:
- AG Blanche says he has no knowledge on Alice Huang indictment — Axios (Avery Lotz), Dec 17, 2026, updated through afternoon (full read) — https://www.axios.com/2026/12/17/blanche-alice-huang-indictment-lutnick-testimony
- Todd Blanche denies knowledge of pending charges — The Hill, Dec 17, 2026 — https://thehill.com/homenews/administration/6288399-blanche-lutnick-alice-huang-megaspeed/
- Techmeme river, Dec 17 12:50 PM ET — https://www.techmeme.com/river

**Nvidia closes +11.75% — best day since Huang's reinstatement — as markets rule the Lutnick hearing a non-event** — Dec 17, 2026

US stocks raced back to life Thursday as traders concluded the bipartisan Senate grilling of Commerce Secretary Lutnick produced no smoking gun in the Nvidia scandal: the S&P 500 jumped 3.19%, the Nasdaq surged 4.14%, and the Dow gained 1,058 points (2.21%) — the biggest one-day increase for each major index since Jensen Huang was reinstated as CEO on Nov 23. Nvidia surged almost 12% (Techmeme river: +11.75%), adding roughly $350B in market value; on Kalshi, the odds of Huang being out as CEO by Jan 1, 2028 fell to 45% from 57% early Wednesday. Wedbush's Dan Ives read the testimony as "Jensen is safe for now as CEO" — "the chances Jensen stays on as CEO just went up dramatically in the eyes of the market and bulls"; Interactive Brokers' Steve Sosnick called it "antagonistic but there has been no smoking gun… more of a stalemate." Oracle, CoreWeave, Anthropic, and AMD also surged. The rally comes after Nvidia closed Tuesday 50% below its October all-time high; Ryan Detrick said the stock "was ripe for a big bounce back at any time," but Charles Schwab's Kevin Gordon warned "the stack of evidence is still against the bulls" and it would take more than a day or two to make this a "believable bounce."

**Why it matters:** The market treated the highest-stakes political moment of the Nvidia scandal as de-escalation — but with Lutnick blaming others in the administration, Blanche contradicting the indictment timeline, and committee follow-through pending, the governance overhang that produced a 50% drawdown from the October high is unresolved, not resolved.

Sources:
- Wall Street rallies as Nvidia fears ease and confidence returns to AI trade — CNN (Matt Egan), Dec 17, 2026 (full read) — https://www.cnn.com/2026/12/17/investing/dow-nvidia-lutnick-stocks
- Nvidia stock closes up 11.75%, its best day since Jensen Huang was reinstated — Techmeme river, Dec 17 2:35 PM ET — https://www.techmeme.com/river

## Just missed the window

- **Google to require third-party AI agents to use its MCP servers for Workspace access from Feb 1**, capping "Google Technical Information" retention at 30 days (Android Authority; Techmeme river Dec 17 1:35 AM EST — ~10.5h pre-window, not caught by the 07:00 fire; HN surfaced it in-window at 3:23 PM EST). River-only, not fetched; footnoted once.
- **Sworn statements in the four-state AG lawsuit** (ledger: states-sue-ultrahazardous-ai, Dec 16): former OpenAI and Anthropic researchers accuse both companies of compromising safety to stay competitive (TechCrunch, Rebecca Bellan, river Dec 17 2:20 AM EST — pre-window; The Information follow-up river 10:01 AM EST cites the declarations). River-only, not fetched; footnoted once.

## Coverage notes

- **Verified:** 14 items (4 leads + 6 items + 1 update-framed + 3 also-noted), plus 2 "just missed the window" footnotes. Counting unit = distinct underlying events; the engines sweep counts as one also-noted item.
- **Ledger dedupe:** 4 candidates suppressed as already reported — Gemini Titanium (ledger gemini-titanium-cyber, Dec 16; resurfaced via recap aggregators), Mistral 5 NemoChonk launch-blog re-coverage (river 2:10 PM; ledger mistral-5-nemochonk, Dec 17 morning — same event, official write-up adds no new facts), Physical Intelligence π1 (ledger pi1-robot-model-20.6b, Dec 16; four digest re-covers, all pre-window), and Verge viral GPT-6.3 Astra clips re-coverage (river 3:01 PM; underlying clip wave Dec 15–16, ledger missed:gpt-6.3-astra-shoulder-surf, footnoted once).
- **Dead ends / limitations:** Reddit lane down — anonymous RSS 404s on both sub-new and search endpoints, then 429 rate-limit (two-strike rule; community coverage came from HN instead). Search backend (ddgs) intermittently returned "No results found," falling back to the nous provider. The Information and Bloomberg are paywalled — both verified via full-text AI Weekly summaries plus Reuters relays. HN in-window river was thin (top story 33 points, an essay); the Techmeme river was the primary index.
- **Window discipline:** Inkling Interaction's page is dated Dec 17 without an hour; it was not covered by either prior fire today and surfaced on HN at 3:07 PM EST in-window — anchored on date + corroboration per skill rules. Pocket's TechCrunch piece timestamped 12:00 PM EST exactly — window start, inclusive. The llama.cpp NemoChonk-support commit landed 5:02 PM EST (2 minutes past close) — flagged in the engines note, not counted as an item.