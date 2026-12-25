## A fully open stack can be built today, but Gepard cannot be part of it

Every layer of a cascaded voice agent (speech-to-text, then a language model, then text-to-speech) has an open-source option, and most of them connect to Pipecat with a URL change. Taken literally, "open source all" leads to **Stack 1**, which excludes Gepard: its weights are Apache-2.0, but they produce no sound without NVIDIA's NanoCodec, which is under NVIDIA's own licence ([Gepard 1.0 card](https://huggingface.co/nineninesix/gepard-1.0)). Keeping Gepard leads to **Stack 2**, which names three exceptions: the Gepard codec, the English Nemotron speech-to-text weights and, if other languages are needed, the multilingual Nemotron weights. All three allow commercial use. The rest of Stack 2 above the GPU driver is open source, provided Gepard runs on vLLM-Omni and not on the vendor's own server, which has no licence.

Stack 1 gives up Gepard's voice and the fastest speech-to-text model in Pipecat's August 2026 benchmark, which was also the only family there with open weights. It can run through existing Pipecat classes, with no new speech code. Stack 2 needs new Pipecat code before either exception works properly. **Both stacks sit on NVIDIA's proprietary GPU driver and CUDA runtime**, so neither is open all the way down on NVIDIA hardware.

**How far the evidence goes.** Licences were read on 25 December 2026 from licence files, model cards or model-hub metadata. This is a reading of the texts, not legal advice. "Local" is the checkout at `/home/user/pipecat`, version 1.11.0 (17 September 2026). "Upstream" is Pipecat 1.19.0 (17 December 2026 in its [changelog](https://github.com/pipecat-ai/pipecat/blob/main/CHANGELOG.md)). **No pairing of a Pipecat class with an open server in this section was run**, and no end-to-end measurement of either stack exists.

### Five licence tiers separate open source from merely downloadable

Code, weights, codec, server and training data each carry their own licence. A component is only as open as the least open part it needs to run.

| Tier | Definition | Examples in this stack |
|---|---|---|
| **A** | Strictly open: an OSI-approved code licence, or weights under Apache-2.0, MIT or BSD, with no field-of-use or revenue limit | Pipecat, vLLM, Gemma 4, Kokoro |
| **A·c** | Open source with copyleft (GPL, AGPL, LGPL, MPL): obligations if you modify, distribute or, for AGPL, offer a modified version over a network | Asterisk, Kamailio, Grafana, OpenTofu |
| **A·by** | Open weights that require attribution (CC-BY-4.0) | Kyutai speech models, Parakeet TDT v3 |
| **B** | Custom or not-yet-approved licence that allows commercial use, usually with conditions | NanoCodec, Nemotron streaming weights |
| **C** | Non-commercial, source-available, proprietary, or published with no licence | Riva and NIM, `gepard-vllm`, XTTS-v2 |

Stack 1 accepts A, A·c and A·by. Two limits apply to the word "open" even there. The Open Source Initiative (OSI) notes that an approved code licence does not by itself make a model open source ([OSI](https://opensource.org/blog/open-source-ai-salons-shaping-the-osaid-together)). Training code and data were checked only for Gepard and Kokoro, so no model here is claimed to meet OSI's Open Source AI Definition.

### What was not open in the earlier stack

| Earlier component | Problem | Tier | Replacement |
|---|---|---|---|
| Riva or Speech NIM, the server behind `services/nvidia/stt.py` | Self-hosting in production needs a paid NVIDIA AI Enterprise licence ([NIM prerequisites](https://docs.nvidia.com/nim/speech/latest/get-started/prerequisites.html)) | C | vLLM realtime or WhisperLiveKit (Stack 1); a NeMo WebSocket server (Stack 2) |
| Nemotron Speech Streaming (English) weights | NVIDIA Open Model License: custom terms, which NVIDIA can update ([licence](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-open-model-license/)) | B | Voxtral Mini 4B Realtime, or a named exception |
| Nemotron 3.5 ASR Streaming weights | OpenMDW-1.1, submitted to OSI on 13 August 2026 and [still awaiting approval](https://opensource.org/blog/open-source-ai-salons-shaping-the-osaid-together) on 10 November | B, closest to A | Same |
| Gepard's NanoCodec | NVIDIA Open Model License; needed for any audio ([codec card](https://huggingface.co/nvidia/nemo-nano-codec-22khz-1.89kbps-21.5fps)) | B | Kokoro-82M or Qwen3-TTS, or a named exception |
| `gepard-vllm`, Gepard's own server | No licence file, so no rights are granted by default ([repository](https://github.com/nineninesix-ai/gepard-vllm)) | C until licensed | vLLM-Omni (Apache-2.0), with limits described below |
| Redis, for the worker bus | Redis 8 is offered under RSALv2, SSPLv1 or AGPLv3 ([Redis licences](https://redis.io/legal/licenses)) | A·c only under AGPLv3 | Valkey (BSD-3-Clause) or the Postgres queue PGMQ |
| LiveKit turn detector, listed as an alternative | Licensed only for use with LiveKit Agents ([licence](https://huggingface.co/livekit/turn-detector/blob/main/LICENSE)) | C for Pipecat | Smart Turn v3.2 |
| TensorRT-LLM, listed as an alternative | Seven kernel directories are under a proprietary NVIDIA agreement ([licence](https://raw.githubusercontent.com/NVIDIA/TensorRT-LLM/main/LICENSE)) | Part C | vLLM or SGLang |
| Llama Guard, listed for guardrails | Llama 4 Community License, gated; the text could not be read ([card](https://huggingface.co/meta-llama/Llama-Guard-4-12B)) | B | Qwen3Guard or Granite Guardian (Apache-2.0) |
| Carrier media streams, for the phone quick start | Pipecat's serializers are open; Twilio, Telnyx, Plivo and Exotel are hosted services | Service C | LiveKit SIP with any SIP trunk |

A phone-network trunk is a hosted service by nature. "Open source" can cover the stack from the SIP edge inward, not the carrier.

### Stack 1: strictly open, no exceptions above the GPU driver

Paths are under `/home/user/pipecat/src/pipecat/` and were confirmed in the checkout. "n/r" means the version was not recorded.

- **Works today**: the local checkout has the class, and the code or the server's documentation says they fit. It does not mean the pairing was run.
- **Needs code**: something must be written first.
- **Needs upgrade**: the feature exists upstream but not in 1.11.0.

| Layer | Component and version | Licence | Tier | Role | Pipecat class and path | Status |
|---|---|---|---|---|---|---|
| Client | Pipecat client SDKs, Voice UI Kit (n/r) | [BSD-2](https://raw.githubusercontent.com/pipecat-ai/pipecat-client-web/main/LICENSE.md) | A | Browser and mobile front end | RTVI protocol, `processors/frameworks/rtvi/` | Works today |
| Browser media | aiortc ≥1.14 with coturn (n/r) | [BSD-3](https://raw.githubusercontent.com/aiortc/aiortc/main/LICENSE), [BSD-3](https://raw.githubusercontent.com/coturn/coturn/master/LICENSE) | A | One-to-one WebRTC; TURN relay | `SmallWebRTCTransport`, `transports/smallwebrtc/transport.py` | Works today |
| Rooms | LiveKit server (n/r) | [Apache-2.0](https://raw.githubusercontent.com/livekit/livekit/master/LICENSE) | A | Media server for rooms, SIP and egress | `LiveKitTransport`, `transports/livekit/transport.py` | Works today |
| Telephony | LiveKit SIP (n/r) | [Apache-2.0](https://raw.githubusercontent.com/livekit/sip/main/LICENSE.txt) | A | Bridges a SIP trunk into a room | `LiveKitTransport` | Works today |
| Telephony, native | Pipecat SIP on baresip, 1.17.0 or later | [BSD-2](https://raw.githubusercontent.com/daily-co/baresip-python/main/LICENSE), [BSD-3](https://raw.githubusercontent.com/baresip/baresip/main/LICENSE) | A | SIP inside the bot, no media server | Upstream `SIPTransport`, `transports/sip/` | Needs upgrade |
| Orchestration | Pipecat 1.11.0 with Flows | [BSD-2](https://raw.githubusercontent.com/pipecat-ai/pipecat/main/LICENSE) | A | Pipeline, turns, dialogue logic | `pipeline/worker.py`, `flows/` | Works today |
| Voice activity | Silero VAD (latest 6.3; bundled version n/r) | [MIT](https://raw.githubusercontent.com/snakers4/silero-vad/master/LICENSE) | A | Detects speech | `SileroVADAnalyzer`, `audio/vad/silero.py` | Works today |
| End of turn | Smart Turn v3.2 | [BSD-2](https://raw.githubusercontent.com/pipecat-ai/smart-turn/main/LICENSE) | A | Decides whether the caller has finished | `LocalSmartTurnAnalyzerV3`, `audio/turn/smart_turn/local_smart_turn_v3.py` | Works today |
| Noise (optional) | RNNoise with pyrnnoise 0.4.x | [BSD-3](https://raw.githubusercontent.com/xiph/rnnoise/main/COPYING), [Apache-2.0](https://raw.githubusercontent.com/pengzhendong/pyrnnoise/master/LICENSE) | A | Input noise suppression | `RNNoiseFilter`, `audio/filters/rnnoise_filter.py` | Works today; test before enabling |
| **STT, per turn (default)** | Cohere Transcribe 2.0 for English and 13 other languages; Qwen3-ASR 1.7B for other languages; Maya Transcribe for Hindi and Hinglish; all on vLLM | [Apache-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0), [Apache-2.0](https://huggingface.co/Qwen/Qwen3-ASR-1.7B), [Apache-2.0](https://huggingface.co/maya-research/maya-transcribe); [server Apache-2.0](https://raw.githubusercontent.com/vllm-project/vllm/main/LICENSE) | A | Transcribes each caller turn once speech stops; no partial transcripts | `OpenAISTTService(base_url=...)`, `services/openai/stt.py` | Existing class; pairing not run |
| STT with live partials | Voxtral Mini 4B Realtime 2602, on vLLM 0.35.0 | [Apache-2.0](https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602), [Apache-2.0](https://raw.githubusercontent.com/vllm-project/vllm/main/LICENSE) | A | Live transcripts, 13 languages including Hindi | New `VLLMRealtimeSTTService` | Needs code |
| STT with live partials, interim | Voxtral behind WhisperLiveKit (n/r) | [Apache-2.0](https://raw.githubusercontent.com/QuentinFuxa/WhisperLiveKit/main/LICENSE) | A | Emulates the Deepgram protocol | `DeepgramSTTService`, `services/deepgram/stt.py` | Works today; documented for Pipecat 1.17.0 |
| Language model | Gemma 4 31B or Qwen3.8 27B, on vLLM 0.35.0 or SGLang 1.0.1 | [Apache-2.0](https://huggingface.co/google/gemma-4-31B-it), [Apache-2.0](https://huggingface.co/Qwen/Qwen3.8-27B); servers Apache-2.0 | A | Replies and tool calls | `OpenAILLMService`, `services/openai/llm.py` | Works today |
| **TTS** | Kokoro-82M on Kokoro-FastAPI (n/r) | [Apache-2.0](https://huggingface.co/hexgrad/Kokoro-82M), [Apache-2.0](https://raw.githubusercontent.com/remsky/Kokoro-FastAPI/master/LICENSE) | A | Preset voices, with word timestamps in English and the espeak languages | `CartesiaTTSService`, `services/cartesia/tts.py` | Works today |
| TTS with cloning | Qwen3-TTS 1.7B on vLLM-Omni (n/r) | [Apache-2.0](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice), [Apache-2.0](https://raw.githubusercontent.com/vllm-project/vllm-omni/main/LICENSE) | A | Only if voice cloning is required | New generic speech service | Needs code |
| Knowledge | PostgreSQL with pgvector; bge-m3 or Qwen3-Embedding on TEI (n/r) | [PostgreSQL](https://raw.githubusercontent.com/pgvector/pgvector/master/LICENSE); [MIT](https://huggingface.co/BAAI/bge-m3), [Apache-2.0](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B); [Apache-2.0](https://raw.githubusercontent.com/huggingface/text-embeddings-inference/main/LICENSE) | A | Retrieval | A language-model function tool | Needs code |
| Memory (optional) | mem0 (n/r) | [Apache-2.0](https://raw.githubusercontent.com/mem0ai/mem0/main/LICENSE) | A | Recall across calls | `Mem0MemoryService`, `services/mem0/memory.py` | Works today |
| Tools | MCP Python SDK ≥1.24 | [MIT](https://raw.githubusercontent.com/modelcontextprotocol/python-sdk/main/LICENSE) | A | External tools | `MCPClient`, `services/mcp_service.py` | Works today |
| State and bus | PGMQ or Valkey (n/r) | [PostgreSQL](https://raw.githubusercontent.com/pgmq/pgmq/main/LICENSE), [BSD-3](https://raw.githubusercontent.com/valkey-io/valkey/master/COPYING) | A | Messages between workers; LiveKit's shared store | `PgmqBus`, `bus/network/pgmq.py`; `RedisBus`, `bus/network/redis.py` | Works today; Valkey untested |
| Observability | OpenTelemetry, Langfuse core, Jaeger, Prometheus (n/r) | [Apache-2.0](https://raw.githubusercontent.com/open-telemetry/opentelemetry-python/main/LICENSE), [MIT core](https://raw.githubusercontent.com/langfuse/langfuse/main/LICENSE), Apache-2.0 | A | Traces and metrics | `utils/tracing/` | Works today |
| Recording and storage | SeaweedFS (n/r) | [Apache-2.0](https://raw.githubusercontent.com/seaweedfs/seaweedfs/master/LICENSE) | A | S3-compatible store | `AudioBufferProcessor`, `processors/audio/audio_buffer_processor.py`; upstream `S3RecordingStorage` | Needs code (your upload step) or upgrade |
| Guardrails and personal data | NeMo Guardrails 0.25.0, Presidio (n/r), Qwen3Guard-Gen-8B | [Apache-2.0](https://raw.githubusercontent.com/NVIDIA-NeMo/Guardrails/main/LICENSE.md), [MIT](https://raw.githubusercontent.com/microsoft/presidio/main/LICENSE), [Apache-2.0](https://huggingface.co/Qwen/Qwen3Guard-Gen-8B) | A | Policy checks and redaction | `text_transforms`, `services/tts_service.py`; new processor | Needs code |
| Testing | Pipecat evals with an Ollama judge; EVA; voicetest | BSD-2; [MIT](https://raw.githubusercontent.com/ServiceNow/eva/main/LICENSE); [Apache-2.0](https://raw.githubusercontent.com/voicetestdev/voicetest/main/LICENSE) | A | Behaviour tests | `evals/` | Works today |
| Platform | Kubernetes, KEDA 2.21.2, Karpenter 1.16.0; OpenTofu, OpenBao | [Apache-2.0](https://raw.githubusercontent.com/kubernetes/kubernetes/master/LICENSE); [MPL-2.0](https://raw.githubusercontent.com/opentofu/opentofu/main/LICENSE) | A, A·c | Scaling and infrastructure | Outside Pipecat | No Pipecat work |
| **GPU layer** | NVIDIA driver and CUDA runtime | Proprietary ([GPU Operator docs](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/index.html)); device plugin and container toolkit source is Apache-2.0 | **C** | Runs every model above | Outside Pipecat | Unavoidable on NVIDIA GPUs |

NVIDIA's open kernel modules (MIT/GPLv2) do not change the last row, because the user-space driver and CUDA stay closed ([licence](https://raw.githubusercontent.com/NVIDIA/open-gpu-kernel-modules/main/COPYING)). A literal "no proprietary piece anywhere" needs CPUs or other accelerators, which no benchmark gathered here covers for the whole stack.

**What Stack 1 gives up**

| Given up | Evidence | How solid it is |
|---|---|---|
| Live transcripts while the caller speaks | The per-turn default decodes after the turn ends: self-hosted Cohere 2.0 took 362 ms P50 and 650 ms P90 on vLLM ([ISSEN](https://multilingualsttbench.com/)) | Voxtral Realtime restores partial transcripts; the next three rows are its cost |
| Speech-to-text speed | August 2026: Nemotron English 221 ms median to final transcript, 252 ms P99. Voxtral Realtime 525 ms and 1,913 ms ([Pipecat benchmark](https://www.pipecat.ai/benchmarks/speech-to-text)) | **Not like-for-like.** Nemotron was self-hosted with no public-network round trip; Voxtral ran on Mistral's hosted API. No self-hosted Voxtral figure was found |
| Speech-to-text accuracy, voice-agent clips | Same run: 1.95% against 4.97% semantic word error rate | The November rerun moved hosted Voxtral to 2.97% and 616 ms but did not re-measure Nemotron ([repository](https://github.com/pipecat-ai/stt-benchmark)), so the August ratio of about 2.5 times may not hold |
| Speech-to-text accuracy, general English | 7.47% (Nemotron) against 9.72% (Voxtral) average word error rate ([Open ASR Leaderboard](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard)) | Same board and method, so the fairest accuracy comparison. The board does not say which chunk size Nemotron used |
| Gepard's voice | Kokoro scores 1476 ±21 on [TTS Arena v2](https://tts-agi-tts-arena-v2.hf.space/leaderboard), against 1528 ±19 for Eleven Flash v2.5, and 1060 ±10 on [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard), 75th of 113 | **Gepard is on neither board**, so the loss or gain in quality is unknown |
| Voice cloning | Kokoro has preset voices only. Qwen3-TTS restores cloning, but neither board ranks it | Needs new code |
| Langfuse enterprise features | Project roles, retention policies and audit logs need a paid key ([Langfuse](https://langfuse.com/self-hosting/license-key)) | Applies to Stack 2 as well |

Stack 1 gains one thing. Kokoro-FastAPI documents word timestamps ([README](https://raw.githubusercontent.com/remsky/Kokoro-FastAPI/master/README.md)), which Pipecat uses to record what the caller heard before interrupting. Gepard's servers send none.

### Stack 2: keeps Gepard and Nemotron as named exceptions

Every exception is a set of model weights. Rows not in bold match Stack 1, including their licence sources.

| Layer | Component and version | Licence | Tier | Role | Pipecat class and path | Status |
|---|---|---|---|---|---|---|
| Client | Pipecat client SDKs, Voice UI Kit | BSD-2 | A | Front end | `processors/frameworks/rtvi/` | Works today |
| Browser media, rooms | aiortc with coturn; LiveKit server | BSD-3; Apache-2.0 | A | WebRTC | `transports/smallwebrtc/`, `transports/livekit/` | Works today |
| Telephony | LiveKit SIP; Pipecat `SIPTransport` from 1.17.0 | Apache-2.0; BSD-2 | A | SIP trunks | `LiveKitTransport`; upstream `transports/sip/` | Works today; native SIP needs upgrade |
| Orchestration | Pipecat 1.11.0 with Flows | BSD-2 | A | Pipeline | `pipeline/worker.py`, `flows/` | Works today |
| Voice activity, end of turn, noise | Silero VAD, Smart Turn v3.2, RNNoise | MIT, BSD-2, BSD-3 | A | Turn-taking and input clean-up | `audio/vad/`, `audio/turn/smart_turn/`, `audio/filters/` | Works today |
| **Streaming STT, English** | **Nemotron Speech Streaming en 0.6B, checkpoint of 13 March 2026** | [NVIDIA Open Model License](https://huggingface.co/nvidia/nemotron-speech-streaming-en-0.6b) | **B** | Live transcripts | Port of `NVidiaWebSocketSTTService` | Needs code |
| **Streaming STT, other languages** | **Nemotron 3.5 ASR Streaming 0.6B** | [OpenMDW-1.1](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b) | **B** | 40 language-locales | Same port | Needs code; server support for this model not checked |
| STT server | NeMo behind the WebSocket server in [nemotron-january-2026](https://github.com/pipecat-ai/nemotron-january-2026) | NeMo [Apache-2.0](https://raw.githubusercontent.com/NVIDIA-NeMo/NeMo/main/LICENSE); server MIT, declared only in `pyproject.toml` | A if confirmed | Replaces Riva | As above | Needs code |
| Language model | Gemma 4 31B or Qwen3.8 27B, on vLLM or SGLang | Apache-2.0 | A | Replies and tool calls | `services/openai/llm.py` | Works today |
| **TTS** | **Gepard 1.0 or 1.1, with NanoCodec** | Weights [Apache-2.0](https://huggingface.co/nineninesix/gepard-1.0); codec [NVIDIA Open Model License](https://huggingface.co/nvidia/nemo-nano-codec-22khz-1.89kbps-21.5fps) | **B overall** | The chosen voice | Depends on the server | See next two rows |
| Gepard server, licensed | vLLM-Omni (Gepard 1.0; 1.1 not confirmed) | Apache-2.0 | A | Default voice only | New generic speech service | Needs code |
| Gepard server, vendor's | `gepard-vllm` at commit `c2c20b4` | **None** | **C until licensed** | Adds cloning | `CartesiaTTSService`, `services/cartesia/tts.py` | Connects today; needs a licence, and code to keep interrupted replies |
| TTS fallback | Kokoro-82M on Kokoro-FastAPI | Apache-2.0 | A | Fully open voice behind the same class | `services/cartesia/tts.py` | Works today |
| Knowledge, memory, tools | PostgreSQL with pgvector, mem0, MCP | PostgreSQL, Apache-2.0, MIT | A | Retrieval and tools | Function tool; `services/mem0/`; `services/mcp_service.py` | Retrieval needs code; the rest works today |
| State and bus | PGMQ or Valkey | PostgreSQL, BSD-3 | A | Messages and shared state | `bus/network/` | Works today; Valkey untested |
| Observability | OpenTelemetry, Langfuse core, Jaeger, Prometheus | Apache-2.0, MIT core | A | Traces and metrics | `utils/tracing/` | Works today |
| Recording and storage | SeaweedFS | Apache-2.0 | A | Recordings | `processors/audio/audio_buffer_processor.py` | Needs code or upgrade |
| Guardrails and personal data | NeMo Guardrails, Presidio, Qwen3Guard | Apache-2.0, MIT, Apache-2.0 | A | Policy and redaction | `text_transforms`; new processor | Needs code |
| Testing | Pipecat evals, EVA, voicetest | BSD-2, MIT, Apache-2.0 | A | Behaviour tests | `evals/` | Works today |
| Platform | Kubernetes, KEDA, Karpenter, OpenTofu, OpenBao | Apache-2.0, MPL-2.0 | A, A·c | Scaling | Outside Pipecat | No Pipecat work |
| **GPU layer** | NVIDIA driver and CUDA runtime | Proprietary | **C** | Runs every model | Outside Pipecat | Same exception as Stack 1 |

**What each exception buys, and what to watch**

| Exception | Why keep it | What to watch |
|---|---|---|
| Nemotron English | Lowest P99 of any model in Pipecat's August benchmark, at 1.95% semantic word error rate, subject to the hosting caveat above | NVIDIA "may update this Agreement" for legal reasons. Rights end if a safety guardrail is bypassed without a similar replacement ([licence](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-open-model-license/)) |
| Nemotron 3.5 | 236 ms median, 4.58% on the same benchmark, and a licence with no guardrail clause ([OpenMDW-1.1](https://openmdw.ai/license/1-1/)) | Use it for the languages it adds: in English it scores 11.09% on the Open ASR Leaderboard, 89th of 91. It becomes tier A if OSI approves the licence |
| Gepard | It is the voice the user chose. The vendor claims about 50 ms to first audio ([card](https://huggingface.co/nineninesix/gepard-1.0)) | Codec licence, server licence, training-data provenance, no word timestamps, and slow serving on the licensed server |

**The licensed Gepard server is much slower than the vendor's claim.** vLLM-Omni's published records for Gepard 1.0 on one RTX 5090 show 409 to 478 ms to first audio for one stream with the settings in its main branch, and slower-than-real-time output at four. An unmerged change cuts that to 189 to 192 ms and keeps four streams within real time ([records](https://patch-diff.githubusercontent.com/raw/vllm-project/vllm-omni/pull/12727.patch), [settings](https://raw.githubusercontent.com/vllm-project/vllm-omni/main/vllm_omni/deploy/gepard.yaml)). Plan for one to four streams per GPU there. The Gepard and deployment sections cover the detail.

**What Stack 2 gives up** is strict openness, a speech path that needs no new code, and accurate records of interrupted replies until that gap is closed.

### Which stack fits

| If the requirement is | Choose | Because |
|---|---|---|
| "Every component open source", read literally | Stack 1 | Gepard fails on its codec, and no choice of server changes that |
| Gepard is fixed; exceptions are acceptable if named | Stack 2 | Its exceptions allow commercial use, and Riva, Redis 8 and jambonz are gone |
| Undecided | Build Stack 1's speech path first, then compare | Kokoro and Gepard's vendor server share one Pipecat class, so the voice swap is mostly configuration |

**Recommendation: Stack 2, with Kokoro installed as the open fallback from day one**, because the user named Gepard specifically. If "open source all" outranks that choice, the answer is Stack 1. The order that removes the most risk first is:

1. Stand up Kokoro-FastAPI.
2. Ask nineninesix for a licence on `gepard-vllm`, which decides Gepard's serving route.
3. Port the NeMo speech-to-text client.
4. Write the vLLM realtime client as a hedge against a change in NVIDIA's terms.
5. Upgrade Pipecat.

### Alternatives considered at each layer

| Layer | Alternative | Licence (tier) | Decision and reason |
|---|---|---|---|
| Streaming STT | Kyutai STT 1B and 2.6B | [CC-BY-4.0](https://huggingface.co/kyutai/stt-1b-en_fr) (A·by) | Reserve. English and French only; its server needs a new Pipecat service |
| | Moonshine v2 streaming | [MIT](https://raw.githubusercontent.com/moonshine-ai/moonshine/main/LICENSE) (A) | CPU option. `MoonshineSTTService` works, but transcribes whole segments with no partial text |
| | sherpa-onnx Zipformer | [Apache-2.0](https://raw.githubusercontent.com/k2-fsa/sherpa-onnx/master/LICENSE) toolkit (A; check each model) | CPU or edge option. Needs a new service |
| Segment STT | Cohere Transcribe 2.0 (4 December 2026) | [Apache-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) (A) | **Best open choice for English without partial transcripts**: 4.97% average word error rate, against 6.15% for Qwen3-ASR 1.7B ([leaderboard](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard)). 14 languages, no Hindi |
| | Qwen3-ASR 1.7B | [Apache-2.0](https://huggingface.co/Qwen/Qwen3-ASR-1.7B) (A) | Use where Hindi or another language Cohere lacks is needed |
| | Parakeet TDT v3; Granite Speech 5.0 | [CC-BY-4.0](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) (A·by); [Apache-2.0](https://huggingface.co/ibm-granite/granite-speech-5.0-2b) (A) | Usable, but behind Cohere on the same board (7.04% and 6.68%) |
| | Whisper large-v3-turbo | [MIT](https://huggingface.co/openai/whisper-large-v3-turbo) (A) | Simplest in-process demo; 8.75% on the same board |
| Language model | gpt-oss-120b | [Apache-2.0](https://huggingface.co/openai/gpt-oss-120b) (A) | No row on the current [voice benchmark](https://github.com/kwindla/aiewf-eval) |
| | GLM-5.2 | [MIT](https://huggingface.co/zai-org/GLM-5.2/blob/main/LICENSE) (A) | 95.8% pass but 938 ms median. GLM-5.3 and 5.4 use custom licences |
| | Small-active mixtures such as Gemma 4 26B-A4B | Licence not recorded | 83.4% pass, 13.4% tool errors on the same benchmark |
| | Qwen4 35B-A3B (3 December 2026) | [Apache-2.0](https://huggingface.co/Qwen/Qwen4-35B-A3B) (A) | Test later; no voice score yet |
| LLM server | llama.cpp, Ollama | [MIT](https://raw.githubusercontent.com/ggml-org/llama.cpp/master/LICENSE) (A) | Development only. At 50 concurrent requests, llama.cpp took 8.2 s to first token against 1.5 to 2.1 s for SGLang and vLLM, and Ollama ran this model family one request at a time ([Winder.ai](https://winder.ai/vllm-vs-ollama-vs-sglang-llm-inference-comparison/), not a voice workload) |
| TTS | Ming-3.0-tts 0.5B | [MIT](https://huggingface.co/inclusionAI/Ming-3.0-tts-0.5B) (A) | Highest-ranked permissive model on Artificial Analysis (1174 ±12). Too slow for live calls: 148.7 ms first audio on an H200, but audio is generated at only 1.12 times real time there and 0.66 on an A100 |
| | CosyVoice 3 | [Apache-2.0](https://huggingface.co/FunAudioLLM/Fun-CosyVoice3-0.5B-2512) (A) | Cloning only; needs the same new service as Qwen3-TTS, and on neither preference board |
| | Kyutai TTS; Pocket TTS | [CC-BY-4.0](https://huggingface.co/kyutai/tts-1.6b-en_fr) (A·by) | Kyutai TTS accepts text as it streams, but needs a new service. Pocket TTS runs on CPU in-process |
| | Chatterbox | [MIT](https://github.com/resemble-ai/chatterbox) (A) | Rejected: retired by its owner in August 2026, and its output is watermarked |
| | Magpie TTS Multilingual | [NVIDIA Open Model License](https://huggingface.co/nvidia/magpie_tts_multilingual_357m) (B) | Best-documented scaling, but tier B, and its easiest server is NIM |
| Turn detection | LiveKit turn detector | LiveKit Model License (C here) | Barred outside LiveKit Agents |
| | TEN VAD | [Apache-2.0 plus an Agora non-compete](https://huggingface.co/TEN-framework/ten-vad/blob/main/LICENSE) (B) | Rejected on licence |
| Noise suppression | GTCRN; DeepFilterNet 3 | [MIT](https://raw.githubusercontent.com/Xiaobin-Rong/gtcrn/main/LICENSE); [MIT or Apache-2.0](https://raw.githubusercontent.com/Rikorose/DeepFilterNet/main/LICENSE) (A) | No Pipecat filter, and one vendor-run test found both raised Whisper's error rate: 14.3% raw, 20.1% and 34.0% filtered ([results](https://anecho.ai/data/nulltest/v1/results.json)). RNNoise was not among those results |
| | Krisp, Koala, ai-coustics | Vendor SDKs (C; terms not read) | Filters exist in the checkout but are not open |
| Media server | mediasoup; Pion; Janus | [ISC](https://raw.githubusercontent.com/versatica/mediasoup/master/LICENSE); [MIT](https://raw.githubusercontent.com/pion/webrtc/main/LICENSE); [GPL-3.0](https://raw.githubusercontent.com/meetecho/janus-gateway/master/COPYING) | No Pipecat transport |
| Telephony | Asterisk; FreeSWITCH | [GPL-2.0](https://raw.githubusercontent.com/asterisk/asterisk/master/LICENSE); [MPL-1.1](https://raw.githubusercontent.com/signalwire/freeswitch/master/LICENSE) (A·c) | Good if you already run a phone system. Community serializers exist; the FreeSWITCH one depends on an AGPL module |
| | Kamailio with rtpengine | [GPL](https://raw.githubusercontent.com/kamailio/kamailio/master/COPYING); [GPL-3.0](https://raw.githubusercontent.com/sipwise/rtpengine/master/LICENSE) (A·c) | Add as a SIP edge at scale, not as a bot connection |
| | jambonz | MIT files, but a [paid key](https://jambonz.org/self-hosting) to self-host | Excluded from both stacks |
| Orchestration | LiveKit Agents | [Apache-2.0](https://raw.githubusercontent.com/livekit/agents/main/LICENSE) (A) | Open and credible, but Pipecat is the chosen framework |
| | TEN Framework | [Apache-2.0 plus conditions](https://raw.githubusercontent.com/TEN-framework/ten-framework/main/LICENSE) (B) | Rejected: bars competing with Agora and hosting on end-user devices |
| Vector store | Qdrant, Milvus, Chroma, LanceDB | [Apache-2.0](https://raw.githubusercontent.com/qdrant/qdrant/master/LICENSE) (A) | Equally open. pgvector chosen because Postgres is already present |
| Object store | RustFS; Garage; Ceph | [Apache-2.0](https://raw.githubusercontent.com/rustfs/rustfs/main/LICENSE) (A); [AGPL-3.0](https://raw.githubusercontent.com/deuxfleurs-org/garage/master/LICENSE), [LGPL](https://raw.githubusercontent.com/ceph/ceph/main/COPYING) (A·c) | SeaweedFS preferred: permissive, and [officially supported by Langfuse](https://langfuse.com/self-hosting/deployment/infrastructure/blobstorage) |
| | MinIO | AGPL-3.0, [repository archived](https://github.com/minio/minio) | Do not adopt; unmaintained |
| Observability | Grafana, Loki, Tempo | [AGPL-3.0](https://raw.githubusercontent.com/grafana/grafana/main/LICENSE) (A·c) | Open source, and fine if unmodified |
| | SigNoz | [MIT outside its enterprise folders](https://raw.githubusercontent.com/SigNoz/signoz/main/LICENSE) (A core) | Equivalent alternative |
| | Arize Phoenix; Sentry server | [Elastic 2.0](https://raw.githubusercontent.com/Arize-ai/phoenix/main/LICENSE); [FSL-1.1](https://raw.githubusercontent.com/getsentry/sentry/master/LICENSE.md) (C) | Source-available, not open source |
| Guardrails | Granite Guardian 3.3; gpt-oss-safeguard-20b | [Apache-2.0](https://huggingface.co/ibm-granite/granite-guardian-3.3-8b), [Apache-2.0](https://huggingface.co/openai/gpt-oss-safeguard-20b) (A) | Interchangeable with Qwen3Guard on vLLM; not compared here |
| | `pipecat-guardrails` (community) | [BSD-2](https://raw.githubusercontent.com/Apoorv012/pipecat-guardrails/main/LICENSE) (A) | Possible starting point; not evaluated |
| Scaling | Ray, KServe, BentoML, vLLM production-stack | [Apache-2.0](https://raw.githubusercontent.com/kserve/kserve/master/LICENSE) (A) | All open. The deployment section covers the choice |

Smart Turn is the only turn model in this table that is both open and usable in Pipecat, but it is not the most accurate available. It scores 92.6% to 93.7% on its [own test set](https://huggingface.co/pipecat-ai/smart-turn-v3/blob/main/benchmarks/smart-turn-v3.2-cpu.md) and ranks near the bottom of the learned models in tests run by competing vendors, [Krisp's](https://krisp.ai/blog/voice-ai-turn-taking-interruption-prediction/) among them. Test it on real call audio.

### Licence traps to avoid

| Trap | Example | What it means here | Avoid it by |
|---|---|---|---|
| Framework-locked model | LiveKit turn detector: "can only use them together with the LiveKit Agents framework" ([licence](https://huggingface.co/livekit/turn-detector/blob/main/LICENSE)) | **Cannot be used in Pipecat at all**, not even as a separate service | Smart Turn v3.2 |
| Non-commercial TTS weights | XTTS-v2 ([Coqui licence](https://huggingface.co/coqui/XTTS-v2)); [F5-TTS](https://huggingface.co/SWivid/F5-TTS), [OmniVoice](https://huggingface.co/k2-fsa/OmniVoice), [Voxtral 4B TTS](https://huggingface.co/mistralai/Voxtral-4B-TTS-2603) (CC-BY-NC); [Breeze TTS 2](https://huggingface.co/BreezeBlue/Breeze-TTS-2) | No commercial calls. Breeze restricts the generated audio too. Pipecat still ships a deprecated `XTTSService` | Kokoro, Qwen3-TTS, Ming-3.0-tts |
| Revenue cap and hosting ban | [Fish Audio Drama 3](https://huggingface.co/fishaudio/drama-3/blob/main/LICENSE) | Free commercial use only below USD 500,000 annual revenue, and no hosted speech service at any revenue | Do not use for a platform |
| One family, several licences | Only [Phonon 31M](https://huggingface.co/gradium/phonon-31m-en) is Apache-2.0; other Phonon sizes are CC-BY-NC. [Qwen3.8-Flash-Next](https://huggingface.co/Qwen/Qwen3.8-Flash-Next/blob/main/LICENSE) is not Apache-2.0, unlike Qwen3.8 27B | A size change can break compliance | Check each repository |
| Restricted codec behind open weights | Gepard and NanoCodec | An Apache-2.0 label on the headline repository is not enough | Check every model downloaded at start-up |
| Non-commercial training data | Gepard was trained on "Emilia and EmoNet-Voice". An Emilia maintainer says the original subset "shouldn't be used to train models for commercial purpose" ([discussion](https://huggingface.co/datasets/amphion/Emilia-Dataset/discussions/22)); Gepard's card does not say which subset it used | A provenance risk, not a known breach by the user | Record it; ask the vendor |
| No licence at all | `gepard-vllm`; [kyutai/tts-voices](https://huggingface.co/kyutai/tts-voices) has no licence tag | No rights by default | Get a licence in writing |
| Copyleft inside the bot | `KokoroTTSService` loads [phonemizer](https://pypi.org/project/phonemizer/) (GPL-3.0-or-later); `PiperTTSService` loads [piper-tts](https://pypi.org/project/piper-tts/) (GPL-3.0-or-later) | Matters if you distribute the bot | Run text-to-speech as a separate server |
| AGPL network clause | Grafana, Loki, Tempo, Garage, and [mod_audio_stream](https://raw.githubusercontent.com/amigniter/mod_audio_stream/main/LICENSE) for FreeSWITCH | Modified versions offered over a network must be published | Run unmodified |
| Open core | `ee/` folders in Langfuse and SigNoz; `enterprise/` in [LiteLLM](https://raw.githubusercontent.com/BerriAI/litellm/main/LICENSE) | Those folders are not open source | Deploy the open edition only |
| Relicensed projects | Redis 8; [Terraform](https://raw.githubusercontent.com/hashicorp/terraform/main/LICENSE) and [Vault](https://raw.githubusercontent.com/hashicorp/vault/main/LICENSE) (BUSL-1.1) | An upgrade can change the licence | Valkey, OpenTofu, OpenBao |
| Defaults that bring non-open or abandoned parts back | Langfuse's [Compose file](https://raw.githubusercontent.com/langfuse/langfuse/main/docker-compose.yml) ships Redis 7 and MinIO images | Following the quick start undoes the audit | Override both images with Valkey and SeaweedFS |

One architectural rule avoids most of these: keep every model and every copyleft component behind a network API in its own container, and keep the bot process to permissively licensed Python packages.

### What Pipecat does not connect to yet

The sizes are the audit's estimates from reading the protocols. Nothing was prototyped.

| # | Gap | What must be built | Size | Needed by |
|---|---|---|---|---|
| 1 | No service for vLLM's `/v1/realtime`. `OpenAIRealtimeSTTService` uses 24 kHz audio and different events | `VLLMRealtimeSTTService`: stream 16 kHz audio, map partial and final transcripts, and send the end-of-utterance commit from Pipecat, because the server detects no turns ([protocol](https://docs.vllm.ai/en/latest/api/vllm/entrypoints/speech_to_text/realtime/api_router)) | Small: one file plus tests | Stack 1; WhisperLiveKit covers the interim |
| 2 | No service for Kyutai's `moshi-server` | Two services, for speech-to-text and text-to-speech | Medium; reference clients exist | Optional, Stack 1 |
| 3 | No service for sherpa-onnx's streaming server | One WebSocket service | Small | Optional, CPU or edge |
| 4 | The NeMo speech-to-text client lives outside the framework, pinned to Pipecat 0.0.98 ([repository](https://github.com/pipecat-ai/nemotron-january-2026)) | Port it to current APIs, package the server, confirm its licence | Small to medium | Stack 2 |
| 5 | No generic client for OpenAI-style speech servers. `OpenAITTSService` rejects any voice outside OpenAI's list and assumes 24 kHz (`services/openai/tts.py` L261-266) | A service with free-form voice names and a configurable sample rate. It would unlock Gepard, Qwen3-TTS and CosyVoice 3 on vLLM-Omni | Small | Stack 2 on vLLM-Omni; Stack 1 only for cloning |
| 6 | With `gepard-vllm`, an interrupted reply is missing from the conversation record, because the server sends no word timestamps | Add timestamps to the server, or subclass `CartesiaTTSService`. Also obtain a licence | Small | Stack 2 on `gepard-vllm` |
| 7 | Local 1.11.0 lacks native SIP, S3 recording storage, the jambonz serializer and speech-to-text transforms | Upgrade to 1.19.0 and work through deprecations | No new code, but testing | Either stack, if wanted |
| 8 | No guardrail or personal-data processor | Wrap Presidio as text transforms; add one processor for policy checks | Small | Both |
| 9 | No retrieval service | A function tool that embeds the query and searches pgvector | Small | Both |
| 10 | `RedisBus` and LiveKit untested on Valkey. Valkey claims [Redis 7.2 compatibility](https://valkey.io/clients/); LiveKit's documentation names only Redis | A test run. If LiveKit fails on Valkey, Redis 8 under AGPLv3 is still open source | No code expected | Both, where LiveKit SIP or `RedisBus` is used |
| 11 | WhisperLiveKit's Deepgram route is untested on 1.11.0 | A test run, then pin the `deepgram-sdk` version that works | No code expected | Stack 1, interim |

Gaps 5 and 6 are alternatives, one per Gepard server. **Stack 2 therefore needs four pieces of code (4, 8, 9 and either 5 or 6); Stack 1 needs two (8 and 9), plus gap 1 to replace the WhisperLiveKit interim.** The audit counts five for Stack 2 because it closes both 5 and 6. Gaps 8 and 9 matter only if you need guardrails and retrieval.

**What upgrading from 1.11.0 to 1.19.0 adds, and what it breaks**

| Version | Adds or changes | Effect on these stacks |
|---|---|---|
| 1.14.0 | Text transforms on `LLMTextProcessor` | A redaction hook for model output |
| 1.15.0 | `ClassifierUserTurnStopStrategy`, a classifier that judges whether the user's turn is complete ([releases](https://github.com/pipecat-ai/pipecat/releases)) | A second opinion on end of turn |
| 1.16.0 | jambonz serializer | Not used |
| 1.17.0 | Native `SIPTransport` with REFER-based transfers; text transforms on speech-to-text | SIP without LiveKit; redaction of transcripts. `max_concurrent_calls` defaults to 2 |
| 1.18.0 | Deprecates `OpenAITTSService`, for removal in 2.0.0 or the first release after 6 January 2027, whichever comes first | Its successor does not speak the same protocol, so gap 5 becomes more pressing |
| 1.18.0 | Settings passed straight to a service constructor, such as `voice="x"`, are ignored with a warning; the deprecated `voice_id=` still works | Use the `settings=` form, as below |
| 1.19.0 | `S3RecordingStorage` with a custom endpoint; `sip_call_transfer()`, which works on carrier trunks without REFER | Recording to SeaweedFS; phone transfers |
| Merged 16 December, the day before 1.19.0 | `DeepgramSTTService` drops Deepgram's SDK, and `frame.result` becomes a dict ([PR #7450](https://github.com/pipecat-ai/pipecat/pull/7450)) | **Retest WhisperLiveKit after upgrading**: its author checked 1.17.0 only |

Source, except where linked: [Pipecat changelog](https://github.com/pipecat-ai/pipecat/blob/main/CHANGELOG.md). The upgrade does **not** close gaps 1 to 6: 1.19.0 has no service for vLLM realtime, Kyutai, sherpa-onnx or Gepard ([services tree](https://github.com/pipecat-ai/pipecat/tree/v1.19.0/src/pipecat/services)).

### Paths that need no new code

Every row is **based on documentation or source reading and was not run**.

| Path | Pipecat class | Open server | Basis | Limits |
|---|---|---|---|---|
| Streaming speech-to-text | `DeepgramSTTService(base_url=...)` | WhisperLiveKit `/v1/listen`, hosting Voxtral, Qwen3-ASR or Whisper | [WhisperLiveKit guide](https://raw.githubusercontent.com/QuentinFuxa/WhisperLiveKit/main/docs/integrations.md), checked by its author on Pipecat 1.17.0 | Extra hop; needs voice activity detection in front |
| Same, second protocol | `OpenAIRealtimeSTTService(base_url=...)` | WhisperLiveKit `/v1/realtime` | [API document](https://raw.githubusercontent.com/QuentinFuxa/WhisperLiveKit/main/docs/API.md) | Plausible only |
| Segment speech-to-text | `OpenAISTTService(base_url=...)` | Speaches, or WhisperLiveKit's REST route | [Speaches](https://github.com/speaches-ai/speaches) | No partial transcripts |
| In-process speech-to-text | `WhisperSTTService`, `MoonshineSTTService` | None needed | Local source | No partial transcripts |
| Language model | `OpenAILLMService(base_url=...)` | vLLM, SGLang, llama.cpp | [vLLM tool calling](https://docs.vllm.ai/en/latest/features/tool_calling.html) | Each model needs its own tool-call parser |
| Text-to-speech | `CartesiaTTSService(url=...)` or `ElevenLabsTTSService(url=...)` | Kokoro-FastAPI | [Kokoro-FastAPI README](https://raw.githubusercontent.com/remsky/Kokoro-FastAPI/master/README.md) | Preset voices only |
| Text-to-speech, one CPU host | `PocketTTSService`, `KokoroTTSService` | None needed | Local source | Kokoro in-process loads GPL code |
| Browser | `SmallWebRTCTransport` | coturn | Local source | One-to-one calls |
| Phone | `LiveKitTransport` | LiveKit server with LiveKit SIP | [LiveKit SIP README](https://github.com/livekit/sip/blob/main/README.md) | Needs a Redis-protocol store |

The speech and language core of Stack 1 is then three constructors. They were instantiated against the local 1.11.0 source, but not connected to any server. Host names are placeholders.

```python
from pipecat.services.cartesia.tts import CartesiaTTSService
from pipecat.services.deepgram.stt import DeepgramSTTService
from pipecat.services.openai.llm import OpenAILLMService

# WhisperLiveKit, emulating Deepgram
stt = DeepgramSTTService(
    api_key="unused",
    base_url="ws://WHISPERLIVEKIT_HOST:8000",
    sample_rate=16000,
)

# vLLM, started with --enable-auto-tool-choice --tool-call-parser gemma4
llm = OpenAILLMService(
    api_key="unused",
    base_url="http://VLLM_HOST:8000/v1",
    settings=OpenAILLMService.Settings(model="google/gemma-4-31B-it"),
)

# Kokoro-FastAPI, emulating Cartesia
tts = CartesiaTTSService(
    api_key="unused",
    url="ws://KOKORO_HOST:8880/tts/websocket",
    settings=CartesiaTTSService.Settings(voice="am_michael"),
)
```

Vendor-named classes are a good bridge and a weak foundation. They tie an open deployment to another company's protocol, as the Deepgram rewrite shows, which is why gaps 1 and 5 are worth closing even where a path already exists.

### Corrections to the earlier report

| Earlier statement | Status | Corrected value |
|---|---|---|
| NVIDIA speech-to-text is all under the NVIDIA Open Model License | Corrected | English streaming model: yes. **Nemotron 3.5 ASR Streaming: OpenMDW-1.1** ([card](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b)) |
| The reference stack reaches Nemotron over Riva gRPC and is self-hostable | Corrected | Self-hostable, but only with a paid licence in production. No open server speaking Riva's protocol was found |
| LiveKit's turn detector is an alternative | Corrected | Not usable with Pipecat. LiveKit also plans to remove the text model in version 2.0 of its SDK ([docs](https://docs.livekit.io/agents/logic/turns/turn-detector/)) |
| Smart Turn weights, data and code are BSD-2 | Corrected | Weights and code are; the training data is [CC-BY-4.0](https://huggingface.co/datasets/pipecat-ai/smart-turn-data-v3.2-train) |
| Gepard "drops in with no new code" | Qualified | It connects, but its server has no licence and interrupted replies go unrecorded. vLLM-Omni is a second, licensed route that needs new code |
| Pipecat has no SIP endpoint, and its carrier WebSockets lack transfers | Outdated upstream | Native SIP with transfers since 1.17.0; still true of the local 1.11.0 |
| Worker handoff over Redis | Corrected | Name Valkey or PGMQ; Redis 8 is no longer permissively licensed |
| Upstream is at 1.15.0, four releases ahead | Corrected | Upstream is at 1.19.0, eight minor releases ahead |
| Licences "not verified": retrieval, guardrails, scaling | Now verified | pgvector PostgreSQL License; Qdrant, NeMo Guardrails, KEDA, Karpenter, Ray, KServe and BentoML Apache-2.0; Presidio MIT. Llama Guard is not open source |
| Qwen3-ASR 1.7B is the segment choice | Updated | Cohere Transcribe 2.0 for English and its 13 other languages; Qwen3-ASR for the rest |
| Gemma 4 31B and Qwen3.8 27B pass "about 96% to 98%" of voice-benchmark turns, level with Claude Haiku 4.5 | Corrected | **96.4%, and 95.1% to 96.0%**. Haiku 4.5 is no longer listed; Haiku 5.5 scores 97.2% with low reasoning and 94.7% with thinking off ([aiewf-eval](https://github.com/kwindla/aiewf-eval)) |
| Nemotron "beat" Deepgram and AssemblyAI on time to final transcript | Qualified | True of the raw numbers, but self-hosted against hosted, so not a fair comparison |
| Ming-3.0-tts about 1187; Eleven v4 leads at 1339 | Updated | 1174 ±12 and 1341 ±13 on 22 December. Eleven v4 is now fourth, within the margin of the leader at 1359 ±17 ([Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard)) |

**Where the research sources disagreed**

| Point | Disagreement | Resolution |
|---|---|---|
| Nemotron 3.5 licence | The deployment review left it unresolved | OpenMDW-1.1: both licence reviews read the model card |
| OpenMDW-1.1 tier | One review lists commercial use as unrestricted, the other puts it in tier B | Both hold. The terms are permissive, but OSI has not approved the licence, so it stays in B |
| Gepard on vLLM-Omni | The deployment notes call it an open pull request | The Gepard adapter and its settings file are on the [main branch](https://raw.githubusercontent.com/vllm-project/vllm-omni/main/vllm_omni/deploy/gepard.yaml). The open item is [PR #12727](https://github.com/vllm-project/vllm-omni/pull/12727), which speeds it up |
| Fish Audio Drama 3 | Tier B in one review, "restricted" in the other | The hosting ban makes it unusable for a speech platform. Whether a voice-agent platform counts as a "Hosted Service" is a legal question |
| jambonz | MIT licence files, but a paid key | Treated as commercial. Whether a build from source enforces the key was not tested |
| Qwen3-ASR 1.7B word error rate | 5.76% from an indexed copy, 6.15% on the live leaderboard | 6.15% used; the copy could not be reopened |
| Chatterbox | Listed as an option in one review, retired in the other | Retired, per its owner's README |
| gpt-oss-safeguard licence | Not read in one review | Apache-2.0, per the other review's reading of the card |
| Pipecat 1.19.0 date | 17 or 18 December | Changelog says 17; the package index says 18 |

### Open questions

- **Will nineninesix license `gepard-vllm`, and on what terms?** Only the vendor can answer, and it decides how Stack 2 serves Gepard.
- **Do NVIDIA's codec terms, and possible non-commercial training data, pass legal review?** Gepard's card links the June 2024 text of the licence, not the current one.
- **How do self-hosted Cohere Transcribe 2.0, Qwen3-ASR and Voxtral Realtime perform on your GPUs?** Most of the speed evidence for Stack 1 comes from hosted services.
- **Is Kokoro's voice good enough against Gepard's?** No blind test compares them. A small listening test on your own scripts would settle more than any public board.
- **Do the untested pairings hold?** WhisperLiveKit and Kokoro-FastAPI with Pipecat 1.11.0 and 1.19.0, and LiveKit and `RedisBus` on Valkey.
- **What licence covers the NeMo WebSocket server?** It is declared only in a `pyproject.toml` field, with no licence file.
- **Which tool-call parser does Qwen3.8 need on vLLM?** The Hermes parser is documented for Qwen3 in general, not confirmed for 3.8.
- **Will OSI approve OpenMDW-1.1?** If so, the multilingual Nemotron model moves to tier A.
- **Which other dependencies hide a restrictive licence?** Only the Kokoro and Piper Python packages were traced; no container scan was done.
