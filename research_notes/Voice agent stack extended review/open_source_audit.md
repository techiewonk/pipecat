# Open-source audit of the cascaded voice-agent stack and its Pipecat integration paths

Checked 25 December 2026 (UTC). "Local" means the checkout at `/home/user/pipecat` (Pipecat 1.11.0, released 17 Sep 2026). "Upstream" means Pipecat 1.19.0 (released 17 Dec 2026). Licence strings were read on that date from each project's LICENSE file or Hugging Face metadata; another agent verifies licence strings independently, so any difference between the two is an item to reconcile, not a settled fact.

Tier legend used in every table:

- **A**: strictly open. OSI-approved code licence; weights under Apache-2.0, MIT, BSD or CC-BY; no field-of-use or revenue limit.
- **A·c**: tier A, but copyleft (GPL, AGPL, LGPL, MPL). Open source, with obligations if you modify or distribute.
- **A·by**: tier A weights that require attribution (CC-BY-4.0).
- **B**: custom licence that allows commercial use with conditions.
- **C**: non-commercial, source-available, proprietary, or published with no licence at all.

## 1. What classification scheme separates strictly open, conditionally open and non-open components?

### Takeaway
One label per product is not enough: code, weights, codec or tokenizer, serving software and training data each carry their own licence and must be classified separately. On that basis most of the earlier reference stack is already tier A; the non-A pieces are NVIDIA's speech models (B) and Riva/NIM serving (C), Gepard's codec (B) and its vendor server (no licence), and a few infrastructure defaults (Redis 8, MinIO, jambonz, Grafana) that need a decision.

### Cited Findings
Licence texts read and the tier each one lands in:

