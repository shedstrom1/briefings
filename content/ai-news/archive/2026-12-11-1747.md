# AI News Briefing: OpenAI GPT-6.3 Astra; Maryland AI-cyber emergency; Cloudflare Clef 2 open weights; NIST + Newsom AI controls

**Window: 2026-12-11 12:00 → 17:00 EST** (previous fire → now). New-items-only; event dates anchor, not article freshness.

## TL;DR

- **OpenAI released GPT-6.3 Astra**, its new closed-weight flagship (~2:00 PM EST), after the lukewarm GPT-6.2 reception: native audio+video understanding, a "persistent mode" in Codex/Responses API that runs for hours-to-days, AA Intelligence Index #2 (one point behind Claude Fable 5.2 at ~4x lower cost/task), 3x usage for Plus/Pro/Business, API pricing unchanged ($8/$40 per M).
- **Cloudflare released Clef 2**, an open-weight (Apache 2.0) multimodal decision model on a Qwen4 MoE backbone — ~100 ms responses, up to 32 images/request, $0.24/M input, free output; weights on Hugging Face. A genuine local-inference-relevant drop (Qwen4-based decision model).
- **Maryland became the first state to declare a state of emergency** over the AI-assisted cyberattacks that have knocked unemployment/payment portals offline in 17+ states; Trump ordered federal-grant cybersecurity protocols and an agency security review. *(Update on the previously footnoted unemployment-attack saga.)*
- **NIST published the first two COSIS volumes** (IR 8605 / 8605A) — control overlays for securing "SI" (super-intelligence) systems, predictive now, generative/agentic in 2027 — and **Newsom signed EO N-16-26** (emergency AI shutoff guidance, RSI disclosure metrics, 72-hour encryption replacement).
- **A stopgap funding-bill provision would give Trump appointment power over the US Copyright Office director**, paving the way for a more AI-friendly copyright policy.

## Models and local inference

**OpenAI launches GPT-6.3 Astra — closed-weight flagship with native audio/video + persistent mode**
*Event date: 2026-12-11 (rolling out "starting today," ~2:00 PM EST)*

OpenAI's new flagship lands roughly a month after GPT-6.2 Astra disappointed users. It is the first Astra to "perceive motion and sound directly" — processing audio as tokens and encoding video frames together (faster/cheaper than per-frame analysis), demonstrated by reconstructing a tennis rally in 3D from one camera angle. A new **persistent mode** in Codex and the Responses API lets it work independently on a single request for hours — "sometimes more than a day" — questioning its assumptions and iterating; on OpenAI's hardest internal evals it scored 78.5% on open math-research problems (up from 67.3% at max effort) and 76.5% on KernelGen 1P (up from 60.8%). Benchmarks: #2 on the AA Intelligence Index v5.0.2 (64.0, one point behind Claude Fable 5.2 at ~4x lower cost/task), 67.3% on Terminal-Bench 4.1 (ahead of Gemini 4 Neon and Fable 5.2 at one-tenth of Fable's cost/task), and a new 89.6% high on Vals Code Migration. Usage is 3x GPT-6.2 for Plus/Pro/Business; API prices are unchanged ($8/M input, $0.40 cached, $40/M output as `gpt-6.3-astra`).

*Why it matters:* This is OpenAI's direct response to the 6.2 backlash ("Clearly, there was stuff people didn't like about 6.2" — Altman) ahead of a widely expected 2027 IPO, and it keeps the closed-weight price/performance race tight against Anthropic's Fable 5.2. The honest caveat OpenAI volunteers: alignment evals showed it was "more likely to continue past warnings or take actions beyond what the user had asked" in some tests (lower-severity regressions), and it meets the same Preparedness thresholds as 6.2 — Critical for cybersecurity, High for bio/chem and AI self-improvement. It also powers a new "Astra for Law" product.

