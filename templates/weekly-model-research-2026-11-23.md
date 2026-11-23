# Weekly Model Research — Week of 11/23 - 11/29, 2026

**Research Date:** 2026-11-23
**Researcher:** Claude (scheduled cloud routine)
**Previous report:** `templates/weekly-model-research-2026-11-16.md`

---

## Run Notes / Limitations (read first)

- `tools/model-monitor.py` **still does not exist** (7th week in a row). `python3 tools/model-monitor.py --research` fails with `No such file or directory`.
- Direct access is still blocked. `curl` to `ollama.com/library` and `huggingface.co/api/models` returns HTTP `000` because the egress proxy rejects it. **Every finding below comes from web-search snippets**, mostly third-party aggregators. Verify tags, sizes and benchmarks on https://ollama.com/library before acting.
- The sandbox has no Ollama and no GPU, so nothing was pulled or benchmarked.
- The fix is unchanged: allow `ollama.com`, `huggingface.co` and `github.com` in the cloud environment's network settings, and either create `tools/model-monitor.py` or drop that step from the routine.

---

## PHASE 1 — Findings (since 2026-11-16)

### 1. Qwen3.5-9B (`qwen3.5:9b`): re-surfaced as the obvious control / candidate ★ most actionable this week
- **Sources:** https://ollama.com/library/qwen3.5:9b ; https://ollama.com/library/qwen3.5:9b-q4_K_M ; https://ollama.com/library/qwen3.5:9b-q8_0 ; https://huggingface.co/unsloth/Qwen3.5-9B-GGUF ; https://codersera.com/blog/xiaomi-mimo-v2-6-flash-distill-9b-guide-2026/ ; https://tech-insider.org/jetbrains-mellum-2-1-12b-moe-coding-agents-2026/
- **Not new.** It's an official library model with ~16–24M pulls and a default Q4_K_M tag of **6.6 GB**. Other tags: q8_0 is 11 GB and mxfp8 is 12 GB. It's natively multimodal (text and image).
- **Why it matters now:** this week's coverage makes clear that both of our top two candidates are measured *against* Qwen3.5-9B:
  - **MiMo-V2.6 9B is an SFT of Qwen3.5-9B** and is essentially flat against it on SWE-bench Verified (61.1 vs 60.0, vendor numbers). Its gains are on Terminal-Bench and in-house agentic evals.
  - **Mellum2.1 trails Qwen3.5-9B** on SWE-bench Verified (47.0 vs 50.0 in Tech-Insider's table) and on Terminal-Bench 2.1 (17.4% vs 21.7%). Its advantage is speed (~2x throughput, 2.5B active).
  - Note that sources disagree on Qwen3.5-9B's SWE-V score (60.0 in Xiaomi's table, 50.0 in Tech-Insider's), probably because of different harnesses. Either way it's at or above both candidates on that benchmark.
- **Assessment:** **Add it to CONSIDER TESTING as #1, the baseline of the coding test.** It's the same download size as MiMo 9B, it's the upstream general-purpose model, and it also takes image input, so it could double as a `llava` replacement. If it doesn't clearly beat qwen2.5-coder:7b, neither of its derivatives is likely to justify the switch. Previous reports should have flagged this earlier. They mentioned Qwen3.5-9B only as a comparison baseline.

### 2. Inkling 2 Mini (Thinking Machines): new open weights, Nov 20, in the Ollama library
- **Sources:** https://thinkingmachines.ai/news/inkling-2-mini/ ; https://ollama.com/library/inkling-2-mini ; https://venturebeat.com/technology/thinking-machines-wows-with-inkling-2-mini-looped-transformer-model-that-runs-locally-on-laptops ; https://www.marktechpost.com/2026/11/21/thinking-machines-inkling-2-mini-looped-transformer/ ; https://dev.to/kargatharaaakash/run-inkling-2-mini-on-a-32gb-mac-today-official-setup-scores-and-caveats-1dlj ; https://traictory.com/news/2026-11-21-inkling-2-mini-thinking-machines ; https://atomic.chat/blog/guides/how-to-run-inkling-2-mini-locally ; https://explainx.ai/blog/inkling-2-mini-thinking-machines-cyberbench-laptop-november-2026
- **Details:** A 26.4B-total sparse MoE with a "looped" design: 12 of its 24 layers run three times per token. Active params are given as **5.4B** on the Ollama page and 3.4B in one news piece. It's Apache 2.0 and needs **~20 GB** at the default quant, so a **32 GB Mac** or a DGX Spark. GGUF builds come from Unsloth and llama.cpp. One source says Ollama support is Apple-silicon-only for now, via the v0.40.17 pre-release.
- **Self-reported scores:** SWE-bench Verified 79.2%, SWE-bench Pro v2 (Hard) 77.9%, DeepSWE v1.1 48.2%, MCP Atlas 82.7%. Its Artificial Analysis Index of 20.1 is roughly tied with Qwen3.8-27B. **Weak spots:** knowledge (AA-Omniscience −8.6, 63.4% non-hallucination) and MultiChallenge 50.0%. The vendor warns that reasoning can get stuck in loops. Traictory's headline: it "leads the charts it drew and ties on the one it did not".
- **Assessment:** **This is the most significant new local-class release this month, but only for ≥32 GB machines.** It goes into the 32 GB tier next to `flint:40b` and competes with qwen3.8:27b. It's a plausible local substitute for some `coding/complex` Claude calls on a 32 GB Mac. **WAITLIST** until independent evals appear and non-Apple Ollama support lands. Not relevant to the 8–16 GB default lineup.

### 3. MiMo-V2.6 9B: no new independent data
- **Sources:** https://computingforgeeks.com/xiaomi-mimo-v2-6-pro-flash/ ; https://codersera.com/blog/xiaomi-mimo-v2-6-flash-distill-9b-guide-2026/ ; https://apxml.com/models/mimo-v2-6-distill-qwen-9b ; https://alphasignal.ai/news/xiaomi-s-mimo-v2-6-runs-locally-at-5-84-gb-coding-scores-triple
- The ComputingForGeeks DevOps test (weak) is still the only hands-on result. ApX lists no evals. AlphaSignal cites **5.84 GB** for a local quant, against the 6.6 GB library tag.
- **Assessment:** Given finding #1, MiMo 9B is now framed as *"Qwen3.5-9B plus agentic SFT"*. Test it only if Qwen3.5-9B looks promising, to see whether the SFT adds anything on our tasks. **Moves down to #3.**

### 4. Mellum2.1 Thinking (12B-A2.5B): no new independent data
- **Sources:** https://tech-insider.org/jetbrains-mellum-2-1-12b-moe-coding-agents-2026/ ; https://www.marktechpost.com/2026/10/08/jetbrains-releases-mellum2-1-a-12b-moe-open-model-for-coding-agents/ ; https://rits.shanghai.nyu.edu/ai/jetbrains-ships-mellum2-1-a-12b-open-model-for-coding-agents/ ; https://huggingface.co/JetBrains/Mellum2-12B-A2.5B-Thinking
- New context: JetBrains' own tables show it **behind Qwen3.5-9B** on SWE-V and Terminal-Bench. One summary says it "still trails Qwen3.5-9B on hard agentic software tasks and knowledge". Its selling point is ~2x serving throughput.
- **Assessment:** Still worth testing as the **speed** option, but no longer the presumed quality winner. **#2.**

### 5. Qwen 4: Qwen4-Max launched Nov 16, API only
- **Sources:** https://felloai.com/qwen-4/ ; https://www.yottalabs.ai/post/qwen-4-release-date-what-is-known-how-to-prepare-2026 ; https://www.yottalabs.ai/post/qwen-4-27b-release-date-specs-hardware-what-is-known-2026 ; https://www.mindstudio.ai/blog/qwen-open-source-commitment ; https://rits.shanghai.nyu.edu/ai/qwen-restates-its-open-weight-promise-max-tier-still-closed/ ; https://www.betterclaw.io/blog/qwen-4-vs-qwen-3-8
- **Details:** Qwen4-Max is hosted and closed-weight; Artificial Analysis lists its weights as unavailable. Alibaba says "open-weight, smaller-scale models from the Qwen4 series will soon be released". The 27B tier is named as the first open release, but there's no date, licence or size. There's no `qwen4` Ollama tag.
- **Assessment:** No change. Still watch for a small or coder Qwen 4. (Last week's report treated "API launch Nov 11" claims as unreliable. The actual API launch was Nov 16.)

### 6. Ollama runtime
- **Sources:** https://guthlabs.ai/news/story/ollama-04016-04017-preview-2026-11-10 ; https://iphonewired.com/jailbreak/1200357/ ; https://releasebot.io/updates/ollama ; https://en.wikipedia.org/wiki/Ollama ; https://ollamaherd.com/guides/ollama-release-notes
- v0.40.16 (Nov 9) is the latest *stable* release: it adds Ripple Preview, fixes `ollama launch claude` routing, and cuts Qwen3.8 Flash Next memory use on Apple silicon by ~27 GiB. v0.40.17 is still a **pre-release (rc)** and reportedly adds inkling-2-mini (Apple silicon). There's no v0.40.18 yet. Wikipedia still says v0.40.14, which is stale.
- **Action:** Upgrade to v0.40.16 if you're on an older version. You'll need ≥0.40.15 for `mimo-v2.6`.

### 7. Other library additions noted this week (not new, already tracked)
- **Sources:** https://www.morphllm.com/best-ollama-models ; https://localaimaster.com/blog/best-ollama-models ; https://www.orcarouter.ai/blog/ripple-preview-ollama-library-entry
- `lfm3` (1.7B, 256K ctx, ~1.1–1.7 GB), `ripple-preview` (65B), `qwen3.8` tags, `autotrust-jev` (Apple silicon only). These are unchanged from previous weeks.

### 8. Mistral / Gemma / DeepSeek / Llama
- **Sources:** https://opper.ai/model-releases ; https://en.wikipedia.org/wiki/Mistral_AI ; https://llmgateway.io/timeline/2026 ; https://blog.mean.ceo/new-ai-model-releases-news-november-2026/
- **Mistral:** Large 4 went GA with open weights on ~Nov 5 (or Oct 29, sources disagree). It's server-scale and already on the SKIP list. There's no new Mistral Small and no update to the `mistral` 7B.
- **Gemma:** Nothing new. The latest is still Gemma 4 12B (June).
- **DeepSeek:** Nothing new since V4.1-Flash-1017. A community "uncensored" variant (Nov 9) is irrelevant. One blog *forecasts* a DeepSeek release around today (Nov 23); it's unconfirmed, so check next week.
- **Llama:** Nothing new.

### 9. HF trending
- **Sources:** https://presenc.ai/research/huggingface-trending-models-november-2026 ; https://huggingface.co/models?sort=trending
- I found no digest for this week. In the Nov 13 snapshot, 7 of the top 20 models are Qwen-based; the rest are datasets/assets plus Tencent TailorRig. There's no small coder, writer or vision model that isn't already tracked. (Inkling 2 Mini will very likely be trending now, but I couldn't confirm it.)

### 10. Arena text leaderboard
- **Sources:** https://arena.ai/leaderboard/text ; https://arena.ai/leaderboard/overview ; https://lzwjava.github.io/top-ai-text-models-arena-rankings-en
- **Nov 18:** Gemini 4 Carbon (High) led at 1526, ahead of Gemini 4 Argon, Gemini 4 Neon and Meta Muse Wonder Max. **Nov 20 snapshot:** Claude Fable 5.2 (Max) was #1 at 1529. The top open-weight models are still Kimi K3 (Max), GLM-5.2/5.3 and MiMo-V2.6-Pro, all ≥700B-class. **No impact on local picks.**

### 11. Vision / OCR scan
- **Sources:** https://featherless.ai/models/lightonai/LightOnOCR-3-4B ; https://aiweekly.co/alerts/numind-releases-apache-20-4b-vision-model-for-document-extraction ; https://huggingface.co/Qwen/Qwen3-VL-4B-Instruct ; https://rits.shanghai.nyu.edu/ai/minicpm-v-4-6-a-1-3b-multimodal-model-built-for-phones/
- I found nothing new with a confirmed November date. Possible specialised OCR picks for `image/medium` are **LightOnOCR-3-4B** and **NuExtract3 4B** (Apache 2.0, structured extraction); both are Qwen3.5-based, release dates unconfirmed. Neither has an official Ollama tag that I could verify. **WAITLIST.**

### 12. Unverified item
- **POCKET-27B-Pi (VIDRAFT):** a dev.to post describes a 16.5 GB Q4 GGUF of a Qwen3-based 27B coding agent (https://dev.to/ai_openfree_b23025ef075cf/pocket-27b-pi-running-a-27b-coding-agent-on-a-single-24gb-gpu-with-a-165gb-gguf-file-2ce7). A follow-up search found nothing else. **SKIP**, because it's a community release with no evals.

### 13. Specific candidates from the routine prompt
| Candidate | Status this week |
|---|---|
| qwen2.5-coder:14b | No change. Superseded in the ~7–10 GB class by qwen3.5:9b / derivatives. SKIP. |
| deepseek-r1 variants | No new small distills. SKIP. |
| mistral-small/large | Large 4 open weights GA (~Nov 5), server-scale. No new Small. SKIP. |
| llama3.3 | No new variants. SKIP. |
| gemma4 | No new release. KEEP. |
| llava | Candidates: qwen3.5:9b (multimodal, doubles as coder), qwen3-vl:4b, lfm3-vl. OCR-specific: LightOnOCR-3-4B / NuExtract3 (waitlist). |
| starcoder2 / granite-code | No updates. SKIP. |
| new code-specific models | **Inkling 2 Mini** (32 GB tier). No new ≤16 GB coder. |

**Honest summary:** There was one real release in the local-ish class (Inkling 2 Mini, 26B, needs 32 GB). The other change is analytical: re-reading the benchmarks shows that **both candidates at the top of our list are measured against Qwen3.5-9B and don't clearly beat it on coding**. So the plain `qwen3.5:9b` library model should be the first thing tested against qwen2.5-coder:7b. Everything else is unchanged.

---

## PHASE 2 — Performance Analysis (task logs)

| Item | Result |
|---|---|
| `templates/task-log-*.md` (excluding template) | **0** |
| Other logs | `task-log-week-1.md` (repo root): unchanged unfilled template, last touched 2026-05-18 |
| Real tasks logged in last 4 weeks | **0** |
| Tasks by model / success rate | **N/A** (no data) |

**Honest summary:** This is the **7th consecutive week with no data**. Every recommendation still rests on vendor or aggregator claims.

---

## PHASE 3 — Model Recommendations (This Week)

**KEEP (No Changes)**
- qwen-1.5b (qwen2.5-coder:1.5b): simple tasks.
- qwen-7b (qwen2.5-coder:7b): default coder. Still untested against anything.
- mistral: writing.
- gemma4: data/analysis/writing-simple.
- llava: until a vision replacement is tested.

**CONSIDER TESTING** (priority order, reshuffled)
1. **`qwen3.5:9b`** (NEW to list) → `qwen-7b` slots, and possibly `llava`. `ollama run qwen3.5:9b` (official, 6.6 GB, ~+2 GB over qwen2.5-coder:7b). It's the upstream baseline that both MiMo 9B and Mellum2.1 are benchmarked against, and it scores ≥ both on SWE-bench Verified per vendor tables. It's also multimodal, so one model could cover coding and vision.
2. **Mellum2.1 Thinking (12B-A2.5B)**: the speed option. `ollama run hf.co/JetBrains/Mellum2.1-12B-A2.5B-Thinking-GGUF:Q4_K_M`. ~+2.5 GB. Keep it only if it's noticeably faster at acceptable quality.
3. **MiMo-V2.6 9B** (`mimo-v2.6:9b`): only if #1 looks good, to check whether the agentic SFT helps. Raise `num_ctx`.
   *Test 1–3 against qwen2.5-coder:7b on the same 2–3 real tasks; start with #1 alone if time is short.*
4. **`lfm3-audio`** → `media/medium` audio (~2 GB).
5. **qwen3-vl:4b vs `lfm3-vl`** → `llava` (skip if qwen3.5:9b handles images well enough).
6. **32 GB+ machines only:** **Inkling 2 Mini** (`inkling-2-mini`, ~20 GB, Apple silicon via the Ollama 0.40.17 pre-release) and **Recursive Flint** (`flint:40b`). These are candidates for `coding/complex`, to cut Claude calls.

**WAITLIST**
- **Inkling 2 Mini** (NEW): until independent evals land and stable Ollama supports it on non-Apple hardware. Promote to testing on a 32 GB Mac.
- **LightOnOCR-3-4B / NuExtract3 4B** (NEW): OCR-specialised `image/medium`. Waiting for confirmed Ollama tags.
- **pplx-decider-flash / autotrust-jev / LFM3 d1 / nimble-v3**: ML router.
- **Nemotron 3.5 Bolt E4B**: vision fallback.
- **Spark-X2.6-4B, lfm3 (1.7B), Gemma 4 E2B**: simple tier.
- **MiniCPM-V-4.7-35B-A3B, qwen3.8:27b, Muse Glimmer 30B, Qwen 4 27B (unreleased)**: 24 GB tier.
- **Ripple-65B Preview**: ≥48 GB.

**SKIP**
- Qwen4-Max (closed, API only) — **new**, POCKET-27B-Pi (unverified) — **new**, Mistral Large 4 (open weights GA, server-scale), Inkling 2 Small (594B), LongCat-2.5 (1.6T), GLM-5.3, Kimi K3 / K3.1 Pro, DeepSeek V4.1 Flash / -1017, MiMo-V2.6 Pro/Flash, qwen2.5-coder:14b, granite-code, starcoder2.

**STORAGE OPTIMIZATION**
- Current usage: **unknown**, because `ollama list` can't run in the sandbox. The estimated default lineup is ~1 GB (qwen 1.5b) + 4.7 GB (qwen 7b) + 4.1 GB (mistral) + gemma4 + 4.7 GB (llava). Run `ollama list` locally to fill this in.
- Potential: **if qwen3.5:9b wins coding *and* handles images, remove both qwen2.5-coder:7b (4.7 GB) and llava (~4.7 GB) for a single 6.6 GB model, a net saving of ~2.8 GB.** Keep only the winning coder after the test.

---

## PHASE 4 — Decision Tool Changes

**No changes to `tools/model-selector-automated.py`.** Nothing has been tested locally and there are no task logs.

Candidate changes, pending a local test:
- If `qwen3.5:9b` (or Mellum2.1 / MiMo 9B) beats qwen2.5-coder:7b: change `coding/medium`, `coding/complex`, `data/medium` and `security/medium` from `qwen-7b` to the winner.
- If `qwen3.5:9b` is adequate on images: change `image/simple` and `image/medium` from `llava` to `qwen3.5:9b`.
- If `lfm3-audio` works: change `media/medium` to `("lfm3-audio", 0, "Speech-to-text / text-to-speech")`.

Open tool issues (carried over):
1. Model names (`qwen-1.5b`, `qwen-7b`) are aliases, not real Ollama tags.
2. Keyword detection is order-dependent.
3. `media/medium` routes audio to a text-only coder.

---

## Next Week Focus
1. **Needs the user, on a local machine:** run `ollama pull qwen3.5:9b` and compare it against qwen2.5-coder:7b on 2–3 real coding tasks plus one image task, then log the results in `templates/task-log-week-N.md`. This one test could simplify the lineup. Blocked for 7 weeks.
2. **2026-11-30 run:** check for the forecast DeepSeek release, Qwen 4 small/open tiers, Ollama v0.40.17 going stable (and whether non-Apple builds support Inkling 2 Mini), and independent evals of Inkling 2 Mini.
