# Liquid AI LFM2.5-230M: Model/Core replacement evaluation

**HUMAN_ACCEPTED** for the exact measured deployment. No model classification, general-purpose readiness finding or serving recommendation.

## Model/Core — capability outcomes

**16 PASS / 43 FAIL / 0 BUDGET_LIMITED across 59 capability identities.** Two separate scientific performance workloads completed; total finalized identities: 61. Core Coding 2/5, structured output 0/2, and scored tool use 0/3. The native Pythonic interface passed technical tool invocation and result-continuation qualification; that is not scored tool capability.

The prospective Advanced priority was Long Context → Reasoning → Tool Use → Coding. All four sections were `NOT_ELIGIBLE` under `capability-witness/2`. No Advanced requests were dispatched, so no Advanced score exists.

## Practical Context — measured prompt geometry

`practical-context/3`: **0 PASS / 8 FAIL / 0 BUDGET_LIMITED**. There was no passing Practical Context frontier, not a measured maximum of zero. The range below is rendered input, not the configured 16,384-token capacity. Each request reserved 4,096 output tokens.

| Workload and seed | Target tokens | Rendered tokens | Outcome |
|---|---:|---:|---|
| Family A · 314159 | 3,072 | 3,046 | FAIL |
| Family A · 42 | 3,072 | 3,054 | FAIL |
| Family A · 314159 | 4,096 | 4,065 | FAIL |
| Family A · 42 | 4,096 | 4,065 | FAIL |
| Family A · 314159 | 8,192 | 8,142 | FAIL |
| Family A · 42 | 8,192 | 8,139 | FAIL |
| Multi-Document · 42 | 6,144 | 6,088 | FAIL |
| Multi-Document · 42 | 8,192 | 8,159 | FAIL |

## Performance — separate measurements

| Scientific workload | Completed | Rendered / emitted tokens | Median native decode (tok/s) | Median native prefill (tok/s) | Median client TTFT (ms) | Median end-to-end (ms) |
|---|---:|---:|---:|---:|---:|---:|
| Short | 3/3 | 27 / 8 | 631.940 | 4,792.332 | 14.327 | 20.033 |
| Substantial | 3/3 | 3,928 / 8 | 707.285 | 38,363.871 | 110.990 | 121.035 |

Each workload used cache-disabled streams; zero prompt reuse is not proof of a cold start. Native decode rates for eight-token completions are not sustained-generation or end-to-end throughput. These are not the dedicated LocalMaxxing measurements.

## Deployment-specific limitations

**Operational completion:** 68/68 generation exchanges completed, with zero technical interruptions or zero-response deadlines. The denominator includes 61 finalized identities plus repeat and multi-call exchanges; these are not 68 distinct capability identities. Across those completed exchanges, median native decode and prefill were 720.307 and 16,152.293 tok/s, median time to first HTTP body byte was 51.904 ms, and median end-to-end duration was 51.922 ms. First body byte is not token TTFT. TTFT was observable only on the six scientific performance streams. Time to first semantically usable answer or tool invocation was unavailable. Successful delivery does not imply scientific correctness.

This separately finalized replacement followed a correction to the evaluation watchdog's log capture, not a runtime upgrade. A bounded matched diagnostic completed 4/4 requests with default caching and 4/4 with cache disabled, with measured reuse only in the default arm. Both cancellation paths and both successor requests completed. The earlier strict UTF-8 reader failure was confirmed; output-pipe backpressure is a plausible historical explanation, not proven causality. The last logged checkpoint restoration belonged to a successful request. These data do not establish a checkpoint defect, the need to disable caching, or indefinite endurance.

The separate interrupted predecessor completed 43/58 recorded generation exchanges. That historical denominator is not a controlled comparison with 68/68 here. The predecessor remains nonpublishable; no original outcome was imported and its zero-response deadlines do not establish reasoning-budget exhaustion.

The independently adjudicated `git-amend` rubric was FAIL (reviewer qualification 11/11). An independent scientific reviewer returned `PASS_WITH_LIMITATIONS` on supplied projections, not on raw files or an independent replay. Canonical operator replay separately verified all 61 identities. Human acceptance is recorded separately from both reviews.

## Tested deployment and provenance

- [Publisher source revision](https://huggingface.co/LiquidAI/LFM2.5-230M/tree/40cb2ad3b3044d5a41eee083a6103c8b523afa45) and [official BF16 GGUF](https://huggingface.co/LiquidAI/LFM2.5-230M-GGUF/tree/03502067c64ce32ac4fe87b0cec0310a1a13d3e9), 461,884,256 bytes; SHA-256 `9a47cffa8c86d071e4cdb2adf6861251fecd6191c226c88607a193a0d9cc5a38`. LFM Open License v1.0. Publication of measurements is not model redistribution or permission for commercial use.
- NVIDIA GeForce RTX 5070 / native CUDA; llama.cpp `b12556-50518b64c6f2191a116d2760042f106c4b3387d7`; 16,384 tokens configured, reasoning not configurable, no speculative decoding. Ordinary science used default request caching. Historical template revision `993b3020b9c56b21c3a75748dd7dc3d25f256c9b`; served SHA-256 `6d65c8804847ad74eea912dd7eca3dc1cf7a457b53a77f47d841a14121910963`.
- Profile `lfm2.5-230m-rtx5070-cuda-logdrain-replacement-not-configurable-2026-12-06`; revision `c3e8c5d8ffb9f800870a76e3fedd2a991319526f5c7d4907223e540c28a8a718`; baseline manifest SHA-256 `eaa69747fdf0128d4ab7d7a5a8356aaae25864380bbe1f744a0034708192b064`. [WELP v1.3.0](https://github.com/WumboLabs/welp/releases/tag/v1.3.0); [structured scientific export](website-publication.json).
- The existing [approved and verified LocalMaxxing benchmark](https://www.localmaxxing.com/en/models/LiquidAI/LFM2.5-230M-GGUF?run=cmxbtwpzm006nqm01me4qmdeo) remains a separate benchmark-only event with its original profile, artifact and engine, cache-disabled requests and distinct workload. Its report documented scientific status at the time of that benchmark publication. The accepted evaluation is this replacement; the benchmark was not rerun or reassigned.
