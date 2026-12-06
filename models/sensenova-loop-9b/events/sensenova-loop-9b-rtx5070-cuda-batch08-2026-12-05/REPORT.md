# SenseNova-Loop-9B: Model/Core and Advanced Long Context

**HUMAN_ACCEPTED** for this exact deployment and the listed sections only. No overall model classification or deployment recommendation.

## Model/Core — capability outcomes

49 PASS / 9 FAIL / 1 BUDGET_LIMITED across 59 capability identities; both separate performance workloads measured. Coverage: `COMPLETE_WITH_DOCUMENTED_LIMITATIONS`.

- `coding`: `DEFERRED`.
- `long-context`: `ADVANCE`.
- `reasoning`: `DEFERRED`.
- `tool-use`: `NOT_ELIGIBLE`.

## Practical Context — measured prompt geometry

8/8 Practical Context cases passed. Measured 99.268–99.707% of task-specific targets; largest rendered prompt 8,168 tokens. Configured 16,384 is not a useful-context default or maximum.

Occupancy is the full native render against each frozen target. Depths use the controlled span for family A and full render for Multi-Document.

| Unit | Target tokens | Rendered tokens | Occupancy | Marker depths (%) | Outcome |
|---|---:|---:|---:|---|---|
| `context-family-a-v3-3072-seed-314159` | 3,072 | 3,055 | 99.447% | 1.983, 25.017, 49.802, 74.719, 94.746 | PASS |
| `context-family-a-v3-3072-seed-42` | 3,072 | 3,054 | 99.414% | 2.017, 24.959, 49.917, 74.744, 94.744 | PASS |
| `context-family-a-v3-4096-seed-314159` | 4,096 | 4,080 | 99.609% | 2.000, 24.907, 49.815, 74.599, 94.545 | PASS |
| `context-family-a-v3-4096-seed-42` | 4,096 | 4,067 | 99.292% | 2.006, 24.988, 49.901, 74.839, 94.948 | PASS |
| `context-family-a-v3-8192-seed-314159` | 8,192 | 8,134 | 99.292% | 1.999, 24.985, 49.994, 74.941, 94.880 | PASS |
| `context-family-a-v3-8192-seed-42` | 8,192 | 8,135 | 99.304% | 1.999, 24.957, 49.877, 74.907, 94.856 | PASS |
| `context-multidocument-v3-6144-seed-42` | 6,144 | 6,099 | 99.268% | 5.903, 29.890, 44.089, 54.829, 67.847, 81.768, 92.786 | PASS |
| `context-multidocument-v3-8192-seed-42` | 8,192 | 8,168 | 99.707% | 5.877, 29.811, 43.805, 54.652, 67.605, 81.721, 92.703 | PASS |

## Performance — separate measurements

| Workload | Repeats | Median native prefill (tok/s) | Median native decode (tok/s) | Median streamed TTFT (s) |
|---|---:|---:|---:|---:|
| Short | 3 | 201.168 | 44.018 | 0.147802 |
| Substantial | 3 | 1,741.974 | 42.916 | 2.093951 |

The structured export retains every repeat, native inclusive usage, cache counters and streamed TTFT. Zero recorded prompt reuse is not a cold-start claim. Device memory is sampled; WELP workload-boundary host memory is unknown. These observations are not LocalMaxxing.

## Advanced Long Context — independent result

3 PASS / 0 FAIL / 0 BUDGET_LIMITED over three witness-selected tasks, `long-context-advanced/1`.

- `advanced-lc-retention-01`: PASS (10,358 native prompt tokens).
- `advanced-lc-retrieval-01`: PASS (6,939 native prompt tokens).
- `advanced-lc-synthesis-01`: PASS (6,968 native prompt tokens).

## Deployment-specific limitations

The isolated loop port uses base `7258196bf3df9cd7d78e8a00111f5412cf8c55da` plus [PR #32588](https://github.com/ggml-org/llama.cpp/pull/32588) diff SHA-256 `014f15d0a3241b078c8c791f7c6786571d7c78a98339959f73f580abb2d441e4`. Full-checkpoint numerical parity was not demonstrated. No MTP, speculative decoding, or vision. Actual Advanced input lengths were 6,939 / 6,968 / 10,358 tokens, below the nominal 8,192 / 8,192 / 12,288 labels. Neither 16,384 configured nor 524,288 advertised is a demonstrated useful-context frontier.

The independent reviewers used supplied evidence projections, without disk inspection or independent replay. Canonical offline replay is a separate verification.

## Tested deployment and provenance

- [Original publisher revision](https://huggingface.co/sensenova/SenseNova-Loop-9B/tree/3cc220e9c14bd7a74813c1299765e22147b1a3d5); [verified GGUF revision](https://huggingface.co/sensenova/SenseNova-Loop-9B-GGUF/tree/921744aac9f0f2d4b55908b2e06def8056236867). Apache-2.0. sensenova/SenseNova-Loop-9B-GGUF; revision 921744aac9f0f2d4b55908b2e06def8056236867; GGUF Q5_K_M; 6668502016 bytes; SHA-256 515b9b32e61dcb1d894a9baf4abd602ba54acb503ccd6b4c44ea7028f3ff81a6. No model weights are redistributed.
- NVIDIA GeForce RTX 5070 / CUDA; llama.cpp `b0-7258196bf3df9cd7d78e8a00111f5412cf8c55da-sensenova-pr32588`. Native reasoning ON; FlashAttention off; one slot; 16,384 configured tokens; NVIDIA 595.112.07; CUDA 12.8.1 native SM120a. Not a serving recommendation. 32 physical trunk layers; two visits to zero-based [4, 28), 56 logical layer executions with shared weights and separate per-visit state. llama.cpp reports 58/58 offload bookkeeping, not 58 distinct trunk weight sets.
- Profile `sensenova-loop-9b-rtx5070-cuda-batch08-on-2026-12-05`, revision `9127ba54e1d4d9982b2a6d5701062ef8247138a180828c3f871beb658e25d62e`. [WELP v1.3.0](https://github.com/WumboLabs/welp/releases/tag/v1.3.0).
- `baseline` manifest SHA-256: `db0f3f1dec442e782b4f415fa762d2c148bcb762edbc4a4d4d1a49e4056c83ab`.
- `advanced-long-context` manifest SHA-256: `f639cffc6892a75e1a28fcb8dbf093996186392f314e26d36dbff00dec6a7279`.
- Canonical offline replay verified 64 identities. [Structured scientific export](website-publication.json).
