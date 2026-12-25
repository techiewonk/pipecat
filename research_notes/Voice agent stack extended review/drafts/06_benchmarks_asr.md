## Speech-to-text benchmarks, December 2026: Cohere Transcribe 2.0 is the best open recogniser, and no open model matches hosted streaming accuracy

**Strictly open weights have caught the commercial leaders when the model hears a finished utterance, and trail them badly when it must transcribe live.** Cohere Transcribe 2.0 (Apache-2.0) scores 4.97% on the Open ASR Leaderboard against 4.47% for the best commercial system, and 1.49% against 1.42% on Voice Arena's US phone calls. The open streaming models sit 3.4 to 6.5 points behind on the two independent streaming boards that list them.

**The strictly open stack should transcribe per turn, not stream.** The benchmarks favour an utterance-level model behind a voice-activity detector (VAD) over Voxtral Mini 4B Realtime: Cohere Transcribe 2.0 for its 14 languages, Qwen3-ASR 1.7B for most others, and Maya Transcribe for Hindi and Hinglish. Voxtral Realtime stays the strictly open pick only when the agent needs partial transcripts while the caller is speaking.

**How to read the tables.**

- Licence marks: **(S)** strictly open (Apache-2.0, MIT, CC-BY-4.0, and GPL or AGPL marked copyleft); **(C)** custom licence with conditions, commercial use allowed; **(NC)** non-commercial, never recommended here. "Not recorded" means the notes do not hold the licence. OpenMDW-1.1 is counted as custom because its text was not read in full.
- Lower is better unless a column says ↑. Error rates are percentages.
- **Scores compare only inside one table.** Each board has its own audio, normaliser and metric. WER counts word errors; semantic WER ignores differences that do not change meaning; OI-WER accepts several valid spellings; CER counts characters.
- Latency from a self-hosted model with no network leg is not comparable with latency from a hosted API.
- All snapshots were read on 25 December 2026 unless dated. Full boards are in `/home/user/pipecat/research_notes/Voice agent stack extended review/benchmarks_asr.md` (called "the notes file" below).

### Seven strictly open picks cover the voice-agent cases

