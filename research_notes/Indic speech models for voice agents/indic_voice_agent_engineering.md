# Indic voice-agent engineering: challenges, evaluation, LLM/turn-taking and deployment (as of 25 Dec 2026)

Reading notes for the writer:
- "Vendor" = number published by the company whose product it flatters. "Independent" = academic paper or a third party with no model in the race. Several 2026 web leaderboards (indicllms.com, suhasbhairav.com, sthanika.ai, datoric.com, caller.digital, gpudesk.in, sonexlabs.com) are single-author or small-company sites whose methodology I did not audit; treat as indicative, not authoritative.
- Prices: currency stated per row; GST (18%) usually excluded.
- Local repo facts are from the checkout at `/home/user/pipecat` (HEAD `d2f810cb`, commit date 17 Nov 2026; top CHANGELOG entry is `1.11.0 - 2026-09-17`). Upstream docs describe newer releases (up to 1.18.0), so the checkout is behind upstream in places (flagged below).

---

## 1. Code-switching and script: Hinglish, transliteration, passing mixed-script text between ASR, LLM and TTS

### Takeaway
Script is a first-class design decision, not a detail: the same Hinglish audio can be legitimately written in Devanagari, Roman, or mixed script, and "right sound, wrong script" errors both break downstream components and distort WER. Production systems pick one canonical contract per hop (most commonly: ASR emits mixed script — Hindi in Devanagari, English in Latin — or Roman for downstream business systems; LLM is prompted to emit native script for Indic words with English terms kept in Latin; TTS gets that mixed-script text), and use transliteration tools only at the boundaries.

