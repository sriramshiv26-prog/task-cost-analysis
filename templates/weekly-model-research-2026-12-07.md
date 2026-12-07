# Weekly Model Research — Week of 12/07 - 12/13, 2026

**Research Date:** 2026-12-07
**Researcher:** Claude (scheduled cloud routine)
**Previous report:** `templates/weekly-model-research-2026-11-30.md`

---

## Run Notes / Limitations (read first)

- `tools/model-monitor.py` **still does not exist** (9th week in a row). `python3 tools/model-monitor.py --research` fails with `No such file or directory`.
- Direct access is still blocked:
  - `curl` returns HTTP `000` for `ollama.com/library` and `huggingface.co/api/models`, and `403` for `github.com/ollama/ollama/releases`.
  - WebFetch fails DNS resolution for `ollama.com`, `ai-tldr.dev`, `computingforgeeks.com` and `akitaonrails.com`.
- **Every finding below comes from web-search snippets**, mostly from secondary or aggregator sites. Verify on https://ollama.com/library and https://huggingface.co before acting.
- The sandbox has no Ollama and no GPU, so nothing was pulled or benchmarked.

---

## PHASE 1 — Findings (since 2026-11-30)

**Headline: this is the first real news in weeks. Alibaba released Qwen4-35B-A3B on Dec 4, the first open-weight Qwen 4 model (Apache 2.0).** It does **not** fit the 16 GB lineup at a usable quant, but it's a strong candidate for 32 GB+ machines. Two smaller items are worth adding to the ≤16 GB test list: SenseNova-Loop-9B and Ternary Bonsai 2.5 27B (~6 GB).

### 1. Qwen4-35B-A3B (Alibaba): NEW, open weights, Dec 4 ⭐
- **Sources:**
  - https://www.heise.de/en/news/Qwen4-opens-up-Alibaba-releases-model-with-open-weights-11549776.html
  - https://letsdatascience.com/news/alibaba-qwen-releases-open-weight-qwen4-35b-a3b-under-apache-dfa38350
  - https://www.online-tech-tips.com/alibaba-qwen4-35b-a3b-open-weight-model/
  - https://fourweekmba.com/ai-alibaba-releases-qwen4-35b-a3b-an-open-model-with-3b-active/
  - https://ai-tldr.dev/releases/qwen-qwen4-35b-a3b/
  - https://aiweekly.co/alerts/welcome-qwen-4-cutting-edge-intelligence-on-device
  - https://note.com/wing_sky_nine/n/nbf42f55cded7?hl=en
  - model card (to verify): https://huggingface.co/Qwen/Qwen4-35B-A3B
- **Specs (as reported):**
  - Size: MoE with 35B total parameters. Active parameters per token are ~3B (one source says 3.8B).
  - Modalities: multimodal input.
  - Reasoning: adjustable.
  - Context: native 1M tokens.
  - License: Apache 2.0.
  - Tooling: day-0 support in transformers, llama.cpp, vLLM, SGLang and MLX. Checkpoints come in BF16, FP8 and GGUF.
- **Local footprint:**
  - Sources:
    - https://computingforgeeks.com/run-qwen4-35b-a3b-locally/
    - https://atomic.chat/blog/guides/how-to-run-qwen-4-35b-locally
    - https://flaviocopes.com/qwen4-35b-a3b/
    - https://smartscope.blog/en/blog/qwen4-35b-a3b-runs-locally-32gb-mac-benchmarks-2026/
    - https://lilting.ch/en/articles/qwen4-35b-a3b-evo-x2-m1max-test
  - Ollama tag: reportedly `qwen4` / `qwen4:35b-a3b`. The default download is **~35–37 GB**.
  - Q4_K_M needs **~22 GB of VRAM at 32K context** (RTX 4090). One guide puts the starting point at **32 GB Mac for Q4_K_M, 48 GB for Q6_K and 64 GB for Q8_0**.
  - On an M4 Pro, Ollama with the MLX runner used ~24 GB.
  - **No source shows a usable 16 GB or 24 GB setup.**
