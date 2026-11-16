# Weekly Model Research — Week of 11/16 - 11/22, 2026

**Research Date:** 2026-11-16
**Researcher:** Claude (scheduled cloud routine)
**Previous report:** `templates/weekly-model-research-2026-11-09.md`

---

## Run Notes / Limitations (read first)

- `tools/model-monitor.py` **still does not exist** (6th week in a row). `python3 tools/model-monitor.py --research` fails with `No such file or directory`.
- Direct access is still blocked. `curl` to ollama.com/library and huggingface.co/api returns HTTP `000` (the egress proxy rejects it). **Every finding comes from web-search snippets**, mostly third-party aggregators. Verify tags, sizes and benchmarks on https://ollama.com/library before acting.
- The sandbox has no Ollama and no GPU, so nothing was pulled or benchmarked.
- The fix is unchanged: allow `ollama.com` and `huggingface.co` in the cloud environment's network settings, and either create `tools/model-monitor.py` or drop that step from the routine.

---

## PHASE 1 — Findings (since 2026-11-09)

### 1. MiMo-V2.6 9B — library tag CONFIRMED, first third-party test is weak ★ most relevant update
- **Sources:** https://benchlm.ai/best/ollama-models ; https://www.morphllm.com/best-ollama-models ; https://computingforgeeks.com/xiaomi-mimo-v2-6-pro-flash/ ; https://www.gradually.ai/en/ai-models/mimo-v2.6-distill-qwen-9b/ ; https://benchmarklist.com/models/xiaomi-mimo-v2.6-distill-qwen-9b/ ; https://codersera.com/blog/xiaomi-mimo-v2-6-flash-distill-9b-guide-2026/
- **Tag:** Library listings now show `mimo-v2.6:9b` with vision, tools and thinking, at **6.6 GB** (some listings say 6.6–8.7 GB depending on quant), added Nov 3. This settles last week's open question about the official tag. It's ~+2 GB over qwen2.5-coder:7b (~4.7 GB), not the ~+1 GB estimated last week.
- **First non-vendor data point:** ComputingForGeeks ran the 9B distill locally at Q4_K_M on a small DevOps / infrastructure-as-code task set. It scored **1/3**, against 3/3 for MiMo-V2.6-Pro, and the author recommends a larger model for IaC work. The sample is tiny, but it's the first independent signal and it's negative.
- **Other notes:** Xiaomi presents the 9B as a *research starting point* rather than a production model. The default Ollama context is small, so agent/coding use needs a higher `num_ctx`. SWE-bench Verified 61.1 is still vendor-only, and there's still no head-to-head against qwen2.5-coder:7b.
- **Assessment:** It stays in CONSIDER TESTING, but **moves down from #1 to #2**, behind Mellum2.1. A local three-way test is still the only way to decide.

### 2. Inkling 2 Small (Thinking Machines) — open weights released Nov 12
- **Sources:** https://the-decoder.com/thinking-machines-inkling-2-small-claims-top-spot-among-western-open-weight-models/ ; https://casrai.org/news/thinking-machines-inkling-2-small-open-weights-2026 ; https://www.orcarouter.ai/blog/inkling-2-small-open-weights-download ; https://runelab.ai/en/blog/post/what-is-inkling-2-small ; https://openrouter.ai/thinkingmachines/inkling-2-small:free
- **Details:** 594B total / 17B active MoE (8 of 384 experts), Apache 2.0, ~394 GB checkpoint (plus an MXFP8 variant of ~623 GB). It's described as the top Western open-weight model. "Small" refers only to its position within the Inkling family.
- **Assessment:** Not runnable locally. **SKIP.** Note: OpenRouter has a free tier, which could serve as an occasional Claude alternative for complex slots (out of scope for this framework).

