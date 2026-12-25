# TTS benchmark compendium for a real-time voice agent: open-weight models against commercial systems (snapshot 25 December 2026)

Reading notes for the report writer:

- Every table was regenerated from the primary file, API response or page payload named above it, retrieved on **2026-12-25** unless another date is given. Nothing is interpolated; "n/a" or "not evaluated" means the source has no value.
- "Independent" means the benchmark operator does not sell a TTS model that is ranked on it. "Vendor-run" means it does.
- Licence columns repeat what each board lists. They are not a legal check; the licence audit is a separate workstream. "NOT commercial" means the board flags the weights as not usable commercially.
- **Gepard (nineninesix, Apache-2.0) and KaniTTS appear on none of the independent boards in this file.** Every Gepard number below is published by its vendor: the model cards, the vendor's technical report (arXiv 2609.04222, which calls the release "v0.0.1"), the Gepard 1.1 benchmark report, three vendor blog posts and two vendor code repositories.
- Elo values are fitted separately on each board. They cannot be compared across boards, categories or languages.

## 1. Human-preference arenas: where every open model ranks, and where Gepard and KaniTTS appear

### Takeaway
On the one large independent preference board (Artificial Analysis, 113 models) the best open-weights model is Fish Audio Drama 3 at Elo 1281 (#12), but its weights are non-commercial; the best commercially usable open model is Ming-3.0-tts at 1175 (#31), 167 Elo below Eleven v4 (1342) and 185 below the leader. Gepard and KaniTTS are on no human-preference arena, so the model the project plans to use has no blind listening evidence at all.

### Cited Findings

#### Benchmark records

| Arena | Run by (independent or vendor) | What is measured and how | Snapshot read | Data and harness open? |
|---|---|---|---|---|
| Artificial Analysis Speech Arena, Provider Voice | Artificial Analysis, an analyst firm that states it takes no compensation from providers for listing or outcomes. Independent. | Blind two-way choice on the same text, voices matched on gender and accent, clips loudness-normalised. Most ratings come from a paid panel of native English speakers living in the US or UK. Prompts cover customer service, entertainment, knowledge sharing and assistants. A Bradley–Terry model fit by maximum likelihood, reported "on the standard Elo scale" with 95% CI and recomputed several times a day. One model per arena is fixed at 1000 (the Zonos-v0.1 row reads exactly 1000). No tie option. | Page data, 2026-12-25. 113 models, 20 flagged open weights. | No. Votes, prompts and harness are not published; a model can only be added by Artificial Analysis. |
| Artificial Analysis Speech Arena, Controlled Voice | Same. Independent. | Same protocol, but both systems clone the same reference voice (8 professionally recorded English voices; one male and one female native speaker for each of Spanish, French, German, Portuguese, Japanese, Hindi, Mandarin Chinese, Arabic and Vietnamese, judged by raters whose first language it is). The OpenAudio S1 row reads exactly 1000. | Page data, 2026-12-25. 59 models in English, 9 further language boards. | No. |
| TTS Arena V2 | Community project on Hugging Face (organisation TTS-AGI; the site says "Built by mrfakename"). Independent. | Blind two-way votes from signed-in Hugging Face users (account at least 30 days old). Prompts are typed by voters, capped at 1,000 characters; the main board uses English prompts. One Bradley–Terry fit, ranked by a conservative lower bound; 100 votes to be listed, "preliminary" below 300. Each model also gets a rating per prompt domain (conversational, narration, expressive, hard text). | Public API, 2026-12-25. 36,608 votes, 4,114 voters, 51 models. | Code is public under Apache-2.0 (web app, provider router and rating maths); scores are served by a public API. Raw vote logs were not found. Models are added by the maintainers. |
| Vapi Humanness Index | Vapi, a voice-agent platform. It sells orchestration, not a TTS model, and states the Index is independent of its product. Platform vendor. | Blind two-way votes on a customer-support line. Every model speaks with the same cloned source voice, and a human recording of the same line anchors the scale at 100. Elo per model. Only models that can clone a voice are listed. | Public API, 2026-12-25. 32 models plus the human baseline, 14,858 unique votes. | Code Apache-2.0, standings CC BY 4.0. Adding a model needs Vapi's licensed source voices, so only maintainers can do it. |
| Coval Voice Arena | Coval, which sells voice-agent testing and has no TTS model. Independent of TTS vendors. | Blind A/B votes on "which one sounds more human", with ties allowed; the voter types a prompt (up to 500 characters) and picks a domain (customer service, healthcare, sales, receptionist or booking, other). Bradley–Terry fit extended for ties (Davidson) with bootstrapped confidence intervals. Hosted APIs only. | Public API, computed 2026-12-25 06:01 UTC, method version `davidson-bt-002`. 24 entries with 1 to 164 votes each; 23 are still "preliminary". | Harness repository is public; the arena's votes were not found as a download. |
| YodaLingua TTS Arena | Hugging Face user Thomcles (community). | Blind two-way votes, no account needed, 29 languages, regularised Bradley–Terry. Also reports WER, CER, speaker similarity and RTF on 60 clips per model and language. | Public API, 2026-12-25; data release `arena-v3-api-complete-2026-09-16`. English: 18 models, every rating "Provisional" at 59–60 votes. | English outputs and votes are a public dataset (`Thomcles/YodaLingua-TTS-Arena-English`). |
| Banaxi-Tech TTS Arena | Hugging Face user Banaxi-Tech, who also enters two of its own models. Participant-run. | Blind two-way votes between small CPU-class models, one fixed voice each, loudness-matched. Elo seeded from an automatic score. | Space page, 2026-12-25. 10 models, 92 rated battles. | Space only. |
| Pendrokar TTS Spaces Arena | Hugging Face user Pendrokar (community). | Votes between public Hugging Face Spaces. | Dataset file read 2026-12-25. | The published summary file holds only per-sentence rejection tallies, so no ranking could be extracted. |

- Sources for the records: Artificial Analysis methodology — [Artificial Analysis](https://artificialanalysis.ai/methodology/text-to-speech); TTS Arena V2 — [Space](https://huggingface.co/spaces/TTS-AGI/TTS-Arena-V2), [source repository](https://github.com/TTS-AGI/TTS-Arena) and [API](https://tts-agi-tts-arena-v2.hf.space/api/models); Vapi — [repository README](https://github.com/VapiAI/humanness-index) and [API](https://humannessindex.vapi.ai/api/models); Coval Voice Arena — [page](https://benchmarks.coval.ai/arena/leaderboard), [API](https://benchmarks.coval.ai/api/arena/leaderboard) and [repository README](https://github.com/coval-ai/benchmarks); YodaLingua — [Space README](https://huggingface.co/spaces/Thomcles/yodalingua-tts-arena) and [API](https://thomcles-yodalingua-tts-arena.hf.space/api/leaderboard/en); Banaxi — [Space](https://huggingface.co/spaces/Banaxi-Tech/TTS-Arena); Pendrokar — [Space](https://huggingface.co/spaces/Pendrokar/TTS-Spaces-Arena).
- Two further TTS-AGI Spaces serve no leaderboard at this snapshot: the Hub reports the runtime stage `PAUSED` for `TTS-AGI/Voice-Clone-Arena` (last modified 2 July 2025) and for `TTS-AGI/speech-performance-arena` (last modified 13 November 2026) — [Voice-Clone-Arena Space metadata](https://huggingface.co/api/spaces/TTS-AGI/Voice-Clone-Arena); [speech-performance-arena Space metadata](https://huggingface.co/api/spaces/TTS-AGI/speech-performance-arena)

#### Artificial Analysis, Provider Voice: full ranking (US and UK accents pooled, 113 models)

- The page's own FAQ states that 113 models are listed and 20 are open weights, that "Fish Audio Drama 3 is the highest-ranked open weights model" at Elo 1281, and that Kokoro 82M v1.0 is the cheapest listed model at $0.65 per 1M characters with Elo 1060 — [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice)
- Full table from the page payload — [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice):

| # | Model (creator) | Elo ±95% CI | AA open-weights flag | $ / 1M chars |
|---|---|---|---|---|
| 1 | Qwen-Audio-3.1-TTS-Plus (Alibaba) | 1360.3 ±17 | — | 19.31 |
| 2 | Mistral Voxtral 3.1 TTS (Mistral) | 1347.6 ±17 | — | 13 |
| 3 | Fish Audio S3 Pro (Fish Audio) | 1344.0 ±17 | — | 15 |
| 4 | Eleven v4 Turbo (ElevenLabs) | 1343.5 ±13 | — | 40 |
| 5 | Eleven v4 (ElevenLabs) | 1342.0 ±13 | — | 80 |
| 6 | MOSS-TTS-2.0-Pro-Preview (MOSS AI) | 1308.8 ±15 | — | 2.99 |
| 7 | StepAudio 3 TTS (StepFun) | 1308.7 ±14 | — | 14 |
| 8 | Lightning V3.1 Pro (Oct 2026) (Smallest.ai) | 1300.6 ±16 | — | 19.5 |
| 9 | Simba 3.5 (SpeechifyAI) | 1300.1 ±14 | — | 6.58 |
| 10 | Sonic 3.6 (Cartesia) | 1297.4 ±11 | — | 49 |
| 11 | Gemini 3.8 Flash TTS (Google) | 1288.5 ±11 | — | 16.49 |
| 12 | Fish Audio Drama 3 (Fish Audio) | 1281.2 ±14 | open weights, NOT commercial | 15 |
| 13 | Realtime TTS-2 (Inworld) | 1277.1 ±12 | — | 20.83 |
| 14 | Gemini 3.8 Flash-Lite TTS (Google) | 1270.2 ±11 | — | 11.03 |
| 15 | Qwen-Audio-3.0-TTS-Plus (Alibaba) | 1264.8 ±11 | — | 19.31 |
| 16 | Simba 3.2 (SpeechifyAI) | 1257.1 ±10 | — | 6.58 |
| 17 | Fish Audio Drama 3 Preview (Fish Audio) | 1239.9 ±12 | open weights, NOT commercial | 15 |
| 18 | Breeze TTS 2 (BreezeBlue) | 1233.5 ±11 | open weights, NOT commercial | 34 |
| 19 | Gemini 3.1 Flash TTS (Google) | 1221.4 ±10 | — | 18.31 |
| 20 | StepAudio 2.5 TTS (Aug 2026) (StepFun) | 1218.8 ±11 | — | 85 |
| 21 | v3 Conversational (ElevenLabs) | 1217.4 ±11 | — | 50 |
| 22 | Realtime TTS-2 Flash (Inworld) | 1216.2 ±11 | — | 10.42 |
| 23 | Mistral Voxtral 3 TTS (Mistral) | 1211.1 ±12 | — | 13 |
| 24 | AssemblyAI-TTS-1 (AssemblyAI) | 1205.0 ±13 | — | 15 |
| 25 | Eleven v3 (ElevenLabs) | 1198.5 ±9 | — | 100 |
| 26 | Sonic 3.5 (Cartesia) | 1198.4 ±10 | — | 49 |
| 27 | Luna TTS (VUI Labs) | 1182.0 ±10 | — | 15 |
| 28 | Soniox TTS Real-Time v2 (Soniox) | 1182.0 ±10 | — | 14.23 |
| 29 | Gradium TTS (Oct 2026) (Gradium) | 1180.5 ±12 | — | 47.78 |
| 30 | Fish Audio S2.1 Pro (Oct 2026) (Fish Audio) | 1177.8 ±11 | — | 15 |
| 31 | Ming-3.0-tts (Ant Group) | 1174.8 ±11 | open weights, commercial use | n/a |
| 32 | Speech 2.8 HD (MiniMax) | 1171.8 ±9 | — | 100 |
| 33 | Gradium TTS (Sep 2026) (Gradium) | 1171.7 ±11 | — | 47.78 |
| 34 | SpaceXAI TTS (SpaceXAI) | 1166.2 ±11 | — | 15 |
| 35 | Azure HD 2.5 (Microsoft) | 1157.9 ±10 | — | 22 |
| 36 | Falcon 2 (Murf AI) | 1156.7 ±11 | — | 10 |
| 37 | Gradium TTS (Aug 2026) (Gradium) | 1154.6 ±11 | — | 47.78 |
| 38 | Speech 2.8 Turbo (MiniMax) | 1151.1 ±10 | — | 60 |
| 39 | Falcon 2.1 (Murf AI) | 1149.4 ±13 | — | 10 |
| 40 | Async Flash v1.5 (async) | 1138.4 ±11 | — | 10.1 |
| 41 | Step TTS 2 (Mar 2026) (StepFun) | 1135.8 ±10 | — | 40 |
| 42 | Async Pro v1.0 (async) | 1133.8 ±11 | — | 20.2 |
| 43 | Pearl TTS v2 Flash (NLPearl) | 1132.3 ±15 | — | n/a |
| 44 | Speech 2.6 Turbo (MiniMax) | 1127.8 ±10 | — | 60 |
| 45 | Speech 2.6 HD (MiniMax) | 1124.7 ±10 | — | 100 |
| 46 | Coda v2 (Rime) | 1123.8 ±12 | — | 50 |
| 47 | SILMA TTS v2 (SILMA AI) | 1115.2 ±12 | — | 20 |
| 48 | AssemblyAI-TTS-1.1 (AssemblyAI) | 1113.1 ±14 | — | 15 |
| 49 | Simba 3.0 (SpeechifyAI) | 1110.4 ±10 | — | 6.58 |
| 50 | Chatterbox HD (Resemble AI) | 1109.7 ±11 | — | 40 |
| 51 | TTS-1 HD (OpenAI) | 1108.5 ±10 | — | 30 |
| 52 | Phonon 31M (English) (Gradium) | 1105.0 ±12 | open weights, commercial use | 0 |
| 53 | Fish Audio S2 Pro (Fish Audio) | 1101.2 ±11 | open weights, NOT commercial | 15 |
| 54 | Speech-02-HD (MiniMax) | 1099.2 ±10 | — | 100 |
| 55 | Step Audio EditX (Mar 2026) (StepFun) | 1098.3 ±11 | open weights, NOT commercial | n/a |
| 56 | Voxtral TTS (Mistral) | 1095.4 ±11 | open weights, NOT commercial | 16 |
| 57 | Turbo v2.5 (ElevenLabs) | 1093.3 ±10 | — | 50 |
| 58 | OpenAudio S1 (Fish Audio) | 1092.9 ±10 | — | 15 |
| 59 | Multilingual v2 (ElevenLabs) | 1090.6 ±10 | — | 100 |
| 60 | TTS-1 (OpenAI) | 1089.2 ±10 | — | 15 |
| 61 | Gemini 2.5 Flash Lite TTS (Google) | 1088.2 ±11 | — | 9.15 |
| 62 | Speech 2.6 (Hithink) | 1086.2 ±11 | — | n/a |
| 63 | Speech-02-Turbo (MiniMax) | 1086.1 ±11 | — | 60 |
| 64 | Gemini 2.5 Flash TTS (Dec 2025) (Google) | 1076.5 ±11 | — | 9.15 |
| 65 | Studio (Google) | 1074.5 ±11 | — | 160 |
| 66 | Flash v2.5 (ElevenLabs) | 1074.4 ±10 | — | 50 |
| 67 | T2A-01-HD (MiniMax) | 1072.0 ±10 | — | 50 |
| 68 | GPT-Realtime-2 (OpenAI) | 1071.5 ±11 | — | 191.56 |
| 69 | Journey (Google) | 1068.7 ±12 | — | 160 |
| 70 | Polly Generative (Amazon) | 1064.5 ±11 | — | 30 |
| 71 | Sonic 3 (Cartesia) | 1063.3 ±11 | — | 49 |
| 72 | Chirp 3: HD (Google) | 1061.8 ±11 | — | 30 |
| 73 | Octave 2 (Hume AI) | 1060.5 ±11 | — | 87.5 |
| 74 | Magpie-Multilingual 357M (Feb 2026) (NVIDIA) | 1060.4 ±11 | open weights, commercial use | n/a |
| 75 | Kokoro 82M v1.0 (Kokoro) | 1059.5 ±10 | open weights, commercial use | 0.65 |
| 76 | Maya 2 Flash (Maya Research) | 1051.4 ±12 | — | n/a |
| 77 | MiMo-V2.5-TTS (Xiaomi) | 1050.8 ±11 | — | n/a |
| 78 | Maya 2 Global (Maya Research) | 1049.2 ±12 | — | n/a |
| 79 | Maya1 (Maya Research) | 1047.6 ±11 | open weights, commercial use | n/a |
| 80 | Coda (Rime) | 1047.5 ±11 | — | 50 |
| 81 | Flux TTS (Deepgram) | 1045.7 ±12 | — | 45 |
| 82 | OpenAudio S1 Mini (Fish Audio) | 1043.0 ±21 | open weights, NOT commercial | 15 |
| 83 | Async Flash v1.0 (async) | 1041.1 ±11 | — | 10.1 |
| 84 | Octave TTS (Hume AI) | 1039.2 ±11 | — | 87.5 |
| 85 | Gemini 2.5 Pro (Dec 2025) (Google) | 1038.0 ±12 | — | 18.31 |
| 86 | Polly Long-Form (Amazon) | 1034.0 ±13 | — | 100 |
| 87 | Lightning v3.1 (Smallest.ai) | 1033.6 ±11 | — | 25 |
| 88 | Azure Neural (Microsoft) | 1033.0 ±20 | — | 15 |
| 89 | Higgs Audio V3 TTS (Boson AI) | 1031.0 ±12 | open weights, NOT commercial | 15 |
| 90 | Bland Speech v3 (Bland AI) | 1029.3 ±11 | — | 40 |
| 91 | T2A-01-Turbo (MiniMax) | 1029.2 ±11 | — | 30 |
| 92 | MAI-Voice-1 (Microsoft) | 1027.7 ±12 | — | n/a |
| 93 | Chatterbox (Resemble AI) | 1021.5 ±11 | open weights, commercial use | 25 |
| 94 | Raon SpeechLM (Krafton) | 1005.7 ±12 | — | n/a |
| 95 | Zonos-v0.1 (Zyphra) | 1000.0 ±0 | open weights, commercial use | 20 |
| 96 | Murf Speech Gen 2 (Murf AI) | 988.5 ±12 | — | 100 |
| 97 | VibeVoice 1.5B (Microsoft) | 956.8 ±14 | open weights, NOT commercial | n/a |
| 98 | OpenVoice v2 (OpenVoice) | 954.8 ±13 | open weights, commercial use | 8.33 |
| 99 | Qwen3 TTS Flash (Alibaba) | 941.8 ±14 | — | 11.03 |
| 100 | Neuphonic TTS (Neuphonic) | 940.5 ±14 | — | 20.79 |
| 101 | Kugel 3 (KugelAudio) | 932.0 ±12 | — | n/a |
| 102 | Qwen3 TTS (Alibaba) | 928.7 ±13 | — | 13.79 |
| 103 | WaveNet (Google) | 916.2 ±12 | — | 4 |
| 104 | XTTS v2 (Coqui) | 914.6 ±15 | open weights, NOT commercial | 40.44 |
| 105 | Mist V2 (Rime) | 904.4 ±14 | — | 31.13 |
| 106 | Polly Neural (Amazon) | 898.2 ±14 | — | 16 |
| 107 | Neural2 (Google) | 891.0 ±12 | — | 16 |
| 108 | Standard (Google) | 885.2 ±12 | — | 4 |
| 109 | StyleTTS 2 (StyleTTS ) | 884.6 ±15 | open weights, commercial use | 2.82 |
| 110 | Noiz TTS (Noiz) | 859.7 ±14 | — | n/a |
| 111 | Airy TTS (Airy) | 852.7 ±19 | — | 3.67 |
| 112 | MetaVoice v1 (MetaVoice) | 838.8 ±18 | open weights, commercial use | n/a |
| 113 | Polly Standard (Amazon) | 826.7 ±16 | — | 4 |

- The two Alibaba entries "Qwen3 TTS" (#102, 928.7 ±13) and "Qwen3 TTS Flash" (#99, 941.8 ±14) carry an API price ($13.79 and $11.03 per 1M characters) and are not flagged as open weights, so the open Qwen3-TTS checkpoints have no rating of their own on this board — [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice)
- MOSS-TTS-2.0-Pro-Preview (#6) and Fish Audio S3 Pro (#3) are not flagged as open weights; the open MOSS-TTS and Fish S2 Pro checkpoints are different entries or absent — [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice)

#### Artificial Analysis, Provider Voice: leaders on each board, and all 20 open-weights models on each board

- Board leaders (Elo ±95% CI) — [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice):

| Board | Models | #1 | #2 | #3 | #4 | #5 |
|---|---|---|---|---|---|---|
| Pooled (US + UK accents) | 113 | Qwen-Audio-3.1-TTS-Plus 1360.3 ±17 | Mistral Voxtral 3.1 TTS 1347.6 ±17 | Fish Audio S3 Pro 1344.0 ±17 | Eleven v4 Turbo 1343.5 ±13 | Eleven v4 1342.0 ±13 |
| US accent | 112 | Qwen-Audio-3.1-TTS-Plus 1402.9 ±23 | Mistral Voxtral 3.1 TTS 1395.6 ±23 | Fish Audio S3 Pro 1395.4 ±23 | Eleven v4 1391.1 ±17 | Eleven v4 Turbo 1378.3 ±17 |
| UK accent | 98 | Qwen-Audio-3.1-TTS-Plus 1303.0 ±24 | Eleven v4 Turbo 1291.0 ±19 | Mistral Voxtral 3.1 TTS 1285.2 ±24 | Eleven v4 1277.0 ±18 | Fish Audio S3 Pro 1270.0 ±24 |
| Customer service prompts | 109 | Eleven v4 1398.1 ±25 | Fish Audio S3 Pro 1392.9 ±33 | Mistral Voxtral 3.1 TTS 1386.5 ±32 | Qwen-Audio-3.1-TTS-Plus 1382.9 ±32 | Eleven v4 Turbo 1379.8 ±25 |
| Assistants prompts | 106 | Mistral Voxtral 3.1 TTS 1392.1 ±43 | Fish Audio S3 Pro 1388.5 ±46 | StepAudio 3 TTS 1361.3 ±37 | Eleven v4 1353.5 ±33 | Qwen-Audio-3.1-TTS-Plus 1340.7 ±42 |
| Knowledge sharing prompts | 113 | Qwen-Audio-3.1-TTS-Plus 1371.3 ±26 | Mistral Voxtral 3.1 TTS 1349.6 ±26 | Fish Audio S3 Pro 1331.7 ±26 | Eleven v4 Turbo 1328.7 ±20 | Eleven v4 1316.5 ±19 |
| Entertainment prompts | 106 | Qwen-Audio-3.1-TTS-Plus 1359.4 ±47 | Eleven v4 Turbo 1331.6 ±36 | MOSS-TTS-2.0-Pro-Preview 1329.2 ±44 | Eleven v4 1327.2 ±34 | Gemini 3.8 Flash TTS 1284.2 ±31 |

- Every open-weights model, with Elo and rank on the pooled board, the two accent boards and the four prompt-category boards. The page data pairs each category with its table explicitly (knowledge-sharing, assistants, entertainment, customer-service), so the columns are not inferred — [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice):

| Open-weights model | AA commercial flag | Pooled | US accent | UK accent | Customer service | Assistants | Knowledge sharing | Entertainment |
|---|---|---|---|---|---|---|---|---|
| Fish Audio Drama 3 | NOT commercial | 1281.2 (#12/113) | 1340.2 (#10/112) | 1206.3 (#16/98) | 1344.3 (#9/109) | 1293.3 (#12/106) | 1267.5 (#13/113) | 1226.0 (#12/106) |
| Fish Audio Drama 3 Preview | NOT commercial | 1239.9 (#17/113) | 1287.9 (#17/112) | 1181.0 (#17/98) | 1288.9 (#16/109) | 1247.6 (#18/106) | 1237.8 (#18/113) | 1179.5 (#19/106) |
| Breeze TTS 2 | NOT commercial | 1233.5 (#18/113) | 1272.3 (#19/112) | 1178.4 (#18/98) | 1282.7 (#17/109) | 1261.8 (#16/106) | 1241.5 (#17/113) | 1131.4 (#25/106) |
| Ming-3.0-tts | commercial use | 1174.8 (#31/113) | 1215.9 (#33/112) | not listed | 1246.3 (#27/109) | 1200.1 (#28/106) | 1158.9 (#36/113) | 1077.0 (#38/106) |
| Phonon 31M (English) | commercial use | 1105.0 (#52/113) | 1147.0 (#52/112) | 1055.8 (#48/98) | 1204.8 (#38/109) | 1086.2 (#61/106) | 1104.3 (#54/113) | 963.2 (#88/106) |
| Fish Audio S2 Pro | NOT commercial | 1101.2 (#53/113) | 1142.2 (#53/112) | not listed | 1135.9 (#53/109) | 1090.7 (#58/106) | 1115.8 (#49/113) | 1070.4 (#39/106) |
| Step Audio EditX (Mar 2026) | NOT commercial | 1098.3 (#55/113) | 1139.4 (#57/112) | not listed | 1097.0 (#77/109) | 1071.0 (#65/106) | 1112.9 (#50/113) | 1037.8 (#59/106) |
| Voxtral TTS | NOT commercial | 1095.4 (#56/113) | 1160.0 (#47/112) | 1028.2 (#61/98) | 1153.2 (#50/109) | 1139.3 (#44/106) | 1088.5 (#64/113) | 1018.5 (#70/106) |
| Magpie-Multilingual 357M (Feb 2026) | commercial use | 1060.4 (#74/113) | 1101.0 (#77/112) | not listed | 1073.0 (#85/109) | not listed | 1066.2 (#73/113) | not listed |
| Kokoro 82M v1.0 | commercial use | 1059.5 (#75/113) | 1084.1 (#83/112) | 1031.1 (#60/98) | 1062.6 (#88/109) | 1049.2 (#77/106) | 1093.3 (#61/113) | 976.9 (#87/106) |
| Maya1 | commercial use | 1047.6 (#79/113) | 1101.1 (#76/112) | 984.4 (#73/98) | 1077.1 (#82/109) | 1041.3 (#81/106) | 1047.7 (#80/113) | 1020.0 (#69/106) |
| OpenAudio S1 Mini | NOT commercial | 1043.0 (#82/113) | 1064.6 (#88/112) | 1015.0 (#63/98) | not listed | not listed | 1050.3 (#78/113) | not listed |
| Higgs Audio V3 TTS | NOT commercial | 1031.0 (#89/113) | 1046.9 (#89/112) | 1013.9 (#64/98) | 1078.7 (#80/109) | 1022.5 (#86/106) | 1018.4 (#90/113) | 1007.5 (#78/106) |
| Chatterbox | commercial use | 1021.5 (#93/113) | 1030.2 (#93/112) | 1013.3 (#65/98) | 1010.8 (#93/109) | 981.9 (#93/106) | 1042.8 (#82/113) | 959.4 (#89/106) |
| Zonos-v0.1 | commercial use | 1000.0 (#95/113) | 1000.0 (#95/112) | 1000.0 (#69/98) | 1000.0 (#94/109) | 1000.0 (#91/106) | 1000.0 (#94/113) | 1000.0 (#81/106) |
| VibeVoice 1.5B | NOT commercial | 956.8 (#97/113) | 995.6 (#97/112) | not listed | 997.6 (#96/109) | 950.4 (#95/106) | 963.2 (#98/113) | 919.8 (#93/106) |
| OpenVoice v2 | commercial use | 954.8 (#98/113) | 960.5 (#100/112) | 962.9 (#81/98) | 973.7 (#100/109) | 943.8 (#97/106) | 964.9 (#97/113) | 849.0 (#103/106) |
| XTTS v2 | NOT commercial | 914.6 (#104/113) | 930.2 (#104/112) | 902.1 (#88/98) | not listed | not listed | 919.9 (#102/113) | not listed |
| StyleTTS 2 | commercial use | 884.6 (#109/113) | 897.5 (#108/112) | 893.2 (#90/98) | not listed | not listed | 890.1 (#108/113) | not listed |
| MetaVoice v1 | commercial use | 838.8 (#112/113) | 874.4 (#110/112) | 775.0 (#98/98) | 879.4 (#107/109) | not listed | 843.9 (#112/113) | not listed |

- Standing depends on the kind of text being read. Phonon 31M is #38 of 109 on customer-service prompts (1204.8 ±25), #54 of 113 on knowledge sharing (1104.3 ±19), #61 of 106 on assistants prompts (1086.2 ±32) and #88 of 106 on entertainment prompts (963.2 ±34). Ming-3.0-tts is steadier at #27, #36, #28 and #38 on the same four boards; Kokoro is #88, #61, #77 and #87 — [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice)
- The category boards are much noisier than the pooled board: the median 95% interval is ±11 on the pooled board (median 3,421 appearances per model), ±17 on knowledge sharing (1,463), ±24 on customer service (747), ±30 on assistants (557.5) and ±30 on entertainment (523.5) — [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice)
- Against the two older ElevenLabs models, Phonon 31M is ahead on customer-service prompts (1204.8 ±25 against Turbo v2.5 1131.8 ±22 and Flash v2.5 1097.1 ±24), level on assistants prompts (1086.2 ±32 against 1090.0 ±27 and 1104.1 ±27) and behind on entertainment prompts (963.2 ±34 against 1049.7 ±27 and 1034.7 ±28) — [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice)

#### Artificial Analysis, Controlled Voice (cloned voice): full English ranking (59 models)

- Full table from the page payload — [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/controlled-voice):

| # | Model (creator) | Elo ±95% CI | AA open-weights flag |
|---|---|---|---|
| 1 | QwenAudio4-TTS-Preview (Alibaba) | 1265.0 ±17 | — |
| 2 | MOSS-TTS-2.0-Pro-Preview (MOSS AI) | 1245.2 ±17 | — |
| 3 | Qwen-Audio-3.1-TTS-Flash (Alibaba) | 1220.8 ±17 | — |
| 4 | Seed TTS 3.0 (ByteDance Seed) | 1214.6 ±17 | — |
| 5 | Qwen-Audio-3.1-TTS-Plus (Alibaba) | 1214.3 ±14 | — |
| 6 | HeyGen Voice (HeyGen) | 1190.5 ±11 | — |
| 7 | HeyGen Voice Turbo (HeyGen) | 1188.4 ±12 | — |
| 8 | Simba 3.5 (SpeechifyAI) | 1183.6 ±13 | — |
| 9 | Fish Audio S3 Pro (Fish Audio) | 1171.9 ±15 | — |
| 10 | Mistral Voxtral 3.1 TTS (Mistral) | 1164.4 ±16 | — |
| 11 | Eleven v4 Turbo (ElevenLabs) | 1159.5 ±10 | — |
| 12 | Eleven v4 (ElevenLabs) | 1158.7 ±10 | — |
| 13 | Sonic 3.6 (Cartesia) | 1158.7 ±10 | — |
| 14 | Realtime TTS-2 (Inworld) | 1146.7 ±10 | — |
| 15 | StepAudio 3 TTS (StepFun) | 1136.6 ±13 | — |
| 16 | Qwen-Audio-3.0-TTS-Plus (Alibaba) | 1128.2 ±11 | — |
| 17 | Sonic 3.5 (Cartesia) | 1120.0 ±10 | — |
| 18 | Lightning V3.1 Pro (Oct 2026) (Smallest.ai) | 1100.9 ±12 | — |
| 19 | AssemblyAI-TTS-1 (AssemblyAI) | 1086.0 ±13 | — |
| 20 | Simba 3.2 (SpeechifyAI) | 1081.2 ±10 | — |
| 21 | StepAudio 2.5 TTS (StepFun) | 1077.9 ±10 | — |
| 22 | Eleven v3 (ElevenLabs) | 1074.3 ±10 | — |
| 23 | Mistral Voxtral 3 TTS (Mistral) | 1074.0 ±12 | — |
| 24 | Ming-3.0-tts (Ant Group) | 1072.0 ±12 | open weights, commercial use |
| 25 | Fish Audio Drama 3 (Fish Audio) | 1070.7 ±13 | open weights, NOT commercial |
| 26 | v3 Conversational (ElevenLabs) | 1068.2 ±11 | — |
| 27 | SpaceXAI TTS (SpaceXAI) | 1068.0 ±10 | — |
| 28 | Realtime TTS-2 Flash (Inworld) | 1066.4 ±10 | — |
| 29 | Fish Audio Drama 3 Preview (Fish Audio) | 1059.9 ±11 | open weights, NOT commercial |
| 30 | Gemini 3.8 Flash-Lite TTS (Google) | 1058.5 ±11 | — |
| 31 | Pearl TTS v2 Flash (NLPearl) | 1057.8 ±15 | — |
| 32 | Gradium TTS (Sep 2026) (Gradium) | 1053.9 ±11 | — |
| 33 | Gemini 3.8 Flash TTS (Google) | 1053.7 ±11 | — |
| 34 | Simba 3.0 (SpeechifyAI) | 1039.6 ±11 | — |
| 35 | Speech 2.8 HD (MiniMax) | 1030.9 ±11 | — |
| 36 | Speech 2.8 Turbo (MiniMax) | 1025.2 ±10 | — |
| 37 | Breeze TTS 2 (BreezeBlue) | 1016.9 ±11 | open weights, NOT commercial |
| 38 | Gradium TTS (Aug 2026) (Gradium) | 1014.9 ±11 | — |
| 39 | Fish Audio S2 Pro (Fish Audio) | 1008.6 ±10 | open weights, NOT commercial |
| 40 | OpenAudio S1 Mini (Fish Audio) | 1007.4 ±12 | open weights, NOT commercial |
| 41 | Fish Audio S2.1 Pro (Oct 2026) (Fish Audio) | 1006.0 ±12 | — |
| 42 | Multilingual v2 (ElevenLabs) | 1003.2 ±11 | — |
| 43 | Voxtral TTS (Mistral) | 1002.6 ±11 | open weights, NOT commercial |
| 44 | OpenAudio S1 (Fish Audio) | 1000.0 ±0 | — |
| 45 | Fish Audio S1 (Fish Audio) | 987.2 ±12 | — |
| 46 | Flash v2.5 (ElevenLabs) | 984.8 ±11 | — |
| 47 | Turbo v2.5 (ElevenLabs) | 976.9 ±12 | — |
| 48 | Kugel 3 (KugelAudio) | 967.7 ±11 | — |
| 49 | Higgs Audio V3 TTS (Boson AI) | 964.5 ±12 | open weights, NOT commercial |
| 50 | Soniox TTS Real-Time v2 (Soniox) | 957.7 ±12 | — |
| 51 | Sonic 3 (Cartesia) | 955.8 ±12 | — |
| 52 | SILMA TTS v2 (SILMA AI) | 952.4 ±16 | — |
| 53 | Magpie TTS Zeroshot (NVIDIA) | 941.9 ±17 | open weights, commercial use |
| 54 | Chatterbox (Resemble AI) | 934.0 ±13 | open weights, commercial use |
| 55 | Noiz TTS (Noiz) | 925.5 ±13 | — |
| 56 | Raon SpeechLM (Krafton) | 925.2 ±12 | — |
| 57 | Lightning v3.1 (Smallest.ai) | 883.1 ±13 | — |
| 58 | XTTS v2 (Coqui) | 834.2 ±15 | open weights, NOT commercial |
| 59 | OpenVoice v2 (OpenVoice) | 821.1 ±16 | open weights, commercial use |

- Per-language boards: number of models, the leader, two commercial reference rows, and every open-weights row (Elo and rank on that board) — [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/controlled-voice):

| Model | AA commercial flag | all-en | en-us | en-gb | ja | pt | vi | ar | hi | zh | fr | es | de |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Models on board | — | 59 | 59 | 59 | 29 | 33 | 22 | 30 | 28 | 36 | 34 | 35 | 34 |
| Board leader (not open) | — | QwenAudio4-TTS-Preview 1265.0 | QwenAudio4-TTS-Preview 1308.7 | QwenAudio4-TTS-Preview 1222.6 | Eleven v4 1315.0 | Eleven v4 1412.2 | Sonic 3.6 1497.8 | Eleven v4 Turbo 1344.5 | Eleven v4 Turbo 1245.8 | MOSS-TTS-2.0-Pro-Preview 1394.3 | Eleven v4 1319.1 | Eleven v4 1271.9 | Eleven v4 1384.8 |
| Eleven v4 (reference) | — | 1158.7 (#12) | 1172.3 (#12) | 1142.5 (#12) | 1315.0 (#1) | 1412.2 (#1) | 1447.6 (#5) | 1321.3 (#3) | 1238.0 (#2) | 1301.5 (#4) | 1319.1 (#1) | 1271.9 (#1) | 1384.8 (#1) |
| Sonic 3.6 (reference) | — | 1158.7 (#13) | 1166.4 (#15) | 1149.8 (#11) | 1149.9 (#5) | 1290.9 (#6) | 1497.8 (#1) | 1336.6 (#2) | 1173.7 (#3) | 1149.4 (#8) | 1315.2 (#2) | 1201.1 (#3) | 1261.2 (#3) |
| Ming-3.0-tts | commercial use | 1072.0 (#24) | 1101.4 (#20) | 1041.5 (#34) | — | — | — | — | — | — | — | — | — |
| Fish Audio Drama 3 | NOT commercial | 1070.7 (#25) | 1094.8 (#23) | 1044.7 (#31) | — | — | — | — | — | — | — | — | — |
| Fish Audio Drama 3 Preview | NOT commercial | 1059.9 (#29) | 1072.2 (#25) | 1043.1 (#32) | 1081.6 (#10) | 1115.1 (#29) | 1353.2 (#14) | 1212.0 (#6) | 885.3 (#23) | 992.9 (#27) | 1115.9 (#19) | 1028.0 (#23) | 1070.8 (#18) |
| Breeze TTS 2 | NOT commercial | 1016.9 (#37) | 1021.3 (#35) | 1007.6 (#39) | — | — | — | — | — | 993.5 (#26) | — | — | — |
| Fish Audio S2 Pro | NOT commercial | 1008.6 (#39) | 1007.7 (#38) | 1006.8 (#40) | 1031.8 (#17) | 1128.5 (#26) | 1000.0 (#21) | 1067.3 (#19) | 818.5 (#25) | 974.9 (#28) | 1040.7 (#28) | 992.0 (#31) | 997.7 (#28) |
| OpenAudio S1 Mini | NOT commercial | 1007.4 (#40) | 1006.8 (#39) | 1006.2 (#41) | 1073.8 (#11) | 1134.6 (#25) | — | 1066.5 (#20) | — | 994.8 (#25) | 1058.4 (#25) | 1054.4 (#21) | 990.4 (#29) |
| Voxtral TTS | NOT commercial | 1002.6 (#43) | 985.4 (#46) | 1018.1 (#38) | — | 1152.4 (#24) | — | — | 913.9 (#21) | — | 1049.1 (#26) | 1007.4 (#27) | 1035.5 (#23) |
| Higgs Audio V3 TTS | NOT commercial | 964.5 (#49) | 970.8 (#48) | 954.2 (#51) | 1058.3 (#13) | 1194.5 (#19) | 1354.8 (#11) | 1057.4 (#21) | 953.1 (#19) | 956.1 (#29) | 1035.8 (#29) | 1011.2 (#26) | 1057.7 (#20) |
| Magpie TTS Zeroshot | commercial use | 941.9 (#53) | 952.8 (#51) | 927.2 (#56) | 874.0 (#24) | 997.3 (#33) | 1206.0 (#19) | 805.5 (#30) | 882.8 (#24) | 845.5 (#33) | 953.9 (#33) | 1006.1 (#28) | 793.4 (#34) |
| Chatterbox | commercial use | 934.0 (#54) | 924.5 (#53) | 944.7 (#55) | — | — | — | — | — | — | — | — | — |
| XTTS v2 | NOT commercial | 834.2 (#58) | 819.2 (#58) | 847.2 (#58) | — | 1030.3 (#30) | — | 949.1 (#28) | 754.4 (#27) | 714.8 (#35) | 1012.4 (#30) | 960.7 (#33) | 917.1 (#33) |
| OpenVoice v2 | commercial use | 821.1 (#59) | 815.7 (#59) | 818.2 (#59) | 526.8 (#29) | — | — | — | — | 700.0 (#36) | 795.2 (#34) | 830.4 (#35) | — |

#### TTS Arena V2 (Hugging Face): all 51 models

- Totals: 36,608 votes from 4,114 voters over 32,199 prompts; the English board holds 23,314 votes, and no other language has the 1,000 votes the site requires for a language board (Chinese 155, Hindi 89) — [TTS Arena V2 API](https://tts-agi-tts-arena-v2.hf.space/api/models)
- The separate conversational arena returns no rows (`type=conversational` gives `{"rows":[]}`); conversational speech is now one of four prompt domains on the single board — [TTS Arena V2 API](https://tts-agi-tts-arena-v2.hf.space/api/leaderboard?type=conversational)
- Full table. The `open` flag is the API's own field. The API's price notes add that Chatterbox has open weights ("Open weights; DeepInfra hosts it at $10/M"), that Maya 1 is "open weights (Apache 2.0)" and that Magpie Multilingual can be self-hosted from open weights, although their `open` flag is false. "Clip generation" is the time to produce a whole clip, not time to first audio — [TTS Arena V2 API](https://tts-agi-tts-arena-v2.hf.space/api/models):

| # | Model | API `open` flag | Elo | Uncertainty | Win % | Votes | Conversational Elo | Narration Elo | Expressive Elo | Hard-text Elo | Clip generation p50 / p95 ms | Status |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Aurora | no | 1694 | ±42 | 72.6 | 380 | 1648 | 1683 | 1744 | 1723 | n/a | — |
| 2 | star-june-2026 | no | 1626 | ±37 | 62.8 | 417 | 1607 | 1611 | 1635 | 1656 | 1122 / 8183 | — |
| 3 | MiniMax Speech 02 HD | no | 1584 | ±21 | 61.6 | 2049 | 1629 | 1592 | 1506 | 1574 | n/a | — |
| 4 | Inworld TTS 1.5 MAX | no | 1583 | ±30 | 60.2 | 709 | 1548 | 1608 | 1623 | 1556 | 1770 / 10994 | — |
| 6 | MiniMax Speech 02 Turbo | no | 1564 | ±19 | 58.9 | 2082 | 1590 | 1579 | 1526 | 1536 | n/a | — |
| 7 | Inworld TTS MAX | no | 1564 | ±20 | 60.1 | 2096 | 1558 | 1561 | 1590 | 1593 | 1741 / 12113 | — |
| 8 | OpenAudio S2 | no | 1562 | ±36 | 54.5 | 435 | 1554 | 1540 | 1618 | 1563 | 1919 / 11368 | — |
| 9 | Inworld TTS | no | 1542 | ±19 | 56.4 | 2716 | 1550 | 1539 | 1592 | 1528 | 1111 / 6293 | — |
| 10 | Hume Octave | no | 1542 | ±20 | 55.4 | 1968 | 1529 | 1549 | 1596 | 1525 | n/a | — |
| 11 | Eleven v3 | no | 1557 | ±34 | 53.5 | 428 | 1539 | 1555 | 1563 | 1571 | 2801 / 17870 | — |
| 12 | Papla P1 | no | 1540 | ±21 | 55.9 | 1817 | 1512 | 1553 | 1563 | 1550 | n/a | — |
| 14 | CastleFlow v1.0 | no | 1529 | ±16 | 54.2 | 2440 | 1536 | 1529 | 1550 | 1528 | n/a | — |
| 15 | MiniMax Speech 2.8 HD | no | 1552 | ±35 | 53.0 | 353 | 1522 | 1569 | 1499 | 1567 | n/a | — |
| 16 | Gradium TTS (pre-2026.08) | no | 1555 | ±42 | 51.8 | 301 | 1463 | 1588 | 1479 | 1601 | n/a | — |
| 17 | Lightning v3.1 Pro | no | 1550 | ±38 | 52.7 | 393 | 1548 | 1545 | 1536 | 1571 | 1514 / 8252 | — |
| 18 | MiniMax Speech 2.6 Turbo | no | 1546 | ±35 | 51.5 | 355 | 1553 | 1520 | 1580 | 1562 | n/a | — |
| 19 | Eleven Turbo v2.5 | no | 1532 | ±21 | 54.2 | 1936 | 1544 | 1522 | 1555 | 1550 | 604 / 5937 | — |
| 20 | Eleven Flash v2.5 | no | 1528 | ±19 | 53.5 | 1951 | 1524 | 1530 | 1531 | 1548 | 566 / 4549 | — |
| 21 | Eleven Multilingual v2 | no | 1522 | ±20 | 53.2 | 1993 | 1518 | 1525 | 1522 | 1542 | 910 / 6568 | — |
| 22 | Parmesan | no | 1520 | ±22 | 54.3 | 1343 | 1536 | 1525 | 1516 | 1508 | 3447 / 18714 | — |
| 23 | MiniMax Speech 2.6 HD | no | 1521 | ±35 | 47.8 | 383 | 1518 | 1486 | 1581 | 1558 | n/a | — |
| 25 | MiniMax Speech 2.8 Turbo | no | 1516 | ±37 | 48.1 | 370 | 1478 | 1523 | 1521 | 1530 | n/a | — |
| 26 | Chatterbox | no | 1489 | ±20 | 48.1 | 2565 | 1481 | 1504 | 1505 | 1470 | 1520 / 3583 | — |
| 27 | Typecast SSFM 3.0 | no | 1495 | ±33 | 45.9 | 460 | 1514 | 1498 | 1478 | 1477 | 2458 / 10783 | — |
| 28 | OpenAudio S1 | no | 1493 | ±35 | 44.3 | 445 | 1496 | 1514 | 1417 | 1494 | 3237 / 16361 | — |
| 29 | Kokoro v1.0 | yes | 1476 | ±21 | 46.5 | 1850 | 1439 | 1512 | 1421 | 1488 | n/a | — |
| 30 | Cartesia Sonic 2 | no | 1490 | ±33 | 45.0 | 480 | 1496 | 1502 | 1483 | 1483 | 1422 / 8576 | — |
| 31 | Magpie Research Preview | no | 1479 | ±29 | 45.8 | 583 | 1455 | 1518 | 1470 | 1443 | n/a | — |
| 32 | Hithink Speech 2.6 | no | 1486 | ±37 | 43.5 | 416 | 1464 | 1526 | 1408 | 1460 | 3008 / 15561 | — |
| 33 | Magpie Multilingual | no | 1445 | ±22 | 43.0 | 1622 | 1450 | 1486 | 1303 | 1410 | n/a | — |
| 34 | Voice.ai Text to Speech V1 | no | 1434 | ±41 | 36.0 | 344 | 1438 | 1404 | 1539 | 1432 | n/a | — |
| 35 | NeuTTS Max | no | 1414 | ±33 | 39.7 | 522 | 1415 | 1411 | 1366 | 1457 | n/a | — |
| 36 | Maya 1 | no | 1411 | ±32 | 39.2 | 586 | 1420 | 1424 | 1417 | 1379 | n/a | — |
| 37 | Silk Mulberry 1.5 | no | 1413 | ±37 | 33.1 | 411 | 1433 | 1401 | 1454 | 1395 | 4717 / 26588 | — |
| 39 | Veena | yes | 1391 | ±24 | 34.2 | 1212 | 1412 | 1400 | 1376 | 1359 | n/a | — |
| 41 | Wordcab TTS | no | 1380 | ±20 | 31.6 | 2557 | 1380 | 1398 | 1338 | 1380 | n/a | — |
| 42 | CosyVoice 2.0 | yes | 1380 | ±36 | 32.4 | 426 | 1396 | 1384 | 1362 | 1420 | n/a | — |
| 45 | Tontaube V0 | no | 1327 | ±45 | 22.9 | 323 | 1320 | 1381 | 1371 | 1228 | n/a | — |
| — | Gradium TTS 2026.08 | no | 1623 | ±102 | 66.0 | 53 | 1619 | 1605 | 1575 | 1638 | n/a | preliminary |
| — | Tontaube V1 (pre-filter-fix) | yes | 1620 | ±205 | 75.0 | 4 | n/a | 1519 | 1658 | n/a | n/a | preliminary |
| — | Gradium TTS 2026.10 | no | 1602 | ±50 | 63.0 | 208 | 1592 | 1565 | 1629 | 1634 | 1986 / 12380 | preliminary |
| — | U2-TTS | no | 1541 | ±93 | 54.3 | 46 | n/a | n/a | n/a | n/a | n/a | preliminary; suspended: vote manipulation |
| — | SwanTale | no | 1533 | ±135 | 55.2 | 29 | n/a | n/a | n/a | n/a | n/a | preliminary; suspended: vote manipulation |
| — | Deepdub eTTS 3.2 | no | 1526 | ±40 | 50.2 | 299 | 1442 | 1541 | 1498 | 1604 | 2111 / 5182 | preliminary |
| — | Tontaube V1 | yes | 1415 | ±50 | 35.0 | 177 | 1476 | 1402 | 1356 | 1400 | n/a | preliminary |
| — | Fluxions Vui | yes | 1386 | ±51 | 30.3 | 218 | 1357 | 1340 | 1458 | 1411 | 3507 / 8885 | preliminary |
| — | StyleTTS 2 | no | 1370 | ±57 | 35.0 | 163 | 1442 | 1398 | 1196 | 1352 | n/a | preliminary |
| — | Vocu V3.0 | no | 1352 | ±26 | 29.8 | 1084 | n/a | n/a | n/a | n/a | n/a | suspended: vote manipulation |
| — | MARS | no | 1301 | ±179 | 21.4 | 14 | 1336 | 1225 | 1401 | 1450 | n/a | preliminary |
| — | Audio8-TTS-Realistic-0.6B | no | 1287 | ±147 | 19.2 | 26 | n/a | n/a | n/a | n/a | n/a | preliminary; suspended: vote manipulation |
| — | Spark TTS | no | 1255 | ±68 | 20.8 | 154 | 1268 | 1248 | 1424 | 1247 | n/a | preliminary |

- Four entries are suspended for vote manipulation (U2-TTS, SwanTale, Vocu V3.0, Audio8-TTS-Realistic-0.6B) — [TTS Arena V2 API](https://tts-agi-tts-arena-v2.hf.space/api/models)
- Conversational-domain board, the closest view to a voice agent (22 ranked models; the four suspended entries are left out). Chatterbox is #13, Magpie Multilingual #16 and Kokoro #17; MiniMax Speech 02 HD leads — [TTS Arena V2 domain API](https://tts-agi-tts-arena-v2.hf.space/api/leaderboard?type=tts&domain=conversational):

| # | Model | API `open` flag | Conversational Elo | Uncertainty | Win % | Votes in domain | Status |
|---|---|---|---|---|---|---|---|
| 1 | MiniMax Speech 02 HD | no | 1629 | ±38 | 68.1 | 511 | — |
| 2 | MiniMax Speech 02 Turbo | no | 1590 | ±39 | 62.2 | 518 | — |
| 3 | Inworld TTS MAX | no | 1558 | ±36 | 60.4 | 530 | — |
| 4 | Inworld TTS | no | 1550 | ±34 | 57.8 | 663 | — |
| 5 | CastleFlow v1.0 | no | 1536 | ±35 | 55.3 | 611 | — |
| 6 | Eleven Turbo v2.5 | no | 1544 | ±42 | 55.7 | 472 | — |
| 7 | Parmesan | no | 1536 | ±43 | 57.5 | 318 | — |
| 8 | Inworld TTS 1.5 MAX | no | 1548 | ±53 | 56.0 | 175 | preliminary |
| 9 | Hume Octave | no | 1529 | ±39 | 53.9 | 479 | — |
| 10 | Eleven Flash v2.5 | no | 1524 | ±38 | 53.0 | 483 | — |
| 11 | Eleven Multilingual v2 | no | 1518 | ±35 | 52.6 | 473 | — |
| 12 | Papla P1 | no | 1512 | ±40 | 51.9 | 451 | — |
| 13 | Chatterbox | no | 1481 | ±34 | 46.8 | 590 | — |
| 14 | Typecast SSFM 3.0 | no | 1514 | ±71 | 50.0 | 106 | preliminary |
| 15 | Cartesia Sonic 2 | no | 1496 | ±72 | 47.1 | 102 | preliminary |
| 16 | Magpie Multilingual | no | 1450 | ±42 | 43.1 | 355 | — |
| 17 | Kokoro v1.0 | yes | 1439 | ±38 | 40.7 | 442 | — |
| 18 | Magpie Research Preview | no | 1455 | ±58 | 43.4 | 166 | preliminary |
| 19 | Veena | yes | 1412 | ±44 | 36.7 | 305 | — |
| 20 | Maya 1 | no | 1420 | ±70 | 39.4 | 137 | preliminary |
| 21 | NeuTTS Max | no | 1415 | ±61 | 39.3 | 135 | preliminary |
| 22 | Wordcab TTS | no | 1380 | ±38 | 31.5 | 669 | — |

#### Vapi Humanness Index: all 32 models plus the human baseline

- Live standings. Eleven models show the default rating 1200 with uncertainty ±160 and the status "Provisional"; they have 23–172 votes and are not yet ranked. The Humanness column is the Elo rescaled so that the human recording is 100 and the lowest model 0, which is how the repository defines it; it reproduces the values the page prints for its first ten rows — [Vapi API](https://humannessindex.vapi.ai/api/models); definition in [repository README](https://github.com/VapiAI/humanness-index):

| Provider | Model | Elo | Uncertainty | Likely rank | Humanness (Elo normalised, human = 100, lowest = 0) | W / L / T | Vote count |
|---|---|---|---|---|---|---|---|
| Human | Homo Sapien | 1291.0 | ±5 | #1 | 100 | 629 / 370 / 108 | 1107 |
| ElevenLabs | Eleven v3 | 1284.8 | ±5 | #1-4 | 98 | 614 / 378 / 110 | 1102 |
| Speechify | Simba 3.2 | 1280.8 | ±5 | #1-4 | 97 | 603 / 381 / 135 | 1119 |
| xAI | Grok TTS | 1269.4 | ±5 | #1-7 | 93 | 632 / 407 / 111 | 1150 |
| MiniMax | Speech 2.8 | 1268.4 | ±5 | #1-7 | 93 | 611 / 400 / 135 | 1146 |
| MiniMax | Speech 2 HD | 1258.6 | ±5 | #2-8 | 90 | 591 / 415 / 121 | 1127 |
| Canopy Labs | Orpheus | 1253.7 | ±5 | #3-8 | 88 | 585 / 425 / 140 | 1150 |
| xAI | Grok TTS (Streaming) | 1252.7 | ±5 | #3-8 | 88 | 570 / 428 / 116 | 1114 |
| Fish Audio | S2.1-Pro | 1239.2 | ±5 | #5-10 | 84 | 522 / 420 / 147 | 1089 |
| Inworld | TTS-1.5-max | 1226.8 | ±5 | #7-12 | 80 | 504 / 447 / 156 | 1107 |
| ElevenLabs | Turbo v2 | 1218.1 | ±5 | #8-13 | 77 | 497 / 461 / 149 | 1107 |
| ElevenLabs | Flash v2 | 1214.1 | ±5 | #9-14 | 76 | 484 / 480 / 136 | 1100 |
| Boson AI | Higgs TTS 3 | 1200.0 | ±160 | Provisional | 71 | 33 / 21 / 7 | 61 |
| Cartesia | Sonic 3.6 | 1200.0 | ±160 | Provisional | 71 | 96 / 38 / 18 | 152 |
| ElevenLabs | Eleven v3 Conversational | 1200.0 | ±160 | Provisional | 71 | 24 / 33 / 8 | 65 |
| ElevenLabs | Eleven v4 | 1200.0 | ±160 | Provisional | 71 | 71 / 62 / 18 | 151 |
| ElevenLabs | Eleven v4 Turbo | 1200.0 | ±160 | Provisional | 71 | 68 / 57 / 17 | 142 |
| Fish Audio | Drama 3 | 1200.0 | ±160 | Provisional | 71 | 12 / 11 / 4 | 27 |
| Fish Audio | S3-Pro | 1200.0 | ±160 | Provisional | 71 | 17 / 33 / 9 | 59 |
| Inworld | TTS-2 Flash | 1200.0 | ±160 | Provisional | 71 | 10 / 7 / 7 | 24 |
| KugelAudio | Kugel 3.5 | 1200.0 | ±160 | Provisional | 71 | 11 / 12 / 0 | 23 |
| Murf | Falcon 2.1 | 1200.0 | ±160 | Provisional | 71 | 75 / 78 / 19 | 172 |
| Smallest.ai | Lightning v3.1 Pro | 1200.0 | ±160 | Provisional | 71 | 31 / 24 / 3 | 58 |
| Inworld | TTS-2 | 1197.8 | ±5 | #10-17 | 71 | 485 / 514 / 135 | 1134 |
| Cartesia | Sonic 3.5 | 1197.6 | ±5 | #11-17 | 71 | 489 / 517 / 125 | 1131 |
| MiniMax | Speech 2 Turbo | 1196.9 | ±5 | #10-17 | 71 | 482 / 509 / 117 | 1108 |
| ElevenLabs | Flash v2.5 | 1192.9 | ±5 | #11-17 | 69 | 457 / 510 / 143 | 1110 |
| Cartesia | Sonic 2 | 1186.7 | ±5 | #12-17 | 67 | 465 / 518 / 128 | 1111 |
| Cartesia | Sonic 3 | 1185.5 | ±5 | #12-17 | 67 | 459 / 531 / 129 | 1119 |
| Smallest.ai | Lightning v3.1 | 1113.0 | ±5 | #18-20 | 44 | 340 / 629 / 140 | 1109 |
| Neuphonic | neu_hq | 1110.7 | ±5 | #18-20 | 43 | 354 / 659 / 116 | 1129 |
| Gradium | Gradium TTS | 1088.5 | ±5 | #18-20 | 37 | 333 / 700 / 108 | 1141 |
| Cartesia | Sonic | 972.0 | ±5 | #21 | 0 | 194 / 874 / 85 | 1153 |

- The page's first-paint table (a stored export) differs from the live API: it shows 32 models, 14 providers and 14000 unique votes, and 602 votes for Eleven v3, against 14,858 unique votes and a vote count of 1,102 in the API — [Vapi page](https://humannessindex.vapi.ai/); contradicted by [Vapi API](https://humannessindex.vapi.ai/api/models)
- Latency shown on the page is, per the repository, "the median of 50 sequential live streaming trials" of time to first audio. All 31 values on the page's chart, in ms: Cartesia Sonic 3.6 101; Cartesia Sonic 116; Murf Falcon 2.1 117; Fish Audio S3-Pro 123; Cartesia Sonic 3.5 128; Fish S2.1-Pro 141; KugelAudio Kugel 3.5 148; Fish Audio Drama 3 150; ElevenLabs Eleven v4 Turbo 158; Cartesia Sonic 2 159; Cartesia Sonic 3 166; Inworld TTS-2 Flash 171; ElevenLabs Flash v2.5 197; Eleven v3 Conversational 199; ElevenLabs Flash v2 226; Neuphonic neu_hq 276; xAI Grok TTS (Streaming) 285; Inworld TTS-2 288; ElevenLabs Turbo v2 302; MiniMax Speech 2 Turbo 315; MiniMax Speech 2.8 325; Gradium TTS 332; Inworld TTS-1.5-max 337; MiniMax Speech 2 HD 357; Boson AI Higgs TTS 3 388; Smallest.ai Lightning v3.1 420; Speechify Simba 3.2 428; xAI Grok TTS 460; Smallest.ai Lightning v3.1 Pro 505; ElevenLabs Eleven v4 671; ElevenLabs Eleven v3 758. Orpheus is the one model with no latency value; its price cell reads "Open source" — [Vapi page](https://humannessindex.vapi.ai/); method in [repository README](https://github.com/VapiAI/humanness-index)
- Canopy Labs Orpheus is the only ranked open-source model: Elo 1253.7, likely rank #3–8, above Fish S2.1-Pro, Inworld TTS-1.5-max and every ranked ElevenLabs model except Eleven v3. Higgs TTS 3 and Fish Audio Drama 3 are listed but still provisional — [Vapi API](https://humannessindex.vapi.ai/api/models)

#### Coval Voice Arena (24 hosted models, all domains pooled)

- Only one entry (Inworld TTS-2) has left "preliminary" status, and the top three have 16–32 votes each, so the order is not yet reliable. It lists hosted endpoints only and has no Gepard entry; the one row that Artificial Analysis flags as open weights is the hosted Fish Audio Drama 3 preview, whose weights are non-commercial — [Coval Voice Arena API](https://benchmarks.coval.ai/api/arena/leaderboard):

| # | Provider/model | Elo | 95% CI | Votes | W / L / T | Status |
|---|---|---|---|---|---|---|
| 1 | fishaudio/drama-3-preview-us-east | 1761 | 1583–2017 | 16 | 12 / 3 / 1 | preliminary |
| 2 | cartesia/sonic-3.6 | 1742 | 1605–1906 | 32 | 22 / 5 / 5 | preliminary |
| 3 | cloudflare/aura-2-en | 1598 | 1464–1751 | 26 | 14 / 9 / 3 | preliminary |
| 4 | inworld/inworld-tts-2 | 1591 | 1537–1656 | 146 | 75 / 53 / 18 | usable |
| 5 | xai/grok-tts | 1555 | 1492–1620 | 164 | 80 / 66 / 18 | preliminary |
| 6 | elevenlabs/eleven_v4_turbo | 1553 | 1363–1755 | 16 | 8 / 7 / 1 | preliminary |
| 7 | speechify/simba-3.2 | 1548 | 1332–1755 | 16 | 7 / 7 / 2 | preliminary |
| 8 | soniox/tts-rt-v1 | 1541 | 1472–1616 | 126 | 61 / 51 / 14 | preliminary |
| 9 | fishaudio/s2.1-pro | 1531 | 1442–1622 | 70 | 33 / 28 / 9 | preliminary |
| 10 | fishaudio/s2.1-pro-free | 1525 | 1465–1587 | 155 | 68 / 63 / 24 | preliminary |
| 11 | speechify/simba-3.5 | 1520 | 1276–1792 | 7 | 3 / 2 / 2 | preliminary |
| 12 | inworld/inworld-tts-2-flash | 1515 | 1381–1639 | 38 | 15 / 18 / 5 | preliminary |
| 13 | deepgram/aura-2-thalia-en | 1511 | 1446–1574 | 138 | 57 / 55 / 26 | preliminary |
| 14 | elevenlabs/eleven_flash_v2_5 | 1505 | 1442–1569 | 151 | 58 / 61 / 32 | preliminary |
| 15 | deepdub/dd-etts-3.3 | 1481 | 1328–1622 | 34 | 13 / 17 / 4 | preliminary |
| 16 | rime/coda | 1472 | 1401–1539 | 139 | 54 / 64 / 21 | preliminary |
| 17 | smallest/lightning_v3.1_pro | 1464 | 1394–1533 | 151 | 60 / 80 / 11 | preliminary |
| 18 | rime/mistv3 | 1387 | 1313–1455 | 120 | 39 / 65 / 16 | preliminary |
| 19 | gradium/gradium-tts-beta-202609 | 1331 | 1055–1532 | 16 | 4 / 11 / 1 | preliminary |
| 20 | speechify/simba-3.0 | 1331 | 1171–1358 | 1 | 0 / 1 / 0 | preliminary |
| 21 | palabra/palabra-tts-v1 | 1317 | 1110–1475 | 20 | 5 / 13 / 2 | preliminary |
| 22 | alibaba/qwen3-tts-flash-realtime | 1271 | 1175–1356 | 109 | 25 / 75 / 9 | preliminary |
| 23 | airy/airy-tts-v1 | 1257 | 1017–1451 | 12 | 2 / 8 / 2 | preliminary |
| 24 | deepgram/flux-haley-en | 1239 | 1032–1406 | 12 | 2 / 7 / 3 | preliminary |

#### YodaLingua TTS Arena (English, 18 models)

- Every preference rating is "Provisional" (59–60 votes per model; the Space says its uncertainty bands "are not guaranteed confidence intervals"). Objective columns come from 60 clips per model; local models ran on an NVIDIA L4. The Qwen3-TTS rows (8.59% and 259% WER) are far from every other board and look like a run failure in this harness — [YodaLingua API](https://thomcles-yodalingua-tts-arena.hf.space/api/leaderboard/en); method in [Space README](https://huggingface.co/spaces/Thomcles/yodalingua-tts-arena):

| Model | Licence (as listed) | Execution (hardware) | WER % | CER % | Speaker similarity | RTF (lower = faster) | Preference rating | Uncertainty band | Status | Votes |
|---|---|---|---|---|---|---|---|---|---|---|
| Cartesia Sonic 3.6 | Provider API terms | api (Remote API (provider-managed)) | 0.36 | 0.06 | 0.9457 | 0.23 | 1187.8 | 1041.0–1335.0 | Provisional | 59 |
| Inworld TTS-2 | Provider API terms | api (Remote API (provider-managed)) | 0.54 | 0.16 | 0.9374 | 0.25 | 1152.2 | 1022.6–1288.5 | Provisional | 60 |
| chatterbox | MIT | local (NVIDIA L4) | 0.9 | 0.31 | 0.9329 | 1.63 | 1086.1 | 940.6–1244.2 | Provisional | 60 |
| VoxCPM2 | Apache-2.0 | local (NVIDIA L4) | 0.45 | 0.12 | 0.9499 | 2.07 | 1043.1 | 932.0–1206.7 | Provisional | 60 |
| OmniVoice | Non-commercial weights; see model card | local (NVIDIA L4) | 1.43 | 0.75 | 0.958 | 0.36 | 1036.2 | 881.3–1153.8 | Provisional | 60 |
| Breeze-TTS-2 | breezeblue-research-and-non-commercial-license | local (NVIDIA L4) | 1.43 | 0.43 | 0.9473 | 4.91 | 1034.8 | 942.1–1187.1 | Provisional | 60 |
| XTTS-v2 | Coqui Public Model License | local (NVIDIA L4) | 0.63 | 0.24 | 0.8999 | 0.83 | 1034.0 | 882.3–1154.0 | Provisional | 60 |
| higgs-audio-v3-tts-4b-transformers | boson-higgs-tts-3-research-and-non-commercial-license | local (NVIDIA L4) | 0.27 | 0.04 | 0.9398 | 1.63 | 1029.5 | 911.3–1160.1 | Provisional | 60 |
| Qwen3-TTS-12Hz-1.7B-Base | Apache-2.0 | local (NVIDIA L4) | 8.59 | 6.55 | 0.9457 | 3.50 | 1024.0 | 890.3–1141.7 | Provisional | 60 |
| FireRedTTS3 | apache-2.0 | local (NVIDIA L4) | 0.9 | 0.39 | 0.9608 | 2.04 | 1016.5 | 878.5–1181.5 | Provisional | 60 |
| Qwen3-TTS-12Hz-0.6B-Base | Apache-2.0 | local (NVIDIA L4) | 259.09 | 181.76 | 0.9562 | 3.49 | 1014.5 | 883.8–1162.2 | Provisional | 60 |
| dots.tts-soar | apache-2.0 | local (NVIDIA L4) | 0.45 | 0.14 | 0.9529 | 2.64 | 1008.8 | 892.6–1135.6 | Provisional | 59 |
| Fish Audio S2 Pro | Provider API terms | api (Remote API (provider-managed)) | 0.54 | 0.18 | 0.939 | 0.25 | 979.3 | 841.6–1154.8 | Provisional | 60 |
| MOSS-TTS-Local-Transformer-v1.5 | Apache-2.0 | local (NVIDIA L4) | 6.18 | 4.14 | 0.9419 | 1.59 | 945.0 | 789.1–1072.1 | Provisional | 59 |
| Audio8-TTS-Preview-0.1b | audio8-community-license-v1.0 | local (NVIDIA L4) | 0.63 | 0.16 | 0.9418 | 3.71 | 883.4 | 686.8–1026.7 | Provisional | 60 |
| Audio8-TTS-Preview-0.6b | Apache-2.0 | local (NVIDIA L4) | 0.54 | 0.12 | 0.9429 | 3.32 | 860.3 | 724.4–959.8 | Provisional | 60 |
| F5-TTS | CC-BY-NC-4.0 | local (NVIDIA L4) | 3.67 | 1.73 | 0.9394 | 0.28 | 840.4 | 700.8–968.4 | Provisional | 59 |
| VieNeu-TTS-v3-Turbo | Apache-2.0 | local (Not recorded) | 1.34 | 0.41 | 0.9284 | 1.06 | 824.2 | 671.1–924.8 | Provisional | 60 |

#### Banaxi-Tech TTS Arena (small CPU-class models)

- 10 models, 92 rated battles in total, ratings seeded from an automatic score, so the order is weakly supported. It is the only preference data found that includes Piper — [Banaxi-Tech TTS Arena](https://huggingface.co/spaces/Banaxi-Tech/TTS-Arena):

| # | Model | Elo | Params (M) | Battles | W / L / T | Win rate |
|---|---|---|---|---|---|---|
| 1 | Kokoro 82M | 1123.7 | 81.8 | 17 | 12 / 1 / 3 | 92% |
| 2 | Phonon 31M (Gradium) | 1051.5 | 31.0 | 21 | 13 / 3 / 5 | 81% |
| 3 | cirxinx (anonymous) | 1020.7 | 13.1 | 20 | 11 / 6 / 2 | 65% |
| 4 | SupraTTS-1.0-Preview | 1018.6 | 1.0 | 19 | 12 / 4 / 1 | 75% |
| 5 | tiger-alpha (anonymous) | 1005.1 | 1.7 | 15 | 7 / 6 / 1 | 54% |
| 6 | Inflect Micro v2 | 1000.4 | 9.3 | 19 | 9 / 7 / 1 | 56% |
| 7 | Piper (lessac medium) | 938.0 | 15.7 | 19 | 7 / 8 / 1 | 47% |
| 8 | Kitten TTS Nano 0.8 | 840.6 | 14.0 | 14 | 1 / 9 / 1 | 10% |
| 9 | BananaMind TTS V2 (operator's model) | 711.5 | 13.1 | 20 | 1 / 14 / 1 | 7% |
| 10 | BananaMind TTS V1 (operator's model) | 469.0 | 9.5 | 20 | 1 / 16 / 2 | 6% |

#### Where Gepard and KaniTTS appear

- Neither name occurs in the Artificial Analysis Provider Voice or Controlled Voice payloads, the TTS Arena V2 model list, the Vapi standings, the Coval Voice Arena, the YodaLingua English board or the Banaxi board — [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice); [Coval Voice Arena API](https://benchmarks.coval.ai/api/arena/leaderboard); [TTS Arena V2 API](https://tts-agi-tts-arena-v2.hf.space/api/models); [Vapi API](https://humannessindex.vapi.ai/api/models); [YodaLingua API](https://thomcles-yodalingua-tts-arena.hf.space/api/leaderboard/en); [Banaxi-Tech TTS Arena](https://huggingface.co/spaces/Banaxi-Tech/TTS-Arena)
- Also absent from Artificial Analysis: Orpheus, Sesame CSM, Kyutai TTS and Pocket TTS, CosyVoice, F5-TTS, IndexTTS, VoxCPM, Dia, NeuTTS open checkpoints and Piper — [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice)

#### Conflicts between arenas

- Kokoro against Chatterbox: Artificial Analysis puts Kokoro ahead (1059.5 against 1021.5); TTS Arena V2 puts Chatterbox ahead (1489 ±20 against 1476 ±21, overlapping) — [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice); contradicted by [TTS Arena V2 API](https://tts-agi-tts-arena-v2.hf.space/api/models)
- Eleven v3: first among models on Vapi (humanness 98), but #25 of 113 on Artificial Analysis Provider Voice (1198.5) and #22 of 59 on its Controlled Voice board (1074.3) — [Vapi API](https://humannessindex.vapi.ai/api/models); contradicted by [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice)
- A vendor's snapshot claim against the current board: Cartesia's product page says "Artificial Analysis Ranked #1 in Speech Arena"; on 2026-12-25 Sonic 3.6 is #10 of 113 on the Provider Voice board (1297.4 ±11) and #13 of 59 on the Controlled Voice board (1158.7 ±10) — [Cartesia Sonic page](https://cartesia.ai/sonic); contradicted by [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice)
- Licence flags disagree between boards: Artificial Analysis flags VibeVoice 1.5B as not commercially usable while the Hugging Face Open TTS Leaderboard lists it as `mit`; Artificial Analysis flags Magpie as commercially usable while the same leaderboard lists its licence as `custom` — [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice); contradicted by [Open TTS Leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard)

### Inferences
- Artificial Analysis says its ratings are reported "on the standard Elo scale". On the usual 400-point logistic scale the gaps translate to these expected head-to-head preferences for Eleven v4: about 59% against Fish Audio Drama 3 (61 Elo), about 72% against Ming-3.0-tts (167 Elo), about 80% against Phonon 31M (237 Elo) and about 84% against Kokoro (282 Elo).
- For a support or sales agent the Customer Service board is the closest proxy, and the Assistants board the next closest. On customer-service prompts the open field is closer to the top than on the pooled board: Drama 3 is 54 Elo behind Eleven v4, Ming-3.0-tts 152 behind, and Phonon 31M rises to #38 of 109 (1204.8, 193 behind). On assistants prompts Ming-3.0-tts keeps its distance (153 behind Eleven v4) but Phonon 31M falls back to 267 behind, level with ElevenLabs Turbo v2.5 and Flash v2.5. A small model's rank on this board is therefore a property of the script as well as of the model: for Phonon 31M the pooled figure (237 behind Eleven v4) hides a range from 193 behind on customer-service prompts to 364 behind on entertainment prompts.
- The three open-weights models in the Artificial Analysis top 30 (Drama 3, Drama 3 Preview, Breeze TTS 2) are all flagged non-commercial; the first commercially usable one is Ming-3.0-tts at #31. A commercially usable, self-hosted stack therefore gives up about 106 Elo against the best open weights and 167–185 against the best closed systems on this board.
- The arenas disagree enough (Eleven v3, Kokoro against Chatterbox) that a single arena should not decide a model choice. The differences follow design: Vapi uses one cloned voice, a support script and phone-style audio; Artificial Analysis Provider Voice uses each vendor's own stock voices.
- Orpheus's Vapi result (above ElevenLabs Turbo v2 and Flash v2.5 with a cloned voice) is the strongest preference evidence for any open model in a voice-agent setting, but Orpheus is the one model on that page with no latency figure, and it is slower than real time in its reference implementation (section 4).
- On the crowd-voted TTS Arena conversational domain the open models people actually self-host (Chatterbox 1481, Magpie 1450, Kokoro 1439) sit 43–105 Elo below ElevenLabs Turbo v2.5 and Flash v2.5 (1544, 1524) and 148–190 below the leader (1629). Its roster is older than the Artificial Analysis one (no Eleven v4, Drama 3, Ming or Phonon rows), so it complements that board and does not replace it.
- Because Gepard is unranked, any claim that it "sounds as good as" a commercial system rests on the vendor's own predicted-MOS numbers (section 2).

### Gaps
- No arena lists Gepard or KaniTTS. Getting a rating would need nineninesix to be added by Artificial Analysis or TTS Arena V2, or a voice-cloning submission to Vapi; none of these can be self-served.
- The Artificial Analysis category boards rest on far fewer comparisons than the pooled board, so two models that are a few tens of Elo apart on a category board are not separated (interval widths are in Cited Findings).
- Language-specific arenas were identified but not extracted (Arabic `Navid-AI/Arabic-TTS-Arena`, Korean `channelcorp/KO-TTS-Arena`, Russian `ESpeech/open_tts_leaderboard_ru`, Bangla `riverborn/bangla-tts-leaderboard`, and Hebrew, Turkish, zh-TW, Lithuanian, Malay and Catalan boards).
- Vapi's API does not return latency; the values above were read from the page's chart labels, and Orpheus has none.

## 2. Automatic quality benchmarks: intelligibility, naturalness predictors, hard text, pronunciation and hallucination

### Takeaway
Read-speech intelligibility no longer separates models (51 of 66 open models score 1.3% error or lower on Seed-TTS-eval on the Hugging Face Open TTS Leaderboard); what separates them is hard text (numbers, dates, URLs, abbreviations) and human-judged pronunciation, where Kokoro, Magpie and Chatterbox fall far behind. Gepard's only quality numbers are vendor-run (Seed-TTS-eval WER 0.036, SIM 0.585, NISQA 4.25), and in the vendor's own technical report Kokoro, Cartesia, ElevenLabs and Grok-TTS all score better than Gepard on WER, UTMOS and NISQA.

### Cited Findings

#### Benchmark records

| Benchmark | Run by (independent or vendor) | Test set, metric, conditions | Snapshot read | Open? How to run it |
|---|---|---|---|---|
| Hugging Face Open TTS Leaderboard | Hugging Face audio team. Independent of model vendors, with two caveats: a new model is added by pull request (the submitter writes the backend, runs the shared harness on Hugging Face Jobs and reports the printed scores; the README says "A maintainer will then publish the results to the leaderboard"), and two of the test sets were written by vendors of models ranked on the board (ZTTS2-Eval by Zyphra, the hard-sentence set by Gradium). | Six sets: Seed-TTS-eval, CV3-Eval, MiniMax multilingual, Neyshekar, ZTTS2-Mini-clean, Gradium hard sentences. Error rate is WER or CER from Qwen3-ASR-1.7B (Whisper-large-v3 for 12 ZTTS2 languages and Polish). UTMOS22 for English. SIM is the Seed-TTS-eval WavLM score ×100, cloning mode only. RTFx on one H200, batch 32 where supported. | "Last updated on 23 December 2026 (v1.11.1)", read through the Space's API on 2026-12-25. | Harness is public. Needs a Hugging Face account with Jobs credits; Seed-TTS-eval and CV3-Eval must be re-downloaded because their licences forbid redistribution. `bash <backend>/submit_jobs.sh`, then `python scripts/score_model.py --model_id … --language en`, then `python scripts/open_results_pr.py …`. The results dataset itself is private. |
| VoiceHub Arena | Individual maintainer (kadirnar). Independent. | Seed-TTS-eval English, 1,088 texts per model, pinned Whisper large-v3, one A100; models and the recogniser run one after another under a GPU lock ("a single-GPU runner"). Reports WER, CER, RTF, whole-utterance latency, peak VRAM. | Campaign completed 15 September 2026 (33 models, 198 shards, 35,904 scored recordings); six extra "full reference experiments" for Llasa and Dia dated 16 September 2026; files read 2026-12-25. | Leaderboard CSV, per-clip data and the runner are public (`python scripts/run_public_suite.py`). |
| Seed-TTS-eval tables on the Gepard model card and in the Gepard technical report (arXiv 2609.04222) | nineninesix. Vendor-run. | 1,088 paired prompts. Main table: seven models all synthesised by the vendor with reference audio (`seed_tts_eval_en_vc` mode), "our own runs on identical inputs, not a compilation of third-party numbers". Appendix C: five commercial or large systems run without cloning on the same prompts. WER by Whisper, SIM by WavLM, UTMOS, NISQA-MOS with three sub-scores. Gepard was run single-pass without classifier-free guidance, the configuration it serves in production. | Card and report (v1) read 2026-12-25. | The test set is public; the vendor's scoring scripts and the versions of the commercial models it called were not found. |
| nineninesix Multilingual Speech Benchmark v2.0 | nineninesix. Vendor-run. | 4 languages × 42 voices, 63,000 utterances per model, Whisper-large-v3, paired cluster bootstrap. WER split into deletions, insertions, substitutions; catastrophic, runaway and truncated clips counted. | Report in the gepard-1.1 repository, read 2026-12-25. | Dataset and harness are public. |
| Seed-TTS-eval, CV3-Eval tables in papers | Model authors (VoxCPM2, Qwen3-TTS). Vendor-compiled, mostly self-reported. | Seed-TTS-eval test-en (1,088), test-zh (2,020), zh-hard; CV3-Eval multilingual. WER or CER and SIM. | Papers read 2026-12-25. | Test sets are public; each row used its authors' own setup. |
| LibriSpeech-PC test-clean | F5-TTS authors (2024). Vendor-compiled. | Zero-shot cloning, 1,127 samples, WER, SIM-o, RTF on an RTX 3090. | Paper v3 read 2026-12-25. | Public test set. No 2026 model in the sources read reports on it. |
| EmergentTTS-Eval | Boson AI, the vendor of Higgs Audio. Vendor-run; accepted to the NeurIPS 2025 datasets-and-benchmarks track. | Six scenarios (emotions, paralinguistics, foreign words, syntactic complexity, complex pronunciation such as URLs and formulas, questions). WER plus win-rate against gpt-4o-mini-tts (Alloy), judged by Gemini 2.5 Pro. | Repository leaderboard read 2026-12-25. Its two update notes are both dated "[8-10-25]"; no 2026 model is on it. | Public code and dataset. Needs a judge API key, or a local judge served through vLLM (`--judger_base_url`). |
| InstructTTSEval | Academic authors (arXiv 2506.16381). | Instruction following: acoustic parameters (APS), descriptive style (DSD), role play (RP), judged by Gemini. | Paper and later vendor tables read 2026-12-25. | Public. Not applicable to models without instruction control (Gepard, Kokoro). |
| TTSDS2 | University of Edinburgh (Minixhofer, Klejch, Bell). Independent, academic. | Distribution distance to real speech on generic, speaker, prosody and intelligibility factors, 14 languages, cloning systems. | Aggregated CSV in the public dataset, read 2026-12-25. Covers 2022–2024 systems only. | Package and data are public. |
| Artificial Analysis Pronunciation Robustness | Artificial Analysis. Independent. | Fixed challenge sentences, one pinned US English voice, prompts sent as written with no normalisation by the tester. "Three or more independent third-party reviewers judge over 95% of clips"; for each highlighted span they answer Yes, No or "I could not tell". Score is Yes ÷ (Yes + No), overall and in four categories, with span-clustered 95% CI. | Page data, 2026-12-25. 36 models. | Not open. |
| Async TTS normalisation benchmark | Async, a TTS vendor. Vendor-run. | About 1,000 sentences and 2,200 units (numbers, dates, currency and similar) judged correct or not. | Space data files, 2026-12-25. | Data files are public. No open model included. |
| KoelLabs English TTS pronunciation control leaderboard | Koel Labs Research; none of the 16 ranked systems is its own. | Whether a system follows explicit phoneme and lexical-stress instructions: learner phrases, brand names, word stress and same-spelling pairs, plus isolated words from PhonBench. Phone feature error rate (PFER) from an automatic IPA judge; two voices per system; 16 systems, 1,333 cases each. Overall score is the average share of other systems beaten across four tests. | Space page read 2026-12-25. | Code AGPL-3.0, per-case scores public; part of the corpus needs a data-use agreement (`python -m benchmark.run prepare`, then `rank`). |

- Sources for the records: [Open TTS Leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard) and its [harness](https://github.com/huggingface/open-tts-leaderboard); [VoiceHub Arena](https://huggingface.co/spaces/VoiceHub/voicehub-arena) and its [repository](https://github.com/kadirnar/voicehub-arena); [Gepard 1.0 model card](https://huggingface.co/nineninesix/gepard-1.0) and [Gepard technical report](https://arxiv.org/abs/2609.04222); [Gepard 1.1 benchmark report](https://huggingface.co/nineninesix/gepard-1.1/blob/main/BENCHMARK_REPORT.md), [benchmark dataset](https://huggingface.co/datasets/nineninesix/multilingual-tts-benchmark) and [harness](https://github.com/nineninesix-ai/make-tts-benchmark); [VoxCPM2 report](https://arxiv.org/html/2606.06928); [Qwen3-TTS report](https://arxiv.org/html/2601.15621); [F5-TTS paper](https://arxiv.org/html/2410.06885v3); [EmergentTTS-Eval](https://github.com/boson-ai/EmergentTTS-Eval-public); [InstructTTSEval](https://arxiv.org/html/2506.16381v1); [TTSDS](https://github.com/ttsds/ttsds); [Artificial Analysis methodology](https://artificialanalysis.ai/methodology/text-to-speech); [Async benchmark](https://huggingface.co/spaces/async-vocie-ai/text-to-speech-normalization-benchmark); [KoelLabs leaderboard](https://huggingface.co/spaces/KoelLabs/TTS-pronunciation-control-EN).

#### Hugging Face Open TTS Leaderboard, English, fixed voice (no cloning)

- One table, three views: the five-set English average (57 models), Seed-TTS-eval alone (66 models) and the Gradium hard-sentence set alone (60 models; numbers, dates, units, abbreviations, phone numbers, URLs). RTFx, UTMOS, size and licence are from the five-set row where it exists. Models evaluated on CPU are marked in the footnote column; the leaderboard says their RTFx is not comparable with H200 rows — [Open TTS Leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard):

| # (5-set avg) | Model | Avg error rate % (5 English sets) | Seed-TTS-eval only: ER % (rank) | Gradium hard sentences only: ER % (rank) | RTFx | UTMOS | Size (B params) | Licence (as listed) | Leaderboard footnote |
|---|---|---|---|---|---|---|---|---|---|
| 1 | neuphonic/neutts-mini-1 | 1.07 | 0.76 (#9/66) | 2.46 (#1/60) | 19.08 | 4.40 | 0.047 | custom | CPU, 4 threads |
| 2 | oddadmix/tiny-voca-english | 1.10 | 0.67 (#2/66) | 3.02 (#3/60) | 54.19 | 4.55 | 0.0045 | apache-2.0 | Evaluated on CPU (host CPU of H200 flavor with 1 thread). |
| 3 | oddadmix/micro-voca-english | 1.11 | 0.70 (#3/66) | 2.74 (#2/60) | 65.48 | 4.53 | 0.0023 | apache-2.0 | Evaluated on CPU (host CPU of H200 flavor with 1 thread). |
| 4 | bgub/pokka | 1.44 | 0.86 (#24/66) | 4.27 (#6/60) | 57.54 | 4.35 | 0.421 | apache-2.0 | — |
| 5 | bgub/pokka (Mini) | 1.50 | 0.88 (#25/66) | 4.24 (#5/60) | 132.05 | 4.15 | 0.12 | apache-2.0 | — |
| 6 | software-mansion/Reverb-TTS | 1.59 | 0.65 (#1/66) | 4.80 (#7/60) | 200.23 | 4.46 | 0.297 | cc-by-nc-4.0 | — |
| 7 | N0t-Harshil/BHOLE | 1.61 | 0.88 (#27/66) | 4.83 (#8/60) | 25.87 | 4.44 | 0.0058 | apache-2.0 | ONNX Runtime on H200 host CPU, 4 threads, heart voice |
| 8 | gradium/phonon-31m-en | 1.66 | 0.82 (#16/66) | 5.27 (#10/60) | 4.70 | 4.45 | 0.0411 | apache-2.0 | Evaluated on CPU (cpu-upgrade on HF Jobs). |
| 9 | gradium/phonon-13.3m-en | 1.66 | 0.79 (#12/66) | 5.21 (#9/60) | 7.44 | 4.47 | 0.016 | CC-BY-NC-4.0 | Evaluated on CPU (cpu-upgrade on HF Jobs). |
| 10 | ConwayResearch/Underdog-Woof | 1.67 | 0.92 (#30/66) | 3.90 (#4/60) | 13.47 | 4.45 | 0.038 | custom | CPU only (numpy, 8 threads on the H200 host). |
| 11 | gradium/phonon-40m-en | 1.75 | 0.85 (#22/66) | 5.92 (#11/60) | 4.28 | 4.45 | 0.0505 | CC-BY-NC-4.0 | Evaluated on CPU (cpu-upgrade on HF Jobs). |
| 12 | hexgrad/Kokoro-82M | 1.84 | 0.76 (#8/66) | 6.64 (#15/60) | 73.29 | 4.51 | 0.08 | apache 2.0 | — |
| 13 | sahilmahendrakar/Paradee-8M-v1.3 | 1.93 | 0.83 (#19/66) | 6.98 (#16/60) | 49.43 | 4.38 | 0.008 | apache-2.0 | — |
| 14 | gradium/phonon-6.8m-en | 1.95 | 0.75 (#5/66) | 6.23 (#12/60) | 7.87 | 4.46 | 0.0095 | CC-BY-NC-4.0 | Evaluated on CPU (cpu-upgrade on HF Jobs). |
| 15 | maya-research/maya2-native | 2.12 | 1.24 (#47/66) | 6.48 (#13/60) | 99.48 | 4.13 | 2.03 | apache-2.0 | — |
| 16 | drmhse/nano-edge-tts-standalone | 2.19 | 0.80 (#14/66) | 8.26 (#21/60) | 747.50 | 4.46 | 0.0033 | apache-2.0 | — |
| 17 | n4ze3m/tiny-voca (M2) | 2.20 | 0.84 (#21/66) | 7.95 (#19/60) | 51.08 | 4.35 | 0.0045 | apache-2.0 | Evaluated on CPU (host CPU of H200 flavor): RTFx is not comparable with H200. |
| 18 | n4ze3m/tiny-voca (F2) | 2.23 | 0.83 (#18/66) | 8.23 (#20/60) | 56.28 | 4.43 | 0.0045 | apache-2.0 | Evaluated on CPU (host CPU of H200 flavor): RTFx is not comparable with H200. |
| 19 | shadow-line/stealth-tts | 2.37 | 0.83 (#20/66) | 7.42 (#18/60) | 331.91 | 4.21 | 0.0001 | gpl-3.0 | — |
| 20 | karlhajal/neural-concat-tts | 2.43 | 1.50 (#52/66) | 6.58 (#14/60) | 16.96 | 4.17 | 0.02 | mit | — |
| 21 | Zyphra/ZONOS3-Mini | 2.48 | 1.16 (#46/66) | 8.79 (#23/60) | 65.47 | 4.35 | 0.8 | apache-2.0 | A native default voice per language (https://huggingface.co/Zyphra/ZONOS3-Mini/blob/main/gguf/voice… |
| 22 | IndexTeam/IndexTTS-2.5 | 2.72 | 1.16 (#45/66) | 8.48 (#22/60) | 2.34 | 3.93 | 1.67 | custom | Fixed reference voice per language from gradium/phonon-voices |
| 23 | spybyscript/scyllasband | 2.75 | 0.95 (#34/66) | 10.04 (#26/60) | 106.98 | 4.34 | 0.16 | apache-2.0 | — |
| 24 | BreezeBlue/Breeze-TTS-2 | 2.79 | 1.09 (#44/66) | 9.63 (#25/60) | 3.29 | 3.92 | 3.47 | custom | — |
| 25 | jordand/echo-tts-base | 2.83 | 0.95 (#32/66) | 10.94 (#29/60) | 4.47 | 4.28 | 2.8 | cc-by-nc-sa-4.0 | — |
| 26 | lion-ai/wilga | 2.86 | 0.95 (#33/66) | 10.35 (#28/60) | 38.46 | 4.25 | 0.006 | cc-by-nc-4.0 | — |
| 27 | Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice | 2.87 | 0.94 (#31/66) | 11.38 (#32/60) | 12.82 | 4.43 | 1.92 | apache 2.0 | — |
| 28 | inclusionAI/Ming-3.0-tts-0.5B | 3.10 | 0.72 (#4/66) | 12.72 (#34/60) | 1.15 | 4.30 | 1.48 | mit | — |
| 29 | kyutai/pocket-tts | 3.17 | 0.85 (#23/66) | 13.03 (#38/60) | 9.32 | 4.37 | 0.1 | cc-by-4.0 | — |
| 30 | fishaudio/drama-3 | 3.23 | 1.08 (#43/66) | 9.38 (#24/60) | 21.66 | 4.44 | 35 | custom | — |
| 31 | owensong/Inflect-Mini-v3 | 3.29 | 0.76 (#10/66) | 13.37 (#40/60) | 48.37 | 4.46 | 0.0343 | apache-2.0 | — |
| 32 | bosonai/higgs-tts-3-4b | 3.31 | 1.30 (#50/66) | 7.23 (#17/60) | 60.92 | 4.43 | 4.65 | custom | — |
| 33 | ampixa/sanoTTS (heart) | 3.35 | 0.96 (#35/66) | 13.00 (#37/60) | 130.83 | 3.31 | 0.0023 | gpl-3.0 | Evaluated on CPU (host CPU of H200 flavor, NumPy backend). |
| 34 | Edge0/Audio8-TTS-Realistic-0.6b | 3.41 | 0.81 (#15/66) | 14.15 (#45/60) | 10.88 | 4.44 | 0.94 | apache-2.0 | — |
| 35 | ampixa/sanoTTS (heart-nano) | 3.42 | 1.06 (#41/66) | 13.34 (#39/60) | 171.17 | 3.89 | 0.0001 | gpl-3.0 | Evaluated on CPU (host CPU of H200 flavor, NumPy backend). |
| 36 | microsoft/VibeVoice-Realtime-0.5B | 3.53 | 1.05 (#40/66) | 13.53 (#42/60) | 2.68 | 4.46 | 1.36 | mit | — |
| 37 | WhissleAI/steer-tts-edge | 3.53 | 0.90 (#29/66) | 13.40 (#41/60) | 95.95 | 4.32 | 0.0155 | cc-by-nc-4.0 | — |
| 38 | Supertone/supertonic-3 | 3.61 | 0.75 (#7/66) | 14.78 (#47/60) | 51.52 | 4.45 | 0.1 | Open RAIL-M | — |
| 39 | WhissleAI/steer-tts | 3.61 | 0.96 (#36/66) | 14.03 (#44/60) | 47.85 | 4.41 | 0.0407 | cc-by-nc-4.0 | — |
| 40 | gradium/phonon-4.5m-en-9voices | 3.66 | 1.98 (#56/66) | 10.32 (#27/60) | 7.92 | 4.46 | 0.0072 | CC-BY-NC-4.0 | Evaluated on CPU (cpu-upgrade on HF Jobs). |
| 41 | FunAudioLLM/Fun-CosyVoice3-0.5B-2512 (RL) | 3.68 | 0.88 (#26/66) | 15.59 (#49/60) | 2.78 | 4.31 | 0.11 | cc-by-4.0 | Fixed reference voice per language from gradium/phonon-voices |
| 42 | Firoj112/pawp-tts-1.5m | 3.70 | 1.30 (#51/66) | 11.28 (#31/60) | 129.59 | 2.89 | 0.0015 | cc-by-4.0 | Generated on CPU (H200 host CPU); RTFx is not comparable with H200 GPU models. |
| 43 | ResembleAI/chatterbox (ChatterboxTTS) | 3.75 | 1.00 (#38/66) | 14.87 (#48/60) | 2.18 | 4.41 | 0.8 | mit | — |
| 44 | pujan888/kaji-tts | 3.78 | 1.74 (#54/66) | 12.94 (#36/60) | 90.70 | 3.25 | 0.0012 | custom | CPU only (ONNX Runtime, 1 thread): RTFx is not comparable with H200 models |
| 45 | OpenMOSS-Team/MOSS-TTS | 3.80 | 2.00 (#57/66) | 11.63 (#33/60) | 6.08 | 4.27 | 8.49 | apache 2.0 | — |
| 46 | TEQUILA123/suxin-light | 3.92 | 2.41 (#59/66) | 12.91 (#35/60) | 210.47 | 3.93 | 0.0286 | mit | Evaluated on H200 GPU (FP32, batch size 1). |
| 47 | k2-fsa/OmniVoice | 3.94 | 0.75 (#6/66) | 16.24 (#50/60) | 40.09 | 4.31 | 0.81 | cc-by-nc | — |
| 48 | mistralai/Voxtral-4B-TTS-2603 | 3.96 | 1.56 (#53/66) | 13.53 (#43/60) | 46.62 | 4.28 | 4 | cc-by-nc-4.0 | — |
| 49 | empero-ai/PiVo-1.4M | 4.84 | 0.83 (#17/66) | 20.70 (#53/60) | 11.31 | 4.33 | 0.0014 | apache-2.0 | Unknown words phonemized with g2p_en; runs on CPU (1 thread) |
| 50 | tencent/AuK | 5.07 | 0.88 (#28/66) | 20.04 (#52/60) | 6.24 | 4.08 | 1.53 | mit | Fixed reference voice per language from gradium/phonon-voices |
| 51 | openbmb/VoxCPM2 | 5.27 | 2.95 (#60/66) | 17.39 (#51/60) | 1.84 | 3.93 | 2.38 | apache 2.0 | — |
| 52 | facebook/seamless-m4t-v2-large | 5.56 | 1.26 (#49/66) | 22.38 (#54/60) | 155.84 | 3.97 | 1.67 | cc-by-nc-4.0 | — |
| 53 | LiquidAI/LFM3-Audio-2B | 5.64 | 0.77 (#11/66) | 23.75 (#55/60) | 14.80 | 4.45 | 2.05 | custom | — |
| 54 | microsoft/speecht5_tts | 8.13 | 1.01 (#39/66) | 33.54 (#58/60) | 113.48 | 4.22 | 0.14 | mit | — |
| 55 | vibevoice/VibeVoice-1.5B-hf | 8.22 | 5.28 (#63/66) | 26.56 (#56/60) | 22.57 | 3.37 | 2.7 | mit | — |
| 56 | nvidia/magpie_tts_multilingual_357m | 8.67 | 0.79 (#13/66) | 36.75 (#59/60) | 12.01 | 4.46 | 0.31 | custom | — |
| 57 | naklecha/caramel-2 | 11.26 | 2.99 (#61/66) | 41.90 (#60/60) | 2.51 | 3.84 | 1.1 | apache-2.0 | — |
| — | LiquidAI/LFM2.5-Audio-1.5B | not in 5-set average | 1.00 (#37/66) | 14.56 (#46/60) | 1.78 | 4.33 | 1.53 | custom | — |
| — | bosonai/higgs-tts-2-3b-base | not in 5-set average | 1.07 (#42/66) | not evaluated | 27.68 | 4.34 | 5.38 | custom | — |
| — | owensong/Inflect-Micro-v2 | not in 5-set average | 1.24 (#48/66) | 11.07 (#30/60) | 90.67 | 4.40 | 0.0093 | apache 2.0 | — |
| — | Qwen/Qwen3-Omni-30B-A3B-Instruct | not in 5-set average | 1.80 (#55/66) | not evaluated | 12.36 | 4.43 | 35.26 | apache 2.0 | — |
| — | espnet/fastspeech2_conformer_with_hifigan | not in 5-set average | 2.37 (#58/66) | not evaluated | 82.21 | n/a | 0.08 | apache 2.0 | — |
| — | facebook/mms-tts-eng | not in 5-set average | 4.42 (#62/66) | not evaluated | 87.20 | n/a | 0.04 | cc-by-nc-4.0 | — |
| — | suno/bark-small | not in 5-set average | 6.54 (#64/66) | not evaluated | 24.75 | n/a | 0.4 | mit | — |
| — | suno/bark | not in 5-set average | 8.01 (#65/66) | not evaluated | 11.55 | n/a | 1.1 | mit | — |
| — | nari-labs/Dia-1.6B-0626 | not in 5-set average | 31.98 (#66/66) | not evaluated | 1.05 | n/a | 1.61 | apache 2.0 | — |
| — | ResembleAI/chatterbox (ChatterboxMultilingualTTS) | not in 5-set average | not evaluated | 32.29 (#57/60) | 1.66 | 4.28 | 0.8 | mit | — |

- Not on this leaderboard at v1.11.1: Gepard, KaniTTS, Orpheus, Sesame CSM, Kyutai TTS 1.6B, F5-TTS, XTTS-v2, Piper, Chatterbox Turbo, Zonos v0.1, CosyVoice 2; Fish S2 Pro appears only on the streaming tab — [Open TTS Leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard)
- Two English test sets come from vendors whose own models rank well on them: the hard-sentence set is `gradium/tts-hard-sentences-202610`, and Gradium's Phonon models score 5.21–6.23% on it (ranks 9–12 of 60, with the nine-voice 4.5M variant at 10.32%); ZTTS2-Eval is Zyphra's, and ZONOS3-Mini is Zyphra's model — [Open TTS Leaderboard harness README](https://github.com/huggingface/open-tts-leaderboard); [Open TTS Leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard)
- UTMOS is close to saturated: 36 of the 57 models in the five-set table score 4.30 or higher (range 2.89–4.55) — [Open TTS Leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard)
- Hard text is where models spread out: on the Gradium set only 8 of 60 models stay at or below 5% error and 35 exceed 10%; Kokoro scores 6.64%, Chatterbox 14.87%, Ming-3.0-tts 12.72%, Qwen3-TTS-1.7B 11.38%, Magpie 36.75% — [Open TTS Leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard)

#### Hugging Face Open TTS Leaderboard, multilingual, fixed voice

- Nine languages (English, Chinese, French, Spanish, German, Italian, Japanese, Korean, Portuguese). Rows covering at least six of the nine are shown; 50 of the 73 rows, mostly English-only models, are left out. Ranks are given only to models with full coverage — [Open TTS Leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard):

| # | Model | Coverage | Avg error rate % | RTFx | en WER | zh CER | fr WER | es WER | de WER | it WER | ja CER | ko CER | pt WER | Licence (as listed) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | neuphonic/neutts-mini-1 | 9/9 | 2.36 | 22.80 | 1.07 | 1.69 | 2.69 | 2.12 | 2.23 | 1.39 | 3.84 | 2.52 | 3.72 | custom |
| 2 | bgub/pokka | 9/9 | 2.85 | 63.29 | 1.44 | 1.87 | 3.85 | 2.90 | 2.49 | 1.70 | 4.46 | 2.82 | 4.11 | apache-2.0 |
| 3 | bgub/pokka (Mini) | 9/9 | 2.89 | 142.45 | 1.50 | 1.75 | 4.49 | 2.30 | 2.18 | 2.16 | 4.43 | 2.73 | 4.48 | apache-2.0 |
| 4 | k2-fsa/OmniVoice | 9/9 | 3.45 | 40.02 | 3.94 | 1.08 | 3.57 | 4.12 | 3.96 | 1.67 | 3.83 | 2.64 | 6.28 | cc-by-nc |
| 5 | fishaudio/drama-3 | 9/9 | 4.36 | 21.54 | 3.23 | 2.04 | 4.80 | 4.79 | 4.12 | 2.95 | 5.37 | 4.92 | 7.06 | custom |
| 6 | OpenMOSS-Team/MOSS-TTS | 9/9 | 5.30 | 21.49 | 3.80 | 1.43 | 7.06 | 6.12 | 5.52 | 2.57 | 7.70 | 3.24 | 10.29 | apache 2.0 |
| 7 | openbmb/VoxCPM2 | 9/9 | 5.33 | 1.83 | 5.27 | 1.84 | 6.40 | 6.31 | 6.48 | 2.50 | 6.02 | 3.12 | 10.06 | apache 2.0 |
| 8 | Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice | 9/9 | 5.59 | 12.26 | 2.87 | 1.46 | 7.68 | 6.78 | 8.91 | 1.83 | 5.00 | 2.77 | 13.05 | apache 2.0 |
| 9 | Edge0/Audio8-TTS-Realistic-0.6b | 9/9 | 5.70 | 10.79 | 3.41 | 1.69 | 7.10 | 7.93 | 6.07 | 3.34 | 6.76 | 3.78 | 11.26 | apache-2.0 |
| 10 | bosonai/higgs-tts-3-4b | 9/9 | 6.72 | 62.42 | 3.31 | 1.82 | 7.29 | 13.95 | 7.87 | 7.52 | 6.16 | 5.26 | 7.27 | custom |
| 11 | LiquidAI/LFM3-Audio-2B | 9/9 | 10.18 | 15.07 | 5.64 | 2.94 | 13.99 | 15.48 | 10.97 | 3.30 | 12.70 | 7.00 | 19.57 | custom |
| 12 | facebook/seamless-m4t-v2-large | 9/9 | 10.99 | 162.45 | 5.56 | 5.52 | 15.24 | 14.18 | 11.40 | 4.13 | 16.50 | 7.14 | 19.24 | cc-by-nc-4.0 |
| — | Zyphra/ZONOS3-Mini | 8/9 | 4.29 | 70.51 | 2.48 | 1.99 | 7.90 | 4.61 | 3.44 | 1.67 | n/a | 4.40 | 7.81 | apache-2.0 |
| — | Supertone/supertonic-3 | 8/9 | 5.20 | 60.18 | 3.61 | n/a | 7.71 | 6.21 | 6.06 | 1.93 | 4.03 | 2.32 | 9.70 | Open RAIL-M |
| — | FunAudioLLM/Fun-CosyVoice3-0.5B-2512 (RL) | 8/9 | 10.26 | 2.79 | 3.68 | 1.18 | 9.18 | 7.55 | 7.85 | 3.91 | 45.48 | 3.25 | n/a | cc-by-4.0 |
| — | ResembleAI/chatterbox (ChatterboxMultilingualTTS) | 8/9 | 12.05 | 1.70 | n/a | 11.93 | 16.55 | 13.62 | 17.70 | 4.29 | 8.69 | 7.59 | 16.00 | mit |
| — | microsoft/VibeVoice-Realtime-0.5B | 8/9 | 14.89 | 2.79 | 3.53 | n/a | 14.84 | 11.11 | 25.11 | 3.76 | 20.02 | 21.87 | 18.86 | mit |
| — | hexgrad/Kokoro-82M | 7/9 | 3.03 | 84.99 | 1.84 | 2.33 | 4.03 | 3.00 | n/a | 1.57 | 4.76 | n/a | 3.71 | apache 2.0 |
| — | inclusionAI/Ming-3.0-tts-0.5B | 7/9 | 3.98 | 1.12 | 3.10 | 1.68 | 5.46 | 6.35 | 4.45 | n/a | 4.50 | 2.28 | n/a | mit |
| — | nvidia/magpie_tts_multilingual_357m | 7/9 | 9.00 | 10.31 | 8.67 | 2.44 | 16.35 | 15.22 | 12.91 | 3.36 | 4.01 | n/a | n/a | custom |
| — | software-mansion/Reverb-TTS | 6/9 | 2.30 | 231.56 | 1.59 | n/a | 3.07 | 2.37 | 1.98 | 1.12 | n/a | n/a | 3.70 | cc-by-nc-4.0 |
| — | kyutai/pocket-tts | 6/9 | 10.14 | 8.53 | 3.17 | n/a | 6.34 | 15.97 | 13.66 | 5.47 | n/a | n/a | 16.21 | cc-by-4.0 |
| — | mistralai/Voxtral-4B-TTS-2603 | 6/9 | 12.14 | 48.83 | 3.96 | n/a | 17.41 | 11.05 | 15.18 | 6.69 | n/a | n/a | 18.53 | cc-by-nc-4.0 |

- The four languages Gepard supports (English, Spanish, Portuguese, Dutch). Rows covering at least three of the four are shown. Gepard itself is not on the board — [Open TTS Leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard):

| # | Model | Coverage | Avg error rate % | RTFx | en WER | es WER | pt WER | nl WER | Licence (as listed) |
|---|---|---|---|---|---|---|---|---|---|
| 1 | bgub/pokka | 4/4 | 3.19 | 62.60 | 1.44 | 2.90 | 4.11 | 4.30 | apache-2.0 |
| 2 | k2-fsa/OmniVoice | 4/4 | 4.11 | 42.65 | 3.94 | 4.12 | 6.28 | 2.12 | cc-by-nc |
| 3 | fishaudio/drama-3 | 4/4 | 4.40 | 22.15 | 3.23 | 4.79 | 7.06 | 2.51 | custom |
| 4 | Supertone/supertonic-3 | 4/4 | 5.49 | 61.55 | 3.61 | 6.21 | 9.70 | 2.44 | Open RAIL-M |
| 5 | openbmb/VoxCPM2 | 4/4 | 6.51 | 1.91 | 5.27 | 6.31 | 10.06 | 4.42 | apache 2.0 |
| 6 | Edge0/Audio8-TTS-Realistic-0.6b | 4/4 | 6.55 | 10.66 | 3.41 | 7.93 | 11.26 | 3.59 | apache-2.0 |
| 7 | bosonai/higgs-tts-3-4b | 4/4 | 6.92 | 61.32 | 3.31 | 13.95 | 7.27 | 3.16 | custom |
| 8 | facebook/seamless-m4t-v2-large | 4/4 | 10.96 | 160.73 | 5.56 | 14.18 | 19.24 | 4.87 | cc-by-nc-4.0 |
| 9 | mistralai/Voxtral-4B-TTS-2603 | 4/4 | 11.28 | 49.61 | 3.96 | 11.05 | 18.53 | 11.57 | cc-by-nc-4.0 |
| 10 | LiquidAI/LFM3-Audio-2B | 4/4 | 11.31 | 15.17 | 5.64 | 15.48 | 19.57 | 4.56 | custom |
| 11 | microsoft/VibeVoice-Realtime-0.5B | 4/4 | 19.15 | 2.78 | 3.53 | 11.11 | 18.86 | 43.11 | mit |
| — | neuphonic/neutts-mini-1 | 3/4 | 2.30 | 21.97 | 1.07 | 2.12 | 3.72 | n/a | custom |
| — | software-mansion/Reverb-TTS | 3/4 | 2.55 | 220.09 | 1.59 | 2.37 | 3.70 | n/a | cc-by-nc-4.0 |
| — | bgub/pokka (Mini) | 3/4 | 2.76 | 139.83 | 1.50 | 2.30 | 4.48 | n/a | apache-2.0 |
| — | hexgrad/Kokoro-82M | 3/4 | 2.85 | 74.37 | 1.84 | 3.00 | 3.71 | n/a | apache 2.0 |
| — | Zyphra/ZONOS3-Mini | 3/4 | 4.97 | 71.12 | 2.48 | 4.61 | 7.81 | n/a | apache-2.0 |
| — | OpenMOSS-Team/MOSS-TTS | 3/4 | 6.74 | 18.23 | 3.80 | 6.12 | 10.29 | n/a | apache 2.0 |
| — | Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice | 3/4 | 7.57 | 12.93 | 2.87 | 6.78 | 13.05 | n/a | apache 2.0 |
| — | kyutai/pocket-tts | 3/4 | 11.79 | 9.41 | 3.17 | 15.97 | 16.21 | n/a | cc-by-4.0 |
| — | ResembleAI/chatterbox (ChatterboxMultilingualTTS) | 3/4 | 12.48 | 1.87 | n/a | 13.62 | 16.00 | 7.82 | mit |

- Hindi, fixed voice (18 models), kept here as a cross-reference for the Indic workstream — [Open TTS Leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard):

| # | Model | Avg error rate % | RTFx | Licence (as listed) |
|---|---|---|---|---|
| 1 | gradium/phonon-40m-hi | 4.05 | 2.96 | CC-BY-NC-4.0 |
| 2 | RL10x/tiny-voca-hindi | 4.33 | 38.88 | cc-by-4.0 |
| 3 | hexgrad/Kokoro-82M | 5.08 | 100.31 | apache 2.0 |
| 4 | sahilmahendrakar/Paradee-8M-v1.3 | 5.08 | 74.75 | apache-2.0 |
| 5 | sulabhkatiyar/indic-tiny-tts-hindi | 5.46 | 137.50 | cc-by-4.0 |
| 6 | k2-fsa/OmniVoice | 5.77 | 35.34 | cc-by-nc |
| 7 | fishaudio/drama-3 | 5.96 | 24.43 | custom |
| 8 | bgub/pokka | 5.96 | 61.65 | apache-2.0 |
| 9 | openbmb/VoxCPM2 | 5.97 | 1.84 | apache 2.0 |
| 10 | maya-research/maya2-native | 6.06 | 98.41 | apache-2.0 |
| 11 | Supertone/supertonic-3 | 6.15 | 63.36 | Open RAIL-M |
| 12 | bosonai/higgs-tts-3-4b | 6.37 | 69.97 | custom |
| 13 | bgub/pokka (Mini) | 6.64 | 136.19 | apache-2.0 |
| 14 | nvidia/magpie_tts_multilingual_357m | 7.34 | 12.31 | custom |
| 15 | facebook/seamless-m4t-v2-large | 9.63 | 170.63 | cc-by-nc-4.0 |
| 16 | ResembleAI/chatterbox (ChatterboxMultilingualTTS) | 10.15 | 1.92 | mit |
| 17 | Edge0/Audio8-TTS-Realistic-0.6b | 10.94 | 10.48 | apache-2.0 |
| 18 | mistralai/Voxtral-4B-TTS-2603 | 15.94 | 42.22 | cc-by-nc-4.0 |

#### VoiceHub Arena: Seed-TTS-eval English with Whisper large-v3 (33 models, one A100)

- This is the only independent table found that includes Orpheus, Sesame CSM, F5-TTS, XTTS-v2, Zonos v0.1 and Dia side by side. RTF values are unoptimised reference implementations at batch 1, so they are a lower bound on speed, not a serving benchmark. Dia and Llasa are flagged "under review" by the maintainer in this file (Dia produced 183 empty transcripts) — [VoiceHub leaderboard file](https://huggingface.co/spaces/VoiceHub/voicehub-arena/blob/main/data/leaderboard.csv); method in [VoiceHub Arena](https://huggingface.co/spaces/VoiceHub/voicehub-arena):

| # | Model | Checkpoint | WER % | CER % | RTF (lower = faster) | Whole-utterance latency p50 / p95 s | Peak VRAM MiB | Scored clips | Empty transcripts | Review flag |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Kokoro | hexgrad/Kokoro-82M | 0.96 | 0.24 | 0.019 | 0.09 / 0.10 | 478 | 1088 | 0 | — |
| 2 | Supertonic | Supertone/supertonic-3 | 0.98 | 0.27 | 0.064 | 0.28 / 0.30 | 419 | 1088 | 0 | — |
| 3 | OmniVoice | k2-fsa/OmniVoice | 0.99 | 0.26 | 0.329 | 1.33 / 1.54 | 3229 | 1088 | 0 | — |
| 4 | SpeechT5 | microsoft/speecht5_tts | 1.01 | 0.29 | 0.162 | 0.60 / 0.92 | 726 | 1088 | 0 | — |
| 5 | F5TTS | F5TTS_v1_Base | 1.06 | 0.32 | 0.782 | 2.75 / 2.97 | 1516 | 1088 | 0 | — |
| 6 | StyleTTS2 | artifacts/styletts2/epochs_2nd_00020.pth | 1.09 | 0.30 | 0.042 | 0.20 / 0.25 | 1068 | 1088 | 0 | — |
| 7 | EchoTTS | jordand/echo-tts-base | 1.12 | 0.35 | 0.572 | 2.46 / 2.52 | 9363 | 1088 | 0 | — |
| 8 | FishTTS | fishaudio/s2-pro | 1.15 | 0.32 | 3.743 | 14.98 / 21.90 | 14653 | 1088 | 0 | — |
| 9 | XTTS | artifacts/xtts2 | 1.17 | 0.39 | 0.377 | 1.38 / 2.17 | 2045 | 1088 | 0 | — |
| 10 | Zonos2 | Zyphra/ZONOS2 | 1.18 | 0.42 | 6.228 | 21.82 / 32.14 | 15766 | 1088 | 0 | — |
| 11 | Chatterbox | ResembleAI/chatterbox | 1.23 | 0.35 | 0.822 | 2.60 / 3.60 | 3244 | 1088 | 0 | — |
| 12 | MossTTS | OpenMOSS-Team/MOSS-TTS-v1.5 | 1.23 | 0.43 | 1.390 | 7.41 / 10.19 | 25009 | 1088 | 0 | — |
| 13 | OuteTTS | OuteAI/Llama-OuteTTS-1.0-1B | 1.24 | 0.44 | 3.165 | 14.94 / 20.17 | 4374 | 1088 | 0 | — |
| 14 | VibeVoice | microsoft/VibeVoice-Realtime-0.5B | 1.31 | 0.42 | 0.621 | 2.79 / 4.09 | 2034 | 1088 | 0 | — |
| 15 | Qwen3TTS | Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice | 1.38 | 0.44 | 1.770 | 8.60 / 13.72 | 4351 | 1088 | 0 | — |
| 16 | NeuTTS | neuphonic/neutts-2e | 1.47 | 0.62 | 1.704 | 6.95 / 9.85 | 3476 | 1088 | 0 | — |
| 17 | CosyVoice 3 · 0.5B · 2512 | artifacts/cosyvoice3 | 1.74 | 0.62 | 0.703 | 2.64 / 3.80 | 3430 | 1088 | 0 | — |
| 18 | HiggsTTS | bosonai/higgs-tts-2-3b-base | 1.74 | 0.67 | 1.172 | 4.58 / 7.19 | 11947 | 1088 | 0 | — |
| 19 | InflectTTS | owensong/Inflect-Micro-v2 | 1.76 | 0.59 | 0.014 | 0.06 / 0.07 | 174 | 1088 | 0 | — |
| 20 | OrpheusTTS | canopylabs/orpheus-3b-0.1-ft | 2.00 | 0.77 | 2.583 | 11.74 / 17.75 | 6410 | 1088 | 0 | — |
| 21 | Zonos | Zyphra/Zonos-v0.1-transformer | 2.30 | 0.96 | 1.768 | 6.97 / 10.23 | 4145 | 1088 | 0 | — |
| 22 | GPTSoVITS | lj1995/GPT-SoVITS | 2.64 | 0.87 | 0.322 | 1.07 / 1.70 | 764 | 1088 | 0 | — |
| 23 | MeloTTS | EN | 2.64 | 1.07 | 0.020 | 0.10 / 0.12 | 507 | 1088 | 0 | — |
| 24 | ParlerTTS | parler-tts/parler-tts-mini-v1 | 2.65 | 1.45 | 1.877 | 6.56 / 11.28 | 4507 | 1088 | 0 | — |
| 25 | CSM | sesame/csm-1b | 2.67 | 1.49 | 2.253 | 8.78 / 15.13 | 4331 | 1088 | 0 | — |
| 26 | VoxCPM | openbmb/VoxCPM2 | 3.35 | 2.60 | 0.874 | 3.08 / 4.48 | 5568 | 1088 | 0 | — |
| 27 | OpenVoice | myshell-ai/OpenVoiceV2 | 3.68 | 1.59 | 0.042 | 0.18 / 0.23 | 753 | 1088 | 0 | — |
| 28 | Vits | facebook/mms-tts-eng | 6.23 | 2.67 | 0.036 | 0.11 / 0.36 | 162 | 1088 | 0 | — |
| 29 | Bark | suno/bark-small | 7.74 | 4.96 | 1.351 | 7.32 / 17.74 | 1867 | 1088 | 0 | — |
| 30 | ConversationTTS | artifacts/conversationtts/model.safetensors | 8.72 | 8.25 | 2.672 | 11.37 / 21.12 | 4321 | 1088 | 0 | — |
| 31 | Vui | vui-abraham-100m.pt | 12.15 | 8.40 | 0.412 | 2.00 / 2.93 | 3021 | 1088 | 0 | — |
| 32 | Dia | nari-labs/Dia-1.6B-0626 | 67.35 | 59.28 | 3.189 | 35.85 / 95.23 | 9101 | 1088 | 183 | under review: High WER remains under review. Three native/Transformers generation comparisons and independent DAC decodi |
| 33 | Llasa | HKUSTAudio/Llasa-1B-Multilingual | 73.99 | 51.43 | 0.867 | 5.18 / 8.87 | 5498 | 1088 | 16 | under review: High WER remains under review. Official top_k=50 differs from native default; setting it alone did not res |

- The maintainer later re-ran Dia and Llasa through their official reference code ("Full reference experiments — 16 September 2026", 1,088 texts each). Corpus WER / CER: Llasa-3B 0.94% / 0.26%; Llasa-1B 1.16% / 0.42%; Dia2-2B 2.17% / 0.95%; Dia2-1B 2.75% / 1.42%; Dia 1.6B (reference) 4.97% / 4.32%; Llasa-8B 5.18% / 4.29% with 57 of 1,088 clips producing no audio. These replace the 67% and 74% rows above as the better estimate for those models — [VoiceHub repository README](https://github.com/kadirnar/voicehub-arena)
- VoiceHub's second, "native method" campaign runs each model through its authors' library in each of its generation modes (preset voice, automatic voice, voice cloning, voice design) and adds DNSMOS, UTMOS22 and WavLM speaker similarity to the Whisper-large-v3 WER. The maintainer paused it on 16 September 2026 with 43 configurations complete on all 1,088 texts; Orpheus, Sesame CSM, Fish S2 Pro and MOSS-TTS are not among them. Speaker similarity is "WavLM-large + fine-tuned ECAPA-TDNN speaker verification cosine SIM-o" (checkpoint `wavlm_large_finetune.pth`), the same scorer family the Hugging Face leaderboard names (`wavlm_large_finetune_seed_tts_eval`). The file labels the timing scope of every row `parallel_throughput`, so its RTF and latency columns are indicative only — [VoiceHub native-method file](https://huggingface.co/spaces/VoiceHub/voicehub-arena/blob/main/data/native-comparison.csv); scorer provenance in [VoiceHub quality-controls file](https://huggingface.co/spaces/VoiceHub/voicehub-arena/blob/main/data/native-quality-controls.json):

| Model repository | Generation method | Streaming | Device | Evaluated / failures | WER % | CER % | RTF | Latency p50 s | TTFA p50 s | Peak VRAM MiB | DNSMOS overall | UTMOS22 | WavLM SIM |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| k2-fsa/OmniVoice | auto_voice | no | cuda | 1088 / 0 | 0.89 | 0.23 | 0.254 | 0.87 | n/a | 2062 | 3.29 | 4.40 | n/a |
| supertone-oss-archive/supertonic-3 | preset_voice | no | cpu | 1088 / 0 | 0.94 | 0.24 | 1.527 | 6.36 | n/a | 0 | 3.43 | 4.42 | n/a |
| hexgrad/Kokoro-82M | preset_voice | no | cuda | 1088 / 0 | 0.95 | 0.24 | 0.042 | 0.20 | n/a | 480 | 3.43 | 4.50 | n/a |
| jordand/echo-tts-base | continuation | no | cuda | 1088 / 0 | 1.00 | 0.27 | 0.772 | 3.31 | n/a | 9298 | 3.28 | 4.12 | 0.707 |
| microsoft/speecht5_tts | speaker_embedding | no | cuda | 1088 / 0 | 1.02 | 0.30 | 0.357 | 1.11 | n/a | 741 | 3.36 | 4.28 | n/a |
| k2-fsa/OmniVoice | voice_design | no | cuda | 1088 / 0 | 1.06 | 0.32 | 0.245 | 0.86 | n/a | 2062 | 3.30 | 4.36 | n/a |
| Qwen/Qwen3-TTS-12Hz-1.7B-Base | voice_clone | no | cuda | 1088 / 0 | 1.06 | 0.34 | 1.314 | 5.42 | n/a | 4375 | 3.24 | 4.18 | 0.715 |
| k2-fsa/OmniVoice | voice_clone | no | cuda | 1088 / 0 | 1.07 | 0.28 | 0.223 | 0.90 | n/a | 2207 | 3.19 | 3.91 | 0.739 |
| openbmb/VoxCPM2 | voice_design | no | cuda | 1088 / 0 | 1.07 | 0.36 | 0.839 | 3.64 | n/a | 5586 | 3.32 | 4.20 | n/a |
| yl4579/StyleTTS2-LibriTTS | long_form_clone | no | cuda | 1088 / 0 | 1.09 | 0.34 | 0.025 | 0.11 | n/a | 1284 | 3.31 | 4.27 | 0.355 |
| yl4579/StyleTTS2-LibriTTS | voice_clone | no | cuda | 1088 / 0 | 1.11 | 0.35 | 0.024 | 0.11 | n/a | 1287 | 3.31 | 4.27 | 0.356 |
| yl4579/StyleTTS2-LibriTTS | style_transfer | no | cuda | 1088 / 0 | 1.11 | 0.35 | 0.026 | 0.12 | n/a | 1289 | 3.31 | 4.27 | 0.356 |
| coqui/XTTS-v2 | preset_voice | no | cuda | 1088 / 0 | 1.14 | 0.36 | 0.343 | 1.28 | n/a | 1992 | 3.28 | 4.31 | n/a |
| openbmb/VoxCPM2 | voice_clone | no | cuda | 1088 / 0 | 1.15 | 0.33 | 0.513 | 1.86 | n/a | 5784 | 3.11 | 3.86 | 0.681 |
| openbmb/VoxCPM2 | ultimate_clone | no | cuda | 1088 / 0 | 1.15 | 0.31 | 0.850 | 3.68 | n/a | 5783 | 3.15 | 3.83 | 0.751 |
| jordand/echo-tts-base | auto_voice | no | cuda | 1088 / 0 | 1.16 | 0.36 | 0.878 | 3.83 | n/a | 9360 | 3.16 | 4.28 | n/a |
| jordand/echo-tts-base | voice_clone | no | cuda | 1088 / 0 | 1.18 | 0.33 | 0.785 | 3.43 | n/a | 9362 | 3.26 | 3.88 | 0.716 |
| ResembleAI/chatterbox | voice_clone | no | cuda | 1088 / 0 | 1.22 | 0.38 | 0.776 | 2.77 | n/a | 3252 | 3.18 | 4.06 | 0.595 |
| ResembleAI/chatterbox | auto_voice | no | cuda | 1088 / 0 | 1.25 | 0.36 | 0.638 | 2.02 | n/a | 3234 | 3.23 | 4.39 | n/a |
| openbmb/VoxCPM2 | continuation | no | cuda | 1088 / 0 | 1.26 | 0.39 | 0.850 | 3.67 | n/a | 5784 | 3.14 | 3.81 | 0.727 |
| SWivid/F5-TTS | voice_clone | no | cuda | 1088 / 0 | 1.26 | 0.39 | 0.606 | 1.41 | n/a | 781 | 3.08 | 3.70 | 0.669 |
| OuteAI/Llama-OuteTTS-1.0-1B | preset_voice | no | cuda | 1088 / 0 | 1.31 | 0.47 | 3.545 | 16.56 | n/a | 3254 | 3.44 | 4.37 | n/a |
| microsoft/VibeVoice-Realtime-0.5B | preset_voice | yes | cuda | 1088 / 0 | 1.35 | 0.45 | 0.629 | 1.86 | 0.089 | 2912 | 3.34 | 4.45 | n/a |
| Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice | custom_voice | no | cuda | 1088 / 0 | 1.45 | 0.49 | 1.397 | 6.76 | n/a | 4251 | 3.17 | 4.32 | n/a |
| owensong/Inflect-Micro-v2 | default | no | cuda | 1088 / 0 | 1.74 | 0.58 | 0.038 | 0.10 | n/a | 148 | 3.41 | 4.41 | n/a |
| Qwen/Qwen3-TTS-12Hz-1.7B-VoiceDesign | voice_design | no | cuda | 1088 / 0 | 1.98 | 1.06 | 1.395 | 5.73 | n/a | 4326 | 3.24 | 4.34 | n/a |
| Zyphra/Zonos-v0.1-transformer | auto_voice | no | cuda | 1088 / 0 | 2.08 | 0.85 | 2.078 | 8.19 | n/a | 3948 | 3.41 | 4.22 | n/a |
| openbmb/VoxCPM2 | auto_voice | no | cuda | 1088 / 0 | 2.57 | 1.81 | 0.849 | 3.25 | n/a | 5515 | 3.16 | 3.97 | n/a |
| myshell-ai/MeloTTS-English | preset_voice | no | cuda | 1088 / 0 | 2.68 | 1.09 | 0.060 | 0.20 | n/a | 895 | 3.38 | 3.94 | n/a |
| neuphonic/neutts-2e | preset_emotion | no | cuda | 1088 / 0 | 2.72 | 1.79 | 1.233 | 5.19 | n/a | 3665 | 3.41 | 4.48 | n/a |
| parler-tts/parler-tts-mini-v1 | voice_design | no | cuda | 1088 / 0 | 2.74 | 1.47 | 1.489 | 5.45 | n/a | 4303 | 3.23 | 4.24 | n/a |
| coqui/XTTS-v2 | voice_clone | no | cuda | 1088 / 0 | 3.42 | 2.14 | 0.568 | 2.55 | n/a | 2053 | 3.17 | 3.68 | 0.480 |
| suno/bark | voice_prompt | no | cuda | 1088 / 0 | 3.66 | 1.98 | 1.492 | 9.26 | n/a | 1895 | 3.23 | 3.54 | n/a |
| HKUSTAudio/Llasa-1B | voice_clone | no | cuda | 1088 / 7 | 4.41 | 2.64 | 1.114 | 4.89 | n/a | 8658 | 3.20 | 4.07 | 0.575 |
| Zyphra/Zonos-v0.1-transformer | voice_clone | no | cuda | 1088 / 0 | 4.61 | 2.48 | 2.099 | 8.26 | n/a | 4328 | 3.25 | 3.68 | 0.644 |
| OuteAI/Llama-OuteTTS-1.0-1B | voice_clone | no | cuda | 1088 / 0 | 5.47 | 2.92 | 5.053 | 20.77 | n/a | 7669 | 3.23 | 3.61 | 0.456 |
| facebook/mms-tts-eng | default | no | cuda | 1088 / 0 | 6.58 | 2.73 | 0.036 | 0.12 | n/a | 270 | 3.38 | 4.16 | n/a |
| suno/bark | auto_voice | no | cuda | 1088 / 0 | 6.85 | 3.94 | 1.465 | 7.86 | n/a | 1891 | 2.88 | 3.05 | n/a |
| nari-labs/Dia-1.6B-0626 | voice_clone | no | cuda | 1088 / 0 | 9.43 | 7.74 | 1.839 | 10.81 | n/a | 8933 | 2.96 | 3.40 | 0.555 |
| fluxions/vui | default | no | cuda | 1088 / 0 | 27.30 | 22.11 | 1.066 | 4.36 | n/a | 4251 | 3.21 | 3.64 | n/a |
| HKUSTAudio/Llasa-3B | auto_voice | no | cuda | 1088 / 0 | 62.49 | 46.97 | 1.889 | 14.98 | n/a | 16675 | 2.48 | 1.62 | n/a |
| nari-labs/Dia-1.6B-0626 | auto_voice | no | cuda | 1088 / 0 | 65.39 | 54.35 | 1.841 | 52.37 | n/a | 9090 | 2.30 | 2.63 | n/a |
| HKUSTAudio/Llasa-1B | auto_voice | no | cuda | 1088 / 0 | 68.96 | 57.06 | 1.142 | 11.43 | n/a | 8541 | 2.35 | 1.88 | n/a |

- The same README records a correction for CosyVoice 3 (Fun-CosyVoice3-0.5B-2512): an archived 13.82% WER came from a vocoder implementation defect and was replaced by the verified full run at 1.74% WER, 0.62% CER — [VoiceHub repository README](https://github.com/kadirnar/voicehub-arena)

#### Seed-TTS-eval as reported by vendors

- Voice-cloning cohort, on the Gepard 1.0 model card and in section 6.3 of the technical report (vendor-run, 1,088 paired prompts, all seven models synthesised by the vendor with reference audio). Gepard has the best NISQA and the worst speaker similarity of the seven, and the second-worst WER. The Gepard 1.1 card says this "is the 1.0 row: 1.1 was not re-run on Seed-TTS-eval" — [Gepard 1.0 model card](https://huggingface.co/nineninesix/gepard-1.0); [Gepard technical report](https://arxiv.org/abs/2609.04222); [Gepard 1.1 model card](https://huggingface.co/nineninesix/gepard-1.1):

| Model | WER | SIM | UTMOS | NISQA MOS | NISQA noisiness | NISQA coloration | NISQA discontinuity |
|---|---|---|---|---|---|---|---|
| VoxCPM2 | 0.015 | 0.867 | 2.42 | 3.97 | 3.86 | 3.96 | 4.30 |
| Fish-S2 | 0.016 | 0.789 | 2.80 | 4.18 | 3.87 | 4.14 | 4.44 |
| OmniVoice | 0.016 | 0.848 | 2.63 | 4.17 | 4.14 | 4.13 | 4.44 |
| Qwen3-TTS | 0.017 | 0.833 | 2.87 | 4.18 | 3.89 | 4.14 | 4.43 |
| Echo-TTS | 0.022 | 0.824 | 2.60 | 4.08 | 3.78 | 4.07 | 4.36 |
| **Gepard 1.0** | **0.036** | **0.585** | **2.64** | **4.25** | **4.16** | **4.16** | **4.51** |
| Chatterbox | 0.063 | 0.796 | 2.70 | 4.19 | 4.12 | 4.12 | 4.46 |

- Non-cloning comparison against commercial and large systems, Appendix C of the technical report (vendor-run, same 1,088 prompts and scoring stack, `seed_tts_eval_en` mode, so no SIM). The report does not say which ElevenLabs, Cartesia or Grok model versions were called. It prints NISQA values above 5 although it describes the scale as 1–5; they are copied as printed — [Gepard technical report](https://arxiv.org/abs/2609.04222):

| Model | WER | UTMOS | NISQA MOS | NISQA noisiness | NISQA coloration | NISQA discontinuity |
|---|---|---|---|---|---|---|
| ElevenLabs (version not stated) | 0.014 | 2.95 | 4.78 | 4.27 | 4.40 | 4.61 |
| Grok-TTS | 0.015 | 3.20 | 5.10 | 4.65 | 4.63 | 4.85 |
| Cartesia (version not stated) | 0.015 | 3.39 | 4.82 | 4.47 | 4.56 | 4.75 |
| Kokoro (open weights) | 0.017 | 3.18 | 5.05 | 4.64 | 4.59 | 4.77 |
| **Gepard** | **0.036** | **2.64** | **4.25** | **4.16** | **4.16** | **4.51** |
| VibeVoice (open weights) | 0.109 | 2.93 | 4.17 | 3.69 | 4.08 | 4.30 |

- The vendor's own reading of these tables: "We do not claim parity with these systems"; on Seed-TTS-eval "the model lies in the middle range"; Gepard "does not target SOTA intelligibility"; and the commercial systems show "zero hard failures" — [Gepard technical report](https://arxiv.org/abs/2609.04222)
- The report calls the released model "v0.0.1" and lists as limitations: the low speaker similarity ("the most critical limitation", keeping "Voice Cloning mode in a Proof of Concept status"), missing ablations, and "Residual Instability on Ultra-Short Phrases" — [Gepard technical report](https://arxiv.org/abs/2609.04222)

- Seed-TTS-eval as compiled in the VoxCPM2 technical report (Table 3; most rows are each model's own published numbers). WER or CER in %, SIM ×100 — [VoxCPM2 report](https://arxiv.org/html/2606.06928):

| Model (size) | Open? | test-EN WER / SIM | test-ZH CER / SIM | ZH-hard CER / SIM |
|---|---|---|---|---|
| Seed-TTS | closed | 2.25 / 76.2 | 1.12 / 79.6 | 7.59 / 77.6 |
| MiniMax-Speech | closed | 1.65 / 69.2 | 0.83 / 78.3 | n/a |
| CosyVoice 3.5 | closed | 1.57 / 73.8 | 0.87 / 79.7 | 5.71 / 78.6 |
| CosyVoice 3-1.5B | closed | 2.22 / 72.0 | 1.12 / 78.1 | 5.83 / 75.8 |
| MegaTTS3 | closed | 2.79 / 77.1 | 1.52 / 79.0 | n/a |
| DiTAR | closed | 1.69 / 73.5 | 1.02 / 75.3 | n/a |
| Fish Audio S2 (4B) | open | 0.99 / n/a | 0.54 / n/a | 5.99 / n/a |
| Qwen3-TTS (1.7B) | open | 1.23 / 71.7 | 1.22 / 77.0 | 6.76 / 74.8 |
| Qwen3-Omni | open | 1.39 / n/a | 1.07 / n/a | n/a |
| LongCat-Audio-DiT (3.5B) | open | 1.50 / 78.6 | 1.09 / 81.8 | 6.04 / 79.7 |
| OmniVoice (0.8B) | open | 1.60 / 74.1 | 0.84 / 77.7 | n/a |
| ZipVoice (0.1B) | open | 1.64 / 66.8 | 1.40 / 75.1 | n/a |
| VoxCPM2 (2B) | open | 1.84 / 75.3 | 0.97 / 79.5 | 8.13 / 75.3 |
| VoxCPM (0.6B) | open | 1.85 / 72.9 | 0.93 / 77.2 | 8.87 / 73.0 |
| MOSS-TTS (8B) | open | 1.85 / 73.4 | 1.20 / 78.8 | n/a |
| OpenAudio-s1-mini | open | 1.94 / 55.0 | 1.18 / 68.5 | 23.37 / 64.3 |
| FireRedTTS-2 | open | 1.95 / 66.5 | 1.14 / 73.6 | n/a |
| F5-TTS (0.3B) | open | 2.00 / 67.0 | 1.53 / 76.0 | 8.67 / 71.3 |
| CosyVoice 3 (0.5B) | open | 2.02 / 71.8 | 1.16 / 78.0 | 6.08 / 75.8 |
| VoxCPM1.5 | open | 2.12 / 71.4 | 1.18 / 77.0 | 7.74 / 73.1 |
| IndexTTS2 (1.5B) | open | 2.23 / 70.6 | 1.03 / 76.5 | 7.12 / 75.5 |
| HiggsAudio-v2 (3B) | open | 2.44 / 67.7 | 1.50 / 74.0 | 55.07 / 65.6 |
| MaskGCT | open | 2.62 / 71.7 | 2.27 / 77.4 | n/a |
| Qwen2.5-Omni | open | 2.72 / 63.2 | 1.70 / 75.2 | 7.97 / 74.7 |
| VibeVoice (1.5B) | open | 3.04 / 68.9 | 1.16 / 74.4 | n/a |
| CosyVoice 2 (0.5B) | open | 3.09 / 65.9 | 1.38 / 75.7 | 6.83 / 72.4 |
| Spark-TTS | open | 3.14 / 57.3 | 1.54 / 66.0 | n/a |
| FireRedTTS | open | 3.82 / 46.0 | 1.51 / 63.5 | 17.45 / 62.1 |
| CosyVoice | open | 4.29 / 60.9 | 3.63 / 72.3 | 11.75 / 70.9 |

- Seed-TTS-eval in the Qwen3-TTS technical report (Table 5), WER test-zh / test-en: Qwen3-TTS-12Hz-1.7B-Base 0.77 / 1.24; 12Hz-0.6B-Base 0.92 / 1.32; 25Hz-1.7B-Base 1.10 / 1.49; 25Hz-0.6B-Base 1.18 / 1.64; CosyVoice 3 0.71 / 1.45; MiniMax-Speech 0.83 / 1.65; F5-TTS 1.56 / 1.83; KALL-E 0.96 / 1.94; FireRedTTS 2 1.14 / 1.95; Spark TTS 1.20 / 1.98; E2 TTS 1.97 / 2.19; Seed-TTS 1.12 / 2.25; MaskGCT 2.27 / 2.62; Llasa-8B 1.59 / 2.97 — [Qwen3-TTS report](https://arxiv.org/html/2601.15621)
- Multilingual cloning test set from MiniMax (vendor tables). Qwen3-TTS report Table 6, WER % / SIM for Qwen3-TTS-12Hz-1.7B-Base, then MiniMax, then ElevenLabs (model version not stated): English 0.934 / 0.775, 2.164 / 0.756, 2.339 / 0.613; Spanish 1.126 / 0.814, 1.029 / 0.762, 1.084 / 0.615; Portuguese 1.526 / 0.817, 1.877 / 0.805, 1.331 / 0.711; German 1.235 / 0.775, 1.906 / 0.733, 0.572 / 0.614; French 2.858 / 0.714, 4.099 / 0.628, 5.216 / 0.535; Chinese 0.928 / 0.799, 2.252 / 0.780, 16.026 / 0.677; Japanese 3.823 / 0.788, 3.519 / 0.776, 10.646 / 0.738; Korean 1.755 / 0.799, 1.747 / 0.776, 1.865 / 0.700; Italian 0.948 / 0.817, 1.543 / 0.699, 1.743 / 0.579; Russian 3.212 / 0.792, 4.281 / 0.761, 3.878 / 0.676 — [Qwen3-TTS report](https://arxiv.org/html/2601.15621)
- The same test set in the VoxCPM2 report (24 languages; the rows for Gepard's languages plus French, German and Hindi), WER % for MiniMax / ElevenLabs / Qwen3-TTS / Fish S2 / VoxCPM2: Dutch 1.14 / 0.80 / n/a / 0.99 / 0.91; English 2.16 / 2.34 / 0.93 / 1.62 / 2.29; Spanish 1.03 / 1.08 / 1.13 / 0.91 / 1.44; Portuguese 1.88 / 1.33 / 1.53 / 1.14 / 1.94; French 4.10 / 5.22 / 2.86 / 3.05 / 4.53; German 1.91 / 0.57 / 1.24 / 0.55 / 0.68; Hindi 6.96 / 5.83 / n/a / 14.64 / 19.70. SIM ×100 in the same order: Dutch 73.8 / 68.0 / n/a / 73.0 / 80.8; English 75.6 / 61.3 / 77.5 / 79.7 / 85.4; Spanish 76.2 / 61.5 / 81.4 / 77.6 / 83.1; Portuguese 80.5 / 71.1 / 81.7 / 78.1 / 83.7; French 62.8 / 53.5 / 62.8 / 69.8 / 73.5; German 73.3 / 61.4 / 77.5 / 76.7 / 80.3; Hindi 81.8 / 73.0 / n/a / 82.1 / 85.6 — [VoxCPM2 report](https://arxiv.org/html/2606.06928)
- CV3-Eval in the VoxCPM2 report (Table 5), error rate % for zh, en, hard-zh, hard-en, ja, ko, de, es, fr, it, ru: Fish Audio S2 2.65, 2.43, 9.10, 4.40, 3.96, 2.76, 2.22, 2.00, 6.26, 2.04, 2.78; VoxCPM2 3.65, 5.00, 8.55, 8.48, 5.96, 5.69, 4.77, 3.80, 9.85, 4.25, 5.21; CosyVoice 3-1.5B (closed) 3.91, 4.99, 9.77, 10.55, 7.57, 5.69, 6.43, 4.47, 11.80, 10.50, 6.64; CosyVoice 2 4.08, 6.32, 12.58, 11.96, 9.13, 19.70 (remaining languages not reported) — [VoxCPM2 report](https://arxiv.org/html/2606.06928)

#### The same model on Seed-TTS-eval English under four harnesses (WER %)

- Collected from the tables above. The spread shows that scorer, text normaliser and voice mode move WER more than the model does — [Open TTS Leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard); [VoiceHub leaderboard file](https://huggingface.co/spaces/VoiceHub/voicehub-arena/blob/main/data/leaderboard.csv); [Gepard 1.0 model card](https://huggingface.co/nineninesix/gepard-1.0); [VoxCPM2 report](https://arxiv.org/html/2606.06928); [Qwen3-TTS report](https://arxiv.org/html/2601.15621):

| Model | Open TTS Leaderboard, fixed voice (Qwen3-ASR) | Open TTS Leaderboard, cloning (Qwen3-ASR) | VoiceHub (Whisper large-v3) | Gepard model card (vendor-run) | Model's own paper |
|---|---|---|---|---|---|
| Chatterbox | 1.00 | 1.07 | 1.23 | 6.3 | n/a |
| VoxCPM2 | 2.95 | 0.97 | 3.35 | 1.5 | 1.84 |
| Qwen3-TTS 1.7B | 0.94 | 0.77 | 1.38 | 1.7 | 1.24 |
| Fish S2 / S2 Pro | n/a | n/a | 1.15 | 1.6 | 0.99 |
| OmniVoice | 0.75 | 0.98 | 0.99 | 1.6 | 1.60 |
| Kokoro-82M | 0.76 | no cloning | 0.96 | n/a | n/a |
| Gepard 1.0 | not listed | not listed | not listed | 3.6 | n/a |

#### LibriSpeech-PC test-clean, zero-shot (F5-TTS paper, Table 1)

- WER % / SIM-o / RTF on an RTX 3090: ground truth 2.23 / 0.69; vocoder resynthesis 2.32 / 0.66; F5-TTS (32 steps) 2.42 / 0.66 / 0.31; F5-TTS (16 steps) 2.53 / 0.66 / 0.15; FireRedTTS 2.69 / 0.47 / 0.84; E2 TTS (32 steps) 2.95 / 0.69 / 0.68; CosyVoice 3.59 / 0.66 / 0.92 — [F5-TTS paper](https://arxiv.org/html/2410.06885v3)

#### EmergentTTS-Eval (expressive and linguistically hard text; vendor-run by Boson AI)

- Full leaderboard from the repository README: overall WER and win-rate against the gpt-4o-mini-tts (Alloy) baseline with Gemini 2.5 Pro as judge, then win-rate per scenario. "Complex pronunciation" (URLs, formulas and similar) is the scenario closest to an agent reading identifiers. The "Type" column is this file's classification of each entry as downloadable weights or a hosted API. The README says the leaderboard was re-judged with the non-preview Gemini 2.5 Pro after the first judge model was retired, and that the two leaderboards have a Spearman correlation of 0.98 — [EmergentTTS-Eval](https://github.com/boson-ai/EmergentTTS-Eval-public):

| Model (⭐ = strongly prompted) | Voice | Type | Overall WER % | Overall win-rate | Emotions win-rate | Paralinguistics win-rate | Foreign words win-rate | Complex pronunciation WER % | Complex pronunciation win-rate | Questions win-rate | Syntactic complexity win-rate |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Gemini-2.5-Flash-Preview-TTS ⭐ | Zephyr | API | 10.39 | 75.57% | 97.32% | 91.25% | 65.56% | 33.57 | 55.73% | 74.82% | 67.14% |
| Gemini-2.5-Flash-Preview-TTS | Zephyr | API | 10.32 | 75.39% | 95.00% | 89.10% | 63.03% | 31.90 | 60.33% | 74.82% | 68.03% |
| gpt-4o-audio-preview ⭐ | Ballad | API | 11.87 | 72.67% | 96.96% | 89.46% | 70.00% | 35.32 | 45.30% | 62.50% | 68.39% |
| Gemini-2.5-Pro-Preview-TTS ⭐ | Zephyr | API | 11.79 | 72.15% | 92.14% | 84.28% | 63.44% | 34.75 | 66.45% | 65.71% | 60.00% |
| gpt-4o-audio-preview ⭐ | Alloy | API | 12.00 | 62.97% | 67.14% | 77.32% | 71.60% | 36.92 | 51.83% | 49.64% | 58.92% |
| gpt-4o-mini-audio-preview ⭐ | Alloy | API | 13.09 | 61.03% | 74.10% | 68.03% | 73.39% | 37.14 | 31.02% | 55.53% | 60.35% |
| gpt-4o-mini-tts ⭐ | Alloy | API | 10.76 | 60.24% | 67.32% | 63.39% | 63.03% | 31.57 | 50.20% | 54.28% | 61.96% |
| gpt-4o-audio-preview | Alloy | API | 12.38 | 58.14% | 56.78% | 71.60% | 68.75% | 35.89 | 44.48% | 48.75% | 56.78% |
| gpt-4o-mini-audio-preview | Alloy | API | 10.92 | 52.18% | 62.90% | 52.14% | 64.82% | 32.27 | 35.30% | 45.71% | 50.17% |
| BASELINE: gpt-4o-mini-tts | Alloy | API | 10.61 | 50% | – | – | – | 29.90 | – | – | – |
| HumeAI ⭐ | – | API | 12.85 | 46.77% | 71.78% | 42.14% | 41.25% | 37.14 | 33.06% | 42.14% | 48.57% |
| Higgs Audio V2 | Belinda | open weights | 19.45 | 38.90% | 69.28% | 45.53% | 21.42% | 63.06 | 6.12% | 45.35% | 41.60% |
| minimax/speech-02-hd | English_expressive_narrator | API | 10.07 | 36.77% | 41.60% | 33.57% | 31.96% | 28.77 | 12.85% | 52.14% | 45.53% |
| 11Labs eleven multilingual v2 | Brian | API | 11.19 | 33.64% | 35.35% | 52.14% | 36.60% | 31.44 | 14.69% | 28.21% | 32.50% |
| Orpheus TTS | Tara | open weights | 17.71 | 29.44% | 39.06% | 48.57% | 14.64% | 41.04 | 11.63% | 31.07% | 29.46% |
| Qwen 2.5 Omni ⭐ | Chelsie | open weights | 23.03 | 28.99% | 46.60% | 21.25% | 14.46% | 49.51 | 6.12% | 48.92% | 33.75% |
| Qwen 2.5 Omni | Chelsie | open weights | 26.58 | 25.98% | 41.07% | 20.89% | 12.50% | 64.07 | 1.63% | 49.10% | 27.67% |
| Kokoro-82M | af_heart | open weights | 13.41 | 25.89% | 18.03% | 5.89% | 13.21% | 30.10 | 28.36% | 43.39% | 46.78% |
| DeepGram Aura-2 | Thalia-en | API | 16.83 | 25.80% | 17.50% | 20.89% | 15.89% | 54.49 | 29.18% | 43.03% | 28.75% |
| ResembleAI Chatterbox | - | open weights | 13.05 | 24.49% | 28.03% | 17.32% | 24.64% | 40.75 | 7.95% | 51.07% | 15.89% |
| KyutAI-TTS | ex03-ex01_happy_001_channel1_334s | open weights | 12.72 | 21.94% | 31.78% | 24.28% | 13.39% | 33.43 | 8.57% | 35.17% | 16.78% |
| F5TTS | basic_ref_en | open weights | 16.47 | 17.11% | 29.64% | 19.82% | 3.21% | 42.41 | 3.87% | 19.46% | 25.00% |
| MiniCPM-o | – | open weights | 31.40 | 17.02% | 22.85% | 21.60% | 5.89% | 82.15 | 1.42% | 22.14% | 26.25% |
| Tortoise-TTS | random | open weights | 28.62 | 16.36% | 20.96% | 14.64% | 11.07% | 51.87 | 0.90% | 24.08% | 23.39% |
| Zyphra/Zonos | exampleaudio | open weights | 19.12 | 14.07% | 6.96% | 14.82% | 14.28% | 45.00 | 4.08% | 25.71% | 17.32% |
| Sesame1B | – | open weights | 32.32 | 13.37% | 11.42% | 20.53% | 5.00% | 80.97 | 5.91% | 21.25% | 15.17% |
| Suno Bark | v2/en_speaker_6 | open weights | 20.71 | 9.02% | 2.14% | 12.50% | 8.57% | 55.88 | 7.14% | 10.53% | 13.03% |
| VITS-VCTK | default | open weights | 27.45 | 8.47% | 1.78% | 3.76% | 6.72% | 44.30 | 16.53% | 17.14% | 5.79% |

#### InstructTTSEval (instruction following; English APS / DSD / RP)

- Original paper: Gemini 2.5 Flash TTS 92.3 / 93.8 / 80.1; Gemini 2.5 Pro TTS 87.6 / 86.0 / 67.2; Hume 83.0 / 75.3 / 54.3; gpt-4o-mini-tts 76.4 / 74.3 / 54.8; open models PromptTTS 64.3 / 47.2 / 31.4, Parler-TTS-mini 63.4 / 48.7 / 28.6, Parler-TTS-large 60.0 / 45.9 / 31.2, PromptStyle 57.4 / 46.4 / 30.9, VoxInstruct 54.9 / 57.0 / 39.3 — [InstructTTSEval](https://arxiv.org/html/2506.16381v1)
- Later vendor-reported rows: VoxCPM2 84.2 / 83.2 / 71.4; Qwen3-TTS-12Hz-1.7B-VoiceDesign 82.9 / 82.4 / 68.4; Mimo-Audio-7B-Instruct 80.6 / 77.6 / 59.5; Qwen3-TTS-25Hz-1.7B-CustomVoice 79.0 / 82.8 / 69.3; Qwen3-TTS-12Hz-1.7B-CustomVoice 77.3 / 77.1 / 63.7; MOSS-VoiceGenerator 68.2 / 82.0 / 68.7 — [VoxCPM2 report](https://arxiv.org/html/2606.06928); [Qwen3-TTS report](https://arxiv.org/html/2601.15621)

#### TTSDS2 (English, aggregated; higher is closer to real speech)

- The public data covers only systems released in 2022–2024; a December 2026 tracker describes the leaderboard as last updated in May 2025. None of the 2025–2026 models in this file is included — [TTSDS leaderboard data](https://huggingface.co/datasets/ttsds/leaderboard_data/blob/main/ttsds/en_aggregated_multilingual.csv); update status from [Krisp open-weight voice models tracker](https://voice-ai-newsletter.krisp.ai/p/open-weight-voice-models-tracker):

| # | System | Overall | Speaker | Prosody | Intelligibility | Generic |
|---|---|---|---|---|---|---|
| 1 | Ground Truth B en | 91.63 | 91.11 | 94.82 | 82.69 | 97.91 |
| 2 | maskgct | 90.31 | 87.44 | 94.39 | 82.19 | 97.23 |
| 3 | f5 | 89.55 | 87.69 | 92.14 | 82.31 | 96.09 |
| 4 | e2 | 89.49 | 88.86 | 92.85 | 80.37 | 95.87 |
| 5 | tortoise | 87.76 | 81.92 | 91.77 | 81.58 | 95.79 |
| 6 | gptsovits_2 | 87.22 | 79.81 | 93.91 | 80.83 | 94.34 |
| 7 | pheme | 87.05 | 76.61 | 94.05 | 81.58 | 95.96 |
| 8 | fishspeech_1_5 | 86.82 | 82.98 | 89.79 | 80.54 | 93.96 |
| 9 | vevo | 86.52 | 81.16 | 89.47 | 80.42 | 95.03 |
| 10 | voicecraft_830 | 86.38 | 77.34 | 90.58 | 81.53 | 96.08 |
| 11 | hierspeechpp_1_1 | 86.34 | 78.37 | 91.54 | 81.23 | 94.22 |
| 12 | metavoice | 86.33 | 76.54 | 91.49 | 81.35 | 95.96 |
| 13 | whisperspeech_medium | 86.19 | 76.78 | 92.53 | 79.16 | 96.28 |
| 14 | xtts_2 | 85.21 | 74.69 | 91.27 | 81.11 | 93.77 |
| 15 | styletts2 | 84.68 | 76.49 | 89.09 | 80.94 | 92.19 |
| 16 | speecht5 | 82.58 | 69.85 | 90.46 | 76.67 | 93.33 |
| 17 | openvoice_2 | 82.46 | 77.06 | 86.23 | 73.87 | 92.68 |
| 18 | bark | 82.23 | 74.72 | 81.02 | 79.21 | 93.96 |
| 19 | valle_v2 | 82.11 | 70.13 | 87.73 | 77.65 | 92.92 |
| 20 | naturalspeech2 | 81.23 | 71.05 | 87.10 | 74.90 | 91.89 |
| 21 | parlertts_large_1_0 | 79.51 | 68.45 | 84.37 | 75.68 | 89.56 |

#### Artificial Analysis Pronunciation Robustness (human-judged, 36 models)

- Share of target spans judged correct, overall and by category. "Sequence fidelity" covers things like long digit strings and codes; "text normalisation" covers dates, currency, units and similar. The tester applies no normalisation of its own, so the score includes each model's front end — [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/models); method in [Artificial Analysis methodology](https://artificialanalysis.ai/methodology/text-to-speech):

| Model | AA open flag | Overall pass % | 95% CI | Judged spans | Term pronunciation | Contextual disambiguation | Sequence fidelity | Text normalisation |
|---|---|---|---|---|---|---|---|---|
| Fish Audio S3 Pro | — | 95.8 | 94.4–97.3 | 1873 | 92.9 | 97.1 | 91.1 | 97.4 |
| Fish Audio Drama 3 | open, NOT commercial | 94.6 | 93.3–96.0 | 2157 | 91.8 | 96.5 | 87.1 | 96.6 |
| MOSS-TTS-2.0-Pro-Preview | — | 94.5 | 92.9–96.0 | 1825 | 91.1 | 94.5 | 91.3 | 96.2 |
| Ming-3.0-tts | open, commercial | 93.2 | 91.5–94.9 | 1800 | 88.5 | 91.0 | 90.6 | 96.5 |
| Fish Audio Drama 3 Preview | open, NOT commercial | 93.2 | 91.2–95.1 | 1916 | 95.9 | 95.3 | 86.3 | 93.6 |
| Pearl TTS v2 Flash | — | 93.1 | 91.5–94.7 | 1915 | 91.5 | 91.7 | 91.5 | 94.9 |
| Eleven v4 | — | 91.7 | 90.0–93.4 | 2051 | 93.2 | 94.1 | 78.8 | 94.1 |
| Qwen-Audio-3.1-TTS-Plus | — | 90.5 | 88.6–92.4 | 1881 | 91.5 | 93.8 | 78.0 | 92.4 |
| Eleven v4 Turbo | — | 90.1 | 87.8–92.3 | 1934 | 91.4 | 95.8 | 73.9 | 91.9 |
| Gemini 3.8 Flash TTS | — | 89.5 | 87.4–91.5 | 2115 | 91.5 | 97.9 | 81.4 | 86.1 |
| Simba 3.5 | — | 89.1 | 86.8–91.4 | 2042 | 86.5 | 89.8 | 78.8 | 92.9 |
| Gemini 3.1 Flash TTS | — | 88.1 | 85.8–90.4 | 2413 | 93.8 | 96.4 | 78.5 | 84.5 |
| Fish Audio S2.1 Pro (Oct 2026) | — | 88.1 | 85.8–90.3 | 1951 | 87.3 | 86.1 | 79.4 | 92.7 |
| SpaceXAI TTS | — | 87.6 | 85.2–89.9 | 2147 | 88.8 | 93.2 | 85.7 | 84.3 |
| Gemini 3.8 Flash-Lite TTS | — | 87.4 | 85.2–89.6 | 2113 | 93.4 | 95.1 | 81.1 | 83.1 |
| Eleven v3 | — | 85.6 | 83.1–88.1 | 2330 | 93.2 | 95.2 | 70.8 | 82.7 |
| v3 Conversational | — | 84.8 | 82.3–87.3 | 2380 | 95.1 | 94.3 | 74.6 | 80.0 |
| Mistral Voxtral 3 TTS | — | 84.4 | 81.9–86.8 | 2077 | 93.9 | 91.9 | 75.5 | 80.2 |
| AssemblyAI-TTS-1 | — | 81.7 | 79.0–84.4 | 1951 | 92.4 | 90.4 | 81.5 | 73.8 |
| Realtime TTS-2 | — | 80.7 | 77.9–83.5 | 3106 | 91.2 | 88.0 | 79.9 | 73.4 |
| Soniox TTS Real-Time v2 | — | 78.8 | 76.0–81.6 | 2252 | 90.9 | 87.4 | 77.4 | 70.4 |
| Voxtral TTS | open, NOT commercial | 78.1 | 75.1–81.1 | 2170 | 92.3 | 92.1 | 67.7 | 69.7 |
| Realtime TTS-2 Flash | — | 77.7 | 74.7–80.7 | 2275 | 86.5 | 86.4 | 75.6 | 70.5 |
| Simba 3.2 | — | 77.6 | 74.5–80.8 | 2382 | 86.3 | 85.0 | 66.1 | 74.1 |
| Lightning V3.1 Pro (Oct 2026) | — | 75.9 | 73.0–78.8 | 1895 | 87.7 | 85.9 | 73.5 | 67.6 |
| Sonic 3.6 | — | 74.4 | 71.3–77.5 | 2447 | 86.9 | 90.4 | 63.6 | 64.2 |
| Speech 2.8 HD | — | 73.6 | 70.4–76.8 | 2339 | 93.5 | 87.8 | 68.5 | 60.7 |
| Breeze TTS 2 | open, NOT commercial | 73.4 | 70.3–76.6 | 2308 | 89.1 | 92.0 | 69.6 | 58.0 |
| StepAudio 2.5 TTS (Aug 2026) | — | 73.0 | 69.9–76.2 | 2337 | 88.7 | 89.0 | 73.5 | 58.4 |
| Flux TTS | — | 72.4 | 69.2–75.6 | 1778 | 89.0 | 85.4 | 63.8 | 62.8 |
| Sonic 3.5 | — | 68.8 | 65.4–72.2 | 2357 | 77.6 | 83.5 | 61.0 | 59.2 |
| StepAudio 3 TTS | — | 67.1 | 63.8–70.4 | 2114 | 89.0 | 86.6 | 51.7 | 54.6 |
| Luna TTS | — | 63.4 | 60.1–66.8 | 2383 | 87.7 | 82.4 | 44.3 | 51.3 |
| Gradium TTS (Aug 2026) | — | 62.1 | 58.6–65.6 | 2403 | 72.7 | 78.1 | 60.7 | 49.2 |
| Magpie-Multilingual 357M (Feb 2026) | open, commercial | 60.2 | 56.9–63.5 | 2319 | 71.8 | 71.5 | 45.5 | 54.2 |
| Kokoro 82M v1.0 | open, commercial | 55.5 | 51.9–59.1 | 2181 | 77.1 | 84.4 | 33.8 | 39.6 |

#### KoelLabs pronunciation-control leaderboard (16 systems)

- This measures a different thing from the Artificial Analysis test above: not whether a model reads plain text correctly, but whether it obeys an explicit pronunciation instruction (phonemes or stress marks), which is how an agent fixes brand names and customer names. Small local models that take phoneme input directly lead it; the page states that 63 of the 120 pairwise differences in the overall score are significant at the 5% level. PFER is phone feature error rate, lower is better — [KoelLabs leaderboard](https://huggingface.co/spaces/KoelLabs/TTS-pronunciation-control-EN):

| Rank | TTS system (revision) | Overall score (95% CI) | Learner PFER % | PhonBench PFER % | Brand PFER % | Stress accuracy | Reading accuracy |
|---|---|---|---|---|---|---|---|
| 1 | Chotu-TTS v0.3 chotu-tts-v0.3-int8-all | 81.7% 75.0%–90.0% | 3.9% | 5.0% | 3.5% | 62.7% | 88.0% |
| 2 | Kokoro 82M v1.0 kokoro-82m-v1.0-fp32 | 78.3% 65.0%–83.3% | 5.7% | 8.4% | 3.9% | 65.0% | 87.0% |
| 2 | BlueV3 v3.0.1 bluev3-v3.0.1-onnx | 78.3% 73.3%–88.3% | 3.2% | 2.5% | 4.2% | 60.7% | 91.1% |
| 4 | Paradee 8M v1.3 paradee-8m-v1.3-int8 | 75.0% 65.0%–81.7% | 4.7% | 4.2% | 4.0% | 63.2% | 86.6% |
| 5 | Pokka 1.0 pokka-1.0-q8 | 66.7% 56.7%–71.7% | 7.1% | 15.4% | 5.0% | 65.8% | 89.3% |
| 6 | Fish Audio S3 Pro s3-pro-free | 58.3% 53.3%–68.3% | 5.9% | 4.2% | 4.6% | 58.1% | 89.2% |
| 7 | Inworld TTS-2 Flash inworld-tts-2-flash | 56.7% 50.0%–63.3% | 5.2% | 6.2% | 4.5% | 54.0% | 86.9% |
| 8 | Piper piper-1.9.1-lessac-ryan-medium | 53.3% 41.7%–58.3% | 6.4% | 12.5% | 6.5% | 65.4% | 85.2% |
| 9 | NeuTTS Nano neutts-nano-0392722e-neucodec-ac01424f | 45.0% 36.7%–48.3% | 5.8% | 12.7% | 10.5% | 67.4% | 80.7% |
| 10 | ElevenLabs Eleven v4 Turbo elevenlabs/eleven-v4-turbo | 43.3% 35.0%–56.7% | 6.0% | 5.3% | 7.7% | 61.3% | 85.4% |
| 11 | Cartesia Sonic 3.6 sonic-3.6 | 40.0% 36.7%–48.3% | 5.3% | 5.9% | 5.0% | 53.3% | 84.0% |
| 12 | ElevenLabs Eleven v4 elevenlabs/eleven-v4 | 35.0% 28.3%–43.3% | 6.1% | 4.9% | 7.6% | 57.4% | 85.0% |
| 13 | Qwen-Audio-3.1-TTS-Plus qwen/qwen-audio-3.1-tts-plus | 33.3% 23.3%–41.7% | 8.9% | 10.9% | 7.9% | 63.4% | 82.4% |
| 14 | Murf Falcon 2.1 falcon-2.1 | 25.0% 16.7%–33.3% | 7.8% | 8.5% | 9.0% | 62.8% | 78.3% |
| 15 | Gemini 3.8 Flash TTS google/gemini-3.8-flash-tts | 16.7% 11.7%–25.0% | 11.1% | 8.1% | 9.9% | 55.1% | 84.9% |
| 16 | Rime Coda V2 coda | 13.3% 8.3%–26.7% | 19.2% | 8.8% | 10.7% | 62.3% | 79.8% |

#### Hallucination, skipped words and failure rates (Gepard, vendor-run)

- nineninesix Multilingual Speech Benchmark v2.0, Gepard 1.0 → 1.1, 63,000 utterances per model, Whisper-large-v3 — [Gepard 1.1 benchmark report](https://huggingface.co/nineninesix/gepard-1.1/blob/main/BENCHMARK_REPORT.md):

| Metric | Gepard 1.0 | Gepard 1.1 |
|---|---|---|
| WER (all four languages) | 0.0801 | 0.0772 |
| WER with every unscorable clip charged as a full deletion ("no-credit" row) | 0.0813 | 0.0773 |
| Clips the recogniser could not score at all | 88 | 12 |
| Deletion rate (skipped words) | 0.01195 | 0.01111 |
| Insertion rate (added words) | 0.01311 | 0.01186 |
| Substitution rate | 0.05505 | 0.05419 |
| Exact-match utterances | 61.75% | 62.50% |
| Catastrophic utterances (WER above 50%) | 3.13% | 2.97% |
| Runaway clips | 200 | 188 |
| Truncated clips | 595 | 557 |
| UTMOS, same 420 rows | 2.477 | 2.526 |
| NISQA MOS, same 420 rows | 4.411 | 4.464 |
| DNSMOS overall, same 420 rows | 3.087 | 3.088 |

| Language | WER 1.0 | WER 1.1 | Human recording through the same recogniser | Gepard 1.1 ÷ human |
|---|---|---|---|---|
| English (US) | 0.0700 | 0.0675 | 0.0774 | 0.87× |
| Spanish (Mexico) | 0.0802 | 0.0760 | 0.0613 | 1.24× |
| Dutch | 0.0637 | 0.0626 | 0.0385 | 1.63× |
| Portuguese (Brazil) | 0.1575 | 0.1510 | 0.0738 | 2.05× |

- The vendor lists the limits of its own benchmark: no human MOS or CMOS; naturalness rests on 40 texts; one recogniser; "No digits, no abbreviations, no long-form text" (3–16 words for 99% of rows); wall-clock was not controlled (median latency 1.60 s → 2.32 s is flagged unverified); possible contamination from reward fine-tuning was not audited — [Gepard 1.1 benchmark report](https://huggingface.co/nineninesix/gepard-1.1/blob/main/BENCHMARK_REPORT.md)
- The Gepard 1.0 card records a weights update on 2026-08-06 to the stop head, described as a fix for premature stopping on multi-sentence inputs — [Gepard 1.0 model card](https://huggingface.co/nineninesix/gepard-1.0)
- The same report explains why its WER is higher than the Seed-TTS-eval figure: the human recordings score 0.0774 through the same recogniser on this benchmark against 0.0214 on Seed-TTS-eval; on the rows whose human reference matches Seed-TTS-eval's, Gepard 1.0 scores 0.0436 instead of 0.0700 — [Gepard 1.1 model card](https://huggingface.co/nineninesix/gepard-1.1)
- Short-utterance failure mode, from the technical report (vendor-run). Before the fix, on 8 short words × 4 voices × 50 runs (1,600 generations, Whisper-large-v3), the supervised baseline produced a clean result 8.5% of the time, failed 91.5% of the time, and returned no audio within 10 s in 36.7% of runs. On the vendor's worst-case stress test (single-word inputs, five difficult voices, single pass, temperature 0.4) three rounds of preference fine-tuning raised the clean rate from 26.8% to 67.1%, cut runaway-plus-timeout outcomes from about 55% to about 5% and reduced mean WER from 5.76 to 1.56. The vendor released the round-2 model, at 63.5% clean, because round 3 "causes undesirable drift on OOD prompts". For the hardest voice (F1) the results table gives a clean rate of 0.6% before and 55.0% after, while the limitations section says its "failure rate remains high (55%)"; the two statements do not match, and either way about half of single-word generations with that voice still fail. On the full diagnostic set the failure rate fell from 9.8% to 0.4% for a control male voice and from 12.2% to 0.9% for a Russian speaker; long texts showed a 0% derail rate — [Gepard technical report](https://arxiv.org/abs/2609.04222)
- The report notes that Seed-TTS-eval contains no one- or two-word prompts, so this failure mode is invisible in the Seed-TTS-eval table, and that the fine-tuning drifts on out-of-distribution prompts (casual text, URLs, emotional text) — [Gepard technical report](https://arxiv.org/abs/2609.04222)

#### Long-form robustness

- Qwen3-TTS report, internal set of 100 texts of 200–2,000 words, WER long-zh / long-en: Qwen3-TTS-25Hz-1.7B-CustomVoice 1.517 / 1.225; Qwen3-TTS-12Hz-1.7B-CustomVoice 2.356 / 2.812; VibeVoice 22.619 / 1.780; VoxCPM 4.835 / 7.474; Higgs-Audio-v2 (chunked) 5.505 / 6.917 — [Qwen3-TTS report](https://arxiv.org/html/2601.15621)
- The KaniTTS-2 English card says "Performance degrades with inputs exceeding ~40sec" and that the model is "Optimized primarily for English"; it publishes no WER, SIM or MOS figures — [KaniTTS-2 model card](https://huggingface.co/nineninesix/kani-tts-2-en)

#### Text normalisation (vendor-run by Async; commercial systems only)

- Sentence-level / unit-level accuracy: Async Flash v1.5 87.6% / 92.5%; Async Flash v1.1 Alpha 81.2% / 88.6%; Inworld TTS-1 49.8% / 67.8%; ElevenLabs Flash v2.5 40.3% / 56.4%; ElevenLabs Multilingual v2 37.9% / 52.8% — [Async benchmark data](https://huggingface.co/spaces/async-vocie-ai/text-to-speech-normalization-benchmark/blob/main/data/overview.json)

#### Per-model scorecard for the models named in the brief

- Compiled from the tables in this file. AA = Artificial Analysis Provider Voice Elo (rank of 113); TTSA = TTS Arena V2; OTL = Open TTS Leaderboard English five-set error rate (rank of 57), then Seed-TTS-eval only, then Gradium hard set; VH = VoiceHub WER; ETE = EmergentTTS-Eval win-rate; AA-PR = Artificial Analysis pronunciation pass rate. Licence cells marked "Hub tag" were read from each model's Hugging Face metadata on 2026-12-25 (for example [Gepard 1.0 metadata](https://huggingface.co/api/models/nineninesix/gepard-1.0)). Sources as in the sections above — [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice); [TTS Arena V2 API](https://tts-agi-tts-arena-v2.hf.space/api/models); [Open TTS Leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard); [VoiceHub leaderboard file](https://huggingface.co/spaces/VoiceHub/voicehub-arena/blob/main/data/leaderboard.csv); [EmergentTTS-Eval](https://github.com/boson-ai/EmergentTTS-Eval-public); [Vapi API](https://humannessindex.vapi.ai/api/models); [Gepard 1.0 model card](https://huggingface.co/nineninesix/gepard-1.0); [KaniTTS-2 model card](https://huggingface.co/nineninesix/kani-tts-2-en):

| Model | Licence as listed by a board | Human preference | Automatic quality | Hard text and pronunciation |
|---|---|---|---|---|
| Gepard 1.0 / 1.1 | apache-2.0 (Hub tag on both repositories); the NanoCodec it loads is under the NVIDIA Open Model License | none | Vendor only: Seed-TTS-eval WER 0.036, SIM 0.585, UTMOS 2.64, NISQA 4.25; behind Kokoro, Cartesia, ElevenLabs and Grok-TTS on WER, UTMOS and NISQA in the vendor's own Appendix C | Not tested on hard text; vendor benchmark excludes digits and abbreviations; vendor documents a single-word failure mode |
| KaniTTS-2 (English) | Hub tag `other`, licence name `lfm1.0` (Liquid AI licence), not Apache | none | none published | none published |
| Kokoro-82M | apache 2.0 (OTL and Hub tag); AA: commercial use | AA 1059.5 (#75); TTSA 1476 ±21 (#29) | OTL 1.84 (#12), Seed 0.76, UTMOS 4.51; VH 0.96 (#1 of 33); ETE 25.89% | OTL hard 6.64; AA-PR 55.5% (last of 36); KoelLabs phoneme control 78.3% (joint #2 of 16) |
| Orpheus 3B | apache-2.0 (Hugging Face tag on `canopylabs/orpheus-3b-0.1-ft`, gated download) | Vapi Elo 1253.7 (likely #3–8 of 32) | VH 2.00; ETE 29.44% (complex pronunciation 11.63%) | none found |
| Chatterbox | mit (OTL); AA: commercial use | AA 1021.5 (#93); TTSA 1489 ±20 (#26) | OTL 3.75 (#43), Seed 1.00, UTMOS 4.41; VH 1.23 (cloning mode 1.22, SIM 0.595); ETE 24.49% | OTL hard 14.87 |
| Chatterbox Multilingual | mit (OTL) | none | OTL nine-language 12.05 (8 of 9 languages) | OTL hard 32.29 |
| Chatterbox Turbo | mit (Hugging Face tag on `ResembleAI/chatterbox-turbo`) | none | none found (Picovoice latency only) | none found |
| Sesame CSM-1B | apache-2.0 (Hugging Face tag on `sesame/csm-1b`, gated download) | none | VH 2.67; ETE 13.37% | none found |
| Kyutai TTS 1.6B | cc-by-4.0 (Hugging Face tag on `kyutai/tts-1.6b-en_fr`) | none | ETE 21.94% (WER 12.72) | none found |
| Kyutai Pocket TTS | cc-by-4.0 (OTL and Hub tag, gated download) | none | OTL 3.17 (#29), Seed 0.85, UTMOS 4.37 | OTL hard 13.03 |
| Qwen3-TTS-12Hz-1.7B | apache 2.0 (OTL and Hub tag) | AA lists only the hosted API versions (#99, #102) | OTL 2.87 (#27), Seed 0.94, UTMOS 4.43; VH 1.38 | OTL hard 11.38 |
| CosyVoice 2 | open flag on TTSA | TTSA 1380 ±36 (#42) | paper table: Seed-TTS-eval EN 3.09 | none found |
| CosyVoice 3 (0.5B) | cc-by-4.0 as listed on OTL | none | OTL 3.68 (#41), Seed 0.88; VH 1.74 | OTL hard 15.59 |
| Fish Audio Drama 3 | custom (OTL); Hub licence name `fish-audio-community-license`; AA: NOT commercial | AA 1281.2 (#12) | OTL 3.23 (#30), Seed 1.08, UTMOS 4.44 | OTL hard 9.38; AA-PR 94.6% (2nd of 36) |
| Fish S2 Pro / OpenAudio S1 Mini | AA: NOT commercial | AA 1101.2 (#53) / 1043.0 (#82) | VH 1.15 (S2 Pro) | none found |
| F5-TTS | CC-BY-NC-4.0 (YodaLingua) | none | VH 1.06 (native cloning run 1.26, SIM 0.669); ETE 17.11% | none found |
| XTTS-v2 | Coqui Public Model License (YodaLingua); AA: NOT commercial | AA 914.6 (#104) | VH 1.17 (native cloning run 3.42, SIM 0.480) | none found |
| IndexTTS-2.5 | custom (OTL) | none | OTL 2.72 (#22), Seed 1.16, UTMOS 3.93 | OTL hard 8.48 |
| VibeVoice 1.5B / Realtime-0.5B | mit (OTL); AA: NOT commercial for 1.5B | AA 956.8 (#97) for 1.5B | OTL 8.22 (#55) / 3.53 (#36); VH 1.31 (Realtime) | OTL hard 26.56 / 13.53 |
| VoxCPM2 | apache 2.0 (OTL) | none | OTL 5.27 (#51), Seed 2.95, UTMOS 3.93; VH 3.35 | OTL hard 17.39 |
| MOSS-TTS | apache 2.0 (OTL) | AA lists only the closed MOSS-TTS-2.0-Pro-Preview (#6) | OTL 3.80 (#45), Seed 2.00; VH 1.23 (v1.5) | OTL hard 11.63 |
| Higgs Audio V3 / higgs-tts-3-4b | custom (OTL); AA: NOT commercial | AA 1031.0 (#89) | OTL 3.31 (#32), Seed 1.30, UTMOS 4.43; ETE 38.90% for V2 | OTL hard 7.23 |
| Dia-1.6B | apache 2.0 (OTL) | none | OTL Seed 31.98 (last of 66); VH 67.35 flagged under review, 4.97 in the maintainer's reference re-run | none found |
| Zonos v0.1 / ZONOS3-Mini | AA: commercial use (v0.1); apache-2.0 (OTL, ZONOS3-Mini) | AA 1000 (#95, anchor) for v0.1 | OTL 2.48 (#21) for ZONOS3-Mini; VH 2.30 (v0.1), 1.18 (Zonos2); ETE 14.07% | OTL hard 8.79 |
| NeuTTS (neutts-mini-1) | custom (OTL); Hub licence name `neutts-open-license-1.1`, gated download | TTSA "NeuTTS Max" 1414 ±33 (#35) | OTL 1.07 (#1), Seed 0.76, UTMOS 4.40; VH 1.47 (neutts-2e) | OTL hard 2.46 (#1) |
| Piper | voices repository `rhasspy/piper-voices` tagged mit; engine licence not checked | Banaxi 938.0 (#7 of 10, 92 battles in total) | none found | KoelLabs phoneme control 53.3% (#8 of 16), ahead of Eleven v4 Turbo and Sonic 3.6 |
| NVIDIA Magpie Multilingual 357M | custom (OTL); Hub licence name `nvidia-open-model-license`; AA: commercial use | AA 1060.4 (#74); TTSA 1445 ±22 (#33) | OTL 8.67 (#56), Seed 0.79, UTMOS 4.46 | OTL hard 36.75; AA-PR 60.2% |
| Ming-3.0-tts-0.5B | mit (OTL and Hub tag); AA: commercial use | AA 1174.8 (#31) | OTL 3.10 (#28), Seed 0.72, UTMOS 4.30 | OTL hard 12.72; AA-PR 93.2% (4th of 36) |
| Maya1 / maya2-native | Apache 2.0 (TTSA note; OTL for maya2-native) | AA 1047.6 (#79); TTSA 1411 ±32 (#36) | OTL 2.12 (#15) for maya2-native | OTL hard 6.48 |
| Phonon 31M English (2026) | apache-2.0 (OTL and Hub tag); AA: commercial use | AA 1105.0 (#52) | OTL 1.66 (#8), Seed 0.82, UTMOS 4.45 | OTL hard 5.27 |

### Inferences
- A WER near 1% on Seed-TTS-eval says a model is not broken; it does not rank models. Fifty-one of 66 models are within 0.65–1.30%, which is inside the disagreement between recognisers shown in the four-harness table.
- Taken at face value, Gepard's vendor WER (3.6%) would sit near the bottom of either independent Seed-TTS-eval table. But the same vendor table gives Chatterbox 6.3%, five to six times what the two independent harnesses report for Chatterbox (1.00–1.23%), and gives Kokoro 1.7% against 0.76–0.96% independently. The vendor's harness is therefore harsher than the independent ones, and Gepard's absolute position on an independent table is unknown. Its relative position inside the vendor's own harness is clear, though: roughly twice the WER of Kokoro, Qwen3-TTS, OmniVoice, VoxCPM2, Fish S2 and the three commercial systems, and better only than Chatterbox and VibeVoice.
- The vendor's Appendix C is the most decision-relevant quality evidence for Gepard, because it is the only place where Gepard and commercial systems went through one scoring stack. It shows Kokoro (82M parameters, Apache-2.0, about one-seventh of Gepard's size) ahead of Gepard on every reported quality metric. What Gepard offers over Kokoro in exchange is true chunk-level streaming, voice cloning and the concurrency profile in section 4, not quality.
- Gepard's documented failure on one- and two-word inputs matters for a voice agent more than for most uses, because agents say "Yes.", "Sure." and "One moment." constantly. After the fix the vendor's worst-case clean rate is 63.5% for the released model, which leaves roughly one single-word generation in three failing under the vendor's hardest conditions. A short-utterance regression set, per voice, belongs in the acceptance tests.
- For an agent that reads order numbers, dates, prices and URLs, hard-text accuracy is the relevant quality metric. Two independent tests agree that Kokoro and Magpie are weak there (Kokoro: 33.8% on sequence fidelity and 39.6% on text normalisation in the Artificial Analysis test; Magpie: 36.75% error on the Gradium set). Both need a text-normalisation step in front of them. Ming-3.0-tts and Fish Drama 3 pass the human-judged test at 93–95% yet show 9–13% error on the Gradium set, which suggests part of the Gradium error is the recogniser's formatting of numbers rather than mispronunciation.
- Gepard has no hard-text evidence at all, and its vendor benchmark deliberately excludes digits, abbreviations and long inputs. A project that adopts it should run the Gradium hard set (through the open leaderboard harness) before launch.
- EmergentTTS-Eval is the only automatic test of expressive delivery found, but it is run by the vendor of the best-scoring open model on it and lists no 2026 model. Its complex-pronunciation column repeats the hard-text finding with older models: Chatterbox, Kyutai TTS, Orpheus, F5-TTS and Sesame CSM win 4–12% of comparisons against the baseline there, and Kokoro 28%.
- Predicted-MOS metrics disagree in scale between harnesses (UTMOS 2.4–2.9 on the Gepard card against 3.9–4.5 on the Open TTS Leaderboard for overlapping models), so Gepard's NISQA 4.25, "the best in the cohort" in the vendor's words, is only meaningful inside the vendor's own table.

### Gaps
- No independent WER, SIM, MOS, hard-text or pronunciation result exists for Gepard or KaniTTS.
- The Open TTS Leaderboard does not include Orpheus, Sesame CSM, Kyutai TTS 1.6B, F5-TTS, XTTS-v2, Piper, Chatterbox Turbo or CosyVoice 2; for those only VoiceHub (September 2026) or older vendor tables exist.
- VoiceHub's native-method campaign stopped on 16 September 2026 before Orpheus, Sesame CSM, Fish S2 Pro and MOSS-TTS were run, so those models still have no independent DNSMOS, UTMOS or similarity figure.
- TTSDS2 scores for 2025–2026 models could not be found; the site `ttsdsbenchmark.com` reset the connection and the public data stops at 2024 systems.
- No LibriSpeech-PC results were found for any 2026 model; the benchmark appears superseded by Seed-TTS-eval.
- Hallucination or skipped-word rates are published only for Gepard, by its vendor. No cross-model, independent hallucination benchmark was found.
- The YodaLingua non-English boards were not extracted. Human MOS studies comparing these models were not found apart from the vendor MOS table cited in section 5.
- The versions of the ElevenLabs, Cartesia and Grok models in the Gepard report's Appendix C are not stated, and the vendor's scoring scripts were not found, so that table cannot be reproduced or dated to a model generation.
- Gepard 1.1 has no Seed-TTS-eval result at all; the vendor did not re-run it.

## 3. Latency benchmarks: time to first audio, and where each clock starts and stops

### Takeaway
Measured in-process on an H200, 22 of the 24 true-streaming open models on the Hugging Face Open TTS Leaderboard deliver a median first audio chunk in under 100 ms (range 9.8–279.6 ms), while commercial APIs measured over the network by Coval span 32–713 ms median to the first audible sample. Gepard's "46–50 ms" is a vendor-measured first-byte figure for a single stream (its own report shows 157 ms at 32 and 342 ms at 128 simultaneous streams), and its only first-audible figure (68.7 ms median) is a 30-sample vendor run of Coval's open harness, not a row on Coval's board.

### Cited Findings

#### Benchmark records and clock definitions

| Benchmark | Run by (independent or vendor) | Clock starts | Clock stops | Network and connection setup | Load and sample | Snapshot | Open? How to run it |
|---|---|---|---|---|---|---|---|
| Coval TTS benchmark | Coval, which sells voice-agent testing and has no TTS model. Independent of TTS vendors. | When synthesis is requested on a connection that is already open. | First audible sample: arrival of the first audio chunk plus the leading silence inside the stream. | Network included, from workers in AWS us-east-1. TCP, TLS and protocol handshakes finish before the clock starts; cold connections are stored as failures. | One fixed sentence to every model every 30 minutes, one call, no retry, models called one at a time. About 335 probes per model in 7 days. | Live API, 7-day window ending 2026-12-25. 30 models with latency, 32 with WER. | Harness is Apache-2.0 (`docker compose run --rm runner probe-latency --kind tts`). The current quality prompt bank (`tts-v2`, 330 prompts per voice) is private; the older `tts-v1` set, which nineninesix's post describes as 30 customer-service prompts, can be run from the harness. |
| Artificial Analysis time to first audio | Artificial Analysis. Independent. | When the complete text has been submitted. | When a listener would first hear speech: first chunk arrival plus initial silence (first 10 ms window whose RMS energy exceeds −40 dBFS). | Network included, to each provider's public API. Providers that do not stream are measured buffered, to the end of the response. | Once a day per model at a random time with a random English voice: one unscored warm-up, then 12 scored prompts, three in each of four length bands (20–45, 60–120, 180–300, 450–700 characters). The methodology calls the headline "the average across all measured requests from the past 7 days"; the page payload labels the same fields median, p10 and p90. | Page data, 2026-12-25. 80 model-and-host rows. | Not open. |
| Hugging Face Open TTS Leaderboard, streaming tab | Hugging Face audio team. Independent. | When the request is made to the model. | Streaming models: first audio chunk. Non-streaming models: end of generation. Leading silence is not added. | None: the probe runs inside the same job as the model (a local server for vLLM and SGLang backends). | Batch size 1; CV3-Eval English, 500 samples, first 3 discarded; own default voice, no cloning. `a100-large` (one A100 80 GB), `cpu-upgrade` (8 vCPU, 32 GB) and H200. | v1.11.1 of 23 December 2026, read 2026-12-25. | Public. `submit_ttfa_jobs.sh` runs each backend's `run_eval.py --ttfa_probe`; a new model is added by pull request. |
| nineninesix WebSocket latency benchmark | nineninesix. Vendor-run. | When the request is sent on an open WebSocket. | First audio byte received, not first audible sample. | Network included from an AWS r8gd.large in us-west-1a. Connection setup excluded. | 30 English telephony sentences in three length buckets; 10 measured calls per vendor, transport and bucket; 240 calls, 24 warm-ups, no errors. | Measured 18 August 2026; post dated 25 August 2026. | Method described in the post only. |
| nineninesix run of Coval's harness | nineninesix. Vendor-run on an independent harness. | Coval's definition. | Coval's definition (first audible sample). | Run from AWS us-west-1 against the vendor's California endpoint; the 2.8 ms round trip is "normalised out" for Gepard but not for the rows copied from Coval's board, which Coval measures from us-east-1. | Dataset `tts-v1`, 30 samples, 0 errors. | Run 25 August 2026; post dated 26 August 2026. | Fork of the harness is public: `uv run python -m coval_bench run --benchmark TTS --dataset tts-v1 --only nineninesix/gepard-1.0`. |
| Picovoice TTS latency benchmark | Picovoice, vendor of the Orca engine it ranks first. Vendor-run. | When the LLM emits its first text token. | First byte of speech ("first token to speech"). "Voice assistant response time" adds the LLM's time to first token. | On-device engines run on a Ryzen 7 5700X CPU; cloud engines over the network. | "The average over roughly 200 simulated user - voice AI agent interactions"; the LLM is a local Llama 3.2 1B. Only Orca and ElevenLabs (WebSocket) accept streamed text; every other engine waits for the full text. | README and docs read 2026-12-25. | Apache-2.0 (`python3 benchmark.py …`). |
| Gepard technical report, speed tests (arXiv 2609.04222) | nineninesix. Vendor-run. | Request start. | First audio delta: "TTFB represents the wall time elapsed to the first audio delta (equivalent to TTFA)". Leading silence is not added. | None: "All concurrency measurements are conducted over local loopback (localhost)", over SSE. | Stage 1: one stream on a rented RTX 5090, described as "not a controlled benchmark". Stage 2: AWS g7e.2xlarge with a 96 GB RTX PRO 6000 Blackwell; all C streams start at once ("an instantaneous burst"), C from 1 to 256; streams with under 2.0 s of audio are dropped from the statistics. | Report v1, read 2026-12-25. | The report refers to a `speed_test/` folder with the full sweep; it was not located. |
| Vapi Humanness Index latency | Vapi. Platform vendor. | Request sent (streaming). | First audio. | Network included. | Median of 50 sequential live streaming trials per model. | Page read 2026-12-25. | Bench code is in the repository. |

- Sources for the records: [Coval methodology](https://github.com/coval-ai/benchmarks/blob/main/docs/methodology.md), [Coval repository](https://github.com/coval-ai/benchmarks) and [Coval board](https://benchmarks.coval.ai/tts); [Artificial Analysis methodology](https://artificialanalysis.ai/methodology/text-to-speech); [Open TTS Leaderboard harness README](https://github.com/huggingface/open-tts-leaderboard); [nineninesix WebSocket post](https://www.nineninesix.ai/blog/tts-latency-benchmark-websocket-2026); [nineninesix Coval post](https://www.nineninesix.ai/blog/gepard-coval-tts-leaderboard) and [harness fork](https://github.com/nineninesix-ai/benchmarks); [Picovoice repository](https://github.com/Picovoice/tts-latency-benchmark) and [docs](https://picovoice.ai/docs/benchmark/tts/); [Gepard technical report](https://arxiv.org/abs/2609.04222); [Vapi repository README](https://github.com/VapiAI/humanness-index).
- Coval's changelog matters when comparing snapshots: leading silence was added to its TTFA in May 2026, the WER normaliser changed in July 2026, headline WER became pooled in September 2026, and in November 2026 the pipeline moved to the latency probe plus quality sweep with new normalisation rules; Coval states that numbers from before and after cannot be compared — [Coval methodology](https://github.com/coval-ai/benchmarks/blob/main/docs/methodology.md)
- Coval describes its WER as "really a measure of how well one fixed recognizer can understand the audio" (OpenAI `whisper-1`, its own copy of the Whisper English normaliser, jiwer 4.0.0) — [Coval methodology](https://github.com/coval-ai/benchmarks/blob/main/docs/methodology.md)
- No Pipecat-published TTS benchmark was found. The `pipecat-ai` organisation on Hugging Face publishes STT benchmark data and Smart Turn datasets only — [pipecat-ai on Hugging Face](https://huggingface.co/pipecat-ai)

#### Coval: live board, 7-day latency and current WER (30 models)

- Time to first audible sample in ms, its two components at the median, and WER on `tts-v2` (version 2.0.0, normaliser version 6). WER rows were measured in the November–December 2026 quality sweeps. "Registry licensing" is Coval's own field — [Coval latency API](https://benchmarks-api-6wxgp27p2a-ue.a.run.app/v3/tts/latency?window=7d); [Coval quality API](https://benchmarks-api-6wxgp27p2a-ue.a.run.app/v3/tts/quality); [Coval board](https://benchmarks.coval.ai/tts):

| Provider/model | Registry licensing | Serving source | Region | TTFA p50 ms | p90 | p95 | Probes | Failed | Leading silence p50 ms | Round trip p50 ms | WER % (normaliser v6) | WER samples | WER measured |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| palabra/palabra-tts-v1 | proprietary | official-api | us | 31.8 | 51.6 | 52.8 | 333 | 2 | 0.0 | 31.8 | 1.52 | 330 | 2026-11-17 |
| deepdub/dd-etts-3.3 | proprietary | official-api | us | 43.6 | 54.5 | 61.5 | 335 | 0 | 0.0 | 41.7 | 1.45 | 660 | 2026-11-17 |
| gradium/gradium-tts-beta-202609 | proprietary | official-api | us | 48.6 | 66.4 | 91.5 | 335 | 0 | 0.0 | 48.6 | 1.67 | 660 | 2026-11-18 |
| inworld/inworld-tts-2-flash | proprietary | official-api | us | 51.5 | 57.7 | 62.5 | 335 | 0 | 0.0 | 51.4 | 1.60 | 660 | 2026-11-17 |
| rime/coda | proprietary | official-api | us | 65.0 | 120.6 | 135.2 | 335 | 0 | 23.0 | 39.3 | 1.60 | 660 | 2026-11-17 |
| speechify/simba-3.2 | proprietary | official-api | us | 76.4 | 103.5 | 111.9 | 335 | 0 | 6.0 | 70.4 | 1.69 | 660 | 2026-11-17 |
| nari/qwen3-tts-fast | open-weight | shared-inference | us | 76.5 | 95.0 | 108.2 | 335 | 0 | 10.0 | 66.5 | 1.65 | 660 | 2026-11-17 |
| speechify/simba-3.5 | proprietary | official-api | us | 80.3 | 95.7 | 109.6 | 335 | 0 | 7.0 | 73.3 | 2.44 | 660 | 2026-11-18 |
| speechify/simba-3.0 | proprietary | official-api | us | 86.5 | 110.7 | 122.2 | 335 | 0 | 9.0 | 77.5 | 2.06 | 660 | 2026-11-17 |
| murf/falcon-2 | proprietary | official-api | us | 99.8 | 143.4 | 162.2 | 335 | 0 | 4.0 | 95.5 | 1.33 | 660 | 2026-11-17 |
| inworld/inworld-tts-2 | proprietary | official-api | us | 171.4 | 196.1 | 202.7 | 335 | 0 | 68.0 | 103.8 | 1.48 | 660 | 2026-11-17 |
| airy/airy-tts-v1 | proprietary | official-api | us | 185.4 | 245.5 | 267.9 | 335 | 0 | 3.0 | 179.6 | 1.40 | 660 | 2026-11-18 |
| elevenlabs/eleven_v4_turbo | proprietary | official-api | us | 186.6 | 207.5 | 220.8 | 335 | 0 | 71.0 | 114.3 | 1.53 | 660 | 2026-11-18 |
| assemblyai/assemblyai-tts-1-1 | proprietary | official-api | us | 206.6 | 226.0 | 229.5 | 335 | 0 | 132.0 | 76.0 | 1.47 | 660 | 2026-12-07 |
| deepgram/flux-haley-en | proprietary | official-api | us | 221.0 | 255.3 | 262.9 | 335 | 0 | 61.0 | 160.0 | 1.65 | 660 | 2026-11-17 |
| elevenlabs/eleven_flash_v2_5 | proprietary | official-api | us | 227.5 | 245.1 | 258.7 | 335 | 0 | 76.0 | 150.8 | 1.71 | 660 | 2026-11-17 |
| xai/grok-tts | proprietary | official-api | us | 227.7 | 327.7 | 361.9 | 335 | 0 | 55.0 | 170.5 | 1.47 | 660 | 2026-11-17 |
| smallest/lightning_v3.1_pro | proprietary | official-api | us | 237.5 | 271.9 | 329.0 | 334 | 1 | 17.0 | 217.9 | 1.41 | 660 | 2026-11-17 |
| deepgram/aura-2-thalia-en | proprietary | official-api | us | 265.4 | 431.6 | 451.0 | 335 | 0 | 119.0 | 142.6 | 1.71 | 660 | 2026-11-17 |
| fishaudio/s2.1-pro-free | proprietary | official-api | us | 284.8 | 321.1 | 337.1 | 335 | 0 | 3.0 | 279.0 | 1.42 | 660 | 2026-11-17 |
| cartesia/sonic-3.6 | proprietary | official-api | us | 290.4 | 325.6 | 333.9 | 335 | 0 | 141.0 | 163.8 | 1.32 | 660 | 2026-11-17 |
| fishaudio/s2.1-pro | proprietary | official-api | us | 301.8 | 387.6 | 420.8 | 335 | 0 | 2.0 | 298.1 | 1.41 | 660 | 2026-11-17 |
| fishaudio/drama-3-preview-us-east | proprietary | official-api | us | 333.3 | 367.5 | 376.8 | 335 | 0 | 70.0 | 262.6 | 1.26 | 660 | 2026-11-18 |
| soniox/tts-rt-v2 | proprietary | official-api | us | 337.7 | 371.9 | 383.3 | 335 | 0 | 76.0 | 262.3 | 1.84 | 660 | 2026-11-17 |
| soniox/tts-rt-v1 | proprietary | official-api | us | 338.3 | 377.8 | 389.1 | 335 | 0 | 76.0 | 262.0 | 1.75 | 660 | 2026-11-17 |
| rime/mistv3 | proprietary | official-api | us | 351.8 | 376.0 | 393.4 | 335 | 0 | 132.7 | 220.3 | 1.85 | 660 | 2026-11-17 |
| assemblyai/assemblyai-tts-1 | proprietary | official-api | us | 370.4 | 488.0 | 508.3 | 335 | 0 | 124.0 | 237.7 | 1.58 | 660 | 2026-11-18 |
| google/chirp-3-hd | proprietary | official-api | us | 466.4 | 673.8 | 680.8 | 335 | 0 | 352.0 | 115.0 | 1.45 | 660 | 2026-11-17 |
| cloudflare/aura-2-en | proprietary | shared-inference | us | 563.0 | 705.9 | 747.9 | 335 | 0 | 288.0 | 267.5 | 1.94 | 660 | 2026-11-18 |
| alibaba/qwen3-tts-flash-realtime | proprietary | official-api | asia | 712.8 | 741.8 | 753.8 | 335 | 0 | 93.0 | 618.6 | 2.66 | 660 | 2026-11-17 |

- Two open-weight entries have WER but no current latency collection — [Coval quality API](https://benchmarks-api-6wxgp27p2a-ue.a.run.app/v3/tts/quality):

| Provider/model | Registry licensing | Serving source | WER % | Samples | Measured |
|---|---|---|---|---|---|
| baseten/qwen3-tts-1.7b | open-weight | dedicated-inference | 1.61 | 330 | 2026-11-24 |
| guava/daytona-tts | open-weight | shared-inference | 1.53 | 330 | 2026-12-01 |

- In the legacy results window (runs of 25 November to 1 December 2026 on `tts-v2`), `baseten/qwen3-tts-1.7b` had TTFA p50 100.0 ms, p90 122.3 ms and 32 ms leading silence over 480 samples, and `guava/daytona-tts` had p50 270.1 ms — [Coval legacy API](https://benchmarks-api-6wxgp27p2a-ue.a.run.app/v1/results/aggregates?benchmark=TTS&window=30d)
- There is no nineninesix or Gepard row, no `fluxions/vui` row, and no OpenAI, Hume, MiniMax or LMNT row on the live board at this snapshot — [Coval models API](https://benchmarks-api-6wxgp27p2a-ue.a.run.app/v3/models)

#### Artificial Analysis: time to first audio through provider APIs (80 rows)

- Median, 10th–90th percentile, and the two components (first chunk arrival, leading-silence offset). No ElevenLabs model, no Hume model and none of Chatterbox, Magpie, Maya1, Higgs V3, Zonos, VibeVoice, XTTS, OpenVoice, StyleTTS 2 or MetaVoice has a latency row. Open-weights rows are measured on a hosted API, not self-hosted — [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/models):

| Model | API host measured | AA open flag | TTFA median ms | p10–p90 ms | First chunk median ms | Leading-silence offset median ms | Streams audio progressively |
|---|---|---|---|---|---|---|---|
| Polly Standard | Amazon Bedrock | — | 75 | 63–105 | 58 | 20 | yes |
| Realtime TTS-2 Flash | Inworld | — | 79 | 73–106 | 71 | 8 | yes |
| Gradium TTS (Aug 2026) | Gradium | — | 82 | 71–93 | 82 | 0 | yes |
| Gradium TTS (Oct 2026) | Gradium | — | 83 | 72–107 | 83 | 0 | yes |
| Gradium TTS (Sep 2026) | Gradium | — | 88 | 79–97 | 88 | 0 | yes |
| Simba 3.2 | SpeechifyAI | — | 91 | 84–113 | 82 | 11 | yes |
| Simba 3.5 | SpeechifyAI | — | 95 | 86–110 | 85 | 10 | yes |
| Simba 3.0 | SpeechifyAI | — | 105 | 91–154 | 90 | 12 | yes |
| Murf Speech Gen 2 | Murf AI | — | 125 | 88–183 | 90 | 31 | yes |
| Falcon 2 | Murf AI | — | 126 | 97–157 | 85 | 40 | yes |
| Falcon 2.1 | Murf AI | — | 139 | 117–174 | 85 | 50 | yes |
| Coda v2 | Rime | — | 143 | 96–184 | 114 | 26 | yes |
| Coda | Rime | — | 147 | 95–222 | 115 | 26 | yes |
| Kugel 3 | KugelAudio | — | 148 | 101–263 | 108 | 10 | yes |
| Lightning V3.1 Pro (Oct 2026) | Smallest.ai | — | 176 | 170–185 | 159 | 16 | yes |
| Lightning V3.1 Pro (Oct 2026) | Smallest.ai | — | 176 | 168–222 | 160 | 16 | yes |
| Fish Audio S2 Pro | Fish Audio | open, NOT commercial | 177 | 160–233 | 169 | 6 | yes |
| Polly Neural | Amazon Bedrock | — | 180 | 131–222 | 74 | 102 | yes |
| Azure HD 2.5 | Microsoft Azure | — | 185 | 148–271 | 157 | 24 | yes |
| Realtime TTS-2 | Inworld | — | 186 | 156–218 | 123 | 65 | yes |
| Pearl TTS v2 Flash | NLPearl | — | 190 | 144–441 | 115 | 64 | yes |
| Fish Audio Drama 3 Preview | Fish Audio | open, NOT commercial | 191 | 170–206 | 188 | 0 | yes |
| Polly Generative | Amazon Bedrock | — | 220 | 199–251 | 168 | 50 | yes |
| AssemblyAI-TTS-1 | AssemblyAI | — | 228 | 194–324 | 91 | 136 | yes |
| Azure Neural | Microsoft Azure | — | 241 | 156–352 | 152 | 26 | yes |
| Mist V2 | Rime | — | 242 | 210–278 | 121 | 122 | yes |
| Fish Audio Drama 3 | Fish Audio | open, NOT commercial | 253 | 233–303 | 182 | 68 | yes |
| Sonic 3.5 | Cartesia | — | 254 | 223–322 | 130 | 124 | yes |
| SpaceXAI TTS | SpaceXAI | — | 257 | 220–377 | 203 | 56 | yes |
| Sonic 3.6 | Cartesia | — | 264 | 211–346 | 123 | 141 | yes |
| Fish Audio S2.1 Pro (Oct 2026) | Fish Audio | — | 265 | 192–375 | 249 | 4 | yes |
| Flux TTS | Deepgram | — | 285 | 186–555 | 219 | 58 | yes |
| Gemini 3.8 Flash-Lite TTS | Google | — | 293 | 265–357 | 281 | 6 | yes |
| Soniox TTS Real-Time v2 | Soniox | — | 301 | 274–344 | 225 | 78 | yes |
| Speech-02-HD | MiniMax | — | 355 | 301–488 | 292 | 36 | yes |
| Sonic 3 | Cartesia | — | 376 | 236–756 | 143 | 222 | yes |
| Polly Standard | Telnyx | — | 383 | 260–744 | 311 | 61 | no |
| Breeze TTS 2 | BreezeBlue | open, NOT commercial | 390 | 289–818 | 365 | 18 | yes |
| Async Flash v1.0 | async | — | 401 | 242–634 | 122 | 269 | yes |
| Lightning v3.1 | Smallest.ai | — | 406 | 382–551 | 377 | 22 | yes |
| Speech-02-Turbo | MiniMax | — | 411 | 288–461 | 262 | 133 | yes |
| Neural2 | Google | — | 413 | 191–1301 | 281 | 94 | no |
| Speech 2.8 Turbo | MiniMax | — | 419 | 382–446 | 258 | 160 | yes |
| Speech 2.6 Turbo | MiniMax | — | 420 | 371–478 | 263 | 156 | yes |
| Azure Dragon HD Omni | Microsoft Azure | — | 433 | 352–686 | 254 | 142 | yes |
| Speech 2.6 HD | MiniMax | — | 449 | 400–503 | 293 | 153 | yes |
| Speech 2.8 HD | MiniMax | — | 459 | 422–512 | 287 | 169 | yes |
| Async Flash v1.5 | async | — | 477 | 325–648 | 277 | 200 | yes |
| Mistral Voxtral 3 TTS | Mistral | — | 529 | 406–725 | 495 | 40 | yes |
| GPT-Realtime-2 | OpenAI | — | 530 | 441–859 | 505 | 12 | yes |
| Standard | Google | — | 585 | 354–1985 | 487 | 96 | no |
| Gemini 3.8 Flash TTS | Google | — | 605 | 545–749 | 579 | 6 | yes |
| Voxtral TTS | Mistral | open, NOT commercial | 636 | 522–857 | 560 | 70 | yes |
| WaveNet | Google | — | 637 | 346–2120 | 548 | 96 | no |
| Polly Neural | Telnyx | — | 642 | 385–1180 | 483 | 169 | no |
| Qwen3 TTS Flash | Alibaba Cloud | — | 645 | 531–891 | 549 | 92 | yes |
| T2A-01-Turbo | MiniMax | — | 656 | 497–898 | 507 | 116 | yes |
| T2A-01-HD | MiniMax | — | 680 | 502–860 | 631 | 42 | yes |
| Async Pro v1.0 | async | — | 740 | 579–967 | 301 | 426 | yes |
| MAI-Voice-1 | Microsoft Azure | — | 827 | 749–957 | 807 | 20 | yes |
| Kokoro 82M v1.0 | DeepInfra | open, commercial | 853 | 542–1870 | 581 | 266 | no |
| Gemini 3.1 Flash TTS | Google | — | 1018 | 881–1096 | 741 | 280 | yes |
| Speech 2.8 Turbo | Telnyx | — | 1041 | 552–2131 | 848 | 201 | no |
| Kokoro 82M v1.0 | Telnyx | open, commercial | 1442 | 864–2686 | 1089 | 354 | no |
| StepAudio 3 TTS | StepFun | — | 1500 | 894–5030 | 1337 | 179 | no |
| TTS-1 | OpenAI | — | 1545 | 979–2256 | 1492 | 23 | yes |
| Studio | Google | — | 1552 | 179–1854 | 1437 | 120 | no |
| Chirp 3: HD | Google | — | 1565 | 648–4974 | 1110 | 340 | no |
| Kokoro 82M v1.0 | Replicate | open, commercial | 1637 | 995–8983 | 1333 | 283 | no |
| Polly Long-Form | Amazon Bedrock | — | 1709 | 1368–2158 | 1284 | 342 | yes |
| Journey | Google | — | 2248 | 679–8244 | 2189 | 62 | no |
| MiMo-V2.5-TTS | DeepInfra | — | 2258 | 1992–2499 | 2170 | 81 | yes |
| TTS-1 HD | OpenAI | — | 2419 | 1772–3329 | 2401 | 20 | yes |
| Speech 2.6 | Hithink | — | 2729 | 1127–10011 | 2631 | 60 | no |
| Step TTS 2 (Mar 2026) | StepFun | — | 2971 | 1222–11483 | 2924 | 46 | no |
| StepAudio 2.5 TTS (Aug 2026) | StepFun | — | 3348 | 1894–11929 | 3126 | 230 | no |
| StepAudio 2.5 TTS | StepFun | — | 3509 | 1906–10855 | 3355 | 169 | no |
| Ming-3.0-tts | Ant Group | open, commercial | 3749 | 1568–11720 | 3586 | 157 | no |
| Gemini 2.5 Flash TTS (Dec 2025) | Google | — | 6575 | 1901–15475 | 6268 | 270 | no |
| Gemini 2.5 Pro (Dec 2025) | Google | — | 12808 | 2980–29595 | 12537 | 263 | no |

- Throughput on the same APIs, median input characters synthesised per second on a prompt of about 500 characters (open-weights rows and a few references) — [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/models):

| Model | API host measured | AA open flag | Median input chars / s |
|---|---|---|---|
| Polly Neural | Amazon Bedrock | — | 991.1 |
| Polly Neural | Telnyx | — | 638.8 |
| Kokoro 82M v1.0 | DeepInfra | open, commercial | 380.4 |
| Simba 3.5 | SpeechifyAI | — | 250.9 |
| Realtime TTS-2 Flash | Inworld | — | 240.1 |
| Kokoro 82M v1.0 | Replicate | open, commercial | 218.1 |
| Sonic 3.6 | Cartesia | — | 205.4 |
| Kokoro 82M v1.0 | Telnyx | open, commercial | 197.1 |
| Sonic 3.5 | Cartesia | — | 188.6 |
| TTS-1 | OpenAI | — | 182.9 |
| Lightning V3.1 Pro (Oct 2026) | Smallest.ai | — | 154.9 |
| Lightning V3.1 Pro (Oct 2026) | Smallest.ai | — | 154.2 |
| Sonic 3 | Cartesia | — | 143.9 |
| Fish Audio S2 Pro | Fish Audio | open, NOT commercial | 121.9 |
| Voxtral TTS | Mistral | open, NOT commercial | 119.5 |
| Gemini 3.8 Flash-Lite TTS | Google | — | 117.0 |
| Speech 2.8 HD | MiniMax | — | 110.8 |
| Fish Audio Drama 3 Preview | Fish Audio | open, NOT commercial | 104.7 |
| TTS-1 HD | OpenAI | — | 102.4 |
| Fish Audio Drama 3 | Fish Audio | open, NOT commercial | 95.3 |
| Realtime TTS-2 | Inworld | — | 85.8 |
| Higgs Audio V3 TTS | Boson AI | open, NOT commercial | 69.6 |
| Gemini 3.8 Flash TTS | Google | — | 64.6 |
| Breeze TTS 2 | BreezeBlue | open, NOT commercial | 55.5 |
| Ming-3.0-tts | Ant Group | open, commercial | 49.8 |
| Gradium TTS (Oct 2026) | Gradium | — | 42.1 |
| XTTS v2 | Replicate | open, NOT commercial | 32.3 |
| Flux TTS | Deepgram | — | 20.8 |
| OpenVoice v2 | Replicate | open, commercial | 9.6 |
| StyleTTS 2 | Replicate | open, commercial | 2.6 |
| MetaVoice v1 | Replicate | open, commercial | 2.5 |

#### Hugging Face Open TTS Leaderboard: streaming time to first audio on GPU (in-process, batch 1)

- 41 rows; 24 have a true streaming API and an H200 measurement, and 22 of those 24 have a median first chunk under 100 ms (the exceptions are Ming-3.0-tts at 148.7 ms and the leaderboard's default backend for Qwen3-TTS-12Hz-1.7B-CustomVoice, which uses the faster-qwen3-tts package, at 279.6 ms; the same model reaches 15.1–17.9 ms under the audio.cpp and photon runtimes). A dash in "true streaming API" means the model produces audio a sentence at a time rather than chunk by chunk (for example Kokoro). The runtime in brackets is a third-party engine (audio.cpp, photon, GGUF) rather than the backend the leaderboard uses by default for that model. Licences are joined from the quality tab — [Open TTS Leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard):

| Model (runtime) | H200 TTFA p50 / p95 ms | H200 streaming RTFx | A100 TTFA p50 / p95 ms | A100 streaming RTFx | True streaming API | Licence (from quality tab) | Leaderboard footnote |
|---|---|---|---|---|---|---|---|
| Zyphra/ZONOS3-Mini | 9.8 / 11.1 | 17.00 | 12.1 / 13.7 | 14.10 | ✅ | apache-2.0 | Streams via TTSLLM.generate_stream (GPU) or the ggml server (CPU), conditioned on a speak… |
| kyutai/pocket-tts (audio.cpp) | 12.4 / 17.0 | 16.79 | 28.5 / 31.5 | 10.34 | ✅ | cc-by-4.0 | https://github.com/0xShug0/audio.cpp |
| Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice (audio.cpp) | 15.1 / 17.4 | 8.86 | 22.0 / 25.8 | 6.09 | ✅ | apache 2.0 | https://github.com/0xShug0/audio.cpp |
| Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice (photon) | 17.9 / 18.3 | 17.10 | 33.1 / 34.3 | 9.36 | ✅ | apache 2.0 | https://moondream.ai/blog/photon-can-now-speak |
| Serveurperso/Qwen3-TTS-GGUF | 14.8 / 19.7 | 8.94 | 20.9 / 25.1 | 5.83 | ✅ | not on quality tab | 1.7B, chunk_size=12, quant=BF16 |
| LiquidAI/LFM2.5-Audio-1.5B (audio.cpp) | 18.1 / 20.9 | 11.53 | 26.6 / 28.7 | 8.76 | ✅ | custom | https://github.com/0xShug0/audio.cpp |
| maya-research/maya2-native | 14.3 / 24.5 | 7.44 | 19.1 / 20.5 | 5.45 | ✅ | apache-2.0 | — |
| Qwen/Qwen3-TTS-12Hz-0.6B-CustomVoice (photon) | 27.3 / 28.0 | 18.68 | 45.2 / 50.7 | 11.13 | ✅ | not on quality tab | https://moondream.ai/blog/photon-can-now-speak |
| microsoft/VibeVoice-1.5B (audio.cpp) | 25.9 / 28.2 | 6.62 | 37.0 / 41.0 | 4.34 | ✅ | not on quality tab | https://github.com/0xShug0/audio.cpp |
| BreezeBlue/Breeze-TTS-2 | 32.8 / 33.6 | 3.25 | 44.1 / 46.5 | 2.49 | ✅ | custom | — |
| kyutai/pocket-tts | 31.2 / 36.8 | 10.12 | 41.0 / 44.0 | 6.49 | ✅ | cc-by-4.0 | — |
| LiquidAI/LFM3-Audio-2B | 37.3 / 42.5 | 2.67 | 60.5 / 79.6 | 1.30 | ✅ | custom | — |
| openbmb/VoxCPM2 (audio.cpp) | 38.6 / 42.5 | 6.11 | 50.4 / 56.1 | 4.59 | ✅ | apache 2.0 | https://github.com/0xShug0/audio.cpp |
| fishaudio/s2-pro (audio.cpp) | 42.0 / 46.5 | 2.11 | 62.5 / 71.9 | 1.43 | ✅ | not on quality tab | https://github.com/0xShug0/audio.cpp |
| BreezeBlue/Breeze-TTS-2 (audio.cpp) | 41.4 / 48.1 | 3.22 | 56.9 / 68.8 | 2.22 | ✅ | custom | https://github.com/0xShug0/audio.cpp |
| spybyscript/scyllasband | 38.8 / 49.9 | 78.01 | 53.6 / 69.1 | 61.04 | — | apache-2.0 | — |
| mistralai/Voxtral-4B-TTS-2603 (audio.cpp) | 49.9 / 52.4 | 9.46 | 78.6 / 82.0 | 6.17 | ✅ | cc-by-nc-4.0 | https://github.com/0xShug0/audio.cpp |
| microsoft/VibeVoice-Realtime-0.5B | 48.8 / 58.9 | 2.90 | 79.6 / 91.4 | 1.60 | ✅ | mit | — |
| LiquidAI/LFM2.5-Audio-1.5B | 58.4 / 66.0 | 1.97 | 97.3 / 99.7 | 1.24 | ✅ | custom | — |
| mistralai/Voxtral-4B-TTS-2603 | 67.4 / 73.5 | 9.71 | 115.5 / 120.5 | 5.64 | ✅ | cc-by-nc-4.0 | — |
| owensong/Inflect-Micro-v2 | 58.6 / 80.0 | 100.52 | 66.7 / 88.6 | 84.78 | — | apache 2.0 | — |
| bosonai/higgs-tts-3-4b | 89.3 / 93.0 | 8.02 | 155.6 / 164.3 | 4.23 | ✅ | custom | — |
| fishaudio/drama-3 | 90.3 / 95.3 | 7.71 | not run | — | ✅ | custom | 35B parameters, 3B active per token |
| hexgrad/Kokoro-82M (photon) | 74.3 / 103.6 | 48.79 | 77.8 / 123.6 | 50.68 | — | apache 2.0 | https://moondream.ai/blog/photon-can-now-speak |
| openbmb/VoxCPM2 | 94.1 / 107.5 | 1.70 | 157.5 / 159.7 | 1.04 | ✅ | apache 2.0 | — |
| hexgrad/Kokoro-82M | 88.5 / 117.1 | 47.78 | 102.7 / 130.6 | 38.87 | — | apache 2.0 | — |
| inclusionAI/Ming-3.0-tts-0.5B | 148.7 / 157.3 | 1.12 | 254.3 / 261.6 | 0.66 | ✅ | mit | — |
| owensong/Inflect-Mini-v3 | 120.2 / 211.7 | 48.83 | 143.8 / 262.3 | 39.07 | — | apache-2.0 | — |
| software-mansion/Reverb-TTS | 208.7 / 246.8 | 26.31 | 333.3 / 356.8 | 17.21 | — | cc-by-nc-4.0 | — |
| Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice | 279.6 / 302.3 | 3.52 | 389.0 / 395.7 | 2.71 | ✅ | apache 2.0 | Using faster-qwen3-tts: https://github.com/andimarafioti/faster-qwen3-tts |
| k2-fsa/OmniVoice (audio.cpp) | 272.5 / 653.5 | 16.36 | 397.8 / 898.5 | 11.60 | — | cc-by-nc | https://github.com/0xShug0/audio.cpp |
| facebook/seamless-m4t-v2-large | 510.7 / 814.1 | 9.08 | 898.8 / 1562.9 | 4.98 | — | cc-by-nc-4.0 | — |
| bgub/pokka (Mini) | not run | — | 5.1 / 11.9 | 112.68 | ✅ | apache-2.0 | — |
| TEQUILA123/suxin-light | not run | — | 16.3 / 17.3 | 179.26 | — | mit | English TTFA evaluated on CPU (cpu-upgrade with 1 thread) and GPU (A100). |
| bgub/pokka | not run | — | 13.5 / 24.6 | 46.93 | ✅ | apache-2.0 | — |
| drmhse/nano-edge-tts-standalone | not run | — | 23.1 / 35.0 | 106.39 | ✅ | apache-2.0 | v2.3. Streaming TTFA on A100 and CPU. |
| sahilmahendrakar/Paradee-8M-v1.3 | not run | — | 93.4 / 109.2 | 43.72 | — | apache-2.0 | — |
| Edge0/Audio8-TTS-Realistic-Air (llama.cpp) | not run | — | 548.2 / 606.9 | 1.03 | ✅ | not on quality tab | Streaming TTFA through Edge0's llama.cpp server (https://github.com/Edge0-AI/Audio8_TTS/b… |
| Supertone/supertonic-3 (audio.cpp) | not run | — | 600.1 / 1813.6 | 8.12 | — | Open RAIL-M | https://github.com/0xShug0/audio.cpp |
| Supertone/supertonic-3 | not run | — | 1911.3 / 2051.8 | 3.17 | — | Open RAIL-M | — |
| FunAudioLLM/Fun-CosyVoice3-0.5B-2512 (RL) | not run | — | 2565.7 / 8039.2 | 1.46 | ✅ | cc-by-4.0 | — |

#### nineninesix WebSocket benchmark (vendor-run; first audio byte, 18 August 2026)

- Each vendor at its lowest-latency documented setting, stock voices, raw 22.05 kHz PCM — [nineninesix WebSocket post](https://www.nineninesix.ai/blog/tts-latency-benchmark-websocket-2026):

| Model | Median time to first audio byte, ms: short (~40 chars) / medium (~140) / long (~360) | 95th percentile, ms | Median end-to-end time for the whole utterance, ms: short / medium / long |
|---|---|---|---|
| Gepard 1.0 (hosted API) | 49.4 / 50.1 / 49.9 | 55.4 / 52.4 / 69.8 | 143.9 / 307.9 / 674 |
| Cartesia Sonic 3.5 | 102.2 / 94.5 / 122.6 | not recorded | 345.6 / 876.8 / 2,207 |
| ElevenLabs eleven_flash_v2_5 | 175.2 / 185.1 / 186.5 | not recorded | 217.2 / 326.0 / 666 |
| Gradium (default model) | 218.6 / 218.3 / 219.9 | not recorded | 1,044.3 / 2,722.0 / 6,403 |

- Over HTTP streaming instead of WebSocket, Gepard's first byte took 112–126 ms — [nineninesix WebSocket post](https://www.nineninesix.ai/blog/tts-latency-benchmark-websocket-2026)
- The vendor's own caveats: "Time to first byte is not time to first sound… measured to the first audible sample, our ranking is not first"; Gepard sends a few large chunks, so barge-in responsiveness is a separate question; and counting connection setup narrows its lead over Cartesia — [nineninesix WebSocket post](https://www.nineninesix.ai/blog/tts-latency-benchmark-websocket-2026)

#### nineninesix run of Coval's harness (vendor-run; first audible sample, 25 August 2026)

- Gepard 1.0 production API: TTFA 68.7 ms median, 85.8 ms p90, 104.8 ms worst case, 20.5 ms leading silence, WER 5.23%, 30 samples, no errors. The post decomposes 68.7 ms into 48.6 ms server compute plus 20.5 ms silence, says production serves this from a single RTX 4090, and estimates about 53 ms on a data-centre Blackwell GPU — [nineninesix Coval post](https://www.nineninesix.ai/blog/gepard-coval-tts-leaderboard)
- The clock starts once the WebSocket is open; the post says "a caller who opens a fresh connection for every turn pays roughly 150 ms more" — [nineninesix Coval post](https://www.nineninesix.ai/blog/gepard-coval-tts-leaderboard)
- The post states that its figures "are not a position on Coval's board": 30 samples against roughly 3,350 per published row. Re-scoring changed Gepard's WER from 4.57% (whisper-1) to 2.41% (gpt-4o-transcribe), which the vendor attributes to clock-time formatting. It also reports that an intermediate build had a 52.9 ms first chunk but 289 ms of leading silence, 382 ms perceived — [nineninesix Coval post](https://www.nineninesix.ai/blog/gepard-coval-tts-leaderboard)
- Rows the post copied from Coval's board on 25 August 2026 (old dataset and normaliser; TTFA p50 / p90 / leading silence in ms, WER) — [nineninesix Coval post](https://www.nineninesix.ai/blog/gepard-coval-tts-leaderboard):

| Model | TTFA p50 | p90 | Leading silence | WER |
|---|---|---|---|---|
| nineninesix/gepard-1.0 (vendor's own run, us-west-1) | 68.7 | 85.8 | 20.5 | 5.23% |
| fluxions/vui (Apache 2.0) | 102 | 144 | 21 | 6.20% |
| palabra/palabra-tts-v1 | 105 | 132 | 1 | 5.96% |
| inworld/inworld-tts-2-flash | 111 | 156 | 48 | 4.81% |
| inworld/inworld-tts-2 | 162 | 210 | 55 | 4.65% |
| lmnt/blizzard | 218 | 339 | 59 | 7.72% |
| soniox/tts-rt-v2 | 228 | 253 | 77 | 3.94% |
| soniox/tts-rt-v1 | 229 | 261 | 75 | 3.72% |
| rime/mistv3 | 253 | 273 | 134 | 5.86% |
| cartesia/sonic-3.5 | 272 | 328 | 131 | 5.89% |
| deepgram/aura-2-thalia-en | 288 | 503 | 148 | 5.48% |
| google/chirp-3-hd | 494 | 807 | 344 | 5.11% |
| murf/falcon-2 | 557 | 673 | 458 | 5.37% |
| openai/gpt-4o-mini-tts | 778 | 2,854 | 33 | 4.81% |

#### Picovoice (vendor-run; LLM first token to first speech byte; on-device engines on CPU)

- First token to speech (FTTS), voice assistant response time (VART), peak memory and CPU core-hour ratio (core-hours needed to synthesise one hour of audio; below 1.0 means faster than real time on one core). Engines that need the complete text before they start are penalised by design. The two starred values are shown capped at 4,000 ms in the page's charts. The page's prose gives ratios that do not match its own chart (for example "the closest alternative, Pocket-TTS, requires more than 2.3× the resources" of Orca, against 0.37 and 0.065 in the chart, where Piper at 0.35 is closer still); the chart values are used here — [Picovoice docs](https://picovoice.ai/docs/benchmark/tts/); [Picovoice repository](https://github.com/Picovoice/tts-latency-benchmark):

| Engine | FTTS ms | VART ms | Peak RAM | CPU core-hour ratio |
|---|---|---|---|---|
| Picovoice Orca (benchmark author's product) | 106 | 209 | 41 MB | 0.065 |
| ElevenLabs, streaming text input | 335 | 504 | cloud | cloud |
| ElevenLabs | 1,470 | 1,548 | cloud | cloud |
| Amazon Polly | 1,540 | 1,614 | cloud | cloud |
| Azure TTS | 1,580 | 1,656 | cloud | cloud |
| eSpeak-NG | 1,614 | 1,717 | not recorded | not recorded |
| Soprano | 1,702 | 1,813 | 700 MB | 4.1 |
| **Pocket TTS** | 1,713 | 1,812 | 610 MB | 0.37 |
| **Piper** | 1,720 | 1,830 | 2.6 GB | 0.35 |
| Supertonic TTS 2 | 2,612 | 2,717 | 450 MB | 0.52 |
| OpenAI TTS | 2,850 | 2,925 | cloud | cloud |
| **NeuTTS Nano (Q4 GGUF)** | 2,952 | 3,059 | 2.1 GB | 7.3 |
| **Kokoro** | 3,658 | 3,764 | 1.9 GB | 1.3 |
| Kitten TTS Nano 0.8 (INT8) | 10,483* | 10,587* | 320 MB | 3.1 |
| **Chatterbox Turbo** | 48,281* | 48,401* | 7.5 GB | 13.4 |

#### Vendor latency claims not measured by a third party

- Inworld's documentation gives "P90 time to first audio byte, measured server-side — excludes network latency": 100 ms for `inworld-tts-2` and 20 ms for `inworld-tts-2-flash` — [Inworld docs](https://docs.inworld.ai/tts/tts-models.md); independent network measurements of the same models are 171.4 ms and 51.5 ms median TTFA on Coval — [Coval latency API](https://benchmarks-api-6wxgp27p2a-ue.a.run.app/v3/tts/latency?window=7d)
- Cartesia's product page claims "first audio in under 90ms" and "sub-90ms model latency" for Sonic, without stating where the clock starts and stops — [Cartesia Sonic page](https://cartesia.ai/sonic); independent measurements of Sonic 3.6 are 290.4 ms median to the first audible sample on Coval (141 ms of it leading silence), 264 ms on Artificial Analysis (first chunk at 123 ms) and 101 ms on Vapi's streaming bench — [Coval latency API](https://benchmarks-api-6wxgp27p2a-ue.a.run.app/v3/tts/latency?window=7d); [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/models); [Vapi page](https://humannessindex.vapi.ai/)
- Smallest.ai's documentation gives about 200 ms time to first byte for Lightning v3.1 Pro at "40 concurrent requests, WebSocket streaming, dedicated Pro pool" and 3.3× real time on an NVIDIA L40S — [Smallest.ai docs](https://docs.smallest.ai/models/text-to-speech/benchmarks/latency.md); Coval measures 237.5 ms median TTFA for the same model — [Coval latency API](https://benchmarks-api-6wxgp27p2a-ue.a.run.app/v3/tts/latency?window=7d)
- Kyutai's Pocket TTS repository claims "~200ms to get the first audio chunk" on CPU — [Pocket TTS repository](https://github.com/kyutai-labs/pocket-tts); the leaderboard measures 125.9 ms median on 8 vCPUs — [Open TTS Leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard)
- The Gepard model card claims "~25× real time on a single RTX 5090, with first audio chunk (TTFA) in ~50 ms", and the vendor's vLLM post gives a single-stream time to first audio of 46 ms over SSE on a "server-class GPU" — [Gepard 1.0 model card](https://huggingface.co/nineninesix/gepard-1.0); [nineninesix vLLM post](https://www.nineninesix.ai/blog/why-gepard-runs-on-vllm)
- The technical report identifies both set-ups. The RTX 5090 figure is an uncontrolled single-stream sanity run on a rented card (RTF about 0.040, TTFA about 0.032 s). The 46 ms figure is the single-stream row of the controlled test on a 96 GB RTX PRO 6000 Blackwell over localhost. In that test, when all streams start at once, time to first audio delta is 0.046 s at 1 stream, 0.157 s at 32 (p90 0.280 s), 0.342 s at 128 (p90 0.607 s) and 0.716 s at 256 (p90 0.956 s); the full table is in section 4 — [Gepard technical report](https://arxiv.org/abs/2609.04222)
- The Qwen3-TTS report's own streaming table (internal vLLM deployment on "a single typical computational resource", hardware not named) gives first-packet latency and RTF at 1 / 3 / 6 concurrent streams: 12Hz-1.7B 101 / 195 / 333 ms (RTF 0.313 / 0.363 / 0.463); 12Hz-0.6B 97 / 179 / 299 ms (RTF 0.288 / 0.338 / 0.434); 25Hz-1.7B 150 / 284 / 523 ms (RTF 0.253 / 0.394 / 0.725); 25Hz-0.6B 138 / 260 / 481 ms. Later third-party engines are several times faster (section 4) — [Qwen3-TTS report](https://arxiv.org/html/2601.15621)

### Inferences
- First-byte and first-audible latency differ by 100–350 ms for several commercial systems, because the first chunk starts with silence: Cartesia Sonic 3.6 delivers its first chunk in 123 ms but is audible at 264 ms on Artificial Analysis, and Google Chirp 3 HD carries 352 ms of leading silence on Coval. A first-byte claim, including Gepard's 46–50 ms, is a lower bound on what the caller perceives.
- Gepard's vendor-measured 68.7 ms would rank sixth against today's Coval board (behind Palabra 31.8, Deepdub 43.6, Gradium 48.6, Inworld TTS-2 Flash 51.5 and Rime Coda 65.0), not first as it did against the August board. This comparison mixes dates, datasets, regions and sample sizes, so it only shows that the post's "Lower than everything published" framing has expired.
- The Hugging Face streaming numbers exclude network and queueing. They are the right reference for a self-hosted Pipecat deployment where TTS runs next to the agent at low load; the Coval and Artificial Analysis numbers are the right reference for a hosted API. A self-hosted open model with a 15–50 ms first chunk is in the range of the four fastest APIs on Coval (32–52 ms to first audible sample) and ahead of all the others, before its own leading silence and any network hop are added.
- An open-weight model served by a third party already sits in the top quarter of an independent network-latency board: `nari/qwen3-tts-fast` at 76.5 ms median TTFA is ahead of ElevenLabs v4 Turbo (186.6 ms), ElevenLabs Flash v2.5 (227.5 ms) and Cartesia Sonic 3.6 (290.4 ms), with comparable WER (1.65% against 1.53%, 1.71% and 1.32%).
- Single-stream figures hide the number that matters for capacity planning. In the vendor's own burst test Gepard's median time to first audio delta triples from 46 ms to 157 ms between 1 and 32 streams and reaches 342 ms at 128, the top of the range its blog recommends for live calls. A burst is the worst case, but those are the published figures; the blog's "keep time to first audio at 50 ms" for the 64–128 band is not supported by the report.
- Kokoro's 88.5 ms on an H200 is the time to synthesise a whole first sentence, which stays low only because Kokoro runs about 48 times faster than real time there; on CPU the same design costs 852 ms. It is real-time on GPU but not a streaming model.
- Picovoice's result is mostly about streamed text input, not model speed: engines that wait for the full LLM response take about 1.5–3.7 s regardless of how fast they synthesise. In Pipecat the same effect is controlled by sentence aggregation before TTS, so the benchmark is a warning about pipeline design more than a ranking of models.

### Gaps
- No third party has measured Gepard's latency. The vendor's figures are first-byte or first-delta times, plus one 30-sample first-audible run; no figure exists for first-audible latency under concurrency. KaniTTS has no latency benchmark, only a real-time-factor claim on its card.
- Artificial Analysis has no latency rows for ElevenLabs or Hume, so the best-ranked commercial voices on its arena cannot be compared on its own latency test; Coval covers ElevenLabs v4 Turbo and Flash v2.5 but not Eleven v4 or v3.
- Cartesia's page does not define its "under 90ms" (region, load, first byte or first audible sample), and a figure of about 40 ms quoted by secondary pages for a Turbo variant was not found on a primary page.
- An NVIDIA claim of 78 ms time to first byte for Magpie on an A100 at single-stream load appeared in a search excerpt and was not opened or verified.
- The Vapi latency definition (first byte or first audible sample) is not stated precisely in the README; the pipeline folder calls it a "TTFB bench".
- Latency under barge-in (how fast a model stops and restarts) is not measured by any benchmark found.

## 4. Throughput benchmarks: real-time factor under concurrency, streams per GPU, and CPU-only performance

### Takeaway
The broadest concurrency curves not published by a model vendor are the vLLM-Omni ones (six model families on one H200): with a preset voice, Qwen3-TTS holds a 29 ms median time to first packet at 64 concurrent streams (612 audio-seconds per second) on one H200 after optimisation, while CosyVoice 3 and Fish S2 Pro degrade to 1.7–2.2 s. Gepard's headline of about 204× real time across 256 streams on one GPU is vendor-reported, and the vendor's own table shows each stream running slower than real time at that load (RTF 1.21) with 0.72 s to first audio; on CPU, Phonon 31M (Apache-2.0) streams a first chunk in 19.5 ms and Pocket TTS in 126 ms, while Kokoro takes about 850 ms because it does not stream.

### Cited Findings

#### Benchmark records

| Source | Run by (independent or vendor) | What is measured | Hardware and load | Date |
|---|---|---|---|---|
| vLLM-Omni technical report (arXiv 2610.09307, Table 8) | The vLLM project (serving-engine developers; not a TTS model vendor). | Median time to first packet (TTFP), median real-time factor and audio-seconds generated per wall-second, default against optimised configuration; medians over three repetitions. | H200; closed-loop load that "keeps up to C requests in flight"; Seed-TTS English texts. Qwen3-TTS default is a two-stage pipeline on two GPUs and its optimised profile a fused single stage on one GPU; CosyVoice 3, Higgs, Fish S2 Pro and MOSS use one GPU in both; Voxtral uses its default two-GPU recipe. Cloning rows assume the reference clip is already cached. | v1, 7 October 2026 |
| vLLM blog on TTS serving | The vLLM project. | TTFP percentiles for Qwen3-TTS voice cloning in a warm sweep. | Two H20 GPUs. | 23 June 2026 |
| Baseten Qwen3-TTS post | Baseten, an inference host. Hosting vendor. | Characters per second, RTF, time to first audio and price per million characters against concurrent streams. | One H100 replica (list price $6.50 per hour), vLLM-Omni, mixed prompts of 20–500 characters. | 14 May 2026 |
| Magni engine post | Magni, an inference-engine vendor. Vendor-run. | Audio-seconds per second and first-audio time for Qwen3-TTS-12Hz-1.7B-Base against vLLM-Omni 0.34.0 and sglang-omni. | One H100 80 GB, 1 to 512 clients, 300 LibriSpeech text and voice pairs with voices pre-cached, mean of two runs. | 22 December 2026 |
| Gepard technical report, nineninesix vLLM post and Gepard model card | nineninesix. Vendor-run. | Per-stream RTF and time to first audio delta at 1, 32, 128 and 256 simultaneous streams; aggregate real-time multiple. | AWS g7e.2xlarge with a 96 GB RTX PRO 6000 Blackwell, SSE over localhost, all streams started at once (report); "server-class GPU" (post); RTX 5090 (card). | Post 13 August 2026; report v1 (arXiv 2609.04222) |
| Hugging Face Open TTS Leaderboard | Hugging Face audio team. Independent. | RTFx (audio seconds per compute second) at batch 32 on an H200 in the quality tab; streaming RTFx at batch 1 on H200, A100 and 8 vCPUs. | As stated. | v1.11.1, 23 December 2026 |
| VoiceHub Arena | Individual maintainer. Independent. | RTF, whole-utterance latency and peak VRAM for reference implementations at batch 1. | One A100. | 15 September 2026 |

- Sources for the records: [vLLM-Omni report](https://arxiv.org/abs/2610.09307); [vLLM blog](https://vllm.ai/blog/2026-06-23-vllm-omni-tts); [Baseten post](https://www.baseten.co/blog/cost-efficient-high-performance-qwen3-tts); [Magni post](https://www.magnihq.com/blog/we-made-one-gpu-generate-nearly-19-minutes-of-audio-a-second); [Gepard technical report](https://arxiv.org/abs/2609.04222); [nineninesix vLLM post](https://www.nineninesix.ai/blog/why-gepard-runs-on-vllm); [Gepard 1.0 model card](https://huggingface.co/nineninesix/gepard-1.0); [Open TTS Leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard); [VoiceHub Arena](https://huggingface.co/spaces/VoiceHub/voicehub-arena).

#### vLLM-Omni: time to first packet and throughput against concurrency (H200)

- Table 8 of the report, complete (28 rows). "Default" is each model's stock vLLM-Omni recipe and "optimised" the report's tuned profile. The last column is computed here (optimised audio-seconds per second divided by C): a value above 1 means every stream is still generated faster than it is played — [vLLM-Omni report](https://arxiv.org/abs/2610.09307):

| Model (mode) | Concurrency C | Median TTFP ms, default | Median TTFP ms, optimised | Median RTF, default | Median RTF, optimised | Audio-s per wall-s, default | Audio-s per wall-s, optimised | Optimised throughput ÷ C (computed here) |
|---|---|---|---|---|---|---|---|---|
| Qwen3-TTS Base (voice cloning) | 1 | 37.7 | 24.9 | 0.080 | 0.067 | 12.5 | 15.0 | 15.0× |
| Qwen3-TTS Base (voice cloning) | 8 | 48.6 | 30.8 | 0.095 | 0.077 | 80.5 | 99.5 | 12.4× |
| Qwen3-TTS Base (voice cloning) | 16 | 72.6 | 37.2 | 0.119 | 0.089 | 126.6 | 169.2 | 10.6× |
| Qwen3-TTS Base (voice cloning) | 64 | 552.8 | 220.9 | 0.347 | 0.198 | 170.4 | 282.1 | 4.4× |
| Qwen3-TTS CustomVoice (preset voice) | 1 | 21.5 | 15.3 | 0.085 | 0.064 | 11.9 | 15.6 | 15.6× |
| Qwen3-TTS CustomVoice (preset voice) | 8 | 26.6 | 20.3 | 0.095 | 0.068 | 81.1 | 111.6 | 13.9× |
| Qwen3-TTS CustomVoice (preset voice) | 16 | 29.7 | 21.8 | 0.108 | 0.073 | 138.0 | 199.9 | 12.5× |
| Qwen3-TTS CustomVoice (preset voice) | 64 | 121.3 | 29.1 | 0.247 | 0.100 | 234.6 | 612.1 | 9.6× |
| Qwen3-TTS CustomVoice (voice design) | 1 | 22.2 | 16.8 | 0.086 | 0.065 | 11.6 | 15.4 | 15.4× |
| Qwen3-TTS CustomVoice (voice design) | 8 | 29.9 | 21.6 | 0.102 | 0.071 | 74.4 | 104.7 | 13.1× |
| CosyVoice 3 (voice cloning) | 1 | 445.9 | 325.8 | 0.250 | 0.067 | 4.0 | 14.8 | 14.8× |
| CosyVoice 3 (voice cloning) | 8 | 3,324.9 | 529.1 | 1.657 | 0.129 | 4.7 | 58.4 | 7.3× |
| CosyVoice 3 (voice cloning) | 16 | 6,974.5 | 746.9 | 3.265 | 0.205 | 4.8 | 77.1 | 4.8× |
| CosyVoice 3 (voice cloning) | 64 | 51,145.9 | 1,673.8 | 11.450 | 0.608 | 4.9 | 78.4 | 1.2× |
| Higgs Audio v3 | 1 | 216.2 | 79.6 | 0.450 | 0.121 | 2.2 | 8.3 | 8.3× |
| Higgs Audio v3 | 8 | 246.0 | 83.4 | 0.496 | 0.121 | 15.6 | 61.6 | 7.7× |
| Higgs Audio v3 | 16 | 261.7 | 89.1 | 0.520 | 0.128 | 29.1 | 114.9 | 7.2× |
| Higgs Audio v3 | 64 | 7,208.8 | 148.2 | 1.879 | 0.175 | 29.1 | 311.0 | 4.9× |
| Fish Speech S2 Pro (voice cloning) | 1 | 128.4 | 128.5 | 0.285 | 0.281 | 3.5 | 3.5 | 3.5× |
| Fish Speech S2 Pro (voice cloning) | 8 | 1,695.1 | 199.4 | 0.771 | 0.465 | 10.3 | 16.6 | 2.1× |
| Fish Speech S2 Pro (voice cloning) | 16 | 4,763.2 | 266.6 | 1.522 | 0.654 | 10.4 | 23.6 | 1.5× |
| Fish Speech S2 Pro (voice cloning) | 64 | 22,326.2 | 2,166.0 | 5.214 | 1.466 | 10.4 | 40.4 | 0.6× |
| MOSS-TTS-Local (voice cloning) | 1 | 47.0 | 27.6 | 0.087 | 0.075 | 11.5 | 13.4 | 13.4× |
| MOSS-TTS-Local (voice cloning) | 8 | 95.1 | 44.0 | 0.144 | 0.115 | 40.1 | 66.3 | 8.3× |
| MOSS-TTS-Local (voice cloning) | 16 | 140.5 | 55.1 | 0.176 | 0.145 | 88.1 | 105.7 | 6.6× |
| MOSS-TTS-Local (voice cloning) | 64 | 285.2 | 145.2 | 0.313 | 0.219 | 181.1 | 239.2 | 3.7× |
| Voxtral-4B TTS | 1 | 74.5 | no optimised profile | 0.107 | no optimised profile | 9.3 | no optimised profile | 9.3× (default) |
| Voxtral-4B TTS | 8 | 117.3 | no optimised profile | 0.180 | no optimised profile | 43.4 | no optimised profile | 5.4× (default) |

- Conditions the report attaches to the table: the load generator "keeps up to C requests in flight"; texts are Seed-TTS English; each cell is a median over three repetitions; voice-cloning rows assume the reference clip is already cached, and on a fresh server the Qwen3-TTS Base time to first packet at C=1 is about 131 ms. A Whisper check on 24 sampled outputs found the optimised profiles did not change intelligibility materially (WER optimised against default: CosyVoice 3 3.6% against 3.9%, Higgs 4.9% against 5.3%, Fish S2 Pro 3.9% against 3.6%, MOSS 3.6% against 3.9%) — [vLLM-Omni report](https://arxiv.org/abs/2610.09307)
- Earlier vLLM blog numbers for Qwen3-TTS voice cloning on two H20 GPUs: median TTFP 70.61 ms at concurrency 1, 287 ms at 8, 516 ms at 16, 634 ms at 32 and 1,051 ms at 64 — [vLLM blog](https://vllm.ai/blog/2026-06-23-vllm-omni-tts)

#### Other Qwen3-TTS serving measurements (hosting and engine vendors)

- Baseten, Qwen3-TTS on one H100 replica under vLLM-Omni (hosting vendor) — [Baseten post](https://www.baseten.co/blog/cost-efficient-high-performance-qwen3-tts):

| Concurrent streams | Characters per second | RTF p50 / p90 | Time to first audio p50 / p90, ms | Price per 1M characters at $6.50 per GPU-hour |
|---|---|---|---|---|
| 1 | 110 | 0.172 / 0.182 | 57 / 60 | $16.41 |
| 8 | 325 | 0.446 / 0.478 | 142 / 167 | $5.56 |
| 16 | 493 | 0.581 / 0.643 | 193 / 238 | $3.66 |
| 25 | 594 | 0.752 / 0.834 | 271 / 431 | $3.04 |
| 32 | 511 | 1.118 / 1.690 | 678 / 950 | $3.53 |

- Magni, Qwen3-TTS-12Hz-1.7B-Base voice cloning on one H100 80 GB (engine vendor's own comparison). Audio-seconds generated per second, Magni / vLLM-Omni 0.34.0 / sglang-omni — [Magni post](https://www.magnihq.com/blog/we-made-one-gpu-generate-nearly-19-minutes-of-audio-a-second):

| Concurrent clients | Magni | vLLM-Omni 0.34.0 | sglang-omni |
|---|---|---|---|
| 1 | 22 | 19 | 20 |
| 32 | 344 | 265 | 161 |
| 128 | 785 | 537 | 176 |
| 256 | 914 | 594 | 180 |
| 512 | 1,121 | 604 | 183 |

- Same post, at 512 clients: median first audio 0.24 s against 3.5 s for vLLM-Omni; median "time until the voice is heard" 0.63 s against 4.0 s; streams with playback gaps 3.1% against 99.9%. On an idle server the first audio with a new voice arrived in 26 and 22 ms (two runs) against 64 and 60 ms for vLLM-Omni and 34 and 33 ms for sglang-omni; with an already cached voice 11 and 10 ms against 23 and 23 ms and 23 and 24 ms — [Magni post](https://www.magnihq.com/blog/we-made-one-gpu-generate-nearly-19-minutes-of-audio-a-second)

#### Gepard and KaniTTS (vendor-reported)

- Gepard on vLLM, concurrency table from the technical report: AWS g7e.2xlarge, one 96 GB RTX PRO 6000 Blackwell, SSE over localhost, all C streams started at once, bf16, temperature 0.3, `max_num_seqs` 256, streams under 2.0 s of audio excluded. TTFB is time to first audio delta; RTF is per stream (above 1 is slower than real time); xRT is total audio seconds divided by elapsed wall time — [Gepard technical report](https://arxiv.org/abs/2609.04222):

| Simultaneous streams C | TTFB p50 / p90 / p99, s | Per-stream RTF p50 / p90 / p99 | Aggregate xRT | xRT ÷ C (computed here) |
|---|---|---|---|---|
| 1 | 0.046 / 0.046 / 0.046 | 0.067 / 0.067 / 0.067 | 15.0× | 15.0× |
| 32 | 0.157 / 0.280 / 0.304 | 0.221 / 0.273 / 0.283 | 116.1× | 3.6× |
| 128 | 0.342 / 0.607 / 0.697 | 0.710 / 0.803 / 0.853 | 168.3× | 1.3× |
| 256 | 0.716 / 0.956 / 0.990 | 1.214 / 1.372 / 1.503 | 203.9× | 0.8× |

- The report's own conclusions: per-stream RTF "crosses 1.0 between C = 128 and C = 256"; at 256 "the GPU is overloaded and a single stream slows to ≈ 1.1–1.2"; "The practical operating range for interactive serving is C ≈ 64–128; C = 256 is justified only for latency-tolerant batch processing"; a throughput-oriented configuration reaches about 224× at C = 256 "at the cost of higher TTFB". No row is published for C = 64 — [Gepard technical report](https://arxiv.org/abs/2609.04222)
- The vendor's open server (`gepard-vllm`) ships the benchmarked streaming settings as defaults: up to 256 concurrent streams (`TTS_MAX_NUM_SEQS`), a first chunk of 10 codec frames ("lower = lower TTFB") and steady-state chunks of 86 frames, on a codec that runs at about 21.5 frames per second. Its hardware note says the server targets "Hopper (H100) and Blackwell (B200 / RTX 50-series) class chips" and that at the default memory setting "the engine reserves ~80 GB of VRAM". It also states that Pipecat and LiveKit "aggregate the LLM stream to sentences before sending" and that "prosody resets at sentence boundaries" — [gepard-vllm README](https://github.com/nineninesix-ai/gepard-vllm)
- The vendor's blog summarises the same test as single-stream RTF 0.067 (about 15× real time), 46 ms time to first audio, "256 concurrent streams, aggregate 204x real time", and advises: "If you are running live calls, stay in the 64 to 128 band and keep time to first audio at 50 ms" — [nineninesix vLLM post](https://www.nineninesix.ai/blog/why-gepard-runs-on-vllm); contradicted by [Gepard technical report](https://arxiv.org/abs/2609.04222), whose table gives a median of 157 ms at 32 streams and 342 ms at 128
- The Gepard model card says "~25× real time on a single RTX 5090" and "One 96GB GPU (RTX Pro 6000 Blackwell) holds up to 256 conversations in parallel" — [Gepard 1.0 model card](https://huggingface.co/nineninesix/gepard-1.0). The report explains the difference from the blog's "about 15×": the 25× figure (RTF about 0.040) is an early uncontrolled run on a rented RTX 5090 and the 15× figure (RTF 0.067) is the controlled end-to-end test, "not a regression" — [Gepard technical report](https://arxiv.org/abs/2609.04222)
- The same post names the cost of the design: speaker similarity 0.585 against 0.867 for the best model in its table, and WER 0.036 against 0.015 — [nineninesix vLLM post](https://www.nineninesix.ai/blog/why-gepard-runs-on-vllm)
- KaniTTS-2 (English, 400M parameters): "~0.2 (using custom executor)" for RTF on an RTX 5080 with 3 GB of VRAM; the card lists vLLM integration and a technical report as "Coming soon" — [KaniTTS-2 model card](https://huggingface.co/nineninesix/kani-tts-2-en)

#### Single-GPU speed of reference implementations

- Batched offline RTFx on an H200 (audio seconds per compute second, batch 32 where supported) is the RTFx column of the English table in section 2. For the models named in this file, fastest to slowest: maya2-native 99.48, Kokoro 73.29, ZONOS3-Mini 65.47, higgs-tts-3-4b 60.92, pokka 57.54, Voxtral 46.62, OmniVoice 40.09, VibeVoice-1.5B 22.57, Fish Drama 3 21.66, Qwen3-TTS-1.7B 12.82, Magpie 12.01, Pocket TTS 9.32, AuK 6.24, MOSS-TTS 6.08, Breeze TTS 2 3.29, CosyVoice 3 2.78, VibeVoice-Realtime 2.68, IndexTTS-2.5 2.34, Chatterbox 2.18, VoxCPM2 1.84, Ming-3.0-tts 1.15, Dia 1.05 — [Open TTS Leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard)
- At batch 1 on an A100, Ming-3.0-tts streams at 0.66× real time, that is, slower than playback; on an H200 it reaches 1.12× — [Open TTS Leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard)
- VoiceHub's reference implementations at batch 1 on an A100 (RTF, lower is faster; peak VRAM): Kokoro 0.019 (478 MiB), StyleTTS 2 0.042, Supertonic-3 0.064, OmniVoice 0.329, XTTS-v2 0.377, VibeVoice-Realtime 0.621, CosyVoice 3 0.703, F5-TTS 0.782, Chatterbox 0.822, VoxCPM2 0.874 are faster than real time; Higgs 2 1.17, MOSS-TTS v1.5 1.39 (25,009 MiB), NeuTTS 1.70, Qwen3-TTS-1.7B 1.77, Zonos v0.1 1.77, Sesame CSM-1B 2.25 (4,331 MiB), Orpheus 3B 2.58 (6,410 MiB; 11.7 s median per utterance), Fish S2 Pro 3.74 (14,653 MiB) and Zonos2 6.23 are slower than real time. Full table in section 2 — [VoiceHub leaderboard file](https://huggingface.co/spaces/VoiceHub/voicehub-arena/blob/main/data/leaderboard.csv)
- VoxCPM2 on an RTX 4090 (vendor): RTF 0.30 in PyTorch with about 8 GB of VRAM, 0.13 with Nano-vLLM; VoxCPM1.5 0.15 with about 6 GB; VoxCPM 0.17 with about 5 GB — [VoxCPM2 report](https://arxiv.org/html/2606.06928)

#### CPU-only streaming (Hugging Face Open TTS Leaderboard, `cpu-upgrade`, 8 vCPU and 32 GB)

- Batch 1, same protocol as the GPU streaming table — [Open TTS Leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard):

| # | Model (runtime) | TTFA p50 ms | TTFA p95 ms | Streaming RTFx | True streaming API | Size (B params) | Licence (from quality tab) | Leaderboard footnote |
|---|---|---|---|---|---|---|---|---|
| 1 | ampixa/sanoTTS (heart-nano) | 2.1 | 2.8 | 165.93 | ✅ | 0.0001 | gpl-3.0 | Evaluated on CPU (host CPU of H200 flavor, NumPy backend). |
| 2 | shadow-line/stealth-tts | 1.9 | 3.2 | 146.05 | ✅ | 0.0001 | gpl-3.0 | CV3 English, fixed voice on cpu-upgrade with 1 thread. Lowest median of 4 runs. |
| 3 | Firoj112/pawp-tts-1.5m | 3.3 | 6.0 | 75.08 | ✅ | 0.0015 | cc-by-4.0 | Generated on CPU (H200 host CPU); RTFx is not comparable with H200 GPU models. |
| 4 | empero-ai/PiVo-1.4M | 3.1 | 6.3 | 14.09 | ✅ | 0.0014 | apache-2.0 | Unknown words phonemized with g2p_en; runs on CPU (1 thread) |
| 5 | ampixa/sanoTTS (heart) | 4.3 | 6.3 | 84.99 | ✅ | 0.0023 | gpl-3.0 | Evaluated on CPU (host CPU of H200 flavor, NumPy backend). |
| 6 | gradium/phonon-4.5m-en-9voices | 10.5 | 16.7 | 17.12 | ✅ | 0.0072 | CC-BY-NC-4.0 | Using https://github.com/gradium-ai/xn-ptts |
| 7 | gradium/phonon-6.8m-en | 13.6 | 20.7 | 17.59 | ✅ | 0.0095 | CC-BY-NC-4.0 | Using https://github.com/gradium-ai/xn-ptts |
| 8 | gradium/phonon-13.3m-en | 15.8 | 27.5 | 19.48 | ✅ | 0.016 | CC-BY-NC-4.0 | Using https://github.com/gradium-ai/xn-ptts |
| 9 | gradium/phonon-31m-en | 19.5 | 28.4 | 16.26 | ✅ | 0.0411 | apache-2.0 | Using https://github.com/gradium-ai/xn-ptts |
| 10 | gradium/phonon-40m-en | 26.4 | 38.0 | 14.42 | ✅ | 0.0505 | CC-BY-NC-4.0 | Using https://github.com/gradium-ai/xn-ptts |
| 11 | neuphonic/neutts-mini-1 | 28.2 | 41.0 | 19.62 | ✅ | 0.047 | custom | CV3 English, fixed voice on cpu-upgrade with 8 threads. Lowest median of 4 runs. |
| 12 | drmhse/nano-edge-tts-standalone | 43.6 | 84.2 | 39.14 | ✅ | 0.0033 | apache-2.0 | v2.3. Streaming TTFA on A100 and CPU. |
| 13 | kyutai/pocket-tts | 125.9 | 164.9 | 3.19 | ✅ | 0.1 | cc-by-4.0 | — |
| 14 | kyutai/pocket-tts (audio.cpp) | 73.6 | 182.3 | 2.49 | ✅ | 0.1 | cc-by-4.0 | https://github.com/0xShug0/audio.cpp |
| 15 | bgub/pokka (Mini) | 78.0 | 187.9 | 9.90 | ✅ | 0.12 | apache-2.0 | — |
| 16 | Zyphra/ZONOS3-Mini | 163.2 | 228.3 | 3.11 | ✅ | 0.8 | apache-2.0 | Streams via TTSLLM.generate_stream (GPU) or the ggml server (CPU), conditioned on a speak… |
| 17 | TEQUILA123/suxin-light | 111.8 | 251.4 | 30.33 | — | 0.0286 | mit | English TTFA evaluated on CPU (cpu-upgrade with 1 thread) and GPU (A100). |
| 18 | oddadmix/micro-voca-english | 93.5 | 333.1 | 43.75 | — | 0.0023 | apache-2.0 | English TTFA evaluated on CPU (cpu-upgrade flavor with 1 thread). |
| 19 | LiquidAI/LFM2.5-Audio-1.5B (audio.cpp) | 273.6 | 341.1 | 1.20 | ✅ | 1.53 | custom | https://github.com/0xShug0/audio.cpp |
| 20 | sahilmahendrakar/Paradee-8M-v1.3 | 136.4 | 347.6 | 33.10 | — | 0.008 | apache-2.0 | — |
| 21 | oddadmix/tiny-voca-english | 106.4 | 370.9 | 38.28 | — | 0.0045 | apache-2.0 | English TTFA evaluated on CPU (cpu-upgrade flavor with 1 thread). |
| 22 | n4ze3m/tiny-voca (M2) | 135.0 | 386.6 | 26.62 | — | 0.0045 | apache-2.0 | Evaluated on CPU (host CPU of H200 flavor): RTFx is not comparable with H200. |
| 23 | n4ze3m/tiny-voca (F2) | 144.2 | 396.1 | 27.42 | — | 0.0045 | apache-2.0 | Evaluated on CPU (host CPU of H200 flavor): RTFx is not comparable with H200. |
| 24 | spybyscript/scyllasband | 413.6 | 741.4 | 11.61 | — | 0.16 | apache-2.0 | — |
| 25 | LiquidAI/LFM3-Audio-2B | 689.9 | 871.6 | 0.16 | ✅ | 2.05 | custom | — |
| 26 | ConwayResearch/Underdog-Woof | 495.2 | 934.5 | 8.46 | — | 0.038 | custom | — |
| 27 | bgub/pokka | 522.5 | 1260.0 | 1.90 | ✅ | 0.421 | apache-2.0 | — |
| 28 | owensong/Inflect-Micro-v2 | 526.7 | 1292.4 | 8.18 | — | 0.0093 | apache 2.0 | — |
| 29 | hexgrad/Kokoro-82M (photon) | 803.3 | 2259.6 | 5.39 | — | 0.08 | apache 2.0 | https://moondream.ai/blog/photon-can-now-speak |
| 30 | hexgrad/Kokoro-82M | 852.2 | 2373.6 | 5.46 | — | 0.08 | apache 2.0 | — |
| 31 | Supertone/supertonic-3 (audio.cpp) | 1552.8 | 4371.8 | 3.03 | — | 0.1 | Open RAIL-M | https://github.com/0xShug0/audio.cpp |

- Piper is not on this board. Its only measurements found are Picovoice's (table in section 3) and the Banaxi preference board (section 1) — [Picovoice repository](https://github.com/Picovoice/tts-latency-benchmark)
- Picovoice reports CPU cost as a core-hour ratio on a Ryzen 7 5700X (full table in section 3): Orca 0.065, Piper 0.35, Pocket TTS 0.37, Supertonic 2 0.52, Kokoro 1.3, Kitten Nano 3.1, Soprano 4.1, NeuTTS Nano 7.3, Chatterbox Turbo 13.4. A ratio above 1 means one core cannot keep up with real time — [Picovoice docs](https://picovoice.ai/docs/benchmark/tts/)
- Pocket TTS, per its repository: 100M parameters, about 6× real time on a MacBook Air M4 using 2 cores; on a 4-vCPU cloud VM about 2.3–2.5× real time on CPU against about 6.28× on a Tesla T4 — [Pocket TTS repository](https://github.com/kyutai-labs/pocket-tts)

### Inferences
- Gepard's headline implies less headroom than it sounds: 204× real time shared by 256 streams is about 0.8× real time per stream, and the vendor's own table confirms it (per-stream RTF 1.21 at 256, that is, audio arrives slower than it plays). So 256 is a count of conversations, which are silent most of the time, not of simultaneously speaking streams. The vendor's recommended 64–128 simultaneous streams per GPU is the figure to plan with, and under burst load it comes with a median time to first audio of a few hundred milliseconds (0.157 s is published for 32 streams and 0.342 s for 128), not 50 ms. None of it is verified by anyone else.
- On the two vendor-neutral axes that can be compared, Gepard and Qwen3-TTS under vLLM-Omni look similar at one stream (46 ms and RTF 0.067 for Gepard; 15–25 ms and RTF 0.064–0.067 for Qwen3-TTS), and Qwen3-TTS holds its first-packet time far better as load rises (29 ms at 64 streams with a preset voice, 221 ms with cloning, against Gepard's 157 ms at 32 and 342 ms at 128). The two tests differ in hardware (96 GB RTX PRO 6000 Blackwell against H200), in load shape (simultaneous burst against closed loop) and in who ran them, so this is an indication, not a ranking.
- Qwen3-TTS with a preset voice is the only open model with a measured, third-party concurrency curve that stays under 30 ms to first packet at 64 streams. At 612 audio-seconds per second it generates about 9.6× real time per stream at that load, so the practical ceiling per H200-class GPU is well above 64 streams. With voice cloning the same model is at 221 ms and 4.4× per stream at 64, so preset voices are the cheaper way to serve it.
- The serving engine decides whether a model is usable, more than the model does. Fish S2 Pro is 3.74× slower than real time in its reference implementation on an A100 but streams a first chunk in 42 ms under audio.cpp and holds RTF 0.28 at one stream under vLLM-Omni; Qwen3-TTS-1.7B goes from RTF 1.77 (reference implementation, A100) to RTF 0.067 (vLLM-Omni optimised, Base model at one stream, H200), and its first chunk from 279.6 ms (the leaderboard's faster-qwen3-tts backend, H200) to 15–18 ms (audio.cpp and photon, H200).
- Orpheus and Sesame CSM are slower than real time in their reference implementations on an A100, and no optimised-engine measurement for them was found, so their strong preference or conversational reputation does not yet come with serving evidence.
- For CPU-only deployment the choice is between small models with true streaming (Phonon 31M at 19.5 ms and NeuTTS mini at 28.2 ms; pokka Mini at 78.0 ms and Pocket TTS at 125.9 ms) and Kokoro, which is intelligible and cheap but takes about 0.85 s to first audio on 8 vCPUs.
- Gepard's published figures cover first byte and per-stream RTF but not playback gaps. With the default settings the first chunk holds 10 frames, about 0.47 s of audio at 21.5 frames per second, and each later chunk 86 frames, about 4.0 s. If chunks are sent only when complete, the next chunk arrives before the first finishes playing only while per-stream RTF stays below about 0.12 for a long sentence; the vendor's table gives 0.221 at 32 simultaneous streams and 0.710 at 128. Short sentences relax this (at RTF 0.221 the limit is roughly 2.1 s of remaining audio). This reading rests on the chunking behaviour being as the README's parameter names suggest, so it is a hypothesis to test under load, not a measured result. Magni's post shows the metric matters: at 512 clients it reports playback gaps in 3.1% of its streams against 99.9% for vLLM-Omni.

### Gaps
- No independent concurrency or streams-per-GPU measurement exists for Gepard, Kokoro, Chatterbox, Orpheus, Sesame CSM, Ming-3.0-tts, VoxCPM2 or ZONOS3-Mini.
- Gepard's published concurrency table has no row between 32 and 128 streams, so its behaviour at 64, the bottom of the vendor's recommended range, is not published. The `speed_test/` sweep the report refers to was not located: the report names no repository, and the folder is in neither Gepard model repository on Hugging Face (file lists read 2026-12-25).
- Cost per audio hour was not computed for any model; the only published cost curve is Baseten's price per million characters for Qwen3-TTS.
- All concurrency figures are for synthetic load (bursts or closed loops of full utterances). None models a voice agent's real pattern of short turns with long silences.
- No benchmark of TTS throughput inside a full Pipecat pipeline was found.
- Piper has no entry on the Hugging Face CPU streaming board; its licence was not read here.

## 5. Voice-cloning benchmarks: speaker similarity and intelligibility in zero-shot cloning

### Takeaway
On the independent cloned-voice arena the best open model is Ming-3.0-tts (Elo 1072, #24 of 59, flagged commercially usable), 87 Elo below Eleven v4 and 193 below the leader; on objective scores the highest similarity under permissive licences belongs to tencent/AuK (80.8, MIT), VoxCPM2 (75.8, Apache-2.0) and GibbsTTS (74.5, MIT), with Qwen3-TTS-1.7B-Base the best balance (72.9 at 0.82% error). Gepard's vendor-reported similarity of 0.585 is the lowest in its own comparison table, and its technical report calls cloning a proof of concept.

### Cited Findings

- Human preference with cloned voices is the Artificial Analysis Controlled Voice arena; the full English ranking and the per-language table are in section 1. Open rows in English: Ming-3.0-tts 1072.0 (#24), Fish Drama 3 1070.7 (#25), Drama 3 Preview 1059.9 (#29), Breeze TTS 2 1016.9 (#37), Fish S2 Pro 1008.6 (#39), OpenAudio S1 Mini 1007.4 (#40), Voxtral TTS 1002.6 (#43), Higgs Audio V3 964.5 (#49), Magpie TTS Zeroshot 941.9 (#53), Chatterbox 934.0 (#54), XTTS v2 834.2 (#58), OpenVoice v2 821.1 (#59). Commercial references: QwenAudio4-TTS-Preview 1265.0 (#1), Eleven v4 1158.7 (#12), Sonic 3.6 1158.7 (#13), ElevenLabs Multilingual v2 1003.2 (#42), Flash v2.5 984.8 (#46), Turbo v2.5 976.9 (#47) — [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/controlled-voice)
- Outside English, the only open rows flagged commercially usable on the language boards are Magpie TTS Zeroshot and OpenVoice v2, and both sit at or near the bottom. Magpie: German #34 of 34, Arabic #30 of 30, Portuguese #33 of 33, French #33 of 34, Chinese #33 of 36, Japanese #24 of 29, Hindi #24 of 28, Spanish #28 of 35, Vietnamese #19 of 22. OpenVoice v2: Japanese #29 of 29, Chinese #36 of 36, French #34 of 34, Spanish #35 of 35 — [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/controlled-voice)

#### Hugging Face Open TTS Leaderboard, English voice cloning

- Error rate (Qwen3-ASR) and speaker similarity (Seed-TTS-eval WavLM, ×100), over all English sets (26 models) and on Seed-TTS-eval alone (29 models) — [Open TTS Leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard):

| Model | All English sets: ER % / SIM ×100 (rank) | Seed-TTS-eval only: ER % / SIM ×100 (rank) | RTFx | UTMOS | Licence (as listed) |
|---|---|---|---|---|---|
| software-mansion/Reverb-TTS | 0.70 / 74.17 (#1/26) | 0.78 / 69.70 (#4/29) | 107.64 | 3.96 | cc-by-nc-4.0 |
| gradium/phonon-31m-en | 0.72 / 58.78 (#2/26) | 0.88 / 58.14 (#8/29) | 3.11 | 4.23 | apache-2.0 |
| neuphonic/neutts-mini-1 | 0.74 / 58.62 (#3/26) | 0.82 / 57.80 (#6/29) | 3.25 | 4.33 | custom |
| gradium/phonon-13.3m-en | 0.76 / 46.35 (#4/26) | 0.77 / 47.63 (#2/29) | 6.90 | 4.38 | CC-BY-NC-4.0 |
| k2-fsa/OmniVoice | 0.77 / 77.76 (#5/26) | 0.98 / 73.92 (#19/29) | 22.49 | 4.00 | cc-by-nc |
| Edge0/Audio8-TTS-Realistic-0.6b | 0.79 / 69.00 (#6/26) | 0.90 / 66.41 (#9/29) | 11.52 | 4.25 | apache-2.0 |
| gradium/phonon-40m-en | 0.82 / 58.80 (#7/26) | 0.82 / 58.29 (#5/29) | 4.50 | 4.23 | CC-BY-NC-4.0 |
| Qwen/Qwen3-TTS-12Hz-1.7B-Base | 0.82 / 72.91 (#8/26) | 0.77 / 71.70 (#3/29) | 9.40 | 4.24 | apache 2.0 |
| FunAudioLLM/Fun-CosyVoice3-0.5B-2512 (RL) | 0.85 / 73.16 (#9/26) | 1.01 / 67.98 (#20/29) | 2.54 | 4.04 | cc-by-4.0 |
| gradium/phonon-6.8m-en | 0.88 / 44.15 (#10/26) | 0.86 / 45.02 (#7/29) | 7.30 | 4.38 | CC-BY-NC-4.0 |
| kyutai/pocket-tts | 0.88 / 54.08 (#11/26) | 0.92 / 50.68 (#11/29) | 9.04 | 4.09 | cc-by-4.0 |
| bosonai/higgs-tts-3-4b | 0.92 / 69.98 (#12/26) | 0.71 / 67.41 (#1/29) | 55.64 | 4.17 | custom |
| OpenMOSS-Team/MOSS-TTS | 0.95 / 71.69 (#13/26) | 1.32 / 68.21 (#24/29) | 15.33 | 4.07 | apache 2.0 |
| Zyphra/ZONOS3-Mini | 1.00 / 70.48 (#14/26) | 0.94 / 66.12 (#13/29) | 69.20 | 4.07 | apache-2.0 |
| tencent/AuK | 1.02 / 80.77 (#15/26) | 0.90 / 77.15 (#10/29) | 4.51 | 3.88 | mit |
| bgub/pokka (Mini) | 1.11 / 47.46 (#16/26) | 0.95 / 45.94 (#15/29) | 111.26 | 3.85 | apache-2.0 |
| jordand/echo-tts-base | 1.17 / 76.03 (#17/26) | 0.98 / 70.90 (#18/29) | 5.04 | 3.92 | cc-by-nc-sa-4.0 |
| IndexTeam/IndexTTS-2.5 | 1.17 / 61.48 (#18/26) | 1.18 / 59.24 (#23/29) | 2.19 | 3.67 | custom |
| BreezeBlue/Breeze-TTS-2 | 1.24 / 71.61 (#19/26) | 1.36 / 68.73 (#25/29) | 3.26 | 3.99 | custom |
| ydqmkkx/GibbsTTS | 1.44 / 74.50 (#20/26) | 0.92 / 72.86 (#12/29) | 24.12 | 3.66 | mit |
| openbmb/VoxCPM2 | 1.68 / 75.79 (#21/26) | 0.97 / 72.72 (#17/29) | 1.80 | 3.86 | apache 2.0 |
| maya-research/maya2-native | 1.70 / 64.49 (#22/26) | 1.83 / 60.49 (#27/29) | 57.86 | 3.94 | apache-2.0 |
| fishaudio/drama-3 | 1.89 / 66.81 (#23/26) | 1.73 / 64.21 (#26/29) | 20.67 | 4.14 | custom |
| bgub/pokka | 1.94 / 50.79 (#24/26) | 0.95 / 50.87 (#14/29) | 52.86 | 4.12 | apache-2.0 |
| vibevoice/VibeVoice-1.5B-hf | 2.38 / 66.28 (#25/26) | 3.89 / 57.95 (#28/29) | 22.98 | 3.87 | mit |
| inclusionAI/Ming-3.0-tts-0.5B | 4.04 / 67.22 (#26/26) | 0.96 / 68.29 (#16/29) | 1.11 | 3.68 | mit |
| ResembleAI/chatterbox (ChatterboxTTS) | not evaluated | 1.07 / 59.51 (#21/29) | 2.02 | n/a | mit |
| bosonai/higgs-tts-2-3b-base | not evaluated | 1.17 / 68.85 (#22/29) | 2.99 | 3.99 | custom |
| nari-labs/Dia-1.6B-0626 | not evaluated | 11.95 / n/a (#29/29) | 0.57 | n/a | apache 2.0 |

#### Hugging Face Open TTS Leaderboard, multilingual voice cloning

- Nine languages; rows covering at least six are shown (18 of 34 rows left out) — [Open TTS Leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard):

| # | Model | Coverage | Avg error rate % | RTFx | SIM ×100 | en WER | zh CER | fr WER | es WER | de WER | it WER | ja CER | ko CER | pt WER | Licence (as listed) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | neuphonic/neutts-mini-1 | 9/9 | 1.94 | 3.48 | 67.59 | 0.74 | 2.18 | 2.40 | 1.46 | 1.38 | 1.42 | 3.85 | 2.61 | 1.46 | custom |
| 2 | k2-fsa/OmniVoice | 9/9 | 1.99 | 22.60 | 80.09 | 0.77 | 1.17 | 2.35 | 1.72 | 1.61 | 1.98 | 4.09 | 2.68 | 1.50 | cc-by-nc |
| 3 | Qwen/Qwen3-TTS-12Hz-1.7B-Base | 9/9 | 2.20 | 10.08 | 76.71 | 0.82 | 1.58 | 2.60 | 1.80 | 1.70 | 1.83 | 4.30 | 2.47 | 2.67 | apache 2.0 |
| 4 | bgub/pokka (Mini) | 9/9 | 2.39 | 125.90 | 57.78 | 1.11 | 1.96 | 2.98 | 1.90 | 1.60 | 2.19 | 4.95 | 3.32 | 1.50 | apache-2.0 |
| 5 | Zyphra/ZONOS3-Mini | 9/9 | 2.41 | 76.86 | 74.10 | 1.00 | 1.28 | 2.69 | 1.40 | 2.45 | 2.34 | 4.90 | 4.06 | 1.58 | apache-2.0 |
| 6 | Edge0/Audio8-TTS-Realistic-0.6b | 9/9 | 2.43 | 10.89 | 74.58 | 0.79 | 1.36 | 3.09 | 2.12 | 1.46 | 2.29 | 5.39 | 3.26 | 2.09 | apache-2.0 |
| 7 | openbmb/VoxCPM2 | 9/9 | 2.88 | 1.85 | 79.35 | 1.68 | 1.94 | 3.57 | 2.75 | 2.80 | 2.90 | 4.73 | 3.06 | 2.46 | apache 2.0 |
| 8 | OpenMOSS-Team/MOSS-TTS | 9/9 | 3.04 | 17.42 | 75.98 | 0.95 | 1.36 | 3.20 | 2.33 | 1.95 | 2.60 | 7.91 | 3.81 | 3.25 | apache 2.0 |
| 9 | fishaudio/drama-3 | 9/9 | 3.63 | 21.03 | 72.89 | 1.89 | 2.06 | 4.66 | 2.79 | 2.89 | 2.83 | 10.12 | 3.89 | 1.55 | custom |
| 10 | bosonai/higgs-tts-3-4b | 9/9 | 3.83 | 60.93 | 74.00 | 0.92 | 1.33 | 4.86 | 2.50 | 2.29 | 13.09 | 4.02 | 3.29 | 2.15 | custom |
| 11 | bgub/pokka | 9/9 | 4.37 | 59.18 | 61.32 | 1.94 | 2.71 | 4.36 | 5.38 | 2.99 | 3.04 | 8.13 | 8.92 | 1.86 | apache-2.0 |
| — | FunAudioLLM/Fun-CosyVoice3-0.5B-2512 (RL) | 8/9 | 8.04 | 2.59 | 76.29 | 0.85 | 1.31 | 2.84 | 1.78 | 2.42 | 2.70 | 48.36 | 4.08 | n/a | cc-by-4.0 |
| — | ResembleAI/chatterbox (ChatterboxMultilingualTTS) | 7/9 | 4.59 | 1.70 | 72.09 | n/a | n/a | 5.81 | 3.35 | 2.93 | 3.57 | 7.40 | 6.83 | 2.25 | mit |
| — | inclusionAI/Ming-3.0-tts-0.5B | 7/9 | 7.76 | 1.12 | 70.07 | 4.04 | 2.80 | 16.83 | 4.78 | 4.17 | n/a | 12.60 | 9.12 | n/a | mit |
| — | software-mansion/Reverb-TTS | 6/9 | 1.57 | 112.63 | 78.91 | 0.70 | n/a | 2.41 | 1.57 | 1.42 | 1.87 | n/a | n/a | 1.47 | cc-by-nc-4.0 |
| — | kyutai/pocket-tts | 6/9 | 6.20 | 8.13 | 58.00 | 0.88 | n/a | 4.81 | 10.54 | 5.70 | 6.55 | n/a | n/a | 8.71 | cc-by-4.0 |

- Gepard's four languages (English, Spanish, Portuguese, Dutch); rows covering at least three are shown — [Open TTS Leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard):

| # | Model | Coverage | Avg error rate % | RTFx | SIM ×100 | en WER | es WER | pt WER | nl WER | Licence (as listed) |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | k2-fsa/OmniVoice | 4/4 | 1.60 | 23.76 | 81.27 | 0.77 | 1.72 | 1.50 | 2.43 | cc-by-nc |
| 2 | Zyphra/ZONOS3-Mini | 4/4 | 1.68 | 76.65 | 75.91 | 1.00 | 1.40 | 1.58 | 2.72 | apache-2.0 |
| 3 | bosonai/higgs-tts-3-4b | 4/4 | 1.94 | 62.09 | 75.78 | 0.92 | 2.50 | 2.15 | 2.18 | custom |
| 4 | Edge0/Audio8-TTS-Realistic-0.6b | 4/4 | 1.98 | 11.16 | 75.34 | 0.79 | 2.12 | 2.09 | 2.90 | apache-2.0 |
| 5 | fishaudio/drama-3 | 4/4 | 2.21 | 21.85 | 74.98 | 1.89 | 2.79 | 1.55 | 2.62 | custom |
| 6 | openbmb/VoxCPM2 | 4/4 | 2.54 | 1.91 | 80.48 | 1.68 | 2.75 | 2.46 | 3.27 | apache 2.0 |
| 7 | bgub/pokka | 4/4 | 3.93 | 57.08 | 61.96 | 1.94 | 5.38 | 1.86 | 6.56 | apache-2.0 |
| — | neuphonic/neutts-mini-1 | 3/4 | 1.22 | 3.53 | 66.42 | 0.74 | 1.46 | 1.46 | n/a | custom |
| — | software-mansion/Reverb-TTS | 3/4 | 1.25 | 118.31 | 79.93 | 0.70 | 1.57 | 1.47 | n/a | cc-by-nc-4.0 |
| — | bgub/pokka (Mini) | 3/4 | 1.50 | 122.18 | 57.41 | 1.11 | 1.90 | 1.50 | n/a | apache-2.0 |
| — | Qwen/Qwen3-TTS-12Hz-1.7B-Base | 3/4 | 1.76 | 8.86 | 77.65 | 0.82 | 1.80 | 2.67 | n/a | apache 2.0 |
| — | OpenMOSS-Team/MOSS-TTS | 3/4 | 2.18 | 16.97 | 76.99 | 0.95 | 2.33 | 3.25 | n/a | apache 2.0 |
| — | ResembleAI/chatterbox (ChatterboxMultilingualTTS) | 3/4 | 3.37 | 1.81 | 74.47 | n/a | 3.35 | 2.25 | 4.52 | mit |
| — | kyutai/pocket-tts | 3/4 | 6.71 | 8.97 | 58.79 | 0.88 | 10.54 | 8.71 | n/a | cc-by-4.0 |

- Hindi cloning (11 models), for the Indic workstream — [Open TTS Leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard):

| # | Model | Avg error rate % | RTFx | SIM ×100 | Licence (as listed) |
|---|---|---|---|---|---|
| 1 | gradium/phonon-40m-hi | 4.63 | 3.90 | 69.02 | CC-BY-NC-4.0 |
| 2 | k2-fsa/OmniVoice | 5.65 | 21.39 | 84.76 | cc-by-nc |
| 3 | maya-research/maya2-native | 5.98 | 64.35 | 78.59 | apache-2.0 |
| 4 | openbmb/VoxCPM2 | 5.99 | 1.95 | 82.94 | apache 2.0 |
| 5 | bosonai/higgs-tts-3-4b | 6.08 | 68.52 | 79.87 | custom |
| 6 | bgub/pokka (Mini) | 6.15 | 125.69 | 61.07 | apache-2.0 |
| 7 | bgub/pokka | 6.48 | 54.66 | 64.97 | apache-2.0 |
| 8 | fishaudio/drama-3 | 6.82 | 22.91 | 79.21 | custom |
| 9 | Zyphra/ZONOS3-Mini | 7.25 | 87.69 | 78.72 | apache-2.0 |
| 10 | Edge0/Audio8-TTS-Realistic-0.6b | 7.34 | 11.12 | 79.89 | apache-2.0 |
| 11 | ResembleAI/chatterbox (ChatterboxMultilingualTTS) | 7.36 | 2.02 | 77.75 | mit |

#### Vendor-reported similarity and subjective scores

- Seed-TTS-eval speaker similarity as reported by model authors is in the paper table in section 2 (for example LongCat-Audio-DiT 78.6, VoxCPM2 75.3, OmniVoice 74.1, MOSS-TTS 73.4, CosyVoice 3 71.8, Qwen3-TTS 71.7, IndexTTS2 70.6, F5-TTS 67.0, CosyVoice 2 65.9, OpenAudio-s1-mini 55.0 on test-EN) — [VoxCPM2 report](https://arxiv.org/html/2606.06928)
- Subjective cloning scores in the VoxCPM2 report (vendor-run; naturalness MOS / similarity MOS): VoxCPM2 4.78 / 4.74, Qwen3-TTS 4.80 / 4.69, IndexTTS2 4.78 / 4.71, Fish Audio S2 4.77 / 4.69, LongCat 4.63 / 4.65. Its multilingual listening test (Table 13) gives OmniVoice 4.76 / 4.72, Qwen3-TTS 4.77 / 4.60, Fish S2 4.76 / 4.70, VoxCPM2 4.78 / 4.66 — [VoxCPM2 report](https://arxiv.org/html/2606.06928)
- Objective multilingual cloning (MiniMax test set) as reported by the Qwen3-TTS and VoxCPM2 authors is in section 2: on the Qwen3-TTS table, Qwen3-TTS-12Hz-1.7B-Base has higher speaker similarity than both MiniMax and ElevenLabs in all ten languages listed (for example English 0.775 against 0.756 and 0.613) — [Qwen3-TTS report](https://arxiv.org/html/2601.15621)
- VoiceHub's native-method campaign is a second independent source of Seed-TTS-eval similarity, from reference implementations in cloning mode (WavLM-large with the fine-tuned speaker-verification head, the same scorer family as the leaderboard; WER % / SIM): OmniVoice 1.07 / 0.739; VoxCPM2 in its `ultimate_clone` mode 1.15 / 0.751 and in plain clone mode 1.15 / 0.681; Echo-TTS 1.18 / 0.716; Qwen3-TTS-12Hz-1.7B-Base 1.06 / 0.715; F5-TTS 1.26 / 0.669; Zonos v0.1 4.61 / 0.644; Chatterbox 1.22 / 0.595; Llasa-1B 4.41 / 0.575; Dia-1.6B 9.43 / 0.555; XTTS-v2 3.42 / 0.480; OuteTTS 1.0 5.47 / 0.456; StyleTTS 2 1.11 / 0.356. Full table in section 2 — [VoiceHub native-method file](https://huggingface.co/spaces/VoiceHub/voicehub-arena/blob/main/data/native-comparison.csv)
- The two independent harnesses agree with each other on the similarity scale and disagree with the Gepard vendor table. Chatterbox scores 59.5 on the leaderboard and 0.595 on VoiceHub but 0.796 in the vendor table; Qwen3-TTS-Base 71.7 and 0.715 against 0.833; OmniVoice 73.9 and 0.739 against 0.848; Echo-TTS 70.9 and 0.716 against 0.824; VoxCPM2 72.7 and 0.681–0.751 against 0.867 — [Open TTS Leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard); [VoiceHub native-method file](https://huggingface.co/spaces/VoiceHub/voicehub-arena/blob/main/data/native-comparison.csv); contradicted by [Gepard 1.0 model card](https://huggingface.co/nineninesix/gepard-1.0)
- Gepard, vendor-run: Seed-TTS-eval similarity 0.585 against 0.789–0.867 for the other six models in its table (Chatterbox 0.796, Qwen3-TTS 0.833, OmniVoice 0.848, VoxCPM2 0.867) — [Gepard 1.0 model card](https://huggingface.co/nineninesix/gepard-1.0)
- The vendor's technical report names this as the model's main weakness: "The low WavLM-similarity score (SIM = 0.585) is the most critical limitation", which keeps "the current Voice Cloning mode in a Proof of Concept status" — [Gepard technical report](https://arxiv.org/abs/2609.04222)
- Gepard 1.0 → 1.1 on the vendor's multilingual benchmark, similarity by three speaker encoders: 0.3914 → 0.3909 (WavLM fine-tuned), 0.4111 → 0.4105 (ECAPA), 0.8827 → 0.8824 (WavLM-SV); the report says the aggregate gain is carried by 88 previously broken clips — [Gepard 1.1 benchmark report](https://huggingface.co/nineninesix/gepard-1.1/blob/main/BENCHMARK_REPORT.md)
- The Vapi Humanness Index clones one voice onto every model; its only ranked open-source model, Orpheus, scores 88 against 98 for Eleven v3 (table in section 1) — [Vapi API](https://humannessindex.vapi.ai/api/models)
- YodaLingua reports speaker similarity of 0.90–0.96 for all 18 English entries with a different scorer (table in section 1), and LibriSpeech-PC SIM-o for 2024 models is in section 2 — [YodaLingua API](https://thomcles-yodalingua-tts-arena.hf.space/api/leaderboard/en); [F5-TTS paper](https://arxiv.org/html/2410.06885v3)
- TTSDS2's speaker factor for 2022–2024 systems is in the table in section 2 (E2 88.86, F5-TTS 87.69, MaskGCT 87.44, Fish Speech 1.5 82.98, XTTS v2 74.69, against 91.11 for real speech) — [TTSDS leaderboard data](https://huggingface.co/datasets/ttsds/leaderboard_data/blob/main/ttsds/en_aggregated_multilingual.csv)

#### Conflict

- Ming-3.0-tts is the best open model on the human-preference cloned-voice board but has the highest error rate of all 26 models across the leaderboard's English cloning sets (4.04%), while scoring 0.96% on Seed-TTS-eval alone — [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/controlled-voice); contradicted by [Open TTS Leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard)

### Inferences
- Speaker-similarity numbers are only comparable inside one harness. The same class of model scores 0.59–0.87 on Seed-TTS-eval WavLM similarity, 0.90–0.96 on YodaLingua's scorer and 0.39–0.88 across the three encoders in Gepard's own report.
- Gepard's 0.585 cannot be placed on the leaderboard's similarity scale. Both name WavLM and Seed-TTS-eval, but for every model that appears in both, the vendor's table reads higher than the leaderboard's Seed-TTS-eval column (Chatterbox 0.796 against 59.5, Echo-TTS 0.824 against 70.9, Qwen3-TTS 0.833 against 71.7, OmniVoice 0.848 against 73.9, VoxCPM2 0.867 against 72.7). What can be said is relative: inside the vendor's own table Gepard is 0.20–0.28 below every other model, including Chatterbox, which is itself near the bottom of the leaderboard. The vendor's blog describes the gap as a cost of the streaming-first design, and its report as a proof-of-concept limitation.
- For a voice agent that uses a small set of fixed brand voices, cloning fidelity matters once, at voice-design time, not per call. Gepard's weak similarity is then a limited risk; it becomes a real one only if the product must clone customer-supplied voices.
- For commercially usable cloning with independent evidence, Qwen3-TTS-12Hz-1.7B-Base has the best balance (0.82% error, similarity 72.9, streaming and concurrency data in sections 3 and 4). VoxCPM2 and AuK have higher similarity but are slow (RTFx 1.8 and 4.5).
- Ming-3.0-tts's split result suggests it clones convincingly on easy prompts but is unstable on harder or longer text; together with its speed this makes it a poor fit for live agents despite its arena rank.

### Gaps
- No independent cloning evaluation exists for Gepard, KaniTTS, Orpheus or Sesame CSM. F5-TTS, XTTS-v2 and Zonos v0.1 have only the September 2026 VoiceHub runs (and XTTS v2 the Artificial Analysis cloned-voice arena, #58 of 59).
- `TTS-AGI/Voice-Clone-Arena` is a paused Space with no retrievable board (section 1). The Interspeech 2026 voice-reconstruction evaluation framework was identified but not extracted.
- No commercially usable open model has good independent preference evidence for cloning outside English.
- The exact WavLM checkpoint behind the Gepard card's similarity score is not stated, and its values for shared models are 0.11–0.20 higher than the leaderboard's, so the two scales could not be reconciled.

## 6. Verification of the figures quoted earlier in the project

### Takeaway
Every earlier figure traces to a real source: the Artificial Analysis Elo values have only drifted by 3–12 points, and Gepard's Seed-TTS-eval numbers match its model card exactly. What needs rewording is attribution: all Gepard figures are vendor-run, "46–50 ms" is a single-stream first-byte time that the vendor's own report shows rising to 157–716 ms at 32–256 simultaneous streams, and "68.7 ms on Coval's harness" is the vendor's own 30-sample run, not a row on Coval's board.

### Cited Findings

#### Claimed figure against what the source shows on 2026-12-25

| Figure quoted earlier | What the source shows | Verdict | Source |
|---|---|---|---|
| Ming-3.0-tts, Artificial Analysis Elo about 1187 | 1174.8 ±11, #31 of 113, flagged open weights with commercial use | Drifted by −12; still the best commercially usable open model on the board | [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice) |
| Eleven v4, Elo 1339 | 1342.0 ±13, #5 of 113 (Eleven v4 Turbo is #4 at 1343.5 ±13) | Drifted by +3, inside the interval | [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice) |
| Fish Audio Drama 3, Elo 1275 | 1281.2 ±14, #12 of 113, flagged open weights, NOT commercial | Drifted by +6, inside the interval; the figure must carry the non-commercial flag | [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice) |
| Kokoro, Elo about 1064 | 1059.5 ±10, #75 of 113 | Drifted by about −4.5 | [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice) |
| Magpie Multilingual, Elo about 1064 | 1060.4 ±11, #74 of 113 | Drifted by about −3.6; still level with Kokoro | [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice) |
| Gepard, Seed-TTS-eval WER 0.036 | Exact. Vendor-run table, 1,088 prompts, voice-cloning mode. Sixth of seven (only Chatterbox, 0.063, is worse) and fifth of six in the non-cloning table (only VibeVoice, 0.109, is worse) | Confirmed as a vendor figure | [Gepard 1.0 model card](https://huggingface.co/nineninesix/gepard-1.0); [Gepard technical report](https://arxiv.org/abs/2609.04222) |
| Gepard, speaker similarity 0.585 | Exact. Lowest of the seven models (the others are 0.789–0.867) | Confirmed; the vendor calls it "the most critical limitation" | [Gepard 1.0 model card](https://huggingface.co/nineninesix/gepard-1.0); [Gepard technical report](https://arxiv.org/abs/2609.04222) |
| Gepard, NISQA 4.25 | Exact. Highest of the seven cloning-mode rows, but below ElevenLabs 4.78, Cartesia 4.82, Kokoro 5.05 and Grok-TTS 5.10 in the report's non-cloning table | Confirmed; the report's "the best in the cohort" holds only for the seven cloning-mode rows | [Gepard technical report](https://arxiv.org/abs/2609.04222) |
| The same three numbers, applied to Gepard 1.1 | The 1.1 card says this "is the 1.0 row: 1.1 was not re-run on Seed-TTS-eval" | Attribute them to Gepard 1.0 | [Gepard 1.1 model card](https://huggingface.co/nineninesix/gepard-1.1) |
| Gepard, time to first audio 46–50 ms | Three vendor measurements that share a range. 46 ms: first audio delta, one stream, SSE over localhost, 96 GB RTX PRO 6000 Blackwell. 49.4–50.1 ms: median first audio byte over WebSocket from the hosted API, measured from AWS us-west-1, 10 calls per length bucket. "~50 ms": model card, RTX 5090 (the report's uncontrolled RTX 5090 run gives about 32 ms) | Confirmed as vendor-run, single stream, first byte. It is not time to first audible sample and not a figure under load | [Gepard technical report](https://arxiv.org/abs/2609.04222); [nineninesix WebSocket post](https://www.nineninesix.ai/blog/tts-latency-benchmark-websocket-2026); [Gepard 1.0 model card](https://huggingface.co/nineninesix/gepard-1.0) |
| The same figure under load | Median first audio delta 0.157 s at 32 simultaneous streams, 0.342 s at 128 and 0.716 s at 256 (p90 0.280, 0.607 and 0.956 s) | The single-stream figure does not describe a loaded server | [Gepard technical report](https://arxiv.org/abs/2609.04222) |
| Gepard, 68.7 ms median "on Coval's harness" | The vendor ran Coval's open harness itself on 25 August 2026: 30 samples, dataset `tts-v1`, from AWS us-west-1 against its own endpoint, 20.5 ms of the 68.7 ms being leading silence, p90 85.8 ms. The post says its figures "are not a position on Coval's board" | Confirmed as vendor-run on an independent harness; not a Coval result | [nineninesix Coval post](https://www.nineninesix.ai/blog/gepard-coval-tts-leaderboard) |
| Gepard's place on Coval's board | No nineninesix or Gepard model is listed on 2026-12-25. Five listed models now have a lower 7-day median than 68.7 ms: Palabra 31.8, Deepdub 43.6, Gradium 48.6, Inworld TTS-2 Flash 51.5 and Rime Coda 65.0 ms | The post's heading "Lower than everything published, on a shorter network path" described the August board it copied, and does not hold against the December board | [Coval models API](https://benchmarks-api-6wxgp27p2a-ue.a.run.app/v3/models); [Coval latency API](https://benchmarks-api-6wxgp27p2a-ue.a.run.app/v3/tts/latency?window=7d) |
| Related claim: "~25× real time on a single RTX 5090" | The report calls that run "not a controlled benchmark" (RTF about 0.040). The controlled test gives RTF 0.067, about 15× real time, for one stream | Use 15× for planning | [Gepard technical report](https://arxiv.org/abs/2609.04222) |
| Related claim: 256 streams at 204× real time on one GPU | Exact in the report's table (203.9× at 256 simultaneous streams), with per-stream RTF 1.214, that is, each stream slower than playback. The report's stated range for interactive serving is "C ≈ 64–128" | Confirmed as vendor-run; 256 is not a real-time operating point | [Gepard technical report](https://arxiv.org/abs/2609.04222) |

- The Artificial Analysis page describes its own state in the same terms as the table above: 113 models listed, 20 with open weights, "Fish Audio Drama 3 is the highest-ranked open weights model" at Elo 1281, and Kokoro 82M v1.0 the cheapest listed model at $0.65 per 1M characters with Elo 1060 — [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice)
- Artificial Analysis recomputes its ratings several times a day, which is the mechanism behind the drift — [Artificial Analysis methodology](https://artificialanalysis.ai/methodology/text-to-speech)
- Coval's methodology lists measurement changes in May, July, September and November 2026 (leading silence added to TTFA; a new WER normaliser; pooled headline WER; then a new probe-and-sweep pipeline with further normalisation rules) and says that "numbers from before and after can't be compared". The vendor's 68.7 ms and the rows it copied date from August, between the July and September changes; the live rows use the November pipeline — [Coval methodology](https://github.com/coval-ai/benchmarks/blob/main/docs/methodology.md)
- Two repositories from the vendor confirm the single-stream and aggregate figures in the same words as the report (RTF about 0.040 and TTFA about 0.032 s on an RTX 5090; about 204× aggregate "on one server-class GPU under concurrent load") and add no independent measurement — [gepard-inference README](https://github.com/nineninesix-ai/gepard-inference)

### Inferences
- The Elo movement is ordinary re-fitting. The differences (3–12 points) are of the same size as the current 95% intervals (±10–14); only Ming-3.0-tts moved by slightly more than its interval (about 12 against ±11), and none of the moves changes the order of the five models. The earlier values can be replaced by the current ones without changing any conclusion drawn from them.
- The one substantive correction on the arena figures is the licence flag. Quoting Fish Audio Drama 3 as "the best open model, 61 Elo behind Eleven v4" is accurate but misleading for a commercial product; the usable comparison is Ming-3.0-tts at 167 Elo behind, or Phonon 31M at 237 behind if the model also has to run in real time (section 7).
- Suggested wording for the report: "Gepard 1.0, vendor-run Seed-TTS-eval: WER 3.6%, speaker similarity 0.585, NISQA 4.25; in the same vendor table every other open model except Chatterbox has a lower WER and all have higher similarity." And: "Vendor-measured first audio byte of about 46–50 ms for a single stream; the vendor's burst test shows 157 ms at 32 streams and 342 ms at 128. A 30-sample vendor run of Coval's open harness gave 68.7 ms to the first audible sample; Gepard is not on Coval's board."
- "68.7 ms on Coval's harness" invites the reader to place Gepard on Coval's board. That comparison mixes a different month, dataset version, region and sample size (30 against about 335 probes per model per week), so it should not be made in the report except to say that five listed APIs are now faster.

### Gaps
- The date of the snapshot from which the earlier Elo figures were taken was not given, so the drift cannot be dated.
- None of the Gepard figures could be reproduced or checked against a third party: the vendor's Seed-TTS-eval scoring scripts were not found, the commercial model versions it compared against are not stated, and the 30 raw samples behind 68.7 ms were not retrieved.
- Gepard 1.1 has no Seed-TTS-eval, latency or concurrency figure of its own; every such number belongs to Gepard 1.0.

## 7. Synthesis: best open, commercially usable model for each use, distance to commercial systems, and where Gepard sits

### Takeaway
On the evidence available, the best-supported open and commercially usable choices are Qwen3-TTS-12Hz-1.7B (Apache-2.0) for GPU serving, multilingual use and voice cloning, and Phonon 31M (Apache-2.0, English) or Pocket TTS (CC-BY-4.0) on CPU; on blind listening tests the best commercially usable open model that can run in real time is still 237 Elo below Eleven v4 (about a 20% chance of being preferred), while on automatic accuracy and network latency hosted open-weight models already sit inside the commercial range. Gepard is Apache-2.0 and fast for a single stream by its vendor's figures, but it has no independent result on any of the benchmarks in this file, and the vendor's own tables put it behind Kokoro and three commercial systems on quality.

### Cited Findings

#### Master register: every benchmark found, who runs it, and whether Gepard is on it

- Index of every benchmark in this file; each row links to its primary source, and the method, clock definition and run instructions are in the record tables of sections 1–5. "Vendor" means the operator sells or publishes a TTS model that is ranked on it. Snapshot dates are when the source was read unless the source states its own date — for example [Artificial Analysis methodology](https://artificialanalysis.ai/methodology/text-to-speech) and [Open TTS Leaderboard harness README](https://github.com/huggingface/open-tts-leaderboard):

| # | Benchmark | Run by | Independent of ranked vendors? | What it measures | Snapshot | Harness or data open? | Gepard or KaniTTS listed? | Section |
|---|---|---|---|---|---|---|---|---|
| 1 | [Artificial Analysis Speech Arena, Provider Voice](https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice) | Artificial Analysis | Yes | Blind preference Elo, stock voices, 113 models, with accent and prompt-category boards | 2026-12-25 | No | No | 1 |
| 2 | [Artificial Analysis Speech Arena, Controlled Voice](https://artificialanalysis.ai/text-to-speech/leaderboard/controlled-voice) | Artificial Analysis | Yes | Blind preference Elo with the same cloned voice; English (59 models) and 9 other languages | 2026-12-25 | No | No | 1, 5 |
| 3 | [TTS Arena V2](https://huggingface.co/spaces/TTS-AGI/TTS-Arena-V2) | TTS-AGI community project | Yes | Crowd blind votes, 51 models, four prompt domains | 2026-12-25 | Code yes; raw votes not found | No | 1 |
| 4 | [Vapi Humanness Index](https://humannessindex.vapi.ai/) | Vapi (voice-agent platform) | Platform vendor, no TTS model of its own | Blind votes against a human recording, one cloned voice, support script; plus a first-audio latency bench | 2026-12-25 | Code and standings yes | No | 1, 3 |
| 5 | [Coval Voice Arena](https://benchmarks.coval.ai/arena/leaderboard) | Coval (agent-testing vendor) | Yes | Blind A/B votes with ties, hosted APIs, 24 models, 23 still preliminary | 2026-12-25 | Harness yes; votes not found | No | 1 |
| 6 | [YodaLingua TTS Arena](https://huggingface.co/spaces/Thomcles/yodalingua-tts-arena) | Community (one maintainer) | Yes | Blind votes in 29 languages plus WER, similarity and RTF; English board all "Provisional" | 2026-12-25 (data release 2026-09-16) | Yes | No | 1 |
| 7 | [Banaxi-Tech TTS Arena](https://huggingface.co/spaces/Banaxi-Tech/TTS-Arena) | Community; operator enters two models | Participant-run | Blind votes among 10 small CPU-class models, 92 battles | 2026-12-25 | Space only | No | 1 |
| 8 | [Pendrokar TTS Spaces Arena](https://huggingface.co/spaces/Pendrokar/TTS-Spaces-Arena) | Community | Yes | Votes between public Spaces; no ranking could be extracted | 2026-12-25 | Partly | Not determinable | 1 |
| 9 | [Hugging Face Open TTS Leaderboard, quality tabs](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard) | Hugging Face audio team | Yes, with vendor-authored test sets and submitter-run jobs | WER or CER on six sets, UTMOS, similarity, RTFx; English, multilingual and cloning tables | v1.11.1, 2026-12-23 | Harness yes | No | 2, 5 |
| 10 | [Hugging Face Open TTS Leaderboard, streaming tab](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard) | Hugging Face audio team | Yes | In-process time to first chunk and streaming RTFx on H200, A100 and 8 vCPUs | v1.11.1, 2026-12-23 | Harness yes | No | 3, 4 |
| 11 | [VoiceHub Arena](https://huggingface.co/spaces/VoiceHub/voicehub-arena) | Individual maintainer | Yes | Seed-TTS-eval English WER, RTF, VRAM for 33 models; second campaign adds DNSMOS, UTMOS and similarity for 43 configurations | 2026-09-15 and 2026-09-16 | Yes | No | 2, 4, 5 |
| 12 | Seed-TTS-eval tables on the [Gepard model card](https://huggingface.co/nineninesix/gepard-1.0) and in the [Gepard technical report](https://arxiv.org/abs/2609.04222) | nineninesix | Vendor | WER, similarity, UTMOS, NISQA for Gepard against six open and five commercial or large systems | read 2026-12-25 | Test set yes; scoring scripts not found | Gepard 1.0 | 2, 5 |
| 13 | [nineninesix Multilingual Speech Benchmark v2.0](https://huggingface.co/nineninesix/gepard-1.1/blob/main/BENCHMARK_REPORT.md) | nineninesix | Vendor | WER by error type, failure counts, similarity, predicted MOS in four languages; Gepard 1.0 against 1.1 only | read 2026-12-25 | Yes | Gepard 1.0 and 1.1 | 2, 5 |
| 14 | Seed-TTS-eval, CV3-Eval and MiniMax multilingual tables in the [VoxCPM2](https://arxiv.org/html/2606.06928) and [Qwen3-TTS](https://arxiv.org/html/2601.15621) reports | Model authors | Vendor-compiled | WER or CER and similarity across about 30 systems; subjective MOS; long-form WER | read 2026-12-25 | Test sets yes | No | 2, 5 |
| 15 | [LibriSpeech-PC test-clean (F5-TTS paper)](https://arxiv.org/html/2410.06885v3) | Model authors | Vendor-compiled | Zero-shot WER, similarity, RTF for 2024 systems | paper v3 | Yes | No | 2 |
| 16 | [EmergentTTS-Eval](https://github.com/boson-ai/EmergentTTS-Eval-public) | Boson AI | Vendor | Expressive and hard-text win-rate against a baseline, judged by an LLM; 28 systems, none from 2026 | notes dated "[8-10-25]" | Yes | No | 2 |
| 17 | [InstructTTSEval](https://arxiv.org/html/2506.16381v1) | Academic authors | Yes | Instruction following | 2025 paper plus later vendor rows | Yes | Not applicable (no instruction control) | 2 |
| 18 | [TTSDS2](https://github.com/ttsds/ttsds) | University of Edinburgh | Yes | Distribution distance to real speech; 2022–2024 systems only | public data, read 2026-12-25 | Yes | No | 2, 5 |
| 19 | [Artificial Analysis Pronunciation Robustness](https://artificialanalysis.ai/text-to-speech/models) | Artificial Analysis | Yes | Human-judged pass rate on hard spans, 36 models | 2026-12-25 | No | No | 2 |
| 20 | [KoelLabs pronunciation-control leaderboard](https://huggingface.co/spaces/KoelLabs/TTS-pronunciation-control-EN) | Koel Labs Research | Yes | Whether a system obeys phoneme and stress instructions, 16 systems | 2026-12-25 | Code yes; part of the data restricted | No | 2 |
| 21 | [Async TTS normalisation benchmark](https://huggingface.co/spaces/async-vocie-ai/text-to-speech-normalization-benchmark) | Async | Vendor | Number, date and currency reading; commercial systems only | 2026-12-25 | Data yes | No | 2 |
| 22 | [Coval TTS benchmark](https://benchmarks.coval.ai/tts) | Coval | Yes | Time to first audible sample over the network and WER, 30 hosted models | 7 days to 2026-12-25 | Harness yes; current prompt bank private | No (the vendor ran the harness itself) | 3 |
| 23 | [Artificial Analysis time to first audio and speed](https://artificialanalysis.ai/text-to-speech/models) | Artificial Analysis | Yes | Time to first audible speech and characters per second through provider APIs, 80 rows | 2026-12-25 | No | No | 3 |
| 24 | [nineninesix WebSocket latency benchmark](https://www.nineninesix.ai/blog/tts-latency-benchmark-websocket-2026) | nineninesix | Vendor | First audio byte for Gepard against three commercial APIs | measured 2026-08-18 | Method described only | Gepard 1.0 | 3 |
| 25 | [nineninesix run of Coval's harness](https://www.nineninesix.ai/blog/gepard-coval-tts-leaderboard) | nineninesix | Vendor-run, independent harness | First audible sample and WER, 30 samples | run 2026-08-25 | Fork yes | Gepard 1.0 | 3 |
| 26 | [Picovoice TTS latency benchmark](https://github.com/Picovoice/tts-latency-benchmark) | Picovoice | Vendor | LLM first token to first speech byte, and CPU cost, for on-device engines | read 2026-12-25 | Yes | No | 3, 4 |
| 27 | [Gepard technical report, speed tests](https://arxiv.org/abs/2609.04222) | nineninesix | Vendor | First audio delta, per-stream RTF and aggregate throughput at 1–256 simultaneous streams | report v1 | Sweep folder not located | Gepard 1.0 | 3, 4 |
| 28 | [vLLM-Omni technical report, Table 8](https://arxiv.org/abs/2610.09307) | vLLM project | Yes (serving-engine developers) | First packet, RTF and throughput against concurrency for six open-weight model families on an H200 | 2026-10-07 | Report | No | 4 |
| 29 | [vLLM blog on TTS serving](https://vllm.ai/blog/2026-06-23-vllm-omni-tts) | vLLM project | Yes | Qwen3-TTS first-packet percentiles against concurrency on two H20 GPUs | 2026-06-23 | Post | No | 4 |
| 30 | [Baseten Qwen3-TTS post](https://www.baseten.co/blog/cost-efficient-high-performance-qwen3-tts) | Baseten | Hosting vendor | Throughput, RTF, first audio and price against concurrency on one H100 | 2026-05-14 | Post | No | 4 |
| 31 | [Magni engine post](https://www.magnihq.com/blog/we-made-one-gpu-generate-nearly-19-minutes-of-audio-a-second) | Magni | Engine vendor | Throughput, first audio and playback gaps for Qwen3-TTS at 1–512 clients on one H100 | 2026-12-22 | Post | No | 4 |
| 32 | Vendor latency and speed claims: [Inworld](https://docs.inworld.ai/tts/tts-models.md), [Smallest.ai](https://docs.smallest.ai/models/text-to-speech/benchmarks/latency.md), [Cartesia](https://cartesia.ai/sonic), [Pocket TTS](https://github.com/kyutai-labs/pocket-tts), [KaniTTS-2](https://huggingface.co/nineninesix/kani-tts-2-en) | Each vendor | Vendor | Self-reported first-byte time or real-time factor | read 2026-12-25 | No | KaniTTS-2 (RTF about 0.2 only) | 3, 4 |

- Identified and not usable at this snapshot: `TTS-AGI/Voice-Clone-Arena` and `TTS-AGI/speech-performance-arena` are paused Spaces — [Voice-Clone-Arena Space metadata](https://huggingface.co/api/spaces/TTS-AGI/Voice-Clone-Arena); [speech-performance-arena Space metadata](https://huggingface.co/api/spaces/TTS-AGI/speech-performance-arena)
- No TTS benchmark published by the Pipecat project was found; its Hugging Face organisation holds STT benchmark data and Smart Turn datasets only — [pipecat-ai on Hugging Face](https://huggingface.co/pipecat-ai)

#### Licence and maturity of the open candidates (Hugging Face metadata, read 2026-12-25)

- Licence tag, access gate, creation date and the Hub API's download counter for each candidate. The counter is the API's own rolling figure and is a rough signal of use, not a quality measure. The licence audit is a separate workstream; this table only records the tags — metadata for each row is at `https://huggingface.co/api/models/<repository>`, for example [Qwen3-TTS-12Hz-1.7B-CustomVoice](https://huggingface.co/api/models/Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice), [Phonon 31M](https://huggingface.co/api/models/gradium/phonon-31m-en), [pokka](https://huggingface.co/api/models/bgub/pokka), [Gepard 1.0](https://huggingface.co/api/models/nineninesix/gepard-1.0) and [Gepard 1.1](https://huggingface.co/api/models/nineninesix/gepard-1.1):

| Repository | Licence tag | Gated | Created | Download counter | Commercial use on the tag's face |
|---|---|---|---|---|---|
| `Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice` | apache-2.0 | no | 2026-01-21 | 1,396,763 | yes |
| `Qwen/Qwen3-TTS-12Hz-1.7B-Base` | apache-2.0 | no | 2026-01-21 | 4,530,089 | yes |
| `hexgrad/Kokoro-82M` | apache-2.0 | no | 2024-12-26 | 13,830,024 | yes |
| `gradium/phonon-31m-en` | apache-2.0 | no | 2026-10-19 | 604,368 | yes |
| `Zyphra/ZONOS3-Mini` | apache-2.0 | no | 2026-11-09 | 399,648 | yes |
| `bgub/pokka` | apache-2.0 | no | 2026-12-11 | 0 | yes |
| `maya-research/maya2-native` | apache-2.0 | no | 2026-10-26 | 9,761 | yes |
| `openbmb/VoxCPM2` | apache-2.0 | no | 2026-04-03 | 1,463,165 | yes |
| `OpenMOSS-Team/MOSS-TTS` | apache-2.0 | no | 2026-02-06 | 3,418 | yes |
| `inclusionAI/Ming-3.0-tts-0.5B` | mit | no | 2026-09-22 | 20,095 | yes |
| `ResembleAI/chatterbox` | mit | no | 2025-04-24 | 4,456,140 | yes |
| `tencent/AuK` | mit | no | 2026-08-18 | 1,117 | yes |
| `ydqmkkx/GibbsTTS` | mit | no | 2026-05-10 | 0 | yes |
| `canopylabs/orpheus-3b-0.1-ft` | apache-2.0 | yes (automatic) | 2025-03-17 | 9,845 | yes |
| `sesame/csm-1b` | apache-2.0 | yes (automatic) | 2025-03-06 | 5,218 | yes |
| `kyutai/pocket-tts` | cc-by-4.0 | yes (automatic) | 2025-12-29 | 1,381 | yes, with attribution |
| `nineninesix/gepard-1.0` | apache-2.0 | no | 2026-06-22 | 106,665 | yes (codec under a separate NVIDIA licence) |
| `nineninesix/gepard-1.1` | apache-2.0 | no | 2026-09-05 | 603 | yes (same codec) |
| `nineninesix/kani-tts-2-en` | other: `lfm1.0` | no | 2026-02-12 | 435 | not established here |
| `neuphonic/neutts-mini-1` | other: `neutts-open-license-1.1` | yes (automatic) | 2026-12-15 | 3,506 | not established here |
| `nvidia/magpie_tts_multilingual_357m` | other: `nvidia-open-model-license` | no | 2025-12-11 | 20,385 | Artificial Analysis flags it as commercially usable |
| `fishaudio/drama-3` | other: `fish-audio-community-license` | no | 2026-10-01 | 190,434 | Artificial Analysis flags it as NOT commercial |
| `k2-fsa/OmniVoice` | none in metadata; the leaderboard lists cc-by-nc | no | 2026-03-30 | 2,891,739 | no, per the leaderboard |

- Gepard's weights are Apache-2.0, but the codec it loads at run time (`nvidia/nemo-nano-codec-22khz-1.89kbps-21.5fps`) "is not covered by Apache 2.0" and is governed by the NVIDIA Open Model License Agreement — [gepard-inference README](https://github.com/nineninesix-ai/gepard-inference)
- Of the Phonon family only the 31M English model is Apache-2.0; the 4.5M, 6.8M, 13.3M and 40M variants are listed as CC-BY-NC-4.0 — [Open TTS Leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard)

#### (a) English, real time, served on a GPU: candidates and their evidence

- Preference columns are Artificial Analysis Provider Voice Elo (rank of 113) and its customer-service and assistants boards (ranks of 109 and 106). Error columns are the Hugging Face Open TTS Leaderboard English five-set average (rank of 57) and its hard-sentence set. First chunk is the leaderboard's in-process H200 median. Sources — [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice); [Open TTS Leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard); [vLLM-Omni report](https://arxiv.org/abs/2610.09307); [Coval latency API](https://benchmarks-api-6wxgp27p2a-ue.a.run.app/v3/tts/latency?window=7d); [Coval Voice Arena API](https://benchmarks.coval.ai/api/arena/leaderboard); [YodaLingua API](https://thomcles-yodalingua-tts-arena.hf.space/api/leaderboard/en); [TTS Arena V2 API](https://tts-agi-tts-arena-v2.hf.space/api/models); [Vapi API](https://humannessindex.vapi.ai/api/models); [VoiceHub leaderboard file](https://huggingface.co/spaces/VoiceHub/voicehub-arena/blob/main/data/leaderboard.csv); [Gepard technical report](https://arxiv.org/abs/2609.04222):

| Model | Licence tag | Blind preference | English error: five-set average / hard text | First chunk, H200 in-process | Speed and concurrency evidence | Main limits shown by the data |
|---|---|---|---|---|---|---|
| Qwen3-TTS-12Hz-1.7B (CustomVoice) | apache-2.0 | None for the open checkpoint on Artificial Analysis. YodaLingua (Base checkpoint) 1024.0, 9th of 18, provisional at 60 votes. Alibaba's hosted "Qwen3 TTS" APIs are #99 and #102 of 113, and `alibaba/qwen3-tts-flash-realtime` is #22 of 24 on Coval's arena (25 wins, 75 losses) | 2.87% (#27) / 11.38% | 15.1 ms under audio.cpp, 17.9 ms under photon; 279.6 ms on the leaderboard's default backend (faster-qwen3-tts) | vLLM-Omni on an H200, preset voice: 29.1 ms median first packet and 612 audio-seconds per second at 64 streams. A hosted deployment (`nari/qwen3-tts-fast`) is #7 of 30 on Coval at 76.5 ms | Needs an optimised engine; weak on hard text; no good listening evidence |
| Phonon 31M English | apache-2.0 | 1105.0 ±12 (#52); customer service 1204.8 ±25 (#38); assistants 1086.2 ±32 (#61) | 1.66% (#8) / 5.27% | Not run on GPU; 19.5 ms on 8 vCPUs | Streaming RTFx 16.26 on 8 vCPUs | English only; no concurrency measurement; cloning similarity 58.8; its hard-text score is on a set written by its own vendor |
| Kokoro-82M | apache-2.0 | 1059.5 ±10 (#75); customer service 1062.6 ±25 (#88); assistants 1049.2 ±28 (#77); TTS Arena V2 1476 ±21 (#29 of 51) | 1.84% (#12) / 6.64% | 88.5 ms, for a whole sentence (no chunk streaming) | RTFx 73.29 batched, 47.78 at batch 1 | Last of 36 on human-judged pronunciation (55.5%); no cloning |
| Ming-3.0-tts-0.5B | mit | 1174.8 ±11 (#31); customer service 1246.3 ±22 (#27); assistants 1200.1 ±29 (#28) | 3.10% (#28) / 12.72% | 148.7 ms | 1.12× real time at batch 1 on an H200 and 0.66× on an A100 | Slower than playback on an A100 |
| ZONOS3-Mini | apache-2.0 | None (the older Zonos v0.1 is the 1000-point anchor, #95) | 2.48% (#21) / 8.79% | 9.8 ms | RTFx 65.47 batched, 17.00 at batch 1 | No listening evidence; no concurrency measurement |
| maya2-native | apache-2.0 | None (the older Maya1: 1047.6, #79) | 2.12% (#15) / 6.48% | 14.3 ms | RTFx 99.48 batched, 7.44 at batch 1 | No listening evidence for this version |
| pokka | apache-2.0 | None | 1.44% (#4) / 4.27% | Not run on an H200; 13.5 ms on an A100 | RTFx 57.54 batched; 46.93 at batch 1 on an A100 | Repository two weeks old; no listening evidence; cloning similarity 50.8 |
| Chatterbox | mit | 1021.5 ±11 (#93); customer service 1010.8 ±32 (#93); assistants 981.9 ±30 (#93); TTS Arena V2 1489 ±20 (#26 of 51) | 3.75% (#43) / 14.87% | Not on the streaming tab | RTFx 2.18 batched | Slow reference implementation; weak on hard text |
| Orpheus 3B | apache-2.0, gated | Vapi Elo 1253.7 with a cloned voice (likely #3–8 of 32) | Not on the leaderboard; VoiceHub WER 2.00% | None measured | RTF 2.58 on an A100 in the reference implementation, slower than real time | No latency or optimised-serving measurement found |
| Gepard 1.0 | apache-2.0 | None | None independent (vendor: Seed-TTS-eval WER 3.6%) | None independent (vendor: 46 ms first delta, one stream) | Vendor: 157 ms at 32 and 342 ms at 128 simultaneous streams | No independent evidence on any axis |

#### (b) Multilingual, real time: candidates and their evidence

- Error rates are from the Hugging Face Open TTS Leaderboard: the nine-language fixed-voice table (rank among the 12 models with all nine languages), the four languages Gepard supports, and the nine-language cloning table (rank among 11). The Gepard row is from the vendor's own benchmark on a different test set and is not comparable with the rows above it — [Open TTS Leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard); [vLLM-Omni report](https://arxiv.org/abs/2610.09307); [Gepard 1.1 benchmark report](https://huggingface.co/nineninesix/gepard-1.1/blob/main/BENCHMARK_REPORT.md); [Gepard technical report](https://arxiv.org/abs/2609.04222):

| Model | Licence tag | Nine languages, fixed voice: average error (rank) | English / Spanish / Portuguese / Dutch error % | Nine languages, cloning: error / similarity ×100 (rank) | Speed | Notes |
|---|---|---|---|---|---|---|
| pokka | apache-2.0 | 2.85% (#2) | 1.44 / 2.90 / 4.11 / 4.30 (average 3.19, #1 of 11 with all four) | 4.37% / 61.3 (#11) | RTFx 63.29; first chunk 13.5 ms on an A100 | Best commercially usable fixed-voice row; weak cloning; two weeks old |
| pokka (Mini) | apache-2.0 | 2.89% (#3) | 1.50 / 2.30 / 4.48 / not evaluated | 2.39% / 57.8 (#4) | RTFx 142.45; first chunk 5.1 ms on an A100, 78.0 ms on 8 vCPUs | 0.12 B parameters |
| Qwen3-TTS-12Hz-1.7B | apache-2.0 | 5.59% (#8); Portuguese 13.05, German 8.91, French 7.68, Spanish 6.78 | 2.87 / 6.78 / 13.05 / not evaluated | Base checkpoint: 2.20% / 76.7 (#3) | RTFx 12.26; optimised engines as in table (a) | Preset voices are much weaker than cloning mode in Spanish, French, German and Portuguese |
| ZONOS3-Mini | apache-2.0 | 4.29% over 8 of 9 (no Japanese) | 2.48 / 4.61 / 7.81 / not evaluated; in cloning mode 1.00 / 1.40 / 1.58 / 2.72 | 2.41% / 74.1 (#5) | RTFx 70.51; first chunk 9.8 ms on an H200 | Second on Gepard's four languages in cloning mode (1.68%) |
| MOSS-TTS | apache-2.0 | 5.30% (#6) | 3.80 / 6.12 / 10.29 / not evaluated | 3.04% / 76.0 (#8) | RTFx 21.49; vLLM-Omni, MOSS-TTS-Local variant in cloning mode: 27.6 ms first packet at 1 stream, 145.2 ms at 64 | 8.49 B parameters |
| VoxCPM2 | apache-2.0 | 5.33% (#7) | 5.27 / 6.31 / 10.06 / 4.42 | 2.88% / 79.4 (#7) | RTFx 1.83; under audio.cpp first chunk 38.6 ms and RTFx 6.11 | Slow in its reference implementation |
| Kokoro-82M | apache-2.0 | 3.03% over 7 of 9 (no German or Korean) | 1.84 / 3.00 / 3.71 / not evaluated | No cloning | RTFx 84.99 | Not chunk-streaming |
| Chatterbox Multilingual | mit | 12.05% over 8 of 9 | not evaluated / 13.62 / 16.00 / 7.82 | 4.59% over 7 of 9 / 72.1 | RTFx 1.70 | Slow and inaccurate with fixed voices |
| neutts-mini-1 (licence not established) | `neutts-open-license-1.1` | 2.36% (#1) | 1.07 / 2.12 / 3.72 / not evaluated | 1.94% / 67.6 (#1) | RTFx 22.80 on CPU | Best row on both tables; custom licence |
| OmniVoice (non-commercial) | cc-by-nc as listed | 3.45% (#4) | 3.94 / 4.12 / 6.28 / 2.12 | 1.99% / 80.1 (#2) | RTFx 40.02 | Reference point only |
| Gepard 1.1 | apache-2.0 | Not on the leaderboard | Vendor benchmark, WER 0.0675 / 0.0760 / 0.1510 / 0.0626, which is 0.87× / 1.24× / 2.05× / 1.63× the WER of the human recordings | None independent | Vendor only | The vendor's report describes "a pronounced degradation of the audio interface outside the English domain, restricting the practical application of the current version for multilingual synthesis" |

- Blind listening evidence in other languages exists only on the Artificial Analysis cloned-voice boards, where the two open rows flagged as commercially usable (Magpie TTS Zeroshot and OpenVoice v2) sit at or near the bottom of every language board they appear on — [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/controlled-voice)
- The pokka card lists English, Spanish, French, German, Italian, Portuguese, Russian, Arabic, Chinese, Japanese, Korean, Hindi, Czech and Ukrainian among its languages; the ZONOS3-Mini card lists Dutch among its languages — [pokka metadata](https://huggingface.co/api/models/bgub/pokka); [ZONOS3-Mini metadata](https://huggingface.co/api/models/Zyphra/ZONOS3-Mini)

#### (c) CPU only: candidates and their evidence

- Streaming figures are from the Hugging Face Open TTS Leaderboard's CPU tab (8 vCPUs, 32 GB, batch 1) unless a row says otherwise — [Open TTS Leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard); [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice); [Banaxi-Tech TTS Arena](https://huggingface.co/spaces/Banaxi-Tech/TTS-Arena); [Picovoice docs](https://picovoice.ai/docs/benchmark/tts/); [KoelLabs leaderboard](https://huggingface.co/spaces/KoelLabs/TTS-pronunciation-control-EN); [gepard-inference README](https://github.com/nineninesix-ai/gepard-inference):

| Model | Licence tag | Size (B parameters) | First chunk p50 / p95, ms | Streaming RTFx | English error: five-set average / hard text | Blind preference | Notes |
|---|---|---|---|---|---|---|---|
| Phonon 31M English | apache-2.0 | 0.0411 | 19.5 / 28.4 | 16.26 | 1.66% / 5.27% | Artificial Analysis 1105.0 (#52 of 113); Banaxi 1051.5 (#2 of 10) | English only |
| pokka (Mini) | apache-2.0 | 0.12 | 78.0 / 187.9 | 9.90 | 1.50% / 4.24% | None | Nine-language average 2.89% |
| nano-edge-tts-standalone | apache-2.0 | 0.0033 | 43.6 / 84.2 | 39.14 | 2.19% / 8.26% | None | One of several community models under 10M parameters on the board |
| Pocket TTS | cc-by-4.0, gated | 0.1 | 125.9 / 164.9 (73.6 / 182.3 under audio.cpp) | 3.19 | 3.17% / 13.03% | None | Six of nine languages at 10.14% average; Picovoice core-hour ratio 0.37 |
| ZONOS3-Mini | apache-2.0 | 0.8 | 163.2 / 228.3 | 3.11 | 2.48% / 8.79% | None | Also the fastest first chunk on GPU |
| Kokoro-82M | apache-2.0 | 0.08 | 852.2 / 2,373.6 | 5.46 | 1.84% / 6.64% | Artificial Analysis 1059.5 (#75 of 113); Banaxi 1123.7 (#1 of 10) | Synthesises a sentence at a time; Picovoice core-hour ratio 1.3 |
| Piper | voices repository tagged mit | not listed | Not on the board. Picovoice: 1,720 ms from first LLM token to first speech byte; core-hour ratio 0.35 | not listed | None found | Banaxi 938.0 (#7 of 10) | KoelLabs phoneme control 53.3% (#8 of 16) |
| neutts-mini-1 (licence not established) | `neutts-open-license-1.1` | 0.047 | 28.2 / 41.0 | 19.62 | 1.07% / 2.46% | None | Best accuracy on the board |
| Gepard | apache-2.0 | about 0.556 | No CPU figure published; the vendor's inference stack "Requires a CUDA GPU and Python 3.12" | none | none | None | Not a CPU candidate |

#### (d) Voice cloning: candidates and their evidence

- Preference is the Artificial Analysis Controlled Voice board for English (59 models). Objective columns are the Hugging Face Open TTS Leaderboard cloning tables (English, rank of 26; nine languages, rank of 11) and VoiceHub's native-method campaign. Gepard's similarity is from its vendor's table, which reads 0.11–0.20 higher than the leaderboard for every shared model and so cannot be placed on the leaderboard's scale — [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/controlled-voice); [Open TTS Leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard); [VoiceHub native-method file](https://huggingface.co/spaces/VoiceHub/voicehub-arena/blob/main/data/native-comparison.csv); [vLLM-Omni report](https://arxiv.org/abs/2610.09307); [Gepard 1.0 model card](https://huggingface.co/nineninesix/gepard-1.0):

| Model | Licence tag | Blind preference, cloned voice | English cloning: error / similarity ×100 (rank) | Nine-language cloning: error / similarity ×100 (rank) | VoiceHub: WER % / similarity | Speed |
|---|---|---|---|---|---|---|
| Qwen3-TTS-12Hz-1.7B-Base | apache-2.0 | Not listed as open weights | 0.82% / 72.91 (#8) | 2.20% / 76.71 (#3) | 1.06 / 0.715 | RTFx 9.40; vLLM-Omni cloning 24.9 ms first packet at 1 stream, 220.9 ms at 64 |
| ZONOS3-Mini | apache-2.0 | Not listed | 1.00% / 70.48 (#14) | 2.41% / 74.10 (#5) | Not run | RTFx 69.20 |
| tencent/AuK | mit | Not listed | 1.02% / 80.77 (#15; highest similarity of 26) | Not in the table | Not run | RTFx 4.51 |
| VoxCPM2 | apache-2.0 | Not listed | 1.68% / 75.79 (#21) | 2.88% / 79.35 (#7) | 1.15 / 0.681 (0.751 in `ultimate_clone` mode) | RTFx 1.80 |
| GibbsTTS | mit | Not listed | 1.44% / 74.50 (#20) | Not in the table | Not run | RTFx 24.12 |
| MOSS-TTS | apache-2.0 | Only the closed MOSS-TTS-2.0-Pro-Preview is listed (#2) | 0.95% / 71.69 (#13) | 3.04% / 75.98 (#8) | Not run | RTFx 15.33; vLLM-Omni, MOSS-TTS-Local variant: 145.2 ms first packet at 64 streams |
| Ming-3.0-tts-0.5B | mit | 1072.0 ±12 (#24), the best open row | 4.04% / 67.22 (#26, last) | 7.76% over 7 of 9 / 70.07 | Not run | RTFx 1.11 |
| Chatterbox | mit | 934.0 ±13 (#54) | Seed-TTS-eval only: 1.07% / 59.51 (#21 of 29) | Multilingual variant: 4.59% over 7 of 9 / 72.09 | 1.22 / 0.595 | RTFx 2.02 |
| Phonon 31M English | apache-2.0 | Not listed | 0.72% / 58.78 (#2 on error) | English only | Not run | RTFx 3.11 on CPU |
| Pocket TTS | cc-by-4.0 | Not listed | 0.88% / 54.08 (#11) | 6.20% over 6 of 9 / 58.00 | Not run | RTFx 9.04 |
| Gepard 1.0 | apache-2.0 | Not listed | Not listed. Vendor table: similarity 0.585, the lowest of seven models | None | Not run | Vendor only |
| Commercial reference rows | closed | QwenAudio4-TTS-Preview 1265.0 ±17 (#1); Eleven v4 1158.7 ±10 (#12); Sonic 3.6 1158.7 ±10 (#13) | Not on the leaderboard | Not on the leaderboard | Not run | — |

#### Distance from open models to the best commercial systems, axis by axis

- Each row uses one board only, so the gaps are valid within a row and not across rows — [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice); [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/controlled-voice); [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/models); [Vapi API](https://humannessindex.vapi.ai/api/models); [TTS Arena V2 domain API](https://tts-agi-tts-arena-v2.hf.space/api/leaderboard?type=tts&domain=conversational); [Coval latency API](https://benchmarks-api-6wxgp27p2a-ue.a.run.app/v3/tts/latency?window=7d); [Coval quality API](https://benchmarks-api-6wxgp27p2a-ue.a.run.app/v3/tts/quality):

| Axis and board | Best commercial rows | Best open-weights row, any licence | Best open row flagged or tagged for commercial use | Gap for the commercially usable row |
|---|---|---|---|---|
| Blind preference, stock voices (Artificial Analysis, pooled) | Qwen-Audio-3.1-TTS-Plus 1360.3 ±17 (#1); Eleven v4 1342.0 ±13 (#5) | Fish Audio Drama 3 1281.2 ±14 (#12) | Ming-3.0-tts 1174.8 ±11 (#31). Fast enough for live use: Phonon 31M 1105.0 ±12 (#52) | Ming: 167 below Eleven v4, 185 below #1. Phonon 31M: 237 and 255 |
| Same board, customer-service prompts | Eleven v4 1398.1 ±25 (#1) | Drama 3 1344.3 ±26 (#9) | Ming-3.0-tts 1246.3 ±22 (#27); Phonon 31M 1204.8 ±25 (#38) | 152 and 193 below Eleven v4 |
| Same board, assistants prompts | Mistral Voxtral 3.1 TTS 1392.1 ±43 (#1); Eleven v4 1353.5 ±33 (#4) | Drama 3 1293.3 ±34 (#12) | Ming-3.0-tts 1200.1 ±29 (#28); Phonon 31M 1086.2 ±32 (#61) | 153 and 267 below Eleven v4; 192 and 306 below #1 |
| Blind preference, cloned voice (Artificial Analysis, English) | QwenAudio4-TTS-Preview 1265.0 ±17 (#1); Eleven v4 1158.7 ±10 (#12) | Ming-3.0-tts 1072.0 ±12 (#24) | The same row | 87 below Eleven v4, 193 below #1 |
| Cloned voice on a support script (Vapi) | Eleven v3 1284.8, humanness 98 (the human recording is 1291.0) | Orpheus 1253.7, humanness 88 | The same row (apache-2.0 tag) | 31 Elo below Eleven v3 |
| Crowd votes, conversational prompts (TTS Arena V2) | MiniMax Speech 02 HD 1629 ±38 (#1); Eleven Turbo v2.5 1544 ±42 | Chatterbox 1481 ±34 (#13 of 22) | The same row (mit) | 148 below #1, 63 below Eleven Turbo v2.5 |
| Human-judged pronunciation of hard spans (Artificial Analysis) | Fish Audio S3 Pro 95.8%; Eleven v4 91.7%; Sonic 3.6 74.4% | Fish Audio Drama 3 94.6% | Ming-3.0-tts 93.2%; then Magpie 60.2% and Kokoro 55.5% | Ming is 2.6 points below the best and above Eleven v4; Kokoro is 40 points below |
| Intelligibility through hosted APIs (Coval WER) | Commercial rows span 1.26–2.66%; Sonic 3.6 1.32%, Eleven v4 Turbo 1.53%, Eleven Flash v2.5 1.71% | Hosted open-weight rows: `guava/daytona-tts` 1.53%, `baseten/qwen3-tts-1.7b` 1.61%, `nari/qwen3-tts-fast` 1.65% | The Qwen3-TTS rows (apache-2.0 weights) | Inside the commercial range |
| Time to first audible sample over the network (Coval, 7-day median) | Palabra 31.8 ms (#1); Eleven v4 Turbo 186.6 ms; Eleven Flash v2.5 227.5 ms; Sonic 3.6 290.4 ms | `nari/qwen3-tts-fast` 76.5 ms (#7 of 30) | The same row | 45 ms behind the fastest API; ahead of 23 of the 30 rows |

#### Where Gepard sits on each axis

- Independent evidence for each candidate, by axis. "Yes" means at least one benchmark not run by the model's vendor has a result for it. Compiled from the tables in sections 1–5 — [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice); [Open TTS Leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard); [vLLM-Omni report](https://arxiv.org/abs/2610.09307); [VoiceHub leaderboard file](https://huggingface.co/spaces/VoiceHub/voicehub-arena/blob/main/data/leaderboard.csv); [Vapi API](https://humannessindex.vapi.ai/api/models); [TTS Arena V2 API](https://tts-agi-tts-arena-v2.hf.space/api/models); [YodaLingua API](https://thomcles-yodalingua-tts-arena.hf.space/api/leaderboard/en):

| Model | Blind preference | Accuracy | Hard text or pronunciation | Streaming latency | Concurrency curve | Cloning |
|---|---|---|---|---|---|---|
| Qwen3-TTS-12Hz-1.7B | Provisional only (YodaLingua) | Yes | Yes | Yes | Yes (vLLM-Omni) | Yes |
| Phonon 31M English | Yes | Yes | Yes (vendor-authored set) | Yes (CPU) | No | Yes |
| Kokoro-82M | Yes | Yes | Yes | Yes | No | Not applicable |
| Ming-3.0-tts-0.5B | Yes | Yes | Yes | Yes | No | Yes |
| ZONOS3-Mini | No | Yes | Yes | Yes | No | Yes |
| pokka | No | Yes | Yes | Yes (A100 and CPU) | No | Yes |
| Chatterbox | Yes | Yes | Yes | No | No | Yes |
| Orpheus 3B | Yes (Vapi) | VoiceHub only | EmergentTTS-Eval only (2025) | No | No | Vapi only |
| Gepard 1.0 / 1.1 | No | No | No | No | No | No |

- Gepard, axis by axis, with the vendor's own figure beside the best independently measured open alternative — [Gepard technical report](https://arxiv.org/abs/2609.04222); [Gepard 1.0 model card](https://huggingface.co/nineninesix/gepard-1.0); [Gepard 1.1 benchmark report](https://huggingface.co/nineninesix/gepard-1.1/blob/main/BENCHMARK_REPORT.md); [nineninesix WebSocket post](https://www.nineninesix.ai/blog/tts-latency-benchmark-websocket-2026); [nineninesix Coval post](https://www.nineninesix.ai/blog/gepard-coval-tts-leaderboard); [gepard-inference README](https://github.com/nineninesix-ai/gepard-inference); [Open TTS Leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard); [vLLM-Omni report](https://arxiv.org/abs/2610.09307); [Artificial Analysis](https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice):

| Axis | Gepard (vendor-run) | Same vendor harness, other models | Best independently measured open alternative |
|---|---|---|---|
| Blind preference | None | None | Ming-3.0-tts 1174.8, Phonon 31M 1105.0, Kokoro 1059.5 on Artificial Analysis |
| Intelligibility, Seed-TTS-eval | WER 0.036 | Kokoro 0.017, Qwen3-TTS 0.017, ElevenLabs 0.014, Cartesia 0.015; Chatterbox 0.063. The report says the ElevenLabs, Grok-TTS, Cartesia and Kokoro group had "zero hard failures" | 51 of 66 models at or below 1.3% on the open leaderboard |
| Predicted naturalness | NISQA 4.25, UTMOS 2.64 | Kokoro 5.05 and 3.18; Cartesia 4.82 and 3.39; ElevenLabs 4.78 and 2.95; VibeVoice 4.17 and 2.93 | Not comparable across harnesses |
| Hard text (numbers, dates, URLs) | Not tested; the vendor benchmark has "No digits, no abbreviations, no long-form text" | None | pokka 4.27%, Phonon 31M 5.27%, Kokoro 6.64% on the leaderboard's hard set |
| One- and two-word replies | Released model 63.5% clean on the vendor's worst-case single-word test, up from 26.8% | Not run for other models | Not measured for other open models |
| Languages | English, Mexican Spanish, Brazilian Portuguese, Dutch; WER 0.87×, 1.24×, 2.05× and 1.63× the human recordings | None | pokka 1.44 / 2.90 / 4.11 / 4.30% on the same four languages |
| First audio, one stream | 46 ms first delta on localhost; 49.4–50.1 ms first byte over the network; 68.7 ms first audible (30 samples) | Cartesia Sonic 3.5 94.5–122.6 ms, ElevenLabs Flash v2.5 175.2–186.5 ms first byte in the vendor's test | 9.8–17.9 ms first chunk in-process on an H200 (ZONOS3-Mini, maya2-native, Qwen3-TTS on optimised runtimes); 76.5 ms first audible over the network for hosted Qwen3-TTS |
| First audio under load | 157 ms at 32, 342 ms at 128, 716 ms at 256 simultaneous streams (burst, 96 GB GPU) | None | Qwen3-TTS preset voice 29.1 ms at 64 streams (closed loop, H200) |
| Per-stream speed under load | RTF 0.221 at 32, 0.710 at 128, 1.214 at 256 | None | Qwen3-TTS preset voice RTF 0.100 at 64 streams |
| Voice cloning | Similarity 0.585, lowest of seven; "Proof of Concept" | Fish-S2 0.789 to VoxCPM2 0.867 | Qwen3-TTS-Base 0.82% error and similarity 72.9; AuK similarity 80.8 |
| CPU | Not supported by the published stack | None | Phonon 31M 19.5 ms first chunk on 8 vCPUs |
| Licence | apache-2.0 weights; codec under the NVIDIA Open Model License | — | Qwen3-TTS, Phonon 31M, Kokoro, ZONOS3-Mini and pokka are apache-2.0 |

- The vendor's own summary of where the model stands: "We do not claim parity with these systems"; the release is "v0.0.1"; cloning is in "Proof of Concept status"; and non-English quality shows "a pronounced degradation" — [Gepard technical report](https://arxiv.org/abs/2609.04222)
- The vendor's server speaks Cartesia's wire protocol, so it is driven from Pipecat through the Cartesia service with a changed base URL; each sentence is "an independent generation, so prosody resets at sentence boundaries" — [gepard-vllm README](https://github.com/nineninesix-ai/gepard-vllm)
- Uptake differs sharply between the two releases: the Hub API's download counter reads 106,665 for Gepard 1.0 and 603 for Gepard 1.1 — [Gepard 1.0 metadata](https://huggingface.co/api/models/nineninesix/gepard-1.0); [Gepard 1.1 metadata](https://huggingface.co/api/models/nineninesix/gepard-1.1)

### Inferences
- **(a) English, real time, GPU.** No open model leads on every axis, so the answer depends on which evidence is weighted.
  - On serving evidence the choice is Qwen3-TTS-12Hz-1.7B (Apache-2.0). It is the only open model with a third-party concurrency curve that stays under 30 ms to first packet at 64 streams, it streams a first chunk in 15–18 ms on optimised runtimes, and a hosted deployment of it is seventh of 30 on an independent network-latency board. Its weaknesses are real: 11.38% error on hard text, a reference implementation that is slower than real time on an A100 (RTF 1.77 on VoiceHub), so an optimised engine is mandatory, and no good listening evidence. The hosted Alibaba APIs that share its name rank near the bottom of two arenas; whether they serve the same weights is not established, but it is the only listening signal there is.
  - On listening evidence the choice is Phonon 31M English (Apache-2.0). It is the highest-ranked commercially usable open model on Artificial Analysis that can run in real time (1105.0, above ElevenLabs Turbo v2.5 at 1093.3 and Flash v2.5 at 1074.4), it is eighth of 57 on accuracy, and it does not need the GPU at all. Its standing depends on the script: #38 of 109 on customer-service prompts, #61 of 106 on assistants prompts (level with those two ElevenLabs models) and #88 of 106 on entertainment prompts. It is English only, its concurrency has not been measured by anyone, and its good hard-text score comes from a test set its own vendor wrote.
  - Kokoro (Apache-2.0) remains the low-risk baseline: the most downloaded of the candidates, accurate on read speech, and joint second of 16 at obeying phoneme input. It is 282 Elo below Eleven v4, last on human-judged pronunciation of numbers and codes, and it does not stream within a sentence.
  - Ming-3.0-tts (MIT) has the best listening rank of any commercially usable open model and is ruled out for live calls by speed (1.12× real time on an H200, 0.66× on an A100).
  - ZONOS3-Mini, maya2-native and pokka (all Apache-2.0) have the best automatic numbers and the fastest first chunks, and no listening evidence. They are candidates for an in-house listening test, not safe defaults.
- **(b) Multilingual, real time.** For fixed voices the best commercially usable row is pokka (2.85% over nine languages, and 3.19% on Gepard's four languages with Dutch at 4.30%; the next commercially usable rows covering all four are Supertonic-3 at 5.49% under an OpenRAIL-M licence and VoxCPM2 at 6.51%), with the caveats that its repository is two weeks old, the Hub counter shows no downloads and nobody has listened to it blind. The better-established route is Qwen3-TTS-12Hz-1.7B-Base driven in cloning mode with a reference clip for each language (2.20% over nine languages, third of 11, with serving evidence); its preset voices are much weaker in Spanish, French, German and Portuguese (6.78–13.05%). ZONOS3-Mini (2.41% in cloning mode, Dutch included) is the fastest alternative. Kokoro covers seven of the nine languages at 3.03% and is the cheapest fallback where its voices are acceptable.
- **(c) CPU only.** Phonon 31M English (Apache-2.0) is the best-supported choice: 19.5 ms to first chunk on 8 vCPUs, 16× real time, and a listening rank above Kokoro on Artificial Analysis. For other languages the leaderboard points to pokka Mini (Apache-2.0; 78 ms; 2.89% over nine languages), with the same maturity caveat as pokka. Pocket TTS (CC-BY-4.0; 126 ms), from Kyutai, adds voice cloning, but it is weak in Spanish, German and Portuguese (13.66–16.21% error). Kokoro is usable on CPU only where about 0.85 s to first audio is acceptable. Piper has almost no benchmark coverage; what exists says it is cheap to run (0.35 core-hours per audio hour) and middling in preference among tiny models.
- **(d) Voice cloning.** Qwen3-TTS-12Hz-1.7B-Base (Apache-2.0) is the balanced choice: 0.82% error with similarity 72.9 in English, third of 11 across nine languages, two independent harnesses that agree (0.715 on VoiceHub), and a measured concurrency curve. tencent/AuK (MIT) and VoxCPM2 (Apache-2.0) clone more faithfully (similarity 80.8 and 75.8) but run at 4.5× and 1.8× real time in batch, which is marginal for live use. ZONOS3-Mini is the fast option (similarity 70.5 at RTFx 69). Ming-3.0-tts is the only commercially usable open model with listening evidence for cloning, and it is both slow and the least accurate of 26 on the leaderboard's English cloning sets.
- **How far behind the best commercial systems.** The gap is in how the voice sounds, not in accuracy or speed.
  - Blind preference with stock voices: on the usual 400-point Elo scale, Eleven v4 would be expected to be preferred about 72% of the time against Ming-3.0-tts (167 Elo) and about 80% against Phonon 31M (237 Elo). On customer-service prompts the figures are about 71% and 75% (152 and 193 Elo), and on assistants prompts about 71% and 82% (153 and 267 Elo). If non-commercial weights were allowed, Fish Audio Drama 3 would close most of it (61 Elo, about 59%).
  - Cloned voices: about 62% for Eleven v4 against the best open model (87 Elo), and about 75% for the board leader (193 Elo).
  - Pronunciation of hard spans: no gap at the top (Ming-3.0-tts 93.2% against Eleven v4 91.7%), but that model is too slow for live use; the open models that are fast enough and have been tested are far behind (Kokoro 55.5%, Magpie 60.2%), and the rest have not been tested by humans.
  - Read-speech WER and network latency: no gap. Hosted Qwen3-TTS is inside the commercial WER range and faster to first audible sample than ElevenLabs and Cartesia on Coval's board.
- **Where Gepard sits.** Gepard is the only candidate in this file with no independent evidence on any axis. What its vendor has published is unusually candid, and read as a whole it describes an early release: quality behind Kokoro (a model one-seventh its size) and behind three commercial systems on the vendor's own harness, 1.6 to 2.4 times the WER of every other open model in its cloning table except Chatterbox, the lowest speaker similarity, a documented failure mode on one-word replies, weak Portuguese and Dutch, and a first-audio time that is excellent for one stream and ordinary under load. Its real advantages are the Apache-2.0 weights, a server that plugs into Pipecat through an existing service, and a vendor that publishes its failure analysis. On the published numbers it is not the strongest open choice for any of the four uses above.
- **What to do before committing to Gepard.** Every missing number can be produced with open harnesses already described in this file.
  - Quality on the open leaderboard's harness: add a Gepard backend and run the English sets including the hard-sentence set, then Spanish, Portuguese and Dutch, and read the result against the tables in section 2 (`bash <backend>/submit_jobs.sh`, then `python scripts/score_model.py`).
  - Latency as a caller hears it: run Coval's probe from the deployment region against the self-hosted endpoint, so the figure is first audible sample and includes leading silence, and run the leaderboard's `--ttfa_probe` for the in-process figure.
  - Concurrency at the planned load, in a closed loop and not a burst, at 8, 16, 32 and 64 streams: record median and 95th-percentile first audio, per-stream RTF and playback gaps, and run Qwen3-TTS under vLLM-Omni on the same GPU as the control.
  - A short-utterance regression set for every production voice ("Yes.", "Sure.", "One moment."), counting empty, truncated and runaway outputs over several hundred generations.
  - A hard-text set from the product's own domain (order numbers, dates, prices, URLs), after the pipeline's text normalisation.
  - A blind A/B listening test on real agent scripts against Kokoro, Phonon 31M, Qwen3-TTS and one commercial voice. The TTS Arena V2 code is Apache-2.0 and can be self-hosted for this.
- **A reasonable default while that evidence is missing** is to build the pipeline so the TTS service is swappable, and to treat Qwen3-TTS-12Hz-1.7B (GPU) and Phonon 31M or Kokoro (CPU, English) as the reference implementations against which Gepard has to earn its place.
- **Reading rules that follow from the conflicts in this file.**
  - Elo is valid only inside one board; the same model moves by hundreds of points between boards.
  - WER and speaker similarity are valid only inside one harness; the same model differs by a factor of 2–6 in WER and by 0.11–0.20 in similarity between harnesses.
  - A latency figure means nothing without its clock: first byte, first chunk and first audible sample differ by up to 350 ms for the same API.
  - A single-stream figure says nothing about a loaded server; ask for the curve.
  - A vendor's table is evidence about the vendor's model relative to the others in that table, and nothing more.
  - "Open weights" on a board is not "usable commercially": the three best open models on Artificial Analysis are all non-commercial.
  - A leaderboard rank on automatic metrics is not a listening result: three of the top five rows on the open leaderboard's English table (neutts-mini-1 and the two pokka sizes) come from repositories created in December 2026 and appear on no arena.

### Gaps
- Gepard and KaniTTS have no independent result on any human-preference arena, automatic quality benchmark, latency board, concurrency study or cloning benchmark found. Every Gepard number in this file comes from nineninesix.
- No open model has all six kinds of independent evidence. Qwen3-TTS lacks reliable listening evidence; Phonon 31M, Kokoro, Ming-3.0-tts, ZONOS3-Mini and pokka lack a concurrency curve; pokka, ZONOS3-Mini and maya2-native lack any blind listening result.
- It is not established whether Alibaba's hosted "Qwen3 TTS" APIs, which rank poorly on two arenas, serve the same weights as the open Qwen3-TTS-12Hz checkpoints.
- No blind listening evidence exists for a commercially usable open model in any language other than English, apart from two models at the bottom of the Artificial Analysis language boards.
- The commercial-use column in the licence table repeats tags and board flags. The terms of the `lfm1.0`, `neutts-open-license-1.1`, `nvidia-open-model-license` and `fish-audio-community-license` licences were not read here; that belongs to the licence workstream.
- Cost per audio hour was not derived for any model, and no benchmark of TTS inside a full Pipecat pipeline (with sentence aggregation, interruption and telephony audio) was found.
- Benchmarks identified but not extracted: the language-specific arenas listed in section 1, the YodaLingua boards other than English, and the Interspeech 2026 voice-reconstruction framework. TTSDS2 results for 2025–2026 models, Gepard's `speed_test/` sweep and VoiceHub runs for Orpheus, Sesame CSM, Fish S2 Pro and MOSS-TTS in the native-method campaign do not exist in the sources reached.
