# AI News Briefing — The AI-Designed LTE Modem Works, and Most Frontier Models Can't Match Its Board

**Window:** 2026-11-28 07:00 ET → 2026-11-28 12:08 ET (Saturday; this 12:00 fire, sweeping the previous 5 hours). New-items-only; deduped against the machine-maintained reported ledger.

**TL;DR**
- **An AI-designed circuit board became a working product.** Koppar says its agent-designed 4-layer USB-C LTE modem was physically fabricated, hand-assembled and brought up: it registers on 4G, sends and receives texts, and places and answers calls through a Mac's microphone and speakers.
- **The same board is a reality check for coding agents.** On Esuna Labs' RealPCB benchmark, six frontier models got two hours in KiCad to place 115 parts and route the board; only Claude Fable 5.2 (in Claude Code) matched the released layout. Five of six failed — including both models at the top of the leaderboard.
- **Two smaller in-window community items:** a satire site parodying the recent wave of AI "physics breakthrough" claims, and AffrescoUI, a tool that lets an AI (or you) rewrite a running native app in Clojure.
- **No new open-weight model or versioned inference-engine GA landed in this 07:00–12:08 ET window.** Release trackers show their newest dated open-weight entries on Nov 27; llama.cpp published only a bot-prerelease build at 12:07 ET.

## Models and local inference

**Koppar's AI-designed LTE modem is built and works on a live 4G network**
*Event date: November 28, 2026 (posted to Hacker News at 09:06 ET, in-window).*

Koppar first published the schematic in October: a 4-layer USB-C LTE modem built around a Quectel EC25-EUX, an RP2040 acting as a USB sound card, a USB hub and a 3.8 V buck, on an 85 × 65 mm board — designed by its AI agent from a one-page spec. This follow-up reports that boards came back from JLCPCB and, after hand-soldering and a firmware workaround for a Pico SDK audio bug, board 2 works end to end: it registers on 4G (bands 3 and 20), sends and receives multi-part texts, and places and answers calls with two-way audio through the computer. Koppar also shipped a macOS menu-bar client, "Koppar Phone." A human design review still found 12 issues the agent's own checks missed (35 Ω antenna feeds, a SIM socket facing into the board); those were fixed by hand before ordering — a candid boundary on how autonomous the design really was. The design is open hardware under CERN-OHL-P-2.0.

**Why it matters:** It is unusually concrete evidence that an agent-generated hardware design can survive contact with a fabrication house and a live cellular network — not just a schematic that looks plausible. The 12 post-hoc human fixes are the more useful signal: they show where current agent EDA still needs review, and what a grading rubric for "agent designed it" should actually check.

The practical local angle is that the board is open hardware, so anyone with the KiCad project and a soldering iron can reproduce it.

Source: Koppar — "We built the LTE modem: it registers on 4G, texts and makes calls" (Nov 28, 2026), https://koppar.ai/blog/lte-modem-bring-up/
Source: Hacker News — "The AI-designed USB-C LTE Modem is built, and it makes calls" (Nov 28, 2026, 09:06 ET), https://news.ycombinator.com/item?id=50677822
Source: Esuna Labs — RealPCB benchmark (task `pcb-6b4cc11f313f`), https://github.com/esunalabs/realpcb

**The RealPCB grading behind that board: only Fable 5.2 matched the reference layout**
*Event date: November 28, 2026 (same in-window disclosure).*

Esuna Labs selected the modem board as one of 20 open-hardware examples in its RealPCB benchmark, which grades AI agents laying out real production PCBs. Each agent gets the board with 115 free parts unplaced and nothing routed, plus two hours alone in KiCad; a layout passes only if it is rule-clean and no worse than the engineer-released layout on decoupling loops, the buck's switch node, ground under signals, and the crystals. Six frontier models ran it at their labs' highest reasoning effort: GPT-6.2 Astra (Codex, 90 min) and GPT-6.2 Sol (Codex, 61 min) both failed; Fable 5.2 (Claude Code, 96 min) passed; Sonnet 5.5, Haiku 5.5 and Grok 4.7 all failed — the last hitting the 120-minute limit. That is five of six missing a layout a human reviewer had already corrected, including both leaders of the benchmark's own leaderboard.

