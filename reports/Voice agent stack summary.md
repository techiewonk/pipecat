# Open-source voice agent stack: summary

Prepared 25 December 2026. The full report is [Voice agent stack extended review](<Voice agent stack extended review.md>); each chapter is also a separate file, linked below.

## Summary: the stack, the bottlenecks and what to avoid

**You can build an ElevenLabs-style voice agent today entirely from open models on Pipecat, and a cascade (speech-to-text, then an LLM, then text-to-speech) is still the right shape.** Open models are close to the paid ones on transcribing finished turns and on everyday voice-agent turns, and behind on live transcription, voice quality and turn-taking. Three things are unproven: nobody has timed a fully open stack on a phone line, nobody has published calls per GPU for one, and Gepard has no independent test result.

Prices, licences and benchmark positions are as of 25 December 2026. No pairing of Pipecat with an open model server was run for this report. Sources are in the chapter named beside each table.

### The final open-source stack

The strictly open stack uses only Apache-2.0, MIT, BSD and similar licences above the GPU driver. NVIDIA's driver and CUDA are proprietary under any choice.

| Layer | English | Hindi and Hinglish | Other Indian languages | Pipecat connection |
|---|---|---|---|---|
| Browser and phone | SmallWebRTC or LiveKit; LiveKit SIP for phones | Same | Same | Works today |
| Speech detection | Silero VAD v6 | Same | Same | Works today |
| End of turn | Smart Turn v3.2 with a 1 s silence fallback | Same | Same; fine-tune on your own calls | Works today |
| Speech-to-text | Cohere Transcribe 2.0, per turn | Maya Transcribe, per turn; SraVaani-1.0-live if live text is needed | SraVaani 1.5, per turn; SraVaani-1.0-live for live text | `OpenAISTTService(base_url=...)` for Cohere and Maya, no new code but not run; SraVaani needs a new service |
| LLM | Gemma 4 31B, or Qwen3.8 27B for long tool procedures | Gemma 4 31B | Gemma 4 31B | `OpenAILLMService`, works today |
| Text-to-speech | Kokoro-82M to start; Qwen3-TTS 1.7B or Phonon 31M to test | Maya 2 Native | Maya 2 Native (11 Indian languages); Indic-Mio live, or Indic Parler-TTS for recorded prompts, in other languages | Kokoro through `CartesiaTTSService`; the others need a small custom service |
| Model serving | vLLM; Kokoro-FastAPI for Kokoro | vLLM | vLLM | – |
| State, storage, tracing | Valkey or PGMQ; SeaweedFS; Langfuse core with OpenTelemetry | Same | Same | Works today; Valkey untested, storage needs an upload step |

Details: the open-source stack, Indian-language and benchmark chapters.

**Where Gepard fits.** Gepard's weights are Apache-2.0, but it needs an NVIDIA codec under NVIDIA's own licence, so it is a named exception and not strictly open. It speaks four European languages and no Indian one.

| Question about Gepard | Answer |
|---|---|
| Does it connect to Pipecat? | Yes, through `CartesiaTTSService` with a changed URL, by code reading and a mock server |
| What breaks? | With no word timestamps, an interrupted reply leaves no text in the conversation record. A subclass or the HTTP service fixes this |
| How fast is it? | First audio in 47 ms at 1 stream, 157 ms at 32, 342 ms at 128, on a 96 GB card. At 256 streams it is slower than real time. All vendor-run |
| Is it good? | Unknown independently. In the vendor's own tests it makes about twice Kokoro's word errors |
| Verdict | Test it against Qwen3-TTS and Phonon 31M before committing |

### Every credible open option, by layer

The picks above are starting points, not the whole field. These are the other models worth testing; full catalogues are in the chapters named.

| Layer | Strictly open | Open weights with conditions |
|---|---|---|
| Speech-to-text, general (chapter 6) | Cohere Transcribe 2.0, Qwen3-ASR 1.7B, TheWhisper, Voxtral Realtime, Moonshine Streaming, Trelis streaming-transcription-1 | Nemotron Speech Streaming, Nemotron 3.5 ASR Streaming, Nemotron 3.5 Transcribe |
| Speech-to-text, Indian languages (chapter 11) | Maya Transcribe, SraVaani 1.5, SraVaani-1.0-live, SraVaani-0.5-live, IndicConformer, Pravega, Vaani 1.1 Native, Koyal 120M, Trelis whisper-hinglish-preview | Indic-Transcribe Core and Flex, Zencastr Hindi fine-tune, Koyal Indic 600M, Hima-ASR, TinyASR (GPL) |
| LLM (chapters 8 and 13) | Gemma 4 31B and 26B-A4B, Qwen3.8 27B, Sarvam-30B and 105B, gpt-oss-20b and 120b | – |
| Text-to-speech, general (chapter 7) | Kokoro, Qwen3-TTS 1.7B, Phonon 31M, Chatterbox; Ming-3.0-tts for recorded audio | Gepard, Orpheus |
| Text-to-speech, Indian languages (chapter 12) | Maya 2 Native, Indic-Mio, Indic Parler-TTS, Sooktam 2, Indic Tiny TTS, Mithi v2 Flash, Kokoro (Hindi) | Veena |
| End of turn (chapter 9) | Smart Turn v3.2, ISSEN-EOT, SAVA | – |

