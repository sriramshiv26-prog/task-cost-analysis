# Weekly Model Research — Week of 12/21 - 12/27, 2026

**Research Date:** 2026-12-21
**Researcher:** Claude (scheduled cloud routine)
**Previous report:** `templates/weekly-model-research-2026-12-14.md`

---

## Run Notes / Limitations (read first)

- `tools/model-monitor.py` **still doesn't exist** (11th week in a row). `python3 tools/model-monitor.py --research` fails with `No such file or directory`.
- Direct access is still blocked:
  - `curl` to `ollama.com/library` and `huggingface.co/api/models`: proxy refuses with HTTP 403 (hosts not allowed by the environment's network settings).
  - `curl` to `github.com/ollama/ollama/releases`: 403.
  - WebFetch to `www.nocode.mba` (last week's main tracker) now fails DNS too — the host is outside the allowed network.
- **Every finding below comes from web-search snippets** (mostly secondary blogs/aggregators). Verify on the primary pages before acting.
- No Ollama or GPU in the sandbox, so nothing was pulled or benchmarked.

---

## PHASE 1 — Findings (since 2026-12-14)

**Headline: one genuinely relevant new ≤16 GB candidate — MiniCPM5-15B-A2.5B (missed in earlier reports; released Dec 3).** Qwen4-27B is still not out. Mistral 5 Nano is real and on Ollama, but at ~53 GB it is server/workstation class. Nemotron 3.5 Decision is confirmed (router candidate).

### 1. MiniCPM5-15B-A2.5B (OpenBMB): NEW to this log — CONSIDER TESTING
- **Sources:**
  - Official Ollama deployment guide: https://github.com/OpenBMB/MiniCPM/blob/main/docs/deployment/minicpm5-15b-a2.5b/ollama.md
  - Repo: https://github.com/openbmb/minicpm
  - GGUF quants: https://huggingface.co/maternion/MiniCPM5-15B-A2.5B-GGUF , https://huggingface.co/Gaym/MiniCPM5-15B-A2.5B-GGUF , https://huggingface.co/AtomicChat/MiniCPM5-15B-A2.5B
  - Write-ups: https://freakyjolly.com/minicpm5-run-locally/ , https://agentspulse.github.io/tutorials/minicpm5-15b-a2-5b-benchmarks/ , https://ai-tldr.dev/releases/openbmb-minicpm5-15b-a2-5b/
- **What it is:** 15B-total / 2.5B-active MoE, Apache 2.0, released 2026-12-03, ~524K context (per snippets).
- **Fit:** Q4_K_M ≈ **9.95 GB** (maternion; KLD 0.0157 vs BF16). OpenBMB says Q4_K_M fits a 16 GB machine. IQ2_S ≈ 5.3 GB; Q6_K ≈ 12.4 GB.
- **Speed:** 2.5B active → should be much faster than a dense 9B. Community reports: ~55 tok/s on an 8 GiB-class target (quantized), ~146 tok/s on a 10 GB RTX 3080.
- **Quality (vendor-reported only):** SWE-Bench Verified 68.4, LiveCodeBench v6 82.1 (vs 73.0 for Qwen3.6-35B-A3B), MMLU-Pro 83.5, GPQA-D 84.4. **No independent eval found.** These numbers look very high for 2.5B active — be skeptical.
- **Ollama status:** OpenBMB's guide uses GGUF + Modelfile via `ollama create`. One tutorial claims Ollama/LM Studio "will fail" and recommends the official GGUF with llama.cpp (needs `--min-p 0`). Conflicting — test before relying on it. No official `ollama.com/library` tag found; `openbmb/minicpm5` on Ollama is the **1B** dense model and `openbmb/minicpm5-2b` is the 2.5B dense one — **not** this MoE.
- **Assessment vs criteria:**
  - FASTER? Likely yes vs qwen2.5-coder:7b / qwen3.5:9b (fewer active params) → PRIORITY if quality holds.
  - BETTER QUALITY? Claimed yes, unverified.
  - **CONSIDER TESTING, #2 on the ≤16 GB list** (behind `qwen3.5:9b`, which has an official Ollama tag and image input). Uses ~10 GB, so on a 16 GB machine it would replace, not add to, the 7B coder.

### 2. MiniCPM5-2B / 1B (OpenBMB, Sept 2026): noted for the trail
- **Sources:** https://www.marktechpost.com/2026/09/07/openbmb-releases-minicpm5-2b-a-2-52b-dense-model-averaging-53-9-across-34-benchmarks-and-built-to-run-on-device/ , https://www.eweek.com/news/minicpm5-2b-ai-model-benchmarks/ , https://ollama.com/openbmb/minicpm5-2b , https://ollama.com/openbmb/minicpm5
- 2.52B dense; on Ollama as `openbmb/minicpm5-2b`. Vendor claims LiveCodeBench v6 69.1, SWE-bench Verified 46.4 — but loses to Qwen3.5-4B on SWE-bench Pro (14.4 vs 28.2) and Terminal-Bench (8.6 vs 25.8). A Q8 user report mentions repetition loops in Ollama.
- **Assessment:** WAITLIST as a possible `qwen-1.5b` (simple tasks) replacement. Low priority; qwen2.5-coder:1.5b has no known problem.

### 3. Qwen4-27B: still not released
- **Sources:** https://www.yottalabs.ai/post/qwen-4-27b-release-date-specs-hardware-what-is-known-2026 , https://fourweekmba.com/ai-alibaba-readies-qwen4-27b-a-transformers-code-change-shows/ , https://www.gate.com/news/detail/alibaba-qwen4-27b-model-support-merged-in-hugging-face-transformers-26058554 , https://www.askthisguy.com/en/blog/qwen-4-vs-qwen-3-8-27b/
- Transformers support merged Dec 3 with `Qwen/Qwen4-27B` as the example checkpoint; **no official weights as of ~Dec 16**, no date.
- **Warning:** several third-party "Qwen4-27B" repos exist; reportedly re-labelled Qwen3.8-27B or pruned 35B-A3B ("Qwen4-27B-A3B"). **Do not pull these.**
- **Assessment:** WAITLIST, still the #1 watch item.

### 4. Qwen4-35B-A3B: Artificial Analysis score appears (open item partially resolved)
- **Sources:** https://ustechautomations.com/resources/blog/qwen-4-artificial-analysis-intelligence-index-score , https://www.orcarouter.ai/blog/qwen4-35b-a3b-most-intelligent-under-150b , https://hn.today/s/qwen4-35b-a3b-artificial-analysis , https://www.88z.ai/en/rankings/model/qwen4-35b-a3b , https://medium.com/@shreetejghodekar/is-qwen4-the-new-king-of-local-ai-i-tested-it-against-the-best-26b-35b-models-b50bb5752912 , https://dev.to/kunalvohra/qwen4-35b-a3b-december-2026-how-to-run-alibabas-open-model-locally-what-hardware-it-really-4jmj
- **AA Intelligence Index ≈ 25** (xhigh) per most sources — reportedly #1 of 17 open models in the 4B–40B class (class median 11), but below Qwen3.8-Flash-Next (28) and flagged as very verbose. One aggregator says 46.8 — outlier, ignore.
- **LMArena:** no official Text Arena rank found; one aggregator lists WebDev 1564 (unverified).
- ggml-org GGUF sizes: Q2_K 27.9 GB, Q4_K_M 32.9 GB, Q8_0 49 GB.
- HF trending (Dec 20): 4 Qwen4-35B-A3B entries in top 10.
- **Assessment:** unchanged — CONSIDER TESTING on 32 GB+ only.

### 5. Mistral 5 Nano (Preview, "NemoChonk-Nano-95B-A7B") + Mistral 5 Flash: NEW, Dec 17
- **Sources:** https://ollama.com/library/mistral-5-nano , https://ollama.com/library/mistral-5-nano/tags , https://pasqualepillitteri.it/en/news/43694/mistral-5-nemochonk-flash-nano-open-weights , https://dev.to/huang_stephen/mistral-5-nano-locally-95b-parameters-67b-computed-per-token-d31 , https://atomicagent.io/blog/mistral-5-nano-flash/ , https://www.rakibulinux.com/blogs/mistral-5-nano-self-host-hardware-license-api-cost
- Mistral + NVIDIA, open-weight multimodal MoE. Nano: ~95B total / 6.7B active; Flash: ~422B / 24B active.
- **Ollama:** `mistral-5-nano` is in the official library — default/`95b-a7b` tag **~53–54 GB**; bf16 ~60 GB; ggml-org IQ2_M ~37 GB.
- **Assessment:**
  - ≤16 GB lineup: SKIP (doesn't fit). KEEP `mistral` (7B) for writing — **no new small Mistral**.
  - 64 GB+ machines: WAITLIST/CONSIDER — fast for its size (6.7B active), but it's a preview.
  - Flash: SKIP (server-scale).

### 6. NVIDIA Nemotron 3.5 Decision 8B: CONFIRMED (open item resolved)
- **Sources:** https://build.nvidia.com/nvidia/nemotron-3.5-decision-8b/modelcard , https://thenewstack.io/nvidia-nemotron-decision-model/ , https://blogs.nvidia.com/blog/nemotron-lightning-switchyard-rtx-dgx/ , https://alphasignal.ai/news/nvidia-s-nemotron-3-5-decision-cuts-agent-routing-costs-with-one-forward-pass , https://letsdatascience.com/news/nvidia-releases-open-nemotron-35-decision-model-for-agents-b861f890
- ~8.5B dense, 128K context. Returns a probability per option (no text) — built for routing/classification. ~18 ms median latency (RTX PRO 6000). HF in BF16 and NVFP4. Licence: conflicting (OpenMDW 1.1 vs NVIDIA Nemotron Open Model License) — check before use.
- **Relevance:** This is exactly the job `model-selector-automated.py` does with keyword matching. A learned router could fix the known order-dependent keyword bugs. No Ollama tag found, and it's not a chat model, so it can't simply be `ollama run`.
- **Assessment:** WAITLIST (router candidate) — top of the router list, ahead of pplx-decider-flash etc. Revisit if/when a GGUF/Ollama path exists.

### 7. Sage-Evolve-35B (Shanghai AI Lab / InternLM): NEW, Dec 8
- **Sources:** https://www.toolify.ai/ai-model/internlm-sage-evolve-35b , https://www.orcarouter.ai/blog/sage-evolve-35b-release-date , https://benchlm.ai/models/sage-evolve-35b , https://arxiv.org/pdf/2611.26132
- 35B-A3B MoE fine-tuned from Qwen3.5-35B-A3B-Base via automated post-training; MIT; 262K context; served with LMDeploy/vLLM/SGLang. Benchmark claims disputed (10/14 vs 9/13), no tech report yet.
- **Assessment:** SKIP — 35B class (32 GB+), and Qwen4-35B-A3B is the better-documented option in that slot.

### 8. DeepSeek V4.1-Flash-1214 refresh: NEW checkpoint, Dec 14
- **Sources:** https://llmgateway.io/timeline , https://note.com/fujimotec/n/nb86822371aa8?hl=en
- MIT weights, agent/computer-use focused, #1 on HF trending Dec 20. Server-scale.
- **Assessment:** SKIP (no small distills).

### 9. SenseNova-Loop-9B: still blocked
- **Sources:** https://huggingface.co/drofn/SenseNova-Loop-9B-GGUF , https://huggingface.co/AtomicChat/SenseNova-Loop-9B-GGUF , https://goremy.ai/blog/articles/sensenova-loop-9b-local-vram-quantization
- Model cards still say stock llama.cpp / Ollama / LM Studio can't load it; tracking PR/issue is cited as llama.cpp #32588 or #31571 (sources disagree). No evidence of a merge.
- **Assessment:** unchanged — CONSIDER TESTING, blocked.

### 10. Ollama runtime
- **Sources:** https://en.wikipedia.org/wiki/Ollama , https://www.promptquorum.com/local-llms/top-open-source-models-ollama , https://www.remio.ai/post/ollama-v0-40-19-rc0-tunes-inference-buffers , https://releasebot.io/updates/ollama
- Wikipedia: stable **0.40.21 (Dec 4)** — the release that added `qwen4`. PromptQuorum reports **0.40.22 (Dec 5)**. Nothing newer found; index looks thin. Library reportedly at 278 families (Dec 6).
- **Action:** update to ≥0.40.21 before pulling `qwen4` or `mistral-5-nano`.

### 11. HF trending / LMArena (Dec 20 snapshot)
- **Sources:** https://note.com/fujimotec/n/nb86822371aa8?hl=en , https://github.com/datnguyenquy94/news-radar/issues/1442 , https://trendoday.com/hugging-face/models/2026/12/17
- Top: DeepSeek-V4.1-Flash-1214; 4× Qwen4-35B-A3B variants; Muse-Glimmer-1.5-30B entered at #4 (already waitlisted); apple/FLiTo #9; Mistral NemoChonk-Nano; SteelmanLabs/Dexter-1-0.8B (computer-use agent, SKIP).
- LMArena: no new local-relevant info.

### 12. Vision / audio slots
- **Sources:** https://tokenstrom.com/posts/liquid-ai-s-lfm3-tiny-2b-models-for-speech-vision-and-video-land-in-ol/ , https://llmconfigurator.com/en/blog/local-voice-models-2026
- No new small vision or STT model this week. `lfm3-audio:2b` remains the only Ollama-native STT candidate; Cohere Transcribe 2.0 Nano / Voxtral Transcribe 3 Mini still need non-Ollama tooling.

### 13. Specific candidates from the routine prompt
| Candidate | Status this week |
|---|---|
| qwen2.5-coder:14b | No change. Superseded. SKIP. |
| deepseek-r1 variants | No new small distills (only V4.1-Flash refresh, server-scale). SKIP. |
| mistral-small/large | **Mistral 5 Nano/Flash released** — both too large for ≤16 GB. KEEP `mistral`. |
| llama3.3 | No new variants. SKIP. |
| gemma4 | No new general model. KEEP. |
| llava | Unchanged candidates (qwen3.5:9b, qwen3-vl:4b, lfm3-vl). |
| starcoder2 / granite-code | No updates. SKIP. |
| new code-specific models | **MiniCPM5-15B-A2.5B** (general MoE with strong vendor coding claims) is the new one to test. |

**Honest summary:** 12 items researched; 6 new to the log (MiniCPM5-15B-A2.5B, MiniCPM5-2B, Mistral 5 Nano/Flash, Sage-Evolve-35B, DeepSeek V4.1-Flash-1214, Dexter-1-0.8B) and 2 open items resolved (Nemotron 3.5 Decision exists; Qwen4-35B-A3B has an AA score). **No change to the default lineup.** One new ≤16 GB test candidate.

---

## PHASE 2 — Performance Analysis (task logs)

| Item | Result |
|---|---|
| `templates/task-log-*.md` (excluding template) | **0** |
| Other logs | `task-log-week-1.md` (repo root): unfilled template, unchanged |
| Real tasks logged in last 4 weeks | **0** |
| Tasks by model / success rate | **N/A** (no data) |

**Honest summary:** 11th consecutive week with no data.

---

## PHASE 3 — Model Recommendations (This Week)

**KEEP (No Changes)**
- qwen-1.5b (qwen2.5-coder:1.5b): simple tasks
- qwen-7b (qwen2.5-coder:7b): default coder
- mistral: writing
- gemma4: data, analysis and simple writing
- llava: vision, until a replacement is tested

**CONSIDER TESTING**, ≤16 GB machines (default lineup)
1. **`qwen3.5:9b`** → `qwen-7b` slots and possibly `llava`. Unchanged #1 (6.6 GB, official tag, image input).
2. **MiniCPM5-15B-A2.5B** *(new)* → `qwen-7b` slots. ~10 GB Q4_K_M; 2.5B active so likely faster; vendor coding scores very high but unverified; Ollama path via GGUF + Modelfile, possibly flaky.
3. **SenseNova-Loop-9B**: blocked on llama.cpp/Ollama support.
4. **Ternary Bonsai 2.5 27B** (exploratory): needs PTQ1_0 support.
5. **Mellum2.1 Thinking (12B-A2.5B):** speed option (now has a direct competitor in #2).
6. **`mimo-v2.6:9b`:** only if #1 looks good.
7. **Audio (`media/medium`):** `lfm3-audio` vs Voxtral Transcribe 3 Mini vs Cohere Transcribe 2.0 Nano.
8. **qwen3-vl:4b vs `lfm3-vl`** → `llava`.

**CONSIDER TESTING**, 32 GB+ machines only
1. **`qwen4`** (Qwen4-35B-A3B): ~33–37 GB at Q4; AA Index ~25 (top of its class).
2. `inkling-2-mini` (Ollama: Apple-only)
3. `flint:40b`
4. **64 GB+ only:** `mistral-5-nano` *(new, preview)*, ~53 GB.

**WAITLIST**
- **Qwen4-27B** (top watch item) — beware unofficial "Qwen4-27B" uploads
- **Nemotron 3.5 Decision 8B** *(confirmed)*: top router candidate for replacing keyword detection
- **MiniCPM5-2B** *(new)*: possible `qwen-1.5b` replacement, low priority
- Atlantic Lite 4B; Nemotron 4 (early 2027); MedGemma 2 E4B
- MiniMax M4 weights; LightOnOCR-3-4B / NuExtract3 4B; groundhog-1
- pplx-decider-flash / autotrust-jev / LFM3 d1 / nimble-v3 (router candidates)
- Nemotron 3.5 Bolt E4B; Spark-X2.6-4B, lfm3 (1.7B), Gemma 4 E2B
- MiniCPM-V-4.7-35B-A3B, qwen3.8:27b, Muse Glimmer 1.5 30B, Ripple-65B

**SKIP**
- **New this week:** Mistral 5 Flash (422B), Sage-Evolve-35B, DeepSeek V4.1-Flash-1214, Dexter-1-0.8B (agent-specific), unofficial "Qwen4-27B" repos
- **Carried over:** Ai2 MolmoWeb 2 / DR-Tulu2-4B, InfiX-V1, Atlantic 27B, Looped Qwen4, qwen4_fast, Amazon Ergo, MiniMax M4 (API), ERNIE 5.5 Flash, CellGemma, GLM-5.4, Kimi K3.x, Tencent Hy4, Qwen4-Max, Mistral Large 4, Cohere Command A+, qwen2.5-coder:14b, granite-code, starcoder2

**STORAGE OPTIMIZATION**
- Current usage: **unknown** (`ollama list` can't run in the sandbox). Estimated default lineup ≈ 1 + 4.7 + 4.1 + gemma4 + 4.7 GB.
- Potential savings (unchanged): ~2.8 GB if qwen3.5:9b replaces both qwen2.5-coder:7b and llava; ~4.5 GB speculative on the audio route.
- MiniCPM5-15B-A2.5B would **add** ~5 GB net if it replaced qwen2.5-coder:7b (10 GB vs 4.7 GB) — only worth it if it's clearly better.
- 32 GB+/64 GB+: `qwen4` adds ~33–37 GB, `mistral-5-nano` ~53 GB. Remove experiments first.

---

## PHASE 4 — Decision Tool Changes

**No changes to `tools/model-selector-automated.py`.** Nothing tested locally, no task logs, and no ≤16 GB model has independent evidence of beating current picks.

Pending changes (if local tests succeed):
- qwen3.5:9b or MiniCPM5-15B-A2.5B wins → `coding/medium`, `coding/complex`, `data/medium`, `security/medium` move off `qwen-7b`.
- Image-capable winner → `image/simple`, `image/medium` off `llava`.
- STT winner → `media/medium`.
- Optional `--ram-gb` tiering routing `coding/complex` / `analysis/medium` to `qwen4` on 32 GB+.
- Longer term: replace keyword category detection with a learned router (Nemotron 3.5 Decision) once a local runtime path exists.

Open tool issues (carried over): `qwen-1.5b`/`qwen-7b` aren't real Ollama tags; keyword detection is order-dependent; `media/medium` routes audio to a text-only coder.

---

## Process Recommendation (carried over, 11th week)

1. **Network:** allow `ollama.com`, `huggingface.co`, `github.com` in the cloud environment's network settings. Without them this report relies on secondary blogs.
2. **Data:** log real tasks in `templates/task-log-week-N.md`, or drop Phase 2 from the routine.
3. **Tooling:** create `tools/model-monitor.py`, or drop the step.
4. **Local tests (needs the user):** qwen3.5:9b vs MiniCPM5-15B-A2.5B vs qwen2.5-coder:7b on 2–3 real coding tasks.

---

## Next Week Focus
1. **2026-12-28 run:**
   - Has official Qwen4-27B shipped (Qwen org on HF, not third-party)?
   - Any independent eval of MiniCPM5-15B-A2.5B? Does stock Ollama load it cleanly?
   - SenseNova-Loop llama.cpp merge?
   - Any GGUF/Ollama path for Nemotron 3.5 Decision?
   - Ollama releases after 0.40.22?
2. **Needs the user, locally:** the qwen3.5:9b / MiniCPM5 coding test (blocked 11 weeks).
