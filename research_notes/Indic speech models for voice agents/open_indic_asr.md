# Open-source / open-weight ASR for Indic languages (as of 25 Dec 2026)

Verification legend used on every row/fact:
- **[P]** = checked this session against the primary source (Hugging Face model card / HF API metadata / maker's GitHub / maker's paper or docs).
- **[S]** = secondary source only (leaderboard mirror, third-party blog, another vendor's card quoting the number).
- **[U]** = could not be verified this session (stated so explicitly; do not treat as fact).

All WER numbers are **vendor-run unless marked independent**. Numbers from different benchmarks / normalisers / metrics (WER vs OIWER vs WER_SCRIBE) are **not comparable with each other**.

---

## 1. What are the leading open Indic ASR models and how do they rank?

### Takeaway
The field changed sharply in 2026: the most accurate open-weight Indic ASR is now **Indic-Transcribe Core/Flex (Bodhan AI + AI4Bharat, Aug 2026, 1.2B, 25–27 languages)**, but it is offline/buffered and under a custom licence that needs written approval to host it as an API for third parties. For a **real-time cascaded agent**, the true-streaming open options are **NVIDIA Nemotron 3.5 ASR Streaming 0.6B (Hindi only among Indic languages, OpenMDW-1.1)** and its Hindi fine-tunes, and **ARTPARK-IISc SraVaani-1.0-live / 0.5-live (MIT, ~20 scheduled languages, cache-aware streaming)**; AI4Bharat's IndicConformer (MIT, 22 languages) is now explicitly superseded by its own makers, and vanilla Whisper is poor on Hindi.

### Cited Findings

#### 1a. Master catalog (self-hostable models)

| # | Model | Maker | Release | Licence / commercial use | Indic languages | Architecture / size | Streaming? | Weights | Verif. |
|---|---|---|---|---|---|---|---|---|---|
| 1 | **Indic-Transcribe Core** | Bodhan AI / AI4Bharat | HF repo created 2026-08-19; blog 8 Sep 2026 | **Indic Open Model License v1.0** (custom). Commercial use + self-hosting free; **hosting as an API/service for third parties needs Bodhan's written approval** (exempt: nonprofit/gov/academic, or if you publish an equally capable open version within 90 days); derivatives must carry same licence; separate licence above 500M MAU or $250M revenue; base model canary-1b-v2 licence also applies. Card: "ready for commercial use". HF gated (auto). | 25: Indian English + 22 scheduled (as, bn, brx, doi, gu, hi, kn, ks, kok, mai, ml, mni, mr, ne, or, pa, sa, sat, sd, ta, te, ur) + Bhojpuri + Bhili | NVIDIA Canary AED: FastConformer encoder (32 layers, 811M) + Transformer decoder (24 layers, 419M) = 1.2B; 4.6 GB ckpt; base `nvidia/canary-1b-v2` | **No** (offline; ≤30 s clips, refuses >45 s single pass). Makers' blog lists real-time streaming as future work. A buffered websocket server exists (see §3/§5) | [HF](https://huggingface.co/bodhan-ai/indic-transcribe-core) | [P] |
| 2 | **Indic-Transcribe Flex** | Bodhan AI / AI4Bharat | HF repo created 2026-08-07 | Same Indic Open Model License v1.0 | 27: above + Chhattisgarhi, Haryanvi (Hindi dialects) | Same 1.2B Canary; 3 output modes: native script / mixed script with ITN (English + digits in Latin) / romanized | No (same as Core) | [HF](https://huggingface.co/bodhan-ai/indic-transcribe-flex) | [P] |
| 3 | **Nemotron 3.5 ASR Streaming 0.6B** (`nemotron-3.5-asr-streaming-0.6b`) | NVIDIA | HF 4 Jun 2026 | **OpenMDW-1.1**; card: "This model is ready for commercial use." Not gated. | **Hindi (hi-IN) only**; no Bengali/Tamil/Telugu etc. (40 language-locales total; 32 transcribe out of the box, 8 "adaptation-ready") | Cache-aware FastConformer (24 layers) + RNN-T + language-ID prompt; 600M | **Yes, native** (cache-aware; chunk 80/160/320/560/1120 ms selectable at runtime; `target_lang=auto` language detection) | [HF](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b) | [P] |
| 4 | **Nemotron 3.5 ASR Hindi fine-tune** (`zencastr/nemotron-3.5-asr-streaming-0.6b-hindi`) | Zencastr | Dec 2026 (HF last modified 2026-12-18) | **Indic Open Model License v1.0** (inherits because training transcripts were selected with Indic-Transcribe Core as teacher) | Hindi only (fine-tune loses other languages) | Same 600M streaming RNN-T; noisy-student on 15,252 h kept from a 32,843 h pool of Hindi podcast conversations | **Yes** (same 80–1120 ms look-aheads; NeMo or NeMo-Speech.cpp `--stream`) | [HF](https://huggingface.co/zencastr/nemotron-3.5-asr-streaming-0.6b-hindi) | [P] |
| 5 | **SraVaani 1.5** | ARTPARK @ IISc (Vaani project) | HF created 2026-12-09 | **MIT** (HF metadata); gated (auto) | 67 languages/dialects incl. all 22 scheduled + English + 44 non-scheduled (Bhojpuri, Chhattisgarhi, Awadhi, Marwari, Tulu, Mizo…) | FastConformer + hybrid TDT-CTC, ~458M; FP16 TorchScript export (~940 MB); needs only torch+transformers+sentencepiece (no NeMo) | No (offline). Code-switched output: English words in Latin script | [HF](https://huggingface.co/ARTPARK-IISc/SraVaani-1.5) | [P] |
| 6 | **SraVaani-1.0-live** | ARTPARK @ IISc | HF created 2026-12-09 | MIT (HF metadata); gated (auto) | 65 languages/dialects; scheduled: as, bn, brx, doi, gu, hi, kn, kok, mai, ml, mni, mr, ne, or, pa, sa, sat, sd, ta, te (+English). **No Urdu/Kashmiri** in list | Cache-aware FastConformer + TDT (greedy), ~475M (encoder 433M); TorchScript | **Yes, native**: one checkpoint, 4 look-aheads (1040 / 480 / 80 / 0 ms) + offline, switchable at runtime; partial transcripts per chunk | [HF](https://huggingface.co/ARTPARK-IISc/SraVaani-1.0-live) | [P] |
| 7 | **SraVaani-0.5-live** | ARTPARK @ IISc | HF created 2026-07-16 | MIT (HF metadata); gated (auto) | 63 languages/dialects; "Not supported: Urdu and Kashmiri" | Cache-aware FastConformer + CTC head (~430M base); TorchScript | **Yes** (same 4 look-aheads). Card: "real-time-safe on CPU, >60× faster than real-time on a single GPU" | [HF](https://huggingface.co/ARTPARK-IISc/SraVaani-0.5-live) | [P] |
| 8 | **SraVaani 1.0** | ARTPARK @ IISc | HF created 2026-02-02; paper arXiv 2608.08235 (Aug 2026) | MIT (HF metadata) | 65 languages/dialects | FastConformer TDT-CTC ~430M, FP16 ~900 MB; pretrained on 31,255 h Vaani (105 languages) + audio-image alignment; fine-tuned on ~31,270 h | No (offline) | [HF](https://huggingface.co/ARTPARK-IISc/SraVaani-1.0) | [P] |
| 9 | **IndicConformer 600M multilingual** | AI4Bharat (IIT Madras) | HF created 2025-03-15 (**superseded**) | **MIT** (card text + HF metadata + GitHub); gated (auto) on HF | 22 scheduled languages (as, bn, brx, doi, gu, hi, kn, kok, ks, mai, ml, mni, mr, ne, or, pa, sa, sat, sd, ta, te, ur) | Multilingual Conformer hybrid CTC + RNN-T, 600M; shipped as ONNX assets with HF `trust_remote_code` wrapper; also `.nemo` | **No streaming documented** (neither card nor GitHub mention streaming/cache-aware). Segment/offline | [HF](https://huggingface.co/ai4bharat/indic-conformer-600m-multilingual), [GitHub](https://github.com/AI4Bharat/IndicConformerASR) | [P] |
| 10 | **IndicConformer per-language "large"** (e.g. `indicconformer_stt_hi_hybrid_ctc_rnnt_large`) | AI4Bharat | HF created 2024-09-05 (**dated**) | MIT (HF metadata); gated (auto) | 22 separate monolingual models | Hybrid CTC-RNNT Conformer "large" `.nemo`; needs AI4Bharat NeMo fork (`nemo-v2` branch). Size per model not stated in primary sources ([U]: commonly cited as ~120–130M) | No | [HF](https://huggingface.co/ai4bharat/indicconformer_stt_hi_hybrid_ctc_rnnt_large), [GitHub](https://github.com/AI4Bharat/IndicConformerASR) | [P] |
| 11 | **IndicWhisper** (Vistaar) | AI4Bharat | 2023 (**dated**; arXiv 2305.15386 [U: year not on repo page]) | **MIT** — "applies to all the fine-tuned language models" | 12: bn, gu, hi, kn, ml, mr, or, pa, sa, ta, te, ur (one model per language) | Whisper fine-tunes on Vistaar-train (10,700+ h); Hindi path name suggests whisper-medium ([U] exact size) | No (Whisper; segment-based) | [GitHub](https://github.com/AI4Bharat/vistaar) | [P] |
| 12 | **IndicWav2Vec (Hindi)** | AI4Bharat | 2022 (**dated**) | HF metadata: **apache-2.0**; gated (auto) | Hindi (other per-language models exist) | wav2vec 2.0 CTC | No (CTC, can be chunked; no partials tooling) | [HF](https://huggingface.co/ai4bharat/indicwav2vec-hindi) | [P] licence/date only |
| 13 | **Koyal Indic 600M** (`koyal-indic-600m-1.0`) | Adalat AI | HF created 2026-09-17 | **OpenMDW-1.1**; gated (auto) | hi, kn, ml, te | Nemotron-3.5 cache-aware FastConformer encoder + new prompt-conditioned RNN-T decoder + new 6,000-token tokenizer; ~600M; NeMo ≥ 3.0.0 | **Dual-mode**: offline + cache-aware streaming (1040/480/240/0 ms). Caveat on card: reported streaming numbers are "streaming-masked full-utterance decodes, not chunk-wise cache-aware inference" | [HF](https://huggingface.co/adalat-ai/koyal-indic-600m-1.0) | [P] |
| 14 | **Koyal 120M monolingual** (`koyal-{hi,kn,ml,te,ta}-120m-1.0`, + ONNX exports) | Adalat AI | HF created 2026-09-08 (ta ONNX 2026-12-22) | **CC-BY-4.0**; gated (auto) | hi, kn, ml, te (+ta ONNX) | Conformer hybrid TDT-CTC ~120M (~0.5 GB), warm-started from AI4Bharat MahaDhwani SSL encoder (279K h, 22 languages) | **Offline only** (card: Conformer, cache-aware recipes do not apply) | [HF](https://huggingface.co/adalat-ai/koyal-hi-120m-1.0) | [P] |
| 15 | **Nemotron 3.5 Transcribe 30B-A4B** | NVIDIA | build.nvidia.com 28 Oct 2026 | OpenMDW-1.1; "ready for commercial or non-commercial use" | hi ("Leading"), bn, mr, ta, te ("Supported, may need fine-tuning"); code-switching ticked for all five | Speech-LLM, hybrid MoE, ~4.3B active params of ~30B+; BF16/FP8/NVFP4/GGUF | **Offline only** (card: "offline speech and audio model") — second-pass / post-call use | [HF](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B) | [P] |
| 16 | **Qwen3-ASR 1.7B / 0.6B** | Alibaba Qwen | Jan 2026 | **Apache-2.0** | **Hindi only** among Indic (30 languages + 22 Chinese dialects) | Speech-LLM (Qwen3-Omni based) | Streaming inference supported **only via vLLM backend** (no batch / timestamps in streaming mode) | [HF](https://huggingface.co/Qwen/Qwen3-ASR-1.7B) | [P] |
| 17 | **Rumble-2-Flash** | Reson8 | Oct–Nov 2026 | Apache-2.0 | hi, bn (45 languages) | Fine-tune of Qwen3-ASR-0.6B, 0.5B; Transformers + vLLM | Not stated on card | [HF](https://huggingface.co/Reson8/Rumble-2-Flash) | [P] |
| 18 | **Voxtral Mini 4B Realtime 2602** | Mistral | Feb 2026 | Apache-2.0 | **Hindi only** among Indic (13 languages) | Streaming speech-LLM (~4B); vLLM Realtime API only; ≥16 GB GPU | **Yes** (configurable delay, 480 ms recommended) | [HF](https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602) | [P] |
| 19 | **Whisper large-v3 / large-v3-turbo** | OpenAI | 2023 / Oct 2024 (**dated**) | turbo: **MIT** on HF card [P]; large-v3 licence not re-fetched this session [U] | 99 languages incl. hi, bn, ta, te, mr, gu, kn, ml, pa, ur, as, ne, sd, sa | Enc-dec transformer 1.55B / 809M | No (30 s windows; needs wrapper) | [HF turbo](https://huggingface.co/openai/whisper-large-v3-turbo) | [P] turbo |
| 20 | **Whisper-Hindi2Hinglish Apex / Prime / Swift** | Oriserve | Apex 2025-10-29; Prime 2025; Swift Feb 2025 | Apex: **apache-2.0** (HF metadata) [P]; Prime/Swift licence [U] | Hindi → **romanized Hinglish (Latin script) output** | Apex: fine-tune of whisper-large-v3-turbo; Swift: whisper-base; ~700 h noisy Indian-accented Hindi | No (Whisper) | [Apex](https://huggingface.co/Oriserve/Whisper-Hindi2Hinglish-Apex), [Prime](https://huggingface.co/Oriserve/Whisper-Hindi2Hinglish-Prime), [Swift](https://huggingface.co/Oriserve/Whisper-Hindi2Hinglish-Swift) | [P] |
| 21 | **Trelis whisper-hinglish-preview** | Trelis | Jun 2026 (research preview) | Apache-2.0 | Hindi, English, Hinglish; **mixed native scripts** (Devanagari + Latin) via a dedicated code-switch token | Whisper-large-v3, built on ARTPARK `whisper-large-v3-vaani-hindi` | No (Whisper) | [HF](https://huggingface.co/Trelis/whisper-hinglish-preview) | [P] |
| 22 | **ARTPARK whisper-large-v3-vaani-hindi** | ARTPARK @ IISc | 2025 | Apache-2.0 | Hindi | Whisper-large-v3 fine-tuned on ~718 h (Vaani, Gramvaani, IndicVoices, FLEURS, IndicTTS, Common Voice) | No | [HF](https://huggingface.co/ARTPARK-IISc/whisper-large-v3-vaani-hindi) | [P] |
| 23 | **shunyalabs/zero-stt-hinglish** | Shunya Labs | Dec 2026 (last modified) | **OpenRAIL** (use-restricted; check terms) | Hinglish, mixed-script output | Whisper-medium post-trained on Vaani + proprietary; "lighter version" of their commercial Horizon Code-Switch | No | [HF](https://huggingface.co/shunyalabs/zero-stt-hinglish) | [P] |
| 24 | **vasista22/whisper-hindi-large-v2** (+ small/medium; other languages in same family) | Vasista Lodagala (IIT Madras SPRING lab; MeitY Bhashini-funded) | Apr 2023 (**dated**) | Apache-2.0 | Hindi (family also covers other Indic languages [U]) | Whisper-large-v2 fine-tune on GramVaani, ULCA, FLEURS | No | [HF](https://huggingface.co/vasista22/whisper-hindi-large-v2) | [P] |
| 25 | **collabora/faster-whisper-small-hindi** | Collabora | May 2025 | CC-BY-4.0 | Hindi | whisper-small-hindi converted to CTranslate2 (built for WhisperLive) | No (but faster-whisper-ready) | [HF](https://huggingface.co/collabora/faster-whisper-small-hindi) | [P] |
| 26 | **TheWhisper large-v3-turbo** | TheStage AI | 2025-10 (updated Dec 2026) | CC-BY-4.0 (HF metadata) | hi, bn (39 languages) | Whisper-large-v3-turbo-based, 0.8B | Not verified | [HF](https://huggingface.co/TheStageAI/thewhisper-large-v3-turbo) | [P] licence/langs; perf [S] |
| 27 | **Omnilingual ASR** (omniASR CTC/LLM 300M–7B) | Meta | Nov 2025 | **Apache-2.0** (model + code) | 1,600+ languages incl. Indic | wav2vec2 encoder + CTC or LLM decoder; 325M–7.8B | No. LLM variants RTF ≈ 0.09 (~1× relative), CTC 16–96× faster | [HF](https://huggingface.co/facebook/omniASR-LLM-7B) | [P] |
| 28 | **Gemma 4 E4B-it** (audio-in LLM) | Google | 2026 (HF created 2026-03-02) | Apache-2.0 (HF metadata) | Indic via prompt (not an ASR-specific model) | Multimodal LLM | No | [HF](https://huggingface.co/google/gemma-4-E4B-it) | [P] licence; perf [S] |
| 29 | **Shuka v1** | Sarvam AI | 2024 (card updated Mar 2025) | **llama3** community licence (not OSI-open) | Trained en + hi; zero-shot tested on bn, gu, kn, ml, mr, or, pa, ta, te | Audio-LLM: Saaras v1 encoder + Llama3-8B + 60M projector — audio QA, **not a transcription model** | No | [HF](https://huggingface.co/sarvamai/shuka-1) | [P] |
| 30 | **ai4bharat/indic-seamless** | AI4Bharat | Mar 2025 | **CC-BY-NC-4.0 — non-commercial** | as, bn, gu, hi, ta, te, ur, kn, ml, mr, sd, ne, en | SeamlessM4T fine-tune | No | [HF](https://huggingface.co/ai4bharat/indic-seamless) | [P] licence/langs (HF API) |
| 31 | **TinyASR** | Telegram | Dec 2026 | **GPL-3.0-or-later** (copyleft — affects distribution) | hi, bn, ta, te, mr, gu, kn, ml, pa, or, as, ur among 75 | Zipformer-style, INT4, ~30–38 MiB per model; on-device | Yes (streaming + second pass), on-device | [HF](https://huggingface.co/TelegramMessenger/TinyASR) | [P] |
| 32 | NVIDIA **Parakeet TDT 0.6B v3**, **Canary-1b-v2**, **Nemotron-Labs Unified ASR 0.6b** | NVIDIA | 2025 / 2025 / 27 Oct 2026 | CC-BY-4.0 / CC-BY-4.0 / OpenMDW-1.1 | **None** — 25 European languages only (language lists on cards contain no Indic language) | — | — | [parakeet v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3), [unified](https://huggingface.co/nvidia/nemotron-labs-unified-asr-0.6b), [canary](https://huggingface.co/nvidia/canary-1b-v2) | [P] |

Other facts:
- The IndicConformer HF card now carries a banner from AI4Bharat: "Indic-Transcribe is now available. It supports 25 Indian languages and has better transcription quality compared to IndicConformer. We recommend using Indic-Transcribe." [P] — [HF card](https://huggingface.co/ai4bharat/indic-conformer-600m-multilingual)
- **Sarvam has no open-weight ASR.** The `sarvamai` HF org (checked 25 Dec 2026) contains only LLMs (sarvam-30b, sarvam-105b, sarvam-m, sarvam-1), sarvam-translate, prism (text classifier) and shuka-1; Saaras v3/v4 ASR are API-only. [P] — [HF org](https://huggingface.co/sarvamai); [Saaras v4 blog](https://www.sarvam.ai/blogs/saaras-v4) [S]
- Meta **MMS** (mms-1b-all): licence could not be re-fetched this session (HF rate limit). [U] — widely documented as CC-BY-NC 4.0 (non-commercial); confirm on [HF card](https://huggingface.co/facebook/mms-1b-all) before use.
- Community Nemotron-3.5 fine-tunes for Hinglish/telephony exist but are experimental: `ankitsundriyal48032/hinglish-telephony-asr-nemotron-0.6b` (OpenMDW-1.1; card: "The best paid engines are still clearly more accurate on Indian call-centre audio"; short answers like "haan"/"nahi" sometimes dropped; training data licences unclear) [P] — [HF](https://huggingface.co/ankitsundriyal48032/hinglish-telephony-asr-nemotron-0.6b); `addyo07/nemotron-3.5-0.6b-hinglish` (apache-2.0 per HF metadata; ~24.75% WER on clean Hindi, slight regression vs base) [S] — [HF](https://huggingface.co/addyo07/nemotron-3.5-0.6b-hinglish)
- Koyal card flags a limitation of the Nemotron base for non-Hindi Indic fine-tuning: its tokenizer "covers Devanagari and Latin but returns unknown tokens for Dravidian scripts (NVIDIA-NeMo/Speech issue #15793)", so Adalat replaced tokenizer + decoder. [P] — [HF](https://huggingface.co/adalat-ai/koyal-indic-600m-1.0)

#### 1b. Ranking evidence (multi-model tables)

**Voice of India benchmark (OIWER %, per language) — as printed on the Bodhan model cards (vendor-run by benchmark co-creator AI4Bharat):** [P] — [Core card](https://huggingface.co/bodhan-ai/indic-transcribe-core)

| Model | Avg | as | bho | bn | gu | hi | hne (Chhattisgarhi) | kn | mai | ml | mr | or | pa | ta | te | ur |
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

**voiceofindia.ai live STT leaderboard (OI-WER %, 21,020 samples, 30 models; page fetched 25 Dec 2026; run by AI4Bharat/IIT Madras + Josh Talks).** Open entries: Indic Transcribe Core 2.40 (#1), Indic Transcribe Flex 3.03 (#5), SraVaani 5.85 (#15), Nemotron 3.5 Transcribe 6.10 (#16), Koyal 120M 7.88 (#18, "open weights"), Qwen3-ASR 8.96 (#21), Koyal Indic 600M 12.11 (#29). Closed comparison points: Saaras v3 2.82, Gemini 3.5 Transcribe 3.80, Scribe v2 4.60, GPT Transcribe 5.41, Deepgram Nova 3 Streaming 9.47, Scribe v2 Realtime 23.22. **No open-weight model is listed in the "Streaming" class**; the best streaming entries are all proprietary (Murf Finch-1 3.56, Gemini 3.5 Transcribe Live 3.99, Amazon Transcribe Streaming 5.35). [P for page content; the page appears to show the Hindi filter by default — which language(s) the table covers is not unambiguous] — [voiceofindia.ai](https://voiceofindia.ai/)

**Hugging Face Open ASR Leaderboard, Hindi column (Voice Arena "Monsoon" public test, OIWER %) — independent harness; numbers below are from mirrors/snapshots [S]:**

| Model | Hindi OIWER % | Source |
|---|---|---|
| TheWhisper (0.8B, open, CC-BY-4.0) | 8.96 | [TheStage blog, 3 Dec 2026](https://app.thestage.ai/blog/TheWhisper:-%231-Open-Multilingual-Model-Open-ASR-Leaderboard?id=30) (vendor blog quoting leaderboard) |
| Nemotron 3.5 Transcribe (open, offline) | 9.15 (card) / 9.3–9.6 (later snapshots) | [NVIDIA card](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B) [P]; [llminfo mirror](https://llminfo.org/benchmarks/open-asr-wer-hindi-voice-arena-monsoon) |
| SraVaani-1.0 (open) | 11.38 | [paperswithcode mirror](https://paperswithcode.co/benchmark/open-asr-leaderboard-hindi) |
| Qwen3-ASR-1.7B (open) | 12.25–12.74 | [NVIDIA tech report Table 9](https://research.nvidia.com/labs/nemotron/files/NVIDIA-Nemotron-3.5-Transcribe-Technical-Report.pdf); TheStage blog |
| **Nemotron 3.5 ASR Streaming 0.6B (open, streaming)** | **13.8–14.18** | llminfo mirror; paperswithcode mirror |
| Rumble-2-Flash (open) | 14.11 | [Reson8 card](https://huggingface.co/Reson8/Rumble-2-Flash) [P] |
| Gemma 4 E4B-it (open) | 14.1–14.31 | llminfo; paperswithcode mirrors |
| omniASR-LLM-7B v2 (open) | 14.80 | TheStage blog; paperswithcode mirror |
| Voxtral Mini 3B / Small 24B (open) | 22.9 / 23.2 | llminfo mirror; NVIDIA tech report |
| **Voxtral Mini 4B Realtime (open, streaming)** | **24.7** | llminfo mirror |
| Whisper large-v3 (open) | 28.17 (2 Oct 2026 snapshot) / 28.2 / 29.86 | NVIDIA tech report; llminfo; TheStage blog |
| Whisper large-v3-turbo (open) | 40.8 / 41.55 | llminfo; [TheStage GitHub](https://github.com/TheStageAI/TheWhisper/blob/main/benchmark/README.md) |
| Closed comparison: AssemblyAI STT 3.7 6.4; GPT Transcribe 8.3; ElevenLabs Scribe v2 8.4–8.45; Gemini Transcribe 1 8.5 | — | llminfo mirror; NVIDIA tech report |

**Zencastr's conversational-Hindi comparison (streaming models at 1,120 ms look-ahead)** [P] — [card](https://huggingface.co/zencastr/nemotron-3.5-asr-streaming-0.6b-hindi)

| Model | Voice Arena OI-WER % | IndicVoices WER % | Zencastr (internal) WER % | DAIS-2 WER % | Vaani WER % |
|---|---|---|---|---|---|
| Nemotron 3.5 ASR, base | 12.44 | 27.2 | 16.1 | 16.6 | 20.2 |
| Nemotron 3.5 ASR, Zencastr fine-tune | 7.42 | 20.3 | 13.1 | 11.4 | 18.6 |

Card claims the fine-tune "is the most accurate open-weight streaming model for conversational Hindi among those we compared", and that even at the 80 ms look-ahead it beats the base model at 1,120 ms on all test sets; fine-tuning largely fixed the base model's habit of returning **no text for one- or two-word replies/backchannels**. [P]

**ARTPARK's comparison (average WER % over common public test sets; ARTPARK-run)** [P] — [SraVaani-1.5 card](https://huggingface.co/ARTPARK-IISc/SraVaani-1.5)

| Language | SraVaani 1.5 (open, 460M) | SraVaani 1.0 (open, 430M) | Indic-Transcribe Core (open, 1.2B) | Saaras v4 (closed) | Gemini 3.5 Transcribe (closed) |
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

### Inferences
- **Ranking for accuracy (offline, any Indic language):** Indic-Transcribe Core > Indic-Transcribe Flex ≈ SraVaani 1.5 (ARTPARK's own table puts SraVaani 1.5 ahead on read-speech public sets; AI4Bharat's telephony benchmark puts Core clearly ahead — each maker wins on its own benchmark) > Nemotron 3.5 Transcribe (Hindi; weak elsewhere) > Koyal 120M (4–5 languages) > IndicConformer > Qwen3-ASR (Hindi) > Gemma 4 E4B > OmniASR > Whisper large-v3.
- **Ranking for a real-time streaming agent (true partials):** Hindi → Zencastr Hindi fine-tune of Nemotron 3.5 ASR (best accuracy, but IOML licence) > Nemotron 3.5 ASR base (cleanest licence, weakest on short replies) ≈ SraVaani-1.0-live (MIT) ; other Indic languages → **SraVaani-1.0-live is the only open true-streaming model covering Bengali/Tamil/Telugu/Marathi/Gujarati/Kannada/Malayalam/Punjabi/Odia/Assamese**, with Koyal Indic 600M as an alternative for kn/ml/te. No open true-streaming model was found for Urdu.
- A pragmatic alternative for the cascaded agent is **VAD-segmented (not streaming) Indic-Transcribe Core or SraVaani 1.5**: user turns in phone conversations are short, so a fast offline model run on each VAD segment gives final-only transcripts with better accuracy than the streaming models — at the cost of no partials (hurts barge-in/turn-detection that relies on interim text).
- IndicConformer, IndicWhisper, IndicWav2Vec and vasista22 Whisper fine-tunes should be treated as **legacy baselines** in late 2026.

### Gaps
- Per-model parameter count for IndicConformer per-language "large" models, IndicWhisper base size, and Oriserve Prime/Swift licence were not confirmed from primary sources.
- MMS and Whisper large-v3 licences were not re-verified this session (HF API rate-limited).
- No independent, same-harness benchmark compares all the streaming models (Nemotron base, Zencastr FT, SraVaani-live, Koyal 600M, Voxtral Realtime) on telephony audio.
- Canary-family or Parakeet-family official NVIDIA open checkpoints with Hindi were not found on Hugging Face (Hindi exists in NVIDIA's hosted "Parakeet 1.1b RNNT Multilingual" NIM, which is not an HF open-weight release — [S]).

---

## 2. Which benchmarks exist for Indic ASR, and what WER/CER does each model get?

### Takeaway
Benchmarks split into (i) older read-speech sets (Kathbath, FLEURS, Common Voice, IndicTTS, MUCS, Gramvaani — bundled as **Vistaar**), (ii) natural/conversational sets (**IndicVoices**, **Vaani**, **Lahaja**, **Svarah**), and (iii) 2026 leaderboards using **OIWER** multi-reference scoring (**Voice of India**, **Voice Arena Monsoon** inside the HF Open ASR Leaderboard). Scores for the same model swing 2–4× across them (e.g. Nemotron 3.5 ASR Hindi: 6.8% FLEURS vs 12–14% Monsoon vs 27% IndicVoices), so only same-benchmark comparisons are meaningful.

### Cited Findings

**Benchmarks**

| Benchmark | What it is | Scoring | Notes | Source |
|---|---|---|---|---|
| Vistaar | Suite of 59 benchmarks over 12 languages: Kathbath, Kathbath-Hard (noisy), FLEURS, CommonVoice, IndicTTS, MUCS, Gramvaani | WER | 2023; read speech dominated; MIT | [GitHub](https://github.com/AI4Bharat/vistaar) [P] |
| Voice of India | Closed benchmark from unscripted **telephonic conversations**, 15 languages, 139 regional clusters, 306,230 utterances, 536 h, 36,691 speakers; multi-reference transcripts | OIWER | Interspeech 2026 paper; test data closed (cannot self-evaluate); public leaderboard at voiceofindia.ai by AI4Bharat/IITM + Josh Talks | [paper](https://www.isca-archive.org/interspeech_2026/bhogale26_interspeech.pdf) [P], [site](https://voiceofindia.ai/) [P] |
| Voice Arena "Monsoon" hi-IN (HF Open ASR Leaderboard Hindi) | Public Hindi test set added to the Open ASR Leaderboard multilingual tab in Aug 2026 ("first Global South language"); lattice references | OIWER via `voi-oiwer` PyPI package | CC-BY-4.0, not gated; also a private split | [dataset](https://huggingface.co/datasets/VoiceArena/MonsoonASR-Open-ASR-leaderboard-hi-IN) [P], [HF blog 28 Aug 2026](https://huggingface.co/blog/open-asr-leaderboard-global-south) [P] |
| Vaani Benchmark V1.0 | ARTPARK-IISc district-level spontaneous speech test sets (47 language tags) | WER | CC-BY-4.0, gated auto; HF created 2026-06-05 | [dataset](https://huggingface.co/datasets/ARTPARK-IISc/Vaani-Benchmark-V1.0) [P] |
| IndicVoices (validation used as test) | Natural/extempore/conversational speech, 22 languages | WER | CC-BY-4.0, gated auto | [dataset](https://huggingface.co/datasets/ai4bharat/IndicVoices) [P] |
| Svarah | Indian-accented English: 9.6 h, 117 speakers across India | WER | Licence field empty on HF metadata [U]; paper reports Whisper-large WER 11.2 on everyday-use utterances [S] | [HF](https://huggingface.co/datasets/ai4bharat/Svarah), [arXiv 2305.15760](https://arxiv.org/abs/2305.15760) |
| Lahaja | Hindi multi-accent: 12.5 h read + extempore, 132 speakers, 83 districts | WER | MIT (HF metadata) [P]; per-model WERs not retrieved [U] | [HF](https://huggingface.co/datasets/ai4bharat/Lahaja), [arXiv 2408.11440](https://arxiv.org/abs/2408.11440) [S] |
| MUCS 2021 | Hindi–English and Bengali–English code-switched | WER | Used by NVIDIA, ARTPARK | [NVIDIA card](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B) [P] |
| CoSHE-500 | Conversational Hindi–English code-switch, 500 clips | WER (script-safe normaliser) | **CC-BY-NC-4.0** | [dataset](https://huggingface.co/datasets/Trelis/CoSHE-500) [P] |
| DAIS-2 (David AI) | Conversational multilingual incl. Hindi | WER | Custom DUA licence, manually gated | [dataset](https://huggingface.co/datasets/davidai-labs/DAI-ASR-I18N) [P] |
| FLEURS-RO / WER_SCRIBE (Adalat) | FLEURS re-referenced with punctuation + written numerals ("rich orthography") | WER_SCRIBE | Only comparable within Koyal cards | [Koyal card](https://huggingface.co/adalat-ai/koyal-indic-600m-1.0) [P] |

**Per-model, per-language numbers (all vendor-run unless noted)**

*Nemotron 3.5 ASR Streaming 0.6B — FLEURS Hindi WER % by chunk size* [P] — [card](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b)

| Mode | 80 ms | 160 ms | 320 ms | 560 ms | 1.12 s |
|---|---|---|---|---|---|
| Language given (hi-IN) | 8.13 | 7.97 | 7.41 | 7.05 | 6.81 |
| Auto-detect | 11.47 | 10.83 | 9.88 | 9.26 | 8.23 |

(19-locale average with LangID: 10.38 → 8.84. NVIDIA notes normalisation is imperfect and may inflate error rates.)

*Nemotron 3.5 Transcribe (offline)* [P] — [card](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B): Hindi FLEURS-family table WER 7.47; Monsoon Hindi OIWER 9.15 (leaderboard) / 9.40 (card's code-switch table) — technical report gives 9.27 BF16 / 9.67 FP8 / 10.13 NVFP4; MUCS 2021 Hindi–English WER 19.28; MUCS Bengali–English 35.46. Language-ID accuracy Hindi 94.02%.

*SraVaani 1.5 — per-dataset WER % (offline)* [P] — [card](https://huggingface.co/ARTPARK-IISc/SraVaani-1.5)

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
| Kashmiri 39.12 (Vaani); Konkani 25.84; Manipuri 14.08; Santali 27.99; Sanskrit 35.47 (Kathbath) | | | | | | | | | | |

*SraVaani-1.0-live — WER % by look-ahead (code-switched references, batch size 1, averaged over Vaani/RESPIN/FLEURS/IndicTTS/CommonVoice/GramVaani/Kathbath/MUCS/Svarah)* [P] — [card](https://huggingface.co/ARTPARK-IISc/SraVaani-1.0-live)

| Language | offline mode | 1040 ms | 480 ms | 80 ms | 0 ms | SraVaani-1.0 offline model |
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
| Average (16 langs) | 22.8 | 26.7 | 28.2 | 30.0 | 31.0 | 24.0 |

*SraVaani-0.5-live (CTC) — Hindi 22.1 / 21.3 / 19.3 / 18.0 at 0 / 80 / 480 / 1040 ms; Bengali 27.1→23.2; Tamil 35.1→32.0; Telugu 34.6→30.3; Marathi 28.4→24.0* [P] — [card](https://huggingface.co/ARTPARK-IISc/SraVaani-0.5-live)

*IndicWhisper (Vistaar README; WER %)* [P] — [GitHub](https://github.com/AI4Bharat/vistaar)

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

Vistaar Hindi comparison (same README): IndicWhisper avg 13.6 vs IndicWav2Vec 21.0, Google STT 23.9, Azure STT 20.0, NVIDIA conformer-medium 19.4 / -large 18.6 (2023 systems). **The README's two tables disagree on which of 11.4 / 15.0 is Hindi FLEURS vs CommonVoice** — unresolved in the primary source. [P]

*Other single-model numbers*
- IndicConformer 600M: Vaani-Benchmark-V1.0 Hindi WER 13.2 (HF evaluation-results widget) [P] — [card](https://huggingface.co/ai4bharat/indic-conformer-600m-multilingual); Voice of India Hindi OIWER 6.5, avg 17.8 (Bodhan card) [P]. The IndicConformer card and GitHub README themselves publish **no WER numbers**. [P]
- ARTPARK whisper-large-v3-vaani-hindi WER %: Gramvaani 25.11, FLEURS 11.20, MUCS 14.60, CommonVoice 13.84, Kathbath 8.85, Kathbath-Noisy 11.80, Vaani 24.66, RESPIN 7.36. [P] — [card](https://huggingface.co/ARTPARK-IISc/whisper-large-v3-vaani-hindi)
- Trelis whisper-hinglish-preview (Trelis-run, script-safe Indic normaliser; closed systems for comparison): [P] — [card](https://huggingface.co/Trelis/whisper-hinglish-preview)

| Benchmark | whisper-hinglish-preview | Sarvam Saaras-v3 | ElevenLabs Scribe-v2 | whisper-large-v3 | ARTPARK Vaani whisper |
|---|---|---|---|---|---|
| CoSHE-500 (conversational code-switch) | 13.67 | 11.47 | 12.43 | 29.74 | 73.96 |
| cs-fleurs (read code-switch) | 10.19 | 16.47 | 7.57 | 33.92 | 34.12 |
| hiacc-adult (accented CS) | 12.73 | 14.44 | 16.98 | 28.53 | 60.09 |
| hiacc-child | 10.69 | 14.11 | 18.36 | 27.91 | 32.17 |
| Common Voice Hindi | 12.86 | 12.40 | 13.44 | 30.82 | 14.48 |
| FLEURS-hi | 12.57 | 10.07 | 11.33 | 27.50 | 11.58 |
| FLEURS-en | 6.93 | 5.14 | 4.01 | 4.81 | 101.66 |

- Oriserve Hindi2Hinglish (WER % against references transliterated to Hinglish; Oriserve-run): Common Voice — Whisper large-v3 61.94, Prime 32.43, Apex 35.96; FLEURS — 50.84, 28.68, 29.79; IndicVoices — 82.56, 60.82, 47.64. Swift (whisper-base FT): 38.65 / 35.09 / 65.21 vs Whisper base 106.8 / 104.3 / 110.8. Card claims "~42% average performance increase versus pretrained model" and "up to 8x faster". [P] — [Apex card](https://huggingface.co/Oriserve/Whisper-Hindi2Hinglish-Apex), [Swift card](https://huggingface.co/Oriserve/Whisper-Hindi2Hinglish-Swift)
- Voxtral Mini 4B Realtime, FLEURS Hindi WER: 12.88% at 480 ms delay (vs Voxtral Mini Transcribe 2.0 offline 10.33%). [P] — [card](https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602). On Monsoon conversational Hindi the same model scores 24.7% OIWER [S] — [llminfo](https://llminfo.org/benchmarks/open-asr-wer-hindi-voice-arena-monsoon)
- Koyal: WER_SCRIBE on FLEURS-RO — Koyal hi-120M 9.03; Koyal Indic 600M offline 12.33 hi / 12.75 kn / 18.58 ml / 20.65 te. [P] — [hi card](https://huggingface.co/adalat-ai/koyal-hi-120m-1.0), [600M card](https://huggingface.co/adalat-ai/koyal-indic-600m-1.0). Monolingual kn/ml/te 120M: 11.30 / 14.74 / 17.81 [S] — [AIM](https://analyticsindiamag.com/ai-news/non-profit-adalat-ai-releases-open-indic-asr-models-for-document-ready-transcription)
- Svarah (Indian English): SraVaani 1.5 WER 22.67 [P]; ARTPARK-run averages on (Svarah + Vaani English): Indic-Transcribe Core 9.96, Saaras v4 5.46, Gemini 3.5 Transcribe 4.92, SraVaani 1.5 14.66, SraVaani 1.0 27.17. [P] — [SraVaani-1.5 card](https://huggingface.co/ARTPARK-IISc/SraVaani-1.5)
- TinyASR Hindi (30.4 MiB model): FLEURS WER/CER 10.4 / 3.9 in the card's table (versus MLKit / Apple Speech columns) [P, table columns partly read] — [card](https://huggingface.co/TelegramMessenger/TinyASR)

### Inferences
- The 2026 shift to **OIWER** (multi-reference, transliteration-tolerant) lowers every model's Hindi error rate versus plain WER; do not mix OIWER numbers (Voice of India, Monsoon) with WER numbers (Vistaar, Vaani, IndicVoices).
- Read-speech FLEURS numbers flatter the non-Indic-specialist streaming models: Nemotron streaming is 6.8–8.1% on FLEURS-hi but 12.4–14.2% on Monsoon and 27.2% on IndicVoices; Voxtral Realtime is 12.9% on FLEURS-hi but 24.7% on Monsoon. Conversational/telephony evaluation on your own calls is required.
- Dravidian languages (Tamil, Telugu, Malayalam, Kannada) and Odia remain 1.5–2.5× worse than Hindi for every open model on public sets.

### Gaps
- No per-language WER for Indic-Transcribe on public sets from Bodhan itself (only the closed Voice of India benchmark); the only public-set numbers for Core are ARTPARK-run.
- Lahaja per-model WERs and a current Svarah leaderboard were not retrieved.
- Kathbath-Hard / noisy numbers exist only for older models (IndicWhisper, ARTPARK whisper 11.80 Kathbath-Noisy); none for Indic-Transcribe, Nemotron or SraVaani-live.
- voiceofindia.ai table: unclear whether the displayed 2.40% etc. is all-language or Hindi-filtered (Bodhan card says Core is 3.5 Hindi / 8.7 average, so the two do not reconcile directly).

---

## 3. Which models support real-time streaming with partials, at what latency? 8 kHz telephony, noise, Hindi-English code-switching and output script?

### Takeaway
Only five open model families truly stream with partial transcripts on Indic speech: **Nemotron 3.5 ASR (and its Zencastr/Koyal/community fine-tunes), SraVaani-live (1.0 and 0.5), Voxtral Mini 4B Realtime, Qwen3-ASR via vLLM, and on-device TinyASR**; the accuracy leaders (Indic-Transcribe, SraVaani 1.5, IndicConformer, all Whisper fine-tunes) are offline/segment models. **No open model documents native 8 kHz support** — every card specifies 16 kHz mono input, so telephony audio must be upsampled, and code-switch output script differs model by model.

### Cited Findings

| Model | True streaming / partials | Latency facts | Code-switching & output script | 8 kHz / noise | Verif. |
|---|---|---|---|---|---|
| Nemotron 3.5 ASR Streaming 0.6B | Yes — cache-aware, each frame processed once, tokens emitted per chunk | Chunk sizes 80/160/320/560/1120 ms (`att_context_size` [56,0]…[56,13]); Hindi FLEURS WER 8.13 → 6.81 across them. On a comparable English sibling, ARTPARK measured word-emission delay P50/P90 of 450/810 ms (0 ms and 80 ms look-ahead), 610/1010 ms (480 ms), 810/1410 ms (1040 ms) | Punctuation + capitalisation built in; `auto` mode appends a language tag (e.g. `<hi-IN>`) per utterance. Card does not describe intra-sentence Hindi-English behaviour; Zencastr notes its scoring "does not measure whether English words in code-mixed speech are written in Latin script" | Card: mono required, 16 kHz in examples; "engineered to perform across diverse and challenging acoustic conditions" (no noise numbers). No 8 kHz statement | [P] [NVIDIA card](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b); delay numbers [P] from [SraVaani-1.0-live card](https://huggingface.co/ARTPARK-IISc/SraVaani-1.0-live) (measured on `nemotron-speech-streaming-en-0.6b`, not the multilingual model) |
| Zencastr Hindi fine-tune | Yes (same mechanism) | Same look-aheads; at 80 ms beats base at 1120 ms on all its test sets | Hindi only | "mono, 16 kHz WAV" | [P] [card](https://huggingface.co/zencastr/nemotron-3.5-asr-streaming-0.6b-hindi) |
| SraVaani-1.0-live | Yes — cache-aware TDT; `verbose_chunks=True` prints partial after every chunk; live push API for microphone | Word-emission delay P50/P90 (English test sets, excludes compute): 250/410 ms at 0 ms look-ahead; 330/490 ms at 80 ms; 410/730 ms at 480 ms; 650/1090 ms at 1040 ms. 480 ms "recommended for low latency" | **English words written in Latin script inside Indic text** (code-switched output) | "16 kHz mono audio, streamed chunk by chunk". No 8 kHz statement | [P] [card](https://huggingface.co/ARTPARK-IISc/SraVaani-1.0-live) |
| SraVaani-0.5-live | Yes — CTC with cross-chunk state | Same four look-aheads; "real-time-safe on CPU, >60× faster than real-time on a single GPU" | Multi-script Indic + Latin tokenizer (code-switch) | 16 kHz mono | [P] [card](https://huggingface.co/ARTPARK-IISc/SraVaani-0.5-live) |
| Koyal Indic 600M | Dual-mode; streaming via NeMo cache-aware script | Look-aheads 1040/480/240/0 ms; published streaming numbers are simulated ("streaming-masked full-utterance decodes") | "Not trained for code-switched speech"; language must be supplied; rich orthography (punctuation, formatted numerals) | "Trained and evaluated on 16 kHz audio; performance on other sampling rates is not characterised" | [P] [card](https://huggingface.co/adalat-ai/koyal-indic-600m-1.0) |
| Voxtral Mini 4B Realtime | Yes — vLLM Realtime API | Configurable `transcription_delay_ms`, 480 ms recommended ("<500 ms"); needs >12.5 tokens/s throughput | Not described for Hindi | Not stated | [P] [card](https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602) |
| Qwen3-ASR | Streaming only via vLLM backend; no batching or timestamps while streaming | Card gives no Hindi-specific latency | Not described | Not stated | [P] [card](https://huggingface.co/Qwen/Qwen3-ASR-1.7B) |
| Indic-Transcribe Core/Flex | **No** — AED model. Bodhan's own server offers *buffered* websocket streaming: VAD-endpointed spans; `committed` text is append-only, `provisional` text is re-decoded every 2.0 s by default | Time-to-first-text ceiling = `stream_max_segment_s` (default 5 s); **TTFT p95 ≈ 4.0 s at 32 sessions/GPU**; endpoint silence default 0.5 s "not tuned on real conversational audio"; streaming-path WER vs offline "not measured" | Core: native script only (English words rendered in native script; numbers as words). Flex: native / **mixed-script with ITN** (`मैंने कल 5 बजे 3 files upload कीं`) / **romanized** (`maine kal 5 baje 3 files upload kin`) | 16 kHz mono, "resampled automatically if it differs". Marketing claim: robust "from crowded markets to call-center floors"; Voice of India benchmark is telephonic | [P] [Core card](https://huggingface.co/bodhan-ai/indic-transcribe-core), [Flex card](https://huggingface.co/bodhan-ai/indic-transcribe-flex); server facts from [serving.md](https://github.com/Bodhan-AI/bodhan_genai/blob/main/docs/asr/serving.md), [configs.md](https://github.com/Bodhan-AI/bodhan_genai/blob/main/docs/asr/configs.md), [usage.md](https://github.com/Bodhan-AI/bodhan_genai/blob/main/docs/asr/usage.md) |
| SraVaani 1.5 | No (offline) | — | **Code-switched: English words in Latin script**; script-restricted decoding option (recommended for Urdu, which otherwise comes out in Devanagari) | Any sample rate resampled to 16 kHz | [P] [card](https://huggingface.co/ARTPARK-IISc/SraVaani-1.5) |
| IndicConformer | No streaming documented | — | Native script per language; language must be passed | Not stated in primary sources | [P] [card](https://huggingface.co/ai4bharat/indic-conformer-600m-multilingual), [GitHub](https://github.com/AI4Bharat/IndicConformerASR) |
| Nemotron 3.5 Transcribe | No ("offline") | 30 s clip in 0.13 s on optimised NIM (not real-time partials) | Prompt-controlled: "Write Hindi in Devanagari and English words in the Latin alphabet"; code-switch ✓ for hi/bn/mr/ta/te | Evaluated on noisy/degraded sets (URGENT 2024) and CALLHOME telephone speech for other languages | [P] [card](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B) |
| Whisper family (Oriserve, Trelis, ARTPARK, vasista22, collabora, Shunya) | No (30 s windows; pseudo-streaming via re-decoding wrappers) | — | Oriserve → **romanized Hinglish**; Trelis → Devanagari + Latin mixed via code-switch token; Shunya → mixed-script; ARTPARK/vasista22 → Devanagari only | Oriserve trained on "~700 Hrs of noisy Indian-accented Hindi audios" targeting noisy audio | [P] respective cards |

Other facts:
- Whisper large-v3 hallucinates English on noisy Hindi call audio: Oriserve's card shows side-by-side examples where Whisper large-v3 outputs "Thank you, Sanchez." / "Where did they come from?" for Hindi utterances. [P] — [Apex card](https://huggingface.co/Oriserve/Whisper-Hindi2Hinglish-Apex)
- Whisper's default text normaliser "strips matras and inflates Devanagari WER" (Trelis), so some of Whisper's bad Hindi numbers are a scoring artefact; but its 27.5–30.8% WER under a script-safe normaliser on FLEURS-hi / Common Voice-hi shows a real gap too. [P] — [Trelis card](https://huggingface.co/Trelis/whisper-hinglish-preview)
- Shunya Labs: "On average, 2 in every 10 words spoken in conversational Hindi are English." [P, vendor claim] — [card](https://huggingface.co/shunyalabs/zero-stt-hinglish)
- Indic-Transcribe automatic language ID is unreliable in the Hindi belt: Flex card gives LID accuracy ml/ta 0.98, kn/bn 0.96, but **bho 0.05, hi 0.26, mai 0.36, ur 0.49**; "Pass lang explicitly whenever you have it." [P] — [Flex card](https://huggingface.co/bodhan-ai/indic-transcribe-flex)
- Community telephony fine-tune advice: "For stereo calls, transcribe each channel separately. A gentle voice-activity detector (low threshold, about 400 ms padding) helped more than extra training at the end." [P, anecdotal] — [card](https://huggingface.co/ankitsundriyal48032/hinglish-telephony-asr-nemotron-0.6b)

### Inferences
- For 8 kHz PSTN (μ-law via Twilio/Plivo/Exotel serializers in Pipecat) the audio will be upsampled to 16 kHz before any of these models; none publishes 8 kHz-specific accuracy, so expect degradation relative to card numbers and plan for fine-tuning on upsampled telephony audio (the approach the Zencastr and community fine-tunes took for conversational audio).
- For LLM-input in a cascaded agent, the **mixed-script form (Devanagari + Latin English + digits)** is usually the most LLM-friendly; that is produced natively by SraVaani 1.5 / 1.0-live, Indic-Transcribe Flex (mixed mode), Trelis and Shunya; Oriserve gives fully romanized text (handy for English-centric LLMs, lossy for Hindi TTS).
- End-to-end user-perceived STT latency for streaming models ≈ chunk/look-ahead + emission delay + compute; with 80–480 ms look-ahead the measured word-emission delays of ~330–730 ms (SraVaani-live) and ~450–1010 ms (Nemotron EN sibling) are the realistic floor before endpointing.
- Bodhan's buffered server (TTFT p95 ≈ 4 s) is not suitable as the primary STT of a low-latency voice agent; Indic-Transcribe fits better as a VAD-segmented final-pass recogniser.

### Gaps
- No published streaming latency or accuracy numbers on telephony/8 kHz audio for any open model.
- No published noise-robustness (SNR-stratified) results for the streaming models.
- Nemotron 3.5 ASR behaviour on intra-sentence Hindi-English code-switching (script choice) is not documented by NVIDIA.
- Word-emission delay for the multilingual Nemotron 3.5 model itself was not found (ARTPARK measured the English sibling).

---

## 4. Verification of earlier claims in this project

### Takeaway
All three earlier claims hold on the facts, with caveats that matter: (a) is correct but Hindi is the *only* Indic language and only 32 of 40 locales work out of the box; (b) the 28% figure is real but comes from the Hugging Face Open ASR Leaderboard Hindi set (reproduced in NVIDIA's Nemotron 3.5 Transcribe technical report), not an NVIDIA-run test and not from the streaming model's card; (c) is correct but IndicConformer is gated, non-streaming and now officially superseded.

### Cited Findings
- **(a) "NVIDIA's multilingual Nemotron 3.5 ASR Streaming covers 40 locales including Hindi under OpenMDW-1.1" — HOLDS [P].** Card front matter: `license: other`, `license_name: openmdw-1.1`; card text: "adding language-ID prompt conditioning to support transcription across **40 language-locales**"; Hindi (hi-IN) is in the "Transcription-ready (19 locales)" tier; "This model is ready for commercial use"; released on Hugging Face 06/04/2026. Caveats from the same card: only "Transcription-ready and broad-coverage locales (32 total) produce ASR transcription out of the box; adaptation-ready locales require fine-tuning"; no other Indian language is in the list. — [card](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b)
- **(b) "Whisper scores about 28% WER on Hindi in an NVIDIA comparison table" — HOLDS WITH CORRECTED ATTRIBUTION [P for the table, baseline numbers are leaderboard-sourced].** NVIDIA's Nemotron 3.5 Transcribe Technical Report, Table 9 ("Multilingual section of the Open ASR Leaderboard: WER (%; OIWER for Hindi, public test set only)… Baselines from the leaderboard results of 2 October 2026") lists Hindi: Nemotron 3.5 Transcribe 9.15, Qwen3-ASR-1.7B 12.25, Voxtral-Small-24B 23.20, **Whisper-large-v3 28.17**. So the number is OIWER on the Voice Arena Monsoon Hindi set as computed by the Hugging Face leaderboard, quoted by NVIDIA. It does **not** appear in the Nemotron 3.5 ASR Streaming model card or in the Transcribe model card. — [NVIDIA technical report](https://research.nvidia.com/labs/nemotron/files/NVIDIA-Nemotron-3.5-Transcribe-Technical-Report.pdf)
  - Corroboration: later leaderboard snapshots show Whisper large-v3 at 28.2 and 29.86, and large-v3-turbo at 40.8 / 41.55 [S] — [llminfo](https://llminfo.org/benchmarks/open-asr-wer-hindi-voice-arena-monsoon), [TheStage blog](https://app.thestage.ai/blog/TheWhisper:-%231-Open-Multilingual-Model-Open-ASR-Leaderboard?id=30), [TheStage GitHub](https://github.com/TheStageAI/TheWhisper/blob/main/benchmark/README.md); independent harness by Trelis finds Whisper large-v3 at 27.50 (FLEURS-hi) and 30.82 (Common Voice hi) [P] — [Trelis card](https://huggingface.co/Trelis/whisper-hinglish-preview)
  - Counterpoint: Hindi-fine-tuned Whisper variants are far better (ARTPARK whisper-large-v3-vaani-hindi FLEURS 11.20; IndicWhisper Hindi avg 13.6; TheWhisper 8.96 on the same Monsoon set), so the 28% applies to stock Whisper, not the architecture. — [ARTPARK card](https://huggingface.co/ARTPARK-IISc/whisper-large-v3-vaani-hindi), [Vistaar](https://github.com/AI4Bharat/vistaar)
- **(c) "AI4Bharat IndicConformer is MIT-licensed and covers 22 languages" — HOLDS [P].** HF card: "IndicConformer is released under the MIT license"; "all 22 official Indian languages" with the 22 codes listed; HF API metadata `license: mit`; GitHub README: "IndicConformer is released under the MIT license." Caveats: the HF repo is gated ("auto" — must log in and accept access conditions; raw file download returns 401 anonymously, observed this session); the card now recommends Indic-Transcribe instead; no streaming mode and no WER figures are documented; `.nemo` checkpoints need AI4Bharat's NeMo fork (`nemo-v2` branch) and the HF repo runs custom code over ONNX assets (`trust_remote_code`). — [HF card](https://huggingface.co/ai4bharat/indic-conformer-600m-multilingual), [GitHub](https://github.com/AI4Bharat/IndicConformerASR)

### Inferences
- The earlier conclusion ("Whisper's Hindi accuracy argues against it") stands for stock Whisper, but should be reworded to cite the Hugging Face Open ASR Leaderboard (Monsoon, OIWER) via NVIDIA's technical report.
- The earlier shortlist (Nemotron 3.5 ASR Streaming, Qwen3-ASR, IndicConformer) is now incomplete: it omits Indic-Transcribe, SraVaani (incl. the streaming -live models), Koyal and the Zencastr Hindi fine-tune, all released in H2 2026.

### Gaps
- The OpenMDW-1.1 licence text itself was not read line by line this session; commercial-use status is taken from NVIDIA's card statements ("ready for commercial use"). — [licence link](https://openmdw.ai/license/1-1/) [U for full terms]

---

## 5. How is each served in production, and what is known about concurrency / RTF?

### Takeaway
NVIDIA-lineage models (Nemotron, Zencastr, Koyal) run on NeMo, the new NeMo-Speech.cpp GGUF runtime, Transformers ≥ 5.13, or the Riva/Speech NIM (which Pipecat already speaks via `NvidiaSTTService`); SraVaani ships as dependency-light TorchScript; Indic-Transcribe ships Transformers code, a NeMo checkpoint, a Triton backend and Bodhan's own server; speech-LLMs (Qwen3-ASR, Voxtral Realtime, Nemotron Transcribe) are vLLM-served. Published concurrency: **Nemotron 3.5 ASR 240 streams at 80 ms chunks and 2,400 at 1.12 s on one H100**, versus **32 buffered streams per H100 for Indic-Transcribe**.

### Cited Findings

| Model | Serving options | Throughput / concurrency / hardware | Verif. |
|---|---|---|---|
| Nemotron 3.5 ASR Streaming 0.6B | NeMo (`speech_to_text_cache_aware_streaming_infer.py`); **NeMo-Speech.cpp** (C++ runtime, GGUF e.g. `…q8_0.gguf`, `--stream`); 🤗 Transformers ≥ 5.13.0 (`AutoModelForRNNT`, streaming generate); NVIDIA Speech NIM | One H100: **~240 concurrent streams at 80 ms chunk, ~2,400 at 1120 ms** (vs Parakeet RNNT 1.1B multilingual buffered: 14 and 400); holds low final-token latency "well past 1,000 parallel requests". Runs on Ampere/Hopper/Blackwell/Lovelace/Turing/Volta and Jetson; Linux | [P] [card](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b) |
| Nemotron ASR Streaming NIM | NIM container, `type=en-US` or `type=multi`; streaming mode only; batch-size profiles 32/128 (default)/512 | `batch_size=512` profile "supports up to 4096 concurrent pipeline streams", "optimized for maximum throughput on a 48 GB-class GPU". Page does not list languages (points to support matrix) — Hindi on the NIM not confirmed this session | [P] [NIM docs 26.10](https://docs.nvidia.com/nim/speech/26.10.0/asr/deploy-asr-models/nemotron-asr-streaming.html) |
| Pipecat integration | `pipecat.services.nvidia.stt.NvidiaSTTService` (Riva gRPC streaming client; default `model_name: "nemotron-asr-streaming"`; language map includes `Language.HI → "hi-IN"`), plus `NvidiaSegmentedSTTService`; `pipecat.services.whisper` (faster-whisper local, segmented); `pipecat.services.sarvam` (hosted) | Self-hosted NIM/Riva endpoint can be targeted by the same Riva client; there is no built-in Pipecat service for raw NeMo, SraVaani TorchScript, IndicConformer or Indic-Transcribe — a custom `STTService`/`SegmentedSTTService` is required | [P — read in local checkout] [nvidia/stt.py](https://github.com/pipecat-ai/pipecat/blob/main/src/pipecat/services/nvidia/stt.py), [whisper/stt.py](https://github.com/pipecat-ai/pipecat/blob/main/src/pipecat/services/whisper/stt.py) |
| sherpa-onnx | Open feature request to support the multilingual Nemotron streaming model (needs an extra `prompt_index` input); merge status unknown. Community ONNX / CoreML / sherpa-onnx exports exist for IndicConformer (OpenVoiceOS per-language ONNX), SraVaani-1.5 (`blackorbs/sravaani-1.5-sherpa-onnx`), Indic-Transcribe (int8 ONNX, GGUF) — **unofficial, quality unverified** | — | [S] [sherpa-onnx issue #3664](https://github.com/k2-fsa/sherpa-onnx/issues/3664); HF search listing [P for existence] e.g. [OpenVoiceOS export](https://huggingface.co/OpenVoiceOS-Model-Exports/ai4bharat-indicconformer-hi-onnx) |
| Indic-Transcribe Core/Flex | Transformers (code ships in repo; bf16), NeMo checkpoint (`nemo/`), **Triton Python backend** (`triton/`, dynamic batching), Bodhan `bodhan_genai` server (HTTP offline + buffered websocket) | NeMo path: 10-min file in 8 s at batch 8 (24 s at batch 1); 1 h of audio in 48 s = **77× realtime, 9.2 GiB GPU memory**. Server on one H100: offline RTFx 25–41; **32 concurrent realtime streams per GPU** (xRT 23.2), TTFT p95 ≈ 4.0 s; needs **4–8 CPU cores per GPU** (2 CPUs for 8 GPUs slowed encode 18 s → 437 s); multi-replica scaling "assumed linear… not observed" | [P] [Core card](https://huggingface.co/bodhan-ai/indic-transcribe-core), [serving.md](https://github.com/Bodhan-AI/bodhan_genai/blob/main/docs/asr/serving.md), [caveats.md](https://github.com/Bodhan-AI/bodhan_genai/blob/main/docs/asr/caveats.md), [usage.md](https://github.com/Bodhan-AI/bodhan_genai/blob/main/docs/asr/usage.md) |
| SraVaani 1.5 / 1.0-live / 0.5-live | FP16 TorchScript + small Transformers wrapper (`trust_remote_code`); needs only torch, transformers, sentencepiece; no NeMo | 0.5-live: "real-time-safe on CPU, >60× faster than real-time on a single GPU". No concurrency figures. Streaming numbers were measured at batch size 1 | [P] [1.5](https://huggingface.co/ARTPARK-IISc/SraVaani-1.5), [0.5-live](https://huggingface.co/ARTPARK-IISc/SraVaani-0.5-live) |
| IndicConformer | AI4Bharat NeMo fork for `.nemo`; HF `AutoModel(trust_remote_code=True)` running ONNX encoder + per-language joint/post nets | No RTF/concurrency published | [P] [GitHub](https://github.com/AI4Bharat/IndicConformerASR), [HF files](https://huggingface.co/ai4bharat/indic-conformer-600m-multilingual) |
| Koyal | Standard NeMo (600M needs NeMo ≥ 3.0.0); official ONNX exports for 120M models | Not published | [P] [card](https://huggingface.co/adalat-ai/koyal-indic-600m-1.0) |
| Nemotron 3.5 Transcribe | vLLM / SGLang-Omni OpenAI-compatible server, Transformers, GGUF; optimised NIM | One H100 80 GB, batched English ASR: ~270–410 RTFx depending on speculative-decoding mode; NIM on RTX PRO 6000 Blackwell: up to 2,238 audio-seconds/s, 30 s clip in 0.13 s (NIM optimisations "not yet part of the open-source release") | [P] [card](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B) |
| Qwen3-ASR / Rumble-2-Flash | `qwen-asr` package (Transformers or vLLM backends), `qwen-asr-serve`; streaming only with vLLM | Qwen card: 0.6B "reaches 2000 times throughput at a concurrency of 128". Rumble-2-Flash: RTFx ~3,300–7,300 on an H200 with vLLM (leaderboard run) | [P] [Qwen card](https://huggingface.co/Qwen/Qwen3-ASR-1.7B), [Rumble card](https://huggingface.co/Reson8/Rumble-2-Flash) |
| Voxtral Mini 4B Realtime | vLLM only (Realtime API, websocket) | Single GPU ≥ 16 GB; must sustain > 12.5 tokens/s | [P] [card](https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602) |
| Whisper fine-tunes | Transformers; faster-whisper/CTranslate2 (collabora ships CT2; community CT2/ONNX/GGUF conversions of Oriserve exist) | Oriserve: "up to 8x faster" (turbo base) — no absolute figures | [P] [collabora](https://huggingface.co/collabora/faster-whisper-small-hindi), [Oriserve](https://huggingface.co/Oriserve/Whisper-Hindi2Hinglish-Apex) |
| OmniASR | Own `omnilingual-asr` pipeline | A100, batch 1, 30 s audio, BF16: CTC-300M ~2 GiB VRAM RTF 0.001; CTC-7B ~15 GiB RTF 0.006; LLM-7B ~17 GiB RTF 0.092 | [P] [card](https://huggingface.co/facebook/omniASR-LLM-7B) |

### Inferences
- The ~75× gap in streams/GPU (240–2,400 vs 32) between cache-aware RNN-T streaming and buffered AED streaming is the main cost argument for Nemotron/SraVaani-live-style models as the live STT, with a heavier offline model reserved for post-call transcripts.
- The lowest-friction Pipecat path today is Nemotron via self-hosted Speech NIM/Riva + existing `NvidiaSTTService` (subject to confirming Hindi in the NIM support matrix and NIM licensing); everything else needs a custom STT service wrapping a Python/TorchScript/NeMo streaming loop or a websocket server.
- SraVaani-live's "PyTorch-only TorchScript" packaging and CPU-real-time claim make it the easiest non-NVIDIA-runtime option, but its batch-size-1 measurements mean multi-stream batching/concurrency must be engineered and measured in-house.

### Gaps
- No published concurrent-streams-per-GPU for SraVaani-live, Koyal, IndicConformer, Voxtral Realtime (Hindi) or the Zencastr fine-tune (presumably same as base Nemotron — not stated).
- CPU real-time factors: only a qualitative claim (SraVaani-0.5-live); none for Nemotron GGUF on CPU.
- Whether the NVIDIA Speech NIM `type=multi` Nemotron profile includes hi-IN, its VRAM needs, and NIM licence terms (NVIDIA AI Enterprise) were not confirmed from the page fetched.
- Whether sherpa-onnx has merged multilingual Nemotron support is unknown.

---

## 6. What fine-tuning data is openly available, with licences?

### Takeaway
Thousands of hours of Indic speech are openly licensed — most AI4Bharat and ARTPARK corpora are **CC-BY-4.0** (commercial use allowed with attribution) though gated behind a click-through on Hugging Face — and 2026 practice shows fine-tuning Nemotron 3.5 ASR on in-domain conversational audio (even pseudo-labelled) yields large gains for Hindi.

### Cited Findings

| Dataset | Maker | Content | Licence (HF metadata unless noted) | Access | Verif. |
|---|---|---|---|---|---|
| IndicVoices | AI4Bharat | Natural/extempore/conversational speech, 22 languages | CC-BY-4.0 | Gated (auto) | [P] [HF](https://huggingface.co/datasets/ai4bharat/IndicVoices) — hours not re-verified [U] |
| IndicVoices-R | AI4Bharat | Restored/cleaned IndicVoices (built for TTS; used as ASR test for Bodo/Dogri/Sindhi by ARTPARK) | CC-BY-4.0 | Gated (auto) | [P] [HF](https://huggingface.co/datasets/ai4bharat/indicvoices_r) |
| Kathbath | AI4Bharat | Read speech, 12 languages (+ noisy "Kathbath-Hard" test) | CC-BY-4.0 | Gated (auto) | [P] [HF](https://huggingface.co/datasets/ai4bharat/Kathbath) |
| Shrutilipi | AI4Bharat | Mined All India Radio news speech | CC-BY-4.0 | Gated (auto) | [P] [HF](https://huggingface.co/datasets/ai4bharat/Shrutilipi) |
| NPTEL | AI4Bharat | Lecture speech (10 language tags) | CC-BY-4.0 | Gated (auto) | [P] [HF](https://huggingface.co/datasets/ai4bharat/NPTEL) |
| Lahaja | AI4Bharat | Hindi multi-accent benchmark, 12.5 h, 132 speakers, 83 districts | MIT | Gated (auto) | [P] licence [HF](https://huggingface.co/datasets/ai4bharat/Lahaja); stats [S] [arXiv 2408.11440](https://arxiv.org/abs/2408.11440) |
| Svarah | AI4Bharat | Indian-accented English, 9.6 h, 117 speakers | **No licence in HF metadata** [U] | Gated (auto) | [P] metadata [HF](https://huggingface.co/datasets/ai4bharat/Svarah); stats [S] [arXiv 2305.15760](https://arxiv.org/abs/2305.15760) |
| Vaani | ARTPARK @ IISc (+ Google) | District-level spontaneous speech; SraVaani pretrained on 31,255 h covering 105 languages | CC-BY-4.0 | Gated (auto) | [P] [HF](https://huggingface.co/datasets/ARTPARK-IISc/Vaani); hours from [SraVaani card](https://huggingface.co/ARTPARK-IISc/SraVaani-1.5) |
| SPRING-INX | IIT Madras SPRING lab | ~2,000 h manually transcribed, 10 Indian languages (challenge subset: English 190 h, Hindi 188 h, Tamil 112 h…) | CC-BY-4.0 | Download from IITM | [S] [asr.iitm.ac.in/dataset](https://asr.iitm.ac.in/dataset) (via search summary) |
| Vistaar-train | AI4Bharat | 10,700+ h labelled, 12 languages (aggregation of public sets) | Repo MIT; component datasets keep their own licences | GitHub | [P] [GitHub](https://github.com/AI4Bharat/vistaar) |
| Voice Arena Monsoon hi-IN (public test) | Voice Arena | Conversational Hindi test set with lattice references | CC-BY-4.0, not gated | Open | [P] [HF](https://huggingface.co/datasets/VoiceArena/MonsoonASR-Open-ASR-leaderboard-hi-IN) |
| Rasa | AI4Bharat | Expressive speech (TTS-oriented), 13 language tags | CC-BY-4.0 | Gated (auto) | [P] [HF](https://huggingface.co/datasets/ai4bharat/Rasa) |
| FLEURS | Google | Read speech, 102 languages | CC-BY-4.0 | Open | [P] [HF](https://huggingface.co/datasets/google/fleurs) |
| CoSHE-500 | Trelis | Conversational Hinglish eval, 500 clips | **CC-BY-NC-4.0 (non-commercial)** | Open | [P] [HF](https://huggingface.co/datasets/Trelis/CoSHE-500) |
| MahaDhwani (SSL encoder, not data) | AI4Bharat | Conformer encoder pretrained on 279K h raw audio, 22 languages — used as Koyal's starting point | Not checked [U] | — | [P via Koyal card](https://huggingface.co/adalat-ai/koyal-hi-120m-1.0) |

Fine-tuning practice:
- NVIDIA published a guide to fine-tuning Nemotron 3.5 ASR ("how to fine-tune Nemotron 3.5 ASR to improve these languages, including before/after results"). [P] — [HF blog](https://huggingface.co/blog/nvidia/fine-tuning-nemotron-35-asr)
- Zencastr recipe: full-parameter noisy-student training in six rounds with an agreement filter against a teacher (Indic-Transcribe Core); 32,843 h unlabeled pool → 15,252 h kept; Voice Arena OI-WER 12.44 → 7.42. **Licence consequence: using Indic-Transcribe Core to select training transcripts led Zencastr to release the student under the Indic Open Model License**. [P] — [card](https://huggingface.co/zencastr/nemotron-3.5-asr-streaming-0.6b-hindi)
- Adalat (Koyal 600M): to extend Nemotron to Dravidian scripts they replaced the tokenizer (6,000-token SentencePiece) and trained a new RNN-T decoder, and added a full-context attention mode so one checkpoint does offline + streaming. [P] — [card](https://huggingface.co/adalat-ai/koyal-indic-600m-1.0)
- Community telephony fine-tune warns that some public Hindi/Hinglish sources "state no licence, so check your own position before commercial use." [P] — [card](https://huggingface.co/ankitsundriyal48032/hinglish-telephony-asr-nemotron-0.6b)

### Inferences
- A commercially clean fine-tuning stack for Hindi streaming is: Nemotron 3.5 ASR (OpenMDW-1.1) + CC-BY-4.0 corpora (IndicVoices, Kathbath, Shrutilipi, Vaani, SPRING-INX) + own call recordings; pseudo-labelling with Indic-Transcribe as teacher improves accuracy but may pull the result under IOML (as Zencastr concluded) — a legal check is needed before copying that recipe.
- For non-Hindi languages, starting from SraVaani-1.0-live (MIT) or following Koyal's tokenizer/decoder replacement on Nemotron are the two demonstrated routes.

### Gaps
- Exact hours per language for IndicVoices, Kathbath, Shrutilipi and Vaani's transcribed subset were not re-verified from primary sources this session.
- Svarah licence is not declared in HF metadata; GitHub repo not checked.
- No open telephony-band (8 kHz) Indic conversational training corpus was identified; Voice of India (telephonic) is closed.
- SPRING-INX details are from a search summary of the IITM page, not a direct read.
