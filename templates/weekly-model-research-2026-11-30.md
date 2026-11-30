# Weekly Model Research — Week of 11/30 - 12/06, 2026

**Research Date:** 2026-11-30
**Researcher:** Claude (scheduled cloud routine)
**Previous report:** `templates/weekly-model-research-2026-11-23.md`

---

## Run Notes / Limitations (read first)

- `tools/model-monitor.py` **still does not exist** (8th week in a row). `python3 tools/model-monitor.py --research` fails with `No such file or directory`.
- Direct access is still blocked. `curl` to `https://ollama.com/library` and `https://huggingface.co/api/models?sort=trending` returns HTTP `000`. WebFetch to `thursdai.news` fails DNS resolution, because the host isn't in the allowed network domains. **Every finding below comes from web-search snippets**, mostly third-party aggregators. Verify on https://ollama.com/library before acting.
- The sandbox has no Ollama and no GPU, so nothing was pulled or benchmarked.
- The fix is unchanged: allow `ollama.com`, `huggingface.co` and `github.com` in the cloud environment's network settings, and either create `tools/model-monitor.py` or drop that step from the routine.

---

## PHASE 1 — Findings (since 2026-11-23)

**Headline: no new model relevant to the ≤16 GB local lineup appeared this week.** Every item last week's report asked me to check (DeepSeek, Qwen 4 small, Ollama 0.40.17 stable, Inkling 2 Mini evals) came back negative or unchanged.

### 1. DeepSeek: the forecast release didn't happen (false alarm resolved)
- **Sources:** https://llmgateway.io/timeline ; https://llmgateway.io/timeline/2026 ; https://releasebot.io/updates/deepseek ; https://www.secondtalent.com/resources/every-deepseek-ai-model-explained-compared/ ; https://huggingface.co/unsloth/DeepSeek-V4-Pro-0813 ; https://www.vals.ai/models/deepseek_deepseek-v4-pro-0813 ; https://unite.ai/deepseek-ships-v4-pro-as-its-flagship-model-leaves-preview
- LLM Gateway's timeline lists `deepseek-v4-pro-0813` as "released Nov 27, 2026". **That date is wrong.** The model is the V4-Pro GA build from **Aug 12–13, 2026** (HF and Vals both say 08/13), and it's server-scale. The aggregator appears to have re-dated an old entry.
- The latest DeepSeek release is still V4.1-Flash-1017 (Oct 17). There are no new small distills.
- **Assessment:** SKIP. No change. Also stop relying on the blog forecast cited last week.

### 2. Qwen 4: still no open weights
- **Sources:** https://help.apiyi.com/en/qwen4-series-progress-max-api-27b-open-weights-en.html ; https://cellcog.ai/blog/qwen-4-release-date/ ; https://stealthmodels.com/qwen-4 ; https://omniakey.com/blog/qwen-4-release-date ; https://www.betterclaw.io/blog/qwen-4-vs-qwen-3-8 ; https://huggingface.co/stealth-model/Qwen3.8-Flash-Next__Qwen4-news
- Qwen4-Max is API-only, priced at about $1.50/M. As of ~Nov 27 neither Qwen4-Max nor Qwen4-27B has weights on HF. Alibaba has named Qwen4-Plus, Qwen4-Flash and Qwen4-27B, with 27B said to be first for open weights; there's no date. A 35B-A3B model is rumoured. The closest open preview of the architecture is Qwen3.8-Flash-Next (125B-A6B), which is too large for us.
- **Assessment:** No change. Keep watching for a Qwen 4 small or coder model.