| Use case | Strictly open pick | Evidence | Behind the best commercial system on the same board | Custom-licence pick | Pipecat connection |
|---|---|---|---|---|---|
| English or 13 other major languages, final transcript per turn | **Cohere Transcribe 2.0** (Apache-2.0) | Open ASR 4.97; Voice Arena US 1.49, far field 7.35; MISTT 3.22 | 0.50, 0.07, 0.83 and 0.06 points | None is better among single models | `OpenAISTTService(base_url=...)` to an OpenAI-compatible server; untested |
| Same, smaller or faster | **Cohere Transcribe 2.0 Nano** (Apache-2.0, 0.46B) | Open ASR 5.77; Voice Arena US 1.70; ISSEN P50 197 ms against 362 ms for 2.0 | 1.30 and 0.28 points | – | Same |
| Final transcript in other languages, or with prompt biasing | **Qwen3-ASR 1.7B** (Apache-2.0) | Coval 2.0% at 41 ms and 2.4% at 37 ms; Open ASR 6.15 | 0.8 points on Coval; 1.68 on Open ASR | Nemotron 3.5 Transcribe 30B (OpenMDW-1.1): context biasing, vendor figures | Same |
| Live partial transcripts | **Voxtral Mini 4B Realtime** (Apache-2.0) | MISTT 7.56 at 401 ms; Real-STT streaming 43.1 | 4.30 and 14.9 points | **English: Nemotron Speech Streaming 0.6B** (NVIDIA Open Model License): Pipecat 1.95% at 221 ms; Real-STT 38.7. **Multilingual: Nemotron 3.5 ASR Streaming** (OpenMDW-1.1): Pipecat 4.58% at 236 ms | Voxtral: a new service for vLLM's realtime socket, or WhisperLiveKit through `DeepgramSTTService(base_url=...)`. Nemotron: port of a NeMo WebSocket service |
| Hindi and Hinglish, final transcript per turn | **Maya Transcribe** (Apache-2.0, 0.78B) | Voice of India Hindi OI-WER 5.85% ([slice data](https://voiceofindia.ai/data/wer_by_slice.csv); not comparable with the visible board's figures); 3rd of 11 open models and 10th of 32 on 3 November | 2.2 points on the same scoring (Sarvam Saaras v3, 3.69%) | Indic-Transcribe Core or Flex; see `11_indic_asr.md` | Fine-tune of Qwen3-ASR-0.6B, so the Qwen route should apply; untested |
| CPU only, streaming | **Moonshine Streaming medium** (MIT, English) | Picovoice 10.6% | 5.3 points behind Amazon Transcribe Streaming | **Nemotron 3.5 ASR Streaming, int8**: Picovoice 7.8%; 0.37 s to final on a laptop | Moonshine: `MoonshineSTTService` (per segment). Nemotron through sherpa-onnx: a new service |
| Lowest memory | **TinyASR** (GPL-3.0, copyleft) | Open ASR 15.07, last of 91; about 46 MB loaded | 10.6 points | – | A new service |

Sources: [Open ASR Leaderboard](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard), [Voice Arena](https://voicearena.com/stt-leaderboard), [far-field board](https://voicearena.com/far-field-bench), [MISTT](https://research.getbluejay.ai/benchmarks/mistt/leaderboard), [Coval](https://benchmarks.coval.ai/stt), [Pipecat](https://www.pipecat.ai/benchmarks/speech-to-text), [Real-STT](https://peoplemakethings.com/real-talk), [ISSEN](https://multilingualsttbench.com/), [Picovoice](https://github.com/Picovoice/speech-to-text-benchmark), [Maya card](https://huggingface.co/maya-research/maya-transcribe), [laptop test](https://agentropic.ai/blog/local-models/nemotron-3-5-asr-streaming-0-6b/), [TinyASR benchmark](https://dkaraush.github.io/tinyasr/benchmark.html).

**On every shared board, Voxtral Realtime trails Qwen3-ASR 1.7B, and Qwen trails Cohere.**

| Board | Cohere 2.0 (S) | Qwen3-ASR 1.7B (S) | Voxtral Mini 4B Realtime (S) | Nemotron English streaming (C) | Nemotron 3.5 streaming (C) | Best commercial |
|---|---|---|---|---|---|---|
| Open ASR English, offline scoring | **4.97** | 6.15 | 9.72 | 7.47 | 11.09 | 4.47 |
| Open ASR Hindi | – | **12.74** | 25.38 | – | 14.18 | 6.54 |
| Voice Arena US English | **1.49** | 1.93 | – | – | 5.69 | 1.42 |
| MISTT English | **3.22** | – | 7.56 | 6.73, checkpoint unclear | – | 3.16 |
| Real-STT, pre-recorded | – | **29.0** | 33.0 | 30.8 | 35.8 | 23.5 |
| Real-STT, streaming | – | – | 43.1 | **38.7** | 43.6 | 28.2 |
| Entity task success ↑ | **21.3** | 17.9 | 16.5 | – | 5.8 | 31.3 |
| FFASR far field (open models only) | **8.13** | 13.41 | 30.65 | – | – | – |

Voxtral Realtime has no row on Coval, so its end-of-speech latency cannot be set beside Qwen's.

What the utterance-level route costs:

- **No partial transcripts.** Interruption still works from VAD, and Pipecat's Smart Turn judges audio rather than text. Live captions, eager LLM starts and rules that count interim words do not work.
- **Decoding starts after the turn ends.** ISSEN measured self-hosted Cohere 2.0 on vLLM at 362 ms P50 and 650 ms P90, and Nano at 197 and 351 ms ([ISSEN](https://multilingualsttbench.com/)). Soniox's hosted stream took 101 ms on the same board. No streaming-latency board lists Cohere 2.0.
- **Cohere gaps.** Cohere 2.0 covers 14 languages without Hindi, and takes no custom vocabulary or free-form prompt ([card](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)).

The existing `OpenAISTTService` is the shortest route. The server and model pairing below follows the endpoint design and **has not been run**.

```python
from pipecat.services.openai.stt import OpenAISTTService
from pipecat.transcriptions.language import Language

stt = OpenAISTTService(
    api_key="unused",
    base_url="http://localhost:8000/v1",
    settings=OpenAISTTService.Settings(
        model="CohereLabs/cohere-transcribe-2.0-vllm",
        language=Language.EN,
    ),
)
```

### Fourteen public benchmarks matter, and only five publish time to a final transcript

"Stake" records whether the operator sells a competing recogniser.

| Benchmark | Operator and stake | Measures | Latency clock | Snapshot | Harness public? |
|---|---|---|---|---|---|
| [Open ASR Leaderboard](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard) | Hugging Face; independent, though vendors submit models | WER on nine English sets, long-form and 16 languages; offline | None; RTFx is batch speed on one H200 | v1.21.0, 23 Dec 2026 | [Yes](https://github.com/huggingface/open_asr_leaderboard); some sets private |
| [Pipecat STT benchmark](https://www.pipecat.ai/benchmarks/speech-to-text) | Pipecat team, reported to be joining Deepgram; the Krisp tracker labels it vendor-run | Pooled semantic WER on 1,000 clips; streaming | TTFS: end of speech to final transcript, VAD hangover excluded | Aug 2026 (site); 23–26 Nov 2026 (README) | [Yes](https://github.com/pipecat-ai/stt-benchmark) |
| [Artificial Analysis](https://artificialanalysis.ai/speech-to-text) | Benchmarking firm; independent | AA-WER v2.2: 50% private agent talk, 25% VoxPopuli, 25% Earnings22 | Streaming board: time to final and to first partial; exact anchors not captured in the notes | 25 Dec 2026 | None found |
| [Voice Arena conversational](https://voicearena.com/stt-leaderboard) | Data and evaluation firm; independent | OI-WER or semantic WER on real phone calls, five locales | None | 25 Dec 2026 | Scorers yes; most audio private |
| [Voice Arena Entity Bench](https://voicearena.com/entity-bench) | Same | Task success on 677 entity-dense sentences in 7 accents | None | 23 Dec 2026 | Yes |
| [Voice Arena Far-Field](https://voicearena.com/far-field-bench) | Same | OI-WER at 1.5–1.9 m with household noise | None | 25 Dec 2026 | Not established |
| [Bluejay MISTT](https://research.getbluejay.ai/benchmarks/mistt/leaderboard) | Voice-agent testing firm; independent | WER on 2,999 clean clips and 100 clips per degradation | TTFS after a forced end of speech | 8 Dec 2026 | Not found |
| [Coval](https://benchmarks.coval.ai/benchmarks/word-error-rate) | Voice-agent evaluation firm; independent | WER on eight conditions; streaming APIs only | TTFS from a shared VAD anchor, excluding each vendor's endpointing | 30-day view, 25 Dec 2026 | [Yes](https://github.com/coval-ai/benchmarks) |
| [Real-STT Bench](https://peoplemakethings.com/real-talk) | People Make Things; independent | WER on 25 h of unscripted multi-party calls | Silero end of speech, then forced finalisation | 28 Nov 2026 | Private data |
| [Treble FFASR](https://huggingface.co/spaces/treble-technologies/ffasr) | Room-acoustics firm; independent | Far-field WER; open models only | None | 25 Dec 2026 | Code yes; audio private |
| [Hush-Bench](https://huggingface.co/datasets/udgamlabs/hush-bench) | Udgam Labs, which sells an ASR model | Words invented on silence, noise and music | None | 25 Dec 2026 | Dataset public |
| [ISSEN](https://multilingualsttbench.com/) | ISSEN; classed independent by Krisp | Meaning score over 25 languages; request latency | P50 and P90; anchor not recorded | 21 Dec 2026 | Private |
| [Picovoice](https://github.com/Picovoice/speech-to-text-benchmark) | **Vendor-run**; sells Cheetah and Leopard | WER, CPU core-hours, memory | Word emission latency | Undated README | Yes |
| [TinyASR benchmark](https://dkaraush.github.io/tinyasr/benchmark.html) | **Developer-run** | WER and speed over many languages | None | 25 Dec 2026 | Not recorded |

Vendor pages from [Soniox](https://soniox.com/benchmarks), [AssemblyAI](https://www.assemblyai.com/benchmarks), Deepgram and Gladia each rank their own product first and are not used as evidence. [Krisp's tracker](https://voice-ai-newsletter.krisp.ai/p/real-time-speech-to-text-tracker) collates 13 boards. Voice Writer, TypeWhisper, Argmax OpenBench and AIMultiple are in the notes file.

### Open ASR English: Cohere 2.0 is the top strictly open model at 4.97%, seventh of 91

RTFx is seconds of audio decoded per second in batch on one H200; it says nothing about turn latency. The table keeps every open-weight model and nine commercial baselines. **Twenty-three of 91 rows are left out:** 19 commercial systems and four entries that repeat a listed model with a faster decoder. "Ensemble" entries run several models at once and are impractical for live calls ([board](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard); all rows in the notes file).

| Rank | Model | Licence | Params (B) | Avg WER | RTFx, H200 | URGENT24 (noisy) | Indian English | Private conversational | Entity match ↑ |
|---|---|---|---|---|---|---|---|---|---|
| 1 | yoob/yoob-asr-pro-v1 | commercial | – | 4.47 | – | 5.89 | 2.41 | 11.98 | 84.21 |
| 2 | AISpeech/aispeech-ASR-pro-1212-hf (ensemble) | mixed, incl. NSCLv1 (C) | 20.39 | 4.7 | 83 | 6.29 | 2.73 | 11.41 | 87.72 |
| 5 | zoom/scribe_v2.1_pro | commercial | – | 4.87 | – | 6.63 | 2.78 | 11.67 | 90.82 |
| 6 | SperoAI/odesa-1-pro (ensemble) | CC-BY-NC-4.0 (NC) | 99.83 | 4.96 | 46 | 7.39 | 2.75 | 11.62 | 81.98 |
| 7 | CohereLabs/cohere-transcribe-2.0 | Apache-2.0 (S) | 2.15 | 4.97 | 8,718 | 6.77 | 2.75 | 11.61 | 87.79 |
| 8 | milk-labs/one-percent_cohere-transcribe-2.0 | Apache-2.0 (S) | 2.15 | 4.98 | 939 | 6.89 | 2.76 | 11.67 | 87.65 |
| 9 | ishiki-labs/ishiki-asr-1.0 (ensemble) | CC-BY-4.0 (S) | 13.31 | 5.02 | 281 | 8.0 | 2.79 | 11.75 | 79.76 |
| 11 | OtterAI/speech-v3.1 | commercial | – | 5.21 | – | 8.24 | 2.97 | 11.79 | 90.96 |
| 12 | AISpeech/aispeech-ASR-1206-hf | Apache-2.0 (S) | 2.04 | 5.3 | 297 | 8.34 | 3.16 | 11.83 | 89.95 |
| 15 | assemblyai/assemblyai-stt-3-7 | commercial | – | 5.41 | – | 8.46 | 3.2 | 11.89 | 85.76 |
| 16 | Banafo/KrokoMusci (ensemble) | Kroko Community 2.1 (C) | 2.19 | 5.49 | 1,717 | 9.39 | 3.22 | 12.05 | 85.56 |
| 17 | microsoft/azure-speech-09-2026 | commercial | – | 5.5 | – | 9.26 | 3.18 | 13.21 | 87.79 |
| 18 | oruk/oruk-fourier-2b | CC-BY-NC-4.0 (NC) | 2.04 | 5.52 | 254 | 9.03 | 3.42 | 12.19 | 90.01 |
| 19 | SperoAI/odesa-1-mini | Apache-2.0 (S) | 2.04 | 5.53 | 929 | 9.36 | 3.35 | 12.25 | 89.68 |
| 21 | TheStageAI/thewhisper-large-v3-turbo | CC-BY-4.0 (S) | 0.8 | 5.65 | 1,211 | 8.62 | 3.31 | 12.31 | 83.13 |
| 22 | milk-labs/skim-0.5_cohere-transcribe-2.0-nano | Apache-2.0 (S) | 0.46 | 5.67 | 1,089 | 8.57 | 2.94 | 12.37 | 86.5 |
| 24 | Musci-research/Musci-ASR-qwen-1019-hf | Apache-2.0 (S) | 2.04 | 5.7 | 775 | 10.49 | 3.44 | 12.32 | 89.88 |
| 25 | CohereLabs/cohere-transcribe-2.0-nano | Apache-2.0 (S) | 0.46 | 5.77 | 20,472 | 9.82 | 2.85 | 12.26 | 86.64 |
| 26 | SperoAI/odesa-1-fast | Apache-2.0 (S) | 26.6 | 5.83 | 597 | 10.39 | 2.86 | 12.28 | 90.22 |
| 27 | qvac/TranscribePsy2-0.6B | Apache-2.0 (S) | 0.63 | 5.88 | 5,079 | 9.52 | 3.47 | 12.53 | 87.31 |
| 28 | mistral/voxtral-small-transcribe-3 | commercial | – | 5.89 | – | 9.83 | 3.33 | 12.78 | 89.47 |
| 29 | OpenWhispr/ribbon-1 | AGPL-3.0 (S, copyleft) | 0.63 | 5.92 | 3,979 | 9.18 | 3.48 | 12.57 | 88.19 |
| 31 | elevenlabs/scribe_v2 | commercial | – | 5.93 | – | 9.2 | 3.32 | 12.77 | – |
| 33 | salesforce-sovereign-intelligence/SOV-Transcribe-1 | Apache-2.0 (S) | 26.6 | 5.96 | 601 | 10.54 | 2.95 | 12.3 | 88.39 |
| 34 | HojoAI/Hojo-ASR-V1.5 | Apache-2.0 (S) | 4.79 | 5.97 | 643 | 9.93 | 3.46 | 13.09 | 80.16 |
| 37 | FluidVoice-Labs/fluid-speech-pro | CC-BY-4.0 (S) | 0.63 | 6.06 | 3,690 | 9.83 | 3.71 | 12.8 | 83.87 |
| 38 | nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B-FP8 | OpenMDW-1.1 (C) | 33.69 | 6.12 | 418 | 10.85 | 3.68 | 12.89 | 86.3 |
| 39 | nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B | OpenMDW-1.1 (C) | 33.69 | 6.13 | 473 | 10.94 | 3.63 | 13.01 | 85.7 |
| 40 | Qwen/Qwen3-ASR-1.7B-hf | Apache-2.0 (S) | 2.04 | 6.15 | 836 | 9.93 | 3.5 | 12.29 | 86.64 |
| 42 | moondream/parakeet-ultra | CC-BY-4.0 (S) | 0.63 | 6.56 | 1,198 | 10.23 | 3.87 | 13.03 | 84.41 |
| 44 | Banafo/Kroko-ASR-XL-EN-Offline | Kroko Community 2.1 (C) | 0.15 | 6.59 | 27,988 | 10.58 | 4.08 | 13.52 | 80.77 |
| 45 | gemini/gemini-transcribe-1 | commercial | – | 6.59 | – | 12.63 | 3.3 | 12.86 | 90.22 |
| 46 | Reson8/Rumble-2-Flash | Apache-2.0 (S) | 0.51 | 6.6 | 6,338 | 10.25 | 3.56 | 13.14 | 85.29 |
| 47 | ibm-granite/granite-speech-5.0-2b | Apache-2.0 (S) | 2.31 | 6.68 | 548 | 10.22 | 3.94 | 14.56 | 72.94 |
| 48 | Edge0/ARK-ASR-0.6B | Apache-2.0 (S) | 1.15 | 6.75 | 665 | 12.49 | 3.43 | 13.06 | 82.66 |
| 49 | openai/gpt-transcribe | commercial | – | 6.8 | – | 12.86 | 3.63 | 13.28 | 90.01 |
| 53 | OpenMOSS-Team/MOSS-Transcribe-Diarize | Apache-2.0 (S) | 0.91 | 6.91 | 387 | 12.74 | 3.87 | 13.52 | 80.7 |
| 55 | nvidia/parakeet-tdt-0.6b-v2 | CC-BY-4.0 (S) | 0.6 | 6.93 | 6,148 | 11.42 | 3.89 | 13.7 | 85.7 |
| 57 | ibm-granite/granite-speech-5.0-470m-turboctc-nc | CC-BY-NC-SA-4.0 (NC) | 0.47 | 6.98 | 21,082 | 10.22 | 4.3 | 14.14 | 57.96 |
| 59 | ibm-granite/granite-speech-4.1-2b | Apache-2.0 (S) | 2.0 | 7.03 | 547 | 11.25 | 4.12 | 15.17 | 73.75 |
| 60 | nvidia/parakeet-tdt-0.6b-v3 | CC-BY-4.0 (S) | 0.6 | 7.04 | 6,322 | 11.52 | 4.14 | 13.53 | 78.81 |
| 62 | FermionResearch/Phonon-2.5-English | CC-BY-4.0 (S) | 0.6 | 7.05 | 2,111 | 12.3 | 4.47 | 13.74 | 82.12 |
| 63 | Qwen/Qwen3-ASR-0.6B-hf | Apache-2.0 (S) | 0.78 | 7.07 | 750 | 11.56 | 4.23 | 13.47 | 80.84 |
| 65 | ibm-granite/granite-speech-4.1-2b-nar | Apache-2.0 (S) | 2.0 | 7.16 | 2,113 | 11.19 | 4.24 | 15.1 | 53.78 |
| 66 | FermionResearch/Phonon-2.5 | CC-BY-4.0 (S) | 0.6 | 7.16 | 1,898 | 11.87 | 4.3 | 13.77 | 83.0 |
| 67 | SpeedAudio261119/SpeedASR-v1-65M | Apache-2.0 (S) | 0.07 | 7.38 | 203 | 12.34 | 4.46 | 13.61 | 77.46 |
| 68 | ibm-granite/granite-speech-5.0-470m-turboctc | Apache-2.0 (S) | 0.47 | 7.41 | 21,435 | 11.79 | 4.75 | 14.69 | 58.03 |
| 69 | ai-sage/GigaAM-Multilingual-v2 | MIT (S) | 0.78 | 7.44 | 3,057 | 14.79 | 3.74 | 14.63 | 59.38 |
| 70 | mistralai/Voxtral-Small-24B-2507 | Apache-2.0 (S) | 24.0 | 7.44 | 101 | 12.34 | 3.49 | 15.46 | 88.06 |
| 71 | nvidia/nemotron-speech-streaming-en-0.6b | NVIDIA Open Model (C) | 0.62 | 7.47 | 1,116 | 12.54 | 4.44 | 14.21 | 75.57 |
| 72 | qvac/TranscribePsy2-250M-EU-sub | Apache-2.0 (S) | 0.25 | 7.85 | 5,454 | 13.86 | 5.06 | 15.05 | 83.74 |
| 74 | soundsgoodai/Zipformer-cr-ctc-transducer-XL-290M | CC-BY-NC-4.0 (NC) | 0.29 | 8.07 | 22,109 | 13.67 | 5.57 | 16.7 | 72.54 |
| 75 | Nondual-Observer/Whisper-Large-v3-DOT-Cuckoo | Cuckoo research (NC) | 1.54 | 8.16 | 686 | 13.89 | 4.0 | 15.68 | 86.5 |
| 76 | openai/whisper-large-v3 | Apache-2.0 (S) | 2.0 | 8.24 | 471 | 13.73 | 3.95 | 15.66 | 87.31 |
| 77 | mistralai/Voxtral-Mini-3B-2507 | Apache-2.0 (S) | 5.0 | 8.32 | 180 | 15.66 | 4.9 | 16.24 | 84.68 |
| 78 | voxnexusai/VoxNexus-ASR-en-24M-v1 | VoxNexus Community 1.0 (C) | 0.02 | 8.38 | 360 | 15.54 | 4.52 | 13.85 | 69.3 |
| 79 | nvidia/canary-1b-v2 | CC-BY-4.0 (S) | 1.0 | 8.43 | 1,854 | 14.56 | 4.97 | 15.84 | 75.84 |
| 80 | OpenLLM-France/Luciole-8B-Audio-1.0 | Apache-2.0 (S) | 8.69 | 8.73 | 999 | 15.34 | 4.78 | 16.78 | 76.99 |
| 81 | openai/whisper-large-v3-turbo | MIT (S) | 0.8 | 8.75 | 809 | 13.69 | 4.77 | 15.95 | 85.76 |
| 83 | espnet/owsm_ctc_v4_1B | CC-BY-4.0 (S) | 1.0 | 9.26 | 783 | 16.12 | 6.66 | 17.01 | 49.93 |
| 84 | Trelis/streaming-transcription-1 | Apache-2.0 (S) | 2.04 | 9.26 | 721 | 22.36 | 5.13 | 16.08 | 82.66 |
| 85 | voxnexusai/VoxNexus-ASR-en-24M-v1-streaming | VoxNexus Community 1.0 (C) | 0.02 | 9.41 | 168 | 16.75 | 5.5 | 14.99 | 70.11 |
| 86 | hf-audio/omniasr-llm-7b-v2 | Apache-2.0 (S) | 7.81 | 9.51 | 145 | 15.36 | 4.85 | 16.06 | 65.65 |
| 87 | microsoft/VibeVoice-ASR-HF | MIT (S) | 8.0 | 9.54 | 218 | 19.5 | 4.74 | 17.17 | 83.2 |
| 88 | mistralai/Voxtral-Mini-4B-Realtime-2602 | Apache-2.0 (S) | 4.0 | 9.72 | 103 | 17.94 | 8.86 | 18.64 | 83.67 |
| 89 | nvidia/nemotron-3.5-asr-streaming-0.6b | OpenMDW-1.1 (C) | 0.64 | 11.09 | 1,353 | 20.14 | 7.3 | 18.44 | 59.78 |
| 90 | google/gemma-4-E4B-it | Apache-2.0 (S) | 7.94 | 13.2 | 161 | 26.38 | 6.19 | 21.34 | 77.73 |
| 91 | TelegramMessenger/TinyASR | GPL-3.0 (S, copyleft) | 0.06 | 15.07 | 438 | 24.66 | 12.0 | 24.78 | 70.99 |

Only the AISpeech ensemble (20.4B parameters, terms partly unread) and Odesa-1-pro (non-commercial, 99.8B) are open and ahead of Cohere 2.0. Among streaming-capable models, Nemotron English leads at 7.47%, but this board scores them offline.

**Long-form audio** (earnings calls and CORAAL interviews) matters for post-call transcripts. All 19 rows are shown ([board](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard)). Cohere 2.0 is the best open model here too, 0.81 points behind OtterAI.

| Rank | Model | Licence | Avg WER | RTFx, H200 | Earnings21 | Earnings22 | CORAAL |
|---|---|---|---|---|---|---|---|
| 1 | OtterAI/speech-v3.1 | commercial | 8.19 | – | 5.98 | 8.64 | 9.95 |
| 2 | elevenlabs/scribe_v2 | commercial | 8.45 | – | 6.19 | 9.7 | 9.47 |
| 3 | CohereLabs/cohere-transcribe-2.0 | Apache-2.0 (S) | 9.0 | 6,622 | 6.38 | 9.92 | 10.7 |
| 4 | assemblyai/assemblyai-stt-3-7 | commercial | 9.4 | – | 6.34 | 10.19 | 11.66 |
| 5 | CohereLabs/cohere-transcribe-2.0-nano | Apache-2.0 (S) | 9.48 | 16,106 | 6.54 | 10.31 | 11.58 |
| 6 | SperoAI/odesa-1-pro | CC-BY-NC-4.0 (NC) | 9.59 | 14 | 6.86 | 9.64 | 12.28 |
| 7 | reson8/resonant-1 | commercial | 9.74 | – | 6.73 | 10.19 | 12.3 |
| 8 | freetranscribe/parakeet-ft-v1 | not recorded | 9.81 | 986 | 6.98 | 10.09 | 12.35 |
| 9 | nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B | OpenMDW-1.1 (C) | 10.52 | 110 | 7.16 | 10.48 | 13.93 |
| 10 | TheStageAI/thewhisper-large-v3-turbo | CC-BY-4.0 (S) | 10.68 | 2,601 | 7.21 | 10.02 | 14.8 |
| 11 | oruk/oruk-fourier-2b | CC-BY-NC-4.0 (NC) | 10.92 | 189 | 7.43 | 10.83 | 14.5 |
| 12 | OpenWhispr/ribbon-1 | AGPL-3.0 (S, copyleft) | 11.05 | 1,456 | 7.75 | 10.85 | 14.54 |
| 13 | nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B-FP8 | OpenMDW-1.1 (C) | 11.6 | 227 | 8.27 | 12.59 | 13.95 |
| 14 | openai/gpt-transcribe | commercial | 12.1 | – | 8.67 | 12.17 | 15.47 |
| 15 | nvidia/parakeet-tdt-0.6b-v3 | CC-BY-4.0 (S) | 12.6 | 1,419 | 9.72 | 13.61 | 14.47 |
| 16 | openai/whisper-large-v3-turbo | MIT (S) | 12.82 | 374 | 9.28 | 12.64 | 16.54 |
| 17 | nvidia/parakeet-tdt-0.6b-v2 | CC-BY-4.0 (S) | 13.08 | 1,476 | 10.22 | 12.69 | 16.33 |
| 18 | openai/whisper-large-v3 | Apache-2.0 (S) | 13.1 | 162 | 9.2 | 12.58 | 17.52 |
| 19 | distil-whisper/distil-large-v3.5 | not recorded | 13.31 | 426 | 10.12 | 13.48 | 16.33 |

### Open ASR multilingual: Cohere 2.0 averages 3.70 over 11 languages, and Qwen or TheWhisper covers more

Averages cover only the languages each model supports, so **compare columns, not averages**. The board ranks by coverage first. French includes telephone sets, which lifts every French score. Chinese and Korean are CER. The table keeps open models with at least five languages and five commercial baselines. **Thirty-five of 83 rows are left out:** 20 open models with fewer than five languages, three faster-decoder repeats and 12 commercial systems. The board's Japanese, Urdu, Nepali, Armenian and other columns are in the notes file ([board](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard)).

| Rank | Model | Licence | Avg error | Languages of 16 | de | fr | es | it | pt | nl | pl | zh | ko | vi | tr | hi |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | gemini-transcribe-1 | commercial | 5.55 | 16 | 2.6 | 12.94 | 2.51 | 3.06 | 3.14 | 4.14 | 3.33 | 3.92 | 3.85 | 4.37 | 1.82 | 8.48 |
| 2 | gpt-transcribe | commercial | 7.48 | 16 | 2.84 | 12.67 | 2.74 | 3.48 | 3.74 | 4.32 | 3.15 | 3.04 | 4.2 | 5.4 | 2.49 | 8.59 |
| 4 | azure-speech-09-2026 | commercial | 4.66 | 14 | 1.78 | 10.59 | 2.17 | 2.26 | 2.94 | 2.9 | 2.28 | 1.89 | 3.75 | 5.3 | 1.82 | 9.14 |
| 5 | assemblyai-stt-3-7 | commercial | 7.82 | 14 | 2.0 | 8.92 | 2.24 | 3.08 | 3.18 | 3.55 | – | 2.27 | 3.99 | 6.38 | 3.24 | 6.74 |
| 8 | whisper-large-v3 | Apache-2.0 (S) | 15.76 | 16 | 4.0 | 14.2 | 3.35 | 4.51 | 4.94 | 4.43 | 3.82 | 4.78 | 4.34 | 11.68 | 3.81 | 29.86 |
| 9 | omniasr-llm-7b-v2 | Apache-2.0 (S) | 8.75 | 16 | 4.36 | 20.43 | 3.38 | 3.58 | 5.18 | 4.38 | 8.35 | 6.18 | 5.57 | 13.66 | 5.35 | 14.8 |
| 11 | thewhisper-large-v3-turbo | CC-BY-4.0 (S) | 5.03 | 13 | 3.02 | 10.34 | 2.85 | 3.15 | 3.62 | 4.11 | 3.59 | 4.27 | 4.53 | 7.65 | 3.71 | 8.96 |
| 14 | cohere-transcribe-2.0 | Apache-2.0 (S) | 3.7 | 11 | 2.03 | 8.83 | 2.15 | 2.33 | 2.82 | 3.58 | 2.56 | 3.16 | 3.79 | 4.44 | – | – |
| 16 | NVIDIA-Nemotron-3.5-Transcribe-30B-A4B | OpenMDW-1.1 (C) | 6.14 | 13 | 2.79 | 12.55 | 2.82 | 3.68 | 4.08 | 5.88 | 4.24 | 3.16 | 4.62 | 13.7 | 6.53 | 9.6 |
| 17 | NVIDIA-Nemotron-3.5-Transcribe-30B-A4B-FP8 | OpenMDW-1.1 (C) | 6.16 | 13 | 2.89 | 11.88 | 2.84 | 3.63 | 4.12 | 6.07 | 4.09 | 3.18 | 4.76 | 13.91 | 6.65 | 9.99 |
| 18 | odesa-1-pro | CC-BY-NC-4.0 (NC) | 4.81 | 11 | 2.28 | 10.73 | 2.44 | 3.15 | 3.34 | 4.07 | – | 2.54 | 4.01 | 5.83 | – | 9.56 |
| 20 | whisper-large-v3-turbo | MIT (S) | 15.07 | 15 | 6.12 | 14.83 | 3.85 | 5.43 | 4.62 | 5.69 | 4.48 | 5.5 | 4.51 | 12.46 | 4.14 | 41.55 |
| 21 | omniasr-llm-3b-v2 | Apache-2.0 (S) | 9.6 | 15 | 5.72 | 18.91 | 3.85 | 4.4 | 6.83 | 5.37 | 9.14 | 10.66 | 6.15 | 13.86 | 6.35 | 15.74 |
| 22 | omniasr-llm-1b-v2 | Apache-2.0 (S) | 9.65 | 15 | 5.87 | 18.88 | 4.18 | 4.76 | 7.04 | 5.72 | 8.48 | 8.4 | 6.54 | 14.05 | 6.85 | 15.14 |
| 23 | seamless-m4t-v2-large | CC-BY-NC-4.0 (NC) | 12.45 | 15 | 5.05 | 26.51 | 3.98 | 4.64 | 6.94 | 5.95 | 6.76 | 4.68 | 8.58 | 11.52 | 6.3 | 53.31 |
| 24 | TinyASR | GPL-3.0 (S, copyleft) | 8.74 | 15 | 6.68 | 18.64 | 6.57 | 7.91 | 9.14 | 8.6 | 5.54 | 5.55 | 5.01 | 5.84 | 5.16 | 13.3 |
| 25 | cohere-transcribe-2.0-nano | Apache-2.0 (S) | 5.22 | 11 | 3.42 | 11.23 | 3.11 | 3.49 | 3.82 | 5.0 | 4.5 | 5.49 | 4.33 | 7.26 | – | – |
| 26 | gemma-4-E4B-it | Apache-2.0 (S) | 13.99 | 16 | 7.59 | 20.21 | 6.3 | 8.72 | 8.62 | 11.36 | 12.8 | 13.96 | 6.35 | 15.8 | 5.17 | 14.31 |
| 27 | Qwen3-ASR-1.7B-hf | Apache-2.0 (S) | 7.16 | 13 | 3.88 | 12.89 | 3.7 | 5.42 | 6.16 | 7.89 | 13.03 | 2.12 | 4.23 | 8.04 | 6.81 | 12.74 |
| 28 | omniasr-ctc-7b-v2 | Apache-2.0 (S) | 16.85 | 15 | 5.92 | 28.47 | 4.44 | 4.71 | 6.5 | 7.32 | 9.47 | 11.73 | 8.5 | 19.6 | 7.51 | 22.58 |
| 29 | omniasr-ctc-3b-v2 | Apache-2.0 (S) | 17.25 | 15 | 6.14 | 32.34 | 4.52 | 5.09 | 6.54 | 7.53 | 6.48 | 11.32 | 7.92 | 19.45 | 7.96 | 24.85 |
| 31 | omniasr-llm-300m-v2 | Apache-2.0 (S) | 11.92 | 15 | 9.0 | 24.41 | 5.74 | 6.64 | 9.32 | 8.92 | 10.02 | 7.66 | 7.84 | 15.16 | 8.81 | 18.6 |
| 32 | Rumble-2-Flash | Apache-2.0 (S) | 7.37 | 13 | 5.52 | 14.03 | 3.73 | 5.09 | 6.46 | 6.78 | 5.86 | 6.56 | 5.72 | 8.97 | 5.74 | 14.7 |
| 33 | omniasr-ctc-1b-v2 | Apache-2.0 (S) | 18.2 | 15 | 8.4 | 35.92 | 5.61 | 6.44 | 9.0 | 9.78 | 9.32 | 15.42 | 10.37 | 25.84 | 11.13 | 25.43 |
| 34 | scribe_v2 | commercial | 4.13 | 8 | 2.28 | – | 2.32 | 2.51 | 2.9 | 3.26 | – | – | – | – | – | 8.45 |
| 35 | MOSS-Transcribe-Diarize | Apache-2.0 (S) | 12.73 | 13 | 7.98 | 16.31 | 5.49 | 8.52 | 7.24 | 14.52 | 11.12 | 3.16 | 5.13 | 17.76 | 10.28 | – |
| 36 | omniasr-ctc-300m-v2 | Apache-2.0 (S) | 26.48 | 15 | 16.37 | 40.24 | 9.97 | 11.54 | 14.29 | 18.29 | 14.88 | 19.77 | 13.68 | 34.78 | 20.56 | 37.6 |
| 37 | GigaAM-Multilingual-v2 | MIT (S) | 6.11 | 9 | 2.94 | 23.29 | 2.98 | 3.02 | 5.64 | 3.22 | 3.46 | – | – | – | – | – |
| 38 | Qwen3-ASR-0.6B-hf | Apache-2.0 (S) | 11.22 | 13 | 6.65 | 17.63 | 5.72 | 9.1 | 10.0 | 13.5 | 23.92 | 2.66 | 5.45 | 12.22 | 13.42 | 18.57 |
| 39 | Voxtral-Small-24B-2507 | Apache-2.0 (S) | 7.24 | 8 | 2.58 | 11.78 | 2.6 | 3.42 | 3.77 | 4.04 | – | – | – | – | – | 22.26 |
| 40 | VibeVoice-ASR-HF | MIT (S) | 24.54 | 14 | 14.12 | 32.6 | 6.59 | 12.23 | 7.78 | 16.37 | 14.8 | 7.12 | 8.66 | 43.37 | 15.05 | 39.94 |
| 41 | streaming-transcription-1 | Apache-2.0 (S) | 12.08 | 13 | 10.63 | 23.61 | 6.99 | 9.43 | 8.75 | 13.02 | 17.13 | 3.77 | 6.66 | 19.45 | 13.31 | 15.06 |
| 42 | TranscribePsy2-0.6B | Apache-2.0 (S) | 5.54 | 8 | 3.7 | 12.05 | 3.24 | 3.98 | 4.59 | 5.83 | 5.02 | – | – | – | – | – |
| 43 | nemotron-3.5-asr-streaming-0.6b | OpenMDW-1.1 (C) | 12.93 | 13 | 8.94 | 24.57 | 5.44 | 8.78 | 8.25 | 14.43 | 14.7 | 17.67 | 7.23 | 22.04 | 10.79 | 14.18 |
| 45 | ribbon-1 | AGPL-3.0 (S, copyleft) | 5.91 | 8 | 3.82 | 13.25 | 3.39 | 4.21 | 4.74 | 6.7 | 5.28 | – | – | – | – | – |
| 46 | parakeet-ultra | CC-BY-4.0 (S) | 5.94 | 8 | 3.78 | 13.01 | 3.4 | 4.14 | 4.88 | 6.69 | 5.06 | – | – | – | – | – |
| 47 | fluid-speech-pro | CC-BY-4.0 (S) | 6.04 | 8 | 3.76 | 14.29 | 3.38 | 4.16 | 4.88 | 6.82 | 4.98 | – | – | – | – | – |
| 48 | TranscribePsy2-250M-EU-sub | Apache-2.0 (S) | 6.4 | 8 | 4.69 | 13.39 | 3.75 | 4.08 | 5.46 | 5.51 | 6.44 | – | – | – | – | – |
| 50 | Voxtral-Mini-4B-Realtime-2602 | Apache-2.0 (S) | 10.28 | 10 | 6.34 | 19.23 | 4.19 | 6.44 | 6.22 | 9.18 | – | 10.47 | 5.67 | – | – | 25.38 |
| 52 | SOV-Transcribe-1 | Apache-2.0 (S) | 6.06 | 7 | 4.12 | 12.11 | 3.44 | 4.44 | 4.69 | 7.69 | – | – | – | – | – | – |
| 53 | canary-1b-v2 | CC-BY-4.0 (S) | 6.96 | 8 | 4.06 | 15.48 | 3.23 | 4.8 | 6.26 | 6.72 | 6.72 | – | – | – | – | – |
| 54 | parakeet-tdt-0.6b-v3 | CC-BY-4.0 (S) | 7.02 | 8 | 4.12 | 16.76 | 3.71 | 4.73 | 6.08 | 7.53 | 6.2 | – | – | – | – | – |
| 55 | Luciole-8B-Audio-1.0 | Apache-2.0 (S) | 6.68 | 7 | 3.76 | 16.55 | 3.34 | 3.84 | 5.31 | 5.23 | – | – | – | – | – | – |
| 56 | Voxtral-Mini-3B-2507 | Apache-2.0 (S) | 8.98 | 8 | 4.27 | 13.94 | 3.91 | 5.03 | 4.9 | 6.21 | – | – | – | – | – | 25.26 |
| 58 | Phonon-2.5 | CC-BY-4.0 (S) | 7.55 | 8 | 5.61 | 16.43 | 4.26 | 5.07 | 6.12 | 8.42 | 7.3 | – | – | – | – | – |
| 59 | Phi-4-multimodal-instruct | not recorded | 6.41 | 6 | 3.92 | 17.97 | 3.66 | 4.27 | 4.93 | – | – | 3.7 | – | – | – | – |
| 60 | Hojo-ASR-Multi-V1 | not recorded | 6.18 | 5 | 3.91 | 16.76 | 3.05 | 3.34 | 3.83 | – | – | – | – | – | – | – |
| 61 | granite-speech-4.1-2b-nar | Apache-2.0 (S) | 10.37 | 5 | 4.32 | 30.24 | 3.63 | – | 6.48 | – | – | – | – | – | – | – |

Cohere 2.0 beats every commercial baseline above on French, and Whisper-based TheWhisper beats stock Whisper on every European language listed. Among the open rows shown, Qwen3-ASR leads on Chinese (2.12) and is weak on Polish (13.03).

Cohere's own FLEURS table puts its rivals on one protocol. It is **vendor-run**, with CER for Japanese, Korean and Chinese ([Cohere card](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)). Four of the eight commercial rows are left out.

| Model | Licence | Avg | en | es | fr | de | it | pt | nl | pl | el | ar | ja | ko | vi | zh |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| cohere-transcribe-2.0 | Apache-2.0 (S) | 2.99 | 2.98 | 2.06 | 2.73 | 2.45 | 1.21 | 2.57 | 3.48 | 2.72 | 4.05 | 3.23 | 2.28 | 2.28 | 3.05 | 6.84 |
| Musci-ASR | Apache-2.0 (S) | 7.74 | 3.60 | 3.01 | 4.98 | 4.46 | 2.90 | 4.17 | 7.98 | 13.46 | 30.75 | 9.76 | 6.76 | 2.85 | 5.46 | 8.21 |
| Nemotron-3.5-Transcribe-30B | OpenMDW-1.1 (C) | 5.75 | 3.13 | 2.45 | 3.93 | 3.69 | 1.69 | 3.44 | 4.47 | 4.61 | 26.36 | 5.58 | 4.05 | 3.12 | 6.03 | 8.00 |
| Qwen3-ASR-1.7B | Apache-2.0 (S) | 6.83 | 3.06 | 2.73 | 4.10 | 3.93 | 2.31 | 3.70 | 6.86 | 12.04 | 26.95 | 9.02 | 5.28 | 2.67 | 5.57 | 7.39 |
| cohere-transcribe-03-2026 | not recorded | 5.33 | 5.54 | 3.32 | 4.29 | 4.05 | 2.50 | 4.18 | 5.64 | 5.25 | 7.86 | 7.27 | 4.05 | 3.78 | 6.26 | 10.68 |
| Voxtral-Small-24B | Apache-2.0 (S) | 6.00 | 2.85 | 1.95 | 2.96 | 2.63 | 1.42 | 2.27 | 3.86 | 8.27 | 16.13 | 7.87 | 7.85 | 6.75 | 7.70 | 11.47 |
| whisper-large-v3 | Apache-2.0 (S) | 5.31 | 3.95 | 2.53 | 5.01 | 3.77 | 2.09 | 3.37 | 5.39 | 4.49 | 11.11 | 9.50 | 4.61 | 2.69 | 8.17 | 7.61 |
| cohere-transcribe-2.0-nano | Apache-2.0 (S) | 4.51 | 3.95 | 2.68 | 4.31 | 3.68 | 1.73 | 3.55 | 4.80 | 5.44 | 7.38 | 4.35 | 4.17 | 2.67 | 5.54 | 8.83 |
| thewhisper-large-v3-turbo | CC-BY-4.0 (S) | 4.58 | 4.05 | 2.55 | 4.21 | 3.64 | 1.68 | 3.28 | 5.09 | 4.32 | 9.48 | 5.71 | 4.27 | 2.68 | 5.18 | 7.96 |
| parakeet-ultra | CC-BY-4.0 (S) | – | 4.18 | 2.79 | 4.34 | 4.35 | 2.12 | 3.84 | 6.57 | 5.93 | 31.69 | – | – | – | – | – |
| Rumble-2-Flash | Apache-2.0 (S) | 6.58 | 4.67 | 3.22 | 5.88 | 5.29 | 2.72 | 4.13 | 7.14 | 7.04 | 10.86 | 14.20 | 7.65 | 3.47 | 6.89 | 9.02 |
| parakeet-tdt-0.6b-v3 | CC-BY-4.0 (S) | – | 4.84 | 3.43 | 4.81 | 5.01 | 2.75 | 4.60 | 7.49 | 7.14 | 34.76 | – | – | – | – | – |
| Qwen3-ASR-0.6B | Apache-2.0 (S) | 11.82 | 4.11 | 4.35 | 6.97 | 6.43 | 4.98 | 5.91 | 13.98 | 24.44 | 48.13 | 17.99 | 8.50 | 3.28 | 8.68 | 7.73 |
| granite-5.0-470m-turboctc | Apache-2.0 (S) | – | 4.60 | 3.99 | 6.01 | 4.98 | 3.33 | 6.42 | – | – | – | – | 5.00 | – | – | – |
| MAI-Transcribe-2.5 | commercial | 2.38 | 2.39 | 1.56 | 2.15 | 2.31 | 0.85 | 1.85 | 2.82 | 1.60 | 2.97 | 3.28 | 1.65 | 2.08 | 2.28 | 5.46 |
| Voxtral Small Transcribe 3 | commercial | 2.80 | 2.44 | 1.59 | 2.27 | 2.18 | 0.88 | 1.96 | 3.07 | 2.09 | 3.54 | 3.90 | 2.63 | 2.50 | 3.39 | 6.72 |
| ElevenLabs Scribe v3 | commercial | 2.74 | 2.49 | 1.66 | 2.62 | 2.32 | 1.15 | 2.48 | 2.97 | 2.06 | 3.72 | 4.08 | 2.16 | 2.18 | 2.44 | 6.09 |
| OpenAI gpt-transcribe | commercial | 3.54 | 2.94 | 2.02 | 3.47 | 2.98 | 1.52 | 2.95 | 3.81 | 3.01 | 4.64 | 4.95 | 3.84 | 2.53 | 3.55 | 7.35 |

**Hindi in brief.** Full Indian-language tables, streaming picks and licences are in `11_indic_asr.md`.

| Model | Licence | Open ASR Hindi, OI-WER | Voice Arena Hindi calls, OI-WER | Note |
|---|---|---|---|---|
| Indic-Transcribe Core | custom (C) | – | **2.38** (1st of 42) | Indian languages; gated |
| TheWhisper large-v3-turbo | CC-BY-4.0 (S) | 8.96 | 5.59 (17th) | Best general-purpose strictly open row on both boards |
| SraVaani 1.0 and SraVaani 1.5 | MIT (S), gated | 11.38 (version 1.0) | 5.74 (19th) and 6.15 (21st) | Indian languages |
| Nemotron 3.5 Transcribe | OpenMDW-1.1 (C) | 9.6 | 5.97 (20th) | Offline, 30B |
| Qwen3-ASR 1.7B | Apache-2.0 (S) | 12.74 | 8.84 (29th) | – |
| Nemotron 3.5 ASR Streaming | OpenMDW-1.1 (C) | 14.18 | – | Streaming model |
| Trelis streaming-transcription-1 | Apache-2.0 (S) | 15.06 | 12.25 (41st) | Streaming model |
| Voxtral Mini 4B Realtime | Apache-2.0 (S) | 25.38 | – | Streaming model |
| Whisper large-v3 | Apache-2.0 (S) | 29.86 | – | Stock model |
| Best commercial | commercial | 6.54 (fonada/kapture-v3) | 2.47 (MAI-Transcribe-2.5) | – |

Sources: [Open ASR](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard), [Voice Arena](https://voicearena.com/stt-leaderboard).

**Maya Transcribe** (Apache-2.0, 782M parameters, fine-tuned from Qwen3-ASR-0.6B) handles Hindi and Hinglish only, in clips up to 30 s. It is on neither board above. Its independent result is a different test: **5.85% OI-WER on Voice of India Hindi, 3rd of 11 open models and 10th of 32 overall**, as reported on its card on 3 November 2026 and present in the board's [slice data](https://voiceofindia.ai/data/wer_by_slice.csv). The visible board uses a different scoring version, in which SraVaani 1.0 also reads 5.85%; on the scoring Maya's figure comes from, SraVaani 1.0 is at 7.36%. Its other figures are maker-run on 12,923 clips, **half of each set also having been used to choose the checkpoint**, so they flatter Maya ([Maya card](https://huggingface.co/maya-research/maya-transcribe)):

| Maker-run WER | Maya Transcribe (S) | Indic-Transcribe Flex (C) | Sarvam Saaras v3 (commercial) | Indic-Transcribe Core (C) |
|---|---|---|---|---|
| Macro average | **12.47** | 12.57 | 13.68 | 15.47 |
| Hindi–English code-mix | **16.97** | 17.05 | 20.69 | 43.03 |
| Phone calls (Gram Vaani) | 19.94 | 18.82 | 22.95 | **18.48** |

**Maya Transcribe is the strictly open pick for Hindi and Hinglish final transcripts**: it is small, Apache-2.0, has an independent Hindi result, and is the only strictly open model here with a published code-mix lead over Sarvam's API. Its base architecture is also the one Pipecat reaches through an OpenAI-compatible server. It is not a live-streaming pick: no streaming accuracy or latency is published, and the card calls vLLM realtime use untested for this checkpoint. Maya beats SraVaani 1.0 on shared scoring, but no shared test ranks it against TheWhisper or SraVaani 1.5, so test all three on your own calls. TheWhisper also covers other languages, and SraVaani other Indian ones.

### Pipecat's benchmark: Nemotron finalises in 221 ms at 1.95% error, and only the August snapshot includes it

This is the only board that runs Pipecat services. **The two snapshots must not be compared.** Hosted systems present in both fell sharply in three months: hosted Voxtral from 4.97% to 2.97%, ElevenLabs Scribe v2 Realtime from 3.12% to 1.31%. A change in the judge or scoring is the likely cause; the notes could not confirm it.

**August 2026, all 24 models** ([Pipecat site](https://www.pipecat.ai/benchmarks/speech-to-text)). The two NVIDIA rows were self-hosted with no network leg, so their latency lead over hosted rows is partly an artefact.

| Model | Weights and hosting | Pooled WER % | P50 ms | P95 ms | P99 ms |
|---|---|---|---|---|---|
| Meta muse-voice-transcribe-1.0 | commercial, hosted | 0.83 | 392 | 1,292 | 1,922 |
| AssemblyAI universal-3-6-pro | commercial, hosted | 0.96 | 307 | 401 | 498 |
| Speechmatics linden-1 | commercial, hosted | 1.05 | 369 | 438 | 690 |
| Speechmatics | commercial, hosted | 1.07 | 495 | 676 | 736 |
| Azure | commercial, hosted | 1.18 | 1,016 | 1,345 | 1,791 |
| AssemblyAI universal-3-5-pro | commercial, hosted | 1.22 | 282 | 354 | 393 |
| Cartesia ink-2 | commercial, hosted | 1.25 | 299 | 328 | 1,584 |
| Soniox stt-rt-v5 | commercial, hosted | 1.27 | 260 | 305 | 313 |
| Soniox stt-rt-v4 | commercial, hosted | 1.29 | 249 | 281 | 310 |
| AssemblyAI u3-rt-pro | commercial, hosted | 1.34 | 335 | 534 | 613 |
| Deepgram nova-3-general | commercial, hosted | 1.62 | 247 | 298 | 326 |
| AWS | commercial, hosted | 1.75 | 1,136 | 1,527 | 1,897 |
| NVIDIA Nemotron 3.0 ASR (en) | open, self-hosted | 1.95 | 221 | 238 | 252 |
| Google gemini-3.5-transcribe-live | commercial, hosted | 2.24 | 458 | 532 | 599 |
| Smallest AI pulse | commercial, hosted | 2.37 | 398 | 533 | 1,593 |
| OpenAI gpt-realtime-whisper | commercial, hosted | 2.73 | 740 | 878 | 1,080 |
| Google latest-long | commercial, hosted | 2.85 | 878 | 1,155 | 1,570 |
| AssemblyAI universal-streaming-english | commercial, hosted | 3.02 | 256 | 362 | 417 |
| OpenAI gpt-4o-transcribe | commercial, hosted | 3.06 | 637 | 965 | 1,655 |
| ElevenLabs scribe_v2_realtime | commercial, hosted | 3.12 | 281 | 348 | 407 |
| Gradium default | commercial, hosted | 3.71 | 570 | 596 | 622 |
| Cartesia ink-whisper | commercial, hosted | 4.36 | 266 | 364 | 898 |
| NVIDIA Nemotron 3.5 ASR (multilingual) | open, self-hosted | 4.58 | 236 | 253 | 266 |
| Mistral voxtral-mini-transcribe-realtime-2602 | commercial, hosted | 4.97 | 525 | 973 | 1,913 |

"Nemotron 3.0 ASR (en)" is the English streaming model under the NVIDIA Open Model License; "3.5" is under OpenMDW-1.1. On accuracy the English model ranks 13th of 24, at roughly twice the error of the leaders.

**November 2026, all 27 hosted systems** ([README](https://github.com/pipecat-ai/stt-benchmark)). No self-hosted open model was measured. Mistral's hosted Voxtral row is the nearest proxy for the open Voxtral Realtime weights.

| Model (all hosted) | Pooled WER % | P50 ms | P95 ms | P99 ms |
|---|---|---|---|---|
| Google Gemini Transcribe Live 1 | 0.35 | 425 | 506 | 562 |
| Zoom zoom-scribe-en-pro | 0.43 | 391 | 586 | 675 |
| Zoom zoom-scribe-en | 0.48 | 305 | 392 | 436 |
| xAI grok-voice-transcribe-2.0 | 0.58 | 1126 | 1608 | 1948 |
| AssemblyAI assemblyai-stt-3-7-realtime-agent | 0.60 | 289 | 412 | 514 |
| AssemblyAI universal-3-6-pro | 0.62 | 308 | 399 | 440 |
| AssemblyAI universal-3-5-pro | 0.66 | 362 | 547 | 661 |
| Zoom zoom-scribe-multilingual | 0.71 | 375 | 553 | 637 |
| Cartesia ink-2 | 0.72 | 264 | 285 | 298 |
| Soniox stt-rt-v6 | 0.73 | 287 | 350 | 360 |
| ElevenLabs scribe_v3_live | 0.74 | 280 | 302 | 315 |
| Meta muse-voice-transcribe-1.0 | 0.74 | 360 | 1106 | 1825 |
| Speechmatics linden-1 | 0.84 | 345 | 386 | 404 |
| Soniox stt-rt-v4 | 1.00 | 280 | 348 | 360 |
| Azure | 1.03 | 945 | 1134 | 1650 |
| Deepgram nova-3-general | 1.03 | 271 | 349 | 372 |
| Soniox stt-rt-v5 | 1.03 | 282 | 346 | 360 |
| Rime | 1.10 | 257 | 294 | 333 |
| Google gemini-3.5-transcribe-live | 1.28 | 461 | 533 | 593 |
| ElevenLabs scribe_v2_realtime | 1.31 | 275 | 292 | 307 |
| AWS | 1.32 | 736 | 1062 | 1392 |
| Smallest AI pulse | 1.32 | 252 | 732 | 1090 |
| OpenAI gpt-realtime-whisper | 1.51 | 759 | 934 | 1097 |
| OpenAI gpt-4o-transcribe | 2.05 | 782 | 1058 | 1298 |
| Gradium default | 2.06 | 520 | 532 | 535 |
| Google latest-long | 2.52 | 798 | 946 | 1246 |
| Mistral voxtral-mini-transcribe-realtime-2602 | 2.97 | 616 | 783 | 938 |

A 16 December entry in the same repository gives Deepgram nova-3 1.03% at 271 ms.

**Running this benchmark is the cheapest way to settle the choice.** It accepts any Pipecat `STTService`. Add a factory to `src/stt_benchmark/services.py`, register it in `STT_SERVICES`, add the key to the `ServiceName` enum, then run ([README](https://github.com/pipecat-ai/stt-benchmark)):

```bash
uv sync
uv run stt-benchmark download --num-samples 100
uv run stt-benchmark run --services <key>
uv run stt-benchmark ground-truth
uv run stt-benchmark wer
uv run stt-benchmark report
```

### Independent accuracy boards: Cohere 2.0 sits within 0.1 points of the leader on US phone calls

**Artificial Analysis AA-WER v2.2.** Every open-weight model with a score, plus six commercial baselines; the remaining scored rows are commercial and left out. Several open models were measured through hosted APIs, and "open" is the site's own label. **Cohere 2.0 is not listed**; "Cohere Transcribe" is the earlier model ([board](https://artificialanalysis.ai/speech-to-text)).

| Rank | Model and host | Licence | AA-WER % | Agent talk % | VoxPopuli % | Earnings22 % |
|---|---|---|---|---|---|---|
| 1 | Seed ASR 2.5 | commercial | 1.59 | 1.69 | 1.31 | 1.67 |
| 3 | Scribe v3, ElevenLabs | commercial | 1.87 | 1.38 | 1.44 | 3.29 |
| 4 | MAI-Transcribe-2.5 | commercial | 1.88 | 1.54 | 1.33 | 3.12 |
| 8 | Zoom Scribe V2.1 Pro | commercial | 1.98 | 1.36 | 1.61 | 3.57 |
| 12 | SOV-Transcribe-1, Salesforce | Apache-2.0 (S) | 2.17 | 1.59 | 1.47 | 4.02 |
| 15 | AssemblyAI-STT-3.7 | commercial | 2.44 | 1.58 | 1.49 | 5.09 |
| 21 | Mistral Voxtral Small | Apache-2.0 (S) | 2.69 | 2.18 | 1.69 | 4.74 |
| 23 | Nemotron 3.5 Transcribe | OpenMDW-1.1 (C) | 2.76 | 1.73 | 1.95 | 5.63 |
| 30 | Nova-3, Deepgram | commercial | 3.31 | 3.12 | 2.11 | 4.89 |
| 32 | Inkling (256K), Thinking Machines | Apache-2.0 (S) | 3.35 | 2.90 | 2.19 | 5.41 |
| 36 | Voxtral Mini Transcribe, Mistral | not recorded | 3.69 | 2.97 | 2.26 | 6.57 |
| 40 | Whisper Large v3, OpenAI | Apache-2.0 (S) | 3.93 | 3.27 | 2.32 | 6.89 |
| 41 | Qwen3 ASR Flash, Alibaba | not recorded | 3.94 | 2.94 | 3.95 | 5.94 |
| 43 | WhisperX | not recorded | 3.98 | 3.10 | 2.89 | 6.84 |
| 44 | Whisper Large v2, OpenAI | not recorded | 4.03 | 3.29 | 2.39 | 7.14 |
| 47 | Canary Qwen 2.5B, NVIDIA | not recorded | 4.16 | 3.03 | 4.34 | 6.24 |
| 51 | Parakeet TDT 0.6B V3, NVIDIA | CC-BY-4.0 (S) | 4.48 | 4.17 | 3.31 | 6.25 |
| 52 | Whisper Large v3 Turbo, OpenAI | MIT (S) | 4.48 | 3.34 | 3.85 | 7.40 |
| 54 | Cohere Transcribe | not recorded | 4.52 | 3.03 | 5.36 | 6.68 |
| 59 | Parakeet RNNT 1.1B, NVIDIA | not recorded | 5.39 | 4.34 | 3.93 | 8.93 |
| 62 | Raon Speech | not recorded | 5.85 | 5.73 | 4.65 | 7.30 |
| 63 | Parakeet TDT 0.6B V2, NVIDIA | not recorded | 6.51 | 5.86 | 4.60 | 9.72 |
| 67 | Gemma 4 12B, Google | Apache-2.0 (S) | 8.50 | 7.64 | 5.30 | 13.40 |
| 68 | Qwen3 Omni, Alibaba | not recorded | 10.51 | 16.95 | 2.65 | 5.50 |

**Voice Arena, real phone calls.** Each cell is the score on the private set with its rank. US English and Hindi use OI-WER; the other three use semantic WER, so columns do not compare with each other. The boards hold 68, 66, 62, 47 and 42 systems; the table keeps the general-purpose open models and nine commercial baselines. Indian-language models are in `11_indic_asr.md` ([board](https://voicearena.com/stt-leaderboard)).

| System | Licence | US English | Indian English | Brazilian Portuguese | Romanian | Hindi |
|---|---|---|---|---|---|---|
| Cohere Transcribe 2 | Apache-2.0 (S) | 1.49 (#2) | 1.81 (#3) | 5.05 (#3) | – | – |
| Cohere Transcribe 2 Nano | Apache-2.0 (S) | 1.70 (#7) | 1.94 (#5) | 5.74 (#10) | – | – |
| Odesa-1-pro | CC-BY-NC-4.0 (NC) | 1.68 (#6) | 1.73 (#1) | 5.96 (#16) | 9.32 (#17) | 6.65 (#23) |
| Qwen3-ASR | Apache-2.0 (S) | 1.93 (#18) | 2.41 (#23) | 8.46 (#42) | 30.80 (#42) | 8.84 (#29) |
| SOV-Transcribe-1 | Apache-2.0 (S) | 1.93 (#19) | 2.12 (#10) | 7.13 (#32) | – | – |
| Oruk Fourier 2B | CC-BY-NC-4.0 (NC) | 1.94 (#22) | 2.53 (#28) | – | – | – |
| Nemotron 3.5 Transcribe | OpenMDW-1.1 (C) | 1.97 (#24) | 2.76 (#38) | 6.30 (#22) | 14.78 (#31) | 5.97 (#20) |
| TheWhisper Large v3 Turbo | CC-BY-4.0 (S) | 2.02 (#28) | 2.26 (#17) | 5.47 (#8) | 8.20 (#16) | 5.59 (#17) |
| Rumble-2-Flash | Apache-2.0 (S) | 2.14 (#31) | 2.55 (#31) | 7.93 (#37) | 11.47 (#25) | – |
| Fluid Speech Pro | CC-BY-4.0 (S) | 2.22 (#33) | 2.65 (#34) | 6.37 (#23) | 15.04 (#32) | – |
| Parakeet | CC-BY-4.0 (S) | 2.35 (#36) | 3.03 (#46) | 8.61 (#46) | 19.19 (#34) | – |
| Granite Speech | Apache-2.0 (S) | 2.70 (#48) | 2.96 (#44) | – | – | – |
| Cohere Transcribe (03-2026) | not recorded | 2.95 (#51) | 3.44 (#50) | 8.88 (#51) | – | – |
| Voxtral-Small-24B-2507 (open weights) | Apache-2.0 (S) | 2.97 (#52) | 2.34 (#21) | 5.83 (#11) | – | – |
| TurboCTC | build not stated | 3.42 (#60) | 3.40 (#49) | – | – | – |
| omniASR-LLM-7B | Apache-2.0 (S) | 4.28 (#63) | 13.34 (#66) | 8.73 (#48) | 12.12 (#27) | – |
| Canary | CC-BY-4.0 (S) | 4.63 (#65) | 4.14 (#57) | 9.71 (#52) | 14.66 (#30) | – |
| streaming-transcription-1 | Apache-2.0 (S), streaming | 5.35 (#66) | 5.26 (#61) | 14.25 (#62) | 11.20 (#24) | 12.25 (#41) |
| Nemotron 3.5 Streaming | OpenMDW-1.1 (C), streaming | 5.69 (#68) | 5.98 (#63) | 10.43 (#55) | – | – |
| Zoom Scribe v2.1 Pro | commercial | 1.42 (#1) | 1.74 (#2) | – | – | – |
| MAI-Transcribe-2.5 | commercial | 1.63 (#4) | 2.06 (#9) | 5.89 (#14) | 5.49 (#1) | 2.47 (#2) |
| AssemblyAI-STT-3.7 | commercial | 1.57 (#3) | – | 5.58 (#9) | 23.98 (#37) | – |
| Scribe v3 | commercial | 1.87 (#11) | 2.24 (#16) | 6.19 (#20) | 6.52 (#4) | 4.88 (#12) |
| Universal-3.7 Pro Realtime | commercial | 1.92 (#17) | 2.54 (#29) | – | – | – |
| Scribe v3 Realtime | commercial | 2.01 (#25) | 2.30 (#18) | 6.87 (#30) | 7.31 (#13) | 9.22 (#31) |
| Gemini Transcribe Live 1 | commercial | 2.47 (#39) | 2.45 (#24) | 6.16 (#18) | 6.97 (#8) | – |
| Voxtral Mini Transcribe Realtime | commercial | 3.12 (#56) | 3.28 (#48) | 8.51 (#44) | 12.50 (#28) | 11.44 (#39) |
| Nova-3 (Streaming) | commercial | 4.25 (#62) | 6.06 (#64) | 10.66 (#57) | 30.69 (#41) | 9.33 (#32) |

The two open streaming models finish at or near the bottom in US English, behind every open utterance-level model.

**Bluejay MISTT.** All 18 rows classed as open-weight, plus 11 commercial baselines; 98 commercial rows are left out. The degradation columns use only 100 clips each. "Severe" combines G.711 coding, 5% packet loss and 10 dB noise ([board](https://research.getbluejay.ai/benchmarks/mistt/leaderboard), [method](https://research.getbluejay.ai/benchmarks/mistt/methodology)).

| Rank | System | Licence | Mode | English WER % | TTFS p50 / p95 ms | First partial ms | Clean | Light | Moderate | Severe | Crosstalk | Non-English % |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Omi Medical-2 | commercial | batch | 3.16 | – | – | 1.40 | 2.08 | 5.09 | 7.33 | 6.85 | 10.11 |
| 2 | AssemblyAI-STT-3.7 | commercial | batch | 3.20 | – | – | 1.92 | 1.64 | 3.45 | 4.69 | 11.26 | 12.27 |
| 3 | Cohere Transcribe 2 | Apache-2.0 (S) | batch | 3.22 | – | – | 1.96 | 2.04 | 3.73 | 4.09 | 13.10 | 11.20 |
| 4 | Omi Medical-2 Realtime | commercial | stream | 3.26 | 155 / 326 | 279 | 1.76 | 2.44 | 5.21 | 6.81 | 4.93 | 11.40 |
| 5 | MAI-Transcribe-2 | commercial | batch | 3.33 | – | – | 2.04 | 2.08 | 3.28 | 3.61 | 4.49 | 12.72 |
| 10 | MAI-Transcribe-2 Streaming | commercial | stream | 3.43 | 102 / 226 | 302 | 2.09 | 2.64 | 4.20 | 4.60 | 7.62 | 12.78 |
| 11 | SOV-Transcribe-1 | Apache-2.0 (S) | batch | 3.44 | – | – | 2.36 | 2.32 | 5.09 | 5.81 | 11.34 | 12.00 |
| 13 | Nemotron 3.5 Transcribe 30B-A4B | OpenMDW-1.1 (C) | batch | 3.54 | – | – | 2.44 | 2.72 | 7.33 | 8.25 | 12.86 | 11.79 |
| 17 | Zoom Scribe EN Pro | commercial | batch | 3.63 | – | – | 1.92 | 2.72 | 3.57 | 3.89 | 6.37 | – |
| 27 | Cohere Transcribe 2 Nano | Apache-2.0 (S) | batch | 3.84 | – | – | 2.64 | 2.64 | 6.37 | 7.17 | 17.67 | 11.59 |
| 33 | AssemblyAI-STT-3.7-Realtime-Agent | commercial | stream | 3.97 | 101 / 227 | 213 | 2.36 | 2.48 | 4.17 | 4.97 | 5.05 | 12.07 |
| 37 | Ink-2 | commercial | stream | 4.02 | 72 / 97 | 1,115 | 2.68 | 3.36 | 7.61 | 8.41 | 9.98 | 9.79 |
| 43 | Fluid Speech Pro | CC-BY-4.0 (S) | batch | 4.04 | – | – | 2.68 | 2.96 | 8.09 | 9.29 | 7.73 | 10.99 |
| 57 | Scribe v3 Live | commercial | stream | 4.33 | 84 / 120 | 388 | 3.28 | 3.04 | 6.45 | 8.25 | 9.25 | 12.84 |
| 60 | Rumble-2-Flash | Apache-2.0 (S) | batch | 4.42 | – | – | 3.08 | 3.25 | 8.97 | 9.70 | 12.54 | 12.51 |
| 70 | Parakeet TDT 0.6B v3 (Together) | CC-BY-4.0 (S) | batch | 4.65 | – | – | 2.96 | 3.28 | 7.81 | 9.34 | 31.37 | 11.06 |
| 87 | Parakeet TDT 0.6B v2 | CC-BY-4.0 (S) | batch | 5.16 | – | – | 4.01 | 3.77 | 8.89 | 9.86 | 24.72 | – |
| 93 | Nova-3 Streaming | commercial | stream | 5.43 | 103 / 170 | 848 | 4.05 | 5.41 | 14.30 | 17.55 | 23.92 | 15.30 |
| 104 | Voxtral Mini 3B (DeepInfra) | Apache-2.0 (S) | batch | 6.35 | – | – | 4.81 | 5.09 | 10.30 | 10.62 | 19.31 | 12.53 |
| 107 | Whisper (fal) | not recorded | batch | 6.42 | – | – | 4.45 | 4.41 | 12.38 | 13.54 | 16.51 | 16.24 |
| 110 | Whisper Large v3 (Together) | Apache-2.0 (S) | batch | 6.50 | – | – | 4.57 | 4.77 | 10.02 | 11.70 | 12.86 | 14.03 |
| 112 | Flux English | commercial | stream | 6.58 | 95 / 217 | 334 | 4.13 | 5.69 | 15.43 | 19.39 | 24.76 | – |
| 113 | Whisper-1 | not recorded | batch | 6.63 | – | – | 4.57 | 5.13 | 9.70 | 11.90 | 13.26 | 13.41 |
| 114 | Nemotron 3 ASR Streaming 80 ms (Together) | Nemotron (C), checkpoint unclear | stream | 6.73 | 128 / 152 | 590 | 4.37 | 4.97 | 14.50 | 16.15 | 19.03 | – |
| 115 | Whisper Large v3 Turbo (Groq) | MIT (S) | batch | 6.88 | – | – | 4.93 | 5.29 | 11.90 | 13.18 | 19.71 | 15.99 |
| 116 | Nemotron 3 ASR Streaming 160 ms | Nemotron (C), checkpoint unclear | stream | 6.94 | 185 / 198 | 717 | 4.97 | 6.05 | 13.02 | 16.03 | 18.43 | – |
| 120 | Whisper Large v3 Turbo (Telnyx) | MIT (S) | batch | 7.31 | – | – | 4.81 | 5.33 | 11.70 | 12.90 | 20.31 | 17.50 |
| 121 | Voxtral Mini Realtime 2602 | Apache-2.0 (S) | stream | 7.56 | 401 / 581 | 1,080 | 7.33 | 8.69 | 16.63 | 18.19 | 19.15 | 15.33 |
| 127 | Voxtral Small 2507 | Apache-2.0 (S) | batch | 26.71 | – | – | 16.23 | 18.15 | 19.19 | 18.27 | 21.68 | 14.89 |

The board names its NVIDIA streaming model "Nemotron 3 ASR", which could be the English or the multilingual checkpoint. Voxtral Small's 26.71% conflicts with its good results elsewhere and points to a serving fault.

**Coval, streaming APIs, 30-day view.** Both open rows and eight commercial baselines; 26 rows are left out ([board](https://benchmarks.coval.ai/benchmarks/word-error-rate)).

| Rank | Model | Host | Licence | WER | TTFS ms | First partial ms | Pipecat clips | Accents | Clipping | Far field | Noise gaps | Phone codec |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Scribe Pro v2.1 | Zoom | commercial | 1.2 | 113 | – | 0.9 | 1.2 | 1.4 | 1.2 | 1.5 | 1.3 |
| 2 | STT 3.7 Realtime Agent | AssemblyAI | commercial | 1.4 | 59 | 446 | 1.1 | 2.0 | 1.8 | 1.6 | 1.6 | 1.3 |
| 3 | Scribe | Zoom | commercial | 1.5 | 49 | – | 1.1 | 1.5 | 2.0 | 1.7 | 1.8 | 1.9 |
| 8 | Universal 3.5 Pro | AssemblyAI | commercial | 1.7 | 95 | 445 | 1.4 | 2.4 | 1.9 | 2.1 | 1.7 | 1.5 |
| 10 | Qwen3 ASR Fast | Nari Labs | Apache-2.0 (S) | 2.0 | 41 | 1756 | 1.2 | 2.7 | 3.8 | 2.6 | 2.2 | 1.9 |
| 12 | Qwen3 ASR 1.7b | Baseten | Apache-2.0 (S) | 2.4 | 37 | 766 | 1.4 | 3.0 | 4.1 | 2.8 | 2.6 | 3.6 |
| 14 | Scribe v3 Live | ElevenLabs | commercial | 2.8 | 73 | 892 | 1.3 | 3.0 | 6.6 | 3.8 | 4.7 | 2.6 |
| 19 | Ink 2 | Cartesia | commercial | 3.4 | 131 | 1614 | 1.4 | 4.3 | 7.6 | 5.1 | 3.7 | 3.3 |
| 29 | Nova 3 | Deepgram | commercial | 5.3 | 80 | 972 | 2.6 | 5.1 | 12.8 | 8.1 | 6.7 | 5.4 |
| 34 | Flux | Deepgram | commercial | 6.6 | 99 | 474 | 3.1 | 6.5 | 17.0 | 10.3 | 8.0 | 6.6 |

**These are the only independent end-of-speech latencies for a strictly open model.** Qwen3-ASR finalises as fast as any commercial leader, but on someone else's tuned hosting. Its first partial arrives after 0.8 to 1.8 s, so it behaves like an utterance-level model.

**Real-STT Bench, pre-recorded track.** Unscripted multi-party calls, the hardest audio of any board. All open rows and five commercial baselines; 24 commercial rows are left out ([board](https://peoplemakethings.com/real-talk)). Ranges overlap widely, so neighbouring ranks are ties. Cohere 2.0 is not listed.

| Rank | Model | Licence | WER % | 95% range |
|---|---|---|---|---|
| 1 | Zoom Scribe v2.1 Pro | commercial | 23.5 | ±2.0 |
| 3 | STT-3.7 | commercial | 23.7 | ±2.0 |
| 4 | MAI-Transcribe-2 | commercial | 23.9 | ±2.5 |
| 8 | Ishiki ASR 1.0 | CC-BY-4.0 (S) | 24.3 | ±1.9 |
| 9 | Oruk Fourier 2B | CC-BY-NC-4.0 (NC) | 24.6 | ±1.6 |
| 10 | Musci ASR Qwen | Apache-2.0 (S) | 24.8 | ±1.7 |
| 13 | TheWhisper Large v3 Turbo | CC-BY-4.0 (S) | 25.4 | ±1.8 |
| 14 | Scribe v2 | commercial | 25.6 | ±2.6 |
| 15 | Oruk Qwen ASR 1.7B | not recorded | 25.8 | ±1.6 |
| 18 | SOV-Transcribe-1 | Apache-2.0 (S) | 26.3 | ±2.3 |
| 20 | Fluid Speech Pro | CC-BY-4.0 (S) | 26.3 | ±1.7 |
| 23 | Voxtral Small | Apache-2.0 (S) | 27.3 | ±2.8 |
| 25 | Parakeet Ultra | CC-BY-4.0 (S) | 27.4 | ±2.0 |
| 26 | Nemotron 3.5 | OpenMDW-1.1 (C) | 27.5 | ±2.4 |
| 27 | ARK-ASR 0.6B | Apache-2.0 (S) | 27.6 | ±2.7 |
| 30 | Voxtral Mini | Apache-2.0 (S) | 28.2 | ±2.5 |
| 31 | SpeedASR v1 65M | Apache-2.0 (S) | 28.3 | ±2.8 |
| 33 | Phonon 2.5 English | CC-BY-4.0 (S) | 28.9 | ±1.9 |
| 34 | Qwen3-ASR 1.7B | Apache-2.0 (S) | 29.0 | ±2.7 |
| 35 | Granite 4.1 2B NAR | Apache-2.0 (S) | 29.1 | ±2.3 |
| 37 | Parakeet TDT 0.6B v2 | CC-BY-4.0 (S) | 29.6 | ±2.2 |
| 39 | Nova-3 | commercial | 29.7 | ±2.3 |
| 41 | Whisper Large v2 | not recorded | 30.7 | ±2.9 |
| 42 | OWSM CTC v4 1B | CC-BY-4.0 (S) | 30.7 | ±2.3 |
| 43 | Nemotron Speech Streaming 0.6B | NVIDIA Open Model (C) | 30.8 | ±3.3 |
| 44 | Parakeet TDT v3 | CC-BY-4.0 (S) | 30.9 | ±2.9 |
| 45 | Granite Speech 4.1 2B | Apache-2.0 (S) | 31.3 | ±2.6 |
| 46 | Canary 1B v2 | CC-BY-4.0 (S) | 31.4 | ±2.9 |
| 48 | Luciole 8B Audio | Apache-2.0 (S) | 31.9 | ±3.8 |
| 49 | Audio8 ASR 0.1B | not recorded | 32.0 | ±3.5 |
| 51 | Voxtral Mini Realtime 4B | Apache-2.0 (S) | 33.0 | ±3.6 |
| 52 | MOSS Transcribe Diarize | Apache-2.0 (S) | 33.0 | ±8.6 |
| 56 | omniASR LLM 7B v2 | Apache-2.0 (S) | 35.1 | ±3.2 |
| 57 | VibeVoice ASR | MIT (S) | 35.2 | ±3.8 |
| 58 | Zipformer XL 290M | CC-BY-NC-4.0 (NC) | 35.3 | ±3.2 |
| 59 | TranscribePsy 250M | not recorded | 35.5 | ±3.3 |
| 60 | Qwen3-ASR 0.6B | Apache-2.0 (S) | 35.5 | ±8.1 |
| 61 | Nemotron 3.5 ASR Streaming | OpenMDW-1.1 (C) | 35.8 | ±3.5 |
| 62 | Granite Speech 5.0 2B | Apache-2.0 (S) | 36.2 | ±9.4 |
| 63 | Niagara 84M | not recorded | 36.5 | ±3.9 |
| 64 | Granite 5.0 TurboCTC | not recorded | 36.9 | ±3.4 |
| 65 | omniASR CTC 7B v2 | Apache-2.0 (S) | 39.7 | ±4.9 |
| 66 | ASR4All L | not recorded | 39.8 | ±4.4 |
| 68 | Gemma 4 E4B | Apache-2.0 (S) | 42.9 | ±4.8 |
| 69 | Fun-ASR Nano | not recorded | 44.2 | ±5.7 |
| 70 | Whisper Large v3 Turbo | MIT (S) | 47.3 | ±11.6 |
| 71 | Whisper Large v3 | Apache-2.0 (S) | 49.7 | ±8.9 |

**ISSEN**, meaning score ↑ over 25 languages with short, code-switched and poor-network clips. Models that skip a language lose points for it ([board](https://multilingualsttbench.com/); other configurations in the notes file).

| Rank | Configuration | Licence | Meaning % ↑ | P50 ms | P90 ms |
|---|---|---|---|---|---|
| 1 | GPT-6.3 Astra (Fast) | commercial | 95.10 | 1,371 | 2,254 |
| 3 | MAI-Transcribe-2.5 | commercial | 87.58 | 305 | 485 |
| 11 | Soniox STT-RT v6 + context | commercial | 83.90 | 101 | 141 |
| 20 | Cohere Transcribe 2, self-hosted vLLM | Apache-2.0 (S) | 79.35 | 362 | 650 |
| 31 | Cohere Transcribe 2 Nano, self-hosted vLLM | Apache-2.0 (S) | 72.94 | 197 | 351 |
| 37 | Whisper large-v3, self-hosted on one L4 | Apache-2.0 (S) | 69.23 | 490 | 688 |

### Streaming accuracy against delay: open models trail by 3.4 points at best and lose more as delay shrinks

**Artificial Analysis streaming board.** The five open rows and 14 commercial baselines; 30 rows are left out ([board](https://artificialanalysis.ai/speech-to-text)).

| Rank | Model | Licence | Final WER % | Agent talk % | Time to final (s) | Time to first partial (s) |
|---|---|---|---|---|---|---|
| 1 | Qwen Audio 3.1 ASR Flash Message Streaming | commercial | 1.87 | 1.61 | 0.793 | 0.211 |
| 2 | Zoom Scribe V2.1 Pro Live | commercial | 2.20 | 1.57 | 0.660 | 0.553 |
| 3 | MAI-Transcribe-2-Streaming | commercial | 2.33 | 2.01 | 0.128 | 0.122 |
| 4 | Gemini Transcribe Live 1 | commercial | 2.43 | 1.52 | 0.330 | 0.224 |
| 6 | ElevenLabs Scribe v3 Live | commercial | 2.66 | 2.48 | 0.081 | 0.072 |
| 10 | Cartesia Ink Preview (external endpoints) | commercial | 2.91 | 2.51 | 0.105 | 0.089 |
| 14 | AssemblyAI-STT-3.7-Realtime-Agent | commercial | 3.03 | 2.10 | 0.101 | 0.100 |
| 15 | Voxtral Mini Transcribe Realtime 3 960ms | commercial | 3.06 | 2.81 | 1.119 | 0.230 |
| 19 | Voxtral Mini Transcribe Realtime 3 480ms | commercial | 3.32 | 3.18 | 0.755 | 0.270 |
| 26 | Inworld Realtime STT 1 | commercial | 3.90 | 3.29 | 0.071 | 0.068 |
| 27 | Deepgram Nova-3 Realtime | commercial | 4.19 | 3.96 | 0.069 | 0.064 |
| 28 | Speechmatics Agent STT Linden 1 | commercial | 4.23 | 3.25 | 0.157 | 0.128 |
| 29 | Soniox v6 Real-Time | commercial | 4.35 | 3.37 | 0.080 | 0.061 |
| 36 | Nemotron 3 ASR 1120ms | Nemotron (C), checkpoint unclear | 5.22 | 4.86 | 0.418 | 0.362 |
| 38 | Deepgram Flux | commercial | 5.72 | 5.03 | 0.045 | 0.044 |
| 39 | Nemotron 3 ASR 560ms | Nemotron (C), checkpoint unclear | 5.78 | 5.49 | 0.252 | 0.215 |
| 41 | Nemotron 3 ASR 80ms, Together AI | Nemotron (C), checkpoint unclear | 7.05 | 6.86 | 0.070 | 0.062 |
| 43 | Nemotron 3 ASR 160ms | Nemotron (C), checkpoint unclear | 7.48 | 7.92 | 0.098 | 0.073 |
| 47 | Nemotron 3 ASR 80ms | Nemotron (C), checkpoint unclear | 8.32 | 8.71 | 0.073 | 0.041 |

At a comparable time to final near 0.1 s, MAI-Transcribe-2 reaches 2.33% and Nemotron 7.48%.

**Real-STT streaming track.** The four open rows with the best and two familiar commercial baselines; 18 rows are left out. Time to final is blank for open rows ([board](https://peoplemakethings.com/real-talk)).

| Rank of 25 | Model | Licence | WER % | 95% range | Time to final (s) |
|---|---|---|---|---|---|
| 1 | MAI-Transcribe-2 Streaming | commercial | 28.2 | ±4.5 | 0.21 |
| 13 | AssemblyAI STT-3.7 Realtime | commercial | 35.6 | ±4.8 | 0.07 |
| 15 | Deepgram Nova-3 Realtime | commercial | 36.5 | ±4.9 | 0.16 |
| 18 | Nemotron Speech Streaming 0.6B | NVIDIA Open Model (C) | 38.7 | ±4.9 | – |
| 21 | Voxtral Mini Realtime 4B | Apache-2.0 (S) | 43.1 | ±5.0 | – |
| 22 | Nemotron 3.5 ASR Streaming | OpenMDW-1.1 (C) | 43.6 | ±5.0 | – |
| 25 | ASR4All L | not recorded | 62.4 | ±4.9 | – |

On this hard audio the English Nemotron is statistically level with Deepgram Nova-3, while Voxtral is not clearly separated from Nemotron.

**What each open model gains from waiting (vendor-reported).** Test sets differ by row, so read across rows, not down.

| Model | Licence | Delay settings | WER % at each setting | Test |
|---|---|---|---|---|
| [Nemotron Speech Streaming en 0.6B](https://huggingface.co/nvidia/nemotron-speech-streaming-en-0.6b) | NVIDIA Open Model (C) | 80 / 160 / 560 / 1,120 ms | 8.43 / 7.67 / 7.07 / 6.93 | Eight English sets |
| [Nemotron 3.5 ASR Streaming](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b) | OpenMDW-1.1 (C) | 80 / 160 / 320 / 560 / 1,120 ms | 10.38 / 10.00 / 9.49 / 9.12 / 8.84 | FLEURS, 15 languages, language given |
| [Voxtral Mini 4B Realtime](https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602) | Apache-2.0 (S) | 160 / 240 / 480 / 960 / 2,400 ms | 12.60 / 10.80 / 8.72 / 7.70 / 6.73 | FLEURS, 13 languages |
| [Trelis streaming-transcription-1](https://huggingface.co/Trelis/streaming-transcription-1) | Apache-2.0 (S) | 480 ms | English 5.57, Hindi 14.42 | FLEURS, 100 clips |
| [Parakeet Realtime EOU 120M](https://huggingface.co/nvidia/parakeet_realtime_eou_120m-v1) | NVIDIA Open Model (C) | 160 ms | 9.30 | Eight English sets |
| [Kyutai STT 2.6B en](https://arxiv.org/abs/2509.08753) | CC-BY-4.0 (S) | 2,500 ms | 6.4 | Eight Open ASR sets |
| [Kyutai STT 1B en/fr](https://huggingface.co/kyutai/stt-1b-en_fr) | CC-BY-4.0 (S) | 500 ms; about 125 ms after its VAD fires ([Kyutai](https://kyutai.org/stt)) | Chart only | – |
| [Moonshine streaming tiny / small / medium](https://huggingface.co/UsefulSensors/moonshine-streaming-medium) | MIT (S) | Model size, not delay | 12.01 / 7.84 / 6.65 | Eight English sets |
| [Qwen3-ASR 1.7B](https://huggingface.co/Qwen/Qwen3-ASR-1.7B) | Apache-2.0 (S) | Offline / own streaming mode | 2.69 / 3.33 | LibriSpeech, FLEURS en and zh |
| [Qwen3-ASR 0.6B](https://huggingface.co/Qwen/Qwen3-ASR-0.6B) | Apache-2.0 (S) | Offline / own streaming mode | 3.48 / 4.40 | Same |

**Chunking a model that was not built to stream costs far more than using a native one.** An independent CPU and GPU study found Nemotron's error rose by a factor of 1.03 from batch to streaming, against 1.77 for Qwen3-ASR 1.7B and at least 1.74 for Parakeet TDT and Canary ([arXiv 2604.14493](https://arxiv.org/html/2604.14493v2)). Run Qwen, Cohere and Parakeet on whole turns.

### Robustness: Cohere 2.0 survives noise and distance; names, emails and crosstalk defeat every open model

**Far field and noise, open models only (FFASR).** The table keeps the models that also appear elsewhere in this section; 42 of 70 rows, mostly small, older or derivative models, are left out ([board](https://huggingface.co/spaces/treble-technologies/ffasr)).

| Rank | Model | Licence | Avg WER | Near field | SNR >14 dB | SNR 8–12 dB | SNR <6 dB | Moving talker, high SNR | RTFx, L4 batch 1 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | CohereLabs/cohere-transcribe-2.0 | Apache-2.0 (S) | 8.13 | 3.58 | 4.78 | 7.83 | 16.34 | 5.23 | 39.0 |
| 4 | ishiki-labs/ishiki-asr-1.0 | CC-BY-4.0 (S) | 10.34 | 3.60 | 5.54 | 10.14 | 22.09 | 6.21 | 10.8 |
| 5 | oruk/oruk-fourier-2b | CC-BY-NC-4.0 (NC) | 11.39 | 3.80 | 6.10 | 11.34 | 24.30 | 6.94 | 16.9 |
| 7 | Musci-research/Musci-ASR-qwen-1019-hf | Apache-2.0 (S) | 12.81 | 3.85 | 6.52 | 13.24 | 27.62 | 7.85 | 26.9 |
| 8 | CohereLabs/cohere-transcribe-2.0-nano | Apache-2.0 (S) | 12.95 | 4.03 | 7.25 | 12.87 | 27.64 | 8.23 | 72.1 |
| 10 | Qwen/Qwen3-ASR-1.7B | Apache-2.0 (S) | 13.41 | 3.76 | 6.74 | 13.89 | 29.26 | 8.17 | 24.1 |
| 12 | TheStageAI/thewhisper-large-v3-turbo | CC-BY-4.0 (S) | 14.32 | 4.20 | 8.08 | 14.59 | 30.41 | 9.06 | 142.9 |
| 13 | ibm-granite/granite-speech-5.0-2b | Apache-2.0 (S) | 14.78 | 4.63 | 8.03 | 14.90 | 31.58 | 9.15 | 21.4 |
| 15 | ibm-granite/granite-speech-4.1-2b-nar | Apache-2.0 (S) | 15.16 | 4.07 | 8.22 | 16.41 | 31.95 | 9.09 | 195.4 |
| 17 | ibm-granite/granite-speech-5.0-470m-turboctc-nc | CC-BY-NC-SA-4.0 (NC) | 15.76 | 4.36 | 9.10 | 16.69 | 32.89 | 10.27 | 509.4 |
| 19 | ibm-granite/granite-speech-5.0-470m-turboctc | Apache-2.0 (S) | 15.89 | 4.34 | 9.25 | 17.03 | 32.93 | 10.29 | 516.5 |
| 20 | Reson8/Rumble-2-Flash | Apache-2.0 (S) | 16.20 | 4.25 | 8.57 | 17.21 | 34.78 | 10.29 | 45.2 |
| 21 | ibm-granite/granite-speech-4.1-2b | Apache-2.0 (S) | 16.35 | 4.28 | 8.21 | 16.28 | 36.63 | 9.37 | 21.8 |
| 22 | salesforce-sovereign-intelligence/SOV-Transcribe-1 | Apache-2.0 (S) | 16.42 | 3.60 | 7.73 | 16.44 | 37.92 | 8.62 | 15.8 |
| 23 | FluidVoice-Labs/fluid-speech-pro | CC-BY-4.0 (S) | 16.50 | 4.35 | 9.70 | 17.44 | 34.50 | 10.54 | 194.0 |
| 24 | Qwen/Qwen3-ASR-0.6B | Apache-2.0 (S) | 16.97 | 4.37 | 9.59 | 18.24 | 35.68 | 11.32 | 25.4 |
| 26 | nvidia/parakeet-tdt-0.6b-v2 | CC-BY-4.0 (S) | 17.52 | 4.26 | 10.10 | 18.94 | 36.77 | 10.87 | 161.3 |
| 27 | openai/whisper-large-v3 | Apache-2.0 (S) | 18.02 | 3.87 | 8.98 | 18.76 | 40.49 | 10.04 | 18.2 |
| 29 | nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B | OpenMDW-1.1 (C) | 18.23 | 3.81 | 8.86 | 18.43 | 41.84 | 9.78 | 19.6 |
| 30 | nvidia/parakeet-tdt-0.6b-v3 | CC-BY-4.0 (S) | 18.26 | 4.79 | 10.14 | 19.63 | 38.48 | 11.86 | 149.9 |
| 41 | mistralai/Voxtral-Mini-3B-2507 | Apache-2.0 (S) | 21.58 | 4.07 | 10.62 | 22.94 | 48.68 | 12.25 | 18.0 |
| 42 | nvidia/canary-1b-v2 | CC-BY-4.0 (S) | 21.62 | 4.47 | 10.42 | 22.65 | 48.93 | 12.11 | 46.5 |
| 50 | FunAudioLLM/SenseVoiceSmall | FunASR Model License (C) | 25.44 | 6.81 | 17.49 | 28.91 | 48.53 | 19.37 | 125.8 |
| 52 | espnet/owsm_ctc_v4_1B | CC-BY-4.0 (S) | 28.02 | 8.33 | 19.68 | 32.51 | 51.56 | 20.72 | 122.9 |
| 58 | mistralai/Voxtral-Mini-4B-Realtime-2602 | Apache-2.0 (S) | 30.65 | 4.75 | 18.83 | 36.66 | 62.37 | 20.78 | 1.2 |
| 65 | UsefulSensors/moonshine-streaming-small | MIT (S) | 50.25 | 6.14 | 34.09 | 61.20 | 99.56 | 32.97 | 35.2 |
| 66 | google/gemma-4-12B-it | Apache-2.0 (S) | 56.16 | 6.71 | 29.54 | 68.04 | 120.33 | 32.16 | 1.5 |
| 69 | microsoft/VibeVoice-ASR | MIT (S) | 58.41 | 5.45 | 31.69 | 79.50 | 117.00 | 33.90 | 8.6 |

The near-field column is nearly flat, from 3.6% to 4.8% for most models. Noise separates them: below 6 dB, Cohere 2.0 makes about a quarter of Voxtral Realtime's errors.

**Far field with commercial systems (Voice Arena).** All open rows and seven commercial baselines; 33 rows are left out ([board](https://voicearena.com/far-field-bench)). Cohere 2.0 beats every streaming system on the board.

| Rank | System | Licence | OI-WER avg | 0–6 dB | 6–12 dB | 12–22 dB |
|---|---|---|---|---|---|---|
| 1 | Scribe v2.1 Pro | commercial | 6.52 | 8.18 | 6.28 | 5.1 |
| 2 | MAI-Transcribe-2.5 | commercial | 6.68 | 8.4 | 6.51 | 5.13 |
| 4 | Cohere Transcribe 2.0 | Apache-2.0 (S) | 7.35 | 8.96 | 7.19 | 5.9 |
| 5 | Cohere Transcribe 2.0 Nano | Apache-2.0 (S) | 9.83 | 12.85 | 9.49 | 7.16 |
| 8 | STT 3.7 Realtime Agent | commercial | 12.01 | 16.7 | 11.36 | 7.96 |
| 12 | Scribe v3 Live | commercial | 14.59 | 20.95 | 13.54 | 9.32 |
| 19 | SOV-Transcribe-1 | Apache-2.0 (S) | 16.21 | 22.49 | 15.59 | 10.55 |
| 20 | Parakeet-TDT-0.6B-v3 | CC-BY-4.0 (S) | 16.68 | 22.58 | 16.08 | 11.39 |
| 23 | Cohere Transcribe (03-2026) | not recorded | 16.95 | 21.84 | 16.52 | 12.48 |
| 25 | Qwen3-ASR-1.7B | Apache-2.0 (S) | 17.15 | 23.36 | 16.67 | 11.43 |
| 30 | Qwen3-ASR-0.6B | Apache-2.0 (S) | 21.15 | 27.61 | 21.05 | 14.81 |
| 31 | Scribe v2 Realtime | commercial | 21.18 | 29.76 | 20.45 | 13.36 |
| 32 | Nemotron 3.5 Transcribe | OpenMDW-1.1 (C) | 21.89 | 29.99 | 21.25 | 14.42 |
| 42 | Nova-3 (Streaming) | commercial | 33.6 | 44.35 | 33.04 | 23.48 |
| 46 | Voxtral Mini Transcribe Realtime | commercial | 43.08 | 54.59 | 43.18 | 31.56 |
| 47 | Whisper Large v3 | Apache-2.0 (S) | 45.25 | 51.62 | 44.99 | 39.14 |
| 48 | Whisper Large v3 Turbo | MIT (S) | 45.65 | 51.45 | 45.59 | 39.91 |

**Entities.** Task success needs every entity in the sentence to be right. Open rows down to rank 91 and six commercial baselines are shown; 68 rows are left out, ten of them open models ranked 92nd to 101st ([board](https://voicearena.com/entity-bench)).

| Rank | System | Licence | Task success % | Entity accuracy % | Names % | Email % | Codes % | Digits % |
|---|---|---|---|---|---|---|---|---|
| 1 | Zoom Scribe v2.1 Pro | commercial | 31.3 | 76.0 | 34.5 | 39.2 | 93.2 | 97.6 |
| 3 | ElevenLabs Scribe v3 | commercial | 27.7 | 73.8 | 26.2 | 31.1 | 90.0 | 98.5 |
| 9 | Microsoft MAI-Transcribe-2.5 | commercial | 24.6 | 72.5 | 26.0 | 29.1 | 93.4 | 98.5 |
| 14 | AssemblyAI STT 3.7 Realtime Agent | commercial | 23.7 | 71.1 | 23.4 | 28.3 | 89.4 | 95.6 |
| 19 | ElevenLabs Scribe v3 Live | commercial | 21.5 | 69.2 | 24.2 | 24.0 | 90.4 | 97.0 |
| 20 | Cohere Transcribe 2 | Apache-2.0 (S) | 21.3 | 68.8 | 22.9 | 29.8 | 91.7 | 96.3 |
| 21 | Mistral Voxtral Small 24B | Apache-2.0 (S) | 20.8 | 68.3 | 22.9 | 27.6 | 89.3 | 96.0 |
| 27 | Salesforce SOV-Transcribe-1 | Apache-2.0 (S) | 18.9 | 67.2 | 19.0 | 25.8 | 84.0 | 93.6 |
| 31 | OpenAI Whisper large-v3 | Apache-2.0 (S) | 18.6 | 66.2 | 22.0 | 23.5 | 88.7 | 95.0 |
| 37 | Qwen3-ASR 1.7B | Apache-2.0 (S) | 17.9 | 65.4 | 17.6 | 21.4 | 86.9 | 93.3 |
| 44 | Cohere Transcribe 2 Nano | Apache-2.0 (S) | 16.7 | 65.1 | 20.4 | 24.1 | 89.6 | 96.2 |
| 49 | Mistral Voxtral Mini 4B Realtime | Apache-2.0 (S) | 16.5 | 62.2 | 19.8 | 22.3 | 80.8 | 91.8 |
| 52 | TheStage TheWhisper Large v3 Turbo | CC-BY-4.0 (S) | 16.0 | 64.0 | 20.0 | 23.0 | 89.4 | 94.7 |
| 57 | Musci-ASR qwen-1019 | Apache-2.0 (S) | 15.7 | 63.5 | 16.8 | 22.3 | 82.8 | 91.5 |
| 58 | NVIDIA Nemotron 3.5 Transcribe 30B-A4B | OpenMDW-1.1 (C) | 15.7 | 63.4 | 17.5 | 19.3 | 66.2 | 91.6 |
| 59 | ARK-ASR 3B | not recorded | 15.4 | 62.7 | 16.2 | 25.8 | 83.3 | 90.7 |
| 65 | Deepgram Nova-3 Streaming | commercial | 13.8 | 60.6 | 15.8 | 20.8 | 78.8 | 89.7 |
| 68 | Reson8 Rumble-2 Flash | Apache-2.0 (S) | 13.6 | 60.8 | 16.7 | 20.0 | 83.3 | 92.9 |
| 69 | FluidVoice Fluid Speech Pro | CC-BY-4.0 (S) | 13.4 | 61.7 | 18.0 | 22.5 | 88.2 | 93.8 |
| 71 | NVIDIA Canary 1B v2 | CC-BY-4.0 (S) | 13.2 | 61.1 | 16.6 | 22.3 | 84.6 | 91.9 |
| 73 | Moondream Parakeet Ultra | CC-BY-4.0 (S) | 12.9 | 60.6 | 16.2 | 19.9 | 87.1 | 93.8 |
| 74 | Qwen3-ASR 0.6B | Apache-2.0 (S) | 12.9 | 60.1 | 14.3 | 20.0 | 82.0 | 89.9 |
| 77 | IBM Granite Speech 5.0 2B | Apache-2.0 (S) | 12.0 | 58.7 | 16.7 | 18.4 | 70.6 | 69.5 |
| 79 | Fun-ASR MLT Nano 2512 | not recorded | 11.6 | 57.7 | 13.9 | 11.8 | 78.4 | 91.7 |
| 80 | Moonshine Streaming Medium | MIT (S) | 10.6 | 55.3 | 12.8 | 15.9 | 75.1 | 86.8 |
| 81 | NVIDIA Parakeet TDT 0.6B v3 | CC-BY-4.0 (S) | 10.2 | 57.7 | 13.6 | 16.9 | 81.8 | 90.0 |
| 83 | MOSS Transcribe Preview 2B | not recorded | 9.4 | 55.2 | 7.6 | 13.7 | 75.7 | 86.8 |
| 84 | Fun-ASR Nano 2512 | not recorded | 9.3 | 54.6 | 11.2 | 11.4 | 78.8 | 88.2 |
| 85 | Cohere Transcribe 03-2026 | not recorded | 9.1 | 51.5 | 11.8 | 18.2 | 63.9 | 76.7 |
| 87 | Meta omniASR LLM 7B | Apache-2.0 (S) | 8.3 | 53.5 | 15.1 | 1.5 | 86.4 | 85.2 |
| 88 | Moonshine Base | MIT (S) | 7.5 | 51.2 | 9.1 | 14.0 | 73.5 | 84.4 |
| 90 | IBM Granite Speech 5.0 470M TurboCTC | build not stated | 6.0 | 51.1 | 12.7 | 0.2 | 66.2 | 83.6 |
| 91 | NVIDIA Nemotron 3.5 ASR Streaming 0.6B | OpenMDW-1.1 (C) | 5.8 | 48.5 | 9.7 | 2.0 | 66.8 | 80.2 |

**Even the best system completes under a third of these tasks, and the best open model a fifth.** Read back emails, names and codes, or collect them by keypad. Biasing helps where it exists: keyword prompts cut Qwen3-ASR 1.7B's WER on `earnings22-keywords` from 11.86% to 9.19% (vendor-run by [Argmax](https://github.com/argmaxinc/OpenBench/blob/main/BENCHMARKS.md)). NVIDIA reports contextual keyword recall rising from 58.16% to 96.05% for Nemotron 3.5 Transcribe ([card](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B)).

**Invented words on silence, noise and music (Hush-Bench).** Three of 27 rows are left out: Udgam's own Shruti, a wav2vec build and a Cactus runtime. The operator sells a recogniser ([dataset](https://huggingface.co/datasets/udgamlabs/hush-bench), [write-up](https://udgamlabs.com/blog/hush-bench)).

| System | Licence | Clips with invented words | Silence | Noise | Music |
|---|---|---|---|---|---|
| Kyutai STT 1B (en/fr) | CC-BY-4.0 (S) | 0.0% | 0% | 0% | 0% |
| Nemotron 3.5 ASR streaming 0.6B | OpenMDW-1.1 (C) | 0.0% | 0% | 0% | 0% |
| Qwen3-ASR 1.7B | Apache-2.0 (S) | 0.0% | 0% | 0% | 0% |
| Voxtral Mini 4B Realtime | Apache-2.0 (S) | 0.0% | 0% | 0% | 0% |
| Canary 1B v2 | CC-BY-4.0 (S) | 0.2% | 0% | 0.3% | 0% |
| Moonshine Streaming tiny | MIT (S) | 0.5% | 2.0% | 0% | 0% |
| Parakeet TDT 0.6B v3 | CC-BY-4.0 (S) | 1.2% | 1.3% | 1.0% | 1.4% |
| Qwen3-ASR 0.6B | Apache-2.0 (S) | 1.5% | 3.3% | 0% | 2.3% |
| Granite Speech 5.0 470M CTC | build not stated | 2.3% | 8.0% | 1.0% | 0% |
| Moonshine Streaming small | MIT (S) | 3.5% | 8.7% | 1.0% | 3.3% |
| Moonshine Streaming medium | MIT (S) | 4.1% | 0% | 0.3% | 12% |
| Whisper large-v3-turbo, faster-whisper with its own VAD | MIT (S) | 7.1% | 0% | 2.7% | 18% |
| Vosk small en | Apache-2.0 (S) | 25% | 29% | 22% | 25% |
| Whisper large-v3-turbo, English set | MIT (S) | 58% | 47% | 59% | 64% |
| Whisper large-v3-turbo (transformers) | MIT (S) | 58% | 47% | 59% | 66% |
| Whisper large-v3 | Apache-2.0 (S) | 71% | 79% | 78% | 56% |
| Whisper large-v3-turbo, faster-whisper | MIT (S) | 83% | 85% | 80% | 87% |
| Whisper large-v3-turbo, openai-whisper | MIT (S) | 87% | 76% | 87% | 94% |
| Whisper medium | not recorded | 90% | 65% | 96% | 99% |
| Whisper tiny | not recorded | 92% | 97% | 89% | 93% |
| Whisper base | not recorded | 94% | 99% | 98% | 86% |
| Whisper small | not recorded | 95% | 91% | 95% | 100% |
| Distil-Whisper large-v3.5 | not recorded | 99% | 100% | 98% | 100% |
| Granite Speech 5.0 2B | Apache-2.0 (S) | 99% | 99% | 99% | 100% |

Stock Whisper and Granite 5.0 2B invent text on most non-speech clips. A VAD in front fixes this: with Silero v6.2 gating the audio, every system tested falls to 1.8% or less. Cohere 2.0 has no independent row; its own card claims 0.00%, and 0.61% for Nano ([card](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)). HALAS and MUSAN studies, which reach the same verdict on Whisper, are in the notes file.

**Telephone audio.**

| Evidence | Result | Who ran it |
|---|---|---|
| [MISTT](https://research.getbluejay.ai/benchmarks/mistt/leaderboard) severe telephony, clean → degraded | Cohere 2.0 1.96 → 4.09; Nemotron 80 ms 4.37 → 16.15; Voxtral Realtime 7.33 → 18.19; best commercial (MAI-2) 2.04 → 3.61 | Independent |
| MISTT crosstalk | Cohere 2.0 13.10; Nemotron 80 ms 19.03; Parakeet v3 31.37; MAI-2 4.49 | Independent |
| [Coval](https://benchmarks.coval.ai/benchmarks/word-error-rate) phone codec | Qwen3-ASR 1.9 and 3.6; Zoom and AssemblyAI 1.3 | Independent |
| [Open ASR](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard) French telephone sets (two) | Cohere 2.0 13.84 / 20.4; AssemblyAI STT-3.7 15.13 / 20.22; Voxtral Realtime 41.35 / 32.09; Nemotron 3.5 streaming 49.15 / 46.35 | Independent |
| [Parakeet v2](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2) (CC-BY-4.0), 16 kHz → 8 kHz μ-law | 6.05 → 6.32 | Vendor |
| [Parakeet v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) (CC-BY-4.0), SNR 10 / 5 / 0 / −5 dB | 7.12 / 8.23 / 11.66 / 19.88 against 6.34 clean | Vendor |
| [Riva Parakeet 1.1B CTC](https://docs.nvidia.com/nim/speech/latest/reference/performances/asr/performance.html), read speech against CallHome calls | 6.34 against 46.09 at best latency | Vendor |

Crosstalk is the open models' clearest weakness on phone lines.

### Efficiency: every concurrency figure is a vendor claim, and none covers Cohere or Voxtral

**Concurrent real-time streams per GPU.**

| Model | Licence | Streams on one H100 | Conditions |
|---|---|---|---|
| [Nemotron Speech Streaming en](https://huggingface.co/blog/nvidia/nemotron-speech-asr-scaling-voice-agents) | NVIDIA Open Model (C) | 560 | 320 ms chunks |
| Same, on Modal | same | 127 clients at 182 ms median delay | 560 ms chunks; load tested, not the limit |
| [Nemotron 3.5 ASR Streaming](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b) | OpenMDW-1.1 (C) | about 240 / 2,400 | 80 / 1,120 ms chunks |
| [Kyutai STT](https://kyutai.org/stt) | CC-BY-4.0 (S) | 400 | 64 on one L40S at 3× real time |
| Voxtral Mini 4B Realtime, Trelis, Moonshine | Apache-2.0, Apache-2.0, MIT (S) | None published | – |
| Cohere 2.0, Qwen3-ASR per turn | Apache-2.0 (S) | None published | – |

**Nemotron ASR Streaming on NVIDIA's NIM**, 160 ms chunks, server batch 128, largest load tested. Every stream replays one short read-speech clip, and production use of the NIM needs a paid licence ([NVIDIA](https://docs.nvidia.com/nim/speech/latest/reference/performances/asr/performance.html)). At batch 512 the H100 was tested to 2,900 streams.

| GPU | English: streams; mean / P95 ms | Multilingual: streams; mean / P95 ms |
|---|---|---|
| H100 | 2,048; 63.8 / 149.6 | 2,048; 51.0 / 114.8 |
| A100 | 1,536; 1288.4 / 2625.2 | 1,536; 420.6 / 798.9 |
| L40S | 2,048; 68.0 / 158.9 | 2,048; 61.5 / 136.2 |
| DGX Spark | 1,024; 1517.4 / 3069.3 | 1,024; 1225.0 / 2432.4 |
| B200 | 2,048; 45.1 / 78.9 | 2,048; 42.5 / 109.8 |
| B300 | 2,048; 61.4 / 137.0 | 2,048; 44.1 / 98.2 |
| RTX 6000 Pro | 2,048; 37.4 / 92.1 | 2,048; 34.6 / 94.5 |

The A100 and DGX Spark rows exceed one second and are past their useful limit. The NIM, card and blog figures use different chunk sizes and software, so they do not form one curve.

**Offline speed per request and in batch** (audio seconds per second).

| Model | Licence | One request, L4 ([FFASR](https://huggingface.co/spaces/treble-technologies/ffasr)) | Batch, H200 ([Open ASR](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard)) | Vendor figure |
|---|---|---|---|---|
| Granite 5.0 470M TurboCTC | Apache-2.0 (S) | 516.5 | 21,435 | – |
| Parakeet TDT 0.6B v3 | CC-BY-4.0 (S) | 149.9 | 6,322 | – |
| TheWhisper large-v3-turbo | CC-BY-4.0 (S) | 142.9 | 1,211 | 285 at batch 1 on H100, compiled |
| Cohere 2.0 Nano | Apache-2.0 (S) | 72.1 | 20,472 | 8,120 on H100, vLLM, 128 requests |
| Cohere 2.0 | Apache-2.0 (S) | 39.0 | 8,718 | 4,310, same conditions |
| Qwen3-ASR 1.7B | Apache-2.0 (S) | 24.1 | 836 | – |
| Nemotron 3.5 Transcribe 30B | OpenMDW-1.1 (C) | 19.6 | 473 | 2,690 at 1,024 requests on H100 |
| Whisper large-v3 | Apache-2.0 (S) | 18.2 | 471 | – |
| Voxtral Mini 4B Realtime | Apache-2.0 (S) | **1.2** | 103 | – |

At 39× real time, a 3 s turn needs about 80 ms of Cohere decoding on an L4. That is derived, and excludes queueing and network time. **Voxtral Realtime barely keeps pace with one stream on an L4**, so plan a larger GPU.

**CPU.** The first three rows come from [Picovoice](https://github.com/Picovoice/speech-to-text-benchmark), a competing vendor, on 10 cores of a Ryzen 9 5900X. Core-hours are for 100 hours of audio.

| Model | Licence | WER % | Speed or latency | Memory | Source |
|---|---|---|---|---|---|
| Nemotron 3.5 ASR Streaming | OpenMDW-1.1 (C) | 7.8 streaming | 243 core-hours; 450 ms word latency | 5,060 MB | Picovoice |
| Moonshine streaming tiny / small / medium | MIT (S) | 23.9 / 13.4 / 10.6 streaming | 103 / 222 / 336 core-hours; 780 / 650 / 640 ms | 295 / 640 / 1,085 MB | Picovoice |
| Whisper tiny / base / small / medium | not recorded | 12.7 / 9.5 / 7.0 / 6.1 batch | 15.8 / 32.3 / 98.8 / 152.2 core-hours | – | Picovoice |
| Nemotron 3.5 ASR Streaming, int8, sherpa-onnx | OpenMDW-1.1 (C) | All words right on a few synthetic calls | Final 0.37 s after speech, four-core i5-8250U | about 0.7 GB | [Blog test](https://agentropic.ai/blog/local-models/nemotron-3-5-asr-streaming-0-6b/) |
| faster-whisper small, int8 | not recorded | 69% Hindi word match | 2.2–2.5 s per English turn, same laptop | about 0.3 GB | Same blog |
| Nemotron English streaming, ONNX int8 | NVIDIA Open Model (C) | 8.01 | 7.25× real time on 32 EPYC cores | 1.28 GB file | [arXiv](https://arxiv.org/html/2604.14493v2) |
| Qwen3-ASR 1.7B, chunked | Apache-2.0 (S) | 10.45 | 0.49×, below real time | 4.70 GB | Same study |
| Parakeet TDT 0.6B v3, chunked | CC-BY-4.0 (S) | 12.83 | 1.38× | 2.51 GB | Same study |
| Canary 1B v2, chunked | CC-BY-4.0 (S) | 12.45 | 2.93× | 6.36 GB | Same study |
| Moonshine streaming tiny / small / medium | MIT (S) | – | Response 69 / 165 / 269 ms on Linux x86; 237 / 527 / 802 ms on Raspberry Pi 5 | – | [Vendor](https://moonshine-voice.readthedocs.io/en/stable/moonshine-vs-whisper/) |
| TinyASR | GPL-3.0 (S, copyleft) | 7.77 on FLEURS English | 120× on four Apple M5 Pro threads | about 46 MB | [Developer](https://dkaraush.github.io/tinyasr/benchmark.html) |

Commercial baselines on Picovoice are Amazon Transcribe Streaming at 5.3% and 290 ms, and Picovoice's own Cheetah at 7.7% and 8.7 core-hours. Qwen, Cohere and Voxtral belong on a GPU.

### Where the benchmarks disagree

Board links are in the register above; the working for each conflict is in the notes file. The rank correlations are from [Krisp's tracker](https://voice-ai-newsletter.krisp.ai/p/real-time-speech-to-text-tracker).

| Subject | Values in conflict | Reading |
|---|---|---|
| Qwen3-ASR 1.7B on Open ASR | 5.40 (9–28 Oct), 5.42 (30 Oct), 6.16 (2 Nov), **6.15** (6 Nov–23 Dec); 4.94 on NVIDIA's card; 6.14 quoted elsewhere | The board dropped two LibriSpeech sets in November. Use 6.15. The 6.14 figure was not found on the board |
| Nemotron 3.5 Transcribe, English | 4.71 (card); 6.13 (board); 4.78–4.84 (NIM) | Different set mixes. Use 6.13 |
| Same, Hindi | 9.15 and 9.40 (card); 9.6 (board) | Different splits. Use 9.6 |
| Parakeet TDT v3, English | 6.34 (card); 7.04 (board) | Different set mixes |
| Voxtral Realtime, FLEURS at 480 ms | English 4.90 and Hindi 12.88 ([Mistral](https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602)); 12.59 and 22.01 ([Trelis](https://huggingface.co/Trelis/streaming-transcription-1)) | Unexplained. Trelis is a rival with 100 clips; the independent boards also place Voxtral low |
| Voxtral Small 24B | 2.69 on AA; 26.71 on MISTT | Our inference: a serving fault on MISTT's host |
| Whisper large-v3 | Mid-table on AA (3.93); last on Real-STT (49.7); 45.25 on far field | Clean audio hides invented words. AA hosts of the model range from 3.93 to 9.92 |
| Nemotron streaming, English | 1.95 (Pipecat); 5.22–8.32 (AA); 6.73–6.94 (MISTT); 38.7 (Real-STT) | Different audio and metrics. In every case it trails the commercial leaders |
| Which Nemotron AA and MISTT ran | Label says English; AA's record says multilingual 3.5 | Unresolved |
| Coval, Qwen on Nari | 41 ms (30 days); 49 ms (24 hours) | Normal variation |
| Latency ranks, AA against Coval | Rank correlation 0.32; accuracy ranks between Coval and MISTT correlate at 0.91 | Trust accuracy orderings across boards, not latency orderings |
| Nemotron 3.5 memory on CPU | 0.7 GB and 5.06 GB | int8 sherpa-onnx against Picovoice's build |
| TinyASR speed | 120× and 38.7× (benchmark); 155× and 48× (README) | Developer figures both |
| Open-weight labels | Voice Arena flags some public weights as not open, such as Trelis streaming | This section classes by the Hub licence |

### Corrections to the earlier report

These apply to `/home/user/pipecat/reports/Cascaded voice agent production stacks.md`.

| The report says | Correction |
|---|---|
| Segment ASR default is Qwen3-ASR 1.7B behind VAD | **Cohere Transcribe 2.0 replaces it for its 14 languages**: 4.97 against 6.15 on Open ASR, 7.35 against 17.15 on far field, under the same licence. Keep Qwen for other languages and prompt biasing |
| Streaming ASR default is Nemotron Speech Streaming | It holds only under a custom-licence rule and only when partials are needed |
| "The ASR and LLM layers are solved for English" | Not for ASR. Open streaming trails by 3.4 to 6.5 points on AA and MISTT and 10.5 on Real-STT; the best open entity task success is 21.3% against 31.3% |
| Nemotron "beat Deepgram nova-3 and AssemblyAI" on time to final | True of the August snapshot (221 ms against 247 and 282–335 ms), but Nemotron had no network leg |
| Its error compares with "1.22% to 1.62%" | The same table lists AssemblyAI universal-3-6-pro at 0.96%. Newer hosted figures use another scoring run |
| Whisper is dated on Hindi | True of stock models (29.86 and 41.55 on Open ASR). The TheWhisper fine-tune scores 8.96 |
| Hindi recognition is covered by Nemotron 3.5 ASR | Nemotron 3.5 is a weak Hindi choice at 14.18 on Open ASR. Maya Transcribe (Apache-2.0), TheWhisper and the models in `11_indic_asr.md` are missing |
| NVIDIA's ASR licences need legal review, without naming the split | The English streaming model is under the NVIDIA Open Model License; Nemotron 3.5 ASR Streaming and Transcribe are under OpenMDW-1.1 |

### Open questions

- **How do Cohere 2.0 and Qwen3-ASR perform inside Pipecat?** No published run covers either, and none of the server pairings here has been executed. Run Pipecat's harness on Cohere, Qwen, Nemotron and Voxtral in the same region as a hosted baseline.
- **How do any self-hosted open models score under the November harness?** The August judge is unknown, so Nemotron's 1.95% has no current equivalent.
- **Which Nemotron checkpoint do Artificial Analysis and MISTT serve?**
- **How many streams fit on a GPU?** No independent measurement exists, and nothing at all is published for Voxtral Realtime, Cohere 2.0 per turn, or Qwen per turn.
- **What does Maya Transcribe do live?** Its latency, its behaviour under vLLM and its result on Voice Arena or Open ASR Hindi are all unpublished.
- **Is open streaming usable for Hindi?** No independent streaming Hindi result exists for any open model.
- **How do Kyutai, Moonshine and Parakeet EOU compare as streaming models?** None has a row on AA, MISTT, Coval or Pipecat.
- **What do OpenMDW-1.1 and the AISpeech mixed licence require?** Neither text was read in full.
