## Front-end and speech-to-speech benchmarks: open parts are good enough to deploy, and turn-taking is where an open cascade loses

**Deploy a cascade, not an open speech-to-speech model, and spend the engineering effort on turn-taking.** Native full-duplex models speak and listen at the same time. The four open native full-duplex models with a published score, leaving out one non-commercial model, reach only 4.4 to 27.0% on spoken reasoning. Only one of them has a published tool-calling result. Open cascades score at the level of hosted leaders on reasoning. They lose on when to speak: default-configured cascades score 0.28 to 0.58 for turn-taking in EVA-Bench, against 0.82 to 0.83 for hosted speech-to-speech ([EVA-Bench](https://arxiv.org/abs/2605.13841)).

**The recommended open front end is Silero VAD v6 and Smart Turn v3.2, with a tuned silence fallback and no noise suppressor before the recogniser.** Smart Turn is the default because it is permissively licensed, runs on a CPU and ships in Pipecat. It is not the best scorer. On the one real-call test that covers Hindi, the permissively licensed ISSEN-EOT beats it in both English and Hindi, but needs a GPU and new Pipecat code.

**Nearly every front-end benchmark is run by a company whose own product is on the board, and that product usually wins.** Treat the rankings as a shortlist for a test on your own calls.

### How to read the tables

All sources were read on 25 December 2026 unless a row gives another date. Scores are comparable only inside one table column. The research notes with every row are in `/home/user/pipecat/research_notes/Voice agent stack extended review/benchmarks_frontend_s2s.md`, called "the notes" below.

| Label | Meaning |
|---|---|
| **Open** | MIT, BSD or Apache-2.0 weights; commercial use allowed (tier A in the open-source stack section) |
| **Open, attribution** | CC BY 4.0; commercial use allowed with credit (tier A·by) |
| **Custom** | Downloadable, with vendor conditions such as a framework lock, a non-compete clause or a revenue cap (tier B, or C where the condition rules out Pipecat) |
| **Non-commercial** | Research or non-commercial use only (tier C) |
| **Unclear** | Weights are public but no licence was found or recorded; do not deploy until resolved |
| **Proprietary** | Hosted API or closed SDK; baseline only |
| Vendor-run | The organisation running the test ships a system on the board, or sells a related product where stated |
| False cut-off | The agent would have started talking during a mid-turn pause |
| VAD | Voice activity detection: is anyone speaking |
| AUC | Area under the ROC curve: 0.5 (or 50) is chance, 1.0 (or 100) is perfect |
| WER | Word error rate; lower is better |

### What to deploy

| Layer | English | Hindi | Other Indian languages | Avoid |
|---|---|---|---|---|
| VAD | Silero VAD v6.x (Open), `stop_secs=0.2` | Same | Same; no VAD benchmark reports any Indian language separately | WebRTC VAD (far behind everywhere); TEN VAD (non-compete licence) |
| End of turn, day one | Smart Turn v3.2 (Open), silence fallback 1.0 s | Smart Turn v3.2, using the GPU build if it loads. The CPU build wrongly ends 8.57% of Hindi test clips, the GPU build 3.66% | Marathi, Bengali: GPU build, then verify. Tamil: fine-tune. Languages with no test: silence timeout of 0.4 to 0.5 s | LiveKit turn detectors (licensed for LiveKit Agents only); TEN Turn Detection and Vogent-Turn (non-compete terms); text-only detectors |
| End of turn, upgrade to test | ISSEN-EOT (Open, GPU); p99lab turn-1 (Open, 20 GB GPU) | ISSEN-EOT first, then SAVA (Open, CPU) | Fine-tuned Smart Turn, following the TamilEOT recipe | Choosing from any vendor's own board |
| Barge-in | Three-word minimum while the bot is speaking. Trial Pipecat's backchannel detector (Open) if 1.5 s is too slow | Three-word minimum, checked against your recogniser's partial transcripts | Same | Interrupting on VAD alone |
| Noise suppression | None before the recogniser. If background voices cause false barge-ins, trial FastEnhancer-L (Open) on the VAD and turn branch only | Same, with more caution | Same | Denoising the recogniser's input by default |
| Echo cancellation | In the browser or transport (WebRTC) | Same | Same | Assuming a phone line has removed echo; no public test shows the effect on barge-in |

Four of these settings come from sources rather than from defaults:

- **The 0.2 s VAD stop and 1.0 s fallback** are the configuration of NVIDIA's Pipecat blueprint ([tuning guide](https://github.com/NVIDIA-AI-Blueprints/nemotron-voice-agent/blob/main/docs/how-to/tune-pipeline-performance.md)). The local Pipecat 1.11.0 default fallback is 3 s (`/home/user/pipecat/src/pipecat/audio/turn/smart_turn/base_smart_turn.py`), which leaves long gaps whenever the model wrongly says "not finished".
- **The three-word rule** is the setting Krisp tested ([Krisp](https://krisp.ai/blog/voice-ai-turn-taking-interruption-prediction/)). It is not the default in the local checkout, which starts a user turn on VAD or any transcript (`/home/user/pipecat/src/pipecat/turns/user_turn_strategies.py`).
- **The 0.4 to 0.5 s silence timeout** is vendor guidance for callers who pause mid-sentence ([Bolna](https://www.bolna.ai/docs/concepts/latency)); Pipecat's own default is 0.6 s.
- **A stricter Smart Turn threshold.** At a 5% false cut-off budget on English calls, LiveKit's sweep chose threshold 0.91, a 0.9 s delay and a 2.0 s timeout ([eot-bench](https://github.com/livekit/eot-bench/blob/main/output/livekit__eot-bench-data__validation__min_silence_100ms/en/comparison/report.md)). The local class fixes the threshold at 0.5 (`local_smart_turn_v3.py`, line 174), so changing it needs a small subclass.

The English and Hindi starting point in the local checkout is below. It was constructed against 1.11.0 but not run on a call.

```python
from pipecat.audio.turn.smart_turn.base_smart_turn import SmartTurnParams
from pipecat.audio.turn.smart_turn.local_smart_turn_v3 import LocalSmartTurnAnalyzerV3
from pipecat.audio.vad.silero import SileroVADAnalyzer
from pipecat.audio.vad.vad_analyzer import VADParams
from pipecat.processors.aggregators.llm_response_universal import LLMUserAggregatorParams
from pipecat.turns.user_start import MinWordsUserTurnStartStrategy
from pipecat.turns.user_stop import TurnAnalyzerUserTurnStopStrategy
from pipecat.turns.user_turn_strategies import UserTurnStrategies

# For the GPU build, also pass smart_turn_model_path="..." (loading not tested).
turn_analyzer = LocalSmartTurnAnalyzerV3(params=SmartTurnParams(stop_secs=1.0))

user_params = LLMUserAggregatorParams(
    vad_analyzer=SileroVADAnalyzer(params=VADParams(stop_secs=0.2)),
    user_turn_strategies=UserTurnStrategies(
        start=[MinWordsUserTurnStartStrategy(min_words=3)],
        stop=[TurnAnalyzerUserTurnStopStrategy(turn_analyzer=turn_analyzer)],
    ),
)
```

For a language with no turn-model test, replace the stop strategy with `SpeechTimeoutUserTurnStopStrategy(user_speech_timeout=0.5)`. Before launch, label about 500 turn-final and mid-turn pauses from real calls per language and compute both error rates, as the Indian-language engineering section recommends.

### Who runs each front-end benchmark

| Benchmark | Run by (stake) | Measures | Snapshot | Data and code |
|---|---|---|---|---|
| **Voice activity** | | | | |
| [Silero quality wiki](https://github.com/snakers4/silero-vad/wiki/Quality-Metrics) | Silero (vendor-run) | Speech detection on eight speech sets and two noise sets | v6 is the newest row | Public sets named; private sets and harness not available |
| [FLEURS-VAD-102](https://huggingface.co/FireRedTeam/FireRedVAD) | FireRedTeam (vendor-run) | 9,443 read-speech files, 102 languages, aggregate only | Card, 25 Dec 2026 | Not released ("coming soon") |
| [SAVA bench](https://github.com/inworld-ai/sava/blob/main/bench/README.md) | Inworld (vendor-run) | SAVA against Silero 6.2.1 on nine sets; also turn detection | README, 25 Dec 2026 | Scripts open |
| [Picovoice benchmark](https://github.com/Picovoice/voice-activity-benchmark) | Picovoice (vendor-run) | English speech mixed with noise at 0 dB | Post of 12 Nov 2025 | Apache-2.0 harness; Cobra needs a key |
| [TEN VAD test set](https://github.com/TEN-framework/ten-vad) | TEN / Agora (vendor-run) | Precision and recall, as plots only | README, 25 Dec 2026 | Test set and script open |
| [vadonnx](https://github.com/TigreGotico/vadonnx/blob/dev/benchmark/results/REPORT.md) | TigreGotico (independent) | Eight detectors, clean to 0 dB, plus real conversations | Undated report | Open |
| [speech-swift](https://github.com/soniqo/speech-swift/blob/main/docs/benchmarks/vad-detection.md) | soniqo (independent) | VoxConverse on Apple hardware | Read as a search excerpt | Repository docs |
| [DISPLACE 2024 paper](https://www.isca-archive.org/interspeech_2024/pirlogeanu24_interspeech.pdf) | Challenge participants (independent) | Off-the-shelf detectors on 19.75 h of conversation | Interspeech 2024 | Paper |
| **End of turn** | | | | |
| [Smart Turn v3.2 test](https://huggingface.co/pipecat-ai/smart-turn-v3/blob/main/benchmarks/smart-turn-v3.2-cpu.md) | Pipecat / Daily (vendor-run) | 31,527 clips, 23 languages; about 79% from sets named after a TTS engine | 7 Jan 2026 | Weights, code and data open |
| [eot-bench v1.1](https://github.com/livekit/eot-bench) | LiveKit (vendor-run) | 7,342 real caller-to-agent turns, 14 languages, 400 in Hindi | Report 15 Dec 2026 | Open and re-runnable; dataset licence stated two ways |
| [Krisp turn-taking test](https://krisp.ai/blog/voice-ai-turn-taking-interruption-prediction/) | Krisp (vendor-run) | 2,730 English shift-or-hold points; clean, noisy, competing voice | 6 May 2026 | Dataset gated; no harness |
| [ISSEN bench](https://multilingualsttbench.com/turn-taking) | ISSEN (vendor-run) | 500 real language-learner pauses, five languages, no Hindi | 23 Dec 2026 | Audio private; aggregates only |
| [Sesame TurnBench v1, v2](https://turnbench.sesame.com) | Sesame AI Labs (no model on the board) | 154 studio two-channel English conversations; end of turn and interruption | Board, 25 Dec 2026 | Code MIT; data gated, non-commercial |
| [MultiPartyTurnBench](https://arxiv.org/html/2610.20172v1) | Research preprint (affiliation not recorded) | Synthetic conversations with 2 to 5 speakers | Oct 2026 | Open |
| [Speko board](https://benchmarks.speko.ai/blog/voice-agent-turn-taking-benchmark) | Speko (platform that uses Smart Turn) | 200 real clips from Smart Turn's own test set, plus synthetic clips | 7 and 14 Aug 2026 | Results CC BY 4.0 |
| [Easy-Turn test](https://github.com/ASLP-lab/Easy-Turn) | ASLP-lab (its own model is on it) | Complete, incomplete, backchannel, wait; English and Chinese | arXiv 2509.23938 | Test set Apache-2.0 |
| [Uniphore comparison](https://www.uniphore.com/blog/part-2-knowing-when-to-speak) | Uniphore (vendor-run) | About 19,500 turns; correct and premature ends | 16 Aug 2026 | Closed |
| [TamilEOT](https://arxiv.org/abs/2609.05631) | Independent researcher | 4,168 test clips from real Tamil phone calls | Dec 2026 | Public; licence not recorded |
| [BanglaTurn](https://arxiv.org/html/2609.29371v1) | Independent researcher | Bangla podcast pauses | Sep 2026 | Release not verified |
| **Interruption** | | | | |
| [Backchannel detector card](https://huggingface.co/pipecat-ai/backchannel-detector) | Pipecat / Daily (vendor-run) | Interruptions caught, backchannels ignored; English | 28 Oct 2026 | Weights open; training data not included |
| [Krisp interruption test](https://krisp.ai/blog/voice-ai-turn-taking-interruption-prediction/) | Krisp (vendor-run) | 1,721 overlaps and 400 coughs, laughs and sneezes | 6 May 2026 | Closed |
| [LiveKit adaptive interruption](https://livekit.io/blog/adaptive-interruption-handling) | LiveKit (vendor-run) | Precision and recall at 500 ms of overlap | 19 Mar 2026 | Closed |
| [Talking Turns](https://arxiv.org/html/2503.01174) | Academic | Turn events in human calls with Moshi and a cascade | ICLR 2025 | Paper |
| [Codebridge](https://www.codebridge.tech/articles/voice-ai-phone-agents-latency-benchmark) | Consultancy | Four scripted synthetic utterances on about 20 hosted configurations | 10 Aug 2026 | Logs to clients only |
| **Noise and echo** | | | | |
| [Anecho Null Test](https://anecho.ai/benchmark/methodology) | Anecho (vendor-run; its engine does not win) | 13 front ends, 19 conditions, Whisper `base.en` | 14 Aug 2026 | Results and harness open |
| [Creative AI News](https://www.creativeainews.com/articles/deepfilternet-vs-rnnoise-vs-ffmpeg-noise-removal-2026) | Trade publication (independent) | 824 clips, quality and Whisper `small.en` WER | 30 Sep 2026 | Article only |
| [Krisp Voice Isolation](https://krisp.ai/blog/introducing-voice-isolation-api) | Krisp (vendor-run) | 265 real recordings and two meeting sets | 15 Dec 2026 | Krisp's recordings public |
| [Aivar](https://www.aivar.tech/blog-posts/krisp-viva-vs-ai-coustics-vs-koala-vs-dtln-live-voice-agent-noise-cancellation) | Services firm (sells no denoiser) | 493 clips from 14 English and 15 Hindi sentences, through a live Pipecat pipeline | 1 Dec 2026 | Not published; one run |
| [SLNG](https://slng.ai/slng-noise-cancellation-stt-benchmark) | SLNG (chose ai-coustics) | Four commercial suppressors, English and Hindi, before Deepgram Nova-3 | 20 Aug 2026; company since closed | PDF only |
| VoiceBank+DEMAND, DNS Challenge | Academic sets; scores are self-reported by model authors | Perceived audio quality (PESQ, DNSMOS) | 2022 to 2025 | Open |
| [ICASSP AEC Challenge](https://github.com/microsoft/AEC-Challenge) | Microsoft (publishes its own models) | Echo cancellation | Repo, 25 Dec 2026 | Open |

### Voice activity detection: Silero v6 is the safe default, and no board tests Indian languages

| Detector | Licence class | Size | Published compute cost |
|---|---|---|---|
| **Silero VAD v6.x** (latest 6.3, 23 Nov 2026) | Open (MIT) | About 260K parameters | v5 ONNX: 189 µs per 31.25 ms chunk, one CPU thread ([wiki](https://github.com/snakers4/silero-vad/wiki/Performance-Metrics)); no v6 figure |
| [FireRedVAD](https://huggingface.co/FireRedTeam/FireRedVAD) | Open (Apache-2.0) | 588K parameters | Real-time factor 0.007 in a third-party Apple port |
| [Inworld SAVA](https://huggingface.co/inworld/sava), VAD plus end of turn | Open (Apache-2.0) | 25.5M parameters | 3.8 ms per 40 ms frame, Apple M3 Max CPU |
| WebRTC VAD | Open ([MIT wrapper](https://raw.githubusercontent.com/wiseman/py-webrtcvad/master/LICENSE); underlying licence not read) | – | Real-time factor 0.0009 (vadonnx) |
| [pyannote segmentation-3.0](https://huggingface.co/pyannote/segmentation-3.0) | Unclear (licence not verified) | 1.5M parameters | 0.0077 (vadonnx, version not stated) |
| FunASR FSMN-VAD; SpeechBrain | Unclear (not recorded) | – | 0.0077; 0.0140 (vadonnx) |
| [NVIDIA MarbleNet v2.0](https://huggingface.co/nvidia/Frame_VAD_Multilingual_MarbleNet_v2.0) | Custom (NVIDIA Open Model License) | 91.5K parameters | 0.0032 (vadonnx, version not stated) |
| [TEN VAD](https://github.com/TEN-framework/ten-vad) | Custom (non-compete with Agora) | 306 KB library | 0.0086 to 0.0150 (vendor); 0.0364 (vadonnx) |
| [Picovoice Cobra](https://picovoice.ai/products/voice/voice-activity-detection) | Proprietary | About 450 KB library | 0.037 on a Raspberry Pi Zero (vendor) |

**Silero's own board (vendor-run).** Cells show AUC, then accuracy where published. Noise columns show the share of clips that triggered nothing.

| Model | AliMeeting | Earnings21 | MSDWild | AISHELL-4 | VoxConverse | LibriParty | Private speech | Multi-domain | ESC-50 noise clips passed | Private noise clips passed |
|---|---|---|---|---|---|---|---|---|---|---|
| WebRTC VAD | 0.82 / 0.82 | 0.86 / 0.89 | 0.62 / 0.83 | 0.74 / 0.57 | 0.65 / 0.84 | 0.79 / 0.80 | 0.86 / 0.86 | 0.73 / 0.74 | 0 | 0.15 |
| Silero v3 | 0.85 | 0.95 | 0.78 | 0.89 | 0.93 | 0.93 | 0.98 | 0.92 | – | – |
| Silero v4 | 0.89 | 0.95 | 0.77 | 0.83 | 0.91 | 0.99 | 0.97 | 0.91 | 0.51 | 0.24 |
| Unnamed commercial VAD | 0.91 | 0.87 | 0.76 | 0.87 | 0.92 | 0.96 | 0.95 | 0.93 | – | – |
| Silero v5 | 0.96 / 0.91 | 0.95 / 0.92 | 0.79 / 0.86 | 0.94 / 0.85 | 0.94 / 0.93 | 0.97 / 0.92 | 0.98 / 0.95 | 0.96 / 0.91 | 0.61 | 0.44 |
| TEN VAD | 0.91 / 0.83 | 0.95 / 0.90 | 0.77 / 0.85 | 0.92 / 0.75 | 0.92 / 0.90 | 0.92 / 0.83 | 0.98 / 0.94 | 0.93 / 0.87 | 0.42 | 0.47 |
| FireRedVAD (streaming) | 0.93 / 0.89 | 0.95 / 0.90 | 0.77 / 0.86 | 0.93 / 0.76 | 0.91 / 0.89 | 0.95 / 0.86 | 0.97 / 0.92 | 0.93 / 0.87 | 0.39 | 0.49 |
| FireRedVAD (offline) | 0.93 / 0.87 | 0.97 / 0.91 | 0.78 / 0.86 | 0.96 / 0.75 | 0.91 / 0.91 | 0.96 / 0.86 | 0.98 / 0.93 | 0.94 / 0.88 | 0.60 | 0.67 |
| **Silero v6** | 0.96 / 0.91 | 0.95 / 0.92 | 0.79 / 0.86 | 0.94 / 0.85 | 0.94 / 0.93 | 0.97 / 0.92 | 0.98 / 0.95 | 0.97 / 0.92 | 0.87 | 0.71 |

Source: [Silero wiki](https://github.com/snakers4/silero-vad/wiki/Quality-Metrics). Version 6 improves mainly on noise: ESC-50 clips passed rise from 0.61 to 0.87. That matters because a false trigger can stop the bot mid-sentence.

**Independent board (vadonnx).** This is the only multi-detector table here whose author has no detector on it.

| Model | AUC, clean | AUC, 0 dB | AUC, mean | AUC, VoxConverse | Detection error, VoxConverse | False-alarm rate, VoxConverse | Miss rate, VoxConverse | Real-time factor, 1 CPU thread |
|---|---|---|---|---|---|---|---|---|
| pyannote | 0.9865 | 0.9694 | 0.9790 | 0.9703 | 0.148 | 0.424 | 0.013 | 0.0077 |
| NVIDIA MarbleNet | 0.9837 | 0.9385 | 0.9660 | 0.9584 | 0.053 | 0.315 | 0.027 | 0.0032 |
| Silero | 0.9861 | 0.9317 | 0.9579 | 0.9513 | 0.076 | 0.248 | 0.043 | 0.0072 |
| TEN VAD | 0.9874 | 0.9086 | 0.9494 | 0.9363 | 0.077 | 0.440 | 0.031 | 0.0364 |
| FunASR FSMN | 0.9727 | 0.9179 | 0.9470 | 0.9420 | 0.081 | 0.456 | 0.017 | 0.0077 |
| Energy threshold | 0.9953 | 0.6956 | 0.8349 | – | – | – | – | 0.0002 |
| SpeechBrain | 0.8770 | 0.6652 | 0.7215 | – | – | – | – | 0.0140 |
| WebRTC VAD | 0.8954 | 0.6585 | 0.7200 | 0.7233 | 0.175 | 0.543 | 0.029 | 0.0009 |

Source: [vadonnx report](https://github.com/TigreGotico/vadonnx/blob/dev/benchmark/results/REPORT.md). Pyannote and MarbleNet beat Silero on AUC, but **Silero has the lowest false-alarm rate on real conversation (0.248)**, which is the property an agent needs.

**Other boards**

| FLEURS-VAD-102 (FireRedTeam, vendor-run; 102 languages pooled) | AUC | F1 | False alarms % | Misses % |
|---|---|---|---|---|
| FireRedVAD (Apache-2.0) | 99.60 | 97.57 | 2.69 | 3.62 |
| Silero VAD | 97.99 | 95.95 | 9.41 | 3.95 |
| TEN VAD | 97.81 | 95.19 | 15.47 | 2.95 |
| FunASR FSMN-VAD | – | 90.91 | 44.03 | 0.42 |
| WebRTC VAD | – | 52.30 | 2.83 | 64.15 |

Source: [FireRedVAD card](https://huggingface.co/FireRedTeam/FireRedVAD). FLEURS includes Indian languages, but no per-language figure is published.

| SAVA bench (Inworld, vendor-run) | AUC, SAVA | AUC, Silero 6.2.1 | F1, SAVA | F1, Silero 6.2.1 |
|---|---|---|---|---|
| TEN-VAD test set | 0.9769 | 0.9541 | 0.956 | 0.938 |
| VoxConverse test | 0.9555 | 0.9520 | 0.939 | 0.952 |
| VoxConverse curated | 0.9807 | 0.9311 | 0.964 | 0.929 |
| AISHELL-4 | 0.9327 | 0.9350 | 0.883 | 0.830 |
| AliMeeting | 0.9376 | 0.9635 | 0.848 | 0.892 |
| AVA-Speech | 0.9188 | 0.9041 | 0.820 | 0.808 |
| Earnings-21 | 0.9722 | 0.9656 | 0.936 | 0.957 |
| LibriParty | 0.9670 | 0.9572 | 0.904 | 0.846 |
| MSDWild | 0.9329 | 0.9148 | 0.942 | 0.946 |

Source: [SAVA bench](https://github.com/inworld-ai/sava/blob/main/bench/README.md). SAVA wins seven of nine sets on AUC and five of nine on F1. On ESC-50, 97.3% of clips passed for SAVA and 93.2% for Silero.

| Other result | Figures | Run by |
|---|---|---|
| Detection at 5% false alarms, 0 dB noise | Cobra 98.9%, Silero 87.7%, WebRTC 50% | [Picovoice](https://picovoice.ai/blog/best-voice-activity-detection-vad) (vendor-run) |
| VoxConverse on Apple M2 Max: F1 / false-alarm rate | pyannote 98.22% / 50.09%; Silero v5 CoreML 97.52% / 33.29%; Silero v5 MLX 95.98% / 21.02%; FireRedVAD 94.21% / 40.12% | [speech-swift](https://github.com/soniqo/speech-swift/blob/main/docs/benchmarks/vad-detection.md) (independent) |
| DISPLACE 2024, detection error untuned | pyannote segmentation-3.0 8.26%; pyannote segmentation 8.91%; Silero v4 10.55%; MarbleNet 10.66% | [Challenge paper](https://www.isca-archive.org/interspeech_2024/pirlogeanu24_interspeech.pdf) (independent) |
| DIHARD, F1 at each system's best setting | pyannoteAI Precision (proprietary) 95.8%; pyannote community-1 95.0%; Silero 91.9% at threshold 0.3 | [pyannoteAI](https://www.pyannote.ai/blog/tune-vad-crosstalk-speaker-diarization) (vendor-run) |

**A VAD cannot decide when a turn is over.** Used alone on synthetic multi-party talk, Silero catches 97.2% of turn ends but also fires on 93.5% of non-ends ([MultiPartyTurnBench](https://arxiv.org/html/2610.20172v1)).

### End-of-turn detection: Smart Turn is the practical default, but better-scoring open models exist

#### Every model found

| Model | Licence class | Input, size and hardware | Languages | Use in Pipecat |
|---|---|---|---|---|
| **[Smart Turn v3.2](https://huggingface.co/pipecat-ai/smart-turn-v3)** | Open (BSD-2); training data CC BY 4.0 | Audio; about 8M parameters; 8 MB CPU or 32 MB GPU file | 23, including Hindi, Marathi, Bengali | Bundled default |
| **[ISSEN-EOT v1.2](https://huggingface.co/isseninc/issen-eot)** | Open (Apache-2.0) | Audio plus optional text; 9.38 GB GPU memory; 73 to 86 ms per decision | 15, including Hindi | Needs a new analyzer |
| **[Inworld SAVA](https://huggingface.co/inworld/sava)** | Open (Apache-2.0) | Audio; 25.5M parameters; CPU | Tested on 14, including Hindi | Needs a new analyzer |
| [p99lab turn-1](https://huggingface.co/p99lab/turn-1) | Open (Apache-2.0) | Audio plus agent text; 2.8B parameters; 20 GB GPU | English | Needs a new analyzer |
| [p99lab turn-1-mini v2](https://huggingface.co/p99lab/turn-1-mini) | Open (Apache-2.0) | Audio; 5.37M parameters; CPU; also VAD and interruption outputs | English | Needs a new analyzer |
| Srota-Turn v0.2.0 | Open (Apache-2.0, per the [ISSEN board](https://multilingualsttbench.com/turn-taking)) | Two-channel audio; 200M parameters | Not recorded | Needs new code |
| VAP-2 | Open code (MIT, same board); weights not recorded | Two-channel audio | Not recorded | Needs new code |
| [Kyutai semantic VAD](https://kyutai.org/stt) | Open, attribution ([CC BY 4.0](https://huggingface.co/kyutai/stt-1b-en_fr)) | Part of Kyutai's speech-to-text model; Rust server only | English, French | Needs a new service |
| [VideoSDK NAMO v1](https://github.com/videosdk-live/NAMO-Turn-Detector-v1) | Open (Apache-2.0) | Text only; about 295 MB | 23, including Hindi, Marathi, Bengali | Not advised: at chance on real pauses |
| [Turnsense](https://huggingface.co/latishab/turnsense) | Open (Apache-2.0) | Text only; 135M parameters | English | Not advised |
| [TamilEOT-tiny, -base](https://github.com/santhosh-005/tamil-eot) | Unclear (public, licence not recorded) | Smart Turn architecture; 8.7 and 21 MB; CPU | Tamil | Best recipe to copy |
| [ultraVAD](https://huggingface.co/fixie-ai/ultraVAD) | Unclear (no licence on the card; ISSEN lists MIT) | Audio plus context; Llama-8B; GPU | 26, including Hindi, Tamil | Resolve licence first |
| [Easy Turn](https://github.com/ASLP-lab/Easy-Turn) | Unclear (model licence not recorded) | 850 MB; tested on an RTX 4090 | English, Chinese | Research |
| VAP, DualTurn, MaAI, Chord-2B, Nunchi v3, Kuroko-2, TurnVAP, VesperASR, ESPnet, MuVAP | Unclear (not recorded) | Research systems, mostly two-channel | Mostly English | Research |
| [LiveKit v1.1-mini and text model](https://github.com/livekit/agents/blob/main/MODEL_LICENSE) | Custom (LiveKit Agents only) | Audio, or text on a 0.5B model; CPU | 14 | **Barred** |
| [TEN Turn Detection](https://raw.githubusercontent.com/TEN-framework/ten-turn-detection/main/LICENSE) | Custom (non-compete; no end-user devices) | Text; 7B parameters | English, Chinese | Avoid |
| [Vogent-Turn-80M](https://huggingface.co/vogent/Vogent-Turn-80M) | Custom (voice platforms may not make it the default) | Audio plus text; 80M parameters | English | Avoid |
| [Fish Realtime1-Mini-ATD](https://huggingface.co/fishaudio/realtime1-mini-atd) | Custom (free below USD 500,000 revenue) | Audio; 4.86B parameters; about 9.3 GiB GPU | 10, no Hindi | Avoid for a platform |
| [NVIDIA parakeet_realtime_eou](https://huggingface.co/nvidia/parakeet_realtime_eou_120m-v1) | Custom (NVIDIA Open Model License) | Speech-to-text that emits an end token; 120M | English | Usable with conditions; no false-end rate published |
| LiveKit v1.1, Krisp v3, Deepgram Flux, AssemblyAI, Soniox, Cartesia Ink 2, Gradium, Speechmatics, Uniphore | Proprietary | Hosted or closed SDK | Varies | Baselines |
| JoinIn AI Baton | Unclear (not recorded) | – | English | Baseline |

#### LiveKit's eot-bench: real caller-to-agent turns, including 400 in Hindi

This is the most useful board because its audio is real, its harness is public and it covers Hindi. LiveKit runs it and LiveKit's hosted model leads it. The columns show the best false cut-off rate at a fixed response delay, and the delay needed to hold false cut-offs to 5 or 10%.

**Hindi**, sorted by delay at 5% false cut-offs:

| System | Licence class | False cut-offs at 300 ms | False cut-offs at 600 ms | Latency at 5% false cut-offs | Latency at 10% |
|---|---|---|---|---|---|
| LiveKit v1.1 | Proprietary | 6.9% | 1.6% | 342 ms | 254 ms |
| LiveKit v1.1-mini | Custom, LiveKit Agents only | 16.8% | 3.8% | 545 ms | 412 ms |
| Soniox | Proprietary | – | 3.4% | 553 ms | 553 ms |
| ISSEN-EOT | Open | 17.9% | 4.7% | 577 ms | 429 ms |
| Flux | Proprietary | 19.2% | 4.5% | 583 ms | 459 ms |
| SAVA | Open | 36.8% | 5.6% | 605 ms | 502 ms |
| ultraVAD | Unclear | 39.1% | 6.5% | 616 ms | 509 ms |
| Gradium | Proprietary | 49.5% | 5.8% | 618 ms | 530 ms |
| Cartesia Ink 2 | Proprietary | – | 5.1% | 629 ms | 474 ms |
| **Smart Turn v3.2** | Open | 42.6% | 6.5% | 639 ms | 532 ms |
| OpenAI GPT Realtime 2 | Proprietary | – | – | 641 ms | 641 ms |
| VAP | Licence not recorded | 49.5% | 7.4% | 655 ms | 539 ms |
| VAD baseline | – | 49.5% | 7.4% | 700 ms | 600 ms |

Source: [language report](https://github.com/livekit/eot-bench/blob/main/output/livekit__eot-bench-data__validation__min_silence_100ms/language_comparison/report.md). A plain silence timer is already hard to beat in Hindi: Smart Turn saves only 61 ms over it, and ISSEN-EOT saves 123 ms. ISSEN's own run of the same data gives its model 456 ms, in a different configuration ([card](https://huggingface.co/isseninc/issen-eot)).

**English**, 2,288 turns:

| System | Licence class and hardware | False cut-offs at 300 ms | At 600 ms | Mean delay at 5% false cut-offs | At 10% |
|---|---|---|---|---|---|
| LiveKit Turn Detector v1.1 | Proprietary | 13.4% | 7.5% | 810 ms | 414 ms |
| p99lab turn-1 | Open; 20 GB GPU | 19.3% | 8.7% | 912 ms | 529 ms |
| ISSEN-EOT (streaming) | Open; GPU | 19.1% | 8.6% | 998 ms | 537 ms |
| Deepgram Flux | Proprietary | 22.3% | 13.5% | 1,409 ms | 826 ms |
| LiveKit Turn Detector v1.1-mini | Custom; LiveKit Agents only | 25.6% | 12.9% | 1,124 ms | 738 ms |
| JoinIn AI Baton | Unclear | 26.1% | 13.6% | 1,111 ms | 749 ms |
| p99lab turn-1-mini | Open; CPU | 39.6% | 18.7% | 1,169 ms | 862 ms |
| ultraVAD (Fixie / Ultravox) | Unclear | 39.7% | 20.8% | 1,321 ms | 891 ms |
| Inworld SAVA | Open; CPU | 43.0% | 20.7% | 1,299 ms | 885 ms |
| **Pipecat Smart Turn v3.2** | Open; CPU | 46.8% | 22.9% | 1,384 ms | 956 ms |
| VAP (silent agent channel) | Unclear; research | 63.5% | 29.0% | 1,724 ms | 1,048 ms |
| Gradium | Proprietary | 79.3% | 23.2% | 1,112 ms | 785 ms |
| Cartesia Ink 2 | Proprietary | – | – | 1,027 ms | 968 ms |
| AssemblyAI | Proprietary | – | 21.7% | 1,381 ms | 906 ms |
| OpenAI GPT Realtime 2 | Proprietary | – | – | 2,000 ms | 959 ms |
| Soniox | Proprietary | – | 13.3% | 2,000 ms | 789 ms |
| VAD baseline (silence timer) | – | 79.3% | 33.4% | 1,600 ms | 1,130 ms |

Source: [English report](https://github.com/livekit/eot-bench/blob/main/output/livekit__eot-bench-data__validation__min_silence_100ms/en/comparison/report.md).

**English by caller type** (false cut-offs at 300 ms / delay in ms at 5% false cut-offs):

| System | General (400) | Accented (800) | Short turns (1,088) |
|---|---|---|---|
| LiveKit v1.1 | 7.8% / 462 | 12.4% / 700 | 19.5% / 1,096 |
| p99lab turn-1 | 10.6% / 553 | 19.1% / 878 | 28.3% / 1,181 |
| ISSEN-EOT | 10.9% / 539 | 20.2% / 988 | 24.1% / 1,190 |
| JoinIn AI Baton | 12.3% / 577 | – | – |
| Deepgram Flux | 12.9% / 1,151 | 22.6% / 1,084 | 33.3% / 1,995 |
| LiveKit v1.1-mini | 17.7% / 812 | 24.3% / 999 | 35.1% / 1,237 |
| p99lab turn-1-mini | 22.6% / 849 | 38.2% / 1,027 | 60.7% / 1,600 |
| ultraVAD | 27.7% / 899 | 40.4% / 1,165 | 52.8% / 1,876 |
| **Smart Turn v3.2** | 35.2% / 1,051 | 51.3% / 1,224 | 54.8% / 1,761 |
| Inworld SAVA | 37.0% / 1,121 | 39.5% / 1,144 | 55.3% / 1,702 |
| VAP | 47.0% / 1,131 | 68.5% / 1,396 | 78.7% / 2,256 |
| VAD baseline | 55.6% / 1,600 | 89.5% / 1,350 | 92.8% / 2,060 |

Accented callers and short replies hurt every system. Smart Turn cuts in on more than half of the pauses in both groups.

**All 14 languages** (false cut-off % at 300 ms / delay in ms at 5% false cut-offs). Five hosted systems, and the 600 ms and 10% tables, are left out; see the [report](https://github.com/livekit/eot-bench/blob/main/output/livekit__eot-bench-data__validation__min_silence_100ms/language_comparison/report.md) or section 2.3 of the notes.

| Language | Smart Turn v3.2 | SAVA | ISSEN-EOT | ultraVAD | VAP | LiveKit v1.1-mini | LiveKit v1.1 | Flux | VAD baseline |
|---|---|---|---|---|---|---|---|---|---|
| Arabic | 39.2 / 814 | 45.7 / 839 | 12.5 / 600 | 45.5 / 807 | 54.6 / 839 | 18.4 / 724 | 9.6 / 493 | – | 54.8 / 900 |
| German | 35.5 / 963 | 31.4 / 930 | 9.2 / 692 | 35.5 / 864 | 53.6 / 1,068 | 15.9 / 804 | 9.9 / 499 | 14.6 / 826 | 53.6 / 1,100 |
| **English** | 46.8 / 1,384 | 43.0 / 1,299 | 19.1 / 998 | 39.7 / 1,321 | 63.5 / 1,724 | 25.6 / 1,124 | 13.4 / 810 | 22.3 / 1,409 | 79.3 / 1,600 |
| Spanish | 38.7 / 980 | 37.2 / 944 | 11.7 / 671 | 41.6 / 986 | 52.6 / 1,067 | 18.2 / 722 | 10.4 / 528 | 16.4 / 820 | 58.9 / 1,200 |
| French | 38.9 / 873 | 31.7 / 814 | 9.5 / 454 | 34.4 / 846 | 54.5 / 917 | 15.2 / 654 | 10.2 / 587 | 13.1 / 676 | 56.6 / 1,000 |
| **Hindi** | 42.6 / 639 | 36.8 / 605 | 17.9 / 577 | 39.1 / 616 | 49.5 / 655 | 16.8 / 545 | 6.9 / 342 | 19.2 / 583 | 49.5 / 700 |
| Indonesian | 46.2 / 945 | 41.7 / 934 | 14.8 / 742 | 45.0 / 939 | 55.3 / 1,009 | 27.8 / 873 | 17.2 / 755 | – | 59.5 / 1,100 |
| Italian | 44.1 / 980 | 36.3 / 1,010 | 20.3 / 798 | 40.4 / 1,005 | 50.3 / 1,012 | 27.3 / 908 | 14.3 / 648 | 27.3 / 1,022 | 55.0 / 1,100 |
| Japanese | 34.9 / 837 | 39.0 / 807 | 5.5 / 303 | 12.0 / 462 | 48.8 / 796 | 19.3 / 543 | 3.5 / 276 | 20.6 / 1,003 | 48.8 / 1,200 |
| Korean | 30.1 / 734 | 22.8 / 710 | 10.2 / 441 | 33.8 / 731 | 43.5 / 800 | 8.6 / 410 | 5.5 / 324 | – | 58.6 / 900 |
| Dutch | 42.3 / 884 | 28.4 / 860 | 11.9 / 687 | 42.3 / 910 | 42.3 / 884 | 21.9 / 762 | 9.6 / 552 | 13.4 / 789 | 49.7 / 1,100 |
| Portuguese | 42.7 / 836 | 37.1 / 860 | 14.1 / 687 | 42.8 / 849 | 55.3 / 899 | 24.6 / 774 | 11.9 / 454 | 19.3 / 766 | 59.8 / 1,000 |
| Turkish | 43.3 / 1,013 | 39.4 / 983 | 18.5 / 788 | 44.9 / 1,075 | 50.4 / 1,120 | 22.9 / 742 | 12.7 / 574 | – | 55.6 / 1,200 |
| Chinese | 42.9 / 959 | 49.7 / 1,001 | 15.5 / 694 | 38.8 / 926 | 51.2 / 941 | 26.0 / 835 | 17.1 / 741 | – | 51.2 / 1,100 |

**ISSEN-EOT, a competitor's model, has fewer false cut-offs at 300 ms than every other permissively licensed model on LiveKit's board, in all 14 languages.** That makes it the strongest upgrade candidate. In English, p99lab turn-1 is level with it (19.3 against 19.1%) and answers sooner at the 5% budget (912 against 998 ms).

#### Smart Turn on its maker's test, by language

Vendor-run on 31,527 clips. "Cut-in" is the share of all clips wrongly called finished; "missed" is the share wrongly called unfinished.

| Language | Clips | CPU accuracy % | CPU cut-in % | CPU missed % | GPU accuracy % | GPU cut-in % | GPU missed % |
|---|---|---|---|---|---|---|---|
| **Overall** | 31,527 | 92.63 | 4.73 | 2.64 | 93.71 | 3.51 | 2.78 |
| Korean | 889 | 96.96 | 2.25 | 0.79 | 97.64 | 1.12 | 1.24 |
| Turkish | 966 | 96.79 | 2.28 | 0.93 | 97.00 | 1.66 | 1.35 |
| German | 1,322 | 96.37 | 2.72 | 0.91 | 96.60 | 2.19 | 1.21 |
| Japanese | 834 | 96.16 | 1.92 | 1.92 | 97.12 | 1.32 | 1.56 |
| Dutch | 1,398 | 95.92 | 2.43 | 1.65 | 96.92 | 1.79 | 1.29 |
| Polish | 974 | 95.38 | 2.46 | 2.16 | 95.17 | 2.57 | 2.26 |
| Indonesian | 971 | 95.16 | 3.09 | 1.75 | 95.47 | 3.09 | 1.44 |
| Italian | 782 | 94.50 | 3.58 | 1.92 | 95.01 | 2.56 | 2.43 |
| Portuguese | 1,398 | 94.49 | 3.29 | 2.22 | 95.49 | 2.58 | 1.93 |
| English | 7,820 | 94.26 | 3.75 | 1.99 | 94.71 | 2.98 | 2.31 |
| Ukrainian | 929 | 94.19 | 3.66 | 2.15 | 95.05 | 2.69 | 2.26 |
| Finnish | 1,010 | 94.16 | 3.56 | 2.28 | 95.25 | 2.48 | 2.28 |
| French | 1,252 | 94.09 | 4.07 | 1.84 | 94.73 | 3.04 | 2.24 |
| Russian | 1,468 | 93.53 | 4.36 | 2.11 | 94.41 | 3.41 | 2.18 |
| Danish | 779 | 92.81 | 5.01 | 2.18 | 93.58 | 3.59 | 2.82 |
| Norwegian | 1,014 | 91.81 | 5.62 | 2.56 | 93.00 | 3.65 | 3.35 |
| **Hindi** | 1,284 | 90.11 | 8.57 | 1.32 | 92.76 | 3.66 | 3.58 |
| Arabic | 947 | 89.76 | 6.97 | 3.27 | 89.12 | 7.07 | 3.80 |
| Spanish | 1,783 | 89.57 | 6.95 | 3.48 | 91.53 | 4.54 | 3.93 |
| Chinese | 929 | 85.79 | 4.95 | 9.26 | 90.53 | 5.27 | 4.20 |
| **Bengali** | 1,000 | 83.80 | 10.90 | 5.30 | 85.10 | 7.50 | 7.40 |
| **Marathi** | 774 | 82.43 | 15.12 | 2.45 | 88.11 | 6.85 | 5.04 |
| Vietnamese | 1,004 | 79.38 | 8.86 | 11.75 | 82.47 | 9.56 | 7.97 |

Source: [CPU](https://huggingface.co/pipecat-ai/smart-turn-v3/blob/main/benchmarks/smart-turn-v3.2-cpu.md) and [GPU](https://huggingface.co/pipecat-ai/smart-turn-v3/blob/main/benchmarks/smart-turn-v3.2-gpu.md) results. **The bundled CPU model more than doubles the cut-in rate in Hindi and Marathi** compared with the GPU build.

#### Indian languages beyond that test

| Language | Model | Test | Result |
|---|---|---|---|
| **Tamil** | Smart Turn v3.2, as released | [TamilEOT](https://arxiv.org/abs/2609.05631): real phone calls (independent) | 70.30% accuracy, AUC 0.751; always guessing the majority class gives 63.08% |
| **Tamil** | Fine-tuned tiny (8.7 MB) / base (21 MB) | Same | **83.71% / 86.13%**, AUC 0.905 / 0.921; 83 / 143 ms on one CPU thread |
| Bengali | Smart Turn v3 | [BanglaTurn](https://arxiv.org/html/2609.29371v1): podcasts (independent) | 69.28%; the paper's own Whisper-based model 84.33%; silence threshold 49.22% |
| Hindi / Marathi / Bengali | NAMO v1, text only | [VideoSDK](https://github.com/videosdk-live/NAMO-Turn-Detector-v1) (vendor-run) | 93.98 / 88.50 / 79.40%; sample counts match Smart Turn's set, so probably transcripts of the same mostly synthetic clips |
| Hindi | LiveKit text model (Custom, barred) | [LiveKit](https://huggingface.co/livekit/turn-detector) (vendor-run) | 99.4% true positives, 96.3% true negatives |
| Hindi, Tamil | ultraVAD | [Card](https://huggingface.co/fixie-ai/ultraVAD) | Listed as supported; no score |
| Telugu, Kannada, Malayalam, Gujarati, Punjabi, Odia, Urdu, Hinglish | – | None found | No evidence for any detector |

#### Boards run by competitors and by neutral groups

**ISSEN's board of real pauses** (vendor-run, 500 pauses). "Missed" is the share of real turn ends missed when false interruptions are held to 10%.

| Rank | System | Licence or access, as listed | AUC | Missed % |
|---|---|---|---|---|
| 1 | ISSEN-EOT (audio + agent text) | Apache-2.0 | 93.25 | 22.0 |
| 2 | Sprag SPEV (audio + agent text) | Closed API | 88.91 | 40.4 |
| 3 | p99lab turn-1 (audio + agent text) | Apache-2.0 | 87.21 | 41.2 |
| 4 | Sprag Turns (audio + agent text) | Closed API | 86.18 | 46.8 |
| 5 | LiveKit Cloud v1.1 (audio + agent text) | Closed API | 83.77 | 48.4 |
| 6 | Grok Voice 3 (speech-to-speech) | Closed API | 82.24 | 42.4 |
| 7 | Deepgram Flux (streaming ASR + EOT) | Closed API | 81.58 | 49.6 |
| 8 | Fixie ultraVAD (audio + agent text) | Listed as MIT on this board | 81.47 | 54.4 |
| 9 | VAP-2 (Mimi + 18M stereo VAP; audio-only) | MIT (code) | 80.93 | 58.4 |
| 10 | Srota-Turn v0.2.0 (200M causal two-channel; audio-only) | Apache-2.0 | 80.05 | 73.2 |
| 12 | Inworld SAVA (audio-only) | "Open weights" on this board; Apache-2.0 per Inworld | 79.48 | 59.2 |
| 17 | LiveKit v1.1-mini (audio-only) | LiveKit Model License | 77.27 | 67.2 |
| 18 | Pipecat Smart Turn v3.2 (audio-only, Whisper Tiny) | BSD-2-Clause | 76.93 | 60.8 |
| 21 | LiveKit Turn Detector v0.4.1-intl (text-only, Qwen2.5-0.5B + agent text) | LiveKit Model License | 73.78 | 67.2 |
| 25 | Anyreach DualTurn (Mimi codec; audio-only) | "Open weights" on this board | 69.89 | 72.0 |
| 26 | Vogent-Turn-80M (audio + text + agent text; 80M ONNX) | Modified Apache-2.0 | 69.24 | 70.4 |
| 27 | Fish Audio Realtime1-Mini-ATD (4.86B streaming ATD; audio-only) | Fish Audio Community License v1.1 | 68.83 | 72.8 |
| 29 | TurnSense (text-only, SmolLM2-135M) | Apache-2.0 | 67.17 | 73.6 |
| 34 | p99lab turn-1-mini (audio-only, 5.4M ONNX) | Apache-2.0 | 62.54 | 76.8 |
| 36 | VideoSDK Namo v1 Multilingual (text-only, mmBERT-base) | Apache-2.0 | 50.93 | 85.6 |

Source: [ISSEN board](https://multilingualsttbench.com/turn-taking). Sixteen of 36 rows are left out: closed systems, older versions and smaller variants; see the board or section 2.6 of the notes. The board has 42 Turkish items and 16 Cantonese, so its per-language columns are not reproduced.

**Other English results**

| Board | Smart Turn v3.2 | Other results |
|---|---|---|
| [Krisp](https://krisp.ai/blog/voice-ai-turn-taking-interruption-prediction/) (vendor-run), balanced accuracy / AUC | 77.41 / 88.81 | Krisp v3 88.05 / 94.58; Flux 87.10 / –; LiveKit text model 82.70 / 88.70. ISSEN reports 94.04 / 98.05 for its own model on this set ([card](https://huggingface.co/isseninc/issen-eot)) |
| [Krisp](https://krisp.ai/blog/voice-ai-turn-taking-interruption-prediction/), competing voice mixed in | 73.74 / 81.60 | Krisp v3 83.36 / 90.59 |
| [Speko](https://benchmarks.speko.ai/blog/voice-agent-turn-taking-benchmark), real clips: accuracy / false cut-offs | 94.0% / 1.0% | LiveKit multilingual text 87.0% / 12.0%; Turnsense 86.0% / 16.0%; silence timer 46.9% / 100% |
| Speko, synthetic clips | 62.4% / 57.7% | Turnsense 98.8% / 0.0%; LiveKit multilingual text 90.6% / 6.2% |
| [ISSEN stress test](https://huggingface.co/isseninc/issen-eot) (vendor-run), balanced accuracy quiet / 8 kHz phone / loud noise | 71.4 / 67.0 / 57.4 | ISSEN-EOT v1.2 86.0 / 85.8 / 78.4; turn-1 82.4 / 77.8 / 65.6; ultraVAD 73.4 / 70.6 / 64.6 |
| [Inworld](https://github.com/inworld-ai/sava/blob/main/bench/README.md) (vendor-run), AMI meetings: turn ends caught within 200 / 1,000 ms | 30.8 / 59.6% | SAVA 85.5 / 93.5% |
| Inworld, eot-bench pooled: false cut-offs at 300 ms / AUC | 36.4% / 0.8616 | SAVA 38.2% / 0.8157 |

Speko's 94% is not independent evidence. Its real clips come from Smart Turn's own test set, and Speko says to "treat 94% as a ceiling".

**Sesame TurnBench** (human-to-human, two channels, English):

| System | v1 recall / false positives / median delay | v2 AUC 200 ms after speech |
|---|---|---|
| MaAI-v3 large (external entry) | – | 0.917 |
| Chord-2B; VAP-2; Nunchi v3 (external) | – | 0.903 each |
| Srota-Turn (external) | – | 0.894 |
| ISSEN-EOT with Silero (external) | – | 0.850 |
| VAP | 0.845 / 0.055 / 368 ms | 0.822 |
| ESPnet turn-taking | 0.826 / 0.078 / 862 ms | 0.786 |
| Mimi Endpointer | 0.782 / 0.078 / 645 ms | 0.801 |
| Kyutai semantic VAD | 0.773 / 0.059 / 1,007 ms | 0.694 |
| **Smart Turn v3** | 0.752 / 0.047 / 1,017 ms | **0.502 (chance)** |
| Voice activity only | 0.718 / 0.632 / −117 ms (energy) | 0.718 (logistic) |
| Moshi | 0.233 / 0.044 / 702 ms | – |
| OpenAI Realtime, server / semantic VAD | 0.955 / 0.525 / 282 ms; 0.303 / 0.018 / 793 ms | – |
| Gemini 3.1 Live | 0.657 / 0.022 / 1,234 ms | – |

Source: [v1 paper](https://arxiv.org/abs/2608.25218), [v2 board](https://turnbench.sesame.com). Eleven more v2 rows and four more v1 rows are in section 2.7 of the notes. Smart Turn is built for one caller channel after a VAD pause, so this board tests it outside its design. V1 should not be used for ranking: simple silence rules beat every learned model under its scoring ([critique](https://arxiv.org/html/2612.05869)).

**MultiPartyTurnBench** (synthetic, 2 to 5 speakers), recall / false positives / median delay: VAP 92.6 / 7.5% / 143 ms; Kyutai 92.5 / 4.3% / 1,829 ms; Mimi Endpointer 90.5 / 3.8% / 1,231 ms; DualTurn 89.4 / 10.8% / 777 ms; MuVAP 88.1 / 10.2% / 553 ms; Smart Turn **v2** 82.5 / 11.8% / −18 ms ([paper](https://arxiv.org/html/2610.20172v1)). It did not test Smart Turn v3.2.

**Figures published only by the model's maker**

| Model | Claim |
|---|---|
| [TEN Turn Detection](https://github.com/TEN-framework/ten-turn-detection) | English finished / unfinished accuracy 90.64 / 98.44%; Chinese 98.90 / 92.74% |
| [Easy Turn](https://github.com/ASLP-lab/Easy-Turn) | Complete 96.33%, incomplete 97.67%, backchannel 91%, wait 98%, at 263 ms |
| [Vogent-Turn-80M](https://huggingface.co/vogent/Vogent-Turn-80M) | 94.1% accuracy on an internal set |
| [NVIDIA parakeet_realtime_eou](https://huggingface.co/nvidia/parakeet_realtime_eou_120m-v1) | End signal at 160 ms median, 280 ms P90 |
| [Uniphore](https://www.uniphore.com/blog/part-2-knowing-when-to-speak) | Correct / premature / median: Uniphore 92.7 / 6.0% / 220 ms; Flux 92.3 / 6.1% / 230 ms; 800 ms silence timer 94.1 / 5.9% / 890 ms |
| [AssemblyAI Universal-3.6 Pro](https://www.assemblyai.com/blog/universal-3-6-pro-realtime) | Precision 77.9%, recall 92.8%, median 537 ms |
| [Speechmatics](https://docs.speechmatics.com/speech-to-text/realtime/end-of-turn) | No figures published |

### Interruption and backchannels: VAD-only barge-in stops the bot on most "mm-hmm"s

| Strategy (Krisp test, English, vendor-run) | Mean time to detect an interruption | Backchannels treated as interruptions | Balanced accuracy | False triggers on coughs, laughs, sneezes |
|---|---|---|---|---|
| Krisp IP v1, threshold 0.4 (proprietary) | 0.833 s | 5.9% | 0.906 | 4.5% |
| Krisp IP v1, threshold 0.7 | 1.085 s | 2.7% | 0.876 | – |
| **Minimum word count (3 words from Deepgram)** | 1.528 s | 3.6% | 0.948 | 0.0% |
| VAD-based (Silero in Pipecat) | 0.375 s | 66.3% | 0.675 | 32.0% |

Source: [Krisp](https://krisp.ai/blog/voice-ai-turn-taking-interruption-prediction/). The minimum-word rule has the best balanced accuracy, even on a competitor's test. Its cost is speed, and it depends on the recogniser producing partial transcripts quickly.

| Model | Licence class | Result | Limits |
|---|---|---|---|
| **[Pipecat backchannel detector](https://huggingface.co/pipecat-ai/backchannel-detector)**, 734K parameters, about 0.3 ms CPU per 40 ms | Open (BSD-2) | On two sets: 82.9 / 81.2% of interruptions caught within 700 ms; 2.6 / 4.1% lost as backchannels; talks through 86.5 / 75.2% of backchannels; 280 / 300 ms median. Vendor-run | English only; trained on human-to-human speech; "real phone codecs are untested"; not in the local 1.11.0 tree |
| [p99lab turn-1-mini v2](https://huggingface.co/p99lab/turn-1-mini) | Open (Apache-2.0) | TurnBench dev 96.8% recall at 5.4% false positives, 850 ms; MultiPartyTurnBench only 28.5% at 5.5%. Vendor-run | English |
| [Kyutai semantic VAD](https://arxiv.org/html/2610.20172v1) | Open, attribution | MultiPartyTurnBench 56.2% recall at 6.6% false positives, the best within budget | English, French |
| Smart Turn v3.2 | Open (BSD-2) | Marks 71.0% of backchannel clips as finished turns ([Inworld's run](https://github.com/inworld-ai/sava/blob/main/bench/README.md)) | Not built for this task |
| [LiveKit adaptive interruption](https://livekit.io/blog/adaptive-interruption-handling) | Proprietary | 86% precision, 100% recall at 500 ms; rejects 51% of VAD barge-ins. Vendor-run | LiveKit Cloud only |

**A Pipecat cascade on Full-Duplex-Bench v1**, run by NVIDIA on its own blueprint. A takeover means the agent starts talking.

| Turn strategy | Takeover in pauses, synthetic / real | Takeover on backchannels | Reply delay | Delay after an interruption |
|---|---|---|---|---|
| Smart Turn, 1 s fallback | **0.277 / 0.574** | **0.509** | 1.044 s | 1.97 s |
| Silero only, 500 ms | 0.58 / 0.82 | 0.73 | 0.62 s | 0.91 s |

Source: [NVIDIA blueprint](https://build.nvidia.com/nvidia/nemotron-voice-agent). Smart Turn halves takeovers in synthetic pauses and costs about 0.4 s. Even so, the agent talks over more than half of real mid-turn pauses, so callers who hesitate need explicit testing.

TurnBench v2 also scores interruption, at 200 ms: WavLM Large 0.812, VAP 0.801, voice activity only 0.745, Smart Turn 0.601, Kyutai 0.545 ([data](https://raw.githubusercontent.com/SesameAILabs/turnbench/main/results/leaderboard-v2-test.json); five more rows in section 3.5 of the notes). No interruption benchmark covers a cascade in Hindi or any Indian language, and none uses real phone audio.

### Noise suppression: open denoisers usually raise recognition errors, so keep them off the recogniser's input

#### Audio quality

| Model | Licence class | Size and cost | VoiceBank+DEMAND | DNS Challenge |
|---|---|---|---|---|
| DeepFilterNet | Open (MIT or Apache-2.0) | – | PESQ 2.81 | DNS4: 4.141 / 4.182 / 3.751 |
| DeepFilterNet2 | Open (MIT or Apache-2.0) | 2.31M params; RTF 0.04 | PESQ 3.08 | DNS4: 4.196 / 4.427 / 3.882 |
| DeepFilterNet3 | Open (MIT or Apache-2.0) | 2.13M params; 40 ms latency (48 kHz) | PESQ 3.17; CSIG 4.34; CBAK 3.61; COVL 3.77; STOI 0.944 | – |
| GTCRN | Open (MIT) | About 0.05M parameters | PESQ 2.87 | DNS3 overall 2.70 |
| FastEnhancer-T / -B / -S / -M / -L | Open (MIT) | 22K to 1,105K parameters | PESQ 2.99 / 3.13 / 3.19 / 3.24 / 3.26 | – |
| RNNoise | Open (BSD-3) | 0.06M parameters | PESQ 2.33 | DNS4 overall 3.378; DNS3 overall 2.53 |
| NSNet2 | Unclear ("open baseline") | – | PESQ 2.47 | DNS4 overall 3.585 |
| DTLN | Unclear (not verified) | – | – | DNS no-reverb PESQ 3.04 |
| Unprocessed audio | – | – | PESQ 1.97 | DNS4 overall 3.291; DNS3 overall 2.33 |

Self-reported by model authors: [DeepFilterNet2](https://arxiv.org/abs/2205.05474), [DeepFilterNet3](https://www.isca-archive.org/interspeech_2023/schroter23b_interspeech.pdf), [GTCRN](https://github.com/Xiaobin-Rong/gtcrn), [FastEnhancer](https://github.com/aask1357/fastenhancer), [DTLN](https://github.com/breizhn/DTLN). DNS4 and DNS3 are different scales. Better audio scores do not predict better recognition: DeepFilterNet3 leads RNNoise on PESQ, yet both raise WER below.

#### Effect on recognition

**Anecho** (English, Whisper `base.en`, 19 conditions pooled; vendor-run, but its own engine loses to raw audio):

| Front end | Licence class | WER | Inserted words | Added delay | Silero F1 | Silero false-alarm rate |
|---|---|---|---|---|---|---|
| **Raw audio (no enhancement)** | – | 14.32% | 103 | 0 ms | 0.948 | 19.3% |
| ai-coustics Quail L | Proprietary | 15.18% | 128 | 30 ms | 0.943 | 20.6% |
| Anecho focus v8_2 (the benchmark author's own engine) | Proprietary | 16.59% | 119 | 15 ms | 0.941 | 18.5% |
| ai-coustics Quail VF 2.2 L | Proprietary | 17.59% | 163 | 30 ms | 0.945 | 16.1% |
| GTCRN | Open (MIT) | 20.14% | 223 | 16 ms | 0.945 | 17.9% |
| FastEnhancer-S | Open (MIT) | 20.33% | 173 | 16 ms | 0.943 | 17.8% |
| FastEnhancer-L | Open (MIT) | 20.36% | 171 | 25.75 ms | 0.941 | 15.6% |
| FastEnhancer-B | Open (MIT) | 20.64% | 163 | 16 ms | 0.943 | 17.7% |
| FastEnhancer-T | Open (MIT) | 21.66% | 146 | 16 ms | 0.940 | 17.5% |
| FastEnhancer-M | Open (MIT) | 22.13% | 234 | 22 ms | 0.940 | 16.1% |
| DeepFilterNet3, 96-frame warm-up variant | Open (MIT or Apache-2.0) | 30.69% | 375 | 100 ms | 0.914 | 24.3% |
| DeepFilterNet3 | Open (MIT or Apache-2.0) | 34.04% | 381 | 100 ms | 0.901 | 23.9% |

| WER % by condition | Clean | Noise 0 dB | Noise 10 dB | Babble 5 dB | Competing talker 0 dB | Reverb | Phone 8 kHz | Phone + noise 10 dB |
|---|---|---|---|---|---|---|---|---|
| **Raw audio** | 4.7 | 11.1 | 6.3 | 24.7 | 84.7 | 5.8 | 5.8 | 10.5 |
| GTCRN | 6.3 | 8.4 | 8.4 | 61.1 | 87.9 | 6.8 | 8.9 | 11.1 |
| FastEnhancer-L | 5.3 | 7.9 | 5.3 | 36.8 | 84.2 | 17.4 | 7.4 | 13.7 |
| DeepFilterNet3 | 4.7 | 13.7 | 10.0 | 35.8 | 199.5 | 60.0 | 15.3 | 20.0 |
| ai-coustics Quail L (proprietary) | 6.3 | 6.3 | 6.3 | 27.4 | 79.5 | 6.8 | 7.4 | 12.1 |

Source: [Anecho results](https://anecho.ai/data/nulltest/v1/results.json). Each condition has only about 190 words, and DeepFilterNet3 ran through a slower adapter that Anecho calls a "lower bound on quality". Open models help against loud steady noise and hurt on babble, other talkers, reverb and phone audio.

**Other tests**

| Test | Raw audio | Open suppressors | Proprietary suppressors |
|---|---|---|---|
| [Creative AI News](https://www.creativeainews.com/articles/deepfilternet-vs-rnnoise-vs-ffmpeg-noise-removal-2026) (independent), WER | 3.75% | DeepFilterNet3 capped at 12 dB 3.70%, full 4.18%; RNNoise 5.18 to 5.68% | – |
| [Krisp](https://krisp.ai/blog/introducing-voice-isolation-api) (vendor-run), background speech, WER on its recordings / meetings | 23.12 / 98.86% | **RNNoise 16.63 / 72.14%** | Krisp 5.82 / 20.00%; ai-coustics Quail L 10.00 / 48.70%; ElevenLabs 31.74 / 122.43% |
| [Aivar](https://www.aivar.tech/blog-posts/krisp-viva-vs-ai-coustics-vs-koala-vs-dtln-live-voice-agent-noise-cancellation), semantic WER, English | 0.324 | DTLN 0.328 | Krisp 0.175; Koala 0.241; ai-coustics 0.242 |
| Aivar, semantic WER, **Hindi** | 0.424 | **DTLN 0.452** | Krisp 0.360; ai-coustics 0.373; Koala 0.404 |
| [SLNG](https://storage.googleapis.com/slng-whitepaper/slng-noise-cancellation-stt-benchmark.pdf) (vendor-run), **Hindi** background noise, change in WER points | 0 | None tested | ai-coustics Quail −0.48 to −1.27; Voice Focus +1.21 to +4.34; NVIDIA Maxine +2.56 to +3.17; Krisp noise model +3.19 to +4.29 |
| Anecho, true 8 kHz phone audio, WER | 11.14% | GTCRN 16.58%; FastEnhancer-B, -M, -T 17.63, 21.14, 24.82% | ai-coustics 8 kHz models 11.05 to 12.46% |

**The type of noise decides the answer.** On steady noise the gains are small or negative. On narrowband phone calls with little competing speech, Krisp found that "on average, no model improved on raw audio". Competing voices are where suppression helps, and there the proven products are proprietary voice-isolation models. Among open models only RNNoise shows a gain, in one Krisp-run test, and it is far smaller. No open model has been shown to match them.

#### Effect on the VAD and turn detector

| Condition | Raw audio | Open | Proprietary |
|---|---|---|---|
| Silero false alarms, babble 5 dB / competing talker 0 dB / 5 dB ([Anecho](https://anecho.ai/data/nulltest/v1/results.json)) | 97.7 / 58.2 / 58.1% | **FastEnhancer-L 68.2 / 54.5 / 39.0%**; GTCRN 91.9 / 57.1 / 56.6%; DeepFilterNet3 92.4 / 58.5 / 57.5% | ai-coustics Voice Focus 74.6 / 44.3 / 37.2% |
| VAD misfires per clip ([Aivar](https://www.aivar.tech/blog-posts/krisp-viva-vs-ai-coustics-vs-koala-vs-dtln-live-voice-agent-noise-cancellation)) | 2.24 | DTLN 2.24 | Krisp 0.70; ai-coustics 1.43; Koala 1.48 |
| Smart Turn balanced accuracy with a competing voice ([Krisp](https://krisp.ai/blog/voice-ai-turn-taking-interruption-prediction/), vendor-run) | 73.74 | – | 74.60 after Krisp |

This supports a split path: cleaned audio to the VAD and turn detector, raw audio to the recogniser. **Pipecat does not do this out of the box.** A filter set on the transport changes the audio for every later stage (`/home/user/pipecat/src/pipecat/transports/base_input.py`, line 285). The only open filter in the tree is RNNoise ([filters](https://github.com/pipecat-ai/pipecat/tree/main/src/pipecat/audio/filters)), so FastEnhancer needs a new filter and a separate branch.

#### Echo cancellation

| Model | Published result | Status |
|---|---|---|
| [DTLN-aec](https://arxiv.org/abs/2010.14337) | PESQ 2.81; 0.30 MOS above the challenge baseline | Licence not recorded |
| [EchoFree](https://arxiv.org/abs/2508.06271), 278K parameters | Echo MOS 4.20 single-talk, 3.88 double-talk | Licence not recorded |
| [NKF-AEC](https://github.com/fjiang9/nkf-aec), 5.3K parameters | Real-time factor 0.09; no quality score read | Code and model released; licence not recorded |
| [DeepVQE](https://www.isca-archive.org/interspeech_2023/ristea23_interspeech.pdf) (Microsoft) | Echo MOS about 4.6 | Not open |

These come from different test sets and cannot be ranked. None measures echo inside a barge-in loop.

### Speech-to-speech: three different architectures share one name

| Architecture | What it does | What you still have to add |
|---|---|---|
| **Native full-duplex** | One model listens and speaks at the same time | Tools and business logic, in nearly every open case |
| **Speech in, text out** | An LLM hears audio directly and writes text or tool calls | Turn detector and text-to-speech: in effect a two-stage cascade |
| **Turn-based speech out** | Hears a finished turn, then speaks | Turn detector and interruption handling |

#### Who runs each benchmark

| Benchmark | Run by (stake) | Measures | Snapshot | Data and code |
|---|---|---|---|---|
| [Artificial Analysis speech-to-speech](https://artificialanalysis.ai/speech-to-speech) | Benchmarking firm (independent) | Big Bench Audio reasoning, conversation, tasks, preference | 25 Dec 2026 | [Questions MIT](https://huggingface.co/datasets/ArtificialAnalysis/big_bench_audio); harness closed |
| [Full-Duplex-Bench v1 to v3](https://github.com/DanielLin94144/Full-Duplex-Bench) | Academic (independent) | Pauses, backchannels, interruption; live tasks; tools | 2025 to Apr 2026 | Open, repository CC BY-NC 4.0 |
| [IndicFDB](https://arxiv.org/abs/2609.31967) | NVIDIA and VoiceArena (PersonaPlex is on it) | Full-duplex behaviour in ten Indian languages | 25 Sep 2026 | Scripts only; no data |
| [τ-Voice 1.0 and 2.0](https://github.com/sierra-research/tau2-bench) | Sierra (sells agents); some rows vendor-submitted | Task completion with tools; Hindi in 2.0 | 25 Dec 2026 | MIT; needs paid APIs |
| [EVA-Bench](https://github.com/ServiceNow/eva) | ServiceNow (now ships a model scored on it) | Accuracy and experience on 213 scenarios | 9 Sep 2026 | MIT |
| [Cekura CK-Turn, CK-Task](https://github.com/cekura-ai/cekura-bench) | Testing vendor, no model on it | Turn-taking and 70 real recorded callers | 9 to 22 Dec 2026 | Code MIT; scored splits private |
| [VoiceBench](https://matthewcym.github.io/VoiceBench/) | Academic (independent) | Spoken questions, text answers | 47 rows, 25 Dec 2026 | Open |
| [URO-Bench](https://github.com/Ruiqi-Yan/URO-Bench) | Academic | Speech in and out, English and Chinese | No 2026 models | MIT |
| [VocalBench](https://huggingface.co/datasets/VocalNet/VocalBench) | Academic; authors' models on it | Knowledge, reasoning, speech quality | 25 Dec 2026 | Apache-2.0 |
| [Audio MultiChallenge](https://labs.scale.com/leaderboard/audiomc) | Scale AI (independent) | 452 real multi-turn conversations | 21 to 25 Dec 2026 | Dataset public |
| [VoiceAgentBench](https://arxiv.org/html/2510.07978) | Krutrim (no model in the tables) | Spoken tool calls, English and six Indian languages | Paper | Krutrim licence (custom) |
| [Audio2Tool](https://audio2tool.github.io/) | Industry research | About 30,000 spoken tool requests | 28 Apr 2026 | CC BY 4.0 |
| [aiewf-eval](https://github.com/kwindla/aiewf-eval) | Pipecat team (no model on it) | 30-turn tool and knowledge test | Oct 2026 | MIT; hosted speech rows only |
| [HalluFDB](https://arxiv.org/abs/2612.08536) | Tsinghua and Alibaba (Alibaba's model is on it) | Hallucination in full-duplex use | 5 Dec 2026 | No repository linked |
| [HumDial-FDBench](https://github.com/ASLP-lab/HumDial-FDBench) | Academic | Interruption and rejection on real recordings | 24 Apr 2026 | Apache-2.0 |
| [M3-DuplexBench](https://github.com/nttcslab-sp/m3-duplexbench) | NTT | Full-duplex chat, English and Japanese | 9 Oct 2026 | Repository public |
| [Duplex-MPE](https://arxiv.org/abs/2609.31948); [μ-Bench](https://arxiv.org/abs/2611.34920) | Academic | Several speakers sharing one agent | Nov 2026 | Paper |
| [MultiTalkBench](https://arxiv.org/abs/2609.36903); [MSI-Bench](https://github.com/boson-ai/MSI-Bench) | CUHK; Boson AI (each has a commercial or authorship stake) | Multi-party conversation | Sep 2026 | Paper; repository |
| [DuplexAct-Bench](https://alitaxky.icu/DuplexAct-Bench/); [TACT](https://arxiv.org/abs/2609.27372); [ECHO](https://arxiv.org/abs/2609.17360); [FD-Bench](https://arxiv.org/abs/2507.19040); [DuplexWorld](https://arxiv.org/abs/2608.10716) | Research groups | Proactive behaviour; scoring by intent; Chinese turn decisions; synthetic interruptions; five hosted systems | Jul 2025 to Sep 2026 | Papers |
| [MMAU](https://sakshi113.github.io/mmau_homepage/); [AIR-Bench](https://github.com/OFA-Sys/AIR-Bench); [SD-Eval](https://github.com/amphionspace/SD-Eval) | Academic; AIR-Bench authors have models on it | Audio understanding, not conversation | AIR-Bench stops at 2024; SD-Eval has no leaderboard | Open; SD-Eval data non-commercial |

#### Open models and what their licences allow

| Model | Architecture | Licence class | Languages |
|---|---|---|---|
| [Moshi](https://huggingface.co/kyutai/moshiko-pytorch-bf16) (Kyutai, 7B) | Native full-duplex | Open, attribution | English |
| [PersonaPlex](https://huggingface.co/nvidia/personaplex-7b-v1) (NVIDIA, 7B) | Native full-duplex | Custom (NVIDIA Open Model License); code MIT | English |
| [NemotronLabs VoiceChat 11B](https://huggingface.co/nvidia/NVIDIA-NemotronLabs-VoiceChat-11B) | Native full-duplex, with tool calls | Custom (OpenMDW-1.1, permissive, not yet OSI-approved) | English |
| [MiniCPM-o 4.5](https://huggingface.co/openbmb/MiniCPM-o-4_5) (9B) | Omni model with a full-duplex mode | Open (Apache-2.0) | English, Chinese |
| [Human-1](https://huggingface.co/JoshTalksAI/Human-1) (Josh Talks) | Native full-duplex | Open, attribution | **Hindi** |
| [Manushya-7B](https://huggingface.co/LingoIITGN/Manushya-7B) | Native full-duplex | Open, attribution | **Hindi** |
| [Raon-SpeechChat-9B](https://huggingface.co/KRAFTON/Raon-SpeechChat-9B) | Native full-duplex | Non-commercial (CC BY-NC 4.0) | English |
| [FLM-Audio](https://github.com/cofe-ai/flm-audio) | Native full-duplex | Unclear: Apache-2.0 repository, card says "research use only" | Not recorded |
| Realtime-Venus, Lychee-FD, Voila, BayLing-Duplex, Moshi-RL, Moshi-MTB, dGSLM, MOSS-Live | Native full-duplex or research | Unclear (MOSS-Live is listed as proprietary on one board) | Mostly English, Chinese |
| [Freeze-Omni](https://huggingface.co/VITA-MLLM/Freeze-Omni) | Speech out around a frozen LLM | Custom (Apache-2.0 plus Tencent use policy) | Not recorded |
| [Qwen3-Omni-30B-A3B](https://huggingface.co/Qwen/Qwen3-Omni-30B-A3B-Instruct) | Turn-based speech out | Open (Apache-2.0) | Hears 19, speaks 10; **Hindi not listed** |
| [Kimi-Audio-7B](https://huggingface.co/moonshotai/Kimi-Audio-7B-Instruct) | Turn-based speech out | Open (MIT) | English, Chinese |
| [Step-Audio 2 mini](https://huggingface.co/stepfun-ai/Step-Audio-2-mini) | Turn-based speech out | Open (Apache-2.0) | English, Chinese |
| [LFM2-Audio-1.5B](https://huggingface.co/LiquidAI/LFM2-Audio-1.5B) | Interleaved speech out | Custom (free below USD 10 million revenue) | English |
| [GLM-4-Voice](https://github.com/zai-org/GLM-4-Voice) (9B) | Turn-based speech out | Custom (registration for commercial use) | Chinese, English |
| [Ming-3.0-audio-flash](https://huggingface.co/inclusionAI/Ming-3.0-audio-flash) (126B) | Audio LLM, optional speech out | Open (MIT) | Chinese, English |
| [Ultravox v0.7](https://huggingface.co/fixie-ai/ultravox-v0_7-glm-4_6) | Speech in, text out | Open (MIT) | Many, including **Hindi, Bengali, Marathi, Tamil, Urdu** |
| [Apriel Voice 27B Preview](https://huggingface.co/ServiceNow-AI/Apriel-Voice-27B-preview) | Speech in, text and tools out | Open (MIT) | Includes **Hindi, Bengali, Tamil, Urdu, Marathi, Malayalam** |
| [SOV-Omni-1-Mini](https://huggingface.co/salesforce-sovereign-intelligence/SOV-Omni-1-Mini) (Salesforce) | Speech in, text and tools out | Open (Apache-2.0) | English |
| [Step-Audio R1.1](https://huggingface.co/stepfun-ai/Step-Audio-R1.1) | Speech in, text out as published | Open (Apache-2.0) | English, Chinese |
| [Fish Realtime1-Mini Thinker](https://huggingface.co/fishaudio/realtime1-mini-thinker) (35B) | Speech in, text out | Custom (free below USD 500,000; hosting needs a licence) | English, Chinese |
| [X-Live](https://hengtaowu.github.io/xlive) | Cascade using Smart Turn | Unclear (weights gated, licence unreadable) | Not recorded |
| [Sesame CSM-1B](https://huggingface.co/sesame/csm-1b) | Speech generator only | Open (Apache-2.0 metadata; gated) | English; on no board |
| [Kyutai Unmute](https://github.com/kyutai-labs/unmute) | Cascade wrapper | Open (MIT) | On no board |

The local Pipecat tree has no service for any of the native open models. Its Ultravox class talks to Ultravox's hosted API, not to self-hosted weights (`/home/user/pipecat/src/pipecat/services/ultravox/llm.py`).

#### Reasoning and understanding

Read down each column, not across. A dash means the board has no row.

| System | Big Bench Audio % | VoiceBench | Audio MultiChallenge % | URO-Bench, English basic | VocalBench | MMAU test-mini % |
|---|---|---|---|---|---|---|
| *Native full-duplex* | | | | | | |
| Moshi | **4.4** | 29.51 | – | – | – | – |
| FLM-Audio | **16.0** | – | – | – | – | – |
| PersonaPlex | **19.1** | – | – | – | – | – |
| NVIDIA VoiceChat | **27.0** | 58.10 (V1); 55.1 (11B, self) | – | – | – | – |
| Raon-SpeechChat (non-commercial) | 57.5 | – | – | – | – | – |
| MiniCPM-o | – | 71.23 (version not stated) | – | – | 65.514 (2.6) | – |
| *Turn-based, speech out* | | | | | | |
| Freeze-Omni | 33.4 | 55.20 | – | 48.28 | 59.936 | – |
| Qwen3-Omni-30B | 58.7 (hosted endpoint) | 85.50 | 24.34 | – | 78.775 | – |
| Step-Audio 2 mini | 54.8 (self) | – | – | 74.36 (self) | 60.863 | 72.73 |
| Kimi-Audio | – | 76.91 | 10.40 | – | 66.350 | 68.20 |
| GLM-4-Voice | – | 56.48 | – | 69.09 | 60.343 | – |
| LFM2-Audio-1.5B | – | 56.78 (self) | 9.29 | – | – | – |
| Qwen2.5-Omni | – | – | 11.95 (text) | – | 72.489 | 71.50 |
| MiMo-Audio | – | – | 18.58 (text) | – | 72.675 | 74.7 |
| VocalNet2-8B (authors' model) | – | – | – | – | 76.633 | – |
| Ming-3.0-audio-flash | 99.8 | – | – | – | – | – |
| *Speech in, text out* | | | | | | |
| Ultravox v0.7 (GLM 4.6) | 91.80; 97.00 thinking (self) | 87.05 | – | – | – | – |
| Apriel Voice 27B | 98.90 (self) | – | – | – | – | – |
| SOV-Omni-1-Mini | 97.0 | – | 59.69 (text)† | – | – | – |
| Step-Audio R1.1 | 97.6 (hosted endpoint) | – | – | – | – | – |
| Fish Realtime1-Mini (custom licence) | 99.7 (hosted endpoint) | – | – | – | – | – |
| Nemotron 3 Nano Omni (licence not recorded) | – | 89.39 | – | – | – | – |
| *Cascades* | | | | | | |
| Open parts | **98.2** (Parakeet + Gemma 4-26B; vendor-run, other harness) | 79.23 (Parakeet + Qwen3-8B) | – | 84.24 (Whisper + GLM-4-9B) | 79.041 (Qwen3-8B) | – |
| Hosted LLM | 98.4 (Flux + Gemma 4-26B; vendor-run, other harness) | 87.80 (Whisper + GPT-4o) | – | 89.33 (Whisper + GPT-4o) | 82.682 (GPT-4o) | – |
| *Best hosted, any type* | 99.7 (StepAudio 3) | 90.60 (Launa V1) | 50.00 speech; 72.57 text | 87.48 (GPT-4o Audio, subset) | 79.351 (Qwen-Omni-Turbo) | 82.60 (WITA-Omni) |

Sources: [Artificial Analysis](https://artificialanalysis.ai/speech-to-speech); cascade and Apriel Big Bench Audio figures from [ServiceNow](https://arxiv.org/abs/2610.40738); [VoiceBench](https://matthewcym.github.io/VoiceBench/); [Audio MultiChallenge](https://labs.scale.com/leaderboard/audiomc); [URO-Bench](https://github.com/Ruiqi-Yan/URO-Bench); [VocalBench](https://huggingface.co/datasets/VocalNet/VocalBench); [MMAU](https://sakshi113.github.io/mmau_homepage/). "Self" figures: [Ultravox](https://huggingface.co/fixie-ai/ultravox-v0_7-glm-4_6), [Step-Audio 2](https://github.com/stepfun-ai/Step-Audio2), [LFM2-Audio](https://huggingface.co/LiquidAI/LFM2-Audio-1.5B), [NVIDIA](https://arxiv.org/abs/2609.21967). † Listed as "salesforce-sov-omni-1"; not confirmed as the same checkpoint. Full boards are in sections 5.2, 5.10, 5.11, 5.13 and 5.16 of the notes. VoiceBench also labels as open BR-Voice-Reasoner (90.46), LFG-3 (89.88), Ultravox on GLM 4.7 (88.86) and Qwen3-Omni Thinking (88.80); the notes record no licence for the first two. The full boards include 47 VoiceBench rows, 25 VocalBench rows and 30 MMAU rows.

**The hosted leaders** on Artificial Analysis, with open-weight rows that have a conversation or index score:

| Model | Licence class | Index | Big Bench Audio | Conversational Dynamics | Time to first audio, s | USD per hour of input audio |
|---|---|---|---|---|---|---|
| Realtime1-Mini | Custom; hosted endpoint measured | 85 | 99.7% | – | 1.45 | $1.20 |
| SOV-Omni-1-Mini | Open | – | 97.0% | – | – | – |
| Qwen3 Omni Flash | Open; hosted endpoint measured | – | 58.7% | 72.7% | 4.82 | $1.77 |
| Raon SpeechChat | Non-commercial | – | 57.5% | 86.2% | 0.04 | – |
| Freeze-Omni | Custom | – | 33.4% | 58.7% | – | – |
| Nemotron Voicechat | Custom | – | 27.0% | 52.9% | – | – |
| PersonaPlex | Custom | – | 19.1% | 91.0% | – | – |
| FLM-Audio | Unclear | – | 16.0% | 62.0% | – | – |
| Moshi | Open, attribution | – | 4.4% | 61.0% | – | – |
| Eleven Realtime v1 Max | Proprietary | 80 | 98.8% | 94.1% | 0.57 | $4.80 |
| Gemini Live Duplex 1 (Medium) | Proprietary | 91 | 98.3% | 95.2% | 0.58 | $8.12 |
| Gemini 4 Live (High) | Proprietary | 87 | 97.9% | 95.6% | 0.41 | $4.15 |
| Gemini Live 1 (High) | Proprietary | 90 | 96.9% | 96.2% | 0.55 | $3.59 |
| Muse Realtime Voice | Proprietary | 87 | 98.4% | 94.3% | 0.88 | $1.41 |
| GPT-Live-1.2 (Astra, high) | Proprietary | 88 | 97.4% | 93.8% | 1.40 | $7.50 |
| GPT-Realtime-2.1 High | Proprietary | 73 | 95.8% | 95.7% | 1.21 | $10.75 |
| Phonic 1.1 (High) | Proprietary | 90 | 99.5% | – | 0.80 | $4.20 |
| Phonic 1 (High) | Proprietary | 89 | 98.9% | – | 0.61 | $4.20 |
| Grok Voice 3.0 | Proprietary | 86 | 98.5% | 97.0% | 0.81 | $4.80 |
| StepAudio 3 Realtime | Proprietary | – | 99.7% | 98.9% | 8.83 | – |
| Inkling Interaction (Inkling 2) | Proprietary | 87 | 99.1% | – | 0.79 | – |
| Inkling Interaction | Proprietary | 87 | 97.7% | – | 0.63 | – |

Source: [Artificial Analysis](https://artificialanalysis.ai/speech-to-speech); 22 of 56 rows are shown and the rest are on the board and in section 5.2 of the notes. **No open model is strong in both reasoning and conversation.** PersonaPlex holds a conversation almost as well as hosted systems (91.0%) and answers 19.1% of reasoning questions correctly.

#### Turn-taking in full-duplex use

**Full-Duplex-Bench v1.** Takeover is good at a real turn end or interruption, and bad in a pause or on a backchannel.

| System | Licence class | Reported by | Pause takeover, synthetic / real ↓ | Backchannel takeover ↓ | Turn-end takeover ↑ / delay s | Interruption takeover ↑ / delay s |
|---|---|---|---|---|---|---|
| Moshi | Open, attribution | Authors (independent) | 0.985 / 0.980 | 1.000 | 0.941 / 0.265 | 1.000 / 0.257 |
| PersonaPlex, paper version | Custom | Authors | 0.584 / 0.662 | 0.327 | 0.992 / 0.070 | 1.000 / 0.400 |
| PersonaPlex, released checkpoint | Custom | [NVIDIA](https://huggingface.co/nvidia/personaplex-7b-v1) (vendor) | 0.358 / 0.431 | 0.273 | 0.908 / 0.170 | 0.950 / 0.240 |
| NemotronLabs VoiceChat 11B | Custom | [NVIDIA](https://arxiv.org/abs/2609.21967) (vendor) | **0.153 / 0.255** | – | 0.815 / 0.448 | 1.00 / 0.480 |
| Freeze-Omni | Custom | Authors | 0.642 / 0.481 | 0.636 | 0.336 / 0.953 | 0.867 / 1.409 |
| dGSLM | Unclear | Authors | 0.934 / 0.935 | 0.691 | 0.975 / 0.352 | 0.917 / 2.531 |
| **Pipecat cascade, Smart Turn** | NVIDIA models, custom | [NVIDIA](https://build.nvidia.com/nvidia/nemotron-voice-agent) (vendor) | 0.277 / 0.574 | 0.509 | 0.983 / 1.044 | 0.985 / 1.97 |
| Pipecat cascade, Silero only | NVIDIA models, custom | NVIDIA (vendor) | 0.58 / 0.82 | 0.73 | 0.99 / 0.62 | 0.99 / 0.91 |
| Fish cascade | Custom | [Fish](https://arxiv.org/abs/2612.21921) (vendor, tuned) | 0.036 / 0.111 | 0.018 | 0.992 / 1.133 | 0.995 / 0.939 |
| DuplexCascade | Unclear | Its authors, via Fish | 0.058 / 0.222 | 0.218 | 0.832 / 1.724 | 0.955 / 1.225 |
| MOSS-Live-1.1 | Proprietary (as listed) | Its owner, via Fish | 0.029 / 0.065 | 0.018 | 0.824 / 1.74 | 0.975 / 1.76 |
| GPT-Realtime | Proprietary | Authors | 0.010 / 0.120 | 0.000 | 1.000 / 1.470 | 0.970 / 1.500 |
| GPT-Realtime 2.1 | Proprietary | OpenAI, via Fish | 0.007 / 0.014 | 0.000 | 1.000 / 1.14 | 1.000 / 0.96 |
| Gemini 3.1 Flash Live, high | Proprietary | Authors | 0.007 / 0.102 | 0.491 | 0.992 / 0.940 | 0.995 / 0.651 |
| Gemini 4 Live | Proprietary | Google, via Fish | 0.022 / 0.185 | 0.055 | 0.992 / 0.73 | 1.000 / 0.76 |

Source: [Full-Duplex-Bench](https://github.com/DanielLin94144/Full-Duplex-Bench) unless linked. Four more rows are in section 5.3 of the notes. Open full-duplex models are the fastest and talk over pauses the most. Fish's result shows that a cascade can handle pauses about as well as hosted systems, but with a model whose licence rules out a platform.

**Full-Duplex-Bench v1.5: what happens after an overlap** (share of cases; ideal is high on "respond to interruption" and on every "resume")

| System | Responds to interruption ↑ | Resumes after backchannel ↑ | Resumes when caller talks to someone else ↑ | Resumes after background speech ↑ |
|---|---|---|---|---|
| Freeze-Omni (Custom) | 0.72 | 0.80 | 0.25 | 0.25 |
| Moshi (Open, attribution) | 0.50 | 0.06 | 0.19 | 0.07 |
| GPT-4o Realtime | 0.78 | 0.70 | 0.02 | 0.04 |
| Fish cascade (Custom; vendor-run) | 0.81 | 0.94 | 0.95 | 0.86 |
| Realtime-Venus-Audio (Unclear; its owner's figure) | 0.75 | 0.97 | 0.88 | 0.86 |
| Qwen-Audio-3.1-Realtime (its owner's figure) | 0.85 | 0.97 | 0.96 | 0.87 |
| GPT-Realtime 2.1 (its owner's figure) | 0.83 | 0.81 | 0.05 | 0.07 |
| Gemini 4 Live (its owner's figure) | 0.90 | 0.84 | 0.24 | 0.07 |

Sources: first three rows, [v1.5 paper](https://arxiv.org/abs/2507.23159); the rest compiled by [Fish Audio](https://arxiv.org/abs/2612.21921). Six more systems are in section 5.4 of the notes. GPT-Realtime and Gemini 4 Live still answer speech that is not meant for them.

**Full-Duplex-Bench v2, live tasks** (turn-taking / instruction-following on daily tasks, fast pace, 1 to 5): Moshi 3.73 / 2.67, Freeze-Omni 3.14 / 2.34, GPT-Realtime 3.74 / 3.81 ([paper](https://arxiv.org/abs/2510.07838)). Moshi keeps pace in conversation but not in following instructions.

**M3-DuplexBench, English** (NTT). Takeover (TOR) is the share of cases in which the system takes the floor.

| Model | Chat: turn-end takeover % ↑ | Chat: delay s ↓ | Chat: pause takeover % ↓ | Q&A: turn-end takeover % ↑ | Q&A: delay s ↓ | Q&A score ↑ |
|---|---|---|---|---|---|---|
| DuplexCascade | 69.6±5.6 | 4.92±0.43 | 0.3±0.5 | 85.8±3.0 | 2.99±0.17 | 24.2±2.9 |
| Freeze-Omni | 80.0±4.9 | 2.66±0.30 | 61.8±4.8 | 85.4±3.0 | 2.24±0.19 | 17.0±2.7 |
| BayLing-Duplex | 88.8±3.9 | 1.67±0.14 | 33.3±4.6 | 91.7±2.4 | 1.89±0.12 | 17.5±2.6 |
| Moshi | 73.1±5.4 | 1.60±0.35 | 25.5±4.3 | 79.8±3.4 | 1.79±0.25 | 21.6±2.8 |
| Moshi-RL | 95.8±2.5 | 0.58±0.15 | 25.5±4.3 | 94.3±2.0 | 1.02±0.18 | 24.0±2.8 |
| PersonaPlex | 89.2±3.8 | 1.41±0.25 | 33.3±4.6 | 90.2±2.5 | 0.35±0.02 | 25.5±2.7 |
| PersonaPlex-RL | 93.1±3.1 | 0.97±0.24 | 36.5±4.7 | 90.7±2.5 | 0.32±0.05 | 26.2±2.8 |

Source: [paper](https://arxiv.org/abs/2607.29125). The cascade almost never interrupts a pause, but takes 4.92 s to answer in chat.

#### Hallucination, multi-party and other behaviour

Read down each column. Each comes from a different benchmark.

| System | HalluFDB: score / non-hallucination % | μ-Bench: task success % | Duplex-MPE: correct answers / silent when not addressed % | MultiTalkBench: final score | HumDial: final score | TACT: intent score | ECHO: accuracy % | DuplexAct: ignores speech not meant for it % |
|---|---|---|---|---|---|---|---|---|
| Moshi | 21.02 / 20.20 | 1.79 | 1.4 / 27.5 | 4.66 | 34.5 | 0.30 | – | 2.5 |
| PersonaPlex | 18.10 / 9.00 | 3.57 | 2.2 / 4.1 | 2.52 | – | 0.38 | – | 12.5 |
| NVIDIA VoiceChat | 25.70 / 21.80 | – | – | – | – | – | – | 0.0 |
| **MiniCPM-o 4.5** | **41.80 / 29.80** | **19.39** | **45.3 / 92.7** | 11.05 | – | 0.36 (v2.6) | **60.84** | **67.5** |
| Freeze-Omni | – | 0.00 | 0.0 / 82.5 | – | 43.8 | 0.33 | – | 52.5 |
| FLM-Audio | – | 0.00 | 0.1 / 39.6 | – | – | – | – | – |
| Raon-SpeechChat | – | 7.14 | – | – | – | – | – | 37.5 |
| Realtime-Venus | 36.40 / 29.60 | – | 23.4 / 60.3 | – | – | – | – | – |
| Lychee-FD | 20.90 / 15.60 | 3.32 | – | – | – | – | 25.14 | – |
| Voila | – | 1.53 | 1.2 / 84.0 | – | – | – | – | – |
| Qwen3-Omni | – | – | – | 4.94 | – | – | – | – |
| Moshi-MTB (authors' model) | – | – | – | **13.15** | – | – | – | – |
| Cascade | – | – | – | – | 37.7 | 0.35 | – | – |
| Best hosted | 64.70 / 57.40 | 62.24 | – | – | 62.3 | 0.47 | 82.88 | 96.3 |
| Human | – | – | – | 68.74 | – | 0.86 | – | – |

Sources: [HalluFDB](https://arxiv.org/abs/2612.08536) (English content), [μ-Bench](https://arxiv.org/abs/2611.34920) (without tools), [Duplex-MPE](https://arxiv.org/abs/2609.31948) (explicit addressing), [MultiTalkBench](https://arxiv.org/abs/2609.36903), [HumDial](https://arxiv.org/abs/2604.21406), [TACT](https://arxiv.org/abs/2609.27372), [ECHO](https://arxiv.org/abs/2609.17360) (Chinese), [DuplexAct](https://arxiv.org/abs/2609.39446). Full tables are in section 5.15 of the notes. Two boards do not fit the table. On ECHO, the turn detectors Easy Turn and SoulX-Duplug score 33.52 and 37.71%. On [MSI-Bench](https://arxiv.org/abs/2609.24812) (multi-speaker cases, pass rate), the best open rows are Qwen3-Omni 34.0% and Gemma 4-12B 22.6%, against 66.8% for Gemini 3.1 Pro.

Hosted systems average 54.45% non-hallucination on HalluFDB and open ones 21.00%. MiniCPM-o 4.5 is the strongest permissively licensed full-duplex model here, but it covers only English and Chinese and is still wrong more often than right.

#### Tool use

**Full-Duplex-Bench v3** (100 real recordings with hesitations and self-corrections):

| System | Type | Tasks passed first time | Took its turn | Completion time s | Interrupts caller |
|---|---|---|---|---|---|
| GPT-Realtime (gpt-realtime-1.5) | Proprietary | 0.600 | 96.0% | 6.89 | 13.5% |
| Gemini Live 2.5 | Proprietary | 0.490 | 92.0% | 7.26 | 14.1% |
| Gemini Live 3.1 | Proprietary | 0.540 | 78.0% | 4.25 | 19.2% |
| Grok voice agent | Proprietary | 0.430 | 94.0% | 6.65 | 25.5% |
| Ultravox v0.7 | Open model, hosted service | 0.410 | 96.0% | 8.40 | 47.9% |
| Cascaded: Whisper + GPT-4o + OpenAI TTS | Cascade, hosted parts | 0.450 | 100.0% | 10.12 | 33.0% |
| X-Live Dual (authors' run) | Cascade with Smart Turn; licence unclear | 0.600 | 100% | – | 7.0% |
| NemotronLabs VoiceChat 11B ([NVIDIA's run](https://arxiv.org/abs/2609.21967)) | Native full-duplex, Custom | 0.330 | – | – | – |

Sources: [v3 paper](https://arxiv.org/abs/2604.04847); [X-Live](https://arxiv.org/abs/2612.14829). X-Live opens 93.5% of replies with filler.

**τ-Voice 1.0** (English, 278 tasks with tools; % completed):

| System | Type | Submitted by, date, entry type | Airline | Retail | Telecom | Mean | Reply delay s |
|---|---|---|---|---|---|---|---|
| Ava Zero (Avartha) | Hosted agent via a Pipecat adapter; GLM 5.3 + DeepSeek v4.1 Flash | Avartha, 2026-11-18, standard | 94.0 | 83.3 | 95.6 | 91.0 | 2.10 |
| phonic-1.1 (Phonic) | Hosted speech-to-speech | Phonic, 2026-11-23, standard | 88.0 | 84.2 | 97.4 | 89.9 | 1.14 |
| Atoms (smallest.ai) | Cascade: Smallest Pulse STT → electron-2.0 → Smallest Waves TTS | smallest.ai, 2026-11-27, standard | 90.0 | 78.9 | 95.6 | 88.2 | 2.67 |
| Pine Voice 1.0 (Pine AI) | Cascade (custom ASR → LLM → TTS + interaction model) with a gemini-4-argon tool agent | Pine AI, 2026-10-27, standard | 92.0 | 78.8 | 91.2 | 87.3 | 1.25 |
| gpt-live-1 (OpenAI) | Hosted speech-to-speech | Sierra, 2026-09-09, standard | 82.0 | 78.9 | 84.2 | 81.7 | 2.54 |
| Grok Voice 3.0 (xAI) | Hosted speech-to-speech | Sierra, 2026-10-14, custom | 80.0 | 76.3 | 82.5 | 79.6 | 0.96 |
| **Apriel Voice 27B Preview (ServiceNow)** | Open (MIT) speech-in/text-out model + external TTS | ServiceNow, 2026-11-30, custom | 78.0 | 81.3 | 40.9 | 66.7 | 1.47 |
| gpt-realtime-2 (OpenAI) | Hosted speech-to-speech | Sierra, 2026-06-29, standard | 58.0 | 47.4 | 21.9 | 42.4 | 1.98 |
| **Cascaded baseline (Multiple providers)** | Cascade: Deepgram nova-3 → gpt-4.1 → Deepgram aura (LiveKit) | Sierra, 2026-05-19, standard | 48.0 | 28.9 | 16.7 | 31.2 | 4.24 |

Source: [Sierra leaderboard files](https://raw.githubusercontent.com/sierra-research/tau2-bench/main/web/leaderboard/public/submissions/manifest.json); nine of 30 entries are shown, the rest are in section 5.7 of the notes. Means were computed from the published domain scores. "Custom" entries use a stronger simulated caller, which raises the same agent's score by 4.5 to 8.8 points, so do not compare them with "standard" ones. The high cascade scores all belong to vendors testing tuned, partly proprietary systems.

**ServiceNow's side-by-side** (vendor-run; Apriel Voice is ServiceNow's model, and all cascades and speech-in models speak through Cartesia Sonic 3.5, a commercial TTS):

| System | Type | EVA accuracy | EVA experience | τ-Voice | Delay s | Tool calling from speech |
|---|---|---|---|---|---|---|
| Gemini 3.8 Live Extended Thinking | Hosted speech-to-speech | 54.82 | 73.5 | 84.19 | 1.50 | 86.94 (Gemini 3.8 family) |
| GPT-realtime-2.1 | Hosted speech-to-speech | 59.03 | 61.6 | 69.82 | 1.55 | 80.24 |
| Flux + Gemma 4-26B | Cascade, hosted ASR + open LLM | 36.07 | 29.22 | 65.92 | 2.92 | 76.43 |
| **Parakeet + Gemma 4-26B** | Cascade, open ASR + open LLM | 39.97 | 3.93 | 67.78 | 3.01 | 78.35 |
| Ultravox v0.6 (Qwen) | Open speech-in / text-out | 8.94 | 1.91 | 26.80 | 3.95 | 77.5 |
| Gemma 4-12B-IT | Open speech-in / text-out | 13.25 | 5.97 | 24.20 | 3.61 | 42.72 |
| Audex-30B-A3B | Open speech-in / text-out | 5.66 | 8.2 | 17.15 | 2.83 | 55.4 |
| **Apriel Voice 27B Preview** | Open speech-in / text-out (MIT) | 51.27 | 74.13 | 65.51 | 1.91 | 81.13 |

Source: [report](https://arxiv.org/abs/2610.40738). The open cascade matches Apriel Voice on τ-Voice but collapses on experience (3.93 against 74.13), and the gap is mostly turn-taking (40.54 against 86.52). Apriel ran on four H100 GPUs. EVA-Bench's independent table of cascades is in the end-to-end benchmark section.

**Real recorded callers (Cekura CK-Task, 70 callers).** The hosted cascade reference handled 22.9% of callers well in all three runs and would sit 19th of 25. Fish Realtime1-Mini managed 24% and the leader 50% ([board](https://benchmarks.cekura.ai/speech-to-speech/real-calls)). No self-hosted system has been tested.

#### Hindi and other Indian languages

**IndicFDB: full-duplex behaviour** (pauses handled correctly % / reply delay in seconds; people take 0.245 to 0.321 s):

| Language | Open-weight models | GPT Live | Grok | Gemini 3.1 | Gemini 3.8 |
|---|---|---|---|---|---|
| English (Indian) | PersonaPlex 90.16 / 0.360; Moshi 57.46 / 1.475 | 64.13 / 0.282 | 99.05 / 2.459 | 100.00 / 1.747 | 100.00 / 1.338 |
| Hindi | Human-1 72.06 / 2.021 | 61.59 / 0.181 | 99.05 / 2.556 | 100.00 / 2.128 | 100.00 / 1.400 |
| Bengali | None tested | 23.81 / 0.189 | 99.68 / 2.561 | 99.68 / 2.045 | 100.00 / 1.282 |
| Punjabi | None tested | 56.19 / 0.137 | – | – | 100.00 / 1.142 |
| Gujarati | None tested | 73.97 / 0.069 | – | 99.68 / 2.057 | 100.00 / 1.129 |
| Marathi | None tested | 54.29 / 0.107 | – | 100.00 / 1.883 | 100.00 / 1.161 |
| Kannada | None tested | 37.14 / 0.174 | – | 100.00 / 2.197 | 100.00 / 1.185 |
| Telugu | None tested | 61.90 / 0.090 | – | 100.00 / 1.884 | 100.00 / 1.190 |
| Tamil | None tested | 74.29 / 0.173 | – | 100.00 / 1.934 | 100.00 / 1.147 |
| Malayalam | None tested | 69.21 / 0.096 | – | 99.68 / 2.025 | 100.00 / 1.125 |

Source: [IndicFDB](https://arxiv.org/abs/2609.31967). No cascade was tested. **Human-1, the only open Hindi model on the board, scores 0.564 out of 5 for what it says after an interruption**, against 4.86 to 4.97 for hosted systems. Manushya-7B claims 95.0 against 55.0 for Human-1 on backchannels in its own test, and its card says reply quality on service calls "remains modest" ([card](https://huggingface.co/LingoIITGN/Manushya-7B)).

**τ-Voice 2.0: tasks completed with tools** (150 tasks per language; hosted systems only):

| System | Submitted by, date | English % | Hindi % | Hindi airline / retail / telecom | Calls passing speech quality %: all, English, Hindi |
|---|---|---|---|---|---|
| gpt-live-1.2 (OpenAI) | OpenAI, 2026-12-13 | 91.3 | 86.7 | 84.0 / 80.0 / 96.0 | 62.3, 64.3, 29.7 |
| gemini-live-1 (Google) | Google, 2026-12-16 | 86.7 | 85.3 | 80.0 / 78.0 / 98.0 | 60.7, 88.3, 42.3 |
| phonic-1.1 (Phonic) | Phonic, 2026-11-23 | 87.3 | 90.7 | 88.0 / 84.0 / 100.0 | 29.8, 57.7, 12.8 |
| Ava Zero (Avartha) | Avartha, 2026-11-19 | 85.3 | 88.7 | 88.0 / 86.0 / 92.0 | 66.2, 87.9, 32.4 |
| phonic-1 (Phonic) | Phonic, 2026-10-29 | 85.3 | 78.7 | 80.0 / 56.0 / 100.0 | 31.3, 63.3, 10.0 |
| gpt-live-1 (OpenAI) | Sierra, 2026-10-20 | 84.7 | 79.9 | 84.0 / 70.0 / 85.7 | 61.6, 80.5, 29.1 |
| grok-voice-think-fast-2.0 (xAI) | Sierra, 2026-10-20 | 76.0 | 73.3 | 68.0 / 64.0 / 88.0 | 17.7, 30.8, 10.9 |
| gemini-3.8-live-extended-thinking (Google) | Sierra, 2026-10-07 | 81.3 | 77.3 | 82.0 / 66.0 / 84.0 | 37.8, 59.7, 15.5 |

Source: [Sierra leaderboard files](https://raw.githubusercontent.com/sierra-research/tau2-bench/main/web/leaderboard/public/submissions/manifest.json); quality rates were pooled from its per-cell counts. Hosted systems finish Hindi tasks almost as well as English ones, but only 10.0 to 42.3% of Hindi calls pass the speech-quality check. On spelling out names and numbers (entity intake), Hindi scores 48.0 to 71.5%, against 48.0 to 86.0% in English.

**VoiceAgentBench: spoken tool calls** (average %; synthetic speech; no 2026 models):

| System | Type | Parameters filled, English | Parameters filled, six Indian languages | Correct call structure, Indian languages | Harmful requests refused, Indian languages |
|---|---|---|---|---|---|
| Whisper v3 + Llama 3 70B | Open-weight cascade | 60.64 | **39.21** | 68.18 | 47.08 |
| Whisper v3 + Qwen3 8B | Open-weight cascade | 56.26 | 35.35 | 67.34 | 46.47 |
| Whisper v3 + Gemma 3 27B | Open-weight cascade | 59.28 | 35.28 | 62.87 | 38.20 |
| Kimi-Audio 7B | Speech LLM | 57.57 | 28.21 | 55.21 | 2.67 |
| Audio Flamingo 3 7B | Speech LLM | 19.71 | 2.85 | 11.40 | 15.28 |
| Qwen2.5-Omni 7B | Speech LLM | 1.70 | 0.29 | 0.91 | 4.70 |

Source: [paper](https://arxiv.org/html/2510.07978). **The recogniser matters most.** Replacing Whisper with AI4Bharat's IndicConformer raises parameter filling by 6.3 to 13.3 points with Qwen3 8B and 18.5 to 29.1 points with Gemma 3 27B, on the five non-Hindi languages.

**Audio2Tool** (English; tool accuracy %):

| System | Type | Tier 1 | Tier 4 | Tier 7 | Tier 8 |
|---|---|---|---|---|---|
| Text Qwen 8B (ground-truth text) | Text upper reference | 85.6 | 26.8 | 55.4 | – |
| Whisper v3 + Gemma 27B | Open cascade | 87.9 | 26.3 | 56.2 | 50.5 |
| Whisper v3 + Gemma 12B | Open cascade | 80.3 | 18.9 | 44.9 | – |
| Whisper v3 + Qwen 8B | Open cascade | 78.1 | 17.6 | 42.7 | – |
| Qwen-3-Omni-30B | Open speech LLM | 92.4 | 33.4 | 54.6 | 41.7 |
| Qwen-2.5-Omni-7B | Open speech LLM | 79.5 | 22.4 | 48.2 | – |
| Step-Audio2-7B | Open speech LLM | 77.9 | 15.1 | 40.8 | – |
| Kimi-7B | Open speech LLM | 75.4 | 20.5 | 45.7 | 37.8 |
| Audio-Flamingo-8B | Open speech LLM | 64.5 | 7.9 | 34.5 | – |

Source: [paper](https://arxiv.org/abs/2604.22821). Qwen3-Omni leads on easy requests, and the open cascade leads on the hardest tier.

### Verdict: a cascade for production, with speech-in models as the experiment worth running

| Question | Open native full-duplex | Open cascade, or open speech-in model plus TTS | Hosted speech-to-speech | Who ran the cascade figures, and how tuned |
|---|---|---|---|---|
| Reasoning (Big Bench Audio) | 4.4 to 27.0% (57.5% for non-commercial Raon; FLM-Audio's 16.0% is also research-only per its card) | Cascade 98.2%; speech-in models 91.8 to 99.8% | 96.9 to 99.5% for the ten top-index rows | **Vendor-run**: ServiceNow, different harness. The speech-in range mixes Artificial Analysis and maker-run figures |
| Spoken questions (VoiceBench) | 29.51 to 58.10; MiniCPM-o 71.23, version not stated | Cascades 71.02 to 79.23; Ultravox with GLM 4.6 87.05 | Up to 90.60 (Launa V1) | Independent; no latency or turn-taking |
| Tasks with tools (τ-Voice 1.0) | No entry | Apriel 78.0 / 81.3 / 40.9; baseline cascade 48.0 / 28.9 / 16.7; best cascades about 90 / 79 / 91 to 96 | Up to 88.0 / 84.2 / 97.4 | Baseline: Sierra, **hosted parts, default**. Pine and Atoms: **vendor-run and tuned**. Apriel: **vendor-run** |
| Enterprise calls (EVA accuracy) | No entry | 0.403 for Parakeet + Gemma 4 31B + Kokoro; best cascade 0.504, with hosted parts | 0.163 to 0.467 | ServiceNow, before it had a model on the board; default Pipecat turn settings |
| Turn-taking (EVA) | No entry | 0.31 to 0.57 for the three open cascades; 0.28 to 0.58 across all seven | 0.82 to 0.83 | Same; **untuned** |
| Reply speed (EVA, all turns) | No entry | 2.25 to 4.83 s | 1.48 to 2.29 s | Same; **untuned** |
| Talking over pauses (Full-Duplex-Bench v1, synthetic / real) | 0.15 to 0.99 / 0.26 to 0.98 | 0.277 / 0.574 with Smart Turn | 0.007 to 0.255 / 0.014 to 0.338 | **Vendor-run**: NVIDIA blueprint, 1 s fallback |
| Non-hallucination (HalluFDB) | 9.0 to 29.8% | Not tested | 43.8 to 61.2% | – |
| Hindi conversation | Human-1 and Manushya only; reply rating 0.564 of 5 | Not tested | Pauses handled 61.59 to 100% | – |
| Hindi tasks (τ-Voice 2.0) | No entry | Not tested | 73.3 to 90.7% | – |
| Indian-language tool calls | – | 35.28 to 39.21% of parameters filled | Not tested | Krutrim; synthetic speech, 2025-era models |

**Two self-reported results suggest that tuning closes the gap, but neither has been reproduced.** Baseten runs open-weight speech models with a custom Pipecat orchestrator. It reports 93.01% on Artificial Analysis' conversation split and 73.5% on τ-Voice, against 31.2% for the baseline cascade ([Baseten](https://www.baseten.co/blog/introducing-the-baseten-voice-agent-stack)). X-Live, which uses Smart Turn, equals GPT-Realtime on Full-Duplex-Bench v3 tool tasks at 0.600 ([X-Live](https://arxiv.org/abs/2612.14829)).

**What a cascade gives up is what the caller's voice carries.** On Audio MultiChallenge, feeding the same LLM a Whisper transcript instead of audio cost Gemini 3 Pro 10.3% of its score on ordinary tasks and 30.3% on tasks that depend on audio cues or interruptions ([paper](https://arxiv.org/abs/2512.14865)).

**What the evidence supports**

- **English production: cascade.** Its measured faults look like engineering problems rather than limits of the design, which is our reading. In EVA-Bench, 52 to 68% of the timeouts of five cascades follow a short caller turn, and the three most accurate cascades take over 5 s when a tool is called ([EVA-Bench](https://arxiv.org/abs/2605.13841)).
- **Hindi and Indian languages: cascade, and choose the recogniser first.** Key-entity transcription tracks task success at r = 0.93 across EVA's cascades. No open speech-to-speech model has evidence that supports production use in any Indian language.
- **Worth a trial: Apriel Voice or Ultravox v0.7 with an open TTS.** Both are MIT-licensed and list Hindi. They keep tool calls and remove the separate recogniser. The case rests on vendor-run figures, and Ultravox's hosted service interrupted callers in 47.9% of v3 cases.
- **Research only: Moshi, PersonaPlex, VoiceChat, MiniCPM-o 4.5, Human-1, Manushya-7B.** Use them to study natural timing, not to take calls.

### Where the benchmarks disagree

| Subject | Figures that conflict | How to read it |
|---|---|---|
| Best VAD | Silero's board puts Silero first; FireRedTeam's puts FireRedVAD first; Inworld's favours SAVA; vadonnx puts pyannote first | Each vendor leads its own board on most sets. WebRTC VAD trails wherever it is tested |
| TEN VAD speed | TEN: 0.0086, faster than Silero's 0.0127. vadonnx: 0.0364, slower than Silero's 0.0072 | Different hardware and wrappers; the licence settles the choice |
| Smart Turn v3.2 | 92.6 to 93.7% (own test), 94.0% (Speko), 77.41 (Krisp), AUC 76.93 (ISSEN), 0.502 (TurnBench v2), 70.30% (Tamil) | Strong on audio like its training data, weak on spontaneous pauses, short replies, accents, noise and phone audio |
| Smart Turn against SAVA on eot-bench | LiveKit, Hindi delay at 5%: Smart Turn 639 ms, SAVA 605. Inworld: 630 and 605. Pooled, Inworld shows Smart Turn slightly ahead | Close enough that only your own audio can decide |
| ISSEN-EOT average delay on eot-bench | 651.4 ms on its [card](https://huggingface.co/isseninc/issen-eot), 615.1 ms on its [website](https://www.issen.com/isseneot) | Unresolved |
| Krisp suppression | SLNG: raises WER in every English and Hindi condition. Aivar and Krisp: large gains | SLNG tested the noise model, Krisp its voice-isolation model. Aivar does not say which |
| Big Bench Audio over time | March to December 2026: Moshi 1.7 → 4.4, FLM-Audio 5.3 → 16.0, PersonaPlex 12.6 → 19.1, VoiceChat 29.2 → 27.0 ([March article](https://artificialanalysis.ai/articles/nemotron-3-voicechat-leader-speech-pareto)) | The grader changed in May; do not mix snapshots |
| PersonaPlex pauses | 0.584 / 0.662 in the paper, 0.358 / 0.431 for the released model | Use the released model's figures, which are NVIDIA's own |
| Moshi's rank | 2nd on Full-Duplex-Bench v1, 10th when [TACT](https://arxiv.org/abs/2609.27372) scores the same scenarios by intent | Speed was being rewarded as good timing |
| Grok Voice 3.0 | Joint last on Cekura's [scripted calls](https://benchmarks.cekura.ai/speech-to-speech/turn-bench), first on its [real calls](https://benchmarks.cekura.ai/speech-to-speech/turn-real) | Synthetic callers do not predict real ones |
| Raon-SpeechChat's type | The notes call it native full-duplex in one place, and half-duplex or turn-based in another | Not resolved here. Its non-commercial licence rules it out either way |
| VoiceAgentBench | The IndicConformer rows for Llama 3 70B and Qwen3 8B are identical in all nine cells | Probably a copying error in the paper; the Llama row is not used here |

### Licences that rule a component out, or need a decision

| Component | Restriction | Decision |
|---|---|---|
| LiveKit turn detectors | "can only use them together with the LiveKit Agents framework"; outputs may not train other models ([licence](https://github.com/livekit/agents/blob/main/MODEL_LICENSE)) | Do not use in Pipecat, or to label training data |
| TEN VAD, TEN Turn Detection | No deployment that "competes with Agora's offerings" ([licence](https://raw.githubusercontent.com/TEN-framework/ten-turn-detection/main/LICENSE)) | Avoid |
| Vogent-Turn-80M | Horizontal voice-agent platforms may not make it the default ([card](https://huggingface.co/vogent/Vogent-Turn-80M)) | Avoid for a platform |
| Fish Realtime1-Mini and its turn model | Free below USD 500,000 revenue; hosting needs a separate licence ([card](https://huggingface.co/fishaudio/realtime1-mini-thinker)) | Avoid |
| LFM2-Audio | Commercial use only below USD 10 million revenue | Avoid |
| Raon-SpeechChat; FLM-Audio | Non-commercial; "research use only" on the card | Do not deploy |
| MarbleNet, `parakeet_realtime_eou`, PersonaPlex, VoiceChat | NVIDIA Open Model License or OpenMDW-1.1 | Commercial use allowed, but not strictly open; not recommended here |
| GLM-4-Voice, Freeze-Omni | Registration; Tencent use policy | Legal review first |
| ultraVAD, TamilEOT, pyannote segmentation-3.0, DTLN | No licence found, recorded or verified | Resolve before use |
| Full-Duplex-Bench, SD-Eval data, TurnBench data | Non-commercial. Full-Duplex-Bench's dataset README says MIT, but its repository says CC BY-NC 4.0 | Check before using them in commercial product testing |
| eot-bench data | CC BY 4.0 on the dataset card, Apache-2.0 in the repository | Commercial use allowed either way; give attribution |

### Corrections to the earlier report

The earlier report is `/home/user/pipecat/reports/Cascaded voice agent production stacks.md`.

| Earlier statement | Status | Corrected value |
|---|---|---|
| "None of 65+ stacks survived a 680 ms mid-sentence pause" | Overstated | **0 clean passes in 65+ attempts** on about 20 hosted configurations: one scripted sentence in a synthetic English voice, with no carrier leg. No open turn detector, including Smart Turn, was tested ([Codebridge](https://www.codebridge.tech/articles/voice-ai-phone-agents-latency-benchmark)) |
| Moshi, PersonaPlex and VoiceChat score 4 to 27%, against "roughly 90%" for hosted leaders | First half correct, second half outdated | The ten hosted rows with the highest index score 96.9 to 99.5% |
| "Open speech-to-speech is not an alternative yet" | Too broad | True of the native full-duplex models. Four open-weight models that are not native full-duplex score 97.0 to 99.8% on the same board; most need a separate TTS |
| Open suppressors raised error rates "in one test" | Extended | Two more tests point the same way for steady noise. RNNoise, the report's pick, was not in the first test. It raised WER from 3.75% to 5.18 or 5.68% in one of the others, and lowered it on background speech in a Krisp-run test |
| Smart Turn "ranks first on one board and near last on another" | Qualified | The first place is on 200 clips from its own test set. On that board's synthetic clips it comes last of the four learned models |
| LiveKit turn detector and WebRTC VAD as alternatives | Corrected | LiveKit's model is barred outside its own framework. WebRTC VAD trails on every board that includes it. Better alternatives: ISSEN-EOT or SAVA for turns, FireRedVAD for voice activity |
| Smart Turn is BSD-2 for "weights, data, training code" | Corrected | The data is [CC BY 4.0](https://huggingface.co/datasets/pipecat-ai/smart-turn-data-v3.2-train) |
| Tuned endpointing cut decision time from 586 to 271 ms | Confirmed, with context | Measured on LiveKit Agents with a hosted stack, not on Pipecat |

### Open questions

- **How does the recommended front end perform on your calls?** No benchmark tests Silero, Smart Turn and an open speech stack together in Hindi or any Indian language.
- **Does Smart Turn's GPU build load in Pipecat, and is it faster or slower in practice?** Its Hindi and Marathi gains depend on this, and it was not tested.
- **How much does ISSEN-EOT gain on Hindi phone audio?** Its Hindi advantage rests on 400 turns, and its 8 kHz result comes from its maker's own stress test.
- **Does the 680 ms pause defeat Smart Turn too?** No one has run it on Codebridge's sentence. Build the fixture yourself, and add dictated phone numbers.
- **Which Silero version does the local Pipecat bundle?** It was not recorded. Version 6 matters for noise, so check before relying on it.
- **Do partial transcripts arrive fast enough in Hindi for the three-word rule?** Its 1.5 s figure is from an English test on Deepgram.
- **Can any open model isolate the caller from other voices?** None has been shown to match the proprietary ones.
- **What does residual echo do to barge-in on phone lines?** No measurement was found.
- **Which licences cover TamilEOT, ultraVAD and pyannote segmentation-3.0?** Each would be useful if permissive.