### 3. Ollama runtime: v0.40.17 still effectively an RC
- **Sources:** https://releasebot.io/updates/ollama ; https://iphonewired.com/jailbreak/1200357/ ; https://en.wikipedia.org/wiki/Ollama ; https://freedom.tech/project/ollama/ ; https://github.com/ollama/ollama/releases
- Releasebot (Nov 21) shows rc0 through rc3. rc3 adds Inkling 2 Mini to `mlxrunner` (Apple silicon) plus concurrent-serving and tool-integration fixes. Its "v0.40.17" heading diffs against rc3, so I can't tell whether a stable build exists. Wikipedia still lists **v0.40.16 (Nov 9)** as the stable release. freedom.tech claims "0.40.18 on Nov 10", which conflicts with everything else, so I'm treating it as unreliable.
- **Action:** Stay on v0.40.16 stable. Check github.com/ollama/ollama/releases yourself (I can't reach it from here).

### 4. Inkling 2 Mini: still no independent evals
- **Sources:** https://benchlm.ai/compare/inkling-vs-inkling-2-small ; https://benchlm.ai/compare/grok-2-mini-vs-inkling-2-small ; https://thinkingmachines.ai/news/inkling-2-mini/
- A search for independent reviews returned only BenchLM pages, which are auto-generated and cover Inkling 2 Small or Inkling-Small, not Mini. There's still nothing from Artificial Analysis or LMArena.
- **Assessment:** Stays on the WAITLIST for the 32 GB tier. No change.

### 5. Baidu ERNIE 5.5 Flash (Preview / Base): new to the log, server-scale
- **Sources:** https://alphasignal.ai/news/baidu-s-ernie-5-5-flash-packs-280b-parameters-into-a-14b-compute-path ; https://tech-insider.org/baidu-ernie-5-5-flash-base-280b-moe-33-5t-tokens-2026/ ; https://letsdatascience.com/news/baidu-releases-ernie-55-flash-base-as-open-280b-moe-2ca582b4 ; https://ai-tldr.dev/releases/baidu-ernie-5-5-flash-preview/ ; https://www.gradually.ai/en/ai-models/ernie-5.5-flash-preview/ ; https://decrypt.co/384015/china-google-released-fast-new-ai-model-free-baidu-ernie
- A 280B-total, 14B-active MoE aimed at agentic coding. The **Base** weights came out Nov 5 on HF under Baidu's own licence. The post-trained **Preview** weights were "promised by Nov 25" under Apache 2.0, but I found no confirmation that they shipped, and the sources disagree.
- **Assessment:** SKIP, because ~280B total params is far beyond 16 GB, or even 32 GB.

### 6. Z.ai GLM-5.4: unverified
- **Sources:** https://thenextweb.com/news/zai-glm-5-4-loop-transformer-coding-model ; https://www.testingcatalog.com/z-ai-launches-glm-5-4-its-first-loop-transformer-model/ ; https://www.datalearner.com/en/ai-models/pretrained-models/glm-5-4
- Two news pieces (~Nov 24) describe GLM-5.4 as a "Loop Transformer" coding model available only to GLM Coding Plan subscribers, with open weights promised later. DataLearner's entry calls the name speculation, but that page is dated September. The GLM-5.x family is ~750B-class either way.
- **Assessment:** SKIP. Server-scale and not open.

### 7. Other November items surfaced (already tracked or irrelevant)
- **Sources:** https://www.nocode.mba/ai-release-tracker/2026/11 ; https://af.net/realtime/ai-model-releases-november-2026/ ; https://tooldirectory.ai/blog/ai-tools-news-november-2026 ; https://thenewstack.io/cognition-swe21-coding-model ; https://itbrief.asia/story/mistral-releases-open-weight-ml4-for-coding-cyber
- **Kimi K3.1 Pro** (weights Nov 2) and **Tencent Hy4** (open weights): both are large, server-class models. SKIP.
- **Baseten groundhog-1:** a 26B Gemma 4 MoE (~4B active, 128K context, text and image) built as a "decision model". It's a fine-tune, not a new Gemma. It could be interesting later as a router, so it goes on the waitlist next to the ML-router candidates.
- **Cognition SWE-2.1:** a fine-tune of Kimi K3. It isn't confirmed as open weight and is large anyway. SKIP.
- **Mistral Large 4 / ML4:** open weights since ~Nov 4–5, already on the SKIP list.

### 8. Mistral / Gemma / Llama
- **Sources:** https://www.nocode.mba/ai-release-tracker/2026/11 ; https://plotly.com/blog/open-models-vs-closed-models-2026/ ; https://techiehub.blog/best-open-source-llm/
- I found no new Mistral Small or 7B, no new Gemma (Gemma 4 12B from June is still the latest), and no new Llama this month. KEEP `mistral` and `gemma4` as they are.

### 9. Ollama library additions (unchanged)
- **Sources:** https://www.morphllm.com/best-ollama-models ; https://localaimaster.com/blog/best-ollama-models ; https://computingforgeeks.com/ollama-models-cheat-sheet/
- November's local additions are still `ripple-preview` (65B), `flint`, `mimo-v2.6`, `lfm3` (1.7B) and `qwen3.8:27b`, plus `nemotron-3.5-bolt` (74B-A9B, 24 GB). Fourteen of the 50 newest entries are cloud-only. I found nothing new since last week.

### 10. HF trending
- **Sources:** https://presenc.ai/research/huggingface-trending-models-november-2026 ; https://huggingface.co/models?sort=trending
- There's still no snapshot newer than Nov 13: an uncensored Qwen3.5-9B merge, MiniMax-H3-Image and NousResearch Arete-27B, with 7 of the top 20 models Qwen-based. Nothing actionable.

### 11. Arena text leaderboard
- **Sources:** https://lmarena.ai/leaderboard/text ; https://www.developersdigest.tech/models/best-for/chat ; https://llm-stats.com/benchmarks/lmarena-text
- I found no newer snapshot than last week's (Nov 20: Claude Fable 5.2 Max at #1). The top open-weight model is still Kimi K3-class (≥700B). **No impact on local picks.**

### 12. Qwen3.5-9B vs qwen2.5-coder:7b (aggregator check on the #1 test candidate)
- **Sources:** https://llmbase.ai/compare/qwen2-5-coder-7b-instruct,qwen3-5-9b/ ; https://llm-stats.com/models/compare/qwen-2.5-7b-instruct-vs-qwen3.5-9b ; https://ollama.com/library/qwen3.5:9b
- Aggregators put Qwen3.5-9B's coding index at about 25–29 (reasoning on or off). Neither site lists a comparable coding score for Qwen2.5-Coder-7B, and the head-to-heads mostly compare against the *general* Qwen2.5-7B-Instruct. Qwen3.5-9B has a **262K context window vs 32K** and accepts images. That backs up last week's ranking, but it isn't proof. A local test is still needed.

### 13. Specific candidates from the routine prompt
| Candidate | Status this week |
|---|---|
| qwen2.5-coder:14b | No change. Superseded by qwen3.5:9b-class models. SKIP. |
| deepseek-r1 variants | No new small distills. The "Nov 27 release" was a mis-dated old entry. SKIP. |
| mistral-small/large | No new Small. Large 4 is server-scale. SKIP. |
| llama3.3 | No new variants. SKIP. |
| gemma4 | No new release (groundhog-1 is a third-party fine-tune). KEEP. |
| llava | Candidates unchanged: qwen3.5:9b, qwen3-vl:4b, lfm3-vl. |
| starcoder2 / granite-code | No updates. SKIP. |
| new code-specific models | ERNIE 5.5 Flash, GLM-5.4, SWE-2.1: all server-scale. **No new ≤16 GB coder.** |

**Honest summary:** This was a flat week. I researched 12 items and **found no new local-class candidates**. One item resolves last week's open question (the DeepSeek "release" was an aggregator dating error). The test list is unchanged and is still waiting on a local run.

---

## PHASE 2 — Performance Analysis (task logs)

| Item | Result |
|---|---|
| `templates/task-log-*.md` (excluding template) | **0** |
| Other logs | `task-log-week-1.md` (repo root): unfilled template, last commit 2026-05-18 |
| Real tasks logged in last 4 weeks | **0** |
| Tasks by model / success rate | **N/A** (no data) |

**Honest summary:** This is the **8th consecutive week with no data**. The performance-analysis phase can't produce anything until tasks are logged.

---

## PHASE 3 — Model Recommendations (This Week)

**KEEP (No Changes)**
- qwen-1.5b (qwen2.5-coder:1.5b): simple tasks
- qwen-7b (qwen2.5-coder:7b): default coder
- mistral: writing
- gemma4: data, analysis and simple writing
- llava: vision, until a replacement is tested

**CONSIDER TESTING** (unchanged from last week)
1. **`qwen3.5:9b`** → the `qwen-7b` slots and possibly `llava`. It's 6.6 GB, ~+2 GB over qwen2.5-coder:7b, with a 262K context window and image input. This is the baseline that MiMo 9B and Mellum2.1 are measured against.
2. **Mellum2.1 Thinking (12B-A2.5B):** the speed option. `ollama run hf.co/JetBrains/Mellum2.1-12B-A2.5B-Thinking-GGUF:Q4_K_M`
3. **`mimo-v2.6:9b`:** only if #1 looks good.
4. **`lfm3-audio`** → `media/medium` audio.
5. **qwen3-vl:4b vs `lfm3-vl`** → `llava`, skipped if qwen3.5:9b handles images well.
6. **32 GB+ machines only:** `inkling-2-mini`, `flint:40b`.

**WAITLIST**
- Inkling 2 Mini (no independent evals yet, Apple-only Ollama RC)
- LightOnOCR-3-4B / NuExtract3 4B (no confirmed Ollama tags)
- **groundhog-1 (Baseten, 26B-A4B Gemma 4 MoE)** — **new**, a router/decision model at ~16 GB+
- pplx-decider-flash / autotrust-jev / LFM3 d1 / nimble-v3 (ML router)
- Nemotron 3.5 Bolt E4B; Spark-X2.6-4B, lfm3 (1.7B), Gemma 4 E2B
- MiniCPM-V-4.7-35B-A3B, qwen3.8:27b, Muse Glimmer 30B, Qwen 4 27B (unreleased), Ripple-65B

**SKIP**
- **New this week:** ERNIE 5.5 Flash Base/Preview (280B-A14B), GLM-5.4 (closed, unverified), Cognition SWE-2.1, Kimi K3.1 Pro, Tencent Hy4, DeepSeek-V4-Pro-0813 (Aug, mis-dated).
- **Carried over:** Qwen4-Max, POCKET-27B-Pi, Mistral Large 4, Inkling 2 Small, LongCat-2.5, GLM-5.3, Kimi K3, DeepSeek V4.1 Flash, MiMo-V2.6 Pro/Flash, qwen2.5-coder:14b, granite-code, starcoder2.

**STORAGE OPTIMIZATION**
- Current usage: **unknown**, because `ollama list` can't run in the sandbox. The estimated default lineup is ~1 + 4.7 + 4.1 + gemma4 + 4.7 GB.
- Potential: about **2.8 GB** saved if qwen3.5:9b (6.6 GB) replaces both qwen2.5-coder:7b and llava (4.7 GB each). That depends on the local test.

---

## PHASE 4 — Decision Tool Changes

**No changes to `tools/model-selector-automated.py`.** No new candidates appeared, nothing was tested locally, and there are no task logs.

Pending changes (unchanged), if the local test succeeds:
- A qwen3.5:9b win changes `coding/medium`, `coding/complex`, `data/medium` and `security/medium` from `qwen-7b` to `qwen3.5:9b`.
- If qwen3.5:9b is adequate on images: `image/simple` and `image/medium` change from `llava` to `qwen3.5:9b`.
- If lfm3-audio works: `media/medium` changes to `("lfm3-audio", 0, "Speech-to-text / text-to-speech")`.

Open tool issues (carried over): aliases (`qwen-1.5b`, `qwen-7b`) aren't real Ollama tags; keyword detection depends on order; `media/medium` routes audio to a text-only coder.

---

## Process Recommendation (new)

This routine has now produced 8 reports in a row with the same blockers. Without any of the fixes below, future runs will mostly repeat "no change":
1. **Network:** allow `ollama.com`, `huggingface.co` and `github.com` so the run can read primary sources instead of aggregators that make errors like this week's DeepSeek date.
2. **Data:** log at least a few real tasks per week in `templates/task-log-week-N.md`, or remove Phase 2.
3. **Tooling:** create `tools/model-monitor.py` or remove the step.
4. **The one local test:** run `ollama pull qwen3.5:9b` and compare it against qwen2.5-coder:7b on 2–3 real tasks. That's the only thing that would change the selector.

---

## Next Week Focus
1. **2026-12-07 run:** watch for a Qwen 4 small/27B open release, whether ERNIE 5.5 Flash Preview weights shipped, Ollama 0.40.17 stable, and independent Inkling 2 Mini evals.
2. **Needs the user, locally:** the qwen3.5:9b vs qwen2.5-coder:7b test. It has been blocked for 8 weeks.