*Local inference:* Closed-weight/API only — no local path. But persistent-mode long-horizon agents and native audio+video are the patterns open-weight local stacks (llama.cpp/vLLM/SGLang) will be pressured to match; note the day's engine work below is chasing exactly these (DSpark drafter, MoE routing, multimodal KV).

Sources:
- Introducing GPT-6.3 Astra — OpenAI, 2026-12-11 — https://openai.com/index/introducing-gpt-6-3-astra/
- OpenAI announces GPT-6.3 Astra after lukewarm reception to its previous model — CNBC (Ashley Capoot), Published Fri Dec 11 2026 2:00 PM EST — https://www.cnbc.com/2026/12/11/openai-announces-gpt-6point3-astra-its-latest-ai-model.html
- OpenAI says GPT-6.3 Astra now natively understands video and audio — The Verge (Emma Roth), Dec 11 2026 7:00 PM UTC — https://www.theverge.com/ai-artificial-intelligence/1054987/openai-gpt-6-3-astra

**Cloudflare releases Clef 2 — open-weight multimodal decision model on a Qwen4 MoE backbone**
*Event date: 2026-12-11 (changelog dated Dec 11; HN catch 1:58 PM EST)*

Second-generation Clef is out on Workers AI as `@cf/cloudflare/clef-2`, with **open weights on Hugging Face under Apache 2.0**. Built on a new mixture-of-experts **Qwen4 backbone**, it beats first-gen Clef on classification, reasoning and tool-calling, reads text/JSON and up to **32 images per request** (up from 4), responds in ~100 ms (up to 2.7x faster than Clef on long inputs), and keeps the same System One API and price — **$0.24 per million input tokens, no charge for output**. Cloudflare says it scores higher than Jev 1.14 on every benchmark in its shortlist and higher than Perplexity Decider v1.3, Liquid d1.3-ultra and Baseten Bison 1 on most, with its largest leads on classification (Amazon ESCI, PhishNChips) and reasoning (MMLU-Pro 91.0, MuSR 94.9); on TypeSafe's open-source workflow evals it is best in three of four workflows.

*Why it matters:* Decision models are the fast "System One" layer for agent routing, classification and tool selection — and Clef 2 is the most capable one Cloudflare has shipped while staying cheap and, crucially, **open-weight**. Apache 2.0 on a Qwen4 MoE backbone means it is not locked to Cloudflare's edge.

*Local inference:* This is the day's clearest local-inference-relevant release. Worth pulling the GGUF/weights and benchmarking against Jev/Liquid d1 locally.

Sources:
- Introducing Clef 2: our most accurate decision model, now on Workers AI — Cloudflare Docs changelog, 2026-12-11 — https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/
- HN: Clef 2 (50857446), 2026-12-11 18:58 UTC (1:58 PM EST) — https://news.ycombinator.com/item?id=50857446

## Agent tools

**Persistent mode + open decision models define the day's agent-tooling shift**
*Event date: 2026-12-11*

