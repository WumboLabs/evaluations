# MiniCPM5-15B-A2.5B: Model/Core and Advanced Long Context

**HUMAN_ACCEPTED** for this exact deployment and the listed sections only. No overall model classification or deployment recommendation.

## Model/Core — capability outcomes

55 PASS / 4 FAIL / 0 BUDGET_LIMITED across 59 capability identities; both separate performance workloads measured. Coverage: `COMPLETE`.

- `coding`: `DEFERRED`.
- `long-context`: `ADVANCE`.
- `reasoning`: `DEFERRED`.
- `tool-use`: `NOT_ELIGIBLE`.

## Practical Context — measured prompt geometry

8/8 Practical Context cases passed. Measured 99.023–99.577% of task-specific targets; largest rendered prompt 8,156 tokens. Configured 16,384 is not a useful-context default or maximum.

Occupancy is the full native render against each frozen target. Depths use the controlled span for family A and full render for Multi-Document.

| Unit | Target tokens | Rendered tokens | Occupancy | Marker depths (%) | Outcome |
|---|---:|---:|---:|---|---|
| `context-family-a-v3-3072-seed-314159` | 3,072 | 3,049 | 99.251% | 2.021, 25.041, 49.818, 74.892, 94.899 | PASS |
| `context-family-a-v3-3072-seed-42` | 3,072 | 3,059 | 99.577% | 2.014, 24.926, 49.950, 74.579, 94.718 | PASS |
| `context-family-a-v3-4096-seed-314159` | 4,096 | 4,071 | 99.390% | 2.004, 24.969, 49.938, 74.734, 94.853 | PASS |
| `context-family-a-v3-4096-seed-42` | 4,096 | 4,076 | 99.512% | 2.002, 24.963, 49.852, 74.716, 94.711 | PASS |
| `context-family-a-v3-8192-seed-314159` | 8,192 | 8,129 | 99.231% | 2.000, 24.991, 49.969, 74.960, 94.950 | PASS |
| `context-family-a-v3-8192-seed-42` | 8,192 | 8,132 | 99.268% | 2.012, 24.994, 50.000, 74.932, 94.964 | PASS |
| `context-multidocument-v3-6144-seed-42` | 6,144 | 6,084 | 99.023% | 5.983, 29.865, 43.918, 54.783, 67.965, 82.018, 92.916 | PASS |
| `context-multidocument-v3-8192-seed-42` | 8,192 | 8,156 | 99.561% | 6.020, 29.794, 43.747, 54.806, 67.656, 81.780, 92.692 | PASS |

## Performance — separate measurements

| Workload | Repeats | Median native prefill (tok/s) | Median native decode (tok/s) | Median streamed TTFT (s) |
|---|---:|---:|---:|---:|
| Short | 3 | 1,507.971 | 189.350 | 0.048583 |
| Substantial | 3 | 3,095.056 | 168.289 | 1.191130 |

The structured export retains every repeat, native inclusive usage, cache counters and streamed TTFT. Zero recorded prompt reuse is not a cold-start claim. Device memory is sampled; WELP workload-boundary host memory is unknown. These observations are not LocalMaxxing.

## Advanced Long Context — independent result

3 PASS / 0 FAIL / 0 BUDGET_LIMITED over three witness-selected tasks, `long-context-advanced/1`.

- `advanced-lc-retention-01`: PASS (10,364 native prompt tokens).
- `advanced-lc-retrieval-01`: PASS (6,924 native prompt tokens).
- `advanced-lc-synthesis-01`: PASS (6,969 native prompt tokens).

## Deployment-specific limitations

5/5 Core Coding. The native tool-call and feedback protocol passed technical qualification, but the scored tool-permission witness failed. The ordinary deployment used no speculative decoding; 16,384 configured tokens and the advertised 524,288-token capacity are not demonstrated frontiers.

The independent reviewers used supplied evidence projections, without disk inspection or independent replay. Canonical offline replay is a separate verification.

## Tested deployment and provenance

- [Original publisher revision](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B/tree/7fb38b9e63b56bf2bf9558a961bccca65fc2d2b6); [verified GGUF revision](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B-GGUF/tree/9f0e57b2c67d789c4d746ea10090653fa37886c9). Apache-2.0. openbmb/MiniCPM5-15B-A2.5B-GGUF; revision 9f0e57b2c67d789c4d746ea10090653fa37886c9; GGUF Q4_K_M; 9115883936 bytes; SHA-256 658e7b698a9ad0a7bd061b9a676a48c5c6acc0cf8bb98e327d6b3c8b306cf523. No model weights are redistributed.
- NVIDIA GeForce RTX 5070 / CUDA; llama.cpp `b0-7258196bf3df9cd7d78e8a00111f5412cf8c55da-sensenova-pr32588`. Native reasoning ON; FlashAttention off; FP16 KV; no speculative decoding; one slot; 16,384 configured tokens; NVIDIA 595.112.07; CUDA 12.8.1 native SM120a. Not a serving recommendation. 29/29 reported layer offload; 8,545.24 MiB CUDA weight buffer and 448.00 MiB FP16 KV.
- Profile `minicpm5-15b-a2.5b-rtx5070-cuda-batch09-on-2026-12-05`, revision `a33e6de4d9e941faaa96c17d16fde8bb00d7d19961b7bd1c355ad52a5faa0fb4`. [WELP v1.3.0](https://github.com/WumboLabs/welp/releases/tag/v1.3.0).
- `baseline` manifest SHA-256: `7ab126594e8cb26749c87ecd0828c03e5315aca20d76421ed96ba32f7c25f88d`.
- `advanced-long-context` manifest SHA-256: `d6e6607bbb81ac41a8c9d4e165b4319b5b9eeeb999cb37e1c8cdc54f84236cb8`.
- Canonical offline replay verified 64 identities. [Structured scientific export](website-publication.json).