### Cited Findings
**How production/benchmark systems represent code-mixed speech**
- SquadStack's 8 kHz Hindi–English telesales benchmark uses human references that are "code-switched (Hindi in Devanagari, English in Latin)"; data is 16% low / 53% mid / 31% high code-mixing (863 calls, 5.53 h customer speech). (Vendor-published dataset, but ranks its own models alongside others.) — [SquadStack HF dataset card](https://huggingface.co/datasets/Squadstack/conversational-streaming-asr-benchmark)
- Sarvam's Saaras STT exposes an explicit output-style `mode`: `transcribe`, `translate`, `verbatim`, `translit`, `codemix` — i.e. script/format is a request parameter. — local file `/home/user/pipecat/src/pipecat/services/sarvam/stt.py` (line 94, `SarvamMode`)
- Sarvam customer story (vendor): at fintech Equal, "Transliteration is the dominant mode in production, accounting for roughly 97%" of speech-recognition calls — Indian-language audio is converted to Roman script because downstream financial-workflow systems consume Roman directly. — [Sarvam × Equal](https://www.sarvam.ai/stories/equal)
- Sarvam's Pipecat tutorial describes another pattern: Saaras auto-detects the source language and translates speech directly to English text "making Indian language speech comprehensible to English-based LLMs" (speech-translate → English LLM → translate/TTS). — [Sarvam docs: build voice agent with Pipecat](https://docs.sarvam.ai/api/integration/build-voice-agent-with-pipecat)
- Gnani (vendor research note, May 2026): a single Hinglish model uses a three-way vocabulary — Devanagari Hindi tokens, Latin English tokens, and a learned vocabulary for Latin-script (romanised) Hindi subwords. Reported Mixed Error Rate at switch points on Hinglish telephony: 17.9% (theirs) vs 48.7% for monolingual-Hindi-only routing, 29.3% for cascade LID+monolingual models (P95 ~420 ms), 31.2% for Whisper large-v3; their streaming P95 ~185 ms. All numbers are Gnani's own. — [Gnani: Code-Switching at 8kHz](https://www.gnani.ai/resources/research/code-switching-at-8khz)
- Bolna (vendor blog, Nov 2026): per-language slots — "each language on an agent gets its own speech recognition and voice model, for example Sarvam for Hindi and Deepgram for English". Language switching uses two listeners (one locked to the current language, one language-agnostic) and a turn-end "Switch" that ignores fillers ("haan", "okay"), borrowed English words like "EMI" inside a Marathi sentence, and numbers/OTPs; when it switches, STT, voice and prompt move together, adding "a few hundred milliseconds" on that turn only. Closely related languages (Hindi vs Marathi) are disambiguated by whole-sentence grammar. Tip from the post: ask vendors "for one recorded call that switches language twice". — [Bolna: multilingual conversationalist for India](https://www.bolna.ai/blog/multilingual-conversationalist-india)

**Evidence that script errors are a distinct failure mode**
- EUSIPCO 2026 paper on Hindi–English code-switched ASR (MUCS 2021): distinguishes WER from transliteration-normalised T-WER; the gap is the "right sound, wrong script" error. A Whisper encoder + frozen Krutrim-2 Indic LLM with a 27.8M-param adapter got 21.56% WER / 20.69% T-WER (gap 4.2% as reported) vs an 11.2% gap for the best Whisper decoder-only fine-tune; authors conclude Whisper's decoder is the main bottleneck for script consistency. — [EUSIPCO 2026 paper](https://eurasip.org/Proceedings/Eusipco/Eusipco2026/pdfs/0000156.pdf)
- BharatVoice-Bench (Datoric, third-party company; n≈160 samples so wide CIs): Whisper large-v3 scored WER 4.32 (432%) overall and 3.52 on code-switched data because it emits Latin transliteration for Indic-script references; AssemblyAI Universal-3 Pro showed "script collapse" (script-fidelity rate 0.414 vs 0.96–0.998 for ElevenLabs Scribe v2, Deepgram Nova-3, Sarvam Saaras v3, GPT-4o Transcribe). On Hindi–English by code-mix intensity (low→high CMI): Deepgram Nova-3 0.27→0.20, ElevenLabs Scribe v2 0.28→0.22, Sarvam Saaras v3 0.29→0.64, GPT-4o-mini Transcribe 0.19→0.66. — [BharatVoice-Bench](https://datoric.com/research/bharatvoice-bench) (page content could not be re-fetched in full; figures are from the search excerpt)
- Lahaja (Interspeech 2024, independent/AI4Bharat): adding 65 h of English–Hindi mixed data to an IndicVoices-only model improved Hindi WER 19.4 → 18.6, but adding synthetic code-mixed data on top of resource-rich training sets "does not help". — [Lahaja paper](https://www.isca-archive.org/interspeech_2024/javed24_interspeech.pdf)
- Voice of India (Interspeech 2026): strict single-reference WER "penalizes natural spelling variation in Indian languages, including non standardized spellings of code-mixed English origin words"; the benchmark therefore ships multiple transcript variants and scores with Orthographically-Informed WER (OIWER). — [Voice of India paper](https://www.isca-archive.org/interspeech_2026/bhogale26_interspeech.pdf)

**What script to hand the TTS**
- Flipkart (Joshi & Garera, 2023, Tacotron2-era): transliterating Roman input to a single native script works for code-mixed TTS, but mixed script is preferred because "pronunciation of regional tokens is more accurate in the native script". — [arXiv 2312.01103](https://arxiv.org/html/2312.01103v1)
- Dhvani TTS model card (self-reported, unverified): default front-end tags Latin-script words by language, rewrites Roman-script Hindi words into Devanagari and leaves English words in Latin; the author's metric was better for the Devanagari default (0.026 vs 0.104 when Roman Hindi was read as typed). — [Dhvani TTS](https://huggingface.co/Fealtyy/dhvani-tts)
- An open-source Hinglish TTS write-up notes the model responds to fine Devanagari distinctions (vowel length, nukta), and that CER is misleading across scripts (`kya` vs `क्या` → CER 1.0 though identical in speech). Self-evaluated on 30 sentences. — [hinglish-tts blog](https://harrrshall.github.io/hinglish-tts/)
- A deployed Hindi insurance bot (agency blog, Nov 2025): LLM responses are "post-processed for proper Devanagari rendering before TTS"; Sarvam Bulbul takes "native Devanagari … no romanization needed". — [Softech Infra case study](https://www.softechinfra.com/blog/hindi-voice-bot-tier-2-insurance-twilio-sarvam-claude-sonnet)
- The AI4Bharat/voiceofindia.ai TTS benchmark treats code-mixed input as its own test subset: "intra-sentential English insertions, transliteration-based mixing, and mixed-script sentences … a reliable breaking point for systems tuned on monolingual text" (4,164 of 5,357 benchmark sentences are code-mixed). — [voiceofindia.ai TTS methodology](https://voiceofindia.ai/methodology?tab=tts); [Interspeech 2026 paper](https://www.isca-archive.org/interspeech_2026/anand26b_interspeech.pdf)

**Open tools (table-ready)**

| Tool | What it does | Coverage / size | Source |
|---|---|---|---|
| AI4Bharat IndicXlit | Transformer transliteration, Roman↔native script | 21 Indic languages, ~11M params, trained on Aksharantar (26M word pairs) | [GitHub](https://github.com/AI4Bharat/IndicXlit); [Aksharantar paper](https://aclanthology.org/2023.findings-emnlp.4.pdf) |
| AI4Bharat IndicLID | Text language ID incl. **romanised** Indic text (first such LID) | 47 classes: 24 native-script + 21 Roman-script + English + Other; fast linear + slower LM classifier ensemble | [GitHub](https://github.com/AI4Bharat/IndicLID); [ACL 2023](https://aclanthology.org/2023.acl-short.71.pdf) |
| AI4Bharat IndicTrans2 | Open NMT across all 22 scheduled languages, multiple scripts | 5 scripts (Perso-Arabic, Ol Chiki, Meitei, Latin, Devanagari via script unification) | [AI4Bharat models](https://models.ai4bharat.org/) |
| indic_nlp_library | Unicode/text normalisation, script info, tokenisation, sentence splitting | Rule-based, Python | [GitHub](https://github.com/anoopkunchukuttan/indic_nlp_library) |
| AI4Bharat IndicOOV | Benchmark of ~1,300 Hindi/Tamil words for TTS OOV pronunciation: abbreviations, brands, code_mixed, company names, govt schemes, proper nouns (+ medical/navigation for Tamil) | Interspeech 2024 | [GitHub](https://github.com/AI4Bharat/IndicOOV) |

### Inferences
- A defensible default contract for a self-hosted Pipecat cascade: (a) ASR → mixed script (Devanagari + Latin) because that is what the best open references and benchmarks use and it preserves English entity spellings; (b) system-prompt the LLM to reply with Indic words in native script, English brand/product/acronym tokens in Latin, and no digits/symbols (see §2); (c) before TTS, run a deterministic pass that transliterates any stray romanised Hindi to Devanagari (IndicXlit / IndicLID-gated) only if the chosen TTS mispronounces Roman Hindi — test this per TTS model, since evidence for "Devanagari is better" is small-scale and self-reported.
- If downstream systems (CRM, slot validators) need Roman text, do that transliteration on a side branch, not in the LLM-facing path (the Equal pattern is the opposite choice and works when the LLM is strong at romanised Hindi).
- ASR models that cannot be pinned to a script (vanilla Whisper) need a script-normalisation post-step or should be excluded; otherwise both the LLM input and the evaluation are corrupted.
- Per-language model slots plus a conservative turn-end language switch (Bolna pattern) is implementable in Pipecat with service switching, but adds a per-switch latency hit; a single code-mix-capable ASR avoids it for Hindi–English.

### Gaps
- No independent, controlled study found comparing LLM-output script choices (Devanagari vs Roman vs mixed) across current neural/LLM-based Indic TTS models; available evidence is one 2023 paper and self-reported model cards.
- IndicXlit/IndicTrans2 inference latency numbers suitable for a real-time budget were not found; IndicTrans2 licence terms were not verified in this pass.
- Gnani's MER figures are unreplicated vendor numbers on a private test set.
- A second search for LLM-script guidance failed (rate limit); coverage here is thinner than for other questions.

---

## 2. Text normalisation for Indic TTS (numbers, lakh/crore, dates, phones, abbreviations, English words)

### Takeaway
Normalisation is where Indic TTS most often fails audibly (wrong-language digits, Western vs Indian number grouping, IDs read as magnitudes, acronyms dropped), and the published evidence favours a deterministic WFST/rule layer for latency and predictability, optionally backed by a small fine-tuned model for context-dependent cases; zero-shot prompting of small LLMs performed worst in the two comparisons found. Pipecat's built-in text transforms are English-only, so an Indic normaliser must be plugged in.

### Cited Findings
**What breaks**
- A hand-labelled 40-sentence code-mixed Hindi/English test (individual open-source project): naive `indic-numtowords` rules scored 43.6% WER — "they drop acronyms and read identifiers as magnitudes (`PNR-8392 → आठ हज़ार…`)"; a competitive regex rule engine reached 20.9% but "cannot handle acronym phonetics, digit-by-digit identifiers, code-mix locale, or context". Worst rule-engine buckets: `devanagari-mix` 87.5% WER, `otp+id` 57.9%, `phone` 57.1%, `year` 50%, `flight-code` 45.5%. A first LoRA adapter "failed on Devanagari script, slash dates, and comma-grouped lakh numbers" until those templates were added to training data. — [fast-indic-tts](https://github.com/Abhijit89Kumar/fast-indic-tts)
- AI4Bharat's TTS benchmark separates a **Symbolic** subset (raw numerals, formulas, operators — "how text arrives from most upstream applications and where normalization failures surface audibly") from a **Normalized** subset (fully verbalised) so that normalisation front-end quality is tested separately from pronunciation/prosody; 1,752 of 5,357 sentences are symbolic. — [voiceofindia.ai methodology](https://voiceofindia.ai/methodology?tab=tts); [Interspeech 2026 paper](https://www.isca-archive.org/interspeech_2026/anand26b_interspeech.pdf)
- Rater error taxonomy used in that arena: mispronunciation, hallucination, unnatural prosody, robotic artefacts, emotion mismatch, **code-switch error**, abrupt cut-off. — [voiceofindia.ai methodology](https://voiceofindia.ai/methodology?tab=tts)

**Open tools and measured comparisons (table-ready)**

| Approach / tool | Details | Reported result | Source |
|---|---|---|---|
| Kenpath `indic-text-normalization` | WFST (Pynini), extension of NVIDIA NeMo text normalisation; 19 Indian languages; 12 semiotic classes (cardinal, ordinal, decimal, fraction, date, time, telephone digit-by-digit, measure, money e.g. `₹500 → पांच सौ रुपये`, electronic, Roman numerals, abbreviations e.g. `Dr. → डॉक्टर`) | Publisher claims 1–5 ms per call, deterministic; argues LLM normalisation adds "too much latency and unpredictability" (vendor claim) | [GitHub](https://github.com/Kenpath/indic-text-normalization); [Kenpath page](https://kenpath.io/en/open-source/indic-text-normalization) |
| AI4Bharat `indic-numtowords` | Number→words rules | Used as baseline: judge-OK 0.647 (Wikipedia test) / 0.428 (message-style test); 43.6% WER on code-mixed test | [altslate model card](https://huggingface.co/altslate/indic-tts-normalizer-small); [fast-indic-tts](https://github.com/Abhijit89Kumar/fast-indic-tts) |
| `indic-tts-preprocess` 0.1.1 (PyPI) | Rules, Hindi and Marathi only | Judge-OK 0.157 / 0.102 across the 10-language tests (other languages unchanged) | [altslate model card](https://huggingface.co/altslate/indic-tts-normalizer-small) |
| `altslate/indic-tts-normalizer-small` | 300M-param seq2seq normaliser, 10 Indian languages; rupees, times, dates, years, %, decimals, phones, units, ordinals, ranges, cricket scores → native-script words | Judge-OK 0.807 / 0.762 (self-reported) | [HF model card](https://huggingface.co/altslate/indic-tts-normalizer-small) |
| Prompted small LLM (Qwen3-4B-Instruct) | Zero-shot prompt | Judge-OK 0.068 / 0.068 — worse than rules | [altslate model card](https://huggingface.co/altslate/indic-tts-normalizer-small) |
| Sarvam-1 base, 12-shot ICL | Few-shot | 49.9% WER — worse than rules | [fast-indic-tts](https://github.com/Abhijit89Kumar/fast-indic-tts) |
| Sarvam-1 + LoRA (0.94% params, 96 MB adapter) on synthetic corpus | Fine-tuned normaliser + G2P front-end | 7.96% WER, 62.5% exact match (62% relative WER reduction vs rule engine) | [fast-indic-tts](https://github.com/Abhijit89Kumar/fast-indic-tts) |
| Hosted TTS built-in preprocessing | Sarvam Bulbul: `enable_preprocessing` flag; "Always enabled for bulbul:v3 (cannot be disabled)" | n/a | local `/home/user/pipecat/src/pipecat/services/sarvam/tts.py` (lines 252–253) |
| indic_nlp_library | Unicode/script normalisation (not number verbalisation) | n/a | [GitHub](https://github.com/anoopkunchukuttan/indic_nlp_library) |

**Pipecat hooks**
- TTS services accept `text_transforms` (async callables `transform(text, aggregation_type)`) and `text_filters`; built-ins are `strip_markdown`, `expand_currency`, `expand_numbers`, `normalize_dates`, `expand_phone_numbers`, `expand_percentages`, `expand_units`, `normalize_acronyms`, `email_to_speech`, `replace_text`, bundled as `VoiceFormatter`. — local `/home/user/pipecat/src/pipecat/utils/text/transforms/__init__.py`; `/home/user/pipecat/src/pipecat/services/tts_service.py` (lines 180–245)
- The built-ins are English: `expand_numbers` uses `num2words` and docstring examples in English; `expand_currency` knows `₹` but verbalises as English "rupee/rupees/paisa/paise" with Western `\d{1,3}(,\d{3})*` grouping; no lakh/crore handling was found by grep. — local `/home/user/pipecat/src/pipecat/utils/text/transforms/numbers.py`, `/home/user/pipecat/src/pipecat/utils/text/transforms/currency.py` (lines 21–24)

### Inferences
- Recommended stack: (1) prompt the LLM to write amounts, dates and IDs in words in the target language (cheap, but unreliable alone — treat as first line only); (2) a deterministic Indic normaliser as a Pipecat `text_transforms` callable (Kenpath WFST or equivalent) for whatever digits/symbols slip through; (3) explicit rules for digit-by-digit classes (OTP, phone, account/PNR numbers) and Indian grouping (1,00,000 = एक लाख) because these were the worst rule-engine buckets; (4) a custom pronunciation lexicon / `replace_text` list for brands and acronyms (IndicOOV categories).
- Evaluate the TTS twice — on normalised and on symbolic text — to know whether a failure belongs to the model or to the front-end.
- When the TTS vendor normalises server-side (e.g. Bulbul v3, always on), double normalisation and conflicting conventions are a risk; test with raw digits to learn what the service does before adding a local layer.

### Gaps
- No independent head-to-head of normalisers on lakh/crore specifically; the two comparisons found are self-published by tool authors with small test sets (40 sentences; an LLM-judge metric).
- Kenpath's 1–5 ms latency claim is unverified.
- Did not find an AI4Bharat-published, maintained TTS text-normalisation library beyond `indic-numtowords`.

---

## 3. Telephony conditions in India: 8 kHz narrowband, codecs, noise, handsets, accents and dialects

### Takeaway
Published evidence consistently shows clean/read-speech WERs do not predict telephone performance: models at ~10–14% Hindi WER on read speech sit at 27–60% on spontaneous telephone speech, noise costs more than code-mixing, short utterances and low-resource languages/dialects are worst, and narrowband 2G-style codecs hurt much more than wideband paths. Neural bandwidth extension makes ASR worse, not better.

### Cited Findings
**Degradation evidence (table-ready)**

| Evidence | Condition | Result | Type | Source |
|---|---|---|---|---|
| Vistaar Hindi (2023) | Read (Kathbath) vs spontaneous telephone speech in regional Hindi (Gramvaani) | IndicWhisper 10.3 → 26.8; Google STT 14.3 → 59.9; Azure 13.6 → 42.3; Nvidia-large 12.7 → 42.6; IndicWav2vec 12.2 → 42.1 (WER %) | Independent (AI4Bharat) | [Vistaar paper](https://arxiv.org/html/2305.15386) |
| Gramvaani challenge data | Real field telephone recordings | "handset variability, channel variability, and different sampling rates" — mix of 8–48 kHz | Independent | [Gram Vaani ASR Challenge paper](https://www.cse.iitd.ernet.in/~aseth/Gram_Vaani_ASR_Challenge_Interspeech.pdf) |
| Lahaja (Hindi accents; 12.5 h, 132 speakers, 83 districts) | Multi-accent read + extempore | MMS 34.4, Whisper v3 32.4, Azure 28.6, Google Chirp 22.3, best IndicASR 14.3 (WER %) | Independent | [Lahaja](https://arxiv.org/html/2408.11440) |
| Svarah (Indian-accented English; 9.6 h, 117 speakers, 65 districts, 19 states) | Indian English vs LibriSpeech | Whisper-large 7.2 vs 2.7; Wav2Vec2-large 24.9 vs 1.8; Conformer-large 14.6 vs 2.1; Azure-IN 21.3; Google-IN 20.7 (WER %) | Independent | [Svarah GitHub](https://github.com/AI4Bharat/Svarah?tab=readme-ov-file); [paper](https://www.isca-archive.org/interspeech_2023/javed23_interspeech.pdf) |
| Voice of India (Interspeech 2026; unscripted telephone conversations, 15 languages, 139 regional clusters, 306,230 utterances, 536 h, 36,691 speakers; closed test set) | Audio quality quartile (MOS) | ElevenLabs Scribe 15.31 → 25.20; Gemini-3-Pro 13.42 → 23.44 (best → worst quartile, WER %) | Authors include Sarvam-affiliated researchers (Sarvam Audio ranks first) — treat ranking with care | [paper](https://www.isca-archive.org/interspeech_2026/bhogale26_interspeech.pdf) |
| Voice of India | Utterance duration | Amazon STT 10.45 (>5 s) → 18.74 (<2 s); Microsoft 10.90 → 18.59 | same | same |
| Voice of India | Speaking rate | U-shaped: IndicConformer 27.57 (slow), 24.75 (moderate), 27.53 (very fast) | same | same |
| Voice of India | Language/dialect | Even best model exceeds WER 20 on Bhojpuri (20.9) and Maithili (24.8); low-resource languages 4–5× Hindi WER; a 3.1–4.3% male-speaker penalty across architectures; some general models >100% WER from failed language detection/hallucination (e.g. GPT-4o-mini/AssemblyAI in Gujarati, Malayalam, Telugu; Deepgram Nova-3 Tamil 67.8, OmniASR Odia 89.8) | same | same |
| SquadStack 8 kHz benchmark (863 real Hinglish telesales calls) | Clean vs noisy calls | Semantic WER +4–12 points (Soniox 4.9 → 12.7; Cartesia 5.6 → 17.1) | Vendor dataset, open | [HF card](https://huggingface.co/datasets/Squadstack/conversational-streaming-asr-benchmark) |
| SquadStack | Low vs high code-mixing | +2–5 points ("Noise costs more than code-mixing") | same | same |
| SquadStack | Raw WER on real 8 kHz calls | 27–55% across 11 systems (semantic WER 9–22%) | same | same |
| arXiv 2606.09335 (Hindi, simulated at inference) | Codec/bandwidth | GSM (2G: 8 kHz + GSM codec) "consistently degrades"; simulated 3G narrowband/4G wideband "preserve accuracy close to the original 16 kHz"; Opus "only marginal degradation" | Independent | [arXiv 2606.09335](https://arxiv.org/html/2606.09335) |
| arXiv 2606.09335 | Upsampling 8k→16k | Classical resampling (soxr_hq, linear) "moderate loss"; neural restoration (VoiceFixer, AudioSR) "paradoxically worsen WER" | Independent | same |
| Caller Digital benchmark (Sep 2026; vendor blog, 5 languages, system under test not verified) | Codec path | 48 kHz 6.1% → Opus 16 k 7.4% → G.711 A-law 8 k 11.8% → AMR-NB 12.2k 14.6% → G.729 15.2% → tandem G.711→AMR-NB 19.7% → AMR-NB 4.75k 23.9% | Vendor | [Caller Digital](https://caller.digital/blog/8khz-narrowband-telephony-asr-tts-benchmark-india-2026) |
| Caller Digital | G.711 vs wideband by language | Hindi 5.4 → 10.2; Marathi 6.3 → 11.9; Bengali 6.8 → 12.7; Telugu 6.1 → 12.4; Tamil 6.0 → 13.1 | Vendor | same |
| Hyde (vendor, Feb 2026) | Fine-tuning a 0.6B model on 10,000+ h customer call-centre audio in the customer VPC | 21% WER vs 27–31% for leading STT vendors on the customer's validation sets; ~93 ms streaming latency | Vendor | [Hyde blog](https://hyde.ai/blog/post-training-sub-1b-voice-model) |

**Training/benchmark sets that cover these conditions**
- Kathbath / Kathbath-Hard (read; noisy variant), Gramvaani (telephone, regional Hindi), MUCS (incl. code-switching), FLEURS, CommonVoice, IndicTTS — all inside the Vistaar benchmark (12 languages). — [Vistaar GitHub](https://github.com/AI4Bharat/vistaar)
- IndicVoices / IndicVoices-Multilingual and Spring-INX are named as training sources for the best Lahaja models. — [Lahaja](https://arxiv.org/html/2408.11440)
- Vaani (district-level speech) is used as a Hindi benchmark in a Dec 2026 comparison: IndicConformer 13.2, BharatGen Shrutam-2 17.4, Whisper large-v3 26.8 Hindi WER (third-party vendor blog). — [Bolcho on-prem STT table](https://bolcho.pro/blog/on-prem-speech-to-text-tts-indian-languages)
- A 2022 code-switching system simply upsampled 8 kHz Hindi/Marathi/Odia audio to 16 kHz to match the model ("not going to add any information"). — [arXiv 2203.16578](https://arxiv.org/html/2203.16578v2)

**Pipecat telephony path**
- Exotel serializer: 8000 Hz default, **linear PCM** in and out (resample only). Plivo serializer: 8000 Hz **μ-law** (`audio/x-mulaw`) with `pcm_to_ulaw`/`ulaw_to_pcm`. — local `/home/user/pipecat/src/pipecat/serializers/exotel.py` (lines 29–158), `/home/user/pipecat/src/pipecat/serializers/plivo.py` (lines 16–242)

### Inferences
- Benchmarks to trust for a phone agent, in order: your own recorded calls > SquadStack 8 kHz set (Hinglish only) > Gramvaani / Voice-of-India-style telephone data > Kathbath-Hard > clean read sets. A model's FLEURS/Kathbath rank is weak evidence for telephony.
- For 8 kHz input to a 16 kHz model, use plain high-quality resampling (soxr) — do not insert neural super-resolution; prefer a model trained or fine-tuned on native 8 kHz data where available.
- The largest controllable wins are noise robustness and in-domain fine-tuning/custom vocabulary, not code-mix handling per se.
- Short-utterance weakness (<2 s: "haan", "nahi", numbers) matters disproportionately in voice agents, where most caller turns are short; test confirmations/negations/digits explicitly.

### Gaps
- No independent peer-reviewed study found that measures real (not simulated) Indian carrier paths (VoLTE AMR-WB vs 2G AMR-NB vs tandem transcoding) on Indic ASR; the only per-codec table is a vendor blog with undisclosed system and test set.
- Voice of India's test set is closed; per-model full tables could not be extracted in this pass.
- No quantitative evidence found specific to low-end handset microphones separate from channel effects.

---

## 4. Evaluation: benchmarks, metrics, leaderboards and running a fair in-house bake-off

### Takeaway
For ASR, choose on script-normalised, spelling-tolerant and meaning-weighted error (OIWER / T-WER / semantic WER) plus final-transcript latency on 8 kHz in-domain audio — raw WER overstates the problem ~3× and mis-ranks mid-table systems. For TTS, combine round-trip ASR WER/CER (intelligibility), blind pairwise native-speaker preference with error tags, and separate normalised / symbolic / code-mixed test subsets. Open Indic leaderboards now exist for both (Voice of India ASR + TTS arena, SquadStack 8 kHz, Spashta Audio-Bench), but each has a sponsor or coverage limit.

### Cited Findings
**ASR metrics**

| Metric | Definition / why | Source |
|---|---|---|
| Raw WER | (S+D+I)/N; on real Hinglish calls 27–55% across 11 systems | [SquadStack](https://huggingface.co/datasets/Squadstack/conversational-streaming-asr-benchmark) |
| Semantic WER | Meaning-changing errors ÷ reference words, judged per error by an LLM after deterministic alignment; 9–22% on same data; only 30–40% of raw errors change what an agent does (median 32%). Error classes: number, negation, name, commitment, content. Rank changes: Chirp 3 is 6th on raw WER, 9th on semantic WER | same |
| OIWER (orthographically-informed WER) / lattice WER | Accepts multiple valid spellings; "producing more stable system rankings" | [Voice of India paper](https://www.isca-archive.org/interspeech_2026/bhogale26_interspeech.pdf) |
| T-WER (transliteration-normalised) vs WER | Gap isolates wrong-script output | [EUSIPCO 2026](https://eurasip.org/Proceedings/Eusipco/Eusipco2026/pdfs/0000156.pdf) |
| MER at switch points | Mixed error rate measured at code-switch boundaries | [Gnani](https://www.gnani.ai/resources/research/code-switching-at-8khz) |
| CER | "particularly informative for morphologically rich and agglutinative Indian languages, where a single erroneous character can inflate word-level penalties" | [Spashta Audio-Bench, Interspeech 2026](https://www.isca-archive.org/interspeech_2026/dutta26_interspeech.pdf) |
| Script-fidelity rate (SFR), WER on code-switched subset | Composite used by BharatVoice-Bench | [BharatVoice-Bench](https://datoric.com/research/bharatvoice-bench) |
| Final-transcript latency (FTR P80) / TTFS | Time from end-of-turn finalize signal to final transcript, streamed in real time from a Delhi server; TTFS = FTR + 480 ms | [SquadStack](https://huggingface.co/datasets/Squadstack/conversational-streaming-asr-benchmark); method credited to [pipecat-ai/stt-benchmark](https://github.com/pipecat-ai/stt-benchmark) |

**ASR test sets (table-ready)**

| Set | Content | Use it for | Source |
|---|---|---|---|
| Vistaar (Kathbath, Kathbath-Hard, FLEURS, CommonVoice, IndicTTS, MUCS, Gramvaani) | 12 languages, mixed domains; IndicWhisper avg 13.6 Hindi | Broad per-language sanity check; Gramvaani for telephone | [GitHub](https://github.com/AI4Bharat/vistaar) |
| Lahaja | Hindi, 132 speakers / 83 districts, 12.5 h | Accent robustness for Hindi | [paper](https://arxiv.org/html/2408.11440) |
| Svarah | Indian English, 117 speakers / 65 districts, 9.6 h | English leg of Hinglish agents | [GitHub](https://github.com/AI4Bharat/Svarah?tab=readme-ov-file) |
| IndicVoices | Named as in-distribution comparison (M3: 13.1 vs Lahaja 14.3) | Spontaneous multi-language | [Lahaja paper](https://arxiv.org/html/2408.11440) |
| Voice of India | 15 languages, telephone, closed test set, OIWER | Production-like ranking; cannot self-run on test data | [paper](https://www.isca-archive.org/interspeech_2026/bhogale26_interspeech.pdf) |
| SquadStack conversational-streaming-asr-benchmark | 863 Hinglish telesales calls, 8 kHz PCM16, test-only | The only open real 8 kHz Hinglish agent set found; includes latency | [HF](https://huggingface.co/datasets/Squadstack/conversational-streaming-asr-benchmark) |
| Vaani | District-level speech | Dialect coverage | [Bolcho table](https://bolcho.pro/blog/on-prem-speech-to-text-tts-indian-languages) |

**Published ASR results worth citing as calibration**
- SquadStack leaderboard (semantic WER / raw WER / FTR P80 ms): Soniox v5 8.77 / 27.29 / 89.4; Arth V2 (SquadStack in-house) 8.85 / 29.14 / 67.0; Arth V1 9.17 / 29.83 / 67.0; Deepgram Nova 3 9.31 / 30.98 / 93.8; Sarvam Saaras v4 10.84 / 33.25 / 176.7; Cartesia ink-2 11.58 / 36.27 / 183.6; Gemini 3.5 Transcribe 11.93 / 35.82 / 264.2; OpenAI gpt-live-transcribe 12.30 / 38.14 / 830.8; Chirp 3 12.47 / 34.03 / n/a. Card warns systems within ~1 point should not be ranked; top four within ~0.5 point. No open self-hostable model is in the excerpted rows. — [SquadStack](https://huggingface.co/datasets/Squadstack/conversational-streaming-asr-benchmark)
- Voice of India: Sarvam Audio lowest WER in 13 of 15 languages, then Saarika 2.5 and Gemini 3 Pro; IndicConformer (open) and ElevenLabs Scribe v2 "moderate"; IndicConformer is placed in Tier I (≤20% WER) in the paper's tiering. Most models exceed WER 20 on most languages. FLEURS WERs (6.9–9.1%) are far lower than on this benchmark for the same models. — [paper](https://www.isca-archive.org/interspeech_2026/bhogale26_interspeech.pdf)
- The paper criticises public leaderboards for encouraging "dataset specific overfitting" and single aggregate WER per language "masking large performance differences across regions and dialects". — same

**TTS metrics and benchmarks**

| Metric / benchmark | Details | Source |
|---|---|---|
| TTS→ASR degradation (round-trip WER/CER) | Synthesised audio transcribed by IndicConformer as oracle, scored against target text; chosen because it has the lowest average WER on their ASR benchmarks | [Spashta Audio-Bench](https://www.isca-archive.org/interspeech_2026/dutta26_interspeech.pdf) |
| Predicted MOS (DNSMOS, P.808 predictors) | "model-predicted estimates, not human judgments" | same |
| Fréchet Audio Distance (VGGish) | Distributional realism | same |
| Blind pairwise preference (arena) | 4-way choice: A / B / both natural / neither; then issue tags and six axes — intelligibility, expressiveness, voice quality, liveliness, hallucinations, noise; overall vote locked before axis ratings | [voiceofindia.ai TTS methodology](https://voiceofindia.ai/methodology?tab=tts) |
| SpeechArenaBench (AI4Bharat, Interspeech 2026) | 5,357 sentences, 10 Indic languages, 16 domains, 7 TTS systems, 120K+ pairwise comparisons, 1,915 native raters from 22 states; subsets Normalized / Symbolic (1,752) / Code-mixed (4,164); dataset incl. audio and votes is public | [HF dataset](https://huggingface.co/datasets/ai4bharat/SpeechArenaBench); [paper](https://www.isca-archive.org/interspeech_2026/anand26b_interspeech.pdf) |
| IndicOOV | ~1,300 Hindi/Tamil IV/OOV words in 6–7 categories for pronunciation tests | [GitHub](https://github.com/AI4Bharat/IndicOOV) |
| Multi-ASR consensus intelligibility | 3-ASR agreement used by a small project (30 sentences) | [hinglish-tts](https://harrrshall.github.io/hinglish-tts/) |

- Field lesson on what moves naturalness: SquadStack reports a "20/80" split — TTS settings (speed, stability, emotion) contributed ~20% vs ~80% from hand-engineered dialogue (openers तो/अच्छा/देखिए, reformulators मतलब/यानी, tag questions ना/है ना, backchannels जी/बिल्कुल), mined from top human agents and validated by native speakers per language. (Vendor blog, Sep 2026; no numbers published.) — [SquadStack blog](https://www.squadstack.ai/en/blog/supporting-vernacular-is-easy-sounding-native-is-the-hard-part)

**End-to-end / agent-level tooling**
- Pipecat ships a behavioural eval framework (`pipecat eval run|suite`): scripted scenarios (latency, `text_contains`, expected function calls, LLM judge) and simulated callers with persona/goal and judged metrics; audio mode synthesises the user side (release suite uses Kokoro/Moonshine + a local Ollama judge). — local `/home/user/pipecat/AGENTS.md` (Testing section), `/home/user/pipecat/src/pipecat/evals/`, `/home/user/pipecat/evals/release/`
- Pipecat's STT latency table holds P99 time-to-final-segment values measured with VAD `stop_secs=0.2`, and tells users to re-measure for their region/self-hosted instance with `pipecat-ai/stt-benchmark`: `SARVAM_TTFS_P99 = 1.17` s, `SARVAM_REALTIME_TTFS_P99 = 1.00` s. — local `/home/user/pipecat/src/pipecat/services/stt_latency.py` (lines 1–62)
- Per-stage latency tracking is the reported lesson from a Bhashini pipeline build ("an end-to-end number tells you that you missed two seconds but not which stage to fix"). — [CodePrism Bhashini case study](https://codeprismtechnologies.com/case-studies/bhashini-multilingual-stt-tts-pipeline)

### Inferences
**A fair in-house bake-off (synthesised from the above):**
1. Data: 300–1,000 real caller turns per language from your own telephony path (8 kHz, your codec), stratified by noise (DNSMOS/NISQA quartile), code-mix index, utterance length (<2 s separately), gender and region; never used for tuning.
2. References: human, turn-separated, in the mixed-script convention; record accepted spelling variants for English-origin words (or apply transliteration-normalisation to both sides).
3. Normalise both hypothesis and reference identically (Unicode NFC, nukta/chandrabindu variants, numerals→words or words→numerals, punctuation) before scoring; report raw WER, CER, script-normalised WER, and semantic WER with error classes (numbers, negation, names are what break agents).
4. Stream audio in real time from the Indian region you will deploy in; measure final-transcript latency at P50/P80/P99 with your VAD settings, not vendor-reported latency.
5. Report bootstrap confidence intervals; do not rank systems within ~1 point (SquadStack) or with n≈160 (BharatVoice-Bench could not separate Saaras v3 from Nova-3, p=0.38).
6. TTS: test normalised, symbolic and code-mixed sentence sets plus an IndicOOV-style domain lexicon; score round-trip WER/CER with a fixed strong ASR (and ideally a second ASR to reduce oracle bias), then blind pairwise native-listener preference with error tags; play samples through the 8 kHz telephony path, since wideband quality differences may not survive G.711.
7. Finish with agent-level runs (Pipecat scripted + simulated scenarios) to check task success and latency under barge-in.
- Include in-house/fine-tuned models as peers in the same table (SquadStack notes comparing a domain-tuned model with general endpoints "is the usual way vendor benchmarks mislead" unless disclosed).

### Gaps
- No open, neutral **end-to-end Indic voice-agent** benchmark (task success over telephony in Indic languages) was found; the search attempt for this failed on a rate limit, so absence is not established.
- Speaker-similarity (voice-cloning) evaluation practice for Indic TTS: no Indic-specific source retrieved.
- Round-trip ASR intelligibility inherits the oracle ASR's own dialect/code-mix weaknesses; no source quantified this bias for Indic.
- Spashta Audio-Bench per-model results were not extracted.

---

## 5. LLM layer for Indic conversations: open-weight models, benchmarks, tokenisation cost

### Takeaway
By late 2026 several open-weight models handle Hindi tool-calling tasks near-ceiling on small product-style tests (Gemma 4 family, Sarvam-M 24B, Qwen 3.x, Krutrim-2), so the differentiators for a voice agent are tokeniser efficiency on Indic scripts (1.1–1.6× English for Gemma/Sarvam-30B-class tokenisers vs 3–7× for Qwen3 and Llama 3.x), time-to-first-token, and reliability of answering in the requested language. Knowledge benchmarks (MILU) separate models much more than agent-style tasks do, and thinking mode — which lifts MILU scores sharply — is usually unaffordable in a voice latency budget.

### Cited Findings
**Benchmarks**
- MILU (NAACL 2025, AI4Bharat): India-centric multi-task benchmark incl. regional/state exam content; 42+ LLMs evaluated; best was GPT-4o at 74% average accuracy at publication. — [MILU, ACL Anthology](https://aclanthology.org/2025.naacl-long.507)
- Third-party MILU 2026 re-run (sthanika.ai; 17 models, 79,608 questions; overall / Hindi): Qwen3.6-27B thinking-on 83.84 / 84.77; Sarvam-M 24B (thinking) 82.44 / 83.70; Sarvam-30B (thinking) 72.99 / 73.85; gpt-oss-20b 72.22 / 72.31; Qwen3.6-27B thinking-off 67.00 / 67.95; Mistral Small 3.1 24B 64.04 / 69.76; Gemma 3 27B 63.95 / 65.73; Llama 4 Scout 63.06 / 64.67; Gemma 4 12B 61.12 / 63.10; Gemma 3 12B 56.41 / 58.26; Gemma 3 4B 43.03 / 45.52; Sarvam-1 2B 28.63 / 29.10. Protocols differ by row (generative 0-shot vs log-likelihood 5-shot), so rows are not strictly comparable. — [sthanika.ai MILU 2026](https://sthanika.ai/research/milu-2026)
- Sarvam-30B model card (vendor): MILU 76.8 vs Gemma 27B 69.2, Mistral-3.2-24B 67.9, Qwen3-30B-Thinking 82.6, GPT-OSS-20B 73.7. — [HF sarvamai/sarvam-30b](https://huggingface.co/sarvamai/sarvam-30b)
- Sarvam-105B-1711 checkpoint (vendor blog, 22 Nov 2026): Tau2 customer-service tool use 46.2 → 85.5, IFBench 32.5 → 82.5, in-house "Indic suite" 30.1 → 79.1 (vs Gemma 4 31B 78.6, Gemini 3.5 Flash-Lite 79.7, Qwen3.8 27B 64.8, Nemotron 3 Super 39.5); BFCL v4 62.4 (Gemma 4 31B 68.8; Qwen3.8 27B 71.6); priced $0.15/M tokens (USD). — [Sarvam blog](https://www.sarvam.ai/blogs/sarvam-105b-1711)
- indicllms.com product-style tests (third-party; retrieval QA / tool calling / support routing / support reply / summarisation, then MMLU-Indic / IndicMMLU-Pro): Gemma 4 E4B 100/100/100/95.8/97.9, 47.3/31.3; Sarvam-M 24B 100/95.8/100/96.9/100, 47.0/35.0; Gemma 4 26B A4B 100/100/100/95.9/95.8, 57.3/44.6; Qwen3.8 27B 100/100/100/91.6/100, 58.2/42.1; Krutrim-2 12B 100/100/100/99.0/83.3, 41.3/22.1; Llama 3.1 8B 88.1/100/100/55.2/82.3, 34.2/19.6. Tool-calling is saturated (≥95.8 for all rows shown), so this test does not discriminate. — [indicllms.com](https://indicllms.com/)
- Suhas Bhairav Indic LLM leaderboard (single author; local quantised runs; hardware not verified here): product score / tokens-per-word (× English) / first token: Gemma 4 26B A4B 100.0 / 1.54 (1.1×) / 0.52 s; Gemma 4 E4B 100.0 / 1.54 / 0.16 s; Gemma 3 12B Q4 100.0 / 1.54 / 0.54 s; Sarvam-M 24B Q4 98.8 / 2.10 (1.6×) / 1.08 s; Krutrim-2 12B Q4 98.8 / 2.10 / 0.55 s; Aya Expanse 8B 97.1 / 3.26 (2.5×) / 0.65 s; Llama 3.1 8B 95.9 / 2.51 (2.1×) / 0.41 s; Qwen3 8B 89.6 / 4.50 (3.4×) / 0.53 s; Nemotron-4 Mini Hindi 4B 61.4; CoRover BharatGPT 3B Indic 57.1. "Answers in language" ranges 67–100%. — [Indic LLM Leaderboard](https://suhasbhairav.com/india/indic-llm/leaderboard)

**Tokenisation cost (tokens per word; lower is better)**

| Tokenizer | Hindi | Bengali | Tamil | Telugu | Kannada | Odia | Indic mean | Source |
|---|---|---|---|---|---|---|---|---|
| Sarvam-30B / 105B (262k vocab) | 1.31 | 1.21 | 1.47 | 1.45 | 1.51 | 1.43 | 1.50 | [Token Tax blog, 19 Dec 2026](https://akashicmarga.github.io/llm/tokenizers/indic/2026/12/19/The-Token-Tax-Shrinking-an-LLM-Vocabulary-for-Indian-Languages.html) |
| Gemma-3 (262k) | 1.31 | 1.21 | 1.47 | 1.78 | 1.92 | 3.51 | 1.88 | same |
| Sarvam-1 (68k) | 1.14 | 1.28 | 1.16 | 1.15 | 1.22 | 1.46 | 1.90 (Urdu 7.39) | same |
| GPT-4o o200k | 1.57 | 1.70 | 1.98 | 1.93 | 1.97 | 4.98 | 2.16 | same |
| Sarvam-M / Mistral Tekken (131k) | 1.80 | 2.05 | 2.18 | 2.26 | 2.21 | 12.87 | 3.23 | same |
| Qwen3 (152k) | 4.42 | 5.03 | 6.11 | 6.99 | 6.92 | 9.70 | 6.13 | same |
| Llama-3.2 (128k) | 2.52 | 5.76 | 7.65 | 8.29 | 8.86 | 12.16 | 6.80 | same |

- Parity ratio vs English (arXiv 2611.13058): Hindi — GPT-4 cl100k 4.78, Qwen2.5 4.43, DeepSeek-V3 2.81, Mistral-Nemo / Sarvam-M 1.79, GPT-4o 1.57, Sarvam-30B/105B 1.31, Sarvam-1 1.14; **Hinglish (romanised) is only 1.20–1.49× for all tokenisers**. — [arXiv 2611.13058](https://arxiv.org/html/2611.13058)
- Per-language overhead (same author site): Llama 3.1/3.2 need ~12.4 tokens/word for Kannada/Malayalam (≈7× English) vs Gemma 3/4 at 3.1; Qwen3 8.9–10.5 for Dravidian languages. — [Indic token overhead](https://suhasbhairav.com/india/indic-llm/leaderboard/token-overhead)
- Field observation: a Hindi bot's p50 round trip was 1.1 s vs 0.8 s for the same team's English stack, attributed partly to "Devanagari token expansion in the LLM output" and slower TTS first chunk. — [Softech Infra](https://www.softechinfra.com/blog/hindi-voice-bot-tier-2-insurance-twilio-sarvam-claude-sonnet)

**Pipecat**
- `SarvamLLMService` (OpenAI-compatible) accepts models `sarvam-105b` (default), `sarvam-105b-conversations`, `gemma4`, `glm5.2`, `deepseekv4-flash`; reasoning and wiki-grounding are model-gated. — local `/home/user/pipecat/src/pipecat/services/sarvam/llm.py` (lines 39–100)
- Self-hosted open-weight LLMs are reachable through the OpenAI-compatible and Ollama services present in the tree (`src/pipecat/services/openai`, `ollama`, `nvidia`, `together`, `groq`, `cerebras`, …). — local `/home/user/pipecat/src/pipecat/services/` (directory listing)

### Inferences
- Tokens-per-word translates directly into speech latency: output token rate ÷ tokens-per-word = words/second. At equal tokens/s, Qwen3 or Llama 3.x produce Hindi ~3× (and Dravidian text ~5–7×) slower than a Gemma/Sarvam-30B-class tokenizer, and consume context proportionally faster — a tokenizer check should precede any quality bake-off.
- Romanised Hinglish output is cheap for every tokenizer (1.2–1.5×) but pushes the script problem onto the TTS/normaliser (§1); native-script output is only cheap with Indic-aware tokenisers. This is a genuine trade-off to test, not a settled choice.
- Shortlist logic for a self-hosted Hindi-first agent: Gemma 4 mid-size (best tokenizer + low TTFT on third-party runs), Sarvam-30B (Indic tokenizer; vendor benchmarks), Qwen 3.x 27B with thinking off (strong but token-expensive in native script), Krutrim-2 12B; then verify tool-calling on your own schema in Hindi/Hinglish since public tool-calling tests are saturated.
- "Answers in the requested language" below 100% on several models implies a language-enforcement check (IndicLID on the LLM output) is worth adding before TTS.

### Gaps
- IndicGenBench, IndicQA, Navarasa and Airavata: no current (2026) results retrieved in this pass (search rate-limited); they are not covered above.
- No independent Indic **tool-calling under Hinglish/noisy-ASR input** benchmark found; Tau2/BFCL are English-centric and the Sarvam "Indic suite" is in-house.
- Licences and exact open-weight status of Sarvam-105B and Sarvam-M were not verified here (Sarvam-30B has a public HF card).
- Third-party leaderboard hardware/quantisation settings were not audited; TTFT figures are not comparable to GPU-server vLLM deployments.

---

## 6. Turn detection and VAD for Indic languages

### Takeaway
Pipecat Smart Turn v3.x explicitly covers Hindi, Marathi and Bengali (3 of 23 languages) — Hindi at ~90–93% accuracy, Marathi ~82–88%, Bengali ~84–85%, all below the model's ~94–95% English figure — and no other Indic language is listed. LiveKit's text-based turn detector lists Hindi only among Indic languages. Everything else (Tamil, Telugu, Kannada, etc.) falls back to VAD/silence endpointing or STT-side endpointing, where Indian practitioners tune silence windows of roughly 250–500 ms.

### Cited Findings
**Smart Turn (audio-based, open weights)**
- 23 languages: Arabic, Bengali, Chinese, Danish, Dutch, German, English, Finnish, French, Hindi, Indonesian, Italian, Japanese, Korean, Marathi, Norwegian, Polish, Portuguese, Russian, Spanish, Turkish, Ukrainian, Vietnamese. — [pipecat-ai/smart-turn](https://github.com/pipecat-ai/smart-turn)

| Version | Hindi acc. (FPR / FNR) | Marathi | Bengali | English | Source |
|---|---|---|---|---|---|
| v3.0 (Sep 2025 blog table) | 93.44% (FP 4.40 / FN 2.16), n=1,295 | 87.60% (8.27 / 4.13), n=774 | 84.10% (10.80 / 5.10), n=1,000 | 94.31% | [Daily blog](https://www.daily.co/blog/announcing-smart-turn-v3-with-cpu-inference-in-just-12ms) |
| v3.0 (HF benchmark file, later test set) | 89.95% (8.49 / 1.56) | 81.01% (15.76 / 3.23) | 78.70% (18.10 / 3.20) | 85.49% | [HF v3.0 benchmark](https://huggingface.co/pipecat-ai/smart-turn-v3/blob/main/benchmarks/smart-turn-v3.0.md?code=true) |
| v3.1 GPU (32 MB) | 93.36% (3.17 / 3.47) | 88.24% (6.20 / 5.56) | 85.10% (7.10 / 7.80) | 95.55% | [HF v3.1-gpu benchmark](https://huggingface.co/pipecat-ai/smart-turn-v3/blob/16c8130e06d3af59663be3fd7c9ac80624850e6c/benchmarks/smart-turn-v3.1-gpu.md) |
| v3.2 CPU (8 MB, bundled in Pipecat) | 90.11% (8.57 / 1.32), n=1,284 | 82.43% (15.12 / 2.45) | 83.80% (10.90 / 5.30) | 94.26% | [HF v3.2-cpu benchmark](https://huggingface.co/pipecat-ai/smart-turn-v3/blob/main/benchmarks/smart-turn-v3.2-cpu.md) |
| v3.2 GPU (report generated 7 Jan 2026) | 92.76% (3.66 / 3.58) | 88.11% (6.85 / 5.04) | 85.10% (7.50 / 7.40) | 94.71% (overall 93.71%, n=31,527) | [HF v3.2-gpu benchmark](https://huggingface.co/pipecat-ai/smart-turn-v3/blob/main/benchmarks/smart-turn-v3.2-gpu.md?code=true) |

- These are the maintainers' own test sets, which include synthetic TTS-generated data (dataset names `chirp3_*`, `orpheus_*`, `rime_2` alongside `human_5`, `human_convcollector_1`). — [HF v3.2-gpu benchmark](https://huggingface.co/pipecat-ai/smart-turn-v3/blob/main/benchmarks/smart-turn-v3.2-gpu.md?code=true)
- v3.1 release note: "the remaining 21 languages have similar performance in v3.1 compared to v3.0" (gains concentrated in two languages); 8 MB CPU variant and unquantised 32 MB GPU variant. — [Daily blog v3.1](https://daily.co/blog/improved-accuracy-in-smart-turn-v3-1)
- Local repo: `LocalSmartTurnAnalyzerV3` defaults to the bundled `smart-turn-v3.2-cpu.onnx`, expects 16 kHz audio (Whisper log-mel features), and takes no language parameter; no language list is documented in the module. Other turn analyzers present: `local_smart_turn_v2.py`, `local_coreml_smart_turn.py`, `http_smart_turn.py`, `krisp_viva_turn.py`. VAD options: Silero, Krisp VIVA, AIC Quail. — local `/home/user/pipecat/src/pipecat/audio/turn/smart_turn/local_smart_turn_v3.py` (lines 1–40), `/home/user/pipecat/src/pipecat/audio/turn/smart_turn/data/smart-turn-v3.2-cpu.onnx`, `/home/user/pipecat/src/pipecat/audio/vad/`
- Sarvam's Pipecat production guide: Pipecat's default user-turn stop strategy is `TurnAnalyzerUserTurnStopStrategy(LocalSmartTurnAnalyzerV3())`; `SarvamRealtimeSTTService` with `endpointing="vad"` (or legacy `SarvamSTTService` with `vad_signals=True`) replaces it with external, server-side endpointing. — [Sarvam Pipecat production guide](https://docs.sarvam.ai/api/integration/pipecat-production-guide); local `/home/user/pipecat/src/pipecat/services/sarvam/stt.py` (lines 131–158, 390–410) and example `/home/user/pipecat/examples/voice/voice-sarvam-realtime-turn-detection.py`

**LiveKit turn detector (text/transcript-based)**
- Supported: English, Spanish, French, German, Italian, Portuguese, Dutch, Chinese, Japanese, Korean, Indonesian, Turkish, Russian, **Hindi**. Vendor-reported Hindi true-positive rate 99.4%, true-negative rate 96.30% (highest TNR in their table; English 87.0%). — [LiveKit docs](https://docs.livekit.io/agents/build/turns/turn-detector)
- LiveKit's own end-of-turn leaderboard (vendor-run; score definition not verified here, lower appears better) Hindi column: LiveKit Turn Detector v1.1 = 7, v1.1-mini = 17, Deepgram Flux = 19, Inworld SAVA = 37, ultraVAD = 39, SmartTurn v3.2 = 43, VAD baseline = 49. — [LiveKit EOT bench](https://livekit.com/benchmarks/eot-bench)

**Indic practice**
- Bolna defaults VAD endpointing to 250 ms and advises 400–500 ms "for callers who pause mid-sentence (non-native speakers, elderly)", ~100 ms for fast sales scripts; its stage budget lists endpointing at 50–300 ms of a sub-600 ms target. — [Bolna latency docs](https://www.bolna.ai/docs/concepts/latency)
- A Hindi insurance bot chunked with Silero VAD at silence >380 ms and streamed chunks to Whisper, accepting occasional re-generation when a later chunk changed intent; saved ~400 ms p50. — [Softech Infra](https://www.softechinfra.com/blog/hindi-voice-bot-tier-2-insurance-twilio-sarvam-claude-sonnet)
- Language-switch logic must ignore fillers such as "haan"/"okay" at turn boundaries. — [Bolna blog](https://www.bolna.ai/blog/multilingual-conversationalist-india)

### Inferences
- Smart Turn's Hindi false-positive rate (premature "turn complete") on the CPU model shipped with Pipecat is ~8.6% vs ~3.7% for the GPU model — for Hindi/Marathi the GPU variant (or the HTTP analyzer pointing at it) is the better choice if a GPU is available; for Marathi CPU FPR is ~15%.
- Smart Turn was benchmarked at 16 kHz on largely clean/synthetic audio; its accuracy on 8 kHz telephone Hinglish is unmeasured. Budget an in-house check: label ~500 turn-final vs mid-turn pauses from real calls and compute FPR/FNR.
- For languages outside {Hindi, Marathi, Bengali}, plan on VAD + silence timeout (400–500 ms) or ASR-side endpointing, and treat semantic turn detection as unvalidated.
- LiveKit's and Pipecat's numbers are not comparable (different test sets, each vendor's own), and LiveKit's benchmark placing Smart Turn near the VAD baseline is a competitor-run result.

### Gaps
- No independent Indic end-of-turn study (Hindi filler/pause statistics, telephony) was found; the dedicated search was rate-limited.
- No published Smart Turn accuracy for Tamil, Telugu, Kannada, Malayalam, Gujarati, Punjabi, Odia or for code-mixed Hinglish specifically.
- Krisp VIVA turn model's language coverage was not checked.

---

## 7. Deployment: serving stacks, GPUs in Indian regions, data-residency and telecom rules

### Takeaway
Self-hosted Indic ASR is typically served from NeMo-format models (AI4Bharat IndicConformer; NVIDIA Parakeet "Indic" variant via Riva/NIM with streaming), and LLM-style TTS increasingly needs purpose-built engines rather than generic vLLM for concurrency. India-hosted GPUs are readily available (L4 ≈ ₹49/h, L40S ≈ ₹102/h, H100 ≈ ₹379/h on-demand at E2E Networks; hyperscaler Mumbai/Hyderabad cost more). The legal driver for in-India hosting today is sectoral (RBI payment-data storage; SEBI), not the DPDP Act, whose operative rules start ~13–14 May 2027 and impose localisation only on yet-to-be-specified data of Significant Data Fiduciaries; TRAI's 2025–2026 rules govern number series (140/1600) and now require pre-declaring automated (A2P) voice calls.

### Cited Findings
**Serving stacks**

| Component | Facts | Source |
|---|---|---|
| AI4Bharat IndicConformer-600M multilingual | Hybrid CTC+RNNT Conformer, 600M params, all 22 scheduled languages; per-language `.nemo` checkpoints (`indicconformer_stt_<lang>_hybrid_rnnt_large.nemo`) hosted on E2E object store | [HF](https://huggingface.co/ai4bharat/indic-conformer-600m-multilingual); [GitHub](https://github.com/AI4Bharat/IndicConformerASR) |
| IndicConformer licence/streaming | Listed as MIT, gated; "Streaming documented? No"; Hindi WER 13.2 on Vaani (third-party vendor table, Dec 2026) | [Bolcho](https://bolcho.pro/blog/on-prem-speech-to-text-tts-indian-languages) |
| Other self-hostable ASR in same table | IndicWhisper (MIT, 12 langs, no streaming); BharatGen Shrutam-2 (Apache-2.0 + naming policy, 12 langs, ~2B, batch only, Hindi 17.4 Vaani); Whisper large-v3 (Hindi 26.8 Vaani, not real-time out of the box); Indic-Transcribe (Bodhan AI/AI4Bharat; restricted "Indic Open Model License v1.0", 25 langs, 1.2B, 45 s cap, OIWER 8.7 avg / Hindi 3.5 on publisher's benchmark); Meta MMS is CC-BY-NC (non-commercial) | same |
| NVIDIA Parakeet 1.1B RNNT Multilingual (NIM/Riva) | Three variants: Multilingual (25 langs, auto-LID), Prompt (13 langs, language code required, better accuracy), **Indic** (bn-IN, hi-IN, ta-IN, en-US; auto-detect but no language code in output); streaming + offline; hi-IN also in default/prompt types | [NGC collection](https://catalog.ngc.nvidia.com/orgs/nvidia/collections/parakeet-1-1b-rnnt-multilingual); [ASR NIM support matrix, 30 Nov 2026](https://docs.nvidia.com/nim/speech/latest/reference/support-matrix/asr.html); [ASR NIM overview](http://docs.nvidia.com/nim/speech/latest/asr/index.html) |
| NVIDIA Riva licensing | Paid (NVIDIA AI Enterprise) per third-party table; streaming hi-IN; Bengali/Tamil/Telugu/Marathi via Riva Whisper | [Bolcho](https://bolcho.pro/blog/on-prem-speech-to-text-tts-indian-languages) |
| Pipecat ↔ NVIDIA | `NvidiaSTTService` (Riva gRPC; default hosted `nemotron-asr-streaming`; `model_function_map` selects model; language map contains only `hi-IN` among Indic codes); `nvidia/tts.py` has no Indic mapping | local `/home/user/pipecat/src/pipecat/services/nvidia/stt.py` (lines 59–84, 232–318), `/home/user/pipecat/src/pipecat/services/nvidia/tts.py` |
| LLM-based TTS serving | Anuvaya (vendor engineering note, 9 Dec 2026): moving an LLM-style TTS from Python + vLLM to a custom C++/CUDA engine raised concurrency on one 24 GB L4 from 3 to 240 live 24 kHz streams, first-audio 93 → 40 ms median, cold start 6 min → 2.6 s | [Inside Anuvaya](https://inside.anuvaya.com/notes/soma-tts-1-inference) |
| TTS connection warm-up | Pre-opening the TTS stream during LLM TTFT saved ~120 ms p50 (Sarvam cold first chunk ~250 ms) | [Softech Infra](https://www.softechinfra.com/blog/hindi-voice-bot-tier-2-insurance-twilio-sarvam-claude-sonnet) |
| Double buffering | Sarvam TTS buffers 50 chars server-side (`min_buffer_size=50`) after Pipecat's own sentence aggregation — tune to cut time-to-first-audio | [Sarvam Pipecat production guide](https://docs.sarvam.ai/api/integration/pipecat-production-guide) |
| Latency budget reference | Endpointing 50–300 ms + STT 50–150 + LLM first token 100–400 + TTS first chunk 80–200; target sub-600 ms (vendor target) | [Bolna docs](https://www.bolna.ai/docs/concepts/latency) |
| Observed real-world | 1.1 s p50 voice-to-voice on Jio 4G over 1,200 calls (Twilio + faster-whisper + Claude + Bulbul v2), Nov 2025 | [Softech Infra](https://www.softechinfra.com/blog/hindi-voice-bot-tier-2-insurance-twilio-sarvam-claude-sonnet) |
| Bhashini pipeline | ASR→MT→TTS behind one HTTP call, 14 languages, <2 s end-to-end; static prompts pre-synthesised and served from storage, only personalised fragments synthesised live | [CodePrism](https://codeprismtechnologies.com/case-studies/bhashini-multilingual-stt-tts-pipeline) |

**GPU pricing in India (on-demand, per GPU-hour, date-stamped)**

| Provider / region | GPU | Price | As of | Source |
|---|---|---|---|---|
| E2E Networks (India) | T4 16 GB | ₹30 ($0.45) | page read Dec 2026 | [E2E GPU cloud](https://www.e2enetworks.com/gpu-cloud) |
| E2E Networks | L4 24 GB | ₹49 ($0.57) | Dec 2026 | same |
| E2E Networks | L40S 48 GB | ₹102 ($1.20) | Dec 2026 | same |
| E2E Networks | A100 80 GB | ₹189 ($2.10) | Dec 2026 | same |
| E2E Networks | H100 80 GB | ₹379.05 ($3.99); H200 spot listed ₹88/h in pricing JSON | Dec 2026 | [E2E H100](https://www.e2enetworks.com/gpus/nvidia-h100); [pricing.json](https://www.e2enetworks.com/pricing.json) |
| E2E Networks | H200 141 GB / B200 180 GB | ₹502.55 ($5.29) / ₹759.05 ($7.99) | Dec 2026 | [E2E GPU cloud](https://www.e2enetworks.com/gpu-cloud) |
| Yotta Shakti Cloud | 1× H100 on-demand VM | ₹596 (page shows conflicting unit notes "per month"/"per hour"; hourly is the plausible reading) | read Dec 2026 | [Shakti Cloud pricing](https://shakticloud.ai/pricing) |
| Yotta Shakti Cloud | 1× L40S on-demand VM | ₹302 (same caveat); **conflicts** with ₹137 quoted by a third party on 24 Oct 2026 | Dec 2026 / Oct 2026 | [Shakti Cloud pricing](https://shakticloud.ai/pricing); contradicted by [Sonex Labs](https://www.sonexlabs.com/blog/gpu-prices-voice-ai-l4-l40s-h100) |
| Yotta Shakti Cloud | H100 2-GPU, 1-month reserved | ₹624.81 per GPU-hour incl. GST (aggregator's conversion) | 22 Dec 2026 | [GPU Desk](https://gpudesk.in/offers) |
| AWS Mumbai (ap-south-1) and Hyderabad (ap-south-2) | g6.xlarge (1× L4) | $0.9664/h on-demand in both; spot $0.4937 (Mumbai) / $0.5449 (Hyderabad) | aggregator, date not shown | [aws-pricing.com](https://aws-pricing.com/g6.xlarge.html) |
| AWS Mumbai/Hyderabad | g6e.16xlarge (1× L40S), 1-yr reserved no-upfront | $5.73297/instance-hour (≈₹625) excl. GST — note this is a large-CPU instance | price list 19 Dec 2026 | [GPU Desk](https://gpudesk.in/offers) |
| AWS (region not stated) | g6e.xlarge (L40S) on-demand / spot | $1.861 / $1.559 (₹177 / ₹148) | 24 Oct 2026 | [Sonex Labs](https://www.sonexlabs.com/blog/gpu-prices-voice-ai-l4-l40s-h100) |

**Data residency and telecom regulation (date-stamped)**

| Rule | What it says | Status at Dec 2026 | Source |
|---|---|---|---|
| DPDP Rules, 2025 | Notified by G.S.R. 846(E), Gazette 13/14 Nov 2025; phased: Rules 1, 2, 17–21 (Board) at publication; Rule 4 (Consent Managers) after 1 year (Nov 2026); Rules 3, 5–16, 22, 23 (notice, safeguards, breach, retention, SDF duties, cross-border) after 18 months — 13 or 14 May 2027 depending on source | Phase 3 not yet in force | [Delhi IT Dept OM](https://it.delhi.gov.in/sites/default/files/IT/generic_multiple_files/dpdp_om.pdf); [MeitY Lok Sabha reply 12 Aug 2026](https://sansad.in/getFile/lsapps/loksabhaquestions/annex/188/AU4091_ajtbM6.pdf); [Prodigy Legal](https://www.prodigylegal.com/corporate-counsel/guides/cross-border-data-transfer-dpdp-india) |
| DPDP cross-border (Act s.16, Rule 15) | Negative-list model: transfers allowed unless Government restricts a country; Rule 15 adds requirements on making data available to foreign States | No country notified / no order found as of 25 Nov 2026 (law-firm reading) | [Prodigy Legal](https://www.prodigylegal.com/corporate-counsel/guides/cross-border-data-transfer-dpdp-india); rule text: [DPDP Rules PDF](https://www.dpdpa.in/dpdpa_rules_2025/dpdpa_rules_english_2.pdf) |
| DPDP Rule 13(4) | Significant Data Fiduciaries must ensure Government-specified personal data and related traffic data are not transferred outside India | Applies May 2027; categories not yet specified | same; [Taxmann](https://www.taxmann.com/post/blog/data-localisation-cross-border-transfer-dpdp) |
| Data Protection Board | Chair + 4 members; recruitment advertised 6 Jun 2026 | Being constituted | [MeitY Lok Sabha reply](https://sansad.in/getFile/lsapps/loksabhaquestions/annex/188/AU4091_ajtbM6.pdf) |
| RBI Storage of Payment System Data (6 Apr 2018) | Entire payment-system data stored only in India; binds banks, payment system providers and their vendors/intermediaries; processing abroad allowed but data must be deleted abroad and returned within one business day / 24 h | In force | [Taxmann](https://www.taxmann.com/post/blog/data-localisation-cross-border-transfer-dpdp) |
| SEBI SaaS circular (3 Nov 2020) | Critical data of SEBI intermediaries using SaaS kept within India | In force | same |
| RBI recovery-call recording | Recording recovery calls and keeping records six months applies to banks, NBFCs, AIFIs from 1 Jan 2027 (secondary source; primary RBI text not checked) | Upcoming | [Bolcho DPDP note](https://bolcho.pro/news/dpdp-may-2027-call-recordings-contact-centres) |
| TRAI TCCCPR number series | 140xx series mandatory for promotional calls (all sectors); 1600xx series mandated for service/transaction calls by RBI/SEBI/IRDAI/PFRDA-regulated entities to existing customers and for government-to-citizen calls; tagging/blocking/filtering of 1600 calls not permitted | Press note 10 Jul 2026 | [TRAI PR 91/2026](https://trai.gov.in/sites/default/files/2026-07/PR_No91of2026.pdf) |
| TRAI Feb 2025 amendment | Promotional auto-dialer/robo calls only via 140 series; service/transactional auto-dialer calls via 1600 or other allotted series | Regulation dated 12 Feb 2025 | [TRAI regulation](https://www.trai.gov.in/sites/default/files/2025-02/Regulation_12022025.pdf) |
| TRAI Sep 2026 amendment (A2P voice) | Defines A2P calls as calls "initiated by an application, software system or automated platform without direct human dialing, including using autodialing, robo-calls and pre-recorded/artificial voice technologies"; every entity must pre-declare A2P use and CLIs to its TSP; undeclared A2P calls are treated as UCC; a termination charge of up to 0.05 per minute introduced as deterrent (currency unit not legible in the excerpt) | Press release 18 Sep 2026 | [PIB release](https://pib.gov.in/PressReleasePage.aspx?PRID=2311989&lang=1&reg=19); [TRAI PR 119/2026](https://www.trai.gov.in/sites/default/files/2026-09/PR_No119of2026.pdf) |
| AI disclosure on calls | One vendor's reading: TRAI's 2026 amendment "does not, on a reading of its text, require a caller to disclose that it is an AI"; but it states nothing in the regulations exempts senders from DPDP obligations (Explanation 3 to reg. 2(k)); DPDP notice duty (Rule 3, May 2027) "is likely to reach" data collected on AI calls | Secondary interpretation, not legal advice | [Bolcho DPDP note](https://bolcho.pro/news/dpdp-may-2027-call-recordings-contact-centres) |

**Self-hosting platforms**
- Dograh (BSD-2-Clause, self-hostable voice-agent platform; pitches India deployments): Dograh Cloud "has no India region", so in-India residency means self-hosting or its managed on-prem plan; Sarvam and Smallest AI built in; Exotel and Vobiz alongside Twilio/Plivo/Telnyx; notes that with hosted models "the audio reaches each provider" and the call itself still traverses the carrier; human transfer runs only on Twilio, Telnyx, Plivo, Cloudonix, Asterisk ARI. — [Dograh India page](https://www.dograh.com/hub/explore/self-hosted-voice-ai-agents-india); [GitHub](https://github.com/dograh-hq/dograh)

### Inferences
- A defensible self-hosted Indic stack on one India-region GPU node: streaming ASR (IndicConformer via NeMo/Triton — streaming must be engineered since it is not documented — or Parakeet-Indic via Riva NIM for hi/bn/ta only, licence cost applies), LLM on vLLM, TTS on a dedicated engine; L4 (₹49/h) suffices for ASR + small TTS, L40S/A100 for a 12–30B LLM.
- Indian providers undercut hyperscaler India regions by roughly 40–50% on L4/L40S list price (E2E ₹49 vs AWS ≈ $0.97 ≈ ₹90+ for L4, using the ~₹95/$ rate implied by E2E's own page), but hyperscalers offer two in-country regions for DR.
- Hosting in India is primarily a latency and sector-compliance decision (BFSI: RBI payment data; SEBI), plus future-proofing for DPDP Rule 13(4); DPDP alone does not currently force localisation. Using a foreign hosted STT/TTS/LLM API sends caller audio/text abroad — for BFSI payment data that is the constraint to design around.
- Outbound AI calling needs telecom-side compliance independent of the model stack: correct number series (140 vs 1600), DLT/TSP registration, and from the Sep 2026 amendment a pre-declaration of automated calling with CLIs.

### Gaps
- sherpa-onnx support for IndicConformer / Indic streaming models: no source retrieved (not verified either way).
- GCP (Mumbai/Delhi) and Azure India GPU prices were not retrieved; AWS figures are from third-party aggregators, not the AWS price page directly.
- Yotta Shakti Cloud pricing is inconsistent across sources (₹302 vs ₹137 for L40S) and its page's unit label is ambiguous — verify directly before quoting.
- Effective dates and full text of the TRAI Sep 2026 A2P amendment and the RBI recovery-call rule were not read in primary form; consult counsel for compliance conclusions.
- No published concurrency/latency numbers for IndicConformer under Triton/Riva found.
- IRDAI-specific and telecom-licence (DoT) rules for call recording were not researched.

---

## 8. What the local Pipecat checkout offers for Indic languages (read-only inspection)

### Takeaway
The checkout has broad Indic language-code coverage, first-class Sarvam STT/TTS/LLM services (the only India-specific vendor integration), India-relevant telephony serializers (Exotel PCM 8 kHz, Plivo μ-law 8 kHz), Smart Turn v3.2 bundled, and generic text-transform hooks — but no AI4Bharat/Bhashini service, no Indic text normalisation, and an NVIDIA STT language map with Hindi only. Self-hosted Indic models must be wired in via a custom service or OpenAI-compatible/Riva/Whisper-style endpoints.

### Cited Findings
- Checkout state: HEAD `d2f810cb08aade9fd718cbb1ed393851951cd556` (17 Nov 2026); `CHANGELOG.md` top entry `[1.11.0] - 2026-09-17`. — `/home/user/pipecat/CHANGELOG.md` (line 10)
- **`Language` enum** (`/home/user/pipecat/src/pipecat/transcriptions/language.py`): Assamese `AS`/`AS_IN` (58–59); Bengali `BN`/`BN_BD`/`BN_IN` (80–82); Indian English `EN_IN` (143); Gujarati `GU`/`GU_IN` (229–230); Hindi `HI`/`HI_IN` (243–244); Kannada `KN`/`KN_IN` (314–315); Konkani `KOK`/`KOK_IN` (318–319); Maithili `MAI`/`MAI_IN` (373–374); Malayalam `ML`/`ML_IN` (377–378); Marathi `MR`/`MR_IN` (385–386); Nepali `NE`/`NE_NP` (409–410); Odia `OR`/`OR_IN` (427–428); Punjabi `PA`/`PA_IN` (431–432); Sanskrit `SA` (456); Sindhi `SD`/`SD_IN` (459–460); Sinhala `SI`/`SI_LK` (463–464); Tamil `TA`/`TA_IN`/`TA_LK`/`TA_MY`/`TA_SG` (508–512); Telugu `TE`/`TE_IN` (515–516); Urdu `UR`/`UR_IN`/`UR_PK` (549–551). A grep for Bhojpuri (`BHO`), Dogri (`DOI`), Kashmiri (`KS`), Manipuri (`MNI`), Bodo (`BRX`), Santali (`SAT`) found no entries.
- **Sarvam services** (`/home/user/pipecat/src/pipecat/services/sarvam/`): `stt.py`, `tts.py`, `llm.py`, `_sdk.py`.
  - STT: `SarvamSTTService` (models `saaras:v3`, `saaras:v4`; default `saaras:v4`; language defaults to "unknown" = auto-detect; `mode` ∈ transcribe/translate/verbatim/translit/codemix; `vad_signals`, `high_vad_sensitivity`; sample rate default 16000) and a realtime service (`SarvamRealtimeSTTSettings`; supported realtime models `saaras:v3-realtime`, `saaras:v4`; `mode` and decoding `prompt` updatable in-band). Language map: bn, gu, hi, kn, ml, mr, ta, te, pa, Odia, en-IN, as; realtime map adds kok-IN, mai-IN, sd-IN; reverse map also recognises ur-IN. Note an inconsistency: Odia is sent as `od-IN` in the first map (line 86) and `or-IN` in the realtime map (line 890). — `/home/user/pipecat/src/pipecat/services/sarvam/stt.py` (lines 66–125, 131–334, 745–761, 805–921)
  - TTS: `SarvamTTSService` (WebSocket) and `SarvamHttpTTSService`; models `bulbul:v3` (default, 24 kHz, pace 0.5–2.0, temperature 0.01–1.0, preprocessing always on), `bulbul:v3-beta`, `bulbul:v2` (deprecated; API rejects it). Languages: bn, en-IN, gu, hi, kn, ml, mr, od (Odia), pa, ta, te — 11. — `/home/user/pipecat/src/pipecat/services/sarvam/tts.py` (lines 14–25, 60–82, 160–186, 220–241, 248–289)
  - LLM: `SarvamLLMService` (see §5). — `/home/user/pipecat/src/pipecat/services/sarvam/llm.py`
  - **Version drift:** upstream docs say `bulbul:v4-flash` is supported since pipecat-ai 1.13.0 and is the default in current docs, and realtime `saaras:v4` default since 1.17.0; the local `tts.py` has no `v4-flash`. — [Pipecat Sarvam TTS docs](https://docs.pipecat.ai/api-reference/server/services/tts/sarvam); [Sarvam Pipecat production guide](https://docs.sarvam.ai/api/integration/pipecat-production-guide); [Pipecat Sarvam STT docs](https://docs.pipecat.ai/api-reference/server/services/stt/sarvam)
  - Examples: `/home/user/pipecat/examples/voice/voice-sarvam.py`, `voice-sarvam-realtime.py`, `voice-sarvam-realtime-turn-detection.py`, `voice-sarvam-vad-http.py`; `/home/user/pipecat/examples/transcription/transcription-sarvam-realtime.py`; `/home/user/pipecat/examples/function-calling/function-calling-sarvam.py`; `/home/user/pipecat/examples/update-settings/{stt/stt-sarvam.py,tts/tts-sarvam.py,tts/tts-sarvam-http.py,llm/llm-sarvam.py}`.
- **No AI4Bharat or Bhashini service directory** exists under `/home/user/pipecat/src/pipecat/services/` (directory listing: anthropic … xtts; India-specific vendors present are `sarvam` and `smallest`).
- **Indic `Language` codes referenced per service file** (grep of `Language.<code>` under `/home/user/pipecat/src/pipecat/services/`):

| Service file | Indic codes mapped |
|---|---|
| `google/tts.py` | BN, EN_IN, GU, HI, KN, KOK, MAI, ML, MR, NE, OR, PA, SD, TA, TE, UR (+ `_IN` variants) |
| `google/stt.py` | BN, EN_IN, GU, HI, KN, ML, MR, NE, PA, TA, TE, UR |
| `azure/common.py` (STT+TTS) | AS, BN, EN_IN, GU, HI, KN, ML, MR, NE, OR, PA, TA, TE, UR |
| `aws/stt.py` | BN, EN_IN, GU, HI, KN, ML, MR, NE, OR, PA, TA, TE |
| `aws/tts.py` | EN_IN, HI |
| `elevenlabs/stt.py` / `elevenlabs/tts_base.py` | AS, BN, GU, HI, KN, ML, MR, NE, (OR in STT), PA, SD, TA, TE, UR |
| `gladia/stt.py`, `fal/stt.py` | AS, BN, GU, HI, KN, ML, MR, NE, PA, SA, SD, TA, TE, UR |
| `soniox/stt.py`, `soniox/tts.py`, `camb/tts.py` | BN, GU, HI, KN, ML, MR, PA, TA, TE, UR |
| `cartesia/tts.py` | BN, GU, HI, KN, ML, MR, OR, PA, TA, TE, UR |
| `smallest/stt.py`, `smallest/tts.py` | BN, GU, HI, KN, ML, MR, OR, PA, TA, TE |
| `meta/stt.py` | BN, HI, KN, MR, TA, TE |
| `speechmatics/stt.py` | BN, HI, MR, TA, UR |
| `whisper/base_stt.py` / `whisper/stt.py` | HI, KN, MR, NE, TA, UR / BN, HI, UR (as matched by grep) |
| `assemblyai/stt.py` | HI, MR, UR |
| `xai/stt.py`, `xai/tts.py` | BN, HI |
| `minimax/tts.py` | HI, TA |
| `nvidia/stt.py`, `deepgram/flux/stt_base.py`, `kokoro/tts.py`, `xtts/tts.py`, `inworld/tts.py`, `rime/tts.py`, `neuphonic/tts.py`, `asyncai/tts.py` | HI only |
| `nvidia/tts.py` | none |

- **Local/self-hosted-capable services in tree** that could front Indic models: `whisper` (faster-whisper/MLX), `nvidia` (Riva gRPC STT/TTS), `kokoro` (Hindi mapped), `xtts` (Hindi mapped), `piper`, `ollama`, OpenAI-compatible LLM services. — `/home/user/pipecat/src/pipecat/services/` (directory listing)
- **Smart Turn**: `/home/user/pipecat/src/pipecat/audio/turn/smart_turn/local_smart_turn_v3.py` (bundled model `/home/user/pipecat/src/pipecat/audio/turn/smart_turn/data/smart-turn-v3.2-cpu.onnx`, 16 kHz, no language argument), plus `local_smart_turn_v2.py`, `local_coreml_smart_turn.py`, `http_smart_turn.py`, `base_smart_turn.py`; alternative `/home/user/pipecat/src/pipecat/audio/turn/krisp_viva_turn.py`. The repo source does not document per-language support; that lives upstream ([smart-turn README](https://github.com/pipecat-ai/smart-turn)).
- **Telephony serializers** (`/home/user/pipecat/src/pipecat/serializers/`): `exotel.py` (`ExotelFrameSerializer`: Exotel Media Streams / Voicebot applet, 8000 Hz linear PCM, DTMF, auto hang-up), `plivo.py` (`PlivoFrameSerializer`: 8000 Hz μ-law), plus `twilio.py`, `telnyx.py`, `vonage.py`, `genesys.py`. No Vobiz or Ozonetel serializer in this checkout.
- **Text filters/aggregators/transforms**: `/home/user/pipecat/src/pipecat/utils/text/` — `base_text_filter.py`, `markdown_text_filter.py`, `base_text_aggregator.py`, `simple_text_aggregator.py`, `pattern_pair_aggregator.py`, `skip_tags_aggregator.py`; `/home/user/pipecat/src/pipecat/utils/text/transforms/` — `numbers.py`, `currency.py`, `dates.py`, `phone.py`, `percentages.py`, `units.py`, `acronyms.py`, `email.py`, `replacements.py`, `strip_markdown.py`, `voice_formatter.py` (English-oriented; see §2). TTS services take `text_transforms`, `text_filters`, and `text_aggregation_mode` (SENTENCE or TOKEN). — `/home/user/pipecat/src/pipecat/services/tts_service.py` (lines 149–291)
- **Audio front-end**: VAD — `/home/user/pipecat/src/pipecat/audio/vad/silero.py`, `krisp_viva_vad.py`, `aic_quail_vad.py`; noise filters — `/home/user/pipecat/src/pipecat/audio/filters/rnnoise_filter.py`, `krisp_viva_filter.py`, `koala_filter.py`, `aic_filter.py`.
- **Latency metadata and evals**: `/home/user/pipecat/src/pipecat/services/stt_latency.py` (Sarvam P99 TTFS values); `/home/user/pipecat/src/pipecat/evals/` and `/home/user/pipecat/evals/release/` (behavioural eval harness).

### Inferences
- To use AI4Bharat IndicConformer or another self-hosted Indic ASR, write a custom `STTService` (or `SegmentedSTTService`) subclass, or serve the model behind Riva and extend `NvidiaSTTService`'s language map beyond `hi-IN`.
- Languages absent from the `Language` enum (Bhojpuri, Dogri, Kashmiri, Manipuri, Bodo, Santali) would need custom handling if targeted.
- The natural insertion points for Indic normalisation/transliteration are a `text_transforms` callable on the TTS service (per-sentence, pre-synthesis) and a small processor between STT and the user aggregator (script normalisation of transcripts).
- Since noise is the largest ASR error driver (§3), the bundled noise filters (RNNoise is the open one) are worth A/B-testing on 8 kHz audio — but no evidence was found on their effect on Indic ASR accuracy.
- For reproducible work, either upgrade the checkout or pin expectations to what 1.11.0 exposes (no `bulbul:v4-flash`).

### Gaps
- Which exact Pipecat release the HEAD commit corresponds to is ambiguous (changelog says 1.11.0; commit date is two months later).
- Did not read every service's full language map line-by-line; the table is from a regex over `Language.<code>` references and may miss codes handled through generic fallbacks (e.g. base-language resolution).
- `docs/` in the checkout contains only API-doc config; narrative docs were consulted at docs.pipecat.ai instead.

---

## 9. Case studies / reference builds and lessons reported

### Takeaway
Published Indian deployments converge on the same lessons: build for telephone audio and Hinglish from day one, pick models per language rather than one model for all, measure per stage, pre-synthesise static prompts, and invest in dialogue writing and in-domain tuning more than in TTS knobs. Almost all of this evidence is vendor-authored; independent audited outcome data is scarce.

### Cited Findings

| Who | What was built / reported | Lesson | Evidence type | Source |
|---|---|---|---|---|
| SquadStack | Hinglish then Telugu/Kannada/Tamil voice agents; redBus feedback campaign: Hinglish first (Aug 2025), regional languages in sequence, Voice AI handling ~89% of leads by June 2026 at ~70% lower cost | Roll out language by language, hardening the workflow in the cleanest one first; calling cadence (same-day 1st/2nd attempt, next-day 3rd) and continuous script optimisation to reduce abrupt disconnects | Vendor case study | [SquadStack × redBus](http://www.squadstack.ai/case-study/success-story-with-redbus-feedback-collection) |
| SquadStack | "20/80 rule": naturalness is ~20% TTS configuration, ~80% dialogue engineering mined from top human agents and validated by native speakers; recognition for telephony "is a solvable problem" via model choice, domain tuning, custom vocabulary | Write native discourse markers per language; validate on real phone calls | Vendor blog | [SquadStack blog](https://www.squadstack.ai/en/blog/supporting-vernacular-is-easy-sounding-native-is-the-hard-part) |
| SquadStack | Open 8 kHz Hinglish ASR benchmark with semantic WER and latency | Decide on meaning-changing errors and final-transcript latency; in-house tuned ASR matched best commercial APIs at lower latency (67 ms vs 89–94 ms FTR P80) | Vendor, open data | [HF dataset](https://huggingface.co/datasets/Squadstack/conversational-streaming-asr-benchmark) |
| Bolna | 500,000+ calls/day; several thousand concurrent at peak; ~40% less engineering time on latency/quality workarounds after adding Cartesia | "Predictable performance mattered more than peak benchmarks" | Vendor (Cartesia customer story, Feb 2026) | [Cartesia × Bolna](http://www.cartesia.ai/customers/bolna) |
| Bolna | Per-language ASR/TTS slots; conservative turn-end language switch; sub-600 ms target with 250 ms default endpointing | Don't switch language on fillers, loanwords, numbers; swap in better per-language models without touching the agent | Vendor docs/blog | [Bolna blog](https://www.bolna.ai/blog/multilingual-conversationalist-india); [latency docs](https://www.bolna.ai/docs/concepts/latency) |
| Sarvam × Equal (fintech) | ~97% of STT calls use transliteration (Roman) mode for downstream financial systems | Choose ASR output script for the consumer of the text | Vendor customer story | [Sarvam](https://www.sarvam.ai/stories/equal) |
| Gnani | Telephony-native 8 kHz unified Hinglish ASR; claims training on 14M hours; cascade LID costs ~2× latency and still loses at switch points | Avoid LID→monolingual cascades for intra-sentence switching | Vendor research note | [Gnani](https://www.gnani.ai/resources/research/code-switching-at-8khz) |
| Hyde | Post-trained 0.6B ASR on 10,000+ h of a customer's call-centre audio inside the customer VPC in a 5-day window: 21% WER vs 27–31% vendors; ~93 ms streaming; 20× faster than Whisper-v3-turbo on CPU | Small in-domain fine-tuned models beat general frontier APIs on a customer's own calls | Vendor blog | [Hyde](https://hyde.ai/blog/post-training-sub-1b-voice-model) |
| Softech Infra (Tier-2 insurance agent, Indore) | Twilio + faster-whisper + Claude Sonnet 4.5 + Sarvam Bulbul v2; 1.1 s p50 on Jio 4G over 1,200 calls; 68% inbound fully resolved | Pre-warm TTS (~120 ms saved); VAD-chunked streaming STT (~400 ms saved, with occasional regeneration); Hindi costs extra latency vs English | Agency blog (self-reported) | [Softech Infra](https://www.softechinfra.com/blog/hindi-voice-bot-tier-2-insurance-twilio-sarvam-claude-sonnet) |
| CodePrism on Bhashini | Citizen survey pipeline ASR→MT→TTS, 14 languages live, <2 s end-to-end | Track latency per stage; pre-synthesise static content, stitch in live personalised fragments | Agency case study | [CodePrism](https://codeprismtechnologies.com/case-studies/bhashini-multilingual-stt-tts-pipeline) |
| Dograh | Open-source (BSD-2) self-hosted voice-agent platform with Sarvam/Smallest and Exotel/Vobiz | Residency requires self-host; hosted model APIs still receive audio | Vendor/open-source docs | [Dograh](https://www.dograh.com/hub/explore/self-hosted-voice-ai-agents-india) |
| Sarvam | Pipecat production guide: watch default smart-turn strategy vs server endpointing, TTS model default, 50-char server buffer on top of sentence aggregation | Remove double buffering; set model explicitly | Vendor docs | [Sarvam guide](https://docs.sarvam.ai/api/integration/pipecat-production-guide) |

### Inferences
- The recurring pattern for a new builder: start with Hinglish on real telephony, establish a per-stage latency and semantic-WER baseline, then add languages one at a time with native-speaker review of scripts; expect ~0.8–1.2 s voice-to-voice on Indian mobile networks with cascaded hosted components, and treat sub-600 ms as a vendor target that requires co-located, streaming, self-hosted components.
- Model choice is unstable (vendors swap per-language models as better ones appear), so architect for swappability — which Pipecat's service abstraction supports — and keep the in-house bake-off (§4) as a standing regression suite.

### Gaps
- No engineering write-ups retrieved for Vodex, Haptik, Yellow.ai, CoRover, or named banks; searches in this pass did not surface them (CoRover's BharatGPT 3B appears only as a low-scoring row on a third-party LLM leaderboard, §5).
- No independently audited containment/resolution-rate data for any Indic voice agent; all outcome numbers are self-reported.
- Official Bhashini (MeitY) deployment statistics and API latency SLAs were not retrieved; the Bhashini evidence is one integrator's case study.
