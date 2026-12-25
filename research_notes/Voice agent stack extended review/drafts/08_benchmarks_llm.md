## Gemma 4 31B and Qwen3.8 27B are the open LLMs to build on, and the benchmarks do not separate them for English

Two Apache 2.0 models have strong voice evidence and fit on one GPU. On the current Pipecat-based voice benchmark, **Gemma 4 31B passes 96.4% of turns and Qwen3.8 27B passes 96.0%**, against 99.9% for the best proprietary rows that answer in under a second ([aiewf-eval README](https://github.com/kwindla/aiewf-eval/blob/main/README.md)). Choose Qwen for long tool procedures. Choose Gemma for conversation, strict wording rules and any Indian language.

Three limits apply to everything below:

- **The 101 ms figure for Qwen is one request at a time.** Under a voice-shaped load on the same card, 4-bit Gemma 4 31B stays inside 300 ms for 3 simultaneous requests, and 4-bit Qwen3.8 27B for none ([Softcery](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090)).
- **Thinking must stay off to meet a voice latency budget, and that costs instruction following.** Without it, the two score between 38% and 54% on IFBench, an instruction-following test ([OINF](https://oinf.org/llms/qwen3-8-27b), [Artificial Analysis](https://artificialanalysis.ai/models/gemma-4-31b)). Enforce unbreakable rules in code.
- **Most evidence that separates the two is vendor-run.** The runners with no identified model or hosting business (Artificial Analysis, LMArena, Sthānika) do not test voice.

### How to read the tables

| Term | Meaning here |
|---|---|
| V / I | V: the runner sells a model, hosting or voice product related to the result. I: no such stake was identified. |
| Thinking off / on | Whether the model reasons before answering. Results are kept in separate tables or labelled. "Low" and similar names are effort levels. |
| TTFT, TTFAT | Time to first token of any kind; time to first *answer* token or tool call, which leaves out reasoning tokens. |
| Requests in flight | LLM requests being processed at one moment. **This is not a number of calls.** A call has a request in flight only during the LLM part of a turn. |
| N | Complete 30-turn conversations scored. Rows with N well below 30 are weak evidence. |
| FP8, NVFP4, W4A16, INT4 | 8-bit and 4-bit weight formats. BF16 is unquantised. |
| Baseline | A proprietary model, shown for comparison only. |
| – | The source gives no value. |

Scores are comparable only inside one table and one runner. All boards were read on 25 December 2026. "Relevant to voice" means about 36B parameters or fewer, plus larger open models that appear on a voice board or fit one server GPU.

### Best open model for each use, and what it loses

| Use | Pick (licence) | Why | Loss to the best proprietary model on the same test |
|---|---|---|---|
| English, conversation with a few simple tools | Gemma 4 31B (Apache 2.0) | 96.4% of voice turns; IFBench 53.5% with thinking off | 3.5 points of turn pass rate; tool errors on 3.3% of turns against 0.0–0.1% ([aiewf-eval](https://github.com/kwindla/aiewf-eval/blob/main/README.md)) |
| English, long tool procedures with look-ups | Qwen3.8 27B (Apache 2.0) | τ³ Banking 20.0% against 8.9% for Gemma, thinking off; tool errors on 1.6–1.9% of voice turns | 3.9 points of turn pass rate hosted at FP8, 4.8 at 4 bits on an RTX 5090 ([aiewf-eval](https://github.com/kwindla/aiewf-eval/blob/main/README.md)) |
| Hindi and other Indian languages | Gemma 4 31B (Apache 2.0) | 85.29 on MILU; 68.0 on Samvaad bench; 1.31 tokens per English token in Hindi, against 2.01 for Qwen | 2.3 points on Sarvam's suite ([Sarvam card](https://huggingface.co/sarvamai/sarvam-105b-1711)); 101 rating points on LMArena non-English ([LMArena](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset)). No test compares both kinds of model on Hindi voice turns |
| Lowest latency, self-hosted | Qwen3.8 27B NVFP4 on SGLang (Apache 2.0) | Median 101 ms at a 95.1% pass rate, one request at a time | 4.8 points, for an answer 720–737 ms sooner than the 99.9% rows ([aiewf-eval](https://github.com/kwindla/aiewf-eval/blob/main/README.md)) |
| Lowest latency, hosted | Gemma 4 31B (Apache 2.0) | 126 ms at Hopper and 204 ms at LiveKit, both medians | 9.5 points of task completion against Gemini 3.5 Flash-Lite, which is 374 ms slower ([Speko](https://speko.com/benchmarks/llm)); intervals are wide |
| One 24 GB card | Gemma 4 26B-A4B, 4-bit (Apache 2.0) | 8 requests in flight inside 300 ms on an RTX 3090; no dense 27B build manages one | 16.5 points; tool errors on 13.4% of turns ([aiewf-eval](https://github.com/kwindla/aiewf-eval/blob/main/README.md)) |
| Small fallback, conversation or Indian languages | Gemma 4 12B or E4B (Apache 2.0) | 16–48 requests in flight inside 300 ms on an RTX 5090 for the quantised builds | Not measured: no model of 15B or fewer has a voice-benchmark row |
| Small fallback, English multi-step tools | Qwen3.5 4B or 9B (Apache 2.0) | 87.7% and 85.1% on τ²-Bench Telecom, thinking off | Not measured on voice; IFBench is only 33–38% |

Figures without a link here are sourced in the sections below.

A 96% pass rate is a larger gap than it looks. Over a 30-turn call it works out to 1.1 to 1.5 failed turns, against about one failed turn in 33 calls at 99.9%. The comparison narrows at equal speed: Claude Haiku 5.5 scores 94.7–97.2% at 556–651 ms, against 96.0–96.4% for the hosted open pair at 497–649 ms ([aiewf-eval](https://github.com/kwindla/aiewf-eval/blob/main/README.md)). The open models lose to the best proprietary model, but not clearly to the one a latency-bound agent would use.

### Head to head: Qwen leads on multi-step tools, Gemma on wording, languages and human preference

| Test | Run by | Gemma 4 31B | Qwen3.8 27B | Ahead |
|---|---|---|---|---|
| **Thinking off** | | | | |
| [aiewf-eval](https://github.com/kwindla/aiewf-eval/blob/main/README.md), October: turns passed | Daily, V | 96.4% | 96.0% FP8; 95.1% NVFP4 | Level |
| Same: tool errors | Daily, V | 3.3% | 1.6% FP8; 1.9% NVFP4 | Qwen |
| Same: TTFAT p50 / p95, hosted at Baseten | Daily, V | 497 / 629 ms | 649 / 801 ms | Gemma |
| [Speko](https://speko.com/benchmarks/llm): task done | Speko, V | 85.26% | 86.14%; 84.74% | Level |
| Same: refusal quality | Speko, V | 96.7% | 80.0%; 87.8% | Gemma |
| [τ³ Banking](https://artificialanalysis.ai/models/qwen3-8-27b) | Artificial Analysis, I | 8.9% | 20.0% | Qwen |
| [BFCL 7-category subset](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090), 4-bit | Softcery, V | 76 | 75 | Level |
| Same run: IFBench, 4-bit | Softcery, V | 53 | 44 | Gemma |
| [Voice load on an RTX 5090](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090), 4-bit: TTFT p90 at one request | Softcery, V | 225 ms | 348 ms | Gemma |
| Same: requests in flight inside 300 / 500 ms | Softcery, V | 3 / 3 | 0 / 6 | Split |
| [Progress Index v1](https://artificialanalysis.ai/leaderboards/models) | Artificial Analysis, I | 232.9 | 256.0 | Qwen |
| **Thinking on** | | | | |
| [τ²-bench](https://huggingface.co/sarvamai/sarvam-105b-1711), three-domain mean | Sarvam, V | 81.1 | 85.8 | Qwen |
| [τ³ banking](https://www.sarvam.ai/blogs/sarvam-105b-1711) | Sarvam, V | 18.6 | 50.3 | Qwen |
| [BFCL v4 overall](https://huggingface.co/sarvamai/sarvam-105b-1711) | Sarvam, V | 68.8 | 71.6 | Qwen |
| Same card: IFBench, strict scoring | Sarvam, V | 77.8 | 79.6 | Qwen |
| Same card: Indic suite | Sarvam, V | 78.6 | 64.8 | Gemma |
| **Setting not stated, or not applicable** | | | | |
| [LMArena text](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset), style control | LMArena, I | 1452 | 1435 | Gemma |
| Same: non-English prompts | LMArena, I | 1438 | 1424 | Gemma |
| [Tokens for Hindi](https://aimresearch.co/benchmarks/indic-token-tax) relative to English | AIM Research, stake not recorded | 1.31 | 2.01 | Gemma |

"Level" means the gap is too small, or the sample too thin, to act on. Speko's 95% intervals run from 72% to 97% for Qwen at Cerebras and from 68% to 100% for Gemma at Hopper ([Speko](https://speko.com/benchmarks/llm)).

### Benchmark register

The last two columns show whether the benchmark has a row for each candidate.

| Benchmark | Run by, and stake | Measures | Snapshot | Gemma 4 31B | Qwen3.8 27B |
|---|---|---|---|---|---|
| **Voice agents** | | | | | |
| [aiewf-eval](https://github.com/kwindla/aiewf-eval), current table | V: the head of Daily, which sells voice infrastructure and maintains Pipecat | 30 conversations of 30 turns over a 12K-token knowledge base; tool use, instructions, grounding, TTFAT | Re-judged 17–19 Oct 2026 | Yes | Yes |
| [aiewf-eval on pipecat.ai](https://www.pipecat.ai/benchmarks/voice-readiness) | V: same | Same runs, earlier judge | 18 Aug 2026 | Yes | Yes |
| [LiveKit capability](https://livekit.com/benchmarks/capabilities) and [latency](https://livekit.com/benchmarks/latency) | V: sells hosted Gemma 4 31B | 100 scripted hotel calls; replayed support chat every 10 minutes | 21 Dec 2026; rolling 7 days | Yes | No |
| [Speko LLM board](https://speko.com/benchmarks/llm) | V: sells a model router | 19 scripted scenarios, TTFT on an agent turn | Rows 4 Oct – 10 Dec 2026 | Yes | Yes |
| [Coval](https://benchmarks.coval.ai/llm), [Hamming](https://hamming.ai/blog/voice-agent-llm-benchmark), [Retell vCX](https://www.retellai.com/blog/best-llm-for-voice-ai-agents) | V: testing vendors; Retell ranks its own model first | Latency, adherence, phrasing, tools | Live; 13 Nov 2026; live | None seen; Retell not established | None seen; Retell not established |
| [Cekura workflows](https://benchmarks.cekura.ai/voice-agent-workflows) | V: testing vendor | Whole platforms, 82 scenarios × 3 | Live | No | No |
| [τ-Voice](https://taubench.com/voice-leaderboard.json) | V: Sierra sells service agents; many self-submissions | Full voice agents on τ²-bench tasks | Latest entry 16 Dec 2026 | No | No |
| [VoiceAgentBench](https://arxiv.org/html/2510.07978) | V: Krutrim ships Indic models | Tool calling from speech, English and six Indic languages | 2025 paper | No | No |
| **Tools and instructions** | | | | | |
| [BFCL V4](https://gorilla.cs.berkeley.edu/leaderboard.html) | I: UC Berkeley | Function-call accuracy, multi-turn, irrelevance | 12 Apr 2026 | No | No |
| [τ²-bench and τ³ banking](https://taubench.com/leaderboard?benchmark=core) | V: Sierra | Tool-using service agent, pass^k | Read 25 Dec 2026 | No | No |
| [Artificial Analysis runs](https://artificialanalysis.ai/methodology/intelligence-benchmarking) | I: sells data and reports | τ²-Bench Telecom (now legacy), τ³ Banking, IFBench | 25 Dec 2026 | Yes | τ³ only |
| [Sarvam-105B-1711 card](https://huggingface.co/sarvamai/sarvam-105b-1711) | V: rival model maker | τ², τ³, BFCL, IFBench, Indic suite; thinking on | 22 Nov 2026 | Yes | Yes |
| [Third Intelligence card](https://huggingface.co/third-intelligence/edama-petit-0.1-31b-a3b) | V: rival model maker | τ², BFCL without agentic tasks; thinking on | Dec 2026 | Yes | No |
| MCP boards (listed under tool calling) | Mixed | Multi-step work over MCP servers | 2025–2026 | No | No |
| **Speed and serving** | | | | | |
| [Artificial Analysis performance](https://artificialanalysis.ai/methodology/performance-benchmarking) | I | Hosted TTFT and tokens/s, measured from us-central1 | 5-day average | Yes | Yes |
| [Winder.AI](https://winder.ai/vllm-vs-ollama-vs-sglang-llm-inference-comparison) | I: consultancy that says it sells none of the engines | Five engines on one H100 at 1, 10, 50 in flight | 25 Sep 2026 | No | Yes |
| [Spheron](https://github.com/spheronai/gpu-benchmarks) | V: GPU cloud | GPUs, engines, quantisation | Oct–Nov 2026 | No | Yes |
| [Softcery voice test](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090) | V: voice consultancy that sells self-hosted stacks | Replayed voice-call prompts per GPU, thinking off | 6–12 Nov 2026 | Yes | Yes |
| [OINF index](https://oinf.org/llms) | V: Softcery | Fresh 1,000-token prompts per GPU, plus quality tests | 24–27 Nov 2026 | Page returned 404 | Yes |
| [InferenceX](https://inferencex.semianalysis.com/run) | I: SemiAnalysis | Tokens/s per GPU against speed per user | gpt-oss runs Feb–May 2026 | No | No |
| [MLPerf Inference v6.1](https://mlcommons.org/2026/09/mlperf-inference-v6-1-results) | Industry consortium; vendors submit | Throughput under latency limits | 16 Sep 2026 | No | No |
| **Indian languages** | | | | | |
| [MILU, Gnani run](https://huggingface.co/gnani/gnani-evon-v3.3-30B-A3B) | V: rival model maker | Multiple-choice knowledge, 11 languages | Card read 25 Dec 2026 | Yes | No |
| [MILU, Sthānika run](https://sthanika.ai/research/milu-2026) | I | Same, 79,608 questions | 9 Sep 2026 | No | No (Qwen3.6) |
| [Samvaad bench v2.1](https://huggingface.co/datasets/sarvamai/samvaad-bench-v2.1) | V: Sarvam sells the Samvaad platform | 338 voice-agent turns, English and 12 Indian languages | 21 Nov 2026 | Yes | No |
| [IndicLLMs](https://indicllms.com/leaderboards) | I: no ranked model of its own identified | Product tasks and knowledge, 4-bit through Ollama | 27 Nov 2026 | No | Yes |
| [Indic token tax](https://aimresearch.co/benchmarks/indic-token-tax) | AIM Research; stake not recorded | Tokens relative to English | 7 Dec 2026 | Yes | Yes |
| **General** | | | | | |
| [LMArena text](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset) | I: commercial terms with model makers not checked | Blind human votes | 24 Dec 2026 | Yes | Yes |
| [Progress Index v1](https://artificialanalysis.ai/methodology/progress-index) | I: Artificial Analysis | One capability scale over its own tests | 25 Dec 2026 | Yes | Yes |
| [Intelligence Index v5.1](https://artificialanalysis.ai/leaderboards/models) | I: Artificial Analysis | Nine mostly agentic tests | 25 Dec 2026 | No | No |

### Voice-agent benchmarks: two open models reach 95% on one GPU

**aiewf-eval, October 2026 table (use this one)**

A Claude judge marks each turn for tool use, instruction following and grounding, and a turn passes only if all three are right. Pass rates count completed conversations only ([aiewf-eval](https://github.com/kwindla/aiewf-eval)). All 21 open-weight rows are shown ([README table](https://github.com/kwindla/aiewf-eval/blob/main/README.md)).

| Model (setting) | Licence | Pass | Tool err | Instr err | KB err | TTFAT p50 / p95 / max (ms) | Where | N |
|---|---|---|---|---|---|---|---|---|
| kimi-k2.6 (thinking on) | Modified MIT | 98.8% | 0.9% | 0.1% | 0.2% | 1560 / 5393 / 13622 | Baseten | 30 |
| deepseek-v4-flash-0731 (high) | MIT | 98.6% | 0.4% | 0.9% | 0.8% | 773 / 1970 / 8702 | Baseten | 30 |
| deepseek-v4-pro-0813 (low) | MIT | 98.4% | 0.1% | 1.1% | 1.2% | 755 / 1474 / 4506 | Baseten | 30 |
| glm-5.3 (low reasoning) | GLM-5.3 License (custom) | 97.7% | 1.0% | 1.0% | 0.7% | 2376 / 4757 / 8007 | Z.AI | 30 |
| deepseek-v4-flash-0731 (low) | MIT | 97.3% | 1.7% | 2.1% | 0.8% | 689 / 1648 / 17531 | Baseten | 30 |
| muse-spark-open (low, NVFP4) | Muse Model License (custom) | 96.7% | 1.9% | 2.3% | 1.1% | 626 / 1299 / 3273 | Baseten | 30 |
| gemma-4-31b-it (thinking off) | Apache 2.0 | 96.4% | 3.3% | 3.6% | 0.0% | 497 / 629 / 33254 | Baseten | 30 |
| qwen3.8-27b (thinking off, FP8) | Apache 2.0 | 96.0% | 1.6% | 3.7% | 0.6% | 649 / 801 / 2161 | Baseten | 30 |
| glm-5.2 (none) | MIT | 95.8% | 0.1% | 2.3% | 2.1% | 938 / 2215 / 7567 | Baseten | 30 |
| qwen3.8-27b (thinking off, NVFP4) | Apache 2.0 | 95.1% | 1.9% | 4.7% | 0.4% | 101 / 318 / 592 | Local RTX 5090 | 30 |
| inkling (none) | Apache 2.0 | 94.4% | 2.6% | 4.4% | 1.6% | 443 / 658 / 1158 | Baseten | 30 |
| qwen3.6-27b (thinking off) | Apache 2.0 | 92.1% | 1.8% | 6.0% | 1.0% | 665 / 765 / 1920 | Baseten | 30 |
| nemotron-3-ultra (thinking on) | OpenMDW | 91.8% | 0.1% | 4.2% | 5.0% | 926 / 2116 / 8679 | Baseten | 30 |
| nemotron-3-super-120b (512, NVFP4) | not verified | 90.9% | 1.2% | 7.4% | 3.9% | 669 / 1383 / 2881 | AWS B200 | 30 |
| kimi-k2.6 (thinking off) | Modified MIT | 88.7% | 6.2% | 10.4% | 3.6% | 481 / 850 / 4458 | Baseten | 30 |
| muse-glimmer-30b (thinking low, GGUF) | not verified | 85.1% | 12.7% | 14.9% | 0.6% | 225 / 1743 / 4792 | Local RTX 5090 | 30 |
| nemotron-3.5-lightning (thinking on, NVFP4) | OpenMDW-1.1 | 83.9% | 2.0% | 7.8% | 10.3% | 1470 / 5927 / 29869 | Local RTX 5090 | 30 |
| gemma-4-26b-a4b-it (thinking off) | Apache 2.0 | 83.4% | 13.4% | 16.6% | 0.1% | 578 / 680 / 31574 | Baseten | 30 |
| qwen3.6-35b-a3b (thinking off, FP8) | Apache 2.0 | 82.6% | 5.6% | 15.7% | 3.7% | 762 / 1134 / 14389 | Baseten | 30 |
| nemotron-3-nano-30b (512, NVFP4) | NVIDIA Nemotron Open Model License | 71.9% | 7.6% | 13.3% | 18.6% | 934 / 1436 / 1538 | AWS B200 | 7 |
| nemotron-3.5-lightning (thinking off, NVFP4) | OpenMDW-1.1 | 69.6% | 12.7% | 22.3% | 10.6% | 63 / 70 / 80 | Local RTX 5090 | 16 |

Baselines from the same table. Eleven of 29 proprietary rows are shown; the [README](https://github.com/kwindla/aiewf-eval/blob/main/README.md) has the rest.

| Baseline (setting) | Pass | Tool err | Instr err | KB err | TTFAT p50 / p95 / max (ms) | Where | N |
|---|---|---|---|---|---|---|---|
| muse-spark-1.3 (low) | 100.0% | 0.0% | 0.0% | 0.0% | 2965 / 9143 / 34777 | OpenRouter / Meta | 30 |
| gemini-3.7-flash (low) | 99.9% | 0.1% | 0.0% | 0.0% | 821 / 1656 / 15353 | AI Studio | 30 |
| claude-sonnet-5-5 (low) | 99.9% | 0.0% | 0.0% | 0.1% | 838 / 2140 / 4546 | Anthropic | 30 |
| gpt-5.5 (none) | 98.2% | 1.8% | 1.8% | 0.0% | 780 / 1173 / 2870 | OpenAI | 29 |
| claude-haiku-5-5 (low) | 97.2% | 2.2% | 1.3% | 0.2% | 651 / 1563 / 3717 | Anthropic | 30 |
| gpt-4.1 | 95.9% | 3.5% | 4.1% | 0.0% | 743 / 1086 / 4655 | OpenAI | 26 |
| claude-haiku-5-5 (thinking off, low) | 94.7% | 3.7% | 5.2% | 0.2% | 556 / 819 / 2688 | Anthropic | 29 |
| gemini-3.5-flash-lite (minimal) | 94.3% | 4.1% | 4.3% | 1.1% | 617 / 1145 / 1938 | AI Studio | 30 |
| gpt-5.6-luna (none) | 84.4% | 11.0% | 15.6% | 0.4% | 708 / 1198 / 4546 | OpenAI | 27 |
| gpt-4o-mini | 83.0% | 10.3% | 13.9% | 4.8% | 603 / 3367 / 16315 | OpenAI | 11 |
| gemini-2.5-flash (thinking off) | 81.4% | 9.2% | 18.3% | 2.8% | 545 / 824 / 2352 | AI Studio | 30 |

- **Dense models call tools more reliably than sparse ones of the same size.** Gemma 4 31B errs on 3.3% of turns and Gemma 4 26B-A4B on 13.4%.
- **Location sets latency.** Qwen3.8 27B answers in 101 ms on localhost and 649 ms from a hosted H100. The local run used SGLang, a 32,768-token context, prefix caching, no speculative decoding and `--max-running-requests 1` ([run notes](https://github.com/kwindla/aiewf-eval/blob/main/ops/local-qwen38-27b-nvfp4-sglang/README.md)).
- **Hosted tails are long.** Gemma 4 31B peaked at 33 s, and 27 turns took over 10 s in a 150-conversation campaign on the same host ([campaign report](https://github.com/kwindla/aiewf-eval/blob/main/ops/baseten-gemma4-31b-sglang/aiewf-medium-mtp-n150-20260807/REPORT.md)). Set a timeout and a fallback.
- **Nemotron 3.5 Lightning is not usable at its headline speed.** With thinking off it answers in 63 ms, but only 16 of 30 conversations completed.

**August and October snapshots of the same benchmark**

Many articles still quote August. [pipecat.ai](https://www.pipecat.ai/benchmarks/voice-readiness) shows the August scores: an earlier judge, with all 900 planned turns as the denominator. The [GitHub README](https://github.com/kwindla/aiewf-eval/blob/main/README.md) shows October: re-judged with `claude-opus-5-5`, with incomplete conversations excluded. Two things changed at once, so the "Change" column is not a judge effect alone and is not a change in the models. Median latency barely changed.

| Model (setting) | Aug pass | Oct pass | Change | Aug tool err | Oct tool err |
|---|---|---|---|---|---|
| kimi-k2.6 (thinking on) | 98.3% | 98.8% | +0.5 | 1.4% | 0.9% |
| deepseek-v4-flash-0731 (high) | 93.9% | 98.6% | +4.7 | 5.9% | 0.4% |
| deepseek-v4-pro-0813 (low) | 97.3% | 98.4% | +1.1 | 2.7% | 0.1% |
| deepseek-v4-flash-0731 (low) | 96.7% | 97.3% | +0.6 | 2.8% | 1.7% |
| gemma-4-31b-it (thinking off) | 96.6% | 96.4% | -0.2 | 3.3% | 3.3% |
| qwen3.8-27b (thinking off, FP8) | 98.2% | 96.0% | -2.2 | 1.8% | 1.6% |
| glm-5.2 (none) | 99.7% | 95.8% | -3.9 | 0.2% | 0.1% |
| qwen3.8-27b (thinking off, NVFP4) | 97.8% | 95.1% | -2.7 | 1.9% | 1.9% |
| inkling (none) | 94.8% | 94.4% | -0.4 | 5.1% | 2.6% |
| qwen3.6-27b (thinking off) | 97.3% | 92.1% | -5.2 | 2.7% | 1.8% |
| kimi-k2.6 (thinking off) | 93.9% | 88.7% | -5.2 | 6.0% | 6.2% |
| muse-glimmer-30b (thinking low, GGUF) | 86.1% | 85.1% | -1.0 | 13.0% | 12.7% |
| nemotron-3.5-lightning (thinking on, NVFP4) | 93.6% | 83.9% | -9.7 | 2.8% | 2.0% |
| gemma-4-26b-a4b-it (thinking off) | 80.7% | 83.4% | +2.7 | 13.9% | 13.4% |
| qwen3.6-35b-a3b (thinking off, FP8) | 91.6% | 82.6% | -9.0 | 6.8% | 5.6% |
| nemotron-3.5-lightning (thinking off, NVFP4) | 50.9% | 69.6% | +18.7 | 49.0% | 12.7% |

These rows have no October score. Treat them as history.

| Row in the August table only | Aug pass | Aug tool err | TTFAT p50 / p95 (ms) | What happened in October |
|---|---|---|---|---|
| nemotron-3-ultra (128) | 100.0% | 0.0% | 541 / 712 | Replaced by a "thinking on" row at 91.8% |
| claude-sonnet-4-6 | 100.0% | 0.0% | 850 / 4,126 | Archived, not re-scored |
| claude-fable-5 (low) | 100.0% | 0.0% | 3,535 / 5,148 | Archived, not re-scored |
| nemotron-3-ultra (96) | 98.3% | 1.3% | 529 / 655 | Replaced |
| claude-haiku-4-5 | 98.0% | 0.7% | 637 / 1,615 | Archived, not re-scored |
| nemotron-3-super-120b (512) | 97.0% | 1.0% | 687 / 1,210 | New AWS B200 NVFP4 row at 90.9% |
| claude-sonnet-5 | 93.0% | 7.0% | 1,204 / 2,465 | Archived, not re-scored |
| nemotron-3-nano-30b (512) | 90.6% | 5.0% | 940 / 1,912 | New AWS B200 NVFP4 row at 71.9% (N=7) |
| gpt-oss-120b (groq) | 86.3% | 9.3% | 98 / 217 | Removed at the maintainer's request, not re-scored |

A January version with 300 turns per model scored Claude Haiku 4.5 at 76.9% and Nemotron 3 Nano at 91.4% ([Daily](https://www.daily.co/blog/building-voice-agents-with-nvidia-open-models/)). Later snapshots give 98.0% and 71.9%. Do not mix versions.

**LiveKit (vendor-run)**

LiveKit sells hosted Gemma 4 31B, and that model leads both its boards. Capability results use the lowest reasoning setting each model supports ([capability page](https://livekit.com/benchmarks/capabilities)):

| Model | Status | Pass (of 100 calls) | TTFT p50 / p95 (ms) | First sentence p50 / p95 (ms) |
|---|---|---|---|---|
| gemma-4-31b-it | **open**, Apache 2.0 | 85% | 279 / 1,145 | 409 / 1,392 |
| gemini-4-hydrogen | baseline | 84% | 1,520 / 3,120 | 1,629 / 3,272 |
| gemini-3.8-flash | baseline | 82% | 1,523 / 4,893 | 1,763 / 5,207 |
| gpt-6.2-sol | baseline | 81% | 712 / 985 | 1,044 / 1,496 |
| gemini-4-neon | baseline | 81% | 2,895 / 5,960 | 3,064 / 6,067 |
| gpt-6.1-terra | baseline | 75% | 742 / 1,184 | 1,025 / 1,540 |
| gpt-6-luna | baseline | 54% | 655 / 1,056 | 883 / 1,301 |

Latency over a rolling 7 days, 4,960 samples per target, with about 3,500 tokens of system prompt and 5 tools ([latency data](https://livekit.com/benchmarks/latency/download)). Rows not marked open are baselines.

| Host | Model | TTFT p50 / p95 / p99 (ms) | First sentence p50 / p95 / p99 (ms) | Tokens/s p50 |
|---|---|---|---|---|
| LiveKit Inference | gemma-4-31b-it, **open** | 204 / 597 / 987 | 272 / 882 / 1,579 | 280 |
| Inworld direct | gemma-4-31b-it, **open** | 225 / 470 / 683 | 318 / 800 / 1,080 | 218 |
| LiveKit Inference | gpt-4.1 | 378 / 602 / 775 | 511 / 846 / 1,071 | 164 |
| LiveKit Inference | gpt-5.6-luna | 392 / 619 / 993 | 504 / 843 / 1,075 | 126 |
| OpenAI direct | gpt-4.1 | 411 / 954 / 1,392 | 541 / 1,222 / 1,570 | 90 |
| OpenAI direct (priority) | gpt-4.1 | 472 / 688 / 931 | 612 / 920 / 1,250 | 83 |
| OpenAI direct | gpt-5.6-luna | 552 / 782 / 1,065 | 718 / 1,063 / 1,343 | 129 |
| Vertex AI direct | gemini-3.6-flash | 640 / 939 / 2,646 | 668 / 1,003 / 2,743 | 244 |
| LiveKit Inference | gemini-3.6-flash | 744 / 1,225 / 1,984 | 846 / 1,409 / 2,065 | 208 |

**Speko (vendor-run)**

Dead air is the share of turns where the caller hears silence. A fast first token does not prevent it: the 126 ms Gemma row has dead air on 63.7% of turns, so read past the TTFT and "task done" columns ([Speko](https://speko.com/benchmarks/llm)).

| Host and model | Licence, or baseline | Task done | Refusal quality | Fabrication | Dead-air turns | Stalled calls | TTFT p50 (p90) | Measured |
|---|---|---|---|---|---|---|---|---|
| Cerebras Qwen3.8-27B | Apache 2.0 | 86.14% | 80.0% | 0% | 43.4% | 7.8% | 246 ms (592) | 2026-10-04 |
| Baseten DeepSeek-V4-Flash-0731 | MIT | 85.61% | 65.6% | 3% | 0.0% | 16.7% | 196 ms (428) | 2026-11-23 |
| Hopper gemma-4-31b | Apache 2.0 | 85.26% | 96.7% | 0% | 63.7% | 10.0% | 126 ms (146) | 2026-10-08 |
| Baseten Nemotron-3-Ultra | OpenMDW | 86.84% | 75.6% | 10% | 64.1% | 16.7% | 245 ms (299) | 2026-10-04 |
| Avartha Qwen 3.8 27B | Apache 2.0 | 84.74% | 87.8% | 0% | 31.6% | 14.4% | 210 ms (223) | 2026-12-03 |
| Together DeepSeek-V4.1-Flash | licence not recorded for this checkpoint | 84.21% | 68.9% | 0% | 34.3% | 14.4% | 204 ms (900) | 2026-10-04 |
| Cerebras gpt-oss-120b | Apache 2.0 | 82.02% | 83.3% | 0% | 70.5% | 12.2% | 139 ms (261) | 2026-10-04 |
| Baseten GLM-4.7 | MIT | 80.88% | 80.0% | 0% | 6.0% | 27.8% | 148 ms (161) | 2026-10-04 |
| Baseten gpt-oss-120b | Apache 2.0 | 80.53% | 80.0% | 0% | 70.2% | 12.2% | 504 ms (1,215) | 2026-10-04 |
| Baseten DeepSeek-V4.1-Flash-1017 | licence not recorded for this checkpoint | 77.72% | 87.8% | 0% | 11.8% | 31.1% | 120 ms (343) | 2026-12-10 |
| DeepInfra Inkling 2 Mini | Apache 2.0 | 76.84% | 71.1% | 0% | 66.3% | 23.3% | 556 ms (784) | 2026-11-26 |
| Gemini gemini-3.5-flash-lite | baseline | 94.74% | 70.0% | 10% | 63.1% | 5.6% | 500 ms (621) | 2026-10-04 |
| OpenAI gpt-5.4-mini | baseline | 92.98% | 90.0% | 0% | 61.2% | 13.3% | 532 ms (800) | 2026-11-23 |
| OpenAI gpt-4.1-mini | baseline | 92.63% | 83.3% | 3% | 61.4% | 2.2% | 480 ms (755) | 2026-10-04 |
| xAI Grok-4.3 | baseline | 90.88% | 96.7% | 0% | 56.9% | 5.6% | 2.34 s (4.72 s) | 2026-10-04 |
| OpenAI gpt-4.1 | baseline | 89.12% | 78.9% | 10% | 61.5% | 8.9% | 441 ms (600) | 2026-10-04 |
| Anthropic Claude Haiku 5.5 | baseline | 84.56% | 87.8% | 0% | 0.0% | 32.2% | 368 ms (405) | 2026-11-23 |
| Anthropic Claude Haiku 4.5 | baseline | 81.67% | 84.4% | 3% | 2.0% | 24.4% | 391 ms (574) | 2026-10-04 |
| Anthropic Claude Sonnet 5.5 | baseline | 76.84% | 94.4% | 0% | 7.0% | 24.4% | 923 ms (1,732) | 2026-11-23 |

**Whole-system boards**

τ-Voice v2 scores complete voice agents in six languages, in % of tasks passed ([τ-Voice leaderboard](https://taubench.com/voice-leaderboard.json)):

| System | Type | Overall | English | Hindi | Submitted |
|---|---|---|---|---|---|
| gpt-live-1.2 (OpenAI) | speech-to-speech, baseline | 88.3 | 91.3 | 86.7 | 2026-12-13 |
| gemini-live-1 (Google) | speech-to-speech, baseline | 88.0 | 86.7 | 85.3 | 2026-12-16 |
| Ava Zero (Avartha) | Pipecat-based cascade; GLM 5.3 front end, DeepSeek V4.1 Flash 1017 back-end worker at max reasoning | 87.3 | 85.3 | 88.7 | 2026-11-19 |
| phonic-1.1 (Phonic) | speech-to-speech, baseline | 87.3 | 87.3 | 90.7 | 2026-11-23 |
| phonic-1 | speech-to-speech, baseline | 83.2 | 85.3 | 78.7 | 2026-10-29 |
| gpt-live-1 | speech-to-speech, baseline | 79.9 | 84.7 | 79.9 | 2026-10-20 |
| grok-voice-think-fast-2.0 | speech-to-speech, baseline | 71.4 | 76.0 | 73.3 | 2026-10-20 |
| gemini-3.8-live-extended-thinking | speech-to-speech, baseline | 68.5 | 81.3 | 77.3 | 2026-10-07 |

A Pipecat cascade built on open-weight LLMs is within a point of the best speech-to-speech systems. A plain LiveKit cascade with GPT-4.1 averages 31.2 on the English-only version 1, where Ava Zero averages 91.0 ([submissions](https://sierra-tau-bench-public.s3.us-west-2.amazonaws.com/submissions/manifest.json)). **Orchestration matters more than the cascade label.** Ava Zero is a commercial system, its back-end model reasons at maximum effort, and GLM 5.3 carries a custom licence, so it is evidence, not a recipe.

VoiceAgentBench feeds spoken queries to 2025 models. Scores are averages in % ([paper](https://arxiv.org/html/2510.07978)):

| System | English: selection / structure / parameters | Indic: selection / structure / parameters |
|---|---|---|
| Whisper v3 + Llama 3 70B (cascade) | 94.69 / 81.38 / 60.64 | – / – / 39.2 |
| Whisper v3 + Gemma 3 27B (cascade) | 94.23 / 81.64 / 59.28 | 72.65 / 62.87 / 35.28 |
| Whisper v3 + Qwen3 8B (cascade) | 86.38 / 74.12 / 56.26 | – / – / – |
| KimiAudio 7B (speech LLM) | 87.45 / 71.47 / 57.57 | – / – / – |
| AudioFlamingo3 7B (speech LLM) | 62.54 / 25.08 / 19.71 | 43.55 / 11.40 / 2.85 |
| Qwen2.5-Omni 7B (speech LLM) | 83.05 / 1.87 / 1.70 | 53.58 / 0.91 / 0.29 |

Parameter filling falls by over 20 points from English to Indic speech for both cascades with a value. Among platform boards, Cekura gives Telnyx with GLM-5.2 a 68.3% pass³ at 1.82 s and ElevenLabs with DeepSeek V4.1 Flash 81.7% at 1.11 s; its best rows are Cisco with GPT-5.4 at 91.5% and Retell's Tell-1 at 90.2%, both baselines ([Cekura](https://benchmarks.cekura.ai/voice-agent-workflows)). No open-weight rows were seen on Coval or Hamming.

### Tool calling: Qwen leads with thinking off, and the famous leaderboard is too old to help

Artificial Analysis ran every model below in one harness. τ²-Bench Telecom is a long tool-using service task that it now marks as legacy, τ³ Banking adds knowledge look-ups, and IFBench tests instruction following ([method](https://artificialanalysis.ai/methodology/intelligence-benchmarking)). The Progress Index is its overall capability scale ([method](https://artificialanalysis.ai/methodology/progress-index)). Seventeen variants of models above 130B parameters are left out; the five larger models kept also appear on a voice board. The full list is on the [model leaderboard](https://artificialanalysis.ai/leaderboards/models) and in tables 2.4 and 6.2 of the notes file, `benchmarks_llm_serving.md`.

**Thinking off (the setting for a voice agent)**

| Model | Licence | Params (B) | τ²-Bench Telecom % | τ³ Banking % | IFBench % | Progress Index v1 |
|---|---|---|---|---|---|---|
| [Kimi K2.6](https://artificialanalysis.ai/models/kimi-k2-6) | Modified MIT | 1000 | 93.9 | – | 44.3 | 263.1 |
| [Qwen3.6 27B](https://artificialanalysis.ai/models/qwen3-6-27b) | Apache 2.0 | 27.8 | 93.6 | 9.3 | 45.7 | 256.8 |
| [Qwen3.8 27B](https://artificialanalysis.ai/models/qwen3-8-27b) | Apache 2.0 | 27 | – | 20.0 | – | 256.0 |
| [Qwen3.5 27B](https://artificialanalysis.ai/models/qwen3-5-27b) | Apache 2.0 | 27.8 | 87.1 | – | 46.9 | 250.0 |
| [GLM-5.2](https://artificialanalysis.ai/models/glm-5-2) | MIT | 753 | – | 16.7 | – | 247.5 |
| [Qwen3.6 35B A3B](https://artificialanalysis.ai/models/qwen3-6-35b-a3b) | Apache 2.0 | 36 | 85.1 | 5.4 | 36.2 | 245.7 |
| [Qwen3.5 35B A3B](https://artificialanalysis.ai/models/qwen3-5-35b-a3b) | Apache 2.0 | 36 | 86.3 | 4.9 | 44.5 | 237.9 |
| [Gemma 4 31B](https://artificialanalysis.ai/models/gemma-4-31b) | Apache 2.0 | 30.7 | 65.5 | 8.9 | 53.5 | 232.9 |
| [Qwen3.5 9B](https://artificialanalysis.ai/models/qwen3-5-9b) | Apache 2.0 | 9.7 | 85.1 | – | 37.8 | 225.0 |
| [GLM-4.7](https://artificialanalysis.ai/models/glm-4-7) | MIT | 357 | 94.2 | – | 54.6 | 220.0 |
| [Gemma 4 26B A4B](https://artificialanalysis.ai/models/gemma-4-26b-a4b) | Apache 2.0 | 25.2 | 40.4 | – | 45.4 | 219.5 |
| [Qwen3.5 4B](https://artificialanalysis.ai/models/qwen3-5-4b) | Apache 2.0 | 4.7 | 87.7 | 4.3 | 33.3 | 212.6 |
| [Gemma 4 12B](https://artificialanalysis.ai/models/gemma-4-12b) | Apache 2.0 | 12 | 31.9 | – | 45.2 | 200.3 |
| [Mistral Small 4](https://artificialanalysis.ai/models/mistral-small-4) | Apache 2.0 | 119 | 18.4 | – | 32.8 | 182.9 |
| [Ministral 3 14B](https://artificialanalysis.ai/models/ministral-3-14b) | Apache 2.0 | 14 | 27.2 | 6.6 | 32.0 | 178.1 |
| [Gemma 4 E4B](https://artificialanalysis.ai/models/gemma-4-e4b) | Apache 2.0 | 8 | 26.0 | – | 40.5 | 178.0 |
| [Qwen3.5 2B](https://artificialanalysis.ai/models/qwen3-5-2b) | Apache 2.0 | 2.3 | 81.6 | – | 29.1 | 171.7 |
| [Llama 4 Scout](https://artificialanalysis.ai/models/llama-4-scout) | Llama 4 Community | 109 | 15.5 | 3.3 | 39.5 | 169.2 |
| [Ministral 3 8B](https://artificialanalysis.ai/models/ministral-3-8b) | Apache 2.0 | 8 | 26.6 | 3.7 | 29.1 | 168.9 |
| [Llama 3.3 Instruct 70B](https://artificialanalysis.ai/models/llama-3-3-instruct-70b) | Llama 3.3 Community | 70 | 26.6 | – | 47.1 | 164.6 |
| [Gemma 3 27B Instruct](https://artificialanalysis.ai/models/gemma-3-27b) | Gemma license | 27.4 | 10.5 | 0.8 | 31.8 | 161.3 |
| [Nemotron 3 Nano 30B A3B](https://artificialanalysis.ai/models/nvidia-nemotron-3-nano-30b-a3b) | NVIDIA Nemotron Open Model License | 31.6 | 25.4 | – | 37.5 | 160.6 |
| [Gemma 4 E2B](https://artificialanalysis.ai/models/gemma-4-e2b) | Apache 2.0 | 5.1 | 22.2 | – | 33.6 | 159.8 |
| [Phi-4](https://artificialanalysis.ai/models/phi-4) | MIT | 14 | 0.0 | – | 23.5 | 159.8 |
| [Granite 4.0 H Small](https://artificialanalysis.ai/models/granite-4-0-h-small) | Apache 2.0 | 32 | 17.3 | – | 31.5 | 153.5 |
| [Ministral 3 3B](https://artificialanalysis.ai/models/ministral-3-3b) | Apache 2.0 | 3 | 24.9 | 4.7 | 26.8 | 152.0 |
| [Qwen3.5 0.8B](https://artificialanalysis.ai/models/qwen3-5-0-8b) | Apache 2.0 | 0.9 | 65.2 | – | 21.6 | 141.6 |
| [Phi-4 Mini Instruct](https://artificialanalysis.ai/models/phi-4-mini) | MIT | 3.8 | 8.2 | – | 21.1 | 135.2 |
| [LFM2.5-1.2B-Instruct](https://artificialanalysis.ai/models/lfm2-5-1-2b-instruct) | LFM 1.0 | 1.2 | 10.8 | – | 43.8 | 132.9 |

**Thinking on, or setting not labelled**

| Model | Licence | Params (B) | τ²-Bench Telecom % | τ³ Banking % | IFBench % | Progress Index v1 |
|---|---|---|---|---|---|---|
| [Mistral 5 Nano (Max)](https://artificialanalysis.ai/models/mistral-5-0-nano) | Mistral 5 Ecosystem Open Weight License | 95 | – | – | – | 323.7 |
| [Muse Glimmer 1.5 (Xhigh)](https://artificialanalysis.ai/models/muse-glimmer-1-5) | Apache 2.0 | 30 | – | – | – | 323.4 |
| [DeepSeek V4 Flash 0731 (Max)](https://artificialanalysis.ai/models/deepseek-v4-flash) | MIT | 284 | – | 39.4 | – | 307.7 |
| [Qwen4 35B A3B (Xhigh)](https://artificialanalysis.ai/models/qwen4-35b-a3b) | Apache 2.0 | 35 | – | – | – | 304.7 |
| [GLM-5.2 (Max)](https://artificialanalysis.ai/models/glm-5-2) | MIT | 753 | 99.1 | 34.6 | 73.3 | 300.6 |
| [Inkling 2 Mini (setting not labelled)](https://artificialanalysis.ai/models/inkling-2-mini) | Apache 2.0 | 26 | – | – | – | 299.5 |
| [Qwen3.8 27B (Xhigh)](https://artificialanalysis.ai/models/qwen3-8-27b) | Apache 2.0 | 27 | – | 48.0 | – | 298.3 |
| [Qwen3.8 27B (Medium)](https://artificialanalysis.ai/models/qwen3-8-27b) | Apache 2.0 | 27 | – | 47.4 | – | 286.2 |
| [Kimi K2.6 (Reasoning)](https://artificialanalysis.ai/models/kimi-k2-6) | Modified MIT | 1000 | 95.9 | 23.3 | 76.0 | 283.8 |
| [Qwen3.8 27B (Low)](https://artificialanalysis.ai/models/qwen3-8-27b) | Apache 2.0 | 27 | – | 32.2 | – | 279.8 |
| [Qwen3.6 27B (Reasoning)](https://artificialanalysis.ai/models/qwen3-6-27b) | Apache 2.0 | 27.8 | 94.2 | 16.7 | 67.6 | 270.8 |
| [Nemotron 3 Ultra 550B A55B (Reasoning)](https://artificialanalysis.ai/leaderboards/models) | OpenMDW | 550 | 83.3 | 14.2 | 81.4 | 270.7 |
| [GLM-4.7 (Reasoning)](https://artificialanalysis.ai/models/glm-4-7) | MIT | 357 | 95.9 | 12.2 | 67.9 | 267.0 |
| [Qwen3.5 27B (Reasoning)](https://artificialanalysis.ai/models/qwen3-5-27b) | Apache 2.0 | 27.8 | 93.9 | – | 75.6 | 266.8 |
| [Qwen3.6 35B A3B (Reasoning)](https://artificialanalysis.ai/models/qwen3-6-35b-a3b) | Apache 2.0 | 36 | 95.3 | 9.3 | 64.4 | 260.1 |
| [Gemma 4 31B (Reasoning)](https://artificialanalysis.ai/models/gemma-4-31b) | Apache 2.0 | 30.7 | 59.9 | 14.8 | 75.6 | 252.9 |
| [Qwen3.5 35B A3B (Reasoning)](https://artificialanalysis.ai/models/qwen3-5-35b-a3b) | Apache 2.0 | 36 | 89.2 | – | 72.5 | 245.2 |
| [Gemma 4 26B A4B (Reasoning)](https://artificialanalysis.ai/models/gemma-4-26b-a4b) | Apache 2.0 | 25.2 | 43.6 | 12.0 | 72.4 | 243.2 |
| [gpt-oss-120b (High)](https://artificialanalysis.ai/models/gpt-oss-120b) | Apache 2.0 | 117 | 65.8 | 12.8 | 69.0 | 240.0 |
| [Qwen3.5 9B (Reasoning)](https://artificialanalysis.ai/models/qwen3-5-9b) | Apache 2.0 | 9.7 | 86.8 | 7.0 | 66.7 | 239.5 |
| [Apriel-v1.6-15B-Thinker](https://artificialanalysis.ai/models/apriel-v1-6-15b-thinker) | MIT | 15 | 69.3 | – | 69.1 | 234.2 |
| [Gemma 4 12B (Reasoning)](https://artificialanalysis.ai/models/gemma-4-12b) | Apache 2.0 | 12 | 36.3 | – | 73.5 | 232.1 |
| [Qwen3.5 4B (Reasoning)](https://artificialanalysis.ai/models/qwen3-5-4b) | Apache 2.0 | 4.7 | 92.1 | 6.8 | 52.0 | 231.1 |
| [Nemotron 3.5 Lightning (setting not labelled)](https://artificialanalysis.ai/models/nemotron-3-5-lightning) | OpenMDW-1.1 | 31.6 | – | 8.9 | – | 230.8 |
| [LFM3-1.7B (setting not labelled)](https://artificialanalysis.ai/models/lfm3-1-7b) | LFM 1.0 | 1.7 | – | – | – | 229.8 |
| [Granite 4.2 30B (setting not labelled)](https://artificialanalysis.ai/models/granite-4-2-30b) | Apache 2.0 | 30 | – | 14.4 | – | 228.4 |
| [Mistral Small 4 (Reasoning)](https://artificialanalysis.ai/models/mistral-small-4) | Apache 2.0 | 119 | 41.2 | 4.9 | 48.2 | 220.5 |
| [gpt-oss-20b (High)](https://artificialanalysis.ai/models/gpt-oss-20b) | Apache 2.0 | 21 | 60.2 | 7.0 | 65.1 | 217.9 |
| [gpt-oss-120b (Low)](https://artificialanalysis.ai/models/gpt-oss-120b) | Apache 2.0 | 117 | 45.0 | 2.9 | 58.3 | 215.3 |
| [Granite 4.2 8B (setting not labelled)](https://artificialanalysis.ai/models/granite-4-2-8b) | Apache 2.0 | 8 | – | 7.6 | – | 215.1 |
| [Nemotron 3 Nano 30B A3B (Reasoning)](https://artificialanalysis.ai/models/nvidia-nemotron-3-nano-30b-a3b) | NVIDIA Nemotron Open Model License | 31.6 | 40.9 | 6.0 | 71.1 | 214.6 |
| [gpt-oss-20b (Low)](https://artificialanalysis.ai/models/gpt-oss-20b) | Apache 2.0 | 21 | 50.3 | – | 57.8 | 205.7 |
| [Magistral Small 1.2](https://artificialanalysis.ai/models/magistral-small-2509) | Apache 2.0 | 24 | 27.8 | 4.5 | 44.4 | 202.5 |
| [Sarvam 105B (High)](https://artificialanalysis.ai/models/sarvam-105b) | Apache 2.0 | 106 | 46.8 | – | 34.4 | 191.8 |
| [Gemma 4 E4B (Reasoning)](https://artificialanalysis.ai/models/gemma-4-e4b) | Apache 2.0 | 8 | 20.8 | – | 44.2 | 187.6 |
| [Qwen3.5 2B (Reasoning)](https://artificialanalysis.ai/models/qwen3-5-2b) | Apache 2.0 | 2.3 | 69.0 | – | 31.5 | 177.9 |
| [Nemotron 3 Nano 4B (setting not labelled)](https://artificialanalysis.ai/models/nvidia-nemotron-3-nano-4b) | NVIDIA Nemotron Open Model License | 4 | 28.1 | – | 58.2 | 177.4 |
| [Sarvam 30B (High)](https://artificialanalysis.ai/models/sarvam-30b) | Apache 2.0 | 32.2 | 34.5 | – | 26.5 | 172.2 |
| [LFM2.5-8B-A1B (setting not labelled)](https://artificialanalysis.ai/models/lfm2-5-8b-a1b) | LFM 1.0 | 8.3 | 16.1 | – | 55.6 | 168.9 |
| [Gemma 4 E2B (Reasoning)](https://artificialanalysis.ai/models/gemma-4-e2b) | Apache 2.0 | 5.1 | 20.8 | – | 38.0 | 165.9 |
| [Sarvam M (Reasoning)](https://artificialanalysis.ai/models/sarvam-m) | Apache 2.0 | 23.6 | 0.0 | – | 31.8 | 163.2 |
| Claude Haiku 5.5 (Max), baseline | proprietary | – | – | – | – | 326.5 |
| GPT-6 Luna (Max), baseline | proprietary | – | – | – | – | 316.4 |
| GPT-6.3 Astra (Max), baseline | proprietary | – | – | – | – | 368.9 |

- **Pick a model that is strong with thinking off.** Thinking adds 0.6 points to Qwen3.6 27B on τ²-Bench Telecom (93.6 to 94.2) but takes Mistral Small 4 from 18.4 to 41.2. A thinking budget is a poor repair for a weak tool caller in a voice turn.
- **Sparse models are not always weaker at tools.** Qwen3.6 35B-A3B scores 85.1% here, above Gemma 4 31B at 65.5%. On aiewf-eval the order reverses.
- **The newest small models lead only while thinking hard.** Muse Glimmer 1.5, Qwen4 35B-A3B and Inkling 2 Mini have no thinking-off row here, so they are not yet candidates.

**Thinking off and on, same weights**

OINF, run by Softcery (V), shows what is lost. The BFCL column is a 1,014-item subset, not the published overall score ([Qwen3.8 27B](https://oinf.org/llms/qwen3-8-27b), [Gemma 4 26B-A4B](https://oinf.org/llms/gemma-4-26b-a4b), [Gemma 4 E4B](https://oinf.org/llms/gemma-4-e4b)). Thinking off:

| Model | IFBench | BFCL subset | IFEval | MMLU-Pro | Reasoning tokens per reply |
|---|---|---|---|---|---|
| Qwen3.8 27B | 39.3 ± 5.5 | 75.6 ± 2.5 | 80.4 ± 3.3 | 81.5 ± 1.3 | 0 |
| Gemma 4 26B-A4B | 43.0 ± 5.6 | 75.6 ± 2.4 | 89.5 ± 2.6 | 82.2 ± 1.3 | 0 |
| Gemma 4 E4B | 30.0 ± 5.2 | 66.9 ± 2.1 | 85.4 ± 3.0 | 67.2 ± 1.6 | 0 |
| Qwen3.8 27B 4-bit | 37.7 ± 5.5 | 75.7 ± 2.5 | 82.8 ± 3.2 | 81.6 ± 1.3 | 0 |
| Gemma 4 26B-A4B 4-bit | 41.0 ± 5.6 | 74.4 ± 2.4 | 88.2 ± 2.7 | 81.2 ± 1.3 | 0 |
| Gemma 4 E4B 4-bit | 29.0 ± 5.1 | 63.7 ± 2.3 | 81.5 ± 3.3 | 65.2 ± 1.6 | 0 |

Thinking on:

| Model | IFBench | BFCL subset | IFEval | MMLU-Pro | Reasoning tokens per reply |
|---|---|---|---|---|---|
| Qwen3.8 27B | 77.0 ± 4.8 | 75.2 ± 2.5 | 91.5 ± 2.4 | 84.0 ± 1.3 | 2,222 |
| Gemma 4 26B-A4B | 77.0 ± 4.8 | 78.3 ± 2.4 | 95.0 ± 1.8 | 83.7 ± 1.3 | 819 |
| Gemma 4 E4B | 33.0 ± 5.3 | 73.7 ± 2.3 | 87.1 (interval not captured) | 68.4 ± 1.6 | 640 |

Tool choice barely moves. IFBench for Qwen3.8 27B falls from 77.0 to 39.3, and buying it back costs a median 2,222 reasoning tokens per reply.

**Vendor runs with thinking on**

Both runners sell a competing model. τ² figures are airline / retail / telecom.

| Runner | Model (licence) | τ² by domain | BFCL v4 |
|---|---|---|---|
| [Sarvam](https://www.sarvam.ai/blogs/sarvam-105b-1711) | Qwen3.8 27B, extra high (Apache 2.0) | 83.0 / 79.8 / 94.7 | 71.6 |
| Sarvam | Sarvam-105B-1711 (Apache 2.0) | 78.0 / 79.6 / 98.9 | 62.4 |
| Sarvam | Gemma 4 31B (Apache 2.0) | 82.5 / 75.7 / 85.1 | 68.8 |
| Sarvam | Nemotron 3 Super 120B (NVIDIA Open Model, per LMArena) | 78.0 / 74.6 / 79.8 | 55.4 |
| Sarvam | Mistral Small 4 (Apache 2.0) | 41.5 / 71.3 / 53.1 | 55.0 |
| Sarvam | Gemini 3.5 Flash-Lite, high, baseline | 82.5 / 75.0 / 91.7 | 67.8 |
| Sarvam | GPT-6 Luna, high, baseline | 76.0 / 75.7 / 80.9 | 60.0 |
| [Third Intelligence](https://huggingface.co/third-intelligence/edama-petit-0.1-31b-a3b) | Muse Glimmer 30B (Apache 2.0, per LMArena) | 70.0 / 86.8 / 98.2 | 34.5 of 60 |
| Third Intelligence | Qwen3.6 27B (Apache 2.0) | 68.0 / 85.1 / 98.2 | 42.9 of 60 |
| Third Intelligence | Qwen3.6 35B-A3B (Apache 2.0) | 70.0 / 84.2 / 98.2 | 41.5 of 60 |
| Third Intelligence | Qwen4 35B-A3B (Apache 2.0) | 62.0 / 80.7 / 92.1 | 40.4 of 60 |
| Third Intelligence | Nemotron 3.5 Lightning (OpenMDW-1.1) | 64.0 / 79.8 / 82.5 | 39.9 of 60 |
| Third Intelligence | Gemma 4 31B (Apache 2.0) | 58.0 / 83.3 / 56.1 | 43.2 of 60 |
| Third Intelligence | Nemotron 3 Nano 30B-A3B (NVIDIA Nemotron Open Model License) | 50.0 / 75.4 / 34.2 | 40.0 of 60 |
| Third Intelligence | Gemma 4 26B-A4B (Apache 2.0) | 40.0 / 78.1 / 47.4 | 38.4 of 60 |

Third Intelligence leaves out the agentic BFCL categories, so its maximum is 60. The two BFCL columns cannot be compared.

**Official BFCL V4**

The Berkeley board was last updated on 12 April 2026. It has no row for Gemma 4, Qwen3.5 or later, gpt-oss or Nemotron 3. Shown: 21 open-weight rows and 3 baselines of 109; 85 rows are left out ([board](https://gorilla.cs.berkeley.edu/leaderboard.html), [data](https://gorilla.cs.berkeley.edu/data_overall.csv), and table 2.1 of the notes file). "FC" is native function calling; "Prompt" is a text prompt. Licences are as the board prints them; cc-by-nc-4.0 forbids commercial use.

| Rank | Model (mode) | Licence | Overall % | Live % | Multi-turn % | Irrelevance % |
|---|---|---|---|---|---|---|
| 4 | GLM-4.6 (FC thinking) | MIT | 72.38 | 80.90 | 68.00 | 84.96 |
| 18 | xLAM-2-32b-fc-r (FC) | cc-by-nc-4.0 | 54.66 | 75.50 | 69.50 | 80.23 |
| 25 | Nanbeige4-3B-Thinking-2511 (FC) | apache-2.0 | 51.40 | 79.42 | 51.12 | 83.09 |
| 29 | Qwen3-32B (FC) | apache-2.0 | 48.71 | 82.01 | 47.87 | 76.37 |
| 34 | xLAM-2-8b-fc-r (FC) | cc-by-nc-4.0 | 46.68 | 67.95 | 70.00 | 63.28 |
| 36 | BitAgent-Bounty-8B | Apache-2.0 | 46.23 | 93.12 | 62.38 | 97.48 |
| 39 | Qwen3-8B (FC) | apache-2.0 | 42.57 | 80.53 | 41.75 | 79.07 |
| 40 | ToolACE-2-8B (FC) | Apache-2.0 | 42.44 | 77.42 | 38.38 | 90.79 |
| 41 | Qwen3-30B-A3B-Instruct-2507 (FC) | apache-2.0 | 41.39 | 77.94 | 30.00 | 79.90 |
| 43 | Qwen3-14B (FC) | apache-2.0 | 41.03 | 80.01 | 34.75 | 81.94 |
| 50 | Llama-4-Maverick-17B-128E-Instruct-FP8 (FC) | Meta Llama 4 Community | 37.29 | 73.65 | 20.25 | 55.97 |
| 54 | Qwen3-4B-Instruct-2507 (FC) | apache-2.0 | 35.68 | 76.39 | 22.12 | 84.93 |
| 62 | Llama-3.3-70B-Instruct (FC) | Meta Llama 3 Community | 31.90 | 76.61 | 21.50 | 53.53 |
| 64 | Hammer2.1-7b (FC) | cc-by-nc-4.0 | 31.67 | 69.50 | 23.87 | 90.12 |
| 66 | Gemma-3-12b-it (Prompt) | gemma-terms-of-use | 30.43 | 74.24 | 5.75 | 70.29 |
| 69 | Gemma-3-27b-it (Prompt) | gemma-terms-of-use | 29.47 | 74.54 | 10.75 | 73.67 |
| 70 | Phi-4 (Prompt) | MIT | 28.79 | 60.70 | 3.88 | 87.55 |
| 71 | Qwen3-1.7B (FC) | apache-2.0 | 28.41 | 74.61 | 11.00 | 76.54 |
| 72 | Llama-4-Scout-17B-16E-Instruct (FC) | Meta Llama 4 Community | 28.13 | 74.69 | 9.00 | 44.92 |
| 81 | Granite-3.1-8B-Instruct (FC) | Apache-2.0 | 27.10 | 60.33 | 7.50 | 79.98 |
| 98 | Llama-3.2-3B-Instruct (FC) | Meta Llama 3 Community | 21.95 | 58.33 | 4.00 | 52.06 |
| 1 | Claude-Opus-4-5-20251101 (FC), baseline | proprietary | 77.47 | 79.79 | 68.38 | 84.72 |
| 6 | Claude-Haiku-4-5-20251001 (FC), baseline | proprietary | 68.70 | 78.68 | 53.62 | 85.11 |
| 20 | GPT-4.1-2025-04-14 (FC), baseline | proprietary | 53.96 | 69.95 | 38.88 | 86.52 |

One finding is still useful: models without trained function calling fail multi-turn tool use almost completely. Gemma 3 27B scores 10.75% and Phi-4 3.88%, against 47.87% for Qwen3-32B.

**Official τ²-bench and MCP boards**

Neither helps to choose a model of this size.

| Board | Open-weight results | Baselines |
|---|---|---|
| [τ²-bench](https://sierra-tau-bench-public.s3.us-west-2.amazonaws.com/submissions/manifest.json), three-domain mean, pass^1 | Qwen3.5-397B-A17B 87.91 (Apache 2.0); GLM-5 81.01 (MIT). No dense open model at or below 32B | Claude Opus 4.5 85.31; GPT-5.2 84.76 with reasoning, 61.58 without |
| [τ³ banking](https://taubench.com/leaderboard?benchmark=core), pass^1 | GLM-5.2 37.11 (MIT); Kimi K3 37.11 (Kimi K3 license) | Qwen 3.8 Max 55.15; Claude Opus 5 48.71 |
| [MCP-Atlas](https://labs.scale.com/leaderboard/mcp_atlas) | Inkling 2 Small 85.40 (Apache 2.0); GLM 5.3 84.20 (custom licence) | Gemini 4 Argon 90.70 |
| [MCPMark](https://mcpmark.ai/leaderboard/verified), verified | kimi-k3-max 96.06; kimi-k2.6 72.83 (Modified MIT). In the [paper](https://arxiv.org/abs/2509.24002), gpt-oss-120b 4.72 (Apache 2.0) | gpt-5.5-xhigh 92.91 |
| [MCP-Bench](https://github.com/Accenture/mcp-bench), score 0–1 | gpt-oss-120b 0.692; gpt-oss-20b 0.654; Qwen3-30B-A3B 0.627 (all Apache 2.0); Gemma 3 27B 0.582 (Gemma terms) | gpt-5 0.749; gpt-4o-mini 0.557 |
| [MCP-Universe](https://mcp-universe.github.io/) | GLM-4.6 25.97 (MIT) | o4-mini 25.97; GPT-4.1 18.18 |
| [Toolathlon](https://toolathlon.xyz/docs/leaderboard) | GLM 5.3 Flash 78.4 (MIT); GLM 5.2 59.9 (MIT) | GPT-5.5 73.5 |

### Hosted speed: the host matters more than the model

Artificial Analysis averages five days of measurements from `us-central1`, under concurrent load ([method](https://artificialanalysis.ai/methodology/performance-benchmarking)). These pages use each model's default variant, which is the reasoning one where it exists, so TTFT may be a reasoning token. A voice prompt with tools and history sits closer to the 10,000-token column than to the 1,000-token one. All hosts for the two candidates:

| Model | Host | TTFT, 1k prompt (s) | TTFT, 10k prompt (s) | TTFT, multi-turn (s) | Tokens/s, 1k prompt | Price in / out ($ per 1M) |
|---|---|---|---|---|---|---|
| [Gemma 4 31B](https://artificialanalysis.ai/models/gemma-4-31b/providers) | CoreWeave | 0.32 | 1.47 | 1.79 | 106 | 0.10 / 0.34 |
| [Gemma 4 31B](https://artificialanalysis.ai/models/gemma-4-31b/providers) | Parasail | 0.49 | 1.20 | 0.92 | 61 | 0.15 / 0.40 |
| [Gemma 4 31B](https://artificialanalysis.ai/models/gemma-4-31b/providers) | DeepInfra | 0.52 | 1.54 | 1.04 | 78 | 0.20 / 0.40 |
| [Gemma 4 31B](https://artificialanalysis.ai/models/gemma-4-31b/providers) | Crusoe | 0.66 | 2.10 | 0.54 | 80 | 0.14 / 0.40 |
| [Gemma 4 31B](https://artificialanalysis.ai/models/gemma-4-31b/providers) | SiliconFlow (FP8) | 0.72 | 3.08 | 2.39 | 66 | 0.75 / 1.00 |
| [Gemma 4 31B](https://artificialanalysis.ai/models/gemma-4-31b/providers) | Modular (NVFP4) | 0.85 | 1.57 | 1.35 | 176 | 0.25 / 0.65 |
| [Gemma 4 31B](https://artificialanalysis.ai/models/gemma-4-31b/providers) | Google (AI Studio) | 0.87 | 1.36 | 0.85 | 36 | 0.00 / 0.00 |
| [Gemma 4 31B](https://artificialanalysis.ai/models/gemma-4-31b/providers) | SambaNova | 1.83 | 5.47 | 3.48 | 283 | 0.38 / 1.15 |
| [Gemma 4 31B](https://artificialanalysis.ai/models/gemma-4-31b/providers) | FriendliAI | 7.35 | 10.58 | 6.03 | 117 | 0.14 / 0.40 |
| [Qwen3.8 27B](https://artificialanalysis.ai/models/qwen3-8-27b/providers) | Nebius (FP4) | 0.17 | 0.42 | 0.32 | 379 | 0.45 / 3.00 |
| [Qwen3.8 27B](https://artificialanalysis.ai/models/qwen3-8-27b/providers) | Crusoe | 0.32 | 0.96 | 0.44 | 270 | 0.25 / 2.00 |
| [Qwen3.8 27B](https://artificialanalysis.ai/models/qwen3-8-27b/providers) | Wafer | 0.37 | 0.70 | 0.72 | 200 | 0.06 / 1.96 |
| [Qwen3.8 27B](https://artificialanalysis.ai/models/qwen3-8-27b/providers) | Multiverse Computing | 0.56 | 0.88 | 0.87 | 285 | 0.09 / 0.44 |
| [Qwen3.8 27B](https://artificialanalysis.ai/models/qwen3-8-27b/providers) | DeepInfra | 0.59 | 1.30 | 2.38 | 56 | 0.20 / 2.50 |
| [Qwen3.8 27B](https://artificialanalysis.ai/models/qwen3-8-27b/providers) | CoreWeave (FP8) | 0.65 | 1.83 | 0.89 | 115 | 0.40 / 3.00 |
| [Qwen3.8 27B](https://artificialanalysis.ai/models/qwen3-8-27b/providers) | Parasail (FP8) | 0.76 | 1.74 | 0.77 | 84 | 0.24 / 2.20 |
| [Qwen3.8 27B](https://artificialanalysis.ai/models/qwen3-8-27b/providers) | Modular (NVFP4) | 0.82 | 1.72 | 1.34 | 177 | 0.00 / 0.00 |
| [Qwen3.8 27B](https://artificialanalysis.ai/models/qwen3-8-27b/providers) | SiliconFlow | 0.99 | 12.27 | 4.47 | 17 | 0.42 / 2.55 |
| [Qwen3.8 27B](https://artificialanalysis.ai/models/qwen3-8-27b/providers) | Alibaba Cloud | 1.25 | 3.52 | 2.51 | 52 | 0.50 / 3.00 |

For other open models, the two fastest hosts and the slowest, on the 1,000-token prompt. Host counts include endpoints left out here; the linked page lists them all.

| Model | Licence | Hosts | Fastest host: TTFT 1k / 10k / multi-turn, speed | Second fastest | Slowest host, 1k TTFT |
|---|---|---|---|---|---|
| [Gemma 4 26B A4B](https://artificialanalysis.ai/models/gemma-4-26b-a4b/providers) | Apache 2.0 | 5 | Makora: 0.26 / 0.47 / 0.34 s, 452 tok/s | CoreWeave: 0.36 / 0.50 / 0.35 s, 181 tok/s | Google (AI Studio): 0.91 s |
| [Qwen3.6 27B](https://artificialanalysis.ai/models/qwen3-6-27b/providers) | Apache 2.0 | 3 | DeepInfra (FP8): 0.41 / 1.03 / 0.54 s, 71 tok/s | SiliconFlow (FP8): 0.97 / 2.51 / 2.28 s, 33 tok/s | Alibaba Cloud: 1.23 s |
| [Qwen3.6 35B A3B](https://artificialanalysis.ai/models/qwen3-6-35b-a3b/providers) | Apache 2.0 | 7 | DeepInfra (FP8): 0.34 / 0.65 / 0.51 s, 170 tok/s | Parasail: 0.45 / 0.79 / 0.57 s, 209 tok/s | SiliconFlow (FP8): 7.16 s |
| [Qwen4 35B A3B](https://artificialanalysis.ai/models/qwen4-35b-a3b/providers) | Apache 2.0 | 4 | CoreWeave: 0.46 / 0.57 / 0.52 s, 212 tok/s | DeepInfra: 0.53 / 0.59 / 0.62 s, 213 tok/s | Alibaba Cloud: 1.13 s |
| [gpt-oss-120b](https://artificialanalysis.ai/models/gpt-oss-120b/providers) | Apache 2.0 | 13 | Baseten: 0.16 / 0.18 / 0.12 s, 282 tok/s | Cerebras: 0.19 / 0.35 / 0.27 s, 2,146 tok/s | Microsoft Azure: 8.43 s |
| [gpt-oss-20b](https://artificialanalysis.ai/models/gpt-oss-20b/providers) | Apache 2.0 | 4 | Groq: 0.23 / 0.96 / 0.26 s, 879 tok/s | CoreWeave: 0.32 / 0.62 / 0.25 s, 287 tok/s | Amazon Bedrock: 35.47 s |
| [Llama 3.3 70B](https://artificialanalysis.ai/models/llama-3-3-instruct-70b/providers) | Llama 3.3 Community | 7 | CoreWeave: 0.26 / 0.73 / 0.48 s, 88 tok/s | Groq: 0.30 / 0.82 / 0.50 s, 333 tok/s | Microsoft Azure: 1.73 s |
| [Llama 4 Scout](https://artificialanalysis.ai/models/llama-4-scout/providers) | Llama 4 Community | 4 | DeepInfra: 0.46 / 0.60 / 0.54 s, 63 tok/s | Amazon Bedrock: 0.46 / 0.70 / 0.48 s, 191 tok/s | Microsoft Azure: 0.58 s |
| [Nemotron 3 Nano 30B A3B](https://artificialanalysis.ai/models/nvidia-nemotron-3-nano-30b-a3b/providers) | NVIDIA Nemotron Open Model License | 2 | Crusoe (FP8): 0.28 / 0.53 / 0.28 s, 328 tok/s | – | Nebius: 0.60 s |
| [Nemotron 3.5 Lightning](https://artificialanalysis.ai/models/nemotron-3-5-lightning/providers) | OpenMDW-1.1 | 5 | PrimaLabs (NVFP4): 0.25 / 0.41 / 0.33 s, 536 tok/s | Crusoe (BF16): 0.25 / 0.52 / 0.30 s, 313 tok/s | Nebius (BF16): 0.53 s |
| [GLM-5.2](https://artificialanalysis.ai/models/glm-5-2/providers) | MIT | 13 | Baseten (Fast): 0.20 / 0.45 / 0.28 s, 468 tok/s | Together AI: 0.25 / 0.66 / 0.39 s, 280 tok/s | not captured |
| [DeepSeek V4 Flash 0731](https://artificialanalysis.ai/models/deepseek-v4-flash/providers) | MIT | 8 | Baseten: 0.33 / 0.65 / 0.74 s, 269 tok/s | Wafer (Fast): 0.41 / 0.78 / 0.32 s, 182 tok/s | DigitalOcean: 2.24 s |
| [DeepSeek V4.1 Flash 1214](https://artificialanalysis.ai/models/deepseek-v4-1-flash/providers) | MIT | 28 | Baseten (Fast): 0.19 / 0.25 / 0.19 s, 609 tok/s | LithosAI (Ultra Chat): 0.23 / 0.32 / 0.34 s, 1,288 tok/s | not captured |
| [Kimi K2.6](https://artificialanalysis.ai/models/kimi-k2-6/providers) | Modified MIT | 7 | Parasail: 0.51 / 1.23 / 0.81 s, 58 tok/s | CoreWeave: 0.71 / 1.01 / 0.57 s, 170 tok/s | not captured |
| [Mistral Small 4](https://artificialanalysis.ai/models/mistral-small-4/providers) | Apache 2.0 | 1 | Mistral: 0.60 / 0.77 / 0.67 s, 151 tok/s | – | only host |
| [Ministral 3 8B](https://artificialanalysis.ai/models/ministral-3-8b/providers) | Apache 2.0 | 2 | Mistral: 0.50 / 0.85 / 0.81 s, 109 tok/s | – | Amazon Bedrock: 0.60 s |
| [Ministral 3 14B](https://artificialanalysis.ai/models/ministral-3-14b/providers) | Apache 2.0 | 3 | Mistral: 0.58 / 0.99 / 2.49 s, 70 tok/s | Amazon Bedrock: 0.61 / 0.81 / 0.61 s, 246 tok/s | DigitalOcean: 0.86 s |
| [Phi-4](https://artificialanalysis.ai/models/phi-4/providers) | MIT | 2 | DeepInfra: 0.29 / 0.86 / 0.29 s, 94 tok/s | – | Microsoft Azure: 1.20 s |
| [Granite 4.2 8B](https://artificialanalysis.ai/models/granite-4-2-8b/providers) | Apache 2.0 | 2 | DeepInfra: 0.34 / 0.71 / 0.51 s, 74 tok/s | – | CoreWeave: 2.11 s |
| [Qwen3.5 9B](https://artificialanalysis.ai/models/qwen3-5-9b/providers) | Apache 2.0 | 2 | SiliconFlow (FP8): 1.10 / 2.21 / 2.53 s, 42 tok/s | – | Together AI (FP8): 1.89 s |
| [LFM3-1.7B](https://artificialanalysis.ai/models/lfm3-1-7b/providers) | LFM 1.0 | 1 | Liquid AI: 0.90 / 0.96 / 0.96 s, 330 tok/s | – | only host |
| [Sarvam 105B](https://artificialanalysis.ai/models/sarvam-105b/providers) | Apache 2.0 | 1 | Sarvam: 0.87 / 1.58 / 1.21 s, 360 tok/s | – | only host |

The same Gemma 4 31B weights take 0.32 s on one host and 7.35 s on another. **Test the exact endpoint, and re-test it.** Voice boards report lower medians for voice-tuned hosts than Artificial Analysis does for any host of the same model:

| Model and host | Board | TTFT |
|---|---|---|
| Gemma 4 31B, Hopper | [Speko](https://speko.com/benchmarks/llm) | p50 126 ms, p90 146 ms |
| Gemma 4 31B, LiveKit Inference | [LiveKit](https://livekit.com/benchmarks/latency/download) | p50 204 ms, p95 597 ms |
| Gemma 4 31B, Inworld | [LiveKit](https://livekit.com/benchmarks/latency/download) | p50 225 ms, p95 470 ms |
| Qwen3.8 27B, Avartha | [Speko](https://speko.com/benchmarks/llm) | p50 210 ms, p90 223 ms |
| Qwen3.8 27B, Cerebras | [Speko](https://speko.com/benchmarks/llm) | p50 246 ms, p90 592 ms |

Prompt caching is a likely cause, but no board publishes cache hit rates. No board measures from India.

### Serving engines: vLLM or SGLang; llama.cpp and Ollama only for one user

Recommended settings and versions are in the deployment section. This section gives only the measurements.

**One H100, five engines**

Winder.AI sent about 900 prompt tokens and 256 output tokens per request, with no prefix-cache benefit, to Qwen3.8 27B at 8 bits. TTFT moved by up to 15% between repeats ([Winder.AI](https://winder.ai/vllm-vs-ollama-vs-sglang-llm-inference-comparison)).

| Engine | Tokens/s at 1 / 10 / 50 requests in flight | Median TTFT at 50 | $ per 1M output tokens at 50 | Problem reported |
|---|---|---|---|---|
| SGLang 0.5.20, tuned | 81 / 627 / 1,725 | 1.5 s | 0.56 | Defaults capped it at 20 running requests: 982 tokens/s and 10 s |
| vLLM 0.30.0 | 76 / 589 / 1,610 | 2.1 s | 0.60 | Needed `--max-num-seqs 256` to start |
| llama.cpp b11179 | 56 / 138 / 97 | 8.2 s | 10.03 | Re-reads whole prompts on this architecture |
| Ollama 0.34.4 | 33 / 33 / 33 | 381 s | 29.48 | Serves one request at a time |
| TensorRT-LLM 1.2.1 | – | – | – | Could not load the model |

The same test on Llama 3.1 8B (Llama 3.1 Community licence), where TensorRT-LLM does load:

| Engine | Tokens/s at 1 / 10 / 50 requests in flight | Median TTFT at 50 | $ per 1M output tokens at 50 |
|---|---|---|---|
| vLLM | 150 / 1,235 / 3,688 | 0.68 s | 0.26 |
| SGLang | 154 / 1,233 / 3,617 | 0.73 s | 0.27 |
| TensorRT-LLM | 141 / 1,127 / 3,219 | 0.54 s | 0.30 |
| llama.cpp | 185 / 539 / 703 | 0.98 s | 1.38 |
| Ollama | 79 / 239 / 277 | 1.7 s | 3.50 |

**Other engine comparisons**

| Source | Setup | Result |
|---|---|---|
| [TokenWatt](https://www.tokenwatt.io/reports/h100-qwen3-30b-a3b-vllm-vs-sglang.html), stake not established | H100, Qwen3-30B-A3B FP8, throughput inside a latency target | vLLM 3,764 tokens/s, TTFT p99 401 ms; SGLang 3,814 and 249 ms |
| [Spheron](https://github.com/spheronai/gpu-benchmarks), V | B200, Qwen3.8 27B NVFP4, 256 requests in flight | vLLM 7,490 tokens/s, median TTFT 1.0 s; SGLang 7,460 and 2.9 s. SGLang 7–13% ahead at 16–64 |
| [SOTAAZ](https://sotaaz.com/post/serve-ladder-llamacpp-en), V | A100 80 GB, Qwen3.8 27B 4-bit, 32 in flight | vLLM 1,085.8 tokens/s, TTFT p95 1.06 s; llama.cpp 151.8 and 174 s |
| [Michał Wojdylak](https://michalwojdylak.com/blog/llm-inference-benchmarks-vllm-sglang-tensorrt-llm), I | L40S, Qwen3-32B FP8, 32 in flight | vLLM 230.3 tokens/s, SGLang 282.1, TensorRT-LLM 295.1; average TTFT 6.3–9.2 s |
| [MCMLV1](https://mcmlv1.com/assets/reports/h100-serving-engines/report), independent engineer | H100, gpt-oss-120b, 16 users | Median TTFT: SGLang 0.49 s, TensorRT-LLM 1.14 s, vLLM 1.54 s. Best throughput with an FP8 KV cache: TensorRT-LLM 3,284 and vLLM 3,230 tokens/s, both at 64 users |
| [ZenML](https://www.zenml.io/benchmarks/sglang-vs-vllm), V | H100, Qwen3.8 27B, long coding-agent prompts | Median TTFT 8.66 s for vLLM and 76.29 s for SGLang, both on defaults; not a voice load |

Neither leader wins consistently. Choose on model support, then load-test with your real flags. Hugging Face TGI is out: its repository was archived on 21 March 2026 ([TGI releases](https://github.com/huggingface/text-generation-inference/releases)).

**TTFT by GPU**

Spheron ran vLLM at 32 requests in flight with one repeated 220-token prompt. Prefix caching therefore flatters every row ([Spheron](https://github.com/spheronai/gpu-benchmarks)).

| Model | GPU | Tokens/s | Median TTFT |
|---|---|---|---|
| Qwen3.8 27B FP8 | B200 | 2,660 | 170 ms |
| Qwen3.8 27B FP8 | H200 | 2,246 | 316 ms |
| Qwen3.8 27B FP8 | H100 SXM | 1,831 | 268 ms |
| Qwen3.8 27B FP8 | RTX PRO 6000 | 1,050 | 366 ms |
| Qwen3.8 27B FP8 | RTX 6000 Ada | 528 | 1,532 ms |
| Llama 3.1 8B BF16 | H100 SXM | 4,536 | 56 ms |
| Llama 3.1 8B BF16 | RTX 4090 | 1,422 | 87 ms |

**Quantisation is close to free at this size**

Spheron tested Qwen3.8 27B on one RTX PRO 6000 with thinking off and prefix caching disabled, and found no quality difference beyond two standard errors ([study](https://github.com/spheronai/research/blob/main/2026-11-23-qwen38-27b-quantization/REPORT.md)).

| Measure | BF16 | FP8 | NVFP4 | INT4-AWQ |
|---|---|---|---|---|
| Weights on disk | 55.6 GB | 30.9 GB | 23.4 GB | 21.0 GB |
| IFEval | 81.7 | 81.1 | 83.5 | 83.4 |
| MMLU-Pro subset | 71.3 | 72.0 | 71.4 | 71.4 |
| Tokens/s, one user | 26.5 | 45.8 | 59.5 | 69.4 |
| TTFT p50 / p95 at 16 users | 1.80 / 2.28 s | 1.12 / 1.44 s | 0.81 / 1.05 s | 2.17 / 2.53 s |
| Largest load at 20 tokens/s per user and TTFT p95 under 2 s | 4 users | 16 users | 16 users | 4 users |

The risk sits in small models and low-resource languages:

| Model | Test | Result |
|---|---|---|
| Qwen3.8 27B | [aiewf-eval](https://github.com/kwindla/aiewf-eval/blob/main/README.md) | 96.0% FP8 hosted, 95.1% NVFP4 local |
| Qwen3.6 27B GGUF | [100 BFCL cases](https://cybernative.ai/labs/qwen36-27b-bfcl-quantization) | 94 passed at 8, 5 and 4 bits; 92 at 3 bits |
| Gemma 4 26B-A4B | [gemma-q4-bench](https://github.com/moutasemalakkad/gemma-q4-bench) tool calls | 76.0% at 2 bits, 76.2% at BF16 |
| Gemma 4 12B | Same | No significant loss in three of four 4-bit recipes; 16.8 points lower at 3 bits; 65.7 lower at 2 bits |
| Gemma 3 12B | [MILU](https://sthanika.ai/research/milu-2026) | 56.41 to 53.94 at INT4; Odia loses about seven times as much as Bengali |

**Prefix caching and speculative decoding**

| Technique | Setup | Effect |
|---|---|---|
| Prefix caching | [Spheron](https://github.com/spheronai/gpu-benchmarks): RTX 4090, Llama 3.1 8B, vLLM, 32 in flight | Median TTFT 3.7–4.6 times faster on short repeated prompts |
| Built-in multi-token prediction | [ecohash](https://github.com/ecohash-ai/ecohash-benchmarks/blob/main/llm/speculative-decoding-qwen3.8-27b.md): RTX PRO 6000, Qwen3.8 27B FP8, vLLM | 43 to 78 tokens/s for one stream; gain falls from 2.26 times at 1 request to 1.22 at 96; KV-cache capacity down 23% |
| Same, varying draft tokens | [Gurubase](https://gurubase.io/blog/2026/qwen4-35b-a3b-vs-qwen3-8-27b-h200-vllm-sglang-benchmark): H200, Qwen4 35B-A3B | One user: 239 tokens/s with none, 378 with 2. At 128 users: 6,596 with none, 6,212 with 2, 2,745 with 4 |
| EAGLE-3 | [Paper](https://papers.nips.cc/paper_files/paper/2025/file/c7b5a35ea98b62512a869c19ea7b03cb-Paper-Conference.pdf): RTX 3090, Llama 3.1 8B, vLLM | 1.75 times at batch 2, 1.01 at batch 56 |

Speculative decoding pays off at the low concurrency a voice agent runs at. It mainly speeds up generation, not the first token: TTFT p95 moved only from 198 to 179 ms in the ecohash test.

InferenceX and MLPerf do not answer the sizing question. Neither has a dense model at or below 32B other than Llama 3.1 8B ([InferenceX models](https://inferencex.semianalysis.com/run), [MLPerf v6.1](https://mlcommons.org/2026/09/chairs-mlperf-inference-v6-1)). MLPerf's interactive limit for that model, 500 ms TTFT and 30 ms per token at p99, is a useful outside definition of "interactive" ([MLPerf rules](https://github.com/mlcommons/inference_policies/blob/master/inference_rules.adoc)).

### Voice-shaped load per GPU: a dense 27–31B model needs 32 GB or more

Softcery replayed real call prompts of 8,700–10,500 tokens, 80–98% of them cached, with replies of about 200 tokens, on vLLM 0.31.0 with thinking off. The last two columns give the most requests in flight whose p90 TTFT stayed inside the bound. One model had the whole card, with no speech models beside it ([Softcery](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090)). The quality index averages IFBench, MMLU-Pro and the BFCL subset.

| GPU | Build | Licence | Quality index | BFCL subset | IFBench | TTFT p90 at 1 request | Tokens/s at 1 request | Requests in flight inside 300 ms | Inside 500 ms |
|---|---|---|---|---|---|---|---|---|---|
| RTX 3090 | Qwen3.6 27B W4A16 | Apache 2.0 | 67 | 78 | 47 | 438 ms | 45 | 0 | 2 |
| RTX 3090 | Qwen3.8 27B W4A16 | Apache 2.0 | 64 | 75 | 44 | 888 ms | 47 | 0 | 0 |
| RTX 3090 | Gemma 4 26B-A4B W4A16 | Apache 2.0 | 60 | 64 | 42 | 178 ms | 132 | 8 | 8 |
| RTX 3090 | Gemma 4 12B W4A16 | Apache 2.0 | 57 | 64 | 35 | 231 ms | 71 | 8 | 16 |
| RTX 3090 | Gemma 4 E4B BF16 | Apache 2.0 | 49 | 54 | 29 | 139 ms | 62 | 24 | 24 |
| RTX 3090 | Nemotron 3 Nano 30B-A3B NVFP4 | NVIDIA Nemotron Open Model License | 49 | 57 | 31 | 271 ms | 194 | 1 | 2 |
| RTX 3090 | Gemma 4 E4B W4A16 | Apache 2.0 | 46 | 51 | 30 | 113 ms | 113 | 48 | 48 |
| RTX 3090 | PhoneLLM Alpha 1 NVFP4 | not recorded | 44 | 52 | 28 | 316 ms | 196 | 0 | 4 |
| RTX 5090 | Gemma 4 31B W4A16 | Apache 2.0 | 70 | 76 | 53 | 225 ms | 63 | 3 | 3 |
| RTX 5090 | Qwen3.6 27B W4A16 | Apache 2.0 | 67 | 78 | 47 | 165 ms | 83 | 2 | 12 |
| RTX 5090 | Qwen3.8 27B W4A16 | Apache 2.0 | 64 | 75 | 44 | 348 ms | 86 | 0 | 6 |
| RTX 5090 | Qwen3.6 35B-A3B W4A16 | Apache 2.0 | 61 | 70 | 37 | 188 ms | 215 | 1 | 24 |
| RTX 5090 | Gemma 4 26B-A4B W4A16 | Apache 2.0 | 60 | 64 | 42 | 104 ms | 211 | 16 | 16 |
| RTX 5090 | Gemma 4 12B BF16 | Apache 2.0 | 60 | 66 | 38 | 82 ms | 58 | 4 | 4 |
| RTX 5090 | Gemma 4 12B FP8 | Apache 2.0 | 58 | 65 | 37 | 68 ms | 88 | 16 | 16 |
| RTX 5090 | Gemma 4 12B W4A16 | Apache 2.0 | 57 | 64 | 35 | 100 ms | 121 | 24 | 24 |
| RTX 5090 | Ornith 1.5 35B-A3B NVFP4 | not recorded | 53 | 69 | 21 | 178 ms | 275 | 12 | 32 |
| RTX 5090 | Nemotron 3 Nano 30B-A3B NVFP4 | NVIDIA Nemotron Open Model License | 49 | 57 | 31 | 144 ms | 334 | 3 | 6 |
| RTX 5090 | Nemotron 3.5 Lightning 30B-A3B NVFP4 | OpenMDW-1.1 | 49 | 57 | 29 | 215 ms | 356 | 8 | 64 |
| RTX 5090 | Gemma 4 E4B W4A16 | Apache 2.0 | 46 | 51 | 30 | 40 ms | 186 | 48 | 48 |
| RTX 5090 | PhoneLLM Alpha 1 NVFP4 | not recorded | 44 | 52 | 28 | 92 ms | 331 | 32 | 48 |

- **24 GB:** no dense 27B build meets 300 ms even for one request. Use Gemma 4 26B-A4B and accept more tool errors, or a 12B.
- **32 GB:** Gemma 4 31B gives the best quality index, but the fourth simultaneous request pushes p90 past 1 s. Qwen3.6 27B is the better Qwen for capacity here, with 12 requests inside 500 ms against 6 for Qwen3.8.
- **Pick on TTFT and quality, not tokens/s.** Speech uses about 4.5 tokens per second, and every build here is several times faster.

OINF's index uses the opposite workload: fresh 1,000-token prompts with no cache benefit. Cells for Qwen3.8 27B are TTFT p50 / p90 in ms by requests in flight, and one-request cells rest on 10 samples ([OINF](https://oinf.org/llms/qwen3-8-27b)).

| GPU | Build | 1 request | 2 | 4 | 8 | Tokens/s at 1 | KV cache (tokens) |
|---|---|---|---|---|---|---|---|
| L4, 24 GB | W4A16 | 1,256 / 1,384 | 2,462 / 2,605 | 4,764 / 5,148 | 6,085 / 7,842 | 16 | 104,261 |
| RTX 3090, 24 GB | W4A16 | 862 / 913 | 1,575 / 1,624 | 2,963 / 3,036 | 4,589 / 5,636 | 47 | 151,118 |
| RTX 5090, 32 GB | W4A16 | 267 / 287 | 498 / 517 | 958 / 1,013 | 1,217 / 1,590 | 86 | 341,558 |
| L40S, 48 GB | W4A16 | 357 / 389 | 563 / 615 | 1,153 / 1,189 | 2,153 / 2,472 | 44 | 698,536 |
| L40S, 48 GB | FP8 | 504 / 539 | 851 / 937 | 1,645 / 1,751 | 2,707 / 3,238 | 26 | 182,480 |
| RTX PRO 6000, 96 GB | W4A16 | 201 / 215 | 318 / 347 | 644 / 667 | 1,387 / 1,407 | 74 | 2,116,427 |
| RTX PRO 6000, 96 GB | FP8 | 130 / 142 | 218 / 236 | 399 / 409 | 827 / 837 | 51 | 885,324 |
| RTX PRO 6000, 96 GB | BF16 | 240 / 240 | 373 / 390 | 694 / 715 | 1,379 / 1,396 | 29 | 547,049 |

Thirteen current builds on one RTX PRO 6000 (96 GB), one request, thinking off ([OINF index](https://oinf.org/llms)):

| Build | TTFT p90 (ms) | Tokens/s | Quality index | IFBench | BFCL subset | IFEval | VRAM (GB) |
|---|---|---|---|---|---|---|---|
| Gemma 4 26B-A4B BF16 | 73 | 147 | 66 | 43 | 76 | 90 | 54.7 |
| Gemma 4 26B-A4B FP8 | 66 | 207 | 66 | 42 | 76 | 89 | 31.0 |
| Gemma 4 26B-A4B W4A16 | 61 | 202 | 65 | 41 | 74 | 88 | 21.1 |
| Qwen3.8 27B BF16 | 240 | 29 | 65 | 39 | 76 | 80 | 57.5 |
| Qwen3.8 27B FP8 | 142 | 51 | 65 | 39 | 76 | 82 | 33.2 |
| Qwen3.8 27B W4A16 | 215 | 74 | 64 | 38 | 76 | 83 | 22.9 |
| Qwen4 35B-A3B BF16 | 62 | 209 | 56 | 21 | 70 | 79 | 78.0 |
| Qwen4 35B-A3B FP8 | 52 | 230 | 56 | 23 | 68 | 79 | 45.6 |
| Qwen4 35B-A3B NVFP4 | 44 | 256 | 56 | 24 | 69 | 77 | 31.7 |
| Gemma 4 E4B BF16 | 39 | 130 | 54 | 30 | 67 | 85 | 18.9 |
| Gemma 4 E4B W4A16 | 41 | 206 | 51 | 29 | 64 | 82 | 14.6 |
| Nemotron 3.5 Lightning 30B-A3B FP8 | 89 | 291 | 51 | 28 | 62 | 70 | 36.6 |
| Nemotron 3.5 Lightning 30B-A3B BF16 | 67 | 195 | 50 | 28 | 64 | 72 | 66.0 |

Do not turn either table into calls per GPU. Softcery says it has not measured the ratio of calls to requests. The deployment section covers sizing, including [Mallow's](https://engineering.mallow.fr/blog/posts/serving-gemma-4) session-based tests of Gemma 4 31B.

### Indian languages: Gemma 4 31B leads, and its tokeniser makes Hindi cheaper

**MILU knowledge test, by runner**

Compare rows only inside one runner. Five older or variant rows are left out; they are in table 5.2 of the notes file. Sources: [Gnani card](https://huggingface.co/gnani/gnani-evon-v3.3-30B-A3B) (V), [Sthānika report](https://sthanika.ai/research/milu-2026) (I), [Sarvam-30B card](https://huggingface.co/sarvamai/sarvam-30b) (V).

| Runner | Model | Licence | 11-language average | Hindi | Protocol |
|---|---|---|---|---|---|
| Gnani | Gemma 4 31B | Apache 2.0 | 85.29 | – | Not stated on the card |
| Gnani | Gemma 4 26B-A4B | Apache 2.0 | 82.65 | – | Not stated |
| Gnani | Gnani Evon v3.3 30B-A3B | Apache-2.0 | 78.74 | 81.99 | Not stated |
| Gnani | Sarvam-105B (March 2026 release) | Apache-2.0 | 75.71 | 76.95 | Not stated |
| Gnani | Sarvam-30B | Apache-2.0 | 67.15 | 67.08 | Not stated |
| Sthānika | Qwen3.8-Max (API), baseline | Proprietary | 89.67 | 91.67 | Generative, zero-shot |
| Sthānika | Qwen3.6-27B, thinking on | Apache 2.0 | 83.84 | 84.77 | Generative, zero-shot, with thinking |
| Sthānika | Sarvam-M 24B | Apache 2.0 | 82.44 | 83.70 | Generative, zero-shot, with thinking |
| Sthānika | DeepSeek V4-Flash (API) | MIT | 79.51 | – | Generative, zero-shot |
| Sthānika | Sarvam-30B | Apache-2.0 | 72.99 | 73.85 | Generative, zero-shot, with thinking |
| Sthānika | gpt-oss-20b | Apache 2.0 | 72.22 | 72.31 | Generative, zero-shot, with thinking |
| Sthānika | Qwen3.6-27B, thinking off | Apache 2.0 | 67.00 | 67.95 | Generative, zero-shot, thinking off |
| Sthānika | Mistral Small 3.1 24B | not recorded | 64.04 | 69.76 | Generative, zero-shot |
| Sthānika | Gemma 3 27B | Gemma license | 63.95 | 65.73 | Log-likelihood, 5-shot |
| Sthānika | Llama 4 Scout | Llama 4 Community | 63.06 | 64.67 | Log-likelihood, 5-shot |
| Sthānika | Gemma 4 12B | Apache 2.0 | 61.12 | 63.10 | Log-likelihood, 5-shot |
| Sthānika | Gemma 3 12B | not recorded | 56.41 | 58.26 | Log-likelihood, 5-shot |
| Sthānika | Phi-4 14B | MIT | 47.55 | 50.50 | Log-likelihood, 5-shot |
| Sthānika | Gemma 3 4B | not recorded | 43.03 | 45.52 | Log-likelihood, 5-shot |
| Sarvam | Sarvam-30B | Apache-2.0 | 76.8 | – | Not stated |
| Sarvam | Qwen3-30B-Thinking-2507 | not recorded | 82.6 | – | Not stated |
| Sarvam | GLM 4.7 Flash | not recorded | 75.6 | – | Not stated |
| Sarvam | GPT-OSS-20B | Apache 2.0 | 73.7 | – | Not stated |
| Sarvam | "Gemma 27B It" | not recorded | 69.2 | – | Not stated |
| Sarvam | Mistral-3.2-24B | not recorded | 67.9 | – | Not stated |
| Sarvam | Nemotron-3-Nano-30B-A3B | NVIDIA Nemotron Open Model License | 64.8 | – | Not stated |

**Thinking off hurts Qwen most in Indian languages.** Qwen3.6 27B falls from 83.84 to 67.00, and its gap between English and the Indic average grows from 3.17 to 12.18 points ([Sthānika](https://sthanika.ai/research/milu-2026)). No full-precision MILU result exists for Qwen3.8 27B, and Gnani does not state whether Gemma was thinking. An aggregator lists proprietary scores of 94.1 for Claude Fable 5.2 and Claude Opus 5.6 ([llmlearner](https://llmlearner.com/rankings/milu)); that is a different runner, so it is not a like-for-like gap.

**Voice-agent turns and task suites**

| Test | Run by | Gemma 4 31B | Qwen3.8 27B | Sarvam-105B-1711 (Apache 2.0) | Baselines |
|---|---|---|---|---|---|
| [Samvaad bench v2.1](https://www.sarvam.ai/blogs/sarvam-105b-1711), thinking off | Sarvam, V | 68.0 | – | 57.9; 68.7 for an unpublished voice fine-tune | – |
| [Indic suite](https://huggingface.co/sarvamai/sarvam-105b-1711), thinking on | Sarvam, V | 78.6 | 64.8 | 79.1 | GPT-6 Luna 80.9; Gemini 3.5 Flash-Lite 79.7 |

Samvaad is the closest public test to this job, and its data and checker are Apache 2.0. Nemotron 3 Super scores 43.3 on it. It has 338 turns, mostly loan collection and loan sales, so build your own set for other work.

Gnani's other tests, vendor-run, thinking setting not stated ([Gnani card](https://huggingface.co/gnani/gnani-evon-v3.3-30B-A3B)). The Sarvam and Gnani models are listed as Apache 2.0.

| Test | Gemma 4 31B | Gemma 4 26B-A4B | Sarvam-105B (March) | Sarvam-30B | Gnani Evon v3.3 30B-A3B |
|---|---|---|---|---|---|
| XQuAD-In (F1) | 42.21 | 55.09 | 56.65 | 37.86 | 64.59 |
| XorQA-In (F1) | 30.16 | 34.47 | 34.98 | 22.86 | 41.83 |
| CrossSum-In (ChrF) | 23.09 | 18.85 | 18.01 | 9.66 | 4.67 |
| Flores-In (ChrF++) | – | – | 34.56 | 18.05 | 34.52 |
| IndicMMLU-Pro (accuracy) | 79.02 | 70.34 | – | – | 68.79 |
| BharatMath (accuracy) | 78.61 | 76.48 | – | 60.32 | 73.97 |
| Indic IFEval, translated (prompt-strict) | 81.12 | 75.20 | 51.79 | 40.76 | 47.45 |
| Indic IFEval, grounded (prompt-strict) | 37.79 | 34.73 | 37.88 | 40.69 | 28.66 |
| IndicSafe5 (accuracy) | 89.77 | 88.15 | – | 81.26 | 86.50 |

IndicLLMs runs 4-bit files through Ollama with reasoning off where it can. Gemma 4 31B is not in the run ([index](https://indicllms.com/intelligence-index), [tasks](https://indicllms.com/)). Tool calling has four items per language and is saturated. All rows are Apache 2.0 except Nemotron 3.5 Bolt E4B (OpenMDW-1.1) and Krutrim-2 (Krutrim Community License).

| Model | Index | Applied | Knowledge | Tool calling | Support reply |
|---|---|---|---|---|---|
| Gemma 4 26B A4B | 83.3 | 98.4 | 53.6 | 100.0 | 95.9 |
| Qwen3.8 27B | 82.6 | 98.3 | 52.6 | 100.0 | 91.6 |
| Gemma 4 12B | 77.5 | 95.8 | 46.6 | 100.0 | 78.7 |
| Sarvam-M 24B | 76.8 | 98.5 | 43.1 | 95.8 | 96.9 |
| Qwen3.5 9B | 76.6 | 95.2 | 43.5 | 100.0 | 90.6 |
| Nemotron 3.5 Bolt E4B | 74.5 | 97.7 | 43.5 | 100.0 | 88.6 |
| Gemma 4 E4B | 74.3 | 98.8 | 41.9 | 100.0 | 95.8 |
| Ministral 3 14B | 71.4 | 94.0 | 41.0 | 100.0 | 82.3 |
| Qwen3.5 4B | 69.3 | 91.9 | 38.5 | – | – |
| Krutrim-2 12B Instruct | 69.2 | 96.5 | 34.9 | 100.0 | 99.0 |

Three smaller results:

- A Hindi run of 22 November 2026 gives Gemma 4 31B a knowledge score of 61.4, Gemma 4 26B-A4B 58.5 and Sarvam-M 43.5 ([Hindi leaderboard](https://suhasbhairav.com/india/indic-llm/leaderboard)).
- IndicParam covers low-resource languages, not Hindi. A re-run gives Gemma 4 31B 46.48%, Gemma 4 26B-A4B 42.55% and Sarvam-30B 30.8% ([re-run](https://medium.com/@indiai/gemma-4-on-indicparam-a-leaderboard-update-d38b5c5088f7)).
- The 2024 Hindi fine-tunes are not candidates. Navarasa 2.0 averages 38.64 on the original MILU, against 60.54 for Gemma 2 27B, and Airavata scores 28.67 on its Hindi-only table ([MILU paper](https://arxiv.org/html/2411.02538v3)).

**Token cost**

Tokens needed relative to the same content in English. Lower is cheaper, and faster at equal decode speed ([AIM Research](https://aimresearch.co/benchmarks/indic-token-tax)).

| Tokeniser family | Indian-language average | Hindi | Bengali | Marathi | Telugu | Tamil | Hinglish |
|---|---|---|---|---|---|---|---|
| Sarvam 30B / 105B | 1.39 | 1.31 | 1.21 | 1.40 | 1.45 | 1.47 | 1.23 |
| Gemma 4 / Gemma 3 (also Gemini 3.5 Flash) | 1.55 | 1.31 | 1.21 | 1.40 | 1.78 | 1.47 | 1.23 |
| GPT-4o to GPT-6.2, gpt-oss | 1.84 | 1.57 | 1.70 | 1.82 | 1.93 | 1.98 | 1.36 |
| Gnani Evon v3.3 30B | 1.91 | 1.51 | 1.45 | 1.38 | 1.38 | 1.36 | 1.42 |
| Llama 4 | 2.33 | 1.65 | 2.05 | 1.91 | 2.83 | 3.75 | 1.42 |
| Qwen 3.6 / 3.8 | 2.40 | 2.01 | 2.18 | 2.30 | 2.85 | 2.59 | 1.41 |
| Mistral Large 3, Mistral Small 4, Sarvam-M, Krutrim-2 | 2.41 | 1.80 | 2.05 | 2.15 | 2.26 | 2.18 | 1.42 |
| Claude Haiku 5.5 to Fable 5.2 (proprietary) | 2.82 | 2.19 | 2.71 | 2.42 | 2.83 | 3.07 | 1.53 |
| DeepSeek V4 / V3 | 3.08 | 2.79 | 2.02 | 3.00 | 3.74 | 3.07 | 1.45 |
| GLM 5.3 | 5.64 | 4.32 | 4.71 | 4.59 | 8.29 | 7.64 | 1.46 |

A Hindi reply takes about 1.5 times as many tokens from Qwen3.8 as from Gemma 4. Older studies put Qwen at 4.4 or more, but they measured Qwen3, whose vocabulary has 151,936 entries against 248,320 in Qwen3.8 ([Qwen3-8B config](https://huggingface.co/Qwen/Qwen3-8B/blob/main/config.json), [Qwen3.8-27B config](https://huggingface.co/Qwen/Qwen3.8-27B/blob/main/config.json)).

### General rankings disagree about the two candidates, so they should not decide

LMArena measures which written answer people prefer. It does not test speech, tools or latency, and it has no Indian-language board. Shown: 41 of 436 rows, selected open models plus baselines; 395 are left out ([dataset](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset), [live board](https://arena.ai/leaderboard/chat/text), and table 6.4 of the notes file).

| Rank | Model | Licence as listed by Arena | Rating (95% CI) | Votes | Multi-turn | Instruction following | Non-English |
|---|---|---|---|---|---|---|---|
| 1 | GPT-6.3 Astra (Max), baseline | Proprietary | 1552 (1542–1562) | 5,330 | 1568 | 1534 | 1539 |
| 20 | Claude Sonnet 5.6 (Medium), baseline | Proprietary | 1492 (1481–1504) | 3,078 | 1480 | 1492 | 1486 |
| 26 | Kimi K3 (Max) | Kimi K3 license | 1488 (1484–1492) | 53,579 | 1502 | 1491 | 1478 |
| 43 | GLM-5.2 (Max) | MIT | 1475 (1471–1479) | 53,469 | 1476 | 1471 | 1462 |
| 84 | Gemini 3.5 Flash-Lite, baseline | Proprietary | 1455 (1451–1460) | 34,679 | 1469 | 1444 | 1446 |
| 90 | Gemma 4 31B | Apache 2.0 | 1452 (1445–1460) | 6,097 | 1465 | 1455 | 1438 |
| 111 | GPT-6 Luna (Max), baseline | Proprietary | 1441 (1437–1444) | 161,020 | 1440 | 1433 | 1430 |
| 114 | Gemma 4 26B A4B | Apache 2.0 | 1438 (1431–1445) | 6,045 | 1448 | 1439 | 1423 |
| 115 | Qwen3.8-27B | Apache 2.0 | 1438 (1413–1462) | 559 | – | – | 1424 |
| 121 | Qwen3.8-27B | Apache 2.0 | 1435 (1431–1439) | 40,955 | 1439 | 1423 | 1424 |
| 137 | Muse Glimmer | Apache-2.0 | 1425 (1416–1435) | 3,762 | 1432 | 1411 | 1421 |
| 141 | Claude Haiku 5.5 (High), baseline | Proprietary | 1424 (1418–1429) | 28,626 | 1417 | 1424 | 1406 |
| 148 | Mistral 5 Nano (max) | Mistral Ecosystem Open-Weight 5 | 1419 (1409–1429) | 4,871 | 1431 | 1410 | 1406 |
| 154 | Qwen3.5-122B-A10B | Apache 2.0 | 1417 (1412–1421) | 29,303 | 1418 | 1407 | 1397 |
| 172 | Qwen3.5-27B | Apache 2.0 | 1409 (1404–1413) | 28,278 | 1413 | 1401 | 1387 |
| 183 | Qwen3-Next-80B-A3B-Instruct | Apache 2.0 | 1399 (1394–1403) | 22,608 | 1400 | 1377 | 1385 |
| 189 | Qwen3.5-35B-A3B | Apache 2.0 | 1394 (1390–1398) | 29,996 | 1394 | 1387 | 1374 |
| 207 | Qwen3-30B-A3B-Instruct (2507) | Apache 2.0 | 1382 (1377–1387) | 23,223 | 1378 | 1365 | 1367 |
| 218 | Inkling 2 Mini | Apache 2.0 | 1368 (1361–1375) | 12,265 | 1369 | 1369 | 1352 |
| 220 | Gemma 3 27B IT | Gemma | 1365 (1362–1369) | 46,557 | 1358 | 1343 | 1350 |
| 221 | GLM-4.7-Flash | MIT | 1365 (1359–1370) | 11,901 | 1359 | 1347 | 1341 |
| 227 | NVIDIA-Nemotron-3-Super-120B-A12B | NVIDIA Open Model | 1360 (1353–1367) | 7,830 | 1350 | 1342 | 1337 |
| 230 | Mistral Small 3.2 (2506) | Apache 2.0 | 1356 (1351–1362) | 17,417 | 1364 | 1337 | 1333 |
| 235 | gpt-oss-120b | Apache 2.0 | 1352 (1347–1356) | 30,049 | 1326 | 1324 | 1337 |
| 236 | NVIDIA-Nemotron-3.5-Lightning-30B-A3B (NVFP4) | OpenMDW-1.1 | 1352 (1346–1357) | 24,790 | 1343 | 1343 | 1320 |
| 243 | Qwen3-32B | Apache 2.0 | 1347 (1337–1356) | 3,926 | 1337 | 1331 | 1323 |
| 253 | Gemma 3 12B IT | Gemma | 1342 (1332–1351) | 3,829 | 1344 | 1321 | 1336 |
| 255 | Granite 4.2 30B | Apache 2.0 | 1340 (1329–1350) | 3,267 | 1320 | 1340 | 1317 |
| 279 | Llama 4 Scout 17B 16E Instruct | Llama | 1321 (1317–1326) | 29,722 | 1319 | 1299 | 1297 |
| 283 | Llama 3.3 70B Instruct | Llama-3.3 | 1318 (1315–1322) | 54,452 | 1317 | 1293 | 1284 |
| 285 | gpt-oss-20b | Apache 2.0 | 1318 (1311–1324) | 10,387 | 1289 | 1282 | 1299 |
| 286 | Gemma 3n E4B IT | Gemma | 1318 (1312–1323) | 22,089 | 1291 | 1282 | 1299 |
| 291 | NVIDIA-Nemotron-3-Nano-30B-A3B (BF16) | NVIDIA Open Model | 1314 (1308–1319) | 15,625 | 1289 | 1291 | 1286 |
| 303 | Granite 4.1 8B | Apache 2.0 | 1304 (1294–1314) | 4,096 | 1278 | 1287 | 1273 |
| 304 | Gemma 3 4B IT | Gemma | 1303 (1294–1313) | 4,171 | 1272 | 1267 | 1291 |
| 310 | Granite 4.2 8B | Apache 2.0 | 1290 (1279–1302) | 3,151 | 1271 | 1283 | 1271 |
| 311 | Granite 4.2 3B | Apache 2.0 | 1290 (1278–1302) | 3,142 | 1283 | 1284 | 1266 |
| 340 | Phi-4 | MIT | 1256 (1252–1261) | 24,126 | 1242 | 1245 | 1233 |
| 346 | Ministral 8B (2410) | MRL | 1238 (1229–1247) | 4,781 | 1208 | 1211 | 1213 |
| 363 | Llama 3.1 8B Instruct | Llama 3.1 Community | 1211 (1207–1215) | 49,605 | 1198 | 1191 | 1178 |
| 389 | Llama 3.2 3B Instruct | Llama 3.2 | 1167 (1159–1175) | 7,936 | 1150 | 1146 | 1089 |

Qwen3.8 27B appears twice and the dataset does not explain why; use the row with 40,955 votes. Gemma 4 12B, E4B and E2B, Qwen3.6 27B, Qwen4 35B-A3B and all Sarvam models are absent.

The Progress Index is in the tool-calling tables above. It puts Qwen3.8 27B ahead of Gemma 4 31B with thinking off (256.0 against 232.9). The Intelligence Index v5.1 scores only 33 recent models and neither candidate. Its open models of 35B or fewer are Muse Glimmer 1.5 at 31.0, Qwen4 35B-A3B at 24.0 and Inkling 2 Mini at 19.0 (all Apache 2.0), against baselines of 65.2 for Claude Opus 5.6, 34.2 for Claude Haiku 5.5 and 24.4 for GPT-6 Luna ([Artificial Analysis](https://artificialanalysis.ai/leaderboards/models)).

### Small models: useful as a fallback, untested as the main voice LLM

No model of 15B or fewer appears on aiewf-eval, LiveKit or Speko. Scores for most are in the Artificial Analysis and Softcery tables above. The pattern is a split: **small Qwen3.5 models handle multi-step tools but ignore detailed instructions, and small Gemma 4 models do the reverse.**

NVIDIA compared four models of about this size, one of them its own fine-tune of Gemma 4 E4B. The reasoning mode varies by test and is not stated. Licences: OpenMDW-1.1 for Bolt, NVIDIA Nemotron Open Model License for Nano, Apache 2.0 for the others. Nine of 21 tests are shown ([NVIDIA report](https://research.nvidia.com/labs/nemotron/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB)).

| Test | Nemotron 3.5 Bolt E4B | Nemotron 3 Nano 4B | Qwen 3.5 4B | Gemma 4 E4B |
|---|---|---|---|---|
| BFCL-v3 (average accuracy) | 68.5 | 61.1 | 70.9 | 66.4 |
| Tau2-Bench (average accuracy) | 55.1 | 29.2 | 75.1 | 38.5 |
| ToolSandbox (average accuracy) | 68.8 | 57.9 | 69.5 | 65.4 |
| When2Call-MT (overall accuracy) | 63.4 | 27.7 | 37.8 | 62.9 |
| RelyToolBench (native/real pass %) | 63.2 | 41.2 | 43.3 | 61.6 |
| IFBench (prompt loose accuracy) | 63.8 | 60.1 | 58.9 | 42.8 |
| SysBench (instruction success rate) | 67.9 | 60.9 | 67.3 | 65.8 |
| Brevity Bench (quality and conciseness) | 82.5 | 73.6 | 75.3 | 80.0 |
| LongMemEval (overall accuracy) | 72.1 | 25.2 | 66.8 | 70.9 |

Outside tests of tool calling:

| Test | Run by | Results |
|---|---|---|
| [100 business tool tasks](https://sriram.getmaxsolutions.com/blog/seven-small-models-one-hundred-tool-calls-free-gpu), 4-bit, one T4 | Individual | Qwen3.5 4B 91%; Qwen3.5 9B 87%; Gemma 4 E4B 85%; Granite 4.2 8B 62%. On tasks that need no tool: Gemma 100%, Qwen3.5 4B 70% |
| [280 Home Assistant cases](https://neurips.cc/media/neurips-2026/Slides/171273.pdf), 4-bit | Academic | Gemma 4 26B 90.7; 12B 88.2; E4B 78.6; Qwen3.5 4B 58.2; Gemma 4 E2B 57.1. Baselines: Claude Haiku 4.5 89.6, Claude Sonnet 5 95.4 |
| [500 BFCL requests](https://carouter.ai/blog/nemotron-3-5-bolt-e4b-vs-qwen3-6-35b-a3b-on-a-dgx-spark), 4-bit | CArouter, V | Nemotron 3.5 Bolt E4B 84% with reasoning, 82% without; Qwen3.6 35B-A3B 81% |
| [40 robot commands](https://edgevox.nrl.ai/documentation/reports/robot-tool-calling-benchmark), April 2026 | EdgeVox project | Qwen2.5 3B 96.6; Gemma 4 E2B 96.0; Llama 3.2 3B 90.5; Phi-4 Mini 36.8 |
| [1,000 spoken commands](https://soniqo.audio/blog/voice-agent-benchmarks), on device | Soniqo, V | Gemma 4 E2B right on 75.2% of far-microphone commands, but called a tool in 46.3% of cases where none fitted |

Inside a complete local voice loop, on an M1 Pro with four Spanish prompts and three sessions each ([agentring](https://agentring.io/blog/local-voice-models), V). Times run from end of speech to first audio.

| LLM setup | Chat | One quick tool | Two tools | Right tools |
|---|---|---|---|---|
| Grok Voice, cloud, baseline | 1.26 s | 1.30 s | 1.31 s | 9 of 9 |
| Gemma 4 E4B, audio in, llama.cpp (Apache 2.0) | 1.28 s | 1.31 s | 2.17 s | 0 of 9 |
| Qwen3 4B Instruct 2507, llama.cpp (Apache 2.0) | 2.39 s | 1.65 s | 5.02 s | 7 of 9 |
| Ministral 3 3B, llama.cpp (Apache 2.0) | 2.42 s | 1.76 s | 4.66 s | 7 of 9 |

Gemma 4 E4B chose the right tool in 8 of 9 turns from audio with thinking on, but then started answering only after 2–9 s. On a 2018 laptop CPU, a loop with Gemma 4 E2B replied in a median 1.80 s in English and 1.65 s in Hindi, once tool choice was moved into code. The author reports that "Gemma never called tools in Hindi" ([Agentropic](https://agentropic.ai/blog/local-models/offline-voice-agent-laptop-cpu), V). **On small hardware, let the model word the reply and let code choose the action.**

Google's own on-device speeds for Gemma 4. The prompt length is not stated ([LiteRT-LM](https://ai.google.dev/edge/litert-lm/models/gemma-4)):

| Device, backend | E2B tokens/s | E2B first token | E4B tokens/s | E4B first token |
|---|---|---|---|---|
| Samsung S26 Ultra, GPU | 52 | 0.3 s | 22 | 0.8 s |
| Samsung S26 Ultra, CPU | 47 | 1.8 s | 18 | 5.3 s |
| iPhone 17 Pro, GPU | 56 | 0.3 s | 25 | 0.9 s |
| iPhone 17 Pro, CPU | 25 | 1.9 s | 10 | 6.5 s |
| MacBook Pro M4 (E2B) and M4 Max (E4B), GPU | 160 | 0.1 s | 101 | 0.4 s |
| Linux with RTX 4090, GPU | 143 | 0.1 s | 91 | 0.2 s |
| Windows, Intel Lunar Lake, GPU | 48 | 0.3 s | 25 | 0.9 s |
| Raspberry Pi 5 (16 GB), CPU | 8 | 7.8 s | 3 | 20.5 s |

Reading the prompt is the bottleneck on a CPU, not generation. A 380-token question took 17.0 s to the first token for Gemma 4 E2B and 40.8 s for Qwen3.5 4B on a two-core laptop ([AI Tool Labs](https://aitoollabs.dev/posts/best-small-llm-for-cpu)).

### Conflicts between benchmarks

| Question | Values | How to read it |
|---|---|---|
| Which candidate is better? | aiewf-eval 96.4 against 96.0 (Gemma ahead); Progress Index 232.9 against 256.0 (Qwen ahead); LMArena 1452 against 1435 (Gemma ahead) | Different jobs. Use the head-to-head table and your own calls |
| Gemma 4 31B on τ² telecom | 85.1 ([Sarvam](https://www.sarvam.ai/blogs/sarvam-105b-1711), thinking on); 56.1 ([Third Intelligence](https://huggingface.co/third-intelligence/edama-petit-0.1-31b-a3b), on); 59.9 on and 65.5 off ([Artificial Analysis](https://artificialanalysis.ai/models/gemma-4-31b)) | Unexplained 29-point spread. It trails a dense Qwen in every run that has both |
| Are sparse models worse at tools? | Gemma 4 26B-A4B, 4-bit, on the same BFCL subset: 64 in the [article](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090), 74 on the [later index page](https://oinf.org/llms/gemma4-26b-a4b/rtx-3090) | Item counts differ (1,640 and 1,014) and no reason is given. The multi-turn voice result, 13.4% tool errors, is the safer guide |
| Gemma 4 E4B, 4-bit, BFCL subset | 51 (article); 63.7 ([index](https://oinf.org/llms/gemma-4-e4b)) | Same cause unknown |
| Qwen3.8 27B, 4-bit, IFBench thinking off | 44 (article); 37.7 ± 5.5 ([index](https://oinf.org/llms/qwen3-8-27b)) | Weak on both |
| Gemma 4 E4B, IFBench | 40.5 ([Artificial Analysis](https://artificialanalysis.ai/models/gemma-4-e4b), off); 30.0 ([OINF](https://oinf.org/llms/gemma-4-e4b), off); 42.8 ([NVIDIA](https://research.nvidia.com/labs/nemotron/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB), mode not stated) | The runner alone moves this score by more than 10 points |
| Qwen3.8 27B on an RTX 5090 | 101 ms median TTFAT ([aiewf-eval](https://github.com/kwindla/aiewf-eval/blob/main/README.md)); 348 ms p90 TTFT ([Softcery](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090)) | Engine, 4-bit format, percentile and prompt all differ. Plan on the slower one until you test |
| gpt-oss-120b at Baseten | 0.16 s ([Artificial Analysis](https://artificialanalysis.ai/models/gpt-oss-120b/providers)); 504 ms p50 ([Speko](https://speko.com/benchmarks/llm)) | Dates, prompts and locations differ |
| Sarvam-30B on MILU | 76.8 ([Sarvam](https://huggingface.co/sarvamai/sarvam-30b)); 72.99 ([Sthānika](https://sthanika.ai/research/milu-2026)); 67.15 ([Gnani](https://huggingface.co/gnani/gnani-evon-v3.3-30B-A3B)) | The maker scores highest and a rival lowest. Prefer Sthānika |
| Gemma 4 26B-A4B on IndicMMLU-Pro | 70.34 ([Gnani](https://huggingface.co/gnani/gnani-evon-v3.3-30B-A3B)); 44.6 ([IndicLLMs](https://indicllms.com/leaderboards), 60 questions per language, 4-bit) | Not comparable |
| GLM-5.3 licence | "GLM-5.3 License" on [Artificial Analysis](https://artificialanalysis.ai/leaderboards/models); MIT on [LMArena](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset) | Read the licence file before use. The report's licence audit treats it as custom |

### Corrections to the earlier report

These apply to "Cascaded voice agent production stacks".

| Earlier statement | Correction |
|---|---|
| Gemma 4 31B and Qwen3.8 27B pass "about 96% to 98% of turns, level with Claude Haiku 4.5 at 98.0%" | True only of August. In October: Gemma 96.4%; Qwen 96.0% (FP8) and 95.1% (NVFP4). Haiku 4.5 was archived without a new score; Claude Haiku 5.5 (low) scores 97.2% ([README](https://github.com/kwindla/aiewf-eval/blob/main/README.md), [archive note](https://github.com/kwindla/aiewf-eval/blob/main/docs/text-rows-archived-2026-10-17.md)) |
| "101 ms median TTFT on a local RTX 5090" | The number is right but it is TTFAT, for the 4-bit NVFP4 build on SGLang, over localhost, one request at a time; p95 is 318 ms ([README](https://github.com/kwindla/aiewf-eval/blob/main/README.md)) |
| "2.1 s median TTFT at 50 concurrent requests on an H100" | Confirmed, with detail: vLLM 0.30.0, Qwen3.8 27B FP8, about 900 prompt tokens, no cache benefit. These are requests in flight, not calls. Tuned SGLang took 1.5 s ([Winder.AI](https://winder.ai/vllm-vs-ollama-vs-sglang-llm-inference-comparison)) |
| LiveKit "Gemma 4 TTFT 192 ms" | A vendor launch claim ([launch post](https://livekit.com/blog/latency-optimized-inference-gemma-4-on-livekit)). LiveKit's live figures are 204 ms p50 and 597 ms p95 ([latency data](https://livekit.com/benchmarks/latency/download)), and a 279 ms median in its hotel test ([capability page](https://livekit.com/benchmarks/capabilities)) |
| Alternatives: GLM-5.2 and gpt-oss-120b | GLM-5.2 fell from 99.7% to 95.8%. The 86.3% for gpt-oss-120b is August-only and its row was removed ([archive note](https://github.com/kwindla/aiewf-eval/blob/main/docs/groq-gpt-oss-120b-archived-2026-10-17.md)). Qwen3.6 27B (92.1%, Apache 2.0) is a better one-GPU alternative |
| "Small-active MoE variants and gpt-oss are weaker at tool calls" | Holds on the voice benchmark, not everywhere. Qwen3.6 35B-A3B beats Gemma 4 31B on τ²-Bench Telecom, 85.1 to 65.5 with thinking off ([Artificial Analysis](https://artificialanalysis.ai/leaderboards/models)) |
| LLM TTFT target of 100–250 ms at capped concurrency | On an RTX 5090 with a voice-shaped load, 4-bit Gemma 4 31B meets it for at most 3 requests in flight; 4-bit Qwen3.8 27B does not meet it on vLLM ([Softcery](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090)) |
| "No credible public concurrency benchmarks exist" for voice inference | Softcery's November 2026 test now covers the LLM stage alone. It counts requests, not calls, and is vendor-run |

### Open questions

- How does Gemma 4 31B score, and how fast is it, self-hosted on aiewf-eval? Only hosted rows exist.
- How many live calls equal one request in flight, with speech models on the same GPU?
- What does Qwen3.8 27B score with thinking off on τ²-Bench and on Indian-language tests?
- How large is the gap between open and proprietary models on Hindi voice-agent turns? No benchmark tests both.
- Do Muse Glimmer 1.5, Qwen4 35B-A3B and Inkling 2 Mini hold up with thinking off?
- How does any model of 15B or fewer do in a 30-turn voice conversation with tools?
- Why do the two OINF and Softcery snapshots differ by 10 to 13 points on BFCL for the small Gemma 4 builds?
