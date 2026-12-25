# Section 5 — Deploying and serving the models of a self-hosted cascaded voice stack (as of 25 Dec 2026)

Scope: serving software, low-latency configuration, sizing evidence, GPU sharing, Kubernetes/autoscaling, where to run (with prices), networking and reliability for the reference stack in `/home/user/pipecat/reports/Cascaded voice agent production stacks.md` (lines 131-148). Model choice, Gepard integration and cost-per-minute modelling belong to other sections.

Conventions:
- **[V]** = vendor-measured or vendor-claimed. **[I]** = independent or third-party measurement. **[D]** = official documentation. **[2nd]** = secondary source repeating someone else's number (original not opened).
- Prices are USD per GPU-hour, on-demand, read 18-25 Dec 2026 unless stated; INR prices exclude 18% GST unless stated.
- "Requests at once" (LLM requests in flight) is not the same as "concurrent calls". A call only has an LLM request in flight for part of each turn. Sources are labelled with which one they measured.
- Web sources were read through search excerpts or page extracts, not always the full page. Where a table's GPU label or model name was missing from the extract, that is said.

---

## 1. Corrections to earlier deployment claims

### Takeaway
Most earlier deployment claims hold. Seven need changing: three stale versions, the vLLM production-stack KEDA details, two Gepard capacity statements that the vendor's own benchmark file contradicts, and the framing of two headline latency numbers that were single-user measurements.

### Cited Findings

