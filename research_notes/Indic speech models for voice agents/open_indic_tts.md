# Open-source / open-weight Indic TTS models for a real-time cascaded voice agent (as of 25 Dec 2026)

Verification legend used on every fact:
- **[P]** = read this session in the primary source (Hugging Face model card / HF API metadata / GitHub repo / paper / licence text).
- **[S]** = secondary source only (blog, third-party write-up, search excerpt); primary not opened.
- **[U]** = could not be verified; treat as open.

All Hugging Face cards and API metadata were read on 2026-12-25. "Created" dates are the HF repo `createdAt` field unless a card states a release date. Card numbers are the makers' own claims unless stated otherwise.

---

## 1. What are the leading open Indic TTS models and how do they compare?

### Takeaway
The field changed sharply in H2 2026: **Maya 2 Native (Apache-2.0, 12 languages, native streaming, published concurrency numbers)** is the only open Indic model with a documented production-grade streaming engine and a third-party human-preference ranking next to commercial systems; the older AI4Bharat models (Indic Parler-TTS, IndicF5) remain the most downloaded but are slow/non-streaming and AI4Bharat's own IndicF5 card now tells users to move to **Indic-Speak** (Bodhan AI, custom licence). A second tier of permissive, smaller models (Indic-Mio 0.6B, Svara-TTS 3B, Mithi v1 Flash 99M, Sooktam 2, ZONOS3-Mini) gives alternatives; several strong multilingual models are **non-commercial** (OmniVoice, VoXtream3, Voxtral TTS, Higgs TTS 3, rumik-oss 1, phonon-40m-hi, DhVaani, MMS, XTTS-v2, Fish S2 Pro).

### Cited Findings

#### 1A. Indic-first models — master catalogue

