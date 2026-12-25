# ASR benchmarks and leaderboards relevant to a real-time voice agent: results for open-source / open-weight models (snapshot 25 December 2026)

Reading notes. Every snapshot below was fetched on 25 December 2026 (UTC) unless a different date is given; each benchmark carries its own version or "last updated" stamp. WER/CER are percentages, lower is better; RTFx and "speed factor" are multiples of real time, higher is better. "Open" means the weights can be downloaded; the licence shown is the one stated by the cited source. "Independent" means the operator does not sell a competing speech-to-text product; "vendor-run" means it does. The large tables were generated directly from the data files each site serves (leaderboard API responses, CSV/JSON payloads, README tables), not retyped. Indic-language rows appear only where a general multilingual benchmark includes them.

## 1. Hugging Face Open ASR Leaderboard: current standings on all tracks, and the Qwen3-ASR 1.7B "5.40% versus 6.14%" conflict

### Takeaway

On the live board (v1.21.0, 23 December 2026) the best single open model on English short-form is Cohere Transcribe 2.0 (Apache-2.0) at 4.97% average WER and RTFx 8,718, 0.5 points behind the best proprietary entry (4.47%); the best streaming-native open model, NVIDIA Nemotron Speech Streaming EN 0.6B, sits at 7.47% and the multilingual streaming Nemotron 3.5 at 11.09%. The two Qwen3-ASR 1.7B figures are both real: 5.40% was the 11-set average shown from 9 to 28 October 2026, and 6.15–6.16% is the same per-dataset result averaged over the 9-set composition used since 2 November 2026, when LibriSpeech left the default average; no board version shows 6.14.

### Cited Findings

#### Benchmark record

| Field | Value |
|---|---|
| Name | Open ASR Leaderboard (Space `hf-audio/open_asr_leaderboard`) |
| Operator | Hugging Face audio team with partner contributors; Hugging Face does not sell its own STT model, and the Krisp tracker classes this board as independent. Model owners (including API vendors) can submit their own systems, and several test sets come from other benchmark operators (Artificial Analysis cleaned sets, Voice Arena Monsoon) |
| Version read | v1.21.0, dated 23 December 2026; fetched 25 December 2026 through the Space's Gradio API |
| Tracks | English short-form (91 systems), long-form (19), multilingual (83; 15 languages plus English), private-data views |
| Metric | WER after a Whisper-style normaliser; CER for Chinese and Korean; Hindi scored with OI-WER on Voice Arena Monsoon; RTFx = audio seconds ÷ compute seconds, offline batch decoding |
| Streaming or offline | Offline. Streaming models are decoded offline in their streaming configuration; no latency metric |
| Open? | Harness: github.com/huggingface/open_asr_leaderboard, Apache-2.0. Public test sets on the Hub; two private English sets (scripted, conversational) and a private Hindi set are not downloadable |

- Operator, tracks, version stamp and the composition of the default English average (macro-average over nine sets: AMI-Cleaned, Earnings22-Cleaned-AA-chunked, Gigaspeech-Cleaned, SPGISpeech, URGENT24, Voice Arena Monsoon en-IN, Voxpopuli-AA-Cleaned, Private scripted, Private conversational) — [Source](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard)
- The Krisp real-time STT tracker (updated 21 December 2026) lists the Hugging Face board among the independent benchmarks — [Source](https://voice-ai-newsletter.krisp.ai/p/real-time-speech-to-text-tracker)
- Harness licence (Apache-2.0), per-family `run_eval.py` scripts, pinned evaluation images `cr.hf.co/hf-audio/open-asr-leaderboard-<family>:<tag>`, `scripts/rescore_all.py`, and RTFx measured on Hugging Face Jobs `h200` hardware — [Source](https://github.com/huggingface/open_asr_leaderboard)
- How to run it yourself: launch a family script on HF Jobs, for example `RESULTS_BUCKET=<bucket> HF_TOKEN=hf_... bash transformers/submit_jobs_qwen3asr.sh`. Published job costs: Parakeet TDT 0.6B v3 English about $2.97 and 28 minutes, multilingual $2.09 and 7 minutes, long-form $11.42 and 11 minutes; Qwen3-ASR-1.7B English about $4.98 and 31 minutes — [Source](https://github.com/huggingface/open_asr_leaderboard)
- Public datasets used: `hf-audio/open-asr-leaderboard`, `hf-audio/asr-leaderboard-longform`, `hf-audio/open-asr-leaderboard-multilingual-datasets`, `bezzam/coraal`, `ArtificialAnalysis/Earnings22-Cleaned-AA-chunked`, `ArtificialAnalysis/VoxPopuli-Cleaned-AA`, `VoiceArena/Monsoon_en_IN_test`, `VoiceArena/Monsoon_hi_test`, `besimple-ai/voice-code-bench`, `urgent-challenge/urgent2024_official`. Test-set durations: AMI 9 h, Earnings22-AA-chunked 1.9 h, GigaSpeech 40 h, SPGISpeech 100 h, URGENT24 1.92 h, Monsoon en-IN 5.62 h, VoiceCodeBench 5.59 h, Voxpopuli-AA 2 h — [Source](https://github.com/huggingface/open_asr_leaderboard)
- Method paper for the board (reproducible multilingual and long-form evaluation) — [Source](https://arxiv.org/abs/2510.06961)
- Changelog entries that change what "average WER" means: 20 May 2026 Tedlium removed; 24 June versioning, H200 hardware and a new normaliser; 7 July cleaned AMI/Gigaspeech/Voxpopuli-AA; 24 July private data added to the average; 31 July older models removed; 9 October URGENT24 added; 2 November LibriSpeech removed from the default average; 26 November VoiceCodeBench added (not in the average); 9, 15 and 22 December model removals; 23 December Turkish, Polish, Nepali and Korean added to the multilingual track — [Source](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard)

#### English short-form, v1.21.0 (23 December 2026): all 91 systems

Source for every row: [Source](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard). "Weights" and "Licence" are the board's own flags and licence column. RTFx is blank for API systems. Rows tagged `fast-gpu-asr` are the same weights run through a faster inference engine.

| # | Model | Weights | Licence (board column) | Size (B) | Langs | Avg WER | RTFx | AMI-Cl. | E22-AA | Giga-Cl. | SPGI | URGENT24 | Monsoon en-IN | VoxPop-AA | Priv. scripted | Priv. conv. |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | yoob/yoob-asr-pro-v1 | proprietary | Proprietary | – | 39 | 4.47 | – | 4.93 | 3.1 | 6.36 | 1.62 | 5.89 | 2.41 | 1.42 | 2.56 | 11.98 |
| 2 | AISpeech/aispeech-ASR-pro-1212-hf | open (ensemble) | apache-2.0-and-cc-by-4.0-and-mit-and-nsclv1 | 20.39 | 1 | 4.7 | 83.23 | 6.04 | 3.98 | 6.64 | 1.52 | 6.29 | 2.73 | 1.3 | 2.38 | 11.41 |
| 3 | kiefer/sophea-asr-k2 | proprietary (ensemble) | Proprietary | – | 1 | 4.8 | – | 6.01 | 4.08 | 6.64 | 1.59 | 6.61 | 2.79 | 1.37 | 2.49 | 11.64 |
| 4 | oruk/oruk-flagship | proprietary (ensemble) | Proprietary | – | 1 | 4.86 | – | 6.09 | 4.21 | 6.69 | 1.54 | 7.04 | 2.71 | 1.44 | 2.37 | 11.63 |
| 5 | zoom/scribe_v2.1_pro | proprietary | Proprietary | – | 9 | 4.87 | – | 5.96 | 3.8 | 7.19 | 1.39 | 6.63 | 2.78 | 1.58 | 2.87 | 11.67 |
| 6 | SperoAI/odesa-1-pro | open (ensemble) | cc-by-nc-4.0 | 99.83 | 36 | 4.96 | 46.02 | 6.5 | 4.46 | 6.8 | 1.72 | 7.39 | 2.75 | 1.18 | 2.25 | 11.62 |
| 7 | CohereLabs/cohere-transcribe-2.0 | open | apache-2.0 | 2.15 | 14 | 4.97 | 8717.57 | 6.52 | 4.27 | 7.11 | 1.98 | 6.77 | 2.75 | 1.34 | 2.38 | 11.61 |
| 8 | milk-labs/one-percent_cohere-transcribe-2.0 | open | apache-2.0 | 2.15 | 1 | 4.98 | 938.63 | 6.49 | 4.18 | 7.11 | 2.0 | 6.89 | 2.76 | 1.33 | 2.36 | 11.67 |
| 9 | ishiki-labs/ishiki-asr-1.0 | open (ensemble) | cc-by-4.0 | 13.31 | 1 | 5.02 | 281.09 | 6.11 | 4.36 | 6.67 | 1.55 | 8.0 | 2.79 | 1.45 | 2.47 | 11.75 |
| 10 | eesi-ai/nur-v1 | proprietary | Proprietary | – | 100 | 5.07 | – | 6.49 | 4.54 | 6.83 | 1.93 | 7.2 | 2.76 | 1.81 | 2.56 | 11.55 |
| 11 | OtterAI/speech-v3.1 | proprietary (dictation) | Proprietary | – | 1 | 5.21 | – | 6.31 | 4.35 | 7.02 | 1.54 | 8.24 | 2.97 | 1.55 | 3.08 | 11.79 |
| 12 | AISpeech/aispeech-ASR-1206-hf | open | apache-2.0 | 2.04 | 1 | 5.3 | 296.53 | 6.43 | 5.16 | 6.65 | 1.67 | 8.34 | 3.16 | 1.76 | 2.67 | 11.83 |
| 13 | p99lab/audrey-1 | proprietary | Proprietary | – | 1 | 5.37 | – | 6.31 | 5.08 | 6.88 | 1.87 | 8.74 | 3.27 | 1.47 | 2.7 | 12.01 |
| 14 | Sonaflow/bessel-consensus3-r1 | proprietary | Proprietary | – | 1 | 5.4 | – | 8.19 | 4.85 | 7.1 | 2.35 | 7.28 | 2.61 | 1.79 | 2.25 | 12.14 |
| 15 | assemblyai/assemblyai-stt-3-7 | proprietary | Proprietary | – | 1 | 5.41 | – | 6.65 | 4.94 | 7.14 | 1.97 | 8.46 | 3.2 | 1.43 | 2.99 | 11.89 |
| 16 | Banafo/KrokoMusci | open (ensemble) | kroko-community-model-license-2.1 | 2.19 | 1 | 5.49 | 1717.06 | 6.54 | 5.32 | 6.64 | 1.87 | 9.39 | 3.22 | 1.59 | 2.82 | 12.05 |
| 17 | microsoft/azure-speech-09-2026 | proprietary | Proprietary | – | 50 | 5.5 | – | 6.7 | 4.52 | 7.18 | 1.9 | 9.26 | 3.18 | 1.36 | 2.17 | 13.21 |
| 18 | oruk/oruk-fourier-2b | open | cc-by-nc-4.0 | 2.04 | 1 | 5.52 | 254.07 | 6.73 | 5.61 | 6.5 | 1.87 | 9.03 | 3.42 | 1.46 | 2.84 | 12.19 |
| 19 | SperoAI/odesa-1-mini | open | apache-2.0 | 2.04 | 1 | 5.53 | 928.94 | 6.6 | 5.59 | 6.51 | 1.86 | 9.36 | 3.35 | 1.48 | 2.81 | 12.25 |
| 20 | modulate/velma-2-stt-batch | proprietary | Proprietary | – | 99 | 5.57 | – | 6.58 | 4.72 | 7.06 | 2.73 | 8.47 | 2.94 | 3.07 | 2.5 | 12.02 |
| 21 | TheStageAI/thewhisper-large-v3-turbo | open | cc-by-4.0 | 0.8 | 39 | 5.65 | 1210.76 | 7.01 | 5.09 | 7.37 | 1.66 | 8.62 | 3.31 | 1.66 | 3.79 | 12.31 |
| 22 | milk-labs/skim-0.5_cohere-transcribe-2.0-nano | open | apache-2.0 | 0.46 | 1 | 5.67 | 1089.08 | 7.86 | 5.07 | 7.31 | 2.2 | 8.57 | 2.94 | 1.6 | 3.08 | 12.37 |
| 23 | opusclip/steno-v1-preview | proprietary | Proprietary | – | 1 | 5.67 | – | 6.55 | 5.61 | 7.1 | 1.66 | 8.85 | 3.36 | 2.52 | 2.8 | 12.61 |
| 24 | Musci-research/Musci-ASR-qwen-1019-hf | open | apache-2.0 | 2.04 | 52 | 5.7 | 774.69 | 6.53 | 5.83 | 6.41 | 1.86 | 10.49 | 3.44 | 1.47 | 2.96 | 12.32 |
| 25 | CohereLabs/cohere-transcribe-2.0-nano | open | apache-2.0 | 0.46 | 14 | 5.77 | 20471.62 | 7.7 | 5.05 | 7.33 | 2.18 | 9.82 | 2.85 | 1.6 | 3.1 | 12.26 |
| 26 | SperoAI/odesa-1-fast | open | apache-2.0 | 26.6 | 1 | 5.83 | 597.38 | 8.29 | 5.09 | 7.05 | 2.2 | 10.39 | 2.86 | 1.44 | 2.87 | 12.28 |
| 27 | qvac/TranscribePsy2-0.6B | open | apache-2.0 | 0.63 | 25 | 5.88 | 5078.92 | 7.84 | 5.19 | 7.39 | 2.09 | 9.52 | 3.47 | 1.53 | 3.37 | 12.53 |
| 28 | mistral/voxtral-small-transcribe-3 | proprietary | Proprietary | – | 53 | 5.89 | – | 7.93 | 4.55 | 7.36 | 2.81 | 9.83 | 3.33 | 1.38 | 3.04 | 12.78 |
| 29 | OpenWhispr/ribbon-1 | open (dictation) | agpl-3.0 | 0.63 | 25 | 5.92 | 3979.48 | 7.64 | 5.49 | 7.36 | 2.26 | 9.18 | 3.48 | 1.82 | 3.45 | 12.57 |
| 30 | mistral/voxtral-mini-transcribe-3 | proprietary | Proprietary | – | 53 | 5.93 | – | 7.88 | 4.34 | 7.42 | 2.81 | 10.02 | 3.33 | 1.34 | 3.18 | 13.02 |
| 31 | elevenlabs/scribe_v2 | proprietary | Proprietary | – | 90 | 5.93 | – | 8.2 | 4.8 | 7.64 | 3.02 | 9.2 | 3.32 | 1.41 | 3.03 | 12.77 |
| 32 | reson8/rumble-2 | proprietary | Proprietary | – | 50 | 5.95 | – | 8.74 | 5.38 | 7.22 | 2.73 | 8.98 | 3.09 | 2.27 | 2.82 | 12.3 |
| 33 | salesforce-sovereign-intelligence/SOV-Transcribe-1 | open | apache-2.0 | 26.6 | 7 | 5.96 | 600.92 | 8.17 | 5.4 | 7.16 | 2.4 | 10.54 | 2.95 | 1.46 | 3.24 | 12.3 |
| 34 | HojoAI/Hojo-ASR-V1.5 | open | apache-2.0 | 4.79 | 4 | 5.97 | 643.26 | 7.26 | 5.9 | 7.34 | 1.7 | 9.93 | 3.46 | 2.01 | 3.07 | 13.09 |
| 35 | gabsy/gabsy-ear | proprietary (dictation) | Proprietary | 0.63 | 1 | 5.98 | – | 7.5 | 5.42 | 7.33 | 2.27 | 9.93 | 3.47 | 1.62 | 3.62 | 12.69 |
| 36 | qvac/TranscribePsy2-0.6B (fast-gpu-asr) | open | apache-2.0 | 0.63 | 25 | 6.01 | 17519.11 | 7.83 | 5.23 | 7.38 | 3.36 | 9.46 | 3.46 | 1.55 | 3.39 | 12.46 |
| 37 | FluidVoice-Labs/fluid-speech-pro | open (dictation) | cc-by-4.0 | 0.63 | 25 | 6.06 | 3690.47 | 7.55 | 5.42 | 7.51 | 2.31 | 9.83 | 3.71 | 1.7 | 3.67 | 12.8 |
| 38 | nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B-FP8 | open | OpenMDW-1.1 | 33.69 | 40 | 6.12 | 417.56 | 8.05 | 5.18 | 7.21 | 1.9 | 10.85 | 3.68 | 1.77 | 3.58 | 12.89 |
| 39 | nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B | open | OpenMDW-1.1 | 33.69 | 40 | 6.13 | 472.62 | 7.78 | 5.25 | 7.18 | 1.91 | 10.94 | 3.63 | 1.89 | 3.58 | 13.01 |
| 40 | Qwen/Qwen3-ASR-1.7B-hf | open | apache-2.0 | 2.04 | 52 | 6.15 | 835.62 | 8.31 | 5.84 | 7.22 | 2.57 | 9.93 | 3.5 | 2.85 | 2.87 | 12.29 |
| 41 | omi-health/omi-medical-2 | proprietary | Proprietary | – | 8 | 6.24 | – | 8.39 | 5.75 | 7.95 | 2.93 | 9.7 | 3.62 | 2.08 | 3.03 | 12.68 |
| 42 | moondream/parakeet-ultra | open | cc-by-4.0 | 0.63 | 25 | 6.56 | 1198.43 | 8.42 | 5.77 | 7.64 | 3.34 | 10.23 | 3.87 | 3.1 | 3.62 | 13.03 |
| 43 | smallestai/pulse | proprietary | Proprietary | – | 38 | 6.57 | – | 9.11 | 4.74 | 8.18 | 1.91 | 10.44 | 3.52 | 3.85 | 3.59 | 13.76 |
| 44 | Banafo/Kroko-ASR-XL-EN-Offline (fast-gpu-asr) | open | kroko-community-model-license-2.1 | 0.15 | 1 | 6.59 | 27988.46 | 7.68 | 6.51 | 7.61 | 2.99 | 10.58 | 4.08 | 2.41 | 3.91 | 13.52 |
| 45 | gemini/gemini-transcribe-1 | proprietary | Proprietary | – | 1 | 6.59 | – | 9.19 | 5.71 | 7.49 | 3.0 | 12.63 | 3.3 | 1.43 | 3.67 | 12.86 |
| 46 | Reson8/Rumble-2-Flash | open | apache-2.0 | 0.51 | 1 | 6.6 | 6338.31 | 9.24 | 6.45 | 7.56 | 3.08 | 10.25 | 3.56 | 2.43 | 3.71 | 13.14 |
| 47 | ibm-granite/granite-speech-5.0-2b | open | apache-2.0 | 2.31 | 6 | 6.68 | 548.43 | 6.96 | 6.22 | 8.14 | 3.36 | 10.22 | 3.94 | 3.52 | 3.16 | 14.56 |
| 48 | Edge0/ARK-ASR-0.6B | open | apache-2.0 | 1.15 | 19 | 6.75 | 664.56 | 8.61 | 6.75 | 7.37 | 2.63 | 12.49 | 3.43 | 2.76 | 3.68 | 13.06 |
| 49 | openai/gpt-transcribe | proprietary | Proprietary | – | 1 | 6.8 | – | 8.95 | 6.61 | 7.76 | 2.23 | 12.86 | 3.63 | 2.65 | 3.24 | 13.28 |
| 50 | sprag/symphony | proprietary | Proprietary | – | 19 | 6.85 | – | 9.02 | 6.01 | 7.52 | 2.21 | 12.65 | 3.55 | 3.33 | 4.0 | 13.38 |
| 51 | gladia/solaria-3 | proprietary | Proprietary | – | 5 | 6.86 | – | 9.89 | 5.94 | 7.32 | 2.68 | 13.73 | 3.7 | 2.76 | 3.12 | 12.57 |
| 52 | speechmatics/melia-1 | proprietary | Proprietary | – | 1 | 6.86 | – | 9.45 | 7.09 | 7.74 | 2.44 | 10.99 | 4.06 | 2.44 | 3.96 | 13.54 |
| 53 | OpenMOSS-Team/MOSS-Transcribe-Diarize | open | apache-2.0 | 0.91 | 50 | 6.91 | 387.46 | 8.33 | 6.09 | 7.69 | 1.7 | 12.74 | 3.87 | 3.6 | 4.69 | 13.52 |
| 54 | nvidia/parakeet-tdt-0.6b-v2 (fast-gpu-asr) | open | cc-by-4.0 | 0.6 | 1 | 6.91 | 17254.19 | 9.03 | 6.84 | 8.16 | 1.87 | 11.64 | 3.72 | 3.85 | 3.48 | 13.62 |
| 55 | nvidia/parakeet-tdt-0.6b-v2 | open | cc-by-4.0 | 0.6 | 1 | 6.93 | 6148.32 | 9.09 | 6.76 | 8.15 | 1.94 | 11.42 | 3.89 | 3.78 | 3.63 | 13.7 |
| 56 | nvidia/parakeet-tdt-0.6b-v3 (fast-gpu-asr) | open | cc-by-4.0 | 0.6 | 26 | 6.95 | 14319.58 | 9.01 | 5.81 | 7.75 | 3.56 | 11.5 | 3.96 | 3.04 | 4.54 | 13.4 |
| 57 | ibm-granite/granite-speech-5.0-470m-turboctc-nc | open | cc-by-nc-sa-4.0 | 0.47 | 1 | 6.98 | 21082.03 | 7.31 | 8.23 | 8.37 | 1.75 | 10.22 | 4.3 | 4.67 | 3.81 | 14.14 |
| 58 | meta/muse-voice-transcribe | proprietary | Proprietary | – | 25 | 7.0 | – | 9.2 | 6.01 | 7.75 | 3.21 | 13.03 | 4.16 | 2.02 | 4.52 | 13.07 |
| 59 | ibm-granite/granite-speech-4.1-2b | open | apache-2.0 | 2.0 | 6 | 7.03 | 546.84 | 7.06 | 6.69 | 8.18 | 3.47 | 11.25 | 4.12 | 4.18 | 3.16 | 15.17 |
| 60 | nvidia/parakeet-tdt-0.6b-v3 | open | cc-by-4.0 | 0.6 | 26 | 7.04 | 6321.9 | 9.42 | 5.85 | 7.99 | 3.63 | 11.52 | 4.14 | 3.05 | 4.27 | 13.53 |
| 61 | fonada/kapture-v3 | proprietary | Proprietary | – | 11 | 7.05 | – | 7.91 | 7.31 | 7.89 | 2.46 | 12.94 | 3.61 | 2.49 | 4.26 | 14.6 |
| 62 | FermionResearch/Phonon-2.5-English | open | cc-by-4.0 | 0.6 | 1 | 7.05 | 2110.51 | 8.68 | 6.2 | 7.99 | 3.32 | 12.3 | 4.47 | 2.29 | 4.45 | 13.74 |
| 63 | Qwen/Qwen3-ASR-0.6B-hf | open | apache-2.0 | 0.78 | 52 | 7.07 | 749.52 | 9.33 | 7.83 | 7.62 | 2.74 | 11.56 | 4.23 | 2.9 | 3.92 | 13.47 |
| 64 | speechmatics/enhanced | proprietary | Proprietary | – | 1 | 7.12 | – | 9.88 | 8.02 | 7.85 | 2.82 | 10.1 | 4.52 | 2.64 | 4.45 | 13.77 |
| 65 | ibm-granite/granite-speech-4.1-2b-nar | open | apache-2.0 | 2.0 | 5 | 7.16 | 2112.58 | 6.96 | 6.67 | 8.61 | 3.23 | 11.19 | 4.24 | 4.25 | 4.21 | 15.1 |
| 66 | FermionResearch/Phonon-2.5 | open | cc-by-4.0 | 0.6 | 25 | 7.16 | 1898.26 | 9.0 | 6.74 | 8.01 | 3.3 | 11.87 | 4.3 | 2.98 | 4.45 | 13.77 |
| 67 | SpeedAudio261119/SpeedASR-v1-65M | open | apache-2.0 | 0.07 | 1 | 7.38 | 202.82 | 9.48 | 6.78 | 8.07 | 3.89 | 12.34 | 4.46 | 3.27 | 4.51 | 13.61 |
| 68 | ibm-granite/granite-speech-5.0-470m-turboctc | open | apache-2.0 | 0.47 | 1 | 7.41 | 21434.51 | 7.71 | 6.75 | 8.74 | 3.22 | 11.79 | 4.75 | 4.9 | 4.13 | 14.69 |
| 69 | ai-sage/GigaAM-Multilingual-v2 | open | mit | 0.78 | 21 | 7.44 | 3056.93 | 7.12 | 7.86 | 8.26 | 1.94 | 14.79 | 3.74 | 5.04 | 3.62 | 14.63 |
| 70 | mistralai/Voxtral-Small-24B-2507 | open | apache-2.0 | 24.0 | 8 | 7.44 | 101.46 | 13.25 | 7.07 | 8.32 | 1.84 | 12.34 | 3.49 | 2.0 | 3.22 | 15.46 |
| 71 | nvidia/nemotron-speech-streaming-en-0.6b | open | nvidia-open-model-license | 0.62 | 1 | 7.47 | 1115.95 | 8.84 | 9.45 | 7.9 | 2.69 | 12.54 | 4.44 | 2.4 | 4.79 | 14.21 |
| 72 | qvac/TranscribePsy2-250M-EU-sub | open | apache-2.0 | 0.25 | 8 | 7.85 | 5454.49 | 9.05 | 8.5 | 8.3 | 3.9 | 13.86 | 5.06 | 1.93 | 4.99 | 15.05 |
| 73 | qvac/TranscribePsy2-250M-EU-sub (fast-gpu-asr) | open | apache-2.0 | 0.25 | 8 | 7.86 | 20613.13 | 9.04 | 8.53 | 8.27 | 3.88 | 13.99 | 5.07 | 1.92 | 4.98 | 15.03 |
| 74 | soundsgoodai/Zipformer-cr-ctc-transducer-XL-290M (fast-gpu-asr, transducer_modified_beam_search) | open | cc-by-nc-4.0 | 0.29 | 1 | 8.07 | 22109.49 | 10.23 | 7.9 | 8.3 | 1.64 | 13.67 | 5.57 | 4.32 | 4.32 | 16.7 |
| 75 | Nondual-Observer/Whisper-Large-v3-DOT-Cuckoo | open | cuckoo-non-commercial-research-1.0 | 1.54 | 100 | 8.16 | 686.44 | 13.69 | 8.55 | 8.26 | 2.91 | 13.89 | 4.0 | 2.7 | 3.73 | 15.68 |
| 76 | openai/whisper-large-v3 | open | apache-2.0 | 2.0 | 99 | 8.24 | 470.74 | 13.63 | 7.99 | 8.35 | 2.71 | 13.73 | 3.95 | 4.53 | 3.6 | 15.66 |
| 77 | mistralai/Voxtral-Mini-3B-2507 | open | apache-2.0 | 5.0 | 8 | 8.32 | 179.78 | 13.57 | 7.66 | 8.7 | 2.15 | 15.66 | 4.9 | 2.22 | 3.78 | 16.24 |
| 78 | voxnexusai/VoxNexus-ASR-en-24M-v1 | open | VoxNexus ASR Community License 1.0 | 0.02 | 1 | 8.38 | 360.36 | 10.96 | 9.76 | 8.46 | 3.57 | 15.54 | 4.52 | 3.37 | 5.41 | 13.85 |
| 79 | nvidia/canary-1b-v2 | open | cc-by-4.0 | 1.0 | 25 | 8.43 | 1853.68 | 13.03 | 7.28 | 9.12 | 2.03 | 14.56 | 4.97 | 4.39 | 4.66 | 15.84 |
| 80 | OpenLLM-France/Luciole-8B-Audio-1.0 | open | apache-2.0 | 8.69 | 7 | 8.73 | 999.2 | 13.51 | 7.7 | 8.95 | 2.53 | 15.34 | 4.78 | 3.92 | 5.02 | 16.78 |
| 81 | openai/whisper-large-v3-turbo | open | mit | 0.8 | 99 | 8.75 | 808.92 | 13.88 | 8.09 | 8.47 | 2.79 | 13.69 | 4.77 | 7.02 | 4.06 | 15.95 |
| 82 | lokutor/conv-2.0 | proprietary | Proprietary | 0.47 | 9 | 9.22 | – | 9.7 | 10.54 | 9.03 | 3.98 | 15.51 | 5.96 | 4.23 | 6.98 | 17.06 |
| 83 | espnet/owsm_ctc_v4_1B | open | cc-by-4.0 | 1.0 | 75 | 9.26 | 783.3 | 11.1 | 10.31 | 9.29 | 2.31 | 16.12 | 6.66 | 4.09 | 6.41 | 17.01 |
| 84 | Trelis/streaming-transcription-1 | open | Apache-2.0 | 2.04 | 20 | 9.26 | 721.3 | 8.68 | 9.26 | 8.35 | 3.85 | 22.36 | 5.13 | 3.45 | 6.14 | 16.08 |
| 85 | voxnexusai/VoxNexus-ASR-en-24M-v1-streaming | open | VoxNexus ASR Community License 1.0 | 0.02 | 1 | 9.41 | 167.98 | 11.53 | 12.59 | 8.76 | 4.0 | 16.75 | 5.5 | 3.86 | 6.7 | 14.99 |
| 86 | hf-audio/omniasr-llm-7b-v2 | open | apache-2.0 | 7.81 | 1676 | 9.51 | 145.14 | 14.03 | 11.22 | 9.17 | 3.22 | 15.36 | 4.85 | 4.16 | 7.55 | 16.06 |
| 87 | microsoft/VibeVoice-ASR-HF | open | mit | 8.0 | 50 | 9.54 | 217.89 | 12.02 | 7.97 | 7.87 | 3.47 | 19.5 | 4.74 | 2.02 | 11.09 | 17.17 |
| 88 | mistralai/Voxtral-Mini-4B-Realtime-2602 | open | apache-2.0 | 4.0 | 13 | 9.72 | 103.48 | 13.34 | 9.31 | 8.8 | 2.23 | 17.94 | 8.86 | 2.6 | 5.76 | 18.64 |
| 89 | nvidia/nemotron-3.5-asr-streaming-0.6b | open | OpenMDW-1.1 | 0.64 | 40 | 11.09 | 1353.11 | 13.43 | 15.3 | 9.86 | 3.27 | 20.14 | 7.3 | 4.24 | 7.84 | 18.44 |
| 90 | google/gemma-4-E4B-it | open | apache-2.0 | 7.94 | 140 | 13.2 | 160.69 | 20.57 | 14.16 | 11.74 | 5.49 | 26.38 | 6.19 | 4.09 | 8.88 | 21.34 |
| 91 | TelegramMessenger/TinyASR | open | gpl-3.0 | 0.06 | 74 | 15.07 | 438.3 | 24.89 | 18.1 | 13.08 | 5.64 | 24.66 | 12.0 | 4.65 | 7.82 | 24.78 |

#### English short-form, extra columns (not part of the default average)

URGENT24-Clean, the private-set accent breakdown (US, non-US, inner-circle and outer/expanding-circle English), and VoiceCodeBench (WER and entity match, higher is better). Source for every row: [Source](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard).

| # | Model | Weights | URGENT24-Clean | Private US | Private non-US | Inner circle | Outer & expanding | VoiceCodeBench WER | VoiceCodeBench entity match ↑ |
|---|---|---|---|---|---|---|---|---|---|
| 1 | yoob/yoob-asr-pro-v1 | proprietary | 3.37 | 8.18 | 7.81 | 7.01 | 9.62 | 7.58 | 84.21 |
| 2 | AISpeech/aispeech-ASR-pro-1212-hf | open | 3.74 | 7.88 | 7.35 | 6.87 | 8.75 | 4.43 | 87.72 |
| 3 | kiefer/sophea-asr-k2 | proprietary | – | 7.96 | 7.59 | 6.94 | 9.12 | 6.08 | 83.2 |
| 4 | oruk/oruk-flagship | proprietary | – | 7.91 | 7.52 | 6.97 | 8.91 | 3.93 | 88.39 |
| 5 | zoom/scribe_v2.1_pro | proprietary | 4.34 | 8.71 | 7.44 | 7.47 | 8.67 | 7.68 | 90.82 |
| 6 | SperoAI/odesa-1-pro | open | 3.81 | 8.02 | 7.37 | 6.93 | 8.81 | 6.7 | 81.98 |
| 7 | CohereLabs/cohere-transcribe-2.0 | open | – | 8.19 | 7.36 | 7.07 | 8.71 | 6.65 | 87.79 |
| 8 | milk-labs/one-percent_cohere-transcribe-2.0 | open | 3.89 | 8.16 | 7.41 | 7.06 | 8.79 | 6.59 | 87.65 |
| 9 | ishiki-labs/ishiki-asr-1.0 | open | 3.84 | 8.0 | 7.64 | 6.97 | 9.22 | 5.44 | 79.76 |
| 10 | eesi-ai/nur-v1 | proprietary | – | 7.87 | 7.6 | 6.86 | 9.21 | 8.25 | 81.98 |
| 11 | OtterAI/speech-v3.1 | proprietary | 3.93 | 8.72 | 7.68 | 7.39 | 9.26 | 9.99 | 90.96 |
| 12 | AISpeech/aispeech-ASR-1206-hf | open | 4.09 | 7.93 | 7.88 | 6.97 | 9.57 | 3.29 | 89.95 |
| 13 | p99lab/audrey-1 | proprietary | – | 7.9 | 8.09 | 7.04 | 9.8 | 8.82 | 88.26 |
| 14 | Sonaflow/bessel-consensus3-r1 | proprietary | 3.76 | 8.64 | 7.49 | 7.31 | 8.96 | 8.99 | 61.88 |
| 15 | assemblyai/assemblyai-stt-3-7 | proprietary | – | 8.4 | 7.89 | 7.21 | 9.63 | 10.26 | 85.76 |
| 16 | Banafo/KrokoMusci | open | 4.58 | 7.89 | 8.2 | 6.98 | 10.09 | 4.14 | 85.56 |
| 17 | microsoft/azure-speech-09-2026 | proprietary | 4.34 | 8.59 | 8.42 | 7.37 | 10.48 | 7.43 | 87.79 |
| 18 | oruk/oruk-fourier-2b | open | 4.28 | 8.06 | 8.25 | 7.09 | 10.16 | 3.1 | 90.01 |
| 19 | SperoAI/odesa-1-mini | open | 4.49 | 8.04 | 8.29 | 7.22 | 9.98 | 4.1 | 89.68 |
| 20 | modulate/velma-2-stt-batch | proprietary | – | 8.19 | 7.8 | 7.05 | 9.55 | 4.86 | 87.45 |
| 21 | TheStageAI/thewhisper-large-v3-turbo | open | 4.11 | 9.11 | 8.41 | 7.85 | 10.12 | 10.76 | 83.13 |
| 22 | milk-labs/skim-0.5_cohere-transcribe-2.0-nano | open | 4.28 | 8.49 | 8.34 | 7.44 | 10.1 | 7.31 | 86.5 |
| 23 | opusclip/steno-v1-preview | proprietary | – | 8.12 | 8.56 | 7.19 | 10.59 | 8.69 | 90.08 |
| 24 | Musci-research/Musci-ASR-qwen-1019-hf | open | 4.8 | 8.01 | 8.48 | 7.14 | 10.42 | 4.07 | 89.88 |
| 25 | CohereLabs/cohere-transcribe-2.0-nano | open | – | 8.47 | 8.26 | 7.44 | 9.95 | 7.4 | 86.64 |
| 26 | SperoAI/odesa-1-fast | open | 4.31 | 8.29 | 8.22 | 7.38 | 9.8 | 5.31 | 90.22 |
| 27 | qvac/TranscribePsy2-0.6B | open | 4.21 | 8.61 | 8.6 | 7.58 | 10.44 | 6.31 | 87.31 |
| 28 | mistral/voxtral-small-transcribe-3 | proprietary | 4.27 | 8.85 | 8.46 | 7.71 | 10.2 | 7.9 | 89.47 |
| 29 | OpenWhispr/ribbon-1 | open | 4.16 | 8.65 | 8.67 | 7.54 | 10.69 | 4.7 | 88.19 |
| 30 | mistral/voxtral-mini-transcribe-3 | proprietary | – | 9.15 | 8.61 | 7.92 | 10.4 | 9.41 | 89.61 |
| 31 | elevenlabs/scribe_v2 | proprietary | 4.7 | 9.39 | 8.16 | 8.16 | 9.37 | – | – |
| 32 | reson8/rumble-2 | proprietary | 4.1 | 8.44 | 8.13 | 7.3 | 9.93 | 7.23 | 89.68 |
| 33 | salesforce-sovereign-intelligence/SOV-Transcribe-1 | open | 4.29 | 8.37 | 8.44 | 7.36 | 10.32 | 4.67 | 88.39 |
| 34 | HojoAI/Hojo-ASR-V1.5 | open | 4.13 | 8.65 | 8.87 | 7.46 | 11.19 | 6.11 | 80.16 |
| 35 | gabsy/gabsy-ear | proprietary | – | 8.52 | 8.96 | 7.63 | 10.9 | 4.32 | 86.91 |
| 36 | qvac/TranscribePsy2-0.6B (fast-gpu-asr) | open | 4.21 | 8.57 | 8.58 | 7.55 | 10.43 | 7.3 | 82.19 |
| 37 | FluidVoice-Labs/fluid-speech-pro | open | 4.56 | 8.86 | 8.9 | 7.78 | 10.88 | 8.23 | 83.87 |
| 38 | nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B-FP8 | open | 4.29 | 8.61 | 9.06 | 7.48 | 11.46 | 8.43 | 86.3 |
| 39 | nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B | open | 4.36 | 8.61 | 9.17 | 7.53 | 11.57 | 8.88 | 85.7 |
| 40 | Qwen/Qwen3-ASR-1.7B-hf | open | 4.3 | 8.25 | 8.26 | 7.11 | 10.31 | 9.1 | 86.64 |
| 41 | omi-health/omi-medical-2 | proprietary | 4.24 | 8.63 | 8.5 | 7.5 | 10.43 | 9.66 | 84.68 |
| 42 | moondream/parakeet-ultra | open | 4.81 | 8.97 | 9.01 | 7.86 | 11.03 | 8.54 | 84.41 |
| 43 | smallestai/pulse | proprietary | 4.54 | 9.45 | 9.37 | 8.11 | 11.73 | 3.95 | 86.98 |
| 44 | Banafo/Kroko-ASR-XL-EN-Offline (fast-gpu-asr) | open | 5.08 | 9.06 | 9.6 | 7.9 | 12.11 | 5.72 | 80.77 |
| 45 | gemini/gemini-transcribe-1 | proprietary | – | 9.32 | 8.69 | 8.06 | 10.46 | 9.99 | 90.22 |
| 46 | Reson8/Rumble-2-Flash | open | 4.73 | 8.87 | 9.23 | 7.75 | 11.52 | 7.4 | 85.29 |
| 47 | ibm-granite/granite-speech-5.0-2b | open | 4.72 | 9.64 | 9.7 | 8.15 | 12.43 | 8.42 | 72.94 |
| 48 | Edge0/ARK-ASR-0.6B | open | 4.63 | 8.7 | 9.22 | 7.56 | 11.69 | 6.25 | 82.66 |
| 49 | openai/gpt-transcribe | proprietary | 5.16 | 8.87 | 9.04 | 7.61 | 11.44 | 5.72 | 90.01 |
| 50 | sprag/symphony | proprietary | 5.18 | 8.79 | 9.68 | 8.08 | 11.66 | 6.22 | 90.35 |
| 51 | gladia/solaria-3 | proprietary | 4.36 | 8.42 | 8.57 | 7.28 | 10.75 | 7.93 | 84.48 |
| 52 | speechmatics/melia-1 | proprietary | – | 9.92 | 9.16 | 8.24 | 11.58 | 9.67 | 73.68 |
| 53 | OpenMOSS-Team/MOSS-Transcribe-Diarize | open | 5.16 | 9.23 | 10.02 | 8.1 | 12.68 | 7.09 | 80.7 |
| 54 | nvidia/parakeet-tdt-0.6b-v2 (fast-gpu-asr) | open | 5.49 | 9.35 | 9.23 | 8.02 | 11.53 | 7.93 | 80.16 |
| 55 | nvidia/parakeet-tdt-0.6b-v2 | open | 5.38 | 9.48 | 9.33 | 8.12 | 11.66 | 8.49 | 85.7 |
| 56 | nvidia/parakeet-tdt-0.6b-v3 (fast-gpu-asr) | open | 5.4 | 9.04 | 9.91 | 8.08 | 12.34 | 8.24 | 77.67 |
| 57 | ibm-granite/granite-speech-5.0-470m-turboctc-nc | open | 5.03 | 9.62 | 9.77 | 8.24 | 12.38 | 10.16 | 57.96 |
| 58 | meta/muse-voice-transcribe | proprietary | 5.4 | 9.06 | 9.6 | 8.1 | 11.76 | 6.14 | 78.27 |
| 59 | ibm-granite/granite-speech-4.1-2b | open | 4.95 | 9.99 | 10.04 | 8.35 | 13.03 | 6.8 | 73.75 |
| 60 | nvidia/parakeet-tdt-0.6b-v3 | open | 5.52 | 9.22 | 9.75 | 8.2 | 12.02 | 10.03 | 78.81 |
| 61 | fonada/kapture-v3 | proprietary | 5.58 | 9.66 | 10.45 | 8.49 | 13.2 | 5.92 | 84.68 |
| 62 | FermionResearch/Phonon-2.5-English | open | 5.35 | 9.2 | 10.07 | 8.22 | 12.52 | 8.66 | 82.12 |
| 63 | Qwen/Qwen3-ASR-0.6B-hf | open | 5.03 | 8.73 | 9.74 | 7.6 | 12.57 | 9.56 | 80.84 |
| 64 | speechmatics/enhanced | proprietary | – | 9.88 | 9.72 | 8.32 | 12.4 | 10.27 | 79.22 |
| 65 | ibm-granite/granite-speech-4.1-2b-nar | open | 5.23 | 10.06 | 10.64 | 8.5 | 13.92 | 10.84 | 53.78 |
| 66 | FermionResearch/Phonon-2.5 | open | 5.3 | 9.25 | 10.07 | 8.2 | 12.62 | 8.71 | 83.0 |
| 67 | SpeedAudio261119/SpeedASR-v1-65M | open | 5.55 | 9.43 | 9.87 | 8.38 | 12.12 | 6.7 | 77.46 |
| 68 | ibm-granite/granite-speech-5.0-470m-turboctc | open | 5.54 | 10.02 | 10.25 | 8.55 | 13.08 | 10.86 | 58.03 |
| 69 | ai-sage/GigaAM-Multilingual-v2 | open | 6.62 | 9.32 | 10.23 | 8.38 | 12.65 | 11.31 | 59.38 |
| 70 | mistralai/Voxtral-Small-24B-2507 | open | 5.32 | 10.23 | 10.22 | 8.49 | 13.34 | 8.69 | 88.06 |
| 71 | nvidia/nemotron-speech-streaming-en-0.6b | open | 5.46 | 9.2 | 10.71 | 8.24 | 13.64 | 7.07 | 75.57 |
| 72 | qvac/TranscribePsy2-250M-EU-sub | open | 5.67 | 10.04 | 11.13 | 8.93 | 13.98 | 5.74 | 83.74 |
| 73 | qvac/TranscribePsy2-250M-EU-sub (fast-gpu-asr) | open | 5.67 | 10.0 | 11.12 | 8.9 | 14.01 | 6.88 | 80.09 |
| 74 | soundsgoodai/Zipformer-cr-ctc-transducer-XL-290M (fast-gpu-asr, transducer_modified_beam_search) | open | 5.73 | 10.2 | 12.07 | 8.73 | 16.2 | 8.46 | 72.54 |
| 75 | Nondual-Observer/Whisper-Large-v3-DOT-Cuckoo | open | 5.89 | 10.54 | 10.57 | 8.83 | 13.67 | 8.71 | 86.5 |
| 76 | openai/whisper-large-v3 | open | 5.77 | 10.45 | 10.52 | 8.73 | 13.68 | 9.91 | 87.31 |
| 77 | mistralai/Voxtral-Mini-3B-2507 | open | 6.54 | 10.95 | 10.88 | 9.04 | 14.25 | 9.89 | 84.68 |
| 78 | voxnexusai/VoxNexus-ASR-en-24M-v1 | open | 7.59 | 9.56 | 10.61 | 8.6 | 13.17 | 8.15 | 69.3 |
| 79 | nvidia/canary-1b-v2 | open | 6.63 | 10.84 | 11.16 | 9.2 | 14.39 | 8.85 | 75.84 |
| 80 | OpenLLM-France/Luciole-8B-Audio-1.0 | open | 5.89 | 11.11 | 12.09 | 9.29 | 16.15 | 10.77 | 76.99 |
| 81 | openai/whisper-large-v3-turbo | open | 5.73 | 10.72 | 10.93 | 8.89 | 14.39 | 8.64 | 85.76 |
| 82 | lokutor/conv-2.0 | proprietary | – | 10.85 | 13.79 | 9.94 | 17.78 | 9.66 | 64.3 |
| 83 | espnet/owsm_ctc_v4_1B | open | 6.62 | 11.95 | 12.76 | 10.5 | 16.01 | 12.87 | 49.93 |
| 84 | Trelis/streaming-transcription-1 | open | 6.05 | 9.99 | 12.84 | 9.15 | 16.63 | 6.47 | 82.66 |
| 85 | voxnexusai/VoxNexus-ASR-en-24M-v1-streaming | open | 7.16 | 10.21 | 12.12 | 9.36 | 15.18 | 8.79 | 70.11 |
| 86 | hf-audio/omniasr-llm-7b-v2 | open | 5.88 | 11.36 | 13.0 | 9.65 | 17.38 | 11.77 | 65.65 |
| 87 | microsoft/VibeVoice-ASR-HF | open | 7.66 | 9.81 | 17.21 | 11.13 | 20.75 | 9.52 | 83.2 |
| 88 | mistralai/Voxtral-Mini-4B-Realtime-2602 | open | 6.55 | 11.28 | 14.15 | 9.62 | 19.43 | 8.89 | 83.67 |
| 89 | nvidia/nemotron-3.5-asr-streaming-0.6b | open | 8.07 | 11.6 | 15.17 | 10.66 | 19.73 | 12.9 | 59.78 |
| 90 | google/gemma-4-E4B-it | open | 10.14 | 15.15 | 16.47 | 13.44 | 20.61 | 13.91 | 77.73 |
| 91 | TelegramMessenger/TinyASR | open | 12.29 | 16.21 | 18.24 | 13.82 | 24.16 | 12.42 | 70.99 |

#### Long-form track (Earnings21, Earnings22, CORAAL), v1.21.0

Source for every row: [Source](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard).

| # | Model | Weights | Avg WER | RTFx | Earnings21 | Earnings22 | CORAAL |
|---|---|---|---|---|---|---|---|
| 1 | OtterAI/speech-v3.1 | proprietary | 8.19 | – | 5.98 | 8.64 | 9.95 |
| 2 | elevenlabs/scribe_v2 | proprietary | 8.45 | – | 6.19 | 9.7 | 9.47 |
| 3 | CohereLabs/cohere-transcribe-2.0 | open | 9.0 | 6622.19 | 6.38 | 9.92 | 10.7 |
| 4 | assemblyai/assemblyai-stt-3-7 | proprietary | 9.4 | – | 6.34 | 10.19 | 11.66 |
| 5 | CohereLabs/cohere-transcribe-2.0-nano | open | 9.48 | 16106.19 | 6.54 | 10.31 | 11.58 |
| 6 | SperoAI/odesa-1-pro | open | 9.59 | 13.9 | 6.86 | 9.64 | 12.28 |
| 7 | reson8/resonant-1 | proprietary | 9.74 | – | 6.73 | 10.19 | 12.3 |
| 8 | freetranscribe/parakeet-ft-v1 | open | 9.81 | 985.82 | 6.98 | 10.09 | 12.35 |
| 9 | nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B | open | 10.52 | 110.5 | 7.16 | 10.48 | 13.93 |
| 10 | TheStageAI/thewhisper-large-v3-turbo | open | 10.68 | 2601.44 | 7.21 | 10.02 | 14.8 |
| 11 | oruk/oruk-fourier-2b | open | 10.92 | 189.32 | 7.43 | 10.83 | 14.5 |
| 12 | OpenWhispr/ribbon-1 | open | 11.05 | 1456.23 | 7.75 | 10.85 | 14.54 |
| 13 | nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B-FP8 | open | 11.6 | 227.4 | 8.27 | 12.59 | 13.95 |
| 14 | openai/gpt-transcribe | proprietary | 12.1 | – | 8.67 | 12.17 | 15.47 |
| 15 | nvidia/parakeet-tdt-0.6b-v3 | open | 12.6 | 1419.11 | 9.72 | 13.61 | 14.47 |
| 16 | openai/whisper-large-v3-turbo | open | 12.82 | 373.78 | 9.28 | 12.64 | 16.54 |
| 17 | nvidia/parakeet-tdt-0.6b-v2 | open | 13.08 | 1475.91 | 10.22 | 12.69 | 16.33 |
| 18 | openai/whisper-large-v3 | open | 13.1 | 161.95 | 9.2 | 12.58 | 17.52 |
| 19 | distil-whisper/distil-large-v3.5 | open | 13.31 | 425.72 | 10.12 | 13.48 | 16.33 |

#### Multilingual track, v1.21.0: all 83 systems

Ranked by Average Rank across the languages a system covers (so wide coverage is rewarded); "Avg ER" is the mean error rate over covered languages only; `fr*` includes two French telephony sets; Hindi is OI-WER on Voice Arena Monsoon (public) and a Voice Arena private set. Source for every row: [Source](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard). Per-dataset breakdowns (FLEURS, Common Voice, MLS) are in section 6.

| # | Model | Weights | Avg rank | Avg ER | Coverage | RTFx | Size (B) | zh (CER) | de | fr* | it | es | pt | hi | nl | hy | ur | vi | tr | pl | ne | ko (CER) | en |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | gemini/gemini-transcribe-1 | proprietary | 8.31 | 5.55 | 16/16 | – | – | 3.92 | 2.6 | 12.94 | 3.06 | 2.51 | 3.14 | 8.48 | 4.14 | 5.86 | 8.35 | 4.37 | 1.82 | 3.33 | 13.84 | 3.85 | 6.59 |
| 2 | openai/gpt-transcribe | proprietary | 12.38 | 7.48 | 16/16 | – | – | 3.04 | 2.84 | 12.67 | 3.48 | 2.74 | 3.74 | 8.59 | 4.32 | 9.72 | 23.42 | 5.4 | 2.49 | 3.15 | 23.12 | 4.2 | 6.8 |
| 3 | eesi-ai/nur-v1 | proprietary | 13.31 | 11.18 | 15/16 | – | – | 2.12 | 2.07 | 8.8 | 2.59 | 2.22 | 3.15 | 8.27 | 3.28 | – | 18.8 | 12.34 | 4.37 | 3.98 | 86.34 | 4.25 | 5.07 |
| 4 | microsoft/azure-speech-09-2026 | proprietary | 13.94 | 4.66 | 14/16 | – | – | 1.89 | 1.78 | 10.59 | 2.26 | 2.17 | 2.94 | 9.14 | 2.9 | – | 12.9 | 5.3 | 1.82 | 2.28 | – | 3.75 | 5.5 |
| 5 | assemblyai/assemblyai-stt-3-7 | proprietary | 16.25 | 7.82 | 14/16 | – | – | 2.27 | 2.0 | 8.92 | 3.08 | 2.24 | 3.18 | 6.74 | 3.55 | 47.84 | 10.71 | 6.38 | 3.24 | – | – | 3.99 | 5.41 |
| 6 | yoob/yoob-asr-pro-v1 | proprietary | 16.62 | 5.31 | 14/16 | – | – | 2.16 | 2.65 | 10.18 | 2.5 | 2.34 | 3.62 | 8.96 | 4.09 | – | 17.69 | 6.42 | 2.93 | 2.44 | – | 3.87 | 4.47 |
| 7 | speechmatics/melia-1 | proprietary | 20.94 | 5.67 | 14/16 | – | – | 2.98 | 2.76 | 11.23 | 4.04 | 2.73 | 3.85 | 14.57 | 4.17 | – | 11.14 | 4.93 | 2.82 | 3.08 | – | 4.16 | 6.86 |
| 8 | openai/whisper-large-v3 | open | 24.38 | 15.76 | 16/16 | 295.59 | 2.0 | 4.78 | 4.0 | 14.2 | 4.51 | 3.35 | 4.94 | 29.86 | 4.43 | 50.14 | 19.01 | 11.68 | 3.81 | 3.82 | 81.02 | 4.34 | 8.24 |
| 9 | hf-audio/omniasr-llm-7b-v2 | open | 25.5 | 8.75 | 16/16 | 100.05 | 7.81 | 6.18 | 4.36 | 20.43 | 3.58 | 3.38 | 5.18 | 14.8 | 4.38 | 6.87 | 11.36 | 13.66 | 5.35 | 8.35 | 17.03 | 5.57 | 9.51 |
| 10 | reson8/rumble-2 | proprietary | 25.56 | 4.87 | 13/16 | – | – | 3.69 | 2.87 | 10.51 | 3.18 | 2.47 | 4.39 | 9.32 | 4.29 | – | – | 6.18 | 2.75 | 3.22 | – | 4.44 | 5.95 |
| 11 | TheStageAI/thewhisper-large-v3-turbo | open | 25.88 | 5.03 | 13/16 | 1067.62 | 0.8 | 4.27 | 3.02 | 10.34 | 3.15 | 2.85 | 3.62 | 8.96 | 4.11 | – | – | 7.65 | 3.71 | 3.59 | – | 4.53 | 5.65 |
| 12 | soniox/stt-async-v5 | proprietary | 26.88 | 5.39 | 13/16 | – | – | 3.74 | 3.61 | 11.29 | 4.18 | 3.33 | 3.96 | 8.96 | 5.19 | – | 9.7 | 6.12 | 2.71 | 3.2 | – | 4.1 | – |
| 13 | speechmatics/enhanced | proprietary | 27.56 | 6.44 | 14/16 | – | – | 3.66 | 2.78 | 11.97 | 5.42 | 2.73 | 4.97 | 16.63 | 5.23 | – | 10.99 | 3.83 | 5.04 | 4.84 | – | 5.01 | 7.12 |
| 14 | CohereLabs/cohere-transcribe-2.0 | open | 28.62 | 3.7 | 11/16 | 6523.81 | 2.15 | 3.16 | 2.03 | 8.83 | 2.33 | 2.15 | 2.82 | – | 3.58 | – | – | 4.44 | – | 2.56 | – | 3.79 | 4.97 |
| 15 | sprag/symphony | proprietary | 30.31 | 11.54 | 13/16 | – | – | 1.94 | 2.63 | 12.71 | 3.66 | 2.85 | 4.22 | 11.62 | 6.34 | – | 79.55 | 7.97 | 5.47 | – | – | 4.23 | 6.85 |
| 16 | nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B | open | 30.94 | 6.14 | 13/16 | 365.1 | 33.69 | 3.16 | 2.79 | 12.55 | 3.68 | 2.82 | 4.08 | 9.6 | 5.88 | – | – | 13.7 | 6.53 | 4.24 | – | 4.62 | 6.13 |
| 17 | nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B-FP8 | open | 31.31 | 6.16 | 13/16 | 354.31 | 33.69 | 3.18 | 2.89 | 11.88 | 3.63 | 2.84 | 4.12 | 9.99 | 6.07 | – | – | 13.91 | 6.65 | 4.09 | – | 4.76 | 6.12 |
| 18 | SperoAI/odesa-1-pro | open | 31.44 | 4.81 | 11/16 | 111.85 | 99.83 | 2.54 | 2.28 | 10.73 | 3.15 | 2.44 | 3.34 | 9.56 | 4.07 | – | – | 5.83 | – | – | – | 4.01 | 4.96 |
| 19 | meta/muse-voice-transcribe | proprietary | 31.56 | 6.48 | 14/16 | – | – | 5.72 | 4.32 | 12.31 | 4.98 | 3.64 | 4.9 | 7.16 | 6.37 | – | 12.79 | 6.35 | 4.1 | 5.56 | – | 5.59 | 7.0 |
| 20 | openai/whisper-large-v3-turbo | open | 32.75 | 15.07 | 15/16 | 619.64 | 0.8 | 5.5 | 6.12 | 14.83 | 5.43 | 3.85 | 4.62 | 41.55 | 5.69 | – | 20.46 | 12.46 | 4.14 | 4.48 | 83.71 | 4.51 | 8.75 |
| 21 | hf-audio/omniasr-llm-3b-v2 | open | 32.88 | 9.6 | 15/16 | 110.98 | 4.39 | 10.66 | 5.72 | 18.91 | 4.4 | 3.85 | 6.83 | 15.74 | 5.37 | 6.97 | 12.12 | 13.86 | 6.35 | 9.14 | 17.99 | 6.15 | – |
| 22 | hf-audio/omniasr-llm-1b-v2 | open | 34.44 | 9.65 | 15/16 | 123.31 | 2.29 | 8.4 | 5.87 | 18.88 | 4.76 | 4.18 | 7.04 | 15.14 | 5.72 | 7.3 | 12.83 | 14.05 | 6.85 | 8.48 | 18.74 | 6.54 | – |
| 23 | facebook/seamless-m4t-v2-large | open | 34.88 | 12.45 | 15/16 | 96.42 | 1.5 | 4.68 | 5.05 | 26.51 | 4.64 | 3.98 | 6.94 | 53.31 | 5.95 | 8.98 | 13.44 | 11.52 | 6.3 | 6.76 | 20.07 | 8.58 | – |
| 24 | TelegramMessenger/TinyASR | open | 36.31 | 8.74 | 15/16 | 397.63 | 0.06 | 5.55 | 6.68 | 18.64 | 7.91 | 6.57 | 9.14 | 13.3 | 8.6 | 6.88 | 11.23 | 5.84 | 5.16 | 5.54 | – | 5.01 | 15.07 |
| 25 | CohereLabs/cohere-transcribe-2.0-nano | open | 37.25 | 5.22 | 11/16 | 14779.47 | 0.46 | 5.49 | 3.42 | 11.23 | 3.49 | 3.11 | 3.82 | – | 5.0 | – | – | 7.26 | – | 4.5 | – | 4.33 | 5.77 |
| 26 | google/gemma-4-E4B-it | open | 37.38 | 13.99 | 16/16 | 122.35 | 7.94 | 13.96 | 7.59 | 20.21 | 8.72 | 6.3 | 8.62 | 14.31 | 11.36 | 36.19 | 16.1 | 15.8 | 5.17 | 12.8 | 27.1 | 6.35 | 13.2 |
| 27 | Qwen/Qwen3-ASR-1.7B-hf | open | 38.19 | 7.16 | 13/16 | 375.41 | 2.04 | 2.12 | 3.88 | 12.89 | 5.42 | 3.7 | 6.16 | 12.74 | 7.89 | – | – | 8.04 | 6.81 | 13.03 | – | 4.23 | 6.15 |
| 28 | hf-audio/omniasr-ctc-7b-v2 | open | 38.75 | 16.85 | 15/16 | 323.11 | 6.51 | 11.73 | 5.92 | 28.47 | 4.71 | 4.44 | 6.5 | 22.58 | 7.32 | 9.02 | 85.99 | 19.6 | 7.51 | 9.47 | 21.0 | 8.5 | – |
| 29 | hf-audio/omniasr-ctc-3b-v2 | open | 39.19 | 17.25 | 15/16 | 608.8 | 3.08 | 11.32 | 6.14 | 32.34 | 5.09 | 4.52 | 6.54 | 24.85 | 7.53 | 9.29 | 87.53 | 19.45 | 7.96 | 6.48 | 21.77 | 7.92 | – |
| 30 | modulate/multilingual | proprietary | 39.69 | 12.85 | 11/16 | – | – | 2.6 | 3.14 | 13.06 | 3.04 | 2.82 | 4.9 | 29.62 | 4.2 | 50.64 | 18.98 | 8.4 | – | – | – | – | – |
| 31 | hf-audio/omniasr-llm-300m-v2 | open | 40.44 | 11.92 | 15/16 | 135.07 | 1.64 | 7.66 | 9.0 | 24.41 | 6.64 | 5.74 | 9.32 | 18.6 | 8.92 | 9.53 | 15.15 | 15.16 | 8.81 | 10.02 | 22.0 | 7.84 | – |
| 32 | Reson8/Rumble-2-Flash | open | 41.56 | 7.37 | 13/16 | 4951.58 | 0.509 | 6.56 | 5.52 | 14.03 | 5.09 | 3.73 | 6.46 | 14.7 | 6.78 | – | – | 8.97 | 5.74 | 5.86 | – | 5.72 | 6.6 |
| 33 | hf-audio/omniasr-ctc-1b-v2 | open | 43.06 | 18.2 | 15/16 | 1034.37 | 0.98 | 15.42 | 8.4 | 35.92 | 6.44 | 5.61 | 9.0 | 25.43 | 9.78 | 13.36 | 59.79 | 25.84 | 11.13 | 9.32 | 27.14 | 10.37 | – |
| 34 | elevenlabs/scribe_v2 | proprietary | 44.5 | 4.13 | 8/16 | – | – | – | 2.28 | – | 2.51 | 2.32 | 2.9 | 8.45 | 3.26 | 5.41 | – | – | – | – | – | – | 5.93 |
| 35 | OpenMOSS-Team/MOSS-Transcribe-Diarize | open | 46.44 | 12.73 | 13/16 | 212.82 | 0.91 | 3.16 | 7.98 | 16.31 | 8.52 | 5.49 | 7.24 | – | 14.52 | – | 51.11 | 17.76 | 10.28 | 11.12 | – | 5.13 | 6.91 |
| 36 | hf-audio/omniasr-ctc-300m-v2 | open | 46.81 | 26.48 | 15/16 | 1699.44 | 0.33 | 19.77 | 16.37 | 40.24 | 11.54 | 9.97 | 14.29 | 37.6 | 18.29 | 23.08 | 83.24 | 34.78 | 20.56 | 14.88 | 38.94 | 13.68 | – |
| 37 | ai-sage/GigaAM-Multilingual-v2 | open | 47.88 | 6.11 | 9/16 | 3011.99 | 0.775 | – | 2.94 | 23.29 | 3.02 | 2.98 | 5.64 | – | 3.22 | 2.96 | – | – | – | 3.46 | – | – | 7.44 |
| 38 | Qwen/Qwen3-ASR-0.6B-hf | open | 48.25 | 11.22 | 13/16 | 371.38 | 0.78 | 2.66 | 6.65 | 17.63 | 9.1 | 5.72 | 10.0 | 18.57 | 13.5 | – | – | 12.22 | 13.42 | 23.92 | – | 5.45 | 7.07 |
| 39 | mistralai/Voxtral-Small-24B-2507 | open | 50.19 | 7.24 | 8/16 | 92.02 | 24.0 | – | 2.58 | 11.78 | 3.42 | 2.6 | 3.77 | 22.26 | 4.04 | – | – | – | – | – | – | – | 7.44 |
| 40 | microsoft/VibeVoice-ASR-HF | open | 50.94 | 24.54 | 14/16 | 126.71 | 8.0 | 7.12 | 14.12 | 32.6 | 12.23 | 6.59 | 7.78 | 39.94 | 16.37 | – | – | 43.37 | 15.05 | 14.8 | 115.39 | 8.66 | 9.54 |
| 41 | Trelis/streaming-transcription-1 | open | 51.94 | 12.08 | 13/16 | 644.51 | 2.04 | 3.77 | 10.63 | 23.61 | 9.43 | 6.99 | 8.75 | 15.06 | 13.02 | – | – | 19.45 | 13.31 | 17.13 | – | 6.66 | 9.26 |
| 42 | qvac/TranscribePsy2-0.6B | open | 52.25 | 5.54 | 8/16 | 3947.3 | 0.63 | – | 3.7 | 12.05 | 3.98 | 3.24 | 4.59 | – | 5.83 | – | – | – | – | 5.02 | – | – | 5.88 |
| 43 | nvidia/nemotron-3.5-asr-streaming-0.6b | open | 52.38 | 12.93 | 13/16 | 1003.69 | 0.64 | 17.67 | 8.94 | 24.57 | 8.78 | 5.44 | 8.25 | 14.18 | 14.43 | – | – | 22.04 | 10.79 | 14.7 | – | 7.23 | 11.09 |
| 44 | qvac/TranscribePsy2-0.6B (fast-gpu-asr) | open | 52.5 | 5.57 | 8/16 | 14072.42 | 0.63 | – | 3.68 | 12.2 | 3.97 | 3.26 | 4.62 | – | 5.81 | – | – | – | – | 4.98 | – | – | 6.01 |
| 45 | OpenWhispr/ribbon-1 | open | 55.0 | 5.91 | 8/16 | 3333.35 | 0.63 | – | 3.82 | 13.25 | 4.21 | 3.39 | 4.74 | – | 6.7 | – | – | – | – | 5.28 | – | – | 5.92 |
| 46 | moondream/parakeet-ultra | open | 55.25 | 5.94 | 8/16 | 661.08 | 0.63 | – | 3.78 | 13.01 | 4.14 | 3.4 | 4.88 | – | 6.69 | – | – | – | – | 5.06 | – | – | 6.56 |
| 47 | FluidVoice-Labs/fluid-speech-pro | open | 55.31 | 6.04 | 8/16 | 3120.31 | 0.63 | – | 3.76 | 14.29 | 4.16 | 3.38 | 4.88 | – | 6.82 | – | – | – | – | 4.98 | – | – | 6.06 |
| 48 | qvac/TranscribePsy2-250M-EU-sub | open | 58.31 | 6.4 | 8/16 | 4358.98 | 0.25 | – | 4.69 | 13.39 | 4.08 | 3.75 | 5.46 | – | 5.51 | – | – | – | – | 6.44 | – | – | 7.85 |
| 49 | qvac/TranscribePsy2-250M-EU-sub (fast-gpu-asr) | open | 58.5 | 6.4 | 8/16 | 18090.48 | 0.25 | – | 4.7 | 13.38 | 4.09 | 3.77 | 5.42 | – | 5.47 | – | – | – | – | 6.52 | – | – | 7.86 |
| 50 | mistralai/Voxtral-Mini-4B-Realtime-2602 | open | 58.69 | 10.28 | 10/16 | 50.66 | 4.0 | 10.47 | 6.34 | 19.23 | 6.44 | 4.19 | 6.22 | 25.38 | 9.18 | – | – | – | – | – | – | 5.67 | 9.72 |
| 51 | nvidia/parakeet-tdt-0.6b-v3 (fast-gpu-asr) | open | 59.38 | 7.03 | 8/16 | 12611.8 | 0.6 | – | 4.02 | 17.32 | 4.61 | 3.61 | 6.22 | – | 7.45 | – | – | – | – | 6.08 | – | – | 6.95 |
| 52 | salesforce-sovereign-intelligence/SOV-Transcribe-1 | open | 59.56 | 6.06 | 7/16 | 639.13 | 26.6 | – | 4.12 | 12.11 | 4.44 | 3.44 | 4.69 | – | 7.69 | – | – | – | – | – | – | – | 5.96 |
| 53 | nvidia/canary-1b-v2 | open | 59.75 | 6.96 | 8/16 | 1356.26 | 1.0 | – | 4.06 | 15.48 | 4.8 | 3.23 | 6.26 | – | 6.72 | – | – | – | – | 6.72 | – | – | 8.43 |
| 54 | nvidia/parakeet-tdt-0.6b-v3 | open | 59.94 | 7.02 | 8/16 | 3655.12 | 0.6 | – | 4.12 | 16.76 | 4.73 | 3.71 | 6.08 | – | 7.53 | – | – | – | – | 6.2 | – | – | 7.04 |
| 55 | OpenLLM-France/Luciole-8B-Audio-1.0 | open | 60.06 | 6.68 | 7/16 | 993.14 | 8.69 | – | 3.76 | 16.55 | 3.84 | 3.34 | 5.31 | – | 5.23 | – | – | – | – | – | – | – | 8.73 |
| 56 | mistralai/Voxtral-Mini-3B-2507 | open | 60.19 | 8.98 | 8/16 | 160.34 | 5.0 | – | 4.27 | 13.94 | 5.03 | 3.91 | 4.9 | 25.26 | 6.21 | – | – | – | – | – | – | – | 8.32 |
| 57 | modulate/velma-2-stt-batch | proprietary | 61.25 | 19.69 | 5/16 | – | – | – | – | – | – | – | – | – | – | – | – | – | 3.78 | 3.82 | 80.93 | 4.35 | 5.57 |
| 58 | FermionResearch/Phonon-2.5 | open | 62.44 | 7.55 | 8/16 | 1812.71 | 0.6 | – | 5.61 | 16.43 | 5.07 | 4.26 | 6.12 | – | 8.42 | – | – | – | – | 7.3 | – | – | 7.16 |
| 59 | microsoft/Phi-4-multimodal-instruct | open | 64.25 | 6.41 | 6/16 | 130.66 | 6.0 | 3.7 | 3.92 | 17.97 | 4.27 | 3.66 | 4.93 | – | – | – | – | – | – | – | – | – | – |
| 60 | HojoAI/Hojo-ASR-Multi-V1 | open | 64.81 | 6.18 | 5/16 | 44.76 | – | – | 3.91 | 16.76 | 3.34 | 3.05 | 3.83 | – | – | – | – | – | – | – | – | – | – |
| 61 | ibm-granite/granite-speech-4.1-2b-nar | open | 70.69 | 10.37 | 5/16 | 1615.1 | 2.0 | – | 4.32 | 30.24 | – | 3.63 | 6.48 | – | – | – | – | – | – | – | – | – | 7.16 |
| 62 | lokutor/conv-2.0 | proprietary | 72.5 | 10.39 | 6/16 | – | 0.47 | – | 8.59 | 18.82 | 8.54 | 6.65 | 10.54 | – | – | – | – | – | – | – | – | – | 9.22 |
| 63 | fonada/kapture-v3 | proprietary | 75.44 | 6.8 | 2/16 | – | – | – | – | – | – | – | – | 6.54 | – | – | – | – | – | – | – | – | 7.05 |
| 64 | davitlive5/Lapillus-v2 | open | 78.88 | 4.56 | 1/16 | 3909.22 | 0.11 | – | – | – | – | – | – | – | – | 4.56 | – | – | – | – | – | – | – |
| 65 | Metric-AI/OhanASR-v0.1 | open | 78.94 | 4.62 | 1/16 | 45.76 | 2.28 | – | – | – | – | – | – | – | – | 4.62 | – | – | – | – | – | – | – |
| 66 | nhathoangdev/Eliana-ASR-2.0-vi | open | 79.06 | 5.11 | 1/16 | 2467.68 | 0.36 | – | – | – | – | – | – | – | – | – | – | 5.11 | – | – | – | – | – |
| 67 | Metric-AI/OhanASR-Streaming-v0.1 | open | 79.06 | 5.47 | 1/16 | 6.65 | 2.28 | – | – | – | – | – | – | – | – | 5.47 | – | – | – | – | – | – | – |
| 68 | nvidia/stt_hy_fastconformer_hybrid_large_pc | open | 79.19 | 5.88 | 1/16 | 2879.4 | 0.11 | – | – | – | – | – | – | – | – | 5.88 | – | – | – | – | – | – | – |
| 69 | BuzzASR/armenian | open | 79.25 | 6.25 | 1/16 | 364.83 | – | – | – | – | – | – | – | – | – | 6.25 | – | – | – | – | – | – | – |
| 70 | Trelis/tara | open | 79.25 | 8.62 | 1/16 | 68.31 | 1.54 | – | – | – | – | – | – | 8.62 | – | – | – | – | – | – | – | – | – |
| 71 | ai4bharat/indic-conformer-600m-multilingual | open | 79.31 | 8.78 | 1/16 | 7.68 | 0.6 | – | – | – | – | – | – | 8.78 | – | – | – | – | – | – | – | – | – |
| 72 | vinai/PhoWhisper-large | open | 79.69 | 7.23 | 1/16 | 279.76 | – | – | – | – | – | – | – | – | – | – | – | 7.23 | – | – | – | – | – |
| 73 | ARTPARK-IISc/SraVaani-1.0 | open | 79.88 | 11.38 | 1/16 | 184.07 | 0.43 | – | – | – | – | – | – | 11.38 | – | – | – | – | – | – | – | – | – |
| 74 | BuzzASR/dutch | open | 80.0 | 5.23 | 1/16 | 314.91 | – | – | – | – | – | – | – | – | 5.23 | – | – | – | – | – | – | – | – |
| 75 | BuzzASR/portuguese | open | 80.31 | 4.86 | 1/16 | 461.41 | – | – | – | – | – | – | 4.86 | – | – | – | – | – | – | – | – | – | – |
| 76 | bharatgenai/Shrutam-2 | open | 80.81 | 18.92 | 1/16 | 65.19 | 10.6 | – | – | – | – | – | – | 18.92 | – | – | – | – | – | – | – | – | – |
| 77 | udgamlabs/Shruti | open | 80.88 | 21.23 | 1/16 | 169.9 | 0.055 | – | – | – | – | – | – | 21.23 | – | – | – | – | – | – | – | – | – |
| 78 | BuzzASR/spanish | open | 81.31 | 3.77 | 1/16 | 386.87 | – | – | – | – | – | 3.77 | – | – | – | – | – | – | – | – | – | – | – |
| 79 | BuzzASR/german | open | 81.38 | 5.0 | 1/16 | 344.84 | – | – | 5.0 | – | – | – | – | – | – | – | – | – | – | – | – | – | – |
| 80 | BuzzASR/mandarin | open | 81.38 | 19.84 | 1/16 | 178.69 | – | 19.84 | – | – | – | – | – | – | – | – | – | – | – | – | – | – | – |
| 81 | BuzzASR/hindi | open | 81.62 | 45.7 | 1/16 | 61.75 | – | – | – | – | – | – | – | 45.7 | – | – | – | – | – | – | – | – | – |
| 82 | BuzzASR/french | open | 81.81 | 20.24 | 1/16 | 291.89 | – | – | – | 20.24 | – | – | – | – | – | – | – | – | – | – | – | – | – |
| 83 | BuzzASR/italian | open | 82.56 | 14.9 | 1/16 | 131.98 | – | – | – | – | 14.9 | – | – | – | – | – | – | – | – | – | – | – | – |

- Hindi column, top of the board (average of Monsoon public and Voice Arena private): fonada/kapture-v3 6.54, assemblyai-stt-3-7 6.74, meta/muse 7.16, elevenlabs/scribe_v2 8.45, gemini-transcribe-1 8.48, gpt-transcribe 8.59; best open rows Trelis/tara 8.62 (8.17 public / 9.07 private, RTFx 68.31, 1.54B), ai4bharat/indic-conformer-600m-multilingual 8.78 (8.47 / 9.08, RTFx 7.68), TheStageAI/thewhisper-large-v3-turbo 8.96, NVIDIA Nemotron 3.5 Transcribe 9.6, Qwen3-ASR-1.7B 12.74 (12.25 / 13.22), nemotron-3.5-asr-streaming-0.6b 14.18, omniasr-llm-7b-v2 14.8, Voxtral-Mini-4B-Realtime 25.38, whisper-large-v3 29.86, whisper-large-v3-turbo 41.55, seamless-m4t-v2-large 53.31 — [Source](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard)

#### The Qwen3-ASR 1.7B conflict, resolved from the board's own version history

| Board version date | Qwen3-ASR-1.7B average WER | RTFx | What the average contained |
|---|---|---|---|
| 20 May – 13 June 2026 | 6.25 | 147.93 | Older set mix (Tedlium just removed) |
| 24 June 2026 | 5.59 | – | Versioning, H200 hardware, new normaliser |
| 7 July 2026 | 5.02 | – | Cleaned AMI, Gigaspeech, Voxpopuli-AA |
| 10 July 2026 (entry renamed `-hf`) | 4.99 | – | Same |
| 24 July 2026 | 5.78 | – | Private scripted and conversational data added to the average |
| 21 August 2026 | 5.31 | 819.67 | – |
| 28 August – 2 October 2026 | 4.95 | – | – |
| 9 – 28 October 2026 | **5.40** | 819.3 | URGENT24 added; 11 sets including LibriSpeech test-clean 1.26 and test-other 2.94 |
| 30 October 2026 | 5.42 | – | – |
| 2 November 2026 | **6.16** | 835.62 | LibriSpeech removed from the default average (9 sets) |
| 6 November – 23 December 2026 | **6.15** | 835.62 | Same 9 sets; rank 40 of 91 on 23 December |

- All rows above come from the dated versions the Space exposes; the per-dataset WERs of Qwen3-ASR-1.7B did not change between the October and November versions, only the list of sets being averaged — [Source](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard)
- The nine per-set scores on the current board (8.31, 5.84, 7.22, 2.57, 9.93, 3.5, 2.85, 2.87, 12.29) average to 6.153, which the board prints as 6.15; no version between 20 May and 23 December 2026 prints 6.14 — [Source](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard)
- The project's earlier notes record "5.40% / 6.24% (Open ASR Oct 2026)" and a third-party quote of 6.14% with Hindi 12.25% and RTFx 819; Hindi 12.25 matches the Monsoon public figure and RTFx 819 matches the October board, so those two numbers come from the October snapshot (file `/home/user/pipecat/research_notes/Cascaded voice agent production stacks/open_source_models.md`, line 27).
- Model cards quote "Open ASR" averages on yet other compositions. NVIDIA's Nemotron 3.5 Transcribe card (results captured 12 October 2026) reports a mean of 4.71 over "9 public sets" that include LibriSpeech clean 1.09 and other 2.60, and quotes Qwen3-ASR-1.7B at 4.94, against 6.13 and 6.15 on the live board — [Source](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B)
- NVIDIA's NIM documentation gives a third figure for the same model on the same nine public sets, measured through the NIM HTTP API (1.0.0 release candidate, one RTX PRO 6000 Blackwell Workstation Edition, leaderboard data loader and normaliser): average 4.84 with the NVFP4 profile and 4.78 with FP8 (4.72 and 4.66 with an instruction asking for a clean transcript). Per set, NVFP4 / FP8: AMI 7.80 / 7.87, Earnings22 5.24 / 5.16, Gigaspeech 7.24 / 7.21, LibriSpeech clean 0.98 / 1.00 and other 2.56 / 2.55, SPGISpeech 3.01 / 2.97, URGENT 11.28 / 10.72, Monsoon en-IN 3.77 / 3.84, VoxPopuli 1.66 / 1.67. The page averages other open-weight models' leaderboard values "as of October 28, 2026" over the same nine sets: Qwen3-ASR-1.7B-hf 4.94, granite-speech-5.0-2b 5.06, cohere-transcribe-03-2026 5.21, Hojo-ASR-V1 5.22, higgs-audio-v3-stt 5.22, thewhisper-large-v3-turbo 5.24, granite-speech-4.1-2b 5.35, canary-qwen-2.5b 5.38, parakeet-tdt-0.6b-v3 5.58, whisper-large-v3 6.66. It states that the leaderboard's own average also includes two private sets, so only per-dataset values are comparable with the board — [Source](https://docs.nvidia.com/nim/speech/latest/reference/performances/asr/performance.html)
- Cohere's card cites board v1.18.0 (4 December 2026): 4.97 over all nine sets and 4.39 over the seven public sets for Transcribe 2.0, 5.77 / 5.22 for Nano, 6.72 / 6.26 for the March 2026 model — [Source](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)
- Older vendor cards still quote the pre-2026 eight-set average (LibriSpeech, Tedlium, uncleaned AMI/Earnings22/Gigaspeech/VoxPopuli): Parakeet TDT 0.6B v3 6.34 against 7.04 on the live board — [Source](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3); Canary 1B v2 7.15 against 8.43 — [Source](https://huggingface.co/nvidia/canary-1b-v2); Moonshine Streaming Medium 6.65 against a last-seen 7.69 — [Source](https://huggingface.co/UsefulSensors/moonshine-streaming-medium)

#### Open models no longer on the board: last-seen scores (not comparable with the current table)

Models that appeared in at least one version since 20 May 2026 and are absent on 23 December 2026, with the average and per-set scores of their last appearance. The set mix differs by date (see the changelog above), so use these only as historical markers. It includes Kyutai STT 2.6B, the Moonshine family, Canary-Qwen 2.5B, Canary 1B Flash, Distil-Whisper, Whisper large-v2 and smaller, Phi-4 multimodal and MMS. Source for every row: [Source](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard).

| Model | First seen | Last seen (dd-mm-yyyy) | Rank then | Avg WER then | RTFx then | Per-set WER at last appearance |
|---|---|---|---|---|---|---|
| soundsgoodai/Zipformer-cr-ctc-transducer-XL-290M (fast-gpu-asr, ctc_greedy_search) | 25-09-2026 | 18-12-2026 | 82 | 9.95 | 24659.16 | VoiceCodeBench Entity Match ⬆️ 56.07; AMI-Cleaned 11.63; Earnings22-Cleaned-AA-chunked 9.24; Gigaspeech-Cleaned 9.52; SPGISpeech 2.75; URGENT24 17.67; Voice Arena Monsoon 7.76; Voxpopuli-AA-Cleaned 4.53; Private (scripted) 6.99; Private (conversational) 19.47 |
| qvac/TranscribePsy-250M-EU-sub | 18-11-2026 | 18-12-2026 | 84 | 10.48 | 5799.43 | VoiceCodeBench Entity Match ⬆️ 76.65; AMI-Cleaned 10.76; Earnings22-Cleaned-AA-chunked 13.2; Gigaspeech-Cleaned 9.58; SPGISpeech 8.39; URGENT24 18.36; Voice Arena Monsoon 6.91; Voxpopuli-AA-Cleaned 3.6; Private (scripted) 6.15; Private (conversational) 17.41 |
| oruk/orukqwen-asr-1.7b | 18-11-2026 | 18-12-2026 | 31 | 5.97 | 710.44 | VoiceCodeBench Entity Match ⬆️ 86.84; AMI-Cleaned 7.92; Earnings22-Cleaned-AA-chunked 5.88; Gigaspeech-Cleaned 7.12; SPGISpeech 2.74; URGENT24 9.44; Voice Arena Monsoon 3.51; Voxpopuli-AA-Cleaned 2.07; Private (scripted) 2.82; Private (conversational) 12.19 |
| hf-audio/omniasr-ctc-7b-v2 | 20-11-2026 | 18-12-2026 | 88 | 13.28 | 579.75 | VoiceCodeBench Entity Match ⬆️ 55.53; AMI-Cleaned 17.46; Earnings22-Cleaned-AA-chunked 18.38; Gigaspeech-Cleaned 12.93; SPGISpeech 5.16; URGENT24 18.57; Voice Arena Monsoon 7.12; Voxpopuli-AA-Cleaned 4.47; Private (scripted) 14.7; Private (conversational) 20.76 |
| futo-org/asr4all-l | 26-10-2026 | 18-12-2026 | 83 | 9.97 | 20971.29 | VoiceCodeBench Entity Match ⬆️ 53.78; AMI-Cleaned 9.92; Earnings22-Cleaned-AA-chunked 9.17; Gigaspeech-Cleaned 9.89; SPGISpeech 4.71; URGENT24 18.6; Voice Arena Monsoon 7.42; Voxpopuli-AA-Cleaned 3.99; Private (scripted) 7.45; Private (conversational) 18.56 |
| abr-ai/niagara-84m-batch.en | 25-09-2026 | 18-12-2026 | 85 | 10.9 | 1940.83 | VoiceCodeBench Entity Match ⬆️ 45.48; AMI-Cleaned 12.01; Earnings22-Cleaned-AA-chunked 10.83; Gigaspeech-Cleaned 10.41; SPGISpeech 2.61; URGENT24 20.16; Voice Arena Monsoon 8.82; Voxpopuli-AA-Cleaned 4.33; Private (scripted) 8.7; Private (conversational) 20.2 |
| sophea/asr-k1 | 06-11-2026 | 12-12-2026 | 29 | 6.11 | – | AMI-Cleaned 6.28; Earnings22-Cleaned-AA-chunked 5.56; Gigaspeech-Cleaned 7.96; SPGISpeech 2.11; URGENT24 10.07; Voice Arena Monsoon 3.25; Voxpopuli-AA-Cleaned 3.35; Private (scripted) 2.86; Private (conversational) 13.56 |
| ibm-granite/granite-4.0-1b-speech | 20-05-2026 | 12-12-2026 | 62 | 7.69 | 666.99 | VoiceCodeBench Entity Match ⬆️ 72.81; AMI-Cleaned 7.38; Earnings22-Cleaned-AA-chunked 8.53; Gigaspeech-Cleaned 8.44; SPGISpeech 3.55; URGENT24 11.99; Voice Arena Monsoon 4.84; Voxpopuli-AA-Cleaned 4.41; Private (scripted) 3.56; Private (conversational) 16.52 |
| assemblyai/universal-3-5-pro | 10-07-2026 | 12-12-2026 | 33 | 6.21 | – | VoiceCodeBench Entity Match ⬆️ 86.5; AMI-Cleaned 10.63; Earnings22-Cleaned-AA-chunked 6.05; Gigaspeech-Cleaned 7.62; SPGISpeech 1.81; URGENT24 9.08; Voice Arena Monsoon 3.49; Voxpopuli-AA-Cleaned 1.92; Private (scripted) 2.67; Private (conversational) 12.62 |
| CohereLabs/cohere-transcribe-03-2026 | 20-05-2026 | 12-12-2026 | 39 | 6.72 | 923.71 | VoiceCodeBench Entity Match ⬆️ 79.62; AMI-Cleaned 7.02; Earnings22-Cleaned-AA-chunked 7.88; Gigaspeech-Cleaned 7.88; SPGISpeech 2.74; URGENT24 9.5; Voice Arena Monsoon 3.44; Voxpopuli-AA-Cleaned 5.38; Private (scripted) 3.2; Private (conversational) 13.42 |
| nvidia/canary-qwen-2.5b | 20-05-2026 | 07-12-2026 | 43 | 6.92 | 881.67 | VoiceCodeBench Entity Match ⬆️ 83.2; AMI-Cleaned 7.91; Earnings22-Cleaned-AA-chunked 6.41; Gigaspeech-Cleaned 7.8; SPGISpeech 1.7; URGENT24 13.02; Voice Arena Monsoon 3.6; Voxpopuli-AA-Cleaned 4.14; Private (scripted) 3.47; Private (conversational) 14.19 |
| FunAudioLLM/Fun-ASR-Nano-2512-hf | 11-09-2026 | 07-12-2026 | 64 | 8.54 | 506.37 | VoiceCodeBench Entity Match ⬆️ 69.77; AMI-Cleaned 10.35; Earnings22-Cleaned-AA-chunked 10.87; Gigaspeech-Cleaned 8.41; SPGISpeech 2.05; URGENT24 13.93; Voice Arena Monsoon 5.32; Voxpopuli-AA-Cleaned 3.4; Private (scripted) 4.95; Private (conversational) 17.59 |
| Edge0/Audio8-ASR-0.1B | 09-10-2026 | 07-12-2026 | 69 | 9.3 | 725.78 | VoiceCodeBench Entity Match ⬆️ 75.37; AMI-Cleaned 11.0; Earnings22-Cleaned-AA-chunked 12.53; Gigaspeech-Cleaned 8.48; SPGISpeech 3.72; URGENT24 14.97; Voice Arena Monsoon 6.18; Voxpopuli-AA-Cleaned 4.39; Private (scripted) 5.84; Private (conversational) 16.57 |
| p99lab/audrey-0.7 | 26-10-2026 | 20-11-2026 | 7 | 5.7 | – | AMI-Cleaned 7.28; Earnings22-Cleaned-AA-chunked 5.23; Gigaspeech-Cleaned 7.09; SPGISpeech 2.22; URGENT24 8.99; Voice Arena Monsoon 3.22; Voxpopuli-AA-Cleaned 2.33; Private (scripted) 2.78; Private (conversational) 12.2 |
| modulate/multilingual | 04-09-2026 | 20-11-2026 | 11 | 5.96 | – | AMI-Cleaned 6.31; Earnings22-Cleaned-AA-chunked 6.0; Gigaspeech-Cleaned 6.91; SPGISpeech 2.06; URGENT24 10.04; Voice Arena Monsoon 3.26; Voxpopuli-AA-Cleaned 3.55; Private (scripted) 2.56; Private (conversational) 12.93 |
| bosonai/higgs-audio-v3-stt | 24-06-2026 | 20-11-2026 | 36 | 6.98 | 109.65 | AMI-Cleaned 7.19; Earnings22-Cleaned-AA-chunked 7.04; Gigaspeech-Cleaned 7.45; SPGISpeech 2.07; URGENT24 11.88; Voice Arena Monsoon 3.97; Voxpopuli-AA-Cleaned 3.73; Private (scripted) 3.74; Private (conversational) 15.71 |
| HojoAI/Hojo-ASR-V1 | 24-07-2026 | 20-11-2026 | 24 | 6.74 | 73.39 | AMI-Cleaned 7.54; Earnings22-Cleaned-AA-chunked 6.97; Gigaspeech-Cleaned 6.14; SPGISpeech 1.74; URGENT24 12.33; Voice Arena Monsoon 4.63; Voxpopuli-AA-Cleaned 3.11; Private (scripted) 3.99; Private (conversational) 14.18 |
| Edge0/ARK-ASR-3B | 09-10-2026 | 20-11-2026 | 33 | 6.92 | 480.33 | AMI-Cleaned 7.89; Earnings22-Cleaned-AA-chunked 8.07; Gigaspeech-Cleaned 6.94; SPGISpeech 2.46; URGENT24 13.29; Voice Arena Monsoon 3.48; Voxpopuli-AA-Cleaned 3.55; Private (scripted) 3.11; Private (conversational) 13.45 |
| facebook/omniASR-LLM-7B-v2 | 20-05-2026 | 18-11-2026 | 60 | 9.45 | 129.8 | AMI-Cleaned 13.86; Earnings22-Cleaned-AA-chunked 11.44; Gigaspeech-Cleaned 9.2; SPGISpeech 3.22; URGENT24 14.84; Voice Arena Monsoon 4.87; Voxpopuli-AA-Cleaned 4.03; Private (scripted) 7.56; Private (conversational) 16.03 |
| facebook/omniASR-CTC-7B-v2 | 20-05-2026 | 18-11-2026 | 69 | 13.27 | 522.26 | AMI-Cleaned 17.44; Earnings22-Cleaned-AA-chunked 18.3; Gigaspeech-Cleaned 12.95; SPGISpeech 5.16; URGENT24 18.68; Voice Arena Monsoon 7.08; Voxpopuli-AA-Cleaned 4.43; Private (scripted) 14.66; Private (conversational) 20.76 |
| distil-whisper/distil-large-v3.5 | 20-05-2026 | 18-11-2026 | 48 | 7.57 | 898.21 | AMI-Cleaned 12.09; Earnings22-Cleaned-AA-chunked 7.7; Gigaspeech-Cleaned 8.21; SPGISpeech 2.62; URGENT24 12.42; Voice Arena Monsoon 3.6; Voxpopuli-AA-Cleaned 2.52; Private (scripted) 4.34; Private (conversational) 14.62 |
| FermionResearch/Phonon-2 | 02-10-2026 | 18-11-2026 | 50 | 7.86 | 1976.52 | AMI-Cleaned 9.32; Earnings22-Cleaned-AA-chunked 6.96; Gigaspeech-Cleaned 8.35; SPGISpeech 3.7; URGENT24 14.9; Voice Arena Monsoon 4.91; Voxpopuli-AA-Cleaned 2.46; Private (scripted) 5.23; Private (conversational) 14.9 |
| futo-org/asr4all-s | 26-10-2026 | 13-11-2026 | 67 | 13.97 | 40785.8 | AMI-Cleaned 13.0; Earnings22-Cleaned-AA-chunked 13.52; Gigaspeech-Cleaned 12.67; SPGISpeech 6.37; URGENT24 24.94; Voice Arena Monsoon 12.92; Voxpopuli-AA-Cleaned 5.44; Private (scripted) 11.81; Private (conversational) 25.04 |
| futo-org/asr4all-m | 26-10-2026 | 13-11-2026 | 63 | 11.29 | 28913.05 | AMI-Cleaned 11.29; Earnings22-Cleaned-AA-chunked 10.52; Gigaspeech-Cleaned 10.68; SPGISpeech 5.15; URGENT24 21.05; Voice Arena Monsoon 9.01; Voxpopuli-AA-Cleaned 4.53; Private (scripted) 8.84; Private (conversational) 20.5 |
| abr-ai/niagara-9m-batch.en | 25-09-2026 | 13-11-2026 | 69 | 17.88 | 7217.02 | AMI-Cleaned 20.94; Earnings22-Cleaned-AA-chunked 21.46; Gigaspeech-Cleaned 14.97; SPGISpeech 5.16; URGENT24 29.47; Voice Arena Monsoon 17.11; Voxpopuli-AA-Cleaned 7.33; Private (scripted) 15.15; Private (conversational) 29.31 |
| abr-ai/niagara-38m-batch.en | 13-06-2026 | 13-11-2026 | 64 | 12.45 | 4584.99 | AMI-Cleaned 13.87; Earnings22-Cleaned-AA-chunked 12.94; Gigaspeech-Cleaned 11.38; SPGISpeech 3.08; URGENT24 22.88; Voice Arena Monsoon 10.41; Voxpopuli-AA-Cleaned 5.16; Private (scripted) 10.05; Private (conversational) 22.25 |
| abr-ai/niagara-19m-batch.en | 13-06-2026 | 13-11-2026 | 68 | 14.43 | 4373.0 | AMI-Cleaned 16.17; Earnings22-Cleaned-AA-chunked 16.1; Gigaspeech-Cleaned 12.72; SPGISpeech 3.67; URGENT24 25.4; Voice Arena Monsoon 13.15; Voxpopuli-AA-Cleaned 5.73; Private (scripted) 11.87; Private (conversational) 25.06 |
| reson8/resonant-1 | 13-06-2026 | 06-11-2026 | 7 | 5.99 | – | AMI-Cleaned 8.22; Earnings22-Cleaned-AA-chunked 5.48; Gigaspeech-Cleaned 7.38; SPGISpeech 2.77; URGENT24 9.63; Voice Arena Monsoon 3.04; Voxpopuli-AA-Cleaned 2.19; Private (scripted) 2.96; Private (conversational) 12.26 |
| sophea/asr-k1 (preview) | 11-09-2026 | 02-11-2026 | 9 | 6.11 | – | AMI-Cleaned 6.28; Earnings22-Cleaned-AA-chunked 5.56; Gigaspeech-Cleaned 7.96; SPGISpeech 2.11; URGENT24 10.07; Voice Arena Monsoon 3.25; Voxpopuli-AA-Cleaned 3.35; Private (scripted) 2.86; Private (conversational) 13.56 |
| nvidia/Nemotron-3.5-Transcribe-30B-A4B | 28-10-2026 | 02-11-2026 | 8 | 6.1 | 472.62 | AMI-Cleaned 7.78; Earnings22-Cleaned-AA-chunked 5.25; Gigaspeech-Cleaned 7.18; SPGISpeech 1.91; URGENT24 10.94; Voice Arena Monsoon 3.63; Voxpopuli-AA-Cleaned 1.89; Private (scripted) 3.58; Private (conversational) 12.73 |
| microsoft/azure-speech-07-2026 | 11-09-2026 | 02-11-2026 | 4 | 5.72 | – | AMI-Cleaned 7.05; Earnings22-Cleaned-AA-chunked 5.2; Gigaspeech-Cleaned 7.48; SPGISpeech 2.17; URGENT24 9.9; Voice Arena Monsoon 3.0; Voxpopuli-AA-Cleaned 1.65; Private (scripted) 2.12; Private (conversational) 12.95 |
| zoom/scribe_v2_pro | 04-09-2026 | 28-10-2026 | 2 | 4.7 | – | AMI-Cleaned 6.08; Earnings22-Cleaned-AA-chunked 4.12; Gigaspeech-Cleaned 7.75; LS Clean 1.11; LS Other 2.24; SPGISpeech 1.36; URGENT24 7.99; Voice Arena Monsoon 3.0; Voxpopuli-AA-Cleaned 3.08; Private (scripted) 2.92; Private (conversational) 12.1 |
| nvidia/parakeet-ctc-1.1b | 20-05-2026 | 21-10-2026 | 43 | 7.4 | 4995.79 | AMI-Cleaned 12.23; Earnings22-Cleaned-AA-chunked 9.66; Gigaspeech-Cleaned 8.74; LS Clean 1.52; LS Other 3.23; SPGISpeech 3.53; URGENT24 14.88; Voice Arena Monsoon 5.23; Voxpopuli-AA-Cleaned 3.24; Private (scripted) 4.44; Private (conversational) 14.7 |
| zoom/scribe_v1 | 20-05-2026 | 02-10-2026 | 7 | 4.9 | – | AMI-Cleaned 6.94; Earnings22-Cleaned-AA-chunked 6.07; Gigaspeech-Cleaned 7.87; LS Clean 1.08; LS Other 2.09; SPGISpeech 1.43; Voice Arena Monsoon 3.77; Voxpopuli-AA-Cleaned 3.95; Private (scripted) 2.81; Private (conversational) 13.03 |
| reson8/resonant-1-flash | 13-06-2026 | 02-10-2026 | 5 | 4.79 | – | AMI-Cleaned 8.21; Earnings22-Cleaned-AA-chunked 5.48; Gigaspeech-Cleaned 7.38; LS Clean 0.95; LS Other 2.14; SPGISpeech 2.8; Voice Arena Monsoon 3.04; Voxpopuli-AA-Cleaned 2.19; Private (scripted) 2.99; Private (conversational) 12.72 |
| nvidia/parakeet-rnnt-0.6b | 20-05-2026 | 02-10-2026 | 50 | 6.9 | 5431.14 | AMI-Cleaned 14.34; Earnings22-Cleaned-AA-chunked 11.17; Gigaspeech-Cleaned 8.45; LS Clean 1.25; LS Other 2.65; SPGISpeech 2.88; Voice Arena Monsoon 5.35; Voxpopuli-AA-Cleaned 3.41; Private (scripted) 3.86; Private (conversational) 15.63 |
| microsoft/azure-speech-06-2026 | 24-06-2026 | 02-10-2026 | 8 | 4.91 | – | AMI-Cleaned 6.95; Earnings22-Cleaned-AA-chunked 5.59; Gigaspeech-Cleaned 7.26; LS Clean 1.19; LS Other 2.5; SPGISpeech 2.31; Voice Arena Monsoon 4.4; Voxpopuli-AA-Cleaned 3.87; Private (scripted) 2.27; Private (conversational) 12.75 |
| microsoft/Phi-4-multimodal-instruct | 20-05-2026 | 02-10-2026 | 32 | 5.72 | 162.53 | AMI-Cleaned 9.12; Earnings22-Cleaned-AA-chunked 7.09; Gigaspeech-Cleaned 7.79; LS Clean 1.35; LS Other 3.45; SPGISpeech 2.73; Voice Arena Monsoon 4.46; Voxpopuli-AA-Cleaned 4.18; Private (scripted) 2.81; Private (conversational) 14.26 |
| kyutai/stt-2.6b-en | 20-05-2026 | 02-10-2026 | 46 | 6.52 | 133.05 | AMI-Cleaned 10.52; Earnings22-Cleaned-AA-chunked 8.89; Gigaspeech-Cleaned 8.22; LS Clean 1.38; LS Other 3.99; SPGISpeech 1.87; Voice Arena Monsoon 6.13; Voxpopuli-AA-Cleaned 3.53; Private (scripted) 5.81; Private (conversational) 14.9 |
| ibm-granite/granite-speech-3.3-8b | 20-05-2026 | 02-10-2026 | 40 | 6.12 | 262.79 | AMI-Cleaned 7.7; Earnings22-Cleaned-AA-chunked 9.7; Gigaspeech-Cleaned 8.58; LS Clean 1.11; LS Other 2.52; SPGISpeech 3.54; Voice Arena Monsoon 4.41; Voxpopuli-AA-Cleaned 4.54; Private (scripted) 3.33; Private (conversational) 15.78 |
| ibm-granite/granite-speech-3.3-2b | 20-05-2026 | 02-10-2026 | 43 | 6.24 | 509.35 | AMI-Cleaned 7.8; Earnings22-Cleaned-AA-chunked 9.13; Gigaspeech-Cleaned 9.03; LS Clean 1.21; LS Other 2.85; SPGISpeech 3.5; Voice Arena Monsoon 4.82; Voxpopuli-AA-Cleaned 4.52; Private (scripted) 3.7; Private (conversational) 15.83 |
| bosonai/higgs-audio-v3-8b-stt-v2 | 20-05-2026 | 02-10-2026 | 37 | 6.0 | 136.69 | AMI-Cleaned 8.37; Earnings22-Cleaned-AA-chunked 11.73; Gigaspeech-Cleaned 7.09; LS Clean 0.96; LS Other 2.06; SPGISpeech 3.23; Voice Arena Monsoon 3.96; Voxpopuli-AA-Cleaned 2.94; Private (scripted) 4.13; Private (conversational) 15.57 |
| OpenMOSS-Team/MOSS-Transcribe-preview-2B | 29-06-2026 | 02-10-2026 | 34 | 5.82 | 150.76 | AMI-Cleaned 7.8; Earnings22-Cleaned-AA-chunked 8.37; Gigaspeech-Cleaned 6.69; LS Clean 1.15; LS Other 2.81; SPGISpeech 1.61; Voice Arena Monsoon 5.57; Voxpopuli-AA-Cleaned 4.88; Private (scripted) 4.84; Private (conversational) 14.47 |
| AutoArk-AI/Audio8-ASR-0.1B | 16-07-2026 | 02-10-2026 | 57 | 7.63 | 719.23 | AMI-Cleaned 11.0; Earnings22-Cleaned-AA-chunked 12.53; Gigaspeech-Cleaned 8.48; LS Clean 2.71; LS Other 6.6; SPGISpeech 3.73; Voice Arena Monsoon 6.18; Voxpopuli-AA-Cleaned 4.39; Private (scripted) 5.85; Private (conversational) 14.79 |
| AutoArk-AI/ARK-ASR-3B | 24-06-2026 | 02-10-2026 | 13 | 5.18 | 481.74 | AMI-Cleaned 7.89; Earnings22-Cleaned-AA-chunked 8.07; Gigaspeech-Cleaned 6.94; LS Clean 1.04; LS Other 2.37; SPGISpeech 2.46; Voice Arena Monsoon 3.48; Voxpopuli-AA-Cleaned 3.55; Private (scripted) 3.11; Private (conversational) 12.9 |
| AutoArk-AI/ARK-ASR-0.6B | 24-06-2026 | 02-10-2026 | 18 | 5.27 | 663.92 | AMI-Cleaned 8.61; Earnings22-Cleaned-AA-chunked 6.75; Gigaspeech-Cleaned 7.37; LS Clean 1.48; LS Other 3.44; SPGISpeech 2.63; Voice Arena Monsoon 3.43; Voxpopuli-AA-Cleaned 2.76; Private (scripted) 3.68; Private (conversational) 12.57 |
| zai-org/GLM-ASR-Nano-2512 | 20-05-2026 | 25-09-2026 | 39 | 5.98 | 334.38 | AMI-Cleaned 13.95; Earnings22-Cleaned-AA-chunked 7.29; Gigaspeech-Cleaned 8.02; LS Clean 1.7; LS Other 3.83; SPGISpeech 1.86; Voice Arena Monsoon 3.8; Voxpopuli-AA-Cleaned 2.05; Private (scripted) 3.68; Private (conversational) 13.67 |
| nvidia/parakeet-rnnt-1.1b | 20-05-2026 | 25-09-2026 | 48 | 6.43 | 4138.81 | AMI-Cleaned 14.02; Earnings22-Cleaned-AA-chunked 9.62; Gigaspeech-Cleaned 8.22; LS Clean 1.15; LS Other 2.12; SPGISpeech 2.56; Voice Arena Monsoon 4.76; Voxpopuli-AA-Cleaned 3.64; Private (scripted) 3.24; Private (conversational) 14.99 |
| nvidia/parakeet-ctc-0.6b | 20-05-2026 | 25-09-2026 | 55 | 6.93 | 5870.23 | AMI-Cleaned 13.09; Earnings22-Cleaned-AA-chunked 10.27; Gigaspeech-Cleaned 8.9; LS Clean 1.57; LS Other 3.42; SPGISpeech 3.47; Voice Arena Monsoon 5.33; Voxpopuli-AA-Cleaned 3.19; Private (scripted) 4.8; Private (conversational) 15.27 |
| nvidia/canary-1b-flash | 20-05-2026 | 25-09-2026 | 31 | 5.71 | 2128.68 | AMI-Cleaned 10.58; Earnings22-Cleaned-AA-chunked 6.79; Gigaspeech-Cleaned 8.19; LS Clean 1.2; LS Other 2.52; SPGISpeech 1.75; Voice Arena Monsoon 3.81; Voxpopuli-AA-Cleaned 4.17; Private (scripted) 4.84; Private (conversational) 13.21 |
| nvidia/canary-1b | 20-05-2026 | 25-09-2026 | 33 | 5.76 | 766.76 | AMI-Cleaned 10.87; Earnings22-Cleaned-AA-chunked 7.23; Gigaspeech-Cleaned 8.47; LS Clean 1.16; LS Other 2.54; SPGISpeech 1.86; Voice Arena Monsoon 4.08; Voxpopuli-AA-Cleaned 4.01; Private (scripted) 3.81; Private (conversational) 13.58 |
| nvidia/canary-180m-flash | 20-05-2026 | 25-09-2026 | 46 | 6.35 | 2489.29 | AMI-Cleaned 12.09; Earnings22-Cleaned-AA-chunked 8.33; Gigaspeech-Cleaned 8.87; LS Clean 1.52; LS Other 3.42; SPGISpeech 2.04; Voice Arena Monsoon 4.49; Voxpopuli-AA-Cleaned 3.57; Private (scripted) 5.34; Private (conversational) 13.82 |
| soundsgoodai/Zipformer-transducer-XL-290M | 13-06-2026 | 19-09-2026 | 56 | 7.38 | 141.07 | AMI-Cleaned 12.8; Earnings22-Cleaned-AA-chunked 8.99; Gigaspeech-Cleaned 9.21; LS Clean 1.68; LS Other 4.56; SPGISpeech 1.91; Voice Arena Monsoon 7.56; Voxpopuli-AA-Cleaned 4.08; Private (scripted) 5.93; Private (conversational) 17.12 |
| soundsgoodai/Zipformer-cr-ctc-transducer-XL-290M | 16-07-2026 | 19-09-2026 | 40 | 6.16 | 158.3 | AMI-Cleaned 10.28; Earnings22-Cleaned-AA-chunked 7.92; Gigaspeech-Cleaned 8.32; LS Clean 1.31; LS Other 3.01; SPGISpeech 1.64; Voice Arena Monsoon 5.58; Voxpopuli-AA-Cleaned 4.29; Private (scripted) 4.38; Private (conversational) 14.89 |
| usefulsensors/moonshine-tiny | 20-05-2026 | 04-09-2026 | 61 | 12.96 | 3839.49 | AMI-Cleaned 18.82; Earnings22-Cleaned-AA-chunked 21.17; Gigaspeech-Cleaned 12.6; LS Clean 4.08; LS Other 11.07; SPGISpeech 6.88; Voice Arena Monsoon 13.06; Voxpopuli-AA-Cleaned 6.52; Private (scripted) 12.09; Private (conversational) 23.36 |
| usefulsensors/moonshine-streaming-tiny | 20-05-2026 | 04-09-2026 | 62 | 13.75 | 4444.74 | AMI-Cleaned 16.95; Earnings22-Cleaned-AA-chunked 24.49; Gigaspeech-Cleaned 12.46; LS Clean 3.98; LS Other 11.55; SPGISpeech 5.71; Voice Arena Monsoon 15.61; Voxpopuli-AA-Cleaned 8.11; Private (scripted) 13.13; Private (conversational) 25.48 |
| nvidia/parakeet-tdt_ctc-110m | 20-05-2026 | 04-09-2026 | 49 | 6.94 | 6083.62 | AMI-Cleaned 12.69; Earnings22-Cleaned-AA-chunked 9.31; Gigaspeech-Cleaned 8.83; LS Clean 2.01; LS Other 4.72; SPGISpeech 2.26; Voice Arena Monsoon 5.63; Voxpopuli-AA-Cleaned 3.72; Private (scripted) 5.21; Private (conversational) 15.01 |
| modulate/vfast | 10-07-2026 | 28-08-2026 | 2 | 4.78 | – | AMI-Cleaned 6.72; Earnings22-Cleaned-AA-chunked 6.0; Gigaspeech-Cleaned 7.25; LS Clean 0.93; LS Other 1.91; SPGISpeech 2.41; Voice Arena Monsoon 3.4; Voxpopuli-AA-Cleaned 3.74; Private (scripted) 2.68; Private (conversational) 12.72 |
| usefulsensors/moonshine-streaming-small | 20-05-2026 | 25-08-2026 | 57 | 8.56 | 3145.02 | AMI-Cleaned 10.79; Earnings22-Cleaned-AA-chunked 13.93; Gigaspeech-Cleaned 9.03; LS Clean 2.07; LS Other 6.37; SPGISpeech 2.85; Voxpopuli-AA-Cleaned 3.76; Private (scripted) 7.6; Private (conversational) 20.62 |
| usefulsensors/moonshine-streaming-medium | 20-05-2026 | 25-08-2026 | 54 | 7.69 | 2633.75 | AMI-Cleaned 8.93; Earnings22-Cleaned-AA-chunked 11.4; Gigaspeech-Cleaned 8.1; LS Clean 1.67; LS Other 4.6; SPGISpeech 2.26; Voxpopuli-AA-Cleaned 3.37; Private (scripted) 9.76; Private (conversational) 19.11 |
| speechbrain/asr-conformer-largescaleasr | 20-05-2026 | 25-08-2026 | 59 | 9.78 | 72.36 | AMI-Cleaned 15.57; Earnings22-Cleaned-AA-chunked 19.45; Gigaspeech-Cleaned 9.7; LS Clean 1.83; LS Other 4.12; SPGISpeech 3.69; Voxpopuli-AA-Cleaned 4.06; Private (scripted) 5.51; Private (conversational) 24.1 |
| facebook/wav2vec2-large-960h-lv60-self | 20-05-2026 | 25-08-2026 | 65 | 13.82 | 2943.04 | AMI-Cleaned 25.83; Earnings22-Cleaned-AA-chunked 23.53; Gigaspeech-Cleaned 14.76; LS Clean 1.36; LS Other 3.33; SPGISpeech 7.81; Voxpopuli-AA-Cleaned 6.27; Private (scripted) 10.55; Private (conversational) 30.93 |
| facebook/mms-1b-all | 20-05-2026 | 25-08-2026 | 67 | 16.03 | 1909.99 | AMI-Cleaned 31.24; Earnings22-Cleaned-AA-chunked 26.52; Gigaspeech-Cleaned 17.15; LS Clean 3.14; LS Other 7.2; SPGISpeech 7.49; Voxpopuli-AA-Cleaned 5.1; Private (scripted) 11.81; Private (conversational) 34.58 |
| facebook/hubert-large-ls960-ft | 20-05-2026 | 25-08-2026 | 66 | 15.23 | 2959.21 | AMI-Cleaned 28.9; Earnings22-Cleaned-AA-chunked 25.91; Gigaspeech-Cleaned 16.02; LS Clean 1.55; LS Other 3.65; SPGISpeech 8.95; Voxpopuli-AA-Cleaned 7.78; Private (scripted) 11.2; Private (conversational) 33.1 |
| nyrahealth/CrisperWhisper | 20-05-2026 | 05-08-2026 | 41 | 7.0 | 33.25 | AMI-Cleaned 7.1; Earnings22 12.43; Gigaspeech-Cleaned 8.62; LS Clean 1.99; LS Other 3.95; SPGISpeech 1.94; Voxpopuli-AA-Cleaned 4.27; Private (scripted) 3.62; Private (conversational) 19.09 |
| nvidia/parakeet-tdt-1.1b | 20-05-2026 | 05-08-2026 | 43 | 7.1 | 4528.72 | AMI-Cleaned 12.87; Earnings22 13.25; Gigaspeech-Cleaned 7.9; LS Clean 1.05; LS Other 2.22; SPGISpeech 2.72; Voxpopuli-AA-Cleaned 3.62; Private (scripted) 3.35; Private (conversational) 16.89 |
| espnet/owsm_ctc_v3.2_ft_1B | 20-05-2026 | 05-08-2026 | 63 | 8.55 | 692.27 | AMI-Cleaned 13.88; Earnings22 12.82; Gigaspeech-Cleaned 10.14; LS Clean 2.17; LS Other 4.82; SPGISpeech 2.47; Voxpopuli-AA-Cleaned 4.45; Private (scripted) 6.92; Private (conversational) 19.24 |
| espnet/owsm_ctc_v3.1_1B | 20-05-2026 | 05-08-2026 | 64 | 8.76 | 816.21 | AMI-Cleaned 13.35; Earnings22 13.28; Gigaspeech-Cleaned 10.35; LS Clean 1.9; LS Other 4.65; SPGISpeech 2.64; Voxpopuli-AA-Cleaned 4.58; Private (scripted) 6.5; Private (conversational) 21.6 |
| efficient-speech/lite-whisper-large-v3-acc | 20-05-2026 | 05-08-2026 | 47 | 7.28 | 203.91 | AMI-Cleaned 13.69; Earnings22 10.69; Gigaspeech-Cleaned 8.48; LS Clean 1.63; LS Other 3.5; SPGISpeech 2.62; Voxpopuli-AA-Cleaned 3.35; Private (scripted) 4.06; Private (conversational) 17.53 |
| assemblyai/universal-3-pro | 20-05-2026 | 05-08-2026 | 15 | 5.98 | – | AMI-Cleaned 11.06; Earnings22 10.89; Gigaspeech-Cleaned 7.54; LS Clean 1.1; LS Other 2.27; SPGISpeech 1.52; Voxpopuli-AA-Cleaned 1.83; Private (scripted) 2.68; Private (conversational) 14.92 |
| aquavoice/avalon-v1-en | 20-05-2026 | 05-08-2026 | 23 | 6.19 | – | AMI-Cleaned 9.71; Earnings22 10.98; Gigaspeech-Cleaned 8.03; LS Clean 1.27; LS Other 2.87; SPGISpeech 1.88; Voxpopuli-AA-Cleaned 1.86; Private (scripted) 3.36; Private (conversational) 15.79 |
| Qwen/Qwen3-ASR-1.7B | 20-05-2026 | 05-08-2026 | 10 | 5.78 | 394.13 | AMI-Cleaned 8.31; Earnings22 9.88; Gigaspeech-Cleaned 7.22; LS Clean 1.24; LS Other 2.92; SPGISpeech 2.58; Voxpopuli-AA-Cleaned 3.01; Private (scripted) 2.9; Private (conversational) 13.95 |
| Qwen/Qwen3-ASR-0.6B | 20-05-2026 | 05-08-2026 | 30 | 6.41 | 438.74 | AMI-Cleaned 9.47; Earnings22 10.72; Gigaspeech-Cleaned 7.62; LS Clean 1.69; LS Other 3.97; SPGISpeech 2.74; Voxpopuli-AA-Cleaned 3.07; Private (scripted) 3.94; Private (conversational) 14.51 |
| usefulsensors/moonshine-base | 20-05-2026 | 24-07-2026 | 71 | 9.97 | 2766.87 | AMI-Cleaned 13.68; Earnings22 16.08; Gigaspeech-Cleaned 10.58; LS Clean 2.9; LS Other 7.62; SPGISpeech 4.96; Voxpopuli-AA-Cleaned 4.41; Private (scripted) 8.27; Private (conversational) 21.23 |
| speechbrain/asr-wav2vec2-librispeech | 20-05-2026 | 24-07-2026 | 78 | 14.82 | 3628.06 | AMI-Cleaned 27.1; Earnings22 26.61; Gigaspeech-Cleaned 15.07; LS Clean 1.38; LS Other 3.36; SPGISpeech 8.62; Voxpopuli-AA-Cleaned 6.81; Private (scripted) 11.39; Private (conversational) 33.07 |
| nvidia/stt_en_fastconformer_transducer_large | 20-05-2026 | 24-07-2026 | 68 | 9.26 | 6033.35 | AMI-Cleaned 16.35; Earnings22 17.71; Gigaspeech-Cleaned 10.67; LS Clean 1.31; LS Other 3.39; SPGISpeech 4.03; Voxpopuli-AA-Cleaned 4.31; Private (scripted) 5.8; Private (conversational) 19.79 |
| nvidia/stt_en_fastconformer_ctc_large | 20-05-2026 | 24-07-2026 | 69 | 9.34 | 6026.87 | AMI-Cleaned 16.12; Earnings22 17.75; Gigaspeech-Cleaned 10.89; LS Clean 1.58; LS Other 3.64; SPGISpeech 4.25; Voxpopuli-AA-Cleaned 3.77; Private (scripted) 5.72; Private (conversational) 20.37 |
| nvidia/stt_en_conformer_transducer_small | 20-05-2026 | 24-07-2026 | 72 | 10.64 | 5556.99 | AMI-Cleaned 17.19; Earnings22 17.18; Gigaspeech-Cleaned 12.26; LS Clean 2.38; LS Other 6.02; SPGISpeech 5.96; Voxpopuli-AA-Cleaned 4.29; Private (scripted) 8.77; Private (conversational) 21.73 |
| nvidia/stt_en_conformer_ctc_small | 20-05-2026 | 24-07-2026 | 74 | 11.6 | 6258.01 | AMI-Cleaned 17.8; Earnings22 18.13; Gigaspeech-Cleaned 13.17; LS Clean 3.12; LS Other 7.41; SPGISpeech 7.01; Voxpopuli-AA-Cleaned 4.6; Private (scripted) 10.07; Private (conversational) 23.08 |
| nvidia/stt_en_conformer_ctc_large | 20-05-2026 | 24-07-2026 | 63 | 8.54 | 5731.97 | AMI-Cleaned 13.2; Earnings22 14.95; Gigaspeech-Cleaned 10.18; LS Clean 1.66; LS Other 3.73; SPGISpeech 4.79; Voxpopuli-AA-Cleaned 3.73; Private (scripted) 6.28; Private (conversational) 18.3 |
| facebook/wav2vec2-large-robust-ft-libri-960h | 20-05-2026 | 24-07-2026 | 81 | 15.31 | 3058.37 | AMI-Cleaned 27.04; Earnings22 27.81; Gigaspeech-Cleaned 16.3; LS Clean 2.16; LS Other 4.74; SPGISpeech 9.27; Voxpopuli-AA-Cleaned 8.21; Private (scripted) 10.44; Private (conversational) 31.8 |
| facebook/wav2vec2-large-960h | 20-05-2026 | 24-07-2026 | 86 | 22.11 | 3614.35 | AMI-Cleaned 32.13; Earnings22 36.28; Gigaspeech-Cleaned 19.09; LS Clean 3.03; LS Other 6.53; SPGISpeech 13.31; Voxpopuli-AA-Cleaned 12.87; Private (scripted) 23.44; Private (conversational) 52.31 |
| facebook/wav2vec2-conformer-rope-large-960h-ft | 20-05-2026 | 24-07-2026 | 84 | 15.56 | 1722.51 | AMI-Cleaned 31.23; Earnings22 28.32; Gigaspeech-Cleaned 16.03; LS Clean 1.53; LS Other 3.46; SPGISpeech 8.61; Voxpopuli-AA-Cleaned 6.71; Private (scripted) 10.84; Private (conversational) 33.29 |
| facebook/wav2vec2-conformer-rel-pos-large-960h-ft | 20-05-2026 | 24-07-2026 | 83 | 15.53 | 1415.18 | AMI-Cleaned 31.38; Earnings22 28.85; Gigaspeech-Cleaned 15.87; LS Clean 1.38; LS Other 3.21; SPGISpeech 8.37; Voxpopuli-AA-Cleaned 6.88; Private (scripted) 10.6; Private (conversational) 33.27 |
| facebook/wav2vec2-base-960h | 20-05-2026 | 24-07-2026 | 88 | 25.65 | 3365.89 | AMI-Cleaned 35.41; Earnings22 41.41; Gigaspeech-Cleaned 22.3; LS Clean 2.76; LS Other 7.95; SPGISpeech 18.44; Voxpopuli-AA-Cleaned 15.16; Private (scripted) 27.78; Private (conversational) 59.65 |
| facebook/hubert-xlarge-ls960-ft | 20-05-2026 | 24-07-2026 | 79 | 15.03 | 1979.6 | AMI-Cleaned 28.15; Earnings22 27.25; Gigaspeech-Cleaned 15.77; LS Clean 1.5; LS Other 3.02; SPGISpeech 8.66; Voxpopuli-AA-Cleaned 7.33; Private (scripted) 10.69; Private (conversational) 32.88 |
| facebook/data2vec-audio-large-960h | 20-05-2026 | 24-07-2026 | 80 | 15.23 | 2373.81 | AMI-Cleaned 28.8; Earnings22 26.97; Gigaspeech-Cleaned 15.68; LS Clean 1.38; LS Other 3.44; SPGISpeech 8.35; Voxpopuli-AA-Cleaned 7.13; Private (scripted) 11.61; Private (conversational) 33.74 |
| facebook/data2vec-audio-base-960h | 20-05-2026 | 24-07-2026 | 87 | 23.0 | 2930.34 | AMI-Cleaned 37.29; Earnings22 40.89; Gigaspeech-Cleaned 21.39; LS Clean 2.19; LS Other 6.43; SPGISpeech 16.28; Voxpopuli-AA-Cleaned 12.76; Private (scripted) 24.45; Private (conversational) 45.28 |
| efficient-speech/lite-whisper-large-v3-turbo-acc | 20-05-2026 | 24-07-2026 | 50 | 7.58 | 327.05 | AMI-Cleaned 14.08; Earnings22 11.19; Gigaspeech-Cleaned 8.59; LS Clean 1.73; LS Other 4.08; SPGISpeech 2.66; Voxpopuli-AA-Cleaned 3.35; Private (scripted) 4.68; Private (conversational) 17.88 |
| efficient-speech/lite-whisper-large-v3-fast | 20-05-2026 | 24-07-2026 | 61 | 8.29 | 211.88 | AMI-Cleaned 16.53; Earnings22 12.13; Gigaspeech-Cleaned 9.02; LS Clean 1.8; LS Other 4.67; SPGISpeech 2.87; Voxpopuli-AA-Cleaned 2.65; Private (scripted) 5.72; Private (conversational) 19.18 |
| efficient-speech/lite-whisper-large-v3 | 20-05-2026 | 24-07-2026 | 48 | 7.44 | 211.53 | AMI-Cleaned 14.14; Earnings22 11.14; Gigaspeech-Cleaned 8.64; LS Clean 1.66; LS Other 3.87; SPGISpeech 2.56; Voxpopuli-AA-Cleaned 2.5; Private (scripted) 4.38; Private (conversational) 18.03 |
| facebook/mms-1b-fl102 | 20-05-2026 | 29-06-2026 | 81 | 31.58 | 1911.5 | AMI 71.28; Earnings22 42.47; Gigaspeech 34.1; LS Clean 13.93; LS Other 21.48; SPGISpeech 17.79; Voxpopuli 20.0 |
| revai/machine | 20-05-2026 | 13-06-2026 | 59 | 8.64 | – | AMI 10.99; Earnings22 12.69; Gigaspeech 9.78; LS Clean 4.44; LS Other 8.86; SPGISpeech 4.17; Voxpopuli 9.57 |
| revai/fusion | 20-05-2026 | 13-06-2026 | 39 | 7.73 | – | AMI 10.93; Earnings22 12.09; Gigaspeech 9.41; LS Clean 2.88; LS Other 6.23; SPGISpeech 4.05; Voxpopuli 8.53 |
| openai/whisper-tiny.en | 20-05-2026 | 13-06-2026 | 83 | 13.78 | 348.12 | AMI 24.24; Earnings22 19.12; Gigaspeech 14.08; LS Clean 5.66; LS Other 15.45; SPGISpeech 5.93; Voxpopuli 12.0 |
| openai/whisper-small.en | 20-05-2026 | 13-06-2026 | 68 | 9.24 | 268.91 | AMI 17.93; Earnings22 12.97; Gigaspeech 11.35; LS Clean 3.05; LS Other 7.25; SPGISpeech 3.6; Voxpopuli 8.5 |
| openai/whisper-medium.en | 20-05-2026 | 13-06-2026 | 60 | 8.66 | 182.13 | AMI 16.68; Earnings22 12.63; Gigaspeech 11.03; LS Clean 3.02; LS Other 5.85; SPGISpeech 3.33; Voxpopuli 8.06 |
| openai/whisper-large-v2 | 20-05-2026 | 13-06-2026 | 53 | 8.4 | 144.45 | AMI 16.74; Earnings22 12.05; Gigaspeech 10.67; LS Clean 2.83; LS Other 5.14; SPGISpeech 3.87; Voxpopuli 7.48 |
| openai/whisper-large | 20-05-2026 | 13-06-2026 | 57 | 8.52 | 143.76 | AMI 16.73; Earnings22 12.91; Gigaspeech 10.76; LS Clean 2.73; LS Other 5.54; SPGISpeech 3.2; Voxpopuli 7.76 |
| openai/whisper-base.en | 20-05-2026 | 13-06-2026 | 78 | 11.1 | 320.67 | AMI 21.13; Earnings22 15.09; Gigaspeech 12.83; LS Clean 4.25; LS Other 10.35; SPGISpeech 4.26; Voxpopuli 9.76 |
| microsoft/azure-speech-05-2026 | 13-06-2026 | 13-06-2026 | 1 | 5.32 | – | AMI 8.29; Earnings22 7.94; Gigaspeech 8.79; LS Clean 1.53; LS Other 2.84; SPGISpeech 2.59; Voxpopuli 5.28 |
| google/chirp_3 | 20-05-2026 | 13-06-2026 | 27 | 7.17 | – | AMI 11.8; Earnings22 10.58; Gigaspeech 9.67; LS Clean 2.04; LS Other 4.58; SPGISpeech 3.98; Voxpopuli 7.52 |
| google/chirp_2 | 20-05-2026 | 13-06-2026 | 23 | 6.88 | – | AMI 8.91; Earnings22 12.67; Gigaspeech 9.8; LS Clean 2.29; LS Other 5.06; SPGISpeech 2.4; Voxpopuli 7.03 |
| google/chirp | 20-05-2026 | 13-06-2026 | 65 | 8.93 | – | AMI 15.9; Earnings22 13.25; Gigaspeech 10.31; LS Clean 3.53; LS Other 6.38; SPGISpeech 4.23; Voxpopuli 8.92 |
| fixie-ai/ultravox-v0_6-llama-3_1-8b | 20-05-2026 | 13-06-2026 | 69 | 9.29 | 6.22 | AMI 21.53; Earnings22 15.35; Gigaspeech 9.82; LS Clean 2.11; LS Other 4.35; SPGISpeech 3.63; Voxpopuli 8.24 |
| elevenlabs/scribe_v1 | 20-05-2026 | 13-06-2026 | 30 | 7.4 | – | AMI 14.43; Earnings22 12.14; Gigaspeech 9.66; LS Clean 1.79; LS Other 3.31; SPGISpeech 3.3; Voxpopuli 7.2 |
| distil-whisper/distil-small.en | 20-05-2026 | 13-06-2026 | 67 | 9.14 | 331.89 | AMI 16.16; Earnings22 13.15; Gigaspeech 10.87; LS Clean 3.48; LS Other 7.73; SPGISpeech 3.82; Voxpopuli 8.79 |
| distil-whisper/distil-medium.en | 20-05-2026 | 13-06-2026 | 70 | 9.33 | 279.73 | AMI 16.12; Earnings22 12.99; Gigaspeech 11.3; LS Clean 3.69; LS Other 8.35; SPGISpeech 3.83; Voxpopuli 9.0 |
| distil-whisper/distil-large-v3 | 20-05-2026 | 13-06-2026 | 48 | 8.04 | 214.42 | AMI 15.16; Earnings22 11.79; Gigaspeech 10.08; LS Clean 2.54; LS Other 5.19; SPGISpeech 3.27; Voxpopuli 8.25 |
| distil-whisper/distil-large-v2 | 20-05-2026 | 13-06-2026 | 52 | 8.36 | 202.95 | AMI 14.67; Earnings22 12.19; Gigaspeech 10.32; LS Clean 2.94; LS Other 6.84; SPGISpeech 3.3; Voxpopuli 8.24 |
| abr-ai/asr-19m-v2-en-32b | 20-05-2026 | 13-06-2026 | 77 | 11.05 | 2862.63 | AMI 18.76; Earnings22 13.53; Gigaspeech 15.44; LS Clean 4.66; LS Other 11.16; SPGISpeech 3.94; Voxpopuli 9.88 |

### Inferences

- An "Open ASR Leaderboard average" is meaningless without the version date. Between May and December 2026 the same Qwen3-ASR-1.7B checkpoint read 6.25, 4.95, 5.40 and 6.15 purely through changes of test-set mix and normaliser. Any cross-document comparison should quote per-dataset WERs or pin the board version.
- The current composition is harder and more agent-relevant than the old one: read speech (LibriSpeech, Tedlium) is gone, and noisy (URGENT24), Indian-English (Monsoon) and private conversational audio are in. The private conversational column (11–19% for every system) is the best single predictor on this board of call-like audio.
- The gap between the best open and best proprietary systems is small on English short-form (4.97 versus 4.47) and on long-form (9.0 versus 8.19), but the open leaders are offline encoder-decoder or LLM-decoder models. The streaming-native open models are 2.5 to 6 points worse on the same sets (7.47 and 11.09), which is the price of low-latency decoding that this board does not otherwise show.
- RTFx here is offline batch throughput on one H200. It ranks compute cost, not streaming latency or concurrent-stream capacity, and it is not comparable with RTFx measured on other GPUs (section 7).
- On the multilingual track the ranking rule (average rank over covered languages) explains why whisper-large-v3 is the best-ranked open model at rank 8 despite a 15.76 average error rate: it covers all 16 languages, while Cohere Transcribe 2.0 has the lowest open error rate (3.7) over only 11.

### Gaps

- The source of the "6.14%" figure was not found: no board version prints it. The nearest values are 6.15 and 6.16 (unrounded 9-set mean 6.153), so a truncation by the quoting site is plausible but unverified.
- The result datasets behind the Space are private; numbers were read through the Space's API, so per-utterance outputs and confidence intervals could not be inspected.
- Board versions before 20 May 2026 were not read.
- Kyutai STT, Moonshine, Canary-Qwen 2.5B and Distil-Whisper have no row on the current 9-set composition; only last-seen values on older compositions exist. Their current-composition scores could be produced only by re-running the harness.
- Deepgram is not on any track of the board, and Soniox appears only on the multilingual track, so the board cannot be used to compare open models with those two vendors on English.

## 2. Pipecat's STT benchmark: time to final transcript and semantic WER for every service, methodology, and how to rerun it against a self-hosted model

### Takeaway

Pipecat has published two snapshots: "Benchmark 02 · August 2026" on the website (24 models, including the only two open-weight rows, NVIDIA Nemotron 3.0 ASR English at 1.95% pooled semantic WER / 221 ms median TTFS and Nemotron 3.5 multilingual at 4.58% / 236 ms, both self-hosted) and the repository README measured 23–26 November 2026 (27 hosted models, no self-hosted open row; best 0.35% pooled WER). The harness is BSD 2-Clause and already ships factories for local Whisper and self-hosted NVIDIA models, so a self-hosted model can be added with one factory function and rerun with five CLI commands.

### Cited Findings

#### Benchmark record

| Field | Value |
|---|---|
| Name | Pipecat STT benchmark (`pipecat-ai/stt-benchmark`; website "Benchmark 02 · August 2026") |
| Operator | The Pipecat team (framework maintainers). The site carries the banner "The Pipecat team is joining Deepgram and staying open source and vendor neutral"; the Krisp tracker labels this board vendor-run. Deepgram is one of the ranked vendors |
| What it measures | Streaming STT as used in a voice agent: semantic WER (an LLM judge counts only meaning-changing errors) and TTFS, time to final segment |
| Audio | 1,000 short utterances drawn from `pipecat-ai/smart-turn-data-v3.1-train`; English only; single speaker |
| Snapshots | Website: August 2026. README: measured 23–26 November 2026, with the Deepgram row re-measured on 16 December 2026 |
| Open? | Harness BSD 2-Clause; benchmark audio published as `pipecat-ai/stt-benchmark-data` (CC BY 4.0) |

- Website snapshot label, 24 models from 15 vendors, the Pareto-frontier marker (◆, seven models that no other model beats on both pooled WER and median TTFS), and the statement that NVIDIA Nemotron 3.0 ASR "anchors the fast end at a 221 ms median and the lowest P99 of any model, 252 ms, for 1.95% pooled WER" — [Source](https://www.pipecat.ai/benchmarks/speech-to-text)
- TTFS definition: arrival time of the final transcription frame minus the speaker's speech-end time, taken as the VAD stopped-speaking frame less its configured `stop_secs` hangover. "The two NVIDIA Nemotron rows were run self-hosted, so their TTFS carries no public-network round trip and does not compare directly with the hosted services" — [Source](https://www.pipecat.ai/benchmarks/speech-to-text)
- Vendor-neutrality banner (Pipecat team joining Deepgram) — [Source](https://www.pipecat.ai/benchmarks/speech-to-text); the Krisp tracker labels the Pipecat board vendor-run — [Source](https://voice-ai-newsletter.krisp.ai/p/real-time-speech-to-text-tracker)
- November run conditions: 23–26 November 2026, one AWS c7i.4xlarge in us-west-2, pipecat 1.17.0, commit `b4bda7089cf60e629a5fdbd0818484a1af00f499`, judge `claude-sonnet-5-5` at medium effort; the two NVIDIA Nemotron models "run locally and were not re-measured" — [Source](https://github.com/pipecat-ai/stt-benchmark)
- Stated resolution limits: WER differences under about 0.25 percentage points are within the confidence interval, and medians within about 15 ms cannot be ranked. The benchmark does not measure a service's own turn detection, non-English speech, long-form audio or multi-speaker audio — [Source](https://github.com/pipecat-ai/stt-benchmark)
- Licence BSD 2-Clause — [Source](https://github.com/pipecat-ai/stt-benchmark); the benchmark audio `pipecat-ai/stt-benchmark-data` is listed as CC BY 4.0 by Bluejay, which reuses it — [Source](https://research.getbluejay.ai/benchmarks/mistt/datasets)

#### Snapshot 1: website, "Benchmark 02 · August 2026" (24 models)

Source for every row: [Source](https://www.pipecat.ai/benchmarks/speech-to-text). The two NVIDIA rows are the only open-weight, self-hosted entries; their TTFS has no network leg.

| # | Model (◆ as printed on the page) | Transcripts | Perfect | WER mean | Pooled WER | TTFS P50 ms | TTFS P95 ms | TTFS P99 ms |
|---|---|---|---|---|---|---|---|---|
| 01 | AssemblyAI universal-3-6-pro ◆ | 99.9% | 87.0% | 1.06% | 0.96% | 307 | 401 | 498 |
| 02 | AssemblyAI universal-3-5-pro ◆ | 99.9% | 84.7% | 1.44% | 1.22% | 282 | 354 | 393 |
| 03 | AssemblyAI u3-rt-pro | 99.8% | 83.9% | 1.74% | 1.34% | 335 | 534 | 613 |
| 04 | AssemblyAI universal-streaming-english | 99.8% | 66.8% | 3.49% | 3.02% | 256 | 362 | 417 |
| 05 | AWS | 100.0% | 77.4% | 1.68% | 1.75% | 1,136 | 1,527 | 1,897 |
| 06 | Azure | 100.0% | 82.9% | 1.21% | 1.18% | 1,016 | 1,345 | 1,791 |
| 07 | Cartesia ink-2 | 100.0% | 84.2% | 1.47% | 1.25% | 299 | 328 | 1,584 |
| 08 | Cartesia ink-whisper | 99.9% | 60.5% | 3.92% | 4.36% | 266 | 364 | 898 |
| 09 | Deepgram nova-3-general ◆ | 99.8% | 76.5% | 1.71% | 1.62% | 247 | 298 | 326 |
| 10 | ElevenLabs scribe_v2_realtime | 99.7% | 81.3% | 3.16% | 3.12% | 281 | 348 | 407 |
| 11 | Google gemini-3.5-transcribe-live | 99.9% | 78.0% | 2.24% | 2.24% | 458 | 532 | 599 |
| 12 | Google latest-long | 100.0% | 69.0% | 2.84% | 2.85% | 878 | 1,155 | 1,570 |
| 13 | Gradium default | 99.8% | 65.1% | 3.56% | 3.71% | 570 | 596 | 622 |
| 14 | Meta muse-voice-transcribe-1.0 ◆ | 99.9% | 89.2% | 0.97% | 0.83% | 392 | 1,292 | 1,922 |
| 15 | Mistral voxtral-mini-transcribe-realtime-2602 | 99.3% | 68.8% | 4.44% | 4.97% | 525 | 973 | 1,913 |
| 16 | NVIDIA Nemotron 3.0 ASR (en) ◆ | 100.0% | 76.1% | 1.90% | 1.95% | 221 | 238 | 252 |
| 17 | NVIDIA Nemotron 3.5 ASR (multilingual) | 99.6% | 62.0% | 4.54% | 4.58% | 236 | 253 | 266 |
| 18 | OpenAI gpt-4o-transcribe | 99.3% | 75.9% | 3.24% | 3.06% | 637 | 965 | 1,655 |
| 19 | OpenAI gpt-realtime-whisper | 100.0% | 72.5% | 2.92% | 2.73% | 740 | 878 | 1,080 |
| 20 | Smallest AI pulse | 100.0% | 72.4% | 2.30% | 2.37% | 398 | 533 | 1,593 |
| 21 | Soniox stt-rt-v5 ◆ | 99.8% | 83.3% | 1.34% | 1.27% | 260 | 305 | 313 |
| 22 | Soniox stt-rt-v4 ◆ | 99.8% | 84.1% | 1.25% | 1.29% | 249 | 281 | 310 |
| 23 | Speechmatics linden-1 | 99.5% | 84.5% | 1.21% | 1.05% | 369 | 438 | 690 |
| 24 | Speechmatics | 99.7% | 83.2% | 1.40% | 1.07% | 495 | 676 | 736 |

#### Snapshot 2: repository README, measured 23–26 November 2026 (27 hosted models)

Source for every row: [Source](https://github.com/pipecat-ai/stt-benchmark). No open-weight self-hosted row was measured in this snapshot.

| Vendor | Model | Transcripts | Perfect | WER Mean | Pooled WER | TTFS Median | TTFS P95 | TTFS P99 |
|--------|-------|-------------|---------|----------|------------|-------------|----------|----------|
| AssemblyAI | assemblyai-stt-3-7-realtime-agent | 100.0% | 91.9% | 0.63% | 0.60% | 289ms | 412ms | 514ms |
| AssemblyAI | universal-3-5-pro | 100.0% | 89.5% | 0.79% | 0.66% | 362ms | 547ms | 661ms |
| AssemblyAI | universal-3-6-pro | 100.0% | 90.5% | 0.74% | 0.62% | 308ms | 399ms | 440ms |
| AWS | N/A | 100.0% | 79.9% | 1.26% | 1.32% | 736ms | 1062ms | 1392ms |
| Azure | N/A | 100.0% | 83.0% | 1.05% | 1.03% | 945ms | 1134ms | 1650ms |
| Cartesia | ink-2 | 99.9% | 88.1% | 0.74% | 0.72% | 264ms | 285ms | 298ms |
| Deepgram | nova-3-general | 100.0% | 83.3% | 1.10% | 1.03% | 271ms | 349ms | 372ms |
| ElevenLabs | scribe_v3_live | 99.9% | 89.4% | 0.77% | 0.74% | 280ms | 302ms | 315ms |
| ElevenLabs | scribe_v2_realtime | 99.9% | 86.2% | 1.20% | 1.31% | 275ms | 292ms | 307ms |
| Google | Gemini Transcribe Live 1 | 99.8% | 93.6% | 0.51% | 0.35% | 425ms | 506ms | 562ms |
| Google | gemini-3.5-transcribe-live | 99.9% | 84.6% | 1.26% | 1.28% | 461ms | 533ms | 593ms |
| Google | latest-long | 100.0% | 69.0% | 2.54% | 2.52% | 798ms | 946ms | 1246ms |
| Gradium | default | 99.8% | 71.7% | 2.15% | 2.06% | 520ms | 532ms | 535ms |
| Meta | muse-voice-transcribe-1.0 | 100.0% | 88.8% | 0.91% | 0.74% | 360ms | 1106ms | 1825ms |
| Mistral | voxtral-mini-transcribe-realtime-2602 | 99.9% | 76.1% | 2.65% | 2.97% | 616ms | 783ms | 938ms |
| OpenAI | gpt-4o-transcribe | 99.9% | 82.4% | 2.11% | 2.05% | 782ms | 1058ms | 1298ms |
| OpenAI | gpt-realtime-whisper | 100.0% | 81.5% | 1.42% | 1.51% | 759ms | 934ms | 1097ms |
| Rime | N/A | 99.9% | 85.1% | 1.09% | 1.10% | 257ms | 294ms | 333ms |
| Smallest AI | pulse | 100.0% | 79.0% | 1.43% | 1.32% | 252ms | 732ms | 1090ms |
| Soniox | stt-rt-v6 | 100.0% | 87.9% | 0.78% | 0.73% | 287ms | 350ms | 360ms |
| Soniox | stt-rt-v4 | 100.0% | 85.0% | 1.02% | 1.00% | 280ms | 348ms | 360ms |
| Soniox | stt-rt-v5 | 100.0% | 84.5% | 1.03% | 1.03% | 282ms | 346ms | 360ms |
| Speechmatics | linden-1 | 99.9% | 85.4% | 0.99% | 0.84% | 345ms | 386ms | 404ms |
| xAI | grok-voice-transcribe-2.0 | 99.8% | 90.7% | 0.83% | 0.58% | 1126ms | 1608ms | 1948ms |
| Zoom | zoom-scribe-en | 100.0% | 92.2% | 0.56% | 0.48% | 305ms | 392ms | 436ms |
| Zoom | zoom-scribe-en-pro | 99.9% | 93.4% | 0.57% | 0.43% | 391ms | 586ms | 675ms |
| Zoom | zoom-scribe-multilingual | 99.9% | 88.9% | 0.78% | 0.71% | 375ms | 553ms | 637ms |

- The repository's `results/history.csv` keeps the original November Deepgram nova-3-general row (79.2% perfect, 1.35% mean and pooled WER, TTFS 289 / 371 / 420 ms); the README row (83.3%, 1.10% / 1.03%, 271 / 349 / 372 ms) is the 16 December re-measurement — [Source](https://github.com/pipecat-ai/stt-benchmark/blob/main/results/history.csv)

#### Conflicts between snapshots and reruns

| System | Website, Aug 2026 (pooled WER / TTFS P50) | README, Nov 2026 | Soniox rerun (vendor-run) |
|---|---|---|---|
| NVIDIA Nemotron 3.0 ASR (en), self-hosted, open weights | 1.95% / 221 ms | not re-measured | 1.95%† / 221 ms (same values, marked †) |
| NVIDIA Nemotron 3.5 ASR (multilingual), self-hosted, open weights | 4.58% / 236 ms | not re-measured | 4.58%† / 236 ms |
| Mistral voxtral-mini-transcribe-realtime-2602 (hosted) | 4.97% / 525 ms | 2.97% / 616 ms | 5.11% / 525 ms |
| AssemblyAI universal-3-6-pro | 0.96% / 307 ms | 0.62% / 308 ms | mean 0.89% |
| Deepgram nova-3-general | 1.62% / 247 ms | 1.35% / 289 ms (Nov), 1.03% / 271 ms (16 Dec) | mean 1.32% / 247 ms |
| Soniox stt-rt-v6 | not listed | 0.73% / 287 ms | 0.71% / 266 ms |
| ElevenLabs scribe_v2_realtime | 3.12% / 281 ms | 1.31% / 275 ms | mean 3.05% |

- August and November columns — [Source](https://www.pipecat.ai/benchmarks/speech-to-text) and [Source](https://github.com/pipecat-ai/stt-benchmark)
- Soniox reruns the Pipecat benchmark on its own site (vendor-run): stt-rt-v6 0.74% mean / 0.71% pooled, 88.8% perfect, TTFS 266 / 324 / 343 ms; Meta Muse 0.80% mean; AssemblyAI universal-3-6-pro 0.89%; Azure 0.98%; Speechmatics linden-1 1.11%; Deepgram nova-3 1.32% at 247 ms; NVIDIA Nemotron 3.0 ASR (en) 1.90%† mean / 1.95%† pooled, 76.1% perfect, 221 / 238 / 252 ms; Gemini 3.5 Live 1.93%; scribe_v2_realtime 3.05%; voxtral-mini-realtime-2602 4.49% mean / 5.11% pooled at 525 ms; NVIDIA Nemotron 3.5 ASR (multilingual) 4.54%† / 4.58%†, 62.0% perfect, 236 / 253 / 266 ms — [Source](https://soniox.com/benchmarks)
- AssemblyAI's benchmark page reproduces the August Pipecat table (read by them on 28 September 2026) — [Source](https://www.assemblyai.com/benchmarks)

#### How to rerun it, including against a self-hosted model

- Commands: `uv sync`; `uv run stt-benchmark download --num-samples 100`; `uv run stt-benchmark run --services <key>` (options `--limit`, `--vad-stop-secs 0.3`, `--concurrency`); `uv run stt-benchmark ground-truth` (reference transcripts via Gemini); `uv run stt-benchmark wer` (Claude judge computes semantic WER); `uv run stt-benchmark report` — [Source](https://github.com/pipecat-ai/stt-benchmark)
- Adding a model: write a factory in `src/stt_benchmark/services.py` that returns a Pipecat `STTService`, add an entry to `STT_SERVICES`, and add the key to the `ServiceName` enum in `models.py`. The registry already contains `whisper` (local `WhisperSTTService`), `nvidia`, `nvidia_sagemaker`, `groq`, `fal` and `sarvam`, none of which has a published row — [Source](https://github.com/pipecat-ai/stt-benchmark)

### Inferences

- The only Pipecat evidence for open models is the August pair of NVIDIA rows. On accuracy the English Nemotron model (1.95%) was mid-table among hosted streaming APIs in August (better than Google latest-long, OpenAI, ElevenLabs scribe_v2_realtime, Gradium and Cartesia ink-whisper; about twice the error of the leaders at 0.83–1.05%). Its latency advantage (221 ms, P99 252 ms) is partly an artefact of having no network leg.
- Every hosted model that appears in both snapshots improved between August and November (for example the same AssemblyAI universal-3-6-pro 0.96% → 0.62%, hosted Voxtral realtime 4.97% → 2.97%, ElevenLabs scribe_v2_realtime 3.12% → 1.31%). Models did not all improve by a third in three months, so the judge or scoring pipeline almost certainly changed between runs. The August Nemotron numbers must not be compared with November rows; a fair comparison needs a rerun under the current harness.
- The hosted Voxtral realtime row is the nearest proxy for the open Voxtral Mini 4B Realtime weights: accuracy in the lower third of the table and median TTFS above 500 ms in both snapshots.
- Because the harness accepts any Pipecat `STTService`, this is the cheapest benchmark to reproduce for the stack being documented: the same 1,000 clips, semantic WER and TTFS can be produced for a self-hosted Nemotron, Parakeet, Whisper or Qwen3-ASR service running in the same region as the hosted comparisons.

### Gaps

- No published Pipecat number exists for any self-hosted open model under the November harness, and none at all for Whisper, Parakeet, Kyutai, Moonshine or Qwen3-ASR.
- The judge model used for the August website snapshot was not captured, so the cause of the August-to-November shift is inferred, not documented.
- The meaning of the "†" on Soniox's Nemotron rows was not captured from the page.
- Hardware used for the self-hosted NVIDIA rows was not found on the page.

## 3. Artificial Analysis speech-to-text index and the other comparison sites (independent and vendor-run)

### Takeaway

Fifteen further public comparisons were read; the independent ones that include open-weight models are Artificial Analysis, Voice Arena (three boards), Bluejay MISTT, Coval, Treble FFASR and Real-STT Bench, and they agree that the best open offline models (Cohere Transcribe 2.0, SOV-Transcribe-1, NVIDIA Nemotron 3.5 Transcribe, Voxtral Small) are within about 0.1–0.7 WER points of the best commercial systems on clean and conversational English, while open streaming models trail the best commercial streaming systems by 3.4–6.5 points on Artificial Analysis and MISTT and by 10.5–15.4 points on Real-STT Bench. Vendor-run pages (Picovoice, Soniox, Deepgram, Gladia, AssemblyAI) are listed and flagged; each ranks its own product first on its own data.

### Cited Findings

#### Register of comparison sites read

| Benchmark | Operator; sells competing STT? | Measures (metric, audio, streaming or offline) | Snapshot read | Data and harness open? |
|---|---|---|---|---|
| Artificial Analysis Speech-to-Text (AA-WER v2.2) | Artificial Analysis, benchmarking firm; independent | AA-WER = 50% AA-AgentTalk (proprietary, 469 samples) + 25% VoxPopuli-Cleaned-AA + 25% Earnings22-Cleaned-AA; speed factor; price per 1,000 minutes; measured through hosted APIs; separate streaming board | Live page, 25 Dec 2026; methodology v2.2 | Two cleaned public sets on the Hub; AgentTalk private; no public harness found |
| Voice Arena Conversational ASR Bench | Voice Arena (data and evaluation company); independent | OI-WER (US English, Hindi) and Semantic WER (Indian English, Brazilian Portuguese, Romanian) on single-channel segments of dual-channel phone calls; 80.6 h, 7,951 speakers; streaming APIs fed 100 ms chunks in real time | Live CSVs, 25 Dec 2026 | Scorers open on PyPI/GitHub; 70.8 h of the audio private, public Monsoon sets on the Hub |
| Voice Arena Entity Bench | Voice Arena; independent | Task success rate and entity accuracy on 677 entity-dense sentences × 7 English accents | 23 Dec 2026 | Harness and dataset public |
| Voice Arena Far-Field Bench | Voice Arena; independent | OI-WER on 1,526 clips (2.5 h) recorded at 1.5–1.9 m with household noise at three SNR bands | Live, 25 Dec 2026 | Not established |
| Bluejay MISTT | Bluejay Labs (voice-agent testing); independent | WER on 2,999 clean clips (7.06 h) plus four telephony/noise degradations of 100 clips; TTFS, TTFT, hallucination rate, partial stability; batch and streaming | v0 of Oct 2026, updated 8 Dec 2026 | Source clips are public datasets; harness repository not found |
| Coval benchmarks | Coval (voice-agent evaluation); independent | WER after Whisper normaliser on eight condition sets (clean, accents, noise gaps, reverb, far-field, clipping, phone codec, Pipecat conversational); TTFS from a shared VAD anchor; TTFT; streaming APIs only | Live, 25 Dec 2026 (24-hour and 30-day views) | Runner, manifests and methodology Apache-2.0 |
| Picovoice speech-to-text-benchmark | Picovoice; vendor-run (sells Cheetah and Leopard) | WER on LibriSpeech, TED-LIUM, Common Voice; punctuation error rate; CPU core-hours; word emission latency; peak memory; nine languages | README, undated, read 25 Dec 2026 | Apache-2.0 repository, public datasets |
| Treble FFASR | Treble Technologies (room-acoustics simulation); independent | Far-field WER in simulated and measured rooms; only open Hub models | Live, 25 Dec 2026 | Space code public; test audio private (results in section 5) |
| Real-STT Bench | People Make Things, Inc.; independent | WER on 24 h 57 min of unscripted multi-party English calls; pre-recorded and streaming | Updated 28 Nov 2026, methodology v1 | Private data; access by request |
| ISSEN Multilingual STT Bench | ISSEN; classed independent by Krisp | "Meaning" score, code-switching score, P50/P90 latency over 25 languages on short, code-switched, poor-network clips | Measured 21 Dec 2026 | Private |
| Voice Writer leaderboard | Voice Writer (dictation app); states it is independent | Formatted and raw WER on clean, noisy, accented and specialist speech, 1–2 minute clips | Last updated Oct 2025 (stale) | Not open |
| TypeWhisper STT benchmark | TypeWhisper (dictation app with its own engine); independence not assessed | WER in 8 languages, punctuation, digits, speed, price; 135 models, 5,361 clips | Latest run 22 Dec 2026 | Raw results on GitHub |
| Argmax OpenBench | Argmax; vendor-run (sells an on-device speech SDK) | Streaming WER and latency, keyword recognition, speaker-attributed WER on CallHome and Earnings21 | Runs dated Aug 2025 – Aug 2026 | Public repository |
| Krisp real-time STT tracker | Krisp; aggregator run by a vendor (Krisp's own real-time STT is on Coval) | Collates 13 third-party benchmarks with independence labels | Updated 21 Dec 2026 | Data CC BY 4.0 |
| Soniox, Deepgram, Gladia, AssemblyAI benchmark pages | The vendors themselves; vendor-run | Each vendor's own WER and latency comparisons | Read 25 Dec 2026 | Partly (Gladia normaliser open source) |
| AIMultiple "28 models on noisy audio" | AIMultiple (research firm) | WER on noisy audio | Undated | Not established |

- Artificial Analysis composition, speed-factor definition (audio duration ÷ API response time, median over seven days on ten-minute audio), price metric and version history (v1.0 September 2025, v2.0 February 2026, v2.1 April 2026, v2.2 May 2026 with the streaming board; normaliser changes in December 2026) — [Source](https://artificialanalysis.ai/speech-to-text)
- Voice Arena methodology (80.6 h, 70.8 h private, 7,951 speakers, single-channel segments of dual-channel phone calls, 100 ms real-time chunks plus 1 s trailing silence for streaming APIs, scorers `voi-oiwer`, `oiwer-en`, `va-semantic-wer`, judge Gemini 3.6 Flash) — [Source](https://voicearena.com/stt-methodology); scorer paper — [Source](https://arxiv.org/abs/2610.26776)
- Bluejay MISTT method: 2,999 clips of 2–15 s (7.06 h, 65,106 reference words), single speaker, 16 kHz, −20 dBFS, SHA-256 pinned: 1,000 from `pipecat-ai/stt-benchmark-data`, 1,000 from PriMock57, 999 from VoxPopuli in five languages. Degradations on 100 English clips, each scored against its clean original: Light = 300–3,400 Hz band-pass plus G.711 μ-law at 8 kHz; Moderate = noise at 15 dB SNR, Opus 8 kbps narrowband and 2% bursty packet loss; Severe = G.711 line, 5% loss and noise at 10 dB SNR; Crosstalk = an intelligible competing talker. Clean run on one AWS c7i.8xlarge in us-west-2 — [Source](https://research.getbluejay.ai/benchmarks/mistt/methodology)
- Coval method: frozen, SHA-256-pinned clips normalised to −20 dBFS; 284 FLEURS clips per WildASR condition, 845 accent clips, 897 conversational turns from Pipecat's data; TTFS runs from a shared VAD end-of-speech anchor to the final transcript and excludes endpointing wait; WER uses jiwer and the Whisper English normaliser; workers run in us-east-1 — [Source](https://benchmarks.coval.ai/overview) and [Source](https://github.com/coval-ai/benchmarks)
- Krisp's tracker lists 13 benchmarks with independence labels (Artificial Analysis, Coval, Bluejay, Voice Arena, Hugging Face, ISSEN, Roark and Real-STT independent; Pipecat, TestMu/Cekura, Speko and AssemblyAI vendor-run) and reports that accuracy rankings agree best between Coval and Bluejay (Spearman 0.91) while latency rankings agree poorly (Artificial Analysis versus Coval 0.32) — [Source](https://voice-ai-newsletter.krisp.ai/p/real-time-speech-to-text-tracker)

#### Artificial Analysis: AA-WER v2.2, all models with a score (model level)

"Weights" is Artificial Analysis's own flag. Open models are measured through a hosting provider, so the score includes that host's preprocessing and chunking. Source for every row: [Source](https://artificialanalysis.ai/speech-to-text).

| # | Model | Creator | Weights | AA-WER % | AA-AgentTalk % | VoxPopuli-Cleaned-AA % | Earnings22-Cleaned-AA % |
|---|---|---|---|---|---|---|---|
| 1 | Seed ASR 2.5 | ByteDance Seed | proprietary | 1.59 | 1.69 | 1.31 | 1.67 |
| 2 | Fun-Realtime-ASR-preview | Alibaba | proprietary | 1.67 | 1.89 | 1.14 | 1.75 |
| 3 | Scribe v3, ElevenLabs | ElevenLabs | proprietary | 1.87 | 1.38 | 1.44 | 3.29 |
| 4 | MAI-Transcribe-2.5 | Microsoft AI | proprietary | 1.88 | 1.54 | 1.33 | 3.12 |
| 5 | Xing-Audio4.0-ASR-Preview | China Telecom AI | proprietary | 1.93 | 2.27 | 0.84 | 2.34 |
| 6 | Mistral Voxtral Small Transcribe 3.1 | Mistral | proprietary | 1.96 | 1.41 | 1.30 | 3.72 |
| 7 | MAI-Transcribe-2 | Microsoft AI | proprietary | 1.97 | 1.76 | 1.43 | 2.95 |
| 8 | Zoom Scribe V2.1 Pro | Zoom | proprietary | 1.98 | 1.36 | 1.61 | 3.57 |
| 9 | Mistral Voxtral Mini Transcribe 3.1 | Mistral | proprietary | 1.98 | 1.59 | 1.33 | 3.41 |
| 10 | Scribe v2, ElevenLabs | ElevenLabs | proprietary | 2.11 | 1.44 | 1.68 | 3.91 |
| 11 | Gemini Transcribe 1 | Google | proprietary | 2.14 | 1.53 | 1.46 | 4.04 |
| 12 | SOV-Transcribe-1, Salesforce | Salesforce | open weights | 2.17 | 1.59 | 1.47 | 4.02 |
| 13 | Grok Voice Transcribe 2.0 | SpaceXAI | proprietary | 2.23 | 2.25 | 1.23 | 3.20 |
| 14 | MAI-Transcribe-1.5 | Microsoft AI | proprietary | 2.29 | 1.88 | 1.54 | 3.88 |
| 15 | AssemblyAI-STT-3.7 | AssemblyAI | proprietary | 2.44 | 1.58 | 1.49 | 5.09 |
| 16 | StepAudio 3 ASR | StepFun | proprietary | 2.46 | 1.99 | 1.59 | 4.29 |
| 17 | Gemini 3.5 Transcribe | Google | proprietary | 2.54 | 1.82 | 1.67 | 4.85 |
| 18 | Azure AI Speech LLM 11-2026 | Microsoft | proprietary | 2.56 | 1.96 | 1.50 | 4.84 |
| 19 | Rumble-2 | Reson8 | proprietary | 2.62 | 1.88 | 2.29 | 4.43 |
| 20 | Zoom Scribe V2 Pro | Zoom | proprietary | 2.68 | 1.72 | 3.15 | 4.16 |
| 21 | Mistral Voxtral Small | Mistral | open weights | 2.69 | 2.18 | 1.69 | 4.74 |
| 22 | Gemini 3.1 Pro Preview (High) | Google | proprietary | 2.74 | 1.43 | 1.75 | 6.36 |
| 23 | Nemotron 3.5 Transcribe | NVIDIA | open weights | 2.76 | 1.73 | 1.95 | 5.63 |
| 24 | Gemini 3 Flash (High), Google | Google | proprietary | 2.79 | 1.88 | 2.25 | 5.17 |
| 25 | Soniox v6 Async | Soniox | proprietary | 2.86 | 2.63 | 2.15 | 4.05 |
| 26 | Yoob ASR Pro v1 | Yoob | proprietary | 3.00 | 1.98 | 2.92 | 5.11 |
| 27 | Solaria-3, Gladia | Gladia | proprietary | 3.15 | 2.11 | 2.81 | 5.58 |
| 28 | GPT Transcribe, OpenAI | OpenAI | proprietary | 3.25 | 2.13 | 2.67 | 6.05 |
| 29 | Smallest AI Pulse | Smallest.ai | proprietary | 3.28 | 2.92 | 2.51 | 4.77 |
| 30 | Nova-3, Deepgram | Deepgram | proprietary | 3.31 | 3.12 | 2.11 | 4.89 |
| 31 | Resonant-1 | Reson8 | proprietary | 3.33 | 2.04 | 2.54 | 6.70 |
| 32 | Inkling (256K), Thinking Machines | Thinking Machines | open weights | 3.35 | 2.90 | 2.19 | 5.41 |
| 33 | Smallest AI Pulse Pro | Smallest.ai | proprietary | 3.35 | 2.21 | 3.13 | 5.85 |
| 34 | Qwen3.5 Omni Plus | Alibaba | proprietary | 3.42 | 1.46 | 4.73 | 6.02 |
| 35 | Gemini 3.1 Pro Preview (Low) | Google | proprietary | 3.47 | 1.59 | 1.87 | 8.83 |
| 36 | Voxtral Mini Transcribe, Mistral | Mistral | open weights | 3.69 | 2.97 | 2.26 | 6.57 |
| 37 | Universal, AssemblyAI | AssemblyAI | proprietary | 3.76 | 3.26 | 2.16 | 6.37 |
| 38 | Inworld STT 1 | Inworld | proprietary | 3.86 | 3.05 | 2.95 | 6.40 |
| 39 | Solaria-1, Gladia | Gladia | proprietary | 3.90 | 3.28 | 2.07 | 6.97 |
| 40 | Whisper Large v3, OpenAI | OpenAI | open weights | 3.93 | 3.27 | 2.32 | 6.89 |
| 41 | Qwen3 ASR Flash, Alibaba | Alibaba | open weights | 3.94 | 2.94 | 3.95 | 5.94 |
| 42 | Speechmatics Enhanced | Speechmatics | proprietary | 3.98 | 3.31 | 2.80 | 6.50 |
| 43 | WhisperX | OpenAI | open weights | 3.98 | 3.10 | 2.89 | 6.84 |
| 44 | Whisper Large v2, OpenAI | OpenAI | open weights | 4.03 | 3.29 | 2.39 | 7.14 |
| 45 | Amazon Transcribe | Amazon | proprietary | 4.03 | 2.95 | 4.30 | 5.94 |
| 46 | Yoob ASR Turbo v1 | Yoob | proprietary | 4.08 | 4.12 | 2.31 | 5.77 |
| 47 | Canary Qwen 2.5B, NVIDIA | NVIDIA | open weights | 4.16 | 3.03 | 4.34 | 6.24 |
| 48 | Modulate STT Batch English VFast | Modulate | proprietary | 4.20 | 2.77 | 3.88 | 7.38 |
| 49 | Chirp 3, Google | Google | proprietary | 4.25 | 2.41 | 3.56 | 8.64 |
| 50 | StepAudio 2.5 ASR, StepFun | StepFun | proprietary | 4.44 | 3.72 | 2.41 | 7.89 |
| 51 | Parakeet TDT 0.6B V3, NVIDIA | NVIDIA | open weights | 4.48 | 4.17 | 3.31 | 6.25 |
| 52 | Whisper Large v3 Turbo, OpenAI | OpenAI | open weights | 4.48 | 3.34 | 3.85 | 7.40 |
| 53 | Rime STT | Rime | proprietary | 4.52 | 3.73 | 2.74 | 7.87 |
| 54 | Cohere Transcribe | Cohere | open weights | 4.52 | 3.03 | 5.36 | 6.68 |
| 55 | Nova 2 Pro, Amazon | Amazon | proprietary | 4.71 | 3.74 | 5.25 | 6.13 |
| 56 | Melia | Speechmatics | proprietary | 4.80 | 4.12 | 3.84 | 7.12 |
| 57 | Speechmatics Standard | Speechmatics | proprietary | 5.05 | 4.45 | 3.36 | 7.92 |
| 58 | Gemini 2.5 Lite, Google | Google | proprietary | 5.07 | 3.45 | 2.83 | 10.53 |
| 59 | Parakeet RNNT 1.1B, NVIDIA | NVIDIA | open weights | 5.39 | 4.34 | 3.93 | 8.93 |
| 60 | Chirp 2, Google | Google | proprietary | 5.68 | 3.71 | 8.03 | 7.26 |
| 61 | Rev AI | Rev AI | proprietary | 5.85 | 5.79 | 3.50 | 8.32 |
| 62 | Raon Speech | Krafton | open weights | 5.85 | 5.73 | 4.65 | 7.30 |
| 63 | Parakeet TDT 0.6B V2, NVIDIA | NVIDIA | open weights | 6.51 | 5.86 | 4.60 | 9.72 |
| 64 | Gradium Speech-to-Text | Gradium | proprietary | 6.66 | 7.12 | 3.19 | 9.20 |
| 65 | Cloud Speech-To-Text (Chirp), Google | Google | proprietary | 7.09 | 6.47 | 3.28 | 12.15 |
| 66 | Conv 2.0 | Lokutor | proprietary | 7.48 | 7.52 | 4.27 | 10.62 |
| 67 | Gemma 4 12B, Google | Google | open weights | 8.50 | 7.64 | 5.30 | 13.40 |
| 68 | Qwen3 Omni, Alibaba | Alibaba | open weights | 10.51 | 16.95 | 2.65 | 5.50 |
| 69 | Qwen3.5 Omni Flash | Alibaba | proprietary | 13.44 | 21.99 | 4.03 | 5.76 |
| 70 | AssemblyAI-STT-3.7-Realtime-Agent | AssemblyAI | proprietary | – | – | – | – |
| 71 | Distil-Whisper Large v2, Hugging Face | Hugging Face | open weights | – | – | – | – |
| 72 | ElevenLabs Scribe v3 Live | ElevenLabs | proprietary | – | – | – | – |
| 73 | GPT Live Transcribe, OpenAI | OpenAI | proprietary | – | – | – | – |
| 74 | Gemini 3 Flash (Minimal), Google | Google | proprietary | – | – | – | – |
| 75 | Modulate STT Streaming English | Modulate | proprietary | – | – | – | – |
| 76 | Qwen3 ASR 0.6B | Alibaba | proprietary | – | – | – | – |
| 77 | Qwen3 ASR 1.7B | Alibaba | proprietary | – | – | – | – |
| 78 | StepAudio 2.5 ASR Stream | StepFun | proprietary | – | – | – | – |
| 79 | Universal-3.6 Pro Realtime - Max Accuracy | AssemblyAI | proprietary | – | – | – | – |
| 80 | Universal-3.6 Pro Realtime - Min Latency | AssemblyAI | proprietary | – | – | – | – |
| 81 | Voxtral Mini Transcribe Realtime 3 480ms | Mistral | proprietary | – | – | – | – |
| 82 | Voxtral Mini Transcribe Realtime 3 960ms | Mistral | proprietary | – | – | – | – |
| 83 | Zoom Scribe V2.1 Pro Live | Zoom | proprietary | – | – | – | – |

#### Artificial Analysis: host-level rows for open-weight models (speed and price)

The same weights score differently on different hosts. Source for every row: [Source](https://artificialanalysis.ai/speech-to-text).

| Open-weight model as listed | Host measured | AA-WER % | AgentTalk % | VoxPopuli % | Earnings22 % | Speed factor | USD / 1,000 min |
|---|---|---|---|---|---|---|---|
| Mistral Voxtral Small | Mistral | 2.69 | 2.18 | 1.69 | 4.74 | 62.6 | 4.00 |
| Voxtral Small, Deepinfra | DeepInfra | 3.29 | 2.69 | 2.01 | 5.78 | 14.8 | 3.00 |
| Nemotron 3.5 Transcribe | DeepInfra | 3.36 | 2.39 | 2.32 | 6.33 | 120.1 | 2.00 |
| Voxtral Mini, Deepinfra | DeepInfra | 3.69 | 2.97 | 2.26 | 6.57 | 52.6 | 1.00 |
| Whisper (L, v3), fal.ai | fal.ai | 3.93 | 3.27 | 2.32 | 6.89 | 28.6 | 6.78 |
| X, Replicate | Replicate | 3.98 | 3.10 | 2.89 | 6.84 | 71.5 | 10.59 |
| Whisper (L, v2), Replicate | Replicate | 4.03 | 3.29 | 2.39 | 7.14 | 2.2 | 2.66 |
| Canary Qwen 2.5B, Replicate | Replicate | 4.16 | 3.03 | 4.34 | 6.24 | 5.8 | 5.35 |
| Whisper (L, v3), Groq | Groq | 4.35 | 3.13 | 3.19 | 7.93 | 227.7 | 1.85 |
| Whisper Large v3, together.ai | Together AI | 4.36 | 3.15 | 3.43 | 7.71 | 288.3 | 1.50 |
| Parakeet TDT 0.6B V3, Togetherai | Together AI | 4.48 | 4.17 | 3.31 | 6.25 | 552.0 | 1.50 |
| Whisper (L, v3, Turbo), Groq | Groq | 4.48 | 3.34 | 3.85 | 7.40 | 267.3 | 0.67 |
| Cohere Transcribe 03-2026 | Cohere | 4.52 | 3.03 | 5.36 | 6.68 | 268.4 | 0.00 |
| Wizper (L, v3), fal.ai | fal.ai | 4.57 | 2.92 | 5.20 | 7.24 | 35.6 | 1.17 |
| Whisper Large v3 Turbo, Telnyx | Telnyx | 5.38 | 3.27 | 4.46 | 10.52 | 31.1 | 15.00 |
| Incredibly Fast, Replicate | Replicate | 5.51 | 4.27 | 3.40 | 10.08 | 88.1 | 2.77 |
| Whisper (L, v3), Deepinfra | DeepInfra | 6.29 | 6.15 | 3.26 | 9.60 | 157.0 | 0.45 |
| Parakeet TDT 0.6B V2 | NVIDIA | 6.51 | 5.86 | 4.60 | 9.72 | 126.6 | 0.00 |
| Whisper (L, v3), Replicate | Replicate | 9.92 | 3.61 | 3.37 | 29.09 | 3.0 | 3.04 |

- Conflict by host: NVIDIA Nemotron 3.5 Transcribe is 2.76% at model level but 3.36% on the DeepInfra host row; Whisper large-v3 ranges from 3.93% (fal.ai) to 9.92% (Replicate), where the Earnings22 component alone is 29.09% — [Source](https://artificialanalysis.ai/speech-to-text)
- Models listed without an AA-WER score include Distil-Whisper Large v2; Cohere Transcribe 2.0, Kyutai STT and Moonshine have no row. The streaming board is in section 4 — [Source](https://artificialanalysis.ai/speech-to-text)

#### Voice Arena Conversational ASR Bench: US English (OI-WER), all 68 systems

The CSV's `open_source` flag is reproduced as served; it disagrees with the page's "Open source" labels for some rows (Cohere Transcribe 2, IBM Granite and NVIDIA Nemotron 3.5 Streaming are `false` in the CSV although their weights are public). Source for every row: [Source](https://voicearena.com/stt-leaderboard).

| # | System | Creator | CSV open_source flag | OI-WER private | 95% CI | OI-WER public | Normalised WER private (hf_wer) | Samples |
|---|---|---|---|---|---|---|---|---|
| 1 | Zoom Scribe v2.1 Pro | Zoom | false | 1.42 | 1.23–1.63 | 1.64 | 2.66 | 2070 |
| 2 | Cohere Transcribe 2 | Cohere | false | 1.49 | 1.31–1.69 | 1.55 | 2.72 | 2070 |
| 3 | AssemblyAI-STT-3.7 | AssemblyAI | false | 1.57 | 1.36–1.80 | 1.66 | 2.75 | 2070 |
| 4 | MAI-Transcribe-2.5 | Microsoft (Azure AI) | false | 1.63 | 1.41–1.88 | 1.70 | 3.54 | 2070 |
| 5 | MAI-Transcribe-2 | Microsoft (Azure AI) | false | 1.65 | 1.45–1.89 | 1.66 | 3.31 | 2070 |
| 6 | Odesa-1-pro | Spero | false | 1.68 | 1.50–1.86 | 1.83 | 2.84 | 2070 |
| 7 | Cohere Transcribe 2 Nano | Cohere | false | 1.70 | 1.50–1.93 | 1.80 | 2.92 | 2070 |
| 8 | Voxtral Mini Transcribe 3.1 | Mistral AI | false | 1.73 | 1.53–1.95 | 1.94 | 3.18 | 2070 |
| 9 | Rumble-2 | Reson8 | false | 1.75 | 1.55–1.96 | 1.93 | 2.87 | 2070 |
| 10 | Voxtral Small Transcribe 3.1 | Mistral AI | false | 1.81 | 1.61–2.03 | 2.13 | 3.33 | 2070 |
| 11 | Scribe v3 | ElevenLabs | false | 1.87 | 1.62–2.16 | 1.86 | 3.32 | 2070 |
| 12 | resonant-1 | Reson8 | false | 1.87 | 1.64–2.12 | 1.71 | 2.95 | 2070 |
| 13 | Omi General STT v1 | Omi Health | false | 1.89 | 1.67–2.12 | 1.95 | 3.07 | 2070 |
| 14 | Transcribe 1 Pro | Fish Audio | false | 1.90 | 1.65–2.18 | 2.02 | 3.88 | 2070 |
| 15 | Odesa-1-pro (Streaming) | Spero | false | 1.91 | 1.60–2.32 | 1.76 | 3.08 | 2070 |
| 16 | Scribe v2 | ElevenLabs | false | 1.91 | 1.63–2.24 | 2.14 | 3.59 | 2070 |
| 17 | Universal-3.7 Pro Realtime | AssemblyAI | false | 1.92 | 1.68–2.19 | 1.85 | 3.30 | 2070 |
| 18 | Qwen3-ASR | Alibaba (Qwen) | true | 1.93 | 1.69–2.17 | 1.94 | 3.06 | 2070 |
| 19 | SOV-Transcribe-1 | Salesforce | true | 1.93 | 1.71–2.15 | 1.91 | 3.05 | 2070 |
| 20 | Universal-3 Pro | AssemblyAI | false | 1.93 | 1.69–2.20 | 1.96 | 3.44 | 2070 |
| 21 | gpt-6.3-astra | OpenAI | false | 1.94 | 1.69–2.24 | 1.98 | 3.39 | 2070 |
| 22 | Oruk Fourier 2B | Oruk | true | 1.94 | 1.72–2.17 | 1.95 | 3.08 | 2070 |
| 23 | Transcribe Stream 1 | Fish Audio | false | 1.96 | 1.74–2.19 | 2.05 | 3.80 | 2070 |
| 24 | Nemotron 3.5 Transcribe | NVIDIA | true | 1.97 | 1.73–2.22 | 1.86 | 3.19 | 2070 |
| 25 | Scribe v3 Realtime | ElevenLabs | false | 2.01 | 1.73–2.33 | 2.00 | 3.75 | 2070 |
| 26 | Voxtral Mini Transcribe | Mistral AI | false | 2.01 | 1.76–2.29 | 1.97 | 3.69 | 2070 |
| 27 | Universal-3.6 Pro Realtime | AssemblyAI | false | 2.01 | 1.75–2.30 | 1.92 | 3.48 | 2070 |
| 28 | TheWhisper Large v3 Turbo | TheStage AI | true | 2.02 | 1.75–2.31 | 2.04 | 3.23 | 2070 |
| 29 | GSTT v32 (Fast) | Giggy AI | false | 2.02 | 1.79–2.26 | 2.13 | 3.17 | 2070 |
| 30 | inworld-stt-1.5 | Inworld | false | 2.06 | 1.82–2.31 | 2.03 | 3.27 | 2070 |
| 31 | Rumble-2-Flash | Reson8 | true | 2.14 | 1.88–2.41 | 2.19 | 3.23 | 2070 |
| 32 | Voxtral Small Transcribe | Mistral AI | false | 2.15 | 1.91–2.40 | 2.23 | 4.09 | 2070 |
| 33 | Fluid Speech Pro | FluidVoice | true | 2.22 | 1.96–2.49 | 2.28 | 3.56 | 2070 |
| 34 | inworld-stt-1.5 (Streaming) | Inworld | false | 2.31 | 2.03–2.62 | 2.24 | 3.62 | 2070 |
| 35 | Transcribe (Streaming) | Amazon | false | 2.35 | 2.09–2.64 | 2.49 | 3.63 | 2070 |
| 36 | Parakeet | NVIDIA | true | 2.35 | 2.10–2.63 | 2.51 | 3.97 | 2070 |
| 37 | Pulse | Smallest AI | false | 2.43 | 2.18–2.70 | 2.60 | 4.14 | 2070 |
| 38 | Gemini Transcribe 1 | Google | false | 2.45 | 2.15–2.77 | 2.39 | 3.76 | 2070 |
| 39 | Gemini Transcribe Live 1 | Google | false | 2.47 | 2.18–2.79 | 2.36 | 3.80 | 2070 |
| 40 | Pulse Pro | Smallest AI | false | 2.49 | 2.20–2.79 | 2.51 | 4.01 | 2070 |
| 41 | Omi Med STT v1 | Omi Health | false | 2.51 | 2.20–2.85 | 2.68 | 4.17 | 2070 |
| 42 | inworld-stt-1 | Inworld | false | 2.56 | 2.17–3.01 | 2.58 | 3.82 | 2070 |
| 43 | Grok Voice Transcribe 2.0 | xAI | false | 2.59 | 2.24–2.97 | 2.48 | 3.98 | 2070 |
| 44 | Muse | Meta | false | 2.60 | 2.31–2.91 | 2.44 | 5.06 | 2070 |
| 45 | Gemini 3.5 Transcribe | Google | false | 2.63 | 2.29–3.00 | 2.38 | 3.97 | 2070 |
| 46 | Grok Voice Transcribe 2.0 (Streaming) | xAI | false | 2.66 | 2.30–3.05 | 2.50 | 3.93 | 2070 |
| 47 | Scribe v2 Realtime | ElevenLabs | false | 2.67 | 2.20–3.27 | 2.18 | 4.77 | 2070 |
| 48 | Granite Speech | IBM | false | 2.70 | 2.38–3.04 | 2.58 | 4.20 | 2070 |
| 49 | Ink-2 | Cartesia | false | 2.73 | 2.34–3.18 | 2.40 | 3.90 | 2070 |
| 50 | Voxtral Mini Transcribe Realtime 3.1 | Mistral AI | false | 2.82 | 2.45–3.22 | 2.74 | 4.31 | 2070 |
| 51 | Cohere Transcribe (03-2026) | Cohere | false | 2.95 | 2.57–3.40 | 2.45 | 5.20 | 2070 |
| 52 | Voxtral-Small-24B-2507 (open weights) | Mistral AI | true | 2.97 | 2.67–3.28 | 3.03 | 5.40 | 2070 |
| 53 | Gemini 3.5 Transcribe Live | Google | false | 3.10 | 2.67–3.59 | 2.56 | 4.48 | 2070 |
| 54 | Gradium STT (new) | Gradium | false | 3.10 | 2.70–3.52 | 2.81 | 4.22 | 2070 |
| 55 | Enhanced | Speechmatics | false | 3.10 | 2.77–3.46 | 3.06 | 4.44 | 2070 |
| 56 | Voxtral Mini Transcribe Realtime | Mistral AI | false | 3.12 | 2.75–3.52 | 3.07 | 4.86 | 2070 |
| 57 | Enhanced (Streaming) | Speechmatics | false | 3.23 | 2.89–3.58 | 3.22 | 4.54 | 2070 |
| 58 | Finch-1 | Murf AI | false | 3.24 | 2.67–4.01 | 2.53 | 4.50 | 2070 |
| 59 | GPT-4o Mini Transcribe | OpenAI | false | 3.25 | 2.75–3.87 | 2.62 | 5.50 | 2070 |
| 60 | TurboCTC | IBM | false | 3.42 | 3.04–3.83 | 3.01 | 5.70 | 2070 |
| 61 | Solaria-1 | Gladia | false | 4.20 | 3.73–4.71 | 3.74 | 6.58 | 2070 |
| 62 | Nova-3 (Streaming) | Deepgram | false | 4.25 | 3.83–4.69 | 3.51 | 5.59 | 2070 |
| 63 | omniASR-LLM-7B | Meta | true | 4.28 | 3.80–4.79 | 3.14 | 5.70 | 2070 |
| 64 | Gradium Speech-to-Text (Streaming) | Gradium | false | 4.36 | 3.89–4.87 | 3.84 | 5.54 | 2070 |
| 65 | Canary | NVIDIA | true | 4.63 | 3.75–5.81 | 3.75 | 6.09 | 2070 |
| 66 | streaming-transcription-1 | Trelis | false | 5.35 | 4.72–6.04 | 5.37 | 6.73 | 2070 |
| 67 | Flux Multilingual | Deepgram | false | 5.40 | 4.76–6.09 | 4.66 | 6.84 | 2070 |
| 68 | Nemotron 3.5 Streaming | NVIDIA | false | 5.69 | 5.14–6.26 | 4.79 | 7.61 | 2070 |

#### Voice Arena Conversational ASR Bench: Hindi (OI-WER), all 42 systems

Included because it is part of a general multilingual benchmark. Source for every row: [Source](https://voicearena.com/stt-leaderboard).

| # | System | Creator | CSV open_source flag | OI-WER private | 95% CI | OI-WER public | Normalised WER private (hf_wer) | Samples |
|---|---|---|---|---|---|---|---|---|
| 1 | Indic Transcribe Core | Bodhan AI | true | 2.38 | 2.30–2.45 | 5.60 | – | 21020 |
| 2 | MAI-Transcribe-2.5 | Microsoft (Azure AI) | false | 2.47 | 2.40–2.55 | 5.42 | – | 21020 |
| 3 | Saaras v3 | Sarvam | false | 2.78 | 2.69–2.86 | 5.50 | – | 21020 |
| 4 | MAI-Transcribe-2 | Microsoft (Azure AI) | false | 2.78 | 2.70–2.86 | 5.70 | – | 21020 |
| 5 | Indic Transcribe Flex | Bodhan AI | true | 3.00 | 2.80–3.23 | 5.48 | – | 21020 |
| 6 | Finch-1 | Murf AI | false | 3.52 | 3.41–3.64 | 6.50 | – | 21011 |
| 7 | Transcribe | Amazon | false | 3.53 | 3.44–3.63 | 7.24 | – | 20999 |
| 8 | gpt-6.3-astra | OpenAI | false | 3.72 | 3.60–3.84 | 5.83 | – | 21020 |
| 9 | Gemini 3.5 Transcribe | Google | false | 3.74 | 3.64–3.85 | 6.93 | – | 21019 |
| 10 | Gemini 3.5 Transcribe Live | Google | false | 3.94 | 3.83–4.05 | 7.17 | – | 21017 |
| 11 | Scribe v2 | ElevenLabs | false | 4.55 | 4.39–4.72 | 7.92 | – | 21014 |
| 12 | Scribe v3 | ElevenLabs | false | 4.88 | 4.76–5.01 | 8.31 | – | 21014 |
| 13 | Transcribe (Streaming) | Amazon | false | 5.21 | 5.10–5.33 | 8.57 | – | 21018 |
| 14 | Voxtral Small Transcribe 3.1 | Mistral AI | false | 5.22 | 5.09–5.35 | 8.50 | – | 21020 |
| 15 | GPT Transcribe | OpenAI | false | 5.35 | 5.22–5.48 | 8.12 | – | 21020 |
| 16 | Voxtral Mini Transcribe 3.1 | Mistral AI | false | 5.40 | 5.26–5.53 | 8.65 | – | 21020 |
| 17 | TheWhisper Large v3 Turbo | TheStage AI | true | 5.59 | 5.46–5.72 | 8.54 | – | 21020 |
| 18 | Prisma v2.5 | Gnani | false | 5.73 | 5.59–5.88 | 8.74 | – | 20996 |
| 19 | SraVaani | ARTPARK & IISc | true | 5.74 | 5.57–5.91 | 11.00 | – | 21018 |
| 20 | Nemotron 3.5 Transcribe | NVIDIA | true | 5.97 | 5.81–6.13 | 9.04 | – | 21019 |
| 21 | SraVaani 1.5 | ARTPARK & IISc | true | 6.15 | 5.97–6.34 | 9.47 | – | 20821 |
| 22 | Gradium STT (new) | Gradium | false | 6.23 | 6.09–6.37 | 9.17 | – | 21014 |
| 23 | Odesa-1-pro | Spero | false | 6.65 | 6.49–6.81 | 9.80 | – | 21016 |
| 24 | GPT Live Transcribe | OpenAI | false | 6.79 | 6.62–6.95 | 9.64 | – | 21019 |
| 25 | koyal-hi-120m-1.0 | Adalat AI | true | 7.87 | 7.71–8.03 | 11.66 | – | 21020 |
| 26 | inworld-stt-1.5 | Inworld | false | 8.55 | 8.36–8.75 | 12.35 | – | 21020 |
| 27 | Omi General STT v1 | Omi Health | false | 8.71 | 8.54–8.89 | 12.10 | – | 21018 |
| 28 | Omi Med STT v1 | Omi Health | false | 8.72 | 8.55–8.90 | 12.12 | – | 21019 |
| 29 | Qwen3-ASR | Alibaba (Qwen) | true | 8.84 | 8.66–9.02 | 12.31 | – | 21020 |
| 30 | Odesa-1-pro (Streaming) | Spero | false | 8.96 | 8.70–9.23 | 12.87 | – | 21016 |
| 31 | Scribe v3 Realtime | ElevenLabs | false | 9.22 | 8.90–9.56 | 11.02 | – | 21017 |
| 32 | Nova-3 (Streaming) | Deepgram | false | 9.33 | 9.14–9.52 | 14.65 | – | 20976 |
| 33 | Universal-3.6 Pro Realtime | AssemblyAI | false | 9.50 | 9.32–9.68 | 14.11 | – | 21020 |
| 34 | Voxtral Mini Transcribe Realtime 3.1 | Mistral AI | false | 9.61 | 9.40–9.82 | 12.97 | – | 21016 |
| 35 | Transcribe Stream 1 | Fish Audio | false | 9.65 | 9.38–9.92 | 11.40 | – | 21019 |
| 36 | Flux Multilingual | Deepgram | false | 10.26 | 10.05–10.46 | 15.81 | – | 20916 |
| 37 | inworld-stt-1.5 (Streaming) | Inworld | false | 10.75 | 10.53–10.98 | 13.75 | – | 21010 |
| 38 | Enhanced (Streaming) | Speechmatics | false | 10.87 | 10.69–11.07 | 16.35 | – | 20966 |
| 39 | Voxtral Mini Transcribe Realtime | Mistral AI | false | 11.44 | 11.22–11.65 | 15.92 | – | 21002 |
| 40 | koyal-indic-600m-1.0 | Adalat AI | true | 12.09 | 11.88–12.31 | 16.40 | – | 20927 |
| 41 | streaming-transcription-1 | Trelis | false | 12.25 | 12.02–12.48 | 15.23 | – | 21010 |
| 42 | Scribe v2 Realtime | ElevenLabs | false | 23.14 | 22.65–23.63 | 28.12 | – | 21020 |

#### Voice Arena Conversational ASR Bench: Indian English (Semantic WER)

Source for every row: [Source](https://voicearena.com/stt-leaderboard).

| # | System | Creator | CSV open_source flag | Semantic WER private | 95% CI | Semantic WER public | Normalised WER private (hf_wer) | Samples |
|---|---|---|---|---|---|---|---|---|
| 1 | Odesa-1-pro | Spero | false | 1.73 | 1.59–1.86 | 1.59 | 2.14 | 2070 |
| 2 | Zoom Scribe v2.1 Pro | Zoom | false | 1.74 | 1.60–1.89 | 1.56 | 2.16 | 2070 |
| 3 | Cohere Transcribe 2 | Cohere | false | 1.81 | 1.68–1.95 | 1.73 | 2.15 | 2070 |
| 4 | MAI-Transcribe-2 | Microsoft (Azure AI) | false | 1.93 | 1.78–2.09 | 1.66 | 2.34 | 2070 |
| 5 | Cohere Transcribe 2 Nano | Cohere | false | 1.94 | 1.80–2.09 | 1.81 | 2.31 | 2070 |
| 6 | resonant-1 | Reson8 | false | 2.02 | 1.87–2.17 | 1.97 | 2.45 | 2070 |
| 7 | Voxtral Small Transcribe | Mistral AI | false | 2.05 | 1.90–2.21 | 2.01 | 2.68 | 2070 |
| 8 | Odesa-1-pro (Streaming) | Spero | false | 2.05 | 1.90–2.20 | 1.95 | 2.44 | 2070 |
| 9 | MAI-Transcribe-2.5 | Microsoft (Azure AI) | false | 2.06 | 1.90–2.22 | 1.84 | 2.41 | 2070 |
| 10 | SOV-Transcribe-1 | Salesforce | true | 2.12 | 1.98–2.27 | 1.86 | 2.48 | 2070 |
| 11 | Voxtral Mini Transcribe | Mistral AI | false | 2.12 | 1.95–2.32 | 2.15 | 2.79 | 2070 |
| 12 | Universal-3 Pro | AssemblyAI | false | 2.13 | 1.98–2.28 | 1.96 | 2.59 | 2070 |
| 13 | gpt-6.3-astra | OpenAI | false | 2.13 | 1.97–2.30 | 1.90 | 2.50 | 2070 |
| 14 | Rumble-2 | Reson8 | false | 2.16 | 2.00–2.32 | 2.12 | 2.45 | 2070 |
| 15 | Scribe v2 | ElevenLabs | false | 2.24 | 2.07–2.40 | 1.97 | 2.60 | 2070 |
| 16 | Scribe v3 | ElevenLabs | false | 2.24 | 2.07–2.41 | 1.99 | 2.90 | 2070 |
| 17 | TheWhisper Large v3 Turbo | TheStage AI | true | 2.26 | 2.10–2.42 | 2.19 | 2.63 | 2070 |
| 18 | Scribe v3 Realtime | ElevenLabs | false | 2.30 | 2.13–2.47 | 2.07 | 2.73 | 2070 |
| 19 | Pulse Pro | Smallest AI | false | 2.30 | 2.14–2.47 | 2.18 | 2.68 | 2070 |
| 20 | Gemini 3.5 Transcribe | Google | false | 2.31 | 2.15–2.48 | 1.99 | 2.78 | 2070 |
| 21 | Voxtral-Small-24B-2507 (open weights) | Mistral AI | true | 2.34 | 2.18–2.51 | 2.32 | 3.16 | 2070 |
| 22 | Gemini Transcribe 1 | Google | false | 2.39 | 2.23–2.56 | 2.03 | 2.82 | 2070 |
| 23 | Qwen3-ASR | Alibaba (Qwen) | true | 2.41 | 2.24–2.59 | 2.34 | 2.78 | 2070 |
| 24 | Gemini Transcribe Live 1 | Google | false | 2.45 | 2.28–2.62 | 2.12 | 2.89 | 2070 |
| 25 | inworld-stt-1.5 | Inworld | false | 2.49 | 2.31–2.68 | 2.44 | 2.85 | 2070 |
| 26 | Transcribe 1 Pro | Fish Audio | false | 2.50 | 2.33–2.67 | 2.33 | 13.12 | 2070 |
| 27 | Transcribe Stream 1 | Fish Audio | false | 2.51 | 2.34–2.68 | 2.47 | 3.48 | 2070 |
| 28 | Oruk Fourier 2B | Oruk | true | 2.53 | 2.36–2.70 | 2.21 | 2.85 | 2070 |
| 29 | Universal-3.7 Pro Realtime | AssemblyAI | false | 2.54 | 2.33–2.77 | 2.38 | 2.96 | 2070 |
| 30 | Gemini 3.5 Transcribe Live | Google | false | 2.54 | 2.36–2.72 | 2.25 | 2.97 | 2070 |
| 31 | Rumble-2-Flash | Reson8 | true | 2.55 | 2.37–2.72 | 2.51 | 2.97 | 2070 |
| 32 | GSTT v32 (Fast) | Giggy AI | false | 2.61 | 2.44–2.80 | 2.46 | 2.97 | 2070 |
| 33 | inworld-stt-1 | Inworld | false | 2.64 | 2.46–2.83 | 2.60 | 2.99 | 2070 |
| 34 | Fluid Speech Pro | FluidVoice | true | 2.65 | 2.48–2.83 | 2.62 | 3.05 | 2070 |
| 35 | Pulse | Smallest AI | false | 2.69 | 2.51–2.88 | 2.38 | 3.04 | 2070 |
| 36 | Grok Voice Transcribe 2.0 | xAI | false | 2.74 | 2.55–2.93 | 2.47 | 3.14 | 2070 |
| 37 | Universal-3.6 Pro Realtime | AssemblyAI | false | 2.75 | 2.52–3.03 | 2.99 | 3.19 | 2070 |
| 38 | Nemotron 3.5 Transcribe | NVIDIA | true | 2.76 | 2.49–3.09 | 2.55 | 3.12 | 2070 |
| 39 | Omi General STT v1 | Omi Health | false | 2.77 | 2.53–3.03 | 2.74 | 3.18 | 2070 |
| 40 | Omi Med STT v1 | Omi Health | false | 2.86 | 2.66–3.07 | 2.86 | 3.40 | 2070 |
| 41 | GPT-4o Mini Transcribe | OpenAI | false | 2.89 | 2.70–3.09 | 2.83 | 3.54 | 2070 |
| 42 | Ink-2 | Cartesia | false | 2.90 | 2.70–3.11 | 2.75 | 3.29 | 2070 |
| 43 | Grok Voice Transcribe 2.0 (Streaming) | xAI | false | 2.91 | 2.72–3.11 | 2.68 | 3.32 | 2070 |
| 44 | Granite Speech | IBM | false | 2.96 | 2.78–3.15 | 2.93 | 3.52 | 2070 |
| 45 | inworld-stt-1.5 (Streaming) | Inworld | false | 3.00 | 2.79–3.24 | 3.06 | 3.42 | 2070 |
| 46 | Parakeet | NVIDIA | true | 3.03 | 2.85–3.23 | 2.95 | 3.47 | 2070 |
| 47 | Scribe v2 Realtime | ElevenLabs | false | 3.07 | 2.86–3.29 | 3.03 | 4.09 | 2070 |
| 48 | Voxtral Mini Transcribe Realtime | Mistral AI | false | 3.28 | 3.05–3.54 | 3.20 | 3.82 | 2070 |
| 49 | TurboCTC | IBM | false | 3.40 | 3.21–3.60 | 3.35 | 4.06 | 2070 |
| 50 | Cohere Transcribe (03-2026) | Cohere | false | 3.44 | 3.26–3.64 | 3.65 | 4.24 | 2070 |
| 51 | Finch-1 | Murf AI | false | 3.45 | 3.22–3.69 | 3.12 | 4.03 | 2070 |
| 52 | Voxtral Mini Transcribe Realtime 3.1 | Mistral AI | false | 3.67 | 3.32–4.05 | 3.36 | 4.06 | 2070 |
| 53 | Enhanced (Streaming) | Speechmatics | false | 3.83 | 3.63–4.05 | 3.75 | 4.25 | 2070 |
| 54 | Voxtral Mini Transcribe 3.1 | Mistral AI | false | 3.92 | 3.33–4.56 | 4.27 | 4.57 | 2070 |
| 55 | Transcribe (Streaming) | Amazon | false | 3.99 | 3.77–4.23 | 4.06 | 4.31 | 2070 |
| 56 | Gradium Speech-to-Text (Streaming) | Gradium | false | 4.00 | 3.77–4.23 | 3.89 | 4.40 | 2070 |
| 57 | Canary | NVIDIA | true | 4.14 | 3.92–4.38 | 3.94 | 4.79 | 2070 |
| 58 | Enhanced | Speechmatics | false | 4.30 | 4.08–4.54 | 4.56 | 4.76 | 2070 |
| 59 | Muse | Meta | false | 4.59 | 4.19–5.02 | 4.48 | 7.82 | 2070 |
| 60 | Solaria-1 | Gladia | false | 4.59 | 4.34–4.86 | 4.90 | 5.35 | 2070 |
| 61 | streaming-transcription-1 | Trelis | false | 5.26 | 4.96–5.56 | 5.24 | 5.73 | 2070 |
| 62 | Flux Multilingual | Deepgram | false | 5.57 | 5.27–5.89 | 5.48 | 6.00 | 2070 |
| 63 | Nemotron 3.5 Streaming | NVIDIA | false | 5.98 | 5.66–6.31 | 5.97 | 6.72 | 2070 |
| 64 | Nova-3 (Streaming) | Deepgram | false | 6.06 | 5.78–6.37 | 5.70 | 6.55 | 2070 |
| 65 | Voxtral Small Transcribe 3.1 | Mistral AI | false | 6.24 | 5.31–7.25 | 6.15 | 6.97 | 2070 |
| 66 | omniASR-LLM-7B | Meta | true | 13.34 | 11.18–15.86 | 12.18 | 14.21 | 2070 |

#### Voice Arena Conversational ASR Bench: Brazilian Portuguese (Semantic WER)

Source for every row: [Source](https://voicearena.com/stt-leaderboard).

| # | System | Creator | CSV open_source flag | Semantic WER private | 95% CI | Semantic WER public | Normalised WER private (hf_wer) | Samples |
|---|---|---|---|---|---|---|---|---|
| 1 | Voxtral Small Transcribe 3.1 | Mistral AI | false | 4.93 | 4.54–5.34 | 5.11 | 9.25 | 3814 |
| 2 | Voxtral Mini Transcribe 3.1 | Mistral AI | false | 5.00 | 4.61–5.41 | 5.12 | 9.30 | 3814 |
| 3 | Cohere Transcribe 2 | Cohere | false | 5.05 | 4.71–5.42 | 5.53 | 9.45 | 3814 |
| 4 | Voxtral Mini Transcribe | Mistral AI | false | 5.20 | 4.82–5.60 | 5.95 | 10.02 | 3814 |
| 5 | Voxtral Small Transcribe | Mistral AI | false | 5.23 | 4.84–5.64 | 5.78 | 9.98 | 3814 |
| 6 | Rumble-2 | Reson8 | false | 5.36 | 4.90–5.87 | 5.58 | 9.84 | 3814 |
| 7 | resonant-1 | Reson8 | false | 5.47 | 5.07–5.88 | 5.61 | 9.85 | 3814 |
| 8 | TheWhisper Large v3 Turbo | TheStage AI | true | 5.47 | 5.06–5.90 | 5.90 | 9.57 | 3814 |
| 9 | AssemblyAI-STT-3.7 | AssemblyAI | false | 5.58 | 5.16–6.01 | 5.53 | 9.68 | 3814 |
| 10 | Cohere Transcribe 2 Nano | Cohere | false | 5.74 | 5.33–6.14 | 6.29 | 10.12 | 3814 |
| 11 | Voxtral-Small-24B-2507 (open weights) | Mistral AI | true | 5.83 | 5.43–6.25 | 6.88 | 11.02 | 3814 |
| 12 | gpt-6.3-astra | OpenAI | false | 5.87 | 5.39–6.39 | 4.53 | 9.46 | 3814 |
| 13 | MAI-Transcribe-2 | Microsoft (Azure AI) | false | 5.89 | 5.43–6.37 | 5.23 | 10.02 | 3814 |
| 14 | MAI-Transcribe-2.5 | Microsoft (Azure AI) | false | 5.89 | 5.42–6.39 | 4.74 | 10.12 | 3814 |
| 15 | Gemini Transcribe 1 | Google | false | 5.94 | 5.51–6.39 | 6.14 | 10.53 | 3814 |
| 16 | Odesa-1-pro | Spero | false | 5.96 | 5.51–6.42 | 5.66 | 10.20 | 3814 |
| 17 | Universal-3 Pro | AssemblyAI | false | 6.08 | 5.64–6.52 | 6.49 | 11.02 | 3814 |
| 18 | Gemini Transcribe Live 1 | Google | false | 6.16 | 5.67–6.70 | 6.20 | 10.66 | 3814 |
| 19 | Gemini 3.5 Transcribe | Google | false | 6.18 | 5.71–6.65 | 6.08 | 10.55 | 3814 |
| 20 | Scribe v3 | ElevenLabs | false | 6.19 | 5.70–6.70 | 5.55 | 10.45 | 3814 |
| 21 | Gradium STT (new) | Gradium | false | 6.25 | 5.77–6.73 | 6.95 | 11.13 | 3814 |
| 22 | Nemotron 3.5 Transcribe | NVIDIA | true | 6.30 | 5.83–6.78 | 6.69 | 10.21 | 3814 |
| 23 | Fluid Speech Pro | FluidVoice | true | 6.37 | 5.91–6.84 | 7.02 | 11.34 | 3814 |
| 24 | Odesa-1-pro (Streaming) | Spero | false | 6.38 | 5.90–6.91 | 6.04 | 10.59 | 3814 |
| 25 | Scribe v2 | ElevenLabs | false | 6.43 | 5.94–6.94 | 5.60 | 10.76 | 3814 |
| 26 | Universal-3.6 Pro Realtime | AssemblyAI | false | 6.44 | 5.96–6.94 | 6.77 | 11.22 | 3814 |
| 27 | Muse | Meta | false | 6.53 | 6.06–7.02 | 6.38 | 10.15 | 3814 |
| 28 | Gemini 3.5 Transcribe Live | Google | false | 6.53 | 5.97–7.17 | 6.41 | 10.94 | 3814 |
| 29 | Gradium Speech-to-Text (Streaming) | Gradium | false | 6.61 | 6.15–7.10 | 7.10 | 11.53 | 3814 |
| 30 | Scribe v3 Realtime | ElevenLabs | false | 6.87 | 6.35–7.42 | 6.60 | 13.03 | 3814 |
| 31 | Pulse | Smallest AI | false | 7.04 | 6.60–7.50 | 7.81 | 12.30 | 3814 |
| 32 | SOV-Transcribe-1 | Salesforce | true | 7.13 | 6.66–7.61 | 7.50 | 11.77 | 3814 |
| 33 | Grok Voice Transcribe 2.0 | xAI | false | 7.60 | 7.00–8.23 | 6.92 | 11.08 | 3814 |
| 34 | Transcribe (Streaming) | Amazon | false | 7.61 | 7.08–8.18 | 7.69 | 11.91 | 3814 |
| 35 | Transcribe Stream 1 | Fish Audio | false | 7.81 | 7.22–8.40 | 7.10 | 11.36 | 3814 |
| 36 | Grok Voice Transcribe 2.0 (Streaming) | xAI | false | 7.86 | 7.14–8.65 | 7.28 | 11.30 | 3814 |
| 37 | Rumble-2-Flash | Reson8 | true | 7.93 | 7.41–8.44 | 8.61 | 12.73 | 3814 |
| 38 | GPT-4o Mini Transcribe | OpenAI | false | 7.94 | 7.32–8.58 | 8.10 | 12.15 | 3814 |
| 39 | inworld-stt-1.5 | Inworld | false | 8.32 | 7.71–8.95 | 8.34 | 12.66 | 3814 |
| 40 | Omi General STT v1 | Omi Health | false | 8.38 | 7.80–8.99 | 9.03 | 12.83 | 3814 |
| 41 | Omi Med STT v1 | Omi Health | false | 8.42 | 7.84–9.03 | 9.12 | 12.86 | 3814 |
| 42 | Qwen3-ASR | Alibaba (Qwen) | true | 8.46 | 7.87–9.05 | 8.65 | 12.96 | 3814 |
| 43 | Solaria-1 | Gladia | false | 8.49 | 7.96–9.04 | 10.35 | 13.46 | 3814 |
| 44 | Voxtral Mini Transcribe Realtime | Mistral AI | false | 8.51 | 7.92–9.10 | 9.14 | 12.93 | 3814 |
| 45 | Transcribe 1 Pro | Fish Audio | false | 8.54 | 6.92–10.98 | 6.58 | 11.83 | 3814 |
| 46 | Parakeet | NVIDIA | true | 8.61 | 7.77–9.53 | 9.69 | 13.12 | 3814 |
| 47 | inworld-stt-1.5 (Streaming) | Inworld | false | 8.66 | 8.01–9.35 | 8.57 | 12.92 | 3814 |
| 48 | omniASR-LLM-7B | Meta | true | 8.73 | 8.16–9.30 | 9.43 | 13.37 | 3814 |
| 49 | GSTT v32 (Fast) | Giggy AI | false | 8.80 | 8.24–9.38 | 9.18 | 13.28 | 3814 |
| 50 | Voxtral Mini Transcribe Realtime 3.1 | Mistral AI | false | 8.82 | 8.18–9.49 | 9.50 | 12.47 | 3814 |
| 51 | Cohere Transcribe (03-2026) | Cohere | false | 8.88 | 8.00–9.85 | 10.07 | 14.16 | 3814 |
| 52 | Canary | NVIDIA | true | 9.71 | 9.10–10.35 | 10.74 | 15.36 | 3814 |
| 53 | Enhanced | Speechmatics | false | 9.79 | 9.24–10.32 | 10.05 | 14.51 | 3814 |
| 54 | Enhanced (Streaming) | Speechmatics | false | 9.80 | 9.26–10.33 | 10.17 | 14.52 | 3814 |
| 55 | Nemotron 3.5 Streaming | NVIDIA | false | 10.43 | 9.79–11.08 | 10.62 | 13.82 | 3814 |
| 56 | Scribe v2 Realtime | ElevenLabs | false | 10.55 | 9.81–11.30 | 10.80 | 17.09 | 3814 |
| 57 | Nova-3 (Streaming) | Deepgram | false | 10.66 | 9.99–11.34 | 10.08 | 16.97 | 3814 |
| 58 | Finch-1 | Murf AI | false | 11.46 | 10.73–12.21 | 12.85 | 16.82 | 3814 |
| 59 | Flux Multilingual | Deepgram | false | 11.59 | 10.82–12.37 | 12.18 | 15.67 | 3814 |
| 60 | Gradium Speech-to-Text | Gradium | false | 11.98 | 11.36–12.61 | 13.12 | 16.92 | 3814 |
| 61 | inworld-stt-1 | Inworld | false | 12.00 | 10.63–13.52 | 11.03 | 15.91 | 3814 |
| 62 | streaming-transcription-1 | Trelis | false | 14.25 | 13.42–15.09 | 15.91 | 18.29 | 3814 |

#### Voice Arena Conversational ASR Bench: Romanian (Semantic WER)

Source for every row: [Source](https://voicearena.com/stt-leaderboard).

| # | System | Creator | CSV open_source flag | Semantic WER private | 95% CI | Semantic WER public | Normalised WER private (hf_wer) | Samples |
|---|---|---|---|---|---|---|---|---|
| 1 | MAI-Transcribe-2.5 | Microsoft (Azure AI) | false | 5.49 | 4.95–6.11 | 4.50 | 10.19 | 3491 |
| 2 | gpt-6.3-astra | OpenAI | false | 5.69 | 5.12–6.33 | 4.63 | 11.01 | 3491 |
| 3 | MAI-Transcribe-2 | Microsoft (Azure AI) | false | 6.09 | 5.47–6.80 | 5.39 | 10.85 | 3491 |
| 4 | Scribe v3 | ElevenLabs | false | 6.52 | 5.84–7.27 | 7.85 | 10.94 | 3491 |
| 5 | Scribe v2 | ElevenLabs | false | 6.64 | 5.92–7.44 | 6.71 | 11.07 | 3491 |
| 6 | Voxtral Small Transcribe 3.1 | Mistral AI | false | 6.66 | 5.95–7.46 | 6.86 | 11.08 | 3491 |
| 7 | Voxtral Small Transcribe | Mistral AI | false | 6.71 | 6.02–7.50 | 7.07 | 11.34 | 3491 |
| 8 | Gemini Transcribe Live 1 | Google | false | 6.97 | 6.29–7.75 | 6.77 | 11.26 | 3491 |
| 9 | Rumble-2 | Reson8 | false | 6.99 | 6.30–7.76 | 6.90 | 11.66 | 3491 |
| 10 | Gemini Transcribe 1 | Google | false | 7.02 | 6.35–7.78 | 7.03 | 11.34 | 3491 |
| 11 | Voxtral Mini Transcribe 3.1 | Mistral AI | false | 7.06 | 6.33–7.90 | 7.33 | 11.40 | 3491 |
| 12 | Voxtral Mini Transcribe | Mistral AI | false | 7.27 | 6.53–8.12 | 7.69 | 11.78 | 3491 |
| 13 | Scribe v3 Realtime | ElevenLabs | false | 7.31 | 6.58–8.10 | 7.09 | 12.33 | 3491 |
| 14 | Gemini 3.5 Transcribe | Google | false | 7.36 | 6.69–8.11 | 7.43 | 11.64 | 3491 |
| 15 | Gemini 3.5 Transcribe Live | Google | false | 7.36 | 6.69–8.11 | 7.45 | 11.71 | 3491 |
| 16 | TheWhisper Large v3 Turbo | TheStage AI | true | 8.20 | 7.39–9.10 | 9.22 | 12.33 | 3491 |
| 17 | Odesa-1-pro | Spero | false | 9.32 | 8.48–10.27 | 9.83 | 13.40 | 3491 |
| 18 | Odesa-1-pro (Streaming) | Spero | false | 9.71 | 8.85–10.66 | 10.23 | 13.84 | 3491 |
| 19 | Enhanced | Speechmatics | false | 10.23 | 9.41–11.10 | 11.31 | 15.36 | 3491 |
| 20 | Enhanced (Streaming) | Speechmatics | false | 10.35 | 9.53–11.22 | 11.24 | 15.40 | 3491 |
| 21 | Transcribe (Streaming) | Amazon | false | 10.56 | 9.63–11.62 | 10.04 | 14.43 | 3491 |
| 22 | Grok Voice Transcribe 2.0 | xAI | false | 10.70 | 9.63–11.88 | 11.25 | 14.58 | 3491 |
| 23 | Grok Voice Transcribe 2.0 (Streaming) | xAI | false | 10.87 | 9.77–12.06 | 11.58 | 14.67 | 3491 |
| 24 | streaming-transcription-1 | Trelis | false | 11.20 | 10.21–12.33 | 11.72 | 15.24 | 3491 |
| 25 | Rumble-2-Flash | Reson8 | true | 11.47 | 10.45–12.59 | 11.93 | 15.51 | 3491 |
| 26 | GPT-4o Mini Transcribe | OpenAI | false | 12.10 | 11.03–13.19 | 15.51 | 18.07 | 3491 |
| 27 | omniASR-LLM-7B | Meta | true | 12.12 | 10.98–13.35 | 13.25 | 17.51 | 3491 |
| 28 | Voxtral Mini Transcribe Realtime | Mistral AI | false | 12.50 | 11.19–13.98 | 14.47 | 16.31 | 3491 |
| 29 | Voxtral Mini Transcribe Realtime 3.1 | Mistral AI | false | 13.27 | 12.01–14.77 | 15.06 | 16.75 | 3491 |
| 30 | Canary | NVIDIA | true | 14.66 | 13.39–16.05 | 15.42 | 19.31 | 3491 |
| 31 | Nemotron 3.5 Transcribe | NVIDIA | true | 14.78 | 13.35–16.38 | 17.96 | 18.73 | 3491 |
| 32 | Fluid Speech Pro | FluidVoice | true | 15.04 | 13.80–16.46 | 15.96 | 18.74 | 3491 |
| 33 | Solaria-1 | Gladia | false | 16.39 | 15.03–17.86 | 17.10 | 21.11 | 3491 |
| 34 | Parakeet | NVIDIA | true | 19.19 | 17.80–20.69 | 21.20 | 22.90 | 3491 |
| 35 | Pulse | Smallest AI | false | 19.69 | 18.14–21.33 | 23.02 | 23.71 | 3491 |
| 36 | Scribe v2 Realtime | ElevenLabs | false | 21.21 | 19.50–23.02 | 24.58 | 27.10 | 3491 |
| 37 | AssemblyAI-STT-3.7 | AssemblyAI | false | 23.98 | 22.36–25.75 | 26.91 | 26.98 | 3491 |
| 38 | Transcribe Stream 1 | Fish Audio | false | 28.12 | 26.09–30.21 | 34.21 | 32.94 | 3491 |
| 39 | Transcribe 1 Pro | Fish Audio | false | 30.26 | 26.03–35.33 | 30.40 | 34.84 | 3491 |
| 40 | inworld-stt-1.5 | Inworld | false | 30.51 | 28.15–33.26 | 32.82 | 33.61 | 3491 |
| 41 | Nova-3 (Streaming) | Deepgram | false | 30.69 | 28.50–32.96 | 29.20 | 36.07 | 3491 |
| 42 | Qwen3-ASR | Alibaba (Qwen) | true | 30.80 | 28.95–32.98 | 32.84 | 34.44 | 3491 |
| 43 | inworld-stt-1.5 (Streaming) | Inworld | false | 31.01 | 29.11–33.13 | 33.12 | 33.80 | 3491 |
| 44 | GSTT v32 (Fast) | Giggy AI | false | 32.55 | 30.92–34.38 | 34.46 | 36.01 | 3491 |
| 45 | Universal-3.6 Pro Realtime | AssemblyAI | false | 35.35 | 33.42–37.30 | 39.78 | 37.67 | 3491 |
| 46 | inworld-stt-1 | Inworld | false | 45.27 | 42.25–48.41 | 46.60 | 47.52 | 3491 |
| 47 | Flux Multilingual | Deepgram | false | 96.36 | 95.90–96.82 | 97.80 | 96.54 | 3491 |

#### Bluejay MISTT: all 127 systems, sorted by English WER

"Open-weight model" is my classification of the model behind each hosted endpoint, not a Bluejay field. The English WER is the mean of the pipecat and PriMock57 subsets. TTFS is measured from a forced end of speech to the final transcript; TTFT is time to the first partial; partial stability is lower-is-better. The last five columns are the 100-clip robustness subset (clean, then each degradation). Source for every row: [Source](https://research.getbluejay.ai/benchmarks/mistt/leaderboard).

| # | System | Mode | Open-weight model (my classification) | English WER % | pipecat % | PriMock57 % | VoxPopuli (5 langs) % | Multilingual % | Hallucination % | TTFS p50 ms | TTFS p95 ms | TTFT p50 ms | Partial stability | Robust subset clean % | Light % | Moderate % | Severe % | Crosstalk % |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Omi Medical-2 | batch | no | 3.16 | 1.85 | 4.47 | 9.40 | 10.11 | 0.97 | – | – | – | – | 1.40 | 2.08 | 5.09 | 7.33 | 6.85 |
| 2 | AssemblyAI-STT-3.7 | batch | no | 3.20 | 1.60 | 4.79 | 11.39 | 12.27 | 2.94 | – | – | – | – | 1.92 | 1.64 | 3.45 | 4.69 | 11.26 |
| 3 | Cohere Transcribe 2 | batch | yes | 3.22 | 1.89 | 4.55 | 10.42 | 11.20 | 2.14 | – | – | – | – | 1.96 | 2.04 | 3.73 | 4.09 | 13.10 |
| 4 | Omi Medical-2 Realtime | stream | no | 3.26 | 1.94 | 4.58 | 10.41 | 11.40 | 1.22 | 154.9 | 326.0 | 279.0 | 0.2176 | 1.76 | 2.44 | 5.21 | 6.81 | 4.93 |
| 5 | MAI-Transcribe-2 | batch | no | 3.33 | 2.27 | 4.38 | 11.79 | 12.72 | 2.77 | – | – | – | – | 2.04 | 2.08 | 3.28 | 3.61 | 4.49 |
| 6 | Live-1 | stream | no | 3.37 | 1.55 | 5.18 | 6.46 | – | 0.27 | 8.9 | 24.6 | 769.6 | 0.0728 | 1.80 | 1.96 | 4.25 | 5.45 | 3.89 |
| 7 | Pulse Pro | batch | no | 3.38 | 1.82 | 4.93 | 6.02 | – | 0.27 | – | – | – | – | 1.92 | 2.48 | 5.41 | 7.05 | 5.65 |
| 8 | Rumble-2 | batch | no | 3.41 | 1.58 | 5.24 | 10.51 | 11.42 | 2.20 | – | – | – | – | 1.96 | 2.44 | 5.49 | 6.69 | 9.10 |
| 9 | Amazon Transcribe | batch | no | 3.43 | 2.09 | 4.77 | 9.75 | 10.56 | 1.40 | – | – | – | – | 2.16 | 2.56 | 5.77 | 5.01 | 12.02 |
| 10 | MAI-Transcribe-2 Streaming | stream | no | 3.43 | 2.24 | 4.62 | 11.82 | 12.78 | 2.92 | 102.2 | 225.7 | 302.4 | 0.3065 | 2.09 | 2.64 | 4.20 | 4.60 | 7.62 |
| 11 | SOV-Transcribe-1 | batch | yes | 3.44 | 1.71 | 5.17 | 11.13 | 12.00 | 2.34 | – | – | – | – | 2.36 | 2.32 | 5.09 | 5.81 | 11.34 |
| 12 | Amazon Transcribe Turbo | batch | no | 3.52 | 2.20 | 4.83 | 9.89 | 10.74 | 2.10 | – | – | – | – | 2.36 | 2.48 | 5.69 | 5.93 | 16.15 |
| 13 | Nemotron 3.5 Transcribe 30B-A4B | batch | yes | 3.54 | 1.85 | 5.23 | 10.96 | 11.79 | 2.90 | – | – | – | – | 2.44 | 2.72 | 7.33 | 8.25 | 12.86 |
| 14 | Rumble-2 Realtime | stream | no | 3.55 | 1.74 | 5.38 | 10.76 | 11.74 | 2.50 | 672.2 | 682.6 | 649.0 | 0.1500 | 2.16 | 2.40 | 5.81 | 6.57 | 4.73 |
| 15 | Scribe v2 | batch | no | 3.60 | 1.86 | 5.34 | 11.45 | 12.17 | 3.40 | – | – | – | – | 1.68 | 1.92 | 4.09 | 5.41 | 62.30 |
| 16 | Inworld STT-1 | batch | no | 3.61 | 1.82 | 5.40 | 12.04 | 13.21 | 2.44 | – | – | – | – | 2.04 | 2.56 | 5.97 | 7.53 | 12.62 |
| 17 | Zoom Scribe EN Pro | batch | no | 3.63 | 1.95 | 5.31 | 5.21 | – | 0.18 | – | – | – | – | 1.92 | 2.72 | 3.57 | 3.89 | 6.37 |
| 18 | Voxtral Small Transcribe 3.1 | batch | no | 3.68 | 2.22 | 5.15 | 10.92 | 11.78 | 2.24 | – | – | – | – | 1.96 | 2.56 | 5.21 | 5.77 | 13.54 |
| 19 | Resonant-1 | batch | no | 3.69 | 1.91 | 5.46 | 10.72 | 11.58 | 2.20 | – | – | – | – | 2.12 | 2.28 | 6.85 | 7.25 | 13.34 |
| 20 | Solaria-3 | batch | no | 3.73 | 1.90 | 5.57 | 12.00 | 13.16 | 2.44 | – | – | – | – | 2.44 | 2.80 | 7.17 | 10.38 | 9.74 |
| 21 | Universal-3.5 Pro | batch | no | 3.78 | 1.78 | 5.77 | 10.99 | 11.88 | 2.44 | – | – | – | – | 2.00 | 2.68 | 3.89 | 4.85 | 9.70 |
| 22 | Gemini 3.1 Pro (high) | batch | no | 3.79 | 2.48 | 5.10 | 12.57 | 13.60 | 3.67 | – | – | – | – | 2.48 | 3.00 | 5.21 | 5.53 | 20.83 |
| 23 | Gemini 3.1 Pro (low) | batch | no | 3.81 | 2.41 | 5.20 | 12.44 | 13.45 | 3.48 | – | – | – | – | 2.56 | 2.48 | 5.05 | 6.45 | 15.71 |
| 24 | Amazon Transcribe Streaming | stream | no | 3.81 | 2.40 | 5.22 | 11.29 | 12.39 | 1.44 | 554.6 | 709.0 | 578.9 | 0.0769 | 2.40 | 2.93 | 9.78 | 8.77 | 6.65 |
| 25 | Step-Audio 3 ASR Max | batch | no | 3.81 | 1.71 | 5.92 | 9.77 | 10.73 | 1.35 | – | – | – | – | 2.60 | 2.93 | 8.21 | 8.89 | 12.42 |
| 26 | MAI-Transcribe-1.5 | batch | no | 3.82 | 2.64 | 5.00 | 12.31 | 13.27 | 3.07 | – | – | – | – | 2.56 | 2.60 | 3.65 | 4.25 | 5.69 |
| 27 | Cohere Transcribe 2 Nano | batch | yes | 3.84 | 2.29 | 5.39 | 10.78 | 11.59 | 2.37 | – | – | – | – | 2.64 | 2.64 | 6.37 | 7.17 | 17.67 |
| 28 | Scribe v3 | batch | no | 3.86 | 2.82 | 4.89 | 12.12 | 13.10 | 3.04 | – | – | – | – | 2.44 | 2.48 | 3.81 | 5.13 | 10.98 |
| 29 | Gemini 3.1 Flash-Lite (minimal) | batch | no | 3.89 | 1.52 | 6.27 | 12.39 | 13.37 | 3.00 | – | – | – | – | 2.24 | 2.89 | 6.53 | 8.89 | 1323.16 |
| 30 | Resonant-1 Realtime | stream | no | 3.91 | 2.00 | 5.82 | 11.26 | 12.14 | 2.37 | 712.7 | 759.0 | 1490.3 | 0.2641 | 2.20 | 2.52 | 6.89 | 8.73 | 7.97 |
| 31 | U3.5 Pro Streaming (max accuracy) | stream | no | 3.93 | 1.86 | 5.99 | 11.39 | 12.33 | 2.64 | 173.3 | 309.5 | 605.2 | 0.1778 | 2.12 | 2.89 | 4.97 | 5.77 | 5.65 |
| 32 | Saaras v4 | stream | no | 3.94 | 1.74 | 6.15 | 7.18 | – | 0.23 | 344.3 | 412.5 | 1082.2 | 0.1024 | 2.72 | 2.93 | 6.37 | 7.77 | 6.65 |
| 33 | AssemblyAI-STT-3.7-Realtime-Agent | stream | no | 3.97 | 1.69 | 6.24 | 11.17 | 12.07 | 2.54 | 101.3 | 226.6 | 213.4 | 0.1542 | 2.36 | 2.48 | 4.17 | 4.97 | 5.05 |
| 34 | Gemini Transcribe Live 1 | stream | no | 3.97 | 1.65 | 6.28 | 12.12 | 13.00 | 2.50 | 314.6 | 459.6 | 657.7 | 0.0946 | 2.24 | 2.96 | 5.13 | 7.09 | 7.21 |
| 35 | Qwen3 ASR Flash | batch | no | 3.98 | 1.71 | 6.25 | 9.95 | 10.74 | 2.20 | – | – | – | – | 2.32 | 2.68 | 5.85 | 7.53 | 10.66 |
| 36 | Voxtral Mini Transcribe 3.1 | batch | no | 4.01 | 2.57 | 5.46 | 10.93 | 11.76 | 2.30 | – | – | – | – | 2.60 | 2.72 | 5.25 | 7.61 | 16.63 |
| 37 | Ink-2 | stream | no | 4.02 | 2.12 | 5.93 | 9.35 | 9.79 | 1.08 | 72.5 | 97.2 | 1114.9 | 0.0620 | 2.68 | 3.36 | 7.61 | 8.41 | 9.98 |
| 38 | Ink Preview | stream | no | 4.03 | 2.11 | 5.94 | 9.34 | 9.78 | 1.08 | 72.0 | 98.0 | 1113.1 | 0.0620 | 2.68 | 3.36 | 7.61 | 8.53 | 9.98 |
| 39 | Amazon Transcribe Turbo Streaming | stream | no | 4.03 | 2.45 | 5.60 | 10.44 | 11.35 | 2.57 | 731.4 | 886.1 | 526.5 | 0.1337 | 2.80 | 4.09 | 8.85 | 9.62 | 7.45 |
| 40 | Gemini Transcribe 1 | batch | no | 4.03 | 1.72 | 6.34 | 11.62 | 12.52 | 2.40 | – | – | – | – | 2.20 | 3.00 | 5.41 | 7.25 | 7.17 |
| 41 | Gemini 3.5 Transcribe | batch | no | 4.03 | 1.49 | 6.58 | 11.30 | 12.18 | 2.60 | – | – | – | – | 2.40 | 2.89 | 7.17 | 8.65 | 9.57 |
| 42 | Universal-3 Pro | batch | no | 4.04 | 1.73 | 6.34 | 11.23 | 12.18 | 2.74 | – | – | – | – | 2.44 | 2.28 | 4.93 | 6.09 | 14.18 |
| 43 | Fluid Speech Pro | batch | yes | 4.04 | 2.52 | 5.57 | 10.35 | 10.99 | 1.67 | – | – | – | – | 2.68 | 2.96 | 8.09 | 9.29 | 7.73 |
| 44 | Qwen3 ASR Flash Realtime | stream | no | 4.05 | 1.81 | 6.28 | 14.86 | 16.56 | 3.90 | 362.7 | 506.9 | 284.7 | 0.0894 | 3.04 | 3.21 | 9.18 | 10.06 | 10.58 |
| 45 | Gemini 3.5 Transcribe Live | stream | no | 4.08 | 1.55 | 6.60 | 11.73 | 12.59 | 2.70 | 347.5 | 503.6 | 830.5 | 0.1189 | 2.24 | 3.21 | 6.33 | 9.05 | 8.57 |
| 46 | Ink-2 (semantic endpoint) | stream | no | 4.08 | 2.14 | 6.02 | 9.36 | 9.81 | 1.16 | 71.3 | 97.5 | 1113.0 | 0.0237 | 2.68 | 3.40 | 7.69 | 8.77 | 10.18 |
| 47 | Pulse | batch | no | 4.08 | 2.44 | 5.72 | 10.99 | 11.97 | 2.10 | – | – | – | – | 3.08 | 3.00 | 7.81 | 8.97 | 17.87 |
| 48 | Ink Preview (semantic endpoint) | stream | no | 4.09 | 2.14 | 6.04 | 9.43 | 9.92 | 1.16 | 71.4 | 98.4 | 1112.5 | 0.0239 | 2.68 | 3.40 | 7.69 | 8.77 | 10.18 |
| 49 | U3.6 Pro Streaming (max accuracy) | stream | no | 4.10 | 1.76 | 6.43 | 11.39 | 12.20 | 2.47 | 235.1 | 468.6 | 654.4 | 0.1888 | 2.40 | 2.32 | 3.89 | 5.09 | 5.57 |
| 50 | U3.5 Pro Streaming (min latency) | stream | no | 4.14 | 1.95 | 6.33 | 11.40 | 12.33 | 2.67 | 168.3 | 306.4 | 205.1 | 0.1747 | 2.24 | 2.96 | 5.09 | 6.21 | 5.89 |
| 51 | Transcribe 2 Pro | batch | no | 4.20 | 3.52 | 4.89 | 12.08 | 13.00 | 3.44 | – | – | – | – | 2.76 | 2.93 | 6.29 | 7.57 | 15.58 |
| 52 | U3.6 Pro Streaming (balanced) | stream | no | 4.25 | 1.87 | 6.64 | 11.31 | 12.24 | 2.54 | 230.1 | 460.1 | 654.5 | 0.1729 | 2.60 | 2.52 | 4.33 | 5.33 | 5.45 |
| 53 | Universal-3 RT Pro | stream | no | 4.26 | 1.87 | 6.64 | 11.42 | 12.23 | 2.54 | 230.8 | 462.2 | 654.7 | 0.1759 | 2.60 | 2.40 | 4.13 | 5.33 | 5.25 |
| 54 | Zoom Scribe Live | stream | no | 4.27 | 2.28 | 6.26 | 10.27 | 11.23 | 1.84 | 235.8 | 345.0 | 6051.6 | 0.0000 | 2.76 | 4.13 | 5.17 | 5.85 | 5.25 |
| 55 | U3.6 Pro Streaming (min latency) | stream | no | 4.28 | 1.88 | 6.69 | 11.44 | 12.26 | 2.50 | 230.6 | 455.8 | 304.1 | 0.1902 | 2.72 | 2.60 | 4.17 | 5.33 | 5.69 |
| 56 | Grok Voice Transcribe 2.0 | batch | no | 4.30 | 2.34 | 6.26 | 12.16 | 13.15 | 3.17 | – | – | – | – | 2.93 | 4.53 | 9.54 | 10.46 | 10.86 |
| 57 | Scribe v3 Live | stream | no | 4.33 | 2.87 | 5.79 | 11.93 | 12.84 | 3.17 | 84.5 | 120.2 | 388.0 | 0.1181 | 3.28 | 3.04 | 6.45 | 8.25 | 9.25 |
| 58 | AssemblyAI-STT-3.7-Realtime | stream | no | 4.36 | 2.10 | 6.62 | 11.21 | 12.13 | 2.47 | 93.9 | 219.8 | 913.4 | 0.3971 | 2.60 | 2.80 | 4.89 | 6.61 | 6.33 |
| 59 | Transcribe Stream 2 | stream | no | 4.39 | 3.38 | 5.41 | 22.13 | 24.81 | 2.80 | 51.2 | 164.8 | 436.8 | 0.1404 | 2.93 | 2.72 | 5.61 | 6.81 | 6.57 |
| 60 | Rumble-2-Flash | batch | yes | 4.42 | 2.38 | 6.47 | 11.50 | 12.51 | 2.44 | – | – | – | – | 3.08 | 3.25 | 8.97 | 9.70 | 12.54 |
| 61 | Qwen3.5 Omni Flash | batch | no | 4.50 | 2.62 | 6.38 | 9.87 | 10.67 | 2.31 | – | – | – | – | 2.80 | 3.00 | 5.21 | 5.69 | 14.58 |
| 62 | Dialog-RSN-1 | stream | no | 4.51 | 2.20 | 6.83 | 12.39 | 13.08 | 3.20 | 328.9 | 584.8 | 7060.0 | 0.0281 | 3.49 | 3.89 | 7.45 | 9.46 | 8.97 |
| 63 | Gemini 2.5 Pro | batch | no | 4.55 | 2.25 | 6.85 | 11.68 | 12.74 | 3.20 | – | – | – | – | 2.48 | 4.45 | 5.69 | 7.29 | 18.99 |
| 64 | Speechmatics Enhanced | batch | no | 4.55 | 2.40 | 6.70 | 11.47 | 12.35 | 2.70 | – | – | – | – | 2.76 | 3.81 | 8.45 | 7.41 | 29.41 |
| 65 | Scribe v2 Realtime | stream | no | 4.55 | 3.31 | 5.79 | 12.27 | 13.21 | 3.47 | 139.2 | 202.9 | 1778.8 | 0.1451 | 2.80 | 3.45 | 7.61 | 10.30 | 12.30 |
| 66 | Qwen3.5 Omni Plus | batch | no | 4.58 | 2.28 | 6.88 | 9.37 | 10.12 | 1.71 | – | – | – | – | 2.48 | 2.64 | 4.85 | 5.21 | 7.65 |
| 67 | Linden-1 | stream | no | 4.60 | 2.43 | 6.77 | 11.73 | 12.62 | 2.67 | 154.2 | 678.2 | 675.6 | 0.0924 | 2.68 | 3.12 | 8.57 | 7.53 | 13.06 |
| 68 | Speechmatics Enhanced RT | stream | no | 4.61 | 2.39 | 6.82 | 11.64 | 12.53 | 2.64 | 162.6 | 678.3 | 673.0 | 0.1777 | 2.64 | 3.12 | 7.93 | 7.53 | 12.78 |
| 69 | Velma-2 Batch English | batch | no | 4.61 | 2.34 | 6.89 | 5.55 | – | 0.27 | – | – | – | – | 3.73 | 3.49 | 7.09 | 7.49 | 15.99 |
| 70 | Parakeet TDT 0.6B v3 (Together) | batch | yes | 4.65 | 3.50 | 5.81 | 10.26 | 11.06 | 1.80 | – | – | – | – | 2.96 | 3.28 | 7.81 | 9.34 | 31.37 |
| 71 | GPT Transcribe | batch | no | 4.66 | 1.97 | 7.34 | 10.38 | 11.31 | 2.20 | – | – | – | – | 3.00 | 3.36 | 6.93 | 8.37 | 8.21 |
| 72 | Nova-3 | batch | no | 4.67 | 2.65 | 6.69 | 13.72 | 14.46 | 2.74 | – | – | – | – | 3.65 | 4.25 | 11.42 | 13.70 | 40.59 |
| 73 | Nova-3 (Telnyx) | batch | no | 4.70 | 2.65 | 6.75 | 13.73 | 14.39 | 2.80 | – | – | – | – | 3.73 | 4.21 | 11.42 | 13.70 | 40.59 |
| 74 | Alebex STT Realtime | stream | no | 4.71 | 1.93 | 7.48 | 13.60 | 14.82 | 2.50 | 124.9 | 296.3 | 404.8 | 0.0694 | 2.48 | 2.84 | 8.61 | 9.10 | 7.73 |
| 75 | Step-Audio 2.5 ASR | batch | no | 4.77 | 2.16 | 7.38 | 9.95 | 10.77 | 1.50 | – | – | – | – | 2.80 | 3.33 | 9.62 | 11.54 | 24.32 |
| 76 | Nova-2 (Telnyx) | batch | no | 4.77 | 2.56 | 6.99 | 13.73 | 14.89 | 2.54 | – | – | – | – | 3.00 | 4.65 | 12.38 | 16.55 | 39.02 |
| 77 | Grok STT | stream | no | 4.78 | 2.47 | 7.10 | 12.68 | 13.74 | 3.44 | 146.4 | 265.9 | 956.1 | 0.0569 | 3.69 | 4.97 | 10.66 | 13.66 | 11.86 |
| 78 | Chirp 3 | batch | no | 4.79 | 1.90 | 7.69 | 11.85 | 12.77 | 2.67 | – | – | – | – | 3.36 | 3.08 | 8.65 | 9.82 | 11.06 |
| 79 | Step-Audio 2.5 ASR Streaming | stream | no | 4.81 | 2.78 | 6.84 | 9.41 | 9.90 | 1.16 | 275.8 | 437.6 | 2846.1 | 0.0228 | 3.08 | 4.57 | 13.78 | 14.66 | 15.35 |
| 80 | Grok Voice Transcribe 2.0 Streaming | stream | no | 4.84 | 2.47 | 7.21 | 12.64 | 13.71 | 3.34 | 145.7 | 269.5 | 960.8 | 0.0574 | 3.36 | 4.93 | 10.18 | 13.62 | 11.98 |
| 81 | Soniox Async v5 | batch | no | 4.85 | 2.39 | 7.31 | 11.95 | 12.81 | 2.84 | – | – | – | – | 3.57 | 3.85 | 7.05 | 8.45 | 38.94 |
| 82 | Velma-2 Streaming English | stream | no | 4.96 | 3.00 | 6.91 | 6.04 | – | 0.41 | 287.4 | 568.5 | 1249.1 | 0.1169 | 3.97 | 3.77 | 8.53 | 10.02 | 12.90 |
| 83 | Melia-1 | batch | no | 4.96 | 2.85 | 7.06 | 11.09 | 12.03 | 2.37 | – | – | – | – | 3.40 | 3.65 | 8.01 | 8.89 | 31.01 |
| 84 | GPT Live Transcribe | stream | no | 4.96 | 2.31 | 7.62 | 11.90 | 12.82 | 2.70 | 608.5 | 777.1 | 1056.0 | 0.0278 | 3.81 | 3.89 | 12.70 | 11.98 | 16.35 |
| 85 | Voxtral Mini Realtime 3.1 | stream | no | 5.05 | 2.88 | 7.23 | 12.38 | 13.30 | 3.00 | 251.3 | 394.3 | 1034.3 | 0.0354 | 4.09 | 4.69 | 11.66 | 13.38 | 17.99 |
| 86 | Chirp 3 Streaming | stream | no | 5.10 | 1.96 | 8.23 | 12.17 | 13.13 | 2.74 | 730.5 | 1028.3 | 5474.6 | 0.1077 | 3.33 | 3.81 | 11.78 | 12.78 | 15.14 |
| 87 | Parakeet TDT 0.6B v2 | batch | yes | 5.16 | 3.41 | 6.91 | 6.26 | – | 0.32 | – | – | – | – | 4.01 | 3.77 | 8.89 | 9.86 | 24.72 |
| 88 | Azure Speech Realtime | stream | no | 5.22 | 3.09 | 7.36 | 13.03 | 14.00 | 2.37 | 155.4 | 386.4 | 1007.7 | 0.1931 | 3.49 | 4.13 | 8.21 | 11.06 | 10.94 |
| 89 | Gemini 3 Flash (high) | batch | no | 5.23 | 2.84 | 7.62 | 12.31 | 13.35 | 4.00 | – | – | – | – | 3.21 | 3.57 | 7.17 | 8.57 | 37.58 |
| 90 | Muse Voice Transcribe 1.0 | stream | no | 5.29 | 3.01 | 7.56 | 13.40 | 14.19 | 3.00 | 151.8 | 196.4 | 830.0 | 0.0000 | 4.29 | 4.61 | 9.78 | 11.18 | 14.70 |
| 91 | Soniox RT v5 | stream | no | 5.32 | 2.57 | 8.08 | 12.65 | 13.55 | 2.67 | 109.0 | 156.1 | 805.0 | 0.0887 | 3.57 | 4.01 | 7.37 | 8.13 | 18.91 |
| 92 | Soniox RT v4 | stream | no | 5.33 | 2.57 | 8.09 | 12.62 | 13.53 | 2.67 | 108.0 | 155.8 | 804.4 | 0.0886 | 3.57 | 4.01 | 7.29 | 8.09 | 18.91 |
| 93 | Nova-3 Streaming | stream | no | 5.43 | 3.40 | 7.46 | 14.35 | 15.30 | 2.74 | 103.0 | 169.8 | 848.3 | 0.0862 | 4.05 | 5.41 | 14.30 | 17.55 | 23.92 |
| 94 | Inworld STT-1 Streaming | stream | no | 5.50 | 4.53 | 6.46 | 13.47 | 14.67 | 4.27 | 123.0 | 149.7 | 818.0 | 0.1639 | 4.45 | 4.61 | 11.34 | 14.51 | 8.17 |
| 95 | Universal-2 | batch | no | 5.57 | 2.20 | 8.95 | 11.97 | 12.90 | 1.97 | – | – | – | – | 3.25 | 3.77 | 7.37 | 9.13 | 25.00 |
| 96 | Speechmatics Standard | batch | no | 5.62 | 3.14 | 8.11 | 12.36 | 13.25 | 2.70 | – | – | – | – | 4.01 | 4.41 | 11.58 | 12.50 | 33.05 |
| 97 | Gemini 2.5 Flash | batch | no | 5.71 | 2.45 | 8.98 | 12.59 | 13.58 | 3.20 | – | – | – | – | 6.69 | 3.77 | 9.78 | 11.38 | 85.94 |
| 98 | Finch Global 1.0 | stream | no | 5.80 | 3.21 | 8.39 | 10.28 | 11.04 | 2.84 | 125.1 | 196.6 | 5031.9 | 0.0000 | 4.97 | 5.53 | 13.22 | 16.27 | 16.83 |
| 99 | GPT Realtime Whisper | stream | no | 5.82 | 2.03 | 9.61 | 12.43 | 13.37 | 2.77 | 562.6 | 706.8 | 1052.5 | 0.0216 | 4.25 | 4.69 | 12.74 | 13.54 | 16.43 |
| 100 | Fun-ASR Realtime | stream | no | 5.86 | 3.04 | 8.68 | 7.22 | – | 0.27 | 334.0 | 422.8 | 442.6 | 0.2530 | 3.89 | 5.29 | 9.41 | 10.14 | 8.89 |
| 101 | Voxtral Mini Transcribe 2602 | batch | no | 6.03 | 3.19 | 8.86 | 11.26 | 12.16 | 2.04 | – | – | – | – | 4.25 | 4.49 | 15.90 | 10.82 | 11.02 |
| 102 | Pulse Streaming | stream | no | 6.05 | 3.83 | 8.27 | 14.83 | 16.11 | 3.37 | 167.5 | 309.6 | 1090.7 | 0.0403 | 4.49 | 5.25 | 12.46 | 12.66 | 14.22 |
| 103 | GPT-4o Mini Transcribe | batch | no | 6.13 | 3.42 | 8.85 | 11.37 | 12.31 | 2.47 | – | – | – | – | 4.01 | 4.53 | 10.34 | 12.58 | 10.58 |
| 104 | Voxtral Mini 3B (DeepInfra) | batch | yes | 6.35 | 3.51 | 9.19 | 11.63 | 12.53 | 1.97 | – | – | – | – | 4.81 | 5.09 | 10.30 | 10.62 | 19.31 |
| 105 | Chirp | batch | no | 6.40 | 4.71 | 8.09 | 13.46 | 14.41 | 2.54 | – | – | – | – | 5.21 | 5.01 | 10.62 | 10.90 | 33.45 |
| 106 | Wizper (fal) | batch | no | 6.41 | 3.42 | 9.40 | 16.81 | 18.38 | 1.63 | – | – | – | – | 4.37 | 4.65 | 10.78 | 11.18 | 17.63 |
| 107 | Whisper (fal) | batch | yes | 6.42 | 3.41 | 9.43 | 14.71 | 16.24 | 1.57 | – | – | – | – | 4.45 | 4.41 | 12.38 | 13.54 | 16.51 |
| 108 | Solaria-1 | batch | no | 6.45 | 3.28 | 9.62 | 11.75 | 12.68 | 2.40 | – | – | – | – | 3.77 | 4.65 | 9.82 | 16.99 | 12.50 |
| 109 | Finch Indic 1.0 | stream | no | 6.46 | 3.65 | 9.27 | 7.00 | – | 0.32 | 296.8 | 376.5 | 4717.7 | 0.0000 | 5.33 | 7.01 | 14.86 | 15.78 | 13.30 |
| 110 | Whisper Large v3 (Together) | batch | yes | 6.50 | 3.64 | 9.36 | 13.01 | 14.03 | 1.70 | – | – | – | – | 4.57 | 4.77 | 10.02 | 11.70 | 12.86 |
| 111 | Gemini 2.5 Flash-Lite | batch | no | 6.58 | 2.62 | 10.53 | 67.06 | 78.77 | 2.97 | – | – | – | – | 3.57 | 5.21 | 14.78 | 1326.76 | 33.57 |
| 112 | Flux English | stream | no | 6.58 | 3.81 | 9.36 | 9.15 | – | 0.50 | 95.2 | 216.6 | 333.9 | 0.0565 | 4.13 | 5.69 | 15.43 | 19.39 | 24.76 |
| 113 | Whisper-1 | batch | yes | 6.63 | 3.68 | 9.57 | 12.36 | 13.41 | 2.30 | – | – | – | – | 4.57 | 5.13 | 9.70 | 11.90 | 13.26 |
| 114 | Nemotron 3 ASR Streaming 80 ms (Together) | stream | yes | 6.73 | 4.02 | 9.43 | 8.48 | – | 0.32 | 127.6 | 152.1 | 590.3 | 0.0355 | 4.37 | 4.97 | 14.50 | 16.15 | 19.03 |
| 115 | Whisper Large v3 Turbo (Groq) | batch | yes | 6.88 | 3.74 | 10.02 | 14.89 | 15.99 | 2.54 | – | – | – | – | 4.93 | 5.29 | 11.90 | 13.18 | 19.71 |
| 116 | Nemotron 3 ASR Streaming 160 ms | stream | yes | 6.94 | 4.14 | 9.74 | 8.48 | – | 0.41 | 184.8 | 198.3 | 716.9 | 0.0334 | 4.97 | 6.05 | 13.02 | 16.03 | 18.43 |
| 117 | Rev AI Machine | batch | no | 7.15 | 6.41 | 7.89 | 12.86 | 13.57 | 2.34 | – | – | – | – | 5.21 | 5.65 | 10.66 | 14.98 | 29.17 |
| 118 | Gradium STT | batch | no | 7.21 | 5.08 | 9.33 | 9.99 | 10.62 | 0.97 | – | – | – | – | 6.85 | 7.85 | 16.63 | 20.63 | 20.71 |
| 119 | Flux Multilingual | stream | no | 7.25 | 4.69 | 9.82 | 13.70 | 14.59 | 2.74 | 98.3 | 218.3 | 456.7 | 0.0546 | 5.89 | 8.09 | 16.11 | 19.91 | 22.72 |
| 120 | Whisper Large v3 Turbo (Telnyx) | batch | yes | 7.31 | 4.43 | 10.19 | 16.14 | 17.50 | 2.50 | – | – | – | – | 4.81 | 5.33 | 11.70 | 12.90 | 20.31 |
| 121 | Voxtral Mini Realtime 2602 | stream | yes | 7.56 | 4.71 | 10.41 | 14.00 | 15.33 | 2.27 | 400.9 | 581.1 | 1080.3 | 0.0364 | 7.33 | 8.69 | 16.63 | 18.19 | 19.15 |
| 122 | Solaria-1 Live | stream | no | 7.96 | 5.03 | 10.89 | 13.53 | 14.37 | 3.70 | 554.4 | 991.0 | 697.4 | 0.2131 | 6.69 | 8.41 | 19.95 | 30.09 | 21.15 |
| 123 | Universal Streaming English | stream | no | 8.74 | 4.75 | 12.74 | 9.80 | – | 0.23 | 4.6 | 6.1 | 969.8 | 0.0002 | 5.37 | 7.09 | 19.67 | 18.63 | 24.40 |
| 124 | Gradium STT Streaming | stream | no | 8.84 | 6.21 | 11.46 | 10.82 | 11.45 | 1.29 | 256.3 | 269.8 | 1147.8 | 0.0000 | 7.01 | 9.65 | 19.23 | 22.68 | 25.40 |
| 125 | Rev AI Machine Streaming | stream | no | 9.67 | 8.30 | 11.04 | 14.53 | 14.43 | 2.10 | 168.7 | 427.2 | 965.7 | 0.1608 | 7.41 | 8.93 | 21.39 | 22.52 | 26.96 |
| 126 | GPT-4o Transcribe | batch | no | 14.35 | 4.23 | 24.47 | 11.84 | 12.31 | 1.20 | – | – | – | – | 8.57 | 9.13 | 21.11 | 23.20 | 33.93 |
| 127 | Voxtral Small 2507 | batch | yes | 26.71 | 35.31 | 18.10 | 23.31 | 14.89 | 5.28 | – | – | – | – | 16.23 | 18.15 | 19.19 | 18.27 | 21.68 |

- Median WER across the 127 systems: clean 2.93%, light 3.36%, moderate 7.69%, severe 8.89%, crosstalk 12.90% — [Source](https://research.getbluejay.ai/benchmarks/mistt/methodology)

#### Coval: 30-day rolling view, all 36 streaming STT systems

Only two rows are open-weight models, both hosted Qwen3-ASR 1.7B (Baseten and Nari Labs' optimised "Fast" build). Columns after WER are WER by condition set. Source for every row: [Source](https://benchmarks.coval.ai/benchmarks/word-error-rate).

| # | Model | Host | TTFS ms | TTFT ms | WER all | WildASR clean | Pipecat conversational | Accents | Clipping | Far-field | Noise gaps | Phone codec |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Scribe Pro v2.1 | Zoom | 113 | – | 1.2 | 1.2 | 0.9 | 1.2 | 1.4 | 1.2 | 1.5 | 1.3 |
| 2 | STT 3.7 Realtime Agent | AssemblyAI | 59 | 446 | 1.4 | 1.2 | 1.1 | 2.0 | 1.8 | 1.6 | 1.6 | 1.3 |
| 3 | Scribe | Zoom | 49 | – | 1.5 | 1.4 | 1.1 | 1.5 | 2.0 | 1.7 | 1.8 | 1.9 |
| 4 | Universal 3.6 Pro | AssemblyAI | 96 | 440 | 1.5 | 1.2 | 1.2 | 1.9 | 1.9 | 2.0 | 1.8 | 1.4 |
| 5 | Aircaps Live 1 | AirCaps AI | 19 | 934 | 1.5 | 1.3 | 1.0 | 1.8 | 2.5 | 2.2 | 1.7 | 1.6 |
| 6 | Wire-1 (saidwire-en-2026-10-30) | Saidwire | 15 | 268 | 1.6 | 1.5 | 1.2 | 1.9 | 2.1 | 1.7 | 2.1 | 1.8 |
| 7 | Rumble-2 (Realtime Global) | Reson8 | 32 | 431 | 1.7 | 1.3 | 1.0 | 2.1 | 3.2 | 2.3 | 1.7 | 1.8 |
| 8 | Universal 3.5 Pro | AssemblyAI | 95 | 445 | 1.7 | 1.4 | 1.4 | 2.4 | 1.9 | 2.1 | 1.7 | 1.5 |
| 9 | Dialog Owl 1.0 | PolyAI | 63 | 862 | 1.9 | 1.5 | 1.1 | 2.9 | 3.0 | 2.3 | 1.8 | 2.2 |
| 10 | **Qwen3 ASR Fast (open weights, Apache-2.0)** | Nari Labs | 41 | 1756 | 2.0 | 1.8 | 1.2 | 2.7 | 3.8 | 2.6 | 2.2 | 1.9 |
| 11 | resonant-1 | Reson8 | 144 | – | 2.3 | 1.9 | 1.3 | 2.3 | 4.9 | 3.2 | 2.6 | 2.4 |
| 12 | **Qwen3 ASR 1.7b (open weights, Apache-2.0)** | Baseten | 37 | 766 | 2.4 | 1.9 | 1.4 | 3.0 | 4.1 | 2.8 | 2.6 | 3.6 |
| 13 | Inworld STT 1.5 | Inworld AI | 56 | 1043 | 2.5 | 1.6 | 1.3 | 2.7 | 4.0 | 3.1 | 5.3 | 2.0 |
| 14 | Scribe v3 Live | ElevenLabs | 73 | 892 | 2.8 | 1.9 | 1.3 | 3.0 | 6.6 | 3.8 | 4.7 | 2.6 |
| 15 | Chorus | Deepdub | 35 | 663 | 2.9 | 2.8 | 1.2 | 3.3 | 4.9 | 4.8 | 4.5 | 2.8 |
| 16 | Gemini 3.5 Transcribe Live | Google | 275 | 839 | 3.1 | 1.6 | 1.2 | 3.7 | 9.0 | 5.1 | 2.8 | 2.8 |
| 17 | Chirp 3 | Google | 678 | 5879 | 3.3 | 1.9 | 1.4 | 3.9 | 9.5 | 5.2 | 2.9 | 2.6 |
| 18 | STT Rt v6 | Soniox | 184 | 1167 | 3.3 | 2.2 | 1.7 | 5.5 | 6.9 | 3.8 | 3.3 | 2.8 |
| 19 | Ink 2 | Cartesia | 131 | 1614 | 3.4 | 2.9 | 1.4 | 4.3 | 7.6 | 5.1 | 3.7 | 3.3 |
| 20 | Linden 1 | Speechmatics | 215 | 1130 | 3.5 | 3.0 | 1.9 | 4.4 | 5.6 | 4.6 | 5.1 | 3.3 |
| 21 | Scribe v2 Realtime | ElevenLabs | 72 | 1972 | 3.5 | 2.2 | 1.4 | 4.0 | 9.5 | 4.5 | 4.7 | 3.2 |
| 22 | Solaria 3 | Gladia | 98 | 1094 | 3.8 | 3.5 | 2.1 | 3.5 | 7.9 | 4.3 | 5.8 | 4.1 |
| 23 | Chirp 2 | Google | 822 | 6120 | 4.0 | 2.9 | 1.9 | 5.6 | 8.7 | 5.1 | 4.2 | 4.0 |
| 24 | Krisp Realtime STT Agents v1 | Krisp | 62 | 1311 | 4.1 | 2.6 | 2.0 | 4.2 | 11.4 | 6.8 | 3.6 | 3.9 |
| 25 | Grok STT | xAI | 124 | – | 4.3 | 2.5 | 1.7 | 2.9 | 13.4 | 7.3 | 4.6 | 5.3 |
| 26 | Pulse | Smallest | 116 | 1016 | 4.5 | 3.5 | 2.6 | 4.9 | 8.6 | 6.5 | 5.5 | 4.7 |
| 27 | GPT Realtime Whisper | OpenAI | 572 | 1293 | 4.6 | 2.4 | 1.5 | 5.4 | 14.4 | 8.1 | 4.3 | 4.2 |
| 28 | Daytona STT | Guava | 336 | 5105 | 4.9 | 3.2 | 2.0 | 4.0 | 12.9 | 9.4 | 7.6 | 3.5 |
| 29 | Nova 3 | Deepgram | 80 | 972 | 5.3 | 4.1 | 2.6 | 5.1 | 12.8 | 8.1 | 6.7 | 5.4 |
| 30 | Default | Gradium | 225 | 1738 | 5.7 | 3.6 | 3.3 | 5.4 | 12.4 | 9.6 | 7.0 | 5.4 |
| 31 | Krisp Realtime STT Humans v1 | Krisp | 200 | 1298 | 5.8 | 3.7 | 3.1 | 6.3 | 15.6 | 9.1 | 5.2 | 4.7 |
| 32 | Solaria 1 | Gladia | 323 | 915 | 6.0 | 4.7 | 3.6 | 4.5 | 12.7 | 9.2 | 7.4 | 7.0 |
| 33 | Universal Streaming | AssemblyAI | – | 905 | 6.4 | 4.5 | 3.3 | 6.2 | 16.0 | 9.6 | 7.3 | 6.3 |
| 34 | Flux | Deepgram | 99 | 474 | 6.6 | 3.7 | 3.1 | 6.5 | 17.0 | 10.3 | 8.0 | 6.6 |
| 35 | Nova 2 | Deepgram | 93 | 983 | 7.4 | 4.5 | 3.2 | 7.4 | 19.8 | 11.9 | 8.7 | 7.0 |
| 36 | Flux Multilingual | Deepgram | 106 | 475 | 9.0 | 5.5 | 4.3 | 11.0 | 22.5 | 13.7 | 8.9 | 8.1 |

- Window conflict on the same site: the 24-hour dashboard read the same day showed Qwen3 ASR 1.7b (Baseten) at 37 ms TTFS (p95 113 ms), 2.4% WER, 766 ms TTFT, and Qwen3 ASR Fast (Nari Labs) at 49 ms (p95 65 ms), 2.0% WER, 1,754 ms TTFT, list price $2.00 per 1,000 minutes; the 30-day view above gives 41 ms for the Fast build — [Source](https://benchmarks.coval.ai/stt)
- Cadence is described two ways: "re-measured daily" on the metric pages and "every 30 minutes" in the repository README — [Source](https://benchmarks.coval.ai/benchmarks/time-to-final-segment) and [Source](https://github.com/coval-ai/benchmarks)
- Run it yourself: `cd runner && uv sync && uv run pytest -q` for offline tests; `docker compose` targets for the full stack; provider adapters are one file each under `runner/src/coval_bench/providers/` — [Source](https://github.com/coval-ai/benchmarks)

#### Picovoice (vendor-run): English tables

Test machine: AMD Ryzen 9 5900X, 64 GB RAM, 10 cores. Open engines in the tables: Whisper (Apache-2.0 large-v3 / MIT), Whisper.cpp streaming, Vosk, Moonshine Streaming (MIT), NVIDIA Nemotron 3.5 ASR Streaming (OpenMDW-1.1). Core-hour is CPU hours needed to transcribe 100 hours of audio. Source for every row: [Source](https://github.com/Picovoice/speech-to-text-benchmark). Multilingual tables are in section 6.

**Picovoice – English – Batch Engines Word Error Rate**

| Engine | LibriSpeech test-clean | LibriSpeech test-other | TED-LIUM | CommonVoice | Average |
|:------------------------------:|:----------------------:|:----------------------:|:--------:|:-----------:|:-------:|
| Amazon Transcribe | 2.3% | 4.6% | 4.0% | 6.4% | 4.3% |
| Azure Speech-to-Text | 2.9% | 6.0% | 4.6% | 8.4% | 5.5% |
| Google Speech-to-Text | 5.3% | 10.5% | 5.5% | 14.3% | 8.9% |
| IBM Watson Speech-to-Text | 10.9% | 26.2% | 11.7% | 39.4% | 22.0% |
| Whisper Large V3 | 3.7% | 5.4% | 4.6% | 9.0% | 5.7% |
| Whisper Medium | 3.3% | 6.2% | 4.6% | 10.2% | 6.1% |
| Whisper Small | 3.3% | 7.2% | 4.8% | 12.7% | 7.0% |
| Whisper Base | 4.3% | 10.4% | 5.4% | 17.9% | 9.5% |
| Whisper Tiny | 5.9% | 13.8% | 6.6% | 24.4% | 12.7% |
| Picovoice Leopard | 5.1% | 11.1% | 6.4% | 16.1% | 9.7% |

**Picovoice – English – Streaming Engines Word Error Rate**

| Engine | LibriSpeech test-clean | LibriSpeech test-other | TED-LIUM | CommonVoice | Average |
|:------------------------------:|:----------------------:|:----------------------:|:--------:|:-----------:|:-------:|
| Amazon Transcribe Streaming | 2.5% | 5.1% | 5.2% | 8.2% | 5.3% |
| Azure Speech-to-Text Real Time| 3.4% | 6.7% | 4.5% | 9.0% | 5.9% |
| Google Speech-to-Text Streaming| 5.3% | 10.6% | 5.5% | 14.4% | 9.0% |
| Nemotron 3.5 ASR Streaming | 3.4% | 7.8% | 4.9% | 15.0% | 7.8% |
| Whisper.cpp Streaming Tiny | 12.7% | 23.3% | 16.0% | 37.5% | 22.4% |
| Whisper.cpp Streaming Base | 11.9% | 19.9% | 14.2% | 33.2% | 19.8% |
| Vosk Small | 9.9% | 21.0% | 10.7% | 32.1% | 18.4% |
| Vosk Large | 5.4% | 12.7% | 6.6% | 21.4% | 11.5% |
| Moonshine Tiny | 11.8% | 28.7% | 12.5% | 42.4% | 23.9% |
| Moonshine Small | 7.0% | 15.0% | 6.9% | 24.8% | 13.4% |
| Moonshine Medium | 5.9% | 11.4% | 6.5% | 18.7% | 10.6% |
| Picovoice Cheetah | 3.3% | 7.9% | 5.1% | 14.4% | 7.7% |

**Picovoice – English – Streaming Engines Punctuation Error Rate**

| Engine | CommonVoice | Fleurs | VoxPopuli | Average |
|:-------------------------------:|:-----------:|:------:|:---------:|:-------:|
| Amazon Transcribe Streaming | 8.1% | 27.4% | 23.5% | 19.7% |
| Azure Speech-to-Text Real Time | 6.2% | 21.5% | 28.6% | 18.8% |
| Google Speech-to-Text Streaming | 20.5% | 45.3% | 43.0% | 36.3% |
| Nemotron 3.5 ASR Streaming | 20.5% | 26.7% | 27.6% | 24.9% |
| Whisper.cpp Streaming Tiny | 41.2% | 57.9% | 62.1% | 53.7% |
| Whisper.cpp Streaming Base | 43.2% | 56.4% | 62.8% | 54.1% |
| Moonshine Tiny | 21.0% | 46.5% | 59.1% | 42.2% |
| Moonshine Small | 30.5% | 45.3% | 59.5% | 45.1% |
| Moonshine Medium | 32.3% | 46.1% | 55.4% | 44.6% |
| Picovoice Cheetah | 4.8% | 14.8% | 17.9% | 12.5% |

**Picovoice – English – Core-Hour & Model Size**

| Engine | Core-Hours | Model Size / MB |
|:-----------------------------:|:----------:|:---------------:|
| Whisper Medium | 152.2 | 1457 |
| Whisper Small | 98.8 | 462 |
| Whisper Base | 32.3 | 139 |
| Whisper Tiny | 15.8 | 73 |
| Whisper.cpp Streaming Base | 166.8 | 139 |
| Whisper.cpp Streaming Tiny | 76.7 | 73 |
| Vosk Large | 33.6 | 2733 |
| Vosk Small | 11.7 | 68 |
| Moonshine Streaming Tiny | 103.0 | 49 |
| Moonshine Streaming Small | 222.0 | 158 |
| Moonshine Streaming Medium | 336.0 | 290 |
| Nemotron 3.5 ASR Streaming | 243.0 | 2210 |
| Picovoice Leopard | 2.6 | 37 |
| Picovoice Cheetah | 8.7 | 34 |

**Picovoice – English – Word Emission Latency**

| Engine | Latency (ms) |
|:-------------------------------:|:------------:|
| Azure Speech-to-Text Real-time | 520 |
| Amazon Transcribe Streaming | 290 |
| Google Speech-to-Text Streaming | 830 |
| Nemotron 3.5 ASR Streaming | 450 |
| Whisper.cpp Streaming Tiny | 1240 |
| Whisper.cpp Streaming Base | 1240 |
| Vosk Small | 920 |
| Vosk Large | 2000 |
| Moonshine Tiny | 780 |
| Moonshine Small | 650 |
| Moonshine Medium | 640 |
| Picovoice Cheetah | 560 |

**Picovoice – English – Peak Memory Usage**

| Engine | Peak Memory Usage (MB) |
|:-------------------------------:|:----------------------:|
| Nemotron 3.5 ASR Streaming | 5060 |
| Whisper.cpp Streaming Tiny | 150 |
| Whisper.cpp Streaming Base | 240 |
| Vosk Small | 165 |
| Vosk Large | 7200 |
| Moonshine Tiny | 295 |
| Moonshine Small | 640 |
| Moonshine Medium | 1085 |
| Picovoice Cheetah | 260 |

- Rerun: `pip3 install -r requirements.txt`, then `python3 benchmark.py --engine <ENGINE> --dataset <DATASET> --dataset-folder <DIR> --language <LANG>` (streaming engines take `--streaming-chunk-size-ms`); latency via `benchmark_latency.py` — [Source](https://github.com/Picovoice/speech-to-text-benchmark)

#### Real-STT Bench: pre-recorded audio, all 71 models (updated 28 November 2026)

24 h 57 min of unscripted English calls with 2 to 7 speakers (about 307 clips of 30 s to 5 min, about 83,300 reference words), human verbatim references, Whisper English normaliser plus fixed extra rules. Source for every row: [Source](https://peoplemakethings.com/real-talk); method — [Source](https://peoplemakethings.com/real-talk/methodology).

| Rank | Model | Lab | Weights | Word error rate | ± 95% range | Artificial Analysis WER | Real-STT / AA | Price / 1,000 min (USD) | Speed (× real time) |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|
| 1 | Zoom Scribe v2.1 Pro | Zoom | API | 23.5% | ±2.0 | 2.1% | 11× | $5.80 | 186× |
| 2 | Muse Voice Transcribe 1.0 | Meta | API | 23.7% | ±1.6 | n/a | n/a | $3.00 | n/a |
| 3 | STT-3.7 | AssemblyAI | API | 23.7% | ±2.0 | 2.5% | 9× | $3.50 | 108× |
| 4 | MAI-Transcribe-2 | Microsoft | API | 23.9% | ±2.5 | 2.0% | 12× | $1.67 | 341× |
| 5 | Universal-3.5 Pro | AssemblyAI | API | 24.0% | ±2.4 | 3.0% | 8× | $3.50 | 101× |
| 6 | Rumble-2 | Reson8 | API | 24.1% | ±1.8 | 2.7% | 9× | $2.92 | 306× |
| 7 | Universal-3.6 Pro | AssemblyAI | API | 24.3% | ±2.3 | n/a | n/a | $5.00 | n/a |
| 8 | Ishiki ASR 1.0 | Ishiki Labs | Open weights | 24.3% | ±1.9 | n/a | n/a | ~$3.51 | n/a |
| 9 | Oruk Fourier 2B | Oruk | Open weights | 24.6% | ±1.6 | n/a | n/a | $24.00 | n/a |
| 10 | Musci ASR Qwen | Musci | Open weights | 24.8% | ±1.7 | n/a | n/a | ~$1.00 | n/a |
| 11 | Universal-3 Pro | AssemblyAI | API | 24.9% | ±1.9 | 3.1% | 8× | $3.50 | 100× |
| 12 | Resonant-1 | Reson8 | API | 25.3% | ±1.8 | 3.4% | 7× | $5.01 | 357× |
| 13 | TheWhisper Large v3 Turbo | TheStage AI | Open weights | 25.4% | ±1.8 | n/a | n/a | ~$1.10 | n/a |
| 14 | Scribe v2 | ElevenLabs | API | 25.6% | ±2.6 | 2.2% | 12× | $3.33 | 94× |
| 15 | Oruk Qwen ASR 1.7B | Oruk | Open weights | 25.8% | ±1.6 | n/a | n/a | ~$1.01 | n/a |
| 16 | Gemini 3.5 Transcribe | Google | API | 25.8% | ±3.1 | 2.6% | 10× | $5.10 | 109× |
| 17 | Fish Transcribe 1 Pro | Fish Audio | API | 25.9% | ±2.7 | n/a | n/a | $6.00 | n/a |
| 18 | SOV-Transcribe-1 | Salesforce | Open weights | 26.3% | ±2.3 | 2.3% | 12× | ~$2.74 | n/a |
| 19 | Gemini 2.5 Pro | Google | API | 26.3% | ±2.2 | 2.9% | 9× | $7.39 | 16× |
| 20 | Fluid Speech Pro | FluidVoice | Open weights | 26.3% | ±1.7 | n/a | n/a | ~$0.31 | n/a |
| 21 | GPT-Transcribe | OpenAI | API | 26.5% | ±2.6 | 3.3% | 8× | $4.50 | 61× |
| 22 | MAI-Transcribe-1.5 | Microsoft | API | 27.2% | ±3.1 | 2.4% | 11× | $6.00 | 78× |
| 23 | Voxtral Small | Mistral | Open weights | 27.3% | ±2.8 | 2.8% | 10× | $3.00 | 63× |
| 24 | Speechmatics Enh. | Speechmatics | API | 27.3% | ±2.4 | 4.0% | 7× | $12.50 | 65× |
| 25 | Parakeet Ultra | Moondream | Open weights | 27.4% | ±2.0 | n/a | n/a | $1.00 | n/a |
| 26 | Nemotron 3.5 | NVIDIA | Open weights | 27.5% | ±2.4 | 2.8% | 10× | $1.00 | 94× |
| 27 | ARK-ASR 0.6B | Edge0 | Open weights | 27.6% | ±2.7 | n/a | n/a | ~$0.64 | n/a |
| 28 | Voxtral Mini Transcribe 3 | Mistral | API | 27.6% | ±2.4 | 2.2% | 12× | $3.50 | 96× |
| 29 | Soniox v6 | Soniox | API | 27.8% | ±3.3 | 3.0% | 9× | $1.67 | n/a |
| 30 | Voxtral Mini | Mistral | Open weights | 28.2% | ±2.5 | 3.8% | 7× | $1.00 | 52× |
| 31 | SpeedASR v1 65M | SpeedAudio | Open weights | 28.3% | ±2.8 | n/a | n/a | ~$0.49 | n/a |
| 32 | Voxtral Small Transcribe 3 | Mistral | API | 28.5% | ±3.0 | 2.1% | 14× | $4.00 | 74× |
| 33 | Phonon 2.5 English | Fermion | Open weights | 28.9% | ±1.9 | n/a | n/a | ~$0.36 | n/a |
| 34 | Qwen3-ASR 1.7B | Alibaba | Open weights | 29.0% | ±2.7 | n/a | n/a | $0.45 | n/a |
| 35 | Granite 4.1 2B NAR | IBM | Open weights | 29.1% | ±2.3 | n/a | n/a | ~$0.29 | n/a |
| 36 | Chirp 3 | Google | API | 29.5% | ±3.4 | 4.3% | 7× | $16.00 | 31× |
| 37 | Parakeet TDT 0.6B v2 | NVIDIA | Open weights | 29.6% | ±2.2 | 6.4% | 5× | ~$0.26 | 154× |
| 38 | Pulse | Smallest | API | 29.7% | ±2.0 | 3.3% | 9× | $3.00 | 231× |
| 39 | Nova-3 | Deepgram | API | 29.7% | ±2.3 | 5.2% | 6× | $4.30 | 638× |
| 40 | Grok Voice 2.0 | xAI | API | 30.0% | ±3.5 | 2.3% | 13× | $1.67 | 169× |
| 41 | Whisper Large v2 | OpenAI | Open weights | 30.7% | ±2.9 | 4.1% | 8× | $4.80 | 33× |
| 42 | OWSM CTC v4 1B | ESPnet | Open weights | 30.7% | ±2.3 | n/a | n/a | ~$0.90 | n/a |
| 43 | Nemotron Speech Streaming 0.6B | NVIDIA | Open weights | 30.8% | ±3.3 | n/a | n/a | $1.00 | n/a |
| 44 | Parakeet TDT v3 | NVIDIA | Open weights | 30.9% | ±2.9 | 4.5% | 7× | $1.00 | 597× |
| 45 | Granite Speech 4.1 2B | IBM | Open weights | 31.3% | ±2.6 | n/a | n/a | ~$1.05 | n/a |
| 46 | Canary 1B v2 | NVIDIA | Open weights | 31.4% | ±2.9 | n/a | n/a | ~$0.75 | n/a |
| 47 | Voxtral Mini Transcribe 2 | Mistral | API | 31.6% | ±2.6 | 3.6% | 9× | $3.00 | 108× |
| 48 | Luciole 8B Audio | OpenLLM-France | Open weights | 31.9% | ±3.8 | n/a | n/a | ~$1.61 | n/a |
| 49 | Audio8 ASR 0.1B | Edge0 | Open weights | 32.0% | ±3.5 | n/a | n/a | ~$0.48 | n/a |
| 50 | GPT-4o Mini Transcribe | OpenAI | API | 32.9% | ±5.9 | 4.5% | 7× | $3.00 | 71× |
| 51 | Voxtral Mini Realtime 4B | Mistral | Open weights | 33.0% | ±3.6 | n/a | n/a | $6.00 | n/a |
| 52 | MOSS Transcribe Diarize | OpenMOSS | Open weights | 33.0% | ±8.6 | n/a | n/a | ~$0.66 | n/a |
| 53 | Gemini 3 Flash | Google | API | 34.0% | ±10.7 | 2.9% | 12× | $2.99 | 21× |
| 54 | GPT-4o Transcribe | OpenAI | API | 34.2% | ±6.0 | 4.0% | 9× | $6.00 | 41× |
| 55 | Gemini 2.5 Flash Lite | Google | API | 34.8% | ±5.8 | 5.2% | 7× | $1.44 | 83× |
| 56 | omniASR LLM 7B v2 | Meta | Open weights | 35.1% | ±3.2 | n/a | n/a | ~$3.79 | n/a |
| 57 | VibeVoice ASR | Microsoft | Open weights | 35.2% | ±3.8 | n/a | n/a | ~$1.51 | n/a |
| 58 | Zipformer XL 290M | SoundsGood | Open weights | 35.3% | ±3.2 | n/a | n/a | ~$2.22 | n/a |
| 59 | TranscribePsy 250M | QVAC | Open weights | 35.5% | ±3.3 | n/a | n/a | ~$0.28 | n/a |
| 60 | Qwen3-ASR 0.6B | Alibaba | Open weights | 35.5% | ±8.1 | n/a | n/a | $0.20 | n/a |
| 61 | Nemotron 3.5 ASR Streaming | NVIDIA | Open weights | 35.8% | ±3.5 | n/a | n/a | $0.20 | n/a |
| 62 | Granite Speech 5.0 2B | IBM | Open weights | 36.2% | ±9.4 | n/a | n/a | ~$0.70 | n/a |
| 63 | Niagara 84M | ABR | Open weights | 36.5% | ±3.9 | n/a | n/a | ~$0.83 | n/a |
| 64 | Granite 5.0 TurboCTC | IBM | Open weights | 36.9% | ±3.4 | n/a | n/a | ~$0.36 | n/a |
| 65 | omniASR CTC 7B v2 | Meta | Open weights | 39.7% | ±4.9 | n/a | n/a | ~$0.88 | n/a |
| 66 | ASR4All L | FUTO | Open weights | 39.8% | ±4.4 | n/a | n/a | ~$0.75 | n/a |
| 67 | Gemini 2.5 Flash | Google | API | 40.5% | ±7.9 | 5.1% | 8× | $6.09 | 68× |
| 68 | Gemma 4 E4B | Google | Open weights | 42.9% | ±4.8 | n/a | n/a | ~$1.98 | n/a |
| 69 | Fun-ASR Nano | Alibaba | Open weights | 44.2% | ±5.7 | n/a | n/a | ~$0.72 | n/a |
| 70 | Whisper Large v3 Turbo | OpenAI | Open weights | 47.3% | ±11.6 | 4.6% | 10× | $0.20 | 402× |
| 71 | Whisper Large v3 | OpenAI | Open weights | 49.7% | ±8.9 | 4.1% | 12× | $0.45 | 289× |

#### ISSEN Multilingual STT Bench (measured 21 December 2026)

| # | Configuration | Meaning % | Code-switching % | P50 ms | P90 ms |
|---|---|---|---|---|---|
| 1 | OpenAI GPT-6.3 Astra (Fast) | 95.10 | 99.2 | 1,371 | 2,254 |
| 3 | Microsoft MAI-Transcribe-2.5 | 87.58 | 93.7 | 305 | 485 |
| 4 | Gemini Transcribe 1 | 87.12 | – | – | – |
| 5 | ElevenLabs Scribe v3 Batch + keyterms | 85.10 | – | – | – |
| 11 | Soniox STT-RT v6 + context | 83.90 | 94.5 | 101 | 141 |
| 12 | ElevenLabs Scribe v3 Live | 83.12 | – | 95 | – |
| 18 | Meta Muse | 79.73 | – | 93 | – |
| 20 | **Cohere Transcribe 2 (open, self-hosted vLLM; 79.3% language coverage)** | 79.35 | – | 362 | 650 |
| 26 | AssemblyAI Universal-3.6 Pro Streaming | 74.33 | – | – | – |
| 30 | AssemblyAI 3.7 Realtime Agent | 73.16 | – | 93 | – |
| 31 | **Cohere Transcribe 2 Nano (open, self-hosted vLLM; 79.3% coverage)** | 72.94 | – | 197 | 351 |
| 35 | Cartesia Ink-2 (19.2% coverage) | 70.34 | – | – | – |
| 37 | **OpenAI Whisper Large v3 (open, self-hosted on one L4; 97.4% coverage; $0.044 per call hour)** | 69.23 | 70.8 | 490 | 688 |
| 38 | Deepgram Nova-3 Multilingual (fused) | 69.07 | – | – | – |
| 46 | Deepgram Flux Multilingual | 63.41 | – | – | – |
| 48 | Gladia Solaria Realtime | 55.22 | – | – | – |
| 50 | Deepgram Nova-3 Multilingual Streaming | 51.36 | – | 84 | – |
| 51 | Smallest Pulse Realtime | 49.66 | – | – | – |

- Rows above (only the cells captured are filled) — [Source](https://multilingualsttbench.com/)

#### Smaller and older comparisons

| Benchmark | Rows relevant to open models | Reference rows |
|---|---|---|
| Voice Writer (formatted WER, overall; last updated October 2025) | Whisper Large 7.2%; Whisper Small 9.7%; Whisper (Streaming) 12.4% (std dev 16.3) | GPT-4o Transcribe 5.4%; Gemini 2.5 Pro 5.6%; ElevenLabs 6.8%; AssemblyAI 6.8%; Deepgram 7.6%; Speechmatics 7.6%; AssemblyAI streaming 8.1%; Deepgram streaming 9.7%; Microsoft 10.3%; Google 13.1%; Apple Dictation 16.5% |
| TypeWhisper (run of 22 December 2026; English WER) | Open-model rows not captured | Rumble-2 realtime 3.1%; Zoom Scribe English Pro 3.1%; AssemblyAI Universal-3.5 Pro sync 3.2% |
| Argmax OpenBench, real-time transcription on `timit-stitched` (runs of 2025) | Argmax Parakeet V3 (compressed, on an M2 Ultra): WER 2.08, interim latency 0.54 s, confirmed latency 5.51 s; Argmax Whisper Large V3 Turbo: 2.17, 0.94 s, 2.51 s | Deepgram nova-3: 2.36, 1.03 s, 2.37 s; Gladia: 2.1, 0.64 s, 2.72 s; OpenAI GPT-4o: 2.47, no interim, 56.95 s |
| AIMultiple, noisy audio (WER) | IBM Granite Speech 5.0 2B 17.28%; NVIDIA Nemotron 3.5 Transcribe 21.75%; Qwen3-ASR 1.7B 22.19%; Whisper large-v3 34.48%; Cohere Transcribe 13.97% | MAI-Transcribe-2 9.62%; Voxtral Small Transcribe 3 10.94%; AssemblyAI-STT-3.7 12.21%; Scribe v3 12.89%; Speechmatics Enhanced 14.93%; Gladia Solaria-3 19.83%; Deepgram Nova-3 28.06% |

- Voice Writer rows and method (TED clips, added hospital noise, non-native Wikipedia readings, TTS-read technical abstracts) — [Source](https://voicewriter.io/speech-recognition-leaderboard)
- TypeWhisper top rows, scale (135 models, 5,361 clips, eight languages) and raw-results link — [Source](https://typewhisper.github.io/typewhisper-benchmark)
- OpenBench real-time rows; Argmax notes its default configuration adds a 0.3 s sleep to accumulate audio — [Source](https://github.com/argmaxinc/OpenBench/blob/main/BENCHMARKS.md)
- AIMultiple rows — [Source](https://aimultiple.com/speech-to-text)

#### Vendor-run pages (flagged; none has a self-hosted open-model row unless stated)

- Deepgram (benchmarks dated April 2026; about 30 hours of production audio per vendor per language, 20 languages): multilingual batch WER Deepgram 13.78%, Google Chirp 3 18.50%, Azure 19.26%, Speechmatics 19.45%, AWS 20.17%, AssemblyAI 22.97%, "OpenAI, Whisper" 25.30%; Deepgram claims Flux English is the only streaming model under 10% on its English set — [Source](https://deepgram.com/benchmarks)
- Gladia (normaliser open-sourced at github.com/gladiaio/normalization), WER by set (Switchboard RT, TED, Earnings-22, AMI, Meanwhile, Earnings-21, Switchboard, Pipecat): Solaria-3 8.4 / 2.9 / 11.0 / 11.6 / 3.8 / 8.1 / 8.4 / 2.1; AssemblyAI 11.4 / 3.6 / 11.4 / 12.5 / 4.0 / 8.9 / 7.9 / 1.8; ElevenLabs 8.5 / 3.1 / 11.4 / 8.1 / 3.7 / – / 10.3 / 1.7; Deepgram 12.8 / 3.9 / 15.3 / 14.2 / 6.3 / 12.2 / 12.5 / 3.8; Speechmatics 10.0 / 3.0 / 12.3 / 12.7 / 4.4 / 7.5 / 10.1 / 2.4; Mistral 12.3 / 3.9 / 11.5 / 14.6 / 4.0 / – / 11.1 / 3.8. A Gladia blog post of 21 December 2026 quotes Solaria-3 at 33.9% on Switchboard, which does not match the 8.4% in this table (different Switchboard subsets or scoring; not explained) — [Source](https://www.gladia.io/competitors/benchmarks)
- AssemblyAI (runs from 20 August to 14 November 2026). Streaming normalised WER: STT-3.7-Realtime 6.67, Universal-3.6 Pro 7.20, STT-3.7-Realtime-Agent 7.49, Scribe v3 Live 8.32, AWS 9.13, Soniox RT v6 10.08, Voxtral Mini 18.47, GPT-4o Transcribe 35.46. Pre-recorded: Universal-3.5 Pro 4.35, Voxtral Mini 5.242, GPT-4o Transcribe 5.338, Cohere Transcribe 5.497 (open weights), Scribe V2 5.869, Qwen3 ASR 5.905 (open weights), Gladia 6.472, Nova-3 6.662, Azure 7.02, Grok 7.159, Soniox 17.388 — [Source](https://www.assemblyai.com/benchmarks)
- AssemblyAI documentation, STT-3.7 pre-recorded: mean 4.7% (Common Voice 3.85, Earnings21 6.69, LibriSpeech clean 1.56 / other 2.67, Meanwhile 3.09, Tedlium 5.94, Rev16 9.39) — [Source](https://www.assemblyai.com/docs/pre-recorded-audio/benchmarks)
- Soniox reruns Pipecat's benchmark with its own model first (section 2) — [Source](https://soniox.com/benchmarks)

### Inferences

- Across the independent boards the same four open offline models recur at the top of the open field: Cohere Transcribe 2.0 (Apache-2.0), SOV-Transcribe-1 (Apache-2.0), NVIDIA Nemotron 3.5 Transcribe (OpenMDW-1.1) and Voxtral Small 24B (Apache-2.0). Their gap to the best commercial system is 0.07 points on Voice Arena US English (1.49 versus 1.42), 0.06 on MISTT English (3.22 versus 3.16) and 0.58 on AA-WER (2.17 versus 1.59).
- Qwen3-ASR 1.7B is the only open model with independent latency evidence as a hosted streaming service (Coval): 37–49 ms TTFS and 2.0–2.4% WER, mid-pack on accuracy and among the fastest, with a visible weakness on the phone-codec set for the Baseten deployment (3.6% versus 1.9% for the Nari build of the same weights). Deployment details matter as much as the checkpoint.
- Real-STT Bench is the outlier: on unscripted multi-party speech every model is at 23–50% WER and vanilla Whisper large-v3 and turbo are last (47–50%), while the Whisper-derived TheStage fine-tune is 25.4%. Whisper's failure there is consistent with its hallucination and long-form drift behaviour (section 5) rather than with its acoustic accuracy.
- Host-level differences on Artificial Analysis (Whisper large-v3 from 3.93% to 9.92%) show that "the model's WER" from an API benchmark is the WER of one serving stack. Self-hosted results will depend on chunking, VAD and decoding settings chosen locally.
- Vendor-run pages are useful mainly for their test-set lists (Switchboard, Meanwhile, Rev16, CallHome) and for the cases where an open model appears in a competitor's table (Cohere Transcribe and Qwen3-ASR on AssemblyAI's page, Nemotron on Picovoice's and Soniox's).

### Gaps

- TestMu/Cekura, Speko and Roark Live Bench tables were not retrieved (Krisp lists them; Roark's top row is quoted there as Soniox stt-rt-v6 at 95).
- A Speechmatics-run accuracy comparison page was searched for and not found; only Speechmatics' citation of the Pipecat board was located.
- TypeWhisper's open-model rows (it benchmarks many local models) were not extracted from its raw result files.
- Artificial Analysis and Bluejay harnesses are not public as far as could be established, so those numbers cannot be reproduced locally; Voice Arena far-field and ISSEN data are private.
- ISSEN per-language rows (including Hindi) and most code-switching and latency cells were not captured.
- AIMultiple's methodology and date were not read; treat its numbers as low-confidence.

## 4. Streaming-specific measurements: WER at different latency settings, time to first partial, time to final, partial-transcript stability and end-of-utterance latency

### Takeaway

Every open streaming model publishes its own accuracy-versus-delay curve, and the price of low latency is consistent: NVIDIA's English Nemotron streaming model goes from 6.93% average WER at 1.12 s chunks to 8.43% at 80 ms, the multilingual Nemotron 3.5 from 8.84% to 10.38% on FLEURS, and Voxtral Mini 4B Realtime from 6.73% at 2.4 s delay to 12.60% at 160 ms. Independent streaming boards (Artificial Analysis, Bluejay MISTT, Real-STT, Coval) show open streaming models finalising as fast as the best APIs (70–190 ms after end of speech for Nemotron at 80–160 ms chunks, 37–49 ms for hosted Qwen3-ASR) but with two to four times their error rate on Artificial Analysis and MISTT, and with almost no independent data on partial-transcript stability.

### Cited Findings

#### Vendor-reported accuracy at each latency setting (open streaming models)

| Model (licence) | Latency knob | Result at each setting | Test data |
|---|---|---|---|
| nvidia/nemotron-speech-streaming-en-0.6b (NVIDIA Open Model License) | Chunk 0.08 / 0.16 / 0.56 / 1.12 s | Average WER 8.43 / 7.67 / 7.07 / 6.93 | Eight English sets (AMI, Earnings22, Gigaspeech, LibriSpeech clean and other, SPGI, TEDLIUM, VoxPopuli) |
| nvidia/nemotron-3.5-asr-streaming-0.6b (OpenMDW-1.1) | Chunk 80 / 160 / 320 / 560 / 1120 ms | With language ID given, 15-language average 10.38 / 10.00 / 9.49 / 9.12 / 8.84; with auto-detect 11.14 / 10.67 / 10.05 / 9.63 / 9.21 | FLEURS (CER for Japanese and Korean) |
| nvidia/parakeet_realtime_eou_120m-v1 (NVIDIA Open Model License) | Fixed 160 ms streaming | Average WER 9.30 | Same eight English sets |
| kyutai/stt-1b-en_fr (CC-BY-4.0) | Fixed 0.5 s text delay | WER published only as a chart | – |
| kyutai/stt-2.6b-en (CC-BY-4.0) | Fixed 2.5 s text delay | 6.4% average over eight short-form sets | Open ASR short-form sets |
| mistralai/Voxtral-Mini-4B-Realtime-2602 (Apache-2.0) | Delay 160 / 240 / 480 / 960 / 2400 ms | 13-language average 12.60 / 10.80 / 8.72 / 7.70 / 6.73 (offline Voxtral Mini Transcribe 2.0: 5.90) | FLEURS |
| UsefulSensors/moonshine-streaming tiny / small / medium (MIT) | Model size (34M / 123M / 245M) | Average WER 12.01 / 7.84 / 6.65 | Eight English sets |
| Qwen/Qwen3-ASR-1.7B and 0.6B (Apache-2.0) | Offline versus streaming mode | 1.7B: average 2.69 offline, 3.33 streaming; 0.6B: 3.48 offline, 4.40 streaming | LibriSpeech clean/other, FLEURS en, FLEURS zh |
| Trelis/streaming-transcription-1 (Apache-2.0) | Fixed 480 ms causal chunks, wait-k 1 (no other setting published) | AMI 8.15; Earnings22 11.04; FLEURS English 5.57, Hindi 14.42 | 100 paired clips per set, run by the vendor on 11 December 2026 |

- Nemotron English streaming, per set at 0.08 / 0.16 / 0.56 / 1.12 s: AMI 18.29 / 14.71 / 11.88 / 11.73; Earnings22 13.16 / 13.01 / 12.82 / 12.52; Gigaspeech 11.17 / 10.34 / 9.78 / 9.66; LibriSpeech clean 2.80 / 2.56 / 2.46 / 2.32; LibriSpeech other 6.01 / 5.57 / 5.07 / 4.84; SPGI 3.43 / 3.25 / 3.03 / 2.97; TEDLIUM 4.10 / 3.77 / 3.54 / 3.50; VoxPopuli 8.46 / 8.18 / 8.00 / 7.91. The chunk size is set at inference time through `att_context_size`, without retraining. The card dates the multilingual successor, Nemotron 3.5 ASR Streaming, to 4 June 2026 — [Source](https://huggingface.co/nvidia/nemotron-speech-streaming-en-0.6b)
- Nemotron 3.5 streaming (40 language-locales in one 600M model: 19 transcription-ready, 13 broad-coverage and 8 that need fine-tuning), per language at 80 / 160 / 320 / 560 / 1120 ms with language ID: English 9.43 / 8.88 / 8.27 / 7.99 / 7.91; Hindi 8.13 / 7.97 / 7.41 / 7.05 / 6.81; Spanish 4.87 → 4.11; German 9.81 → 8.31; French 10.97 → 9.03. With auto-detect, Hindi is 11.47 / 10.83 / 9.88 / 9.26 / 8.23 and English 9.72 / 9.34 / 8.84 / 8.80 / 8.84. The 13 "broad-coverage" locales average 25.86 → 22.13 — [Source](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b)
- Parakeet Realtime EOU 120M: per-set WER at 160 ms AMI 15.62, Earnings22 15.76, Gigaspeech 13.31, LibriSpeech clean 3.61, other 7.79, SPGI 3.79, Tedlium 5.48, VoxPopuli 9.07. It emits an `<EOU>` token; end-of-utterance latency is p50 160 ms, p90 280 ms, p95 320 ms, measured on TTS-generated DialogStudio audio with 3 s of silence appended. English only, no punctuation or capitalisation — [Source](https://huggingface.co/nvidia/parakeet_realtime_eou_120m-v1)
- Kyutai STT delays (0.5 s for the 1B English/French model with a semantic voice-activity detector, 2.5 s for the 2.6B English model) and weights licence CC-BY-4.0 — [Source](https://huggingface.co/kyutai/stt-1b-en_fr)
- Kyutai's "flush trick": when the voice-activity detector predicts end of speech, the server processes the already-sent audio at about 4× real time, so the wait is about 125 ms instead of the 500 ms model delay; the semantic VAD is available only in the Rust server — [Source](https://kyutai.org/stt)
- Kyutai STT 2.6B averages 6.4% WER over the eight short-form Open ASR sets — [Source](https://arxiv.org/abs/2509.08753)
- Kyutai's evaluation script records the 2.6B model's results on an H100 at batch size 32 (corpus WER): AMI 12.20, LibriSpeech other 4.33, LibriSpeech clean 1.69, Tedlium short 3.33, SPGISpeech 2.03, Gigaspeech 9.81, Earnings22 short 11.02; long-form Meanwhile 5.60, Tedlium long 2.97, Rev16 11.43, Earnings21 10.38 — [Source](https://github.com/kyutai-labs/delayed-streams-modeling/blob/main/scripts/stt_evaluate_on_dataset.py)
- Voxtral Mini 4B Realtime, FLEURS by delay (160 / 240 / 480 / 960 / 2400 ms): English 6.46 / 5.91 / 4.90 / 4.34 / 4.05; Hindi 15.28 / 14.26 / 12.88 / 11.82 / 10.73 (offline Voxtral Mini Transcribe 2.0: English 3.32, Hindi 10.33). At 480 ms: CHiME-4 10.50, GigaSpeech 7.35, AMI IHM 15.05, SwitchBoard 11.65, CHiME-4 SP 12.41, SPGISpeech 1.73; long-form Meanwhile 5.05, Earnings-21 10.23, Earnings-22 12.30, TEDLIUM 3.17 — [Source](https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602)
- Moonshine streaming, per set (tiny / small / medium): AMI 19.03 / 12.54 / 10.68; Earnings-22 20.27 / 13.53 / 11.90; GigaSpeech 13.90 / 10.41 / 9.46; LibriSpeech clean 4.49 / 2.49 / 2.08; other 12.09 / 6.78 / 5.00; SPGISpeech 6.16 / 3.19 / 2.58; TED-LIUM 6.12 / 3.77 / 2.99; VoxPopuli 14.02 / 9.98 / 8.54 — [Source](https://huggingface.co/UsefulSensors/moonshine-streaming-medium)
- Moonshine's published response latency (vendor): Medium Streaming 59 ms on a MacBook Pro, 269 ms on Linux x86, 802 ms on a Raspberry Pi 5; Small Streaming 38 / 165 / 527 ms; Tiny Streaming 18 / 69 / 237 ms; against Whisper Large v3 11,286 ms / 16,919 ms / not available, Whisper Small 1,940 / 3,425 / 10,397 ms and Whisper Tiny 277 / 1,141 / 5,863 ms — [Source](https://moonshine-voice.readthedocs.io/en/stable/moonshine-vs-whisper/)
- Qwen3-ASR streaming versus offline, per set (LibriSpeech clean | other, FLEURS en, FLEURS zh): 1.7B offline 1.63 | 3.38, 3.35, 2.41 and streaming 1.95 | 4.51, 4.02, 2.84; 0.6B offline 2.11 | 4.55, 4.39, 2.88 and streaming 2.54 | 6.27, 5.38, 3.40 — [Source](https://huggingface.co/Qwen/Qwen3-ASR-1.7B)
- Trelis streaming-transcription-1 against three streaming systems, on identical clips with the vendor's normaliser (Trelis at 480 ms / ElevenLabs scribe_v3_live / Google gemini-transcribe-live-1 / Voxtral-Mini-4B-Realtime at 480 ms delay): AMI 8.15 / 6.51 / 11.05 / 10.37; Earnings22 11.04 / 9.65 / 9.42 / 10.78; AMI far-field 24.45 / 20.18 / 46.06 / 44.64; background-speaker interference (62 clips) 9.77 / 37.93 / 9.34 / 12.21; accented technical English (50 clips) 36.84 / 17.29 / 25.81 / 50.88; mean of eight non-clean slices 24.02 / 20.30 / 25.68 / 33.55. FLEURS, 100 clips per language: English 5.57 / 3.14 / 2.86 / 12.59; Spanish 5.05 / 2.40 / 2.20 / 2.72; Italian 8.42 / 2.10 / 1.77 / 3.63; Portuguese 9.24 / 4.18 / 3.32 / 5.39; French 10.31 / 4.48 / 4.52 / 8.38; German 11.25 / 3.32 / 4.08 / 5.06; Hindi 14.42 / 6.99 / 6.28 / 22.01; Dutch 16.03 / 4.18 / 3.96 / 8.98 — [Source](https://huggingface.co/Trelis/streaming-transcription-1)
- The same card against Nemotron 3.5 streaming on identical clips (Trelis at 480 ms | Nemotron at 320 ms | Nemotron at 560 ms): AMI 8.18 | 11.30 | 11.11; Earnings22 10.98 | 13.69 | 13.41; AMI far-field 23.79 | 29.28 | 29.03; background speaker 10.20 | 20.40 | 19.40; FLEURS English (647 clips) 7.00 | 8.54 | 8.15; Spanish 5.23 | 6.57 | 6.69; French 10.17 | 12.11 | 12.06; German 11.41 | 10.61 | 10.08. The Hindi rows are in section 6 — [Source](https://huggingface.co/Trelis/streaming-transcription-1)
- Conflict: Trelis's figures for Voxtral Mini 4B Realtime on FLEURS at a 480 ms delay (English 12.59, Hindi 22.01, on 100 clips) are far above Mistral's own figures at the same delay (4.90 and 12.88, above). The Trelis card does not explain the difference — [Source](https://huggingface.co/Trelis/streaming-transcription-1) and [Source](https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602)
- NVIDIA's NIM documentation gives WER for its Riva streaming profiles at three operating points (best latency / best throughput / offline): Parakeet 1.1B CTC English 6.34 / 4.74 / 4.09 on LibriSpeech test-other and 10.45 / 8.80 / 7.96 on Common Voice 7.1; Parakeet 1.1B RNNT multilingual 7.19 / 5.26 / 3.83 on Spanish MLS, 11.41 / 9.10 / 6.36 on French MLS and 11.29 / 9.16 / 7.09 on German MLS — [Source](https://docs.nvidia.com/nim/speech/latest/reference/performances/asr/performance.html)
- Open-weight rows on the Hugging Face English track that are named as streaming models (scored offline, average of nine sets, with rank of 91 and the track's RTFx): nvidia/nemotron-speech-streaming-en-0.6b 7.47 (71st, 1,115.95); Trelis/streaming-transcription-1 9.26 (84th, 721.3); voxnexusai/VoxNexus-ASR-en-24M-v1-streaming 9.41 (85th, 167.98; a 0.02B model under the "VoxNexus ASR Community License 1.0"); mistralai/Voxtral-Mini-4B-Realtime-2602 9.72 (88th, 103.48); nvidia/nemotron-3.5-asr-streaming-0.6b 11.09 (89th, 1,353.11) — [Source](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard)

#### Whisper made to stream, and Zipformer

- Whisper-Streaming (LocalAgreement policy on Whisper large-v2): 7.9% WER offline on the ESIC English set; 8.5% at 3.27 s average latency with a 0.5 s minimum chunk, and 8.1% at 3.62 s with a 1.0 s chunk — [Source](https://arxiv.org/abs/2307.14743)
- Simul-Whisper reports an average absolute WER degradation of 1.46% at a 1 s chunk size — [Source](https://www.isca-archive.org/interspeech_2024/wang24ea_interspeech.pdf)
- An Interspeech 2026 comparison of streaming policies reports SimulStreaming on Whisper at 14.92% WER on Earnings22 (latency 1.01 s), 4.11% on TED-LIUM and 10.26% on VoxPopuli, against Parakeet TDT v3 with LocalAgreement at 12.07% (1.32 s), 3.85% and 7.15% — [Source](https://www.isca-archive.org/interspeech_2026/masmolla26_interspeech.pdf)
- A 2026 on-device streaming study (CPU: AMD EPYC 7V12 pinned to 32 cores; GPU: H100) finds Nemotron 0.6B the best streaming model it tested: 7.28% average streaming WER at 0.56 s delay with a batch-to-streaming factor of 1.03, while Qwen3-ASR-1.7B degrades by a factor of 1.77 in chunked mode and runs below real time on CPU (RTFx 0.49), and Parakeet TDT and Canary degrade by 1.74 or more — [Source](https://arxiv.org/html/2604.14493v2)
- Streaming Zipformer (icefall, 66.1M parameters, LibriSpeech-trained), greedy chunk-wise decoding: test-clean / test-other 3.06 / 7.79 at 320 ms chunks and 2.84 / 7.16 at 640 ms — [Source](https://github.com/k2-fsa/icefall/blob/master/egs/librispeech/ASR/RESULTS.md)
- Streaming Zipformer trained on LibriSpeech plus GigaSpeech: 2.47 / 6.13 at 320 ms and 2.33 / 5.76 at 640 ms — [Source](https://github.com/k2-fsa/icefall/pull/984)
- Streaming Zipformer large (150M, multi-dataset English): LibriSpeech 3.26 / 7.51, GigaSpeech 11.77, Common Voice English 17.53 — [Source](https://pkufool.github.io/zipformer/en/models)

#### Artificial Analysis streaming board (v2.2), all 49 rows

Final WER uses the same three sets as AA-WER; "time to final" and "time to first partial" are seconds as printed by the site. Five rows are open-weight (rows labelled NVIDIA "Nemotron 3 ASR" at four chunk sizes, plus a Together AI deployment). Source for every row: [Source](https://artificialanalysis.ai/speech-to-text).

- Identity conflict: the site displays these rows as "Nemotron 3 ASR", which is NVIDIA's name for the English model `nvidia/nemotron-speech-streaming-en-0.6b`, but the model record in the page's data is named `NVIDIA-Nemotron-3.5-ASR-Streaming-Multilingual-0.6b` (family "NVIDIA Nemotron ASR Streaming"). The page does not say which checkpoint was run, so these rows cannot be assigned to one repository with certainty — [Source](https://artificialanalysis.ai/speech-to-text) and [Source](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b)

| # | Model | Host | Weights | Final WER % | AgentTalk % | VoxPopuli % | Earnings22 % | First-partial WER % | Time to final (s) | Time to first partial (s) | USD / 1,000 min |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Qwen Audio 3.1 ASR Flash Message Streaming | Alibaba Cloud | proprietary | 1.87 | 1.61 | 1.73 | 2.53 | 7.28 | 0.793 | 0.211 | 0.71 |
| 2 | Zoom Scribe V2.1 Pro Live | Zoom | proprietary | 2.20 | 1.57 | 1.54 | 4.13 | 4.91 | 0.660 | 0.553 | 6.67 |
| 3 | MAI-Transcribe-2-Streaming | Microsoft AI | proprietary | 2.33 | 2.01 | 1.55 | 3.75 | 2.33 | 0.128 | 0.122 | 9.00 |
| 4 | Gemini Transcribe Live 1 | Google | proprietary | 2.43 | 1.52 | 1.50 | 5.20 | 3.28 | 0.330 | 0.224 | 6.40 |
| 5 | Grok Voice Transcribe 2.0 (Streaming) | SpaceXAI | proprietary | 2.54 | 2.81 | 1.37 | 3.15 | 3.16 | 0.490 | 0.489 | 3.33 |
| 6 | ElevenLabs Scribe v3 Live | ElevenLabs | proprietary | 2.66 | 2.48 | 1.50 | 4.17 | 2.67 | 0.081 | 0.072 | 3.67 |
| 7 | Gemini 3.5 Transcribe Live | Google | proprietary | 2.68 | 1.81 | 1.58 | 5.51 | 3.33 | 0.351 | 0.282 | 9.00 |
| 8 | Rumble-2 Realtime, Reson8 | Reson8 | proprietary | 2.71 | 2.03 | 2.27 | 4.51 | 2.71 | 0.131 | 0.115 | 22.25 |
| 9 | Muse Voice Transcribe | Meta | proprietary | 2.90 | 2.48 | 2.37 | 4.27 | 3.41 | 0.163 | 0.127 | 3.00 |
| 10 | Cartesia Ink Preview (external endpoints) | Cartesia | proprietary | 2.91 | 2.51 | 1.95 | 4.65 | 3.88 | 0.105 | 0.089 | 4.00 |
| 11 | Cartesia Ink-2 (external endpoints) | Cartesia | proprietary | 2.93 | 2.50 | 1.95 | 4.75 | 3.98 | 0.136 | 0.117 | 10.20 |
| 12 | Cartesia Ink Preview (semantic endpoints) | Cartesia | proprietary | 2.99 | 2.54 | 1.98 | 4.90 | 4.70 | 0.427 | 0.214 | 4.00 |
| 13 | Resonant-1 Realtime, Reson8 | Reson8 | proprietary | 3.00 | 2.59 | 1.62 | 5.20 | 3.79 | 0.278 | 0.244 | 22.33 |
| 14 | AssemblyAI-STT-3.7-Realtime-Agent | AssemblyAI | proprietary | 3.03 | 2.10 | 1.91 | 6.02 | 3.13 | 0.101 | 0.100 | 7.50 |
| 15 | Voxtral Mini Transcribe Realtime 3 960ms | Mistral | proprietary | 3.06 | 2.81 | 1.72 | 4.93 | 7.32 | 1.119 | 0.230 | 8.00 |
| 16 | Cartesia Ink-2 (semantic endpoints) | Cartesia | proprietary | 3.19 | 2.77 | 2.03 | 5.19 | 4.68 | 0.431 | 0.168 | 10.20 |
| 17 | ElevenLabs Scribe v2 Realtime | ElevenLabs | proprietary | 3.29 | 2.69 | 2.07 | 5.72 | 3.29 | 0.031 | 0.030 | 6.50 |
| 18 | Saaras v4 Realtime, Sarvam | Sarvam | proprietary | 3.31 | 2.74 | 1.77 | 5.99 | 11.92 | 0.422 | 0.206 | 5.22 |
| 19 | Voxtral Mini Transcribe Realtime 3 480ms | Mistral | proprietary | 3.32 | 3.18 | 2.04 | 4.90 | 5.66 | 0.755 | 0.270 | 8.00 |
| 20 | Universal-3.6 Pro Realtime - Min Latency | AssemblyAI | proprietary | 3.38 | 2.61 | 2.13 | 6.17 | 3.38 | 0.192 | 0.188 | 7.50 |
| 21 | Qwen3 ASR Flash Realtime | Alibaba Cloud | proprietary | 3.51 | 2.17 | 3.98 | 5.72 | 17.02 | 0.403 | 0.341 | 5.40 |
| 22 | Zoom Scribe Live | Zoom | proprietary | 3.55 | 2.71 | 3.44 | 5.35 | 3.55 | 0.205 | 0.205 | 4.17 |
| 23 | Universal-3.6 Pro Realtime - Max Accuracy | AssemblyAI | proprietary | 3.65 | 2.96 | 2.14 | 6.56 | 3.65 | 0.197 | 0.193 | 7.50 |
| 24 | Alebex STT | Alebex | proprietary | 3.79 | 3.32 | 2.10 | 6.41 | 4.13 | 0.742 | 0.566 | 1.43 |
| 25 | GPT Live Transcribe, OpenAI | OpenAI | proprietary | 3.85 | 2.73 | 2.52 | 7.42 | 6.25 | 0.812 | 0.256 | 17.00 |
| 26 | Inworld Realtime STT 1 | Inworld | proprietary | 3.90 | 3.29 | 2.91 | 6.13 | 3.90 | 0.071 | 0.068 | 2.50 |
| 27 | Deepgram Nova-3 Realtime | Deepgram | proprietary | 4.19 | 3.96 | 2.81 | 6.05 | 4.20 | 0.069 | 0.064 | 7.70 |
| 28 | Speechmatics Agent STT Linden 1 | Speechmatics | proprietary | 4.23 | 3.25 | 2.88 | 7.53 | 4.38 | 0.157 | 0.128 | 5.00 |
| 29 | Soniox v6 Real-Time | Soniox | proprietary | 4.35 | 3.37 | 3.88 | 6.79 | 5.43 | 0.080 | 0.061 | 2.00 |
| 30 | Yoob ASR Turbo v1 Streaming | Yoob | proprietary | 4.40 | 4.51 | 2.70 | 5.88 | 4.60 | 0.361 | 0.292 | 1.67 |
| 31 | Modulate STT Streaming English | Modulate | proprietary | 4.51 | 3.66 | 3.80 | 6.89 | 4.50 | 0.621 | 0.434 | 0.83 |
| 32 | OpenAI GPT Realtime Whisper | OpenAI | proprietary | 4.68 | 3.61 | 2.80 | 8.70 | 7.15 | 0.584 | 0.178 | 17.00 |
| 33 | Smallest Pulse realtime | Smallest.ai | proprietary | 4.80 | 4.15 | 4.61 | 6.29 | 4.87 | 0.132 | 0.122 | 4.00 |
| 34 | Chirp 3 Streaming, Google | Google | proprietary | 4.86 | 4.28 | 2.20 | 8.69 | 5.05 | 1.308 | 1.204 | 16.00 |
| 35 | Amazon Transcribe Streaming | Amazon Bedrock | proprietary | 4.96 | 3.87 | 4.34 | 7.75 | 4.95 | 0.488 | 0.230 | 10.00 |
| 36 | Nemotron 3 ASR 1120ms | NVIDIA | open weights | 5.22 | 4.86 | 2.56 | 8.61 | 5.22 | 0.418 | 0.362 | 0.00 |
| 37 | Azure STT Real-time Transcription | Microsoft Azure | proprietary | 5.25 | 4.87 | 2.65 | 8.60 | 5.89 | 0.625 | 0.215 | 16.67 |
| 38 | Deepgram Flux | Deepgram | proprietary | 5.72 | 5.03 | 3.55 | 9.27 | 5.72 | 0.045 | 0.044 | 7.70 |
| 39 | Nemotron 3 ASR 560ms | NVIDIA | open weights | 5.78 | 5.49 | 2.80 | 9.34 | 5.78 | 0.252 | 0.215 | 0.00 |
| 40 | StepAudio 2.5 ASR Stream, StepFun | StepFun | proprietary | 6.08 | 3.91 | 2.97 | 13.55 | 6.18 | 0.285 | 0.180 | 3.00 |
| 41 | Nemotron 3 ASR 80ms, Together AI | Together AI | open weights | 7.05 | 6.86 | 4.29 | 10.20 | 7.06 | 0.070 | 0.062 | 0.00 |
| 42 | Gradium STT Realtime | Gradium | proprietary | 7.34 | 7.31 | 3.93 | 10.81 | 10.32 | 0.300 | 0.142 | 13.00 |
| 43 | Nemotron 3 ASR 160ms | NVIDIA | open weights | 7.48 | 7.92 | 3.50 | 10.59 | 7.49 | 0.098 | 0.073 | 0.00 |
| 44 | Gladia Solaria 1 Realtime | Gladia | proprietary | 7.82 | 8.17 | 2.85 | 12.09 | 9.14 | 1.523 | 0.431 | 12.65 |
| 45 | Speechmatics Realtime Enhanced | Speechmatics | proprietary | 8.05 | 6.01 | 9.20 | 10.96 | 8.33 | 0.317 | 0.201 | 13.33 |
| 46 | Conv 2.0 Streaming | Lokutor | proprietary | 8.05 | 8.20 | 4.66 | 11.15 | 8.69 | 0.564 | 0.422 | 1.40 |
| 47 | Nemotron 3 ASR 80ms | NVIDIA | open weights | 8.32 | 8.71 | 4.16 | 11.71 | 8.36 | 0.073 | 0.041 | 0.00 |
| 48 | RevAI Streaming | Rev AI | proprietary | 10.12 | 8.90 | 8.92 | 13.76 | 11.86 | 0.753 | 0.180 | 3.33 |
| 49 | Rhythm Realtime | Sprag | proprietary | 13.97 | 17.59 | 3.19 | 17.53 | 15.98 | 0.077 | 0.076 | 5.00 |

#### Bluejay MISTT streaming rows for open-weight models (58 streaming systems in total; full table in section 3)

| System | English WER | TTFS p50 / p95 (ms) | TTFT p50 (ms) | Partial stability (lower is steadier) | Robust subset: clean → light / moderate / severe / crosstalk |
|---|---|---|---|---|---|
| Nemotron 3 ASR Streaming 80 ms (Together) – open weights | 6.73 | 127.6 / 152.1 | 590.3 | 0.0355 | 4.37 → 4.97 / 14.50 / 16.15 / 19.03 |
| Nemotron 3 ASR Streaming 160 ms – open weights | 6.94 | 184.8 / 198.3 | 716.9 | 0.0334 | 4.97 → 6.05 / 13.02 / 16.03 / 18.43 |
| Voxtral Mini Realtime 2602 (hosted) – open weights | 7.56 | 400.9 / 581.1 | 1080.3 | 0.0364 | 7.33 → 8.69 / 16.63 / 18.19 / 19.15 |
| MAI-Transcribe-2 Streaming – reference | 3.43 | 102.2 / 225.7 | 302.4 | 0.3065 | 2.09 → 2.64 / 4.20 / 4.60 / 7.62 |
| AssemblyAI-STT-3.7-Realtime-Agent – reference | 3.97 | 101.3 / 226.6 | 213.4 | 0.1542 | 2.36 → 2.48 / 4.17 / 4.97 / 5.05 |
| Cartesia Ink-2 – reference | 4.02 | 72.5 / 97.2 | 1114.9 | 0.0620 | 2.68 → 3.36 / 7.61 / 8.41 / 9.98 |

- Rows above — [Source](https://research.getbluejay.ai/benchmarks/mistt/leaderboard); metric definitions (TTFS from a forced end of speech to the final transcript, TTFT to the first partial) — [Source](https://research.getbluejay.ai/benchmarks/mistt/methodology)

#### Real-STT Bench, streaming track (unscripted multi-party calls), all 25 rows

Audio is sent in 20 ms chunks; the end of speech is taken from Silero VAD and the stream is force-finalised. Source for every row: [Source](https://peoplemakethings.com/real-talk); method — [Source](https://peoplemakethings.com/real-talk/methodology).

| Rank | Model | Lab | Weights | Word error rate | ± 95% range | Artificial Analysis WER | Real-STT / AA | Price / 1,000 min (USD) | Time to final (s) |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|
| 1 | MAI-Transcribe-2 Streaming | Microsoft | API | 28.2% | ±4.5 | 2.5% | 11× | $9.00 | 0.21 s |
| 2 | GPT-Transcribe Realtime | OpenAI | API | 28.8% | ±4.6 | n/a | n/a | $4.50 | 1.00 s |
| 3 | Muse Voice Transcribe 1.0 Live | Meta | API | 28.9% | ±4.6 | 3.1% | 9× | $3.00 | 0.21 s |
| 4 | Resonant-1 Realtime | Reson8 | API | 29.6% | ±4.6 | 3.2% | 9× | $10.02 | 0.08 s |
| 5 | Rumble-2 Realtime | Reson8 | API | 30.3% | ±4.6 | 2.9% | 10× | $4.38 | 0.05 s |
| 6 | Speechmatics Enhanced RT | Speechmatics | API | 30.6% | ±4.6 | n/a | n/a | $13.33 | 0.14 s |
| 7 | Speechmatics Linden 1 | Speechmatics | API | 31.9% | ±4.7 | 4.4% | 7× | $5.00 | 0.14 s |
| 8 | Soniox v6 Real-Time | Soniox | API | 32.5% | ±4.7 | n/a | n/a | $2.00 | 0.17 s |
| 9 | Zoom Scribe en Live | Zoom | API | 33.8% | ±4.8 | n/a | n/a | $4.17 | 0.65 s |
| 10 | Scribe v2 Realtime | ElevenLabs | API | 34.2% | ±4.8 | 3.6% | 9× | $3.67 | 0.18 s |
| 11 | Cartesia Ink-2 | Cartesia | API | 34.4% | ±4.8 | 3.2% | 11× | $9.00 | 0.10 s |
| 12 | Pulse Realtime | Smallest | API | 35.5% | ±4.8 | 5.0% | 7× | $4.00 | 0.19 s |
| 13 | STT-3.7 Realtime | AssemblyAI | API | 35.6% | ±4.8 | n/a | n/a | $5.00 | 0.07 s |
| 14 | GPT-4o Mini Transcribe Realtime | OpenAI | API | 36.0% | ±4.8 | n/a | n/a | $3.00 | 0.89 s |
| 15 | Nova-3 Realtime | Deepgram | API | 36.5% | ±4.9 | 6.6% | 6× | $4.80 | 0.16 s |
| 16 | Universal-3.6 Pro Realtime | AssemblyAI | API | 36.8% | ±4.9 | n/a | n/a | $7.50 | 0.11 s |
| 17 | Universal-3.5 Pro Realtime | AssemblyAI | API | 37.7% | ±4.9 | n/a | n/a | $7.50 | 0.09 s |
| 18 | Nemotron Speech Streaming 0.6B Live | NVIDIA | Open weights | 38.7% | ±4.9 | n/a | n/a | $1.00 | n/a |
| 19 | Grok Voice 2.0 Streaming | xAI | API | 41.0% | ±5.0 | 2.7% | 15× | $3.33 | 0.24 s |
| 20 | Chirp 3 Streaming | Google | API | 41.5% | ±5.0 | 4.8% | 9× | $16.00 | 1.49 s |
| 21 | Voxtral Mini Realtime 4B Live | Mistral | Open weights | 43.1% | ±5.0 | n/a | n/a | ~$6.00 | n/a |
| 22 | Nemotron 3.5 ASR Streaming Live | NVIDIA | Open weights | 43.6% | ±5.0 | n/a | n/a | $0.20 | n/a |
| 23 | Fish Transcribe Stream 1 | Fish Audio | API | 46.0% | ±5.0 | n/a | n/a | $6.00 | 0.33 s |
| 24 | Whisper-1 Realtime | OpenAI | API | 46.3% | ±5.0 | n/a | n/a | $6.00 | 1.85 s |
| 25 | ASR4All L Live | FUTO | Open weights | 62.4% | ±4.9 | n/a | n/a | ~$0.75 | n/a |

#### Other latency evidence for open models

- Coval (section 3): hosted Qwen3-ASR 1.7B finalises 37–49 ms after the shared end-of-speech anchor, but its first partial arrives late (TTFT 766 ms on Baseten, about 1,750 ms for the Nari Labs build) — [Source](https://benchmarks.coval.ai/stt)
- Pipecat (section 2): self-hosted Nemotron 3.0 ASR English TTFS 221 / 238 / 252 ms (P50 / P95 / P99) and Nemotron 3.5 multilingual 236 / 253 / 266 ms, VAD hangover excluded, no network leg — [Source](https://www.pipecat.ai/benchmarks/speech-to-text)
- NVIDIA's launch write-up for the English Nemotron model (5 January 2026): 560 concurrent streams on one H100 at 320 ms chunks against 180 for the buffered baseline; median time to final transcript 24 ms in a local Pipecat pipeline; on Modal with 127 concurrent clients in the 560 ms mode, median delay 182 ms — [Source](https://huggingface.co/blog/nvidia/nemotron-speech-asr-scaling-voice-agents)
- Picovoice word emission latency (vendor-run, CPU): Nemotron 3.5 ASR Streaming 450 ms; Moonshine Tiny / Small / Medium 780 / 650 / 640 ms; Whisper.cpp Streaming Tiny and Base 1,240 ms; Vosk Small 920 ms, Vosk Large 2,000 ms; Amazon Transcribe Streaming 290 ms; Azure Real-time 520 ms; Google Streaming 830 ms; Picovoice Cheetah 560 ms — [Source](https://github.com/Picovoice/speech-to-text-benchmark)
- A phone-CPU A/B test (hobby project, Pixel 7, sherpa-onnx 1.13.6, 4 decode threads, 20 ms feed, one pass per cell): Nemotron English at 160 ms chunks versus a streaming Zipformer gives WER 1.4 / 2.6 / 1.7% against 2.0 / 4.5 / 2.8% (quiet / TV babble / kitchen noise), median partial latency 707 against 956 ms, 1.21 against 1.29 revisions per word, 99.4% against 99.0% of words seen in partials, and 11.9% against 38.8% WER on four accented conversational clips (67 words), at RTF 0.68–0.76 against 0.19–0.20 and 903 MB against 291 MB peak memory — [Source](https://github.com/chezgoulet/hermes-vox/blob/main/docs/STT-AB.md)
- A laptop-CPU test (blog, tested 27 November 2026; Intel Core i5-8250U, 4 cores, no GPU; one-minute simulated 8 kHz phone calls with eight short English and Hindi questions each): Nemotron 3.5 Streaming 0.6B as int8 ONNX in sherpa-onnx with 560 ms chunks returned the final transcript 0.37 s after speech ended with an early flush at 128 ms of silence (0.45–0.5 s with a 300 ms endpoint), 100% word match in English and Hindi, about 0.7 GB memory; faster-whisper small int8 took 2.2–2.5 s in English and 3.1 s in Hindi with 69% Hindi word match; faster-whisper large-v3-turbo int8 took 12.8 s in Hindi; Deepgram nova-3 (cloud) 0.6–0.7 s — [Source](https://agentropic.ai/blog/local-models/nemotron-3-5-asr-streaming-0-6b/)
- Argmax OpenBench's interim and confirmed latency for on-device Parakeet and Whisper builds is in section 3 — [Source](https://github.com/argmaxinc/OpenBench/blob/main/BENCHMARKS.md)

### Inferences

- The model's algorithmic delay sets the floor for time to final only if the pipeline waits for it. Kyutai's flush trick, NVIDIA's cache-aware chunks and the early-flush result on a laptop CPU all show the practical end-of-turn cost can be about 100–400 ms regardless of whether the nominal delay is 80 ms or 560 ms, because the server can process the tail faster than real time once end of speech is known. For a cascaded agent, time to final after the turn detector fires matters more than the chunk size.
- On every independent streaming board the open streaming models sit in the bottom third on accuracy (Artificial Analysis: 5.22–8.32% against 1.87–3% for the leaders; MISTT: 6.73–7.56% against 3.3–4%; Real-STT: 38.7–43.6% against 28.2%), while being first-class on finalisation latency (70–190 ms at 80–160 ms chunks). The trade is explicit on Artificial Analysis: the same Nemotron model is 8.32% at 80 ms and 5.22% at 1,120 ms.
- Partial-transcript stability is close to unmeasured. MISTT is the only independent board with a stability metric, and there the open transducer models are among the steadiest systems (0.033–0.036, against 0.06–0.31 for the higher-ranked API systems in the table above), which fits an append-only decoder; the phone test's revisions-per-word figure is the only other number found.
- Hosted Qwen3-ASR's profile (very fast final, slow first partial) indicates those deployments run segment-level decoding behind a VAD, not incremental streaming. That is workable for a turn-based agent, but partials for barge-in or live captions would need the model's own streaming mode, which costs 0.6–0.9 WER points on Qwen's card.
- Whisper has no competitive low-latency mode: LocalAgreement and simultaneous-policy wrappers reach roughly offline accuracy only at 1–3.6 s latency.

### Gaps

- No independent benchmark measures WER as a function of chunk size or delay for Kyutai STT, Moonshine v2 streaming, Voxtral Realtime (self-hosted) or sherpa-onnx Zipformer; all such curves are vendor-reported, and Kyutai's 1B model has no numeric WER in text form (chart only).
- No independent streaming row exists for Kyutai STT or Moonshine on Artificial Analysis, MISTT, Coval or Pipecat.
- End-of-utterance latency is published only for Parakeet Realtime EOU (on synthetic audio); no comparable figure was found for Kyutai's semantic VAD.
- The Artificial Analysis "first-partial WER" definition was not captured, so that column is reproduced without interpretation.
- Which Nemotron checkpoint (English or multilingual 3.5) Artificial Analysis and MISTT ran under the label "Nemotron 3 ASR" is not established.
- Trelis streaming-transcription-1 and the small VoxNexus streaming model have no row on any independent streaming board; the VoxNexus model card could not be read (the repository requires sign-in), so its latency settings are unknown.
- The CPU tests cited (Pixel 7 A/B and laptop blog) use a handful of clips; they indicate direction, not benchmark-grade WER.

## 5. Robustness benchmarks: noise and far field, telephony and conversational speech, accents, entities and numbers, hallucination on non-speech

### Takeaway

Robustness reorders the open models more than clean-speech WER does: Cohere Transcribe 2.0 leads both far-field boards and is within a point of the best commercial system, while Whisper large-v3 collapses on real far-field recordings (45% against 7%) and Whisper large-v3 and turbo invent text on 58–87% of non-speech clips unless a VAD gates them. The streaming transducers are the weak point for a phone agent: under packet loss, noise and crosstalk the English Nemotron model's WER rises from 4.4–5.0% to 13–19%, and on entity-dense speech the multilingual streaming model completes only 5.8% of tasks against 31.3% for the best API.

### Cited Findings

#### Benchmark records

| Benchmark | Operator; independence | What and how | Snapshot | Open? |
|---|---|---|---|---|
| Far-Field ASR leaderboard (FFASR) | Treble Technologies (acoustic simulation software; no STT product); independent | WER of open Hub models on simulated and measured rooms, split by SNR band, near field, moving talkers; "FFAS" composite; RTFx on one L4 at batch 1 | Live Space, 25 Dec 2026 | Space code public; test audio private; anyone can submit a Hub model |
| Voice Arena Far-Field Bench | Voice Arena; independent | OI-WER on 1,526 real clips (2.5 h) recorded 1.5–1.9 m from the microphone with household noise at 0–6, 6–12 and 12–22 dB | Live, 25 Dec 2026 | Not established |
| Voice Arena Entity Bench | Voice Arena; independent | 677 entity-dense sentences × 7 English accents; task success rate (every entity in the sentence right), entity accuracy by type, WER | 23 Dec 2026 | Harness `VoiceArenaAI/Entity-eval` and dataset `VoiceArena/Entity_ASR_Dataset` public |
| Hush-Bench | Udgam Labs (sells its own ASR model, Shruti; vendor-run) | Share of non-speech clips (silence, noise, music, non-verbal sounds) on which a model outputs words; 1,000 clips, 950 scored, 659 without voice | Runs 23–24 Oct 2026, scored 8 Nov 2026 | Dataset CC0 |
| Bluejay MISTT robustness subset | Bluejay; independent | Same 100 English clips clean and under four telephony/noise degradations (section 3) | Oct–Dec 2026 | Public source clips |
| Coval condition sets | Coval; independent | Clipping, far-field, noise gaps, phone codec, accents (section 3) | Rolling 30 days | Apache-2.0 runner |
| Open ASR Leaderboard columns | Hugging Face | URGENT24 (noisy/enhanced speech), private conversational set, accent groups, VoiceCodeBench entities (section 1) | 23 Dec 2026 | Partly |

- FFASR design and scale — [Source](https://huggingface.co/spaces/treble-technologies/ffasr); paper — [Source](https://arxiv.org/abs/2609.38897)
- Voice Arena far-field set description — [Source](https://voicearena.com/far-field-bench); entity bench description and date — [Source](https://voicearena.com/entity-bench)
- Hush-Bench design, licence and run dates — [Source](https://huggingface.co/datasets/udgamlabs/hush-bench) and [Source](https://udgamlabs.com/blog/hush-bench)

#### Treble FFASR: all 70 open models

"†" marks rows run with a custom evaluator or decoding recipe; "Built on" is the leaderboard's own family grouping. Source for every row: [Source](https://huggingface.co/spaces/treble-technologies/ffasr).

| # | Model († = custom evaluator/recipe) | Built on | Avg WER | Near field | High SNR (>14 dB) | Mid SNR (8–12 dB) | Low SNR (<6 dB) | Measured office | Simulated office | Moving talker high | Moving mid | Moving low | FFAS | RTFx (L4, batch 1) | Params (B) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | CohereLabs/cohere-transcribe-2.0 † | (is the base) | 8.13 | 3.58 | 4.78 | 7.83 | 16.34 | 10.86 | 10.15 | 5.23 | 8.45 | 18.07 | 92.2 | 39.0 | 2.13 |
| 2 | Celmar97/auralis-asr-v1 † | CohereLabs/cohere-transcribe-2.0 | 9.10 | 3.73 | 5.33 | 8.91 | 18.43 | 12.06 | 11.12 | 5.78 | 9.99 | 20.17 | 91.2 | 36.8 | 2.13 |
| 3 | mortenfc/cohere-transcribe-2-nordic † | CohereLabs/cohere-transcribe-2.0 | 9.19 | 3.63 | 5.18 | 8.60 | 19.36 | 13.01 | 12.30 | 6.01 | 10.50 | 22.27 | 91.1 | 38.8 | 2.13 |
| 4 | ishiki-labs/ishiki-asr-1.0 † | – | 10.34 | 3.60 | 5.54 | 10.14 | 22.09 | 14.46 | 13.55 | 6.21 | 11.38 | 23.36 | 89.3 | 10.8 | 13.31 |
| 5 | oruk/oruk-fourier-2b † | Qwen/Qwen3-ASR-1.7B | 11.39 | 3.80 | 6.10 | 11.34 | 24.30 | 16.55 | 15.39 | 6.94 | 12.70 | 25.70 | 88.5 | 16.9 | 2.04 |
| 6 | rohansheth/tiro-qwen3-asr-1.7b-v2 † | Qwen/Qwen3-ASR-1.7B | 12.01 | 3.80 | 6.22 | 12.00 | 26.02 | 17.50 | 16.20 | 7.28 | 13.87 | 28.21 | 88.0 | 25.7 | 2.04 |
| 7 | Musci-research/Musci-ASR-qwen-1019-hf † | Qwen/Qwen3-ASR-1.7B | 12.81 | 3.85 | 6.52 | 13.24 | 27.62 | 18.75 | 17.62 | 7.85 | 14.79 | 29.40 | 87.2 | 26.9 | 2.04 |
| 8 | CohereLabs/cohere-transcribe-2.0-nano † | – | 12.95 | 4.03 | 7.25 | 12.87 | 27.64 | 18.63 | 18.93 | 8.23 | 15.30 | 30.30 | 87.3 | 72.1 | 0.44 |
| 9 | zhifeixie/Mega-ASR † | Qwen/Qwen3-ASR-1.7B | 13.37 | 3.88 | 7.20 | 14.03 | 28.39 | 19.77 | 18.84 | 8.53 | 15.28 | 30.61 | 86.5 | 19.7 | 2.06 |
| 10 | Qwen/Qwen3-ASR-1.7B † | (is the base) | 13.41 | 3.76 | 6.74 | 13.89 | 29.26 | 19.95 | 18.56 | 8.17 | 15.93 | 31.91 | 86.4 | 24.1 | 2.04 |
| 11 | netease-youdao/Confucius4-R2T2 † | Qwen/Qwen3-ASR-1.7B | 14.16 | 3.88 | 7.36 | 14.79 | 30.59 | 20.60 | 19.46 | 8.73 | 16.98 | 33.35 | 85.6 | 23.5 | 2.04 |
| 12 | TheStageAI/thewhisper-large-v3-turbo † | – | 14.32 | 4.20 | 8.08 | 14.59 | 30.41 | 19.94 | 19.15 | 9.06 | 17.12 | 32.10 | 85.8 | 142.9 | 0.81 |
| 13 | ibm-granite/granite-speech-5.0-2b † | – | 14.78 | 4.63 | 8.03 | 14.90 | 31.58 | 21.72 | 20.20 | 9.15 | 17.60 | 34.00 | 85.0 | 21.4 | 2.11 |
| 14 | CohereLabs/cohere-transcribe-03-2026 † | – | 15.03 | 4.28 | 7.79 | 15.25 | 32.79 | 21.43 | 20.18 | 8.81 | 17.02 | 33.91 | 84.8 | 62.9 | 2.05 |
| 15 | ibm-granite/granite-speech-4.1-2b-nar † | – | 15.16 | 4.07 | 8.22 | 16.41 | 31.95 | 23.12 | 22.09 | 9.09 | 18.42 | 33.32 | 84.9 | 195.4 | 2.25 |
| 16 | rohansheth/tiro-qwen3-asr-1.7b-ffasr-v1 † | Qwen/Qwen3-ASR-1.7B | 15.29 | 4.11 | 8.36 | 15.79 | 32.89 | 22.34 | 21.22 | 9.31 | 17.87 | 34.30 | 84.4 | 27.9 | 2.04 |
| 17 | ibm-granite/granite-speech-5.0-470m-turboctc-nc † | – | 15.76 | 4.36 | 9.10 | 16.69 | 32.89 | 23.11 | 22.18 | 10.27 | 18.65 | 33.43 | 84.3 | 509.4 | 0.47 |
| 18 | mortenfc/rumble-2-flash-farfield † | Qwen/Qwen3-ASR-0.6B | 15.78 | 4.22 | 8.46 | 16.67 | 33.75 | 23.62 | 22.38 | 10.01 | 19.79 | 36.94 | 84.0 | 43.1 | 0.51 |
| 19 | ibm-granite/granite-speech-5.0-470m-turboctc † | – | 15.89 | 4.34 | 9.25 | 17.03 | 32.93 | 23.56 | 22.44 | 10.29 | 19.81 | 35.00 | 84.2 | 516.5 | 0.47 |
| 20 | Reson8/Rumble-2-Flash † | Qwen/Qwen3-ASR-0.6B | 16.20 | 4.25 | 8.57 | 17.21 | 34.78 | 24.10 | 22.87 | 10.29 | 20.64 | 38.00 | 83.5 | 45.2 | 0.51 |
| 21 | ibm-granite/granite-speech-4.1-2b | – | 16.35 | 4.28 | 8.21 | 16.28 | 36.63 | 25.26 | 22.39 | 9.37 | 18.67 | 36.68 | 82.9 | 21.8 | 2.31 |
| 22 | salesforce-sovereign-intelligence/SOV-Transcribe-1 † | – | 16.42 | 3.60 | 7.73 | 16.44 | 37.92 | 23.14 | 21.43 | 8.62 | 19.65 | 38.02 | 82.4 | 15.8 | 25.89 |
| 23 | FluidVoice-Labs/fluid-speech-pro † | nvidia/parakeet-tdt-0.6b-v3 | 16.50 | 4.35 | 9.70 | 17.44 | 34.50 | 24.33 | 23.29 | 10.54 | 20.47 | 36.80 | 83.4 | 194.0 | 0.63 |
| 24 | Qwen/Qwen3-ASR-0.6B † | (is the base) | 16.97 | 4.37 | 9.59 | 18.24 | 35.68 | 25.20 | 24.14 | 11.32 | 21.16 | 38.42 | 82.6 | 25.4 | 0.78 |
| 25 | nvidia/parakeet-tdt-1.1b | – | 17.35 | 4.16 | 9.20 | 18.56 | 37.50 | 26.90 | 24.64 | 10.20 | 20.58 | 38.72 | 82.1 | 88.7 | 1.07 |
| 26 | nvidia/parakeet-tdt-0.6b-v2 | – | 17.52 | 4.26 | 10.10 | 18.94 | 36.77 | 26.39 | 25.11 | 10.87 | 21.28 | 38.45 | 82.2 | 161.3 | 0.62 |
| 27 | openai/whisper-large-v3 † | (is the base) | 18.02 | 3.87 | 8.98 | 18.76 | 40.49 | 25.30 | 24.36 | 10.04 | 21.75 | 42.39 | 80.7 | 18.2 | 1.54 |
| 28 | LelandHenry/Labrador-v0.1 † | Qwen/Qwen3-ASR-1.7B | 18.16 | 3.86 | 8.13 | 19.89 | 40.78 | 23.03 | 23.73 | 11.88 | 28.18 | 53.29 | 80.6 | 24.7 | 2.04 |
| 29 | nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B † | – | 18.23 | 3.81 | 8.86 | 18.43 | 41.84 | 26.42 | 24.87 | 9.78 | 20.73 | 42.16 | 80.2 | 19.6 | 31.98 |
| 30 | nvidia/parakeet-tdt-0.6b-v3 | (is the base) | 18.26 | 4.79 | 10.14 | 19.63 | 38.48 | 27.02 | 26.14 | 11.86 | 23.36 | 42.19 | 81.3 | 149.9 | 0.63 |
| 31 | AutoArk-AI/ARK-ASR-3B † | – | 19.13 | 4.34 | 9.66 | 21.25 | 41.27 | 27.25 | 27.80 | 12.24 | 22.30 | 48.55 | 79.7 | 23.4 | 3.09 |
| 32 | ibm-granite/granite-4.0-1b-speech | – | 19.24 | 4.51 | 10.91 | 20.79 | 40.74 | 30.74 | 27.86 | 12.62 | 27.78 | 45.37 | 79.8 | 22.2 | 2.31 |
| 33 | nvidia/canary-qwen-2.5b † | – | 19.54 | 4.89 | 9.87 | 20.76 | 42.65 | 30.81 | 28.87 | 11.45 | 24.22 | 44.61 | 75.3 | 1.6 | 2.56 |
| 34 | bosonai/higgs-audio-v3-stt † | – | 19.71 | 3.97 | 10.17 | 21.72 | 42.99 | 29.32 | 28.53 | 11.54 | 23.71 | 44.47 | 78.0 | 6.1 | 2.68 |
| 35 | HojoAI/Hojo-ASR-V1 † | – | 20.13 | 4.90 | 11.96 | 22.22 | 41.45 | 30.30 | 29.84 | 13.31 | 26.07 | 45.08 | 78.3 | 7.5 | 4.79 |
| 36 | FunAudioLLM/Fun-ASR-Nano-2512 † | – | 20.35 | 4.82 | 11.78 | 22.09 | 42.71 | 29.53 | 27.94 | 13.17 | 25.64 | 47.39 | 78.5 | 26.1 | 0.83 |
| 37 | BuzzASR/english | openai/whisper-large-v3 | 20.36 | 5.37 | 11.39 | 21.69 | 43.00 | 28.63 | 26.97 | 12.85 | 24.21 | 44.38 | 78.4 | 22.8 | 1.55 |
| 38 | LiquidAI/LFM3-Audio-2B † | – | 20.46 | 4.82 | 12.30 | 23.15 | 41.55 | 30.64 | 29.33 | 14.03 | 25.96 | 43.35 | 78.6 | 25.8 | 1.98 |
| 39 | bosonai/higgs-audio-v3-8b-stt-v2 † | – | 20.54 | 3.75 | 8.74 | 18.84 | 50.84 | 28.45 | 27.13 | 10.00 | 21.55 | 46.59 | 74.9 | 4.8 | 8.91 |
| 40 | FermionResearch/Phonon-2 † | nvidia/parakeet-tdt-0.6b-v3 | 21.06 | 5.45 | 13.58 | 23.49 | 41.72 | 30.41 | 29.86 | 15.13 | 27.31 | 43.77 | 78.4 | 107.9 | 0.63 |
| 41 | mistralai/Voxtral-Mini-3B-2507 † | – | 21.58 | 4.07 | 10.62 | 22.94 | 48.68 | 31.08 | 28.51 | 12.25 | 25.98 | 52.42 | 75.8 | 18.0 | 4.27 |
| 42 | nvidia/canary-1b-v2 † | – | 21.62 | 4.47 | 10.42 | 22.65 | 48.93 | 31.23 | 30.45 | 12.11 | 25.25 | 48.36 | 76.0 | 46.5 | 0.96 |
| 43 | frankyoujian/EdgeASR † | – | 21.68 | 5.37 | 13.37 | 24.64 | 43.33 | 31.97 | 30.52 | 14.80 | 27.32 | 44.22 | 77.5 | 135.7 | 0.07 |
| 44 | kienpt0901/ffasr-bd6-rank32-beam-adapter † | openai/whisper-large-v3 | 23.09 | 4.32 | 12.63 | 26.05 | 49.34 | 35.70 | 34.05 | 14.37 | 29.21 | 50.60 | 74.7 | 59.7 | 0.60 |
| 45 | banhchungtuongot/ffasr-base-beam4-decode † | openai/whisper-large-v3 | 23.25 | 4.20 | 12.84 | 26.37 | 49.60 | 35.98 | 34.32 | 14.55 | 29.54 | 50.94 | 74.5 | 65.7 | 0.59 |
| 46 | nvidia/canary-1b-flash † | – | 24.00 | 4.27 | 11.92 | 26.85 | 52.96 | 45.06 | 42.67 | 12.12 | 28.69 | 54.64 | 72.8 | 61.9 | 0.88 |
| 47 | kienpt0901/ffasr-bd6-rank32-adapter-weights † | openai/whisper-large-v3 | 24.02 | 4.40 | 13.17 | 27.49 | 51.03 | 36.93 | 35.61 | 15.05 | 30.51 | 52.07 | 73.5 | 76.4 | 0.60 |
| 48 | banhchungtuongot/ffasr-pilot-x-adapter-weights † | openai/whisper-large-v3 | 24.09 | 4.35 | 13.24 | 27.58 | 51.19 | 37.19 | 35.79 | 15.04 | 30.56 | 52.40 | 73.4 | 75.4 | 0.60 |
| 49 | nvidia/parakeet-ctc-1.1b | – | 24.55 | 5.39 | 15.06 | 28.10 | 49.64 | 36.46 | 35.31 | 16.79 | 32.32 | 53.42 | 73.6 | 113.9 | 1.06 |
| 50 | FunAudioLLM/SenseVoiceSmall † | – | 25.44 | 6.81 | 17.49 | 28.91 | 48.53 | 35.62 | 34.33 | 19.37 | 31.95 | 50.64 | 73.3 | 125.8 | 0.23 |
| 51 | efficient-speech/lite-whisper-large-v3-turbo-acc | openai/whisper-large-v3 | 26.04 | 4.33 | 13.33 | 29.48 | 57.03 | 37.12 | 39.60 | 15.20 | 30.97 | 60.03 | 69.8 | 88.5 | 0.59 |
| 52 | espnet/owsm_ctc_v4_1B † | – | 28.02 | 8.33 | 19.68 | 32.51 | 51.56 | 42.33 | 41.01 | 20.72 | 35.21 | 52.19 | 70.5 | 122.9 | 1.01 |
| 53 | Edge0/Audio8-ASR-0.1B † | – | 28.96 | 6.31 | 18.49 | 34.67 | 56.39 | 41.24 | 41.65 | 21.03 | 36.87 | 58.08 | 67.9 | 64.1 | 0.32 |
| 54 | qualcomm/FunASR-Conformer-EN † | – | 29.43 | 7.71 | 21.79 | 35.13 | 53.08 | 44.79 | 43.62 | 24.51 | 39.18 | 55.37 | 68.8 | 130.7 | 0.17 |
| 55 | futo-org/asr4all-l † | – | 29.80 | 8.12 | 22.35 | 36.33 | 52.41 | 44.69 | 43.65 | 23.93 | 38.46 | 53.44 | 68.7 | 1155.6 | 0.10 |
| 56 | futo-org/asr4all-l-plus † | – | 29.80 | 8.12 | 22.35 | 36.33 | 52.41 | 44.69 | 43.65 | 23.93 | 38.46 | 53.44 | 68.7 | 1150.4 | 0.10 |
| 57 | speechbrain/asr-conformer-loquacious | – | 30.29 | 8.43 | 19.83 | 35.67 | 57.24 | 47.98 | 47.03 | 21.76 | 39.93 | 58.18 | 66.1 | 6.9 | 0.48 |
| 58 | mistralai/Voxtral-Mini-4B-Realtime-2602 † | – | 30.65 | 4.75 | 18.83 | 36.66 | 62.37 | 47.27 | 45.32 | 20.78 | 41.86 | 64.70 | 60.6 | 1.2 | 4.43 |
| 59 | GilgameshWind/X-ASR-zh-en † | – | 31.50 | 15.33 | 20.06 | 34.98 | 55.64 | 42.55 | 41.95 | 20.87 | 37.46 | 57.80 | 66.6 | 15.2 | 0.15 |
| 60 | abr-ai/niagara-84m-batch.en † | – | 35.22 | 9.73 | 27.09 | 42.69 | 61.39 | 51.25 | 50.38 | 28.99 | 46.68 | 62.51 | 61.5 | 149.6 | 0.08 |
| 61 | nvidia/stt_en_conformer_ctc_large † | – | 35.90 | 8.19 | 23.87 | 44.50 | 67.05 | 53.88 | 52.55 | 26.61 | 49.44 | 68.92 | 58.1 | 215.5 | 0.12 |
| 62 | efficient-speech/lite-whisper-large-v3-turbo | openai/whisper-large-v3 | 36.58 | 4.67 | 18.97 | 43.10 | 79.56 | 58.40 | 58.70 | 21.70 | 44.16 | 79.19 | 47.7 | 92.6 | 0.55 |
| 63 | futo-org/asr4all-s † | – | 42.25 | 13.40 | 36.43 | 52.27 | 66.91 | 60.74 | 59.25 | 37.67 | 54.54 | 67.32 | 53.9 | 1498.5 | 0.03 |
| 64 | nvidia/stt_en_fastconformer_hybrid_large_streaming_multi † | – | 47.23 | 8.47 | 35.46 | 63.34 | 81.66 | 72.63 | 72.24 | 38.16 | 68.11 | 83.29 | 39.7 | 199.2 | 0.11 |
| 65 | UsefulSensors/moonshine-streaming-small | – | 50.25 | 6.14 | 34.09 | 61.20 | 99.56 | 82.04 | 83.29 | 32.97 | 64.10 | 97.77 | 1.9 | 35.2 | 0.14 |
| 66 | google/gemma-4-12B-it † | – | 56.16 | 6.71 | 29.54 | 68.04 | 120.33 | 87.30 | 78.54 | 32.16 | 68.93 | 140.99 | 0.4 | 1.5 | 11.96 |
| 67 | openai/whisper-base † | – | 57.52 | 8.80 | 34.75 | 69.46 | 117.05 | 84.90 | 72.21 | 37.71 | 80.66 | 99.65 | 0.4 | 16.3 | 0.07 |
| 68 | speechbrain/asr-wav2vec2-librispeech † | – | 58.20 | 11.97 | 49.38 | 78.81 | 92.65 | 92.85 | 90.73 | 54.18 | 83.03 | 94.81 | 20.5 | 287.2 | 0.32 |
| 69 | microsoft/VibeVoice-ASR † | – | 58.41 | 5.45 | 31.69 | 79.50 | 117.00 | 102.42 | 93.89 | 33.90 | 70.30 | 113.03 | 0.4 | 8.6 | 8.67 |
| 70 | openai/whisper-tiny † | – | 72.32 | 11.31 | 52.94 | 87.58 | 137.45 | 105.09 | 103.58 | 51.16 | 86.71 | 133.62 | 0.4 | 28.2 | 0.04 |

#### Voice Arena Far-Field Bench: all 50 systems

Source for every row: [Source](https://voicearena.com/far-field-bench).

| # | System | Provider | open_source flag | Streaming API | OI-WER avg | Hard (0–6 dB) | Medium (6–12 dB) | Easy (12–22 dB) | Normalised WER avg |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Scribe v2.1 Pro | Zoom | false | no | 6.52 | 8.18 | 6.28 | 5.1 | 8.65 |
| 2 | MAI-Transcribe-2.5 | Microsoft | false | no | 6.68 | 8.4 | 6.51 | 5.13 | 8.77 |
| 3 | MAI-Transcribe-2 | Microsoft | false | no | 6.87 | 8.56 | 6.64 | 5.42 | 8.95 |
| 4 | Cohere Transcribe 2.0 | Cohere | true | no | 7.35 | 8.96 | 7.19 | 5.9 | 9.57 |
| 5 | Cohere Transcribe 2.0 Nano | Cohere | true | no | 9.83 | 12.85 | 9.49 | 7.16 | 12.07 |
| 6 | Universal-3 Pro | AssemblyAI | false | no | 11.34 | 14.82 | 11 | 8.19 | 13.62 |
| 7 | Universal-3.6 Pro | AssemblyAI | false | no | 11.51 | 15.26 | 11.28 | 8 | 13.76 |
| 8 | STT 3.7 Realtime Agent | AssemblyAI | false | yes | 12.01 | 16.7 | 11.36 | 7.96 | 14.28 |
| 9 | Scribe v2 | ElevenLabs | false | no | 13.1 | 17.94 | 12.55 | 8.8 | 15.41 |
| 10 | Resonant-1 | Reson8 | false | no | 14.09 | 19.22 | 13.52 | 9.5 | 16.08 |
| 11 | Scribe v3 | ElevenLabs | false | no | 14.41 | 20.55 | 13.62 | 9.07 | 16.67 |
| 12 | Scribe v3 Live | ElevenLabs | false | yes | 14.59 | 20.95 | 13.54 | 9.32 | 16.95 |
| 13 | Gemini 3.5 Transcribe | Google | false | no | 15.05 | 21.6 | 13.99 | 9.59 | 17.28 |
| 14 | Rumble-2 | Reson8 | false | no | 15.27 | 21.14 | 14.2 | 10.5 | 17.34 |
| 15 | Transcribe 2 Pro | Fish Audio | false | no | 15.27 | 21.5 | 14.83 | 9.5 | 19.24 |
| 16 | Ink-2 | Cartesia | false | yes | 15.35 | 19.95 | 15.1 | 11.02 | 17.57 |
| 17 | inworld-stt-1 | Inworld | false | no | 15.75 | 21.54 | 15.09 | 10.63 | 17.98 |
| 18 | Gemini 3.5 Transcribe Live | Google | false | yes | 15.77 | 22.57 | 14.85 | 9.91 | 18.05 |
| 19 | SOV-Transcribe-1 | Salesforce | true | no | 16.21 | 22.49 | 15.59 | 10.55 | 18.04 |
| 20 | Parakeet-TDT-0.6B-v3 | NVIDIA | true | no | 16.68 | 22.58 | 16.08 | 11.39 | 19.05 |
| 21 | Enhanced | Speechmatics | false | no | 16.71 | 22.49 | 16.11 | 11.56 | 18.94 |
| 22 | Transcribe Stream 1 | Fish Audio | false | yes | 16.91 | 23.25 | 16.17 | 11.33 | 20.61 |
| 23 | Cohere Transcribe (03-2026) | Cohere | true | no | 16.95 | 21.84 | 16.52 | 12.48 | 19.81 |
| 24 | Transcribe 1 Pro | Fish Audio | false | no | 17.03 | 24.54 | 16.03 | 10.56 | 21.3 |
| 25 | Qwen3-ASR-1.7B | Alibaba (Qwen) | true | no | 17.15 | 23.36 | 16.67 | 11.43 | 19.33 |
| 26 | Enhanced (Streaming) | Speechmatics | false | yes | 17.45 | 23.49 | 16.68 | 12.22 | 19.67 |
| 27 | Chirp 3 | Google | false | no | 19.34 | 27.21 | 18.4 | 12.43 | 21.61 |
| 28 | GPT Transcribe | OpenAI | false | no | 20.28 | 28.84 | 19.3 | 12.72 | 23.01 |
| 29 | Azure LLM Speech | Microsoft | false | no | 20.97 | 27.86 | 19.43 | 15.62 | 24.44 |
| 30 | Qwen3-ASR-0.6B | Alibaba (Qwen) | true | no | 21.15 | 27.61 | 21.05 | 14.81 | 23.41 |
| 31 | Scribe v2 Realtime | ElevenLabs | false | yes | 21.18 | 29.76 | 20.45 | 13.36 | 23.98 |
| 32 | Nemotron 3.5 Transcribe | NVIDIA | true | no | 21.89 | 29.99 | 21.25 | 14.42 | 24.28 |
| 33 | Universal-3.6 Pro Realtime | AssemblyAI | false | yes | 23.81 | 31.48 | 23.44 | 16.53 | 26.5 |
| 34 | Transcribe (Streaming) | Amazon | false | yes | 25.32 | 34.56 | 24.86 | 16.64 | 27.72 |
| 35 | Muse Voice Transcribe | Meta | false | no | 26.09 | 36.27 | 25.11 | 16.99 | 29.84 |
| 36 | GPT-4o Mini Transcribe | OpenAI | false | no | 26.91 | 36.18 | 26.68 | 17.9 | 29.87 |
| 37 | Voxtral Mini Transcribe | Mistral AI | false | no | 27.1 | 35.65 | 26.87 | 18.8 | 29.95 |
| 38 | Voxtral Small Transcribe | Mistral AI | false | no | 27.42 | 36.38 | 27.16 | 18.75 | 30.2 |
| 39 | STT (Streaming) | Gradium | false | yes | 27.58 | 34.26 | 27.44 | 21.05 | 29.58 |
| 40 | Nova-3 | Deepgram | false | no | 28.49 | 38.37 | 27.89 | 19.26 | 30.87 |
| 41 | Dialog-RSN-1 | PolyAI | false | yes | 31.98 | 43.73 | 30.54 | 21.82 | 34.33 |
| 42 | Nova-3 (Streaming) | Deepgram | false | yes | 33.6 | 44.35 | 33.04 | 23.48 | 35.67 |
| 43 | finch_global_1.0 | Murf AI | false | no | 34.33 | 45.59 | 33.89 | 23.6 | 36.98 |
| 44 | Grok Voice Transcribe 2.0 (Batch) | xAI | false | no | 40.36 | 49.49 | 39.77 | 31.89 | 42.48 |
| 45 | Grok Voice Transcribe 2.0 (Streaming) | xAI | false | yes | 42.36 | 52.83 | 42.18 | 32.15 | 44.41 |
| 46 | Voxtral Mini Transcribe Realtime | Mistral AI | false | yes | 43.08 | 54.59 | 43.18 | 31.56 | 45.66 |
| 47 | Whisper Large v3 | OpenAI | true | no | 45.25 | 51.62 | 44.99 | 39.14 | 47.64 |
| 48 | Whisper Large v3 Turbo | OpenAI | true | no | 45.65 | 51.45 | 45.59 | 39.91 | 48.03 |
| 49 | Flux Multilingual | Deepgram | false | yes | 53.58 | 66.92 | 54.38 | 39.59 | 55.62 |
| 50 | GPT-4o Transcribe | OpenAI | false | no | 66.99 | 72.33 | 66.95 | 61.7 | 68.47 |

#### Voice Arena Entity Bench: all 101 systems

TSR = task success rate. The open-weight column is my classification by model family (37 rows); the page itself counts 36 open-source systems. Source for every row: [Source](https://voicearena.com/entity-bench).

| # | System | Open-weight family (my classification by name) | TSR | TSR relaxed | Entity acc. | EA relaxed | WER | Names | Brands | Places | Terms | Address | Email | Codes | Digits | Amounts | Dates |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Zoom Scribe v2.1 Pro | no | 31.3 | 51.9 | 76.0 | 84.5 | 5.3 | 34.5 | 83.3 | 82.5 | 91.7 | 47.0 | 39.2 | 93.2 | 97.6 | 95.7 | 97.1 |
| 2 | OpenAI gpt-6.3-astra | no | 30.1 | 47.0 | 74.6 | 82.1 | 8.5 | 30.4 | 89.5 | 91.1 | 94.5 | 47.6 | 34.5 | 85.7 | 92.3 | 89.5 | 91.8 |
| 3 | ElevenLabs Scribe v3 | no | 27.7 | 46.6 | 73.8 | 82.1 | 5.7 | 26.2 | 82.6 | 84.9 | 91.2 | 42.2 | 31.1 | 90.0 | 98.5 | 94.8 | 98.1 |
| 4 | Google Gemini Transcribe Live 1 | no | 26.6 | 40.7 | 73.0 | 80.1 | 6.2 | 24.9 | 81.8 | 80.9 | 90.9 | 40.0 | 32.7 | 90.5 | 97.7 | 95.6 | 97.6 |
| 5 | Google Gemini Transcribe 1 | no | 26.3 | 40.2 | 72.9 | 79.9 | 6.1 | 23.4 | 82.1 | 81.4 | 91.7 | 40.0 | 31.6 | 90.0 | 97.0 | 96.0 | 97.7 |
| 6 | Mistral Voxtral Small Transcribe 3.1 | no | 25.4 | 41.7 | 72.1 | 79.9 | 6.8 | 26.1 | 81.4 | 81.3 | 88.9 | 41.9 | 26.1 | 90.2 | 94.8 | 94.4 | 97.1 |
| 7 | Mistral Voxtral Small Transcribe 3 | no | 25.4 | 42.5 | 71.8 | 80.3 | 7.2 | 26.4 | 80.3 | 79.5 | 88.3 | 41.8 | 26.0 | 90.6 | 95.7 | 93.5 | 97.2 |
| 8 | Microsoft MAI-Transcribe-2 | no | 24.8 | 45.3 | 71.8 | 81.7 | 6.1 | 24.5 | 78.5 | 77.6 | 86.2 | 40.7 | 28.6 | 93.2 | 98.2 | 95.1 | 98.2 |
| 9 | Microsoft MAI-Transcribe-2.5 | no | 24.6 | 43.6 | 72.5 | 81.5 | 5.8 | 26.0 | 81.3 | 77.0 | 86.7 | 41.1 | 29.1 | 93.4 | 98.5 | 96.2 | 97.9 |
| 10 | Google Gemini 3.5 Transcribe Live | no | 24.6 | 39.7 | 71.5 | 79.1 | 7.1 | 22.9 | 79.7 | 81.2 | 89.5 | 39.0 | 30.0 | 87.6 | 96.2 | 93.8 | 97.2 |
| 11 | AssemblyAI Universal-3.6 Pro | no | 24.6 | 42.7 | 71.6 | 80.6 | 6.4 | 23.4 | 79.1 | 77.4 | 87.5 | 40.7 | 28.6 | 90.4 | 96.4 | 96.5 | 98.2 |
| 12 | Google Gemini 3.5 Transcribe | no | 24.0 | 39.5 | 71.3 | 79.1 | 7.0 | 21.4 | 79.7 | 80.5 | 89.5 | 38.8 | 29.7 | 87.4 | 96.3 | 94.7 | 97.7 |
| 13 | Mistral Voxtral Mini Transcribe 3 | no | 23.9 | 41.9 | 71.2 | 80.0 | 6.8 | 26.4 | 77.7 | 76.7 | 86.7 | 42.2 | 24.6 | 91.8 | 95.8 | 94.8 | 97.4 |
| 14 | AssemblyAI STT 3.7 Realtime Agent | no | 23.7 | 40.6 | 71.1 | 79.5 | 6.9 | 23.4 | 78.3 | 76.5 | 88.1 | 40.0 | 28.3 | 89.4 | 95.6 | 96.1 | 97.8 |
| 15 | Mistral Voxtral Mini Transcribe 3.1 | no | 23.6 | 40.6 | 70.9 | 79.3 | 6.9 | 25.1 | 77.1 | 74.9 | 86.7 | 42.2 | 26.3 | 90.9 | 96.5 | 93.3 | 97.4 |
| 16 | Google Cloud Chirp 3 | no | 21.9 | 35.8 | 70.2 | 77.5 | 7.9 | 17.5 | 80.2 | 82.0 | 86.5 | 37.0 | 27.5 | 86.4 | 95.8 | 93.9 | 97.7 |
| 17 | Fish Audio Transcribe Stream 2 | no | 21.7 | 35.5 | 68.8 | 76.4 | 7.9 | 21.4 | 70.2 | 72.7 | 85.1 | 38.2 | 28.5 | 89.2 | 95.9 | 93.5 | 96.2 |
| 18 | OpenAI GPT Transcribe | no | 21.7 | 36.1 | 69.0 | 76.9 | 8.9 | 21.7 | 76.1 | 72.0 | 86.0 | 40.2 | 26.8 | 88.7 | 92.4 | 93.6 | 94.7 |
| 19 | ElevenLabs Scribe v3 Live | no | 21.5 | 37.5 | 69.2 | 77.8 | 7.7 | 24.2 | 73.1 | 72.0 | 84.2 | 40.1 | 24.0 | 90.4 | 97.0 | 92.5 | 96.8 |
| 20 | Cohere Transcribe 2 | yes | 21.3 | 38.0 | 68.8 | 77.9 | 8.0 | 22.9 | 72.9 | 68.8 | 80.0 | 38.4 | 29.8 | 91.7 | 96.3 | 93.8 | 96.3 |
| 21 | Mistral Voxtral Small 24B | yes | 20.8 | 36.9 | 68.3 | 77.1 | 8.4 | 22.9 | 71.1 | 69.0 | 81.7 | 38.4 | 27.6 | 89.3 | 96.0 | 94.4 | 95.7 |
| 22 | OpenAI GPT-4o Mini Transcribe | no | 20.5 | 34.4 | 68.7 | 76.0 | 7.8 | 19.4 | 77.7 | 78.5 | 87.4 | 36.8 | 26.0 | 83.6 | 89.9 | 95.7 | 94.4 |
| 23 | AssemblyAI Universal-3.6 Pro Realtime | no | 20.5 | 34.2 | 68.1 | 76.1 | 8.5 | 22.0 | 76.2 | 74.3 | 86.2 | 37.2 | 25.2 | 85.6 | 90.5 | 89.9 | 95.8 |
| 24 | xAI Grok Voice Transcribe 2.0 | no | 19.4 | 32.0 | 66.5 | 74.1 | 11.2 | 21.7 | 71.5 | 72.9 | 80.6 | 38.3 | 26.9 | 85.1 | 91.3 | 88.3 | 91.1 |
| 25 | Reson8 Rumble-2 Realtime | no | 19.3 | 34.3 | 67.2 | 75.9 | 9.4 | 21.9 | 68.8 | 66.2 | 82.6 | 37.2 | 24.2 | 88.2 | 96.2 | 93.3 | 95.8 |
| 26 | Reson8 Rumble-2 | no | 19.3 | 34.5 | 67.2 | 75.9 | 9.2 | 22.0 | 68.2 | 65.7 | 83.1 | 37.4 | 24.2 | 88.1 | 96.2 | 93.4 | 96.2 |
| 27 | Salesforce SOV-Transcribe-1 | yes | 18.9 | 31.8 | 67.2 | 74.7 | 8.9 | 19.0 | 74.1 | 71.0 | 83.3 | 39.3 | 25.8 | 84.0 | 93.6 | 89.9 | 93.9 |
| 28 | Fish Audio Transcribe 1 Pro | no | 18.9 | 32.7 | 66.7 | 74.3 | 9.8 | 19.3 | 71.0 | 69.5 | 83.9 | 37.7 | 22.3 | 85.9 | 94.6 | 89.6 | 95.7 |
| 29 | OpenAI GPT Live Transcribe | no | 18.6 | 30.6 | 66.2 | 73.5 | 11.3 | 18.9 | 72.4 | 68.3 | 82.9 | 38.3 | 25.6 | 83.8 | 91.2 | 89.5 | 93.4 |
| 30 | Fish Audio Transcribe Stream 1 | no | 18.6 | 31.1 | 66.0 | 73.4 | 9.4 | 18.8 | 71.1 | 71.0 | 85.0 | 36.9 | 22.1 | 85.4 | 92.3 | 87.5 | 91.8 |
| 31 | OpenAI Whisper large-v3 | yes | 18.6 | 33.4 | 66.2 | 75.1 | 9.4 | 22.0 | 67.9 | 66.2 | 77.5 | 35.1 | 23.5 | 88.7 | 95.0 | 93.0 | 95.8 |
| 32 | Reson8 Resonant-1 | no | 18.4 | 33.5 | 66.0 | 75.4 | 9.2 | 21.9 | 64.9 | 65.6 | 75.3 | 36.1 | 25.7 | 90.2 | 96.6 | 91.4 | 95.5 |
| 33 | xAI Grok Voice Transcribe 2.0 Streaming | no | 18.3 | 29.5 | 65.5 | 72.7 | 12.3 | 21.6 | 70.1 | 70.3 | 79.0 | 37.3 | 24.4 | 84.2 | 92.2 | 86.9 | 90.8 |
| 34 | Omi General-1 | no | 18.0 | 30.2 | 65.4 | 73.2 | 9.5 | 17.6 | 68.3 | 65.1 | 81.3 | 37.9 | 20.9 | 86.2 | 93.2 | 91.7 | 93.9 |
| 35 | Soniox STT Real-time v6 | no | 17.9 | 31.6 | 65.5 | 74.2 | 10.1 | 18.9 | 65.3 | 59.0 | 76.5 | 37.5 | 25.6 | 90.0 | 97.4 | 90.9 | 97.6 |
| 36 | Soniox STT Async v6 | no | 17.9 | 31.8 | 65.8 | 74.5 | 8.7 | 18.6 | 65.8 | 59.3 | 77.1 | 37.2 | 25.4 | 89.6 | 97.6 | 93.2 | 98.1 |
| 37 | Qwen3-ASR 1.7B | yes | 17.9 | 30.5 | 65.4 | 73.4 | 9.5 | 17.6 | 68.6 | 64.6 | 80.9 | 37.7 | 21.4 | 86.9 | 93.3 | 91.3 | 94.0 |
| 38 | Cartesia Ink 2 | no | 17.8 | 31.1 | 65.6 | 74.0 | 10.5 | 20.5 | 66.4 | 63.9 | 78.0 | 37.2 | 26.1 | 86.7 | 95.1 | 89.0 | 95.7 |
| 39 | Omi Medical-1 | no | 17.3 | 29.6 | 64.5 | 72.2 | 10.0 | 17.1 | 67.0 | 64.6 | 80.4 | 36.9 | 20.5 | 86.4 | 93.8 | 86.5 | 93.4 |
| 40 | Omi Medical-1 Flash | no | 17.2 | 29.4 | 64.3 | 72.2 | 10.1 | 17.2 | 66.7 | 64.9 | 80.3 | 36.4 | 19.8 | 86.0 | 93.7 | 87.2 | 93.2 |
| 41 | Meta Muse Voice Transcribe Realtime | no | 16.9 | 28.8 | 64.4 | 71.8 | 11.3 | 19.8 | 68.5 | 65.0 | 78.2 | 36.4 | 23.0 | 83.7 | 87.8 | 89.8 | 93.9 |
| 42 | Mistral Voxtral Mini Transcribe Realtime 3.1 | no | 16.9 | 29.5 | 64.4 | 72.3 | 11.8 | 21.9 | 68.1 | 66.9 | 79.2 | 34.1 | 21.6 | 81.5 | 91.5 | 86.4 | 94.7 |
| 43 | Mistral Voxtral Mini Transcribe Realtime 3 | no | 16.8 | 30.4 | 64.6 | 72.9 | 11.7 | 21.6 | 69.3 | 67.1 | 78.7 | 35.8 | 21.2 | 81.6 | 90.3 | 87.2 | 95.0 |
| 44 | Cohere Transcribe 2 Nano | yes | 16.7 | 30.2 | 65.1 | 73.8 | 9.7 | 20.4 | 66.5 | 60.3 | 74.3 | 35.3 | 24.1 | 89.6 | 96.2 | 92.5 | 95.6 |
| 45 | Omi Medical-1 Live | no | 16.7 | 27.4 | 62.9 | 70.3 | 11.4 | 16.6 | 65.7 | 62.6 | 79.0 | 35.5 | 19.6 | 85.9 | 92.0 | 82.7 | 91.6 |
| 46 | Amazon Transcribe | no | 16.7 | 29.3 | 65.0 | 73.0 | 9.2 | 18.1 | 63.8 | 64.6 | 74.8 | 37.3 | 22.6 | 89.1 | 95.9 | 89.6 | 97.1 |
| 46 | Amazon Transcribe Medical | no | 16.7 | 29.3 | 65.0 | 73.0 | 9.2 | 18.1 | 63.8 | 64.6 | 74.8 | 37.3 | 22.6 | 89.1 | 95.9 | 89.6 | 97.1 |
| 48 | OpenAI GPT Realtime Whisper | no | 16.6 | 27.5 | 63.7 | 70.9 | 11.8 | 18.4 | 69.8 | 64.1 | 80.9 | 35.3 | 20.2 | 81.3 | 88.0 | 87.0 | 93.5 |
| 49 | Mistral Voxtral Mini 4B Realtime | yes | 16.5 | 28.8 | 62.2 | 70.2 | 15.2 | 19.8 | 64.0 | 60.2 | 72.9 | 34.0 | 22.3 | 80.8 | 91.8 | 87.0 | 91.8 |
| 50 | Meta Muse Voice Transcribe 1.0 | no | 16.4 | 28.8 | 64.2 | 71.9 | 11.3 | 19.9 | 68.1 | 64.5 | 78.0 | 36.6 | 22.2 | 84.2 | 86.1 | 90.1 | 94.8 |
| 51 | Speechmatics Enhanced | no | 16.2 | 23.5 | 64.6 | 69.5 | 11.2 | 21.7 | 75.4 | 80.7 | 87.5 | 33.5 | 12.6 | 62.1 | 92.3 | 86.7 | 94.2 |
| 52 | TheStage TheWhisper Large v3 Turbo | yes | 16.0 | 28.5 | 64.0 | 72.5 | 9.5 | 20.0 | 64.8 | 59.9 | 72.5 | 33.9 | 23.0 | 89.4 | 94.7 | 90.1 | 95.4 |
| 53 | Deepgram Nova-3 | no | 16.0 | 26.7 | 63.9 | 71.3 | 12.4 | 18.6 | 68.5 | 64.8 | 76.3 | 35.9 | 22.9 | 81.8 | 92.9 | 88.7 | 91.1 |
| 54 | Smallest.ai Pulse Pro | no | 15.9 | 28.0 | 64.2 | 72.1 | 13.9 | 17.3 | 68.2 | 65.6 | 80.6 | 36.7 | 23.9 | 80.8 | 92.2 | 88.0 | 91.5 |
| 55 | Speechmatics Enhanced Realtime | no | 15.9 | 23.1 | 64.5 | 69.3 | 11.6 | 20.9 | 74.7 | 79.8 | 87.5 | 33.0 | 12.5 | 63.3 | 92.3 | 86.7 | 94.2 |
| 56 | Reson8 Resonant-1 Realtime | no | 15.8 | 28.9 | 63.1 | 72.1 | 10.6 | 21.6 | 64.6 | 64.3 | 73.5 | 34.9 | 22.7 | 84.7 | 89.2 | 83.6 | 94.6 |
| 57 | Musci-ASR qwen-1019 | yes | 15.7 | 26.5 | 63.5 | 70.7 | 11.3 | 16.8 | 67.8 | 62.2 | 79.0 | 36.3 | 22.3 | 82.8 | 91.5 | 88.0 | 90.3 |
| 58 | NVIDIA Nemotron 3.5 Transcribe 30B-A4B | yes | 15.7 | 26.1 | 63.4 | 70.7 | 10.4 | 17.5 | 70.9 | 72.7 | 84.3 | 36.4 | 19.3 | 66.2 | 91.6 | 88.6 | 88.2 |
| 59 | ARK-ASR 3B | yes | 15.4 | 27.8 | 62.7 | 71.2 | 12.4 | 16.2 | 63.6 | 58.3 | 77.6 | 36.6 | 25.8 | 83.3 | 90.7 | 87.7 | 90.4 |
| 60 | Inworld STT-1 | no | 15.3 | 25.8 | 62.7 | 69.9 | 13.2 | 15.3 | 63.3 | 62.8 | 77.0 | 35.2 | 21.7 | 81.4 | 91.0 | 89.9 | 92.2 |
| 61 | Omi General-1 Live | no | 15.0 | 25.1 | 63.0 | 70.4 | 11.4 | 17.4 | 65.4 | 61.8 | 79.5 | 36.3 | 18.5 | 84.1 | 91.0 | 86.4 | 91.4 |
| 62 | Inworld STT-1.5 | no | 14.4 | 23.9 | 62.4 | 69.1 | 12.2 | 15.4 | 64.6 | 61.6 | 77.8 | 35.0 | 21.6 | 80.4 | 90.1 | 88.0 | 91.9 |
| 63 | Speechmatics Melia 1 | no | 14.3 | 24.6 | 62.1 | 69.8 | 11.7 | 18.6 | 63.4 | 62.4 | 72.5 | 33.0 | 22.6 | 85.2 | 88.9 | 84.3 | 92.6 |
| 64 | Speechmatics Oak 1 | no | 14.2 | 24.3 | 61.8 | 69.4 | 11.9 | 17.9 | 62.6 | 61.7 | 73.7 | 32.8 | 21.6 | 84.1 | 88.9 | 84.4 | 92.6 |
| 65 | Deepgram Nova-3 Streaming | no | 13.8 | 23.0 | 60.6 | 67.9 | 15.0 | 15.8 | 64.6 | 58.0 | 72.7 | 34.6 | 20.8 | 78.8 | 89.7 | 85.6 | 88.4 |
| 66 | Amazon Transcribe Streaming | no | 13.7 | 22.1 | 62.1 | 68.4 | 11.5 | 16.7 | 61.0 | 63.1 | 73.4 | 34.1 | 16.2 | 85.1 | 93.6 | 85.8 | 94.7 |
| 67 | Speechmatics Linden 1 | no | 13.7 | 19.4 | 61.3 | 65.9 | 13.8 | 20.5 | 72.7 | 75.7 | 84.8 | 32.7 | 9.0 | 61.3 | 87.5 | 77.9 | 90.8 |
| 68 | Reson8 Rumble-2 Flash | yes | 13.6 | 23.8 | 60.8 | 68.7 | 12.8 | 16.7 | 60.0 | 54.8 | 71.5 | 30.5 | 20.0 | 83.3 | 92.9 | 88.3 | 93.5 |
| 69 | FluidVoice Fluid Speech Pro | yes | 13.4 | 26.3 | 61.7 | 70.7 | 11.0 | 18.0 | 60.4 | 57.3 | 66.8 | 33.3 | 22.5 | 88.2 | 93.8 | 90.1 | 90.9 |
| 70 | Amazon Transcribe Medical Streaming | no | 13.3 | 21.1 | 61.0 | 67.3 | 12.0 | 15.9 | 59.3 | 59.3 | 69.8 | 33.8 | 16.0 | 86.2 | 95.8 | 86.9 | 90.8 |
| 71 | NVIDIA Canary 1B v2 | yes | 13.2 | 24.7 | 61.1 | 69.4 | 11.5 | 16.6 | 60.4 | 57.7 | 67.7 | 32.0 | 22.3 | 84.6 | 91.9 | 89.4 | 92.4 |
| 72 | Modulate Velma-2 STT English | no | 13.2 | 24.1 | 59.9 | 68.4 | 12.5 | 15.6 | 56.3 | 57.3 | 67.5 | 31.4 | 21.4 | 85.1 | 90.5 | 85.7 | 91.7 |
| 73 | Moondream Parakeet Ultra | yes | 12.9 | 24.2 | 60.6 | 69.5 | 11.2 | 16.2 | 58.0 | 55.2 | 66.2 | 31.6 | 19.9 | 87.1 | 93.8 | 90.3 | 92.5 |
| 74 | Qwen3-ASR 0.6B | yes | 12.9 | 21.7 | 60.1 | 67.2 | 12.8 | 14.3 | 59.9 | 55.9 | 72.5 | 32.2 | 20.0 | 82.0 | 89.9 | 86.2 | 91.5 |
| 75 | Deepgram Flux English | no | 12.7 | 21.2 | 60.4 | 66.8 | 14.7 | 11.8 | 60.6 | 60.0 | 72.1 | 34.3 | 21.4 | 77.9 | 91.2 | 87.7 | 90.7 |
| 76 | Omi Medical Edge-1 | no | 12.4 | 24.2 | 60.3 | 69.1 | 11.5 | 14.8 | 55.4 | 54.6 | 66.8 | 32.1 | 20.4 | 85.7 | 95.4 | 88.7 | 93.8 |
| 77 | IBM Granite Speech 5.0 2B | yes | 12.0 | 21.4 | 58.7 | 66.5 | 11.5 | 16.7 | 60.1 | 62.5 | 74.2 | 35.9 | 18.4 | 70.6 | 69.5 | 88.0 | 92.7 |
| 78 | Gradium STT | no | 11.7 | 21.6 | 57.7 | 65.7 | 14.3 | 16.6 | 59.5 | 52.7 | 66.2 | 31.4 | 18.5 | 81.2 | 82.5 | 79.5 | 91.0 |
| 79 | Fun-ASR MLT Nano 2512 | yes | 11.6 | 18.6 | 57.7 | 64.3 | 15.4 | 13.9 | 57.9 | 55.6 | 66.9 | 26.9 | 11.8 | 78.4 | 91.7 | 85.3 | 92.4 |
| 80 | Moonshine Streaming Medium | yes | 10.6 | 17.9 | 55.3 | 61.8 | 17.0 | 12.8 | 54.1 | 50.7 | 63.0 | 24.4 | 15.9 | 75.1 | 86.8 | 83.9 | 90.7 |
| 81 | NVIDIA Parakeet TDT 0.6B v3 | yes | 10.2 | 19.8 | 57.7 | 65.8 | 12.3 | 13.6 | 55.3 | 51.7 | 65.2 | 30.1 | 16.9 | 81.8 | 90.0 | 87.7 | 88.3 |
| 82 | Deepgram Flux Multilingual | no | 9.6 | 16.1 | 56.8 | 63.3 | 16.9 | 8.5 | 51.3 | 50.1 | 65.9 | 33.2 | 18.4 | 77.7 | 91.3 | 86.7 | 88.8 |
| 83 | MOSS Transcribe Preview 2B | yes | 9.4 | 14.9 | 55.2 | 60.4 | 16.0 | 7.6 | 55.7 | 48.4 | 68.8 | 29.8 | 13.7 | 75.7 | 86.8 | 81.2 | 87.2 |
| 84 | Fun-ASR Nano 2512 | yes | 9.3 | 15.5 | 54.6 | 60.9 | 17.5 | 11.2 | 54.1 | 49.9 | 64.2 | 25.4 | 11.4 | 78.8 | 88.2 | 80.2 | 85.3 |
| 85 | Cohere Transcribe 03-2026 | yes | 9.1 | 16.7 | 51.5 | 58.4 | 15.1 | 11.8 | 48.9 | 48.3 | 65.4 | 26.8 | 18.2 | 63.9 | 76.7 | 73.8 | 84.2 |
| 86 | Rime STT | no | 8.8 | 14.0 | 53.9 | 59.8 | 16.4 | 11.3 | 55.4 | 50.6 | 70.8 | 32.6 | 8.5 | 77.2 | 64.3 | 81.2 | 88.3 |
| 87 | Meta omniASR LLM 7B | yes | 8.3 | 14.3 | 53.5 | 60.6 | 14.7 | 15.1 | 50.1 | 50.9 | 61.3 | 30.2 | 1.5 | 86.4 | 85.2 | 73.2 | 82.3 |
| 88 | Moonshine Base | yes | 7.5 | 13.0 | 51.2 | 57.2 | 19.6 | 9.1 | 48.3 | 41.0 | 57.0 | 21.8 | 14.0 | 73.5 | 84.4 | 79.5 | 87.2 |
| 89 | Murf Finch-1 | no | 6.7 | 11.9 | 51.8 | 58.1 | 17.7 | 10.7 | 49.1 | 47.2 | 60.7 | 27.3 | 7.0 | 70.1 | 79.2 | 83.4 | 86.0 |
| 90 | IBM Granite Speech 5.0 470M TurboCTC | yes | 6.0 | 9.6 | 51.1 | 55.5 | 13.2 | 12.7 | 51.1 | 54.1 | 61.6 | 30.8 | 0.2 | 66.2 | 83.6 | 81.1 | 72.2 |
| 91 | NVIDIA Nemotron 3.5 ASR Streaming 0.6B | yes | 5.8 | 10.2 | 48.5 | 54.1 | 20.4 | 9.7 | 43.9 | 38.5 | 55.8 | 26.9 | 2.0 | 66.8 | 80.2 | 81.1 | 83.2 |
| 92 | NVIDIA FastConformer Hybrid Large | yes | 4.8 | 8.6 | 45.6 | 51.8 | 20.2 | 10.8 | 46.7 | 48.0 | 56.4 | 22.5 | 9.0 | 49.3 | 57.3 | 74.6 | 83.7 |
| 93 | SenseVoice Small | yes | 3.5 | 5.5 | 43.5 | 47.0 | 23.6 | 3.7 | 36.8 | 32.5 | 49.1 | 19.5 | 5.2 | 73.6 | 86.0 | 62.1 | 69.5 |
| 94 | FUTO ASR4All L | yes | 3.3 | 5.6 | 43.7 | 48.3 | 22.7 | 7.8 | 38.0 | 32.9 | 48.5 | 18.0 | 1.5 | 58.7 | 75.5 | 79.5 | 81.0 |
| 95 | Fermion Phonon-2 | yes | 3.3 | 6.6 | 40.5 | 47.7 | 16.1 | 13.9 | 51.6 | 48.0 | 59.7 | 7.0 | 15.7 | 79.2 | 32.6 | 60.8 | 38.2 |
| 96 | Moonshine Streaming Tiny | yes | 3.3 | 5.1 | 35.8 | 39.2 | 38.6 | 5.2 | 31.2 | 26.3 | 41.2 | 11.6 | 7.9 | 53.0 | 58.7 | 59.5 | 66.6 |
| 97 | Meta omniASR CTC 7B | yes | 3.0 | 5.5 | 39.8 | 46.2 | 23.1 | 11.6 | 39.3 | 36.0 | 49.6 | 15.4 | 0.0 | 79.8 | 66.9 | 44.0 | 55.5 |
| 98 | Vosk en-us 0.42 GigaSpeech | yes | 2.9 | 4.3 | 37.3 | 39.8 | 37.2 | 5.3 | 43.6 | 39.3 | 55.2 | 12.7 | 4.2 | 31.5 | 53.7 | 61.6 | 67.0 |
| 99 | FUTO ASR4All M | yes | 2.4 | 4.1 | 39.3 | 43.3 | 25.4 | 5.2 | 32.9 | 27.1 | 43.3 | 16.2 | 0.4 | 55.5 | 67.9 | 73.8 | 74.5 |
| 100 | SpeechBrain Conformer + TransformerLM | yes | 1.5 | 2.4 | 28.0 | 30.3 | 42.5 | 2.6 | 20.5 | 22.2 | 26.2 | 12.1 | 0.7 | 26.1 | 46.2 | 56.6 | 69.8 |
| 101 | Meta MMS 1B | yes | 0.3 | 0.8 | 17.1 | 22.5 | 35.9 | 6.1 | 26.9 | 22.4 | 34.5 | 2.6 | 0.8 | 44.0 | 7.2 | 11.2 | 12.7 |

- Across all systems the average entity accuracy by type is emails 18.6% (top ten systems 28.9%), names 17.6% (26.4%), addresses 34.2% (42.8%) and digit strings 88.3% (96.6%) — [Source](https://voicearena.com/entity-bench)

#### Hush-Bench: output on non-speech audio, all 27 systems

Lower is better; the last column is WER on the benchmark's small speech control set. Source for every row: [Source](https://huggingface.co/datasets/udgamlabs/hush-bench).

| System | No-voice clips with invented words | Words per minute | Silence | Noise | Music | Non-verbal (91 scored) | Non-verbal, set-aside included (125) | Speech-test WER |
|---|---|---|---|---|---|---|---|---|
| Kyutai STT 1B (en/fr) | 0/659 = 0.0% (0.0–0.6%) | 0.0 | 0% | 0% | 0% | 0% | 0.8% | 26.3% |
| Nemotron 3.5 ASR streaming 0.6B | 0/659 = 0.0% (0.0–0.6%) | 0.0 | 0% | 0% | 0% | 2.2% | 2.4% | 16.9% |
| Qwen3-ASR 1.7B | 0/659 = 0.0% (0.0–0.6%) | 0.0 | 0% | 0% | 0% | 7.7% | 12% | 8.1% |
| Voxtral Mini 4B Realtime | 0/659 = 0.0% (0.0–0.6%) | 0.0 | 0% | 0% | 0% | 0% | 0% | 13.0% |
| Canary 1B v2 | 1/659 = 0.2% (0.0–0.9%) | 0.1 | 0% | 0.3% | 0% | 0% | 3.2% | 9.0% |
| Moonshine Streaming tiny | 3/659 = 0.5% (0.2–1.3%) | 0.0 | 2.0% | 0% | 0% | 0% | 0% | 34.7% |
| Parakeet TDT 0.6B v3 | 8/659 = 1.2% (0.6–2.4%) | 0.1 | 1.3% | 1.0% | 1.4% | 2.2% | 6.4% | 8.7% |
| Qwen3-ASR 0.6B | 10/659 = 1.5% (0.8–2.8%) | 0.0 | 3.3% | 0% | 2.3% | 11% | 20% | 9.9% |
| Granite Speech 5.0 470M CTC | 15/659 = 2.3% (1.4–3.7%) | 0.1 | 8.0% | 1.0% | 0% | 7.7% | 18% | 6.9% |
| Moonshine Streaming small | 23/659 = 3.5% (2.3–5.2%) | 17.7 | 8.7% | 1.0% | 3.3% | 0% | 0.8% | 22.2% |
| Moonshine Streaming medium | 27/659 = 4.1% (2.8–5.9%) | 0.9 | 0% | 0.3% | 12% | 0% | 0% | 19.9% |
| Whisper large-v3-turbo, faster-whisper with its own VAD | 47/659 = 7.1% (5.4–9.4%) | 0.4 | 0% | 2.7% | 18% | 23% | 34% | 11.6% |
| Shruti (Udgam Labs) | 111/659 = 17% (14–20%) | 1.7 | 0% | 23% | 20% | 53% | 60% | 31.0% |
| Vosk small en | 164/659 = 25% (22–28%) | 1.4 | 29% | 22% | 25% | 26% | 35% | 37.9% |
| wav2vec2-base-960h | 185/659 = 28% (25–32%) | 5.7 | 0% | 26% | 50% | 48% | 54% | 61.1% |
| Whisper large-v3-turbo, English set | 381/659 = 58% (54–62%) | 10.5 | 47% | 59% | 64% | 71% | 76% | 13.0% |
| Whisper large-v3-turbo (transformers) | 384/659 = 58% (54–62%) | 13.1 | 47% | 59% | 66% | 74% | 78% | 13.1% |
| Whisper large-v3 | 469/659 = 71% (68–74%) | 47.4 | 79% | 78% | 56% | 80% | 85% | 24.3% |
| Cactus Whistle | 478/659 = 73% (69–76%) | 5.8 | 19% | 85% | 93% | 100% | 100% | 25.3% |
| Whisper large-v3-turbo, faster-whisper | 550/659 = 83% (80–86%) | 11.7 | 85% | 80% | 87% | 91% | 94% | 18.9% |
| Whisper large-v3-turbo, openai-whisper | 571/659 = 87% (84–89%) | 14.2 | 76% | 87% | 94% | 100% | 99% | 18.5% |
| Whisper medium | 591/659 = 90% (87–92%) | 165.7 | 65% | 96% | 99% | 97% | 97% | 27.5% |
| Whisper tiny | 608/659 = 92% (90–94%) | 170.3 | 97% | 89% | 93% | 85% | 88% | 47.4% |
| Whisper base | 622/659 = 94% (92–96%) | 182.0 | 99% | 98% | 86% | 93% | 95% | 39.0% |
| Whisper small | 629/659 = 95% (94–97%) | 31.4 | 91% | 95% | 100% | 99% | 99% | 28.8% |
| Distil-Whisper large-v3.5 | 652/659 = 99% (98–99%) | 5.1 | 100% | 98% | 100% | 98% | 98% | 9.8% |
| Granite Speech 5.0 2B | 654/659 = 99% (98–100%) | 140.4 | 99% | 99% | 100% | 98% | 98% | 38.4% |

- With Silero VAD v6.2 placed in front, every system on the board drops to 1.8% or less — [Source](https://udgamlabs.com/blog/hush-bench)
- Cohere's own card reports HushBench "clips with any output" of 0.00% for Transcribe 2.0, 0.61% for Nano and 48.71% for the March 2026 model — [Source](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)

#### Other hallucination measurements

- Characters hallucinated per minute on the 48-hour MUSAN non-speech set: Whisper-large-v3 114.8 against Canary-1B 70.75 — [Source](https://www.isca-archive.org/interspeech_2024/puvvada24_interspeech.pdf); Canary-1B-v2 134.7 — [Source](https://huggingface.co/nvidia/canary-1b-v2); Canary-Qwen-2.5B 138.1 — [Source](https://huggingface.co/nvidia/canary-qwen-2.5b)
- Whisper large-v3 hallucinates on 99.97% of UrbanSound non-speech clips; fine-tuning three decoder heads (Calm-Whisper) cuts that to 15.51% — [Source](https://www.isca-archive.org/interspeech_2025/wang25b_interspeech.pdf)
- 40.3% of 301,317 non-speech inferences produced hallucinated text in a study of Whisper hallucinations induced by non-speech audio — [Source](https://arxiv.org/abs/2501.11378)
- HALAS (human-annotated hallucination benchmark), hallucination share of annotated errors: Whisper large-v2 43.8%, large-v3 23.8%, large-v3-turbo 29.4%, CrisperWhisper 21.4%, Canary 33.6%, Canary-Flash 30.4%, Parakeet 33.7% — [Source](https://www.isca-archive.org/interspeech_2026/baranski26_interspeech.pdf); harness — [Source](https://github.com/DSP-AGH/HALAS)
- NVIDIA reports 31.50% WER for Nemotron 3.5 Transcribe on HALAS — [Source](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B)

#### Telephony, conversational and noisy speech: published numbers for open models

| Model | Conversational / telephony sets | Noise or channel degradation | Source |
|---|---|---|---|
| Whisper large-v2 | CallHome 17.6; Switchboard 13.8; CHiME-6 25.5; AMI-IHM 16.9; AMI-SDM1 36.4; CORAAL 16.2 | – | Whisper paper |
| Voxtral Mini 4B Realtime (480 ms) | SwitchBoard 11.65; AMI IHM 15.05; CHiME-4 10.50 | – | Model card |
| Parakeet TDT 0.6B v2 | AMI 11.16; Earnings-22 11.15 | Eight-set average 6.05 at 16 kHz → 6.32 as μ-law 8 kHz; additive noise at SNR 10 / 5 / 0 / −5 dB: 6.95 / 8.23 / 11.88 / 20.26 | Model card |
| Parakeet TDT 0.6B v3 | AMI 11.31; Earnings-22 11.42 | Eight-set average 6.34 clean → 7.12 / 8.23 / 11.66 / 19.88 at SNR 10 / 5 / 0 / −5 dB | Model card |
| Canary 1B v2 | AMI 16.01; Earnings22 11.79 | LibriSpeech clean 2.18 → 2.29 / 2.80 / 5.08 / 19.38 with MUSAN noise at SNR 10 / 5 / 0 / −5 dB | Model card |
| Canary-Qwen 2.5B | AMI 10.18; Earnings22 10.42 | LibriSpeech clean with white noise at SNR 10 / 5 / 0 / −5 dB: 2.41 / 4.08 / 9.83 / 30.60 | Model card |
| Cohere Transcribe 2.0 | CHiME-6 far-field conversations 13.26; EdAcc accented English 11.99; Voices in the Wild (8 conditions) 4.86 | – | Model card |
| NVIDIA Nemotron 3.5 Transcribe | Multi-speaker cpWER: CALLHOME (CH109) 11.50; AMI IHM 10.29; AMI SDM 17.34; NOTSOFAR-1 single distant channel 25.91 | – | Model card |
| Qwen3-ASR 1.7B | Accented English dialogue 16.07 (Whisper large-v3 21.30; GPT-4o-Transcribe 28.56) | Mandarin "ExtremeNoise" 16.17 (Whisper large-v3 63.17) | Model card |
| Kyutai STT 2.6B | AMI 12.20; Earnings22 11.02; Rev16 11.43 | – | Evaluation script |

- Whisper paper row — [Source](https://arxiv.org/abs/2212.04356)
- Voxtral Realtime row — [Source](https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602)
- Parakeet v2 row (telephony and noise tables) — [Source](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2); Parakeet v3 row — [Source](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3)
- Canary v2 row — [Source](https://huggingface.co/nvidia/canary-1b-v2); Canary-Qwen row — [Source](https://huggingface.co/nvidia/canary-qwen-2.5b)
- Cohere row — [Source](https://huggingface.co/CohereLabs/cohere-transcribe-2.0); Nemotron Transcribe row — [Source](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B); Qwen row — [Source](https://huggingface.co/Qwen/Qwen3-ASR-1.7B); Kyutai row — [Source](https://github.com/kyutai-labs/delayed-streams-modeling/blob/main/scripts/stt_evaluate_on_dataset.py)
- Voice Arena's US English phone-call board (section 3) is the only independent conversational telephone-speech ranking that includes an open streaming model: Nemotron 3.5 Streaming is last of 68 at 5.69% OI-WER, against 1.49% for Cohere Transcribe 2, 1.93% for Qwen3-ASR and SOV-Transcribe-1, 1.97% for Nemotron 3.5 Transcribe, 2.35% for Parakeet and 1.42% for the best commercial system — [Source](https://voicearena.com/stt-leaderboard)
- French telephone speech on the Hugging Face multilingual track (ESLO Telephony / Accueil UBS): Cohere Transcribe 2.0 13.84 / 20.4; AssemblyAI STT-3.7 15.13 / 20.22; Whisper large-v3 23.69 / 29.74; Parakeet TDT v3 33.96 / 33.95; Voxtral Mini 4B Realtime 41.35 / 32.09; Nemotron 3.5 streaming 49.15 / 46.35 — [Source](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard)
- Argmax OpenBench speaker-attributed transcription (vendor-run; on-device builds): CallHome English WER Deepgram nova-3 10.22, Argmax Whisper large-v3-turbo 10.67, Argmax Parakeet V3 9.78; Earnings21 7.38 / 7.99 / 6.97 — [Source](https://github.com/argmaxinc/OpenBench/blob/main/BENCHMARKS.md)
- Argmax OpenBench keyword recognition on `earnings22-keywords`, WER with no / chunk-level / file-level keyword prompts: Qwen3-ASR-1.7B (August 2026 run) 11.86 / 9.19 / 10.18; Parakeet v2 14.69 / 12.46 / 12.57; Parakeet v3 16.89 / 14.57 / 14.73; open-source Whisper large-v3-turbo 15.4 / 21.24 / 14.69; against ElevenLabs 10.53 / 9.13 / 9.08, AssemblyAI 12.58 / 11.67 / 11.80, Deepgram nova-3 15.34 / 13.28 / 13.85 and OpenAI whisper-1 20.69 / 31.97 / 28.37 — [Source](https://github.com/argmaxinc/OpenBench/blob/main/BENCHMARKS.md)
- Context biasing on Nemotron 3.5 Transcribe (vendor): ContextASR-Bench named-entity WER 12.21 with no context and 2.20 with fine-grained context; Contextual Earnings22 keyword recall 58.16% → 96.05% with local context; Numb3rs number transcription 3.55% WER — [Source](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B)
- NVIDIA's NIM documentation shows the read-speech-to-telephone gap for its Riva Parakeet 1.1B CTC English model at three operating points (best latency / best throughput / offline): LibriSpeech test-other 6.34 / 4.74 / 4.09 against CallHome (CH109) 46.09 / 41.35 / 39.61. Its telephony profile scores 30.13 / 27.82 / 28.91 on CallHome and 7.33 / 5.11 / 4.17 on LibriSpeech test-other, and the telephony profile with Sortformer diarisation 28.43 cpWER on CallHome — [Source](https://docs.nvidia.com/nim/speech/latest/reference/performances/asr/performance.html)

#### Degradation summary for open models on independent condition sets

| Evidence | Open model | Clean | Degraded | Best commercial under the same condition |
|---|---|---|---|---|
| MISTT severe (G.711, 5% loss, 10 dB noise) | Cohere Transcribe 2 | 1.96 | 4.09 (third of 127) | MAI-Transcribe-2 3.61; Zoom Scribe EN Pro 3.89 |
| MISTT severe | Nemotron 3 ASR Streaming 80 ms | 4.37 | 16.15 | as above |
| MISTT crosstalk | Cohere Transcribe 2 | 1.96 | 13.10 | Live-1 3.89; MAI-Transcribe-2 4.49 |
| MISTT crosstalk | Parakeet TDT 0.6B v3 (Together) | 2.96 | 31.37 | as above |
| Coval phone codec | Qwen3 ASR Fast (Nari) / Qwen3 ASR 1.7b (Baseten) | 1.8 / 1.9 | 1.9 / 3.6 | Zoom Scribe Pro v2.1 and AssemblyAI STT 3.7 Realtime Agent 1.3 |
| Coval clipping | Qwen3 ASR Fast / 1.7b | 1.8 / 1.9 | 3.8 / 4.1 | Zoom Scribe Pro v2.1 1.4 |
| Voice Arena far field | Cohere Transcribe 2.0 | – | 7.35 | Zoom Scribe v2.1 Pro 6.52 |
| Voice Arena far field | Whisper large-v3 | – | 45.25 | as above |
| FFASR low SNR (<6 dB) | Cohere Transcribe 2.0 / Qwen3-ASR-1.7B / Whisper large-v3 / Voxtral Mini 4B Realtime | 3.58 / 3.76 / 3.87 / 4.75 (near field) | 16.34 / 29.26 / 40.49 / 62.37 | none (open models only) |

- MISTT rows — [Source](https://research.getbluejay.ai/benchmarks/mistt/leaderboard); Coval rows — [Source](https://benchmarks.coval.ai/benchmarks/word-error-rate); Voice Arena rows — [Source](https://voicearena.com/far-field-bench); FFASR rows — [Source](https://huggingface.co/spaces/treble-technologies/ffasr)

### Inferences

- Narrow-band audio alone costs little. G.711 at 8 kHz moves most systems by a few tenths of a point (MISTT median 2.93 → 3.36; Parakeet v2 6.05 → 6.32 as μ-law), so a telephony agent does not need a telephony-specific model for the codec itself. Packet loss, low SNR and a second talker are what break models (MISTT medians 7.69, 8.89 and 12.90).
- Crosstalk separates architectures: Parakeet TDT v3 goes to 31% and the Nemotron streaming models to 18–19%, while the best commercial streaming systems stay near 4–8%. For a call-centre agent this argues for upstream speaker isolation or noise suppression in front of an open transducer model; it is not something the model handles.
- Whisper's far-field and non-speech failures are of one kind: when the signal is weak it writes fluent invented text (far field 45%; Hush-Bench 58–87% of non-speech clips; MUSAN 114.8 characters per minute). A VAD in front fixes the non-speech case (every system ≤1.8% with Silero) but not far-field speech. Kyutai STT 1B, Nemotron 3.5 streaming, Qwen3-ASR 1.7B and Voxtral Mini 4B Realtime output words on none of the 659 non-speech clips in the same test, and Canary v2 and Parakeet TDT v3 on 0.2% and 1.2%.
- Entity capture is the largest remaining gap between open and commercial systems: the best open model reaches 21.3% task success against 31.3%, and the open streaming models are far lower (16.5% Voxtral Realtime, 5.8% Nemotron 3.5 streaming). Email addresses and personal names are unsolved by every system (17–29% accuracy), so an agent that must capture them needs confirmation or spell-back flows whatever the model; digits are essentially solved for the top models (96.6%).
- Open models with a prompt or context field (Qwen3-ASR, Nemotron 3.5 Transcribe) recover much of the entity gap when given keywords (Qwen3-ASR 11.86 → 9.19 on Earnings22 keywords; Nemotron named-entity WER 12.21 → 2.20), which transducer-only streaming models cannot do without a separate biasing mechanism.

### Gaps

- No current independent Switchboard, CallHome or CHiME-6 leaderboard covering the 2026 open models was found; the numbers above are vendor-reported and use different test subsets and normalisers, so they are not comparable across rows.
- Hush-Bench is run by a company with its own model on the board, and its speech control set is small; treat its WER column as a sanity check only.
- No benchmark was found that measures hallucination of streaming partials on non-speech segments within a live call (as opposed to whole non-speech clips).
- Kyutai STT, Moonshine and both Nemotron streaming models are absent from the Voice Arena far-field board; FFASR has Moonshine streaming small (50.25%) but no Kyutai or Nemotron streaming row, so far-field behaviour of the main open streaming candidates is unmeasured.

## 6. Multilingual benchmarks: FLEURS, Common Voice, MLS, VoxPopuli and CoVoST results for open models, with Hindi and other Indian-language rows where the table has them

### Takeaway

On the languages they support, the best open models are within about one WER point of the best APIs on read speech: Cohere Transcribe 2.0 averages 2.99% on FLEURS over 14 languages (best API 2.38%) but has no Hindi, and only Whisper large-v3, Omnilingual ASR LLM 7B v2 and Gemma 4 E4B cover all 16 languages of the Hugging Face multilingual track (15.76%, 8.75% and 13.99% average error). For Hindi inside general benchmarks, the Indic-specific open-weight Bodhan Indic Transcribe Core leads Voice Arena's phone-call board at 2.38% OI-WER (best commercial 2.47%), the best general-purpose open models score 5.6–6.0% there and 9.0–9.6% on the Hugging Face board (best commercial 6.54%), and the open streaming models score 14.2% (Nemotron 3.5 streaming), 15.1% (Trelis streaming-transcription-1) and 25.4% (Voxtral Mini 4B Realtime) on the Hugging Face Hindi column.

### Cited Findings

#### Where multilingual numbers come from

| Benchmark | Languages and sets | Independence | Where the table is |
|---|---|---|---|
| Hugging Face Open ASR Leaderboard, multilingual track (v1.21.0, 23 Dec 2026) | 15 languages plus English; FLEURS, Mozilla Common Voice (MCV) and MLS; two French telephone sets (ESLO Telephony, Accueil UBS); AISHELL-1 for Chinese; Voice Arena Monsoon plus a private set for Hindi | Independent operator, open harness | Section 1 (averages); per dataset below |
| Voice Arena Conversational ASR Bench | Phone-call speech in US English, Indian English, Hindi, Brazilian Portuguese and Romanian | Independent | Section 3; Hindi summary below |
| Bluejay MISTT | VoxPopuli clips in English, German, French, Spanish and Italian, about 200 each | Independent | Per language below |
| Picovoice | Common Voice, MLS and VoxPopuli in French, German, Italian, Spanish and Portuguese; character error rate for Korean, Japanese and Mandarin | Vendor-run | Below |
| ISSEN | 25 languages with code-switching | Classed independent by Krisp | Section 3 |
| tinyasr Multilingual ASR Benchmark (page last modified 23 Dec 2026) | 73 languages and 209 test sets of up to 400 clips: FLEURS (69 languages), Common Voice 17 (64) and 27 (23), VoxPopuli (16), MLS (7), IndicVoices (5) and single-language sets; 25 systems | Developer-run: published by the author of Telegram's tinyasr, whose model is on the board | Below |
| Model cards and papers | FLEURS, MLS, CoVoST 2, Common Voice | Vendor-reported | Below |

- Hugging Face track composition and Hindi scoring — [Source](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard)
- Voice Arena language boards — [Source](https://voicearena.com/stt-leaderboard); MISTT clip sources — [Source](https://research.getbluejay.ai/benchmarks/mistt/methodology)
- tinyasr benchmark scope and date — [Source](https://dkaraush.github.io/tinyasr/benchmark.html)

#### Hugging Face multilingual track, per dataset: German, French, Spanish

Every open model with a score in these languages, plus the five highest-ranked proprietary systems as reference rows. Source for every row: [Source](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard).

| Model | Weights | de FLEURS | de MCV | fr FLEURS | fr MCV | fr MLS | fr ESLO Telephony | fr Accueil UBS | es FLEURS | es MCV | es MLS |
|---|---|---|---|---|---|---|---|---|---|---|---|
| gemini/gemini-transcribe-1 | proprietary | 2.01 | 3.19 | 2.76 | 6.39 | 3.12 | 24.26 | 28.18 | 1.68 | 2.93 | 2.93 |
| openai/gpt-transcribe | proprietary | 2.33 | 3.34 | 3.26 | 6.48 | 3.86 | 24.04 | 25.69 | 1.98 | 3.11 | 3.14 |
| eesi-ai/nur-v1 | proprietary | 2.03 | 2.11 | 2.16 | 4.61 | 2.52 | 14.28 | 20.42 | 1.77 | 2.28 | 2.62 |
| microsoft/azure-speech-09-2026 | proprietary | 1.62 | 1.93 | 2.42 | 4.23 | 2.39 | 20.64 | 23.26 | 1.76 | 2.28 | 2.48 |
| assemblyai/assemblyai-stt-3-7 | proprietary | 2.0 | 1.99 | 2.27 | 4.73 | 2.25 | 15.13 | 20.22 | 1.81 | 2.09 | 2.82 |
| openai/whisper-large-v3 | open | 3.2 | 4.79 | 4.68 | 8.99 | 3.89 | 23.69 | 29.74 | 2.3 | 4.29 | 3.47 |
| hf-audio/omniasr-llm-7b-v2 | open | 3.67 | 5.05 | 5.14 | 7.29 | 3.28 | 42.8 | 43.62 | 2.94 | 4.0 | 3.19 |
| TheStageAI/thewhisper-large-v3-turbo | open | – | – | 3.9 | 6.02 | 3.33 | 16.07 | 22.36 | 2.51 | 3.2 | 2.84 |
| nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B | open | 2.62 | 2.96 | 3.11 | 5.28 | 3.01 | 21.95 | 29.4 | 2.35 | 3.12 | 2.98 |
| nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B-FP8 | open | 2.79 | 2.99 | 3.27 | 5.34 | 3.07 | 21.21 | 26.52 | 2.29 | 3.19 | 3.04 |
| SperoAI/odesa-1-pro | open | 2.18 | 2.37 | 2.76 | 5.94 | 3.1 | 18.98 | 22.86 | 1.85 | 2.41 | 3.06 |
| openai/whisper-large-v3-turbo | open | 3.67 | 8.58 | 4.76 | 10.08 | 4.21 | 23.32 | 31.79 | 2.72 | 4.99 | 3.84 |
| hf-audio/omniasr-llm-3b-v2 | open | 5.1 | 6.33 | 6.41 | 8.6 | 4.15 | 35.72 | 39.67 | 3.4 | 4.77 | 3.38 |
| hf-audio/omniasr-llm-1b-v2 | open | 5.2 | 6.54 | 7.27 | 9.09 | 4.41 | 35.29 | 38.35 | 3.77 | 5.01 | 3.75 |
| facebook/seamless-m4t-v2-large | open | 4.94 | 5.16 | 5.59 | 7.18 | 4.02 | 52.68 | 63.09 | 3.82 | 4.63 | 3.5 |
| TelegramMessenger/TinyASR | open | 5.86 | 7.5 | 8.01 | 12.56 | 8.33 | 32.18 | 32.14 | 4.88 | 7.94 | 6.9 |
| google/gemma-4-E4B-it | open | 5.7 | 9.47 | 7.24 | 13.14 | 9.3 | 38.25 | 33.12 | 3.71 | 7.98 | 7.21 |
| Qwen/Qwen3-ASR-1.7B-hf | open | 3.16 | 4.6 | 3.7 | 7.39 | 5.02 | 22.8 | 25.55 | 2.61 | 4.04 | 4.46 |
| hf-audio/omniasr-ctc-7b-v2 | open | 4.85 | 6.99 | 7.56 | 10.14 | 4.91 | 59.7 | 60.06 | 3.89 | 5.61 | 3.81 |
| hf-audio/omniasr-ctc-3b-v2 | open | 4.98 | 7.29 | 8.26 | 10.84 | 5.2 | 69.6 | 67.82 | 3.98 | 5.88 | 3.7 |
| hf-audio/omniasr-llm-300m-v2 | open | 7.78 | 10.21 | 10.7 | 11.85 | 6.7 | 44.1 | 48.71 | 5.3 | 7.3 | 4.62 |
| hf-audio/omniasr-ctc-1b-v2 | open | 7.18 | 9.61 | 10.55 | 13.27 | 6.86 | 88.71 | 60.22 | 5.26 | 7.4 | 4.16 |
| OpenMOSS-Team/MOSS-Transcribe-Diarize | open | 6.22 | 9.75 | 8.39 | 14.52 | 8.11 | 21.95 | 28.59 | 3.56 | 7.79 | 5.11 |
| hf-audio/omniasr-ctc-300m-v2 | open | 13.93 | 18.81 | 20.87 | 21.85 | 12.8 | 82.85 | 62.84 | 9.4 | 13.46 | 7.06 |
| ai-sage/GigaAM-Multilingual-v2 | open | – | – | 3.72 | 6.11 | 3.24 | 57.3 | 46.07 | – | – | – |
| Qwen/Qwen3-ASR-0.6B-hf | open | 5.33 | 7.97 | 6.55 | 10.61 | 8.31 | 30.5 | 32.19 | 4.14 | 6.39 | 6.63 |
| mistralai/Voxtral-Small-24B-2507 | open | 1.98 | 3.19 | 2.77 | 5.5 | 3.19 | 19.55 | 27.87 | 1.87 | 2.9 | 3.04 |
| microsoft/VibeVoice-ASR-HF | open | 7.42 | 20.82 | 10.76 | 23.56 | 6.79 | 65.41 | 56.5 | 3.58 | 11.59 | 4.59 |
| Trelis/streaming-transcription-1 | open | 6.63 | 14.63 | 7.91 | 16.14 | 7.77 | 47.75 | 38.48 | 3.99 | 11.0 | 5.98 |
| qvac/TranscribePsy2-0.6B | open | 3.39 | 4.02 | 4.35 | 6.23 | 4.02 | 19.59 | 26.08 | 2.58 | 3.38 | 3.76 |
| nvidia/nemotron-3.5-asr-streaming-0.6b | open | 8.44 | 9.44 | 9.03 | 10.95 | 7.37 | 49.15 | 46.35 | 4.23 | 6.93 | 5.17 |
| qvac/TranscribePsy2-0.6B (fast-gpu-asr) | open | 3.38 | 3.99 | 4.37 | 6.21 | 4.01 | 19.72 | 26.7 | 2.61 | 3.4 | 3.77 |
| OpenWhispr/ribbon-1 | open | 3.57 | 4.07 | 4.07 | 6.32 | 4.35 | 22.63 | 28.89 | 2.76 | 3.52 | 3.9 |
| moondream/parakeet-ultra | open | 3.49 | 4.07 | 4.07 | 6.32 | 4.32 | 23.18 | 27.17 | 2.66 | 3.57 | 3.97 |
| FluidVoice-Labs/fluid-speech-pro | open | 3.35 | 4.16 | 4.37 | 6.26 | 4.27 | 26.04 | 30.51 | 2.65 | 3.5 | 3.98 |
| qvac/TranscribePsy2-250M-EU-sub | open | – | – | 6.18 | 6.82 | 3.68 | 22.68 | 27.57 | – | – | – |
| mistralai/Voxtral-Mini-4B-Realtime-2602 | open | 4.87 | 7.81 | 8.03 | 9.2 | 5.47 | 41.35 | 32.09 | 2.8 | 5.02 | 4.74 |
| nvidia/parakeet-tdt-0.6b-v3 (fast-gpu-asr) | open | 4.09 | 3.95 | 4.54 | 6.24 | 4.82 | 36.09 | 34.89 | 3.11 | 3.45 | 4.28 |
| salesforce-sovereign-intelligence/SOV-Transcribe-1 | open | 3.07 | 5.17 | 3.43 | 7.55 | 4.14 | 20.65 | 24.76 | 2.15 | 3.72 | 4.45 |
| nvidia/canary-1b-v2 | open | 3.43 | 4.69 | 4.1 | 6.6 | 3.31 | 25.42 | 37.98 | 2.63 | 3.94 | 3.12 |
| nvidia/parakeet-tdt-0.6b-v3 | open | 4.16 | 4.07 | 4.55 | 6.37 | 4.96 | 33.96 | 33.95 | 3.25 | 3.53 | 4.36 |
| OpenLLM-France/Luciole-8B-Audio-1.0 | open | 3.7 | 3.82 | 3.61 | 5.5 | 2.95 | 30.71 | 39.96 | 2.66 | 3.4 | 3.97 |
| mistralai/Voxtral-Mini-3B-2507 | open | 3.25 | 5.29 | 3.75 | 7.78 | 5.88 | 24.97 | 27.33 | 2.51 | 4.36 | 4.85 |
| microsoft/Phi-4-multimodal-instruct | open | 3.61 | 4.24 | 3.71 | 6.9 | 4.09 | 31.31 | 43.83 | 2.86 | 4.04 | 4.09 |
| HojoAI/Hojo-ASR-Multi-V1 | open | 4.02 | 3.8 | 3.29 | 4.51 | 2.95 | 38.05 | 34.99 | 2.65 | 3.25 | 3.26 |
| ibm-granite/granite-speech-4.1-2b-nar | open | 4.86 | 3.78 | 6.09 | 6.4 | 3.58 | 62.91 | 72.2 | 3.6 | 3.96 | 3.33 |
| BuzzASR/spanish | open | – | – | – | – | – | – | – | 2.92 | 4.62 | 3.77 |
| BuzzASR/german | open | 4.53 | 5.46 | – | – | – | – | – | – | – | – |
| BuzzASR/french | open | – | – | 9.27 | 12.62 | 10.18 | 33.88 | 35.26 | – | – | – |

#### Hugging Face multilingual track, per dataset: Italian, Portuguese, Dutch, Polish

Source for every row: [Source](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard).

| Model | Weights | it FLEURS | it MCV | it MLS | pt FLEURS | pt MLS | nl FLEURS | nl MCV | nl MLS | pl FLEURS | pl MLS |
|---|---|---|---|---|---|---|---|---|---|---|---|
| gemini/gemini-transcribe-1 | proprietary | 0.84 | 2.88 | 5.47 | 2.15 | 4.12 | 2.74 | 2.4 | 7.28 | 2.71 | 3.95 |
| openai/gpt-transcribe | proprietary | 1.35 | 3.05 | 6.04 | 2.93 | 4.54 | 3.15 | 2.51 | 7.3 | 2.85 | 3.45 |
| eesi-ai/nur-v1 | proprietary | 0.97 | 2.09 | 4.72 | 2.41 | 3.89 | 2.77 | 1.93 | 5.14 | 4.46 | 3.51 |
| microsoft/azure-speech-09-2026 | proprietary | 0.94 | 1.84 | 4.0 | 2.45 | 3.43 | 2.85 | 1.67 | 4.19 | 2.29 | 2.27 |
| assemblyai/assemblyai-stt-3-7 | proprietary | 0.98 | 2.19 | 6.07 | 2.5 | 3.87 | 2.97 | 1.01 | 6.67 | – | – |
| openai/whisper-large-v3 | open | 2.28 | 4.86 | 6.39 | 3.5 | 6.37 | 4.36 | 4.11 | 4.82 | 4.25 | 3.38 |
| hf-audio/omniasr-llm-7b-v2 | open | 2.18 | 4.02 | 4.55 | 4.13 | 6.23 | 4.4 | 5.17 | 3.57 | 4.93 | 11.77 |
| TheStageAI/thewhisper-large-v3-turbo | open | – | – | – | 3.17 | 4.08 | – | – | – | – | – |
| nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B | open | 1.48 | 3.23 | 6.34 | 3.11 | 5.05 | 3.86 | 5.37 | 8.41 | 3.96 | 4.53 |
| nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B-FP8 | open | 1.5 | 3.18 | 6.22 | 3.09 | 5.16 | 4.0 | 5.81 | 8.41 | 3.99 | 4.19 |
| SperoAI/odesa-1-pro | open | 1.06 | 2.26 | 6.14 | 2.28 | 4.39 | 2.79 | 2.14 | 7.27 | – | – |
| openai/whisper-large-v3-turbo | open | 3.3 | 6.57 | 6.42 | 3.77 | 5.47 | 4.95 | 7.11 | 5.02 | 5.3 | 3.66 |
| hf-audio/omniasr-llm-3b-v2 | open | 2.68 | 5.05 | 5.48 | 4.67 | 8.99 | 5.63 | 6.06 | 4.41 | 6.37 | 11.9 |
| hf-audio/omniasr-llm-1b-v2 | open | 3.22 | 5.47 | 5.58 | 5.39 | 8.68 | 6.15 | 6.59 | 4.41 | 7.12 | 9.84 |
| facebook/seamless-m4t-v2-large | open | 3.19 | 4.55 | 6.18 | 6.82 | 7.06 | 6.15 | 5.47 | 6.24 | 7.77 | 5.75 |
| TelegramMessenger/TinyASR | open | 4.11 | 7.52 | 12.09 | 6.36 | 11.92 | 9.94 | 7.66 | 8.21 | 6.59 | 4.5 |
| google/gemma-4-E4B-it | open | 3.34 | 9.36 | 13.45 | 4.41 | 12.83 | 8.94 | 11.32 | 13.81 | 13.11 | 12.5 |
| Qwen/Qwen3-ASR-1.7B-hf | open | 2.15 | 4.62 | 9.5 | 3.69 | 8.63 | 6.42 | 5.46 | 11.79 | 11.77 | 14.29 |
| hf-audio/omniasr-ctc-7b-v2 | open | 3.31 | 5.7 | 5.11 | 5.45 | 7.54 | 6.59 | 10.23 | 5.14 | 6.77 | 12.17 |
| hf-audio/omniasr-ctc-3b-v2 | open | 3.29 | 6.38 | 5.59 | 5.53 | 7.54 | 7.0 | 9.14 | 6.45 | 7.86 | 5.1 |
| hf-audio/omniasr-llm-300m-v2 | open | 4.93 | 8.0 | 6.98 | 7.38 | 11.27 | 9.95 | 10.17 | 6.64 | 11.26 | 8.77 |
| hf-audio/omniasr-ctc-1b-v2 | open | 4.83 | 8.19 | 6.31 | 7.11 | 10.89 | 10.11 | 11.56 | 7.68 | 9.91 | 8.72 |
| OpenMOSS-Team/MOSS-Transcribe-Diarize | open | 4.09 | 10.04 | 11.44 | 4.92 | 9.56 | 12.5 | 17.3 | 13.76 | 13.93 | 8.3 |
| hf-audio/omniasr-ctc-300m-v2 | open | 9.3 | 15.25 | 10.08 | 13.38 | 15.2 | 20.83 | 21.67 | 12.38 | 20.9 | 8.87 |
| ai-sage/GigaAM-Multilingual-v2 | open | – | – | – | 4.35 | 6.93 | – | – | – | – | – |
| Qwen/Qwen3-ASR-0.6B-hf | open | 4.51 | 8.61 | 14.19 | 5.81 | 14.19 | 12.79 | 11.86 | 15.84 | 23.96 | 23.88 |
| mistralai/Voxtral-Small-24B-2507 | open | 1.29 | 3.11 | 5.85 | 2.47 | 5.07 | 3.24 | 3.25 | 5.62 | – | – |
| microsoft/VibeVoice-ASR-HF | open | 5.91 | 20.3 | 10.47 | 5.67 | 9.9 | 10.69 | 27.15 | 11.27 | 20.25 | 9.35 |
| Trelis/streaming-transcription-1 | open | 4.49 | 13.76 | 10.03 | 5.92 | 11.59 | 10.81 | 16.37 | 11.87 | 22.15 | 12.12 |
| qvac/TranscribePsy2-0.6B | open | 1.91 | 3.26 | 6.77 | 3.52 | 5.66 | 5.46 | 4.95 | 7.08 | 5.84 | 4.19 |
| nvidia/nemotron-3.5-asr-streaming-0.6b | open | 4.9 | 7.9 | 13.53 | 5.81 | 10.69 | 11.84 | 15.56 | 15.9 | 17.62 | 11.77 |
| qvac/TranscribePsy2-0.6B (fast-gpu-asr) | open | 1.88 | 3.25 | 6.79 | – | – | 5.42 | 4.97 | 7.05 | – | – |
| OpenWhispr/ribbon-1 | open | 1.96 | 3.36 | 7.31 | 3.65 | 5.82 | 5.84 | 4.7 | 9.56 | 5.83 | 4.74 |
| moondream/parakeet-ultra | open | 1.88 | 3.32 | 7.23 | 3.64 | 6.12 | 5.6 | 5.11 | 9.36 | 5.68 | 4.44 |
| FluidVoice-Labs/fluid-speech-pro | open | 1.89 | 3.28 | 7.32 | 3.53 | 6.22 | 5.54 | 5.55 | 9.36 | 5.55 | 4.41 |
| qvac/TranscribePsy2-250M-EU-sub | open | – | – | – | 4.57 | 6.34 | 6.32 | 5.6 | 4.61 | 8.39 | 4.5 |
| mistralai/Voxtral-Mini-4B-Realtime-2602 | open | 2.99 | 6.19 | 10.15 | 4.45 | 7.98 | 7.59 | 10.88 | 9.06 | – | – |
| nvidia/parakeet-tdt-0.6b-v3 (fast-gpu-asr) | open | 2.41 | 3.32 | 8.09 | 4.45 | 7.98 | 6.33 | 5.27 | 10.75 | 6.68 | 5.49 |
| salesforce-sovereign-intelligence/SOV-Transcribe-1 | open | 1.54 | 4.1 | 7.67 | 3.64 | 5.74 | 4.39 | 10.37 | 8.3 | – | – |
| nvidia/canary-1b-v2 | open | 2.36 | 4.54 | 7.49 | 4.17 | 8.34 | 5.26 | 5.57 | 9.33 | 6.36 | 7.07 |
| nvidia/parakeet-tdt-0.6b-v3 | open | 2.48 | 3.42 | 8.28 | 4.47 | 7.69 | 6.38 | 5.42 | 10.78 | 6.84 | 5.55 |
| OpenLLM-France/Luciole-8B-Audio-1.0 | open | 1.77 | 3.22 | 6.53 | 4.02 | 6.6 | 5.35 | 4.49 | 5.85 | – | – |
| mistralai/Voxtral-Mini-3B-2507 | open | 1.8 | 5.52 | 7.78 | 3.19 | 6.62 | 5.07 | 5.53 | 8.04 | – | – |
| FermionResearch/Phonon-2.5 | open | – | – | – | – | – | – | – | – | 8.74 | 5.85 |
| microsoft/Phi-4-multimodal-instruct | open | 1.74 | 3.84 | 7.23 | 2.98 | 6.88 | – | – | – | – | – |
| HojoAI/Hojo-ASR-Multi-V1 | open | 2.31 | 2.43 | 5.28 | 3.58 | 4.08 | – | – | – | – | – |
| ibm-granite/granite-speech-4.1-2b-nar | open | – | – | – | 5.26 | 7.71 | – | – | – | – | – |
| BuzzASR/dutch | open | – | – | – | – | – | 5.22 | 2.67 | 7.8 | – | – |
| BuzzASR/portuguese | open | – | – | – | 4.06 | 5.66 | – | – | – | – | – |
| BuzzASR/italian | open | 8.92 | 11.98 | 23.81 | – | – | – | – | – | – | – |

#### Hugging Face multilingual track, per dataset: Vietnamese, Chinese, Korean, Turkish, Urdu, Nepali, Armenian

Source for every row: [Source](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard).

| Model | Weights | vi FLEURS | vi MCV | zh FLEURS CER | zh AISHELL-1 CER | ko FLEURS CER | tr FLEURS | ur FLEURS | ne FLEURS | hy FLEURS | hy MCV |
|---|---|---|---|---|---|---|---|---|---|---|---|
| gemini/gemini-transcribe-1 | proprietary | 2.1 | 6.64 | 3.53 | 4.3 | 3.85 | 1.82 | 8.35 | 13.84 | 3.62 | 8.09 |
| openai/gpt-transcribe | proprietary | 3.46 | 7.35 | 3.15 | 2.93 | 4.2 | 2.49 | 23.42 | 23.12 | 7.23 | 12.21 |
| eesi-ai/nur-v1 | proprietary | 8.47 | 16.22 | 2.65 | 1.59 | 4.25 | 4.37 | 18.8 | 86.34 | – | – |
| microsoft/azure-speech-09-2026 | proprietary | 2.75 | 7.84 | 2.08 | 1.7 | 3.75 | 1.82 | 12.9 | – | – | – |
| assemblyai/assemblyai-stt-3-7 | proprietary | 4.53 | 8.24 | 2.46 | 2.08 | 3.99 | 3.24 | 10.71 | – | 45.28 | 50.39 |
| openai/whisper-large-v3 | open | 7.84 | 15.52 | 4.16 | 5.4 | 4.34 | – | 19.01 | 81.02 | 43.22 | 57.06 |
| hf-audio/omniasr-llm-7b-v2 | open | 8.31 | 19.02 | 6.49 | 5.87 | 5.57 | 5.35 | 11.36 | – | 3.61 | 10.13 |
| TheStageAI/thewhisper-large-v3-turbo | open | – | – | – | – | – | 3.71 | – | – | – | – |
| nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B | open | 5.66 | 21.73 | 4.51 | 1.8 | 4.62 | 6.53 | – | – | – | – |
| nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B-FP8 | open | 5.68 | 22.14 | 4.56 | 1.79 | 4.76 | 6.65 | – | – | – | – |
| SperoAI/odesa-1-pro | open | 3.34 | 8.32 | 2.53 | 2.55 | 4.01 | – | – | – | – | – |
| openai/whisper-large-v3-turbo | open | 8.65 | 16.28 | 4.84 | 6.15 | 4.51 | – | – | 83.71 | – | – |
| hf-audio/omniasr-llm-3b-v2 | open | 9.69 | 18.03 | 14.7 | 6.61 | 6.15 | 6.35 | 12.12 | – | 4.48 | 9.46 |
| hf-audio/omniasr-llm-1b-v2 | open | 10.31 | 17.78 | 9.59 | 7.21 | 6.54 | 6.85 | 12.83 | – | 4.85 | 9.76 |
| facebook/seamless-m4t-v2-large | open | 8.0 | 15.05 | 5.3 | 4.06 | 8.58 | 6.3 | 13.44 | – | 6.35 | 11.6 |
| TelegramMessenger/TinyASR | open | 5.73 | 5.95 | 6.09 | 5.01 | 5.01 | 5.16 | 11.23 | – | 5.25 | 8.52 |
| google/gemma-4-E4B-it | open | 9.29 | 22.3 | 11.04 | 16.89 | 6.35 | 5.17 | 16.1 | 27.1 | 29.21 | 43.17 |
| Qwen/Qwen3-ASR-1.7B-hf | open | 5.37 | 10.71 | – | – | – | 6.81 | – | – | – | – |
| hf-audio/omniasr-ctc-7b-v2 | open | 12.78 | 26.42 | 11.22 | 12.24 | 8.5 | 7.51 | 85.99 | – | 5.97 | 12.08 |
| hf-audio/omniasr-ctc-3b-v2 | open | 12.69 | 26.21 | 10.7 | 11.95 | 7.92 | 7.96 | 87.53 | – | 6.58 | 12.0 |
| hf-audio/omniasr-llm-300m-v2 | open | 12.3 | 18.01 | 8.13 | 7.18 | 7.84 | 8.81 | 15.15 | – | 7.02 | 12.04 |
| Reson8/Rumble-2-Flash | open | – | – | – | – | – | 5.74 | – | – | – | – |
| hf-audio/omniasr-ctc-1b-v2 | open | 17.86 | 33.82 | 15.48 | 15.37 | 10.37 | 11.13 | – | – | 9.8 | 16.92 |
| OpenMOSS-Team/MOSS-Transcribe-Diarize | open | 10.79 | 24.74 | 3.73 | 2.59 | 5.13 | 10.28 | 51.11 | – | – | – |
| hf-audio/omniasr-ctc-300m-v2 | open | 29.05 | 40.5 | 20.08 | 19.47 | 13.68 | 20.56 | – | – | 18.27 | 27.89 |
| Qwen/Qwen3-ASR-0.6B-hf | open | 8.22 | 16.21 | – | – | 5.45 | 13.42 | – | – | – | – |
| microsoft/VibeVoice-ASR-HF | open | 25.23 | 61.51 | 8.65 | 5.58 | 8.66 | 15.05 | – | 115.39 | – | – |
| Trelis/streaming-transcription-1 | open | 10.42 | 28.49 | 4.06 | 3.48 | 6.66 | 13.31 | – | – | – | – |
| nvidia/nemotron-3.5-asr-streaming-0.6b | open | 12.24 | 31.85 | 16.72 | 18.62 | 7.23 | 10.79 | – | – | – | – |
| mistralai/Voxtral-Mini-4B-Realtime-2602 | open | – | – | 6.75 | 14.19 | 5.67 | – | – | – | – | – |
| microsoft/Phi-4-multimodal-instruct | open | – | – | 4.92 | 2.49 | – | – | – | – | – | – |
| Metric-AI/OhanASR-v0.1 | open | – | – | – | – | – | – | – | – | 3.43 | 5.81 |
| Metric-AI/OhanASR-Streaming-v0.1 | open | – | – | – | – | – | – | – | – | 4.11 | 6.83 |
| BuzzASR/armenian | open | – | – | – | – | – | – | – | – | 8.72 | 3.78 |
| vinai/PhoWhisper-large | open | 6.32 | 8.14 | – | – | – | – | – | – | – | – |
| BuzzASR/mandarin | open | – | – | 17.48 | 22.19 | – | – | – | – | – | – |

#### Hugging Face multilingual track: every system with a Hindi, Urdu or Nepali score

Hindi, Urdu and Nepali are the only South Asian languages on the board. Hindi is the mean OI-WER of Monsoon (public) and a Voice Arena private set; Urdu and Nepali are FLEURS WER. Sorted by Hindi. Source for every row: [Source](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard).

| Model | Weights | Hindi (OI-WER) | Urdu (WER) | Nepali (WER) | Languages covered | RTFx |
|---|---|---|---|---|---|---|
| fonada/kapture-v3 | proprietary | 6.54 | – | – | 2/16 | – |
| assemblyai/assemblyai-stt-3-7 | proprietary | 6.74 | 10.71 | – | 14/16 | – |
| meta/muse-voice-transcribe | proprietary | 7.16 | 12.79 | – | 14/16 | – |
| eesi-ai/nur-v1 | proprietary | 8.27 | 18.8 | 86.34 | 15/16 | – |
| elevenlabs/scribe_v2 | proprietary | 8.45 | – | – | 8/16 | – |
| gemini/gemini-transcribe-1 | proprietary | 8.48 | 8.35 | 13.84 | 16/16 | – |
| openai/gpt-transcribe | proprietary | 8.59 | 23.42 | 23.12 | 16/16 | – |
| Trelis/tara | open | 8.62 | – | – | 1/16 | 68.31 |
| ai4bharat/indic-conformer-600m-multilingual | open | 8.78 | – | – | 1/16 | 7.68 |
| soniox/stt-async-v5 | proprietary | 8.96 | 9.7 | – | 13/16 | – |
| yoob/yoob-asr-pro-v1 | proprietary | 8.96 | 17.69 | – | 14/16 | – |
| TheStageAI/thewhisper-large-v3-turbo | open | 8.96 | – | – | 13/16 | 1067.62 |
| microsoft/azure-speech-09-2026 | proprietary | 9.14 | 12.9 | – | 14/16 | – |
| reson8/rumble-2 | proprietary | 9.32 | – | – | 13/16 | – |
| SperoAI/odesa-1-pro | open | 9.56 | – | – | 11/16 | 111.85 |
| nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B | open | 9.6 | – | – | 13/16 | 365.1 |
| nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B-FP8 | open | 9.99 | – | – | 13/16 | 354.31 |
| ARTPARK-IISc/SraVaani-1.0 | open | 11.38 | – | – | 1/16 | 184.07 |
| sprag/symphony | proprietary | 11.62 | 79.55 | – | 13/16 | – |
| Qwen/Qwen3-ASR-1.7B-hf | open | 12.74 | – | – | 13/16 | 375.41 |
| TelegramMessenger/TinyASR | open | 13.3 | 11.23 | – | 15/16 | 397.63 |
| nvidia/nemotron-3.5-asr-streaming-0.6b | open | 14.18 | – | – | 13/16 | 1003.69 |
| google/gemma-4-E4B-it | open | 14.31 | 16.1 | 27.1 | 16/16 | 122.35 |
| speechmatics/melia-1 | proprietary | 14.57 | 11.14 | – | 14/16 | – |
| Reson8/Rumble-2-Flash | open | 14.7 | – | – | 13/16 | 4951.58 |
| hf-audio/omniasr-llm-7b-v2 | open | 14.8 | 11.36 | 17.03 | 16/16 | 100.05 |
| Trelis/streaming-transcription-1 | open | 15.06 | – | – | 13/16 | 644.51 |
| hf-audio/omniasr-llm-1b-v2 | open | 15.14 | 12.83 | 18.74 | 15/16 | 123.31 |
| hf-audio/omniasr-llm-3b-v2 | open | 15.74 | 12.12 | 17.99 | 15/16 | 110.98 |
| speechmatics/enhanced | proprietary | 16.63 | 10.99 | – | 14/16 | – |
| Qwen/Qwen3-ASR-0.6B-hf | open | 18.57 | – | – | 13/16 | 371.38 |
| hf-audio/omniasr-llm-300m-v2 | open | 18.6 | 15.15 | 22.0 | 15/16 | 135.07 |
| bharatgenai/Shrutam-2 | open | 18.92 | – | – | 1/16 | 65.19 |
| udgamlabs/Shruti | open | 21.23 | – | – | 1/16 | 169.9 |
| mistralai/Voxtral-Small-24B-2507 | open | 22.26 | – | – | 8/16 | 92.02 |
| hf-audio/omniasr-ctc-7b-v2 | open | 22.58 | 85.99 | 21.0 | 15/16 | 323.11 |
| hf-audio/omniasr-ctc-3b-v2 | open | 24.85 | 87.53 | 21.77 | 15/16 | 608.8 |
| mistralai/Voxtral-Mini-3B-2507 | open | 25.26 | – | – | 8/16 | 160.34 |
| mistralai/Voxtral-Mini-4B-Realtime-2602 | open | 25.38 | – | – | 10/16 | 50.66 |
| hf-audio/omniasr-ctc-1b-v2 | open | 25.43 | 59.79 | 27.14 | 15/16 | 1034.37 |
| modulate/multilingual | proprietary | 29.62 | 18.98 | – | 11/16 | – |
| openai/whisper-large-v3 | open | 29.86 | 19.01 | 81.02 | 16/16 | 295.59 |
| hf-audio/omniasr-ctc-300m-v2 | open | 37.6 | 83.24 | 38.94 | 15/16 | 1699.44 |
| microsoft/VibeVoice-ASR-HF | open | 39.94 | – | 115.39 | 14/16 | 126.71 |
| openai/whisper-large-v3-turbo | open | 41.55 | 20.46 | 83.71 | 15/16 | 619.64 |
| BuzzASR/hindi | open | 45.7 | – | – | 1/16 | 61.75 |
| facebook/seamless-m4t-v2-large | open | 53.31 | 13.44 | 20.07 | 15/16 | 96.42 |
| OpenMOSS-Team/MOSS-Transcribe-Diarize | open | – | 51.11 | – | 13/16 | 212.82 |
| modulate/velma-2-stt-batch | proprietary | – | – | 80.93 | 5/16 | – |

#### Hindi and Indian-accent rows in the other general benchmarks

| Benchmark (metric) | Best commercial | Open models | Source |
|---|---|---|---|
| Voice Arena Hindi phone calls (OI-WER, private set, 42 systems; full table in section 3) | MAI-Transcribe-2.5 2.47; Sarvam Saaras v3 2.78; best closed systems labelled streaming: Gemini 3.5 Transcribe Live 3.94, Amazon Transcribe (Streaming) 5.21 | Indic-specific open weights: Bodhan AI Indic Transcribe Core 2.38 (rank 1) and Flex 3.00 (rank 5); SraVaani 5.74; SraVaani 1.5 6.15; koyal-hi-120m 7.87; koyal-indic-600m 12.09. General-purpose: TheWhisper Large v3 Turbo 5.59; Nemotron 3.5 Transcribe 5.97; Odesa-1-pro 6.65 (non-commercial ensemble); Qwen3-ASR 8.84; Trelis streaming-transcription-1 12.25 (streaming model, rank 41). Hosted Voxtral Mini Transcribe Realtime: 11.44 | [Source](https://voicearena.com/stt-leaderboard) |
| Voice Arena Indian English (Semantic WER, 66 systems) | Zoom Scribe v2.1 Pro 1.74; MAI-Transcribe-2 1.93; best closed system labelled streaming or realtime: ElevenLabs Scribe v3 Realtime 2.30 | Odesa-1-pro 1.73 (rank 1; weights public under CC-BY-NC-4.0); Cohere Transcribe 2 1.81; Cohere Transcribe 2 Nano 1.94; SOV-Transcribe-1 2.12; TheWhisper Large v3 Turbo 2.26; Voxtral-Small-24B 2.34; Qwen3-ASR 2.41; Nemotron 3.5 Transcribe 2.76; Parakeet 3.03; Canary 4.14; Trelis streaming-transcription-1 5.26 (streaming model); Nemotron 3.5 Streaming 5.98; omniASR-LLM-7B 13.34 | [Source](https://voicearena.com/stt-leaderboard) |
| Open ASR Leaderboard, English track, Monsoon en-IN column | yoob-asr-pro-v1 2.41 | Cohere Transcribe 2.0 2.75; TheWhisper large-v3-turbo 3.31; Qwen3-ASR-1.7B 3.5; Nemotron 3.5 Transcribe 3.63; Whisper large-v3 3.95; Parakeet TDT v3 4.14; Nemotron English streaming 4.44; Nemotron 3.5 streaming 7.3; Voxtral Mini 4B Realtime 8.86 | [Source](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard) |
| FLEURS Hindi, vendor-reported | – | Nemotron 3.5 streaming 6.81 at 1.12 s chunks and 8.13 at 80 ms (8.23 and 11.47 with language auto-detection); Nemotron 3.5 Transcribe 7.47; Voxtral Mini Transcribe 2.0 offline 10.33; TheWhisper large-v3-turbo 11.00; Voxtral Mini 4B Realtime 12.88 at 480 ms | Model cards (tables below) |
| FLEURS Bengali, vendor-reported | – | TheWhisper large-v3-turbo 14.07 | [Source](https://huggingface.co/TheStageAI/thewhisper-large-v3-turbo) |
| Code-switched Indian speech, vendor-reported | – | Nemotron 3.5 Transcribe: MUCS 2021 Hindi–English 19.28 WER, Bengali–English 35.46 | [Source](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B) |
| FLEURS Hindi, 100 paired clips, streaming systems only (run by Trelis, 11 Dec 2026) | Google gemini-transcribe-live-1 6.28; ElevenLabs scribe_v3_live 6.99 | Trelis streaming-transcription-1 14.42 at 480 ms chunks; Voxtral-Mini-4B-Realtime 22.01 at 480 ms delay | [Source](https://huggingface.co/Trelis/streaming-transcription-1) |
| Trelis internal Hindi sets, streaming mode (vendor-run) | Hindi and Hinglish code-switching, 100 clips, OIWER: ElevenLabs scribe_v3_live 9.63; gemini-transcribe-live-1 18.30 | Same set: Trelis 15.59; Voxtral-Mini-4B-Realtime 27.07. Hindi speech, 753 clips, OIWER: Nemotron 3.5 streaming 13.17 at 560 ms and 13.86 at 320 ms; Trelis 15.87. Hindi–English code-switching, 233 clips, WER: Trelis 20.73; Nemotron 3.5 streaming 34.21 at 560 ms and 34.25 at 320 ms | [Source](https://huggingface.co/Trelis/streaming-transcription-1) |
| tinyasr benchmark, Hindi on FLEURS / Common Voice 17 / Kathbath / GramVaani (400-clip subsets, developer-run; every South Asian row is in the tables below) | MAI Transcribe 2.5 6.92 / 7.38 / 8.59 / 19.99; Google Chirp 3 8.40 / 9.01 / 8.85 / 23.45 | tinyasr 10.37 / 10.83 / 11.40 / 30.97; omniASR-LLM-7B 10.85 / 15.91 / 14.30 / 35.66; Qwen3-ASR 1.7B 13.34 / 13.04 / 12.37 / 33.19; Whisper large-v3 27.51 / 31.46 / 27.51 / 51.85 | [Source](https://dkaraush.github.io/tinyasr/benchmark.html) |

- Conflict on one model's Hindi score: NVIDIA's card gives Monsoon Hindi OI-WER for Nemotron 3.5 Transcribe as 9.15 in its Open ASR table and 9.40 in its code-switching table, and the live board shows 9.6 for the mean of the public and private sets — [Source](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B) and [Source](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard)
- The same fine-tune against its base on the Hindi sets: TheWhisper large-v3-turbo 8.69 on Monsoon and 9.22 on the Voice Arena private set, against 40.79 and 42.31 for the original Whisper large-v3-turbo; mean over the track's eight languages at that version 4.31 against 9.94 (board v1.18.2, 9 December 2026) — [Source](https://huggingface.co/TheStageAI/thewhisper-large-v3-turbo)
- Models with no Hindi support: Cohere Transcribe 2.0 (14 languages: en, es, fr, de, it, pt, nl, pl, el, ar, ja, ko, vi, zh) — [Source](https://huggingface.co/CohereLabs/cohere-transcribe-2.0); Parakeet TDT 0.6B v3 (25 European languages) — [Source](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3); Kyutai STT (English and French) — [Source](https://huggingface.co/kyutai/stt-1b-en_fr); SenseVoice Small (Mandarin, Cantonese, English, Japanese, Korean) — [Source](https://huggingface.co/FunAudioLLM/SenseVoiceSmall)
- Bodhan AI's two models are on the Hub as `bodhan-ai/indic-transcribe-core` and `bodhan-ai/indic-transcribe-flex`: public repositories with automatic gating, licence tag "other" with a `Bodhan_AI_Open_Model_License.md` file, 1.22B parameters, 25 and 27 languages listed (English plus Indian languages). Neither is on the Hugging Face Open ASR board — [Source](https://huggingface.co/api/models/bodhan-ai/indic-transcribe-core) and [Source](https://huggingface.co/api/models/bodhan-ai/indic-transcribe-flex)
- Trelis streaming-transcription-1 (Apache-2.0; 2.04B parameters on the leaderboard, 2.35B by the Hub's file metadata; 20 languages including Hindi, with a Romanised Hinglish output mode; repository created 10 December 2026) is an incremental streaming model with 480 ms chunks. Voice Arena's CSV marks it as not open source, while the Hub repository is public and ungated — [Source](https://huggingface.co/Trelis/streaming-transcription-1) and [Source](https://huggingface.co/api/models/Trelis/streaming-transcription-1)
- Odesa-1 Pro's weights are public under CC-BY-NC-4.0 (non-commercial use only). It is an ensemble of several open-weight models with learned arbiters, and Spero sells a hosted API for it — [Source](https://huggingface.co/SperoAI/odesa-1-pro)

#### Bluejay MISTT, VoxPopuli per language (independent)

"Multilingual" is Bluejay's score over the non-English clips a system supports; the group column and the open-weights marking are mine. Reference rows are the six best commercial systems that cover all four non-English languages and the four best with partial coverage. Voxtral Small 2507's English figure is as published. Source for every row: [Source](https://research.getbluejay.ai/benchmarks/mistt/leaderboard).

| System | Mode | Group | Multilingual % (non-English clips) | Clips | English | German | French | Spanish | Italian |
|---|---|---|---|---|---|---|---|---|---|
| Qwen3.5 Omni Plus | batch | commercial, best six covering all four | 10.12 | 796 | 5.55 | 6.47 | 8.71 | 5.78 | 18.44 |
| Amazon Transcribe | batch | commercial, best six covering all four | 10.56 | 799 | 5.68 | 8.42 | 9.80 | 7.34 | 16.09 |
| Qwen3.5 Omni Flash | batch | commercial, best six covering all four | 10.67 | 795 | 5.80 | 7.57 | 9.92 | 6.20 | 18.21 |
| Qwen3 ASR Flash | batch | commercial, best six covering all four | 10.74 | 799 | 5.99 | 8.34 | 9.50 | 6.34 | 18.12 |
| Amazon Transcribe Turbo | batch | commercial, best six covering all four | 10.74 | 799 | 5.61 | 8.84 | 9.29 | 7.34 | 16.93 |
| Finch Global 1.0 | stream | commercial, best six covering all four | 11.04 | 799 | 6.44 | 9.21 | 9.38 | 6.94 | 18.14 |
| Ink Preview | stream | commercial, partial coverage | 9.78 | 399 | 8.14 | – | 11.65 | 8.17 | – |
| Ink-2 | stream | commercial, partial coverage | 9.79 | 399 | 8.14 | – | 11.65 | 8.19 | – |
| Ink-2 (semantic endpoint) | stream | commercial, partial coverage | 9.81 | 399 | 8.12 | – | 11.68 | 8.20 | – |
| Step-Audio 2.5 ASR Streaming | stream | commercial, partial coverage | 9.90 | 399 | 8.07 | – | 11.05 | 8.91 | – |
| Fluid Speech Pro | batch | open weights | 10.99 | 799 | 7.09 | 8.81 | 10.19 | 7.44 | 16.93 |
| Parakeet TDT 0.6B v3 (Together) | batch | open weights | 11.06 | 799 | 6.19 | 8.91 | 8.99 | 6.92 | 18.78 |
| Cohere Transcribe 2 | batch | open weights | 11.20 | 799 | 6.46 | 8.76 | 10.19 | 7.47 | 17.69 |
| Cohere Transcribe 2 Nano | batch | open weights | 11.59 | 799 | 6.73 | 9.36 | 10.70 | 7.78 | 17.91 |
| Nemotron 3.5 Transcribe 30B-A4B | batch | open weights | 11.79 | 799 | 6.78 | 10.17 | 10.42 | 7.51 | 18.67 |
| SOV-Transcribe-1 | batch | open weights | 12.00 | 799 | 6.73 | 11.04 | 10.82 | 7.67 | 18.31 |
| Rumble-2-Flash | batch | open weights | 12.51 | 799 | 6.40 | 11.36 | 11.12 | 8.25 | 19.07 |
| Voxtral Mini 3B (DeepInfra) | batch | open weights | 12.53 | 798 | 7.11 | 10.92 | 11.91 | 7.95 | 18.99 |
| Whisper-1 | batch | open weights | 13.41 | 799 | 7.07 | 10.67 | 13.23 | 8.08 | 21.05 |
| Whisper Large v3 (Together) | batch | open weights | 14.03 | 799 | 7.90 | 10.89 | 11.42 | 8.58 | 24.26 |
| Voxtral Small 2507 | batch | open weights | 14.89 | 792 | 64.68 | 17.43 | 14.15 | 9.09 | 20.28 |
| Voxtral Mini Realtime 2602 | stream | open weights | 15.33 | 799 | 7.31 | 13.02 | 14.37 | 10.02 | 23.38 |
| Whisper Large v3 Turbo (Groq) | batch | open weights | 15.99 | 799 | 9.33 | 16.93 | 11.96 | 10.23 | 25.20 |
| Whisper (fal) | batch | open weights | 16.24 | 799 | 6.98 | 13.07 | 12.84 | 10.55 | 27.49 |
| Whisper Large v3 Turbo (Telnyx) | batch | open weights | 17.50 | 798 | 9.26 | 25.45 | 11.79 | 10.38 | 25.15 |

#### FLEURS, 14 languages: cross-model table published by Cohere (vendor-run; CER for zh, ja, ko)

Source for every row: [Source](https://huggingface.co/CohereLabs/cohere-transcribe-2.0).

| Model | Group (as on the card) | Avg | en | es | fr | de | it | pt | nl | pl | el | ar | ja | ko | vi | zh |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| cohere-transcribe-2.0 | Open models, 1B parameters and above | 2.99 | 2.98 | 2.06 | 2.73 | 2.45 | 1.21 | 2.57 | 3.48 | 2.72 | 4.05 | 3.23 | 2.28 | 2.28 | 3.05 | 6.84 |
| Musci-ASR | Open models, 1B parameters and above | 7.74 | 3.60 | 3.01 | 4.98 | 4.46 | 2.90 | 4.17 | 7.98 | 13.46 | 30.75 | 9.76 | 6.76 | 2.85 | 5.46 | 8.21 |
| Nemotron-3.5-Transcribe-30B | Open models, 1B parameters and above | 5.75 | 3.13 | 2.45 | 3.93 | 3.69 | 1.69 | 3.44 | 4.47 | 4.61 | 26.36 | 5.58 | 4.05 | 3.12 | 6.03 | 8.00 |
| Qwen3-ASR-1.7B | Open models, 1B parameters and above | 6.83 | 3.06 | 2.73 | 4.10 | 3.93 | 2.31 | 3.70 | 6.86 | 12.04 | 26.95 | 9.02 | 5.28 | 2.67 | 5.57 | 7.39 |
| cohere-transcribe-03-2026 | Open models, 1B parameters and above | 5.33 | 5.54 | 3.32 | 4.29 | 4.05 | 2.50 | 4.18 | 5.64 | 5.25 | 7.86 | 7.27 | 4.05 | 3.78 | 6.26 | 10.68 |
| Voxtral-Small-24B | Open models, 1B parameters and above | 6.00 | 2.85 | 1.95 | 2.96 | 2.63 | 1.42 | 2.27 | 3.86 | 8.27 | 16.13 | 7.87 | 7.85 | 6.75 | 7.70 | 11.47 |
| whisper-large-v3 | Open models, 1B parameters and above | 5.31 | 3.95 | 2.53 | 5.01 | 3.77 | 2.09 | 3.37 | 5.39 | 4.49 | 11.11 | 9.50 | 4.61 | 2.69 | 8.17 | 7.61 |
| cohere-transcribe-2.0-nano | Open models below 1B parameters | 4.51 | 3.95 | 2.68 | 4.31 | 3.68 | 1.73 | 3.55 | 4.80 | 5.44 | 7.38 | 4.35 | 4.17 | 2.67 | 5.54 | 8.83 |
| thewhisper-large-v3-turbo | Open models below 1B parameters | 4.58 | 4.05 | 2.55 | 4.21 | 3.64 | 1.68 | 3.28 | 5.09 | 4.32 | 9.48 | 5.71 | 4.27 | 2.68 | 5.18 | 7.96 |
| parakeet-ultra | Open models below 1B parameters | – | 4.18 | 2.79 | 4.34 | 4.35 | 2.12 | 3.84 | 6.57 | 5.93 | 31.69 | – | – | – | – | – |
| Rumble-2-Flash | Open models below 1B parameters | 6.58 | 4.67 | 3.22 | 5.88 | 5.29 | 2.72 | 4.13 | 7.14 | 7.04 | 10.86 | 14.20 | 7.65 | 3.47 | 6.89 | 9.02 |
| parakeet-tdt-0.6b-v3 | Open models below 1B parameters | – | 4.84 | 3.43 | 4.81 | 5.01 | 2.75 | 4.60 | 7.49 | 7.14 | 34.76 | – | – | – | – | – |
| Qwen3-ASR-0.6B | Open models below 1B parameters | 11.82 | 4.11 | 4.35 | 6.97 | 6.43 | 4.98 | 5.91 | 13.98 | 24.44 | 48.13 | 17.99 | 8.50 | 3.28 | 8.68 | 7.73 |
| granite-5.0-470m-turboctc | Open models below 1B parameters | – | 4.60 | 3.99 | 6.01 | 4.98 | 3.33 | 6.42 | – | – | – | – | 5.00 | – | – | – |
| yoob ASR Pro v1 | APIs | 5.38 | 3.15 | 2.17 | 3.53 | 3.31 | 1.70 | 3.17 | 3.85 | 3.70 | 25.19 | 5.50 | 6.05 | 2.66 | 4.24 | 7.09 |
| Zoom Scribe v2.1 Pro | APIs | – | 2.80 | – | – | – | – | – | – | – | – | – | – | – | – | – |
| MAI-Transcribe-2.5 | APIs | 2.38 | 2.39 | 1.56 | 2.15 | 2.31 | 0.85 | 1.85 | 2.82 | 1.60 | 2.97 | 3.28 | 1.65 | 2.08 | 2.28 | 5.46 |
| Qwen3.1 ASR Flash | APIs | 4.81 | 1.64 | 1.01 | 3.14 | 3.61 | 1.44 | 1.46 | 5.88 | 6.59 | 21.39 | 8.42 | 0.89 | 1.77 | 4.85 | 5.18 |
| Voxtral Small Transcribe 3 | APIs | 2.80 | 2.44 | 1.59 | 2.27 | 2.18 | 0.88 | 1.96 | 3.07 | 2.09 | 3.54 | 3.90 | 2.63 | 2.50 | 3.39 | 6.72 |
| ElevenLabs Scribe v3 | APIs | 2.74 | 2.49 | 1.66 | 2.62 | 2.32 | 1.15 | 2.48 | 2.97 | 2.06 | 3.72 | 4.08 | 2.16 | 2.18 | 2.44 | 6.09 |
| Gemini 3.5 Transcribe | APIs | 3.24 | 2.86 | 1.72 | 3.19 | 2.69 | 0.91 | 2.14 | 3.57 | 2.84 | 6.20 | 3.75 | 3.15 | 2.48 | 2.49 | 7.33 |
| OpenAI gpt-transcribe | APIs | 3.54 | 2.94 | 2.02 | 3.47 | 2.98 | 1.52 | 2.95 | 3.81 | 3.01 | 4.64 | 4.95 | 3.84 | 2.53 | 3.55 | 7.35 |

#### FLEURS by latency setting: NVIDIA Nemotron 3.5 ASR Streaming (vendor-reported)

WER (CER for Japanese and Korean) at each chunk size, first with the language given and then with auto-detection. Source for every row: [Source](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b).

| Language | Tier | LangID 80 ms | 160 ms | 320 ms | 560 ms | 1.12 s | Auto-detect 80 ms | 160 ms | 320 ms | 560 ms | 1.12 s |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Spanish (es-US, es-ES) | Transcription-ready | 4.87 | 4.64 | 4.39 | 4.26 | 4.11 | 5.04 | 4.82 | 4.48 | 4.34 | 4.13 |
| Italian (it-IT) | Transcription-ready | 5.23 | 4.85 | 4.83 | 4.41 | 4.25 | 5.28 | 4.89 | 4.84 | 4.47 | 4.32 |
| Portuguese (pt-BR, pt-PT) | Transcription-ready | 6.29 | 6.10 | 5.81 | 5.65 | 5.48 | 6.41 | 6.19 | 5.82 | 5.57 | 5.47 |
| Hindi (hi-IN) | Transcription-ready | 8.13 | 7.97 | 7.41 | 7.05 | 6.81 | 11.47 | 10.83 | 9.88 | 9.26 | 8.23 |
| Korean (ko-KR) | Transcription-ready | 7.59 | 7.70 | 7.27 | 7.18 | 7.12 | 8.31 | 8.18 | 7.81 | 7.49 | 7.30 |
| English (en-US, en-GB) | Transcription-ready | 9.43 | 8.88 | 8.27 | 7.99 | 7.91 | 9.72 | 9.34 | 8.84 | 8.80 | 8.84 |
| German (de-DE) | Transcription-ready | 9.81 | 9.21 | 8.83 | 8.42 | 8.31 | 9.90 | 9.37 | 8.87 | 8.58 | 8.22 |
| French (fr-FR, fr-CA) | Transcription-ready | 10.97 | 10.60 | 9.79 | 9.45 | 9.03 | 11.03 | 10.60 | 9.84 | 9.46 | 9.02 |
| Russian (ru-RU) | Transcription-ready | 10.84 | 10.73 | 9.87 | 9.60 | 9.17 | 12.47 | 12.09 | 11.01 | 10.57 | 10.03 |
| Turkish (tr-TR) | Transcription-ready | 12.34 | 12.33 | 12.05 | 11.34 | 11.17 | 12.61 | 12.28 | 11.93 | 11.51 | 11.32 |
| Vietnamese (vi-VN) | Transcription-ready | 13.41 | 12.87 | 12.29 | 11.78 | 11.18 | 13.59 | 13.02 | 12.40 | 12.02 | 11.22 |
| Dutch (nl-NL) | Transcription-ready | 14.03 | 13.43 | 12.17 | 11.97 | 11.46 | 14.09 | 13.80 | 12.62 | 12.24 | 11.70 |
| Japanese (ja-JP) | Transcription-ready | 13.87 | 12.90 | 12.22 | 11.91 | 11.48 | 14.97 | 13.85 | 13.00 | 12.38 | 11.66 |
| Arabic (ar-AR) | Transcription-ready | 13.17 | 12.65 | 12.55 | 12.13 | 12.03 | 13.47 | 12.85 | 12.67 | 12.18 | 12.06 |
| Ukrainian (uk-UA) | Transcription-ready | 15.70 | 15.21 | 14.55 | 13.67 | 13.07 | 18.81 | 17.96 | 16.79 | 15.60 | 14.59 |
| Average | Transcription-ready | 10.38 | 10.00 | 9.49 | 9.12 | 8.84 | 11.14 | 10.67 | 10.05 | 9.63 | 9.21 |
| Polish (pl-PL) | Broad-coverage | 19.88 | 18.92 | 17.48 | 16.61 | 15.15 | 22.65 | 21.63 | 20.05 | 18.52 | 16.55 |
| Norwegian Bokmål (nb-NO) | Broad-coverage | 20.43 | 20.07 | 18.90 | 18.44 | 18.10 | 20.91 | 20.19 | 19.29 | 18.76 | 18.01 |
| Finnish (fi-FI) | Broad-coverage | 21.19 | 20.57 | 20.05 | 18.94 | 18.34 | 21.61 | 20.88 | 20.40 | 19.36 | 18.72 |
| Mandarin (zh-CN) | Broad-coverage | 20.56 | 20.22 | 20.03 | 19.51 | 19.28 | 22.45 | 21.07 | 20.59 | 20.40 | 19.87 |
| Czech (cs-CZ) | Broad-coverage | 24.18 | 23.20 | 22.41 | 21.04 | 20.41 | 25.81 | 25.12 | 23.68 | 22.55 | 21.45 |
| Bulgarian (bg-BG) | Broad-coverage | 24.50 | 23.58 | 22.80 | 21.70 | 20.53 | 28.28 | 27.22 | 25.54 | 24.05 | 21.84 |
| Slovak (sk-SK) | Broad-coverage | 25.08 | 24.14 | 23.73 | 22.51 | 21.28 | 27.59 | 26.06 | 25.61 | 24.15 | 22.68 |
| Swedish (sv-SE) | Broad-coverage | 25.61 | 24.85 | 23.63 | 22.72 | 22.17 | 26.28 | 25.56 | 24.18 | 23.57 | 22.53 |
| Croatian (hr-HR) | Broad-coverage | 27.92 | 27.09 | 25.79 | 24.92 | 23.97 | 32.13 | 31.20 | 29.65 | 28.95 | 27.46 |
| Romanian (ro-RO) | Broad-coverage | 31.52 | 30.93 | 29.04 | 27.77 | 25.90 | 34.22 | 33.26 | 30.97 | 29.84 | 26.88 |
| Estonian (et-EE) | Broad-coverage | 29.95 | 29.66 | 28.59 | 27.37 | 26.35 | 30.58 | 30.09 | 28.72 | 28.03 | 27.19 |
| Danish (da-DK) | Broad-coverage | 32.62 | 31.51 | 30.00 | 28.92 | 27.49 | 33.15 | 31.77 | 30.22 | 29.33 | 27.81 |
| Hungarian (hu-HU) | Broad-coverage | 32.70 | 32.03 | 30.92 | 29.72 | 28.68 | 33.40 | 32.39 | 31.49 | 30.20 | 29.18 |
| Average | Broad-coverage | 25.86 | 25.14 | 24.11 | 23.09 | 22.13 | 27.62 | 26.65 | 25.41 | 24.44 | 23.09 |

#### FLEURS by delay: Voxtral Mini 4B Realtime (vendor-reported)

Source for every row: [Source](https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602).

| Model | Delay | AVG | Arabic | German | English | Spanish | French | Hindi | Italian | Dutch | Portuguese | Chinese | Japanese | Korean | Russian |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Voxtral Mini Transcribe 2.0 | Offline | 5.90 | 13.54 | 3.54 | 3.32 | 2.63 | 4.32 | 10.33 | 2.17 | 4.78 | 3.56 | 7.30 | 4.14 | 12.29 | 4.75 |
| Voxtral Mini 4B Realtime 2602 | 480 ms | 8.72 | 22.53 | 6.19 | 4.90 | 3.31 | 6.42 | 12.88 | 3.27 | 7.07 | 5.03 | 10.45 | 9.59 | 15.74 | 6.02 |
| Voxtral Mini 4B Realtime 2602 | 160 ms | 12.60 | 24.33 | 9.50 | 6.46 | 5.34 | 9.75 | 15.28 | 5.59 | 11.39 | 10.01 | 17.67 | 19.17 | 19.81 | 9.53 |
| Voxtral Mini 4B Realtime 2602 | 240 ms | 10.80 | 23.95 | 8.15 | 5.91 | 4.59 | 8.00 | 14.26 | 4.41 | 9.23 | 7.51 | 13.84 | 15.17 | 17.56 | 7.87 |
| Voxtral Mini 4B Realtime 2602 | 960 ms | 7.70 | 20.32 | 4.87 | 4.34 | 2.98 | 5.68 | 11.82 | 2.46 | 6.76 | 4.57 | 8.99 | 6.80 | 14.90 | 5.56 |
| Voxtral Mini 4B Realtime 2602 | 2400 ms | 6.73 | 14.71 | 4.15 | 4.05 | 2.71 | 5.23 | 10.73 | 2.37 | 5.91 | 3.93 | 8.48 | 5.50 | 14.30 | 5.41 |

#### FLEURS, MLS and CoVoST per language: Parakeet TDT 0.6B v3 (vendor-reported, CC-BY-4.0)

Source for every row: [Source](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3).

| Language | FLEURS | MLS | CoVoST |
|---|---|---|---|
| Average WER ↓ | 11.97 | 7.83 | 11.98 |
| bg | 12.64 | – | – |
| cs | 11.01 | – | – |
| da | 18.41 | – | – |
| de | 5.04 | – | 4.84 |
| el | 20.70 | – | – |
| en | 4.85 | – | 6.80 |
| es | 3.45 | 4.39 | 3.41 |
| et | 17.73 | – | 22.04 |
| fi | 13.21 | – | – |
| fr | 5.15 | 4.97 | 6.05 |
| hr | 12.46 | – | – |
| hu | 15.72 | – | – |
| it | 3.00 | 10.08 | 3.69 |
| lt | 20.35 | – | – |
| lv | 22.84 | – | 38.36 |
| mt | 20.46 | – | – |
| nl | 7.48 | 12.78 | 6.50 |
| pl | 7.31 | 7.28 | – |
| pt | 4.76 | 7.50 | 3.96 |
| ro | 12.44 | – | – |
| ru | 5.51 | – | 3.00 |
| sk | 8.82 | – | – |
| sl | 24.03 | – | 31.80 |
| sv | 15.08 | – | 20.16 |
| uk | 6.79 | – | 5.10 |

#### FLEURS and CoVoST 2 per language: NVIDIA Nemotron 3.5 Transcribe (vendor-reported, OpenMDW-1.1)

Source for every row: [Source](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B).

| Language | Measure | FLEURS | CoVoST2 |
|---|---|---|---|
| Arabic | WER | 6.35 | 11.67 |
| Bulgarian | WER | 8.01 | – |
| Chinese | CER | 8.62 | 9.74 |
| Croatian | WER | 8.31 | – |
| Czech | WER | 5.14 | – |
| Danish | WER | 9.11 | – |
| Dutch | WER | 3.75 | 5.10 |
| English | WER | 3.35 | 6.72 |
| Estonian | WER | 9.01 | 15.26 |
| Filipino | WER | 18.28 | – |
| Finnish | WER | 6.27 | – |
| French | WER | 3.16 | 4.83 |
| German | WER | 2.73 | 2.98 |
| Greek | WER | 26.93 | – |
| Hebrew | WER | 20.97 | – |
| Hindi | WER | 7.47 | – |
| Hungarian | WER | 7.66 | – |
| Indonesian | WER | 14.51 | 42.26 |
| Italian | WER | 1.41 | 3.09 |
| Japanese | CER | 4.42 | 10.61 |
| Korean | CER | 2.78 | – |
| Latvian | WER | 8.37 | 18.50 |
| Lithuanian | WER | 12.47 | – |
| Maltese | WER | 16.41 | – |
| Norwegian | WER | 63.76 | – |
| Polish | WER | 3.81 | – |
| Portuguese | WER | 3.01 | 3.01 |
| Romanian | WER | 6.02 | – |
| Russian | WER | 3.80 | 2.47 |
| Slovak | WER | 5.28 | – |
| Slovenian | WER | 10.90 | 33.53 |
| Spanish | WER | 2.20 | 2.89 |
| Swedish | WER | 7.27 | 13.63 |
| Thai | CER | 7.34 | – |
| Turkish | WER | 6.75 | 19.27 |
| Ukrainian | WER | 5.88 | – |
| Vietnamese | CER | 2.90 | – |

#### FLEURS, 39 languages: TheWhisper large-v3-turbo (vendor-reported, CC-BY-4.0)

PyTorch weights, greedy decoding, 30-second window; mean over the 39 languages 7.08. Source for every row: [Source](https://huggingface.co/TheStageAI/thewhisper-large-v3-turbo).

| Language | Error rate % | Language | Error rate % | Language | Error rate % |
|---|---|---|---|---|---|
| Italian | 1.61 | Korean (CER) | 4.69 | Hungarian | 8.21 |
| Spanish | 2.49 | Vietnamese | 5.04 | Croatian | 8.42 |
| German | 2.86 | Slovak | 5.29 | Latvian | 8.67 |
| Indonesian | 3.06 | Romanian | 5.68 | Bulgarian | 8.76 |
| Portuguese | 3.22 | Finnish | 6.16 | Greek | 9.69 |
| English | 3.57 | Malay | 6.56 | Arabic | 9.97 |
| Turkish | 3.87 | Thai (CER) | 6.75 | Hindi | 11.00 |
| Polish | 4.06 | Estonian | 7.03 | Danish | 11.30 |
| French | 4.09 | Norwegian | 7.05 | Slovenian | 12.69 |
| Japanese (CER) | 4.17 | Czech | 7.13 | Persian | 12.72 |
| Russian | 4.20 | Swedish | 7.68 | Bengali | 14.07 |
| Ukrainian | 4.31 | Chinese (CER) | 7.74 | Lithuanian | 14.94 |
| Dutch | 4.44 | Tagalog | 7.79 | Maltese | 15.21 |

#### Other vendor-reported multilingual results for open models

| Model (licence) | FLEURS | Common Voice | MLS | CoVoST | Other |
|---|---|---|---|---|---|
| Qwen3-ASR-1.7B (Apache-2.0) | 4.90 over 12 languages; 6.62 over 20 (adds hi, id, ms, nl, pl, th, tr, vi); 12.60 over 30 | 9.18 (13 languages) | 8.55 (8 languages) | – | MLC-SLM 12.74; language identification accuracy 97.9% |
| Qwen3-ASR-0.6B (Apache-2.0) | 7.57 / 10.37 / 21.80 | 12.75 | 13.19 | – | MLC-SLM 15.84 |
| Whisper large-v3 (as measured by Qwen) | 5.27 / 6.85 / 8.16 | 10.77 | 8.62 | – | MLC-SLM 15.68; language identification 94.1% |
| Canary 1B v2 (CC-BY-4.0) | 8.40 over 25 languages | – | 7.27 over 6 | 8.85 over 13 | European languages |
| Parakeet TDT 0.6B v3 (CC-BY-4.0) | 11.97 average | – | 7.83 | 11.98 | 25 European languages |
| Omnilingual ASR 7B LLM-ASR (Apache-2.0) | CER 5.6 on 81 FLEURS languages (Whisper large-v3 22.6); CER 6.2 on FLEURS-102 (USM-M 6.5) | CER 6.4 on 76 Common Voice 22 languages (Whisper large-v3 55.6) | CER 2.4 on 8 languages (Whisper large-v3 2.0); WER 8.0 | – | CER of 10 or less for 1,237 of 1,570 evaluated languages (78%) |
| MMS 1B with language model (CC-BY-NC 4.0) | WER 18.7 on 54 FLEURS languages (Whisper large-v2 44.3) | – | – | – | Non-commercial licence |

- Qwen rows, language sets and the Whisper comparison — [Source](https://huggingface.co/Qwen/Qwen3-ASR-1.7B)
- Canary row — [Source](https://huggingface.co/nvidia/canary-1b-v2); Parakeet row — [Source](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3)
- Omnilingual ASR row — [Source](https://arxiv.org/abs/2511.09690); MMS row — [Source](http://www.jmlr.org/papers/volume25/23-1318/23-1318.pdf)
- NVIDIA reports 4.62% mean WER over seven languages of the multilingual Open ASR track for Nemotron 3.5 Transcribe, against 6.49% for Qwen3-ASR-1.7B (Dutch 5.96, French 3.92, German 2.81, Hindi 9.15, Italian 3.61, Portuguese 4.06, Spanish 2.82) — [Source](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B)
- NVIDIA's NIM documentation reports the same model through the NIM HTTP API on the leaderboard's multilingual sets, with the NVFP4 and FP8 profiles: German 2.96 / 2.90, French 4.27 / 4.19, Italian 3.64 / 3.59, Spanish 2.77 / 2.76, Portuguese 4.26 / 4.12, Dutch 5.52 / 5.41; average over the 16 test sets 3.94 / 3.87 — [Source](https://docs.nvidia.com/nim/speech/latest/reference/performances/asr/performance.html)
- The same page gives MLS WER for the older Riva Parakeet 1.1B RNNT multilingual model at its best-latency / best-throughput / offline settings (Spanish 7.19 / 5.26 / 3.83, French 11.41 / 9.10 / 6.36, German 11.29 / 9.16 / 7.09) and for Canary 1B offline (Spanish MLS 3.54, German MLS 5.18, French MLS 4.21) — [Source](https://docs.nvidia.com/nim/speech/latest/reference/performances/asr/performance.html)
- Cohere reports 7.05% WER on SwitchLingua code-switching (eight languages mixed with English) for Transcribe 2.0, 14.91% for Nano, and 19.96% on the Open Universal Arabic ASR Leaderboard — [Source](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)

#### tinyasr Multilingual ASR Benchmark (developer-run): 19 open models, 3 closed on-device engines and 3 cloud APIs under one protocol

- Record: published by the author of Telegram's tinyasr (a 60M-parameter on-device model, GPL-3.0), so it is developer-run. It compares that model in full-context mode (beam 4) with on-device, open-weight and cloud systems on 73 languages and 209 test sets, each a subset of up to 400 clips. The page was last modified on 23 December 2026 and read on 25 December 2026. Every cell carries WER and CER, and cells where romanised output was scored after uroman transliteration are marked. The page does not describe its text normaliser or how each comparison model was configured, and no harness was found in the repository — [Source](https://dkaraush.github.io/tinyasr/benchmark.html) and [Source](https://github.com/dkaraush/tinyasr)

System table. The average is over the sets each system was scored on (count in brackets), so averages are not comparable across rows. Speeds are the page's own measurements with the runtime it names. Source for every row: [Source](https://dkaraush.github.io/tinyasr/benchmark.html).

| System | Weights (my marking) | Parameters | Download | Average WER / CER (sets scored) | Speed, Samsung Fold7 | Speed, macOS M5 Pro (runtime) | Speed, RTX PRO 6000 Blackwell (runtime) |
|---|---|---|---|---|---|---|---|
| Telegram (tinyasr) | open (GPL-3.0) | ~60M | ~34 MB | 12.31 / 5.37 (209) | 38.7× (Samsung Fold7 (full beam=4, 6,233 clips)) | 120× (4 threads SIMD, full beam=4) | 1317× (Shipped en-ru-uk.tzf (INT4→bf16, beam=4, WER=8.5%, CUDA compiled)) |
| Google (MLKit Basic) | closed, on-device | ? | ~50 MB | 16.51 / 9.65 (80) | 12.5× (Samsung Fold7 AICore (en-US wav_auto, 500 clips)) | – | – |
| Apple (Speech) | closed, on-device | ? | ~182 MB | 29.48 / 10.76 (70) | – | 65.7× (Apple ANE (en_US)) | – |
| Apple (Dictation) | closed, on-device | ? | ~540 MB | 17.42 / 10.16 (114) | – | 34.4× (Apple ANE (en_US)) | – |
| Moonshine | open | 27-61M | ~120 MB | 18.18 / 11.63 (31) | – | 127× (MPS fp16, bs=16) | 1259× (bf16 batched, bs=32) |
| Whisper Tiny | open | 39M | 78 MB | 100.36 / 57.70 (197) | – | 124× (MLX fp16 (150 clips)) | 2072× (SDPA bf16, bs=150) |
| Whisper Base | open | 74M | 148 MB | 81.21 / 46.84 (197) | – | 103× (MLX fp16 (150 clips)) | 1069× (SDPA bf16, bs=150) |
| Whisper Small | open | 244M | 488 MB | 60.24 / 35.23 (197) | – | 65.5× (MLX fp16 (150 clips)) | 964× (SDPA bf16, bs=150) |
| OWSM v4 Base | open | 102M | 408 MB | 70.06 / 31.69 (206) | – | – | 2063× (bf16 batched, bs=150) |
| Whisper Large v3 | open | 1.55B | 3.1 GB | 33.82 / 19.51 (197) | – | 18.9× (MLX fp16 (50 clips)) | 260× (SDPA bf16, bs=64) |
| Whisper Large v3 Turbo | open | 809M | 1.6 GB | 41.77 / 26.73 (197) | – | 40.4× (MLX fp16 (50 clips)) | 481× (SDPA bf16, bs=150) |
| Cohere Transcribe 2 | open | 2.0B | 4.0 GB | 5.95 / 3.44 (60) | – | 71.9× (MPS fp16, bs=4 (40 clips)) | 254× (bf16, bs=16) |
| Cohere Transcribe 2 Nano | open | 450M | 900 MB | 8.05 / 4.66 (60) | – | 174× (MPS fp16, bs=8 (40 clips)) | 526× (bf16, bs=32) |
| Parakeet TDT 0.6B v3 | open | 600M | 1.2 GB | 12.62 / 4.76 (82) | – | 67.1× (parakeet-mlx (Apple Silicon)) | 631× (ONNX CUDA, bs=32) |
| omniASR-LLM-7B | open | 7.0B | 29.1 GB | 14.31 / 5.66 (209) | – | – | 17.8× (CUDA batched, bs=32) |
| omniASR-CTC-300M | open | 300M | 600 MB | 34.49 / 14.07 (209) | – | – | 909× (CUDA batched, bs=64) |
| Qwen3-ASR 1.7B | open | 1.7B | 3.5 GB | 14.09 / 6.20 (105) | – | 19.2× (qwen3-asr-mlx bf16 (40 clips)) | 261× (bf16 batched, bs=64) |
| Qwen3-ASR 0.6B | open | 600M | 1.2 GB | 22.10 / 9.55 (105) | – | 36.3× (qwen3-asr-mlx bf16 (40 clips)) | 315× (bf16 batched, bs=64) |
| GigaAM Multi v2 | open | 776M | 1.5 GB | 5.46 / 2.17 (66) | – | 31.3× (MPS (40 clips)) | 115× (CUDA fp16_encoder) |
| OWSM v4 Small | open | 370M | 1.5 GB | 54.75 / 23.79 (206) | – | – | 781× (bf16 batched, bs=64) |
| OWSM v4 Medium | open | 1.02B | 3.9 GB | 47.44 / 21.91 (206) | – | – | 352× (bf16 batched, bs=32) |
| SenseVoice-Small | open | 234M | 470 MB | 10.63 / 8.83 (20) | – | 104× (MPS batched) | 313× (CUDA batched, batch_size_s=600) |
| Google Chirp 3 | cloud API | Cloud | API | 11.91 / 6.30 (193) | – | – | – |
| MAI Transcribe 2.5 | cloud API | Cloud | API | 8.24 / 3.51 (184) | – | – | – |
| Voxtral Small Transcribe 3 | cloud API | Cloud | API | 30.46 / 20.09 (209) | – | – | – |

FLEURS by language: WER, and CER for Chinese, Japanese and Korean. Source for every row: [Source](https://dkaraush.github.io/tinyasr/benchmark.html).

| System | Weights | en | de | fr | es | it | pt | nl | pl | ru | tr | vi | id | ar | zh (CER) | ja (CER) | ko (CER) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Telegram (tinyasr) | open (GPL-3.0) | 7.77 | 7.67 | 8.82 | 5.74 | 4.88 | 6.53 | 11.35 | 6.98 | 5.11 | 7.55 | 6.78 | 5.89 | 5.03 | 9.97 | 7.71 | 5.51 |
| Google (MLKit Basic) | closed, on-device | 11.62 | 13.57 | 19.19 | 7.44 | 7.31 | 9.45 | 14.60 | 11.91 | 11.57 | 10.80 | 9.95 | 10.25 | – | 20.18 | 11.87 | 8.18 |
| Apple (Speech) | closed, on-device | 7.43 | 6.76 | 7.14 | 4.91 | 4.17 | 4.79 | – | – | – | – | – | – | – | 9.20 | 6.18 | 5.34 |
| Apple (Dictation) | closed, on-device | 12.12 | 13.72 | 16.27 | 7.60 | 6.08 | 8.04 | 16.90 | 12.80 | 10.75 | 12.67 | 10.85 | 7.51 | 19.06 | 11.72 | 9.52 | 8.47 |
| Moonshine | open | 12.04 | – | – | – | – | – | – | – | – | – | 9.39 | – | 14.73 | 16.35 | 11.88 | 8.66 |
| Whisper Tiny | open | 14.15 | 35.30 | 45.45 | 18.53 | 33.54 | 24.23 | 54.39 | 54.26 | 34.55 | 46.70 | 76.98 | 66.65 | 68.57 | 34.68 | 42.86 | 19.09 |
| Whisper Base | open | 11.67 | 21.49 | 26.29 | 10.73 | 17.16 | 12.42 | 38.10 | 33.42 | 20.18 | 29.80 | 45.61 | 35.52 | 48.27 | 21.57 | 25.52 | 12.89 |
| Whisper Small | open | 6.69 | 10.12 | 14.42 | 5.71 | 10.04 | 7.31 | 18.43 | 17.69 | 10.01 | 14.90 | 22.17 | 20.81 | 27.98 | 13.10 | 12.57 | 7.60 |
| OWSM v4 Base | open | 12.03 | 17.40 | 24.46 | 9.26 | 13.03 | 13.12 | 33.27 | 49.42 | 20.14 | 28.09 | 23.74 | 21.70 | 77.00 | 20.67 | 13.58 | 10.93 |
| Whisper Large v3 | open | 4.09 | 3.88 | 5.50 | 2.78 | 2.35 | 3.36 | 5.29 | 4.27 | 3.37 | 5.93 | 7.94 | 5.65 | 9.29 | 8.05 | 4.64 | 4.91 |
| Whisper Large v3 Turbo | open | 4.69 | 4.65 | 5.46 | 3.29 | 2.92 | 3.67 | 5.94 | 5.46 | 3.65 | 6.34 | 9.45 | 7.68 | 10.07 | 8.80 | 4.68 | 5.14 |
| Cohere Transcribe 2 | open | 3.31 | 2.73 | 3.08 | 2.43 | 1.31 | 2.42 | 3.52 | 2.63 | – | – | 3.57 | – | 3.42 | 7.15 | 2.33 | 4.04 |
| Cohere Transcribe 2 Nano | open | 4.42 | 4.00 | 4.71 | 3.02 | 2.02 | 3.27 | 5.06 | 5.53 | – | – | 7.17 | – | 4.51 | 9.29 | 4.29 | 4.70 |
| Parakeet TDT 0.6B v3 | open | 4.85 | 5.57 | 5.37 | 3.82 | 3.16 | 4.52 | 7.57 | 7.84 | 4.81 | – | – | – | – | – | – | – |
| omniASR-LLM-7B | open | 6.57 | 5.33 | 6.27 | 3.74 | 2.83 | 4.87 | 5.54 | 6.09 | 5.35 | 7.46 | 9.19 | 4.97 | 5.30 | 11.85 | 10.55 | 7.11 |
| omniASR-CTC-300M | open | 19.34 | 17.20 | 23.51 | 11.26 | 12.31 | 14.72 | 24.01 | 24.53 | 27.34 | 25.03 | 26.57 | 23.22 | 18.75 | 20.97 | 22.18 | 13.81 |
| Qwen3-ASR 1.7B | open | 3.35 | 3.95 | 4.40 | 3.19 | 2.63 | 3.68 | 7.05 | 12.48 | 4.41 | 8.79 | 5.82 | 4.96 | 9.69 | 6.45 | 5.24 | 4.67 |
| Qwen3-ASR 0.6B | open | 4.30 | 6.61 | 7.39 | 4.81 | 5.52 | 6.00 | 13.81 | 24.51 | 8.20 | 16.01 | 8.87 | 8.33 | 17.97 | 6.96 | 8.19 | 5.89 |
| GigaAM Multi v2 | open | 4.95 | 3.86 | 4.51 | 3.03 | 2.07 | 4.02 | 4.49 | 4.61 | 2.70 | – | – | – | – | – | – | – |
| OWSM v4 Small | open | 7.41 | 10.10 | 13.25 | 6.08 | 7.18 | 8.10 | 19.49 | 29.12 | 11.60 | 16.29 | 14.08 | 12.83 | 48.51 | 14.93 | 8.41 | 8.14 |
| OWSM v4 Medium | open | 5.92 | 7.62 | 10.98 | 4.71 | 5.16 | 6.09 | 13.59 | 20.70 | 8.19 | 12.45 | 11.66 | 9.40 | 37.14 | 12.76 | 6.89 | 7.09 |
| SenseVoice-Small | open | 7.73 | – | – | – | – | – | – | – | – | – | – | – | – | 8.33 | 7.38 | 8.45 |
| Google Chirp 3 | cloud API | 3.38 | 2.95 | 3.42 | 2.10 | 1.11 | 2.40 | 3.47 | 2.79 | 2.01 | 3.60 | 2.78 | 2.30 | 3.91 | 7.48 | 3.50 | 4.15 |
| MAI Transcribe 2.5 | cloud API | 2.68 | 2.37 | 2.56 | 1.98 | 1.00 | 1.84 | 2.92 | 1.93 | 1.73 | 2.79 | 2.75 | 2.10 | 3.38 | 5.63 | 1.75 | 3.60 |
| Voxtral Small Transcribe 3 | cloud API | 2.65 | 2.59 | 2.62 | 1.93 | 0.97 | 1.99 | 3.15 | 2.35 | 2.09 | 3.45 | 3.72 | 2.64 | 3.91 | 6.56 | 2.67 | 4.38 |

Common Voice 17 by language: WER, and CER for Chinese, Japanese and Korean. Source for every row: [Source](https://dkaraush.github.io/tinyasr/benchmark.html).

| System | Weights | en | de | fr | es | it | pt | nl | pl | ru | tr | vi | id | ar | zh (CER) | ja (CER) | ko (CER) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Telegram (tinyasr) | open (GPL-3.0) | 13.48 | 9.41 | 13.55 | 8.95 | 7.49 | 9.08 | 7.15 | 6.02 | 7.58 | 7.88 | 6.19 | 6.28 | 6.24 | 13.11 | 15.13 | 5.06 |
| Google (MLKit Basic) | closed, on-device | 22.32 | 15.87 | 24.38 | 11.24 | 10.67 | 11.82 | 6.86 | 10.56 | 15.29 | 11.72 | 13.17 | 9.94 | – | 25.99 | 19.79 | 11.94 |
| Apple (Speech) | closed, on-device | 11.67 | 7.52 | 10.83 | 6.39 | 5.41 | 5.66 | – | – | – | – | – | – | – | 12.18 | 14.60 | 6.37 |
| Apple (Dictation) | closed, on-device | 20.43 | 16.17 | 20.42 | 11.66 | 9.63 | 11.06 | 8.79 | 11.53 | 14.17 | 14.57 | 7.74 | 8.21 | 24.57 | 17.06 | 18.44 | 15.90 |
| Moonshine | open | 19.10 | – | – | – | – | – | – | – | – | – | 15.76 | – | 16.80 | 25.31 | 8.92 | 16.82 |
| Whisper Tiny | open | 29.44 | 43.58 | 55.25 | 38.25 | 54.54 | 57.59 | 47.23 | 48.83 | 49.09 | 63.74 | 87.56 | 70.01 | 102.44 | 48.42 | 54.81 | 38.11 |
| Whisper Base | open | 21.66 | 28.50 | 39.15 | 40.79 | 31.69 | 50.56 | 32.64 | 43.39 | 35.59 | 53.58 | 52.71 | 41.74 | 89.49 | 31.96 | 38.09 | 23.87 |
| Whisper Small | open | 14.89 | 21.35 | 20.01 | 17.11 | 18.48 | 14.27 | 16.39 | 18.31 | 17.14 | 21.69 | 29.21 | 24.56 | 44.11 | 23.97 | 26.82 | 14.57 |
| OWSM v4 Base | open | 19.29 | 20.26 | 23.25 | 14.87 | 20.17 | 28.97 | 24.81 | 39.61 | 24.10 | 36.83 | 29.93 | 25.36 | 76.70 | 23.92 | 26.36 | 22.76 |
| Whisper Large v3 | open | 8.50 | 6.35 | 10.13 | 4.87 | 5.07 | 9.95 | 4.34 | 6.40 | 5.17 | 8.73 | 41.83 | 6.87 | 13.10 | 17.41 | 14.72 | 6.17 |
| Whisper Large v3 Turbo | open | 10.36 | 7.29 | 10.75 | 5.30 | 6.39 | 13.55 | 6.80 | 6.68 | 5.73 | 15.09 | 34.12 | 8.97 | 23.10 | 13.52 | 15.72 | 6.64 |
| Cohere Transcribe 2 | open | 4.64 | 3.16 | 4.96 | 2.51 | 2.24 | 3.06 | 1.62 | 2.99 | – | – | 6.43 | – | 4.92 | 7.90 | 10.75 | 4.91 |
| Cohere Transcribe 2 Nano | open | 6.58 | 4.39 | 8.15 | 3.95 | 3.48 | 5.19 | 3.15 | 6.40 | – | – | 10.40 | – | 6.75 | 12.10 | 13.72 | 7.21 |
| Parakeet TDT 0.6B v3 | open | 6.66 | 5.32 | 7.77 | 3.68 | 3.59 | 7.78 | 4.74 | 1.69 | 6.45 | – | – | – | – | – | – | – |
| omniASR-LLM-7B | open | 10.63 | 5.32 | 8.08 | 4.58 | 4.68 | 6.59 | 4.92 | 5.95 | 7.49 | 13.38 | 14.73 | 11.54 | 7.61 | 10.82 | 16.97 | 10.42 |
| omniASR-CTC-300M | open | 31.03 | 20.90 | 24.95 | 15.24 | 17.42 | 22.95 | 20.84 | 22.78 | 33.32 | 38.54 | 33.49 | 33.32 | 26.19 | 22.10 | 28.50 | 19.58 |
| Qwen3-ASR 1.7B | open | 6.13 | 5.88 | 7.51 | 4.43 | 4.99 | 6.67 | 5.22 | 15.62 | 7.82 | 14.19 | 11.27 | 5.60 | 15.74 | 5.56 | 15.54 | 6.89 |
| Qwen3-ASR 0.6B | open | 8.58 | 9.33 | 12.04 | 6.59 | 8.71 | 10.16 | 12.07 | 28.05 | 13.41 | 22.83 | 16.35 | 9.22 | 26.40 | 6.96 | 18.95 | 8.99 |
| GigaAM Multi v2 | open | 7.03 | 4.12 | 6.51 | 3.56 | 3.61 | 3.96 | 2.57 | 3.20 | 2.09 | – | – | – | – | – | – | – |
| OWSM v4 Small | open | 13.48 | 12.12 | 14.97 | 8.75 | 10.53 | 10.85 | 13.77 | 19.51 | 17.83 | 23.16 | 20.71 | 14.62 | 47.31 | 16.76 | 19.95 | 14.95 |
| OWSM v4 Medium | open | 10.20 | 8.85 | 11.47 | 6.17 | 7.36 | 8.47 | 9.95 | 14.32 | 11.41 | 15.95 | 20.32 | 11.42 | 36.75 | 13.01 | 17.48 | 11.75 |
| SenseVoice-Small | open | 13.72 | – | – | – | – | – | – | – | – | – | – | – | – | 10.99 | 16.55 | 10.30 |
| Google Chirp 3 | cloud API | 8.92 | 5.80 | 7.46 | 4.03 | 2.91 | 4.83 | 3.18 | 4.61 | 4.18 | 5.98 | 8.09 | 3.24 | 6.24 | 10.53 | 14.01 | 5.79 |
| MAI Transcribe 2.5 | cloud API | 4.40 | 3.32 | 5.63 | 2.49 | 2.31 | 3.68 | 1.88 | 2.48 | 2.48 | 4.79 | 5.81 | 2.95 | 5.03 | 5.26 | 10.91 | 3.78 |
| Voxtral Small Transcribe 3 | cloud API | 4.95 | 3.22 | 5.22 | 2.09 | 2.26 | 3.71 | 1.99 | 3.92 | 2.78 | 5.84 | 10.75 | 4.93 | 8.43 | 7.61 | 9.43 | 4.72 |

MLS and VoxPopuli by language, with LibriSpeech test-other and AMI (individual headset) for English: WER. Source for every row: [Source](https://dkaraush.github.io/tinyasr/benchmark.html).

| System | Weights | MLS de | MLS fr | MLS es | MLS it | MLS pt | MLS nl | MLS pl | VoxPopuli en | VoxPopuli de | VoxPopuli fr | VoxPopuli es | VoxPopuli it | VoxPopuli nl | VoxPopuli pl | LibriSpeech other | AMI IHM |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Telegram (tinyasr) | open (GPL-3.0) | 7.75 | 8.80 | 6.61 | 18.25 | 10.54 | 9.85 | 5.27 | 9.49 | 12.80 | 10.19 | 9.22 | 17.19 | 19.43 | 8.21 | 8.30 | 27.70 |
| Google (MLKit Basic) | closed, on-device | 15.79 | 18.97 | 10.32 | 24.77 | 19.47 | 14.90 | 10.02 | 16.79 | 16.79 | 17.64 | 12.73 | 20.44 | 15.86 | 13.80 | 18.11 | 38.87 |
| Apple (Speech) | closed, on-device | 7.81 | 7.51 | 5.56 | 15.26 | 8.20 | – | – | 10.53 | 11.70 | 9.40 | 8.50 | 16.48 | – | – | 4.04 | 20.57 |
| Apple (Dictation) | closed, on-device | 17.56 | 18.50 | 9.80 | 21.66 | 21.01 | 18.34 | 15.16 | 15.77 | 19.81 | 18.28 | 12.64 | 19.99 | 19.93 | 14.09 | 15.90 | 31.82 |
| Moonshine | open | – | – | – | – | – | – | – | 11.26 | – | – | – | – | – | – | 7.54 | 26.88 |
| Whisper Tiny | open | 29.85 | 36.18 | 20.52 | 44.04 | 36.09 | 44.45 | 39.37 | 12.76 | 34.70 | 36.86 | 30.75 | 45.20 | 47.24 | 40.00 | 16.22 | 33.66 |
| Whisper Base | open | 22.23 | 25.50 | 14.85 | 32.54 | 23.09 | 30.92 | 25.43 | 10.43 | 24.09 | 23.69 | 13.63 | 36.27 | 31.43 | 25.78 | 11.50 | 29.31 |
| Whisper Small | open | 11.34 | 13.45 | 7.51 | 22.59 | 13.67 | 18.40 | 11.58 | 8.91 | 15.07 | 14.64 | 11.80 | 23.79 | 24.15 | 15.23 | 7.02 | 35.82 |
| OWSM v4 Base | open | 18.16 | 17.84 | 10.74 | 23.48 | 19.19 | 21.46 | 31.90 | 10.93 | 20.76 | 18.79 | 12.62 | 24.88 | 28.93 | 36.98 | 8.65 | 40.24 |
| Whisper Large v3 | open | 5.53 | 5.55 | 3.58 | 9.90 | 6.63 | 7.64 | 4.25 | 9.35 | 15.56 | 8.99 | 12.12 | 21.65 | 22.35 | 7.24 | 3.34 | 38.52 |
| Whisper Large v3 Turbo | open | 6.02 | 6.24 | 3.59 | 10.94 | 7.85 | 8.12 | 4.45 | 11.91 | 19.03 | 10.39 | 16.93 | 28.21 | 26.11 | 8.63 | 3.63 | 23.32 |
| Cohere Transcribe 2 | open | 3.49 | 3.62 | 2.04 | 6.67 | 3.48 | 5.54 | 2.97 | 8.09 | 8.41 | 7.53 | 6.85 | 13.68 | 10.21 | 6.16 | 2.64 | 12.30 |
| Cohere Transcribe 2 Nano | open | 4.64 | 4.92 | 2.91 | 8.77 | 4.69 | 6.36 | 4.71 | 8.34 | 9.18 | 8.12 | 7.28 | 14.26 | 10.92 | 6.81 | 3.23 | 14.73 |
| Parakeet TDT 0.6B v3 | open | 9.77 | 6.35 | 5.11 | 13.24 | 6.57 | 11.07 | 5.68 | 6.41 | 8.74 | 7.87 | 6.60 | 14.49 | 11.80 | 6.79 | 3.47 | 18.26 |
| omniASR-LLM-7B | open | 4.94 | 5.11 | 5.27 | 9.02 | 12.50 | 7.31 | 12.18 | 6.67 | 11.20 | 9.41 | 6.94 | 15.82 | 10.05 | 6.40 | 3.76 | 62.54 |
| omniASR-CTC-300M | open | 14.50 | 15.15 | 9.47 | 14.72 | 18.01 | 15.02 | 14.38 | 14.35 | 76.31 | 19.59 | 12.02 | 22.65 | 22.58 | 15.16 | 12.41 | 96.36 |
| Qwen3-ASR 1.7B | open | 6.52 | 5.76 | 4.18 | 14.31 | 7.60 | 11.80 | 15.39 | 6.38 | 11.07 | 8.76 | 7.62 | 16.51 | 13.95 | 13.64 | 3.25 | 17.55 |
| Qwen3-ASR 0.6B | open | 10.49 | 9.00 | 6.60 | 19.71 | 12.78 | 16.75 | 26.63 | 7.52 | 13.16 | 11.22 | 8.93 | 19.24 | 17.82 | 24.78 | 4.27 | 18.85 |
| GigaAM Multi v2 | open | 4.84 | 4.67 | 2.97 | 7.40 | 12.08 | 7.38 | 5.07 | 6.55 | 8.03 | 7.33 | 6.46 | 17.04 | 9.00 | 5.48 | 3.67 | 14.22 |
| OWSM v4 Small | open | 12.93 | 10.98 | 6.79 | 15.88 | 11.78 | 13.58 | 16.51 | 8.54 | 14.34 | 13.06 | 9.62 | 23.26 | 23.68 | 22.84 | 5.47 | 25.27 |
| OWSM v4 Medium | open | 8.77 | 8.74 | 5.07 | 13.53 | 9.19 | 10.98 | 11.96 | 7.16 | 13.32 | 11.01 | 8.19 | 20.01 | 16.99 | 15.23 | 4.18 | 31.82 |
| SenseVoice-Small | open | – | – | – | – | – | – | – | 10.36 | – | – | – | – | – | – | 7.26 | 19.75 |
| Google Chirp 3 | cloud API | 5.31 | 3.89 | 2.71 | 9.15 | 4.41 | 6.87 | 3.94 | 8.81 | 11.71 | 8.66 | 7.45 | 15.45 | 12.79 | 6.79 | 4.66 | 18.61 |
| MAI Transcribe 2.5 | cloud API | 3.25 | 3.30 | 2.25 | 6.34 | 3.46 | 6.14 | 2.67 | 8.84 | 10.65 | 8.08 | 7.31 | 15.95 | 12.40 | 6.50 | 3.08 | 17.75 |
| Voxtral Small Transcribe 3 | cloud API | 4.73 | 3.54 | 2.48 | 8.29 | 3.91 | 6.58 | 2.77 | 7.74 | 9.28 | 8.06 | 6.87 | 14.39 | 10.82 | 6.81 | 2.69 | 17.99 |

South Asian languages, WER: the open models with usable output and the three cloud systems. Source for every row: [Source](https://dkaraush.github.io/tinyasr/benchmark.html).

| Language | Test set (clips) | tinyasr | omniASR LLM 7B | omniASR CTC 300M | Qwen3-ASR 1.7B | Qwen3-ASR 0.6B | Whisper large-v3 | Whisper large-v3-turbo | OWSM v4 medium | MAI Transcribe 2.5 (cloud) | Chirp 3 (cloud) | Voxtral Small Transcribe 3 (cloud) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Hindi | FLEURS (400) | 10.37 | 10.85 | 32.75 | 13.34 | 18.98 | 27.51 | 30.26 | 27.88 | 6.92 | 8.40 | 8.32 |
| Hindi | Common Voice 17 (400) | 10.83 | 15.91 | 62.86 | 13.04 | 20.51 | 31.46 | 43.19 | 33.36 | 7.38 | 9.01 | 9.65 |
| Hindi | GramVaani (400) | 30.97 | 35.66 | 66.60 | 33.19 | 40.77 | 51.85 | 60.39 | 74.46 | 19.99 | 23.45 | 32.96 |
| Hindi | Kathbath (400) | 11.40 | 14.30 | 42.63 | 12.37 | 18.51 | 27.51 | 30.80 | 30.76 | 8.59 | 8.85 | 10.98 |
| Urdu | FLEURS (299) | 13.10 | 14.99 | 92.72 | – | – | 19.76 | 21.94 | 48.08 | 10.62 | 11.70 | 43.43 |
| Urdu | Common Voice 17 (400) | 13.32 | 15.27 | 34.73 | – | – | 22.02 | 26.64 | 39.33 | 12.57 | 31.88 | 47.80 |
| Bengali | FLEURS (400) | 14.45 | 15.56 | 33.59 | – | – | 75.32 | 92.30 | 31.52 | 10.89 | 12.76 | 11.68 |
| Bengali | Common Voice 17 (400) | 9.86 | 12.32 | 39.29 | – | – | 79.22 | 106.65 | 33.77 | 8.67 | 12.75 | 11.38 |
| Bengali | Common Voice 27 (400) | 10.36 | 13.19 | 39.99 | – | – | 99.35 | 118.66 | 34.30 | 8.68 | 14.93 | 11.89 |
| Bengali | IndicVoices (400) | 15.96 | 26.91 | 69.89 | – | – | 95.68 | 105.02 | 65.81 | 14.98 | 24.17 | 19.20 |
| Marathi | FLEURS (400) | 18.16 | 19.93 | 42.13 | – | – | 76.24 | 81.18 | 52.89 | 11.55 | 14.49 | 13.48 |
| Marathi | Common Voice 17 (400) | 18.13 | 21.20 | 44.78 | – | – | 76.97 | 81.30 | 52.75 | 14.49 | 16.49 | 15.17 |
| Tamil | FLEURS (400) | 25.00 | 27.01 | 52.19 | – | – | 46.99 | 70.69 | 46.37 | 15.66 | 22.89 | 20.68 |
| Tamil | Common Voice 17 (400) | 28.61 | 26.50 | 52.27 | – | – | 52.60 | 68.84 | 42.95 | 24.28 | 35.08 | 25.76 |
| Telugu | FLEURS (400) | 21.22 | 22.93 | 43.90 | – | – | 101.84 | 88.09 | 69.31 | 15.43 | 17.54 | 16.18 |
| Telugu | Common Voice 17 (49) | 36.26 | 47.25 | 67.03 | – | – | 110.99 | 98.35 | 80.22 | 36.81 | 40.11 | 35.71 |
| Kannada | FLEURS (400) | 19.01 | 15.73 | 30.59 | – | – | 65.93 | 66.26 | 72.29 | 12.34 | 15.13 | 13.46 |
| Malayalam | FLEURS (400) | 18.71 | 19.14 | 36.65 | – | – | 126.90 | 116.60 | 79.03 | 13.04 | 16.18 | 14.33 |
| Malayalam | Common Voice 17 (400) | 33.56 | 37.54 | 60.04 | – | – | 153.59 | 162.57 | 90.01 | 32.15 | 36.42 | 34.01 |
| Gujarati | FLEURS (400) | 17.56 | 16.13 | 28.76 | – | – | 55.89 | 81.56 | 56.59 | 12.68 | 13.41 | 13.95 |
| Gujarati | IndicVoices (400) | 21.42 | 33.53 | 75.15 | – | – | 71.74 | 104.20 | 115.35 | 18.63 | 22.04 | 17.98 |
| Punjabi | FLEURS (400) | 16.56 | 14.28 | 36.23 | – | – | 78.07 | 101.57 | 67.80 | 10.20 | 11.64 | 14.26 |
| Punjabi | Common Voice 17 (400) | 16.96 | 20.20 | 57.15 | – | – | 78.66 | 128.26 | 66.16 | 14.87 | 19.64 | 28.47 |
| Punjabi | Common Voice 27 (400) | 17.48 | 21.43 | 56.88 | – | – | 84.31 | 119.26 | 71.04 | 16.08 | 21.58 | 29.53 |
| Punjabi | IndicVoices (400) | 15.28 | 34.42 | 70.98 | – | – | 88.85 | 120.53 | 94.48 | 17.58 | 23.78 | 17.00 |
| Odia | FLEURS (400) | 19.67 | 23.67 | 53.46 | – | – | – | – | 165.32 | 15.96 | 19.49 | 18.47 |
| Odia | Common Voice 17 (400) | 24.36 | 30.60 | 52.29 | – | – | – | – | 191.28 | 25.98 | 67.80 | 41.24 |
| Odia | Common Voice 27 (400) | 25.47 | 34.79 | 62.42 | – | – | – | – | 159.99 | 27.46 | 39.21 | 35.72 |
| Odia | IndicVoices (400) | 32.13 | 87.34 | 98.12 | – | – | – | – | 257.14 | 31.25 | 75.16 | 52.77 |
| Assamese | FLEURS (400) | 19.53 | 21.44 | 46.76 | – | – | 112.06 | 138.54 | 51.17 | 15.98 | 22.90 | 95.66 |
| Assamese | Common Voice 17 (400) | 16.50 | 20.51 | 47.75 | – | – | 110.46 | 106.47 (r) | 56.98 | 18.03 | 34.03 | 92.61 |
| Assamese | Common Voice 27 (400) | 16.81 | 20.09 | 45.68 | – | – | 107.37 | 122.27 (r) | 53.57 | 18.17 | 33.55 | 94.06 |
| Assamese | IndicVoices (400) | 20.74 | 38.87 | 76.99 | – | – | 117.50 | 255.23 (r) | 95.90 | 29.94 | 140.74 | 108.76 |

The remaining systems on the same rows (closed on-device engines and small open models); "(r)" marks romanised output scored after transliteration. Source for every row: [Source](https://dkaraush.github.io/tinyasr/benchmark.html).

| Language | Test set (clips) | MLKit Basic | Apple Speech | Apple Dictation | Whisper tiny | Whisper base | Whisper small | OWSM v4 base | OWSM v4 small |
|---|---|---|---|---|---|---|---|---|---|
| Hindi | FLEURS (400) | 26.52 | 26.05 (r) | 30.92 | 131.73 (r) | 102.05 (r) | 67.55 | 48.65 | 34.81 |
| Hindi | Common Voice 17 (400) | 28.16 | 29.64 (r) | 32.73 | 161.34 (r) | 145.46 | 77.40 | 62.55 | 40.32 |
| Hindi | GramVaani (400) | 49.58 | 46.55 (r) | 51.64 | 171.70 (r) | 139.45 | 119.64 | 83.87 | 74.43 |
| Hindi | Kathbath (400) | 25.54 | 25.34 (r) | 29.75 | 122.53 (r) | 144.29 | 75.86 | 49.38 | 37.44 |
| Urdu | FLEURS (299) | – | 92.08 (r) | – | 85.40 | 55.32 | 40.23 | 77.05 | 55.41 |
| Urdu | Common Voice 17 (400) | – | 92.26 (r) | – | 92.50 | 70.74 | 41.92 | 69.65 | 49.53 |
| Bengali | FLEURS (400) | – | 71.39 (r) | – | 182.90 (r) | 150.85 (r) | 114.48 | 51.89 | 37.56 |
| Bengali | Common Voice 17 (400) | – | 69.33 (r) | – | 264.14 (r) | 173.52 (r) | 133.61 | 59.63 | 41.93 |
| Bengali | Common Voice 27 (400) | – | 67.17 (r) | – | 247.70 (r) | 176.83 (r) | 131.53 | 59.30 | 42.19 |
| Bengali | IndicVoices (400) | – | 58.81 (r) | – | 215.20 (r) | 193.78 | 155.74 | 77.43 | 64.84 |
| Marathi | FLEURS (400) | – | 38.13 (r) | – | 137.62 (r) | 126.37 (r) | 125.88 | 77.77 | 63.78 |
| Marathi | Common Voice 17 (400) | – | 34.02 (r) | – | 143.09 (r) | 130.15 (r) | 115.52 | 79.03 | 62.13 |
| Tamil | FLEURS (400) | – | 85.87 (r) | – | 135.92 | 100.32 | 75.28 | 73.87 | 53.30 |
| Tamil | Common Voice 17 (400) | – | 83.59 (r) | – | 156.22 | 98.89 | 73.78 | 63.03 | 49.51 |
| Telugu | FLEURS (400) | – | 61.06 (r) | – | 292.69 (r) | 158.39 (r) | 129.76 | 100.46 | 74.50 |
| Telugu | Common Voice 17 (49) | – | 65.93 (r) | – | 120.88 (r) | 166.48 | 129.12 | 112.09 | 84.07 |
| Kannada | FLEURS (400) | – | 37.68 (r) | – | 177.32 (r) | 157.39 | 100.00 | 86.90 | 79.95 |
| Malayalam | FLEURS (400) | – | 82.98 (r) | – | 215.42 (r) | 158.31 (r) | 197.72 | 105.50 | 87.73 |
| Malayalam | Common Voice 17 (400) | – | 89.34 (r) | – | 317.34 (r) | 170.31 | 198.04 | 115.04 | 99.55 |
| Gujarati | FLEURS (400) | – | 44.67 (r) | – | 125.77 (r) | 133.33 (r) | 118.79 | 81.58 | 64.68 |
| Gujarati | IndicVoices (400) | – | 48.19 (r) | – | 177.24 (r) | 169.40 | 155.80 | 114.92 | 92.98 |
| Punjabi | FLEURS (400) | – | 61.63 (r) | – | 144.23 (r) | 111.98 (r) | 122.24 | 137.39 | 79.47 |
| Punjabi | Common Voice 17 (400) | – | 55.69 (r) | – | 193.11 (r) | 135.35 (r) | 143.94 | 129.64 | 82.37 |
| Punjabi | Common Voice 27 (400) | – | 56.83 (r) | – | 168.70 (r) | 127.31 (r) | 130.88 | 147.86 | 87.02 |
| Punjabi | IndicVoices (400) | – | 59.84 (r) | – | 174.90 (r) | 157.55 | 147.48 | 167.81 | 110.25 |
| Odia | FLEURS (400) | – | 50.59 (r) | – | – | – | – | 200.96 | 207.21 |
| Odia | Common Voice 17 (400) | – | 48.51 (r) | – | – | – | – | 177.33 | 239.54 |
| Odia | Common Voice 27 (400) | – | 50.10 (r) | – | – | – | – | 179.99 | 255.46 |
| Odia | IndicVoices (400) | – | 61.60 (r) | – | – | – | – | 188.64 | 551.88 |
| Assamese | FLEURS (400) | – | – | – | 134.85 (r) | 137.88 (r) | 136.29 | 77.42 | 61.11 |
| Assamese | Common Voice 17 (400) | – | – | – | 165.15 (r) | 164.85 (r) | 160.68 | 77.68 | 64.62 |
| Assamese | Common Voice 27 (400) | – | – | – | 143.66 (r) | 148.05 (r) | 154.47 | 74.03 | 61.99 |
| Assamese | IndicVoices (400) | – | – | – | 167.63 | 178.81 (r) | 171.73 | 96.68 | 80.61 |

#### Picovoice (vendor-run): French, German, Italian, Spanish, Portuguese WER; Korean, Japanese, Mandarin CER

Open engines in these tables are Whisper (batch), NVIDIA Nemotron 3.5 ASR Streaming and Vosk. Source for every row: [Source](https://github.com/Picovoice/speech-to-text-benchmark).

**Picovoice – French – Batch Engines Word Error Rate**

| Engine | CommonVoice | Multilingual LibriSpeech | VoxPopuli | Average |
|:------------------------------:|:-----------:|:-------------------------:|:---------:|:-------:|
| Amazon Transcribe | 6.0% | 4.4% | 8.6% | 6.3% |
| Azure Speech-to-Text | 11.1% | 9.0% | 11.8% | 10.6% |
| Google Speech-to-Text | 14.3% | 14.2% | 15.1% | 14.5% |
| Whisper Large | 9.3% | 4.6% | 10.9% | 8.3% |
| Whisper Medium | 13.1% | 8.6% | 12.1% | 11.3% |
| Whisper Small | 19.2% | 13.5% | 15.3% | 16.0% |
| Whisper Base | 35.4% | 24.4% | 23.3% | 27.7% |
| Whisper Tiny | 49.8% | 36.2% | 32.1% | 39.4% |
| Picovoice Leopard | 15.9% | 19.2% | 17.5% | 17.5% |

**Picovoice – French – Streaming Engines Word Error Rate**

| Engine | CommonVoice | Multilingual LibriSpeech | VoxPopuli | Average |
|:------------------------------:|:-----------:|:-------------------------:|:---------:|:-------:|
| Amazon Transcribe Streaming | 9.7% | 7.7% | 10.7% | 9.4% |
| Azure Speech-to-Text Real Time| 11.5% | 8.9% | 13.1% | 11.2% |
| Google Speech-to-Text Streaming| 15.0% | 14.5% | 15.3% | 14.9% |
| Nemotron 3.5 ASR Streaming | 11.3% | 8.0% | 11.4% | 10.2% |
| Picovoice Cheetah | 10.6% | 7.5% | 11.1% | 9.7% |

**Picovoice – German – Batch Engines Word Error Rate**

| Engine | CommonVoice | Multilingual LibriSpeech | VoxPopuli | Average |
|:------------------------------:|:-----------:|:-------------------------:|:---------:|:-------:|
| Amazon Transcribe | 5.3% | 2.9% | 14.6% | 7.6% |
| Azure Speech-to-Text | 6.9% | 5.4% | 13.1% | 8.5% |
| Google Speech-to-Text | 9.2% | 13.9% | 17.2% | 13.4% |
| Whisper Large | 5.3% | 4.4% | 12.5% | 7.4% |
| Whisper Medium | 8.3% | 7.6% | 13.5% | 9.8% |
| Whisper Small | 13.8% | 11.2% | 16.2% | 13.7% |
| Whisper Base | 26.9% | 19.8% | 24.0% | 23.6% |
| Whisper Tiny | 39.5% | 28.6% | 33.0% | 33.7% |
| Picovoice Leopard | 8.2% | 11.6% | 23.6% | 14.5% |

**Picovoice – German – Streaming Engines Word Error Rate**

| Engine | CommonVoice | Multilingual LibriSpeech | VoxPopuli | Average |
|:------------------------------:|:-----------:|:-------------------------:|:---------:|:-------:|
| Amazon Transcribe Streaming | 6.1% | 6.5% | 11.6% | 8.1% |
| Azure Speech-to-Text Real Time| 6.4% | 5.1% | 13.4% | 8.3% |
| Google Speech-to-Text Streaming| 9.4% | 14.0% | 17.5% | 13.6% |
| Nemotron 3.5 ASR Streaming | 10.2% | 9.0% | 14.3% | 11.2% |
| Picovoice Cheetah | 7.3% | 7.6% | 13.3% | 9.4% |

**Picovoice – Italian – Batch Engines Word Error Rate**

| Engine | CommonVoice | Multilingual LibriSpeech | VoxPopuli | Average |
|:------------------------------:|:-----------:|:-------------------------:|:---------:|:-------:|
| Amazon Transcribe | 4.1% | 9.1% | 16.1% | 9.8% |
| Azure Speech-to-Text | 5.8% | 14.0% | 17.8% | 12.5% |
| Google Speech-to-Text | 5.5% | 19.6% | 18.7% | 14.6% |
| Whisper Large | 4.9% | 8.8% | 21.8% | 11.8% |
| Whisper Medium | 8.7% | 14.9% | 19.3% | 14.3% |
| Whisper Small | 15.4% | 20.6% | 22.7% | 19.6% |
| Whisper Base | 32.3% | 31.6% | 31.6% | 31.8% |
| Whisper Tiny | 48.1% | 43.3% | 43.5% | 45.0% |
| Picovoice Leopard | 13.0% | 27.7% | 22.2% | 21.0% |

**Picovoice – Italian – Streaming Engines Word Error Rate**

| Engine | CommonVoice | Multilingual LibriSpeech | VoxPopuli | Average |
|:------------------------------:|:-----------:|:-------------------------:|:---------:|:-------:|
| Amazon Transcribe Streaming | 4.9% | 10.8% | 20.7% | 12.1% |
| Azure Speech-to-Text Real Time| 5.9% | 14.2% | 19.4% | 13.2% |
| Google Speech-to-Text Streaming| 5.7% | 20.1% | 18.8% | 14.9% |
| Nemotron 3.5 ASR Streaming | 8.4% | 18.5% | 23.5% | 16.8% |
| Picovoice Cheetah | 7.7% | 13.2% | 17.7% | 12.9% |

**Picovoice – Spanish – Batch Engines Word Error Rate**

| Engine | CommonVoice | Multilingual LibriSpeech | VoxPopuli | Average |
|:------------------------------:|:-----------:|:-------------------------:|:---------:|:-------:|
| Amazon Transcribe | 3.9% | 3.3% | 8.7% | 5.3% |
| Azure Speech-to-Text | 6.3% | 5.8% | 9.4% | 7.2% |
| Google Speech-to-Text | 6.6% | 9.2% | 11.6% | 9.1% |
| Whisper Large | 4.0% | 2.9% | 9.7% | 5.5% |
| Whisper Medium | 6.2% | 4.8% | 9.7% | 6.9% |
| Whisper Small | 9.8% | 7.7% | 11.4% | 9.6% |
| Whisper Base | 20.2% | 13.0% | 15.3% | 16.2% |
| Whisper Tiny | 33.3% | 20.6% | 22.7% | 25.5% |
| Picovoice Leopard | 7.6% | 14.9% | 14.1% | 12.2% |

**Picovoice – Spanish – Streaming Engines Word Error Rate**

| Engine | CommonVoice | Multilingual LibriSpeech | VoxPopuli | Average |
|:------------------------------:|:-----------:|:-------------------------:|:---------:|:-------:|
| Amazon Transcribe Streaming | 5.2% | 4.8% | 8.7% | 6.2% |
| Azure Speech-to-Text Real Time| 6.4% | 6.1% | 9.4% | 7.3% |
| Google Speech-to-Text Streaming| 6.6% | 9.2% | 11.6% | 9.1% |
| Nemotron 3.5 ASR Streaming | 7.2% | 5.4% | 8.5% | 7.0% |
| Picovoice Cheetah | 7.5% | 5.5% | 9.8% | 7.6% |

**Picovoice – Portuguese – Batch Engines Word Error Rate**

| Engine | CommonVoice | Multilingual LibriSpeech | Average |
|:------------------------------:|:-----------:|:-------------------------:|:-------:|
| Amazon Transcribe | 5.4% | 7.8% | 6.6% |
| Azure Speech-to-Text | 7.4% | 9.0% | 8.2% |
| Google Speech-to-Text | 8.8% | 14.2% | 11.5% |
| Whisper Large | 5.9% | 5.4% | 5.7% |
| Whisper Medium | 9.6% | 8.1% | 8.9% |
| Whisper Small | 15.6% | 13.0% | 14.3% |
| Whisper Base | 31.2% | 22.7% | 27.0% |
| Whisper Tiny | 47.7% | 34.6% | 41.2% |
| Picovoice Leopard | 17.1% | 20.0% | 18.6% |

**Picovoice – Portuguese – Streaming Engines Word Error Rate**

| Engine | CommonVoice | Multilingual LibriSpeech | Average |
|:------------------------------:|:-----------:|:-------------------------:|:-------:|
| Amazon Transcribe Streaming | 6.2% | 9.4% | 7.8% |
| Azure Speech-to-Text Real Time| 7.5% | 8.7% | 8.1% |
| Google Speech-to-Text Streaming| 9.0% | 14.0% | 11.5% |
| Nemotron 3.5 ASR Streaming | 10.2% | 8.3% | 9.3% |
| Picovoice Cheetah | 8.1% | 10.3% | 9.2% |

**Picovoice – Korean – Streaming Engines Character Error Rate**

| Engine | CommonVoice | Zeroth Korean | Pansori | Average |
|:------------------------------:|:-----------:|:-------------:|:-------:|:-------:|
| Amazon Transcribe Streaming | 14.8% | 13.3% | 12.1% | 13.4% |
| Azure Speech-to-Text Real Time| 8.1% | 8.6% | 5.1% | 7.3% |
| Google Speech-to-Text Streaming| 32.0% | 33.7% | 13.5% | 26.4% |
| Vosk Small | 39.0% | 12.7% | 40.7% | 30.8% |
| Picovoice Cheetah | 7.0% | 3.7% | 6.5% | 5.7% |

**Picovoice – Japanese – Streaming Engines Character Error Rate**

| Engine | CommonVoice | JSUT Basic | Fleurs | Average |
|:-------------------------------:|:-----------:|:--------------:|:------:|:-------:|
| Amazon Transcribe Streaming | 23.2% | 10.0% | 10.7% | 14.6% |
| Azure Speech-to-Text Real-time | 16.6% | 7.6% | 6.2% | 10.1% |
| Google Speech-to-Text Streaming | 20.1% | 9.3% | 8.6% | 12.7% |
| Vosk Streaming Large | 23.6% | 7.1% | 17.5% | 16.1% |
| Vosk Streaming Small | 31.1% | 11.0% | 21.4% | 21.2% |
| Picovoice Cheetah | 14.1% | 8.6% | 7.8% | 10.2% |

**Picovoice – Mandarin – Streaming Engines Character Error Rate**

| Engine | CommonVoice | AISHELL-2 iOS | Fleurs | SpeechIO | Average |
|:-------------------------------:|:-----------:|:-------------:|:------:|:--------:|:-------:|
| Amazon Transcribe Streaming | 16.4% | 7.6% | 7.7% | 9.7% | 10.4% |
| Azure Speech-to-Text Real-time | 10.5% | 5.4% | 5.2% | 9.2% | 7.6% |
| Google Speech-to-Text Streaming | 17.1% | 8.9% | 9.0% | 20.7% | 13.9% |
| Vosk Streaming Large | 16.3% | 5.4% | 5.6% | 15.0% | 10.6% |
| Vosk Streaming Small | 29.5% | 10.4% | 13.4% | 25.2% | 19.6% |
| Paraformer Streaming | 16.4% | 6.2% | 6.7% | 5.3% | 8.7% |
| Picovoice Cheetah | 10.1% | 5.5% | 6.0% | 7.0% | 7.2% |

### Inferences

- Coverage and accuracy trade off sharply among open models. Whisper large-v3 covers all 16 languages and is the weakest per language (Hindi 29.86, Nepali 81.02 on the Hugging Face board); Cohere Transcribe 2.0 is the most accurate but covers 14 languages and no Indic language; Omnilingual ASR LLM 7B covers the most languages at moderate accuracy (Hindi 14.8, Urdu 11.36, Nepali 17.03) with a slow LLM decoder; TinyASR covers 15 of the 16 at 8.74% average error with a 60M-parameter model but is last of 91 on the English track (15.07%). No single open model is both broad and best.
- Stock Whisper numbers understate what the architecture can do in Hindi: the TheWhisper fine-tune of large-v3-turbo scores 8.96 on the Hugging Face Hindi column against 41.55 for the original, and is the best general-purpose open model on Voice Arena's Hindi phone calls (5.59).
- For a Hindi or Hinglish real-time agent the general benchmarks give three open streaming candidates with evidence: Nemotron 3.5 ASR Streaming (14.18 on the Hugging Face Hindi column; 6.81–8.13 on FLEURS by vendor measurement), Trelis streaming-transcription-1 (15.06 on the Hugging Face column, 12.25 on Voice Arena's Hindi calls, and the only one with a Romanised Hinglish mode), and TinyASR (13.3, with streaming-mode accuracy unpublished); Voxtral Mini 4B Realtime is far behind at 25.38. The gap between Nemotron's FLEURS and Monsoon numbers (read speech against conversational Indian audio) is the main caution. The Indic-specific models on the same boards (Bodhan Indic Transcribe Core 2.38 on Voice Arena; Trelis/tara 8.62 and AI4Bharat IndicConformer 8.78 on the Hugging Face board) are well ahead offline and belong to the Indic-specific research.
- Vendor FLEURS numbers are not comparable across cards: Qwen, Cohere, NVIDIA, Mistral and TheStage each use a different language subset and normaliser (Qwen alone publishes three subsets, 4.90 / 6.62 / 12.60; Hindi is 7.47 on NVIDIA's card, 10.33–12.88 on Mistral's and 11.00 on TheStage's, for different models and protocols). Only the Hugging Face per-dataset tables, MISTT, Cohere's single cross-model table and the developer-run tinyasr benchmark put several models under one protocol.
- Language auto-detection costs the multilingual streaming model 0.4–0.8 points on average across its 15 transcription-ready languages, and over 3 points in Hindi at 80 ms (8.13 → 11.47), so a deployment that knows the caller's language should pass it.
- On MISTT's German, French, Spanish and Italian clips the best open-weight models (Fluid Speech Pro 10.99, Parakeet TDT v3 11.06, Cohere Transcribe 2 11.20) are about one point behind the best commercial system with the same coverage (10.12), a much smaller gap than in Hindi.
- The tinyasr benchmark is the only source found that puts most open models on the same FLEURS, Common Voice, MLS and VoxPopuli subsets. There, Cohere Transcribe 2 is 0.3–0.7 points behind the best cloud system on FLEURS in English, German, French, Spanish, Italian and Portuguese, and within 0.6 points either way on Common Voice 17 and MLS; on VoxPopuli several open models are ahead of all three cloud systems (English: Qwen3-ASR 1.7B 6.38, Parakeet TDT v3 6.41, GigaAM Multi v2 6.55 against 7.74–8.84; German: GigaAM 8.03 and Cohere 8.41 against 9.28–11.71). In Hindi the best open results on FLEURS (tinyasr 10.37, Omnilingual LLM 7B 10.85, Qwen3-ASR 1.7B 13.34) are 3.5–6.4 points behind MAI Transcribe 2.5 (6.92). Each cell is a 400-clip subset scored by the developer of one of the models, so small differences are within sampling noise.

### Gaps

- SenseVoice, IBM Granite Speech 5.0 and Voxtral Small publish their multilingual results as images or not at all on their cards; no numeric FLEURS / Common Voice / MLS table could be extracted for them beyond their rows in the Hugging Face and Cohere tables.
- The MMS paper's Hindi row could not be parsed cleanly from the PDF and is omitted; Omnilingual ASR's per-language appendix (including Hindi) was not extracted.
- No CoVoST 2 numbers were found for Whisper large-v3-turbo, Qwen3-ASR, Voxtral Realtime, Kyutai or Moonshine, and no independent 2026 leaderboard reports CoVoST 2. Non-English VoxPopuli and MLS numbers for Whisper, Qwen3-ASR, Cohere and Parakeet under one protocol come only from the developer-run tinyasr benchmark, which has no Voxtral Realtime, Kyutai, Nemotron, Canary or Granite column.
- Moonshine's non-English models have no published WER table that was retrieved, and Moonshine has no Hindi model.
- The licence terms of Bodhan AI's Indic Transcribe models were not read: the repositories are gated, and accepting their terms is left to the user. Indian languages and test sets appear above only as rows of general multilingual benchmarks; the Indic test sets as benchmarks in their own right (Vistaar, IndicVoices, Kathbath, Svarah, Lahaja) are outside this note.
- No independent benchmark reports Hindi WER for the open streaming models at a stated latency setting. Streaming-mode Hindi figures with a stated chunk size are vendor numbers (NVIDIA and Mistral on FLEURS; Trelis on FLEURS and its internal sets), and TinyASR publishes no streaming-mode accuracy.
- The tinyasr benchmark page does not describe its text normaliser, language-hint settings or the decoding settings of the comparison models, and its harness was not found.

## 7. Efficiency benchmarks: GPU throughput (RTFx), CPU real-time factor, memory, and published concurrent streams per GPU

### Takeaway

Offline throughput is not a constraint for open models: on one H200 with batching, Cohere Transcribe 2.0 transcribes 8,718 seconds of audio per second and the fastest 0.15–0.6B models 14,000–28,000, while the LLM-decoder models (Qwen3-ASR 1.7B, Nemotron 3.5 Transcribe, Voxtral, Omnilingual LLM) run at about 100–840. For streaming, NVIDIA's own tables show about 2,000 concurrent real-time streams per H100 or L40S at 160 ms chunks with p95 latency under 160 ms for the Nemotron streaming models, and Kyutai states 400 per H100; no independent party has measured streams per GPU. On CPU the workable options are int8 Nemotron streaming through sherpa-onnx or ONNX Runtime (6.7–7.3× real time on 32 server cores, 0.37 s end-of-turn latency on a 4-core laptop), Moonshine, TinyASR (a 60M-parameter model at 120× real time on four laptop CPU threads), small Zipformer transducers, and faster-whisper or whisper.cpp for segment-at-a-time decoding.

### Cited Findings

#### Offline GPU throughput: Open ASR Leaderboard RTFx for every open model with a measurement (one H200, batch decoding)

Sorted by RTFx. Rows tagged `fast-gpu-asr` use an optimised inference engine for the same weights. Source for every row: [Source](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard); hardware and method — [Source](https://github.com/huggingface/open_asr_leaderboard).

| Model | Licence | Size (B params) | Avg WER (9 sets) | RTFx (H200, offline batch) | Board rank |
|---|---|---|---|---|---|
| Banafo/Kroko-ASR-XL-EN-Offline (fast-gpu-asr) | kroko-community-model-license-2.1 | 0.15 | 6.59 | 27988.46 | 44 |
| soundsgoodai/Zipformer-cr-ctc-transducer-XL-290M (fast-gpu-asr, transducer_modified_beam_search) | cc-by-nc-4.0 | 0.29 | 8.07 | 22109.49 | 74 |
| ibm-granite/granite-speech-5.0-470m-turboctc | apache-2.0 | 0.47 | 7.41 | 21434.51 | 68 |
| ibm-granite/granite-speech-5.0-470m-turboctc-nc | cc-by-nc-sa-4.0 | 0.47 | 6.98 | 21082.03 | 57 |
| qvac/TranscribePsy2-250M-EU-sub (fast-gpu-asr) | apache-2.0 | 0.25 | 7.86 | 20613.13 | 73 |
| CohereLabs/cohere-transcribe-2.0-nano | apache-2.0 | 0.46 | 5.77 | 20471.62 | 25 |
| qvac/TranscribePsy2-0.6B (fast-gpu-asr) | apache-2.0 | 0.63 | 6.01 | 17519.11 | 36 |
| nvidia/parakeet-tdt-0.6b-v2 (fast-gpu-asr) | cc-by-4.0 | 0.6 | 6.91 | 17254.19 | 54 |
| nvidia/parakeet-tdt-0.6b-v3 (fast-gpu-asr) | cc-by-4.0 | 0.6 | 6.95 | 14319.58 | 56 |
| CohereLabs/cohere-transcribe-2.0 | apache-2.0 | 2.15 | 4.97 | 8717.57 | 7 |
| Reson8/Rumble-2-Flash | apache-2.0 | 0.51 | 6.6 | 6338.31 | 46 |
| nvidia/parakeet-tdt-0.6b-v3 | cc-by-4.0 | 0.6 | 7.04 | 6321.9 | 60 |
| nvidia/parakeet-tdt-0.6b-v2 | cc-by-4.0 | 0.6 | 6.93 | 6148.32 | 55 |
| qvac/TranscribePsy2-250M-EU-sub | apache-2.0 | 0.25 | 7.85 | 5454.49 | 72 |
| qvac/TranscribePsy2-0.6B | apache-2.0 | 0.63 | 5.88 | 5078.92 | 27 |
| OpenWhispr/ribbon-1 | agpl-3.0 | 0.63 | 5.92 | 3979.48 | 29 |
| FluidVoice-Labs/fluid-speech-pro | cc-by-4.0 | 0.63 | 6.06 | 3690.47 | 37 |
| ai-sage/GigaAM-Multilingual-v2 | mit | 0.78 | 7.44 | 3056.93 | 69 |
| ibm-granite/granite-speech-4.1-2b-nar | apache-2.0 | 2.0 | 7.16 | 2112.58 | 65 |
| FermionResearch/Phonon-2.5-English | cc-by-4.0 | 0.6 | 7.05 | 2110.51 | 62 |
| FermionResearch/Phonon-2.5 | cc-by-4.0 | 0.6 | 7.16 | 1898.26 | 66 |
| nvidia/canary-1b-v2 | cc-by-4.0 | 1.0 | 8.43 | 1853.68 | 79 |
| Banafo/KrokoMusci | kroko-community-model-license-2.1 | 2.19 | 5.49 | 1717.06 | 16 |
| nvidia/nemotron-3.5-asr-streaming-0.6b | OpenMDW-1.1 | 0.64 | 11.09 | 1353.11 | 89 |
| TheStageAI/thewhisper-large-v3-turbo | cc-by-4.0 | 0.8 | 5.65 | 1210.76 | 21 |
| moondream/parakeet-ultra | cc-by-4.0 | 0.63 | 6.56 | 1198.43 | 42 |
| nvidia/nemotron-speech-streaming-en-0.6b | nvidia-open-model-license | 0.62 | 7.47 | 1115.95 | 71 |
| milk-labs/skim-0.5_cohere-transcribe-2.0-nano | apache-2.0 | 0.46 | 5.67 | 1089.08 | 22 |
| OpenLLM-France/Luciole-8B-Audio-1.0 | apache-2.0 | 8.69 | 8.73 | 999.2 | 80 |
| milk-labs/one-percent_cohere-transcribe-2.0 | apache-2.0 | 2.15 | 4.98 | 938.63 | 8 |
| SperoAI/odesa-1-mini | apache-2.0 | 2.04 | 5.53 | 928.94 | 19 |
| Qwen/Qwen3-ASR-1.7B-hf | apache-2.0 | 2.04 | 6.15 | 835.62 | 40 |
| openai/whisper-large-v3-turbo | mit | 0.8 | 8.75 | 808.92 | 81 |
| espnet/owsm_ctc_v4_1B | cc-by-4.0 | 1.0 | 9.26 | 783.3 | 83 |
| Musci-research/Musci-ASR-qwen-1019-hf | apache-2.0 | 2.04 | 5.7 | 774.69 | 24 |
| Qwen/Qwen3-ASR-0.6B-hf | apache-2.0 | 0.78 | 7.07 | 749.52 | 63 |
| Trelis/streaming-transcription-1 | Apache-2.0 | 2.04 | 9.26 | 721.3 | 84 |
| Nondual-Observer/Whisper-Large-v3-DOT-Cuckoo | cuckoo-non-commercial-research-1.0 | 1.54 | 8.16 | 686.44 | 75 |
| Edge0/ARK-ASR-0.6B | apache-2.0 | 1.15 | 6.75 | 664.56 | 48 |
| HojoAI/Hojo-ASR-V1.5 | apache-2.0 | 4.79 | 5.97 | 643.26 | 34 |
| salesforce-sovereign-intelligence/SOV-Transcribe-1 | apache-2.0 | 26.6 | 5.96 | 600.92 | 33 |
| SperoAI/odesa-1-fast | apache-2.0 | 26.6 | 5.83 | 597.38 | 26 |
| ibm-granite/granite-speech-5.0-2b | apache-2.0 | 2.31 | 6.68 | 548.43 | 47 |
| ibm-granite/granite-speech-4.1-2b | apache-2.0 | 2.0 | 7.03 | 546.84 | 59 |
| nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B | OpenMDW-1.1 | 33.69 | 6.13 | 472.62 | 39 |
| openai/whisper-large-v3 | apache-2.0 | 2.0 | 8.24 | 470.74 | 76 |
| TelegramMessenger/TinyASR | gpl-3.0 | 0.06 | 15.07 | 438.3 | 91 |
| nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B-FP8 | OpenMDW-1.1 | 33.69 | 6.12 | 417.56 | 38 |
| OpenMOSS-Team/MOSS-Transcribe-Diarize | apache-2.0 | 0.91 | 6.91 | 387.46 | 53 |
| voxnexusai/VoxNexus-ASR-en-24M-v1 | VoxNexus ASR Community License 1.0 | 0.02 | 8.38 | 360.36 | 78 |
| AISpeech/aispeech-ASR-1206-hf | apache-2.0 | 2.04 | 5.3 | 296.53 | 12 |
| ishiki-labs/ishiki-asr-1.0 | cc-by-4.0 | 13.31 | 5.02 | 281.09 | 9 |
| oruk/oruk-fourier-2b | cc-by-nc-4.0 | 2.04 | 5.52 | 254.07 | 18 |
| microsoft/VibeVoice-ASR-HF | mit | 8.0 | 9.54 | 217.89 | 87 |
| SpeedAudio261119/SpeedASR-v1-65M | apache-2.0 | 0.07 | 7.38 | 202.82 | 67 |
| mistralai/Voxtral-Mini-3B-2507 | apache-2.0 | 5.0 | 8.32 | 179.78 | 77 |
| voxnexusai/VoxNexus-ASR-en-24M-v1-streaming | VoxNexus ASR Community License 1.0 | 0.02 | 9.41 | 167.98 | 85 |
| google/gemma-4-E4B-it | apache-2.0 | 7.94 | 13.2 | 160.69 | 90 |
| hf-audio/omniasr-llm-7b-v2 | apache-2.0 | 7.81 | 9.51 | 145.14 | 86 |
| mistralai/Voxtral-Mini-4B-Realtime-2602 | apache-2.0 | 4.0 | 9.72 | 103.48 | 88 |
| mistralai/Voxtral-Small-24B-2507 | apache-2.0 | 24.0 | 7.44 | 101.46 | 70 |
| AISpeech/aispeech-ASR-pro-1212-hf | apache-2.0-and-cc-by-4.0-and-mit-and-nsclv1 | 20.39 | 4.7 | 83.23 | 2 |
| SperoAI/odesa-1-pro | cc-by-nc-4.0 | 99.83 | 4.96 | 46.02 | 6 |

#### Other published GPU throughput figures (vendor-reported unless marked independent)

| Model | Figure | Conditions | Source |
|---|---|---|---|
| Cohere Transcribe 2.0 / Nano | RTFx 4,310 / 8,120 (3,969 / 6,115 with word timestamps); 0.14 s for 60 s of audio | vLLM on one H100 (80 GB) with 128 concurrent long recordings; the latency figure is on one B200 with `fast-gpu-asr` | [Source](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) |
| NVIDIA Nemotron 3.5 Transcribe (30B) | Up to 2,238 s of audio per second; a 30 s recording returned in 0.13 s | NIM with optimised vLLM, one RTX PRO 6000 Blackwell Server Edition, NVFP4 with speculative decoding; these optimisations are not yet in the open-source release | [Source](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B) |
| NVIDIA Nemotron 3.5 Transcribe, NIM, FP8 profile | H100 SXM: 687 RTFx at 16 concurrent requests, maximum 2,690 at 1,024; H100 PCIe: 466 and 1,960 at 1,536; L40S: 36 at 16 | 30-second recordings, median of three runs, one GPU | [Source](https://docs.nvidia.com/nim/speech/latest/reference/performances/asr/performance.html) |
| NVIDIA Nemotron 3.5 Transcribe, NIM, NVFP4 profile | B200: 1,180 at 16 concurrent requests, maximum 4,380 at 1,280; RTX PRO 6000 Server Edition: 627 and 2,600 at 1,536 | Same method | [Source](https://docs.nvidia.com/nim/speech/latest/reference/performances/asr/performance.html) |
| Parakeet TDT 0.6B v2, NIM offline | H100: RTFX 208.9 with 1 stream, 2,210 with 32, 2,601 with 64; A100: 128.5 and 1,326 with 32; L40S: 158.3 and 1,631 with 32 | Riva client, one LibriSpeech utterance concatenated five times, average of three trials | [Source](https://docs.nvidia.com/nim/speech/latest/reference/performances/asr/performance.html) |
| Parakeet 1.1B CTC, NIM offline | H100: RTFX 303.6 with 1 stream, 3,331.5 with 32 | Same method | [Source](https://docs.nvidia.com/nim/speech/latest/reference/performances/asr/performance.html) |
| Whisper Large, NIM offline | H100: RTFX 90 with 1 stream, 370 with 32; A100: 60 and 234; L40S: 70 and 193.5 | Same method | [Source](https://docs.nvidia.com/nim/speech/latest/reference/performances/asr/performance.html) |
| Canary 1B, NIM offline | H100: RTFX 110 with 1 stream, 1,255 with 32 | Same method | [Source](https://docs.nvidia.com/nim/speech/latest/reference/performances/asr/performance.html) |
| TheWhisper large-v3-turbo (compiled engine) against original Whisper large-v3-turbo | Batch 1: H100 285.2 against 109.2; L40S 221.2 against 81.8; RTX 4090 250.3 against 157.6. Batched: H100 (64) 2,019 against 967; L40S (32) 926 against 539 | One GPU, one 10-minute file | [Source](https://huggingface.co/TheStageAI/thewhisper-large-v3-turbo) |
| Qwen3-ASR-0.6B | "2000 times throughput at a concurrency of 128" | Vendor statement; hardware not stated on the card | [Source](https://huggingface.co/Qwen/Qwen3-ASR-1.7B) |
| Kyutai STT 2.6B | Real-time factor 28–79 per dataset at batch size 32 | One H100, evaluation script comments | [Source](https://github.com/kyutai-labs/delayed-streams-modeling/blob/main/scripts/stt_evaluate_on_dataset.py) |
| Omnilingual ASR | CTC 300M: RTF 0.001, about 2 GiB VRAM; CTC 7B: 0.006, about 15 GiB; LLM 7B: 0.092, about 17 GiB | A100, batch 1, 30 s audio, BF16 | [Source](https://github.com/facebookresearch/omnilingual-asr) |
| SenseVoice Small | "More than 5 times faster than Whisper-Small and 15 times faster than Whisper-Large" | Vendor statement; the numbers are in an image | [Source](https://huggingface.co/FunAudioLLM/SenseVoiceSmall) |
| Whisper large-v3, self-hosted on one L4 (independent: ISSEN) | $0.044 per call hour; P50 490 ms, P90 688 ms | ISSEN benchmark configuration, 21 Dec 2026 | [Source](https://multilingualsttbench.com/) |
| Far-field board, one L4 at batch 1 (independent: Treble FFASR) | RTFx: FUTO asr4all-s 1,498.5; Granite 5.0 470M TurboCTC 516.5; Parakeet TDT v2 161.3; Parakeet TDT v3 149.9; TheWhisper large-v3-turbo 142.9; Cohere Nano 72.1; Cohere 2.0 39.0; Moonshine streaming small 35.2; Qwen3-ASR-1.7B 24.1; Nemotron 3.5 Transcribe 19.6; Whisper large-v3 18.2; Canary-Qwen 2.5B 1.6; Voxtral Mini 4B Realtime 1.2 | Single-utterance decoding, so far below batched throughput | [Source](https://huggingface.co/spaces/treble-technologies/ffasr) |
| Batched decoding on one RTX PRO 6000 Blackwell (tinyasr benchmark, developer-run) | Whisper tiny 2,072×; OWSM v4 base 2,063×; tinyasr 1,317×; Moonshine 1,259×; Whisper base 1,069×; Whisper small 964×; Omnilingual CTC 300M 909×; OWSM v4 small 781×; Parakeet TDT 0.6B v3 631×; Cohere Transcribe 2 Nano 526×; Whisper large-v3-turbo 481×; OWSM v4 medium 352×; Qwen3-ASR 0.6B 315×; SenseVoice-Small 313×; Qwen3-ASR 1.7B 261×; Whisper large-v3 260×; Cohere Transcribe 2 254×; GigaAM Multi v2 115×; Omnilingual LLM 7B 17.8× | Batch sizes from 16 to 150 and a different runtime per model (listed in the system table in section 6) | [Source](https://dkaraush.github.io/tinyasr/benchmark.html) |

- The Nemotron Transcribe NIM tables come with a stated caveat that they do not identify driver versions, host CPU and RAM, or the source of the audio clips, so they are not a reproducible configuration — [Source](https://docs.nvidia.com/nim/speech/latest/reference/performances/asr/performance.html)
- Speed factors and list prices of hosted open models on Artificial Analysis (for example Parakeet TDT 0.6B v3 on Together at 552× and $1.50 per 1,000 minutes; Whisper large-v3 on Groq at 227.7× and $1.85) are in the host table in section 3 — [Source](https://artificialanalysis.ai/speech-to-text)
- Hugging Face's published cost of one full evaluation run on rented H200 time at $5.00 per hour: English short-form $2.97 for Parakeet TDT 0.6B v3 and $4.98 for Qwen3-ASR-1.7B; multilingual $2.09 and $6.15 — [Source](https://github.com/huggingface/open_asr_leaderboard)

#### Published concurrent streams per GPU (all vendor-reported)

| Model | Published capacity | Conditions | Source |
|---|---|---|---|
| nvidia/nemotron-speech-streaming-en-0.6b | 560 concurrent streams at 320 ms chunks (buffered baseline: 180) | One H100; vendor post of 5 January 2026 | [Source](https://huggingface.co/blog/nvidia/nemotron-speech-asr-scaling-voice-agents) |
| nvidia/nemotron-speech-streaming-en-0.6b on Modal | 127 concurrent WebSocket clients with a stable median delay of 182 ms over a three-minute stream | 560 ms mode on one H100; reported in the same vendor post | [Source](https://huggingface.co/blog/nvidia/nemotron-speech-asr-scaling-voice-agents) |
| nvidia/nemotron-3.5-asr-streaming-0.6b | About 240 streams at 80 ms chunks and 2,400 at 1,120 ms (Parakeet RNNT 1.1B buffered: 14 and 400) | One H100; "real-time streams sustainable in parallel"; latency is median final-token latency | [Source](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b) |
| Nemotron ASR Streaming NIM (English and multilingual profiles) | Table below: on H100, 2,048 streams at server batch size 128 and 2,900 at 512 | 160 ms chunks, n-gram language model, Riva streaming client simulating real time, every stream replaying one LibriSpeech dev-clean utterance three times, averages of three trials | [Source](https://docs.nvidia.com/nim/speech/latest/reference/performances/asr/performance.html) |
| Parakeet 1.1B CTC NIM (English, base profile) | H100 low-latency mode: 64 streams at 36.1 ms average latency (p99 138 ms); high-throughput mode: 512 streams at 178.8 ms average (p99 1,106 ms) | Same client and method | [Source](https://docs.nvidia.com/nim/speech/latest/reference/performances/asr/performance.html) |
| Kyutai STT | 400 real-time streams on one H100; 64 simultaneous connections at 3× real time on one L40S (Rust server, batch size 64) | Vendor statements | [Source](https://kyutai.org/stt) and [Source](https://github.com/kyutai-labs/delayed-streams-modeling) |

NVIDIA Speech NIM, "Nemotron ASR Streaming": the largest stream count tested for each GPU and server batch size, with the latency reported at that load. The page defines the tabulated latency as the Riva client's overall latency of all responses, measured with interim results switched off. Source for every row: [Source](https://docs.nvidia.com/nim/speech/latest/reference/performances/asr/performance.html).

| GPU | Model profile | Server batch size | Largest stream count tested | Latency avg (ms) | p50 | p95 | p99 | Throughput (RTFX) |
|---|---|---|---|---|---|---|---|---|
| H100 | English (en-US) | 32 | 64 | 10.5 | 10.7 | 14.5 | 19.1 | 63.9 |
| H100 | English (en-US) | 128 | 2048 | 63.8 | 54.6 | 149.6 | 296.1 | 2024.0 |
| H100 | English (en-US) | 512 | 2900 | 93.0 | 54.0 | 400.3 | 648.2 | 2853.9 |
| H100 | Multilingual | 32 | 64 | 10.3 | 10.6 | 14.3 | 18.4 | 63.9 |
| H100 | Multilingual | 128 | 2048 | 51.0 | 45.1 | 114.8 | 242.2 | 2024.4 |
| H100 | Multilingual | 512 | 2900 | 83.9 | 50.3 | 301.3 | 596.5 | 2855.9 |
| A100 | English (en-US) | 32 | 64 | 16.5 | 17.2 | 24.0 | 31.4 | 63.9 |
| A100 | English (en-US) | 128 | 1536 | 1288.4 | 1199.9 | 2625.2 | 2889.0 | 1401.3 |
| A100 | English (en-US) | 512 | 1024 | 62.0 | 56.2 | 103.3 | 256.1 | 1016.4 |
| A100 | Multilingual | 32 | 64 | 16.3 | 16.7 | 23.3 | 29.5 | 63.9 |
| A100 | Multilingual | 128 | 1536 | 420.6 | 434.1 | 798.9 | 962.2 | 1481.7 |
| A100 | Multilingual | 512 | 1024 | 65.1 | 58.8 | 144.4 | 251.6 | 1016.6 |
| L40S | English (en-US) | 32 | 64 | 9.9 | 10.2 | 14.5 | 19.0 | 63.9 |
| L40S | English (en-US) | 128 | 2048 | 68.0 | 51.3 | 158.9 | 261.4 | 2017.1 |
| L40S | English (en-US) | 512 | 512 | 30.1 | 28.6 | 42.9 | 68.0 | 510.3 |
| L40S | Multilingual | 32 | 64 | 10.8 | 11.1 | 14.9 | 20.6 | 63.9 |
| L40S | Multilingual | 128 | 2048 | 61.5 | 54.0 | 136.2 | 237.2 | 2022.6 |
| L40S | Multilingual | 512 | 512 | 28.8 | 28.2 | 38.8 | 62.9 | 510.3 |
| DGX Spark | English (en-US) | 32 | 64 | 22.5 | 22.6 | 31.8 | 38.1 | 63.9 |
| DGX Spark | English (en-US) | 128 | 1024 | 1517.4 | 1397.8 | 3069.3 | 3296.7 | 921.2 |
| DGX Spark | English (en-US) | 512 | 512 | 83.6 | 84.9 | 111.7 | 147.3 | 508.1 |
| DGX Spark | Multilingual | 32 | 64 | 21.9 | 22.7 | 31.8 | 41.0 | 63.9 |
| DGX Spark | Multilingual | 128 | 1024 | 1225.0 | 1141.0 | 2432.4 | 2564.6 | 940.7 |
| DGX Spark | Multilingual | 512 | 1024 | 132.1 | 128.3 | 178.1 | 274.0 | 1009.3 |
| B200 | English (en-US) | 32 | 64 | 11.6 | 11.3 | 15.2 | 20.5 | 63.9 |
| B200 | English (en-US) | 128 | 2048 | 45.1 | 41.3 | 78.9 | 167.7 | 2018.0 |
| B200 | English (en-US) | 512 | 3200 | 125.2 | 79.7 | 393.6 | 882.3 | 3124.3 |
| B200 | Multilingual | 32 | 64 | 11.5 | 11.4 | 14.1 | 22.7 | 63.9 |
| B200 | Multilingual | 128 | 2048 | 42.5 | 33.0 | 109.8 | 261.4 | 2017.1 |
| B200 | Multilingual | 512 | 3560 | 134.9 | 105.1 | 355.0 | 624.8 | 3462.8 |
| B300 | English (en-US) | 32 | 64 | 13.1 | 13.0 | 16.1 | 24.8 | 63.9 |
| B300 | English (en-US) | 128 | 2048 | 61.4 | 52.2 | 137.0 | 310.7 | 1989.1 |
| B300 | English (en-US) | 512 | 2900 | 114.4 | 69.7 | 409.3 | 629.4 | 2796.5 |
| B300 | Multilingual | 32 | 64 | 12.5 | 12.4 | 15.4 | 24.4 | 63.9 |
| B300 | Multilingual | 128 | 2048 | 44.1 | 37.2 | 98.2 | 205.1 | 1991.9 |
| B300 | Multilingual | 512 | 2816 | 165.4 | 58.7 | 609.6 | 2401.3 | 2707.1 |
| RTX 6000 Pro | English (en-US) | 32 | 64 | 9.5 | 9.7 | 13.1 | 16.5 | 64.0 |
| RTX 6000 Pro | English (en-US) | 128 | 2048 | 37.4 | 29.5 | 92.1 | 238.6 | 2026.0 |
| RTX 6000 Pro | English (en-US) | 512 | 3560 | 159.8 | 134.1 | 366.2 | 781.0 | 3478.2 |
| RTX 6000 Pro | Multilingual | 32 | 64 | 9.2 | 9.4 | 12.5 | 16.4 | 64.0 |
| RTX 6000 Pro | Multilingual | 128 | 2048 | 34.6 | 25.4 | 94.5 | 253.5 | 2026.6 |
| RTX 6000 Pro | Multilingual | 512 | 3584 | 126.5 | 95.4 | 298.8 | 883.8 | 3512.9 |

#### CPU real-time factor, latency and memory

| Engine and model | CPU result | Memory | Hardware and conditions | Source |
|---|---|---|---|---|
| Nemotron English streaming 0.6B, ONNX FP32 / int8 / int4 | RTFx 6.73 / 7.25 / 7.20 at 8.03 / 8.01 / 8.20% average WER over eight English sets (PyTorch on GPU: 7.28%) | Model file 2.47 / 1.28 / 0.67 GB | AMD EPYC 7V12, inference pinned to 32 cores, batch 1, 0.56 s delay | [Source](https://arxiv.org/html/2604.14493v2) |
| Nemotron 0.6B (0.56 s) / Canary 1B v2 (4.8 s chunks) / Parakeet TDT 0.6B v3 (2.4 s) / Qwen3-ASR-1.7B (2.4 s), PyTorch, chunked or streaming | RTFx 2.46 / 2.93 / 1.38 / 0.49 at 7.28 / 12.45 / 12.83 / 10.45% average WER | Model size 2.47 / 6.36 / 2.51 / 4.70 GB | Same machine | [Source](https://arxiv.org/html/2604.14493v2) |
| Nemotron 3.5 streaming 0.6B, int8, sherpa-onnx, 560 ms chunks | Final transcript 0.37 s after end of speech with an early flush (0.45–0.5 s with a 300 ms endpoint) | About 0.7 GB | Intel Core i5-8250U laptop, 4 cores; synthesised caller audio, a few simulated calls, tested 27 November 2026 | [Source](https://agentropic.ai/blog/local-models/nemotron-3-5-asr-streaming-0-6b/) |
| faster-whisper small int8 / large-v3-turbo int8 | 2.2–2.5 s per English turn / 12.8 s per Hindi turn | About 0.3 GB / 1.2 GB | Same laptop and calls | [Source](https://agentropic.ai/blog/local-models/nemotron-3-5-asr-streaming-0-6b/) |
| Nemotron English streaming int8 (sherpa-onnx), 160 ms / 560 ms builds, against streaming Zipformer (2023-06-26) | RTF 0.68–0.76 / 0.30–0.37 against 0.19–0.20 | Peak 903 MB against 291 MB | Pixel 7 phone, 4 decode threads, 13 read-speech clips | [Source](https://github.com/chezgoulet/hermes-vox/blob/main/docs/STT-AB.md) |
| Zipformer transducer, about 66M parameters (sherpa-onnx) | RTF 0.064 float32 and 0.056 int8 non-streaming; 0.18 float32 and 0.13 int8 streaming | – | Colab CPU | [Source](https://github.com/k2-fsa/colab/blob/cc1e222da0fce857b2481b8d79aa07bcad9bed22/rtf_test_for_zipformer_transducer.ipynb) |
| sherpa-onnx streaming Zipformer English 20M (2023-02-17) | RTF 0.049 with the float32 model and 0.038 with int8 on one sample file (documentation example) | – | Not stated | [Source](https://k2-fsa.github.io/sherpa/onnx/pretrained_models/online-transducer/zipformer-transducer-models.html) |
| faster-whisper small / base, sherpa-onnx Nemotron English int8 (streaming), Zipformer 20M int8 | RTF 0.642 / 0.176 / 0.248 / 0.064 with WER 2.1 / 5.1 / 4.4 / 20.9% on three clips (the author notes this WER is within noise) | – | Linux x86-64 CPU, 28 s of read speech | [Source](https://github.com/dmarzzz/VoxTerm/blob/main/docs/streaming-asr-benchmark.md) |
| Whisper small, 13 minutes of audio | openai/whisper 6 min 58 s; whisper.cpp 2 min 05 s (1 min 45 s with OpenVINO); faster-whisper fp32 2 min 37 s, int8 1 min 42 s, int8 with batch 8 51 s | 2,335 MB; 1,049 MB (1,642 MB); 2,257 MB; 1,477 MB; 3,608 MB | Intel Core i7-12700K, 8 threads, beam 5 | [Source](https://github.com/SYSTRAN/faster-whisper) |
| Whisper large-v2 on GPU, 13 minutes of audio | openai/whisper 2 min 23 s; whisper.cpp 1 min 05 s; faster-whisper fp16 1 min 03 s, int8 59 s, fp16 batch 8 17 s | VRAM 4,708 MB; 4,127 MB; 4,525 MB; 2,926 MB; 6,090 MB | RTX 3070 Ti 8 GB | [Source](https://github.com/SYSTRAN/faster-whisper) |
| whisper.cpp memory by model | – | tiny about 273 MB; base 388 MB; small 852 MB; medium 2.1 GB; large 3.9 GB | – | [Source](https://github.com/ggml-org/whisper.cpp) |
| Moonshine streaming tiny / small / medium (34M / 123M / 245M parameters) | Response latency 69 / 165 / 269 ms on Linux x86 and 237 / 527 / 802 ms on a Raspberry Pi 5 (Whisper tiny 1,141 and 5,863 ms; Whisper small 3,425 and 10,397 ms) | – | Vendor measurement | [Source](https://moonshine-voice.readthedocs.io/en/stable/moonshine-vs-whisper/) |
| TheWhisper large-v3-turbo on Apple Neural Engine | RTFx 16.7 on a 2.6-second utterance | About 96 MB process memory | Apple M2 Max, release build | [Source](https://huggingface.co/TheStageAI/thewhisper-large-v3-turbo) |
| TinyASR (60M parameters, INT4 weights, Rust library with SIMD kernels; GPL-3.0) | 120× real time with 4 CPU threads on an Apple M5 Pro and 38.7× on a Samsung Galaxy Z Fold7 phone, full-context mode with beam 4 (the repository README states 155× and 48×) | About 46 MB loaded; 30–38 MiB download per language pack | Developer measurement; no speed or accuracy is published for its streaming mode | [Source](https://dkaraush.github.io/tinyasr/benchmark.html), [Source](https://huggingface.co/TelegramMessenger/TinyASR) and [Source](https://github.com/dkaraush/tinyasr) |
| Other open models on the same Apple M5 Pro (tinyasr benchmark; GPU or neural-engine runtimes, not CPU) | Cohere Transcribe 2 Nano 174× and Cohere Transcribe 2 71.9× (PyTorch MPS, fp16); Moonshine 127× (MPS); Whisper tiny / base / small / large-v3-turbo / large-v3 124 / 103 / 65.5 / 40.4 / 18.9× (MLX fp16); SenseVoice-Small 104× (MPS); Parakeet TDT 0.6B v3 67.1× (parakeet-mlx); Qwen3-ASR 0.6B / 1.7B 36.3 / 19.2× (MLX); GigaAM Multi v2 31.3× (MPS) | – | 40–150 clips per model | [Source](https://dkaraush.github.io/tinyasr/benchmark.html) |
| Picovoice: core-hours to transcribe 100 hours (vendor-run) | Whisper tiny 15.8, base 32.3, small 98.8, medium 152.2; Whisper.cpp streaming tiny 76.7, base 166.8; Vosk small 11.7, large 33.6; Moonshine streaming tiny 103, small 222, medium 336; Nemotron 3.5 ASR Streaming 243; Picovoice Cheetah 8.7 | Peak memory: Nemotron 5,060 MB; Moonshine 295 / 640 / 1,085 MB; Whisper.cpp streaming 150 / 240 MB; Vosk 165 / 7,200 MB; Cheetah 260 MB | AMD Ryzen 9 5900X, 64 GB RAM, 10 cores | [Source](https://github.com/Picovoice/speech-to-text-benchmark) |

### Inferences

- RTFx figures from different sources differ by orders of magnitude for the same model because the conditions differ: Parakeet TDT 0.6B v3 is 6,322 (14,320 with an optimised engine) on an H200 with batching, 149.9 on an L4 at batch 1, and 1.38 on 32 CPU cores in 2.4 s chunked mode. Capacity planning needs the figure measured in the serving mode actually used; for a voice agent that is concurrent real-time streams at a latency bound, not RTFx.
- The NIM tables are the only published source found that states latency at each concurrency level. They show the Nemotron streaming models holding 2,048 real-time streams on an H100, L40S, B200, B300 or RTX 6000 Pro with average latency of 35–68 ms at 160 ms chunks, and an A100 or DGX Spark overloading at server batch size 128 (1.3 s average latency at 1,536 streams on the A100 English profile). Each stream replays one clean LibriSpeech utterance, so real traffic with silence, noise and varied utterance lengths will differ.
- NVIDIA's three capacity statements for this model family do not form one curve: 560 streams at 320 ms in the launch post, 240 at 80 ms and 2,400 at 1,120 ms on the 3.5 model card, and 2,048–2,900 at 160 ms in the NIM tables. They come from different serving stacks and different definitions of a sustainable stream, so the number should be re-measured on the target hardware and serving stack.
- Model size does not predict CPU cost. On Picovoice's CPU test Moonshine streaming medium (245M) needs more core-hours (336) than the 0.6B Nemotron streaming model (243), and Whisper.cpp streaming base needs 166.8 for much worse accuracy; Vosk and small Zipformers are the open engines in that test that are cheap on CPU, at a large accuracy cost; TinyASR claims a far lower CPU cost (120× real time on four laptop threads) but only by its developer's measurement and only in full-context mode. Picovoice's 243 core-hours per 100 hours means about 2.4 cores per real-time stream for Nemotron in that setup.
- Reported memory for the same Nemotron streaming family ranges from about 0.7 GB (int8, sherpa-onnx, laptop) and 0.9 GB (int8, phone) to 5.06 GB peak in Picovoice's harness, which points to the runtime and precision rather than the model as the main memory driver.
- LLM-decoder models (Qwen3-ASR, Voxtral, Omnilingual LLM, and Nemotron Transcribe without the NIM's serving optimisations) are GPU-bound: Qwen3-ASR-1.7B runs below real time on 32 CPU cores, and Voxtral Mini 4B Realtime manages 1.2× real time on an L4 at batch 1.

### Gaps

- No independent (non-vendor) measurement of concurrent streams per GPU was found for any open streaming model; every capacity figure above is from the model's developer or a partner named in the developer's post.
- No published concurrency figure was found for Voxtral Mini 4B Realtime, Moonshine on GPU, Qwen3-ASR in streaming mode, or Parakeet Realtime EOU.
- No authoritative sherpa-onnx CPU benchmark table (WER and RTF across models on fixed hardware) was found; the CPU evidence is one arXiv study, a Colab notebook, a documentation example, three small community tests and two developer-run tables (Picovoice and tinyasr).
- TinyASR's speed is stated two ways (120× and 38.7× on the benchmark page and Hub card; 155× and 48× in the repository README), and no independent CPU measurement of it was found.
- GPU memory per stream for the Nemotron streaming models is not given in the NIM tables.
- The precision of each Nemotron Transcribe NIM table (NVFP4, FP8, BF16) was read from the order of the page's tabs, not from a label inside each table.
- Deployment sizing beyond these published figures is covered by a separate research note.

## 8. Which open model is best for English real-time, multilingual real-time, accuracy regardless of latency, and CPU-only use, and what each still loses to the best commercial system

### Takeaway

English real-time: NVIDIA's Nemotron streaming transducers are the open native-streaming models with the most independent measurements (5.2–8.3% streaming WER at 0.07–0.42 s time-to-final on Artificial Analysis), but they trail the best commercial streaming systems by 3.4–6.5 WER points on Artificial Analysis and MISTT and rise to 13–19% under noise, packet loss and crosstalk; Qwen3-ASR 1.7B behind a VAD gets within about one point (2.0–2.4% against 1.2% on Coval) if a GPU is available. Multilingual real-time: Nemotron 3.5 ASR Streaming 0.6B is the choice when Hindi or stream density matters (Hindi 14.2% against 6.5–8.5% for the best APIs), Trelis streaming-transcription-1 is a newer Apache-2.0 alternative with a Hinglish mode and similar board accuracy, and Voxtral Mini 4B Realtime is more accurate in English and European languages at roughly twenty times the compute; all three are far behind commercial streaming systems on conversational speech. Accuracy regardless of latency: Cohere Transcribe 2.0 is within 0.1–0.8 points of the best commercial system on six independent English benchmarks but has no Hindi; CPU-only: int8 Nemotron streaming through sherpa-onnx (Moonshine or TinyASR where memory is tight), at 7.8% against 5.3% for the best cloud streaming API on Picovoice's vendor-run test.

### Cited Findings

#### (a) English real-time

| Candidate (licence) | Benchmark | Open model | Best commercial on the same benchmark | Source |
|---|---|---|---|---|
| NVIDIA Nemotron ASR Streaming, rows labelled "Nemotron 3 ASR" (checkpoint identity unresolved; see the note below the table) | Artificial Analysis streaming v2.2, final WER (time to final) | 5.22% at 1,120 ms chunks (0.418 s); 5.78% at 560 ms (0.252 s); 7.48% at 160 ms (0.098 s); 8.32% at 80 ms (0.073 s) | Qwen Audio 3.1 ASR Flash Message Streaming 1.87% (0.793 s); MAI-Transcribe-2-Streaming 2.33% (0.128 s) | [Source](https://artificialanalysis.ai/speech-to-text) |
| same label ("Nemotron 3 ASR Streaming") | Bluejay MISTT, English WER and TTFS p50 | 6.73% and 128 ms (80 ms build on Together); 6.94% and 185 ms (160 ms) | Omi Medical-2 Realtime 3.26% and 155 ms; MAI-Transcribe-2 Streaming 3.43% and 102 ms | [Source](https://research.getbluejay.ai/benchmarks/mistt/leaderboard) |
| same label | Bluejay MISTT, moderate / severe / crosstalk degradations | 13.0–14.5% / 16.0–16.2% / 18.4–19.0% | MAI-Transcribe-2 Streaming 4.20% / 4.60% / 7.62% | [Source](https://research.getbluejay.ai/benchmarks/mistt/leaderboard) |
| nvidia/nemotron-speech-streaming-en-0.6b (NVIDIA Open Model License), self-hosted, listed as "Nemotron 3.0 ASR (en)" | Pipecat STT benchmark, August 2026 snapshot (pooled semantic WER, TTFS P50) | 1.95% and 221 ms (lowest TTFS of the 24 models) | AssemblyAI universal-3-6-pro 0.96% and 307 ms | [Source](https://www.pipecat.ai/benchmarks/speech-to-text) |
| same, listed as "Nemotron Speech Streaming 0.6B" | Real-STT Bench streaming track (unscripted multi-party calls) | 38.7% | MAI-Transcribe-2 Streaming 28.2% | [Source](https://peoplemakethings.com/real-talk) |
| same | Open ASR Leaderboard English average (offline scoring) | 7.47% (rank 71 of 91) | yoob-asr-pro-v1 4.47% | [Source](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard) |
| Qwen/Qwen3-ASR-1.7B (Apache-2.0), hosted | Coval: WER / TTFS / time to first partial | 2.0% / 41 ms / 1,756 ms (Nari Labs build); 2.4% / 37 ms / 766 ms (Baseten) | Zoom Scribe Pro v2.1 1.2% / 113 ms; AssemblyAI STT 3.7 Realtime Agent 1.4% / 59 ms / 446 ms | [Source](https://benchmarks.coval.ai/benchmarks/word-error-rate) |
| kyutai/stt-1b-en_fr and kyutai/stt-2.6b-en (CC-BY-4.0) | No row on any independent streaming board | Fixed delay of 0.5 s (1B) and 2.5 s (2.6B); the 2.6B model averages 6.4% over eight short-form Open ASR sets in the vendor's paper | – | [Source](https://huggingface.co/kyutai/stt-1b-en_fr) and [Source](https://arxiv.org/abs/2509.08753) |

- Identity note: Artificial Analysis displays these rows as "Nemotron 3 ASR", which is NVIDIA's name for the English model (`nvidia/nemotron-speech-streaming-en-0.6b`), but the model record in the page's data is named `NVIDIA-Nemotron-3.5-ASR-Streaming-Multilingual-0.6b`. Which checkpoint was measured is not established; MISTT uses the label "Nemotron 3 ASR Streaming" without a repository name — [Source](https://artificialanalysis.ai/speech-to-text), [Source](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b) and [Source](https://research.getbluejay.ai/benchmarks/mistt/leaderboard)
- The other open streaming models with English rows (Voxtral Mini 4B Realtime, Trelis streaming-transcription-1, Nemotron 3.5) are in table (b); on the offline Open ASR English track they score 9.72%, 9.26% and 11.09% — [Source](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard)

#### (b) Multilingual real-time

| Candidate (licence) | Benchmark | Open model | Best commercial on the same benchmark | Source |
|---|---|---|---|---|
| nvidia/nemotron-3.5-asr-streaming-0.6b (OpenMDW-1.1) | Hugging Face multilingual track: average error over covered languages, and Hindi | 12.93% over 13 languages; Hindi 14.18% | gemini-transcribe-1 5.55% over 16 languages, Hindi 8.48%; best Hindi fonada/kapture-v3 6.54% | [Source](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard) |
| same | FLEURS Hindi by chunk size (vendor) | 8.13% at 80 ms to 6.81% at 1.12 s | – | [Source](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b) |
| same | Voice Arena phone calls: US English (OI-WER) / Indian English (Semantic WER) | 5.69% (last of 68) / 5.98% (63rd of 66) | Zoom Scribe v2.1 Pro 1.42% / 1.74%; best closed system labelled streaming or realtime: AssemblyAI Universal-3.7 Pro Realtime 1.92% / ElevenLabs Scribe v3 Realtime 2.30% | [Source](https://voicearena.com/stt-leaderboard) |
| same | Pipecat STT benchmark, August 2026 (English) | 4.58% and 236 ms | AssemblyAI universal-3-6-pro 0.96% and 307 ms | [Source](https://www.pipecat.ai/benchmarks/speech-to-text) |
| same | Real-STT Bench streaming track | 43.6% | MAI-Transcribe-2 Streaming 28.2% | [Source](https://peoplemakethings.com/real-talk) |
| same | Voice Arena Entity Bench, task success rate | 5.8% (91st of 101) | Zoom Scribe v2.1 Pro 31.3% | [Source](https://voicearena.com/entity-bench) |
| same | Picovoice streaming WER, average per language (vendor-run) | French 10.2, German 11.2, Italian 16.8, Spanish 7.0, Portuguese 9.3 | Amazon Transcribe Streaming 9.4, 8.1, 12.1, 6.2, 7.8 | [Source](https://github.com/Picovoice/speech-to-text-benchmark) |
| Trelis/streaming-transcription-1 (Apache-2.0; fixed 480 ms chunks) | Hugging Face multilingual track: average error over covered languages, and Hindi | 12.08% over 13 languages; Hindi 15.06% | gemini-transcribe-1 5.55% over 16 languages, Hindi 8.48% | [Source](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard) |
| same | Voice Arena phone calls: US English / Indian English / Hindi | 5.35% (66th of 68) / 5.26% (61st of 66) / 12.25% (41st of 42) | Zoom Scribe v2.1 Pro 1.42% / 1.74%; MAI-Transcribe-2.5 2.47%; best closed streaming-labelled system on Hindi: Gemini 3.5 Transcribe Live 3.94% | [Source](https://voicearena.com/stt-leaderboard) |
| same | Vendor's paired streaming comparison (11 Dec 2026): mean error over eight non-clean slices; FLEURS Hindi | 24.02%; 14.42% | ElevenLabs scribe_v3_live 20.30% and 6.99%; Google gemini-transcribe-live-1 25.68% and 6.28% | [Source](https://huggingface.co/Trelis/streaming-transcription-1) |
| mistralai/Voxtral-Mini-4B-Realtime-2602 (Apache-2.0) | Hugging Face multilingual track: average error over covered languages, and Hindi | 10.28% over 10 languages; Hindi 25.38% | gemini-transcribe-1 5.55% over 16 languages, Hindi 8.48% | [Source](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard) |
| same | Bluejay MISTT: English WER, TTFS p50, and German/French/Spanish/Italian WER | 7.56%, 401 ms, 15.33% | MAI-Transcribe-2 Streaming 3.43% and 102 ms; Finch Global 1.0 (streaming) 11.04% on the four languages | [Source](https://research.getbluejay.ai/benchmarks/mistt/leaderboard) |
| same | FLEURS at 480 ms delay (vendor): 13-language average and Hindi | 8.72%; 12.88% | – | [Source](https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602) |
| same | Real-STT Bench streaming track | 43.1% | MAI-Transcribe-2 Streaming 28.2% | [Source](https://peoplemakethings.com/real-talk) |
| same | Voice Arena Entity Bench, task success rate | 16.5% (49th of 101) | Zoom Scribe v2.1 Pro 31.3% | [Source](https://voicearena.com/entity-bench) |
| Qwen/Qwen3-ASR-1.7B (Apache-2.0), utterance-level | Voice Arena Hindi phone calls; Hugging Face Hindi | 8.84%; 12.74% | MAI-Transcribe-2.5 2.47%; fonada/kapture-v3 6.54% | [Source](https://voicearena.com/stt-leaderboard) and [Source](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard) |
| TheStageAI/thewhisper-large-v3-turbo (CC-BY-4.0), utterance-level | Voice Arena Hindi phone calls; Hugging Face Hindi | 5.59%; 8.96% | MAI-Transcribe-2.5 2.47%; fonada/kapture-v3 6.54% | [Source](https://voicearena.com/stt-leaderboard) and [Source](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard) |

The three open streaming models on the Hugging Face multilingual track (WER; CER for Chinese and Korean), with the track's RTFx and average. Source for every row: [Source](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard).

| Language | nemotron-3.5-asr-streaming-0.6b | Trelis streaming-transcription-1 | Voxtral-Mini-4B-Realtime-2602 |
|---|---|---|---|
| English | 11.09 | 9.26 | 9.72 |
| German | 8.94 | 10.63 | 6.34 |
| French (includes two telephone sets) | 24.57 | 23.61 | 19.23 |
| Italian | 8.78 | 9.43 | 6.44 |
| Spanish | 5.44 | 6.99 | 4.19 |
| Portuguese | 8.25 | 8.75 | 6.22 |
| Dutch | 14.43 | 13.02 | 9.18 |
| Hindi | 14.18 | 15.06 | 25.38 |
| Chinese | 17.67 | 3.77 | 10.47 |
| Korean | 7.23 | 6.66 | 5.67 |
| Vietnamese / Turkish / Polish | 22.04 / 10.79 / 14.7 | 19.45 / 13.31 / 17.13 | not supported |
| Average over covered languages | 12.93 (13 of 16) | 12.08 (13 of 16) | 10.28 (10 of 16) |
| RTFx on one H200 | 1,003.69 | 644.51 | 50.66 |

#### (c) Accuracy regardless of latency

| Benchmark | CohereLabs/cohere-transcribe-2.0 (Apache-2.0) | Best commercial | Difference | Source |
|---|---|---|---|---|
| Open ASR Leaderboard, English average of nine sets | 4.97% (rank 7 of 91) | yoob-asr-pro-v1 4.47% | +0.50 | [Source](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard) |
| Open ASR Leaderboard, long-form | 9.0% (rank 3) | OtterAI speech-v3.1 8.19% | +0.81 | [Source](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard) |
| Voice Arena US English phone calls (OI-WER) | 1.49% (rank 2 of 68) | Zoom Scribe v2.1 Pro 1.42% | +0.07 | [Source](https://voicearena.com/stt-leaderboard) |
| Voice Arena Indian English (Semantic WER) | 1.81% (rank 3 of 66) | Zoom Scribe v2.1 Pro 1.74% (rank 1 is Odesa-1-pro at 1.73%, whose weights are public under a non-commercial licence) | +0.07 | [Source](https://voicearena.com/stt-leaderboard) |
| Voice Arena Far-Field (OI-WER) | 7.35% (rank 4 of 50) | Zoom Scribe v2.1 Pro 6.52% | +0.83 | [Source](https://voicearena.com/far-field-bench) |
| Bluejay MISTT English WER | 3.22% (rank 3 of 127) | Omi Medical-2 3.16% | +0.06 | [Source](https://research.getbluejay.ai/benchmarks/mistt/leaderboard) |
| Voice Arena Entity Bench, task success rate | 21.3% (rank 20 of 101) | Zoom Scribe v2.1 Pro 31.3% | −10.0 points | [Source](https://voicearena.com/entity-bench) |
| FLEURS, 14 languages (vendor-run table) | 2.99% | MAI-Transcribe-2.5 2.38% | +0.61 | [Source](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) |
| Treble FFASR (open models only) | 8.13%, rank 1 of 70 | Not on this board | – | [Source](https://huggingface.co/spaces/treble-technologies/ffasr) |

- Two open-weight ensembles rank above Cohere Transcribe 2.0 on the Open ASR Leaderboard English track: AISpeech/aispeech-ASR-pro-1212-hf at 4.70% (20.39B parameters, RTFx 83, licence listed as "apache-2.0-and-cc-by-4.0-and-mit-and-nsclv1") and SperoAI/odesa-1-pro at 4.96% (99.83B parameters, RTFx 46, CC-BY-NC-4.0) — [Source](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard)
- Artificial Analysis has no Cohere Transcribe 2.0 row; its best open-weight model is Salesforce SOV-Transcribe-1 (Apache-2.0) at 2.17% AA-WER against 1.59% for the best commercial system, followed by Voxtral Small 2.69% and Nemotron 3.5 Transcribe 2.76% — [Source](https://artificialanalysis.ai/speech-to-text)
- Cohere Transcribe 2.0 has no native streaming, no free-form prompting or custom vocabulary, and no Hindi — [Source](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)
- Open general-purpose offline models that cover Hindi, on the two independent Hindi rankings (Hugging Face board / Voice Arena phone calls): TheWhisper large-v3-turbo (CC-BY-4.0, 0.8B) 8.96% / 5.59%; Nemotron 3.5 Transcribe (OpenMDW-1.1, 33.7B) 9.6% / 5.97%; Qwen3-ASR-1.7B (Apache-2.0) 12.74% / 8.84%; against 6.54% (fonada/kapture-v3) and 2.47% (MAI-Transcribe-2.5) for the best commercial systems — [Source](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard) and [Source](https://voicearena.com/stt-leaderboard)
- Indic-specific open weights score better than these on the same two rankings: Bodhan AI Indic Transcribe Core 2.38% on Voice Arena's Hindi board (rank 1 of 42; gated repository with a custom licence), and Trelis/tara 8.62% and AI4Bharat IndicConformer 600M 8.78% on the Hugging Face Hindi column. They belong to the Indic-specific note — [Source](https://voicearena.com/stt-leaderboard) and [Source](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard)

#### (d) CPU-only

| Candidate (licence) | Benchmark | Open model | Best commercial on the same benchmark | Source |
|---|---|---|---|---|
| NVIDIA Nemotron 3.5 ASR Streaming 0.6B (OpenMDW-1.1) | Picovoice English streaming WER, average of four sets (vendor-run, CPU) | 7.8% | Amazon Transcribe Streaming 5.3%; Azure real-time 5.9%; Picovoice Cheetah (on-device) 7.7% | [Source](https://github.com/Picovoice/speech-to-text-benchmark) |
| same | Picovoice core-hours per 100 hours of audio, and peak memory | 243 core-hours; 5,060 MB | Picovoice Cheetah 8.7 core-hours; 260 MB | [Source](https://github.com/Picovoice/speech-to-text-benchmark) |
| same | Picovoice word emission latency | 450 ms | Amazon Transcribe Streaming 290 ms | [Source](https://github.com/Picovoice/speech-to-text-benchmark) |
| same, int8 in sherpa-onnx | Laptop test, time from end of speech to final transcript | 0.37 s on a 4-core Intel Core i5-8250U, about 0.7 GB | Deepgram nova-3 (cloud) 0.6–0.7 s | [Source](https://agentropic.ai/blog/local-models/nemotron-3-5-asr-streaming-0-6b/) |
| nvidia/nemotron-speech-streaming-en-0.6b (NVIDIA Open Model License), ONNX int8 | arXiv 2604.14493: average WER over eight English sets, RTFx on 32 cores, model size | 8.01%, 7.25, 1.28 GB | Not in the study | [Source](https://arxiv.org/html/2604.14493v2) |
| UsefulSensors/moonshine-streaming tiny / small / medium (MIT, English) | Picovoice English streaming WER; core-hours; peak memory | 23.9 / 13.4 / 10.6%; 103 / 222 / 336; 295 / 640 / 1,085 MB | Amazon Transcribe Streaming 5.3%; Cheetah 7.7% at 8.7 core-hours | [Source](https://github.com/Picovoice/speech-to-text-benchmark) |
| TelegramMessenger/TinyASR (GPL-3.0; 60M parameters, about 46 MB in memory; 74 languages on the board, 75 by its card) | Open ASR Leaderboard: English average, multilingual average, Hindi | 15.07% (last of 91); 8.74% over 15 of 16 languages; Hindi 13.3% | yoob-asr-pro-v1 4.47%; gemini-transcribe-1 5.55% over 16; fonada/kapture-v3 Hindi 6.54% | [Source](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard) |
| same | Developer's own benchmark (400-clip subsets): FLEURS English / Hindi, and speed | 7.77% / 10.37%; 120× real time on 4 CPU threads of an Apple M5 Pro, 38.7× on a phone | Best cloud system: Voxtral Small Transcribe 3 2.65% (English), MAI Transcribe 2.5 6.92% (Hindi); Apple Speech (closed, on-device) 7.43% / 26.05% | [Source](https://dkaraush.github.io/tinyasr/benchmark.html) |
| Whisper tiny / base / small / medium (batch decoding) | Picovoice English batch WER; core-hours | 12.7 / 9.5 / 7.0 / 6.1%; 15.8 / 32.3 / 98.8 / 152.2 | Amazon Transcribe 4.3% | [Source](https://github.com/Picovoice/speech-to-text-benchmark) |
| Vosk small / large (Apache-2.0) | Picovoice English streaming WER; core-hours | 18.4 / 11.5%; 11.7 / 33.6 | Amazon Transcribe Streaming 5.3% | [Source](https://github.com/Picovoice/speech-to-text-benchmark) |

- Whisper needs a VAD in front on CPU as elsewhere: on Hush-Bench, Whisper small output invented words on 95% of non-speech clips and Whisper large-v3-turbo on 58–87% depending on the runtime, against 0% for Nemotron 3.5 streaming and 0.5–4.1% for Moonshine streaming — [Source](https://huggingface.co/datasets/udgamlabs/hush-bench)
- Vosk's licence — [Source](https://github.com/alphacep/vosk-api/blob/master/COPYING)

### Inferences

- English real-time. The choice is between native streaming with lower accuracy (Nemotron English streaming) and utterance-level decoding with higher accuracy (Qwen3-ASR 1.7B, Cohere Transcribe 2.0 or Parakeet TDT behind a VAD or a turn detector). Nemotron gives partials, finals within 0.07–0.42 s and thousands of streams per GPU, at two to four times the error of the best commercial streaming systems on Artificial Analysis and MISTT. A VAD-segmented offline model reaches near-commercial WER with a fast final after end of speech, but gives late or no partials (Coval measures Qwen3-ASR's first partial at 0.8–1.8 s), so interruption handling must rely on the VAD rather than on transcripts. For an agent that only needs the final user turn, the second design loses less accuracy; for live captions or transcript-driven barge-in, Nemotron is the open option.
- The Pipecat August figure for Nemotron (1.95% at 221 ms, the lowest TTFS on that table) is the most favourable data point and the most relevant harness for this stack, but it is one snapshot whose hosted rows moved by about a third under the November rerun (section 2). The three independent boards show gaps to the best commercial streaming system of 3.4–6.5 points (Artificial Analysis), 3.5–3.7 (MISTT) and 10.5 (Real-STT).
- Multilingual real-time. On the Hugging Face track Voxtral Mini 4B Realtime beats Nemotron 3.5 streaming on every shared language except Hindi (25.38% against 14.18%), and it is far better on entities (16.5% against 5.8% task success). It costs a 4B model per stream (RTFx 51 against 1,004 on the same GPU, 1.2× real time on an L4), about 400 ms TTFS, and has no published concurrency. Trelis streaming-transcription-1 sits between them: ahead of Nemotron 3.5 in English (9.26% against 11.09%), Chinese, Korean, French, Dutch and Vietnamese, behind it in Hindi (15.06% against 14.18%), German, Italian, Spanish, Portuguese, Polish and Turkish, with a fixed 480 ms chunk, a 2B model (RTFx 645) and a public history of about two weeks. So Nemotron 3.5 is the pick when Hindi, cost per stream or CPU deployment matters, Voxtral Realtime when the languages are English and European and GPU budget is not the constraint, and Trelis is worth testing where Romanised Hinglish output matters or where its vendor's claimed advantage on noisy English holds up on one's own audio. Where Hindi accuracy matters more than partials, TheWhisper large-v3-turbo behind a VAD is 5 points better than Nemotron 3.5 streaming and 16 better than Voxtral Realtime on the Hugging Face Hindi column.
- Accuracy regardless of latency. Cohere Transcribe 2.0 is the clear answer for its 14 languages: it is the best open single model on every independent English board that lists it, and the remaining gaps to the best commercial systems are 0.06–0.83 points, except on entity-dense speech, where it is 10 points of task success behind and offers no vocabulary biasing. For Hindi the two best general-purpose open offline models (TheWhisper large-v3-turbo and Nemotron 3.5 Transcribe) are 2.4–3.1 points (Hugging Face) and 3.1–3.5 points (Voice Arena) behind the best commercial system, while the Indic-specific open-weight Bodhan Indic Transcribe Core is ahead of every commercial system on Voice Arena's Hindi board.
- CPU-only. The int8 Nemotron streaming models are the most accurate open streaming option that runs in real time on a few cores, and the only one with Hindi; they need roughly 0.7–0.9 GB with sherpa-onnx and about 2.4 cores per stream in Picovoice's setup. Moonshine is the fallback when memory or licence simplicity (MIT) matters, at 3–16 points worse WER on Picovoice's sets and English only for the streaming models. TinyASR is the lightest multilingual option (about 46 MB, Hindi 13.3% on the Hugging Face board, slightly better than Nemotron 3.5 streaming), but it is last on the English track (15.07%), its speed and its own benchmark are developer-reported, its streaming-mode accuracy is unpublished, and its GPL-3.0 licence covers the models as well as the library. Against a commercial on-device engine (Picovoice Cheetah) Nemotron matches accuracy but uses about 28 times the CPU; against cloud streaming APIs it is 2.5 points behind the best (Amazon Transcribe Streaming), 1.9 behind Azure and ahead of Google.
- Across all four cases the consistent loss to commercial systems is not clean-speech WER but robustness and entities: far-field, crosstalk, packet loss, names, emails and codes. These are the conditions to test on one's own audio before committing to an open model.

### Gaps

- Which Nemotron checkpoint Artificial Analysis and MISTT measured under the label "Nemotron 3 ASR" is unresolved (English model by the label, multilingual 3.5 by the model record in Artificial Analysis's data), so the English real-time rows from those two boards cannot be assigned to one repository with certainty.
- Trelis streaming-transcription-1 has no row on Artificial Analysis, MISTT, Coval, Pipecat or Real-STT; its independent evidence is Voice Arena's three boards and the offline Hugging Face tracks, and its streaming comparisons are vendor-run. TinyASR has no independent CPU or streaming measurement.
- No single benchmark lists all the candidates. Kyutai STT, Parakeet Realtime EOU, Moonshine and sherpa-onnx Zipformer have no row on Artificial Analysis, MISTT, Coval or Pipecat; Cohere Transcribe 2.0 has no Artificial Analysis row; the English Nemotron streaming model is absent from Voice Arena's boards; Qwen3-ASR's own streaming mode has no independent measurement.
- No independent benchmark measures streaming Hindi (or any Indian language) for open models, and none measures end-of-utterance latency for a self-hosted open model under the current Pipecat harness.
- The CPU comparison rests on one vendor-run benchmark (Picovoice, which sells a competing engine) and small community tests; no independent CPU leaderboard was found. Hush-Bench is also run by a company that sells an ASR model.
- The source of the "6.14%" figure quoted for Qwen3-ASR 1.7B could not be located on any snapshot of the board (section 1), so that conflict is resolved only as far as the board's own history shows.
- Licence terms are recorded as listed on each model card or board; their commercial-use implications are covered by a separate licence review.
