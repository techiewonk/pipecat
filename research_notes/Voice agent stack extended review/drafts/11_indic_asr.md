## Indian-language speech-to-text: Indic-Transcribe and SraVaani 1.5 lead offline, Maya Transcribe is the per-turn pick for Hindi, SraVaani-live and Nemotron lead streaming

As of 25 December 2026 the most accurate open-weight speech recogniser for Indian-language telephone speech is **Indic-Transcribe Core** (Bodhan AI with AI4Bharat, 1.2B parameters, 25 languages). On the telephonic Voice of India benchmark it scores **8.7% average OIWER against 10.7% for Sarvam's closed Saaras V3** and leads in all 15 languages, in a run by the benchmark's co-creator ([Core card](https://huggingface.co/bodhan-ai/indic-transcribe-core)). It is an offline model under a custom licence and emits no partial transcripts. Its strictly open rival is **SraVaani 1.5** (ARTPARK at IISc, MIT, 67 languages and dialects), which beats Core in 11 of 19 languages on public test sets in ARTPARK's own run, so each maker leads its own benchmark ([SraVaani-1.5 card](https://huggingface.co/ARTPARK-IISc/SraVaani-1.5)). **For an agent that needs one final transcript per caller turn in Hindi or Hinglish, the strictly open pick is Maya Transcribe** (Maya Research, Apache-2.0, 782M): on Voice of India's Hindi phone calls it scores 5.85% OI-WER against 7.36% for SraVaani 1.0 and 3.39% for Core under one scoring version, in the benchmark's own data ([slice file](https://voiceofindia.ai/data/wer_by_slice.csv); [Maya card](https://huggingface.co/maya-research/maya-transcribe)). It is not a proven streaming model. For live partial transcripts, seven open model families work on Indian speech, and three have enough evidence to choose between: **SraVaani-1.0-live** (ARTPARK at IISc, MIT, 20 of the 22 official "scheduled" languages plus English), **NVIDIA Nemotron 3.5 ASR Streaming 0.6B** (OpenMDW-1.1, Hindi only among Indian languages) and **Zencastr's Hindi fine-tune** of it (Indic Open Model License). The evidence stops short of a ranking: no open model is listed in the streaming class of the Voice of India leaderboard, none documents native 8 kHz input, and no independent test compares the open streaming families on telephone audio ([voiceofindia.ai](https://voiceofindia.ai/)). Two earlier defaults have aged out: AI4Bharat now recommends Indic-Transcribe over its own IndicConformer ([IndicConformer card](https://huggingface.co/ai4bharat/indic-conformer-600m-multilingual)), and stock Whisper large-v3 scores about 28% on conversational Hindi ([NVIDIA technical report](https://research.nvidia.com/labs/nemotron/files/NVIDIA-Nemotron-3.5-Transcribe-Technical-Report.pdf)).

**How to read the tables.** Verification marks are carried over from the research notes: **[P]** was checked against the primary source (model card, Hugging Face metadata, the maker's repository, paper or docs), **[S]** rests on a secondary source only (leaderboard mirror, third-party blog), and **[U]** could not be verified and is not a fact. Every error rate is vendor-run, meaning measured by the model's maker or by a party with a model in the same table, unless the row says independent. WER (word error rate), OIWER (a multi-reference, spelling-tolerant WER) and WER_SCRIBE (WER with punctuation and written numerals scored) are different metrics, so numbers compare only inside one table. Licences are split into **strictly open** (MIT, Apache-2.0, BSD, CC-BY) and **custom open-weight** (a model-specific licence with conditions). "Gated (auto)" means the Hugging Face repository needs a login and a click-through, with automatic approval. Pipecat class names and file paths were confirmed in the local checkout at `/home/user/pipecat`.

### Best open pick per scenario: a strict licence rule is satisfiable in every one

Each scenario below gets the pick that satisfies a strict open-licence rule and, where a custom-licence model measures better, that model as a labelled upgrade. "What it gives up" compares against the best commercial baseline on a shared test where one exists, and says so where none does. Every model in the table is open-weight and self-hostable; none of the commercial baselines is.

| Scenario | Open pick | Licence class | Benchmark evidence (who ran it) | What it gives up to the best commercial baseline | Pipecat connection |
|---|---|---|---|---|---|
| Hindi, real-time: strict-licence pick | **SraVaani-1.0-live** | Strictly open: MIT (Hugging Face metadata); gated (auto) | Hindi WER 16.8% at 480 ms and 15.6% at 1,040 ms look-ahead, averaged over nine public sets with code-switched references, batch size 1; ARTPARK-run [P] ([card](https://huggingface.co/ARTPARK-IISc/SraVaani-1.0-live)) | No shared test. No open model is listed in the Voice of India streaming class, where the best three proprietary entries score 3.56–5.35% OI-WER ([voiceofindia.ai](https://voiceofindia.ai/)) | Needs a new STT service: an `STTService` subclass (`/home/user/pipecat/src/pipecat/services/stt_service.py`) around the TorchScript streaming loop |
| Hindi, real-time: accuracy upgrade | **Zencastr Hindi fine-tune of Nemotron 3.5 ASR** | Custom: Indic Open Model License v1.0. Commercial use and self-hosting are free; offering the model as an API to third parties needs Bodhan's written approval; derivatives keep the licence | Conversational Hindi (Voice Arena) OI-WER 7.42% against the base model's 12.44%; IndicVoices WER 20.3% against 27.2%; both at 1,120 ms; Zencastr-run [P] ([card](https://huggingface.co/zencastr/nemotron-3.5-asr-streaming-0.6b-hindi)) | About 1 point behind the best closed entry on the same public set (AssemblyAI STT 3.7, 6.4%) and ahead of three others (8.3–8.5%). The closed figures are leaderboard mirrors [S]; Zencastr's is its own run. Unmeasured on call-centre audio ([llminfo mirror](https://llminfo.org/benchmarks/open-asr-wer-hindi-voice-arena-monsoon)) | Needs a new STT service around NeMo or NeMo-Speech.cpp `--stream` |
| Hindi, real-time: least integration work | **Nemotron 3.5 ASR Streaming 0.6B** | Custom: OpenMDW-1.1. The card says "ready for commercial use"; the licence text was not read [U] | FLEURS Hindi WER 6.81–8.13% across chunk sizes, NVIDIA-run [P]; conversational Hindi OIWER 12.44% (Zencastr-run [P]) or 13.8–14.18% (leaderboard mirrors [S]); about 240 streams at 80 ms chunks and 2,400 at 1,120 ms on one H100 [P] ([card](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b)) | About 4–8 OIWER points behind the closed systems on the public conversational set (6.4–8.5% [S]). Zencastr reports a habit of returning no text for one- or two-word replies | Existing class: `NvidiaSTTService` in `/home/user/pipecat/src/pipecat/services/nvidia/stt.py` (Riva gRPC streaming, interim transcripts, Hindi mapped to `hi-IN`), pointed at a self-hosted Speech NIM or Riva endpoint. Hindi in the NIM's multilingual profile is unconfirmed, and the NIM is an NVIDIA container, not an open-source runtime: a third-party table lists Riva as paid NVIDIA AI Enterprise software [S], and the NIM's own licence terms were not confirmed. Serving through NeMo, NeMo-Speech.cpp or Transformers needs a new STT service |
| Other Indian languages, real-time | **SraVaani-1.0-live** | Strictly open: MIT; gated (auto) | The better evidenced of two strictly open streaming families that cover Bengali, Tamil, Telugu, Marathi, Gujarati, Kannada, Malayalam, Punjabi, Odia and Assamese, with results averaged over several test sets per language. WER at 480 ms: Assamese 19.7, Bengali 20.1, Marathi 23.9, Kannada 26.4, Gujarati 27.8, Punjabi 29.5, Telugu 29.6, Tamil 30.9, Odia 35.2, Malayalam 37.5; ARTPARK-run [P] ([card](https://huggingface.co/ARTPARK-IISc/SraVaani-1.0-live)) | No shared test with any commercial streaming API. Against its own offline mode, 480 ms streaming costs 2.2–12.0 points by language (16-language average 22.8% to 28.2%). No Urdu or Kashmiri; see the next row | Needs a new STT service (as in the first row). Bodo, Dogri, Manipuri and Santali have no entry in Pipecat's `Language` enum (`/home/user/pipecat/src/pipecat/transcriptions/language.py`) |
| Urdu and Kashmiri, real-time | Pravega Streaming ASR v1 (DheeYantra), to be tested | Strictly open: CC-BY-4.0 weights | The only server-class open streaming model found for either. FLEURS Urdu WER 24.2%, CER 10.1% at 320 ms chunks; Kashmiri CER 17.3% on 72 internal clips; maker-run [P] ([results](https://huggingface.co/dheeyantra/pravega-streaming-asr-v1/raw/main/benchmark/RESULTS.md)) | No shared test. Released 14 Dec 2026 | Needs a new STT service (`STTService` subclass) |
| Kannada, Malayalam, Telugu, real-time: custom-licence alternative | Koyal Indic 600M | Custom: OpenMDW-1.1 (terms unread [U]); gated (auto) | Offline WER_SCRIBE on FLEURS-RO: Hindi 12.33, Kannada 12.75, Malayalam 18.58, Telugu 20.65; Adalat-run [P]. Rank 29 of 30 on voiceofindia.ai at 12.11% OI-WER [P] ([card](https://huggingface.co/adalat-ai/koyal-indic-600m-1.0)) | Its published streaming numbers are simulated, not chunk-wise streaming; it is not trained for code-switched speech | Needs a new STT service around NeMo 3.0.0 or later |
| Highest accuracy, offline: strict-licence pick | **SraVaani 1.5** | Strictly open: MIT; gated (auto) | Ahead of Indic-Transcribe Core in 11 of 19 languages on public sets (Hindi 11.73 against 12.18, Tamil 22.22 against 25.72); ARTPARK-run [P] ([card](https://huggingface.co/ARTPARK-IISc/SraVaani-1.5)). On Voice of India's Hindi phone calls version 1.0 scores 5.85% against Core's 2.40% [P]. Version 1.5 is not on that board; on Voice Arena's private Hindi set it scores 6.15% against 5.74% for version 1.0 [P] | Saaras v4 leads it in 11 of 19 languages in the same ARTPARK run: Hindi 10.19 against 11.73, Indian English 5.46 against 14.66, Urdu 24.71 against 44.24 | Needs a new STT service: a `SegmentedSTTService` subclass around the TorchScript export (torch, transformers and sentencepiece only) |
| Highest accuracy, offline: accuracy upgrade on telephone audio | **Indic-Transcribe Core** | Custom: Indic Open Model License v1.0 (conditions as above); the base model canary-1b-v2's licence also applies; gated (auto) | Voice of India: 8.7% average OIWER against Saaras V3's 10.7%, ahead in all 15 languages; run by AI4Bharat, the benchmark's co-creator [P] ([card](https://huggingface.co/bodhan-ai/indic-transcribe-core)). Rank 1 of 30 on voiceofindia.ai, 2.40% against Saaras v3's 2.82% [P] | In ARTPARK's public-set run Saaras v4 leads Core in 11 of 19 languages: Hindi 10.19 against 12.18, Indian English 5.46 against 9.96 ([SraVaani-1.5 card](https://huggingface.co/ARTPARK-IISc/SraVaani-1.5)) | Needs a new STT service: a `SegmentedSTTService` subclass calling Transformers, NeMo, the Triton backend or Bodhan's HTTP server. Pass the language explicitly |
| Hinglish (Hindi–English code-mixed), real-time | **SraVaani-1.0-live** | Strictly open: MIT; gated (auto) | Writes English words in Latin script inside Devanagari text; its Hindi figures (16.8% at 480 ms) are scored against code-switched references; ARTPARK-run [P] | Unmeasured. The one open benchmark of real 8 kHz Hinglish calls (SquadStack) has no open-model row; the commercial leaders score 8.77–9.31% semantic WER there ([SquadStack](https://huggingface.co/datasets/Squadstack/conversational-streaming-asr-benchmark)) | Needs a new STT service (as in the first row) |
| Hindi and Hinglish, final transcripts per turn: strict-licence pick | **Maya Transcribe** | Strictly open: Apache-2.0; not gated | Voice of India Hindi phone calls: 5.85% OI-WER overall and 9.92% on short clips, against 7.36% and 16.26% for SraVaani 1.0, run by the benchmark's owners [P] ([slice file](https://voiceofindia.ai/data/wer_by_slice.csv)). Hindi–English code-mix WER 16.97%, level with Indic-Transcribe Flex at 17.05%; Gram Vaani phone speech 19.94%; Maya-run [P] ([card](https://huggingface.co/maya-research/maya-transcribe)) | 2.2 points behind Saaras v3 on the same Voice of India scoring (3.69%). Ahead of Saaras v3 on Maya's own phone-speech and code-mix sets | Existing class: `OpenAISTTService` in `/home/user/pipecat/src/pipecat/services/openai/stt.py`, pointed at a vLLM server. Checked by reading code, not run |
| Hinglish, final transcripts per turn: strict-licence runner-up | Trelis whisper-hinglish-preview (research preview) | Strictly open: Apache-2.0 | CoSHE-500 conversational code-switch 13.67%; code-switched FLEURS 10.19%; accented adult 12.73%; accented child 10.69%; Trelis-run [P] ([card](https://huggingface.co/Trelis/whisper-hinglish-preview)) | 2.2 points behind Saaras-v3 on CoSHE-500 (11.47%) and 2.6 points behind Scribe-v2 on code-switched FLEURS (7.57%); ahead of both on the two accented sets | Existing class: `WhisperSTTService` in `/home/user/pipecat/src/pipecat/services/whisper/stt.py` (faster-whisper, final transcripts only), once the checkpoint is converted to CTranslate2 format |
| Hinglish, final transcripts per turn: custom-licence alternative | Indic-Transcribe Flex in mixed-script mode | Custom: Indic Open Model License v1.0 | Voice of India Hindi 4.1% OIWER, average 11.3%; AI4Bharat-run [P]. Emits Devanagari with English words and digits in Latin script, or fully romanised text ([Flex card](https://huggingface.co/bodhan-ai/indic-transcribe-flex)) | No code-switch benchmark figure in the notes | Needs a new STT service (`SegmentedSTTService` subclass) |
| CPU, streaming | **SraVaani-0.5-live** | Strictly open: MIT; gated (auto) | Card claim: "real-time-safe on CPU, >60× faster than real-time on a single GPU"; no measured CPU speed. Hindi 19.3% at 480 ms and 18.0% at 1,040 ms; ARTPARK-run [P] ([card](https://huggingface.co/ARTPARK-IISc/SraVaani-0.5-live)) | Unmeasured against commercial APIs. In Hindi it runs 2.4–3.0 points behind SraVaani-1.0-live at the same look-ahead | Needs a new STT service (`STTService` subclass) |
| CPU, final transcripts per turn (Hindi, Kannada, Malayalam, Telugu, Tamil) | **Koyal 120M monolingual** | Strictly open: CC-BY-4.0; gated (auto) | About 0.5 GB per model with official ONNX exports; Hindi WER_SCRIBE 9.03 on FLEURS-RO, Adalat-run [P]; rank 18 of 30 on voiceofindia.ai at 7.88% OI-WER [P] ([card](https://huggingface.co/adalat-ai/koyal-hi-120m-1.0)) | About 5 OI-WER points behind Saaras v3 on voiceofindia.ai (7.88 against 2.82); Hindi only | Needs a new STT service (`SegmentedSTTService` subclass around the ONNX export) |
| On-device | TinyASR | Open source with copyleft: GPL-3.0-or-later | 30–38 MiB per model; streaming plus a second pass; Hindi FLEURS WER 10.4%, CER 3.9% (Telegram's table, partly read) [P]; twelve Indian languages including Urdu ([card](https://huggingface.co/TelegramMessenger/TinyASR)) | Unmeasured | Needs a new STT service; the GPL affects how software that ships it may be distributed |

Three judgements sit behind the streaming rows. Among the strictly open models that stream, SraVaani-live is the only one with per-language numbers at each look-ahead. Pravega (CC-BY-4.0, 18 Indian languages) was released on 14 December 2026, has maker-run results only, and reaches 42.0% WER on streamed Hindi–English MUCS ([results](https://huggingface.co/dheeyantra/pravega-streaming-asr-v1/raw/main/benchmark/RESULTS.md)). Trelis streaming-transcription-1 (Apache-2.0) writes romanised Hinglish and has an independent Hindi score, but a weak one: 12.25% OI-WER and rank 41 of 42 on Voice Arena, where offline SraVaani 1.0 scores 5.74% ([Voice Arena](https://voicearena.com/stt-leaderboard/hindi)). Voxtral Mini 4B Realtime (Apache-2.0) scores 24.7% OIWER on conversational Hindi against 13.8–14.18% for Nemotron on the same leaderboard mirrors [S], and Qwen3-ASR (Apache-2.0) streams only through vLLM, with no Hindi-specific latency on its card and no streaming-mode Hindi accuracy in the notes ([llminfo mirror](https://llminfo.org/benchmarks/open-asr-wer-hindi-voice-arena-monsoon); [Qwen card](https://huggingface.co/Qwen/Qwen3-ASR-1.7B)). No shared test ranks SraVaani-1.0-live against Nemotron. Voice of India's slice file does put Nemotron 3.5 Streaming at 11.37% on Hindi phone calls, behind every strictly open per-turn model named above ([slice file](https://voiceofindia.ai/data/wer_by_slice.csv)). The notes judge the two roughly level on Hindi, on indirect evidence: the offline SraVaani-1.0 scores 11.38% on that leaderboard [S], and the live checkpoint at 1,040 ms runs 1.6 points behind the offline SraVaani-1.0 on ARTPARK's own sets (15.6% against 14.0%) ([paperswithcode mirror](https://paperswithcode.co/benchmark/open-asr-leaderboard-hindi); [SraVaani-1.0-live card](https://huggingface.co/ARTPARK-IISc/SraVaani-1.0-live)). That is an inference, not a measurement. Urdu has only Pravega for server-class streaming, with maker-run evidence, so the safer route is an offline model run per turn: Indic-Transcribe Core scores 5.0% OIWER on Voice of India Urdu, while SraVaani 1.5 reaches only 44.24% WER on public Urdu sets ([Core card](https://huggingface.co/bodhan-ai/indic-transcribe-core); [SraVaani-1.5 card](https://huggingface.co/ARTPARK-IISc/SraVaani-1.5)).

**Why Maya Transcribe and not Trelis for per-turn Hinglish.** No test includes both, so this rests on the kind of evidence each has.

- **Independent phone results.** Maya Transcribe has one, and it leads every strictly open model in that file. Trelis whisper-hinglish-preview has only maker-run and rival-run results.
- **Short replies.** On clips the board calls short, Maya scores 9.92% against 11.50% for IndicConformer, 16.26% for SraVaani 1.0 and 18.18% for Qwen3-ASR ([slice file](https://voiceofindia.ai/data/wer_by_slice.csv)).
- **Integration.** vLLM serves it behind the API that `OpenAISTTService` already calls. Trelis needs a CTranslate2 conversion.
- **What would change the pick.** The lead over IndicConformer (MIT, 5.89%) is only 0.04 points overall. The maker of a derivative model measured Maya at 41.43% on Gram Vaani in its own harness, against 19.94% on Maya's card, without stating whether the required style prompt was sent ([VoxEcho card](https://huggingface.co/shujaAK/voxecho-0.8b)). TheWhisper (CC-BY-4.0) and SraVaani 1.5 are close to SraVaani 1.0 on Voice Arena and share no test with Maya. Run Maya, Trelis and TheWhisper on your own calls before committing.

If the Indic Open Model License is acceptable, Core and Flex are more accurate than Maya on phone calls: 3.39% and 4.01% on the same scoring.

An offline model can still drive a live agent. Pipecat's `SegmentedSTTService` (`/home/user/pipecat/src/pipecat/services/stt_service.py`) buffers each voice-activity segment, transcribes it in a background task and pushes one final transcript, so Maya Transcribe, SraVaani 1.5 or Indic-Transcribe Core can run once per caller turn. Caller turns are short: the median is 3.1 s on ConvoZen's phone-line benchmark ([ConvoZen](https://convozen.ai/research/api/articles/indictelephony-bench/raw)). At the 25–41× real-time offline speed Bodhan reports for Indic-Transcribe on one H100, a three-second turn costs roughly 0.1 s of decoding; that figure is derived, and per-segment latency is unpublished ([serving.md](https://github.com/Bodhan-AI/bodhan_genai/blob/main/docs/asr/serving.md)). The price is the loss of partial transcripts, which matters for any barge-in or turn-taking logic that reads interim text. Bodhan's own buffered websocket server is not a substitute for a streaming model: its time to first text is about 4.0 s at the 95th percentile with 32 sessions on a GPU.

Three models should load into an existing Pipecat class without conversion, though none was run for this chapter:

- **Maya Transcribe** through `OpenAISTTService` and vLLM (example below).
- **Duolect** through `WhisperSTTService`, using its CTranslate2 build; CC-BY-SA-4.0, Hinglish ([card](https://huggingface.co/Hamzakhan27/duolect-hinglish-turbo-ct2)).
- **`collabora/faster-whisper-small-hindi`** through `WhisperSTTService`; CC-BY-4.0, with no accuracy figure in the notes ([card](https://huggingface.co/collabora/faster-whisper-small-hindi)).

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

`style: mixed` keeps English words in Latin script and `style: native` writes everything in Devanagari; the card says to always send one ([card](https://huggingface.co/maya-research/maya-transcribe)). vLLM passes the request's prompt to the model as the system message, which is where this model expects it ([vLLM source](https://github.com/vllm-project/vllm/blob/main/vllm/model_executor/models/qwen3_asr.py)). Leave the service's `keywords` setting unset, because it is an OpenAI-only field. Clips are limited to 30 s.

Maya Transcribe should not be planned on for live partials. vLLM's realtime route decodes this architecture in separate 5-second segments, so a 3-second reply produces no text before it ends ([vLLM source](https://github.com/vllm-project/vllm/blob/main/vllm/model_executor/models/qwen3_asr_realtime.py)). `OpenAIRealtimeSTTService` also sends a different session format and sample rate, so that route needs a new class.
Pipecat ships no measured latency for self-hosted recognisers: `/home/user/pipecat/src/pipecat/services/stt_latency.py` carries a 1.0 s placeholder for the NVIDIA and Whisper services, to be replaced through the `ttfs_p99_latency` argument after measuring the deployment.

### Licence terms decide what can be shipped

Three licence families in the catalogue are strictly open. The custom ones are where the conditions lie, and OpenMDW-1.1 was not read in full.

| Licence | Class | What it permits, as far as the notes establish | Catalogue models | Verif. |
|---|---|---|---|---|
| MIT | Strictly open | Permissive; commercial use allowed. The SraVaani 1.5, 1.0-live and 0.5-live repositories and both IndicConformer repositories are gated (auto) | SraVaani 1.5, 1.0, 1.0-live, 0.5-live (Hugging Face metadata); IndicConformer (card, metadata and GitHub); IndicWhisper; Whisper large-v3-turbo | [P] |
| Apache-2.0 | Strictly open | Permissive; commercial use allowed | Qwen3-ASR, Rumble-2-Flash, Voxtral Mini 4B Realtime, Omnilingual ASR, Gemma 4 E4B-it, IndicWav2Vec, Oriserve Apex, Maya Transcribe (keep its NOTICE file), Vaani 1.1 Native, Srota, VaaniCall, Shruti, Trelis whisper-hinglish-preview and streaming-transcription-1, ARTPARK whisper-large-v3-vaani-hindi, vasista22 whisper-hindi | [P] |
| CC-BY-4.0 | Strictly open | Commercial use allowed with attribution | Koyal 120M, Pravega (weights), Svanita, collabora faster-whisper-small-hindi, TheWhisper | [P] |
| Indic Open Model License v1.0 | Custom open-weight, with conditions | Commercial use and self-hosting are free. Hosting the model as an API or service for third parties needs Bodhan's written approval; nonprofit, government and academic hosts are exempt, as is anyone who publishes an equally capable open version within 90 days. Derivatives must carry the same licence. A separate licence is needed above 500M monthly active users or $250M revenue. The base model canary-1b-v2's licence also applies. Zencastr released its fine-tune under this licence because Indic-Transcribe Core selected its training transcripts ([Core card](https://huggingface.co/bodhan-ai/indic-transcribe-core); [Zencastr card](https://huggingface.co/zencastr/nemotron-3.5-asr-streaming-0.6b-hindi)) | Indic-Transcribe Core and Flex; Zencastr Hindi fine-tune | [P] |
| OpenMDW-1.1 | Custom open-weight, terms unread | NVIDIA's cards say "ready for commercial use" (streaming model) and "ready for commercial or non-commercial use" (Transcribe). The licence text was not read line by line, so its conditions are unverified ([licence text](https://openmdw.ai/license/1-1/)) | Nemotron 3.5 ASR Streaming, Nemotron 3.5 Transcribe, Koyal Indic 600M, one community telephony fine-tune | Card statements [P]; full terms [U] |
| Apache-2.0 plus Gemma Terms of Use | Custom open-weight, with use restrictions | The maker's own parts are Apache-2.0. The decoder derives from Gemma 3 270M and carries Google's use restrictions ([NOTICE](https://huggingface.co/Prahaladha/hima-asr/raw/main/NOTICE)) | Hima-ASR | [P] |
| CC-BY-SA-4.0 | Open, share-alike | Commercial use allowed; adapted versions must carry the same licence | Duolect | [P] |
| OpenRAIL | Use-restricted | Terms must be checked before use | Shunya zero-stt-hinglish | [P] |
| GPL-3.0-or-later | Open source, copyleft | Affects distribution of software that ships the model | TinyASR | [P] |
| llama3 community licence | Not an OSI-open licence | Not usable under an open-source rule | Shuka v1 | [P] |
| CC-BY-NC-4.0 | Non-commercial | No commercial use | indic-seamless; Kalam; CoSHE-500 test set; Meta MMS is widely documented under it [U] | [P]; MMS [U] |

### Catalogue of open models: seven families stream, the accuracy leaders do not

The catalogue is grouped by how each model can be used. It draws on two notes files, a catalogue and a sweep of 10,980 Hugging Face repositories (`/home/user/pipecat/research_notes/Indic speech models for voice agents/`). Entries marked "added" come from other notes. Hugging Face repository creation dates stand in for release dates.

**Group A. True streaming with partial transcripts (seven families, ten catalogue entries).**

| Model | Maker, release | Size, architecture | Indian languages | Licence | Mode | Served by | Verif., source |
|---|---|---|---|---|---|---|---|
| **Nemotron 3.5 ASR Streaming 0.6B** | NVIDIA; 4 Jun 2026 | 600M; cache-aware FastConformer (24 layers) + RNN-T with a language-ID prompt | Hindi only. 40 language-locales in all: 32 transcribe out of the box, 8 need fine-tuning | OpenMDW-1.1 (custom); not gated | Streams natively; chunk of 80, 160, 320, 560 or 1,120 ms chosen at run time; `target_lang=auto` detects the language | NeMo; NeMo-Speech.cpp (GGUF, `--stream`); Transformers 5.13.0 or later; NVIDIA Speech NIM | [P] [card](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b) |
| **Zencastr Hindi fine-tune** (`zencastr/nemotron-3.5-asr-streaming-0.6b-hindi`) | Zencastr; Dec 2026 (last modified 18 Dec) | Same 600M; noisy-student training on 15,252 h kept from a 32,843 h pool of Hindi podcast conversations | Hindi only (the fine-tune loses the other languages) | Indic Open Model License v1.0 (custom) | Streams natively, same look-aheads | NeMo or NeMo-Speech.cpp `--stream` | [P] [card](https://huggingface.co/zencastr/nemotron-3.5-asr-streaming-0.6b-hindi) |
| **SraVaani-1.0-live** | ARTPARK at IISc; 9 Dec 2026 | About 475M (encoder 433M); cache-aware FastConformer + TDT, greedy decoding | 65 languages and dialects. Scheduled: as, bn, brx, doi, gu, hi, kn, kok, mai, ml, mni, mr, ne, or, pa, sa, sat, sd, ta, te, plus English. No Urdu or Kashmiri | MIT (strict); gated (auto) | Streams natively; one checkpoint, look-ahead of 1,040, 480, 80 or 0 ms, or offline, switchable at run time; a partial transcript per chunk | FP16 TorchScript with a small Transformers wrapper (`trust_remote_code`); needs torch, transformers and sentencepiece, no NeMo | [P] [card](https://huggingface.co/ARTPARK-IISc/SraVaani-1.0-live) |
| **SraVaani-0.5-live** | ARTPARK at IISc; 16 Jul 2026 | About 430M; cache-aware FastConformer + CTC head | 63 languages and dialects; "Not supported: Urdu and Kashmiri" | MIT (strict); gated (auto) | Streams natively, same four look-aheads | Same TorchScript packaging | [P] [card](https://huggingface.co/ARTPARK-IISc/SraVaani-0.5-live) |
| **Pravega Streaming ASR v1** | DheeYantra; 14 Dec 2026 | 298M; Zipformer transducer | 18: as, bn, gu, hi, kn, ks, kok, mai, ml, mni, mr, ne, or, pa, sa, ta, te, ur, plus English | CC-BY-4.0 weights, Apache-2.0 code (strict) | Streams natively in 320 ms chunks; the language must be given | Its own PyTorch code | [P] [card](https://huggingface.co/dheeyantra/pravega-streaming-asr-v1) |
| **Trelis streaming-transcription-1** | Trelis; 10 Dec 2026 | Qwen3-ASR style, causal audio encoder | Hindi only (20 languages), with a romanised Hinglish mode | Apache-2.0 (strict) | Streams natively in 480 ms chunks | Trelis's hosted socket, or a self-written PyTorch loop; GGUF exists | [P] [card](https://huggingface.co/Trelis/streaming-transcription-1) |
| **Koyal Indic 600M** (`koyal-indic-600m-1.0`) | Adalat AI; 17 Sep 2026 | About 600M; Nemotron 3.5 encoder + new prompt-conditioned RNN-T decoder + new 6,000-token tokenizer | hi, kn, ml, te | OpenMDW-1.1 (custom); gated (auto) | Dual mode: offline, and streaming at 1,040, 480, 240 or 0 ms. Published streaming numbers are "streaming-masked full-utterance decodes, not chunk-wise cache-aware inference" | NeMo 3.0.0 or later | [P] [card](https://huggingface.co/adalat-ai/koyal-indic-600m-1.0) |
| **Voxtral Mini 4B Realtime 2602** | Mistral; Feb 2026 | About 4B streaming speech-LLM; GPU of 16 GB or more | Hindi only (13 languages) | Apache-2.0 (strict) | Streams; configurable delay, 480 ms recommended | vLLM Realtime API only | [P] [card](https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602) |
| **Qwen3-ASR 1.7B / 0.6B** | Alibaba Qwen; Jan 2026 | 1.7B and 0.6B speech-LLMs based on Qwen3-Omni | Hindi only (30 languages plus 22 Chinese dialects) | Apache-2.0 (strict) | Streams only through the vLLM backend, without batching or timestamps | `qwen-asr` package (Transformers or vLLM), `qwen-asr-serve` | [P] [card](https://huggingface.co/Qwen/Qwen3-ASR-1.7B) |
| **TinyASR** | Telegram; Dec 2026 | About 30–38 MiB per model, INT4, Zipformer-style | hi, bn, ta, te, mr, gu, kn, ml, pa, or, as, ur (75 languages) | GPL-3.0-or-later (copyleft) | Streams, with a second pass | Runs on-device | [P] [card](https://huggingface.co/TelegramMessenger/TinyASR) |

Two community fine-tunes of Nemotron 3.5 for Hinglish telephony exist and are experimental. The card of `ankitsundriyal48032/hinglish-telephony-asr-nemotron-0.6b` (OpenMDW-1.1) says "The best paid engines are still clearly more accurate on Indian call-centre audio", notes that short answers such as "haan" and "nahi" are sometimes dropped, and warns that its training-data licences are unclear [P] ([card](https://huggingface.co/ankitsundriyal48032/hinglish-telephony-asr-nemotron-0.6b)). `addyo07/nemotron-3.5-0.6b-hinglish` (Apache-2.0 per Hugging Face metadata) reports about 24.75% WER on clean Hindi, a slight regression against the base [S] ([card](https://huggingface.co/addyo07/nemotron-3.5-0.6b-hinglish)).

**Group B. Offline or per-segment models.**

| Model | Maker, release | Size, architecture | Indian languages | Licence | Mode | Served by | Verif., source |
|---|---|---|---|---|---|---|---|
| **Indic-Transcribe Core** | Bodhan AI and AI4Bharat; repository 19 Aug 2026, blog 8 Sep 2026 | 1.2B; NVIDIA Canary encoder-decoder: FastConformer encoder (32 layers, 811M) + Transformer decoder (24 layers, 419M); 4.6 GB; base `nvidia/canary-1b-v2` | 25: Indian English, the 22 scheduled languages, Bhojpuri and Bhili | Indic Open Model License v1.0 (custom); gated (auto) | Offline; clips up to 30 s, refuses more than 45 s in one pass; real-time streaming is listed as future work | Transformers (bf16), NeMo checkpoint, Triton Python backend, Bodhan's `bodhan_genai` server (HTTP, and buffered websocket) | [P] [card](https://huggingface.co/bodhan-ai/indic-transcribe-core) |
| **Indic-Transcribe Flex** | Bodhan AI and AI4Bharat; 7 Aug 2026 | Same 1.2B; three output modes: native script, mixed script with inverse text normalisation, romanised | 27: Core's 25 plus Chhattisgarhi and Haryanvi | Indic Open Model License v1.0 (custom) | Offline | Same as Core | [P] [card](https://huggingface.co/bodhan-ai/indic-transcribe-flex) |
| **SraVaani 1.5** | ARTPARK at IISc; 9 Dec 2026 | About 458M; FastConformer + hybrid TDT-CTC; FP16 TorchScript of about 940 MB | 67 languages and dialects: all 22 scheduled, English, and 44 non-scheduled (Bhojpuri, Chhattisgarhi, Awadhi, Marwari, Tulu, Mizo and others) | MIT (strict); gated (auto) | Offline | TorchScript with a Transformers wrapper; torch, transformers, sentencepiece | [P] [card](https://huggingface.co/ARTPARK-IISc/SraVaani-1.5) |
| **SraVaani 1.0** | ARTPARK at IISc; repository 2 Feb 2026, paper arXiv 2608.08235 (Aug 2026) | About 430M FastConformer TDT-CTC; FP16 of about 900 MB; pretrained on 31,255 h of Vaani (105 languages) with audio-image alignment, fine-tuned on about 31,270 h | 65 languages and dialects | MIT (strict; Hugging Face metadata) | Offline | FP16 export | [P] [card](https://huggingface.co/ARTPARK-IISc/SraVaani-1.0) |
| **IndicConformer 600M multilingual** (superseded) | AI4Bharat, IIT Madras; 15 Mar 2025 | 600M; multilingual Conformer, hybrid CTC + RNN-T | The 22 scheduled languages | MIT (strict); gated (auto) | No streaming documented | ONNX assets behind a Hugging Face `trust_remote_code` wrapper; `.nemo` files through AI4Bharat's NeMo fork | [P] [card](https://huggingface.co/ai4bharat/indic-conformer-600m-multilingual), [GitHub](https://github.com/AI4Bharat/IndicConformerASR) |
| **IndicConformer per-language "large"** (dated) | AI4Bharat; 5 Sep 2024 | Hybrid CTC-RNNT Conformer "large"; size absent from primary sources (commonly cited as about 120–130M [U]) | 22 separate monolingual models | MIT (strict; Hugging Face metadata); gated (auto) | Offline | `.nemo`; needs AI4Bharat's NeMo fork (`nemo-v2` branch) | [P] [card](https://huggingface.co/ai4bharat/indicconformer_stt_hi_hybrid_ctc_rnnt_large) |
| **IndicWav2Vec (Hindi)** (dated) | AI4Bharat; 2022 | wav2vec 2.0 with CTC | Hindi; other per-language models exist | Apache-2.0 (strict; Hugging Face metadata); gated (auto) | Offline; can be chunked, no tooling for partials | Not recorded | [P] licence and date only, [card](https://huggingface.co/ai4bharat/indicwav2vec-hindi) |
| **Koyal 120M monolingual** (`koyal-{hi,kn,ml,te,ta}-120m-1.0`) | Adalat AI; 8 Sep 2026 (Tamil ONNX 22 Dec 2026) | About 120M (about 0.5 GB); Conformer hybrid TDT-CTC, warm-started from AI4Bharat's MahaDhwani encoder (279K h, 22 languages) | hi, kn, ml, te, and Tamil as ONNX | CC-BY-4.0 (strict); gated (auto) | Offline only | NeMo; official ONNX exports | [P] [card](https://huggingface.co/adalat-ai/koyal-hi-120m-1.0) |
| **Nemotron 3.5 Transcribe 30B-A4B** | NVIDIA; 28 Oct 2026 on build.nvidia.com | Speech-LLM, hybrid mixture-of-experts; about 4.3B active of 30B+ parameters | Hindi ("Leading"); Bengali, Marathi, Tamil, Telugu ("Supported, may need fine-tuning"); code-switching ticked for all five | OpenMDW-1.1 (custom) | Offline only; suits a second pass or post-call transcripts | vLLM or SGLang-Omni OpenAI-compatible server, Transformers, GGUF; optimised NIM | [P] [card](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B) |
| **Rumble-2-Flash** | Reson8; Oct–Nov 2026 | 0.5B; fine-tune of Qwen3-ASR-0.6B | hi, bn (45 languages) | Apache-2.0 (strict) | Streaming not stated on the card | Transformers and vLLM | [P] [card](https://huggingface.co/Reson8/Rumble-2-Flash) |
| **Omnilingual ASR** (omniASR CTC and LLM variants) | Meta; Nov 2025 | 325M to 7.8B; wav2vec2 encoder + CTC or LLM decoder | 1,600+ languages including Indian ones | Apache-2.0 (strict; model and code) | Offline | Its own `omnilingual-asr` pipeline | [P] [card](https://huggingface.co/facebook/omniASR-LLM-7B) |
| **Gemma 4 E4B-it** | Google; 2 Mar 2026 | Multimodal LLM with audio input, not an ASR-specific model | Indian languages by prompt | Apache-2.0 (strict; Hugging Face metadata) | Offline | Not recorded | [P] licence; performance [S]; [card](https://huggingface.co/google/gemma-4-E4B-it) |
| BharatGen Shrutam-2 (added; not in the notes' catalogue) | BharatGen | About 2B | 12 languages | Apache-2.0 plus a naming policy | Batch only | Not recorded | [S] third-party table only ([Bolcho](https://bolcho.pro/blog/on-prem-speech-to-text-tts-indian-languages)) |
| **Maya Transcribe** | Maya Research; 2 Nov 2026 | 782M; full fine-tune of Qwen3-ASR-0.6B; 1.56 GB | Hindi and Hinglish; Devanagari or mixed-script output by prompt | Apache-2.0 (strict); not gated | Per segment, up to 30 s; no timestamps | vLLM, Transformers | [P] [card](https://huggingface.co/maya-research/maya-transcribe) |
| **Vaani 1.1 Native** (unrelated to ARTPARK's Vaani) | Sorika Labs; 1 Dec 2026 | 782M; fine-tune of Qwen3-ASR-0.6B | Hindi and Hinglish; same style prompts as Maya | Apache-2.0 (strict) | Per segment | vLLM, Transformers | [P] [card](https://huggingface.co/sorika-labs/vaani-1.1-native) |
| **Hima-ASR** | Prahaladha; 12 Oct 2026 | 0.46B; Conformer encoder + Gemma 3 270M decoder | as, bn, gu, hi, kn, ml, mr, or, pa, ta, te, plus English | Apache-2.0 plus Gemma Terms (custom) | Offline, 1–30 s; also outputs intent, emotion and end-of-turn | Transformers with custom code; ONNX | [P] [card](https://huggingface.co/Prahaladha/hima-asr) |
| **Srota** | moorlee; 29 May 2026 | 780M; fine-tune of Qwen3-ASR-0.6B | Hinglish | Apache-2.0 (strict) | Per segment | Transformers, vLLM | [P] [card](https://huggingface.co/moorlee/qwen3-asr-0.6b-hinglish) |
| **VaaniCall** | TieIncred; 14 Aug 2026 | NeMo FastConformer; trained with simulated phone codecs and packet loss | 10 Indian languages plus English | Apache-2.0 (strict) | Offline; streaming is called "friendly", not shown | NeMo | [P] [card](https://huggingface.co/TieIncred/VaaniCall) |
| **Svanita** | prasadvittaldev; 19 Sep 2026 | 0.6B; Parakeet base | hi, te and English, mixed script | CC-BY-4.0 (strict) | Offline | ONNX on CPU | [P] [card](https://huggingface.co/prasadvittaldev/svanita-0.6b) |
| **Shruti** and **AksharSTT v4** | Udgam Labs; ByteKnot Labs; Oct and Nov 2026 | 55M; 29.5 MB files | Hindi and Hinglish; Shruti has versions for nine more languages | Apache-2.0 (strict) | Per segment, on-device | Cactus engine | [P] [Shruti](https://huggingface.co/udgamlabs/Shruti), [Akshar](https://huggingface.co/byteknotlabs/AksharSTT-V4) |
| **Tamil ASR Qwen3** | Lemura Labs; 1 Jul 2026 | 1.7B; Qwen3-ASR base | Tamil | Apache-2.0 (strict) | Per segment | Transformers, vLLM | [P] [card](https://huggingface.co/lemuralabs/tamil-asr-qwen3) |

**Seen, not evaluated.** These have public weights but no usable evaluation: `webkul/hinglish-asr-transcribe2-nano-finetuned`, `inspiredclone101/qwen3-asr-indic-22lang-lora-v1`, `shujaAK/voxecho-0.8b` (training-data licences "under review"), `Sumitdas06/anulekh-hindi-asr-v1`, `foduucom/foduu-whistle-hinglish`, `SkunkWorkLabs/varuna-stt`, `praveenchand/Dhvani-ASR` and `FunAudioLLM/Fun-ASR-MLT-Nano-2512`. `gnani-ai/gnani`, `zero-runtime/ZRT-ASR-Hinglish` and `ConvoZenAI/akshara` are Hugging Face pages for hosted services and contain no usable weights.

**Group C. Whisper and Whisper fine-tunes.** All work on 30-second windows and give no native partial transcripts; they run on Transformers or, in CTranslate2 format, on faster-whisper.

| Model | Maker, release | Base and training | Indian languages and output | Licence | Verif., source |
|---|---|---|---|---|---|
| **Whisper large-v3 / large-v3-turbo** (dated) | OpenAI; 2023 / Oct 2024 | 1.55B / 809M encoder-decoder | 99 languages including hi, bn, ta, te, mr, gu, kn, ml, pa, ur, as, ne, sd, sa | Turbo: MIT (strict) [P]; large-v3 licence not re-checked [U] | [P] turbo, [card](https://huggingface.co/openai/whisper-large-v3-turbo) |
| **IndicWhisper** (Vistaar; dated) | AI4Bharat; 2023 | Whisper fine-tunes on 10,700+ h of Vistaar-train; the Hindi path suggests whisper-medium (exact size [U]) | One model each for bn, gu, hi, kn, ml, mr, or, pa, sa, ta, te, ur | MIT (strict): "applies to all the fine-tuned language models" | [P] [GitHub](https://github.com/AI4Bharat/vistaar) |
| **Whisper-Hindi2Hinglish Apex / Prime / Swift** | Oriserve; Apex 29 Oct 2025, Prime 2025, Swift Feb 2025 | Apex: large-v3-turbo; Swift: whisper-base; about 700 h of noisy Indian-accented Hindi | Hindi speech to romanised Hinglish (Latin script) | Apex: Apache-2.0 (strict) [P]; Prime and Swift [U] | [P] [Apex](https://huggingface.co/Oriserve/Whisper-Hindi2Hinglish-Apex), [Prime](https://huggingface.co/Oriserve/Whisper-Hindi2Hinglish-Prime), [Swift](https://huggingface.co/Oriserve/Whisper-Hindi2Hinglish-Swift) |
| **Trelis whisper-hinglish-preview** | Trelis; Jun 2026, research preview | Whisper-large-v3, built on ARTPARK's Vaani-Hindi fine-tune | Hindi, English and Hinglish in mixed native scripts (Devanagari and Latin) through a code-switch token | Apache-2.0 (strict) | [P] [card](https://huggingface.co/Trelis/whisper-hinglish-preview) |
| **ARTPARK whisper-large-v3-vaani-hindi** | ARTPARK at IISc; 2025 | Whisper-large-v3 fine-tuned on about 718 h (Vaani, Gramvaani, IndicVoices, FLEURS, IndicTTS, Common Voice) | Hindi, Devanagari only | Apache-2.0 (strict) | [P] [card](https://huggingface.co/ARTPARK-IISc/whisper-large-v3-vaani-hindi) |
| **shunyalabs/zero-stt-hinglish** | Shunya Labs; Dec 2026 (last modified) | Whisper-medium post-trained on Vaani and proprietary data; a "lighter version" of the commercial Horizon Code-Switch | Hinglish, mixed-script output | OpenRAIL (use-restricted) | [P] [card](https://huggingface.co/shunyalabs/zero-stt-hinglish) |
| **vasista22/whisper-hindi-large-v2** and small, medium (dated) | Vasista Lodagala, IIT Madras SPRING lab, Bhashini-funded; Apr 2023 | Whisper-large-v2 fine-tuned on GramVaani, ULCA, FLEURS | Hindi; the family's other languages are [U] | Apache-2.0 (strict) | [P] [card](https://huggingface.co/vasista22/whisper-hindi-large-v2) |
| **collabora/faster-whisper-small-hindi** | Collabora; May 2025 | whisper-small-hindi converted to CTranslate2 for WhisperLive | Hindi | CC-BY-4.0 (strict) | [P] [card](https://huggingface.co/collabora/faster-whisper-small-hindi) |
| **TheWhisper large-v3-turbo** | TheStage AI; Oct 2025, updated Dec 2026 | 0.8B, based on Whisper-large-v3-turbo | hi, bn (39 languages) | CC-BY-4.0 (strict; Hugging Face metadata) | [P] licence and languages; performance [S]; [card](https://huggingface.co/TheStageAI/thewhisper-large-v3-turbo) |
| **Duolect** | Hamza Khan; 16 Dec 2026 | Whisper-large-v3-turbo | Hindi and Hinglish, mixed script, no punctuation | CC-BY-SA-4.0 (share-alike) | [P] [card](https://huggingface.co/Hamzakhan27/duolect-hinglish-turbo), [CTranslate2 build](https://huggingface.co/Hamzakhan27/duolect-hinglish-turbo-ct2) |

**Group D. Not usable in an open commercial stack, or no Indian language.**

| Model | Maker, release | Why it is out | Verif., source |
|---|---|---|---|
| **Shuka v1** | Sarvam AI; 2024, card updated Mar 2025 | llama3 community licence, not OSI-open. An audio question-answering model (Saaras v1 encoder + Llama3-8B + 60M projector), not a transcription model; trained on English and Hindi | [P] [card](https://huggingface.co/sarvamai/shuka-1) |
| **ai4bharat/indic-seamless** | AI4Bharat; Mar 2025 | CC-BY-NC-4.0, non-commercial. SeamlessM4T fine-tune for as, bn, gu, hi, ta, te, ur, kn, ml, mr, sd, ne, en | [P] licence and languages, [card](https://huggingface.co/ai4bharat/indic-seamless) |
| **Kalam** tiny, base, small | Kapture CX; 2026 | CC-BY-NC-4.0, non-commercial | [P] [card](https://huggingface.co/kapturecx/Kalam-base) |
| **Parakeet TDT 0.6B v3, Canary-1b-v2, Nemotron-Labs Unified ASR 0.6b** | NVIDIA; 2025, 2025, 27 Oct 2026 | No Indian language: the cards list 25 European languages only. Licences CC-BY-4.0, CC-BY-4.0, OpenMDW-1.1 | [P] [Parakeet v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3), [Canary](https://huggingface.co/nvidia/canary-1b-v2), [Unified](https://huggingface.co/nvidia/nemotron-labs-unified-asr-0.6b) |
| Meta MMS `mms-1b-all` (added) | Meta | Licence could not be re-fetched; widely documented as CC-BY-NC 4.0. Confirm on the card before any use | [U] [card](https://huggingface.co/facebook/mms-1b-all) |
| Sarvam Saaras v3 / v4 (added) | Sarvam AI | No open weights. Sarvam's Hugging Face organisation holds language models, a translation model, a text classifier and Shuka, and no speech recogniser; Saaras is API-only | [P] [organisation page](https://huggingface.co/sarvamai) |
| NVIDIA Parakeet 1.1B RNNT Multilingual, "Indic" variant for bn-IN, hi-IN, ta-IN, en-US (added) | NVIDIA | Streams, but ships as a NIM/Riva container, not as open weights on Hugging Face; Riva is paid software per a third-party table | [S] [NGC collection](https://catalog.ngc.nvidia.com/orgs/nvidia/collections/parakeet-1-1b-rnnt-multilingual), [Bolcho](https://bolcho.pro/blog/on-prem-speech-to-text-tts-indian-languages) |

### Benchmarks: each maker leads its own test, and scores swing 2–4× between test sets

Indian-language benchmarks come in three generations: older read-speech sets bundled as Vistaar; natural and conversational sets (IndicVoices, Vaani, Lahaja, Svarah); and the 2026 leaderboards scored with OIWER (Voice of India, and Voice Arena "Monsoon" inside the Hugging Face Open ASR Leaderboard). The same model moves 2–4× across them: Nemotron 3.5 ASR scores 6.8% on FLEURS Hindi, 12–14% on Monsoon and 27% on IndicVoices. OIWER also lowers every model's Hindi figure against plain WER, so the two never mix.

| Benchmark | What it measures | Metric | Access, licence | Run by | Verif., source |
|---|---|---|---|---|---|
| Vistaar | 59 benchmarks over 12 languages: Kathbath, Kathbath-Hard (noisy), FLEURS, CommonVoice, IndicTTS, MUCS, Gramvaani; mostly read speech; 2023 | WER | MIT repository | AI4Bharat | [P] [GitHub](https://github.com/AI4Bharat/vistaar) |
| Voice of India | Unscripted telephone conversations: 15 languages, 139 regional clusters, 306,230 utterances, 536 h, 36,691 speakers; several reference transcripts per utterance | OIWER | Test data closed; public leaderboard | AI4Bharat and IIT Madras with Josh Talks | [P] [paper](https://www.isca-archive.org/interspeech_2026/bhogale26_interspeech.pdf), [site](https://voiceofindia.ai/) |
| Voice Arena "Monsoon" hi-IN | Public conversational Hindi test set, added to the Hugging Face Open ASR Leaderboard in Aug 2026; lattice references; a private split also exists | OIWER (`voi-oiwer` package) | CC-BY-4.0, not gated | Hugging Face leaderboard harness (independent of the model makers); Voice Arena also publishes its [own board](https://voicearena.com/stt-leaderboard/hindi) | [P] [dataset](https://huggingface.co/datasets/VoiceArena/MonsoonASR-Open-ASR-leaderboard-hi-IN), [blog, 28 Aug 2026](https://huggingface.co/blog/open-asr-leaderboard-global-south) |
| Vaani Benchmark V1.0 | District-level spontaneous speech, 47 language tags | WER | CC-BY-4.0, gated (auto) | ARTPARK at IISc | [P] [dataset](https://huggingface.co/datasets/ARTPARK-IISc/Vaani-Benchmark-V1.0) |
| IndicVoices (validation split used as test) | Natural, extempore and conversational speech, 22 languages | WER | CC-BY-4.0, gated (auto) | AI4Bharat | [P] [dataset](https://huggingface.co/datasets/ai4bharat/IndicVoices) |
| Svarah | Indian-accented English, 9.6 h, 117 speakers | WER | Licence field empty [U] | AI4Bharat | [dataset](https://huggingface.co/datasets/ai4bharat/Svarah) |
| Lahaja | Hindi across accents: 12.5 h read and extempore, 132 speakers, 83 districts | WER | MIT | AI4Bharat | [P] licence, [dataset](https://huggingface.co/datasets/ai4bharat/Lahaja) |
| MUCS 2021 | Hindi–English and Bengali–English code-switched speech | WER | Not recorded | Used by NVIDIA and ARTPARK | [P] [NVIDIA card](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B) |
| CoSHE-500 | Conversational Hindi–English code-switching, 500 clips | WER, script-safe normaliser | CC-BY-NC-4.0 | Trelis | [P] [dataset](https://huggingface.co/datasets/Trelis/CoSHE-500) |
| DAIS-2 | Conversational multilingual speech including Hindi | WER | Custom data-use licence, manually gated | David AI | [P] [dataset](https://huggingface.co/datasets/davidai-labs/DAI-ASR-I18N) |
| FLEURS-RO | FLEURS with punctuation and written numerals in the references | WER_SCRIBE | Comparable only within Koyal's cards | Adalat AI | [P] [Koyal card](https://huggingface.co/adalat-ai/koyal-indic-600m-1.0) |
| IndicTelephony-Bench | 25,393 utterances, 30.18 h, 9 languages, a live phone line at 8 kHz, 70.4% code-mixed | WER | Open dataset, CC BY 4.0 | ConvoZen, whose own model tops it | [ConvoZen](https://convozen.ai/research/api/articles/indictelephony-bench/raw) |
| SquadStack Conversational Streaming ASR Benchmark | 863 real telesales calls, 5.53 h of customer speech, 8 kHz, Hindi–English code-mixed | Semantic WER, raw WER, final-transcript latency | Gated, test-only | SquadStack, whose own models are in the table | [SquadStack](https://huggingface.co/datasets/Squadstack/conversational-streaming-asr-benchmark) |

**Voice of India, OIWER % per language, as printed on Bodhan's model cards.** Run by AI4Bharat, which co-created both the benchmark and Indic-Transcribe; card read 25 Dec 2026 [P] ([Core card](https://huggingface.co/bodhan-ai/indic-transcribe-core)). The comparison is with Saaras V3, not the current V4.

| Model | Avg | as | bho | bn | gu | hi | hne | kn | mai | ml | mr | or | pa | ta | te | ur |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Indic-Transcribe Core (open) | 8.7 | 8.2 | 13.3 | 4.3 | 9.2 | 3.5 | 13.6 | 7.4 | 11.3 | 11.5 | 5.7 | 8.7 | 8.3 | 9.0 | 11.4 | 5.0 |
| Saaras V3 (Sarvam, closed) | 10.7 | 9.1 | 17.9 | 5.2 | 9.7 | 3.8 | 14.0 | 8.8 | 14.2 | 12.2 | 6.5 | 11.1 | 8.6 | 9.1 | 13.5 | 7.5 |
| Indic-Transcribe Flex (open) | 11.3 | 9.6 | 18.5 | 5.0 | 10.8 | 4.1 | 13.6 | 9.7 | 15.1 | 13.7 | 6.6 | 10.2 | 9.5 | 10.8 | 13.1 | 5.6 |
| IndicConformer (open) | 17.8 | 13.1 | 30.3 | 9.5 | 16.3 | 6.5 | 24.5 | 16.3 | 16.3 | 28.2 | 11.6 | 13.1 | 19.1 | 16.2 | 20.0 | 8.0 |
| Gemini 3 Pro (closed) | 21.1 | 23.7 | 24.1 | 10.3 | 18.1 | 9.3 | 19.6 | 20.1 | 27.2 | 21.0 | 14.0 | 25.7 | 19.3 | 15.5 | 24.6 | 10.6 |
| Gemini 3 Flash (closed) | 23.1 | 25.0 | 20.2 | 11.1 | 20.3 | 7.1 | 21.7 | 18.5 | 28.0 | 30.1 | 14.2 | 23.3 | 23.2 | 17.3 | 25.5 | 11.0 |
| Gemma E4B (open) | 36.1 | 45.0 | 27.0 | 19.6 | 27.3 | 9.1 | 24.0 | 31.0 | 36.7 | 44.4 | 24.4 | 44.4 | 23.4 | 37.9 | 41.6 | 14.2 |
| OmniASR LLM 7B (open) | 44.5 | 23.9 | 26.3 | 20.9 | 32.0 | 9.6 | 20.7 | 35.0 | 44.6 | 48.8 | 24.5 | 72.3 | 31.7 | 40.6 | 48.7 | 14.8 |
| OmniASR CTC 7B (open) | 62.5 | 33.3 | 39.2 | 43.5 | 62.5 | 20.7 | 33.4 | 50.0 | 51.6 | 61.3 | 33.6 | 90.2 | 80.7 | 58.3 | 62.1 | 89.3 |

Codes: as Assamese, bho Bhojpuri, bn Bengali, gu Gujarati, hi Hindi, hne Chhattisgarhi, kn Kannada, mai Maithili, ml Malayalam, mr Marathi, or Odia, pa Punjabi, ta Tamil, te Telugu, ur Urdu. The "Avg" column is as printed. It equals the simple mean of the 15 language columns only for Core (8.69); for the other rows the printed average is higher (Saaras V3: 10.1 by simple mean, 10.7 printed), so the card's averaging basis is not established. Core leads on either basis.

**voiceofindia.ai live leaderboard, OI-WER %, 21,020 samples, 30 models.** Run by AI4Bharat and IIT Madras with Josh Talks; page fetched 25 Dec 2026 [P]. The figures are Hindi only: they match the site's Hindi ranking file ([voiceofindia.ai](https://voiceofindia.ai/); [ranking file](https://voiceofindia.ai/data/hindi_oiwer_ranking.csv)). SraVaani is version 1.0, because its public-set scores (11.00% OI-WER, 5.36% character-level) match the row Voice Arena names "SraVaani 1.0" ([Voice Arena](https://voicearena.com/stt-leaderboard/hindi)).

| Class | Model | OI-WER % | Rank of 30 |
|---|---|---|---|
| Open | Indic-Transcribe Core | 2.40 | 1 |
| Open | Indic-Transcribe Flex | 3.03 | 5 |
| Open | SraVaani 1.0 | 5.85 | 15 |
| Open | Maya Transcribe | not listed; see the next table | – |
| Open | Nemotron 3.5 Transcribe | 6.10 | 16 |
| Open | Koyal 120M ("open weights") | 7.88 | 18 |
| Open | Qwen3-ASR | 8.96 | 21 |
| Open | Koyal Indic 600M | 12.11 | 29 |
| Open, streaming class | none listed | – | – |
| Closed | Saaras v3 | 2.82 | 3 |
| Closed | Gemini 3.5 Transcribe | 3.80 | 8 |
| Closed | ElevenLabs Scribe v2 | 4.60 | 10 |
| Closed | GPT Transcribe | 5.41 | 13 |
| Closed, streaming class (its best three) | Murf Finch-1 | 3.56 | 6 |
| Closed, streaming class (its best three) | Gemini 3.5 Transcribe Live | 3.99 | 9 |
| Closed, streaming class (its best three) | Amazon Transcribe Streaming | 5.35 | 12 |
| Closed, streaming by product name | Deepgram Nova 3 Streaming | 9.47 | 23 |
| Closed, streaming by product name | ElevenLabs Scribe v2 Realtime | 23.22 | 30 |

The site's streaming class is recorded here only through its three best entries; the class of the other closed rows is read from their product names.

**The same Hindi clips under the site's other scoring, OI-WER %.** The site also serves a file with results by clip type, and it is the only one that includes Maya Transcribe [P] ([slice file](https://voiceofindia.ai/data/wer_by_slice.csv)). Every model found in both files scores lower in the ranking above, so the two are different scoring versions. **The 5.85% for Maya Transcribe here and the 5.85% for SraVaani above are a coincidence and must not be compared.** Within this table, Maya leads SraVaani by 1.5 points.

| Model | Licence class | All 21,020 clips | Clean | Noisy | Short clips |
|---|---|---|---|---|---|
| Indic-Transcribe Core | Custom | 3.39 | 2.67 | 4.90 | 6.46 |
| Saaras v3 | Closed | 3.69 | 2.88 | 5.36 | 7.46 |
| Indic-Transcribe Flex | Custom | 4.01 | 3.03 | 6.52 | 6.94 |
| **Maya Transcribe** | Strictly open | **5.85** | 4.72 | 8.15 | 9.92 |
| IndicConformer | Strictly open | 5.89 | 4.60 | 8.39 | 11.50 |
| Nemotron 3.5 Transcribe | Custom | 6.59 | 4.99 | 10.08 | 14.73 |
| SraVaani 1.0 | Strictly open | 7.36 | 5.73 | 10.78 | 16.26 |
| Qwen3-ASR | Strictly open | 10.51 | 9.01 | 13.25 | 18.18 |
| Nemotron 3.5 Streaming | Custom | 11.37 | 9.21 | 15.62 | 21.17 |

The benchmark's owners ran every row. That is independent of Maya Research, but AI4Bharat also co-created Indic-Transcribe. The file does not define "short" or give its scoring date.

**Voice Arena, live Hindi board, private-set OI-WER %, open weights only.** Independent; 42 systems; read 25 Dec 2026 [P] ([Voice Arena](https://voicearena.com/stt-leaderboard/hindi)). Maya Transcribe is not listed.

| Rank | Model | OI-WER % |
|---|---|---|
| 1 | Indic-Transcribe Core | 2.38 |
| 5 | Indic-Transcribe Flex | 3.00 |
| 17 | TheWhisper large-v3-turbo | 5.59 |
| 19 | SraVaani 1.0 | 5.74 |
| 20 | Nemotron 3.5 Transcribe | 5.97 |
| 21 | SraVaani 1.5 | 6.15 |
| 25 | Koyal 120M | 7.87 |
| 29 | Qwen3-ASR | 8.84 |
| 40 | Koyal Indic 600M | 12.09 |
| 41 | Trelis streaming-transcription-1 (streaming) | 12.25 |

**Maya Transcribe's own evaluation, WER %.** Maya-run on 12,923 clips; half of each set also helped choose the checkpoint, and the scorer is not released [P] ([card](https://huggingface.co/maya-research/maya-transcribe)).

| Test set | Maya Transcribe | Indic-Transcribe Core | Indic-Transcribe Flex | Saaras v3 |
|---|---|---|---|---|
| Kathbath | 9.36 | 10.38 | 10.74 | 9.61 |
| Kathbath, noisy | 10.01 | 10.95 | 11.25 | 10.48 |
| FLEURS | 10.72 | 10.10 | 10.35 | 10.01 |
| Lahaja, accents | 11.50 | 10.26 | 10.49 | 13.94 |
| Hindi–English code-mix | 16.97 | 43.03 (writes English in Devanagari) | 17.05 | 20.69 |
| Gram Vaani, phone speech | 19.94 | 18.48 | 18.82 | 22.95 |
| Average of 8 sets | 12.47 | 15.47 | 12.57 | 13.68 |

The card itself says the 0.10-point lead over Flex should not be treated as statistically significant.

**Hugging Face Open ASR Leaderboard, Hindi column (Voice Arena "Monsoon" public test), OIWER %.** The harness is independent, but the figures below come from mirrors, vendor blogs and snapshots dated from 2 Oct 2026 onward, so they are [S] unless marked.

| Model | Hindi OIWER % | Snapshot or source |
|---|---|---|
| TheWhisper (0.8B, open, CC-BY-4.0) | 8.96 | [TheStage blog, 3 Dec 2026](https://app.thestage.ai/blog/TheWhisper:-%231-Open-Multilingual-Model-Open-ASR-Leaderboard?id=30), a vendor blog quoting the leaderboard |
| Nemotron 3.5 Transcribe (open, offline) | 9.15 on the card [P]; 9.3–9.6 in later snapshots | [NVIDIA card](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B); [llminfo mirror](https://llminfo.org/benchmarks/open-asr-wer-hindi-voice-arena-monsoon) |
| SraVaani-1.0 (open, offline) | 11.38 | [paperswithcode mirror](https://paperswithcode.co/benchmark/open-asr-leaderboard-hindi) |
| Qwen3-ASR-1.7B (open) | 12.25–12.74 | [NVIDIA technical report, Table 9](https://research.nvidia.com/labs/nemotron/files/NVIDIA-Nemotron-3.5-Transcribe-Technical-Report.pdf); TheStage blog |
| **Nemotron 3.5 ASR Streaming 0.6B (open, streaming)** | **13.8–14.18** | llminfo and paperswithcode mirrors |
| Rumble-2-Flash (open) | 14.11 | [Reson8 card](https://huggingface.co/Reson8/Rumble-2-Flash) [P] |
| Gemma 4 E4B-it (open) | 14.1–14.31 | llminfo and paperswithcode mirrors |
| omniASR-LLM-7B v2 (open) | 14.80 | TheStage blog; paperswithcode mirror |
| Voxtral Mini 3B / Small 24B (open) | 22.9 / 23.2 | llminfo mirror; NVIDIA technical report |
| **Voxtral Mini 4B Realtime (open, streaming)** | **24.7** | llminfo mirror |
| Whisper large-v3 (open) | 28.17 (2 Oct 2026 snapshot) / 28.2 / 29.86 | NVIDIA technical report; llminfo mirror; TheStage blog |
| Whisper large-v3-turbo (open) | 40.8 / 41.55 | llminfo mirror; [TheStage GitHub](https://github.com/TheStageAI/TheWhisper/blob/main/benchmark/README.md) |
| Closed reference points | AssemblyAI STT 3.7: 6.4; GPT Transcribe: 8.3; ElevenLabs Scribe v2: 8.4–8.45; Gemini Transcribe 1: 8.5 | llminfo mirror; NVIDIA technical report |

**Conversational Hindi, streaming models at 1,120 ms look-ahead.** Zencastr-run; card last modified 18 Dec 2026 [P] ([Zencastr card](https://huggingface.co/zencastr/nemotron-3.5-asr-streaming-0.6b-hindi)). The card calls the fine-tune "the most accurate open-weight streaming model for conversational Hindi among those we compared".

| Model | Voice Arena OI-WER % | IndicVoices WER % | Zencastr internal WER % | DAIS-2 WER % | Vaani WER % |
|---|---|---|---|---|---|
| Nemotron 3.5 ASR Streaming, base | 12.44 | 27.2 | 16.1 | 16.6 | 20.2 |
| Nemotron 3.5 ASR Streaming, Zencastr fine-tune | 7.42 | 20.3 | 13.1 | 11.4 | 18.6 |

**Average WER % over common public test sets, by language.** ARTPARK-run; card created 9 Dec 2026 [P] ([SraVaani-1.5 card](https://huggingface.co/ARTPARK-IISc/SraVaani-1.5)). This is the only public-set table that includes Indic-Transcribe Core; Bodhan publishes no public-set figures of its own.

| Language | SraVaani 1.5 (open) | SraVaani 1.0 (open) | Indic-Transcribe Core (open) | Saaras v4 (closed) | Gemini 3.5 Transcribe (closed) |
|---|---|---|---|---|---|
| Assamese | 13.70 | 15.58 | 14.93 | 15.75 | 20.90 |
| Bengali | 14.49 | 17.66 | 16.06 | 17.74 | 17.09 |
| English (Indian) | 14.66 | 27.17 | 9.96 | 5.46 | 4.92 |
| Gujarati | 16.84 | 17.02 | 14.51 | 14.60 | 16.28 |
| Hindi | 11.73 | 13.57 | 12.18 | 10.19 | 12.14 |
| Kannada | 19.42 | 21.15 | 22.29 | 20.61 | 24.12 |
| Konkani | 25.84 | 35.29 | 42.79 | 42.11 | – |
| Maithili | 18.55 | 19.67 | 46.25 | 39.46 | – |
| Malayalam | 23.84 | 23.66 | 23.62 | 24.41 | 26.40 |
| Manipuri | 14.08 | 16.14 | 14.52 | 16.14 | – |
| Marathi | 16.04 | 16.68 | 16.97 | 15.16 | 17.38 |
| Nepali | 24.55 | 28.25 | 19.62 | 21.05 | 21.47 |
| Odia | 22.33 | 23.53 | 22.61 | 20.40 | 28.74 |
| Punjabi | 15.23 | 15.67 | 11.70 | 9.87 | 12.14 |
| Sanskrit | 35.47 | 36.40 | 38.43 | 33.68 | – |
| Santali | 27.99 | 27.49 | 25.10 | 26.88 | – |
| Tamil | 22.22 | 24.68 | 25.72 | 24.48 | 23.25 |
| Telugu | 22.22 | 21.96 | 22.16 | 21.22 | 22.73 |
| Urdu | 44.24 | – | 14.44 | 24.71 | 13.02 |

Counting rows in this table, the best open model beats the best closed one in 11 of 19 languages, with the widest open leads in Maithili and Konkani and the widest closed lead in Indian English (4.92% against 9.96%). Indian English is the weak leg of every open model here, which matters for Hinglish callers.

**SraVaani 1.5, WER % per test set (offline).** ARTPARK-run [P] ([SraVaani-1.5 card](https://huggingface.co/ARTPARK-IISc/SraVaani-1.5)).

| Language | Avg | CommonVoice | FLEURS | GramVaani | IndicTTS | Kathbath | MUCS | RESPIN | Svarah | Vaani |
|---|---|---|---|---|---|---|---|---|---|---|
| Hindi | 11.73 | 11.95 | 9.61 | 23.88 | 7.78 | 8.92 | 11.07 | 8.61 | – | 12.01 |
| Bengali | 14.49 | 13.98 | 14.51 | – | 16.03 | 12.86 | – | 19.64 | – | 9.91 |
| Marathi | 16.04 | 15.72 | 16.41 | – | 13.65 | 15.43 | 26.19 | 15.15 | – | 9.74 |
| Tamil | 22.22 | 24.78 | 25.71 | – | 20.77 | 22.64 | 22.70 | – | – | 16.74 |
| Telugu | 22.22 | – | 22.81 | – | 22.60 | 22.43 | 25.53 | 26.46 | – | 13.50 |
| Gujarati | 16.84 | – | 17.58 | – | 20.53 | 15.56 | 23.80 | – | – | 6.74 |
| Kannada | 19.42 | – | 16.31 | – | 17.13 | 16.59 | – | 27.38 | – | 19.67 |
| Malayalam | 23.84 | 32.51 | 19.70 | – | 20.82 | 32.73 | – | – | – | 13.46 |
| Punjabi | 15.23 | 27.78 | 14.09 | – | – | 13.36 | – | – | – | 5.68 |
| Odia | 22.33 | 28.54 | 18.38 | – | 12.57 | 20.31 | 26.00 | – | – | 28.20 |
| Assamese | 13.70 | 17.02 | 17.45 | – | – | – | – | – | – | 6.62 |
| Urdu (script-restricted decoding) | 44.24 | 53.57 | 44.96 | – | – | 29.07 | – | – | – | 49.37 |
| English (Indian) | 14.66 | – | – | – | – | – | – | – | 22.67 | 6.64 |
| Nepali | 24.88 | 39.50 | 25.53 | – | – | – | – | – | – | 9.61 |
| Maithili | 18.55 | – | – | – | – | – | – | 17.88 | – | 19.22 |

Single-set results on the same card: Kashmiri 39.12 (Vaani), Konkani 25.84, Manipuri 14.08, Santali 27.99, Sanskrit 35.47 (Kathbath). Tamil, Telugu, Malayalam, Kannada and Odia run 1.7–2.0× Hindi's error rate for this model, and the notes put the gap at 1.5–2.5× for every open model on public sets.

**IndicWhisper on the Vistaar suite, WER %.** AI4Bharat-run, 2023 [P] ([Vistaar README](https://github.com/AI4Bharat/vistaar)).

| Benchmark | bn | gu | hi | kn | ml | mr | or | pa | sa | ta | te | ur | avg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Kathbath | 16.6 | 17.8 | 10.3 | 19.3 | 34.8 | 19.9 | 24.7 | 16.9 | 45.6 | 24.2 | 25.0 | 11.9 | 22.3 |
| Kathbath-Hard | 19.4 | 20.6 | 12.0 | 22.2 | 38.4 | 22.1 | 29.1 | 19.7 | 50.5 | 27.5 | 27.8 | 14.7 | 25.3 |
| CommonVoice | 24.7 | – | 11.4 | – | 44.5 | 22.8 | 35.2 | 22.4 | – | 29.2 | – | 31.7 | 27.8 |
| FLEURS | 20.9 | 23.5 | 15.0 | 18.6 | 22.6 | 20.5 | 32.9 | 23.1 | – | 25.2 | 25.4 | 19.2 | 22.5 |
| IndicTTS | 18.8 | 19.1 | 7.6 | 13.2 | 21.4 | 11.4 | 15.0 | – | – | 17.2 | 33.8 | – | 17.5 |
| MUCS | – | 33.2 | 12.0 | – | – | 12.8 | 27.5 | – | – | 28.3 | 32.1 | – | 24.3 |
| Gramvaani | – | – | 26.8 | – | – | – | – | – | – | – | – | – | 26.8 |
| Average | 20.1 | 22.8 | 13.6 | 18.3 | 32.3 | 18.2 | 27.4 | 20.5 | 48.0 | 25.3 | 28.8 | 19.4 | 24.6 |

The same README's Hindi comparison of 2023 systems gives IndicWhisper 13.6 on average, against IndicWav2Vec 21.0, Azure STT 20.0, Google STT 23.9 and NVIDIA's conformer-medium and -large at 19.4 and 18.6. Its two tables disagree on which of 11.4 and 15.0 is Hindi FLEURS and which is Hindi CommonVoice; the table above shows one of the two readings.

**Other single-model results.** Each row names its runner; rows are not comparable with one another.

| Model | Result | Run by | Verif., source |
|---|---|---|---|
| IndicConformer 600M | Vaani Benchmark V1.0 Hindi WER 13.2 (Hugging Face evaluation widget); Voice of India Hindi OIWER 6.5, average 17.8 (Bodhan card). Its own card and README publish no WER | Hugging Face widget; AI4Bharat | [P] [card](https://huggingface.co/ai4bharat/indic-conformer-600m-multilingual) |
| Nemotron 3.5 ASR Streaming 0.6B | FLEURS Hindi WER 8.13 / 7.97 / 7.41 / 7.05 / 6.81 at 80 / 160 / 320 / 560 / 1,120 ms with the language given; 11.47 / 10.83 / 9.88 / 9.26 / 8.23 with automatic detection. The 19-locale average with language ID runs from 10.38 to 8.84. NVIDIA notes its normalisation is imperfect and can inflate error rates | NVIDIA | [P] [card](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b) |
| Nemotron 3.5 Transcribe | FLEURS-family Hindi WER 7.47; Monsoon Hindi OIWER 9.15 (leaderboard) and 9.40 (the card's code-switch table); MUCS 2021 Hindi–English 19.28 and Bengali–English 35.46; Hindi language-ID accuracy 94.02% | NVIDIA | [P] [card](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B) |
| ARTPARK whisper-large-v3-vaani-hindi | Hindi WER: RESPIN 7.36, Kathbath 8.85, FLEURS 11.20, Kathbath-Noisy 11.80, CommonVoice 13.84, MUCS 14.60, Vaani 24.66, Gramvaani 25.11 | ARTPARK | [P] [card](https://huggingface.co/ARTPARK-IISc/whisper-large-v3-vaani-hindi) |
| Voxtral Mini 4B Realtime | FLEURS Hindi WER 12.88 at 480 ms delay, against 10.33 for the offline Voxtral Mini Transcribe 2.0 | Mistral | [P] [card](https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602) |
| Koyal | WER_SCRIBE on FLEURS-RO: Hindi 120M 9.03; Indic 600M offline 12.33 Hindi, 12.75 Kannada, 18.58 Malayalam, 20.65 Telugu [P]. Monolingual Kannada, Malayalam, Telugu 120M: 11.30, 14.74, 17.81 [S] | Adalat AI; the last three from a news report | [Hindi card](https://huggingface.co/adalat-ai/koyal-hi-120m-1.0), [600M card](https://huggingface.co/adalat-ai/koyal-indic-600m-1.0), [AIM](https://analyticsindiamag.com/ai-news/non-profit-adalat-ai-releases-open-indic-asr-models-for-document-ready-transcription) |
| TinyASR (30.4 MiB Hindi model) | FLEURS Hindi WER 10.4, CER 3.9 | Telegram; table columns partly read | [P] [card](https://huggingface.co/TelegramMessenger/TinyASR) |
| IndicConformer, SraVaani and three commercial APIs on IndicVoices Hindi | WER: IndicConformer 14.40, SraVaani 14.50, Sarvam saaras:v4 14.68, Soniox stt-async-v5 19.42, Deepgram nova-3 25.60 | Sthanika, a third party whose stake is not established | [Sthanika](https://sthanika.ai/research/what-it-actually-said) |
| IndicConformer, Shrutam-2, Whisper large-v3 on Vaani Hindi | WER 13.2, 17.4, 26.8 | Bolcho, a third-party vendor blog, Dec 2026 | [S] [Bolcho](https://bolcho.pro/blog/on-prem-speech-to-text-tts-indian-languages) |
| Pravega Streaming ASR v1 | Streamed FLEURS WER: Hindi 21.1, Urdu 24.2, Bengali 25.6, Punjabi 26.0, Gujarati 26.4, Odia 29.6, Kannada 29.8, Assamese 29.9, Malayalam 30.1, Marathi 30.5, Telugu 33.7, Tamil 37.5. Indian English on Svarah 51.0. Strict scoring without normalisation | DheeYantra | [P] [results](https://huggingface.co/dheeyantra/pravega-streaming-asr-v1/raw/main/benchmark/RESULTS.md) |
| Hima-ASR against Core, Flex, Saaras v3 | Average WER: Telugu 13.4, 14.6, 15.0, 15.5; Tamil 17.4, 19.8, 20.9, 20.5; Kannada 11.1, 13.0, 13.5, 11.7; Malayalam 15.0, 16.5, 16.8, 16.7; Hindi 14.2, 13.1, 13.2, 16.6 | Hima's maker | [P] [card](https://huggingface.co/Prahaladha/hima-asr) |
| Trelis streaming-transcription-1 against Nemotron 3.5 Streaming | Code-switched WER on 233 clips: 20.73 against 34.21. Hindi OI-WER on 753 clips: 15.87 against 13.17 | Trelis | [P] [card](https://huggingface.co/Trelis/streaming-transcription-1) |
| Tamil ASR Qwen3 against IndicConformer | FLEURS Tamil WER 25.27 against 25.49 | Lemura Labs | [P] [card](https://huggingface.co/lemuralabs/tamil-asr-qwen3) |

**Accent and Indian-English sets.** The first two rows come from AI4Bharat papers that the notes class as independent; the third is ARTPARK-run.

| Set | Result (WER %) | Source |
|---|---|---|
| Lahaja, Hindi accents | Meta MMS 34.4; Whisper v3 32.4; Azure 28.6; Google Chirp 22.3; best IndicASR model 14.3 | [Lahaja paper](https://arxiv.org/html/2408.11440) |
| Svarah, Indian English against LibriSpeech | Whisper-large 7.2 against 2.7; Wav2Vec2-large 24.9 against 1.8; Conformer-large 14.6 against 2.1; Azure (India) 21.3; Google (India) 20.7 | [Svarah repository](https://github.com/AI4Bharat/Svarah?tab=readme-ov-file) |
| Svarah, 2026 models | SraVaani 1.5: 22.67 on Svarah. ARTPARK-run averages over Svarah and Vaani English: Gemini 3.5 Transcribe 4.92, Saaras v4 5.46, Indic-Transcribe Core 9.96, SraVaani 1.5 14.66, SraVaani 1.0 27.17 | [P] [SraVaani-1.5 card](https://huggingface.co/ARTPARK-IISc/SraVaani-1.5) |

**Conflicts and inconsistencies.** Differences between sources, with what is known about each.

| Item | Values | Status |
|---|---|---|
| Indic-Transcribe Core, headline OIWER | 3.5 Hindi on Bodhan's card; 2.40 on voiceofindia.ai | Both are Hindi on the same benchmark. The site publishes two scoring versions, and its slice file gives 3.39, close to the card |
| Maya Transcribe and SraVaani, both 5.85% | Maya in the slice file; SraVaani 1.0 in the ranking file | Coincidence across two scoring versions. On the slice file SraVaani 1.0 scores 7.36% |
| Maya Transcribe on Gram Vaani | 19.94 on its card; 41.43 on the VoxEcho card | Different harnesses. VoxEcho does not state whether it sent the style prompt |
| SraVaani 1.5 against Core | ARTPARK's public sets: SraVaani 1.5 ahead in Hindi (11.73 against 12.18). AI4Bharat's telephonic leaderboard: Core ahead (2.40 against 5.85 for SraVaani 1.0) | Each maker wins its own benchmark |
| Nemotron 3.5 Transcribe, Monsoon Hindi | 9.15 (leaderboard, card); 9.40 (card's code-switch table); 9.27 / 9.67 / 10.13 for BF16 / FP8 / NVFP4 (technical report); 9.3–9.6 (later snapshots [S]) | Varies with precision and snapshot |
| Nemotron 3.5 ASR Streaming, Monsoon Hindi | 12.44 (Zencastr's run at 1,120 ms); 13.8–14.18 (leaderboard mirrors [S]) | Different runs |
| Whisper on Monsoon Hindi | large-v3: 28.17 / 28.2 / 29.86; turbo: 40.8 / 41.55 | Snapshot drift |
| Vistaar README, Hindi | 11.4 and 15.0 swap between FLEURS and CommonVoice across two tables | Unresolved in the primary source |
| Deepgram and Marathi | Gnani's comparison marks Deepgram "Not supported" for Marathi; Deepgram's own Nova-3 list includes Marathi | Gnani's label conflicts with the provider's docs |
| Sarvam in vendor tests | Top or near top in ConvoZen, Sthanika and Voice of India; last of five in 60dB's Hindi test (22.16%) | 60dB is an outlier; model versions unnamed |
| Voice of India paper, Odia 89.8% | Attributed to Deepgram Nova-3 in one note and to OmniASR in another | Not resolved; Bodhan's card shows OmniASR CTC 7B at 90.2 on Odia |
| Svarah, Whisper-large | 7.2 in the Svarah repository table; 11.2 on "everyday-use utterances" in another note [S] | Probably different subsets; not reconciled |
| SraVaani 1.5, Nepali | 24.55 in the cross-model table; 24.88 as the per-set average | Same card, two tables; not reconciled |
| SraVaani 1.0, Hindi | 13.57 in the SraVaani-1.5 card's cross-model table; 14.0 on the SraVaani-1.0-live card | Two cards; the live card scores against code-switched references |
| Voice of India "Avg" column | Printed averages exceed the simple mean of the 15 columns for every row except Core | Averaging basis not established |

### Streaming: 0–1,120 ms of look-ahead, 240–2,400 streams per GPU for Nemotron, unmeasured for the rest

Look-ahead is the future audio a streaming model waits for before it commits a word; less look-ahead means earlier words and more errors. Only Nemotron publishes concurrency. SraVaani-live's numbers were measured one stream at a time, so its multi-stream batching has to be engineered and measured in-house.

| Model (licence class) | Partial transcripts | Look-ahead or chunk | Latency evidence | Accuracy at those settings | Concurrency, hardware | Verif., source |
|---|---|---|---|---|---|---|
| Nemotron 3.5 ASR Streaming 0.6B (custom) | Yes; each frame processed once, tokens emitted per chunk | 80, 160, 320, 560, 1,120 ms | Not measured on this model. ARTPARK measured its English sibling (next table) | FLEURS Hindi 8.13% at 80 ms to 6.81% at 1,120 ms; automatic language detection adds 1.4–3.3 points; conversational Hindi 12.44–14.18% OIWER | One H100: about 240 streams at 80 ms and 2,400 at 1,120 ms, against 14 and 400 for the buffered Parakeet RNNT 1.1B. The NIM's largest profile "supports up to 4096 concurrent pipeline streams" on a 48 GB-class GPU | [P] [card](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b), [NIM docs](https://docs.nvidia.com/nim/speech/26.10.0/asr/deploy-asr-models/nemotron-asr-streaming.html) |
| Zencastr Hindi fine-tune (custom) | Yes, same mechanism | Same | Not published | 7.42% OI-WER at 1,120 ms; at 80 ms it still beats the base model at 1,120 ms on every Zencastr test set | Not stated | [P] [card](https://huggingface.co/zencastr/nemotron-3.5-asr-streaming-0.6b-hindi) |
| SraVaani-1.0-live (strict) | Yes; a partial after every chunk, and a push interface for live audio | 0, 80, 480, 1,040 ms; 480 ms "recommended for low latency" | Median word-emission delay 250–650 ms (next table) | Hindi 19.2 / 18.3 / 16.8 / 15.6% at 0 / 80 / 480 / 1,040 ms; 16-language average 31.0 / 30.0 / 28.2 / 26.7% | None published; measured at batch size 1 | [P] [card](https://huggingface.co/ARTPARK-IISc/SraVaani-1.0-live) |
| SraVaani-0.5-live (strict) | Yes; CTC with state carried across chunks | Same four | Not published | Hindi 22.1 / 21.3 / 19.3 / 18.0%; from 0 to 1,040 ms: Bengali 27.1 to 23.2, Tamil 35.1 to 32.0, Telugu 34.6 to 30.3, Marathi 28.4 to 24.0 | "real-time-safe on CPU, >60× faster than real-time on a single GPU"; no figures | [P] [card](https://huggingface.co/ARTPARK-IISc/SraVaani-0.5-live) |
| Pravega Streaming ASR v1 (strict) | Yes | 320 ms chunks | About 55 ms of compute per chunk on an RTX 4090 | FLEURS Hindi 21.1%, Urdu 24.2%, Tamil 37.5% | Not published | [P] [card](https://huggingface.co/dheeyantra/pravega-streaming-asr-v1) |
| Trelis streaming-transcription-1 (strict) | Yes | 480 ms chunks | Not published for self-hosting | Voice Arena Hindi 12.25% OI-WER | Not published | [P] [card](https://huggingface.co/Trelis/streaming-transcription-1) |
| Koyal Indic 600M (custom) | Dual mode | 0, 240, 480, 1,040 ms | Not published | Published streaming numbers are simulated; offline WER_SCRIBE 12.33–20.65 by language | Not published | [P] [card](https://huggingface.co/adalat-ai/koyal-indic-600m-1.0) |
| Voxtral Mini 4B Realtime (strict) | Yes | Configurable delay; 480 ms recommended | "<500 ms" at the recommended setting | FLEURS Hindi 12.88% at 480 ms; conversational Hindi 24.7% OIWER [S] | One GPU of 16 GB or more; must sustain more than 12.5 tokens per second | [P] [card](https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602) |
| Qwen3-ASR (strict) | Only through vLLM; no batching or timestamps while streaming | Not stated | No Hindi latency on the card | No streaming-mode Hindi figure; 12.25–12.74% OIWER for the 1.7B model on the leaderboard [S] | The 0.6B model "reaches 2000 times throughput at a concurrency of 128" | [P] [card](https://huggingface.co/Qwen/Qwen3-ASR-1.7B) |
| TinyASR (copyleft) | Yes, on-device, with a second pass | Not stated | Not stated | FLEURS Hindi WER 10.4% | On-device, 30–38 MiB | [P] [card](https://huggingface.co/TelegramMessenger/TinyASR) |
| Indic-Transcribe Core and Flex (custom) | No. Bodhan's server offers buffered streaming: committed text is append-only, provisional text is re-decoded every 2.0 s | Not applicable | Time to first text capped by a 5 s maximum segment; about 4.0 s at the 95th percentile with 32 sessions per GPU; the 0.5 s endpoint silence is "not tuned on real conversational audio" | Streaming-path WER "not measured" | 32 concurrent real-time streams per H100; 4–8 CPU cores needed per GPU | [P] [serving.md](https://github.com/Bodhan-AI/bodhan_genai/blob/main/docs/asr/serving.md), [configs.md](https://github.com/Bodhan-AI/bodhan_genai/blob/main/docs/asr/configs.md) |
| Maya Transcribe, SraVaani 1.5, IndicConformer, Nemotron 3.5 Transcribe, all Whisper fine-tunes | No useful partials from Maya Transcribe: vLLM's realtime route works in 5 s segments. Whisper can only be re-decoded by a wrapper to imitate streaming | – | – | – | – | [P] respective cards |

**Word-emission delay by look-ahead, median / 90th percentile in ms.** ARTPARK-run on English test sets, excluding compute time [P] ([SraVaani-1.0-live card](https://huggingface.co/ARTPARK-IISc/SraVaani-1.0-live)). The Nemotron column is the English-only sibling `nemotron-speech-streaming-en-0.6b`, measured by a competitor; the multilingual model itself was not measured.

| Look-ahead | SraVaani-1.0-live | Nemotron English sibling |
|---|---|---|
| 0 ms | 250 / 410 | 450 / 810 |
| 80 ms | 330 / 490 | 450 / 810 |
| 480 ms | 410 / 730 | 610 / 1,010 |
| 1,040 ms | 650 / 1,090 | 810 / 1,410 |

**Nemotron 3.5 ASR Streaming 0.6B, FLEURS Hindi WER % by chunk size.** NVIDIA-run on read speech [P] ([card](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b)).

| Mode | 80 ms | 160 ms | 320 ms | 560 ms | 1,120 ms |
|---|---|---|---|---|---|
| Language given (hi-IN) | 8.13 | 7.97 | 7.41 | 7.05 | 6.81 |
| Automatic detection | 11.47 | 10.83 | 9.88 | 9.26 | 8.23 |

Shrinking the chunk from 1,120 ms to 80 ms costs Nemotron 1.3 points with the language given. That is read speech: on conversational Hindi the same model scores 12.44–14.18% OIWER, so the table shows the shape of the trade-off, not the accuracy to expect on calls.

**SraVaani-1.0-live, WER % by look-ahead and language.** ARTPARK-run; code-switched references; batch size 1; averaged over Vaani, RESPIN, FLEURS, IndicTTS, CommonVoice, GramVaani, Kathbath, MUCS and Svarah [P] ([card](https://huggingface.co/ARTPARK-IISc/SraVaani-1.0-live)).

| Language | Offline mode | 1,040 ms | 480 ms | 80 ms | 0 ms | SraVaani-1.0 offline model |
|---|---|---|---|---|---|---|
| Hindi | 13.1 | 15.6 | 16.8 | 18.3 | 19.2 | 14.0 |
| Bengali | 17.9 | 19.6 | 20.1 | 21.9 | 22.9 | 20.7 |
| Marathi | 18.8 | 22.5 | 23.9 | 26.0 | 27.4 | 17.3 |
| Tamil | 26.9 | 30.1 | 30.9 | 32.0 | 33.1 | 26.2 |
| Telugu | 26.2 | 28.6 | 29.6 | 31.0 | 31.7 | 25.1 |
| Gujarati | 19.5 | 26.4 | 27.8 | 30.1 | 31.3 | 19.2 |
| Kannada | 21.1 | 25.1 | 26.4 | 28.9 | 29.8 | 20.7 |
| Malayalam | 31.1 | 35.4 | 37.5 | 38.5 | 40.5 | 29.6 |
| Punjabi | 18.3 | 25.4 | 29.5 | 33.4 | 34.4 | 19.6 |
| Odia | 23.2 | 32.3 | 35.2 | 38.1 | 39.6 | 22.2 |
| Assamese | 15.1 | 18.2 | 19.7 | 22.0 | 23.0 | 19.8 |
| English (Indian) | 18.4 | 21.4 | 22.0 | 23.9 | 25.8 | 30.6 |
| Nepali | 21.4 | 23.0 | 24.3 | 25.9 | 26.8 | 21.5 |
| Maithili | 18.7 | 21.0 | 21.5 | 22.1 | 22.6 | 20.2 |
| Average (16 languages) | 22.8 | 26.7 | 28.2 | 30.0 | 31.0 | 24.0 |

Moving from 1,040 ms to no look-ahead costs 1.6–9.0 points depending on the language, and Punjabi and Odia degrade most. What the caller experiences is look-ahead plus emission delay plus compute: with 80–480 ms of look-ahead, the measured median emission delays of 330–410 ms for SraVaani-live and 450–610 ms for the Nemotron sibling are the floor before end-of-turn detection adds its own wait.

**Serving and throughput where figures exist.**

| Model | Serving options | Published throughput | Verif., source |
|---|---|---|---|
| Indic-Transcribe Core, Flex | Transformers, NeMo checkpoint, Triton Python backend with dynamic batching, Bodhan's server | NeMo path: a 10-minute file in 8 s at batch 8, 24 s at batch 1; about 77× real time (one hour in 48 s) at 9.2 GiB of GPU memory. Server on one H100: 25–41× real time offline. With 2 CPUs for 8 GPUs, encoding slowed from 18 s to 437 s. Multi-replica scaling is "assumed linear… not observed" | [P] [Core card](https://huggingface.co/bodhan-ai/indic-transcribe-core), [serving.md](https://github.com/Bodhan-AI/bodhan_genai/blob/main/docs/asr/serving.md), [caveats.md](https://github.com/Bodhan-AI/bodhan_genai/blob/main/docs/asr/caveats.md) |
| Nemotron 3.5 Transcribe | vLLM or SGLang-Omni, Transformers, GGUF, NIM | One H100 80 GB, batched English: about 270–410× real time. NIM on an RTX PRO 6000 Blackwell: up to 2,238 audio-seconds per second, a 30 s clip in 0.13 s; those NIM optimisations are "not yet part of the open-source release" | [P] [card](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B) |
| Rumble-2-Flash | Transformers, vLLM | About 3,300–7,300× real time on an H200 with vLLM (leaderboard run) | [P] [card](https://huggingface.co/Reson8/Rumble-2-Flash) |
| Maya Transcribe | vLLM, Transformers | One A100 40 GB with vLLM 0.29: about 0.16 s per clip, and 76 clips per second at 32 parallel requests. Clip lengths and percentiles are not given | [P] [card](https://huggingface.co/maya-research/maya-transcribe) |
| Nemotron 3.5 ASR Streaming on a CPU | CPU runtime of the test | 2018 Intel i5-8250U laptop: final transcript 0.37 s after speech ends, about 0.7 GB of memory. Independent | [P] [Agentropic](https://www.agentropic.ai/blog/local-models) |
| Omnilingual ASR | Its own pipeline | A100, batch 1, 30 s audio, BF16: CTC-300M about 2 GiB and real-time factor 0.001; CTC-7B about 15 GiB and 0.006; LLM-7B about 17 GiB and 0.092 | [P] [card](https://huggingface.co/facebook/omniASR-LLM-7B) |
| Oriserve Whisper fine-tunes | Transformers; community CTranslate2, ONNX and GGUF conversions | "up to 8x faster" for the turbo-based model; no absolute figures | [P] [Apex card](https://huggingface.co/Oriserve/Whisper-Hindi2Hinglish-Apex) |
| SraVaani family, IndicConformer, Koyal, Voxtral Realtime (Hindi), Zencastr fine-tune | As in the catalogue | No concurrency or real-time-factor figures published | [P] respective cards |
| Community ONNX, CoreML and sherpa-onnx exports of IndicConformer, SraVaani-1.5 and Indic-Transcribe | Unofficial; quality unverified. sherpa-onnx support for multilingual Nemotron is an open feature request | – | [S] [sherpa-onnx issue 3664](https://github.com/k2-fsa/sherpa-onnx/issues/3664) |

The gap in streams per GPU between Nemotron's streaming design and Indic-Transcribe's buffered one is 7.5× at 80 ms chunks and 75× at 1,120 ms (240–2,400 against 32). That is the cost argument for a small streaming model as the live recogniser, with a heavier offline model kept for post-call transcripts.

**How each route connects to Pipecat.** Paths were confirmed in the local checkout; `STTService`, `SegmentedSTTService` and `WebsocketSTTService` are the base classes in `/home/user/pipecat/src/pipecat/services/stt_service.py`.

| Route | Pipecat class and file | Fits | Status |
|---|---|---|---|
| Riva gRPC streaming | `NvidiaSTTService`, `/home/user/pipecat/src/pipecat/services/nvidia/stt.py` ([upstream](https://github.com/pipecat-ai/pipecat/blob/main/src/pipecat/services/nvidia/stt.py)) | Nemotron 3.5 ASR Streaming on NVIDIA's hosted endpoint or a self-hosted Speech NIM or Riva server | Exists. Default model name `nemotron-asr-streaming`; interim transcripts on; Hindi is the only Indian language in its map. Whether the NIM's `type=multi` profile includes Hindi was not confirmed |
| faster-whisper, per segment | `WhisperSTTService`, `/home/user/pipecat/src/pipecat/services/whisper/stt.py` ([upstream](https://github.com/pipecat-ai/pipecat/blob/main/src/pipecat/services/whisper/stt.py)) | Whisper fine-tunes in CTranslate2 format: collabora's and Duolect's as shipped; Trelis, Oriserve, ARTPARK and vasista22 after conversion | Exists. Final transcripts only; the model is passed as a string |
| OpenAI-compatible server, per segment | `OpenAISTTService`, `/home/user/pipecat/src/pipecat/services/openai/stt.py` | Maya Transcribe on vLLM; other fine-tunes of Qwen3-ASR in the same format, such as Vaani 1.1 Native | Exists; not run against vLLM. Final transcripts only |
| Voxtral Realtime API | `MistralSTTService`, `/home/user/pipecat/src/pipecat/services/mistral/stt.py` | Mistral's hosted Voxtral Realtime | Exists. It accepts a `base_url`; use against a self-hosted vLLM server for the open checkpoint is untested |
| New streaming service | A subclass of `STTService`, or of `WebsocketSTTService` when the model sits behind a websocket server | SraVaani-1.0-live and 0.5-live, Pravega, Trelis streaming-transcription-1, the Zencastr fine-tune, Koyal 600M, Nemotron on NeMo or NeMo-Speech.cpp, Qwen3-ASR on vLLM | To be written. It pushes interim and final transcription frames and runs inference in a background task, off the frame path |
| New per-segment service | A subclass of `SegmentedSTTService` | Indic-Transcribe Core and Flex, SraVaani 1.5, IndicConformer, Koyal 120M | To be written. One final transcript per voice-activity segment |
| Hosted baseline | `SarvamSTTService` and `SarvamRealtimeSTTService`, `/home/user/pipecat/src/pipecat/services/sarvam/stt.py` | Saaras v3 and v4 | Exists; not open source |

### Code-switching and script: the output convention differs by model, and automatic language ID fails in the Hindi belt

The same Hinglish sentence can be written in Devanagari, in Latin script, or mixed, and each open model makes a different choice. The mixed form (Hindi in Devanagari, English words and digits in Latin) is usually the most useful input for the language model and matches the references of the open 8 kHz Hinglish benchmark ([SquadStack](https://huggingface.co/datasets/Squadstack/conversational-streaming-asr-benchmark)).

| Model | Code-switching, per the card | Output script | Language input | Verif., source |
|---|---|---|---|---|
| SraVaani-1.0-live | Code-switched output | English words in Latin script inside Indic text | – | [P] [card](https://huggingface.co/ARTPARK-IISc/SraVaani-1.0-live) |
| SraVaani-0.5-live | Multi-script Indic and Latin tokenizer for code-switching | Not described beyond the tokenizer | – | [P] [card](https://huggingface.co/ARTPARK-IISc/SraVaani-0.5-live) |
| SraVaani 1.5 | Code-switched output | English words in Latin script. Script-restricted decoding is offered and recommended for Urdu, which otherwise comes out in Devanagari | – | [P] [card](https://huggingface.co/ARTPARK-IISc/SraVaani-1.5) |
| Indic-Transcribe Flex | Three modes | Native script; mixed script with inverse text normalisation (`मैंने कल 5 बजे 3 files upload कीं`); romanised (`maine kal 5 baje 3 files upload kin`) | Automatic detection unreliable for Hindi-belt languages; pass the language | [P] [card](https://huggingface.co/bodhan-ai/indic-transcribe-flex) |
| Indic-Transcribe Core | Not a code-switch mode | Native script only: English words rendered in native script, numbers as words | Same | [P] [card](https://huggingface.co/bodhan-ai/indic-transcribe-core) |
| Nemotron 3.5 ASR Streaming, Zencastr fine-tune | Intra-sentence Hindi–English behaviour not described by NVIDIA; Zencastr's scoring "does not measure whether English words in code-mixed speech are written in Latin script" | Punctuation and capitalisation built in; `auto` mode appends a language tag such as `<hi-IN>` per utterance | Given or automatic | [P] [NVIDIA card](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b), [Zencastr card](https://huggingface.co/zencastr/nemotron-3.5-asr-streaming-0.6b-hindi) |
| Koyal Indic 600M | "Not trained for code-switched speech" | Native script with punctuation and formatted numerals | Must be supplied | [P] [card](https://huggingface.co/adalat-ai/koyal-indic-600m-1.0) |
| Nemotron 3.5 Transcribe | Code-switching ticked for hi, bn, mr, ta, te | Set by prompt: "Write Hindi in Devanagari and English words in the Latin alphabet" | Prompt | [P] [card](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B) |
| IndicConformer | Not described | Native script per language | Must be passed | [P] [card](https://huggingface.co/ai4bharat/indic-conformer-600m-multilingual) |
| Trelis whisper-hinglish-preview | Dedicated code-switch token | Devanagari and Latin mixed | – | [P] [card](https://huggingface.co/Trelis/whisper-hinglish-preview) |
| Maya Transcribe | Two styles, set by prompt | `style: native`: all Devanagari. `style: mixed`: English words in Latin script | Hindi only | [P] [card](https://huggingface.co/maya-research/maya-transcribe) |
| Trelis streaming-transcription-1 | Hindi–English | Romanised Hinglish mode | – | [P] [card](https://huggingface.co/Trelis/streaming-transcription-1) |
| Oriserve Hindi2Hinglish | Hindi speech in, Hinglish out | Fully romanised (Latin): easy for English-centric language models, lossy as input to Hindi speech synthesis | – | [P] [Apex card](https://huggingface.co/Oriserve/Whisper-Hindi2Hinglish-Apex) |
| Shunya zero-stt-hinglish | Hinglish | Mixed script | – | [P] [card](https://huggingface.co/shunyalabs/zero-stt-hinglish) |
| ARTPARK and vasista22 Whisper fine-tunes | None | Devanagari only | – | [P] respective cards |
| Voxtral Mini 4B Realtime, Qwen3-ASR | Not described for Hindi | Not described | – | [P] respective cards |

**Code-switch benchmarks, WER %.** Trelis-run with a script-safe normaliser; the two closed systems are reference points [P] ([Trelis card](https://huggingface.co/Trelis/whisper-hinglish-preview)).

| Benchmark | Trelis whisper-hinglish-preview (open) | Sarvam Saaras-v3 (closed) | ElevenLabs Scribe-v2 (closed) | Whisper large-v3 (open) | ARTPARK Vaani Whisper (open) |
|---|---|---|---|---|---|
| CoSHE-500, conversational code-switch | 13.67 | 11.47 | 12.43 | 29.74 | 73.96 |
| cs-fleurs, read code-switch | 10.19 | 16.47 | 7.57 | 33.92 | 34.12 |
| hiacc-adult, accented code-switch | 12.73 | 14.44 | 16.98 | 28.53 | 60.09 |
| hiacc-child | 10.69 | 14.11 | 18.36 | 27.91 | 32.17 |
| Common Voice Hindi | 12.86 | 12.40 | 13.44 | 30.82 | 14.48 |
| FLEURS Hindi | 12.57 | 10.07 | 11.33 | 27.50 | 11.58 |
| FLEURS English | 6.93 | 5.14 | 4.01 | 4.81 | 101.66 |

**Hinglish models on the same clips, WER %.** Run by Duolect's maker, a rival of the others [P] ([Duolect card](https://huggingface.co/Hamzakhan27/duolect-hinglish-turbo)). Maya Transcribe was not included.

| Test | Trelis whisper-hinglish-preview | Duolect | Srota | Whisper turbo |
|---|---|---|---|---|
| MUCS blind, 1,000 clips | 14.04 | 13.85 | 24.91 | 31.96 |
| IndicVoices conversational Hindi, 450 clips | 19.8 | 19.6 | 44.8 | 46.9 |
| HiACC, 800 clips | 12.0 | 17.6 | trained on it | 32.1 |

A Devanagari-only fine-tune collapses on code-switched speech (73.96% on CoSHE-500) and on English (101.66%), which is the strongest argument in the notes for choosing a model with a defined mixed-script output. Oriserve's own test, scored against references transliterated to Hinglish, gives its Apex model 35.96% on Common Voice, 29.79% on FLEURS and 47.64% on IndicVoices, against 61.94%, 50.84% and 82.56% for stock Whisper large-v3; Prime scores 32.43%, 28.68% and 60.82%, and the small Swift model 38.65%, 35.09% and 65.21% against more than 100% for Whisper base ([Apex card](https://huggingface.co/Oriserve/Whisper-Hindi2Hinglish-Apex); [Swift card](https://huggingface.co/Oriserve/Whisper-Hindi2Hinglish-Swift)). The same card shows stock Whisper large-v3 hallucinating English ("Thank you, Sanchez.") on noisy Hindi call audio. Part of Whisper's poor Hindi score is a scoring artefact, since its default normaliser "strips matras and inflates Devanagari WER", but 27.5–30.8% under Trelis' script-safe normaliser shows a real gap as well ([Trelis card](https://huggingface.co/Trelis/whisper-hinglish-preview)).

**Script and switch-point evidence from other parties.** None of these tests includes the open picks; they show how far script handling alone moves a score.

| Test (who ran it) | Result | Caveat | Source |
|---|---|---|---|
| BharatVoice-Bench (Datoric, a third-party company) | Whisper large-v3 scored WER 4.32 (432%) overall and 3.52 on code-switched data because it writes Latin transliteration where the references use Indic script. AssemblyAI Universal-3 Pro had a script-fidelity rate of 0.414, against 0.96–0.998 for ElevenLabs Scribe v2, Deepgram Nova-3, Sarvam Saaras v3 and GPT-4o Transcribe. Hindi–English scores from low to high code-mix intensity: Deepgram Nova-3 0.27 to 0.20; Scribe v2 0.28 to 0.22; Saaras v3 0.29 to 0.64; GPT-4o-mini Transcribe 0.19 to 0.66 | About 160 samples, so wide confidence intervals; it could not separate Saaras v3 from Nova-3 (p=0.38). Figures come from a search excerpt, and the notes do not name the unit of the code-mix scores | [BharatVoice-Bench](https://datoric.com/research/bharatvoice-bench) |
| EUSIPCO 2026 paper on MUCS 2021 Hindi–English (independent) | A Whisper encoder with a frozen Krutrim-2 Indic LLM and a 27.8M-parameter adapter reached 21.56% WER and 20.69% transliteration-normalised WER. The gap between the two metrics, which isolates "right sound, wrong script" errors, was 4.2% as reported, against 11.2% for the best Whisper decoder-only fine-tune | The authors conclude that Whisper's decoder is the main bottleneck for script consistency | [EUSIPCO 2026](https://eurasip.org/Proceedings/Eusipco/Eusipco2026/pdfs/0000156.pdf) |
| Gnani research note on Hinglish telephony (vendor, May 2026) | Mixed error rate at switch points: Gnani's unified model 17.9%; a language detector feeding monolingual models 29.3%; Whisper large-v3 31.2%; monolingual-Hindi routing 48.7% | All figures are Gnani's own, on a private test set | [Gnani](https://www.gnani.ai/resources/research/code-switching-at-8khz) |

**The language-identification caveat.** Automatic language detection is the weak point of the multilingual open models, and it is worst in the Hindi belt, where the languages are closest. Indic-Transcribe Flex reports detection accuracy of 0.98 for Malayalam and Tamil and 0.96 for Kannada and Bengali, but **0.26 for Hindi, 0.05 for Bhojpuri, 0.36 for Maithili and 0.49 for Urdu**, and its card says "Pass lang explicitly whenever you have it" ([Flex card](https://huggingface.co/bodhan-ai/indic-transcribe-flex)). Nemotron 3.5 ASR loses 1.4–3.3 points of Hindi WER when it detects the language instead of being told it ([NVIDIA card](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b)). Koyal and IndicConformer need the language supplied with every request. The Voice of India paper traces error rates above 100% for some general-purpose commercial models to failed language detection and hallucination ([paper](https://www.isca-archive.org/interspeech_2026/bhogale26_interspeech.pdf)). For comparison, Sarvam claims a language-identification error of 2.9% on the top ten Indian languages and 5.22% on all 22 for Saaras v4 ([Sarvam blog](https://www.sarvam.ai/blogs/introducing-saaras-v4)). The practical rule for an open stack is to fix the language per call from the dialled number, the campaign or the first turn, and not to rely on per-utterance detection. Gnani's vendor research adds that chaining a language detector to monolingual models roughly doubles latency and still loses at switch points ([Gnani](https://www.gnani.ai/resources/research/code-switching-at-8khz)).

### Commercial baselines: Sarvam leads multi-language telephony, Soniox and Deepgram edge it on Hinglish streaming

The APIs below are reference points for the open picks, not recommendations; none is open source. Prices are list prices in the currency each provider quotes, read between 20 and 25 December 2026, before tax. Pipecat paths are relative to `/home/user/pipecat/src/pipecat/services/`.

| Provider, model | Indian languages (provider docs) | Streaming | Code-mixing; 8 kHz | List price as quoted (read 20–25 Dec 2026) | Per minute | Pipecat class | Verif. |
|---|---|---|---|---|---|---|---|
| Sarvam **Saaras v4** | 22 Indian languages and English, automatic language ID | REST (up to 30 s), batch, WebSocket real-time; vendor claims first token under 150 ms | `codemix`, `translit`, `verbatim`, `translate` modes; 8 kHz supported ("tuned for telephony") | ₹0.49/min pay-as-you-go; ₹0.45, ₹0.41, ₹0.38 on Pro, Growth, Business plans | Same | `SarvamSTTService`, `SarvamRealtimeSTTService` in `sarvam/stt.py` | [P] |
| Gnani **Vachana STT** (Prisma v2.5, v3.0) | 9 Indian languages and Indian English | REST (up to 30 s), real-time, batch | Prisma v3.0: `indic-auto` detection, `codemix` and `transliterate` output; input converted to 16 kHz, 8 kHz handling not documented | ₹20 per audio hour | About ₹0.33 (derived) | None | [P] price, languages |
| Smallest.ai **Pulse** | Real-time: hi, bn, gu, mr, or; kn, ml, ta, te from the India region only; no Punjabi | Real-time and pre-recorded; vendor claims "64 ms time-to-first-token" | `indic` auto-detect mode for mid-call switching; 8 kHz not verified | About $0.004/min real-time; about $0.003/min pre-recorded | Same | `SmallestSTTService` in `smallest/stt.py` (its default host is not the India-only host) | [P] |
| Murf **Finch** | Not verified | Not verified on Murf's pages; "Murf Finch-1" is a streaming entry on voiceofindia.ai | Not verified | $0.12 per hour | $0.002 (derived) | None | [P] price only |
| Krutrim Cloud | Not verified | Not verified | Not verified | ₹24 per audio hour | ₹0.40 (derived) | None | [P] price only |
| Reverie | en, hi, Hinglish (`hi_en`), bn, gu, kn, ml, mr, pa, ta, te, as; the product page adds Odia | Streaming | Dedicated Hinglish code | "₹19.9 an hour with a 500-hour minimum" | About ₹0.33 (derived) | None | Languages [P]; price [S] |
| bhashini.ai (a private company, not the government platform) | Not verified | REST and WebSocket | Not verified | 0.33–0.55 credits per minute (₹1,000 buys 1,000 credits) | About ₹0.33–0.55 (derived) | None | [P] |
| BHASHINI (government, bhashini.gov.in) | "22+ Indian languages" | REST pipeline and WebSocket | Docs claim code-mixed handling | No price list; sandbox access for proof-of-concept use | – | None | [P] |
| **Soniox** `stt-rt-v5`, `stt-rt-v6` | bn, gu, hi, kn, ml, mr, pa, ta, te, ur | Yes | "mid-sentence code-switching between Hindi and 60+ other supported languages" | $0.12/hour real-time; $0.10/hour asynchronous | $0.002 (derived) | `SonioxSTTService` in `soniox/stt.py` | [P] |
| **Deepgram Nova-3** | bn, gu, hi, kn, mr, ta, te, ur, Indian English; Odia added 24 Nov 2026 | Yes | `multi` mode covers Hindi with nine non-Indian languages | $0.0048/min monolingual; $0.0058/min multilingual | Same | `DeepgramSTTService` in `deepgram/stt.py` | [P] |
| **Deepgram Flux** multilingual v1.5 | Hindi, Bengali, Gujarati | Yes, with built-in turn detection | Language prompting | $0.0078/min; $0.0068 on the Growth plan | Same | `DeepgramFluxSTTService` in `deepgram/flux/stt.py` | [P] |
| **ElevenLabs Scribe v2 Realtime** | "90+ languages"; Indian languages not listed on the pricing page | Yes, "~150 ms" | Not documented | $0.22/hour; batch Scribe $0.20/hour | $0.0037 (derived) | `ElevenLabsRealtimeSTTService`, `ElevenLabsSTTService` in `elevenlabs/stt.py` | [P] |
| Cartesia **Ink-2** | Hindi only | Yes | Not stated | "$0.40 per hour on the Scale plan" | $0.0067 (derived) | `CartesiaSTTService` in `cartesia/stt.py` (default model `ink-whisper`) | [P] |
| AssemblyAI streaming | Hindi, Marathi, Urdu | Yes | Code-switching "Native, on by default" across its 32 languages | $0.30/hour; $0.45/hour for the voice-agent variant | $0.005; $0.0075 (derived) | `AssemblyAISTTService` in `assemblyai/stt.py` | [P] vendor blog, 18 Nov 2026 |
| **Google** Cloud STT V2, Chirp 3 | Hindi and Indian English generally available; other Indian locales not seen in the excerpt | Yes | Separate Hindi `telephony` and `telephony_short` models | $0.016/min for the first 500k minutes a month, tiering down to $0.004 | Same | `GoogleSTTService` in `google/stt.py` | [P] |
| **Microsoft Azure** Speech | Broad Indian locales per Pipecat's map (as, bn, en-IN, gu, hi, kn, ml, mr, ne, or, pa, ta, te, ur); Microsoft's own list was not read | Yes | Not verified | $1 per hour real-time | $0.0167 (derived) | `AzureSTTService` in `azure/stt.py` | Price [P] |
| Amazon Transcribe | Hindi streaming; Bengali, Kannada, Malayalam, Tamil streaming in most regions | Yes | Not verified | $0.01/min streaming; $0.006/min batch | Same | `AWSTranscribeSTTService` in `aws/stt.py` | Languages [P]; price [S] |
| OpenAI transcription | Not enumerated | Yes | Not documented | `gpt-realtime-whisper` $1.02/hour, per Soniox's comparison. `whisper-1`, `gpt-4o-transcribe` and `gpt-4o-mini-transcribe` shut down on 26 Feb 2027 | $0.017 (derived) | `OpenAISTTService`, `OpenAIRealtimeSTTService` in `openai/stt.py` | Price [S]; deprecation [P] |
| Gladia Solaria-1, Solaria-3 | "100+" and 29 languages; Indian list not retrieved | Yes | `code_switching` option | €0.43 and €0.35 per hour real-time | €0.0072; €0.0058 (derived) | `GladiaSTTService` in `gladia/stt.py` | [P] price |
| Speechmatics | Hindi and Marathi confirmed | Yes | No Hindi bilingual pack seen | $0.30–$0.80 per hour real-time | $0.005–0.013 (derived) | `SpeechmaticsSTTService` in `speechmatics/stt.py` | [P] |

Sources for the table: Sarvam ([pricing](https://docs.sarvam.ai/api/getting-started/pricing), [Saaras docs](https://docs.sarvam.ai/api/api-guides-tutorials/models/saaras)); Gnani ([billing](https://docs.gnani.ai/resources/limits-and-billing), [STT docs](https://docs.gnani.ai/api/STT/speech-to-text)); Smallest.ai ([pricing](https://smallest.ai/pricing/models), [languages](https://docs.smallest.ai/models/supported-languages)); Murf ([pricing](http://murf.ai/pricing)); Krutrim ([billing](https://docs.cloud.olakrutrim.com/basics/ai-solutions/billing-for-ai-solutions)); Reverie ([languages](https://docs.reverieinc.com/usage-guides/speech-to-text/supported-languages), [Muzer profile](https://muzer.ai/company/reverie-language-technologies)); bhashini.ai ([pricing](https://www.bhashini.ai/pricing)); BHASHINI ([developer portal](https://bhashini-developer-portal.bhashini.co.in/docs/api/overall-understanding)); Soniox ([pricing](https://soniox.com/pricing), [languages](https://docs.soniox.com/stt/concepts/supported-languages)); Deepgram ([models](https://developers.deepgram.com/docs/models-overview), [pricing](https://deepgram.com/pricing), [Flux languages](https://developers.deepgram.com/docs/flux/language-prompting), [changelog](https://developers.deepgram.com/changelog?item=formatting-improvements)); ElevenLabs ([API pricing](https://elevenlabs.io/pricing/api)); Cartesia ([Ink](https://www.cartesia.ai/ink), [pricing](https://docs.cartesia.ai/pricing)); AssemblyAI ([blog](https://www.assemblyai.com/blog/multilingual-transcription)); Google ([Chirp 3](https://docs.cloud.google.com/speech-to-text/docs/models/chirp-3), [pricing](https://cloud.google.com/speech-to-text/pricing?hl=en), [languages](https://docs.cloud.google.com/speech-to-text/docs/speech-to-text-supported-languages)); Azure ([pricing](https://azure.microsoft.com/en-us/pricing/details/speech?currency=USD&region=us-east)); Amazon ([languages](https://docs.aws.amazon.com/transcribe/latest/dg/supported-languages.html)); OpenAI ([transcription guide](http://developers.openai.com/api/docs/guides/transcription)); Gladia ([pricing](https://www.gladia.io/pricing)); Speechmatics ([pricing](https://www.speechmatics.com/pricing), [languages](https://docs.speechmatics.com/speech-to-text/languages)).

Two documentation conflicts affect the Sarvam row. Its Saaras page headlines 23 languages and also contains the sentence "Supports 11 Indian languages with optional language identification" ([Saaras docs](https://docs.sarvam.ai/api/api-guides-tutorials/models/saaras)). Its product page carries a "DPDP compliant" badge while its trust centre lists the DPDP Act as "in progress" ([Sarvam Trust Center](https://www.sarvam.ai/trust-center)). Sarvam processes all audio inside India and offers VPC and on-premise deployment, which is the residency benchmark an open self-hosted stack has to match ([Sarvam speech-to-text page](https://www.sarvam.ai/speech-to-text)). Among global providers, no streaming recogniser documents Assamese, and the notes find the long tail (Maithili, Santali, Bodo, Dogri, Manipuri, Konkani, Kashmiri, Sindhi, Sanskrit) covered only by Saaras v4 and, by its own claim, BHASHINI; Deepgram's changelog of 24 November 2026 does add Santali to Nova-3 and improved Kashmiri and Konkani models ([Deepgram changelog](https://developers.deepgram.com/changelog?item=formatting-improvements)). That long tail is where the open models are strongest: SraVaani 1.5 and Indic-Transcribe both cover it.

Every comparison of these APIs found in the notes is run by a party with a stake, and rankings flip by dataset.

**ConvoZen IndicTelephony-Bench, WER %.** Run by ConvoZen, whose own Akshara model tops it; 8 kHz live phone line; dataset open under CC BY 4.0 ([ConvoZen](https://convozen.ai/research/api/articles/indictelephony-bench/raw)).

| System | Overall | Hindi | Bengali | Tamil | Telugu | Marathi | Gujarati | Kannada | Malayalam | English |
|---|---|---|---|---|---|---|---|---|---|---|
| Akshara (ConvoZen) | 9.7 | 7.01 | 4.35 | 7.76 | 10.10 | 6.34 | 11.42 | 16.73 | 17.98 | 7.35 |
| Sarvam Saaras v4 | 16.8 | 9.36 | 12.38 | 22.19 | 11.18 | 19.42 | 18.58 | 27.08 | 26.55 | 7.79 |
| ElevenLabs Scribe v2 | 23.6 | 13.03 | 21.50 | 32.59 | 24.59 | 25.08 | 19.90 | 38.87 | 34.26 | 10.18 |
| Smallest.ai Pulse | 27.4 | 11.85 | 18.18 | 24.57 | 50.54 | 27.88 | 24.56 | 32.81 | 54.54 | 11.78 |
| Deepgram Nova-3 (no Malayalam) | 31.5 | 13.14 | 43.07 | 38.55 | 36.23 | 26.21 | 40.65 | 42.61 | – | 11.73 |

**SquadStack Conversational Streaming ASR Benchmark.** Run by SquadStack, whose Arth models are in the table; 863 real Hinglish telesales calls at 8 kHz; latency is the time from the end-of-turn signal to the final transcript, streamed from a Delhi server. The card warns that "systems within about a point of each other should not be ranked on this table alone" ([SquadStack](https://huggingface.co/datasets/Squadstack/conversational-streaming-asr-benchmark)).

| System | Semantic WER % | Raw WER % | Final-transcript latency, 80th percentile, ms |
|---|---|---|---|
| Soniox v5 | 8.77 | 27.29 | 89.4 |
| SquadStack Arth V2 (in-house) | 8.85 | 29.14 | 67.0 |
| SquadStack Arth V1 (in-house) | 9.17 | 29.83 | 67.0 |
| Deepgram Nova 3 | 9.31 | 30.98 | 93.8 |
| Sarvam Saaras v4 | 10.84 | 33.25 | 176.7 |
| Cartesia ink-2 | 11.58 | 36.27 | 183.6 |
| Google Gemini 3.5 Transcribe | 11.93 | 35.82 | 264.2 |
| OpenAI gpt-live-transcribe | 12.30 | 38.14 | 830.8 |
| Google Chirp 3 | 12.47 | 34.03 | n/a |
| Deepgram Flux | 14.33 | 37.76 | 124.4 |
| ElevenLabs Scribe v2 Realtime | 22.09 | 54.95 | 86.5 |

Semantic WER counts only the errors that change meaning, as judged by a language model after alignment; only about a third of raw word errors change what an agent does. No open self-hostable model is in these rows, so the position of the open picks on real 8 kHz Hinglish calls is unknown. The benchmark's latency metric is also not comparable with the word-emission delays quoted for the open streaming models.

**Other comparisons that include the baselines.**

| Test (run by; date) | Result | Caveat |
|---|---|---|
| Voice of India paper (Interspeech 2026; closed test set) | "SARVAM AUDIO achieves the lowest WER in 13 of 15 languages, followed by SAARIKA 2.5 and GEMINI 3 PRO"; IndicConformer and Scribe v2 "moderate"; Deepgram Nova-3 at 67.8% on Tamil; GPT-4o-mini and AssemblyAI Universal at or above 100% WER on Gujarati, Malayalam and Telugu; the best model still above 20% on Bhojpuri (20.9) and Maithili (24.8) | One note records Sarvam-affiliated authors, another could not verify affiliations; treat as non-independent ([paper](https://www.isca-archive.org/interspeech_2026/bhogale26_interspeech.pdf)) |
| Vistaar average over 7 sets (Gnani; blog 24 Dec 2026) | Gnani Prisma v3.0 16.93; Scribe v2 19.98; Azure 20.51; Deepgram Nova 3 26.57. Hindi: 11.72, 14.47, 13.96, 21.19 | Gnani's model wins; Sarvam is absent ([Gnani blog](https://www.gnani.ai/resources/blogs/best-speech-to-text-api)) |
| Vistaar Hindi, mean over 7 sets (Trelis, seller of the Tara model) | Tara 12.06; Saaras-v3 12.32; Scribe-v2 13.79. GramVaani telephone speech: 21.03, 23.00, 26.94. IndicVoices-500: 16.51, 15.29, 27.46 | Vendor-run ([Tara card](https://huggingface.co/Trelis/tara)) |
| Hindi, 9,997 clips (60dB; generated 31 May 2026) | 60dB 12.95; Ringg AI 14.92; ElevenLabs 15.74; Deepgram 20.69; Sarvam 22.16 | 60dB ranks itself first; model versions unnamed ([60dB](https://60db.ai/benchmarks/hindi-asr)) |
| 499 Hindi phone recordings (Miraiminds) | Miraiminds 18.3% against Sarvam 21.6%; on clean read speech Sarvam 5.8% against 10.1% | Vendor-run ([Miraiminds](https://voice.miraiminds.co/guides/voice-ai-providers-india)) |
| 390 Hindi answers and other languages (a practitioner; 25 Oct 2026) | Sarvam had the lowest character error rate in Hindi, Bengali and Marathi; OpenAI in English. `gpt-4o-transcribe` returned 50 of 390 Hindi answers in the wrong script until instructed. Median latency from Gurugram: saaras:v4 0.60 s, gpt-4o-transcribe 1.29 s, Azure 2.28 s | Request and response on clips, not streaming ([Aryan Tripathi](https://aryantripathi.dev/posts/hindi-in-urdu-out-voice-ai)) |

### Telephony: no open model documents 8 kHz, and phone audio multiplies error rates

Every open model card specifies 16 kHz mono input. Calls arriving through Pipecat's telephony serializers are 8 kHz (linear PCM from Exotel; μ-law from Plivo and Twilio, in `/home/user/pipecat/src/pipecat/serializers/`), so the audio is upsampled before any of these models hears it. One card measures what narrowband audio costs: on IndicVoices Hindi, an 8 kHz copy raised Svanita's WER from 23.7% to 26.5% and IndicConformer's from 15.5% to 17.6% ([Svanita card](https://huggingface.co/prasadvittaldev/svanita-0.6b)). The commercial baselines do document it: Saaras v4 is "tuned for telephony" and Google has dedicated Hindi telephony models.

| Evidence | Condition | Result | Who ran it | Source |
|---|---|---|---|---|
| Open model cards | Input format | 16 kHz mono on every card. Indic-Transcribe and SraVaani 1.5 resample automatically; Koyal says performance at other sampling rates "is not characterised" | Makers | [P] [Core](https://huggingface.co/bodhan-ai/indic-transcribe-core), [SraVaani 1.5](https://huggingface.co/ARTPARK-IISc/SraVaani-1.5), [Koyal](https://huggingface.co/adalat-ai/koyal-indic-600m-1.0) |
| Vistaar Hindi, 2023 systems | Read speech (Kathbath) to spontaneous telephone speech (Gramvaani), WER % | IndicWhisper 10.3 to 26.8; IndicWav2Vec 12.2 to 42.1; NVIDIA large 12.7 to 42.6; Azure 13.6 to 42.3; Google 14.3 to 59.9 | AI4Bharat; independent of the commercial systems | [Vistaar paper](https://arxiv.org/html/2305.15386) |
| Gramvaani, newer models | Telephone speech in regional Hindi, WER % | SraVaani 1.5: 23.88; ARTPARK Vaani Whisper: 25.11; IndicWhisper: 26.8. Trelis-run: Tara 21.03, Saaras-v3 23.00, Scribe-v2 26.94. Maya-run: Maya Transcribe 19.94, Core 18.48, Flex 18.82, Saaras v3 22.95. The three groups use different scorers | Each maker | [SraVaani-1.5 card](https://huggingface.co/ARTPARK-IISc/SraVaani-1.5), [ARTPARK Whisper card](https://huggingface.co/ARTPARK-IISc/whisper-large-v3-vaani-hindi), [Tara card](https://huggingface.co/Trelis/tara), [Maya card](https://huggingface.co/maya-research/maya-transcribe) |
| Gramvaani recordings | Field conditions | "handset variability, channel variability, and different sampling rates", a mix of 8–48 kHz | Independent | [Gram Vaani challenge paper](https://www.cse.iitd.ernet.in/~aseth/Gram_Vaani_ASR_Challenge_Interspeech.pdf) |
| Voice of India | Telephone conversations, OIWER % | Open models on real phone speech: Indic-Transcribe Core 8.7 average, IndicConformer 17.8 | AI4Bharat | [P] [Core card](https://huggingface.co/bodhan-ai/indic-transcribe-core) |
| Voice of India, Hindi by clip length | All clips to short clips, OI-WER % | Core 3.39 to 6.46; Maya Transcribe 5.85 to 9.92; IndicConformer 5.89 to 11.50; SraVaani 1.0 7.36 to 16.26 | Benchmark owners | [P] [slice file](https://voiceofindia.ai/data/wer_by_slice.csv) |
| Voice of India paper | Audio-quality quartile, best to worst, WER % | ElevenLabs Scribe 15.31 to 25.20; Gemini 3 Pro 13.42 to 23.44 | Benchmark authors | [paper](https://www.isca-archive.org/interspeech_2026/bhogale26_interspeech.pdf) |
| Voice of India paper | Utterances longer than 5 s against shorter than 2 s, WER % | Amazon 10.45 to 18.74; Microsoft 10.90 to 18.59 | Benchmark authors | Same |
| Voice of India paper | Speaking rate, WER % | U-shaped for the open IndicConformer: 27.57 slow, 24.75 moderate, 27.53 very fast | Benchmark authors | Same |
| Voice of India paper | Language and speaker | Low-resource languages run 4–5× Hindi's WER; male speakers carry a 3.1–4.3% penalty across architectures | Benchmark authors | Same |
| SquadStack, 8 kHz Hinglish calls | Clean to noisy calls; low to high code-mixing | Noise adds 4–12 points of semantic WER (Soniox 4.9 to 12.7; Cartesia 5.6 to 17.1); code-mixing adds 2–5. "Noise costs more than code-mixing" | SquadStack | [SquadStack](https://huggingface.co/datasets/Squadstack/conversational-streaming-asr-benchmark) |
| arXiv 2606.09335, Hindi | Simulated codecs at inference | The 2G GSM codec "consistently degrades" accuracy; simulated 3G narrowband and 4G wideband stay close to 16 kHz; Opus costs little | Independent | [arXiv 2606.09335](https://arxiv.org/html/2606.09335) |
| arXiv 2606.09335, Hindi | Upsampling 8 kHz to 16 kHz | Classical resampling brings a "moderate loss"; neural restoration (VoiceFixer, AudioSR) "paradoxically worsen WER" | Independent | Same |
| Caller Digital, 5 languages | Codec path, conversational WER % | 48 kHz 6.1; Opus 16 kHz 7.4; G.711 A-law 8 kHz 11.8; AMR-NB 12.2k 14.6; G.729 15.2; G.711 then AMR-NB 19.7; AMR-NB 4.75k 23.9. Full-string digit accuracy falls from 94.2% to 63.8% | Vendor blog, 1 Sep 2026; system under test not named | [Caller Digital](https://caller.digital/blog/8khz-narrowband-telephony-asr-tts-benchmark-india-2026) |
| Caller Digital | Wideband to G.711, WER % | Hindi 5.4 to 10.2; Marathi 6.3 to 11.9; Bengali 6.8 to 12.7; Telugu 6.1 to 12.4; Tamil 6.0 to 13.1 | Same | Same |
| Zencastr fine-tune | Short replies | Fine-tuning on conversations largely fixed the base Nemotron's habit of returning no text for one- or two-word replies and backchannels | Zencastr | [P] [card](https://huggingface.co/zencastr/nemotron-3.5-asr-streaming-0.6b-hindi) |
| Community telephony fine-tune of Nemotron | Indian call-centre audio | "The best paid engines are still clearly more accurate on Indian call-centre audio". Advice: transcribe each stereo channel separately; a gentle voice-activity detector with about 400 ms of padding "helped more than extra training at the end" | Individual; anecdotal | [P] [card](https://huggingface.co/ankitsundriyal48032/hinglish-telephony-asr-nemotron-0.6b) |
| Hyde | A 0.6B model fine-tuned on 10,000+ h of one customer's call-centre audio | 21% WER against 27–31% for leading vendors on that customer's validation sets; about 93 ms streaming latency | Vendor, Feb 2026 | [Hyde](https://hyde.ai/blog/post-training-sub-1b-voice-model) |

Read-speech rank is weak evidence for a phone agent: systems at 10–14% on read Hindi sat at 27–60% on spontaneous telephone speech in the one independent comparison. Three practical conclusions follow from the table. Upsample with plain high-quality resampling and never with neural bandwidth extension. Test short confirmations, negations and digit strings on purpose, since error rates nearly double on utterances under two seconds and digit strings are the first casualty of narrowband codecs. Treat in-domain fine-tuning as the main lever: Zencastr's gain came from conversational Hindi audio and Hyde's from one customer's own call recordings, and for a phone agent that means fine-tuning on upsampled call audio.

### Fine-tuning data: CC-BY corpora are plentiful, an open 8 kHz training corpus is not

Most AI4Bharat and ARTPARK corpora are CC-BY-4.0, which allows commercial use with attribution, behind a click-through on Hugging Face. No open telephone-band conversational training corpus for Indian languages was identified; Voice of India is closed. Two open 8 kHz sets exist, both built as benchmarks.

| Dataset | Maker | Content | Use | Licence | Access | Verif., source |
|---|---|---|---|---|---|---|
| IndicVoices | AI4Bharat | Natural, extempore and conversational speech, 22 languages; hours not re-verified [U] | Train, test | CC-BY-4.0 | Gated (auto) | [P] [dataset](https://huggingface.co/datasets/ai4bharat/IndicVoices) |
| IndicVoices-R | AI4Bharat | Restored IndicVoices, built for speech synthesis; used by ARTPARK as a test for Bodo, Dogri, Sindhi | Train, test | CC-BY-4.0 | Gated (auto) | [P] [dataset](https://huggingface.co/datasets/ai4bharat/indicvoices_r) |
| Kathbath | AI4Bharat | Read speech, 12 languages, with the noisy Kathbath-Hard test | Train, test | CC-BY-4.0 | Gated (auto) | [P] [dataset](https://huggingface.co/datasets/ai4bharat/Kathbath) |
| Shrutilipi | AI4Bharat | Mined All India Radio news speech | Train | CC-BY-4.0 | Gated (auto) | [P] [dataset](https://huggingface.co/datasets/ai4bharat/Shrutilipi) |
| NPTEL | AI4Bharat | Lecture speech, 10 language tags | Train | CC-BY-4.0 | Gated (auto) | [P] [dataset](https://huggingface.co/datasets/ai4bharat/NPTEL) |
| Vaani | ARTPARK at IISc with Google | District-level spontaneous speech; SraVaani was pretrained on 31,255 h covering 105 languages | Train, test | CC-BY-4.0 | Gated (auto) | [P] [dataset](https://huggingface.co/datasets/ARTPARK-IISc/Vaani) |
| SPRING-INX | IIT Madras SPRING lab | About 2,000 h manually transcribed, 10 languages (challenge subset: English 190 h, Hindi 188 h, Tamil 112 h) | Train | CC-BY-4.0 | Download from IIT Madras | [S] [IITM page](https://asr.iitm.ac.in/dataset) |
| Vistaar-train | AI4Bharat | 10,700+ h labelled, 12 languages, aggregated from public sets | Train | Repository MIT; component datasets keep their own licences | GitHub | [P] [GitHub](https://github.com/AI4Bharat/vistaar) |
| Rasa | AI4Bharat | Expressive speech for synthesis, 13 language tags | Train | CC-BY-4.0 | Gated (auto) | [P] [dataset](https://huggingface.co/datasets/ai4bharat/Rasa) |
| FLEURS | Google | Read speech, 102 languages | Train, test | CC-BY-4.0 | Open | [P] [dataset](https://huggingface.co/datasets/google/fleurs) |
| Lahaja | AI4Bharat | Hindi accents, 12.5 h, 132 speakers, 83 districts | Test | MIT | Gated (auto) | [P] licence, [dataset](https://huggingface.co/datasets/ai4bharat/Lahaja) |
| Svarah | AI4Bharat | Indian-accented English, 9.6 h, 117 speakers | Test | None declared in Hugging Face metadata [U] | Gated (auto) | [P] metadata, [dataset](https://huggingface.co/datasets/ai4bharat/Svarah) |
| Voice Arena Monsoon hi-IN | Voice Arena | Conversational Hindi with lattice references | Test | CC-BY-4.0 | Open | [P] [dataset](https://huggingface.co/datasets/VoiceArena/MonsoonASR-Open-ASR-leaderboard-hi-IN) |
| IndicTelephony-Bench | ConvoZen | 30.18 h, 9 languages, 8 kHz live phone line, 70.4% code-mixed | Test | CC BY 4.0 | Open | [ConvoZen](https://convozen.ai/research/api/articles/indictelephony-bench/raw) |
| SquadStack streaming benchmark | SquadStack | 863 Hinglish telesales calls, 8 kHz | Test only | Not recorded | Gated | [SquadStack](https://huggingface.co/datasets/Squadstack/conversational-streaming-asr-benchmark) |
| CoSHE-500 | Trelis | Conversational Hinglish, 500 clips | Test | CC-BY-NC-4.0, non-commercial | Open | [P] [dataset](https://huggingface.co/datasets/Trelis/CoSHE-500) |
| MahaDhwani (an encoder, not data) | AI4Bharat | Conformer encoder pretrained on 279K h of raw audio, 22 languages; Koyal's starting point | Initialisation | Not checked [U] | – | [P] via [Koyal card](https://huggingface.co/adalat-ai/koyal-hi-120m-1.0) |

Fine-tuning practice in 2026 shows what this data buys. NVIDIA publishes a fine-tuning guide for Nemotron 3.5 ASR with before-and-after results ([NVIDIA guide](https://huggingface.co/blog/nvidia/fine-tuning-nemotron-35-asr)). Zencastr ran six rounds of noisy-student training with Indic-Transcribe Core as the teacher that filtered transcripts, kept 15,252 of 32,843 unlabelled hours, and cut conversational Hindi OI-WER from 12.44% to 7.42%; the licence consequence is that the student carries the Indic Open Model License ([Zencastr card](https://huggingface.co/zencastr/nemotron-3.5-asr-streaming-0.6b-hindi)). Adalat found Nemotron's tokenizer "covers Devanagari and Latin but returns unknown tokens for Dravidian scripts", so extending it to Kannada, Malayalam and Telugu meant replacing the tokenizer and training a new decoder ([Koyal card](https://huggingface.co/adalat-ai/koyal-indic-600m-1.0)). The Lahaja study found that adding 65 h of English–Hindi mixed speech to a model trained only on IndicVoices improved Hindi WER from 19.4 to 18.6, while synthetic code-mixed data on top of large training sets "does not help" ([Lahaja paper](https://www.isca-archive.org/interspeech_2024/javed24_interspeech.pdf)). The licence-clean recipe that follows is Nemotron 3.5 ASR or SraVaani-1.0-live as the base, CC-BY-4.0 corpora and the operator's own call recordings as data, and no Indic-Transcribe pseudo-labels unless its licence is acceptable for the result. Some public Hindi and Hinglish sources "state no licence", as one community card warns, and need a check before commercial use ([card](https://huggingface.co/ankitsundriyal48032/hinglish-telephony-asr-nemotron-0.6b)).

### Verdicts on three claims from the earlier report: all hold, each with a correction

| Earlier claim | Verdict | Evidence | Correction or caveat | Verif., source |
|---|---|---|---|---|
| "NVIDIA's multilingual Nemotron 3.5 ASR Streaming covers 40 locales including Hindi under OpenMDW-1.1" | **Holds** | Card front matter `license_name: openmdw-1.1`; the card describes transcription "across 40 language-locales"; Hindi is in the 19-locale "transcription-ready" tier; "This model is ready for commercial use"; released on Hugging Face 4 Jun 2026 | Hindi is the only Indian language. Only 32 of the 40 locales transcribe out of the box; the other 8 need fine-tuning. The licence text itself was not read [U] | [P] [card](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b) |
| "Whisper scores about 28% WER on Hindi in an NVIDIA comparison table" | **Holds, with corrected attribution** | NVIDIA's Nemotron 3.5 Transcribe Technical Report, Table 9, lists Hindi at Whisper-large-v3 28.17, Nemotron 3.5 Transcribe 9.15, Qwen3-ASR-1.7B 12.25, Voxtral-Small-24B 23.20 | The figure is OIWER on the Voice Arena Monsoon public Hindi set, computed by the Hugging Face Open ASR Leaderboard (results of 2 Oct 2026) and quoted by NVIDIA. It is not NVIDIA's own test and appears on neither Nemotron model card. It describes stock Whisper, not the architecture: Hindi fine-tunes reach 11.20 on FLEURS (ARTPARK), 13.6 on the Vistaar average (IndicWhisper) and 8.96 on the same Monsoon set (TheWhisper) | [P] for the table; baselines are leaderboard-sourced; [technical report](https://research.nvidia.com/labs/nemotron/files/NVIDIA-Nemotron-3.5-Transcribe-Technical-Report.pdf) |
| "AI4Bharat IndicConformer is MIT-licensed and covers 22 languages" | **Holds** | Card: "IndicConformer is released under the MIT license" and "all 22 official Indian languages"; Hugging Face metadata `license: mit`; the GitHub README says the same | The repository is gated (anonymous download returned 401). The card now recommends Indic-Transcribe instead. No streaming mode and no WER figures are documented. `.nemo` checkpoints need AI4Bharat's NeMo fork, and the Hugging Face repository runs custom code over ONNX assets | [P] [card](https://huggingface.co/ai4bharat/indic-conformer-600m-multilingual), [GitHub](https://github.com/AI4Bharat/IndicConformerASR) |

The earlier shortlist of Nemotron 3.5 ASR Streaming, Qwen3-ASR and IndicConformer is therefore incomplete, not wrong. It omits Indic-Transcribe, the SraVaani family with its two streaming checkpoints, Maya Transcribe, Koyal and the Zencastr Hindi fine-tune, all released during 2026.

### Open questions

- **Licence scope.** Does a voice agent sold to customers count as "hosting as an API or service for third parties" under the Indic Open Model License? What does the OpenMDW-1.1 text require beyond NVIDIA's "ready for commercial use" statement? Does pseudo-labelling with Indic-Transcribe always bind the student model, as Zencastr concluded? All three need a legal reading.
- **Streaming accuracy on real calls.** No test places Nemotron, the Zencastr fine-tune, SraVaani-live, Koyal 600M and Voxtral Realtime on one harness, and none of them appears in SquadStack's 8 kHz table or the Voice of India streaming class. Running the picks on SquadStack's set and on recorded calls would close this.
- **Capacity and robustness of the streaming picks.** SraVaani-live has no published streams-per-GPU or CPU real-time factor, and its accuracy was measured at batch size 1. No open streaming model publishes results by noise level, on 8 kHz audio, or on Kathbath-Hard.
- **Nemotron unknowns.** Whether the streaming NIM's multilingual profile includes Hindi, what the NIM licence costs, and whether a fine-tuned checkpoint can be loaded into it were not confirmed. NVIDIA does not document which script the model uses for English words inside Hindi, and its word-emission delay was measured only on the English sibling.
- **Leaderboard scope.** When Voice of India's two scoring versions were made, how long its "short" clips are, why Maya Transcribe is missing from the visible ranking, and how Bodhan's card computes its "Avg" column are unresolved.
- **Maya Transcribe.** It has not been run with vLLM and Pipecat together. Its latency per turn, its accuracy on 8 kHz calls through Pipecat, and its rank against Trelis, TheWhisper and SraVaani 1.5 are unmeasured.
- **Urdu and Kashmiri.** Pravega is the only server-class open streaming model found for them, and no one outside its maker has tested it. TinyASR lists Urdu, on-device and under the GPL.
- **Unverified details.** The licences of Whisper large-v3, Meta MMS, Oriserve Prime and Swift, the Svarah dataset and the MahaDhwani encoder; the size of IndicConformer's per-language models and of IndicWhisper's base; and the hours in IndicVoices, Kathbath, Shrutilipi and Vaani were not confirmed from primary sources.
