# Section 4 review: Gepard TTS and its integration into Pipecat

Review date: 2026-12-25 (UTC). Reviews the report section "## Gepard drops into Pipecat through the Cartesia service with no new code" (lines 103-154 of `/home/user/pipecat/reports/Cascaded voice agent production stacks.md`, written 2026-11-17) and its notes (`/home/user/pipecat/research_notes/Cascaded voice agent production stacks/gepard_model.md`).

**How this was checked**

- Pipecat side: read from the local checkout at commit `d2f810c` (code level matches the 1.11.0 changelog entry). Line numbers below refer to that checkout.
- Gepard side: `nineninesix-ai/gepard-vllm`, `gepard-inference` and `gepard-train` were cloned and read, not executed. `gepard-vllm` is at commit `c2c20b4` (2026-07-06), which is still the tip of `main` on 2026-12-25.
- Primary pages opened directly: both Hugging Face model cards, the arXiv abstract page, the nineninesix pricing page, docs, docs changelog and AsyncAPI spec, the vendor blog posts, Docker Hub tags, and the NVIDIA Open Model License PDF.
- Mock tests: I wrote a small WebSocket/HTTP mock that reproduces the message behaviour read in `gepard-vllm/server.py` (chunk / done / error, no timestamps) and ran the local Pipecat `CartesiaTTSService` and `CartesiaHttpTTSService` against it on CPU. These results show what **Pipecat** does with that protocol. They are **not** tests of the real Gepard server; nothing here was run on a GPU.
- Could not reach: the GitHub API (issue lists were read through a page fetch only), Reddit, and the Hugging Face discussion thread list.

**Headline results**

1. The self-hosted Gepard server never sends word timestamps, and the vendor's hosted API docs say the same ("`add_timestamps` is accepted but inert"). With the stock `CartesiaTTSService`, the bot's text reaches the LLM context only after the whole turn's audio and the server's `done`. If the user interrupts, nothing from that turn is recorded.
2. No constructor option fixes this. `push_text_frames=True` raises `TypeError`; `reuse_context_id_within_turn=False` breaks the turn. The workable choices are the HTTP service (sentence-accurate, not streamed) or a small subclass (commits text early).
3. The hosted price is now $15 per 1M characters, not $5.
4. The hosted API has moved to a "new synthesis engine" that is natively 48 kHz and serves Southeast Asian voices. It no longer behaves like the open 22.05 kHz weights, so hosted tests do not predict self-hosted behaviour.
5. vLLM is pinned (`vllm==0.23.0`); the report's "unpinned" claim repeats a stale README line.
6. The "80 GB" figure is just 0.82 of a 96 GB card. The vendor's own tuning guide lists 24 GB and 16 GB starting configurations, but only the 96 GB card has published measurements.
7. No new Gepard release, no official Pipecat or LiveKit plugin, and no independent evaluation were found. Upstream Pipecat is at 1.19.0 with the same Cartesia wire protocol.

---

## 1. Corrections to the existing section

Status values: **Confirmed**, **Corrected**, **Qualified** (true but needs a caveat), **Resolved** (an open question now answered), **Could not verify**.

