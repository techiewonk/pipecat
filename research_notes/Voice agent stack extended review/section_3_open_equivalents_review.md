# Review and extension of "Every layer has a permissive open equivalent, and licences are the main trap"

Scope: section 3 (lines 72-102) of `reports/Cascaded voice agent production stacks.md`, written 17 Nov 2026. All checks below were made on **25 Dec 2026** unless a different date is given.

How the checks were made, so the writer can weigh them:

- **Licences** were read from the primary source: the `LICENSE`/`COPYING` file fetched from `raw.githubusercontent.com`, the Hugging Face model card front matter and `LICENSE` file, or the licence publisher's own page. "HF metadata" means the `license` field returned by the Hugging Face API for that repo.
- **Release dates** are the Hugging Face repo `createdAt` date unless the model card states a release date. A repo can be created before the public release.
- **Leaderboards** were read live: the Open ASR Leaderboard Space (version entry dated 23 Dec 2026), the TTS Arena v2 API (25 Dec 2026), Artificial Analysis (two captures, 9 Dec and 22 Dec 2026), Pipecat's STT benchmark page, and the `aiewf-eval` README.
- **Not reachable**: the GitHub API and release feeds (403 from this environment), Reddit (403), and two gated Hugging Face repos. Items that depended on these are marked "could not verify".
- Indic ASR/TTS and Gepard are covered by other reviewers and are only touched where the section's table names them.

## 1. Corrections to the existing section

Status values: **Confirmed**, **Corrected**, **Could not verify**.

### 1a. Table rows and licence claims

