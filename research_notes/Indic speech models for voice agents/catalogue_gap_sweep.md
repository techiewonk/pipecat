# Catalogue sweep of open-weight Indian-language speech models (25 December 2026)

This file records a systematic search of the Hugging Face Hub and the live leaderboards for speech recognition (ASR) and speech synthesis (TTS) models that cover an Indian language. It complements `open_indic_asr.md` and `open_indic_tts.md` in the same folder.

**Marks.** **[P]** read in the primary source on 25 Dec 2026. **[I]** independent: run by a party with no model in the table. **[M]** maker-run. **[R]** run by a rival or by the maker of a derivative. **[U]** unverified. Scores compare only inside one table: test sets, normalisers and metrics differ. No model was run for this file.

## Main findings

- **Maya Transcribe is the best-evidenced strictly open recogniser for Hindi and Hinglish when one final transcript per caller turn is enough.** On the Voice of India phone-call set it scores 5.85% against 7.36% for SraVaani and 10.51% for its own base, Qwen3-ASR, under one scoring version [I]. On clips the board calls short it scores 9.92% against 16.26% and 18.18%.
- **It is not proven as a streaming model.** No partial-transcript accuracy or latency is published, and the vLLM realtime path decodes 5-second segments.
- **Two strictly open streaming recognisers exist besides SraVaani-live, Voxtral Realtime and Qwen3-ASR:** Pravega Streaming ASR v1 (18 Indian languages, including Urdu and Kashmiri) and Trelis Streaming Transcription 1 (Hindi and Hinglish).
- **Maya 2 Native holds an independent place among commercial voices in nine Indian languages**, confirmed on two live arenas [I].
- **On a CPU, small dedicated voices beat Mithi and Kokoro on delay** in the one independent laptop test: Tiny-Voca Hindi, Paradee and Indic Tiny TTS passed its 0.5 s gate; Mithi v1 Edge and Kokoro did not [I].

## What was searched, and its limits