| # | Claim in the section | Status | Corrected / verified value | Source |
|---|---|---|---|---|
| 1 | Gepard is a ~556M-parameter autoregressive model: 14-layer Qwen3.5 backbone, 32 audio heads, stop head, NVIDIA NanoCodec | Confirmed | ≈555.7M parameters; backbone 14 layers, hidden 1024, 8 heads; codec 22.05 kHz, 21.5 frames/s, 1.89 kbps | [gepard-1.0 card](https://huggingface.co/nineninesix/gepard-1.0); `gepard-vllm/README.md` L18-19; `config.py` L40-44 |
| 2 | Released mid-2026; Gepard 1.1 in September | Confirmed | arXiv v1 dated Sat 4 Jul 2026; `gepard-vllm` first commit 2026-07-03; Docker image `2.0.0` pushed 2026-06-27; `gepard-1.1` repo created 2026-09-05, last modified 2026-09-10 | [arXiv 2609.04222](https://arxiv.org/abs/2609.04222); git log of [gepard-vllm](https://github.com/nineninesix-ai/gepard-vllm); [Docker Hub tags](https://hub.docker.com/r/ylankgz/gepard-vllm/tags); [HF API gepard-1.1](https://huggingface.co/api/models/nineninesix/gepard-1.1) |
| 3 | arXiv ID 2609.04222 | Qualified | ID and "Submitted on 4 Jul 2026" both appear on the arXiv page. A "2609" identifier with a July date is unusual; a long moderation hold would explain it, but that is my guess, not a sourced fact. Cite the ID and the v1 date together | [arXiv 2609.04222](https://arxiv.org/abs/2609.04222) |
| 4 | "Must run on an unmodified vLLM engine" | Qualified | No compute kernels are modified, but the server is not stock vLLM usage: it registers a custom model class, patches the worker's `_model_forward`, runs the codec inside the EngineCore process through `collective_rpc`, and sets `VLLM_ALLOW_INSECURE_SERIALIZATION=1`. It is tied to one vLLM version (0.23.0) | `gepard-vllm/server.py` L9-11, L52-57, L144-153; `engine/engine.py` L66-106; `Dockerfile` L39 |
| 5 | Licence: Apache-2.0 weights; NanoCodec under NVIDIA Open Model License; "codec licence text not reviewed" | Confirmed, now reviewed | See section 4.5. The codec licence (version dated June 14, 2024) allows commercial use and derivative models, claims no ownership of outputs, and requires a notice file on redistribution | [gepard-1.0 card](https://huggingface.co/nineninesix/gepard-1.0); [NVIDIA licence PDF](https://developer.download.nvidia.com/licenses/nvidia-open-model-license-agreement-june-2024.pdf); [NanoCodec card](https://huggingface.co/nvidia/nemo-nano-codec-22khz-1.89kbps-21.5fps) |
| 6 | (implied) the serving code is open source | Corrected | `gepard-vllm` has **no LICENSE file** at commit `c2c20b4`. `gepard-inference` and `gepard-train` do carry Apache-2.0 `LICENSE` and `NOTICE` files. The licence of the serving code is therefore unstated; ask the vendor before redistributing a modified server | file listing of the three cloned repos; [gepard-inference NOTICE](https://github.com/nineninesix-ai/gepard-inference/blob/main/NOTICE) |
| 7 | First audio ~46 to 50 ms; 68.7 ms p50 on Coval's harness | Confirmed as vendor-measured; Qualified | 46 ms is single-stream, on a 96 GB RTX PRO 6000, over an SSE endpoint. Under load it is much higher (row 8). Coval run: 68.7 ms p50, 85.8 ms p90, 104.8 ms worst, 30 samples, run by the vendor against its own API | [vLLM blog](https://www.nineninesix.ai/blog/why-gepard-runs-on-vllm); [Coval post](https://www.nineninesix.ai/blog/gepard-coval-tts-leaderboard); `gepard-vllm/bench/BENCHMARKING.md` §4 |
| 8 | Up to 256 streams on a 96 GB GPU; 64 to 128 recommended | Qualified | Vendor sample output on the 96 GB card: 1 stream → TTFB p50 47 ms, RTF 0.068; 128 streams → TTFB p50 342 ms (p99 611 ms), RTF p50 0.62; 256 streams → TTFB p50 716 ms (p99 1.8 s), RTF p50 1.18. At 256 each stream is **slower than real time**; 256 is an admission ceiling, not a usable live-call figure. The "~50 ms" figure does not hold at the recommended 64 to 128 range | `gepard-vllm/bench/BENCHMARKING.md` §4 (L93-106) |
| 9 | "No figure for 24 GB or 48 GB cards" | Corrected | The vendor's tuning guide gives **unmeasured starting points**: ≥48 GB → 256 streams; RTX 5090 32 GB → 128-192; RTX 4090/3090 24 GB → 64-128 (example uses 96); 16 GB → 32-64. Only the 96 GB card has published numbers | `gepard-vllm/bench/BENCHMARKING.md` §7 (L223-246) |
| 10 | Output: 22.05 kHz; server resamples; hosted API offers mu-law and a-law at 8 kHz | Corrected | Self-hosted WebSocket: `pcm_s16le` **only**, any other encoding returns an error and closes the socket; any sample rate, resampled per chunk. Self-hosted HTTP: `raw` or `wav`, `pcm_s16le` or `pcm_f32le`. mu-law / a-law exist only on the hosted API, which now also offers 24, 44.1 and 48 kHz and calls 48 kHz "native" | `gepard-vllm/server.py` L204-216, L292-297, L444-454; [hosted AsyncAPI](https://docs.nineninesix.ai/api-reference/asyncapi.yaml); [docs changelog](https://docs.nineninesix.ai/changelog.md) |
| 11 | Languages: English (US, UK), Spanish (Mexico), Portuguese (Brazil), Dutch; marketing page says 23 | Confirmed for the open weights | Both model cards list those four languages. The hosted voice library now lists 45 voices across 14 language tags (adds en-SG, id-ID, ms-MY, fil-PH, th-TH, vi-VN, km-KH, lo-LA, my-MM). The `/tts` page still says "23 languages"; nothing explains that number | [gepard-1.0 card](https://huggingface.co/nineninesix/gepard-1.0); [gepard-1.1 card](https://huggingface.co/nineninesix/gepard-1.1); [hosted voices doc](https://docs.nineninesix.ai/api-reference/voices.md); [/tts page](https://www.nineninesix.ai/tts) |
| 12 | Voice cloning: SIM 0.585 against 0.79 to 0.87 for peers | Confirmed (vendor-run) | Seed-TTS-eval, 1,088 prompts. 1.1 leaves speaker similarity unchanged | [gepard-1.0 card](https://huggingface.co/nineninesix/gepard-1.0); [gepard-1.1 card](https://huggingface.co/nineninesix/gepard-1.1) |
| 13 | WER 0.036 on Seed-TTS-eval; NISQA 4.25 | Confirmed (vendor-run) | These are 1.0 numbers. The 1.1 card states 1.1 "was not re-run on Seed-TTS-eval" | [gepard-1.1 card](https://huggingface.co/nineninesix/gepard-1.1) |
| 14 | Failure modes: 1.0 has 88 unusable outputs in 63,000; 1.1 has 12 | Confirmed (vendor-run, 2026-09-02) | Also: end-to-end WER 0.0813 → 0.0773 (the row the vendor says to quote); catastrophic outputs 3.13% → 2.97%; truncated 595 → 557; runaway 200 → 188. The benchmark has no digits, abbreviations or long text | [gepard-1.1 card](https://huggingface.co/nineninesix/gepard-1.1) |
| 15 | Serving: FastAPI + vLLM, Cartesia-compatible HTTP and WebSocket, Postgres voice store | Confirmed | Extra detail: the server creates no tables; the `voices` table must be created by hand. Voice ids are Postgres UUIDs. Docker image `ylankgz/gepard-vllm`, tags `2.0.0`, `2.1.0`, `latest` (= 2.1.0, 2026-07-06, ~11 GB) | `gepard-vllm/README.md` L64-78; `voices_store.py` L29-35, L53-55; [Docker Hub tags](https://hub.docker.com/r/ylankgz/gepard-vllm/tags) |
| 16 | Hosted option: $5 per 1M characters, 5 to 100 concurrent streams by tier | **Corrected** | **$15 per 1M characters** on 2026-12-25 ($5 minimum top-up buys 333,333 characters; 100,000 free characters). Tiers unchanged: 60 req/min + 5 streams; 600 + 25 after $50 of purchases; 6,000 + 100 by contacting sales | [pricing page](https://www.nineninesix.ai/pricing); [docs changelog v0.5.0](https://docs.nineninesix.ai/changelog.md); [rate limits](https://docs.nineninesix.ai/rate-limits.md) |
| 17 | No Gepard code in the local checkout; `CartesiaTTSService` takes `url`, `CartesiaHttpTTSService` takes `base_url` | Confirmed | `url` default at `tts.py` L252; `base_url` at L799. Still true upstream at 1.19.0: no Gepard or nineninesix service directory or changelog entry | `/home/user/pipecat/src/pipecat/services/cartesia/tts.py`; upstream clone at commit `7d96b51` (2026-12-24) |
| 18 | The constructor snippet with `settings=CartesiaTTSService.Settings(voice=..., model="gepard-1.0")` | Confirmed | Constructs without error in the local checkout and emits the expected JSON (section 4.1). `model` is ignored by the self-hosted server; the hosted API validates it | mock run; `gepard-vllm/server.py` L98, L357-463; [hosted AsyncAPI](https://docs.nineninesix.ai/api-reference/asyncapi.yaml) |
| 19 | "Whether the Gepard server returns [word timestamps] is undocumented" | **Resolved: it does not** | The self-hosted server emits only `chunk`, `done` and `error`. The hosted docs say: "No `flush_done`, no word/phoneme timestamps (`add_timestamps` is accepted but inert)" | `gepard-vllm/server.py` L255-265, L390-405; [hosted AsyncAPI](https://docs.nineninesix.ai/api-reference/asyncapi.yaml) |
| 20 | Pipecat sends whole sentences; prosody resets at each sentence | Confirmed | Each `transcript` message is an independent generation. Token-level streaming (`TextAggregationMode.TOKEN`) must not be used: each token would be synthesized as its own utterance | `gepard-vllm/server.py` L249-253, L390-399; `README.md` L359-361 |
| 21 | "Effective first audio is LLM time-to-first-sentence plus about 50 ms" | Qualified | Holds only at low concurrency on a large GPU (row 8). No number exists for smaller cards | `gepard-vllm/bench/BENCHMARKING.md` §4 |
| 22 | Gepard delivers audio in a few large chunks | Confirmed and quantified | First chunk 10 frames ≈ 0.47 s of audio; later chunks 86 frames ≈ 4.0 s each (21.5 frames/s). Both are tunable | `gepard-vllm/config.py` L100-111; [latency post](https://www.nineninesix.ai/blog/tts-latency-benchmark-websocket-2026) |
| 23 | Server ships with no authentication, open CORS, a debug endpoint and an **unpinned vLLM** dependency | Partly corrected | Auth, CORS and debug endpoint: confirmed. vLLM: **pinned** to `vllm==0.23.0` in both `Dockerfile` and `setup.sh` since commit `c2c20b4` (2026-07-06). The README "Pin vLLM" to-do is stale. Other pins: `nemo-toolkit[tts]==2.7.3`, `transformers==5.3.0`, `numpy==2.2.4`. Still loose: no lockfile or hashes, `asyncpg` and build tools unpinned, `huggingface_hub` unpinned in `setup.sh`, base image by tag, `curl … | sh` installer | `gepard-vllm/Dockerfile` L9, L33-41; `setup.sh` L47-75; `README.md` L365-387; `server.py` L76-82, L546-560 |
| 24 | Local checkout "about four minor releases behind (1.11.0 against 1.15.0 on 29 October 2026)" | Corrected | Upstream changelog: 1.15.0 on 2026-10-28, 1.16.0 on 2026-11-11 (already out when the report was written), 1.17.0 on 2026-11-22, 1.18.0 on 2026-12-04, 1.19.0 on 2026-12-17. The checkout is **eight** minor releases behind as of 2026-12-25 | upstream `CHANGELOG.md` at commit `7d96b51`; local `CHANGELOG.md` L10 |
| 25 | Reference-stack table: Pipecat paths | Confirmed | All 22 paths in the table exist in the checkout. Smart Turn default model file is `smart-turn-v3.2-cpu.onnx`. One caveat: `NvidiaSTTService` defaults to NVIDIA's cloud endpoint (`grpc.nvcf.nvidia.com:443`), so `server=` must be overridden for a local deployment | `audio/turn/smart_turn/local_smart_turn_v3.py` L40-50; `services/nvidia/stt.py` L261 |
| 26 | Vendor README class name `CartesiaHTTPTTSService` | Confirmed mismatch | Pipecat's class is `CartesiaHttpTTSService`; the README import fails as written. The README also uses the deprecated `voice_id=` argument | `gepard-vllm/README.md` L316-330; `tts.py` L768 |
| 27 | README: `HF_TOKEN` "needs access to the gated model" | Could not verify the need | The HF API reports `gated: false` for `gepard-1.0`, `gepard-1.1` and the NanoCodec repo. The token is probably unnecessary; untested | HF listing 2026-12-25; [NanoCodec API](https://huggingface.co/api/models/nvidia/nemo-nano-codec-22khz-1.89kbps-21.5fps) |
| 28 | Vendor claim: production serves from one RTX 4090 | Could not verify independently | Still a vendor statement. It is consistent with the vendor's 24 GB starting configuration, but no 4090 measurements are published | [Coval post](https://www.nineninesix.ai/blog/gepard-coval-tts-leaderboard); `bench/BENCHMARKING.md` §7 |

Rows of the reference-stack table other than the TTS row and the Pipecat paths (ASR, LLM, transport, scaling choices) belong to other reviewers and were not checked here.

---

## 2. Protocol compatibility: Pipecat Cartesia services against the Gepard server

### 2.1 What Pipecat sends and expects (local checkout)

Request built by `CartesiaTTSService._build_msg` (`tts.py` L509-548). Captured from the local code with the recipe in section 4.1:

```json
{"transcript": "Hello.", "continue": true, "context_id": "c1", "model_id": "gepard-1.0",
 "voice": {"mode": "id", "id": "<uuid>"},
 "output_format": {"container": "raw", "encoding": "pcm_s16le", "sample_rate": 22050},
 "add_timestamps": true, "use_normalized_timestamps": false, "max_buffer_delay_ms": 0, "language": "en"}
```

- Handshake headers: `X-API-Key`, `Cartesia-Version: 2026-03-01`, plus `extra_headers` (`tts.py` L582-589).
- One context id is reused for every sentence of a turn (`reuse_context_id_within_turn=True`, `tts_service.py` L190, L528-535).
- End of turn: the same message with `"transcript": ""` and `"continue": false` (`tts.py` L632-644; called from `tts_service.py` L738-744).
- Interruption: `{"context_id": ..., "cancel": true}` for each open context (`tts.py` L615-621; `tts_service.py` L1051-1054).
- Responses handled (`tts.py` L684-727): `chunk`, `timestamps`, `done`, `error`, `flush_done`. Anything else is reported as an error. Every message is indexed with `msg["context_id"]` before its type is read (L687).

### 2.2 WebSocket field-by-field table

"Server" means `gepard-vllm/server.py` at commit `c2c20b4`.

| Item | Pipecat behaviour | Self-hosted Gepard server | Result |
|---|---|---|---|
| Endpoint path | `url=` argument | `/tts/websocket` (L357) | Works |
| `X-API-Key` / `Cartesia-Version` headers | Always sent | Never read; no authentication at all | Works; anyone who reaches the port can use it |
| `transcript` | One sentence per message | Stripped and queued per context; each is a separate generation (L457-460, L390-399) | Works; prosody resets per sentence |
| `context_id` | One per turn | One worker and FIFO per context; several contexts can run at once (L381-413) | Works |
| `continue: true` | On every sentence | More text expected | Works |
| `transcript: ""`, `continue: false` | Sent at end of turn | Queues an end marker; `done` is sent after all queued sentences finish (L394-396, L461-463) | Works; exactly one `done` per turn, as Pipecat expects |
| `cancel: true` | Sent on interruption | Cancels that context's task and frees its GPU slot; sends nothing back (L415-435) | Works. Pipecat does not wait for an acknowledgement |
| `model_id` | From settings (default `sonic-3.6`) | Not read on WebSocket; the served model comes from `TTS_MODEL_PATH` (`config.py` L79) | Ignored. Setting `gepard-1.0` is cosmetic for self-hosting |
| `voice` `{"mode":"id","id":...}` | From settings | `None` or `"default"` → built-in voice; otherwise must be a UUID present in Postgres (L280-289, L348-354; `voices_store.py` L29-35) | Works. Names are not accepted |
| Voice change mid-session | Pipecat flushes the context and sends the new id (`tts.py` L646-682) | Voice is resolved **once per connection**, from the first message (L375-379, L437-455) | **Does not work.** The new voice is silently ignored until the socket reconnects |
| `output_format.encoding` | Constructor arg, default `pcm_s16le` | Only `pcm_s16le`; anything else → error message and socket close (L445-450) | Works with the default. `pcm_mulaw` is rejected |
| `output_format.sample_rate` | Service `sample_rate`, else the pipeline's output rate (default 24000; `pipeline/worker.py` L196, `tts_service.py` L604) | Any integer; each chunk is resampled separately from 22050 with `resample_poly` (L292-297, L451-454) | Works. Fixed for the life of the connection |
| `output_format.container` | `raw` | Not read on WebSocket | Ignored |
| `add_timestamps`, `use_normalized_timestamps` | `true`, `false` | Not read; no `timestamps` message exists | **Not supported** (see 2.4) |
| `max_buffer_delay_ms` | `0` in sentence mode (`tts.py` L396-398) | Not read; the server never buffers | Ignored, harmless |
| `language` | `"en"` by default | Not read on WebSocket | Ignored. The model infers language from text and voice |
| `generation_config` (speed, volume, emotion), `pronunciation_dict_id` | Sent only if set | Not read | Ignored. No speed or emotion control |
| Cartesia tags (`<spell>`, `<break>`, `<emotion>`) | Helper methods exist (`tts.py` L421-445) | Not parsed; passed to the model as text | **Do not use.** Likely read aloud or garbled (untested) |
| Response `chunk` | Decoded as PCM16 at the service sample rate (L706-713) | `{"type":"chunk","context_id","data"}` base64 PCM16 (L398-399) | Works |
| Response `done` | Ends the context (L690-693) | Sent once after the end-of-turn marker (L395) | Works |
| Response `timestamps` | Drives per-word text frames (L694-705) | Never sent | Missing (see 2.4) |
| Response `flush_done` | Ignored (L719-725) | Never sent | No effect |
| Response `error` with `context_id` | Stops the context and pushes a non-fatal error (L714-718) | Sent when a generation raises (L402-403) | Works |
| Response `error` **without** `context_id` | `msg["context_id"]` raises `KeyError` (L687) | Sent for an unknown voice or unsupported encoding, then the server closes the socket (L440-450); also when the engine is not ready (L370-373) | **Rough edge.** Pipecat logs `error receiving messages: 'context_id'` and reconnects; the real cause never reaches the application (see 2.5) |
| Idle timeout | Reconnects when the socket closes (L729-735) | No application-level idle timeout in `server.py` | Not an issue in code; long-idle behaviour untested |
| Per-message length | No limit in Pipecat | `TTS_MAX_TOKENS=1000` frames ≈ 46.5 s of audio per sentence (`config.py` L90) | Long sentences are cut at ~46 s |

Upstream Pipecat 1.19.0 adds `accent` and `normalization` request fields and an optional `end` list in timestamps. The Gepard server would ignore the new fields, so the table also holds for 1.19.0 (upstream `tts.py` at commit `7d96b51`).

### 2.3 `CartesiaHttpTTSService` against `POST /tts/bytes`

| Item | Pipecat (`tts.py` L945-1016) | Self-hosted Gepard server (`server.py` L91-99, L188-236) | Result |
|---|---|---|---|
| URL | `{base_url}/tts/bytes` | `/tts/bytes` | Works |
| Body fields | `model_id`, `transcript`, `voice`, `output_format`, `language`; optional `generation_config`, `pronunciation_dict_id` | Reads `transcript`, `voice`, `output_format`; `model_id` and `language` accepted and ignored; unknown fields ignored | Works |
| Encoding / container | `pcm_s16le`, `raw` by default | `pcm_s16le` or `pcm_f32le`; `raw` or `wav`; else HTTP 400 | Works with defaults |
| Sample rate | Service rate | Whole clip resampled once | Works; cleaner than per-chunk resampling |
| Streaming | Reads the whole body, then emits audio | Generates the whole sentence, then responds | **Not streamed.** First audio waits for the full sentence |
| Unknown voice | Any non-200 becomes an `ErrorFrame` with the body text | HTTP 404 with a clear message | Works; the error is readable |
| Text frames | Base class default `push_text_frames=True`; a `TTSTextFrame` follows each sentence's audio | Not applicable | **Does not depend on timestamps** |
| Interruption | No cancel request is sent | The request runs to completion | Wasted GPU time per interrupted sentence |

### 2.4 What happens when timestamps never arrive

Code path:

- `CartesiaTTSService` hard-codes `push_text_frames=False` (`tts.py` L364), so it relies on word timestamps to produce the `TTSTextFrame`s that the assistant aggregator writes into the LLM context.
- When no timestamps arrive, the fallback is `_apply_force_complete` (`tts_service.py` L1695-1711; `aggregated_frame_sequencer.py` L619-683). It runs when the context's `TTSStoppedFrame` is processed, which for Cartesia means when `done` arrives (`tts.py` L690-693; `tts_service.py` L1757-1759). It emits one `TTSTextFrame` per unspoken sentence.
- `done` arrives once per turn, so the text for **all** sentences of the turn is released together, after all of that turn's audio. The frames carry `pts=0`, so the output transport queues them behind the audio instead of on its timed queue (`transports/base_output.py` L398-401, L657-663).
- On interruption, the pending sentences are discarded before any text is emitted (`tts_service.py` L1044).

Mock results (stock service, 2-sentence turn, server sends no timestamps):

| Scenario | Frames out of the TTS service | Meaning |
|---|---|---|
| Turn completes | all audio → `TTSTextFrame("Hello there.")` → `TTSTextFrame("How are you today?")` → `TTSStoppedFrame` → `LLMFullResponseEndFrame` | The context is correct, but only at the end of the turn |
| Interrupted mid-turn | some audio → `InterruptionFrame`; **no `TTSTextFrame` at all**; `cancel` reaches the server | The LLM context has no record of what the bot said in that turn, even the part the user heard |

Constructor options tried:

| Option | Result | Evidence |
|---|---|---|
| `push_text_frames=True` | `TypeError: … got multiple values for keyword argument 'push_text_frames'` | Run against the local checkout; `tts.py` L361-370 |
| `reuse_context_id_within_turn=False` | Broken: no end-of-turn message is ever sent, each sentence waits for the 3 s context timeout, `LLMFullResponseEndFrame` comes out before the second sentence, server contexts are never closed | Mock run |
| `text_aggregation_mode=TextAggregationMode.TOKEN` | Not viable; each token would be a separate generation | `gepard-vllm/server.py` L390-399 |

Working alternatives:

| Approach | Text committed to context | Cost |
|---|---|---|
| Stock `CartesiaTTSService` | Whole turn, after its audio; nothing if interrupted | Bot "forgets" interrupted turns |
| `CartesiaHttpTTSService` | Each sentence, right after that sentence's audio (mock: audio → text → audio → text; when interrupted during sentence 2, only sentence 1 was committed) | No streaming within a sentence; no server-side cancel |
| Subclass that sets `self._push_text_frames = True` after `super().__init__()` | Each sentence as soon as it is sent, **before** its audio (mock: both sentences committed although only 0.2 s of audio had been produced before the interruption) | Context can contain sentences the user never heard; uses a private attribute; untested against a real server |

Interruption handling itself is not degraded: audio stops client-side, `cancel` is sent, and the server frees the slot. What degrades is the **accuracy of the conversation record** after an interruption. Word-level captions and any client feature driven by per-word progress frames are also unavailable.

Upstream 1.19.0 still hard-codes `push_text_frames=False` for `CartesiaTTSService` (upstream `tts.py` L422) and still has the force-complete fallback.

### 2.5 Error handling in practice

- **Unknown voice id on WebSocket** (mock): the application sees only `TTS context … completed with no audio` after the 3 s context timeout, while the log shows a reconnect caused by `'context_id'`. The sentence text is still written to the context although nothing was spoken. After 3 silent contexts in a row the service is reported as permanently failed (`tts_service.py` L169, L1786-1840). Validate the voice id with `GET /voices/{id}` at start-up.
- **Unknown voice id on HTTP** (mock): `Cartesia API error (status 404): {"detail": "Voice 'bad' not found"}`. Clear.
- **Generation failure mid-context**: the server's error carries `context_id`, so Pipecat handles it normally (`server.py` L402-403; `tts.py` L714-718).

### 2.6 Sample rate and telephony

- Native rate is 22,050 Hz. The server resamples each streamed chunk independently, with no filter state carried between chunks (`server.py` L292-297). Chunk joins (every ~4 s, plus one at ~0.47 s) could click; untested.
- Pipecat's output transport has its own stateful stream resampler (`transports/base_output.py` L447-453, L610-618). Setting `sample_rate=22050` on the service, as the vendor suggests, and letting Pipecat convert to the transport rate avoids the per-chunk resampling.
- 8 kHz mu-law: not available from the self-hosted server. It is not needed: Pipecat's telephony serializers convert PCM to mu-law themselves (`serializers/twilio.py` L16, L193). Request PCM from Gepard and let the serializer encode.

---

## 3. What changed since mid-November 2026

| Area | State on 2026-11-17 (old notes) | State on 2026-12-25 | Source |
|---|---|---|---|
| Hosted price | $5 per 1M characters on the pricing page (the `/tts` page already said "$15") | $15 per 1M characters; $5 buys 333,333 characters. Docs changelog v0.5.0: applies to new top-ups; existing credits keep their value. Changelog entries are undated | [pricing](https://www.nineninesix.ai/pricing); [docs changelog](https://docs.nineninesix.ai/changelog.md) |
| Hosted engine | Assumed to be the open model | v0.5.0: "`gepard-1.0` now runs on a new engine … Library voices keep their ids but sound different". AsyncAPI: "The model is natively 48 kHz" | [docs changelog](https://docs.nineninesix.ai/changelog.md); [AsyncAPI](https://docs.nineninesix.ai/api-reference/asyncapi.yaml) |
| Hosted limits | ~46.5 s predicted duration per request | 2,000 characters per request or WebSocket message | [docs changelog](https://docs.nineninesix.ai/changelog.md) |
| Hosted formats | 8000 / 16000 / 22050 Hz | Adds 24000, 44100, 48000 Hz; `pcm_s16le`, `pcm_mulaw`, `pcm_alaw` | [AsyncAPI](https://docs.nineninesix.ai/api-reference/asyncapi.yaml) |
| Hosted cancel | Silent | Optional `?cancel_ack=true` returns `done` with `cancelled: true` | [AsyncAPI](https://docs.nineninesix.ai/api-reference/asyncapi.yaml) |
| Hosted voices | 4 languages | v0.5.1: 45 voices, 14 language tags (adds Southeast Asian languages and Singapore English). No Indic languages | [voices doc](https://docs.nineninesix.ai/api-reference/voices.md) |
| Hosted model ids | `gepard-1.0` | Still only `gepard-1.0`; no hosted 1.1 | [AsyncAPI](https://docs.nineninesix.ai/api-reference/asyncapi.yaml) |
| Open weights | 1.0 and 1.1 | No new release. Both repos last modified 2026-09-10. No `gepard-1.2` or multilingual repo under `nineninesix` | HF org listing, 2026-12-25 |
| Serving code | `gepard-vllm` | No commits since 2026-07-06; Docker `latest` unchanged since 2026-07-06; zero issues listed | git log; [Docker Hub tags](https://hub.docker.com/r/ylankgz/gepard-vllm/tags); [issues page](https://github.com/nineninesix-ai/gepard-vllm/issues) |
| Other repos | — | `gepard-inference` last commit 2026-08-30; `gepard-train` 2026-07-12 | git logs |
| HF popularity | 1.0: 134 likes, 8,319 downloads; 1.1: 4 likes, 445 downloads | 1.0: 134 likes, 106,665 downloads; 1.1: 4 likes, 603 downloads | HF org listing, 2026-12-25 |
| Vendor blog | Latest post 2026-10-16 | No post since 2026-10-16. Older posts still quote $5 | [blog index](https://www.nineninesix.ai/blog) |
| Vendor focus | TTS | Site tagline is now "Full-duplex voice agent and real-time text-to-speech"; "Tyger" (open turn-detection model, 14M parameters, announced 2026-10-16) is listed on the pricing page as early access | [pricing](https://www.nineninesix.ai/pricing); [blog index](https://www.nineninesix.ai/blog) |
| Pipecat upstream | 1.16.0 (2026-11-11) | 1.19.0 (2026-12-17). No Gepard or nineninesix service. Cartesia changes are additive (see below) | upstream `CHANGELOG.md` |
| Official plugins | None | None found for Pipecat or LiveKit | upstream service directory listing; web search 2026-12-25 |
| Independent evaluation | None found | None found (section 4.7) | web searches 2026-12-25 |

Upstream Pipecat changes to the Cartesia TTS services between 1.11.0 and 1.19.0 that matter here:

- New optional settings `accent` and `normalization`, and expression controls mapped into `generation_config`. All are extra request fields the Gepard server ignores (upstream `tts.py` `_build_msg`; changelog 1.16.0 and 1.15.0 entries).
- Regional language codes such as `es-MX` and `pt-BR` are now passed through instead of being reduced to the base code. Irrelevant to the self-hosted server, which ignores `language`.
- Since 1.18.0, passing a setting straight to the constructor, such as `CartesiaTTSService(voice="x")`, logs a warning and is ignored. The deprecated `voice_id=` still works. The `settings=` form in the report's snippet remains correct (upstream changelog, PR #7101).
- Default model is still `sonic-3.6`; API version constant still `2026-03-01`.

Why the hosted-engine change matters: a team that prototypes against `api.nineninesix.ai` and later self-hosts the open weights will get different voices, different languages, a different native sample rate and different length limits. The vendor's latency and Coval numbers from August predate the engine change; whether they still describe the hosted service is unknown.

---

## 4. New findings

### 4.1 Verified integration recipe

Status of each part: server launch is assembled from the vendor's files and **not run**; the Pipecat constructors were instantiated in the local checkout and exercised against the protocol mock.

**Database** (`gepard-vllm/README.md` L70-78):

```sql
create table voices (
  id uuid primary key default gen_random_uuid(),
  name text not null, language text,
  created_at timestamptz not null default now(),
  prefix bytea not null
);
```

**Server**, 24 GB card, bound to localhost so a gateway can front it (values from `bench/BENCHMARKING.md` §7; env names from `config.py`):

```bash
docker run --rm --gpus all --init -p 127.0.0.1:8000:8000 \
  -e DATABASE_URL='postgresql://USER:PASS@HOST:5432/postgres?sslmode=require' \
  -e HF_TOKEN='hf_xxx' \
  -e TTS_MODEL_PATH='nineninesix/gepard-1.1' \
  -e TTS_MAX_NUM_SEQS=64 \
  -e TTS_GPU_MEMORY_UTILIZATION=0.82 \
  -e TTS_CODEC_MAX_DECODE_BATCH=16 \
  -v hf-cache:/root/.cache/huggingface \
  ylankgz/gepard-vllm:2.1.0
```

- Ready when the log prints `GEPARD pipeline ready!`; `/health` returns 200 only then (`server.py` L173-185).
- Whether the published `2.1.0` image contains the `vllm==0.23.0` pin, and whether `TTS_MODEL_PATH=nineninesix/gepard-1.1` loads, are untested. Building from the repo at `c2c20b4` guarantees the pin.
- Create a voice with `POST /voices/clone` (WAV only, 3-10 s recommended) and keep the returned UUID, or use the built-in voice by leaving the voice unset.

**Pipecat, streaming** (valid for the local checkout and for upstream 1.19.0):

```python
from pipecat.services.cartesia.tts import CartesiaTTSService

tts = CartesiaTTSService(
    api_key="unused",                         # required argument; the server ignores it
    url="ws://GEPARD_HOST:8000/tts/websocket",
    sample_rate=22050,                        # native rate; Pipecat resamples for the transport
    settings=CartesiaTTSService.Settings(
        voice="<voice-uuid>",                 # or omit for the built-in voice
        model="gepard-1.0",                   # ignored by the self-hosted server
    ),
)
```

- Leave `encoding`, `container` and `text_aggregation_mode` at their defaults.
- If a gateway adds authentication, pass its header through `extra_headers={...}`.
- Do not change the voice at runtime; reconnect instead.

**Pipecat, sentence-accurate context** (no streaming inside a sentence):

```python
from pipecat.services.cartesia.tts import CartesiaHttpTTSService

tts = CartesiaHttpTTSService(
    api_key="unused",
    base_url="http://GEPARD_HOST:8000",
    sample_rate=22050,
    settings=CartesiaHttpTTSService.Settings(voice="<voice-uuid>", model="gepard-1.0"),
)
```

**Hosted API instead of self-hosting** (not tested; no key):

- `url="wss://api.nineninesix.ai/tts/websocket"`, real key in `api_key`, `model="gepard-1.0"` (an unknown model id closes the socket), and a voice id is mandatory.
- The AsyncAPI spec documents WebSocket auth as the `?api_key=` query parameter; the general auth page says `Authorization: Bearer` or `X-API-Key` headers work. Pipecat sends `X-API-Key`. Whether the WebSocket handshake accepts the header is unverified; appending `?api_key=…` to `url` is the documented fallback.
- The same no-timestamps behaviour applies.

### 4.2 Hardware: the 80 GB and Hopper/Blackwell statements against the RTX 4090 claim

- **What "~80 GB" is.** `TTS_GPU_MEMORY_UTILIZATION` defaults to 0.82 and is passed to vLLM as `gpu_memory_utilization`. vLLM pre-allocates that fraction of whatever card it runs on. 0.82 × 96 GB ≈ 79 GB, which is the README's figure. On a 24 GB card the same default reserves about 19.7 GB (`config.py` L139-158; `server.py` L133-141; README L37-39).
- **What the model needs.** Vendor figures: weights ≈ 1.3 GB (bf16), codec ≈ 2 GB, CUDA-graph pools ≈ 1.5 GB, so under 5 GB fixed. The rest is KV cache and codec headroom. Streams are short (~35 prompt + ~250 generated tokens), so "the practical limit is usually compute, not KV" (`bench/BENCHMARKING.md` §6).
- **Memory controls.**

| Variable | Default | Effect |
|---|---|---|
| `TTS_GPU_MEMORY_UTILIZATION` | 0.82 | Fraction of VRAM given to vLLM (weights + KV cache). The remainder is the codec's headroom |
| `TTS_MAX_NUM_SEQS` | 256 | Concurrent stream ceiling; sizes per-slot buffers |
| `TTS_CODEC_MAX_DECODE_BATCH` | 32 | Caps the codec's decode batch. A 32-batch decode peaks at ~1.5-2 GB; uncapped at 256 streams it spiked ~14 GiB and ran out of memory on the 94 GiB card |
| `TTS_CUDAGRAPH_MODE` | `FULL` | `NONE` is the slower fallback "if a card/driver misbehaves" |

  Source: `config.py` L123-159; `bench/BENCHMARKING.md` §5.

- **Vendor starting points** ("to validate … not guarantees", `bench/BENCHMARKING.md` §7):

| GPU | Streams | Utilization | Codec batch | Vendor note |
|---|---|---|---|---|
| RTX PRO 6000 / A100-80 (≥48 GB) | 256 | 0.82 | 32 | "the shipped config (measured)" |
| RTX 5090 (32 GB) | 128-192 | 0.84 | 16-24 | VRAM is the limit |
| RTX 4090 / 3090 (24 GB) | 64-128 | 0.82 | 16 | "less compute → higher RTF, earlier knee. Start at 64" |
| 16 GB (4080 / A4000) | 32-64 | 0.80 | 8 | "tight" |

- **The Hopper/Blackwell + CUDA 13 line.** It describes the shipped build, not a model limit:
  - The Dockerfile uses a CUDA 13.0.1 base and cu13 wheels and says it "targets Hopper / Blackwell (sm_120)" (`Dockerfile` L1-9). The README wording is muddled: it attaches `sm_120` to both Hopper and Blackwell (README L35-36).
  - The same repo's tuning guide plans for Ada and Ampere cards and says "On non-Blackwell cards FULL auto-relaxes to FULL_AND_PIECEWISE for FlashAttention — that's expected and fine" (`bench/BENCHMARKING.md` §7).
  - `gepard-inference` installs CUDA 12.8 (`cu128`) wheels even on a CUDA 13 driver, so the model itself does not need CUDA 13 (`gepard-inference/docs/AWS_nanocodec_deps.md` §1).
  - `setup.sh` exits if it detects CUDA below 13 (`setup.sh` L20-27). A host with an older toolkit must use the Docker image or edit the script.
- **Smallest documented GPU.**
  - With published measurements: only the 96 GB RTX PRO 6000.
  - Claimed working by the vendor without numbers: RTX 4090 (hosted production, [Coval post](https://www.nineninesix.ai/blog/gepard-coval-tts-leaderboard)) and RTX 5090 ("~25× real time", [model card](https://huggingface.co/nineninesix/gepard-1.0)).
  - Smallest tier the vendor lists: 16 GB, as a starting point only.
- **Community reports on 24 GB / 48 GB cards.** None found. The `gepard-vllm` issue list shows zero issues; one closed Hugging Face discussion exists but its content could not be loaded; web search returned only a GPU-rental calculator page that estimates 1.2 GB for the weights and is not a test ([Spheron page](https://www.spheron.network/tools/gpu-recommender/nineninesix/gepard-1.0)).
- **Benchmark harness gap.** `bench/bench_e2e_concurrency.py` targets `http://localhost:8000/v1/audio/speech` with `"stream_format": "sse"` (L51, L126). The public `server.py` has no such route. The file `BENCH_RESULTS_RTX6000.md` that the guide cites is not in the repository. The vendor's concurrency numbers therefore cannot be reproduced with the published code as it stands; a WebSocket load driver has to be written.

### 4.3 Security posture of the reference server and hardening steps

Verified in `gepard-vllm` at `c2c20b4`:

| Finding | Evidence |
|---|---|
| No authentication on any route, including clone and delete of voices | `server.py` L188, L357, L486, L521-543; README L370-375 |
| Listens on all interfaces, plain HTTP/WS, no TLS | `server.py` L582 |
| CORS allows any origin with credentials | `server.py` L76-82 |
| WebSocket handshake has no origin check | `server.py` L357-360 |
| `/debug/arm_profile` is always mounted and takes a caller-supplied `output` path, so an unauthenticated caller can make the GPU worker write a trace file to a path of their choosing and slow inference by arming the profiler | `server.py` L546-560; `engine/engine.py` L229 |
| `POST /voices/clone` reads the whole upload with no size limit | `server.py` L497; README L382-383 |
| No per-request text length limit, no rate or concurrency limit per client; one client can occupy all slots | `server.py` L457-463; `config.py` L129 |
| `VLLM_ALLOW_INSECURE_SERIALIZATION=1` is forced (callables are serialized between the API process and the engine process) | `server.py` L9-11 |
| Container runs as root; model and codec are downloaded at start-up by repo name with no pinned revision | `Dockerfile` L55-61; `config.py` L79-80 |
| Dependencies: main packages pinned by version; no lockfile or hashes; installer piped from the network | `Dockerfile` L33-41; `setup.sh` L33, L47-75 |
| Database: connects as the table owner, which bypasses row-level security | `voices_store.py` L53-55; README L84-86 |
| Vendor's own label: "configured to run behind an API gateway for testing" | README L365-368 |

Hardening steps, in order of importance:

1. Never publish port 8000. Bind to localhost or a private network and put a gateway or service mesh in front that enforces authentication (API key or mTLS) and TLS.
2. At the gateway, expose only `/tts/websocket` (and `/tts/bytes` if used) to the bot processes. Keep `/voices*` on a separate admin path. Block `/debug/*` entirely, or delete the route in a fork.
3. Enforce a body-size cap on `/voices/clone`, a message-size and text-length cap on TTS requests, and a per-client connection limit.
4. Restrict or remove CORS; browsers should never call this server directly.
5. Give the server a dedicated Postgres role limited to the `voices` table instead of the owner role.
6. Build the image from the pinned commit, pin the base image by digest, pre-download the model and codec at a fixed revision into the image or a read-only volume, and run with no outbound network.
7. Run as a non-root user and keep `--init` so the engine subprocess is reaped (the compose file explains that an orphaned engine keeps the VRAM, `docker-compose.yml` L31-34).
8. Use `/health` as the readiness probe and allow up to 10 minutes on first start (`Dockerfile` L52-53).
9. Add consent and audit logging around voice cloning; the model card asks users not to clone a voice without consent.

### 4.4 Other integration facts read from the code

- **Sentences in a turn are generated one after another**, not in parallel: one worker per context drains a FIFO (`server.py` L390-399). A slow first sentence delays the second.
- **Short-text handling is built in.** Texts under 13 tokens are repeated in the prompt to stabilise generation (`config.py` L55-68). One- and two-word replies ("Yes.", "Sure.") are the known weak case; test them.
- **Sampling is fixed server-side** (`TTS_TEMPERATURE=0.3`); there is no per-request control (`config.py` L88-91).
- **Prefix caching is disabled on purpose**, because the voice is injected as embeddings (`engine/engine.py` L88-99).
- **Start-up**: about 60 s cold and 25 s warm after the model is downloaded (README L109-111). Plan warm replicas.
- **Stopping**: the GPU memory is held by a child process that can outlive the server (README L115-124).
- **Voice store**: an in-process LRU cache means Postgres is read once per voice per replica (`voices_store.py` L85-109). Deleting a voice on one replica does not evict it from another replica's cache.
- **No text normalisation layer** exists in the server; digits, dates and abbreviations go to the model as written. The vendor's benchmark has none of these (row 14).

### 4.5 Licences, as read

- **Weights**: Apache-2.0 for both `gepard-1.0` and `gepard-1.1`; each repo contains a `LICENSE` file ([1.0 files](https://huggingface.co/nineninesix/gepard-1.0/tree/main), [1.1 files](https://huggingface.co/nineninesix/gepard-1.1/tree/main)).
- **NanoCodec**: "NVIDIA Open Model License Agreement", version release date June 14, 2024. The codec's model card says it "is ready for commercial/non-commercial use". Terms read in the PDF:
  - "Models are commercially useable"; "You are free to create and distribute Derivative Models"; NVIDIA "does not claim ownership to any outputs".
  - Grant is "perpetual, worldwide, non-exclusive, no-charge, royalty-free", but revocable if the licensee files copyright or patent litigation over the model (§2.1-2.2).
  - NVIDIA "may update this Agreement to comply with legal and regulatory requirements at any time", and the licensee must comply or stop using the model (§2.1).
  - Redistribution requires passing on the agreement and a "Notice" file reading "Licensed by NVIDIA Corporation under the NVIDIA Open Model License" (§3.1).
  - Use in violation of law is prohibited, with illegal surveillance and biometric processing without consent named (§2.3). The licensee indemnifies NVIDIA for third-party claims arising from use (§7). Delaware law, Santa Clara courts (§9). Export-control compliance (§10).
  - This version contains no clause about bypassing safety guardrails.
  - Source: [NVIDIA licence PDF](https://developer.download.nvidia.com/licenses/nvidia-open-model-license-agreement-june-2024.pdf); [NanoCodec card](https://huggingface.co/nvidia/nemo-nano-codec-22khz-1.89kbps-21.5fps).
- **Practical reading** (mine, not legal advice): serving speech from a self-hosted Gepard is permitted commercially. Two points for counsel: the unilateral-update clause, and the indemnity. An image that bundles the codec weights is a redistribution and needs the notice file.
- **Serving code**: no licence file in `gepard-vllm` (row 6).

### 4.6 Performance and quality figures, with their status

| Figure | Value | Who measured | Source |
|---|---|---|---|
| Single-stream first audio | 46-47 ms | Vendor, 96 GB card, SSE endpoint | [vLLM blog](https://www.nineninesix.ai/blog/why-gepard-runs-on-vllm); `bench/BENCHMARKING.md` §4 |
| Single-stream RTF | 0.067-0.068 (~15× real time) | Vendor | same |
| Other speed claims | "~25× real time on a single RTX 5090" (model card); "~20x" (launch post on X) | Vendor; mutually inconsistent | [model card](https://huggingface.co/nineninesix/gepard-1.0); [X post](https://x.com/defoemark/status/2074568033092161852) |
| 128 streams | TTFB p50 342 ms, p99 611 ms; RTF p50 0.62; 187× aggregate | Vendor | `bench/BENCHMARKING.md` §4 |
| 256 streams | TTFB p50 716 ms; RTF p50 1.18; 211× aggregate (blog says 204×) | Vendor | same; [vLLM blog](https://www.nineninesix.ai/blog/why-gepard-runs-on-vllm) |
| Hosted WebSocket first byte | 49-50 ms median, n=10 per bucket, 2026-08-18 | Vendor; predates the hosted engine change | [latency post](https://www.nineninesix.ai/blog/tts-latency-benchmark-websocket-2026) |
| Coval harness | 68.7 / 85.8 / 104.8 ms (p50 / p90 / worst), 5.23% WER, 30 samples | Vendor-run on Coval's open harness | [Coval post](https://www.nineninesix.ai/blog/gepard-coval-tts-leaderboard) |
| Seed-TTS-eval (1.0) | WER 0.036, SIM 0.585, UTMOS 2.64, NISQA 4.25 | Vendor | [model card](https://huggingface.co/nineninesix/gepard-1.0) |
| 1.0 → 1.1 | Unusable 88 → 12 of 63,000; end-to-end WER 0.0813 → 0.0773; similarity unchanged; only 28 of 296 tensors differ | Vendor, 2026-09-02 | [gepard-1.1 card](https://huggingface.co/nineninesix/gepard-1.1) |
| Per-language WER, 1.1 | en-US 0.0675 (0.87× human anchor), es-MX 0.0760 (1.24×), nl-NL 0.0626 (1.63×), pt-BR 0.1510 (2.05×) | Vendor | same |
| 1.0 vs 1.1 latency | "unverified until a controlled A/B is run" | Vendor's own caveat | same |

### 4.7 Independent evaluation and adoption

- No non-vendor benchmark, arena ranking or production write-up of Gepard was found on 2026-12-25. Searches for Gepard on TTS Arena, Artificial Analysis and "tts-bench" returned no Gepard entry; every substantive result was a vendor page ([Artificial Analysis leaderboard](https://artificialanalysis.ai/text-to-speech/leaderboard), [HF TTS Arena blog](https://huggingface.co/blog/arena-tts)). Absence from the search results is not proof of absence from the live leaderboards, which could not be read in full.
- No third-party report of running Gepard through Pipecat or LiveKit was found.
- The download count for `gepard-1.0` (106,665 on the Hugging Face listing) shows interest but says nothing about quality or production use.

### 4.8 Recommendation for the report section

- Keep the title's claim only in the narrow sense: Gepard connects through `CartesiaTTSService` with no new code, and audio, end-of-turn and barge-in cancel work by code reading and mock test. Add that conversation-record accuracy after interruptions needs either the HTTP service or a ~5-line subclass, and state the trade-off.
- Replace "$5 per 1M characters" with "$15 per 1M characters (December 2026)". The report's self-host-versus-API break-even used the old price and should be recomputed by whoever owns the economics section.
- Replace "unpinned vLLM" with "vLLM pinned to 0.23.0; no lockfile".
- Replace "no figure for 24 GB or 48 GB cards" with the vendor's unmeasured starting points, and add that 256 streams is slower than real time per stream.
- Say plainly that the hosted `gepard-1.0` is no longer the same engine as the open weights.
- Prefer Gepard 1.1 for self-hosting only after confirming it loads in `gepard-vllm`; the server default is still `nineninesix/gepard-1.0` (`config.py` L79).

---

## 5. Remaining gaps and tests that need a GPU

### Hands-on tests

| # | Test | Why it is open |
|---|---|---|
| 1 | Start `gepard-vllm` on the target card (24 GB and 48 GB) with the §7 settings; confirm it reaches `GEPARD pipeline ready!` | Vendor gives starting points only; no public report on Ada/Ampere cards with the CUDA 13 image |
| 2 | Write a WebSocket load driver; measure TTFB and RTF p50/p90/p99 at 1, 8, 16, 32, 64, 96 streams; find where RTF p50 passes ~0.7 | The published bench script targets a route the server does not have |
| 3 | Confirm that `ylankgz/gepard-vllm:2.1.0` contains vLLM 0.23.0, or build from `c2c20b4` | Image and pin commit share a date; contents not inspected |
| 4 | Serve `nineninesix/gepard-1.1` through `TTS_MODEL_PATH`; compare failures and latency with 1.0 on domain text | Not documented; vendor calls the latency comparison unverified |
| 5 | Run the stock `CartesiaTTSService` against the real server end to end with a transport; confirm the mock findings (text only after `done`; nothing on interruption) and check the assistant context after a barge-in | Mock reproduces the protocol, not timing |
| 6 | Compare the three context strategies (stock, HTTP, subclass) on real calls; measure added first-audio delay of the HTTP path per sentence length | Decides which variant to ship |
| 7 | Measure time from `cancel` to slot release under load, and whether queued audio stops promptly at the client with 4 s chunks | "Barge-in responsiveness is a separate question" per the vendor |
| 8 | Listen for clicks at chunk joins when the server resamples (request 8000, 16000, 24000) against Pipecat-side resampling from 22050 | Per-chunk resampling has no carried filter state |
| 9 | Telephony path: 22050 → Pipecat resampler → Twilio/Exotel serializer at 8 kHz mu-law; judge intelligibility on a real call | No self-hosted mu-law output |
| 10 | Short replies (1-2 words), numbers, dates, currency, abbreviations, mixed-language text, and sentences over ~40 s | Known weak or untested areas |
| 11 | Send text containing Cartesia tags and `<`/`>` characters; confirm what is spoken | Tags are not parsed by the server |
| 12 | Unknown-voice and engine-not-ready behaviour against the real server; confirm the reconnect loop and add a start-up voice check | Seen in mock only |
| 13 | Long-session soak (hours, many reconnects): VRAM growth, slot leaks, engine crashes, recovery time | No public reports |
| 14 | Two replicas sharing one Postgres: voice creation, deletion and cache staleness | Cache eviction is per process |
| 15 | Whether `HF_TOKEN` is needed at all with the ungated repos | README and HF metadata disagree |
| 16 | Hosted API only: does the WebSocket handshake accept Pipecat's `X-API-Key` header, or is `?api_key=` required | Docs describe both; not tested |

### Facts that could not be verified

- The date on which the hosted price and engine changed. The docs changelog has no dates; the last archived pricing snapshot found is from 2026-08-12.
- Why the arXiv identifier is `2609.04222` when the page shows a 4 July 2026 submission.
- The licence of the `gepard-vllm` code.
- Any community experience on 24 GB or 48 GB cards. The single closed Hugging Face discussion and Reddit threads could not be read from this environment.
- Whether Gepard appears on the live TTS Arena or Artificial Analysis boards; the pages were not readable in full.
- Whether the vendor's hosted production still runs on one RTX 4090 after the engine change.
- Star and fork counts for the GitHub repositories (API access was refused).
- Emotion, speed and pronunciation controls: none exist in the self-hosted server code; nothing in the model cards documents text-level control tags.

### Notes for whoever merges this

- Community Hindi and Telugu Gepard fine-tunes are out of scope here (covered by the Indic reviewer). One relevant fact for them: `TTS_MODEL_PATH` accepts any Hugging Face repo id or local path, and the codec must match the one used in training (`config.py` L75-80).
- The mock scripts used for section 2 are throwaway files in the session scratchpad and are not part of the deliverable; the scenarios are described fully above so they can be rebuilt.
