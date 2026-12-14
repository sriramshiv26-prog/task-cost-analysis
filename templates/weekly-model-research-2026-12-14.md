# Weekly Model Research — Week of 12/14 - 12/20, 2026

**Research Date:** 2026-12-14
**Researcher:** Claude (scheduled cloud routine)
**Previous report:** `templates/weekly-model-research-2026-12-07.md`

---

## Run Notes / Limitations (read first)

- `tools/model-monitor.py` **still doesn't exist** (10th week in a row). Running `python3 tools/model-monitor.py --research` fails with `No such file or directory`.
- Direct access is still blocked:
  - `curl` returns `000` for `ollama.com/library` and `huggingface.co/api/models`. The proxy refuses both with HTTP 403 because the environment's network settings don't allow those hosts.
  - `curl` returns `403` for `github.com/ollama/ollama/releases`.
  - WebFetch fails DNS for `beevr.ai` and `opensourcegen.com`.
- **Every finding below comes from web-search snippets.** Verify on the primary pages before acting.
- The search index looks thin after about Dec 7. I found **almost nothing dated Dec 8–13**, which may be an indexing gap rather than a quiet week.
- There's no Ollama or GPU in the sandbox, so nothing was pulled or benchmarked.

---

## PHASE 1 — Findings (since 2026-12-07)

**Headline: a quiet week for the ≤16 GB lineup.**
- Two open items from last week are now resolved:
  - The official Ollama `qwen4` library page exists. Its default tag is ~36–37 GB.
  - SenseNova-Loop-9B has an official GGUF, but stock Ollama probably can't load it yet.
- There's still no small Qwen4 model.
- New small releases are a 4B general model (Atlantic Lite 4B), a 450M speech model (Cohere Transcribe 2.0 Nano) and a set of Ai2 agent models. None of them changes a default pick.

### 1. Qwen4-35B-A3B: official Ollama library page confirmed (open item resolved)
- **Sources:**
  - Ollama announcement: https://x.com/ollama/status/2128693037203419444. It says `ollama run qwen4` and also gives `ollama launch claude --model qwen4`.
  - Tag pages:
    - https://ollama.com/library/qwen4:35b-a3b-q4_K_M
    - https://ollama.com/library/qwen4:35b-a3b-nvfp4
    - https://ollama.com/library/qwen4:35b-a3b-mlx-bf16
    - https://ollama.com/library/qwen4:35b-a3b-bf16
    - https://ollama.com/library/qwen4:35b-a3b-gguf-bf16
  - Specs and VRAM write-up: https://vdf.ai/blog/qwen-4/
- **Tags (per snippets):**
  - The default is 4-bit at **~36–37 GB**.
  - BF16 is ~114 GB.
  - An NVFP4 tag exists for Apple Silicon, and there's an MLX BF16 tag.
