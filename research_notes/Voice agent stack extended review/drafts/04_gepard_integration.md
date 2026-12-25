## Gepard connects through Pipecat's Cartesia service, but an interrupted reply leaves no trace in the conversation record

Gepard is an open-weight text-to-speech (TTS) model from nineninesix.ai and the TTS layer chosen for this stack. Its reference server, `gepard-vllm`, imitates the Cartesia API, so Pipecat's existing `CartesiaTTSService` connects to it by changing one URL, and audio, end of turn and barge-in cancellation all work by code reading and a protocol mock. The earlier edition's headline, "no new code", holds only that far. **The Gepard server never sends word timestamps**, which Pipecat's Cartesia WebSocket service depends on to record what the bot said, so **a reply that the caller interrupts is not recorded at all, including the part the caller heard**. Two workarounds were tested on CPU and each has a cost: the HTTP service records sentence by sentence but does not stream audio inside a sentence, and a five-line subclass keeps streaming but records sentences before they are heard. Three further corrections matter for planning. **The hosted API costs $15 per million characters, not $5**, and now runs a different, natively 48 kHz engine, so hosted trials no longer predict how the open weights behave. **Every performance and quality figure is the vendor's own**: first audio is 47 ms for a single stream on a 96 GB card and 342 ms at 128 streams, and no other GPU has a published load test. And **the deployment is not open source end to end**: the weights are Apache-2.0, the NVIDIA codec they cannot produce audio without is under the NVIDIA Open Model License, and the server repository has no licence file.

Nothing in this section was run on a GPU. The Pipecat side was read in the local checkout at `/home/user/pipecat`, whose source is at the 1.11.0 level; upstream Pipecat reached 1.19.0 on 17 December 2026, eight minor releases ahead, with the same Cartesia wire protocol and no Gepard service. The Gepard side was read from the vendor's three repositories, cloned at fixed commits and not executed, and from vendor pages opened on 25 December 2026. The behavioural results come from **a CPU mock**: a small WebSocket and HTTP stand-in that reproduces the message behaviour read in the server's source (audio chunks, one `done` message per turn, errors, no timestamps), against which Pipecat's real `CartesiaTTSService` and `CartesiaHttpTTSService` were run. The mock shows what Pipecat does with that protocol. It is not a test of the real Gepard server, of timing or of audio quality. The mock scenarios were run twice, during the review and again while this section was written, with the same results.