### Latency, capacity and cost to plan on

| Quantity | Plan on | Basis |
|---|---|---|
| Reply time, server-side under load | 0.8–1.1 s | Estimate, anchored on two vendor load tests |
| Reply time on a phone | 1.1–1.7 s | Estimate |
| Bar to match hosted platforms on a phone | Median 1.0–1.3 s, 95th percentile 1.8–2.0 s | Independent phone tests of hosted platforms |
| Best open single-user result | 508 ms voice to voice on one RTX 5090 | Vendor demo, one caller, different models |
| LLM on one RTX 5090 | Gemma 4 31B: 3 requests at once under 300 ms; Gemma 4 26B-A4B: 16 | Measured by one agency |
| LLM on one H100 | 20 voice sessions at a 787 ms median | Measured by one team on a modified vLLM |
| Cost per minute, hosted platforms | $0.08–$0.33 | List prices |
| Cost per minute, Pipecat on paid model APIs | $0.026–$0.073 | List prices |
| Cost per minute, own GPUs | $0.014–$0.18 | Depends on volume and on capacity nobody has measured |

Requests in flight are not calls: a caller listening or talking uses no LLM time. Details: the deployment and latency-and-cost chapters.

### The bottlenecks that matter most

The full list has 60 items in the latency, cost and risk chapter; these are the ones to handle first.

| Bottleneck | Evidence | What to do |
|---|---|---|
| Waiting to be sure the caller has finished | More than half of one default 584 ms wait was a configured safety delay | Tune this before changing any model, and count false cut-offs |
| LLM slowdown under load | One H100 went to a 2.1 s median first token at 50 requests at once | Cap concurrent calls from your own load test |
| Untested concurrency | One pilot went from about 2 s to 6.64 s at six calls | Load-test the whole path, 5–10 minutes per level |
| Calls per GPU unknown | No published test loads a complete open stack | Measure it before buying hardware |
| Interruption on any sound | 66% of "uh-huh" replies and 32% of coughs and laughs stopped the bot | Use the minimum-words rule |
| Tool calls leave silence | 3–5 s gaps, tagged on about 19% of problem calls | Speak a short filler and keep tools fast |
| Phone path | Adds 0.3–0.7 s | Budget for it; tune only the SIP bridge |
| Model start-up | 1.5–10 minutes | Keep warm servers; never scale speech or LLM servers to zero |
| Failover ignores slow servers | Pipecat switches only when a service fails | Add your own time limit |
| Gepard sends audio in 4-second chunks | Long sentences may stutter at about 32 streams (a calculation) | Test it, or make the chunks smaller |
| Indian-language script and numbers | Spoken numbers, mixed scripts and 8 kHz audio cause failures before model choice does | Add normalisation steps and test on real calls |

### Things to avoid

The same chapter lists 71; these are the costly ones.

| Avoid | Why | Do instead |
|---|---|---|
| Ollama or llama.cpp for more than a few calls | 381 s median wait at 50 requests with one model | vLLM or SGLang |
| Starting on TGI | Archived in March 2026 | vLLM or SGLang |
| Leaving reasoning on | One team saw 77 s replies | Turn it off on the server, and test accuracy that way |
| Noise suppression before speech-to-text by default | Error rose from 14.8% to 20–35% in one small test | Send raw audio |
| LiveKit's turn detector with Pipecat | Its licence allows use only with LiveKit Agents | Smart Turn |
| Treating NVIDIA Riva or NIM as open | $4,500 per GPU per year in production | Open servers for the same job |
| Non-commercial voices (XTTS-v2, F5-TTS, Fish) | Not licensed for commercial calls | Kokoro, Qwen3-TTS, Phonon 31M |
| Exposing Gepard's server | No login on any route, including voice cloning | Private network and a gateway |
| Assuming Gepard's server is open source | `gepard-vllm` has no licence file | vLLM-Omni, or ask the vendor |
| Planning Gepard at 256 streams or 50 ms | Those are opposite ends of one curve | Your own load test |
| Trusting a platform's own latency number | It has read from 490 ms too low to 380 ms too high | Time recordings of real calls |
| Vendor benchmarks as proof | Every Gepard figure and most evidence separating the leading LLMs is vendor-run | Test on your own calls |
| Self-hosting to save money at low volume | It rarely pays below about 20,000 minutes a month | Start on hosted models, move later |
| Open full-duplex speech models in production | 4–27% on a reasoning test, against 98% for an open cascade | Stay with the cascade |

### What changed from the first report

The first report, dated 17 November 2026, is superseded where the two differ.