- **Fit on smaller machines:**
  - An Ollama user on a **24 GB MacBook Air with Ollama 0.40.21** says it refused to load: it needed 33.4 GiB but only 17.3 GiB was available to the GPU. Sources:
    - https://pub.towardsai.net/qwen4-is-a-35-gb-download-heres-how-it-runs-in-24-gb-4b738602e8c2
    - https://alphasignal.ai/model/unsloth-squeezes-alibaba-s-qwen4-35b-into-24-gb-macs
  - Unsloth's dynamic 4-bit MLX quant reportedly fits 24 GB Macs, but that's outside Ollama.
  - A community project, `qwen4_fast` (https://github.com/chenwainuo/qwen4_fast), claims to run it on "12 to 32 GB NVIDIA GPUs and 16 GB+ Macs" using custom engines. This is **unverified, and those engines aren't Ollama**.
  - The ggml-org guidance is unchanged: start with a 32 GB Mac for Q4_K_M. Source: https://flaviocopes.com/qwen4-35b-a3b/
- **Independent quality data:**
  - There's **no Artificial Analysis entry and no LMArena entry** found yet.
  - Community LiveCodeBench v6 numbers vary widely depending on token cap and setup:
    - 48% at an 8K cap
    - ~71–73% at 32K
  - An 8K-cap comparison of 175 problems found a UD-IQ4_XS quant within one problem of a reference build. This partly **eases last week's worry** about the single-author Q4 collapse result (10/32), though cap and protocol differ.
  - "Looped Qwen4" derivative claims (+18 pp) **did not replicate** in independent re-tests. Treat them as hype.
  - Sources:
    - https://github.com/chenwainuo/qwen4_fast
    - https://blog.tiltastech.com/projects/looped-qwen4-35b-recurrent-depth/
    - https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B-GGUF
    - https://huggingface.co/rapid-mlx/Adaptive-Looped-Qwen4-35B-A3B
- **HF trending:** Qwen4 builds hold 9 of the top 20 trending spots, according to https://tproger.ru/news/sborki-qwen4-zanyali-8-iz-20-mest-v-tope-trendov-hugging-face
- **Assessment:**
  - Still **CONSIDER TESTING on 32 GB+ machines only** (`ollama pull qwen4` with a current Ollama release).
  - On 16 GB or 24 GB machines: WAITLIST. Don't try the default tag.
  - Re-check the "Q4 is bad for coding" caveat with your own tasks; the new evidence is mixed rather than damning.

### 2. Smaller Qwen4 models (27B / 9B / Coder): still not released
- **Sources:**
  - https://x.com/UnslothAI/status/2122156142860386600 ("smaller Qwen4 models soon; Qwen4-27B will run on 16GB RAM")
  - https://www.yottalabs.ai/post/qwen-4-27b-release-date-specs-hardware-what-is-known-2026
  - https://promtime.net/industry/en/post/qwen4-27b-shows-up-in-hugging-face-code
  - https://techresearchonline.com/news/qwen4-open-weight-model/
  - https://www.betterclaw.io/blog/qwen-4-vs-qwen-3-8
- **Status:**
  - Qwen4-27B is referenced in transformers code, but there's no public HF repo.
  - There's no 9B model.
  - A "Qwen 4 Coder 32B-A3B" listing is a phantom with no repo.
- **Why it matters:** Unsloth claims Qwen4-27B will run in 16 GB RAM. If that's true, it becomes **the top candidate for the default lineup** the day it ships.
- **Assessment:** WAITLIST. This is the #1 thing to watch next week.

### 3. SenseNova-Loop-9B: official GGUF exists, Ollama support doubtful (open item resolved)
- **Sources:**
  - https://huggingface.co/sensenova/SenseNova-Loop-9B-GGUF
  - https://openclawdc.com/blog/can-i-run-sensenova-loop-9b-locally/
  - https://inferencekey.com/research/sensenova-loop-9b-looped-one-gpu
  - https://llmrun.dev/model/sensenova-sensenova-loop-9b
  - https://huggingface.co/AtomicChat/SenseNova-Loop-9B-GGUF
  - https://huggingface.co/drofn/SenseNova-Loop-9B-GGUF
- **Available files:**
  - The official GGUF comes in BF16, Q8_0, Q5_K_M and Q4_K_M, the last at **~5.8 GB**. There's also a vision projector, and the licence is Apache 2.0.
- **Ollama status:**
  - The llama.cpp PR was **unmerged as of Nov 20**.
  - Community quants need SenseNova's llama.cpp fork.
  - The Ollama library search returned nothing as of Nov 25.
  - Some model cards show `ollama run hf.co/...`, but other sources say stock Ollama can't load it.
- **Speed:** inferencekey's headline says it "fits a 20 GB card, and pays in speed". That fits the worry that loop models are slow.
- **Assessment:** keep it on CONSIDER TESTING, but **blocked** until llama.cpp/Ollama support merges. It's still ranked after `qwen3.5:9b`.

### 4. Ternary Bonsai 2.5 27B / Voxtral Transcribe 3 Mini
- Searches found **no new Ollama or GGUF status** for either one.
- Status is unchanged from last week:
  - Bonsai needs the PTQ1_0 llama.cpp format.
  - Voxtral Ollama support is unconfirmed.
- **Assessment:** no change. Bonsai stays on CONSIDER TESTING (exploratory). Voxtral stays on CONSIDER TESTING for audio.

### 5. Cohere Transcribe 2.0 (2B) + Transcribe 2.0 "Nano" (~450M): NEW, Dec 4
- **Sources:**
  - https://www.orcarouter.ai/blog/cohere-transcribe-2-0-nano-release
  - https://www.orcarouter.ai/blog/cohere-transcribe-2-0-vs-cohere-transcribe-2-0-nano
  - https://www.nocode.mba/ai-release-tracker/2026/12
- **What it is:**
  - Speech recognition in 14 languages, under Apache 2.0, with weights on HF.
  - A third-party blog says Nano beats the 2B model on English, long-form, far-field and hallucination.
  - Cohere itself reportedly calls them "2B and 0.5B".
- **Relevance:** this is another option for the **`media/medium` audio gap**. At 450M it would cost almost no storage.
- **Assessment:** CONSIDER TESTING alongside `lfm3-audio` and Voxtral Transcribe 3 Mini. It's probably not served by Ollama; it may need transformers or whisper.cpp-style tooling. Check before committing.

### 6. Atlantic Lite 4B 1.0 / Atlantic 27B 1.0 (Krummholz AI): NEW, Dec 7
- **Sources:**
  - https://www.nocode.mba/ai-release-tracker/releases/atlantic-lite-4b-1-0
  - https://www.nocode.mba/ai-release-tracker/2026/12
- **What it is:**
  - Text and image input, Apache 2.0.
  - The Lite model targets phones and laptops.
  - Its "search kit" is said to help it cite sources and abstain when evidence is missing.
  - All benchmarks are vendor-run.
- **Unknowns:** no Ollama tag found, no independent evals, and an unfamiliar vendor.
- **Assessment:** WAITLIST. It's interesting as a small vision model, but `qwen3.5:9b` and `qwen3-vl:4b` are better-established candidates for the `llava` slot.

### 7. Ai2 MolmoWeb 2 (4B/9B/27B) and DR-Tulu2-4B: NEW, Dec 1–2
- **Source:** https://www.nocode.mba/ai-release-tracker/2026/12
- **What it is:**
  - MolmoWeb 2 is a set of visual web-browsing agents.
  - DR-Tulu2-4B is a deep-research agent.
  - Both are fully open: weights, data and code.
- **Relevance:** these are specialized agent models, and none matches a selector category.
- **Assessment:** SKIP. I'm logging them for the research trail.

### 8. InfiX-V1 (209B-A14B): NEW, Dec 1
- **Source:** https://www.nocode.mba/ai-release-tracker/2026/12
- **Assessment:** SKIP. Server-scale.

### 9. NVIDIA Nemotron 4: announced, no weights
- **Sources:**
  - https://www.cnbc.com/2026/12/01/nvidia-nemotron-4-open-models.html
  - https://www.epifive.com/blog/nvidia-open-models-nemotron-4-enterprise-guide
  - https://en.wikipedia.org/wiki/Nemotron
- **What was announced:** on Dec 1, NVIDIA announced Ultra, Super and Lightning sizes. Super is due "early 2027", and there are no weights or model cards yet.
- **Unconfirmed:** a "Nemotron 3.5 Decision" (8B, routing/classification) was said to be due in mid-December. I couldn't confirm it exists.
- **Training data:** NVIDIA published 72 training datasets for Nemotron 3/3.5 (Dec 12). Source: https://opentools.ai/news/nvidia-nemotron-open-training-data-datasets-hugging-face-how-to-use-guide
- **Assessment:**
  - Nemotron 4: WAITLIST until early 2027.
  - "3.5 Decision": watch as an ML router candidate, next to the existing router waitlist.

### 10. Ollama runtime
- **Sources:**
  - https://www.remio.ai/post/ollama-v0-40-20-rc0-updates-llama-server
  - https://en.wikipedia.org/wiki/Ollama
  - https://releasebot.io/updates/ollama
  - the towardsai post in item 1, which mentions 0.40.21
- **What I found:**
  - v0.40.20-rc0 (Nov 28) updated llama-server.
  - Wikipedia still lists 0.40.19 as stable.
  - A user report mentions running **0.40.21**, so newer releases than 0.40.19 exist.
  - **I found no December release notes.**
- **Action:** check https://github.com/ollama/ollama/releases and update before pulling `qwen4`.

### 11. Other families (Gemma / Mistral / DeepSeek / Llama / Cohere Command)
- **Sources:**
  - https://www.nocode.mba/ai-release-tracker/2026/12
  - https://cohere.com/blog/command-a-plus
- **Gemma:** no new general model. MedGemma 2 (Dec 3) is already waitlisted. KEEP `gemma4`.
- **Mistral:** no new Small or 7B. KEEP `mistral`.
- **DeepSeek:** no new small R1 distills. SKIP.
- **Llama:** no release. SKIP.
- **Cohere Command:** no December release. Command A+ (May) is still the latest, and it's server-scale. SKIP.

### 12. HF trending / LMArena
- **HF trending:** Qwen4 derivatives dominate, with 9 of the top 20 per tproger. I found no clean December API snapshot.
- **LMArena:** I found no December snapshot, and Qwen4-35B-A3B isn't listed in any indexed result. The top open-weight models are still ≥700B-class.
- **Impact on local picks:** none.
- **Sources:**
  - https://modelgrep.com/trending
  - https://presenc.ai/research/huggingface-trending-models-november-2026
  - https://lmarena.ai/leaderboard/text

### 13. Specific candidates from the routine prompt
| Candidate | Status this week |
|---|---|
| qwen2.5-coder:14b | No change. Superseded. SKIP. |
| deepseek-r1 variants | No new small distills. SKIP. |
| mistral-small/large | No new releases. KEEP `mistral`. |
| llama3.3 | No new variants. SKIP. |
| gemma4 | No new general model. KEEP. |
| llava | Candidates are unchanged: qwen3.5:9b, qwen3-vl:4b, lfm3-vl. Atlantic Lite 4B is new on the waitlist. |
| starcoder2 / granite-code | No updates. SKIP. |
| new code-specific models | None new at ≤16 GB. Qwen4 Coder doesn't exist. Loop-9B is blocked on runtime support. |

**Honest summary:**
- I researched 12 items: 5 new to the log and 2 that resolve open items.
- **Nothing changes the default ≤16 GB lineup this week.**
- `qwen3.5:9b` is still the #1 test candidate. The biggest thing to watch is a Qwen4-27B release, which reportedly targets 16 GB.

---

## PHASE 2 — Performance Analysis (task logs)

| Item | Result |
|---|---|
| `templates/task-log-*.md` (excluding template) | **0** |
| Other logs | `task-log-week-1.md` (repo root): unfilled template, unchanged |
| Real tasks logged in last 4 weeks | **0** |
| Tasks by model / success rate | **N/A** (no data) |

**Honest summary:** This is the **10th consecutive week with no data**, so Phase 2 still produces nothing.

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
2. **SenseNova-Loop-9B**: official Q4_K_M is ~5.8 GB. **Blocked** until llama.cpp/Ollama support merges, and it's likely slow.
3. **Ternary Bonsai 2.5 27B** (exploratory, ~6 GB): needs PTQ1_0 support.
4. **Mellum2.1 Thinking (12B-A2.5B):** the speed option.
5. **`mimo-v2.6:9b`:** only if #1 looks good.
6. **Audio (`media/medium`):** `lfm3-audio` vs Voxtral Transcribe 3 Mini (4B) vs **Cohere Transcribe 2.0 Nano (~450M)** *(new)*.
7. **qwen3-vl:4b vs `lfm3-vl`** → `llava`.

**CONSIDER TESTING**, 32 GB+ machines only
1. **`qwen4` (Qwen4-35B-A3B)**. The official Ollama tag is confirmed: ~36–37 GB default, so 48 GB is comfortable and 32 GB is tight. Use the latest Ollama.
2. `inkling-2-mini` (Ollama: Apple-only)
3. `flint:40b`

**WAITLIST**
- **Qwen4-27B** (top watch item, reportedly 16 GB-capable) and other small Qwen4 dense/coder models
- **Atlantic Lite 4B** *(new)*: small vision model, vendor-only evals, no Ollama tag
- **Nemotron 4** *(new, announced)*: early 2027. "Nemotron 3.5 Decision" (unconfirmed) as a router candidate
- MedGemma 2 E4B (specialized medical; specialized tasks still route to Claude)
- MiniMax M4 weights; LightOnOCR-3-4B / NuExtract3 4B; groundhog-1
- pplx-decider-flash / autotrust-jev / LFM3 d1 / nimble-v3 (router candidates)
- Nemotron 3.5 Bolt E4B; Spark-X2.6-4B, lfm3 (1.7B), Gemma 4 E2B
- MiniCPM-V-4.7-35B-A3B, qwen3.8:27b, Muse Glimmer 30B, Ripple-65B

**SKIP**
- **New this week:**
  - Ai2 MolmoWeb 2 and DR-Tulu2-4B (agent-specific)
  - InfiX-V1 (209B)
  - Atlantic 27B (no advantage over waitlisted 27B options)
  - "Looped Qwen4" derivatives (claims didn't replicate)
  - qwen4_fast custom engine (not Ollama, unverified)
- **Carried over:**
  - Amazon Ergo, MiniMax M4 (API), ERNIE 5.5 Flash, DeepSeek V4.1 Flash, CellGemma
  - GLM-5.4, Kimi K3.x, Tencent Hy4, Qwen4-Max, Mistral Large 4, Cohere Command A+
  - qwen2.5-coder:14b, granite-code, starcoder2

**STORAGE OPTIMIZATION**
- Current usage: **unknown**, because `ollama list` can't run in the sandbox. The estimated default lineup is ~1 + 4.7 + 4.1 + gemma4 + 4.7 GB.
- Potential savings:
  - **About 2.8 GB** if qwen3.5:9b (6.6 GB) replaces both qwen2.5-coder:7b and llava. This depends on the test.
  - **About 4.5 GB** if Cohere Transcribe 2.0 Nano (<1 GB) replaces the audio route, compared with a 4–5 GB general model for STT. That's speculative.
- Warning for 32 GB+ machines: `qwen4` adds **~36–37 GB** with the default tag, so remove experimental models first.

---

## PHASE 4 — Decision Tool Changes

**No changes to `tools/model-selector-automated.py`.** Reasons:
- Nothing was tested locally, there are no task logs, and no new ≤16 GB model beats the current picks on evidence.
- Qwen4 still needs 32 GB+, and the selector has no hardware tiers.

Pending changes (unchanged), if the local tests succeed:
- If qwen3.5:9b wins: `coding/medium`, `coding/complex`, `data/medium` and `security/medium` move from `qwen-7b` to `qwen3.5:9b`.
- If it handles images adequately: `image/simple` and `image/medium` move from `llava` to the winner.
- If an STT model works: `media/medium` moves to `lfm3-audio`, Voxtral Transcribe 3 Mini or Cohere Transcribe 2.0 Nano, whichever wins.
- Optional `--ram-gb` flag or a 32 GB-tier table that routes `coding/complex` and `analysis/medium` to `qwen4`.

Open tool issues (carried over):
- The aliases `qwen-1.5b` and `qwen-7b` aren't real Ollama tags.
- Keyword detection depends on order.
- `media/medium` routes audio to a text-only coder.

---

## Process Recommendation (carried over, 10th week)

1. **Network:** allow `ollama.com`, `huggingface.co` and `github.com` in the cloud environment's network settings. The search index also seems to lag about a week, so primary sources would make this report more current.
2. **Data:** log real tasks in `templates/task-log-week-N.md`, or remove Phase 2 from the routine.
3. **Tooling:** create `tools/model-monitor.py`, or remove the step.
4. **Local tests (needs the user):**
   - qwen3.5:9b vs qwen2.5-coder:7b on 2–3 real tasks.
   - On 32 GB+, `ollama pull qwen4`.

---

## Next Week Focus
1. **2026-12-21 run:**
   - **Has Qwen4-27B (or any small Qwen4) shipped?** If it fits 16 GB, it jumps to the #1 test candidate.
   - Has the SenseNova-Loop llama.cpp/Ollama support merged?
   - Is Qwen4-35B-A3B on Artificial Analysis or LMArena yet?
   - Fill the Dec 8–13 indexing gap, and check whether "Nemotron 3.5 Decision" is real.
   - Which Ollama stable release is current (0.40.21+)?
2. **Needs the user, locally:** the qwen3.5:9b test, which has been blocked for 10 weeks.
