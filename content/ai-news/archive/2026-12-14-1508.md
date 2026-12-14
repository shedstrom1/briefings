# AI News Briefing — Dec 14, 2026: DeepSeek V4.1-Flash-1214 (Ascend-trained), Google's free Gemini agent, Perplexity $35B

**Window:** 2026-12-14 07:00 → 12:39 EST (5h 39m, previous fire → now). New items only; ledger-deduped against `reported.md`.

**TL;DR**
- **DeepSeek released V4.1-Flash-1214** — an MIT-licensed open-weight checkpoint with big agentic/computer-use gains (Terminal-Bench 4.1: 39.2 → 61.1), trained on unnamed Nvidia GPUs **and Huawei's Ascend 950DT**, and openly "building towards recursive self-improvement."
- **Google launched a free consumer Gemini agent** (morning rundown, background errands, business calls, Google Pay checkout) and made **Gemini Live agentic** — tasks keep running after you hang up. A direct shot at Meta Muse; first in the US/Canada/Australia/Korea.
- **Perplexity closed a round at a $35B valuation** with "substantial backing" from Nvidia (up from $20B in August); revenue up 4.5× YoY, burn down 47%, enterprise now 48% of revenue.
- **Local-inference engines were busy:** three new llama.cpp builds (b13264/65/67) + 18 commits, vLLM added a DeepSeek-V4.1-Flash-1214 serving recipe, 10 SGLang commits.

## Models and local inference