| First report | Now |
|---|---|
| Nemotron streaming as the default recogniser | Per-turn transcription is the strictly open default; Nemotron is an exception for live text |
| Gepard at 46–50 ms and up to 256 streams | True only at opposite ends of the curve |
| Hosted Gepard at $5 per million characters | $15 |
| The software around Gepard is open source | The codec is under an NVIDIA licence and `gepard-vllm` has no licence |
| 1.0–1.4 s on a phone | 1.1–1.7 s under load |
| Redis and MinIO | Valkey and SeaweedFS |
| Open speech-to-speech is not an alternative | True for full-duplex models only; some open speech-in models reason as well as hosted ones |
| Speech recognition is solved for English | True per turn; open live transcription trails by 3–6 points |

### Build order

1. **Prototype the strictly open stack** with existing Pipecat classes, on one language, with one caller.
2. **Measure** reply time from recordings, false cut-offs, and word errors on your own calls.
3. **Tune turn-taking** before changing any model.
4. **Compare voices**: Gepard, Qwen3-TTS and Phonon for English; Maya 2 Native for Indian languages.
5. **Load-test** the whole path, then set the call limit.
6. **Move real traffic in steps** (1%, 5%, 25%, 100%) with a hosted fallback.

## Chapters

| Chapter | Subject | Main finding |
|---|---|---|
| 1 | [ElevenLabs' production stack](../research_notes/Voice%20agent%20stack%20extended%20review/drafts/01_elevenlabs_stack.md) | ElevenLabs owns the speech and turn models and runs them over LiveKit media, a LiveKit SIP edge and three clouds |
| 2 | [Other hosted platforms](../research_notes/Voice%20agent%20stack%20extended%20review/drafts/02_hosted_platforms.md) | Hosted platforms fall into four shapes, and several pulled more of the stack in-house in late 2026 |
| 3 | [The open-source stack](../research_notes/Voice%20agent%20stack%20extended%20review/drafts/03_open_source_stack.md) | A fully open stack can be built today, but Gepard cannot be part of it |
| 4 | [Gepard and Pipecat](../research_notes/Voice%20agent%20stack%20extended%20review/drafts/04_gepard_integration.md) | Gepard connects through Pipecat's Cartesia service, but an interrupted reply leaves no trace in the conversation record |
| 5 | [Deploying models for inference](../research_notes/Voice%20agent%20stack%20extended%20review/drafts/05_deployment_inference.md) | Deploying the models: open-source servers behind a CPU bot tier, sized on latency under load |
| 6 | [Speech-to-text benchmarks](../research_notes/Voice%20agent%20stack%20extended%20review/drafts/06_benchmarks_asr.md) | Speech-to-text benchmarks, December 2026: Cohere Transcribe 2.0 is the best open recogniser, and no open model matches hosted streaming accuracy |
| 7 | [Text-to-speech benchmarks](../research_notes/Voice%20agent%20stack%20extended%20review/drafts/07_benchmarks_tts.md) | Text-to-speech benchmarks: open models match commercial systems on accuracy and speed, trail on voice quality, and Gepard has no independent result |
| 8 | [LLM benchmarks](../research_notes/Voice%20agent%20stack%20extended%20review/drafts/08_benchmarks_llm.md) | Gemma 4 31B and Qwen3.8 27B are the open LLMs to build on, and the benchmarks do not separate them for English |
| 9 | [Turn-taking and speech-to-speech benchmarks](../research_notes/Voice%20agent%20stack%20extended%20review/drafts/09_benchmarks_frontend_s2s.md) | Front-end and speech-to-speech benchmarks: open parts are good enough to deploy, and turn-taking is where an open cascade loses |
| 10 | [End-to-end benchmarks](../research_notes/Voice%20agent%20stack%20extended%20review/drafts/10_benchmarks_end_to_end.md) | End-to-end benchmarks: hosted platforms answer a phone caller in about 1.0 to 2.2 s, and no one has timed Gepard or a fully open stack over a phone line |
| 11 | [Indian-language speech-to-text](../research_notes/Voice%20agent%20stack%20extended%20review/drafts/11_indic_asr.md) | Indian-language speech-to-text: Indic-Transcribe and SraVaani 1.5 lead offline, Maya Transcribe is the per-turn pick for Hindi, SraVaani-live and Nemotron lead streaming |
| 12 | [Indian-language text-to-speech](../research_notes/Voice%20agent%20stack%20extended%20review/drafts/12_indic_tts.md) | Text-to-speech for Indian languages: Maya 2 Native leads the open field, and Gepard has no usable Indian-language voice yet |
| 13 | [Engineering for Indian languages](../research_notes/Voice%20agent%20stack%20extended%20review/drafts/13_indic_engineering.md) | Indian-language voice agents fail on script, spoken numbers, phone audio and turn-taking before they fail on models |
| 14 | [Latency, cost, bottlenecks, things to avoid and risks](../research_notes/Voice%20agent%20stack%20extended%20review/drafts/14_cost_latency_bottlenecks_risks.md) | Latency, cost, bottlenecks and risks: over a second on a phone, and own GPUs beat API prices only on capacity nobody has measured |