### 3. LongCat-2.5 (Meituan) — MIT weights released (~Nov 9–15)
- **Sources:** https://x.com/Meituan_LongCat/status/2119793531393040462 ; https://www.longcatai.org/news/longcat-2-5 ; https://casrai.org/news/meituan-longcat-2-5-open-weights-release-2026 ; https://dev.to/paullovelace/longcat-25s-weights-are-now-open-a-16t-parameter-agent-model-trained-without-a-single-nvidia-50ko ; https://ai-tldr.dev/releases/meituan-longcat-2-5/
- **Details:** 1.6T total / ~48B active, natively multimodal, focused on agentic coding, 1M context, MIT licence. The reference serving path targets Huawei Ascend NPUs. Sources disagree on the exact release date.
- **Assessment:** Not runnable locally. **SKIP.**

### 4. Ripple-65B Preview — now in the Ollama library (`ripple-preview`)
- **Sources:** https://www.orcarouter.ai/blog/ripple-preview-ollama-library-entry ; https://www.mindstudio.ai/blog/new-open-weight-models-roundup
- **Update:** The Ollama library lists 7 tags (e.g. `65b-q4_K_M`, `65b-mlx-bf16`). Self-reported Terminal-Bench 2.1 is 80.5. One roundup claims it "runs on a MacBook or DGX Spark", which in practice means a high-RAM Mac. It still needs ~40 GB at Q4, and dense 65B is slow.
- **Assessment:** Unchanged. **WAITLIST for a ≥48 GB machine. Wait for independent evals.**

### 5. Recursive Flint (`flint:40b`) — still vendor-only
- **Sources:** https://www.mindstudio.ai/blog/recursive-flint-swe-bench-scores ; https://techjacksolutions.com/?p=99389 ; https://www.orcarouter.ai/blog/flint-40b-a2-5b-local-coding ; https://aiweekly.co/alerts/recursive-opens-flint-a-40b25b-moe-coder-hitting-897-on-swe-bench-pro-v2-under
- **Update:** Artificial Analysis still has no Flint entry and there's no third-party reproduction. New caveat: its "SWE-bench Pro **v2**" (89.7%) is a different benchmark from the SWE-bench Pro other labs report, so the numbers aren't comparable. Even the vendor-side comparison concedes that dense Qwen3.8-27B scores higher on a six-benchmark mean.
- **Assessment:** Unchanged. **MEDIUM. Only for ≥32 GB VRAM / ≥36 GB Mac.**

### 6. Qwen 4 — still not shipped
- **Sources:** https://tech-insider.org/qwen4-four-variants-no-confirmed-open-weights-alibaba-2026/ ; https://www.yottalabs.ai/post/qwen-4-27b-release-date-specs-hardware-what-is-known-2026 ; https://www.betterclaw.io/blog/qwen-4-vs-qwen-3-8
- **Details:** It was previewed Sept 22 in four tiers (Max / Flash / Plus / **27B open-weight**). It's still "in training", with no date, licence or weights, and it isn't in the Ollama library. Two outlier sites claim earlier releases (June 2026, or an API launch on Nov 11); I treated those as unreliable.
- **Assessment:** Watch. A Qwen 4 27B would land in the 24 GB tier, not the default coder slot. Any small Qwen 4 coder would be the event to watch for.

### 7. DeepSeek V4.1-Flash-1017 — trending on HF, not new, not small
- **Sources:** https://technode.com/2026/10/19/deepseek-releases-v4-1-flash-1017-with-stronger-coding-and-agent-capabilities/ ; https://epoch.ai/models/deepseek-v4-1-flash-1017 ; https://recipes.vllm.ai/deepseek-ai/DeepSeek-V4.1-Flash
- **Details:** An Oct 17 refresh of V4.1-Flash (~763B, MIT), with stronger agent scores and shorter outputs. There are no new small distills.
- **Assessment:** **SKIP** (same as previous weeks).