- **Speed:** ~143 tok/s on an RTX 4090 at Q4_K_M (computingforgeeks).
- **Quality caveat (single-author test):**
  - Source: https://github.com/ibockowsky/qwen4-llama-bench
  - Results on 32 executable coding unit tests:

    | Quant | Tests passed |
    |---|---|
    | Q8_0 | 32/32 |
    | Q6_K | 18/32 |
    | UD-Q4_K_XL | 10/32 |

  - The Q6_K and UD-Q4_K_XL runs partly hit a 16K token cap.
  - **If this holds, the Q4 quants that fit 32 GB machines lose a lot of coding accuracy.** Treat this as indicative only.
- **Other coverage:** a community writeup calls it "the new champion" of open local models: https://akitaonrails.com/en/2026/12/04/llm-open-source-benchmark-qwen-4-35b-the-new-champion/ (couldn't fetch it to read the details).
- **Smaller Qwen4 models:** Alibaba has *promised* smaller open Qwen4 models, with no sizes or dates. There's still no Qwen4-27B checkpoint and **no Qwen4 coder or ≤9B model**. Sources:
  - https://fourweekmba.com/ai-alibaba-readies-qwen4-27b-a-transformers-code-change-shows/
  - https://tech-insider.org/qwen4-four-variants-no-confirmed-open-weights-alibaba-2026/
- **Assessment:**
  - **CONSIDER TESTING on 32 GB+ machines only**, preferably at Q6_K or above.
  - On 16 GB machines: WAITLIST until a small Qwen4 dense or coder model ships.
  - Last week's Qwen 4 item is now resolved: open weights are out, but only at 35B.

### 2. SenseNova-Loop-9B (SenseTime): NEW to this log, ≤16 GB candidate
- **Sources:**
  - https://www.mindstudio.ai/blog/sensenova-loop-9b-benchmarks
  - https://www.orcarouter.ai/blog/sensenova-loop-9b-vs-qwen-3-8
  - https://www.orcarouter.ai/blog/sensenova-loop-9b-release-what-shipped
  - https://alphasignal.ai/model/sensetime-s-sensenova-loop-9b-runs-27b-level-tasks-on-9b-weights
  - https://www.itbear.com.cn/html/2026-11/1586681.html
  - https://labmemo.com/?p=63540