| Licence (where it appears in this stack) | Terms that decide the tier | Tier | Source |
|---|---|---|---|
| Apache-2.0, MIT, BSD-2/3, ISC, PostgreSQL License | Permissive, OSI-approved | A | [OSI licence list](https://opensource.org/licenses) |
| CC-BY-4.0 on weights (Kyutai STT/TTS, Pocket TTS, Parakeet TDT v2/v3, Canary-1B v2) | Commercial use allowed; attribution required | A·by | [kyutai/stt-1b-en_fr](https://huggingface.co/kyutai/stt-1b-en_fr); [nvidia/parakeet-tdt-0.6b-v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) |
| GPL-2/3, AGPL-3.0, LGPL, MPL (Asterisk, Kamailio, FreeSWITCH, Grafana, Piper, espeak-ng) | OSI-approved copyleft | A·c | [OSI licence list](https://opensource.org/licenses) |
| NVIDIA Open Model License (Nemotron Speech Streaming en 0.6B, Parakeet EOU 120M, Magpie TTS, NanoCodec) | Commercial use allowed. Rights end automatically if a safety guardrail is bypassed without a comparable replacement, or on patent/copyright litigation. NVIDIA "may update this Agreement to comply with legal and regulatory requirements at any time", and the licensee must comply or stop using the model | B | [NVIDIA Open Model License](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-open-model-license/) |
| OpenMDW-1.1 (Nemotron 3.5 ASR Streaming 0.6B) | Use, modification and sharing "without restriction"; keep notices; termination on patent or copyright suits. Submitted to OSI on 13 Aug 2026 and still not approved | B (closest to A) | [OpenMDW-1.1 text](https://openmdw.ai/license/1-1/); [OSI submission](https://lists.opensource.org/pipermail/license-review_lists.opensource.org/2026-August/006125.html); [OSI blog, 10 Nov 2026: "awaiting OSI approval"](https://opensource.org/blog/open-source-ai-salons-shaping-the-osaid-together); [SPDX list of 25 Nov 2026: OpenMDW-1.0 `isOsiApproved: false`, and no 1.1 entry](https://raw.githubusercontent.com/spdx/license-list-data/main/json/details/OpenMDW-1.0.json) |
| LiveKit Model License (LiveKit turn detector) | "you may use these LiveKit models freely but can only use them together with the LiveKit Agents framework. You cannot use the LiveKit models on a standalone basis or with any other frameworks." | B on wording, **C for a Pipecat stack** | [livekit/turn-detector LICENSE](https://huggingface.co/livekit/turn-detector/blob/main/LICENSE) |
| FunASR Model License v1.1 (SenseVoiceSmall) | Free to use, copy, modify, share; must attribute and keep model names; "unjustified denigration" forfeits the licence; terms can be revised and take effect automatically | B | [FunASR MODEL_LICENSE](https://github.com/modelscope/FunASR/blob/main/MODEL_LICENSE); [SenseVoiceSmall card](https://huggingface.co/FunAudioLLM/SenseVoiceSmall) |
| BigScience Open RAIL-M (Supertonic 3) | Use-based restrictions that must be passed on to downstream users; the licensor reserves the "right to restrict (remotely or otherwise) usage of the Model in violation of this License" | B | [Supertone/supertonic-3](https://huggingface.co/Supertone/supertonic-3); [LICENSE](https://huggingface.co/Supertone/supertonic-3/blob/main/LICENSE) |
| Llama 4 Community License (Llama Guard 4, gated) | Custom licence with acceptable-use policy | B | [Llama-Guard-4-12B](https://huggingface.co/meta-llama/Llama-Guard-4-12B) |
| TEN Framework licence (TEN framework, TEN VAD) | Apache-2.0 "with the following additional conditions" | B | [TEN LICENSE](https://raw.githubusercontent.com/TEN-framework/ten-framework/main/LICENSE) |
| NeuTTS Open License v1.1 | "free research use and limited commercial use, while requiring a paid license for large-revenue commercial deployments" | B | [neutts LICENSE](https://raw.githubusercontent.com/neuphonic/neutts/main/LICENSE) |
| Coqui Public Model License (XTTS-v2), CC-BY-NC-4.0 (F5-TTS weights, Voxtral-4B-TTS-2603) | Non-commercial | C | [coqui/XTTS-v2](https://huggingface.co/coqui/XTTS-v2); [SWivid/F5-TTS](https://huggingface.co/SWivid/F5-TTS); [Voxtral-4B-TTS-2603](https://huggingface.co/mistralai/Voxtral-4B-TTS-2603) |
| Fish Audio Community License v1.0, updated 13 Oct 2026 (fish-speech code, Drama 3 weights) | Free for research and non-commercial use; "limited uses for a Commercial Purpose by Licensees whose Annual Revenue is less than the Revenue Threshold" | B | [fish-speech LICENSE](https://raw.githubusercontent.com/fishaudio/fish-speech/main/LICENSE); [fishaudio/drama-3](https://huggingface.co/fishaudio/drama-3) |
| Fish Audio Research License (S2 Pro weights) | Research licence | C | [fishaudio/s2-pro](https://huggingface.co/fishaudio/s2-pro) |
| Elastic License 2.0 (Arize Phoenix), FSL-1.1 (Sentry), BUSL-1.1 (Terraform, Vault), Dragonfly Source-Available License | Source-available; hosted-service or production limits | C | [Phoenix](https://raw.githubusercontent.com/Arize-ai/phoenix/main/LICENSE); [Sentry](https://raw.githubusercontent.com/getsentry/sentry/master/LICENSE.md); [Terraform](https://raw.githubusercontent.com/hashicorp/terraform/main/LICENSE); [Dragonfly](https://raw.githubusercontent.com/dragonflydb/dragonfly/main/LICENSE.md) |
| NVIDIA AI Enterprise / NVIDIA Software License Agreement (Riva, Speech NIM containers) | Paid licence for production self-hosting | C | [Speech NIM prerequisites](https://docs.nvidia.com/nim/speech/latest/get-started/prerequisites.html); [NIM EULA](https://docs.nvidia.com/nim/speech/latest/resources/eula.html) |

- Gemma 4 weights carry an `apache-2.0` tag on Hugging Face, while Gemma 3 still carries the custom `gemma` licence. The Gemma Terms of Use therefore no longer apply to the Gemma 4 choice in the reference stack. — [gemma-4-31B-it](https://huggingface.co/google/gemma-4-31B-it); [gemma-3-27b-it](https://huggingface.co/google/gemma-3-27b-it)
- OSI's own position is that an OSI-approved code licence does not make a model open source: "developers may share their code under an OSI-approved license while placing restrictions on how the model's weights can be used." — [OSI blog, 10 Nov 2026](https://opensource.org/blog/open-source-ai-salons-shaping-the-osaid-together)
- OSI's review of OpenMDW-1.1 had no decision three months after submission; the open point is a termination clause that covers copyright as well as patents. — [But Is It Open?, 12 Nov 2026](https://butisitopen.com/blog/openmdw-still-waiting)
- Gepard shows why per-artefact classification matters: weights Apache-2.0, codec NVIDIA Open Model License, vendor server with no licence file, training code Apache-2.0, training data drawn from a dataset that bundles a non-commercial corpus (details in section 5). — [gepard-1.0 card](https://huggingface.co/nineninesix/gepard-1.0); [gepard-vllm](https://github.com/nineninesix-ai/gepard-vllm); [gepard-train LICENSE](https://raw.githubusercontent.com/nineninesix-ai/gepard-train/main/LICENSE)

### Inferences
- The assignment's three tiers work if two flags are added. Copyleft (A·c) is open source but changes how a component can be embedded: it is safe behind a network API and risky when imported into the bot process. Attribution (A·by) is cheap but must be tracked for every CC-BY model shipped.
- A stack is only as open as its least open required artefact. A model with Apache-2.0 weights and a tier-B codec is tier B in practice, because the weights cannot produce audio without the codec.
- OpenMDW-1.1 is the least restrictive of the tier-B licences. If OSI approves it, Nemotron 3.5 ASR Streaming would move to tier A without any change to the model.
- A repository with no licence file grants no rights by default. It should be treated as tier C until the owner adds a licence, however open the project looks.

### Gaps
- The NanoCodec card links the June 2024 PDF of the NVIDIA Open Model License, while the Nemotron cards link the current web version. I read only the current web version and did not compare the two. — [NanoCodec card](https://huggingface.co/nvidia/nemo-nano-codec-22khz-1.89kbps-21.5fps)
- Whether training code and training data are public was checked only for Gepard and Kokoro. It was not checked for Voxtral Realtime, Qwen3-ASR, Qwen3-TTS, Gemma 4 or Qwen3.8, so none of them is claimed to meet the OSI Open Source AI Definition.
- No legal review was done. Tiers are a reading of the licence text, not legal advice.

## 2. Which tier does every layer of the stack fall into, and what replaces each non-open piece?

### Takeaway
Every layer has a tier-A option that connects to Pipecat today, except three: streaming ASR (zero-code only through WhisperLiveKit's Deepgram emulation, otherwise a new service), cloning-capable TTS (a new service), and native SIP (an upgrade from the local 1.11.0 to upstream 1.17.0 or later). Four defaults should be swapped: Riva/NIM for an open server, Redis 8 for Valkey, MinIO for SeaweedFS, and jambonz for LiveKit SIP or Pipecat's own SIP transport.

### Cited Findings

#### 2.1 Client SDKs

| Component | Licence | Tier | Pipecat path | Source |
|---|---|---|---|---|
| Pipecat client SDKs (web, iOS, Android, React Native) | BSD-2-Clause | A | RTVI protocol, `/home/user/pipecat/src/pipecat/processors/frameworks/rtvi.py` | [web](https://raw.githubusercontent.com/pipecat-ai/pipecat-client-web/main/LICENSE.md); [iOS](https://raw.githubusercontent.com/pipecat-ai/pipecat-client-ios/main/LICENSE); [Android](https://raw.githubusercontent.com/pipecat-ai/pipecat-client-android/main/LICENSE); [React Native](https://raw.githubusercontent.com/pipecat-ai/pipecat-client-react-native/main/LICENSE.md) |
| Voice UI Kit, SmallWebRTC prebuilt UI | BSD-2-Clause | A | Front end for `SmallWebRTCTransport` | [voice-ui-kit](https://raw.githubusercontent.com/pipecat-ai/voice-ui-kit/main/LICENSE); [small-webrtc-prebuilt](https://raw.githubusercontent.com/pipecat-ai/small-webrtc-prebuilt/main/LICENSE) |
| LiveKit client SDKs (JS, Swift, Android), components-js | Apache-2.0 | A | Clients for a LiveKit room that the bot joins through `LiveKitTransport` | [JS](https://raw.githubusercontent.com/livekit/client-sdk-js/main/LICENSE); [Swift](https://raw.githubusercontent.com/livekit/client-sdk-swift/main/LICENSE); [Android](https://raw.githubusercontent.com/livekit/client-sdk-android/main/LICENSE); [components-js](https://raw.githubusercontent.com/livekit/components-js/main/LICENSE) |
| SIP.js, JsSIP (browser softphones) | MIT | A | Not Pipecat-specific; talk to the PBX | [SIP.js](https://raw.githubusercontent.com/onsip/SIP.js/main/LICENSE.md); [JsSIP](https://raw.githubusercontent.com/versatica/JsSIP/master/LICENSE.md) |

#### 2.2 WebRTC media server and TURN

| Component | Licence | Tier | Pipecat path or note | Source |
|---|---|---|---|---|
| aiortc (Python WebRTC) | BSD-3-Clause | A | `SmallWebRTCTransport`, `/home/user/pipecat/src/pipecat/transports/smallwebrtc/transport.py` L951; ICE/TURN servers set with `ice_servers` in `connection.py` L247; extra `webrtc` in `/home/user/pipecat/pyproject.toml` L157 | [aiortc LICENSE](https://raw.githubusercontent.com/aiortc/aiortc/main/LICENSE) |
| LiveKit server (SFU) | Apache-2.0 | A | `LiveKitTransport`, `/home/user/pipecat/src/pipecat/transports/livekit/transport.py` L1244; extra `livekit` in pyproject L113 | [livekit LICENSE](https://raw.githubusercontent.com/livekit/livekit/master/LICENSE) |
| LiveKit Egress (recording) | Apache-2.0 | A | Runs beside the server; "The Egress service uses Redis messaging queues to load balance and communicate with your LiveKit server" | [egress LICENSE](https://raw.githubusercontent.com/livekit/egress/main/LICENSE); [egress docs](https://docs.livekit.io/transport/self-hosting/egress) |
| coturn | BSD-3-Clause | A | TURN for SmallWebRTC | [coturn LICENSE](https://raw.githubusercontent.com/coturn/coturn/master/LICENSE) |
| eturnal, STUNner (Kubernetes), pion/turn | Apache-2.0, MIT, MIT | A | Alternative TURN servers | [eturnal](https://raw.githubusercontent.com/processone/eturnal/master/LICENSE); [STUNner](https://raw.githubusercontent.com/l7mp/stunner/main/LICENSE); [pion/turn](https://raw.githubusercontent.com/pion/turn/main/LICENSE) |
| mediasoup, Pion WebRTC | ISC, MIT | A | No Pipecat transport | [mediasoup](https://raw.githubusercontent.com/versatica/mediasoup/master/LICENSE); [pion/webrtc](https://raw.githubusercontent.com/pion/webrtc/main/LICENSE) |
| Janus | GPL-3.0 | A·c | No Pipecat transport | [janus COPYING](https://raw.githubusercontent.com/meetecho/janus-gateway/master/COPYING) |

- LiveKit needs Redis as soon as there is more than one node, and always for SIP and Egress: "In distributed mode, Redis is required as shared data store and message bus"; "The SIP service and the LiveKit server communicate over Redis." — [LiveKit distributed docs](https://docs.livekit.io/home/self-hosting/distributed); [livekit/sip README](https://github.com/livekit/sip/blob/main/README.md)
- Self-hosted LiveKit is a "Single-home SFU" with "Single server per room" and "Up to ~3,000" participants per room, and its documentation marks these as absent from the open-source server ("N/A"): Krisp noise cancellation on SIP trunks, access-token revocation, built-in inference and managed agent hosting. Cross-region relay is also cloud-only: "The media relay logic for cross-region communication is not available in the self-hosted version." — [LiveKit community answer, 21 Jan 2026](https://community.livekit.io/t/do-i-need-a-global-redis-instance-for-multi-region-livekit-deployments/233); [self-hosting overview](https://docs.livekit.io/transport/self-hosting)

#### 2.3 SIP and telephony

| Component | Licence | Tier | Pipecat path or flag | Source |
|---|---|---|---|---|
| LiveKit SIP | Apache-2.0 | A | Bridges a SIP trunk into a LiveKit room; the bot joins with `LiveKitTransport`. Works with the local 1.11.0 | [livekit/sip LICENSE](https://raw.githubusercontent.com/livekit/sip/main/LICENSE.txt) |
| Pipecat `SIPTransport` on baresip-python | BSD-2-Clause (both); wheels link libre and baresip (BSD-3) | A | **Upstream only**, added in 1.17.0 (`src/pipecat/transports/sip/`, extra `pipecat-ai[sip]`). Not in the local 1.11.0, whose `transports/` has no `sip` directory. One call per `SIPConnection`; `max_concurrent_calls` defaults to 2 | [Pipecat changelog 1.17.0](https://github.com/pipecat-ai/pipecat/blob/main/CHANGELOG.md); [upstream source](https://github.com/pipecat-ai/pipecat/tree/v1.19.0/src/pipecat/transports/sip); [SIP transport docs](https://docs.pipecat.ai/api-reference/server/services/transport/sip.md); [baresip-python LICENSE](https://raw.githubusercontent.com/daily-co/baresip-python/main/LICENSE); [baresip LICENSE](https://raw.githubusercontent.com/baresip/baresip/main/LICENSE) |
| Asterisk | GPL-2.0 | A·c | Registrar/PBX for `SIPTransport`, or community `pipecat-asterisk` serializer (BSD) over Asterisk's WebSocket channel | [asterisk LICENSE](https://raw.githubusercontent.com/asterisk/asterisk/master/LICENSE); [pipecat-asterisk](https://raw.githubusercontent.com/NikolayShakin/pipecat-asterisk/main/LICENSE); [docs](https://docs.pipecat.ai/api-reference/server/services/serializers/asterisk.md) |
| FreeSWITCH | MPL-1.1 | A·c | Community `pipecat-freeswitch` serializer (BSD-2). It depends on `mod_audio_stream`, which is **AGPL-3.0** | [freeswitch LICENSE](https://raw.githubusercontent.com/signalwire/freeswitch/master/LICENSE); [pipecat-freeswitch](https://raw.githubusercontent.com/marujofln/pipecat-freeswitch/main/LICENSE); [mod_audio_stream LICENSE](https://raw.githubusercontent.com/amigniter/mod_audio_stream/main/LICENSE); [docs](https://docs.pipecat.ai/api-reference/server/services/serializers/freeswitch.md) |
| Kamailio, OpenSIPS (SIP proxy, registrar, SBC) | GPL-2.0-or-later | A·c | Signalling only; pair with rtpengine for media | [kamailio COPYING](https://raw.githubusercontent.com/kamailio/kamailio/master/COPYING); [opensips COPYING](https://raw.githubusercontent.com/OpenSIPS/opensips/master/COPYING) |
| rtpengine (media proxy) | GPL-3.0 | A·c | Used with Kamailio/OpenSIPS | [rtpengine LICENSE](https://raw.githubusercontent.com/sipwise/rtpengine/master/LICENSE) |
| drachtio-server, drachtio-srf | MIT | A | SIP application server; no Pipecat integration | [drachtio-server](https://raw.githubusercontent.com/drachtio/drachtio-server/main/LICENSE); [drachtio-srf](https://raw.githubusercontent.com/drachtio/drachtio-srf/main/LICENSE) |
| jambonz | Component repos MIT, but the vendor states "Running a self-hosted jambonz system requires a license key" | A on paper, **commercial in practice** | Upstream `JambonzFrameSerializer` (added 1.16.0); not in local 1.11.0 | [feature-server LICENSE](https://raw.githubusercontent.com/jambonz/jambonz-feature-server/main/LICENSE); [api-server LICENSE](https://raw.githubusercontent.com/jambonz/jambonz-api-server/main/LICENSE); [jambonz self-hosting](https://docs.jambonz.org/self-hosting/overview); [serializer docs](https://docs.pipecat.ai/api-reference/server/services/serializers/jambonz.md) |
| SIPhon PBX + `pipecat-siphon` | MIT | A | Community serializer | [siphon-pbx](https://raw.githubusercontent.com/siphon-project/siphon-pbx/main/LICENSE); [pipecat-siphon](https://raw.githubusercontent.com/siphon-project/pipecat-siphon/main/LICENSE) |
| Carrier WebSocket serializers (Twilio, Telnyx, Plivo, Vonage, Exotel, Genesys) | Pipecat code BSD-2; the carriers are hosted services | Code A, service C | `/home/user/pipecat/src/pipecat/serializers/` | [pipecat LICENSE](https://raw.githubusercontent.com/pipecat-ai/pipecat/main/LICENSE) |

#### 2.4 Orchestration

| Component | Licence | Tier | Note | Source |
|---|---|---|---|---|
| Pipecat, Pipecat Flows | BSD-2-Clause | A | The reference orchestrator | [pipecat](https://raw.githubusercontent.com/pipecat-ai/pipecat/main/LICENSE); [pipecat-flows](https://raw.githubusercontent.com/pipecat-ai/pipecat-flows/main/LICENSE) |
| LiveKit Agents | Apache-2.0 | A | Alternative orchestrator; the only framework the LiveKit turn detector may be used with | [agents LICENSE](https://raw.githubusercontent.com/livekit/agents/main/LICENSE) |
| Dograh (Pipecat-based platform) | BSD-2-Clause | A | Alternative platform layer | [dograh LICENSE](https://raw.githubusercontent.com/dograh-hq/dograh/main/LICENSE) |
| TEN Framework | Apache-2.0 plus additional conditions | B | Avoid for a strictly open stack | [TEN LICENSE](https://raw.githubusercontent.com/TEN-framework/ten-framework/main/LICENSE) |
| LiteLLM (LLM gateway) | MIT outside `enterprise/` | A core | Optional router in front of vLLM | [litellm LICENSE](https://raw.githubusercontent.com/BerriAI/litellm/main/LICENSE) |

#### 2.5 VAD, turn detection, noise suppression

| Component | Licence | Tier | Pipecat path or flag | Source |
|---|---|---|---|---|
| Silero VAD | MIT | A | `SileroVADAnalyzer`, `/home/user/pipecat/src/pipecat/audio/vad/silero.py` L130 (ONNX bundled) | [silero-vad LICENSE](https://raw.githubusercontent.com/snakers4/silero-vad/master/LICENSE) |
| Smart Turn v3 (code and weights) | BSD-2-Clause | A | `LocalSmartTurnAnalyzerV3`, `/home/user/pipecat/src/pipecat/audio/turn/smart_turn/local_smart_turn_v3.py` L28, with `data/smart-turn-v3.2-cpu.onnx` bundled; `HttpSmartTurnAnalyzer` (`http_smart_turn.py` L24) for a remote server | [smart-turn LICENSE](https://raw.githubusercontent.com/pipecat-ai/smart-turn/main/LICENSE); [smart-turn-v3 weights](https://huggingface.co/pipecat-ai/smart-turn-v3) |
| LiveKit turn detector | LiveKit Model License | C for Pipecat | Not usable outside LiveKit Agents | [LICENSE](https://huggingface.co/livekit/turn-detector/blob/main/LICENSE) |
| NVIDIA Parakeet Realtime EOU 120M | NVIDIA Open Model License | B | Not needed; Smart Turn covers it | [card](https://huggingface.co/nvidia/parakeet_realtime_eou_120m-v1) |
| TEN VAD | TEN licence (Apache-2.0 plus conditions) | B | Community `pipecat-ten-vad` wrapper (MIT) | [ten-vad LICENSE](https://raw.githubusercontent.com/TEN-framework/ten-vad/main/LICENSE); [docs](https://docs.pipecat.ai/api-reference/server/services/vad/ten-vad.md) |
| RNNoise + pyrnnoise | BSD-3-Clause, Apache-2.0 | A | `RNNoiseFilter`, `/home/user/pipecat/src/pipecat/audio/filters/rnnoise_filter.py` L28; extra `rnnoise` in pyproject L129 | [rnnoise COPYING](https://raw.githubusercontent.com/xiph/rnnoise/main/COPYING); [pyrnnoise LICENSE](https://raw.githubusercontent.com/pengzhendong/pyrnnoise/master/LICENSE) |
| DeepFilterNet, GTCRN | MIT/Apache-2.0, MIT | A | No filter in the local checkout; would need a `BaseAudioFilter` subclass | [DeepFilterNet](https://raw.githubusercontent.com/Rikorose/DeepFilterNet/main/LICENSE); [gtcrn](https://raw.githubusercontent.com/Xiaobin-Rong/gtcrn/main/LICENSE) |
| Krisp VIVA, Picovoice Koala, ai-coustics filters | Vendor SDKs (Koala needs a Picovoice access key) | C | Present in the local checkout but not open: `/home/user/pipecat/src/pipecat/audio/filters/krisp_viva_filter.py`, `koala_filter.py` L37, `aic_filter.py` | local files |

#### 2.6 Speech models and their servers (summary; detail in sections 3 to 5)

| Layer | Earlier recommendation | Tier | Tier-A replacement | Source |
|---|---|---|---|---|
| Streaming ASR model | Nemotron Speech Streaming en 0.6B | B (NVIDIA Open Model License) | Voxtral Mini 4B Realtime (Apache-2.0), Qwen3-ASR (Apache-2.0), Kyutai STT (CC-BY-4.0), Moonshine v2 (MIT), sherpa-onnx Zipformer (Apache-2.0) | [Nemotron card](https://huggingface.co/nvidia/nemotron-speech-streaming-en-0.6b); `/home/user/pipecat/reports/Cascaded voice agent production stacks.md` L83 |
| Streaming ASR model (multilingual) | Nemotron 3.5 ASR Streaming 0.6B | B (OpenMDW-1.1, not NVIDIA Open Model License) | Same as above | [card](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b) |
| ASR server | Riva / Speech NIM over gRPC | C (NVIDIA AI Enterprise) | vLLM realtime, WhisperLiveKit, Kyutai moshi-server, sherpa-onnx, a NeMo WebSocket server | [NIM prerequisites](https://docs.nvidia.com/nim/speech/latest/get-started/prerequisites.html) |
| LLM | Gemma 4 31B or Qwen3.8 27B on vLLM or SGLang | A | None needed | [gemma-4-31B-it](https://huggingface.co/google/gemma-4-31B-it); [Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) |
| TTS model | Gepard 1.0/1.1 | Weights A, codec B | Kokoro-82M, Qwen3-TTS, CosyVoice 3 (Apache-2.0); Kyutai TTS, Pocket TTS (CC-BY-4.0) | [gepard-1.0 card](https://huggingface.co/nineninesix/gepard-1.0) |
| TTS server | `gepard-vllm` | C (no licence file) | vLLM-Omni (Apache-2.0) serves Gepard 1.0; Kokoro-FastAPI (Apache-2.0) | [gepard-vllm](https://github.com/nineninesix-ai/gepard-vllm); [vLLM-Omni TTS README](https://github.com/vllm-project/vllm-omni/blob/main/examples/online_serving/text_to_speech/README.md) |

#### 2.7 Knowledge base, memory, tools

| Component | Licence | Tier | Pipecat path or note | Source |
|---|---|---|---|---|
| PostgreSQL + pgvector | PostgreSQL License | A | No built-in retriever service; call it from an LLM function tool | [postgres COPYRIGHT](https://raw.githubusercontent.com/postgres/postgres/master/COPYRIGHT); [pgvector LICENSE](https://raw.githubusercontent.com/pgvector/pgvector/master/LICENSE) |
| Qdrant, Milvus, Chroma, LanceDB | Apache-2.0 | A | Same: function tool | [qdrant](https://raw.githubusercontent.com/qdrant/qdrant/master/LICENSE); [milvus](https://raw.githubusercontent.com/milvus-io/milvus/master/LICENSE); [chroma](https://raw.githubusercontent.com/chroma-core/chroma/main/LICENSE); [lancedb](https://raw.githubusercontent.com/lancedb/lancedb/main/LICENSE) |
| Weaviate | BSD-3-Clause outside the `wl` directory; "Weaviate License" inside it | A core | Open-core layout | [weaviate LICENSE](https://raw.githubusercontent.com/weaviate/weaviate/main/LICENSE) |
| Embedding and reranking models | Qwen3-Embedding-0.6B Apache-2.0; bge-m3 MIT; bge-reranker-v2-m3 Apache-2.0 | A | Serve with TEI (Apache-2.0) or Infinity (MIT) | [Qwen3-Embedding](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B); [bge-m3](https://huggingface.co/BAAI/bge-m3); [bge-reranker](https://huggingface.co/BAAI/bge-reranker-v2-m3); [TEI](https://raw.githubusercontent.com/huggingface/text-embeddings-inference/main/LICENSE); [infinity](https://raw.githubusercontent.com/michaelfeil/infinity/main/LICENSE) |
| mem0 | Apache-2.0 | A | `Mem0MemoryService`, `/home/user/pipecat/src/pipecat/services/mem0/memory.py` L39 | [mem0 LICENSE](https://raw.githubusercontent.com/mem0ai/mem0/main/LICENSE) |
| Model Context Protocol, Python SDK | Specification repository moving from MIT to Apache-2.0 (new contributions Apache-2.0); Python SDK MIT | A | `MCPClient`, `/home/user/pipecat/src/pipecat/services/mcp_service.py` L188; extra `mcp` in pyproject L116 | [MCP spec](https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/main/LICENSE); [python-sdk](https://raw.githubusercontent.com/modelcontextprotocol/python-sdk/main/LICENSE) |

#### 2.8 State stores and buses

| Component | Licence | Tier | Pipecat path or flag | Source |
|---|---|---|---|---|
| Valkey | BSD-3-Clause | A | `RedisBus`, `/home/user/pipecat/src/pipecat/bus/network/redis.py` L27, through redis-py (MIT). Not tested on Valkey by me | [valkey COPYING](https://raw.githubusercontent.com/valkey-io/valkey/master/COPYING); [redis-py LICENSE](https://raw.githubusercontent.com/redis/redis-py/master/LICENSE) |
| Redis 8 and later | Tri-licence: RSALv2, SSPLv1 or AGPLv3 | A·c only if taken under AGPLv3 | Replace with Valkey | [Redis licences](https://redis.io/legal/licenses); [redis LICENSE.txt](https://raw.githubusercontent.com/redis/redis/master/LICENSE.txt) |
| PGMQ (Postgres message queue) | PostgreSQL License | A | `PgmqBus`, `/home/user/pipecat/src/pipecat/bus/network/pgmq.py` L31 | [pgmq LICENSE](https://raw.githubusercontent.com/pgmq/pgmq/main/LICENSE) |
| KeyDB, Garnet | BSD-3-Clause, MIT | A | Redis-protocol alternatives; untested | [KeyDB](https://raw.githubusercontent.com/Snapchat/KeyDB/main/COPYING); [garnet](https://raw.githubusercontent.com/microsoft/garnet/main/LICENSE) |
| Dragonfly | Dragonfly Source-Available License | C | Avoid | [dragonfly LICENSE](https://raw.githubusercontent.com/dragonflydb/dragonfly/main/LICENSE.md) |
| NATS | Apache-2.0 | A | No Pipecat bus implementation | [nats-server LICENSE](https://raw.githubusercontent.com/nats-io/nats-server/main/LICENSE) |

- Valkey states that "Anything that speaks the Redis 7.2 wire protocol works with Valkey 7.2 and later, so most existing clients need no changes to migrate." — [Valkey clients](https://valkey.io/clients/)

#### 2.9 Observability

| Component | Licence | Tier | Pipecat path or flag | Source |
|---|---|---|---|---|
| OpenTelemetry (SDK, Collector) | Apache-2.0 | A | `/home/user/pipecat/src/pipecat/utils/tracing/` (`setup.py`, `service_decorators.py`, `turn_trace_observer.py`); extra `tracing` in pyproject L154 | [otel-python](https://raw.githubusercontent.com/open-telemetry/opentelemetry-python/main/LICENSE); [collector](https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector/main/LICENSE) |
| Langfuse | MIT core; `ee/` folders under a commercial licence | A core, C for `ee` | Receives Pipecat's OTLP spans | [langfuse LICENSE](https://raw.githubusercontent.com/langfuse/langfuse/main/LICENSE); [enterprise key features](https://langfuse.com/self-hosting/license-key) |
| Jaeger, Prometheus, VictoriaMetrics, ClickHouse, Grafana Alloy | Apache-2.0 | A | Trace and metric back ends | [jaeger](https://raw.githubusercontent.com/jaegertracing/jaeger/main/LICENSE); [prometheus](https://raw.githubusercontent.com/prometheus/prometheus/main/LICENSE); [VictoriaMetrics](https://raw.githubusercontent.com/VictoriaMetrics/VictoriaMetrics/master/LICENSE); [ClickHouse](https://raw.githubusercontent.com/ClickHouse/ClickHouse/master/LICENSE); [alloy](https://raw.githubusercontent.com/grafana/alloy/main/LICENSE) |
| OpenLIT, Opik, Laminar, Helicone | Apache-2.0 | A | LLM observability alternatives | [openlit](https://raw.githubusercontent.com/openlit/openlit/main/LICENSE); [opik](https://raw.githubusercontent.com/comet-ml/opik/main/LICENSE); [lmnr](https://raw.githubusercontent.com/lmnr-ai/lmnr/main/LICENSE.md); [helicone](https://raw.githubusercontent.com/Helicone/helicone/main/LICENSE) |
| SigNoz | MIT outside `ee/` and `cmd/enterprise/` | A core | Open-core layout | [signoz LICENSE](https://raw.githubusercontent.com/SigNoz/signoz/main/LICENSE) |
| Grafana, Loki, Tempo, Mimir | AGPL-3.0 | A·c | Fine unmodified; modifications offered over a network must be published | [grafana](https://raw.githubusercontent.com/grafana/grafana/main/LICENSE); [loki](https://raw.githubusercontent.com/grafana/loki/main/LICENSE); [tempo](https://raw.githubusercontent.com/grafana/tempo/main/LICENSE); [mimir](https://raw.githubusercontent.com/grafana/mimir/main/LICENSE) |
| OpenObserve | AGPL-3.0 | A·c | Alternative | [openobserve LICENSE](https://raw.githubusercontent.com/openobserve/openobserve/main/LICENSE) |
| Arize Phoenix | Elastic License 2.0 | C | Avoid | [phoenix LICENSE](https://raw.githubusercontent.com/Arize-ai/phoenix/main/LICENSE) |
| Sentry server | FSL-1.1 | C | SDK is MIT; `/home/user/pipecat/src/pipecat/processors/metrics/sentry.py` | [sentry LICENSE](https://raw.githubusercontent.com/getsentry/sentry/master/LICENSE.md); [sentry-python LICENSE](https://raw.githubusercontent.com/getsentry/sentry-python/master/LICENSE) |
| Pipecat Whisker, Tail (debuggers) | BSD-2-Clause | A | Development tools | [whisker](https://raw.githubusercontent.com/pipecat-ai/whisker/main/LICENSE); [tail](https://raw.githubusercontent.com/pipecat-ai/tail/main/LICENSE) |

- Self-hosted Langfuse needs four stores: PostgreSQL, ClickHouse ("the main OLAP storage solution"; Langfuse v4 needs ClickHouse 25.12 or later, and I found no documented substitute), Redis or Valkey, and S3-compatible blob storage. Valkey 8 or later has "Official" support, and the Helm chart bundles the Valkey chart from chart version 2.0.0; SeaweedFS has "Official" support for blob storage. — [Langfuse self-hosting](https://langfuse.com/self-hosting); [cache](https://langfuse.com/self-hosting/deployment/infrastructure/cache); [blob storage](https://langfuse.com/self-hosting/deployment/infrastructure/blobstorage); [ClickHouse](https://langfuse.com/self-hosting/deployment/infrastructure/clickhouse)
- Langfuse's default Docker Compose file still ships `docker.io/redis:7` and a MinIO image (`cgr.dev/chainguard/minio`). — [docker-compose.yml](https://raw.githubusercontent.com/langfuse/langfuse/main/docker-compose.yml)
- Langfuse's enterprise key gates project-level roles, data-retention policies, server-side data masking, audit logs, SCIM and the instance management API. ClickHouse acquired Langfuse on 16 January 2026. — [licence key](https://langfuse.com/self-hosting/license-key); [Langfuse handbook](https://langfuse.com/handbook/chapters/story)

#### 2.10 Object storage and recording

| Component | Licence | Tier | Note | Source |
|---|---|---|---|---|
| SeaweedFS | Apache-2.0 | A | Recommended S3-compatible store | [seaweedfs LICENSE](https://raw.githubusercontent.com/seaweedfs/seaweedfs/master/LICENSE) |
| RustFS, Apache Ozone | Apache-2.0 | A | Alternatives | [rustfs](https://raw.githubusercontent.com/rustfs/rustfs/main/LICENSE); [ozone](https://raw.githubusercontent.com/apache/ozone/master/LICENSE.txt) |
| Garage | AGPL-3.0 | A·c | Alternative | [garage LICENSE](https://raw.githubusercontent.com/deuxfleurs-org/garage/master/LICENSE) |
| Ceph | LGPL-2.1 or LGPL-3 | A·c | Heavier alternative | [ceph COPYING](https://raw.githubusercontent.com/ceph/ceph/main/COPYING) |
| MinIO | AGPL-3.0, repository archived and marked no longer maintained | A·c on paper; **do not adopt** | The maintained product is the commercial AIStor | [minio repo](https://github.com/minio/minio); [MinIO pricing](https://min.io/pricing) |

- Pipecat gained `S3RecordingStorage` (with an `endpoint_url` for S3-compatible stores) in upstream 1.19.0. The local 1.11.0 has no `audio/recording/` package; recording there goes through `/home/user/pipecat/src/pipecat/processors/audio/audio_buffer_processor.py` plus your own upload code. — [Pipecat changelog 1.19.0](https://github.com/pipecat-ai/pipecat/blob/main/CHANGELOG.md)

#### 2.11 Guardrails, PII and evaluation

| Component | Licence | Tier | Pipecat path or note | Source |
|---|---|---|---|---|
| NeMo Guardrails | Apache-2.0 | A | No processor in the local checkout | [LICENSE](https://raw.githubusercontent.com/NVIDIA-NeMo/Guardrails/main/LICENSE.md) |
| Microsoft Presidio (PII) | MIT | A | Use as a `text_transforms` callable | [presidio LICENSE](https://raw.githubusercontent.com/microsoft/presidio/main/LICENSE) |
| Guardrails AI, LLM Guard, GLiNER, spaCy | Apache-2.0, MIT, Apache-2.0, MIT | A | Libraries | [guardrails](https://raw.githubusercontent.com/guardrails-ai/guardrails/main/LICENSE); [llm-guard](https://raw.githubusercontent.com/protectai/llm-guard/main/LICENSE); [GLiNER](https://raw.githubusercontent.com/urchade/GLiNER/main/LICENSE); [spaCy](https://raw.githubusercontent.com/explosion/spaCy/main/LICENSE) |
| Guard models: Qwen3Guard-Gen-8B, Granite Guardian 3.3 8B, gpt-oss-safeguard-20b | Apache-2.0 | A | Serve on vLLM like any LLM | [Qwen3Guard](https://huggingface.co/Qwen/Qwen3Guard-Gen-8B); [Granite Guardian](https://huggingface.co/ibm-granite/granite-guardian-3.3-8b); [gpt-oss-safeguard](https://huggingface.co/openai/gpt-oss-safeguard-20b) |
| Llama Guard 4 | Llama 4 Community License, gated | B | Not needed | [card](https://huggingface.co/meta-llama/Llama-Guard-4-12B) |
| `pipecat-guardrails` (community) | BSD-2-Clause | A | Community extension | [LICENSE](https://raw.githubusercontent.com/Apoorv012/pipecat-guardrails/main/LICENSE); [docs](https://docs.pipecat.ai/api-reference/server/extensions/pipecat-guardrails.md) |
| Pipecat evals | BSD-2-Clause | A | `/home/user/pipecat/src/pipecat/evals/`; the release suite uses a local Ollama judge (`gemma4:12b`) with Kokoro and Moonshine for audio, per `/home/user/pipecat/AGENTS.md` | local files |
| ServiceNow EVA, voicetest, promptfoo, DeepEval, Pipecat stt-benchmark | MIT, Apache-2.0, MIT, Apache-2.0, BSD-2 | A | External eval tools | [eva](https://raw.githubusercontent.com/ServiceNow/eva/main/LICENSE); [voicetest](https://raw.githubusercontent.com/voicetestdev/voicetest/main/LICENSE); [promptfoo](https://raw.githubusercontent.com/promptfoo/promptfoo/main/LICENSE); [deepeval](https://raw.githubusercontent.com/confident-ai/deepeval/main/LICENSE.md); [stt-benchmark](https://raw.githubusercontent.com/pipecat-ai/stt-benchmark/main/LICENSE) |

- Pipecat's text-rewriting hook, `text_transforms`, exists on `TTSService` in the local 1.11.0 (`/home/user/pipecat/src/pipecat/services/tts_service.py` L180). Upstream added it to `LLMTextProcessor` in 1.14.0 and to `STTService` in 1.17.0, where the changelog gives redacting card numbers as the example. — [Pipecat changelog](https://github.com/pipecat-ai/pipecat/blob/main/CHANGELOG.md)

#### 2.12 Kubernetes, GPU plumbing, infrastructure as code

| Component | Licence | Tier | Flag | Source |
|---|---|---|---|---|
| Kubernetes, k3s, KEDA, Karpenter, Argo CD, cert-manager, Envoy | Apache-2.0 | A | None | [kubernetes](https://raw.githubusercontent.com/kubernetes/kubernetes/master/LICENSE); [k3s](https://raw.githubusercontent.com/k3s-io/k3s/main/LICENSE); [keda](https://raw.githubusercontent.com/kedacore/keda/main/LICENSE); [karpenter](https://raw.githubusercontent.com/kubernetes-sigs/karpenter/main/LICENSE); [argo-cd](https://raw.githubusercontent.com/argoproj/argo-cd/master/LICENSE); [cert-manager](https://raw.githubusercontent.com/cert-manager/cert-manager/master/LICENSE); [envoy](https://raw.githubusercontent.com/envoyproxy/envoy/main/LICENSE) |
| Traefik | MIT | A | None | [traefik LICENSE](https://raw.githubusercontent.com/traefik/traefik/master/LICENSE.md) |
| NVIDIA GPU Operator, device plugin, container toolkit | Source Apache-2.0 | Source A; shipped images and driver C | The operator's container images and the driver image are distributed under NVIDIA's proprietary product terms | [gpu-operator LICENSE](https://raw.githubusercontent.com/NVIDIA/gpu-operator/main/LICENSE); [device plugin](https://raw.githubusercontent.com/NVIDIA/k8s-device-plugin/main/LICENSE); [container toolkit](https://raw.githubusercontent.com/NVIDIA/nvidia-container-toolkit/main/LICENSE); [GPU Operator docs](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/index.html) |
| NVIDIA open GPU kernel modules | MIT/GPLv2 | A | Kernel side only; the user-space driver and CUDA remain closed | [COPYING](https://raw.githubusercontent.com/NVIDIA/open-gpu-kernel-modules/main/COPYING) |
| OpenTofu, OpenBao | MPL-2.0 | A·c | Replace Terraform and Vault (BUSL-1.1, tier C) | [opentofu](https://raw.githubusercontent.com/opentofu/opentofu/main/LICENSE); [openbao](https://raw.githubusercontent.com/openbao/openbao/main/LICENSE); [terraform](https://raw.githubusercontent.com/hashicorp/terraform/main/LICENSE); [vault](https://raw.githubusercontent.com/hashicorp/vault/main/LICENSE) |

#### 2.13 Model-serving frameworks

| Component | Licence | Tier | Role | Source |
|---|---|---|---|---|
| vLLM, vLLM-Omni, vLLM production-stack, AIBrix | Apache-2.0 | A | LLM, realtime ASR, TTS serving and routing | [vllm](https://raw.githubusercontent.com/vllm-project/vllm/main/LICENSE); [vllm-omni](https://raw.githubusercontent.com/vllm-project/vllm-omni/main/LICENSE); [production-stack](https://raw.githubusercontent.com/vllm-project/production-stack/main/LICENSE); [aibrix](https://raw.githubusercontent.com/vllm-project/aibrix/main/LICENSE) |
| SGLang | Apache-2.0 | A | LLM serving | [sglang LICENSE](https://raw.githubusercontent.com/sgl-project/sglang/main/LICENSE) |
| llama.cpp, Ollama | MIT | A | LLM serving on CPU or small GPUs | [llama.cpp](https://raw.githubusercontent.com/ggml-org/llama.cpp/master/LICENSE); [ollama](https://raw.githubusercontent.com/ollama/ollama/main/LICENSE) |
| Hugging Face TGI, TEI | Apache-2.0 | A | LLM and embedding serving | [TGI](https://raw.githubusercontent.com/huggingface/text-generation-inference/main/LICENSE); [TEI](https://raw.githubusercontent.com/huggingface/text-embeddings-inference/main/LICENSE) |
| Triton Inference Server | BSD-3-Clause | A | Generic model server | [triton LICENSE](https://raw.githubusercontent.com/triton-inference-server/server/main/LICENSE) |
| NVIDIA Dynamo, KServe, Ray, BentoML, LitServe | Apache-2.0 | A | Orchestration and serving | [dynamo](https://raw.githubusercontent.com/ai-dynamo/dynamo/main/LICENSE); [kserve](https://raw.githubusercontent.com/kserve/kserve/master/LICENSE); [ray](https://raw.githubusercontent.com/ray-project/ray/master/LICENSE); [BentoML](https://raw.githubusercontent.com/bentoml/BentoML/main/LICENSE); [LitServe](https://raw.githubusercontent.com/Lightning-AI/LitServe/main/LICENSE) |
| NeMo, sherpa-onnx, ONNX Runtime, CTranslate2, faster-whisper | Apache-2.0, Apache-2.0, MIT, MIT, MIT | A | Speech runtimes | [NeMo](https://raw.githubusercontent.com/NVIDIA-NeMo/NeMo/main/LICENSE); [sherpa-onnx](https://raw.githubusercontent.com/k2-fsa/sherpa-onnx/master/LICENSE); [onnxruntime](https://raw.githubusercontent.com/microsoft/onnxruntime/main/LICENSE); [CTranslate2](https://raw.githubusercontent.com/OpenNMT/CTranslate2/master/LICENSE); [faster-whisper](https://raw.githubusercontent.com/SYSTRAN/faster-whisper/master/LICENSE) |
| TensorRT-LLM | Apache-2.0 "unless otherwise specified"; seven kernel directories (precompiled attention and GEMM kernels) are under the NVIDIA Software License Agreement with product-specific terms | A for most source, **C for the listed kernel directories** | Avoid in a tier-A-only stack; vLLM, SGLang and llama.cpp have no such carve-out in their licence files | [TensorRT-LLM LICENSE](https://raw.githubusercontent.com/NVIDIA/TensorRT-LLM/main/LICENSE) |
| NVIDIA Riva, Speech NIM | NVIDIA AI Enterprise | C | Replace (section 3) | [NIM prerequisites](https://docs.nvidia.com/nim/speech/latest/get-started/prerequisites.html) |

- NVIDIA's documentation lists "NVIDIA AI Enterprise (NVAIE)" as the "Required license for self-hosting Speech NIMs". The developer programme allows free development and test use on up to 16 GPUs; production needs the paid licence. — [Speech NIM prerequisites](https://docs.nvidia.com/nim/speech/latest/get-started/prerequisites.html); [NIM product page](https://docs.api.nvidia.com/nim/docs/product)

### Inferences
- The earlier report's telephony row already said jambonz self-hosting is commercially licensed (`/home/user/pipecat/reports/Cascaded voice agent production stacks.md` L80). The MIT licence files in its repositories do not change the practical answer, so jambonz stays out of both stacks.
- A LiveKit-based deployment drags in a Redis-protocol store even if Pipecat itself uses PGMQ. Valkey is the obvious tier-A choice, but LiveKit's documentation names only Redis, so this pairing needs a test before it is relied on.
- Langfuse can be run fully tier A (core MIT, ClickHouse Apache-2.0, Valkey, SeaweedFS, PostgreSQL), but the default Compose file is not that configuration; use the Helm chart defaults or override the Redis and MinIO images.
- The proprietary NVIDIA user-space driver and CUDA runtime sit under every GPU option in this report, including the "all tier A" stack. A strictly literal "no proprietary piece anywhere" requirement can only be met on CPU or on non-NVIDIA accelerators, which no benchmark in these notes covers.
- A PSTN trunk from a carrier is a hosted service by nature. "Fully open source" can cover everything from the SIP edge inward, not the phone network.

### Gaps
- Whether jambonz built from its MIT repositories actually enforces the licence key was not tested. The vendor statement and the licence files conflict; both are cited above.
- LiveKit server, SIP and Egress were not tested against Valkey, and I found no LiveKit document that names Valkey as supported.
- `RedisBus` was not run against Valkey. The claim rests on Valkey's wire-compatibility statement only.
- TensorRT-LLM: the licence file lists the kernel directories that fall under the NVIDIA Software License Agreement, but I did not check whether a build can exclude them.
- RustFS maturity (release date, security advisories) was seen in a search result earlier but I did not keep the source, so only its licence is stated.
- The licences of the Krisp, Picovoice and ai-coustics SDKs were not opened; they are classed C on the basis that they are vendor SDKs needing keys.
- The Daily transport (`/home/user/pipecat/src/pipecat/transports/daily/`) and Daily's hosted service were not audited.
- GlitchTip (a Sentry-compatible open server) could not be verified: its repository is on GitLab and the fetch failed.

## 3. How do you run streaming ASR without Riva/NIM, and which Pipecat class talks to each open server?

### Takeaway
Tier-A streaming ASR exists (Voxtral Realtime and Qwen3-ASR on vLLM, Kyutai STT on moshi-server, Zipformer on sherpa-onnx, Moonshine in-process), but no Pipecat class, local or upstream 1.19.0, speaks the native protocol of vLLM realtime, moshi-server or sherpa-onnx. The only zero-code path today is WhisperLiveKit, an Apache-2.0 server that emulates the Deepgram and OpenAI Realtime protocols and can host Voxtral, Qwen3-ASR or Whisper behind Pipecat's existing `DeepgramSTTService`.

### Cited Findings

#### 3.1 Models

| Model | Weights licence | Tier | Native streaming | Languages noted | Source |
|---|---|---|---|---|---|
| Voxtral Mini 4B Realtime 2602 | Apache-2.0 | A | Yes; default 480 ms delay; needs 16 GB VRAM or more; "currently only support in vLLM" | 13, including Hindi | [card](https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602); [vLLM supported models](https://docs.vllm.ai/en/latest/models/supported_models.html) |
| Qwen3-ASR 0.6B / 1.7B | Apache-2.0 | A | Through vLLM's realtime class (5 s segment buffer) or WhisperLiveKit's streaming back ends | Multilingual | [Qwen3-ASR-0.6B](https://huggingface.co/Qwen/Qwen3-ASR-0.6B); [Qwen3-ASR-1.7B](https://huggingface.co/Qwen/Qwen3-ASR-1.7B); [vLLM supported models](https://docs.vllm.ai/en/latest/models/supported_models.html) |
| Kyutai STT 1B en_fr / 2.6B en | CC-BY-4.0 | A·by | Yes; 0.5 s delay with semantic VAD (1B) or 2.5 s delay (2.6B) | English, French | [stt-1b-en_fr](https://huggingface.co/kyutai/stt-1b-en_fr); [stt-2.6b-en](https://huggingface.co/kyutai/stt-2.6b-en); [Kyutai STT page](https://kyutai.org/stt) |
| sherpa-onnx streaming Zipformer transducers | Apache-2.0 for the toolkit; most k2-fsa model repos are Apache-2.0, a few newer ones carry no licence tag | A (check each model repo) | Yes | Per model | [sherpa-onnx LICENSE](https://raw.githubusercontent.com/k2-fsa/sherpa-onnx/master/LICENSE); [icefall LICENSE](https://raw.githubusercontent.com/k2-fsa/icefall/master/LICENSE) |
| Moonshine v2 streaming | MIT: "every streaming model and the English Tiny and Base models". Only the legacy non-streaming Arabic, Japanese, Korean, Mandarin, Spanish, Ukrainian and Vietnamese models stay under the non-commercial Moonshine Community License; the project's text-to-speech and grapheme-to-phoneme assets are licensed separately | A | Yes (ergodic streaming encoder), but Pipecat's `MoonshineSTTService` calls it in batch per segment, local and upstream | English (tiny, small, medium); MIT streaming repositories also exist for German, Spanish, Japanese, Arabic, Tagalog, Vietnamese and Mandarin. No Indic language | [moonshine-streaming-medium](https://huggingface.co/UsefulSensors/moonshine-streaming-medium); [moonshine LICENSE](https://raw.githubusercontent.com/moonshine-ai/moonshine/main/LICENSE); [model list](https://huggingface.co/moonshine-ai) |
| Whisper large-v3-turbo | MIT | A | No; pseudo-streaming through SimulStreaming or LocalAgreement | Multilingual | [card](https://huggingface.co/openai/whisper-large-v3-turbo) |
| Parakeet TDT 0.6B v2/v3, Canary-1B v2 | CC-BY-4.0 | A·by | Treated here as offline models (streaming use not verified) | Language lists not re-checked | [parakeet-tdt-0.6b-v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3); [canary-1b-v2](https://huggingface.co/nvidia/canary-1b-v2) |
| AI4Bharat IndicConformer 600M | MIT | A | Not checked (another agent covers Indic models) | Indic | [card](https://huggingface.co/ai4bharat/indic-conformer-600m-multilingual) |
| Nemotron Speech Streaming en 0.6B | NVIDIA Open Model License | B | Yes | English | [card](https://huggingface.co/nvidia/nemotron-speech-streaming-en-0.6b) |
| Nemotron 3.5 ASR Streaming 0.6B | OpenMDW-1.1 | B | Yes | Multilingual | [card](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b) |
| SenseVoiceSmall | FunASR Model License v1.1 | B | No | Multilingual | [card](https://huggingface.co/FunAudioLLM/SenseVoiceSmall) |

#### 3.2 Open servers and the wire protocol each exposes

| Server | Licence | Tier | Protocol | Hosts | Source |
|---|---|---|---|---|---|
| vLLM `/v1/realtime` | Apache-2.0 | A | WebSocket. Server sends `session.created`. Client sends `session.update` with a top-level `model` (a commit before that is refused with `model_not_validated`), plus optional `language` and `prompt`. A plain `input_audio_buffer.commit` starts generation; `input_audio_buffer.append` carries base64 PCM16 at 16 kHz mono; a commit with `final: true` marks the end of the audio. Server sends `transcription.delta`, then `transcription.done` with the full text and usage, and clears its audio queue for the next utterance. There is no server-side VAD or endpointing | Voxtral Realtime, Qwen3-ASR | [vLLM realtime API](https://docs.vllm.ai/en/latest/api/vllm/entrypoints/speech_to_text/realtime/api_router); [connection.py](https://raw.githubusercontent.com/vllm-project/vllm/main/vllm/entrypoints/speech_to_text/realtime/connection.py); [protocol.py](https://raw.githubusercontent.com/vllm-project/vllm/main/vllm/entrypoints/speech_to_text/realtime/protocol.py); [supported models](https://docs.vllm.ai/en/latest/models/supported_models.html) |
| WhisperLiveKit | Apache-2.0 | A | Deepgram-compatible WebSocket `/v1/listen` with interim results; OpenAI Realtime transcription `/v1/realtime`; OpenAI REST `/v1/audio/transcriptions`; native `/asr` | Whisper (faster-whisper, MLX), Voxtral, Qwen3-ASR (vLLM or Hugging Face), Canary-1B v2, SenseVoiceSmall, Cohere Transcribe | [repo](https://github.com/QuentinFuxa/WhisperLiveKit); [API doc](https://raw.githubusercontent.com/QuentinFuxa/WhisperLiveKit/main/docs/API.md); [LICENSE](https://raw.githubusercontent.com/QuentinFuxa/WhisperLiveKit/main/LICENSE) |
| Kyutai `moshi-server` | Rust back end Apache-2.0; Python parts MIT | A | WebSocket `/api/asr-streaming`, header `kyutai-api-key`, msgpack frames `{"type":"Audio","pcm":[...]}` at 24 kHz in; `Word` and `Step` messages out | Kyutai STT (and TTS) | [delayed-streams-modeling README](https://raw.githubusercontent.com/kyutai-labs/delayed-streams-modeling/main/README.md); [client scripts](https://github.com/kyutai-labs/delayed-streams-modeling/tree/main/scripts); [LICENSE-APACHE](https://raw.githubusercontent.com/kyutai-labs/delayed-streams-modeling/main/LICENSE-APACHE) |
| sherpa-onnx `streaming_server.py` | Apache-2.0 | A | WebSocket; client sends binary float32 samples; server sends JSON with `text` and `segment`; server-side endpoint rules and batching | Streaming Zipformer and other `OnlineRecognizer` models | [streaming_server.py](https://github.com/k2-fsa/sherpa-onnx/blob/master/python-api-examples/streaming_server.py) |
| Speaches | MIT | A | OpenAI-compatible REST `/v1/audio/transcriptions` and a Realtime API | faster-whisper; Kokoro and Piper for TTS | [repo](https://github.com/speaches-ai/speaches); [LICENSE](https://raw.githubusercontent.com/speaches-ai/speaches/master/LICENSE) |
| WhisperLive | MIT | A | Own WebSocket protocol on port 9090; optional OpenAI REST interface with `--enable_rest`; back ends `faster_whisper`, `tensorrt`, `openvino`. The `tensorrt` back end builds on TensorRT-LLM, whose licence file carves out proprietary kernel directories (section 2.13) | Whisper | [repo](https://github.com/collabora/WhisperLive); [LICENSE](https://raw.githubusercontent.com/collabora/WhisperLive/main/LICENSE) |
| NeMo WebSocket ASR server from `pipecat-ai/nemotron-january-2026` | `pyproject.toml` declares MIT; the repository has no LICENSE file | A if the declaration holds; unverified | WebSocket; binary PCM16 at 16 kHz in; JSON `ready` and `transcript` (with `is_final`) out; `{"type":"reset"}` control | Nemotron Speech Streaming (tier-B weights) | [repo](https://github.com/pipecat-ai/nemotron-january-2026); [Daily blog](https://www.daily.co/blog/building-voice-agents-with-nvidia-open-models) |
| NVIDIA Riva / Speech NIM | NVIDIA AI Enterprise | C | Riva gRPC | Nemotron, Parakeet, Canary | [NIM prerequisites](https://docs.nvidia.com/nim/speech/latest/get-started/prerequisites.html) |

#### 3.3 Which local Pipecat STT class can talk to which open server, unmodified

| Local class (file, line) | Protocol it speaks | Open server it can target | Streams partials | Status |
|---|---|---|---|---|
| `DeepgramSTTService` (`/home/user/pipecat/src/pipecat/services/deepgram/stt.py` L292; `base_url` L306, `ws://` accepted by `_derive_deepgram_urls` L253) | Deepgram live WebSocket | WhisperLiveKit `/v1/listen` | Yes | Documented by WhisperLiveKit: `DeepgramSTTService(api_key="unused", base_url="ws://localhost:8000", sample_rate=16000)`, last checked by its author against `pipecat-ai` 1.17.0 with `deepgram-sdk` 7.21.0. Not tested on local 1.11.0, which pins `deepgram-sdk>=6.1.1,<8` (pyproject L83) |
| `OpenAIRealtimeSTTService` (`/home/user/pipecat/src/pipecat/services/openai/stt.py` L233) | OpenAI Realtime GA transcription sessions, 24 kHz audio, `conversation.item.input_audio_transcription.delta/.completed` events | WhisperLiveKit `/v1/realtime` (which says it accepts GA, beta and vLLM clients) | Yes | Plausible, untested. **Not** compatible with vLLM directly: vLLM expects 16 kHz audio, a flat `session.update` and emits `transcription.delta/.done` |
| `OpenAISTTService` (`/home/user/pipecat/src/pipecat/services/openai/stt.py` L67; `base_url` in `/home/user/pipecat/src/pipecat/services/whisper/base_stt.py` L138) | HTTP POST `/v1/audio/transcriptions` | Speaches, WhisperLiveKit REST, WhisperLive with `--enable_rest` | No (one request per speech segment) | Works by design of the OpenAI-compatible endpoints; untested |
| `TogetherSTTService` (`/home/user/pipecat/src/pipecat/services/together/stt.py` L48) | WebSocket `{base_url}/realtime?intent=transcription&model=...` | Speaches Realtime API | Unknown | Unverified |
| `MistralSTTService` (`/home/user/pipecat/src/pipecat/services/mistral/stt.py` L66) | Mistral SDK realtime (`/v1/audio/transcriptions/realtime`, `transcription.text.delta`) | None found | Yes | vLLM serves the same model on a different path with different event names, so this class cannot be pointed at vLLM |
| `NvidiaSTTService` / `NvidiaSegmentedSTTService` (`/home/user/pipecat/src/pipecat/services/nvidia/stt.py` L229, L674) | Riva gRPC | Riva / NIM only | Yes / No | Self-hosted but tier C |
| `WhisperSTTService` (`/home/user/pipecat/src/pipecat/services/whisper/stt.py` L224) | In-process faster-whisper | No server needed | No (segmented) | Works; extra `whisper` in pyproject L160 |
| `MoonshineSTTService` (`/home/user/pipecat/src/pipecat/services/moonshine/stt.py` L133) | In-process ONNX | No server needed | No (segmented) | Works; extra `moonshine` in pyproject L122 |
| `FunASRSTTService` (`/home/user/pipecat/src/pipecat/services/funasr/stt.py` L87) | In-process FunASR | No server needed | No (segmented) | Works; default model SenseVoiceSmall is tier B |
| `GradiumSTTService` (`/home/user/pipecat/src/pipecat/services/gradium/stt.py`) | Gradium's JSON `setup` protocol | None | Yes | Not compatible with Kyutai's msgpack moshi-server protocol |

- WhisperLiveKit's integration guide gives the Pipecat snippet used in the first row and adds that "The pipeline therefore needs a VAD in front of the service, as it does with Deepgram"; its test script pins "`pipecat-ai` 1.17.0 with `deepgram-sdk` 7.21.0". — [WhisperLiveKit integrations](https://raw.githubusercontent.com/QuentinFuxa/WhisperLiveKit/main/docs/integrations.md)
- The Mistral SDK's realtime client connects to `/v1/audio/transcriptions/realtime` and handles `transcription.text.delta`, `transcription.done` and `transcription.flush_done`. — [mistralai client-python](https://github.com/mistralai/client-python/blob/main/src/mistralai/extra/realtime/transcription.py)
- Upstream Pipecat 1.19.0 adds no service for vLLM realtime, Kyutai, sherpa-onnx, Speaches or WhisperLive. Between 1.11.0 and 1.19.0 the services directory gained `plivo` and `zoom_ai` and lost `hume`. — [upstream services tree](https://github.com/pipecat-ai/pipecat/tree/v1.19.0/src/pipecat/services); [changelog](https://github.com/pipecat-ai/pipecat/blob/main/CHANGELOG.md)
- Pipecat's supported-services page lists no community STT integration for Kyutai, sherpa-onnx, Voxtral on vLLM or Speaches. — [supported services](https://docs.pipecat.ai/api-reference/server/services/supported-services.md)
- A working Pipecat client for a self-hosted NeMo WebSocket server exists outside the framework: `NVidiaWebSocketSTTService` in `pipecat-ai/nemotron-january-2026`, pinned to `pipecat-ai==0.0.98`. — [repo](https://github.com/pipecat-ai/nemotron-january-2026)
- SimulStreaming, WhisperLiveKit's default Whisper policy, is MIT today. It was dual-licensed (PolyForm Noncommercial plus a commercial licence) until a relicensing; the repository keeps a tagged "Noncommercial version Oct 22 2025". Older articles and forks still describe the non-commercial terms. — [SimulStreaming LICENCE.txt](https://github.com/ufal/SimulStreaming/blob/main/LICENCE.txt); [releases](https://github.com/ufal/SimulStreaming/releases)

#### 3.4 Benchmarks that show what the tier-A choices cost

- Pipecat STT benchmark (26 Aug 2026, 1,000 clips; time to final transcript P50 / P95 / P99, pooled semantic WER). The Nemotron rows were self-hosted, so their latency is not strictly comparable with the hosted APIs in the same table. Nemotron 3.0 ASR English, 221 / 238 / 252 ms, 1.95%. Nemotron 3.5 multilingual, 236 / 253 / 266 ms, 4.58%. Mistral `voxtral-mini-transcribe-realtime-2602` on Mistral's hosted API, 525 / 973 / 1,913 ms, 4.97%. Gradium (Kyutai lineage, hosted), 570 / 596 / 622 ms, 3.71%. Deepgram nova-3, 247 ms P50, 1.62%. — [Pipecat STT benchmark](https://www.pipecat.ai/benchmarks/speech-to-text)
- Open ASR Leaderboard, English short-form, offline decoding: Kyutai STT 2.6B has a mean WER of 6.4% and an RTFx of 88.37 on its model card's leaderboard results. — [kyutai/stt-2.6b-en](https://huggingface.co/kyutai/stt-2.6b-en); [Open ASR Leaderboard](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard)
- A search-indexed copy of the leaderboard's results file (`scripts/data/en_shortform.csv` in `huggingface/open_asr_leaderboard`) gave, as average WER and RTFx: Qwen3-ASR-1.7B 5.76%, 148; Parakeet TDT 0.6B v2 6.05%, 3,386; Parakeet TDT 0.6B v3 6.32%, 3,333; Qwen3-ASR-0.6B 6.42%, 166. That file was not present at that path on the repository's main branch on 25 Dec 2026, so these four figures could not be re-opened at source and should be checked on the live board. — [Open ASR Leaderboard](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard)
- On the same leaderboard, sibling notes record Voxtral Realtime at 9.72% average WER (rank 88 of 91), Nemotron Speech Streaming English at 7.47% and Nemotron 3.5 at 11.09%. — `/home/user/pipecat/research_notes/Voice agent stack extended review/section_3_open_equivalents_review.md`
- Kyutai STT throughput: 400 real-time streams on one H100; 64 simultaneous connections at 3x real time on an L40S with the Rust server. — [Kyutai STT page](https://kyutai.org/stt)
- Moonshine v2 response latency on the same hardware: Tiny 50 ms, Small 148 ms, Medium 258 ms, against 11,286 ms for Whisper Large v3. — [Moonshine v2 paper](https://arxiv.org/html/2602.12241)
- One vendor-authored far-field test (AirCaps, promoting its own model) ranks the open streaming systems in the same order: Nemotron 3 ASR Streaming 0.6B 41.52% WER, Whisper Large V3 with Whisper-Streaming 50.42%, Voxtral Mini Transcribe Realtime 50.52%, Kyutai STT 2.6B 51.36%. — [AirCaps research post](https://aircaps.ai/research/a5s-small-v2-streaming-state-of-the-art-streaming-stt-for-noisy-far-field-audio)

### Inferences
- Replacing Riva/NIM and replacing the Nemotron weights are two separate decisions. An open server (the NeMo WebSocket server, or sherpa-onnx if its Nemotron export is used) removes the tier-C piece while keeping the best-measured model; only the weights stay tier B.
- For a tier-A-only stack, Voxtral Realtime on vLLM is the strongest general choice (Apache-2.0 end to end, 13 languages including Hindi). The cost on Pipecat's benchmark is roughly 300 ms more median latency, a much longer tail, and about 2.5 times the semantic error rate of Nemotron English. That Voxtral figure was measured on Mistral's hosted API, so self-hosting on a local GPU may narrow the latency gap; no one has published that number.
- WhisperLiveKit is the fastest way to get a tier-A streaming ASR into the local 1.11.0 with no new code, but it adds a hop and its Deepgram emulation was checked by its author only against Pipecat 1.17.0. A direct `VLLMRealtimeSTTService` is the cleaner long-term path.
- Segmented classes (`OpenAISTTService`, `WhisperSTTService`, `MoonshineSTTService`) give no interim transcripts. They work with VAD plus Smart Turn, but they cannot support features that need partial text.

### Gaps
- No benchmark was found for self-hosted Voxtral Realtime on vLLM, Kyutai STT on moshi-server, sherpa-onnx Zipformer, Moonshine or WhisperLiveKit inside a Pipecat pipeline. The tier-A latency and accuracy cost is therefore an estimate from hosted or offline figures.
- None of the "plausible" pairings in table 3.3 was run. `OpenAIRealtimeSTTService` against WhisperLiveKit and `TogetherSTTService` against Speaches are untested.
- I found no open-source server that speaks the Riva gRPC protocol, so `NvidiaSTTService` cannot be reused against an open back end.
- Whether the NeMo WebSocket server in `pipecat-ai/nemotron-january-2026` loads Nemotron 3.5 was not checked, and the repository's licence rests on a `pyproject.toml` field with no LICENSE file.
- sherpa-onnx's README mentions streaming Nemotron support; I did not verify the export or its licence position.
- Whether vLLM also serves Whisper or Voxtral on `/v1/audio/transcriptions` was not re-verified in this pass.

## 4. Which tier-A LLMs and servers suit a voice agent with tool calling, and how do they connect to Pipecat?

### Takeaway
The LLM layer is already fully tier A and needs no new code: Gemma 4 31B and Qwen3.8 27B are Apache-2.0, vLLM, SGLang and llama.cpp are Apache-2.0 or MIT, and all three expose an OpenAI-compatible endpoint that Pipecat's `OpenAILLMService(base_url=...)` consumes with streaming and tool calls.

### Cited Findings
- Tier-A open-weight models, by Hugging Face licence tag on 25 Dec 2026: Gemma 4 31B-it (Apache-2.0), Qwen3.8-27B (Apache-2.0), gpt-oss-20b and gpt-oss-120b (Apache-2.0), Mistral Small 4 (Apache-2.0), GLM-5.2 (MIT). — [gemma-4-31B-it](https://huggingface.co/google/gemma-4-31B-it); [Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B); [gpt-oss-20b](https://huggingface.co/openai/gpt-oss-20b); [gpt-oss-120b](https://huggingface.co/openai/gpt-oss-120b); [Mistral-Small-4](https://huggingface.co/mistralai/Mistral-Small-4-119B-2603); [GLM-5.2](https://huggingface.co/zai-org/GLM-5.2)
- Not tier A despite open weights (secondary source, licences recorded 20 Dec 2026): Qwen3.8-Flash-Next (Qwen Community License), Qwen3.8-2.4T (Qwen3.8-Max License), GLM-5.3 (custom MIT-style with a revenue clause), Llama 4 (community licence), Mistral Large 4 (ecosystem licence). — [Brigham.ai licensing guide](https://brigham.ai/resources/guides/open-weight-model-licensing)
- vLLM tool calling: start the server with `--enable-auto-tool-choice` and `--tool-call-parser <name>`; it supports `auto`, `required`, `none` and named tool choice. — [vLLM tool calling](https://docs.vllm.ai/en/latest/features/tool_calling.html)
- vLLM has a dedicated Gemma 4 parser. The recipe is `vllm serve google/gemma-4-31B-it --enable-auto-tool-choice --tool-call-parser gemma4 --reasoning-parser gemma4 --chat-template examples/tool_chat_template_gemma4.jinja`. — [vLLM Gemma 4 recipe](https://docs.vllm.ai/projects/recipes/en/latest/Google/Gemma4.html)
- For Qwen3 models, Qwen's own guide uses the Hermes parser on vLLM (`--enable-auto-tool-choice --tool-call-parser hermes`). — [Qwen function calling guide](https://qwen.readthedocs.io/en/latest/framework/function_call.html)
- SGLang ships tool-call parsers including `qwen` (Qwen series except Qwen3-Coder), `mistral` and `pythonic`. — [SGLang tool parser](https://docs.sglang.io/docs/advanced_features/tool_parser)
- llama.cpp's server supports OpenAI-style function calling with `--jinja`, with native handlers for Hermes/Qwen 2.5 formats and GPT-OSS (Harmony), and a generic fallback for other templates. — [llama.cpp function calling](https://github.com/ggml-org/llama.cpp/blob/master/docs/function-calling.md)
- Pipecat path: `OpenAILLMService` (`/home/user/pipecat/src/pipecat/services/openai/llm.py` L15) takes a `base_url`; `OLLamaLLMService` (`/home/user/pipecat/src/pipecat/services/ollama/llm.py` L24) is the same class with the default `http://localhost:11434/v1` (L43). — local files
- Measured voice suitability, from the earlier report: Gemma 4 31B and Qwen3.8 27B pass about 96% to 98% of turns on Daily's 30-turn voice benchmark; Qwen3.8 27B reached a 101 ms median time to first token on a local RTX 5090; one vLLM test showed 2.1 s median time to first token at 50 concurrent requests on an H100. — `/home/user/pipecat/reports/Cascaded voice agent production stacks.md` L99

### Inferences
- Nothing in the LLM layer has to be given up to go fully open. The earlier recommendation stands unchanged.
- The practical risk is the tool-call parser, not the licence. Each model family needs its own parser flag and sometimes a chat-template override, and a wrong pairing fails silently as plain text instead of a tool call. This belongs in the deployment checklist.
- Ollama is convenient for development and for the eval judge, but vLLM or SGLang is the production choice because of batching and time-to-first-token behaviour under concurrency.

### Gaps
- The exact vLLM parser for Qwen3.8 was not confirmed; the Hermes recommendation is documented for Qwen3 in general.
- I found no benchmark that compares tool-call reliability of the same model across vLLM, SGLang and llama.cpp.
- Granite 4 licences were seen as Apache-2.0 in an earlier pass but not re-checked today, so Granite is left out of the list above.

## 5. What is Gepard's exact open-source status, and what are the tier-A streaming TTS alternatives?

### Takeaway
Gepard is tier B as a whole: the weights are Apache-2.0, but they cannot make sound without NVIDIA's NanoCodec (NVIDIA Open Model License), the vendor's `gepard-vllm` server has no licence at all, and the training data comes from a dataset that bundles a non-commercial corpus; an Apache-2.0 serving path does exist, because vLLM-Omni serves Gepard 1.0 natively, though only with the default voice. The tier-A alternative that plugs into Pipecat with no new code is Kokoro-82M on Kokoro-FastAPI, which emulates the Cartesia and ElevenLabs WebSocket protocols and returns word timestamps.

### Cited Findings

#### 5.1 Gepard, artefact by artefact

| Artefact | Licence | Tier | Evidence | Source |
|---|---|---|---|---|
| Weights `nineninesix/gepard-1.0`, `gepard-1.1` | Apache-2.0 (tag and LICENSE file) | A | Card: "License: Apache 2.0 (the codec has NVIDIA Open Model License Agreement)" | [gepard-1.0](https://huggingface.co/nineninesix/gepard-1.0); [gepard-1.1](https://huggingface.co/nineninesix/gepard-1.1) |
| Codec `nvidia/nemo-nano-codec-22khz-1.89kbps-21.5fps` | NVIDIA Open Model License | B | Required at inference: vLLM-Omni's Gepard config hard-codes it as the default `codec_id` | [NanoCodec card](https://huggingface.co/nvidia/nemo-nano-codec-22khz-1.89kbps-21.5fps); [vLLM-Omni Gepard config](https://docs.vllm.ai/projects/vllm-omni/en/stable/api/vllm_omni/model_executor/models/gepard/configuration_gepard) |
| Vendor server `nineninesix-ai/gepard-vllm` | **No LICENSE or NOTICE file; README carries no licence statement** | C until licensed | FastAPI plus vLLM; Cartesia-compatible `/tts/bytes` and `/tts/websocket`; zero-shot cloning through `/voices/clone`, with voices stored in Postgres (`DATABASE_URL` is required); needs "NVIDIA GPU, CUDA 13+" of the Hopper or Blackwell class and reserves about 80 GB of VRAM at its default setting; pins `vllm==0.23.0` and `nemo-toolkit[tts]==2.7.3`; base image `nvidia/cuda` | [gepard-vllm](https://github.com/nineninesix-ai/gepard-vllm); [README](https://raw.githubusercontent.com/nineninesix-ai/gepard-vllm/main/README.md) |
| `gepard-inference`, `gepard-train` | Apache-2.0 | A | Reference inference and training code | [gepard-inference LICENSE](https://raw.githubusercontent.com/nineninesix-ai/gepard-inference/main/LICENSE); [gepard-train LICENSE](https://raw.githubusercontent.com/nineninesix-ai/gepard-train/main/LICENSE) |
| vLLM-Omni Gepard adapter | Apache-2.0 | A | `vllm-omni serve nineninesix/gepard-1.0 --omni --trust-remote-code --deploy-config vllm_omni/deploy/gepard.yaml`; added by pull request #7499 (commits dated 27 Aug to 15 Sep 2026); the adapter and the deploy config are on the main branch on 25 Dec 2026 | [vLLM-Omni TTS README](https://github.com/vllm-project/vllm-omni/blob/main/examples/online_serving/text_to_speech/README.md); [gepard.yaml on main](https://raw.githubusercontent.com/vllm-project/vllm-omni/main/vllm_omni/deploy/gepard.yaml); [PR #7499](https://github.com/vllm-project/vllm-omni/pull/7499) ([patch](https://patch-diff.githubusercontent.com/raw/vllm-project/vllm-omni/pull/7499.patch)) |
| Training data | "Emilia and EmoNet-Voice"; the card's metadata names the dataset `laion/Emolia` (tagged CC-BY-4.0), which bundles the original Emilia files and the YODAS subset | Provenance flag | An Emilia organisation member wrote on 15 Nov 2026: "Emilia's data (CC BY-NC 4.0) shouldn't be used to train models for commercial purpose, while Emilia-YODAS (CC BY 4.0) allows this." The Gepard card does not say which subset was used | [gepard-1.0 card](https://huggingface.co/nineninesix/gepard-1.0); [laion/Emolia](https://huggingface.co/datasets/laion/Emolia); [Emilia dataset card](https://huggingface.co/datasets/amphion/Emilia-Dataset); [Emilia discussion 22](https://huggingface.co/datasets/amphion/Emilia-Dataset/discussions/22) |

- vLLM-Omni's Gepard endpoint: `POST /v1/audio/speech`, 22.05 kHz mono, streaming as raw PCM or WAV only (`opus` is refused because 22.05 kHz is not an Opus rate). "Zero-shot only: omit `voice` or pass `"default"`. Voice cloning from reference audio is not available yet." Any other voice value, `speed` other than 1.0, any `extra_params` key (including `temperature`), and `word_timestamps` return HTTP 400. — [vLLM-Omni TTS README](https://github.com/vllm-project/vllm-omni/blob/main/examples/online_serving/text_to_speech/README.md); [speech API doc](https://github.com/vllm-project/vllm-omni/blob/main/docs/serving/speech_api.md)
- The packaged Gepard config must be passed explicitly, because "omitting the YAML launches a diffusion fallback instead of the Gepard pipeline". It targets "1x L4 24GB", sets `max_num_seqs: 4`, `max_tokens: 1000` (about 46 s of audio) and pins `seed: 42`. The README adds: "keep concurrency at or below `max_num_seqs`", because a request preempted mid-generation "can resume incorrectly". The config also notes that "this checkpoint's stop head does not fire on every batched trajectory", which is why the token cap matters. — [vLLM-Omni TTS README](https://raw.githubusercontent.com/vllm-project/vllm-omni/main/examples/online_serving/text_to_speech/README.md); [gepard.yaml on main](https://raw.githubusercontent.com/vllm-project/vllm-omni/main/vllm_omni/deploy/gepard.yaml)
- Latency of Gepard 1.0 on vLLM-Omni, from the raw benchmark records in an optimisation pull request (commits dated 21 and 22 Dec 2026; one RTX 5090 with 32 GB, vLLM 0.35.0, 30 English prompts, three rounds per setting, no failed requests). Figures are the range of per-round means; a real-time factor above 1 is slower than real time. — [PR #12727](https://github.com/vllm-project/vllm-omni/pull/12727) ([patch with the records](https://patch-diff.githubusercontent.com/raw/vllm-project/vllm-omni/pull/12727.patch)); [gepard.yaml on main](https://raw.githubusercontent.com/vllm-project/vllm-omni/main/vllm_omni/deploy/gepard.yaml)

| Setting | Concurrent requests | Mean time to first packet | Mean real-time factor |
|---|---|---|---|
| `enforce_eager: true`, which is what the config on main contains on 25 Dec 2026 | 1 | 409 to 478 ms | 0.67 to 0.78 |
| Same | 4 | 693 to 708 ms | 1.08 to 1.15 |
| Same | 16 | 10.7 to 15.3 s | 3.33 to 4.49 |
| `enforce_eager: false` (CUDA graphs), the pull request's change, not on main on 25 Dec 2026 | 1 | 189 to 192 ms | 0.18 to 0.19 |
| Same | 4 | 416 to 709 ms | 0.50 to 0.89 |
| Same | 16 | 5.5 to 9.3 s | 1.66 to 2.80 |

- The model card's own claim is "~25× real time on a single RTX 5090, with first audio chunk (TTFA) in ~50 ms" on vLLM. — [gepard-1.0 card](https://huggingface.co/nineninesix/gepard-1.0)
- Gepard's card reports, on Seed-TTS-eval, WER 0.036, speaker similarity 0.585 and NISQA 4.25, against WER 0.017 and similarity 0.833 for Qwen3-TTS in the same table. — [gepard-1.0 card](https://huggingface.co/nineninesix/gepard-1.0)
- Pipecat path A (vendor server): `CartesiaTTSService(url="ws://<host>/tts/websocket", ...)`, class at `/home/user/pipecat/src/pipecat/services/cartesia/tts.py` L221, or `CartesiaHttpTTSService` (L768) against `/tts/bytes`. The server sends only chunk, done and error messages, with no word timestamps. A sibling review ran this path against a mock and found that the assistant's text is then committed only at `done`, so an interrupted turn records nothing. — [gepard-vllm](https://github.com/nineninesix-ai/gepard-vllm); `/home/user/pipecat/research_notes/Voice agent stack extended review/section_4_gepard_integration_review.md`
- Pipecat path B (vLLM-Omni) is blocked in the local code: `OpenAITTSService.run_tts` yields an `ErrorFrame` for any voice outside its fixed list of OpenAI voice names (`/home/user/pipecat/src/pipecat/services/openai/tts.py` L261-266), and it treats the stream as 24 kHz (warnings at L173-176 and L240-243). Gepard on vLLM-Omni accepts only `default` and returns 22.05 kHz. Upstream 1.19.0 keeps the voice check and labels every chunk as 24 kHz. — local file; [upstream openai/tts.py](https://github.com/pipecat-ai/pipecat/blob/v1.19.0/src/pipecat/services/openai/tts.py)
- Upstream deprecated `OpenAITTSService` in 1.18.0, for removal "in 2.0.0 or in the first release after January 6, 2027, whichever comes first", because OpenAI is shutting down the Speech API models. The named replacement, `OpenAIRealtimeTTSService` (added in 1.18.0), speaks OpenAI's Realtime API over a WebSocket (`wss://api.openai.com/v1/realtime`), not `/v1/audio/speech`. Once the old class is removed, upstream Pipecat will have no class that speaks the HTTP speech protocol used by vLLM-Omni, Speaches and Kokoro-FastAPI's OpenAI route. — [Pipecat changelog 1.18.0](https://github.com/pipecat-ai/pipecat/blob/main/CHANGELOG.md); [upstream openai/tts.py](https://github.com/pipecat-ai/pipecat/blob/v1.19.0/src/pipecat/services/openai/tts.py)

#### 5.2 Tier-A streaming TTS alternatives

| Model | Weights licence | Tier | Open server (licence) | Protocol | Local Pipecat class | Source |
|---|---|---|---|---|---|---|
| Kokoro-82M (preset voices, no cloning) | Apache-2.0 | A | Kokoro-FastAPI (Apache-2.0) | Cartesia-compatible `/tts/websocket`; ElevenLabs-compatible `multi-stream-input`; OpenAI `/v1/audio/speech` with OpenAI voice names mapped to Kokoro voices; PCM 8 to 48 kHz; "Word timestamps where Kokoro has them (English, espeak languages)" | **Unmodified**: `CartesiaTTSService(url="ws://localhost:8880/tts/websocket", api_key="x", voice_id="am_michael")` or `ElevenLabsTTSService(url="ws://localhost:8880", ...)` (`/home/user/pipecat/src/pipecat/services/elevenlabs/tts.py` L200), as shown in the server's README | [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M); [Kokoro-FastAPI README](https://raw.githubusercontent.com/remsky/Kokoro-FastAPI/master/README.md); [LICENSE](https://raw.githubusercontent.com/remsky/Kokoro-FastAPI/master/LICENSE) |
| Kokoro-82M, in-process | Apache-2.0 weights; kokoro-onnx MIT | A, with a GPL-3 dependency in the bot process | None | In-process ONNX | `KokoroTTSService`, `/home/user/pipecat/src/pipecat/services/kokoro/tts.py` L118; extra `kokoro` in pyproject L110 | [kokoro-onnx on PyPI](https://pypi.org/project/kokoro-onnx/); [phonemizer on PyPI](https://pypi.org/project/phonemizer/) |
| Qwen3-TTS 0.6B / 1.7B (presets, voice design, cloning) | Apache-2.0 | A | vLLM-Omni (Apache-2.0) | `/v1/audio/speech` with raw PCM streaming at 24 kHz; WebSocket `/v1/audio/speech/stream` with optional word timestamps when a forced aligner is configured | None works: voice names such as `vivian` are rejected by `OpenAITTSService` | [Qwen3-TTS card](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice); [vLLM-Omni speech API](https://docs.vllm.ai/projects/vllm-omni/en/latest/serving/speech_api/) |
| CosyVoice 3 (cloning only) | Apache-2.0 | A | vLLM-Omni | `/v1/audio/speech`, PCM stream; needs `ref_audio` and `ref_text` on every request | None | [Fun-CosyVoice3](https://huggingface.co/FunAudioLLM/Fun-CosyVoice3-0.5B-2512); [vLLM-Omni TTS README](https://github.com/vllm-project/vllm-omni/blob/main/examples/online_serving/text_to_speech/README.md) |
| Kyutai TTS 1.6B en_fr | CC-BY-4.0 | A·by | moshi-server (Apache-2.0) | WebSocket `/api/tts_streaming`; msgpack `Text` words in, `Audio` out; accepts text as it streams from the LLM | None; needs a new service | [tts-1.6b-en_fr](https://huggingface.co/kyutai/tts-1.6b-en_fr); [client scripts](https://github.com/kyutai-labs/delayed-streams-modeling/tree/main/scripts) |
| Pocket TTS (CPU) | CC-BY-4.0 weights; MIT code | A·by | None needed | In-process | `PocketTTSService`, `/home/user/pipecat/src/pipecat/services/pocket_tts/tts.py` L71; extra `pocket-tts` in pyproject L134 | [kyutai/pocket-tts](https://huggingface.co/kyutai/pocket-tts); [LICENSE](https://raw.githubusercontent.com/kyutai-labs/pocket-tts/main/LICENSE) |
| Piper | GPL-3.0-or-later code | A·c | Piper HTTP server (GPL-3.0) | HTTP, streamed | `PiperHttpTTSService` (`/home/user/pipecat/src/pipecat/services/piper/tts.py` L210) keeps GPL code out of the bot; `PiperTTSService` (L47) imports it, and its docstring warns it "is **GPL-3.0 licensed**" | [piper1-gpl COPYING](https://raw.githubusercontent.com/OHF-Voice/piper1-gpl/main/COPYING); [piper-tts on PyPI](https://pypi.org/project/piper-tts/) |
| Chatterbox, MOSS-TTS-Nano, VoxCPM2, Ming-omni-tts | MIT, Apache-2.0, Apache-2.0, Apache-2.0 | A | vLLM-Omni | `/v1/audio/speech` PCM streaming (Chatterbox also WebSocket) | None | [chatterbox](https://huggingface.co/ResembleAI/chatterbox); [MOSS-TTS-Nano](https://huggingface.co/OpenMOSS-Team/MOSS-TTS-Nano); [VoxCPM2](https://huggingface.co/openbmb/VoxCPM2); [Ming-omni-tts](https://huggingface.co/inclusionAI/Ming-omni-tts-0.5B) |
| Maya1 | Apache-2.0 | A | Not checked | Not checked | Community package `pipecat-maya` (BSD-2) | [maya1](https://huggingface.co/maya-research/maya1); [pipecat-maya LICENSE](https://raw.githubusercontent.com/MayaResearch/pipecat-maya/main/LICENSE); [docs](https://docs.pipecat.ai/api-reference/server/services/tts/maya.md) |
| Indic Parler-TTS | Apache-2.0 | A | Not checked (another agent covers Indic) | Not checked | None | [card](https://huggingface.co/ai4bharat/indic-parler-tts) |

Not tier A, for completeness:

| Model | Licence | Tier | Source |
|---|---|---|---|
| Magpie TTS Multilingual 357M | NVIDIA Open Model License; easiest server is Riva/NIM (C) | B | [card](https://huggingface.co/nvidia/magpie_tts_multilingual_357m) |
| Supertonic 3 | OpenRAIL-M | B | [card](https://huggingface.co/Supertone/supertonic-3) |
| Voxtral 4B TTS | CC-BY-NC-4.0 | C | [card](https://huggingface.co/mistralai/Voxtral-4B-TTS-2603) |
| XTTS-v2 | Coqui Public Model License; `XTTSService` is deprecated since 1.7.0 (`/home/user/pipecat/src/pipecat/services/xtts/tts.py` L100) | C | [card](https://huggingface.co/coqui/XTTS-v2) |
| F5-TTS weights | CC-BY-NC-4.0 (code MIT) | C | [card](https://huggingface.co/SWivid/F5-TTS) |
| Fish Audio Drama 3 | Fish Audio Community License (commercial use only below a revenue threshold) | B | [card](https://huggingface.co/fishaudio/drama-3); [LICENSE](https://raw.githubusercontent.com/fishaudio/fish-speech/main/LICENSE) |
| Fish Speech S2 Pro | Fish Audio Research License | C | [card](https://huggingface.co/fishaudio/s2-pro) |

- `kokoro-onnx` 0.6.1 requires `phonemizer>=3.4.0` and `espeakng-loader`. `phonemizer` is GPL-3.0-or-later and espeak-ng is GPL-3.0, so the in-process `KokoroTTSService` loads GPL code into the bot. The local service docstring confirms "kokoro-onnx phonemizes through espeak-ng" (`/home/user/pipecat/src/pipecat/services/kokoro/tts.py` L69). — [kokoro-onnx on PyPI](https://pypi.org/project/kokoro-onnx/); [phonemizer on PyPI](https://pypi.org/project/phonemizer/); [espeak-ng COPYING](https://raw.githubusercontent.com/espeak-ng/espeak-ng/master/COPYING)
- Quality evidence for Kokoro: TTS Arena v2 rating 1476 ±21, the highest model flagged open on that board and level with Cartesia Sonic 2 within the intervals. The board does not list Gepard, Qwen3-TTS or CosyVoice 3. — `/home/user/pipecat/research_notes/Voice agent stack extended review/section_3_open_equivalents_review.md`
- Speaches (MIT) also serves Kokoro and Piper on an OpenAI-compatible `/v1/audio/speech`, but with native Kokoro voice ids, which the local `OpenAITTSService` rejects. — [speaches](https://github.com/speaches-ai/speaches); `/home/user/pipecat/src/pipecat/services/openai/tts.py` L261-266
- The voice repository for Kyutai TTS carries no licence metadata. — [kyutai/tts-voices](https://huggingface.co/kyutai/tts-voices)

### Inferences
- Because the user has chosen Gepard, the honest label is "open weights, tier-B codec". It is not a strictly open-source component, and no choice of server changes that, because every server must load NanoCodec.
- The serving decision is a trade. vLLM-Omni is properly licensed but currently gives only the default voice, no cloning and no timestamps. With the config on main it was slower than real time at four concurrent streams on an RTX 5090, and even with the unmerged CUDA-graph change it ran at about five times real time for one stream, against the roughly 25 times that the vendor claims for `gepard-vllm` on the same class of card. Plan for one to four streams per GPU on vLLM-Omni until that changes. `gepard-vllm` gives cloning and the Cartesia protocol but has no licence, so using it commercially needs written permission from nineninesix or a licence added to the repository.
- The training-data point is a provenance risk, not a licence breach by the user: the weights are published under Apache-2.0 by their owner. It still belongs in the risk register, because the dataset's maintainers dispute commercial training on the non-commercial subset.
- Kokoro on Kokoro-FastAPI is the best tier-A fallback voice: it is the only option here that needs no Pipecat code, runs out of process (which also isolates the GPL phonemizer), and returns word timestamps, which fixes the interruption-transcript problem found on the Gepard path.
- A single new generic "OpenAI-compatible speech" TTS service, with a free-form voice and a configurable source sample rate, would unlock vLLM-Omni for Gepard, Qwen3-TTS, CosyVoice 3, Chatterbox and others at once.

### Gaps
- Whether vLLM-Omni serves Gepard 1.1 (only 1.0 is listed) was not verified.
- The CUDA-graph pull request for Gepard (#12727) was not on vLLM-Omni's main branch on 25 Dec 2026, judged by the `enforce_eager: true` line still in the packaged config; whether and when it merges is unknown.
- No measurement was found for Gepard on vLLM-Omni on an L4 (the config's stated target), with `max_num_seqs` above 4, or inside a Pipecat pipeline. The vendor's 25-times-real-time claim for `gepard-vllm` is also unverified by a third party.
- No blind listening test ranks Gepard against Kokoro or Qwen3-TTS, so the quality given up by a tier-A swap cannot be quantified.
- `nineninesix/speaker-emb-tbr` (a speaker-embedding model, tagged CC-BY-SA-3.0 in an earlier pass) may be part of the cloning path; I did not confirm whether `gepard-vllm` depends on it. If it does, share-alike terms would apply to that component.
- The Cartesia and ElevenLabs emulation in Kokoro-FastAPI was not run against the local 1.11.0. The example in its README uses the deprecated `voice_id` argument, which the local class still accepts with a warning.
- No open-source streaming server other than vLLM-Omni was checked for CosyVoice 3.

## 6. Which services in the local Pipecat checkout can run fully self-hosted against open-source software?

### Takeaway
Of the 33 entries inventoried from the local 1.11.0, 26 have a tier-A back end (three of those are copyleft or attribution-only, one pulls a GPL-3 dependency into the process, and one is tier A or B depending on the server), two need a tier-B model, four are tier C or tier C by default, and one was not audited. Seven speech services and one vision service load a model in-process, and the other services reach an open server through a URL override; the important ones are `OpenAILLMService`, `DeepgramSTTService`, `CartesiaTTSService` and `ElevenLabsTTSService`, whose protocols open servers now emulate.

### Cited Findings
All paths are under `/home/user/pipecat/src/pipecat/`. "Streams" means partial transcripts for STT and incremental audio for TTS.

| Kind | Class | File and line | Protocol | Streams | Open back end | Tier of back end |
|---|---|---|---|---|---|---|
| STT | `WhisperSTTService` | `services/whisper/stt.py` L224 | In-process faster-whisper | No (segmented) | Whisper weights | A |
| STT | `WhisperSTTServiceMLX` | `services/whisper/stt.py` L461 | In-process MLX (Apple silicon) | No (segmented) | Whisper weights | A |
| STT | `MoonshineSTTService` | `services/moonshine/stt.py` L133 | In-process ONNX | No (segmented) | Moonshine | A |
| STT | `FunASRSTTService` | `services/funasr/stt.py` L87 | In-process FunASR | No (segmented) | SenseVoiceSmall | B |
| STT | `OpenAISTTService` | `services/openai/stt.py` L67 | HTTP `/v1/audio/transcriptions`, `base_url` | No (segmented) | Speaches, WhisperLiveKit, WhisperLive REST | A |
| STT | `OpenAIRealtimeSTTService` | `services/openai/stt.py` L233 | WebSocket, OpenAI Realtime transcription | Yes | WhisperLiveKit `/v1/realtime` (untested) | A |
| STT | `DeepgramSTTService` | `services/deepgram/stt.py` L292 | WebSocket, Deepgram live, `base_url` | Yes | WhisperLiveKit `/v1/listen` | A |
| STT | `TogetherSTTService` | `services/together/stt.py` L48 | WebSocket realtime | Unknown | Speaches (unverified) | A |
| STT | `NvidiaSTTService`, `NvidiaSegmentedSTTService` | `services/nvidia/stt.py` L229, L674 | Riva gRPC | Yes / No | Riva or NIM only | C |
| LLM | `OpenAILLMService` | `services/openai/llm.py` L15 | HTTP SSE `/v1/chat/completions`, `base_url` | Yes | vLLM, SGLang, llama.cpp, TGI, LiteLLM | A |
| LLM | `OLLamaLLMService` | `services/ollama/llm.py` L24 | Same, default `http://localhost:11434/v1` | Yes | Ollama | A |
| LLM | `NvidiaLLMService` | `services/nvidia/llm.py` L51 | OpenAI-compatible | Yes | NIM (C); any OpenAI-compatible server by URL | C by default |
| TTS | `KokoroTTSService` | `services/kokoro/tts.py` L118 | In-process kokoro-onnx | Yes | Kokoro-82M | A (GPL-3 phonemizer in process) |
| TTS | `PocketTTSService` | `services/pocket_tts/tts.py` L71 | In-process, CPU | Yes | Pocket TTS | A·by |
| TTS | `PiperTTSService` | `services/piper/tts.py` L47 | In-process piper-tts | Yes | Piper voices | A·c |
| TTS | `PiperHttpTTSService` | `services/piper/tts.py` L210 | HTTP to a Piper server, `base_url` | Yes | Piper HTTP server | A·c, isolated |
| TTS | `CartesiaTTSService` | `services/cartesia/tts.py` L221 | WebSocket, Cartesia protocol, `url` | Yes, with word timestamps if the server sends them | Kokoro-FastAPI (A); `gepard-vllm` (no licence, Gepard tier B) | A or B |
| TTS | `CartesiaHttpTTSService` | `services/cartesia/tts.py` L768 | HTTP `{base_url}/tts/bytes` | Chunked | `gepard-vllm` | B |
| TTS | `ElevenLabsTTSService` | `services/elevenlabs/tts.py` L200 (`url` L254) | WebSocket, ElevenLabs multi-stream-input | Yes | Kokoro-FastAPI | A |
| TTS | `OpenAITTSService` | `services/openai/tts.py` L81 | HTTP chunked PCM at 24 kHz, `base_url`; OpenAI voice names only | Yes | Kokoro-FastAPI (maps OpenAI names); not vLLM-Omni or Speaches | A |
| TTS | `XTTSService` (deprecated 1.7.0) | `services/xtts/tts.py` L93 | HTTP to the XTTS streaming server | Yes | XTTS-v2 weights | C |
| TTS | `NvidiaTTSService` | `services/nvidia/tts.py` L119 | Riva gRPC | Yes | Riva or NIM only | C |
| Memory | `Mem0MemoryService` | `services/mem0/memory.py` L39 | In-process mem0 with a local config | n/a | mem0 plus a local vector store | A |
| Tools | `MCPClient` | `services/mcp_service.py` L188 | Model Context Protocol | n/a | Any MCP server | A |
| Vision | `MoondreamService` | `services/moondream/vision.py` L75 | In-process | n/a | Moondream weights (licence not audited) | Not audited |
| VAD | `SileroVADAnalyzer` | `audio/vad/silero.py` L130 | In-process ONNX | n/a | Silero VAD | A |
| Turn | `LocalSmartTurnAnalyzerV3`, `HttpSmartTurnAnalyzer` | `audio/turn/smart_turn/local_smart_turn_v3.py` L28; `http_smart_turn.py` L24 | In-process ONNX; HTTP | n/a | Smart Turn v3.2 | A |
| Noise | `RNNoiseFilter` | `audio/filters/rnnoise_filter.py` L28 | In-process | n/a | RNNoise | A |
| Transport | `SmallWebRTCTransport` | `transports/smallwebrtc/transport.py` L951 | WebRTC (aiortc) | n/a | Peer to peer plus coturn | A |
| Transport | `LiveKitTransport` | `transports/livekit/transport.py` L1244 | WebRTC through LiveKit | n/a | Self-hosted LiveKit server | A |
| Transport | FastAPI and WebSocket server transports | `transports/websocket/fastapi.py`, `server.py` | WebSocket | n/a | None needed | A |
| Bus | `RedisBus`, `PgmqBus` | `bus/network/redis.py` L27; `bus/network/pgmq.py` L31 | Redis protocol; Postgres | n/a | Valkey; PostgreSQL with PGMQ | A |
| Tracing | OpenTelemetry setup and decorators | `utils/tracing/` | OTLP | n/a | Any OTLP back end | A |

- Sources for this table are the local files named in it, the extras in `/home/user/pipecat/pyproject.toml` (L83, L110, L113, L116, L117, L122, L127, L129, L132-136, L154, L157, L160), and the back-end licences cited in sections 2, 3 and 5.
- Classes that look self-hostable but are not: `MistralSTTService` and `GradiumSTTService`/TTS have no open server that speaks their protocol (section 3), and `UltravoxRealtimeLLMService` (`services/ultravox/llm.py` L168) targets a hosted realtime API. — local files; [vLLM realtime API](https://docs.vllm.ai/en/latest/api/vllm/entrypoints/speech_to_text/realtime/api_router)

### Inferences
- The in-process classes are the quickest route to a fully open demo on one machine, but every speech one of them is either segmented (no partial transcripts) or small-model quality. A production stack will use the URL-override classes against GPU servers.
- Reusing vendor-named classes (`DeepgramSTTService`, `CartesiaTTSService`, `ElevenLabsTTSService`) against emulating servers works, but it couples the deployment to someone else's protocol and to that vendor's SDK version. It is a good bridge and a poor foundation; the gaps in section 8 list the direct services worth writing.

### Gaps
- None of the pairings was executed end to end in this pass; the table records what the code and the servers' documentation say.
- Moondream's licence and the MLX Whisper package licence were not opened.
- The many other OpenAI-compatible provider wrappers in `services/` (for example `qwen`, `together`, `groq`) could also be pointed at a self-hosted endpoint through `base_url`, but they default to hosted APIs and were not individually checked.

## 7. What licence traps hide in "open" infrastructure?

### Takeaway
The traps fall into six kinds: copyleft pulled into the bot process, open-core enterprise folders, relicensed projects, tier-B codecs behind permissive weights, non-commercial data behind permissive weights, and proprietary binaries under open source code. Each has a concrete example in this stack and a cheap avoidance.

### Cited Findings

| Trap | Concrete example in this stack | Avoidance | Source |
|---|---|---|---|
| Copyleft in the bot process | `piper-tts` is GPL-3.0-or-later; `kokoro-onnx` depends on `phonemizer` (GPL-3.0-or-later) and espeak-ng (GPL-3.0); `misaki[en]` pulls the same pair | Run TTS out of process (Kokoro-FastAPI, Piper HTTP server) and call it over the network | [piper-tts](https://pypi.org/project/piper-tts/); [kokoro-onnx](https://pypi.org/project/kokoro-onnx/); [phonemizer](https://pypi.org/project/phonemizer/); [misaki](https://pypi.org/project/misaki/) |
| AGPL network clause | Grafana, Loki, Tempo, Mimir, Garage, OpenObserve; `mod_audio_stream` behind the community FreeSWITCH serializer; community wrappers `openedai-speech` and `chatterbox-tts-api` | Use unmodified, or publish modifications; prefer Apache-2.0 alternatives where you expect to patch | [grafana](https://raw.githubusercontent.com/grafana/grafana/main/LICENSE); [mod_audio_stream](https://raw.githubusercontent.com/amigniter/mod_audio_stream/main/LICENSE); [openedai-speech](https://raw.githubusercontent.com/matatonic/openedai-speech/main/LICENSE); [chatterbox-tts-api](https://raw.githubusercontent.com/travisvn/chatterbox-tts-api/main/LICENSE) |
| Open-core enterprise folders | Langfuse `ee/`; SigNoz `ee/` and `cmd/enterprise/`; LiteLLM `enterprise/`; Weaviate `wl/` | Build and deploy the open edition only; do not enable licence-key features | [langfuse](https://raw.githubusercontent.com/langfuse/langfuse/main/LICENSE); [signoz](https://raw.githubusercontent.com/SigNoz/signoz/main/LICENSE); [litellm](https://raw.githubusercontent.com/BerriAI/litellm/main/LICENSE); [weaviate](https://raw.githubusercontent.com/weaviate/weaviate/main/LICENSE) |
| Relicensed or abandoned projects | Redis (BSD-3 up to 7.2, tri-licence from 8); MinIO (archived, AGPL frozen, commercial AIStor); Terraform and Vault (BUSL); Sentry (FSL); SimulStreaming (was non-commercial, now MIT) | Pin the fork with a stable licence: Valkey, SeaweedFS, OpenTofu, OpenBao; re-check licences at each upgrade | [Redis licences](https://redis.io/legal/licenses); [minio](https://github.com/minio/minio); [terraform](https://raw.githubusercontent.com/hashicorp/terraform/main/LICENSE); [SimulStreaming releases](https://github.com/ufal/SimulStreaming/releases) |
| Tier-B codec or tokenizer behind permissive weights | Gepard (Apache-2.0) needs NanoCodec (NVIDIA Open Model License) | Read the licence of every model the checkpoint downloads at start-up, not only the headline repository | [gepard-1.0 card](https://huggingface.co/nineninesix/gepard-1.0); [NanoCodec card](https://huggingface.co/nvidia/nemo-nano-codec-22khz-1.89kbps-21.5fps) |
| Non-commercial data behind permissive weights | Gepard was trained on Emilia data, whose original subset is CC BY-NC 4.0; its card does not say which subset was used | Record data provenance in the risk register; prefer models whose cards state permissive training data | [Emilia dataset card](https://huggingface.co/datasets/amphion/Emilia-Dataset); [Emilia discussion 22](https://huggingface.co/datasets/amphion/Emilia-Dataset/discussions/22) |
| Repository with no licence | `nineninesix-ai/gepard-vllm`; `pipecat-ai/nemotron-january-2026` (MIT only in `pyproject.toml`); `kyutai/tts-voices` (no licence tag) | Ask the owner for a licence before depending on it; use a licensed equivalent meanwhile | [gepard-vllm](https://github.com/nineninesix-ai/gepard-vllm); [nemotron-january-2026](https://github.com/pipecat-ai/nemotron-january-2026); [kyutai/tts-voices](https://huggingface.co/kyutai/tts-voices) |
| Framework-locked model licence | LiveKit turn detector may be used only with LiveKit Agents | Use Smart Turn v3.2 in Pipecat | [LICENSE](https://huggingface.co/livekit/turn-detector/blob/main/LICENSE) |
| Open code, paid operation | jambonz repositories are MIT, yet self-hosting "requires a license key" | Use LiveKit SIP, Pipecat `SIPTransport`, Asterisk or FreeSWITCH | [jambonz self-hosting](https://docs.jambonz.org/self-hosting/overview) |
| Open source code, proprietary binaries | NVIDIA GPU Operator and driver images; CUDA runtime; Riva/NIM containers | Accept and document the GPU driver layer; avoid NIM | [GPU Operator docs](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/index.html); [NIM EULA](https://docs.nvidia.com/nim/speech/latest/resources/eula.html) |
| Licence that can change under you | NVIDIA Open Model License lets NVIDIA update the terms; FunASR's model licence revises automatically; OpenMDW-1.1 is still under OSI review | Pin model revisions and keep a copy of the licence text that applied when you adopted them | [NVIDIA Open Model License](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-open-model-license/); [FunASR MODEL_LICENSE](https://github.com/modelscope/FunASR/blob/main/MODEL_LICENSE); [OSI blog](https://opensource.org/blog/open-source-ai-salons-shaping-the-osaid-together) |
| Unreliable "open" labels on leaderboards and model hubs | TTS Arena marks Chatterbox (MIT) as not open; the Emilia repository tag reads CC-BY-4.0 while its card restricts the original subset to non-commercial use | Open the LICENSE file and the card text; do not filter by tag | `/home/user/pipecat/research_notes/Voice agent stack extended review/section_3_open_equivalents_review.md`; [Emilia dataset card](https://huggingface.co/datasets/amphion/Emilia-Dataset) |

### Inferences
- Most traps are avoided by one architectural rule: keep every model and every copyleft component behind a network API in its own container, and keep the Pipecat bot process limited to permissively licensed Python packages.
- Default deployment files are where non-open pieces creep back in. Langfuse's Compose file (Redis and MinIO images) and Gepard's server image (NVIDIA CUDA base) are examples already seen in this audit.
- A licence audit is not a one-off. Several projects in this stack changed licence recently, in both directions: Redis and MinIO became less open, while SimulStreaming, Gemma and the MCP specification became more open or moved between open licences.

### Gaps
- Dependency trees were inspected only for the Kokoro and Piper Python packages. No full software bill of materials (for example from a container scan) was produced for the other servers.
- Whether CosyVoice's training data also includes Emilia was reported by a third party in an earlier pass and not verified against a primary source.

## 8. What do the tier-A-only stack and the pragmatic stack look like, and which Pipecat integration gaps need new code?

### Takeaway
A tier-A-only stack is buildable today and gives up two things against the earlier recommendation: the Nemotron ASR (the nearest tier-A streaming model, Voxtral Realtime, was about 300 ms slower at the median with roughly 2.5 times the semantic error rate on Pipecat's benchmark, where it ran on Mistral's hosted API and Nemotron was self-hosted) and Gepard itself. The pragmatic stack keeps both as documented tier-B exceptions on open servers, removes Riva/NIM, Redis 8, MinIO and jambonz, and needs five small pieces of new Pipecat code (gaps 4, 5, 6, 8 and 9) plus an upgrade from 1.11.0.

### Cited Findings

#### 8.1 Stack 1: tier A only

| Layer | Component (licence) | Pipecat path | What it gives up against the earlier recommendation |
|---|---|---|---|
| Client | Pipecat client SDKs, Voice UI Kit (BSD-2) | RTVI | Nothing |
| Transport | `SmallWebRTCTransport` on aiortc (BSD-3) for one-to-one; LiveKit server (Apache-2.0) when rooms, SIP or recording are needed; coturn (BSD-3) | `transports/smallwebrtc/transport.py`, `transports/livekit/transport.py` | Nothing |
| Telephony | LiveKit SIP (Apache-2.0) today; Pipecat `SIPTransport` (BSD-2) behind Kamailio or Asterisk after upgrading | `LiveKitTransport`; upstream `transports/sip/` | Nothing; jambonz excluded |
| Orchestration | Pipecat, Pipecat Flows (BSD-2) | Core | Nothing |
| VAD, turn, noise | Silero VAD (MIT), Smart Turn v3.2 (BSD-2), RNNoise (BSD-3) | `audio/vad/silero.py`, `audio/turn/smart_turn/`, `audio/filters/rnnoise_filter.py` | Nothing |
| Streaming ASR | Voxtral Mini 4B Realtime (Apache-2.0) on vLLM `/v1/realtime` (Apache-2.0). Alternatives: Kyutai STT 1B (CC-BY-4.0) on moshi-server for English and French; Moonshine v2 (MIT) in-process for CPU | New `VLLMRealtimeSTTService`, or WhisperLiveKit (Apache-2.0) in front with the existing `DeepgramSTTService` | Nemotron English: 221 ms median and 1.95% semantic WER, against 525 ms and 4.97% for Voxtral Realtime on Mistral's hosted API; P99 252 ms against 1,913 ms |
| LLM | Gemma 4 31B or Qwen3.8 27B (Apache-2.0) on vLLM or SGLang (Apache-2.0) | `OpenAILLMService(base_url=...)` | Nothing |
| TTS | Kokoro-82M (Apache-2.0) on Kokoro-FastAPI (Apache-2.0). Qwen3-TTS (Apache-2.0) on vLLM-Omni when cloning is required | `CartesiaTTSService(url=...)` unmodified; Qwen3-TTS needs the new generic speech service | Gepard (the user's chosen voice), voice cloning unless Qwen3-TTS is added. Kokoro rates 1476 on TTS Arena v2; no board ranks it against Gepard |
| Knowledge base | PostgreSQL + pgvector (PostgreSQL License) or Qdrant (Apache-2.0); bge-m3 (MIT) or Qwen3-Embedding (Apache-2.0) on TEI | LLM function tool; `Mem0MemoryService` for memory | Nothing |
| Tools | MCP (MIT) | `MCPClient` | Nothing |
| State and bus | Valkey (BSD-3) or PGMQ (PostgreSQL License) | `RedisBus`, `PgmqBus` | Nothing; Redis 8 excluded |
| Observability | OpenTelemetry to Langfuse core (MIT) with ClickHouse, Valkey, SeaweedFS; Jaeger and Prometheus (Apache-2.0). Grafana (AGPL-3.0) is open source and acceptable unmodified | `utils/tracing/` | Langfuse enterprise features (roles, retention, audit logs) |
| Object storage | SeaweedFS (Apache-2.0) | Upstream `S3RecordingStorage(endpoint_url=...)`; `AudioBufferProcessor` on 1.11.0 | Nothing; MinIO excluded |
| Guardrails and PII | Presidio (MIT), NeMo Guardrails (Apache-2.0), Qwen3Guard or Granite Guardian (Apache-2.0) | `text_transforms` hooks; a small custom processor | Nothing |
| Evaluation | Pipecat evals with an Ollama judge; EVA (MIT); voicetest (Apache-2.0) | `pipecat eval` | Nothing |
| Platform | Kubernetes, KEDA, Karpenter (Apache-2.0); OpenTofu and OpenBao (MPL-2.0) | n/a | Nothing |
| GPU layer | NVIDIA device plugin and container toolkit (Apache-2.0 source) on the proprietary NVIDIA driver and CUDA runtime | n/a | **Unavoidable exception** on NVIDIA GPUs in every variant of the stack |

- Benchmarks behind the "gives up" column: Pipecat STT benchmark for ASR; TTS Arena v2 for Kokoro (via sibling notes). — [Pipecat STT benchmark](https://www.pipecat.ai/benchmarks/speech-to-text); `/home/user/pipecat/research_notes/Voice agent stack extended review/section_3_open_equivalents_review.md`
- The earlier report's end-to-end figure, 508 ms P50 and 544 ms P90 server-side voice to voice, was measured with NVIDIA speech models. No equivalent measurement exists for a tier-A-only pipeline. — `/home/user/pipecat/reports/Cascaded voice agent production stacks.md` L168

#### 8.2 Stack 2: pragmatic, tier B allowed where no tier-A option is competitive

Identical to stack 1 except for the rows below. Each exception is a model weight file; every server and every infrastructure component stays tier A.

| Layer | Exception | Licence and tier | Why it is justified | How it is served without a tier-C piece | Condition to watch |
|---|---|---|---|---|---|
| Streaming ASR, English | Nemotron Speech Streaming en 0.6B | NVIDIA Open Model License, B | Fastest and most accurate open-weight streaming model on Pipecat's benchmark: 221 ms median, 252 ms P99, 1.95% semantic WER. The best tier-A streaming figure is 525 ms and 4.97% | NeMo (Apache-2.0) behind a WebSocket server, with the client ported from `pipecat-ai/nemotron-january-2026`; no Riva or NIM | NVIDIA may update the licence; rights end if a guardrail is bypassed; the server repository's licence needs confirming |
| Streaming ASR, multilingual | Nemotron 3.5 ASR Streaming 0.6B | OpenMDW-1.1, B | 236 ms median and 4.58% on the same benchmark, with a licence that grants use "without restriction" | Same server | Moves to tier A if OSI approves OpenMDW-1.1 |
| TTS | Gepard 1.0/1.1 (the user's choice) | Weights Apache-2.0; NanoCodec under NVIDIA Open Model License; B overall | Chosen by the user; vendor reports about 50 ms first audio and voice cloning on its own server | vLLM-Omni (Apache-2.0), default voice only, measured at 409 to 478 ms mean first packet for one stream on an RTX 5090 with the config on main (189 to 192 ms with an unmerged change); or `gepard-vllm` once nineninesix grants a licence | Codec licence; server licence; Emilia data provenance; no word timestamps; vLLM-Omni throughput of one to four streams per GPU |
| TTS fallback | Kokoro-82M on Kokoro-FastAPI | Apache-2.0, A | Keeps a fully open voice available behind the same `CartesiaTTSService` class | Already tier A | None |

- Figures in this table come from the Pipecat STT benchmark, the Gepard model card and the vLLM-Omni benchmark records cited in section 5. — [Pipecat STT benchmark](https://www.pipecat.ai/benchmarks/speech-to-text); [gepard-1.0 card](https://huggingface.co/nineninesix/gepard-1.0); [PR #12727 patch](https://patch-diff.githubusercontent.com/raw/vllm-project/vllm-omni/pull/12727.patch)

#### 8.3 Pipecat integration gaps that need new code or an upgrade

| # | Gap | Evidence | Work | Needed by |
|---|---|---|---|---|
| 1 | No service for vLLM's `/v1/realtime` | `OpenAIRealtimeSTTService` sends GA-shaped sessions at 24 kHz and expects `conversation.item...` events (`services/openai/stt.py` L233); vLLM wants a flat `session.update`, 16 kHz PCM16 and emits `transcription.delta/.done` | New `VLLMRealtimeSTTService` on `WebsocketSTTService`: wait for `session.created`, send `session.update` with the model, send a plain `input_audio_buffer.commit` when the user starts speaking, stream `input_audio_buffer.append` at 16 kHz, send a commit with `final: true` when Pipecat's VAD or turn analyzer ends the turn, map deltas to interim frames and `transcription.done` to the final frame. The server does no endpointing, so the utterance boundary must come from Pipecat. Small: one file plus tests. Zero-code interim: WhisperLiveKit with `DeepgramSTTService` | Stack 1 |
| 2 | No service for Kyutai moshi-server (STT and TTS) | Protocol is msgpack over WebSocket at 24 kHz; `GradiumSTTService` uses a different JSON protocol | Two new services. STT maps `Word` messages to transcripts and can expose the model's pause predictions as a turn signal. TTS streams LLM words in and audio out. Medium: reference clients exist in Kyutai's scripts and in Unmute (MIT) | Optional, stack 1 |
| 3 | No service for the sherpa-onnx streaming server | Binary float32 in, JSON `text`/`segment` out | New WebSocket STT service. Small | Optional, CPU or edge |
| 4 | NeMo WebSocket ASR client is outside the framework and pinned to an old Pipecat | `NVidiaWebSocketSTTService` in `pipecat-ai/nemotron-january-2026` targets `pipecat-ai==0.0.98` | Port the client to the current settings and `WebsocketSTTService` APIs, package the server, confirm its licence. Small to medium | Stack 2 |
| 5 | No generic OpenAI-compatible speech TTS service | `OpenAITTSService` rejects any voice outside OpenAI's list (`services/openai/tts.py` L261-266), assumes 24 kHz, and is deprecated upstream since 1.18.0 in favour of a Realtime-API class that does not speak `/v1/audio/speech` | New service: free-form `voice`, configurable source sample rate, raw PCM streaming (`stream=true`, `stream_format="audio"`), optional vLLM-Omni WebSocket with word timestamps. Small. Unlocks Gepard, Qwen3-TTS, CosyVoice 3 and Chatterbox on vLLM-Omni, and Speaches | Both (Gepard on vLLM-Omni; Qwen3-TTS) |
| 6 | Gepard on the Cartesia protocol loses assistant text on interruption | Server sends no word timestamps; text is committed only at `done` (sibling section 4) | Either add timestamps to the server (forced aligner) or subclass `CartesiaTTSService` to push text frames as audio is sent. Small. Also obtain a licence for `gepard-vllm` | Stack 2 |
| 7 | Local Pipecat 1.11.0 lacks native SIP, the jambonz serializer, S3 recording storage and STT text transforms | Added upstream in 1.17.0, 1.16.0, 1.19.0 and 1.17.0 | Upgrade to 1.19.0 and work through deprecations. No new code | Both, if native SIP or recording is wanted |
| 8 | No guardrail or PII processor in the framework | Only the `text_transforms` hook exists | Wrap Presidio as transform callables for STT and TTS text; add a `FrameProcessor` (or use community `pipecat-guardrails`) for policy checks with NeMo Guardrails or a guard model. Small | Both |
| 9 | No retrieval service for pgvector or Qdrant | No such class under `services/` | An LLM function tool that embeds the query (TEI) and searches the store. Small | Both |
| 10 | `RedisBus` and LiveKit are unverified on Valkey | Compatibility is claimed by Valkey, not tested here | A test run, no code expected | Both |
| 11 | WhisperLiveKit's Deepgram route is unverified on 1.11.0 | Author tested with Pipecat 1.17.0 and `deepgram-sdk` 7.21.0 | A test run; pin the SDK version that works | Stack 1 interim path |

- Sources for the evidence column: the local files named; [vLLM realtime API](https://docs.vllm.ai/en/latest/api/vllm/entrypoints/speech_to_text/realtime/api_router); [Kyutai scripts](https://github.com/kyutai-labs/delayed-streams-modeling/tree/main/scripts); [Unmute LICENSE](https://raw.githubusercontent.com/kyutai-labs/unmute/main/LICENSE); [sherpa-onnx streaming_server.py](https://github.com/k2-fsa/sherpa-onnx/blob/master/python-api-examples/streaming_server.py); [nemotron-january-2026](https://github.com/pipecat-ai/nemotron-january-2026); [Pipecat changelog](https://github.com/pipecat-ai/pipecat/blob/main/CHANGELOG.md); [WhisperLiveKit integrations](https://raw.githubusercontent.com/QuentinFuxa/WhisperLiveKit/main/docs/integrations.md); [Valkey clients](https://valkey.io/clients/); `/home/user/pipecat/research_notes/Voice agent stack extended review/section_4_gepard_integration_review.md`

#### 8.4 Corrections to the earlier report that follow from this audit

- Nemotron 3.5 ASR Streaming is licensed under OpenMDW-1.1, not the NVIDIA Open Model License that the earlier ASR row implies for the NVIDIA choice. — [card](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b); `/home/user/pipecat/reports/Cascaded voice agent production stacks.md` L83, L139
- The earlier stack reaches NVIDIA ASR "over Riva gRPC" (L139). Riva/NIM needs an NVIDIA AI Enterprise licence in production, so that path is tier C. — [NIM prerequisites](https://docs.nvidia.com/nim/speech/latest/get-started/prerequisites.html)
- "Pipecat's carrier WebSockets lack transfers" (L80) now has an upstream answer. 1.17.0 (22 Nov 2026) added a native `SIPTransport` with REFER-based transfers (`sip_refer()` and `sip_attended_transfer()`, which "needs a peer that processes REFER"). 1.19.0 (17 Dec 2026) added `sip_call_transfer()`, which connects the two calls inside the bot's SIP stack: "No REFER is sent, so it works on a carrier trunk." 1.16.0 (11 Nov 2026) added a jambonz serializer. None of these is in the local 1.11.0. — [Pipecat changelog](https://github.com/pipecat-ai/pipecat/blob/main/CHANGELOG.md)
- The Redis bus row (L144) should name Valkey, because Redis 8 is no longer permissively licensed. — [Redis licences](https://redis.io/legal/licenses)
- `gepard-vllm` (L112) has no licence, and vLLM-Omni is a second, Apache-2.0 serving path for Gepard. — [gepard-vllm](https://github.com/nineninesix-ai/gepard-vllm); [vLLM-Omni TTS README](https://github.com/vllm-project/vllm-omni/blob/main/examples/online_serving/text_to_speech/README.md)
- MinIO should not appear as an object-store option: its repository is archived and unmaintained. — [minio](https://github.com/minio/minio)

### Inferences
- The pragmatic stack is the better recommendation for this user. It honours the Gepard choice, keeps the only ASR with strong measured latency, and still removes every tier-C runtime component except the GPU driver. Its exceptions are three weight files with commercial-use licences, each listed with the condition to monitor.
- If the requirement is read literally ("everything open source"), stack 1 is the answer, and the user should be told plainly that Gepard does not fit it because of NanoCodec.
- The order of work that removes the most risk first: (a) stand up Kokoro-FastAPI as the tier-A voice, which needs no code; (b) ask nineninesix to add a licence to `gepard-vllm`, which costs nothing and decides the Gepard serving path; in parallel write the generic speech service (gap 5) so Gepard can run on vLLM-Omni, accepting the default voice only and one to four streams per GPU for now; (c) port the NeMo WebSocket client (gap 4) to drop Riva; (d) write `VLLMRealtimeSTTService` (gap 1) so a tier-A ASR is ready if the NVIDIA terms change; (e) upgrade to 1.19.0 for SIP and recording.
- Gaps 1, 3, 5, 8 and 9 are each about one file of code. None of the gaps is a research problem.

### Gaps
- No end-to-end latency or quality measurement exists for either stack as specified here. The "gives up" figures come from single-layer benchmarks, and the Voxtral number is from a hosted API.
- Sizes in table 8.3 are my estimates from reading the protocols; none of the services was prototyped.
- Whether nineninesix will license `gepard-vllm`, and under what terms, is unknown. Only the user or the vendor can resolve it.
- Indic-language ASR and TTS choices are out of scope here and may add tier-B or tier-C items of their own; another agent covers them.