| Search | Coverage | Limit |
|---|---|---|
| Hugging Face Hub API | 12 language tags × 2 tasks × 3 sorts (created, downloads, likes); fine-tunes of 37 base models (Qwen3-ASR, Nemotron, Cohere Transcribe, Voxtral, Whisper, Qwen3-TTS and others); 24 name queries. 10,980 unique repositories | Lists were capped at 300 per sort and 1,000 per base model, so the long tail of Whisper fine-tunes is incomplete. Repositories without language tags can be missed |
| Model cards | 1,855 cards of non-quantised models absent from the two notes files; 1,754 opened, about 90 read closely | 101 are gated and were not read |
| Leaderboards | [Voice of India STT](https://voiceofindia.ai/stt) and [TTS](https://voiceofindia.ai/c/voice-ai/tts), with the data files the pages load; [Voice Arena Hindi STT](https://voicearena.com/stt-leaderboard/hindi) and [TTS](https://voicearena.com/tts-leaderboard/hindi) | No archived snapshots could be reached |
| Web | Roundups by [Simplismart](https://simplismart.ai/blog/voice-ai-models-indian-languages) (3 Dec), [Bolcho](https://bolcho.pro/blog/on-prem-speech-to-text-tts-indian-languages) (2 Dec) and [Sonex Labs](https://www.sonexlabs.com/blog/best-open-source-hindi-tts); CPU tests by [Agentropic](https://www.agentropic.ai/blog/local-models) | Simplismart's Maya figures repeat the maker's card |

## Maya Transcribe

**Identity** [P] ([card](https://huggingface.co/maya-research/maya-transcribe)). `maya-research/maya-transcribe`, created 2 Nov 2026. Apache-2.0, not gated; keep the NOTICE file when redistributing. A full-parameter fine-tune of `Qwen/Qwen3-ASR-0.6B-hf`: 782.4M parameters, 1.56 GB in BF16. Hindi and Hindi–English only. Input is 16 kHz mono up to 30 s. No timestamps, diarisation or voice-activity detection. The training data and hours are not disclosed. 949 downloads and 2 likes.

**Output script.** The prompt `style: native` writes everything in Devanagari; `style: mixed` keeps English words in Latin letters. The card says to always send one.

### The 5.85% figure on Voice of India

Maya Transcribe and SraVaani both appear with 5.85% Hindi OI-WER. **They are different results under different scoring versions, not a shared or copied number.** The site serves two data files:

- [`wer_by_slice.csv`](https://voiceofindia.ai/data/wer_by_slice.csv) lists `maya_transcribe_one` at **5.8455%** over all 21,020 Hindi clips, and SraVaani at **7.36%**.
- [`hindi_oiwer_ranking.csv`](https://voiceofindia.ai/data/hindi_oiwer_ranking.csv), which feeds the visible Hindi board, lists SraVaani at **5.854%** and has **no Maya row**.

Every model present in both files scores lower in the second, so the second reflects a later or more lenient scoring. That reading is an inference: neither file is dated or labelled.

| Hindi OI-WER % [I] | Overall, slice file | Short clips | Noisy clips | Overall, visible board |
|---|---|---|---|---|
| Indic-Transcribe Core | 3.39 | 6.46 | 4.90 | 2.40 |
| Sarvam Saaras v3 (closed) | 3.69 | 7.46 | 5.36 | 2.82 |
| Indic-Transcribe Flex | 4.01 | 6.94 | 6.52 | 3.03 |
| ElevenLabs Scribe v2 (closed) | 5.76 | 12.84 | 8.20 | 4.60 |
| **Maya Transcribe** | **5.85** | **9.92** | **8.15** | not listed |
| IndicConformer | 5.89 | 11.50 | 8.39 | not listed |
| Nemotron 3.5 Transcribe | 6.59 | 14.73 | 10.08 | 6.10 |
| SraVaani 1.0 | 7.36 | 16.26 | 10.78 | 5.85 |
| Qwen3-ASR | 10.51 | 18.18 | 13.25 | 8.96 |
| Nemotron 3.5 Streaming | 11.37 | 21.17 | 15.62 | not listed |

Compare models only down a column. The first three score columns are one scoring version; the last is another. "Short" is the site's label, whose cut-off is not given in the file.

**Which SraVaani.** It is version 1.0. Voice of India's public-set scores for "SraVaani" (11.004% OI-WER, 5.361% semantic CER) match Voice Arena's row for "SraVaani 1.0" (11.00%, 5.36%). Voice Arena lists SraVaani 1.5 separately.

**What the card claims.** Rank 3 of 11 open models and 10 of 32 overall, checked by Maya on 3 Nov 2026. The score is confirmed by the site's file. The rank is a past snapshot, and why the model is absent from the visible board was not established.

### Maker-run evaluation

12,923 clips, WER % [M]. Half of every test set was also used to choose the checkpoint. The card says its 0.10-point lead over Flex should not be treated as statistically significant, and the split files and scorer are not released.

| Test set | Maya | Core | Flex | Saaras v3 |
|---|---|---|---|---|
| Kathbath | 9.36 | 10.38 | 10.74 | 9.61 |
| Kathbath, noisy | 10.01 | 10.95 | 11.25 | 10.48 |
| FLEURS | 10.72 | 10.10 | 10.35 | 10.01 |
| Common Voice | 11.54 | 11.01 | 11.57 | 12.02 |
| MUCS | 9.67 | 9.53 | 10.32 | 9.72 |
| Lahaja, accents | 11.50 | 10.26 | 10.49 | 13.94 |
| Hindi–English code-mix | 16.97 | 43.03 | 17.05 | 20.69 |
| **Gram Vaani, phone calls** | **19.94** | **18.48** | **18.82** | **22.95** |
| Average | 12.47 | 15.47 | 12.57 | 13.68 |
| Average, clips not used for selection | 12.28 | 15.24 | 12.46 | 13.79 |

Core's code-mix figure is inflated because Core writes English words in Devanagari.

### A less flattering outside run

The maker of VoxEcho, a derivative of Maya Transcribe, ran it in another harness [R] ([card](https://huggingface.co/shujaAK/voxecho-0.8b)). Whether the required style prompt was sent is not stated, so these figures show how far results move and do not refute the card.

| WER % | Lahaja | FLEURS | Gram Vaani | OpenSLR-104 Hinglish |
|---|---|---|---|---|
| Qwen3-ASR-0.6B | 24.11 | 19.29 | 50.70 | 48.26 |
| Maya Transcribe | 20.37 | 14.86 | 41.43 | 45.22 |
| VoxEcho 0.8B | 12.41 | 11.86 | 34.81 | 36.21 |

### Serving and Pipecat

**Per turn: the existing class should work, with no new service.** vLLM's `/v1/audio/transcriptions` supports the Qwen3-ASR architecture and loads the checkpoint's Hugging Face weight layout in versions 0.29, 0.35 and main ([source](https://github.com/vllm-project/vllm/blob/main/vllm/model_executor/models/qwen3_asr.py)). The request's `prompt` becomes the system message, which is where Maya's template expects the style. `language="hi"` becomes the Hindi prefix. `OpenAISTTService` (`/home/user/pipecat/src/pipecat/services/openai/stt.py`) sends both fields.

```bash
vllm serve maya-research/maya-transcribe --port 8000
```

```python
from pipecat.services.openai.stt import OpenAISTTService
from pipecat.transcriptions.language import Language

stt = OpenAISTTService(
    api_key="not-needed",
    base_url="http://localhost:8000/v1",
    settings=OpenAISTTService.Settings(
        model="maya-research/maya-transcribe",
        language=Language.HI,
        prompt="style: mixed",
        temperature=0.0,
    ),
)
```

This was checked by reading code and **has not been run**. The service pushes one final transcript per voice-activity segment and no partials. Leave `keywords` unset, since it is an OpenAI-only field, and set `ttfs_p99_latency` after measuring.

**Streaming: not ready.**

- vLLM's realtime route needs the architecture override `Qwen3ASRRealtimeGeneration` ([source](https://github.com/vllm-project/vllm/blob/main/vllm/model_executor/models/qwen3_asr_realtime.py)). It decodes audio in separate 5.0 s segments, so a 3-second reply yields no text before the turn ends.
- The realtime route accepts a prompt only on vLLM's main branch. Release 0.35.0 has no way to send `style: mixed` there.
- `OpenAIRealtimeSTTService` does not fit: it sends 24 kHz audio and OpenAI's session format, while vLLM expects 16 kHz and its own fields and events. A `WebsocketSTTService` subclass would be needed.
- The card says the repository contains no validated realtime service.

**Speed.** The card reports about 0.16 s per clip and 76 clips per second at 32 parallel requests on one A100 40 GB with vLLM 0.29 [M]. Clip lengths and percentiles are not given.

## Voice Arena, live Hindi boards

**Speech recognition, open weights only** [I] ([board](https://voicearena.com/stt-leaderboard/hindi), 42 systems, read 25 Dec 2026). OI-WER %, lower is better. The board does not flag Trelis as open, although its weights are public. Maya Transcribe is not listed.

| Rank | Model | Private set | Public set |
|---|---|---|---|
| 1 | Indic-Transcribe Core | 2.38 | 5.60 |
| 5 | Indic-Transcribe Flex | 3.00 | 5.48 |
| 17 | TheWhisper large-v3-turbo (CC-BY-4.0) | 5.59 | 8.54 |
| 19 | SraVaani 1.0 (MIT) | 5.74 | 11.00 |
| 20 | Nemotron 3.5 Transcribe | 5.97 | 9.04 |
| 21 | SraVaani 1.5 (MIT) | 6.15 | 9.47 |
| 25 | Koyal 120M Hindi | 7.87 | 11.66 |
| 29 | Qwen3-ASR | 8.84 | 12.31 |
| 40 | Koyal Indic 600M | 12.09 | 16.40 |
| 41 | Trelis streaming-transcription-1, streaming | 12.25 | 15.23 |

**Speech synthesis, Hindi** [I] ([board](https://voicearena.com/tts-leaderboard/hindi), 26 systems). Maya 2 Native is the only open-weight model: 10th at Elo 1041 ±9, rank interval 8–15, 2,663 samples. Eleven v4 leads at 1113 ±15, Cartesia Sonic-3.6 has 1091 ±13 and Sarvam Bulbul v3 953 ±9.

## Voice of India speech-synthesis arena

Blind pairwise votes from native listeners, run by Josh Talks with AI4Bharat and IIT Madras [I] ([board](https://voiceofindia.ai/c/voice-ai/tts), read 25 Dec 2026). The page shows Hindi by default; the other languages come from the data embedded in the page. Elo, higher is better, compares inside one language only.

| Language | Maya 2 Native | Position (interval) | Leader | Sarvam Bulbul v3 | IndicF5 |
|---|---|---|---|---|---|
| Hindi | 1060 ±9 | 7 (5–8) | Eleven v4, 1120 | 969 | 825 |
| Bengali | 1105 ±15 | 2 (2–4) | Gemini 3.1 Flash TTS, 1172 | 953 | 812 |
| Gujarati | 1087 ±16 | 4 (3–5) | Gemini 3.1 Flash TTS, 1115 | 991 | 649 |
| Kannada | 1066 ±14 | 1 (1–5) | tied group | 1005 | 869 |
| Malayalam | 1117 ±17 | 4 (2–5) | Gemini 3.1 Flash TTS, 1148 | 980 | 767 |
| Marathi | 1077 ±16 | 3 (3–6) | Gemini 3.1 Flash TTS, 1128 | 963 | 891 |
| Odia | 1135 ±10 | 2 (2) | Gemini 3.1 Flash TTS, 1182 | 1006 | 732 |
| Tamil | 1072 ±14 | 4 (3–5) | Gemini 2.5 Pro TTS, 1154 | 989 | 778 |
| Telugu | 1064 ±13 | 5 (3–5) | Gemini 3.1 Flash TTS, 1105 | 1001 | 723 |

The Marathi board also rates Indic-Speak (967 ±15) and Svara-TTS v1 (956 ±16). Urdu has no Maya entry. Whether the arena tested the downloadable Maya checkpoint is not stated.

## Speech recognition: credible additions

"Credible" means a clear licence, downloadable weights and a published evaluation. None has an independent score unless marked.

| Model | Created | Licence | Size, languages | Key evidence | Main caution |
|---|---|---|---|---|---|
| [**Maya Transcribe**](https://huggingface.co/maya-research/maya-transcribe) | 2 Nov 2026 | Apache-2.0 | 782M; Hindi, Hinglish | See above [I], [M] | Per turn only |
| [**Pravega Streaming ASR v1**](https://huggingface.co/dheeyantra/pravega-streaming-asr-v1) (DheeYantra) | 14 Dec 2026 | CC-BY-4.0 weights, Apache-2.0 code | 298M Zipformer transducer; 18 Indian languages: as, bn, gu, hi, kn, ks, kok, mai, ml, mni, mr, ne, or, pa, sa, ta, te, ur | True 320 ms chunks. Streaming WER on FLEURS, no language model: hi 21.1, ur 24.2, bn 25.6, mr 30.5, te 33.7, ta 37.5; Urdu CER 10.1 ([results](https://huggingface.co/dheeyantra/pravega-streaming-asr-v1/raw/main/benchmark/RESULTS.md)) [M]. About 55 ms of compute per chunk on an RTX 4090 | Language must be given. Hindi–English MUCS streaming WER 42.0. Indian English streaming WER 51.0. Kashmiri tested on 72 internal clips (streaming CER 17.3) |
| [**Trelis Streaming Transcription 1**](https://huggingface.co/Trelis/streaming-transcription-1) | 10 Dec 2026 | Apache-2.0 | Hindi and romanised Hinglish among 20 languages | 480 ms chunks. Voice Arena Hindi 12.25% [I]. On 233 code-switched clips, WER 20.73 against 34.21 for Nemotron 3.5 Streaming; on 753 Hindi clips, OI-WER 15.87 against 13.17 [M] | The card documents a hosted socket and local weight loading, and no open streaming server |
| [**Hima-ASR**](https://huggingface.co/Prahaladha/hima-asr) | 12 Oct 2026 | Custom: Apache-2.0 for its own parts, **Gemma Terms of Use** for the Gemma 3 270M decoder ([NOTICE](https://huggingface.co/Prahaladha/hima-asr/raw/main/NOTICE)) | 0.46B; 11 Indian languages plus English | Average WER, Hima against Core, Flex and Saaras v3: Telugu 13.4 / 14.6 / 15.0 / 15.5; Tamil 17.4 / 19.8 / 20.9 / 20.5; Kannada 11.1 / 13.0 / 13.5 / 11.7; Malayalam 15.0 / 16.5 / 16.8 / 16.7. Behind Core in Hindi, 14.2 against 13.1 [M] | Offline; runs remote code; use restrictions apply |
| [**Vaani 1.1 Native**](https://huggingface.co/sorika-labs/vaani-1.1-native) (Sorika Labs) | 1 Dec 2026 | Apache-2.0 | 782M; Hindi, Hinglish | Same base and style prompts as Maya. WER: Kathbath 6.77, FLEURS 12.93, Lahaja 13.42 on 1,418 clips [M] | Small test; unrelated to ARTPARK's Vaani |
| [**Duolect**](https://huggingface.co/Hamzakhan27/duolect-hinglish-turbo) | 16 Dec 2026 | CC-BY-SA-4.0 | 809M, Whisper turbo; Hinglish | See the next table | Share-alike. No punctuation. The [CTranslate2 build](https://huggingface.co/Hamzakhan27/duolect-hinglish-turbo-ct2) fits `WhisperSTTService`, untested |
| [**Srota**](https://huggingface.co/moorlee/qwen3-asr-0.6b-hinglish) | 29 May 2026 | Apache-2.0 | 780M; Hinglish | WER on HiACC 15.85 against 24.73 for its base [M]; weak in the Duolect test | Trained on HiACC and OpenSLR-104 |
| [**VaaniCall**](https://huggingface.co/TieIncred/VaaniCall) | 14 Aug 2026 | Apache-2.0 | NeMo FastConformer; 10 Indian languages plus English | Trained with simulated phone codecs and packet loss. IndicVoices with simulated phone audio: average 24.06, Hindi 16.04 [M] | Simulated phone audio only. Streaming is called "friendly", not shown |
| [**Svanita**](https://huggingface.co/prasadvittaldev/svanita-0.6b) | 19 Sep 2026 | CC-BY-4.0 | 0.6B; Hindi, Telugu, English | Keeps English in Latin. About 0.33 s on a CPU for a 3.6 s clip. IndicVoices Hindi WER 23.7 against 15.5 for IndicConformer [M] | The card itself calls IndicConformer the stronger recogniser |
| [**Shruti**](https://huggingface.co/udgamlabs/Shruti) and [**AksharSTT v4**](https://huggingface.co/byteknotlabs/AksharSTT-V4) | Oct, Nov 2026 | Apache-2.0 | 55M, 29.5 MB; Hindi, English, Hinglish. Shruti has versions for nine more languages | On-device. Six-set average WER 20.78 for AksharSTT, 21.78 for Shruti ([repository](https://github.com/byteknotlabsai/akshar)) [M] | Shruti's own test puts Koyal 120M well ahead on Monsoon Hindi, 11.64 against 20.46 ([comparison](https://github.com/udgamlabs/shruti/blob/main/docs/comparison.md)) |
| [**Tamil ASR Qwen3**](https://huggingface.co/lemuralabs/tamil-asr-qwen3) (Lemura Labs) | 1 Jul 2026 | Apache-2.0 | 1.7B; Tamil | FLEURS WER 25.27 against 25.49 for IndicConformer [M] | One language, narrow lead |

**Hinglish models on the same clips**, WER %, run by Duolect's maker, a rival of the others [R] ([card](https://huggingface.co/Hamzakhan27/duolect-hinglish-turbo)). Maya Transcribe was not included.

| Test | Duolect | Trelis whisper-hinglish-preview | Srota | DKube | Whisper turbo |
|---|---|---|---|---|---|
| MUCS blind, 1,000 clips | 13.85 | 14.04 | 24.91 | 22.63 | 31.96 |
| IndicVoices conversational Hindi, 450 clips | 19.6 | 19.8 | 44.8 | 49.5 | 46.9 |
| Same, script ignored | 18.7 | 17.3 | 41.2 | 45.3 | 40.7 |
| HiACC, 800 clips | 17.6 | **12.0** | trained on it | 24.4 | 32.1 |

## Speech synthesis: credible additions

| Model | Created | Licence | Size, languages | Key evidence | Main caution |
|---|---|---|---|---|---|
| [**Indic Tiny TTS**](https://huggingface.co/sulabhkatiyar/indic-tiny-tts-hindi) (one model per language) | Oct 2026 on | CC-BY-4.0 | 22.5M each; 11 Indian languages and Indian English, 2 voices | Hindi CER 1.64 on 100 news sentences, level with Kokoro (1.56) and better than Indic Parler-TTS (2.23) [M]. Laptop test below [I]. Reads numbers, dates and Latin-script words | No streaming inside a sentence. Weak on long Hinglish |
| [**Tiny-Voca Hindi**](https://huggingface.co/RL10x/tiny-voca-hindi), a [5M successor](https://huggingface.co/RL10x/tiny-voca-hindi-5m) and a [14-language 30M model](https://huggingface.co/RL10x/tiny-voca-indic-30m) | Nov–Dec 2026 | CC-BY-4.0 | 9.7M, 5M, 29.5M; the last includes Urdu, Sindhi, Sanskrit and Manipuri | The 9.7M model leads the passing voices on long Hinglish in the laptop test [I] | The 5M and 30M models are not independently tested |
| [**Paradee 8M**](https://huggingface.co/sahilmahendrakar/Paradee-8M-v1.3) | 6 Nov 2026 | Apache-2.0 | 8M, distilled from Kokoro; Hindi of 4 languages | Best Hindi word match in the laptop test [I] | Weak Hinglish |
| [**Indus Pocket-TTS**](https://huggingface.co/Indus-Labs/indus-pocket-tts) | 25 Sep 2026 | CC-BY-4.0 | 110M; Hindi, Hinglish, English | Fastest passing Hindi voice in the laptop test [I] | 1.18 GB of memory |
| [**Mithi v2 Flash**](https://huggingface.co/Oomni/mithi-v2-flash), [v1 Edge](https://huggingface.co/Oomni/mithi-v1-edge), [Tiny](https://huggingface.co/Oomni/mithi-tiny) | Nov 2026 | Apache-2.0 | 99.1M, 47.6M, 13.2M; 10 Indian languages plus English; 10, 10 and 2 voices | v2 Flash: about 3 s for a 7 s sentence on 4 server-CPU threads [M] | v2 Flash: "No published evaluation". v1 Edge failed the laptop test |
| [**Laghu TTS 7M**](https://huggingface.co/Abhay2310/laghu-tts-7m-hindi) | 7 Nov 2026 | CC-BY-4.0 | 6.9M; Hindi; cloning | Streams on a CPU: 26 ms to the first chunk on 2 cores [M], 0.03 s [I] | Garbled English words in the laptop test: 16–17% match |
| [**Vachik Bhava Indic 82M**](https://huggingface.co/viswamaicoe/vachik-bhava-indic-82M) | 30 Nov 2026 | CC-BY-SA-4.0 | 42 MB, Kokoro design; 7 Indian languages plus Indian English | Call-centre sentences, CER: Hindi 1.37, Telugu 0.49; Indic Tiny TTS scores 1.10 and 0.61 in the same table [M] | Share-alike |
| [**DviTTS**](https://huggingface.co/prakharkhatri/dvitts) | 17 Nov 2026 | Apache-2.0 | 0.5B plus 130M, CosyVoice3 base; hi, mr, bn, pa, gu, or; cloning | IndicVoices Hindi WER 8.92 on 300 clips [M] | 2.73 s to first Hindi audio on an A10G |
| [**Volt-TTS**](https://huggingface.co/openarcane/Volt-TTS) | 11 Nov 2026 | Apache-2.0 | 2.02B, Qwen3-TTS base; 25 Indian languages, including Urdu and Kashmiri; cloning | FLEURS average CER 2.7 over 8 languages, with English loanwords left out; Hindi is 7.5 with every word counted [M] | Preview; no latency figure |
| [**Pocket TTS Multilingual**](https://huggingface.co/Thanushttk/pocket-tts-multilingual) | 16 Oct 2026 | CC-BY-4.0 | 418 MB; hi, mr, kn, ta, ml, te and English; cloning | WER on 64 clips each: Marathi 5.8, Hindi 10.5, Tamil 11.0, Malayalam 23.7 [M] | Small test |
| [**Voxi Lite**](https://huggingface.co/IOTEverythin/voxi-lite) | 9 Nov 2026 | Apache-2.0 | Built on Mithi v1 Flash; hi, ta, kn, English, romanised Hinglish and Tanglish | Streams, and outputs 8 kHz μ-law directly. About 2× real time on a laptop, version 1.0 [M] | No accuracy figure on the card |

**Laptop CPU test** [I], Agentropic, Nov–Dec 2026, Intel i5-8250U, no GPU ([index](https://www.agentropic.ai/blog/local-models), [method](https://www.agentropic.ai/blog/local-models/indic-tiny-tts-hindi)). Word match is a Whisper transcription of the 8 kHz version, on **one long sentence per language**, so treat it as a screen. Pass means first audio within 0.5 s.

| Voice | Slowest first audio | Memory | Hindi match | Hinglish match | Result |
|---|---|---|---|---|---|
| Indus Pocket-TTS int8 | 0.10 s | 1.18 GB | 75% | 61% | Pass |
| Tiny-Voca Hindi 9.7M | 0.13 s | 0.3 GB | 85% | 65% | Pass |
| Piper Hindi | 0.17 s | 0.4 GB | 83% | 53% | Pass, reference |
| Paradee 8M v1.3 | 0.18 s | 0.7 GB | 89% | 54% | Pass |
| Indic Tiny TTS, female / male | 0.23 / 0.39 s | 0.25 GB | 84% / 83% | 58% / 55% | Pass |
| Laghu 7M | 0.03 s | 0.2 GB | 73–79% | 16–17% | Fail, clarity |
| Mithi v1 Edge | up to 1.26 s in Hindi | 0.96 GB | – | – | Fail, delay |
| Kokoro-82M | 0.67–2.0 s | 0.34–0.55 GB | – | – | Fail, delay |
| Hima TTS nano Hindi | 0.93–1.20 s | 0.4 GB | – | – | Fail, delay |

The same laptop ran Nemotron 3.5 ASR Streaming with a final transcript 0.37 s after speech ended and about 0.7 GB of memory.

## Not usable, or easily mistaken for open

| Model | Reason |
|---|---|
| [Kalam tiny, base, small](https://huggingface.co/kapturecx/Kalam-base) (ASR) | CC-BY-NC-4.0. Vaani Benchmark Hindi WER 13.6 at 72.6M parameters, self-reported |
| `gnani-ai/gnani`, `zero-runtime/ZRT-ASR-Hinglish`, `ConvoZenAI/akshara` | Hub pages for hosted APIs; no usable weights |
| [voxturn](https://huggingface.co/AustinXiao/voxturn) (end-of-turn detection, Hindi among 14 languages, Pipecat analyser included) | CC-BY-NC-4.0 |
| [Parrotlet-a 2.5 Pro](https://huggingface.co/ekacare/parrotlet-a-2.5-pro) (medical ASR; hi, mr, kn, te) | Custom health-AI licence |
| [Hima TTS nano](https://huggingface.co/Prahaladha/hima-tts-nano-hi) | Licence field is "other"; terms not read |
| [Cohere Transcribe 2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) | Apache-2.0, but its 14 languages include no Indian one |

## Seen, not evaluated

These have public weights but no evaluation, a tiny one, or a card that calls the model experimental.

- **ASR:** `webkul/hinglish-asr-transcribe2-nano-finetuned` (Apache-2.0, romanised output; 6.91% on its own unreleased subset); `inspiredclone101/qwen3-asr-indic-22lang-lora-v1` (interim checkpoint); `shujaAK/voxecho-0.8b` (Apache-2.0 tag, training-data licences "under review"); `Sumitdas06/anulekh-hindi-asr-v1`; `foduucom/foduu-whistle-hinglish`; `SkunkWorkLabs/varuna-stt`; `dkubeio/DKube-asr-hinglish-v1-0.8B`; `praveenchand/Dhvani-ASR` (its card recommends SraVaani or Indic-Transcribe); `FunAudioLLM/Fun-ASR-MLT-Nano-2512` (Hindi among 31 languages, no Hindi score seen); `Trelis/streaming-multispeaker-transcription-1`; `ashishkblink/vakya-asr` (a rebadged Hima-ASR).
- **TTS:** `myjellylabs/Swan-1.2`; `KittenML/kitten-tts-2-nano`; `OpenMOSS-Team/MOSS-TTS-Local-Transformer-v1.5`; `ResembleAI/Chatterbox-Multilingual-hi`; `tarun7r/vibevoice-hindi-1.5B`; `Praxel/praxy-voice-r6` (Telugu, Tamil); `prathoshap/vagdhenu` (Sanskrit chant).

## What could not be checked

- **Nothing was run.** Maya Transcribe has not been loaded in vLLM or called from Pipecat, and no accuracy or delay was measured.
- **No shared test ranks Maya Transcribe against Trelis, Duolect, TheWhisper, SraVaani 1.5, SraVaani-1.0-live or the Zencastr fine-tune.**
- **Voice of India:** the dates of its two scoring versions, the length limit for "short", and why Maya is absent from the visible board.
- **Heep Indic**, listed as open on Voice of India's non-Hindi boards (25.47% in Bengali, 49.58% in Tamil), has no findable repository.
- **Gated cards not read:** `tryorato/orato-asr-hindi-v1`, `tryorato/orato-tts-hindi-v1`, `TIESresearch/TIES-Voice-1.24B`, `shunyalabs/pingala-v1-universal`, `CoRover/ASR-*`, `ARTPARK-IISc/gemma4-e2b-vaani-asr-s2t-t2t`, `mahwizzzz/Urdu-Streaming-Zipformer-20M`, `nuhmanpk/mozhi-tts-v1` and `altslate/jugnu-pocket-tts`, among 101.
