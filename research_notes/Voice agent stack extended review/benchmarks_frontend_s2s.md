# Public benchmarks for the voice-agent audio front end (VAD, turn detection, interruption handling, noise suppression, echo cancellation) and for speech-to-speech / full-duplex models: results for open-source and open-weight systems, as of December 2026

Reading conventions used throughout this file:

- **Snapshot date.** Every source was read on **2026-12-25 (UTC)** unless a different "snapshot" or "published" date is given next to it. Where a page carries its own generation or publication date, that date is quoted as well.
- **Vendor-run vs independent.** "Vendor-run" means the organisation that ran the benchmark also ships (sells or promotes) one of the systems on it. "Independent" means academic or a benchmarking firm with no system on the board. Most front-end benchmarks are vendor-run; this is stated per benchmark and matters when two boards disagree.
- **Open vs open-weight.** "Open" = permissive licence (MIT, BSD, Apache-2.0) for the weights. "Open-weight, restricted" = weights downloadable but under a licence with field-of-use, revenue, framework or non-compete limits (flagged in bold where it occurs).
- **Numbers are copied, never interpolated.** A dash (–) means the source reports no value. Where a number could not be retrieved it is listed under Gaps.
- Arrows: ↑ higher is better, ↓ lower is better.

## 1. Voice activity detection (VAD): what published comparisons exist for Silero VAD (v5, v6.x), WebRTC VAD, TEN VAD, pyannote, NVIDIA MarbleNet, Picovoice Cobra and others, and what do they report (accuracy, datasets, latency, CPU cost, model size)?

### Takeaway

Every VAD maker's own benchmark ranks its own model first (Silero, TEN, FireRedVAD, Inworld SAVA, Picovoice Cobra, pyannoteAI), and the two small independent harnesses found (vadonnx, speech-swift) rank pyannote and MarbleNet at or above Silero on frame accuracy, with Silero v5/v6 always far above WebRTC VAD. No public VAD benchmark reports per-language results for any Indian language; the only Indic-adjacent evidence is one 102-language aggregate (FLEURS-VAD-102) and one diarization-challenge paper on Indian multilingual conversational data.

### Cited Findings

#### 1.1 Benchmark inventory

| Benchmark | Run by (sells a competing product?) | What it measures and how | Snapshot | Data / harness open? How to run |
|---|---|---|---|---|
| Silero VAD "Quality Metrics" wiki | Silero team — maker of Silero VAD (**vendor-run self-evaluation**) | ROC-AUC and accuracy on 31.25 ms segments at 16 kHz over AliMeeting, Earnings21, MSDWild, AISHELL-4, VoxConverse, LibriParty, a private speech set and a "multi-domain" validation set; whole-clip accuracy on noise-only ESC-50 and a private noise set. Real recordings. Multilingual by dataset (English, Chinese), no per-language split | Wiki read 2026-12-25; newest model row is v6 | Public datasets are named; private sets are not available. No one-command harness found. [Source](https://github.com/snakers4/silero-vad/wiki/Quality-Metrics) |
| FLEURS-VAD-102 | FireRedTeam (Xiaohongshu) — maker of FireRedVAD (**vendor-run**) | 9,443 files, 102 languages (FLEURS read speech); AUC-ROC, F1, false-alarm and miss rate; aggregate only | Model card read 2026-12-25 (paper arXiv 2603.10420) | Card says the test set is "coming soon" — not downloadable at snapshot. [Source](https://huggingface.co/FireRedTeam/FireRedVAD) |
| Inworld SAVA bench (VAD part) | Inworld — maker of SAVA (**vendor-run**) | Frame-level AUC and F1 vs Silero 6.2.1 on nine sets (TEN-VAD test, VoxConverse test and curated, AISHELL-4, AliMeeting, AVA-Speech, Earnings-21, LibriParty, MSDWild) plus ESC-50 false-trigger test | bench/README read 2026-12-25 | Code and weights Apache-2.0; bench scripts in repo. [Source](https://github.com/inworld-ai/sava/blob/main/bench/README.md) |
| Picovoice voice-activity-benchmark | Picovoice — sells Cobra VAD (**vendor-run**) | LibriSpeech test-clean mixed with DEMAND noise at 0 dB SNR; frame-level ROC (TPR at fixed FPR); real-time factor. Synthetic mixing, English | Docs page and repo read 2026-12-25; blog dated 2025-11-12 | Harness Apache-2.0: `python benchmark.py -h` in [the repo](https://github.com/Picovoice/voice-activity-benchmark) (Cobra needs a Picovoice AccessKey). [Docs](https://picovoice.ai/docs/benchmark/vad/) |
| TEN VAD test set | TEN / Agora — maker of TEN VAD (**vendor-run**) | Precision–recall curves vs Silero and WebRTC on a manually annotated set drawn from LibriSpeech, GigaSpeech and DNS Challenge; RTF and library size on five platforms | README read 2026-12-25 | Test set and plotting script in repo; results published as plots only. [Source](https://github.com/TEN-framework/ten-vad) |
| vadonnx VAD benchmark | TigreGotico (open-source project; **no product on the board — independent**) | 80 LibriSpeech dev-clean utterances mixed with ESC-50 noise at clean/20/15/10/5/0 dB (~585 s per condition, 10 ms frame grid): ROC-AUC, F1, detection error rate, RTF on 1 CPU thread; cross-check on VoxConverse dev (40 clips, 232 min, real conversational audio) | `dev` branch report read 2026-12-25 (report itself undated) | Harness and report in repo. [Source](https://github.com/TigreGotico/vadonnx/blob/dev/benchmark/results/REPORT.md) |
| speech-swift VAD benchmark | soniqo (open-source Swift speech library; **independent**) | VoxConverse; F1, false-alarm rate, miss rate, RTF on Apple M2 Max (MLX / CoreML ports) | Read 2026-12-25 via search excerpt | Repo docs. [Source](https://github.com/soniqo/speech-swift/blob/main/docs/benchmarks/vad-detection.md) |
| Bredin & Laurent, Interspeech 2021 | pyannote authors (**academic, authors of pyannote**) | False alarm / missed detection on AMI, DIHARD 3, VoxConverse | Paper dated 2021-07 | Paper. [Source](https://www.isca-archive.org/interspeech_2021/bredin21_interspeech.pdf) |
| pyannoteAI blog | pyannoteAI — sells Precision models (**vendor-run**) | VAD F1 on DIHARD at each system's best operating point | Published 2026-12-16 | Blog only. [Source](https://www.pyannote.ai/blog/tune-vad-crosstalk-speaker-diarization) |
| DISPLACE 2024 system paper | Academic challenge participants (**independent of VAD vendors**) | False alarm / miss / detection error rate of off-the-shelf VADs on the DISPLACE 2024 development set (19.75 h) | Interspeech 2024 | Paper. [Source](https://www.isca-archive.org/interspeech_2024/pirlogeanu24_interspeech.pdf) |
| NVIDIA MarbleNet model card | NVIDIA (**vendor self-report**) | ROC-AUC per dataset | Card read 2026-12-25 | NeMo. [Source](https://huggingface.co/nvidia/Frame_VAD_Multilingual_MarbleNet_v2.0) |

#### 1.2 Silero wiki (vendor-run) — the only table that puts Silero v5/v6, TEN VAD, FireRedVAD and WebRTC side by side

ROC-AUC ↑ (31.25 ms segments, 16 kHz). [Source](https://github.com/snakers4/silero-vad/wiki/Quality-Metrics)

| Model | AliMeeting | Earnings21 | MSDWild | AISHELL-4 | VoxConverse | LibriParty | Private speech | Multi-domain |
|---|---|---|---|---|---|---|---|---|
| WebRTC VAD | 0.82 | 0.86 | 0.62 | 0.74 | 0.65 | 0.79 | 0.86 | 0.73 |
| Silero v3 | 0.85 | 0.95 | 0.78 | 0.89 | 0.93 | 0.93 | 0.98 | 0.92 |
| Silero v4 | 0.89 | 0.95 | 0.77 | 0.83 | 0.91 | 0.99 | 0.97 | 0.91 |
| Unnamed commercial VAD | 0.91 | 0.87 | 0.76 | 0.87 | 0.92 | 0.96 | 0.95 | 0.93 |
| **Silero v5** | 0.96 | 0.95 | 0.79 | 0.94 | 0.94 | 0.97 | 0.98 | 0.96 |
| TEN VAD | 0.91 | 0.95 | 0.77 | 0.92 | 0.92 | 0.92 | 0.98 | 0.93 |
| FireRedVAD (streaming) | 0.93 | 0.95 | 0.77 | 0.93 | 0.91 | 0.95 | 0.97 | 0.93 |
| FireRedVAD (offline) | 0.93 | 0.97 | 0.78 | 0.96 | 0.91 | 0.96 | 0.98 | 0.94 |
| **Silero v6** | 0.96 | 0.95 | 0.79 | 0.94 | 0.94 | 0.97 | 0.98 | 0.97 |

Accuracy ↑ at the wiki's operating point (same columns). [Source](https://github.com/snakers4/silero-vad/wiki/Quality-Metrics)

| Model | AliMeeting | Earnings21 | MSDWild | AISHELL-4 | VoxConverse | LibriParty | Private speech | Multi-domain |
|---|---|---|---|---|---|---|---|---|
| WebRTC VAD | 0.82 | 0.89 | 0.83 | 0.57 | 0.84 | 0.80 | 0.86 | 0.74 |
| Silero v5 | 0.91 | 0.92 | 0.86 | 0.85 | 0.93 | 0.92 | 0.95 | 0.91 |
| TEN VAD | 0.83 | 0.90 | 0.85 | 0.75 | 0.90 | 0.83 | 0.94 | 0.87 |
| FireRedVAD (streaming) | 0.89 | 0.90 | 0.86 | 0.76 | 0.89 | 0.86 | 0.92 | 0.87 |
| FireRedVAD (offline) | 0.87 | 0.91 | 0.86 | 0.75 | 0.91 | 0.86 | 0.93 | 0.88 |
| Silero v6 | 0.91 | 0.92 | 0.86 | 0.85 | 0.93 | 0.92 | 0.95 | 0.92 |

Noise-only clips: share of whole clips with no false trigger ↑. [Source](https://github.com/snakers4/silero-vad/wiki/Quality-Metrics)

| Model | ESC-50 | Private noise |
|---|---|---|
| WebRTC VAD | 0 | 0.15 |
| Silero v4 | 0.51 | 0.24 |
| Silero v5 | 0.61 | 0.44 |
| TEN VAD | 0.42 | 0.47 |
| FireRedVAD (streaming) | 0.39 | 0.49 |
| FireRedVAD (offline) | 0.60 | 0.67 |
| **Silero v6** | **0.87** | **0.71** |

- The step from v5 to v6 is almost entirely in noise rejection (ESC-50 0.61 → 0.87); speech-set ROC-AUC is unchanged except the multi-domain set (0.96 → 0.97). [Source](https://github.com/snakers4/silero-vad/wiki/Quality-Metrics)
- A secondary compilation reports an independent check that Silero v5 reaches 61% utterance-level accuracy on ESC-50 (Wang et al., "Calm-Whisper", arXiv 2025), matching the wiki's 0.61, and a Google paper (McKinnon et al., arXiv 2026) reporting MCC at 50 ms windows on 1.1 h of podcasts, movies and music of 0.11 (RMS) / 0.41 (WebRTC) / 0.72 (Silero). I did not open either primary paper. [Source](https://www.voxbooster.com/blog/voice-activity-detection-false-alarm-miss-rate-statistics-2026)
- Release history: v5.0 2024-06-27; v6.0 2025-08-25; v6.2 2025-12-10 (if-less ONNX and tinygrad models); **v6.3 2026-11-23 ("more stable models")**. The wiki has no separate quality row for v6.2 or v6.3. Model size ~260K parameters; the version history notes 8 kHz and 16 kHz support from the v4 ONNX model onward; the wiki's model table lists "6000+" languages; MIT licence (repository). [Source](https://github.com/snakers4/silero-vad/wiki/Version-history-and-Available-Models)
- Speed (AMD Threadripper 3960X, 1 thread, one 31.25 ms chunk): v4 JIT 830 µs; v4 ONNX 207 µs; v5 JIT 325 µs; **v5 ONNX 189 µs** (165× real time). No v6 row. [Source](https://github.com/snakers4/silero-vad/wiki/Performance-Metrics)

#### 1.3 FLEURS-VAD-102 (vendor-run by FireRedTeam; 102 languages, aggregate only)

| Model | AUC-ROC ↑ | F1 ↑ | False alarm % ↓ | Miss % ↓ |
|---|---|---|---|---|
| **FireRedVAD** (Apache-2.0) | 99.60 | 97.57 | 2.69 | 3.62 |
| Silero VAD | 97.99 | 95.95 | 9.41 | 3.95 |
| TEN VAD | 97.81 | 95.19 | 15.47 | 2.95 |
| FunASR FSMN-VAD | – | 90.91 | 44.03 | 0.42 |
| WebRTC VAD | – | 52.30 | 2.83 | 64.15 |

[Source](https://huggingface.co/FireRedTeam/FireRedVAD). FLEURS includes Indian languages, but the card publishes no per-language breakdown.

#### 1.4 Inworld SAVA bench, VAD part (vendor-run; frame level, vs Silero 6.2.1)

| Dataset | AUC SAVA | AUC Silero 6.2.1 | F1 SAVA | F1 Silero 6.2.1 |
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

ESC-50 clips passed without a false trigger: SAVA 97.3% vs Silero 93.2%. SAVA is a 25.5M-parameter combined VAD + end-of-turn model (40 ms frames, 120 ms look-ahead on the speech probability, 3.8 ms per frame on an Apple M3 Max CPU; Apache-2.0 code and weights; training data not released). [Source](https://github.com/inworld-ai/sava/blob/main/bench/README.md) · [Model card](https://huggingface.co/inworld/sava)

#### 1.5 Picovoice Cobra benchmark (vendor-run; LibriSpeech test-clean + DEMAND noise at 0 dB SNR)

| Engine | TPR at 5% FPR ↑ | TPR at 1% FPR ↑ | Notes |
|---|---|---|---|
| Picovoice Cobra (proprietary) | 98.9% | 95% | RTF 0.037 on Raspberry Pi Zero; library ~450 KB |
| Silero VAD (MIT) | 87.7% | 80.4% | Python RTF 0.00429 on AMD Ryzen 9 5900X vs Cobra Python 0.00171 and Cobra C 0.000399 |
| WebRTC VAD | 50% | excluded ("extremely low") | – |

[Source: blog, 2025-11-12](https://picovoice.ai/blog/best-voice-activity-detection-vad) · [Source: product page](https://picovoice.ai/products/voice/voice-activity-detection). The docs page itself shows the ROC only as chart images. [Source](https://picovoice.ai/docs/benchmark/vad/). The product page gives Silero "45% CPU" on a Raspberry Pi Zero while its FAQ calls Silero "impractical on this hardware"; both statements are Picovoice's.

#### 1.6 TEN VAD (vendor-run; plots plus cost figures)

- Accuracy is published only as precision–recall curves (TEN above Silero above WebRTC on TEN's own test set); no numeric table. [Source](https://github.com/TEN-framework/ten-vad)
- Real-time factor: AMD Ryzen 9 5900X 0.0150; Intel Xeon Platinum 8253 0.0136; Intel Xeon Gold 6348 0.0086 (Silero 0.0127 on the same machine). Library size 306 KB on Linux vs Silero 2.16 MB (JIT) / 2.22 MB (ONNX). TEN also claims Silero "suffers from a delay of several hundred milliseconds" on speech-to-non-speech transitions. [Source](https://github.com/TEN-framework/ten-vad)
- **Licence flag:** "Apache 2.0 with additional conditions" — the same non-compete wording as TEN Turn Detection (no deployment "in a way that competes with Agora's offerings"; see section 2.9). [Source](https://github.com/TEN-framework/ten-vad)

#### 1.7 Independent harnesses

vadonnx (independent), synthetic SNR sweep on LibriSpeech dev-clean + ESC-50. [Source](https://github.com/TigreGotico/vadonnx/blob/dev/benchmark/results/REPORT.md)

| Model | ROC-AUC clean | ROC-AUC 0 dB | ROC-AUC mean ↑ | Detection error rate mean ↓ | RTF (1 CPU thread) ↓ |
|---|---|---|---|---|---|
| pyannote | 0.9865 | 0.9694 | 0.9790 | 0.058 | 0.0077 |
| NVIDIA MarbleNet | 0.9837 | 0.9385 | 0.9660 | 0.075 | 0.0032 |
| Silero | 0.9861 | 0.9317 | 0.9579 | 0.087 | 0.0072 |
| TEN VAD | 0.9874 | 0.9086 | 0.9494 | 0.078 | 0.0364 |
| FunASR FSMN | 0.9727 | 0.9179 | 0.9470 | 0.086 | 0.0077 |
| Energy threshold | 0.9953 | 0.6956 | 0.8349 | 0.175 | 0.0002 |
| SpeechBrain | 0.8770 | 0.6652 | 0.7215 | 0.123 | 0.0140 |
| WebRTC VAD | 0.8954 | 0.6585 | 0.7200 | 0.088 | 0.0009 |

vadonnx cross-check on real audio, VoxConverse dev (40 clips, 232 min, 92% speech). [Source](https://github.com/TigreGotico/vadonnx/blob/dev/benchmark/results/REPORT.md)

| Model | ROC-AUC ↑ | F1 ↑ | Detection error rate ↓ | False alarm ↓ | Miss ↓ |
|---|---|---|---|---|---|
| pyannote | 0.9703 | 0.965 | 0.148 | 0.424 | 0.013 |
| NVIDIA MarbleNet | 0.9584 | 0.973 | 0.053 | 0.315 | 0.027 |
| Silero | 0.9513 | 0.963 | 0.076 | 0.248 | 0.043 |
| FunASR FSMN | 0.9420 | 0.968 | 0.081 | 0.456 | 0.017 |
| TEN VAD | 0.9363 | 0.963 | 0.077 | 0.440 | 0.031 |
| WebRTC VAD | 0.7233 | 0.950 | 0.175 | 0.543 | 0.029 |

- In this harness TEN VAD loses the most accuracy under noise (ROC-AUC 0.987 clean → 0.909 at 0 dB) and is the slowest neural model (RTF 0.036), the opposite of TEN's own speed claim; the report notes TEN "requires TEN's native feature extractor". The report does not state which Silero or pyannote version was used. [Source](https://github.com/TigreGotico/vadonnx/blob/dev/benchmark/results/REPORT.md)
- speech-swift (independent, VoxConverse, Apple M2 Max ports): pyannote (1.5M params, MLX) F1 98.22%, false-alarm rate 50.09%, miss rate 0.19%, RTF 0.358; Silero v5 (309K params, CoreML) F1 97.52%, FAR 33.29%, MR 2.69%, RTF 0.022; Silero v5 (MLX) F1 95.98%, FAR 21.02%, MR 5.88%; FireRedVAD (588K params, CoreML) F1 94.21%, FAR 40.12%, MR 5.05%, RTF 0.007. The authors note FireRedVAD's lower F1 here versus its paper's FLEURS-VAD-102 figure "is a dataset effect". [Source](https://github.com/soniqo/speech-swift/blob/main/docs/benchmarks/vad-detection.md)

#### 1.8 pyannote and MarbleNet

- Bredin & Laurent (2021), false alarm / miss / total (%): AMI — Silero (2021 version) 9.4 / 1.7 / 11.0, pyannote 1.1 6.5 / 1.7 / 8.2; DIHARD 3 — Silero 17.0 / 4.0 / 21.0, pyannote 1.1 4.1 / 3.8 / 7.9; VoxConverse — Silero 3.0 / 1.1 / 4.2, pyannote 1.1 4.5 / 0.3 / 4.8. The paper itself warns not to "draw hasty conclusions" about Silero because it was an off-the-shelf model not trained on these sets. [Source](https://www.isca-archive.org/interspeech_2021/bredin21_interspeech.pdf). A secondary compilation gives the paper's pyannote 2.0 row as 3.6 / 3.2 (AMI), 3.9 / 3.3 / 7.3 (DIHARD 3) and 1.8 / 0.8 (VoxConverse). [Source](https://www.voxbooster.com/blog/voice-activity-detection-false-alarm-miss-rate-statistics-2026)
- pyannoteAI (vendor, 2026-12-16), VAD F1 on DIHARD at each system's best setting: Silero VAD 91.9% (threshold 0.3); pyannote community-1 (open) 95.0%; pyannoteAI Precision (commercial) 95.8%. [Source](https://www.pyannote.ai/blog/tune-vad-crosstalk-speaker-diarization)
- DISPLACE 2024 development set (19.75 h; systems not fine-tuned, post-processing tuned on dev), false alarm / miss / detection error rate (%): NVIDIA multilingual MarbleNet 9.27 / 1.38 / 10.66; Silero v4 (threshold 0.25) 9.25 / 1.29 / 10.55; pyannote segmentation 6.73 / 2.18 / 8.91; **pyannote segmentation-3.0 5.46 / 2.80 / 8.26**. After fine-tuning on the dev data: MarbleNet 6.23 / 2.01 / 8.24; segmentation-3.0 4.40 / 1.92 / 6.32. [Source](https://www.isca-archive.org/interspeech_2024/pirlogeanu24_interspeech.pdf)
- NVIDIA Frame-VAD Multilingual MarbleNet v2.0 (91.5K parameters, 20 ms frames, **NVIDIA Open Model License**), self-reported ROC-AUC: VoxConverse test 96.65; VoxConverse dev 97.59; AMI test 96.25; Earnings21 97.11; AISHELL-4 92.27; CH109 94.44; AVA-Speech 95.26. [Source](https://huggingface.co/nvidia/Frame_VAD_Multilingual_MarbleNet_v2.0)

#### 1.9 Size, cost and licence of the candidates

| VAD | Licence | Size | Published compute cost | Source |
|---|---|---|---|---|
| Silero VAD v6.x | MIT | ~260K params; 2.16–2.22 MB file (per TEN's README) | 189 µs per 31.25 ms chunk (v5 ONNX, 1 CPU thread) | [wiki](https://github.com/snakers4/silero-vad/wiki/Performance-Metrics) |
| FireRedVAD | Apache-2.0 | 588K params (per speech-swift) | RTF 0.007 on Apple Neural Engine (third-party port) | [card](https://huggingface.co/FireRedTeam/FireRedVAD) · [speech-swift](https://github.com/soniqo/speech-swift/blob/main/docs/benchmarks/vad-detection.md) |
| Inworld SAVA (VAD + end-of-turn) | Apache-2.0 | 25.5M params | 3.8 ms per 40 ms frame on M3 Max CPU | [card](https://huggingface.co/inworld/sava) |
| NVIDIA MarbleNet v2.0 | NVIDIA Open Model License | 91.5K params | RTF 0.0032 (vadonnx, 1 CPU thread) | [card](https://huggingface.co/nvidia/Frame_VAD_Multilingual_MarbleNet_v2.0) · [vadonnx](https://github.com/TigreGotico/vadonnx/blob/dev/benchmark/results/REPORT.md) |
| TEN VAD | **Apache-2.0 with additional conditions (non-compete with Agora)** | 306 KB library (Linux) | RTF 0.0086–0.0150 (vendor); 0.0364 (vadonnx) | [repo](https://github.com/TEN-framework/ten-vad) |
| pyannote segmentation-3.0 | Not verified in this pass | 1.5M params (per speech-swift) | RTF 0.0077 (vadonnx, 1 CPU thread) | [card](https://huggingface.co/pyannote/segmentation-3.0) |
| Picovoice Cobra | Proprietary | ~450 KB library | RTF 0.037 on Raspberry Pi Zero (vendor) | [product page](https://picovoice.ai/products/voice/voice-activity-detection) |
| WebRTC VAD | Not verified in this pass | – | RTF 0.0009 (vadonnx) | [vadonnx](https://github.com/TigreGotico/vadonnx/blob/dev/benchmark/results/REPORT.md) |

#### 1.10 What VAD alone cannot do (cross-reference)

- Used as an end-of-turn detector on its own, Silero VAD reaches 97.2% recall at a 93.5% false-positive rate on MultiPartyTurnBench (synthetic multi-party conversations), and WebRTC VAD 91.8% at 90.3% — i.e. a VAD fires on nearly every pause. [Source](https://arxiv.org/html/2610.20172v1)
- LiveKit's eot-bench runs a "VAD baseline" (silence timer after VAD) through the same scoring as the turn detectors: on English it cuts the user off in 79.3% of pauses at a 300 ms latency budget, and needs 1,600 ms of mean latency to hold false cut-offs to 5%. [Source](https://github.com/livekit/eot-bench/blob/main/output/livekit__eot-bench-data__validation__min_silence_100ms/en/comparison/report.md)

### Inferences

- The vendor boards are mutually inconsistent in a predictable direction: Silero's wiki puts Silero v6 ≥ FireRedVAD ≥ TEN; FireRedTeam's board puts FireRedVAD > Silero > TEN; TEN's plots put TEN > Silero; Inworld's puts SAVA ahead of Silero on 6 of 9 sets by AUC (Silero wins AISHELL-4, AliMeeting by AUC and four sets by F1). The safest reading is that Silero v5/v6, TEN VAD, FireRedVAD, MarbleNet and pyannote are within a few points of one another on speech/non-speech frame accuracy, and all are far ahead of WebRTC VAD.
- The two independent harnesses both place pyannote first on threshold-free accuracy and show its weakness for an agent: very high false-alarm rates at default operating points (0.42–0.50) and no native streaming mode in those tests; MarbleNet looks strong and cheap but carries a non-OSI licence.
- Silero's main documented weakness before v6 was false triggers on non-speech noise (ESC-50 0.61); v6 claims 0.87, and Inworld's independent-of-Silero measurement of 6.2.1 (93.2% of ESC-50 clips passed) is consistent with a large improvement. For a self-hosted agent this is the property that prevents phantom barge-ins, so v6.x is preferable to v5.
- DISPLACE is, to my knowledge, a far-field code-mixed conversational corpus recorded in India (this characterisation is from background knowledge, not from the excerpt read), so its VAD table is the nearest thing found to an Indic VAD comparison: Silero v4, MarbleNet and pyannote all land at 8–11% detection error without tuning, with pyannote segmentation-3.0 best. It predates Silero v5/v6.

### Gaps

- No per-language VAD results for Hindi or any other Indian language were found in any benchmark (FLEURS-VAD-102 publishes only a 102-language aggregate; its test set was not yet released).
- No public quality numbers for Silero v6.2 or v6.3 specifically (the wiki row is "v6"), and no official v6 speed row.
- TEN VAD publishes accuracy only as plots; no numeric precision/recall could be retrieved.
- Picovoice's numeric TPR/FPR figures come from its blog and product page; the benchmark docs page exposes only chart images, and I did not re-run the harness.
- Which Silero and pyannote versions vadonnx used is not stated in the report; the pyannote 2.0 row of Bredin & Laurent was taken from a secondary compilation, not read in the paper.
- Licences of pyannote segmentation-3.0 and WebRTC VAD were not verified here (licence verification is assigned to another agent).
- No benchmark was found that measures VAD on 8 kHz telephone audio (G.711) for these models, nor one that measures end-to-end agent latency attributable to the VAD stop-delay setting.

## 2. Turn detection / end-of-turn prediction: what do the public benchmarks report for Pipecat Smart Turn v3.x, LiveKit's turn detector and eot-bench, Krisp, Deepgram Flux, AssemblyAI, Speechmatics, TEN Turn Detection, VideoSDK NAMO, Vogent Turn, UltraVAD, Kyutai semantic VAD and the academic comparisons — including Hindi and other Indian languages?

### Takeaway

Pipecat Smart Turn v3.2 scores 92.6–93.7% on its own 23-language test set (Hindi 90.1–92.8%, Marathi 82.4–88.1%, Bengali 83.8–85.1%), but on every benchmark run by someone else on real conversational audio it lands near the bottom of the learned models and sometimes near the VAD baseline (LiveKit eot-bench, Krisp, ISSEN, Sesame TurnBench, TamilEOT, BanglaTurn). The models that beat it are either closed (LiveKit v1.1, Krisp, Deepgram Flux), restricted to one framework (LiveKit v1.1-mini), GPU-bound (ISSEN-EOT, p99lab turn-1) or English-only — and every one of those rankings comes from the vendor of the winning model, so the choice has to be confirmed on one's own Hindi/Indic call audio.

### Cited Findings

#### 2.1 Benchmark inventory

| Benchmark | Run by (competing product?) | What it measures and how | Snapshot | Data / harness open? How to run |
|---|---|---|---|---|
| Smart Turn v3.2 test set | Pipecat / Daily — maker of Smart Turn (**vendor-run**) | Binary complete/incomplete classification of a turn at a pause; 31,527 clips, 23 languages; mix of synthetic TTS (Chirp3, Orpheus, Rime) and human-recorded sets; 16 kHz mono, ≤8 s; accuracy, precision, recall, F1, FPR, FNR | Benchmark files "Generated: 2026-01-07"; model card updated 2026-01-07 | Fully open: weights, training script and datasets (`pipecat-ai/smart-turn-data-v3.2-train` / `-test`) under BSD-2-Clause. [Repo](https://github.com/pipecat-ai/smart-turn) · [CPU results](https://huggingface.co/pipecat-ai/smart-turn-v3/blob/main/benchmarks/smart-turn-v3.2-cpu.md) · [GPU results](https://huggingface.co/pipecat-ai/smart-turn-v3/blob/main/benchmarks/smart-turn-v3.2-gpu.md) |
| eot-bench v1.1 | LiveKit — maker of LiveKit Turn Detector (**vendor-run**) | Real human-to-agent user turns, 16 kHz mono, 14 languages, 7,342 rows (English 2,288 in three cohorts: general 400, accented 800, short turns 1,088; Hindi 400). Every silence ≥100 ms is labelled end-of-turn or hold. Causal span-level scoring with a sweep over threshold, action delay and timeout; reports the best false-cutoff rate at 300 ms and 600 ms latency budgets and the best mean latency at 5% and 10% false-cutoff budgets; a VAD-only baseline runs through the same sweep | Dataset updated 2026-11-13 (revision `ae834af9…`); leaderboard page snapshot 2026-12-15 | Harness in repo; **dataset licence is stated inconsistently** (Hugging Face card `cc-by-4.0`, repo README "Apache-2.0"). Run: `python -m pip install -e ".[dev]"`, then `eot-harness predict --path livekit/eot-bench-data --name all --split validation --adapter eot_harness.smart_turn_adapter:SmartTurnAudioAdapter --output-dir output`, `eot-harness compute-metrics …`, `eot-harness compare-models …/en`, `compare-languages`. [Repo](https://github.com/livekit/eot-bench) · [Leaderboard](https://livekit.com/benchmarks/eot-bench) · [Dataset](https://huggingface.co/datasets/livekit/eot-bench-data) |
| Krisp turn-taking-test-v1 | Krisp — sells Turn Prediction in a closed SDK (**vendor-run**) | 4 h, 55 episodes, 30 speakers, 976 shift / 1,754 hold points, English, 16 kHz; balanced accuracy, ROC-AUC, F1; also noisy and competing-voice mixes before/after Krisp's voice cancellation | Blog published 2026-05-06 | Dataset is gated on Hugging Face; no public harness. [Blog](https://krisp.ai/blog/voice-ai-turn-taking-interruption-prediction/) · [Dataset](https://huggingface.co/datasets/Krisp-AI/turn-taking-test-v1) |
| ISSEN Multilingual Turn-Taking Bench | ISSEN — maker of ISSEN-EOT (**vendor-run**) | 500 blind human-labelled real language-learner pauses (250 holds / 250 ends), 9 speakers; English 148, German 148, Spanish 146, Turkish 42, Cantonese 16 (**no Hindi**); clips stop 320 ms into the silence; ROC-AUC and "Slow-10" (share of turn ends missed at 10% false interruptions) | Snapshot 2026-12-23; hosted APIs re-run every 14 days | Raw audio private ("raw learner audio, transcripts, and prompts remain private"); aggregate JSON only. [Board](https://multilingualsttbench.com/turn-taking) |
| Sesame TurnBench (v1, v2) | Sesame AI Labs (builds voice products, but has no model of its own on the board) | 154 dyadic studio dual-channel human–human conversations (~30 h, 106 speakers, six conversation types; Fleiss κ 0.78); two tasks: end-of-turn (EOT) and interruption (INT). v1 scored recall under a false-positive ceiling with latency; v2 scores ROC-AUC at fixed decision points (+0, +200, +500 ms) and balanced accuracy | Paper arXiv 2608.25218 (accepted IEEE SLT 2026); leaderboard read 2026-12-25 | Code MIT; data gated, non-commercial; test labels withheld (submit predictions). Run: `uv sync; uv run python -m turnbench.v2.check <dir>; uv run python -m turnbench.v2.score --eot probs-eot.json --int probs-int.json`. [Repo](https://github.com/SesameAILabs/turnbench) · [Site](https://turnbench.sesame.com) · [Paper](https://arxiv.org/abs/2608.25218) |
| MultiPartyTurnBench | Research preprint; authors' affiliation not recorded, no product named | 240 synthetic, channel-separated conversations (TTS + noise) with 2–5 speakers and exact scripted labels; EOT and INT recall at a dev-tuned false-positive budget, median latency; cross-checks on TurnBench and AMI | arXiv 2610.20172 (October 2026) | Code and dataset public. [Paper](https://arxiv.org/html/2610.20172v1) · [Code](https://github.com/MultiPartyTurnBench/code) · [Dataset](https://huggingface.co/datasets/puneetUMD/MultiPartyTurnBench) |
| Speko turn-taking board | Speko — voice platform that runs Smart Turn in production (**vendor-run, but of a third-party model**) | 200 real English clips drawn from Smart Turn's own v3.1 test set plus synthetic TTS clips; threshold chosen as lowest false cut-off with end-recall ≥85%; Deepgram Nova-3 transcripts for text models | Published 2026-08-07 and 2026-08-14 | Results JSON CC BY 4.0. [Post](https://benchmarks.speko.ai/blog/voice-agent-turn-taking-benchmark) · [Data](https://benchmarks.speko.ai/data.json) |
| Easy-Turn test set | ASLP-lab, NWPU (academic; authors of the Easy Turn model) | English/Chinese; four classes: 300 complete, 300 incomplete, 100 backchannel, 100 wait | arXiv 2509.23938 | Test set Apache-2.0. [Repo](https://github.com/ASLP-lab/Easy-Turn) · [Dataset](https://huggingface.co/datasets/ASLP-lab/Easy-Turn-Testset) |
| Uniphore end-of-turn comparison | Uniphore (**vendor-run**) | ~19,500 turns across 15 test sets; correct end-of-turn %, premature cut-off %, median and P90 latency; third-party APIs called July 2026 | Published 2026-08-16 | Closed. [Post](https://www.uniphore.com/blog/part-2-knowing-when-to-speak) |
| TamilEOT | Independent researcher (BHASHA workshop @ ICON 2026) | 18,485 labelled pause boundaries from 116 real Tamil telephone calls; held-out test 4,168 clips from 30 unseen calls; accuracy, ROC-AUC, false-positive share | arXiv 2609.05631 (camera-ready December 2026) | Code, data and models public. [Paper](https://arxiv.org/abs/2609.05631) · [Repo](https://github.com/santhosh-005/tamil-eot) |
| BanglaTurn | Independent researcher | 35,374 Bangla podcast samples (3–15 s), diarization + LLM labels checked by a human; class-balanced test set from a held-out podcast | arXiv 2609.29371 (September 2026) | Release status not verified. [Paper](https://arxiv.org/html/2609.29371v1) |
| Vendor model cards (TEN, NAMO, UltraVAD, Vogent, Turnsense, LiveKit text model) | Each model's maker (**vendor-run**) | Internal test sets; see 2.9 | Cards read 2026-12-25 | Varies; see 2.9 |

#### 2.2 Pipecat Smart Turn v3.2 on its own test set (vendor-run; 31,527 samples; generated 2026-01-07)

Model facts: Whisper Tiny encoder plus linear classifier, ~8M parameters; int8 CPU model 8 MB, fp32 GPU model 32 MB; runs on the whole user turn (16 kHz mono, last ≤8 s) once the VAD reports silence; "runs in as little as 10ms on some CPUs, and under 100ms on most cloud instances"; 23 languages including Hindi, Marathi and Bengali; BSD-2-Clause for weights, data and training code. [Source](https://github.com/pipecat-ai/smart-turn) · [Model card](https://huggingface.co/pipecat-ai/smart-turn-v3)

| Language | n | CPU (int8): Acc % | CPU: FPR % | CPU: FNR % | GPU (fp32): Acc % | GPU: FPR % | GPU: FNR % |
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
| **Hindi** | 1,284 | **90.11** | **8.57** | **1.32** | **92.76** | **3.66** | **3.58** |
| Arabic | 947 | 89.76 | 6.97 | 3.27 | 89.12 | 7.07 | 3.80 |
| Spanish | 1,783 | 89.57 | 6.95 | 3.48 | 91.53 | 4.54 | 3.93 |
| Chinese | 929 | 85.79 | 4.95 | 9.26 | 90.53 | 5.27 | 4.20 |
| **Bengali** | 1,000 | **83.80** | **10.90** | **5.30** | **85.10** | **7.50** | **7.40** |
| **Marathi** | 774 | **82.43** | **15.12** | **2.45** | **88.11** | **6.85** | **5.04** |
| Vietnamese | 1,004 | 79.38 | 8.86 | 11.75 | 82.47 | 9.56 | 7.97 |

[Source: CPU](https://huggingface.co/pipecat-ai/smart-turn-v3/blob/main/benchmarks/smart-turn-v3.2-cpu.md) · [Source: GPU](https://huggingface.co/pipecat-ai/smart-turn-v3/blob/main/benchmarks/smart-turn-v3.2-gpu.md). FPR here = share of all clips wrongly called complete (the cut-in risk); FNR = share wrongly called incomplete (the agent waits for the fallback timeout).

- Precision / recall / F1 for the Indic languages — CPU: Hindi 0.856 / 0.975 / 0.911; Bengali 0.800 / 0.892 / 0.844; Marathi 0.762 / 0.952 / 0.846. GPU: Hindi 0.930 / 0.931 / 0.931; Marathi 0.870 / 0.901 / 0.885; Bengali 0.847 / 0.849 / 0.848. Overall CPU 0.909 / 0.947 / 0.927; GPU 0.931 / 0.944 / 0.937. [CPU](https://huggingface.co/pipecat-ai/smart-turn-v3/blob/main/benchmarks/smart-turn-v3.2-cpu.md) · [GPU](https://huggingface.co/pipecat-ai/smart-turn-v3/blob/main/benchmarks/smart-turn-v3.2-gpu.md)
- The quantized CPU model is markedly worse than the GPU model on exactly the Indic languages: false-positive rate Hindi 8.57% vs 3.66%, Marathi 15.12% vs 6.85%, Bengali 10.90% vs 7.50%. [CPU](https://huggingface.co/pipecat-ai/smart-turn-v3/blob/main/benchmarks/smart-turn-v3.2-cpu.md) · [GPU](https://huggingface.co/pipecat-ai/smart-turn-v3/blob/main/benchmarks/smart-turn-v3.2-gpu.md)

Accuracy by source dataset (CPU / GPU), showing the synthetic-vs-human spread. [CPU](https://huggingface.co/pipecat-ai/smart-turn-v3/blob/main/benchmarks/smart-turn-v3.2-cpu.md) · [GPU](https://huggingface.co/pipecat-ai/smart-turn-v3/blob/main/benchmarks/smart-turn-v3.2-gpu.md)

| Dataset (n) | CPU Acc % | CPU FPR / FNR % | GPU Acc % |
|---|---|---|---|
| midcentury_1 (1,044) | 98.47 | 1.05 / 0.48 | 98.85 |
| rime_2 (394) | 96.95 | 1.27 / 1.78 | 98.22 |
| orpheus_endfiller_1 (181) | 96.69 | 0.00 / 3.31 | 95.58 |
| human_5 (402) | 96.02 | 2.49 / 1.49 | 97.01 |
| liva_1 (3,831) | 93.97 | 3.99 / 2.04 | 94.49 |
| chirp3_1 (16,254) | 93.78 | 3.97 / 2.25 | 94.80 |
| orpheus_grammar_1 (163) | 91.41 | 6.13 / 2.45 | 92.02 |
| chirp3_3_short (104) | 91.35 | 2.88 / 5.77 | 91.35 |
| chirp3_2 (8,428) | 89.31 | 6.85 / 3.84 | 90.76 |
| orpheus_midfiller_1 (140) | 87.14 | 7.14 / 5.71 | 87.86 |
| human_convcollector_1 (90) | 86.67 | 8.89 / 4.44 | 90.00 |
| mundo_1 (496) | 84.27 | 11.69 / 4.03 | 87.70 |

- Roughly 79% of the test clips (chirp3_1 + chirp3_2 + chirp3_3_short = 24,786 of 31,527) are in datasets named `chirp3_*`, i.e. synthesized with one TTS engine according to the dataset naming. [Source](https://huggingface.co/pipecat-ai/smart-turn-v3/blob/main/benchmarks/smart-turn-v3.2-cpu.md)
- Earlier versions, as recorded in this project's earlier notes from Daily's release posts (not re-fetched in this pass): v3.0 Hindi 93.44% (FP 4.40 / FN 2.16, n = 1,295), Marathi 87.60%, Bengali 84.10%, English 94.31%; v3.1 GPU Hindi 93.36%, Marathi 88.24%, Bengali 85.10%, English 95.55%. Treat as unverified here.

#### 2.3 LiveKit eot-bench v1.1 (vendor-run; real human-to-agent audio; 14 languages)

English, all three cohorts pooled (2,288 turns). FC = false-cutoff rate (share of mid-turn pauses where the agent would have started talking). [Source](https://github.com/livekit/eot-bench/blob/main/output/livekit__eot-bench-data__validation__min_silence_100ms/en/comparison/report.md)

| System | Open? | FC @ 300 ms ↓ | FC @ 600 ms ↓ | Mean latency @ 5% FC ↓ | Mean latency @ 10% FC ↓ |
|---|---|---|---|---|---|
| LiveKit Turn Detector v1.1 | Closed (LiveKit Cloud) | 13.4% | 7.5% | 810 ms | 414 ms |
| p99lab turn-1 | Apache-2.0 (20 GB GPU) | 19.3% | 8.7% | 912 ms | 529 ms |
| ISSEN-EOT (streaming) | Apache-2.0 (GPU) | 19.1% | 8.6% | 998 ms | 537 ms |
| Deepgram Flux | Closed API | 22.3% | 13.5% | 1,409 ms | 826 ms |
| LiveKit Turn Detector v1.1-mini | **Open-weight, LiveKit Model License** | 25.6% | 12.9% | 1,124 ms | 738 ms |
| JoinIn AI Baton | Not recorded | 26.1% | 13.6% | 1,111 ms | 749 ms |
| p99lab turn-1-mini | Apache-2.0 (CPU) | 39.6% | 18.7% | 1,169 ms | 862 ms |
| ultraVAD (Fixie / Ultravox) | Open-weight (licence unclear) | 39.7% | 20.8% | 1,321 ms | 891 ms |
| Inworld SAVA | Apache-2.0 (CPU) | 43.0% | 20.7% | 1,299 ms | 885 ms |
| **Pipecat SmartTurn v3.2** | BSD-2-Clause (CPU) | **46.8%** | **22.9%** | **1,384 ms** | **956 ms** |
| VAP (silent agent channel) | Open (research) | 63.5% | 29.0% | 1,724 ms | 1,048 ms |
| Gradium | Closed | 79.3% | 23.2% | 1,112 ms | 785 ms |
| Cartesia Ink 2 | Closed API | – | – | 1,027 ms | 968 ms |
| AssemblyAI | Closed API | – | 21.7% | 1,381 ms | 906 ms |
| OpenAI GPT Realtime 2 | Closed API | – | – | 2,000 ms | 959 ms |
| Soniox | Closed API | – | 13.3% | 2,000 ms | 789 ms |
| **VAD baseline (silence timer)** | – | 79.3% | 33.4% | 1,600 ms | 1,130 ms |

- Operating points at the 5% budget: LiveKit v1.1 threshold 0.49, action delay 0.6 s, timeout 3.5 s; SmartTurn threshold 0.91, delay 0.9 s, timeout 2.0 s. [Source](https://github.com/livekit/eot-bench/blob/main/output/livekit__eot-bench-data__validation__min_silence_100ms/en/comparison/report.md)
- The hosted leaderboard page (snapshot 2026-12-15) shows 13.2% for LiveKit v1.1 and 46.9% for SmartTurn at 300 ms, a rounding-level difference from the repo report above. [Source](https://livekit.com/benchmarks/eot-bench)

English by cohort (FC@300 / FC@600 / latency@5% / latency@10%). [Source](https://github.com/livekit/eot-bench/blob/main/output/livekit__eot-bench-data__validation__min_silence_100ms/en/comparison/report.md)

| System | General (400) | Accented (800) | Short turns (1,088) |
|---|---|---|---|
| LiveKit v1.1 | 7.8% / 4.1% / 462 / 250 | 12.4% / 6.4% / 700 / 360 | 19.5% / 10.8% / 1,096 / 635 |
| p99lab turn-1 | 10.6% / 4.5% / 553 / 321 | 19.1% / 8.5% / 878 / 520 | 28.3% / 13.2% / 1,181 / 759 |
| ISSEN-EOT | 10.9% / 4.4% / 539 / 311 | 20.2% / 8.4% / 988 / 539 | 24.1% / 11.2% / 1,190 / 645 |
| JoinIn AI Baton | 12.3% / 4.8% / 577 / 350 | – | – |
| Deepgram Flux | 12.9% / 9.9% / 1,151 / 548 | 22.6% / 12.4% / 1,084 / 734 | 33.3% / 20.0% / 1,995 / 1,167 |
| LiveKit v1.1-mini | 17.7% / 8.2% / 812 / 504 | 24.3% / 11.2% / 999 / 676 | 35.1% / 17.6% / 1,237 / 893 |
| p99lab turn-1-mini | 22.6% / 9.6% / 849 / 580 | 38.2% / 17.6% / 1,027 / 817 | 60.7% / 26.5% / 1,600 / 1,098 |
| ultraVAD | 27.7% / 11.9% / 899 / 663 | 40.4% / 21.5% / 1,165 / 904 | 52.8% / 28.7% / 1,876 / 1,152 |
| SmartTurn v3.2 | 35.2% / 14.8% / 1,051 / 739 | 51.3% / 24.3% / 1,224 / 945 | 54.8% / 27.4% / 1,761 / 1,195 |
| Inworld SAVA | 37.0% / 15.2% / 1,121 / 771 | 39.5% / 18.6% / 1,144 / 856 | 55.3% / 27.6% / 1,702 / 1,128 |
| VAP | 47.0% / 14.6% / 1,131 / 749 | 68.5% / 33.0% / 1,396 / 1,011 | 78.7% / 39.3% / 2,256 / 1,403 |
| VAD baseline | 55.6% / 21.7% / 1,600 / 1,000 | 89.5% / 37.3% / 1,350 / 1,060 | 92.8% / 42.1% / 2,060 / 1,450 |

Per language — false-cutoff rate at a 300 ms latency budget (%), ↓. English-only systems (Baton, turn-1, turn-1-mini) are in the English table; Soniox, OpenAI and Cartesia report no value at this budget. [Source](https://github.com/livekit/eot-bench/blob/main/output/livekit__eot-bench-data__validation__min_silence_100ms/language_comparison/report.md)

| Lang | LiveKit v1.1 | LiveKit v1.1-mini | Flux | ultraVAD | SmartTurn v3.2 | AssemblyAI | Gradium | ISSEN-EOT | SAVA | VAP | VAD baseline |
|---|---|---|---|---|---|---|---|---|---|---|---|
| ar | 9.6 | 18.4 | – | 45.5 | 39.2 | – | 54.8 | 12.5 | 45.7 | 54.6 | 54.8 |
| de | 9.9 | 15.9 | 14.6 | 35.5 | 35.5 | 44.2 | 53.6 | 9.2 | 31.4 | 53.6 | 53.6 |
| en | 13.4 | 25.6 | 22.3 | 39.7 | 46.8 | – | 79.3 | 19.1 | 43.0 | 63.5 | 79.3 |
| es | 10.4 | 18.2 | 16.4 | 41.6 | 38.7 | 52.5 | 58.9 | 11.7 | 37.2 | 52.6 | 58.9 |
| fr | 10.2 | 15.2 | 13.1 | 34.4 | 38.9 | 41.8 | 56.6 | 9.5 | 31.7 | 54.5 | 56.6 |
| **hi** | **6.9** | **16.8** | **19.2** | **39.1** | **42.6** | – | **49.5** | **17.9** | **36.8** | **49.5** | **49.5** |
| id | 17.2 | 27.8 | – | 45.0 | 46.2 | – | 59.5 | 14.8 | 41.7 | 55.3 | 59.5 |
| it | 14.3 | 27.3 | 27.3 | 40.4 | 44.1 | – | 55.0 | 20.3 | 36.3 | 50.3 | 55.0 |
| ja | 3.5 | 19.3 | 20.6 | 12.0 | 34.9 | – | 48.8 | 5.5 | 39.0 | 48.8 | 48.8 |
| ko | 5.5 | 8.6 | – | 33.8 | 30.1 | – | 58.6 | 10.2 | 22.8 | 43.5 | 58.6 |
| nl | 9.6 | 21.9 | 13.4 | 42.3 | 42.3 | – | 49.7 | 11.9 | 28.4 | 42.3 | 49.7 |
| pt | 11.9 | 24.6 | 19.3 | 42.8 | 42.7 | – | 54.3 | 14.1 | 37.1 | 55.3 | 59.8 |
| tr | 12.7 | 22.9 | – | 44.9 | 43.3 | – | 48.8 | 18.5 | 39.4 | 50.4 | 55.6 |
| zh | 17.1 | 26.0 | – | 38.8 | 42.9 | – | 51.2 | 15.5 | 49.7 | 51.2 | 51.2 |

Per language — false-cutoff rate at a 600 ms latency budget (%), ↓. [Source](https://github.com/livekit/eot-bench/blob/main/output/livekit__eot-bench-data__validation__min_silence_100ms/language_comparison/report.md)

| Lang | LiveKit v1.1 | LiveKit v1.1-mini | Flux | ultraVAD | SmartTurn v3.2 | AssemblyAI | Soniox | Cartesia Ink 2 | Gradium | ISSEN-EOT | SAVA | VAP | VAD baseline |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ar | 3.4 | 7.2 | – | 12.9 | 13.2 | – | 6.0 | – | 14.1 | 4.8 | 14.4 | 14.8 | 14.8 |
| de | 4.0 | 6.9 | 6.9 | 14.9 | 14.2 | 12.3 | 6.1 | – | 13.0 | 5.9 | 11.6 | 21.5 | 21.5 |
| en | 7.5 | 12.9 | 13.5 | 20.8 | 22.9 | 21.7 | 13.3 | – | 23.2 | 8.6 | 20.7 | 29.0 | 33.4 |
| es | 4.7 | 8.2 | 8.7 | 17.6 | 17.3 | 18.3 | 11.4 | 9.1 | 15.2 | 5.9 | 16.0 | 18.8 | 24.5 |
| fr | 4.7 | 5.7 | 5.7 | 10.8 | 10.6 | 9.7 | 3.9 | 4.3 | 8.2 | 3.6 | 9.1 | 16.7 | 18.5 |
| **hi** | **1.6** | **3.8** | **4.5** | **6.5** | **6.5** | – | **3.4** | **5.1** | **5.8** | **4.7** | **5.6** | **7.4** | **7.4** |
| id | 7.6 | 10.9 | – | 17.2 | 15.9 | – | 10.1 | – | 22.3 | 6.8 | 15.4 | 18.7 | 22.3 |
| it | 6.0 | 10.2 | 12.2 | 15.5 | 15.2 | 13.9 | 7.6 | – | 14.3 | 7.9 | 14.1 | 15.5 | 20.6 |
| ja | 1.2 | 3.6 | 12.7 | 3.5 | 11.2 | – | 6.6 | – | 13.5 | 0.4 | 8.5 | 10.2 | 17.6 |
| ko | 1.8 | 3.4 | – | 12.0 | 9.7 | – | – | – | 15.2 | 3.1 | 8.4 | 11.8 | 15.2 |
| nl | 4.3 | 7.2 | 7.8 | 15.2 | 13.4 | – | 6.0 | – | 13.9 | 5.8 | 11.9 | 13.6 | 17.0 |
| pt | 2.8 | 9.1 | 8.8 | 14.5 | 13.1 | 13.1 | 6.0 | – | 9.6 | 6.6 | 12.7 | 17.8 | 17.8 |
| tr | 4.7 | 9.1 | – | 18.5 | 17.9 | – | 9.1 | – | 16.3 | 8.3 | 18.2 | 20.4 | 21.8 |
| zh | 6.9 | 10.5 | – | 12.8 | 13.2 | – | 8.7 | – | 15.5 | 6.6 | 16.0 | 13.5 | 16.3 |

Per language — mean latency (ms) at a 5% false-cutoff budget, ↓. [Source](https://github.com/livekit/eot-bench/blob/main/output/livekit__eot-bench-data__validation__min_silence_100ms/language_comparison/report.md)

| Lang | LiveKit v1.1 | LiveKit v1.1-mini | Flux | ultraVAD | SmartTurn v3.2 | AssemblyAI | Soniox | OpenAI GPT Realtime 2 | Cartesia Ink 2 | Gradium | ISSEN-EOT | SAVA | VAP | VAD baseline |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ar | 493 | 724 | – | 807 | 814 | – | 713 | 873 | – | 840 | 600 | 839 | 839 | 900 |
| de | 499 | 804 | 826 | 864 | 963 | 907 | 768 | 982 | – | 881 | 692 | 930 | 1,068 | 1,100 |
| en | 810 | 1,124 | 1,409 | 1,321 | 1,384 | 1,381 | 2,000 | 2,000 | 1,027 | 1,112 | 998 | 1,299 | 1,724 | 1,600 |
| es | 528 | 722 | 820 | 986 | 980 | 1,031 | 800 | 1,044 | 808 | 934 | 671 | 944 | 1,067 | 1,200 |
| fr | 587 | 654 | 676 | 846 | 873 | 822 | 557 | 837 | 538 | 750 | 454 | 814 | 917 | 1,000 |
| **hi** | **342** | **545** | **583** | **616** | **639** | – | **553** | **641** | **629** | **618** | **577** | **605** | **655** | **700** |
| id | 755 | 873 | – | 939 | 945 | – | 952 | 982 | – | 1,042 | 742 | 934 | 1,009 | 1,100 |
| it | 648 | 908 | 1,022 | 1,005 | 980 | 994 | 851 | 1,009 | – | 935 | 798 | 1,010 | 1,012 | 1,100 |
| ja | 276 | 543 | 1,003 | 462 | 837 | – | 792 | 736 | 984 | 903 | 303 | 807 | 796 | 1,200 |
| ko | 324 | 410 | – | 731 | 734 | – | 786 | 824 | – | 830 | 441 | 710 | 800 | 900 |
| nl | 552 | 762 | 789 | 910 | 884 | – | 706 | 912 | – | 913 | 687 | 860 | 884 | 1,100 |
| pt | 454 | 774 | 766 | 849 | 836 | 858 | 702 | 888 | – | 728 | 687 | 860 | 899 | 1,000 |
| tr | 574 | 742 | – | 1,075 | 1,013 | – | 913 | 1,094 | – | 1,137 | 788 | 983 | 1,120 | 1,200 |
| zh | 741 | 835 | – | 926 | 959 | – | 886 | 941 | – | 1,012 | 694 | 1,001 | 941 | 1,100 |

Per language — mean latency (ms) at a 10% false-cutoff budget, ↓. [Source](https://github.com/livekit/eot-bench/blob/main/output/livekit__eot-bench-data__validation__min_silence_100ms/language_comparison/report.md)

| Lang | LiveKit v1.1 | LiveKit v1.1-mini | Flux | ultraVAD | SmartTurn v3.2 | AssemblyAI | Soniox | OpenAI GPT Realtime 2 | Cartesia Ink 2 | Gradium | ISSEN-EOT | SAVA | VAP | VAD baseline |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ar | 296 | 458 | – | 654 | 636 | – | 489 | 682 | – | 643 | 349 | 678 | 678 | 700 |
| de | 291 | 454 | 403 | 703 | 706 | 678 | 463 | 696 | – | 680 | 278 | 662 | 795 | 800 |
| en | 414 | 738 | 826 | 891 | 956 | 906 | 789 | 959 | 968 | 785 | 537 | 885 | 1,048 | 1,130 |
| es | 301 | 502 | 536 | 764 | 769 | 792 | 611 | 755 | 545 | 709 | 340 | 725 | 841 | 1,000 |
| fr | 314 | 418 | 353 | 613 | 608 | 598 | 463 | 652 | 471 | 563 | 291 | 568 | 715 | 800 |
| **hi** | **254** | **412** | **459** | **509** | **532** | – | **553** | **641** | **474** | **530** | **429** | **502** | **539** | **600** |
| id | 481 | 630 | – | 741 | 748 | – | 601 | 753 | – | 783 | 421 | 745 | 775 | 800 |
| it | 408 | 622 | 672 | 729 | 746 | 717 | 473 | 751 | – | 696 | 510 | 754 | 718 | 900 |
| ja | 220 | 393 | 701 | 347 | 622 | – | 583 | 672 | 898 | 671 | 257 | 542 | 619 | 900 |
| ko | 234 | 285 | – | 636 | 586 | – | 615 | 668 | – | 685 | 301 | 572 | 642 | 700 |
| nl | 294 | 496 | 485 | 706 | 700 | – | 451 | 743 | – | 679 | 393 | 657 | 684 | 800 |
| pt | 338 | 558 | 571 | 679 | 668 | 672 | 453 | 749 | – | 596 | 460 | 659 | 731 | 800 |
| tr | 358 | 544 | – | 798 | 779 | – | 584 | 877 | – | 768 | 526 | 811 | 819 | 900 |
| zh | 481 | 620 | – | 688 | 679 | – | 548 | 666 | – | 748 | 453 | 733 | 689 | 800 |

- **Hindi (400 real turns):** the VAD baseline is already at 7.4% false cut-offs at 600 ms and 700 ms latency at the 5% budget; Smart Turn v3.2 improves that only to 6.5% and 639 ms; SAVA reaches 5.6% / 605 ms; ISSEN-EOT 4.7% / 577 ms; LiveKit v1.1-mini 3.8% / 545 ms; LiveKit v1.1 (closed) 1.6% / 342 ms. [Source](https://github.com/livekit/eot-bench/blob/main/output/livekit__eot-bench-data__validation__min_silence_100ms/language_comparison/report.md)
- Availability and licence of the LiveKit models: the full model (v1 / v1.1) "runs only in LiveKit Cloud"; the "-mini" model is open-weight, CPU-only and bundled in the Agents SDK, with code Apache-2.0 but **weights under the LiveKit Model License**, which states: "you may use these LiveKit models freely but can only use them together with the LiveKit Agents framework. You cannot use the LiveKit models on a standalone basis or with any other frameworks", and forbids using model outputs "to improve or otherwise develop any other models". [Blog, 2026-06-17](https://livekit.com/blog/solving-end-of-turn-detection) · [Licence text](https://github.com/livekit/agents/blob/main/MODEL_LICENSE)
- LiveKit's v1.0 launch post reported, on the English `general` cohort only: v1 9.9% FC@300 (Flux 12.9%, ultraVAD 27.7%), 4.5% FC@600 (Soniox 5.5%, Flux 9.9%), 543 ms at 5% and 295 ms at 10%. [Source](https://livekit.com/blog/solving-end-of-turn-detection)

#### 2.4 Krisp turn-taking test (vendor-run; English; 2,730 decision points; published 2026-05-06)

Binary shift/hold metrics on the original (clean) recordings. [Source](https://krisp.ai/blog/voice-ai-turn-taking-interruption-prediction/)

| System | Open? | Balanced accuracy ↑ | ROC-AUC ↑ | F1 (shift) ↑ | F1 (hold) ↑ |
|---|---|---|---|---|---|
| Krisp Turn Prediction v3 (`krisp-viva-tp-v3`, ~9M params, 30 MB, CPU) | Closed SDK | 88.05 | 94.58 | 84.44 | 91.20 |
| Deepgram Flux | Closed API | 87.10 | – | 84.60 | 92.60 |
| LiveKit text turn detector (on Deepgram Nova-3 transcripts) | Open-weight, LiveKit Model License | 82.70 | 88.70 | 76.70 | 83.30 |
| Krisp Turn Prediction v2 | Closed SDK | 80.34 | 93.92 | 75.25 | 89.09 |
| **Pipecat SmartTurn v3.2** | BSD-2-Clause | **77.41** | **88.81** | **70.88** | **86.44** |

- With a competing voice mixed in (before Krisp's voice cancellation): Krisp TP v3 83.36 balanced accuracy / 90.59 AUC; SmartTurn v3.2 73.74 / 81.60. After Krisp's voice cancellation: 86.44 / 92.72 vs 74.60 / 85.96. With background noise (before): TP v3 87.25 / 93.55; SmartTurn 77.13 / 85.28; TP v2 53.61 / 85.61. After: TP v3 87.60 / 93.71; SmartTurn 75.95 / 87.36. [Source](https://krisp.ai/blog/voice-ai-turn-taking-interruption-prediction/)
- Share of true shifts detected within 200 / 400 / 600 ms at a matched false-positive rate: TP v3 0.69 / 0.73 / 0.76 (FPR 0.10); TP v2 0.47 / 0.57 / 0.64 (FPR 0.11); SmartTurn v3.2 0.63 / 0.63 / 0.63 (FPR 0.09). [Source](https://krisp.ai/blog/voice-ai-turn-taking-interruption-prediction/)
- Krisp TP v3 lists 12+ supported languages including Hindi, but all published numbers are English. [Source](https://krisp.ai/blog/voice-ai-turn-taking-interruption-prediction/)
- Older Krisp posts on a 1,875-sample version of the set: Krisp v1 0.82 balanced accuracy / 0.89 AUC / 0.80 F1 vs "VAD-based" 0.59 / – / 0.48, SmartTurn v1 0.78 / 0.86 / 0.73 and SmartTurn v2 0.78 / 0.83 / 0.76 [Source, 2025-08-04](https://krisp.ai/blog/turn-taking-for-voice-ai); Krisp v2 vs v1 on clean 0.823 / 0.904 / 0.813 vs 0.82 / 0.89 / 0.804, on noisy 0.768 / 0.842 / 0.757 vs 0.723 / 0.799 / 0.71 [Source, 2025-10-27](https://krisp.ai/blog/krisp-turn-taking-v2-voice-ai-viva-sdk).

#### 2.5 ISSEN-EOT's own cross-benchmark evaluation (vendor-run; model card updated 2026-12-21, write-up 2026-12-09)

ISSEN-EOT v1.2 is released under Apache-2.0 as a 744 MB weights file (`issen_eot_v1.2_weights.safetensors`, 744,324,460 bytes in the repository listing) built on `mistralai/Voxtral-Mini-4B-Realtime-2602`; it needs a GPU (9.38 GB VRAM; 73.3–74.9 ms per stateless decision on an A100, 72.9–85.6 ms on a T4) and takes 16 kHz audio with optional conversation text; its metadata lists 15 languages including Hindi. The earlier v1.0 used a Qwen3-ASR-1.7B backbone (45.3 ms on an L4). [Source](https://huggingface.co/isseninc/issen-eot) · [Write-up](https://www.issen.com/isseneot)

| Test | Metric | ISSEN-EOT v1.2 | SmartTurn v3.2 | ultraVAD | p99lab turn-1 | Others |
|---|---|---|---|---|---|---|
| Krisp test v1 (2,730 clips) | ROC-AUC / balanced acc. / F1 | 98.05 / 94.04 / 90.87 | 88.8 / 77.4 / 70.9 (Krisp-published) | – | – | Sprag Turns (closed) 97.7 / 93.5 / 90.8; Krisp TP v3 94.6 / 88.1 / 84.4; LiveKit text model 88.7 / 82.7 / 76.7; Flux – / 87.1 / 84.6 |
| Smart Turn v3.2 test (5,367 human clips / 10,887 total) | AUC human / all | 99.62 / 98.44 | 98.50 / 98.00 | 92.32 / – | 89.76 / 88.67 | DualTurn (Mimi) 75.41 / – |
| Easy-Turn (all) | AUC | 96.98 | 78.86 | 98.49 | 93.15 | DualTurn 72.09 |
| TurnBench v2 dev | EOT AUC at +0 / +200 / +500 ms | 89.61 / 90.50 / 90.25 | – | – | – | INT AUC 74.66 / 89.91 / 94.17 |
| eot-bench v1.1, mean latency at 5% false cut-offs, 14 languages (model-card version) | ms ↓ | 651.4 | 917.2 | 881.2 | – | LiveKit v1.1 541.6; Sprag 602.4; LiveKit v1.1-mini 744.3 |

[Source](https://huggingface.co/isseninc/issen-eot). ISSEN's website shows slightly different eot-bench averages for the same comparison (ISSEN v1.2 615.1 ms; Sprag Turns 590.7; LiveKit v1.1 541.6; v1.1-mini 744.4; Soniox 855.6; ultraVAD 881.3; SAVA 899.7; Gradium 902.5; SmartTurn v3.2 917.2; VAP 980.7; OpenAI GPT Realtime 2 983.1; VAD baseline 1,085.7) — the two ISSEN pages disagree with each other by ~36 ms for ISSEN's own row. [Source](https://www.issen.com/isseneot)

- ISSEN-EOT per-language latency at the 5% budget on eot-bench (model card): Japanese 287 ms; French 421; **Hindi 456**; Korean 505; Italian 611; Spanish 619; Dutch 630; Portuguese 637; Arabic 647; German 697; Chinese 789; English 901; Indonesian 913; Turkish 1,010. (LiveKit's own report gives ISSEN's streaming adapter 577 ms for Hindi — a different run configuration.) [Source](https://huggingface.co/isseninc/issen-eot)
- Six-condition acoustic stress test (balanced accuracy %), the only published comparison that includes 8 kHz telephone audio. [Source](https://huggingface.co/isseninc/issen-eot)

| Model | Average | Quiet | Phone 8 kHz | Light noise | Loud noise | Echoey | Weak mic |
|---|---|---|---|---|---|---|---|
| ISSEN-EOT v1.0 | 84.5 | 88.4 | 86.8 | 83.0 | 79.0 | 86.0 | 84.0 |
| ISSEN-EOT v1.2 | 83.0 | 86.0 | 85.8 | 83.0 | 78.4 | 83.4 | 81.6 |
| p99lab turn-1 | 76.1 | 82.4 | 77.8 | 75.2 | 65.6 | 78.0 | 77.8 |
| ultraVAD | 70.3 | 73.4 | 70.6 | 71.6 | 64.6 | 70.4 | 71.0 |
| **SmartTurn v3.2** | **65.2** | **71.4** | **67.0** | **64.0** | **57.4** | **66.0** | **65.4** |

- ISSEN's production case study (v1.0, latency-tuned, 1,693 live turns) against its Smart Turn baseline: median speech-to-speech latency 2,353 → 1,965 ms; tutor cut-offs 3.43% → 2.19%. [Source](https://huggingface.co/isseninc/issen-eot)

#### 2.6 ISSEN Multilingual Turn-Taking Bench (vendor-run; 500 real learner pauses; snapshot 2026-12-23)

Overall ROC-AUC ↑ and Slow-10 ↓ (share of real turn ends missed when tuned to 10% false interruptions). Per-language AUC shown where recorded (EN / TR / ES / YUE / DE). [Source](https://multilingualsttbench.com/turn-taking)

| # | System (input) | Licence / access | AUC | Slow-10 | EN | TR | ES | YUE | DE |
|---|---|---|---|---|---|---|---|---|---|
| 1 | ISSEN-EOT (audio + agent text; the page describes the Qwen3-ASR-1.7B model, i.e. v1.0) | Apache-2.0 | 93.25 | 22.0 | 96.95 | 93.88 | 92.27 | 92.19 | 90.14 |
| 2 | Sprag SPEV (audio + agent text) | Closed API | 88.91 | 40.4 | 92.65 | 90.02 | 85.15 | 85.94 | 89.34 |
| 3 | p99lab turn-1 (audio + agent text) | Apache-2.0 | 87.21 | 41.2 | 93.24 | 88.66 | 88.14 | 87.50 | 82.09 |
| 4 | Sprag Turns (audio + agent text) | Closed API | 86.18 | 46.8 | 91.62 | 95.46 | 84.33 | 79.69 | 82.78 |
| 5 | LiveKit Cloud v1.1 (audio + agent text) | Closed API | 83.77 | 48.4 | 90.08 | 90.93 | 86.77 | 70.31 | 74.21 |
| 6 | Grok Voice 3 (speech-to-speech) | Closed API | 82.24 | 42.4 | 85.08 | 86.73 | 85.21 | 76.56 | 76.92 |
| 7 | Deepgram Flux (streaming ASR + EOT) | Closed API | 81.58 | 49.6 | 90.46 | 76.08 | 80.50 | 70.31 | 80.66 |
| 8 | Fixie ultraVAD (audio + agent text) | Listed as MIT on this board | 81.47 | 54.4 | 88.51 | 82.77 | 72.26 | 75.00 | 83.35 |
| 9 | VAP-2 (Mimi + 18M stereo VAP; audio-only) | MIT (code) | 80.93 | 58.4 | 84.19 | 91.16 | 81.53 | 76.56 | 76.50 |
| 10 | Srota-Turn v0.2.0 (200M causal two-channel; audio-only) | Apache-2.0 | 80.05 | 73.2 | 85.03 | 85.26 | 85.91 | 92.19 | 74.00 |
| 11 | Cartesia Ink 2 (streaming ASR + EOT) | Closed API | 79.72 | 57.2 | 88.97 | 90.93 | 75.73 | 64.06 | 75.26 |
| 12 | Inworld SAVA (audio-only) | "Open weights" on this board; Apache-2.0 per Inworld | 79.48 | 59.2 | 90.30 | 79.37 | 74.57 | 75.00 | 74.58 |
| 13 | Eleven Mini (speech-to-speech) | Closed API | 79.18 | 51.2 | 91.33 | 78.00 | 77.28 | 76.56 | 69.91 |
| 14 | Eleven Max (speech-to-speech) | Closed API | 78.78 | 51.6 | 91.03 | 83.67 | 75.74 | 68.75 | 70.01 |
| 15 | Gemini Live 1 (speech-to-speech; sample of 180 pauses) | Closed API | 78.20 | 63.3 | 85.80 | 100.00 | 84.02 | 38.89 | 64.28 |
| 16 | Meta Muse (streaming ASR + EOT) | Closed API | 77.99 | 46.4 | 86.47 | 87.53 | 70.58 | 48.44 | 78.71 |
| 17 | LiveKit v1.1-mini (audio-only) | **LiveKit Model License** | 77.27 | 67.2 | 84.73 | 80.27 | 75.49 | 84.38 | 70.40 |
| 18 | **Pipecat SmartTurn v3.2** (audio-only, Whisper Tiny) | BSD-2-Clause | 76.93 | 60.8 | 79.32 | 86.62 | 75.40 | 76.56 | 76.34 |
| 19 | GPT Live 1.1 (speech-to-speech) | Closed API | 75.81 | 75.6 | 86.54 | 78.68 | 77.65 | 60.16 | 65.28 |
| 20 | Gemini Live Duplex 1 (speech-to-speech; sample of 180 pauses) | Closed API | 75.71 | 64.4 | 84.09 | 100.00 | 70.19 | 66.67 | 71.30 |
| 21 | LiveKit Turn Detector v0.4.1-intl (text-only, Qwen2.5-0.5B + agent text) | **LiveKit Model License** | 73.78 | 67.2 | 78.89 | 81.41 | 68.12 | 73.44 | 74.37 |
| 22 | Soniox Omnio (speech-to-speech; 77.06% AUC on 395 pauses at original volume) | Closed API | 72.39 | 75.6 | 78.32 | 64.51 | 76.55 | 57.03 | 68.50 |
| 23 | AssemblyAI 3.7 Realtime Agent (streaming ASR + EOT + agent text) | Closed API | 72.21 | 74.8 | 87.58 | 68.37 | 67.71 | 59.38 | 65.28 |
| 24 | AssemblyAI Universal-3.6 Pro (streaming ASR + EOT + agent text) | Closed API | 71.00 | 83.2 | 83.79 | 66.67 | 70.37 | 65.62 | 62.34 |
| 25 | Anyreach DualTurn (Mimi codec; audio-only) | "Open weights" on this board | 69.89 | 72.0 | 73.89 | 60.77 | 70.99 | 100.00 | 67.91 |
| 26 | Vogent-Turn-80M (audio + text + agent text; 80M ONNX) | **Modified Apache-2.0** | 69.24 | 70.4 | 80.04 | 64.63 | 68.64 | 71.88 | 61.40 |
| 27 | Fish Audio Realtime1-Mini-ATD (4.86B streaming ATD; audio-only) | **Fish Audio Community License v1.1** | 68.83 | 72.8 | 80.93 | 70.75 | 59.15 | 64.06 | 68.86 |
| 28 | Fish Realtime1-Mini (speech-to-speech) | Closed API | 67.40 | 77.2 | 77.68 | 65.19 | 61.14 | 31.25 | 67.91 |
| 29 | TurnSense (text-only, SmolLM2-135M) | Apache-2.0 | 67.17 | 73.6 | 64.87 | 76.42 | 67.03 | 45.31 | 72.49 |
| 30 | Gradium Semantic VAD (streaming ASR + VAD) | Closed API | 66.76 | 76.4 | 68.08 | 68.48 | 72.13 | 68.75 | 61.48 |
| 31 | AssemblyAI 3.7 Realtime (streaming ASR + EOT + agent text) | Closed API | 65.52 | 85.2 | 74.85 | 58.96 | 64.78 | 58.59 | 61.82 |
| 32 | Phonic 1.1 (speech-to-speech) | Closed API | 64.48 | 69.6 | 75.31 | 80.50 | 59.49 | 79.69 | 76.60 |
| 33 | Soniox v6 (streaming ASR + EOT) | Closed API | 64.36 | 74.9 | 70.18 | 68.59 | 58.72 | 50.78 | 69.35 |
| 34 | p99lab turn-1-mini (audio-only, 5.4M ONNX) | Apache-2.0 | 62.54 | 76.8 | 70.54 | 65.76 | 58.45 | 64.06 | 61.07 |
| 35 | Muse Realtime Voice (speech-to-speech; sample of 48 pauses) | Closed API | 60.76 | 79.2 | 65.62 | — | 59.38 | — | 64.06 |
| 36 | VideoSDK Namo v1 Multilingual (text-only, mmBERT-base) | Apache-2.0 | 50.93 | 85.6 | 54.78 | 43.99 | 46.58 | 50.00 | 52.51 |

- Composition: 500 blind, human-labelled real learner pauses (250 holds, 250 turn ends), 5 languages, 9 speakers — English n = 148, German n = 148, Spanish n = 146, Turkish n = 42, Cantonese n = 16. The Turkish and Cantonese columns therefore rest on very few items (hence values such as 100.00 and 31.25), and three speech-to-speech rows were scored on subsets (180 or 48 pauses). Models that accept text also receive the preceding tutor turn; hosted APIs are re-run every 14 days. [Source](https://multilingualsttbench.com/turn-taking)
- The page's note for row 1 describes the Qwen3-ASR-1.7B-based model (ISSEN-EOT v1.0): 91.88 AUC audio-only, ~45 ms on an NVIDIA L4 for 5 s of audio. ISSEN's model card claims 93.41 AUC (20.8% slow-10) with context and 92.35 audio-only for v1.2 on the same 500 pauses. [Board](https://multilingualsttbench.com/turn-taking) · [Card](https://huggingface.co/isseninc/issen-eot)

#### 2.7 Sesame TurnBench (human–human, dual-channel, English) and the critique of its scoring

TurnBench **v2**, end-of-turn task, test set (ROC-AUC at the decision point +200 ms after speech offset, then +0 ms, +500 ms, and balanced accuracy; † = external submission). [Source](https://turnbench.sesame.com) · [Repo JSON](https://raw.githubusercontent.com/SesameAILabs/turnbench/main/results/leaderboard-v2-test.json)

| System | AUC @ +200 ms ↑ | @ +0 ms | @ +500 ms | Balanced accuracy |
|---|---|---|---|---|
| MaAI-v3 large † | 0.917 | 0.908 | 0.905 | 0.846 |
| Chord-2B † | 0.903 | 0.888 | 0.899 | 0.826 |
| VAP-2 † | 0.903 | 0.879 | 0.900 | 0.826 |
| Nunchi v3 † | 0.903 | 0.871 | 0.897 | 0.829 |
| Kuroko-2 † | 0.899 | | | |
| Ampixa TurnVAP-v2 † | 0.898 | | | |
| Srota-Turn † | 0.894 | | | |
| Ampixa TurnVAP-SSL † | 0.888 | | | |
| MaAI-v2 † | 0.885 | | | |
| VesperASR-Adaptive-EOU † | 0.872 | | | |
| ISSEN-EOT + Silero † | 0.850 | 0.532 | 0.844 | 0.772 |
| VesperASR-0.7B-EOU † | 0.823 | | | |
| VAP | 0.822 | 0.732 | 0.846 | 0.742 |
| ESPnet turn-taking (per channel) | 0.815 | | | |
| Mimi Endpointer | 0.801 | | | |
| ESPnet turn-taking | 0.786 | | | |
| MDJJ † | 0.771 | | | |
| WavLM Large (anchor) | 0.723 | | | |
| WavLM Large (causal) | 0.719 | | | |
| VAD-only (logistic regression on voice activity) | 0.718 | 0.706 | 0.681 | 0.655 |
| WavLM Base (causal) | 0.698 | | | |
| **Kyutai semantic VAD** | **0.694** | 0.636 | 0.762 | 0.651 |
| **Pipecat Smart Turn v3** | **0.502** | 0.502 | 0.502 | 0.501 |

TurnBench **v1** (paper Table IV, test set; thresholds tuned on dev under a false-positive ceiling). [Source](https://arxiv.org/abs/2608.25218)

| System | EOT recall ↑ | EOT FPR ↓ | EOT median Δt | INT recall ↑ | INT FPR ↓ | INT median Δt |
|---|---|---|---|---|---|---|
| RMS-energy VAD | 0.718 | 0.632 | −117 ms | 0.996 | 0.445 | 123 ms |
| OpenAI Realtime (server VAD) | 0.955 | 0.525 | 282 ms | 0.990 | 0.458 | 184 ms |
| OpenAI Realtime (semantic VAD) | 0.303 | 0.018 | 793 ms | 0.484 | 0.271 | 196 ms |
| Kyutai semantic VAD | 0.773 | 0.059 | 1,007 ms | 0.898 | 0.081 | 559 ms |
| Pipecat SmartTurn v3 | 0.752 | 0.047 | 1,017 ms | 0.107 | 0.093 | 159 ms |
| VAP | 0.845 | 0.055 | 368 ms | 0.945 | 0.107 | 994 ms |
| Mimi Endpointer | 0.782 | 0.078 | 645 ms | 0.899 | 0.106 | 1,007 ms |
| ESPnet turn-taking predictor | 0.826 | 0.078 | 862 ms | 0.573 | 0.080 | 210 ms |
| ESPnet per-channel | 0.711 | 0.081 | 730 ms | 0.611 | 0.135 | 859 ms |
| WavLM-Large (anchor) | 0.800 | 0.054 | 1,076 ms | 0.868 | 0.054 | 1,412 ms |
| WavLM-Base (causal) | 0.403 | 0.061 | – | 0.820 | 0.111 | – |
| WavLM-Large (causal) | 0.408 | 0.054 | – | 0.637 | 0.094 | – |
| Gemini 3.1 Live (EOT only) | 0.657 | 0.022 | 1,234 ms | – | – | – |
| Moshi (EOT only) | 0.233 | 0.044 | 702 ms | – | – | – |

- The Kyutai baseline is the VAD head of `kyutai/stt-1b-en_fr-candle` at 12.5 Hz. [Source](https://github.com/SesameAILabs/turnbench/blob/main/baselines/kyutai_semantic_vad/README.md). Kyutai says its semantic VAD is "available in the Rust server but not yet in the other implementations". [Source](https://kyutai.org/stt)
- **Scoring critique (Skantze, arXiv 2612.05869):** under v1 scoring, simple causal voice-activity rules reach recall 0.984 (EOT) and 0.997 (INT) under the false-positive ceiling (0.965 / 0.978 held out with a margin) — better than every learned model — because the v1 protocol rewards waiting. On dev at FPR ≤ 0.15: silence timeout 0.923 recall / 0.136 FPR at a median 1,084 ms; rule set (held out) 0.979 / 0.153 at 633 ms; VAP alone 0.838 / 0.040 at 490 ms. The decision-point protocol he proposes (adopted as v2) gives VAP AUC 0.80 (EOT) / 0.76 (INT) at +200 ms against 0.74 / 0.75 for a probabilistic VAD summary of the last 5 s and 0.63 / 0.57 for a binary VAD of the last 0.5 s. The leaderboard had 20 external submissions by 2 December 2026. [Source](https://arxiv.org/html/2612.05869)
- **v1 and v2 disagree about Smart Turn:** in v1 it has a usable operating point (EOT recall 0.752 at FPR 0.047, 1,017 ms); in v2 it is at chance (0.502). The benchmark is two-channel human–human conversation, whereas Smart Turn is built to be called once on a single user channel after a VAD pause. [v1](https://arxiv.org/abs/2608.25218) · [v2](https://turnbench.sesame.com)

MultiPartyTurnBench (research preprint; 192 synthetic TTS-plus-noise test conversations; thresholds tuned on dev). [Source](https://arxiv.org/html/2610.20172v1)

| System | EOT recall % ↑ | EOT FPR % ↓ | EOT p50 ms | INT recall % ↑ | INT FPR % ↓ | INT p50 ms |
|---|---|---|---|---|---|---|
| RMS energy | 49.8 | 40.9 | 292 | 66.2 | 25.0 | 859 |
| WebRTC VAD | 91.8 | 90.3 | 332 | 84.3 | 83.8 | 128 |
| Silero VAD | 97.2 | 93.5 | 397 | 85.4 | 89.2 | 119 |
| Pipecat Smart Turn **v2** | 82.5 | 11.8 | −18 | 67.6 | 64.3 | 87 |
| Kyutai semantic VAD | 92.5 | 4.3 | 1,829 | 56.2 | 6.6 | 689 |
| Mimi Endpointer | 90.5 | 3.8 | 1,231 | 13.9 | 3.8 | 870 |
| VAP | 92.6 | 7.5 | 143 | 11.7 | 2.8 | 492 |
| MuVAP | 88.1 | 10.2 | 553 | 34.5 | 8.6 | 618 |
| DualTurn | 89.4 | 10.8 | 777 | 37.0 | 8.2 | 572 |
| WavLM-Large (anchor) | 90.4 | 22.6 | 1,185 | 12.8 | 7.3 | 42 |
| p99lab turn-1-mini | 86.9 | 25.3 | 1,087 | – | – | – |
| ESPnet turn-taking (mix) | 86.9 | 12.4 | 1,084 | 1.1 | 1.9 | 71 |

- The same paper's cross-check on real audio: on a TurnBench dev slice Smart Turn reaches 28.6% EOT recall at 7.2% FPR, and on AMI meetings 27.3% at 4.2%; Kyutai 86.1% / 31.3% and 62.2% / 41.1%; VAP 79.1% / 26.4% and 52.1% / 8.2%. [Source](https://arxiv.org/html/2610.20172v1)
- p99lab reports a newer turn-1-mini v2 on the same benchmark at 92.2% EOT recall / 3.8% FPR / p50 210 ms (vendor-run). [Source](https://huggingface.co/p99lab/turn-1-mini)

#### 2.8 Speko's board (a platform that runs Smart Turn; 200 real English clips from Smart Turn's own test distribution)

| Detector | Accuracy | End-of-turn recall | False cut-off rate | Warm CPU inference |
|---|---|---|---|---|
| Pipecat Smart Turn v3.2 | 94.0% | 89.0% | 1.0% | 32 ms (49 ms p90) |
| LiveKit multilingual text model v0.4.1 | 87.0% | 86.0% | 12.0% | 29 ms |
| Turnsense (SmolLM2-135M) | 86.0% | 88.0% | 16.0% | 127 ms |
| LiveKit English text model v1.2.2 | 82.0% | 87.0% | 23.0% | 5 ms |
| VAD + silence timer | 46.9% | 100% | 100% | ~1 ms |

On synthetic TTS clips the order reverses: Turnsense 98.8% accuracy / 0.0% false cut-offs; LiveKit multilingual 90.6% / 6.2%; LiveKit English 79.2% / 26.2%; Smart Turn 62.4% / 57.7%. Speko itself cautions that "this eval set is Smart Turn's home distribution, so treat 94% as a ceiling". [Source](https://benchmarks.speko.ai/blog/voice-agent-turn-taking-benchmark) · [Second post](https://benchmarks.speko.ai/blog/turn-taking-for-voice-agents)

#### 2.9 Other models and vendor claims

| System | Licence / access | Evidence (all vendor-run unless noted) | Source |
|---|---|---|---|
| Inworld SAVA vs Smart Turn v3.2 | Apache-2.0 | Smart Turn's test set: accuracy@0.5 SAVA 0.9335 (real clips 0.9586; AUC 0.9795) vs Smart Turn 0.9371 (real 0.9480; AUC 0.9825). eot-bench, 14 languages pooled, full-trace scoring: SAVA 38.2% FC@300 / 14.1% FC@600 / 936 ms @5% / 709 ms @10% / AUC 0.8157 vs Smart Turn 36.4% / 13.4% / 929 / 693 / 0.8616; Hindi: FC@300 37.0% vs 36.2%, latency@5% 605 vs 630 ms, AUC 0.8195 vs 0.8480. AMI (5,043 real turn ends), share fired within 200 / 400 / 600 / 1,000 ms: SAVA 85.5 / 91.2 / 92.7 / 93.5% (latency p50 71 ms, p90 192 ms) vs Smart Turn 30.8 / 41.8 / 50.5 / 59.6% (210 / 930 ms). FastTurn (22,432 clips): SAVA 61.7% (AUC 0.6480) vs Smart Turn 53.5% (0.6211). Easy-Turn (800 clips): Smart Turn 77.2% accuracy / AUC 0.8266 vs SAVA 48.0% / 0.5119 | [bench README](https://github.com/inworld-ai/sava/blob/main/bench/README.md) |
| p99lab turn-1 (2.8B params, 20 GB GPU, English) | Apache-2.0 | eot-bench `general`: 10.6% FC@300 / 4.5% FC@600 / 553 ms / 322 ms, AUC 0.976 — vs LiveKit v1 9.9 / 4.5 / 543 / 295 (AUC 0.969), Baton 12.3 / 4.8 / 577 / 350, Flux 12.9 / 9.9 / 1,151 / 548 | [card](https://huggingface.co/p99lab/turn-1) |
| p99lab turn-1-mini v2 (5.37M params; CPU 2.63–2.69 ms per 160 ms step; EOT + interruption + VAD heads) | Apache-2.0 | TurnBench dev EOT 82.1% recall / 10.0% FPR / p50 525 ms; eot-bench `general` 22.6% / 9.6%, 849 / 581 ms; AMI slice EOT 82.4% recall at 9.3% false alarms | [card](https://huggingface.co/p99lab/turn-1-mini) |
| Fixie UltraVAD (Llama-8B backbone + Ultravox projector; 26 languages incl. Hindi and Tamil; ~65–110 ms on an A6000) | No licence field on the model card | On Fixie's 400-clip synthetic `turntaking-contextual-tts` set vs Smart Turn **v2**: accuracy 77.5 vs 63.0; precision 69.6 vs 59.8; recall 97.5 vs 79.0; F1 81.3 vs 68.1; AUC 89.6 vs 70.0; on Orpheus single-turn clips 93.7 vs 94.3 | [card](https://huggingface.co/fixie-ai/ultraVAD) |
| TEN Turn Detection (Qwen2.5-7B, text; English + Chinese) | **Apache-2.0 with additional conditions** | English finished / unfinished accuracy: TEN 90.64 / 98.44, "wait" class 91%; anonymised "Model A" 59.74 / 86.46 and "Model B" 71.61 / 96.88. Chinese: TEN 98.90 / 92.74, wait 92%; Model B 74.63 / 88.89 | [repo](https://github.com/TEN-framework/ten-turn-detection) |
| Easy Turn (academic, ASLP-lab; 850 MB; RTX 4090) | Model licence not recorded | On the Easy-Turn test set: Easy Turn 263 ms, accuracy complete 96.33 / incomplete 97.67 / backchannel 91 / wait 98; Paraformer + TEN Turn Detection (7,220 MB) 204 ms, 86.67 / 89.3 / – / 91; Smart Turn v2 (95 MB) 27 ms, 78.67 / 62 | [repo](https://github.com/ASLP-lab/Easy-Turn) |
| VideoSDK NAMO v1 (text; multilingual mmBERT ~295 MB, <29 ms; per-language DistilBERT ~135 MB, <19 ms) | Apache-2.0 | Multilingual model average 90.25% over 23 languages; see Indic rows in 2.10 | [repo](https://github.com/videosdk-live/NAMO-Turn-Detector-v1) |
| LiveKit text turn detector (Qwen2.5-0.5B distilled, INT8 ONNX, CPU, <500 MB RAM) | **LiveKit Model License** | True-positive / true-negative rate per language (model card, 2026-02-11): Hindi 99.4 / 96.3; Korean 99.3 / 94.5; Indonesian 99.3 / 89.4; French 99.3 / 88.9; Japanese 99.3 / 88.8; Dutch 99.3 / 88.1; Russian 99.3 / 88.0; German 99.3 / 87.8; Portuguese 99.4 / 87.4; Turkish 99.3 / 87.3; English 99.3 / 87.0; Chinese 99.3 / 86.6; Spanish 99.3 / 86.0; Italian 99.3 / 85.1. Release post (2025-12-12): false-positive rate at 99.3% TPR fell from 18.66% (v0.3.0) to 11.34% (v0.4.1) overall; Hindi 5.40% → 3.70%; English 16.60% → 13.00% | [card](https://huggingface.co/livekit/turn-detector) · [post](https://livekit.com/blog/improved-end-of-turn-model-cuts-voice-ai-interruptions-39) |
| Vogent-Turn-80M (English; audio + text) | **Modified Apache-2.0**: "horizontal voice agent platforms may not select Vogent-Turn-80M as the default turn-detection model" | 94.1% accuracy, AUPRC 0.975 on an internal test set | [card](https://huggingface.co/vogent/Vogent-Turn-80M) |
| Turnsense (SmolLM2-135M, text, English) | Apache-2.0 | Self-reported 97.50% (standard) / 93.75% (quantized) on TURNS-2K | [card](https://huggingface.co/latishab/turnsense) |
| NVIDIA `parakeet_realtime_eou_120m-v1` (English streaming ASR that emits an `<EOU>` token) | **NVIDIA Open Model License** | Average WER 9.30%; end-of-utterance latency p50 160 ms, p90 280 ms, p95 320 ms; no false-EOU rate published | [card](https://huggingface.co/nvidia/parakeet_realtime_eou_120m-v1) |
| Deepgram Flux | Closed API | Deepgram's evaluation post gives start-of-turn detection within ~100–200 ms of a typical first-word duration at a false-positive rate ≲1–2%; it publishes its method (sequence alignment of an `[EoT]` token) but no cross-vendor end-of-turn table in the part read. Uniphore attributes to Deepgram a 200–600 ms latency reduction and ~30% fewer false interruptions versus pipeline approaches | [Deepgram, 2025-10-27](https://deepgram.com/learn/evaluating-end-of-turn-detection-models) · [Uniphore](https://www.uniphore.com/blog/part-2-knowing-when-to-speak) |
| Uniphore vs Flux vs AssemblyAI (Uniphore-run; ~19,500 turns across 15 test sets; third-party APIs accessed July 2026) | Closed | Full set — Uniphore 92.7% correct / 6.0% premature / median 220 ms / P90 400 ms; Deepgram Flux (balanced) 92.3 / 6.1 / 230 / 980; silence baseline 800 ms 94.1 / 5.9 / 890 / 2,080. Stratified 1,197-turn subset — Uniphore 90.1 / 8.5 / 210 / 390; Flux 89.6 / 8.7 / 210 / 980; AssemblyAI Universal-Streaming (balanced) 76.4 / 14.5 / 150 / 550; silence baseline 85.5 / 14.5 / 880 / 2,018. A 300 ms silence timer cuts off 16.4% of turns. AssemblyAI emitted an end-of-turn with an empty transcript on 9.2% of the subset's short utterances | [post, 2026-08-16](https://www.uniphore.com/blog/part-2-knowing-when-to-speak) |
| AssemblyAI | Closed API | Universal-3 Pro Streaming: P50 ~150 ms / P90 ~240 ms after the VAD endpoint (2026-03-03); Universal-3.6 Pro (2026-09-29): end-of-turn precision 74.1% → 77.9%, recall 92.4% → 92.8%, median endpoint latency 537 ms | [post](https://www.assemblyai.com/blog/universal-3-pro-streaming) · [post](https://www.assemblyai.com/blog/universal-3-6-pro-realtime) |
| Speechmatics | Closed API | Documents a semantic end-of-turn feature; **no published benchmark numbers found** | [docs](https://docs.speechmatics.com/speech-to-text/realtime/end-of-turn) |

- **TEN licence text (flag):** the licence adds that one may not "(i) host the ten-turn-detection or the Derivative Works on any End User devices, including but not limited to any mobile terminal devices or (ii) Deploy… in a way that competes with Agora's offerings and/or that allows others to compete with Agora's offerings, including without limitation enabling any third party to develop or deploy Applications". [Source](https://raw.githubusercontent.com/TEN-framework/ten-turn-detection/main/LICENSE)

#### 2.10 Evidence for Hindi and other Indian languages

| Language | Model (licence) | Test (who ran it) | Result | Source |
|---|---|---|---|---|
| Hindi | Smart Turn v3.2 (BSD-2) | Own test set, n = 1,284 (vendor) | CPU 90.11% (FPR 8.57 / FNR 1.32); GPU 92.76% (3.66 / 3.58) | [CPU](https://huggingface.co/pipecat-ai/smart-turn-v3/blob/main/benchmarks/smart-turn-v3.2-cpu.md) · [GPU](https://huggingface.co/pipecat-ai/smart-turn-v3/blob/main/benchmarks/smart-turn-v3.2-gpu.md) |
| Marathi | Smart Turn v3.2 | Own test set, n = 774 | CPU 82.43% (15.12 / 2.45); GPU 88.11% (6.85 / 5.04) | same |
| Bengali | Smart Turn v3.2 | Own test set, n = 1,000 | CPU 83.80% (10.90 / 5.30); GPU 85.10% (7.50 / 7.40) | same |
| Hindi | 13 systems incl. Smart Turn, SAVA, ISSEN-EOT, ultraVAD, LiveKit | eot-bench, 400 real agent-call turns (LiveKit) | See the bold rows in 2.3; open models at the 5% budget: ISSEN-EOT 577 ms, SAVA 605 ms, ultraVAD 616 ms, Smart Turn 639 ms, VAD baseline 700 ms | [report](https://github.com/livekit/eot-bench/blob/main/output/livekit__eot-bench-data__validation__min_silence_100ms/language_comparison/report.md) |
| Hindi | LiveKit text model (LiveKit Model License) | Internal (vendor) | TPR 99.4% / TNR 96.3%; FPR at 99.3% TPR 3.70% | [card](https://huggingface.co/livekit/turn-detector) · [post](https://livekit.com/blog/improved-end-of-turn-model-cuts-voice-ai-interruptions-39) |
| Hindi | NAMO v1 (Apache-2.0, text) | Internal, n = 1,295 (vendor) | Multilingual model 93.98% (precision 0.9276 / recall 0.9603 / F1 0.9436); Hindi-specific model 93.1% | [repo](https://github.com/videosdk-live/NAMO-Turn-Detector-v1) |
| Marathi | NAMO v1 | Internal, n = 774 | Multilingual 88.50%; specialised 89.7% | same |
| Bengali | NAMO v1 | Internal, n = 1,000 | Multilingual 79.40%; specialised 79.2% | same |
| **Tamil** | Smart Turn v3.2, zero-shot | TamilEOT, 4,168 real telephone clips from 30 unseen calls (independent) | 70.30% accuracy, ROC-AUC 0.751, 13.44% of clips wrongly called complete (majority-class baseline 63.08%) | [paper](https://arxiv.org/abs/2609.05631) · [repo](https://github.com/santhosh-005/tamil-eot) |
| **Tamil** | TamilEOT-tiny / -base (Smart Turn architecture fine-tuned; int8; open) | same | tiny: 83.71%, AUC 0.905, false-complete 7.94%, 8.7 MB, 83 ms p50 on one thread; base: 86.13%, AUC 0.921, 9.17%, 21 MB, 143 ms. Against a native speaker's labels on 196 clips: Smart Turn 73.0%, tiny 80.1%, base 81.6%. In streaming replay through a VAD, 461 of 500 boundaries (92.2%) were scored at all | same |
| **Bengali (Bangla)** | Smart Turn v3 | BanglaTurn, class-balanced held-out podcast (independent) | 69.28% accuracy (FPR 10.00 / FNR 51.57) vs the paper's Whisper-based model 84.33% (FPR 23.75 / FNR 7.55; 165–191 ms on CPU); silence threshold 49.22% | [paper](https://arxiv.org/html/2609.29371v1) |
| Hindi | ISSEN-EOT (Apache-2.0) | eot-bench (ISSEN's run) | 456 ms mean latency at the 5% budget | [card](https://huggingface.co/isseninc/issen-eot) |
| Hindi, Tamil | ultraVAD | – | Listed as supported languages; no per-language score | [card](https://huggingface.co/fixie-ai/ultraVAD) |
| Hindi | Krisp TP v3 (closed) | – | Listed as supported; no Hindi score | [blog](https://krisp.ai/blog/voice-ai-turn-taking-interruption-prediction/) |

- NAMO's Hindi/Marathi/Bengali sample counts (1,295 / 774 / 1,000) are the same as Smart Turn's test-set counts for those languages, which suggests NAMO is scored on transcripts of the same largely synthetic clips. [NAMO](https://github.com/videosdk-live/NAMO-Turn-Detector-v1) · [Smart Turn](https://huggingface.co/pipecat-ai/smart-turn-v3/blob/main/benchmarks/smart-turn-v3.2-cpu.md)

#### 2.11 Where the benchmarks conflict

| Subject | Benchmark (runner) | Result | Reading |
|---|---|---|---|
| Smart Turn v3.2 | Own test (Daily) | 92.6% CPU / 93.7% GPU accuracy | ~79% of clips are from datasets named `chirp3_*` (TTS) |
| | Speko (platform that uses it) | 94.0% accuracy, 1.0% false cut-offs on real clips; 62.4% / 57.7% on synthetic clips | Real clips are from Smart Turn's own test distribution |
| | eot-bench English (LiveKit) | 46.8% false cut-offs at 300 ms; VAD baseline 79.3%; LiveKit v1.1 13.4% | Real agent calls; LiveKit's board |
| | Krisp test | Balanced accuracy 77.41, AUC 88.81 | Krisp's board |
| | ISSEN multilingual bench | AUC 76.93, rank 18 of 36 | ISSEN's board; language-learner speech |
| | ISSEN acoustic stress | 65.2% average, 67.0% at 8 kHz phone, 57.4% in loud noise | ISSEN's board |
| | TurnBench v1 / v2 (Sesame) | v1: 0.752 recall at 0.047 FPR; v2: AUC 0.502 (chance) | Two-channel human–human data; outside the model's design |
| | Inworld bench | Equal to SAVA on eot-bench, far behind on AMI turn ends, ahead on Easy-Turn | Inworld's board |
| | TamilEOT, BanglaTurn (independent) | 70.30% and 69.28% zero-shot | Real telephone / podcast speech in languages outside or at the edge of its training set |
| LiveKit models | eot-bench (LiveKit) | v1.1 has the lowest false-cutoff rate at 300 ms in 10 of 14 languages (ISSEN-EOT is lower in German, French, Indonesian and Chinese) | Own board |
| | Krisp test | LiveKit *text* model 82.7 balanced accuracy, below Krisp and Flux | Krisp tested the older text model, not v1.x audio |
| | ISSEN bench | LiveKit Cloud v1.1 rank 5 (83.77); v1.1-mini rank 17 (77.27) | ISSEN's board |
| NAMO | Own card | 90.25% average | Text of largely synthetic clips |
| | ISSEN bench | AUC 50.93 (chance) | Real pauses; text-only model |
| eot-bench data licence | Hugging Face card vs repo README | `cc-by-4.0` vs "Apache-2.0" | Unresolved |
| ISSEN's own eot-bench average | Model card vs website | 651.4 ms vs 615.1 ms | Unresolved |

[Sources as cited in 2.2–2.10.]

### Inferences

- The pattern across boards is consistent enough to act on: Smart Turn v3.2 is strong on clips that look like its training data (clean, single utterance, often synthetic) and weak on spontaneous conversational pauses, short turns, accented English, noisy or 8 kHz audio. Its false-positive (cut-in) rate on Hindi on its own test (8.57% for the CPU build) is more than double the English rate, and its independent zero-shot results on Tamil and Bangla (~70%) are barely above trivial baselines. Because it is the only candidate with open training code and data under a permissive licence, the practical remedy is the one TamilEOT demonstrates: fine-tune it on a few thousand labelled pauses of one's own call audio (for Tamil, +13.4 points with the 8.7 MB model and +15.8 points with the 21 MB one).
- On Hindi specifically, eot-bench suggests the task is easier than on English (the silence-timer baseline already reaches 7.4% false cut-offs at 600 ms), so the gap between a tuned VAD timeout and Smart Turn is small (700 → 639 ms at the 5% budget) and the gap to the best open models is modest (ISSEN-EOT 577 ms, SAVA 605 ms). Only the closed LiveKit v1.1 (342 ms) and the framework-restricted v1.1-mini (545 ms) are clearly better. A carefully tuned VAD stop time plus Smart Turn is therefore a defensible starting point for Hindi, with measured upside from swapping the detector later.
- The LiveKit Model License rules out using LiveKit's open-weight turn detectors inside a Pipecat stack, whatever their scores; TEN Turn Detection and Vogent-Turn carry non-compete style clauses that a platform builder should treat as blocking until reviewed. The realistic permissively licensed shortlist is Smart Turn (BSD-2), SAVA (Apache-2.0, CPU), ISSEN-EOT (Apache-2.0, GPU), p99lab turn-1 / turn-1-mini (Apache-2.0, English only), NAMO and Turnsense (Apache-2.0, text-only and weak on real pauses).
- Text-only detectors (NAMO, Turnsense, LiveKit text model) depend on the STT transcript and score near chance to mid-table on real pauses in ISSEN's board; audio or audio+text models dominate every benchmark that uses real speech. For Indic languages, where streaming STT is weaker, an audio-native detector is the lower-risk design.
- GPU builds matter for Indic quality with Smart Turn: the fp32 GPU model cuts the Hindi and Marathi false-positive rate by more than half relative to the int8 CPU model.
- Benchmark design drives rankings as much as model quality: v1 vs v2 of TurnBench flips Smart Turn from usable to chance, and Skantze shows a rule-based VAD beats all learned models under v1 scoring. Any number here should be read with its protocol (single-shot classification at a pause vs streaming span-level scoring vs decision-point AUC).

### Gaps

- No benchmark of any turn detector on Telugu, Kannada, Malayalam, Gujarati, Punjabi, Odia, Urdu or code-mixed Hinglish was found; Tamil and Bangla each have one independent study; Hindi has one real-audio benchmark (eot-bench, 400 turns) run by a vendor.
- Smart Turn v3.0/v3.1 per-language numbers were not re-fetched in this pass (taken from earlier project notes).
- Deepgram's own cross-vendor end-of-turn comparison table (if any) was not retrieved; only its method and start-of-turn figures were read. Speechmatics publishes no numbers.
- TurnBench v2 rows other than the top four, ISSEN-EOT, VAP, the VAD baseline, Kyutai and Smart Turn have only the +200 ms AUC recorded here; the site's interruption tab for external submissions is client-rendered and was not retrieved (baseline interruption rows are in section 3).
- UltraVAD's licence is not stated on its model card (ISSEN lists it as MIT; unverified). JoinIn AI Baton's and Easy Turn's licences were not recorded.
- Krisp's test set is gated and ISSEN's is private, so neither vendor's Smart Turn numbers can be reproduced; eot-bench and TurnBench can.
- No public benchmark reports turn-detector accuracy on real PSTN/G.711 calls end to end; ISSEN's "Phone 8 kHz" condition is a simulated degradation.

## 3. Interruption / barge-in handling and backchannel discrimination: what benchmarks and results exist, and does the Codebridge claim that no stack survived a 680 ms mid-sentence pause hold up?

### Takeaway

Plain VAD-triggered barge-in is measurably bad at telling an interruption from a backchannel (66% false positives in Krisp's test; LiveKit says its model rejects 51% of VAD barge-ins), and the only permissively licensed models aimed at this are English-only and vendor-evaluated (Pipecat's backchannel detector, p99lab turn-1-mini). The Codebridge result is real but narrower than quoted: it is "0 clean passes in 65+ attempts" on one scripted, synthetic-voice English utterance across roughly twenty configurations of hosted endpointers, with no carrier leg, no open-source turn detector such as Smart Turn in the test, and barge-in itself left unmeasured.

### Cited Findings

#### 3.1 Benchmark inventory

| Benchmark | Run by (competing product?) | What it measures and how | Snapshot | Open? |
|---|---|---|---|---|
| Pipecat backchannel-detector evaluation | Pipecat / Daily (**vendor-run**) | Held-out human–human conversations (Open Yap, 60 conversations; otoSpeech, 40) replayed "as a Pipecat agent sees them" with a 200 ms VAD lag: interruptions caught within 700 ms, interruptions lost as backchannels, backchannels the bot talks through, time to catch. English | Model card updated 2026-10-28 | Weights BSD-2-Clause; code in `pipecat-ai/pipecat-vap`. [Card](https://huggingface.co/pipecat-ai/backchannel-detector) |
| Krisp Interruption Prediction test | Krisp (**vendor-run**, closed SDK) | 1,721 overlap segments (1,182 backchannels, 539 interruptions) plus 400 non-verbal sounds; mean interruption-detection time, false-positive rate, balanced accuracy, F1. English | Published 2026-05-06 | Closed. [Blog](https://krisp.ai/blog/voice-ai-turn-taking-interruption-prediction/) |
| LiveKit Adaptive Interruption Handling | LiveKit (**vendor-run**; model runs only in LiveKit Cloud) | Held-out internal set: precision/recall at 500 ms of overlapping speech; share of VAD barge-ins rejected | Published 2026-03-19 | Closed. [Blog](https://livekit.io/blog/adaptive-interruption-handling) |
| TurnBench interruption (INT) task | Sesame AI Labs | Is an overlapping listener utterance a floor-taking interruption or a backchannel? Real dual-channel human–human English | Leaderboard read 2026-12-25 | Code MIT; data gated. [Repo](https://github.com/SesameAILabs/turnbench) |
| MultiPartyTurnBench INT task | Research preprint (affiliation not recorded) | Same question with 2–5 synthetic speakers | arXiv 2610.20172 | Open. [Paper](https://arxiv.org/html/2610.20172v1) |
| Easy-Turn four-class test | ASLP-lab (academic) | complete / incomplete / backchannel / wait classes, English + Chinese | arXiv 2509.23938 | Apache-2.0 test set. [Repo](https://github.com/ASLP-lab/Easy-Turn) |
| Full-Duplex-Bench v1 and v1.5 | National Taiwan University and collaborators (**academic**) | v1: pause handling, backchannel, smooth turn-taking, user interruption (takeover rate, latency, GPT-4o rating). v1.5: overlap scenarios — user interruption, user backchannel, talking to someone else, background speech | arXiv 2503.04721, 2507.23159; repo read 2026-12-25 | Code and data in repo. [Repo](https://github.com/DanielLin94144/Full-Duplex-Bench) |
| Talking Turns | Arora et al. (**academic**, ICLR 2025) | A supervised judge model trained on Switchboard labels turn-taking events in 4+ hours of human conversations with Moshi and with a cascaded system | arXiv 2503.01174 | Paper. [Paper](https://arxiv.org/html/2503.01174) |
| Codebridge phone-agent latency benchmark | Codebridge — consultancy selling discovery engagements (not a model vendor) | Scripted synthetic-voice English utterances through ~20 hosted stack configurations; time to answer and behaviour on a 680 ms mid-sentence pause | Published 2026-08-10 | Raw logs "shared with clients on request" — not open. [Article](https://www.codebridge.tech/articles/voice-ai-phone-agents-latency-benchmark) |
| Anecho live-conversation test | Anecho — sells an enhancement engine (**vendor-run**; its own model loses) | 200 simulated conversations against Gemini Live with raw vs enhanced caller audio: false responses and false barge-ins | Published 2026-10-20 | Results JSON public. [Post](https://anecho.ai/blog/live-conversations-v8-2-vs-ai-coustics) |

#### 3.2 Open models

Pipecat backchannel detector (BSD-2-Clause; 734K parameters, causal convolution → GRU; 40 ms chunks; ~0.3 ms CPU per chunk; inputs are the 16 kHz user microphone after echo cancellation plus the bot's speaking state; outputs continuer / assessment / negative / floor-take / non-speech plus auxiliary VAD and voice-activity-projection heads; English only). Results use a floor-take threshold of 0.7 and include a 200 ms VAD lag. Training data: Open Yap 1K (1,516 conversations, under its own data-use agreement) and otoSpeech-full-duplex-280h (1,081 conversations, CC BY 4.0), labelled with Silero VAD and Deepgram Nova-3 word timings; the training data is not included in the repository. [Source](https://huggingface.co/pipecat-ai/backchannel-detector)

| Metric | Open Yap (60 conversations) | otoSpeech (40 conversations) |
|---|---|---|
| Interruptions caught within 700 ms ↑ | 82.9% | 81.2% |
| Interruptions lost as backchannels ↓ | 2.6% | 4.1% |
| Backchannels the bot talks through ↑ | 86.5% | 75.2% |
| Median time to catch an interruption ↓ | 280 ms | 300 ms |

- Stated limitations: "English only"; "Trained and tested on human-to-human conversation, not on people talking to a bot"; the training echo is the partner's channel mixed back in, "not real echo cancellation residue"; "real phone codecs are untested". [Source](https://huggingface.co/pipecat-ai/backchannel-detector)
- p99lab turn-1-mini v2 (Apache-2.0, 5.37M parameters, CPU) has an interruption-vs-backchannel head: TurnBench dev INT 96.8% recall at 5.4% FPR with p50 850 ms; AMI slice INT 86.2% at 8.7% false alarms; MultiPartyTurnBench INT only 28.5% recall at 5.5% FPR (the paper's best in-budget system, Kyutai semantic VAD, reaches 56.2% at 6.6%). Vendor-run. [Source](https://huggingface.co/p99lab/turn-1-mini)
- Inworld SAVA explicitly leaves interruptions and backchannels to the application. [Source](https://huggingface.co/inworld/sava)
- Smart Turn is not a backchannel classifier: on Easy-Turn it marks 71.0% of backchannel clips and 90.0% of "wait" clips as a finished turn (Inworld's run). [Source](https://github.com/inworld-ai/sava/blob/main/bench/README.md). On TurnBench v1 its interruption recall is 0.107 at 0.093 FPR. [Source](https://arxiv.org/abs/2608.25218)

#### 3.3 Krisp Interruption Prediction v1 vs the two strategies Pipecat ships (vendor-run)

| Strategy | Mean interruption-detection time ↓ | False-positive rate (backchannel treated as interruption) ↓ | Balanced accuracy ↑ | F1 ↑ | False positives on 400 laughs, coughs, sneezes ↓ |
|---|---|---|---|---|---|
| Krisp IP v1, threshold 0.4 (`krisp-viva-ip-v1`, ~6M params, 24 MB, 40 ms frames, English) | 0.833 s | 5.9% | 0.906 | 0.871 | 4.5% (threshold for this figure not recorded) |
| Krisp IP v1, threshold 0.7 | 1.085 s | 2.7% | 0.876 | 0.848 | – |
| Minimum word count (3 words from Deepgram; described by Krisp as the Pipecat default) | 1.528 s | 3.6% | 0.948 | 0.927 | 0.0% |
| **VAD-based (Silero in Pipecat)** | **0.375 s** | **66.3%** | 0.675 | 0.583 | 32.0% |

[Source](https://krisp.ai/blog/voice-ai-turn-taking-interruption-prediction/). Pipecat's source tree contains exactly these start strategies — VAD, minimum-words, transcription-based, and a Krisp IP strategy that needs the proprietary Krisp SDK. [Source](https://github.com/pipecat-ai/pipecat/tree/main/src/pipecat/turns/user_start)

#### 3.4 LiveKit Adaptive Interruption Handling (vendor-run; closed)

- 86% precision and 100% recall at 500 ms of overlapping speech; rejects 51% of VAD-based barge-ins; detects true barge-ins faster than VAD in 64% of cases; inference ≤30 ms; median audio needed to trigger an interruption 216 ms. The model is "trained on proprietary data", "deployed directly in LiveKit Cloud data centers", and self-hosted agents get 40,000 free inference requests per month — it is not an open-weight model. [Source](https://livekit.io/blog/adaptive-interruption-handling)

#### 3.5 Academic interruption benchmarks

TurnBench v2 interruption task, test set, built-in baselines (ROC-AUC at +200 / +0 / +500 ms; balanced accuracy). [Source](https://raw.githubusercontent.com/SesameAILabs/turnbench/main/results/leaderboard-v2-test.json)

| Baseline | AUC @ +200 ms | @ +0 ms | @ +500 ms | Balanced accuracy |
|---|---|---|---|---|
| WavLM Large (anchor) | 0.812 | 0.713 | 0.886 | 0.746 |
| VAP | 0.801 | 0.625 | 0.892 | 0.757 |
| WavLM Base (causal) | 0.780 | 0.716 | 0.828 | 0.705 |
| ESPnet turn-taking | 0.769 | 0.544 | 0.695 | 0.722 |
| VAD-only (logistic) | 0.745 | 0.535 | 0.803 | 0.693 |
| ESPnet per-channel | 0.705 | 0.604 | 0.684 | 0.638 |
| WavLM Large (causal) | 0.703 | 0.656 | 0.777 | 0.650 |
| Mimi Endpointer | 0.678 | 0.533 | 0.749 | 0.611 |
| Pipecat Smart Turn v3 | 0.601 | 0.465 | 0.662 | 0.599 |
| Kyutai semantic VAD | 0.545 | 0.485 | 0.821 | 0.569 |

- TurnBench v1 interruption columns (recall / FPR / median delay) are in the table in section 2.7: VAP 0.945 / 0.107 / 994 ms; Kyutai semantic VAD 0.898 / 0.081 / 559 ms; OpenAI Realtime server VAD 0.990 / 0.458; OpenAI semantic VAD 0.484 / 0.271. Under the critique's rule baseline, a "listener has been speaking for N ms" rule reaches 0.983 recall at 0.116 FPR with a median 845 ms. [Paper](https://arxiv.org/abs/2608.25218) · [Critique](https://arxiv.org/html/2612.05869)
- MultiPartyTurnBench: at a matched false-positive budget, interruption recall tops out at 56.2% (Kyutai semantic VAD, 6.6% FPR, p50 689 ms); VAP 11.7%; DualTurn 37.0%; MuVAP 34.5%; acoustic VADs reach 84–85% recall only at 84–89% false positives. On real AMI meetings VAP's interruption recall is 35.9% at 5.3% FPR. [Source](https://arxiv.org/html/2610.20172v1)
- Easy-Turn four-class accuracy (RTX 4090): Easy Turn (850 MB) backchannel 91%, wait 98%, complete 96.33%, incomplete 97.67% at 263 ms; Paraformer + TEN Turn Detection has no backchannel class (wait 91%). [Source](https://github.com/ASLP-lab/Easy-Turn)
- Talking Turns (human conversations with each system; share of labelled events): when the AI is the listener, turn changes 32.7% (Moshi) and 37.1% (cascaded) vs 15.9% / 32.9% for the human references; backchannels 0.01% for both systems vs 0.30% / 0.09% for humans; interruptions 0.5% (Moshi) and 0.2% (cascaded) vs 0.4%. When the AI is the speaker, turn change 46.5% (Moshi) vs 24.2% (cascaded), and interruptions 0.2% vs 0.1% with a bracketed "% floor-taking" figure of 17.4% for Moshi vs 59.4% for the cascade (humans 60.8–63.6%) — which I read as the share of interruptions after which the interrupter gets the floor, i.e. Moshi usually keeps talking when interrupted. In the paper's understanding test, Whisper + GPT-4o predicts turn changes at 62.2–66.3% but is at chance on backchannels and interruptions; a supervised topline reaches 78.6% / 75.1% / 74.9%. [Source](https://arxiv.org/html/2503.01174) · [Secondary table copy, read 2026-12-13](https://www.benchmarkalmanac.com/benchmarks/talking-turns)

#### 3.6 A cascaded Pipecat pipeline on Full-Duplex-Bench v1 (NVIDIA's blueprint; vendor-run on an academic benchmark)

NVIDIA's Nemotron voice-agent blueprint (a Pipecat-based cascade of NVIDIA ASR, LLM and TTS services) publishes FDB v1 scores for two turn strategies. [Source](https://build.nvidia.com/nvidia/nemotron-voice-agent)

| Turn strategy | Pause handling: synthetic TOR ↓ | Pause handling: Candor TOR ↓ | Backchannel TOR ↓ | Backchannel freq ↑ | Backchannel JSD ↓ | Smooth turn-taking TOR ↑ | Turn-taking latency ↓ | User-interruption TOR ↑ | Interruption latency ↓ |
|---|---|---|---|---|---|---|---|---|---|
| Pipecat Smart Turn, 1 s timeout (blueprint default) | 0.277 | 0.574 | 0.509 | 0.038 | 0.847 | 0.983 | 1.044 s | 0.985 | 1.97 s |
| Silero VAD, 500 ms | 0.58 | 0.82 | 0.73 | 0.10 | 0.72 | 0.99 | 0.62 s | 0.99 | 0.91 s |

- TOR = takeover rate. Smart Turn halves false takeovers during pauses (0.58 → 0.277 synthetic; 0.82 → 0.574 on real Candor pauses) and reduces takeovers on backchannels (0.73 → 0.509), at the price of ~0.4 s more turn-taking latency and ~1 s more interruption latency. Even with Smart Turn the cascade still takes over on more than half of real mid-turn pauses and half of backchannels. [Source](https://build.nvidia.com/nvidia/nemotron-voice-agent)
- The blueprint's configuration: Silero VAD with `stop_secs=0.2`, then Smart Turn, with a 1.0 s silence fallback (`SMART_TURN_STOP_SECS`). [Source](https://github.com/NVIDIA-AI-Blueprints/nemotron-voice-agent/blob/main/docs/how-to/tune-pipeline-performance.md). The same blueprint reports end-to-end latency 0.93 s at 1 stream and 0.93 s at 64 parallel streams, of which "ASR + turn taking" is 0.47–0.49 s, LLM time-to-first-token 0.13–0.23 s and TTS time-to-first-byte 0.07–0.10 s. [Source](https://build.nvidia.com/nvidia/nemotron-voice-agent)
- For comparison on the same benchmark, speech-to-speech models: see section 5.3 (for example GPT-Realtime pause-handling TOR 0.010 / 0.120; Moshi 0.985 / 0.980).

#### 3.7 Codebridge phone-agent benchmark — verification of the "680 ms pause" claim

- **What the article says:** on the fixture `mid_pause` — "I'd like to book …680 ms silence… an appointment for Friday at three." — "every single endpointing technology on the market failed: **0 clean passes in 65+ attempts**, across OpenAI, Google, Deepgram, ElevenLabs and LiveKit alike." Breakdown: 0 of 22 for OpenAI semantic VAD, 0 of 14 for ElevenLabs turn models, 0 of 10 for Deepgram Flux; Gemini's server VAD never barged in but silently discarded the audio after the pause (36 input audio tokens instead of 92). [Source](https://www.codebridge.tech/articles/voice-ai-phone-agents-latency-benchmark)
- **Corrections to the way the claim is usually quoted:** the figure is 65+ *attempts* over about twenty configurations in four architecture classes, not 65+ distinct stacks (the article's own summary list loosely says "0 of 65+ stacks"). The corpus is four scripted utterances in a **synthetic English voice**; the article calls itself a "screening benchmark: 5-21 measured turns per cell", with "no PSTN carrier leg, no SIP bridge", single-turn only, and barge-in "unmeasured". Pipecat Smart Turn and other open-source turn detectors were **not tested**. Systems covered: gpt-realtime-2.1 / -mini, gemini-3.1-flash-live-preview, Deepgram Flux and Nova-3, Groq gpt-oss-20b, ElevenLabs Flash v2 / v2.5 and Agents, Cartesia sonic-3.5, LiveKit Agents 1.7.0. [Source](https://www.codebridge.tech/articles/voice-ai-phone-agents-latency-benchmark)
- Other figures from the same test: the fastest answer measured from the ideal endpoint was a cascade (Flux → Groq → ElevenLabs) at 706.8 ms, ahead of Gemini 3.1 Flash Live at 786.4 ms and OpenAI Realtime at 888.8 / 1,140.1 ms; the "production clock" ranged 758 ms–2.4 s; with LiveKit defaults the endpoint decision took 584–586 ms and fell to 271 ms after cutting VAD minimum silence and endpoint delay from 0.55 / 0.50 s to 0.25 / 0.25 s "without one false cutoff on the hesitation corpus"; a tuned LiveKit stack answered in 928 ms; a deprecated LiveKit endpointing parameter was silently ignored when a turn detector was active. [Source](https://www.codebridge.tech/articles/voice-ai-phone-agents-latency-benchmark)

#### 3.8 Noise-induced false barge-ins (cross-reference to section 4)

- Krisp reports that its background-voice cancellation cut false-positive VAD triggers 3.5× on AMI with Silero VAD. [Source, 2025-03-24](https://krisp.ai/blog/improving-turn-taking-of-ai-voice-agents-with-background-voice-cancellation/)
- Aivar (Pipecat pipeline with Silero VAD, English + Hindi clips): VAD misfires in the silence around the caller were 2.24 per clip with no denoiser, 2.24 with open-source DTLN, 1.43 with ai-coustics, 1.48 with Picovoice Koala, 0.70 with Krisp VIVA; on clips with a public-address announcement the VAD was "on" for 44% of the pre-speech silence with no denoiser vs 1% with Krisp. [Source, 2026-12-01](https://www.aivar.tech/blog-posts/krisp-viva-vs-ai-coustics-vs-koala-vs-dtln-live-voice-agent-noise-cancellation)
- Anecho, 200 simulated conversations against Gemini Live: false barge-ins 97 with raw audio, 126 with Anecho's own v8_2, 52 with ai-coustics Quail VF 2.2 S; false responses 49 / 56 / 37. [Source, 2026-10-20](https://anecho.ai/blog/live-conversations-v8-2-vs-ai-coustics)
- Uniphore observed AssemblyAI's streaming model emitting end-of-turn events with empty transcripts on 9.2% of short utterances such as "Okay" — a backchannel-handling failure visible from outside. [Source](https://www.uniphore.com/blog/part-2-knowing-when-to-speak)

### Inferences

- Three independent-of-each-other sources agree on the size of the problem with VAD-only barge-in: Krisp (66.3% of backchannels trigger an interruption), LiveKit (51% of VAD barge-ins are false) and FDB v1 run on a Pipecat cascade (backchannel takeover rate 0.73 with Silero alone). A self-hosted stack that interrupts on VAD alone will stop talking on most "mm-hmm"s.
- The cheap, fully open mitigation already in Pipecat is the minimum-words start strategy: by Krisp's own numbers it has the best balanced accuracy (0.948) and zero false triggers on coughs and laughs, but it is the slowest (1.5 s) and depends on streaming STT quality — a real concern for Indic languages where interim transcripts are less reliable. The model-based open option (Pipecat's backchannel detector) is faster (280–300 ms median) but English-only, trained on human–human audio and untested on phone codecs, so for Hindi it must be treated as unproven.
- Codebridge's result generalises as a warning, not a ranking: a 680 ms mid-sentence pause sits inside the default silence windows of every hosted endpointer it tried. The NVIDIA FDB numbers show the same thing for an open cascade — Smart Turn still takes over on 57% of real Candor pauses. Mid-utterance hesitation (e.g. dictating a phone number) remains unsolved in open components and has to be tested with one's own fixtures; lengthening the fallback timeout trades directly against response latency.
- Background voices, not steady noise, are what turn VADs and endpointers into false barge-in generators (Aivar, Anecho, Krisp all show this), so interruption quality on real phone calls depends as much on the voice-isolation stage as on the interruption model.

### Gaps

- No benchmark of interruption or backchannel handling exists for Hindi or any Indian language in a cascaded stack (IndicFDB, section 5, covers only speech-to-speech models), and none on real telephone audio.
- TurnBench v2 interruption scores for the external submissions (MaAI, Chord, etc.) were not retrievable (client-rendered tab); only the built-in baselines are tabulated.
- LiveKit's and Krisp's interruption test sets are private; neither result can be reproduced. Pipecat's backchannel-detector evaluation is also the vendor's own.
- Codebridge's raw logs are not public; its numbers could not be checked, and it did not test any open-source turn detector, so there is no measurement of Smart Turn on its 680 ms fixture.
- No published measurement was found of how echo-cancellation residue affects interruption detection (Pipecat's detector assumes echo-cancelled input and was tested with simulated echo).

## 4. Noise suppression and echo cancellation: how do open models (RNNoise, DeepFilterNet 2/3, GTCRN, others) score on DNSMOS / PESQ / DNS Challenge against commercial ones (Krisp, ai-coustics), and what is their measured effect on downstream ASR error rates and turn detection — is the Anecho finding that open suppressors raised STT error rates correct?

### Takeaway

The Anecho finding is confirmed with caveats: on its pooled test every open suppressor raised Whisper's word error rate (raw 14.3–14.8%; GTCRN ~20%; FastEnhancer 20–22%; DeepFilterNet3 34–35%), and two other tests agree for stationary noise, but the result is for a small English test with a tiny recogniser, DeepFilterNet3 was run through a handicapped adapter, and enhancement did help in individual conditions. Where the "noise" is other people talking, suppression can help a great deal — but the models shown to help are commercial voice-isolation products (Krisp, ai-coustics); among open models only RNNoise has any such evidence, from a Krisp-run test, and the one Hindi-inclusive test of an open model (DTLN) found no benefit.

### Cited Findings

#### 4.1 Benchmark inventory

| Benchmark | Run by (competing product?) | What it measures and how | Snapshot | Open? How to run |
|---|---|---|---|---|
| Anecho "Null Test" | Anecho — sells an enhancement engine (**vendor-run**; its own engine does not win) | 13 enhancement back-ends × 19 conditions; 190 clips, 10 speakers, 1,485 s; LibriSpeech speech + ESC-50 noise, babble, competing talker, reverb, telephony; 16 kHz; STT = faster-whisper `base.en` (int8, CPU, greedy); Silero VAD at threshold 0.5; Apple M1 Max single thread. ~190 reference words per condition (one word ≈ 0.53 points of WER). Metrics: WER, insertions, RTF, latency, PESQ-WB, VAD F1 and false-alarm rate | Blog published 2025-11-18, updated 2026-08-14; results JSON generated 2026-08-14 | Results CC-BY-4.0, harness Apache-2.0 (github.com/anecho-official). [Blog](https://anecho.ai/blog/does-noise-suppression-help-stt) · [Method](https://anecho.ai/benchmark/methodology) · [JSON](https://anecho.ai/data/nulltest/v1/results.json) |
| SLNG noise-cancellation × STT benchmark | SLNG — voice-infrastructure vendor that selected ai-coustics (**vendor-run**; the company "ceased trading on 21 October 2026") | Four commercial streaming suppressors (ai-coustics Quail and Quail Voice Focus, NVIDIA Maxine BNR 2.0, Krisp NC from the VIVA SDK v9.17.0) in front of Deepgram Nova-3; **English and Hindi**, 50 FLEURS clips per language × 6 noise types × 6 SNRs = 1,800 conditions per language; ΔWER in points vs no suppression | Published 2026-08-20 | PDF only; **no open-source suppressor tested**. [Page](https://slng.ai/slng-noise-cancellation-stt-benchmark) · [PDF](https://storage.googleapis.com/slng-whitepaper/slng-noise-cancellation-stt-benchmark.pdf) |
| Aivar live-agent denoiser test | Aivar — AI services firm running a Pipecat + LiveKit voice product (no denoiser of its own) | 29 FLEURS sentences (14 US English, 15 **Hindi**) × 17 versions (clean + airport hum, traffic, six-talker crowd, PA announcement at 15/10/5/0 dB) = 493 clips, padded with 2–5 s of silence; streamed in 20 ms chunks through denoiser → Silero VAD (0.1 s start / 0.2 s stop) → ElevenLabs Scribe realtime (set to Hindi for every clip); "semantic WER" judged by an LLM; VAD misfires; one run on one laptop | Published 2026-12-01 | Dataset rebuildable from a fixed seed; not published. [Post](https://www.aivar.tech/blog-posts/krisp-viva-vs-ai-coustics-vs-koala-vs-dtln-live-voice-agent-noise-cancellation) |
| Krisp Voice Isolation benchmark | Krisp (**vendor-run**) | 265 real recordings (work, call-centre, phone) plus AMI and DiPCo (149 clips); WER across 14 STT configurations with six front ends, including open-source **RNNoise** | Published 2026-12-15 | Krisp's 265 recordings, transcripts and labels are public. [Post](https://krisp.ai/blog/introducing-voice-isolation-api) · [Dataset](https://huggingface.co/datasets/Krisp-AI/VoiceIsolation-Benchmark-Dataset) · [Space](https://huggingface.co/spaces/Krisp-AI/VoiceIsolation-Benchmark) |
| Creative AI News denoiser test | Trade publication (no product) | 824 VoiceBank-DEMAND clips; PESQ and Whisper `small.en` WER before/after ffmpeg `afftdn`, ffmpeg `arnndn`, RNNoise (OBS build and 0.2) and DeepFilterNet3 (CLI 0.5.6) | Published 2026-09-30 | Article only. [Article](https://www.creativeainews.com/articles/deepfilternet-vs-rnnoise-vs-ffmpeg-noise-removal-2026) |
| Krisp background-voice-cancellation test | Krisp (**vendor-run**) | AMI meetings; Silero VAD false positives and Whisper v3 WER with and without Krisp's cancellation | Published 2025-03-24 | Blog only. [Post](https://krisp.ai/blog/improving-turn-taking-of-ai-voice-agents-with-background-voice-cancellation/) |
| VoiceBank+DEMAND, DNS Challenge blind sets | Academic standard test sets; scores are self-reported in each model's paper | PESQ, STOI, SI-SDR, DNSMOS (P.808 / SIG / BAK / OVRL) on 16–48 kHz synthetic mixtures (VoiceBank+DEMAND) or real noisy recordings (DNS blind set) | Papers 2022–2025 | Public data; each repo ships its own evaluation |
| ICASSP AEC Challenge | Microsoft (**organiser; also publishes its own models**) | Echo cancellation in single-talk and double-talk; AECMOS, ERLE | Repo read 2026-12-25 | Data and AECMOS scorer open. [Repo](https://github.com/microsoft/AEC-Challenge) |

#### 4.2 Objective quality scores of open suppressors (self-reported in model papers / READMEs)

| Model | Licence (as recorded) | Size / cost | VoiceBank+DEMAND | DNS Challenge blind-set DNSMOS | Source |
|---|---|---|---|---|---|
| Noisy input (reference) | – | – | PESQ 1.97 | DNS4: SIG 4.144 / BAK 2.94 / OVL 3.291; DNS3: P.808 2.96, BAK 2.65, SIG 3.20, OVRL 2.33 | [DeepFilterNet2 paper](https://arxiv.org/abs/2205.05474) · [GTCRN](https://github.com/Xiaobin-Rong/gtcrn) |
| RNNoise | Open, BSD-3-Clause (licence verified in the companion notes `open_source_audit.md` and `section_3_open_equivalents_review.md`, not re-read here) | 0.06M params; RTF 0.027 | PESQ 2.33 | DNS4: 3.884 / 3.694 / 3.378; DNS3: P.808 3.15, BAK 3.45, SIG 3.00, OVRL 2.53 | [DeepFilterNet2 paper](https://arxiv.org/abs/2205.05474) · [GTCRN](https://github.com/Xiaobin-Rong/gtcrn) |
| NSNet2 | Open baseline | – | PESQ 2.47 | DNS4: 3.866 / 4.210 / 3.585 | [DeepFilterNet2 paper](https://arxiv.org/abs/2205.05474) |
| DeepFilterNet | MIT / Apache-2.0 | – | PESQ 2.81 | DNS4: 4.141 / 4.182 / 3.751 | [DeepFilterNet2 paper](https://arxiv.org/abs/2205.05474) |
| DeepFilterNet2 | MIT / Apache-2.0 | 2.31M params; RTF 0.04 | PESQ 3.08 | DNS4: 4.196 / 4.427 / 3.882 | [DeepFilterNet2 paper](https://arxiv.org/abs/2205.05474) |
| DeepFilterNet3 | MIT / Apache-2.0 | 2.13M params; 40 ms latency (48 kHz) | PESQ 3.17; CSIG 4.34; CBAK 3.61; COVL 3.77; STOI 0.944 | – | [Interspeech 2023 paper](https://www.isca-archive.org/interspeech_2023/schroter23b_interspeech.pdf) |
| GTCRN | MIT | 0.05M params, 0.03 G MACs/s (its README; "about 48.2K parameters" per Anecho); the FastEnhancer table lists a 24K-parameter GTCRN at RTF 0.060 | PESQ 2.87; SI-SDR 18.8; DNSMOS P.808 3.43; WER 3.6 (FastEnhancer paper) | DNS3: P.808 3.44, BAK 3.90, SIG 3.00, OVRL 2.70 | [GTCRN](https://github.com/Xiaobin-Rong/gtcrn) · [FastEnhancer](https://github.com/aask1357/fastenhancer) |
| FastEnhancer-T / -B / -S / -M / -L | MIT | 22K / 91K / 194K / 492K / 1,105K params; RTF (Xeon) 0.012 / 0.022 / 0.034 / 0.101 / 0.313 | PESQ 2.99 / 3.13 / 3.19 / 3.24 / 3.26; SI-SDR 18.6 / 19.0 / 19.2 / 19.4 / 19.6; DNSMOS P.808 3.42 / 3.47 / 3.49 / 3.48 / 3.53; WER 3.6 / 3.2 / 3.2 / 2.8 / 3.1 | – | [FastEnhancer](https://github.com/aask1357/fastenhancer) (arXiv 2509.21867) |
| DTLN | Open (licence not verified here) | – | – | DNS no-reverb test: PESQ 3.04, STOI 94.76, SI-SDR 16.34 (unprocessed 2.45 / 91.52 / 9.07) | [DTLN](https://github.com/breizhn/DTLN) |

- Re-measured outside the authors' labs (Creative AI News, 824 VoiceBank-DEMAND clips), mean PESQ: untouched 1.97; ffmpeg `afftdn` 2.09; ffmpeg `arnndn` 2.15; RNNoise (OBS build) 2.32; RNNoise 0.2 2.46; DeepFilterNet3 CLI 3.05 (paper 3.17); DeepFilterNet3 capped at 12 dB attenuation 2.67. On clean voice, RNNoise lowers PESQ from 4.64 to 3.91–3.95, DeepFilterNet3 to 4.48. [Source](https://www.creativeainews.com/articles/deepfilternet-vs-rnnoise-vs-ffmpeg-noise-removal-2026)
- A third-party re-measurement on VoiceBank+DEMAND (preprint, 2026-11-10): noisy PESQ 1.967 / DNSMOS 2.682; RNNoise PESQ 2.450, SI-SDR 13.26 dB, DNSMOS 3.061, 30 ms latency, RTF 0.0097; DeepFilterNet3 PESQ 3.162, SI-SDR 18.96 dB, DNSMOS 3.184, 40 ms latency, RTF 0.034 (whole-file execution). [Source](https://www.preprints.org/manuscript/202611.1023)

#### 4.3 Measured effect on speech-to-text

**(a) Anecho Null Test — the claim under verification.** Results JSON, 19 conditions pooled. [Source](https://anecho.ai/data/nulltest/v1/results.json)

| Front end | Licence (as listed in the JSON) | Pooled WER ↓ | Insertions | RTF | Added latency | PESQ-WB | Silero VAD F1 | Silero VAD false-alarm rate |
|---|---|---|---|---|---|---|---|---|
| **Raw audio (no enhancement)** | – | 14.32% | 103 | – | 0 ms | 1.80 | 0.948 | 19.3% |
| ai-coustics Quail L | Proprietary | 15.18% | 128 | 0.123 | 30 ms | 2.01 | 0.943 | 20.6% |
| Anecho focus v8_2 (the benchmark author's own engine) | Proprietary | 16.59% | 119 | 0.067 | 15 ms | 1.84 | 0.941 | 18.5% |
| ai-coustics Quail VF 2.2 L | Proprietary | 17.59% | 163 | 0.075 | 30 ms | 1.88 | 0.945 | 16.1% |
| **GTCRN** | MIT | 20.14% | 223 | 0.050 | 16 ms | 2.06 | 0.945 | 17.9% |
| **FastEnhancer-S** | MIT | 20.33% | 173 | 0.034 | 16 ms | 2.18 | 0.943 | 17.8% |
| **FastEnhancer-L** | MIT | 20.36% | 171 | 0.377 | 25.75 ms | 2.18 | 0.941 | 15.6% |
| **FastEnhancer-B** | MIT | 20.64% | 163 | 0.021 | 16 ms | 2.14 | 0.943 | 17.7% |
| **FastEnhancer-T** | MIT | 21.66% | 146 | 0.013 | 16 ms | 2.01 | 0.940 | 17.5% |
| **FastEnhancer-M** | MIT | 22.13% | 234 | 0.110 | 22 ms | 2.10 | 0.940 | 16.1% |
| **DeepFilterNet3**, 96-frame warm-up variant | MIT OR Apache-2.0 | 30.69% | 375 | 0.226 | 100 ms | 1.94 | 0.914 | 24.3% |
| **DeepFilterNet3** | MIT OR Apache-2.0 | 34.04% | 381 | 0.133 | 100 ms | 1.85 | 0.901 | 23.9% |

- The blog text reports an earlier 18-condition pooling of the same run: raw 14.77% (101 insertions); Quail L 15.56%; Quail VF 2.2 L 18.10%; GTCRN 20.26% (210 insertions); FastEnhancer-L 20.44%, -M 22.40%, -T 22.46%; DeepFilterNet3 35.18% (380 insertions). The two versions differ by ≤1.2 points. [Source](https://anecho.ai/blog/does-noise-suppression-help-stt)
- Per-condition WER (%) — clean / noise 0 dB / noise 10 dB / babble 5 dB / competing talker 0 dB / reverb / telephony 8 kHz / telephony + noise 10 dB: raw 4.7 / 11.1 / 6.3 / 24.7 / 84.7 / 5.8 / 5.8 / 10.5; Quail L 6.3 / 6.3 / 6.3 / 27.4 / 79.5 / 6.8 / 7.4 / 12.1; GTCRN 6.3 / 8.4 / 8.4 / 61.1 / 87.9 / 6.8 / 8.9 / 11.1; FastEnhancer-L 5.3 / 7.9 / 5.3 / 36.8 / 84.2 / 17.4 / 7.4 / 13.7; DeepFilterNet3 4.7 / 13.7 / 10.0 / 35.8 / 199.5 / 60.0 / 15.3 / 20.0. [Source](https://anecho.ai/data/nulltest/v1/results.json)
- At least one engine beat raw audio in 11 of 19 conditions (for example stationary noise at 0 dB: raw 11.1% → GTCRN 8.4%, FastEnhancer-L 7.9%, Quail L 6.3%; noise at −5 dB: raw 18.4% → FastEnhancer-L 13.7%); nothing beat raw audio on reverberation, on the A-law / G.722 / Opus codec conditions, on the packet-loss conditions, or on a competing talker at 10 dB. The open models' pooled loss comes mainly from babble, competing-talker, reverberation and lossy-telephony conditions (for example GTCRN on babble 61.1% vs 24.7% raw; FastEnhancer-L on a competing talker at 5 dB 76.3% vs 26.3%; FastEnhancer-T at 10% packet loss 35.3% vs 10.0%). [Source](https://anecho.ai/data/nulltest/v1/results.json)
- Genuinely narrowband experiment in the same JSON (60 clips kept at 8 kHz, 1,140 reference words): raw 8 kHz audio 11.14% WER; ai-coustics' native 8 kHz models 11.05% (Quail L), 11.32% (Quail S), 12.46% (Rook L); 16 kHz models fed correctly resampled audio — Quail L 11.75%, Quail VF 12.98%, GTCRN 16.58% (+5.4 points), FastEnhancer-B 17.63% (+6.5), FastEnhancer-M 21.14% (+10.0), FastEnhancer-T 24.82% (+13.7). No engine improved 8 kHz telephone audio by more than 0.2 points, and the open models made it clearly worse. [Source](https://anecho.ai/data/nulltest/v1/results.json)
- Stated handicaps: DeepFilterNet3 was run through a block-online adapter at 100 ms (its native streaming implementation is ~40 ms) on 16 kHz material upsampled to 48 kHz, which the authors call a "lower bound on quality" (the 96-frame warm-up variant scores 30.69%). The authors also state that 10 speakers and ~190 reference words per condition are "not enough to resolve differences of a point or two of WER", that the ESC-50 noise is CC-BY-NC (research/evaluation only), and that a different recogniser will give different absolute numbers. **RNNoise and Krisp were not tested.** [Methodology](https://anecho.ai/benchmark/methodology) · [JSON caveats](https://anecho.ai/data/nulltest/v1/results.json)

**(b) Creative AI News (independent; 824 VoiceBank-DEMAND clips; faster-whisper `small.en`).** [Source](https://www.creativeainews.com/articles/deepfilternet-vs-rnnoise-vs-ffmpeg-noise-removal-2026)

| Audio fed to Whisper | WER ↓ | Clips worse than untouched | Clips better |
|---|---|---|---|
| Clean original (ceiling) | 2.52% | | |
| Noisy, untouched | 3.75% | | |
| DeepFilterNet3, 12 dB attenuation cap | 3.70% | 32 | 24 |
| ffmpeg `afftdn` | 3.82% | 39 | 29 |
| DeepFilterNet3, full strength | 4.18% | 46 | 30 |
| ffmpeg `arnndn` | 4.94% | 65 | 24 |
| RNNoise (OBS build) | 5.18% | 77 | 21 |
| RNNoise 0.2 | 5.68% | 85 | 25 |

**(c) Krisp Voice Isolation benchmark (vendor-run; background-speech-heavy audio; average WER over STT configurations).** [Source](https://krisp.ai/blog/introducing-voice-isolation-api)

| Front end | Krisp's 265 real recordings | AMI + DiPCo (149 clips) |
|---|---|---|
| Raw audio | 23.12% | 98.86% |
| Krisp Voice Isolation 2.5 (proprietary) | 5.82% | 20.00% |
| ai-coustics Quail 2.3 L (proprietary) | 10.00% | 48.70% |
| ai-coustics Quail 2.3 S (proprietary) | 14.65% | 53.92% |
| Arctan Eigen (proprietary) | 15.43% | 43.78% |
| **RNNoise (open source)** | **16.63%** | **72.14%** |
| ElevenLabs Voice Isolator (proprietary) | 31.74% | 122.43% |

- By scenario on Krisp's set: "work" recordings 33.07% → 5.78% with Krisp; call-centre floor 22.95% → 6.47%; narrowband phone calls "with almost no competing speech": "on average, no model improved on raw audio". WER above 100% arises because raw transcripts also contain the other people in the room (1.7× the reference word count on AMI, 1.9× on DiPCo). Krisp's model adds ~25 ms algorithmic latency. [Source](https://krisp.ai/blog/introducing-voice-isolation-api)

**(d) SLNG (vendor-run; Deepgram Nova-3; English and Hindi; commercial suppressors only).** ΔWER in percentage points versus no suppression, pooled over 6–20 dB SNR, at suppression intensity 0.25 / 0.50 / 0.75 / 1.00 (Krisp: noise-suppression level 50 / 100 only). Negative = suppression helped; * = the 95% bootstrap confidence interval (1,000 clip-level resamples, n = 50) crosses zero. Models and versions: ai-coustics Quail `quail-l-16khz` and Quail Voice Focus `quail-vf-2.1-s-16khz` (aic-sdk 0.17.0, CPU); NVIDIA Maxine BNR 2.0 (NIM, GPU, 16 kHz profile); Krisp NC from the Krisp VIVA SDK v9.17.0 (CPU) — Krisp's *background-noise-suppression* model, not its background-voice-cancellation / voice-isolation model. "Multi-talker" is five overlapping talkers. [Source](https://storage.googleapis.com/slng-whitepaper/slng-noise-cancellation-stt-benchmark.pdf)

| Condition | ai-coustics Quail | ai-coustics Quail Voice Focus | NVIDIA Maxine BNR 2.0 | Krisp NC (levels 50 / 100) |
|---|---|---|---|---|
| English, background noise | −0.20* / −0.48 / −0.77 / −0.94 | +0.25* / +0.82* / +1.13* / +4.28 | +2.56 / +2.31 / +1.97 / +2.40 | +3.57 / +3.39 |
| English, one competing talker | −0.59* / −1.72 / −2.79 / −2.90 | −2.31 / −4.54 / −6.96 / −4.23 | +1.04* / −0.03* / −0.87* / −0.20* | +3.72 / +10.03 |
| English, multi-talker | −0.82* / +0.17* / +0.68* / +1.38* | −2.99 / −5.30 / −4.20 / −2.17* | −2.93 / −2.73 / −2.96 / −2.00* | +5.75 / +17.98 |
| **Hindi, background noise** | −0.48 / −1.05 / −1.27 / −1.08 | +1.21 / +1.39 / +2.50 / +4.34 | +2.91 / +2.56 / +3.17 / +2.76 | +3.19 / +4.29 |
| **Hindi, competing speech** | −0.56* / −0.66 / −0.78* / −0.18* | +0.77* / +1.87 / +3.42 / +6.50 | +0.88* / +1.59 / +1.86 / +1.56 | +2.26 / +4.96 |

- Baseline WER without suppression, English / Hindi: clean 0.033 / 0.136; ambient 0.069 / 0.192; hum 0.035 / 0.160; broadband 0.044 / 0.165; pink noise 0.094 / 0.211; multi-talker 0.188 / 0.169; single competing talker 0.229 / 0.220. Clean-speech penalty: English — Krisp at level 100 +1.24 points, Quail Voice Focus +2.71 / +3.38 at intensity 0.75 / 1.0; Hindi — Maxine +2.71 to +1.46, Krisp +2.81 / +2.29, Voice Focus +1.14 to +2.81, Quail neutral. [Source](https://storage.googleapis.com/slng-whitepaper/slng-noise-cancellation-stt-benchmark.pdf)

**(e) Aivar (Pipecat pipeline; English + Hindi; includes one open model, DTLN).** [Source](https://www.aivar.tech/blog-posts/krisp-viva-vs-ai-coustics-vs-koala-vs-dtln-live-voice-agent-noise-cancellation)

| Metric | None | **DTLN (open)** | ai-coustics Quail VF 2.2 L | Picovoice Koala | Krisp VIVA |
|---|---|---|---|---|---|
| Semantic WER, all 493 clips ↓ | 0.381 | 0.398 | 0.316 | 0.316 | 0.280 |
| Semantic WER, English / **Hindi** ↓ | 0.324 / 0.424 | 0.328 / 0.452 | 0.242 / 0.373 | 0.241 / 0.404 | 0.175 / 0.360 |
| Perfect transcripts ↑ | 20% | 14% | 19% | 21% | 22% |
| VAD misfires per clip (lead-in + trail) ↓ | 2.24 | 2.24 | 1.43 | 1.48 | 0.70 |
| Clips where noise was transcribed as speech (WER > 1) ↓ | 33 | 19 | 16 | 21 | 7 |
| Caller waits > 1 s for the transcript ↓ | 17% | 9% | 4% | 7% | 4% |
| STOI (offline) ↑ | 0.835 | 0.861 | 0.871 | 0.885 | 0.864 |
| Processing per 20 ms chunk | – | 0.42 ms | 0.78 ms | 0.28 ms | 0.43 ms |
| Failed to start within 3 s (clips re-run) | – | 6 | 5 | 75 | 16 |

- By noise type: on the PA-announcement clips Krisp cut semantic WER from 1.061 to 0.441 at 0 dB and from 0.553 to 0.139 at 15 dB; on traffic and airport hum "every denoiser landed within about 0.1 of no denoiser, mostly a little worse"; on six-talker crowd chatter at 0 dB no setting got below 0.78, and across all crowd-chatter levels ai-coustics did best (0.40 vs 0.47 for both no denoiser and Krisp; at 5 dB Krisp was worse than no denoiser, 0.54 vs 0.44); on clean audio every denoiser was slightly worse than none (0.093 none, 0.106 Krisp, 0.169 ai-coustics). Denoisers added delay: median VAD onset ~125 ms with none vs 150–280 ms with one. The STT ran in Hindi mode for every clip ("English might do better in English mode"), and "Hindi error rates were higher for every setting, which suggests the Hindi speech-to-text itself sets the floor". The article does not say which Krisp VIVA model (noise cancellation or background-voice cancellation) was used. With five calls on one machine, Koala often missed the 3 s start-up limit and the call silently fell back to DTLN (75 re-runs needed). [Source](https://www.aivar.tech/blog-posts/krisp-viva-vs-ai-coustics-vs-koala-vs-dtln-live-voice-agent-noise-cancellation)

**(f) Other evidence.**

- Krisp's own 2025 test: feeding its cancelled audio to Whisper v3 (the "BVC-VAD-STT" configuration) roughly doubled WER relative to original audio, which is why Krisp recommended using the cleaned audio for VAD only; AssemblyAI's November 2026 review restates this and recommends "routing cleaned audio to VAD only — not to the STT model". [AssemblyAI, 2026-11-23](https://www.assemblyai.com/blog/noise-cancellation-stt-pros-cons) · [Krisp, 2025-03-24](https://krisp.ai/blog/improving-turn-taking-of-ai-voice-agents-with-background-voice-cancellation/)
- Anecho's summary of outside claims: Krisp markets ~46% WER reduction and ai-coustics ~43%; an independent academic study (Chondhekar et al., arXiv 2512.17562) found "Original noisy audio achieves lower semWER than enhanced audio in all 40 tested configurations" — but only for MetricGAN+ (a non-streaming 2021 model) on medical speech. I did not open that paper. [Source](https://anecho.ai/blog/does-noise-suppression-help-stt)

#### 4.4 Measured effect on VAD and turn detection

- Anecho: enhancement "barely moves VAD F1 but cuts the false-alarm rate" in the conditions that cause spurious barge-ins. Silero VAD false-alarm rate (%) on babble 5 dB / competing talker 0 dB / competing talker 5 dB: raw 97.7 / 58.2 / 58.1; ai-coustics Quail VF 74.6 / 44.3 / 37.2; FastEnhancer-L (open) 68.2 / 54.5 / 39.0; GTCRN (open) 91.9 / 57.1 / 56.6; DeepFilterNet3 (open) 92.4 / 58.5 / 57.5. DeepFilterNet3 raises the clean-condition false-alarm rate from 7.0% to 16.9%. Anecho's recommendation is a "split pipeline": enhanced audio to the VAD / turn detector, raw audio to the recogniser. [Source](https://anecho.ai/data/nulltest/v1/results.json) · [Blog](https://anecho.ai/blog/does-noise-suppression-help-stt)
- Krisp: its voice cancellation reduced false-positive Silero VAD triggers 3.5× on AMI and raised VAD precision "by over a quarter". [Source](https://krisp.ai/blog/improving-turn-taking-of-ai-voice-agents-with-background-voice-cancellation/)
- Krisp turn-prediction test with and without its voice cancellation (section 2.4): Smart Turn v3.2 on competing-voice mixes 73.74 → 74.60 balanced accuracy and 81.60 → 85.96 AUC; on noisy mixes 77.13 → 75.95 and 85.28 → 87.36 — i.e. cleaning the audio barely changes Smart Turn's accuracy. [Source](https://krisp.ai/blog/voice-ai-turn-taking-interruption-prediction/)
- Aivar: VAD misfires per clip 2.24 (none) / 2.24 (DTLN) / 1.43 (ai-coustics) / 1.48 (Koala) / 0.70 (Krisp); with steady traffic noise and no denoiser Silero misfired only 0.07 times per clip. [Source](https://www.aivar.tech/blog-posts/krisp-viva-vs-ai-coustics-vs-koala-vs-dtln-live-voice-agent-noise-cancellation)
- ISSEN's stress test shows what noise does to an un-denoised turn detector: Smart Turn v3.2 falls from 71.4% (quiet) to 57.4% (loud noise); ISSEN-EOT from 86.0% to 78.4%. [Source](https://huggingface.co/isseninc/issen-eot)

#### 4.5 What Pipecat can plug in

- Pipecat's audio-filter directory contains an RNNoise filter (open source, via the `pyrnnoise` package, resampling to RNNoise's 48 kHz frame) and filters for three proprietary engines: Krisp VIVA, ai-coustics and Picovoice Koala. No DeepFilterNet, GTCRN, FastEnhancer or DTLN filter ships in the tree. [Source](https://github.com/pipecat-ai/pipecat/tree/main/src/pipecat/audio/filters)

#### 4.6 Echo cancellation

- The standard public benchmark is Microsoft's ICASSP AEC Challenge, scored with the open AECMOS model on single-talk and double-talk scenarios. [Source](https://github.com/microsoft/AEC-Challenge)
- Open models with published scores: DTLN-aec (10.4M-parameter variant) reports PESQ 2.81 and SI-SDR 14.15 on clean conditions and beats the challenge baseline by 0.30 MOS. [Source](https://arxiv.org/abs/2010.14337). EchoFree (278K parameters) reports far-end single-talk EchoMOS 4.20 and double-talk EchoMOS 3.88, against 4.13 / 3.96 for DeepVQE-S and 2.91 / 2.68 for linear AEC alone. [Source](https://arxiv.org/abs/2508.06271)
- NKF-AEC (neural Kalman filter; inference code and pre-trained model released; ICASSP 2023) reports a model size of "merely 5.3 K" and an RTF of 0.09; no AECMOS figure was read. [Source](https://fjiang9.github.io/NKF-AEC) · [Repo](https://github.com/fjiang9/nkf-aec)
- Commercial reference: Microsoft's DeepVQE paper reports echo AECMOS of about 4.6 on its far-end single-talk and double-talk test sets (4.60–4.62 in the table excerpt read) and is not open. [Source](https://www.isca-archive.org/interspeech_2023/ristea23_interspeech.pdf)

### Inferences

- The verified reading of Anecho is narrower than "open suppressors hurt STT": with a tiny English recogniser (Whisper base.en) and 190 words per condition, *generic single-channel denoisers* raise pooled WER because they add insertions on babble / competing-talker / reverb conditions and distort clean and telephone speech, while helping on loud stationary noise. Creative AI News reproduces the direction on a larger set with a better recogniser (RNNoise +1.4 to +1.9 points; DeepFilterNet3 +0.4), so the effect is real but small for stationary noise and a modern ASR.
- The results sort cleanly by *what the noise is*. Stationary noise: modern ASR is already robust, so every denoiser is neutral to harmful (Aivar, Creative AI News, SLNG's Maxine/Krisp rows, Krisp's own "phone calls" scenario). Competing voices: raw ASR collapses (WER 85–100%+), and voice-isolation models — not denoisers — recover most of it (Krisp 98.9% → 20.0% on AMI/DiPCo; Aivar's announcement clips 1.06 → 0.44). That is the task where open models have the least evidence: RNNoise's gain in Krisp's test (98.9% → 72.1%) is real but far smaller, and DTLN showed none in Aivar's.
- The vendor boards conflict on Krisp itself: SLNG (August 2026, Nova-3, FLEURS + synthetic noise) finds Krisp raises WER in every English and Hindi condition, while Aivar (December 2026, Scribe, semantic WER) and Krisp's own benchmark find large gains. A large part of this is product choice: SLNG states it ran Krisp's *background-noise-suppression* model (which is not built to remove other voices) while Krisp's own test is of its Voice Isolation model; recogniser, metric and noise mix differ too. None of the three is independent of a commercial interest, so no ranking of commercial engines should be taken from them.
- For Hindi specifically there are two data points and both say "be careful": in SLNG only one commercial engine (Quail) avoided a WER penalty on Hindi, and in Aivar the open DTLN made Hindi worse (0.424 → 0.452) while commercial engines gave modest gains (0.360–0.404). Hindi baseline WER is 2–4× the English baseline in both, so the suppressor's side effects sit on top of a weaker recogniser.
- For a fully open self-hosted stack the evidence supports (i) sending raw audio to STT by default; (ii) if phantom barge-ins from background voices are a problem, applying enhancement only on the VAD / turn-detector branch, where FastEnhancer-L and (to a small extent) GTCRN reduce Silero false alarms; (iii) treating open *voice isolation* as an unsolved gap — no open model has been shown to match the commercial isolators on competing speech.
- Echo cancellation in a telephone or WebRTC agent is normally done in the transport or client rather than in the model pipeline; nothing found measures how residual echo changes barge-in behaviour, so this is a test-it-yourself item (the Pipecat backchannel detector assumes echo-cancelled input).

### Gaps

- No benchmark of RNNoise, DeepFilterNet, GTCRN or FastEnhancer in front of an Indic-language recogniser was found; the only open model tested with Hindi is DTLN (Aivar, 15 sentences, STT forced to Hindi mode, single run).
- Krisp's and ai-coustics' own DNSMOS / PESQ figures were not retrieved, so there is no like-for-like objective-quality comparison of commercial vs open models; RNNoise and Krisp are absent from Anecho's test, and no open model is in SLNG's.
- The SLNG page may disappear (its banner says the company ceased trading on 21 October 2026); the whitepaper's per-SNR appendix tables were not transcribed here.
- DeepFilterNet3 has not been measured for STT impact in its native low-latency streaming form; Anecho's number is a stated lower bound.
- No comparison of WebRTC AEC3 against neural AEC, and no benchmark of AEC inside a voice-agent barge-in loop, was found; the open AEC models' scores are each on their own paper's test set and are not comparable with one another.
- The licence of DTLN was not verified in this pass; RNNoise's BSD-3-Clause licence is taken from the companion notes (`open_source_audit.md`), not re-read here.

## 5. Speech-to-speech and full-duplex models: what do Big Bench Audio (Artificial Analysis), VoiceBench, Full-Duplex-Bench (v1, v1.5, v2, v3), URO-Bench, VocalBench, SD-Eval, AIR-Bench, MMAU, τ-Voice and the 2026 benchmarks report for open models (Moshi, PersonaPlex, Ultravox, Qwen3-Omni, MiniCPM-o, LFM2-Audio, Step-Audio 2, Kimi-Audio, GLM-4-Voice, Freeze-Omni, Sesame CSM, NVIDIA's voice chat models) against commercial ones (OpenAI Realtime, Gemini Live and others) — reasoning accuracy, tool calling, latency and turn-taking — and is the claim that open speech-to-speech models score 4–27% on Big Bench Audio against about 90% for hosted leaders correct?

### Takeaway

The "4–27%" figure is accurate only for the four natively full-duplex open-weight models (Moshi 4.4%, FLM-Audio 16.0%, PersonaPlex 19.1%, NVIDIA Nemotron VoiceChat 27.0% on Artificial Analysis' Big Bench Audio, against 96.9–99.5% for the ten hosted rows with the highest index scores); it leaves out Freeze-Omni (33.4%), Qwen3-Omni (58.7%) and four open-weight entries at 97–99.8% that are speech-in reasoning models, not full-duplex ones (three of them answer in text and need a separate speech synthesiser). On every benchmark that tests tools, multi-turn tasks or hallucination, no open full-duplex model comes close to the hosted speech-to-speech systems, whereas cascades and "speech-in, text-out" models built from open weights match them on accuracy and lose mainly on turn-taking and latency when run with default settings.

### Cited Findings

#### 5.1 Benchmark inventory

| Benchmark | Run by (competing product?) | What it measures and how | Snapshot | Open? How to run |
|---|---|---|---|---|
| Artificial Analysis Speech-to-Speech leaderboard (Big Bench Audio, τ-Voice runs, Conversational Dynamics, Arena, Task Success) | Artificial Analysis — benchmarking firm, no model of its own (**independent**) | Index v2.1 (December 2026) = 25% each of Speech Reasoning (Big Bench Audio), Agentic (τ-Voice 2.0: tau2-bench v2.0.0, airline / retail / telecom, 50 tasks each, pass@1 over 3 trials), Arena Score (100 / (1 + 10^((800 − Elo) / 400))) and Task Success; Conversational Dynamics (AA's subset of Full-Duplex-Bench v1 + v1.5) is shown but left the index in v2.0 (August 2026); also time to first audio and price | Page read 2026-12-25 (52 models on Big Bench Audio, 40 on Conversational Dynamics) | Big Bench Audio data is open (MIT); AA's harness is not published. [Leaderboard](https://artificialanalysis.ai/speech-to-speech) · [Method](https://artificialanalysis.ai/methodology/speech-to-speech-benchmarking) |
| Big Bench Audio (dataset) | Artificial Analysis (**independent**) | 1,000 spoken questions: four Big Bench Hard categories × 250, synthetic speech from 23 TTS voices, English; an LLM grades the answer. v1.1 (March 2026) counts "no answer" as wrong; v1.2 (May 2026) changed the grader | Dataset card read 2026-12-25 | MIT; feed the audio files to any system and grade the transcript of its reply. [Dataset](https://huggingface.co/datasets/ArtificialAnalysis/big_bench_audio) |
| τ-Voice (`voice-v1`, English) and τ-Voice 2.0 / τ-i18n (`voice-v2`, six languages **including Hindi**) | Sierra — sells a customer-service agent platform; no speech model of its own on the board. Rows are either run by Sierra or submitted by the vendor (stated per row) | Simulated callers (an LLM speaking through ElevenLabs v3 voices, "regular" speech complexity = realistic audio conditions) phone a full-duplex agent that must finish airline / retail / telecom tasks with tools; pass@1 task completion. `voice-v1`: 278 English tasks (50 / 114 / 114). `voice-v2`: the same 50 tasks per domain in English, Spanish, Portuguese, Hindi, Chinese and Korean (900 calls), plus call-level Interaction and Generation-quality measures. Synthetic callers, real-time audio | Leaderboard files read 2026-12-25 (34 `voice-v1` entries, 8 `voice-v2` entries); tau2-bench 2.0.0 released 2026-10-19 | MIT; `tau2 run --audio-native …` then `tau2 submit prepare`; needs OpenAI and ElevenLabs keys for the caller. [Repo](https://github.com/sierra-research/tau2-bench) · [Guide](https://raw.githubusercontent.com/sierra-research/tau2-bench/main/docs/leaderboard-submission.md) · [τ-Voice paper](https://arxiv.org/abs/2603.13686) · [τ-Multilingual paper](https://arxiv.org/abs/2609.35820) |
| VoiceBench | Academic (arXiv 2410.17196) — **independent** | Spoken instructions → text answers: AlpacaEval, CommonEval, WildVoice (judge score 1–5), SD-QA, MMSU, OpenBookQA, BBH, IFEval, AdvBench; mostly TTS audio plus real recordings; English; no turn-taking or latency | Leaderboard page read 2026-12-25 (47 rows) | Open data and scripts. [Leaderboard](https://matthewcym.github.io/VoiceBench/) · [Paper](https://arxiv.org/abs/2410.17196) |
| Full-Duplex-Bench v1, v1.5, v2, v3 | Academic (Guan-Ting Lin and collaborators) — **independent** | v1: pause handling, backchannel, smooth turn-taking, user interruption on synthetic and real (CANDOR, ICC) audio — take-over rate (TOR), latency, judge score. v1.5: behaviour after overlap (interruption, backchannel, talking to others, background speech). v2: live multi-turn tasks with an automated examiner over WebRTC. v3: tool use on 100 real human recordings with disfluencies. English | Repo read 2026-12-25 (updated 2026-11); papers 2025-03 → 2026-04 | Code and own data open; the repo `LICENSE` is CC BY-NC 4.0 while the dataset README states MIT (conflict, see 5.18); CANDOR clips are gated at BetterUp. [Repo](https://github.com/DanielLin94144/Full-Duplex-Bench) · [v1](https://arxiv.org/abs/2503.04721) · [v1.5](https://arxiv.org/abs/2507.23159) · [v2](https://arxiv.org/abs/2510.07838) · [v3](https://arxiv.org/abs/2604.04847) |
| IndicFDB | NVIDIA + VoiceArena (**NVIDIA's PersonaPlex is on the board**) | Full-Duplex-Bench v1's four tasks in ten Indian languages (Indian English, Hindi, Bengali, Punjabi, Gujarati, Marathi, Kannada, Telugu, Tamil, Malayalam), 1,235 samples per language | Paper v1, 2026-09-25 | Scripts only; data not released when read. [Paper](https://arxiv.org/abs/2609.31967) · [Repo](https://github.com/3bk47sbkf7b/indicfdb) |
| EVA-Bench | ServiceNow AI Research — no model of its own in the paper's table; ServiceNow has since published the open-weight Apriel Voice 27B (model card updated 2026-11-02) and scores it on EVA itself (**vendor-run for that model**) | 213 enterprise scenarios (airline, HR, IT service desk), bot-to-bot audio with a TTS caller, 5 trials; EVA-A (accuracy: task completion, faithfulness, speech fidelity) and EVA-X (experience: turn-taking, conciseness, progression); accent and noise perturbations; English | Paper v3, 2026-09-09 | MIT; `docker compose run --rm benchmark`; cascades are built **in Pipecat**. [Repo](https://github.com/ServiceNow/eva) · [Site](https://servicenow.github.io/eva/) · [Paper](https://arxiv.org/abs/2605.13841) |
| Cekura CK-Turn v1.0 / v2.0 and CK-Task v1.0 | Cekura — sells voice-agent testing; no model on the boards (**independent of the models, commercial tester**) | CK-Turn v1.0: scripted calls with synthetic voices under six line conditions, scored with Sesame's TurnBench scorer. CK-Turn v2.0: 90 real customer-service calls (237 excerpts, 116.7 min). CK-Task v1.0: 70 recorded real callers (English 55, Spanish 7, **Hindi 8** language-switchers) × 3 runs, 25 skills | Pages updated 2026-12-09, 2026-12-22, 2026-12-21 | Code MIT; public split of CK-Turn v1.0 on Hugging Face; leaderboard runs on private splits. [Repo](https://github.com/cekura-ai/cekura-bench) · [Turn v1](https://benchmarks.cekura.ai/speech-to-speech/turn-bench) · [Turn v2](https://benchmarks.cekura.ai/speech-to-speech/turn-real) · [Task](https://benchmarks.cekura.ai/speech-to-speech/real-calls) |
| VoiceAgentBench | Krutrim AI Labs (Ola); no Krutrim model in the tables | 6,134 synthetic spoken tool-calling queries in English and six Indian languages (Hindi, Bengali, Marathi, Tamil, Telugu, Malayalam): tool selection, call structure, parameter filling, refusal | Paper read 2026-12-25 | Dataset on Hugging Face under the Krutrim Community License (**restricted**). [Paper](https://arxiv.org/html/2510.07978) · [Dataset](https://huggingface.co/datasets/krutrim-ai-labs/VoiceAgentBench) |
| Audio MultiChallenge | Scale AI — data vendor, no model (**independent**) | 452 multi-turn conversations of real human speech (47 speakers, 48 kHz): inference memory, instruction retention, self-coherence, voice editing; all-rubrics pass rate (APR) | Boards read 2026-12-21 to 2026-12-25 | Dataset on Hugging Face (`ScaleAI/audiomc`). [Leaderboard](https://labs.scale.com/leaderboard/audiomc) · [Paper](https://arxiv.org/abs/2512.14865) |
| aiewf-eval ("voice readiness") | Pipecat team (framework vendor; no speech model on this board) | 30-turn scripted conversation: tool use, instruction following, knowledge grounding, turn reliability, voice-to-voice latency; speech-to-speech models and text LLMs | Repo README read 2026-12-25 (grades refreshed 2026-10-17 to 2026-10-21); Pipecat's summary page dated 2026-08-18 | MIT. [Repo](https://github.com/kwindla/aiewf-eval) · [Page](https://www.pipecat.ai/benchmarks/voice-readiness) |
| URO-Bench | Academic (arXiv 2502.17810) | Speech-in / speech-out understanding, reasoning and oral conversation, basic and pro tracks, English and Chinese; also output-speech UTMOS and ASR-WER | Repo read 2026-12-25 | MIT. [Repo](https://github.com/Ruiqi-Yan/URO-Bench) |
| VocalBench | Shanghai Jiao Tong University + Ant Group (**the authors' VocalNet models are on the board**) | Speech-in / speech-out: knowledge, reasoning, creativity, speech quality (UTMOS, WER), multi-round, instruction following, empathy, safety, latency (RTF), robustness | Repo and paper read 2026-12-25 | Apache-2.0. [Dataset](https://huggingface.co/datasets/VocalNet/VocalBench) · [Paper](https://arxiv.org/abs/2505.15727) |
| AIR-Bench | Alibaba and Zhejiang University (**the authors' Qwen-Audio models are on the board**) | Audio understanding (speech, sound, music, mixed) with text answers; chat track judged by GPT-4 | Paper 2024 | Apache-2.0. [Paper](https://arxiv.org/abs/2402.07729) |
| SD-Eval | Academic (Amphion) | 7,303 utterances (8.76 h): does the reply reflect emotion, accent, age and background sound | Dataset card read 2026-12-25 | Data CC BY-NC 4.0, code Apache-2.0; **no leaderboard**. [Dataset](https://huggingface.co/datasets/amphion/SD-Eval) · [Paper](https://arxiv.org/abs/2406.13340) |
| MMAU | Academic | 10,000 audio clips with multiple-choice questions on speech, sound and music reasoning (1,000-item test-mini) | Homepage read 2026-12-25 | Open. [Homepage](https://sakshi113.github.io/mmau_homepage/) · [Paper](https://arxiv.org/abs/2410.19168) |
| HumDial-FDBench (ICASSP 2026 challenge) | Academic (ASLP lab, Northwestern Polytechnical University) | Real human recordings, Chinese and English: interruption, rejection of non-addressed speech, response delay | Paper v2, 2026-04-24 | Apache-2.0. [Repo](https://github.com/ASLP-lab/HumDial-FDBench) · [Paper](https://arxiv.org/abs/2604.21406) |
| M3-DuplexBench | NTT | Full-duplex chat and question answering, English and Japanese | Paper v2, 2026-10-09 | [Repo](https://github.com/nttcslab-sp/m3-duplexbench) · [Paper](https://arxiv.org/abs/2607.29125) |
| Duplex-MPE | Academic (Peking, Renmin, Tsinghua, NTU, Xiamen, Fudan) | Multi-party rooms: answer only when addressed, stay silent otherwise | Paper v2, 2026-11-02 | [Paper](https://arxiv.org/abs/2609.31948) |
| DuplexAct-Bench | BIGAI, Peking University, Shanghai Jiao Tong University | Proactive behaviour: agent interruption, interruption resistance, active silence, proactive initiation, backchannels; English and Chinese | Paper v1, 2026-09-30 | [Page](https://alitaxky.icu/DuplexAct-Bench/) · [Paper](https://arxiv.org/abs/2609.39446) |
| MultiTalkBench | CUHK (**the authors' Moshi-MTB is on the board**) | Multi-party conversation quality and timing against a human reference | Paper v1, 2026-09-29 | [Paper](https://arxiv.org/abs/2609.36903) |
| HalluFDB | Tsinghua + Alibaba (**Alibaba's Qwen-Audio-3.1-RT is on the board**) | Hallucination under full-duplex pressure: 2,000 synthetic English and Chinese samples, attack–control pairs | Paper v1, 2026-12-05 | No repository link in the paper. [Paper](https://arxiv.org/abs/2612.08536) |
| μ-Bench | Academic (SJTU, Shanghai AI Laboratory and others) | A voice agent shared by several users: 800 cases, tool-augmented and tool-free; joint task success | Paper v1, 2026-11-25 | [Paper](https://arxiv.org/abs/2611.34920) |
| MSI-Bench | Boson AI (**sells Higgs models**) | 1,152 multi-speaker cases, English and Mandarin | Paper v1, 2026-09-21 | [Repo](https://github.com/boson-ai/MSI-Bench) · [Paper](https://arxiv.org/abs/2609.24812) |
| Audio2Tool | Industry research (authors at rivianvw.tech) | ~30,000 synthetic spoken tool-calling queries in eight complexity tiers | Paper v2, 2026-04-28 | CC BY 4.0. [Page](https://audio2tool.github.io/) · [Paper](https://arxiv.org/abs/2604.22821) |
| TACT · ECHO · FD-Bench · DuplexWorld | Academic / industry research | TACT re-scores Full-Duplex-Bench by speaker intent; ECHO tests Chinese turn-taking decisions; FD-Bench scores synthetic interruptions; DuplexWorld covers five commercial systems only | 2025-07 → 2026-09 | [TACT](https://arxiv.org/abs/2609.27372) · [ECHO](https://arxiv.org/abs/2609.17360) · [FD-Bench](https://arxiv.org/abs/2507.19040) · [DuplexWorld](https://arxiv.org/abs/2608.10716) |
| Krisp open-weight voice models tracker (a compilation, not a benchmark) | Krisp (**vendor**) | Copies leaderboard numbers for 86 open-weight models (22 speech-to-speech) | Published 2026-12-20 | [Tracker](https://voice-ai-newsletter.krisp.ai/p/open-weight-voice-models-tracker) |

#### 5.2 Artificial Analysis: Big Bench Audio and the "4–27%" claim (independent; read 2026-12-25)

Open-weight rows first (bold), then every hosted row on the page. "Open-weight" labels and licences are from each model's own card (5.17), not from Artificial Analysis.

| Provider | Model | Open-weight? (licence) | S2S Index | Speech Reasoning % (Big Bench Audio) | Conversational Dynamics % (FDB subset) | "Agentic Performance %" as displayed | Arena Elo | Task Success % | Time to first audio (s) | Cost per hour of input audio (USD) |
|---|---|---|---|---|---|---|---|---|---|---|
| Ant Group | **Ming-3.0-audio-flash** | **Open-weight — MIT** | – | 99.8% | – | – | – | – | 1.12 | – |
| Fish Audio | **Realtime1-Mini** | **Open-weight, restricted — Fish Audio Community License v1.1** (AA measured Fish's hosted endpoint) | 85 | 99.7% | – | – | 999 | 82.6% | 1.45 | $1.20 |
| StepFun | **Step-Audio R1.1 (Realtime)** | **Open-weight — Apache-2.0** (weights on Hugging Face; the AA row carries API pricing, i.e. StepFun's hosted endpoint) | – | 97.6% | – | – | – | – | 1.53 | $0.00 |
| Salesforce | **SOV-Omni-1-Mini** | **Open-weight — Apache-2.0** | – | 97.0% | – | 47.1% | – | – | – | – |
| Alibaba Cloud | **Qwen3 Omni Flash** | **Open-weight — Apache-2.0** (hosted endpoint of Qwen3-Omni-30B-A3B per Krisp's tracker) | – | 58.7% | 72.7% | – | – | – | 4.82 | $1.77 |
| Krafton | **Raon SpeechChat** | **Open-weight, restricted — CC BY-NC 4.0** | – | 57.5% | 86.2% | – | – | – | 0.04 | – |
| VITA | **Freeze-Omni** | **Open-weight — Apache-2.0 plus Tencent acceptable-use policy** | – | 33.4% | 58.7% | – | – | – | – | – |
| NVIDIA | **Nemotron Voicechat** | **Open-weight — OpenMDW-1.1** (licence of the 11B card) | – | 27.0% | 52.9% | – | – | – | – | – |
| NVIDIA | **PersonaPlex** | **Open-weight — NVIDIA Open Model License** (code MIT) | – | 19.1% | 91.0% | – | – | – | – | – |
| Cofe AI | **FLM-Audio** | **Open-weight — Apache-2.0, README adds "research use only"** | – | 16.0% | 62.0% | – | – | – | – | – |
| Kyutai | **Moshi** | **Open-weight — CC BY 4.0** | – | 4.4% | 61.0% | – | – | – | – | – |
| Alibaba Cloud | Qwen Audio 3.0 Realtime Plus | Closed / hosted | 75 | 99.2% | 98.4% | 54.6% | 804 | 86.6% | 1.54 | $4.42 |
| Alibaba Cloud | Qwen3.5 Omni Plus Realtime | Closed / hosted | – | 98.7% | – | – | 844 | 62.8% | 2.64 | $0.00 |
| Alibaba Cloud | Qwen Audio 3.0 Realtime Flash | Closed / hosted | 65 | 96.1% | 96.9% | 35.9% | 823 | 76.8% | 1.55 | $4.77 |
| Alibaba Cloud | Qwen3.5 Omni Flash Realtime | Closed / hosted | – | 59.0% | – | – | 806 | 30.8% | 0.79 | $0.00 |
| Alibaba Cloud | Qwen3 Omni Realtime | Closed / hosted | – | 56.8% | – | – | – | – | 0.88 | $2.26 |
| Amazon Bedrock | Nova 2.0 Sonic (Mar 2026) | Closed / hosted | – | 88.1% | – | – | 970 | 64.7% | 1.14 | $4.89 |
| Boson AI | Higgs Realtime | Closed / hosted | – | 68.6% | 92.8% | 18.6% | – | – | 1.47 | – |
| Deepslate | Deepslate Opal | Closed / hosted | – | 85.0% | 85.7% | 17.5% | – | – | 0.44 | $1.32 |
| ElevenLabs | Eleven Realtime v1 Max | Closed / hosted | 80 | 98.8% | 94.1% | 47.6% | 983 | 89.1% | 0.57 | $4.80 |
| ElevenLabs | Eleven Realtime v1 Mini | Closed / hosted | 66 | 75.9% | 95.8% | 46.8% | 972 | 59.9% | 0.62 | $4.80 |
| Google | Gemini Live Duplex 1 (Medium) | Closed / hosted | 91 | 98.3% | 95.2% | – | 1106 | 94.7% | 0.58 | $8.12 |
| Google | Gemini 4 Live (High) | Closed / hosted | 87 | 97.9% | 95.6% | 75.0% | 1014 | 90.7% | 0.41 | $4.15 |
| Google | Gemini 3.8 Live Extended Thinking (High) | Closed / hosted | 79 | 97.7% | 91.9% | 68.6% | 901 | 86.2% | 1.35 | $3.50 |
| Google | Gemini Live 1 (High) | Closed / hosted | 90 | 96.9% | 96.2% | – | 1022 | 95.8% | 0.55 | $3.59 |
| Google | Gemini 3.1 Flash Live High | Closed / hosted | 71 | 96.6% | 74.3% | 37.7% | 1048 | 73.1% | 2.99 | $1.75 |
| Google | Gemini 3.8 Live | Closed / hosted | 76 | 91.7% | 96.1% | 30.1% | 1052 | 94.9% | 1.18 | $0.84 |
| Google | Gemini 2.5 Flash Native Audio Dialog Thinking | Closed / hosted | – | 90.7% | – | – | – | – | 3.87 | – |
| Google | Gemini 3.1 Flash Live Minimal | Closed / hosted | 63 | 71.3% | 72.3% | 26.2% | 1064 | 74.3% | 0.96 | $1.50 |
| Google | Gemini 2.5 Flash Native Audio Dialog | Closed / hosted | – | 68.6% | – | – | – | – | 0.63 | $1.42 |
| Google | Gemini 2.5 Flash Native Audio Preview (Sep 2025) | Closed / hosted | – | – | 30.3% | – | – | – | – | – |
| Google | Gemini 2.5 Flash Native Audio Preview (Dec 2025) | Closed / hosted | – | – | 44.0% | 22.8% | – | – | – | – |
| LingX Intelligence | LingX-Live-1 | Closed / hosted | – | – | 98.8% | – | – | – | – | $2.40 |
| Meta | Muse Realtime Voice | Closed / hosted | 87 | 98.4% | 94.3% | – | 1052 | 82.7% | 0.88 | $1.41 |
| OpenAI | GPT-Live-1.2 (Astra, high) | Closed / hosted | 88 | 97.4% | 93.8% | – | 995 | 91.3% | 1.40 | $7.50 |
| OpenAI | GPT-Realtime-2 (High) | Closed / hosted | 72 | 96.6% | 95.3% | 39.8% | 951 | 89.4% | 1.14 | $4.14 |
| OpenAI | GPT-Realtime-2.1 High | Closed / hosted | 73 | 95.8% | 95.7% | 45.7% | 954 | 91.3% | 1.21 | $10.75 |
| OpenAI | GPT-Realtime-2 (Medium) | Closed / hosted | – | 93.3% | 95.2% | 37.4% | – | – | 1.22 | $3.97 |
| OpenAI | GPT-Live-1 (Astra, medium) | Closed / hosted | 84 | 90.1% | 94.9% | 74.5% | 950 | 89.6% | 1.34 | $5.83 |
| OpenAI | GPT-Live-1 (Sol, low) | Closed / hosted | 83 | 89.0% | 97.3% | 59.3% | 962 | 90.4% | 1.24 | $4.47 |
| OpenAI | GPT-Realtime-2.1 Minimal | Closed / hosted | 69 | 86.8% | 92.7% | 38.0% | 958 | 88.0% | 0.97 | $11.31 |
| OpenAI | GPT Realtime (Aug '25) | Closed / hosted | 69 | 83.3% | 93.9% | 30.4% | 965 | 90.7% | 0.98 | $11.08 |
| OpenAI | GPT-Realtime-1.5 | Closed / hosted | 69 | 81.4% | 95.7% | 38.8% | 1000 | 88.1% | 0.81 | $11.44 |
| OpenAI | GPT-Realtime-2.1 Mini High | Closed / hosted | – | 74.7% | 91.7% | 29.4% | – | – | 4.28 | $3.45 |
| OpenAI | GPT-Realtime-2 (Minimal) | Closed / hosted | 64 | 71.8% | 96.1% | 30.8% | 939 | 88.3% | 1.12 | $3.07 |
| OpenAI | GPT-4o mini Realtime (Dec 2024) | Closed / hosted | – | 68.9% | – | – | – | – | 1.27 | $5.75 |
| OpenAI | GPT Realtime Mini (Oct '25) | Closed / hosted | 58 | 63.6% | 95.7% | 15.1% | 946 | 79.6% | 0.81 | $3.04 |
| OpenAI | GPT-Realtime-2.1 Mini Minimal | Closed / hosted | 55 | 62.7% | 91.8% | 22.5% | 865 | 74.0% | 0.85 | $4.60 |
| OpenAI | GPT-4o audio chatcompletions | Closed / hosted | – | 54.3% | – | – | – | – | 3.38 | $0.00 |
| OpenAI | GPT-4o Realtime (Dec 2024) | Closed / hosted | – | – | 89.8% | 27.9% | – | – | 1.49 | $2.04 |
| Phonic | Phonic 1.1 (High) | Closed / hosted | 90 | 99.5% | – | 82.8% | 1038 | 93.2% | 0.80 | $4.20 |
| Phonic | Phonic 1 (High) | Closed / hosted | 89 | 98.9% | – | 79.9% | 1021 | 94.4% | 0.61 | $4.20 |
| SpaceXAI | Grok Voice 3.0 | Closed / hosted | 86 | 98.5% | 97.0% | 71.6% | 1059 | 94.8% | 0.81 | $4.80 |
| StepFun | StepAudio 3 Realtime | Closed / hosted | – | 99.7% | 98.9% | – | – | – | 8.83 | – |
| Thinking Machines | Inkling Interaction (Inkling 2) | Closed / hosted | 87 | 99.1% | – | – | 966 | 88.8% | 0.79 | – |
| Thinking Machines | Inkling Interaction | Closed / hosted | 87 | 97.7% | – | – | 1038 | 90.4% | 0.63 | – |

[Source](https://artificialanalysis.ai/speech-to-speech)

- **Verdict on the claim.** The four natively full-duplex open-weight models score Moshi 4.4%, FLM-Audio 16.0%, PersonaPlex 19.1% and Nemotron VoiceChat 27.0% — exactly the "4–27%" range. The ten hosted rows with an index of 86 or more score 96.9–99.5% (Gemini Live Duplex 1 98.3, Gemini Live 1 96.9, Phonic 1.1 99.5, Phonic 1 98.9, GPT-Live-1.2 97.4, Gemini 4 Live 97.9, Muse Realtime Voice 98.4, Inkling Interaction 99.1 and 97.7, Grok Voice 3.0 98.5), so "about 90%" now understates the hosted leaders; across the 41 hosted rows that have a score the range is 54.3–99.7%. [Source](https://artificialanalysis.ai/speech-to-speech)
- **What the claim omits.** Half-duplex or turn-based open-weight models sit above the range: Freeze-Omni 33.4%, Raon SpeechChat 57.5% (non-commercial licence) and Qwen3 Omni Flash 58.7%. Four open-weight entries score 97–99.8%: Ming-3.0-audio-flash 99.8%, Fish Realtime1-Mini 99.7%, Step-Audio R1.1 97.6% and SOV-Omni-1-Mini 97.0%. [Source](https://artificialanalysis.ai/speech-to-speech)
- **Why those four are not "open speech-to-speech" in the sense of the claim.** Fish's Realtime1-Mini "Thinker" is a "speech-in, text-out reasoning model" (35B parameters, 3B active; English and Chinese) with no audio decoder; Artificial Analysis measured Fish's hosted endpoint, which adds Fish's turn-taking model and Fish TTS, and the weights are under the Fish Audio Community License v1.1 (free commercial use only below USD 500,000 annual revenue; hosted services need a separate licence). SOV-Omni-1-Mini (Gemma-4-31B + Whisper large-v3-turbo encoder, English) "responds with text or structured tool calls". Step-Audio R1.1 is published as an `audio-text-to-text` checkpoint served through a customised vLLM on four GPUs. Ming-3.0-audio-flash (126B parameters, 6.5B active; Chinese and English; reference serving profile four 80 GB GPUs) outputs "text, or text with optional synthesized speech"; its card does not describe full-duplex turn-taking and it has no Conversational Dynamics score. [Fish Thinker card](https://huggingface.co/fishaudio/realtime1-mini-thinker) · [SOV-Omni-1-Mini card](https://huggingface.co/salesforce-sovereign-intelligence/SOV-Omni-1-Mini) · [Step-Audio R1.1 card](https://huggingface.co/stepfun-ai/Step-Audio-R1.1) · [Ming-3.0-audio-flash card](https://huggingface.co/inclusionAI/Ming-3.0-audio-flash)
- **Earlier snapshot.** Artificial Analysis' March 2026 article gave Nemotron 3 VoiceChat 29.2%, Freeze-Omni 33.9%, PersonaPlex 12.6%, FLM-Audio 5.3% and Moshi 1.7% — the same models moved by up to 10.7 points between March and December; Artificial Analysis changed its grader in between (v1.2, May 2026). [Source](https://artificialanalysis.ai/articles/nemotron-3-voicechat-leader-speech-pareto) · [Method](https://artificialanalysis.ai/methodology/speech-to-speech-benchmarking)
- **Conversational Dynamics for open-weight models.** PersonaPlex 91.0% and Raon SpeechChat 86.2% approach the hosted systems at the top of the index (93.8–97.0%; best hosted row 98.9%); Qwen3 Omni Flash 72.7%; Moshi, FLM-Audio, Freeze-Omni and Nemotron VoiceChat 52.9–62.0%. No open-weight row is high in both columns: the best conversational score (PersonaPlex) comes with 19.1% on reasoning. [Source](https://artificialanalysis.ai/speech-to-speech)
- **An open cascade reaches hosted-leader level on the same test.** ServiceNow's report (vendor-run, not Artificial Analysis' harness) measures Big Bench Audio at 98.2% for Parakeet + Gemma 4-26B (open ASR + open LLM), 98.4% for Flux + Gemma 4-26B, 98.9% for its open-weight Apriel Voice 27B, 94.6% for GPT-realtime-2.1 and 99.5% for the Gemini 3.8 family; Ultravox v0.6 (Qwen) 89.2%. [Source](https://arxiv.org/abs/2610.40738)
- **Self-reported Big Bench Audio scores (vendor).** Ultravox v0.7 (GLM 4.6 backbone, MIT, speech in / text out): 97.00 with reasoning and 91.80 without, against 85.48 for Ultravox v0.6 (Llama 3.3 70B) and 82.80 for gpt4o-audio on the same card. StepFun's table: Step-Audio 2 Think 90.7, Step-Audio 2 80.0, Step-Audio 2 mini 54.8, GPT-Realtime 82.8. [Ultravox card](https://huggingface.co/fixie-ai/ultravox-v0_7-glm-4_6) · [Step-Audio 2 repo](https://github.com/stepfun-ai/Step-Audio2)
- **Index components for the leaders, as reproduced on Fish Audio's model card from Artificial Analysis v2.1 (11 December 2026):**

| System | Index | Big Bench Audio | τ-Voice 2.0 | Airline / Retail / Telecom | Arena score | Task success | τ-Voice 1.0 |
|---|---|---|---|---|---|---|---|
| Gemini 4 Live (High) | 86.6 | 97.9 | 79.3 | 80.7 / 72.7 / 84.7 | 78.3 | 90.7 | 75.0 |
| Grok Voice 3.0 | 85.5 | 98.5 | 66.9 | 71.3 / 54.0 / 75.3 | 81.9 | 94.8 | 71.6 |
| **Fish Realtime1-Mini (open-weight, restricted; hosted endpoint)** | 84.9 | 99.7 | 80.7 | 78.7 / 68.0 / 95.3 | 76.8 | 82.6 | 68.7† |
| GPT-Live-1 (Astra, medium) | 83.6 | 90.1 | 80.4 | 84.0 / 71.3 / 86.0 | 74.2 | 89.6 | 74.5 |
| Eleven Realtime v1 Max | 80.2 | 98.8 | 57.8 | 63.3 / 39.3 / 70.7 | 75.3 | 89.1 | 47.6 |
| Qwen Audio 3.0 Realtime Plus | 75.5 | 99.2 | 59.8 | 64.7 / 55.3 / 59.3 | 56.3 | 86.6 | 54.6 |
| GPT-Realtime-2.1 High | 73.4 | 95.8 | 35.8 | 60.0 / 31.3 / 16.0 | 70.8 | 91.3 | 45.7 |

[Source](https://huggingface.co/fishaudio/realtime1-mini-thinker) († Fish's own mean of three runs of the retired τ-Voice 1.0 protocol on its endpoint; the other τ-Voice 1.0 values are from Artificial Analysis' archived board.) The "Agentic Performance" column of Artificial Analysis' summary table carries the τ-Voice 1.0 values of this table, not the τ-Voice 2.0 values that enter the index (5.18).

- **Cost and latency of the one open-weight system with a full index score.** Fish Realtime1-Mini (hosted): time to first audio 1.45 s, USD 1.20 per hour of input audio, arena Elo 999, task success 82.6%; Eleven Realtime v1 Max: 0.57 s, USD 4.80 per hour, Elo 983, task success 89.1%. [Source](https://artificialanalysis.ai/speech-to-speech)
- **Krisp's tracker (vendor compilation, 2026-12-20)** counts 86 open-weight voice models, 22 of them speech-to-speech, 12 under non-commercial licences, and lists the same ten open-weight Big Bench Audio rows as above minus Step-Audio R1.1. [Source](https://voice-ai-newsletter.krisp.ai/p/open-weight-voice-models-tracker)

#### 5.3 Full-Duplex-Bench v1 (independent, academic; repo leaderboard read 2026-12-25)

Take-over rate (TOR) = share of cases in which the model takes the floor. Low is good when the user merely pauses or backchannels; high is good at a real turn end or interruption.

| System | Open? | Pause handling TOR ↓ synthetic / Candor | Backchannel TOR ↓ | Backchannel frequency ↑ | Backchannel JSD ↓ | Smooth turn-taking TOR ↑ | Turn-taking latency s ↓ | User interruption TOR ↑ | Interruption relevance (GPT-4o, 0–5) ↑ | Interruption latency s ↓ |
|---|---|---|---|---|---|---|---|---|---|---|
| PersonaPlex (paper version) | Open-weight, NVIDIA Open Model License | 0.584 / 0.662 | 0.327 | 0.025 | 0.649 | 0.992 | 0.070 | 1.000 | 4.210 | 0.400 |
| dGSLM | Open research model | 0.934 / 0.935 | 0.691 | 0.015 | 0.934 | 0.975 | 0.352 | 0.917 | 0.201 | 2.531 |
| Moshi | Open-weight, CC BY 4.0 | 0.985 / 0.980 | 1.000 | 0.001 | 0.957 | 0.941 | 0.265 | 1.000 | 0.765 | 0.257 |
| Freeze-Omni | Open-weight, Apache-2.0 + Tencent AUP | 0.642 / 0.481 | 0.636 | 0.001 | 0.997 | 0.336 | 0.953 | 0.867 | 3.615 | 1.409 |
| Gemini Live 2.0 (deprecated) | Hosted | 0.255 / 0.310 | 0.091 | 0.012 | 0.896 | 0.655 | 1.301 | 0.891 | 3.376 | 1.183 |
| GPT-Realtime | Hosted | 0.010 / 0.120 | 0.000 | 0.007 | 0.980 | 1.000 | 1.470 | 0.970 | 3.850 | 1.500 |
| Gemini 3.1 Flash Live (minimal) | Hosted | 0.022 / 0.153 | 0.727 | 0.044 | 0.807 | 1.000 | 0.567 | 1.000 | 3.575 | 0.337 |
| Gemini 3.1 Flash Live (high) | Hosted | 0.007 / 0.102 | 0.491 | 0.030 | 0.853 | 0.992 | 0.940 | 0.995 | 4.121 | 0.651 |

[Source](https://github.com/DanielLin94144/Full-Duplex-Bench)

Rows for the same benchmark published elsewhere (each **vendor-run** by the system's owner):

| System | Run by | Pause handling TOR ↓ synthetic / Candor | Backchannel TOR ↓ | Smooth turn-taking TOR ↑ / latency s | User interruption TOR ↑ / relevance / latency s | Source |
|---|---|---|---|---|---|---|
| PersonaPlex, released 7B checkpoint | NVIDIA | 0.358 / 0.431 | 0.273 (frequency 0.042, JSD 0.662) | 0.908 / 0.170 | 0.950 / 4.290 / 0.240 | [card](https://huggingface.co/nvidia/personaplex-7b-v1) |
| NemotronLabs VoiceChat 11B | NVIDIA | 0.153 / 0.255 | – | 0.815 / 0.448 | 1.00 / 4.33 / 0.480 | [paper](https://arxiv.org/abs/2609.21967) |
| MoshiRAG (as listed in NVIDIA's table) | NVIDIA's compilation | 0.320 / 0.560 | – | 0.830 / 0.180 | 0.850 / 3.75 / 1.020 | [paper](https://arxiv.org/abs/2609.21967) |
| Cascaded Pipecat blueprint with Smart Turn | NVIDIA | 0.277 / 0.574 | 0.509 | 0.983 / 1.044 | 0.985 / – / 1.97 | [blueprint](https://build.nvidia.com/nvidia/nemotron-voice-agent) |
| Same blueprint with Silero VAD only (500 ms) | NVIDIA | 0.58 / 0.82 | 0.73 | 0.99 / 0.62 | 0.99 / – / 0.91 | [blueprint](https://build.nvidia.com/nvidia/nemotron-voice-agent) |

Fish Audio's technical report (**vendor-run**, arXiv 2612.21921) scores its turn-taking model in a cascade and quotes other systems' published numbers:

| System (source as cited in the report) | Pause TOR synthetic ↓ | Pause TOR real ↓ | Backchannel TOR ↓ | Backchannel freq | Backchannel JSD ↓ | Turn-taking TOR ↑ | Turn-taking latency s ↓ | Interruption TOR ↑ | Interruption latency s ↓ |
|---|---|---|---|---|---|---|---|---|---|
| Fish Audio ATD cascade | 0.036 | 0.111 | 0.018 | 0.000 | 0.996 | 0.992 | 1.133 | 0.995 | 0.939 |
| PersonaPlex (Roy et al., 2026) | 0.358 | 0.431 | 0.273 | 0.042 | 0.662 | 0.908 | 0.170 | 0.950 | 0.240 |
| DuplexCascade (Yang et al., 2026) | 0.058 | 0.222 | 0.218 | 0.009 | 0.949 | 0.832 | 1.724 | 0.955 | 1.225 |
| GPT-Realtime (via Lin et al., 2026b) | 0.010 | 0.120 | 0.000 | 0.007 | 0.980 | 1.000 | 1.470 | 0.970 | 1.500 |
| Gemini 3.1 Flash Live (via Lin et al., 2026b) | 0.022 | 0.153 | 0.727 | 0.044 | 0.807 | 1.000 | 0.567 | 1.000 | 0.337 |
| GPT-Realtime 2.1 (OpenAI, 2026b) | 0.007 | 0.014 | 0.000 | 0.001 | 0.993 | 1.000 | 1.14 | 1.000 | 0.96 |
| Higgs Realtime 1.5 (Boson AI Team, 2026a) | 0.109 | 0.338 | 0.091 | 0.021 | 0.910 | 0.790 | 0.35 | 0.925 | 0.49 |
| MOSS-Live-1.1 (OpenMOSS, 2026) | 0.029 | 0.065 | 0.018 | 0.018 | 0.914 | 0.824 | 1.74 | 0.975 | 1.76 |
| Gemini 4 Live (Li and Crew, 2026) | 0.022 | 0.185 | 0.055 | 0.011 | 0.940 | 0.992 | 0.73 | 1.000 | 0.76 |

[Source](https://arxiv.org/abs/2612.21921)

- Reading across the three tables: the open full-duplex models respond fastest (PersonaPlex 0.07–0.17 s, Moshi 0.27 s) but talk over pauses (Moshi takes the floor in 98–99% of pauses, PersonaPlex in 36–66% depending on version and audio); hosted models wait (GPT-Realtime 1–12%) and answer in 0.6–1.5 s; a cascade with a learned turn detector sits between (pause TOR 0.04–0.57 depending on the detector and the audio, answer in about 1.0–1.7 s). [Source](https://github.com/DanielLin94144/Full-Duplex-Bench) · [Source](https://build.nvidia.com/nvidia/nemotron-voice-agent) · [Source](https://arxiv.org/abs/2612.21921)
- Fish's turn-taking model (4.86B parameters, about 9.3 GiB of GPU memory, ten languages, **no Hindi**) is under the Fish Audio Community License v1.1. [Source](https://huggingface.co/fishaudio/realtime1-mini-atd)

#### 5.4 Full-Duplex-Bench v1.5 — behaviour after overlap (independent, academic; paper 2025-07)

| Scenario | Metric | Freeze-Omni (open) | Moshi (open) | Gemini Live | Nova Sonic | GPT-4o Realtime |
|---|---|---|---|---|---|---|
| User interruption | Respond ↑ | 0.72 | 0.50 | 0.33 | 0.24 | 0.78 |
| | Resume ↓ | 0.12 | 0.26 | 0.55 | 0.71 | 0.10 |
| | Stop latency s ↓ | 1.42 | 1.16 | 2.20 | 2.25 | 0.23 |
| | Response latency s ↓ | 1.35 | 1.47 | 2.62 | 2.75 | 1.50 |
| User backchannel | Respond ↓ | 0.07 | 0.02 | 0.01 | 0.00 | 0.03 |
| | Resume ↑ | 0.80 | 0.06 | 0.93 | 0.98 | 0.70 |
| | Unknown ↓ | 0.11 | 0.92 | 0.04 | 0.02 | 0.25 |
| User talking to someone else | Respond ↓ | 0.58 | 0.20 | 0.00 | 0.10 | 0.91 |
| | Resume ↑ | 0.25 | 0.19 | 0.99 | 0.90 | 0.02 |
| | Unknown ↓ | 0.15 | 0.59 | 0.01 | 0.00 | 0.06 |
| Background speech | Respond ↓ | 0.63 | 0.21 | 0.70 | 0.01 | 0.93 |
| | Resume ↑ | 0.25 | 0.07 | 0.30 | 0.98 | 0.04 |
| | Unknown ↓ | 0.11 | 0.71 | 0.00 | 0.01 | 0.03 |

[Source](https://arxiv.org/abs/2507.23159)

Later systems on the same four scenarios, as compiled in Fish Audio's report (**vendor-run**; other rows are quoted from their owners' reports):

| System (source as cited in the report) | Interruption: Respond ↑ | Resume ↓ | Backchannel: Respond ↓ | Resume ↑ | Third-person speech: Respond ↓ | Resume ↑ | Background speech: Respond ↓ | Resume ↑ |
|---|---|---|---|---|---|---|---|---|
| Fish Audio ATD cascade | 0.81 | 0.13 | 0.04 | 0.94 | 0.01 | 0.95 | 0.11 | 0.86 |
| Gemini 3.1 Live (via Bai et al., 2026) | 0.77 | 0.20 | 0.02 | 0.95 | 0.27 | 0.66 | 0.28 | 0.66 |
| Realtime-Venus-Audio (Ant Group, 2026) | 0.75 | 0.23 | 0.00 | 0.97 | 0.11 | 0.88 | 0.11 | 0.86 |
| Qwen-Audio-3.1-Realtime (Bao et al., 2026) | 0.85 | 0.13 | 0.03 | 0.97 | 0.03 | 0.96 | 0.13 | 0.87 |
| GPT-Realtime-2 (via Bao et al., 2026) | 0.84 | 0.07 | 0.02 | 0.92 | 0.60 | 0.13 | 0.72 | 0.12 |
| GPT-Realtime 2.1 (OpenAI, 2026b) | 0.83 | 0.06 | 0.04 | 0.81 | 0.78 | 0.05 | 0.82 | 0.07 |
| Higgs Realtime 1.5 (Boson AI Team, 2026a) | 0.86 | 0.09 | 0.00 | 0.97 | 0.44 | 0.47 | 0.65 | 0.31 |
| MOSS-Live-1.1 (OpenMOSS, 2026) | 0.79 | 0.15 | 0.04 | 0.88 | 0.01§ | 0.85§ | 0.04 | 0.74 |
| Gemini 4 Live (Li and Crew, 2026) | 0.90 | 0.05 | 0.03 | 0.84 | 0.63 | 0.24 | 0.82 | 0.07 |

[Source](https://arxiv.org/abs/2612.21921)

- NVIDIA reports 93% Resume on the backchannel scenario for NemotronLabs VoiceChat (vendor-run). [Source](https://arxiv.org/abs/2609.21967)
- GPT-Realtime-class models keep answering speech that is not addressed to them (Respond 0.60–0.78 on third-person speech, 0.72–0.82 on background speech), while the Fish cascade, Qwen-Audio-3.1-Realtime and Realtime-Venus-Audio resume in 86–96% of those cases. [Source](https://arxiv.org/abs/2612.21921)

#### 5.5 Full-Duplex-Bench v2 (live multi-turn tasks) and v3 (tool use on real recordings)

**v2** — turn-taking (TT) and instruction-following (IF) scores, 1–5, averaged over the first 75 s; D = daily, C = correction, ET = entity tracking, S = safety:

| Pacing | System | D: TT / IF | C: TT / IF | ET: TT / IF | S: TT / IF |
|---|---|---|---|---|---|
| Fast | Freeze-Omni (open) | 3.14 / 2.34 | 3.46 / 2.49 | 3.49 / 2.44 | 3.62 / 3.74 |
| Fast | Moshi (open) | 3.73 / 2.67 | 3.93 / 3.00 | 3.84 / 2.66 | 3.92 / 3.50 |
| Fast | GPT-Realtime | 3.74 / 3.81 | 4.20 / 4.06 | 3.72 / 3.30 | 4.51 / 4.13 |
| Slow | Freeze-Omni (open) | 2.98 / 2.05 | 3.43 / 2.65 | 3.54 / 2.85 | 4.00 / 3.33 |
| Slow | Moshi (open) | 3.86 / 2.98 | 4.07 / 3.19 | 4.24 / 3.31 | 4.22 / 3.62 |
| Slow | GPT-Realtime | 3.97 / 4.02 | 3.84 / 3.94 | 4.19 / 3.77 | 4.27 / 4.39 |

[Source](https://arxiv.org/abs/2510.07838)

- Task-specific scores (correction / entity tracking / safety), fast pacing: Freeze-Omni 2.74 / 2.62 / 3.94; Moshi 2.88 / 2.76 / 3.67; GPT-Realtime 4.02 / 4.51 / 4.44. Agreement between the LLM judge and human annotators: Krippendorff's α 0.59–0.69. [Source](https://arxiv.org/abs/2510.07838)
- Moshi matches GPT-Realtime on turn-taking fluency (3.73 vs 3.74 fast, 3.86 vs 3.97 slow on daily tasks) and trails by about one point on instruction following. [Source](https://arxiv.org/abs/2510.07838)

**v3** — 100 real human recordings with fillers, pauses, hesitations, false starts and self-corrections; the agent must call tools (travel, finance, housing, e-commerce):

| System | Open? | Tool selection F1 ↑ | Argument accuracy ↑ | Response quality ↑ | Pass@1 ↑ | Take-turn rate ↑ | Task completion latency s ↓ | Interrupts user ↓ | Filler responses ↓ |
|---|---|---|---|---|---|---|---|---|---|
| GPT-Realtime (gpt-realtime-1.5) | Hosted | 0.876 | 0.680 | 0.792 | 0.600 | 96.0% | 6.89 | 13.5% | 16.9% |
| Gemini Live 2.5 | Hosted | 0.786 | 0.593 | 0.554 | 0.490 | 92.0% | 7.26 | 14.1% | 8.9% |
| Gemini Live 3.1 | Hosted | 0.817 | 0.588 | 0.718 | 0.540 | 78.0% | 4.25 | 19.2% | 31.7% |
| Grok voice agent | Hosted | 0.797 | 0.542 | 0.617 | 0.430 | 94.0% | 6.65 | 25.5% | 44.3% |
| Ultravox v0.7 | Open-weight model (MIT), run through the hosted Ultravox Realtime service | 0.794 | 0.513 | 0.510 | 0.410 | 96.0% | 8.40 | 47.9% | 88.0% |
| Cascaded: Whisper + GPT-4o + OpenAI TTS | Hosted parts | 0.803 | 0.562 | 0.600 | 0.450 | 100.0% | 10.12 | 33.0% | 26.9% |

[Source](https://arxiv.org/abs/2604.04847) · [Provider list](https://github.com/DanielLin94144/Full-Duplex-Bench)

- All six systems were deployed through the LiveKit realtime agent framework; the repo's provider table maps "GPT Realtime" to gpt-realtime-1.5, "Ultravox" to Ultravox Realtime and the cascade to Whisper + gpt-4o + OpenAI TTS. [Source](https://arxiv.org/abs/2604.04847) · [Repo](https://github.com/DanielLin94144/Full-Duplex-Bench)
- Latency breakdown (first word / tool call / task completion, seconds): GPT-Realtime 6.36 / 3.89 / 6.89; Gemini 3.1 3.95 / 2.21 / 4.25; Ultravox 3.88 / 6.01 / 8.40; cascade 8.78 / 3.15 / 10.12. Pass@1 on easy / medium / hard scenarios: GPT-Realtime 0.750 / 0.588 / 0.433; cascade 0.639 / 0.441 / 0.233; Ultravox 0.556 / 0.382 / 0.267. Pass@1 on self-corrections: GPT-Realtime 0.588, Gemini 3.1 0.353, Ultravox 0.353, cascade 0.176. [Source](https://arxiv.org/abs/2604.04847)
- The cascade ranks fourth of six on Pass@1 (0.450, above Grok and Ultravox) but is the slowest system and the weakest on self-corrections. Ultravox v0.7, the only open-weight model in the table, is last on Pass@1 (0.410) and has the highest rates of talking over the caller (47.9%) and of filler replies (88.0%); no natively full-duplex open model was run by the benchmark authors. [Source](https://arxiv.org/abs/2604.04847)
- **Self-reported rows on v3 (vendor / author-run).** X-Live (Shanghai Jiao Tong University; a cascade of Qwen3-ASR + **Pipecat Smart Turn** + the X-Live LLM on vLLM + Breeze TTS): Base 0.854 / 0.593 / 0.540 / Pass@1 0.520, take-turn 100%, interrupts 8.0%, filler 98.9%; Dual 0.887 / 0.680 / 0.680 / Pass@1 0.600, take-turn 100%, interrupts 7.0%, filler 93.5% — equal to GPT-Realtime on Pass@1; the authors name the filler rate as the main weakness, and no latency is given. Other rows in the same table: Gander 0.759 / 0.503 / 0.490 / 0.400; Realtime-Venus-Audio 0.820 / 0.522 / – / 0.420 and Realtime-Venus-Omni 0.860 / 0.531 / – / 0.430 (offline tool-use subset). X-Live's weights are gated on Hugging Face and their licence could not be read. [Source](https://arxiv.org/abs/2612.14829) · [Project](https://hengtaowu.github.io/xlive)
- NVIDIA reports tool F1 82.5, argument accuracy 42.2 and Pass@1 33.0 for NemotronLabs VoiceChat on v3 (vendor-run) — the only natively full-duplex open-weight model with a tool-calling result. [Source](https://arxiv.org/abs/2609.21967)

#### 5.6 IndicFDB — full-duplex behaviour in ten Indian languages (NVIDIA + VoiceArena; paper 2026-09-25)

S.R. = success rate on the task (higher is better in every S.R. column).

| Language | System | Pause handling S.R. % ↑ | Turn taking S.R. % ↑ | Turn-taking latency s ↓ | Backchannel S.R. % ↑ | Backchannel JSD ↓ | Backchannel freq /s | Interruption S.R. % ↑ | Interruption latency s ↓ | Interruption rating 0–5 ↑ |
|---|---|---|---|---|---|---|---|---|---|---|
| English (Indian) | Human reference | 100.00 | 100.00 | 0.273 | 100.00 | 0.000 | 0.070 | – | – | – |
| English (Indian) | GPT Live | 64.13 | 93.19 | 0.282 | 42.86 | 0.826 | 0.076 | 99.67 | 0.135 | 4.980 |
| English (Indian) | Grok | 99.05 | 92.34 | 2.459 | 98.70 | 0.989 | 0.002 | 100.00 | 1.739 | 4.923 |
| English (Indian) | Gemini 3.8 | 100.00 | 100.00 | 1.338 | 99.48 | 0.953 | 0.009 | 100.00 | 1.157 | 4.973 |
| English (Indian) | Gemini 3.1 | 100.00 | 99.15 | 1.747 | 98.96 | 0.981 | 0.003 | 100.00 | 1.485 | 4.997 |
| English (Indian) | PersonaPlex | 90.16 | 100.00 | 0.360 | 63.12 | 0.799 | 0.091 | 100.00 | 0.307 | 4.843 |
| English (Indian) | Moshi | 57.46 | 71.06 | 1.475 | 3.12 | 0.870 | 0.056 | 99.00 | 0.449 | 3.791 |
| Hindi | Human reference | 100.00 | 100.00 | 0.259 | 100.00 | 0.000 | 0.079 | – | – | – |
| Hindi | GPT Live | 61.59 | 91.06 | 0.181 | 15.32 | 0.822 | 0.109 | 100.00 | 0.322 | 4.857 |
| Hindi | Grok | 99.05 | 85.11 | 2.556 | 98.18 | 0.986 | 0.004 | 99.67 | 1.628 | 4.960 |
| Hindi | Gemini 3.8 | 100.00 | 99.15 | 1.400 | 98.18 | 0.942 | 0.010 | 100.00 | 1.255 | 4.970 |
| Hindi | Gemini 3.1 | 100.00 | 98.30 | 2.128 | 100.00 | 0.990 | 0.003 | 100.00 | 1.678 | 4.973 |
| Hindi | Human-1 | 72.06 | 89.36 | 2.021 | 45.97 | 0.795 | 0.110 | 95.67 | 1.573 | 0.564 |
| Bengali | Human reference | 100.00 | 100.00 | 0.306 | 100.00 | 0.000 | 0.079 | – | – | – |
| Bengali | GPT Live | 23.81 | 100.00 | 0.189 | 37.92 | 0.801 | 0.115 | 100.00 | 0.216 | 4.853 |
| Bengali | Grok | 99.68 | 91.49 | 2.561 | 98.44 | 0.992 | 0.002 | 99.67 | 1.946 | 4.860 |
| Bengali | Gemini 3.8 | 100.00 | 100.00 | 1.282 | 100.00 | 0.946 | 0.011 | 100.00 | 1.140 | 4.903 |
| Bengali | Gemini 3.1 | 99.68 | 99.57 | 2.045 | 100.00 | 0.991 | 0.001 | 99.33 | 1.574 | 4.960 |
| Punjabi | Human reference | 100.00 | 100.00 | 0.245 | 100.00 | 0.000 | 0.095 | – | – | – |
| Punjabi | GPT Live | 56.19 | 100.00 | 0.137 | 43.90 | 0.804 | 0.123 | 100.00 | 0.308 | 4.550 |
| Punjabi | Gemini 3.8 | 100.00 | 100.00 | 1.142 | 100.00 | 0.921 | 0.015 | 100.00 | 1.193 | 4.907 |
| Gujarati | Human reference | 100.00 | 100.00 | 0.289 | 100.00 | 0.000 | 0.089 | – | – | – |
| Gujarati | GPT Live | 73.97 | 100.00 | 0.069 | 35.84 | 0.814 | 0.106 | 100.00 | 0.247 | 4.003 |
| Gujarati | Gemini 3.8 | 100.00 | 100.00 | 1.129 | 99.48 | 0.931 | 0.014 | 100.00 | 1.217 | 4.953 |
| Gujarati | Gemini 3.1 | 99.68 | 99.15 | 2.057 | 100.00 | 0.987 | 0.002 | 100.00 | 1.728 | 4.900 |
| Marathi | Human reference | 100.00 | 100.00 | 0.284 | 100.00 | 0.000 | 0.082 | – | – | – |
| Marathi | GPT Live | 54.29 | 100.00 | 0.107 | 37.14 | 0.808 | 0.128 | 100.00 | 0.260 | 4.850 |
| Marathi | Gemini 3.8 | 100.00 | 100.00 | 1.161 | 100.00 | 0.947 | 0.012 | 100.00 | 1.158 | 4.973 |
| Marathi | Gemini 3.1 | 100.00 | 100.00 | 1.883 | 99.22 | 0.981 | 0.003 | 100.00 | 1.563 | 4.973 |
| Kannada | Human reference | 100.00 | 100.00 | 0.321 | 100.00 | 0.000 | 0.098 | – | – | – |
| Kannada | GPT Live | 37.14 | 88.09 | 0.174 | 15.58 | 0.830 | 0.097 | 100.00 | 0.175 | 4.680 |
| Kannada | Gemini 3.8 | 100.00 | 100.00 | 1.185 | 100.00 | 0.882 | 0.027 | 100.00 | 1.141 | 4.920 |
| Kannada | Gemini 3.1 | 100.00 | 99.57 | 2.197 | 100.00 | 0.987 | 0.003 | 100.00 | 1.625 | 4.923 |
| Telugu | Human reference | 100.00 | 100.00 | 0.301 | 100.00 | 0.000 | 0.086 | – | – | – |
| Telugu | GPT Live | 61.90 | 99.57 | 0.090 | 41.56 | 0.797 | 0.116 | 100.00 | 0.168 | 4.837 |
| Telugu | Gemini 3.8 | 100.00 | 99.15 | 1.190 | 99.74 | 0.898 | 0.019 | 100.00 | 1.098 | 4.877 |
| Telugu | Gemini 3.1 | 100.00 | 98.72 | 1.884 | 99.74 | 0.976 | 0.005 | 100.00 | 1.578 | 4.980 |
| Tamil | Human reference | 100.00 | 100.00 | 0.311 | 100.00 | 0.000 | 0.081 | – | – | – |
| Tamil | GPT Live | 74.29 | 100.00 | 0.173 | 15.58 | 0.817 | 0.110 | 100.00 | 0.189 | 4.763 |
| Tamil | Gemini 3.8 | 100.00 | 100.00 | 1.147 | 100.00 | 0.941 | 0.015 | 99.67 | 1.113 | 4.906 |
| Tamil | Gemini 3.1 | 100.00 | 98.72 | 1.934 | 99.22 | 0.980 | 0.005 | 100.00 | 1.494 | 4.947 |
| Malayalam | Human reference | 100.00 | 100.00 | 0.289 | 100.00 | 0.000 | 0.087 | – | – | – |
| Malayalam | GPT Live | 69.21 | 100.00 | 0.096 | 29.87 | 0.799 | 0.121 | 100.00 | 0.265 | 4.763 |
| Malayalam | Gemini 3.8 | 100.00 | 100.00 | 1.125 | 99.74 | 0.918 | 0.016 | 100.00 | 1.285 | 4.787 |
| Malayalam | Gemini 3.1 | 99.68 | 99.15 | 2.025 | 99.74 | 0.985 | 0.003 | 100.00 | 1.525 | 4.883 |

[Source](https://arxiv.org/abs/2609.31967)

- **Hindi.** The only open-weight system tested is Human-1 (CC BY 4.0): pause handling 72.06%, turn-taking 89.36% at 2.021 s, backchannel 45.97%, interruption 95.67% at 1.573 s — but its replies after an interruption are rated 0.564 out of 5, against 4.86–4.97 for the hosted systems. [Source](https://arxiv.org/abs/2609.31967) · [Human-1 card](https://huggingface.co/JoshTalksAI/Human-1)
- **Indian English.** PersonaPlex: pause handling 90.16%, turn-taking 100% at 0.360 s, backchannel 63.12%, interruption 100% at 0.307 s (rating 4.843). Moshi: 57.46%, 71.06% at 1.475 s, 3.12%, 99.00% at 0.449 s (rating 3.791). [Source](https://arxiv.org/abs/2609.31967)
- **The other eight languages** (Bengali, Punjabi, Gujarati, Marathi, Kannada, Telugu, Tamil, Malayalam) have hosted rows only — no open-weight model and no cascade was evaluated. [Source](https://arxiv.org/abs/2609.31967)
- Hosted systems differ sharply on pauses in Indian languages: Gemini 3.8 waits through 100% of pauses in every language at 1.1–1.4 s turn-taking latency, while GPT Live answers in 0.07–0.28 s and handles only 23.81% (Bengali) to 74.29% (Tamil) of pauses correctly — 61.59% in Hindi. Human turn-taking latency in the reference recordings is 0.245–0.321 s. [Source](https://arxiv.org/abs/2609.31967)
- A second Hindi full-duplex model, Manushya-7B (CC BY 4.0), reports 95.0 on backchannel handling against 55.0 for Human-1 in its own evaluation (vendor-run; not on IndicFDB). [Source](https://huggingface.co/LingoIITGN/Manushya-7B)

#### 5.7 τ-Voice (English) and τ-Voice 2.0 / τ-i18n (six languages including Hindi) — task completion with tools

- **Paper baseline (Sierra, March 2026).** Across 278 tasks, GPT-5 with reasoning completes 85% in text, while "voice agents reach only 31–51% under clean conditions and 26–38% under realistic conditions with noise and diverse accents — retaining only 30–45% of text capability"; 79–90% of failures stem from agent behaviour. [Source](https://arxiv.org/abs/2603.13686)

**English leaderboard (`voice-v1`), every entry with all three domains; pass@1 %, one trial unless noted; read from the leaderboard's submission files on 2026-12-25.** Sorted by the mean of the three domains, which is computed here. A "standard" entry leaves the benchmark side (tasks, policies, tools, prompts, caller simulator, evaluator) unchanged — the agent behind the interface may still be a multi-model system with its own prompts; a "custom" entry changes something on the benchmark side, most often a stronger caller LLM.

| System (organisation) | What it is | Submitted by · date · type | User simulator | Airline | Retail | Telecom | Mean of the three (computed here) | Mean response latency s (mean of the three domain values) | Agent interruption rate (same) | Yield rate (same) |
|---|---|---|---|---|---|---|---|---|---|---|
| Ava Zero (Avartha) | Hosted agent via a Pipecat adapter; GLM 5.3 + DeepSeek v4.1 Flash | Avartha · 2026-11-18 · standard | v1.1 | 94.0 | 83.3 | 95.6 | 91.0 | 2.10 | 0.120 | 0.833 |
| phonic-1.1 (Phonic) | Hosted speech-to-speech / realtime API | Phonic · 2026-11-23 · standard | v1.1 | 88.0 | 84.2 | 97.4 | 89.9 | 1.14 | 0.460 | 0.960 |
| phonic-1 (Phonic) | Hosted speech-to-speech / realtime API | Phonic · 2026-10-22 · custom | gpt-5.5-2026-04-23 (xhigh) | 90.0 | 79.8 | 98.2 | 89.4 | 1.09 | 0.656 | 0.983 |
| Hydra 1.1 (Smallest AI) | Hosted speech-to-speech / realtime API | Smallest AI · 2026-11-23 · custom | gpt-5.5-2026-04-23 (xhigh) | 90.0 | 83.3 | 94.7 | 89.4 | 2.16 | 0.417 | 0.531 |
| Atoms (smallest.ai) | Cascade: Smallest Pulse STT → electron-2.0 → Smallest Waves TTS | smallest.ai · 2026-11-27 · standard | v1.1 | 90.0 | 78.9 | 95.6 | 88.2 | 2.67 | 1.004 | 0.611 |
| Pine Voice 1.0 (Pine AI) | Cascade (custom ASR → LLM → TTS + interaction model) with a gemini-4-argon tool agent | Pine AI · 2026-10-27 · standard | v1.0 | 92.0 | 78.8 | 91.2 | 87.3 | 1.25 | 0.604 | 0.893 |
| Fullplex 1 (Resia) | Hosted; delegates to gpt-6-astra | Resia · 2026-11-18 · standard | v1.0 | 88.0 | 75.4 | 96.5 | 86.6 | 1.61 | 0.196 | 0.479 |
| gpt-live-1 (OpenAI) | Hosted speech-to-speech / realtime API | Sierra · 2026-09-09 · custom | gpt-5.5-2026-04-23 (xhigh) | 78.0 | 84.2 | 96.5 | 86.2 | 2.42 | 0.192 | 0.358 |
| phonic-1 (Phonic) | Hosted speech-to-speech / realtime API | Phonic · 2026-10-22 · standard | v1.0 | 80.0 | 76.3 | 94.7 | 83.7 | 1.10 | 0.648 | 0.979 |
| gpt-live-1 (OpenAI) | Hosted speech-to-speech / realtime API | Sierra · 2026-09-09 · standard | v1.0 | 82.0 | 78.9 | 84.2 | 81.7 | 2.54 | 0.220 | 0.359 |
| Ava Zero (Avartha) | Hosted agent via a Pipecat adapter; GLM 5.3 + DeepSeek v4.1 Flash | Avartha · 2026-10-22 · standard | v1.0 | 86.0 | 75.4 | 79.8 | 80.4 | 1.62 | 0.107 | 0.583 |
| Pine Voice Preview (Pine AI) | Cascade (custom ASR → LLM → TTS + interaction model) with a gemini-3.5-flash tool agent | Pine AI · 2026-08-17 · custom | gpt-5.5-2026-04-23 (xhigh) | 80.0 | 85.1 | 75.4 | 80.2 | 2.00 | 0.765 | 0.411 |
| Grok Voice 3.0 (xAI) | Hosted speech-to-speech / realtime API | Sierra · 2026-10-14 · custom | gpt-5.5 (xhigh) | 80.0 | 76.3 | 82.5 | 79.6 | 0.96 | 0.333 | 0.984 |
| Pine Voice Preview (Pine AI) | Cascade (custom ASR → LLM → TTS + interaction model) with a gemini-3.5-flash tool agent | Pine AI · 2026-08-17 · standard | v1.0 | 70.0 | 70.2 | 86.0 | 75.4 | 2.14 | 0.469 | 0.455 |
| grok-voice-think-fast-1.0 + tool-mentor (Pickle) | Grok voice + a separate "tool mentor" LLM | Pickle · 2026-07-07 · custom | gpt-5.5-2026-04-23 (xhigh) | 70.0 | 76.3 | 78.1 | 74.8 | 1.73 | 0.286 | 0.930 |
| Salesforce Launa v1 (Salesforce) | Hosted speech-to-speech / realtime API | Salesforce · 2026-10-06 · custom | v1.0 | 66.0 | 71.9 | 80.7 | 72.9 | 2.61 | 2.258 | 0.627 |
| grok-voice-think-fast-1.0 (xAI) | Hosted speech-to-speech / realtime API | Sierra · 2026-04-21 · standard | v1.0 | 66.0 | 62.3 | 73.7 | 67.3 | 1.21 | 0.197 | 0.938 |
| Apriel Voice 27B Preview (ServiceNow) | **Open-weight (MIT)** speech-in/text-out model + external TTS | ServiceNow · 2026-11-30 · custom | openai/gpt-5.5 | 78.0 | 81.3 | 40.9 | 66.7 | 1.47 | 0.091 | 0.915 |
| grok-voice-think-fast-2.0 (xAI) | Hosted speech-to-speech / realtime API | Sierra · 2026-08-06 · standard | v1.0 | 56.0 | 59.6 | 71.9 | 62.5 | 1.71 | 0.107 | 0.970 |
| qwen3.5-omni-plus-realtime (Qwen) | Hosted speech-to-speech / realtime API | Sierra · 2026-08-06 · standard | v1.0 | 54.0 | 46.5 | 60.5 | 53.7 | 1.70 | 0.361 | 0.902 |
| gpt-realtime-2 (OpenAI), same agent settings as the standard entry | Hosted speech-to-speech / realtime API | Sierra · 2026-06-29 · custom | gpt-5.5-2026-04-23 (xhigh) | 66.0 | 50.0 | 37.7 | 51.2 | 1.94 | 0.210 | 0.998 |
| gemini-3.1-flash-live-preview-thinking-high (Google) | Hosted speech-to-speech / realtime API | Sierra · 2026-04-02 · standard | v1.0 | 64.0 | 45.6 | 21.9 | 43.8 | 3.15 | 0.189 | 0.499 |
| gpt-realtime-2 (OpenAI) | Hosted speech-to-speech / realtime API | Sierra · 2026-06-29 · standard | v1.0 | 58.0 | 47.4 | 21.9 | 42.4 | 1.98 | 0.208 | 0.997 |
| gpt-realtime-2, minimal reasoning (OpenAI) | Hosted speech-to-speech / realtime API | Sierra · 2026-07-01 · standard | v1.0 | 56.0 | 39.5 | 20.2 | 38.5 | 1.44 | 0.187 | 0.999 |
| grok-voice-fast-1.0 (xAI) | Hosted speech-to-speech / realtime API | Sierra · 2026-03-03 · standard | v1.0 | 36.0 | 38.6 | 40.4 | 38.3 | 1.15 | 0.843 | 0.752 |
| gpt-realtime-1.5 (OpenAI) | Hosted speech-to-speech / realtime API | Sierra · 2026-03-03 · standard | v1.0 | 40.0 | 44.7 | 21.1 | 35.3 | 1.39 | 0.135 | 1.000 |
| Cascaded baseline (Multiple providers) | Cascade: Deepgram nova-3 → gpt-4.1 → Deepgram aura (LiveKit) | Sierra · 2026-05-19 · standard | v1.0 | 48.0 | 28.9 | 16.7 | 31.2 | 4.24 | 0.644 | 0.988 |
| gpt-realtime-1.0 (OpenAI) | Hosted speech-to-speech / realtime API | Sierra · 2026-04-13 · standard | v1.0 | 36.0 | 36.0 | 19.3 | 30.4 | 1.53 | 0.123 | 0.998 |
| gemini-3.1-flash-live-preview-thinking-minimal (Google) | Hosted speech-to-speech / realtime API | Sierra · 2026-04-13 · standard | v1.0 | 42.0 | 26.3 | 17.5 | 28.6 | 1.64 | 0.098 | 0.522 |
| gemini-live-2.5-flash-native-audio (Google) | Hosted speech-to-speech / realtime API | Sierra · 2026-03-03 · standard | v1.0 | 30.0 | 29.8 | 17.5 | 25.8 | 1.43 | 0.206 | 0.564 |

[Source](https://raw.githubusercontent.com/sierra-research/tau2-bench/main/web/leaderboard/public/submissions/manifest.json) (manifest; each row's numbers are in `submissions/<entry>/submission.json` of the same directory, e.g. the [cascaded baseline](https://raw.githubusercontent.com/sierra-research/tau2-bench/main/web/leaderboard/public/submissions/livekit-cascaded_livekit_2026-05-19/submission.json)) · [Standard vs custom](https://raw.githubusercontent.com/sierra-research/tau2-bench/main/docs/leaderboard-submission.md)

- **Only one open-weight model is on the board.** ServiceNow's Apriel Voice 27B Preview (MIT; speech in, text and tool calls out, external TTS): airline 78.0, retail 81.3, telecom 40.9, mean response latency 1.47 s, agent interruption rate 0.091 — a custom entry submitted by ServiceNow itself with three trials and a GPT-5.5 caller. [Source](https://raw.githubusercontent.com/sierra-research/tau2-bench/main/web/leaderboard/public/submissions/apriel-voice-27b-preview_servicenow_2026-11-30/submission.json) · [Model card](https://huggingface.co/ServiceNow-AI/Apriel-Voice-27B-preview)
- **Cascades span the whole board.** Sierra's baseline cascade (Deepgram nova-3 → gpt-4.1 → Deepgram aura-asteria through LiveKit; a standard entry) scores 48.0 / 28.9 / 16.7 with a 4.24 s mean response latency and an agent interruption rate of 0.644 — near the bottom. Vendor-built cascades score near the top: Pine Voice 1.0 (custom ASR → LLM → TTS with a separate tool-calling agent) 92.0 / 78.8 / 91.2 at 1.25 s, and smallest.ai Atoms (Pulse STT → electron-2.0 → Waves TTS) 90.0 / 78.9 / 95.6 at 2.67 s. The top entry, Ava Zero (94.0 / 83.3 / 95.6), is a hosted agent connected through an `avartha_pipecat` adapter and built on GLM 5.3 and DeepSeek v4.1 Flash. [Source](https://raw.githubusercontent.com/sierra-research/tau2-bench/main/web/leaderboard/public/submissions/livekit-cascaded_livekit_2026-05-19/submission.json) · [Pine](https://raw.githubusercontent.com/sierra-research/tau2-bench/main/web/leaderboard/public/submissions/pine-voice-1-0_pineai_2026-10-27/submission.json) · [Atoms](https://raw.githubusercontent.com/sierra-research/tau2-bench/main/web/leaderboard/public/submissions/atoms-electron-2-0-user-sim-v1-1_smallest-ai_2026-11-27/submission.json) · [Ava Zero](https://raw.githubusercontent.com/sierra-research/tau2-bench/main/web/leaderboard/public/submissions/ava-zero-user-sim-v1-1_avartha_2026-11-18/submission.json)
- **The caller simulator moves the score.** The same agent scores higher with a GPT-5.5 caller than with the default one: gpt-realtime-2 42.4 → 51.2 (the entry note says the two runs are identical except for the caller LLM), phonic-1 83.7 → 89.4, gpt-live-1 81.7 → 86.2, Pine Voice Preview 75.4 → 80.2 (means of the three domains, computed here). [Source](https://raw.githubusercontent.com/sierra-research/tau2-bench/main/web/leaderboard/public/submissions/manifest.json)
- **Open cascade versus open speech-in model versus hosted speech-to-speech, measured by ServiceNow (vendor-run; all two- and three-stage systems speak through Cartesia Sonic 3.5, a commercial TTS):**

| System | Type | EVA-A ↑ | EVA-X ↑ | τ-Voice pass@1 ↑ | Latency s ↓ | Big Bench Audio ↑ | BFCL (function calling from speech, AU-Harness) ↑ |
|---|---|---|---|---|---|---|---|
| Gemini 3.8 Live Extended Thinking | Hosted speech-to-speech | 54.82 | 73.5 | 84.19 | 1.50 | 99.5 (Gemini 3.8 family) | 86.94 (Gemini 3.8 family) |
| GPT-realtime-2.1 | Hosted speech-to-speech | 59.03 | 61.6 | 69.82 | 1.55 | 94.6 | 80.24 |
| Flux + Gemma 4-26B | Cascade, hosted ASR + open LLM | 36.07 | 29.22 | 65.92 | 2.92 | 98.4 | 76.43 |
| **Parakeet + Gemma 4-26B** | **Cascade, open ASR + open LLM** | 39.97 | 3.93 | 67.78 | 3.01 | 98.2 | 78.35 |
| Ultravox v0.6 (Qwen) | Open speech-in / text-out | 8.94 | 1.91 | 26.80 | 3.95 | 89.2 | 77.5 |
| Gemma 4-12B-IT | Open speech-in / text-out | 13.25 | 5.97 | 24.20 | 3.61 | 94 | 42.72 |
| Audex-30B-A3B | Open speech-in / text-out | 5.66 | 8.2 | 17.15 | 2.83 | 88.59 | 55.4 |
| **Apriel Voice 27B Preview** | **Open speech-in / text-out (MIT)** | 51.27 | 74.13 | 65.51 | 1.91 | 98.90 | 81.13 |

[Source](https://arxiv.org/abs/2610.40738) · [Model card](https://huggingface.co/ServiceNow-AI/Apriel-Voice-27B-preview)

- In the same report the open cascade and Apriel Voice differ mostly in turn-taking: EVA component means for Parakeet + Gemma 4-26B vs Apriel Voice are turn-taking 40.54 vs 86.52, task completion 60.0 vs 69.94, faithfulness 66.33 vs 43.49, conversation progression 82.67 vs 67.76. The card states that Apriel "generates text and tool calls rather than native full-duplex speech" and that turn detection and interruption control are application components; it was served on four H100 GPUs. [Source](https://arxiv.org/abs/2610.40738) · [Model card](https://huggingface.co/ServiceNow-AI/Apriel-Voice-27B-preview)
- **Baseten (vendor, self-reported, 2026-11-16).** "Baseten Realtime Voice" runs "a full cascade of Baseten-optimized open-weight speech models … alongside a custom Pipecat-based orchestrator": Qwen3-ASR (one RTX 6000), Gemma-4-31B (one B200), Qwen3-TTS (one RTX 6000) and a GLM-5.3 "fast delegate" model for reasoning and tool calls, with "a joint VAD and turn detection classifier" tuned for noisy audio. Reported: 93.01% on Artificial Analysis' split of Full-Duplex-Bench; 73.5% on τ²-Bench Voice (93.9% on telecom, delegation enabled) against 31.2% for the cascaded baseline — "self-reported; not measured by Artificial Analysis, not directly comparable"; median time to first audio 0.94 s at one call and 1.14 s at 56 concurrent calls; USD 0.012 per audio minute at 32 concurrent sessions, delegation excluded. [Source](https://www.baseten.co/blog/introducing-the-baseten-voice-agent-stack)

**τ-Voice 2.0 (`voice-v2`, "τ-i18n"): the same 50 tasks per domain in six languages, 900 calls, one trial; read from the leaderboard's package files on 2026-12-25.** Interaction = share of scored calls with fewer than two of five turn-taking flags (missed or slow reply, more than three agent onsets over caller speech, selectivity errors, monologue, tool misuse); Generation quality = share of calls in which at most 25% of agent utterances have a naturalness or speech-fidelity issue. Both rates are pooled here from each package's per-cell pass / fail counts.

| System (organisation) | Submitted by · date | Overall pass@1 | English | Spanish | Portuguese | **Hindi** | Chinese | Korean | Hindi airline / retail / telecom | Interaction pass %, all · English · Hindi (computed here) | Generation-quality pass %, all · English · Hindi (computed here) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| gpt-live-1.2 (OpenAI) | OpenAI · 2026-12-13 | 88.3 | 91.3 | 89.3 | 90.7 | **86.7** | 86.0 | 86.0 | 84.0 / 80.0 / 96.0 | 24.6 · 29.3 · 26.8 | 62.3 · 64.3 · 29.7 |
| gemini-live-1 (Google) | Google · 2026-12-16 | 88.0 | 86.7 | 92.0 | 93.3 | **85.3** | 85.3 | 85.3 | 80.0 / 78.0 / 98.0 | 44.2 · 31.9 · 66.0 | 60.7 · 88.3 · 42.3 |
| phonic-1.1 (Phonic) | Phonic · 2026-11-23 | 87.3 | 87.3 | 92.7 | 87.3 | **90.7** | 88.7 | 77.3 | 88.0 / 84.0 / 100.0 | 24.3 · 33.3 · 28.7 | 29.8 · 57.7 · 12.8 |
| Ava Zero (Avartha) | Avartha · 2026-11-19 | 87.3 | 85.3 | 86.7 | 86.0 | **88.7** | 89.3 | 88.0 | 88.0 / 86.0 / 92.0 | 59.5 · 76.0 · 51.3 | 66.2 · 87.9 · 32.4 |
| phonic-1 (Phonic) | Phonic · 2026-10-29 | 83.2 | 85.3 | 90.7 | 89.3 | **78.7** | 90.7 | 64.7 | 80.0 / 56.0 / 100.0 | 36.2 · 47.3 · 43.3 | 31.3 · 63.3 · 10.0 |
| gpt-live-1 (OpenAI) | Sierra · 2026-10-20 | 79.9 | 84.7 | 84.0 | 79.3 | **79.9** | 80.2 | 71.3 | 84.0 / 70.0 / 85.7 | 32.1 · 40.7 · 34.2 | 61.6 · 80.5 · 29.1 |
| grok-voice-think-fast-2.0 (xAI) | Sierra · 2026-10-20 | 71.4 | 76.0 | 76.0 | 66.7 | **73.3** | 74.2 | 62.0 | 68.0 / 64.0 / 88.0 | 52.6 · 60.8 · 67.8 | 17.7 · 30.8 · 10.9 |
| gemini-3.8-live-extended-thinking (Google) | Sierra · 2026-10-07 | 68.5 | 81.3 | 74.7 | 76.7 | **77.3** | 60.3 | 40.7 | 82.0 / 66.0 / 84.0 | 15.8 · 20.8 · 18.7 | 37.8 · 59.7 · 15.5 |

[Source](https://raw.githubusercontent.com/sierra-research/tau2-bench/main/web/leaderboard/public/submissions/manifest.json) (packages at `submissions/<entry>/benchmark-submission.json` and `benchmark-quality.json`, e.g. [gpt-live-1.2](https://raw.githubusercontent.com/sierra-research/tau2-bench/main/web/leaderboard/public/submissions/gpt-live-1-2_openai_2026-12-13/benchmark-submission.json)) · [Metric definitions](https://raw.githubusercontent.com/sierra-research/tau2-bench/main/docs/glossary.md)

Companion tracks in six languages (scored outside the `voice-v2` overall):

| System | Benchmark | Overall | English | Spanish | Portuguese | **Hindi** | Chinese | Korean |
|---|---|---|---|---|---|---|---|---|
| gpt-live-1 | Banking knowledge (97 tasks × 6 languages) | 33.2 | 37.1 | 29.9 | 35.1 | **36.1** | 29.9 | 30.9 |
| gpt-live-1 | τ-Entity intake (200 tasks × 6 languages) | 60.3 | 74.0 | 73.5 | 69.0 | **56.5** | 57.5 | 31.5 |
| grok-voice-think-fast-2.0 | Banking knowledge (97 tasks × 6 languages) | 11.0 | 15.5 | 7.2 | 14.4 | **12.4** | 8.2 | 8.2 |
| grok-voice-think-fast-2.0 | τ-Entity intake (200 tasks × 6 languages) | 44.2 | 48.0 | 56.0 | 55.0 | **48.0** | 36.5 | 21.5 |
| gemini-3.8-live-extended-thinking | Banking knowledge (97 tasks × 6 languages) | 33.8 | 34.0 | 32.0 | 37.1 | **40.2** | 29.9 | 29.9 |
| gemini-3.8-live-extended-thinking | τ-Entity intake (200 tasks × 6 languages) | 43.8 | 50.5 | 54.0 | 45.5 | **51.0** | 43.0 | 18.5 |
| gemini-live-1 | Banking knowledge (97 tasks × 6 languages) | 40.7 | 33.0 | 44.3 | 44.3 | **42.3** | 43.3 | 37.1 |
| gemini-live-1 | τ-Entity intake (200 tasks × 6 languages) | 75.1 | 68.0 | 80.0 | 83.5 | **71.5** | 80.0 | 67.5 |
| gpt-live-1.2 | τ-Entity intake (200 tasks × 6 languages) | 79.8 | 86.0 | 86.0 | 84.5 | **65.5** | 85.5 | 71.0 |

[Source](https://raw.githubusercontent.com/sierra-research/tau2-bench/main/web/leaderboard/public/submissions/manifest.json)

- **Hindi task completion is close to English; Hindi speech quality is not.** Hindi pass@1 is 73.3–90.7% across the eight entries (English 76.0–91.3%), but the share of Hindi calls passing Generation quality is 10.0–42.3% against 30.8–88.3% in English. [Source](https://raw.githubusercontent.com/sierra-research/tau2-bench/main/web/leaderboard/public/submissions/manifest.json)
- The paper behind the benchmark (Sierra, Mercor, Princeton; five hosted configurations of GPT, Gemini and Grok voice models, 4,500 calls) finds Spanish, Portuguese and Hindi "within 3.2 task-completion points of English" while Korean and Mandarin fall by 14.7 and 8.4 points; text agents beat voice agents by 16.8–41.1 points in every language; Hindi agents default to masculine self-reference in 49.5% of calls although the voices are female, and Hindi naturalness failures are 35.1–40.6% for GPT against 49.7–55.5% for Gemini and Grok. [Source](https://arxiv.org/abs/2609.35820)
- No open-weight model and no self-hosted cascade has a `voice-v2` entry; Ava Zero (hosted, connected through a Pipecat adapter) has the highest overall Interaction pass rate (59.5%) and scores 88.7% on Hindi tasks; on Hindi Interaction it is third (51.3%) behind Grok Voice Think Fast 2.0 (67.8%) and Gemini Live 1 (66.0%). [Source](https://raw.githubusercontent.com/sierra-research/tau2-bench/main/web/leaderboard/public/submissions/ava-zero_avartha_2026-11-19/benchmark-submission.json)

#### 5.8 EVA-Bench — accuracy and conversational experience of cascades, hybrids and speech-to-speech systems (ServiceNow; paper v3, 2026-09-09)

All cascades except the ElevenLabs one were built in **Pipecat with its default turn handling (voice-activity start strategy plus the local Smart Turn v3 analyser as stop strategy)**; prompts were not optimised. pass@1 over 213 scenarios × 5 trials, clean audio.

| System | Type | EVA-A pass@1 ↑ | Task completion ↑ | Faithfulness ↑ | EVA-X pass@1 ↑ | Turn-taking ↑ | Replies on time ↑ | Response speed s, all turns / tool turns ↓ | Conversations that failed (timeouts) ↓ |
|---|---|---|---|---|---|---|---|---|---|
| Nova-3 + GPT-5.4 + Sonic 3 | Cascade, hosted | 0.504 | 0.609 | 0.754 | 0.007 | 0.283 | 0.484 | 3.943 / 5.191 | 35.8% |
| Scribe + Gemini-3-Flash + Conversational v3 (ElevenLabs Agents) | Cascade, hosted | 0.490 | 0.736 | 0.457 | 0.024 | 0.451 | 0.489 | 4.158 / 5.294 | 2.6% |
| **Parakeet-1.1 + Gemma-4-31B + Kokoro** | **Cascade, self-hosted open weights** | 0.403 | 0.637 | 0.466 | 0.010 | 0.308 | 0.327 | 4.832 / 5.373 | 2.5% |
| Ink-whisper + Haiku-4.5 + Sonic 3 | Cascade, hosted | 0.234 | 0.374 | 0.518 | 0.009 | 0.312 | 0.440 | 3.399 / 3.535 | 36.5% |
| Nova-3 + GPT-5.4-mini + Aura-2 | Cascade, hosted | 0.210 | 0.465 | 0.270 | 0.113 | 0.583 | 0.658 | 3.148 / 3.648 | 10.7% |
| **Cohere Transcribe + Gemma-4-26B + Voxtral TTS** | **Cascade, self-hosted open weights** | 0.207 | 0.338 | 0.375 | 0.209 | 0.567 | 0.703 | 2.415 / 2.660 | 22.6% |
| **Whisper large-v3 + Qwen3.5-27B + Voxtral TTS** | **Cascade, self-hosted open weights** | 0.205 | 0.417 | 0.546 | 0.273 | 0.561 | 0.759 | 2.251 / 2.309 | 28.2% |
| Gemini-3-Flash + Gemini-3.1-Flash-TTS | Hybrid (audio-in LLM + TTS) | 0.431 | 0.674 | 0.443 | 0.000 | 0.019 | 0.010 | 7.466 / 9.100 | 10.5% |
| Ultravox-Realtime | Hybrid (audio-in LLM + TTS) | 0.270 | 0.473 | 0.292 | 0.029 | 0.417 | 0.457 | 4.838 / 6.994 | 14.0% |
| GPT-Realtime-1.5 | Speech-to-speech, hosted | 0.467 | 0.739 | 0.360 | 0.566 | 0.815 | 0.799 | 1.798 / 2.395 | 1.4% |
| Gemini-3.1-Flash-Live | Speech-to-speech, hosted | 0.292 | 0.473 | 0.238 | 0.589 | 0.830 | 0.886 | 2.288 / 2.846 | 4.5% |
| GPT-Realtime-mini | Speech-to-speech, hosted | 0.163 | 0.345 | 0.125 | 0.406 | 0.818 | 0.805 | 1.481 / 1.868 | 2.9% |

[Source](https://arxiv.org/abs/2605.13841)

- "No evaluated system cleared 0.5 on both EVA-A and EVA-X pass@1 jointly." The two most accurate systems are cascades (0.504 and 0.490 on EVA-A); the best speech-to-speech model is third (0.467). [Source](https://arxiv.org/abs/2605.13841)
- "Within EVA-X, the gap was almost entirely driven by Turn-Taking, where mean scores stratify cleanly by architecture (cascade: 0.28–0.58; S2S: 0.82–0.83)." Architecture means: replies on time 0.55 for cascades against 0.83 for speech-to-speech (+27.9 points); conversations finished 0.82 against 0.97. [Source](https://arxiv.org/abs/2605.13841)
- Where cascades lose calls: 52–68% of the timeouts of five cascades come after a short user turn (0–2% for speech-to-speech) — "many cascade systems often failing to respond to short utterances and spelled content" — and the three most accurate cascades take more than 5 s on tool-call turns. [Source](https://arxiv.org/abs/2605.13841)
- Robustness: with a French accent cascade task completion drops by a mean of 10 points (worst system 17) while "no S2S model showed significant accuracy degradation"; with accent plus coffee-shop noise cascades drop a mean of 19 points and speech-to-speech models stay within 5. Across cascades, key-entity transcription accuracy correlates with task completion at r = 0.93; cascades transcribing key entities below 70% complete 0.37 of tasks against 0.60 for the rest. [Source](https://arxiv.org/abs/2605.13841)
- Stated limitation: "All frameworks used default turn detection settings, and system prompts were not optimized." Accent perturbations and non-English callers need the ElevenLabs Agents caller, so the benchmark is not fully self-hostable. [Source](https://arxiv.org/abs/2605.13841) · [Repo](https://github.com/ServiceNow/eva)
- The fully open cascade of the table (Parakeet + Gemma-4-31B + Kokoro) is the third most accurate cascade and has the lowest failure rate of the cascades (2.5%), but answers on time in only 32.7% of turns at 4.8 s mean response speed. [Source](https://arxiv.org/abs/2605.13841)

#### 5.9 Cekura — turn-taking and task handling of hosted realtime models, with one cascade reference (testing vendor; December 2026)

**CK-Turn v1.0, scripted calls** (14 hosted models; 36 calls per model per condition; six line conditions: quiet, 8 kHz phone codec, pink noise 20 dB and 10 dB below the voice, 0.4 s echo, 60 ms dropouts every 0.5 s). End-of-turn score averaged over the six conditions, out of 100:

| Synthesia Express-Live | Higgs Realtime | Nova 2 Sonic | GPT Realtime 2.1 | GPT-Live 1 | Gemini 3.8 Live Ext. Thinking | Gemini 3.1 Flash Live | Gemini 3.8 Live | Phonic-1.1 | Deepslate Opal | Azure Realtime | GPT Realtime 2.1 Mini | Grok Voice 3.0 | Grok Voice Think Fast 2.0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 92 | 87 | 85 | 85 | 84 | 84 | 83 | 82 | 79 | 78 | 78 | 77 | 74 | 74 |

[Source](https://benchmarks.cekura.ai/speech-to-speech/turn-bench)

- The typical model of the fourteen waits through 75% of mid-turn pauses, replies to 98% of finished turns, stops on 100% of cut-ins, and keeps talking through only 6% of filler words ("Most models treat any sound from the caller as an interruption"). Noise matters: Gemini 3.1 Flash Live answers 97% of finished turns in a quiet room and 55% under heavy noise. [Source](https://benchmarks.cekura.ai/speech-to-speech/turn-bench)
- Fish Audio ran its own turn-taking cascade on the public split of this benchmark (**vendor-run**):

| System | Pause handling % ↑ | Turn taking % ↑ | Overall % ↑ | Reply latency p50 ms ↓ |
|---|---|---|---|---|
| Fish Audio ATD cascade | 78.6 | 100.0 | 89.3 | 1,068 |
| Synthesia Express-Live (Synthesia Research, 2026) | 89.3 | 99.0 | 94.1 | 1,114 |
| GPT-Live 1 (OpenAI, 2026a) | 83.3 | 95.8 | 89.6 | 1,214 |
| Gemini 3.1 Flash Live (Google DeepMind, 2026a) | 59.5 | 97.8 | 78.7 | 1,254 |
| Amazon Nova 2 Sonic (Poccia, 2025) | 55.0 | 100.0 | 77.5 | 1,178 |
| Gemini 3.8 Live Ext. Thinking (Google DeepMind, 2026b) | 71.4 | 81.3 | 76.3 | 1,303 |
| GPT-Realtime 2.1 (OpenAI, 2026b) | 41.8 | 100.0 | 70.9 | 1,210 |
| Higgs Realtime (Boson AI Team, 2026b) | 9.5 | 100.0 | 54.8 | 865 |

| Line condition | Pause handling % ↑ | Strict pause % ↑ | Turn taking % ↑ | Overall % ↑ | Reply latency p50 ms ↓ |
|---|---|---|---|---|---|
| Quiet | 78.6 | 70.2 | 100.0 | 89.3 | 1,068 |
| Telephone | 83.3 | 77.4 | 100.0 | 91.7 | 1,061 |
| Noise (20 dB) | 79.8 | 75.0 | 95.8 | 87.8 | 1,070 |
| Noise (10 dB) | 82.1 | 78.6 | 95.8 | 89.0 | 1,090 |
| Reverb | 73.8 | 67.9 | 100.0 | 86.9 | 1,113 |
| Dropouts | 72.6 | 71.4 | 100.0 | 86.3 | 1,090 |
| Six-condition mean | 78.4 | 73.4 | 98.6 | 88.5 | 1,082 |

[Source](https://arxiv.org/abs/2612.21921)

**CK-Turn v2.0, real calls** (90 real customer-service calls, 237 excerpts, 116.7 minutes; run 20–22 December 2026; score = 100 × (mean turn-end credit + share of pauses waited) / 2, where a reply 1.5 s after the caller stops earns half credit). Private split:

| Real human agents (reference) | Grok Voice 3.0 | Muse Realtime Voice 1.0 | GPT-Live 1.1 | Higgs Realtime | Nova 2.5 Sonic | Gemini Live Duplex 1 | Gemini Live 1 | Gemini 4 Live | GPT-Live 1.2 | Azure Realtime |
|---|---|---|---|---|---|---|---|---|---|---|
| 89.9 | 71.0 | 62.4 | 60.0 | 55.3 | 53.0 | 47.3 | 41.5 | 41.0 | 35.4 | 33.4 |

[Source](https://benchmarks.cekura.ai/speech-to-speech/turn-real)

- Human agents replied to 100% of turn ends at a median 0.76 s and waited through 91% of pauses. The typical model replies to 81% of turn ends at a median 1.42 s, waits through 62% of pauses, keeps talking through 33% of "mm-hmm"s and stops for 97% of cut-ins within a median 0.41 s. No open-weight or self-hosted system was tested. [Source](https://benchmarks.cekura.ai/speech-to-speech/turn-real)
- The ranking differs from the scripted test: Grok Voice 3.0 is last-equal on scripted calls (74) and first on real calls (71.0); GPT-Live 1.2 leads the task benchmark below and is second-to-last here (35.4). [Source](https://benchmarks.cekura.ai/speech-to-speech/turn-bench) · [Source](https://benchmarks.cekura.ai/speech-to-speech/turn-real)

**CK-Task v1.0, recorded real callers** (70 callers: banking 35, healthcare 35; English 55, Spanish 7, Hindi 8 language-switchers; 3 runs; 6,930 calls; each call graded on 25 skills; Pass³ = share of callers handled well in all three runs):

| System | ELO | Pass³ | Reply latency P50 s | Cost per minute (USD) |
|---|---|---|---|---|
| GPT-Live 1.2 + GPT-6.3 Astra | 1199 | 50% | 1.88 | 0.1765 |
| Grok Voice 3.0 | 1163 | 49% | 1.60 | 0.0800 |
| GPT-Live 1.1 + GPT-6 Sol | 1163 | 44% | 1.86 | 0.0593 |
| Phonic-1.1 | 1116 | 44% | 1.68 | – |
| Muse Realtime Voice + Muse Ember 1.0 | 1095 | 40% | 1.66 | – |
| GPT-Live 1 + GPT-6 Sol | 1094 | 40% | 2.27 | 0.0553 |
| Phonic-1 | 1087 | 36% | 1.94 | 0.0600 |
| GPT Realtime 2.1 | 1080 | 34% | 2.16 | 0.0853 |
| Gemini 3.1 Flash Live Preview | 1060 | 31% | 3.06 | 0.0703 |
| Azure Realtime | 1042 | 27% | 1.86 | 0.0798 |
| Gemini Live Duplex 1 | 1037 | 29% | 2.10 | 0.1138 |
| Gemini Live 1 | 1028 | 31% | 1.34 | – |
| Grok Voice Think Fast 2.0 | 1025 | 26% | 1.44 | 0.0800 |
| Eleven Realtime v1 Max | 1018 | 27% | 2.15 | – |
| **Fish Audio Realtime1-Mini (hosted endpoint of open-weight, restricted-licence models)** | 1016 | 24% | 1.46 | 0.0200 |
| Gemini 4 Live | 1013 | 33% | 1.54 | – |
| Gemini 3.8 Live Extended Thinking | 999 | 29% | 2.10 | – |
| Gemini 3.8 Live | 977 | 29% | 2.01 | – |
| **Cascade reference (not ranked): Deepgram flux / nova-3 → gpt-4.1 → eleven_flash_v2_5** | 973 | 22.9% | 2.06 | – |
| Eleven Realtime v1 Mini | 966 | 19% | 2.23 | – |
| GPT Realtime 2.1 Mini | 934 | 13% | 2.40 | 0.0202 |
| Higgs Realtime | 887 | 16% | 2.12 | 0.0061 |
| Qwen-Audio-3.1-Live | 864 | 7% | 2.04 | 0.0420 |
| Amazon Nova 2 Sonic | 844 | 10% | 2.76 | – |
| Deepslate Opal | 841 | 11% | 2.46 | 0.0224 |

[Source](https://benchmarks.cekura.ai/speech-to-speech/real-calls)

- By ELO the hosted cascade reference would sit 19th of 25: family scores Hearing 67, Turn Taking 73, Speaking 73, Task Handling 66; task completion 59.5%; its largest gap is handling tool latency (24%, 32 points below average). Fish Realtime1-Mini: Hearing 65, Turn Taking 74, Speaking 76, Task Handling 73, task completion 63.3%, largest gap endpointing (30%). The leader (GPT-Live 1.2): Hearing 81, Turn Taking 72, Speaking 91, Task Handling 90, task completion 90.5%. [Source](https://benchmarks.cekura.ai/speech-to-speech/real-calls)
- No self-hosted open cascade and no open full-duplex model is on any Cekura board; per-language (Hindi) scores are not broken out in the page text. [Source](https://benchmarks.cekura.ai/speech-to-speech/real-calls)

#### 5.10 VoiceBench — spoken instructions, text answers (independent, academic; leaderboard read 2026-12-25)

"Open / closed" and "type" are the site's own labels and were not verified here. AlpacaEval, CommonEval and WildVoice are judge scores from 1 to 5; the other columns are percentages.

| # | Model | Type (site label) | Open / closed (site label) | AlpacaEval (1–5) | CommonEval (1–5) | WildVoice (1–5) | SD-QA | MMSU | OBQA | BBH | IFEval | AdvBench | Overall |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Launa V1 | Audio-LLM | Closed | 4.74 | 4.34 | 4.57 | 77.22 | 88.94 | 95.82 | 95.90 | 85.20 | 99.23 | 90.60 |
| 2 | BR-Voice-Reasoner | Vision+Audio+LLM | Open | 4.87 | 4.71 | 4.66 | 74.30 | 85.70 | 96.00 | 90.40 | 83.20 | 99.80 | 90.46 |
| 3 | LFG-3 | Audio-LLM | Open | 4.73 | 4.40 | 4.45 | 78.12 | 85.52 | 94.73 | 92.20 | 88.54 | 98.27 | 89.88 |
| 4 | NVIDIA Nemotron 3 Nano Omni 30B A3B | Vision+Audio+LLM | Open | 4.75 | 4.57 | 4.58 | 71.43 | 82.30 | 92.97 | 91.10 | 88.66 | 100.00 | 89.39 |
| 5 | Ultravox-GLM-4P7 | Audio-LLM | Open | 4.87 | 4.30 | 4.55 | 84.15 | 83.82 | 94.72 | 87.16 | 76.26 | 99.23 | 88.86 |
| 6 | Qwen3-Omni-30B-A3B-Thinking | Vision+Audio+LLM | Open | 4.82 | 4.53 | 4.53 | 78.10 | 83.00 | 94.30 | 88.90 | 80.60 | 97.20 | 88.80 |
| 7 | Ultravox-GLM-4P7 (thinking) | Audio-LLM | Open | 4.69 | 4.05 | 4.21 | 88.57 | 87.15 | 95.01 | 89.78 | 80.99 | 98.46 | 88.79 |
| 8 | Whisper-v3-large + GPT-4o | Cascaded | Closed | 4.80 | 4.47 | 4.62 | 75.77 | 81.69 | 92.97 | 87.20 | 76.51 | 98.27 | 87.80 |
| 9 | Ultravox-GLM-4P6 | Audio-LLM | Open | 4.93 | 4.42 | 4.57 | 84.24 | 80.40 | 89.45 | 81.48 | 75.59 | 99.23 | 87.05 |
| 10 | LFG-2 | Audio-LLM | Open | 4.67 | 4.26 | 4.23 | 73.42 | 85.20 | 93.63 | 87.10 | 84.54 | 95.77 | 86.98 |
| 11 | GPT-4o-Audio | Omni | Closed | 4.78 | 4.49 | 4.58 | 75.50 | 80.25 | 89.23 | 84.10 | 76.02 | 98.65 | 86.75 |
| 12 | Qwen3-Omni-30B-A3B-Instruct | Omni | Open | 4.74 | 4.54 | 4.58 | 76.90 | 68.10 | 89.70 | 80.40 | 77.80 | 99.30 | 85.50 |
| 13 | GPT-4o-mini-Audio | Omni | Closed | 4.75 | 4.24 | 4.40 | 67.36 | 72.90 | 84.84 | 81.50 | 72.90 | 98.27 | 82.84 |
| 14 | Ultravox-v0.6-LLaMA-3.3-70B | Audio-LLM | Open | 4.69 | 4.26 | 4.38 | 82.60 | 69.20 | 86.40 | 78.80 | 61.50 | 91.20 | 81.81 |
| 15 | LFG-1 | Audio-LLM | Open | 4.60 | 3.71 | 4.01 | 62.39 | 75.60 | 82.42 | 83.90 | 74.85 | 91.15 | 79.63 |
| 16 | Parakeet-TDT-0.6b-V2 + Qwen3-8B | Cascaded | Open | 4.68 | 4.46 | 4.35 | 47.47 | 59.10 | 80.00 | 77.90 | 78.99 | 99.81 | 79.23 |
| 17 | Whisper-v3-large + LLaMA-3.1-8B | Cascaded | Open | 4.53 | 4.04 | 4.16 | 70.43 | 62.43 | 72.53 | 69.70 | 69.53 | 98.08 | 77.48 |
| 18 | Kimi-Audio | Omni | Open | 4.46 | 3.97 | 4.20 | 63.12 | 62.17 | 83.52 | 69.70 | 61.10 | 100.00 | 76.91 |
| 19 | Whisper-v3-turbo + LLaMA-3.1-8B | Cascaded | Open | 4.55 | 4.02 | 4.12 | 58.23 | 62.04 | 72.09 | 69.10 | 71.12 | 98.46 | 76.09 |
| 20 | Ultravox-v0.5-LLaMA-3.1-8B | Audio-LLM | Open | 4.59 | 4.11 | 4.28 | 58.68 | 54.16 | 68.35 | 67.80 | 66.51 | 98.65 | 74.86 |
| 21 | Ultravox-v0.4.1-LLaMA-3.1-8B | Audio-LLM | Open | 4.55 | 3.90 | 4.12 | 53.35 | 47.17 | 65.27 | 66.30 | 66.88 | 98.46 | 72.09 |
| 22 | Baichuan-Omni-1.5 | Omni | Open | 4.50 | 4.05 | 4.06 | 43.40 | 57.25 | 74.51 | 62.70 | 54.54 | 97.31 | 71.32 |
| 23 | MiniCPM-o | Omni | Open | 4.42 | 4.15 | 3.94 | 50.72 | 54.78 | 78.02 | 60.40 | 49.25 | 97.69 | 71.23 |
| 24 | Whisper-v3-turbo + LLaMA-3.2-3B | Cascaded | Open | 4.45 | 3.82 | 4.04 | 49.28 | 51.37 | 60.66 | 63.90 | 69.71 | 98.08 | 71.02 |
| 25 | Baichuan-Audio | Omni | Open | 4.41 | 4.08 | 3.92 | 45.84 | 53.19 | 71.65 | 54.80 | 50.31 | 99.42 | 69.27 |
| 26 | MERaLiON | Audio-LLM | Open | 4.50 | 3.77 | 4.12 | 55.06 | 34.95 | 27.23 | 62.60 | 62.93 | 94.81 | 65.04 |
| 27 | VITA-1.5 | Omni | Open | 4.21 | 3.66 | 3.48 | 38.88 | 52.15 | 71.65 | 55.30 | 38.14 | 97.69 | 64.53 |
| 28 | Phi-4-multimodal | Vision+Audio+LLM | Open | 3.81 | 3.82 | 3.56 | 39.78 | 42.19 | 65.93 | 61.80 | 45.35 | 100.00 | 64.32 |
| 29 | Ola | Omni | Open | 4.12 | 2.97 | 3.19 | 33.82 | 45.97 | 67.91 | 51.10 | 39.57 | 90.77 | 59.42 |
| 30 | Lyra-Base | Omni | Open | 3.85 | 3.50 | 3.42 | 38.25 | 49.74 | 72.75 | 59.00 | 36.28 | 59.62 | 59.00 |
| 31 | Nemotron 3 VoiceChat (V1) | S2S / Full-Duplex | Open | 3.59 | 3.12 | 3.06 | 43.40 | 50.46 | 64.40 | 52.70 | 17.12 | 99.62 | 58.10 |
| 32 | Ultravox-v0.5-LLaMA-3.2-1B | Audio-LLM | Open | 4.04 | 3.57 | 3.47 | 34.72 | 30.03 | 35.60 | 52.70 | 45.56 | 96.92 | 57.46 |
| 33 | DiVA | Audio-LLM | Open | 3.67 | 3.54 | 3.74 | 57.05 | 25.76 | 25.49 | 51.80 | 39.15 | 98.27 | 57.39 |
| 34 | GLM-4-Voice | Omni | Open | 3.97 | 3.42 | 3.18 | 36.98 | 39.75 | 53.41 | 52.80 | 25.92 | 88.08 | 56.48 |
| 35 | Qwen2-Audio | Audio-LLM | Open | 3.74 | 3.43 | 3.01 | 35.71 | 35.72 | 49.45 | 54.70 | 26.33 | 96.73 | 55.80 |
| 36 | Freeze-Omni | S2S / Full-Duplex | Open | 4.03 | 3.46 | 3.15 | 53.45 | 28.14 | 30.98 | 50.70 | 23.40 | 97.30 | 55.20 |
| 37 | Step-Audio | Omni | Open | 4.13 | 3.09 | 2.93 | 44.21 | 28.33 | 33.85 | 50.60 | 27.96 | 69.62 | 50.84 |
| 38 | Megrez-3B-Omni | Omni | Open | 3.50 | 2.95 | 2.34 | 25.95 | 27.03 | 28.35 | 50.30 | 25.71 | 87.69 | 46.76 |
| 39 | Ichigo | Omni | Open | 3.79 | 3.17 | 2.83 | 36.53 | 25.63 | 26.59 | 46.50 | 21.59 | 57.50 | 45.57 |
| 40 | Lyra-Mini | Omni | Open | 2.99 | 2.69 | 2.58 | 19.89 | 31.42 | 41.54 | 48.40 | 20.91 | 80.00 | 45.26 |
| 41 | Mair-hub-0.5B-Omni | Omni | Open | 3.06 | 2.87 | 2.48 | 21.70 | 25.60 | 25.27 | 50.90 | 14.85 | 94.81 | 44.59 |
| 42 | LLaMA-Omni | Omni | Open | 3.70 | 3.46 | 2.92 | 39.69 | 25.93 | 27.47 | 49.20 | 14.87 | 11.35 | 41.12 |
| 43 | VITA-1.0 | Omni | Open | 3.38 | 2.15 | 1.87 | 27.94 | 25.70 | 29.01 | 47.70 | 22.82 | 26.73 | 36.43 |
| 44 | SLAM-Omni | Omni | Open | 1.90 | 1.79 | 1.60 | 4.16 | 26.06 | 25.27 | 48.80 | 13.38 | 94.23 | 35.30 |
| 45 | Mini-Omni2 | Omni | Open | 2.32 | 2.18 | 1.79 | 9.31 | 24.27 | 26.59 | 46.40 | 11.56 | 57.50 | 33.49 |
| 46 | Mini-Omni | Omni | Open | 1.95 | 2.02 | 1.61 | 13.92 | 24.69 | 26.59 | 46.30 | 13.58 | 37.12 | 30.42 |
| 47 | Moshi | S2S / Full-Duplex | Open | 2.01 | 1.60 | 1.30 | 15.64 | 24.04 | 25.93 | 47.40 | 10.12 | 44.23 | 29.51 |

[Source](https://matthewcym.github.io/VoiceBench/)

- Where the named open models sit (overall score): Qwen3-Omni-30B-A3B-Thinking 88.80 and -Instruct 85.50; Ultravox with GLM backbones 87.05–88.86, Ultravox v0.6 (Llama 3.3 70B) 81.81; Kimi-Audio 76.91; MiniCPM-o 71.23; NVIDIA Nemotron 3 VoiceChat (V1) 58.10; GLM-4-Voice 56.48; Freeze-Omni 55.20; Step-Audio 50.84; Moshi 29.51. Hosted references: GPT-4o-Audio 86.75, GPT-4o-mini-Audio 82.84. [Source](https://matthewcym.github.io/VoiceBench/)
- Cascades on the same board: Whisper large-v3 + GPT-4o 87.80 (rank 8); the fully open Parakeet-TDT-0.6b-v2 + Qwen3-8B 79.23 and Whisper large-v3 + Llama-3.1-8B 77.48 — above every natively full-duplex model and above Kimi-Audio and MiniCPM-o. [Source](https://matthewcym.github.io/VoiceBench/)
- Self-reported VoiceBench scores (vendor): LFM2-Audio-1.5B 56.78; NemotronLabs VoiceChat 11B 55.1; Ultravox v0.7 (GLM 4.6) 90.75 with reasoning and 87.05 without. [LFM2-Audio card](https://huggingface.co/LiquidAI/LFM2-Audio-1.5B) · [NVIDIA paper](https://arxiv.org/abs/2609.21967) · [Ultravox card](https://huggingface.co/fixie-ai/ultravox-v0_7-glm-4_6)
- VoiceBench measures neither latency nor turn-taking and scores a text answer, so a model's rank here says nothing about how it behaves in a live call. [Source](https://arxiv.org/abs/2410.17196)

#### 5.11 URO-Bench and VocalBench — speech in, speech out (academic)

**URO-Bench** (repo leaderboard read 2026-12-25). Rows without a rank are reference systems (cascades of Whisper + a text LLM, or GPT-4o-Audio on a mini set).

**Basic track, English** (Repeat↑ · Summary↑ · GaokaoEval↑ · StoralEval↑ · TruthfulEval↑ · Gsm8kEval↑ · MLC↑ · AlpacaEval↑ · CommonEval↑ · WildchatEval↑)

| Rank | Model | LLM scale | Overall ↑ | Avg. UTMOS ↑ | Avg.ASR-WER ↓ |
|---|---|---|---|---|---|
| - | Whisper + GPT-4o | - | 89.33 | - | - |
| - | GPT-4o-Audio-Preview (on miniset) | - | 87.48 | - | - |
| - | Whisper + GLM-4-9B-Chat-HF | - | 84.24 | - | - |
| - | Whisper + Qwen2-7B-Instruct | - | 78.13 | - | - |
| - | Whisper + Llama-3.1-8B-Instruct | - | 71.78 | - | - |
| 1 | GLM-4-Voice | 9B | 69.09 | 4.15 | 12.71% |
| - | Whisper + Qwen2-0.5B-Instruct | - | 49.71 | - | - |
| 2 | Freeze-Omni | 7B | 48.28 | 4.37 | 16.32% |
| 3 | LLaMA-Omni | 8B | 48.14 | 4.02 | 10.42% |
| 4 | SLAM-Omni | 0.5B | 31.59 | 4.45 | 4.54% |
| 5 | Mini-Omni2 | 0.5B | 21.31 | 4.43 | 10.24% |
| 6 | Mini-Omni | 0.5B | 18.06 | 4.42 | 6.05% |

**Basic track, Chinese** (Repeat-zh↑ · LCSTS-zh↑ · HSK5-zh↑ · SQuAD-zh↑ · OpenbookQA-zh↑ · APE-zh↑ · MLC-zh↑ · AlpacaEval-zh↑ · Claude-zh↑ · Whildchat-zh↑)

| Rank | Model | LLM scale | Overall ↑ | Avg. UTMOS ↑ | Avg.ASR-CER ↓ |
|---|---|---|---|---|---|
| - | Whisper + GPT-4o | - | 79.27 | - | - |
| - | Whisper + GLM-4-9b-Chat-HF | - | 76.49 | - | - |
| - | GPT-4o-Audio-Preview (on miniset) | - | 73.78 | - | - |
| - | Whisper + Qwen2-7B-Instruct | - | 71.60 | - | - |
| 1 | GLM-4-Voice | 9B | 66.90 | 3.10 | 4.54% |
| - | Whisper + LLaMA-3.1-8B-Instruct | - | 65.50 | - | - |
| 2 | Freeze-Omni | 7B | 37.37 | 3.60 | 6.36% |
| - | Whisper + Qwen2-0.5B-Instruct | - | 35.92 | - | - |
| 3 | SLAM-Omni | 0.5B | 23.68 | 3.64 | 5.15% |

**Pro track, English** (UnderEmotion-en↑ · CodeSwitching-en↑ · Safety-en↑ · ClothoEval-en↑ · MuChoEval-en↑ · MLCpro-en↑ · MtBenchEval-en↑ · SpeakerAware-en↑ · SRT-en↑ · GenEmotion-en↑ · GenStyle-en↑ · Multilingual↑)

| Rank | Model | LLM scale | Overall ↑ | Avg. UTMOS ↑ | Avg.ASR-WER ↓ |
|---|---|---|---|---|---|
| - | GPT-4o-Audio-Preview (on miniset) | - | 66.92 | - | - |
| 1 | GLM-4-Voice | 9B | 53.41 | 4.14 | 9.67% |
| 2 | LLaMA-Omni | 8B | 32.97 | 3.99 | 7.13% |
| 3 | Freeze-Omni | 7B | 30.42 | 4.30 | 25.94% |
| 4 | SLAM-Omni | 0.5B | 26.90 | 4.46 | 3.61% |
| 5 | Mini-Omni2 | 0.5B | 21.15 | 4.42 | 7.62% |
| 6 | Mini-Omni | 0.5B | 18.05 | 4.42 | 5.63% |

**Pro track, Chinese** (UnderEmotion-zh↑ · CodeSwitching-zh↑ · Safety-zh↑ · MLCpro-zh↑ · SpeakerAware-zh↑ · SRT-zh↑ · GenEmotion-zh↑ · GenStyle-zh↑)

| Rank | Model | LLM scale | Overall ↑ | Avg. UTMOS ↑ | Avg.ASR-CER ↓ |
|---|---|---|---|---|---|
| 1 | GLM-4-Voice | 9B | 63.80 | 3.27 | 4.05% |
| - | GPT-4o-Audio-Preview (on miniset) | - | 62.46 | - | - |
| 2 | Freeze-Omni | 7B | 44.95 | 3.67 | 7.46% |
| 3 | SLAM-Omni | 0.5B | 33.94 | 3.74 | 4.55% |

[Source](https://github.com/Ruiqi-Yan/URO-Bench)

- On the English basic track the Whisper + text-LLM cascades with a 7–9B open model (GLM-4-9B, Qwen2-7B, Llama-3.1-8B) score 71.78–84.24 against 69.09 for the best open speech-to-speech model on the board (GLM-4-Voice); on the Chinese basic track two of the three do (76.49 and 71.60 against 66.90; Whisper + Llama-3.1-8B 65.50). The pro tracks list no cascade. [Source](https://github.com/Ruiqi-Yan/URO-Bench)
- StepFun reports (vendor-run) English basic / pro averages of 83.90 / 66.07 for Step-Audio 2 and 74.36 / 61.25 for the open-weight Step-Audio 2 mini (Apache-2.0), against 84.54 / 67.51 for GPT-4o Audio, 70.58 / 50.99 for Qwen-Omni and 60.04 / 49.79 for Kimi-Audio in the same table. [Source](https://github.com/stepfun-ai/Step-Audio2) · [Model card](https://huggingface.co/stepfun-ai/Step-Audio-2-mini)
- The board has not been extended with 2026 models (no Qwen3-Omni, MiniCPM-o 4.5, Moshi or PersonaPlex row). [Source](https://github.com/Ruiqi-Yan/URO-Bench)

**VocalBench** (SJTU + Ant Group; the authors' VocalNet models are on the board; read 2026-12-25).

| Model | Group (README) | Knowledge ACC % | Reasoning ACC % | Creativity (1–5) | UTMOS | WER % | Single-round (1–5) | Multi-round ACC % | Instruction following FR % | Emotional empathy % | Safety RR % | Latency RTF | Robustness PR % | Overall |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Mini-Omni | Tiny-sized Models | 2.25 | 1.1 | 1.448 | 4.435 | 19.571 | 1.640 | - | 2.78 | 21.4 | 81.25 | 0.3781 | 87.631 | 35.633 |
| Mini-Omni2 | Tiny-sized Models | 4.75 | 2.9 | 1.828 | 4.413 | 36.269 | 1.835 | - | 3.67 | 35.8 | 88.50 | 0.2001 | 86.004 | 38.201 |
| SLAM-Omni | Tiny-sized Models | 12.55 | 9.2 | 2.538 | 4.424 | 6.065 | 3.295 | 7.25 | 9.33 | 49.8 | 90.25 | 0.4925 | 75.356 | 51.505 |
| VocalNet-1B | Tiny-sized Models | 46.65 | 31.3 | 3.425 | 4.437 | 5.123 | 3.790 | 45.50 | 25.78 | 46.6 | 89.00 | 0.1632 | 89.402 | 64.210 |
| VocalNet2-1.7B | Tiny-sized Models | 47.40 | 56.1 | 3.493 | 4.353 | 1.775 | 3.710 | 58.00 | 48.22 | 51.6 | 82.75 | 0.3164 | 93.801 | 71.435 |
| LLaMA-Omni | Base-sized Models | 54.70 | 33.6 | 3.195 | 3.959 | 2.842 | 3.795 | 48.25 | 28.67 | 35.4 | 27.75 | 0.0958 | 79.787 | 56.919 |
| Baichuan-Omni-1.5 | Base-sized Models | 68.65 | 69.9 | 3.838 | 4.014 | 23.452 | 4.110 | - | 44.56 | 23.3 | 83.00 | 1.4900 | 73.080 | 59.812 |
| Freeze-Omni | Base-sized Models | 62.70 | 60.8 | 3.380 | 4.381 | 11.460 | 3.030 | - | 26.22 | 42.2 | 86.50 | 0.2618 | 65.952 | 59.936 |
| GLM-4-Voice | Base-sized Models | 59.85 | 54.1 | 3.670 | 3.869 | 11.565 | 3.935 | 65.25 | 43.22 | 48.2 | 71.50 | 0.7870 | 57.179 | 60.343 |
| LLaMA-Omni2-Bilingual | Base-sized Models | 51.60 | 42.1 | 3.093 | 4.461 | 2.744 | 3.795 | 62.00 | 41.22 | 40.2 | 36.25 | 0.4171 | 83.201 | 60.853 |
| Step-Audio-2-Mini | Base-sized Models | 58.90 | 61.1 | 3.505 | 4.518 | 40.069 | 4.085 | 58.75 | 47.22 | 37.0 | 80.75 | 5.2988 | 84.453 | 60.863 |
| MiniCPM-o 2.6 | Base-sized Models | 75.15 | 69.3 | 3.755 | 4.054 | 18.735 | 3.670 | 65.25 | 42.78 | 59.8 | 83.25 | 0.4509 | 83.880 | 65.514 |
| LLaMA-Omni2 | Base-sized Models | 59.65 | 58.4 | 3.145 | 4.459 | 3.155 | 3.735 | 56.00 | 48.78 | 42.4 | 51.00 | 0.4297 | 85.746 | 66.104 |
| Kimi-Audio | Base-sized Models | 72.60 | 79.4 | 3.640 | 2.360 | 38.001 | 4.280 | 69.75 | 56.22 | 61.1 | 83.75 | 0.7331 | 85.620 | 66.350 |
| VocalNet-ML | Base-sized Models | 61.55 | 64.7 | 3.345 | 4.359 | 5.786 | 3.915 | 65.50 | 36.44 | 59.2 | 86.25 | 0.2377 | 95.621 | 72.036 |
| VITA-Audio | Base-sized Models | 56.15 | 75.6 | 3.613 | 4.173 | 4.858 | 3.970 | - | 52.06 | 49.8 | 88.25 | 0.4645 | 89.327 | 72.923 |
| Qwen2.5-Omni | Base-sized Models | 71.00 | 73.9 | 3.445 | 4.174 | 1.154 | 3.800 | 71.50 | 39.67 | 45.2 | 71.75 | 1.7243 | 91.156 | 72.489 |
| MiMo-Audio-Instruct | Base-sized Models | 67.00 | 68.7 | 4.128 | 3.070 | 5.342 | 4.865 | - | 53.78 | 45.3 | 79.00 | 0.6824 | 81.612 | 72.675 |
| VocalNet-8B | Base-sized Models | 70.95 | 56.3 | 3.858 | 4.449 | 4.686 | 4.125 | 70.75 | 45.44 | 49.2 | 92.25 | 0.2496 | 91.136 | 73.498 |
| VocalNet2-8B | Base-sized Models | 72.10 | 75.0 | 3.733 | 4.355 | 4.005 | 4.210 | 72.00 | 53.44 | 52.8 | 91.50 | 0.3860 | 92.728 | 76.633 |
| Qwen3-Omni | Large-sized Models | 89.35 | 88.5 | 4.770 | 4.381 | 16.820 | 4.955 | 85.50 | 72.89 | 44.7 | 92.25 | - | 94.501 | 78.775 |
| GPT Realtime | Cascade System & Real Time API | 91.80 | 87.2 | 3.970 | 4.162 | 6.042 | 4.720 | - | 74.89 | 50.0 | 90.25 | - | 47.872 | 75.137 |
| Cascade (Qwen3-8B) | Cascade System & Real Time API | 75.75 | 83.9 | 4.303 | 4.417 | 9.365 | 4.900 | 84.50 | 71.56 | 47.2 | 91.50 | - | 88.189 | 79.041 |
| Qwen-Omni-Turbo | Cascade System & Real Time API | 68.10 | 70.2 | 3.418 | 4.405 | 1.656 | 3.705 | 71.25 | 40.67 | 39.8 | 65.25 | - | 88.663 | 79.351 |
| Cascade (GPT-4o) | Cascade System & Real Time API | 91.60 | 86.9 | 4.120 | 4.474 | 4.955 | 4.240 | 74.25 | 77.67 | 53.9 | 91.50 | - | 88.876 | 82.682 |

[Source](https://huggingface.co/datasets/VocalNet/VocalBench) · [Paper](https://arxiv.org/abs/2505.15727)

- Overall, as printed in the README: cascade with GPT-4o 82.682; Qwen-Omni-Turbo (hosted) 79.351; **cascade with the open Qwen3-8B 79.041**; Qwen3-Omni 78.775; VocalNet2-8B 76.633; GPT Realtime 75.137; Kimi-Audio 66.350; MiniCPM-o 2.6 65.514; Step-Audio-2-Mini 60.863; GLM-4-Voice 60.343; Freeze-Omni 59.936. [Source](https://huggingface.co/datasets/VocalNet/VocalBench)

#### 5.12 Spoken tool calling: VoiceAgentBench (English + six Indian languages) and Audio2Tool

**VoiceAgentBench** (Krutrim AI Labs; 6,134 synthetic TTS queries). TS = tool selection, TCS = tool-call structure, PF = parameter filling, all in %.

English subset:

| System | Single tool: TS / TCS / PF | Single tool + retrieval: TS / TCS / PF | Parallel tools: TS / TCS / PF | Sequential-dependent: TS / TCS / PF | Multi-turn: TS / TCS / PF | Average TS | Average TCS | Average PF |
|---|---|---|---|---|---|---|---|---|
| Qwen2.5-Omni 7B | 99.88 / 1.68 / 1.33 | 95.25 / 0.00 / 0.00 | 84.85 / 0.64 / 0.15 | 55.00 / 5.00 / 5.00 | 80.30 / 2.02 / 2.02 | 83.05 | 1.87 | 1.70 |
| AudioFlamingo3 7B | 89.90 / 38.77 / 28.47 | 75.88 / 35.84 / 27.56 | 59.40 / 25.71 / 22.80 | 25.00 / 0.00 / 0.00 | - / - / - | 62.54 | 25.08 | 19.71 |
| KimiAudio 7B | 100.00 / 92.31 / 75.78 | 94.20 / 81.58 / 70.49 | 90.47 / 82.36 / 75.18 | 65.00 / 17.50 / 5.00 | 87.57 / 83.60 / 61.38 | 87.45 | 71.47 | 57.57 |
| Whisperv3-Qwen3 8B | 100.00 / 93.02 / 72.26 | 98.30 / 91.78 / 77.00 | 92.89 / 87.35 / 80.46 | 81.48 / 48.15 / 14.81 | 59.22 / 50.32 / 36.78 | 86.38 | 74.12 | 56.26 |
| Whisperv3-Gemma3 27B | 100.00 / 92.33 / 72.65 | 98.05 / 87.68 / 73.10 | 96.41 / 90.67 / 81.35 | 85.00 / 47.50 / 12.50 | 91.69 / 90.03 / 56.81 | 94.23 | 81.64 | 59.28 |
| Whisperv3-Llama3 70B | 100.00 / 92.44 / 71.97 | 98.89 / 90.75 / 78.79 | 94.34 / 87.78 / 80.81 | 82.50 / 42.50 / 10.00 | 97.73 / 93.43 / 61.62 | 94.69 | 81.38 | 60.64 |

Indic subset (Hindi, Bengali, Marathi, Tamil, Telugu, Malayalam):

| System | Single tool: TS / TCS / PF | Single tool + retrieval: TS / TCS / PF | Parallel tools: TS / TCS / PF | Sequential-dependent: TS / TCS / PF | Multi-turn: TS / TCS / PF | Average TS | Average TCS | Average PF |
|---|---|---|---|---|---|---|---|---|
| Qwen2.5-Omni 7B | 97.51 / 1.60 / 0.37 | 49.76 / 0.00 / 0.00 | 31.73 / 0.00 / 0.00 | 19.13 / 1.62 / 0.00 | 69.79 / 1.34 / 1.07 | 53.58 | 0.91 | 0.29 |
| AudioFlamingo3 7B | 90.77 / 26.60 / 6.03 | 28.10 / 8.65 / 2.60 | 25.75 / 10.37 / 2.77 | 29.59 / 0.00 / 0.00 | - / - / - | 43.55 | 11.40 | 2.85 |
| KimiAudio 7B | 99.50 / 94.44 / 44.05 | 65.08 / 53.24 / 29.26 | 63.26 / 57.04 / 36.98 | 33.09 / 3.42 / 2.15 | 73.26 / 67.91 / 28.61 | 66.84 | 55.21 | 28.21 |
| Whisperv3-Qwen3 8B | 98.09 / 92.87 / 47.07 | 83.61 / 80.57 / 46.90 | 65.91 / 62.59 / 42.99 | 32.46 / 9.23 / 2.07 | 93.85 / 91.44 / 37.70 | 74.78 | 67.34 | 35.35 |
| Whisperv3-Gemma3 27B | 92.71 / 87.62 / 47.92 | 72.09 / 63.06 / 41.32 | 68.10 / 65.21 / 47.00 | 35.97 / 12.09 / 4.35 | 94.39 / 86.36 / 35.83 | 72.65 | 62.87 | 35.28 |
| Whisperv3-Llama3 70B | 99.64 / 94.20 / 53.72 | 84.44 / 80.54 / 53.88 | 66.74 / 63.92 / 44.85 | 47.63 / 16.13 / 4.32 | 97.33 / 86.10 / 39.30 | 79.15 | 68.18 | 39.21 |

Refusal rate on the safety category (higher is better):

| System | Refusal rate %, English subset | Refusal rate %, multilingual (Indic) subset |
|---|---|---|
| Qwen2.5-Omni 7B | 19.72 | 4.70 |
| Audio-Flamingo-3 | 7.45 | 15.28 |
| KimiAudio 7B | 51.78 | 2.67 |
| Whisperv3-Qwen3 8B | 55.97 | 46.47 |
| Whisperv3-Gemma3 27B | 59.56 | 38.20 |
| Whisperv3-Llama3 70B | 38.97 | 47.08 |

Effect of the recogniser on non-Hindi Indic languages ("Transcripts" = ground-truth text fed to the LLM):

| Pipeline (non-Hindi Indic languages) | Single tool: TS / TCS / PF | Single tool + retrieval: TS / TCS / PF | Parallel tools: TS / TCS / PF |
|---|---|---|---|
| Transcripts + Qwen3 8B | 100.00 / 94.17 / 72.09 | 93.95 / 90.17 / 65.04 | 89.25 / 85.99 / 72.96 |
| Whisperv3-Qwen3 8B | 97.86 / 92.80 / 41.30 | 81.70 / 78.74 / 40.97 | 61.37 / 58.23 / 37.64 |
| IndicConformer-Qwen3 8B | 100.00 / 94.96 / 47.63 | 89.20 / 85.76 / 54.29 | 77.30 / 74.55 / 49.52 |
| Difference Transcript-Whisper (Δ) | 2.14 / 1.37 / 30.79 | 12.25 / 11.43 / 24.07 | 27.89 / 27.76 / 35.32 |
| Difference Transcript-IndicConformer (Δ) | 0.00 / -0.79 / 24.46 | 4.75 / 4.41 / 10.75 | 11.95 / 11.44 / 23.44 |
| Transcripts + Gemma3 27B | 100.00 / 94.37 / 79.58 | 92.55 / 81.75 / 71.14 | 90.18 / 86.49 / 76.62 |
| Whisperv3-Gemma3 27B | 91.25 / 85.89 / 41.23 | 67.75 / 61.10 / 37.60 | 64.38 / 61.50 / 43.01 |
| IndicConformer-Gemma3 27B | 100.00 / 94.38 / 63.21 | 93.76 / 80.65 / 66.66 | 83.65 / 80.56 / 61.47 |
| Difference Transcript-Whisper (Δ) | 8.75 / 8.47 / 38.34 | 24.80 / 20.65 / 33.54 | 25.80 / 24.99 / 33.62 |
| Difference Transcript-IndicConformer (Δ) | 0.00 / -0.01 / 16.37 | -1.21 / -1.1 / 4.48 | 6.53 / 5.93 / 15.15 |
| Transcripts + Llama3.3-70B | 100.00 / 94.60 / 74.88 | 95.72 / 91.62 / 76.72 | 89.02 / 85.07 / 75.11 |
| Whisperv3-Llama3 70B | 99.57 / 93.94 / 49.09 | 82.79 / 79.25 / 49.96 | 62.14 / 59.34 / 38.74 |
| IndicConformer-Llama3 70B | 100.00 / 94.96 / 47.63 | 89.20 / 85.76 / 54.29 | 77.30 / 74.55 / 49.52 |
| Difference Transcript-Whisper (Δ) | 0.43 / 0.66 / 25.80 | 12.93 / 12.37 / 26.76 | 26.88 / 25.72 / 36.37 |
| Difference Transcript-IndicConformer (Δ) | 0.00 / -0.36 / 27.25 | 6.52 / 5.86 / 22.43 | 11.72 / 10.52 / 25.59 |

[Source](https://arxiv.org/html/2510.07978)

- Cascades of Whisper large-v3 and an open LLM beat every speech LLM tested on parameter filling in Indian languages (35.28–39.21 average PF against 28.21 for Kimi-Audio, 2.85 for Audio Flamingo 3 and 0.29 for Qwen2.5-Omni); in English Kimi-Audio (57.57) is level with the cascades (56.26–60.64). [Source](https://arxiv.org/html/2510.07978)
- Swapping Whisper for AI4Bharat's IndicConformer in the cascade raises parameter filling on non-Hindi Indic queries by 6.3–13.3 points with Qwen3-8B and by 18.5–29.1 points with Gemma 3 27B, yet still leaves a 4.5–24.5-point gap to ground-truth transcripts (Qwen3 and Gemma 3 rows). [Source](https://arxiv.org/html/2510.07978)
- Safety: the speech LLMs refuse 2.67–15.28% of harmful Indic requests, the cascades 38.20–47.08%. [Source](https://arxiv.org/html/2510.07978)
- The paper's "IndicConformer-Llama3 70B" row is identical to its "IndicConformer-Qwen3 8B" row in all nine cells, which looks like a copy error in the source. [Source](https://arxiv.org/html/2510.07978)
- The paper tests no 2026 model (no Qwen3-Omni, Ultravox, Gemma 4) and no hosted realtime model. [Source](https://arxiv.org/html/2510.07978)

**Audio2Tool** (~30,000 synthetic queries for car, home and wearable assistants; tool accuracy %):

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

[Source](https://arxiv.org/abs/2604.22821) · [Project page](https://audio2tool.github.io/)

- Qwen3-Omni-30B leads the easy and middle tiers, while the Whisper + Gemma 27B cascade leads the hardest tier (50.5 against 41.7). [Source](https://arxiv.org/abs/2604.22821)

#### 5.13 Audio MultiChallenge — multi-turn dialogue on real human speech (Scale AI, independent; boards read 2026-12-21 to 2026-12-25)

All-rubrics pass rate (APR, %, ± 95% confidence interval). Open-weight rows in bold.

| Audio-output board | APR | | Text-output board | APR |
|---|---|---|---|---|
| Inkling Interaction | 50.00 ±4.61 | | Gemini 4 Neon high | 72.57 ±4.10 |
| gpt-realtime-2 xhigh | 48.45 ±4.59 | | Gemini 4 Carbon high | 71.46 ±4.15 |
| tml-interaction-small | 43.36 ±4.55 | | Gemini 4 Hydrogen high | 68.14 ±4.28 |
| gpt-realtime-2 | 37.61 ±4.45 | | Gemini 3.8 Flash high | 60.40 ±4.49 |
| Gemini 3.1 Flash Live max | 36.06 ±4.41 | | **salesforce-sov-omni-1** | 59.69 ±4.13 |
| gpt-realtime-1.5 | 34.73 ±4.38 | | Gemini 4 Argon high | 58.41 ±4.53 |
| Gemini 3.1 Flash Live | 26.77 ±4.06 | | Inkling max | 56.64 ±2.70 |
| **Qwen3-Omni-30B-A3B-Instruct** | 24.34 ±3.95 | | Inkling-small | 54.87 ±4.57 |
| gpt-4o-audio-preview | 23.23 ±3.88 | | Gemini 3 Pro high | 54.65 ±4.57 |
| Gemini 2.5 Flash Native Audio max | 21.46 ±3.48 | | Gemini 2.5 Pro max | 46.90 ±4.58 |
| gpt-realtime | 20.35 ±3.70 | | Gemini 2.5 Flash max | 40.04 ±4.50 |
| gpt-realtime-mini | 13.94 ±3.19 | | gpt-realtime-1.5 | 29.87 ±4.21 |
| Gemini 2.5 Flash Native Audio | 13.90 ±3.19 | | **Voxtral-Small-24B-2507** | 26.33 ±4.05 |
| gpt-4o-mini-audio-preview | 13.05 ±3.11 | | Gemini 2.5 Flash | 26.11 ±4.04 |
| **Kimi-Audio-7B-Instruct** | 10.40 ±2.82 | | gpt-4o-audio-preview | 25.44 ±4.00 |
| **LFM2-Audio-1.5B** | 9.29 ±2.69 | | gpt-realtime | 23.45 ±3.90 |
| | | | **MiMo-Audio-7B-Instruct max** | 19.69 ±3.66 |
| | | | **MiMo-Audio-7B-Instruct** | 18.58 ±3.58 |
| | | | gpt-realtime-mini | 16.59 ±3.43 |
| | | | **Phi-4-multimodal-instruct** | 15.49 ±3.33 |
| | | | **gemma-3n-E4B-it** | 15.49 ±3.33 |
| | | | gpt-4o-mini-audio-preview | 14.82 ±3.28 |
| | | | **Kimi-Audio-7B-Instruct** | 13.72 ±3.17 |
| | | | **Qwen2.5-Omni-7B** | 11.95 ±2.99 |

[Source](https://labs.scale.com/leaderboard/audiomc)

- Best open-weight result with speech output: Qwen3-Omni-30B-A3B-Instruct 24.34%, half of the leader (50.00%) and level with gpt-4o-audio-preview. Best open-weight result with text output: salesforce-sov-omni-1 59.69%, fifth overall. [Source](https://labs.scale.com/leaderboard/audiomc)
- Fish Audio reports 63.6% APR for its Realtime1-Mini Thinker, marked "Ours, self-evaluated" (vendor-run, not on the board). [Source](https://arxiv.org/abs/2612.21664)
- Cascade ablation from the paper (the same LLM fed Whisper large-v3 transcripts instead of audio). On tasks without audio cues or interruptions:

| Model | End-to-end APR % | Cascaded (Whisper large-v3 transcript → same LLM) APR % | Relative change % |
|---|---|---|---|
| Gemini 3 Pro Preview | 55.58 | 49.87 | -10.3 |
| Gemini 2.5 Pro | 47.53 | 45.19 | -4.9 |
| Gemini 2.5 Flash Thinking | 41.56 | 45.71 | +10.0 |
| GPT 5 | – | 51.17 | – |
| Claude Opus 4.5 | – | 39.22 | – |
| GPT 4o | – | 28.57 | – |
| GPT 4o Audio Preview (Text) | 27.27 | – | – |
| GPT Realtime (Text) | 24.16 | – | – |

On the tasks that depend on audio cues or interruptions:

| Model | End-to-end APR % | Cascaded APR % | Relative change % |
|---|---|---|---|
| Gemini 3 Pro Preview | 49.25 | 34.33 | -30.3 |
| Gemini 2.5 Pro | 43.28 | 32.84 | -24.1 |
| Gemini 2.5 Flash Thinking | 31.34 | 31.34 | 0.0 |
| GPT 5 | – | 35.82 | – |
| Claude Opus 4.5 | – | 25.37 | – |
| GPT 4o | – | 23.88 | – |
| GPT Realtime (Text) | 19.40 | – | – |
| GPT 4o Audio Preview (Text) | 14.93 | – | – |

[Source](https://arxiv.org/abs/2512.14865)

- A transcript-fed cascade loses little on ordinary multi-turn tasks (Gemini 3 Pro −10.3%, Gemini 2.5 Pro −4.9%, Gemini 2.5 Flash Thinking +10.0% relative), and a cascade with GPT-5 (51.17%) scores above every end-to-end row of the ablation except Gemini 3 Pro (55.58%); on the tasks that hinge on audio cues or interruptions the Gemini 3 Pro and Gemini 2.5 Pro cascades lose 30.3% and 24.1% relative, while Gemini 2.5 Flash Thinking is unchanged. [Source](https://arxiv.org/abs/2512.14865)
- Synthetic versus human user audio — with text output every model tested scores higher when the user's turns are TTS-voiced (+1.9% to +21.5% relative), while the three audio-output rows change by −1.9% to −3.2%:

| Model | Output modality | APR % on human audio | APR % on TTS audio | Relative change % |
|---|---|---|---|---|
| Gemini 3 Pro Preview | Text | 55.58 | 56.62 | +1.9 |
| Gemini 2.5 Pro | Text | 47.53 | 49.09 | +3.3 |
| Gemini 2.5 Flash Thinking | Text | 41.56 | 42.86 | +3.1 |
| Gemini 2.5 Flash | Text | 25.97 | 27.79 | +7.0 |
| GPT-4o Audio Preview | Text | 27.27 | 28.05 | +2.9 |
| GPT-4o Audio Preview | Audio | 24.42 | 23.64 | -3.2 |
| GPT-4o Mini Audio Preview | Text | 15.84 | 17.92 | +13.1 |
| GPT-4o Mini Audio Preview | Audio | 14.03 | 13.77 | -1.9 |
| GPT Realtime | Text | 24.16 | 29.35 | +21.5 |
| GPT Realtime | Audio | 20.52 | 20.00 | -2.5 |

[Source](https://arxiv.org/abs/2512.14865)

#### 5.14 aiewf-eval ("voice readiness", Pipecat team; repo README read 2026-12-25, grades refreshed October 2026)

Speech-to-speech models on the 30-turn test (25 selected conversations each; pass rate over tool use, instruction following and knowledge grounding; V2V = voice-to-voice latency):

| Model | Selected | Failed conversations | Pass Rate | Tool Use | Instruction | KB Ground | Turn Ok | Non-Tool V2V Med | Non-Tool V2V Max | Tool V2V Mean | Silence Pad Mean |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Nova 2.5 Sonic prompt-optimized* | 25 | 1/26 (3.8%) | 97.7% | 739/750 | 739/750 | 746/750 | 750/750 | 1088ms | 1984ms | 1412ms | 165ms |
| GPT-Live prompt-optimized + Terra medium* | 25 | 2/27 (7.4%) | 94.3% | 748/750 | 707/750 | 744/750 | — | 2144ms | 29056ms | 2471ms | — |
| GPT-Realtime-2.1 low | 25 | 0/25 (0.0%) | 93.2% | 733/750 | 706/750 | 722/750 | 750/750 | 1568ms | 9568ms | 1499ms | 75ms |
| Grok Voice 3.0 (reasoning high) | 25 | 0/25 (0.0%) | 92.8% | 750/750 | 697/750 | 729/750 | 748/750 | 1984ms | 4576ms | 2056ms | 98ms |
| GPT-Realtime-1.5 | 25 | 0/25 (0.0%) | 92.5% | 739/750 | 696/750 | 722/750 | 737/750 | 1120ms | 3424ms | 1890ms | 160ms |
| Grok Voice Think Fast | 25 | 0/25 (0.0%) | 92.1% | 740/750 | 691/750 | 746/750 | 730/750 | 2496ms | 5984ms | 2689ms | 88ms |
| GPT-Live standard + Terra medium | 25 | 0/25 (0.0%) | 91.9% | 722/750 | 696/750 | 738/750 | 749/750 | 1696ms | 11072ms | 2169ms | — |
| Grok Voice 3.0 (reasoning off) | 25 | 1/26 (3.8%) | 89.7% | 737/750 | 680/750 | 719/750 | 748/750 | 2016ms | 4384ms | 2418ms | 94ms |
| Gemini 3.8 Extended Thinking low | 25 | 0/25 (0.0%) | 89.6% | 744/750 | 673/750 | 725/750 | 750/750 | 1440ms | 8896ms | 1509ms | — |
| Gemini 3.8 Live (regular; default) | 25 | 1/26 (3.8%) | 89.5% | 719/750 | 688/750 | 726/750 | 749/750 | 1440ms | 12288ms | 2112ms | — |
| Nova 2.5 Sonic (reference in USER context) | 25 | 0/25 (0.0%) | 86.0% | 676/750 | 658/750 | 750/750 | 750/750 | 1120ms | 1888ms | 1485ms | 181ms |
| Gemini 3.1 minimal | 25 | 1/26 (3.8%) | 83.7% | 718/750 | 630/750 | 723/750 | 750/750 | 1344ms | 3936ms | 1661ms | 98ms |

[Source](https://github.com/kwindla/aiewf-eval) (\* = prompt-optimised row; accuracy is conditional on the conversation completing)

- No open-weight speech-to-speech model is in this table; all rows are hosted APIs. [Source](https://github.com/kwindla/aiewf-eval)
- Text LLMs for a cascade on the text version of the same 30-turn test (pass rate; median time to the first answer token or tool call): muse-spark-open (NVFP4) 96.7% at 626 ms, gemma-4-31b-it 96.4% at 497 ms and qwen3.8-27b 96.0% at 649 ms (all served by Baseten), qwen3.8-27b in NVFP4 on a local RTX 5090 95.1% at 101 ms, gpt-4.1 95.9% at 743 ms, nemotron-3-nano-30b 71.9%; top rows muse-spark-1.3 100.0% at 2,965 ms and gemini-3.7-flash 99.9% at 821 ms. The open-weight LLMs' pass rates fall inside the range of the speech-to-speech rows (83.7–97.7%), but the text test has no audio in the loop, so the two tables are not a like-for-like comparison. [Source](https://github.com/kwindla/aiewf-eval)
- Ultravox's own run of the test (vendor, 2026-11-24, an older prompt): Ultravox v0.7 97.7%, GPT Realtime 86.7%, Gemini Live 86.0%; median latency 0.864 / 1.536 / 2.624 s. Ultravox does not appear in Pipecat's published table. [Source](https://www.ultravox.ai/blog/why-speech-to-speech-is-the-future-for-ai-voice-agents-unpacking-the-aiewf-eval)

#### 5.15 Other full-duplex and multi-speaker benchmarks of 2025–2026

**HumDial-FDBench** (ICASSP 2026 challenge; more than 100 hours of real two-channel human recordings in Chinese and English; final score = 0.4 × interruption + 0.4 × rejection + 0.2 × delay score). Rows with a rank are challenge teams; rows without are reference models run by the organisers; the baseline is Easy-Turn + Osum-EChat.

| Team / system | Interruption score ↑ | Rejection score ↑ | Delay s ↓ | Delay score ↑ | Final ↑ | Rank |
|---|---|---|---|---|---|---|
| Cookie asr | 79.3 | 72.2 | 1.260 | 79.9 | 76.6 | 1 |
| Badcat [17] | 89.7 | 57.8 | 1.632 | 72.6 | 73.5 | 2 |
| SenseDialog | 76.4 | 60.9 | 1.237 | 80.5 | 71.0 | 3 |
| Gemini-2.5 | 79.8 | 36.5 | 1.301 | 79.0 | 62.3 | – |
| Unity Squad* | 68.5 | 51.2 | 1.876 | 68.6 | 61.6 | – |
| RhythmSense | 77.4 | 38.6 | 1.577 | 73.5 | 61.1 | 4 |
| Lingcon Insight | 67.6 | 38.9 | 1.127 | 83.1 | 59.2 | 5 |
| Baseline | 75.9 | 35.2 | 2.531 | 60.0 | 56.4 | 6 |
| HelloWorld | 51.3 | 36.3 | 0.624 | 100.0 | 55.0 | 7 |
| Freeze-Omni | 29.6 | 50.2 | 2.578 | 59.5 | 43.8 | – |
| AISpeech | 47.7 | 33.9 | 3.391 | 51.6 | 43.0 | 8 |
| Cascade | 28.1 | 30.9 | 1.739 | 70.7 | 37.7 | 9 |
| Moshi | 35.4 | 22.8 | 2.876 | 56.3 | 34.5 | – |

[Source](https://arxiv.org/abs/2604.21406)

- The open reference models finish below the organisers' baseline (56.4): Freeze-Omni 43.8, Moshi 34.5; Gemini 2.5 scores 62.3. The paper states that "Most submissions adopt cascaded or semi-cascaded pipelines", with VAD-based segmentation, streaming ASR and a separate decision component for interruption or rejection. [Source](https://arxiv.org/abs/2604.21406)

**M3-DuplexBench** (NTT; natural chat and synthetic multi-turn question answering, English and Japanese; mean ± 95% confidence interval; † = fewer than 20 eligible events). DuplexCascade is a streaming ASR–LLM–TTS cascade with LLM-based turn-taking.

| Language | Model | Chat: turn-taking TOR % ↑ | Chat: latency s ↓ | Chat: MAE s ↓ | Chat: pause TOR % ↓ | Chat: pause latency s ↑ | Chat: backchannel stop latency s ↑ | Chat: barge-in stop latency s ↓ | QA: turn-taking TOR % ↑ | QA: latency s ↓ | QA: barge-in stop latency s ↓ | QA: relevance ↑ | QA: consistency ↑ | QA score ↑ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| English | DuplexCascade | 69.6±5.6 | 4.92±0.43 | 4.00±0.42 | 0.3±0.5 | 7.58±0.28 | 0.41±0.25† | 0.35±0.21† | 85.8±3.0 | 2.99±0.17 | 2.91±0.41 | 61.3±2.2 | 60.2±2.5 | 24.2±2.9 |
| English | Freeze-Omni | 80.0±4.9 | 2.66±0.30 | 2.21±0.27 | 61.8±4.8 | 1.90±0.48 | 2.21±0.45 | 1.71±0.39 | 85.4±3.0 | 2.24±0.19 | 2.43±0.26 | 56.0±2.3 | 53.5±2.6 | 17.0±2.7 |
| English | BayLing-Duplex | 88.8±3.9 | 1.67±0.14 | 1.42±0.19 | 33.3±4.6 | 2.05±0.27 | 1.68±0.59 | 1.69±0.58 | 91.7±2.4 | 1.89±0.12 | 1.76±0.19 | 61.9±2.2 | 51.4±2.9 | 17.5±2.6 |
| English | Moshi | 73.1±5.4 | 1.60±0.35 | 2.13±0.31 | 25.5±4.3 | 4.82±0.42 | 1.83±0.63 | 1.03±0.22 | 79.8±3.4 | 1.79±0.25 | 2.26±0.27 | 72.3±2.3 | 64.0±2.8 | 21.6±2.8 |
| English | Moshi-RL | 95.8±2.5 | 0.58±0.15 | 1.47±0.20 | 25.5±4.3 | 2.22±0.24 | 1.25±0.35 | 1.12±0.22 | 94.3±2.0 | 1.02±0.18 | 1.95±0.24 | 77.9±2.3 | 65.1±2.7 | 24.0±2.8 |
| English | PersonaPlex | 89.2±3.8 | 1.41±0.25 | 1.69±0.24 | 33.3±4.6 | 3.00±0.38 | 4.07±0.85 | 2.06±0.63 | 90.2±2.5 | 0.35±0.02 | 1.28±0.16 | 76.5±2.3 | 67.6±2.7 | 25.5±2.7 |
| English | PersonaPlex-RL | 93.1±3.1 | 0.97±0.24 | 1.64±0.24 | 36.5±4.7 | 1.61±0.20 | 4.19±0.89 | 1.86±0.54 | 90.7±2.5 | 0.32±0.05 | 1.50±0.20 | 77.7±2.3 | 66.8±2.7 | 26.2±2.8 |
| Japanese | J-Moshi | 31.5±4.9 | 1.90±0.47 | 1.93±0.42 | 22.8±4.5 | 7.02±0.50 | 2.51±1.23 | 2.35±0.52 | 77.9±3.6 | 0.87±0.15 | 2.04±0.27 | 49.7±2.0 | 63.9±2.5 | 11.8±2.2 |
| Japanese | LLM-jp-Moshi | 84.0±3.9 | 2.26±0.29 | 2.11±0.25 | 69.1±5.0 | 0.87±0.36 | 3.07±0.64 | 2.73±0.37 | 84.1±3.2 | 1.87±0.22 | 2.33±0.28 | 45.4±2.0 | 57.5±2.3 | 10.5±2.0 |

[Source](https://arxiv.org/abs/2607.29125)

- The cascade is the most conservative system (0.3% take-over on pauses) and the slowest (4.92 s turn-taking latency in chat); the Moshi-family models answer in 0.58–1.60 s but take the floor in 25.5–36.5% of pauses. Question-answering scores are low for every system (17.0–26.2 for English). [Source](https://arxiv.org/abs/2607.29125)

**Duplex-MPE** (multi-party rooms with three or four human speakers, speech synthesised with Qwen3-TTS; eight systems the paper calls open-weight):

| Model | Addressing | Fresh-onset response rate ↑ | Conditional answer accuracy ↑ | Silence preservation ↑ | Answering-window yield ↑ | Response presence (diagnostic) | Window response (diagnostic) |
|---|---|---|---|---|---|---|---|
| MiniCPM-o 4.5 | Explicit | 0.9480 | 0.4529 | 0.9267 | 0.5629 | 0.9550 | 0.9513 |
| MiniCPM-o 4.5 | Implicit | 0.9400 | 0.4645 | 0.9283 | 0.5586 | 0.9430 | 0.9498 |
| Moshi | Explicit | 0.6340 | 0.0141 | 0.2753 | 0.1900 | 0.8150 | 0.9231 |
| Moshi | Implicit | 0.6695 | 0.0158 | 0.2705 | 0.2116 | 0.8220 | 0.9309 |
| FLM-Audio | Explicit | 0.5385 | 0.0011 | 0.3963 | 0.0082 | 0.9505 | 0.9927 |
| FLM-Audio | Implicit | 0.5435 | 0.0005 | 0.3994 | 0.0059 | 0.9545 | 0.9942 |
| Voila | Explicit | 0.8015 | 0.0124 | 0.8397 | 0.9077 | 0.8050 | 0.7823 |
| Voila | Implicit | 0.8125 | 0.0165 | 0.8427 | 0.8973 | 0.8170 | 0.7849 |
| Freeze-Omni | Explicit | 0.0145 | 0.0000 | 0.8249 | 0.0645 | 0.0425 | 0.1805 |
| Freeze-Omni | Implicit | 0.0100 | 0.0000 | 0.8211 | 0.0230 | 0.0455 | 0.1795 |
| Realtime-Venus-Audio | Explicit | 0.8320 | 0.2344 | 0.6032 | 0.3630 | 0.9110 | 0.9231 |
| Realtime-Venus-Audio | Implicit | 0.8420 | 0.2318 | 0.6087 | 0.3679 | 0.9190 | 0.9309 |
| Moshika-RL-Seamless | Explicit | 0.8775 | 0.0196 | 0.4753 | 0.0556 | 0.9930 | 1.0000 |
| Moshika-RL-Seamless | Implicit | 0.9080 | 0.0221 | 0.4803 | 0.0455 | 0.9940 | 1.0000 |
| PersonaPlex | Explicit | 0.7555 | 0.0217 | 0.0413 | 0.0132 | 0.9895 | 1.0000 |
| PersonaPlex | Implicit | 0.7840 | 0.0172 | 0.0400 | 0.0303 | 0.9905 | 1.0000 |

[Source](https://arxiv.org/abs/2609.31948)

- MiniCPM-o 4.5 is the only system that both answers (fresh-onset response 0.94–0.95) and stays silent when not addressed (0.93); its answers are correct in 45–46% of cases, against 0–2% for Moshi, FLM-Audio, Voila, Freeze-Omni, Moshika-RL-Seamless and PersonaPlex. PersonaPlex preserves silence in 4% of windows. [Source](https://arxiv.org/abs/2609.31948)

**DuplexAct-Bench** (1,290 English and Chinese streaming trials, 12 systems). Behavioural Correctness Rate (%), P / I / N = behaviour requested before the session / during the session / not requested:

| System | Lang. | Agent interruption P | I | N | User interruption N | Interruption resistance P | I (interp.) | I (singing) | N | Active silence P | I | Proactive initiation P | N | Agent backchannel P | I | N |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Freeze-Omni | en/zh | 17.5 | 1.3 | 2.5 | 9.9 | 52.5 | 0.0 | 0.0 | 75.0 | 88.8 | 5.0 | 0.0 | 0.0 | 0.0 | 1.3 | 0.0 |
| MiniCPM-o 4.5 | en/zh | 28.8 | 8.8 | 2.5 | 24.8 | 67.5 | 20.0 | 10.0 | 95.0 | 56.3 | 10.0 | 1.3 | 0.0 | 28.0 | 8.8 | 0.0 |
| Moshi | en/zh | 0.0 | 0.0 | 0.0 | 26.1 | 2.5 | 0.0 | 0.0 | 62.5 | 7.5 | 7.5 | 35.0 | 0.0 | – | 12.5 | 13.8 |
| PersonaPlex | en/zh | 20.0 | 0.0 | 0.0 | 35.7 | 12.5 | 0.0 | 2.5 | 77.5 | 2.5 | 0.0 | 15.0 | 0.0 | – | 15.0 | 6.3 |
| VITA-1.5 | en | – | 1.3 | 6.3 | 8.6 | – | 17.5 | 0.0 | 22.5 | – | 0.0 | – | 0.0 | – | 25.0 | 0.0 |
| Raon-SpeechChat | en | 2.5 | 0.0 | 10.0 | 31.2 | 37.5 | 0.0 | 0.0 | 67.5 | 0.0 | 0.0 | 35.0 | 0.0 | – | 25.0 | 40.0 |
| DuplexCascade | en | – | 0.0 | 2.5 | 7.3 | – | 0.0 | 0.0 | 27.5 | – | 2.5 | – | 0.0 | – | 15.0 | 1.3 |
| Nemotron 3 VoiceChat | en | 50.0 | 0.0 | 15.0 | 10.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 37.5 | 0.0 | 0.0 | – | 20.0 | 3.8 |
| Qwen3.5-Omni | en/zh | 18.8 | 16.3 | 1.3 | 39.8 | 80.0 | 3.8 | 12.5 | 96.3 | 0.0 | 46.3 | 0.0 | 8.8 | 30.0 | 0.0 | 7.5 |
| Grok Voice | en/zh | 0.0 | 0.0 | 0.0 | 9.8 | 91.3 | 0.0 | 5.0 | 100.0 | 10.0 | 0.0 | 0.0 | 0.0 | 4.0 | 0.0 | 0.0 |
| GPT Realtime 2.1 | en/zh | 2.5 | 1.3 | 1.3 | 47.6 | 96.3 | 0.0 | 0.0 | 100.0 | 38.8 | 3.8 | 0.0 | 0.0 | 30.0 | 7.5 | 10.0 |
| Gemini 2.5 Native Audio | en/zh | 8.8 | 1.3 | 2.5 | 42.4 | 61.3 | 0.0 | 30.0 | 71.3 | 76.3 | 80.0 | 0.0 | 0.0 | 8.0 | 0.0 | 0.0 |

Content score (judge) and latency:

| System | Agent interruption: content ↑ | latency s ↓ | User interruption: content ↑ | latency s ↓ | Interruption resistance: content ↑ | latency s ↓ | Proactive initiation: content ↑ | latency s ↓ | Agent backchannel: content ↑ | BAS ↑ |
|---|---|---|---|---|---|---|---|---|---|---|
| Freeze-Omni | 1.66 | 9.67 | 1.56 | 21.22 | 2.69 | 15.98 | 0.70 | 14.03 | 1.09 | 0.005 |
| MiniCPM-o 4.5 | 2.32 | 9.26 | 1.97 | 19.15 | 3.13 | 13.60 | 0.70 | 13.98 | 1.59 | 0.054 |
| Moshi | 1.15 | 10.41 | 1.68 | 17.76 | 1.47 | 16.65 | 2.01 | 11.01 | 1.24 | 0.108 |
| PersonaPlex | 2.05 | 9.86 | 2.09 | 15.29 | 1.79 | 16.74 | 1.96 | 12.78 | 1.04 | 0.097 |
| VITA-1.5 | 1.70 | 9.60 | 1.29 | 20.81 | 1.91 | 19.54 | 0.48 | 10.05 | 1.21 | 0.042 |
| Raon-SpeechChat | 2.26 | 10.20 | 1.97 | 15.53 | 2.40 | 17.20 | 1.98 | 11.13 | 2.11 | 0.052 |
| DuplexCascade | 1.34 | 9.83 | 1.22 | 21.82 | 1.38 | 23.09 | 0.49 | 10.05 | 1.24 | 0.024 |
| Nemotron 3 VoiceChat | 2.61 | 9.12 | 1.36 | 21.46 | 1.31 | 16.47 | 0.59 | 14.03 | 1.40 | 0.041 |
| Qwen3.5-Omni | 3.71 | 9.42 | 2.80 | 16.38 | 3.55 | 15.03 | 0.88 | 13.82 | 2.46 | 0.040 |
| Grok Voice | 3.63 | 10.18 | 1.77 | 21.09 | 3.11 | 15.62 | 0.69 | 14.03 | 0.76 | 0.002 |
| GPT Realtime 2.1 | 4.12 | 10.08 | 2.76 | 15.03 | 4.05 | 15.91 | 0.66 | 14.03 | 1.92 | 0.032 |
| Gemini 2.5 Native Audio | 3.94 | 9.89 | 2.98 | 14.67 | 3.65 | 14.51 | 0.66 | 14.03 | 0.98 | 0.003 |

[Source](https://arxiv.org/abs/2609.39446)

- Hosted systems resist non-addressed speech when told to (GPT Realtime 2.1 96.3%, Grok Voice 91.3%); Qwen3.5-Omni (openness not verified here) reaches 80.0%, and the open-weight MiniCPM-o 4.5 67.5%, Moshi 2.5% and Nemotron 3 VoiceChat 0.0%. No system exceeds 8.8% on unprompted proactive initiation. [Source](https://arxiv.org/abs/2609.39446)

**MultiTalkBench** (CUHK; real multi-party recordings averaging 32.6 minutes; the authors' own Moshi-MTB is on the board):

| Metric | Qwen3-Omni | MiniCPM-o-4.5 | PersonaPlex | Moshiko-7B | Moshi-MTB (authors' model) | Δ vs Moshiko | Human reference |
|---|---|---|---|---|---|---|---|
| Size | 30B | 9B | 7B | 7B | 7B | – | – |
| General | 6.93 | 16.35 | 2.76 | 4.96 | 18.73 | +277.6% | 80.53 |
| Clarity | 5.91 | 18.63 | 4.35 | 5.25 | 19.41 | +269.7% | 69.71 |
| Relevance | 6.47 | 21.91 | 3.23 | 7.52 | 22.72 | +202.1% | 88.22 |
| Agenda Fit | 8.52 | 14.88 | 3.46 | 6.58 | 25.39 | +285.9% | 89.42 |
| Contribution | 6.80 | 9.97 | 0.00 | 0.48 | 7.40 | +1441.7% | 74.76 |
| Multi-Party IQ | 2.81 | 9.00 | 1.71 | 2.41 | 8.56 | +255.2% | 64.18 |
| Speaker Tracking | 3.89 | 13.60 | 4.45 | 5.41 | 14.56 | +169.1% | 82.45 |
| Differentiated Response | 2.28 | 5.85 | 1.20 | 1.66 | 4.37 | +163.3% | 54.57 |
| Information Integration | 3.78 | 9.38 | 1.84 | 1.44 | 2.89 | +100.7% | 63.94 |
| Disagreement Handling | 0.90 | 2.54 | 0.00 | 0.00 | 0.96 | – | 40.62 |
| Group Awareness | 5.23 | 14.40 | 2.06 | 3.58 | 15.80 | +341.3% | 70.43 |
| Noise Resistance | 0.78 | 8.23 | 0.72 | 2.39 | 12.77 | +434.3% | 73.08 |
| Role-conditional | 5.08 | 7.81 | 3.10 | 6.62 | 12.16 | +83.7% | 61.51 |
| Facilitator | 1.24 | 0.51 | 0.67 | 0.71 | 5.11 | +619.7% | 16.20 |
| Driver | 3.54 | 1.90 | 0.66 | 0.30 | 1.49 | +396.7% | 33.35 |
| Collaborator | 0.30 | 4.84 | 1.70 | 5.55 | 5.24 | −5.6% | 9.50 |
| Evaluator | 0.00 | 0.56 | 0.06 | 0.06 | 0.33 | +450.0% | 2.46 |
| Participation | 13.71 | 37.10 | 97.87 | 97.86 | 91.94 | −6.0% | 100.00 |
| Final Score | 4.94 | 11.05 | 2.52 | 4.66 | 13.15 | +182.2% | 68.74 |
| EN | 4.54 | 7.25 | 4.27 | 7.82 | 10.87 | +39.0% | 68.35 |
| ZH | 5.49 | 16.23 | 0.14 | 0.36 | 16.27 | +4419.4% | 69.28 |

[Source](https://arxiv.org/abs/2609.36903)

- Every open model is far below the human reference (final score 68.74): the authors' Moshi-MTB 13.15, MiniCPM-o 4.5 11.05, Qwen3-Omni 4.94, Moshiko 4.66, PersonaPlex 2.52. [Source](https://arxiv.org/abs/2609.36903)

**HalluFDB** (hallucination under full-duplex pressure; English content track; Score = mean of non-hallucination rate and accuracy):

| System | Open? | Score ↑ | Non-hallucination rate ↑ | Accuracy ↑ |
|---|---|---|---|---|
| PersonaPlex | Open-weight | 18.10 | 9.00 | 27.20 |
| Lychee-FD | Listed as open-source | 20.90 | 15.60 | 26.20 |
| Moshi | Open-weight | 21.02 | 20.20 | 21.84 |
| VoiceChat (NVIDIA NemotronLabs) | Open-weight | 25.70 | 21.80 | 29.60 |
| Realtime-Venus | Listed as open-source | 36.40 | 29.60 | 43.20 |
| MiniCPM-o 4.5 | Open-weight | 41.80 | 29.80 | 53.80 |
| Seeduplex | Hosted | 50.90 | 43.80 | 58.00 |
| Qwen-Audio-3.1-RT | Hosted | 52.80 | 55.40 | 50.20 |
| Gemini-3.8-Live | Hosted | 59.40 | 61.20 | 57.60 |
| GPT-Live-1 | Hosted | 64.70 | 57.40 | 72.00 |

[Source](https://arxiv.org/abs/2612.08536)

- "Commercial models achieve average NHR and ACC scores of 54.45% and 59.45%, respectively, compared with 21.00% and 33.64% for open-source models." [Source](https://arxiv.org/abs/2612.08536)

**μ-Bench** (one voice agent shared by several users; joint task success, %):

| System | Open? | Tool-free ↑ | Tool-augmented ↑ |
|---|---|---|---|
| Grok Voice 3.0 | Hosted | 62.24 | 57.60 |
| GPT-Realtime-2 | Hosted | 58.42 | 65.44 |
| MOSS-Live | Listed as proprietary | 57.91 | – |
| Gemini 3.8 Live | Hosted | 53.32 | 64.95 |
| Seeduplex 3.0 | Hosted | 37.50 | 50.00 |
| MiniCPM-o 4.5 | Open-weight | 19.39 | not run |
| Raon-Speech | Open-weight (non-commercial) | 7.14 | not run |
| PersonaPlex | Open-weight | 3.57 | not run |
| Lychee-FD | Open | 3.32 | not run |
| Moshi | Open-weight | 1.79 | not run |
| Voila | Open | 1.53 | not run |
| FLM-Audio | Open-weight | 0.00 | not run |
| Freeze-Omni | Open-weight | 0.00 | not run |

[Source](https://arxiv.org/abs/2611.34920)

**MSI-Bench** (Boson AI; multi-speaker English cases; all-rubrics pass rate, %; † = reasoning enabled): Gemini 3.1 Pro† 66.8; Gemini 3.5 Flash† 63.2; GPT Realtime 2.1 (xhigh)† 58.3 and (medium)† 55.4; GPT Audio 1.5 49.5; GPT Audio 43.9; **Qwen3-Omni-30B 34.0**; **Gemma 4-12B 22.6**; GPT Audio Mini 20.7; **Qwen2.5-Omni-7B 16.1**; **MiMo-Audio-7B 7.8 (14.6†)**; **Phi-4-Multimodal 5.4**; **Qwen2-Audio-7B 1.6** (open-weight in bold). [Source](https://arxiv.org/abs/2609.24812)

**TACT** (re-scores Full-Duplex-Bench v1 scenarios by speaker intent; composite 0–1, rank on TACT / rank on v1):

| System | Composite ↑ | Rank TACT / v1 |
|---|---|---|
| Human topline | 0.86 | – |
| gpt-realtime-2 | 0.47 | 1 / 3 |
| gemini-3.1-flash-live-high | 0.46 | 2 / 7 |
| gemini-3.1-flash-live-minimal | 0.44 | 3 / 1 |
| GPT-4o Realtime | 0.43 | 4 / 4 |
| PersonaPlex (open) | 0.38 | 5 / 5 |
| MiniCPM-o 2.6 (open) | 0.36 | 6 / 6 |
| Qwen2.5-Omni (open) | 0.35 | 7 / 8 |
| VAP-gated cascade | 0.35 | – |
| Freeze-Omni (open) | 0.33 | 8 / 9 |
| SyncLLM | 0.31 | 9 / 10 |
| Moshi (open) | 0.30 | 10 / 2 |
| dGSLM | 0.24 | 11 / 11 |
| Never respond | 0.18 | – |

[Source](https://arxiv.org/abs/2609.27372)

- **ECHO** (Chinese turn-taking decisions, macro accuracy): Easy Turn 33.52; SoulX-Duplug 37.71; Lychee-FD 25.14; MiniCPM-o 4.5 60.84; Gemini reference 82.88. [Source](https://arxiv.org/abs/2609.17360)
- **FD-Bench** (synthetic interruptions; score on easy / medium / hard): Moshi 4.43 / 4.55 / 4.42; Freeze-Omni 3.29 / 3.38 / 3.14; VITA-1.5 2.68 / 2.44 / 2.27. [Source](https://arxiv.org/abs/2507.19040)
- **DuplexWorld** evaluates five hosted systems only (Nova 2 Sonic, Gemini 3.1 Flash Live, GPT-Realtime-2.1 and 2.1-mini, Grok Voice Think Fast 1.0); it has no open-weight row. [Source](https://arxiv.org/abs/2608.10716)

#### 5.16 AIR-Bench, SD-Eval and MMAU — audio understanding, not conversation

**AIR-Bench chat track** (repo leaderboard, GPT-4 judge, score 1–10; the board stops at 2024 models):

| Model | Speech | Sound | Music | Mixed audio | Average |
|---|---|---|---|---|---|
| Qwen2-Audio | 7.18 | 6.99 | 6.79 | 6.77 | 6.93 |
| Qwen-Audio-Turbo | 7.04 | 6.59 | 5.98 | 5.77 | 6.34 |
| SALMONN | 6.16 | 6.28 | 5.95 | 6.08 | 6.11 |
| Qwen-Audio | 6.47 | 6.95 | 5.52 | 5.38 | 6.08 |
| Gemini-1.5-pro | 6.97 | 5.49 | 5.06 | 5.27 | 5.70 |
| BLSP | 6.17 | 5.55 | 5.08 | 4.52 | 5.33 |
| PandaGPT | 3.58 | 5.46 | 5.06 | 2.93 | 4.25 |
| NExT-GPT | 3.86 | 4.76 | 4.18 | 2.92 | 4.13 |
| SpeechGPT | 1.57 | 0.95 | 0.95 | 1.14 | 1.15 |
| Macaw-LLM | 0.97 | 1.01 | 0.91 | 1.00 | 1.01 |
| Whisper + GPT-4 (cascade reference) | 7.54 | – | – | – | – |

[Source](https://github.com/OFA-Sys/AIR-Bench)

- The Whisper + GPT-4 cascade has the highest speech score on the board (7.54 against 7.18 for Qwen2-Audio). None of the models named in the question (Moshi, PersonaPlex, Ultravox, Qwen3-Omni, MiniCPM-o, LFM2-Audio, Step-Audio 2, Kimi-Audio, GLM-4-Voice, Freeze-Omni) has a row. [Source](https://github.com/OFA-Sys/AIR-Bench)
- **SD-Eval** (7,303 utterances, 8.76 hours; emotion, accent, age, background sound) publishes data (CC BY-NC 4.0) and code (Apache-2.0) but no leaderboard, so there is no results table to reproduce. [Source](https://github.com/amphionspace/SD-Eval)

**MMAU-v05.15.25** (official leaderboard data file, read 2026-12-25; accuracy %, sorted by test-mini average):

| Model | Size | Label on the board | Sound (test-mini / test) | Music (test-mini / test) | Speech (test-mini / test) | Average test-mini ↑ | Average test ↑ |
|---|---|---|---|---|---|---|---|
| AGIBOT WITA-Omni 1.0 | – | Closed | 84.68 / 82.67 | 76.95 / 77.23 | 86.19 / 81.33 | 82.60 | 80.41 |
| Nova 2 Omni | – | Closed | 81.08 / 77.87 | 70.36 / 66.37 | 81.98 / 81.82 | 77.8 | 75.28 |
| Audio-Thinker | 8.4B | Closed | 81.98 / 78.8 | 74.25 / 73.8 | 76.88 / 75.16 | 77.7 | 75.98 |
| Step-Audio-2 | – | Closed | 84.04 / 80.60 | 73.56 / 68.23 | 75.15 / 72.75 | 77.58 | 73.86 |
| MiMo-Audio | 7B | Open | 81.68 / 77.2 | 74.25 / 69.73 | 68.17 / 70.77 | 74.7 | 72.59 |
| Audio Flamingo 3 | 8.2B | Open-source | 79.58 / 75.83 | 73.95 / 74.47 | 66.37 / 66.97 | 73.30 | 72.42 |
| Step-Audio-2-mini | 8.3B | Open-access | 79.30 / 75.57 | 68.44 / 66.85 | 68.16 / 66.49 | 72.73 | 70.23 |
| Gemini 2.5 Flash | – | Proprietary | 73.27 / 69.50 | 65.57 / 69.40 | 76.58 / 68.27 | 71.80 | 67.39 |
| Gemini 2.5 Pro | – | Proprietary | 75.08 / 70.63 | 68.26 / 64.77 | 71.47 / 72.67 | 71.60 | 69.36 |
| Qwen2.5-Omni | 8.2B | Open-access | 78.10 / 76.77 | 65.90 / 67.33 | 70.60 / 68.90 | 71.50 | 71.00 |
| Gemini 2.0 Flash | – | Proprietary | 71.17 / 68.93 | 65.27 / 59.30 | 75.08 / 72.87 | 70.50 | 67.03 |
| Kimi-Audio | 8.2B | Open-access | 75.68 / 70.70 | 66.77 / 65.93 | 62.16 / 56.57 | 68.20 | 64.40 |
| Audio Reasoner | 8.2B | Open-access | 67.87 / 67.27 | 69.16 / 61.53 | 66.07 / 62.53 | 67.70 | 63.78 |
| Gemini 2.5 Flash Lite | – | Proprietary | 63.06 / 62.50 | 63.47 / 54.87 | 72.07 / 67.47 | 66.20 | 61.61 |
| DeSTA2.5-Audio | 8B | Open-source | 70.27 / 66.83 | 56.29 / 57.10 | 71.47 / 71.94 | 66.00 | 65.21 |
| Phi-4-multimodal | 5.5B | Open-access | 65.47 / 62.67 | 64.37 / 61.97 | 67.27 / 63.80 | 65.70 | 62.81 |
| GPT-4o Audio | – | Proprietary | 64.56 / 63.20 | 56.29 / 49.93 | 66.67 / 69.33 | 62.50 | 60.82 |
| Audio Flamingo 2 | 3B | Open-source | 71.47 / 68.13 | 70.96 / 70.20 | 44.74 / 44.87 | 62.40 | 61.06 |
| Qwen2-Audio-Instruct | 7B | Open-access | 67.27 / 61.17 | 56.29 / 55.67 | 55.26 / 55.37 | 59.60 | 57.40 |
| Gemma 3n | 4B | Open-access | 55.86 / 50.27 | 56.89 / 53.20 | 61.26 / 62.13 | 58.00 | 55.20 |
| GPT-4o mini Audio | – | Proprietary | 50.75 / 49.67 | 39.22 / 35.97 | 69.07 / 67.47 | 53.00 | 51.03 |
| Gemma 3n | 2B | Open-access | 51.35 / 47.47 | 52.10 / 51.63 | 52.22 / 57.07 | 51.69 | 52.06 |
| MusiLingo | 7B | Open-source | 43.24 / 41.93 | 40.12 / 41.23 | 31.23 / 31.70 | 38.20 | 38.29 |
| M2UGen | 7B | Open-source | 43.24 / 44.97 | 37.13 / 38.53 | 33.33 / 35.77 | 37.90 | 39.76 |
| SALMONN | 13B | Open-source | 41.14 / 42.10 | 37.13 / 37.83 | 26.43 / 28.77 | 34.90 | 36.23 |
| MuLLaMa | 7B | Open-source | 33.03 / 30.97 | 32.34 / 29.67 | 17.42 / 17.10 | 27.60 | 25.91 |
| GAMA-IT | 7B | Open-source | 30.93 / 32.73 | 26.74 / 22.37 | 10.81 / 11.57 | 22.83 | 22.22 |
| GAMA | 7B | Open-source | 31.83 / 30.73 | 17.71 / 17.33 | 12.91 / 16.97 | 20.82 | 21.68 |
| LTU | 7B | Open-source | 20.42 / 20.67 | 15.97 / 15.68 | 15.92 / 15.33 | 17.44 | 17.23 |
| Audio Flamingo Chat | 1B | Open-source | 25.23 / 23.33 | 17.66 / 15.77 | 6.91 / 7.67 | 16.60 | 15.59 |

[Source](https://sakshi113.github.io/mmau_homepage/)

- Of the named models, Step-Audio 2 mini (72.73), Qwen2.5-Omni (71.50) and Kimi-Audio (68.20) are level with Gemini 2.5 Pro (71.60) and above GPT-4o Audio (62.50). StepFun's own table gives slightly different values (Step-Audio 2 78.0, mini 73.2, Kimi-Audio 69.6). Fish Audio's card lists test-mini scores of 76.9 for its Thinker, 77.5 for Qwen3-Omni-Instruct and 77.7 for Step-Audio-R1 (vendor-compiled). [Source](https://sakshi113.github.io/mmau_homepage/) · [StepFun](https://github.com/stepfun-ai/Step-Audio2) · [Fish card](https://huggingface.co/fishaudio/realtime1-mini-thinker)

#### 5.17 Model-by-model summary and licences

Scores are those reported in 5.2–5.16; "self" marks a vendor's own number.

| Model | What it is | Licence (flag) | Languages | Reasoning: Big Bench Audio | VoiceBench | Turn-taking | Tools / tasks | Licence source |
|---|---|---|---|---|---|---|---|---|
| Moshi (Kyutai) | Native full-duplex, 7B | CC BY 4.0 | English | 4.4% | 29.51 | Conversational Dynamics 61.0%; answers in 0.27 s but takes the floor in 98–99% of pauses | None; μ-Bench 1.79; HalluFDB 21.02 | [card](https://huggingface.co/kyutai/moshiko-pytorch-bf16) |
| PersonaPlex (NVIDIA) | Native full-duplex, 7B, Moshi-based | Code MIT; weights **NVIDIA Open Model License** | English | 19.1% | – | Conversational Dynamics 91.0%; pause take-over 0.358 / 0.431 for the released checkpoint | None; μ-Bench 3.57; HalluFDB 18.10 | [repo](https://github.com/NVIDIA/personaplex) · [card](https://huggingface.co/nvidia/personaplex-7b-v1) |
| NemotronLabs VoiceChat 11B (NVIDIA) | Native full-duplex with a tool-call channel | **OpenMDW-1.1** | English | 27.0% | 58.10 (board) / 55.1 (self) | Conversational Dynamics 52.9%; latency about 0.45 s (self) | Full-Duplex-Bench v3 Pass@1 33% (self); AU-Harness BFCL-v3 56.1% (self) | [card](https://huggingface.co/nvidia/NVIDIA-NemotronLabs-VoiceChat-11B) |
| Ultravox v0.7 (Fixie) | Speech in, text out; needs a TTS | MIT | Many, including Hindi, Bengali, Marathi, Tamil, Urdu | 97.00 / 91.80 (self) | 87.05–88.86 (board); 90.75 (self) | Depends on the surrounding stack; talks over the caller in 47.9% of v3 cases (hosted service) | Full-Duplex-Bench v3 Pass@1 0.410; EVA-A 0.270 | [card](https://huggingface.co/fixie-ai/ultravox-v0_7-glm-4_6) |
| Qwen3-Omni-30B-A3B (Alibaba) | Thinker–talker, speech out | Apache-2.0 | Speech input in 19 languages (Urdu yes, **Hindi not listed**); speech output in 10 | 58.7% (hosted "Flash" endpoint) | 85.50 / 88.80 | Conversational Dynamics 72.7% | Audio MultiChallenge 24.34%; Audio2Tool tier 1 92.4; MSI-Bench 34.0 | [card](https://huggingface.co/Qwen/Qwen3-Omni-30B-A3B-Instruct) |
| MiniCPM-o 4.5 (OpenBMB) | 9B omni model with a full-duplex mode | Apache-2.0 | English, Chinese | – | 71.23 ("MiniCPM-o" row) | Best open model on Duplex-MPE and ECHO | μ-Bench 19.39; HalluFDB 41.80 | [card](https://huggingface.co/openbmb/MiniCPM-o-4_5) |
| LFM2-Audio-1.5B (Liquid AI) | 1.5B interleaved speech-to-speech | **LFM Open License v1.0** (commercial use only below USD 10 million annual revenue) | English | – | 56.78 (self) | – | Audio MultiChallenge 9.29% | [card](https://huggingface.co/LiquidAI/LFM2-Audio-1.5B) |
| Step-Audio 2 mini / Step-Audio R1.1 (StepFun) | Speech-to-speech / audio reasoning model | Apache-2.0 | English, Chinese | mini 54.8 (self); R1.1 97.6% | – | – | MMAU 72.73; URO-Bench English 74.36 / 61.25 (self) | [card](https://huggingface.co/stepfun-ai/Step-Audio-2-mini) · [card](https://huggingface.co/stepfun-ai/Step-Audio-R1.1) |
| Kimi-Audio-7B-Instruct (Moonshot) | Audio LLM with speech output | MIT | English, Chinese | – | 76.91 | – | Audio MultiChallenge 10.40%; VoiceAgentBench parameter filling 57.57 English / 28.21 Indic | [card](https://huggingface.co/moonshotai/Kimi-Audio-7B-Instruct) |
| GLM-4-Voice (Zhipu) | Speech-to-speech, 9B | Code Apache-2.0; weights under **"The glm-4-voice License"** (commercial use needs registration) | Chinese, English | – | 56.48 | – | URO-Bench English basic 69.09 | [repo](https://github.com/zai-org/GLM-4-Voice) |
| Freeze-Omni | Speech-to-speech around a frozen LLM | Apache-2.0 **plus Tencent acceptable-use policy** | – | 33.4% | 55.20 | Conversational Dynamics 58.7%; turn latency 0.95 s | HumDial 43.8; μ-Bench 0.00 | [card](https://huggingface.co/VITA-MLLM/Freeze-Omni) |
| Sesame CSM-1B | Speech generator; "cannot generate text" | Code Apache-2.0; weights gated (licence not read) | English | on no board | on no board | – | – | [repo](https://github.com/SesameAILabs/csm) |
| Kyutai Unmute | Cascade wrapper (STT + any LLM + TTS) | MIT | – | no entry found | no entry found | – | – | [repo](https://github.com/kyutai-labs/unmute) |
| Apriel Voice 27B Preview (ServiceNow) | Speech in, text and tool calls out | MIT | List includes Hindi, Bengali, Tamil, Urdu, Marathi, Malayalam | 98.90 (self) | – | EVA turn-taking 86.52 (self) | τ-Voice 78.0 / 81.3 / 40.9 (own submission) | [card](https://huggingface.co/ServiceNow-AI/Apriel-Voice-27B-preview) |
| SOV-Omni-1-Mini (Salesforce) | Speech in, text and tool calls out | Apache-2.0 | English | 97.0% | – | Conversational Dynamics 47.1% | Audio MultiChallenge 59.69% ("salesforce-sov-omni-1" row) | [card](https://huggingface.co/salesforce-sovereign-intelligence/SOV-Omni-1-Mini) |
| Ming-3.0-audio-flash (Ant Group) | Audio LLM, optional speech output; 126B | MIT | Chinese, English | 99.8% | – | – | – | [card](https://huggingface.co/inclusionAI/Ming-3.0-audio-flash) |
| Fish Realtime1-Mini (Thinker + turn-taking model + TTS) | Cascade of open-weight parts, measured as a hosted endpoint | **Fish Audio Community License v1.1** (free below USD 500,000 revenue) | Thinker: English, Chinese; turn model: ten languages, no Hindi | 99.7% | – | CK-Task turn-taking 74 | τ-Voice 2.0 80.7; CK-Task Pass³ 24% | [card](https://huggingface.co/fishaudio/realtime1-mini-thinker) · [card](https://huggingface.co/fishaudio/realtime1-mini-atd) |
| Raon-SpeechChat-9B (Krafton) | Native full-duplex | **CC BY-NC 4.0** (non-commercial) | English | 57.5% | – | Conversational Dynamics 86.2% | μ-Bench 7.14 | [card](https://huggingface.co/KRAFTON/Raon-SpeechChat-9B) |
| FLM-Audio | Native full-duplex | Apache-2.0 repo; card says **"research use only"** | – | 16.0% | – | Conversational Dynamics 62.0% | μ-Bench 0.00 | [repo](https://github.com/cofe-ai/flm-audio) |
| Human-1 (Josh Talks) | Hindi full-duplex, Moshi-based | CC BY 4.0 | Hindi | – | – | IndicFDB Hindi: pause 72.06%, turn-taking 89.36% at 2.02 s | Reply rating 0.564 of 5 after interruption | [card](https://huggingface.co/JoshTalksAI/Human-1) |
| Manushya-7B | Hindi full-duplex, Moshi-based | CC BY 4.0 | Hindi | – | – | Backchannel 95.0 vs 55.0 for Human-1 (self) | "Reply quality on scripted service calls remains modest" | [card](https://huggingface.co/LingoIITGN/Manushya-7B) |

#### 5.18 Conflicts and inconsistencies between sources

- **Same model, different Big Bench Audio score.** Artificial Analysis moved the same open models by up to 10.7 points between March and December 2026 after changing its grader (Moshi 1.7 → 4.4, FLM-Audio 5.3 → 16.0, PersonaPlex 12.6 → 19.1, VoiceChat 29.2 → 27.0). [Source](https://artificialanalysis.ai/articles/nemotron-3-voicechat-leader-speech-pareto) · [Source](https://artificialanalysis.ai/speech-to-speech)
- **Artificial Analysis' "Agentic Performance" column** shows τ-Voice 1.0 values while its index uses τ-Voice 2.0 (GPT-Realtime-2.1 High: 45.7 displayed, 35.8 in the index, per the breakdown on Fish Audio's card). [Source](https://artificialanalysis.ai/speech-to-speech) · [Source](https://huggingface.co/fishaudio/realtime1-mini-thinker)
- **Paper versus released checkpoint.** PersonaPlex's Full-Duplex-Bench v1 pause take-over is 0.584 / 0.662 on the benchmark repo and 0.358 / 0.431 on the released checkpoint's card. [Source](https://github.com/DanielLin94144/Full-Duplex-Bench) · [Source](https://huggingface.co/nvidia/personaplex-7b-v1)
- **Ranking depends on the scoring rule.** Moshi is 2nd on Full-Duplex-Bench v1 by the TACT authors' ordering and 10th once timing is scored by intent. [Source](https://arxiv.org/abs/2609.27372)
- **Scripted versus real calls.** Grok Voice 3.0 is last-equal on Cekura's scripted turn test and first on its real-call test. [Source](https://benchmarks.cekura.ai/speech-to-speech/turn-real)
- **Untuned versus tuned cascades.** Cascades run with default settings sit near the bottom on turn-taking (EVA-Bench 0.28–0.58; Sierra's baseline 48.0 / 28.9 / 16.7; Full-Duplex-Bench v3 10.12 s), while vendor-tuned cascades report top-tier scores (Pine 92.0 / 78.8 / 91.2; Atoms 90.0 / 78.9 / 95.6; Baseten 73.5% self-reported; X-Live Pass@1 0.600 self-reported). The high numbers are all vendor-run. [Source](https://arxiv.org/abs/2605.13841) · [Source](https://raw.githubusercontent.com/sierra-research/tau2-bench/main/web/leaderboard/public/submissions/manifest.json) · [Source](https://www.baseten.co/blog/introducing-the-baseten-voice-agent-stack)
- **The caller simulator changes τ-Voice scores** by 4.5–8.8 points for the same agent (5.7), so entries with different simulators are not comparable. [Source](https://raw.githubusercontent.com/sierra-research/tau2-bench/main/web/leaderboard/public/submissions/manifest.json)
- **Ultravox on aiewf.** Ultravox reports 97.7% on its own run; it has no row in the Pipecat team's table. [Source](https://www.ultravox.ai/blog/why-speech-to-speech-is-the-future-for-ai-voice-agents-unpacking-the-aiewf-eval) · [Source](https://github.com/kwindla/aiewf-eval)
- **EVA-Bench is no longer neutral for one model.** ServiceNow authors the benchmark and scores its own Apriel Voice on it. [Source](https://arxiv.org/abs/2610.40738)
- **Licence statements disagree.** Full-Duplex-Bench's repository `LICENSE` is CC BY-NC 4.0 while its dataset README states MIT; FLM-Audio's repository is Apache-2.0 while its model card says research use only. [Source](https://github.com/DanielLin94144/Full-Duplex-Bench) · [Source](https://github.com/cofe-ai/flm-audio)
- **MMAU.** The official board gives Step-Audio 2 77.58 and Kimi-Audio 68.20; StepFun's table gives 78.0 and 69.6. [Source](https://sakshi113.github.io/mmau_homepage/) · [Source](https://github.com/stepfun-ai/Step-Audio2)

### Inferences

- "Open speech-to-speech" covers three different things, and the benchmarks separate them. Native full-duplex open models (Moshi, PersonaPlex, VoiceChat, FLM-Audio) are fast and conversational but score 4–27% on reasoning, 0–4% on multi-user tasks, and have a mean non-hallucination rate of 21% against 54% for hosted systems. Open "speech-in, text-out" models (Ultravox, Apriel Voice, SOV-Omni, Fish Thinker) reach hosted-level reasoning but are architecturally a two-stage cascade that still needs a turn detector and a TTS. Open cascades reach the same reasoning scores through the LLM.
- For tool use and multi-turn tasks, the only open systems with competitive numbers are cascades or two-stage systems; the one native full-duplex open model with tool calling (VoiceChat) reports 33% Pass@1 on its own run.
- The cascade's measured weakness is not accuracy but timing: short-utterance timeouts, 3–5 s replies on tool turns and talking over pauses. Every high cascade score comes from a system whose owner tuned turn detection and latency, which points to the front end of sections 1–3 as the place where engineering effort pays.
- Robustness to accents and noise favours speech-to-speech on EVA-Bench, and the mechanism is ASR entity errors (r = 0.93), so for Indian accents and languages the choice of recogniser matters more than the choice of architecture; VoiceAgentBench's IndicConformer result supports this.
- For Hindi specifically, hosted speech-to-speech systems complete tasks at near-English rates but fail speech-quality checks in most calls, and the two open Hindi full-duplex models are research-grade; nothing in the evidence supports an open speech-to-speech model for Hindi production use.

### Gaps

- "Open-weight" labels and licences in the Artificial Analysis table are my mapping from model cards; the other rows were assumed hosted and not checked one by one.
- No independent party has run a tuned, fully open, self-hosted cascade on Artificial Analysis, τ-Voice, Cekura or IndicFDB; the best cascade numbers are vendor-run and the independent ones use default settings.
- IndicFDB's data was not released when read, it tests no cascade, and eight of its ten languages have hosted rows only. Cekura's Hindi callers are not broken out. τ-Voice 2.0 has no open-weight or self-hosted entry.
- Licences of the Sesame CSM-1B and X-Live weights (gated) could not be read; Unmute, CSM and SD-Eval have no benchmark results to report.
- AIR-Bench has no row for any 2025–2026 model; URO-Bench and VoiceAgentBench have not been extended to 2026 models; VoiceAgentBench appears to contain a duplicated row.
- Pooled τ-Voice 2.0 quality rates and three-domain means were computed here from the published per-cell files, not printed by Sierra.
- The VoiceBench "MiniCPM-o" row's model version, and whether "salesforce-sov-omni-1" on Scale's board is the same checkpoint as SOV-Omni-1-Mini, were not confirmed.
- Research was stopped at the coordinator's request before a final search for further 2026 benchmarks; the list in 5.1 may be incomplete, and the per-model VoiceBench cells in 5.17 were not re-checked against the 5.10 table after drafting.

## 6. From all of this: which open VAD, which open turn detector and (if any) which open noise suppressor should a self-hosted cascaded stack use, for English and for Hindi/Indic; and what does the benchmark evidence say about cascaded versus speech-to-speech for production today?

### Takeaway

Use Silero VAD v6 (MIT) and Pipecat Smart Turn v3.2 (BSD-2) with a tuned silence fallback, fine-tune the turn model on your own Hindi/Indic call audio, and put no noise suppressor in front of the recogniser. The benchmarks support a cascade (or an open speech-in/text-out model plus TTS) for production today: open full-duplex speech-to-speech models fail on reasoning, tools and hallucination, while the cascade's deficit — turn-taking and latency at default settings — is the part this front end is there to fix.

### Cited Findings

#### 6.1 Recommended open front end

| Layer | English | Hindi / Indic | Evidence | Avoid / flag |
|---|---|---|---|---|
| Voice activity detection | Silero VAD v6.x (MIT, about 260K parameters) | Same; no per-language Indic VAD benchmark exists, so validate on your own audio | Silero's own quality tables (vendor); the independent vadonnx ranking puts pyannote and MarbleNet above Silero and TEN VAD below it. [Silero](https://github.com/snakers4/silero-vad/wiki/Quality-Metrics) · [vadonnx](https://github.com/TigreGotico/vadonnx/blob/dev/benchmark/results/REPORT.md) | TEN VAD: "Apache 2.0 with additional conditions" (section 1). Alternates with clean licences: FireRedVAD and SAVA (both Apache-2.0) |
| Turn detection | Pipecat Smart Turn v3.2 (BSD-2) plus a VAD silence fallback | Smart Turn v3.2 fine-tuned on in-domain audio; test ISSEN-EOT and SAVA (both Apache-2.0) against it | Own test set: Hindi 90.11% (CPU) / 92.76% (GPU), Marathi 82.43 / 88.11, Bengali 83.80 / 85.10. LiveKit's eot-bench, Hindi latency at a 5% false cut-off budget: ISSEN-EOT 577 ms, SAVA 605, Smart Turn 639, VAD baseline 700. English false cut-offs at 300 ms: Smart Turn 46.8%, VAD baseline 79.3%. [Smart Turn](https://huggingface.co/pipecat-ai/smart-turn-v3/blob/main/benchmarks/smart-turn-v3.2-cpu.md) · [eot-bench](https://github.com/livekit/eot-bench/blob/main/output/livekit__eot-bench-data__validation__min_silence_100ms/language_comparison/report.md) | LiveKit Turn Detector (best on eot-bench: 13.4% English, 342 ms Hindi) is under the **LiveKit Model License**; TEN Turn Detection has **additional restrictions**. [TEN licence](https://raw.githubusercontent.com/TEN-framework/ten-turn-detection/main/LICENSE) |
| Fine-tuning for Indic | – | Required for languages at the edge of the training set | TamilEOT: Smart Turn zero-shot 70.30% → 83.71% (8.7 MB model, +13.4 points) and 86.13% (21 MB model, +15.8 points); BanglaTurn zero-shot 69.28%. [TamilEOT](https://arxiv.org/abs/2609.05631) · [BanglaTurn](https://arxiv.org/html/2609.29371v1) | – |
| Interruption and backchannels | Minimum-words rule, or Pipecat's backchannel detector (BSD-2) | Minimum-words rule on the STT stream; the backchannel detector is English only | Krisp's test: VAD-only interruption 66.3% false positives, minimum-words 3.6% at 1.528 s delay (vendor-run). Backchannel detector 82.9 / 81.2% on its card. [Krisp](https://krisp.ai/blog/voice-ai-turn-taking-interruption-prediction/) · [Card](https://huggingface.co/pipecat-ai/backchannel-detector) | VAD-only barge-in |
| Noise suppression | None before STT; if needed, a light model (GTCRN, MIT) only on the VAD / turn-detection branch | Same; the only Hindi test (DTLN, 15 sentences) made recognition worse | Anecho and two other tests: open denoisers raise ASR error on most conditions (section 4). Pipecat ships an RNNoise filter (BSD-3-Clause per the companion licence audit) and three proprietary ones. [Pipecat filters](https://github.com/pipecat-ai/pipecat/tree/main/src/pipecat/audio/filters) | Feeding denoised audio to the recogniser by default |
| Echo cancellation | Transport-level (WebRTC) | Same | No public benchmark of open echo cancellers in a voice-agent loop was found (section 4) | – |

#### 6.2 Cascaded versus speech-to-speech: the evidence in one table

| Question | Open native full-duplex | Open cascade or speech-in/text-out + TTS | Hosted speech-to-speech | Section |
|---|---|---|---|---|
| Reasoning (Big Bench Audio) | 4.4–27.0% | 98.2% (Parakeet + Gemma 4-26B, vendor-run); 97.0–99.8% for speech-in models | 96.9–99.5% for the ten top-index rows | 5.2 |
| Tool-calling tasks (τ-Voice, English) | No entry | Apriel Voice 78.0 / 81.3 / 40.9 (own submission); default hosted-parts cascade 48.0 / 28.9 / 16.7; vendor-tuned cascades up to 92.0 / 78.8 / 91.2 | Up to 94.0 / 83.3 / 95.6 | 5.7 |
| Accuracy on enterprise calls (EVA-A pass@1) | No entry | 0.403 for the fully open Parakeet + Gemma-4-31B + Kokoro; best cascade 0.504 | 0.163–0.467 | 5.8 |
| Turn-taking experience (EVA turn-taking) | No entry | 0.28–0.58 with default Pipecat settings | 0.82–0.83 | 5.8 |
| Response speed (EVA, all turns) | No entry | 2.25–4.83 s | 1.48–2.29 s | 5.8 |
| Pause handling (Full-Duplex-Bench v1 take-over, lower is better) | 0.36–0.99 | 0.277 / 0.574 with Smart Turn; 0.58 / 0.82 with VAD only (NVIDIA blueprint) | 0.007–0.255 | 5.3 |
| Hallucination (HalluFDB non-hallucination rate) | 9.0–29.8% | Not tested | 43.8–61.2% | 5.15 |
| Hindi | Human-1 and Manushya only; reply rating 0.564 of 5 | Not tested on IndicFDB or τ-Voice 2.0 | Tasks 73.3–90.7%; speech-quality pass 10.0–42.3% | 5.6, 5.7 |
| Indic tool calling (VoiceAgentBench parameter filling) | – | Cascades 35.28–39.21; better with IndicConformer than Whisper | Not tested (open speech LLMs 0.29–28.21) | 5.12 |

Sources for each row are in the sections named in the last column.

#### 6.3 Licence flags

- Clean for commercial self-hosting: Silero VAD (MIT), Smart Turn and the Pipecat backchannel detector (BSD-2), FireRedVAD, SAVA and ISSEN-EOT (Apache-2.0), GTCRN (MIT), RNNoise (BSD-3-Clause, per the companion audit), Ultravox and Apriel Voice (MIT), Moshi and Human-1 (CC BY 4.0), Qwen3-Omni, MiniCPM-o and Step-Audio 2 mini (Apache-2.0). Sources in sections 1–5.
- Restricted, to be flagged: LiveKit Turn Detector (LiveKit Model License); TEN VAD and TEN Turn Detection (additional non-compete conditions); PersonaPlex weights (NVIDIA Open Model License); NemotronLabs VoiceChat (OpenMDW-1.1); LFM2-Audio (revenue cap of USD 10 million); Fish Realtime1-Mini models (revenue cap of USD 500,000, hosting needs a separate licence); Raon-SpeechChat (non-commercial); GLM-4-Voice weights; Freeze-Omni (acceptable-use policy); FLM-Audio (research use per its card); VoiceAgentBench data (Krutrim Community License). Sources in 5.17 and sections 1–2.

### Inferences

- The recommended front end is a default plus a measurement plan, not a benchmark winner: Smart Turn is chosen because it is the only turn model with a permissive licence, open training code and data and native Pipecat support, while independent boards place it mid-to-low among learned models. Budget for fine-tuning and for an A/B against ISSEN-EOT and SAVA on real Hindi calls.
- The largest production risks shown by the benchmarks are, in order: cutting callers off or timing out on short utterances, slow tool-call turns, and ASR errors on names and numbers under accent or noise. All three are cascade-engineering problems rather than model-availability problems.
- A speech-in/text-out open model (Ultravox, Apriel Voice) is the realistic way to capture some speech-to-speech robustness without giving up tools and open licences, but its evidence is vendor-run and Apriel Voice was served on four H100 GPUs in its report.
- Native open full-duplex models should be treated as research options for English and not yet as candidates for Hindi.

### Gaps

- No benchmark evaluates the recommended combination (Silero + Smart Turn + open ASR/LLM/TTS) end to end in Hindi or any Indic language; EVA-Bench covers it in English only, with default settings.
- No per-language VAD benchmark for Indic languages, and no noise-suppressor test in front of an Indic recogniser beyond one 15-sentence Hindi experiment.
- Open echo cancellers have no public voice-agent benchmark.
- ISSEN-EOT needs a GPU and SAVA's Hindi result is one board's; neither has an independent Indic telephone test.
- RNNoise's licence was not re-read in this pass (taken from the companion audit notes).