| Short name or label | Meaning in this section |
|---|---|
| `tts.py` | `/home/user/pipecat/src/pipecat/services/cartesia/tts.py` (both Cartesia services) |
| `tts_service.py` | `/home/user/pipecat/src/pipecat/services/tts_service.py` (base class of every TTS service) |
| `base_output.py` | `/home/user/pipecat/src/pipecat/transports/base_output.py` (output transport) |
| `server.py`, `config.py`, `voices_store.py`, `engine/engine.py`, `Dockerfile`, `setup.sh`, `docker-compose.yml`, `README.md`, `bench/BENCHMARKING.md` | Files in [gepard-vllm](https://github.com/nineninesix-ai/gepard-vllm) at commit `c2c20b4` (6 July 2026, still the tip of `main` on 25 December 2026) |
| **Read** | Read in source code, a licence text or a vendor page. It states what the code or page says, not that it was run |
| **Vendor-measured** | Measured by nineninesix.ai on its own hardware or against its own API. No independent reproduction exists |
| **Mock** | Observed on CPU with Pipecat's real services against the stand-in server |
| **Unmeasured**, **Untested** | Stated by the vendor, or deduced here, without a measurement |

### Fact sheet: a 556M-parameter open-weight model whose figures are all the vendor's own

Gepard fills the TTS layer only; the stack still needs separate speech-to-text, language and turn-detection models. The table replaces the earlier edition's fact sheet. Licences, the hosted API and capacity are expanded in their own tables below.

| Property | Value (December 2026) | Source | Confidence |
|---|---|---|---|
| Maker | nineninesix.ai (Nineninesix, Inc; the team behind KaniTTS). The name stands for "GEnerative, Prosody-aware, Autoregressive text-to-speech model for Realtime Dialogue" | [Gepard 1.0 card](https://huggingface.co/nineninesix/gepard-1.0), [arXiv 2609.04222](https://arxiv.org/abs/2609.04222) | High (read) |
| Versions | **Gepard 1.0**: Hugging Face repository created 22 June 2026; paper v1 dated 4 July 2026. **Gepard 1.1**: repository created 5 September 2026, last modified 10 September 2026; the vendor calls it "a robustness release, not a quality release"; 28 of 296 tensors differ from 1.0. No newer release: neither repository has changed since 10 September | [Gepard 1.0 card](https://huggingface.co/nineninesix/gepard-1.0), [Gepard 1.1 card](https://huggingface.co/nineninesix/gepard-1.1), [HF API gepard-1.1](https://huggingface.co/api/models/nineninesix/gepard-1.1), [arXiv 2609.04222](https://arxiv.org/abs/2609.04222) | High (read). The arXiv identifier reads as a September number while the page shows a 4 July 2026 submission. The cause is unknown, so the identifier and the date are given together |
| Architecture | About 555.7M parameters. Autoregressive, decoder-only: a 14-layer Qwen3.5 backbone (hidden size 1024, 8 heads), 32 audio heads and a stop head | [Gepard 1.0 card](https://huggingface.co/nineninesix/gepard-1.0); `README.md` L18-19; `config.py` L40-44 | High (read) |
| Audio codec | NVIDIA NeMo NanoCodec: 22.05 kHz, 21.5 frames per second, 1.89 kbps. The model emits codec frames and the codec turns them into audio, so no Gepard build produces sound without it, and a fine-tune must use the codec it was trained with | [Gepard 1.0 card](https://huggingface.co/nineninesix/gepard-1.0), [NanoCodec card](https://huggingface.co/nvidia/nemo-nano-codec-22khz-1.89kbps-21.5fps); `config.py` L75-80 | High (read) |
| Relationship to vLLM | Design rule: run "on a standard vLLM engine without modifying the source of its compute kernels". The server is not stock vLLM usage: it registers a custom model class, patches the worker's forward call, runs the codec inside the engine process and forces `VLLM_ALLOW_INSECURE_SERIALIZATION=1`. It is tied to vLLM 0.23.0; current vLLM is 0.35.0 (8 December 2026) | [arXiv 2609.04222](https://arxiv.org/abs/2609.04222); `server.py` L9-11, L52-57, L144-153; `engine/engine.py` L66-106; `Dockerfile` L39; [vLLM releases](https://github.com/vllm-project/vllm/releases) | High (read) |
| Licence, weights | Apache-2.0 for 1.0 and 1.1; not gated | [1.0 files](https://huggingface.co/nineninesix/gepard-1.0/tree/main), [1.1 files](https://huggingface.co/nineninesix/gepard-1.1/tree/main) | High (read) |
| Licence, codec | NVIDIA Open Model License, not Apache-2.0; commercial use allowed on conditions | [NVIDIA licence PDF](https://developer.download.nvidia.com/licenses/nvidia-open-model-license-agreement-june-2024.pdf), [NanoCodec card](https://huggingface.co/nvidia/nemo-nano-codec-22khz-1.89kbps-21.5fps) | High for the text read; which version of the licence governs is unresolved |
| Licence, server code (`gepard-vllm`) | **No licence file** | File listing of the cloned [gepard-vllm](https://github.com/nineninesix-ai/gepard-vllm) repository | High (read) |
| Licence, other code (`gepard-inference`, `gepard-train`) | Apache-2.0, each with `LICENSE` and `NOTICE` files | [gepard-inference](https://github.com/nineninesix-ai/gepard-inference), [gepard-train](https://github.com/nineninesix-ai/gepard-train) | High (read) |
| Languages, open weights | English (US, UK), Spanish (Mexico), Portuguese (Brazil), Dutch. The card says quality "is strongest in English" | [Gepard 1.0 card](https://huggingface.co/nineninesix/gepard-1.0), [Gepard 1.1 card](https://huggingface.co/nineninesix/gepard-1.1) | High (read) |
| Languages, hosted API | 45 voices across 14 language tags; the additions are `en-SG`, `id-ID`, `ms-MY`, `fil-PH`, `th-TH`, `vi-VN`, `km-KH`, `lo-LA` and `my-MM`. No Indian language. The marketing page still says "23 languages" and nothing explains that number | [hosted voices doc](https://docs.nineninesix.ai/api-reference/voices.md), [/tts page](https://www.nineninesix.ai/tts) | High for the docs; the "23" is unexplained |
| Voice cloning | Zero-shot from a few seconds of reference audio; a stored voice is a speaker prefix of about 32 KB. **Speaker similarity 0.585 against 0.79 to 0.87 for the six other models in the vendor's table** (Seed-TTS-eval, 1,088 prompts); unchanged in 1.1. One launch-thread user: "its get the tone (male or female) but not a real near similar voice" | [Gepard 1.0 card](https://huggingface.co/nineninesix/gepard-1.0), [Gepard 1.1 card](https://huggingface.co/nineninesix/gepard-1.1), [Reddit launch thread](https://www.reddit.com/r/LocalLLaMA/comments/1uq10cw/gepard_06b_streaming_tts_built_for_realtime/) (November reading) | Vendor-measured; the weakest result in the vendor's own table |
| Accuracy and naturalness, 1.0 | Seed-TTS-eval: word error rate (WER) 0.036, against 0.015 to 0.022 for five of the six comparison models and 0.063 for Chatterbox; UTMOS 2.64; NISQA 4.25, the best in the table. The 1.1 card says 1.1 "was not re-run on Seed-TTS-eval". Naturalness scores are predicted by models, not rated by listeners | [Gepard 1.0 card](https://huggingface.co/nineninesix/gepard-1.0), [Gepard 1.1 card](https://huggingface.co/nineninesix/gepard-1.1) | Vendor-measured |
| Robustness, 1.0 to 1.1 | Vendor benchmark of 63,000 utterances, 2 September 2026: unusable outputs 88 to 12; catastrophic outputs 3.13% to 2.97%; truncated clips 595 to 557; runaway clips 200 to 188; end-to-end WER 0.0813 to 0.0773 (the row the vendor says to quote; the November notes recorded 0.0801 to 0.0772 from the same card). The benchmark has no digits, abbreviations or long text | [Gepard 1.1 card](https://huggingface.co/nineninesix/gepard-1.1) | Vendor-measured |
| WER by language, 1.1 | `en-US` 0.0675, `es-MX` 0.0760, `nl-NL` 0.0626, `pt-BR` 0.1510 (2.05 times the human-recording anchor) | [Gepard 1.1 card](https://huggingface.co/nineninesix/gepard-1.1) | Vendor-measured |
| Controls | None for speed, emotion or pronunciation in the self-hosted server. Sampling temperature is set server-side (0.3 by default), with no per-request control. No text normalisation: "Gepard has no text frontend" | `config.py` L88-91; [NEW_LANGUAGE_GUIDE](https://github.com/nineninesix-ai/gepard-train/blob/main/docs/NEW_LANGUAGE_GUIDE.md) | High (read) |
| Serving | `gepard-vllm`: FastAPI plus vLLM with the codec in the engine process; Cartesia-compatible `POST /tts/bytes` and WebSocket `/tts/websocket`; a Postgres voice store whose `voices` table must be created by hand. Docker image `ylankgz/gepard-vllm`, tags `2.0.0`, `2.1.0` and `latest` (equal to 2.1.0, 6 July 2026, about 11 GB) | `README.md` L64-78; `voices_store.py` L29-35, L53-55; [Docker Hub tags](https://hub.docker.com/r/ylankgz/gepard-vllm/tags) | High (read) |
| Output formats | Self-hosted WebSocket: 16-bit PCM only (`pcm_s16le`), at any sample rate, resampled from 22,050 Hz. Self-hosted HTTP: raw or WAV, `pcm_s16le` or `pcm_f32le`. mu-law and A-law exist only on the hosted API | `server.py` L204-216, L292-297, L444-454; [hosted AsyncAPI](https://docs.nineninesix.ai/api-reference/asyncapi.yaml) | High (read) |
| Speed and capacity | 47 ms first audio and 15 times real time for one stream on a 96 GB card; 342 ms first audio at 128 streams. Detail in the capacity tables | [BENCHMARKING.md](https://github.com/nineninesix-ai/gepard-vllm/blob/main/bench/BENCHMARKING.md) | Vendor-measured |
| Hosted price | **$15 per 1M characters**, read on 3 and 25 December 2026, which is about $0.012 per minute of speech at 800 characters per minute. The $5 minimum top-up buys 333,333 characters; 100,000 characters are free | [pricing page](https://www.nineninesix.ai/pricing), [docs changelog](https://docs.nineninesix.ai/changelog.md) | High for the current price; the date of the rise from $5 is unverified |
| Hosted tiers | 60 requests per minute and 5 concurrent streams by default; 600 and 25 after $50 of purchases; 6,000 and 100 by contacting sales. A request or WebSocket message is limited to 2,000 characters | [pricing page](https://www.nineninesix.ai/pricing), [rate limits](https://docs.nineninesix.ai/rate-limits.md), [docs changelog](https://docs.nineninesix.ai/changelog.md) | High (read) |
| Hosted API changes since November | New synthesis engine, natively 48 kHz; price up from $5; 45 voices in 14 language tags; 2,000-character limit; new sample rates. Detail in the hosted API table | [docs changelog](https://docs.nineninesix.ai/changelog.md), [hosted AsyncAPI](https://docs.nineninesix.ai/api-reference/asyncapi.yaml) | High for what the vendor pages say; not exercised, for lack of a key |
| Adoption | Gepard 1.0: 134 likes and 106,665 downloads on Hugging Face; 1.1: 4 likes and 603 downloads (25 December 2026). jambonz ships nineninesix as a built-in TTS vendor, and one team used Gepard, alongside another TTS model, to synthesise 6,186 training audio variants. No named production customer was found | Hugging Face listing; [jambonz post](https://www.nineninesix.ai/blog/jambonz-tts-vendor-gepard); [Mediform card](https://huggingface.co/Mediform/gemma4-12b-it-medivoice-baseline-omni-gepard-v1) | Read; downloads show interest, not production use |
| Maintenance | `gepard-vllm`: no commit since 6 July 2026 and no issues listed. `gepard-inference`: last commit 30 August 2026. `gepard-train`: 12 July 2026. No vendor blog post since 16 October 2026. The site tagline is now "Full-duplex voice agent and real-time text-to-speech", and a turn-detection model, Tyger, is in early access | git logs; [issues page](https://github.com/nineninesix-ai/gepard-vllm/issues); [blog index](https://www.nineninesix.ai/blog); [pricing page](https://www.nineninesix.ai/pricing) | High (read) |
| Framework plugins | None for Pipecat or LiveKit. The vendor documents the Cartesia-plugin route for both, and upstream Pipecat 1.19.0 has no Gepard or nineninesix service | `README.md` L316-330; upstream Pipecat clone at commit `7d96b51` (24 December 2026) | High (read) |

**No independent evaluation of Gepard exists.** It is not listed on TTS Arena v2, whose API was read on 25 December 2026 with 44 ranked models, or on the Artificial Analysis board, captured on 9 and 22 December 2026 ([TTS Arena](https://tts-agi-tts-arena-v2.hf.space/leaderboard), [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard)). No third-party benchmark, load test or production write-up was found, and no report of anyone running Gepard through Pipecat or LiveKit. The vendor is candid about this on its own latency post: "We built Gepard, so treat this as a vendor benchmark and check it" ([latency post](https://www.nineninesix.ai/blog/tts-latency-benchmark-websocket-2026)). Indian-language use is covered in the Indian-language section of this report; Gepard has no official Indian-language support and no benchmark in any Indian language.

### Only two of the three code repositories are licensed, and the codec is not Apache

This report's requirement is that every component be open source. Gepard meets it in part. The weights and two repositories are Apache-2.0. The codec is distributed under NVIDIA's own model licence, which permits commercial use on conditions. The server that makes Gepard usable from Pipecat carries no licence at all.

| Component | Licence as read | Status against an all-open-source requirement | Source |
|---|---|---|---|
| Gepard 1.0 and 1.1 weights | Apache-2.0; each repository has a `LICENSE` file; not gated | Meets it | [1.0 files](https://huggingface.co/nineninesix/gepard-1.0/tree/main), [1.1 files](https://huggingface.co/nineninesix/gepard-1.1/tree/main) |
| NanoCodec weights, required for any audio output | NVIDIA Open Model License Agreement. The Gepard card links the version dated 14 June 2024 | **Not Apache-2.0.** NVIDIA's own licence: commercial use and derivative models are allowed, with the conditions in the next table. An open-source-only policy has to accept or reject these terms explicitly, because the codec cannot be swapped without retraining | [NVIDIA licence PDF](https://developer.download.nvidia.com/licenses/nvidia-open-model-license-agreement-june-2024.pdf), [NanoCodec card](https://huggingface.co/nvidia/nemo-nano-codec-22khz-1.89kbps-21.5fps) |
| `gepard-vllm`, the Cartesia-compatible server | **No `LICENSE` or `NOTICE` file** at commit `c2c20b4` | **Unstated.** The code is public but no licence grants the right to modify or redistribute it. Ask the vendor before shipping a modified server; the hardening steps below modify it | File listing of the cloned [gepard-vllm](https://github.com/nineninesix-ai/gepard-vllm) repository |
| `gepard-inference`, the reference PyTorch runner | Apache-2.0, with `LICENSE` and `NOTICE` files | Meets it. The vendor says this runner "isn't tuned for throughput" | [gepard-inference](https://github.com/nineninesix-ai/gepard-inference), [NOTICE](https://github.com/nineninesix-ai/gepard-inference/blob/main/NOTICE), [Gepard 1.0 card](https://huggingface.co/nineninesix/gepard-1.0) |
| `gepard-train`, the training and fine-tuning pipeline | Apache-2.0, with `LICENSE` and `NOTICE` files | Meets it | [gepard-train](https://github.com/nineninesix-ai/gepard-train) |
| Docker image `ylankgz/gepard-vllm` | Built from the unlicensed server repository; downloads the model and codec at start-up | Inherits the server's unstated licence. An image that bundles the codec weights is a redistribution and needs NVIDIA's notice file | `Dockerfile` L55-61; `config.py` L79-80; [NVIDIA licence PDF](https://developer.download.nvidia.com/licenses/nvidia-open-model-license-agreement-june-2024.pdf) |
| Hosted API at `api.nineninesix.ai` | Commercial service | Not open source, and no longer the open model | [docs changelog](https://docs.nineninesix.ai/changelog.md) |

The codec licence text was read for this edition; the earlier edition had not reviewed it. The reading below is not legal advice. It supports serving speech commercially from a self-hosted Gepard, and it leaves two clauses for counsel: the right to update the agreement unilaterally, and the indemnity.

| Term | What the June 2024 text says | Why it matters here |
|---|---|---|
| Commercial use | "Models are commercially useable" | Paid voice-agent traffic is permitted |
| Derivative models | "You are free to create and distribute Derivative Models" | Fine-tunes that reuse the codec are permitted |
| Outputs | NVIDIA "does not claim ownership to any outputs" | NVIDIA makes no claim on the generated speech |
| Grant | "perpetual, worldwide, non-exclusive, no-charge, royalty-free", and revocable if the licensee files copyright or patent litigation over the model (sections 2.1 and 2.2) | The grant ends if the operator sues over the model |
| Unilateral update | NVIDIA "may update this Agreement to comply with legal and regulatory requirements at any time"; the licensee must comply or stop using the model (section 2.1) | For counsel: the terms can change after deployment |
| Redistribution | Pass on the agreement and a "Notice" file reading "Licensed by NVIDIA Corporation under the NVIDIA Open Model License" (section 3.1) | Applies to any image or bundle that contains the codec weights. Running a service does not redistribute |
| Prohibited use | Use in violation of law, naming illegal surveillance and biometric processing without consent (section 2.3) | Relevant to cloning a voice without consent |
| Indemnity | The licensee indemnifies NVIDIA for third-party claims arising from its use (section 7) | For counsel |
| Law, venue, export | Delaware law, Santa Clara courts (section 9); export-control compliance (section 10) | Noted for counsel |
| Guardrail clause | Absent from the June 2024 version. The current web text, last modified 24 October 2025, ends the licence automatically if a safety guardrail is bypassed without a substantially similar replacement | **Which version governs the codec is unresolved.** The Gepard card links the June 2024 PDF ([web text](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-open-model-license/)) |

### The hosted API is no longer the open model

The hosted API changed between the two editions of this report. The docs changelog carries no dates, so the day of the change is unknown. The vendor's older blog posts still quote $5, as does a LinkedIn post of 2 September 2026, and the changelog says the new price applies to new top-ups while existing credits keep their value, so this is a price rise and not a misreading of the page ([blog index](https://www.nineninesix.ai/blog), [LinkedIn](https://linkedin.com/company/nineninesixai), [docs changelog](https://docs.nineninesix.ai/changelog.md)). A team that prototypes on `api.nineninesix.ai` and later self-hosts the open weights gets different voices, different languages, a different native sample rate and different length limits. The vendor's hosted latency figures date from August 2026 and predate the engine change. Every row below is a reading of the vendor's own pages; none was exercised with an API key.

| Area | Reading on 17 November 2026 | Reading on 25 December 2026 | Source |
|---|---|---|---|
| Price | $5 per 1M characters on the pricing page, although the marketing page already said "~17 hours of audio for $15" | $15 per 1M characters. Applies to new top-ups; existing credits keep their value | [pricing page](https://www.nineninesix.ai/pricing), [docs changelog](https://docs.nineninesix.ai/changelog.md) |
| Engine | Assumed to be the open model | "`gepard-1.0` now runs on a new engine … Library voices keep their ids but sound different". "The model is natively 48 kHz" | [docs changelog](https://docs.nineninesix.ai/changelog.md), [hosted AsyncAPI](https://docs.nineninesix.ai/api-reference/asyncapi.yaml) |
| Model ids | `gepard-1.0` | Still only `gepard-1.0`. There is no hosted 1.1 | [hosted AsyncAPI](https://docs.nineninesix.ai/api-reference/asyncapi.yaml) |
| Voices | 4 languages | 45 voices, 14 language tags, adding Southeast Asian languages and Singapore English | [hosted voices doc](https://docs.nineninesix.ai/api-reference/voices.md) |
| Length limit | About 46.5 s of predicted audio per request | 2,000 characters per request or WebSocket message | [docs changelog](https://docs.nineninesix.ai/changelog.md) |
| Formats | 8,000, 16,000 and 22,050 Hz | Adds 24,000, 44,100 and 48,000 Hz; `pcm_s16le`, `pcm_mulaw`, `pcm_alaw` | [hosted AsyncAPI](https://docs.nineninesix.ai/api-reference/asyncapi.yaml) |
| Cancel | Silent | Optional `?cancel_ack=true` returns `done` with `cancelled: true` | [hosted AsyncAPI](https://docs.nineninesix.ai/api-reference/asyncapi.yaml) |
| Word timestamps | Undocumented | "No `flush_done`, no word/phoneme timestamps (`add_timestamps` is accepted but inert)" | [hosted AsyncAPI](https://docs.nineninesix.ai/api-reference/asyncapi.yaml) |

### First audio is 47 ms for one stream and 342 ms at 128, and only a 96 GB card has been load-tested

Three terms recur. Time to first audio is the delay between sending text and receiving the first audio bytes; the vendor's tool calls it TTFB. Real-time factor (RTF) is generation time divided by audio duration for one stream, so a value below 1 means a stream is produced faster than it plays. A stream is one sentence being synthesised, not one phone call. A call synthesises only while the bot is speaking, so concurrent calls exceed concurrent streams, but simultaneous turn starts are what set the worst-case latency.

The earlier edition quoted "46 to 50 ms" and "up to 256 streams" side by side. The vendor's own benchmark file shows they are opposite ends of one curve. **At 256 streams each stream runs slower than real time** (RTF 1.18), so audio arrives more slowly than it plays: 256 is an admission ceiling and a batch-throughput figure, not a live-call capacity. The vendor's rule is to operate at the highest concurrency where median RTF stays below about 0.7 to 1.0, which on the 96 GB card is about 128 streams, and its paper gives "64-128 streams per GPU" as the optimal range ([arXiv 2609.04222](https://arxiv.org/html/2609.04222)). At that upper end first audio is 342 ms at the median and 611 ms at the 99th percentile. The published sweep has no point between 1 and 128 streams, so the number of streams a card sustains inside a first-audio budget of about 100 ms is unknown and has to be measured.

| GPU | Serving path | Concurrent streams | First audio, p50 / p90 / p99 | RTF, p50 / p90 / p99 | Aggregate throughput | Who measured | Source |
|---|---|---|---|---|---|---|---|
| RTX PRO 6000, 96 GB | `gepard-vllm`, over an SSE endpoint that the public server does not have | 1 | 47 / 48 / 48 ms | 0.068 / 0.068 / 0.068 | 14.7 times real time | Vendor | [BENCHMARKING.md](https://github.com/nineninesix-ai/gepard-vllm/blob/main/bench/BENCHMARKING.md) section 4 |
| Same | Same | 128 | **342 / 434 / 611 ms** | 0.623 / 0.678 / 0.729 | 187.0 times | Vendor | Same |
| Same | Same | 256 | **716 / 1,807 / 1,818 ms** | 1.181 / 1.332 / 1.437 | 211.2 times (the vendor blog says about 204 times) | Vendor | Same; [vLLM blog](https://www.nineninesix.ai/blog/why-gepard-runs-on-vllm) |
| "Server-class GPU", not named | Paper and blog, SSE streaming | 1 | 46 ms | 0.067 | About 15 times | Vendor | [vLLM blog](https://www.nineninesix.ai/blog/why-gepard-runs-on-vllm), [arXiv 2609.04222](https://arxiv.org/html/2609.04222) |
| RTX 5090, 32 GB | Not stated | 1 | "~50 ms" | Not stated | "~25× real time" on the model card; "~20x" in the launch post. The two conflict | Vendor | [Gepard 1.0 card](https://huggingface.co/nineninesix/gepard-1.0), [X post](https://x.com/defoemark/status/2074568033092161852) |
| RTX 4090, 24 GB | Vendor's hosted production, by its own statement | Not stated | 68.7 ms p50, 85.8 ms p90, 104.8 ms worst, on Coval's harness; 30 samples | Not stated | Not stated | Vendor, against its own API, 25 August 2026, before the engine change. The network round trip was removed for Gepard only, which the vendor says "flatters us" | [Coval post](https://www.nineninesix.ai/blog/gepard-coval-tts-leaderboard) |
| Hosted API, hardware not stated | WebSocket from AWS us-west-1 | 1; 10 samples per text length | Median 49.4, 50.1 and 49.9 ms for short, medium and long text; p95 55.4, 52.4 and 69.8 ms | Not stated | Not stated | Vendor, 18 August 2026, before the engine change | [latency post](https://www.nineninesix.ai/blog/tts-latency-benchmark-websocket-2026) |
| One RTX 5090 | vLLM-Omni Gepard backend (Apache-2.0) with the unmerged speed-up in PR #12727; the backend itself is on the main branch, where first packet is 409 to 478 ms at 1 stream | 1 / 4 / 16 | 190 ms / 430 ms / 5.6 s to first packet | 0.19 / 0.54 / 1.73 | Not stated | Pull-request author; the open-source stack section covers this route | [vllm-omni PR #12727](https://github.com/vllm-project/vllm-omni/pull/12727) |

The vendor's tuning guide adds starting configurations for smaller cards. It calls them "starting points to validate", "not guarantees", and only the first row has measurements behind it, on the 96 GB card. No load test of `gepard-vllm` on a 16, 24, 32 or 48 GB card was found from the vendor or anyone else; the one third-party page found is a GPU-rental calculator that estimates memory and tests nothing ([Spheron page](https://www.spheron.network/tools/gpu-recommender/nineninesix/gepard-1.0)).

| GPU class | `TTS_MAX_NUM_SEQS` (stream ceiling) | `TTS_GPU_MEMORY_UTILIZATION` | `TTS_CODEC_MAX_DECODE_BATCH` | Memory vLLM reserves at that setting (arithmetic) | Vendor note | Status |
|---|---|---|---|---|---|---|
| RTX PRO 6000 or A100-80 (48 GB and above) | 256 | 0.82 | 32 | About 79 GB of 96; 66 GB of 80; 39 GB of 48 | "the shipped config (measured)" | Measured on the 96 GB card only |
| RTX 5090 (32 GB) | 128 to 192 | 0.84 | 16 to 24 | About 27 GB | VRAM is the limit, not compute; keep at least 4 GB of codec headroom | Unmeasured |
| RTX 4090 or 3090 (24 GB) | 64 to 128; the worked example uses 96 | 0.82 | 16 | About 19.7 GB | "less compute → higher RTF, earlier knee. Start at 64" | Unmeasured |
| 16 GB (RTX 4080, A4000) | 32 to 64 | 0.80 | 8 | About 12.8 GB | "tight" | Unmeasured |

Source for the table: [BENCHMARKING.md](https://github.com/nineninesix-ai/gepard-vllm/blob/main/bench/BENCHMARKING.md) section 7.

**The "about 80 GB" requirement in the README is a default fraction, not a need.** `TTS_GPU_MEMORY_UTILIZATION` defaults to 0.82 and is handed to vLLM, which pre-allocates that fraction of whatever card it runs on: 0.82 of 96 GB is 79 GB, and on a 24 GB card the same default reserves about 19.7 GB. The model's fixed cost is under 5 GB by the vendor's figures. The rest of the reservation is cache for concurrent streams, and the vendor adds that because streams are short "the practical limit is usually compute, not KV".

| Setting or cost | Default or size | What it really means | Source |
|---|---|---|---|
| `TTS_GPU_MEMORY_UTILIZATION` | 0.82 | Fraction of the card's total memory that vLLM takes for weights and stream cache, whatever the model needs. The remaining 18% is the only memory the codec can use | `config.py` L139-159; `server.py` L133-141; `README.md` L37-39 |
| Fixed model cost | Weights about 1.3 GB, codec about 2 GB, CUDA-graph pools about 1.5 GB | Under 5 GB before any stream runs | [BENCHMARKING.md](https://github.com/nineninesix-ai/gepard-vllm/blob/main/bench/BENCHMARKING.md) section 6 (vendor figures) |
| `TTS_MAX_NUM_SEQS` | 256 | Ceiling on concurrent streams; also sizes per-stream buffers. It admits streams; it does not make them fast | `config.py` L129 |
| `TTS_CODEC_MAX_DECODE_BATCH` | 32 | Caps the codec's decode batch so that its memory peak stays at 1.5 to 2 GB. Uncapped at 256 streams the codec spiked about 14 GiB and ran out of memory on the vendor's 94 GiB card | `config.py` L139-159 |
| `TTS_CUDAGRAPH_MODE` | `FULL` | `NONE` is the slower fallback for a card or driver that misbehaves | `engine/engine.py` L55-60; [BENCHMARKING.md](https://github.com/nineninesix-ai/gepard-vllm/blob/main/bench/BENCHMARKING.md) section 5 |
| Sharing the GPU with another model | Not supported by default | vLLM's fraction is of total visible memory, per process, and "does not account for memory another process holds". Putting Gepard beside an LLM means lowering both the fraction and the stream ceiling and measuring again. A single 48 GB card with Gepard capped at 8 to 10 GB fits on paper and is untested | [NVIDIA single-GPU reference](https://github.com/NVIDIA-AI-Blueprints/nemotron-voice-agent/blob/main/.agents/skills/nemotron-voice-agent-deploy/references/single-gpu.md); deduction |

Two other vendor hardware statements conflict with each other on their face: the README asks for Hopper- or Blackwell-class chips, while a vendor blog post says production runs on an older RTX 4090. The README line turns out to describe the shipped build, and the RTX 4090 claim cannot be checked.

| Vendor statement | What it means | Status |
|---|---|---|
| "NVIDIA GPU, CUDA 13+, compute capability sm_120 — Hopper (H100) and Blackwell (B200 / RTX 50-series) class chips" (`README.md` L35-36) | It describes the shipped build, a CUDA 13.0.1 base image with matching wheels (`Dockerfile` L1-9), not a limit of the model. The same repository's tuning guide plans for older RTX 4090 and 3090 cards and calls the fallback on non-Blackwell cards "expected and fine". The `gepard-inference` repository installs CUDA 12.8 wheels, so the model does not need CUDA 13. `setup.sh` exits on a CUDA version below 13 (L20-27), so a host with an older toolkit must use the Docker image or edit the script | Read; no run on an older card is reported anywhere |
| "Production serves that from a single RTX 4090" ([Coval post](https://www.nineninesix.ai/blog/gepard-coval-tts-leaderboard)) | Consistent with the 24 GB starting configuration, but no RTX 4090 measurement is published, and the statement predates the hosted engine change | Vendor claim; could not verify |

**The vendor's concurrency numbers cannot be reproduced with the published code.** The benchmark script posts to `http://localhost:8000/v1/audio/speech` with `"stream_format": "sse"` (`bench/bench_e2e_concurrency.py` L51, L126), a route the public `server.py` does not serve, and the results file the guide cites is not in the repository. Sizing the TTS tier therefore needs a WebSocket load driver written for the purpose, which is the second test in the GPU table at the end of this section. Three operational facts also bear on capacity. Start-up takes about 60 s on first launch and 25 s warm, after the model download (`README.md` L109-111). The engine runs as a child process that holds the GPU memory and can outlive the server, which is why the vendor's compose file runs an init process (`README.md` L115-124; `docker-compose.yml` L31-34). And the hosted API's default of 5 concurrent streams is a cap of its own: it rises to 25 only after $50 of purchases ([pricing page](https://www.nineninesix.ai/pricing)).

### Field by field, the Cartesia protocol works except for timestamps, voice changes and one error path

Pipecat's WebSocket service sends one JSON message per sentence. This is the message the local checkout builds for the recipe at the end of this section (`tts.py` L509-548), captured by instantiating the service on CPU:

```json
{"transcript": "Hello.", "continue": true, "context_id": "c1", "model_id": "gepard-1.0",
 "voice": {"mode": "id", "id": "<voice-uuid>"},
 "output_format": {"container": "raw", "encoding": "pcm_s16le", "sample_rate": 22050},
 "add_timestamps": true, "use_normalized_timestamps": false, "max_buffer_delay_ms": 0, "language": "en"}
```

The first table covers what Pipecat sends over the WebSocket and the second what the server sends back. "Works" means the two sides agree by code reading, confirmed in the mock where the mock exercises it. "Ignored" means the server accepts the field and does nothing with it. "Breaks" means a feature that Pipecat's Cartesia service provides does not function. Upstream Pipecat 1.19.0 adds `accent` and `normalization` request fields and an optional `end` list in timestamps; the server ignores unknown fields, so both tables hold for 1.19.0 as well.

| What Pipecat sends | Pipecat behaviour (`tts.py`, `tts_service.py`) | Gepard server behaviour (`server.py`) | Verdict |
|---|---|---|---|
| Endpoint | `url=` constructor argument (`tts.py` L252) | `/tts/websocket` (L357) | Works |
| `X-API-Key` and `Cartesia-Version: 2026-03-01` headers, plus `extra_headers` | Always sent (`tts.py` L582-589) | Never read; the server has no authentication | Ignored. Anyone who reaches the port can use the server |
| `transcript` | One sentence per message | Stripped and queued per context; each message is a separate generation (L457-460, L390-399) | Works. Prosody resets at every sentence |
| `context_id` | One id reused for every sentence of a turn (`tts_service.py` L190, L528-535) | One worker and one queue per context; several contexts run at once (L381-413) | Works |
| `continue: true` | On every sentence | More text is expected | Works |
| `transcript: ""` with `continue: false` | Sent once at the end of the turn (`tts.py` L632-644; `tts_service.py` L738-744) | Queues an end marker; `done` follows when the queued sentences finish (L394-396, L461-463) | Works. One `done` per turn, as Pipecat expects |
| `cancel: true` | Sent for each open context on interruption (`tts.py` L615-621; `tts_service.py` L1051-1054) | Cancels that context's task and frees its GPU slot; sends nothing back (L415-435) | Works. Pipecat does not wait for an acknowledgement |
| `model_id` | From settings; the default is `sonic-3.6` (`tts.py` L331) | Not read; the served model comes from `TTS_MODEL_PATH` (`config.py` L79) | Ignored. `gepard-1.0` is cosmetic when self-hosting |
| `voice` as `{"mode": "id", "id": …}` | From settings (`tts.py` L516-518) | Missing or `"default"` gives the built-in voice; anything else must be a UUID stored in Postgres (L280-289, L348-354; `voices_store.py` L29-35) | Works. Voice names are not accepted |
| A new `voice` in mid-session | Flushes the context and sends the new id (`tts.py` L646-682) | The voice is resolved once per connection, from the first message (L375-379, L437-455) | **Breaks.** The new voice is silently ignored until the socket reconnects |
| `output_format.encoding` | Constructor argument; default `pcm_s16le` (`tts.py` L255) | Only `pcm_s16le`; anything else returns an error and closes the socket (L445-450) | Works at the default. **Breaks** for `pcm_mulaw` or any other encoding |
| `output_format.sample_rate` | The service's `sample_rate`, else the pipeline's output rate, 24,000 Hz by default (`tts_service.py` L604; `/home/user/pipecat/src/pipecat/pipeline/worker.py` L196) | Any integer; each chunk is resampled separately from 22,050 Hz (L292-297, L451-454) | Works. Fixed for the life of the connection |
| `output_format.container` | `raw` | Not read on the WebSocket | Ignored |
| `add_timestamps: true`, `use_normalized_timestamps` | Always requested (`tts.py` L513) | Not read; the server has no timestamps message | **Breaks** the conversation record; see the next subsection |
| `max_buffer_delay_ms` | `0` in sentence mode (`tts.py` L396-398) | Not read; the server never buffers | Ignored; harmless |
| `language` | `"en"` by default | Not read on the WebSocket; the model infers language from the text and the voice | Ignored |
| `generation_config` (speed, volume, emotion), `pronunciation_dict_id` | Sent only if set | Not read | Ignored. No speed, emotion or pronunciation control |
| Cartesia markup in the text (`<spell>`, `<break>`, `<emotion>`) | Helper methods produce it (`tts.py` L421-445) | Not parsed; passed to the model as text | **Breaks**: expected to be read aloud or garbled; untested |
| One message per LLM token (`TextAggregationMode.TOKEN`) | Optional mode (`tts_service.py` L83-97) | Each message is its own generation | **Breaks**: every token would become a separate utterance. By code reading; not run |
| A very long sentence | No limit in Pipecat | `TTS_MAX_TOKENS=1000` frames, about 46.5 s of audio per sentence (`config.py` L90) | Works up to about 46 s; longer audio is cut |

| What the server sends back | Pipecat handling (`tts.py` L684-727) | Gepard server (`server.py`) | Verdict |
|---|---|---|---|
| `chunk` | Decoded as 16-bit PCM at the service sample rate (L706-713) | `{"type": "chunk", "context_id", "data"}` with base64 PCM (L398-399) | Works |
| `done` | Ends the context (L690-693) | Sent once, after the end-of-turn marker (L395) | Works |
| `timestamps` | Drives one text frame per word (L694-705) | Never sent | **Breaks** the conversation record |
| `flush_done` | Ignored by Pipecat (L719-725) | Never sent | No effect |
| `error` with a `context_id` | Stops the context and pushes a non-fatal error (L714-718) | Sent when a generation raises (L402-403) | Works |
| `error` without a `context_id` | Every message is indexed with `msg["context_id"]` before its type is read (L687), so this raises `KeyError` | Sent for an unknown voice or an unsupported encoding, after which the server closes the socket (L440-450); also when the engine is not ready (L370-373) | **Breaks** error reporting: Pipecat logs `error receiving messages: 'context_id'` and reconnects, and the real cause never reaches the application |
| Idle socket | Reconnects when the socket closes (L729-735) | No idle timeout in `server.py` | No issue in code; long-idle behaviour is untested |

The HTTP service against `POST /tts/bytes` has fewer moving parts and one structural limit.

| Item | Pipecat `CartesiaHttpTTSService` (`tts.py` L945-1016) | Gepard server (`server.py` L91-99, L188-236) | Verdict |
|---|---|---|---|
| URL | `{base_url}/tts/bytes`; `base_url` is a constructor argument (L799) | `/tts/bytes` | Works |
| Body | `model_id`, `transcript`, `voice`, `output_format`, `language`; optionally `generation_config` and `pronunciation_dict_id` | Reads `transcript`, `voice` and `output_format`; accepts and ignores the rest | Works; `model_id` and `language` are ignored |
| Encoding and container | `pcm_s16le` and `raw` by default | `pcm_s16le` or `pcm_f32le`; `raw` or `wav`; anything else is HTTP 400 | Works at the defaults |
| Sample rate | The service's rate | The whole clip is resampled once | Works, and cleaner than per-chunk resampling |
| Streaming | Reads the whole response, then emits audio | Generates the whole sentence, then responds | **Breaks** streaming: first audio waits for the full sentence |
| Text frames | The base-class default `push_text_frames=True` applies (`tts_service.py` L153); one text frame follows each sentence's audio (`tts_service.py` L1325-1345) | Not applicable | Works, and does not depend on timestamps |
| Unknown voice | Any non-200 response becomes an error frame carrying the response body | HTTP 404 with a readable message | Works: `Cartesia API error (status 404): {"detail": "Voice 'bad' not found"}` in the mock |
| Interruption | No cancel request exists | The request runs to completion | **Breaks** cancellation: an interrupted sentence still uses its GPU time |

### Why an interrupted reply leaves no trace: Pipecat waits for word timings that Gepard never sends

Pipecat keeps a conversation record, the list of user and assistant messages that is sent to the language model on every turn. The assistant's side is built from text frames that the TTS service emits: each one that passes down the pipeline is appended to the bot's current message. Cartesia's own service reports the moment each word is spoken, and Pipecat uses those timings to release one text frame per word in step with playback. When a caller interrupts, the record then holds exactly the words spoken so far. Because of that design `CartesiaTTSService` switches off the simpler behaviour of releasing each sentence's text itself: `push_text_frames=False` is hard-coded at `tts.py` L364, and the comment at L323-327 gives the reason, that otherwise the text would enter the record "even if we're interrupted".

The Gepard server sends audio chunks, `done` and `error`, and nothing else. With no timings, Pipecat falls back to a catch-all: when the turn's `done` arrives, `_apply_force_complete` releases one text frame for every sentence not yet marked as spoken (`tts_service.py` L1695-1711). `done` arrives once per turn, so the text of every sentence is released together, after all of that turn's audio, and the output transport then holds those frames behind the queued audio (`base_output.py` L398-401, L657-663). If the caller interrupts first, the pending sentences are discarded (`tts_service.py` L1044) and no text frame is ever emitted.

The effect is specific. **After a barge-in, the bot's half of that turn is missing from the record**, so the language model writes its next reply as if the bot had said nothing, although the caller heard part of the answer; anything else built from the record has the same hole. Barge-in itself is not degraded: audio stops at the client, `cancel` reaches the server and the GPU slot is freed. Two smaller effects apply even to uninterrupted turns: the record is written only when the whole reply ends, and word-level captions or per-word progress events are unavailable. Upstream Pipecat 1.19.0 behaves the same way; it still hard-codes `push_text_frames=False` for this service.

These statements were tested as follows. A stand-in server on CPU sent four 100 ms audio chunks per sentence and one `done` per turn, with no timestamps, reproducing the message types and their order as read in `server.py`. Pipecat's services were driven with a two-sentence reply ("Hello there." and "How are you today?"), once to completion and once with an interruption. The mock has no transport, no real audio and no GPU, so it confirms the order and presence of frames, not timing.

| Service under test | Scenario | Frames out of the TTS service (CPU mock) | What it means for the record |
|---|---|---|---|
| Stock `CartesiaTTSService` | Turn completes | All audio, then the text frame for sentence 1, then the text frame for sentence 2, then end of turn | Correct, but written only at the end of the turn |
| Stock `CartesiaTTSService` | Interrupted 0.12 s into the turn | Two audio chunks, then the interruption. **No text frame at all.** `cancel` reaches the server | Nothing is recorded, not even the part that was heard |
| `CartesiaHttpTTSService` | Turn completes | Audio 1, text 1, audio 2, text 2, end of turn | Written sentence by sentence |
| `CartesiaHttpTTSService` | Interrupted while sentence 2 is being requested | Audio 1, text 1, then the interruption. Both requests reached the server | Sentence 1 is recorded; sentence 2 is not |
| Subclass with `_push_text_frames = True` | Turn completes | Text 1 and text 2 first, then all audio, then end of turn | Written before the audio exists |
| Subclass with `_push_text_frames = True` | Interrupted 0.12 s into the turn | Text 1, text 2, two audio chunks, then the interruption | **Both sentences are recorded although only 0.2 s of audio had been produced** |

No constructor option repairs the stock service. Three were tried or read.

| Option | Result | Evidence |
|---|---|---|
| `push_text_frames=True` | `TypeError: … got multiple values for keyword argument 'push_text_frames'`, because the service already passes that argument to its parent | Run in the local checkout; `tts.py` L361-370 |
| `reuse_context_id_within_turn=False` | Broken turn: no end-of-turn message is ever sent, each sentence waits for the 3 s context timeout, the end-of-response frame comes out before the second sentence, and the server's contexts are never closed | Mock; `tts_service.py` L159, L190 |
| `text_aggregation_mode=TextAggregationMode.TOKEN` | Not viable: each token would be synthesised as a separate utterance | Code reading; `server.py` L390-399 |

### Four integration options: the two tested workarounds trade streaming against an accurate record

The table compares the stock WebSocket service, the HTTP service, a small subclass and a service written for Gepard. The first three were run against the mock. The fourth has not been built; its row is a design reading of the server code.

| Option | Audio streams within a sentence | When the bot's text enters the record | Record after an interruption | Server-side cancel | New code | What else it gets right or wrong | Evidence |
|---|---|---|---|---|---|---|---|
| 1. Stock `CartesiaTTSService` | Yes, chunk by chunk | The whole turn at once, after all its audio | **Nothing from that turn** | Yes | None | Right: no code, low first-audio delay. Wrong: the error path hides the cause; no captions | Mock and code reading |
| 2. `CartesiaHttpTTSService` | **No.** The whole sentence is generated before any audio is returned | Each sentence, after that sentence's audio | Sentences finished before the interruption. The sentence in progress is left out | **No.** An interrupted sentence runs to completion on the GPU | None | Right: readable errors; one clean resampling pass. Wrong: first audio waits for a full sentence, at every sentence | Mock; the wait is unmeasured |
| 3. Subclass that sets `self._push_text_frames = True` | Yes | Each sentence as soon as it is sent, before its audio | **Every sentence sent so far, including ones the caller never heard** | Yes | Five lines, using a private attribute of the base class | Right: keeps streaming and cancel. Wrong: the record overstates; the attribute is internal, though it still exists upstream at 1.19.0 | Mock; untested against a real server |
| 4. A purpose-built Gepard TTS service | Yes, by design | Each sentence after its audio, by design | As option 2, by design | Yes, by design | A new service class to write, test and maintain | Can also surface the lost error, check the voice at start-up, reconnect on a voice change and stop sending Cartesia-only fields. At best sentence-level, because the server computes no word timings | None. Not built or tested |

**The evidence rules out option 1 wherever callers can interrupt, and it does not yet separate options 2 and 3.** Option 2 errs by omission, which is the direction Pipecat's own comments prefer: the base class releases sentence text after generation so that "if we are interrupted, the text is not added to the assistant context" (`tts_service.py` L1326-1332). By the same queueing rule a sentence interrupted during playback is dropped as well, since its text frame sits behind its audio in the output queue that an interruption clears (`base_output.py` L572-592, L657-663); the mock, which has no transport, covered only an interruption during the request. Option 2's price is latency. The first audio of every sentence waits for the whole sentence to be generated, which by arithmetic on the vendor's figures is about 0.2 s for a 3 s sentence at one stream (RTF 0.068) and about 1.9 s at 128 streams (RTF 0.62), against 47 ms and 342 ms when streamed. That arithmetic is not a measurement of the HTTP route. Option 3 errs by inclusion and keeps the latency. On this evidence option 2 is the conservative choice for a first deployment at low concurrency and option 3 the low-latency stopgap; the sixth GPU test below decides between them.

Option 4 is the only route to both streaming audio and a record aligned with what was played. The server already supports the mechanism: a message that carries text with `continue: false` ends its context after that one sentence and returns its own `done` (`server.py` L390-396, L457-463), so a dedicated service can give each sentence its own context and treat that `done` as the sentence boundary. Contexts run concurrently on the server (L381-388), so such a service must send sentences one at a time or accept several GPU slots per turn. None of this has been built, and upstream Pipecat offers no Gepard service to start from.

The subclass for option 3 follows. It constructs in the local checkout and matches the class used in the mock; it has not been run against a real server.

```python
from pipecat.services.cartesia.tts import CartesiaTTSService


class GepardStreamingTTSService(CartesiaTTSService):
    """Cartesia-protocol TTS for a server that sends no word timestamps."""

    def __init__(self, **kwargs):
        super().__init__(**kwargs)
        # Private attribute of TTSService (tts_service.py L302): release each
        # sentence's text when it is sent instead of waiting for word timings.
        self._push_text_frames = True
```

### Other protocol gaps: voice changes, a lost error, ignored controls, token streaming and telephony formats

Each row is a place where the Cartesia emulation or the server differs from what a Pipecat developer would assume. "Read" rows come from code; rows marked "Mock" were also observed against the stand-in server.

| Gap | What happens | Evidence | What to do |
|---|---|---|---|
| Voice change during a session | Pipecat sends the new voice id, but the server resolved the voice once, from the first message on the connection, and keeps using it without any error | Read: `tts.py` L646-682; `server.py` L375-379, L437-455 | Do not change the voice at runtime; reconnect instead |
| Unknown voice id on the WebSocket | The server sends an error without a `context_id` and closes. Pipecat raises `KeyError`, logs `error receiving messages: 'context_id'` and reconnects. The application sees only `TTS context … completed with no audio` after the 3 s timeout. The sentence text is still written to the record although nothing was spoken. After 3 silent contexts in a row the service is reported as permanently failed | Mock; `tts.py` L687; `tts_service.py` L169, L1786-1840 | Check the voice with `GET /voices/{id}` at start-up |
| Unsupported encoding; engine not ready | The same error without a `context_id`, so the same lost cause | Read: `server.py` L370-373, L445-450 | Keep the default encoding; send traffic only after `/health` returns 200 |
| Unknown voice id over HTTP | A readable 404 reaches the application. In the mock the text frame for the failed sentence was still emitted | Mock | Same start-up check |
| Generation failure in mid-sentence | The server's error carries the `context_id`, and Pipecat handles it normally | Read: `server.py` L402-403; `tts.py` L714-718 | Nothing |
| Ignored controls | `model_id`, `language`, `container`, `max_buffer_delay_ms`, `generation_config` and `pronunciation_dict_id` are not read. Sampling temperature is a server setting (0.3 by default), not a request field | Read: `server.py` L357-463; `config.py` L88-91 | Control the voice and the text; there is no speed, emotion or pronunciation setting |
| Cartesia markup | `<spell>`, `<break>` and `<emotion>` tags are passed to the model as text | Read; what is spoken is untested | Keep the tags out of the text sent to TTS |
| Token streaming | In token mode every LLM token is a separate message and so a separate utterance. Sentence aggregation is Pipecat's default, not a limit, but with Gepard it is the only usable mode | Read: `server.py` L390-399; `tts_service.py` L83-97 | Leave `text_aggregation_mode` at its default |
| Sentence handling | Sentences of a turn are generated one after another by one worker, each as an independent generation. Prosody resets at each boundary, and a slow first sentence delays the second | Read: `server.py` L390-399; `README.md` L359-361 | Nothing; it is the server's design |
| Output formats | The WebSocket emits only 16-bit PCM. HTTP adds 32-bit float and a WAV container. No mu-law or A-law | Read: `server.py` L204-216, L445-450 | Leave Pipecat's `encoding` at its default |
| Telephony at 8 kHz mu-law | Not available from the self-hosted server and not needed: Pipecat's telephony serializers convert PCM to mu-law themselves | Read: `/home/user/pipecat/src/pipecat/serializers/twilio.py` L16, L193. Call quality is untested | Request PCM and let the serializer encode |
| Resampling | The server resamples each streamed chunk on its own, with no filter state carried over, so joins at about 0.47 s and then every 4 s could click. Pipecat's output transport has a stateful resampler | Read: `server.py` L292-297; `base_output.py` L447-453, L610-618. Clicks are untested | Set `sample_rate=22050` and let Pipecat resample |
| Chunk size and barge-in | The first chunk is 10 frames, about 0.47 s of audio; later chunks are 86 frames, about 4.0 s. The vendor says large chunks commit "more audio before the server can react, so barge-in responsiveness is a separate question" | Read: `config.py` L100-111; [latency post](https://www.nineninesix.ai/blog/tts-latency-benchmark-websocket-2026) | Measure; both sizes are tunable |
| Length cap | A sentence is cut at 1,000 frames, about 46.5 s | Read: `config.py` L90 | Split long sentences before TTS |
| Very short replies | Text under 13 tokens is repeated in the prompt to stabilise generation. The vendor's sweep found 60 to 96% failures at 6 text tokens or fewer and under 5% from 13 tokens for familiar voices, which is why the fix exists | Read: `config.py` L55-68; vendor-measured: [MODEL_GUIDE](https://github.com/nineninesix-ai/gepard-train/blob/main/docs/MODEL_GUIDE.md) | Test one- and two-word replies such as "Yes." and "Sure." |
| No text normalisation | Digits, dates, currency and abbreviations go to the model as written, and the vendor's benchmark contains none | Read: [NEW_LANGUAGE_GUIDE](https://github.com/nineninesix-ai/gepard-train/blob/main/docs/NEW_LANGUAGE_GUIDE.md); [Gepard 1.1 card](https://huggingface.co/nineninesix/gepard-1.1) | Put a normaliser in front of TTS and test it on domain text |
| Voice store across replicas | Each process caches voices in memory. Deleting a voice on one replica does not remove it from another replica's cache | Read: `voices_store.py` L85-109 | Treat deletion as not immediate across replicas; GPU test 14 |
| Hosted API authentication | The WebSocket spec documents the `?api_key=` query parameter; the general authentication page says headers work. Pipecat sends an `X-API-Key` header | Read: [hosted AsyncAPI](https://docs.nineninesix.ai/api-reference/asyncapi.yaml). Untested: no key | Append `?api_key=…` to `url` if the header is refused |

### The reference server has no authentication; nine hardening steps come before any exposure

The vendor labels the server "configured to run behind an API gateway for testing" and lists its own hardening to-dos (`README.md` L365-387). The findings below were verified in the code at commit `c2c20b4`. One of the vendor's to-dos is stale: vLLM is pinned.

| # | Hardening step | Finding it addresses | Evidence |
|---|---|---|---|
| 1 | Never publish port 8000. Bind to localhost or a private network, and put a gateway or service mesh in front that enforces authentication (an API key or mutual TLS) and TLS | No authentication on any route, including cloning and deleting voices. The server listens on all interfaces in plain HTTP and WebSocket. The WebSocket handshake has no origin check | `server.py` L188, L357-360, L486, L521-543, L582; `README.md` L370-375 |
| 2 | At the gateway, expose only `/tts/websocket`, and `/tts/bytes` if used, to the bot processes. Keep `/voices*` on a separate admin path. Block `/debug/*`, or delete the route in a fork | `/debug/arm_profile` is always mounted and takes a caller-supplied output path, so an unauthenticated caller can make the GPU worker write a trace file to a path of their choosing and slow inference | `server.py` L546-560; `engine/engine.py` L229 |
| 3 | Enforce a body-size cap on `/voices/clone`, a message-size and text-length cap on TTS requests, and a per-client connection limit | The clone route reads the whole upload with no size limit. There is no text-length limit and no rate or concurrency limit per client, so one client can occupy every slot | `server.py` L457-463, L497; `config.py` L129; `README.md` L382-383 |
| 4 | Restrict or remove CORS. Browsers should never call this server directly | CORS allows any origin with credentials | `server.py` L76-82 |
| 5 | Give the server a dedicated Postgres role limited to the `voices` table | The server connects as the table owner, which bypasses row-level security | `voices_store.py` L53-55; `README.md` L84-86 |
| 6 | Build the image from the pinned commit, pin the base image by digest, pre-download the model and codec at a fixed revision into the image or a read-only volume, and run with no outbound network | The model and codec are downloaded at start-up by repository name with no pinned revision. Main packages are pinned by version (`vllm==0.23.0`, `nemo-toolkit[tts]==2.7.3`, `transformers==5.3.0`, `numpy==2.2.4`), but there is no lockfile or hashes, `asyncpg` and the build tools are unpinned, and an installer is piped from the network | `config.py` L79-80; `Dockerfile` L9, L33-41; `setup.sh` L33, L47-75 |
| 7 | Run as a non-root user, and keep an init process so the engine subprocess is reaped | The container runs as root. An orphaned engine process keeps the GPU memory | `Dockerfile` L55-61; `docker-compose.yml` L31-34 |
| 8 | Use `/health` as the readiness probe and allow up to 10 minutes on first start | `/health` returns 200 only once the model is ready; the image's own health check uses a 10-minute start period | `server.py` L173-185; `Dockerfile` L52-53 |
| 9 | Add consent and audit logging around voice cloning | The model card asks users not to clone a voice without consent | [Gepard 1.0 card](https://huggingface.co/nineninesix/gepard-1.0) |
| Residual | None of the nine steps removes it; the flag is set in the server's own code | `VLLM_ALLOW_INSECURE_SERIALIZATION=1` is forced, so callables are serialised between the API process and the engine process | `server.py` L9-11 |

Several steps change or rebuild the server: deleting the debug route, restricting CORS, building a pinned image and running it as a non-root user. Because the repository has no licence file, a fork that is distributed outside the organisation needs the vendor's permission first.

### Corrections to the earlier report

Twenty-three statements about Gepard in the earlier report, most of them in the earlier version of this section, need correcting or qualifying. The remaining facts were confirmed: the architecture, the release months, the 1.0 quality figures as vendor-run numbers, the FastAPI, vLLM and Postgres serving design, the absence of Gepard code in the checkout, and all 22 Pipecat paths in the reference-stack table.

| Earlier statement (17 Nov 2026) | Status | Statement as of 25 Dec 2026 | Source |
|---|---|---|---|
| Section title: "Gepard drops into Pipecat through the Cartesia service with no new code" | Qualified | True for connecting, audio, end of turn and barge-in cancel, by code reading and mock. An accurate conversation record after interruptions needs the HTTP service or new code | Mock; `tts.py` L364; `server.py` L255-265 |
| "Whether the Gepard server returns [word timestamps] is undocumented" | Resolved | It does not. The server emits only `chunk`, `done` and `error`, and the hosted docs say "`add_timestamps` is accepted but inert" | `server.py` L255-265, L390-405; [hosted AsyncAPI](https://docs.nineninesix.ai/api-reference/asyncapi.yaml) |
| Hosted option at "$5 per 1M characters"; "TTS falls to about $0.004/min" | Corrected | $15 per 1M characters, about $0.012 per minute at 800 characters per minute. The cost section of this report recomputes the tiers | [pricing page](https://www.nineninesix.ai/pricing), [docs changelog](https://docs.nineninesix.ai/changelog.md) |
| Implied: the hosted API serves the open model | Corrected | Hosted `gepard-1.0` runs a new, natively 48 kHz engine with different voices, languages and limits | [docs changelog](https://docs.nineninesix.ai/changelog.md), [hosted AsyncAPI](https://docs.nineninesix.ai/api-reference/asyncapi.yaml) |
| "About 46 to 50 ms TTFA" | Qualified | One stream, on a 96 GB card, over an SSE endpoint, vendor-measured. 342 ms at 128 streams and 716 ms at 256 | [BENCHMARKING.md](https://github.com/nineninesix-ai/gepard-vllm/blob/main/bench/BENCHMARKING.md) section 4 |
| "Up to 256 streams on a 96 GB GPU; 64 to 128 recommended for live calls" | Qualified | At 256 each stream is slower than real time (RTF 1.18; first audio 1.8 s at p90). 256 is an admission ceiling. The vendor's knee is about 128 | Same |
| "No figure for 24 GB or 48 GB cards" | Corrected | The vendor gives unmeasured starting points: 256 streams from 48 GB, 128 to 192 on 32 GB, 64 to 128 on 24 GB, 32 to 64 on 16 GB. Only the 96 GB card has a published load test | [BENCHMARKING.md](https://github.com/nineninesix-ai/gepard-vllm/blob/main/bench/BENCHMARKING.md) section 7 |
| "README targets Hopper/Blackwell with about 80 GB reserved" | Qualified | 80 GB is 0.82 of a 96 GB card, a default fraction. The Hopper and Blackwell line describes the CUDA 13 build, not a model limit | `config.py` L139-159; `Dockerfile` L1-9 |
| "Effective first audio is LLM time-to-first-sentence plus about 50 ms" | Qualified | Holds only at low concurrency on a large GPU. No figure exists for smaller cards | [BENCHMARKING.md](https://github.com/nineninesix-ai/gepard-vllm/blob/main/bench/BENCHMARKING.md) section 4 |
| "Output: 22.05 kHz; server resamples; hosted API offers mu-law and a-law at 8 kHz" | Corrected | Self-hosted WebSocket: `pcm_s16le` only, and any other encoding closes the socket. Self-hosted HTTP: raw or WAV, 16-bit or float. mu-law and A-law are hosted-only; the hosted API now also offers 24, 44.1 and 48 kHz | `server.py` L204-216, L292-297, L444-454; [hosted AsyncAPI](https://docs.nineninesix.ai/api-reference/asyncapi.yaml) |
| "An unpinned vLLM dependency" | Corrected | Pinned to `vllm==0.23.0` in the `Dockerfile` and `setup.sh` since commit `c2c20b4`. The README's "Pin vLLM" to-do is stale. There is still no lockfile | `Dockerfile` L39; `setup.sh` L69; `README.md` L365-387 |
| "It must run on an unmodified vLLM engine" | Qualified | No compute kernel is modified, but the server registers a custom model class, patches the worker, runs the codec in the engine process and is tied to vLLM 0.23.0 | `server.py` L9-11, L52-57, L144-153; `engine/engine.py` L66-106 |
| "Codec licence text not reviewed" | Reviewed | Commercial use and derivatives allowed; notice file on redistribution; unilateral update and indemnity clauses; which licence version governs is unresolved | [NVIDIA licence PDF](https://developer.download.nvidia.com/licenses/nvidia-open-model-license-agreement-june-2024.pdf) |
| Implied: the serving code is open source | Corrected | `gepard-vllm` has no licence file. `gepard-inference` and `gepard-train` are Apache-2.0 | File listings of the cloned repositories |
| Languages: four, with a conflicting "23 languages" on the marketing page | Confirmed for the open weights; extended | The hosted library has 45 voices in 14 language tags and no Indian language. The "23" is still unexplained | [hosted voices doc](https://docs.nineninesix.ai/api-reference/voices.md), [/tts page](https://www.nineninesix.ai/tts) |
| "WER 0.036 on Seed-TTS-eval … NISQA 4.25" | Qualified | These are 1.0 figures. 1.1 "was not re-run on Seed-TTS-eval" | [Gepard 1.1 card](https://huggingface.co/nineninesix/gepard-1.1) |
| "Pipecat sends whole sentences to TTS, so … its ability to start on partial text goes unused" | Qualified | Sentence mode is Pipecat's default, not a limit. With Gepard it is the only usable mode, because each message is an independent generation | `tts_service.py` L83-97; `server.py` L390-399 |
| "Gepard delivers audio in a few large chunks" | Confirmed and quantified | First chunk about 0.47 s of audio, later chunks about 4.0 s; both tunable | `config.py` L100-111 |
| "The vendor README shows the same wiring" | Qualified | The README imports `CartesiaHTTPTTSService`, which fails; Pipecat's class is `CartesiaHttpTTSService`. It also uses the deprecated `voice_id=` argument | `README.md` L316-330; `tts.py` L768 |
| "About four minor releases behind (1.11.0 locally against 1.15.0 reported upstream on 29 October 2026)" | Corrected | 1.15.0 is dated 28 October, and 1.16.0 (11 November) was already out. Upstream is at 1.19.0 (17 December); the checkout is eight minor releases behind | Upstream `CHANGELOG.md` at commit `7d96b51` |
| Reference stack: ASR through `services/nvidia/stt.py` "over Riva gRPC to a local address" | Confirmed with a caveat | The path exists, but the service defaults to NVIDIA's cloud endpoint, `grpc.nvcf.nvidia.com:443`, so `server=` must be set for a local deployment | `/home/user/pipecat/src/pipecat/services/nvidia/stt.py` L261 |
| Reference stack: "Gepard via `gepard-vllm` (evaluate 1.1)" | Qualified | The server's default model is still 1.0. Whether 1.1 loads through `TTS_MODEL_PATH` is untested, and no hosted 1.1 exists | `config.py` L79; [hosted AsyncAPI](https://docs.nineninesix.ai/api-reference/asyncapi.yaml) |
| "Vendor production runs on an RTX 4090" | Could not verify | Still a vendor statement with no published RTX 4090 measurement, made before the hosted engine change | [Coval post](https://www.nineninesix.ai/blog/gepard-coval-tts-leaderboard) |

### Integration recipe, assembled from vendor files and not yet run on a GPU

The server launch below is put together from the vendor's README, compose file and tuning guide. **It has not been run.** The Pipecat constructors were instantiated in the local checkout and exercised against the protocol mock, and they are valid for upstream 1.19.0 as well. First create the voice table in Postgres; the server creates no tables and fails at start-up without `DATABASE_URL` (`README.md` L64-78).

```sql
create table voices (
  id uuid primary key default gen_random_uuid(),
  name text not null, language text,
  created_at timestamptz not null default now(),
  prefix bytea not null
);
```

Then start the server. The command is the README's `docker run` with the changes listed in the table under it, sized for a 24 GB card.

```bash
docker run --rm --gpus all --init -p 127.0.0.1:8000:8000 \
  -e DATABASE_URL='postgresql://USER:PASS@HOST:5432/postgres?sslmode=require' \
  -e HF_TOKEN='hf_xxx' \
  -e TTS_MAX_NUM_SEQS=64 \
  -e TTS_GPU_MEMORY_UTILIZATION=0.82 \
  -e TTS_CODEC_MAX_DECODE_BATCH=16 \
  -v hf-cache:/root/.cache/huggingface \
  ylankgz/gepard-vllm:2.1.0
```

| Part of the launch | Where it comes from | Status |
|---|---|---|
| `docker run --rm --gpus all`, `DATABASE_URL`, `HF_TOKEN`, the `hf-cache` volume | Vendor README, "Run on a GPU machine" (`README.md` L185-189) | Documented; not run |
| `--init` | Vendor compose file, so the engine subprocess is reaped on stop (`docker-compose.yml` L31-34) | Documented; not run |
| `-p 127.0.0.1:8000:8000` in place of `-p 8000:8000` | Hardening step 1: the server has no authentication | Added here; not in the vendor's command |
| `TTS_MAX_NUM_SEQS=64`, `TTS_GPU_MEMORY_UTILIZATION=0.82`, `TTS_CODEC_MAX_DECODE_BATCH=16` | Vendor starting point for a 24 GB card; variable names from `config.py` | Unmeasured starting point |
| Image tag `ylankgz/gepard-vllm:2.1.0` | [Docker Hub tags](https://hub.docker.com/r/ylankgz/gepard-vllm/tags) | Whether this image contains the vLLM 0.23.0 pin was not inspected; building from commit `c2c20b4` guarantees it |
| `HF_TOKEN` | The README says the token "needs access to the gated model", but the Hugging Face API reports the 1.0, 1.1 and codec repositories as not gated | Probably unnecessary; untested |
| Optional `-e TTS_MODEL_PATH='nineninesix/gepard-1.1'` | `config.py` L79 accepts any Hugging Face repository id or local path; the default is `nineninesix/gepard-1.0` | Untested. Serve 1.1 only after confirming it loads |
| Readiness | The log prints `GEPARD pipeline ready!`; `/health` returns 200 only then (`server.py` L173-185) | Read |
| Voice | `POST /voices/clone` with a WAV file of 3 to 10 s returns a UUID; leaving the voice unset uses the built-in voice | Read |

The streaming constructor for Pipecat is the stock service with a URL override. Leave `encoding`, `container` and `text_aggregation_mode` at their defaults, pass a gateway's credential through `extra_headers={...}`, and do not change the voice at runtime. Use the `settings=` form shown here: the vendor README's `voice_id=` argument is deprecated, and on upstream Pipecat from 1.18.0 a bare `voice=` constructor argument is ignored with a warning.

```python
from pipecat.services.cartesia.tts import CartesiaTTSService

tts = CartesiaTTSService(
    api_key="unused",  # required argument; the server ignores it
    url="ws://GEPARD_HOST:8000/tts/websocket",
    sample_rate=22050,  # native rate; Pipecat resamples for the transport
    settings=CartesiaTTSService.Settings(
        voice="<voice-uuid>",  # or omit for the built-in voice
        model="gepard-1.0",  # ignored by the self-hosted server
    ),
)
```

This is option 1 and loses interrupted replies. For option 3 construct `GepardStreamingTTSService` from the subclass above with the same arguments. For option 2 use the HTTP service:

```python
from pipecat.services.cartesia.tts import CartesiaHttpTTSService

tts = CartesiaHttpTTSService(
    api_key="unused",
    base_url="http://GEPARD_HOST:8000",
    sample_rate=22050,
    settings=CartesiaHttpTTSService.Settings(voice="<voice-uuid>", model="gepard-1.0"),
)
```

The hosted API takes the same constructors with `url="wss://api.nineninesix.ai/tts/websocket"`, a real key, `model="gepard-1.0"` (an unknown model id closes the socket) and a mandatory voice id. That path is untested for lack of a key, has the same missing timestamps, and since the engine change it exercises a different model from the open weights.

### Sixteen hands-on tests still need a GPU

Everything above is code reading, vendor documents and a CPU mock. These tests turn it into measured fact. A pass criterion is given only where the evidence supplies one.

| # | Test | Why it matters | Pass criterion |
|---|---|---|---|
| 1 | Start `gepard-vllm` on the target card, 24 GB and 48 GB, with the vendor's starting settings | The vendor gives starting points only, and no public report covers older cards with the CUDA 13 image | The log reaches `GEPARD pipeline ready!` and `/health` returns 200 |
| 2 | Write a WebSocket load driver; measure first audio and RTF at p50, p90 and p99 for 1, 8, 16, 32, 64 and 96 streams | The published benchmark script targets a route the server does not have, and the only figure between 1 and 128 streams is 157 ms median first audio at 32 streams, from the vendor's [technical report](https://arxiv.org/html/2609.04222); none exists on any smaller card | Every stream succeeds and the server log shows no `OutOfMemory`, `SlotExhausted` or `EngineDead`; capacity is the highest level where median RTF stays below about 0.7 (the vendor's rule) and first audio fits the latency budget |
| 3 | Confirm that `ylankgz/gepard-vllm:2.1.0` contains vLLM 0.23.0, or build from `c2c20b4` | The image and the pin commit share a date; the image contents were not inspected | vLLM 0.23.0 is present |
| 4 | Serve `nineninesix/gepard-1.1` through `TTS_MODEL_PATH`; compare failures and latency with 1.0 on domain text | Loading 1.1 this way is undocumented, and the vendor calls the latency comparison "unverified until a controlled A/B is run" | 1.1 loads; none stated for quality |
| 5 | Run the stock `CartesiaTTSService` against the real server through a transport, then read the assistant's record after a barge-in | The mock reproduces the protocol, not timing | The mock findings repeat: text only after `done`, nothing after an interruption |
| 6 | Compare the stock service, the HTTP service and the subclass on real calls; measure the first-audio delay the HTTP path adds per sentence length | Decides which option to ship | None stated |
| 7 | Measure the time from `cancel` to slot release under load, and whether queued audio stops promptly at the client with 4 s chunks | The vendor calls barge-in responsiveness "a separate question" | None stated |
| 8 | Listen for clicks at chunk joins with server-side resampling to 8,000, 16,000 and 24,000 Hz, against Pipecat-side resampling from 22,050 Hz | Per-chunk resampling carries no filter state | None stated |
| 9 | Telephony path: 22,050 Hz to Pipecat's resampler to a Twilio or Exotel serializer at 8 kHz mu-law, judged on a real call | The self-hosted server has no mu-law output | None stated |
| 10 | Short replies of one or two words, numbers, dates, currency, abbreviations, mixed-language text and sentences over about 40 s | Known weak or untested areas | None stated |
| 11 | Send text containing Cartesia tags and `<` or `>` characters, and note what is spoken | The server does not parse tags | None stated |
| 12 | Unknown voice and engine-not-ready behaviour against the real server | Seen in the mock only | The reconnect loop repeats; a start-up voice check prevents it |
| 13 | Soak test over hours with many reconnects: GPU memory growth, slot leaks, engine crashes, recovery time | No public report exists | None stated |
| 14 | Two replicas on one Postgres: voice creation, deletion and cache staleness | The voice cache is per process | None stated |
| 15 | Start the server without `HF_TOKEN` | The README and the Hugging Face metadata disagree | The server starts and downloads the model |
| 16 | Hosted API only: whether the WebSocket handshake accepts Pipecat's `X-API-Key` header or needs `?api_key=` | The vendor's docs describe both | The connection opens with the header |

### Open questions

- **Licences.** `gepard-vllm` has no licence file, and only the vendor can say whether the code may be modified and redistributed. For the codec, the Gepard card links the June 2024 NVIDIA Open Model License while the current web text, modified on 24 October 2025, adds an automatic-termination clause for bypassed guardrails; which version governs is unresolved. No source analysed the licensing of the training data.
- **Capacity on the target GPU.** No load test of the server exists on any card other than a 96 GB RTX PRO 6000, at any level between 1 and 128 streams other than 32 (157 ms median first audio, vendor's [technical report](https://arxiv.org/html/2609.04222)), or on a current vLLM release. The vendor's starting points for 16 to 48 GB cards are unmeasured.
- **Which integration option to ship.** The HTTP service and the subclass have opposite faults and neither has met a real server. Whether a purpose-built service is worth writing depends on the sixth test.
- **Gepard 1.1.** Whether the server loads it, and whether it is slower than 1.0, are both untested.
- **The hosted API.** The date of the price rise and engine change, whether the August 2026 latency figures still describe the service, and whether it still runs on one RTX 4090 are unknown. No uptime commitment, region list, data-retention terms or healthcare agreement was found.
- **Independent evidence.** No third-party benchmark, leaderboard entry or production report was found for Gepard, on any GPU or through any framework.
- **Vendor continuity.** The server has had no commit since 6 July 2026 and is pinned twelve vLLM minor versions behind the current release. The vendor's public focus has moved to a full-duplex voice agent, and the licensed second serving path, vLLM-Omni, is on that project's main branch but slower, with its speed-up (PR #12727) still unmerged.