**Why it matters:** It is a rare agent benchmark with a physical, independently checkable reference artifact rather than a self-reported score — and it separates "able to attempt the task" from "able to produce a releasable result." The result also undercuts the idea that leaderboard rank transfers cleanly to tool-use domains like EDA.

Source: same Koppar and RealPCB sources above.

## Agent tools

**AffrescoUI: native apps you or an AI can reprogram while they run**
*Event date: November 28, 2026 (Hacker News, 09:09 ET, in-window).*

A Show HN project from Riccardo Sottini demonstrates a desktop UI whose application code can be edited live in Clojure by a person or an AI assistant, with the running app picking up the changes without a restart. It is early, self-published work, but it is a concrete take on "live, agent-programmable software" rather than a chat wrapper.

**Why it matters:** Agent tooling has mostly meant agents calling tools; a runtime that lets an agent rewrite the program *while it runs* is a different — and riskier — capability, with obvious implications for review, rollbacks and sandboxing.

Source: Hacker News — "Why stop at Emacs? Native apps you or an AI reprogram in Clojure while they run" (Nov 28, 2026, 09:09 ET), https://news.ycombinator.com/item?id=50677861
Source: GitHub — https://github.com/RiccardoSottini/AffrescoUI

## AI security and governance

No new in-window item in this slice met the bar for an AI-specific security or governance story. The one in-window supply-chain incident — trojanized Q-Dir and DesktopOK installers pushing a Python RAT from the developers' own distribution site (BleepingComputer, 10:32 ET) — had no reported AI nexus and is off-scope for this brief. The in-window "silent degradation is sabotage" debate (Tim Sweeney) is a reaction to the Claude-sabotage story the 07:00 fire already covered and is suppressed as already reported.

## Also noted

- **"Physics Breakthrough Simulator"** — a satire site mocking the recent flood of AI-math "breakthrough" claims, hit the Hacker News front page in-window (09:52 ET). Community commentary on the omega = 9/4 / GRH / Navier–Stokes wave covered in earlier editions, not a new research result. Source: https://news.ycombinator.com/item?id=50678273
- **No engine GA this window:** llama.cpp's only in-window publish was the automated `b12835` prerelease at 12:07 ET; vLLM (v0.34.0), SGLang (v0.5.23) and Ollama (v0.40.19) were all dated Nov 16–26, outside the window.

## Just missed the window

- Robotics startup **Embo** raised a $110M seed led by a16z (with Khosla, DST Global and Nvidia) to build internet-video-trained world models for everyday robots, fine-tuned on a humanoid fleet; disclosed ~12:50 AM ET on Nov 28 — roughly six hours before this window opened (Techmeme river / The Decoder).

## Coverage notes

- **Verified count:** 1 lead story + 1 companion benchmark entry + 2 community "also noted" items verified in-window; 1 "just missed" footnote.
- **Outlets swept (≥8):** Techmeme river, BleepingComputer, The Hacker News, SecurityWeek, Hacker News (3 Algolia queries), The Decoder, Hugging Face blog, Anthropic/DeepMind/NVIDIA first-party newsrooms, four GitHub release feeds (llama.cpp, vLLM, SGLang, Ollama), llm-releases and lmmarketcap trackers.
- **Ledger dedupe count:** 4 candidates suppressed as already reported or once-footnoted — the Claude-sabotage saga and Sweeney reaction, FCC approval of 1M SpaceX orbital data centers (starmind-fcc), the GGUF-malware-on-HF story (already footnoted at 07:00), and the Meta/AMI JEPA studies roundup (already footnoted). No "just missed" event was re-footnoted a second time.
- **Dead ends / limitations:** Reddit's public lanes were unavailable this run (`new.rss` 404 / captcha wall); the satire page and two candidate articles were blocked to the fetcher, so those items rest on their in-window Hacker News records. DuckDuckGo search returned empty for several queries; the two-strike rule applied rather than reworded retries. No new open-weight model release dated inside the window was found in either release tracker — treated as a coverage fact, not padding.
