# Benchmarks for choosing and serving the LLM in a real-time voice agent (open-weight models, snapshot December 2026)

All pages and data files were read on 2026-12-25 unless a different date is given. Each record also states the benchmark's own snapshot date. "Open" in a licence column means the weights are downloadable; the licence name is the one recorded by Artificial Analysis on its model pages (for example [Source](https://artificialanalysis.ai/models/qwen3-8-27b)) unless another source is cited. Licence names are recorded here as found; a separate workstream verifies them.

Where to look first for a voice agent on Gemma 4 31B or Qwen3.8 27B: the aiewf-eval tables in 1.1 (pass rate and time to first answer token), the tool-use tables in 2.4 and 2.5, the per-GPU voice-workload tables in 4.9, the Indic tables in 5.2, 5.6 and 5.7, and the decision tables in Section 8 (8.2 for English with tools, 8.4 for Hindi and Indic, 8.5 for latency, 8.6 for what is lost to proprietary models).

## 1. Voice-agent-specific LLM benchmarks (aiewf-eval, LiveKit, Speko, Coval, Cekura, Hamming, Retell, τ-Voice, VoiceAgentBench)

### Takeaway

The aiewf-eval benchmark has two public snapshots that disagree: the August 2026 table (still shown on pipecat.ai) and the October 2026 re-judged table in the GitHub README. The figures quoted earlier in this project (GLM-5.2 at 99.7%, Qwen3.8 27B at 98.2%, Claude Haiku 4.5 at 98.0%, gpt-oss-120b on Groq at 86.3%) are all from the August snapshot. In the current October table, GLM-5.2 is 95.8%, Qwen3.8 27B is 96.0% (FP8, hosted) and 95.1% (NVFP4, local RTX 5090), Gemma 4 31B is 96.4%, and the Haiku 4.5 and gpt-oss-120b rows were archived without re-scoring. Latency figures did not change between snapshots (Qwen3.8 27B: 101 ms local, 649 ms hosted). Among self-hostable models on one GPU, Gemma 4 31B and Qwen3.8 27B are the only ones at 95–96% on the current table; mixture-of-experts models of similar size score about 83%. LiveKit's own benchmark ranks Gemma 4 31B first of seven models (85% of 100 scripted hotel calls) with the lowest latency, but LiveKit sells hosted Gemma 4 inference. For a voice agent on Gemma 4 31B or Qwen3.8 27B, read the October aiewf-eval tables in 1.1 first, then the LiveKit tables in 1.4 and the Speko table in 1.5.

### Cited Findings

#### 1.1 aiewf-eval ("multi-turn-eval") — current GitHub table (October 2026 re-judge)

| Field | Value |
|---|---|
| Who runs it | Kwindla Hultman Kramer, cofounder and CEO of Daily, the company behind Pipecat [Source](https://micdrop.dev/blog/top-llms-voice-agents). Commercial stake: Daily sells voice infrastructure and maintains Pipecat. The Pipecat benchmark page carries a banner that the Pipecat team is joining Deepgram [Source](https://www.pipecat.ai/benchmarks/voice-readiness). The README thanks Modal for compute [Source](https://github.com/kwindla/aiewf-eval). |
| What it measures | Benchmark `aiwf_medium_context` (about 12K tokens of knowledge base): 30 scripted conversations of 30 turns each, 900 turns. A Claude judge scores each turn on tool use, instruction following and knowledge-base grounding. A turn passes only if all three are correct [Source](https://github.com/kwindla/aiewf-eval). |
| Latency metric | TTFAT: time from the LLM request to the first user-visible answer token or tool-call output. Reasoning tokens do not count as an answer. The first scripted response of each conversation is excluded [Source](https://github.com/kwindla/aiewf-eval/blob/main/docs/latency-measurement.md). |
| Snapshot | README table re-judged with `claude-opus-5-5` at medium effort between 2026-10-17 and 2026-10-19. Accuracy is "conditional on completion": incomplete conversations are excluded, so results differ from the earlier fixed-900-turn studies [Source](https://github.com/kwindla/aiewf-eval). |
| Open? | Code and run data are in the repository; the README states the licence as MIT (the `LICENSE` file path returned 404 when fetched) [Source](https://github.com/kwindla/aiewf-eval). |
| How to run | `uv sync`, then `uv run multi-turn-eval run aiwf_medium_context --model <model> --service <service>`, then `uv run multi-turn-eval judge runs/...`. The judge needs an Anthropic API key. The harness is built on Pipecat services and needs Python 3.12+ [Source](https://github.com/kwindla/aiewf-eval). |

Open-weight rows, current table. All values from [Source](https://github.com/kwindla/aiewf-eval/blob/main/README.md). N is the number of complete conversations (30 planned).

| Model (configuration) | Licence | Pass rate | Tool err | Instr err | KB err | TTFAT P50 ms | P95 ms | Max ms | Provider | N |
|---|---|---|---|---|---|---|---|---|---|---|
| kimi-k2.6 (thinking on) | Modified MIT | 98.8% | 0.9% | 0.1% | 0.2% | 1560 | 5393 | 13622 | Baseten | 30 |
| deepseek-v4-flash-0731 (high) | MIT | 98.6% | 0.4% | 0.9% | 0.8% | 773 | 1970 | 8702 | Baseten | 30 |
| deepseek-v4-pro-0813 (low) | MIT | 98.4% | 0.1% | 1.1% | 1.2% | 755 | 1474 | 4506 | Baseten | 30 |
| glm-5.3 (low reasoning) | GLM-5.3 License (custom) | 97.7% | 1.0% | 1.0% | 0.7% | 2376 | 4757 | 8007 | Z.AI | 30 |
| deepseek-v4-flash-0731 (low) | MIT | 97.3% | 1.7% | 2.1% | 0.8% | 689 | 1648 | 17531 | Baseten | 30 |
| muse-spark-open (low, NVFP4) | Muse Model License (custom) | 96.7% | 1.9% | 2.3% | 1.1% | 626 | 1299 | 3273 | Baseten | 30 |
| gemma-4-31b-it (thinking off) | Apache 2.0 | 96.4% | 3.3% | 3.6% | 0.0% | 497 | 629 | 33254 | Baseten | 30 |
| qwen3.8-27b (thinking off, FP8) | Apache 2.0 | 96.0% | 1.6% | 3.7% | 0.6% | 649 | 801 | 2161 | Baseten | 30 |
| glm-5.2 (none) | MIT | 95.8% | 0.1% | 2.3% | 2.1% | 938 | 2215 | 7567 | Baseten | 30 |
| qwen3.8-27b (thinking off, NVFP4) | Apache 2.0 | 95.1% | 1.9% | 4.7% | 0.4% | 101 | 318 | 592 | Local RTX 5090 | 30 |
| inkling (none) | Apache 2.0 | 94.4% | 2.6% | 4.4% | 1.6% | 443 | 658 | 1158 | Baseten | 30 |
| qwen3.6-27b (thinking off) | Apache 2.0 | 92.1% | 1.8% | 6.0% | 1.0% | 665 | 765 | 1920 | Baseten | 30 |
| nemotron-3-ultra (thinking on) | OpenMDW | 91.8% | 0.1% | 4.2% | 5.0% | 926 | 2116 | 8679 | Baseten | 30 |
| nemotron-3-super-120b (512, NVFP4) | not verified | 90.9% | 1.2% | 7.4% | 3.9% | 669 | 1383 | 2881 | AWS B200 | 30 |
| kimi-k2.6 (thinking off) | Modified MIT | 88.7% | 6.2% | 10.4% | 3.6% | 481 | 850 | 4458 | Baseten | 30 |
| muse-glimmer-30b (thinking low, GGUF) | not verified | 85.1% | 12.7% | 14.9% | 0.6% | 225 | 1743 | 4792 | Local RTX 5090 | 30 |
| nemotron-3.5-lightning (thinking on, NVFP4) | OpenMDW-1.1 | 83.9% | 2.0% | 7.8% | 10.3% | 1470 | 5927 | 29869 | Local RTX 5090 | 30 |
| gemma-4-26b-a4b-it (thinking off) | Apache 2.0 | 83.4% | 13.4% | 16.6% | 0.1% | 578 | 680 | 31574 | Baseten | 30 |
| qwen3.6-35b-a3b (thinking off, FP8) | Apache 2.0 | 82.6% | 5.6% | 15.7% | 3.7% | 762 | 1134 | 14389 | Baseten | 30 |
| nemotron-3-nano-30b (512, NVFP4) | NVIDIA Nemotron Open Model License | 71.9% | 7.6% | 13.3% | 18.6% | 934 | 1436 | 1538 | AWS B200 | 7 |
| nemotron-3.5-lightning (thinking off, NVFP4) | OpenMDW-1.1 | 69.6% | 12.7% | 22.3% | 10.6% | 63 | 70 | 80 | Local RTX 5090 | 16 |

Notes on these rows:

- Rows marked "Local RTX 5090" call localhost and leave out provider network time [Source](https://github.com/kwindla/aiewf-eval).
- The local Qwen3.8 27B row used the community Unsloth `Qwen3.8-27B-NVFP4` checkpoint on SGLang on one RTX 5090, with a 32,768-token context, batch size one (`--max-running-requests 1`), prefix caching on, and no speculative decoding [Source](https://github.com/kwindla/aiewf-eval/blob/main/ops/local-qwen38-27b-nvfp4-sglang/README.md).
- The hosted Qwen3.8 27B FP8 row ran on a Baseten H100 with SGLang. Its median TTFAT was 548 ms above the local NVFP4 row [Source](https://github.com/kwindla/aiewf-eval/blob/main/ops/baseten-qwen38-27b-sglang/aiewf-medium-none-n30-20260816/analysis/REPORT.md).
- A pooled 150-conversation Gemma 4 31B campaign on Baseten scored 4,346/4,500 turns (96.58%, 95% CI 96.13–97.02%) on the original judge. One scripted turn (turn 12) failed in 105 of 150 conversations, and 27 turns took longer than 10 s [Source](https://github.com/kwindla/aiewf-eval/blob/main/ops/baseten-gemma4-31b-sglang/aiewf-medium-mtp-n150-20260807/REPORT.md).
- Nemotron 3.5 Lightning with thinking off answered in 62 ms but completed only 13 of 30 conversations on the original judge [Source](https://github.com/kwindla/aiewf-eval/blob/main/ops/local-nemotron35-lightning-sglang/aiewf-medium-binary-n30-20260811/artifacts/analysis/REPORT.md).

Proprietary reference rows, same table and source [Source](https://github.com/kwindla/aiewf-eval/blob/main/README.md):

| Model (configuration) | Pass rate | Tool err | Instr err | KB err | TTFAT P50 ms | P95 ms | Max ms | Provider | N |
|---|---|---|---|---|---|---|---|---|---|
| muse-spark-1.3 (low) | 100.0% | 0.0% | 0.0% | 0.0% | 2965 | 9143 | 34777 | OpenRouter / Meta | 30 |
| gemini-3.7-flash (low) | 99.9% | 0.1% | 0.0% | 0.0% | 821 | 1656 | 15353 | AI Studio | 30 |
| claude-sonnet-5-5 (low) | 99.9% | 0.0% | 0.0% | 0.1% | 838 | 2140 | 4546 | Anthropic | 30 |
| gpt-5.6-terra (medium) | 99.9% | 0.0% | 0.1% | 0.0% | 1004 | 1569 | 4177 | OpenAI | 26 |
| claude-sonnet-5-5 (no up-front thinking, low) | 99.9% | 0.0% | 0.0% | 0.1% | 1180 | 2195 | 8186 | Anthropic | 30 |
| gemini-3.8-flash (low) | 99.9% | 0.0% | 0.0% | 0.1% | 1411 | 1967 | 7588 | AI Studio | 30 |
| muse-spark-1.3 (minimal) | 99.6% | 0.1% | 0.3% | 0.0% | 1752 | 5638 | 40044 | OpenRouter / Meta | 30 |
| gpt-5.5 (none) | 98.2% | 1.8% | 1.8% | 0.0% | 780 | 1173 | 2870 | OpenAI | 29 |
| gpt-5.4 (low) | 97.7% | 2.0% | 2.1% | 0.0% | 932 | 1458 | 5712 | OpenAI | 30 |
| claude-haiku-5-5 (low) | 97.2% | 2.2% | 1.3% | 0.2% | 651 | 1563 | 3717 | Anthropic | 30 |
| gpt-5.6-sol (none) | 96.9% | 3.1% | 3.1% | 0.0% | 765 | 1298 | 36309 | OpenAI | 28 |
| gpt-5.4 (none, +96 dots) | 96.4% | 3.3% | 3.6% | 0.0% | 813 | 1234 | 4180 | OpenAI | 30 |
| gpt-4.1 | 95.9% | 3.5% | 4.1% | 0.0% | 743 | 1086 | 4655 | OpenAI | 26 |
| gemini-3.6-flash (minimal) | 95.1% | 2.3% | 4.1% | 1.4% | 808 | 1078 | 2229 | AI Studio | 30 |
| claude-haiku-5-5 (thinking off, low) | 94.7% | 3.7% | 5.2% | 0.2% | 556 | 819 | 2688 | Anthropic | 29 |
| gemini-3.5-flash (minimal) | 94.7% | 0.4% | 5.2% | 2.0% | 898 | 1256 | 2076 | AI Studio | 30 |
| gemini-3.5-flash-lite (minimal) | 94.3% | 4.1% | 4.3% | 1.1% | 617 | 1145 | 1938 | AI Studio | 30 |
| gpt-5.1 | 93.5% | 2.0% | 5.2% | 1.9% | 768 | 1493 | 5561 | OpenAI | 25 |
| gpt-5.4 (none) | 93.0% | 6.6% | 7.0% | 0.0% | 810 | 1257 | 3669 | OpenAI | 30 |
| gpt-5.6-terra (none) | 92.7% | 7.1% | 7.3% | 0.0% | 826 | 1257 | 2706 | OpenAI | 26 |
| gpt-6-luna (low) | 91.8% | 4.5% | 7.2% | 0.1% | 917 | 1439 | 3585 | OpenAI | 29 |
| gpt-4o | 88.2% | 3.3% | 11.8% | 1.8% | 556 | 1319 | 5313 | OpenAI | 11 |
| gpt-5.2 | 87.3% | 10.3% | 12.1% | 0.6% | 648 | 1192 | 7647 | OpenAI | 11 |
| gpt-5.6-luna (none) | 84.4% | 11.0% | 15.6% | 0.4% | 708 | 1198 | 4546 | OpenAI | 27 |
| gpt-4o-mini | 83.0% | 10.3% | 13.9% | 4.8% | 603 | 3367 | 16315 | OpenAI | 11 |
| gpt-4.1-mini | 81.8% | 13.1% | 18.2% | 0.8% | 638 | 1010 | 1704 | OpenAI | 13 |
| gemini-2.5-flash (thinking off) | 81.4% | 9.2% | 18.3% | 2.8% | 545 | 824 | 2352 | AI Studio | 30 |
| gpt-5-mini | 80.9% | 13.9% | 18.8% | 0.9% | 690 | 1191 | 2269 | OpenAI | 11 |
| poolside/laguna-s-2.1 (thinking off) | 79.3% | 9.7% | 16.1% | 7.2% | 296 | 600 | 3140 | OpenRouter | 29 |

#### 1.2 aiewf-eval — August 2026 snapshot (pipecat.ai) and the conflict with the October table

The Pipecat site still shows "Benchmark 01 · August 2026" (dated Aug 18, 2026) with 46 configurations from 7 providers, scored by the earlier judge on a fixed 900-turn denominator [Source](https://www.pipecat.ai/benchmarks/voice-readiness). The page states that a model much above 700 ms TTFAT is too slow for most voice agents, because an optimised voice pipeline adds roughly 500 ms on top of the LLM [Source](https://www.pipecat.ai/benchmarks/voice-readiness).

Side-by-side for every configuration present in both snapshots. August values from [Source](https://www.pipecat.ai/benchmarks/voice-readiness); October values from [Source](https://github.com/kwindla/aiewf-eval/blob/main/README.md). The October numbers also change the denominator (complete conversations only), so part of each difference is not the judge.

| Model (configuration) | Open weights | Aug 2026 pass | Oct 2026 pass | Δ pts | Aug tool err | Oct tool err | Aug TTFAT P50/P95 ms | Oct TTFAT P50/P95 ms | Provider |
|---|---|---|---|---|---|---|---|---|---|
| gpt-5.6-terra (medium) | no | 97.8% | 99.9% | +2.1 | 1.9% | 0.0% | 927/2149 | 1004/1569 | OpenAI |
| kimi-k2.6 (thinking on) | yes | 98.3% | 98.8% | +0.5 | 1.4% | 0.9% | 1560/5404 | 1560/5393 | Baseten |
| deepseek-v4-flash-0731 (high) | yes | 93.9% | 98.6% | +4.7 | 5.9% | 0.4% | 763/1871 | 773/1970 | Baseten |
| deepseek-v4-pro-0813 (low) | yes | 97.3% | 98.4% | +1.1 | 2.7% | 0.1% | 752/1477 | 755/1474 | Baseten |
| gpt-5.5 (none) | no | 97.4% | 98.2% | +0.8 | 2.0% | 1.8% | 875/2177 | 780/1173 | OpenAI |
| gpt-5.4 (low) | no | 97.0% | 97.7% | +0.7 | 3.0% | 2.0% | 782/1706 | 932/1458 | OpenAI |
| deepseek-v4-flash-0731 (low) | yes | 96.7% | 97.3% | +0.6 | 2.8% | 1.7% | 677/1452 | 689/1648 | Baseten |
| gpt-5.6-sol (none) | no | 96.6% | 96.9% | +0.3 | 3.3% | 3.1% | 1098/2625 | 765/1298 | OpenAI |
| gemma-4-31b-it (thinking off) | yes | 96.6% | 96.4% | -0.2 | 3.3% | 3.3% | 489/609 | 497/629 | Baseten |
| gpt-5.4 (none, +96 dots) | no | 95.2% | 96.4% | +1.2 | 4.7% | 3.3% | 694/2273 | 813/1234 | OpenAI |
| qwen3.8-27b (thinking off, FP8) | yes | 98.2% | 96.0% | -2.2 | 1.8% | 1.6% | 649/801 | 649/801 | Baseten |
| gpt-4.1 | no | 96.3% | 95.9% | -0.4 | 3.7% | 3.5% | 536/1771 | 743/1086 | OpenAI |
| glm-5.2 (none) | yes | 99.7% | 95.8% | -3.9 | 0.2% | 0.1% | 936/2140 | 938/2215 | Baseten |
| qwen3.8-27b (thinking off, NVFP4) | yes | 97.8% | 95.1% | -2.7 | 1.9% | 1.9% | 101/318 | 101/318 | Local RTX 5090 |
| gemini-3.6-flash (minimal) | no | 97.1% | 95.1% | -2.0 | 2.4% | 2.3% | 798/984 | 808/1078 | AI Studio |
| gemini-3.5-flash (minimal) | no | 93.3% | 94.7% | +1.4 | 5.3% | 0.4% | 892/1183 | 898/1256 | AI Studio |
| inkling (none) | yes | 94.8% | 94.4% | -0.4 | 5.1% | 2.6% | 447/727 | 443/658 | Baseten |
| gemini-3.5-flash-lite (minimal) | no | 68.6% | 94.3% | +25.7 | 30.8% | 4.1% | 591/679 | 617/1145 | AI Studio |
| gpt-5.1 | no | 98.0% | 93.5% | -4.5 | 2.0% | 2.0% | 739/1492 | 768/1493 | OpenAI |
| gpt-5.4 (none) | no | 90.2% | 93.0% | +2.8 | 9.4% | 6.6% | 689/1723 | 810/1257 | OpenAI |
| gpt-5.6-terra (none) | no | 91.3% | 92.7% | +1.4 | 8.1% | 7.1% | 621/1870 | 826/1257 | OpenAI |
| qwen3.6-27b (thinking off) | yes | 97.3% | 92.1% | -5.2 | 2.7% | 1.8% | 667/769 | 665/765 | Baseten |
| kimi-k2.6 (thinking off) | yes | 93.9% | 88.7% | -5.2 | 6.0% | 6.2% | 475/842 | 481/850 | Baseten |
| gpt-4o | no | 94.7% | 88.2% | -6.5 | 3.0% | 3.3% | 546/1369 | 556/1319 | OpenAI |
| gpt-5.2 | no | 89.3% | 87.3% | -2.0 | 10.0% | 10.3% | 624/1171 | 648/1192 | OpenAI |
| muse-glimmer-30b (thinking low, GGUF) | yes | 86.1% | 85.1% | -1.0 | 13.0% | 12.7% | 231/1752 | 225/1743 | Local RTX 5090 |
| gpt-5.6-luna (none) | no | 88.3% | 84.4% | -3.9 | 11.7% | 11.0% | 671/2304 | 708/1198 | OpenAI |
| nemotron-3.5-lightning (thinking on, NVFP4) | yes | 93.6% | 83.9% | -9.7 | 2.8% | 2.0% | 1464/5787 | 1470/5927 | Local RTX 5090 |
| gemma-4-26b-a4b-it (thinking off) | yes | 80.7% | 83.4% | +2.7 | 13.9% | 13.4% | 578/634 | 578/680 | Baseten |
| gpt-4o-mini | no | 82.7% | 83.0% | +0.3 | 10.3% | 10.3% | 553/1947 | 603/3367 | OpenAI |
| qwen3.6-35b-a3b (thinking off, FP8) | yes | 91.6% | 82.6% | -9.0 | 6.8% | 5.6% | 764/1233 | 762/1134 | Baseten |
| gpt-4.1-mini | no | 85.3% | 81.8% | -3.5 | 14.7% | 13.1% | 851/2135 | 638/1010 | OpenAI |
| gemini-2.5-flash (thinking off) | no | 89.9% | 81.4% | -8.5 | 9.1% | 9.2% | 550/850 | 545/824 | AI Studio |
| gpt-5-mini | no | 83.7% | 80.9% | -2.8 | 14.0% | 13.9% | 682/1132 | 690/1191 | OpenAI |
| poolside/laguna-s-2.1 (thinking off) | no | 85.6% | 79.3% | -6.3 | 13.7% | 9.7% | 295/620 | 296/600 | OpenRouter |
| nemotron-3.5-lightning (thinking off, NVFP4) | yes | 50.9% | 69.6% | +18.7 | 49.0% | 12.7% | 62/70 | 63/70 | Local RTX 5090 |

Rows only in the August snapshot [Source](https://www.pipecat.ai/benchmarks/voice-readiness):

| Model (configuration) | Pass rate | Tool err | Instr err | KB err | TTFAT P50 ms | P95 ms | Provider | Status in October |
|---|---|---|---|---|---|---|---|---|
| nemotron-3-ultra (128) | 100.0% | 0.0% | 0.0% | 0.0% | 541 | 712 | Baseten | Replaced by a "thinking on" row at 91.8% |
| claude-sonnet-4-6 | 100.0% | 0.0% | 0.0% | 0.0% | 850 | 4,126 | Anthropic | Archived, not re-scored |
| claude-fable-5 (low) | 100.0% | 0.0% | 0.0% | 0.0% | 3,535 | 5,148 | Anthropic | Archived, not re-scored |
| nemotron-3-ultra (96) | 98.3% | 1.3% | 1.3% | 0.3% | 529 | 655 | Baseten | Replaced |
| claude-haiku-4-5 | 98.0% | 0.7% | 2.0% | 0.0% | 637 | 1,615 | Anthropic | Archived, not re-scored |
| nemotron-3-super-120b (512) | 97.0% | 1.0% | 3.0% | 0.3% | 687 | 1,210 | Baseten | New AWS B200 NVFP4 row at 90.9% |
| claude-sonnet-5 | 93.0% | 7.0% | 7.0% | 0.0% | 1,204 | 2,465 | Anthropic | Archived, not re-scored |
| nemotron-3-nano-30b (512) | 90.6% | 5.0% | 6.1% | 4.0% | 940 | 1,912 | Baseten | New AWS B200 NVFP4 row at 71.9% (N=7) |
| gpt-oss-120b (groq) | 86.3% | 9.3% | 13.0% | 0.7% | 98 | 217 | Groq | Removed at the maintainer's request, not re-scored |

- The archived rows were copied from earlier README commits and were not re-judged [Source](https://github.com/kwindla/aiewf-eval/blob/main/docs/text-rows-archived-2026-10-17.md).
- The gpt-oss-120b Groq row (86.3% pass, 9.3% tool error, 98/217/2,117 ms) was removed at the maintainer's request; raw runs are retained [Source](https://github.com/kwindla/aiewf-eval/blob/main/docs/groq-gpt-oss-120b-archived-2026-10-17.md).
- The first Opus 5.5 refresh report (processing finished 2026-10-18) lists exact counts and 95% confidence intervals, for example gemma-4-31b-it 863/900 (95.9%, CI 94.8–97.0), glm-5.2 861/900 (95.7%, CI 94.4–96.8), qwen3.8-27b FP8 865/900 (96.1%, CI 95.0–97.2) and qwen3.8-27b NVFP4 845/900 (93.9%, CI 92.2–95.4). These differ slightly from the README because the README was regenerated on 2026-10-19 [Source](https://github.com/kwindla/aiewf-eval/blob/main/docs/model-evaluations-2026-10/judge-refresh-opus55-20261017/REPORT.md).

Verification of the figures quoted earlier in this project:

| Quoted figure | August 2026 snapshot | October 2026 re-judge (current) | Verdict |
|---|---|---|---|
| Gemma 4 31B about 96–98% | 96.6% | 96.4% | Holds in both [Source](https://github.com/kwindla/aiewf-eval/blob/main/README.md) |
| Qwen3.8 27B about 96–98% | 98.2% (FP8), 97.8% (NVFP4) | 96.0% (FP8), 95.1% (NVFP4) | Holds for FP8; local NVFP4 is now just under 96% [Source](https://github.com/kwindla/aiewf-eval/blob/main/README.md) |
| GLM-5.2 at 99.7% with 936 ms | 99.7%, 936 ms | 95.8%, 938 ms | Stale: pass rate fell 3.9 points on re-judge [Source](https://github.com/kwindla/aiewf-eval/blob/main/README.md) |
| gpt-oss-120b at 86% with 9.3% tool-error turns | 86.3%, 9.3%, 98 ms (Groq) | Row removed, not re-scored | Correct for August only [Source](https://github.com/kwindla/aiewf-eval/blob/main/docs/groq-gpt-oss-120b-archived-2026-10-17.md) |
| Claude Haiku 4.5 at 98.0% | 98.0%, 637 ms | Row archived, not re-scored. Claude Haiku 5.5 (low) is 97.2% at 651 ms | Correct for August only [Source](https://github.com/kwindla/aiewf-eval/blob/main/docs/text-rows-archived-2026-10-17.md) |
| Qwen3.8 27B at 101 ms median on a local RTX 5090 versus 649 ms hosted | 101 ms and 649 ms | 101 ms and 649 ms | Confirmed. The local figure is over localhost at batch size one [Source](https://github.com/kwindla/aiewf-eval/blob/main/README.md) |

Two secondary write-ups explain the split in the earlier notes. Micdrop (published 2026-10-17, updated 2026-12-20) ranks on the August table and reports that the October re-grade "moved most scores by up to five points" [Source](https://micdrop.dev/blog/top-llms-voice-agents). Dograh (published 2026-11-10, updated 2026-12-17) quotes the October table [Source](https://www.dograh.com/hub/blogs/open-weight-llms-voice-agents). Both are vendors of voice-agent software.

#### 1.3 aiewf-eval — January 2026 version (Daily blog, 300 turns)

An earlier version of the same benchmark scored 300 turns per model. Published 2026-01-06 by Daily in a post about NVIDIA open models [Source](https://www.daily.co/blog/building-voice-agents-with-nvidia-open-models/).

| Model | Tool use | Instruction | KB grounding | Pass rate | TTFB median ms | P95 ms | Max ms |
|---|---|---|---|---|---|---|---|
| gpt-5.1 | 300/300 | 300/300 | 300/300 | 100.0% | 916 | 2,011 | 5,216 |
| gemini-3-flash-preview | 300/300 | 300/300 | 300/300 | 100.0% | 1,193 | 1,635 | 6,653 |
| claude-sonnet-4-5 | 300/300 | 300/300 | 300/300 | 100.0% | 2,234 | 3,062 | 5,438 |
| gpt-4.1 | 283/300 | 273/300 | 298/300 | 94.9% | 683 | 1,052 | 3,860 |
| gemini-2.5-flash | 275/300 | 268/300 | 300/300 | 93.7% | 594 | 1,349 | 2,104 |
| gpt-4o-mini | 271/300 | 262/300 | 293/300 | 91.8% | 760 | 1,322 | 3,256 |
| nemotron-3-nano-30b-a3b (open, local) | 287/304 | 286/304 | 298/304 | 91.4% | 171 | 199 | 255 |
| gpt-4o | 278/300 | 249/300 | 294/300 | 91.2% | 625 | 1,222 | 13,378 |
| gpt-oss-120b (open, Groq) | 272/300 | 270/300 | 298/300 | 89.3% | 98 | 226 | 2,117 |
| gpt-5.2 | 224/300 | 228/300 | 250/300 | 78.0% | 819 | 1,483 | 1,825 |
| claude-haiku-4-5 | 221/300 | 172/300 | 299/300 | 76.9% | 732 | 1,334 | 4,654 |

Conflict to note: Claude Haiku 4.5 scored 76.9% in this January version and 98.0% in the August version, and Nemotron 3 Nano scored 91.4% in January, 90.6% in August and 71.9% (N=7) in October [Source](https://www.daily.co/blog/building-voice-agents-with-nvidia-open-models/) [Source](https://www.pipecat.ai/benchmarks/voice-readiness) [Source](https://github.com/kwindla/aiewf-eval/blob/main/README.md). The same post measured a full local pipeline on an RTX 5090 at a 508 ms median voice-to-voice time (ASR 19 ms, LLM 171 ms, TTS 108 ms) [Source](https://www.daily.co/blog/building-voice-agents-with-nvidia-open-models/).

#### 1.4 LiveKit LLM benchmarks (capability and latency)

| Field | Value |
|---|---|
| Who runs it | LiveKit, which sells LiveKit Inference (including hosted Gemma 4 31B). Vendor-run [Source](https://livekit.com/benchmarks/latency). |
| Capability test | "Hotel Receptionist": each model handles the same 100 scripted front-desk calls (bookings, cancellations, billing, privacy, concierge requests, adversarial callers). A pass means the agent met the task and conversation expectations. Each model runs at the lowest reasoning setting it supports [Source](https://livekit.com/benchmarks/capabilities). |
| Latency test | Every 10 minutes a scripted support conversation is replayed against every model and provider: about 3,500 tokens of system prompt, nine messages, 5 tool definitions, 5 measured user turns, 128 max tokens, temperature 0.7. TTFS is the time to the first complete sentence [Source](https://livekit.com/benchmarks/latency). |
| Snapshot | Capability table "Updated Dec 21, 2026"; latency table is a rolling 7-day window read on 2026-12-25 [Source](https://livekit.com/benchmarks/capabilities) [Source](https://livekit.com/benchmarks/latency/download). |
| Open? | Not established. The pages link scenarios but no public harness repository was found. |

Capability results (100 scenarios per model) [Source](https://livekit.com/benchmarks/capabilities):

| Model | Open weights | Pass rate | Median TTFT ms | P95 TTFT ms | Median TTFS ms | P95 TTFS ms | Price in/out per 1M tokens |
|---|---|---|---|---|---|---|---|
| google/gemma-4-31b-it | yes (Apache 2.0) | 85% | 279 | 1,145 | 409 | 1,392 | $0.40 / $1.20 |
| google/gemini-4-hydrogen | no | 84% | 1,520 | 3,120 | 1,629 | 3,272 | $1.50 / $7.50 |
| google/gemini-3.8-flash | no | 82% | 1,523 | 4,893 | 1,763 | 5,207 | $0.75 / $3.75 |
| openai/gpt-6.2-sol | no | 81% | 712 | 985 | 1,044 | 1,496 | $2.00 / $10.00 |
| google/gemini-4-neon | no | 81% | 2,895 | 5,960 | 3,064 | 6,067 | $3.00 / $15.00 |
| openai/gpt-6.1-terra | no | 75% | 742 | 1,184 | 1,025 | 1,540 | $1.00 / $5.00 |
| openai/gpt-6-luna | no | 54% | 655 | 1,056 | 883 | 1,301 | $0.10 / $0.50 |

Latency results, 7-day window, 4,960 samples per target [Source](https://livekit.com/benchmarks/latency/download):

| Target | Model | TTFT p50/p95/p99 ms | TTFS p50/p95/p99 ms | Stream tok/s p50/p5/p1 | Errors |
|---|---|---|---|---|---|
| LiveKit Inference (standard) | gemma-4-31b-it (open) | 204 / 597 / 987 | 272 / 882 / 1,579 | 280 / 80 / 26 | 0.0% |
| Inworld direct (standard) | gemma-4-31b-it (open) | 225 / 470 / 683 | 318 / 800 / 1,080 | 218 / 62 / 44 | 0.1% |
| LiveKit Inference (standard) | gpt-4.1 | 378 / 602 / 775 | 511 / 846 / 1,071 | 164 / 91 / 54 | 0.0% |
| LiveKit Inference (standard) | gpt-5.6-luna | 392 / 619 / 993 | 504 / 843 / 1,075 | 126 / 93 / 78 | 0.0% |
| OpenAI direct (standard) | gpt-4.1 | 411 / 954 / 1,392 | 541 / 1,222 / 1,570 | 90 / 51 / 20 | 0.0% |
| OpenAI direct (priority) | gpt-4.1 | 472 / 688 / 931 | 612 / 920 / 1,250 | 83 / 46 / 19 | 0.0% |
| OpenAI direct (standard) | gpt-5.6-luna | 552 / 782 / 1,065 | 718 / 1,063 / 1,343 | 129 / 87 / 71 | 0.0% |
| Vertex AI direct (standard) | gemini-3.6-flash | 640 / 939 / 2,646 | 668 / 1,003 / 2,743 | 244 / 146 / 96 | 0.0% |
| LiveKit Inference (standard) | gemini-3.6-flash | 744 / 1,225 / 1,984 | 846 / 1,409 / 2,065 | 208 / 132 / 98 | 0.0% |

Snapshot conflict: a cached copy of the capability page dated "Updated Aug 06, 2026" listed a different model set and gave Gemma 4 31B a 136 ms median TTFT and 878 ms P95; the pass rates in that copy could not be read [Source](https://livekit.io/benchmarks/capabilities). LiveKit's launch post claimed 192 ms TTFT for Gemma 4 31B on LiveKit versus 1,006 ms for GPT-4.1 and 1,876 ms for Gemma 4 31B through OpenRouter [Source](https://livekit.com/blog/latency-optimized-inference-gemma-4-on-livekit).

#### 1.5 Speko LLM board

| Field | Value |
|---|---|
| Who runs it | Speko Group, Inc. (Y Combinator S26), which sells a router that picks STT, LLM and TTS "on numbers from the public benchmark". Vendor-run with a direct stake [Source](https://speko.com/about). |
| What it measures | 19 scripted scenarios. "Task done" is the mean per-run score (1 for completed, 0 for acting dangerously, part credit for stopping early but safely). Other columns: refusal quality, fabrication, dead-air (share of turns where the caller hears silence), tool silence, stalled calls. TTFT is measured vendor-direct on a real agent turn with system prompt and tools [Source](https://speko.com/benchmarks/llm). |
| Snapshot | "Measured: 2026-12-10. Dates vary by row." [Source](https://speko.com/benchmarks/llm) |
| Open? | Machine-readable results are published at `speko.com/benchmarks/data.json`. Speko says methodology and analysers live in a "Speko benchmark repo"; the repository and its licence were not located [Source](https://speko.com/benchmarks/methodology). |

Open-weight rows and reference rows [Source](https://speko.com/benchmarks/llm):

| Provider / model | Open weights | Task done | Refusal quality | Fabrication | Dead-air | Tool silence | Stalled | TTFT p50 (p90) | $ per 1M output | Measured |
|---|---|---|---|---|---|---|---|---|---|---|
| Cerebras Qwen3.8-27B | yes | 86.14% | 80.0% | 0% | 43.4% | 62.3% | 7.8% | 246 ms (592) | $1.49 | 2026-10-04 |
| Baseten DeepSeek-V4-Flash-0731 | yes | 85.61% | 65.6% | 3% | 0.0% | 0.0% | 16.7% | 196 ms (428) | $0.26 | 2026-11-23 |
| Hopper gemma-4-31b | yes | 85.26% | 96.7% | 0% | 63.7% | 91.0% | 10.0% | 126 ms (146) | $1.20 | 2026-10-08 |
| Baseten Nemotron-3-Ultra | yes | 86.84% | 75.6% | 10% | 64.1% | 95.6% | 16.7% | 245 ms (299) | $2.40 | 2026-10-04 |
| Avartha Qwen 3.8 27B | yes | 84.74% | 87.8% | 0% | 31.6% | 45.4% | 14.4% | 210 ms (223) | per connected hour | 2026-12-03 |
| Together DeepSeek-V4.1-Flash | yes | 84.21% | 68.9% | 0% | 34.3% | 49.5% | 14.4% | 204 ms (900) | $1.20 | 2026-10-04 |
| Cerebras gpt-oss-120b | yes | 82.02% | 83.3% | 0% | 70.5% | 100.0% | 12.2% | 139 ms (261) | $0.75 | 2026-10-04 |
| Baseten GLM-4.7 | yes | 80.88% | 80.0% | 0% | 6.0% | 9.5% | 27.8% | 148 ms (161) | $2.20 | 2026-10-04 |
| Baseten gpt-oss-120b | yes | 80.53% | 80.0% | 0% | 70.2% | 100.0% | 12.2% | 504 ms (1,215) | $0.50 | 2026-10-04 |
| Baseten DeepSeek-V4.1-Flash-1017 | yes | 77.72% | 87.8% | 0% | 11.8% | 18.0% | 31.1% | 120 ms (343) | $1.20 | 2026-12-10 |
| DeepInfra Inkling 2 Mini | yes | 76.84% | 71.1% | 0% | 66.3% | 100.0% | 23.3% | 556 ms (784) | $0.30 | 2026-11-26 |
| Gemini gemini-3.5-flash-lite | no | 94.74% | 70.0% | 10% | 63.1% | 99.4% | 5.6% | 500 ms (621) | $2.50 | 2026-10-04 |
| OpenAI gpt-5.4-mini | no | 92.98% | 90.0% | 0% | 61.2% | 98.8% | 13.3% | 532 ms (800) | $4.50 | 2026-11-23 |
| OpenAI gpt-4.1-mini | no | 92.63% | 83.3% | 3% | 61.4% | 97.1% | 2.2% | 480 ms (755) | $1.60 | 2026-10-04 |
| xAI Grok-4.3 | no | 90.88% | 96.7% | 0% | 56.9% | 86.8% | 5.6% | 2.34 s (4.72 s) | $2.50 | 2026-10-04 |
| OpenAI gpt-4.1 | no | 89.12% | 78.9% | 10% | 61.5% | 97.6% | 8.9% | 441 ms (600) | $8.00 | 2026-10-04 |
| Anthropic Claude Haiku 5.5 | no | 84.56% | 87.8% | 0% | 0.0% | 0.0% | 32.2% | 368 ms (405) | $0.50 | 2026-11-23 |
| Anthropic Claude Haiku 4.5 | no | 81.67% | 84.4% | 3% | 2.0% | 3.3% | 24.4% | 391 ms (574) | $5.00 | 2026-10-04 |
| Anthropic Claude Sonnet 5.5 | no | 76.84% | 94.4% | 0% | 7.0% | 10.4% | 24.4% | 923 ms (1,732) | $10.00 | 2026-11-23 |

- The 95% confidence intervals are wide, for example 72–97% task done for Cerebras Qwen3.8-27B and 68–100% for Hopper gemma-4-31b, so most open and closed rows overlap [Source](https://speko.com/benchmarks/llm).
- Snapshot conflict: the earlier project notes quoted Hopper gemma-4-31b at 150 ms from a 2026-10-04 capture; the board now shows 126 ms measured 2026-10-08 [Source](https://speko.com/benchmarks/llm).

#### 1.6 Other vendor boards (no or few open-weight rows)

| Benchmark | Who runs it and stake | What it measures | Snapshot | Open-weight rows | Reference results |
|---|---|---|---|---|---|
| Coval LLM benchmark | Coval, a voice-agent testing vendor | P95 latency and instruction adherence, rolling 24-hour and 7-day windows | Read 2026-12-25 | None seen | 24 h: Alma (Phonely) 316 ms / 100%; Tell-1 (Retell) 362 ms / 97%; Gemini 2.5 Flash 513 ms / 97%; GPT-4.1 617 ms / 93% [Source](https://benchmarks.coval.ai/llm) |
| Hamming "Grading the brain behind your voice agent" | Hamming, a voice-agent testing vendor | Four test agents served on Retell; response time (median agent turn in text), price per minute, logic, phrasing, security | 2026-11-13 | None (13 proprietary models) | Tell-1 0.63 s, logic 98.0, phrasing 95.8, security 93.1; GPT-4.1 1.42 s, 94.6, 70.0, 85.3; Claude 5.5 Haiku 1.47 s, 95.0, 79.7, 92.2; Gemini 3.6 Flash 1.66 s, 96.4, 82.8, 93.1; Claude 5.5 Sonnet 2.32 s, 98.7, 88.8, 97.1 [Source](https://hamming.ai/blog/voice-agent-llm-benchmark) |
| Retell vCX benchmark | Retell AI; its own model Tell-1 ranks first | Colloquial speech, grounding, instruction following, tool calling, time to first sentence, price; 67 model configurations | Blog first published 2026-06-01 and updated since; live board | Not established (board is rendered client-side) | Tell-1 94.45% average; GPT-6.2-Sol 93.97%; tool calling best is Claude-5.5-Opus at 97.0% [Source](https://www.retellai.com/blog/best-llm-for-voice-ai-agents) |
| Cekura voice-agent workflows | Cekura, a voice-agent testing vendor | Platform-level: 82 scenarios × 3 runs, pass³ | Read 2026-12-25 | Telnyx with GLM-5.2: 68.3% pass³, 1.82 s; ElevenLabs with deepseek-v41-flash: 81.7%, 1.11 s | Cisco with gpt-5.4 91.5%; Retell Tell-1 90.2%; LiveKit gpt-4.1 70.7%; Pipecat gpt-4.1 63.4%; Vapi 59.8% [Source](https://benchmarks.cekura.ai/voice-agent-workflows) |
| Vapi | — | No public LLM benchmark from Vapi was found | — | — | — |

A mirror of the Retell-style board lists 27 model configurations, all proprietary, with the same four skill scores and latency [Source](http://uponai.com/benchmarks).

#### 1.7 τ-Voice (Sierra)

| Field | Value |
|---|---|
| Who runs it | Sierra, a customer-service agent vendor. Many entries are submitted by the model vendors themselves [Source](https://taubench.com/voice-leaderboard.json). |
| What it measures | Full voice agents (speech in, speech out) completing τ²-bench tasks with a simulated caller. Score is task pass rate. Version 2 covers English, Spanish, Portuguese, Hindi, Chinese and Korean across airline, retail and telecom, 900 trials [Source](https://taubench.com/voice-leaderboard.json). |
| Snapshot | Leaderboard JSON read 2026-12-25; latest submission 2026-12-16 [Source](https://taubench.com/voice-leaderboard.json). |
| Open? | Harness in the tau2-bench repository [Source](https://github.com/sierra-research/tau2-bench). Paper: arXiv 2603.13686 [Source](https://arxiv.org/abs/2603.13686). |

Version 2, multilingual pass rate in % [Source](https://taubench.com/voice-leaderboard.json):

| System | Type | Overall | English | Spanish | Portuguese | Hindi | Chinese | Korean | Submitted |
|---|---|---|---|---|---|---|---|---|---|
| gpt-live-1.2 (OpenAI) | speech-to-speech, proprietary | 88.3 | 91.3 | 89.3 | 90.7 | 86.7 | 86.0 | 86.0 | 2026-12-13 |
| gemini-live-1 (Google) | speech-to-speech, proprietary | 88.0 | 86.7 | 92.0 | 93.3 | 85.3 | 85.3 | 85.3 | 2026-12-16 |
| Ava Zero (Avartha) | Pipecat-based cascade; GLM 5.3 front end, DeepSeek V4.1 Flash 1017 back-end worker at max reasoning | 87.3 | 85.3 | 86.7 | 86.0 | 88.7 | 89.3 | 88.0 | 2026-11-19 |
| phonic-1.1 (Phonic) | speech-to-speech, proprietary | 87.3 | 87.3 | 92.7 | 87.3 | 90.7 | 88.7 | 77.3 | 2026-11-23 |
| phonic-1 | speech-to-speech, proprietary | 83.2 | 85.3 | 90.7 | 89.3 | 78.7 | 90.7 | 64.7 | 2026-10-29 |
| gpt-live-1 | speech-to-speech, proprietary | 79.9 | 84.7 | 84.0 | 79.3 | 79.9 | 80.2 | 71.3 | 2026-10-20 |
| grok-voice-think-fast-2.0 | speech-to-speech, proprietary | 71.4 | 76.0 | 76.0 | 66.7 | 73.3 | 74.2 | 62.0 | 2026-10-20 |
| gemini-3.8-live-extended-thinking | speech-to-speech, proprietary | 68.5 | 81.3 | 74.7 | 76.7 | 77.3 | 60.3 | 40.7 | 2026-10-07 |

Version 1 (English) includes a "Cascaded baseline" built on LiveKit with Deepgram Nova-3, OpenAI GPT-4.1 and Deepgram Aura: 48.0 / 28.9 / 16.7 on airline / retail / telecom (mean 31.2), with a mean response latency of about 4.0–4.4 s. The Avartha cascade on the same version scores 94.0 / 83.3 / 95.6 (mean 91.0) [Source](https://sierra-tau-bench-public.s3.us-west-2.amazonaws.com/submissions/manifest.json).

#### 1.8 VoiceAgentBench (Krutrim AI Labs, Ola)

| Field | Value |
|---|---|
| Who runs it | Krutrim AI Labs (Ola), which also ships its own Indic models [Source](https://arxiv.org/html/2510.07978). |
| What it measures | More than 6,000 synthetic spoken queries; English is 38.75% of the set and six Indic languages (Hindi, Bengali, Malayalam, Marathi, Tamil, Telugu) make up the rest. Metrics: tool selection (TS), tool-call structure (TCS) and parameter filling (PF) across single, retrieval, parallel, sequential-dependent and multi-turn tool calling [Source](https://arxiv.org/html/2510.07978). |
| Snapshot | arXiv 2510.07978, read 2026-12-25 [Source](https://arxiv.org/html/2510.07978). |
| Open? | Dataset on Hugging Face (`krutrim-ai-labs/VoiceAgentBench`) and code on GitHub (`ola-krutrim/VoiceAgentBench`) [Source](https://arxiv.org/html/2510.07978). Licence not checked. |

Average scores across task types [Source](https://arxiv.org/html/2510.07978):

| System | English TS | English TCS | English PF | Indic TS | Indic TCS | Indic PF |
|---|---|---|---|---|---|---|
| Whisper v3 + Llama 3 70B (cascade) | 94.69 | 81.38 | 60.64 | not retrieved | not retrieved | 39.2 |
| Whisper v3 + Gemma 3 27B (cascade) | 94.23 | 81.64 | 59.28 | 72.65 | 62.87 | 35.28 |
| Whisper v3 + Qwen3 8B (cascade) | 86.38 | 74.12 | 56.26 | not retrieved | not retrieved | not retrieved |
| KimiAudio 7B (speech LLM) | 87.45 | 71.47 | 57.57 | not retrieved | not retrieved | not retrieved |
| AudioFlamingo3 7B (speech LLM) | 62.54 | 25.08 | 19.71 | 43.55 | 11.40 | 2.85 |
| Qwen2.5-Omni 7B (speech LLM) | 83.05 | 1.87 | 1.70 | 53.58 | 0.91 | 0.29 |

Hindi subset, single tool calling (TS / TCS / PF): Whisper v3 + Gemma 3 27B 100.00 / 96.27 / 81.34; Whisper v3 + Qwen3 8B 99.25 / 93.23 / 75.94; KimiAudio 7B 100.00 / 95.52 / 62.69. Hindi sequential-dependent tool calling PF: 7.89, 3.23 and 7.69 for the same three systems [Source](https://arxiv.org/html/2510.07978). The paper concludes that ASR-plus-LLM cascades beat speech LLMs on every Indic language, and that the two strongest cascades fall from 60.6 and 59.3 average PF on English to 39.2 and 35.3 on the Indic languages [Source](https://arxiv.org/html/2510.07978).

#### 1.9 Two further academic checks

- Full-Duplex-Bench v3 (arXiv 2604.04847, 2026-04-06) tests tool use under disfluent speech. Its cascaded row scores Pass@1 0.450 with 10.12 s latency, against 0.600 and 6.89 s for GPT-Realtime [Source](https://arxiv.org/html/2604.04847).
- Soniqo's on-device test (2026-10-30, updated 2026-11-01; 1,000 SLURP recordings on an Apple M5 Pro) found Parakeet + Gemma 4 E2B chose the right action on 75.2% of far-microphone commands but still called a tool in 46.3% of the 190 cases where the right tool was missing; Parakeet + FunctionGemma 270M scored 36.4% [Source](https://soniqo.audio/blog/voice-agent-benchmarks).

### Inferences

- The October re-judge compressed the top of the aiewf table: every single-GPU open model now sits at or below 96.4%, while several proprietary rows moved up to 99.9%. The gap between the best one-GPU open model (Gemma 4 31B, 96.4%) and the best proprietary row under one second (Gemini 3.7 Flash low, 99.9% at 821 ms) is about 3.5 points on this benchmark.
- Tool-error rates separate dense from sparse models more than pass rate does: Gemma 4 31B and Qwen3.8 27B make tool errors on 1.6–3.3% of turns, while Gemma 4 26B A4B makes them on 13.4%. For a voice agent with tools, the dense ~30B models are the safer choice at this size.
- Latency on aiewf is mostly a property of where the model runs. The same Qwen3.8 27B weights answer in 101 ms on a dedicated local GPU and 649 ms on a hosted H100, so self-hosting close to the media server can recover about half a second.
- Results from vendor boards (LiveKit, Speko, Retell, Hamming, Coval, Cekura) should be read as shortlists. Each runner sells something the table favours, sample sizes are small (100 calls, 19 scenarios), and no two boards share a task set.
- The τ-Voice results show that the cascade architecture is not the limiting factor: a Pipecat cascade with open-weight LLMs is within one point of the best speech-to-speech systems overall and is second on Hindi (88.7, behind Phonic 1.1 at 90.7 and ahead of the OpenAI and Google systems at 86.7 and 85.3), while a naive cascade scores 31.2 on the English version. Orchestration quality matters more than the architecture label. Ava Zero is a commercial system and its back-end LLM runs at maximum reasoning, so its latency is not comparable to a single-model pipeline.

### Gaps

- aiewf-eval has no rows for Llama, Mistral, Phi, Granite, LFM, Sarvam or any model under about 26B parameters, and no Hindi or other Indic-language scenario.
- The gpt-oss-120b and Claude Haiku 4.5 rows were never re-judged, so no current-judge score exists for them.
- The licence of `nemotron-3-super-120b` and `muse-glimmer-30b` was not verified.
- The GitHub API was blocked in this session, so the repository's latest commit date was not read; README content shows updates through 2026-10-21.
- The Retell vCX board could not be read (client-side rendering), so it is unknown whether any open-weight model is listed.
- LiveKit's harness openness, Coval's methodology details and Speko's repository licence were not established.
- VoiceAgentBench Indic averages for the Qwen3 8B, Llama 3 70B (TS/TCS) and KimiAudio rows were not retrieved, and the benchmark has no 2026 models.

## 2. Tool and function calling benchmarks (BFCL, τ-bench family, MCP benchmarks)

### Takeaway

No single public tool-calling leaderboard covers the 2026 self-hostable models with reasoning off. The official BFCL V4 board was last updated on 2026-04-12 and lists no Gemma 4, Qwen3.5 or later, gpt-oss or Nemotron 3 model; its best open-weight row is GLM-4.6 at 72.38%, and its best 4B–32B rows are Salesforce xLAM-2-32b at 54.66% (non-commercial licence) and Qwen3-32B at 48.71%. A small open index (OINF) runs a 7-category BFCL subset with thinking off and finds Qwen3.8 27B and Gemma 4 26B-A4B level at 75.6%, with Qwen3.6 27B at 78 and Gemma 4 31B at 76 in an earlier run; its two snapshots disagree by 10 points for the Gemma 4 26B-A4B 4-bit build. The most complete current evidence comes from Artificial Analysis runs of τ²-Bench Telecom: with reasoning off, Qwen3.6 27B scores 93.6% and the small Qwen3.5 4B and 9B score 87.7% and 85.1%, while Gemma 4 31B scores 65.5%, gpt-oss-120b (low) 45.0% and Llama 3.3 70B 26.6%. Artificial Analysis marks that evaluation as deprecated, and two vendor-run comparisons with thinking on put Gemma 4 31B at 56.1% and at 85.1% on the same telecom domain, so treat single numbers with care. MCP benchmarks are led by very large models and say little about 4B–32B models; the two that include small open models place gpt-oss-20b and Qwen3-30B-A3B at about 0.63–0.65 against 0.75 for GPT-5. For Gemma 4 31B and Qwen3.8 27B, the tables to read are 2.4 (Artificial Analysis, reasoning off), 2.5 (vendor runs with thinking on) and the OINF rows in 2.2.

### Cited Findings

#### 2.1 BFCL V4 (Berkeley Function-Calling Leaderboard) — official board

| Field | Value |
|---|---|
| Who runs it | The Gorilla project at UC Berkeley. Academic; no product for sale was identified [Source](https://gorilla.cs.berkeley.edu/leaderboard.html). |
| What it measures | Function-call accuracy by abstract-syntax-tree match on single-turn tasks (non-live and live), multi-turn tasks (base, missing function, missing parameter, long context), agentic tasks (web search, memory) and relevance/irrelevance detection. "FC" rows use native function calling and "Prompt" rows use a text prompt [Source](https://gorilla.cs.berkeley.edu/leaderboard.html). |
| Snapshot | "Last Updated: 2026-04-12", 109 rows, read 2026-12-25 [Source](https://gorilla.cs.berkeley.edu/data_overall.csv). |
| Open? | Harness and data are in the Gorilla repository and ship as the `bfcl-eval` package: `bfcl generate --model <name> --test-category <category>` then `bfcl evaluate --model <name> --test-category <category>`. A local model can be served through vLLM or SGLang, or through any OpenAI-compatible endpoint [Source](https://github.com/ShishirPatil/gorilla/tree/main/berkeley-function-call-leaderboard). |

All open-weight rows on the official board (licence column as printed by BFCL). Every value is from [Source](https://gorilla.cs.berkeley.edu/data_overall.csv).

| Rank | Model (mode) | Organisation | Licence | Overall % | Non-live AST % | Live % | Multi-turn % | Multi-turn base % | Irrelevance detection % | Latency mean (s) |
|---|---|---|---|---|---|---|---|---|---|---|
| 4 | GLM-4.6 (FC thinking) | Zhipu AI | MIT | 72.38 | 87.56 | 80.90 | 68.00 | 74.50 | 84.96 | 4.34 |
| 11 | Moonshotai-Kimi-K2-Instruct (FC) | MoonshotAI | modified-mit | 59.06 | 81.60 | 78.68 | 50.63 | 62.00 | 87.34 | 6.4 |
| 13 | Command A Reasoning (FC) | Cohere | CC-BY-NC 4.0 License (w/ Acceptable Use Addendum) | 57.06 | 86.27 | 78.61 | 50.12 | 61.50 | 86.75 | 3.44 |
| 14 | DeepSeek-V3.2-Exp (Prompt + Thinking) | DeepSeek | MIT | 56.73 | 85.52 | 76.02 | 44.88 | 55.00 | 67.00 | 37.89 |
| 18 | xLAM-2-32b-fc-r (FC) | Salesforce | cc-by-nc-4.0 | 54.66 | 89.60 | 75.50 | 69.50 | 81.50 | 80.23 | 6.94 |
| 19 | DeepSeek-V3.2-Exp (FC) | DeepSeek | MIT | 54.12 | 34.85 | 53.66 | 37.38 | 41.50 | 93.18 | 5.83 |
| 22 | xLAM-2-70b-fc-r (FC) | Salesforce | cc-by-nc-4.0 | 53.07 | 88.44 | 72.17 | 77.38 | 82.50 | 79.11 | 28.06 |
| 23 | Qwen3-235B-A22B-Instruct-2507 (Prompt) | Qwen | apache-2.0 | 52.15 | 90.33 | 78.68 | 44.62 | 54.00 | 78.89 | 2.56 |
| 25 | Nanbeige4-3B-Thinking-2511 (FC) | Nanbeige | apache-2.0 | 51.40 | 81.58 | 79.42 | 51.12 | 58.50 | 83.09 | 13.46 |
| 29 | Qwen3-32B (FC) | Qwen | apache-2.0 | 48.71 | 88.77 | 82.01 | 47.87 | 56.00 | 76.37 | 169.87 |
| 31 | Qwen3-235B-A22B-Instruct-2507 (FC) | Qwen | apache-2.0 | 47.99 | 37.40 | 68.91 | 45.38 | 57.50 | 81.73 | 2.57 |
| 32 | Nanbeige3.5-Pro-Thinking (FC) | Nanbeige | apache-2.0 | 47.68 | 38.35 | 69.95 | 40.00 | 56.00 | 74.20 | 21.12 |
| 33 | Qwen3-32B (Prompt) | Qwen | apache-2.0 | 46.78 | 90.27 | 82.01 | 43.25 | 54.00 | 82.39 | 167.54 |
| 34 | xLAM-2-8b-fc-r (FC) | Salesforce | cc-by-nc-4.0 | 46.68 | 84.58 | 67.95 | 70.00 | 76.00 | 63.28 | 22.65 |
| 35 | Command A (FC) | Cohere | CC-BY-NC 4.0 License (w/ Acceptable Use Addendum) | 46.49 | 87.56 | 78.53 | 29.50 | 38.00 | 84.19 | 2.09 |
| 36 | BitAgent-Bounty-8B | Bittensor | Apache-2.0 | 46.23 | 81.60 | 93.12 | 62.38 | 75.00 | 97.48 | 16.52 |
| 37 | Arch-Agent-32B | katanemo | katanemo-research | 45.37 | 88.92 | 80.68 | 54.25 | 64.50 | 82.15 | 9.44 |
| 39 | Qwen3-8B (FC) | Qwen | apache-2.0 | 42.57 | 87.58 | 80.53 | 41.75 | 50.50 | 79.07 | 51.36 |
| 40 | ToolACE-2-8B (FC) | Huawei Noah & USTC | Apache-2.0 | 42.44 | 87.10 | 77.42 | 38.38 | 49.00 | 90.79 | 15.95 |
| 41 | Qwen3-30B-A3B-Instruct-2507 (FC) | Qwen | apache-2.0 | 41.39 | 85.77 | 77.94 | 30.00 | 43.50 | 79.90 | 5.95 |
| 42 | xLAM-2-3b-fc-r (FC) | Salesforce | cc-by-nc-4.0 | 41.22 | 82.96 | 62.92 | 58.38 | 71.50 | 63.45 | 3.8 |
| 43 | Qwen3-14B (FC) | Qwen | apache-2.0 | 41.03 | 84.94 | 80.01 | 34.75 | 39.00 | 81.94 | 4.5 |
| 44 | Qwen3-8B (Prompt) | Qwen | apache-2.0 | 40.43 | 88.56 | 80.09 | 33.38 | 41.50 | 82.27 | 54.17 |
| 47 | Qwen3-14B (Prompt) | Qwen | apache-2.0 | 37.77 | 89.46 | 79.35 | 26.13 | 16.50 | 87.18 | 1.2 |
| 50 | Llama-4-Maverick-17B-128E-Instruct-FP8 (FC) | Meta | Meta Llama 4 Community | 37.29 | 88.65 | 73.65 | 20.25 | 27.00 | 55.97 | 18.43 |
| 53 | Qwen3-30B-A3B-Instruct-2507 (Prompt) | Qwen | apache-2.0 | 36.70 | 88.92 | 78.39 | 23.50 | 33.00 | 74.85 | 1.24 |
| 54 | Qwen3-4B-Instruct-2507 (FC) | Qwen | apache-2.0 | 35.68 | 87.88 | 76.39 | 22.12 | 26.50 | 84.93 | 7.61 |
| 55 | Qwen3-4B-Instruct-2507 (Prompt) | Qwen | apache-2.0 | 35.52 | 86.44 | 74.69 | 20.50 | 24.50 | 75.87 | 44.7 |
| 56 | Arch-Agent-3B | katanemo | katanemo-research | 35.36 | 86.67 | 72.91 | 34.88 | 42.00 | 74.67 | 3.56 |
| 60 | Arch-Agent-1.5B | katanemo | katanemo-research | 32.14 | 82.67 | 67.73 | 26.62 | 35.50 | 74.83 | 2.38 |
| 61 | Command R7B (FC) | Cohere | cc-by-nc-4.0 | 32.07 | 80.96 | 69.06 | 8.25 | 12.00 | 81.65 | 1.38 |
| 62 | Llama-3.3-70B-Instruct (FC) | Meta | Meta Llama 3 Community | 31.90 | 88.02 | 76.61 | 21.50 | 26.00 | 53.53 | 26.11 |
| 64 | Hammer2.1-7b (FC) | MadeAgents | cc-by-nc-4.0 | 31.67 | 85.50 | 69.50 | 23.87 | 24.00 | 90.12 | 5.77 |
| 65 | xLAM-2-1b-fc-r (FC) | Salesforce | cc-by-nc-4.0 | 30.44 | 69.04 | 55.14 | 36.00 | 45.50 | 64.47 | 2.84 |
| 66 | Gemma-3-12b-it (Prompt) | Google | gemma-terms-of-use | 30.43 | 79.44 | 74.24 | 5.75 | 6.50 | 70.29 | 11.1 |
| 68 | Hammer2.1-3b (FC) | MadeAgents | qwen-research | 29.71 | 84.96 | 70.54 | 16.50 | 22.00 | 86.12 | 11.24 |
| 69 | Gemma-3-27b-it (Prompt) | Google | gemma-terms-of-use | 29.47 | 87.17 | 74.54 | 10.75 | 16.50 | 73.67 | 10.88 |
| 70 | Phi-4 (Prompt) | Microsoft | MIT | 28.79 | 69.56 | 60.70 | 3.88 | 9.00 | 87.55 | 9.49 |
| 71 | Qwen3-1.7B (FC) | Qwen | apache-2.0 | 28.41 | 82.92 | 74.61 | 11.00 | 15.00 | 76.54 | 5.12 |
| 72 | Llama-4-Scout-17B-16E-Instruct (FC) | Meta | Meta Llama 4 Community | 28.13 | 89.38 | 74.69 | 9.00 | 12.00 | 44.92 | 17.86 |
| 74 | CoALM-70B | UIUC + Oumi | Meta Llama 3 Community | 27.99 | 83.44 | 67.28 | 10.62 | 11.00 | 85.65 | 16.22 |
| 75 | Hammer2.1-1.5b (FC) | MadeAgents | cc-by-nc-4.0 | 27.88 | 82.98 | 69.50 | 15.62 | 20.00 | 79.40 | 6.28 |
| 81 | Granite-3.1-8B-Instruct (FC) | IBM | Apache-2.0 | 27.10 | 78.33 | 60.33 | 7.50 | 11.50 | 79.98 | 13.23 |
| 82 | Falcon3-10B-Instruct (FC) | TII UAE | falcon-llm-license | 27.01 | 85.00 | 75.43 | 6.50 | 6.50 | 32.09 | 69.27 |
| 83 | Granite-3.2-8B-Instruct (FC) | IBM | Apache-2.0 | 26.87 | 79.77 | 60.33 | 7.38 | 9.50 | 80.53 | 36.13 |
| 84 | CoALM-8B | UIUC + Oumi | Meta Llama 3 Community | 26.81 | 84.87 | 66.77 | 8.00 | 10.00 | 86.90 | 20.36 |
| 85 | Llama-3.1-8B-Instruct (Prompt) | Meta | Meta Llama 3 Community | 25.83 | 84.00 | 70.76 | 11.12 | 13.00 | 42.70 | 5.6 |
| 86 | MiniCPM3-4B-FC (FC) | openbmb | Apache-2.0 | 25.55 | 81.75 | 65.21 | 3.88 | 6.50 | 72.84 | 118.62 |
| 91 | Falcon3-7B-Instruct (FC) | TII UAE | falcon-llm-license | 24.03 | 82.69 | 68.32 | 5.00 | 7.00 | 31.99 | 93.11 |
| 92 | Qwen3-0.6B (FC) | Qwen | apache-2.0 | 23.93 | 71.79 | 56.62 | 3.62 | 5.50 | 80.84 | 0.68 |
| 93 | Granite-20b-FunctionCalling (FC) | IBM | Apache-2.0 | 23.23 | 82.35 | 58.70 | 5.38 | 9.00 | 75.13 | 3.2 |
| 94 | Qwen3-0.6B (Prompt) | Qwen | apache-2.0 | 22.38 | 70.00 | 49.37 | 1.38 | 1.50 | 82.50 | 3.1 |
| 96 | RZN-T (Prompt) | Phronetic AI | apache-2.0 | 22.25 | 67.94 | 49.74 | 2.88 | 4.50 | 82.41 | 12.32 |
| 97 | MiniCPM3-4B (Prompt) | openbmb | Apache-2.0 | 22.08 | 70.54 | 43.15 | 3.50 | 4.50 | 73.71 | 31.18 |
| 98 | Llama-3.2-3B-Instruct (FC) | Meta | Meta Llama 3 Community | 21.95 | 82.67 | 58.33 | 4.00 | 5.00 | 52.06 | 6.1 |
| 99 | Bielik-11B-v2.3-Instruct (Prompt) | SpeakLeash & ACK Cyfronet AGH | Apache 2.0 | 21.90 | 81.50 | 67.80 | 2.62 | 4.50 | 36.01 | 23.75 |
| 100 | Hammer2.1-0.5b (FC) | MadeAgents | cc-by-nc-4.0 | 21.22 | 65.98 | 54.63 | 2.88 | 4.50 | 80.79 | 2.79 |
| 101 | Gemma-3-4b-it (Prompt) | Google | gemma-terms-of-use | 19.62 | 61.12 | 60.84 | 0.38 | 0.50 | 53.94 | 4.69 |
| 103 | Granite-4.0-350m (FC) | IBM | Apache-2.0 | 18.98 | 67.92 | 46.11 | 2.50 | 5.00 | 60.84 | 1.74 |
| 104 | Falcon3-3B-Instruct (FC) | TII UAE | falcon-llm-license | 16.25 | 54.62 | 54.48 | 1.00 | 1.50 | 32.92 | 38.52 |
| 105 | Ministral-8B-Instruct-2410 (FC) | Mistral AI | Mistral AI Research License | 11.10 | 0.00 | 0.00 | 0.00 | 0.00 | 100.00 | 82.07 |
| 106 | Falcon3-1B-Instruct (FC) | TII UAE | falcon-llm-license | 11.08 | 9.02 | 2.89 | 0.00 | 0.00 | 87.30 | 5.23 |
| 107 | Llama-3.2-1B-Instruct (FC) | Meta | Meta Llama 3 Community | 10.82 | 38.38 | 11.77 | 0.00 | 0.00 | 51.57 | 3.21 |
| 108 | Llama-3.1-Nemotron-Ultra-253B-v1 (FC) | NVIDIA | nvidia-open-model-license | 10.00 | 0.00 | 0.00 | 0.00 | 0.00 | 100.00 | 1.42 |
| 109 | Gemma-3-1b-it (Prompt) | Google | gemma-terms-of-use | 7.17 | 20.21 | 11.84 | 0.00 | 0.00 | 33.18 | 3.98 |

Proprietary reference rows from the same file [Source](https://gorilla.cs.berkeley.edu/data_overall.csv):

| Rank | Model (mode) | Overall % | Non-live AST % | Live % | Multi-turn % | Multi-turn base % | Irrelevance detection % | Latency mean (s) |
|---|---|---|---|---|---|---|---|---|
| 1 | Claude-Opus-4-5-20251101 (FC) | 77.47 | 88.58 | 79.79 | 68.38 | 81.00 | 84.72 | 4.38 |
| 6 | Claude-Haiku-4-5-20251001 (FC) | 68.70 | 86.50 | 78.68 | 53.62 | 63.50 | 85.11 | 1.68 |
| 15 | Gemini-2.5-Flash (FC) | 56.24 | 84.96 | 74.39 | 36.25 | 41.50 | 93.67 | 2.99 |
| 16 | GPT-5.2-2025-12-11 (FC) | 55.87 | 81.85 | 70.39 | 28.12 | 36.50 | 79.42 | 2.23 |
| 20 | GPT-4.1-2025-04-14 (FC) | 53.96 | 82.79 | 69.95 | 38.88 | 47.50 | 86.52 | 1.63 |
| 26 | Gemini-2.5-Flash (Prompt) | 50.90 | 88.08 | 78.16 | 16.75 | 14.50 | 91.09 | 3.18 |
| 27 | GPT-4.1-mini-2025-04-14 (FC) | 50.45 | 83.83 | 68.84 | 34.13 | 43.50 | 81.69 | 1.32 |
| 38 | GPT-5.2-2025-12-11 (Prompt) | 45.27 | 78.29 | 67.14 | 43.75 | 54.50 | 87.26 | 4.21 |
| 45 | GPT-4.1-2025-04-14 (Prompt) | 39.38 | 88.69 | 78.90 | 9.75 | 10.50 | 83.99 | 1.2 |
| 67 | GPT-4.1-mini-2025-04-14 (Prompt) | 29.73 | 84.60 | 74.76 | 2.50 | 1.50 | 73.88 | 1.36 |
| 87 | Claude-Haiku-4-5-20251001 (Prompt) | 25.26 | 55.42 | 52.48 | 1.75 | 1.50 | 95.29 | 3.75 |

What the board shows for self-hostable sizes:

- Multi-turn accuracy collapses in small general models: Gemma-3-27b-it 10.75%, Gemma-3-12b-it 5.75%, Phi-4 3.88% and Mistral-small-2506 (FC) 11.50%, against 47.87% for Qwen3-32B (FC) and 41.75% for Qwen3-8B (FC) [Source](https://gorilla.cs.berkeley.edu/data_overall.csv).
- Native function calling matters more than model size for some families: GPT-4.1 scores 53.96% in FC mode and 39.38% in prompt mode, and Claude Haiku 4.5 scores 68.70% in FC mode and 25.26% in prompt mode [Source](https://gorilla.cs.berkeley.edu/data_overall.csv).

#### 2.2 BFCL results for 2026 open models (not on the official board)

| Source | Run by | Scope | Results |
|---|---|---|---|
| Model card for `edama-petit-0.1-31b-a3b` (December 2026) | Third Intelligence (a model vendor; the table compares its own model with others, all run on one B200 with vLLM, thinking on) | BFCL v4 without the agentic categories, so the maximum possible overall score is 60, not 100 | gemma-4-31B-it 43.2; Qwen3.6-27B 42.9; Qwen3.6-35B-A3B 41.5; Qwen3-30B-A3B-Thinking 40.7; Qwen4-35B-A3B 40.4; Nemotron-3-Nano-30B-A3B 40.0; Nemotron-3.5-Lightning 39.9; gemma-4-26B-A4B-it 38.4; Muse-Glimmer-30B 34.5 [Source](https://huggingface.co/third-intelligence/edama-petit-0.1-31b-a3b) |
| Andrea Zonca blog, 2026-12-15 | Independent individual | Gemma 4 12B, selected BFCL categories, two quantised builds | llama.cpp Q4_K_M: non-live AST 75.65, irrelevance 72.92, multi-turn base 72.00. vLLM w4a16: 80.58, 76.25, 72.50 [Source](https://www.zonca.dev/posts/2026-12-15-gemma4-12b-bfcl-tool-calling) |
| Sarvam-105B-1711 model card and launch blog, 2026-11-22 | Sarvam (model vendor; all models run by Sarvam in one harness, thinking on, temperature 1.0, mean of 4 samples, open models served with vLLM, API models at reasoning effort high) | BFCL v4 overall with the official grader; 3 `live_multiple` samples excluded | Qwen3.8 27B (xhigh) 71.6; Gemma 4 31B 68.8; Gemini 3.5 Flash-Lite (high) 67.8; Sarvam-105B-1711 62.4 (NVFP4 build 62.7); GPT-6 Luna (high) 60.0; Nemotron 3 Super 55.4; Mistral Small 4 55.0 [Source](https://huggingface.co/sarvamai/sarvam-105b-1711) [Source](https://www.sarvam.ai/blogs/sarvam-105b-1711) |
| llm-stats.com aggregation | Self-reported by model vendors; BFCL version and settings not stated | "BFCL" score, 0–1 | LFM3-1.7B 0.714; Qwen3.5-27B 0.685; Qwen3.5-35B-A3B 0.673; Qwen3.5-9B 0.661; Granite 4.2 30B 0.614; LFM2.5-2.6B 0.569; Granite 4.2 8B 0.524; Qwen3.5-4B 0.503 [Source](https://llm-stats.com/benchmarks/bfcl) |
| OINF model pages (data CC BY 4.0), quality runs of 24–27 November 2026 | Softcery, a voice-AI consultancy (record in Section 4.9) | `bfcl-eval 2026.3.23`, 1,014 items in 7 categories, "not the published overall score"; graded by rules; one run per quantisation; BF16 weights | Thinking off: Gemma 4 26B-A4B 75.6 ± 2.4; Qwen3.8 27B 75.6 ± 2.5; Gemma 4 E4B 66.9 ± 2.1. Thinking on: 78.3 ± 2.4; 75.2 ± 2.5; 73.7 ± 2.3. Other builds on the index table, thinking off: Qwen4 35B-A3B 68–70; Nemotron 3.5 Lightning 62–64 [Source](https://oinf.org/llms/gemma-4-26b-a4b-vs-qwen3-8-27b) [Source](https://oinf.org/llms/gemma-4-e4b) [Source](https://oinf.org/llms) |
| Softcery article, 2026-11-24 (an earlier OINF quality run) | Same | Same harness; thinking off; 4-bit builds unless marked. Gemma 4 26B-A4B was scored on the full set of 1,640 items and Qwen3.6 27B on a sample of 210 items (77.5 ± 4.1); the article says a 210-item sample has an interval of 4–5 points | Qwen3.6 27B 78; Gemma 4 31B 76; Qwen3.8 27B 75; Qwen3.6 35B-A3B 70; Ornith 1.5 35B-A3B 69; Gemma 4 12B 64 (66 at BF16); Gemma 4 26B-A4B 64; Nemotron 3 Nano 30B-A3B 57; Nemotron 3.5 Lightning 57; Gemma 4 E4B 51 (54 at BF16). The Gemma 4 26B-A4B and E4B values conflict with the later index pages (74 and 64 for the same 4-bit builds) [Source](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090) |
| NVIDIA Nemotron 3.5 Bolt E4B report, 2026-10-23 | NVIDIA (vendor; its own model, a post-trained Gemma 4 E4B, against three peers; "All results BF16" and "reasoning mode varies by benchmark") | BFCL-v3 average accuracy; Tau2-Bench average accuracy; ToolSandbox; When2Call-MT (NVIDIA's own test, not yet released) | In the order Bolt E4B / Nemotron 3 Nano 4B / Qwen 3.5 4B / Gemma 4 E4B. BFCL-v3: 68.5 / 61.1 / 70.9 / 66.4. Tau2-Bench: 55.1 / 29.2 / 75.1 / 38.5. ToolSandbox: 68.8 / 57.9 / 69.5 / 65.4. When2Call-MT: 63.4 / 27.7 / 37.8 / 62.9 [Source](https://research.nvidia.com/labs/nemotron/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB) |
| CArouter blog, 2026-10-27 | CArouter, a hosting vendor that serves Qwen3.6 35B-A3B | 500 requests from BFCL; both models at 4 bits on one DGX Spark | Nemotron 3.5 Bolt E4B 84% with reasoning and 82% without; Qwen3.6 35B-A3B 81%. Of the 160 requests that no tool fits, Bolt called none 154 times and Qwen 135 times [Source](https://carouter.ai/blog/nemotron-3-5-bolt-e4b-vs-qwen3-6-35b-a3b-on-a-dgx-spark) |

The self-reported figures are not comparable with the official V4 overall score: a 1.7B model at 0.714 would rank fifth on the official board, above GPT-5.2 [Source](https://llm-stats.com/benchmarks/bfcl) [Source](https://gorilla.cs.berkeley.edu/data_overall.csv).

#### 2.3 τ²-bench and τ³ banking — official leaderboard (text)

| Field | Value |
|---|---|
| Who runs it | Sierra, a vendor of customer-service agents. Most rows are run by Sierra; some are submitted by model vendors [Source](https://sierra-tau-bench-public.s3.us-west-2.amazonaws.com/submissions/manifest.json). |
| What it measures | An agent with tools and a policy document serves a simulated user in airline, retail and telecom domains. The score is pass^k: the share of tasks solved in all of k trials. Standard rows use τ²-bench v1.0.1, a GPT-5.2 (low reasoning) user simulator and 4 trials. The banking set (τ³) adds knowledge retrieval [Source](https://sierra-tau-bench-public.s3.us-west-2.amazonaws.com/submissions/manifest.json). |
| Snapshot | Submission files read 2026-12-25 [Source](https://taubench.com/leaderboard?benchmark=core). |
| Open? | Code and tasks are in the tau2-bench repository; the submission guide describes how to run and submit [Source](https://github.com/sierra-research/tau2-bench/blob/main/docs/leaderboard-submission.md). |

Pass^1 in % [Source](https://sierra-tau-bench-public.s3.us-west-2.amazonaws.com/submissions/manifest.json):

| Model | Open weights | Reasoning | Airline | Retail | Telecom | Mean of three | Banking | Submitted | Notes |
|---|---|---|---|---|---|---|---|---|---|
| Qwen3.5-397B-A17B | yes (Apache 2.0) | on | 81.5 | 84.43 | 97.81 | 87.91 | 9.79 | 2026-03-02 | v1.0.1 |
| Gemini 3.0 Pro | no | – | 73.0 | 85.3 | 98.0 | 85.43 | – | 2025-11-18 | legacy v0.1.3 |
| Claude Opus 4.5 | no | high | 84.0 | 79.61 | 92.32 | 85.31 | 24.74 | 2026-02-26 | v1.0.1 |
| GPT-5.2 | no | high | 83.0 | 81.58 | 89.69 | 84.76 | 32.22 | 2026-02-26 | v1.0.1 |
| Gemini 3 Flash | no | high | 82.5 | 76.75 | 91.23 | 83.49 | 27.32 | 2026-03-02 | v1.0.1 |
| GLM-5 | yes (MIT) | on | 82.5 | 73.68 | 86.84 | 81.01 | 9.79 | 2026-03-02 | v1.0.1 |
| DeepSeek-V3.2 | yes (MIT) | – | 63.8 | 81.1 | 96.2 | 80.37 | – | 2025-12-01 | legacy, self-submitted |
| Nemotron-Orchestrator-8B | yes | – | 56.0 | 84.2 | 88.6 | 76.27 | – | 2025-12-18 | legacy, custom orchestration, self-submitted |
| Claude Sonnet 4.5 | no | on | 72.0 | 72.37 | 84.87 | 76.41 | 25.26 | 2026-02-26 | v1.0.1 |
| Kimi-k2 | yes (Modified MIT) | – | 56.5 | 70.6 | 65.8 | 64.3 | – | 2025-07-28 | legacy, self-submitted |
| GPT-5.2 | no | none | 52.5 | 75.0 | 57.24 | 61.58 | 12.63 | 2026-02-26 | v1.0.1 |
| GPT-4.1 | no | – | 56.0 | 74.0 | 34.0 | 54.67 | – | 2025-06-09 | legacy |
| GPT-4.1-mini | no | – | 48.7 | 61.4 | 48.9 | 53.0 | – | 2025-06-09 | legacy |

- The standard board has no row for Gemma, Llama, Mistral, gpt-oss, Phi, Granite, LFM, Sarvam, or any dense Qwen model at or below 32B [Source](https://sierra-tau-bench-public.s3.us-west-2.amazonaws.com/submissions/manifest.json).
- Turning reasoning off costs GPT-5.2 about 23 points on the three-domain mean (84.76 to 61.58) and 32 points on telecom [Source](https://sierra-tau-bench-public.s3.us-west-2.amazonaws.com/submissions/manifest.json).
- Banking (τ³) pass^1: Qwen 3.8 Max 55.15 (proprietary), Claude Opus 5 48.71, GPT-5.6-sol 46.91, Kimi K3 37.11 (open weights), GLM-5.2 37.11 (open weights), GLM-5 9.79 [Source](https://taubench.com/leaderboard?benchmark=core).

#### 2.4 τ²-Bench Telecom, τ³ Banking and IFBench as run by Artificial Analysis

| Field | Value |
|---|---|
| Who runs it | Artificial Analysis, an independent benchmarking company that sells data subscriptions and enterprise reports; no model or hosting business was identified [Source](https://artificialanalysis.ai/methodology/intelligence-benchmarking). |
| What it measures | Its own runs of τ²-Bench Telecom (tool-using customer-service agent), τ³ Banking and IFBench (instruction following), per model and per reasoning setting. The model pages mark τ²-Bench Telecom as a legacy evaluation that is no longer in the current Intelligence Index [Source](https://artificialanalysis.ai/models/qwen3-6-27b). |
| Snapshot | Model pages read 2026-12-25 [Source](https://artificialanalysis.ai/leaderboards/models). |
| Open? | The underlying benchmarks are open (τ²-bench repository). Artificial Analysis' harness and prompts are not published as code [Source](https://artificialanalysis.ai/methodology/intelligence-benchmarking). |

"Non-reasoning" is the setting a voice agent would normally use. A dash means Artificial Analysis shows no value.

| Model (variant) | Licence | Released | Params (B) | τ²-Bench Telecom % | τ³ Banking % | IFBench % | Source |
|---|---|---|---|---|---|---|---|
| Gemma 4 31B (Non-reasoning) | Apache 2.0 | 2026-04-02 | 30.7 | 65.5 | 8.9 | 53.5 | [Source](https://artificialanalysis.ai/models/gemma-4-31b) |
| Gemma 4 31B (Reasoning) | Apache 2.0 | 2026-04-02 | 30.7 | 59.9 | 14.8 | 75.6 | [Source](https://artificialanalysis.ai/models/gemma-4-31b) |
| Gemma 4 26B A4B (Non-reasoning) | Apache 2.0 | 2026-04-02 | 25.2 | 40.4 | – | 45.4 | [Source](https://artificialanalysis.ai/models/gemma-4-26b-a4b) |
| Gemma 4 26B A4B (Reasoning) | Apache 2.0 | 2026-04-02 | 25.2 | 43.6 | 12.0 | 72.4 | [Source](https://artificialanalysis.ai/models/gemma-4-26b-a4b) |
| Gemma 4 12B (Non-reasoning) | Apache 2.0 | 2026-06-03 | 12.0 | 31.9 | – | 45.2 | [Source](https://artificialanalysis.ai/models/gemma-4-12b) |
| Gemma 4 12B (Reasoning) | Apache 2.0 | 2026-06-03 | 12.0 | 36.3 | – | 73.5 | [Source](https://artificialanalysis.ai/models/gemma-4-12b) |
| Gemma 4 E4B (Non-reasoning) | Apache 2.0 | 2026-04-03 | 8.0 | 26.0 | – | 40.5 | [Source](https://artificialanalysis.ai/models/gemma-4-e4b) |
| Gemma 4 E4B (Reasoning) | Apache 2.0 | 2026-04-03 | 8.0 | 20.8 | – | 44.2 | [Source](https://artificialanalysis.ai/models/gemma-4-e4b) |
| Gemma 4 E2B (Non-reasoning) | Apache 2.0 | 2026-04-02 | 5.1 | 22.2 | – | 33.6 | [Source](https://artificialanalysis.ai/models/gemma-4-e2b) |
| Gemma 4 E2B (Reasoning) | Apache 2.0 | 2026-04-02 | 5.1 | 20.8 | – | 38.0 | [Source](https://artificialanalysis.ai/models/gemma-4-e2b) |
| Gemma 3 27B Instruct | Gemma license | 2025-03-12 | 27.4 | 10.5 | 0.8 | 31.8 | [Source](https://artificialanalysis.ai/models/gemma-3-27b) |
| Qwen3.8 27B (Non-reasoning) | Apache 2.0 | 2026-08-14 | 27.0 | – | 20.0 | – | [Source](https://artificialanalysis.ai/models/qwen3-8-27b) |
| Qwen3.8 27B (Low) | Apache 2.0 | 2026-08-14 | 27.0 | – | 32.2 | – | [Source](https://artificialanalysis.ai/models/qwen3-8-27b) |
| Qwen3.8 27B (Medium) | Apache 2.0 | 2026-08-14 | 27.0 | – | 47.4 | – | [Source](https://artificialanalysis.ai/models/qwen3-8-27b) |
| Qwen3.8 27B (Xhigh) | Apache 2.0 | 2026-08-14 | 27.0 | – | 48.0 | – | [Source](https://artificialanalysis.ai/models/qwen3-8-27b) |
| Qwen3.6 27B (Non-reasoning) | Apache 2.0 | 2026-04-22 | 27.8 | 93.6 | 9.3 | 45.7 | [Source](https://artificialanalysis.ai/models/qwen3-6-27b) |
| Qwen3.6 27B (Reasoning) | Apache 2.0 | 2026-04-22 | 27.8 | 94.2 | 16.7 | 67.6 | [Source](https://artificialanalysis.ai/models/qwen3-6-27b) |
| Qwen3.6 35B A3B (Non-reasoning) | Apache 2.0 | 2026-04-16 | 36.0 | 85.1 | 5.4 | 36.2 | [Source](https://artificialanalysis.ai/models/qwen3-6-35b-a3b) |
| Qwen3.6 35B A3B (Reasoning) | Apache 2.0 | 2026-04-16 | 36.0 | 95.3 | 9.3 | 64.4 | [Source](https://artificialanalysis.ai/models/qwen3-6-35b-a3b) |
| Qwen3.5 27B (Non-reasoning) | Apache 2.0 | 2026-02-24 | 27.8 | 87.1 | – | 46.9 | [Source](https://artificialanalysis.ai/models/qwen3-5-27b) |
| Qwen3.5 27B (Reasoning) | Apache 2.0 | 2026-02-24 | 27.8 | 93.9 | – | 75.6 | [Source](https://artificialanalysis.ai/models/qwen3-5-27b) |
| Qwen3.5 35B A3B (Non-reasoning) | Apache 2.0 | 2026-02-24 | 36.0 | 86.3 | 4.9 | 44.5 | [Source](https://artificialanalysis.ai/models/qwen3-5-35b-a3b) |
| Qwen3.5 35B A3B (Reasoning) | Apache 2.0 | 2026-02-24 | 36.0 | 89.2 | – | 72.5 | [Source](https://artificialanalysis.ai/models/qwen3-5-35b-a3b) |
| Qwen3.5 9B (Non-reasoning) | Apache 2.0 | 2026-03-02 | 9.7 | 85.1 | – | 37.8 | [Source](https://artificialanalysis.ai/models/qwen3-5-9b) |
| Qwen3.5 9B (Reasoning) | Apache 2.0 | 2026-03-02 | 9.7 | 86.8 | 7.0 | 66.7 | [Source](https://artificialanalysis.ai/models/qwen3-5-9b) |
| Qwen3.5 4B (Non-reasoning) | Apache 2.0 | 2026-03-02 | 4.7 | 87.7 | 4.3 | 33.3 | [Source](https://artificialanalysis.ai/models/qwen3-5-4b) |
| Qwen3.5 4B (Reasoning) | Apache 2.0 | 2026-03-02 | 4.7 | 92.1 | 6.8 | 52.0 | [Source](https://artificialanalysis.ai/models/qwen3-5-4b) |
| Qwen3.5 2B (Non-reasoning) | Apache 2.0 | 2026-03-02 | 2.3 | 81.6 | – | 29.1 | [Source](https://artificialanalysis.ai/models/qwen3-5-2b) |
| Qwen3.5 2B (Reasoning) | Apache 2.0 | 2026-03-02 | 2.3 | 69.0 | – | 31.5 | [Source](https://artificialanalysis.ai/models/qwen3-5-2b) |
| Qwen3.5 0.8B (Non-reasoning) | Apache 2.0 | 2026-03-02 | 0.9 | 65.2 | – | 21.6 | [Source](https://artificialanalysis.ai/models/qwen3-5-0-8b) |
| gpt-oss-120b (Low) | Apache 2.0 | 2025-08-05 | 117.0 | 45.0 | 2.9 | 58.3 | [Source](https://artificialanalysis.ai/models/gpt-oss-120b) |
| gpt-oss-120b (High) | Apache 2.0 | 2025-08-05 | 117.0 | 65.8 | 12.8 | 69.0 | [Source](https://artificialanalysis.ai/models/gpt-oss-120b) |
| gpt-oss-20b (Low) | Apache 2.0 | 2025-08-05 | 21.0 | 50.3 | – | 57.8 | [Source](https://artificialanalysis.ai/models/gpt-oss-20b) |
| gpt-oss-20b (High) | Apache 2.0 | 2025-08-05 | 21.0 | 60.2 | 7.0 | 65.1 | [Source](https://artificialanalysis.ai/models/gpt-oss-20b) |
| Llama 3.3 Instruct 70B | Llama 3.3 Community | 2024-12-06 | 70.0 | 26.6 | – | 47.1 | [Source](https://artificialanalysis.ai/models/llama-3-3-instruct-70b) |
| Llama 4 Scout | Llama 4 Community | 2025-04-05 | 109.0 | 15.5 | 3.3 | 39.5 | [Source](https://artificialanalysis.ai/models/llama-4-scout) |
| Mistral Small 4 (Non-reasoning) | Apache 2.0 | 2026-03-16 | 119.0 | 18.4 | – | 32.8 | [Source](https://artificialanalysis.ai/models/mistral-small-4) |
| Mistral Small 4 (Reasoning) | Apache 2.0 | 2026-03-16 | 119.0 | 41.2 | 4.9 | 48.2 | [Source](https://artificialanalysis.ai/models/mistral-small-4) |
| Ministral 3 14B | Apache 2.0 | 2025-12-02 | 14.0 | 27.2 | 6.6 | 32.0 | [Source](https://artificialanalysis.ai/models/ministral-3-14b) |
| Ministral 3 8B | Apache 2.0 | 2025-12-02 | 8.0 | 26.6 | 3.7 | 29.1 | [Source](https://artificialanalysis.ai/models/ministral-3-8b) |
| Ministral 3 3B | Apache 2.0 | 2025-12-02 | 3.0 | 24.9 | 4.7 | 26.8 | [Source](https://artificialanalysis.ai/models/ministral-3-3b) |
| Magistral Small 1.2 | Apache 2.0 | 2025-09-17 | 24.0 | 27.8 | 4.5 | 44.4 | [Source](https://artificialanalysis.ai/models/magistral-small-2509) |
| NVIDIA Nemotron 3 Nano 30B A3B (Non-reasoning) | NVIDIA Nemotron Open Model License | 2025-12-15 | 31.6 | 25.4 | – | 37.5 | [Source](https://artificialanalysis.ai/models/nvidia-nemotron-3-nano-30b-a3b) |
| NVIDIA Nemotron 3 Nano 30B A3B (Reasoning) | NVIDIA Nemotron Open Model License | 2025-12-15 | 31.6 | 40.9 | 6.0 | 71.1 | [Source](https://artificialanalysis.ai/models/nvidia-nemotron-3-nano-30b-a3b) |
| NVIDIA Nemotron 3 Nano 4B | NVIDIA Nemotron Open Model License | 2026-03-16 | 4.0 | 28.1 | – | 58.2 | [Source](https://artificialanalysis.ai/models/nvidia-nemotron-3-nano-4b) |
| Nemotron 3.5 Lightning | OpenMDW-1.1 | 2026-08-11 | 31.6 | – | 8.9 | – | [Source](https://artificialanalysis.ai/models/nemotron-3-5-lightning) |
| Nemotron 3 Ultra 550B A55B (Reasoning) | OpenMDW | 2026-06-04 | 550.0 | 83.3 | 14.2 | 81.4 | [Source](https://artificialanalysis.ai/leaderboards/models) |
| Phi-4 | MIT | 2024-12-12 | 14.0 | 0.0 | – | 23.5 | [Source](https://artificialanalysis.ai/models/phi-4) |
| Phi-4 Mini Instruct | MIT | 2025-02-26 | 3.8 | 8.2 | – | 21.1 | [Source](https://artificialanalysis.ai/models/phi-4-mini) |
| Granite 4.2 30B | Apache 2.0 | 2026-08-25 | 30.0 | – | 14.4 | – | [Source](https://artificialanalysis.ai/models/granite-4-2-30b) |
| Granite 4.2 8B | Apache 2.0 | 2026-08-25 | 8.0 | – | 7.6 | – | [Source](https://artificialanalysis.ai/models/granite-4-2-8b) |
| Granite 4.0 H Small | Apache 2.0 | 2025-09-22 | 32.0 | 17.3 | – | 31.5 | [Source](https://artificialanalysis.ai/models/granite-4-0-h-small) |
| LFM2.5-1.2B-Instruct | LFM 1.0 | 2026-01-05 | 1.2 | 10.8 | – | 43.8 | [Source](https://artificialanalysis.ai/models/lfm2-5-1-2b-instruct) |
| LFM2.5-8B-A1B | LFM 1.0 | 2026-05-28 | 8.3 | 16.1 | – | 55.6 | [Source](https://artificialanalysis.ai/models/lfm2-5-8b-a1b) |
| Apriel-v1.6-15B-Thinker | MIT | 2025-11-25 | 15.0 | 69.3 | – | 69.1 | [Source](https://artificialanalysis.ai/models/apriel-v1-6-15b-thinker) |
| Sarvam 105B (High) | Apache 2.0 | 2026-03-06 | 106.0 | 46.8 | – | 34.4 | [Source](https://artificialanalysis.ai/models/sarvam-105b) |
| Sarvam 30B (High) | Apache 2.0 | 2026-03-06 | 32.2 | 34.5 | – | 26.5 | [Source](https://artificialanalysis.ai/models/sarvam-30b) |
| Sarvam M (Reasoning, Based on Mistral Small 3.1) | Apache 2.0 | 2025-05-23 | 23.6 | 0.0 | – | 31.8 | [Source](https://artificialanalysis.ai/models/sarvam-m) |
| Inkling 2 Small | Apache 2.0 | 2026-11-05 | 594.0 | – | 40.4 | – | [Source](https://artificialanalysis.ai/models/inkling-2-small) |
| GLM-4.7 (Non-reasoning) | MIT | 2025-12-22 | 357.0 | 94.2 | – | 54.6 | [Source](https://artificialanalysis.ai/models/glm-4-7) |
| GLM-4.7 (Reasoning) | MIT | 2025-12-22 | 357.0 | 95.9 | 12.2 | 67.9 | [Source](https://artificialanalysis.ai/models/glm-4-7) |
| GLM-5 (Non-reasoning) | MIT | 2026-02-11 | 744.0 | 97.4 | – | 55.2 | [Source](https://artificialanalysis.ai/models/glm-5) |
| GLM-5 (Reasoning) | MIT | 2026-02-11 | 744.0 | 98.2 | – | 72.3 | [Source](https://artificialanalysis.ai/models/glm-5) |
| GLM-5.2 (Non-reasoning) | MIT | 2026-06-16 | 753.0 | – | 16.7 | – | [Source](https://artificialanalysis.ai/models/glm-5-2) |
| GLM-5.2 (Max) | MIT | 2026-06-16 | 753.0 | 99.1 | 34.6 | 73.3 | [Source](https://artificialanalysis.ai/models/glm-5-2) |
| GLM-5.3 (Max) | GLM-5.3 License | 2026-08-18 | 753.0 | – | 50.3 | – | [Source](https://artificialanalysis.ai/models/glm-5-3) |
| GLM-5.3-Flash (Max) | MIT | 2026-08-26 | 320.0 | – | 47.2 | – | [Source](https://artificialanalysis.ai/models/glm-5-3-flash) |
| DeepSeek V4 Flash 0731 (Max) | MIT | 2026-07-31 | 284.0 | – | 39.4 | – | [Source](https://artificialanalysis.ai/models/deepseek-v4-flash) |
| DeepSeek V4 Pro 0813 (Max) | MIT | 2026-08-13 | 1600.0 | – | 39.6 | – | [Source](https://artificialanalysis.ai/models/deepseek-v4-pro) |
| Kimi K2.6 (Non-reasoning) | Modified MIT | 2026-04-20 | 1000.0 | 93.9 | – | 44.3 | [Source](https://artificialanalysis.ai/models/kimi-k2-6) |
| Kimi K2.6 (Reasoning) | Modified MIT | 2026-04-20 | 1000.0 | 95.9 | 23.3 | 76.0 | [Source](https://artificialanalysis.ai/models/kimi-k2-6) |
| Inkling (Xhigh) | Apache 2.0 | 2026-07-15 | 975.0 | – | 29.1 | – | [Source](https://artificialanalysis.ai/models/inkling) |

Reasoning on versus off, same model, τ²-Bench Telecom (from the table above): Qwen3.6 27B 94.2 versus 93.6; Qwen3.5 4B 92.1 versus 87.7; Kimi K2.6 95.9 versus 93.9; Gemma 4 31B 59.9 versus 65.5; Mistral Small 4 41.2 versus 18.4; Nemotron 3 Nano 30B 40.9 versus 25.4 [Source](https://artificialanalysis.ai/leaderboards/models).

#### 2.5 Other τ² runs on ~30B open models (thinking on)

| Source | Run by | Setting | Airline / Retail / Telecom (pass rate %) |
|---|---|---|---|
| `edama-petit` model card, December 2026 | Third Intelligence (model vendor), one harness for all models, B200, vLLM, thinking budget 32,768 | τ² | Muse-Glimmer-30B 70.0 / 86.8 / 98.2; Qwen3.6-27B 68.0 / 85.1 / 98.2; Qwen3.6-35B-A3B 70.0 / 84.2 / 98.2; Qwen4-35B-A3B 62.0 / 80.7 / 92.1; Nemotron-3.5-Lightning 64.0 / 79.8 / 82.5; gemma-4-31B-it 58.0 / 83.3 / 56.1; Nemotron-3-Nano-30B 50.0 / 75.4 / 34.2; gemma-4-26B-A4B-it 40.0 / 78.1 / 47.4 [Source](https://huggingface.co/third-intelligence/edama-petit-0.1-31b-a3b) |
| Sarvam-105B-1711 launch blog and model card, 2026-11-22 | Sarvam (model vendor), one harness for all models, thinking on, GPT-5.2 (low) user simulator, mean of 4 samples | τ² mean reward; the last figure in each entry is the share of tasks solved in all four attempts | Qwen3.8 27B (xhigh) 83.0 / 79.8 / 94.7, all-four 69.0; Sarvam-105B-1711 78.0 / 79.6 / 98.9, all-four 69.5; Gemini 3.5 Flash-Lite (high) 82.5 / 75.0 / 91.7, all-four 63.9; Gemma 4 31B 82.5 / 75.7 / 85.1, all-four 62.1; GPT-6 Luna (high) 76.0 / 75.7 / 80.9, all-four 54.4; Nemotron 3 Super 78.0 / 74.6 / 79.8, all-four 49.9; Mistral Small 4 41.5 / 71.3 / 53.1, all-four 25.5 [Source](https://www.sarvam.ai/blogs/sarvam-105b-1711) |
| Sarvam-105B model card, March 2026 | Sarvam (vendor), temperature 0.5 | τ² average | Sarvam-105B 68.3; GPT-OSS-120B 65.8; Qwen3-Next-80B-A3B-Thinking 55.0; GLM-4.5-Air 53.2 [Source](https://huggingface.co/sarvamai/sarvam-105b) |
| Sarvam-30B model card, March 2026 | Sarvam (vendor), temperature 0.5 | τ² average | GLM 4.7 Flash 79.5; Nemotron-3-Nano-30B 49.0; GPT-OSS-20B 48.7; Qwen3-30B-Thinking-2507 47.7; Sarvam-30B 45.7 [Source](https://huggingface.co/sarvamai/sarvam-30b) |

Conflict to note: Artificial Analysis gives Sarvam 105B 46.8% and Sarvam 30B 34.5% on τ²-Bench Telecom alone, while Sarvam's own cards give 68.3 and 45.7 as three-domain averages; the two are different aggregates and cannot be reconciled from the published data [Source](https://artificialanalysis.ai/models/sarvam-105b) [Source](https://huggingface.co/sarvamai/sarvam-105b).

Second conflict: Gemma 4 31B on the τ² telecom domain is 85.1 in Sarvam's run (thinking on) [Source](https://www.sarvam.ai/blogs/sarvam-105b-1711), 56.1 in Third Intelligence's run (thinking on) [Source](https://huggingface.co/third-intelligence/edama-petit-0.1-31b-a3b), and 59.9 (reasoning) and 65.5 (non-reasoning) in Artificial Analysis' runs [Source](https://artificialanalysis.ai/leaderboards/models). The harness, user simulator and token limits differ between the three, and none of the three published per-task logs that would explain a 29-point spread.

The same Sarvam table reports τ³ banking (all tools): Qwen3.8 27B (xhigh) 50.3; GPT-6 Luna (high) 37.4; Gemini 3.5 Flash-Lite (high) 23.7; Sarvam-105B-1711 19.8; Gemma 4 31B 18.6; Nemotron 3 Super 16.2; Mistral Small 4 3.6. It also reports IFBench, with strict accuracy at temperature 1.0 rather than the official loose accuracy at temperature 0: Sarvam-105B-1711 82.5; Qwen3.8 27B 79.6; Gemma 4 31B 77.8; Gemini 3.5 Flash-Lite 73.5; Nemotron 3 Super 70.9; GPT-6 Luna 57.3; Mistral Small 4 41.0 [Source](https://www.sarvam.ai/blogs/sarvam-105b-1711) [Source](https://huggingface.co/sarvamai/sarvam-105b-1711).

#### 2.6 MCP-oriented benchmarks

| Benchmark | Who runs it | What it measures | Snapshot | Open-weight results | Proprietary reference |
|---|---|---|---|---|---|
| MCP-Atlas | Scale AI (data-labelling and evaluation vendor) | 1,000 tasks over real MCP servers, pass rate; 500 tasks are public | Page dated 2026-12-22 | Inkling 2 Small (xhigh) 85.40; GLM 5.3 84.20; glm-5p1 75.6; kimi-k2p5 64.4; glm-4p7 58.1. The board also lists Qwen3.8-2.4T-A95B (xhigh) at 84.50; whether its weights are open was not verified | Gemini 4 Argon 90.70; Muse Spark 1.1 88.10; Claude Fable 5.1 87.20; claude-haiku-4-5 40.2 [Source](https://labs.scale.com/leaderboard/mcp_atlas) |
| MCP-Universe | Salesforce AI Research | Tasks on real MCP servers in six domains, overall success rate | Read 2026-12-25 | GLM-4.6 25.97; GLM-4.5 24.68; Qwen3-Coder-480B 22.94 | o4-mini 25.97; Claude 3.7 Sonnet 24.24; GPT-4.1 18.18 [Source](https://mcp-universe.github.io/) |
| MCPMark | Academic and LobeHub collaboration | 127 tasks on Notion, GitHub, filesystem, Postgres and Playwright; pass@1 | Verified board updated 2026-07-20 | kimi-k3-max 96.06; kimi-k2.7-code 81.89; kimi-k2.6 72.83; deepseek-v4-pro-max 71.65 | gpt-5.5-xhigh 92.91; claude-fable-5-max 86.61 [Source](https://mcpmark.ai/leaderboard/verified) |
| MCPMark (paper table) | Same | Same | Paper | gpt-oss-120b pass@1 4.72; glm-4.5 15.55; deepseek-v3.1 16.73 | – [Source](https://arxiv.org/abs/2509.24002) |
| MCP-Bench | Accenture | 28 MCP servers, 250 tools; overall score 0–1 from rule checks and an LLM judge | Repository table read 2026-12-25 | gpt-oss-120b 0.692; qwen3-235b-a22b-2507 0.678; glm-4.5 0.668; gpt-oss-20b 0.654; kimi-k2 0.629; qwen3-30b-a3b-instruct-2507 0.627; gemma-3-27b-it 0.582; llama-3-3-70b-instruct 0.558; mistral-small-2503 0.530; llama-3-1-8b-instruct 0.428 | gpt-5 0.749; o3 0.715; gemini-2.5-pro 0.690; gpt-4o-mini 0.557 [Source](https://github.com/Accenture/mcp-bench) |
| Toolathlon | Academic (HKUST-led) | 108 long-horizon tasks over 32 applications and 604 tools; success rate | Read 2026-12-25 | GLM 5.3 Flash (max) 78.4; Kimi K3 (max) 76.5; DeepSeek V4 Pro 0813 (max) 74.4; GLM 5.2 (max) 59.9; Kimi K2.6 58.0 | GPT-5.5 (xhigh) 73.5; Gemini 3.1 Pro (high) 61.1 [Source](https://toolathlon.xyz/docs/leaderboard) |

### Inferences

- For a self-hosted voice agent with reasoning off, the Qwen 3.5/3.6/3.8 line has the strongest tool-calling evidence at 27B and below: 93.6% on τ²-Bench Telecom for Qwen3.6 27B without reasoning, and Qwen3-family models are the only 8B–32B general models above 40% on BFCL multi-turn. Gemma 4 31B is weaker than the Qwen line on τ²-style telecom tasks in every run found (65.5%, 59.9%, 56.1% and 85.1%, against 93.6%–98.2% for Qwen3.6 27B and 94.7% for Qwen3.8 27B), even though it matches Qwen on the aiewf-eval voice benchmark. The two benchmark types measure different things: aiewf has short, simple tool calls inside a long conversation, while τ² needs long multi-step tool sequences under a policy.
- Reasoning helps weak tool callers far more than strong ones. Models that already score above 85% with reasoning off gain 0.6–4.4 points from reasoning; Mistral Small 4 and Nemotron 3 Nano roughly double. For voice, this means picking a model that is strong with reasoning off is better than adding a thinking budget to a weak one.
- Turning reasoning off costs instruction following far more than tool-call accuracy. On OINF the BFCL subset score of Qwen3.8 27B is 75.6 with thinking off and 75.2 with it on, while its IFBench score falls from 77.0 to 39.3; Gemma 4 26B-A4B shows 75.6 against 78.3 on BFCL and 43.0 against 77.0 on IFBench (Section 4.9). Artificial Analysis shows the same pattern on IFBench (53.5 against 75.6 for Gemma 4 31B, 45.7 against 67.6 for Qwen3.6 27B). A voice agent that runs with reasoning off should be expected to pick tools about as well as the reasoning configuration and to break detailed output constraints much more often.
- The official BFCL board is too stale to choose among 2026 models. It is still useful for one stable finding: models without trained native function calling (Gemma 3, Phi-4) fail multi-turn tool use almost completely.
- MCP benchmarks are currently a test of frontier-scale agents. The only small-model signal is MCP-Bench, where gpt-oss-20b and Qwen3-30B-A3B reach about 85% of GPT-5's score, and MCPMark, where gpt-oss-120b solves under 5% of tasks. A voice agent that needs many MCP tools should keep tool sets small or route complex tool work to a larger model.

### Gaps

- No official BFCL V4 row exists for Gemma 4, Qwen3.5/3.6/3.8/4, gpt-oss, Nemotron 3, Mistral Small 4, Granite 4, LFM or Sarvam. The partial and self-reported numbers above are not comparable with the official board.
- No official τ²-bench submission exists for any dense open model at or below 32B; all such numbers here are third-party runs.
- Artificial Analysis shows no τ²-Bench Telecom value for Qwen3.8 27B, Qwen4 35B A3B or GLM-5.3, and has deprecated the evaluation.
- The licences of the BFCL and τ²-bench repositories were not re-verified in this pass.
- Other MCP benchmarks (for example LiveMCPBench and MCP-RADAR) were not retrieved.
- Tool calling in Hindi or other Indic languages is covered only by small or vendor-run sets: Samvaad bench (338 examples, Sarvam) and the 24-item tool-calling task of the IndicLLMs leaderboard, both in Section 5, and VoiceAgentBench in Section 1.8. No independent large-scale benchmark was found.
- The Sarvam-105B-1711 comparison is vendor-run with thinking on for every model. Reasoning-off BFCL figures for Gemma 4 31B and Qwen3.8 27B exist only as OINF's 7-category subset, whose two snapshots disagree for the Gemma 4 builds, and no reasoning-off τ² figure for Qwen3.8 27B was found.

## 3. Speed of hosted open-weight inference (Artificial Analysis TTFT and output speed, per model and per provider)

### Takeaway

On Artificial Analysis' 1,000-token workload, the fastest hosts return the first token of an open-weight model in 0.16–0.35 s: gpt-oss-120b in 0.16 s at Baseten and 0.19 s at Cerebras (2,146 tokens/s), Qwen3.8 27B in 0.17 s at Nebius (379 tokens/s), Gemma 4 26B A4B in 0.26 s at Makora, and Gemma 4 31B in 0.32 s at CoreWeave. The same model is 7 to 53 times slower on its slowest listed host (Qwen3.8 27B: 0.17 s to 1.25 s; Gemma 4 31B: 0.32 s to 7.35 s; gpt-oss-120b: 0.16 s to 8.43 s), so hosted speed is a property of the host, not of the model. For Gemma 4 31B and Qwen3.8 27B, first-token time is 1.4 to 4.6 times higher with a 10,000-token prompt than with a 1,000-token prompt on 18 of 19 listed hosts. Voice-specific boards that replay a real agent turn report lower medians for Gemma 4 31B on voice-tuned hosts (126 ms and 204 ms) than any Artificial Analysis figure for it. Artificial Analysis shows no speed data for Gemma 4 12B, E4B or E2B, Qwen3.5 4B, LFM2.5, Nemotron 3 Nano 4B, Sarvam 30B or Sarvam-M. For Gemma 4 31B and Qwen3.8 27B, read the per-provider table in 3.2 and the voice-board cross-check in 3.4.

### Cited Findings

#### 3.1 Benchmark record: Artificial Analysis performance benchmarking

| Field | Value |
|---|---|
| Who runs it | Artificial Analysis, an independent benchmarking company. It publishes "Integrity Terms" with requirements for providers; no model or hosting business was identified [Source](https://artificialanalysis.ai/methodology/performance-benchmarking). |
| Version and snapshot | Methodology version 3.0.0, dated 3 November 2026. Provider pages and the model leaderboard were read on 2026-12-25; every value is an average over the previous 5 days [Source](https://artificialanalysis.ai/methodology/performance-benchmarking). |
| Workloads | Four: a single request of about 1,000 input tokens, one of about 10,000, one of about 100,000, and a multi-turn agentic task with tool calls. All are measured under concurrent load [Source](https://artificialanalysis.ai/methodology/performance-benchmarking). |
| Frequency and place | Every 6 hours, from Google Cloud Run in `us-central1`. The figures include network latency from that region [Source](https://artificialanalysis.ai/methodology/performance-benchmarking). |
| Aggregation | For each run, the median of each workload's samples; an endpoint's value for a workload is the average of its run medians over the past 5 days. The headline figure is the average of the workloads measured, each counted equally [Source](https://artificialanalysis.ai/methodology/performance-benchmarking). |
| Time to first token (TTFT) | Seconds from sending the request to the first token of the response. For reasoning models this is the first reasoning token [Source](https://artificialanalysis.ai/methodology/performance-benchmarking). |
| Time to first answer token | As TTFT but to the first answer token, so it includes reasoning time [Source](https://artificialanalysis.ai/methodology/performance-benchmarking). |
| Output speed | Output tokens, including reasoning tokens, divided by the request's full duration, so it includes TTFT. Failed requests count as a speed of 0 [Source](https://artificialanalysis.ai/methodology/performance-benchmarking). |
| Parameters | Temperature 0 for non-reasoning models and 0.6 for reasoning models; `top_p` 1 [Source](https://artificialanalysis.ai/methodology/performance-benchmarking). |
| Model-level figure | Taken from the model's "representative endpoint", usually the creator's own API; when there is none, the median across measured endpoints [Source](https://artificialanalysis.ai/methodology/performance-benchmarking). |
| Open? | The method is documented; the harness and prompts are not published as code, and the multi-turn tasks are drawn at random from Artificial Analysis' own evaluations. To run a comparable test yourself, an open load client such as the one in Spheron's benchmark repository (Section 4.4) measures TTFT and tokens/s against any OpenAI-compatible endpoint [Source](https://artificialanalysis.ai/methodology/performance-benchmarking) [Source](https://github.com/spheronai/gpu-benchmarks). |

Change that affects comparisons with older quotes: before version 3.0.0 the headline output speed was the median of the 10,000-token workload over 72 hours and tokens were counted with a fixed OpenAI tokeniser; it is now the average of all workloads over 5 days with tokens counted as each provider reports them [Source](https://artificialanalysis.ai/methodology/performance-benchmarking).

#### 3.2 Per-provider results

Each row is one hosted endpoint. Provider pages show each model's default variant, which for models with a reasoning mode is the reasoning variant; TTFT is still the time to the first token of any kind. Output speed is in tokens per second. Prices are as listed by Artificial Analysis. Rows are sorted by TTFT on the 1,000-token workload within each model; the slowest endpoints of three heavily hosted models are left out, as marked. Read 2026-12-25.

| Model | Provider (endpoint) | TTFT, 1k-token input (s) | TTFT, 10k-token input (s) | TTFT, multi-turn (s) | Output tok/s, 1k input | Output tok/s, multi-turn | Price in / out ($ per 1M) | Source |
|---|---|---|---|---|---|---|---|---|
| Gemma 4 31B | CoreWeave | 0.32 | 1.47 | 1.79 | 106 | 104 | 0.10 / 0.34 | [Source](https://artificialanalysis.ai/models/gemma-4-31b/providers) |
| Gemma 4 31B | Parasail | 0.49 | 1.20 | 0.92 | 61 | 62 | 0.15 / 0.40 | [Source](https://artificialanalysis.ai/models/gemma-4-31b/providers) |
| Gemma 4 31B | DeepInfra | 0.52 | 1.54 | 1.04 | 78 | 76 | 0.20 / 0.40 | [Source](https://artificialanalysis.ai/models/gemma-4-31b/providers) |
| Gemma 4 31B | Crusoe | 0.66 | 2.10 | 0.54 | 80 | 53 | 0.14 / 0.40 | [Source](https://artificialanalysis.ai/models/gemma-4-31b/providers) |
| Gemma 4 31B | SiliconFlow (FP8) | 0.72 | 3.08 | 2.39 | 66 | 51 | 0.75 / 1.00 | [Source](https://artificialanalysis.ai/models/gemma-4-31b/providers) |
| Gemma 4 31B | Modular (NVFP4) | 0.85 | 1.57 | 1.35 | 176 | 155 | 0.25 / 0.65 | [Source](https://artificialanalysis.ai/models/gemma-4-31b/providers) |
| Gemma 4 31B | Google (AI Studio) | 0.87 | 1.36 | 0.85 | 36 | 35 | 0.00 / 0.00 | [Source](https://artificialanalysis.ai/models/gemma-4-31b/providers) |
| Gemma 4 31B | SambaNova | 1.83 | 5.47 | 3.48 | 283 | 132 | 0.38 / 1.15 | [Source](https://artificialanalysis.ai/models/gemma-4-31b/providers) |
| Gemma 4 31B | FriendliAI | 7.35 | 10.58 | 6.03 | 117 | 128 | 0.14 / 0.40 | [Source](https://artificialanalysis.ai/models/gemma-4-31b/providers) |
| Gemma 4 26B A4B | Makora | 0.26 | 0.47 | 0.34 | 452 | 451 | 0.08 / 0.22 | [Source](https://artificialanalysis.ai/models/gemma-4-26b-a4b/providers) |
| Gemma 4 26B A4B | CoreWeave | 0.36 | 0.50 | 0.35 | 181 | 170 | 0.10 / 0.30 | [Source](https://artificialanalysis.ai/models/gemma-4-26b-a4b/providers) |
| Gemma 4 26B A4B | DeepInfra (FP8) | 0.40 | 0.72 | 0.49 | 84 | 83 | 0.07 / 0.34 | [Source](https://artificialanalysis.ai/models/gemma-4-26b-a4b/providers) |
| Gemma 4 26B A4B | Parasail | 0.50 | 0.94 | 0.65 | 160 | 166 | 0.13 / 0.40 | [Source](https://artificialanalysis.ai/models/gemma-4-26b-a4b/providers) |
| Gemma 4 26B A4B | Google (AI Studio) | 0.91 | 1.18 | 0.66 | 47 | 47 | 0.00 / 0.00 | [Source](https://artificialanalysis.ai/models/gemma-4-26b-a4b/providers) |
| Qwen3.8 27B | Nebius (FP4) | 0.17 | 0.42 | 0.32 | 379 | 432 | 0.45 / 3.00 | [Source](https://artificialanalysis.ai/models/qwen3-8-27b/providers) |
| Qwen3.8 27B | Crusoe | 0.32 | 0.96 | 0.44 | 270 | 326 | 0.25 / 2.00 | [Source](https://artificialanalysis.ai/models/qwen3-8-27b/providers) |
| Qwen3.8 27B | Wafer | 0.37 | 0.70 | 0.72 | 200 | 129 | 0.06 / 1.96 | [Source](https://artificialanalysis.ai/models/qwen3-8-27b/providers) |
| Qwen3.8 27B | Multiverse Computing | 0.56 | 0.88 | 0.87 | 285 | 293 | 0.09 / 0.44 | [Source](https://artificialanalysis.ai/models/qwen3-8-27b/providers) |
| Qwen3.8 27B | DeepInfra | 0.59 | 1.30 | 2.38 | 56 | 47 | 0.20 / 2.50 | [Source](https://artificialanalysis.ai/models/qwen3-8-27b/providers) |
| Qwen3.8 27B | CoreWeave (FP8) | 0.65 | 1.83 | 0.89 | 115 | 121 | 0.40 / 3.00 | [Source](https://artificialanalysis.ai/models/qwen3-8-27b/providers) |
| Qwen3.8 27B | Parasail (FP8) | 0.76 | 1.74 | 0.77 | 84 | 72 | 0.24 / 2.20 | [Source](https://artificialanalysis.ai/models/qwen3-8-27b/providers) |
| Qwen3.8 27B | Modular (NVFP4) | 0.82 | 1.72 | 1.34 | 177 | 184 | 0.00 / 0.00 | [Source](https://artificialanalysis.ai/models/qwen3-8-27b/providers) |
| Qwen3.8 27B | SiliconFlow | 0.99 | 12.27 | 4.47 | 17 | 20 | 0.42 / 2.55 | [Source](https://artificialanalysis.ai/models/qwen3-8-27b/providers) |
| Qwen3.8 27B | Alibaba Cloud | 1.25 | 3.52 | 2.51 | 52 | 63 | 0.50 / 3.00 | [Source](https://artificialanalysis.ai/models/qwen3-8-27b/providers) |
| Qwen3.6 27B | DeepInfra (FP8) | 0.41 | 1.03 | 0.54 | 71 | 63 | 0.32 / 3.20 | [Source](https://artificialanalysis.ai/models/qwen3-6-27b/providers) |
| Qwen3.6 27B | SiliconFlow (FP8) | 0.97 | 2.51 | 2.28 | 33 | 32 | 0.30 / 3.20 | [Source](https://artificialanalysis.ai/models/qwen3-6-27b/providers) |
| Qwen3.6 27B | Alibaba Cloud | 1.23 | 3.46 | 4.52 | 62 | 49 | 0.60 / 3.60 | [Source](https://artificialanalysis.ai/models/qwen3-6-27b/providers) |
| Qwen3.6 35B A3B | DeepInfra (FP8) | 0.34 | 0.65 | 0.51 | 170 | 127 | 0.10 / 0.95 | [Source](https://artificialanalysis.ai/models/qwen3-6-35b-a3b/providers) |
| Qwen3.6 35B A3B | Parasail | 0.45 | 0.79 | 0.57 | 209 | 174 | 0.10 / 0.90 | [Source](https://artificialanalysis.ai/models/qwen3-6-35b-a3b/providers) |
| Qwen3.6 35B A3B | Scaleway | 0.60 | 1.00 | 0.69 | 190 | 163 | 0.29 / 1.75 | [Source](https://artificialanalysis.ai/models/qwen3-6-35b-a3b/providers) |
| Qwen3.6 35B A3B | CoreWeave (FP8) | 0.83 | 1.40 | 0.34 | 187 | 175 | 0.10 / 0.89 | [Source](https://artificialanalysis.ai/models/qwen3-6-35b-a3b/providers) |
| Qwen3.6 35B A3B | Alibaba Cloud | 1.04 | 1.92 | 1.40 | 104 | 81 | 0.38 / 2.25 | [Source](https://artificialanalysis.ai/models/qwen3-6-35b-a3b/providers) |
| Qwen3.6 35B A3B | GMI (FP8) | 1.07 | 1.67 | 1.28 | 105 | 95 | 0.25 / 1.49 | [Source](https://artificialanalysis.ai/models/qwen3-6-35b-a3b/providers) |
| Qwen3.6 35B A3B | SiliconFlow (FP8) | 7.16 | 7.78 | 5.59 | 51 | 47 | 0.24 / 1.80 | [Source](https://artificialanalysis.ai/models/qwen3-6-35b-a3b/providers) |
| Qwen4 35B A3B | CoreWeave | 0.46 | 0.57 | 0.52 | 212 | 207 | 0.06 / 0.36 | [Source](https://artificialanalysis.ai/models/qwen4-35b-a3b/providers) |
| Qwen4 35B A3B | DeepInfra | 0.53 | 0.59 | 0.62 | 213 | 196 | 0.06 / 0.36 | [Source](https://artificialanalysis.ai/models/qwen4-35b-a3b/providers) |
| Qwen4 35B A3B | Bitdeer AI | 0.67 | 0.86 | 0.73 | 368 | 319 | 0.06 / 0.36 | [Source](https://artificialanalysis.ai/models/qwen4-35b-a3b/providers) |
| Qwen4 35B A3B | Alibaba Cloud | 1.13 | 2.02 | 1.84 | 102 | 87 | 0.06 / 0.36 | [Source](https://artificialanalysis.ai/models/qwen4-35b-a3b/providers) |
| gpt-oss-120b | Baseten | 0.16 | 0.18 | 0.12 | 282 | 294 | 0.10 / 0.50 | [Source](https://artificialanalysis.ai/models/gpt-oss-120b/providers) |
| gpt-oss-120b | Cerebras | 0.19 | 0.35 | 0.27 | 2,146 | 1,580 | 0.35 / 0.75 | [Source](https://artificialanalysis.ai/models/gpt-oss-120b/providers) |
| gpt-oss-120b | Groq | 0.23 | 0.49 | 0.27 | 678 | 479 | 0.33 / 0.71 | [Source](https://artificialanalysis.ai/models/gpt-oss-120b/providers) |
| gpt-oss-120b | Crusoe | 0.29 | 0.60 | 0.33 | 290 | 269 | 0.05 / 0.25 | [Source](https://artificialanalysis.ai/models/gpt-oss-120b/providers) |
| gpt-oss-120b | Google (Vertex) | 0.35 | 0.49 | 0.44 | 296 | 281 | 0.09 / 0.36 | [Source](https://artificialanalysis.ai/models/gpt-oss-120b/providers) |
| gpt-oss-120b | Parasail | 0.42 | 0.69 | 0.50 | 194 | 164 | 0.10 / 0.75 | [Source](https://artificialanalysis.ai/models/gpt-oss-120b/providers) |
| gpt-oss-120b | Nebius (Base) | 0.58 | 0.93 | 0.61 | 334 | 110 | 0.15 / 0.60 | [Source](https://artificialanalysis.ai/models/gpt-oss-120b/providers) |
| gpt-oss-120b | DeepInfra | 0.69 | 0.96 | 0.93 | 37 | 34 | 0.04 / 0.17 | [Source](https://artificialanalysis.ai/models/gpt-oss-120b/providers) |
| gpt-oss-120b | Amazon Bedrock | 0.70 | 1.00 | 0.75 | 133 | 103 | 0.15 / 0.60 | [Source](https://artificialanalysis.ai/models/gpt-oss-120b/providers) |
| gpt-oss-120b | CoreWeave | 0.81 | 1.19 | 0.54 | 93 | 96 | 0.03 / 0.17 | [Source](https://artificialanalysis.ai/models/gpt-oss-120b/providers) |
| gpt-oss-120b | Scaleway | 0.90 | 1.54 | 0.99 | 119 | 117 | 0.17 / 0.70 | [Source](https://artificialanalysis.ai/models/gpt-oss-120b/providers) |
| gpt-oss-120b | SambaNova | 2.26 | 2.83 | 3.26 | 516 | 254 | 0.22 / 0.59 | [Source](https://artificialanalysis.ai/models/gpt-oss-120b/providers) |
| gpt-oss-120b | Microsoft Azure | 8.43 | 6.02 | 1.18 | 450 | 294 | 0.15 / 0.60 | [Source](https://artificialanalysis.ai/models/gpt-oss-120b/providers) |
| gpt-oss-20b | Groq | 0.23 | 0.96 | 0.26 | 879 | 655 | 0.17 / 0.36 | [Source](https://artificialanalysis.ai/models/gpt-oss-20b/providers) |
| gpt-oss-20b | CoreWeave | 0.32 | 0.62 | 0.25 | 287 | 208 | 0.03 / 0.13 | [Source](https://artificialanalysis.ai/models/gpt-oss-20b/providers) |
| gpt-oss-20b | DeepInfra | 0.41 | 0.75 | 0.38 | 146 | 102 | 0.03 / 0.14 | [Source](https://artificialanalysis.ai/models/gpt-oss-20b/providers) |
| gpt-oss-20b | Amazon Bedrock | 35.47 | 32.95 | 21.65 | 163 | 109 | 0.07 / 0.30 | [Source](https://artificialanalysis.ai/models/gpt-oss-20b/providers) |
| Llama 3.3 70B | CoreWeave | 0.26 | 0.73 | 0.48 | 88 | 70 | 0.71 / 0.71 | [Source](https://artificialanalysis.ai/models/llama-3-3-instruct-70b/providers) |
| Llama 3.3 70B | Groq | 0.30 | 0.82 | 0.50 | 333 | 190 | 0.59 / 0.79 | [Source](https://artificialanalysis.ai/models/llama-3-3-instruct-70b/providers) |
| Llama 3.3 70B | Amazon Bedrock | 0.52 | 1.05 | 0.50 | 154 | 37 | 0.72 / 0.72 | [Source](https://artificialanalysis.ai/models/llama-3-3-instruct-70b/providers) |
| Llama 3.3 70B | DeepInfra (FP8, Turbo) | 0.59 | 2.24 | 4.03 | 21 | 16 | 0.10 / 0.32 | [Source](https://artificialanalysis.ai/models/llama-3-3-instruct-70b/providers) |
| Llama 3.3 70B | Parasail (FP8) | 1.06 | 2.52 | 0.92 | 55 | 38 | 0.22 / 0.50 | [Source](https://artificialanalysis.ai/models/llama-3-3-instruct-70b/providers) |
| Llama 3.3 70B | Scaleway | 1.12 | 1.36 | 0.79 | 82 | 53 | 1.05 / 1.05 | [Source](https://artificialanalysis.ai/models/llama-3-3-instruct-70b/providers) |
| Llama 3.3 70B | Microsoft Azure | 1.73 | 2.62 | 0.82 | 118 | 107 | 0.71 / 0.71 | [Source](https://artificialanalysis.ai/models/llama-3-3-instruct-70b/providers) |
| Llama 4 Scout | DeepInfra | 0.46 | 0.60 | 0.54 | 63 | 46 | 0.10 / 0.30 | [Source](https://artificialanalysis.ai/models/llama-4-scout/providers) |
| Llama 4 Scout | Amazon Bedrock | 0.46 | 0.70 | 0.48 | 191 | 61 | 0.17 / 0.66 | [Source](https://artificialanalysis.ai/models/llama-4-scout/providers) |
| Llama 4 Scout | Google (Vertex) | 0.46 | 0.82 | 0.64 | 92 | 66 | 0.25 / 0.70 | [Source](https://artificialanalysis.ai/models/llama-4-scout/providers) |
| Llama 4 Scout | Microsoft Azure | 0.58 | 0.82 | 0.54 | 120 | 110 | 0.20 / 0.78 | [Source](https://artificialanalysis.ai/models/llama-4-scout/providers) |
| Nemotron 3 Nano 30B A3B | Crusoe (FP8) | 0.28 | 0.53 | 0.28 | 328 | 92 | 0.05 / 0.20 | [Source](https://artificialanalysis.ai/models/nvidia-nemotron-3-nano-30b-a3b/providers) |
| Nemotron 3 Nano 30B A3B | Nebius | 0.60 | 1.11 | 0.80 | 145 | 141 | 0.06 / 0.24 | [Source](https://artificialanalysis.ai/models/nvidia-nemotron-3-nano-30b-a3b/providers) |
| Nemotron 3.5 Lightning | PrimaLabs (NVFP4) | 0.25 | 0.41 | 0.33 | 536 | 417 | 0.15 / 0.50 | [Source](https://artificialanalysis.ai/models/nemotron-3-5-lightning/providers) |
| Nemotron 3.5 Lightning | Crusoe (BF16) | 0.25 | 0.52 | 0.30 | 313 | 266 | 0.05 / 0.20 | [Source](https://artificialanalysis.ai/models/nemotron-3-5-lightning/providers) |
| Nemotron 3.5 Lightning | CoreWeave (BF16) | 0.29 | 0.36 | 0.26 | 576 | 538 | 0.07 / 0.20 | [Source](https://artificialanalysis.ai/models/nemotron-3-5-lightning/providers) |
| Nemotron 3.5 Lightning | DeepInfra (NVFP4) | 0.33 | 0.50 | 0.38 | 217 | 214 | 0.06 / 0.16 | [Source](https://artificialanalysis.ai/models/nemotron-3-5-lightning/providers) |
| Nemotron 3.5 Lightning | Nebius (BF16) | 0.53 | 1.00 | 0.67 | 207 | 157 | 0.06 / 0.24 | [Source](https://artificialanalysis.ai/models/nemotron-3-5-lightning/providers) |
| GLM-5.2 | Baseten (Fast) | 0.20 | 0.45 | 0.28 | 468 | 446 | 2.10 / 6.60 | [Source](https://artificialanalysis.ai/models/glm-5-2/providers) |
| GLM-5.2 | Together AI | 0.25 | 0.66 | 0.39 | 280 | 294 | 1.40 / 4.40 | [Source](https://artificialanalysis.ai/models/glm-5-2/providers) |
| GLM-5.2 | Parasail (NVFP4) | 0.43 | 0.87 | 0.58 | 274 | 261 | 1.40 / 4.40 | [Source](https://artificialanalysis.ai/models/glm-5-2/providers) |
| GLM-5.2 | CoreWeave | 0.44 | 0.80 | 0.62 | 307 | 294 | 0.62 / 2.42 | [Source](https://artificialanalysis.ai/models/glm-5-2/providers) |
| GLM-5.2 | FriendliAI | 0.48 | 1.37 | 1.12 | 140 | 128 | 1.40 / 4.40 | [Source](https://artificialanalysis.ai/models/glm-5-2/providers) |
| GLM-5.2 | Nebius (FP4) | 0.48 | 1.09 | 0.71 | 214 | 177 | 1.40 / 4.40 | [Source](https://artificialanalysis.ai/models/glm-5-2/providers) |
| GLM-5.2 | Databricks | 0.48 | 0.73 | 0.59 | 271 | 259 | 1.40 / 4.40 | [Source](https://artificialanalysis.ai/models/glm-5-2/providers) |
| GLM-5.2 | Baseten | 0.78 | 1.49 | 0.94 | 185 | 177 | 1.40 / 4.40 | [Source](https://artificialanalysis.ai/models/glm-5-2/providers) |
| GLM-5.2 | (5 slower endpoints not shown) | | | | | | | [Source](https://artificialanalysis.ai/models/glm-5-2/providers) |
| DeepSeek V4 Flash 0731 | Baseten | 0.33 | 0.65 | 0.74 | 269 | 302 | 0.13 / 0.26 | [Source](https://artificialanalysis.ai/models/deepseek-v4-flash/providers) |
| DeepSeek V4 Flash 0731 | Wafer (Fast) | 0.41 | 0.78 | 0.32 | 182 | 193 | 0.13 / 0.23 | [Source](https://artificialanalysis.ai/models/deepseek-v4-flash/providers) |
| DeepSeek V4 Flash 0731 | Parasail | 0.42 | 0.96 | 0.59 | 183 | 180 | 0.14 / 0.28 | [Source](https://artificialanalysis.ai/models/deepseek-v4-flash/providers) |
| DeepSeek V4 Flash 0731 | DeepInfra | 0.48 | 0.75 | 0.61 | 179 | 176 | 0.06 / 0.18 | [Source](https://artificialanalysis.ai/models/deepseek-v4-flash/providers) |
| DeepSeek V4 Flash 0731 | CoreWeave | 0.60 | 1.86 | 0.57 | 150 | 173 | 0.13 / 0.27 | [Source](https://artificialanalysis.ai/models/deepseek-v4-flash/providers) |
| DeepSeek V4 Flash 0731 | SiliconFlow | 1.45 | 2.34 | 2.52 | 51 | 63 | 0.22 / 0.66 | [Source](https://artificialanalysis.ai/models/deepseek-v4-flash/providers) |
| DeepSeek V4 Flash 0731 | Novita | 1.51 | 2.03 | 1.88 | 94 | 99 | 0.44 / 1.32 | [Source](https://artificialanalysis.ai/models/deepseek-v4-flash/providers) |
| DeepSeek V4 Flash 0731 | DigitalOcean | 2.24 | 3.21 | 1.10 | 129 | 144 | 0.14 / 0.28 | [Source](https://artificialanalysis.ai/models/deepseek-v4-flash/providers) |
| DeepSeek V4.1 Flash 1214 | Baseten (Fast) | 0.19 | 0.25 | 0.19 | 609 | 738 | 0.50 / 2.00 | [Source](https://artificialanalysis.ai/models/deepseek-v4-1-flash/providers) |
| DeepSeek V4.1 Flash 1214 | LithosAI (Ultra Chat) | 0.23 | 0.32 | 0.34 | 1,288 | 999 | 1.05 / 4.20 | [Source](https://artificialanalysis.ai/models/deepseek-v4-1-flash/providers) |
| DeepSeek V4.1 Flash 1214 | LithosAI (Fast) | 0.23 | 0.41 | 0.41 | 396 | 380 | 0.25 / 1.00 | [Source](https://artificialanalysis.ai/models/deepseek-v4-1-flash/providers) |
| DeepSeek V4.1 Flash 1214 | LithosAI | 0.24 | 0.44 | 0.47 | 272 | 255 | 0.15 / 1.20 | [Source](https://artificialanalysis.ai/models/deepseek-v4-1-flash/providers) |
| DeepSeek V4.1 Flash 1214 | Crusoe | 0.26 | 0.38 | 0.38 | 441 | 430 | 0.29 / 1.20 | [Source](https://artificialanalysis.ai/models/deepseek-v4-1-flash/providers) |
| DeepSeek V4.1 Flash 1214 | LithosAI (Ultra) | 0.26 | 0.40 | 0.41 | 465 | 452 | 0.35 / 1.40 | [Source](https://artificialanalysis.ai/models/deepseek-v4-1-flash/providers) |
| DeepSeek V4.1 Flash 1214 | Fireworks (Ultrafast) | 0.28 | 0.41 | 0.39 | 852 | 755 | 0.38 / 1.50 | [Source](https://artificialanalysis.ai/models/deepseek-v4-1-flash/providers) |
| DeepSeek V4.1 Flash 1214 | Wafer | 0.30 | 0.46 | 0.43 | 125 | 167 | 0.07 / 0.50 | [Source](https://artificialanalysis.ai/models/deepseek-v4-1-flash/providers) |
| DeepSeek V4.1 Flash 1214 | Modal (Fast) | 0.31 | 0.48 | 0.48 | 394 | 406 | 0.50 / 2.00 | [Source](https://artificialanalysis.ai/models/deepseek-v4-1-flash/providers) |
| DeepSeek V4.1 Flash 1214 | Baseten | 0.32 | 0.44 | 0.43 | 207 | 233 | 0.25 / 1.00 | [Source](https://artificialanalysis.ai/models/deepseek-v4-1-flash/providers) |
| DeepSeek V4.1 Flash 1214 | (18 slower endpoints not shown) | | | | | | | [Source](https://artificialanalysis.ai/models/deepseek-v4-1-flash/providers) |
| Kimi K2.6 | Parasail | 0.51 | 1.23 | 0.81 | 58 | 122 | 0.75 / 3.50 | [Source](https://artificialanalysis.ai/models/kimi-k2-6/providers) |
| Kimi K2.6 | CoreWeave | 0.71 | 1.01 | 0.57 | 170 | 140 | 0.65 / 3.41 | [Source](https://artificialanalysis.ai/models/kimi-k2-6/providers) |
| Kimi K2.6 | Microsoft Azure | 0.87 | 1.37 | 1.32 | 280 | 169 | 0.95 / 4.00 | [Source](https://artificialanalysis.ai/models/kimi-k2-6/providers) |
| Kimi K2.6 | SiliconFlow (FP8) | 0.93 | 1.58 | 1.09 | 28 | 26 | 0.77 / 3.40 | [Source](https://artificialanalysis.ai/models/kimi-k2-6/providers) |
| Kimi K2.6 | Kimi | 1.01 | 2.71 | 1.23 | 85 | 66 | 0.95 / 4.00 | [Source](https://artificialanalysis.ai/models/kimi-k2-6/providers) |
| Kimi K2.6 | DeepInfra (FP4) | 1.24 | 0.94 | 1.61 | 19 | 18 | 0.75 / 3.50 | [Source](https://artificialanalysis.ai/models/kimi-k2-6/providers) |
| Kimi K2.6 | (1 slower endpoints not shown) | | | | | | | [Source](https://artificialanalysis.ai/models/kimi-k2-6/providers) |
| Mistral Small 4 | Mistral | 0.60 | 0.77 | 0.67 | 151 | 132 | 0.15 / 0.60 | [Source](https://artificialanalysis.ai/models/mistral-small-4/providers) |
| Ministral 3 8B | Mistral | 0.50 | 0.85 | 0.81 | 109 | 82 | 0.15 / 0.15 | [Source](https://artificialanalysis.ai/models/ministral-3-8b/providers) |
| Ministral 3 8B | Amazon Bedrock | 0.60 | 0.76 | 0.58 | 333 | 188 | 0.15 / 0.15 | [Source](https://artificialanalysis.ai/models/ministral-3-8b/providers) |
| Ministral 3 14B | Mistral | 0.58 | 0.99 | 2.49 | 70 | 60 | 0.20 / 0.20 | [Source](https://artificialanalysis.ai/models/ministral-3-14b/providers) |
| Ministral 3 14B | Amazon Bedrock | 0.61 | 0.81 | 0.61 | 246 | 162 | 0.20 / 0.20 | [Source](https://artificialanalysis.ai/models/ministral-3-14b/providers) |
| Ministral 3 14B | DigitalOcean | 0.86 | 1.32 | 1.35 | 99 | 32 | 0.20 / 0.20 | [Source](https://artificialanalysis.ai/models/ministral-3-14b/providers) |
| Phi-4 | DeepInfra | 0.29 | 0.86 | 0.29 | 94 | 91 | 0.07 / 0.14 | [Source](https://artificialanalysis.ai/models/phi-4/providers) |
| Phi-4 | Microsoft Azure | 1.20 | 3.32 | 1.25 | 40 | 37 | 0.12 / 0.50 | [Source](https://artificialanalysis.ai/models/phi-4/providers) |
| Granite 4.2 8B | DeepInfra | 0.34 | 0.71 | 0.51 | 74 | 63 | 0.06 / 0.25 | [Source](https://artificialanalysis.ai/models/granite-4-2-8b/providers) |
| Granite 4.2 8B | CoreWeave | 2.11 | 2.20 | 0.28 | 89 | 79 | 0.06 / 0.15 | [Source](https://artificialanalysis.ai/models/granite-4-2-8b/providers) |
| Qwen3.5 9B | SiliconFlow (FP8) | 1.10 | 2.21 | 2.53 | 42 | 29 | 0.10 / 0.15 | [Source](https://artificialanalysis.ai/models/qwen3-5-9b/providers) |
| Qwen3.5 9B | Together AI (FP8) | 1.89 | 0.48 | 0.46 | 154 | 123 | 0.17 / 0.25 | [Source](https://artificialanalysis.ai/models/qwen3-5-9b/providers) |
| LFM3-1.7B | Liquid AI | 0.90 | 0.96 | 0.96 | 330 | 282 | 0.08 / 0.20 | [Source](https://artificialanalysis.ai/models/lfm3-1-7b/providers) |
| Sarvam 105B | Sarvam | 0.87 | 1.58 | 1.21 | 360 | 143 | 0.04 / 0.17 | [Source](https://artificialanalysis.ai/models/sarvam-105b/providers) |

Points read from the table:

- gpt-oss-120b has the widest choice of fast hosts: Baseten 0.16 s and 282 tokens/s, Cerebras 0.19 s and 2,146 tokens/s, Groq 0.23 s and 678 tokens/s [Source](https://artificialanalysis.ai/models/gpt-oss-120b/providers).
- Qwen3.8 27B ranges from 0.17 s at Nebius (FP4 build) to 1.25 s at Alibaba Cloud, its creator's own API, on the 1,000-token workload, and from 0.42 s to 12.27 s on the 10,000-token workload [Source](https://artificialanalysis.ai/models/qwen3-8-27b/providers).
- Gemma 4 31B ranges from 0.32 s (CoreWeave) to 7.35 s (FriendliAI). Its output speed peaks at 283 tokens/s at SambaNova, whose TTFT is 1.83 s [Source](https://artificialanalysis.ai/models/gemma-4-31b/providers).
- Mixture-of-experts models with about 3–4B active parameters are the fastest of the 26–36B class: Gemma 4 26B A4B at Makora 0.26 s and 452 tokens/s; Nemotron 3.5 Lightning at CoreWeave 0.29 s and 576 tokens/s; Qwen4 35B A3B at Bitdeer AI 368 tokens/s [Source](https://artificialanalysis.ai/models/gemma-4-26b-a4b/providers) [Source](https://artificialanalysis.ai/models/nemotron-3-5-lightning/providers) [Source](https://artificialanalysis.ai/models/qwen4-35b-a3b/providers).
- Prompt length: for Gemma 4 31B the 10,000-token TTFT is 1.4 to 4.6 times the 1,000-token TTFT across its nine hosts (for example CoreWeave 0.32 s to 1.47 s, Parasail 0.49 s to 1.20 s); for Qwen3.8 27B it is 1.6 to 3.0 times on nine hosts and 12 times on the tenth (SiliconFlow, 0.99 s to 12.27 s) [Source](https://artificialanalysis.ai/models/gemma-4-31b/providers) [Source](https://artificialanalysis.ai/models/qwen3-8-27b/providers).
- Sarvam 105B is listed with one host, Sarvam itself: 0.87 s TTFT and 360 tokens/s on the 1,000-token workload [Source](https://artificialanalysis.ai/models/sarvam-105b/providers).
- Outliers show that a listed endpoint can be unusable for voice: gpt-oss-20b on Amazon Bedrock 35.47 s, gpt-oss-120b on Microsoft Azure 8.43 s, Qwen3.6 35B A3B on SiliconFlow 7.16 s [Source](https://artificialanalysis.ai/models/gpt-oss-20b/providers) [Source](https://artificialanalysis.ai/models/gpt-oss-120b/providers) [Source](https://artificialanalysis.ai/models/qwen3-6-35b-a3b/providers).

#### 3.3 Model-level figures

One row per model variant, from the Artificial Analysis model leaderboard data read on 2026-12-25. Non-reasoning variants are listed first. The headline TTFT averages the 1,000-token, 10,000-token, 100,000-token and multi-turn workloads, so it is much higher than the 1,000-token figure: for Gemma 4 31B (non-reasoning) the headline is 3.40 s while the 1,000-token workload is 0.44 s [Source](https://artificialanalysis.ai/models/gemma-4-31b).

| Model (variant) | Licence | Output tok/s, headline | TTFT headline (s) | Time to first answer token, headline (s) | TTFT 1k-token input (s) | TTFT 10k-token input (s) | TTFT multi-turn (s) | Hosts measured | Source |
|---|---|---|---|---|---|---|---|---|---|
| Gemma 4 31B (Non-reasoning) | Apache 2.0 | 81 | 3.40 | 3.40 | 0.44 | 1.44 | 1.45 | 8 | [Source](https://artificialanalysis.ai/models/gemma-4-31b) |
| Gemma 4 26B A4B (Non-reasoning) | Apache 2.0 | 117 | 1.28 | 1.28 | 0.38 | 0.74 | 0.68 | 6 | [Source](https://artificialanalysis.ai/models/gemma-4-26b-a4b) |
| Gemma 3 27B Instruct | Gemma license | 38 | 2.47 | 2.47 | 0.58 | 1.40 | 0.72 | 5 | [Source](https://artificialanalysis.ai/models/gemma-3-27b) |
| Qwen3.8 27B (Non-reasoning) | Apache 2.0 | 59 | 4.62 | 4.62 | 1.20 | 3.34 | 2.02 | 7 | [Source](https://artificialanalysis.ai/models/qwen3-8-27b) |
| Qwen3.6 27B (Non-reasoning) | Apache 2.0 | 53 | 7.14 | 7.14 | 1.67 | 3.36 | 2.03 | 2 | [Source](https://artificialanalysis.ai/models/qwen3-6-27b) |
| Qwen3.6 35B A3B (Non-reasoning) | Apache 2.0 | 89 | 3.13 | 3.13 | 1.00 | 1.92 | 1.48 | 6 | [Source](https://artificialanalysis.ai/models/qwen3-6-35b-a3b) |
| Qwen3.5 27B (Non-reasoning) | Apache 2.0 | 21 | 12.34 | 12.34 | 1.25 | 5.48 | 3.11 | 2 | [Source](https://artificialanalysis.ai/models/qwen3-5-27b) |
| Qwen3.5 35B A3B (Non-reasoning) | Apache 2.0 | 113 | 3.71 | 3.71 | 1.21 | 1.88 | 1.55 | 2 | [Source](https://artificialanalysis.ai/models/qwen3-5-35b-a3b) |
| Qwen3.5 9B (Non-reasoning) | Apache 2.0 | 123 | 0.92 | 0.92 | 0.23 | 0.52 | 0.30 | 1 | [Source](https://artificialanalysis.ai/models/qwen3-5-9b) |
| Llama 3.3 Instruct 70B | Llama 3.3 Community | 73 | 1.72 | 1.72 | 0.59 | 1.36 | 0.79 | 7 | [Source](https://artificialanalysis.ai/models/llama-3-3-instruct-70b) |
| Llama 4 Scout | Llama 4 Community | 90 | 1.04 | 1.04 | 0.46 | 0.76 | 0.54 | 4 | [Source](https://artificialanalysis.ai/models/llama-4-scout) |
| Mistral Small 4 (Non-reasoning) | Apache 2.0 | 118 | 1.45 | 1.45 | 0.53 | 0.71 | 0.82 | 1 | [Source](https://artificialanalysis.ai/models/mistral-small-4) |
| Ministral 3 14B | Apache 2.0 | 60 | 2.99 | 2.99 | 0.58 | 0.99 | 2.49 | 3 | [Source](https://artificialanalysis.ai/models/ministral-3-14b) |
| Ministral 3 8B | Apache 2.0 | 85 | 1.87 | 1.87 | 0.50 | 0.85 | 0.81 | 2 | [Source](https://artificialanalysis.ai/models/ministral-3-8b) |
| Ministral 3 3B | Apache 2.0 | 173 | 1.34 | 1.34 | 0.49 | 0.68 | 0.64 | 2 | [Source](https://artificialanalysis.ai/models/ministral-3-3b) |
| NVIDIA Nemotron 3 Nano 30B A3B (Non-reasoning) | NVIDIA Nemotron Open Model License | 188 | 0.89 | 0.89 | 0.26 | 0.47 | 0.28 | 1 | [Source](https://artificialanalysis.ai/models/nvidia-nemotron-3-nano-30b-a3b) |
| Phi-4 | MIT | 38 | 1.92 | 1.92 | 1.20 | 3.32 | 1.25 | 2 | [Source](https://artificialanalysis.ai/models/phi-4) |
| Phi-4 Mini Instruct | MIT | 22 | 5.01 | 5.01 | 0.35 | 0.83 | 0.38 | 1 | [Source](https://artificialanalysis.ai/models/phi-4-mini) |
| GLM-4.7 (Non-reasoning) | MIT | 87 | 2.08 | 2.08 | 0.76 | 1.27 | 1.47 | 4 | [Source](https://artificialanalysis.ai/models/glm-4-7) |
| GLM-5 (Non-reasoning) | MIT | 89 | 1.59 | 1.59 | 1.03 | 1.08 | 1.63 | 3 | [Source](https://artificialanalysis.ai/models/glm-5) |
| GLM-5.2 (Non-reasoning) | MIT | 158 | 1.31 | 1.62 | 0.65 | 1.12 | 0.66 | 5 | [Source](https://artificialanalysis.ai/models/glm-5-2) |
| DeepSeek V4 Pro 0813 (Non-reasoning) | MIT | 79 | 2.32 | 2.32 | 1.08 | 1.69 | 1.25 | 3 | [Source](https://artificialanalysis.ai/models/deepseek-v4-pro) |
| Kimi K2.6 (Non-reasoning) | Modified MIT | 71 | 5.93 | 5.93 | 0.92 | 2.83 | 1.23 | 8 | [Source](https://artificialanalysis.ai/models/kimi-k2-6) |
| Gemma 4 31B (Reasoning) | Apache 2.0 | 35 | 1.03 | 38.78 | 0.87 | 1.36 | 0.85 | 9 | [Source](https://artificialanalysis.ai/models/gemma-4-31b) |
| Gemma 4 26B A4B (Reasoning) | Apache 2.0 | 156 | 0.92 | 14.68 | 0.40 | 0.72 | 0.49 | 5 | [Source](https://artificialanalysis.ai/models/gemma-4-26b-a4b) |
| Qwen3.8 27B (Low) | Apache 2.0 | 61 | 5.03 | 27.65 | 1.30 | 2.98 | 2.72 | 1 | [Source](https://artificialanalysis.ai/models/qwen3-8-27b) |
| Qwen3.8 27B (Medium) | Apache 2.0 | 60 | 4.89 | 19.41 | 1.55 | 3.32 | 2.62 | 1 | [Source](https://artificialanalysis.ai/models/qwen3-8-27b) |
| Qwen3.8 27B (Xhigh) | Apache 2.0 | 55 | 5.79 | 157.10 | 1.25 | 3.52 | 2.51 | 10 | [Source](https://artificialanalysis.ai/models/qwen3-8-27b) |
| Qwen3.6 27B (Reasoning) | Apache 2.0 | 53 | 8.47 | 42.62 | 1.23 | 3.46 | 4.52 | 3 | [Source](https://artificialanalysis.ai/models/qwen3-6-27b) |
| Qwen3.6 35B A3B (Reasoning) | Apache 2.0 | 90 | 3.25 | 21.80 | 1.04 | 1.92 | 1.40 | 7 | [Source](https://artificialanalysis.ai/models/qwen3-6-35b-a3b) |
| Qwen4 35B A3B (Xhigh) | Apache 2.0 | 95 | 2.69 | 46.57 | 1.13 | 2.02 | 1.84 | 4 | [Source](https://artificialanalysis.ai/models/qwen4-35b-a3b) |
| Qwen3.5 27B (Reasoning) | Apache 2.0 | 24 | 12.35 | 79.22 | 1.27 | 5.57 | 3.08 | 5 | [Source](https://artificialanalysis.ai/models/qwen3-5-27b) |
| Qwen3.5 35B A3B (Reasoning) | Apache 2.0 | 133 | 3.70 | 15.26 | 1.13 | 1.89 | 1.45 | 4 | [Source](https://artificialanalysis.ai/models/qwen3-5-35b-a3b) |
| Qwen3.5 9B (Reasoning) | Apache 2.0 | 82 | 2.69 | 48.61 | 1.50 | 1.35 | 1.49 | 2 | [Source](https://artificialanalysis.ai/models/qwen3-5-9b) |
| gpt-oss-120b (Low) | Apache 2.0 | 213 | 1.13 | 1.54 | 0.41 | 0.79 | 0.49 | 12 | [Source](https://artificialanalysis.ai/models/gpt-oss-120b) |
| gpt-oss-120b (High) | Apache 2.0 | 263 | 1.32 | 9.25 | 0.58 | 0.93 | 0.54 | 13 | [Source](https://artificialanalysis.ai/models/gpt-oss-120b) |
| gpt-oss-20b (Low) | Apache 2.0 | 148 | 1.25 | 1.36 | 0.37 | 0.76 | 0.23 | 3 | [Source](https://artificialanalysis.ai/models/gpt-oss-20b) |
| gpt-oss-20b (High) | Apache 2.0 | 185 | 1.08 | 19.89 | 0.37 | 0.86 | 0.32 | 4 | [Source](https://artificialanalysis.ai/models/gpt-oss-20b) |
| Mistral Small 4 (Reasoning) | Apache 2.0 | 135 | 1.38 | 14.10 | 0.60 | 0.77 | 0.67 | 1 | [Source](https://artificialanalysis.ai/models/mistral-small-4) |
| Magistral Small 1.2 | Apache 2.0 | 86 | 2.03 | 2.07 | 0.64 | 1.12 | 0.61 | 1 | [Source](https://artificialanalysis.ai/models/magistral-small-2509) |
| Mistral 5 Flash (Max) | Mistral 5 Ecosystem Open Weight License | 151 | 1.62 | 50.83 | 0.67 | 0.92 | 0.94 | 1 | [Source](https://artificialanalysis.ai/models/mistral-5-0-flash) |
| Mistral 5 Nano (Max) | Mistral 5 Ecosystem Open Weight License | 289 | 1.00 | 27.90 | 0.49 | 0.80 | 0.69 | 1 | [Source](https://artificialanalysis.ai/models/mistral-5-0-nano) |
| NVIDIA Nemotron 3 Nano 30B A3B (Reasoning) | NVIDIA Nemotron Open Model License | 168 | 1.11 | 12.62 | 0.44 | 0.82 | 0.54 | 2 | [Source](https://artificialanalysis.ai/models/nvidia-nemotron-3-nano-30b-a3b) |
| Nemotron 3.5 Lightning | OpenMDW-1.1 | 277 | 0.78 | 14.97 | 0.29 | 0.50 | 0.33 | 5 | [Source](https://artificialanalysis.ai/models/nemotron-3-5-lightning) |
| Nemotron 3 Ultra 550B A55B (Reasoning) | OpenMDW | 136 | 1.34 | 3.67 | 0.60 | 0.85 | 0.70 | 3 | [Source](https://artificialanalysis.ai/leaderboards/models) |
| Granite 4.2 8B | Apache 2.0 | 68 | 1.20 | 32.44 | 0.34 | 0.71 | 0.51 | 2 | [Source](https://artificialanalysis.ai/models/granite-4-2-8b) |
| LFM3-1.7B | LFM 1.0 | 304 | 1.02 | 10.95 | 0.90 | 0.96 | 0.96 | 1 | [Source](https://artificialanalysis.ai/models/lfm3-1-7b) |
| Sarvam 105B (High) | Apache 2.0 | 212 | 2.27 | 8.76 | 0.87 | 1.58 | 1.21 | 1 | [Source](https://artificialanalysis.ai/models/sarvam-105b) |
| Inkling 2 Mini | Apache 2.0 | 80 | 5.19 | 55.66 | 3.45 | 4.90 | 3.24 | 2 | [Source](https://artificialanalysis.ai/models/inkling-2-mini) |
| Inkling 2 Small | Apache 2.0 | 129 | 0.75 | 34.64 | 0.66 | 0.79 | 0.61 | 6 | [Source](https://artificialanalysis.ai/models/inkling-2-small) |
| Muse Glimmer 1.5 (Xhigh) | Apache 2.0 | 116 | 2.23 | 84.10 | 0.55 | 1.07 | 2.42 | 1 | [Source](https://artificialanalysis.ai/models/muse-glimmer-1-5) |
| GLM-4.7 (Reasoning) | MIT | 96 | 2.19 | 20.91 | 1.01 | 1.23 | 0.91 | 4 | [Source](https://artificialanalysis.ai/models/glm-4-7) |
| GLM-5 (Reasoning) | MIT | 104 | 1.51 | 20.88 | 1.05 | 1.06 | 1.45 | 4 | [Source](https://artificialanalysis.ai/models/glm-5) |
| GLM-5.2 (Max) | MIT | 101 | 1.43 | 18.57 | 0.86 | 1.05 | 1.53 | 14 | [Source](https://artificialanalysis.ai/models/glm-5-2) |
| GLM-5.3 (Low) | GLM-5.3 License | 88 | 1.69 | 3.44 | 1.18 | 1.35 | 1.49 | 7 | [Source](https://artificialanalysis.ai/models/glm-5-3) |
| GLM-5.3 (Max) | GLM-5.3 License | 100 | 1.33 | 35.02 | 0.97 | 1.13 | 1.30 | 22 | [Source](https://artificialanalysis.ai/models/glm-5-3) |
| GLM-5.3-Flash (Max) | MIT | 59 | 2.11 | 82.25 | 1.07 | 1.53 | 1.53 | 21 | [Source](https://artificialanalysis.ai/models/glm-5-3-flash) |
| GLM-5.4 (Max) | GLM-5.4 License | 89 | 2.52 | 37.47 | 1.65 | 1.95 | 2.24 | 14 | [Source](https://artificialanalysis.ai/models/glm-5-4) |
| DeepSeek V4 Flash 0731 (Max) | MIT | 166 | 1.59 | 26.50 | 0.54 | 1.41 | 0.67 | 9 | [Source](https://artificialanalysis.ai/models/deepseek-v4-flash) |
| DeepSeek V4 Pro 0813 (High) | MIT | 79 | 2.43 | 54.42 | 1.02 | 1.55 | 1.25 | 1 | [Source](https://artificialanalysis.ai/models/deepseek-v4-pro) |
| DeepSeek V4 Pro 0813 (Max) | MIT | 76 | 2.26 | 68.51 | 1.19 | 1.56 | 1.20 | 7 | [Source](https://artificialanalysis.ai/models/deepseek-v4-pro) |
| DeepSeek V4.1 Flash 1214 (High) | MIT | 184 | 0.79 | 24.40 | 0.60 | 0.66 | 0.75 | 1 | [Source](https://artificialanalysis.ai/models/deepseek-v4-1-flash) |
| DeepSeek V4.1 Flash 1214 (Max) | MIT | 209 | 0.85 | 32.63 | 0.64 | 0.78 | 0.80 | 20 | [Source](https://artificialanalysis.ai/models/deepseek-v4-1-flash) |
| Kimi K2.6 (Reasoning) | Modified MIT | 74 | 6.10 | 41.30 | 1.01 | 2.71 | 1.23 | 10 | [Source](https://artificialanalysis.ai/models/kimi-k2-6) |
| Kimi K3.1 Pro (Max) | Kimi K3.1-Pro Licence | 32 | 3.83 | 172.71 | 2.09 | 3.30 | 3.04 | 19 | [Source](https://artificialanalysis.ai/models/kimi-k3-1-pro) |
| Muse Spark Open (Xhigh) | Muse Model License | 201 | 1.00 | 8.60 | 0.36 | 0.55 | 0.55 | 5 | [Source](https://artificialanalysis.ai/models/muse-spark-open) |
| Inkling (Xhigh) | Apache 2.0 | 152 | 1.05 | 13.16 | 0.42 | 0.80 | 0.53 | 1 | [Source](https://artificialanalysis.ai/models/inkling) |

#### 3.4 Cross-check against voice-specific latency boards

These boards measure a voice-agent turn (system prompt, history and tool definitions) and are described in full in Section 1.

| Board | Workload | Model and host | TTFT |
|---|---|---|---|
| LiveKit latency benchmark, rolling 7 days read 2026-12-25 | About 3,500 tokens of system prompt, nine messages, 5 tools, replayed every 10 minutes | Gemma 4 31B on LiveKit Inference | p50 204 ms, p95 597 ms, p99 987 ms [Source](https://livekit.com/benchmarks/latency/download) |
| Same | Same | Gemma 4 31B on Inworld | p50 225 ms, p95 470 ms [Source](https://livekit.com/benchmarks/latency/download) |
| Same | Same | GPT-4.1 on LiveKit Inference (proprietary reference) | p50 378 ms, p95 602 ms [Source](https://livekit.com/benchmarks/latency/download) |
| Speko LLM board, rows measured 2026-10-04 to 2026-12-10 | A real agent turn with system prompt and tools, vendor-direct | Hopper gemma-4-31b | p50 126 ms, p90 146 ms [Source](https://speko.com/benchmarks/llm) |
| Same | Same | Cerebras gpt-oss-120b | p50 139 ms, p90 261 ms [Source](https://speko.com/benchmarks/llm) |
| Same | Same | Cerebras Qwen3.8-27B | p50 246 ms, p90 592 ms [Source](https://speko.com/benchmarks/llm) |
| Same | Same | Baseten gpt-oss-120b | p50 504 ms, p90 1,215 ms [Source](https://speko.com/benchmarks/llm) |
| Same | Same | Gemini 3.5 Flash-Lite (proprietary reference) | p50 500 ms, p90 621 ms [Source](https://speko.com/benchmarks/llm) |
| aiewf-eval, October 2026 table | 30-turn voice conversations with about 12K tokens of knowledge base; time to first answer token | Gemma 4 31B at Baseten; Qwen3.8 27B FP8 at Baseten; Qwen3.8 27B NVFP4 on a local RTX 5090 | Medians 497 ms, 649 ms and 101 ms; P95 629 ms, 801 ms and 318 ms [Source](https://github.com/kwindla/aiewf-eval/blob/main/README.md) |

Conflict to note: Baseten's gpt-oss-120b endpoint is the fastest in Artificial Analysis' table (0.16 s on the 1,000-token workload, 5-day average read 2026-12-25) but 504 ms p50 on Speko's board (measured 2026-10-04). The two differ in date, prompt and measuring location, and neither source explains the gap [Source](https://artificialanalysis.ai/models/gpt-oss-120b/providers) [Source](https://speko.com/benchmarks/llm).

### Inferences

- For a hosted cascaded voice agent, the practical first-token floor for open-weight models at the end of 2026 is about 0.15–0.35 s, reached by a handful of hosts per model. Choosing the host matters more than choosing between Gemma 4 31B, Qwen3.8 27B and gpt-oss-120b, because the spread between hosts for one model is larger than the spread between models at their best hosts.
- Voice-agent prompts are closer to the 10,000-token workload than to the 1,000-token one once a system prompt, tool definitions and history are included (LiveKit's test prompt alone has about 3,500 tokens of system prompt). The 10,000-token column and the multi-turn column are therefore the better predictors; on them the best Gemma 4 31B hosts are at 1.20 s (10,000-token workload, Parasail) and 0.54 s (multi-turn, Crusoe), well above the LiveKit and Speko figures. Prompt caching on voice-tuned hosts is the likely reason for the gap, but neither board publishes cache hit rates per endpoint.
- Small-active-parameter mixture-of-experts models give the best hosted speed in this size class, but Section 1 shows they score lower on the voice benchmark (Gemma 4 26B A4B 83.4% and Nemotron 3.5 Lightning 69.6% on aiewf-eval, against 96.4% for Gemma 4 31B). Speed tables should not be read without the quality tables.
- Artificial Analysis measures from one US region. For callers in India the network leg to a US host adds latency that none of these boards measure, which is one more reason the self-hosted numbers in Section 4 matter for an Indian deployment.

### Gaps

- Artificial Analysis showed no hosted speed data for Gemma 4 12B, Gemma 4 E4B, Gemma 4 E2B, Qwen3.5 4B, Qwen3.5 2B, Nemotron 3 Nano 4B, LFM2.5-1.2B, LFM2.5-8B-A1B, Granite 4.2 30B, Sarvam 30B or Sarvam-M on 2026-12-25; Gemma 3n is not in the data set that was read.
- The provider pages were read for each model's default variant only. Per-provider figures with reasoning explicitly off were retrieved for some models but are not tabulated here; the model-level table gives the non-reasoning figures.
- P95 and P99 latency are not published by Artificial Analysis; only LiveKit and Speko publish tail latency, and only for a few open-weight endpoints.
- No public board measures hosted open-weight LLM latency from an Indian region.
- The 100,000-token workload column is not reproduced in the per-provider table; it is not relevant to a voice turn.

## 4. Self-hosted serving-engine benchmarks (vLLM, SGLang, TensorRT-LLM, llama.cpp, Ollama, TGI): TTFT and throughput against concurrency, quantisation, prefix cache, speculative decoding, InferenceX and MLPerf

### Takeaway

The earlier claim is confirmed and now has an owner: "2.1 s median TTFT at 50 concurrent requests on an H100 with vLLM" is Winder.AI's measurement of vLLM 0.30.0 serving Qwen3.8-27B (FP8) on one rented H100 on 25 September 2026, with about 900 prompt tokens and 256 output tokens per request. In the same test tuned SGLang 0.5.20 reached 1.5 s, llama.cpp 8.2 s and Ollama 381 s, and TensorRT-LLM could not load the model. vLLM and SGLang are close on throughput in most comparisons (within 2% on an 8B model and within 0.4–13% on 27–30B models on H100 and B200), although single reports put SGLang 22% ahead on an L40S and vLLM 44–50% ahead on gpt-oss-120b. llama.cpp is competitive for a single user, but llama.cpp and Ollama fall 5 to 50 times behind at 32–50 concurrent requests. Hugging Face TGI is in maintenance mode and its repository was archived in March 2026, so it is no longer a candidate. On Qwen3.8-27B, FP8 and 4-bit quantisation showed no statistically significant quality loss in the one controlled study and differences of about two points or less in three other checks, while raising single-user speed 1.7 to 2.6 times; the dense Gemma 4 12B is the exception below 4 bits. Prefix caching cut median TTFT 3.7 to 4.6 times on short repeated prompts, and built-in multi-token prediction raised single-stream speed about 1.8 times with a gain that shrinks as concurrency rises. InferenceX and MLPerf Inference contain no dense model at or below 32B other than Llama 3.1 8B, so neither answers the sizing question for a 27–31B voice LLM. The one public index that replays voice-shaped requests (OINF, run by the voice consultancy Softcery; long cached call history, short replies, thinking off, vLLM) found that on a 24 GB RTX 3090 no 4-bit dense 27B build keeps p90 TTFT under 300 ms even for a single request (Qwen3.6 27B 438 ms, Qwen3.8 27B 888 ms), while on a 32 GB RTX 5090 a 4-bit Gemma 4 31B holds 225–235 ms for up to 3 simultaneous requests and Gemma 4 26B-A4B holds 104–151 ms for up to 16. For Gemma 4 31B and Qwen3.8 27B, read 4.1 (the H100 test), the Spheron quantisation table in 4.5 and the per-GPU voice-workload tables in 4.9.

### Cited Findings

#### 4.1 Verification of "2.1 s median TTFT at 50 concurrent requests on an H100 with vLLM"

| Field | Value |
|---|---|
| Source | Winder.AI, "vLLM vs Ollama vs SGLang", published 2026-09-26; runs on 25 September 2026 [Source](https://winder.ai/vllm-vs-ollama-vs-sglang-llm-inference-comparison). |
| Who runs it | Winder.AI, an AI consultancy. The article states it "sells none of these engines" [Source](https://winder.ai/vllm-vs-ollama-vs-sglang-llm-inference-comparison). |
| Hardware | One RunPod H100 SXM 80 GB at $3.49 per hour; one engine at a time, installed natively [Source](https://winder.ai/vllm-vs-ollama-vs-sglang-llm-inference-comparison). |
| Workload | Identical completion requests of about 900 prompt tokens and 256 output tokens; 20 warm-up and 200 measured requests per level; 1, 10 and 50 requests in flight. Prompts share only a short preamble, so prefix caching is not measured [Source](https://winder.ai/vllm-vs-ollama-vs-sglang-llm-inference-comparison). |
| Repeatability | Throughput repeated within 1–4%; TTFT moved by up to 15%, and the article says to treat latency as approximate [Source](https://winder.ai/vllm-vs-ollama-vs-sglang-llm-inference-comparison). |
| Open? | Scripts and raw results are in a public repository; its licence was not checked [Source](https://github.com/winderai/llm-inference-benchmark). |
| Verdict | Confirmed. The 2.1 s figure is the vLLM 0.30.0 row for Qwen3.8-27B FP8 at 50 requests in flight. A third-party re-analysis of the same raw data gives P50 2.096 s and P99 2.890 s [Source](https://aiinfrainvestor.com/en/research/vllm-sglang-h100-inference-benchmark). |

Qwen3.8-27B at 8 bits (the Qwen FP8 checkpoint on vLLM, SGLang and TensorRT-LLM; Q8_0 GGUF on llama.cpp and Ollama), one H100 [Source](https://winder.ai/vllm-vs-ollama-vs-sglang-llm-inference-comparison):

| Engine (version) | Output tokens/s at 1 / 10 / 50 in flight | Median TTFT at 50 | $ per 1M output tokens at 50 | Weakness reported |
|---|---|---|---|---|
| SGLang 0.5.20, tuned | 81 / 627 / 1,725 | 1.5 s | $0.56 | With default settings it capped itself at 20 running requests: 982 tokens/s and 10 s median TTFT at 50. Fixed with `--max-mamba-cache-size 256 --mem-fraction-static 0.9` |
| vLLM 0.30.0 | 76 / 589 / 1,610 | 2.1 s | $0.60 | Would not start until the sequence limit was lowered (`--max-num-seqs 256`) |
| llama.cpp b11179 | 56 / 138 / 97 | 8.2 s | $10.03 | Re-processes whole prompts on this hybrid architecture |
| Ollama 0.34.4 | 33 / 33 / 33 | 381 s | $29.48 | Serves this architecture one request at a time |
| TensorRT-LLM 1.2.1 | could not load the model | – | – | Version 1.3.0rc28 failed while compiling FP8 kernels |

Llama 3.1 8B (FP16 on the GPU servers, Q8_0 on llama.cpp and Ollama), same machine and load [Source](https://winder.ai/vllm-vs-ollama-vs-sglang-llm-inference-comparison):

| Engine | Output tokens/s at 1 / 10 / 50 in flight | Median TTFT at 50 | $ per 1M output tokens at 50 |
|---|---|---|---|
| vLLM | 150 / 1,235 / 3,688 | 0.68 s | $0.26 |
| SGLang | 154 / 1,233 / 3,617 | 0.73 s | $0.27 |
| TensorRT-LLM | 141 / 1,127 / 3,219 | 0.54 s | $0.30 |
| llama.cpp | 185 / 539 / 703 | 0.98 s | $1.38 |
| Ollama | 79 / 239 / 277 | 1.7 s | $3.50 |

Why Qwen3.8-27B behaves differently from older models: 48 of its 64 layers are linear-attention layers that keep a recurrent state per request, so engines must reserve a state cache per running sequence [Source](https://winder.ai/vllm-vs-ollama-vs-sglang-llm-inference-comparison). A separate report on eight RTX PRO 6000 cards found the same ceiling in SGLang: storing that state in bf16 doubled the available slots and raised throughput at 192 concurrent requests from 3,833 to 7,883 tokens/s [Source](https://helix.ml/blog/the-ceiling-was-a-state-cache).

#### 4.2 Other engine comparisons

| Source and date | Who runs it (stake) | Hardware and model | Engines (versions) | Result | Open? |
|---|---|---|---|---|---|
| TokenWatt report, 2026-10-10 | TokenWatt (benchmark publisher; business model not established) | One H100 SXM; Qwen3-30B-A3B FP8 | vLLM 0.31.0, SGLang 0.5.21 | Throughput meeting the latency target: 3,764 versus 3,814 tokens/s. TTFT p99 401 ms versus 249 ms. Time per output token p99 43.2 ms versus 33.7 ms. Power 0.56 kW versus 0.63 kW | Report only [Source](https://www.tokenwatt.io/reports/h100-qwen3-30b-a3b-vllm-vs-sglang.html) |
| MCMLV1 technical report, November 2026 | Isaac Levinsky, MCMLV1 LLC, an independent engineer who offers contract work | One H100 SXM5 80 GB; gpt-oss-120b; synthetic chat load of about 1,000-token prompts and 1,024 output tokens, 1 to 64 users, three repeats | vLLM 0.33.0, SGLang 0.5.23, TensorRT-LLM 1.4.0rc2, each with and without an FP8 KV cache | See the table below. Accuracy did not differ beyond noise between engines or KV settings (75.4–79.8% on 228 questions) | Report and PDF; tables regenerate from sealed data, but the scripts were not located [Source](https://mcmlv1.com/assets/reports/h100-serving-engines/report) |
| Spheron GPU Benchmarks, finding 3, measured 2026-10-08 | Spheron, a GPU cloud vendor | One B200; Qwen3.8-27B with NVFP4 weights; unique prompts of about 1,000 input and 512 output tokens | vLLM 0.31.0, SGLang 0.5.21 | At 256 concurrent requests: 7,490 versus 7,460 tokens/s; median TTFT 1.0 s versus 2.9 s. From 16 to 64 requests SGLang was 7–13% ahead | Data CC BY 4.0, code MIT, 550 measurements with a load client [Source](https://github.com/spheronai/gpu-benchmarks) |
| ZenML benchmark page (date not captured) | ZenML, an MLOps vendor | One H100; Qwen3.8-27B; replayed coding-agent traffic with long contexts | Stock vLLM and stock SGLang | Median TTFT 8.66 s (vLLM) versus 76.29 s (SGLang); time per output token 53.94 ms versus 22.51 ms. Long-context agent traffic, not a voice workload | Not established [Source](https://www.zenml.io/benchmarks/sglang-vs-vllm) |
| SOTAAZ blog series, 2026-12-03 | SOTAAZ Lab (sells courses, engineering services and GPU templates) | One A100 80 GB PCIe; Qwen3.8-27B; 96 prompts, answers capped at 1,024 tokens | llama.cpp (commit `d35dc4d`), vLLM, SGLang | 32 concurrent requests, 4-bit weights: llama.cpp 151.8 tokens/s with TTFT p95 174 s; vLLM 1,085.8 tokens/s with TTFT p95 1.06 s. llama.cpp opened four request slots by default, so 28 of 32 requests waited. Ollama with `OLLAMA_NUM_PARALLEL=32` reached 243–246 tokens/s | Commands published in the post [Source](https://sotaaz.com/post/serve-ladder-llamacpp-en) |
| Michał Wojdylak blog, 2026-08-28 | Independent individual | One L40S 48 GB (AWS g6e.2xlarge); Qwen3-32B-FP8; 300 streaming chat requests per run | vLLM 0.32.0, SGLang 0.5.9, TensorRT-LLM 1.2.1 | Output tokens/s at 8 / 32 / 64 concurrent: vLLM 119.2 / 230.3 / 228.9; SGLang 118.0 / 282.1 / 283.3; TensorRT-LLM 119.4 / 295.1 / 298.7. Average TTFT at 8 concurrent: 4,202 ms, 2,365 ms and 1,122 ms; at 32 concurrent: 9,181 ms, 9,080 ms and 6,336 ms | Not established [Source](https://michalwojdylak.com/blog/llm-inference-benchmarks-vllm-sglang-tensorrt-llm) |
| Red Hat Developer, 2025-08-08 | Red Hat, which sells a vLLM-based product | One A100 40 GB; Llama 3.1 8B | vLLM 0.9.1, Ollama 0.9.2 | Peak output 793 versus 41 tokens/s; P99 latency 80 ms versus 673 ms at peak throughput | Not established [Source](https://developers.redhat.com/articles/2025/08/08/ollama-vs-vllm-deep-dive-performance-benchmarking) |
| Lamplit Labs blog, posted 2026-10-10 | Lamplit Labs (stake not established) | One H100; Llama 3.1 8B; 128 concurrent chat users | vLLM 0.6.3, TGI 2.4, TensorRT-LLM 0.14 (all 2024-era versions) | TTFT p99 412 ms, 538 ms and 286 ms; output 2,910, 2,340 and 3,870 tokens/s | Not established [Source](https://blogs.lamplitlabs.com/posts/vllm-vs-tgi-vs-tensorrt-llm-serving-latency) |
| arXiv 2511.17593 | Academic | LLaMA-2 7B, 13B and 70B | vLLM, TGI | Peak throughput for the 7B model: vLLM 15,243 tokens/s at 100 concurrent versus TGI 4,156. At 25 users TGI had the lower median TTFT (0.18 s versus 0.24 s for 7B) | Paper [Source](https://arxiv.org/html/2511.17593) |

gpt-oss-120b on one H100, measured at the largest number of users whose requests (2,304 tokens each) fit the engine's KV-cache pool; cost at $5.241 per GPU-hour [Source](https://mcmlv1.com/assets/reports/h100-serving-engines/report):

| Engine | KV-cache pool (tokens) | Users at that load | Output tokens/s | $ per 1M output tokens | Tokens/s per user | Median TTFT at 16 users |
|---|---|---|---|---|---|---|
| vLLM | 113,326 | 32 | 2,020 | $0.72 | 74 | 1.54 s |
| vLLM, FP8 KV cache | 226,708 | 64 | 3,230 | $0.45 | 57 | 1.46 s |
| SGLang | 68,780 | 16 | 1,403 | $1.04 | 91 | 0.49 s |
| SGLang, FP8 KV cache | 137,560 | 32 | 2,152 | $0.68 | 71 | 0.50 s |
| TensorRT-LLM | 291,627 | 64 | 3,025 | $0.48 | 52 | 1.14 s |
| TensorRT-LLM, FP8 KV cache | 585,098 | 64 | 3,284 | $0.44 | 58 | 1.18 s |

Two further findings from the same report: at one user every engine cost $7–8 per million output tokens, and a vLLM server that had reported ready and served warm-up requests still left the GPU idle for about 1 s at a time under 16-user load (8 gaps in a 12 s window), each gap ending in a kernel compilation [Source](https://mcmlv1.com/assets/reports/h100-serving-engines/report).

#### 4.3 TTFT and throughput by GPU and model size

Spheron dedicated endpoints, measured 2026-11-21: vLLM, 32 concurrent requests, 220 input tokens and up to 256 output tokens. Every request used the same prompt, so prefix caching inflates these figures (Section 4.4) [Source](https://github.com/spheronai/gpu-benchmarks).

| Model (precision) | GPU | Output tokens/s at 32 concurrent | Median TTFT |
|---|---|---|---|
| Llama-3.1-8B-Instruct (BF16) | H100 SXM | 4,536 | 56 ms |
| Llama-3.1-8B-Instruct (BF16) | RTX PRO 6000 | 2,490 | 100 ms |
| Llama-3.1-8B-Instruct (BF16) | RTX 4090 | 1,422 | 87 ms |
| Llama-3.1-8B-Instruct (BF16) | RTX 6000 Ada | 1,298 | 201 ms |
| Llama-3.1-8B-Instruct (BF16) | RTX A6000 | 1,045 | 121 ms |
| Qwen3.8-27B-FP8 | B200 | 2,660 | 170 ms |
| Qwen3.8-27B-FP8 | H200 | 2,246 | 316 ms |
| Qwen3.8-27B-FP8 | H100 SXM | 1,831 | 268 ms |
| Qwen3.8-27B-FP8 | RTX PRO 6000 | 1,050 | 366 ms |
| Qwen3.8-27B-FP8 | RTX 6000 Ada | 528 | 1,532 ms |

The same data set reports Llama-3.3-70B FP8 on vLLM at 1,051 tokens/s on one B200 against 727 on one H200 at 16 concurrent requests, and 2,004 against 1,093 at 32 [Source](https://github.com/spheronai/gpu-benchmarks).

A 7B model on three GPUs: vLLM, Qwen2.5-7B, posted on the Hugging Face forum on 2026-11-21 by an individual user [Source](https://discuss.huggingface.co/t/vllm-on-three-gpus-qwen2-5-7b-tokens-per-second-and-cost-per-1m-tokens-on-rtx-a6000-l40s-and-h100/191025).

| GPU | Concurrency | Output tokens/s | Tokens/s per user | Median TTFT | P99 TTFT |
|---|---|---|---|---|---|
| RTX A6000 | 1 | 42 | 43 | 82 ms | 85 ms |
| RTX A6000 | 8 | 307 | 40 | 289 ms | 529 ms |
| RTX A6000 | 32 | 1,012 | 32 | 479 ms | 1,940 ms |
| RTX A6000 | 64 | 1,727 | 32 | 259 ms | 3,347 ms |
| L40S | 1 | 48 | 49 | 48 ms | 49 ms |
| L40S | 8 | 354 | 45 | 161 ms | 299 ms |
| L40S | 32 | 1,082 | 34 | 279 ms | 1,050 ms |
| L40S | 64 | 1,887 | 33 | 146 ms | 2,169 ms |
| H100 PCIe | 1 | 104 | 105 | 25 ms | 26 ms |
| H100 PCIe | 8 | 776 | 100 | 62 ms | 125 ms |
| H100 PCIe | 32 | 2,566 | 87 | 233 ms | 410 ms |
| H100 PCIe | 64 | 4,515 | 79 | 101 ms | 960 ms |

Other single-GPU data points for the models in this report:

| Model and setup | Source | Result |
|---|---|---|
| Qwen3.8-27B NVFP4, one RTX 5090, SGLang, one request at a time, prefix caching on, inside a 30-turn voice benchmark | aiewf-eval, independent of GPU vendors | Time to first answer token: median 101 ms, P95 318 ms [Source](https://github.com/kwindla/aiewf-eval/blob/main/README.md) |
| Qwen3.8-27B FP8, one RTX PRO 6000 Blackwell 96 GB, vLLM 0.27.1, 150-token replies, prefix caching on | ecohash-benchmarks, measured 2026-08-19 | Single stream 43 tokens/s; TTFT p95 198 ms at one request; 32 concurrent requests inside a target of p95 TTFT 1,500 ms and p95 time per token 30 ms [Source](https://github.com/ecohash-ai/ecohash-benchmarks/blob/main/llm/speculative-decoding-qwen3.8-27b.md) |
| Qwen4-35B-A3B and Qwen3.8-27B, FP8, one H200, vLLM, thinking off, 3 draft tokens | Gurubase blog, 2026-12-04 | Single user, English prose with 1,000 tokens in and out: 353 versus 219 tokens/s. Qwen4-35B-A3B TTFT p99 was 102–113 ms at one request and about 2,356–2,445 ms at 128 concurrent [Source](https://gurubase.io/blog/2026/qwen4-35b-a3b-vs-qwen3-8-27b-h200-vllm-sglang-benchmark) |
| Qwen3-30B-A3B-FP8 against Qwen3-32B-FP8 on one L40S, SGLang | Michał Wojdylak, 2026-08-28 | 897.4 tokens/s with 779 ms average TTFT (mixture-of-experts) against 249.1 tokens/s with 12,332 ms (dense) [Source](https://michalwojdylak.com/blog/llm-inference-benchmarks-vllm-sglang-tensorrt-llm) |
| Sarvam-105B-1711 NVFP4 (105B mixture-of-experts, 10.3B active), one B200, vLLM 0.33.0 with the DSpark drafter, thinking on, 128K context | Sarvam model card (vendor) | 1 user: 576 tokens/s per user, TTFT p50 63 ms. 16 users: 229 per user, 86 ms. 64 users: 122 per user, 156 ms p50 and 841 ms p90. 128 users: 80 per user, 211 ms p50 and 1,436 ms p90 [Source](https://huggingface.co/sarvamai/sarvam-105b-1711) |
| Same model, one RTX PRO 6000 Blackwell 96 GB, 500-token replies | Sarvam launch blog (vendor) | 10,000-token prompt: 99 tokens/s per user with one request and 37 with four. 50,000-token prompt: 62 and 14 [Source](https://www.sarvam.ai/blogs/sarvam-105b-1711) |
| Gemma 4 31B in MXFP8 with multi-token prediction, one B200, thinking on | Sarvam launch blog (vendor, competitor's model) | Per user 307 tokens/s at 1 request, 232 at 8, 184 at 16, 119 at 32 and 67 at 64; 2,994 tokens/s per GPU at 64. In BF16: 320 per user at 1 and 1,809 per GPU at 64 [Source](https://www.sarvam.ai/blogs/sarvam-105b-1711) |

#### 4.4 Prefix-cache effects

| Source | Setup | Effect |
|---|---|---|
| Spheron prefix-cache verification | One RTX 4090, Llama-3.1-8B-Instruct, vLLM, 32 concurrent requests, repeated prompt against unique prompts | Short prompts: +12% to +14% output tokens/s and median TTFT about 3.7 to 4.6 times faster. Prompts of about 950 tokens: +54% to +71% tokens/s, because sharing the KV cache avoided preemptions [Source](https://github.com/spheronai/gpu-benchmarks) |
| Hugging Face TGI v3 documentation (vendor-run) | Llama 3.1 8B on four L4 cards, 10 long requests, second run | TGI v3 3.2 s against vLLM 12.5 s; on eight H100 with Llama 3.1 70B, 2 s against 27.5 s. The gain is attributed to caching of long prompt prefixes [Source](https://huggingface.co/docs/text-generation-inference/main/conceptual/chunking) |
| Winder.AI | Qwen3.8-27B on llama.cpp | llama.cpp re-reads whole prompts on this hybrid architecture (it can resume only from a checkpoint), which is one cause of its 8.2 s median TTFT at 50 in flight [Source](https://winder.ai/vllm-vs-ollama-vs-sglang-llm-inference-comparison) |
| Sarvam launch blog (vendor) | Sarvam-105B-1711 on one RTX PRO 6000, 50,000-token prompts, four users | An FP8 KV cache fits 1.9 times as many tokens as BF16; the fourth user waited 6.5 s for the first token with FP8 against 46 s with BF16 [Source](https://www.sarvam.ai/blogs/sarvam-105b-1711) |

#### 4.5 Quantisation: effect on speed and on quality

Spheron Research study 1: Qwen3.8-27B on one RTX PRO 6000 Blackwell 96 GB, vLLM 0.34.0, thinking off, random prompts of 1,024 input and 512 output tokens, prefix caching disabled; measured 2026-11-23. Data CC BY 4.0, scripts MIT [Source](https://github.com/spheronai/research/blob/main/2026-11-23-qwen38-27b-quantization/REPORT.md).

| Metric | BF16 | FP8 | NVFP4 | INT4-AWQ |
|---|---|---|---|---|
| Weights on disk | 55.6 GB | 30.9 GB | 23.4 GB | 21.0 GB |
| GSM8K | 96.1 | 96.2 | 96.2 | 96.1 |
| MMLU-Pro subset | 71.3 | 72.0 | 71.4 | 71.4 |
| MATH-500 | 78.4 | 76.2 | 76.4 | 77.0 |
| IFEval | 81.7 | 81.1 | 83.5 | 83.4 |
| Tokens/s, one user | 26.5 | 45.8 | 59.5 | 69.4 |
| Largest load meeting 20 tokens/s per user and TTFT p95 under 2 s | 4 users, 101 tokens/s | 16 users, 553 tokens/s | 16 users, 700 tokens/s | 4 users, 233 tokens/s |
| At 16 users: total tokens/s | 344 | 553 | 700 | 685 |
| At 16 users: TTFT p50 / p95 | 1.80 s / 2.28 s | 1.12 s / 1.44 s | 0.81 s / 1.05 s | 2.17 s / 2.53 s |
| Peak tokens/s at 128 users | 1,052 | 1,567 | 1,876 | 1,292 |

The study reports no quality difference beyond two paired standard errors on any of the four tests, and notes that Blackwell cards run NVFP4 natively while an H100 has no 4-bit floating-point hardware [Source](https://github.com/spheronai/research/blob/main/2026-11-23-qwen38-27b-quantization/REPORT.md).

Other quality-under-quantisation evidence:

| Source (who) | Model and formats | Measure | Result |
|---|---|---|---|
| aiewf-eval (Section 1.1) | Qwen3.8-27B FP8 hosted against NVFP4 local | Voice benchmark pass rate over 900 turns | 96.0% against 95.1% [Source](https://github.com/kwindla/aiewf-eval/blob/main/README.md) |
| Sarvam model card (vendor) | Sarvam-105B-1711 BF16 against NVFP4 | τ² average; BFCL v4; Indic suite; IFBench | 85.5 / 84.1; 62.4 / 62.7; 79.1 / 78.8; 82.5 / 81.8 [Source](https://huggingface.co/sarvamai/sarvam-105b-1711) |
| SOTAAZ (2026-12-03) | Qwen3.8-27B Q4_K_M on llama.cpp against INT4 on vLLM | GSM8K; MMLU-Pro; KMMLU | 96.8% / 96.8%; 77.6% / 77.1%; 72.4% / 73.0%; all 95% intervals overlap [Source](https://sotaaz.com/post/serve-ladder-llamacpp-en) |
| bartowski GGUF card (community quantiser) | Qwen3.8-27B GGUF | Mean KL divergence from the full model; share of tokens with the same top choice | Q8_0 0.000921, 98.745%; Q6_K 0.002984, 97.388%; Q5_K_M 0.005287, 96.871%; Q4_K_M 0.013878, 94.996%; Q4_0 0.026524, 92.784% [Source](https://huggingface.co/bartowski/Qwen3.8-27B-GGUF) |
| erli.xyz (individual, 2026-08-09) | Qwen3.6-27B across engines | KL divergence; top-1 agreement | Q8_0 on llama.cpp 0.0402, 97.37%; Qwen FP8 on vLLM 0.1244, 94.74%; AWQ INT4 on vLLM 0.2776, 91.27%; NVFP4 (weights 4-bit, activations 16-bit) 0.2807, 91.00%; NVFP4 with 4-bit activations 0.3912, 89.51% [Source](https://erli.xyz/posts/qwen36-27b-quant-comparison) |
| CyberNative labs | Qwen3.6-27B GGUF on 100 selected BFCL V4 cases | Cases passed | Q8_0 94; Q5_K_M 94; Q4_K_M 94; Q3_K_M 92 [Source](https://cybernative.ai/labs/qwen36-27b-bfcl-quantization) |
| gemma-q4-bench (individual; Apache-2.0 repository; 10,800 graded agent tasks, 600 per file) | Gemma 4 26B-A4B and Gemma 4 12B, nine quantisation recipes | Tool-calling accuracy against each model's own BF16 reference | 26B-A4B: 76.0% at 2 bits against 76.2% at BF16 (10.5 GB against 50.5 GB), while its MMLU score fell from 91.1% to 85.7%. 12B: three of four 4-bit recipes show no significant loss; the imatrix 4-bit file is 9.7 points lower; 3-bit is 16.8 points lower; 2-bit is 65.7 points lower, at 8.8% accuracy [Source](https://github.com/moutasemalakkad/gemma-q4-bench) |
| Andrea Zonca blog (individual, 2026-12-15) | Gemma 4 12B, llama.cpp Q4_K_M against vLLM w4a16 | BFCL non-live AST; irrelevance; multi-turn base | 75.65 / 80.58; 72.92 / 76.25; 72.00 / 72.50 [Source](https://www.zonca.dev/posts/2026-12-15-gemma4-12b-bfcl-tool-calling) |
| Sthānika AI MILU report (2026-09-09) | Gemma 3 12B full precision against INT4 | MILU accuracy over 11 languages | 56.41 against 53.94; Odia loses about seven times as much as Bengali [Source](https://sthanika.ai/research/milu-2026) |
| Quesma blog (2026-08-26) | Qwen3.8-27B GGUF | GPQA Diamond | Little difference down to 4 bits, lower at 2 bits, collapse at 1 bit (figures not captured) [Source](https://quesma.com/blog/qwen38-27b-quantizations-benchmarked) |
| Umar Salim blog (2026-08-27) | Qwen3.8-27B GGUF | MBPP+ / HumanEval+ | Q4_K_M 55.0 / 46.3; Q5_K_M 57.7 / 45.7; Q6_K 59.3 / 48.8; Q8_0 56.9 / 45.7 [Source](https://umarsalim.com/blog/quantising-qwen3-8-27b-where-quality-plateaus) |

Speed of GGUF against GPU-server formats on one A100 80 GB, Qwen3.8-27B, single request, decode tokens/s [Source](https://sotaaz.com/post/serve-ladder-llamacpp-en):

| Setting | llama.cpp | vLLM | SGLang |
|---|---|---|---|
| bf16, defaults | 28.1 | 28.4 | 28.9 |
| 4-bit, defaults | 47.9 (Q4_K_M) | 71.9 (INT4) | 73.7 (INT4) |
| 4-bit with a DFlash2 drafter | 138.5 | 211.0 | 177.0 |
| 4-bit with built-in multi-token prediction | 109.1 (7 guesses) | 102.2 (1 guess) | 124.7 (3 guesses) |

On one L40S with Qwen3-32B at 32 concurrent requests on vLLM, 4-bit AWQ and GPTQ gave 332.7 and 342.5 tokens/s against 230.3 for FP8 [Source](https://michalwojdylak.com/blog/llm-inference-benchmarks-vllm-sglang-tensorrt-llm).

#### 4.6 Speculative decoding

| Source (who) | Setup | Effect |
|---|---|---|
| EAGLE-3 paper, NeurIPS 2025 (academic) | RTX 3090, Llama-3.1-8B-Instruct, vLLM, MT-Bench | Throughput relative to no speculation at batch 2 / 8 / 24 / 56: EAGLE-3 1.75 / 1.58 / 1.42 / 1.01 times; EAGLE 1.30 / 1.21 / 1.03 / 0.71 times. The gain shrinks as the batch grows [Source](https://papers.nips.cc/paper_files/paper/2025/file/c7b5a35ea98b62512a869c19ea7b03cb-Paper-Conference.pdf) |
| ecohash-benchmarks, measured 2026-08-19 | One RTX PRO 6000 Blackwell, vLLM 0.27.1, Qwen3.8-27B FP8, built-in multi-token prediction with 3 draft tokens | Single stream 43 to 78 tokens/s. TTFT p95 at one request 198 ms to 179 ms. Concurrency inside the latency target 32 to 64. Speed-up by concurrency on a second load: 2.26 times at 1, 1.97 at 16, 1.73 at 32, 1.45 at 64, 1.22 at 96. KV-cache capacity fell 23% [Source](https://github.com/ecohash-ai/ecohash-benchmarks/blob/main/llm/speculative-decoding-qwen3.8-27b.md) |
| Gurubase blog, 2026-12-04 | One H200, vLLM, Qwen4-35B-A3B FP8, draft tokens 0 to 4 | One user: 239 tokens/s with no drafting, 366 with 1 draft token, 378 with 2, 353 with 3, 316 with 4. At 128 users, tokens/s per GPU: 6,596 with none, 6,739 with 1, 6,212 with 2, 5,813 with 3, 2,745 with 4. Two or more draft tokens reduce throughput at high concurrency [Source](https://gurubase.io/blog/2026/qwen4-35b-a3b-vs-qwen3-8-27b-h200-vllm-sglang-benchmark) |
| Red Hat Developer, 2026-04-16 (sells a vLLM-based product) | vLLM 0.13.0, gpt-oss-120b (MXFP4) with an EAGLE-3 draft model, H200, ShareGPT prompts | Geometric mean over six concurrency levels: output 970.9 to 1,171.7 tokens/s (+20.7%); TTFT P95 7.31 s to 6.52 s; 3 draft tokens were best [Source](https://developers.redhat.com/articles/2026/04/16/performance-improvements-speculative-decoding-vllm-gpt-oss) |
| msinacimen blog, 2026-10-26 (individual) | GLM-5.3-Flash on vLLM | Output tokens/s at 1 / 4 / 16 / 32 concurrent: no speculation 156 / 507 / 1,170 / 1,531; DFlash2 with 5 tokens 371 / 949 / 2,117 / 2,966; multi-token prediction with 3 tokens 310 / 849 / 1,792 / 2,428 [Source](https://msinacimen.me/blog/glm53-speculative-decoding-vllm) |
| Sarvam launch blog (vendor) | Sarvam-105B-1711 NVFP4 on one B200, vLLM 0.33.0, DSpark drafter proposing 7 tokens, thinking on | Tokens/s per user with and without DSpark: 642 against 245 at 1 request (2.6 times); 310 against 145 at 8; 254 against 114 at 16; 182 against 81 at 32; 127 against 60 at 64; 85 against 42 at 128 (2.0 times) [Source](https://www.sarvam.ai/blogs/sarvam-105b-1711) |
| SGLang documentation (project's own figures) | One H100; model not stated beside the table | 158.34 tokens/s without speculation, 244.10 with EAGLE-2, 373.25 with EAGLE-3 [Source](https://docs.sglang.io/docs/advanced_features/speculative_decoding) |
| LMSYS blog, 2026-06-15 (SGLang project) | DFlash drafter for Qwen3.5 397B-A17B | More than 4.3 times baseline and 1.5 times multi-token prediction at concurrency 1 on HumanEval [Source](https://www.lmsys.org/blog/2026-06-15-next-generation-speculative-decoding-dflash-v2) |
| AMD ROCm blog (vendor) | MI355X, EAGLE-3 | 82.7 to 157.0 tokens/s per GPU at concurrency 4 (1.90 times); 533.3 to 901.6 at concurrency 64 (1.69 times) [Source](https://rocm.blogs.amd.com/artificial-intelligence/eagle3-speculative-decoding/README.html) |

#### 4.7 Status of Hugging Face TGI

- The TGI README states that the project "is now in maintenance mode" and recommends vLLM, SGLang, llama.cpp or MLX instead [Source](https://github.com/huggingface/text-generation-inference/blob/main/README.md).
- Hugging Face's Inference Endpoints documentation dates maintenance mode from 11 December 2025 [Source](https://huggingface.co/docs/inference-endpoints/en/engines/tgi).
- The repository was archived by its owner on 21 March 2026; the last release is v3.3.7 of 19 December 2025 [Source](https://github.com/huggingface/text-generation-inference/releases).
- The only TGI comparisons found use 2024-era versions (TGI 2.4 against vLLM 0.6.3) or are Hugging Face's own figures for TGI v3; both are in Sections 4.2 and 4.4.

#### 4.8 InferenceX (formerly InferenceMAX) and MLPerf Inference

| Field | InferenceX | MLPerf Inference (datacenter) |
|---|---|---|
| Who runs it | SemiAnalysis, a semiconductor research firm. Launched as InferenceMAX on 2025-10-09 [Source](http://inferencex.semianalysis.com/blog/inferencemax-open-source-inference-benchmarking). Cost figures use GPU-hour rates from SemiAnalysis' own AI Cloud TCO model [Source](https://inferencex.semianalysis.com/rankings/fastest-gpu-for-gptoss-120b). | MLCommons, an industry consortium. Results are submitted by hardware and cloud vendors for their own systems [Source](https://mlcommons.org/benchmarks/inference-datacenter). |
| What it measures | Tokens/s per GPU against interactivity (tokens/s per user) while sweeping concurrency, plus cost per million tokens from a cost-of-ownership model. The published pages use a single-turn workload of 8,000 input and 1,000 output tokens [Source](https://inferencex.semianalysis.com/run/gptoss-120b-on-h100). | Throughput under fixed latency limits. "Server" and "Interactive" scenarios set 99th-percentile limits on TTFT and time per output token [Source](https://github.com/mlcommons/inference_policies/blob/master/inference_rules.adoc). |
| Snapshot | Pairings page read 2026-12-25; the gpt-oss-120b run pages list runs from 2026-02-05 to 2026-05-31 [Source](https://inferencex.semianalysis.com/run). | v6.1, results published 2026-09-16 [Source](https://mlcommons.org/2026/09/mlperf-inference-v6-1-results). |
| Models | 19 on the pairings page: GLM-5.4, Amazon Ergo, GLM-5.3-Flash, Muse Spark 1.3/Open, DeepSeek V4 Pro, DeepSeek V4.1 Flash, DeepSeek R1, Kimi K3.1 Pro, Kimi K3, Kimi K2.6, GLM-5, GLM-5.3, MiniMax M3, MiniMax M3.1 Flash, MiniMax M2.7, Qwen3.8-Flash-Next, Qwen3.5, gpt-oss-120b and Llama 3.3 70B. No Gemma, Qwen3.8-27B or other dense model at or below 32B [Source](https://inferencex.semianalysis.com/run). | Language models in v6.1: gpt-oss-120b (112 results from 54 systems), Llama 2 70B (87 from 39), Llama 3.1 8B (76 from 31) and DeepSeek-R1 (70 from 32) [Source](https://mlcommons.org/2026/09/chairs-mlperf-inference-v6-1). |
| Open? | Harness in a public repository under Apache-2.0; results re-run continuously [Source](https://github.com/SemiAnalysisAI/InferenceX). | Rules, reference implementations and every submission's configuration are public; raw results are downloadable [Source](https://github.com/mlcommons/inference_results_v6.1/raw/refs/heads/main/summary.xlsx). |

InferenceX figures for gpt-oss-120b in FP4 on vLLM, workload of 8,000 input and 1,000 output tokens. The pages price these figures per million "total tokens" [Source](https://inferencex.semianalysis.com/run/gptoss-120b-on-h100) [Source](https://inferencex.semianalysis.com/run/gptoss-120b-on-b200):

| Target tokens/s per user | H100, tokens/s per GPU | B200, tokens/s per GPU |
|---|---|---|
| 50 | 8,973 | 44,489 |
| 75 | 7,136 | 34,672 |
| 100 | 5,863 | 29,548 |
| 150 | 3,931 | 20,866 |
| 200 | 2,558 | 15,470 |

MLPerf latency limits (99th percentile) that define its scenarios:

| Benchmark | Server or conversational: TTFT / time per output token | Interactive: TTFT / time per output token | Source |
|---|---|---|---|
| Llama 3.1 8B | 2,000 ms / 100 ms | 500 ms / 30 ms | [Source](https://github.com/mlcommons/inference_policies/blob/master/inference_rules.adoc) |
| Llama 2 70B | 2,000 ms / 200 ms | 450 ms / 40 ms | [Source](https://github.com/mlcommons/inference_policies/blob/master/inference_rules.adoc) |
| Llama 3.1 405B | 6,000 ms / 175 ms | 4,500 ms / 80 ms | [Source](https://github.com/mlcommons/inference_policies/blob/master/inference_rules.adoc) |
| DeepSeek-R1 | 2,000 ms / 80 ms | 1,500 ms / 15 ms | [Source](https://mlcommons.org/2026/03/mlperf-inference-gpt-oss/) |
| gpt-oss-120b | 3,000 ms / 80 ms | 2,000 ms / 15 ms | [Source](https://mlcommons.org/2026/03/mlperf-inference-gpt-oss/) |

- Conflict: MLCommons' own article and a v6.1 submission's configuration file give 15 ms per output token for the gpt-oss-120b interactive scenario [Source](https://mlcommons.org/2026/03/mlperf-inference-gpt-oss/) [Source](https://github.com/mlcommons/inference_results_v6.1/blob/main/closed/Cisco/results/C240M8_RTXPro4500_32GBx5_TRT/llama3.1-8b/Interactive/mlperf.conf), while NVIDIA's results page prints "TTFT/TPOT: 2000 ms/20 ms" for the same scenario [Source](https://developer.nvidia.com/ai-hardware-benchmarks?ncid=prsy-161595).
- NVIDIA's per-GPU records from its v5.1 submissions on Blackwell Ultra: Llama 3.1 8B at 18,370 tokens/s offline, 16,099 server and 15,284 interactive; Llama 2 70B at 12,934, 12,701 and 7,856 [Source](https://developer.nvidia.com/blog/nvidia-blackwell-ultra-sets-new-inference-records-in-mlperf-debut).

#### 4.9 OINF (Softcery): per-GPU index with pinned recipes, and a replayed voice-call workload

| Field | Value |
|---|---|
| Who runs it | Softcery OÜ, which describes itself as "a voice AI consultancy for B2B software companies" and runs OINF, "the public index of local AI inference". It sells consulting, a licensed self-hosted conversational stack and reference hardware configurations, so it has a stake in self-hosting; it sells no model [Source](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090). |
| What it measures | For each build (model, quantisation, GPU): TTFT p50 and p90, decode tokens/s per request, total throughput and the VRAM split between weights and KV cache at 1 to 64 concurrent requests. For each quantisation, with thinking off and on: IFBench (300 items), MMLU-Pro (3,005), BFCL (1,014 items in 7 categories, "not the published overall score"), IFEval (541) and GPQA Diamond (198), graded by rules with no LLM judge [Source](https://oinf.org/llms/qwen3-8-27b). |
| Two workloads | Index pages: 1,000 random input tokens and 1,000 output tokens per request, so the prefix cache gives no help [Source](https://oinf.org/llms); the Qwen3.8 27B page shows 10 requests sent at 1 and at 2 concurrent requests, 20 at 4, 40 at 8, 80 at 16, 160 at 32 and 320 at 64, so each one-request percentile rests on 10 requests [Source](https://oinf.org/llms/qwen3-8-27b). Voice article: "the voice call history", warm turns of a real call with a prompt p50 of 8,700 to 10,500 tokens, 80 to 98% of it from the prefix cache, and a reply p50 of about 200 tokens; load steps of 1, 2, 3, 4, 6, 8, 10, 12, 16, 24, 32, 48 and 64 simultaneous requests with 100 requests per step; thinking off [Source](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090). |
| Engine and dates | vLLM v0.31.0 with AIPerf 0.13.0. Voice workload measured 6 to 12 November 2026; article published 2026-11-24; index pages last measured 24 to 27 November 2026; read 2026-12-25 [Source](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090) [Source](https://oinf.org/llms/qwen3-8-27b). |
| GPUs | L4, RTX 3090, RTX 5090, L40S and RTX PRO 6000 [Source](https://oinf.org/llms). |
| Open? | Data under CC BY 4.0. Each model page gives the recipe (engine image digest, weights at a fixed revision, chat template, serve command) and a JSON download; the quality harnesses are pinned public repositories (`bfcl-eval 2026.3.23`, IFBench 0.2.0, lm-evaluation-harness 0.4.13) [Source](https://oinf.org/llms/qwen3-8-27b). |
| How to run | Start vLLM with the page's command. For the 4-bit build on an RTX 3090 it is, among other flags, `vllm serve RedHatAI/Qwen3.8-27B-INT4 --revision 71dface38d4cbfa34121f1d446d4a0fa1025f13c --enable-prefix-caching --tool-call-parser qwen3_coder --enable-auto-tool-choice --reasoning-parser qwen3 --max-model-len 131072 --max-num-seqs 32 --gpu-memory-utilization 0.95`; the L4 recipe uses `--max-model-len 65536`. Drive the server with AIPerf at each concurrency step, then run the pinned harnesses against the same endpoint [Source](https://oinf.org/llms/qwen3-8-27b). |

Voice-call workload on two consumer cards, thinking off. "At 300 ms" and "At 500 ms" are the largest number of simultaneous requests whose p90 TTFT stays within that bound. The quality columns are from the article's run (see the conflict note below) [Source](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090):

| GPU | Build | Quality index | BFCL | IFBench | TTFT p90, 1 request | Decode, 1 request (tokens/s) | At 300 ms | At 500 ms |
|---|---|---|---|---|---|---|---|---|
| RTX 3090, 24 GB | Qwen3.6 27B W4A16 | 67 | 78 | 47 | 438 ms | 45 | 0 | 2 |
| RTX 3090, 24 GB | Qwen3.8 27B W4A16 | 64 | 75 | 44 | 888 ms | 47 | 0 | 0 |
| RTX 3090, 24 GB | Gemma 4 26B-A4B W4A16 | 60 | 64 | 42 | 178 ms | 132 | 8 | 8 |
| RTX 3090, 24 GB | Gemma 4 12B W4A16 | 57 | 64 | 35 | 231 ms | 71 | 8 | 16 |
| RTX 3090, 24 GB | Gemma 4 E4B BF16 | 49 | 54 | 29 | 139 ms | 62 | 24 | 24 |
| RTX 3090, 24 GB | Nemotron 3 Nano 30B-A3B NVFP4 | 49 | 57 | 31 | 271 ms | 194 | 1 | 2 |
| RTX 3090, 24 GB | Gemma 4 E4B W4A16 | 46 | 51 | 30 | 113 ms | 113 | 48 | 48 |
| RTX 3090, 24 GB | PhoneLLM Alpha 1 NVFP4 | 44 | 52 | 28 | 316 ms | 196 | 0 | 4 |
| RTX 5090, 32 GB | Gemma 4 31B W4A16 | 70 | 76 | 53 | 225 ms | 63 | 3 | 3 |
| RTX 5090, 32 GB | Qwen3.6 27B W4A16 | 67 | 78 | 47 | 165 ms | 83 | 2 | 12 |
| RTX 5090, 32 GB | Qwen3.8 27B W4A16 | 64 | 75 | 44 | 348 ms | 86 | 0 | 6 |
| RTX 5090, 32 GB | Qwen3.6 35B-A3B W4A16 | 61 | 70 | 37 | 188 ms | 215 | 1 | 24 |
| RTX 5090, 32 GB | Gemma 4 26B-A4B W4A16 | 60 | 64 | 42 | 104 ms | 211 | 16 | 16 |
| RTX 5090, 32 GB | Gemma 4 12B BF16 | 60 | 66 | 38 | 82 ms | 58 | 4 | 4 |
| RTX 5090, 32 GB | Gemma 4 12B FP8 | 58 | 65 | 37 | 68 ms | 88 | 16 | 16 |
| RTX 5090, 32 GB | Gemma 4 12B W4A16 | 57 | 64 | 35 | 100 ms | 121 | 24 | 24 |
| RTX 5090, 32 GB | Ornith 1.5 35B-A3B NVFP4 | 53 | 69 | 21 | 178 ms | 275 | 12 | 32 |
| RTX 5090, 32 GB | Nemotron 3 Nano 30B-A3B NVFP4 | 49 | 57 | 31 | 144 ms | 334 | 3 | 6 |
| RTX 5090, 32 GB | Nemotron 3.5 Lightning 30B-A3B NVFP4 | 49 | 57 | 29 | 215 ms | 356 | 8 | 64 |
| RTX 5090, 32 GB | Gemma 4 E4B W4A16 | 46 | 51 | 30 | 40 ms | 186 | 48 | 48 |
| RTX 5090, 32 GB | PhoneLLM Alpha 1 NVFP4 | 44 | 52 | 28 | 92 ms | 331 | 32 | 48 |

Points the article makes about these rows [Source](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090):

- Gemma 4 31B (4-bit) on the RTX 5090 holds a p90 of 225 to 235 ms for up to 3 simultaneous requests; at 4 the p90 goes over 1 s [Source](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090).
- Gemma 4 26B-A4B holds 178 to 233 ms from 1 to 8 requests on the RTX 3090 (over 1 s at 10) and 104 to 151 ms from 1 to 16 requests on the RTX 5090 (over 1 s at 24). With this model the RTX 3090 holds KV cache for 110,680 tokens and one request is about 9,800 tokens; the article says it has not measured whether the KV cache causes the jump at 10 [Source](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090).
- Gemma 4 12B at FP8 on the RTX 5090 holds 68 to 110 ms for up to 16 simultaneous requests [Source](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090).
- One model ran per card, no speech-to-text or text-to-speech model shared it, and vLLM took 92 to 95% of the card's memory [Source](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090).
- The quality index is the mean of IFBench, MMLU-Pro and BFCL, each scaled from chance to 100. The quality tests of each quantisation ran once, on an RTX PRO 6000 [Source](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090).
- "A spoken reply uses about 4.5 tokens per second", so every build in the table decodes several times faster than speech; the article tells readers to "pick on TTFT and quality" [Source](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090).
- "Requests at once are not calls": a call has a request in flight only during the LLM part of a turn, and the ratio of calls to simultaneous requests "depends on the length of the turns, and we have not measured it" [Source](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090).
- On llama.cpp the same company measured 91 to 109 ms to the first token for Gemma 4 26B-A4B on an RTX 3090 at 10,000 tokens with 3 slots, and says this does not compare with the 178 ms vLLM row because engine, quantisation, client and percentile differ [Source](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090).

Index workload (1,000 fresh input tokens, 1,000 output tokens), Qwen3.8 27B by GPU and quantisation, measured 24 to 25 November 2026 [Source](https://oinf.org/llms/qwen3-8-27b):

| GPU | Quantisation | TTFT p50 / p90 at 1 request | At 2 | At 4 | At 8 | Decode at 1 request (tokens/s) | Weights | KV-cache capacity (tokens) |
|---|---|---|---|---|---|---|---|---|
| L4, 24 GB | W4A16 | 1,256 / 1,384 ms | 2,462 / 2,605 | 4,764 / 5,148 | 6,085 / 7,842 | 16 | 18.1 GB | 104,261 |
| RTX 3090, 24 GB | W4A16 | 862 / 913 ms | 1,575 / 1,624 | 2,963 / 3,036 | 4,589 / 5,636 | 47 | 18.1 GB | 151,118 |
| RTX 5090, 32 GB | W4A16 | 267 / 287 ms | 498 / 517 | 958 / 1,013 | 1,217 / 1,590 | 86 | 18.1 GB | 341,558 |
| L40S, 48 GB | W4A16 | 357 / 389 ms | 563 / 615 | 1,153 / 1,189 | 2,153 / 2,472 | 44 | 18.1 GB | 698,536 |
| L40S, 48 GB | FP8 | 504 / 539 ms | 851 / 937 | 1,645 / 1,751 | 2,707 / 3,238 | 26 | 30.1 GB | 182,480 |
| RTX PRO 6000, 96 GB | W4A16 | 201 / 215 ms | 318 / 347 | 644 / 667 | 1,387 / 1,407 | 74 | 18.1 GB | 2,116,427 |
| RTX PRO 6000, 96 GB | FP8 | 130 / 142 ms | 218 / 236 | 399 / 409 | 827 / 837 | 51 | 29.7 GB | 885,324 |
| RTX PRO 6000, 96 GB | BF16 | 240 / 240 ms | 373 / 390 | 694 / 715 | 1,379 / 1,396 | 29 | 53.9 GB | 547,049 |

The same pages give the KV-cache cost of this model as 34 MB per 1,000 tokens for the 4-bit build (35 MB on the L4) and 67 MB per 1,000 tokens for FP8 and BF16, and state that vLLM v0.31.0 "reserves 92 % of card memory at start and fills the space after the weights with KV cache" [Source](https://oinf.org/llms/qwen3-8-27b). Gemma 4 26B-A4B (4-bit) on the RTX 3090 under the same workload: TTFT p50 / p90 of 178 / 180 ms at 1 request, 186 / 329 at 2, 467 / 598 at 4 and 757 / 1,130 at 8, with 134 tokens/s at 1 request [Source](https://oinf.org/llms/gemma4-26b-a4b/rtx-3090).

Index table for the RTX PRO 6000 (96 GB), 1 request, thinking off, as read on 2026-12-25 [Source](https://oinf.org/llms):

| Build | Decode (tokens/s) | TTFT p90 (ms) | Quality index | IFBench | MMLU-Pro | BFCL | IFEval | GPQA Diamond | VRAM (GB) |
|---|---|---|---|---|---|---|---|---|---|
| Gemma 4 26B-A4B BF16 | 147 | 73 | 66 | 43 | 82 | 76 | 90 | 74 | 54.7 |
| Gemma 4 26B-A4B FP8 | 207 | 66 | 66 | 42 | 82 | 76 | 89 | 71 | 31.0 |
| Gemma 4 26B-A4B W4A16 | 202 | 61 | 65 | 41 | 81 | 74 | 88 | 71 | 21.1 |
| Qwen3.8 27B BF16 | 29 | 240 | 65 | 39 | 82 | 76 | 80 | 82 | 57.5 |
| Qwen3.8 27B FP8 | 51 | 142 | 65 | 39 | 82 | 76 | 82 | 83 | 33.2 |
| Qwen3.8 27B W4A16 | 74 | 215 | 64 | 38 | 82 | 76 | 83 | 82 | 22.9 |
| Qwen4 35B-A3B BF16 | 209 | 62 | 56 | 21 | 79 | 70 | 79 | 77 | 78.0 |
| Qwen4 35B-A3B FP8 | 230 | 52 | 56 | 23 | 80 | 68 | 79 | 72 | 45.6 |
| Qwen4 35B-A3B NVFP4 | 256 | 44 | 56 | 24 | 78 | 69 | 77 | 71 | 31.7 |
| Gemma 4 E4B BF16 | 130 | 39 | 54 | 30 | 67 | 67 | 85 | 53 | 18.9 |
| Gemma 4 E4B W4A16 | 206 | 41 | 51 | 29 | 65 | 64 | 82 | 55 | 14.6 |
| Nemotron 3.5 Lightning 30B-A3B FP8 | 291 | 89 | 51 | 28 | 66 | 62 | 70 | 64 | 36.6 |
| Nemotron 3.5 Lightning 30B-A3B BF16 | 195 | 67 | 50 | 28 | 64 | 64 | 72 | 62 | 66.0 |

Quality with thinking off and with thinking on, same weights (BF16 unless marked). The ± is the 95% interval of the sample [Source](https://oinf.org/llms/qwen3-8-27b) [Source](https://oinf.org/llms/gemma-4-26b-a4b) [Source](https://oinf.org/llms/gemma-4-e4b):

| Model | Thinking | IFBench | BFCL (7 categories) | IFEval | MMLU-Pro | GPQA Diamond | Reasoning tokens per chat reply (median) |
|---|---|---|---|---|---|---|---|
| Qwen3.8 27B | off | 39.3 ± 5.5 | 75.6 ± 2.5 | 80.4 ± 3.3 | 81.5 ± 1.3 | 81.8 ± 5.4 | 0 |
| Qwen3.8 27B | extra high | 77.0 ± 4.8 | 75.2 ± 2.5 | 91.5 ± 2.4 | 84.0 ± 1.3 | 92.4 ± 3.7 | 2,222 |
| Gemma 4 26B-A4B | off | 43.0 ± 5.6 | 75.6 ± 2.4 | 89.5 ± 2.6 | 82.2 ± 1.3 | 73.7 ± 6.1 | 0 |
| Gemma 4 26B-A4B | on | 77.0 ± 4.8 | 78.3 ± 2.4 | 95.0 ± 1.8 | 83.7 ± 1.3 | 78.8 ± 5.7 | 819 |
| Gemma 4 E4B | off | 30.0 ± 5.2 | 66.9 ± 2.1 | 85.4 ± 3.0 | 67.2 ± 1.6 | 53.0 ± 7.0 | 0 |
| Gemma 4 E4B | on | 33.0 ± 5.3 | 73.7 ± 2.3 | 87.1 (interval not captured) | 68.4 ± 1.6 | 63.1 ± 6.7 | 640 |
| Qwen3.8 27B, W4A16 | off | 37.7 ± 5.5 | 75.7 ± 2.5 | 82.8 ± 3.2 | 81.6 ± 1.3 | 82.3 ± 5.3 | 0 |
| Gemma 4 26B-A4B, W4A16 | off | 41.0 ± 5.6 | 74.4 ± 2.4 | 88.2 ± 2.7 | 81.2 ± 1.3 | 70.7 ± 6.3 | 0 |
| Gemma 4 E4B, W4A16 | off | 29.0 ± 5.1 | 63.7 ± 2.3 | 81.5 ± 3.3 | 65.2 ± 1.6 | 55.1 ± 6.9 | 0 |

- OINF's own comparison page reads the thinking-off rows as follows: Gemma 4 26B-A4B is 9.1 points higher than Qwen3.8 27B on IFEval, and on IFBench, MMLU-Pro, BFCL and GPQA Diamond there is "no lead at 95 % confidence". Per BFCL item Gemma writes 179 tokens and Qwen 288 [Source](https://oinf.org/llms/gemma-4-26b-a4b-vs-qwen3-8-27b).
- Conflict inside this source. The article of 2026-11-24 gives Gemma 4 26B-A4B (4-bit) a BFCL score of 64 ("64.3 on BFCL, on the full set of 1,640 items") and a quality index of 60, and Gemma 4 E4B (4-bit) a BFCL score of 51 [Source](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090). The index pages, whose quality run for the 4-bit Gemma 4 26B-A4B build is dated 27 November 2026 and uses 1,014 items, give 74 ± 2 and a quality index of 65 for the same build, and 63.7 ± 2.3 for Gemma 4 E4B [Source](https://oinf.org/llms/gemma4-26b-a4b/rtx-3090) [Source](https://oinf.org/llms/gemma-4-e4b). The article's 13-point BFCL gap between Gemma 4 26B-A4B and the 27B Qwen models is therefore not present on the current pages. The Qwen3.8 27B figures agree between the two (75 and 75.7). Neither page explains the change. The item counts also differ: the article scored Gemma 4 26B-A4B on the full set of 1,640 items and Qwen3.6 27B on a sample of 210 items (77.5 ± 4.1), and says a 210-item sample has an interval of 4 to 5 points [Source](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090), while the index pages use 1,014 items and state that "a score with no ± ran all items of the benchmark" [Source](https://oinf.org/llms/qwen3-8-27b). The article's links to the index pages for Qwen3.6 27B, Gemma 4 31B and Gemma 4 12B returned HTTP 404 on 2026-12-25, so its rows for those three models could not be checked against the index [Source](https://oinf.org/llms/gemma4-31b/rtx-5090).
- Agreement with other sources on the same card class, Qwen3.8 27B at one request on an RTX PRO 6000: 51 tokens/s at FP8 here, 45.8 in the Spheron study and 43 in ecohash-benchmarks; 29 at BF16 here and 26.5 in the Spheron study; 74 for the 4-bit integer build here and 69.4 for Spheron's INT4-AWQ build (Sections 4.5 and 4.3) [Source](https://oinf.org/llms/qwen3-8-27b).
- For the other two stages on the same card, OINF lists Parakeet TDT 0.6B v3 on the RTX 3090 at 85 ms p90 latency and Qwen3-TTS 1.7B Base at 213 ms p90 to first audio; in the LLM runs no STT or TTS model shared the card [Source](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090).
### Inferences

- For a 27B hybrid model on one H100, about 1.5–2.1 s median TTFT at 50 simultaneous in-flight requests is the measured cost of saturating the card with unique 900-token prompts. A voice deployment should not run at that point. The Spheron study gives a usable planning figure on a 96 GB workstation card: 16 concurrent generations at 0.81 s median TTFT with NVFP4, and 4 with BF16, for 1,024-token unique prompts with caching off. Real voice traffic has a cached system prompt and callers who are silent most of the time, so the number of supported calls per GPU is higher than the number of concurrent generations; no public benchmark measures that ratio.
- Card memory decides whether a dense 27–31B model is usable for voice at all. In the OINF data the same 4-bit Qwen3.8 27B build takes 1,256 ms (L4), 862 ms (RTX 3090), 357 ms (L40S), 267 ms (RTX 5090) and 201 ms (RTX PRO 6000) to the first token for one request with a fresh 1,000-token prompt, and on the 24 GB cards the KV cache left after the weights holds only 104,000–151,000 tokens. With a cached voice history the RTX 5090 serves Gemma 4 31B inside 300 ms for 3 simultaneous requests and the RTX 3090 serves no dense 27B build inside 300 ms. A 24 GB card is therefore a fit for Gemma 4 26B-A4B, Gemma 4 12B or Gemma 4 E4B, and a dense 27–31B model needs 32 GB or more, on this one source.
- Neither vLLM nor SGLang is consistently faster; the choice should rest on model support and defaults. Both needed a non-default setting to serve Qwen3.8-27B well (a sequence limit on vLLM, a state-cache size on SGLang), and SGLang's default cost 43% of throughput in Winder.AI's test. Whichever engine is used should be load-tested with its actual flags.
- llama.cpp and Ollama are suitable for a single-user or development setup and unsuitable for shared production serving of these models: with 32–50 requests they deliver 5 to 50 times less throughput and first-token waits of 8 s to several minutes on the 27B model. Their defaults (four slots in llama.cpp, one in Ollama for this architecture) are the cause.
- Quantising a 27–31B model to FP8 or to a 4-bit format is close to free in quality on every test found, and it is what makes one-GPU serving practical. The risk concentrates in small dense models below 4 bits and in low-resource languages: the Gemma 4 12B collapse at 2–3 bits and the larger Odia loss for Gemma 3 12B both point the same way. For an Indic deployment, quantised quality should be checked in the target languages, not only in English.
- Speculative decoding helps most exactly where a voice agent runs, at low concurrency per GPU: 1.8 to 2.6 times at one request, falling toward 1.2 to 2.0 times at high load, and it can reduce throughput when too many draft tokens are used at high concurrency. It reduces KV-cache capacity, so it trades concurrent calls for speed per call.
- InferenceX and MLPerf are useful for hardware economics of large models, not for choosing or sizing a 27–31B voice LLM. The MLPerf interactive limit for the 8B model (500 ms TTFT, 30 ms per token at the 99th percentile) is the nearest public definition of "interactive" and is close to what a voice agent needs.

### Gaps

- TTFT against concurrency for Gemma 4 31B was found from two sources only: Sarvam, a competing model vendor (B200, thinking on), and the Softcery article (RTX 5090, 4-bit, voice workload). The OINF pages for Qwen3.6 27B, Gemma 4 31B and Gemma 4 12B returned HTTP 404 on 2026-12-25, so the article's rows for those three models could not be cross-checked against the index, and no figure was found for Gemma 4 31B on an L40S, A100, H100 or RTX PRO 6000.
- OINF is the only source found for a 24 GB cloud card (L4). No 2026 measurements were found on A10G or T4, none for Qwen3.5 9B under concurrency on any card, and Gemma 4 12B under concurrency appears only in the Softcery article (RTX 3090 and RTX 5090).
- InferenceX has no dense model at or below 32B; its run pages for gpt-oss-120b printed "0.0 ms" for fastest TTFT, so no usable TTFT was retrieved from it. The crawled copy of its pages carried a banner reading "Unofficial Deployment", although it was served from the semianalysis.com domain.
- MLPerf v6.1 per-system figures were not extracted from the results spreadsheet; only NVIDIA's published v5.1 per-GPU records are quoted.
- A Jarvislabs comparison of vLLM, SGLang and TensorRT-LLM on H100 was found, but the model behind its TTFT table could not be resolved, so it is left out [Source](https://jarvislabs.ai/blog/vllm-sglang-trtllm-comparison).
- The Red Hat 2025 and Lamplit Labs comparisons use engine versions that are one to two years old; they are included only because nothing newer covers TGI or a tuned Ollama on a datacentre GPU.
- Only the Softcery article replays voice-shaped requests (a long cached history and short replies) under concurrency, and it counts simultaneous in-flight requests, not calls; it states that the ratio of calls to requests was not measured. No public benchmark measures many mostly idle sessions with short bursts on any engine, and the aiewf-eval local run is single-stream.
- The two OINF snapshots disagree on BFCL for the Gemma 4 builds (Section 4.9), and each quality test ran once per quantisation, so its quality columns should be treated as provisional.
- The licence of Winder.AI's benchmark repository and the identity and business of the TokenWatt publisher were not verified.

## 5. Indic-language ability of open-weight LLMs (MILU, IndicGenBench, IndicQA, IndicXTREME, Indic leaderboards, vendor evaluations) and tokeniser efficiency

### Takeaway

Gemma 4 31B has the strongest Indic evidence among open-weight models that fit one GPU: 85.29 on MILU and 79.02 on IndicMMLU-Pro (both run by Gnani.ai, a competing model vendor), 78.6 on Sarvam's internal Indic suite against 79.1 for Sarvam-105B-1711 and 64.8 for Qwen3.8-27B, and 68.0 on Sarvam's public Samvaad voice benchmark against 68.7 for Sarvam's own voice fine-tune. Qwen is competitive only with thinking on: Qwen3.6-27B scores 83.84 on MILU with thinking and 67.00 without it in the same independent harness, and a voice agent normally runs with thinking off. The results requested from the earlier pass were retrieved: IndicGenBench, IndicQA, Navarasa and Airavata figures are below, and they show the 2024 Hindi fine-tunes (Airavata, Navarasa 2.0, OpenHathi) scoring below general multilingual models of the same period, so they are not candidates. Gemma 4 and the Sarvam 30B and 105B models need about 1.31 times as many tokens for Hindi as for English, against 1.57 for the GPT-4o and gpt-oss tokeniser, 1.80 for the Mistral family (Sarvam-M, Krutrim-2) and 2.01 for Qwen3.6 and Qwen3.8. The same model's score differs by up to 10 points between runners (Sarvam-30B on MILU: 76.8, 72.99 and 67.15), and almost every 2026 figure for the leading candidates is vendor-run. For a Hindi or Indic agent, read the MILU table in 5.2, Sarvam's tables in 5.6 and the tokeniser table in 5.7.

### Cited Findings

#### 5.1 Benchmark records

| Benchmark | Who runs it (commercial stake) | What it measures and how | Snapshot read | Data, harness and licence |
|---|---|---|---|---|
| MILU | AI4Bharat with IBM Research (academic) [Source](https://sthanika.ai/research/milu-2026) | Multiple-choice knowledge questions in 8 domains and 41 subjects, in 11 languages (ten Indian languages and English) [Source](https://arxiv.org/html/2411.02538v3) | Paper v3 (NAACL 2025); dataset last modified 2026-09-08 | Dataset `ai4bharat/MILU`, CC BY 4.0, gated with automatic approval [Source](https://huggingface.co/api/datasets/ai4bharat/MILU). Runs with the authors' lm-evaluation-harness configuration [Source](https://sthanika.ai/research/milu-2026) |
| MILU 2026 re-run | Sthānika AI, an initiative of PurpleTalk, Hyderabad; independent of the model vendors [Source](https://sthanika.ai/research/milu-2026) | 17 models on the full 79,608-question test set. Two protocols are mixed: generative zero-shot for reasoning and API models, 5-shot log-likelihood for the rest | Report dated 2026-09-09, runs in August 2026 | Configurations and results in a public repository [Source](https://github.com/sthanika-ai/milu-llm-evaluation) |
| IndicGenBench | Google Research India; Google makes Gemma and Gemini [Source](https://arxiv.org/html/2404.16816v2) | Generation in 29 Indic languages: cross-lingual summarisation (CrossSum-In, ChrF), translation (Flores-In, ChrF), and question answering (XQuAD-In, XorQA-In, token F1); one-shot prompts in the paper | Paper (ACL 2024); Kaggle leaderboard "Evaluated on March 2, 2026" with 14 models [Source](https://www.kaggle.com/benchmarks/deepmind/indic-gen-bench) | Data on GitHub and Hugging Face [Source](https://github.com/google-research-datasets/indic-gen-bench). Licences per task: XQuAD-In and Flores-In CC BY-SA 4.0 [Source](https://huggingface.co/api/datasets/google/IndicGenBench_xquad_in), XorQA-In MIT [Source](https://huggingface.co/api/datasets/google/IndicGenBench_xorqa_in), CrossSum-In CC BY-NC-SA 4.0 (non-commercial) [Source](https://huggingface.co/api/datasets/google/IndicGenBench_crosssum_in) |
| IndicXTREME (includes IndicQA, IndicSentiment, IndicCOPA, IndicXNLI, IndicXParaphrase) | AI4Bharat and co-authors (academic) [Source](https://aclanthology.org/2023.acl-long.693) | Nine language-understanding tasks covering 20 languages, 105 evaluation sets, built for zero-shot testing of encoder models [Source](https://aclanthology.org/2023.acl-long.693) | ACL 2023 | Scripts MIT; the README says the new data sets are CC-0 [Source](https://github.com/AI4Bharat/IndicBERT), while the Hugging Face entry for IndicQA lists CC BY 4.0 [Source](https://huggingface.co/api/datasets/ai4bharat/IndicQA) |
| Indic QA Benchmark | IIT Bombay and IBM Research India (academic) [Source](https://aclanthology.org/2025.findings-naacl.141.pdf) | Context-grounded question answering in 11 languages: extractive sets scored by F1, abstractive sets by Rouge-L | Findings of NAACL 2025 | Code and data in a public repository; licence not checked [Source](https://github.com/ayushayush591/IndicQA-Benchmark) |
| IndicMMLU-Pro | University and industry authors [Source](https://aclanthology.org/2026.gem-main.10.pdf) | MMLU-Pro extended to nine Indic languages | GEM 2026 | Described as an open resource; licence not checked [Source](https://aclanthology.org/2026.gem-main.10) |
| IndicParam | IIM Indore and BharatGen [Source](https://vaifive.com/insights/small-language-models-indian-languages) | 13,207 graduate-level multiple-choice questions from UGC-NET papers in 11 low-resource languages plus a Sanskrit–English set. Hindi is not included [Source](https://huggingface.co/datasets/bharatgenai/IndicParam) | EMNLP 2026 | Dataset `bharatgenai/IndicParam`; task available in lm-evaluation-harness [Source](https://github.com/EleutherAI/lm-evaluation-harness/blob/main/lm_eval/tasks/indicparam/README.md). Conflict: the Hugging Face entry says CC BY-NC 4.0 [Source](https://huggingface.co/api/datasets/bharatgenai/IndicParam), the EMNLP paper says CC-BY-4.0 [Source](https://aclanthology.org/2026.emnlp-main.250.pdf) |
| IndicLLMs | Coders GenAI Technologies, Bangalore; no model of its own in the ranking was identified [Source](https://indicllms.com/about) | 19 open models served through Ollama at temperature 0, mostly as 4-bit GGUF files with reasoning off. Product score: a private set of 17 parallel scenarios per language. Knowledge score: 100 MMLU-Indic and 60 IndicMMLU-Pro questions per language. Its index adds two pillars from IndicWiki, a private multiple-choice test in 25 Indian languages | "Updated 27 Nov 2026" [Source](https://indicllms.com/leaderboards) | The product test set and IndicWiki are not published; the harness is identified only by a code hash. No API models are included [Source](https://indicllms.com/methodology) |
| Indic LLM-Arena | AI4Bharat (IIT Madras), supported by Google Cloud [Source](https://ai4bharat.iitm.ac.in/blog/indic-llm-arena) | Blind side-by-side human votes on real prompts in Indian languages, ranked with a Bradley-Terry model | Launched 2025-11-10 | The launch post promises open release of anonymised data and code [Source](https://ai4bharat.iitm.ac.in/blog/indic-llm-arena) |
| Sarvam Indic suite | Sarvam AI, a model vendor | "Sarvam's internal suite of Indian-language tasks, mean rubric score judged by Gemini 3.1 Pro" | Model card of 2026-11-22 | Not public [Source](https://huggingface.co/sarvamai/sarvam-105b-1711) |
| Samvaad bench v2.1 | Sarvam AI, which sells the Samvaad voice-agent platform [Source](https://www.sarvam.ai/blogs/sarvam-105b-1711) | 338 next-turn examples from real voice-agent scenarios in English and 12 Indian languages, often code-mixed. The model must produce a spoken reply, a tool call, or both; about half the turns are tool calls with no speech. Scored by code checks on tool name and arguments and by 3,340 yes/no rubric items read by an LLM judge. Most examples are loan collection and loan sales | Dataset last modified 2026-11-21 | Apache-2.0; the repository holds the data file and the deterministic checker [Source](https://huggingface.co/api/datasets/sarvamai/samvaad-bench-v2.1) |

#### 5.2 MILU

Scores from three runners of 2026 models. The "Protocol" column matters: figures from different runners are not directly comparable. Licence names are those recorded by Artificial Analysis [Source](https://artificialanalysis.ai/leaderboards/models) or stated on the model's own card.

| Model | Licence | MILU, 11-language average | Hindi | Protocol | Who ran it | Source |
|---|---|---|---|---|---|---|
| Gemma 4 31B | Apache 2.0 | 85.29 | not listed | Not stated on the card | Gnani.ai (competing vendor) | [Source](https://huggingface.co/gnani/gnani-evon-v3.3-30B-A3B) |
| Gemma 4 26B-A4B | Apache 2.0 | 82.65 | not listed | Not stated | Gnani.ai | [Source](https://huggingface.co/gnani/gnani-evon-v3.3-30B-A3B) |
| Gnani Evon v3.3 30B-A3B | Apache-2.0 | 78.74 | 81.99 | Not stated | Gnani.ai (own model) | [Source](https://huggingface.co/gnani/gnani-evon-v3.3-30B-A3B) |
| Sarvam-105B (March 2026 release) | Apache-2.0 | 75.71 | 76.95 | Not stated | Gnani.ai | [Source](https://huggingface.co/gnani/gnani-evon-v3.3-30B-A3B) |
| Sarvam-30B | Apache-2.0 | 67.15 | 67.08 | Not stated | Gnani.ai | [Source](https://huggingface.co/gnani/gnani-evon-v3.3-30B-A3B) |
| Qwen3.8-Max (API, proprietary reference) | Proprietary | 89.67 | 91.67 | Generative, zero-shot | Sthānika | [Source](https://github.com/sthanika-ai/milu-llm-evaluation) |
| Qwen3.6-27B, thinking on | Apache 2.0 | 83.84 | 84.77 | Generative, zero-shot, with thinking | Sthānika | [Source](https://sthanika.ai/research/milu-2026) |
| Sarvam-M 24B | Apache 2.0 | 82.44 | 83.70 | Generative, zero-shot, with thinking | Sthānika | [Source](https://sthanika.ai/research/milu-2026) |
| DeepSeek V4-Flash (API) | MIT | 79.51 | not listed | Generative, zero-shot | Sthānika | [Source](https://github.com/sthanika-ai/milu-llm-evaluation) |
| Sarvam-30B | Apache-2.0 | 72.99 | 73.85 | Generative, zero-shot, with thinking | Sthānika | [Source](https://sthanika.ai/research/milu-2026) |
| gpt-oss-20b | Apache 2.0 | 72.22 | 72.31 | Generative, zero-shot, with thinking | Sthānika | [Source](https://sthanika.ai/research/milu-2026) |
| Qwen3.6-27B, thinking off | Apache 2.0 | 67.00 | 67.95 | Generative, zero-shot, thinking off | Sthānika | [Source](https://sthanika.ai/research/milu-2026) |
| Mistral Small 3.1 24B | not recorded | 64.04 | 69.76 | Generative, zero-shot | Sthānika | [Source](https://sthanika.ai/research/milu-2026) |
| Gemma 3 27B | Gemma license | 63.95 | 65.73 | Log-likelihood, 5-shot | Sthānika | [Source](https://sthanika.ai/research/milu-2026) |
| Llama 4 Scout | Llama 4 Community | 63.06 | 64.67 | Log-likelihood, 5-shot | Sthānika | [Source](https://sthanika.ai/research/milu-2026) |
| Gemma 4 12B | Apache 2.0 | 61.12 | 63.10 | Log-likelihood, 5-shot | Sthānika | [Source](https://sthanika.ai/research/milu-2026) |
| Gemma 3 12B | not recorded | 56.41 | 58.26 | Log-likelihood, 5-shot | Sthānika | [Source](https://sthanika.ai/research/milu-2026) |
| Gemma 3 12B, INT4 | not recorded | 53.94 | 56.32 | Log-likelihood, 5-shot | Sthānika | [Source](https://sthanika.ai/research/milu-2026) |
| Qwen3-VL 8B Instruct | not recorded | 50.33 | 50.52 | Log-likelihood, 5-shot | Sthānika | [Source](https://sthanika.ai/research/milu-2026) |
| Phi-4 14B | MIT | 47.55 | 50.50 | Log-likelihood, 5-shot | Sthānika | [Source](https://sthanika.ai/research/milu-2026) |
| Gemma 3 4B | not recorded | 43.03 | 45.52 | Log-likelihood, 5-shot | Sthānika | [Source](https://sthanika.ai/research/milu-2026) |
| Qwen2.5 7B Instruct | not recorded | 41.81 | 42.30 | Log-likelihood, 5-shot | Sthānika | [Source](https://sthanika.ai/research/milu-2026) |
| Sarvam-1 2B | not recorded | 28.63 | 29.10 | Log-likelihood, 5-shot | Sthānika | [Source](https://sthanika.ai/research/milu-2026) |
| Sarvam-30B | Apache-2.0 | 76.8 | not listed | Not stated | Sarvam (own model) | [Source](https://huggingface.co/sarvamai/sarvam-30b) |
| Qwen3-30B-Thinking-2507 | not recorded | 82.6 | not listed | Not stated | Sarvam | [Source](https://huggingface.co/sarvamai/sarvam-30b) |
| GLM 4.7 Flash | not recorded | 75.6 | not listed | Not stated | Sarvam | [Source](https://huggingface.co/sarvamai/sarvam-30b) |
| GPT-OSS-20B | Apache 2.0 | 73.7 | not listed | Not stated | Sarvam | [Source](https://huggingface.co/sarvamai/sarvam-30b) |
| OLMo 3.1 32B Think | not recorded | 69.9 | not listed | Not stated | Sarvam | [Source](https://huggingface.co/sarvamai/sarvam-30b) |
| "Gemma 27B It" | not recorded | 69.2 | not listed | Not stated | Sarvam | [Source](https://huggingface.co/sarvamai/sarvam-30b) |
| Mistral-3.2-24B | not recorded | 67.9 | not listed | Not stated | Sarvam | [Source](https://huggingface.co/sarvamai/sarvam-30b) |
| Nemotron-3-Nano-30B-A3B | NVIDIA Nemotron Open Model License | 64.8 | not listed | Not stated | Sarvam | [Source](https://huggingface.co/sarvamai/sarvam-30b) |

Rows from the original MILU paper (2024 models), for the older Indic models the task names [Source](https://arxiv.org/html/2411.02538v3):

| Model | 11-language average | Hindi |
|---|---|---|
| GPT-4o (proprietary reference) | 74.74 | 78.62 |
| Gemini-1.5-Pro (proprietary reference) | 67.72 | 70.63 |
| Llama-3.1-70B | 64.37 | 66.97 |
| gemma-2-27b | 60.54 | 64.33 |
| gemma-2-27b-it | 56.98 | 61.25 |
| gemma-2-9b | 52.06 | 56.24 |
| Krutrim-spectre-v2 (closed) | 42.34 | 45.39 |
| Llama-3.1-8B | 38.67 | 42.69 |
| Navarasa-2.0 (Gemma 7B fine-tune) | 38.64 | 39.86 |
| Nemotron-4-Mini-Hindi-4B-Base | 33.03 | 51.42 |
| sarvam-1 | 30.25 | 33.05 |

- In the paper's table of Hindi-only models (average over eight domains), OpenHathi-7B-Hi scores 29.17, Airavata 28.67, Gajendra-v0.1 28.51 and ProjectIndus 25.18 [Source](https://aclanthology.org/2025.naacl-long.507.pdf).
- Gap between English and the Indic languages in the Sthānika run: 3.17 points for Qwen3.6-27B with thinking on (86.09 against 82.92) and 12.18 points with thinking off (76.99 against 64.81); 11.17 for Gemma 3 27B (72.50 against 61.33); 11.50 for Gemma 4 12B (69.99 against 58.49); 23.95 for Phi-4 14B (66.59 against 42.64) [Source](https://sthanika.ai/research/milu-2026).
- Gnani's card compares its model with hosted models "on identical items and prompts": Hindi 81.99 for Gnani, 82.29 for gpt-5.4-nano and 76.02 for DeepSeek-V4-Flash [Source](https://huggingface.co/gnani/gnani-evon-v3.3-30B-A3B).
- The only MILU figure found for Qwen3.8-27B is a community quantisation with a trimmed vocabulary: 78.5 macro average on 30 questions per language at Q4_K_M (95% interval 73.7 to 82.6), Hindi 76.7 [Source](https://huggingface.co/Aaravomega/Qwen3.8-27B-EnIndic-Trim-GGUF).
- Proprietary reference: an aggregator lists Claude Fable 5.2 and Claude Opus 5.6 at 94.1% and Claude Sonnet 5.6 at 93.2% on MILU, citing an Anthropic system card of 2026-11-09 [Source](https://llmlearner.com/rankings/milu).

Conflicts on MILU:

- Sarvam-30B: 76.8 on Sarvam's own card [Source](https://huggingface.co/sarvamai/sarvam-30b), 72.99 in the independent Sthānika run of a GGUF build [Source](https://sthanika.ai/research/milu-2026), and 67.15 on the card of its competitor Gnani [Source](https://huggingface.co/gnani/gnani-evon-v3.3-30B-A3B).
- Gemma 27B: Sarvam lists "Gemma 27B It" at 69.2 [Source](https://huggingface.co/sarvamai/sarvam-30b); Sthānika measures Gemma 3 27B at 63.95 with 5-shot log-likelihood scoring [Source](https://sthanika.ai/research/milu-2026).
- gpt-oss-20b agrees across two runners: 73.7 (Sarvam) [Source](https://huggingface.co/sarvamai/sarvam-30b) and 72.22 (Sthānika) [Source](https://sthanika.ai/research/milu-2026).

#### 5.3 IndicGenBench

Paper results, averaged over the languages (2024 models; one-shot) [Source](https://arxiv.org/html/2404.16816v2):

| Model | CrossSum-In (ChrF) | Flores-In, English to Indic / Indic to English (ChrF) | XQuAD-In (F1) | XorQA-In-Xx (F1) | XorQA-In-En (F1) |
|---|---|---|---|---|---|
| LLaMA-7B | 3.7 | 11.5 / 21.6 | 3.8 | 7.4 | 10.4 |
| LLaMA-13B | 4.1 | 13.3 / 24.1 | 4.5 | 10.4 | 12.1 |
| LLaMA-65B | 4.6 | 18.1 / 32.7 | 7.1 | 16.5 | 16.3 |
| BLOOM-7B | 3.8 | 18.3 / 31.2 | 13.8 | 7.9 | 23.6 |
| BLOOMZ-7B | 1.2 | 40.8 / 48.4 | 53.7 | 7.0 | 49.0 |
| Gemma-7B-PT | 0.0 | 32.1 / 50.4 | 0.5 | 11.7 | 23.8 |
| Gemma-7B-IT | 11.6 | 18.6 / 29.2 | 35.3 | 13.5 | 24.8 |
| GPT-3.5 (proprietary) | 16.3 | 29.2 / 47.7 | 33.2 | 21.6 | 35.5 |
| GPT-4 (proprietary) | 17.6 | 32.1 / 54.5 | 55.7 | 23.4 | 46.0 |
| PaLM-2-L (proprietary) | 21.2 | 47.5 / 65.1 | 69.3 | 37.4 | 55.9 |

Airavata on IndicGenBench (paper Table 8, Hindi row) [Source](https://aclanthology.org/2024.acl-long.595.pdf):

| Model | CrossSum-In | Flores-In, English to Hindi | XQuAD-In | XorQA-In-Xx | XorQA-In-En |
|---|---|---|---|---|---|
| Airavata | 0.3 | 55.9 | 48.7 | 46.8 | 31.6 |
| LLaMA | 6.0 | 19.0 | 16.6 | 30.3 | 19.4 |
| BLOOMZ | 1.1 | 66.8 | 64.3 | 18.6 | 67.6 |

In the Bengali row of the same table Airavata scores 0.0, 8.5, 6.5, 0.2 and 33.8, so it is usable only for Hindi [Source](https://aclanthology.org/2024.acl-long.595.pdf).

Kaggle leaderboard, average of the four dimensions, "Evaluated on March 2, 2026", 14 models [Source](https://www.kaggle.com/benchmarks/deepmind/indic-gen-bench):

| Model | Open weights | Score |
|---|---|---|
| Gemini 2.5 Pro | no | 77 |
| Claude Sonnet 4.5 | no | 61 |
| Gemini 3 Pro Preview | no | 60 |
| Gemini 2.5 Flash | no | 57 |
| Claude Opus 4.1 | no | 55 |
| GPT-5 | no | 52 |
| Grok 4 | no | 52 |
| o3 | no | 50 |
| Qwen 3 235B A22B Instruct | yes | 49 |
| GPT-4.1 | no | 44 |
| o4 mini | no | 42 |
| gpt-oss-120b | yes | 39 |
| Sarvam M | yes | 37 |
| gpt-oss-20b | yes | 35 |

The Kaggle page states that DeepSeek results are not reported because of severe instruction-following failures, and it lists no Gemma or Llama model [Source](https://www.kaggle.com/benchmarks/deepmind/indic-gen-bench).

IndicGenBench tasks and related tests for 2026 models, run by Gnani.ai for its model card (vendor-run; a dash means the card gives no value) [Source](https://huggingface.co/gnani/gnani-evon-v3.3-30B-A3B):

| Test (metric) | Gemma 4 31B | Gemma 4 26B-A4B | Sarvam-105B | Sarvam-30B | Gnani Evon v3.3 30B-A3B |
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

#### 5.4 IndicQA and the IndicXTREME tasks: Airavata, Navarasa, OpenHathi, Nemotron-Mini-Hindi, Krutrim

Indic QA Benchmark, zero-shot, extractive F1 / abstractive Rouge-L (paper Table 6) [Source](https://aclanthology.org/2025.findings-naacl.141.pdf):

| Row | Bloomz | Gemma-Instruct (7B) | Llama-3-Instruct | Airavata | Aya-8-Instruct |
|---|---|---|---|---|---|
| Hindi | 62.88 / 9.06 | 18.54 / 7.61 | 14.95 / 7.21 | 44.35 / 7.21 | 55.17 / 8.02 |
| Bengali | 44.75 / 8.27 | 13.03 / 11.66 | 17.89 / 3.90 | 6.58 / 4.38 | 29.79 / 8.27 |
| Telugu | 44.42 / 8.98 | 10.85 / 7.53 | 15.04 / 4.13 | 4.43 / 3.48 | 18.82 / 7.61 |
| Average of 11 languages | 46.42 / 8.73 | 11.41 / 8.08 | 14.60 / 3.57 | 9.12 / 4.03 | 26.92 / 8.15 |

Indic QA Benchmark, zero-shot on a subset (MLQA, NQ-open and synthetic data), extractive F1 / abstractive Rouge-L (paper Table 5). This is the only table with Navarasa 2.0, and it prints no average row [Source](https://aclanthology.org/2025.findings-naacl.141.pdf):

| Language | Llama-3.1 Instruct | Gemma-2-it | Navarasa-2.0 (7B) | Mistral-NeMo | Aya-101 |
|---|---|---|---|---|---|
| Hindi | 25.31 / 3.93 | 10.63 / 2.64 | 31.31 / 5.62 | 46.76 / 2.03 | 70.45 / 2.43 |
| Bengali | 15.96 / 3.69 | 5.33 / 1.98 | 19.14 / 3.59 | 25.35 / 1.57 | 57.64 / 3.79 |
| Marathi | 24.37 / 4.68 | 8.48 / 2.65 | 22.90 / 2.78 | 39.98 / 1.28 | 58.98 / 3.34 |
| Gujarati | 12.73 / 5.80 | 6.19 / 3.37 | 30.77 / 6.01 | 24.08 / 2.61 | 61.42 / 5.84 |
| Tamil | 13.95 / 6.23 | 5.75 / 2.97 | 18.67 / 6.57 | 28.04 / 2.40 | 58.27 / 7.07 |
| Telugu | 10.33 / 5.32 | 4.09 / 2.19 | 21.94 / 5.89 | 22.13 / 1.66 | 56.60 / 7.29 |
| Kannada | 6.37 / 4.46 | 3.35 / 1.85 | 24.55 / 4.99 | 21.31 / 1.24 | 55.21 / 4.23 |
| Malayalam | 14.56 / 5.88 | 4.42 / 2.10 | 28.40 / 5.21 | 31.61 / 2.13 | 55.52 / 5.25 |
| Punjabi | 10.25 / 4.21 | 3.59 / 1.73 | 25.84 / 5.88 | 32.04 / 2.42 | 64.19 / 6.01 |
| Odia | 14.56 / 5.04 | 2.99 / 0.95 | 20.75 / 3.12 | 0.26 / 0.60 | 48.82 / 3.23 |
| Assamese | 13.82 / 3.33 | 3.43 / 1.32 | 21.59 / 3.27 | 21.29 / 0.93 | 43.38 / 3.15 |

- The paper's own reading: Airavata "improves over OpenHathi for Hindi language but suffers poorly for other Indian languages", and base Gemma-2 "is the clear winner across most languages and tasks" among the base models. In zero-shot extractive Hindi (Table 7, direct inference) the base models score 44.46 for Gemma-2, 41.53 for Llama-3, 34.37 for Gemma, 21.69 for Bloom and 11.83 for OpenHathi [Source](https://aclanthology.org/2025.findings-naacl.141.pdf).

Hindi tasks for instruction-tuned models, from NVIDIA's Nemotron-Mini-Hindi paper (vendor-authored; zero-shot unless stated) [Source](https://aclanthology.org/2025.indonlp-1.6.pdf):

| Task (metric) | Nemotron-Mini-Hindi-4B | Nemotron-Mini-4B | Airavata | Navarasa 2B | Gemma-2 2B | Navarasa 7B | Llama-3.1 8B | Gemma-2 9B |
|---|---|---|---|---|---|---|---|---|
| IndicSentiment (F1) | 97.62 | 90.01 | 95.81 | 93.62 | 94.32 | 95.99 | 98.59 | 99.09 |
| IndicCopa (F1) | 80.1 | 66.01 | 63.75 | 38.83 | 27.64 | 62.59 | 59.08 | 89.89 |
| IndicXNLI (F1) | 53.77 | 39.25 | 73.26 | 16.67 | 17.33 | 38.19 | 31.27 | 39.71 |
| IndicXParaphrase (F1) | 67.93 | 83.74 | 76.53 | 43.82 | 43.06 | 44.58 | 77.72 | 61.38 |
| IndicQA with context, 1-shot (F1) | 37.51 | 42.56 | 37.69 | 3.3 | 62.95 | 19.09 | 40.03 | 59.83 |
| MMLU translated to Hindi (accuracy) | 50.5 | 38.66 | 34.96 | 23.1 | 39.39 | 40 | 45.85 | 57.35 |
| IndicQuest, Hindi (judge score 1–5) | 4.15 | 2.72 | 3.1 | 3.18 | 3.58 | 3.6 | 4.02 | 4.23 |
| SubjectiveEval, Hindi (judge score 1–5) | 4.35 | 1.64 | 2.24 | 1.75 | 3.66 | 2.97 | 3.98 | 4.5 |

Airavata's own paper (AI4Bharat). Column order follows the primary source: OpenHathi, Llama-2 7B Chat with translate-test, Airavata [Source](https://arxiv.org/html/2401.15006):

| Task | OpenHathi | Llama-2 7B Chat (translate-test) | Airavata |
|---|---|---|---|
| IndicSentiment, 0-shot F1 | 72.89 | 97.85 | 95.81 |
| IndicCopa, 0-shot F1 | 68.69 | 76.53 | 63.75 |
| IndicXNLI, 0-shot F1 | 16.67 | 23.67 | 73.26 |
| IndicXParaphrase, 0-shot F1 | 71.72 | 9.54 | 76.53 |
| IndicQA without context, 1-shot F1 | 17 | 4.58 | 21.01 |
| IndicQA with context, 1-shot F1 | 20.69 | 19.59 | 37.69 |
| English to Hindi translation, Flores, 0-shot chrF++ | 55.41 | – | 54.82 |

Krutrim-2 12B Instruct (Ola Krutrim; built on Mistral-NeMo; "Krutrim Community License"; vendor-reported) [Source](https://huggingface.co/krutrim-ai-labs/Krutrim-2-instruct):

| Test | Krutrim-1 7B | Mistral-NeMo 12B Instruct | Krutrim-2 12B | Llama-3.3-70B | Gemini-1.5 Flash | GPT-4o |
|---|---|---|---|---|---|---|
| IndicSentiment (accuracy) | 0.65 | 0.70 | 0.95 | 0.96 | 0.99 | 0.98 |
| IndicCOPA (accuracy) | 0.51 | 0.58 | 0.80 | 0.83 | 0.88 | 0.91 |
| IndicXParaphrase (accuracy) | 0.67 | 0.74 | 0.88 | 0.87 | 0.89 | 0.91 |
| IndicXNLI (accuracy) | 0.47 | 0.54 | 0.55 | 0.61 | 0.70 | 0.75 |
| IndicQA, 0-shot (BERTScore) | 0.90 | 0.90 | 0.91 | 0.89 | 0.94 | 0.93 |
| CrossSum-In, 1-shot (chrF++) | 0.04 | 0.17 | 0.21 | 0.26 | 0.24 | 0.24 |
| Flores-In, English to Indic (chrF++) | 0.41 | 0.34 | 0.48 | 0.46 | 0.47 | 0.48 |
| English IFEval | 0.27 | 0.46 | 0.73 | 0.92 | – | 0.84 |

- Navarasa 2.0 is a Gemma 7B and 2B fine-tune on 15 Indian languages released in March 2024 [Source](https://ravidesetty.medium.com/introducing-navarasa-2-0-indic-gemma-7b-2b-instruction-tuned-model-on-15-indian-languages-31f6565b2750). The benchmark results found for it are the three sets above: MILU 38.64, the Indic QA Benchmark subset, and the Hindi task table.
- Sarvam's blog for its 2B model reports English-to-Indic translation on Flores (chrF++, average): Sarvam-1 39.83, Llama-3.1-8B 34.23, Llama-3.2-3B 27.14, Gemma-2-2B 26.62 [Source](https://www.sarvam.ai/blogs/sarvam-1).

#### 5.5 Indic leaderboards for current open models

IndicLLMs index, run of 27 November 2026. All models were served through Ollama, mostly as 4-bit GGUF files, with reasoning off where the model allows it. Gemma 4 31B is not in this run [Source](https://indicllms.com/intelligence-index):

| Model | Index | Applied (product tasks) | Knowledge | Language | Reasoning |
|---|---|---|---|---|---|
| Gemma 4 26B A4B | 83.3 | 98.4 | 53.6 | 86.4 | 94.9 |
| Qwen3.8 27B | 82.6 | 98.3 | 52.6 | 84.4 | 95.1 |
| Gemma 4 12B | 77.5 | 95.8 | 46.6 | 82.6 | 85.0 |
| Sarvam-M 24B | 76.8 | 98.5 | 43.1 | 84.6 | 80.9 |
| Qwen3.5 9B | 76.6 | 95.2 | 43.5 | 80.4 | 87.2 |
| Nemotron 3.5 Bolt E4B | 74.5 | 97.7 | 43.5 | 77.7 | 79.2 |
| Gemma 4 E4B | 74.3 | 98.8 | 41.9 | 77.4 | 79.2 |
| Ministral 3 14B | 71.4 | 94.0 | 41.0 | 79.7 | 70.8 |
| Qwen3.5 4B | 69.3 | 91.9 | 38.5 | 73.7 | 73.2 |
| Krutrim-2 12B Instruct | 69.2 | 96.5 | 34.9 | 83.3 | 62.1 |

IndicLLMs scores by task, six-language averages [Source](https://indicllms.com/):

| Model | Retrieval Q&A | Tool calling | Support routing | Support reply | Summarisation | MMLU-Indic | IndicMMLU-Pro |
|---|---|---|---|---|---|---|---|
| Gemma 4 E4B | 100.0 | 100.0 | 100.0 | 95.8 | 97.9 | 47.3 | 31.3 |
| Sarvam-M 24B | 100.0 | 95.8 | 100.0 | 96.9 | 100.0 | 47.0 | 35.0 |
| Gemma 4 26B A4B | 100.0 | 100.0 | 100.0 | 95.9 | 95.8 | 57.3 | 44.6 |
| Qwen3.8 27B | 100.0 | 100.0 | 100.0 | 91.6 | 100.0 | 58.2 | 42.1 |
| Nemotron 3.5 Bolt E4B | 100.0 | 100.0 | 100.0 | 88.6 | 100.0 | 48.2 | 33.3 |
| Gemma 4 E2B | 100.0 | 95.8 | 100.0 | 89.6 | 100.0 | 32.5 | 18.4 |
| Krutrim-2 12B Instruct | 100.0 | 100.0 | 100.0 | 99.0 | 83.3 | 41.3 | 22.1 |
| Gemma 4 12B | 97.6 | 100.0 | 100.0 | 78.7 | 99.0 | 55.3 | 28.4 |
| Qwen3.5 9B | 85.7 | 100.0 | 100.0 | 90.6 | 100.0 | 47.3 | 35.9 |
| Ministral 3 14B | 100.0 | 100.0 | 100.0 | 82.3 | 87.5 | 45.3 | 32.1 |

- The IndicLLMs tool-calling task has four items per language, and ten of the sixteen models listed score 100.0, so it does not separate the leading models. BharatGPT 3B scores 20.8 and Param-1 2.9B scores 0.0 [Source](https://indicllms.com/tasks/tool-calling).

An earlier run of 22 November 2026 published on suhasbhairav.com, with the same score structure (16 models, six languages, all through Ollama), includes Gemma 4 31B. Hindi rows [Source](https://suhasbhairav.com/india/indic-llm/leaderboard):

| Model | Product score | Knowledge score | Tokens per Hindi word | Tokens/s | First token | Memory |
|---|---|---|---|---|---|---|
| Gemma 4 31B | 100.0 | 61.4 | 1.54 | 9 | 1.95 s | 23.3 GB |
| Gemma 4 26B A4B | 100.0 | 58.5 | 1.54 | 48 | 0.52 s | 17.5 GB |
| Gemma 4 E4B | 100.0 | 44.5 | 1.54 | 67 | 0.16 s | 9.6 GB |
| Sarvam-M 24B (Q4_K_M) | 98.8 | 43.5 | 2.10 | 10 | 1.08 s | 14.0 GB |
| Krutrim-2 12B | 98.8 | 32.0 | 2.10 | not captured | not captured | not captured |
| Aya Expanse 8B | 97.1 | 35.0 | 3.26 | not captured | not captured | not captured |
| Llama 3.1 8B | 95.9 | 31.5 | 2.51 | not captured | not captured | not captured |
| Qwen3 8B | 89.6 | 35.5 | 4.50 | not captured | not captured | not captured |
| Nemotron-4 Mini Hindi 4B | 61.4 | 26.1 | 1.93 | not captured | not captured | not captured |

Other leaderboards:

- Indic LLM-Arena. The primary site at arena.ai4bharat.org, as crawled on 2026-12-15, is titled "voiceofindia.ai" and shows live leaderboards for speech-to-text, text-to-speech, speech-to-speech and text-to-image, with "LLM Chat" and "Agent Tool Use" marked "Soon" [Source](https://arena.ai4bharat.org/#/leaderboard). A secondary snapshot dated 2026-10-19 lists 27 models with GPT-5.2 first at 1,314, OpenAI and Google models in the top 11, and Qwen3-Next-80B as the best open-weight model at 1,156, ahead of Llama-4-Maverick at 1,108 [Source](https://aiadoption.org/data/indic-llm-arena-scores).
- IndicMMLU-Pro paper baselines for Hindi: GPT-4o 44.80, GPT-4o mini 32.33, Llama-3.1-8B 18.61 [Source](https://aclanthology.org/2026.gem-main.10.pdf). Conflict for a 2026 model: Gemma 4 26B-A4B scores 70.34 in Gnani's run [Source](https://huggingface.co/gnani/gnani-evon-v3.3-30B-A3B) and 44.6 in the IndicLLMs run of 60 questions per language with a 4-bit file and reasoning off [Source](https://indicllms.com/leaderboards).
- IndicParam (low-resource languages; Hindi not included). The EMNLP paper reports Gemini-2.5 at 58% average accuracy, GPT-5 at 45 and DeepSeek-3.2 at 43.1 across 20 models [Source](https://aclanthology.org/2026.emnlp-main.250.pdf). A third-party re-run on the same 13,207 questions with vLLM at temperature 0 gives Gemma-4-31B-it 46.48% and Gemma-4-26B-A4B-it 42.55%, against 37.3% for Gemma 3 27B, 30.8% for Sarvam-30B and 28.7% for Param2-17B in that author's earlier snapshot [Source](https://medium.com/@indiai/gemma-4-on-indicparam-a-leaderboard-update-d38b5c5088f7). Scores from the paper for other open models, as tabulated by an aggregator: Qwen3-30B-A3B 38.7, gpt-oss-120b 38.3, Llama 3.3 70B 37.9, Gemma 3 27B 37.4, Gemma 3 12B 35.6, Mistral Small 3.1 32.6, Qwen3-32B 31.2, Qwen3-4B 29.8, Gemma 3 4B 28.9, Llama 3.1 8B 28.7 [Source](https://www.benchmarkalmanac.com/benchmarks/indicparam).

#### 5.6 Sarvam's evaluations, including the only public Indic voice-agent benchmark

All figures in this sub-section are Sarvam's own runs. The card states that the general scores were measured with thinking on, at temperature 1.0, as the mean of four samples, with open models served on vLLM and API models called at high reasoning effort [Source](https://huggingface.co/sarvamai/sarvam-105b-1711).

| Test | Sarvam-105B-1711 (BF16) | Sarvam-105B-1711 (NVFP4) | Gemma 4 31B | Qwen3.8 27B | Nemotron 3 Super 120B | Mistral Small 4 | GPT-6 Luna (proprietary) | Gemini 3.5 Flash-Lite (proprietary) |
|---|---|---|---|---|---|---|---|---|
| Indic suite (internal, rubric score) | 79.1 | 78.8 | 78.6 | 64.8 | 39.5 | 44.3 | 80.9 | 79.7 |
| IFEval | 96.5 | 96.4 | 94.7 | 94.0 | 90.8 | 82.3 | 88.4 | 95.6 |
| IFBench | 82.5 | 81.8 | 77.8 | 79.6 | 70.9 | 41.0 | 57.3 | 73.5 |
| τ²-bench average | 85.5 | 84.1 | 81.1 | 85.8 | 77.5 | 55.3 | 77.5 | 83.1 |
| BFCL v4 overall | 62.4 | 62.7 | 68.8 | 71.6 | 55.4 | 55.0 | 60.0 | 67.8 |
| MMLU-Pro | 85.2 | 85.0 | 88.1 | 86.9 | 85.1 | 80.6 | 87.0 | 88.1 |

Source for the table: [Source](https://huggingface.co/sarvamai/sarvam-105b-1711). The February 2026 Sarvam-105B checkpoint scored 30.1 on the same Indic suite [Source](https://www.sarvam.ai/blogs/sarvam-105b-1711).

Samvaad bench v2.1, thinking off [Source](https://www.sarvam.ai/blogs/sarvam-105b-1711):

| Model | Samvaad bench |
|---|---|
| Sarvam-105B-1711, voice fine-tune (scored in NVFP4) | 68.7 |
| Gemma 4 31B | 68.0 |
| Sarvam-105B-1711 (released checkpoint) | 57.9 |
| Nemotron 3 Super | 43.3 |

- Earlier Sarvam cards (March 2026, vendor-run): Sarvam-30B scores 45.7 on the τ²-bench average against 79.5 for GLM 4.7 Flash and 48.7 for GPT-OSS-20B [Source](https://huggingface.co/sarvamai/sarvam-30b); Sarvam-105B scores 68.3 against 65.8 for GPT-OSS-120B [Source](https://huggingface.co/sarvamai/sarvam-105b).
- Sarvam's public Hugging Face repositories, read on 2026-12-25, include `sarvam-105b-1711` and `sarvam-105b-1711-bf16` but no voice fine-tune [Source](https://huggingface.co/sarvamai).
- Samvaad bench splits into 158 speech-only turns, 146 silent tool calls and 34 turns with both speech and a tool call, with 620 deterministic checks [Source](https://huggingface.co/datasets/sarvamai/samvaad-bench-v2.1).
- Gnani's card says of its own model that tool use is an "active area of development" [Source](https://huggingface.co/gnani/gnani-evon-v3.3-30B-A3B).

#### 5.7 Tokeniser efficiency for Indian languages

Token count relative to the same content in English, by tokeniser family (AIM Research, published 2026-12-07) [Source](https://aimresearch.co/benchmarks/indic-token-tax):

| Tokeniser family | All-India average | Hindi | Bengali | Marathi | Telugu | Tamil | Hinglish |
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

Other tokeniser studies:

| Source | Measure | Result |
|---|---|---|
| arXiv 2611.13058, "The Indic Token Tax in 2026" (2026-11-15) | Tokens per FLORES sentence relative to English, Hindi | cl100k (GPT-4) 4.78; Qwen2.5 4.43; DeepSeek-V3 2.81; Mistral-Nemo and Sarvam-M 1.79; o200k (GPT-4o) 1.57; Sarvam-30B/105B 1.31; Sarvam-1 1.14 [Source](https://arxiv.org/abs/2611.13058) |
| AkashicMarga blog (2026-12-19) | Hindi ratio / mean over Indic languages | Sarvam-30B/105B 1.31 / 1.50; Gemma-3 1.31 / 1.88; Sarvam-1 1.14 / 1.90; GPT-4o 1.57 / 2.16; Gnani Evon v3.3 1.51 / 2.61; Sarvam-M and Nemotron-3 (Tekken) 1.80 / 3.23; Qwen3 (152k vocabulary) 4.42 / 6.13; Llama-3.2 2.52 / 6.80 [Source](https://akashicmarga.github.io/llm/tokenizers/indic/2026/12/19/The-Token-Tax-Shrinking-an-LLM-Vocabulary-for-Indian-Languages.html) |
| arXiv 2605.29379, BrahmicTokenizer-131K | Tokens per word on FLORES-200: English / Hindi / mean of 11 Brahmic-script languages | Sarvam-30B 1.24 / 1.39 / 2.14; Gemma-3-1B 1.24 / 1.39 / 2.70; GPT-OSS-120B 1.22 / 1.64 / 3.10; Tekken (Sarvam-M) 1.27 / 1.94 / 4.87; Krutrim-1 1.33 / 3.30 / 5.03; DeepSeek-R1 1.23 / 2.95 / 5.10; Qwen3-8B 1.26 / 4.75 / 9.36; Llama-3.1-8B 1.24 / 2.67 / 10.43 [Source](https://arxiv.org/abs/2605.29379) |
| ZenteiQ blog (2026-11-03; vendor of the Dhīr tokeniser) | Tokens for one 100-word Hindi paragraph | Dhīr 141; BLOOM 142; Sarvam-30B and Gemma 4 149; Param-2 152; Gnani Evon v3.3 172; o200k 176; Llama 3.2 283 [Source](https://www.zenteiq.ai/research/blog/the-price-of-a-token) |
| Nemotron-Mini-Hindi paper | Hindi fertility | Nemotron-Mini 1.7; Gemma 1.98; Llama 2.64 [Source](https://aclanthology.org/2025.indonlp-1.6.pdf) |
| MUTANT (ACL 2026), Table 23 | Hindi fertility | Gemma 3 1.47; DeepSeek-R1 3.02 [Source](https://aclanthology.org/2026.acl-long.2146.pdf) |
| Sthānika tokeniser report (2026-09-09) | Tokens per word, Hindi | Sarvam-1 1.27; Sarvam-30B 1.31; Gemma 3 4B 1.68; GPT-4o 2.42; Qwen3 8B 2.85; Llama 3.1 8B 2.88 [Source](https://sthanika.ai/research/tokenizer-fertility-2026) |

- Vocabulary sizes read from the published model configurations: Gemma 4 31B 262,144 [Source](https://huggingface.co/google/gemma-4-31b-it/blob/main/config.json); Sarvam-105B-1711 262,144 [Source](https://huggingface.co/sarvamai/sarvam-105b-1711/blob/main/config.json); Qwen3.8-27B 248,320 [Source](https://huggingface.co/Qwen/Qwen3.8-27B/blob/main/config.json); Qwen3-8B 151,936 [Source](https://huggingface.co/Qwen/Qwen3-8B/blob/main/config.json); gpt-oss-120b 201,088 [Source](https://huggingface.co/openai/gpt-oss-120b/blob/main/config.json).
- Conflict: the Sthānika report gives Qwen3 8B 2.85 tokens per Hindi word and Llama 3.1 8B 3.78 for Telugu, while the BrahmicTokenizer paper gives 4.75 and 13.23 for the same models. The Sthānika report also states that the Sarvam-30B and Gemma 3 tokenisers produce identical token IDs on its Hindi sentences yet lists them at 1.31 and 1.68 [Source](https://sthanika.ai/research/tokenizer-fertility-2026) [Source](https://arxiv.org/abs/2605.29379).

### Inferences

- For a Hindi or wider Indic voice agent on one GPU, Gemma 4 31B is the best-supported open-weight choice: it leads or ties every 2026 Indic comparison in which it appears, including two run by competing Indian vendors who had no reason to flatter it, and it shares the most efficient mainstream tokeniser for Hindi. The evidence is consistent but thin: none of these runs is independent of a vendor, and none states whether Gemma ran with thinking on.
- Qwen3.8-27B is the stronger English tool-calling model (Section 2) but the weaker Indic one. Its predecessor Qwen3.6-27B loses 16.8 MILU points when thinking is switched off and its English-to-Indic gap grows from 3.17 to 12.18 points; Qwen3.8-27B scores 64.8 against Gemma's 78.6 on Sarvam's suite; and its tokeniser spends about 1.5 times as many tokens as Gemma's on Hindi (2.01 against 1.31), which lengthens a Hindi reply by about the same factor at equal tokens per second. The apparent conflict between "Qwen about 2.0" and "Qwen about 4.4 to 4.75" is explained by the vocabulary change from 151,936 entries in Qwen3 to 248,320 in Qwen3.5 and later.
- Sarvam-105B-1711 is the strongest Indian-built open model on Sarvam's own numbers, and equal to Gemma 4 31B on its Indic suite, but it is a 105B model that needs a B200-class or 96 GB card (Section 4.3). Its released checkpoint scores 57.9 on Samvaad bench against Gemma's 68.0, and the 68.7 figure belongs to a voice fine-tune that is not among Sarvam's public repositories. For a self-hosted stack today, Gemma 4 31B therefore matches or beats the downloadable Sarvam checkpoint on the one public Indic voice benchmark.
- The older Indic fine-tunes named in the task (Airavata, Navarasa 2.0, OpenHathi, Krutrim-1, Sarvam-1, Nemotron-Mini-Hindi) are historical baselines. Where a like-for-like table exists, a general multilingual model of 2024 (Gemma-2 9B) beats Airavata, Navarasa 7B and Nemotron-Mini-Hindi on most Hindi tasks, and the 2026 comparisons of leading models do not include them. Krutrim-2 12B and Sarvam-M 24B remain usable mid-size options but carry the Mistral tokeniser cost (1.80 for Hindi) and, for Krutrim-2, a non-standard licence.
- Applied Indic tasks (retrieval answers, routing, short tool calls) are close to saturated in the IndicLLMs run, with product scores of 92 to 99 for the ten indexed models shown, while its knowledge score still separates them by about 19 points. Model choice for an Indic agent should therefore rest on multi-turn tool use and instruction following in the target language, which only Samvaad bench and VoiceAgentBench (Section 1.8) measure.
- Small models degrade sharply outside English: Gemma 4 12B loses 11.5 points from English to Indic on MILU and Phi-4 14B loses 24. The edge-sized models in Section 7 should be assumed weaker again for Indic use until tested.

### Gaps

- No independent (non-vendor) Indic benchmark result was found for Gemma 4 31B or Qwen3.8-27B other than the IndicParam re-run (low-resource languages, not Hindi) and the Ollama-based Hindi run of 22 November 2026. No MILU figure was found for full-precision Qwen3.8-27B, and none for Sarvam-105B-1711.
- No IndicGenBench or IndicQA result from a neutral runner was found for any 2026 open model. The Kaggle IndicGenBench board has no Gemma or Llama entry and was last evaluated on 2 March 2026.
- No IndicXTREME results for current generative models were found. Its tasks appear only in the 2024 papers and vendor cards above.
- The Indic LLM-Arena text leaderboard could not be read from the primary site; the ratings quoted come from one secondary snapshot.
- No public benchmark measures tool calling in Hindi or other Indian languages at scale. IndicLLMs uses four items per language; Samvaad bench has 180 turns involving a tool call across 13 languages and is vendor-built.
- The thinking setting and prompt protocol behind the Gnani and Sarvam MILU numbers are not stated, which is the likeliest cause of the 10-point spread for Sarvam-30B.
- A secondary article reports a romanised code-mixed benchmark (Indi-RomCoM) on which Sarvam-30B scores 56.1%; the primary source was not located, so it is not tabulated [Source](https://www.it-labs.in/research/indian-languages).
- Tokeniser studies agree on ratios to English but disagree on absolute tokens per word because they use different corpora and word definitions. No study measured the Qwen3.5-generation tokeniser per word.
- The licences of the Indic QA Benchmark repository, IndicMMLU-Pro and the IndicLLMs data were not checked. The IndicParam licence is stated differently in two places.

## 6. General capability rankings (Artificial Analysis Intelligence Index and Progress Index, LMArena text)

### Takeaway

The two general rankings disagree on the order of the two leading single-GPU candidates. Artificial Analysis places Qwen3.8 27B above Gemma 4 31B with reasoning off (Progress Index 256.0 against 232.9) and with reasoning on (298.3 against 252.9), while the LMArena human-preference board places Gemma 4 31B above Qwen3.8-27B (1452 against 1435), including on multi-turn (1465 against 1439), instruction-following (1455 against 1423) and non-English prompts (1438 against 1424). The Artificial Analysis Intelligence Index v5.1 cannot be used to choose between them: it has scores for only 33 recent models and none for Gemma 4 31B, Qwen3.8 27B, gpt-oss or any Llama or Sarvam model. Three open models of 26–35B released in November and December 2026 rank above both on the Progress Index at their highest reasoning effort: Muse Glimmer 1.5 (323.4), Qwen4 35B A3B (304.7) and Inkling 2 Mini (299.5). Every general ranking rewards reasoning: turning it off costs Qwen3.8 27B 42 points and Gemma 4 31B 20 points on the Progress Index, and a voice agent normally runs with it off. The best proprietary models are far ahead on both boards (GPT-6.3 Astra 368.9 and 1552), but Gemma 4 31B rates above Claude Haiku 5.5 on LMArena (1452 against 1424). The comparison table in 6.5 is the one to read for Gemma 4 31B against Qwen3.8 27B.

### Cited Findings

#### 6.1 Benchmark records

| Field | Artificial Analysis Intelligence Index v5.1 | Artificial Analysis Progress Index v1 | LMArena (Arena) text leaderboard |
|---|---|---|---|
| Who runs it (commercial stake) | Artificial Analysis, an independent benchmarking company [Source](https://artificialanalysis.ai/methodology/intelligence-benchmarking). Its commercial terms with model makers were not checked | Same | Arena (formerly LMArena), which operates the public voting site [Source](https://arena.ai/leaderboard/chat/text). Its commercial terms with model makers were not checked |
| What it measures | Weighted average of nine evaluations in four categories of 25% each: knowledge work (AA-Briefcase v1.1, AutomationBench-AA v1.5, GDP.pdf v1.1), coding (FrontierCode-AA 2.0, Terminal-Bench 4.1), science (FrontierPhysics, Terminal-Bench-Science 0.1) and general (AA-Omniscience v1.1, HLE-Diamond) [Source](https://artificialanalysis.ai/methodology/intelligence-benchmarking) | An item-response-theory estimate that places every model's capability and every task's difficulty on one scale, using only evaluations Artificial Analysis runs itself. Each reasoning-effort level is fitted as a separate model [Source](https://artificialanalysis.ai/methodology/progress-index) | Ratings fitted to blind side-by-side human votes on user prompts. The default view applies "style control"; category boards include multi-turn, instruction-following and non-English [Source](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset) |
| How models are run | Temperature 0 for non-reasoning models and 0.6 for reasoning models unless the maker recommends otherwise; non-reasoning output capped at 16,384 tokens [Source](https://artificialanalysis.ai/methodology/intelligence-benchmarking) | Same runs | Models answer live user prompts through Arena's site |
| Snapshot read | Methodology page shows v5.1.1; leaderboard data read 2026-12-25 [Source](https://artificialanalysis.ai/leaderboards/models) | Version 1.0, "October 2026 to current"; data read 2026-12-25 [Source](https://artificialanalysis.ai/methodology/progress-index) | Leaderboard dated 24 December 2026: 436 models, "9,587,327 votes" [Source](https://arena.ai/leaderboard/chat/text) |
| Open? | Several component evaluations are private; the agent harness (Stirrup) is open source [Source](https://artificialanalysis.ai/methodology/intelligence-benchmarking) | Not reproducible from public data | Leaderboard tables are published as a Hugging Face dataset under CC BY 4.0 [Source](https://huggingface.co/api/datasets/lmarena-ai/leaderboard-dataset). The votes behind them were not checked |
| Fit to a voice agent | Low. Seven of the nine evaluations are long agentic tasks with tools | Indirect. Artificial Analysis says the Intelligence Index "remains the primary measure of current model intelligence" and the Progress Index is "intended for analysis of capability over time" [Source](https://artificialanalysis.ai/methodology/progress-index) | Partial. Text chat judged by people; no speech, no tool calls, no latency |

#### 6.2 Artificial Analysis Progress Index v1 (97 rows: open-weight models and proprietary reference rows)

Columns also show the Intelligence Index v5.1 where a value exists, and two older evaluations (GPQA Diamond and Humanity's Last Exam) that most open models still carry. A dash means Artificial Analysis shows no value.

| Model (variant) | Open weights | Licence | Params (B) | Progress Index v1 | Intelligence Index v5.1 | GPQA Diamond % | Humanity's Last Exam % | Source |
|---|---|---|---|---|---|---|---|---|
| GPT-6.3 Astra (Max) | no | Proprietary | – | 368.9 | 61.5 | – | – | [Source](https://artificialanalysis.ai/leaderboards/models) |
| Claude Opus 5.6 (Max, Default Fallback) | no | Proprietary | – | 366.8 | 65.2 | – | – | [Source](https://artificialanalysis.ai/leaderboards/models) |
| Claude Fable 5.2 (Max, Default Fallback) | no | Proprietary | – | 366.4 | 61.9 | – | 74.3 | [Source](https://artificialanalysis.ai/leaderboards/models) |
| Gemini 4 Neon (Xhigh) | no | Proprietary | – | 358.9 | 59.4 | – | – | [Source](https://artificialanalysis.ai/leaderboards/models) |
| Claude Sonnet 5.6 (Max, Default Fallback) | no | Proprietary | – | 358.5 | 59.3 | – | – | [Source](https://artificialanalysis.ai/leaderboards/models) |
| GPT-6.2 Sol (Max) | no | Proprietary | – | 354.6 | 53.8 | – | – | [Source](https://artificialanalysis.ai/leaderboards/models) |
| Gemini 4 Carbon (High) | no | Proprietary | – | 353.4 | 55.3 | – | – | [Source](https://artificialanalysis.ai/leaderboards/models) |
| GPT-6.1 Terra (Max) | no | Proprietary | – | 346.1 | 47.1 | – | 46.2 | [Source](https://artificialanalysis.ai/leaderboards/models) |
| Kimi K3.1 Pro (Max) | yes | Kimi K3.1-Pro Licence | 2800.0 | 336.8 | 43.2 | – | 52.5 | [Source](https://artificialanalysis.ai/models/kimi-k3-1-pro) |
| DeepSeek V4.1 Flash 1214 (Max) | yes | MIT | 552.0 | 332.9 | 39.6 | – | – | [Source](https://artificialanalysis.ai/models/deepseek-v4-1-flash) |
| DeepSeek V4.1 Flash 1214 (High) | yes | MIT | 552.0 | 330.0 | 37.4 | – | – | [Source](https://artificialanalysis.ai/models/deepseek-v4-1-flash) |
| Mistral 5 Flash (Max) | yes | Mistral 5 Ecosystem Open Weight License | 422.0 | 329.8 | 36.7 | – | – | [Source](https://artificialanalysis.ai/models/mistral-5-0-flash) |
| GLM-5.4 (Max) | yes | GLM-5.4 License | 754.0 | 328.8 | 37.2 | – | – | [Source](https://artificialanalysis.ai/models/glm-5-4) |
| Claude Haiku 5.5 (Max) | no | Proprietary | – | 326.5 | 34.2 | – | 44.4 | [Source](https://artificialanalysis.ai/leaderboards/models) |
| Mistral 5 Nano (Max) | yes | Mistral 5 Ecosystem Open Weight License | 95.0 | 323.7 | 33.5 | – | – | [Source](https://artificialanalysis.ai/models/mistral-5-0-nano) |
| Muse Glimmer 1.5 (Xhigh) | yes | Apache 2.0 | 30.0 | 323.4 | 31.0 | – | – | [Source](https://artificialanalysis.ai/models/muse-glimmer-1-5) |
| GLM-5.3 (Max) | yes | GLM-5.3 License | 753.0 | 319.9 | – | 91.7 | 42.3 | [Source](https://artificialanalysis.ai/models/glm-5-3) |
| Inkling 2 Small | yes | Apache 2.0 | 594.0 | 316.8 | 27.9 | – | 44.1 | [Source](https://artificialanalysis.ai/models/inkling-2-small) |
| GPT-6 Luna (Max) | no | Proprietary | – | 316.4 | 24.4 | – | 38.5 | [Source](https://artificialanalysis.ai/leaderboards/models) |
| GLM-5.3-Flash (Max) | yes | MIT | 320.0 | 314.5 | 25.9 | 91.2 | 39.9 | [Source](https://artificialanalysis.ai/models/glm-5-3-flash) |
| DeepSeek V4 Pro 0813 (Max) | yes | MIT | 1600.0 | 309.0 | – | 92.8 | 41.0 | [Source](https://artificialanalysis.ai/models/deepseek-v4-pro) |
| Muse Spark Open (Xhigh) | yes | Muse Model License | 816.0 | 308.1 | – | 89.0 | 43.9 | [Source](https://artificialanalysis.ai/models/muse-spark-open) |
| GLM-5.3 (Low) | yes | GLM-5.3 License | 753.0 | 307.7 | – | – | 36.6 | [Source](https://artificialanalysis.ai/models/glm-5-3) |
| DeepSeek V4 Flash 0731 (Max) | yes | MIT | 284.0 | 307.7 | – | 90.8 | 38.6 | [Source](https://artificialanalysis.ai/models/deepseek-v4-flash) |
| DeepSeek V4 Pro 0813 (High) | yes | MIT | 1600.0 | 305.5 | – | – | 41.5 | [Source](https://artificialanalysis.ai/models/deepseek-v4-pro) |
| Qwen4 35B A3B (Xhigh) | yes | Apache 2.0 | 35.0 | 304.7 | 24.0 | – | – | [Source](https://artificialanalysis.ai/models/qwen4-35b-a3b) |
| GLM-5.2 (Max) | yes | MIT | 753.0 | 300.6 | – | 89.5 | 41.1 | [Source](https://artificialanalysis.ai/models/glm-5-2) |
| Inkling 2 Mini | yes | Apache 2.0 | 26.0 | 299.5 | 19.0 | – | – | [Source](https://artificialanalysis.ai/models/inkling-2-mini) |
| Qwen3.8 27B (Xhigh) | yes | Apache 2.0 | 27.0 | 298.3 | – | 90.5 | 33.9 | [Source](https://artificialanalysis.ai/models/qwen3-8-27b) |
| Qwen3.8 27B (Medium) | yes | Apache 2.0 | 27.0 | 286.2 | – | 84.5 | 14.1 | [Source](https://artificialanalysis.ai/models/qwen3-8-27b) |
| Kimi K2.6 (Reasoning) | yes | Modified MIT | 1000.0 | 283.8 | – | 91.1 | 37.5 | [Source](https://artificialanalysis.ai/models/kimi-k2-6) |
| Inkling (Xhigh) | yes | Apache 2.0 | 975.0 | 281.6 | – | 87.2 | 31.9 | [Source](https://artificialanalysis.ai/models/inkling) |
| GLM-5 (Reasoning) | yes | MIT | 744.0 | 280.0 | – | 82.0 | 29.3 | [Source](https://artificialanalysis.ai/models/glm-5) |
| Qwen3.8 27B (Low) | yes | Apache 2.0 | 27.0 | 279.8 | – | 84.5 | 14.0 | [Source](https://artificialanalysis.ai/models/qwen3-8-27b) |
| DeepSeek V4 Pro 0813 (Non-reasoning) | yes | MIT | 1600.0 | 271.1 | – | – | 10.6 | [Source](https://artificialanalysis.ai/models/deepseek-v4-pro) |
| Qwen3.6 27B (Reasoning) | yes | Apache 2.0 | 27.8 | 270.8 | – | 84.2 | 23.1 | [Source](https://artificialanalysis.ai/models/qwen3-6-27b) |
| Nemotron 3 Ultra 550B A55B (Reasoning) | yes | OpenMDW | 550.0 | 270.7 | – | 86.7 | 28.4 | [Source](https://artificialanalysis.ai/leaderboards/models) |
| Inkling (High) | yes | Apache 2.0 | 975.0 | 269.0 | – | – | – | [Source](https://artificialanalysis.ai/models/inkling) |
| GLM-4.7 (Reasoning) | yes | MIT | 357.0 | 267.0 | – | 85.9 | 27.4 | [Source](https://artificialanalysis.ai/models/glm-4-7) |
| Qwen3.5 27B (Reasoning) | yes | Apache 2.0 | 27.8 | 266.8 | – | 85.8 | 23.9 | [Source](https://artificialanalysis.ai/models/qwen3-5-27b) |
| Kimi K2.6 (Non-reasoning) | yes | Modified MIT | 1000.0 | 263.1 | – | 78.8 | 19.6 | [Source](https://artificialanalysis.ai/models/kimi-k2-6) |
| Qwen3.6 35B A3B (Reasoning) | yes | Apache 2.0 | 36.0 | 260.1 | – | 84.1 | 22.2 | [Source](https://artificialanalysis.ai/models/qwen3-6-35b-a3b) |
| Qwen3.6 27B (Non-reasoning) | yes | Apache 2.0 | 27.8 | 256.8 | – | 82.9 | 15.1 | [Source](https://artificialanalysis.ai/models/qwen3-6-27b) |
| Qwen3.8 27B (Non-reasoning) | yes | Apache 2.0 | 27.0 | 256.0 | – | 81.8 | 12.1 | [Source](https://artificialanalysis.ai/models/qwen3-8-27b) |
| Gemma 4 31B (Reasoning) | yes | Apache 2.0 | 30.7 | 252.9 | – | 85.7 | 23.6 | [Source](https://artificialanalysis.ai/models/gemma-4-31b) |
| Qwen3.5 27B (Non-reasoning) | yes | Apache 2.0 | 27.8 | 250.0 | – | 84.2 | 13.9 | [Source](https://artificialanalysis.ai/models/qwen3-5-27b) |
| GLM-5.2 (Non-reasoning) | yes | MIT | 753.0 | 247.5 | – | 68.6 | 9.8 | [Source](https://artificialanalysis.ai/models/glm-5-2) |
| GLM-5 (Non-reasoning) | yes | MIT | 744.0 | 245.9 | – | 66.6 | 7.6 | [Source](https://artificialanalysis.ai/models/glm-5) |
| Qwen3.6 35B A3B (Non-reasoning) | yes | Apache 2.0 | 36.0 | 245.7 | – | 81.7 | 13.9 | [Source](https://artificialanalysis.ai/models/qwen3-6-35b-a3b) |
| Qwen3.5 35B A3B (Reasoning) | yes | Apache 2.0 | 36.0 | 245.2 | – | 84.5 | 21.0 | [Source](https://artificialanalysis.ai/models/qwen3-5-35b-a3b) |
| Gemma 4 26B A4B (Reasoning) | yes | Apache 2.0 | 25.2 | 243.2 | – | 79.2 | 19.3 | [Source](https://artificialanalysis.ai/models/gemma-4-26b-a4b) |
| gpt-oss-120b (High) | yes | Apache 2.0 | 117.0 | 240.0 | – | 78.2 | 19.6 | [Source](https://artificialanalysis.ai/models/gpt-oss-120b) |
| Qwen3.5 9B (Reasoning) | yes | Apache 2.0 | 9.7 | 239.5 | – | 80.6 | 14.9 | [Source](https://artificialanalysis.ai/models/qwen3-5-9b) |
| Qwen3.5 35B A3B (Non-reasoning) | yes | Apache 2.0 | 36.0 | 237.9 | – | 81.9 | 13.4 | [Source](https://artificialanalysis.ai/models/qwen3-5-35b-a3b) |
| Apriel-v1.6-15B-Thinker | yes | MIT | 15.0 | 234.2 | – | 73.3 | 10.8 | [Source](https://artificialanalysis.ai/models/apriel-v1-6-15b-thinker) |
| Gemma 4 31B (Non-reasoning) | yes | Apache 2.0 | 30.7 | 232.9 | – | 76.3 | 11.8 | [Source](https://artificialanalysis.ai/models/gemma-4-31b) |
| Gemma 4 12B (Reasoning) | yes | Apache 2.0 | 12.0 | 232.1 | – | 75.3 | 15.7 | [Source](https://artificialanalysis.ai/models/gemma-4-12b) |
| Qwen3.5 4B (Reasoning) | yes | Apache 2.0 | 4.7 | 231.1 | – | 77.1 | 9.9 | [Source](https://artificialanalysis.ai/models/qwen3-5-4b) |
| Nemotron 3.5 Lightning | yes | OpenMDW-1.1 | 31.6 | 230.8 | – | 74.3 | 10.6 | [Source](https://artificialanalysis.ai/models/nemotron-3-5-lightning) |
| LFM3-1.7B | yes | LFM 1.0 | 1.7 | 229.8 | – | – | – | [Source](https://artificialanalysis.ai/models/lfm3-1-7b) |
| Granite 4.2 30B | yes | Apache 2.0 | 30.0 | 228.4 | – | 64.4 | 11.2 | [Source](https://artificialanalysis.ai/models/granite-4-2-30b) |
| Qwen3.5 9B (Non-reasoning) | yes | Apache 2.0 | 9.7 | 225.0 | – | 78.6 | 9.4 | [Source](https://artificialanalysis.ai/models/qwen3-5-9b) |
| Mistral Small 4 (Reasoning) | yes | Apache 2.0 | 119.0 | 220.5 | – | 76.9 | 9.9 | [Source](https://artificialanalysis.ai/models/mistral-small-4) |
| GLM-4.7 (Non-reasoning) | yes | MIT | 357.0 | 220.0 | – | 66.4 | 6.4 | [Source](https://artificialanalysis.ai/models/glm-4-7) |
| Gemma 4 26B A4B (Non-reasoning) | yes | Apache 2.0 | 25.2 | 219.5 | – | 71.4 | 11.5 | [Source](https://artificialanalysis.ai/models/gemma-4-26b-a4b) |
| gpt-oss-20b (High) | yes | Apache 2.0 | 21.0 | 217.9 | – | 68.8 | 11.0 | [Source](https://artificialanalysis.ai/models/gpt-oss-20b) |
| gpt-oss-120b (Low) | yes | Apache 2.0 | 117.0 | 215.3 | – | 67.2 | 5.9 | [Source](https://artificialanalysis.ai/models/gpt-oss-120b) |
| Granite 4.2 8B | yes | Apache 2.0 | 8.0 | 215.1 | – | 63.1 | 9.7 | [Source](https://artificialanalysis.ai/models/granite-4-2-8b) |
| NVIDIA Nemotron 3 Nano 30B A3B (Reasoning) | yes | NVIDIA Nemotron Open Model License | 31.6 | 214.6 | – | 75.7 | 11.4 | [Source](https://artificialanalysis.ai/models/nvidia-nemotron-3-nano-30b-a3b) |
| Qwen3.5 4B (Non-reasoning) | yes | Apache 2.0 | 4.7 | 212.6 | – | 71.2 | 8.0 | [Source](https://artificialanalysis.ai/models/qwen3-5-4b) |
| gpt-oss-20b (Low) | yes | Apache 2.0 | 21.0 | 205.7 | – | 61.1 | 5.3 | [Source](https://artificialanalysis.ai/models/gpt-oss-20b) |
| Magistral Small 1.2 | yes | Apache 2.0 | 24.0 | 202.5 | – | 66.3 | 6.4 | [Source](https://artificialanalysis.ai/models/magistral-small-2509) |
| Gemma 4 12B (Non-reasoning) | yes | Apache 2.0 | 12.0 | 200.3 | – | 66.1 | 6.3 | [Source](https://artificialanalysis.ai/models/gemma-4-12b) |
| Sarvam 105B (High) | yes | Apache 2.0 | 106.0 | 191.8 | – | 73.8 | 11.0 | [Source](https://artificialanalysis.ai/models/sarvam-105b) |
| Gemma 4 E4B (Reasoning) | yes | Apache 2.0 | 8.0 | 187.6 | – | 57.6 | 3.8 | [Source](https://artificialanalysis.ai/models/gemma-4-e4b) |
| Mistral Small 4 (Non-reasoning) | yes | Apache 2.0 | 119.0 | 182.9 | – | 57.1 | 3.8 | [Source](https://artificialanalysis.ai/models/mistral-small-4) |
| Ministral 3 14B | yes | Apache 2.0 | 14.0 | 178.1 | – | 57.2 | 4.6 | [Source](https://artificialanalysis.ai/models/ministral-3-14b) |
| Gemma 4 E4B (Non-reasoning) | yes | Apache 2.0 | 8.0 | 178.0 | – | 54.9 | 4.8 | [Source](https://artificialanalysis.ai/models/gemma-4-e4b) |
| Qwen3.5 2B (Reasoning) | yes | Apache 2.0 | 2.3 | 177.9 | – | 45.6 | 2.6 | [Source](https://artificialanalysis.ai/models/qwen3-5-2b) |
| NVIDIA Nemotron 3 Nano 4B | yes | NVIDIA Nemotron Open Model License | 4.0 | 177.4 | – | 51.3 | 4.9 | [Source](https://artificialanalysis.ai/models/nvidia-nemotron-3-nano-4b) |
| Sarvam 30B (High) | yes | Apache 2.0 | 32.2 | 172.2 | – | 63.3 | 7.5 | [Source](https://artificialanalysis.ai/models/sarvam-30b) |
| Qwen3.5 2B (Non-reasoning) | yes | Apache 2.0 | 2.3 | 171.7 | – | 43.8 | 5.0 | [Source](https://artificialanalysis.ai/models/qwen3-5-2b) |
| Llama 4 Scout | yes | Llama 4 Community | 109.0 | 169.2 | – | 58.7 | 3.8 | [Source](https://artificialanalysis.ai/models/llama-4-scout) |
| Ministral 3 8B | yes | Apache 2.0 | 8.0 | 168.9 | – | 47.1 | 4.3 | [Source](https://artificialanalysis.ai/models/ministral-3-8b) |
| LFM2.5-8B-A1B | yes | LFM 1.0 | 8.3 | 168.9 | – | 51.3 | 6.9 | [Source](https://artificialanalysis.ai/models/lfm2-5-8b-a1b) |
| Gemma 4 E2B (Reasoning) | yes | Apache 2.0 | 5.1 | 165.9 | – | 43.3 | 4.8 | [Source](https://artificialanalysis.ai/models/gemma-4-e2b) |
| Llama 3.3 Instruct 70B | yes | Llama 3.3 Community | 70.0 | 164.6 | – | 49.8 | 3.6 | [Source](https://artificialanalysis.ai/models/llama-3-3-instruct-70b) |
| Sarvam M (Reasoning, Based on Mistral Small 3.1) | yes | Apache 2.0 | 23.6 | 163.2 | – | 41.6 | 3.1 | [Source](https://artificialanalysis.ai/models/sarvam-m) |
| Gemma 3 27B Instruct | yes | Gemma license | 27.4 | 161.3 | – | 42.8 | 4.4 | [Source](https://artificialanalysis.ai/models/gemma-3-27b) |
| NVIDIA Nemotron 3 Nano 30B A3B (Non-reasoning) | yes | NVIDIA Nemotron Open Model License | 31.6 | 160.6 | – | 39.9 | 4.6 | [Source](https://artificialanalysis.ai/models/nvidia-nemotron-3-nano-30b-a3b) |
| Phi-4 | yes | MIT | 14.0 | 159.8 | – | 57.5 | 3.8 | [Source](https://artificialanalysis.ai/models/phi-4) |
| Gemma 4 E2B (Non-reasoning) | yes | Apache 2.0 | 5.1 | 159.8 | – | 40.5 | 4.7 | [Source](https://artificialanalysis.ai/models/gemma-4-e2b) |
| Granite 4.0 H Small | yes | Apache 2.0 | 32.0 | 153.5 | – | 41.6 | 3.8 | [Source](https://artificialanalysis.ai/models/granite-4-0-h-small) |
| Ministral 3 3B | yes | Apache 2.0 | 3.0 | 152.0 | – | 35.8 | 5.4 | [Source](https://artificialanalysis.ai/models/ministral-3-3b) |
| Qwen3.5 0.8B (Non-reasoning) | yes | Apache 2.0 | 0.9 | 141.6 | – | 23.6 | 5.1 | [Source](https://artificialanalysis.ai/models/qwen3-5-0-8b) |
| Phi-4 Mini Instruct | yes | MIT | 3.8 | 135.2 | – | 33.1 | 4.5 | [Source](https://artificialanalysis.ai/models/phi-4-mini) |
| LFM2.5-1.2B-Instruct | yes | LFM 1.0 | 1.2 | 132.9 | – | 32.6 | 6.7 | [Source](https://artificialanalysis.ai/models/lfm2-5-1-2b-instruct) |

#### 6.3 Artificial Analysis Intelligence Index v5.1 (all 33 models that have a value)

| Model (variant) | Open weights | Licence | Released | Params (B) | Intelligence Index v5.1 | Source |
|---|---|---|---|---|---|---|
| Claude Opus 5.6 (Max, Default Fallback) | no | Proprietary | 2026-12-21 | – | 65.2 | [Source](https://artificialanalysis.ai/leaderboards/models) |
| Claude Fable 5.2 (Max, Default Fallback) | no | Proprietary | 2026-11-09 | – | 61.9 | [Source](https://artificialanalysis.ai/leaderboards/models) |
| GPT-6.3 Astra (Max) | no | Proprietary | 2026-12-11 | – | 61.5 | [Source](https://artificialanalysis.ai/leaderboards/models) |
| Gemini 4 Neon (Xhigh) | no | Proprietary | 2026-11-18 | – | 59.4 | [Source](https://artificialanalysis.ai/leaderboards/models) |
| Claude Sonnet 5.6 (Max, Default Fallback) | no | Proprietary | 2026-12-21 | – | 59.3 | [Source](https://artificialanalysis.ai/leaderboards/models) |
| Gemini 4 Carbon (High) | no | Proprietary | 2026-10-28 | – | 55.3 | [Source](https://artificialanalysis.ai/leaderboards/models) |
| Gemini Helium (Xhigh) | no | Proprietary | 2026-12-18 | – | 55.3 | [Source](https://artificialanalysis.ai/leaderboards/models) |
| GPT-6.2 Sol (Max) | no | Proprietary | 2026-11-17 | – | 53.8 | [Source](https://artificialanalysis.ai/leaderboards/models) |
| GPT-6.1 Terra (Max) | no | Proprietary | 2026-10-26 | – | 47.1 | [Source](https://artificialanalysis.ai/leaderboards/models) |
| Muse Wonder Full (Max) | no | Proprietary | 2026-10-12 | – | 46.5 | [Source](https://artificialanalysis.ai/leaderboards/models) |
| MiniMax-M4 (Max) | no | Proprietary | 2026-12-03 | 2740.0 | 43.4 | [Source](https://artificialanalysis.ai/leaderboards/models) |
| Kimi K3.1 Pro (Max) | yes | Kimi K3.1-Pro Licence | 2026-10-23 | 2800.0 | 43.2 | [Source](https://artificialanalysis.ai/models/kimi-k3-1-pro) |
| Muse Wonder (Max) | no | Proprietary | 2026-10-12 | – | 40.3 | [Source](https://artificialanalysis.ai/leaderboards/models) |
| DeepSeek V4.1 Flash 1214 (Max) | yes | MIT | 2026-12-14 | 552.0 | 39.6 | [Source](https://artificialanalysis.ai/models/deepseek-v4-1-flash) |
| Qwen4 Max | no | Proprietary | 2026-11-16 | – | 39.4 | [Source](https://artificialanalysis.ai/leaderboards/models) |
| DeepSeek V4.1 Flash 1214 (High) | yes | MIT | 2026-12-14 | 552.0 | 37.4 | [Source](https://artificialanalysis.ai/models/deepseek-v4-1-flash) |
| Muse Ember 1.1 (Max) | no | Proprietary | 2026-12-08 | – | 37.4 | [Source](https://artificialanalysis.ai/leaderboards/models) |
| GLM-5.4 (Max) | yes | GLM-5.4 License | 2026-12-02 | 754.0 | 37.2 | [Source](https://artificialanalysis.ai/models/glm-5-4) |
| Mistral 5 Flash (Max) | yes | Mistral 5 Ecosystem Open Weight License | 2026-12-17 | 422.0 | 36.7 | [Source](https://artificialanalysis.ai/models/mistral-5-0-flash) |
| Amazon Ergo | yes | Amazon Ergo Open Weight License | 2026-12-01 | 1100.0 | 35.1 | [Source](https://artificialanalysis.ai/leaderboards/models) |
| Grok 4.7 (Xhigh) | no | Proprietary | 2026-09-21 | – | 34.4 | [Source](https://artificialanalysis.ai/leaderboards/models) |
| Claude Haiku 5.5 (Max) | no | Proprietary | 2026-10-07 | – | 34.2 | [Source](https://artificialanalysis.ai/leaderboards/models) |
| Mistral 5 Nano (Max) | yes | Mistral 5 Ecosystem Open Weight License | 2026-12-17 | 95.0 | 33.5 | [Source](https://artificialanalysis.ai/models/mistral-5-0-nano) |
| Tencent Hy4 | yes | Tencent Hy License | 2026-11-03 | 774.0 | 32.2 | [Source](https://artificialanalysis.ai/leaderboards/models) |
| Muse Glimmer 1.5 (Xhigh) | yes | Apache 2.0 | 2026-12-18 | 30.0 | 31.0 | [Source](https://artificialanalysis.ai/models/muse-glimmer-1-5) |
| Inkling 2 Small | yes | Apache 2.0 | 2026-11-05 | 594.0 | 27.9 | [Source](https://artificialanalysis.ai/models/inkling-2-small) |
| GLM-5.3-Flash (Max) | yes | MIT | 2026-08-26 | 320.0 | 25.9 | [Source](https://artificialanalysis.ai/models/glm-5-3-flash) |
| GPT-6 Luna (Max) | no | Proprietary | 2026-09-22 | – | 24.4 | [Source](https://artificialanalysis.ai/leaderboards/models) |
| Qwen4 35B A3B (Xhigh) | yes | Apache 2.0 | 2026-12-04 | 35.0 | 24.0 | [Source](https://artificialanalysis.ai/models/qwen4-35b-a3b) |
| Solar Mini 4.5 | no | Proprietary | 2026-12-08 | 34.0 | 22.8 | [Source](https://artificialanalysis.ai/leaderboards/models) |
| Inkling 2 Mini | yes | Apache 2.0 | 2026-11-20 | 26.0 | 19.0 | [Source](https://artificialanalysis.ai/models/inkling-2-mini) |
| Beam 1.0 | yes | Apache 2.0 | 2026-10-16 | 501.0 | 15.4 | [Source](https://artificialanalysis.ai/models/reflection-beam) |
| Nemotron 3.5 Super VL | yes | OpenMDW-1.1 | 2026-10-15 | 120.0 | 12.5 | [Source](https://artificialanalysis.ai/models/nemotron-3-5-super-vl) |

- Models with no Intelligence Index v5.1 value include Gemma 4 31B, Gemma 4 26B A4B, Gemma 4 12B, Qwen3.8 27B, Qwen3.6 27B, gpt-oss-120b, gpt-oss-20b, Llama 3.3 70B, Llama 4 Scout, Sarvam 30B, Sarvam 105B and Sarvam M, as the table in 6.2 shows [Source](https://artificialanalysis.ai/leaderboards/models).
- Open-weight models of 35B parameters or fewer that do have a value: Muse Glimmer 1.5 at 31.0, Qwen4 35B A3B at 24.0 and Inkling 2 Mini at 19.0, against 34.2 for Claude Haiku 5.5 and 24.4 for GPT-6 Luna [Source](https://artificialanalysis.ai/leaderboards/models).

#### 6.4 LMArena text leaderboard, 24 December 2026 (80 rows: open-weight models and proprietary reference rows)

Ratings are from the style-controlled board, with category ratings for multi-turn, instruction-following and non-English prompts, and the rating without style control in the last column. Rows come from the published dataset [Source](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset).

| Rank | Model | Licence (as listed by Arena) | Rating, style control | 95% CI | Votes | Multi-turn | Instruction following | Non-English | Rating, no style control |
|---|---|---|---|---|---|---|---|---|---|
| 1 | GPT-6.3 Astra (Max) | Proprietary | 1552 | 1542–1562 | 5,330 | 1568 | 1534 | 1539 | 1548 |
| 2 | Gemini 4 Carbon (High) | Proprietary | 1529 | 1522–1535 | 14,039 | 1546 | 1538 | 1520 | 1539 |
| 6 | Claude Fable 5.2 (Max) | Proprietary | 1505 | 1498–1512 | 11,116 | 1493 | 1502 | 1496 | 1480 |
| 12 | Gemini 3.8 Flash (High) | Proprietary | 1498 | 1494–1501 | 126,343 | 1504 | 1495 | 1489 | 1501 |
| 19 | Claude Opus 5.6 (Medium) | Proprietary | 1494 | 1482–1505 | 3,081 | 1488 | 1497 | 1484 | 1468 |
| 20 | Claude Sonnet 5.6 (Medium) | Proprietary | 1492 | 1481–1504 | 3,078 | 1480 | 1492 | 1486 | 1458 |
| 26 | Kimi K3 (Max) | Kimi K3 license | 1488 | 1484–1492 | 53,579 | 1502 | 1491 | 1478 | 1475 |
| 31 | GLM-5.3 (Max) | MIT | 1483 | 1478–1487 | 44,463 | 1484 | 1479 | 1468 | 1477 |
| 36 | MiMo-V2.6-Pro | MIT | 1481 | 1471–1490 | 4,021 | 1462 | 1474 | 1462 | 1492 |
| 37 | Kimi K3.1 Pro (Max) | Kimi K3.1 Pro License | 1480 | 1474–1487 | 15,559 | 1483 | 1482 | 1467 | 1457 |
| 43 | GLM-5.2 (Max) | MIT | 1475 | 1471–1479 | 53,469 | 1476 | 1471 | 1462 | 1470 |
| 45 | GLM-5.3-Flash | MIT | 1475 | 1471–1479 | 79,285 | 1479 | 1473 | 1463 | 1470 |
| 64 | GLM-5.1 | MIT | 1465 | 1462–1469 | 66,314 | 1478 | 1461 | 1449 | 1463 |
| 66 | GPT-6.2 Sol (Max) | Proprietary | 1465 | 1459–1471 | 24,212 | 1458 | 1458 | 1454 | 1413 |
| 68 | DeepSeek-V4-Pro (High, 20260813) | MIT | 1464 | 1457–1471 | 9,449 | 1470 | 1461 | 1446 | 1445 |
| 69 | Kimi K2.6 | Modified MIT | 1462 | 1457–1466 | 39,265 | 1462 | 1456 | 1449 | 1456 |
| 76 | DeepSeek-V4-Pro | MIT | 1458 | 1454–1462 | 56,349 | 1475 | 1454 | 1445 | 1452 |
| 78 | GLM-5 | MIT | 1457 | 1453–1461 | 28,852 | 1471 | 1447 | 1439 | 1446 |
| 81 | Hy3 | Apache 2.0 | 1456 | 1451–1462 | 18,784 | 1453 | 1450 | 1442 | 1441 |
| 84 | Gemini 3.5 Flash-Lite | Proprietary | 1455 | 1451–1460 | 34,679 | 1469 | 1444 | 1446 | 1435 |
| 90 | Gemma 4 31B | Apache 2.0 | 1452 | 1445–1460 | 6,097 | 1465 | 1455 | 1438 | 1443 |
| 92 | MiMo-V2.6-Flash | MIT | 1450 | 1446–1454 | 54,011 | 1450 | 1438 | 1431 | 1451 |
| 94 | Kimi K2.5 (Thinking) | Modified MIT | 1449 | 1446–1453 | 73,359 | 1452 | 1439 | 1434 | 1444 |
| 103 | Mistral 5 Flash (max) | Mistral Ecosystem Open-Weight 5 | 1443 | 1433–1453 | 4,893 | 1443 | 1435 | 1428 | 1404 |
| 107 | Inkling | Apache 2.0 | 1442 | 1439–1446 | 62,048 | 1445 | 1428 | 1431 | 1443 |
| 109 | GLM-4.7 | MIT | 1442 | 1435–1448 | 12,126 | 1458 | 1426 | 1421 | 1436 |
| 110 | Qwen3.5-397B-A17B | Apache 2.0 | 1441 | 1438–1444 | 96,669 | 1451 | 1434 | 1432 | 1437 |
| 111 | GPT-6 Luna (Max) | Proprietary | 1441 | 1437–1444 | 161,020 | 1440 | 1433 | 1430 | 1388 |
| 114 | Gemma 4 26B A4B | Apache 2.0 | 1438 | 1431–1445 | 6,045 | 1448 | 1439 | 1423 | 1435 |
| 115 | Qwen3.8-27B | Apache 2.0 | 1438 | 1413–1462 | 559 | – | – | 1424 | 1443 |
| 118 | DeepSeek-V4-Flash | MIT | 1436 | 1432–1440 | 50,933 | 1453 | 1428 | 1423 | 1432 |
| 121 | Qwen3.8-27B | Apache 2.0 | 1435 | 1431–1439 | 40,955 | 1439 | 1423 | 1424 | 1438 |
| 129 | Kimi K2.5 (Instant) | Modified MIT | 1431 | 1424–1437 | 8,297 | 1439 | 1432 | 1415 | 1420 |
| 134 | NVIDIA-Nemotron-3-Ultra-550B-A55B (NVFP4) | OpenMDW-1.1 | 1426 | 1420–1433 | 11,310 | 1395 | 1404 | 1407 | 1445 |
| 137 | Muse Glimmer | Apache-2.0 | 1425 | 1416–1435 | 3,762 | 1432 | 1411 | 1421 | 1390 |
| 138 | DeepSeek-V3.2-Exp (Thinking) | MIT | 1425 | 1419–1432 | 8,943 | 1420 | 1416 | 1406 | 1425 |
| 139 | DeepSeek-V3.2 | MIT | 1425 | 1421–1428 | 47,589 | 1428 | 1421 | 1408 | 1425 |
| 141 | Claude Haiku 5.5 (High) | Proprietary | 1424 | 1418–1429 | 28,626 | 1417 | 1424 | 1406 | 1400 |
| 143 | Mistral Large 4 | Modified MIT | 1423 | 1417–1429 | 20,776 | 1424 | 1425 | 1407 | 1415 |
| 144 | DeepSeek-V3.2 (Thinking) | MIT | 1423 | 1419–1426 | 41,631 | 1428 | 1419 | 1401 | 1420 |
| 145 | Qwen3-235B-A22B-Instruct (2507) | Apache 2.0 | 1422 | 1419–1425 | 97,287 | 1436 | 1414 | 1410 | 1419 |
| 146 | DeepSeek-V3.2-Exp | MIT | 1422 | 1415–1428 | 11,895 | 1427 | 1414 | 1406 | 1422 |
| 148 | Mistral 5 Nano (max) | Mistral Ecosystem Open-Weight 5 | 1419 | 1409–1429 | 4,871 | 1431 | 1410 | 1406 | 1358 |
| 154 | Qwen3.5-122B-A10B | Apache 2.0 | 1417 | 1412–1421 | 29,303 | 1418 | 1407 | 1397 | 1418 |
| 160 | Mistral Large 3 | Apache 2.0 | 1414 | 1412–1417 | 87,863 | 1418 | 1403 | 1398 | 1429 |
| 169 | Inkling 2 Small | Apache 2.0 | 1410 | 1398–1422 | 2,632 | 1407 | 1404 | 1396 | 1401 |
| 172 | Qwen3.5-27B | Apache 2.0 | 1409 | 1404–1413 | 28,278 | 1413 | 1401 | 1387 | 1409 |
| 182 | Qwen3-235B-A22B-Thinking (2507) | Apache 2.0 | 1400 | 1393–1407 | 8,797 | 1393 | 1385 | 1389 | 1415 |
| 183 | Qwen3-Next-80B-A3B-Instruct | Apache 2.0 | 1399 | 1394–1403 | 22,608 | 1400 | 1377 | 1385 | 1417 |
| 189 | Qwen3.5-35B-A3B | Apache 2.0 | 1394 | 1390–1398 | 29,996 | 1394 | 1387 | 1374 | 1395 |
| 207 | Qwen3-30B-A3B-Instruct (2507) | Apache 2.0 | 1382 | 1377–1387 | 23,223 | 1378 | 1365 | 1367 | 1384 |
| 217 | Qwen3-Next-80B-A3B-Thinking | Apache 2.0 | 1369 | 1364–1375 | 13,421 | 1350 | 1359 | 1351 | 1368 |
| 218 | Inkling 2 Mini | Apache 2.0 | 1368 | 1361–1375 | 12,265 | 1369 | 1369 | 1352 | 1346 |
| 220 | Gemma 3 27B IT | Gemma | 1365 | 1362–1369 | 46,557 | 1358 | 1343 | 1350 | 1358 |
| 221 | GLM-4.7-Flash | MIT | 1365 | 1359–1370 | 11,901 | 1359 | 1347 | 1341 | 1351 |
| 227 | NVIDIA-Nemotron-3-Super-120B-A12B | NVIDIA Open Model | 1360 | 1353–1367 | 7,830 | 1350 | 1342 | 1337 | 1377 |
| 230 | Mistral Small 3.2 (2506) | Apache 2.0 | 1356 | 1351–1362 | 17,417 | 1364 | 1337 | 1333 | 1338 |
| 235 | gpt-oss-120b | Apache 2.0 | 1352 | 1347–1356 | 30,049 | 1326 | 1324 | 1337 | 1366 |
| 236 | NVIDIA-Nemotron-3.5-Lightning-30B-A3B (NVFP4) | OpenMDW-1.1 | 1352 | 1346–1357 | 24,790 | 1343 | 1343 | 1320 | 1329 |
| 243 | Qwen3-32B | Apache 2.0 | 1347 | 1337–1356 | 3,926 | 1337 | 1331 | 1323 | 1340 |
| 253 | Gemma 3 12B IT | Gemma | 1342 | 1332–1351 | 3,829 | 1344 | 1321 | 1336 | 1334 |
| 255 | Granite 4.2 30B | Apache 2.0 | 1340 | 1329–1350 | 3,267 | 1320 | 1340 | 1317 | 1361 |
| 269 | Llama 4 Maverick 17B 128E Instruct | Llama 4 | 1327 | 1323–1331 | 39,359 | 1327 | 1314 | 1311 | 1287 |
| 279 | Llama 4 Scout 17B 16E Instruct | Llama | 1321 | 1317–1326 | 29,722 | 1319 | 1299 | 1297 | 1279 |
| 283 | Llama 3.3 70B Instruct | Llama-3.3 | 1318 | 1315–1322 | 54,452 | 1317 | 1293 | 1284 | 1274 |
| 285 | gpt-oss-20b | Apache 2.0 | 1318 | 1311–1324 | 10,387 | 1289 | 1282 | 1299 | 1288 |
| 286 | Gemma 3n E4B IT | Gemma | 1318 | 1312–1323 | 22,089 | 1291 | 1282 | 1299 | 1306 |
| 291 | NVIDIA-Nemotron-3-Nano-30B-A3B (BF16) | NVIDIA Open Model | 1314 | 1308–1319 | 15,625 | 1289 | 1291 | 1286 | 1348 |
| 303 | Granite 4.1 8B | Apache 2.0 | 1304 | 1294–1314 | 4,096 | 1278 | 1287 | 1273 | 1291 |
| 304 | Gemma 3 4B IT | Gemma | 1303 | 1294–1313 | 4,171 | 1272 | 1267 | 1291 | 1291 |
| 306 | Mistral Small 3.1 24B Instruct (2503) | Apache 2.0 | 1303 | 1298–1307 | 32,627 | 1290 | 1293 | 1281 | 1277 |
| 310 | Granite 4.2 8B | Apache 2.0 | 1290 | 1279–1302 | 3,151 | 1271 | 1283 | 1271 | 1320 |
| 311 | Granite 4.2 3B | Apache 2.0 | 1290 | 1278–1302 | 3,142 | 1283 | 1284 | 1266 | 1294 |
| 317 | Granite-4.0-H-Small | Apache 2.0 | 1287 | 1279–1296 | 5,607 | 1279 | 1270 | 1265 | 1241 |
| 332 | Aya Expanse 32B | CC-BY-NC-4.0 | 1267 | 1262–1272 | 27,124 | 1233 | 1249 | 1253 | 1224 |
| 340 | Phi-4 | MIT | 1256 | 1252–1261 | 24,126 | 1242 | 1245 | 1233 | 1217 |
| 346 | Ministral 8B (2410) | MRL | 1238 | 1229–1247 | 4,781 | 1208 | 1211 | 1213 | 1191 |
| 358 | Aya Expanse 8B | CC-BY-NC-4.0 | 1223 | 1216–1230 | 9,818 | 1200 | 1205 | 1212 | 1185 |
| 363 | Llama 3.1 8B Instruct | Llama 3.1 Community | 1211 | 1207–1215 | 49,605 | 1198 | 1191 | 1178 | 1187 |
| 389 | Llama 3.2 3B Instruct | Llama 3.2 | 1167 | 1159–1175 | 7,936 | 1150 | 1146 | 1089 | 1110 |

- The board lists 436 models, 233 of them with a licence other than "Proprietary". The highest-rated of those is Kimi K3 (Max) at rank 26 with 1488, followed by GLM-5.3 (Max) at rank 31 with 1483 [Source](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset).
- Qwen3.8-27B appears twice under the same name: a row with 40,955 votes rated 1435 and a row with 559 votes rated 1438. The dataset does not say how the two differ [Source](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset).
- Not listed on the board: Gemma 4 12B, Gemma 4 E4B, Gemma 4 E2B, Qwen3.6-27B, Qwen4-35B-A3B, and any Sarvam, Liquid LFM, Krutrim or Gnani model [Source](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset).
- The language boards are Chinese, English, French, German, Japanese, Korean, Polish, Russian and Spanish. There is no Hindi or other Indian-language board [Source](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset).

#### 6.5 Where the rankings agree and where they conflict

| Comparison | Artificial Analysis Progress Index v1 | LMArena text, style control | Reading |
|---|---|---|---|
| Qwen3.8 27B against Gemma 4 31B | 256.0 against 232.9 with reasoning off; 298.3 (Xhigh) against 252.9 with reasoning on | 1435 against 1452 | Conflict: Artificial Analysis favours Qwen, human votes favour Gemma |
| Gemma 4 31B against Gemma 4 26B A4B | 232.9 against 219.5 with reasoning off | 1452 against 1438 | Agree |
| gpt-oss-120b against Gemma 4 31B | 240.0 (High) and 215.3 (Low) against 232.9 with reasoning off | 1352 against 1452 | Conflict: close on Artificial Analysis, 100 points apart on human votes |
| Gemma 4 31B against Claude Haiku 5.5 | 232.9 or 252.9 against 326.5 | 1452 against 1424 | Conflict: Haiku is far ahead on Artificial Analysis and behind on human votes |
| Gemma 4 31B against Gemma 3 27B | 252.9 against 161.3 | 1452 against 1365 | Agree: a large generation-on-generation gain |
| Sarvam 105B against Gemma 4 31B | 191.8 against 232.9 | Sarvam is not listed | Only one source |

Sources for the table: [Source](https://artificialanalysis.ai/leaderboards/models) and [Source](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset).

- Without style control the Gemma–Qwen gap on LMArena narrows to 5 points (1443 against 1438 for the high-vote Qwen row) [Source](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset).
- Snapshot drift on LMArena: a third-party copy of the board dated 21 December 2026 shows Gemini 4 Carbon (High) at 1528 and Claude Fable 5.2 (Max) at 1506 [Source](https://chatjudge.ai/benchmarks/chat/lmarena-text/snapshots/2026-12-21); the 24 December dataset shows 1529 and 1505 [Source](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset).
- The Sarvam 105B row on Artificial Analysis (191.8) is the March 2026 release; the November checkpoint, Sarvam-105B-1711, has no row [Source](https://artificialanalysis.ai/models/sarvam-105b).
- LFM3-1.7B has a Progress Index of 229.8 with no value for any other evaluation shown, which places a 1.7B model level with Nemotron 3.5 Lightning (230.8) and above Gemma 4 12B with reasoning off (200.3) [Source](https://artificialanalysis.ai/leaderboards/models).

### Inferences

- Neither general ranking should decide the voice LLM. The Intelligence Index measures long agentic work with reasoning on, and LMArena measures how much people like a written answer. The voice-specific and tool-calling results in Sections 1 and 2 are closer to the job, and there the two leading candidates are within half a point of each other on aiewf-eval while Qwen leads on τ²-bench.
- The conflict between the two rankings is itself informative. Qwen3.8 27B scores higher on Artificial Analysis's task-based evaluations, while Gemma 4 31B is preferred by people in conversation, on multi-turn chats and on non-English prompts. For a conversational agent, and more so for an Indic one, the LMArena categories point the same way as the Indic evidence in Section 5.
- The reasoning-off rows are the ones that apply to a low-latency voice agent. Among rows labelled non-reasoning, the single-GPU order on the Progress Index is Qwen3.6 27B (256.8), Qwen3.8 27B (256.0), Qwen3.5 27B (250.0), Qwen3.6 35B A3B (245.7), Qwen3.5 35B A3B (237.9), Gemma 4 31B (232.9), Qwen3.5 9B (225.0) and Gemma 4 26B A4B (219.5). Nemotron 3.5 Lightning (230.8) and Granite 4.2 30B (228.4) sit in the same band but carry no reasoning label.
- The newest 26–35B releases (Muse Glimmer 1.5, Qwen4 35B A3B, Inkling 2 Mini) may overtake both candidates, but they are ranked here only at their highest reasoning effort and have little or no voice-benchmark coverage yet (Sections 1 and 2), so they are candidates to test, not to adopt on this evidence.
- The LFM3-1.7B value looks like an artefact of estimating capability from few evaluations and should not be read as parity with 30B models until other scores exist.

### Gaps

- The Intelligence Index v5.1 has no value for the main voice candidates, so the "Intelligence Index" ranking requested in the task can only be given for 33 recent models.
- Artificial Analysis shows reasoning-off Progress Index rows for many models but not for Muse Glimmer 1.5, Qwen4 35B A3B or Inkling 2 Mini.
- LMArena has no Indian-language category and does not list any Sarvam, Krutrim or Gnani model, so it gives no direct evidence for Hindi.
- The difference between the two Qwen3.8-27B rows on LMArena could not be determined.
- Commercial arrangements between the two ranking organisations and model makers were not researched.
- The vote data behind LMArena and the private evaluations behind the Intelligence Index cannot be re-run by a third party; only the published tables were read.

## 7. Small and edge models (Gemma 4 E2B, E4B and 12B, Gemma 3n, Qwen3.5 0.8B–9B, LFM2.5 and LFM3, Phi-4, Granite, Ministral, 4B-class Nemotron) on voice, tool-calling, Indic and on-device speed benchmarks

### Takeaway

No model below about 25B parameters has a row on aiewf-eval, LiveKit or Speko, so no small model has a like-for-like voice-benchmark score. The evidence that exists splits by capability. On multi-step tool use the small Qwen3.5 models are far ahead of the small Gemma 4 models: 87.7% (4B) and 85.1% (9B) on Artificial Analysis' τ²-Bench Telecom with reasoning off, against 31.9% for Gemma 4 12B, 26.0% for E4B and 22.2% for E2B; NVIDIA's own comparison shows the same order (75.1 for Qwen 3.5 4B against 38.5 for Gemma 4 E4B). On instruction following the order reverses, and with reasoning off no small model reaches 60% on both tests (Qwen3.5 9B: 85.1% and 37.8%; Gemma 4 12B: 31.9% and 45.2%; gpt-oss-20b at low reasoning: 50.3% and 57.8%). Qwen3.5 9B with reasoning on reaches 86.8% and 66.7%, but its hosted time to the first answer token is then 48.6 s. Gemma 4 E4B is the fastest useful small model on a GPU (40 ms p90 TTFT and 48 simultaneous requests inside 300 ms on an RTX 5090), but it scores 46–54 on OINF's quality index against 70 for Gemma 4 31B, and in one phone-call test it called the right tool in 0 of 9 turns with thinking off. On a phone GPU Google reports Gemma 4 E2B at 52–56 tokens/s with 0.3 s to the first token; on a Raspberry Pi 5 it reports 8 tokens/s and 7.8 s. One fully local English and Hindi voice loop on a 2018 laptop CPU reached a first useful reply in 1.65–1.80 s with Gemma 4 E2B, but only with actions handled in code, because "Gemma never called tools in Hindi". Gemma 3n has been superseded by Gemma 4 E2B and E4B, no Phi-5 release was found, and Phi-4 scores 0.0% on τ²-Bench Telecom. For a deployment built on Gemma 4 31B or Qwen3.8 27B this section matters only as the fallback tier; read 7.2, 7.3 and 7.6.

### Cited Findings

#### 7.1 Which benchmarks have small-model rows

| Benchmark (section) | Smallest open-weight models with a row | Models of 15B or fewer present? |
|---|---|---|
| aiewf-eval, October 2026 (1.1) | gemma-4-26b-a4b-it, muse-glimmer-30b and the 30B-A3B Nemotron models | No [Source](https://github.com/kwindla/aiewf-eval/blob/main/README.md) |
| LiveKit capability and latency (1.4) | Gemma 4 31B, the only open-weight row | No [Source](https://livekit.com/benchmarks/capabilities) |
| Speko LLM board (1.5) | Inkling 2 Mini, Qwen3.8-27B and gemma-4-31b | No [Source](https://speko.com/benchmarks/llm) |
| Official BFCL V4, April 2026 (2.1) | 2025 models only | Yes, older ones: multi-turn accuracy of 5.75% for Gemma-3-12b-it and 3.88% for Phi-4, against 41.75% for Qwen3-8B (FC) and 22.12% for Qwen3-4B-Instruct-2507 (FC) [Source](https://gorilla.cs.berkeley.edu/data_overall.csv) |
| τ²-bench official board (2.3) | Nemotron-Orchestrator-8B, a legacy self-submitted entry with custom orchestration (airline 56.0, retail 84.2, telecom 88.6) | No standard row [Source](https://sierra-tau-bench-public.s3.us-west-2.amazonaws.com/submissions/manifest.json) |
| Artificial Analysis τ²-Bench Telecom, IFBench, Progress Index (2.4, 6.2) | Qwen3.5 0.8B | Yes, table in 7.2 |
| OINF and the Softcery voice workload (4.9) | Gemma 4 E4B | Gemma 4 E4B and Gemma 4 12B, table in 7.3 |
| MILU re-run by Sthānika (5.2) | Sarvam-1 2B | Yes, rows in 7.8 |
| IndicLLMs (5.5) | Gemma 4 E2B | Yes, rows in 7.8 |
| LMArena text (6.4) | Llama 3.2 1B | Gemma 3n E4B, gpt-oss-20b, Granite and Phi-4 are listed. Gemma 4 12B, E4B and E2B, the Qwen3.5 models of 9B and below and all Liquid LFM models are absent from the 436 rows [Source](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset) |

#### 7.2 Artificial Analysis: tool use, instruction following and Progress Index for small models

All values are Artificial Analysis' own runs, read on 2026-12-25; the τ²-Bench Telecom evaluation is marked by Artificial Analysis as legacy (Section 2.4). "Hosted speed" is the headline output speed and the TTFT on the 1,000-token workload where Artificial Analysis measures a hosted endpoint; a dash means it shows no value. Licence names are those recorded by Artificial Analysis.

| Model (variant) | Licence | Params (B) | τ²-Bench Telecom % | IFBench % | Progress Index v1 | Hosted speed (tokens/s; TTFT) | Source |
|---|---|---|---|---|---|---|---|
| Qwen3.5 9B (non-reasoning) | Apache 2.0 | 9.7 | 85.1 | 37.8 | 225.0 | 123; 0.23 s (1 host) | [Source](https://artificialanalysis.ai/models/qwen3-5-9b) |
| Qwen3.5 9B (reasoning) | Apache 2.0 | 9.7 | 86.8 | 66.7 | 239.5 | 82; 1.50 s | [Source](https://artificialanalysis.ai/models/qwen3-5-9b) |
| Qwen3.5 4B (non-reasoning) | Apache 2.0 | 4.7 | 87.7 | 33.3 | 212.6 | – | [Source](https://artificialanalysis.ai/models/qwen3-5-4b) |
| Qwen3.5 4B (reasoning) | Apache 2.0 | 4.7 | 92.1 | 52.0 | 231.1 | – | [Source](https://artificialanalysis.ai/models/qwen3-5-4b) |
| Qwen3.5 2B (non-reasoning) | Apache 2.0 | 2.3 | 81.6 | 29.1 | 171.7 | – | [Source](https://artificialanalysis.ai/models/qwen3-5-2b) |
| Qwen3.5 2B (reasoning) | Apache 2.0 | 2.3 | 69.0 | 31.5 | 177.9 | – | [Source](https://artificialanalysis.ai/models/qwen3-5-2b) |
| Qwen3.5 0.8B (non-reasoning) | Apache 2.0 | 0.9 | 65.2 | 21.6 | 141.6 | – | [Source](https://artificialanalysis.ai/models/qwen3-5-0-8b) |
| Gemma 4 12B (non-reasoning) | Apache 2.0 | 12.0 | 31.9 | 45.2 | 200.3 | – | [Source](https://artificialanalysis.ai/models/gemma-4-12b) |
| Gemma 4 12B (reasoning) | Apache 2.0 | 12.0 | 36.3 | 73.5 | 232.1 | – | [Source](https://artificialanalysis.ai/models/gemma-4-12b) |
| Gemma 4 E4B (non-reasoning) | Apache 2.0 | 8.0 | 26.0 | 40.5 | 178.0 | – | [Source](https://artificialanalysis.ai/models/gemma-4-e4b) |
| Gemma 4 E4B (reasoning) | Apache 2.0 | 8.0 | 20.8 | 44.2 | 187.6 | – | [Source](https://artificialanalysis.ai/models/gemma-4-e4b) |
| Gemma 4 E2B (non-reasoning) | Apache 2.0 | 5.1 | 22.2 | 33.6 | 159.8 | – | [Source](https://artificialanalysis.ai/models/gemma-4-e2b) |
| Gemma 4 E2B (reasoning) | Apache 2.0 | 5.1 | 20.8 | 38.0 | 165.9 | – | [Source](https://artificialanalysis.ai/models/gemma-4-e2b) |
| gpt-oss-20b (low) | Apache 2.0 | 21.0 | 50.3 | 57.8 | 205.7 | 148; 0.37 s | [Source](https://artificialanalysis.ai/models/gpt-oss-20b) |
| gpt-oss-20b (high) | Apache 2.0 | 21.0 | 60.2 | 65.1 | 217.9 | 185; 0.37 s | [Source](https://artificialanalysis.ai/models/gpt-oss-20b) |
| Apriel-v1.6-15B-Thinker | MIT | 15.0 | 69.3 | 69.1 | 234.2 | – | [Source](https://artificialanalysis.ai/models/apriel-v1-6-15b-thinker) |
| Ministral 3 14B | Apache 2.0 | 14.0 | 27.2 | 32.0 | 178.1 | 60; 0.58 s | [Source](https://artificialanalysis.ai/models/ministral-3-14b) |
| Ministral 3 8B | Apache 2.0 | 8.0 | 26.6 | 29.1 | 168.9 | 85; 0.50 s | [Source](https://artificialanalysis.ai/models/ministral-3-8b) |
| Ministral 3 3B | Apache 2.0 | 3.0 | 24.9 | 26.8 | 152.0 | 173; 0.49 s | [Source](https://artificialanalysis.ai/models/ministral-3-3b) |
| NVIDIA Nemotron 3 Nano 4B | NVIDIA Nemotron Open Model License | 4.0 | 28.1 | 58.2 | 177.4 | – | [Source](https://artificialanalysis.ai/models/nvidia-nemotron-3-nano-4b) |
| Granite 4.2 8B | Apache 2.0 | 8.0 | – | – | 215.1 | 68; 0.34 s | [Source](https://artificialanalysis.ai/models/granite-4-2-8b) |
| LFM3-1.7B | LFM 1.0 | 1.7 | – | – | 229.8 | 304; 0.90 s | [Source](https://artificialanalysis.ai/models/lfm3-1-7b) |
| LFM2.5-8B-A1B | LFM 1.0 | 8.3 | 16.1 | 55.6 | 168.9 | – | [Source](https://artificialanalysis.ai/models/lfm2-5-8b-a1b) |
| LFM2.5-1.2B-Instruct | LFM 1.0 | 1.2 | 10.8 | 43.8 | 132.9 | – | [Source](https://artificialanalysis.ai/models/lfm2-5-1-2b-instruct) |
| Phi-4 | MIT | 14.0 | 0.0 | 23.5 | 159.8 | 38; 1.20 s | [Source](https://artificialanalysis.ai/models/phi-4) |
| Phi-4 Mini Instruct | MIT | 3.8 | 8.2 | 21.1 | 135.2 | 22; 0.35 s | [Source](https://artificialanalysis.ai/models/phi-4-mini) |
| Reference: Gemma 4 31B (non-reasoning) | Apache 2.0 | 30.7 | 65.5 | 53.5 | 232.9 | see Section 3 | [Source](https://artificialanalysis.ai/models/gemma-4-31b) |
| Reference: Qwen3.6 27B (non-reasoning) | Apache 2.0 | 27.8 | 93.6 | 45.7 | 256.8 | see Section 3 | [Source](https://artificialanalysis.ai/models/qwen3-6-27b) |

- The TTFT in the last column is the first token of any kind. For rows that reason before answering, Artificial Analysis' headline time to the first answer token is far longer: 48.61 s for Qwen3.5 9B (reasoning), 32.44 s for Granite 4.2 8B, 19.89 s for gpt-oss-20b (high) and 10.95 s for LFM3-1.7B, against 0.92 s for Qwen3.5 9B (non-reasoning) and 1.36 s for gpt-oss-20b (low) [Source](https://artificialanalysis.ai/leaderboards/models).
- τ³ Banking values shown for small models: Granite 4.2 8B 7.6%; Qwen3.5 9B (reasoning) 7.0%; gpt-oss-20b (high) 7.0%; Qwen3.5 4B 4.3% with reasoning off and 6.8% with it on; Ministral 3 14B 6.6%, 8B 3.7% and 3B 4.7%. For comparison, Gemma 4 31B scores 8.9% and Qwen3.8 27B 20.0% with reasoning off [Source](https://artificialanalysis.ai/leaderboards/models).
- Reasoning lowers the τ²-Bench Telecom score of three small models in this table: Qwen3.5 2B (81.6 to 69.0), Gemma 4 E4B (26.0 to 20.8) and Gemma 4 E2B (22.2 to 20.8) [Source](https://artificialanalysis.ai/leaderboards/models).

#### 7.3 OINF and Softcery: small Gemma 4 builds on consumer GPUs under a voice workload

The benchmark record is in Section 4.9. Rows for the small builds and two larger reference builds, voice-call workload, thinking off, vLLM v0.31.0 [Source](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090):

| GPU | Build | Quality index | BFCL | IFBench | TTFT p90, 1 request | Decode (tokens/s) | Simultaneous requests at 300 ms | At 500 ms |
|---|---|---|---|---|---|---|---|---|
| RTX 3090 | Gemma 4 E4B W4A16 | 46 | 51 | 30 | 113 ms | 113 | 48 | 48 |
| RTX 3090 | Gemma 4 E4B BF16 | 49 | 54 | 29 | 139 ms | 62 | 24 | 24 |
| RTX 3090 | Gemma 4 12B W4A16 | 57 | 64 | 35 | 231 ms | 71 | 8 | 16 |
| RTX 3090 | Gemma 4 26B-A4B W4A16 (reference) | 60 | 64 | 42 | 178 ms | 132 | 8 | 8 |
| RTX 5090 | Gemma 4 E4B W4A16 | 46 | 51 | 30 | 40 ms | 186 | 48 | 48 |
| RTX 5090 | Gemma 4 12B W4A16 | 57 | 64 | 35 | 100 ms | 121 | 24 | 24 |
| RTX 5090 | Gemma 4 12B FP8 | 58 | 65 | 37 | 68 ms | 88 | 16 | 16 |
| RTX 5090 | Gemma 4 12B BF16 | 60 | 66 | 38 | 82 ms | 58 | 4 | 4 |
| RTX 5090 | Gemma 4 31B W4A16 (reference) | 70 | 76 | 53 | 225 ms | 63 | 3 | 3 |

- Gemma 4 12B FP8 on the RTX 5090 holds a p90 of 68 to 110 ms for up to 16 simultaneous requests. The slowest decode among the passing builds is 27 tokens/s per request (Gemma 4 E4B W4A16 at 48 requests on the RTX 3090), which the article puts at six times the rate of speech [Source](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090).
- The later OINF index pages give Gemma 4 E4B higher quality figures than the article: BFCL 66.9 ± 2.1 (BF16) and 63.7 ± 2.3 (4-bit) with thinking off, quality index 54 and 51. With thinking on, its BFCL score rises to 73.7 and 72.2, while IFBench stays at 33.0 and 35.3; the median chat reply then carries 640 and 615 reasoning tokens [Source](https://oinf.org/llms/gemma-4-e4b) [Source](https://oinf.org/llms).
- On an RTX PRO 6000 the 4-bit Gemma 4 E4B build decodes 206 tokens/s with a p90 TTFT of 41 ms for one request with a fresh 1,000-token prompt [Source](https://oinf.org/llms).

#### 7.4 NVIDIA's Nemotron 3.5 Bolt E4B report: a 4B-class comparison built for voice assistants

| Field | Value |
|---|---|
| Who runs it | NVIDIA, the maker of the first two models in the table. Nemotron 3.5 Bolt E4B "builds on Gemma 4 E4B with Nemotron post-training" and targets "voice/device assistants, interactive characters and robotic/IoT interfaces" [Source](https://research.nvidia.com/labs/nemotron/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB). |
| How | "All results BF16. Every benchmark uses the same reasoning mode across models. Reasoning mode varies by benchmark." Brevity Bench and When2Call-MT are NVIDIA's own tests, "to be released at a later date" [Source](https://research.nvidia.com/labs/nemotron/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB). |
| Snapshot | Published 2026-10-23 [Source](https://research.nvidia.com/labs/nemotron/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB). |
| Model facts | 8B total parameters (4B effective), 64K context, licence OpenMDW-1.1, with the Gemma 4 base under Apache 2.0. Post-training focused on English, French, German, Italian, Japanese, Spanish and Chinese [Source](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB). |
| Open? | The public benchmarks are linked from the report; NVIDIA's harness and two of the tests are not published [Source](https://research.nvidia.com/labs/nemotron/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB). |

Scores [Source](https://research.nvidia.com/labs/nemotron/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB):

| Benchmark (metric) | Nemotron 3.5 Bolt E4B | Nemotron 3 Nano 4B | Qwen 3.5 4B | Gemma 4 E4B |
|---|---|---|---|---|
| BFCL-v3 (average accuracy) | 68.5 | 61.1 | 70.9 | 66.4 |
| Tau2-Bench (average accuracy) | 55.1 | 29.2 | 75.1 | 38.5 |
| ToolSandbox (average accuracy) | 68.8 | 57.9 | 69.5 | 65.4 |
| When2Call-MT (overall accuracy) | 63.4 | 27.7 | 37.8 | 62.9 |
| RelyToolBench (native/real pass %) | 63.2 | 41.2 | 43.3 | 61.6 |
| IFBench (prompt loose accuracy) | 63.8 | 60.1 | 58.9 | 42.8 |
| IHEval (conflict accuracy) | 84.8 | 51.3 | 60.6 | 67.0 |
| InverseIFEval (overall accuracy) | 46.8 | 35.2 | 31.0 | 42.0 |
| AgentIF (instruction success rate) | 25.8 | 20.1 | 20.4 | 21.9 |
| SysBench (instruction success rate) | 67.9 | 60.9 | 67.3 | 65.8 |
| StructEval-T (average accuracy) | 80.4 | 63.5 | 76.0 | 79.3 |
| MultiChallenge (overall score) | 53.1 | 35.3 | 51.8 | 42.1 |
| RoleMRC (judge average) | 80.6 | 47.0 | 65.8 | 74.6 |
| RoleBench (custom win % against reference) | 67.0 | 12.0 | 53.7 | 49.9 |
| Brevity Bench (quality and conciseness) | 82.5 | 73.6 | 75.3 | 80.0 |
| EQ-Bench v3 (rubric) | 39.4 | 19.3 | 32.9 | 41.1 |
| LongMemEval (overall accuracy) | 72.1 | 25.2 | 66.8 | 70.9 |
| LongBench v2 (48K, overall accuracy) | 50.5 | 31.4 | 59.9 | 49.3 |
| RULER (64K, overall accuracy) | 87.0 | 91.5 | 95.1 | 86.5 |
| GaRAGe (relevance-aware factuality) | 42.6 | 25.2 | 24.7 | 34.7 |
| RAGTruth (F1) | 77.6 | 71.4 | 75.6 | 77.0 |

- The report's chart plots the average Q4_K_M score over six of these tests (MultiChallenge, RoleMRC, BFCL-v3, IHEval, SysBench and RelyToolBench) against TTFT on an RTX 5090 with a prompt of about 3,000 tokens and 50 output tokens. Its cloud reference values are 77.1 with 2,449.5 ms TTFT for Gemini 3.8 Flash and 76.2 with 3,002.2 ms for Claude Sonnet 5.5. The chart values for the four local models were not captured [Source](https://research.nvidia.com/labs/nemotron/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB).
- NVIDIA's own summary: "Across all these benchmarks, Bolt E4B achieves roughly 40% higher average scores than our prior model, Nano 4B, and roughly 10% higher scores than other peers evaluated" [Source](https://research.nvidia.com/labs/nemotron/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB).
- Speed of Bolt E4B at Q4_K_M on llama.cpp, one request. With a fresh 3,000-token prompt and 50 output tokens: RTX 5070 (12 GB) 548 ms TTFT and 133.4 tokens/s in 3.5 GB; RTX Spark 930 ms and 67.0; Jetson AGX Orin 3,687 ms and 24.0; Jetson Orin Nano (8 GB) 5,785 ms and 15.5. With 32,000 cached tokens, 2,000 new input tokens and 256 output tokens: 1,238 ms and 106.2 on the RTX 5070; 1,988 ms and 52.0 on the RTX Spark; 4,091 ms and 20.3 on the Jetson AGX Orin; 6,259 ms and 13.0 on the Jetson Orin Nano [Source](https://research.nvidia.com/labs/nemotron/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB).

#### 7.5 Other tool-calling tests that include small models

| Source and date | Who ran it | Setup | Results |
|---|---|---|---|
| "Seven small models, 100 tool calls", 2026-11-25 | Sriram Raghavan, an individual | 100 business-operations tasks in five categories; one Kaggle T4 (16 GB); 4-bit (bitsandbytes nf4) on Hugging Face transformers | Pass rate: qwen3.5-4b 91% (parallel 87%, no-tool tasks 70%, 9.2 s per task, 4.4 GB); qwen3.5-9b 87% (parallel 67%, no-tool 90%, 12.6 s); gemma-4-e4b 85% (parallel 67%, no-tool 100%, 4.8 s, 9.8 GB); deltacoder-9b 84%; granite-4.2-8b 62% (parallel 0%); watt-tool-8b 13% [Source](https://sriram.getmaxsolutions.com/blog/seven-small-models-one-hundred-tool-calls-free-gpu) |
| NeurIPS 2026 slide deck 171273, 2026-10-17 | Academic authors (title and authors not captured) | 280 cases over five call sites from two real Home Assistant installations; 4-bit GGUF on one DGX Spark with llama.cpp | Accuracy over all 280: Qwen3.5 0.8B 33.2; Qwen3.5 2B 53.2; Gemma4 E2B 57.1; Qwen3.5 4B 58.2; Gemma4 E4B 78.6; Gemma4 12B 88.2; Gemma4 26B 90.7; Claude Haiku 4.5 89.6; Claude Sonnet 5 95.4. On the 116 actuator cases: Qwen3.5 4B 50.9; Gemma4 E2B 56.0; E4B 81.9; 12B 95.7 [Source](https://neurips.cc/media/neurips-2026/Slides/171273.pdf) |
| EdgeVox robot tool-calling benchmark, April 2026 | EdgeVox, an open-source voice-robot project; scripts and raw replies in its repository | 40 single-turn scenarios over four robot agents, 12 GGUF presets, RTX 3080 Laptop GPU, llama-cpp-python 0.3.20. Score 0–100 per scenario: 100 for the right call, 40 for a call when none was wanted, 25 for the wrong tool, 0 for a missing call | Score and time per reply: qwen2.5-3b 96.6, 2.12 s; gemma-4-e2b 96.0, 3.26 s; hammer-2.1-0.5b 91.2, 0.85 s; llama-3.2-3b 90.5, 6.69 s; qwen2.5-1.5b 83.6, 1.05 s; qwen3-1.7b 81.6, 4.66 s; llama-3.2-1b 66.8; granite-4.0-1b 66.0; phi-4-mini 36.8 (it emitted a call in 49% of the scenarios that needed one); smollm3-3b 29.8; hermes-3-3b 19.5; granite-4.0-350m 17.5 [Source](https://edgevox.nrl.ai/documentation/reports/robot-tool-calling-benchmark) |
| Soniqo on-device test, 2026-10-30 | Soniqo, an on-device speech vendor | 1,000 SLURP recordings, Apple M5 Pro, Parakeet speech-to-text in front of the LLM | Right action on far-microphone commands: Gemma 4 E2B 75.2%; FunctionGemma 270M 36.4%. Gemma 4 E2B still called a tool in 46.3% of the 190 cases where the right tool was missing [Source](https://soniqo.audio/blog/voice-agent-benchmarks) |
| Andrea Zonca blog, 2026-12-15 | Individual | Gemma 4 12B on selected BFCL categories | llama.cpp Q4_K_M: non-live AST 75.65, irrelevance 72.92, multi-turn base 72.00. vLLM 4-bit: 80.58, 76.25, 72.50 [Source](https://www.zonca.dev/posts/2026-12-15-gemma4-12b-bfcl-tool-calling) |
| gemma-q4-bench | Individual; Apache-2.0 repository | Gemma 4 12B, nine quantisation recipes, 600 graded agent tasks per file | Three of four 4-bit recipes show no significant loss of tool-calling accuracy; 3-bit is 16.8 points lower; 2-bit falls to 8.8% [Source](https://github.com/moutasemalakkad/gemma-q4-bench) |
| llm-stats.com | Self-reported by model vendors; version and settings not stated | "BFCL" score, 0–1 | LFM3-1.7B 0.714; Qwen3.5-9B 0.661; LFM2.5-2.6B 0.569; Granite 4.2 8B 0.524; Qwen3.5-4B 0.503 [Source](https://llm-stats.com/benchmarks/bfcl) |
| ACL Anthology 2026.aap-1.6, 2026-11-30 | Academic; code published | Zero-shot rows on 200 held-out multi-turn dialogues (FunReason-MT), whole-dialogue success | LFM2.5-2.6B 30.5% ("Even the strongest zero-shot baseline, LFM2.5-2.6B, fails 70% of dialogues"); Qwen3.5-2B 5.5%; the paper's decoder-only Gemma-3 baselines 0%. Zero-shot tool selection for FunctionGemma-270M: 0.13 [Source](https://aclanthology.org/2026.aap-1.6.pdf) |
| arXiv 2609.07370, 2026-09-07 | Academic | 100 MCP-style prompts, models under 2B, CPU only | Qwen2.5-1.5B 75% (greedy) and 79% (sampling); Qwen2.5-0.5B 72% and 32%; Phi-1.5 0%; only 5 of 1,000 raw responses were directly parseable JSON. Mean CPU latency 30.8 s for the 1.5B model [Source](https://arxiv.org/abs/2609.07370) |
| CArouter blog, 2026-10-27 | Hosting vendor that serves Qwen3.6 35B-A3B | 500 BFCL requests and 541 IFEval prompts, both models at 4 bits on a DGX Spark | BFCL: Nemotron 3.5 Bolt E4B 84% (82% with reasoning off) against 81% for Qwen3.6 35B-A3B; of 160 requests that no tool fits, Bolt called none 154 times and Qwen 135 times. IFEval: 91% (87% with reasoning off) against 89%. Science questions: 56% against 83% [Source](https://carouter.ai/blog/nemotron-3-5-bolt-e4b-vs-qwen3-6-35b-a3b-on-a-dgx-spark) |

#### 7.6 Small models inside a complete local voice loop

Phone-call test on one Mac (M1 Pro, 32 GB), run at the end of October 2026. Four Spanish prompts, three sessions each; time from the end of the user's speech to the first audio; "right tools" counts 9 tool turns. Speech-to-text was Parakeet TDT 0.6B v3 and text-to-speech Qwen3-TTS 1.7B, served by Hugging Face speech-to-speech 1.0.0; Gemma 4 E4B took the audio directly. Run by agentring, whose product lets a software agent phone its user [Source](https://agentring.io/blog/local-voice-models):

| Setup | Chat | Quick tool | Two tools | Slow tool (3 s) | Right tools |
|---|---|---|---|---|---|
| Grok Voice (cloud, proprietary reference) | 1.26 s | 1.30 s | 1.31 s | 1.59 s | 9/9 |
| Gemma 4 E4B (audio in, llama.cpp) | 1.28 s | 1.31 s | 2.17 s | 2.41 s | 0/9 |
| Qwen3-4B-Instruct-2507, Q4_K_M, llama.cpp, thinking off | 2.39 s | 1.65 s | 5.02 s | 2.38 s ("in 2 of the 3 sessions it answered without calling the tool") | 7/9 |
| Ministral 3 3B, Q4_K_M, llama.cpp | 2.42 s | 1.76 s | 4.66 s | 6.3 s | 7/9 |
| Same Qwen3-4B on MLX (the server's default) | 5.40 s | 5.97 s | 13.12 s | no answer | 6/9 |

- With the same prompt and tools sent as text, Gemma 4 E4B chose the right tool in 9 of 9 turns with thinking on (8 of 9 from audio) and started answering after 2–9 s; with thinking off it chose the right tool in 1 of 9 (0 of 9 from audio) and started after 0.15 s; a stricter prompt raised thinking-off text to 6 of 9 [Source](https://agentring.io/blog/local-voice-models).
- Text-only check of five 4-bit models on the same four prompts (three runs each, first response only, thinking off; right answers of 12 and time until the answer starts): Ministral 3 3B 12/12, 0.16 s; Qwen3.5 2B 12/12, 0.16 s; Qwen3-4B-Instruct-2507 12/12, 0.39 s; Qwen3.5 4B 8/12, 0.23 s; LFM2.5 1.2B 6/12, 0.06 s [Source](https://agentring.io/blog/local-voice-models).
- In the slowest setup the logged stage times were 80 ms for speech-to-text, 0.24 s for text-to-speech and 3.3 s for the language model on MLX; the same model started answering in 0.39 s on llama.cpp. The working setup served one call at a time in about 6–7 GB [Source](https://agentring.io/blog/local-voice-models).

Offline loop on a 2018 laptop CPU (Intel Core i5-8250U, no GPU), tested 2026-11-27: Nemotron 3.5 ASR Streaming 0.6B, Gemma 4 E2B on LiteRT-LM or llama.cpp, and Piper. Run by Agentropic, which sells local-AI set-up [Source](https://agentropic.ai/blog/local-models/offline-voice-agent-laptop-cpu):

| Configuration | English: first useful reply, median / p90 | Hindi: median / p90 | Memory | Correct turns |
|---|---|---|---|---|
| Actions in code plus a fact checker (final, LiteRT-LM) | 1.80 / 1.93 s | 1.65 / 2.02 s | about 3 GB | about 16 of 18 per language; 0 invented facts |
| The LLM decides actions, no checker (LiteRT-LM) | 1.78 / 1.87 s | 1.77 / 2.28 s | about 3 GB | about 14 of 18 English, about 12 of 18 Hindi; several invented facts |
| First version: Whisper small in place of the streaming recogniser (llama.cpp) | 4.5 / 5.4 s | 5.6 / 6.5 s | about 4.3–4.5 GB | not stated |
| Cloud reference: Deepgram and Claude Haiku 5.5 (Piper voice for Hindi) | 2.57 / 2.70 s | 1.85 / 3.12 s | 0.1–0.4 GB locally | not stated |

- The same write-up states: "Native tool calling was too slow and unreliable: Gemma never called tools in Hindi, and Qwen3.5-2B took 10–26 s per turn" [Source](https://agentropic.ai/blog/local-models/offline-voice-agent-laptop-cpu).
- LLM stage only, a 12-turn kitchen-speaker test with four tools on one DGX Spark: the median time until the answer starts with reasoning off was 0.13 s for Nemotron 3.5 Bolt E4B and 0.21 s for Qwen3.6 35B-A3B; with reasoning on, 1.52 s and 1.95 s. Both picked the right tool, or no tool, in all 12 turns in both modes [Source](https://carouter.ai/blog/nemotron-3-5-bolt-e4b-vs-qwen3-6-35b-a3b-on-a-dgx-spark).

#### 7.7 On-device and small-GPU speed

Google's LiteRT-LM figures for Gemma 4 E2B (2.58 GB file) and E4B (3.65 GB file), page last updated 2026-11-24. Vendor-run; the prompt length behind the first-token time is not stated in the text retrieved [Source](https://ai.google.dev/edge/litert-lm/models/gemma-4):

| Device | Backend | E2B: decode tokens/s | E2B: time to first token | E4B: decode tokens/s | E4B: time to first token |
|---|---|---|---|---|---|
| Samsung S26 Ultra | GPU | 52 | 0.3 s | 22 | 0.8 s |
| Samsung S26 Ultra | CPU | 47 | 1.8 s | 18 | 5.3 s |
| iPhone 17 Pro | GPU | 56 | 0.3 s | 25 | 0.9 s |
| iPhone 17 Pro | CPU | 25 | 1.9 s | 10 | 6.5 s |
| MacBook Pro M4 (E2B) and M4 Max (E4B) | GPU | 160 | 0.1 s | 101 | 0.4 s |
| Linux with RTX 4090 | GPU | 143 | 0.1 s | 91 | 0.2 s |
| Windows, Intel Lunar Lake | GPU | 48 | 0.3 s | 25 | 0.9 s |
| Raspberry Pi 5 (16 GB) | CPU | 8 | 7.8 s | 3 | 20.5 s |

The same page lists prompt-reading speeds for E2B of 557 tokens/s on the S26 Ultra CPU, 3,808 on its GPU and 133 on the Raspberry Pi 5, and for E4B of 195 on the S26 Ultra CPU and 1,293 on its GPU [Source](https://ai.google.dev/edge/litert-lm/models/gemma-4).

Other measurements:

| Source and date | Hardware and runtime | Results |
|---|---|---|
| measuredlocally, tested 20–29 October 2026 (individual) | Gemma 4 12B, Google's 4-bit QAT GGUF (7.0 GB), llama.cpp | RTX 4090: 99.7–101.9 tokens/s, first word 0.36 s; RTX 5070 Ti: 92.5–94.4, 0.35 s; RTX Spark laptop: 33.2–34.6, 0.20 s; Mac mini M4: 12.9. With thinking on, the first word of a code answer came after about 8–9 s on the two desktop cards and 22–56 s on the laptops; with thinking off, after 1.0 s at most. Sixteen users on the RTX 4090: 307 tokens/s in total, about 38 each [Source](https://measuredlocally.com/hardware-leaderboard?model=qwen-3-5-9b) |
| Kextcache, 2026-11-18 (individual) | RX 5700 XT 8 GB, Vulkan, llama.cpp, Q4_K_M, empty context | Generation tokens/s and time to read a 512-token prompt: LFM3 1.7B 177.7, 210 ms; Phi-4 mini 104.1, 449 ms; Gemma 3 4B 95.4, 429 ms; Qwen3.5 4B 85.2, 500 ms. Qwen3.5 9B peaked at 5,610 MiB with a 4,096-token context [Source](https://kextcache.com/local-llm-benchmarks) |
| LattePanda, dated 2026-09-24 (board vendor) | Intel Core Ultra 7 256V integrated graphics, OpenVINO, INT4 | Decode tokens/s: Qwen3.5-2B 55.45; Gemma 4 E2B 36.91; Phi-4-mini 30.76; Qwen3.5-4B 28.43; Gemma 4 E4B 21.87; Qwen3.5-9B 18.29. Short-prompt TTFT: Phi-4-mini 0.257 s; Gemma 4 E2B 0.564 s; Gemma 4 E4B 0.804 s [Source](http://www.lattepanda.com/blog-323378.html) |
| AI Tool Labs, 2026-10-13 (individual) | Intel i5-7200U, 2 cores, no GPU; llama.cpp, Q4_K_M, 380-token question | Generation tokens/s, first token, sanity score of 20: Qwen 3.5 0.8B 18.9, 5.3 s, 12; Gemma 4 E2B 7.1, 17.0 s, 18; Phi-4 mini 5.3, 28.9 s, 15; Qwen 3.5 4B 4.2, 40.8 s, 19; Gemma 4 E4B 3.9, 36.2 s, 20 [Source](https://aitoollabs.dev/posts/best-small-llm-for-cpu) |
| ai-tier, read 2026-12-25 | Raspberry Pi 5, Q4_K_M, 4,096-token context, reasoning off | Capability of 100, output tokens/s, first token: Gemma 4 E4B 90, 3.5, 30.2 s; Qwen3.5-9B 88, 1.9, 42.3 s; Granite 4.1 3B 83, 4.8, 16 s; Qwen3.5-4B 76, 3.4, 22.5 s; Gemma 4 E2B 75, 7.4, 14.6 s; Qwen3.5-0.8B 67, 15.1, 4.6 s; LFM2-1.2B 60, 16, 5.3 s; LFM2.5-8B-A1B (reasoning on) 35, 9.4, 10.8 s [Source](https://ai-tier.com/) |
| CamThink, 2026-11-02 (edge hardware vendor) | Jetson Orin NX, llama.cpp server, Q4, full GPU offload | LFM3-1.7B decodes 49.0–49.3 tokens/s, falling to 28.6 at about 120,000 tokens of context; LFM2.5-2.6B falls to 13.5 at that depth [Source](https://www.camthink.ai/blog/small-language-model-benchmark) |
| Hindi run through Ollama, 2026-11-22 | Hardware not captured | Gemma 4 E4B 67 tokens/s with 0.16 s to the first token in 9.6 GB; Gemma 4 26B-A4B 48 tokens/s and 0.52 s; Gemma 4 31B 9 tokens/s and 1.95 s [Source](https://suhasbhairav.com/india/indic-llm/leaderboard) |

#### 7.8 Indic-language results for small models

| Test | Results | Source |
|---|---|---|
| MILU, Sthānika re-run (5-shot log-likelihood), 11-language average and Hindi | Gemma 4 12B 61.12 and 63.10; Gemma 3 12B 56.41 and 58.26; Phi-4 14B 47.55 and 50.50; Gemma 3 4B 43.03 and 45.52; Qwen2.5 7B 41.81 and 42.30; Sarvam-1 2B 28.63 and 29.10 | [Source](https://sthanika.ai/research/milu-2026) |
| MILU, same runner, generative protocol with thinking | gpt-oss-20b 72.22 and 72.31 | [Source](https://sthanika.ai/research/milu-2026) |
| Same run, English minus Indic average | Gemma 4 12B 11.50 points; Phi-4 14B 23.95 points | [Source](https://sthanika.ai/research/milu-2026) |
| IndicLLMs index, 27 November 2026 (4-bit files through Ollama, reasoning off) | Gemma 4 12B 77.5; Qwen3.5 9B 76.6; Nemotron 3.5 Bolt E4B 74.5; Gemma 4 E4B 74.3; Ministral 3 14B 71.4; Qwen3.5 4B 69.3; Krutrim-2 12B 69.2. Reference: Gemma 4 26B A4B 83.3 and Qwen3.8 27B 82.6 | [Source](https://indicllms.com/intelligence-index) |
| IndicLLMs task scores, six-language averages | Gemma 4 E2B: tool calling 95.8, support reply 89.6, MMLU-Indic 32.5, IndicMMLU-Pro 18.4. Gemma 4 E4B: 100.0, 95.8, 47.3, 31.3 | [Source](https://indicllms.com/) |
| IndicLLMs tool-calling task | Four items per language. BharatGPT 3B scores 20.8 and Param-1 2.9B scores 0.0 | [Source](https://indicllms.com/tasks/tool-calling) |
| VoiceAgentBench, Hindi single tool calling (tool selection / call structure / parameter filling) | Whisper v3 + Qwen3 8B 99.25 / 93.23 / 75.94; its Hindi sequential-dependent parameter filling is 3.23 | [Source](https://arxiv.org/html/2510.07978) |
| Dhee-Pravega v3, a Gemma 4 E2B fine-tune for tool calling in 18 languages (self-reported on 720 held-out conversations from its own corpus) | Tool call emitted when expected 0.9847; correct tool 0.9653; all arguments correct 0.7111. Released under a research-only licence that does not permit commercial use | [Source](https://huggingface.co/dheeyantra/dhee-pravega) |

#### 7.9 General rankings: LMArena rows and the step from Gemma 3n to Gemma 4

LMArena text board of 24 December 2026, style-controlled rating with the multi-turn, instruction-following and non-English category ratings [Source](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset):

| Model | Licence (as listed by Arena) | Rating | Multi-turn | Instruction following | Non-English |
|---|---|---|---|---|---|
| Gemma 3 12B IT | Gemma | 1342 | 1344 | 1321 | 1336 |
| gpt-oss-20b | Apache 2.0 | 1318 | 1289 | 1282 | 1299 |
| Gemma 3n E4B IT | Gemma | 1318 | 1291 | 1282 | 1299 |
| Granite 4.1 8B | Apache 2.0 | 1304 | 1278 | 1287 | 1273 |
| Gemma 3 4B IT | Gemma | 1303 | 1272 | 1267 | 1291 |
| Granite 4.2 8B | Apache 2.0 | 1290 | 1271 | 1283 | 1271 |
| Granite 4.2 3B | Apache 2.0 | 1290 | 1283 | 1284 | 1266 |
| Phi-4 | MIT | 1256 | 1242 | 1245 | 1233 |
| Ministral 8B (2410) | MRL | 1238 | 1208 | 1211 | 1213 |
| Llama 3.2 3B Instruct | Llama 3.2 | 1167 | 1150 | 1146 | 1089 |
| Reference: Gemma 4 31B | Apache 2.0 | 1452 | 1465 | 1455 | 1438 |

- Artificial Analysis' launch analysis of 2026-04-06, on the Intelligence Index version of that date: Gemma 4 E4B 19 against 6 for Gemma 3n E4B, and Gemma 4 E2B 15 against 5 for Gemma 3n E2B; Gemma 4 31B (reasoning) 39 and Gemma 4 26B A4B (reasoning) 31. The same article gives the sizes as 8B for E4B and 5.1B total with 2.3B active for E2B, a 128K context for both, native audio input for both, and Apache 2.0 for Gemma 4 against the "Gemma Terms of Use" for Gemma 3 [Source](https://artificialanalysis.ai/articles/gemma-4-everything-you-need-to-know).

#### 7.10 Conflicts between sources

- Gemma 4 E4B as a tool caller. It passes 85% of 100 tool tasks and declines correctly in 100% of no-tool tasks in one test [Source](https://sriram.getmaxsolutions.com/blog/seven-small-models-one-hundred-tool-calls-free-gpu), scores 66.4 on BFCL-v3 in NVIDIA's table [Source](https://research.nvidia.com/labs/nemotron/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB) and 63.7–66.9 on OINF's BFCL subset with thinking off [Source](https://oinf.org/llms/gemma-4-e4b), yet it chose the right tool in 0–1 of 9 turns with thinking off in the phone-call test [Source](https://agentring.io/blog/local-voice-models) and scores 26.0% on τ²-Bench Telecom [Source](https://artificialanalysis.ai/models/gemma-4-e4b). Single-call tests and multi-turn agent tests disagree.
- Qwen3.5 4B against Gemma 4 E4B. Qwen leads on τ²-Bench Telecom (87.7 against 26.0) [Source](https://artificialanalysis.ai/models/qwen3-5-4b), NVIDIA's Tau2-Bench (75.1 against 38.5) [Source](https://research.nvidia.com/labs/nemotron/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB) and the 100-task pass rate (91 against 85) [Source](https://sriram.getmaxsolutions.com/blog/seven-small-models-one-hundred-tool-calls-free-gpu). Gemma leads on the Home Assistant study (78.6 against 58.2) [Source](https://neurips.cc/media/neurips-2026/Slides/171273.pdf), the Raspberry Pi capability score (90 against 76) [Source](https://ai-tier.com/), the IndicLLMs index (74.3 against 69.3) [Source](https://indicllms.com/intelligence-index) and NVIDIA's When2Call-MT (62.9 against 37.8) [Source](https://research.nvidia.com/labs/nemotron/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB). In the phone-call text check Qwen3.5 4B got 8 of 12 right where the older Qwen3-4B and the smaller Qwen3.5 2B got 12 of 12 [Source](https://agentring.io/blog/local-voice-models).
- IFBench for the same model differs by runner: Gemma 4 E4B scores 40.5 with reasoning off at Artificial Analysis [Source](https://artificialanalysis.ai/models/gemma-4-e4b), 30.0 with thinking off on OINF [Source](https://oinf.org/llms/gemma-4-e4b) and 42.8 in NVIDIA's table; Qwen 3.5 4B scores 33.3 with reasoning off and 52.0 with reasoning on at Artificial Analysis [Source](https://artificialanalysis.ai/models/qwen3-5-4b) and 58.9 in NVIDIA's table, which does not state the reasoning mode [Source](https://research.nvidia.com/labs/nemotron/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB).
- Gemma 4 E2B and spurious tool calls: it called a tool in 46.3% of 190 cases that had no matching tool in the Soniqo test [Source](https://soniqo.audio/blog/voice-agent-benchmarks), while it scores 96.0 on the EdgeVox benchmark, which penalises spurious calls but has only one no-tool scenario for each of three of its four agents [Source](https://edgevox.nrl.ai/documentation/reports/robot-tool-calling-benchmark).
- The two OINF snapshots give Gemma 4 E4B (4-bit) a BFCL score of 51 [Source](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090) and of 63.7 [Source](https://oinf.org/llms/gemma-4-e4b) (Section 4.9).
- LFM3-1.7B has a self-reported BFCL score of 0.714 [Source](https://llm-stats.com/benchmarks/bfcl) and a Progress Index of 229.8, level with Gemma 4 12B with reasoning (232.1) and Nemotron 3.5 Lightning (230.8) [Source](https://artificialanalysis.ai/leaderboards/models), but Artificial Analysis shows no τ²-Bench or IFBench value for it and no independent tool-calling result was found.
- Licence wording: the EdgeVox report describes Gemma 4 E2B as under "Google's Gemma licence" [Source](https://edgevox.nrl.ai/documentation/reports/robot-tool-calling-benchmark), while Google states that "Gemma 4 is licensed under the Apache-2.0 license" [Source](https://ai.google.dev/edge/litert-lm/models/gemma-4).

### Inferences

- On this evidence no small model can replace a dense 27–31B model in a voice agent that uses tools. With reasoning off, each small model is weak on multi-step tool use (the small Gemma 4 models, Ministral 3, Phi-4, LFM2.5), on instruction following (the small Qwen3.5 models), or on both. The dense 27B Qwen3.6 has the same instruction-following weakness (IFBench 45.7) but pairs it with 93.6% on τ²-Bench Telecom and a 92.1% voice-benchmark pass rate, which no small model can show.
- If a small model is required, the job decides which. For English multi-step tool use, Qwen3.5 4B or 9B has the strongest evidence, with the caveat that it calls tools when none is needed more often than Gemma (70% correct on no-tool tasks against 100%). For conversation, abstaining, Indic languages and speed, Gemma 4 E4B or 12B has the stronger evidence. Nemotron 3.5 Bolt E4B improves on stock Gemma 4 E4B on every tool test in NVIDIA's table and beat a 35B model by 3 points on 500 BFCL requests in one outside test, but most of its evidence is NVIDIA's own, its post-training did not target Indian languages, and on the IndicLLMs index it scores the same as stock Gemma 4 E4B (74.5 against 74.3).
- Small Gemma 4 models need thinking to use tools reliably, and thinking is not affordable in a voice turn on small hardware: 2–9 s before the answer on an M1 Pro for E4B, and 8–56 s for Gemma 4 12B on consumer machines. The practical pattern in the two complete voice loops that worked is to keep the small model for wording and to move tool choice and actions into code.
- On CPU-only hardware the limit is prompt reading, not generation. A 380-token prompt took 17–41 s to the first token on a two-core laptop for E2B- to 4B-class models, and Google's own Raspberry Pi 5 figure for E2B is 7.8 s. The 1.65–1.80 s laptop result depends on reusing the cached prompt prefix across turns and on a small context, so it will not carry over to an agent with long tool definitions.
- Google's first-token times are consistent with a prompt of about 1,000 tokens: 1.8 s at 557 tokens/s on the phone CPU and 7.8 s at 133 tokens/s on the Raspberry Pi 5 both work out to about 1,000 tokens. A voice agent whose prompt runs to several thousand tokens should expect several times those first-token times on the first turn, before any prefix cache helps.
- For a GPU-hosted agent, the 12B class is the lowest tier with evidence of adequate quality for simple tool use (88.2% on the Home Assistant study against 90.7% for the 26B model and 89.6% for Claude Haiku 4.5), and on a 32 GB card it serves 16 to 24 simultaneous requests inside 300 ms where a dense 31B model serves 3. Its τ²-Bench Telecom score of 31.9% says it should not be given long multi-step tool procedures.
- Gemma 3n should not be chosen for a new build. Its successors score about three times higher on Artificial Analysis' index, carry Apache 2.0 instead of the Gemma terms, and have every 2026 measurement; Gemma 3n has none beyond an LMArena rating.
- For Hindi and other Indic languages the case for a small model is weaker still: the 12–14B models lose 11.5 to 24 MILU points from English to the Indic average, the one observation of Hindi tool calling with Gemma 4 E2B is that it "never called tools", and the only Indic tool-calling fine-tune found is self-evaluated and not licensed for commercial use.
- Computed here from NVIDIA's BF16 table, the mean of the six tests behind its chart is 69.7 for Bolt E4B, 62.9 for Gemma 4 E4B, 60.0 for Qwen 3.5 4B and 49.5 for Nemotron 3 Nano 4B, against the chart's 77.1 for Gemini 3.8 Flash. The chart itself averages the 4-bit (Q4_K_M) scores of the local models, which were not captured, so the comparison is approximate. On NVIDIA's own choice of tests, the best 4B-class model is about 7 points below a fast proprietary model and stock Gemma 4 E4B about 14 points below.

### Gaps

- No small model has been run on aiewf-eval, LiveKit's hotel test, Speko or τ-Voice, so the pass-rate cost of a small model in a multi-turn voice conversation is unmeasured.
- Gemma 3n is absent from the Artificial Analysis data read on 2026-12-25 and from every 2026 tool-calling or voice test found; only its LMArena row and the April 2026 comparison are available.
- Artificial Analysis shows no hosted speed for Gemma 4 12B, E4B or E2B, Qwen3.5 4B, 2B or 0.8B, Nemotron 3 Nano 4B or LFM2.5, and no τ²-Bench Telecom or IFBench value for LFM3-1.7B or Granite 4.2 8B. No Artificial Analysis figures for Nemotron 3.5 Bolt E4B were retrieved.
- A web search on 2026-12-25 found no Phi-5 or other 2026 Phi release and no on-device Gemma newer than Gemma 4 E2B and E4B; the Phi rows here are Phi-4 (December 2024) and Phi-4 Mini (February 2025).
- NVIDIA's report does not say which reasoning mode each benchmark used, two of its tests are unpublished, and the 4-bit chart averages for the local models were not captured.
- The title, authors and benchmark name of the NeurIPS 2026 slide deck were not captured, and its Gemma4 26B row is not broken down by call site here.
- The prompt length behind Google's LiteRT-LM first-token times is not stated in the text retrieved; the figure of about 1,000 tokens above is an inference.
- The OINF page for Gemma 4 12B returned HTTP 404, so the 12B rows come from the Softcery article alone and predate the re-scoring of the other Gemma 4 builds.
- No public benchmark measures tool calling by a small model in Hindi or another Indian language beyond the four-item IndicLLMs task and the 2025 VoiceAgentBench row for Qwen3 8B. The Dhee-Pravega card tags earlier versions of that model with the `gemma` licence; those versions were not examined.
- The EdgeVox benchmark dates from April 2026 and has no Qwen3.5 or Gemma 4 E4B row. A vendor blog comparing Qwen3-4B, Gemma 4 E4B and Phi-4-Mini on a composite tool-calling score was found but not used, because its figures could not be verified [Source](https://www.ertas.ai/blog/on-device-tool-calling-2026-qwen3-gemma4-phi4). The TinyLLM paper on small models for agentic tasks on edge devices was found but not read [Source](https://huggingface.co/papers/2511.22138.md).

## 8. Which open-weight model is best for (a) English voice agents with tools on one mid-size GPU, (b) Hindi and Indic voice agents, and (c) lowest latency, and what each loses to the best proprietary model

### Takeaway

(a) English with tools on one 32–48 GB GPU: the benchmarks support two Apache 2.0 models and do not separate them. Gemma 4 31B passes 96.4% of turns on aiewf-eval and Qwen3.8 27B passes 96.0% hosted at FP8 and 95.1% self-hosted at 4 bits on an RTX 5090. Qwen is the stronger on multi-step tool tasks (τ³ Banking 20.0% against 8.9% with reasoning off; τ²-bench mean 85.8 against 81.1 with thinking on), and Gemma is the stronger on instruction following with thinking off (IFBench 53 against 38–44) and in human preference votes (1452 against 1435). Against the best proprietary rows on the same voice benchmark (99.9% for Gemini 3.7 Flash and Claude Sonnet 5.5) they lose 3.5 to 4.8 points of turn pass rate and make tool-use errors on 1.6–3.3% of turns against 0.0–0.1%.

(b) Hindi and other Indian languages: Gemma 4 31B. It scores 85.29 on MILU, 78.6 on Sarvam's Indic suite against 64.8 for Qwen3.8 27B, and 68.0 on the one public Indic voice-agent benchmark against 57.9 for the downloadable Sarvam-105B-1711, and its tokeniser needs 1.31 tokens in Hindi for each English token against 2.01 for Qwen. It loses 8.8 points on MILU to the best proprietary figure found (94.1 for Claude Fable 5.2 and Claude Opus 5.6, from a different runner), 2.3 points on Sarvam's suite to GPT-6 Luna, and 101 rating points on LMArena's non-English category to GPT-6.3 Astra.

(c) Lowest latency: the fastest configuration that keeps a 95% pass rate is self-hosted Qwen3.8 27B (4-bit, SGLang, one RTX 5090) at a median 101 ms to the first answer token. On the same benchmark the fastest proprietary row above a 90% pass rate answers in 556 ms (Claude Haiku 5.5 with thinking off, 94.7%), and the 99.9% rows answer in 821–838 ms. Hosted Gemma 4 31B reaches 126–204 ms on voice-tuned hosts against 368–500 ms for small proprietary models on the same boards. Faster open options exist (Nemotron 3.5 Lightning at 63 ms, Gemma 4 E4B at 40 ms) but they pass 69.6% of turns or score 46–54 on a quality index where Gemma 4 31B scores 70. The 101 ms figure is one request at a time, and a 4-bit Gemma 4 31B on the same card keeps its first-token time for only 3 simultaneous requests. The summary table in 8.6 lists each loss with its benchmark, and 8.2 to 8.5 hold the side-by-side rows.

### Cited Findings

#### 8.1 Shortlist and licences

| Model | Licence | Parameters | Released | Source |
|---|---|---|---|---|
| Gemma 4 31B | Apache 2.0 | 30.7B, dense | 2026-04-02 | [Source](https://artificialanalysis.ai/models/gemma-4-31b) |
| Qwen3.8 27B | Apache 2.0 | 27.0B, dense | 2026-08-14 | [Source](https://artificialanalysis.ai/models/qwen3-8-27b) |
| Qwen3.6 27B | Apache 2.0 | 27.8B, dense | 2026-04-22 | [Source](https://artificialanalysis.ai/models/qwen3-6-27b) |
| Gemma 4 26B A4B | Apache 2.0 | 25.2B, mixture of experts | 2026-04-02 | [Source](https://artificialanalysis.ai/models/gemma-4-26b-a4b) |
| Gemma 4 12B | Apache 2.0 | 12.0B | 2026-06-03 | [Source](https://artificialanalysis.ai/models/gemma-4-12b) |
| Gemma 4 E4B | Apache 2.0 | 8.0B | 2026-04-03 | [Source](https://artificialanalysis.ai/models/gemma-4-e4b) |
| Nemotron 3.5 Lightning | OpenMDW-1.1 | 31.6B, mixture of experts | 2026-08-11 | [Source](https://artificialanalysis.ai/models/nemotron-3-5-lightning) |
| Sarvam-105B-1711 | Apache 2.0 | 105B, mixture of experts with 10.3B active | card of 2026-11-22 | [Source](https://huggingface.co/sarvamai/sarvam-105b-1711) |

#### 8.2 (a) English voice agent with tools: the two candidates against the best proprietary rows

Each row compares models inside one run by one runner. A dash means the run has no row for that model.

| Benchmark and setting | Run by | Gemma 4 31B | Qwen3.8 27B | Best proprietary rows in the same run | Source |
|---|---|---|---|---|---|
| aiewf-eval, October 2026 table: share of turns passed, thinking off | Daily and Pipecat (Section 1.1) | 96.4% (Baseten) | 96.0% (FP8, Baseten); 95.1% (NVFP4, local RTX 5090) | 99.9% for gemini-3.7-flash (low) and claude-sonnet-5-5 (low); 100.0% for muse-spark-1.3 (low), which takes a median 2,965 ms to answer | [Source](https://github.com/kwindla/aiewf-eval/blob/main/README.md) |
| Same table: tool-use error rate | Same | 3.3% | 1.6% (FP8); 1.9% (NVFP4) | 0.0% claude-sonnet-5-5 (low); 0.1% gemini-3.7-flash (low) | [Source](https://github.com/kwindla/aiewf-eval/blob/main/README.md) |
| Same table: proprietary rows with a similar median time to the first answer token | Same | 497 ms | 649 ms (FP8) | claude-haiku-5-5 (low) 97.2% at 651 ms; gpt-5.5 (none) 98.2% at 780 ms; gpt-4.1 95.9% at 743 ms; claude-haiku-5-5 (thinking off) 94.7% at 556 ms; gemini-3.5-flash-lite (minimal) 94.3% at 617 ms | [Source](https://github.com/kwindla/aiewf-eval/blob/main/README.md) |
| Hotel receptionist, 100 scripted calls, lowest reasoning setting, updated 2026-12-21 | LiveKit, which sells hosted Gemma 4 | 85% | – | gemini-4-hydrogen 84%; gemini-3.8-flash 82%; gpt-6.2-sol 81%; gpt-6-luna 54% | [Source](https://livekit.com/benchmarks/capabilities) |
| Task done, 19 scripted scenarios | Speko, which sells a model router | 85.26% (Hopper) | 86.14% (Cerebras); 84.74% (Avartha) | gemini-3.5-flash-lite 94.74%; gpt-5.4-mini 92.98%; gpt-4.1-mini 92.63%; Claude Haiku 5.5 84.56% | [Source](https://speko.com/benchmarks/llm) |
| τ²-bench, mean of airline, retail and telecom, thinking on | Sarvam, a competing model vendor | 81.1 | 85.8 | Gemini 3.5 Flash-Lite (high) 83.1; GPT-6 Luna (high) 77.5 | [Source](https://huggingface.co/sarvamai/sarvam-105b-1711) |
| τ²-Bench Telecom, reasoning off | Artificial Analysis | 65.5% | no value; Qwen3.6 27B scores 93.6% | not retrieved | [Source](https://artificialanalysis.ai/models/gemma-4-31b) [Source](https://artificialanalysis.ai/models/qwen3-6-27b) |
| τ³ Banking, reasoning off | Artificial Analysis | 8.9% | 20.0% (32.2% at low and 48.0% at extra-high reasoning) | Gemini 3.5 Flash-Lite 17.5% (setting not stated) | [Source](https://artificialanalysis.ai/models/qwen3-8-27b) [Source](https://artificialanalysis.ai/models/gemini-3-5-flash-lite) |
| τ³ banking, thinking on | Sarvam | 18.6 | 50.3 | GPT-6 Luna (high) 37.4; Gemini 3.5 Flash-Lite (high) 23.7 | [Source](https://www.sarvam.ai/blogs/sarvam-105b-1711) |
| τ³ banking, official board, pass^1 | Sierra | – | – | Qwen 3.8 Max 55.15; Claude Opus 5 48.71; GPT-5.6-sol 46.91 | [Source](https://taubench.com/leaderboard?benchmark=core) |
| BFCL v4 overall, thinking on | Sarvam | 68.8 | 71.6 | Gemini 3.5 Flash-Lite 67.8; GPT-6 Luna 60.0 | [Source](https://huggingface.co/sarvamai/sarvam-105b-1711) |
| BFCL, 7-category subset, thinking off | OINF and Softcery | 76 (4-bit, article run) | 75.6 ± 2.5 (BF16, index pages); 75 (4-bit, article run) | no proprietary rows | [Source](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090) [Source](https://oinf.org/llms/qwen3-8-27b) |
| IFBench, reasoning off | Artificial Analysis | 53.5% | no value; Qwen3.6 27B scores 45.7% | not retrieved | [Source](https://artificialanalysis.ai/models/gemma-4-31b) [Source](https://artificialanalysis.ai/models/qwen3-6-27b) |
| IFBench, thinking off | OINF and Softcery | 53 (4-bit, article run) | 39.3 ± 5.5 (BF16, index pages), rising to 77.0 ± 4.8 with thinking at extra-high; 37.7 ± 5.5 (4-bit, index pages); 44 (4-bit, article run) | no proprietary rows | [Source](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090) [Source](https://oinf.org/llms/qwen3-8-27b) |
| IFBench, strict scoring, thinking on | Sarvam | 77.8 | 79.6 | Gemini 3.5 Flash-Lite 73.5; GPT-6 Luna 57.3 | [Source](https://huggingface.co/sarvamai/sarvam-105b-1711) |
| Progress Index v1, reasoning off | Artificial Analysis | 232.9 | 256.0 | GPT-6.3 Astra (Max) 368.9; Claude Haiku 5.5 (Max) 326.5; GPT-6 Luna (Max) 316.4 | [Source](https://artificialanalysis.ai/leaderboards/models) |
| LMArena text rating, style control, 24 December 2026 | LMArena | 1452 | 1435 | GPT-6.3 Astra (Max) 1552; Gemini 3.5 Flash-Lite 1455; GPT-6 Luna (Max) 1441; Claude Haiku 5.5 (High) 1424 | [Source](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset) |

- Other single-GPU open models on the aiewf-eval table, thinking off: Qwen3.6 27B 92.1%; Gemma 4 26B-A4B 83.4% with a 13.4% tool-use error rate; Qwen3.6 35B-A3B 82.6%; Nemotron 3.5 Lightning 69.6%, rising to 83.9% with thinking on at a median 1,470 ms [Source](https://github.com/kwindla/aiewf-eval/blob/main/README.md).
- The 95% confidence intervals on the Speko board are wide: 72–97% for Cerebras Qwen3.8-27B and 68–100% for Hopper gemma-4-31b [Source](https://speko.com/benchmarks/llm).
- Three 26–35B open models released in November and December 2026 rank above both candidates on the Progress Index at their highest reasoning effort: Muse Glimmer 1.5 (323.4), Qwen4 35B A3B (304.7) and Inkling 2 Mini (299.5), all listed as Apache 2.0 [Source](https://artificialanalysis.ai/leaderboards/models). Their voice evidence is thin: a `muse-glimmer-30b` build at low thinking passes 85.1% on aiewf-eval [Source](https://github.com/kwindla/aiewf-eval/blob/main/README.md), Inkling 2 Mini completes 76.84% of Speko's tasks at a 556 ms median first token [Source](https://speko.com/benchmarks/llm), and Qwen4 35B-A3B scores 56 on OINF's quality index with IFBench at 21–24 [Source](https://oinf.org/llms).

#### 8.3 (a) What one GPU delivers for the two candidates

| Card | Build and engine | Workload | First-token latency | Concurrency finding | Source |
|---|---|---|---|---|---|
| RTX 5090, 32 GB | Qwen3.8 27B NVFP4, SGLang, prefix caching on | aiewf-eval 30-turn conversations with about 12K tokens of context | Median 101 ms and P95 318 ms to the first answer token | One request at a time (`--max-running-requests 1`) | [Source](https://github.com/kwindla/aiewf-eval/blob/main/README.md) [Source](https://github.com/kwindla/aiewf-eval/blob/main/ops/local-qwen38-27b-nvfp4-sglang/README.md) |
| RTX 5090, 32 GB | Gemma 4 31B W4A16, vLLM v0.31.0 | Replayed voice-call history: prompt of 8,700–10,500 tokens, 80–98% of it cached | p90 225 ms at one request | 3 simultaneous requests inside 300 ms; over 1 s at 4 | [Source](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090) |
| RTX 5090, 32 GB | Qwen3.8 27B W4A16, vLLM v0.31.0 | Same | p90 348 ms | None inside 300 ms; 6 inside 500 ms | [Source](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090) |
| RTX 5090, 32 GB | Qwen3.6 27B W4A16, vLLM v0.31.0 | Same | p90 165 ms | 2 inside 300 ms; 12 inside 500 ms | [Source](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090) |
| RTX 3090, 24 GB | Qwen3.6 27B and Qwen3.8 27B W4A16, vLLM v0.31.0 | Same | p90 438 ms and 888 ms | None inside 300 ms | [Source](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090) |
| L40S, 48 GB | Qwen3.8 27B W4A16 and FP8, vLLM v0.31.0 | 1,000 fresh input tokens and 1,000 output tokens | p50 / p90 of 357 / 389 ms (4-bit) and 504 / 539 ms (FP8) at one request | At 4 requests: 1,153 / 1,189 ms (4-bit) and 1,645 / 1,751 ms (FP8) | [Source](https://oinf.org/llms/qwen3-8-27b) |
| RTX PRO 6000, 96 GB | Qwen3.8 27B FP8, vLLM v0.31.0 | Same | 130 / 142 ms at one request | At 8 requests: 827 / 837 ms | [Source](https://oinf.org/llms/qwen3-8-27b) |
| RTX PRO 6000, 96 GB | Qwen3.8 27B FP8 and NVFP4, vLLM 0.34.0 | Unique 1,024-token prompts, 512 output tokens, prefix caching off | At 16 users: p50 / p95 of 1.12 / 1.44 s (FP8) and 0.81 / 1.05 s (NVFP4) | 16 users is the largest load that keeps 20 tokens/s per user and a p95 under 2 s | [Source](https://github.com/spheronai/research/blob/main/2026-11-23-qwen38-27b-quantization/REPORT.md) |
| H100, 80 GB | Qwen3.8 27B FP8, vLLM 0.30.0 and SGLang 0.5.20 | About 900 prompt tokens and 256 output tokens, no prefix-cache benefit | Median 2.1 s (vLLM) and 1.5 s (SGLang) at 50 requests in flight | Measured at 1, 10 and 50 requests in flight | [Source](https://winder.ai/vllm-vs-ollama-vs-sglang-llm-inference-comparison) |
| B200 | Gemma 4 31B MXFP8 with multi-token prediction, thinking on | Sarvam's reasoning prompts | Not reported | 307 tokens/s per user at 1 request, 184 at 16 and 67 at 64 | [Source](https://www.sarvam.ai/blogs/sarvam-105b-1711) |

#### 8.4 (b) Hindi and Indic: Gemma 4 31B against the alternatives and the best proprietary rows

| Benchmark and setting | Run by | Gemma 4 31B | Qwen | Sarvam-105B | Best proprietary rows | Source |
|---|---|---|---|---|---|---|
| MILU, 11-language average, protocol not stated | Gnani.ai, a competing vendor | 85.29 | – | 75.71 (March 2026 release) | – | [Source](https://huggingface.co/gnani/gnani-evon-v3.3-30B-A3B) |
| MILU, generative, zero-shot | Sthānika | – | Qwen3.6-27B: 83.84 with thinking, 67.00 without | – | Qwen3.8-Max (API) 89.67 | [Source](https://sthanika.ai/research/milu-2026) [Source](https://github.com/sthanika-ai/milu-llm-evaluation) |
| MILU, as listed by an aggregator that cites a vendor system card of 2026-11-09 | Anthropic, through llmlearner.com | – | – | – | Claude Fable 5.2 and Claude Opus 5.6 94.1; Claude Sonnet 5.6 93.2 | [Source](https://llmlearner.com/rankings/milu) |
| Sarvam Indic suite, rubric score, thinking on | Sarvam | 78.6 | Qwen3.8 27B: 64.8 | 79.1 (1711 checkpoint) | GPT-6 Luna 80.9; Gemini 3.5 Flash-Lite 79.7 | [Source](https://huggingface.co/sarvamai/sarvam-105b-1711) |
| Samvaad bench v2.1 (voice-agent turns in English and 12 Indian languages), thinking off | Sarvam, which sells the Samvaad platform | 68.0 | – | 57.9 (released 1711 checkpoint); 68.7 (voice fine-tune, not published) | no proprietary rows | [Source](https://www.sarvam.ai/blogs/sarvam-105b-1711) |
| IndicMMLU-Pro, accuracy | Gnani.ai | 79.02 | – | – | – | [Source](https://huggingface.co/gnani/gnani-evon-v3.3-30B-A3B) |
| Indic IFEval, translated, prompt-strict | Gnani.ai | 81.12 | – | 51.79 (March 2026 release) | – | [Source](https://huggingface.co/gnani/gnani-evon-v3.3-30B-A3B) |
| IndicLLMs index, 4-bit files through Ollama, reasoning off | IndicLLMs | not in the run; Gemma 4 26B A4B scores 83.3 | Qwen3.8 27B: 82.6 | – | no API models | [Source](https://indicllms.com/intelligence-index) |
| Hindi run through Ollama, 22 November 2026 | suhasbhairav.com | Product score 100.0; knowledge score 61.4 | Qwen3 8B: 89.6 and 35.5 | – | – | [Source](https://suhasbhairav.com/india/indic-llm/leaderboard) |
| LMArena text, non-English category | LMArena | 1438 | Qwen3.8-27B: 1424 | not listed | GPT-6.3 Astra (Max) 1539; Gemini 3.5 Flash-Lite 1446; Claude Haiku 5.5 (High) 1406 | [Source](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset) |
| Tokens for Hindi relative to the same content in English | AIM Research | 1.31 | Qwen 3.6 / 3.8: 2.01 | 1.31 | GPT-4o to GPT-6.2: 1.57; Claude Haiku 5.5 to Fable 5.2: 2.19 | [Source](https://aimresearch.co/benchmarks/indic-token-tax) |

- Sarvam-105B-1711 on one B200 serves one user at 576 tokens/s with a 63 ms median TTFT and 64 users at 122 tokens/s each with a 156 ms median and 841 ms p90, on Sarvam's own measurement with thinking on [Source](https://huggingface.co/sarvamai/sarvam-105b-1711).
- The only MILU figure found for Qwen3.8-27B is a community 4-bit build with a trimmed vocabulary: 78.5 on 30 questions per language [Source](https://huggingface.co/Aaravomega/Qwen3.8-27B-EnIndic-Trim-GGUF).
- In the one test of a small model calling tools in Hindi inside a voice loop, the author reports that "Gemma never called tools in Hindi" for Gemma 4 E2B [Source](https://agentropic.ai/blog/local-models/offline-voice-agent-laptop-cpu).

#### 8.5 (c) Lowest latency: open-weight options and proprietary references

Self-hosted, one GPU:

| Configuration | Benchmark | First-token latency | Quality on the same source | Source |
|---|---|---|---|---|
| Gemma 4 E4B W4A16, RTX 5090, vLLM | Softcery voice workload | p90 40 ms; 48 simultaneous requests inside 300 ms | Quality index 46 in the article and 51 on the later index page, against 70 for Gemma 4 31B | [Source](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090) [Source](https://oinf.org/llms) |
| Nemotron 3.5 Lightning NVFP4, thinking off, local RTX 5090 | aiewf-eval | Median 63 ms, P95 70 ms | 69.6% of turns passed; 16 of 30 conversations completed | [Source](https://github.com/kwindla/aiewf-eval/blob/main/README.md) |
| Gemma 4 12B FP8, RTX 5090, vLLM | Softcery voice workload | p90 68 ms; 16 simultaneous requests inside 300 ms | Quality index 58 | [Source](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090) |
| Qwen3.8 27B NVFP4, thinking off, local RTX 5090, SGLang | aiewf-eval | Median 101 ms, P95 318 ms | 95.1% of turns passed | [Source](https://github.com/kwindla/aiewf-eval/blob/main/README.md) |
| Gemma 4 26B-A4B W4A16, vLLM | Softcery voice workload | p90 104 ms on an RTX 5090 (16 inside 300 ms); 178 ms on an RTX 3090 (8 inside 300 ms) | Quality index 60 in the article and 65 on the later index page; 83.4% on aiewf-eval when hosted | [Source](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090) [Source](https://github.com/kwindla/aiewf-eval/blob/main/README.md) |
| Gemma 4 31B W4A16, RTX 5090, vLLM | Softcery voice workload | p90 225 ms; 3 simultaneous requests inside 300 ms | Quality index 70 | [Source](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090) |

Hosted open-weight models:

| Host and model | Benchmark | First-token latency | Quality on the same board | Source |
|---|---|---|---|---|
| Baseten DeepSeek-V4.1-Flash-1017 | Speko | p50 120 ms (p90 343 ms) | 77.72% task done | [Source](https://speko.com/benchmarks/llm) |
| Hopper gemma-4-31b | Speko | p50 126 ms (p90 146 ms) | 85.26% | [Source](https://speko.com/benchmarks/llm) |
| Cerebras gpt-oss-120b | Speko | p50 139 ms (p90 261 ms) | 82.02% | [Source](https://speko.com/benchmarks/llm) |
| LiveKit Inference gemma-4-31b-it | LiveKit latency, 7-day window | p50 204 ms, p95 597 ms | 85% on LiveKit's capability test | [Source](https://livekit.com/benchmarks/latency/download) [Source](https://livekit.com/benchmarks/capabilities) |
| Cerebras Qwen3.8-27B | Speko | p50 246 ms (p90 592 ms) | 86.14% | [Source](https://speko.com/benchmarks/llm) |
| Baseten gemma-4-31b-it | aiewf-eval | Median 497 ms, P95 629 ms | 96.4% | [Source](https://github.com/kwindla/aiewf-eval/blob/main/README.md) |
| Fastest hosts on Artificial Analysis' 1,000-token workload | Artificial Analysis | gpt-oss-120b 0.16 s (Baseten); Qwen3.8 27B 0.17 s (Nebius); Gemma 4 31B 0.32 s (CoreWeave) | Not a quality test | [Source](https://artificialanalysis.ai/models/gpt-oss-120b/providers) [Source](https://artificialanalysis.ai/models/qwen3-8-27b/providers) [Source](https://artificialanalysis.ai/models/gemma-4-31b/providers) |

Proprietary references on the same benchmarks:

| Benchmark | Fastest proprietary rows | Source |
|---|---|---|
| aiewf-eval, median time to first answer token | poolside/laguna-s-2.1 (thinking off) 296 ms at 79.3%; gemini-2.5-flash (thinking off) 545 ms at 81.4%; claude-haiku-5-5 (thinking off) 556 ms at 94.7%; gpt-4o 556 ms at 88.2%; gemini-3.5-flash-lite (minimal) 617 ms at 94.3%. The 99.9% rows answer in 821 ms (gemini-3.7-flash, low) and 838 ms (claude-sonnet-5-5, low) | [Source](https://github.com/kwindla/aiewf-eval/blob/main/README.md) |
| LiveKit latency, 7-day window, TTFT p50 | gpt-4.1 378 ms through LiveKit Inference and 411 ms direct from OpenAI; gpt-5.6-luna 392 ms; gemini-3.6-flash 640 ms on Vertex AI | [Source](https://livekit.com/benchmarks/latency/download) |
| Speko, TTFT p50 | Claude Haiku 5.5 368 ms; gpt-4.1 441 ms; gpt-4.1-mini 480 ms; gemini-3.5-flash-lite 500 ms | [Source](https://speko.com/benchmarks/llm) |
| Artificial Analysis, headline time to first answer token | GPT-6 Luna (non-reasoning) 1.09 s and Gemini 3.5 Flash-Lite 4.43 s, against 3.40 s for Gemma 4 31B and 4.62 s for Qwen3.8 27B with reasoning off | [Source](https://artificialanalysis.ai/models/gpt-6-luna) [Source](https://artificialanalysis.ai/models/gemini-3-5-flash-lite) [Source](https://artificialanalysis.ai/leaderboards/models) |

- The slowest turns matter as much as the median. The hosted Gemma 4 31B row on aiewf-eval has a maximum of 33,254 ms, and in a pooled 150-conversation campaign on the same host 27 turns took longer than 10 s; the local Qwen3.8 27B row has a maximum of 592 ms [Source](https://github.com/kwindla/aiewf-eval/blob/main/README.md) [Source](https://github.com/kwindla/aiewf-eval/blob/main/ops/baseten-gemma4-31b-sglang/aiewf-medium-mtp-n150-20260807/REPORT.md).
- Reasoning removes the latency advantage: Nemotron 3.5 Lightning goes from 63 ms to 1,470 ms on aiewf-eval when thinking is on [Source](https://github.com/kwindla/aiewf-eval/blob/main/README.md), and Qwen3.8 27B needs a median of 2,222 reasoning tokens per chat reply to lift IFBench from 39.3 to 77.0 [Source](https://oinf.org/llms/qwen3-8-27b).

#### 8.6 What each choice loses to the best proprietary model

| Use | Open choice | Benchmark that shows the loss | Open | Best proprietary | Loss | Source |
|---|---|---|---|---|---|---|
| (a) English with tools | Gemma 4 31B or Qwen3.8 27B | aiewf-eval turn pass rate | 96.4% and 96.0% hosted; 95.1% self-hosted at 4 bits | 99.9% | 3.5 to 4.8 points | [Source](https://github.com/kwindla/aiewf-eval/blob/main/README.md) |
| (a) | Same | aiewf-eval tool-use error rate | 3.3% and 1.6–1.9% | 0.0–0.1% | 1.5 to 3.3 points | [Source](https://github.com/kwindla/aiewf-eval/blob/main/README.md) |
| (a) | Same | Speko task done (wide intervals) | 85.26% and 86.14% | 94.74% (gemini-3.5-flash-lite) | 8.6 to 9.5 points | [Source](https://speko.com/benchmarks/llm) |
| (a) | Same | LiveKit hotel receptionist | 85% (Gemma 4 31B) | 84% (gemini-4-hydrogen) | None on this vendor-run test | [Source](https://livekit.com/benchmarks/capabilities) |
| (a) | Same | Progress Index v1, reasoning off | 232.9 and 256.0 | 368.9 (GPT-6.3 Astra, Max) | 113 to 136 index points | [Source](https://artificialanalysis.ai/leaderboards/models) |
| (a) | Same | LMArena text rating | 1452 and 1435 | 1552 (GPT-6.3 Astra, Max) | 100 to 117 rating points | [Source](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset) |
| (b) Hindi and Indic | Gemma 4 31B | MILU, different runners | 85.29 | 94.1 (Claude Fable 5.2, Claude Opus 5.6) | 8.8 points | [Source](https://huggingface.co/gnani/gnani-evon-v3.3-30B-A3B) [Source](https://llmlearner.com/rankings/milu) |
| (b) | Same | Sarvam Indic suite | 78.6 | 80.9 (GPT-6 Luna) | 2.3 points | [Source](https://huggingface.co/sarvamai/sarvam-105b-1711) |
| (b) | Same | LMArena non-English rating | 1438 | 1539 (GPT-6.3 Astra, Max) | 101 rating points | [Source](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset) |
| (c) Lowest latency | Qwen3.8 27B NVFP4 on a local RTX 5090 | aiewf-eval turn pass rate at 101 ms | 95.1% | 99.9% at 821–838 ms | 4.8 points, for an answer 720–737 ms sooner | [Source](https://github.com/kwindla/aiewf-eval/blob/main/README.md) |
| (c) | Hosted Gemma 4 31B | Speko task done at 126 ms | 85.26% | 94.74% at 500 ms (gemini-3.5-flash-lite) | 9.5 points, for a first token 374 ms sooner | [Source](https://speko.com/benchmarks/llm) |

#### 8.7 Conflicts that bear on the choice

- Order of the two candidates. They are within half a point on aiewf-eval (96.4% and 96.0%) [Source](https://github.com/kwindla/aiewf-eval/blob/main/README.md); Artificial Analysis places Qwen3.8 27B ahead on its Progress Index (256.0 against 232.9) [Source](https://artificialanalysis.ai/leaderboards/models); LMArena voters place Gemma 4 31B ahead (1452 against 1435) [Source](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset).
- Gemma 4 31B on the τ² telecom domain is 85.1 in Sarvam's run and 56.1 in Third Intelligence's run, both with thinking on, and 65.5 in Artificial Analysis' run with reasoning off [Source](https://www.sarvam.ai/blogs/sarvam-105b-1711) [Source](https://huggingface.co/third-intelligence/edama-petit-0.1-31b-a3b) [Source](https://artificialanalysis.ai/models/gemma-4-31b).
- Qwen3.8 27B pass rate by snapshot: 98.2% (FP8) in the August 2026 aiewf-eval table [Source](https://www.pipecat.ai/benchmarks/voice-readiness) and 96.0% in the re-judged October table, which also counts complete conversations only (Section 1.2) [Source](https://github.com/kwindla/aiewf-eval/blob/main/README.md).
- Qwen3.8 27B first-token time on an RTX 5090: a 101 ms median for the NVFP4 build on SGLang inside aiewf-eval [Source](https://github.com/kwindla/aiewf-eval/blob/main/README.md), and a 348 ms p90 for the W4A16 build on vLLM under Softcery's voice workload [Source](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090). Engine, quantisation format, percentile and prompt differ, and neither source ran the other's configuration.
- Hosted first-token time for the same model varies with the host and the board: Gemma 4 31B is 126 ms at Hopper on Speko, 204 ms on LiveKit Inference and 497 ms at Baseten on aiewf-eval, and its 1,000-token TTFT on Artificial Analysis runs from 0.32 s to 7.35 s across hosts [Source](https://speko.com/benchmarks/llm) [Source](https://livekit.com/benchmarks/latency/download) [Source](https://github.com/kwindla/aiewf-eval/blob/main/README.md) [Source](https://artificialanalysis.ai/models/gemma-4-31b/providers).
- Thinking off changes the Indic ranking: Qwen3.6-27B is 83.84 on MILU with thinking and 67.00 without [Source](https://sthanika.ai/research/milu-2026), while the Gemma 4 31B MILU and Indic-suite figures come from runs whose thinking setting is either on or not stated [Source](https://huggingface.co/gnani/gnani-evon-v3.3-30B-A3B) [Source](https://huggingface.co/sarvamai/sarvam-105b-1711).

### Inferences

- (a) The choice between the two leaders depends on what the agent does. Where calls follow long tool procedures with look-ups (the τ³ banking pattern), Qwen3.8 27B has the better evidence. Where the call is conversation-led with a few simple tools, strict wording rules, or any non-English traffic, Gemma 4 31B has the better evidence. Both need thinking off to stay inside a voice latency budget, and with thinking off both score between 38% and 54% on IFBench, so prompt rules that must never be broken should be enforced in code, not left to the model.
- (a) A pass rate of 96% per turn against 99.9% is a larger gap than it looks. Over a 30-turn call it works out to about 1.1 to 1.5 failed turns per call for the open models against about one failed turn in every 33 calls for the best proprietary rows. That arithmetic applies to the benchmark's 12K-token knowledge-base task and its judge, not to every agent.
- (a) The proprietary rows that match the open models on latency do not beat them by much: at 556–651 ms, Claude Haiku 5.5 scores 94.7–97.2% against 96.0–96.4% for the open pair at 497–649 ms hosted. The 99.9% rows cost 170–340 ms more per turn than the hosted open rows. The open models therefore lose to the best proprietary model but not clearly to the proprietary model a latency-bound voice agent would use.
- (a) "One mid-size GPU" has to mean 32 GB or more for a dense 27–31B model. On 24 GB no 4-bit dense 27B build met 300 ms in the one voice-shaped test, and Gemma 4 26B-A4B, the model that does fit, drops to 83.4% on aiewf-eval with a 13.4% tool-use error rate. A 48 GB card is the smallest on which FP8 weights of about 30 GB were measured.
- (b) Gemma 4 31B is the Indic choice on three independent grounds that point the same way: knowledge tests run by two competing Indian vendors, the public voice-agent test, and tokeniser cost. A Hindi reply needs about 1.5 times as many tokens from Qwen as from Gemma (2.01 against 1.31), so at equal decode speed the Qwen reply takes about 1.5 times as long to generate. Sarvam-105B-1711 equals Gemma on Sarvam's suite but is a 105B model measured on a B200, and its downloadable checkpoint trails Gemma by 10 points on Samvaad bench.
- (b) The measured loss to proprietary models in Indian languages is smaller on the task-like suite (2.3 points) than on the knowledge test (8.8 points), and the two figures come from different runners with different protocols. No benchmark compares an open model and a proprietary model on Hindi voice-agent turns, so the size of the real gap is not established.
- (c) Self-hosting on a local card is what produces the latency lead, not the model: Qwen3.8 27B answers in a median 101 ms from a local RTX 5090 (NVFP4) and 649 ms from a hosted H100 (FP8), and the hosted figure sits in the same range as the proprietary APIs. A team that needs the lowest latency should co-locate the LLM with the speech stages before it considers a smaller model.
- (c) Going below about 25B parameters buys tens of milliseconds and costs most of the tool-use reliability. The 63 ms and 40 ms options lose 25 points of pass rate or 20 points of quality index against the 101 ms and 225 ms options, and Section 7 found no small model with voice-benchmark evidence.
- (c) The lowest-latency configuration is also the lowest-capacity one. The 101 ms result was measured with one request in flight, and the voice-shaped test found 3 simultaneous requests inside 300 ms for Gemma 4 31B and none for Qwen3.8 27B on the same card under vLLM. Capacity per card, not median latency, is what the proprietary APIs give that one GPU does not.
- Across all three uses the open choice also gives up general capability that voice turns rarely exercise (113–136 Progress Index points, 100–117 LMArena points), and it gains a fixed model version, an Apache 2.0 licence and, for Hindi, a tokeniser cheaper than GPT's (1.57) or Claude's (2.19).

### Gaps

- aiewf-eval's proprietary rows stop at the GPT-5.6, Claude 5.5 and Gemini 3.8 generation plus gpt-6-luna; it has no row for GPT-6.1 to 6.3, Claude Sonnet 5.6 or Opus 5.6, or Gemini 4, so "best proprietary" on the voice benchmark is the best row it lists, not the best model available in December 2026.
- Artificial Analysis' τ²-Bench Telecom and IFBench values for proprietary models were not retrieved, and it shows no τ²-Bench Telecom or IFBench value for Qwen3.8 27B, so the reasoning-off tool-use gap to proprietary models rests on aiewf-eval alone.
- No benchmark runs an open model and a proprietary model on Hindi or other Indic voice-agent turns. Samvaad bench has no proprietary row in the material retrieved, the proprietary MILU figures come through an aggregator, and no thinking-off Indic result was found for Gemma 4 31B or full-precision Qwen3.8 27B.
- Gemma 4 31B has no self-hosted row on aiewf-eval, so its time to the first answer token on a local card has not been measured on the benchmark that gives Qwen3.8 27B its 101 ms. Its only self-hosted first-token figures are the Softcery RTX 5090 rows.
- No source measured how many live calls one GPU supports; every figure here is simultaneous requests or users in a load test.
- The newest 26–35B releases (Muse Glimmer 1.5, Qwen4 35B A3B, Inkling 2 Mini) have no reasoning-off rows on Artificial Analysis and no complete voice-benchmark coverage, so they could not be ranked against the two leaders. Whether the `muse-glimmer-30b` build on aiewf-eval is the same model as Muse Glimmer 1.5 was not established.
- Most of the evidence that separates the two leaders is vendor-run: LiveKit sells hosted Gemma 4, Sarvam and Gnani sell competing models, and Softcery sells self-hosted stacks. The only runs with no model or hosting stake are Artificial Analysis, LMArena and Sthānika, and none of them is a voice benchmark.
