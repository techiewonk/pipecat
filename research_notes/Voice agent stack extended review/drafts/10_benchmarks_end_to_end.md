## End-to-end benchmarks: hosted platforms answer a phone caller in about 1.0 to 2.2 s, and no one has timed Gepard or a fully open stack over a phone line

On real phone calls timed from recordings, ElevenLabs Agents and Retell answer in **about 1.0 to 1.4 s median** in most runs; Vapi and agents built on LiveKit take about 1.5 to 2.2 s ([Cozzo](https://cozzo.io/benchmarks/phone-calls), [Openbenchmarks](https://openbenchmarks.com/voice-agent-latency), [Telnyx-run](https://github.com/team-telnyx/benchmark/blob/main/voice-ai/2026-10-first-response-latency/report/REPORT.md)). The fastest published open-model pipeline, built on Pipecat, reaches **508 ms median / 544 ms p90** for one user on one RTX 5090. That figure is measured inside the server, so it is not comparable with a phone-line figure ([Daily](https://www.daily.co/blog/building-voice-agents-with-nvidia-open-models)).

**No published measurement places Gepard in a full voice-agent pipeline, and none covers a fully self-hosted open stack over a phone line.** Whether the proposed stack matches the hosted platforms is therefore untested. The plan at the end of this section is designed to test it.

Three findings shape that plan:

- **Configuration outweighs platform.** Retell alone reads from 0.76 s to 5.76 s across the main benchmarks, depending on the path, model, endpointing and tool calls.
- **Cascades compete on task accuracy and lose on turn-taking.** In EVA-Bench the best cascade beats the best speech-to-speech model on accuracy (0.504 against 0.467) but trails badly on conversational experience ([EVA-Bench](https://arxiv.org/html/2605.13841v3)).
- **Pipecat's eval framework is a regression gate, not a latency or load benchmark.** Separate open tools cover those jobs, although several require paid services to run.

### How to read the figures

Sources were read on 25 December 2026 unless a row says otherwise. Figures are as published; nothing was re-measured for this report.

| Term or label | Meaning |
|---|---|
| p50, p90, p95, p99 | The value that 50, 90, 95 or 99% of turns come in under; p50 is the median |
| Phone line (PSTN) | A real call over the public telephone network, including carrier delay |
| Server-side | Timed inside the agent's own process; excludes the network and playback |
| Caller-side | Timed at the listener, from a recording, a client or captured packets |
| Voice-to-voice | End of the user's speech to the start of the agent's speech |
| TTFT, TTFA, TTFB | Time to first token, first audio, first byte. TTFAB is Openbenchmarks' name for caller-side time to first agent audio |
| TTFAT | Time to first audio-ready text: when the LLM has produced text that can be spoken |
| Endpointing | Deciding that the user has finished speaking |
| pass@1, pass@k, pass^k | Success on one attempt, on at least one of k attempts, on all k attempts |
| WER | Word error rate |
| Vendor-run | The publisher sells a competing platform or a testing product |
| Affiliate-linked | The publisher earns from links to the platforms it ranks |
| Low rigour | No published detection method, or the numbers come from server logs |

### Hosted platforms: who measured what, and where the clock sits

No two of these benchmarks share a clock, a configuration and a sample, so rankings can be read within a table but not across tables. Nearly every publisher has a commercial stake. The three with no platform or testing product to sell are small (Cozzo and voiceagentbench.com rest on about 15 to 33 turns per platform) or do not say who funds them (Openbenchmarks).

| Benchmark | Run by (commercial stake) | Clock start → stop, vantage | Call path | Scenario and sample | Run date | Harness open? |
|---|---|---|---|---|---|---|
| [Openbenchmarks Voice Agent Latency](https://openbenchmarks.com/voice-agent-latency) ([method](https://openbenchmarks.com/voice-agent-latency/how-voice-agent-latency-is-measured)) | "OpenBenchmarks Labs"; funding not stated | TTFAB: end of caller speech → first agent audio, read offline (Silero VAD) from a dual-channel recording on the caller's leg | Real PSTN calls placed from Plivo; scripted Polly.Joanna caller | Same prompt on 5 platforms; 4 measured turns per call; 2,078 usable turns; endpointing pinned to 0.1 s on Telnyx, Vapi, Retell; models differ per platform | Last call 1 Aug 2026 | Yes: [OB-Voice-Latency](https://github.com/openbenchmarks-labs/OB-Voice-Latency), MIT, harness + judge + data |
| [Telnyx first-response latency](https://github.com/team-telnyx/benchmark/blob/main/voice-ai/2026-10-first-response-latency/report/REPORT.md) | Telnyx (vendor-run; "the Telnyx agent is on the same network as the caller") | Caller end → agent onset at −45 dBFS on the recording (six definitions reported) | Real phone calls; Retell reached by SIP forwarding | One scenario (appointment reschedule); 49–51 calls per platform; calls in provider blocks, not interleaved | 22–23 Oct 2026 | Report, per-call CSVs and analysis scripts public; the harness repo (team-telnyx/vaatt) returned HTTP 403; no licence file |
| [Cozzo phone-call benchmark](https://cozzo.io/benchmarks/phone-calls) ([stats](https://cozzo.io/stats/voice-ai-latency)) | Cozzo, a directory with affiliate links; "Cozzo paid for every test call" | Caller end → agent first audio at −40 dBFS on a Twilio dual-channel recording | Twilio → vendor SIP from Ashburn, Virginia; a browser-style path for 4 platforms | Vendor defaults; 89 calls / 270 turns (rounds 2–3); rounds 5–6 use 3 calls per test | 20–27 Oct 2026 | Data CSV CC BY 4.0; harness code not published |
| [voiceagentbench.com](https://voiceagentbench.com/latency) | One named individual; affiliate links; "No vendor paid for, reviewed, or was told" | Caller-turn end → agent speech onset (webrtcvad, 20 ms frames) on Twilio `RecordingChannels=dual` recordings | Twilio PSTN from Austin, Texas | Vapi vs Retell, identical prompt, gpt-4o, ElevenLabs voice; latency from 5 calls × 3 turns per platform (60 calls for behaviour probes) | 16–18 Sep 2026 | Raw results JSON and recordings published (CC BY 4.0); harness code not stated |
| [Codebridge phone-agent latency](https://www.codebridge.tech/articles/voice-ai-phone-agents-latency-benchmark) | Codebridge (consultancy) | `speech_end_to_first_audible`; "Clock A" takes the endpoint as given, "Clock B" includes endpointing | WebSocket/WebRTC only, no PSTN | 499 live calls, about 20 configurations, 5–21 turns per cell | Published 10 Aug 2026, updated 10 Dec 2026 | No |
| [Cekura CK-Task real calls](https://benchmarks.cekura.ai/voice-platforms/real-calls) ([method](https://benchmarks.cekura.ai/speech-to-speech/real-calls/methodology)) | Cekura (vendor-run: sells voice-agent testing) | "for each call, the average time from the caller finishing to the agent starting to speak; P50 is the median of that across the model's calls" | Mixed: phone call (Cartesia, Telnyx, PolyAI), web call (Retell, Vapi, Fish) | 70 recorded human callers (55 EN, 7 ES, 8 HI) × 3 | Published 27 Nov, updated 21 Dec 2026 | Partly: [cekura-bench](https://github.com/cekura-ai/cekura-bench) code MIT, cases CC BY 4.0; scoring runs on the Cekura platform |
| [Cekura CK-Synthetic-Task](https://benchmarks.cekura.ai/voice-agent-workflows) | Cekura (vendor-run) | "Response is the mean time measured by Cekura at the main agent" | Not captured per platform | 13 configurations × 82 scenarios × 3 = 3,198 calls; vendor-chosen models | Updated 16 Dec 2026 | Partly (as above) |
| [Cekura production voice agents](https://benchmarks.cekura.ai/experiments/production-voice-agents) | Cekura (vendor-run) | Median latency and stop time on calls to companies' live lines; labelled "directional" | Live customer phone lines | 17 platforms, 34 lines, 1,530 calls | Nov 2026 | No |
| [Cekura P99 article](https://www.cekura.ai/discover/p99-latency-voice-ai-agents) | Cekura (vendor-run) | Per-turn latency percentiles | Not captured | One byte-identical agent on six platforms; about 1,050–1,570 turns per platform over three runs | 7 Aug 2026 | No |
| [Bluejay × G2 voice platform evaluation](https://getbluejay.ai/blog/bluejay-x-g2-voice-ai-agent-platform-evaluations) ([methodology PDF v0.4](https://ai.g2.com/evaluations/voice/reports/G2_Voice_AI_Evaluation_Methodology.pdf)) | Bluejay (vendor-run: sells testing) with G2 | Last voiced caller window → first voiced agent window on Bluejay's stereo recording (50 ms RMS windows); tool-call turns kept; all turns pooled | "each platform's standard ingress"; "Where a platform's ingress is a phone number, latency includes the telephone network" | Same agent on 6 platforms; 630 simulated calls each (90 tasks × 5 + 36 degraded-audio variants × 5); platform-default turn-taking; models picked by a published rule; callers do not barge in | Oct 2026 run; methodology dated 27 Oct 2026 | Methodology public; harness not open |
| [VAmoS Bench](https://arxiv.org/abs/2607.27453) ([leaderboard](https://www.veris.ai/leaderboard/vamos)) | Veris AI (vendor-run: sells the simulation platform it runs on) | Median response latency "computed from actor-side events so the measurement vantage is identical across systems" | "a WebSocket carrying raw PCM16 audio at 24 kHz", bridged to each agent's WebSocket or WebRTC interface; no PSTN | 100 card-support scenarios × 3 runs = 300 calls per agent; 11 agents in the paper (3,300 calls), 17 on the leaderboard; about 800 ms end-of-turn threshold targeted | Models as of late July 2026; leaderboard posts to 30 Sep 2026 | Agent implementations public ([riley-agent](https://github.com/veris-ai/riley-agent)); benchmark runs on the Veris platform |
| [Coval voice-to-voice board](https://benchmarks.coval.ai/benchmarks/voice-to-voice-latency) | Coval (vendor-run: sells evaluation) | "V2V = first audible reply timestamp − caller speech-offset timestamp in the recorded call"; clean-caller condition | Recorded calls to speech-to-speech models, not to agent platforms | Dataset s2s-multiturn-v1; rolling 30 days | Read 24 Dec 2026 | Runner [coval-ai/benchmarks](https://github.com/coval-ai/benchmarks) Apache-2.0 covers STT and TTS only |
| [Artificial Analysis speech-to-speech](https://artificialanalysis.ai/methodology/speech-to-speech-benchmarking) and [Speech Agent Arena](https://artificialanalysis.ai/speech-to-speech/arena) | Artificial Analysis (independent benchmarking firm) | TTFA = "Average number of seconds required to generate the first token of audio output, measured across the Big Bench Audio question set" (API side) | Model API, no telephony | Arena: blind human preference, 35 scenarios; includes hosted cascaded platforms "as its vendor ships it" | Index v2.1, Dec 2026 | No |
| [Hamming latency guide](https://hamming.ai/resources/voice-ai-latency-whats-fast-whats-slow-how-to-fix-it) | Hamming (vendor-run: sells testing) | Aggregate percentiles "Drawing on 10K+ voice agents in production"; method not reproducible | Not stated | No per-platform table | Undated in the pages read | No |
| [LiveTok latency benchmark](https://labs.livetok.ai/latency-benchmark) | LiveTok (vendor-run: sells a realtime API listed in the table) | "from when a user stops speaking until they hear the agent's response begin" | Not stated | Basic suite without tool calls; Deepgram Nova-2 + GPT-4o-mini + ElevenLabs Flash v2.5 | Undated | No |

#### Phone calls timed from recordings

These four benchmarks give the best view of what a caller hears. The only sub-second median, 880 ms, belongs to the publisher's own platform.

**Openbenchmarks** (funding undisclosed; last call 1 August 2026). The site pools its runs; the last column is one run from the repository's [data file](https://github.com/openbenchmarks-labs/OB-Voice-Latency/blob/main/data/latest-voice.json), with 100 calls per vendor. LiveKit and Pipecat are excluded as self-hosted frameworks. The data file marks its own instrument `valid: false`, because "no delay-sweep characterisation exists for this measurement path" ([source](https://openbenchmarks.com/voice-agent-latency)).

| Platform (configuration in the repo JSON) | Site p50 | Site p95 | Tail (p95/p50) | Usable turns | $ per min | Repo run p50 / p90 / p95 / p99 (n turns) |
|---|---|---|---|---|---|---|
| Telnyx (Kimi-K2.6, deepgram/flux, Telnyx Ultra, endpointing 0.1 s) | 1,296 ms | 1,856 ms | 1.43× | 419 of 432 | $0.0500 | 1,302 / 1,724 / 1,839 / 2,164 ms (379) |
| ElevenLabs (gemini-2.5-flash, eleven_flash_v2, scribe_realtime, turn_v3 normal) | 1,424 ms | 1,768 ms | 1.24× | 429 of 432 | $0.0794 | 1,430 / 1,686 / 1,772 / 2,269 ms (389) |
| Bland (model tier "enhanced", interruption threshold 500) | 1,520 ms | 2,248 ms | 1.48× | 429 of 432 | $0.1408 | 1,528 / 2,010 / 2,273 / 2,860 ms (389) |
| Vapi (gpt-4.1, vapi/Elliot, soniox stt-rt-v5, wait 0.1 s) | 1,558 ms | 2,008 ms | 1.29× | 382 of 432 | $0.0836 | 1,562 / 1,854 / 2,014 / 2,677 ms (345) |
| Retell (gpt-4.1, retell-Cimo) | 1,740 ms | 2,259 ms | 1.30× | 419 of 430 | $0.1341 | 1,738 / 2,096 / 2,224 / 2,764 ms (381) |

**Telnyx** (vendor-run; 22–23 October 2026; onset at −45 dBFS). Telnyx publishes no p90 or p99. "Exact values move by about 100–150 ms depending on the definition" of speech onset ([source](https://github.com/team-telnyx/benchmark/blob/main/voice-ai/2026-10-first-response-latency/report/REPORT.md)).

| Platform (configuration) | Calls | p50 | 95% CI of p50 | p95 | Mean | Min–max | p50 across six onset definitions |
|---|---|---|---|---|---|---|---|
| Telnyx (GLM-5.3-Flash, Nova-3, Telnyx Ultra) | 51 | 880 ms | 860–900 | 1,020 ms | 905 | 740–1,380 | 730–920 ms |
| Retell (GPT-4.1, Retell fast STT, Cimo; SIP-forwarded) | 49 | 1,000 ms | 940–1,080 | 1,420 ms | 1,051 | 620–2,120 | 830–1,080 ms |
| ElevenLabs (Qwen custom LLM, Scribe v2 Realtime, Flash v2) | 51 | 1,340 ms | 1,180–1,500 | 2,040 ms | 1,411 | 840–2,800 | 1,190–1,360 ms |
| LiveKit (Gemma 4 31B, Nova-3, Aura-2) | 50 | 1,780 ms | 1,700–1,900 | 2,211 ms | 1,812 | 1,180–3,140 | 1,540–1,820 ms |
| Vapi (gpt-4.1-nano, Nova-2, 150 ms endpointing) | 49 | 2,180 ms | 2,120–2,220 | 2,704 ms | 2,190 | 1,560–3,920 | 2,010–2,200 ms |

**Cozzo** (affiliate-linked; vendor defaults; 20 October 2026). For the four platforms timed both ways, phone medians were "about 0.3–0.7 s slower than in the browser (0.28–0.69 s)". Cozzo "didn't measure which part of the call path added the time" ([source](https://cozzo.io/benchmarks/phone-calls)).

| Platform | Phone median | Phone p90 | Browser median | Browser p90 | Round 6 phone median, 26–27 Oct ([source](https://cozzo.io/benchmarks/round-6)) |
|---|---|---|---|---|---|
| Retell | 1.04 s | 1.22 s | 0.76 s | 1.09 s | 1,300 ms |
| ElevenLabs Agents | 1.04 s | 1.34 s | 0.41 s | 0.49 s | 1,070 ms |
| Ultravox | 1.18 s | 1.55 s | 0.49 s | 0.64 s | 1,460 ms |
| Millis | 1.25 s | 2.00 s | not timed | not timed | 1,940 ms |
| OpenAI Realtime | 1.52 s | 2.00 s | not timed | not timed | 1,720 ms |
| LiveKit Agents (Cozzo's own build: nova-3, gpt-4o-mini, ElevenLabs Flash v2.5, Silero) | 1.52 s | 2.14 s | not timed | not timed | 1,800 ms |
| Vapi | 1.56 s | 1.83 s | 1.15 s | 1.55 s | 1,670 ms |
| Bland | 1.86 s | 2.02 s | not timed | not timed | 1,910 ms |
| Pipecat (Cozzo's own build: pipecat-ai 1.14.0, nova-3, gpt-4o-mini, ElevenLabs Flash v2.5, Silero VAD, joined through LiveKit Cloud phone rooms) | not in rounds 2–3 | not in rounds 2–3 | not timed | not timed | 1,800 ms (29 turns) |

| Cozzo round 6 | Pipecat | Retell | ElevenLabs | LiveKit |
|---|---|---|---|---|
| Time to stop speaking when interrupted | 0.54–0.64 s | 0.44–0.54 s | 0.54–1.36 s | 0.78–1.24 s |
| Dropped digits when reading a number back | Yes | Yes | Not reported | Yes |

Source: [Cozzo round 6](https://cozzo.io/benchmarks/round-6).

**voiceagentbench.com** (one individual, affiliate-linked; 16–18 September 2026; only 15 turns per platform, so the p90 rests on one or two turns) ([source](https://voiceagentbench.com/latency)).

| Platform | p50 | p90 | Range | By turn type | Platform's own reported p50 |
|---|---|---|---|---|---|
| Retell | 1,300 ms | 2,940 ms | 540–3,000 ms | 640 ms after a short request; 2,560 ms after a phone number was read out | 1,682 ms |
| Vapi | 1,560 ms | 2,080 ms | 860–2,080 ms | 1,440–2,040 ms throughout | Not given |

#### Boards run by testing vendors

**Cekura** (vendor-run) publishes four boards with different clocks and statistics, so its columns must not be compared with each other. The real-calls P50 is a median of per-call averages and mixes phone calls (Cartesia, Telnyx, PolyAI) with web calls (Retell, Vapi, Fish). In the synthetic-task board each vendor chose its own models ([method](https://benchmarks.cekura.ai/speech-to-speech/real-calls/methodology)). pass³ means all three attempts succeeded.

| Platform | Real calls: ELO / pass³ / P50 / P90 (21 Dec 2026) | Synthetic task: pass³ / task completion / mean response (16 Dec 2026) | Production lines: quality / median latency / stop time (Nov 2026) | Fixed-stack: P50 / P95 (Aug 2026) |
|---|---|---|---|---|
| ElevenLabs Agents | 1056 / 29% / 0.86 s / 1.10 s | 81.7% / 97.6% / 1.11 s (deepseek-v41-flash) | 98.0 / 1.37 s / 0.33 s | 1,730 / 3,194 ms |
| Retell | 1029 / 39% / 0.90 s / 1.19 s | 90.2% / 97.6% / 0.95 s (Tell-1) | 93.3 / 1.41 s / 1.13 s | 1,960 / 3,789 ms |
| Fish Agent Platform | 1084 / 46% / 1.19 s / 1.87 s | 87.8% / 99.2% / 1.33 s | not listed | not tested |
| PolyAI | 985 / 24% / 1.16 s / 1.52 s | 87.8% / 98.8% / 2.46 s (Dialog-RSN-1) | 92.7 / 1.94 s | not tested |
| Telnyx | 916 / 23% / 1.47 s / 1.99 s | 68.3% / 97.6% / 1.82 s (GLM-5.2) | not listed | not tested |
| Cartesia Managed Agents | 1053 / 33% / 1.82 s / 2.13 s | not listed | not listed | not tested |
| LiveKit Agents | 1030 / 34% / 2.56 s / 3.24 s | 70.7% / 95.1% / 2.59 s (gpt-4.1) | not listed | 2,460 / 3,870 ms |
| Vapi | 1021 / 30% / 2.58 s / 2.92 s | 59.8% / 97.6% / 3.08 s (gpt-4.1) | 89.5 / 3.46 s | 2,340 / 2,950 ms |
| Pipecat | not listed | 63.4% / 94.2% / 1.97 s (gpt-4.1) | not listed | 3,150 / 5,419 ms |
| Cisco | not listed | 91.5% / 98.4% / 1.71 s (gpt-5.4) | 93.2 / 1.92 s | not tested |
| Synthflow | not listed | not listed | 82.9 / 2.36 s / 4.34 s | 3,160 / 5,080 ms |
| Bland | not listed | not listed | 91.4 / 2.18 s | not tested |

Sources: [real calls](https://benchmarks.cekura.ai/voice-platforms/real-calls), [synthetic task](https://benchmarks.cekura.ai/voice-agent-workflows), [production lines](https://benchmarks.cekura.ai/experiments/production-voice-agents), [fixed stack](https://www.cekura.ai/discover/p99-latency-voice-ai-agents). The fixed-stack test ran one byte-identical agent on six platforms; its worst single turn was 10,400 ms, on ElevenLabs. The remaining rows of the two larger boards are:

| Other production lines (Nov 2026, "directional") | Quality | Median latency |
|---|---|---|
| Crescendo | 94.6 | 2.75 s |
| Decagon | 94.3 | 2.26 s |
| Cresta | 93.1 | 3.10 s |
| Intercom | 91.3 | 2.44 s |
| Dialpad | 91.0 | 2.39 s |
| Parloa | 89.2 | 2.78 s |
| Giga | 88.5 | 2.91 s |
| Regal | 87.1 | 2.60 s |
| Sierra | 86.4 | 3.21 s |
| Talkdesk | 80.9 | 1.42 s |

On the same lines, predicted speech clarity (NISQA) ran from 4.48 for Cisco and 4.43 for ElevenLabs down to 3.20 for Vapi ([source](https://benchmarks.cekura.ai/experiments/production-voice-agents)).

| Other synthetic-task systems (16 Dec 2026) | pass³ | Task completion | Mean response |
|---|---|---|---|
| Aetheron | 89.0% | 99.2% | 1.55 s |
| GPT Realtime 2.1 | 64.6% | 92.7% | 1.58 s |
| Smallest | 56.1% | 94.3% | 2.71 s |
| Gemini Live | 30.5% | 87.8% | 3.05 s |

Source: [Cekura synthetic task](https://benchmarks.cekura.ai/voice-agent-workflows).

**Bluejay × G2** (vendor-run; October 2026; 630 simulated calls per platform). Bluejay chose the models for LiveKit Agents and Pipecat: GPT-6 Sol, Cartesia Ink-2 and ElevenLabs Eleven v4 Turbo. Tool-call turns are included. "All five runs pass" comes from the [G2 build note](https://ai.g2.com/build-notes/we-ran-the-same-90-voice-ai-tasks-five-times-here-s-what-we-learned-about-reliability); Bluejay's own blog gives lower figures for the top three platforms, 47–55% against G2's 61–73%.

| Platform | Score | Task success | All five runs pass | WER (clean) | Latency median | Latency p95 |
|---|---|---|---|---|---|---|
| Retell | 81.4 | 85.6% | 70.0% | 4.7% | 2.15 s | 4.47 s |
| ElevenLabs Agents | 80.9 | 81.1% | 61.1% | 3.7% | 1.15 s | 3.32 s |
| LiveKit Agents | 80.4 | 89.1% | 73.3% | 5.7% | 3.30 s | 6.80 s |
| Pipecat | 77.0 | 86.0% | 61.1% | 11.4% | 3.55 s | 6.50 s |
| Vapi | 65.0 | 63.8% | 35.6% | 6.9% | 1.90 s | 3.20 s |
| Bland | 47.1 | 43.3% | 20.0% | 4.8% | 2.25 s | 5.01 s |

Source: [Bluejay](https://getbluejay.ai/blog/bluejay-x-g2-voice-ai-agent-platform-evaluations). Of 680 failed calls, 376 (55%) were model decisions, 190 (28%) speech recognition and 112 (16%) platform behaviour ([G2 build note](https://ai.g2.com/build-notes/we-ran-the-same-90-voice-ai-tasks-five-times-here-s-what-we-learned-about-reliability)).

**VAmoS Bench** (vendor-run by Veris AI; 300 calls per agent; WebSocket audio, no phone network). Barge-ins are times the agent spoke over the caller. The leaderboard states them per call and the paper per 100 calls ([paper](https://arxiv.org/html/2607.27453), [leaderboard](https://www.veris.ai/leaderboard/vamos)).

| Voice agent (stack) | Task completion | Connect | Median latency | Median turns | Barge-ins per 100 calls | Est. cost per call |
|---|---|---|---|---|---|---|
| Pipecat (Deepgram nova-3-general, gpt-4.1-mini, ElevenLabs) | 71.0% | 100.0% | 1.95 s | 9 | 17 | $0.045 |
| LiveKit Agents (same three models) | 70.3% | 100.0% | 2.37 s | 7 | 7 | $0.048 |
| Vapi (Deepgram nova-3, gpt-4.1-mini, ElevenLabs) | 69.3% | 97.7% | 2.25 s | 13 | 54 | $0.135 |
| ElevenLabs Conversational AI (Scribe, gpt-4.1-mini, eleven_flash_v2) | 67.3% | 99.7% | 1.19 s | 7 | 27 | $0.114 |
| Cartesia (Ink, gpt-4.1-mini, Sonic) | 67.0% | 100.0% | 2.23 s | 7 | 2 | $0.146 |
| OpenAI Realtime (gpt-realtime-2) | 67.0% | 100.0% | 1.53 s | 7 | 15 | $0.074 |
| Gemini 2.5 Native Audio | 64.0% | 99.3% | 15.95 s | 7 | 1 | $0.023 |
| Gemini 3.1 Flash Live | 62.3% | 99.7% | 1.38 s | 7 | 2 | $0.016 |
| Retell (vendor ASR, gpt-4.1-mini, ElevenLabs) | 61.3% | 100.0% | 5.76 s | 9 | 126 | $0.208 |
| OpenAI Realtime mini | 51.0% | 96.3% | 1.79 s | 9 | 56 | $0.032 |
| Pipecat, all-NVIDIA (nemotron-asr-streaming, nemotron-3-nano-30b, magpie-tts) | 43.0% | 89.0% | 2.12 s | 7 | 10 | n/a |
| Leaderboard only: Grok Voice Think Fast 2.0 | 69.3% | 99.0% | 1.93 s | 7 | 0.05 per call | ~$0.129 |
| Leaderboard only: Deepgram Voice Agent (nova-3, gpt-4.1-mini, aura-2) | 64.0% | 99.7% | 2.06 s | 7 | 0.66 per call | ~$0.112 |
| Leaderboard only: "hugging face" (Whisper large-v3-turbo, DeepSeek V4 Flash, Kokoro-82M) | 65.3% | 100.0% | 5.39 s | 5 | 2.86 per call | ~$0.155 |
| Leaderboard only: Gradium / Mistral small (Voxtral) / Hermes-4-70b | 67.0% / 59.7% / 58.7% | 100% each | 2.42 / 3.74 / 10.43 s | 7 / 5 / 5 | 0.46 / 6.58 / 1.32 per call | ~$0.067 / $0.025 / $0.069 |

#### Other published figures

| Benchmark (label) | System | Figure |
|---|---|---|
| [Codebridge](https://www.codebridge.tech/articles/voice-ai-phone-agents-latency-benchmark), Clock A: end of turn taken as given; no phone network; medians | Deepgram Flux → Groq → ElevenLabs cascade | 706.8 ms |
| Same | Gemini 3.1 Flash Live | 786.4 ms |
| Same | OpenAI Realtime, two configurations | 888.8 and 1,140.1 ms |
| Codebridge, Clock B: endpointing included; medians | ElevenAgents + Qwen3-4B | 758 ms (stages: endpoint 160, STT 50, LLM 45, TTS 122 ms) |
| Same | Tuned LiveKit | 854–928 ms |
| Same | LiveKit defaults | 1,041 ms (with nova-3, stages: 584, 307, 322, 134 ms) |
| Same | ElevenAgents + GPT-4.1 mini | about 1,308 ms |
| Same | Do-it-yourself cascade | 2.2–2.4 s |
| [Hamming](https://hamming.ai/resources/voice-ai-latency-whats-fast-whats-slow-how-to-fix-it) (vendor-run; aggregates only, not reproducible) | "10K+ voice agents in production" | P50 1.4–1.7 s, P90 3.3–3.8 s, P95 4.3–5.4 s, P99 8.4–15.3 s |
| Hamming, separate [evaluation guide](https://hamming.ai/resources/how-to-evaluate-voice-agents) | Cascades in general | P50 1.5–1.7 s, P90 about 3 s, P95 about 5 s |
| [LiveTok](https://labs.livetok.ai/latency-benchmark) (vendor-run, undated; mean ± SD) | Retell | 985 ± 135 ms |
| Same | OpenAI Realtime | 1,295 ± 312 ms |
| Same | LiveTok Gemini | 1,379 ± 65 ms |
| Same | Vapi | 1,561 ± 618 ms |
| Same | Pipecat | 1,611 ± 300 ms |
| Same | LiveKit | 1,612 ± 208 ms |

Two boards cover speech-to-speech models, which are the main alternative to a cascade. Coval (vendor-run) publishes no end-to-end board for hosted platforms.

| Coval voice-to-voice, read 24 Dec 2026 | p50 | p95 |
|---|---|---|
| Prism (Rime) | 465 ms | 632 ms |
| Resia Fullplex 1 | 701 ms | 1,513 ms |
| Fish Realtime 1 Mini | 774 ms | 886 ms |
| PolyAI Dialog Rsn 1 | 918 ms | 1,165 ms |
| Gemini 3.8 Live | 1,134 ms | 2,384 ms |
| Phonic 1 | 1,166 ms | 1,547 ms |
| Qwen3.8 Omni Flash | 1,272 ms | 1,432 ms |
| GPT-Live-1 | 1,282 ms | 1,595 ms |
| Eleven Realtime v1 Max | 1,454 ms | 1,767 ms |
| Grok Voice 3.0 | 1,487 ms | 1,700 ms |

Source: [Coval](https://benchmarks.coval.ai/).

Artificial Analysis, an independent benchmarking firm, ranks hosted cascades by blind preference and task success. It gives no latency for them ([source](https://artificialanalysis.ai/speech-to-speech/arena)).

| Speech Agent Arena entry | Elo | Task success |
|---|---|---|
| Gemini Live Duplex 1 (Medium), top speech-to-speech entry | 1107 | 94.7% |
| Cartesia Managed Agents (GPT-5.5) | 1106 | 93.1% |
| ElevenLabs Agents, Oct 2026 (Scribe v3 Live, DeepSeek V4.1 Flash, Eleven v4 Turbo) | 1070 | 89.7% |
| ElevenLabs Agents, July 2026 | 997 | 88.1% |
| Inworld Realtime | 918 | 79.9% |
| Deepgram Voice Agent (Nova-3, GPT-4o Mini, Aura-2) | 886 | 79.7% |
| Retell default agent (167 samples) | 829 ± 54 | Not given |

**Low-rigour tables**, listed for completeness. Do not set targets from them.

| Source | Platform | Median / p50 | p95 | p99 or worst |
|---|---|---|---|---|
| [Tested Media](https://tested.media/retell-vs-vapi-vs-bland-vs-synthflow), March 2026, "500 production calls per platform" | Retell | 680 ms | 920 ms | 1,250 ms (worst) |
| Same | Vapi | 720 ms | 1,050 ms | 1,400 ms (worst) |
| Same | Bland | 850 ms | 1,180 ms | 1,650 ms (worst) |
| Same | Synthflow | 920 ms | 1,250 ms | 1,800 ms (worst) |
| [CreativeGenius](https://creativegenius.ai/research/voice-ai-benchmark-2026), 19 May 2026 | Twilio + Deepgram + GPT-4o Realtime (custom) | 540 ms | 820 ms | 1,100 ms (p99) |
| Same | Vapi | 620 ms | 910 ms | 1,400 ms (p99) |
| Same | Retell | 680 ms | 980 ms | 1,500 ms (p99) |
| Same | Bland | 720 ms | 1,100 ms | 1,800 ms (p99) |
| Same | Synthflow | 880 ms | 1,300 ms | 2,100 ms (p99) |
| Same | PolyAI | 1,300 ms | 1,800 ms | 2,800 ms (p99) |
| [Neptyune](https://www.neptyune.com/research/latency) (vendor-run, to 2 Apr 2026) | Neptyune, its own product | 142 ms | — | — |
| Same | Retell | 298 ms | — | — |
| Same | Vapi | 318 ms | — | — |
| Same | Bland | 342 ms | — | — |
| Same | ElevenLabs Agents | 401 ms | — | — |
| Same | OpenAI Realtime | 478 ms | — | — |
| [Speko](https://speko.com/benchmarks/s2s) (ownership not established), 19 Dec 2026, "measured vendor-direct" | Rime Prism, fastest first sound | 223 ms (statistic not captured) | — | — |
| Same | Gemini 3.1 Flash Live, slowest first sound | 1,641 ms (statistic not captured) | — | — |

[TestMu AI](https://www.testmuai.com/research/voice-ai-benchmark/voice-platforms/real-calls) republishes Cekura's tables and adds no data. No independent end-to-end benchmark of Twilio ConversationRelay was found.

### The same platform reads 0.41 s or 1.73 s depending on the benchmark

This table puts the main benchmarks side by side to show the spread, not to rank platforms. Values are in seconds, with the statistic as published; rows differ in clock, path and models.

| Benchmark (statistic, path) | ElevenLabs Agents | Retell | Vapi | LiveKit build | Pipecat build |
|---|---|---|---|---|---|
| [Cozzo](https://cozzo.io/benchmarks/phone-calls) browser (median) | 0.41 | 0.76 | 1.15 | — | — |
| [Codebridge](https://www.codebridge.tech/articles/voice-ai-phone-agents-latency-benchmark) Clock B (median, WebSocket/WebRTC) | 0.76 with Qwen3-4B; ~1.31 with GPT-4.1 mini | — | — | 0.85–1.04 | — |
| [Cekura real calls](https://benchmarks.cekura.ai/voice-platforms/real-calls) (median of per-call means, mixed) | 0.86 | 0.90 | 2.58 | 2.56 | — |
| [LiveTok](https://labs.livetok.ai/latency-benchmark) (mean) | — | 0.99 | 1.56 | 1.61 | 1.61 |
| [Cozzo](https://cozzo.io/benchmarks/phone-calls) phone (median) | 1.04 | 1.04 | 1.56 | 1.52 | 1.80 (round 6) |
| [Cekura synthetic task](https://benchmarks.cekura.ai/voice-agent-workflows) (mean) | 1.11 | 0.95 | 3.08 | 2.59 | 1.97 |
| [Bluejay × G2](https://getbluejay.ai/blog/bluejay-x-g2-voice-ai-agent-platform-evaluations) (median, standard ingress, tool turns kept) | 1.15 | 2.15 | 1.90 | 3.30 | 3.55 |
| [VAmoS](https://arxiv.org/html/2607.27453) (median, WebSocket) | 1.19 | 5.76 | 2.25 | 2.37 | 1.95 |
| [voiceagentbench](https://voiceagentbench.com/latency) phone (p50) | — | 1.30 | 1.56 | — | — |
| [Telnyx-run](https://github.com/team-telnyx/benchmark/blob/main/voice-ai/2026-10-first-response-latency/report/REPORT.md) phone (p50) | 1.34 | 1.00 | 2.18 | 1.78 | — |
| [Cekura production lines](https://benchmarks.cekura.ai/experiments/production-voice-agents) (median) | 1.37 | 1.41 | 3.46 | — | — |
| [Openbenchmarks](https://openbenchmarks.com/voice-agent-latency) phone (p50) | 1.42 | 1.74 | 1.56 | — | — |
| [Cekura fixed-stack](https://www.cekura.ai/discover/p99-latency-voice-ai-agents) (P50) | 1.73 | 1.96 | 2.34 | 2.46 | 3.15 |

| Summary, derived from this section | ElevenLabs Agents | Retell | Vapi | LiveKit build | Pipecat build |
|---|---|---|---|---|---|
| Full range in the table above | 0.41–1.73 | 0.76–5.76 | 1.15–3.46 | 0.85–3.30 | 1.61–3.55 |
| Medians from recorded phone calls only (Cozzo including round 6, voiceagentbench, Telnyx, Openbenchmarks) | 1.04–1.42 | 1.00–1.74 | 1.56–2.18 | 1.52–1.80 | 1.80 (one build, 29 turns) |

The phone-only row is the fair comparison for a caller. It gives the parity band used in the plan: **p50 of 1.0 to 1.3 s and p95 of 1.8 to 2.0 s**. This band is a judgement drawn from four small or vendor-run studies, not an industry standard. Every Pipecat figure here is a tester's build over hosted model APIs, not a tuned deployment on self-hosted models.

### Self-hosted and open stacks: fast on one GPU for one user, thinly measured beyond that

| System | Stack | Hardware | Concurrency | Where measured | Headline figure | Date and source |
|---|---|---|---|---|---|---|
| Daily + NVIDIA open models | Pipecat, Nemotron Speech ASR (160 ms context), Nemotron 3 Nano 30B (Q4 GGUF, llama.cpp), Magpie TTS, Smart Turn | One RTX 5090 | Single user | Server-side log metric | 508 ms P50 / 544 ms P90 | 6 Jan 2026, [Daily](https://www.daily.co/blog/building-voice-agents-with-nvidia-open-models); [code](https://github.com/pipecat-ai/nemotron-january-2026), no licence file at the root |
| Same | Same | DGX Spark | Single user | Server-side | 1,180 ms P50 / 1,359 ms P90 | Same post |
| NVIDIA Nemotron Voice Agent Blueprint | Pipecat (also LiveKit Agents), Nemotron Streaming 0.6B ASR, Nemotron 3.5 Lightning, Magpie TTS | 4 × B200 (1 ASR, 1 TTS, 2 LLM) | 1–64 streams | Server-side; "not browser-observed latency" | 0.86–0.93 s, statistic unknown | Read 25 Dec 2026, [NVIDIA](https://github.com/NVIDIA-AI-Blueprints/nemotron-voice-agent/blob/main/docs/04-evaluation-and-performance.md); Apache-2.0 source |
| Baseten Voice Agent Stack (vendor-run, private preview) | Qwen3-ASR, Gemma-4-31B, Qwen3-TTS, GLM-5.3 Fast as delegate | RTX 6000 (ASR), B200 (LLM), RTX 6000 (TTS) | 1–56 calls | Not stated | 0.94 → 1.14 s median; about 1 s up to 16K tokens of context | 16–18 Nov 2026, [Baseten](https://www.baseten.co/blog/introducing-the-baseten-voice-agent-stack) |
| Modal Pipecat reference (vendor-run) | Pipecat, Parakeet STT, an open-weight LLM on vLLM, an open TTS model | Modal GPU containers | Single call | Client-side recording | 1 s median, client close to the containers | Nov 2025, [Modal](https://modal.com/blog/low-latency-voice-bot) |
| WebRTC.ventures on Kubernetes (AWS EKS) | LiveKit Agents, Faster-Whisper large-v3-turbo, Llama 3.1 8B AWQ on vLLM, Kokoro 82M, Silero VAD | Two A10G nodes, about $2.14 per hour | Single call | Orchestrator-reported | "between 500–800ms"; LLM TTFT about 200 ms; no percentiles | 4 Sep 2026, [WebRTC.ventures](https://webrtc.ventures/2026/09/self-hosted-voice-ai-pipeline-eks-karpenter-livekit) |
| Kyutai Unmute | Kyutai STT, any text LLM, Kyutai TTS | One L40S, or separate GPUs | Not stated | Not stated | TTS only: about 750 ms on one L40S, about 450 ms on separate GPUs | Read 25 Dec 2026, [Unmute](https://github.com/kyutai-labs/unmute) (MIT) |
| Hugging Face speech-to-speech | Modular VAD → STT → LLM → TTS | User-supplied | — | Server-side, per turn | No published benchmark table | [Repository](https://github.com/huggingface/speech-to-speech) (Apache-2.0) |
| EVA-Bench open cascade 1 | Parakeet-1.1, Gemma-4-31B, Kokoro | LLM on 2 × H100; STT and TTS on 1 × H100 each | One conversation | Harness, WebSocket audio, mean per turn | 4.83 s (5.37 with tools, 4.29 without) | [EVA-Bench](https://arxiv.org/html/2605.13841v3) |
| EVA-Bench open cascade 2 | Whisper-large-v3, Qwen3.5-27B, Voxtral-4B-TTS | LLM on 4 × H100; STT and TTS on 1 × H100 each | One conversation | Same | 2.25 s (2.31 / 2.16) | Same |
| EVA-Bench open cascade 3 | Cohere-transcribe, Gemma-4-26B, Voxtral-4B-TTS | H100s | One conversation | Same | 2.42 s (2.66 / 2.17) | Same |
| VAmoS all-NVIDIA Pipecat (vendor-run) | nemotron-asr-streaming, nemotron-3-nano-30b, magpie-tts on **hosted** services | Hosted | 300 calls | Simulated caller's side, WebSocket | 2.12 s median; 43.0% completion; 89.0% connect | Late July 2026, [VAmoS](https://arxiv.org/html/2607.27453) |
| Myned framework test (vendor-run) | Parakeet, Qwen on llama.cpp, Pocket TTS under four frameworks | CPU only (GCP c3-highcpu-176), two cores per framework | 1 and 64 conversations | Harness side, replayed recordings | 1.25–2.41 s median | 15–18 Dec 2026, [Myned AI](https://huggingface.co/blog/myned-ai/voice-frameworks-cpu-benchmark); Apache-2.0 harness |
| arXiv 2611.19118 (open frameworks, hosted models) | Pipecat and LiveKit Agents with gpt-4.1-mini, Deepgram nova-3, ElevenLabs Flash v2.5 | Hosted APIs | 77 calls each | Listener side, validated instrument | 2.62 s (Pipecat) and 3.09 s (LiveKit) p50 | 14 Nov 2026, [arXiv](https://arxiv.org/abs/2611.19118); Apache-2.0 code and data |
| jambonz load test (vendor-run) | jambonz and LiveKit with mocked STT, LLM and TTS | AWS Graviton, 8 and 16 vCPU | 25–600 SIP calls | SIP/RTP wire | 250 against 25 sustainable sessions on 8 vCPU | Aug 2026, [whitepaper](http://jambonz.org/blog/whitepapers/jambonz-vs-livekit-voice-ai-benchmark.pdf) |
| rtpbench | Three open SIP stacks with a mock engine | One host, containers | 10 repeats per case | Packet capture at both ends | 9–335 ms added per turn | 18–22 Oct 2026, [rtpbench](https://www.aroztegi.com/writing/timing-voice-agents-from-the-wire) |

#### Stage and concurrency detail

**Daily + NVIDIA open models**, server-side, one user ([source](https://www.daily.co/blog/building-voice-agents-with-nvidia-open-models)):

| Hardware | Stage | Min | P50 | P90 | Max |
|---|---|---|---|---|---|
| RTX 5090 | Voice-to-voice | 415 ms | **508 ms** | **544 ms** | 639 ms |
| RTX 5090 | ASR | 13 ms | 19 ms | 23 ms | 70 ms |
| RTX 5090 | LLM | 71 ms | 171 ms | 199 ms | 255 ms |
| RTX 5090 | TTS (Magpie) | 99 ms | 108 ms | 113 ms | 146 ms |
| DGX Spark | Voice-to-voice | 759 ms | 1,180 ms | 1,359 ms | 2,981 ms |
| DGX Spark | LLM | 343 ms | 750 ms | 915 ms | 1,669 ms |

Daily says client-side numbers run "about 250ms higher than server-side numbers for a WebRTC voice agent", and that phone calls add 300–600 ms. Applied to 508 ms, that gives about **0.76 s in a browser and 0.8–1.1 s on a phone line**. This is an estimate for one user; nobody has published the measurement.

**NVIDIA Nemotron Voice Agent Blueprint**, server-side, on 4 × B200. NVIDIA warns that "the statistic used for each concurrency row is unknown. Do not interpret the values as percentiles" ([source](https://github.com/NVIDIA-AI-Blueprints/nemotron-voice-agent/blob/main/docs/04-evaluation-and-performance.md)).

| Concurrent streams | 1 | 2 | 4 | 8 | 16 | 32 | 64 |
|---|---|---|---|---|---|---|---|
| Server end-to-end | 0.93 s | 0.87 s | 0.86 s | 0.87 s | 0.86 s | 0.90 s | 0.93 s |

Across the ladder, ASR TTFB was 0.47–0.49 s, TTS TTFB 0.07–0.10 s and LLM output 141–170 tokens/s. LLM TTFT was 0.23 s at one stream and 0.13 s at 16–64.

The blueprint card also compares two turn-taking settings on Full-Duplex-Bench 1.0. The slower Smart Turn setting halves false take-overs on synthetic speech, at the cost of later replies ([source](https://build.nvidia.com/nvidia/nemotron-voice-agent)).

| Setting | Take-over during a pause, synthetic | Take-over during a pause, Candor (real speech) | Smooth turn-taking latency | User-interruption latency |
|---|---|---|---|---|
| Smart Turn, 1 s timeout | 0.277 | 0.574 | 1.044 s | 1.97 s |
| Silero VAD, 500 ms | 0.58 | 0.82 | 0.62 s | 0.91 s |

**Baseten** (vendor-run, private preview): the median rose from 0.94 s at 1 call to 1.14 s at 56 concurrent calls, at about $0.012 per audio minute at 32 streams. Baseten does not say where its clock sits. It also reports 93% on Full-Duplex-Bench and 73.5% pass^1 on τ²-Bench Voice for this stack ([source](https://www.baseten.co/blog/introducing-the-baseten-voice-agent-stack)).

**Myned AI framework test** (vendor-run: the authors make Voice Pipes; CPU only; 3,734 turns) ([source](https://huggingface.co/blog/myned-ai/voice-frameworks-cpu-benchmark)):

| Framework | Median reply, matched settings (about 600 ms silence) | Median reply, defaults | Questions answered too early, defaults | 64 conversations, one process on two cores |
|---|---|---|---|---|
| LiveKit Agents 1.9.5 | 1.92 s | 1.25 s | 13 | 768 of 768 turns, 6.5 s |
| Voice Pipes | 1.93 s | 1.54 s | 10 | 768 of 768 turns, 1.6 s |
| Pipecat 1.18.0 | 2.18 s | 1.37 s | 2 | **No turns completed** |
| Hugging Face speech-to-speech | 2.41 s | 2.11 s | 1 | Not given |

"With four processes on four cores, both completed every turn at 64 in under 2 s." Running several processes rather than one is therefore a capacity setting for Pipecat.

**arXiv 2611.19118** (Spanish freight negotiation; 77 calls per system; hosted model APIs; listener-side; no telephone network) ([source](https://arxiv.org/abs/2611.19118)):

| System | Latency to content, p50 / p95 | p50 without a tool call | p50 with a tool call | Self-reported against listener | WER |
|---|---|---|---|---|---|
| Pipecat 1.6.0 | 2,616.0 / 4,554.4 ms | 1,807 ms | 2,810.5 ms | 2,371 ms, 9% low | 6.03% |
| LiveKit Agents 1.6.8 | 3,090.0 / 4,630.2 ms | 2,110 ms | 3,231 ms | 2,417 ms, 22% low | 4.93% |
| GPT-Live | 2,444.8 / 4,813.8 ms | 2,145 ms | 3,068.9 ms | Not given | 1.47% |

**Telephony media paths with the AI models mocked.** These isolate the cost of the phone bridge ([jambonz whitepaper, vendor-run](http://jambonz.org/blog/whitepapers/jambonz-vs-livekit-voice-ai-benchmark.pdf); [rtpbench](https://www.aroztegi.com/writing/timing-voice-agents-from-the-wire)).

| Test | jambonz 11.0.4 | LiveKit |
|---|---|---|
| Sustainable sessions, 8 vCPU | 250 | 25 |
| Sustainable sessions, 16 vCPU | 450 | 35 |
| Turn latency at 25 calls, median / p95 | 1,460 / 1,580 ms | 1,556 / 1,765 ms |
| CPU cores per session | 0.014 (shared media process) | 0.100–0.116 (agent processes) |

| rtpbench, mock engine fixed at 1,501 ms | Turn latency p50 | Added by the media path | Interruption stop, p50 |
|---|---|---|---|
| LiveKit SIP | 1,833 ms | 335 ms (186 up, 149 down) | 306 ms |
| OpenSIPS AI Voice Connector CE | 1,511 ms | 9 ms | 24 ms |
| Asterisk + AVA | 1,588 ms | 88 ms | Never stopped |

**LiveKit's LLM board** (vendor-run; n = 4,965) covers one component, not the pipeline ([source](https://livekit.io/benchmarks/latency)).

| Hosted model | TTFT p50 | p95 | p99 |
|---|---|---|---|
| Gemma 4 31B | 195 ms | 806 ms | 1,165 ms |
| GPT-4.1 | 456 ms | 731 ms | 1,040 ms |
| GPT-5.6 Luna | 500 ms | 776 ms | 1,406 ms |
| Gemini 3.6 Flash | 805 ms | 1,520 ms | 2,085 ms |

The gaps that matter for this project are plain. Only NVIDIA and Baseten publish latency against load for a full open stack, and both use B200-class GPUs. No curve exists beyond one user for a single consumer or workstation GPU. Capacity on the chosen hardware must be measured.

### Task success: cascades hold their own on accuracy, and every system struggles to repeat itself

EVA-Bench finds that "no system simultaneously exceeds 0.5 on both EVA-A pass@1 and EVA-X pass@1" ([source](https://arxiv.org/abs/2605.13841)). In Bluejay × G2, the share of tasks that pass all five runs is 16 to 28 points below single-call success. In-house targets should therefore count tasks that pass every repeat, not tasks that pass once.

| Benchmark | Maintainer, licence | What it measures | Cascaded vs speech-to-speech result | Harness open and runnable? |
|---|---|---|---|---|
| [EVA-Bench](https://github.com/ServiceNow/eva) ([paper](https://arxiv.org/abs/2605.13841), [site](https://servicenow.github.io/eva/)) | ServiceNow AI Research; MIT code and data; release 3.0.0 on 2 Dec 2026 | 213 scenarios in 3 domains (airline 50, ITSM 80, HR 83; 121 tools), bot-to-bot audio; EVA-A (task completion by database state, faithfulness, speech fidelity) and EVA-X (conciseness, progression, turn-taking); pass@1, pass@k, pass^k; noise and accent perturbations; 9 languages including Hindi since v3 | Results table below | Yes. The system under test is a Pipecat-based assistant; the default caller and judges use paid APIs (ElevenLabs, Cartesia, GPT-5.2, Gemini) |
| [τ-Voice](https://arxiv.org/abs/2603.13686) in [tau2-bench](https://github.com/sierra-research/tau2-bench) | Sierra; MIT | 278 voice tasks (airline 50, retail 114, telecom 114); v2.0 covers 6 languages × 3 domains × 50 tasks; full-duplex simulated user | Audio-native providers only. Paper: text GPT-5 85% vs voice 31–51% clean and 26–38% realistic (gemini-live-2.5 31 / 26, gpt-realtime-1.5 49 / 35, grok-voice 51 / 38) | Yes for OpenAI, Gemini and xAI audio-native APIs; no cascaded adapter in the README |
| [Full-Duplex-Bench v1–v3](https://github.com/DanielLin94144/Full-Duplex-Bench) | Lin et al.; CC BY-NC 4.0 | v1 pause handling, backchannel, smooth turn-taking, interruption; v1.5 overlap; v2 multi-turn examiner; v3 real disfluent speech with chained tool use | v3 pass@1 / take-turn / latency / interrupt: GPT-Realtime 0.600 / 96.0% / 6.89 s / 13.5%; Gemini Live 3.1 0.540 / 78.0% / 4.25 s / 19.2%; cascaded 0.450 / 100.0% / 10.12 s / 33.0% ([v3 paper](https://arxiv.org/abs/2604.04847)) | Runnable, non-commercial use only; CANDOR subsets are gated |
| [VoiceAgentBench](https://arxiv.org/abs/2510.07978) ([code](https://github.com/ola-krutrim/VoiceAgentBench)) | Krutrim (Ola); Krutrim Community License | 6,000+ synthetic spoken queries, English and six Indic languages, tool calling | "ASR-LLM pipelines outperform end-to-end SpeechLMs, achieving up to 60.6% average parameter-filling accuracy on English" | Code public, under a vendor-specific licence; static audio, no latency |
| [VoiceAssistant-Eval](https://arxiv.org/abs/2509.22651) ([code](https://github.com/mathllm/VoiceAssistant-Eval)) | Academic; no LICENSE file found | 10,497 examples, 13 task categories across listening, speaking and viewing | Audio-language-model benchmark, not an agent or latency benchmark | Yes |
| [aiewf-eval](https://github.com/kwindla/aiewf-eval) | Kwindla Hultman Kramer (Daily); MIT per README, LICENSE file not found | 30-turn conversations at about 12K and 40K tokens of context; judged on tool use, instruction following and knowledge-base grounding; TTFAT and voice-to-voice timing | Results table below | Yes; built on Pipecat services, so any Pipecat LLM service class can be tested |
| [AudioAgentBench](https://arxiv.org/abs/2612.04598) ([code](https://github.com/Design-Arena/audio-agent-bench)) | Arcada Labs / The Intelligence Company; MIT, built on aiewf-eval | 6 fixed-trace multi-turn tasks, 221 turns of prerecorded audio in TTS and human-recorded variants, golden tool calls | Seven realtime systems, 420 session runs: top model 80.3% average pass rate; tool-use accuracy on action-bearing turns peaks at 61.4%; "Additional text/ASR and open-weight audio baselines also exhibit an action bottleneck" | Yes: `uv run audio-arena run <benchmark> --model <model> --service <service>` |
| [VAmoS Bench](https://arxiv.org/abs/2607.27453) | Veris AI; agent code public, platform proprietary | 100 card-support scenarios, LLM judge over transcript plus tool trace; 32 adversarial | Cascades on frameworks lead (Pipecat 71.0%, LiveKit 70.3%, Vapi 69.3%); speech-to-speech 51.0–67.0% in the paper | Agents only |
| [Bluejay × G2](https://getbluejay.ai/blog/bluejay-x-g2-voice-ai-agent-platform-evaluations) and [MIVAS-Bench](https://github.com/bluejay-ai-dev/mivas-bench) | Bluejay; MIVAS repo MIT, 9 public sample cases, "The full suite is held out" | Deterministic grading from tool log and database state; pass@1 and pass^5 | G2 run covers six cascaded platforms (section 1). MIVAS targets speech-to-speech models with a LiveKit cascade (Deepgram Flux, GPT-4.1, ElevenLabs) as baseline | Samples and harnesses public; full suite not |
| [Cekura CK-Task](https://benchmarks.cekura.ai/voice-platforms/real-calls) | Cekura | Recorded human callers replayed 3 times; ELO and pass³ | "7 of the 24 speech-to-speech models in CK-Task have a higher ELO than Fish Agent Platform" | Cases public; scoring on Cekura |
| [Artificial Analysis Speech to Speech Index v2.1](https://artificialanalysis.ai/methodology/speech-to-speech-benchmarking) and [Arena](https://artificialanalysis.ai/speech-to-speech/arena) | Artificial Analysis | 25% Big Bench Audio + 25% τ-Voice 2.0 + 25% Arena preference + 25% task success rate | Arena top two: Gemini Live Duplex 1 (Medium) Elo 1107 and cascaded Cartesia Managed Agents 1106 | No |
| [LiveKit capability benchmark](https://livekit.io/benchmarks/capabilities) | LiveKit | 100 hotel front-desk calls per LLM; pass rate, TTFT and time-to-first-sentence | LLM comparison inside one LiveKit agent; pass rates render as animated digits and could not be read | Scenarios in [livekit/agents examples](https://github.com/livekit/agents/tree/main/examples/hotel_receptionist) |

Also identified but not analysed: Audio MultiChallenge (ACL 2026; 452 conversations; best model 54.65% pass) ([paper](https://aclanthology.org/2026.acl-long.1654.pdf)), and CAVA ([site](https://talkarena.org/cava)).

#### EVA-Bench: the closest fit for a Pipecat cascade

EVA-Bench's system under test is already a Pipecat assistant, and it publishes three rows built only from open-weight models. EVA-A scores accuracy (task completion, faithfulness, speech fidelity); EVA-X scores experience (conciseness, progression, turn-taking). The results use clean audio, five trials and three pooled domains; ± values are omitted ([source](https://arxiv.org/html/2605.13841v3)).

| Architecture | System | EVA-A pass@1 | pass@k | pass^k | EVA-X pass@1 | Turn-taking | On-time / late turns | Response speed (overall / with tools / without) |
|---|---|---|---|---|---|---|---|---|
| Cascade | Nova-3 + GPT-5.4 + Sonic 3 | 0.504 | 0.809 | 0.217 | 0.007 | 0.283 | 48.4% / 48.7% | 3.94 / 5.19 / 2.91 s |
| Cascade | Scribe + Gemini-3-Flash + Conversational v3 | 0.490 | 0.730 | 0.269 | 0.024 | 0.451 | 48.9% / 50.4% | 4.16 / 5.29 / 2.42 s |
| Cascade | Parakeet-1.1 + Gemma-4-31B + Kokoro (open weights, self-hosted) | 0.403 | 0.748 | 0.169 | 0.010 | 0.308 | 32.7% / 64.3% | 4.83 / 5.37 / 4.29 s |
| Cascade | Ink-whisper + Haiku-4.5 + Sonic 3 | 0.234 | 0.516 | 0.057 | 0.009 | 0.312 | 44.0% / 53.6% | 3.40 / 3.54 / 3.35 s |
| Cascade | Nova-3 + GPT-5.4-mini + Aura-2 | 0.210 | 0.448 | 0.062 | 0.113 | 0.583 | 65.8% / 29.9% | 3.15 / 3.65 / 2.38 s |
| Cascade | Cohere-transcribe + Gemma-4-26B + Voxtral-4B-TTS (open weights) | 0.207 | 0.416 | 0.060 | 0.209 | 0.567 | 70.3% / 18.4% | 2.42 / 2.66 / 2.17 s |
| Cascade | Whisper-large-v3 + Qwen3.5-27B + Voxtral-4B-TTS (open weights) | 0.205 | 0.518 | 0.033 | 0.273 | 0.561 | 75.9% / 18.6% | 2.25 / 2.31 / 2.16 s |
| Hybrid | Gemini-3-Flash + Gemini-3.1-Flash-TTS | 0.431 | 0.812 | 0.158 | 0.000 | 0.019 | 1.0% / 97.3% | 7.47 / 9.10 / 5.24 s |
| Hybrid | Ultravox-Realtime | 0.270 | 0.503 | 0.108 | 0.029 | 0.417 | 45.7% / 50.3% | 4.84 / 6.99 / 1.39 s |
| Speech-to-speech | GPT-Realtime-1.5 | 0.467 | 0.710 | 0.283 | 0.566 | 0.815 | 79.9% / 7.9% | 1.80 / 2.40 / 1.01 s |
| Speech-to-speech | Gemini-3.1-Flash-Live | 0.292 | 0.552 | 0.132 | 0.589 | 0.830 | 88.6% / 10.4% | 2.29 / 2.85 / 1.29 s |
| Speech-to-speech | GPT-Realtime-mini | 0.163 | 0.318 | 0.059 | 0.406 | 0.818 | 80.5% / 4.7% | 1.48 / 1.87 / 1.07 s |

The open-weight models ran on H100s through vLLM (Gemma-4-31B on two, Qwen3.5-27B on four), with one conversation at a time. The slowest open cascade was late on 64% of turns, while the other two answered in 2.3 to 2.4 s on the same harness, so the choice and configuration of parts matter more than open weights as such. Background noise cost cascades 0.10 of task completion, against 0.04 for speech-to-speech ([source](https://arxiv.org/html/2605.13841v3)).

The multilingual release (2 December 2026) tested six systems in nine languages. Cartesia Managed Agents scored 0.86 EVA-A in English and ElevenAgents 0.79. EVA-A pass@1 averages 17 points below English, Hindi EVA-X is 18 points below, and no system passes more than 12% of scenarios on accuracy in all nine languages ([source](https://huggingface.co/blog/ServiceNow-AI/eva-bench-goes-multilingual)).

#### aiewf-eval: which LLMs hold up over a 30-turn voice conversation

The project calls about 700 ms TTFAT "a voice-use guideline". The local RTX 5090 rows show the latency gain from serving the model next to the agent ([source](https://github.com/kwindla/aiewf-eval)).

| Model (where served) | Pass rate | TTFAT P50 / P95 |
|---|---|---|
| gemini-3.7-flash, low reasoning | 99.9% | 821 / 1,656 ms |
| kimi-k2.6, thinking on | 98.8% | 1,560 / 5,393 ms |
| claude-haiku-5-5, low | 97.2% | 651 / 1,563 ms |
| muse-spark-open NVFP4 | 96.7% | 626 / 1,299 ms |
| gemma-4-31b-it, thinking off (Baseten) | 96.4% | 497 / 629 ms |
| qwen3.8-27b FP8 (Baseten) | 96.0% | 649 / 801 ms |
| gpt-4.1 | 95.9% | 743 / 1,086 ms |
| qwen3.8-27b NVFP4 (local RTX 5090) | 95.1% | 101 / 318 ms |
| gpt-4o-mini | 83.0% | not captured |
| nemotron-3.5-lightning, thinking off (local RTX 5090) | 69.6% | 63 / 70 ms |

| Speech-to-speech model (750 turns each) | Pass rate | Median voice-to-voice, turns without tools |
|---|---|---|
| Nova 2.5 Sonic (prompt-optimised) | 97.7% | 1,088 ms |
| GPT-Realtime-2.1 low | 93.2% | 1,568 ms |
| Grok Voice 3.0 | 92.8% | 1,984 ms |
| GPT-Realtime-1.5 | 92.5% | 1,120 ms |
| Gemini 3.8 Live | 89.5% | 1,440 ms |

#### Remaining task-success results

| Benchmark (status of the reading) | System or group | Result |
|---|---|---|
| τ-Voice 2.0, from [Google's evaluation PDF](https://storage.googleapis.com/deepmind-media/gemini/gemini_live_duplex_1_model_evaluation.pdf) (vendor-reported) | Gemini Live Duplex 1 | 84.7% |
| τ-Voice 2.0, from [arXiv 2612.21664](https://arxiv.org/html/2612.21664) (third-party reading) | Fish Realtime1-Mini | 80.7% |
| Same | GPT-Live-1 | 80.4% |
| Same | Gemini 4 Live | 79.3% |
| Same | Grok Voice 3.0 | 66.9% |
| Same | Eleven Realtime v1 Max | 57.8% |
| Same | GPT-Realtime-2.1 High | 35.8% |
| [VoiceAgentBench](https://arxiv.org/abs/2510.07978), 15 Dec 2026 (read through a third party; unverified) | Whisper-large-v3 + Llama 3.3 70B | 49.93% |
| Same | Whisper-large-v3 + Gemma 3 27B | 47.3% |
| Same | Whisper-large-v3 + Qwen3-8B | 45.8% |
| Same | Kimi-Audio-7B | 42.89% |
| Same | Qwen2.5-Omni-7B | 1.00% |
| [VAmoS](https://arxiv.org/html/2607.27453), pooled over 3,300 calls (vendor-run) | Simple scenarios | 65.8% |
| Same | Complex scenarios, "the weakest group for all eleven voice agents" | 52.2% |
| Same | Adversarial scenarios | 73.4% |

VAmoS also shows how one weak part sinks an open-model build. The all-NVIDIA Pipecat agent completed 43.0% of tasks against 71.0% for the hosted-API Pipecat agent, and 33 of its 300 calls never spoke because the hosted Magpie TTS service failed at start-up ([source](https://arxiv.org/html/2607.27453)).

### Open-source tools: every layer is covered, but no single tool does the whole job

#### Recommended toolchain

| Job | Tool | Licence |
|---|---|---|
| Behaviour regression, repeat-run consistency | Pipecat Evals | BSD-2-Clause |
| Server-side latency by stage | Pipecat `UserBotLatencyObserver` and OpenTelemetry spans | BSD-2-Clause |
| Concurrency sweep with client-side timing | NVIDIA blueprint `scaling-perf` | Apache-2.0 |
| Timing from two-channel recordings | hotato; signalwire/latency_checker | MIT; MIT |
| Phone and SIP leg | rtpbench; OB-Voice-Latency; SIPp for call load | Apache-2.0 (two bundled config files are GPL-3.0-or-later and MIT); MIT; GPL-2.0-or-later |
| LLM serving load | GuideLLM; `vllm bench serve`; AIPerf | Apache-2.0 for all three |
| ASR | pipecat-ai/stt-benchmark; Open ASR Leaderboard scripts | BSD-2-Clause; Apache-2.0 |
| TTS latency and WER | coval-ai/benchmarks runner | Apache-2.0 |
| TTS quality | UTMOSv2; NISQA | MIT; MIT for code (model-weight licence not checked) |
| Turn detection | livekit/eot-bench | Apache-2.0 |
| Task success | EVA-Bench | MIT; the default caller and judges use paid APIs |
| LLM behaviour over long conversations | AudioAgentBench; aiewf-eval | MIT; MIT per README only |

Five useful tools have **no licence file that could be found**, so clear them before commercial use: aiewf-eval (its README says MIT), Seed-TTS-eval, voip_patrol, the jambonz load driver and VoiceAssistant-Eval. The code repository for Daily's January 2026 stack also lacks one at its root. Two more are not standard open source: Full-Duplex-Bench is non-commercial (CC BY-NC 4.0), and VoiceAgentBench uses the vendor's own Krutrim Community License. This report treats those two as reference only.

#### What Pipecat's own eval framework can and cannot measure

This was checked in the local checkout. Pipecat's documentation draws the same line: "Pipecat Evals is built for development" ([docs](https://docs.pipecat.ai/pipecat/evals/overview)).

| Question | Can it? | Detail | File |
|---|---|---|---|
| Did the bot say or do the right thing on each turn? | Yes | Scripted scenarios check transcripts, replies, function calls and turn-completion markers by text match or LLM judge | `/home/user/pipecat/src/pipecat/evals/script.py` |
| Did it reach the caller's goal? | Yes | An LLM persona plays the caller and a judge decides; it also measures turns, duration, words, latency and function calls | `/home/user/pipecat/src/pipecat/evals/simulation.py` |
| Interruptions, keypad tones, vision, recorded user audio? | Yes | `send_after:` for barge-in; text and audio modes; Kokoro speaks the user and Moonshine or Whisper transcribes the bot | `/home/user/pipecat/evals/release/README.md` |
| Is it consistent across repeats? | Yes | `--repeat N`; WAV recordings and a `results.jsonl` per run | `/home/user/pipecat/src/pipecat/evals/suite.py` |
| Is there a ready-made suite? | Yes | 144 bot entries, 31 scripted and 6 simulated scenario files, 4 runs at a time, local Ollama judge (`gemma4:12b`) | `/home/user/pipecat/evals/release/manifest.yaml` |
| Does the LLM follow turn-completion markers? | Yes | Separate suite; 8,500 runs take about an hour | `/home/user/pipecat/evals/turn-completion/README.md` |
| Did a reply meet a latency budget? | Pass or fail only | `within_ms` is a budget timed at the harness client | `/home/user/pipecat/src/pipecat/evals/script.py`, `results.py` |
| What are the p50, p95 and p99? | **No** | The simulation `latency` measure is the slowest reply, and its text and audio versions "are not comparable"; nothing aggregates percentiles | `/home/user/pipecat/src/pipecat/evals/simulation.py` |
| What does a phone or WebRTC caller hear? | **No** | The eval transport is "a WebSocket server speaking RTVI" for one client; codecs, jitter buffers and telephony are outside the path | `/home/user/pipecat/src/pipecat/evals/transport.py` |
| How many calls can one deployment hold? | **No** | `concurrency` counts eval runs, each against its own spawned bot | `/home/user/pipecat/src/pipecat/evals/suite.py` |
| Does the voice sound good? | **No** | No audio-quality scorer; verdicts come from an LLM judge | `/home/user/pipecat/src/pipecat/evals/judge.py` |
| Can it test non-Pipecat agents? | **No** | It drives bots that expose Pipecat's eval transport | `/home/user/pipecat/src/pipecat/evals/` |

Pipecat's latency instruments sit outside the eval package. `UserBotLatencyObserver` (`/home/user/pipecat/src/pipecat/observers/user_bot_latency_observer.py`) times from `VADUserStoppedSpeakingFrame` to `BotStartedSpeakingFrame` and emits a per-stage breakdown. The metrics classes (`/home/user/pipecat/src/pipecat/metrics/metrics.py`) cover TTFB, TTFA, TTFAT, processing time, token use and Smart Turn. OpenTelemetry spans carry `turn.user_bot_latency_seconds` (`/home/user/pipecat/src/pipecat/utils/tracing/turn_trace_observer.py`). All of these are server-side.

The observer reports one value per turn, so percentiles need a few lines of your own. This sketch collects them; pass `observer` in the `observers` list of the `PipelineWorker`:

```python
import statistics

from pipecat.observers.user_bot_latency_observer import UserBotLatencyObserver

latencies: list[float] = []
observer = UserBotLatencyObserver()


@observer.event_handler("on_latency_measured")
async def on_latency_measured(observer, latency_seconds):
    latencies.append(latency_seconds)


def percentiles() -> dict[str, float]:
    """Return server-side voice-to-voice percentiles in seconds."""
    cuts = statistics.quantiles(latencies, n=100, method="inclusive")
    return {"p50": cuts[49], "p90": cuts[89], "p95": cuts[94], "p99": cuts[98]}
```

#### Whole-pipeline behaviour and task success

"No release found" in these tables means none was seen, not that none exists.

| Tool | Licence | Maintainer | Latest release (source) | Measures | How to run |
|---|---|---|---|---|---|
| Pipecat Evals (`pipecat.evals`) | BSD-2-Clause | Daily / Pipecat | pipecat-ai 1.19.0, 18 Dec 2026 ([PyPI](https://pypi.org/project/pipecat-ai/)) | Scripted and simulated behavioural pass/fail, function calls, barge-in, latency budgets | `python bot.py -t eval --port 7860`, then `pipecat eval run scenarios/<name>.yaml --bot-url ws://localhost:7860 -v`; `pipecat eval suite <manifest.yaml> --repeat 5` |
| [EVA-Bench](https://github.com/ServiceNow/eva) | MIT | ServiceNow AI Research | 3.0.0, 2 Dec 2026 | Task completion by database state, faithfulness, speech fidelity, turn-taking, response speed, pass^k; cascade or speech-to-speech Pipecat assistant | `python main.py` with `EVA_DOMAIN`, `EVA_LANGUAGE`, `EVA_MODEL_LIST`; or `docker compose run --rm benchmark`; `streamlit run apps/analysis.py` |
| [aiewf-eval](https://github.com/kwindla/aiewf-eval) | MIT per README (LICENSE file not found) | Kwindla Hultman Kramer | No tagged release found | 30-turn tool-use, instruction-following and grounding pass rate; TTFAT and voice-to-voice from audio | `uv run multi-turn-eval run aiwf_medium_context --model <model> --service <Pipecat service class>`; `uv run multi-turn-eval judge runs/<run>` |
| [AudioAgentBench](https://github.com/Design-Arena/audio-agent-bench) | MIT | Arcada Labs | Paper 2 Dec 2026 | Six fixed-trace multi-turn tasks, turn-level judge, `WAV V2V` from audio with Silero VAD | `uv run audio-arena run <benchmark> --model <model> --service <service>`; `uv run audio-arena judge runs/<run>` |
| [tau2-bench (τ-Voice)](https://github.com/sierra-research/tau2-bench) | MIT | Sierra | v2.0.0 | Task success of audio-native models under a full-duplex simulated user | `uv sync --extra voice`; `tau2 run --audio-native --audio-native-model <model>` |
| [Full-Duplex-Bench](https://github.com/DanielLin94144/Full-Duplex-Bench) | CC BY-NC 4.0 | Lin et al. | v3 code and data, 20 May 2026 | Pause handling, backchannel, turn-taking, interruption, tool use under disfluency | Per-version scripts; NVIDIA's blueprint ships a client in `benchmarking_tools/Full-Duplex-Bench-Eval/` |
| [VoiceAgentBench](https://github.com/ola-krutrim/VoiceAgentBench) | Krutrim Community License | Ola Krutrim | No release found | Spoken tool-calling accuracy, English and six Indic languages | `python voice_agent_bench/inference.py …`; `python voice_agent_bench/evaluate.py …` |
| [LiveKit Agents test framework](https://docs.livekit.io/agents/start/testing/test-framework) | Apache-2.0 | LiveKit | livekit-agents 1.9.7, 22 Dec 2026 ([PyPI](https://pypi.org/project/livekit-agents/)) | Text-level behavioural tests of LiveKit agents: `result.expect.next_event().is_function_call(...)`, `.judge(llm, intent=…)` | pytest inside a LiveKit Agents project |
| [voicetest](https://github.com/voicetestdev/voicetest) | Apache-2.0 | voicetestdev | 0.60, 9 Dec 2026 ([PyPI](https://pypi.org/project/voicetest/)) | LLM-simulated users and LLM judges at text level; imports Retell, Vapi, LiveKit, Bland and Telnyx agent configs | `uv tool install voicetest`; `voicetest demo --serve` |
| [cekura-bench](https://github.com/cekura-ai/cekura-bench) | MIT code, CC BY 4.0 cases | Cekura | No release found | Speech-to-speech, STT, TTS and turn benchmarks; workflow scoring needs the Cekura platform | See repository |
| [MIVAS-Bench](https://github.com/bluejay-ai-dev/mivas-bench) | MIT for repository materials | Bluejay | No release found | Deterministic tool, handoff and database-state verifiers; 9 public sample cases | Provider harnesses in the repository |

#### End-to-end latency, load and caller-side timing

`scaling-perf` is the only open load client found that speaks Pipecat's RTVI protocol. It has not been tried against this checkout.

| Tool | Licence | Maintainer | Latest release (source) | Measures | How to run |
|---|---|---|---|---|---|
| [NVIDIA blueprint `benchmarking_tools/scaling-perf`](https://github.com/NVIDIA-AI-Blueprints/nemotron-voice-agent) | Apache-2.0 (source) | NVIDIA | No tagged release found | N concurrent WebSocket callers playing WAVs against a Pipecat RTVI endpoint or an OpenAI-Realtime-compatible endpoint; client-side end-to-end per turn (avg, p95, min, max), audio glitch detection, server RTVI metrics | `./simulate_concurrency.sh --protocol rtvi --clients "1 2 4 8 16" --skip-bot-intro --insecure` |
| [Kyutai Unmute load test](https://github.com/kyutai-labs/unmute) | MIT | Kyutai | No tagged release found | Concurrent WebSocket clients against an Unmute server | `uv run unmute/loadtest/loadtest_client.py --server-url ws://localhost:8000 --n-workers 16` |
| [OB-Voice-Latency](https://github.com/openbenchmarks-labs/OB-Voice-Latency) | MIT | OpenBenchmarks Labs | No release; 2 commits | PSTN caller (`harness/bench.py`) plus offline Silero-VAD judge for TTFAB from dual-channel recordings; needs a Plivo account and billed calls | `uv venv && uv pip install -r requirements.txt`; `.venv/bin/python -m harness.bench --help`; `.venv/bin/python -m judge --gate-a` |
| [rtpbench](https://github.com/jjaroztegi/rtpbench) | Apache-2.0 (two bundled config files under GPL-3.0-or-later and MIT) | Juanjo Aroztegi | 0.4.1, 14 Nov 2026 ([PyPI](https://pypi.org/project/rtpbench/0.4.1)) | Calls an agent over SIP, times turn latency and barge-in from captured RTP packets, 24 SIP conformance cases, `tc netem` impairment profiles, error bars calibrated against a reference agent | `uv run rtpbench calibrate --profiles clean --turns 5`; `uv run --extra vad rtpbench target sip:agent@host --profiles clean,lte` |
| [hotato](https://github.com/attenlabs/hotato) | MIT (bundled AMI clips CC BY 4.0) | attenlabs | 1,311 commits; release not captured | Talk-over, missed barge-in, dead air and slow replies from two-channel recordings; Pipecat integration listed in Pipecat's docs | `uv add "hotato[pipecat]"`; wrap an eval run in `turn_taking(max_dead_air_sec=4.0)` or add `HotatoObserver(out_dir="hotato-output")` ([Pipecat docs](https://docs.pipecat.ai/pipecat/evals/platforms/hotato)) |
| [signalwire/latency_checker](https://github.com/signalwire/latency_checker) | MIT | SignalWire | No release found | Human → AI response latency from stereo (left human, right AI) or diarised mono recordings; avg, trimmed avg, median, p50–p99 | `audio-analyze <recording>`; `latency-ui` for the browser view |
| [evalkit `voice-test`](https://pypi.org/project/syntropylabs-evalkit) | Apache-2.0 SDK | SyntropyLabs | 0.3.10, 14 Dec 2026 | WebSocket caller (Twilio media stream or PCM16), two-channel recording, response delay from WebRTC VAD; "does not dial phone numbers or join SIP or WebRTC calls"; full scoring runs on the vendor's platform | `pip install "syntropylabs-evalkit[voice]"`; `evalkit voice-test check --url ws://localhost:8765/ws --format pcm16 --sample-rate 16000` |
| [voice-negotiation-agents harness](https://github.com/AILabFr8tech/voice-negotiation-agents) | Apache-2.0 | Freight Technologies (AILabFr8tech) | Paper 14 Nov 2026 | Listener-side latency instrument validated against simulated agents with known delays | See repository |
| [voice-frameworks-cpu-benchmark](https://github.com/myned-ai/voice-frameworks-cpu-benchmark) | Apache-2.0 | Myned AI | Dec 2026 | Replays recordings into Pipecat, LiveKit Agents, HF speech-to-speech and Voice Pipes; reply time, CPU, memory | See repository |
| [jambonz load driver](https://github.com/jambonz/jambonz-livekit-load-testing-benchmarks) | No LICENSE file found | jambonz | Harness 1.0.0 per whitepaper | Go SIP/RTP caller fleet with wire-side turn latency, mock STT/LLM/TTS server, echo responder for calibration | `go run ./cmd/mockserver`; `go run ./cmd/echoresponder -port 5070`; `go run ./cmd/driver -scenario scenarios/floor-echo.yaml` |
| [`lk perf agent-load-test`](https://github.com/livekit/livekit-cli) | Apache-2.0 | LiveKit | Not captured | Room and agent-dispatch load for LiveKit agents; prints dispatch time and agent join delay | `lk perf agent-load-test --rooms 20 --agent-name <agent> --duration 10m` |
| [SIPp](https://github.com/SIPp/sipp) | GPL-2.0-or-later | SIPp project | Not captured | SIP call generator; RTP through `rtp_stream` or pcap play; README notes "limited support of media plane"; no speech-aware timing | Scenario XML with `rtp_stream="file.wav"` |
| [voip_patrol](https://github.com/jchavanton/voip_patrol) | LICENSE file not found on `master` | jchavanton (GitHub) | 1.0 (breaking release, per README) | XML call scenarios, JSON results, RTP statistics, a load-test example | `./voip_patrol --help`; Docker quick start in the repository |

#### Component layers

| Layer | Tool | Licence | Maintainer | Latest release (source) | Measures | How to run |
|---|---|---|---|---|---|---|
| ASR | [pipecat-ai/stt-benchmark](https://github.com/pipecat-ai/stt-benchmark) | BSD-2-Clause | Daily / Pipecat | No release; results dated 23–26 Nov 2026 | Time to final segment (median, P95, P99) and semantic WER over 1,000 samples of `pipecat-ai/smart-turn-data-v3.1-train`, through Pipecat STT services | `uv run stt-benchmark run --services <names> [--vad-stop-secs 0.3 --concurrency 8]`; `uv run stt-benchmark wer`; `uv run stt-benchmark report` |
| ASR, TTS | [coval-ai/benchmarks](https://github.com/coval-ai/benchmarks) | Apache-2.0 | Coval | No release found | STT time to final and WER; TTS time to first audio and WER; a new provider needs an adapter in `runner/src/coval_bench/providers/` | `docker compose run --rm runner probe-latency --kind tts`; `runner sweep --kind stt --only <provider>/<model>` |
| ASR | [Open ASR Leaderboard](https://github.com/huggingface/open_asr_leaderboard) | Apache-2.0 | Hugging Face | Active | Batch WER and RTFx on short-form, long-form and multilingual sets; not streaming latency | Per-library scripts, for example `bash transformers/submit_jobs_*.sh` |
| TTS | [Seed-TTS-eval](https://github.com/BytedanceSpeech/seed-tts-eval) | No LICENSE file found | ByteDance | Not captured | WER (Whisper-large-v3 for English, Paraformer for Chinese) and speaker similarity (WavLM-large) | `bash cal_wer.sh meta.lst <synth_dir> en`; `bash cal_sim.sh …` |
| TTS | [UTMOSv2](https://github.com/sarulab-speech/UTMOSv2) | MIT | sarulab-speech | Git install | Predicted MOS | See repository |
| TTS | [NISQA](https://github.com/gabrielmittag/NISQA) | MIT (code) | G. Mittag | nisqa 2.0.post2, 8 Mar 2024 ([PyPI](https://pypi.org/project/nisqa/)) | Non-intrusive speech quality and naturalness | See repository |
| Turn detection | [livekit/eot-bench](https://github.com/livekit/eot-bench) | Apache-2.0 (code and dataset) | LiveKit (vendor of a competing detector) | v1.1, Nov 2026 | False-cutoff rate at 300 and 600 ms latency budgets and mean latency at 5% and 10% cutoff budgets on 5,454 real human-to-agent turns in 14 languages including Hindi; ships a Smart Turn adapter | `python -m pip install -e ".[dev]"`; `eot-harness compare-models output/…/en` |
| Turn detection | [Smart Turn](https://github.com/pipecat-ai/smart-turn) | BSD-2-Clause | Daily / Pipecat | v3.2 | Open model with open train and test sets (`pipecat-ai/smart-turn-data-v3.2-test`) | See repository |
| Turn detection | Pipecat turn-completion suite | BSD-2-Clause | Daily / Pipecat | In checkout | LLM adherence to turn-completion markers | `/home/user/pipecat/evals/turn-completion/README.md` |
| LLM serving | [GuideLLM](https://github.com/vllm-project/guidellm) | Apache-2.0 | vllm-project | 0.9.0, 8 Dec 2026 ([PyPI](https://pypi.org/project/guidellm/)) | TTFT, inter-token latency and throughput distributions under synchronous, concurrent, constant, Poisson and sweep profiles | `guidellm benchmark --target http://localhost:8000 --profile kind=concurrent,streams=16,warmup=0.1,cooldown=0.1` |
| LLM serving | [`vllm bench serve`](https://docs.vllm.ai/en/latest/benchmarking/cli) | Apache-2.0 | vLLM | vllm 0.35.0, 8 Dec 2026 ([PyPI](https://pypi.org/project/vllm/)) | Mean, median and P99 TTFT, time per output token, inter-token latency, throughput | `vllm bench serve --backend vllm --model <model> --endpoint /v1/completions --dataset-name sharegpt --num-prompts <N>` |
| LLM serving | [AIPerf](https://github.com/ai-dynamo/aiperf) | Apache-2.0 | NVIDIA (ai-dynamo) | 0.15.0, 12 Dec 2026 ([PyPI](https://pypi.org/project/aiperf/)) | Successor to GenAI-Perf for generative-AI endpoint load | `pip install aiperf` |
| LLM serving | [GenAI-Perf](https://pypi.org/project/genai-perf/) | BSD-3-Clause-style (NVIDIA) | NVIDIA | 0.0.16, 26 Aug 2025 | README: "GenAI-Perf is being phased out… please use AIPerf instead" | Superseded |
| LLM serving | [LLMPerf](https://github.com/ray-project/llmperf) | Apache-2.0 | ray-project (Anyscale) | "This repository was archived by the owner on Dec 17, 2025" | Load and correctness tests of LLM APIs | Archived |

Pipecat has no Gepard service in this checkout, so any tool that drives a Pipecat TTS service class needs an integration first. Whether GuideLLM, AIPerf or `vllm bench serve` can drive Gepard's vLLM path is not established, because it emits audio tokens rather than chat completions.

Two of these tools publish results that set component targets.

| STT benchmark (hosted services, 23–26 Nov 2026) | Median time to final segment | P95 | P99 | Semantic WER |
|---|---|---|---|---|
| Cartesia ink-2 | 264 ms | 285 ms | 298 ms | 0.74% |
| Deepgram nova-3 | 271 ms | 349 ms | 372 ms | 1.10% |
| ElevenLabs scribe_v3_live | 280 ms | 302 ms | 315 ms | 0.77% |
| Soniox stt-rt-v6 | 287 ms | 350 ms | 360 ms | 0.78% |
| AssemblyAI stt-3-7-realtime-agent | 289 ms | 412 ms | 514 ms | 0.63% |

The repository can run Pipecat's NVIDIA and Whisper services but publishes no rows for local models ([source](https://github.com/pipecat-ai/stt-benchmark)). In the checkout, `/home/user/pipecat/src/pipecat/services/stt_latency.py` gives both a 1.0 s placeholder that should be replaced with a measured value.

| eot-bench, English (vendor-run: LiveKit ships the top detector) | False cutoffs at 300 ms | At 600 ms | Mean latency at a 5% cutoff budget | At 10% |
|---|---|---|---|---|
| LiveKit Turn Detector v1.1 | 13.4% | 7.5% | 810 ms | 414 ms |
| Deepgram Flux | 22.3% | 13.5% | 1,409 ms | 826 ms |
| Smart Turn v3.2 | 46.8% | 22.9% | 1,384 ms | 956 ms |
| VAD baseline | 79.3% | 33.4% | 1,600 ms | 1,130 ms |

Source: [eot-bench](https://github.com/livekit/eot-bench).

#### Commercial testing platforms (reference only, not recommended components)

These sell what the open tools lack: managed simulated callers on real phone numbers at scale, continuous scoring of live calls, and compliance paperwork. Pricing and capacity are vendor statements. Evalion was not assessed.

| Platform | What it does | Published pricing and limits | Beyond the open tools |
|---|---|---|---|
| [Hamming](https://hamming.ai/product/automated-testing) | Automated testing, red teaming, production monitoring; accents, interruptions, background noise, DTMF, IVR trees | Pricing not public; claims "50K+ concurrent test calls" and "4M+ calls tested" | Scale of concurrent real calls; production analytics; published threshold guidance ([methodology](https://hamming.ai/methodology)) |
| [Coval](https://www.coval.ai/pricing) | Simulation and evaluation; public STT, TTS, LLM and speech-to-speech boards | Starter $100 per month (100 simulated minutes), Growth $500 (1,000 minutes); overage $0.40 and $0.25 per minute; 5 and 25 concurrent simulations; HIPAA, SOC 2, GDPR | Managed simulations, compliance attestations; its STT and TTS runner is open (Apache-2.0) |
| [Cekura](https://www.cekura.ai/pricing) | Testing and monitoring with 33 predefined metrics including "Stop Time After User Interruption" | $0.25 per voice-testing minute, $0.05 per monitored call, 10 and 50 concurrent calls; Startup plan $500 per month; enterprise adds load testing, red teaming, vendor bake-offs, VPC or on-premises | Real-call replay with human recordings; cross-vendor bake-offs; public benchmark boards |
| [Bluejay](https://getbluejay.ai/pricing) | Simulated "digital humans", degraded phone lines, load testing | Growth $500 per month (1,500 simulated minutes); Scale $1,000 (4,000 minutes, 200 concurrent simulations and load testing) | Deterministic graders on tool log and database state at scale; degraded-line audio profiles |
| [Roark](https://roark.ai/pricing) | "Simulation over real PSTN & WebRTC, 45 languages", 500+ metrics, production monitoring and call replay, OpenTelemetry traces, Pipecat integration | $0.15, $0.10 or $0.05 per simulated minute by plan, plus provider costs; 10, 25 or 100 concurrent lines | PSTN and WebRTC simulation in many languages; call replay from production |

At $0.05 to $0.40 per simulated minute, 1,000 two-minute calls cost roughly $100 to $800 (derived). For production traces, Pipecat's documentation points to OpenTelemetry export into Arize AX or open-source Phoenix ([docs](https://docs.pipecat.ai/pipecat/evals/overview)).

### Measurement pitfalls that move a result more than most vendor gaps

A latency figure can be interpreted only with eight facts attached: clock start and stop, vantage point, transport, endpointing settings, turn mix, statistic, sample size and load.

| Pitfall | Evidence | What to do |
|---|---|---|
| Clock definition | The choice shifts a figure "by 300 to 1,700 ms" ([Codebridge](https://www.codebridge.tech/articles/voice-ai-phone-agents-latency-benchmark)) | Start at the end of the caller's speech and include endpointing |
| Quoting server-side or platform-reported figures as the caller's wait | See the next table: reported minus measured ranges from about +380 ms to −490 ms | Report server and caller figures separately; never subtract a constant |
| Media path hidden in the number | Same mock engine: +335 ms through LiveKit SIP, +9 ms through OpenSIPS, +88 ms through Asterisk ([rtpbench](https://www.aroztegi.com/writing/timing-voice-agents-from-the-wire)) | Run a fixed-delay mock engine through your own phone bridge |
| Pinned against default endpointing | Openbenchmarks pins 0.1 s on three platforms ([source](https://openbenchmarks.com/voice-agent-latency/how-voice-agent-latency-is-measured)); Telnyx set 150 ms on Vapi ([source](https://github.com/team-telnyx/benchmark/blob/main/voice-ai/2026-10-first-response-latency/report/REPORT.md)); VAmoS targeted about 800 ms ([source](https://arxiv.org/html/2607.27453)); G2 ([source](https://ai.g2.com/evaluations/voice/reports/G2_Voice_AI_Evaluation_Methodology.pdf)) and Cozzo ([source](https://cozzo.io/benchmarks/phone-calls)) kept defaults. Codebridge cut LiveKit's end-of-turn decision from 586 to 271 ms by moving VAD and endpoint delays from 0.55 / 0.50 s to 0.25 / 0.25 s ([source](https://www.codebridge.tech/articles/voice-ai-phone-agents-latency-benchmark)). Pipecat went from 1.37 s at defaults to 2.18 s at matched settings ([Myned](https://huggingface.co/blog/myned-ai/voice-frameworks-cpu-benchmark)) | Publish the settings; compare only like with like |
| Speech detector choice | Six onset definitions move p50 by "about 100–150 ms" ([Telnyx](https://github.com/team-telnyx/benchmark/blob/main/voice-ai/2026-10-first-response-latency/report/REPORT.md)). Energy thresholds read "long, by 87 to 110 ms at the median and up to 274 ms at p95"; webrtcvad and Silero at 16 kHz read short with a 190–310 ms spread; Silero at 8 kHz reads long and misses some replies; packet timing read −2 to +9 ms ([rtpbench](https://www.aroztegi.com/writing/timing-voice-agents-from-the-wire)) | Fix the detector and check it first against a reference agent with a known delay |
| Mono recordings | Twilio's default mono recordings "begin after the agent has already started its greeting"; a first pass returned 0.00 s for all sixty calls ([voiceagentbench](https://voiceagentbench.com/latency)) | Record two channels (`RecordingChannels=dual`) |
| First sound is not the answer | On 44 of 89 kept Vapi turns, more than half a second passed between first sound and the actual reply ([Openbenchmarks](https://openbenchmarks.com/voice-agent-latency)). Speko lists 1,106 ms to first sound and 1,403 ms to the answer for gpt-live-1 ([source](https://speko.com/benchmarks/s2s)). AudioAgentBench adds silent padding to TTFB ([source](https://github.com/Design-Arena/audio-agent-bench)). Gepard's 68.7 ms TTFA includes 20.5 ms of leading silence ([source](https://www.nineninesix.ai/blog/gepard-coval-tts-leaderboard)) | Time both first sound and first content |
| Browser compared with phone | Phone medians were 0.28–0.69 s slower on the same four platforms ([Cozzo](https://cozzo.io/benchmarks/phone-calls)). Cekura mixes both in one table ([source](https://benchmarks.cekura.ai/speech-to-speech/real-calls/methodology)); G2 uses each platform's "standard ingress" ([source](https://ai.g2.com/evaluations/voice/reports/G2_Voice_AI_Evaluation_Methodology.pdf)) | State the transport on every figure |
| Turn mix | A tool call added 0.9–1.1 s ([arXiv 2611.19118](https://arxiv.org/abs/2611.19118)). With and without tools: 5.37 against 4.29 s for the open cascade and 2.40 against 1.01 s for GPT-Realtime-1.5 ([EVA-Bench](https://arxiv.org/html/2605.13841v3)). Retell took 640 ms after a short request and 2,560 ms after a phone number ([voiceagentbench](https://voiceagentbench.com/latency)) | Report tool and non-tool turns separately |
| Statistic | Cekura's real-calls P50 is a median of per-call means ([source](https://benchmarks.cekura.ai/speech-to-speech/real-calls/methodology)); its synthetic board ([source](https://benchmarks.cekura.ai/voice-agent-workflows)) and LiveTok ([source](https://labs.livetok.ai/latency-benchmark)) report means; NVIDIA's statistic is unknown ([source](https://github.com/NVIDIA-AI-Blueprints/nemotron-voice-agent/blob/main/docs/04-evaluation-and-performance.md)). Below 20 turns a nearest-rank p95 "is the slowest turn" ([SyntropyLabs](https://syntropylabs.ai/blog/measure-voice-agent-latency-from-a-recording)) | Use percentiles over turns; give no p95 from fewer than about 100 turns |
| Who chose the models | Vendors chose in Cekura's synthetic board ([source](https://benchmarks.cekura.ai/voice-agent-workflows)); the tester chose in Bluejay × G2 ([source](https://ai.g2.com/evaluations/voice/reports/G2_Voice_AI_Evaluation_Methodology.pdf)); one stack was pinned in VAmoS ([source](https://arxiv.org/html/2607.27453)), LiveTok ([source](https://labs.livetok.ai/latency-benchmark)) and Cekura's fixed-stack test ([source](https://www.cekura.ai/discover/p99-latency-voice-ai-agents)); every platform ran a different LLM in Openbenchmarks ([source](https://github.com/openbenchmarks-labs/OB-Voice-Latency/blob/main/data/latest-voice.json)) and Telnyx's run ([source](https://github.com/team-telnyx/benchmark/blob/main/voice-ai/2026-10-first-response-latency/report/REPORT.md)) | Name every model in the result |
| Small samples and scheduling | Cozzo's medians were 1.04–1.56 s overnight and 1.25–1.86 s in the late afternoon of the same day ([source](https://cozzo.io/benchmarks/phone-calls)); Codebridge has 5–21 turns per cell ([source](https://www.codebridge.tech/articles/voice-ai-phone-agents-latency-benchmark)); Telnyx ran calls in provider blocks with its own agent on the caller's network ([source](https://github.com/team-telnyx/benchmark/blob/main/voice-ai/2026-10-first-response-latency/report/REPORT.md)) | Interleave systems, spread calls over the day, call from outside your network |
| One warm call presented as capacity | Cold starts took about 30 s (ASR), 60 s (TTS) and 3 minutes (vLLM) on Modal ([Daily](https://www.daily.co/blog/building-voice-agents-with-nvidia-open-models)); jambonz was flat from 25 to 300 sessions, then p95 rose 16.6% at 400 and 65.2% at 525 with failures under 0.5% ([whitepaper](http://jambonz.org/blog/whitepapers/jambonz-vs-livekit-voice-ai-benchmark.pdf)); Baseten's median rose from 0.94 to 1.14 s ([source](https://www.baseten.co/blog/introducing-the-baseten-voice-agent-stack)) | Test cold, warm and at load; watch p95 as well as failures |
| Speed bought by interrupting callers | Per 100 calls, Vapi barged in 54 times and Retell 126 ([VAmoS](https://arxiv.org/html/2607.27453)); at a 300 ms budget Smart Turn v3.2 cuts off 46.8% of turns against 13.4% for LiveKit's detector ([eot-bench, vendor-run](https://github.com/livekit/eot-bench)); NVIDIA's faster 500 ms VAD setting doubled false take-overs, 0.58 against 0.277 ([source](https://build.nvidia.com/nvidia/nemotron-voice-agent)) | Report false cutoffs and talk-over from the same run as latency |

#### How far platform-reported latency differs from the caller's wait

| Study | Platform or framework | Reported figure compared with the measured one |
|---|---|---|
| [Openbenchmarks](https://openbenchmarks.com/voice-agent-latency/how-voice-agent-latency-is-measured) | Stated generally; its [data file](https://github.com/openbenchmarks-labs/OB-Voice-Latency/blob/main/data/latest-voice.json) records one basis: Telnyx, 12 turns, on a retired WebSocket path | About 490 ms lower; the platform's own recording reads about 550 ms earlier |
| [Telnyx-run](https://github.com/team-telnyx/benchmark/blob/main/voice-ai/2026-10-first-response-latency/report/REPORT.md) | Retell | 10–60 ms lower |
| Same | ElevenLabs | 235–365 ms lower |
| [voiceagentbench](https://voiceagentbench.com/latency) | Retell | About 380 ms **higher** (1,682 against 1,300 ms) |
| [arXiv 2611.19118](https://arxiv.org/abs/2611.19118) | Pipecat | 9% lower |
| Same | LiveKit | 22% lower |
| [Daily](https://www.daily.co/blog/building-voice-agents-with-nvidia-open-models) | WebRTC agents, server-side against client-side | About 250 ms lower; the telephony path adds 300–600 ms |

The defensible statement is "a few hundred milliseconds, with size and sign depending on what the platform's own metric includes".

### Benchmark plan (synthesis): three rings, from component to phone call

**This plan is the report's own synthesis, not a published method.** Ring 1 tests components, ring 2 the whole pipeline server-side under rising load, and ring 3 what a caller experiences. Each target points to a published figure. Those figures come from different clocks, so a target applies only to its own row.

#### Component figures not listed elsewhere in this section

| Component | Published figure | Who measured | Source |
|---|---|---|---|
| Gepard TTS, single stream | TTFA 46 ms; real-time factor 0.067 (synthesis time divided by audio length) | nineninesix, vendor-run | [Blog](https://www.nineninesix.ai/blog/why-gepard-runs-on-vllm) |
| Gepard TTS, capacity | TTFA about 50 ms on an RTX 5090; "up to 256 conversations" on one 96 GB GPU; 64–128 streams recommended for live calls | nineninesix, vendor-run | [Model card](https://huggingface.co/nineninesix/gepard-1.0), [blog](https://www.nineninesix.ai/blog/why-gepard-runs-on-vllm) |
| Gepard on Coval's open runner | TTFA 68.7 ms p50 / 85.8 ms p90; WER 5.23% (whisper-1); 30 samples; 25 Aug 2026 | nineninesix, vendor self-run | [Blog](https://www.nineninesix.ai/blog/gepard-coval-tts-leaderboard) |
| Gepard on Seed-TTS-eval | WER 0.036; speaker similarity 0.585; UTMOS 2.64; NISQA 4.25 | nineninesix, vendor-run | [Model card](https://huggingface.co/nineninesix/gepard-1.0) |
| Hosted TTS leaders, TTFA | Palabra 32 ms; Deepdub 45; Gradium 49; Inworld TTS-2 Flash 51; Rime Coda 64 | Coval | [Coval](https://benchmarks.coval.ai/) |
| Speech fidelity in a pipeline | 0.954 for the Kokoro cascade; 0.974–0.989 for cascades with hosted TTS | ServiceNow | [EVA-Bench](https://arxiv.org/html/2605.13841v3) |
| Platform overhead beyond the LLM | 1.33 s on a LiveKit run: endpointing about 0.5 s, first synthesised audio 0.23 s, playout about 0.6 s | G2 | [Methodology](https://ai.g2.com/evaluations/voice/reports/G2_Voice_AI_Evaluation_Methodology.pdf) |
| Scoring thresholds | G2: full marks at 1.0 s median and 2.0 s p95, zero at 4.0 s and 6.0 s; interruption "stops within 0.5 s median" | G2 | [Methodology](https://ai.g2.com/evaluations/voice/reports/G2_Voice_AI_Evaluation_Methodology.pdf) |
| Same | With telephony: P50 under 1.5 s, P90 under 2.5 s, P95 under 3.5 s | Hamming | [Guide](https://hamming.ai/resources/how-to-evaluate-voice-agents) |
| Same | Gate P95 at 1.5 × median; human reference of 208 ms mean turn offset | Cekura | [P99 article](https://www.cekura.ai/discover/p99-latency-voice-ai-agents) |
| Capacity definition | Highest concurrency with under 0.5% failed calls and p95 within 25% of the unloaded baseline | jambonz | [Whitepaper](http://jambonz.org/blog/whitepapers/jambonz-vs-livekit-voice-ai-benchmark.pdf) |

#### The plan

| Ring | Layer | Open tool | Workload and concurrency | Metric | Target | Source of the target |
|---|---|---|---|---|---|---|
| 1 | Streaming ASR | stt-benchmark through the model's Pipecat service class; Open ASR Leaderboard scripts for batch WER | The benchmark's 1,000 samples plus Hindi and other Indic sets; 1, 8, 16, 32, 64 streams per GPU | Time to final segment, median / P95 / P99; semantic WER | Median ≤ 271–280 ms; P95 ≤ 302–349 ms; P99 ≤ 315–372 ms; WER ≤ 0.77–1.10%. Then write the measured P99 into `stt_latency.py` | nova-3 and scribe_v3_live on [stt-benchmark](https://github.com/pipecat-ai/stt-benchmark) |
| 1 | LLM serving | `vllm bench serve`, GuideLLM or AIPerf | Prompts of about 12K tokens, plus ShareGPT; 1, 8, 16, 32, 64 | TTFT p50 / p95 / p99; inter-token latency; tokens/s | ≤ 195 ms p50 and ≤ 806 ms p95. Stretch: about 101 / 318 ms, though that figure is TTFAT, a later point than TTFT | Hosted Gemma 4 31B on [LiveKit's board](https://livekit.io/benchmarks/latency); local RTX 5090 row in [aiewf-eval](https://github.com/kwindla/aiewf-eval) |
| 1 | LLM behaviour | aiewf-eval (no licence file found) or AudioAgentBench (MIT); Pipecat turn-completion suite | 30-turn medium and long contexts; 1 | Pass rate; TTFAT P50 / P95 | Pass rate ≥ 95.9%; TTFAT under 700 ms | gpt-4.1 row and guideline in [aiewf-eval](https://github.com/kwindla/aiewf-eval); open models reached 95.1–96.4% |
| 1 | Gepard latency | Coval runner with a Gepard adapter; Pipecat TTFB and TTFA metrics | Coval's prompts; 1, 16, 64, 128 streams | TTFA p50 / p90 per stream; real-time factor; leading silence | Reproduce 46 ms on one stream and 68.7 / 85.8 ms on Coval's runner. Stretch: the hosted leaders' 32–64 ms. No published target exists at 64 or 128 streams | [Vendor blog](https://www.nineninesix.ai/blog/why-gepard-runs-on-vllm), [vendor self-run](https://www.nineninesix.ai/blog/gepard-coval-tts-leaderboard), [Coval](https://benchmarks.coval.ai/) |
| 1 | Gepard quality | Coval runner for WER; UTMOSv2; NISQA; Seed-TTS-eval (no licence file found) | Seed-TTS-eval English set, plus Indic sets; offline | WER; speaker similarity; predicted quality | WER 0.036 and NISQA 4.25 on Seed-TTS-eval; WER ≤ 5.23% on Coval's scorer | [Model card](https://huggingface.co/nineninesix/gepard-1.0), [vendor self-run](https://www.nineninesix.ai/blog/gepard-coval-tts-leaderboard) |
| 1 | Turn detection | eot-bench with its Smart Turn adapter; Pipecat `send_after` scenarios; hotato | eot-bench English and Hindi; offline, then in the pipeline | False cutoffs at 300 / 600 ms; latency at 5% / 10% budgets; barge-in stop time; talk-over | Reproduce 46.8% / 22.9%, then tune towards 13.4% / 7.5%; barge-in stop ≤ 0.5 s median | [eot-bench](https://github.com/livekit/eot-bench) (vendor-run); [G2 rubric](https://ai.g2.com/evaluations/voice/reports/G2_Voice_AI_Evaluation_Methodology.pdf) |
| 2 | Whole pipeline, server-side | `UserBotLatencyObserver`, OpenTelemetry, `scaling-perf` | Scripted WAV turns with and without a tool call; 1, 2, 4, 8, 16, 32, 64, then a long run at the chosen capacity | Voice-to-voice P50 / P90 / P95 / P99; stage breakdown; audio glitches; failed turns | 508 ms P50 / 544 ms P90 at 1 stream; ≤ 0.93 s through 64; capacity by the jambonz definition above | [Daily](https://www.daily.co/blog/building-voice-agents-with-nvidia-open-models); [NVIDIA](https://github.com/NVIDIA-AI-Blueprints/nemotron-voice-agent/blob/main/docs/04-evaluation-and-performance.md) (statistic unknown, 4 × B200); [jambonz](http://jambonz.org/blog/whitepapers/jambonz-vs-livekit-voice-ai-benchmark.pdf) |
| 2 | Cold start and reliability | Pipecat `StartupTimingObserver`; connect counts from the load client | Fresh containers; ramp from 1 to 64 | Time to ready per service; connect rate | Connect rate ≥ 99.7%; no silent calls; cold starts compared with 30 s, 60 s and 3 min | [VAmoS](https://arxiv.org/html/2607.27453); [Daily](https://www.daily.co/blog/building-voice-agents-with-nvidia-open-models) |
| 3 | Caller side, WebRTC | Client-side recordings scored by hotato or latency_checker | The same scripted turns over the production transport; 1, then capacity | Reply latency p50 / p90 / p95; talk-over; dead air | p50 ≤ 0.76 s and p90 ≤ 1.09 s; stretch 0.41 / 0.49 s | Retell and ElevenLabs browser rows, [Cozzo](https://cozzo.io/benchmarks/phone-calls); 0.76 s also equals [Daily's](https://www.daily.co/blog/building-voice-agents-with-nvidia-open-models) server figure plus 250 ms |
| 3 | Caller side, phone | OB-Voice-Latency (needs a Plivo account) or two-channel carrier recordings with a fixed detector; rtpbench for SIP timing; SIPp for load | Openbenchmarks' four-turn script; at least 400 usable turns; 1, then production load | Time to first audio and first content, p50 / p90 / p95 / p99; p95 ÷ p50 | **p50 ≤ 1.0–1.3 s; p95 ≤ 1.8–2.0 s;** p95 ÷ p50 ≤ 1.5 | [Cozzo](https://cozzo.io/benchmarks/phone-calls), [Openbenchmarks](https://openbenchmarks.com/voice-agent-latency), [G2](https://ai.g2.com/evaluations/voice/reports/G2_Voice_AI_Evaluation_Methodology.pdf), [Cekura](https://www.cekura.ai/discover/p99-latency-voice-ai-agents) |
| 3 | Task success and experience | EVA-Bench with the stack as its Pipecat assistant; Pipecat simulated evals with `--repeat 5` | EVA's three domains, English and Hindi; one conversation at a time | EVA-A and EVA-X pass@1 and pass^k; turn-taking; response speed; tasks passing all five runs | Beat 0.403 / 0.169 (EVA-A pass@1 / pass^k); then match 0.490–0.504; EVA-X well above 0.010; response ≤ 2.25 s; beat 61.1% all-of-five on comparable tasks | Open-cascade and best-cascade rows, [EVA-Bench](https://arxiv.org/html/2605.13841v3); Pipecat row, [G2 build note](https://ai.g2.com/build-notes/we-ran-the-same-90-voice-ai-tasks-five-times-here-s-what-we-learned-about-reliability) |
| 3 | Speech quality on the line | NISQA on the agent's channel; a reference ASR for agent-speech WER | Recordings from the phone ring | NISQA; speech fidelity | NISQA ≥ 4.43; speech fidelity ≥ 0.974 | ElevenLabs live lines, [Cekura](https://benchmarks.cekura.ai/experiments/production-voice-agents); hosted-TTS cascades, [EVA-Bench](https://arxiv.org/html/2605.13841v3) |

#### What counts as matching the hosted platforms (synthesis)

- **On the phone:** p50 at or under 1.0–1.3 s and p95 at or under 1.8–2.0 s, from a two-channel recording, with production endpointing and a published detector. A p50 between 1.3 and 1.5 s meets Hamming's target but trails the leaders.
- **Over WebRTC:** a p50 of about 0.75–1.0 s.
- **On tasks:** EVA-A pass@1 of about 0.49–0.50 with pass^k reported beside it, and a clear improvement on the open cascade's EVA-X.

**The latency budget is tight but plausible for one caller.** The phone target leaves about 0.5 to 0.6 s server-side for endpointing, ASR finalisation, the LLM's first sentence and first audio, plus 0.3 to 0.6 s of telephony and playout. Daily's 508 ms total shows that budget has been met once, for one user, with Magpie rather than Gepard. Whether it holds at 16 to 64 callers is the main unknown.

**Order of work.** Run ring 1 first: it needs no full deployment, and each result fixes a setting (ASR timeout, vLLM batching, Gepard streams per GPU, Smart Turn threshold). Use ring 2 to find capacity. Run ring 3 last, because phone calls cost money and only a configuration that has passed the first two rings is worth calling.

**Where the open stack is most likely to miss.** The first risk is turn-taking: Smart Turn's false-cutoff rate, and the 0.010 EVA-X of the Kokoro cascade. The second is Gepard under load, where no per-stream TTFA is published above one stream. The third is repeatability: the Pipecat build passed all five runs on only 61.1% of tasks in Bluejay × G2.

### Corrections to the earlier report

These rows compare the 17 November 2026 report (`/home/user/pipecat/reports/Cascaded voice agent production stacks.md`) with the December notes.

| Earlier statement | What the notes now show | Source |
|---|---|---|
| Platform-reported latency "ran about 490 ms below what recordings showed", called part of a "consistent signal" | The recorded basis is 12 turns on one vendor (Telnyx) over a retired WebSocket path. Other studies range from 10–60 ms low to about 380 ms high | [Openbenchmarks data file](https://github.com/openbenchmarks-labs/OB-Voice-Latency/blob/main/data/latest-voice.json), [Telnyx](https://github.com/team-telnyx/benchmark/blob/main/voice-ai/2026-10-first-response-latency/report/REPORT.md), [voiceagentbench](https://voiceagentbench.com/latency) |
| Open cascades at "0.9 to 1.1 s at production concurrency" match ElevenLabs on phone calls (1.0 to 1.4 s) | Not like for like. NVIDIA's 0.86–0.93 s is server-side with an unknown statistic; Baseten's 0.94–1.14 s has no stated clock. The ElevenLabs figures are caller-side phone medians | [NVIDIA](https://github.com/NVIDIA-AI-Blueprints/nemotron-voice-agent/blob/main/docs/04-evaluation-and-performance.md), [Baseten](https://www.baseten.co/blog/introducing-the-baseten-voice-agent-stack) |
| "Independent benchmarks disagree", citing Telnyx and Cekura | Both are vendor-run: Telnyx sells a platform that it ranks first, and Cekura sells testing | [Telnyx](https://github.com/team-telnyx/benchmark/blob/main/voice-ai/2026-10-first-response-latency/report/REPORT.md), [Cekura](https://benchmarks.cekura.ai/voice-agent-workflows) |
| Cekura's "matched-agent run placed ElevenLabs fastest at 1.27 s mean and Pipecat at 1.97 s" | On the board as updated 16 Dec 2026, Retell is fastest at 0.95 s and ElevenLabs reads 1.11 s; Pipecat is unchanged at 1.97 s. Vendors chose their own models, so the run is not matched | [Cekura](https://benchmarks.cekura.ai/voice-agent-workflows) |
| Pipecat's 3.15 s in Cekura's test is "six times Daily's own figure for the same framework" | The arithmetic is right but the comparison is not like for like: Cekura's per-turn figure has no stated call path and uses the tester's agent, while Daily's 508 ms is server-side, single-user and on co-located models | [Cekura](https://www.cekura.ai/discover/p99-latency-voice-ai-agents), [Daily](https://www.daily.co/blog/building-voice-agents-with-nvidia-open-models) |
| "No credible public concurrency benchmarks exist"; no source publishes concurrent calls per GPU for a complete open stack | Two latency-against-load results exist: NVIDIA (1–64 streams on 4 × B200) and Baseten (1–56 calls on three GPUs). Both are vendor-run, neither states a capacity limit, and neither covers a consumer GPU, so load-testing is still required | [NVIDIA](https://github.com/NVIDIA-AI-Blueprints/nemotron-voice-agent/blob/main/docs/04-evaluation-and-performance.md), [Baseten](https://www.baseten.co/blog/introducing-the-baseten-voice-agent-stack) |
| Full-audio-path and load testing are commercial only | Open tools now cover SIP, phone, recording-based and WebSocket load tests: rtpbench, OB-Voice-Latency, hotato, latency_checker and `scaling-perf`. Managed callers at scale and continuous live scoring remain commercial | Tool tables above |
| "Measure caller-side latency and false cutoffs with Pipecat's eval harness" | The harness cannot do this. It is a WebSocket client with pass or fail latency budgets and no phone or WebRTC path. Use the ring 1 and ring 3 tools | `/home/user/pipecat/src/pipecat/evals/transport.py`, `results.py` |
| Gemma 4 31B and Qwen3.8 27B pass "about 96% to 98%" of turns, level with Claude Haiku 4.5 at 98.0% | 96.4% for Gemma 4 31B; 96.0% (FP8, hosted) and 95.1% (NVFP4, local) for Qwen3.8 27B; the Haiku row read is claude-haiku-5-5 at 97.2% | [aiewf-eval](https://github.com/kwindla/aiewf-eval) |
| Qwen3.8 27B at 101 ms local against 649 ms hosted, given as "TTFT" | The metric is TTFAT, and the two rows use different quantisation (NVFP4 local, FP8 hosted), so the whole gap is not due to location | [aiewf-eval](https://github.com/kwindla/aiewf-eval) |
| Nemotron Speech Streaming beats Deepgram nova-3 on Pipecat's STT benchmark (221 ms median) | The figure is confirmed on Pipecat's site (221 ms median, 238 ms P95, benchmark dated 26 Aug 2026), but the comparison is not like-for-like: the Nemotron rows were self-hosted with no public-network round trip, and the page says they do "not compare directly with the hosted services". The benchmark repository publishes no local-model rows | [Pipecat STT benchmark](https://www.pipecat.ai/benchmarks/speech-to-text), [stt-benchmark](https://github.com/pipecat-ai/stt-benchmark) |
| LiveKit and Pipecat phone latency "Not tested" (Openbenchmarks column) | Still excluded by Openbenchmarks, but Cozzo timed its own builds by phone: LiveKit at 1.52 s and 1.80 s, Pipecat at 1.80 s, all over hosted model APIs | [Cozzo](https://cozzo.io/benchmarks/phone-calls), [round 6](https://cozzo.io/benchmarks/round-6) |

### Open questions

- **How fast is Gepard in a real pipeline?** No in-pipeline figure, no independent TTFA and no per-stream TTFA at 64 or 128 streams exist. This checkout also has no dedicated Gepard service.
- **How does a fully self-hosted open stack sound and respond over a phone line?** The 0.8–1.1 s estimate rests on one server-side test plus published offsets.
- **What capacity will the chosen hardware hold?** Hardware is not fixed, and no curve exists for a single consumer or workstation GPU, so no capacity or cost-per-minute target is set.
- **How does the stack perform in Indic languages end to end?** EVA-Bench's per-system Hindi figures and Smart Turn's Hindi results on eot-bench were not captured. No open TTS naturalness scorer for Indic languages was found, and the validity of UTMOSv2 and NISQA for Indic speech is unchecked.
- **Can standard LLM load tools drive Gepard's vLLM path?** Not established.
- **What will a full run cost?** EVA-Bench's paid caller and judges and the phone-ring call charges were not estimated.
- **Which G2 platforms were timed over a phone number?** That disclosure sits on a results page that did not load, so the Bluejay × G2 latencies cannot be sorted by path.
- **Results not retrieved:** Telnyx's harness (HTTP 403), LiveKit's capability pass rates, MIVAS-Bench results, AudioAgentBench's open-weight baselines and the τ-bench voice leaderboard.
