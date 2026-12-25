## Text-to-speech benchmarks: open models match commercial systems on accuracy and speed, trail on voice quality, and Gepard has no independent result

**Gepard, the voice chosen for this stack, appears on none of the independent text-to-speech (TTS) benchmarks found.** Every Gepard figure below was produced by its vendor, nineninesix. In the vendor's own tests Gepard trails Kokoro and three commercial systems on accuracy and predicted quality ([technical report](https://arxiv.org/abs/2609.04222)).

Three findings decide the rest:

- **The open-versus-commercial gap is in how voices sound.** The best strictly open model on the largest blind listening board, Ming-3.0-tts, sits 167 Elo points below Eleven v4, and it is too slow for live calls. The best strictly open model there that is fast enough, Phonon 31M, sits 237 below ([Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice)).
- **There is no gap on read-speech accuracy or network latency.** A hosted copy of the open Qwen3-TTS reaches first audible sound in 76.5 ms, against 186.6 ms for Eleven v4 Turbo and 290.4 ms for Cartesia Sonic 3.6 ([Coval](https://benchmarks.coval.ai/tts)).
- **Kokoro is no longer the best-scoring English backup voice; Phonon 31M is.** Kokoro still has the advantage that it connects to Pipecat today. The backup-voice comparison below sets out both sides.

All figures were read on 25 December 2026 unless a date is given. Benchmarks for Indian languages have their own section.

### How to read the tables

| Label | Meaning |
|---|---|
| **Open** | Strictly open: Apache-2.0, MIT, GPL (copyleft duties apply) or CC-BY-4.0 (attribution required) |
| **Custom** | Custom terms with conditions. "Not read" means the board lists a custom licence whose text was not checked; do not use it commercially until it is |
| **NC** | Non-commercial or research-only |
| **n/r** | Licence not recorded in the research. "AA: commercial" or "AA: NC" is the flag on Artificial Analysis, not a legal reading |
| **WER, CER** | Word or character error rate when a speech recogniser transcribes the synthetic voice. Lower is better |
| **SIM** | Speaker similarity to the reference voice when cloning. Higher is better |
| **UTMOS, NISQA** | Software predictions of a listener's quality score. Higher is better |
| **RTF, RTFx** | Real-time factor. RTF is compute time ÷ audio length, so below 1 is faster than playback. RTFx is the inverse, so above 1 is faster |

Some labels need a comment:

- **Gepard** is marked Custom because its Apache-2.0 weights need a codec under the NVIDIA Open Model License ([gepard-inference](https://github.com/nineninesix-ai/gepard-inference)).
- **Orpheus and Veena** carry Apache-2.0 tags on models descended from Meta's Llama 3.2, whose terms the tag does not address ([licence cautions in the Indian-language section](12_indic_tts.md)).
- **Fish Audio Drama 3** may be used commercially only below USD 500,000 annual revenue and never in a hosted speech service ([licence](https://huggingface.co/fishaudio/drama-3/blob/main/LICENSE)), so it is unusable for this platform.
- **VibeVoice** is MIT by its tag, but Artificial Analysis flags the 1.5B model as non-commercial, so it is not recommended here.
- **CosyVoice 3** is Apache-2.0 on its [card](https://huggingface.co/FunAudioLLM/Fun-CosyVoice3-0.5B-2512) and CC-BY-4.0 on the Open TTS Leaderboard. Both are strictly open.

**A score is valid only inside its own table.** Elo is fitted separately on each board, and the same model's error rate moves by a factor of two to six between test set-ups. "Vendor-run" means the operator sells or publishes a ranked model.

### Register: 34 benchmarks, and only the vendor's own list Gepard

| # | Benchmark | Run by | Status | Measures | Snapshot | Gepard listed? |
|---|---|---|---|---|---|---|
| 1 | [Artificial Analysis Speech Arena, Provider Voice](https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice) | Artificial Analysis | Independent | Blind preference Elo, stock voices, 113 models, with accent and prompt-category boards | 2026-12-25 | No |
| 2 | [Artificial Analysis Speech Arena, Controlled Voice](https://artificialanalysis.ai/text-to-speech/leaderboard/controlled-voice) | Artificial Analysis | Independent | Blind preference Elo with the same cloned voice; English (59 models) and 9 other languages | 2026-12-25 | No |
| 3 | [TTS Arena V2](https://huggingface.co/spaces/TTS-AGI/TTS-Arena-V2) | TTS-AGI community project | Independent | Crowd blind votes, 51 models, four prompt domains | 2026-12-25 | No |
| 4 | [Vapi Humanness Index](https://humannessindex.vapi.ai/) | Vapi (voice-agent platform) | Platform vendor, no TTS model of its own | Blind votes against a human recording, one cloned voice, support script; plus a first-audio latency bench | 2026-12-25 | No |
| 5 | [Coval Voice Arena](https://benchmarks.coval.ai/arena/leaderboard) | Coval (agent-testing vendor) | Independent | Blind A/B votes with ties, hosted APIs, 24 models, 23 still preliminary | 2026-12-25 | No |
| 6 | [YodaLingua TTS Arena](https://huggingface.co/spaces/Thomcles/yodalingua-tts-arena) | Community (one maintainer) | Independent | Blind votes in 29 languages plus WER, similarity and RTF; English board all "Provisional" | 2026-12-25 (data release 2026-09-16) | No |
| 7 | [Banaxi-Tech TTS Arena](https://huggingface.co/spaces/Banaxi-Tech/TTS-Arena) | Community; operator enters two models | Participant-run | Blind votes among 10 small CPU-class models, 92 battles | 2026-12-25 | No |
| 8 | [Pendrokar TTS Spaces Arena](https://huggingface.co/spaces/Pendrokar/TTS-Spaces-Arena) | Community | Independent | Votes between public Spaces; no ranking could be extracted | 2026-12-25 | Not determinable |
| 9 | [Hugging Face Open TTS Leaderboard, quality tabs](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard) | Hugging Face audio team | Independent; some vendor-written test sets, submitter-run jobs | WER or CER on six sets, UTMOS, similarity, RTFx; English, multilingual and cloning tables | v1.11.1, 2026-12-23 | No |
| 10 | [Hugging Face Open TTS Leaderboard, streaming tab](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard) | Hugging Face audio team | Independent | In-process time to first chunk and streaming RTFx on H200, A100 and 8 vCPUs | v1.11.1, 2026-12-23 | No |
| 11 | [VoiceHub Arena](https://huggingface.co/spaces/VoiceHub/voicehub-arena) | Individual maintainer | Independent | Seed-TTS-eval English WER, RTF, VRAM for 33 models; second campaign adds DNSMOS, UTMOS and similarity for 43 configurations | 2026-09-15 and 2026-09-16 | No |
| 12 | Seed-TTS-eval tables on the [Gepard model card](https://huggingface.co/nineninesix/gepard-1.0) and in the [Gepard technical report](https://arxiv.org/abs/2609.04222) | nineninesix | **Vendor-run** | WER, similarity, UTMOS, NISQA for Gepard against six open and five commercial or large systems | read 2026-12-25 | Gepard 1.0 |
| 13 | [nineninesix Multilingual Speech Benchmark v2.0](https://huggingface.co/nineninesix/gepard-1.1/blob/main/BENCHMARK_REPORT.md) | nineninesix | **Vendor-run** | WER by error type, failure counts, similarity, predicted MOS in four languages; Gepard 1.0 against 1.1 only | read 2026-12-25 | Gepard 1.0 and 1.1 |
| 14 | Seed-TTS-eval, CV3-Eval and MiniMax multilingual tables in the [VoxCPM2](https://arxiv.org/html/2606.06928) and [Qwen3-TTS](https://arxiv.org/html/2601.15621) reports | Model authors | **Vendor-compiled** | WER or CER and similarity across about 30 systems; subjective MOS; long-form WER | read 2026-12-25 | No |
| 15 | [LibriSpeech-PC test-clean (F5-TTS paper)](https://arxiv.org/html/2410.06885v3) | Model authors | **Vendor-compiled** | Zero-shot WER, similarity, RTF for 2024 systems | paper v3 | No |
| 16 | [EmergentTTS-Eval](https://github.com/boson-ai/EmergentTTS-Eval-public) | Boson AI | **Vendor-run** | Expressive and hard-text win-rate against a baseline, judged by an LLM; 28 systems, none from 2026 | notes dated "[8-10-25]" | No |
| 17 | [InstructTTSEval](https://arxiv.org/html/2506.16381v1) | Academic authors | Independent | Instruction following | 2025 paper plus later vendor rows | Not applicable (no instruction control) |
| 18 | [TTSDS2](https://github.com/ttsds/ttsds) | University of Edinburgh | Independent | Distribution distance to real speech; 2022–2024 systems only | public data, read 2026-12-25 | No |
| 19 | [Artificial Analysis Pronunciation Robustness](https://artificialanalysis.ai/text-to-speech/models) | Artificial Analysis | Independent | Human-judged pass rate on hard spans, 36 models | 2026-12-25 | No |
| 20 | [KoelLabs pronunciation-control leaderboard](https://huggingface.co/spaces/KoelLabs/TTS-pronunciation-control-EN) | Koel Labs Research | Independent | Whether a system obeys phoneme and stress instructions, 16 systems | 2026-12-25 | No |
| 21 | [Async TTS normalisation benchmark](https://huggingface.co/spaces/async-vocie-ai/text-to-speech-normalization-benchmark) | Async | **Vendor-run** | Number, date and currency reading; commercial systems only | 2026-12-25 | No |
| 22 | [Coval TTS benchmark](https://benchmarks.coval.ai/tts) | Coval | Independent | Time to first audible sample over the network and WER, 30 hosted models | 7 days to 2026-12-25 | No (the vendor ran the harness itself) |
| 23 | [Artificial Analysis time to first audio and speed](https://artificialanalysis.ai/text-to-speech/models) | Artificial Analysis | Independent | Time to first audible speech and characters per second through provider APIs, 80 rows | 2026-12-25 | No |
| 24 | [nineninesix WebSocket latency benchmark](https://www.nineninesix.ai/blog/tts-latency-benchmark-websocket-2026) | nineninesix | **Vendor-run** | First audio byte for Gepard against three commercial APIs | measured 2026-08-18 | Gepard 1.0 |
| 25 | [nineninesix run of Coval's harness](https://www.nineninesix.ai/blog/gepard-coval-tts-leaderboard) | nineninesix | **Vendor-run**, independent harness | First audible sample and WER, 30 samples | run 2026-08-25 | Gepard 1.0 |
| 26 | [Picovoice TTS latency benchmark](https://github.com/Picovoice/tts-latency-benchmark) | Picovoice | **Vendor-run** | LLM first token to first speech byte, and CPU cost, for on-device engines | read 2026-12-25 | No |
| 27 | [Gepard technical report, speed tests](https://arxiv.org/abs/2609.04222) | nineninesix | **Vendor-run** | First audio delta, per-stream RTF and aggregate throughput at 1–256 simultaneous streams | report v1 | Gepard 1.0 |
| 28 | [vLLM-Omni technical report, Table 8](https://arxiv.org/abs/2610.09307) | vLLM project | Independent (serving-engine developers) | First packet, RTF and throughput against concurrency for six open-weight model families on an H200 | 2026-10-07 | No |
| 29 | [vLLM blog on TTS serving](https://vllm.ai/blog/2026-06-23-vllm-omni-tts) | vLLM project | Independent | Qwen3-TTS first-packet percentiles against concurrency on two H20 GPUs | 2026-06-23 | No |
| 30 | [Baseten Qwen3-TTS post](https://www.baseten.co/blog/cost-efficient-high-performance-qwen3-tts) | Baseten | Hosting vendor | Throughput, RTF, first audio and price against concurrency on one H100 | 2026-05-14 | No |
| 31 | [Magni engine post](https://www.magnihq.com/blog/we-made-one-gpu-generate-nearly-19-minutes-of-audio-a-second) | Magni | Engine vendor | Throughput, first audio and playback gaps for Qwen3-TTS at 1–512 clients on one H100 | 2026-12-22 | No |
| 32 | Vendor latency and speed claims: [Inworld](https://docs.inworld.ai/tts/tts-models.md), [Smallest.ai](https://docs.smallest.ai/models/text-to-speech/benchmarks/latency.md), [Cartesia](https://cartesia.ai/sonic), [Pocket TTS](https://github.com/kyutai-labs/pocket-tts), [KaniTTS-2](https://huggingface.co/nineninesix/kani-tts-2-en) | Each vendor | **Vendor-run** | Self-reported first-byte time or real-time factor | read 2026-12-25 | No (KaniTTS-2 only) |
| 33 | [NVIDIA NIM TTS performance tables](https://docs.nvidia.com/nim/speech/latest/reference/performances/tts/performance.html) | NVIDIA | **Vendor-run** | First audio against concurrency for Magpie and Chatterbox Multilingual | read Dec 2026 | No |
| 34 | [`gepard-vllm` BENCHMARKING.md](https://github.com/nineninesix-ai/gepard-vllm/blob/main/bench/BENCHMARKING.md) | nineninesix | **Vendor-run** | First audio, real-time factor and throughput at 1, 128 and 256 streams | read 2026-12-25 | Gepard 1.0 |

Rows 33 and 34 come from the companion [open-equivalents](../section_3_open_equivalents_review.md) and [Gepard](04_gepard_integration.md) notes; the rest are in the [TTS benchmark notes](../benchmarks_tts.md), with method and run instructions. Two more Hugging Face arenas, `TTS-AGI/Voice-Clone-Arena` and `TTS-AGI/speech-performance-arena`, were paused. No TTS benchmark published by the Pipecat project was found ([pipecat-ai](https://huggingface.co/pipecat-ai)).

### Listening tests: the best strictly open voice ranks 31st of 113, and the best live-speed one 52nd

**Artificial Analysis, stock voices.** Independent. Paid native English listeners choose blind between two clips of the same text ([method](https://artificialanalysis.ai/methodology/text-to-speech)). Commercial baselines first:

| Rank | Commercial model | Elo ±95% CI |
|---|---|---|
| 1 | Qwen-Audio-3.1-TTS-Plus (Alibaba) | 1360.3 ±17 |
| 2 | Mistral Voxtral 3.1 TTS (Mistral) | 1347.6 ±17 |
| 3 | Fish Audio S3 Pro (Fish Audio) | 1344.0 ±17 |
| 4 | Eleven v4 Turbo (ElevenLabs) | 1343.5 ±13 |
| 5 | Eleven v4 (ElevenLabs) | 1342.0 ±13 |
| 6 | MOSS-TTS-2.0-Pro-Preview (MOSS AI) | 1308.8 ±15 |
| 7 | StepAudio 3 TTS (StepFun) | 1308.7 ±14 |
| 8 | Lightning V3.1 Pro (Oct 2026) (Smallest.ai) | 1300.6 ±16 |
| 9 | Simba 3.5 (SpeechifyAI) | 1300.1 ±14 |
| 10 | Sonic 3.6 (Cartesia) | 1297.4 ±11 |
| 11 | Gemini 3.8 Flash TTS (Google) | 1288.5 ±11 |
| 13 | Realtime TTS-2 (Inworld) | 1277.1 ±12 |
| 21 | v3 Conversational (ElevenLabs) | 1217.4 ±11 |
| 25 | Eleven v3 (ElevenLabs) | 1198.5 ±9 |
| 26 | Sonic 3.5 (Cartesia) | 1198.4 ±10 |
| 51 | TTS-1 HD (OpenAI) | 1108.5 ±10 |
| 57 | Turbo v2.5 (ElevenLabs) | 1093.3 ±10 |
| 59 | Multilingual v2 (ElevenLabs) | 1090.6 ±10 |
| 66 | Flash v2.5 (ElevenLabs) | 1074.4 ±10 |
| 72 | Chirp 3: HD (Google) | 1061.8 ±11 |

All 20 open-weight models on the board:

| Rank | Open-weight model | Licence class | Pooled Elo ±95% CI | Gap to Eleven v4 | Customer service (rank of 109) | Assistants (rank of 106) |
|---|---|---|---|---|---|---|
| 12 | Fish Audio Drama 3 | Custom: Fish; AA: NC | 1281.2 ±14 | −61 | 1344.3 (#9) | 1293.3 (#12) |
| 17 | Fish Audio Drama 3 Preview | Custom: Fish; AA: NC | 1239.9 ±12 | −102 | 1288.9 (#16) | 1247.6 (#18) |
| 18 | Breeze TTS 2 | NC: Breeze | 1233.5 ±11 | −108 | 1282.7 (#17) | 1261.8 (#16) |
| 31 | Ming-3.0-tts | Open: MIT | 1174.8 ±11 | −167 | 1246.3 (#27) | 1200.1 (#28) |
| 52 | Phonon 31M (English) | Open: Apache-2.0 | 1105.0 ±12 | −237 | 1204.8 (#38) | 1086.2 (#61) |
| 53 | Fish Audio S2 Pro | NC: Fish research | 1101.2 ±11 | −241 | 1135.9 (#53) | 1090.7 (#58) |
| 55 | Step Audio EditX (Mar 2026) | NC: flagged by AA | 1098.3 ±11 | −244 | 1097.0 (#77) | 1071.0 (#65) |
| 56 | Voxtral TTS | NC: CC-BY-NC | 1095.4 ±11 | −247 | 1153.2 (#50) | 1139.3 (#44) |
| 74 | Magpie-Multilingual 357M (Feb 2026) | Custom: NVIDIA | 1060.4 ±11 | −282 | 1073.0 (#85) | — |
| 75 | Kokoro 82M v1.0 | Open: Apache-2.0 | 1059.5 ±10 | −282 | 1062.6 (#88) | 1049.2 (#77) |
| 79 | Maya1 | Open: Apache-2.0 | 1047.6 ±11 | −294 | 1077.1 (#82) | 1041.3 (#81) |
| 82 | OpenAudio S1 Mini | NC: Fish research | 1043.0 ±21 | −299 | — | — |
| 89 | Higgs Audio V3 TTS | NC: Boson | 1031.0 ±12 | −311 | 1078.7 (#80) | 1022.5 (#86) |
| 93 | Chatterbox | Open: MIT | 1021.5 ±11 | −320 | 1010.8 (#93) | 981.9 (#93) |
| 95 | Zonos-v0.1 | n/r (AA: commercial) | 1000.0 ±0 | −342 | 1000.0 (#94) | 1000.0 (#91) |
| 97 | VibeVoice 1.5B | Open: MIT; AA: NC | 956.8 ±14 | −385 | 997.6 (#96) | 950.4 (#95) |
| 98 | OpenVoice v2 | n/r (AA: commercial) | 954.8 ±13 | −387 | 973.7 (#100) | 943.8 (#97) |
| 104 | XTTS v2 | NC: Coqui | 914.6 ±15 | −427 | — | — |
| 109 | StyleTTS 2 | n/r (AA: commercial) | 884.6 ±15 | −457 | — | — |
| 112 | MetaVoice v1 | n/r (AA: commercial) | 838.8 ±18 | −503 | 879.4 (#107) | — |

Another 73 commercial rows are left out ([board](https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice), [notes](../benchmarks_tts.md)). Three readings matter for a voice agent:

- **The script changes the ranking.** Phonon 31M is 38th of 109 on customer-service text but 88th of 106 on entertainment text. Category scores are also noisier: the median 95% interval is ±24 on customer service, against ±11 on the pooled board.
- **Phonon 31M beats two ElevenLabs models on customer-service text**: 1204.8, against 1131.8 for Turbo v2.5 and 1097.1 for Flash v2.5. On assistant-style prompts the three are level.
- **The open Qwen3-TTS weights are not rated here.** Alibaba's hosted "Qwen3 TTS" and "Qwen3 TTS Flash" rank 102nd and 99th. Whether they use the same weights is not established.

**TTS Arena V2.** Independent community board: 36,608 crowd votes on 51 models. Rank follows a conservative lower bound, so it does not strictly follow Elo. The conversational column is the closest to agent speech.

| Rank | Model | Licence class | Elo | Votes | Conversational Elo | Status |
|---|---|---|---|---|---|---|
| 1 | Aurora | Not flagged open | 1694 ±42 | 380 | 1648 | ranked |
| 2 | star-june-2026 | Not flagged open | 1626 ±37 | 417 | 1607 | ranked |
| 3 | MiniMax Speech 02 HD | Commercial | 1584 ±21 | 2049 | 1629 | ranked |
| 4 | Inworld TTS 1.5 MAX | Commercial | 1583 ±30 | 709 | 1548 | ranked |
| 11 | Eleven v3 | Commercial | 1557 ±34 | 428 | 1539 | ranked |
| 19 | Eleven Turbo v2.5 | Commercial | 1532 ±21 | 1936 | 1544 | ranked |
| 20 | Eleven Flash v2.5 | Commercial | 1528 ±19 | 1951 | 1524 | ranked |
| 21 | Eleven Multilingual v2 | Commercial | 1522 ±20 | 1993 | 1518 | ranked |
| 26 | Chatterbox | Open: MIT | 1489 ±20 | 2565 | 1481 | ranked |
| 29 | Kokoro v1.0 | Open: Apache-2.0 | 1476 ±21 | 1850 | 1439 | ranked |
| 30 | Cartesia Sonic 2 | Commercial | 1490 ±33 | 480 | 1496 | ranked |
| 33 | Magpie Multilingual | Custom: NVIDIA | 1445 ±22 | 1622 | 1450 | ranked |
| 36 | Maya 1 | Open: Apache-2.0 | 1411 ±32 | 586 | 1420 | ranked |
| 39 | Veena | Custom: Apache-2.0 + Llama | 1391 ±24 | 1212 | 1412 | ranked |
| 42 | CosyVoice 2.0 | n/r | 1380 ±36 | 426 | 1396 | ranked |
| — | Tontaube V1 (pre-filter-fix) | n/r | 1620 ±205 | 4 | — | preliminary |
| — | Tontaube V1 | n/r | 1415 ±50 | 177 | 1476 | preliminary |
| — | Fluxions Vui | Open: Apache-2.0 | 1386 ±51 | 218 | 1357 | preliminary |
| — | StyleTTS 2 | n/r | 1370 ±57 | 163 | 1442 | preliminary |
| — | Audio8-TTS-Realistic-0.6B | Open: Apache-2.0 | 1287 ±147 | 26 | — | preliminary; suspended: vote manipulation |
| — | Spark TTS | NC: CC-BY-NC-SA | 1255 ±68 | 154 | 1268 | preliminary |

Another 30 rows are left out, including some whose weights status is not established ([board](https://huggingface.co/spaces/TTS-AGI/TTS-Arena-V2), [API](https://tts-agi-tts-arena-v2.hf.space/api/models)). No Eleven v4, Ming, Phonon, Qwen3-TTS or Gepard row exists.

**Vapi Humanness Index.** Run by a voice-agent platform with no TTS model of its own. Every model speaks a support line with the same cloned voice, and a human recording sets 100.

| Model | Licence class | Elo | Humanness | Votes |
|---|---|---|---|---|
| Human recording | — | 1291.0 ±5 | 100 | 1,107 |
| Eleven v3 | Commercial | 1284.8 ±5 | 98 | 1,102 |
| Speechify Simba 3.2 | Commercial | 1280.8 ±5 | 97 | 1,119 |
| Grok TTS | Commercial | 1269.4 ±5 | 93 | 1,150 |
| **Orpheus 3B** | Custom: Apache-2.0 + Llama | **1253.7 ±5** | **88** | 1,150 |
| Inworld TTS-1.5-max | Commercial | 1226.8 ±5 | 80 | 1,107 |
| Cartesia Sonic 3.5 | Commercial | 1197.6 ±5 | 71 | 1,131 |
| ElevenLabs Flash v2.5 | Commercial | 1192.9 ±5 | 69 | 1,110 |
| Fish Audio Drama 3 | Custom: Fish; AA: NC | Provisional | — | 27 |
| Higgs TTS 3 | NC: Boson | Provisional | — | 61 |

Orpheus is the only ranked open model. The other 23 model rows are left out, and 11 of the 32 models are still provisional ([board](https://humannessindex.vapi.ai/), [API](https://humannessindex.vapi.ai/api/models)).

**YodaLingua TTS Arena, English.** Independent, one maintainer. All ratings are provisional at 59 or 60 votes, and the bands overlap so widely that the order means little. Its Qwen3-TTS error rates look like a failed run, because no other board shows anything similar ([API](https://thomcles-yodalingua-tts-arena.hf.space/api/leaderboard/en)).

| Model | Licence class | Preference (band) | WER % | RTF on L4 |
|---|---|---|---|---|
| Cartesia Sonic 3.6 | Commercial API | 1188 (1041–1335) | 0.36 | API |
| Inworld TTS-2 | Commercial API | 1152 (1023–1288) | 0.54 | API |
| chatterbox | Open: MIT | 1086 (941–1244) | 0.9 | 1.63 |
| VoxCPM2 | Open: Apache-2.0 | 1043 (932–1207) | 0.45 | 2.07 |
| OmniVoice | NC: CC-BY-NC | 1036 (881–1154) | 1.43 | 0.36 |
| Breeze-TTS-2 | NC: Breeze | 1035 (942–1187) | 1.43 | 4.91 |
| XTTS-v2 | NC: Coqui | 1034 (882–1154) | 0.63 | 0.83 |
| higgs-audio-v3-tts-4b | NC: Boson | 1030 (911–1160) | 0.27 | 1.63 |
| Qwen3-TTS-12Hz-1.7B-Base | Open: Apache-2.0 | 1024 (890–1142) | 8.59 | 3.50 |
| FireRedTTS3 | Open: Apache-2.0 | 1016 (878–1182) | 0.9 | 2.04 |
| Qwen3-TTS-12Hz-0.6B-Base | Open: Apache-2.0 | 1014 (884–1162) | 259.09 | 3.49 |
| dots.tts-soar | Open: Apache-2.0 | 1009 (893–1136) | 0.45 | 2.64 |
| Fish Audio S2 Pro | NC: Fish research | 979 (842–1155) | 0.54 | API |
| MOSS-TTS-Local-Transformer-v1.5 | Open: Apache-2.0 | 945 (789–1072) | 6.18 | 1.59 |
| Audio8-TTS-Preview-0.1b | Custom: not read | 883 (687–1027) | 0.63 | 3.71 |
| Audio8-TTS-Preview-0.6b | Open: Apache-2.0 | 860 (724–960) | 0.54 | 3.32 |
| F5-TTS | NC: CC-BY-NC | 840 (701–968) | 3.67 | 0.28 |
| VieNeu-TTS-v3-Turbo | Open: Apache-2.0 | 824 (671–925) | 1.34 | 1.06 |

Two smaller boards add little. Coval's Voice Arena covers 24 hosted models, 23 of them still preliminary. Its only row with downloadable weights is the hosted Drama 3 preview, first at 1761 on 16 votes ([API](https://benchmarks.coval.ai/api/arena/leaderboard)). The Banaxi-Tech arena, whose operator enters two of the ten models, has 92 battles in total: Kokoro 82M 1123.7, Phonon 31M (Gradium) 1051.5, cirxinx (anonymous) 1020.7, SupraTTS-1.0-Preview 1018.6, tiger-alpha (anonymous) 1005.1, Inflect Micro v2 1000.4, Piper (lessac medium) 938.0, Kitten TTS Nano 0.8 840.6 ([Space](https://huggingface.co/spaces/Banaxi-Tech/TTS-Arena)). It is the only listening data found for Piper, and it ranks Kokoro above Phonon, the reverse of Artificial Analysis.

### Accuracy: plain sentences no longer separate models, but numbers and codes do

**Hugging Face Open TTS Leaderboard, English, fixed voice** (v1.11.1, 23 December 2026). Independent, but submitters run their own jobs, and the hard-sentence set was written by Gradium, maker of Phonon. The first error column averages five English test sets. "Hard sentences" covers numbers, dates, units, phone numbers and URLs. All rows are shown.

| # | Model | Licence class | 5-set error % | Seed-TTS-eval % | Hard sentences % | UTMOS | RTFx | Params (B) |
|---|---|---|---|---|---|---|---|---|
| 1 | neutts-mini-1 | Custom: NeuTTS 1.1 | 1.07 | 0.76 | 2.46 | 4.40 | 19.08ᶜ | 0.047 |
| 2 | tiny-voca-english | Open: Apache-2.0 | 1.10 | 0.67 | 3.02 | 4.55 | 54.19ᶜ | 0.0045 |
| 3 | micro-voca-english | Open: Apache-2.0 | 1.11 | 0.70 | 2.74 | 4.53 | 65.48ᶜ | 0.0023 |
| 4 | pokka | Open: Apache-2.0 | 1.44 | 0.86 | 4.27 | 4.35 | 57.54 | 0.421 |
| 5 | pokka (Mini) | Open: Apache-2.0 | 1.50 | 0.88 | 4.24 | 4.15 | 132.05 | 0.12 |
| 6 | Reverb-TTS | NC: CC-BY-NC | 1.59 | 0.65 | 4.80 | 4.46 | 200.23 | 0.297 |
| 7 | BHOLE | Open: Apache-2.0 | 1.61 | 0.88 | 4.83 | 4.44 | 25.87ᶜ | 0.0058 |
| 8 | phonon-31m-en | Open: Apache-2.0 | 1.66 | 0.82 | 5.27 | 4.45 | 4.70ᶜ | 0.0411 |
| 9 | phonon-13.3m-en | NC: CC-BY-NC | 1.66 | 0.79 | 5.21 | 4.47 | 7.44ᶜ | 0.016 |
| 10 | Underdog-Woof | Custom: not read | 1.67 | 0.92 | 3.90 | 4.45 | 13.47ᶜ | 0.038 |
| 11 | phonon-40m-en | NC: CC-BY-NC | 1.75 | 0.85 | 5.92 | 4.45 | 4.28ᶜ | 0.0505 |
| 12 | Kokoro-82M | Open: Apache-2.0 | 1.84 | 0.76 | 6.64 | 4.51 | 73.29 | 0.08 |
| 13 | Paradee-8M-v1.3 | Open: Apache-2.0 | 1.93 | 0.83 | 6.98 | 4.38 | 49.43 | 0.008 |
| 14 | phonon-6.8m-en | NC: CC-BY-NC | 1.95 | 0.75 | 6.23 | 4.46 | 7.87ᶜ | 0.0095 |
| 15 | maya2-native | Open: Apache-2.0 | 2.12 | 1.24 | 6.48 | 4.13 | 99.48 | 2.03 |
| 16 | nano-edge-tts-standalone | Open: Apache-2.0 | 2.19 | 0.80 | 8.26 | 4.46 | 747.50 | 0.0033 |
| 17 | tiny-voca (M2) | Open: Apache-2.0 | 2.20 | 0.84 | 7.95 | 4.35 | 51.08ᶜ | 0.0045 |
| 18 | tiny-voca (F2) | Open: Apache-2.0 | 2.23 | 0.83 | 8.23 | 4.43 | 56.28ᶜ | 0.0045 |
| 19 | stealth-tts | Open: GPL-3.0 | 2.37 | 0.83 | 7.42 | 4.21 | 331.91 | 0.0001 |
| 20 | neural-concat-tts | Open: MIT | 2.43 | 1.50 | 6.58 | 4.17 | 16.96 | 0.02 |
| 21 | ZONOS3-Mini | Open: Apache-2.0 | 2.48 | 1.16 | 8.79 | 4.35 | 65.47 | 0.8 |
| 22 | IndexTTS-2.5 | Custom: not read | 2.72 | 1.16 | 8.48 | 3.93 | 2.34 | 1.67 |
| 23 | scyllasband | Open: Apache-2.0 | 2.75 | 0.95 | 10.04 | 4.34 | 106.98 | 0.16 |
| 24 | Breeze-TTS-2 | NC: Breeze | 2.79 | 1.09 | 9.63 | 3.92 | 3.29 | 3.47 |
| 25 | echo-tts-base | NC: CC-BY-NC-SA | 2.83 | 0.95 | 10.94 | 4.28 | 4.47 | 2.8 |
| 26 | wilga | NC: CC-BY-NC | 2.86 | 0.95 | 10.35 | 4.25 | 38.46 | 0.006 |
| 27 | Qwen3-TTS-12Hz-1.7B-CustomVoice | Open: Apache-2.0 | 2.87 | 0.94 | 11.38 | 4.43 | 12.82 | 1.92 |
| 28 | Ming-3.0-tts-0.5B | Open: MIT | 3.10 | 0.72 | 12.72 | 4.30 | 1.15 | 1.48 |
| 29 | pocket-tts | Open: CC-BY-4.0 | 3.17 | 0.85 | 13.03 | 4.37 | 9.32 | 0.1 |
| 30 | drama-3 | Custom: Fish; AA: NC | 3.23 | 1.08 | 9.38 | 4.44 | 21.66 | 35 |
| 31 | Inflect-Mini-v3 | Open: Apache-2.0 | 3.29 | 0.76 | 13.37 | 4.46 | 48.37 | 0.0343 |
| 32 | higgs-tts-3-4b | NC: Boson | 3.31 | 1.30 | 7.23 | 4.43 | 60.92 | 4.65 |
| 33 | sanoTTS (heart) | Open: GPL-3.0 | 3.35 | 0.96 | 13.00 | 3.31 | 130.83ᶜ | 0.0023 |
| 34 | Audio8-TTS-Realistic-0.6b | Open: Apache-2.0 | 3.41 | 0.81 | 14.15 | 4.44 | 10.88 | 0.94 |
| 35 | sanoTTS (heart-nano) | Open: GPL-3.0 | 3.42 | 1.06 | 13.34 | 3.89 | 171.17ᶜ | 0.0001 |
| 36 | VibeVoice-Realtime-0.5B | Open: MIT; AA: NC | 3.53 | 1.05 | 13.53 | 4.46 | 2.68 | 1.36 |
| 37 | steer-tts-edge | NC: CC-BY-NC | 3.53 | 0.90 | 13.40 | 4.32 | 95.95 | 0.0155 |
| 38 | supertonic-3 | Custom: OpenRAIL-M | 3.61 | 0.75 | 14.78 | 4.45 | 51.52 | 0.1 |
| 39 | steer-tts | NC: CC-BY-NC | 3.61 | 0.96 | 14.03 | 4.41 | 47.85 | 0.0407 |
| 40 | phonon-4.5m-en-9voices | NC: CC-BY-NC | 3.66 | 1.98 | 10.32 | 4.46 | 7.92ᶜ | 0.0072 |
| 41 | Fun-CosyVoice3-0.5B-2512 (RL) | Open: Apache-2.0 | 3.68 | 0.88 | 15.59 | 4.31 | 2.78 | 0.11 |
| 42 | pawp-tts-1.5m | Open: CC-BY-4.0 | 3.70 | 1.30 | 11.28 | 2.89 | 129.59ᶜ | 0.0015 |
| 43 | chatterbox | Open: MIT | 3.75 | 1.00 | 14.87 | 4.41 | 2.18 | 0.8 |
| 44 | kaji-tts | Custom: not read | 3.78 | 1.74 | 12.94 | 3.25 | 90.70ᶜ | 0.0012 |
| 45 | MOSS-TTS | Open: Apache-2.0 | 3.80 | 2.00 | 11.63 | 4.27 | 6.08 | 8.49 |
| 46 | suxin-light | Open: MIT | 3.92 | 2.41 | 12.91 | 3.93 | 210.47 | 0.0286 |
| 47 | OmniVoice | NC: CC-BY-NC | 3.94 | 0.75 | 16.24 | 4.31 | 40.09 | 0.81 |
| 48 | Voxtral-4B-TTS-2603 | NC: CC-BY-NC | 3.96 | 1.56 | 13.53 | 4.28 | 46.62 | 4 |
| 49 | PiVo-1.4M | Open: Apache-2.0 | 4.84 | 0.83 | 20.70 | 4.33 | 11.31ᶜ | 0.0014 |
| 50 | AuK | Open: MIT | 5.07 | 0.88 | 20.04 | 4.08 | 6.24 | 1.53 |
| 51 | VoxCPM2 | Open: Apache-2.0 | 5.27 | 2.95 | 17.39 | 3.93 | 1.84 | 2.38 |
| 52 | seamless-m4t-v2-large | NC: CC-BY-NC | 5.56 | 1.26 | 22.38 | 3.97 | 155.84 | 1.67 |
| 53 | LFM3-Audio-2B | Custom: LFM, not read | 5.64 | 0.77 | 23.75 | 4.45 | 14.80 | 2.05 |
| 54 | speecht5_tts | Open: MIT | 8.13 | 1.01 | 33.54 | 4.22 | 113.48 | 0.14 |
| 55 | VibeVoice-1.5B | Open: MIT; AA: NC | 8.22 | 5.28 | 26.56 | 3.37 | 22.57 | 2.7 |
| 56 | magpie_tts_multilingual_357m | Custom: NVIDIA | 8.67 | 0.79 | 36.75 | 4.46 | 12.01 | 0.31 |
| 57 | caramel-2 | Open: Apache-2.0 | 11.26 | 2.99 | 41.90 | 3.84 | 2.51 | 1.1 |
| — | LFM2.5-Audio-1.5B | Custom: LFM, not read | — | 1.00 | 14.56 | 4.33 | 1.78 | 1.53 |
| — | higgs-tts-2-3b-base | Custom: not read | — | 1.07 | — | 4.34 | 27.68 | 5.38 |
| — | Inflect-Micro-v2 | Open: Apache-2.0 | — | 1.24 | 11.07 | 4.40 | 90.67 | 0.0093 |
| — | Qwen3-Omni-30B-A3B-Instruct | Open: Apache-2.0 | — | 1.80 | — | 4.43 | 12.36 | 35.26 |
| — | fastspeech2_conformer_with_hifigan | Open: Apache-2.0 | — | 2.37 | — | — | 82.21 | 0.08 |
| — | mms-tts-eng | NC: CC-BY-NC | — | 4.42 | — | — | 87.20 | 0.04 |
| — | bark-small | Open: MIT | — | 6.54 | — | — | 24.75 | 0.4 |
| — | bark | Open: MIT | — | 8.01 | — | — | 11.55 | 1.1 |
| — | Dia-1.6B-0626 | Open: Apache-2.0 | — | 31.98 | — | — | 1.05 | 1.61 |
| — | chatterbox multilingual | Open: MIT | — | — | 32.29 | 4.28 | 1.66 | 0.8 |

ᶜ Speed measured on CPU; not comparable with the other rows, which used one H200 GPU. Rows marked "—" in the first column are outside the five-set average ([leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard)).

- **Plain text is solved.** On Seed-TTS-eval, 51 of 66 models score 1.3% or lower.
- **Hard text is not.** Only 8 of 60 models stay at or below 5%, and 35 exceed 10%.
- **Several of the top rows are weeks old.** neutts-mini-1 and pokka date from December 2026 and have no blind listening result.
- **Not listed:** Gepard, KaniTTS, Orpheus, Sesame CSM, Kyutai TTS 1.6B, F5-TTS, XTTS-v2, Piper, Chatterbox Turbo and CosyVoice 2.

**Same leaderboard, other languages, fixed voice.** Error % by language, for models covering at least six of nine languages. The fourth column averages Gepard's four languages where all four were tested. Gepard is not on the board.

| Model | Licence class | Nine-language average % (coverage) | en/es/pt/nl average % | zh | fr | es | de | it | ja | ko | pt | nl |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| neutts-mini-1 | Custom: NeuTTS 1.1 | 2.36 (9/9) | — | 1.69 | 2.69 | 2.12 | 2.23 | 1.39 | 3.84 | 2.52 | 3.72 | — |
| pokka | Open: Apache-2.0 | 2.85 (9/9) | 3.19 | 1.87 | 3.85 | 2.90 | 2.49 | 1.70 | 4.46 | 2.82 | 4.11 | 4.30 |
| pokka (Mini) | Open: Apache-2.0 | 2.89 (9/9) | — | 1.75 | 4.49 | 2.30 | 2.18 | 2.16 | 4.43 | 2.73 | 4.48 | — |
| OmniVoice | NC: CC-BY-NC | 3.45 (9/9) | 4.11 | 1.08 | 3.57 | 4.12 | 3.96 | 1.67 | 3.83 | 2.64 | 6.28 | 2.12 |
| drama-3 | Custom: Fish; AA: NC | 4.36 (9/9) | 4.40 | 2.04 | 4.80 | 4.79 | 4.12 | 2.95 | 5.37 | 4.92 | 7.06 | 2.51 |
| MOSS-TTS | Open: Apache-2.0 | 5.30 (9/9) | — | 1.43 | 7.06 | 6.12 | 5.52 | 2.57 | 7.70 | 3.24 | 10.29 | — |
| VoxCPM2 | Open: Apache-2.0 | 5.33 (9/9) | 6.51 | 1.84 | 6.40 | 6.31 | 6.48 | 2.50 | 6.02 | 3.12 | 10.06 | 4.42 |
| Qwen3-TTS-12Hz-1.7B-CustomVoice | Open: Apache-2.0 | 5.59 (9/9) | — | 1.46 | 7.68 | 6.78 | 8.91 | 1.83 | 5.00 | 2.77 | 13.05 | — |
| Audio8-TTS-Realistic-0.6b | Open: Apache-2.0 | 5.70 (9/9) | 6.55 | 1.69 | 7.10 | 7.93 | 6.07 | 3.34 | 6.76 | 3.78 | 11.26 | 3.59 |
| higgs-tts-3-4b | NC: Boson | 6.72 (9/9) | 6.92 | 1.82 | 7.29 | 13.95 | 7.87 | 7.52 | 6.16 | 5.26 | 7.27 | 3.16 |
| LFM3-Audio-2B | Custom: LFM, not read | 10.18 (9/9) | 11.31 | 2.94 | 13.99 | 15.48 | 10.97 | 3.30 | 12.70 | 7.00 | 19.57 | 4.56 |
| seamless-m4t-v2-large | NC: CC-BY-NC | 10.99 (9/9) | 10.96 | 5.52 | 15.24 | 14.18 | 11.40 | 4.13 | 16.50 | 7.14 | 19.24 | 4.87 |
| ZONOS3-Mini | Open: Apache-2.0 | 4.29 (8/9) | — | 1.99 | 7.90 | 4.61 | 3.44 | 1.67 | — | 4.40 | 7.81 | — |
| supertonic-3 | Custom: OpenRAIL-M | 5.20 (8/9) | 5.49 | — | 7.71 | 6.21 | 6.06 | 1.93 | 4.03 | 2.32 | 9.70 | 2.44 |
| Fun-CosyVoice3-0.5B-2512 (RL) | Open: Apache-2.0 | 10.26 (8/9) | — | 1.18 | 9.18 | 7.55 | 7.85 | 3.91 | 45.48 | 3.25 | — | — |
| chatterbox multilingual | Open: MIT | 12.05 (8/9) | — | 11.93 | 16.55 | 13.62 | 17.70 | 4.29 | 8.69 | 7.59 | 16.00 | 7.82 |
| VibeVoice-Realtime-0.5B | Open: MIT; AA: NC | 14.89 (8/9) | 19.15 | — | 14.84 | 11.11 | 25.11 | 3.76 | 20.02 | 21.87 | 18.86 | 43.11 |
| Kokoro-82M | Open: Apache-2.0 | 3.03 (7/9) | — | 2.33 | 4.03 | 3.00 | — | 1.57 | 4.76 | — | 3.71 | — |
| Ming-3.0-tts-0.5B | Open: MIT | 3.98 (7/9) | — | 1.68 | 5.46 | 6.35 | 4.45 | — | 4.50 | 2.28 | — | — |
| magpie_tts_multilingual_357m | Custom: NVIDIA | 9.00 (7/9) | — | 2.44 | 16.35 | 15.22 | 12.91 | 3.36 | 4.01 | — | — | — |
| Reverb-TTS | NC: CC-BY-NC | 2.30 (6/9) | — | — | 3.07 | 2.37 | 1.98 | 1.12 | — | — | 3.70 | — |
| pocket-tts | Open: CC-BY-4.0 | 10.14 (6/9) | — | — | 6.34 | 15.97 | 13.66 | 5.47 | — | — | 16.21 | — |
| Voxtral-4B-TTS-2603 | NC: CC-BY-NC | 12.14 (6/9) | 11.28 | — | 17.41 | 11.05 | 15.18 | 6.69 | — | — | 18.53 | 11.57 |

Fifty mostly English-only rows are left out ([leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard)). pokka is the best strictly open row that covers all four of Gepard's languages.

**Human-judged pronunciation, Artificial Analysis.** Independent; at least three reviewers judge over 95% of clips, and 36 models are ranked. "Sequences" are digit strings and codes; "normalisation" is dates, currency and units.

| Rank | Model | Licence class | Overall pass % (95% CI) | Terms | Sequences | Normalisation |
|---|---|---|---|---|---|---|
| 1 | Fish Audio S3 Pro | Commercial | 95.8 (94.4–97.3) | 92.9 | 91.1 | 97.4 |
| 2 | Fish Audio Drama 3 | Custom: Fish; AA: NC | 94.6 (93.3–96.0) | 91.8 | 87.1 | 96.6 |
| 3 | MOSS-TTS-2.0-Pro-Preview | Commercial | 94.5 (92.9–96.0) | 91.1 | 91.3 | 96.2 |
| 4 | Ming-3.0-tts | Open: MIT | 93.2 (91.5–94.9) | 88.5 | 90.6 | 96.5 |
| 5 | Fish Audio Drama 3 Preview | Custom: Fish; AA: NC | 93.2 (91.2–95.1) | 95.9 | 86.3 | 93.6 |
| 7 | Eleven v4 | Commercial | 91.7 (90.0–93.4) | 93.2 | 78.8 | 94.1 |
| 9 | Eleven v4 Turbo | Commercial | 90.1 (87.8–92.3) | 91.4 | 73.9 | 91.9 |
| 10 | Gemini 3.8 Flash TTS | Commercial | 89.5 (87.4–91.5) | 91.5 | 81.4 | 86.1 |
| 16 | Eleven v3 | Commercial | 85.6 (83.1–88.1) | 93.2 | 70.8 | 82.7 |
| 20 | Realtime TTS-2 | Commercial | 80.7 (77.9–83.5) | 91.2 | 79.9 | 73.4 |
| 22 | Voxtral TTS | NC: CC-BY-NC | 78.1 (75.1–81.1) | 92.3 | 67.7 | 69.7 |
| 26 | Sonic 3.6 | Commercial | 74.4 (71.3–77.5) | 86.9 | 63.6 | 64.2 |
| 28 | Breeze TTS 2 | NC: Breeze | 73.4 (70.3–76.6) | 89.1 | 69.6 | 58.0 |
| 35 | Magpie-Multilingual 357M (Feb 2026) | Custom: NVIDIA | 60.2 (56.9–63.5) | 71.8 | 45.5 | 54.2 |
| 36 | Kokoro 82M v1.0 | Open: Apache-2.0 | 55.5 (51.9–59.1) | 77.1 | 33.8 | 39.6 |

Another 21 commercial rows are left out ([board](https://artificialanalysis.ai/text-to-speech/models)). **Kokoro reads only about a third of sequences and 40% of normalisation cases correctly**, so it needs a text normaliser in front of it. Phonon, Qwen3-TTS and Gepard have not been tested. The only other normalisation test found is vendor-run by Async and includes no open model: Async Flash v1.5 scores 87.6% of sentences against 40.3% for ElevenLabs Flash v2.5 ([data](https://huggingface.co/spaces/async-vocie-ai/text-to-speech-normalization-benchmark/blob/main/data/overview.json)).

**Pronunciation control, KoelLabs.** Independent. This asks a different question: does the system obey a phoneme or stress instruction, which is how an agent fixes a customer's name?

| Rank | System | Licence class | Overall (95% CI) | Brand-name phone error % | Reading accuracy |
|---|---|---|---|---|---|
| 1 | Chotu-TTS v0.3 | n/r | 81.7% (75.0%–90.0%) | 3.5 | 88.0% |
| 2 | Kokoro 82M v1.0 | Open: Apache-2.0 | 78.3% (65.0%–83.3%) | 3.9 | 87.0% |
| 2 | BlueV3 v3.0.1 | n/r | 78.3% (73.3%–88.3%) | 4.2 | 91.1% |
| 4 | Paradee 8M v1.3 | Open: Apache-2.0 | 75.0% (65.0%–81.7%) | 4.0 | 86.6% |
| 5 | Pokka 1.0 | Open: Apache-2.0 | 66.7% (56.7%–71.7%) | 5.0 | 89.3% |
| 6 | Fish Audio S3 Pro | Commercial | 58.3% (53.3%–68.3%) | 4.6 | 89.2% |
| 7 | Inworld TTS-2 Flash | Commercial | 56.7% (50.0%–63.3%) | 4.5 | 86.9% |
| 8 | Piper 1.9.1 | Open: GPL-3.0 | 53.3% (41.7%–58.3%) | 6.5 | 85.2% |
| 9 | NeuTTS Nano | Custom: NeuTTS 1.1 | 45.0% (36.7%–48.3%) | 10.5 | 80.7% |
| 10 | Eleven v4 Turbo | Commercial | 43.3% (35.0%–56.7%) | 7.7 | 85.4% |
| 11 | Cartesia Sonic 3.6 | Commercial | 40.0% (36.7%–48.3%) | 5.0 | 84.0% |
| 12–16 | Eleven v4, Qwen-Audio-3.1-TTS-Plus, Murf Falcon 2.1, Gemini 3.8 Flash TTS, Rime Coda V2 | Commercial | 35.0% down to 13.3% | 7.6–10.7 | 78.3–85.0% |

Here Kokoro and Piper beat ElevenLabs and Cartesia ([leaderboard](https://huggingface.co/spaces/KoelLabs/TTS-pronunciation-control-EN)).

**VoiceHub Arena, Seed-TTS-eval English.** Independent, one maintainer, September 2026. It covers Orpheus, Sesame CSM, F5-TTS and XTTS, which the Hugging Face board lacks. Speeds are unoptimised reference code, one request at a time on an A100.

| # | Model | Licence class | WER % | RTF | Peak VRAM MiB |
|---|---|---|---|---|---|
| 1 | Kokoro | Open: Apache-2.0 | 0.96 | 0.019 | 478 |
| 2 | Supertonic | Custom: OpenRAIL-M | 0.98 | 0.064 | 419 |
| 3 | OmniVoice | NC: CC-BY-NC | 0.99 | 0.329 | 3229 |
| 4 | SpeechT5 | Open: MIT | 1.01 | 0.162 | 726 |
| 5 | F5TTS | NC: CC-BY-NC | 1.06 | 0.782 | 1516 |
| 6 | StyleTTS2 | n/r (AA: commercial) | 1.09 | 0.042 | 1068 |
| 7 | Echo-TTS | NC: CC-BY-NC-SA | 1.12 | 0.572 | 9363 |
| 8 | Fish S2 Pro | NC: Fish research | 1.15 | 3.743 | 14653 |
| 9 | XTTS | NC: Coqui | 1.17 | 0.377 | 2045 |
| 10 | ZONOS2 | n/r | 1.18 | 6.228 | 15766 |
| 11 | Chatterbox | Open: MIT | 1.23 | 0.822 | 3244 |
| 12 | MOSS-TTS v1.5 | n/r | 1.23 | 1.390 | 25009 |
| 13 | OuteTTS | n/r | 1.24 | 3.165 | 4374 |
| 14 | VibeVoice-Realtime | Open: MIT; AA: NC | 1.31 | 0.621 | 2034 |
| 15 | Qwen3-TTS 1.7B | Open: Apache-2.0 | 1.38 | 1.770 | 4351 |
| 16 | NeuTTS 2e | Custom: NeuTTS 1.1 | 1.47 | 1.704 | 3476 |
| 17 | CosyVoice 3 · 0.5B | Open: Apache-2.0 | 1.74 | 0.703 | 3430 |
| 18 | Higgs TTS 2 | Custom: not read | 1.74 | 1.172 | 11947 |
| 19 | Inflect-Micro-v2 | Open: Apache-2.0 | 1.76 | 0.014 | 174 |
| 20 | Orpheus 3B | Custom: Apache-2.0 + Llama | 2.00 | 2.583 | 6410 |
| 21 | Zonos v0.1 | n/r (AA: commercial) | 2.30 | 1.768 | 4145 |
| 22 | GPTSoVITS | n/r | 2.64 | 0.322 | 764 |
| 23 | MeloTTS | n/r | 2.64 | 0.020 | 507 |
| 24 | ParlerTTS | n/r | 2.65 | 1.877 | 4507 |
| 25 | Sesame CSM-1B | Open: Apache-2.0 | 2.67 | 2.253 | 4331 |
| 26 | VoxCPM2 | Open: Apache-2.0 | 3.35 | 0.874 | 5568 |
| 27 | OpenVoice | n/r (AA: commercial) | 3.68 | 0.042 | 753 |
| 28 | MMS-TTS English | NC: CC-BY-NC | 6.23 | 0.036 | 162 |
| 29 | Bark small | Open: MIT | 7.74 | 1.351 | 1867 |
| 30 | ConversationTTS | n/r | 8.72 | 2.672 | 4321 |
| 31 | Vui | Open: Apache-2.0 | 12.15 | 0.412 | 3021 |
| 32 | Dia | Open: Apache-2.0 | 67.35 (re-run 4.97) | 3.189 | 9101 |
| 33 | Llasa | n/r | 73.99 (re-run 1.16) | 0.867 | 5498 |

The maintainer later re-ran Dia and Llasa-1B through their official code; those figures are in brackets ([leaderboard file](https://huggingface.co/spaces/VoiceHub/voicehub-arena/blob/main/data/leaderboard.csv), [README](https://github.com/kadirnar/voicehub-arena)).

**EmergentTTS-Eval.** Vendor-run by Boson AI, maker of Higgs. An AI judge compares each model with gpt-4o-mini-tts on expressive and awkward text. Its notes are dated October 2025 or earlier and it has no 2026 model.

| Model (⭐ strongly prompted) | Licence class | Win-rate | WER % | Hard-pronunciation win-rate | Hard-pronunciation WER % |
|---|---|---|---|---|---|
| Gemini-2.5-Flash-Preview-TTS ⭐ | Commercial | 75.57% | 10.39 | 55.73% | 33.57 |
| gpt-4o-mini-tts ⭐ | Commercial | 60.24% | 10.76 | 50.20% | 31.57 |
| BASELINE: gpt-4o-mini-tts | Commercial | 50% | 10.61 | — | 29.90 |
| Higgs Audio V2 | Custom: not read | 38.90% | 19.45 | 6.12% | 63.06 |
| minimax/speech-02-hd | Commercial | 36.77% | 10.07 | 12.85% | 28.77 |
| 11Labs eleven multilingual v2 | Commercial | 33.64% | 11.19 | 14.69% | 31.44 |
| Orpheus TTS | Custom: Apache-2.0 + Llama | 29.44% | 17.71 | 11.63% | 41.04 |
| Qwen 2.5 Omni ⭐ | n/r | 28.99% | 23.03 | 6.12% | 49.51 |
| Qwen 2.5 Omni | n/r | 25.98% | 26.58 | 1.63% | 64.07 |
| Kokoro-82M | Open: Apache-2.0 | 25.89% | 13.41 | 28.36% | 30.10 |
| ResembleAI Chatterbox | Open: MIT | 24.49% | 13.05 | 7.95% | 40.75 |
| KyutAI-TTS | Open: CC-BY-4.0 | 21.94% | 12.72 | 8.57% | 33.43 |
| F5TTS | NC: CC-BY-NC | 17.11% | 16.47 | 3.87% | 42.41 |
| MiniCPM-o | n/r | 17.02% | 31.40 | 1.42% | 82.15 |
| Tortoise-TTS | n/r | 16.36% | 28.62 | 0.90% | 51.87 |
| Zyphra/Zonos | n/r | 14.07% | 19.12 | 4.08% | 45.00 |
| Sesame1B | Open: Apache-2.0 | 13.37% | 32.32 | 5.91% | 80.97 |
| Suno Bark | Open: MIT | 9.02% | 20.71 | 7.14% | 55.88 |
| VITS-VCTK | n/r | 8.47% | 27.45 | 16.53% | 44.30 |

Another 9 commercial rows are left out ([repository](https://github.com/boson-ai/EmergentTTS-Eval-public)).

**Seed-TTS-eval as compiled by the VoxCPM2 authors.** Vendor-compiled; most rows are each author's own claim ([report](https://arxiv.org/html/2606.06928)). Four closed rows are left out.

| Model | Licence class | English WER / SIM | Chinese CER / SIM |
|---|---|---|---|
| Seed-TTS | Commercial or unreleased | 2.25 / 76.2 | 1.12 / 79.6 |
| MiniMax-Speech | Commercial or unreleased | 1.65 / 69.2 | 0.83 / 78.3 |
| CosyVoice 3.5 | Commercial or unreleased | 1.57 / 73.8 | 0.87 / 79.7 |
| Fish Audio S2 (4B) | NC: Fish research | 0.99 / — | 0.54 / — |
| Qwen3-TTS (1.7B) | Open: Apache-2.0 | 1.23 / 71.7 | 1.22 / 77.0 |
| Qwen3-Omni | Open: Apache-2.0 | 1.39 / — | 1.07 / — |
| LongCat-Audio-DiT (3.5B) | n/r | 1.50 / 78.6 | 1.09 / 81.8 |
| OmniVoice (0.8B) | NC: CC-BY-NC | 1.60 / 74.1 | 0.84 / 77.7 |
| ZipVoice (0.1B) | n/r | 1.64 / 66.8 | 1.40 / 75.1 |
| VoxCPM2 (2B) | Open: Apache-2.0 | 1.84 / 75.3 | 0.97 / 79.5 |
| VoxCPM (0.6B) | n/r | 1.85 / 72.9 | 0.93 / 77.2 |
| MOSS-TTS (8B) | Open: Apache-2.0 | 1.85 / 73.4 | 1.20 / 78.8 |
| OpenAudio-s1-mini | NC: Fish research | 1.94 / 55.0 | 1.18 / 68.5 |
| FireRedTTS-2 | n/r | 1.95 / 66.5 | 1.14 / 73.6 |
| F5-TTS (0.3B) | NC: CC-BY-NC | 2.00 / 67.0 | 1.53 / 76.0 |
| CosyVoice 3 (0.5B) | Open: Apache-2.0 | 2.02 / 71.8 | 1.16 / 78.0 |
| VoxCPM1.5 | n/r | 2.12 / 71.4 | 1.18 / 77.0 |
| IndexTTS2 (1.5B) | Custom: bilibili terms | 2.23 / 70.6 | 1.03 / 76.5 |
| HiggsAudio-v2 (3B) | Custom: not read | 2.44 / 67.7 | 1.50 / 74.0 |
| MaskGCT | n/r | 2.62 / 71.7 | 2.27 / 77.4 |
| Qwen2.5-Omni | n/r | 2.72 / 63.2 | 1.70 / 75.2 |
| VibeVoice (1.5B) | Open: MIT; AA: NC | 3.04 / 68.9 | 1.16 / 74.4 |
| CosyVoice 2 (0.5B) | n/r | 3.09 / 65.9 | 1.38 / 75.7 |
| Spark-TTS | NC: CC-BY-NC-SA | 3.14 / 57.3 | 1.54 / 66.0 |
| FireRedTTS | n/r | 3.82 / 46.0 | 1.51 / 63.5 |
| CosyVoice | n/r | 4.29 / 60.9 | 3.63 / 72.3 |

**Other academic and vendor tests**

| Benchmark | Status | Result |
|---|---|---|
| TTSDS2, closeness to real speech (real speech 91.63) | Independent; 2022–2024 systems only | maskgct 90.31, f5 89.55, e2 89.49, tortoise 87.76, gptsovits_2 87.22, pheme 87.05, fishspeech_1_5 86.82, vevo 86.52, voicecraft_830 86.38, hierspeechpp_1_1 86.34, metavoice 86.33, whisperspeech_medium 86.19, xtts_2 85.21, styletts2 84.68, speecht5 82.58, openvoice_2 82.46, bark 82.23, valle_v2 82.11, naturalspeech2 81.23, parlertts_large_1_0 79.51 ([data](https://huggingface.co/datasets/ttsds/leaderboard_data/blob/main/ttsds/en_aggregated_multilingual.csv)) |
| LibriSpeech-PC, WER % / SIM | Vendor-compiled, 2024 | F5-TTS 2.42 / 0.66; FireRedTTS 2.69 / 0.47; E2 TTS 2.95 / 0.69; CosyVoice 3.59 / 0.66 ([paper](https://arxiv.org/html/2410.06885v3)) |
| InstructTTSEval, instruction following (three English scores) | Independent paper | Gemini 2.5 Flash TTS 92.3 / 93.8 / 80.1; gpt-4o-mini-tts 76.4 / 74.3 / 54.8; Parler-TTS-mini 63.4 / 48.7 / 28.6 ([paper](https://arxiv.org/html/2506.16381v1)) |
| InstructTTSEval, later rows | Vendor-run | VoxCPM2 84.2 / 83.2 / 71.4; Qwen3-TTS VoiceDesign 82.9 / 82.4 / 68.4 ([VoxCPM2](https://arxiv.org/html/2606.06928), [Qwen3-TTS](https://arxiv.org/html/2601.15621)) |
| Long texts of 200–2,000 words, English WER % | Vendor-run by Qwen | Qwen3-TTS-25Hz 1.225; VibeVoice 1.780; Qwen3-TTS-12Hz 2.812; Higgs v2 6.917; VoxCPM 7.474 ([report](https://arxiv.org/html/2601.15621)) |

### Latency: check where the clock stops before comparing anything

| Benchmark | Status | Clock starts | Clock stops | Network included? | Load |
|---|---|---|---|---|---|
| [Coval](https://github.com/coval-ai/benchmarks/blob/main/docs/methodology.md) | Independent | Request on an already open connection | First **audible** sample, so leading silence counts | Yes, from AWS us-east-1 | One call every 30 minutes |
| [Artificial Analysis](https://artificialanalysis.ai/methodology/text-to-speech) | Independent | Full text submitted | First **audible** speech | Yes | 12 prompts a day |
| [Open TTS Leaderboard](https://github.com/huggingface/open-tts-leaderboard) | Independent | Request to the model | First **chunk**, or the end of generation if the model does not stream | No, same machine | One request at a time |
| [Vapi](https://github.com/VapiAI/humanness-index) | Platform vendor | Request sent | First audio; byte or audible not stated | Yes | 50 sequential trials |
| [Gepard report](https://arxiv.org/abs/2609.04222) | **Vendor-run** | Request start | First audio **chunk** | No, localhost | 1 to 256 streams, all started at once |
| [nineninesix WebSocket test](https://www.nineninesix.ai/blog/tts-latency-benchmark-websocket-2026) | **Vendor-run** | Request on an open WebSocket | First audio **byte** | Yes, from AWS us-west-1 | 10 calls per text length |
| [nineninesix on Coval's harness](https://www.nineninesix.ai/blog/gepard-coval-tts-leaderboard) | **Vendor-run** | As Coval | First **audible** sample | Yes, but the round trip was removed for Gepard only | 30 samples |
| [Picovoice](https://github.com/Picovoice/tts-latency-benchmark) | **Vendor-run** | The language model's first token | First byte of speech | Cloud engines only | About 200 simulated turns |

First byte and first audible sound can differ by 350 ms on the same service: Google Chirp 3 HD opens with 352 ms of silence on Coval.

**Coval, hosted services, 7 days to 25 December 2026.** WER here is Coval's own test and cannot be set beside other tables.

| Rank | Provider/model | Licence class | p50 ms | p95 ms | Leading silence p50 ms | WER % |
|---|---|---|---|---|---|---|
| 1 | palabra/palabra-tts-v1 | Commercial | 31.8 | 52.8 | 0.0 | 1.52 |
| 2 | deepdub/dd-etts-3.3 | Commercial | 43.6 | 61.5 | 0.0 | 1.45 |
| 3 | gradium/gradium-tts-beta-202609 | Commercial | 48.6 | 91.5 | 0.0 | 1.67 |
| 4 | inworld/inworld-tts-2-flash | Commercial | 51.5 | 62.5 | 0.0 | 1.60 |
| 5 | rime/coda | Commercial | 65.0 | 135.2 | 23.0 | 1.60 |
| 6 | speechify/simba-3.2 | Commercial | 76.4 | 111.9 | 6.0 | 1.69 |
| 7 | nari/qwen3-tts-fast | **Open: Apache-2.0 weights** | 76.5 | 108.2 | 10.0 | 1.65 |
| 13 | elevenlabs/eleven_v4_turbo | Commercial | 186.6 | 220.8 | 71.0 | 1.53 |
| 16 | elevenlabs/eleven_flash_v2_5 | Commercial | 227.5 | 258.7 | 76.0 | 1.71 |
| 19 | deepgram/aura-2-thalia-en | Commercial | 265.4 | 451.0 | 119.0 | 1.71 |
| 21 | cartesia/sonic-3.6 | Commercial | 290.4 | 333.9 | 141.0 | 1.32 |
| 23 | fishaudio/drama-3-preview-us-east | Custom: Fish; AA: NC | 333.3 | 376.8 | 70.0 | 1.26 |
| 28 | google/chirp-3-hd | Commercial | 466.4 | 680.8 | 352.0 | 1.45 |
| 30 | alibaba/qwen3-tts-flash-realtime | Commercial | 712.8 | 753.8 | 93.0 | 2.66 |

The other 16 commercial rows are left out ([board](https://benchmarks.coval.ai/tts), [latency API](https://benchmarks-api-6wxgp27p2a-ue.a.run.app/v3/tts/latency?window=7d)). Two more hosted open-weight models have accuracy but no current latency: `baseten/qwen3-tts-1.7b` at 1.61% WER and `guava/daytona-tts` (licence n/r) at 1.53%. **Gepard is not on this board.**

**Artificial Analysis, through provider APIs.** Open rows describe a hosted copy, not your own server.

| Rank | Model (API host) | Licence class | Median ms | p10–p90 | First chunk ms | Streams? | Chars/s |
|---|---|---|---|---|---|---|---|
| 2 | Realtime TTS-2 Flash (Inworld) | Commercial | 79 | 73–106 | 71 | yes | 240.1 |
| 6 | Simba 3.2 (SpeechifyAI) | Commercial | 91 | 84–113 | 82 | yes | — |
| 10 | Falcon 2 (Murf AI) | Commercial | 126 | 97–157 | 85 | yes | — |
| 17 | Fish Audio S2 Pro (Fish Audio) | NC: Fish research | 177 | 160–233 | 169 | yes | 121.9 |
| 22 | Fish Audio Drama 3 Preview (Fish Audio) | Custom: Fish; AA: NC | 191 | 170–206 | 188 | yes | 104.7 |
| 27 | Fish Audio Drama 3 (Fish Audio) | Custom: Fish; AA: NC | 253 | 233–303 | 182 | yes | 95.3 |
| 30 | Sonic 3.6 (Cartesia) | Commercial | 264 | 211–346 | 123 | yes | 205.4 |
| 33 | Gemini 3.8 Flash-Lite TTS (Google) | Commercial | 293 | 265–357 | 281 | yes | 117.0 |
| 38 | Breeze TTS 2 (BreezeBlue) | NC: Breeze | 390 | 289–818 | 365 | yes | 55.5 |
| 43 | Speech 2.8 Turbo (MiniMax) | Commercial | 419 | 382–446 | 258 | yes | — |
| 53 | Voxtral TTS (Mistral) | NC: CC-BY-NC | 636 | 522–857 | 560 | yes | 119.5 |
| 61 | Kokoro 82M v1.0 (DeepInfra) | Open: Apache-2.0 | 853 | 542–1870 | 581 | no | 380.4 |
| 64 | Kokoro 82M v1.0 (Telnyx) | Open: Apache-2.0 | 1442 | 864–2686 | 1089 | no | 197.1 |
| 66 | TTS-1 (OpenAI) | Commercial | 1545 | 979–2256 | 1492 | yes | 182.9 |
| 69 | Kokoro 82M v1.0 (Replicate) | Open: Apache-2.0 | 1637 | 995–8983 | 1333 | no | 218.1 |
| 78 | Ming-3.0-tts (Ant Group) | Open: MIT | 3749 | 1568–11720 | 3586 | no | 49.8 |

Another 64 commercial rows are left out. ElevenLabs is not measured on this test ([table](https://artificialanalysis.ai/text-to-speech/models)).

**Hugging Face Open TTS Leaderboard, streaming on a GPU.** The best reference for a self-hosted server at low load. All 41 rows are shown. The name in brackets is a third-party engine.

| Model (runtime) | Licence class | H200 p50 / p95 ms | A100 p50 / p95 ms | RTFx | Chunk streaming |
|---|---|---|---|---|---|
| ZONOS3-Mini | Open: Apache-2.0 | 9.8 / 11.1 | 12.1 / 13.7 | 17.00 | yes |
| pocket-tts (audio.cpp) | Open: CC-BY-4.0 | 12.4 / 17.0 | 28.5 / 31.5 | 16.79 | yes |
| Qwen3-TTS-12Hz-1.7B-CustomVoice (audio.cpp) | Open: Apache-2.0 | 15.1 / 17.4 | 22.0 / 25.8 | 8.86 | yes |
| Qwen3-TTS-12Hz-1.7B-CustomVoice (photon) | Open: Apache-2.0 | 17.9 / 18.3 | 33.1 / 34.3 | 17.10 | yes |
| Qwen3-TTS-GGUF | Open: Apache-2.0 | 14.8 / 19.7 | 20.9 / 25.1 | 8.94 | yes |
| LFM2.5-Audio-1.5B (audio.cpp) | Custom: LFM, not read | 18.1 / 20.9 | 26.6 / 28.7 | 11.53 | yes |
| maya2-native | Open: Apache-2.0 | 14.3 / 24.5 | 19.1 / 20.5 | 7.44 | yes |
| Qwen3-TTS-12Hz-0.6B-CustomVoice (photon) | Open: Apache-2.0 | 27.3 / 28.0 | 45.2 / 50.7 | 18.68 | yes |
| VibeVoice-1.5B (audio.cpp) | Open: MIT; AA: NC | 25.9 / 28.2 | 37.0 / 41.0 | 6.62 | yes |
| Breeze-TTS-2 | NC: Breeze | 32.8 / 33.6 | 44.1 / 46.5 | 3.25 | yes |
| pocket-tts | Open: CC-BY-4.0 | 31.2 / 36.8 | 41.0 / 44.0 | 10.12 | yes |
| LFM3-Audio-2B | Custom: LFM, not read | 37.3 / 42.5 | 60.5 / 79.6 | 2.67 | yes |
| VoxCPM2 (audio.cpp) | Open: Apache-2.0 | 38.6 / 42.5 | 50.4 / 56.1 | 6.11 | yes |
| s2-pro (audio.cpp) | NC: Fish research | 42.0 / 46.5 | 62.5 / 71.9 | 2.11 | yes |
| Breeze-TTS-2 (audio.cpp) | NC: Breeze | 41.4 / 48.1 | 56.9 / 68.8 | 3.22 | yes |
| scyllasband | Open: Apache-2.0 | 38.8 / 49.9 | 53.6 / 69.1 | 78.01 | no |
| Voxtral-4B-TTS-2603 (audio.cpp) | NC: CC-BY-NC | 49.9 / 52.4 | 78.6 / 82.0 | 9.46 | yes |
| VibeVoice-Realtime-0.5B | Open: MIT; AA: NC | 48.8 / 58.9 | 79.6 / 91.4 | 2.90 | yes |
| LFM2.5-Audio-1.5B | Custom: LFM, not read | 58.4 / 66.0 | 97.3 / 99.7 | 1.97 | yes |
| Voxtral-4B-TTS-2603 | NC: CC-BY-NC | 67.4 / 73.5 | 115.5 / 120.5 | 9.71 | yes |
| Inflect-Micro-v2 | Open: Apache-2.0 | 58.6 / 80.0 | 66.7 / 88.6 | 100.52 | no |
| higgs-tts-3-4b | NC: Boson | 89.3 / 93.0 | 155.6 / 164.3 | 8.02 | yes |
| drama-3 | Custom: Fish; AA: NC | 90.3 / 95.3 | — | 7.71 | yes |
| Kokoro-82M (photon) | Open: Apache-2.0 | 74.3 / 103.6 | 77.8 / 123.6 | 48.79 | no |
| VoxCPM2 | Open: Apache-2.0 | 94.1 / 107.5 | 157.5 / 159.7 | 1.70 | yes |
| Kokoro-82M | Open: Apache-2.0 | 88.5 / 117.1 | 102.7 / 130.6 | 47.78 | no |
| Ming-3.0-tts-0.5B | Open: MIT | 148.7 / 157.3 | 254.3 / 261.6 | 1.12 | yes |
| Inflect-Mini-v3 | Open: Apache-2.0 | 120.2 / 211.7 | 143.8 / 262.3 | 48.83 | no |
| Reverb-TTS | NC: CC-BY-NC | 208.7 / 246.8 | 333.3 / 356.8 | 26.31 | no |
| Qwen3-TTS-12Hz-1.7B-CustomVoice | Open: Apache-2.0 | 279.6 / 302.3 | 389.0 / 395.7 | 3.52 | yes |
| OmniVoice (audio.cpp) | NC: CC-BY-NC | 272.5 / 653.5 | 397.8 / 898.5 | 16.36 | no |
| seamless-m4t-v2-large | NC: CC-BY-NC | 510.7 / 814.1 | 898.8 / 1562.9 | 9.08 | no |
| pokka (Mini) | Open: Apache-2.0 | — | 5.1 / 11.9 | 112.68ᴬ | yes |
| suxin-light | Open: MIT | — | 16.3 / 17.3 | 179.26ᴬ | no |
| pokka | Open: Apache-2.0 | — | 13.5 / 24.6 | 46.93ᴬ | yes |
| nano-edge-tts-standalone | Open: Apache-2.0 | — | 23.1 / 35.0 | 106.39ᴬ | yes |
| Paradee-8M-v1.3 | Open: Apache-2.0 | — | 93.4 / 109.2 | 43.72ᴬ | no |
| Audio8-TTS-Realistic-Air (llama.cpp) | n/r | — | 548.2 / 606.9 | 1.03ᴬ | yes |
| supertonic-3 (audio.cpp) | Custom: OpenRAIL-M | — | 600.1 / 1813.6 | 8.12ᴬ | no |
| supertonic-3 | Custom: OpenRAIL-M | — | 1911.3 / 2051.8 | 3.17ᴬ | no |
| Fun-CosyVoice3-0.5B-2512 (RL) | Open: Apache-2.0 | — | 2565.7 / 8039.2 | 1.46ᴬ | yes |

ᴬ Speed measured on an A100 because no H200 run exists ([leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard)). **The engine matters more than the model**: Qwen3-TTS takes 279.6 ms on the default backend and 15 to 18 ms on two others. Kokoro does not stream inside a sentence, so its figure is the time to synthesise a whole one.

**nineninesix WebSocket test, 18 August 2026. Vendor-run; first audio byte, not audible sound** ([post](https://www.nineninesix.ai/blog/tts-latency-benchmark-websocket-2026)):

| System | Licence class | Short / medium / long text, median ms |
|---|---|---|
| Gepard 1.0, hosted API | Custom: Apache-2.0 + NVIDIA codec | 49.4 / 50.1 / 49.9 |
| Cartesia Sonic 3.5 | Commercial | 102.2 / 94.5 / 122.6 |
| ElevenLabs Flash v2.5 | Commercial | 175.2 / 185.1 / 186.5 |
| Gradium default | Commercial | 218.6 / 218.3 / 219.9 |

The vendor adds that "measured to the first audible sample, our ranking is not first". The hosted API has since moved to a different engine, so these figures may no longer describe it or predict the open weights (see the Gepard section).

**Self-reported speed against outside measurement**

| Model | Vendor claim | Outside measurement |
|---|---|---|
| Inworld TTS-2 / TTS-2 Flash | 100 / 20 ms p90, network excluded ([docs](https://docs.inworld.ai/tts/tts-models.md)) | 171.4 / 51.5 ms median on Coval |
| Cartesia Sonic | "under 90ms", clock not defined ([page](https://cartesia.ai/sonic)) | Sonic 3.6: 290.4 ms on Coval, 264 on Artificial Analysis, 101 on Vapi |
| Smallest Lightning v3.1 Pro | About 200 ms at 40 concurrent requests ([docs](https://docs.smallest.ai/models/text-to-speech/benchmarks/latency.md)) | 237.5 ms on Coval |
| Pocket TTS, CPU | "~200ms" ([repository](https://github.com/kyutai-labs/pocket-tts)) | 125.9 ms on the Open TTS Leaderboard |
| Gepard 1.0 | "~50 ms" ([card](https://huggingface.co/nineninesix/gepard-1.0)) | **None** |

### Throughput: Qwen3-TTS has the strongest published load curve

**vLLM-Omni report, one test on H200 GPUs, October 2026.** Run by the serving-engine project, not a model vendor. Cells show median first packet in ms / RTF at C simultaneous requests, using the tuned profile ([report, Table 8](https://arxiv.org/abs/2610.09307)).

| Model (mode) | Licence class | C=1 | C=8 | C=16 | C=64 | Default first packet at C=64 | Audio-s per s at C=64 |
|---|---|---|---|---|---|---|---|
| Qwen3-TTS Base (voice cloning) | Open: Apache-2.0 | 24.9 / 0.067 | 30.8 / 0.077 | 37.2 / 0.089 | 220.9 / 0.198 | 552.8 | 282.1 |
| Qwen3-TTS CustomVoice (preset voice) | Open: Apache-2.0 | 15.3 / 0.064 | 20.3 / 0.068 | 21.8 / 0.073 | 29.1 / 0.100 | 121.3 | 612.1 |
| Qwen3-TTS CustomVoice (voice design) | Open: Apache-2.0 | 16.8 / 0.065 | 21.6 / 0.071 | — | — | — | — |
| CosyVoice 3 (voice cloning) | Open: Apache-2.0 | 325.8 / 0.067 | 529.1 / 0.129 | 746.9 / 0.205 | 1,673.8 / 0.608 | 51,145.9 | 78.4 |
| Higgs Audio v3 | NC: Boson | 79.6 / 0.121 | 83.4 / 0.121 | 89.1 / 0.128 | 148.2 / 0.175 | 7,208.8 | 311.0 |
| Fish Speech S2 Pro (voice cloning) | NC: Fish research | 128.5 / 0.281 | 199.4 / 0.465 | 266.6 / 0.654 | 2,166.0 / 1.466 | 22,326.2 | 40.4 |
| MOSS-TTS-Local (voice cloning) | Open: Apache-2.0 | 27.6 / 0.075 | 44.0 / 0.115 | 55.1 / 0.145 | 145.2 / 0.219 | 285.2 | 239.2 |
| Voxtral-4B TTS | NC: CC-BY-NC | 74.5 / 0.107 (default) | 117.3 / 0.180 (default) | — | — | — | — |

The load is a closed loop, and cloning rows assume the reference clip is already cached. **Only Qwen3-TTS with a preset voice stays under 30 ms at 64 requests.** Untuned defaults are far worse: CosyVoice 3 reaches 51 seconds.

**Other load sweeps.** Each row group is its own test, with its own hardware and load shape. Compare within a group only.

| System and hardware | Licence class | Who measured | Median first audio by concurrent streams | Other |
|---|---|---|---|---|
| **Gepard 1.0**, RTX PRO 6000 96 GB, burst ([report](https://arxiv.org/abs/2609.04222)) | Custom: Apache-2.0 + NVIDIA codec | **Vendor** | 1: 46 ms; 32: 157; 128: 342; 256: 716 | RTF 0.067, 0.221, 0.710, **1.214**; total 15.0×, 116.1×, 168.3×, 203.9× real time |
| **Gepard 1.0**, same card ([BENCHMARKING.md](https://github.com/nineninesix-ai/gepard-vllm/blob/main/bench/BENCHMARKING.md)) | Same | **Vendor** | 1: 47 ms; 128: 342; 256: 716 | RTF 0.068, 0.623, **1.181**; total 14.7×, 187.0×, 211.2× |
| Gepard 1.0 on vLLM-Omni with an unmerged speed-up, RTX 5090 ([PR #12727](https://github.com/vllm-project/vllm-omni/pull/12727)) | Same | Pull-request author | 1: 190 ms; 4: 430; 16: 5,600 | Fully licensed server, far slower |
| KaniTTS-2, RTX 5080 ([card](https://huggingface.co/nineninesix/kani-tts-2-en)) | Custom: LFM, not read | **Vendor** | None published | RTF about 0.2, one stream |
| Qwen3-TTS on one H100 ([Baseten](https://www.baseten.co/blog/cost-efficient-high-performance-qwen3-tts)) | Open: Apache-2.0 | Hosting vendor | 1: 57 ms; 8: 142; 16: 193; 25: 271; 32: 678 | USD 3.04 per million characters at 25 streams |
| Qwen3-TTS cloning, two H20s ([vLLM blog](https://vllm.ai/blog/2026-06-23-vllm-omni-tts)) | Open: Apache-2.0 | Engine project | 1: 71 ms; 8: 287; 16: 516; 32: 634; 64: 1,051 | June 2026, before later tuning |
| Qwen3-TTS cloning, one H100, 512 clients ([Magni](https://www.magnihq.com/blog/we-made-one-gpu-generate-nearly-19-minutes-of-audio-a-second)) | Open: Apache-2.0 | Engine vendor | 512: 240 ms on Magni; 3,500 on vLLM-Omni | 1,121 against 604 audio-seconds per second; playback gaps in 3.1% against 99.9% of streams |
| Magpie Multilingual NIM, A100 ([NVIDIA](https://docs.nvidia.com/nim/speech/latest/reference/performances/tts/performance.html)) | Custom: NVIDIA | **Vendor** | Averages: 1: 48 ms; 8: 80; 16: 109; 32: 180; 64: 330 | The NIM server is proprietary |
| Chatterbox Multilingual NIM, A100 (same page) | Open: MIT | NVIDIA | Averages: 8: 517 ms; 32: 952; 64: 1,457 | Same server |
| Fish Audio Drama 3, H200 ([card](https://huggingface.co/fishaudio/drama-3)) | Custom: Fish; AA: NC | **Vendor** | 1: 89 ms; 8: 153; 16: 210; 32: 305 | — |

- **256 Gepard streams is not a live-call capacity.** At that load each stream is generated more slowly than it plays (RTF above 1). The vendor advises 64 to 128 streams for live use.
- **Gepard's audio may stutter under load; this needs a test.** Its server sends about 0.47 s of audio first and then chunks of about 4.0 s ([gepard-vllm](https://github.com/nineninesix-ai/gepard-vllm)). If each chunk is sent only when complete, long sentences need an RTF below roughly 0.12 to play without a gap, and the published figure at 32 streams is 0.221. This is a calculation, not a measurement.
- **No load curve was found** for Kokoro, Phonon, Ming-3.0-tts, ZONOS3-Mini, pokka or Pocket TTS.

### CPU only: Phonon starts speaking in 20 ms where Kokoro needs 850 ms

**Hugging Face Open TTS Leaderboard, 8 virtual CPUs and 32 GB, one request at a time.** Independent. All 31 rows are shown.

| # | Model (runtime) | Licence class | p50 / p95 ms | RTFx | Chunk streaming | Params (B) |
|---|---|---|---|---|---|---|
| 1 | sanoTTS (heart-nano) | Open: GPL-3.0 | 2.1 / 2.8 | 165.93 | yes | 0.0001 |
| 2 | stealth-tts | Open: GPL-3.0 | 1.9 / 3.2 | 146.05 | yes | 0.0001 |
| 3 | pawp-tts-1.5m | Open: CC-BY-4.0 | 3.3 / 6.0 | 75.08 | yes | 0.0015 |
| 4 | PiVo-1.4M | Open: Apache-2.0 | 3.1 / 6.3 | 14.09 | yes | 0.0014 |
| 5 | sanoTTS (heart) | Open: GPL-3.0 | 4.3 / 6.3 | 84.99 | yes | 0.0023 |
| 6 | phonon-4.5m-en-9voices | NC: CC-BY-NC | 10.5 / 16.7 | 17.12 | yes | 0.0072 |
| 7 | phonon-6.8m-en | NC: CC-BY-NC | 13.6 / 20.7 | 17.59 | yes | 0.0095 |
| 8 | phonon-13.3m-en | NC: CC-BY-NC | 15.8 / 27.5 | 19.48 | yes | 0.016 |
| 9 | phonon-31m-en | Open: Apache-2.0 | 19.5 / 28.4 | 16.26 | yes | 0.0411 |
| 10 | phonon-40m-en | NC: CC-BY-NC | 26.4 / 38.0 | 14.42 | yes | 0.0505 |
| 11 | neutts-mini-1 | Custom: NeuTTS 1.1 | 28.2 / 41.0 | 19.62 | yes | 0.047 |
| 12 | nano-edge-tts-standalone | Open: Apache-2.0 | 43.6 / 84.2 | 39.14 | yes | 0.0033 |
| 13 | pocket-tts | Open: CC-BY-4.0 | 125.9 / 164.9 | 3.19 | yes | 0.1 |
| 14 | pocket-tts (audio.cpp) | Open: CC-BY-4.0 | 73.6 / 182.3 | 2.49 | yes | 0.1 |
| 15 | pokka (Mini) | Open: Apache-2.0 | 78.0 / 187.9 | 9.90 | yes | 0.12 |
| 16 | ZONOS3-Mini | Open: Apache-2.0 | 163.2 / 228.3 | 3.11 | yes | 0.8 |
| 17 | suxin-light | Open: MIT | 111.8 / 251.4 | 30.33 | no | 0.0286 |
| 18 | micro-voca-english | Open: Apache-2.0 | 93.5 / 333.1 | 43.75 | no | 0.0023 |
| 19 | LFM2.5-Audio-1.5B (audio.cpp) | Custom: LFM, not read | 273.6 / 341.1 | 1.20 | yes | 1.53 |
| 20 | Paradee-8M-v1.3 | Open: Apache-2.0 | 136.4 / 347.6 | 33.10 | no | 0.008 |
| 21 | tiny-voca-english | Open: Apache-2.0 | 106.4 / 370.9 | 38.28 | no | 0.0045 |
| 22 | tiny-voca (M2) | Open: Apache-2.0 | 135.0 / 386.6 | 26.62 | no | 0.0045 |
| 23 | tiny-voca (F2) | Open: Apache-2.0 | 144.2 / 396.1 | 27.42 | no | 0.0045 |
| 24 | scyllasband | Open: Apache-2.0 | 413.6 / 741.4 | 11.61 | no | 0.16 |
| 25 | LFM3-Audio-2B | Custom: LFM, not read | 689.9 / 871.6 | 0.16 | yes | 2.05 |
| 26 | Underdog-Woof | Custom: not read | 495.2 / 934.5 | 8.46 | no | 0.038 |
| 27 | pokka | Open: Apache-2.0 | 522.5 / 1260.0 | 1.90 | yes | 0.421 |
| 28 | Inflect-Micro-v2 | Open: Apache-2.0 | 526.7 / 1292.4 | 8.18 | no | 0.0093 |
| 29 | Kokoro-82M (photon) | Open: Apache-2.0 | 803.3 / 2259.6 | 5.39 | no | 0.08 |
| 30 | Kokoro-82M | Open: Apache-2.0 | 852.2 / 2373.6 | 5.46 | no | 0.08 |
| 31 | supertonic-3 (audio.cpp) | Custom: OpenRAIL-M | 1552.8 / 4371.8 | 3.03 | no | 0.1 |

The tiniest models at the top are fast but have no listening evidence ([leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard)). Gepard's published inference stack requires a CUDA GPU ([gepard-inference](https://github.com/nineninesix-ai/gepard-inference)).

**Picovoice, Ryzen 7 5700X.** Vendor-run; Picovoice makes Orca. The clock starts at the language model's first token, so engines that wait for the full text lose by design. Core-hours below 1.0 mean one core keeps up with playback. Starred values are capped in the source chart ([docs](https://picovoice.ai/docs/benchmark/tts/)).

| Engine | Licence class | First token to speech, ms | Core-hours per audio hour | Peak RAM |
|---|---|---|---|---|
| Picovoice Orca | Commercial | 106 | 0.065 | 41 MB |
| ElevenLabs, streamed text | Commercial | 335 | cloud | cloud |
| Azure TTS | Commercial | 1,580 | cloud | cloud |
| eSpeak-NG | Open: GPL-3.0 | 1,614 | — | — |
| Soprano | n/r | 1,702 | 4.1 | 700 MB |
| Pocket TTS | Open: CC-BY-4.0 | 1,713 | 0.37 | 610 MB |
| Piper | Open: GPL-3.0 | 1,720 | 0.35 | 2.6 GB |
| Supertonic 2 | n/r | 2,612 | 0.52 | 450 MB |
| NeuTTS Nano | Custom: NeuTTS 1.1 | 2,952 | 7.3 | 2.1 GB |
| Kokoro | Open: Apache-2.0 | 3,658 | 1.3 | 1.9 GB |
| Kitten TTS Nano 0.8 | n/r | 10,483* | 3.1 | 320 MB |
| Chatterbox Turbo | Open: MIT | 48,281* | 13.4 | 7.5 GB |

Three commercial rows are left out: ElevenLabs without streamed text, Amazon Polly and OpenAI.

### Voice cloning: Qwen3-TTS balances accuracy, likeness and speed

**Artificial Analysis, cloned voice, English.** Independent; both systems in each pair clone the same reference voice.

| Rank | Model | Licence class | Elo ±95% CI |
|---|---|---|---|
| 1 | QwenAudio4-TTS-Preview | Commercial | 1265.0 ±17 |
| 2 | MOSS-TTS-2.0-Pro-Preview | Commercial | 1245.2 ±17 |
| 3 | Qwen-Audio-3.1-TTS-Flash | Commercial | 1220.8 ±17 |
| 4 | Seed TTS 3.0 | Commercial | 1214.6 ±17 |
| 5 | Qwen-Audio-3.1-TTS-Plus | Commercial | 1214.3 ±14 |
| 12 | Eleven v4 | Commercial | 1158.7 ±10 |
| 13 | Sonic 3.6 | Commercial | 1158.7 ±10 |
| 22 | Eleven v3 | Commercial | 1074.3 ±10 |
| 24 | Ming-3.0-tts | Open: MIT | 1072.0 ±12 |
| 25 | Fish Audio Drama 3 | Custom: Fish; AA: NC | 1070.7 ±13 |
| 29 | Fish Audio Drama 3 Preview | Custom: Fish; AA: NC | 1059.9 ±11 |
| 37 | Breeze TTS 2 | NC: Breeze | 1016.9 ±11 |
| 39 | Fish Audio S2 Pro | NC: Fish research | 1008.6 ±10 |
| 40 | OpenAudio S1 Mini | NC: Fish research | 1007.4 ±12 |
| 42 | Multilingual v2 | Commercial | 1003.2 ±11 |
| 43 | Voxtral TTS | NC: CC-BY-NC | 1002.6 ±11 |
| 46 | Flash v2.5 | Commercial | 984.8 ±11 |
| 49 | Higgs Audio V3 TTS | NC: Boson | 964.5 ±12 |
| 53 | Magpie TTS Zeroshot | Custom: NVIDIA | 941.9 ±17 |
| 54 | Chatterbox | Open: MIT | 934.0 ±13 |
| 58 | XTTS v2 | NC: Coqui | 834.2 ±15 |
| 59 | OpenVoice v2 | n/r (AA: commercial) | 821.1 ±16 |

The other 37 commercial rows are left out ([board](https://artificialanalysis.ai/text-to-speech/leaderboard/controlled-voice)). On the nine other language boards no strictly open model with a recorded licence appears; Magpie Zeroshot and OpenVoice v2 sit at or near the bottom.

**Hugging Face Open TTS Leaderboard, cloning.** Independent. SIM is on a 0–100 scale. All 29 English rows are shown, plus Chatterbox Multilingual; the nine-language column shows models covering at least six languages.

| Model | Licence class | English, all sets: error % / SIM | Seed-TTS-eval: error % / SIM | Nine languages: error % / SIM (coverage) | RTFx |
|---|---|---|---|---|---|
| Reverb-TTS | NC: CC-BY-NC | 0.70 / 74.17 | 0.78 / 69.70 | 1.57 / 78.91 (6/9) | 107.64 |
| phonon-31m-en | Open: Apache-2.0 | 0.72 / 58.78 | 0.88 / 58.14 | — | 3.11 |
| neutts-mini-1 | Custom: NeuTTS 1.1 | 0.74 / 58.62 | 0.82 / 57.80 | 1.94 / 67.59 (9/9) | 3.25 |
| phonon-13.3m-en | NC: CC-BY-NC | 0.76 / 46.35 | 0.77 / 47.63 | — | 6.90 |
| OmniVoice | NC: CC-BY-NC | 0.77 / 77.76 | 0.98 / 73.92 | 1.99 / 80.09 (9/9) | 22.49 |
| Audio8-TTS-Realistic-0.6b | Open: Apache-2.0 | 0.79 / 69.00 | 0.90 / 66.41 | 2.43 / 74.58 (9/9) | 11.52 |
| phonon-40m-en | NC: CC-BY-NC | 0.82 / 58.80 | 0.82 / 58.29 | — | 4.50 |
| Qwen3-TTS-12Hz-1.7B-Base | Open: Apache-2.0 | 0.82 / 72.91 | 0.77 / 71.70 | 2.20 / 76.71 (9/9) | 9.40 |
| Fun-CosyVoice3-0.5B-2512 (RL) | Open: Apache-2.0 | 0.85 / 73.16 | 1.01 / 67.98 | 8.04 / 76.29 (8/9) | 2.54 |
| phonon-6.8m-en | NC: CC-BY-NC | 0.88 / 44.15 | 0.86 / 45.02 | — | 7.30 |
| pocket-tts | Open: CC-BY-4.0 | 0.88 / 54.08 | 0.92 / 50.68 | 6.20 / 58.00 (6/9) | 9.04 |
| higgs-tts-3-4b | NC: Boson | 0.92 / 69.98 | 0.71 / 67.41 | 3.83 / 74.00 (9/9) | 55.64 |
| MOSS-TTS | Open: Apache-2.0 | 0.95 / 71.69 | 1.32 / 68.21 | 3.04 / 75.98 (9/9) | 15.33 |
| ZONOS3-Mini | Open: Apache-2.0 | 1.00 / 70.48 | 0.94 / 66.12 | 2.41 / 74.10 (9/9) | 69.20 |
| AuK | Open: MIT | 1.02 / 80.77 | 0.90 / 77.15 | — | 4.51 |
| pokka (Mini) | Open: Apache-2.0 | 1.11 / 47.46 | 0.95 / 45.94 | 2.39 / 57.78 (9/9) | 111.26 |
| echo-tts-base | NC: CC-BY-NC-SA | 1.17 / 76.03 | 0.98 / 70.90 | — | 5.04 |
| IndexTTS-2.5 | Custom: not read | 1.17 / 61.48 | 1.18 / 59.24 | — | 2.19 |
| Breeze-TTS-2 | NC: Breeze | 1.24 / 71.61 | 1.36 / 68.73 | — | 3.26 |
| GibbsTTS | Open: MIT | 1.44 / 74.50 | 0.92 / 72.86 | — | 24.12 |
| VoxCPM2 | Open: Apache-2.0 | 1.68 / 75.79 | 0.97 / 72.72 | 2.88 / 79.35 (9/9) | 1.80 |
| maya2-native | Open: Apache-2.0 | 1.70 / 64.49 | 1.83 / 60.49 | — | 57.86 |
| drama-3 | Custom: Fish; AA: NC | 1.89 / 66.81 | 1.73 / 64.21 | 3.63 / 72.89 (9/9) | 20.67 |
| pokka | Open: Apache-2.0 | 1.94 / 50.79 | 0.95 / 50.87 | 4.37 / 61.32 (9/9) | 52.86 |
| VibeVoice-1.5B | Open: MIT; AA: NC | 2.38 / 66.28 | 3.89 / 57.95 | — | 22.98 |
| Ming-3.0-tts-0.5B | Open: MIT | 4.04 / 67.22 | 0.96 / 68.29 | 7.76 / 70.07 (7/9) | 1.11 |
| chatterbox | Open: MIT | — | 1.07 / 59.51 | — | 2.02 |
| higgs-tts-2-3b-base | Custom: not read | — | 1.17 / 68.85 | — | 2.99 |
| Dia-1.6B-0626 | Open: Apache-2.0 | — | 11.95 / — | — | 0.57 |
| chatterbox multilingual | Open: MIT | — | — | 4.59 / 72.09 (7/9) | 1.70 |

Phonon speeds were measured on CPU ([leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard)). AuK gives the closest likeness under a strictly open licence but runs at only 4.5 times real time. Ming-3.0-tts, the best open model with listeners, has the highest error rate across the English sets.

**VoiceHub, cloning mode.** A second independent harness on Seed-TTS-eval ([file](https://huggingface.co/spaces/VoiceHub/voicehub-arena/blob/main/data/native-comparison.csv)):

| Model | Licence class | WER % | SIM |
|---|---|---|---|
| VoxCPM2, "ultimate" clone mode | Open: Apache-2.0 | 1.15 | 0.751 |
| OmniVoice | NC: CC-BY-NC | 1.07 | 0.739 |
| Echo-TTS | NC: CC-BY-NC-SA | 1.18 | 0.716 |
| **Qwen3-TTS 1.7B Base** | **Open: Apache-2.0** | **1.06** | **0.715** |
| VoxCPM2, plain clone mode | Open: Apache-2.0 | 1.15 | 0.681 |
| F5-TTS | NC: CC-BY-NC | 1.26 | 0.669 |
| Zonos v0.1 | n/r (AA: commercial) | 4.61 | 0.644 |
| Chatterbox | Open: MIT | 1.22 | 0.595 |
| Llasa-1B | n/r | 4.41 | 0.575 |
| Dia 1.6B | Open: Apache-2.0 | 9.43 | 0.555 |
| XTTS-v2 | NC: Coqui | 3.42 | 0.480 |
| OuteTTS 1.0 | n/r | 5.47 | 0.456 |
| StyleTTS 2 | n/r (AA: commercial) | 1.11 | 0.356 |

**Vendor-run cloning against commercial systems.** On MiniMax's English test set, the Qwen3-TTS authors report WER and SIM of 0.934% and 0.775 for their model, 2.164% and 0.756 for MiniMax, and 2.339% and 0.613 for ElevenLabs, version not stated ([report](https://arxiv.org/html/2601.15621)). In the VoxCPM2 authors' listening test, naturalness / likeness scores out of 5 are Qwen3-TTS 4.80 / 4.69, VoxCPM2 4.78 / 4.74 and Fish S2 4.77 / 4.69 ([report](https://arxiv.org/html/2606.06928)).

### Where Gepard sits: every figure is the vendor's own

**No row in this subsection has been checked by anyone outside nineninesix.** Its Seed-TTS-eval table used 1,088 prompts. The commercial versions are not named and the scoring scripts were not found. NISQA values above 5 are copied as printed ([card](https://huggingface.co/nineninesix/gepard-1.0), [report](https://arxiv.org/abs/2609.04222)).

| Mode | Model | Licence class | WER | Similarity | UTMOS | NISQA |
|---|---|---|---|---|---|---|
| Cloning | VoxCPM2 | Open: Apache-2.0 | 0.015 | 0.867 | 2.42 | 3.97 |
| Cloning | Fish-S2 | NC: Fish research | 0.016 | 0.789 | 2.80 | 4.18 |
| Cloning | OmniVoice | NC: CC-BY-NC | 0.016 | 0.848 | 2.63 | 4.17 |
| Cloning | Qwen3-TTS | Open: Apache-2.0 | 0.017 | 0.833 | 2.87 | 4.18 |
| Cloning | Echo-TTS | NC: CC-BY-NC-SA | 0.022 | 0.824 | 2.60 | 4.08 |
| **Cloning** | **Gepard 1.0** | **Custom: Apache-2.0 + NVIDIA codec** | **0.036** | **0.585** | **2.64** | **4.25** |
| Cloning | Chatterbox | Open: MIT | 0.063 | 0.796 | 2.70 | 4.19 |
| No cloning | ElevenLabs (version not stated) | Commercial | 0.014 | — | 2.95 | 4.78 |
| No cloning | Grok-TTS | Commercial | 0.015 | — | 3.20 | 5.10 |
| No cloning | Cartesia (version not stated) | Commercial | 0.015 | — | 3.39 | 4.82 |
| No cloning | Kokoro | Open: Apache-2.0 | 0.017 | — | 3.18 | 5.05 |
| **No cloning** | **Gepard** | **Custom: Apache-2.0 + NVIDIA codec** | **0.036** | **—** | **2.64** | **4.25** |
| No cloning | VibeVoice | Open: MIT; AA: NC | 0.109 | — | 2.93 | 4.17 |

In this harness Gepard's word error rate is about twice Kokoro's, and its speaker similarity is the lowest of seven. The report says: "We do not claim parity with these systems."

| Axis | Gepard, **vendor-run** | Independent result for Gepard | Best tested strictly open alternative (a different test, so not a score comparison) |
|---|---|---|---|
| Blind listening | None | **None** | Ming-3.0-tts 1174.8; Phonon 31M 1105.0; Kokoro 1059.5 (Artificial Analysis) |
| Plain-text accuracy | WER 3.6% on Seed-TTS-eval; 6.75% on the vendor's own English set for version 1.1 | **None** | Phonon 0.82%, Kokoro 0.76%, Qwen3-TTS 0.94% (Open TTS Leaderboard) |
| Numbers, dates, URLs | Not tested; its benchmark has "No digits, no abbreviations, no long-form text" | **None** | pokka 4.27%, Phonon 5.27%, Kokoro 6.64% |
| One-word replies | 63.5% clean on the vendor's worst-case test for the released model, up from 26.8% | **None** | Not measured for other models |
| Languages, version 1.1 | WER against human recordings: English 0.87×, Spanish 1.24×, Dutch 1.63×, Portuguese 2.05× | **None** | pokka covers all four at 3.19% average |
| First audio, one stream | 46 ms first chunk, localhost; 49–50 ms first byte, network; 68.7 ms audible, 30 samples | **None** | ZONOS3-Mini 9.8 ms; Qwen3-TTS 15–18 ms, first chunk, H200 |
| First audio under load | 157 ms at 32 streams; 342 at 128; 716 at 256 | **None** | Qwen3-TTS 29.1 ms at 64 |
| Voice cloning | SIM 0.585; "Proof of Concept status" | **None** | Qwen3-TTS: 0.82% error, SIM 72.9 |
| CPU | Not supported | **None** | Phonon 19.5 ms |

The one-word failure matters most for a voice agent, which often says "Yes." or "Sure." Seed-TTS-eval has no one- or two-word prompts, so the table above cannot show it.

**Version 1.1 improves little on 1.0**, on the vendor's own 63,000-utterance test ([benchmark report](https://huggingface.co/nineninesix/gepard-1.1/blob/main/BENCHMARK_REPORT.md)). It has no Seed-TTS-eval, latency or load figure of its own.

| Metric | Gepard 1.0 | Gepard 1.1 |
|---|---|---|
| WER, four languages | 8.01% | 7.72% |
| Clips the recogniser could not score | 88 | 12 |
| Clips with over half the words wrong | 3.13% | 2.97% |
| Runaway / truncated clips | 200 / 595 | 188 / 557 |
| Skipped words | 1.195% | 1.111% |
| Added words | 1.311% | 1.186% |
| UTMOS / NISQA, 420 clips | 2.477 / 4.411 | 2.526 / 4.464 |
| Speaker similarity (fine-tuned WavLM) | 0.3914 | 0.3909 |

### Best open choice for each use, and how it connects to Pipecat

Only strictly open models are recommended. None of these pairings was run in this research.

| Use | Pick | Evidence for it | Main caveats | Connection to Pipecat |
|---|---|---|---|---|
| English, GPU, many calls | **Qwen3-TTS 1.7B** (Apache-2.0) | 29.1 ms first packet at 64 requests; a hosted copy is 7th of 30 on Coval | Provisional listening evidence only; 11.38% error on hard text; needs a tuned engine | **New code.** vLLM-Omni serves it, but `OpenAITTSService` rejects its voice names |
| English, best tested voice at live speed | **Phonon 31M** (Apache-2.0) | 1105.0 on Artificial Analysis; 5.27% on hard sentences; no GPU needed | English only; no load curve; hard-sentence set is its vendor's own; no human pronunciation test | **New code**, see below |
| English, working today | **Kokoro-82M** (Apache-2.0) | The most evidence of any candidate: two large arenas, two accuracy boards, two pronunciation tests | Last of 36 on human-judged pronunciation; no streaming inside a sentence | Kokoro-FastAPI through `CartesiaTTSService`, by its documentation |
| Several languages, real time | **Qwen3-TTS 1.7B Base** in cloning mode, one reference clip per language | 2.20% error over nine languages, third of 11 | Its preset voices reach 6.8–13.1% error in Spanish, French, German and Portuguese; Dutch not tested | New code, as above |
| Several languages including Dutch | **ZONOS3-Mini** (Apache-2.0), cloning mode | 1.68% average over Gepard's four languages; 9.8 ms first chunk | Released November 2026; no listening or load evidence | New code: SGLang-Omni offers an OpenAI-style endpoint |
| CPU, English | **Phonon 31M** | 19.5 ms first chunk, 16 times real time | As above | New code |
| CPU, other languages | **pokka Mini** (Apache-2.0) to test; Pocket TTS as the integrated option | 78 ms and 2.89% over nine languages | pokka's repository was two weeks old, with no recorded downloads. Pocket TTS is weak in Spanish, German and Portuguese (13.7–16.2%) | pokka: nothing recorded. **Pocket TTS has `PocketTTSService`** in this checkout |
| Voice cloning | **Qwen3-TTS 1.7B Base** | 0.82% error, SIM 72.9; a second harness agrees; load curve exists | 220.9 ms first packet at 64 requests when cloning | New code |

Ming-3.0-tts (MIT) has the best listening score of any strictly open model but runs at 1.12 times real time on an H200 and 0.66 on an A100, which rules it out for live calls. Chatterbox (MIT) is retired by its owner ([README](https://github.com/resemble-ai/chatterbox)).

**Should Phonon replace Kokoro as the backup voice?** The stack and Gepard sections of this report are built around Gepard, with Kokoro as the open fallback. For English, the benchmarks favour Phonon 31M:

| Test | Phonon 31M | Kokoro-82M | Ahead |
|---|---|---|---|
| Blind listening, pooled (Artificial Analysis) | 1105.0 ±12 | 1059.5 ±10 | **Phonon**, intervals do not overlap |
| Same board, customer-service text | 1204.8 | 1062.6 | **Phonon** |
| Small listening arena (Banaxi, 92 battles) | 1051.5 | 1123.7 | Kokoro, weak evidence |
| Error, five English sets | 1.66% | 1.84% | Phonon, slightly |
| Hard sentences (set written by Phonon's maker) | 5.27% | 6.64% | Phonon, with that caveat |
| First audio on 8 virtual CPUs | 19.5 ms | 852.2 ms | **Phonon** |
| Human-judged pronunciation | Not tested | 55.5%, last of 36 | Unknown |
| Obeying phoneme instructions | Not tested | 78.3%, joint second of 16 | Unknown |
| Languages | English only | 7 of 9 tested | **Kokoro** |
| Cloning | Yes, SIM 58.8 | No | Phonon |
| Works with Pipecat today | No | Yes, by documentation | **Kokoro** |

*What is known about connecting Phonon.* No Pipecat class loads it. `GradiumTTSService` (`/home/user/pipecat/src/pipecat/services/gradium/tts.py`) is a client for Gradium's hosted service, which is a different product. The leaderboard ran Phonon with Gradium's [xn-ptts](https://github.com/gradium-ai/xn-ptts) runtime in streaming mode on CPU, so an in-process service modelled on `PocketTTSService` is a plausible route.

*What is not known.* The research did not record that runtime's licence, server protocol, output sample rate, available voices, or whether it returns word timestamps. Kokoro-FastAPI documents English word timestamps, which Pipecat uses to record what a caller heard before interrupting.

**Recommendation:** install Kokoro as the backup now, because it is the only one of the two that needs no new code. Put a text normaliser in front of it. Build and test a Phonon adapter next, and make Phonon the English backup if its runtime licence and timestamps check out. Keep Kokoro for its other languages. For the main voice, run Qwen3-TTS as the control that Gepard has to beat on your own scripts.

### Distance to commercial systems, test by test

Each row stays within one board. "Usable" means strictly open and fast enough for live calls, unless noted.

| Test | Commercial reference | Best usable open model | Gap |
|---|---|---|---|
| Blind listening, stock voices | Eleven v4 1342.0; leader 1360.3 | Phonon 31M 1105.0 (Ming 1174.8, too slow) | 237 and 255 Elo (Ming: 167 and 185) |
| Customer-service text | Eleven v4 1398.1 | Phonon 31M 1204.8 | 193 Elo |
| Assistant-style text | Eleven v4 1353.5; leader 1392.1 | Phonon 31M 1086.2 | 267 and 306 Elo |
| Cloned voice, English | Eleven v4 1158.7; leader 1265.0 | Chatterbox 934.0, retired (Ming 1072.0, too slow) | 225 and 331 Elo (Ming: 87 and 193) |
| Conversational crowd votes | Leader 1629; Eleven Turbo v2.5 1544 | Chatterbox 1481, retired; Kokoro 1439 | Kokoro: 190 and 105 Elo |
| Human-judged pronunciation | Leader 95.8%; Eleven v4 91.7%; Sonic 3.6 74.4% | Kokoro 55.5% (Ming 93.2%, too slow) | 36 points behind Eleven v4 |
| Accuracy through hosted services (Coval) | 1.26–2.66% | Qwen3-TTS 1.61–1.65% | None |
| First audible sound (Coval) | Leader 31.8 ms; Eleven v4 Turbo 186.6 ms | Hosted Qwen3-TTS 76.5 ms | 45 ms behind the leader, 110 ms ahead of ElevenLabs |

On the usual 400-point Elo scale, a 237-point gap means listeners would be expected to prefer Eleven v4 over Phonon about 80% of the time, and over Ming about 72%. These percentages are calculated here, not published.

### Where the benchmarks disagree

| Point | Values | How to treat it |
|---|---|---|
| Kokoro or Chatterbox | Artificial Analysis: 1059.5 against 1021.5. TTS Arena V2: 1476 ±21 against 1489 ±20 | The second pair overlaps; call them level |
| Kokoro or Phonon | Artificial Analysis favours Phonon; Banaxi favours Kokoro | Weight the larger board |
| Eleven v3 | First model on Vapi (98 humanness); 25th of 113 on Artificial Analysis | Vapi uses one cloned voice and one support script |
| Cartesia's "Ranked #1 in Speech Arena" ([page](https://cartesia.ai/sonic)) | Sonic 3.6 is 10th of 113 and, with cloned voices, 13th of 59 | The claim does not match today's board |
| Chatterbox WER on Seed-TTS-eval | 1.00–1.07% (Hugging Face); 1.23% (VoiceHub); 6.3% (Gepard's vendor) | Gepard's vendor harness scores more harshly, so its 3.6% cannot be placed on another board |
| VoxCPM2 WER, same test | 2.95% fixed voice, 0.97% cloning (Hugging Face); 3.35% (VoiceHub); 1.5% (Gepard's vendor); 1.84% (own paper) | Voice mode and scorer move the result |
| Qwen3-TTS WER | 0.77–1.38% on two boards; 8.59% on YodaLingua | Treat YodaLingua's run as faulty |
| Speaker similarity | Chatterbox 0.595 on both independent boards, 0.796 in Gepard's vendor table | The vendor's scale runs 0.11–0.20 higher |
| Ming-3.0-tts on hard text | 93.2% correct by human judges; 12.72% error on the Gradium set | Part of the automatic error may be number formatting by the recogniser |
| Ming-3.0-tts cloning | Best open model with listeners; worst error of 26 across English sets | Convincing on easy text, unstable on harder text |
| Kokoro first audio | 88.5 ms on an H200 in-process; 853–1,637 ms through hosted APIs; 852 ms on CPU | Different clocks and hosts, not a contradiction |
| Gepard first audio at 64–128 streams | Vendor blog: "keep time to first audio at 50 ms". Vendor report: 157 ms at 32, 342 ms at 128 | Use the report |
| Gepard at 128 streams | Report: p90 607 ms, p99 697 ms, RTF 0.710, 168.3×. BENCHMARKING.md: 434 ms, 611 ms, 0.623, 187.0× | Two vendor runs with the same median; show both |
| Gepard speed for one stream | Card: "~25× real time" on an RTX 5090. Report: about 15× on the RTX PRO 6000 | The report calls the first "not a controlled benchmark"; plan on 15× |
| Points between 1 and 128 streams | The Gepard and deployment sections say none is published | The technical report does publish one, at 32 streams |
| Ming-3.0-tts latency | The stack section says none is published | Its card gives none, but the leaderboard now measures 148.7 ms on an H200 |

### Figures quoted in the earlier report, checked

| Earlier figure | Source on 25 December 2026 | Verdict |
|---|---|---|
| Ming-3.0-tts Elo about 1187 | [1174.8 ±11](https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice), 31st of 113 | Update; down 12 |
| Eleven v4 Elo 1339 | 1342.0 ±13, 5th | Update; within the margin |
| Fish Audio Drama 3 Elo 1275 | 1281.2 ±14, 12th | Update, and state that it is not usable here |
| Kokoro Elo about 1064 | 1059.5 ±10, 75th | Update; down about 4.5 |
| Magpie Elo about 1064 | 1060.4 ±11, 74th | Update; down about 3.6 |
| Gepard WER 0.036 | [Exact](https://huggingface.co/nineninesix/gepard-1.0); sixth of seven cloning models, fifth of six without cloning | Confirmed, vendor-run |
| Gepard similarity 0.585 | Exact; lowest of seven | Confirmed, vendor-run; the vendor calls it "the most critical limitation" |
| Gepard NISQA 4.25 | [Exact](https://arxiv.org/abs/2609.04222); highest of the seven cloning models, below Kokoro (5.05) and three commercial systems without cloning | Confirmed, vendor-run; not a general lead |
| The same three figures for Gepard 1.1 | The [1.1 card](https://huggingface.co/nineninesix/gepard-1.1) says it "was not re-run on Seed-TTS-eval" | Attribute to 1.0 only |
| Gepard first audio 46–50 ms | 46 ms first chunk on localhost; 49.4–50.1 ms [first byte](https://www.nineninesix.ai/blog/tts-latency-benchmark-websocket-2026) over the network; "~50 ms" on the card | Confirmed as vendor-run, one stream, first byte or chunk. Not audible sound and not under load |
| Gepard 68.7 ms "on Coval's harness" | [Vendor's own run](https://www.nineninesix.ai/blog/gepard-coval-tts-leaderboard), 25 August 2026: 30 samples, p90 85.8 ms, WER 5.23% | Confirmed as vendor-run; not a Coval result |
| Gepard "lower than everything published" on Coval | Not on the board. Five listed services are now faster than 68.7 ms: Palabra, Deepdub, Gradium, Inworld TTS-2 Flash and Rime Coda | Expired |
| "~25× real time" on an RTX 5090 | Uncontrolled run; the controlled test gives about 15× on a different card | Use 15× |
| 256 streams at 204× real time | [203.9×](https://arxiv.org/abs/2609.04222), with each stream at RTF 1.214 | Confirmed, vendor-run; 256 is not a real-time load |

The Elo changes are ordinary re-fitting: Artificial Analysis recomputes its ratings several times a day.

### Open questions

- **How does Gepard score on an independent harness?** The Open TTS Leaderboard harness is public and accepts new models by pull request. Run its English and hard-sentence sets, then Spanish, Portuguese and Dutch.
- **What does a caller hear from a self-hosted Gepard under load?** Measure first audible sound and playback gaps at 8, 16, 32 and 64 streams on your GPU, with Qwen3-TTS as the control.
- **How often does Gepard fail on "Yes." and "Sure."?** Test several hundred short replies for each production voice.
- **Do your listeners prefer Gepard, Phonon, Kokoro or Qwen3-TTS?** No blind test compares all four. The TTS Arena V2 code is Apache-2.0 and can be self-hosted for this.
- **Can Phonon be shipped in Pipecat?** Its runtime licence, sample rate, timestamps and behaviour under several simultaneous calls are all unrecorded.
- **How well do Phonon and Qwen3-TTS read numbers and codes to human judges?** Neither was in the Artificial Analysis pronunciation test.
- **Do Alibaba's low-ranked hosted "Qwen3 TTS" services use the open weights?** If so, Qwen3-TTS's voice quality is a real concern.
- **Will the December newcomers hold up?** pokka and neutts-mini-1 lead the automatic boards, but nobody has rated them blind. The NeuTTS licence also needs a legal reading.