### 8. Ollama runtime
- **Sources:** https://releasebot.io/updates/ollama ; https://en.wikipedia.org/wiki/Ollama ; https://freedom.tech/project/ollama/
- Version reporting is still inconsistent: Wikipedia says v0.40.14 (Nov 3), a release-history page lists v0.40.16 / v0.40.17, and aggregators cite v0.40.15 for MiMo support. I couldn't find release notes for v0.40.17. Check https://github.com/ollama/ollama/releases before upgrading. There are no runtime changes that affect the current lineup.

### 9. HF trending (2026-11-11 digest)
- **Sources:** https://github.com/datnguyenquy94/news-radar/issues/1055 ; https://huggingface.co/models?sort=trending
- **Qwen3.8-27B** is still #1 (~5th week). The rest are LTX-2.5 (video), DeepSeek-V4.1-Flash-1017, Inkling-2-Small, Kimi-K3.1-Pro, and FLUX.2 / Qwen-Image-2.1 variants (image). **No new small coder, writer or vision model trending.**

### 10. Arena (formerly LMArena) text leaderboard — Nov 11 snapshot
- **Sources:** https://arena.ai/leaderboard/chat/text?license=open-source ; https://www.developersdigest.tech/benchmarks/lmarena ; https://www.benchleader.com/benchmarks/lmarena_text
- Overall #1 is **Gemini 4 Carbon (High)** at ~1526 (preliminary), ahead of Gemini 4 Argon at ~1522. The top open-weight models are **Kimi K3 (Max) 1487**, Kimi K3.1 Pro 1485, GLM-5.3 1482 and MiMo-V2.6-Pro 1480. All are ≥700B-class. **No impact on local recommendations.** (GLM-5.3 is new since last week's GLM-5.2 mention, and it's also huge.)

### 11. Specific candidates from the routine prompt
| Candidate | Status this week |
|---|---|
| qwen2.5-coder:14b | No change. Superseded by Mellum2.1 / MiMo 9B (16 GB class). SKIP. |
| deepseek-r1 variants | No new small distills. V4.1-Flash-1017 is ~763B. SKIP. |
| mistral-small/large | No new release. SKIP. |
| llama3.3 | No new variants. SKIP. |
| gemma4 | No new Google release. Gemma 4 E2B (4.6 GB, text+image+audio) is listed as a small pick. KEEP. |
| llava | Replacement candidates unchanged: qwen3-vl:4b, lfm3-vl, Bolt E4B. Note: `mimo-v2.6:9b` also takes image input. |
| starcoder2 / granite-code | No updates. SKIP. |
| new code-specific models | No new *local-size* coder this week. Ripple now in the library (too big). Inkling 2 Small / LongCat-2.5 are server-scale. |

**Honest summary:** It was a quiet week for local models. All three headline releases (Inkling 2 Small 594B, LongCat-2.5 1.6T, Ripple-65B in the library) are too big for this framework. The only actionable change is that **MiMo 9B's tag is confirmed, but its first independent test was poor (1/3)**, so Mellum2.1 moves back to the top of the test list. The rest of the lineup is unchanged.

---

## PHASE 2 — Performance Analysis (task logs)

| Item | Result |
|---|---|
| `templates/task-log-*.md` (excluding template) | **0** |
| Other logs | `task-log-week-1.md` (repo root): unchanged unfilled template from 2026-05-18 |
| Real tasks logged in last 4 weeks | **0** |
| Tasks by model / success rate | **N/A** (no data) |

**Honest summary:** This is the **6th consecutive week with no data**. Every recommendation still rests on vendor or aggregator claims. Phase 2 of this routine can't do anything until real tasks are logged.

---

## PHASE 3 — Model Recommendations (This Week)

**KEEP (No Changes)**
- qwen-1.5b (qwen2.5-coder:1.5b): simple tasks.
- qwen-7b (qwen2.5-coder:7b): default coder. Nothing has been tested against it yet.
- mistral: writing.
- gemma4: data/analysis/writing-simple.
- llava: until a vision replacement is tested.