| # | Claim in the section | Status | Corrected or confirmed value | Source |
|---|---|---|---|---|
| 1 | Pipecat is BSD-2-Clause | Confirmed | BSD 2-Clause, copyright Daily 2024–2026. Same text in the local checkout's `LICENSE`. | [pipecat LICENSE](https://raw.githubusercontent.com/pipecat-ai/pipecat/main/LICENSE) |
| 2 | LiveKit Agents is Apache-2.0 | Confirmed | Apache-2.0. | [livekit/agents LICENSE](https://raw.githubusercontent.com/livekit/agents/main/LICENSE) |
| 3 | TEN "carries a non-compete with Agora" | Confirmed, and it is broader than stated | Apache-2.0 "with additional conditions". Condition 1: "You may not (i) host the TEN Framework or the Derivative Works on any End User devices, including but not limited to any mobile terminal devices or (ii) Deploy the TEN Framework in a way that competes with Agora's offerings and/or that allows others to compete with Agora's offerings, including without limitation enabling any third party to develop or deploy Applications." Condition 2 limits deployment to "your Application(s) solely for your benefit and the benefit of your direct End Users". So it also bars on-device hosting and platform-style resale, not only competing with Agora. | [ten-framework LICENSE](https://raw.githubusercontent.com/TEN-framework/ten-framework/main/LICENSE) |
| 4 | Vocode dormant since Nov 2024 | Could not verify | Licence is MIT. Commit activity could not be read (GitHub API blocked). | [vocode-core LICENSE](https://raw.githubusercontent.com/vocodedev/vocode-core/main/LICENSE) |
| 5 | LiveKit server Apache-2.0 | Confirmed | Apache-2.0. | [livekit/livekit LICENSE](https://raw.githubusercontent.com/livekit/livekit/master/LICENSE) |
| 6 | Alternatives mediasoup, Janus, Pion (no licences given) | Corrected (licences added) | mediasoup **ISC**; Janus **GPL-3.0** (copyleft, matters if you modify and distribute); Pion **MIT**. | [mediasoup](https://raw.githubusercontent.com/versatica/mediasoup/master/LICENSE), [Janus COPYING](https://raw.githubusercontent.com/meetecho/janus-gateway/master/COPYING), [pion/webrtc](https://raw.githubusercontent.com/pion/webrtc/main/LICENSE) |
| 7 | LiveKit SIP Apache-2.0 | Confirmed | Apache-2.0 (`LICENSE.txt`). LiveKit Egress is also Apache-2.0. | [livekit/sip](https://raw.githubusercontent.com/livekit/sip/main/LICENSE.txt), [livekit/egress](https://raw.githubusercontent.com/livekit/egress/main/LICENSE) |
| 8 | "jambonz self-hosting is commercially licensed" | Confirmed, with nuance | The jambonz component repos carry an **MIT** licence file, but the vendor's self-hosting page requires a licence key "keyed to your selected domain name": **$7 per session** or **$2,000 per month unlimited**, with a free trial licence and separate air-gapped and OEM licences. The two statements coexist; treat self-hosted jambonz as paid. | [jambonz self-hosting](https://jambonz.org/self-hosting), [jambonz-feature-server LICENSE](https://raw.githubusercontent.com/jambonz/jambonz-feature-server/main/LICENSE) |
| 9 | Kamailio + Asterisk/FreeSWITCH (no licences given) | Corrected (licences added) | Kamailio **GPL** (v2 text; plug-ins must be GPL-compatible); Asterisk **GPLv2**, with commercial licences from Sangoma; FreeSWITCH **MPL-1.1**. All three are copyleft to some degree, which matters for modified or embedded distribution, not for running them as a service. | [Kamailio COPYING](https://raw.githubusercontent.com/kamailio/kamailio/master/COPYING), [Asterisk LICENSE](https://raw.githubusercontent.com/asterisk/asterisk/master/LICENSE), [FreeSWITCH LICENSE](https://raw.githubusercontent.com/signalwire/freeswitch/master/LICENSE) |
| 10 | Silero VAD v6, MIT | Confirmed; version updated | MIT. Latest PyPI release is **6.3 (23 Nov 2026)**, after the report. The old notes list 6.2.3 (23 Sep 2026) as latest. | [silero-vad LICENSE](https://raw.githubusercontent.com/snakers4/silero-vad/master/LICENSE), [PyPI silero-vad](https://pypi.org/project/silero-vad/) |
| 11 | "TEN VAD's Apache licence has a non-compete clause" | Confirmed | Same additional conditions as TEN Framework, minus the end-user-device ban: "You may not Deploy the ten-vad in a way that competes with Agora's offerings and/or that allows others to compete with Agora's offerings, including without limitation enabling any third party to develop or deploy Applications." Copyright Agora 2025. | [ten-vad LICENSE](https://huggingface.co/TEN-framework/ten-vad/blob/main/LICENSE) |
| 12 | Smart Turn v3.2: 8 MB, CPU, 23 languages, "BSD-2 (weights, data, training code)" | Corrected on data licence | Version, size and language count confirmed from the repo README ("Smart Turn v3.2", "Support for 23 languages", 8 MB int8 ONNX). Code and weights are BSD-2-Clause. **The training dataset is CC-BY-4.0, not BSD-2** (`pipecat-ai/smart-turn-data-v3.2-train`, created 7 Jan 2026). Still permissive; attribution required. Hugging Face weights repo is `pipecat-ai/smart-turn-v3` (titled "Smart Turn v3.x", created 11 Sep 2025, last modified 7 Jan 2026). | [smart-turn README](https://github.com/pipecat-ai/smart-turn), [smart-turn LICENSE](https://raw.githubusercontent.com/pipecat-ai/smart-turn/main/LICENSE), [HF smart-turn-v3](https://huggingface.co/pipecat-ai/smart-turn-v3), [dataset](https://huggingface.co/datasets/pipecat-ai/smart-turn-data-v3.2-train) |
| 13 | LiveKit's detector is under a separate "LiveKit Model License" | Confirmed; terms now read and they are a hard restriction | "you may use these LiveKit models freely but can only use them together with the LiveKit Agents framework. You cannot use the LiveKit models on a standalone basis or with any other frameworks." Section 3 also bars using the models or their outputs "to improve or otherwise develop any other models". Last updated 25 Nov 2024. **It cannot be used inside Pipecat.** LiveKit's docs say this licence covers "the text turn detector and the v1-mini model", that the text detector is deprecated and "slated for removal in version 2.0" of the Agents SDK, and that it remains for cases "where you can't use LiveKit Inference". | [LiveKit Model License](https://huggingface.co/livekit/turn-detector/blob/main/LICENSE), [LiveKit turn detector docs](https://docs.livekit.io/agents/logic/turns/turn-detector/) |
| 14 | Streaming ASR: "NVIDIA Nemotron Speech Streaming 0.6B", NVIDIA Open Model License | Confirmed | Repo `nvidia/nemotron-speech-streaming-en-0.6b`, created 17 Dec 2025; card lists an older checkpoint dated 5 Jan 2026 and the current one dated **13 Mar 2026**. Card: "ready for commercial/non-commercial use", governed by the NVIDIA Open Model License. English only. Pipecat's benchmark calls it "Nemotron 3.0 ASR (en)". | [model card](https://huggingface.co/nvidia/nemotron-speech-streaming-en-0.6b) |
| 15 | Voxtral Mini 4B Realtime, Apache-2.0 | Confirmed | `mistralai/Voxtral-Mini-4B-Realtime-2602`, created 21 Jan 2026, Apache-2.0. | [model card](https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602) |
| 16 | Kyutai STT, CC-BY 4.0 | Confirmed | `kyutai/stt-1b-en_fr` (17 Jun 2025) and `kyutai/stt-2.6b-en` (6 Jun 2025) are CC-BY-4.0 weights; the serving code repo carries MIT (and Apache) licence files. | [stt-1b-en_fr](https://huggingface.co/kyutai/stt-1b-en_fr), [stt-2.6b-en](https://huggingface.co/kyutai/stt-2.6b-en), [delayed-streams-modeling](https://raw.githubusercontent.com/kyutai-labs/delayed-streams-modeling/main/LICENSE-MIT) |
| 17 | Moonshine v2, MIT | Confirmed, with one exception | All streaming models and all English models are MIT. "The only speech-to-text models that are NOT MIT are the legacy non-streaming models for languages other than English, which remain under the Moonshine Community License, a non-commercial license." Repo `moonshine-ai/moonshine-streaming-medium` (created 6 Jan 2026; the old `UsefulSensors/` path redirects). | [moonshine LICENSE](https://raw.githubusercontent.com/moonshine-ai/moonshine/main/LICENSE), [HF card](https://huggingface.co/moonshine-ai/moonshine-streaming-medium) |
| 18 | "NVIDIA terms allow commercial use but need review" | Confirmed; reviewed | See the licence summary in section 2c. Short version: commercial use and derivative models are allowed, NVIDIA claims no ownership of outputs, redistribution needs a copy of the agreement plus a notice line, and rights end automatically if a guardrail is bypassed without an equivalent replacement. | [NVIDIA Open Model License](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-open-model-license/) |
| 19 | "Riva/NIM production serving is not open source" | Could not verify | Not re-checked. NIM container terms were not read. | — |
| 20 | Segment ASR: Qwen3-ASR 1.7B, Apache-2.0 | Confirmed; no longer the best choice for English | `Qwen/Qwen3-ASR-1.7B` created 28 Jan 2026, Apache-2.0 (weights and code repo). Cohere Transcribe 2.0 (Apache-2.0, 4 Dec 2026) now scores better on English; see section 3. | [HF card](https://huggingface.co/Qwen/Qwen3-ASR-1.7B), [QwenLM/Qwen3-ASR LICENSE](https://raw.githubusercontent.com/QwenLM/Qwen3-ASR/main/LICENSE) |
| 21 | Parakeet TDT v3, CC-BY 4.0 | Confirmed | `nvidia/parakeet-tdt-0.6b-v3`, created 4 Aug 2025, CC-BY-4.0. | [HF card](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) |
| 22 | Granite Speech 5.0, Apache-2.0 | Confirmed | `ibm-granite/granite-speech-5.0-2b` (created 7 Oct 2026) and `granite-speech-5.0-470m-turboctc` (4 Aug 2026) are Apache-2.0. A separate `-turboctc-nc` variant exists whose licence was not read; avoid it until checked. | [2b card](https://huggingface.co/ibm-granite/granite-speech-5.0-2b), [turboctc card](https://huggingface.co/ibm-granite/granite-speech-5.0-470m-turboctc) |
| 23 | LLM: "Gemma 4 31B", Apache-2.0 | Confirmed | `google/gemma-4-31B-it`, repo created 11 Mar 2026, last modified 20 Jul 2026. HF metadata `apache-2.0`; the linked Google page is titled "Apache License 2.0". Not gated (Gemma 3 was). The old notes give 2 Apr 2026 as the release date; not re-checked. | [HF card](https://huggingface.co/google/gemma-4-31B-it), [Gemma 4 license page](https://ai.google.dev/gemma/docs/gemma_4_license) |
| 24 | "Qwen3.8 27B", Apache-2.0, reasoning off | Confirmed | `Qwen/Qwen3.8-27B`, created 5 Aug 2026, Apache-2.0. Card: thinking "is on by default and can be disabled per request" with `enable_thinking: False`. Note that siblings are **not** Apache: `Qwen3.8-Flash-Next` uses a "qwen-community-1.0" licence that requires a separate licence for Model-as-a-Service businesses, and `Qwen3.8-2.4T-A95B` is "other". | [HF card](https://huggingface.co/Qwen/Qwen3.8-27B), [Flash-Next LICENSE](https://huggingface.co/Qwen/Qwen3.8-Flash-Next/blob/main/LICENSE) |
| 25 | GLM-5.2 (licence "not verified") | Corrected (now verified) | `zai-org/GLM-5.2`, created 16 Jun 2026, **MIT** (LICENSE file, copyright Zhipu AI 2026). **Later versions are not MIT**: GLM-5.3 (25 Aug 2026) and GLM-5.4 (1 Dec 2026) use custom licences. See section 3. | [GLM-5.2 LICENSE](https://huggingface.co/zai-org/GLM-5.2/blob/main/LICENSE) |
| 26 | gpt-oss-120b | Confirmed | `openai/gpt-oss-120b`, created 4 Aug 2025, Apache-2.0. | [HF card](https://huggingface.co/openai/gpt-oss-120b) |
| 27 | "Small-active MoE variants and gpt-oss are weaker at tool calls" | Partly confirmed | Confirmed for MoE on the primary board: Gemma 4 26B-A4B 83.4% pass with 13.4% tool errors; Qwen3.6 35B-A3B 82.6% with 5.6% tool errors. **gpt-oss is not on the current public board**, so that half could not be verified against the primary source. | [aiewf-eval README](https://github.com/kwindla/aiewf-eval) |
| 28 | LLM serving: vLLM or SGLang, Apache-2.0 | Confirmed; versions updated | Both Apache-2.0. Latest: **vLLM 0.35.0 (8 Dec 2026)**, **SGLang 1.0.1 (19 Dec 2026; 1.0.0 on 1 Dec)**. | [vLLM LICENSE](https://raw.githubusercontent.com/vllm-project/vllm/main/LICENSE), [SGLang LICENSE](https://raw.githubusercontent.com/sgl-project/sglang/main/LICENSE), [PyPI vllm](https://pypi.org/project/vllm/), [PyPI sglang](https://pypi.org/project/sglang/) |
| 29 | TensorRT-LLM (old notes: "Apache 2.0") | Corrected | **Mixed.** The project is Apache-2.0 "unless otherwise specified", but seven kernel directories (precompiled attention and GEMM kernels) are under the proprietary **NVIDIA Software License Agreement** plus AI product-specific terms. PyPI lists the licence as "NVIDIA Software License Agreement, Apache…". | [TensorRT-LLM LICENSE](https://raw.githubusercontent.com/NVIDIA/TensorRT-LLM/main/LICENSE), [PyPI tensorrt-llm](https://pypi.org/project/tensorrt-llm/) |
| 30 | llama.cpp | Confirmed | MIT. | [llama.cpp LICENSE](https://raw.githubusercontent.com/ggml-org/llama.cpp/master/LICENSE) |
| 31 | "Ollama serialises requests" | Confirmed for this model family | Winder.ai measured Ollama 0.34.4 at 33 tokens/s at 1, 10 and 50 concurrent requests on Qwen3.8-27B: "its scheduler forces a single slot for the Qwen3.5 family, since February 2026". Median wait for first token at 50 concurrent: 381 s. Ollama is MIT. | [Winder.ai](https://winder.ai/vllm-vs-ollama-vs-sglang-llm-inference-comparison/), [ollama LICENSE](https://raw.githubusercontent.com/ollama/ollama/main/LICENSE) |
| 32 | "TGI is archived" | Could not verify | Licence file is Apache-2.0. Archive status not readable (GitHub API blocked). | [TGI LICENSE](https://raw.githubusercontent.com/huggingface/text-generation-inference/main/LICENSE) |
| 33 | Gepard: Apache-2.0 weights; NanoCodec under NVIDIA Open Model License | Confirmed (detail for the Gepard reviewer) | `nineninesix/gepard-1.0` created 22 Jun 2026, Apache-2.0. The card links the codec to the **June 2024 PDF version** of the NVIDIA Open Model License, not the current web text (last modified 24 Oct 2025). Which version governs was not resolved. | [Gepard card](https://huggingface.co/nineninesix/gepard-1.0), [NanoCodec card](https://huggingface.co/nvidia/nemo-nano-codec-22khz-0.6kbps-12.5fps) |
| 34 | Kokoro-82M, Qwen3-TTS, CosyVoice 3, Maya 2 Native "all Apache-2.0" | Confirmed | `hexgrad/Kokoro-82M` (26 Dec 2024); `Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice` and `Qwen/Qwen3-TTS-12Hz-0.6B-Base` (21 Jan 2026); `FunAudioLLM/Fun-CosyVoice3-0.5B-2512` (11 Dec 2025); `maya-research/maya2-native` (26 Oct 2026). All Apache-2.0 in HF metadata; Kokoro, Qwen3-TTS and CosyVoice code repos are Apache-2.0 too. | [Kokoro](https://huggingface.co/hexgrad/Kokoro-82M), [Qwen3-TTS](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice), [CosyVoice 3](https://huggingface.co/FunAudioLLM/Fun-CosyVoice3-0.5B-2512), [Maya 2](https://huggingface.co/maya-research/maya2-native) |
| 35 | Ming-3.0 (MIT) | Confirmed; exact repo id added | `inclusionAI/Ming-3.0-tts-0.5B` (and `-tiny`), created 22 Sep 2026, MIT (card and LICENSE file). Dense Qwen2.5-0.5B backbone, 44.1 kHz, 7 languages plus Sichuanese and Cantonese, zero-shot cloning. No latency figure on the card. | [model card](https://huggingface.co/inclusionAI/Ming-3.0-tts-0.5B), [Ming-3.0-tts LICENSE](https://raw.githubusercontent.com/inclusionAI/Ming-3.0-tts/main/LICENSE) |
| 36 | Kyutai TTS (CC-BY) | Confirmed | `kyutai/tts-1.6b-en_fr` (30 Jun 2025) CC-BY-4.0; `kyutai/pocket-tts` (29 Dec 2025) CC-BY-4.0, gated with automatic approval. | [tts-1.6b](https://huggingface.co/kyutai/tts-1.6b-en_fr), [pocket-tts](https://huggingface.co/kyutai/pocket-tts) |
| 37 | "Best-sounding open weights (Fish Drama 3, Breeze TTS 2, OmniVoice, F5-TTS, XTTS-v2) are non-commercial or revenue-capped" | Confirmed for all five | Drama 3: Fish Audio Community License 1.0 (13 Oct 2026). Breeze TTS 2: "model weights, derivative models, and self-hosted outputs are for research and non-commercial use only". OmniVoice: code Apache-2.0, "pre-trained model is licensed under the CC-BY-NC"; its audio tokenizer carries the Boson Higgs Audio 2 Community License. F5-TTS: CC-BY-NC-4.0. XTTS-v2: Coqui Public Model License. | [Drama 3 LICENSE](https://huggingface.co/fishaudio/drama-3/blob/main/LICENSE), [Breeze TTS 2](https://huggingface.co/BreezeBlue/Breeze-TTS-2), [OmniVoice](https://huggingface.co/k2-fsa/OmniVoice), [F5-TTS](https://huggingface.co/SWivid/F5-TTS), [XTTS-v2](https://huggingface.co/coqui/XTTS-v2) |
| 38 | Fish Drama 3 "forbids hosted TTS services at any revenue" | Confirmed | Section III(c): "regardless of Your purpose or Annual Revenue, no license is granted under this Agreement to offer a Hosted Service". Free commercial use only when annual revenue is "less than USD 500,000". "Hosted Service" covers an API, SDK, model-hosting service, "or a website, application, or feature whose primary purpose is text-to-speech, voiceover, voice generation, or voice cloning". Whether a voice-agent platform falls inside that definition is a legal question. | [Drama 3 LICENSE](https://huggingface.co/fishaudio/drama-3/blob/main/LICENSE) |
| 39 | RNNoise "BSD" | Confirmed; made exact | **BSD-3-Clause** (the file has the "Neither the name of the Xiph.Org Foundation…" clause). | [rnnoise COPYING](https://raw.githubusercontent.com/xiph/rnnoise/main/COPYING) |
| 40 | DeepFilterNet 3 "(unmaintained)" | Licence verified; maintenance could not be verified | Dual **MIT or Apache-2.0**, at the user's option. Commit activity not readable. | [DeepFilterNet LICENSE](https://raw.githubusercontent.com/Rikorose/DeepFilterNet/main/LICENSE) |
| 41 | RAG: pgvector or Qdrant, "Not verified in the notes" | Corrected (now verified) | pgvector: **PostgreSQL License** (permissive, BSD-style). Qdrant: **Apache-2.0**. mem0: **Apache-2.0**. | [pgvector LICENSE](https://raw.githubusercontent.com/pgvector/pgvector/master/LICENSE), [qdrant LICENSE](https://raw.githubusercontent.com/qdrant/qdrant/master/LICENSE), [mem0 LICENSE](https://raw.githubusercontent.com/mem0ai/mem0/main/LICENSE) |
| 42 | Tools/workflows: Pipecat Flows BSD-2 | Confirmed | BSD 2-Clause. Latest `pipecat-ai-flows` on PyPI is 1.4.0 (5 Jul 2026). | [pipecat-flows LICENSE](https://raw.githubusercontent.com/pipecat-ai/pipecat-flows/main/LICENSE), [PyPI](https://pypi.org/project/pipecat-ai-flows/) |
| 43 | Guardrails/PII: NeMo Guardrails, llama-guard, Presidio, "Not verified in the notes" | Corrected (two verified, one partly) | NeMo Guardrails: **Apache-2.0** (latest 0.25.0, 19 Nov 2026). Presidio: **MIT**. Llama Guard 4 (`meta-llama/Llama-Guard-4-12B`, 23 Apr 2025): HF metadata says licence `llama4`, access is gated with manual approval, and **the licence text could not be read** from this account. It is not an OSI licence; get it reviewed before use. `openai/gpt-oss-safeguard-20b` and `-120b` exist as ungated alternatives; their licence was not read. | [NeMo Guardrails LICENSE](https://raw.githubusercontent.com/NVIDIA/NeMo-Guardrails/main/LICENSE.md), [presidio LICENSE](https://raw.githubusercontent.com/microsoft/presidio/main/LICENSE), [Llama Guard 4](https://huggingface.co/meta-llama/Llama-Guard-4-12B) |
| 44 | Observability: "Langfuse MIT (core)" | Confirmed | MIT for everything outside the `ee/` directories, which use a separate enterprise licence. Copyright holder is now "ClickHouse, Inc." SigNoz has the same MIT-plus-`ee/` split; Jaeger is Apache-2.0. | [langfuse LICENSE](https://raw.githubusercontent.com/langfuse/langfuse/main/LICENSE), [signoz LICENSE](https://raw.githubusercontent.com/SigNoz/signoz/main/LICENSE), [jaeger LICENSE](https://raw.githubusercontent.com/jaegertracing/jaeger/main/LICENSE) |
| 45 | Testing: EVA-Bench (MIT), voicetest (Apache-2.0) | Confirmed | `ServiceNow/eva` MIT (copyright ServiceNow 2026); `voicetestdev/voicetest` Apache-2.0. | [eva LICENSE](https://raw.githubusercontent.com/ServiceNow/eva/main/LICENSE), [voicetest LICENSE](https://raw.githubusercontent.com/voicetestdev/voicetest/main/LICENSE) |
| 46 | Scaling: KEDA/Karpenter, Ray Serve, KServe, BentoML, "Not verified in the notes" | Corrected (now verified) | All five are **Apache-2.0**. | [keda](https://raw.githubusercontent.com/kedacore/keda/main/LICENSE), [karpenter](https://raw.githubusercontent.com/kubernetes-sigs/karpenter/main/LICENSE), [ray](https://raw.githubusercontent.com/ray-project/ray/master/LICENSE), [kserve](https://raw.githubusercontent.com/kserve/kserve/master/LICENSE), [BentoML](https://raw.githubusercontent.com/bentoml/BentoML/main/LICENSE) |
| 47 | Chatterbox "retired by Resemble AI in August 2026" (old notes) | Confirmed | Repo README: "As of August 2026, Chatterbox is retired research and is no longer maintained… The code stays public as an archive under the MIT license, with no support, updates, or paid tier." Weights remain on Hugging Face under MIT (`ResembleAI/chatterbox`, last modified 10 Jun 2026; Flash 6 Jul; Nano 21 Jul). Every output still carries the PerTh watermark. | [chatterbox README](https://github.com/resemble-ai/chatterbox), [HF card](https://huggingface.co/ResembleAI/chatterbox) |

### 1b. Named model versions

| Name used in the section or notes | Exists as described? | Exact Hugging Face repo id | Date | Source |
|---|---|---|---|---|
| Nemotron Speech Streaming 0.6B | Yes (English only) | `nvidia/nemotron-speech-streaming-en-0.6b` | repo 17 Dec 2025; current checkpoint 13 Mar 2026 | [card](https://huggingface.co/nvidia/nemotron-speech-streaming-en-0.6b) |
| Nemotron 3.5 ASR Streaming 0.6B | Yes (40 language-locales) | `nvidia/nemotron-3.5-asr-streaming-0.6b` | repo 15 May 2026; card release date 4 Jun 2026 | [card](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b) |
| Gemma 4 31B | Yes | `google/gemma-4-31B-it` | repo 11 Mar 2026 | [card](https://huggingface.co/google/gemma-4-31B-it) |
| Qwen3.8 27B | Yes | `Qwen/Qwen3.8-27B` (FP8: `Qwen/Qwen3.8-27B-FP8`) | 5 Aug 2026 | [card](https://huggingface.co/Qwen/Qwen3.8-27B) |
| GLM-5.2 | Yes | `zai-org/GLM-5.2` | 16 Jun 2026 | [card](https://huggingface.co/zai-org/GLM-5.2) |
| Ming-3.0-tts | Yes | `inclusionAI/Ming-3.0-tts-0.5B`, `inclusionAI/Ming-3.0-tts-tiny` | 22 Sep 2026 (Artificial Analysis lists "Oct 2026") | [card](https://huggingface.co/inclusionAI/Ming-3.0-tts-0.5B) |
| Qwen3-TTS | Yes | `Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice`, `Qwen/Qwen3-TTS-12Hz-0.6B-Base` | 21 Jan 2026 | [card](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice) |
| Smart Turn v3.2 | Yes | `pipecat-ai/smart-turn-v3` (card title "Smart Turn v3.x") | data set v3.2 created 7 Jan 2026; exact v3.2 release date not confirmed | [repo](https://github.com/pipecat-ai/smart-turn), [HF](https://huggingface.co/pipecat-ai/smart-turn-v3) |
| Silero VAD v6 | Yes; latest is 6.3 | PyPI `silero-vad` (GitHub `snakers4/silero-vad`) | 6.3 on 23 Nov 2026 | [PyPI](https://pypi.org/project/silero-vad/) |
| Voxtral Mini 4B Realtime | Yes | `mistralai/Voxtral-Mini-4B-Realtime-2602` | 21 Jan 2026 | [card](https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602) |
| Granite Speech 5.0 | Yes | `ibm-granite/granite-speech-5.0-2b`, `…-470m-turboctc` | 7 Oct 2026; 4 Aug 2026 | [card](https://huggingface.co/ibm-granite/granite-speech-5.0-2b) |
| CosyVoice 3 | Yes | `FunAudioLLM/Fun-CosyVoice3-0.5B-2512` | 11 Dec 2025 | [card](https://huggingface.co/FunAudioLLM/Fun-CosyVoice3-0.5B-2512) |
| Maya 2 Native | Yes | `maya-research/maya2-native` | 26 Oct 2026 | [card](https://huggingface.co/maya-research/maya2-native) |
| Nemotron 3.5 Transcribe | Yes | `nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B-FP8` (also NVFP4, GGUF) | 12 Oct 2026 | [card](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B-FP8) |

No name in the section is wrong. The only naming hazard is that Pipecat's benchmark labels the English model "Nemotron 3.0 ASR (en)", which is not a name used on Hugging Face.

### 1c. Headline performance claims

| Claim in the section | Status | What the primary source says | Source |
|---|---|---|---|
| Nemotron ASR: 221 ms median time-to-final | Confirmed, with a caveat the section omits | 221 ms median, 238 ms P95, 252 ms P99. The page states: "The two NVIDIA Nemotron rows were run self-hosted, so their TTFS carries no public-network round trip and does not compare directly with the hosted services." Benchmark dated 26 Aug 2026; 24 models; 1,000 clips; clock runs from the VAD stop signal. | [Pipecat STT benchmark](https://www.pipecat.ai/benchmarks/speech-to-text) |
| Nemotron semantic WER 1.95% "against 1.22% to 1.62%" | Confirmed | 1.95% pooled (1.90% mean). Deepgram nova-3-general 247 ms / 1.62%; Soniox stt-rt-v4 249 ms / 1.29%; AssemblyAI universal-3-5-pro 282 ms / 1.22%. Two better rows the section does not mention: AssemblyAI universal-3-6-pro 307 ms / 0.96% and Meta muse-voice-transcribe-1.0 392 ms / 0.83%. Nemotron 3.5 multilingual: 236 ms / 4.58%. Voxtral realtime (hosted): 525 ms / 4.97%. | [Pipecat STT benchmark](https://www.pipecat.ai/benchmarks/speech-to-text) |
| "beat Deepgram nova-3 and AssemblyAI on time-to-final" | Corrected (wording) | True on the raw numbers, but not a like-for-like comparison because of the self-hosted caveat above. The 26 ms gap to Deepgram is smaller than a typical public-network round trip. | [Pipecat STT benchmark](https://www.pipecat.ai/benchmarks/speech-to-text) |
| Gemma 4 31B and Qwen3.8 27B "pass about 96% to 98% of turns" | Corrected | On the current primary board: **Gemma 4 31B 96.4%** (thinking off, Baseten); **Qwen3.8 27B 96.0%** (FP8, Baseten) and **95.1%** (NVFP4, local RTX 5090). The 98.2% figure came from a secondary source and is not on the board. Use "about 95% to 96%". | [aiewf-eval README](https://github.com/kwindla/aiewf-eval) |
| "level with Claude Haiku 4.5 at 98.0%" | Corrected | No Haiku 4.5 row is on the current board. **Claude Haiku 5.5 scores 97.2%** (low reasoning, 651 ms) and 94.7% (thinking off, 556 ms). The open models are 1 to 2 points below Haiku 5.5 with reasoning, and level with or above it with thinking off. | [aiewf-eval README](https://github.com/kwindla/aiewf-eval) |
| Qwen3.8 27B: 101 ms median TTFT on a local RTX 5090 against 649 ms hosted | Confirmed | NVFP4 on local RTX 5090: 101 ms P50, 318 ms P95, 592 ms max. FP8 on Baseten: 649 ms P50, 801 ms P95. The board's latency column is labelled "TTFAT". | [aiewf-eval README](https://github.com/kwindla/aiewf-eval) |
| Old notes: GLM-5.2 "99.7% (900 turns, Aug 2026)", "highest overall among open weights" | Corrected | Current board: **GLM-5.2 95.8%**, 938 ms P50, 2,215 ms P95. The board was re-judged on 17–19 Oct 2026 with Opus 5.5 and now reports accuracy "conditional on completion", so "these results differ from earlier attempt-based, fixed-900-turn studies". GLM-5.2 is now below Gemma 4 31B and Qwen3.8 27B and slower. GLM-5.3 scores 97.7% but at 2,376 ms. | [aiewf-eval README](https://github.com/kwindla/aiewf-eval) |
| Gemma 4 31B hosted TTFT (old notes: 489–497 ms) | Confirmed | 497 ms P50, 629 ms P95. Note a 33 s maximum on this row. | [aiewf-eval README](https://github.com/kwindla/aiewf-eval) |
| "one vLLM test showed 2.1 s median TTFT at 50 concurrent requests on an H100" | Confirmed; context added | Winder.ai, 26 Sep 2026: Qwen3.8-27B at 8 bits on one H100. vLLM **0.30.0**: 76 / 589 / 1,610 tokens/s at 1 / 10 / 50 concurrent, **2.1 s** median wait for first token at 50. SGLang 0.5.20: 81 / 627 / 1,725 tokens/s, **1.5 s**. SGLang on defaults capped itself at 20 running requests and gave 10 s. llama.cpp: 8.2 s. TensorRT-LLM 1.2.1 could not load the model. The author's workload was serving coding agents, not a voice prompt; prompt lengths were not captured here. | [Winder.ai](https://winder.ai/vllm-vs-ollama-vs-sglang-llm-inference-comparison/) |
| Ming-3.0-tts "about 1187 Elo" | Corrected | **1174 ±12** on 22 Dec 2026 (rank 31 of 113); 1175 on 9 Dec. It has only 3 arena voices. | [Artificial Analysis TTS leaderboard](https://artificialanalysis.ai/text-to-speech/leaderboard) |
| "1339 for Eleven v4" | Corrected | **1341 ±13** on 22 Dec 2026, and Eleven v4 is **no longer first**. Rank 1 is Alibaba Qwen-Audio-3.1-TTS-Plus (1359 ±17); rank 2 Eleven v4 Turbo (1346); rank 3 Mistral Voxtral 3.1 TTS (1344, released Dec 2026); rank 4 Eleven v4. The top four overlap within their intervals. | [Artificial Analysis TTS leaderboard](https://artificialanalysis.ai/text-to-speech/leaderboard) |
| Fish Audio Drama 3 "1275", best open-weight model | Confirmed; number updated | **1279 ±14**, rank 12 (was rank 7 on 7 Nov). Still "the highest-ranked open weights model". Top five open weights on 22 Dec: Drama 3 (1279), Drama 3 Preview (1241), Breeze TTS 2 (1232), Ming-3.0-tts (1174), Phonon 31M English (1105). 20 of 113 models are open weights. | [Artificial Analysis TTS leaderboard](https://artificialanalysis.ai/text-to-speech/leaderboard) |
| Kokoro "~1064" (old notes) | Corrected | **1060 ±10** on 22 Dec (rank 75 of 113); 1058 on 9 Dec. Magpie Multilingual 357M: 1060. Chatterbox: 1021. | [Artificial Analysis TTS leaderboard](https://artificialanalysis.ai/text-to-speech/leaderboard) |
| Open ASR Leaderboard: Qwen3-ASR 1.7B "5.40%" vs "6.14%" conflict | Resolved | Live board: **Qwen3-ASR-1.7B 6.15%** average WER, rank 40 of 91 rows. The 6.14% figure matched the current methodology; 5.40% was the older test-set mix. The English average now spans **nine sets** (seven public, two private): AMI-Cleaned, Earnings22-Cleaned-AA-chunked, Gigaspeech-Cleaned, SPGISpeech, URGENT24, Voice Arena Monsoon (Indian-accent English), Voxpopuli-AA-Cleaned, Private (scripted), Private (conversational). The old notes say eleven sets; the board shows nine. | [Open ASR Leaderboard](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard) |

Open ASR Leaderboard standings for the models the section names (live board, version entry 23 Dec 2026; average WER over the nine English sets, lower is better; RTFx is the throughput factor):

| Model | Avg WER | Rank of 91 | RTFx | Licence |
|---|---|---|---|---|
| CohereLabs/cohere-transcribe-2.0 (new, 4 Dec) | 4.97 | 7 | 8,718 | Apache-2.0 |
| CohereLabs/cohere-transcribe-2.0-nano (new) | 5.77 | 25 | 20,472 | Apache-2.0 |
| nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B | 6.13 | 39 | 473 | OpenMDW-1.1 |
| Qwen/Qwen3-ASR-1.7B-hf | 6.15 | 40 | 836 | Apache-2.0 |
| ibm-granite/granite-speech-5.0-2b | 6.68 | 47 | 548 | Apache-2.0 |
| nvidia/parakeet-tdt-0.6b-v3 | 7.04 (6.95 with fast-gpu-asr) | 60 (56) | 6,322 (14,320) | CC-BY-4.0 |
| Qwen/Qwen3-ASR-0.6B-hf | 7.07 | 63 | 750 | Apache-2.0 |
| ibm-granite/granite-speech-5.0-470m-turboctc | 7.41 | 68 | 21,435 | Apache-2.0 |
| nvidia/nemotron-speech-streaming-en-0.6b | 7.47 | 71 | 1,116 | NVIDIA Open Model License |
| openai/whisper-large-v3 | 8.24 | 76 | 471 | Apache-2.0 (HF metadata) |
| openai/whisper-large-v3-turbo | 8.75 | 81 | 809 | MIT |
| mistralai/Voxtral-Mini-4B-Realtime-2602 | 9.72 | 88 | 103 | Apache-2.0 |
| nvidia/nemotron-3.5-asr-streaming-0.6b | 11.09 | 89 | 1,353 | OpenMDW-1.1 |

Source: [Open ASR Leaderboard](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard). The board does not state which streaming chunk size the two Nemotron streaming rows used.

## 2. Complete verified licence table

Commercial-use column: **Yes** = no field-of-use or revenue restriction found; **Yes, with conditions** = allowed but with obligations beyond attribution; **Restricted** = some commercial uses barred; **No** = non-commercial only.

### 2a. Frameworks, transport, telephony, serving, infrastructure

| Component | Licence (primary source) | Commercial use | Obligations and traps | Source |
|---|---|---|---|---|
| Pipecat | BSD-2-Clause | Yes | Keep copyright notice. Latest PyPI 1.19.0 (18 Dec 2026). | [LICENSE](https://raw.githubusercontent.com/pipecat-ai/pipecat/main/LICENSE) |
| Pipecat Flows | BSD-2-Clause | Yes | — | [LICENSE](https://raw.githubusercontent.com/pipecat-ai/pipecat-flows/main/LICENSE) |
| LiveKit Agents | Apache-2.0 | Yes | Bundled turn-detector models are under a different licence (below). Latest 1.9.7 (22 Dec 2026); 2.0.0b3 on 19 Dec. | [LICENSE](https://raw.githubusercontent.com/livekit/agents/main/LICENSE) |
| LiveKit server | Apache-2.0 | Yes | — | [LICENSE](https://raw.githubusercontent.com/livekit/livekit/master/LICENSE) |
| LiveKit SIP | Apache-2.0 | Yes | — | [LICENSE.txt](https://raw.githubusercontent.com/livekit/sip/main/LICENSE.txt) |
| LiveKit Egress | Apache-2.0 | Yes | — | [LICENSE](https://raw.githubusercontent.com/livekit/egress/main/LICENSE) |
| TEN Framework | Apache-2.0 with additional conditions | Restricted | No hosting on end-user devices; no deployment that "competes with Agora's offerings" or lets others do so; only for your own applications and direct end users; derivatives stay under the same terms. | [LICENSE](https://raw.githubusercontent.com/TEN-framework/ten-framework/main/LICENSE) |
| Vocode | MIT | Yes | Maintenance status not verified. | [LICENSE](https://raw.githubusercontent.com/vocodedev/vocode-core/main/LICENSE) |
| mediasoup | ISC | Yes | — | [LICENSE](https://raw.githubusercontent.com/versatica/mediasoup/master/LICENSE) |
| Janus | GPL-3.0 | Yes, copyleft | Distributing modified binaries triggers source disclosure. | [COPYING](https://raw.githubusercontent.com/meetecho/janus-gateway/master/COPYING) |
| Pion WebRTC | MIT | Yes | — | [LICENSE](https://raw.githubusercontent.com/pion/webrtc/main/LICENSE) |
| jambonz | MIT licence files in component repos; self-hosting needs a paid licence key | Yes, paid | $7/session or $2,000/month unlimited; key tied to a domain. | [self-hosting](https://jambonz.org/self-hosting), [LICENSE](https://raw.githubusercontent.com/jambonz/jambonz-feature-server/main/LICENSE) |
| Asterisk | GPL-2.0 (commercial licences from Sangoma) | Yes, copyleft | GPL applies to loadable modules. | [LICENSE](https://raw.githubusercontent.com/asterisk/asterisk/master/LICENSE) |
| FreeSWITCH | MPL-1.1 (core) | Yes, file-level copyleft | Bundled libraries carry other licences. | [LICENSE](https://raw.githubusercontent.com/signalwire/freeswitch/master/LICENSE) |
| Kamailio | GPL (v2 text) | Yes, copyleft | "GPL mandates all plug-ins… use a GPL compatible free software license." | [COPYING](https://raw.githubusercontent.com/kamailio/kamailio/master/COPYING) |
| vLLM | Apache-2.0 | Yes | 0.35.0 (8 Dec 2026). | [LICENSE](https://raw.githubusercontent.com/vllm-project/vllm/main/LICENSE) |
| SGLang | Apache-2.0 | Yes | 1.0.1 (19 Dec 2026). | [LICENSE](https://raw.githubusercontent.com/sgl-project/sglang/main/LICENSE) |
| TensorRT-LLM | Apache-2.0 plus NVIDIA Software License Agreement for seven kernel directories | Yes, with conditions | Proprietary binary kernels; NVIDIA hardware only. 1.3.0 stable (20 Nov 2026). | [LICENSE](https://raw.githubusercontent.com/NVIDIA/TensorRT-LLM/main/LICENSE) |
| llama.cpp | MIT | Yes | — | [LICENSE](https://raw.githubusercontent.com/ggml-org/llama.cpp/master/LICENSE) |
| Ollama | MIT | Yes | Single request slot for the Qwen3.5 family per Winder.ai. | [LICENSE](https://raw.githubusercontent.com/ollama/ollama/main/LICENSE) |
| TGI | Apache-2.0 | Yes | Archive status not verified. | [LICENSE](https://raw.githubusercontent.com/huggingface/text-generation-inference/main/LICENSE) |
| NVIDIA NeMo (ASR/TTS toolkit) | Apache-2.0 | Yes | Model weights are licensed separately. | [LICENSE](https://raw.githubusercontent.com/NVIDIA/NeMo/main/LICENSE) |
| pgvector | PostgreSQL License | Yes | — | [LICENSE](https://raw.githubusercontent.com/pgvector/pgvector/master/LICENSE) |
| Qdrant | Apache-2.0 | Yes | — | [LICENSE](https://raw.githubusercontent.com/qdrant/qdrant/master/LICENSE) |
| mem0 | Apache-2.0 | Yes | — | [LICENSE](https://raw.githubusercontent.com/mem0ai/mem0/main/LICENSE) |
| NeMo Guardrails | Apache-2.0 | Yes | — | [LICENSE.md](https://raw.githubusercontent.com/NVIDIA/NeMo-Guardrails/main/LICENSE.md) |
| Presidio | MIT | Yes | — | [LICENSE](https://raw.githubusercontent.com/microsoft/presidio/main/LICENSE) |
| Langfuse | MIT outside `ee/` directories | Yes (core) | Enterprise directories under a separate licence. | [LICENSE](https://raw.githubusercontent.com/langfuse/langfuse/main/LICENSE) |
| SigNoz | MIT outside `ee/` and `cmd/enterprise/` | Yes (core) | Same split. | [LICENSE](https://raw.githubusercontent.com/SigNoz/signoz/main/LICENSE) |
| Jaeger | Apache-2.0 | Yes | — | [LICENSE](https://raw.githubusercontent.com/jaegertracing/jaeger/main/LICENSE) |
| KEDA, Karpenter, Ray, KServe, BentoML | Apache-2.0 (all five) | Yes | — | [keda](https://raw.githubusercontent.com/kedacore/keda/main/LICENSE), [karpenter](https://raw.githubusercontent.com/kubernetes-sigs/karpenter/main/LICENSE), [ray](https://raw.githubusercontent.com/ray-project/ray/master/LICENSE), [kserve](https://raw.githubusercontent.com/kserve/kserve/master/LICENSE), [BentoML](https://raw.githubusercontent.com/bentoml/BentoML/main/LICENSE) |
| EVA-Bench | MIT | Yes | — | [LICENSE](https://raw.githubusercontent.com/ServiceNow/eva/main/LICENSE) |
| voicetest | Apache-2.0 | Yes | — | [LICENSE](https://raw.githubusercontent.com/voicetestdev/voicetest/main/LICENSE) |

### 2b. Models

| Model | HF repo id | Licence | Commercial use | Obligations and traps | Source |
|---|---|---|---|---|---|
| Silero VAD | (GitHub `snakers4/silero-vad`) | MIT | Yes | — | [LICENSE](https://raw.githubusercontent.com/snakers4/silero-vad/master/LICENSE) |
| WebRTC VAD (py-webrtcvad wrapper) | — | MIT (wrapper) | Yes | Underlying WebRTC code licence not read. | [LICENSE](https://raw.githubusercontent.com/wiseman/py-webrtcvad/master/LICENSE) |
| TEN VAD | `TEN-framework/ten-vad` | Apache-2.0 with additional conditions | Restricted | Agora non-compete; own applications only. | [LICENSE](https://huggingface.co/TEN-framework/ten-vad/blob/main/LICENSE) |
| TEN Turn Detection | `TEN-framework/TEN_Turn_Detection` | Apache-2.0 (HF metadata) | Not confirmed | Plain Apache in metadata; no LICENSE file checked for added conditions. | [card](https://huggingface.co/TEN-framework/TEN_Turn_Detection) |
| Smart Turn v3.2 | `pipecat-ai/smart-turn-v3` | BSD-2-Clause (weights, code); CC-BY-4.0 (data) | Yes | Attribution for the data set. | [card](https://huggingface.co/pipecat-ai/smart-turn-v3), [dataset](https://huggingface.co/datasets/pipecat-ai/smart-turn-data-v3.2-train) |
| LiveKit turn detector (text, v1-mini) | `livekit/turn-detector` | LiveKit Model License | Restricted | Only with LiveKit Agents; no standalone use; no use to develop other models. | [LICENSE](https://huggingface.co/livekit/turn-detector/blob/main/LICENSE) |
| Nemotron Speech Streaming EN | `nvidia/nemotron-speech-streaming-en-0.6b` | NVIDIA Open Model License | Yes, with conditions | See 2c. | [card](https://huggingface.co/nvidia/nemotron-speech-streaming-en-0.6b) |
| Nemotron 3.5 ASR Streaming | `nvidia/nemotron-3.5-asr-streaming-0.6b` | OpenMDW-1.1 | Yes | See 2c. Card: "ready for commercial use". | [card](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b) |
| Nemotron 3.5 Transcribe | `nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B-FP8` | OpenMDW-1.1 | Yes | Ships third-party notices (Qwen3-ASR, vLLM). | [card](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B-FP8) |
| Parakeet TDT v3 | `nvidia/parakeet-tdt-0.6b-v3` | CC-BY-4.0 | Yes | Attribution. | [card](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) |
| Parakeet Unified EN | `nvidia/parakeet-unified-en-0.6b` | NVIDIA Open Model License | Yes, with conditions | Created 7 Apr 2026. | [card](https://huggingface.co/nvidia/parakeet-unified-en-0.6b) |
| Voxtral Mini 4B Realtime | `mistralai/Voxtral-Mini-4B-Realtime-2602` | Apache-2.0 | Yes | — | [card](https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602) |
| Kyutai STT | `kyutai/stt-1b-en_fr`, `kyutai/stt-2.6b-en` | CC-BY-4.0 | Yes | Attribution. | [card](https://huggingface.co/kyutai/stt-1b-en_fr) |
| Moonshine v2 (streaming) | `moonshine-ai/moonshine-streaming-medium` | MIT | Yes | Legacy non-English, non-streaming models are non-commercial. | [LICENSE](https://raw.githubusercontent.com/moonshine-ai/moonshine/main/LICENSE) |
| Qwen3-ASR | `Qwen/Qwen3-ASR-1.7B`, `-0.6B` | Apache-2.0 | Yes | — | [card](https://huggingface.co/Qwen/Qwen3-ASR-1.7B) |
| Granite Speech 5.0 | `ibm-granite/granite-speech-5.0-2b` | Apache-2.0 | Yes | `-nc` variant not checked. | [card](https://huggingface.co/ibm-granite/granite-speech-5.0-2b) |
| Cohere Transcribe 2.0 | `CohereLabs/cohere-transcribe-2.0`, `-nano` | Apache-2.0 | Yes | Created 4 Dec 2026. | [card](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) |
| Whisper large-v3-turbo | `openai/whisper-large-v3-turbo` | MIT | Yes | — | [card](https://huggingface.co/openai/whisper-large-v3-turbo) |
| Gemma 4 31B | `google/gemma-4-31B-it` | Apache-2.0 | Yes | Not gated. | [card](https://huggingface.co/google/gemma-4-31B-it) |
| Qwen3.8 27B | `Qwen/Qwen3.8-27B` | Apache-2.0 | Yes | Sibling Flash-Next and 2.4T models are not Apache. | [card](https://huggingface.co/Qwen/Qwen3.8-27B) |
| Qwen4 35B-A3B | `Qwen/Qwen4-35B-A3B` | Apache-2.0 | Yes | Created 3 Dec 2026; no voice benchmark. | [card](https://huggingface.co/Qwen/Qwen4-35B-A3B) |
| GLM-5.2 | `zai-org/GLM-5.2` | MIT | Yes | — | [LICENSE](https://huggingface.co/zai-org/GLM-5.2/blob/main/LICENSE) |
| GLM-5.3 | `zai-org/GLM-5.3` | "GLM-5.3 License" (custom, MIT-style) | Yes, with conditions | A licensee that "operates a Model as a Service business" with aggregate revenue above **US$10 billion** over 12 months "must pass Z.AI's security review" before commercial use. End-user products with embedded model features are excluded from the definition. | [LICENSE](https://huggingface.co/zai-org/GLM-5.3/blob/main/LICENSE) |
| GLM-5.4 | `zai-org/GLM-5.4` | "GLM-5.4 License" (custom) | Yes, with conditions | Same clause with the threshold lowered to **US$1 billion**. | [LICENSE](https://huggingface.co/zai-org/GLM-5.4/blob/main/LICENSE) |
| gpt-oss-120b | `openai/gpt-oss-120b` | Apache-2.0 | Yes | — | [card](https://huggingface.co/openai/gpt-oss-120b) |
| Llama Guard 4 | `meta-llama/Llama-Guard-4-12B` | `llama4` (Llama 4 Community License), gated | Not confirmed | Text not readable from this account. | [card](https://huggingface.co/meta-llama/Llama-Guard-4-12B) |
| Kokoro-82M | `hexgrad/Kokoro-82M` | Apache-2.0 | Yes | — | [card](https://huggingface.co/hexgrad/Kokoro-82M) |
| Qwen3-TTS | `Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice` | Apache-2.0 | Yes | — | [card](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice) |
| CosyVoice 3 | `FunAudioLLM/Fun-CosyVoice3-0.5B-2512` | Apache-2.0 | Yes | — | [card](https://huggingface.co/FunAudioLLM/Fun-CosyVoice3-0.5B-2512) |
| Ming-3.0-tts | `inclusionAI/Ming-3.0-tts-0.5B` | MIT | Yes | — | [card](https://huggingface.co/inclusionAI/Ming-3.0-tts-0.5B) |
| Maya 2 Native | `maya-research/maya2-native` | Apache-2.0 | Yes | — | [card](https://huggingface.co/maya-research/maya2-native) |
| ZONOS3-Mini | `Zyphra/ZONOS3-Mini` | Apache-2.0 | Yes | Created 9 Nov 2026. | [card](https://huggingface.co/Zyphra/ZONOS3-Mini) |
| VoxCPM2 | `openbmb/VoxCPM2` | Apache-2.0 (HF metadata) | Yes | — | [card](https://huggingface.co/openbmb/VoxCPM2) |
| MOSS-TTS-Realtime | `OpenMOSS-Team/MOSS-TTS-Realtime` | Apache-2.0 (HF metadata) | Yes | — | [card](https://huggingface.co/OpenMOSS-Team/MOSS-TTS-Realtime) |
| Phonon 31M English | `gradium/phonon-31m-en` | Apache-2.0 | Yes | The other Phonon sizes (40M, 13.3M, 6.8M, 4.5M) are **CC-BY-NC-4.0**. | [card](https://huggingface.co/gradium/phonon-31m-en) |
| Kyutai TTS / Pocket TTS | `kyutai/tts-1.6b-en_fr`, `kyutai/pocket-tts` | CC-BY-4.0 | Yes | Attribution. | [card](https://huggingface.co/kyutai/tts-1.6b-en_fr) |
| Magpie TTS Multilingual | `nvidia/magpie_tts_multilingual_357m` | NVIDIA Open Model License | Yes, with conditions | See 2c. | [card](https://huggingface.co/nvidia/magpie_tts_multilingual_357m) |
| Chatterbox family | `ResembleAI/chatterbox`, `-turbo`, `-flash`, `-nano` | MIT | Yes | Retired Aug 2026; no maintenance; watermark on output. | [README](https://github.com/resemble-ai/chatterbox) |
| Sesame CSM-1B | `sesame/csm-1b` | Apache-2.0 (HF metadata), gated auto | Yes | — | [card](https://huggingface.co/sesame/csm-1b) |
| Gepard 1.0 | `nineninesix/gepard-1.0` | Apache-2.0; codec under NVIDIA Open Model License | Yes, with conditions | Covered by the Gepard reviewer. | [card](https://huggingface.co/nineninesix/gepard-1.0) |
| Fish Audio Drama 3 | `fishaudio/drama-3` | Fish Audio Community License 1.0 | Restricted | Under US$500k revenue only; no hosted service at any revenue. | [LICENSE](https://huggingface.co/fishaudio/drama-3/blob/main/LICENSE) |
| Fish S2 Pro | `fishaudio/s2-pro` | Fish Audio Research License | No (per licence name; text not read) | — | [card](https://huggingface.co/fishaudio/s2-pro) |
| Breeze TTS 2 | `BreezeBlue/Breeze-TTS-2` | BreezeBlue research and non-commercial licence | No | Outputs are also non-commercial. | [card](https://huggingface.co/BreezeBlue/Breeze-TTS-2) |
| OmniVoice | `k2-fsa/OmniVoice` | CC-BY-NC (weights); Apache-2.0 (code) | No | — | [card](https://huggingface.co/k2-fsa/OmniVoice) |
| Voxtral 4B TTS (Mar 2026) | `mistralai/Voxtral-4B-TTS-2603` | CC-BY-NC-4.0 | No | — | [card](https://huggingface.co/mistralai/Voxtral-4B-TTS-2603) |
| F5-TTS | `SWivid/F5-TTS` | CC-BY-NC-4.0 | No | — | [card](https://huggingface.co/SWivid/F5-TTS) |
| XTTS-v2 | `coqui/XTTS-v2` | Coqui Public Model License | No | — | [card](https://huggingface.co/coqui/XTTS-v2) |
| RNNoise | (GitHub `xiph/rnnoise`) | BSD-3-Clause | Yes | — | [COPYING](https://raw.githubusercontent.com/xiph/rnnoise/main/COPYING) |
| DeepFilterNet | (GitHub `Rikorose/DeepFilterNet`) | MIT or Apache-2.0 | Yes | — | [LICENSE](https://raw.githubusercontent.com/Rikorose/DeepFilterNet/main/LICENSE) |

### 2c. What the two NVIDIA-related model licences permit

**NVIDIA Open Model License** (web text, "Last Modified: October 24, 2025") — [source](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-open-model-license/)

- Commercial use: "Models are commercially usable. You are free to create and distribute Derivative Models."
- Outputs: "NVIDIA does not claim ownership to any outputs generated using the Models or Derivative Models."
- Redistribution: give recipients a copy of the agreement and include, in a "Notice" text file, the line "Licensed by NVIDIA Corporation under the NVIDIA Open Model License".
- Guardrail clause: if you "bypass, disable, reduce the efficacy of, or circumvent any technical limitation, safety guardrail… contained in the Model without a substantially similar Guardrail appropriate for your use case, your rights under this Agreement will automatically terminate."
- Litigation clause: filing a copyright or patent claim alleging the model infringes terminates the licence for that model.
- Also references NVIDIA's Trustworthy AI terms and US export rules.
- Practical reading for a speech model: running it as a service triggers no distribution obligation; shipping the weights to a customer does. The guardrail clause has little obvious bite for ASR or a codec, but it is an automatic-termination term and belongs in legal review.

**OpenMDW-1.1** (Linux Foundation) — [source](https://openmdw.ai/license/1-1/)

- Grant: "permission is hereby granted, free of charge, to deal in the Model Materials without restriction, including under all copyright, patent, database, and trade secret rights".
- Only obligation: on distribution, keep a copy of the agreement and "all copyright notices and other notices of origin".
- Outputs: "This agreement does not impose any restrictions or obligations with respect to any use, modification, or sharing of any outputs."
- Litigation clause: rights end if you sue claiming the materials infringe a patent or copyright, unless responding to a suit first brought against you.
- No guardrail clause. The user is "solely responsible for… clearing rights of other persons that may apply to the Model Materials", so it gives no assurance about training data.
- It is the more permissive of the two. NVIDIA's newer releases (Nemotron 3.5 ASR Streaming, Nemotron 3.5 Transcribe, Nemotron 3.5 LLMs, Cascade-3) use it; the older English streaming ASR, Magpie TTS, Parakeet Unified and NanoCodec remain on the NVIDIA Open Model License.

## 3. What changed since mid-November 2026

| Date | Change | Layer affected | Effect on the recommendation | Source |
|---|---|---|---|---|
| 16 Nov, 8 Dec | vLLM 0.34.0 and 0.35.0 released | LLM serving | None; keep on a current release. The Winder.ai 2.1 s figure was measured on 0.30.0, five releases ago. | [PyPI vllm](https://pypi.org/project/vllm/) |
| 20 Nov | TensorRT-LLM 1.3.0 stable (1.4.0 release candidates through 21 Dec) | LLM serving | Possibly relevant: Winder.ai found 1.2.1 could not load Qwen3.8-27B and the 1.3.0 release candidate failed compiling FP8 kernels. Whether 1.3.0 stable fixes this was not tested. | [PyPI tensorrt-llm](https://pypi.org/project/tensorrt-llm/), [Winder.ai](https://winder.ai/vllm-vs-ollama-vs-sglang-llm-inference-comparison/) |
| 22 Nov – 18 Dec | Pipecat 1.17.0, 1.18.0, 1.19.0 | Orchestration | None on licence. The report already notes the Deepgram acquisition of Daily (29 Oct 2026) and the planned independent Pipecat Foundation. | [PyPI pipecat-ai](https://pypi.org/project/pipecat-ai/), [Daily blog](https://www.daily.co/blog/deepgram-is-acquiring-daily-and-establishing-an-independent-pipecat-foundation/) |
| 23 Nov | Silero VAD 6.3 | VAD | Update the version in the table. Changelog not read. | [PyPI silero-vad](https://pypi.org/project/silero-vad/) |
| 1 Dec | SGLang 1.0.0 (1.0.1 on 19 Dec) | LLM serving | First 1.0 release. No benchmark of 1.0 found. | [PyPI sglang](https://pypi.org/project/sglang/) |
| 1 Dec | GLM-5.4 released under a custom licence | LLM | Licence tightened across versions: GLM-5.2 MIT → GLM-5.3 custom with a US$10 billion Model-as-a-Service threshold → GLM-5.4 with a US$1 billion threshold. Irrelevant to most self-hosters, but "GLM is MIT" is true only for 5.2. GLM-5.4 is not on the voice benchmark. | [GLM-5.4 LICENSE](https://huggingface.co/zai-org/GLM-5.4/blob/main/LICENSE) |
| 3 Dec | Qwen4-35B-A3B (Apache-2.0), first Qwen4 open model | LLM | **No change yet.** It is a 3B-active mixture-of-experts model, and the prior small-active models scored 82.6% to 83.4% on the voice benchmark. The card claims a new hybrid linear-plus-sparse attention architecture and more concise thinking; it has no voice-benchmark row. Worth testing, not adopting. | [Qwen4 card](https://huggingface.co/Qwen/Qwen4-35B-A3B), [aiewf-eval](https://github.com/kwindla/aiewf-eval) |
| 4 Dec | Cohere Transcribe 2.0 (2B) and 2.0 Nano (450M), Apache-2.0 | Segment ASR | **Changes the English recommendation.** 4.97% average WER on the nine-set board (4.39% on the seven public sets) against 6.15% for Qwen3-ASR 1.7B; rank 7 overall and the best commercially usable open-weight row. RTFx 8,718. Adds word timestamps and language detection. 14 languages: Arabic, German, Greek, English, Spanish, French, Italian, Japanese, Korean, Dutch, Polish, Portuguese, Vietnamese, Chinese. **No Hindi.** "No native streaming"; the card says vLLM supports "VAD-segmented streaming over WebSockets", and quotes 0.14 s for 60 s of audio on one B200 (vendor). | [model card](https://huggingface.co/CohereLabs/cohere-transcribe-2.0), [Open ASR Leaderboard](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard) |
| 2 Dec | Fish Audio S3 Pro (hosted TTS) and Transcribe Stream 2 | TTS (hosted) | Hosted only. S3 Pro entered Artificial Analysis at 1334 ±20 on the 9 Dec capture, level with Eleven v4. Raises the bar the open models are compared against. | [Voice AI Space launches](https://www.voiceaispace.com/news/launches), [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard) |
| 11 Dec | Fish Audio Realtime1-Mini open weights (35B backbone, 3B active, plus a turn detector) | Speech-to-speech | Not an alternative for a commercial platform: Fish Audio Community License 1.1, with free commercial use only below US$500k revenue and hosted services needing a separate licence. | [model card](https://huggingface.co/fishaudio/realtime1-mini-thinker) |
| 14 Dec | Gradium Phonon small variants (4.5M, 6.8M, 13.3M) | TTS | All CC-BY-NC-4.0. Only `phonon-31m-en` is Apache-2.0. | [HF gradium](https://huggingface.co/gradium/phonon-31m-en) |
| 16 Dec | Caramel-2 (1.1B, English, Apache-2.0) | TTS | Watch, do not adopt. Runs on Apple Silicon via MLX; about 0.2 s to first sound on an M3 Pro (author's figure). The card admits no side-by-side comparison, that it gets "about 1 in 10" numbers and letters wrong, and two voices only. Not on any arena. | [model card](https://huggingface.co/naklecha/caramel-2) |
| 18 Dec | Nemotron-Labs Cascade-3-30B-A3B (OpenMDW-1.1) | LLM | None. Tagged for agentic coding and tool use; no voice-benchmark row. | [model card](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B) |
| 19 Dec | LiveKit Agents 2.0.0b3 | Turn detection | The open-weights text turn detector is "slated for removal in version 2.0". After 2.0, LiveKit's turn detection depends on LiveKit Inference, which strengthens the case for Smart Turn in a self-hosted stack. | [PyPI livekit-agents](https://pypi.org/project/livekit-agents/), [LiveKit docs](https://docs.livekit.io/agents/logic/turns/turn-detector/) |
| 21 Dec | Mistral Voxtral 3.1 (three STT models, one TTS) | TTS, ASR | Voxtral 3.1 TTS entered Artificial Analysis at 1344 ±17 (rank 3). **Open-weight status could not be verified**: no Voxtral 3.1 repo appears among Mistral's newest Hugging Face models, and the March 2026 Voxtral TTS was CC-BY-NC. Treat as hosted until shown otherwise. | [Voice AI Space launches](https://www.voiceaispace.com/news/launches), [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard) |
| Nov → Dec | Artificial Analysis TTS board grew from 104 to 113 models; the top moved | TTS | The gap between the best permissive model and the top widened: Ming-3.0-tts 1174 against a 1359 leader (185 points), up from the report's 1187 against 1339 (152 points). | [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard) |
| 23 Dec | Open ASR Leaderboard added Turkish, Polish, Nepali and Korean to the multilingual tab | ASR | None for English. | [Open ASR Leaderboard](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard) |

Net effect by layer:

- **Segment ASR**: recommend Cohere Transcribe 2.0 for English and the 14 listed languages; keep Qwen3-ASR 1.7B where Hindi or its wider language list is needed.
- **Streaming ASR, LLM, turn detection, orchestration**: no change in the recommendation.
- **VAD and serving**: version numbers only.
- **TTS**: no new permissive model overtakes the existing options; the quality gap to hosted leaders grew.

The `aiewf-eval` board shows no additions after its 17–21 Oct 2026 refresh, so no model released in November or December has a voice score ([aiewf-eval README](https://github.com/kwindla/aiewf-eval)).

## 4. New findings

### 4a. TTS Arena v2 rankings (gap from the old notes)

Read from the arena's API on 25 Dec 2026. The board is a Bradley–Terry fit over blind head-to-head votes, "ranked by a conservative lower bound", English prompts; a model needs 100 votes to appear and is preliminary until 300. Rank order therefore does not follow Elo exactly. Source: [TTS Arena](https://tts-agi-tts-arena-v2.hf.space/leaderboard).

| Rank | Model | Elo ± | Votes | Flagged open |
|---|---|---|---|---|
| 1 | Aurora (stealth entry) | 1694 ±42 | 380 | No |
| 3 | MiniMax Speech 02 HD | 1584 ±21 | 2,049 | No |
| 4 | Inworld TTS 1.5 MAX | 1583 ±30 | 709 | No |
| 8 | OpenAudio S2 (Fish Audio) | 1562 ±36 | 435 | No |
| 11 | Eleven v3 | 1557 ±34 | 428 | No |
| 18 | Eleven Turbo v2.5 | 1532 ±21 | 1,936 | No |
| 19 | Eleven Flash v2.5 | 1528 ±19 | 1,951 | No |
| 25 | Chatterbox | 1489 ±20 | 2,565 | No (MIT in fact) |
| 28 | **Kokoro v1.0** | 1476 ±21 | 1,850 | Yes |
| 29 | Cartesia Sonic 2 | 1490 ±33 | 480 | No |
| 30 | Magpie Research Preview | 1479 ±29 | 583 | No |
| 32 | Magpie Multilingual | 1445 ±22 | 1,622 | No |
| 35 | Maya 1 | 1411 ±32 | 586 | No |
| 37 | Veena | 1391 ±24 | 1,212 | Yes |
| 40 | CosyVoice 2.0 | 1380 ±36 | 426 | Yes |

- 44 ranked models. Kokoro is the highest-ranked model flagged open, 52 Elo below Eleven Flash v2.5 and level with Cartesia Sonic 2 within the intervals.
- The board **does not list** Eleven v4, Qwen3-TTS, CosyVoice 3, Ming-3.0-tts, Gepard, Fish Drama 3, Breeze TTS 2, ZONOS3 or MOSS-TTS. It cannot rank the current open candidates against each other.
- The arena's "open" flag is unreliable (Chatterbox is marked not open). Do not use it as a licence filter.
- The page says a latency view is not yet available: "We're timing generations now; this filter opens once models have enough samples."

### 4b. First-audio latency and concurrency per GPU

No independent, same-hardware comparison of open TTS or ASR models at concurrency was found. What exists:

| Model | Hardware | Result | Who measured | Source |
|---|---|---|---|---|
| Magpie TTS Multilingual 357M (NIM, batch 64) | one A100 | First audio avg 48 ms at 1 stream, 80 ms at 8, 109 ms at 16, 180 ms at 32, **330 ms at 64**; throughput 233× real time at 64 | Vendor (NVIDIA) | [NIM TTS performance](https://docs.nvidia.com/nim/speech/latest/reference/performances/tts/performance.html) |
| Magpie TTS Multilingual | one H100 | First audio avg 42 ms at 1 stream, 78 ms at 8 | Vendor | [NIM TTS performance](https://docs.nvidia.com/nim/speech/latest/reference/performances/tts/performance.html) |
| Chatterbox TTS Multilingual (NIM) | one A100 | First audio avg **517 ms at 8** streams (p90 1,480 ms), 952 ms at 32, 1,457 ms at 64 | Vendor (NVIDIA, on a third-party model) | [NIM TTS performance](https://docs.nvidia.com/nim/speech/latest/reference/performances/tts/performance.html) |
| Fish Audio Drama 3 | H200 | TTFA p50 88.9 ms at 1, 108 ms at 4, 153 ms at 8, 210 ms at 16, 305 ms at 32 | Vendor (model card) | [Drama 3 card](https://huggingface.co/fishaudio/drama-3) |
| Nemotron 3.5 ASR Streaming | one H100 | 240 concurrent streams at 80 ms chunks; 2,400 at 1.12 s chunks (against 14 and 400 for Parakeet RNNT 1.1B) | Vendor (model card) | [model card](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b) |
| Self-hosted Deepgram STT (not open weights) | one A10 | "roughly 160 to 180 concurrent speech-to-text connections" at $1.44/hour | Infrastructure host (Cerebrium), 5 Aug 2026 | [Cerebrium](https://cerebrium.ai/resources/pipecat-voice-agent-gpu-deployment) |
| TTS (model not named in the passage) | one A10 | "180 concurrent conversations" at $1.20/hour; an Orpheus deployment measured about 100 ms TTFB | Infrastructure host | [Cerebrium](https://cerebrium.ai/resources/pipecat-voice-agent-gpu-deployment) |

- Magpie on a mid-range A100 holds first audio near 100 ms up to 16 streams and stays under 200 ms at 32. That is the only open-weight TTS with a published, reproducible concurrency sweep (the client tool is NVIDIA's public `riva_tts_perf_client`).
- The same tables show Chatterbox is roughly six times slower to first audio at 8 streams than Magpie on the same GPU. Combined with its retirement, this argues against Chatterbox for telephony.
- Deepgram's engineering blog (Aug 2026) makes the methodological point that single-phrase, concurrency-1 tests measure "only the vendor's best case", and that autoregressive latency grows with output length. It is a vendor source, but the caution applies to every vendor first-packet figure in the old notes (for example Qwen3-TTS at about 97 ms) ([Deepgram blog](https://deepgram.com/blog/why-tts-latency-grows-with-response-length)).

### 4c. Practitioner evidence on open cascades

- **Softcery (29 Jun 2026, updated 6 Jul)** ran a cascade "orchestrated through Pipecat over a LiveKit transport" with Nemotron 3 Nano 30B-A3B (BF16) on vLLM on one A100-80GB via Modal. Self-hosted STT returned a final transcript in about 150 ms and TTS started audio in about 200 ms, but LLM time-to-first-token was **1,500–2,500 ms median with 25–30 s outliers**, giving 2–4 s voice-to-voice against an 800 ms target, and 60–90 s cold starts. Their conclusion: "The language model is the hardest layer of the voice stack to self-host. Bring it in-house last." They put the cost crossover against a hosted API "near several dozen concurrent sessions" ([Softcery](https://softcery.com/lab/self-hosting-the-llm-for-a-voice-agent.md)).
- **Cerebrium (5 Aug 2026)** reports that moving each stage onto its own GPUs saved about 140 ms on STT (about 110 ms against 250 ms), 400 ms or more on the LLM (about 300 ms TTFT against 700 ms to 1.5 s), about 70 ms on TTS, and "another 150ms on network alone" from co-location. Their worked pipeline cost is $0.02932 per minute per call. This is a GPU host's own measurement ([Cerebrium](https://cerebrium.ai/resources/pipecat-voice-agent-gpu-deployment)).
- **Winder.ai (26 Sep 2026)** ran Qwen3.8-27B in production for coding agents on eight RTX PRO 6000 cards, "one SGLang engine per GPU, and every engine stopped at 12 running" requests until its state cache was resized. On defaults SGLang "capped itself at 20 running requests", and vLLM "refused to start on this model until its sequence limit was lowered". Hybrid-architecture models (the Qwen3.5 family and later) need explicit concurrency settings on both engines ([Winder.ai](https://winder.ai/vllm-vs-ollama-vs-sglang-llm-inference-comparison/)).
- **Hugging Face `speech-to-speech`** still documents its default as Silero VAD → Parakeet TDT → Qwen3.5-4B → Qwen3-TTS, as the old notes record ([README](https://raw.githubusercontent.com/huggingface/speech-to-speech/main/README.md)).
- **r/LocalLLaMA**: no thread could be retrieved. Reddit returned 403 and web search surfaced only vendor blogs that paraphrase Reddit without linking. This gap stays open.

Inference from these three accounts: the failure mode in practice is LLM serving configuration (precision, concurrency caps, prefix caching, cold start), not model quality, and STT and TTS meet their budgets with little tuning. That supports the section's statement that streams per GPU must stay well below throughput-optimal batch sizes.

### 4d. Best commercially usable open TTS for English besides Gepard

Candidates with a verified permissive licence, ordered by the evidence behind them:

| Model | Licence | Blind-preference evidence | Latency and concurrency evidence | Cloning | Assessment |
|---|---|---|---|---|---|
| Kokoro-82M | Apache-2.0 | AA 1060 (rank 75/113); TTS Arena v2 1476, the top model flagged open | Old notes: practitioner figures of 133–182 ms per sentence on GPU; runs on CPU. No concurrency sweep found. 13.7 million downloads in the last month. | No (preset voices) | Safest default: best-evidenced, smallest, most widely deployed. Quality is clearly below hosted flagships. No release since Jan 2025. |
| Ming-3.0-tts 0.5B | MIT | AA 1174 (rank 31/113), the highest permissive model; only 3 arena voices | **None published** on the card. Served via vLLM-Omni per the old notes. | Yes | Best measured preference among permissive models, but unproven for real-time use. Benchmark before adopting. |
| Phonon 31M English | Apache-2.0 | AA 1105 (fifth among open weights) | Card not read in this pass. 604k downloads in the last month. | Not checked | Small and above Kokoro on AA; worth a test. The other Phonon sizes are non-commercial. |
| Magpie TTS Multilingual 357M | NVIDIA Open Model License | AA 1060; TTS Arena v2 1445 | The only published concurrency sweep (4b): 80 ms first audio at 8 streams on an A100 | Zero-shot variant | Best-documented scaling; quality level with Kokoro; licence needs the review in 2c; easiest path is NIM, which is not open source per the report. |
| Qwen3-TTS 1.7B | Apache-2.0 | **Not on either arena** | Vendor first-packet about 97 ms (old notes); no independent figure | Yes (3 s) | Most downloaded cloning-capable permissive model (1.4 million in the last month), but its quality rank is unverified. |
| CosyVoice 3 | Apache-2.0 | Not listed (CosyVoice 2.0 is 1380 on TTS Arena v2, rank 40) | Not found | Yes | Predecessor ranks low on the arena; no evidence v3 closes the gap. |
| ZONOS3-Mini | Apache-2.0 | Not listed | Streaming through SGLang-Omni's OpenAI-compatible endpoint; card claims real time "on phones and laptops"; no numbers captured | Yes, no transcript needed | New (9 Nov 2026), 43 languages, 800M parameters with about 100M active. Unbenchmarked. |
| Maya 2 Native | Apache-2.0 | Not listed (Maya 1 is 1411 on TTS Arena v2) | Not found | Not checked | Unbenchmarked. |
| Kyutai TTS 1.6B / Pocket TTS | CC-BY-4.0 | Not listed | Old notes: 16–64 streams per GPU for Kyutai TTS | Restricted voices | Attribution licence; streaming in text, which suits LLM output. |

Recommendation for the writer: **Kokoro-82M is the best-supported commercially usable English choice today besides Gepard** when no cloning is needed. Where preference quality matters more than proven latency, Ming-3.0-tts 0.5B is the highest-ranked permissive model but needs an in-house latency and concurrency test first. Where cloning is required, Qwen3-TTS is the default by adoption, with the caveat that no blind ranking covers it. No source ranks all of these on one board.

### 4e. Other findings that affect the section

- **The LiveKit turn detector is not an alternative for a Pipecat stack.** The section lists it under "Alternatives" for the turn-detection row with only a caveat about a separate licence. The licence forbids use "with any frameworks other than LiveKit Agents". It should move from "Alternatives" to "things to avoid" unless the stack is LiveKit Agents ([LiveKit Model License](https://huggingface.co/livekit/turn-detector/blob/main/LICENSE)).
- **Pipecat has published more BSD-2 conversation models** since autumn: `pipecat-ai/backchannel-detector` (28 Oct 2026), `pipecat-ai/tone-models` (27 Oct), `pipecat-ai/voice-reader` (2 Nov) and `pipecat-ai/sidechat` (19 Nov). Their function was not read; they may extend the turn-detection row ([Hugging Face pipecat-ai](https://huggingface.co/pipecat-ai/backchannel-detector)).
- **Nemotron 3.5 ASR Streaming is weak on the English leaderboard**: 11.09% average WER, rank 89 of 91, against 7.47% for the English-only model. This matches its 4.58% against 1.95% semantic WER on Pipecat's benchmark. Use the multilingual model for the languages it adds, not as an English upgrade ([Open ASR Leaderboard](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard), [Pipecat STT benchmark](https://www.pipecat.ai/benchmarks/speech-to-text)).
- **Voxtral Mini 4B Realtime trails on both measures**: 9.72% average WER (rank 88 of 91) and, as a hosted API, 525 ms median time-to-final with 4.97% semantic WER. Its Apache-2.0 licence is its main advantage over the NVIDIA model ([Open ASR Leaderboard](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard), [Pipecat STT benchmark](https://www.pipecat.ai/benchmarks/speech-to-text)).
- **Other open-weight rows on the voice LLM board** that the section does not mention: Muse Spark Open (Meta, NVFP4 on Baseten) 96.7% at 626 ms; DeepSeek V4 Flash (low) 97.3% at 689 ms; Kimi K2.6 (thinking off) 88.7% at 481 ms; Qwen3.6-27B 92.1% at 665 ms. Muse Spark Open is an 816B-parameter model with a gated repo and an "other" licence, so it is not a practical self-host. Licences for DeepSeek V4 and Kimi K2.6 were not verified ([aiewf-eval README](https://github.com/kwindla/aiewf-eval), [Muse Spark Open](https://huggingface.co/meta-models/Muse-Spark-Open-816B-A42B)).
- **The table's caveat "Whisper is dated on latency and Hindi accuracy"** is consistent with the English board (large-v3 at 8.24%, turbo at 8.75%, ranks 76 and 81 of 91). Hindi was not re-checked here.

## 5. Remaining gaps

- **r/LocalLLaMA and Hacker News practitioner threads** were not reachable (Reddit 403; search returned no threads). The practitioner evidence above is three engineering blogs, two of them from infrastructure vendors.
- **No independent same-hardware benchmark** compares first-audio latency and streams per GPU for Kokoro, Qwen3-TTS, CosyVoice 3, Ming-3.0-tts, ZONOS3-Mini, MOSS-TTS-Realtime and Gepard. Every concurrency figure found is vendor-published.
- **No independent ASR concurrency figure** for Nemotron streaming, Voxtral Realtime, Qwen3-ASR or Cohere Transcribe 2.0. NVIDIA's ASR NIM performance page exists and was fetched but not parsed ([NIM ASR performance](https://docs.nvidia.com/nim/speech/latest/reference/performances/asr/performance.html)).
- **TTS Arena v2 omits most current open models**, and Artificial Analysis omits Qwen3-TTS, CosyVoice 3, ZONOS3 and Gepard. No blind ranking covers the full candidate set.
- **Ming-3.0-tts latency**: nothing published.
- **Could not verify**: Vocode dormancy, TGI archive status, DeepFilterNet maintenance (GitHub API blocked); "Riva/NIM serving is not open source"; gpt-oss tool-call weakness on the current board; Llama Guard 4 licence text (gated); Voxtral 3.1 open-weight status; Smart Turn v3.2 exact release date; Gemma 4's 2 Apr 2026 release date; the Silero VAD 6.3 changelog.
- **Unverified secondary claims seen and not adopted**: that LiveKit released a 25.5M-parameter "Turn Detector v1.1" under Apache-2.0, and that AssemblyAI released a 500M-parameter Apache-2.0 "STT-3.7". Both came from undated LinkedIn roundups surfaced by search. Hugging Face shows only `livekit/turn-detector` under the LiveKit Model License and no AssemblyAI speech model. If the LiveKit claim is true it would reverse finding 4e, so it is worth one direct check of LiveKit's blog.
- **NanoCodec licence version**: Gepard's card links the June 2024 PDF of the NVIDIA Open Model License; the web text was last modified 24 Oct 2025. Not resolved which applies.
- **Winder.ai's 2.1 s figure is not a voice workload** and predates five vLLM releases and SGLang 1.0. No TTFT-versus-concurrency test of a 27–31B model with a voice-style prompt (long system prompt, tools, short replies) was found.
- **Qwen4-35B-A3B, GLM-5.4 and Cascade-3 have no voice-benchmark scores**; the public board has not been refreshed since October.
- **Licences not read in this pass**: `granite-speech-5.0-470m-turboctc-nc`, `openai/gpt-oss-safeguard`, DeepSeek V4, Kimi K2.6, Muse Spark Open, TEN Turn Detection's full terms, the underlying WebRTC VAD code, and the top open rows on the ASR board other than Cohere (for example `AISpeech/aispeech-ASR-pro-1212-hf` at 4.70%; `SperoAI/odesa-1-pro` at 4.96% is CC-BY-NC-4.0 per HF metadata).