- **What it is:** a "Loop"-style model with 9B weights that reuses layers to get more compute depth. The official release was Nov 17, after an earlier Preview. It shows up on the modelgrep HF trending list (https://modelgrep.com/trending).
- **Vendor-reported scores vs Qwen3.8-27B:**

  | Benchmark | Loop-9B | Qwen3.8-27B |
  |---|---|---|
  | Terminal-Bench 2.1 | 59.55 | 73.0 |
  | NL2Repo | 41.36 | 44.60 |
  | AIDABench | 65.31 | 65.01 |
  | AutomationBench | 36.67 | 36.67 |

  SenseTime publishes **no LiveCodeBench score**, and nothing is independently verified.
- **Unknowns:** no confirmed Ollama tag. Loop models also run more passes per token, so speed may be well below a plain 9B.
- **Assessment:** CONSIDER TESTING, ranked **after** `qwen3.5:9b`. It only matters if a GGUF or Ollama build exists and runs at acceptable speed.

### 3. Ternary Bonsai 2.5 27B (Prism ML): NEW to this log, ~6 GB
- **Sources:**
  - https://alphasignal.ai/model/prismml-squeezes-a-27b-model-into-6-gb-with-ternary-bonsai-2-5
  - https://letsdatascience.com/news/prism-ml-releases-ternary-bonsai-25-27b-open-weight-model-cd518aeb
  - https://www.gradually.ai/en/ai-models/ternary-bonsai-2.5-27b/
  - https://huggingface.co/prism-ml/Ternary-Bonsai-27B-gguf
  - https://ollama.com/tobestyledintro/Ternary-Bonsai-2-27B:27b (community tag for v2, not 2.5)
- **What it is:**
  - Base: Qwen3.8-27B.
  - Quantization: ternary, ~1.76 bits per weight, **~5.9 GB** on disk.
  - Context: 262K tokens.
  - License: Apache 2.0.
  - Runtime: needs the custom PTQ1_0 GGUF format on llama.cpp. Stock Ollama support is unconfirmed; only a community tag for v2 exists.
  - Trending on HF according to modelgrep.
- **Why it's interesting:** if quality holds up, it puts 27B-class quality in *less* space than qwen2.5-coder:7b (4.7 GB).
- **Assessment:** CONSIDER TESTING (exploratory). Treat it as a wildcard against `qwen3.5:9b`. Extreme quantization often hurts coding, so it has to prove itself on real tasks.

### 4. Ollama runtime: version picture still murky
- **Sources:**
  - https://en.wikipedia.org/wiki/Ollama
  - https://www.remio.ai/post/ollama-v0-40-18-targets-faster-metal-inference
  - https://www.remio.ai/post/ollama-v0-40-19-rc0-tunes-inference-buffers
  - https://releasebot.io/updates/ollama
  - https://iphonewired.com/jailbreak/1200438/
- **Conflicting reports:**
  - v0.40.17 was reportedly marked "latest" around Nov 22. Inkling 2 Mini is still Apple-only.
  - remio says v0.40.18 is stable from Nov 24, with faster Metal inference and JetPack 5 support dropped.
  - Wikipedia lists **v0.40.19 (Nov 26)** as stable, but remio says v0.40.19 is **rc0** (a prerelease).
  - No source confirms which release added `qwen4` support.
- **Action:** check github.com/ollama/ollama/releases yourself. Anyone pulling `qwen4` should first update to the newest stable release.

### 5. Inkling 2 Mini: independent evals now exist (last week's open item resolved)
- **Sources:**
  - https://artificialanalysis.ai/models/inkling-2-mini
  - https://digg.com/ai/mtq5e6oc
  - https://letsdatascience.com/news/plotly-benchmark-finds-inkling-2-mini-stuck-in-query-loop-1d9f178e
  - https://llmrun.dev/model/thinkingmachines-inkling-2-mini/benchmarks
- **Specs:** 26B total parameters, 5.4B active, 1M-token context.
- **Artificial Analysis:**
  - Intelligence Index: **20** (median for similar open models is ~10–11).
  - Speed: 280 tok/s via API. Separately, 70.4 tok/s locally on DGX Spark in NVFP4, about 1.6× faster than Qwen3.8-27B with a **tied** Intelligence Index.
  - Some AA pages still mark parts of the data as estimates.
- **Plotly data-analysis exam:** 36/43, but it used 179M tokens and **got stuck in a query loop**.
- **Assessment:** the evidence is now decent. It stays on the 32 GB-tier test list with Qwen4-35B-A3B, but its Ollama support is still Apple-only. For a 32 GB machine, test **Qwen4-35B-A3B first** (broader support, Apache 2.0), then Inkling 2 Mini.

### 6. ERNIE 5.5 Flash Preview: weights shipped (last week's open item resolved)
- **Sources:**
  - https://technode.com/2026/11/25/baidu-opens-ernie-5-5-flash-preview-weights-with-million-token-context/
  - https://alphasignal.ai/news/baidu-drops-ernie-5-5-flash-preview-with-280b-weights-and-1m-token-context
  - https://qbitai.com/2026/11/512354.html
  - https://aiwiki.ai/wiki/ernie_5_5_flash_preview
- **What shipped:** Preview weights on HF and ModelScope, around **Nov 23–24**, under Apache 2.0 (the Preview only; Base keeps its own licence). 280B total parameters, 14B active, 1M-token context.
- **Assessment:** SKIP. Server-scale; this only confirms the status.

### 7. Amazon Ergo: NEW, open weights, server-scale
- **Sources:**
  - https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/
  - https://fourweekmba.com/ai-amazon-open-model-ergo-uses-just-5-of-its-1-1t-parameters/
  - https://neowin.net/news/amazon-releases-ergo-its-first-open-weight-ai-model-with-over-1t-parameters
  - https://letsdatascience.com/blog/amazon-ergo-wins-own-coding-tests-kimi-wins-public-ones
  - https://www.govinfosecurity.com/aws-enters-open-weight-ai-race-ergo-a-33559
- **What it is:** released Dec 1. A 1.1T-parameter MoE with 55B active, focused on coding.
  - Weights: on HF at `Amazon-FMR/Ergo`. The MXFP4 build alone is 626 GB.
  - Licence: Amazon's own open-weights licence, with a reported condition on hosted-service resale.
  - Results: it wins Amazon's internal coding tests, while Kimi wins the public ones.
- **Assessment:** SKIP. Far beyond local hardware.

### 8. MiniMax M4: NEW, API-only for now
- **Sources:**
  - https://minimax.io/blog/m4
  - https://venturebeat.com/technology/minimax-m4-is-here-a-new-frontier-model-optimized-for-non-nvidia-chips-with-open-weights-to-come
  - https://welcome.ai/content/minimax-m4-cuts-ai-costs-on-non-nvidia-chips-but-weights-remain-unreleased
  - https://braindetox.kr/en/posts/minimax_m4_million_token_multimodal_moe.html
- **What it is:** released Dec 3 via API. A 2.74T-parameter MoE with 66B active and 1M-token context.
- **Availability:** weights are promised "within weeks" with no licence stated.
- **Assessment:** SKIP. Server-scale and not yet open.

### 9. Google: MedGemma 2 and CellGemma (specialized Gemma 4 derivatives)
- **Sources:**
  - https://opper.ai/model-releases
  - https://llmgateway.io/timeline
- **MedGemma 2 (~Dec 3):** comes in a 26B MoE and an **E4B on-device** variant.
- **CellGemma (~Dec 1):** a drug and gene-response model built on Gemma 4 E4B.
- **Relevance:** the routine asks about "known problems (e.g., gemma4 weak on medical)", and **MedGemma 2 E4B is a direct candidate for medical/specialized prompts**. Even so, the selector sends `specialized/*` to Claude by design for legal, financial and medical safety, and that should stay.
- **Assessment:** WAITLIST as a specialized model. Revisit if the user starts logging medical tasks, and check for an Ollama tag. There's **no new general Gemma**; Gemma 4 12B is still the latest. KEEP `gemma4`.

### 10. Mistral: Voxtral Transcribe 3 (~Dec 1)
- **Sources:**
  - https://opper.ai/model-releases
  - https://en.wikipedia.org/wiki/Mistral_AI
- **What it is:** a speech-recognition family that includes a **4B Mini** and a realtime variant.
- **Relevance:** this targets the `media/medium` gap, where audio currently goes to a text-only coder.
- **Assessment:** CONSIDER TESTING, alongside `lfm3-audio`, as the STT candidate for `media/medium`. Check whether an Ollama or GGUF build exists. There's **no new Mistral Small or 7B**, so KEEP `mistral`.

### 11. DeepSeek / Llama
- **Sources:**
  - https://llmgateway.io/timeline
  - https://opper.ai/model-releases
- **DeepSeek:** aggregators list "DeepSeek V4.1 Flash 1017" on Dec 3 and an "Abliterated" variant on Dec 5. These look like the same re-dating error found last week (the 1017 build is from Oct 17), and the abliterated build is a third-party modification. No new small R1 distills.
- **Llama:** no new release.
- **Assessment:** SKIP both. No change.

### 12. HF trending
- **Sources:**
  - https://modelgrep.com/trending
  - https://presenc.ai/research/huggingface-trending-models-november-2026
  - https://letsdatascience.com/news/hugging-face-report-qwen38-27b-is-most-liked-model-open-mode-a8be71f7
- **Top of the list (late-Nov snapshot via modelgrep):**
  - tencent/Hy4-flash (already a SKIP)
  - prism-ml/Ternary-Bonsai-2.5-27B-GGUF (item 3)
  - inclusionAI/LingSante-3.1-flash (medical, not investigated)
  - sensenova/SenseNova-Loop-9B (item 2)
- I found no December API snapshot.

### 13. Arena text leaderboard
- **Source:** https://lmarena.ai/leaderboard/text
- I found no December snapshot through search. The top open-weight models are still ≥700B-class.
- **No impact on local picks.**

### 14. Specific candidates from the routine prompt
| Candidate | Status this week |
|---|---|
| qwen2.5-coder:14b | No change. Superseded. SKIP. |
| deepseek-r1 variants | No new small distills. Aggregator dates are still unreliable. SKIP. |
| mistral-small/large | No new Small. Voxtral Transcribe 3 is speech-only (test for audio). |
| llama3.3 | No new variants. SKIP. |
| gemma4 | No new general model. MedGemma 2 E4B goes on the specialized waitlist. KEEP. |
| llava | Candidates: qwen3.5:9b, qwen3-vl:4b, lfm3-vl. Qwen4-35B-A3B is multimodal (32 GB+). |
| starcoder2 / granite-code | No updates. SKIP. |
| new code-specific models | Amazon Ergo (1.1T): SKIP. **New ≤16 GB options: SenseNova-Loop-9B, Ternary Bonsai 2.5 27B (unverified).** |

**Honest summary:**
- I researched 14 items: 6 new to the log and 2 that resolve open items from last week.
- The big news, Qwen4-35B-A3B, matters for **32 GB+ machines only**.
- For the default ≤16 GB lineup, the #1 test candidate is still `qwen3.5:9b`. Two new wildcards join it: Loop-9B and Bonsai 2.5.
- Voxtral Transcribe 3 Mini adds an option for the audio gap.

---

## PHASE 2 — Performance Analysis (task logs)

| Item | Result |
|---|---|
| `templates/task-log-*.md` (excluding template) | **0** |
| Other logs | `task-log-week-1.md` (repo root): unfilled template, unchanged since 2026-05-18 |
| Real tasks logged in last 4 weeks | **0** |
| Tasks by model / success rate | **N/A** (no data) |

**Honest summary:** This is the **9th consecutive week with no data**. Phase 2 can't produce anything until tasks are logged.

---

## PHASE 3 — Model Recommendations (This Week)

**KEEP (No Changes)**
- qwen-1.5b (qwen2.5-coder:1.5b): simple tasks
- qwen-7b (qwen2.5-coder:7b): default coder
- mistral: writing
- gemma4: data, analysis and simple writing
- llava: vision, until a replacement is tested

**CONSIDER TESTING**, ≤16 GB machines (default lineup)
1. **`qwen3.5:9b`** → the `qwen-7b` slots and possibly `llava`. Unchanged #1. It's 6.6 GB, with 262K context and image input.
2. **SenseNova-Loop-9B** *(new)*: a 9B model with vendor-reported results close to 27B on agentic benchmarks. Check for a GGUF or Ollama build and measure speed, since loop models run more passes per token.
3. **Ternary Bonsai 2.5 27B** *(new, exploratory)*: ~6 GB, built on Qwen3.8-27B. Needs llama.cpp PTQ1_0 support, so check Ollama compatibility.
4. **Mellum2.1 Thinking (12B-A2.5B):** the speed option. `ollama run hf.co/JetBrains/Mellum2.1-12B-A2.5B-Thinking-GGUF:Q4_K_M`
5. **`mimo-v2.6:9b`:** only if #1 looks good.
6. **Audio (`media/medium`):** `lfm3-audio` vs **Voxtral Transcribe 3 Mini (4B)** *(new)*.
7. **qwen3-vl:4b vs `lfm3-vl`** → `llava`. Skip these if qwen3.5:9b handles images well.

**CONSIDER TESTING**, 32 GB+ machines only
1. **`qwen4:35b-a3b` (Qwen4-35B-A3B)** *(new, top pick for this tier)*. Use Q6_K or above if memory allows, because one test shows big coding losses at Q4. Q4_K_M needs ~22–24 GB.
2. `inkling-2-mini`: independent evals now look good (AA index 20), but Ollama support is still Apple-only.
3. `flint:40b`

**WAITLIST**
- Small Qwen4 dense or coder models (promised but unscheduled), and Qwen4-27B
- **MedGemma 2 E4B** *(new)*: specialized medical model. Specialized tasks still route to Claude.
- MiniMax M4 weights (promised "within weeks", and server-scale anyway)
- LightOnOCR-3-4B / NuExtract3 4B (no confirmed Ollama tags)
- groundhog-1 (Baseten, 26B-A4B Gemma 4 MoE router model)
- pplx-decider-flash / autotrust-jev / LFM3 d1 / nimble-v3 (ML router candidates)
- Nemotron 3.5 Bolt E4B; Spark-X2.6-4B, lfm3 (1.7B), Gemma 4 E2B
- MiniCPM-V-4.7-35B-A3B, qwen3.8:27b, Muse Glimmer 30B, Ripple-65B

**SKIP**
- **New this week:**
  - Amazon Ergo (1.1T-A55B)
  - MiniMax M4 (2.74T, API-only)
  - ERNIE 5.5 Flash Preview (now open, but 280B)
  - DeepSeek V4.1 Flash "Dec" entries (mis-dated) and the abliterated variant
  - CellGemma (biology research model)
- **Carried over:**
  - ERNIE 5.5 Flash Base, GLM-5.4, Cognition SWE-2.1, Kimi K3.1 Pro, Tencent Hy4
  - Qwen4-Max, POCKET-27B-Pi, Mistral Large 4, Inkling 2 Small, LongCat-2.5, GLM-5.3
  - Kimi K3, DeepSeek V4.1 Flash, MiMo-V2.6 Pro/Flash, qwen2.5-coder:14b, granite-code, starcoder2

**STORAGE OPTIMIZATION**
- Current usage: **unknown**, because `ollama list` can't run in the sandbox. The estimated default lineup is ~1 + 4.7 + 4.1 + gemma4 + 4.7 GB.
- Potential savings:
  - **About 2.8 GB** if qwen3.5:9b (6.6 GB) replaces both qwen2.5-coder:7b and llava. This depends on the local test.
  - **About 3.5 GB** if Ternary Bonsai 2.5 (~5.9 GB) replaced both instead. That's speculative and needs a quality check.
- Warning for 32 GB machines: Qwen4-35B-A3B adds **~22–36 GB** depending on the quant, so drop experimental models before pulling it.

---

## PHASE 4 — Decision Tool Changes

**No changes to `tools/model-selector-automated.py`.** Reasons:
- Nothing was tested locally, and there are still no task logs.
- The only major new model, Qwen4-35B-A3B, needs 32 GB+, and the selector has no hardware tiers. Putting it in the default table would recommend a model most machines can't run.

Pending changes (unchanged), if the local tests succeed:
- If qwen3.5:9b wins (or Loop-9B or Bonsai 2.5 does): `coding/medium`, `coding/complex`, `data/medium` and `security/medium` move from `qwen-7b` to the winner.
- If the winner handles images adequately: `image/simple` and `image/medium` move from `llava` to the winner.
- If an STT model works: `media/medium` becomes `("lfm3-audio" | "voxtral-transcribe-3-mini", 0, "Speech-to-text")`.

**New tool suggestion:** add an optional `--ram-gb` flag, or a 32 GB-tier override table, so that 32 GB+ machines can be routed to `qwen4:35b-a3b` for `coding/complex` and `analysis/medium` once it's tested.

Open tool issues (carried over):
- The aliases `qwen-1.5b` and `qwen-7b` aren't real Ollama tags.
- Keyword detection depends on order.
- `media/medium` routes audio to a text-only coder.

---

## Process Recommendation (carried over, 9th week)

1. **Network:** allow `ollama.com`, `huggingface.co` and `github.com` in the cloud environment's network settings. This week's Qwen4 footprint figures disagree by as much as 15 GB across aggregators, and the primary pages would settle that.
2. **Data:** log real tasks in `templates/task-log-week-N.md`, or remove Phase 2.
3. **Tooling:** create `tools/model-monitor.py` or remove the step.
4. **Local tests:**
   - On any machine: compare `ollama pull qwen3.5:9b` against qwen2.5-coder:7b on 2–3 real tasks.
   - On a 32 GB+ machine: try `ollama run qwen4:35b-a3b`, after updating Ollama to the newest stable release.

---

## Next Week Focus
1. **2026-12-14 run:**
   - Is there an official Ollama `qwen4` library page with tag sizes?
   - Any news on small Qwen4 dense or coder models, or Qwen4-27B.
   - Independent Qwen4-35B-A3B evals (Artificial Analysis or LMArena).
   - Ollama builds of SenseNova-Loop-9B, Ternary Bonsai 2.5 and Voxtral Transcribe 3 Mini.
   - Which Ollama stable release is current.
2. **Needs the user, locally:** the qwen3.5:9b vs qwen2.5-coder:7b test (blocked for 9 weeks). On a 32 GB+ machine, also a quick `qwen4:35b-a3b` trial.