| Model (maker) | Created / released | Licence → commercial? | Languages | Architecture / size / audio | Streaming & latency (maker claims) | Cloning / emotion | Quality evidence | Hardware / serving | Verif. |
|---|---|---|---|---|---|---|---|---|---|
| **Maya 2 Native** (Maya Research) | HF repo 2026-10-26; card: "Checkpoint release 1.0 · October 25, 2026" | Weights + inference code **Apache-2.0** → commercial OK. Components: Qwen3-1.7B-Base (Apache-2.0), Kyutai **Mimi codec (CC-BY-4.0, attribution)**, SpeechBrain ECAPA (Apache-2.0). No watermark. | **12: as, bn, en, gu, hi, kn, ml, mr, or, pa, ta, te** (= 11 Indic + English). No Urdu. Assamese weakest (no voice has ≥1 h Assamese data). | AR LM (Qwen3-1.7B init, 28 layers) + ~555M depth decoder over 32 Mimi codebooks @12.5 fps; 2.50B params, ~5.0 GB BF16; 24 kHz mono, 80 ms frames | **Yes, native.** 1×H100 NVL (95 GB): 224 concurrent WebSocket streams, 323 s audio/s, TTFA p50/p90/p99 = 111/134/242 ms steady state, per-stream RTF p50 0.68 at full load; single stream ~14 ms TTFA, RTF 0.13 | 20 built-in voices; zero-shot + cross-lingual cloning from 3–10 s clip + transcript (no cloning benchmark published); emotion tags `[laughs]`, `[sad]` etc. "best effort" | bench6k (6,000 held-out texts, 12 langs): overall CER 3.49/3.40/2.86 % across 3 ASR judges; Hindi 1.52–2.05 %, Tamil 4.3–4.6 %, Assamese 5.4–6.6 %; consensus failure rate 0.15 %. VoiceArena Hindi real-time-only view: #2, Elo 1047 ±11 (card's own check, 3 Nov 2026) — below Cartesia Sonic-3.6 (1094), above Sonic-3.5, Bulbul-V3 (957). No human MOS study. | Linux, NVIDIA GPU, CUDA 12.8; 7.7 GB steady / 9.2 GB peak for 1 seat, 15.8 GB for 32 seats; custom engine `Maya3TTS` with OpenAI-compatible `/v1/audio/speech` + `WS /v1/tts/stream`, continuous batching; no auth built in | [P] [card](https://huggingface.co/maya-research/maya2-native) |
| **Indic Parler-TTS** (AI4Bharat + Hugging Face) | HF repo 2024-10-28; collection Dec 2024 | **Apache-2.0** (metadata + text "permissively licensed under the Apache 2.0 license"); gated (auto-approve). Training data: GLOBE ("CC V1" per card = CC0), IndicTTS, LIMMITS, Rasa (CC-BY-4.0 per card). | Card lists 21 officially (as, bn, brx, doi, kn, ml, mr, sa, ne, en, te, hi, gu, kok, mai, mni, or, sat, sd, ta, ur) + unofficial Chhattisgarhi, Kashmiri, Punjabi; counts on card are internally inconsistent (21 / 18 / 16) | Parler-TTS Mini-style enc-dec, text description conditioning; 0.94B params (937.8M tensors); 44.1 kHz (per bhili-tts fine-tune card) | Streaming only through the `parler-tts` library streamer; no latency published on card. Third-party: 2.1× slower than real time on a T4 at defaults [S]; users report 5–15 s per short sentence [S] | 69 named voices; description-controlled pitch/pace/expressivity/noise; no zero-shot cloning | Native Speaker Score (NSS, %): Hindi 84.79, Bengali 86.16, Tamil 75.48, Telugu 88.54, Marathi 76.96, Gujarati 75.36, Kannada 88.17, Malayalam 86.54, Odia 88.94, Assamese 87.36, Urdu 77.75. Third-party: Spashta Audio-Bench pMOS 4.13–4.15 but TTS→ASR WER 42.76 %; Hindi audiobook study MOS 3.70 vs ElevenLabs 4.29 | GPU; `parler-tts` lib (transformers); community servers exist | [P] [card](https://huggingface.co/ai4bharat/indic-parler-tts), [HF API](https://huggingface.co/api/models/ai4bharat/indic-parler-tts); third-party [S] [issue](https://github.com/ragleap/ragleap-core/issues/757), [sonexlabs](https://www.sonexlabs.com/blog/indic-tts-benchmark-phone-line) |
| **IndicF5** (AI4Bharat) | HF repo 2025-03-11 | HF metadata **MIT**; gated; GitHub repo has **no LICENSE file**. Base-weight provenance unresolved (see §3). Terms of use: clone only with explicit permission. | 11: as, bn, gu, hi, kn, ml, mr, or, pa, ta, te (no English, no Urdu) | F5-TTS flow-matching DiT + Vocos; 350.7M tensors; 24 kHz | **No streaming documented**; needs reference audio + its transcript for every request; user reports 2–3 s for a 10-word sentence [S] | Zero-shot cloning (reference-prompt based); emotion via reference prompt | Trained on 1,417 h (Rasa, IndicTTS, LIMMITS, IndicVoices-R). Human arena (Interspeech 2026, 120K+ comparisons, 10 langs): **last of 7**, BT score 805.75, 19 % win rate vs Gemini 2.5 Pro TTS 1128, ElevenLabs v3 1056, Sonic 3 1051, Bulbul v3 Beta 1022. Card itself now says: "Indic-Speak … has better text-to-speech capabilities … We recommend using Indic-Speak." | GPU; custom code (`trust_remote_code`) | [P] [card](https://huggingface.co/ai4bharat/IndicF5), [GitHub](https://github.com/AI4Bharat/IndicF5), [arena paper](https://www.isca-archive.org/interspeech_2026/anand26b_interspeech.pdf) |
| **Indic-Speak** (Bodhan AI; recommended successor on IndicF5 card) | HF repo 2026-08-31 | **"Indic Open Model License v1.0"** (`license: other`), gated. Commercial self-hosting allowed with conditions: attribution; share-alike on derivatives; **written sign-off needed to host it as an API/service for third parties**; separate licence above 500M MAU or $250M revenue; **bans robocalls/auto-dialers and "AI companion" products**. Base **Llama-3.2-3B** (Meta community licence applies upstream), SNAC quantizer, Vocos decoder. | 23: 13 "production" (en, hi, bn, mr, te, ta, gu, kn, ml, or, pa, as, **ur**) + 10 "preview" (brx, doi, kok, ks, mai, ne, mni, sa, sat, sd); also Bhili voices | Llama-3.2-3B speech LM → SNAC codes → fine-tuned Vocos; 3.30B tensors (card: 3.78B LM); 24 kHz | Card claims "~200 ms" response time; no streaming mode described | **No voice cloning**; 95 fixed voices (mostly 1 M + 1 F per language); `style` field (17 emotion labels) "preview-quality"; no laughs/sighs | Card: WER/CER 26.49/17.86, NORESQA MOS 4.46 ± 0.26, voice consistency 96.47 | GPU; transformers v5 + custom `inference.py` | [P] [card](https://huggingface.co/bodhan-ai/indic-speak) |
| **Veena** (Maya Research) — superseded by Maya 2 Native | HF repo 2025-06-24 | **Apache-2.0** (card). Proprietary training data. Llama-style 3B backbone + SNAC. | Hindi, English, code-mixed | 3B AR Llama-style + SNAC 24 kHz; 3.78B tensors | Card: latency <80 ms (H100), ~120 ms (A100), ~200 ms (RTX 4090), RTF 0.05; streaming code not in card (listed as future work per [S]) | 4 fixed voices (kavya, agastya, maitri, vinaya); no cloning | Card: MOS 4.2, intelligibility 98 %. Third-party Spashta Audio-Bench: TTS→ASR WER 53.79 % / CER 27.34 % (worst of 5 open models tested) | GPU; transformers + snac; 4-bit quantisation supported | [P] [card](https://huggingface.co/maya-research/Veena); [P] [Spashta paper excerpt](https://www.isca-archive.org/interspeech_2026/dutta26_interspeech.pdf) |
| **Maya1** (Maya Research) | HF updated 2026-10-13 | Apache-2.0 metadata | English voice-design model (description-conditioned, 20+ emotions); card gives no Indic language list | 3.30B Llama-style + SNAC 24 kHz | streaming path described | voice design by text description | — | GPU | [P] [card](https://huggingface.co/maya-research/maya1) — **not an Indic model** |
| **Svara-TTS v1** (Kenpath) | HF repo 2025-10-26 | **Apache-2.0**; base `canopylabs/3b-hi-ft-research_release` (Orpheus, Apache-2.0 tag, Llama-3.2-3B lineage); data SYSPIN, Rasa, IndicTTS, SPICOR | 19: hi, bn, mr, te, kn, bho, mag, hne, mai, as, brx, doi, gu, ml, pa, ta, ne, sa, Indian English (no Odia, no Urdu) | Orpheus-style AR LM + SNAC; 3.30B tensors; 24 kHz | "low-latency", GGUF exports; **no numbers published** | Speaker IDs "Language (Gender)"; emotion tags `<happy> <sad> <anger> <fear> <clear>`; separate `svara-tts-voiceclone-beta` (Apache-2.0, experimental zero-shot) | No MOS/WER on card; trained on "2000+ hours", ~50 speakers | GPU or CPU via GGUF; OpenVINO int4 build exists; inference repo github.com/Kenpath/svara-tts-inference | [P] [card](https://huggingface.co/kenpath/svara-tts-v1), [voiceclone](https://huggingface.co/kenpath/svara-tts-voiceclone-beta) |
| **Indic-Mio** (SPRING Lab, IIT Madras) | HF repo 2026-05-26 | **Apache-2.0**; base Aratako/MioTTS-0.6B (Qwen3-based), MioCodec (MIT per redistributor card) | 22 scheduled Indian languages + English | 0.61B AR LM + MioCodec; card says 44 kHz output | "less than 0.1 RTF"; served with vLLM + MioTTS-Inference; no TTFA number | Zero-shot cloning via codec speaker embedding; emotion tags at sentence end; `*word*` stress; "works well for code-mixed sentences" | No metrics on card. Trained <6 h on one A6000 Ada on IndicTTS, Rasa, SYSPIN, SPICOR, LibriTTS, Expresso | GPU (vLLM) or llama.cpp Q8 GGUF + ONNX decoder (community) | [P] [card](https://huggingface.co/SPRINGLab/Indic-Mio); [P] [GGUF pack](https://huggingface.co/rigstudio/expressive-indian-voices) |
| **Sooktam 2** (BharatGen) | HF repo 2026-02-24, updated 2026-12-11 | **Apache-2.0**, gated (instant) ; naming rules at bharatgen.com/licence | 12: hi, mr, gu, ta, te, kn, bn, ml, or, **ur**, pa, Indian English (no Assamese) | F5-TTS-family flow matching (tag `f5-tts`); evaluated at 32 NFE; params not stated | No streaming documented | Reference-guided cloning | Card (1,200 utts, IndicVoices-R test): overall WER 0.135 / CER 0.044, IndicMOS 3.92, spk-sim 0.904; Hindi WER 0.126, Tamil 0.259, Malayalam 0.250, Indian English 0.025 | GPU; python package / AutoModel | [P] [card](https://huggingface.co/bharatgenai/sooktam2) |
| **Mithi v1 Flash** (Oomni) | HF repo 2026-11-07 | **Apache-2.0**, "free to use, including commercially"; built from Maya2-native (Apache), Kokoro-82M (Apache), indic-bert (MIT), Maya text normaliser (Apache), misaki (Apache) | 11: hi, en, bn, gu, kn, ml, mr, or, pa, ta, te | 99.1M params, 197 MB; 24 kHz; espeak-ng G2P | Non-streaming, sentence by sentence; CPU: ~8 s (1 thread) / ~3 s (4 threads) per ~7 s sentence on EPYC 9554 | 2 fixed voices (Satvik, Charvi); no cloning | **"No published evaluation yet"** (card) | CPU or GPU | [P] [card](https://huggingface.co/Oomni/mithi-v1-flash) |
| **rumik-oss 1** (rumik ai) | HF repo 2026-09-06 | **CC-BY-NC-4.0 → non-commercial** | 22 Indic languages (native + romanised) + English, code-switching | 3B (3.38B tensors) "tiny aya fire" LM + flattened Mimi tokens (8 codebooks); 24 kHz | Not stated in extracted text | 4 voices; description-conditioned tone/accent/pace; `<laugh>`, `<sigh>` tags | Own WER/CER benchmark over 15 languages with IndicConformer (numbers are in images, not extracted) | GPU | [P] [card](https://huggingface.co/rumik-ai/rumik-oss-1) |
| **DhVaani 0.5** (ARTPARK-IISc) | HF repo 2026-07-26 | **CC-BY-NC-4.0 → non-commercial** (card: "weights derive from an NC base") | 27 Indian languages incl. Bhojpuri, Magahi, Chhattisgarhi, Rajasthani | ZipVoice fine-tune, 123M flow matching; 24 kHz; trained at 16 kHz | Non-streaming; 8–16 steps | Zero-shot cloning (3–10 s ref + transcript); code-switching "wasn't explicitly trained" | none on card | GPU/CPU | [P] [card](https://huggingface.co/ARTPARK-IISc/DhVaani-0.5) |
| **snorTTS-Indic-v0** (Snorbyte) | HF repo 2025-07-09 | **Apache-2.0**; base `canopylabs/3b-hi-pretrain-research_release` | 9: hi, ta, te, mr, kn, ml, pa, gu, bn | Orpheus 3B + SNAC 24 kHz | not stated | cloning + cross-lingual cloning; training script published | blog only | GPU | [P] [card](https://huggingface.co/snorbyte/snorTTS-Indic-v0) |
| **Orpheus 3B Hindi fine-tune** (Canopy Labs) | 2025-04-09 | Apache-2.0 tag; gated; name says "research_release" | Hindi | Llama-based 3B + SNAC | ~200 ms streaming (→ ~100 ms with input streaming) claimed for Orpheus generally | emotion tags, zero-shot cloning (family claims) | none Hindi-specific | GPU, vLLM | [P] [card](https://huggingface.co/canopylabs/3b-hi-ft-research_release) |
| **AI4Bharat Indic-TTS** (FastPitch + HiFi-GAN V1) — outdated (2022) | GitHub created 2022-10-06 | Repo **MIT** | 13 languages (per repo description; list not re-verified) | FastPitch + HiFi-GAN, Coqui-TTS based | non-AR, fast; no streaming API | fixed M/F speakers | ICASSP 2023 paper (not re-read) | CPU/GPU | [S] [GitHub listing](https://github.com/AI4Bharat/Indic-TTS) |
| **vits_rasa_13** (AI4Bharat) | 2024-12-31 | **CC-BY-4.0**, gated | 13: as, bn, brx, doi, kn, mai, ml, mr, ne, pa, sa, ta, te (**no Hindi**) | VITS, 40M | fast non-AR | fixed speakers; style/emotion IDs (ANGER, HAPPY, CONV, BOOK …) | none on card | CPU/GPU | [P] [card](https://huggingface.co/ai4bharat/vits_rasa_13) |
| **bhili-tts** (AI4Bharat) | 2026-05-21 | MIT | Bhili (Dehvali) | Indic Parler-TTS fine-tune on 10 h; 44.1 kHz | as Parler | description control | — | GPU | [P] [card](https://huggingface.co/ai4bharat/bhili-tts) |
| **F5-Hindi-24KHz** (SPRING Lab) | 2025-01 | CC-BY-4.0; "primarily intended for research"; **trained from scratch** (F5 "small" 151M) on IndicTTS-Hindi + IndicVoices-R Hindi | Hindi | F5-TTS small | non-streaming | zero-shot | — | GPU | [P] [card](https://huggingface.co/SPRINGLab/F5-Hindi-24KHz) |
| **phonon-40m-hi** (Gradium; Kyutai Pocket-TTS lineage) | 2026-12-09 | **CC-BY-NC-4.0 → non-commercial** (runtime MIT/Apache) | Hindi only | 40M flow-matching transformer + Mimi; 74.6 MB q8 GGUF; 24 kHz | Streams frame by frame (80 ms); runs on laptop CPU / browser / phone; built-in normalisation of numbers, currency, dates | one built-in voice; cloning only via hosted studio | not extracted | CPU | [P] [card](https://huggingface.co/gradium/phonon-40m-hi) |
| **goonj-1-82M** (community) | 2026-12-08 | Apache-2.0 | Hindi, Indian English, Hinglish | Kokoro-82M fine-tune, 15 voicepacks | Kokoro-class speed | fixed personas | none | CPU/GPU | [P] [card](https://huggingface.co/shsarma-sredsol/goonj-1-82M) |
| **Murli V1.7** (ViuAI) | 2026-12-25 | Apache-2.0 | Hindi | 134M, from-scratch flow matching + Vocos, 140 h / 396 speakers | non-AR | multi-speaker | none independent | — | [P] [card](https://huggingface.co/ViuAI/Murli-V1.7) |
| **LetsVoice Hinglish TTS 0.5B** (Alpha AI) | 2026-12-11 | **CC-BY-NC-SA-4.0 → non-commercial** (inherited from Spark-TTS-0.5B) | Hindi in Roman, Devanagari, mixed | Spark-TTS fine-tune on 19.6 h Rasa Hindi | — | 4 voices | Hinglish-TTS-Bench CER 10.9 % vs Kokoro Hindi 28.8 % | 6 GB GPU | [P] [card](https://huggingface.co/alpha-ai/LetsVoice-Hinglish-TTS-0.5B) |
| **Caramel-2 Hindi+Marathi** (community pilot) | 2026-12-17 | Apache-2.0 | hi, mr, en | 1.1B fine-tune | — | 2 voices | Hindi CER 3.0 %, Marathi 6.0 % (MMS-1B ASR, 40 FLEURS sentences) | — | [P] [card](https://huggingface.co/pratos/caramel-2-hindi-marathi) |

Sources for the table rows are the linked cards; HF API metadata (`createdAt`, `safetensors.total`, `gated`, `license`) from `https://huggingface.co/api/models/<repo>` [P].

#### 1B. General multilingual open-weight models with Indic coverage

| Model | Licence → commercial? | Indic languages (per card) | Size / audio | Streaming / speed claims | Notes | Verif. |
|---|---|---|---|---|---|---|
| **ZONOS3-Mini** (Zyphra, Dec 2026) | **Apache-2.0** | hi, bn, ta, te, mr, gu, kn, ml, pa, or, ur (11 of 43 languages) | 800M total, ~100M active/token (MoE); 44.1 kHz | Streams PCM via SGLang-Omni `/v1/audio/speech`; "runs in real time on phones and laptops" | Cloning without transcript; NeMo text normalisation only for 9 non-Indic languages | [P] [card](https://huggingface.co/Zyphra/ZONOS3-Mini) |
| **VoxCPM2** (OpenBMB) | **Apache-2.0**, "free for commercial use" | Hindi only | 2B; 48 kHz | RTF ~0.30 on RTX 4090, ~0.13 with Nano-vLLM; streaming | Top WER/SIM on Seed-TTS-eval in Gepard's table | [P] [card](https://huggingface.co/openbmb/VoxCPM2) |
| **Chatterbox Multilingual V3** (Resemble AI) | **MIT**; outputs watermarked | Hindi (1 of 23) + a dedicated **Hindi single-language fine-tune** (500M) | 0.5B | hosted service claims sub-200 ms; open model latency not stated | zero-shot cloning | [P] [card](https://huggingface.co/ResembleAI/chatterbox) |
| **NVIDIA Magpie TTS Multilingual 357M** (v2607) | **NVIDIA Open Model License**, "ready for commercial use" | Hindi only (1 of 12) | 364M enc-dec; 22.05 kHz | Riva / NIM serving; used in NVIDIA voice-agent examples | 5 English speaker voices reused cross-lingually; **no zero-shot cloning**; built-in text normalisation for all 12 languages | [P] [card](https://huggingface.co/nvidia/magpie_tts_multilingual_357m) |
| **Kokoro-82M** | **Apache-2.0** | Hindi: 4 voices (hf_alpha, hf_beta, hm_omega, hm_psi), target quality B, **overall grade C** | 82M; 24 kHz | very fast (RTF 0.03–0.04 measured by a third party card) | Card: non-English support "may be absent or thin due to weak G2P and/or lack of training data"; Hinglish CER 28.8 % on Hinglish-TTS-Bench | [P] [VOICES.md](https://huggingface.co/hexgrad/Kokoro-82M/blob/main/VOICES.md), [Swar-V1](https://huggingface.co/shashwatai/Swar-V1) |
| **KittenTTS 2 mini** | Apache-2.0 | Hindi (1 of 16) | 82M; ONNX int8 82.7 MB; 24 kHz | CPU | — | [P] [card](https://huggingface.co/KittenML/kitten-tts-2-mini) |
| **Supertonic 3** (Supertone) | **OpenRAIL-M** (use restrictions; commercial generally allowed — licence text not read) | Hindi (1 of 31) | ~99M ONNX | fast on CPU | — | [P] [card](https://huggingface.co/Supertone/supertonic-3) |
| **Libra-TTS** (Ekam) | Apache-2.0 | Hindi, Punjabi, Bengali, Urdu (of 16) | 0.3B, distilled from Qwen3-TTS CustomVoice | faster than real time; MLX/CUDA/ONNX | 8 fixed voices | [P] [card](https://huggingface.co/Ekam/Libra-TTS) |
| **MOSS-TTS v1.5** | Apache-2.0 | Hindi (1 of 31) | — | — | cloning, code-switching | [P] [card](https://huggingface.co/OpenMOSS-Team/MOSS-TTS-v1.5) |
| **Fish Audio drama-3** | **Fish Audio Community License**: commercial only while annual revenue < USD 500k; **no hosted-service rights**; "Built with Fish Audio" attribution | hi, ta, te, bn, ml, kn, mr, gu, pa, as, ur, ne, sa, sd, si (metadata) | 35B MoE, 3B active | TTFA <100 ms single stream on H200; RTF 0.80 at 64 streams | heavy hardware | [P] [card](https://huggingface.co/fishaudio/drama-3), [licence](https://huggingface.co/fishaudio/drama-3/blob/main/LICENSE) |
| **Fish Audio S2 Pro** | **Research licence, non-commercial** | hi, ta, bn, ur, te, ml, pa, kn, … (80+) | 4B + 400M | TTFA ~100 ms, RTF 0.195 | — | [P] [card](https://huggingface.co/fishaudio/s2-pro) |
| **OmniVoice** (k2-fsa) | Code Apache-2.0; **weights CC-BY-NC** (Emilia) | 600+ languages incl. Hindi | diffusion-LM | RTF down to 0.025 | cloning, voice design | [P] [card](https://huggingface.co/k2-fsa/OmniVoice) |
| **VoXtream3** | **CC-BY-NC-4.0** | 80 languages; trained on IndicVoices-R | — | full-stream; first packet after 20 ms; >10× real time on RTX 3090 | zero-shot, cross-lingual | [P] [card](https://huggingface.co/herimor/voxtream3) |
| **Voxtral 4B TTS** (Mistral) | **CC-BY-NC-4.0** (inherited from reference voices incl. IndicVoices-R) | Hindi (1 of 9) | 4B | low latency, streaming | — | [P] [card](https://huggingface.co/mistralai/Voxtral-4B-TTS-2603) |
| **Higgs TTS 3 4B** (Boson) | **Research & non-commercial** (creator-content grant only; products/APIs need commercial licence) | as, bn, gu, hi, kn, ml, mr, ne … (102 languages) | 4B | sub-second TTFA | — | [P] [card](https://huggingface.co/bosonai/higgs-tts-3-4b) |
| **XTTS-v2** (Coqui) — outdated (2023) | **Coqui Public Model License → non-commercial** | Hindi (1 of 17) | — | streaming | cloning from 6 s | [P] [card](https://huggingface.co/coqui/XTTS-v2) |
| **MMS-TTS** (Meta) — outdated (2023) | **CC-BY-NC-4.0** | one VITS model per language (Hindi `mms-tts-hin`, many Indic) | VITS ~36M [S]; 16 kHz [S] | fast, non-streaming | single voice; best TTS→ASR intelligibility (WER 36.14 %) among 5 open models in Spashta Audio-Bench | [P] [card](https://huggingface.co/facebook/mms-tts-hin), [P] [Spashta](https://www.isca-archive.org/interspeech_2026/dutta26_interspeech.pdf) |
| **Qwen3-TTS** (1.7B / 0.6B) | Apache-2.0 | **None officially** (10 languages: zh, en, ja, ko, de, fr, ru, pt, es, it). Community Hindi/Odia fine-tunes exist (e.g. `rohitdiwane/Qwen3-TTS-12Hz-0.6B-Base-hindi`, `folabs/Qwen3-TTS-12Hz-1.7B-Base-Odia`, both Dec 2026, unevaluated) | — | first packet after one character (claim) | Maya 2 Native uses the Qwen3-1.7B *text* LM, not Qwen3-TTS | [P] [card](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-Base); HF search [P] |
| **Fun-CosyVoice3 0.5B** | Apache-2.0 | **None** (9 languages + Chinese dialects) | 0.5B | bi-streaming, 150 ms | — | [P] [card](https://huggingface.co/FunAudioLLM/Fun-CosyVoice3-0.5B-2512) |
| **Kyutai TTS 1.6B** | — | en/fr only (repo name `tts-1.6b-en_fr`); Hindi exists only via Gradium's NC phonon-40m-hi | — | — | — | [P] repo name; card not analysed |
| **Piper** Indic voices | Engine `piper1-gpl` (GPL); per-voice dataset licences. Commercial-OK list includes `kn_IN-google-medium`, `ml_IN-google-medium`, `mr_IN-google-medium`, `ne_NP-google-medium` (CC-BY-SA-4.0). **`hi_IN-rohan-medium`, `ml_IN-arjun/meera`, `te_IN-maya-medium` are excluded** because the IIT Madras Indic TTS licence restricts resale/sublicensing by your customers | hi, te, ml, kn, mr, ne | VITS, CPU real-time | CPU | — | [S] (search excerpt of [COMMERCIAL_USE.md](https://github.com/OHF-Voice/piper1-gpl/blob/main/docs/COMMERCIAL_USE.md)) |
| **Sarvam AI** | No open-weight TTS. `sarvamai` HF org (30 repos listed) contains only LLMs, translation, `shuka-1` (audio-in LLM) and a classifier | — | — | — | Bulbul is API-only | [P] [HF org listing](https://huggingface.co/sarvamai) |

#### 1C. Independent comparison points
- Spashta Audio-Bench (Interspeech 2026) tested Parler, Kokoro, MMS, Bark, Veena on Indian languages: predicted MOS and intelligibility diverge — Parler pMOS 4.13–4.15 but TTS→ASR WER 42.76 %/CER 17.45 %; MMS best intelligibility WER 36.14 %/CER 9.60 %; Veena WER 53.79 %/CER 27.34 %; Kokoro 50.05 %/23.37 % — [Spashta paper](https://www.isca-archive.org/interspeech_2026/dutta26_interspeech.pdf) [P excerpt]
- A Hindi audiobook study (ML for Audio workshop 2026) reports MOS: ElevenLabs 4.29, IndicF5 (Rasa refs) 4.00, IndicParler-TTS 3.70, XTTS-v2 fine-tuned 2.20–2.43; WER: IndicF5 17.07 %, ElevenLabs 18.98 %, IndicParler 26.47 % — [paper](https://mlforaudioworkshop.github.io/accepted_submissions_2026/CameraReadys%204-83/79/CameraReady/expressive_hindi_tts_cr.pdf) [P excerpt]

### Inferences
- For a self-hosted, commercially usable, real-time Indic voice agent, the shortlist as of Dec 2026 is: **Maya 2 Native** (only one with native streaming + concurrency data + third-party arena placement), then **Indic-Mio** (Apache, 22 languages, small, vLLM) and **Svara-TTS v1** (Apache, 19 languages) as fallbacks that need your own latency/quality testing, and **ZONOS3-Mini** (Apache, 11 Indic languages, brand new, no Indic-specific evidence seen). Indic Parler-TTS / IndicF5 are better suited to offline generation than to live calls.
- Urdu coverage is thin among permissive models: Indic-Speak (custom licence), Sooktam 2, ZONOS3-Mini, Libra-TTS, Indic Parler-TTS; Maya 2 Native does not list Urdu.
- All Orpheus-lineage models (Veena, Svara, snorTTS, Indic-Speak, Canopy Hindi) descend from Llama-3.2-3B; only Indic-Speak's card explicitly tells users to check the upstream Llama terms. The Apache-2.0 tags on the others do not address this.
- Model cards from tiny community repos (goonj, Murli, Caramel pilot, Qwen3-TTS Hindi/Odia fine-tunes) have no independent evaluation and near-zero downloads; treat as experiments.

### Gaps
- No independent head-to-head of Maya 2 Native vs Indic-Mio vs Svara vs Indic-Speak vs ZONOS3 was found; every latency/quality number for these is maker-reported.
- VoiceArena's live Hindi page returned "No models yet for this selection" when fetched (likely client-side rendering), so Maya's #2 ranking could only be read from Maya's own card, not confirmed on voicearena.com.
- rumik-oss 1 WER/CER tables are images; numbers not extracted. Sooktam 2 parameter count not stated. Indic Parler-TTS sample rate taken from the bhili-tts fine-tune card, not the base card.
- AI4Bharat Indic-TTS (FastPitch) language list and paper MOS not re-verified. Kyutai TTS and original Zonos v0.1 Indic support not analysed (no Indic languages seen in repo names).
- "Any newer AI4Bharat releases": only `bhili-tts` (May 2026) appeared in the `ai4bharat` TTS listing; Indic-Speak is published under `bodhan-ai` and endorsed on the IndicF5 card — the organisational relationship between Bodhan AI and AI4Bharat was not verified.

---

## 2. Gepard (nineninesix.ai): Indic fine-tunes and how to fine-tune for a new language

### Takeaway
Two community Gepard fine-tunes for Indian languages exist on Hugging Face but neither is usable off the shelf: the **Hindi one is manually gated, has no licence declared and calls itself experimental**; the **Telugu one is a bare checkpoint with no README, no licence and 2 downloads**. Gepard's official new-language recipe (LoRA on a frozen base with replay data) exists and is documented with Arabic as the worked example, but **publishes no data-hours, compute or result numbers, and there are no published Indic results from nineninesix**.

### Cited Findings

**Base model facts (for context)**
- Gepard 1.0 / 1.1: Apache-2.0; ~555.7M params (Qwen3.5 full-attention backbone, 14 layers, hidden 1024); NVIDIA NeMo NanoCodec (22.05 kHz, 21.5 fps, 1.89 kbps) under the **NVIDIA Open Model License**; languages English (US/UK), Spanish (Mexico), Portuguese (Brazil), Dutch; ~25× real time and ~50 ms TTFA on one RTX 5090 via vLLM; up to 256 parallel conversations on one 96 GB GPU; 1.1 is a GRPO robustness pass (unusable outputs 88 → 12 of 63,000) — [gepard-1.1 card](https://huggingface.co/nineninesix/gepard-1.1) [P]
- Seed-TTS-eval (English): Gepard 1.0 WER 0.036, SIM 0.585, NISQA-MOS 4.25 vs VoxCPM2 WER 0.015 / SIM 0.867 — Gepard trades speaker similarity and WER for streaming speed — [gepard-1.1 card](https://huggingface.co/nineninesix/gepard-1.1) [P]
- Output is 22.05 kHz; "Gepard has no text frontend" — numerals, dates, abbreviations must be verbalised before inference — [NEW_LANGUAGE_GUIDE.md](https://github.com/nineninesix-ai/gepard-train/blob/main/docs/NEW_LANGUAGE_GUIDE.md) [P via fetch summary]
- Short inputs are a known failure mode: ≤6 text tokens gives 60–96 % failure; plateau below 5 % at ≥13 tokens for familiar voices — [MODEL_GUIDE.md](https://github.com/nineninesix-ai/gepard-train/blob/main/docs/MODEL_GUIDE.md) [P via fetch summary; first 100k chars only]

**Hindi fine-tune: `routsourav1729/gepard-hindi-1.0`**
- Maker: HF user `routsourav1729` (individual). Created 2026-10-05, updated 2026-10-28. Tags: gepard, hindi, hinglish, lora; languages hi, en. **Gated: manual** (owner approval). **No `license` field in metadata**; repo ships `RUNTIME_LICENSE` / `RUNTIME_NOTICE` for the runtime only; NVIDIA codec weights "must be obtained separately". 0 downloads, 0 likes — [card](https://huggingface.co/routsourav1729/gepard-hindi-1.0), [HF API](https://huggingface.co/api/models/routsourav1729/gepard-hindi-1.0) [P]
- Contents: one shared Hindi base checkpoint (`base/model.safetensors`) + LoRA voice adapters (Rekha, Jaya, Annie, Shikha; plus `anjana_new` SFT and `anjana_dpo` DPO variant with replaced stop head). LoRA rank 16, alpha 32, Q/K/V/O in the last 14 backbone layers; SFT LR 5e-6 or 2e-4, 6 epochs; output 22,050 Hz — [card](https://huggingface.co/routsourav1729/gepard-hindi-1.0) [P]
- Training data: not fully disclosed. Two voices (Annie, Shikha) were trained on **speech synthesised by VoxCPM2** cloning 16 kHz source recordings; two are "finance persona" runs. Data for the shared Hindi base is not described on the card — [card](https://huggingface.co/routsourav1729/gepard-hindi-1.0) [P]
- Quality evidence: none public. Card says "experimental synthetic-voice adaptations", "Normalize numbers and abbreviations … before generation; reject capped, incomplete, or incorrect output", "Automated speech scores alone do not establish naturalness", "Neither is certified as a production winner". Benchmark detail is in a gated `ANJANA_HANDOFF.md` that could not be read (rate-limited/gated) — [card](https://huggingface.co/routsourav1729/gepard-hindi-1.0) [P]
- Usability verdict: **not usable without the owner's approval and a licence grant**; not a stock Transformers pipeline (custom LoRA format + custom runtime tarball).

**Telugu fine-tune: `premlal/spx-gepard-telugu-v0`**
- Maker: HF user `premlal`. Created 2026-07-12. **No README, no licence, no pipeline tag**; 2 downloads. Files: `model.safetensors`, `lora_adapter.pt`, `gepard_config.json`, `training_metadata.json` — [HF API](https://huggingface.co/api/models/premlal/spx-gepard-telugu-v0) [P]
- `training_metadata.json`: stage `sft`, `finetuned_from: nineninesix/gepard-1.0`, 3 epochs, global step 1914, gepard-train commit `bb9c752`, voice cloning enabled; W&B fields are placeholders ("proj_name", "your team"). Training dataset, hours and any evaluation are **not recorded** — [training_metadata.json](https://huggingface.co/premlal/spx-gepard-telugu-v0/resolve/main/training_metadata.json) [P]
- Usability verdict: an undocumented experiment; no licence means no rights granted by default.

**Related / predecessor**
- `kapilkarda/kani-tts-hindi` (KaniTTS, created 2025-10-08, Apache-2.0 tag, gated, 0 downloads): the card is a copy of the generic KaniTTS base card (lists English, German, Chinese, Korean, Arabic, Spanish; ~80k h pretraining) with **no Hindi-specific data or results** — [card](https://huggingface.co/kapilkarda/kani-tts-hindi) [P]
- KaniTTS-2 pretrain (`nineninesix/kani-tts-2-pt`): 400M params, **LFM 1.0 licence (`license: other`)**, English/Spanish/Kyrgyz, ~10k h, 8×H100 for 6 h; card advice for new languages: "Continually pretrain on target language datasets and fine-tune NanoCodec" — [card](https://huggingface.co/nineninesix/kani-tts-2-pt) [P]
- The only documented third-party Gepard language add found is **Slovenian** (`texdata/Gepard-Slovenian-TTS`, Apache-2.0 + NVIDIA codec licence): LoRA on frozen Qwen3.5 backbone, **80,000 utterances** of ARTUR read speech, **5 epochs, single GPU**, `sl: ` language-tag prefix, grapheme input with no G2P; maker's own verdict: "Overall quality is not yet top-tier … occasional mispronunciations, variable pacing, and sensitivity to generation parameters" — [card](https://huggingface.co/texdata/Gepard-Slovenian-TTS) [P]

**How Gepard is fine-tuned for a new language (`nineninesix-ai/gepard-train`, Apache-2.0)**
- Pipeline stages: dataset build (encode audio to NanoCodec tokens; `make dataset`) → pretrain (4-GPU FSDP; zero-shot cloning learned via Q-Former compressor + SupCon) → **LoRA fine-tune / SFT on a single GPU (`make finetune`)** → DPO (sample, score, build pairs, train LoRA + stop head) → merge + upload — [gepard-train README](https://github.com/nineninesix-ai/gepard-train) [P via fetch summary]
- New-language recipe (`docs/NEW_LANGUAGE_GUIDE.md`, worked example Arabic):
  - Step 0: check the base tokenizer (vocab 248,077) yields real subwords for the script, not byte fallbacks — otherwise "this guide does not cover you".
  - **No continued pretraining; LoRA SFT on a frozen base.** Full fine-tuning is forbidden — it "can actually destroy the resident languages".
  - Example preset `ft_arabic`: LoRA rank 32, alpha 64 on q/k/v/o + gate/up/down projections, LR 1.0e-4, 3 epochs. The default SFT preset (r=16, q/k/v/o) is "sized for the short-phrase fix" and should not be treated as sufficient for a new language.
  - Mix target-language data with **replay data from the resident languages at "roughly 50/50"** (guide says no validated ratio); keep replay data untagged; pin `speaker_prefix`; `max_duration_sec: 40`, `min_clips_per_speaker: 3`.
  - Language tag optional (`"ar: {text}"`), baked in at corpus build; must be reproduced by the caller at inference.
  - Text: verbalise numerals, dates, abbreviations and Latin insertions identically at train and inference time.
  - Re-sweep the short-utterance thresholds (`apply_below: 13`, `target_text_tokens: 16` are English-calibrated).
  - DPO defaults are English-only and "fail silently" (default `distil-large-v3` ASR produces WER noise for other languages; duration model and 2.5k English seed prompts must be replaced).
  — [NEW_LANGUAGE_GUIDE.md](https://github.com/nineninesix-ai/gepard-train/blob/main/docs/NEW_LANGUAGE_GUIDE.md) [P via fetch summary]
- **The guide states no target hours, utterance counts, speaker counts, GPU type, VRAM or training time, and reports no Arabic (or any other) WER/similarity results.** It names only Arabic, with Persian and Urdu mentioned as same-script cases. Hindi/Indic are not mentioned in the README, MODEL_GUIDE (first 100k chars) or NEW_LANGUAGE_GUIDE — same sources [P via fetch summary]

### Inferences
- For Hindi/Telugu on Gepard, plan on training your own adapter: the two community checkpoints give no reusable rights or evidence. The Slovenian run (80k utterances, 5 epochs, one GPU) and the Telugu metadata (3 epochs, 1,914 steps) are the only public size references; neither produced a production-grade result by its maker's own account.
- Devanagari/Telugu tokenisation on the Qwen3.5 tokenizer must be checked first (Step 0); the guide warns non-Latin scripts cost ~1.5–3 tokens/word, which shifts the short-utterance failure thresholds — relevant because voice-agent replies are often 1–3 words ("जी हाँ").
- Gepard needs an external Indic text normaliser (it has no frontend) and outputs 22.05 kHz, so telephony needs resampling to 8 kHz.
- The Hindi repo's use of VoxCPM2-synthesised speech as training data means voice identity/licensing depends on the source recordings; this is undisclosed.

### Gaps
- Hours of audio needed for a new Gepard language: **not published anywhere found**.
- No WER/MOS for the Hindi or Telugu fine-tunes; the Hindi repo's `ANJANA_HANDOFF.md` is gated and unread.
- `gepard_techreport.pdf` / arXiv 2609.04222 and the last ~50k characters of MODEL_GUIDE.md (training, inference, operations chapters) were not read.
- GitHub API access to the repo was not available in this session; GitHub content was read through a summarising fetch tool, so quoted strings from the guides are as relayed by that tool.

---

## 3. Do the earlier licence claims hold?

### Takeaway
"Maya 2 Native (Apache-2.0, 11 Indian languages, streaming)" **holds** (11 Indic + English; Mimi codec adds a CC-BY-4.0 attribution duty). "Indic Parler-TTS (Apache-2.0)" **holds on the card**, with gated access and an unanswered community question about dataset terms. "IndicF5 (MIT)" **holds only as a label**: the HF card says MIT, but the GitHub repo has no LICENSE file, the card does not say whether training started from the CC-BY-NC F5-TTS checkpoint, and the question is open in public issues.

### Cited Findings
- **Maya 2 Native**: "Model weights and inference code are released under Apache-2.0"; supported languages "Assamese, Bengali, English, Gujarati, Hindi, Kannada, Malayalam, Marathi, Odia, Punjabi, Tamil and Telugu"; "streams audio as it is produced"; upstream licences: Qwen3-1.7B-Base Apache-2.0, Kyutai Mimi **CC-BY-4.0**, SpeechBrain ECAPA Apache-2.0 — "Preserve their notices and attribution". Training data is "a mixture of licensed and synthetic speech"; dataset identities and hours are not disclosed — [card](https://huggingface.co/maya-research/maya2-native) [P]
- **Indic Parler-TTS**: metadata `license: apache-2.0`; text "This model is permissively licensed under the Apache 2.0 license"; gated (auto); training data table lists GLOBE 535 h ("CC V1"), IndicTTS 382 h, LIMMITS 568 h, Rasa 288 h (each "CC BY 4.0") — card states total 1,806 h though the rows sum to 1,773 h — [card](https://huggingface.co/ai4bharat/indic-parler-tts) [P via fetch summary], [HF API](https://huggingface.co/api/models/ai4bharat/indic-parler-tts) [P]
- A user asked on the Indic Parler-TTS discussion board (Sept 2026) whether dataset conditions carry over to commercial use of generated audio; unanswered when a third party read it — [sonexlabs blog citing discussion 31](https://www.sonexlabs.com/blog/best-open-source-hindi-tts) [S]
- The IIT Madras IndicTTS database licence (as characterised by the Piper project) is royalty-free and allows selling what you build, but downstream customers "may not resell, sublicense or reverse-engineer it" and the IIT Madras copyright notice must be kept — this differs from the plain "CC BY 4.0" label on the Parler card — [piper1-gpl COMMERCIAL_USE.md](https://github.com/OHF-Voice/piper1-gpl/blob/main/docs/COMMERCIAL_USE.md) [S excerpt]
- **IndicF5**: HF metadata `license: mit`, gated; card thanks the F5-TTS authors "for their invaluable contributions and inspiration" but does not state from-scratch vs fine-tuned — [card](https://huggingface.co/ai4bharat/IndicF5) [P]
- IndicF5 GitHub: no LICENSE file and no licence named in README — [GitHub](https://github.com/AI4Bharat/IndicF5) [P via fetch summary]
- F5-TTS upstream: "Our code is released under MIT License. The pre-trained models are licensed under the CC-BY-NC license due to the training data Emilia, which is an in-the-wild dataset." — [SWivid/F5-TTS](https://github.com/SWivid/F5-TTS) [P via fetch]
- The IndicF5 repo vendors F5-TTS docs listing "F5-TTS Base … Model License cc-by-nc-4.0" — [IndicF5 f5_tts/infer/SHARED.md](https://github.com/AI4Bharat/IndicF5/blob/main/f5_tts/infer/SHARED.md) [S excerpt]
- Open, unanswered-in-excerpt questions: IndicF5 issue #35 "License clarification: base weights and commercial use" (30 Oct 2026) and F5-TTS issue #1341 (2 Nov 2026) — [issue 35](https://github.com/AI4Bharat/IndicF5/issues/35), [issue 1341](https://github.com/SWivid/F5-TTS/issues/1341) [S excerpts]
- A member of the AI4Bharat organisation reportedly wrote in HF discussion #34 that IndicF5 is "completely open for commercial usage" — [sonexlabs blog](https://www.sonexlabs.com/blog/best-open-source-hindi-tts) [S; discussion not opened]
- A dependency point raised in HF discussion #48: the pip `vocos` 0.1.0 package pulls in `encodec` 0.1.1 (CC-BY-NC 4.0); the poster worked around it with an MIT mel-only Vocos implementation — [IndicF5 discussion 48](https://huggingface.co/ai4bharat/IndicF5/discussions/48) [S excerpt]
- Contrast: SPRING Lab's `F5-Hindi-24KHz` explicitly says "trained from scratch" (CC-BY-4.0) — [card](https://huggingface.co/SPRINGLab/F5-Hindi-24KHz) [P]

### Inferences
- Maya 2 Native is the cleanest of the three for commercial deployment: explicit Apache-2.0 on weights and code plus a listed component-licence table. Residual risk is undisclosed training data, not licence text.
- IndicF5 carries real provenance risk for commercial use: the MIT tag and an informal forum reply are the only assurances, against a missing LICENSE file and a silent card on initialisation. Since AI4Bharat itself now steers users to Indic-Speak, there is little reason to take that risk.
- Indic Parler-TTS's Apache-2.0 label is unambiguous for the weights; the IndicTTS dataset's downstream-customer clause is a diligence item if the model is redistributed inside a product sold to third parties.

### Gaps
- Whether IndicF5 was initialised from F5-TTS CC-BY-NC weights: **unverified**; AI4Bharat's replies in HF discussion #34 and GitHub issue #35 were not read directly.
- The IIT Madras IndicTTS licence text itself was not opened.

---

## 4. Hinglish / code-mixed input, numerals, dates, currency, abbreviations; text normalisation tools

### Takeaway
Only a few open models ship a normaliser (Maya 2 Native, Mithi, Magpie, phonon-40m-hi, Murli for Hindi); most others (Indic Parler-TTS, IndicF5, Gepard, Svara, Indic-Mio) need written-form text expanded to words first. Code-mixing in native script + Latin works in Maya 2 Native, Indic-Speak, Indic-Mio, Svara, Veena and rumik-oss 1 by their cards; **Romanised Hinglish ("kal meeting 5 baje hai") is poorly handled by most** and is the specific target of a few small Dec-2026 projects.

### Cited Findings

| Model | Code-mix / Hinglish | Numbers, dates, currency | Source |
|---|---|---|---|
| Maya 2 Native | Samples mix scripts ("refund process", "OTP … resend"); bench categories: code-mix CER 10.60 % (scorer v1) / 3.51 % (v2), heavy code-mix 16.74 % / 4.11 %; limitation: "English words inside Indic sentences vary by voice" | Bundled normaliser `normalise_text(text, lang)` for numbers, currency, dates, times, OTPs, phone numbers, URLs, e-mails in all 12 languages; on by default on servers, `normalize=True` in Python; web addresses remain hard (CER 29.06 %) | [card](https://huggingface.co/maya-research/maya2-native) [P]; [normaliser README](https://github.com/MayaResearch/maya2-native/blob/main/maya3/text/README.md) [S excerpt] |
| Indic-Speak | Core design goal: "English terms, acronyms, and numerals sitting inside an Indic sentence are read in the surrounding voice"; STEM (equations, units, formulae) | claims numerals handled in-model | [card](https://huggingface.co/bodhan-ai/indic-speak) [P] |
| Indic-Mio | "works well for code-mixed sentences" (widget sample mixes Devanagari + English) | not stated | [card](https://huggingface.co/SPRINGLab/Indic-Mio) [P] |
| Svara-TTS | "code-switch aware"; "common patterns work; it's not a deterministic rules engine" | external: Kenpath `indic-text-normalization` | [card](https://huggingface.co/kenpath/svara-tts-v1) [P] |
| Veena | "code-mixed support" (Hindi + English) | not stated | [card](https://huggingface.co/maya-research/Veena) [P] |
| rumik-oss 1 | 22 languages in native **and romanised** forms, code-switched | not stated | [card](https://huggingface.co/rumik-ai/rumik-oss-1) [P] (NC licence) |
| Indic Parler-TTS | — | Third party: "hallucinate[s] badly when the input text contains raw digits" | [indic-tts-preprocess on PyPI](https://pypi.org/project/indic-tts-preprocess) [S] |
| DhVaani | code-switching "wasn't explicitly trained … prosody can be rough at boundaries" | — | [card](https://huggingface.co/ARTPARK-IISc/DhVaani-0.5) [P] |
| Gepard | — | "Gepard has no text frontend" | [NEW_LANGUAGE_GUIDE](https://github.com/nineninesix-ai/gepard-train/blob/main/docs/NEW_LANGUAGE_GUIDE.md) [P via fetch] |
| Magpie Multilingual | — | built-in text normalisation for all 12 languages incl. Hindi | [card](https://huggingface.co/nvidia/magpie_tts_multilingual_357m) [P] |
| phonon-40m-hi | — | runtime normalises numbers, currency, dates, e-mails (`lang=hi`); the Transformers tokenizer path does not | [card](https://huggingface.co/gradium/phonon-40m-hi) [P] |
| Kokoro Hindi | Roman Hinglish CER 42.3 %; raw Hinglish → Kokoro WER 66.76 % | — | [LetsVoice card](https://huggingface.co/alpha-ai/LetsVoice-Hinglish-TTS-0.5B), [Swar-V1 card](https://huggingface.co/shashwatai/Swar-V1) [P] |

Text-normalisation tools:
- **AI4Bharat `indic-numtowords`** — MIT; number-to-words for as, bn, brx, doi, en, gu, hi, kn, ks, kok, mai, ml, mr, mni, ne, or, pa, sa, sat, sd, ta, te, ur — [GitHub](https://github.com/AI4Bharat/indic-numtowords) [S excerpt]
- **AI4Bharat Indic-TTS `TextNormalizer`** (repo MIT): expands short forms, decimals, dates, symbols, numbers; falls back to English num2words + machine translation for unsupported languages — [text.py](https://github.com/AI4Bharat/Indic-TTS/blob/master/inference/src/utils/text.py) [S excerpt]
- **Kenpath `indic-text-normalization`** — WFST-based, 19 languages (same set as Svara); cardinals, ordinals, decimals, fractions, dates, times, telephone numbers, measures, money, URLs/e-mails, Roman numerals, abbreviations, whitelist — [GitHub](https://github.com/Kenpath/indic-text-normalization) [S excerpt; licence not seen]
- **NVIDIA NeMo-text-processing** — Apache-2.0 WFST TN/ITN; Hindi TN support assumed but not confirmed in the excerpt — [GitHub](https://github.com/NVIDIA/NeMo-text-processing) [S excerpt]
- **Indic NLP Library** (Anoop Kunchukuttan) — **GPL-3.0**; script canonicalisation, tokenisation, transliteration/romanisation for Devanagari, Bengali, Oriya, Gujarati, Gurmukhi, Tamil, Telugu, Kannada, Malayalam; it does Unicode/script normalisation, **not** number/date verbalisation — [project page](http://anoopkunchukuttan.github.io/indic_nlp_library) [S excerpt]
- **`indic-tts-preprocess`** (PyPI 0.1.1, Mar 2026) — numbers, years, dates → words for Hindi, Marathi, English — [PyPI](https://pypi.org/project/indic-tts-preprocess) [S excerpt]
- **`altslate/indic-tts-normalizer-small`** — 300M model rewriting written → spoken form in 10 Indian languages (rupees, times, dates, phone numbers, cricket scores) — [HF](https://huggingface.co/altslate/indic-tts-normalizer-small) [S excerpt; licence not seen]
- **Swar-V1** — Apache-2.0, 0.8B Qwen3.5 LoRA that converts Roman Hinglish to mixed script before any TTS; with Kokoro it cut CER 24.64 % → 11.94 % and WER 66.76 % → 31.55 % on 30 sentences — [card](https://huggingface.co/shashwatai/Swar-V1) [P]
- **Hinglish-TTS-Bench** — CC-BY-4.0, 300 sentences (Roman chat, Devanagari + English, mixed script, numbers & dates, brands & acronyms, Indian English); numbers & dates are the worst category for both systems tested (33.0 % and 29.9 % CER) — [dataset](https://huggingface.co/datasets/alpha-ai/Hinglish-TTS-Bench), [LetsVoice card](https://huggingface.co/alpha-ai/LetsVoice-Hinglish-TTS-0.5B) [P]
- Practitioner note (hosted Sarvam Bulbul v3, for comparison): moving prompts from Latin-transliterated Hindi to Devanagari fixed mispronunciations — [project milestones log](https://github.com/Nuraveda-Labs/echo/blob/main/MILESTONES.md) [S]

### Inferences
- In a Pipecat pipeline, put a deterministic normaliser between the LLM and TTS (or prompt the LLM to emit native-script, fully verbalised text) unless using Maya 2 Native's server, which normalises by default. Indic NLP Library's GPL-3.0 licence matters if it is linked into a proprietary service; `indic-numtowords` (MIT) is the safer building block.
- Instructing the LLM to write Hindi in Devanagari with English words in Latin (not Roman Hinglish) matches what the open models were trained on.

### Gaps
- No systematic cross-model test of numerals/dates/currency in Indic scripts exists beyond Maya's own bench6k and the 300-sentence Hinglish-TTS-Bench (two models).
- Licences of Kenpath's normaliser and altslate's model were not verified. NeMo Hindi TN coverage not confirmed.

---

## 5. Streaming, time-to-first-audio, concurrency, and 8 kHz telephony

### Takeaway
Among open Indic models only **Maya 2 Native** publishes streaming TTFA *and* concurrency (224 streams on one H100, TTFA p50 111 ms); Gepard publishes comparable engine numbers but not for Indic languages. **No open Indic model outputs 8 kHz natively** — all are 22.05/24/44.1 kHz and need resampling, whereas hosted Sarvam Bulbul and Maya Calyx offer native 8 kHz / μ-law.

### Cited Findings

| Model | Native streaming? | TTFA | RTF / throughput | Concurrency | Output rate | Source |
|---|---|---|---|---|---|---|
| Maya 2 Native | Yes (80 ms frames; WS + HTTP) | ~14 ms single stream (H100); 111/134/242 ms p50/p90/p99 at 224 streams | 0.13 single; 0.68 p50 per stream at full load; 323 s audio/s aggregate | 224 streams on H100 NVL 95 GB; memory 7.7 GB (1 seat) → 15.8 GB (32 seats) | 24 kHz PCM | [card](https://huggingface.co/maya-research/maya2-native) [P] |
| Gepard 1.0/1.1 (no official Indic) | Yes (vLLM) | ~50 ms (RTX 5090); ~46 ms single-stream in guide | ~25× real time single; ~200× aggregate at 256 streams; optimal 64–128 streams/GPU | up to 256 on 96 GB GPU | 22.05 kHz | [card](https://huggingface.co/nineninesix/gepard-1.1) [P]; [MODEL_GUIDE](https://github.com/nineninesix-ai/gepard-train/blob/main/docs/MODEL_GUIDE.md) [P via fetch] |
| Veena | not documented in card | "<80 ms" H100, ~120 ms A100, ~200 ms RTX 4090 | RTF 0.05 | ~170k tokens/s on 8×H100 | 24 kHz | [card](https://huggingface.co/maya-research/Veena) [P] |
| Indic-Speak | not described | "~200 ms" | — | — | 24 kHz | [card](https://huggingface.co/bodhan-ai/indic-speak) [P] |
| Indic-Mio | via vLLM / MioTTS-Inference | — | "<0.1 RTF" | — | 44 kHz (card) | [card](https://huggingface.co/SPRINGLab/Indic-Mio) [P] |
| Svara-TTS v1 | Orpheus-style token streaming possible | not published | not published | — | 24 kHz | [card](https://huggingface.co/kenpath/svara-tts-v1) [P] |
| Orpheus Hindi | yes | ~200 ms (→ ~100 ms with input streaming), family claim | — | — | 24 kHz | [card](https://huggingface.co/canopylabs/3b-hi-ft-research_release) [P] |
| Indic Parler-TTS | via parler-tts streamer | parler-tts guide claims <0.5 s on a modern GPU [S]; a community Pipecat server claims "~200 ms TTFAC" [S] | 2.1× slower than real time on T4 at defaults [S] | — | 44.1 kHz | [sonexlabs](https://www.sonexlabs.com/blog/best-open-source-hindi-tts), [narsimhaReddyJuspay/tts](https://github.com/narsimhaReddyJuspay/tts), [ragleap issue](https://github.com/ragleap/ragleap-core/issues/757) |
| IndicF5 / Sooktam 2 | No (flow matching, whole utterance) | = full generation time; user report 2–3 s per 10 words [S] | — | — | 24 kHz | [sonexlabs](https://www.sonexlabs.com/blog/indic-tts-benchmark-phone-line) [S] |
| Mithi v1 Flash | sentence-level only | — | CPU ~0.4–1.1× real time (3–8 s per 7 s audio) | — | 24 kHz | [card](https://huggingface.co/Oomni/mithi-v1-flash) [P] |
| phonon-40m-hi (NC) | yes, CPU | — | real time on laptop CPU | — | 24 kHz | [card](https://huggingface.co/gradium/phonon-40m-hi) [P] |
| VoXtream3 (NC) | full-stream (text in word by word) | 20 ms first packet | >10× real time on RTX 3090 | — | — | [card](https://huggingface.co/herimor/voxtream3) [P] |
| VoxCPM2 (Hindi only) | yes | — | RTF ~0.30 (4090), ~0.13 Nano-vLLM | — | 48 kHz | [card](https://huggingface.co/openbmb/VoxCPM2) [P] |
| ZONOS3-Mini | yes (SGLang-Omni) | not extracted | real time on phones/laptops | — | 44.1 kHz | [card](https://huggingface.co/Zyphra/ZONOS3-Mini) [P] |
| drama-3 (restricted licence) | yes | <100 ms single stream (H200) | RTF 0.80 at 64 streams | 256 streams tested | — | [card](https://huggingface.co/fishaudio/drama-3) [P] |

Telephony / integration:
- Maya's Pipecat docs: "Maya Calyx supports HTTP audio at 8, 16, and 24 kHz, with PCM or G.711 mu-law encoding. **Maya 2 Native produces 24 kHz PCM**." `MayaTTSService` (WebSocket, interruption-aware) and `MayaHttpTTSService` target Maya's **hosted API** — [Pipecat docs](https://docs.pipecat.ai/api-reference/server/services/tts/maya) [S excerpt]
- Maya 2 Native card: the Pipecat integration "documents the hosted Maya API; check its current supported interfaces before using it with a self-hosted server"; latency figures "do not establish public internet or telephone latency" — [card](https://huggingface.co/maya-research/maya2-native) [P]
- Community wrappers around Indic Parler-TTS downsample 44.1 kHz → 8 kHz for Asterisk/G.711 (VEXYL-TTS) or expose `sample_rate` 8000–48000 with μ-law/A-law and a Pipecat `TTSService` subclass (narsimhaReddyJuspay/tts) — [vexyl-tts](https://github.com/vexyl-ai/vexyl-tts), [tts](https://github.com/narsimhaReddyJuspay/tts) [S]
- A third-party review states none of the open Indic model cards it checked (Indic Parler-TTS, IndicF5, Sooktam-2) documents a streaming mode, and that it found "no public measurement, with a method you can repeat, of an open Indic model reaching first audio in 300 ms" (written before/without Maya 2 Native) — [bolcho](https://bolcho.pro/blog/on-prem-speech-to-text-tts-indian-languages), [sonexlabs](https://www.sonexlabs.com/blog/indic-tts-benchmark-phone-line) [S]
- Commercial comparison (Deccan "VoxClash Blink" TTFA medians, Hindi): Murf Falcon 2.1 124 ms, ElevenLabs v4 Turbo 155 ms, Cartesia Sonic 3.5 192 ms, Sarvam Bulbul v4 Flash 287 ms, Bulbul v3 309 ms, ElevenLabs v3 756 ms — [Deccan benchmarks](https://benchmarks.deccan.ai/reports/voxclash-blink.html) [S excerpt]
- Practitioner report (hosted): requesting native 8 kHz from Sarvam Bulbul v3 "skips the 24k→8k resample that was the root cause of 'sounds like a bot'" — [milestones log](https://github.com/Nuraveda-Labs/echo/blob/main/MILESTONES.md) [S, single anecdote]
- Human telephony-band eval (Josh Talks, 11,902 votes): Bulbul V3 wins 60.1 % vs ElevenLabs v3 and 57.7 % vs Sonic 3; no open model included in the excerpt — [Josh Talks](https://evals.ai.joshtalks.com/blog/indic-tts-evaluation-bulbul-v3-vs-others) [S excerpt]

### Inferences
- Self-hosted Maya 2 Native's published single-stream TTFA (~14 ms) and loaded p50 (111 ms) are in or below the range of hosted commercial APIs measured over the network (124–309 ms), but the figures come from different setups and are not comparable like-for-like.
- For a Pipecat build, a self-hosted Maya 2 Native needs either a small custom `TTSService` against its `WS /v1/tts/stream` or use of Pipecat's OpenAI-compatible TTS service pointed at `/v1/audio/speech`; the maintained `pipecat-maya` package is for the hosted API. Telephony serializers in Pipecat (Twilio/Plivo/Exotel etc.) will resample 24 kHz → 8 kHz μ-law; listen-test on the phone path because no open model was trained for narrowband.
- Flow-matching models (IndicF5, Sooktam 2, DhVaani) are structurally whole-utterance; they can only be "streamed" sentence by sentence.

### Gaps
- No published TTFA/concurrency for Svara, Indic-Mio, Indic-Speak (beyond "~200 ms") or ZONOS3-Mini on Indic text.
- No measurement of any open Indic model after 8 kHz μ-law conversion; no open model with native 8 kHz output was found.
- Whether Pipecat's built-in OpenAI TTS service works unmodified against Maya's local endpoint was not tested.

---

## 6. Benchmarks and listening tests for Indic TTS vs commercial systems

### Takeaway
Several human-preference arenas for Indian languages appeared in 2026 (AI4Bharat SpeechArenaBench, VoiceArena, Karya MicCheck, Deccan VoxClash, Josh Talks), but they are dominated by commercial systems; the **only open models with human-rated placements are IndicF5 (last of 7 in AI4Bharat's arena), Indic Parler-TTS (in Karya's MOS study and one small academic study) and Maya 2 Native (VoiceArena Hindi, ahead of Sarvam Bulbul V3 and behind Cartesia Sonic-3.6 in the real-time view)**.

### Cited Findings
- **AI4Bharat "Preferences of a Voice-First Nation" / SpeechArenaBench** (Interspeech 2026; dataset MIT, gated): 5,357 sentences, 10 languages (bn, gu, hi, kn, ml, mr, or, ta, te, ur), 16 domains, 1,915 native listeners, 120K+ pairwise comparisons. Bradley-Terry leaderboard: Gemini 2.5 Pro TTS 1128.53 (70 % win), ElevenLabs v3 1056.28, Sonic 3 1050.83, Bulbul v3 Beta 1021.91, Speech 2.8 HD 993.94 (2 langs), GPT-4o-mini TTS 942.76, **Indic F5 805.75 (19 % win rate, 10 langs)** — [paper](https://www.isca-archive.org/interspeech_2026/anand26b_interspeech.pdf), [dataset](https://huggingface.co/datasets/ai4bharat/SpeechArenaBench), [site](https://voice-first-nation.netlify.app/) [P excerpts]
- **VoiceArena Hindi (real-time only, 3 Nov 2026, as reproduced on Maya's card)**: Sonic-3.6 1094 ±13; **Maya-2-Native 1047 ±11 (rank interval 2–4)**; Sonic-3.5 1035; Smallest Lightning 3.1 Pro 1024; Murf Falcon 2 1021; Sonic-3 961; Sarvam Bulbul-V3 957; xAI Grok TTS 890; Azure Dragon HD Omni 855. In the all-model Hindi view Maya-2-Native is #7 (interval 5–10). VoiceArena dates the entry to July 2026 and does not identify the checkpoint — [Maya 2 Native card](https://huggingface.co/maya-research/maya2-native) [P for the card; leaderboard itself not confirmed — live page rendered empty]
- **Karya MicCheck** (listening studies Sept–Oct 2026): 9 languages (bn, gu, hi, Indian English, ml, or, ta, te, ur), 570+ native evaluators, >70,000 judgements, Bradley-Terry comparative study + 6-dimension MOS study of 7 systems (top five commercial + Gnani + **AI4Bharat Indic Parler-TTS**); "Cartesia, Google Gemini and ElevenLabs lead overall". Indic Parler-TTS's score was not visible in the fetched page — [Karya](https://www.karya.in/evals/miccheck) [P via fetch summary]
- **Deccan VoxClash** (Hindi head-to-head win rates, commercial only): Cartesia Sonic 3.6 and ElevenLabs v4 lead; Sarvam Bulbul v4 Flash tenth of the top ten — [Deccan](https://benchmarks.deccan.ai/reports/voxclash.html) [S excerpt]
- **Josh Talks human eval**: telephony band (11,902 votes) Bulbul V3 top; full band (32,000+ votes) ElevenLabs v3 leads at 59.2 % win rate — [Josh Talks](https://evals.ai.joshtalks.com/blog/indic-tts-evaluation-bulbul-v3-vs-others) [S excerpt]
- **PSP accent benchmark** (arXiv 2604.25476, Apr 2026; hi/te/ta pilot sets): Indic-first systems (Sarvam Bulbul, Indic Parler-TTS) beat ElevenLabs v3 and Cartesia Sonic-3 on per-phoneme dimensions, especially Telugu and Tamil; retroflex collapse grows Hindi ~1 % → Telugu ~40 % → Tamil ~68 %; Hindi FAD: Sarvam 211.8, ElevenLabs 227.5, Indic Parler 248.4, Cartesia 267.4; Cartesia's FAD worsens 51 % from Hindi to Tamil while Parler's improves 6 % — [arXiv](https://arxiv.org/html/2604.25476) [P excerpt]
- **Spashta Audio-Bench** (Interspeech 2026): open models only; see §1C — [paper](https://www.isca-archive.org/interspeech_2026/dutta26_interspeech.pdf) [P excerpt]
- **IndicVoices-R** paper (NeurIPS 2024 D&B) evaluates fine-tuning data rather than systems: fine-tuning on IndicVoices-R gives NORESQA 3.64 / S-SIM 88.18 vs IndicTTS 3.83 / 78.93 — [paper](https://proceedings.neurips.cc/paper_files/paper/2024/file/7dfcaf4512bbf2a807a783b90afb6c09-Paper-Datasets_and_Benchmarks_Track.pdf) [P excerpt]
- **Rasa** (Interspeech 2024): "just 1 hour of neutral and 30 minutes of expressive data can yield a Fair system as indicated by MUSHRA scores" — [GitHub](https://github.com/AI4Bharat/Rasa) [S excerpt]
- Maker-run automated benchmarks: Maya bench6k (§1A), Sooktam 2 on IndicVoices-R test (§1A), rumik-oss-bench (WER/CER, 15 languages, IndicConformer), Hinglish-TTS-Bench (§4).

### Inferences
- On human preference, older open models trail commercial systems by a wide margin (IndicF5: 19 % win rate). Maya 2 Native is the first open-weight model reported to sit inside the commercial pack for Hindi, but the only evidence is one arena, Hindi only, relayed through the maker's card.
- Automated metrics disagree with each other and with listeners (Parler: highest pMOS, poor ASR-WER; ASR-judge CER for code-mix dropped from 10.6 % to 3.5 % purely from a scorer change), so vendor WER/CER/MOS tables should not be used to rank models across cards.
- Accent fidelity for Dravidian languages (retroflexes) is a differentiator where Indic-trained models can beat global commercial ones even with worse WER.

### Gaps
- No arena or listening test covers Svara-TTS, Indic-Mio, Indic-Speak, Sooktam 2, Mithi or ZONOS3-Mini. No benchmark covers Gepard in any Indian language.
- Karya's per-system scores and VoiceArena's live table (and its Tamil/Telugu/Gujarati/Indian-English boards) could not be read. The Hindi audiobook workshop paper's sample size was not checked.

---

## 7. Openly licensed Indic TTS training datasets

### Takeaway
The core open corpora — IndicVoices-R, Rasa, SYSPIN, Svarah — are CC-BY-4.0 (commercial use with attribution); the long-standing IIT Madras IndicTTS database has a custom licence with downstream-customer restrictions that is often mislabelled as CC-BY.

### Cited Findings

| Dataset | Maker | Content | Licence | Notes | Verif. |
|---|---|---|---|---|---|
| **IndicVoices-R** | AI4Bharat (NeurIPS 2024 D&B) | 1,700+ h, 22 languages, 10k+ speakers; ASR data restored to TTS quality | **CC-BY-4.0** (HF metadata, GitHub LICENSE, paper) | gated on HF; used by IndicF5, Sooktam 2 eval, VoXtream3, Voxtral voices | [P] [HF API](https://huggingface.co/api/datasets/ai4bharat/indicvoices_r), [GitHub](https://github.com/AI4Bharat/IndicVoices-R) |
| **Rasa** | AI4Bharat (Interspeech 2024) | Expressive TTS; ≥20 h per speaker, target M+F voice for each of 22 languages; 6 Ekman emotions + styles | **CC-BY-4.0** | gated on HF; updated Jun 2026 | [P] [HF API](https://huggingface.co/api/datasets/ai4bharat/Rasa); [S] [dataset card excerpt](https://huggingface.co/datasets/ai4bharat/Rasa) |
| **IndicVoices** (parent ASR corpus) | AI4Bharat | natural speech, 22 languages | CC-BY-4.0 | — | [P] [HF API](https://huggingface.co/api/datasets/ai4bharat/IndicVoices) |
| **SYSPIN** | IISc Bengaluru (SPIRE Lab) | studio-recorded TTS data, 9 Indian languages | **CC-BY-4.0** plus site Terms of Use (click-through) | source of LIMMITS challenge data | [S] [vaani.iisc.ac.in](https://vaani.iisc.ac.in/dataset/syspindataset), [terms PDF](https://ee.iisc.ac.in/limmitsdataset/SYSPIN-Dataset-Terms.pdf) |
| **LIMMITS** ('23/'24/'25 challenge data) | IISc + partners | 568 h used by Indic Parler-TTS | Listed as "CC BY 4.0" on the Indic Parler-TTS card; terms PDF hosted under `limmitsdataset/` references CC-BY-4.0 | exact per-release terms not opened | [P] Parler card; [S] terms PDF |
| **IndicTTS database** | IIT Madras (DON Lab) | 13+ languages, studio M/F speakers; 382 h used by Indic Parler-TTS | **Custom IIT Madras licence**: royalty-free; you may own/sell what you build, but your customers may not resell, sublicense or reverse-engineer; keep copyright notice (per Piper docs). Labelled "CC BY 4.0" on the Indic Parler-TTS card — **conflict** | SPRINGLab re-hosts subsets on HF (e.g. `SPRINGLab/IndicTTS-Hindi`, no licence in metadata) | [S] [Piper COMMERCIAL_USE.md](https://github.com/OHF-Voice/piper1-gpl/blob/main/docs/COMMERCIAL_USE.md); [P] [HF API](https://huggingface.co/api/datasets/SPRINGLab/IndicTTS-Hindi); contradicted by [Parler card](https://huggingface.co/ai4bharat/indic-parler-tts) |
| **Svarah** | AI4Bharat | Indian-accented English (ASR benchmark; useful for accent eval) | **CC-BY-4.0** (card text; HF metadata field empty) | 1.1 GB | [S] [dataset card excerpt](https://huggingface.co/datasets/ai4bharat/Svarah) |
| **SPICOR** | IISc | Indian English TTS corpus (used by Svara, Indic-Mio) | not verified | — | [U] |
| **GLOBE** | — | 535 h English global accents (used by Indic Parler-TTS) | "CC V1" per Parler card (i.e. CC0-style) | — | [P] Parler card only |
| **Kathbath** | AI4Bharat | read speech ASR, 12 languages | CC-BY-4.0 | ASR-grade audio | [P] [HF API](https://huggingface.co/api/datasets/ai4bharat/Kathbath) |
| **Google crowdsourced Indic TTS sets** (OpenSLR) | Google | kn, ml, mr, ne (+ others) multi-speaker | CC-BY-SA-4.0 (per Piper docs) | basis of commercial-OK Piper voices | [S] [Piper docs](https://github.com/OHF-Voice/piper1-gpl/blob/main/docs/COMMERCIAL_USE.md) |
| **SpeechArenaBench** | AI4Bharat | 5,357 eval sentences + system audio + preference votes, 10 languages | MIT (HF metadata), gated | evaluation, not training | [P] [HF API](https://huggingface.co/api/datasets/ai4bharat/SpeechArenaBench) |
| **Hinglish-TTS-Bench** | Alpha AI | 300 test sentences | CC-BY-4.0 | evaluation | [P] [HF API](https://huggingface.co/api/datasets/alpha-ai/Hinglish-TTS-Bench) |
| **ViuAI/Murli-Hindi-Corpus** | ViuAI | 140.18 h, 396 speakers Hindi | not verified | — | [U] (mentioned on [Murli card](https://huggingface.co/ViuAI/Murli-V1.7)) |

- Data scale used by open models: IndicF5 1,417 h; Indic Parler-TTS 1,806 h (card total); Svara "2000+ hours", ~50 speakers; Indic-Mio trained <6 h on one A6000 Ada; LetsVoice Hinglish used 19.6 h of Rasa Hindi in ~80 min on a 6 GB laptop GPU; bhili-tts used 10 h — respective cards [P]

### Inferences
- A commercially clean Indic fine-tuning set can be assembled from IndicVoices-R + Rasa + SYSPIN (all CC-BY-4.0, attribution required). IndicTTS should be reviewed separately before use in a product redistributed to customers.
- Rasa (per-speaker ≥20 h, studio quality, emotions) is the natural seed for a single-voice Gepard/Orpheus-style LoRA; IndicVoices-R supplies speaker diversity for zero-shot cloning but is restored ASR audio.

### Gaps
- IIT Madras IndicTTS licence text, LIMMITS per-year terms, SPICOR licence and GLOBE's exact licence were not read from primary pages.
- Hours per language for each dataset were not tabulated.