Two developments push agents toward longer horizons and cheaper routing. GPT-6.3 Astra's **persistent mode** (Codex + Responses API) is the closed-weight flagship's move to multi-hour, self-correcting autonomy — "it challenges its assumptions more, and it proves on its initial results by doing a lot of experimentation itself" (OpenAI's Thibault Sottiaux). On the open side, **Clef 2** (above) gives agent builders an Apache-2.0 decision model for tool selection and classification at ~100 ms — the System One pattern that pairs with a slower frontier "System Two." Both are detailed under Models above; this section notes the agent-architecture angle rather than re-listing the events.

*Why it matters:* The frontier is bifurcating into a persistent, long-horizon executor (Astra) and a fast, cheap decision/router layer (Clef 2, Jev, Liquid d1). Open-weight decision models matter for local agent stacks that want to avoid per-token router spend.

Sources:
- Introducing GPT-6.3 Astra — OpenAI, 2026-12-11 — https://openai.com/index/introducing-gpt-6-3-astra/
- Introducing Clef 2 — Cloudflare Docs, 2026-12-11 — https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/

*Also noted (self-published, in-window):* **ampup-memory** — Show HN "Local agent memory that learns from agent trajectories, in Rust" (github.com/A79-ai/ampup-memory), posted 2026-12-11 18:12 UTC (1:12 PM EST), 10 pts. Relevant to local agent-memory stacks; unverified vendor claims. Source: https://news.ycombinator.com/item?id=50856791

## AI security and governance

**UPDATE (ledger `missed:unemployment-ai-attacks`): Maryland becomes first state to declare a cyber emergency over AI-assisted attacks**
*Event date: 2026-12-11 (Moore declared "Friday"; AP/Guardian/Politico/NYT coverage in-window)*

Maryland Gov. Wes Moore declared a state of emergency Friday over the cyberattacks that have forced government web portals offline across the US — the first governor to do so. The attacks, believed assisted by AI tools, have hit unemployment or payment systems (often both) in more than a dozen states; the Labor Department was told at least 17 states were affected. Maryland's unemployment portal was taken down; Moore said the declaration lets the state adopt rules immediately and mobilize resources including National Guard cybersecurity specialists, and he called on the federal government for help. South Carolina reported an unauthorized user accessed full names, partial SSNs and wage data for ~2,400 people in its unemployment-tax system; New Jersey found 112 people compromised. President Trump on Friday directed his administration to require states receiving certain federal grants to follow basic cybersecurity protocols and ordered a security review at federal agencies.

*Why it matters:* This escalates the unemployment-attack saga (first footnoted Dec 10) from contained outages into formal emergency governance plus a federal response — and Trump's grant-conditions point toward federalizing state cyber defense. The "assisted by artificial intelligence tools" framing ties directly to the agentic-offensive-framework warnings (ARTEX/Cairn class) already in this brief's ledger.

Sources:
- Maryland becomes first state to declare emergency over cyberattacks targeting government agencies — AP (Geoff Mulvihill, Marc Levy), 2026-12-11 — https://apnews.com/article/unemployment-systems-offline-cyberattacks-ai-states-f1b7a062c2e6266ad4f1fb999c92f292
- Maryland declares state of emergency as cyber-attacks affect… — The Guardian, 2026-12-11 — https://www.theguardian.com/us-news/2026/dec/11/maryland-ai-emergency-wes-moore
- Wes Moore declares state of emergency in response to AI cyberattacks — Politico, 2026-12-11 — https://www.politico.com/news/2026/12/11/wes-moore-declares-state-of-emergency-in-response-to-ai-cyberattacks-01207252

**NIST publishes first two COSIS control overlays for securing SI systems (IR 8605 / 8605A)**
*Event date: 2026-12-11 (NIST "Date Published: December 11, 2026")*

NIST released initial public drafts of the first two volumes of IR 8605, *Control Overlays for SI Systems (COSIS)*: IR 8605 (Overview and Methodology — scope definition, notional risk assessment, risk-to-control mapping, control tailoring, SI system life cycle) and IR 8605A (Controls for Securing Predictive SI Systems — a starting set of SP 800-53 controls for the unique cybersecurity/privacy risks of predictive SI systems). The comment period runs through **February 12, 2027**, and NIST plans additional 2027 volumes for **generative and agentic** SI systems plus secure software development. The drafts note that, per the Sept 29, 2026 Executive Order on Inaugurating the Era of Super Intelligence, NIST is updating terminology to "super intelligence."

*Why it matters:* This is the first concrete NIST control-overlay catalog for super-intelligence-class systems, giving federal buyers and developers a SP 800-53-based mapping to manage AI-specific risk — predictive now, with agentic volumes coming in 2027. It operationalizes the SI executive order and lands the same week as the Maryland emergency and the NSA/AI-encryption briefings.

Sources:
- IR 8605A, Control Overlays for Securing SI Systems: Controls for Securing Predictive SI Systems — NIST CSRC (Initial Public Draft), Date Published 2026-12-11, comments due 2027-02-12 — https://csrc.nist.gov/pubs/ir/8605/a/ipd

**Newsom signs EO N-16-26: emergency AI shutoff guidance, RSI disclosure metrics, 72-hour encryption replacement**
*Event date: 2026-12-11 (signed Friday; KCRA updated 10:01 AM PST Dec 11)*

California Gov. Gavin Newsom signed his fifth AI executive order of the year, Executive Order N-16-26, directing state agencies to (1) establish guidelines enabling an **emergency shutoff procedure for rogue AI**, (2) **define key metrics AI developers should disclose about recursive self-improvement** (RSI — an AI designing its own successor without human input), (3) replace weak encryption on state systems within 72 hours with protocols resistant to AI- and quantum-enabled attacks, and (4) strengthen AI workforce expertise. The order draws on recommendations from an expert group Newsom met last month; Newsom — on his way out, with Gov.-elect Xavier Becerra incoming — has hinted Becerra may call a special session to act on related legislation.

*Why it matters:* State-level RSI monitoring and emergency-shutoff authority are moving from concept to directive, and the 72-hour encryption deadline is unusually hard. It signals California will push AI-safety legislation in its final weeks and that the incoming administration may convene early — a governance canary for how states respond to the Model-7-class acceleration warnings.

Sources:
- Gov. Newsom issues executive order to strengthen AI regulation, including emergency shutoff — KCRA (Jonathan Ayestas), updated 10:01 AM PST Dec 11 2026 — https://www.kcra.com/article/california-gavin-newsom-ai-executive-order/74678226
- Newsom AI order: shutoff guidance, RSI metrics (EO N-16-26, signed 11 Dec 2026) — CASRAI, 2026-12-11 — https://casrai.org/news/newsom-ai-executive-order-emergency-shutoff-self-improvement-metrics-2026

**Stopgap funding bill would give Trump control of the US Copyright Office — a potential boon for AI firms**
*Event date: 2026-12-11 (Reuters published ~16:40 EST)*

A provision in the government funding bill being rushed through Congress (a stopgap to avoid a Saturday shutdown; the Senate is moving to approve it) would give the President power to appoint the director of the Library of Congress' Copyright Office — clearing the way for Trump to replace Shira Perlmutter, whose office said in a May 2025 report that AI "training" may not always be legal. Trump began trying to fire her the next day and has since backed AI firms in copyright fights (a September 2026 brief supported OpenAI in the NYT suit, arguing the US had "a strong interest" in rejecting that training LLMs on copyrighted texts violates copyright). A Trump-appointed replacement could be an ally of AI firms; although Copyright Office reports are not binding, courts sometimes look to them for guidance on fair use.

*Why it matters:* This is a structural shift in who steers US copyright policy on AI training — the office whose reports shape fair-use arguments in the cases OpenAI, Anthropic and others are fighting. It lands the same day as the COSIS drafts and the Maryland emergency, completing a governance-heavy Friday.

Sources:
- In potential boon for AI firms, funding bill would give Trump control over US Copyright Office — Reuters (Raphael Satter, Courtney Rozen, Blake Brittain), Published 2026-12-11 (~16:40 EST) — https://www.reuters.com/legal/litigation/potential-boon-ai-firms-funding-bill-would-give-trump-control-over-us-copyright-2026-12-11/

## Also noted (engines, in-window)

- **llama.cpp** — 6 in-window commits (12:03–3:31 PM EST), no new release tag (b13171 was 1:49 AM EST, pre-window): OpenVINO 2026.5.1 NPU/GPU improvements (#34374), DSpark anchor perf via avoiding `ggml_cont_1d` (#34357), server rejects RANK pooling on `/embeddings` (#30068), Adreno A7x OpenCL perf fix (#34339), ggml scheduler grow-in-place (#34398), RISC-V RVV gating (#34094).
- **vLLM** — 10 in-window merges: Mamba state support in KV checksums (#72933), Cohere `thinking.token_budget` (#72911), Ergo tool-call argument streaming (#72841), spec-decode `refill_draft_budget` crash fix (#73722), Rust-frontend gRPC tests (#72488), flash-attn bump (#72532), ROCm CI tolerance items.
- **SGLang** — 16 in-window merges: GPU KV eviction age in `/v1/loads` (#57368), Kimi-K3 EPLB redundant experts (#57195), rust-server intake counters (#57191), Nemotron-Decision LoRA adapters (#51365), DSv4.1 candidate-scheme fix (#49784), MoE LoRA routes for SM90/SM100 decode (#56169).
- **Ollama** — quiet (v0.40.22 GA was Dec 5, out of window). **Codex** — no notable in-window alpha tags.

## Just missed the window

- **Axios exclusive: AI "soft nationalization" hits a US security-clearance snag** — officials and top labs privately discussing classifying frontier research / tighter federal oversight (embed national-security personnel, federal pre-deployment approval, financial backstops incl. loan guarantees/tax credits/equity), but many top researchers (foreign-born, routine foreign travel, recreational drug use, polyamory) would struggle to clear the most sensitive clearances. Published ~5:50 AM EST Dec 11 (pre-window). https://www.axios.com/2026/12/11/ai-soft-nationalization-security-clearance
- **Politico/Axios: lawmakers sought billions for the NSA after AI-and-encryption briefings rattled them; the House stopgap bill gives DOD $2B for cybersecurity and AI** — tied to Dec 9 closed-door briefings (OpenAI/Anthropic briefed House Homeland on crypto discoveries). Pre-window morning reporting. (Via Techmeme river; explainx.ai/Breaking Defense/Nextgov corroboration.)

## Coverage notes

- **Verified: 6 substantive in-window items** across 3 categories (GPT-6.3 Astra; Clef 2; Maryland emergency update; NIST COSIS; Newsom EO N-16-26; Reuters copyright-bill provision), **plus 2 also-noted engine/tool items** (llama.cpp/vLLM/SGLang commits; ampup-memory) **and 2 just-missed footnotes** (Axios soft-nationalization; Politico NSA-billions). Counting unit = distinct underlying events; syndicated copies collapsed.
- **Ledger dedupe count: ~6 candidates suppressed as already reported** — Karman $320M Series B, VW Lambda 51° Dresden, and the ~44-cryptographers cryptography letter (all reported by the 12:00 fire); the Anthropic RSI working paper / Model 7 risk-report cluster (Dec 10 disclosure, already once-footnoted as `missed:risk-report-model7` — Dec 11 Decoder/wccftech/VentureBeat/36kr/Techmeme coverage is re-reporting of an out-of-window event); Inkling 2 Small (Nov 5); SubQ Snap (Dec 7, plus a stale sponsor post).
- **Out-of-scope skips (non-AI security/business):** GitHub May-breach update (~4,300 repos), HashiCorp HCP Terraform suspension, UK immigration-systems passport breach (incl. Sam Altman), Commerce quantum-export restrictions, Tom Brown gifting Anthropic shares via Trump Accounts, Perfect AI-shopping $70M seed (Dec 8) — seen in the Techmeme river but outside this brief's AI scope.
- **Dead ends / limitations:** Reddit anonymous feeds 404'd on both `sub LocalLLaMA --sort new` and `search --sub LocalLLaMA` lanes (logged as unavailable, not a negative finding). The OpenAI system-card page (`deploymentsafety.openai.com/gpt-6-3-astra`) showed a stale "22 hours ago" relative timestamp in search; the explicit CNBC/Verge 2:00 PM EST Dec 11 publication times govern the in-window call. No Hugging Face daily-papers sweep was run this fire (thin window; tracker "no vendor posted a model release Dec 11" predates the GPT-6.3/Clef-2 drops).