**CONSIDER TESTING** (priority order, reshuffled)
1. **Mellum2.1 Thinking (12B-A2.5B)** → `qwen-7b` slots. `ollama run hf.co/JetBrains/Mellum2.1-12B-A2.5B-Thinking-GGUF:Q4_K_M`. ~+2.5 GB. Moved up because its active-param count (2.5B) should also be fast.
2. **MiMo-V2.6 9B** → same slots. `ollama run mimo-v2.6:9b` (tag confirmed, 6.6 GB). ~+2 GB. **Moved down**: the first independent test scored 1/3 on DevOps tasks. Raise `num_ctx` when testing. *Test 1 and 2 together against qwen2.5-coder:7b on the same 2–3 real tasks.*
3. **`lfm3-audio`** → `media/medium` audio work (licence confirmed: free under $10M revenue). ~2 GB.
4. **qwen3-vl:4b vs `lfm3-vl`** → replace `llava`.
5. **Recursive Flint (`flint:40b`)** → coding/complex, **only on ≥32 GB VRAM / ≥36 GB Mac**.

**WAITLIST**
- **pplx-decider-flash (4B) / autotrust-jev:9b / LFM3 d1 / nimble-v3**: an ML router to replace the selector's keyword matching.
- **Nemotron 3.5 Bolt E4B**: fallback vision candidate.
- **Spark-X2.6-4B**, **lfm3 (1.7B text)**, **Gemma 4 E2B**: simple tier.
- **MiniCPM-V-4.7-35B-A3B**, **qwen3.8:27b / Muse Glimmer 30B**, **Qwen 4 27B (when released)**: 24 GB tier.
- **Ripple-65B Preview (`ripple-preview`, now in library)**: ≥48 GB machine only.

**SKIP**
- Inkling 2 Small (594B) — **new**, LongCat-2.5 (1.6T) — **new**, GLM-5.3 — **new**, Kimi K3.1 Pro (2.8T), Kimi K3, Mistral Large 4, DeepSeek V4.1 Flash / -1017, MiMo-V2.6 Pro/Flash, LTX-2.5, qwen2.5-coder:14b, granite-code, starcoder2.

**STORAGE OPTIMIZATION**
- Current usage: **unknown** (`ollama list` can't run in the sandbox).
- Potential: llava → qwen3-vl:4b or lfm3-vl saves ~1–2 GB. qwen2.5-coder:7b → Mellum2.1 costs ~+2.5 GB (→ MiMo 9B costs ~+2 GB). lfm3-audio adds ~+2 GB. Only keep the winning coder after testing.

---

## PHASE 4 — Decision Tool Changes

**No changes to `tools/model-selector-automated.py`.** Nothing has been tested locally, there are no task logs, and the only new evidence about a replacement candidate (MiMo 9B) was negative.

Candidate changes, pending a local test (unchanged):
- If Mellum2.1 (or MiMo 9B) beats qwen2.5-coder:7b: change `coding/medium`, `coding/complex`, `data/medium` and `security/medium` from `qwen-7b` to the winner.
- If `lfm3-audio` works: change `media/medium` to `("lfm3-audio", 0, "Speech-to-text / text-to-speech")`.

Open tool issues (carried over):
1. Model names (`qwen-1.5b`, `qwen-7b`) are aliases, not real Ollama tags.
2. Keyword detection is order-dependent.
3. `media/medium` routes audio to a text-only coder.

---

## Next Week Focus
1. **Needs the user, on a local machine:** run the coding test of qwen2.5-coder:7b vs Mellum2.1 vs `mimo-v2.6:9b` on 2–3 real tasks, and log the results in `templates/task-log-week-N.md`. Without this, the routine can't change anything. This is the 6th week it has been blocked on it.
2. **2026-11-23 run:** watch for a Qwen 4 release (especially any small or coder tier), independent Flint/Ripple evals, and more third-party MiMo 9B results.
