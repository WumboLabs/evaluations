# Thinking Machines Lab Inkling 2 Mini: Model/Core and partial Advanced Long Context

**HUMAN_ACCEPTED** for the exact GSQ-RCO Q2_K_XL deployment. No model classification, general-purpose readiness finding or serving recommendation.

## Model/Core — capability outcomes

**56 PASS / 2 FAIL / 1 BUDGET_LIMITED across 59 capability identities.** Both distinct scientific performance workloads completed, for 61 finalized Core identities. Core Coding 5/5, structured output 2/2 and scored tools 3/3. Stale-config diagnosis and strict extraction were scored failures. The false-premise case used all 4,096 completion tokens in reasoning without a visible answer. That was a generation budget limit, not a demonstrated incorrect final answer or an operational timeout.

## Practical Context — measured prompt geometry

`practical-context/3`: **8 PASS / 0 FAIL / 0 BUDGET_LIMITED**. Each workload reserved 4,096 output tokens. The largest passing rendered prompt was 8,175 tokens; the configured 16,384-token capacity is not a demonstrated useful-context maximum.

| Workload and seed | Target tokens | Rendered tokens | Outcome |
|---|---:|---:|---|
| Family A · 314159 | 3,072 | 3,048 | PASS |
| Family A · 42 | 3,072 | 3,050 | PASS |
| Family A · 314159 | 4,096 | 4,065 | PASS |
| Family A · 42 | 4,096 | 4,067 | PASS |
| Family A · 314159 | 8,192 | 8,160 | PASS |
| Family A · 42 | 8,192 | 8,175 | PASS |
| Multi-Document · 42 | 6,144 | 6,084 | PASS |
| Multi-Document · 42 | 8,192 | 8,165 | PASS |

## Advanced Long Context — outcomes

`long-context-advanced/1`: **COMPLETED_PARTIAL. Two PASS; one TECHNICAL_INFEASIBLE / NOT_RUN.** Retrieval passed at 9,216 rendered prompt tokens and synthesis passed at 9,271. Retention required 13,785 rendered prompt tokens plus 4,096 output reserve, 17,881 tokens total. That exceeds the configured 16,384 by 1,497. No retention generation was dispatched and no retention score exists. The prospective `capability-witness/2` order was Long Context → Reasoning → Tool Use → Coding. The other three were eligible but deferred under the one-section resource policy.

## Performance — separate measurements

| Scientific workload | Completed | Rendered / emitted tokens | Median native decode (tok/s) | Median native prefill (tok/s) | Median streaming TTFT (ms) | Median client end-to-end (ms) |
|---|---:|---:|---:|---:|---:|---:|
| Short | 3/3 | 32 / 47 | 108.154 | 287.501 | 146.566 | 543.867 |
| Substantial | 3/3 | 4,052 / 68 | 100.221 | 1,084.328 | 3,792.225 | 4,428.627 |

These scientific performance repeats are not the dedicated LocalMaxxing benchmark.

## Deployment-specific limitations

**Operational completion:** Core delivered 70/70 generation exchanges across 61 identities, including repeats and multi-call tasks. The Advanced section delivered 2/2 dispatched exchanges across three planned identities. No zero-response deadlines or operational interruptions were recorded. Completed-exchange median native decode/prefill: Core 109.128 / 443.384 tok/s; Advanced 101.004 / 1,183.305 tok/s. Core nonstreaming first HTTP body byte/end-to-end medians were 2,538.524 / 2,538.543 ms (64 requests). Core streaming TTFT/end-to-end medians were 1,980.209 / 2,496.192 ms (six requests). Advanced first HTTP body byte/end-to-end medians were 11,844.316 / 11,844.337 ms (two nonstreaming requests). First body byte is not token TTFT; time to first semantically usable answer or tool invocation was unavailable. Successful delivery does not imply correctness.

**Memory:** CUDA weights 8,444.07 MiB; CPU-mapped weights 883.41 MiB, not a measurement of resident host RAM. Global f16 KV 512 MiB, compact SWA f16 KV 200 MiB, recurrent state 3.66 MiB, CUDA compute buffer 50.83 MiB. Admission sampled up to 9,498 MiB on a device reporting 12,227 MiB capacity. Allocations and sampling do not predict continuous maximum memory or fit in unrestricted conditions. Full numerical parity between the original and converted weights was not established.

Four blinded rubric judgments were retained (three PASS, one FAIL; calibration 11/11). The independent scientific reviewer assessed supplied projections, not raw files or their own replay. The separate operator replay reconstructed 61 Core and two Advanced attempt-bearing identities and verified one terminal geometry record: 64 inventory identities examined, 63 with attempts. Owner acceptance is distinct from both reviews.

## Tested deployment and provenance

- [Thinking Machines Lab source revision](https://huggingface.co/thinkingmachines/Inkling-2-Mini/tree/fcd43a4241eb71e9f56f5f4d4bb125438cc613d9); [ISTA-DASLab GSQ-RCO Q2_K_XL evaluated file](https://huggingface.co/ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF/blob/f0da1097633dd7c2f5733e4077cff861be122245/Inkling-2-Mini-GSQ-RCO-Q2_K_XL.gguf), 9,792,516,224 bytes, SHA-256 `df264db473adf61660f1968726646a73599e295e882d6a120f675363bd8179e0`. Apache-2.0 with the [publisher Model Acceptable Use Policy](https://thinkingmachines.ai/model-acceptable-use-policy/) dated July 15, 2026. This is publication of measurements, not weight redistribution or permission for commercial or derivative use.
- NVIDIA GeForce RTX 5070 / native CUDA llama.cpp `b13024-2ed8d0971bdc7b488dd58d21fd6ce1a0dc2b5737`; 16,384 configured context; native high effort 0.9; Flash Attention enabled; compact f16 sliding-window KV; no speculation.
- Profile `inkling-2-mini-q2-rtx5070-cuda-on-2026-12-06`, revision `5345653f1402cdb8bb85c4ff2939b6527aba0010d3e018907d33fa8d199920d1`. Core manifest SHA-256 `8128d4c49164e4c05dc3c2fd0dfe099e5fbb9f726e97c7d468e4457d8b26c0ed`; Advanced manifest SHA-256 `c142d870beb667b010a949c4843360a1f432d9e9a406dff05ed27c8bc782bd0d`.
- Original scientific execution: [WELP v1.3.0](https://github.com/WumboLabs/welp/releases/tag/v1.3.0). Subsequent offline verification: [WELP v1.3.1](https://github.com/WumboLabs/welp/releases/tag/v1.3.1). The maintenance validator resolved the terminal geometry verification dependency without changing the original manifests, attempt records, witness decisions or scoring. [Structured scientific export](website-publication.json).