**DeepSeek ships V4.1-Flash-1214 — an MIT open-weight agentic checkpoint trained partly on Huawei Ascend**
*Event date: Mon Dec 14, 2026 (public release ~07:28 EST; announced on X, Hugging Face and DeepSeek's API changelog).*

DeepSeek released **V4.1-Flash-1214**, the third checkpoint of its V4.1-Flash family, as free MIT-licensed weights on Hugging Face (48 safetensors shards). It is a post-training upgrade to the September V4.1-Flash — a ~550B-parameter MoE whose causal encoder-decoder architecture activates just 8B (input) / 16B (output) parameters per pass — and DeepSeek says the main gains are on agent and computer-use tasks. On **Terminal-Bench 4.1** it jumps **39.2 → 61.1** (closing on OpenAI's GPT 6.2 Sol at 61.5, still behind Anthropic's Claude Opus 5.5 at 66.4); **OSWorld V2.1** computer-use goes **74.9 → 83.3**; on a private 65-problem Tsinghua research-math set it scores **65.7** (vs Opus 5.5's 81.3, GPT 6.2 Sol's 86.2). All scores are DeepSeek's own.

Two things stand out beyond the numbers. First, the **hardware disclosure**: DeepSeek named **Huawei's Ascend 950DT** — alongside unnamed Nvidia GPUs — in the first line of its API changelog as part of the training run. That matters because US export controls bar Nvidia from selling its top chips into China, and Bloomberg's Saritha Rai notes Washington has told foreign data-center firms they need a license to serve Nvidia chips to Chinese AI customers. Second, the tone: DeepSeek said it is **"building towards recursive self-improvement,"** citing two internal benchmarks, one of which measures kernels the model writes specifically for the Ascend 950DT. The model now runs multiple tool calls in parallel and can read your screen and work in the background inside agent harnesses like Claude Code and Codex. TNW places the drop on the opening day of the Miami G20 summit, the day before President Trump hosts Xi Jinping for dinner.

**Why it matters:** This is the strongest open-weight agentic release yet from a Chinese lab, and it doubles as a sovereignty signal — training credits to Huawei's Ascend under export controls underline China's push for a domestic AI-compute stack. The MIT license plus same-price API availability makes it an easy frontier-adjacent option for agent builders, and the "recursive self-improvement" framing previews how lab marketing is shifting from static benchmarks to self-improvement narratives that regulators will watch.

But the 8–16B active-parameter design, aggressive KV-cache compression, MIT license and a same-day vLLM serving recipe (#74276, below) make it a realistic multi-node / heavy-offload local-servicing candidate and a strong API alternative.

*Sources:*
- Hugging Face — `deepseek-ai/DeepSeek-V4.1-Flash-1214` model card (last modified 2026-12-14): https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214
- Interconnects (Florian Brand & Nathan Lambert), "Latest Open Artifacts #26," Dec 14: https://www.interconnects.ai/p/latest-open-artifacts-26-new-deepseek
- The Next Web (Ana Maria Constantin), Dec 14: https://thenextweb.com/news/deepseek-huawei-nvidia-chips-v4-1-flash-1214
- Bloomberg (Saritha Rai) via Techmeme river, Dec 14 9:10 AM ET: "DeepSeek says it trained V4.1-Flash-1214 using unnamed Nvidia chips and Huawei Ascend 950DT GPUs"

**Local-inference engines: three new llama.cpp builds + a DeepSeek-1214 vLLM recipe** *(also noted)*
*Event date: Mon Dec 14, 2026 (07:00–12:39 EST window).*

llama.cpp cut three new builds inside the window — **b13264 (07:48), b13265 (08:08), b13267 (11:03 ET)** — on top of 18 in-window merges. Highlights relevant to local serving: a **PTQ1_0 ternary quantization** type at group 128 (#29672), a **Vulkan dequant+transpose fast path** for Q5_1/Q5_0/Q4_1/IQ4_NL KV caches (#34371), **reverb-tts** model support (#34638), and MoE-cache support for experts in non-host-memory CPU buffers (#34635). **vLLM** merged 21 in-window commits, including an opt-in **DeepSeek-V4.1-Flash-1214 serving recipe (#74276)** — the engine track for the lead model above — plus a Kimi-K3.1-Pro GB300 preset (#74338) and SigLIP2 NaFlex embedding support (#72034). **SGLang** merged 10 (Qwen4 tool-result media alignment #55562, kimi-k3 MoE autotune #56011, MOSS-Image FFN sharing #57665). **Ollama** was quiet (latest release v0.40.22, Dec 5).

**Why it matters:** Same-day engine support (a vLLM recipe) for a new MIT open-weight checkpoint is what makes it practically servable the moment weights drop, and the llama.cpp quantization / KV-cache work keeps pushing what fits on consumer GPUs.

*Sources:* GitHub commit + release feeds for `ggml-org/llama.cpp`, `vllm-project/vllm`, `sgl-project/sglang`, `ollama/ollama` (fetched via GitHub API, Dec 14 window).

## Agent tools

**Google launches a free consumer Gemini agent — and makes Gemini Live agentic**
*Event date: Mon Dec 14, 2026 (Google Keyword post by Josh Woodward; Gemini app launch on X at 12:02 PM ET; Wired 12:01 PM ET).*

Google opened a **"personal, proactive"** Gemini agent to consumers — a new Agent tab in the Gemini app that holds one continuous conversation, sends a morning rundown of inbox/calendar priorities and schedule clashes, and pings you only when something is worth it (an unpaid invoice before a late fee, a double-booking). It can **call businesses** (US, Canada, Australia, New Zealand), **sign in via Google Password Manager**, and **check out with Google Pay** (US only), with the user confirming messages and purchases by voice or one tap. Background web work runs in "dedicated, hardware-isolated virtual machines" on Google Cloud's Agent Compute Engine. It's free, rolling out first in the **US, Canada, Australia and South Korea** across Android/iOS/web/macOS/Windows, with more countries early next year; reading your texts requires a Google AI plan.

The same day, **Gemini Live became agentic** on a new Gemini 4 Live model: list several errands in one breath, point your camera at a shelf to fill a Google Sheet, share your screen to research flights — and it **keeps working across Gmail, Calendar, Drive, Docs and Sheets after you lock your phone**. Google says daily Gemini Live users have doubled in six months and voice responses are 30%+ faster; the Live update is free in 70+ languages across 190+ countries (UK/EEA excluded for now).

**Why it matters:** This is Google's consumer answer to the assistant race — one free, already-signed-in personal agent wired into Gmail/Calendar/Drive/Photos — and it targets **Meta Muse** (35M+ downloads since its September launch), Anthropic's Claude Duet and OpenAI's dots. VP of Labs Josh Woodward framed it around helping people "know stuff and do stuff," and the hardware-isolated-VM execution model is a notable containment choice for an agent that acts on your behalf. (Distinct from the enterprise Gemini-agent global rollout reported Dec 9 — ledger: `gemini-agent-minis-global`.)

*Sources:*
- Wired (Reece Rogers), "Google Takes on Meta's Muse With Gemini Agent," Dec 14 12:01 PM ET: https://www.wired.com/story/google-takes-on-metas-muse-with-gemini-agent/
- 9to5Google (Abner Li), Dec 14: https://9to5google.com/2026/12/14/gemini-live-agentic-google-messages/
- CellCog (Nitish Garg), Dec 14 — citing Google's Keyword post "Meet the new Gemini agent, built to stay steps ahead" (Josh Woodward, Dec 14) and the Gemini app X launch: https://cellcog.ai/blog/google-new-gemini-agent/

**Perplexity closes at a $35B valuation with "substantial backing" from Nvidia**
*Event date: Mon Dec 14, 2026 (CEO Aravind Srinivas year-end update on X; Bloomberg/Techmeme 12:20 PM ET).*

Perplexity closed a funding round at a **$35B valuation** with "substantial backing" from **Nvidia**, per CEO Aravind Srinivas's year-end update on X; he did not disclose the raise size, Nvidia's stake, or other investors. The mark is **75% above** the company's last known round ($20B in August 2025, after $14B in May and $18B in July) and confirms August reports (The Information) that Nvidia was in talks to back Perplexity at more than $30B. Srinivas's metrics: revenue **up 4.5× YoY**, cash **burn down 47%**, gross margins **up 19 points**, **more than 50% of revenue now usage-based**, and enterprise customers now **48% of revenue** including **52 of the Fortune 100**. The company has processed **more than one quadrillion tokens** this year, and **74% of those went to agent tasks** in Perplexity Computer and Teammates. He said Perplexity is now "post-training work agents for the enterprise with multi-agent and persistence capabilities," and its research "will contribute to improving Nemotron open weights."

**Why it matters:** The round cements Nvidia's equity-plus-chips loop into the AI-search layer (Perplexity runs cloud search on Nvidia GPUs) and reframes Perplexity from answer engine to enterprise work-agent vendor — the 74%-of-tokens-are-agentic figure is one of the clearest public signals yet that agent workloads, not chat, now dominate inference demand. Worth watching: two Comet-browser cases in San Francisco (Amazon's shopping-agent suit, a privacy class action) and a planned 2028 IPO that would force the dollar figures this thread omitted.

*Sources:*
- The Next Web (Cristian Dina), Dec 14: https://thenextweb.com/news/perplexity-35bn-valuation-nvidia-srinivas
- Bloomberg (Micah Barkley) via Techmeme river, Dec 14 12:20 PM ET: "Aravind Srinivas says Perplexity closed a financing deal 'with substantial backing' from Nvidia at a $35B valuation; it was last valued at $20B in August"

## AI security and governance

**Unsealed court documents reveal Meta's "Project Vellum": buy the books, cut the spines, scan them**
*Event date: Mon Dec 14, 2026 (Politico, Hassan Ali Kanu, 7:15 AM ET).*

Internal records show Meta contemplated spending as much as **$80 million on 1 million books in roughly two weeks**, with staffers writing "we're also starting to impact global supply of scanners." The initiative's details "have not been previously reported," and it is now at the center of multiple lawsuits alleging the scan-and-destroy operation was a way to feed copyrighted work to AI models without licensing or compensating authors.

**Why it matters:** This is the most concrete public look yet at how a frontier lab scales training data around adverse copyright rulings — physical-book arbitrage instead of digital piracy — and it strengthens publishers'/authors' litigation posture by putting internal Meta memos on the record. The "impact global supply of scanners" line hints at market-level side effects of AI data acquisition that no one has priced in.

*Sources:*
- Politico (Hassan Ali Kanu), "'Project Vellum': Inside Meta's effort to train AI on millions of books — without paying the authors," Dec 14 7:15 AM ET: https://www.politico.com/news/2026/12/14/project-vellum-inside-metas-effort-train-ai-on-millions-of-books-without-paying-the-authors

**FT analysis: US states passed 181 AI laws across 40 jurisdictions in 2026 — a tracker counts 115** *(also noted)*
*Event date: Mon Dec 14, 2026 (Financial Times analysis, via Techmeme river 7:00 AM ET).*

A Financial Times analysis published Dec 14 counted **181 AI laws passed across 40 US states in 2026**, despite federal preemption threats and heavy Big Tech lobbying — with Congress gridlocked, statehouses have become the main arena. The nonprofit **Transparency Coalition's** own tracker is lower: **115 new AI-related laws across 30 states** between Jan 1 and Oct 15, 2026 (up ~58% from 73 in 2025). The gap reflects different definitions and cutoff dates. The Coalition says 14 states enacted chatbot-safety measures, 8 restricted insurers' use of AI to deny care, and 5 limited AI psychotherapy chatbots.

**Why it matters:** With no federal AI law, the practical rulebook for AI products is being written state by state — a compliance patchwork that labs and startups must navigate, and a check on Washington's deregulatory posture. (A year-in-review aggregate analysis rather than a single Dec 14 disclosure event; included as governance context.)

*Sources:*
- FourWeekMBA (Gennaro Cuofano), Dec 14 — corroborating the FT count and the Transparency Coalition tracker: https://fourweekmba.com/de/ai-ft-counts-181-state-ai-laws-in-2026-a-tracker-says-115/
- Financial Times, Dec 14 (paywalled), via Techmeme river 7:00 AM ET: "Frustrated by federal inaction, US state lawmakers passed 181 AI laws across 40 states in 2026"

## Just missed the window
*(Disclosed just before the 07:00 EST window open; footnoted once per ledger rule.)*
- **Perimeter Compute raised a $41M seed led by Prelude Ventures** — builds GPU inference hubs in metro-area buildings for low-latency access to frontier models. (Ventureburn via Techmeme river, Dec 13 11:55 PM) — *missed:perimeter-compute-41m*
- **LiteLLM raised $24.7M** (seed + Series A led by Kleiner Perkins; says it hit $25M ARR) — open-source AI model-routing service. (Axios / Lucinda Shen via Techmeme river, Dec 13 11:35 PM) — *missed:litellm-24-7m*
- **A UN panel published a report detailing 10 risk areas of AI for children**, including sexual exploitation and privacy violations, to help guide safety regulation. (New York Times / Cecilia Kang via Techmeme river, Dec 14 6:35 AM) — *missed:un-panel-ai-children*

## Coverage notes
- **Verified this run: 6 qualifying items** (2 lead stories, 2 secondary items, 2 also-noted) plus **3 "just missed" footnotes** (excluded from the qualifying count). One entry per underlying event.
- **Ledger dedupe: 6 candidates suppressed as already reported** — the five items from the 07:00 fire (Amodei "60 Minutes" interview, South Korea "AI for All," MementoAI "Click," Sindlhauser delisting, NemesisIIS patch-Tuesday update) and a New York Times 10:10 AM re-coverage of the Nvidia–Nscale credit-guarantee talks (ledger: `nvda-nscale-credit-guarantee` Oct 29 / `nscale-wv-sale` Dec 10). No repeat "just missed" footnotes.
- **Out-of-scope in-window items not chased:** JPMorgan/ASML MATCH-Act revenue-risk analysis (WSJ 10:55 AM, paywalled analyst note); Applied Digital v. Nscale CRO trade-secret suit (FT, 12:40 PM — after window); UK PM Burnham on FSB attributing a summer cyberattack on UK energy infrastructure (FT 9:30 AM — non-AI cyber); Europol Akira-ransomware takedown (CyberScoop 11:40 AM — non-AI); ClickHouse $500M Series E (Bloomberg 9:20 AM — non-AI-specific).
- **Dead ends / limitations:** (1) **Reddit community lane unavailable** — the `reddit-reading` skill's `reddit.py` is missing from this install's skills tree, and Reddit `.rss` endpoints returned 403 through the fetch gateway; community signal was taken from the Hacker News river instead (HN Algolia, in-window stories ≥40 points). (2) **FT and Bloomberg are paywalled** — the FT state-laws count is corroborated via FourWeekMBA/Techmeme, and the Bloomberg Perplexity/DeepSeek items via Techmeme river timestamps + TNW/unite.ai copies. (3) The **ddgs** search backend returned intermittent "No results found" errors and fell back to the nous provider; searches still resolved. (4) The DeepSeek **Tsinghua research-math set is private**, so that score cannot be independently checked (TNW notes this).