| # | Earlier claim (where) | Status | Corrected / qualified value | Source |
|---|---|---|---|---|
| 1 | vLLM latest is 0.32.0, 18 Oct 2026 (old notes §5 table) | Outdated | **v0.35.0, published 8 Dec 2026**; v0.34.0 was 16 Nov 2026 | [vLLM releases](https://github.com/vllm-project/vllm/releases); [whatisthelatest.ai](https://whatisthelatest.ai/latest/vllm) |
| 2 | "No SGLang-specific source was retrieved" (old notes §5 gaps) | Filled | **SGLang v1.0.0 released 4 Dec 2026** (renames flags, e.g. `--tool-call-parser qwen25` → `qwen`). `gemma4` and `qwen` tool parsers exist | [SGLang v1.0.0](https://github.com/sgl-project/sglang/releases/tag/v1.0.0); [SGLang server arguments](https://docs.sglang.io/docs/advanced_features/server_arguments) |
| 3 | Triton 2.74.0 (2 Nov 2026) | Outdated | **2.76.0, 22 Dec 2026** (NGC 26.12) | [Triton release](https://github.com/triton-inference-server/server/releases/tag/v2.76.0) |
| 4 | KServe 0.21.0 (25 Sep 2026) | Still current | 0.21.0 is still "Latest"; 0.22.0-rc1 is a pre-release | [KServe releases](https://github.com/kserve/kserve/releases) |
| 5 | Ray 2.60.0, BentoML 1.4.40 | Not re-checked | No change verified this session | — |
| 6 | "vLLM Production Stack Helm chart (v0.1.11+) integrates KEDA" | Partly verified | KEDA support is confirmed; current chart is **`vllm-stack` 0.1.14**. The "0.1.11+" starting version was not found in anything read | [Chart.yaml](https://github.com/vllm-project/production-stack/blob/main/helm/Chart.yaml); [releases](https://github.com/vllm-project/production-stack/releases) |
| 7 | KEDA example: metric `vllm:num_requests_waiting`, threshold 5, polling 15 s, cooldown 360 s | Confirmed, with a caveat | These are the **tutorial/example values**. The chart README lists different KEDA defaults: `keda.enabled=false`, `pollingInterval` 30, `cooldownPeriod` 300. `minReplicaCount` supports 0 (scale to zero). A `fallback` block (e.g. 3 failures → 2 replicas) exists | [production-stack KEDA doc](https://docs.vllm.ai/projects/production-stack/en/latest/use_cases/autoscaling-keda.html); [helm README](https://github.com/vllm-project/production-stack/blob/main/helm/README.md); [values.yaml](https://github.com/vllm-project/production-stack/blob/main/helm/values.yaml) |
| 8 | "scale-down stabilization 300 s" attributed to the production-stack doc | Not verified there | In the chart, `advanced.horizontalPodAutoscalerConfig.behavior` is `{}` (empty). A 300 s scale-down stabilization window appears in the **AWS EKS** KEDA example, not in the production-stack pages read | [values.yaml](https://github.com/vllm-project/production-stack/blob/main/helm/values.yaml); [AWS EKS autoscaling doc](https://docs.aws.amazon.com/eks/latest/userguide/ml-inference-autoscaling-hpa-keda.html) |
| 9 | Riva/NIM: "production deployment is part of NVIDIA AI Enterprise" (source dated 2025) | Confirmed, price added | NVAIE licence is required to self-host Speech NIMs and for any production NIM use. **List price $4,500 per GPU per year, or about $1 per GPU-hour in cloud marketplaces**; $1,125 for education/Inception; 90-day free trial. Price is per GPU regardless of GPU size or number of NIMs | [Speech NIM prerequisites](https://docs.nvidia.com/nim/speech/latest/get-started/prerequisites.html); [NIM FAQ](https://docs.api.nvidia.com/nim/docs/product); [NVAIE pricing](https://docs.nvidia.com/ai-enterprise/planning-resource/licensing-guide/latest/pricing.html) |
| 10 | Gepard: "up to 256 streams on a 96 GB GPU; 64 to 128 recommended for live calls" with first audio "about 46 to 50 ms" (report line 110-111) | Needs qualifying | The vendor's own benchmark file shows 46-50 ms only at **1 stream**. At 128 streams TTFB is **342 ms p50 / 434 ms p90** (RTF 0.62). At 256 streams per-stream **RTF p50 is 1.18, i.e. slower than real time**, with TTFB 716 ms p50 / 1.8 s p90. 256 is a batch-throughput figure, not a live-call figure | [gepard-vllm BENCHMARKING.md](https://github.com/nineninesix-ai/gepard-vllm/blob/main/bench/BENCHMARKING.md) |
| 11 | Gepard: "no figure for 24 GB or 48 GB cards" | Partly filled | The benchmark file gives **unmeasured starting points**: RTX 5090 32 GB → `MAX_NUM_SEQS` 128-192; 24 GB (4090/3090) → 64-128; 16 GB → 32-64. Only the ≥48 GB row (RTX PRO 6000 / A100-80, 256) is marked measured. README says the server "needs ~80 GB VRAM at defaults" (`TTS_GPU_MEMORY_UTILIZATION=0.82`) | [BENCHMARKING.md](https://github.com/nineninesix-ai/gepard-vllm/blob/main/bench/BENCHMARKING.md); [gepard-vllm README](https://github.com/nineninesix-ai/gepard-vllm) |
| 12 | "Qwen3.8 27B reached a 101 ms median TTFT on a local RTX 5090" (report line 99) | Needs qualifying | An independent sweep with real voice-call prompts (8,700-10,500 tokens, 80-98% prefix-cached) measured Qwen3.8 27B W4A16 on an RTX 5090 at **348 ms p90 TTFT with one request**, and it met a 300 ms p90 budget at **zero** concurrent requests (6 at a 500 ms budget). The 101 ms figure is a median on a different prompt | [Softcery, 24 Nov 2026](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090) |
| 13 | "one vLLM test showed 2.1 s median TTFT at 50 concurrent requests on an H100" (report line 99) | Confirmed, context added | Winder's test: Qwen3.8-27B FP8, vLLM 0.30.0, 50 requests in flight: TTFT P50 2.096 s / P99 2.890 s. Tuned SGLang 0.5.20: 1.466 s / 2.420 s. Only 1, 10 and 50 were tested | [AI Infra Investor reproducing Winder](https://aiinfrainvestor.com/en/research/vllm-sglang-h100-inference-benchmark) [2nd] |
| 14 | Daily + NVIDIA build, "508 ms P50 on one RTX 5090" used as a production comparison column | Needs qualifying | Daily describes the RTX 5090 path as "single-user, local development and experimentation"; the multi-user path is Modal. The LLM was Nemotron 3 Nano at Q4 (24 GB resident), not Gemma/Qwen. Post dated 6 Jan 2026 | [Daily](https://www.daily.co/blog/building-voice-agents-with-nvidia-open-models) |
| 15 | NVIDIA blueprint "4x B200, 1 to 64 streams, 0.86 to 0.93 s" | Confirmed, context added | Layout is 1 B200 for ASR, 1 for Magpie TTS, **2 for the LLM** (Nemotron 3.5 Lightning 30B-A3B). The repo now calls it a "historical four-B200 benchmark" and says it is server-side, "not a measurement of browser playback latency" | [build.nvidia.com blueprint](https://build.nvidia.com/nvidia/nemotron-voice-agent); [blueprint repo](https://github.com/NVIDIA-AI-Blueprints/nemotron-voice-agent) |
| 16 | "Ollama serialises requests; TGI is archived" (report line 86) | Confirmed | TGI repo archived 21 Mar 2026, docs say maintenance mode and recommend vLLM/SGLang. Ollama at 32 concurrent requests on an L40S: 20 tok/s total and 200 s TTFT vs vLLM 554 tok/s and 3.0 s | [TGI releases page](https://github.com/huggingface/text-generation-inference/releases); [TGI docs](https://huggingface.co/docs/text-generation-inference/index); [SiliconStack](https://siliconstack.tech/article/vllm-vs-sglang-vs-ollama-vs-llamacpp) [2nd] |
| 17 | LiveKit `load_threshold` default 0.7 "(older doc page says 0.75)" | Confirmed 0.7 | Default `load_fnc` is CPU utilisation, default `load_threshold` 0.7; docs suggest 10+ minute grace period for voice | [LiveKit self-hosted deployments](https://docs.livekit.io/deploy/custom/deployments) |
| 18 | WebRTC.ventures EKS reference (g5/A10G, Llama 3.1 8B AWQ, ~200 ms TTFT, hostNetwork) | Confirmed, detail added | Instance type is `g5.xlarge`, one model per node, single AZ `us-east-1a`. **"The LLM takes 3-5 minutes to load weights on a fresh node"**. No concurrency was measured | [WebRTC.ventures](https://webrtc.ventures/2026/09/self-hosted-voice-ai-pipeline-eks-karpenter-livekit) |
| 19 | "No published Baseten voice reference architecture was retrieved" (old notes §5 gaps) | Filled | Baseten Voice Agent Stack launched 16 Nov 2026 with a Pipecat-based orchestrator co-located with the models (see §5) | [Baseten](https://www.baseten.co/blog/introducing-the-baseten-voice-agent-stack) |
| 20 | "No cold-start timings for model tiers" (old notes §5 gaps) | Filled | See the cold-start table in §6 | — |
| 21 | Nemotron ASR licence stated as "NVIDIA Open Model License" (report line 83) | Possible conflict, not resolved | An unofficial serving project says the Nemotron 3.5 ASR streaming weights are "governed by NVIDIA's OpenMDW-1.1 license". The model card was not opened in this session; the model-catalogue section should confirm | [nemotron-asr-engine README](https://github.com/Trung-Rei/nemotron-asr-engine) |

### Inferences
- The production-stack example threshold of 5 waiting requests is a throughput setting. For voice, any request in vLLM's waiting queue is already added latency, so a voice deployment should scale on a lower queue signal or on running requests per replica, and cap concurrency per replica (see §6).
- Corrections 10-12 change sizing: the report's Gepard "64 to 128 streams" band costs roughly 300+ ms of first-audio latency at the top end on a 96 GB card by the vendor's own numbers, and the 27B-class LLM on a 32 GB card supports only a handful of in-flight requests at a 300 ms budget.

### Gaps
- Ray and BentoML current versions were not re-checked.
- Whether Gepard returns the same curve on vLLM 0.35 is unknown; BENCHMARKING.md does not state the vLLM version.

---

## 2. LLM serving tier

### Takeaway
vLLM and SGLang are both viable; current head-to-head results on 27-31B models split by workload, and one voice team that tuned both for Gemma 4 31B found vLLM faster at every load. The settings that matter for voice are a concurrency cap matched to a measured TTFT curve, prefix caching with a stable prompt prefix, FP8/4-bit weights plus FP8 KV cache, reasoning off server-wide, the correct tool parser, and (with care) the model's built-in MTP drafter.

### Cited Findings

**Engine comparison (table-ready)**

| Engine | Current version (date) | Licence / status | Tool calling for Gemma 4 / Qwen3.x | Voice-relevant strengths | Voice-relevant cautions | Sources |
|---|---|---|---|---|---|---|
| vLLM | 0.35.0 (8 Dec 2026) | Apache-2.0 (per Metarix); "PyTorch Foundation" per earlier notes | `--enable-auto-tool-choice --tool-call-parser gemma4` (+ `--chat-template examples/tool_chat_template_gemma4.jinja`, `--reasoning-parser gemma4`); Qwen3.8-27B recipe uses `--tool-call-parser qwen3_coder --reasoning-parser qwen3` | Widest model coverage; automatic prefix caching; Realtime audio API; recipes per model and GPU; sizes Gemma 4's two KV caches itself | Takes 92-95% of the card by default; default kernels can be slow for a new model until patched (Gemma 4 on Hopper) | [vLLM releases](https://github.com/vllm-project/vllm/releases); [tool calling doc](https://docs.vllm.ai/en/latest/features/tool_calling); [Gemma 4 31B recipe](https://recipes.vllm.ai/Google/gemma-4-31B-it); [Qwen3.8-27B recipe](https://recipes.vllm.ai/Qwen/Qwen3.8-27B); [Softcery](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090); [Mallow](https://engineering.mallow.fr/blog/posts/serving-gemma-4) |
| SGLang | 1.0.0 (4 Dec 2026) | Apache-2.0 (per Metarix) | `--tool-call-parser gemma4` / `qwen`, `--reasoning-parser gemma4`; `auto` detects from chat template | RadixAttention prefix reuse; lower TTFT than vLLM in some fixed-rate tests | Default KV pool smaller than vLLM's in two tests; longer speculative drafts crashed for one team; 1.0 renamed/removed flags | [SGLang v1.0.0](https://github.com/sgl-project/sglang/releases/tag/v1.0.0); [SGLang Gemma 4 cookbook](https://docs.sglang.io/cookbook/autoregressive/Google/Gemma4); [server arguments](https://docs.sglang.io/docs/advanced_features/server_arguments); [Metarix](https://metarix.io/vllm-vs-sglang-vs-tensorrt-llm) |
| TensorRT-LLM | 1.2.1 stable (20 Apr 2026); 1.4.0rc3 (6 Nov 2026) [2nd] | Apache-2.0 per README [2nd]; NVIDIA GPUs only | Not verified for Gemma 4 / Qwen3.8 | NVIDIA-tuned kernels, FP8/FP4 recipes. The TensorRT engine-build backend has been removed; PyTorch is now the only backend and `trtllm-serve <model>` loads HF checkpoints | In two 2026 sweeps its TTFT degraded fastest at high concurrency | [Metarix](https://metarix.io/vllm-vs-sglang-vs-tensorrt-llm); [Jarvislabs](https://jarvislabs.ai/blog/vllm-sglang-trtllm-comparison) |
| llama.cpp server | Version not verified | Open source | Not verified | `-np N` parallel slots, continuous batching on by default, prompt caching on by default; good single-GPU / consumer-card option | Context is shared across slots; at 32 concurrent on an RTX 5090: 369 tok/s and 6.6 s TTFT vs vLLM 936 tok/s and 2.3 s | [llama.cpp server README](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md); [llama.app serve docs](https://llama.app/docs/serve); [SiliconStack](https://siliconstack.tech/article/vllm-vs-sglang-vs-ollama-vs-llamacpp) [2nd] |
| NVIDIA NIM (LLM) | Not verified | Proprietary packaging; **NVAIE licence required in production ($4,500/GPU/yr or ~$1/GPU-h)** | Not verified | Packaged, supported containers; used by the NVIDIA voice blueprint | Licence cost per GPU; engine inside the NIM not verified this session | [NIM FAQ](https://docs.api.nvidia.com/nim/docs/product); [blueprint repo](https://github.com/NVIDIA-AI-Blueprints/nemotron-voice-agent) |
| Ollama | Not verified | Open source | — | Easiest to start | Collapses under concurrency (see correction 16); `OLLAMA_NUM_PARALLEL` default is reported as 1 by most sources but sources conflict | [SiliconStack](https://siliconstack.tech/article/vllm-vs-sglang-vs-ollama-vs-llamacpp) [2nd]; [glukhov.org](https://www.glukhov.org/llm-performance/ollama/how-ollama-handles-parallel-requests/) |
| TGI | 3.3.7, archived 21 Mar 2026 | Read-only | — | — | Do not adopt | [TGI releases](https://github.com/huggingface/text-generation-inference/releases) |

**Settings that matter for TTFT (table-ready)**

| Setting | What to set | Evidence | Source |
|---|---|---|---|
| Reasoning off | Gemma 4: thinking is **off by default** in vLLM; setting `reasoning_effort` turns it on, so do not send it. Qwen3-family: thinking is on by default; disable server-wide with `--default-chat-template-kwargs '{"enable_thinking": false}'`. Keep `--reasoning-parser qwen3` anyway: the Qwen3.8 template opens every assistant turn with `<think>`, and without the parser the reasoning lands in `content` | Official docs and recipe | [vLLM reasoning outputs](https://docs.vllm.ai/en/latest/features/reasoning_outputs); [Qwen3.8-27B recipe (RTX 5090 / INT4)](https://recipes.vllm.ai/Qwen/Qwen3.8-27B.md?hardware=rtx_5090&variant=int4) |
| Tool calling | Parser loads only with `--enable-auto-tool-choice`; without it a named `tool_choice` returns HTTP 400 | Official docs | [vLLM tool calling](https://docs.vllm.ai/en/latest/features/tool_calling) |
| Structured output | Gemma 4 and Qwen parsers support `json` and `regex` structured output alongside tool calling; the model does not see schema descriptions, so put semantics in the system prompt | Official docs | [vLLM reasoning outputs](https://docs.vllm.ai/en/latest/features/reasoning_outputs); [Gemma 4 12B recipe](https://recipes.vllm.ai/Google/gemma-4-12B-it) |
| Prefix caching | Automatic prefix caching reuses only the longest run of full blocks from the **start** of the prompt; one changed token invalidates everything after it. Keep system prompt and tools byte-stable and append-only | Official docs; a voice workload saw 80-98% of prompt tokens served from cache; reordering prompts "broke prefix sharing across sessions" | [vLLM APC](https://docs.vllm.ai/en/latest/features/automatic_prefix_caching); [Softcery](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090); [Mallow](https://engineering.mallow.fr/blog/posts/serving-gemma-4) |
| Concurrency cap | `--max-num-seqs` is the admission limit; the same parameter in vLLM-Omni TTS decides queue vs batch | Mallow production: 64 sequences, 8,192 batched tokens; NVIDIA's single-GPU voice example uses `--max-num-seqs 1 --gpu-memory-utilization 0.4` | [Mallow](https://engineering.mallow.fr/blog/posts/serving-gemma-4); [NVIDIA labs-Voice-Agent](https://github.com/NVIDIA-NeMo/labs-Voice-Agent) |
| Weight quantisation | 4-bit (W4A16 / NVFP4 on Blackwell) or FP8. On B200, Gemma 4 31B NVFP4 on one GPU nearly matched two GPUs with tensor parallelism on tail latency (p95 1.45 s vs 1.2 s at 14 sessions) at about half the price | One team's production replay [I] | [Mallow](https://engineering.mallow.fr/blog/posts/serving-gemma-4) |
| Quantisation trap | Google's QAT 4-bit Gemma 4 weights ran through a slower vLLM kernel: prefill 3.5x slower, sessions timed out. NVFP4 runs natively only on Blackwell and "falls back to W4A16 kernels" on Hopper/Ampere | [I] and NVIDIA README | [Mallow](https://engineering.mallow.fr/blog/posts/serving-gemma-4); [NVIDIA labs-Voice-Agent](https://github.com/NVIDIA-NeMo/labs-Voice-Agent) |
| KV cache dtype | `--kv-cache-dtype fp8` roughly doubles the token pool: vLLM default 113,326 → 226,708 tokens and largest passing concurrency 32 → 64 in one H100 test (model not named in the extract) | [2nd] | [AI Infra Investor](https://aiinfrainvestor.com/en/research/vllm-sglang-h100-inference-benchmark) |
| Speculative decoding (MTP) | Qwen3.8-27B and Gemma 4 ship drafter heads. `--speculative-config '{"method":"mtp","num_speculative_tokens":3}'`. Single-request decode 74.8 → 198 tok/s on H100 (2.65x) but KV cache shrinks 24% | [I] | [Tokenwatt](https://www.tokenwatt.io/blog/qwen38-27b-mtp-speculative-decoding.html); [Qwen3.8-27B recipe](https://recipes.vllm.ai/Qwen/Qwen3.8-27B) |
| MTP under load | On one L40S (Qwen3.8-27B FP8), MTP helped at 8 concurrent (TTFT 0.62 → 0.30 s) but hurt badly at 16+ (0.48 → 1.53 s at 16; 0.74 → 11.1 s at 32). On B200, Gemma's drafter cost 8 ms TTFT for 1.4x decode at 16 requests | [I], conflicting by hardware | [ZaoSeq](https://compute.zaoseq.com/en/articles/l40s-qwen38-mtp); [Mallow](https://engineering.mallow.fr/blog/posts/serving-gemma-4) |
| Decode speed is not the limit | A spoken reply consumes about 4.5 tokens/s; the slowest configuration in one sweep decoded at 27 tok/s per request. "Pick on TTFT and quality" | [I] | [Softcery](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090) |
| Compile / CUDA graphs | Full CUDA graphs in decode and a persisted compile cache; the latter cut cold start from 9 min to 2-5 min | [I] | [Mallow](https://engineering.mallow.fr/blog/posts/serving-gemma-4) |
| Async scheduling | `--async-scheduling` appears in the official Gemma 4 "full-featured" launch line and in Mallow's production config | Docs + [I] | [Gemma 4 31B recipe](https://recipes.vllm.ai/Google/gemma-4-31B-it); [Mallow](https://engineering.mallow.fr/blog/posts/serving-gemma-4) |
| Context length | Set `--max-model-len` to the workload (recipes use 16,384 for Gemma 4). Baseten holds latency flat only "with context up to 16K tokens" and uses context summarisation beyond that | Docs + [V] | [Gemma 4 12B recipe](https://recipes.vllm.ai/Google/gemma-4-12B-it); [Baseten](https://www.baseten.co/blog/introducing-the-baseten-voice-agent-stack) |
| Client behaviour | Keep-alive connections saved 80 ms on a subset of calls; cancelling a request over HTTP/1.1 closes the connection so the next call pays a handshake; vLLM rejects `max_tokens: 0`, so cache-warming "prefill" requests ask for one token | [I] | [Mallow](https://engineering.mallow.fr/blog/posts/serving-gemma-4) |

**vLLM vs SGLang head-to-head results since mid-2026**

| Test | Hardware / model | Result | Source |
|---|---|---|---|
| Mallow (voice production replay, Oct 2026) | B200, Gemma 4 31B NVFP4, FP8 KV | After tuning, "vLLM beat SGLang at every load we tried": first token ~80 ms sooner, median ~130 ms lower. vLLM's full-attention cache was ~3x SGLang's at default split | [Mallow](https://engineering.mallow.fr/blog/posts/serving-gemma-4) [I] |
| Tokenwatt (Oct 2026) | H100 (model not in extract), 9 req/s | SGLang median TTFT 67 ms vs vLLM 196 ms; p99 241 vs 403 ms; both served ~9 req/s under a 50 ms/token target | [Tokenwatt](https://www.tokenwatt.io/blog/vllm-vs-sglang-h100.html) [I] |
| Winder (Sep 2026) | H100, Qwen3.8-27B FP8, 50 in flight | vLLM 0.30.0 TTFT P50 2.10 s; SGLang untuned 10.0 s; SGLang tuned 1.47 s | [AI Infra Investor](https://aiinfrainvestor.com/en/research/vllm-sglang-h100-inference-benchmark) [2nd] |
| ZenML (coding-agent replay, 32 sessions) | H100, Qwen3.8-27B | Stock vLLM ran 31 requests at peak, stock SGLang 5; median TTFT 8.7 s vs 76 s (long prompts, not a voice workload). Server start-up 163.6 s vs 167.2 s | [ZenML](https://www.zenml.io/benchmarks/sglang-vs-vllm) [I] |
| Gurubase (Dec 2026) | H200, Qwen4-35B-A3B, MTP 3 | 1 user: SGLang TTFT 76 ms vs vLLM 100 ms; 128 users: vLLM 5,813 tok/s vs SGLang 3,358 | [Gurubase](https://gurubase.io/blog/2026/qwen4-35b-a3b-vs-qwen3-8-27b-h200-vllm-sglang-benchmark) [I] |

### Inferences
- Engine choice is second-order to tuning. Three of five tests show default SGLang with a smaller usable KV pool than default vLLM, and SGLang needing tuning to win. Start with vLLM for Gemma 4 31B / Qwen3.8 27B because the recipes, parsers and voice-specific evidence are there, and re-test SGLang 1.0 before committing.
- MTP should be enabled only after a concurrency sweep on the target GPU: it trades KV cache (hence concurrent sessions) for decode speed, and decode speed is not what voice needs.
- Reasoning-off must be enforced on the server, not only per request from Pipecat, so that a fallback client or a test tool cannot accidentally turn it on.

### Gaps
- No published TTFT-vs-concurrency curve for Gemma 4 31B or Qwen3.8 27B on vLLM 0.34/0.35 or SGLang 1.0; all sweeps above used vLLM 0.30-0.33 or SGLang 0.5.x.
- TensorRT-LLM and NIM-LLM tool-calling support for Gemma 4 / Qwen3.8 not verified. llama.cpp server version and tool-call behaviour for these models not verified.
- No source measured guided decoding's TTFT cost for tool calls on these models.

---

## 3. Streaming ASR serving tier

### Takeaway
ASR is the cheapest tier to serve: a 0.6B streaming model handles hundreds of streams per GPU and about a dozen per CPU host. Riva/NIM is the most documented server but needs a paid NVAIE licence in production; open alternatives now exist for the same Nemotron weights, and vLLM itself serves Voxtral Realtime over a WebSocket Realtime API.

### Cited Findings

| Server | Models | Protocol / Pipecat fit | Licence for production | Streams per GPU or CPU (evidence) | Source |
|---|---|---|---|---|---|
| NVIDIA Speech NIM (Riva), release 26.11.0 | Nemotron ASR Streaming (en-US, multi), Parakeet CTC/RNNT/TDT, Nemotron Transcribe | gRPC (Riva). Pipecat: `/home/user/pipecat/src/pipecat/services/nvidia/stt.py` (`server=` default `grpc.nvcf.nvidia.com:443`, `use_ssl=`; sends gRPC keep-alives every 5 s with 30 s timeout, lines 347-348) | **NVAIE required** to self-host: $4,500/GPU/yr or ~$1/GPU-h | Profiles: `batch_size=32` → 4 GB GPU memory; 128 → 12-13 GB; 512 → 21-23 GB and "up to 4096 concurrent pipeline streams", deploy only on ≥48 GB GPUs. Minimum 16 GB VRAM. B200, batch 32, 160 ms chunks: latency avg 8.8 ms at 1 stream → 13.1 ms at 64 (p99 24.8 ms). A larger-batch table reaches 2,048 streams at 61 ms avg / 311 ms p99 (GPU label not in extract) [V] | [ASR support matrix](https://docs.nvidia.com/nim/speech/latest/reference/support-matrix/asr.html); [Nemotron ASR deploy page](https://docs.nvidia.com/nim/speech/latest/asr/deploy-asr-models/nemotron-asr-streaming.html); [ASR performance](http://docs.nvidia.com/nim/speech/latest/reference/performances/asr/performance.html); [prerequisites](https://docs.nvidia.com/nim/speech/latest/get-started/prerequisites.html); [Muzer summary](https://muzer.ai/company/nvidia-riva) |
| NeMo cache-aware streaming (no Riva) | Nemotron / FastConformer RNNT | Python pipeline; example config `batch_size: 64`, `num_slots: 256`. Needs your own server wrapper | Model licence only | 192 concurrent streams within SLO on one A100 40 GB (finals 95 / 154 ms p50/p95), as measured by a third-party project [I] | [NeMo cache_aware_rnnt.yaml](https://github.com/NVIDIA-NeMo/NeMo/blob/main/examples/asr/conf/asr_streaming_inference/cache_aware_rnnt.yaml); [nemotron-asr-engine](https://github.com/Trung-Rei/nemotron-asr-engine) |
| nemotron-asr-engine (unofficial, plain PyTorch) | Nemotron 3.5 ASR streaming 0.6B | asyncio API or WebSocket server; PCM16 / mu-law at 8 or 16 kHz; built-in admission control. Needs a custom Pipecat STT service | Open project; weights under NVIDIA licence | A100 40 GB: 384 streams (asyncio), finals 51 / 96 ms p50/p95; 256 via WebSocket server (26 / 65 ms). Author-measured | [nemotron-asr-engine](https://github.com/Trung-Rei/nemotron-asr-engine) |
| Baseten-hosted Nemotron 3.5 ASR | Same model | WebSocket / gRPC, dedicated deployment | Baseten pricing | One H100 "sustained up to 100 concurrent real-time streams over WebSocket"; finalisation 98 → 138 ms from 8 to 100 streams [V] | [Baseten](https://www.baseten.co/blog/introducing-nvidia-nemotron-35-asr-streaming/) |
| .wave engine (proprietary) | Same model | — | Commercial | 4,800 streams on one H100 vs "240 concurrent streams NVIDIA's model card lists for this setting" (80 ms chunks) [V]. Useful only as the model-card baseline: **240 streams/H100 at 80 ms chunks** | [dotwave case study](https://dotwave.ai/case-studies/nemotron-asr-streaming-0-6b) |
| ONNX Runtime on CPU (Softcery build) | Nemotron ASR Streaming 0.6B | Custom server | Model licence only | **CPU-only**: 12 callers at 66 ms p50 / 212 ms p90 finalisation; 24 callers 125 / 575 ms; breaks between 24 and 48. 1.0 GB resident. onnxruntime 1.28.2, 6 threads. Measured on a Mac, not a rented server [I] | [Softcery CPU post](https://softcery.com/lab/hosting-nemotron-asr-streaming-on-a-cpu) |
| sherpa-onnx | Streaming Zipformer, NeMo FastConformer exports, Moonshine, Parakeet | WebSocket server that batches clients (`--max-batch-size`). Needs a custom Pipecat STT service | Apache-style open source (not verified) | CPU prototype: streaming Zipformer at 16 streams, aggregate CPU RTF 0.052, final lag ~0.39 s; NeMo FastConformer 80 ms at 16 streams RTF 0.53; Whisper-small at 8 streams falls behind (RTF 1.09) [I, small project] | [sherpa-onnx websocket docs](https://k2-fsa.github.io/sherpa/onnx/websocket/online-websocket.html); [Unidatum Speech performance](https://speech.unidatum.com/performance) |
| Kyutai Rust server (`moshi-server`) | Kyutai STT (1B, 2.6B) | WebSocket; used in Unmute | CC-BY weights (per report) | "On an H100, it can transcribe 400 real-time audio streams"; on an L40S "64 simultaneous connections at a real-time factor of 3x" [V] | [Kyutai STT](https://kyutai.org/stt) |
| vLLM Realtime API | Voxtral Mini 4B Realtime (13 languages); model is "currently only support[ed] in vLLM" | WebSocket `/v1/realtime`, base64 PCM16 16 kHz mono, `transcription.delta` / `transcription.done` events. Install `vllm[audio]`. Delay configurable 80 ms-2.4 s | Apache-2.0 model (per report) | ">12.5 tok/s on a single 16GB GPU"; no multi-stream figure published | [vLLM speech-to-text docs](https://docs.vllm.ai/en/stable/serving/online_serving/speech_to_text); [vLLM blog, 31 Jan 2026](https://vllm.ai/blog/2026-01-31-streaming-realtime); [vLLM recipe](https://recipes.vllm.ai/mistralai/Voxtral-Mini-4B-Realtime-2602); [model card](https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602) |
| Speaches | faster-whisper (+ Kokoro/Piper TTS) | OpenAI-compatible; SSE streaming; dynamic model load/unload. Pipecat: `services/openai/stt.py` with `base_url` | Open source | No concurrency figures found | [speaches](https://github.com/speaches-ai/speaches) |
| WhisperLive | Whisper | WebSocket | Open source | No concurrency figures found | [WhisperLive](https://github.com/collabora/WhisperLive) |

- Chunk size trades CPU cost for latency on Nemotron streaming: at 80 ms chunks processing costs 646 ms per audio second on CPU vs 61 ms at 1,120 ms chunks, while finalisation only improves from 74 to 45 ms — [Softcery CPU post](https://softcery.com/lab/hosting-nemotron-asr-streaming-on-a-cpu).
- NVIDIA's own GPU-consolidation test measured ASR latency of ~476-516 ms regardless of whether ASR had a dedicated A100, a MIG slice or a time-slice, i.e. ASR latency there was set by the streaming configuration, not by GPU contention — [NVIDIA blog, 25 Mar 2026](https://developer.nvidia.com/blog/maximize-ai-infrastructure-throughput-by-consolidating-underutilized-gpu-workloads).

### Inferences
- At 240 streams per H100 (model-card setting) and roughly $4.50/h, ASR GPU cost is under 2 cents per stream-hour before the NVAIE fee; the $1/GPU-h licence adds about 22% to an H100's hourly price and far more to an L4's. On small GPUs the licence can exceed the hardware cost, which favours the open servers or CPU serving for ASR.
- CPU-only ASR is credible for small deployments (about 12 callers per host in one test), which removes ASR from the GPU-sharing problem entirely.
- The fully open route with the least custom code is Voxtral Realtime on vLLM, because the server is the same binary as the LLM tier; Pipecat would need a Realtime-API STT adapter (not checked in the local tree).

### Gaps
- No independent multi-stream benchmark of the Riva/NIM Nemotron profile on L4, A10G or L40S. NVIDIA's per-GPU tables exist but GPU labels were not captured except B200.
- No concurrency data for Speaches, WhisperLive or vLLM Realtime.
- Whether the local Pipecat tree has a WebSocket STT service that can talk to nemotron-asr-engine, sherpa-onnx or the vLLM Realtime API without new code was not checked.

---

## 4. TTS serving tier

### Takeaway
LLM-style TTS models on vLLM batch well for throughput, but first-audio latency rises with concurrency much earlier than the headline stream counts suggest. Gepard's own benchmark shows this; so do vLLM-Omni's Qwen3-TTS numbers and NVIDIA's Magpie NIM table. Size the TTS tier on first-audio latency at the target concurrency, not on maximum streams.

### Cited Findings

| Server | Models | Protocol / Pipecat fit | First audio vs concurrency (evidence) | Operational notes | Source |
|---|---|---|---|---|---|
| `gepard-vllm` (FastAPI + vLLM, codec in-process) | Gepard 1.0 / 1.1, fine-tunes via `TTS_MODEL_PATH` | Cartesia-compatible HTTP + WebSocket → `/home/user/pipecat/src/pipecat/services/cartesia/tts.py` with `url=` | RTX PRO 6000 96 GB: C=1 TTFB 47 ms, RTF 0.068; **C=128 TTFB 342 / 434 / 611 ms (p50/p90/p99), RTF 0.62**; **C=256 TTFB 716 ms p50, RTF 1.18** (slower than real time) [V] | Defaults `TTS_MAX_NUM_SEQS=256`, `TTS_GPU_MEMORY_UTILIZATION=0.82` ("needs ~80 GB VRAM at defaults"), `TTS_CODEC_MAX_DECODE_BATCH=32`, `TTS_FIRST_CHUNK_FRAMES=10`. First launch ~60 s, warm launch ~25 s. `GET /health`. **Prefix caching is deliberately disabled**. No auth on any route. Requires Postgres (`DATABASE_URL`) | [BENCHMARKING.md](https://github.com/nineninesix-ai/gepard-vllm/blob/main/bench/BENCHMARKING.md); [README](https://github.com/nineninesix-ai/gepard-vllm) |
| Gepard paper / blog | Gepard | — | Single stream RTF ≈ 0.067, TTFA ≈ 46 ms; 256 streams aggregate ≈ 204x real time; "optimal operating range is 64-128 streams per GPU" (RTF < 0.75) [V] | "Server-class GPU", unnamed | [arXiv 2609.04222](https://arxiv.org/html/2609.04222); [nineninesix blog](https://www.nineninesix.ai/blog/why-gepard-runs-on-vllm) |
| vLLM-Omni (Gepard backend, PR open 21 Dec 2026) | Gepard 1.0 | `/v1/audio/speech` (full clip per request in the benchmark) | With full CUDA graphs on a "consumer GPU" (model not in extract): C=1 RTF 0.19, TTFP 190 ms; C=4 RTF 0.54, TTFP 430 ms; **C=16 RTF 1.73, TTFP 5.6 s** | A second serving path for Gepard, far slower than `gepard-vllm` in this PR's numbers; not merged status unknown | [vllm-omni PR #12727](https://github.com/vllm-project/vllm-omni/pull/12727) |
| vLLM-Omni | Qwen3-TTS, CosyVoice 3, MOSS-TTS, Voxtral TTS | OpenAI-style speech endpoint, streaming | Qwen3-TTS, 2x H20: TTFP 71 ms at C=1, 269 ms at 8, 451 ms at 16, 637 ms at 32, 1,128 ms at 64. One shared H20: 63 ms at 1, 105 ms at 4, 247 ms at 8 (with `max_num_seqs` 8), saturating at ~3.7-3.9 req/s. H200: 64 ms at 1, 119 ms at 4, 425 ms at 10 | Raising stage-0 `max_num_seqs` from 4 to 8 cut first-packet latency ~4.5x at C=8 (queueing → batching) | [vLLM blog, 23 Jun 2026](https://vllm.ai/blog/2026-06-23-vllm-omni-tts); [vllm-omni TTS README](https://github.com/vllm-project/vllm-omni/blob/main/examples/online_serving/text_to_speech/README.md); [vllm-omni design doc](https://docs.vllm.ai/projects/vllm-omni/en/latest/design/qwen3_omni_tts_performance_optimization); [tech report](https://arxiv.org/html/2610.09307) |
| NVIDIA Magpie TTS NIM (Riva TTS) | Magpie TTS Multilingual | gRPC (Riva); Pipecat NVIDIA TTS service in `services/nvidia/` | Three per-GPU tables (GPU labels not in extract). Slowest table: first audio 48 ms at 1 stream, 80 ms at 8, 109 ms at 16, 180 ms at 32, 330 ms at 64. Fastest: 32 / 51 / 71 / 118 / 239 ms [V] | NVAIE licence. A secondary source says every clip carries an inaudible watermark that cannot be disabled | [TTS NIM performance](https://docs.nvidia.com/nim/speech/latest/reference/performances/tts/performance.html); [Muzer](https://muzer.ai/company/nvidia-riva) [2nd] |
| Kokoro-FastAPI | Kokoro-82M | OpenAI-compatible; Pipecat `services/openai/tts.py` with `base_url`, or Kokoro in-process | README: 35-100x real time on GPU; first token ~300 ms (GPU, chunk 400), ~3.5 s on an older i7 CPU. No concurrency benchmark published | CPU and GPU images | [Kokoro-FastAPI](https://github.com/remsky/Kokoro-FastAPI) |
| Kokoro on CPU (kokoro-onnx) | Kokoro-82M | In-process or custom | 2.0-2.2x real time on 2 vCPUs of an i7-10700; GPU ~32x real time vs CPU 3.2-4.2x in another test; two simultaneous speakers on one core fall to RTF 1.0 [I] | One stream per ~1-2 cores | [Big Iron](http://www.bigiron.cc/guides/kokoro-tts-inside-llama-server-vs-kokoro-onnx-on-a-cpu); [Simon Shine](https://simonshine.dk/articles/kokoro-speak-cpu-gpu-benchmark); [Unidatum](https://speech.unidatum.com/performance) |
| Orpheus on Baseten (TensorRT-LLM) | Orpheus TTS | Baseten endpoint | 7 → 16 real-time streams (up to 24 with stable traffic) on an H100 MIG half-GPU after TensorRT-LLM optimisation [V, May 2025, older] | — | [Baseten](https://www.baseten.co/blog/canopy-labs-selects-baseten-as-preferred-inference-provider-for-orpheus-tts-model) |
| Custom C++/CUDA engine (Anuvaya) | soma-tts-1 (their model) | HTTP streaming | 240 live 24 kHz streams on one L4, "up from 3 on Python + vLLM"; 16 simultaneous arrivals: 137 ms median first audio vs 678 ms on vllm-omni; cold start 2.6 s vs 6 min [V] | Shows the ceiling Python/vLLM-Omni serving leaves on the table for small speech models | [Anuvaya](https://inside.anuvaya.com/notes/soma-tts-1-inference) |
| Triton | Any (ensembles) | gRPC/HTTP | No TTS-specific evidence gathered; it is what Speech NIM packages (earlier notes) | 2.76.0 (22 Dec 2026) | [Triton release](https://github.com/triton-inference-server/server/releases/tag/v2.76.0) |

### Inferences
- For Gepard on a 96 GB card, a first-audio budget of ~100 ms implies far fewer than 128 concurrent syntheses; the published sweep has no points between 1 and 128, so the usable figure must be measured (the bench tool defaults to levels 1, 4, 8, 16, 32).
- TTS streams are bursty: a call synthesises only while the bot is speaking, and synthesis runs ~15x faster than real time at low load. Concurrent syntheses are therefore well below concurrent calls, but simultaneous turn starts are what set tail latency.
- Because Gepard disables prefix caching and claims 82% of VRAM by default, sharing its GPU with another model requires lowering `TTS_GPU_MEMORY_UTILIZATION` and `TTS_MAX_NUM_SEQS` and re-running its benchmark.

### Gaps
- No Gepard measurement on L4, A10G, L40S, RTX 4090/5090, H100 or B200 was found; the per-VRAM table is explicitly unmeasured.
- No independent (non-vendor) Gepard load test found.
- Kokoro-FastAPI and Speaches have no published concurrency curves.

---

## 5. Sizing evidence: concurrent conversations per GPU

### Takeaway
Published evidence supports single-digit to low-tens of concurrent LLM requests for 27-31B models on 24-48 GB cards at voice TTFT budgets, and about 90 concurrent voice sessions per B200 for Gemma 4 31B after heavy tuning. No published test covers L4 for the LLM tier, and no test measures a complete open ASR + LLM + TTS stack on one mid-range GPU under load.

### Cited Findings

**LLM tier (what was measured, and in which unit)**

| GPU | Model / precision | Engine | Unit | Result | Type | Source |
|---|---|---|---|---|---|---|
| RTX 3090 24 GB | Gemma 4 26B-A4B W4A16 (MoE) | vLLM 0.31.0 | requests at once, p90 TTFT ≤300 ms, ~9.8k-token warm prompts | up to **8** (178-233 ms); over 1 s at 10 | [I] | [Softcery](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090) |
| RTX 3090 24 GB | Gemma 4 E4B BF16 / W4A16 | vLLM 0.31.0 | same | up to **24** / **48** | [I] | same |
| RTX 3090 24 GB | Dense 27B models | vLLM 0.31.0 | same | **miss 300 ms even at 1 request**; Qwen3.8 27B misses 500 ms at 1 | [I] | same |
| RTX 5090 32 GB | Gemma 4 31B W4A16 | vLLM 0.31.0 | same | **3** (225-235 ms); over 1 s at 4 | [I] | same |
| RTX 5090 32 GB | Qwen3.8 27B W4A16 | vLLM 0.31.0 | same | **0** at 300 ms, **6** at 500 ms (348 ms p90 at 1) | [I] | same |
| RTX 5090 32 GB | Qwen3.6 27B W4A16 | vLLM 0.31.0 | same | 2 at 300 ms, 12 at 500 ms | [I] | same |
| RTX 5090 32 GB | Gemma 4 26B-A4B W4A16 | vLLM 0.31.0 | same | **16** (104-151 ms) | [I] | same |
| RTX 5090 32 GB | Gemma 4 12B FP8 / W4A16 | vLLM 0.31.0 | same | 16 (68-110 ms) / up to 24 | [I] | same |
| RTX 5090 32 GB | Qwen3.8-27B 4-bit | vLLM 0.31.0 | 32 concurrent, 474-token prompt | TTFT 2.3 s | [2nd] | [SiliconStack](https://siliconstack.tech/article/vllm-vs-sglang-vs-ollama-vs-llamacpp) |
| A10 24 GB | Qwen3-8B FP16 | vLLM | in-flight requests, ~180-token prompts | TTFT p50 ~350 ms at 4, 388 ms at 16, 524 ms at 64 (p95 2.8 s at 64); zero errors to 256 | [V-ish, platform vendor] | [TrueFoundry](https://www.truefoundry.com/blog/vllm-benchmark) |
| A10 24 GB | Llama 3.1 8B FP16 | vLLM | same | TTFT p50 794 ms at 16; shed 87% of requests at 128 | same | same |
| A10G 24 GB | Llama 3.1 8B AWQ | vLLM | not load-tested | "~200ms TTFT", concurrency not stated | [I], anecdotal | [WebRTC.ventures](https://webrtc.ventures/2026/09/self-hosted-voice-ai-pipeline-eks-karpenter-livekit) |
| L40S 48 GB | Qwen3.8-27B FP8 | vLLM (MTP off) | in-flight requests | TTFT 0.13 s at 1, 0.62 s at 8, 0.48 s at 16, 0.74 s at 32, 10.4 s at 64 | [I] | [ZaoSeq](https://compute.zaoseq.com/en/articles/l40s-qwen38-mtp) |
| L40S 48 GB | Qwen3.8-27B 4-bit | vLLM 0.31.0 | 32 concurrent | TTFT 3.0 s | [2nd], conflicts with row above (different prompt/precision) | [SiliconStack](https://siliconstack.tech/article/vllm-vs-sglang-vs-ollama-vs-llamacpp) |
| H100 80 GB | Qwen3.8-27B FP8 | vLLM 0.30.0 / SGLang 0.5.20 tuned | 50 in flight | TTFT P50 2.10 s / 1.47 s; at 10 in flight vLLM passes a 2.5 s P99 limit | [2nd] | [AI Infra Investor](https://aiinfrainvestor.com/en/research/vllm-sglang-h100-inference-benchmark) |
| H100 80 GB | Gemma 4 31B | vLLM 0.30.0 fork | concurrent voice sessions | **787 ms median at 20 sessions** (their fork fixes a slow Hopper kernel) | [I] | [Mallow](https://engineering.mallow.fr/blog/posts/serving-gemma-4) |
| B200 180 GB | Gemma 4 31B NVFP4 + FP8 KV | vLLM 0.30.0 fork | **concurrent voice sessions** | From ~33 to **~90 sessions per GPU** under a 600 ms median objective ("close to 100 at the limit"); summary states median end-to-end below 400 ms at 90 | [I], single team, own replay | [Mallow](https://engineering.mallow.fr/blog/posts/serving-gemma-4) |
| 2x B200 | Nemotron 3.5 Lightning 30B-A3B | NIM | **parallel voice streams** | 64 streams, LLM TTFT 0.13 s, 141 tok/s | [V] | [NVIDIA blueprint](https://build.nvidia.com/nvidia/nemotron-voice-agent) |
| RTX PRO 6000 96 GB | Gemma 4 31B | vLLM fork | sessions | No speculative-decoding kernel for Gemma's head size; 1.6 s | [I] | [Mallow](https://engineering.mallow.fr/blog/posts/serving-gemma-4) |

**Whole-stack sizing case studies since mid-2026**

| Source (date) | Stack | Hardware | Concurrency → latency | Cost stated | Type |
|---|---|---|---|---|---|
| [NVIDIA Nemotron Voice Agent blueprint](https://build.nvidia.com/nvidia/nemotron-voice-agent) | Nemotron streaming ASR + Nemotron 3.5 Lightning + Magpie TTS, Pipecat | 4x B200 (1 ASR, 1 TTS, 2 LLM) | 1 → 64 streams: server-side E2E 0.93 / 0.86 / 0.87 / 0.86 / 0.90 / 0.93 s; ASR+turn 0.47-0.49 s; TTS TTFB 0.07-0.10 s; LLM TTFT 0.23 → 0.13 s | None | [V] |
| [Baseten Voice Agent Stack](https://www.baseten.co/blog/introducing-the-baseten-voice-agent-stack) (16 Nov 2026) | "Baseten-optimized open-weight speech models" + talker LLM + optional larger "thinker" via API; Pipecat-based orchestrator co-located | Not itemised; footnote prices hardware at **$18.39/h list** | Median time to first audio **0.94 s at 1 call → 1.14 s at 56 concurrent calls**, context ≤16K tokens | ~$0.01-0.012 per audio minute at 32+ streams; $0.008 at 56 (their utilisation assumptions) | [V] |
| [Mallow](https://engineering.mallow.fr/blog/posts/serving-gemma-4) (5 Oct 2026) | LLM tier only (Gemma 4 31B) | 1x B200 per replica | ~90 sessions per GPU at their median objective | Two B200 with TP cost 1.9x for a tail-latency fix | [I] |
| [ete.ua](https://ete.ua/en/holosovyi-ahent-na-vlasnomu-serveri-asr-llm-tts) (15 Nov 2026) | Planning table derived from NVIDIA's numbers | 2x RTX PRO 6000 → "about 30" calls (ASR+TTS share card 1, LLM on card 2); 4x → "up to 64" | **Planned**, not measured | Power draw only | Hardware reseller estimate |
| [Daily + NVIDIA](https://www.daily.co/blog/building-voice-agents-with-nvidia-open-models) (6 Jan 2026, older) | Nemotron ASR + Nemotron 3 Nano Q4 + Magpie, Pipecat | 1x RTX 5090, all three models | Single user: V2V 508 ms P50 / 544 ms P90 | None | Framework vendor |
| [NVIDIA GPU consolidation test](https://developer.nvidia.com/blog/maximize-ai-infrastructure-throughput-by-consolidating-underutilized-gpu-workloads) (25 Mar 2026, older) | Parakeet 1.1B ASR + Llama-3.1-Nemotron-Nano-8B + Magpie (NIMs) | 3x A100; or 2x A100 with ASR+TTS sharing one | 50 concurrent users: LLM TTFT 46-48 ms, TTS 145-168 ms, ASR ~511-516 ms | None | [V] |

**CPU orchestrator sizing**
- A vendor benchmark with mocked model vendors found LiveKit Agents sustained ~25 voice sessions on 8 vCPU (~3 per vCPU) and jambonz ~250, at <0.5% failed calls and p95 turn latency within 25% of baseline — [jambonz whitepaper, 5 Aug 2026](https://jambonz.org/blog/whitepapers/jambonz-vs-livekit-voice-ai-benchmark.pdf) [V, competitor-run]. No equivalent Pipecat number was found; the earlier notes cite the primer's rule of one agent per vCPU.
- Erlang sizing example: about 1 million calls a month in working hours ≈ 812 calls in progress at once — [Scicom, 14 Oct 2026](https://scicom.app/newsroom/how-we-size-voice-agents).

### Inferences
- The only hard "conversations per GPU" numbers for a 27-31B-class LLM are ~90 sessions per B200 (Mallow, tuned fork) and 64 streams on two B200s (NVIDIA, MoE model). For H100 the one data point is 20 sessions at 787 ms median. For L40S and RTX 5090 the evidence is in requests-in-flight (roughly 16-32 on L40S at FP8 under ~0.75 s; 3 on a 5090 at 300 ms p90 for Gemma 4 31B); converting to calls needs a measured duty cycle that no source publishes.
- 24 GB cards (L4, A10G, RTX 3090/4090) are 8-12B or small-active-MoE territory for voice: dense 27B models missed 300 ms at a single request on a 3090.
- The Softcery and SiliconStack/ZaoSeq numbers differ by 10x in TTFT at similar concurrency because prompt length and cache state differ. Any sizing claim without prompt length, cache hit rate and percentile is not comparable.
- Baseten's $18.39/h for 56 calls and NVIDIA's 4 B200s (about $30-36/h at neocloud list prices in §8) for 64 streams bracket the hardware cost of a tuned stack at roughly $0.33-0.56 per concurrent call-hour at full utilisation. This is arithmetic on the cited figures, not a measurement.

### Gaps
- **No published LLM-tier voice sizing on L4 or RTX 4090** was found, and none for A10G beyond 8B models.
- No published TTFT-vs-concurrency curve for Gemma 4 31B on L40S or H100 with stock vLLM.
- No source publishes LLM duty cycle per call (share of call time with a request in flight), which is needed to convert requests-at-once to calls.
- No independent whole-stack load test of an all-open cascade on one mid-range GPU (ASR + LLM + TTS co-resident).

---

## 6. GPU sharing and scheduling on one GPU

### Takeaway
Published single-GPU voice stacks simply run several processes on one card with explicit memory fractions; they are single-user or low-concurrency. For production, NVIDIA's own test recommends MIG for ASR+TTS on one GPU with the LLM on its own GPU. MPS is still experimental in NVIDIA's Kubernetes stack.

### Cited Findings

| Mechanism | Isolation | Runs concurrently? | Kubernetes status | Fit for voice | Source |
|---|---|---|---|---|---|
| One GPU per model | Full | Yes | Standard | Simplest; what the NVIDIA 4x B200 and EKS A10G references do | [NVIDIA blueprint](https://build.nvidia.com/nvidia/nemotron-voice-agent); [WebRTC.ventures](https://webrtc.ventures/2026/09/self-hosted-voice-ai-pipeline-eks-karpenter-livekit) |
| MIG | Memory and fault isolation, dedicated compute | Yes | Supported. Up to 7 instances on A100/H100/H200/B200, 4 on RTX PRO 6000; fixed profiles; changing layout stops GPU pods on the node | NVIDIA's recommendation for ASR+TTS consolidation at production scale | [AWS Builder Center](https://builder.aws.com/content/3GYSHaGIuYob2hnmjhc5FMyECOw/sharing-one-gpu-between-pods-on-kubernetes-time-slicing-mig-and-mps-compared); [NVIDIA blog](https://developer.nvidia.com/blog/maximize-ai-infrastructure-throughput-by-consolidating-underutilized-gpu-workloads) |
| Time-slicing | None (no memory or fault isolation) | No, pods take turns | Supported | Dev, CI, low concurrency | [GPU Operator docs](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-sharing.html); [NVIDIA blog](https://developer.nvidia.com/blog/maximize-ai-infrastructure-throughput-by-consolidating-underutilized-gpu-workloads) |
| MPS | Memory cap per client; shared fault domain | Yes, kernels overlap | **Experimental** in the device plugin; equal fractions only | Possible on GPUs without MIG if a crash taking down all tenants is acceptable | [AWS Builder Center](https://builder.aws.com/content/3GYSHaGIuYob2hnmjhc5FMyECOw/sharing-one-gpu-between-pods-on-kubernetes-time-slicing-mig-and-mps-compared); [GPUSmith](https://gpusmith.com/articles/en/mig-vs-mps-vs-time-slicing) |
| Plain multi-process on one device (no k8s sharing) | None | Yes (default CUDA time-slicing between processes) | n/a (Docker Compose) | What single-GPU reference builds do | [NVIDIA skills single-GPU reference](https://github.com/NVIDIA/skills/blob/main/skills/nemotron-voice-agent-builder/references/platforms/single-gpu.md) |

- NVIDIA test (3x A100, NIMs, 25 Mar 2026): with the LLM on a dedicated GPU and ASR+TTS sharing one, heavy load (50 users) throughput was 1.00 req/s with MIG (two `3g.40gb` instances) vs 0.76 with time-slicing and 0.74 with three dedicated GPUs; mean TTS latency 144.7 ms (time-slicing) vs 168.2 ms (MIG). NVIDIA recommends MIG for production and time-slicing for development — [NVIDIA blog](https://developer.nvidia.com/blog/maximize-ai-infrastructure-throughput-by-consolidating-underutilized-gpu-workloads).
- vLLM's `--gpu-memory-utilization` "is a fraction of **total** CUDA-visible memory, not of memory left after speech", is per instance and "does not account for memory another process holds"; NVIDIA's single-GPU guidance says to make it and `--max-model-len` mandatory, compute it from measured speech-model memory plus headroom, and "never exceed 0.90" — [blueprint single-GPU reference](https://github.com/NVIDIA-AI-Blueprints/nemotron-voice-agent/blob/main/.agents/skills/nemotron-voice-agent-deploy/references/single-gpu.md); [NVIDIA skills single-GPU reference](https://github.com/NVIDIA/skills/blob/main/skills/nemotron-voice-agent-builder/references/platforms/single-gpu.md).
- Memory budgets published: NVIDIA blueprint "default all-on-one-GPU layout is about 80 GB" — [blueprint repo](https://github.com/NVIDIA-AI-Blueprints/nemotron-voice-agent). NVIDIA's open labs voice agent runs its 30B-A3B NVFP4 LLM with `--max-num-seqs 1 --gpu-memory-utilization 0.4` and needs "~24GB+ GPU memory" — [labs-Voice-Agent](https://github.com/NVIDIA-NeMo/labs-Voice-Agent). Nemotron ASR NIM `batch_size=32` profile uses 4 GB — [ASR support matrix](https://docs.nvidia.com/nim/speech/latest/reference/support-matrix/asr.html). Qwen3.8-27B weights: 14.28 GiB FP8, 10.6-12.0 GiB NVFP4 — [vLLM recipe](https://recipes.vllm.ai/Qwen/Qwen3.8-27B). Gepard at defaults ~80 GB (0.82 of a 96 GB card) — [gepard-vllm README](https://github.com/nineninesix-ai/gepard-vllm).
- Unmute (Kyutai STT + LLM + Kyutai TTS) reported ~750 ms on one L40S vs ~450 ms with a GPU per service (from the earlier notes; not re-verified this session).

### Inferences
- A plausible single-48 GB-GPU layout (ASR NIM bs=32 at 4 GB, Gepard capped to ~8-10 GB, a 4-bit 27B LLM with the remainder) fits on paper, but no source has load-tested it, and the two vLLM processes (LLM and Gepard) each assume they own the fraction they are given.
- MIG is unavailable on the cards most likely used for a single-GPU build. The AWS summary lists MIG for "Ampere and newer, listed products only" and names A100/H100/H200/B200/RTX PRO 6000; L4, A10G, L40S and RTX 4090/5090 are not in that list (background knowledge says they lack MIG; check NVIDIA's support list). On those cards the choices are plain co-residency or MPS.
- Because contention shows up in the LLM's TTFT first, the usual production shape is LLM on dedicated GPUs and ASR+TTS consolidated (MIG slices or one small GPU), or ASR moved to CPU.

### Gaps
- No published measurement of MPS for a voice stack.
- No source reports ASR + LLM + TTS co-resident on one L40S/H100 under concurrent load with open models.

---

## 7. Kubernetes and autoscaling patterns

### Takeaway
The verified pattern is: GPU nodes via Karpenter NodePools pinned to one zone and tainted, vLLM pods with a long startup probe and a drain timeout, KEDA scaling on vLLM queue or in-flight metrics with a warm minimum, and a separate session-aware loop for the CPU bot pods with 10+ minute termination grace. Fresh-node model cold starts are measured in minutes (1.5-10), so scale-to-zero is not usable for the model tier in a live voice product.

### Cited Findings

**Component versions (Dec 2026)**

| Component | Version | Source |
|---|---|---|
| KEDA | 2.21.2 (16 Dec 2026, security release); 2.22.0 expected Jan 2027 | [KEDA release](https://github.com/kedacore/keda/releases/tag/v2.21.2) |
| Karpenter | 1.16.0 (24 Dec 2026); Kubernetes 1.32+ supported on AWS provider | [Karpenter release](https://github.com/kubernetes-sigs/karpenter/releases/tag/v1.16.0); [AWS provider release](https://github.com/aws/karpenter-provider-aws/releases/tag/v1.16.0) |
| vLLM production-stack chart | `vllm-stack` 0.1.14; docs pin Gateway API 1.6.0, Inference Extension 1.5.0, llm-d Router 0.9.0 | [Chart.yaml](https://github.com/vllm-project/production-stack/blob/main/helm/Chart.yaml); [Gateway Inference Extension doc](https://docs.vllm.ai/projects/production-stack/en/latest/deployment/gateway-inference-extension.html) |
| KServe | 0.21.0 (0.22.0-rc1 pre-release) | [KServe releases](https://github.com/kserve/kserve/releases) |
| NVIDIA GPU Operator | Version not verified | — |

**Patterns (table-ready)**

| Concern | Verified practice | Source |
|---|---|---|
| Node pools | Karpenter `NodePool` restricted to explicit instance types, on-demand capacity, one zone (same AZ as the CPU node), `nvidia.com/gpu` taint, GPU `limits` as a runaway cap | [WebRTC.ventures](https://webrtc.ventures/2026/09/self-hosted-voice-ai-pipeline-eks-karpenter-livekit); [Kuptan](https://kuptan.io/blog/karpenter-gpu-autoscaling-llm-inference-kubernetes-2026) |
| Node disruption | `consolidationPolicy: WhenEmpty` with a long `consolidateAfter` (example 30m) so Karpenter does not move a loaded model to save money; PodDisruptionBudgets so the only node serving a model is never drained | [Kuptan](https://kuptan.io/blog/karpenter-gpu-autoscaling-llm-inference-kubernetes-2026) (consultancy blog) |
| Quota | AWS G-instance on-demand vCPU quota often defaults to 0; increase takes 1-3 days | [WebRTC.ventures](https://webrtc.ventures/2026/09/self-hosted-voice-ai-pipeline-eks-karpenter-livekit) |
| Probes | vLLM does not answer `/health` until the model is loaded. Use a `startupProbe` with a large failure budget (examples: 120 x 10 s; 60 x 30 s on `/v1/models`; 600 x 1 s), liveness on `/health`, readiness on `/health_generate?timeout_s=20` or `/v1/models` | [vLLM Kubernetes docs](https://docs.vllm.ai/en/stable/deployment/k8s); [llm-d readiness probes](http://llm-d.ai/docs/operations/lifecycle/readiness-probes); [production-stack GIE deployment](https://github.com/vllm-project/production-stack/blob/main/src/gateway_inference_extension/configs/vllm/gpu-deployment.yaml) |
| Draining model pods | `vllm serve --shutdown-timeout N` keeps serving in-flight requests after SIGTERM; `terminationGracePeriodSeconds` must exceed it; add a `preStop` sleep so the gateway stops routing first | [llm-d graceful shutdown](http://llm-d.ai/docs/operations/lifecycle/graceful-shutdown); [Compute Central](https://computecentral.in/kubernetes/ai-workloads/02-serving-llms-with-vllm) |
| Draining bot pods | LiveKit agent servers stop accepting jobs on SIGTERM and run existing jobs to completion; "Voice AI apps might require a 10+ minute grace period" via `terminationGracePeriodSeconds`. Shorten scale-up stabilisation, lengthen scale-down | [LiveKit self-hosted deployments](https://docs.livekit.io/deploy/custom/deployments) |
| Model-tier autoscaling signal | KEDA Prometheus trigger on `vllm:num_requests_waiting` (example threshold 5). AWS example adds a second trigger on p95 `vllm:e2e_request_latency_seconds`, scale-up stabilisation 30 s, scale-down 300 s, one pod per 120 s | [production-stack KEDA doc](https://docs.vllm.ai/projects/production-stack/en/latest/use_cases/autoscaling-keda.html); [AWS EKS doc](https://docs.aws.amazon.com/eks/latest/userguide/ml-inference-autoscaling-hpa-keda.html) |
| Useful vLLM metrics | `vllm:num_requests_running`, `vllm:num_requests_waiting`, `vllm:num_requests_waiting_by_reason` (capacity vs deferred), `vllm:inter_token_latency_seconds`, `vllm:e2e_request_latency_seconds`, KV-block lifetime histograms | [vLLM metrics](https://docs.vllm.ai/en/latest/usage/metrics.html) |
| Other scaling signals | llm-d offers in-flight requests (default), saturation, token-aware, uncached-concurrency and SLO-aware (predicted TTFT vs SLO) autoscaling through KEDA | [llm-d autoscaling](https://llm-d.ai/docs/operations/autoscaling) |
| Cache-aware routing | Gateway API Inference Extension + llm-d router keeps each prefix group on its cache-warm endpoint (works with vLLM; SGLang needs a separate vLLM render pool) | [llm-d prefix-cache routing](https://llm-d.ai/docs/well-lit-paths/foundations/precise-prefix-cache-routing) |
| Warm minimum | "Keep `minReplicaCount: 1` for anything interactive"; "keep at least one warm node rather than relying on scale-from-zero" | [The Code Clouds](https://thecodeclouds.com/blog/kubernetes-llm-serving); [WebRTC.ventures](https://webrtc.ventures/2026/09/self-hosted-voice-ai-pipeline-eks-karpenter-livekit) |
| Weights delivery | Options from simplest to fastest: download to RWO volume; shared RWX volume; pre-pull to local NVMe at node start; bake into image (slow pulls) | [Compute Central](https://computecentral.in/kubernetes/ai-workloads/02-serving-llms-with-vllm) |
| WebRTC on k8s | LiveKit needs host networking, so one LiveKit pod per node; no serverless or private clusters. STUNner is a Kubernetes-native alternative gateway | [LiveKit Kubernetes docs](https://docs.livekit.io/transport/self-hosting/kubernetes); [WebRTC.ventures](https://webrtc.ventures/2026/09/self-hosted-voice-ai-pipeline-eks-karpenter-livekit) |

**Cold-start and model-load times (table-ready)**

| Setting | Model / GPU | Time | Type | Source |
|---|---|---|---|---|
| EKS, fresh g5 node | Llama 3.1 8B AWQ, A10G | 3-5 min to load weights | [I] | [WebRTC.ventures](https://webrtc.ventures/2026/09/self-hosted-voice-ai-pipeline-eks-karpenter-livekit) |
| Self-managed | Gemma 4 31B, B200, vLLM fork | 9 min; 2-5 min with compile cache on a persisted volume | [I] | [Mallow](https://engineering.mallow.fr/blog/posts/serving-gemma-4) |
| Benchmark host | Qwen3.8-27B, H100 | Server start-up 163.6 s (vLLM), 167.2 s (SGLang) | [I] | [ZenML](https://www.zenml.io/benchmarks/sglang-vs-vllm) |
| RunPod serverless | Qwen2.5-7B, RTX 4090, vLLM | Full cold start 98 s (download) / 68 s (network volume); brand-new endpoints 110-187 s (4090), **450 s (L40S), 591 s (H100 SXM)**; FlashBoot resumes in ~1 s only when a paused container still exists (3 of 8 tries) | [V], self-critical | [RunPod benchmark, 24 Nov 2026](https://www.runpod.io/blog/benchmark-serverless-endpoint-choose-gpu) |
| Modal | vLLM (model not in extract) | 102.7 s download / 87.0 s from Volume / **5.0 s from GPU memory snapshot** (median of 5) | [I], small repo | [modal-vllm-cold-start](https://github.com/highlyavailable/modal-vllm-cold-start) |
| gepard-vllm | Gepard | ~60 s first launch (compile + CUDA graph capture), ~25 s warm; plus model download on first run | [V] | [gepard-vllm README](https://github.com/nineninesix-ai/gepard-vllm) |
| Baseten | Any | Phases: acquire node → pull image → pull weights (>2 GB/s from node NVMe / peer cache) → load model; claims 2-3x faster cold starts from its delivery network | [V] | [Baseten startup times](https://docs.baseten.co/deployment/autoscaling/startup-times); [Baseten + Gradium](https://www.baseten.co/blog/delivering-fast-real-time-text-to-speech-with-gradium) |
| Cerebrium | Any | Claims containers scale in 1-3 s and "extremely low cold start times (2 seconds)"; model load is additional (Tensorizer ~2 GB/s) | [V] | [Cerebrium pricing FAQ](https://cerebrium.ai/pricing); [faster cold starts](https://cerebrium.ai/docs/performance/faster-cold-starts) |

**Alternatives to plain Kubernetes + KEDA**

| Option | When it is worth it | Source |
|---|---|---|
| KServe (`LLMInferenceService`, llm-d based) | You already run Kubernetes as a platform and want declarative LLM lifecycle, KV-cache-aware routing, prefill/decode separation; more components to operate | [GyanAangan](https://gyanaangan.in/blog/autoscaling-llms-on-kubernetes-in-2026-kserve-vs-ray-serve-vs-bentoml); [Ajay Kumar](https://ajayk.sh/blog/model-serving-triton-bentoml-ray-serve-2026) |
| Ray Serve (KubeRay) | The serving app has real Python logic or multi-model composition; brings its own replica autoscaler and control plane | same |
| BentoML | You want reproducible packaging of a custom model service; on self-managed Kubernetes you still supply Deployment, ingress and scaling | same |
| vLLM production-stack | LLM-only fleet on vLLM: router, KEDA, Prometheus stack and LoRA in one chart | [production-stack helm README](https://github.com/vllm-project/production-stack/blob/main/helm/README.md) |

### Inferences
- Two autoscaling loops are needed and both must be slow to scale in: bot pods on active sessions (drain 10+ min), model pods on in-flight/queue per replica (cool-down ≥5-6 min, because a replacement takes 2-10 min to become ready). Scale-out must trigger before any queue forms, since queued LLM requests are caller-audible.
- With multi-minute model starts, burst capacity has to come from somewhere else during scale-out: head-room replicas, a snapshot-capable serverless tier, or failover to a hosted API (§9).
- Rolling a new model or engine version should surge a new replica to Ready (after a warm-up request) before removing an old one, and the bot tier should pin a call to one model version for its lifetime. No source read describes this for voice; it follows from the startup times and from Mallow's note that prompt-cache state is per replica.
- Readiness on `/health_generate` exercises generation, which also acts as a minimal warm-up check; a real warm-up should still send the production system prompt once so the prefix cache is populated.

### Gaps
- No measured Karpenter GPU node provisioning time was found (sources say "several minutes" without data).
- NVIDIA GPU Operator current version and any voice-specific guidance not verified.
- No published multi-region design for a self-hosted open voice stack; only vendor statements (Baseten runs one Kubernetes workload plane per region; Cerebrium has multi-region volumes).
- No published warm-pool design (e.g. paused nodes, EC2 warm pools) for voice model tiers.

---

## 8. Where to run: prices, cold starts, regions, reference deployments

### Takeaway
On-demand H100s cluster at $4.3-4.6/h on neoclouds and serverless platforms and $6.9-12.3/h on hyperscalers; L40S runs $1.1-3.3/h. India has in-country GPUs from E2E Networks (L4 ₹49/h, L40S ₹102/h, H100 ₹379/h ex-GST) and from all three hyperscalers at a premium. GPU list prices are rising (H100 index up 41% year on year), and trackers disagree on several prices.

### Cited Findings

**On-demand GPU price per GPU-hour (USD unless marked; read 18-25 Dec 2026)**

| Provider | Type | L4 24 GB | A10/A10G 24 GB | L40S 48 GB | RTX 4090 / 5090 | H100 80 GB | H200 | B200 | Notes | Source |
|---|---|---|---|---|---|---|---|---|---|---|
| Modal | Serverless, per-second | ~0.80 [2nd, conflicting] | ~1.10 [2nd, conflicting] | 1.99 | — | **4.29** ($0.001192/s) | 4.99 | 7.49 | Official page read for H100/H200/B200/RTX PRO 6000 ($3.39)/A100-80 ($2.69). A tracker dated 11 Nov shows H100 $3.95, so Modal's prices rose | [Modal pricing](https://modal.com/pricing); [Neoxis](https://neoxis.ai/blog/cloud-gpu-providers-compared/); [Metarix](https://metarix.io/cloud-gpu-pricing) |
| Cerebrium | Serverless, per-second (CPU and RAM billed separately) | 0.80 ($0.000222/s) | 1.10 | 1.95 | — | **3.40** ($0.000944/s) | 4.20 | 6.01 | RTX PRO 6000 $2.50; T4 $0.59 | [Cerebrium pricing](https://cerebrium.ai/pricing) |
| Baseten | Dedicated deployments, per-minute | 0.85 | 1.21 | — | — | **6.50** (H100 MIG half: 3.75) | — | 9.98 | Third-party pages citing Baseten's price list; T4 $0.63, A100 $4.00 | [markaicode](https://markaicode.com/pricing/baseten-pricing/) [2nd]; [Baseten pricing](https://www.baseten.co/pricing) |
| RunPod | Pods (Secure Cloud), per-second; serverless separate | — | — | 1.09 | 0.89 / 1.39 | **4.39** SXM (2.89 PCIe) | 5.29 | 8.99 | Serverless ranges $0.58/h (16 GB) to $13.99/h (B300) | [PromptWork HQ](https://promptworkhq.com/blog/cloud-gpu-rental-pricing-december-2026-lambda-runpod-coreweave-modal-vast-ai-h100-b200); [RunPod serverless](https://www.runpod.io/product/serverless) |
| Lambda | Rented | — | — | — | — | 4.59 (8x) / 4.89 (1x); PCIe 3.79 | not listed | 7.69 (8x) / 7.99 (1x) | Zero egress | [PromptWork HQ](https://promptworkhq.com/blog/cloud-gpu-rental-pricing-december-2026-lambda-runpod-coreweave-modal-vast-ai-h100-b200); [Every Megawatt](https://everymegawatt.com/gpu-prices) |
| Nebius | Rented | — | — | 1.55 | — | 4.50 | 5.40 | 8.50 | Announced 17 Dec 2026 it is moving from fixed pay-as-you-go to floating "live pricing" | [Nebius pricing docs](https://docs.nebius.com/compute/resources/pricing); [Every Megawatt](https://everymegawatt.com/gpu-prices) |
| Crusoe | Rented | — | — | 1.50 | — | 4.50 per trackers; **6.30 on Crusoe's own page extract** | 5.40 vs 7.50 | 8.50 vs 10.20 | **Conflict** between trackers ("verified Dec 18") and the provider page as extracted; re-check | [Taipei Ledger](https://taipeiledger.com/gpu); [Crusoe pricing](https://www.crusoe.ai/cloud/pricing) |
| CoreWeave | Rented (8-GPU nodes) | — | — | 3.30 | — | 8.07 (spot 2.78) | 8.14 | 14.38 | Up to 60% reserved discounts | [Every Megawatt](https://everymegawatt.com/gpu-prices) |
| Together AI | GPU clusters / dedicated | — | — | — | — | 3.99 | 5.99 | 9.29 | Metarix shows H100 $5.49 (conflict) | [GoMining](https://gomining.com/blog/gpu-rental-prices); [Metarix](https://metarix.io/cloud-gpu-pricing) |
| Vast.ai | Marketplace | — | — | — | 0.07-0.45 / 0.39-0.64 (from / median) | 1.60 / 2.36 | 3.55 / 4.21 | 7.50 / 7.56 | Marketplace hosts; reliability varies | [PromptWork HQ](https://promptworkhq.com/blog/cloud-gpu-rental-pricing-december-2026-lambda-runpod-coreweave-modal-vast-ai-h100-b200) |
| AWS (US) | Hyperscaler | 0.80 (g6.xlarge, us-east-1) | not captured for US | 1.86 (g6e.xlarge) | — | 6.88 (p5.4xlarge, 1x H100) | 7.91 | 14.24 | | [DoiT g6.xlarge](https://www.doit.com/compute/spot/us-east-1/g6.xlarge); [Holori g6e.xlarge](https://calculator.holori.com/aws/ec2/g6e.xlarge/us-east-1); [TensorCore](https://tensorcore.si/gpu-cloud-pricing); [Taipei Ledger](https://taipeiledger.com/gpu) |
| Azure (US) | Hyperscaler | — | — | — | — | 6.98 (NC H100 NVL) / 12.29 (SXM) | — | — | | [Taipei Ledger](https://taipeiledger.com/gpu); [TensorCore](https://tensorcore.si/gpu-cloud-pricing) |
| Google Cloud (US) | Hyperscaler | — | — | — | — | 11.06 | 10.60 | not on demand | RTX PRO 6000 (G4) $4.50 | [Taipei Ledger](https://taipeiledger.com/gpu); [GoMining](https://gomining.com/blog/gpu-rental-prices) |

**India (in-country) on-demand prices**

| Provider | Locations | L4 | L40S | A100 80 | H100 | H200 | B200 | Notes | Source |
|---|---|---|---|---|---|---|---|---|---|
| E2E Networks | Delhi NCR, Chennai | ₹49 | ₹102 | ₹189 | ₹379.05 | ₹502.55 (another E2E page shows ₹470) | ₹759.05 | INR billing, excludes 18% GST; RTX PRO 6000 ₹236.55; T4 ₹30 | [E2E GPU cloud](https://www.e2enetworks.com/gpu-cloud); [E2E pricing](https://www.e2enetworks.com/pricing?sa=X); [GPU Desk](https://gpudesk.in/offers) |
| Yotta Shakti Cloud | Navi Mumbai, Greater Noida | — | ₹137 (one tracker) vs $3.25 (another) | — | ₹356 (one tracker) vs $6.42 (another); 1-month reserved ₹634.84 incl. GST | — | ₹473 bare metal | **Trackers disagree by ~1.8x**; read shakticloud.ai/pricing directly | [TechPlained](https://www.techplained.com/gpu-cloud-india); [ComputePrices](https://computeprices.com/providers/yotta-shakti-cloud); [GPU Desk](https://gpudesk.in/offers) |
| JarvisLabs (India rates) | India | — | — | ₹140.94 | ₹330.48 | ₹434.97 | — | | [TechPlained](https://www.techplained.com/gpu-cloud-india) |
| Cyfuture AI | India | — | ₹124 | ₹198 | ₹329 | — | — | | [TechPlained](https://www.techplained.com/gpu-cloud-india) |
| AWS Mumbai (ap-south-1) / Hyderabad (ap-south-2) | India | T4 g4dn ~$0.74 | g6e available; only g6e.8xlarge ($5.44/h, 1 GPU) captured | — | p5 $8.256/GPU-h (Mumbai) | p5en $9.49/GPU-h | p6-b200 $20.08/GPU-h (both regions) | g5.xlarge (A10G) ~$1.06 in Mumbai per one blog, "limited" | [TechPlained](https://www.techplained.com/gpu-cloud-india); [GPU Desk](https://gpudesk.in/offers); [Cloudfy](https://www.cloudfysystems.com/blog/best-gpu-cloud-providers-india-2026) |
| Azure Central India (Pune) | India | — | — | — | NC40ads H100 v5 $9.772/h | — | — | | [TechPlained](https://www.techplained.com/gpu-cloud-india) |
| Google Cloud Mumbai (asia-south1) / Delhi (asia-south2) | India | G2 (L4) in Mumbai | — | — | A3 Edge (H100) Mumbai zone c | A3 Ultra (H200) Mumbai b, Delhi c | — | G4 (RTX PRO 6000) in both; prices not captured | [GCP GPU locations](https://docs.cloud.google.com/compute/docs/regions-zones/gpu-regions-zones) |
| IndiaAI compute portal (subsidised, eligibility-limited) | India | — | ₹67.50 | ₹135.90 | ₹153 | ₹140 | ₹290.70 | Government programme rates | [Marketcalls](https://www.marketcalls.in/llm-models/indiaai-gpu-tender-fifth-extension-compute-costs.html) |

**Add-on and trend facts**
- NVAIE adds about **$1 per GPU-hour** (cloud marketplace) on any GPU running a NIM in production — [NVAIE pricing](https://docs.nvidia.com/ai-enterprise/planning-resource/licensing-guide/latest/pricing.html).
- H100 SXM on-demand at GPU clouds typically $4.50/h on 25 Dec 2026, **up 41.1% over a year** — [Taipei Ledger](https://taipeiledger.com/gpu). RunPod multi-GPU cluster prices rose 10-12.5% on 15 Dec 2026 — [Every Megawatt](https://everymegawatt.com/gpu-prices).

**Platform behaviour and voice reference deployments**

| Platform | Cold-start behaviour | Region / co-location | Published Pipecat / LiveKit reference | Source |
|---|---|---|---|---|
| Modal | GPU memory snapshots restored a vLLM server in ~5 s vs ~87-103 s cold [I]; billed per second while executing; region pinning and non-preemptible runs carry price multipliers | Pin services to one region; Tunnels bypass request routing | Pipecat + open models at ~1 s (Nov 2025); Daily/NVIDIA repo deploys "scalably for multi-user workloads" on Modal; sticky sessions (Oct 2026, earlier notes) | [modal-vllm-cold-start](https://github.com/highlyavailable/modal-vllm-cold-start); [Modal blog](https://modal.com/blog/low-latency-voice-bot); [Daily](https://www.daily.co/blog/building-voice-agents-with-nvidia-open-models) |
| Baseten | Startup phases documented; weights cached on node NVMe and peers; claims 2-3x faster cold starts | Dedicated deployments in one region; self-hosted workload plane in your AWS/GCP/OCI account (Enterprise) | **Voice Agent Stack** (16 Nov 2026): Pipecat-based orchestrator co-located with models; Speechify case: ASR, LLM and TTS in one facility, "~1-2 ms same-region hop" each. Pipecat has `BasetenLLMService` at `/home/user/pipecat/src/pipecat/services/baseten/llm.py` | [Baseten startup times](https://docs.baseten.co/deployment/autoscaling/startup-times); [Voice Agent Stack](https://www.baseten.co/blog/introducing-the-baseten-voice-agent-stack); [Speechify case](https://www.baseten.co/resources/customers/how-speechifyai-built-its-voice-agent-pipeline); [self-hosted](https://docs.baseten.co/hosting-options/self-hosted) |
| Cerebrium | Claims 1-3 s container scaling; `min_replicas`, `scaling_buffer`, `cooldown` controls | Multi-region deployments with per-region caches | Listed as a deployment platform in Pipecat docs; tutorials for Pipecat + self-hosted vLLM and Pipecat + Twilio | [Cerebrium pricing](https://cerebrium.ai/pricing); [faster cold starts](https://cerebrium.ai/docs/performance/faster-cold-starts); [Pipecat docs](https://docs.pipecat.ai/pipecat/deployment/platforms/cerebrium); [Cerebrium voice tutorial](https://docs.cerebrium.ai/v4/examples/realtime-voice-agents) |
| RunPod serverless | "Sub-200 ms" FlashBoot applies only to resuming a paused container; true cold starts 68 s to ~10 min by GPU; "active workers" remove cold starts at full hourly cost; default idle timeout 5 s | Not verified | None found for Pipecat/LiveKit model tiers | [RunPod benchmark](https://www.runpod.io/blog/benchmark-serverless-endpoint-choose-gpu); [endpoint settings](https://docs.runpod.io/serverless/endpoints/endpoint-configurations) |
| Fal serverless | Not verified | Regions: US West/Central/East, EU North/West only (**no India or Asia**) | None found | [Fal regions](https://fal.ai/docs/documentation/serverless/regions) |
| Together dedicated | Not verified | Not verified | None found | — |
| EKS + Karpenter | 3-5 min model load on a fresh node | Single AZ, pod affinity | LiveKit Agents reference with vLLM + Speaches | [WebRTC.ventures](https://webrtc.ventures/2026/09/self-hosted-voice-ai-pipeline-eks-karpenter-livekit) |

### Inferences
- For an India-hosted stack the realistic options are E2E Networks (cheapest in-country, INR billing) or a hyperscaler India region (2-2.5x the US neocloud H100 price). No serverless GPU platform with a verified India region was found, so serverless model tiers imply an overseas hop (Mumbai to Singapore or further) unless Cerebrium or Modal offer one (not verified).
- Per-second serverless platforms are priced at or below neocloud on-demand for H100/B200 in December 2026 (Cerebrium $3.40, Modal $4.29 vs $4.39-4.59), so for a model tier with a warm minimum the choice between them is about cold-start tooling, networking control and region, not hourly price.
- Any price in this table should be re-read before use: three provider rows have tracker conflicts and one provider (Nebius) changed its pricing model eight days before this note.

### Gaps
- L4 / A10G / L40S prices on GCP, Azure and several neoclouds not captured. AWS Mumbai prices for small g6/g6e sizes not captured. Modal small-GPU prices only from third parties with conflicting values.
- India region availability on Modal, Cerebrium, Baseten and RunPod not verified.
- No published Pipecat or LiveKit reference deployment on an Indian cloud (E2E, Yotta) was found.
- Together dedicated endpoint behaviour, and Lambda/CoreWeave/Crusoe voice references, not found.

---

## 9. Networking

### Takeaway
Keep the bot, ASR, LLM and TTS in one zone (1-2 ms per hop), keep connections open, and put the media/SIP edge on hosts with public IPs and UDP. A remote orchestrator, even with co-located models, costs hundreds of milliseconds per turn.

### Cited Findings
- Same-region, same-facility hops are ~1-2 ms each; "a remote orchestrator still adds 100s of milliseconds of network round trips per turn" — [Baseten Speechify case](https://www.baseten.co/resources/customers/how-speechifyai-built-its-voice-agent-pipeline); [Baseten Voice Agent Stack](https://www.baseten.co/blog/introducing-the-baseten-voice-agent-stack) [V]. ~1 ms per in-cluster hop on EKS — [WebRTC.ventures](https://webrtc.ventures/2026/09/self-hosted-voice-ai-pipeline-eks-karpenter-livekit).
- HTTP keep-alive to the LLM server saved 80 ms on a subset of calls; cancelling a streaming request over HTTP/1.1 (which barge-in does) closes the connection, so the next request pays a new handshake; client-side tokenisation saved 50 ms on SGLang and nothing on vLLM — [Mallow](https://engineering.mallow.fr/blog/posts/serving-gemma-4).
- Pipecat's NVIDIA STT service sets gRPC keep-alive interval 5 s and timeout 30 s and runs a keep-alive task that sends silence — `/home/user/pipecat/src/pipecat/services/nvidia/stt.py` (lines 347-348, 485, 604). Pipecat's Cartesia TTS code notes the Cartesia WebSocket times out after 5 minutes of inactivity — `/home/user/pipecat/src/pipecat/services/cartesia/tts.py` (line 732); whether `gepard-vllm` has the same idle timeout is not documented.
- LiveKit server ports: 443 (HTTPS and TURN/TLS), 80 (TLS issuance), 7881/TCP (WebRTC over TCP), 3478/UDP (TURN), 50000-60000/UDP (WebRTC media); TURN/TLS must be on 443 if there is no load balancer; TURN/UDP on 443 helps where firewalls allow QUIC — [LiveKit VM docs](https://docs.livekit.io/transport/self-hosting/vm); [LiveKit deployment docs](https://docs.livekit.io/transport/self-hosting/deployment).
- LiveKit on Kubernetes needs host networking (one LiveKit pod per node) and "does not support deployment to serverless and/or private clusters" because extra NAT layers break WebRTC — [LiveKit Kubernetes docs](https://docs.livekit.io/transport/self-hosting/kubernetes).
- LiveKit SIP: signalling port 5060 and RTP 10000-20000 "must be accessible from the Internet"; needs Redis — [LiveKit SIP server docs](https://docs.livekit.io/transport/self-hosting/sip-server).
- Modal reference serves STT/TTS over WebSocket through Tunnels and vLLM over HTTP through a Tunnel for persistent low-latency connections — [Modal](https://modal.com/blog/low-latency-voice-bot).
- Gepard server: no authentication on any route and open voice-clone/delete endpoints; must sit behind a gateway on a private network — [gepard-vllm README](https://github.com/nineninesix-ai/gepard-vllm).

### Inferences
- Barge-in cancels the in-flight LLM stream on every interruption, so with HTTP/1.1 the bot will re-handshake often; use HTTP/2 or a connection pool with spare warm connections between bot pods and the LLM service (in-cluster, plaintext or mesh mTLS).
- Per-call WebSocket (Gepard) and gRPC (Riva) streams are long-lived, so Kubernetes Services balance them per connection, not per request. Scale-out does not rebalance existing calls; new replicas only take new calls.
- The media edge (LiveKit, LiveKit SIP, TURN) belongs on a small set of public-IP nodes or VMs outside the autoscaled private tier, consistent with the earlier notes' MiraiMinds lesson.

### Gaps
- No measurement of gRPC vs WebSocket overhead for ASR/TTS streaming inside a cluster.
- `gepard-vllm` WebSocket idle timeout, ping behaviour and maximum connections per process are undocumented.

---

## 10. Reliability: failover, admission control, health and load testing

### Takeaway
The local Pipecat checkout has a built-in service switcher with an automatic failover strategy, but it fails over only when a service is marked unusable, not when a self-hosted server is merely slow or saturated. Overflow to a hosted API therefore needs an explicit trigger (time-out or admission signal) written by the application.

### Cited Findings

**Pipecat failover features in the local checkout (file paths)**

| Feature | Location | Behaviour |
|---|---|---|
| `ServiceSwitcher` | `/home/user/pipecat/src/pipecat/pipeline/service_switcher.py` (line 247) | A `ParallelPipeline` that routes frames to one active service at a time; works for STT, LLM or TTS services |
| `ServiceSwitcherStrategyManual` | same file (line 148) | Switch on a `ManuallySwitchServiceFrame`; first service in the list is active initially |
| `ServiceSwitcherStrategyFailover` | same file (line 180) | Automatic: on a non-fatal `ErrorFrame` from the active service **whose processor is no longer usable** (`is_usable=False`), moves to the next usable service in list order, wrapping around. "Errors the service can carry on from are left alone." Recovery is left to the app via `on_service_switched` |
| `LLMSwitcher` | `/home/user/pipecat/src/pipecat/pipeline/llm_switcher.py` (line 24) | LLM-specific switcher |
| Usability API | `/home/user/pipecat/src/pipecat/processors/frame_processor.py` (`is_usable` ~line 320, `set_usable` ~line 339, event `on_usable_changed`) | A processor becomes unusable through a permanent error category or `push_error(..., force_treat_as_permanent=True)`; `set_usable(True)` brings it back |
| `ProcessorUnusablePolicy` | `/home/user/pipecat/src/pipecat/pipeline/worker.py` (line 152) | `CONTINUE` (report and keep running, so the app can fail over), `END`, `CANCEL` |
| LLM time-out retry | `/home/user/pipecat/src/pipecat/services/openai/base_llm.py` (lines 162-163, 336-344, 616) | `retry_on_timeout` (default False) re-issues the request once if no output arrives within `retry_timeout_secs` (default 5.0 s); raises `on_completion_timeout` and pushes an error on time-out |
| Switch frames | `/home/user/pipecat/src/pipecat/frames/frames.py` (`ServiceSwitcherFrame` line 2514, `ServiceSwitcherRequestMetadataFrame` line 1775) | Control frames for switching |
| Examples and tests | `/home/user/pipecat/examples/features/features-service-switcher.py`, `/home/user/pipecat/examples/features/features-processor-usable.py`, `/home/user/pipecat/examples/flows/python/llm_switching.py`, `/home/user/pipecat/tests/test_llm_switcher.py` | Example uses `LLMSwitcher` and `ServiceSwitcher` with `ManuallySwitchServiceFrame` |
| Upstream docs | — | Docs describe the same failover strategy and recovery with `set_usable(True)` | [Pipecat service switcher docs](https://docs.pipecat.ai/api-reference/server/utilities/service-switchers/service-switcher.md) |

**Other reliability findings**
- LiveKit Agents documents fallback strategies as a framework feature (page title seen in search results only, content not read) — [LiveKit fallback strategies](https://docs.livekit.io/agents/logic/fallback-strategies.md).
- Admission control from measured p95: "Benchmark several concurrency levels with varied caller audio and a cold cache. Set admission control from the measured p95" (earlier notes, Flixzone). An open ASR engine ships "admission control when the GPU is saturated" — [nemotron-asr-engine](https://github.com/Trung-Rei/nemotron-asr-engine).
- vLLM exposes `vllm:num_requests_waiting_by_reason` with a `capacity` label, which distinguishes queueing for capacity from other deferrals — [vLLM metrics](https://docs.vllm.ai/en/latest/usage/metrics.html).
- KEDA `fallback` in the production-stack chart sets a fixed replica count when the metrics scaler fails (example: after 3 failures go to 2 replicas) — [values.yaml](https://github.com/vllm-project/production-stack/blob/main/helm/values.yaml).
- Health endpoints: vLLM `/health` (process and model loaded) and `/health_generate` (does a generation) — [vLLM Kubernetes docs](https://docs.vllm.ai/en/stable/deployment/k8s); Gepard `GET /health` returns `tts_initialized` and `voice_store` — [gepard-vllm README](https://github.com/nineninesix-ai/gepard-vllm).
- A status-page example of the failure to guard against: ElevenLabs' own TTS ran slower than real time under EU load in Nov 2026 (report, line 30).

**Load-testing tools (table-ready)**

| Tool | Tests | Notes | Source |
|---|---|---|---|
| `lk perf agent-load-test` (LiveKit CLI) | Whole agent over LiveKit rooms | Opens rooms, dispatches the agent, plays the agent's speech back to simulate a user, reports dispatch time and join delay | [LiveKit CLI perf docs](https://docs.livekit.io/reference/developer-tools/livekit-cli/perf) |
| NVIDIA blueprint `scaling-perf` | Whole voice agent over WebSocket | Synthetic clients play a WAV as the user and record per-turn latency; sweeps concurrency levels. Built for the Pipecat-based blueprint | [scaling-perf README](https://github.com/NVIDIA-AI-Blueprints/nemotron-voice-agent/blob/main/benchmarking_tools/scaling-perf/README.md) |
| `vllm bench serve` | LLM tier | `--max-concurrency`; TTFT ≈ server queue time + server TTFT + frontend/network overhead | [vLLM bench docs](https://docs.vllm.ai/en/stable/cli/bench/serve); [benchmark CLI](https://docs.vllm.ai/en/latest/benchmarking/cli) |
| AIPerf 0.13.0 | LLM tier | Used for the Softcery voice-prompt sweep (100 requests per step, p90 TTFT) | [Softcery](https://softcery.com/lab/open-llm-for-a-voice-agent-on-rtx-3090-and-rtx-5090) |
| GuideLLM | LLM tier | Holds exactly N requests in flight per level | [TrueFoundry](https://www.truefoundry.com/blog/vllm-benchmark) |
| `gepard-vllm/bench` | TTS tier | Reports TTFB, RTF, xRT per concurrency; only counts a run if all requests succeed | [BENCHMARKING.md](https://github.com/nineninesix-ai/gepard-vllm/blob/main/bench/BENCHMARKING.md) |
| Pipecat evals | Behaviour of one bot or a suite in parallel (`pipecat eval suite`, per-entry `concurrency:`) | In the local tree under `/home/user/pipecat/src/pipecat/evals/`; a behavioural harness, not documented as a load generator | `/home/user/pipecat/AGENTS.md` |
| Vendor-built end-to-end load tool | WebRTC, SIP and chat agents with personas | Internal tool, not released; shows the method (hold N real calls, per-turn latency, Erlang sizing) | [Scicom](https://scicom.app/newsroom/how-we-size-voice-agents) |

### Inferences
- Capacity exhaustion on a self-hosted vLLM server shows up as queueing (rising TTFT), not as an error, so `ServiceSwitcherStrategyFailover` will not fire on its own. To overflow to a hosted API the application must turn slowness into a switch: for example handle `on_completion_timeout` (with a `retry_timeout_secs` well under 5 s) and push a `ManuallySwitchServiceFrame`, or subclass the failover strategy's `handle_error`, or decide at call admission which LLM endpoint a new call gets based on the model tier's in-flight count. This is a design reading of the code, not a documented recipe.
- Per-call admission is the cleaner control: the router that starts a bot checks model-tier head-room (in-flight requests per replica vs the measured cap) and either assigns the self-hosted endpoints, assigns hosted fallbacks for that whole call, or rejects/queues the call. Mid-call switching then remains only for hard failures.
- A fallback LLM must be prompt- and tool-compatible; the switcher forwards settings updates to inactive services (see `ServiceSwitcher` docstring) but voice, prompt format and tool schemas still need testing on both paths.
- Load tests should hold concurrent calls for several minutes: Mallow reports a 3-minute run suggested twice the capacity that 5- and 10-minute runs confirmed.

### Gaps
- No published example of Pipecat overflow from a self-hosted model to a hosted API under load.
- No open-source tool was found that load-tests a Pipecat bot over SIP/PSTN end to end; commercial vendors (earlier notes) cover this.
- LiveKit fallback adapter details not read.

---

## 11. Remaining gaps (for the report writer)

| # | Gap | Why it matters | What would close it |
|---|---|---|---|
| 1 | No LLM-tier voice sizing on **L4** or **RTX 4090**, and only 8B evidence on A10G | The user asked for these GPU types; nothing published supports a number | Run a Softcery-style sweep (voice prompts, p90 TTFT, 1-64 in flight) on the target card |
| 2 | No stock-vLLM TTFT curve for **Gemma 4 31B on L40S / H100**; the H100 and B200 points are from one team's fork | The reference stack's main LLM on the most likely rental GPUs | Same sweep on vLLM 0.35 with the official Gemma 4 recipe |
| 3 | Requests-in-flight cannot be converted to concurrent calls | No source publishes LLM duty cycle per call | Measure from own call traces (share of call time with an LLM request open) |
| 4 | Gepard has no measured capacity on any GPU except a 96 GB RTX PRO 6000, and no sweep points between 1 and 128 streams | TTS tier sizing and whether it can share a GPU | Run `gepard-vllm/bench` at 1-64 on the target GPU with reduced memory fraction |
| 5 | No load test of ASR + LLM + TTS co-resident on one GPU with open models | Decides one-GPU vs multi-GPU starter topology | Own test; MPS vs plain co-residency on L40S |
| 6 | NIM/Riva Nemotron ASR per-GPU tables: only the B200 label was captured | Streams per L4/A10G/L40S under the licensed server | Read the full NIM performance page per GPU |
| 7 | Nemotron ASR weight licence: "NVIDIA Open Model License" (report) vs "OpenMDW-1.1" (third-party README) | Legal review item | Read the Hugging Face model card |
| 8 | Price conflicts: Crusoe (page vs trackers), Yotta (₹356 vs ~$6.4), Together H100, E2E H200, Modal small GPUs | Cost model inputs | Read each provider page on the day of use |
| 9 | India: no serverless GPU region verified; no Pipecat/LiveKit reference on E2E or Yotta; hyperscaler India prices for small GPUs not captured | In-country latency and residency | Check Modal/Cerebrium/Baseten region lists; price g6/g6e in ap-south-1 |
| 10 | No measured Karpenter GPU node provisioning time; no warm-pool design for voice; no multi-region open-stack write-up | Scale-out time and DR design | Measure on target cloud |
| 11 | Pipecat overflow-to-hosted under saturation is not a built-in behaviour | Reliability claim in the report must not overstate the switcher | Prototype the time-out-to-switch path and test it |
| 12 | Versions not re-checked: Ray, BentoML, GPU Operator, llama.cpp; TensorRT-LLM and NIM-LLM tool calling for Gemma 4/Qwen3.8 | Table completeness | Read release pages |
| 13 | Most sizing sources are single-team or vendor measurements with different prompts, percentiles and engine versions | Numbers are not directly comparable | Present them as ranges with their conditions, as in §5 |
