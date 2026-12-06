# Raon-1 Nano: Model/Core and Advanced Long Context

**HUMAN_ACCEPTED** for this exact deployment and the listed sections only. No overall model classification or deployment recommendation.

## Model/Core — capability outcomes

50 PASS / 5 FAIL / 4 BUDGET_LIMITED across 59 capability identities; both separate performance workloads measured. Coverage: `COMPLETE_WITH_DOCUMENTED_LIMITATIONS`.

- `coding`: `DEFERRED`.
- `long-context`: `ADVANCE`.
- `reasoning`: `DEFERRED`.
- `tool-use`: `NOT_ELIGIBLE`.

## Practical Context — measured prompt geometry

8/8 Practical Context cases passed. Measured 99.154–99.756% of task-specific targets; largest rendered prompt 8,144 tokens. Configured 16,384 is not a useful-context default or maximum.

Occupancy is the full native render against each frozen target. Depths use the controlled span for family A and full render for Multi-Document.

| Unit | Target tokens | Rendered tokens | Occupancy | Marker depths (%) | Outcome |
|---|---:|---:|---:|---|---|
| `context-family-a-v3-3072-seed-314159` | 3,072 | 3,046 | 99.154% | 1.986, 25.058, 49.884, 74.942, 94.969 | PASS |
| `context-family-a-v3-3072-seed-42` | 3,072 | 3,057 | 99.512% | 2.012, 24.967, 50.000, 74.637, 94.789 | PASS |
| `context-family-a-v3-4096-seed-314159` | 4,096 | 4,071 | 99.390% | 1.977, 24.963, 49.926, 74.790, 94.884 | PASS |
| `context-family-a-v3-4096-seed-42` | 4,096 | 4,076 | 99.512% | 2.000, 24.957, 49.864, 74.698, 94.717 | PASS |
| `context-family-a-v3-8192-seed-314159` | 8,192 | 8,129 | 99.231% | 1.999, 24.988, 49.963, 74.963, 94.953 | PASS |
| `context-family-a-v3-8192-seed-42` | 8,192 | 8,132 | 99.268% | 2.011, 24.991, 50.006, 74.923, 94.980 | PASS |
| `context-multidocument-v3-6144-seed-42` | 6,144 | 6,129 | 99.756% | 6.037, 29.825, 43.580, 54.609, 67.531, 81.514, 92.642 | PASS |
| `context-multidocument-v3-8192-seed-42` | 8,192 | 8,144 | 99.414% | 6.054, 29.887, 43.811, 54.862, 67.768, 81.680, 92.780 | PASS |

## Performance — separate measurements

| Workload | Repeats | Median native prefill (tok/s) | Median native decode (tok/s) | Median streamed TTFT (s) |
|---|---:|---:|---:|---:|
| Short | 3 | 731.505 | 187.518 | 0.045790 |
| Substantial | 3 | 6,805.591 | 150.465 | 0.420811 |

The structured export retains every repeat, native inclusive usage, cache counters and streamed TTFT. Zero recorded prompt reuse is not a cold-start claim. Device memory is sampled; WELP workload-boundary host memory is unknown. These observations are not LocalMaxxing.

## Advanced Long Context — independent result

1 PASS / 1 FAIL / 1 BUDGET_LIMITED over three witness-selected tasks, `long-context-advanced/1`.

- `advanced-lc-retention-01`: FAIL (10,344 native prompt tokens).
- `advanced-lc-retrieval-01`: BUDGET_LIMITED (6,910 native prompt tokens).
- `advanced-lc-synthesis-01`: PASS (6,953 native prompt tokens).

## Deployment-specific limitations

Isolated vendor SM120a build at `4d72ff0d45d5795aa4bd9655a77501269b52e1bc` qualifies this ordinary Q8_0 deployment; synthetic CPU architecture checks and native functional qualification do not demonstrate full-weight CPU/GPU numerical parity. Advanced retrieval exhausted its output budget, not a scored retrieval failure. The 10,344-token retention task failed. No MTP execution, speculative throughput claim, maximum-context claim or substitution for Raon-1 Mini.

The independent reviewers used supplied evidence projections, without disk inspection or independent replay. Canonical offline replay is a separate verification.

## Tested deployment and provenance

- [Original publisher revision](https://huggingface.co/KRAFTON/Raon-1-nano/tree/b2ad9e4ba2e3462e903b9b60cb2068c5ecd63bbb); [verified GGUF revision](https://huggingface.co/KRAFTON/Raon-1-nano-gguf/tree/680b8f82004a5de0a0726c8611739baeb20bea3a). Apache-2.0. KRAFTON/Raon-1-nano-gguf; revision 680b8f82004a5de0a0726c8611739baeb20bea3a; GGUF Q8_0; 3391016320 bytes; SHA-256 5b4d73eaace1a96f872af4b7e7650bdc8a13389f7ac3da9eeebe06e146d22421. No model weights are redistributed.
- NVIDIA GeForce RTX 5070 / CUDA; llama.cpp `b0-4d72ff0d45d5795aa4bd9655a77501269b52e1bc`. Native reasoning ON; FlashAttention off; FP16 KV; no speculative decoding; one slot; 16,384 configured tokens; NVIDIA 595.112.07; CUDA 12.8.1 native SM120a. Not a serving recommendation. 25/25 reported layer offload; 1,604.81 MiB CUDA weight buffer, 2,022.07 MiB CPU-mapped weights, 108.00 MiB KV and 19.27 MiB recurrent state.
- Profile `raon-1-nano-rtx5070-cuda-batch09-on-2026-12-05`, revision `93e7081b1ab9d5ba0dca2d61a66aac1ec1586f0ddcffaf8fcd6d65a8583c3839`. [WELP v1.3.0](https://github.com/WumboLabs/welp/releases/tag/v1.3.0).
- `baseline` manifest SHA-256: `0b096eb0a12e4a68af15aba7b62f0629f9435fc27e88f8cd6273186b6d750dd8`.
- `advanced-long-context` manifest SHA-256: `a89755eba497e8ed38b5fd951cb27af9f9f4ffddb3a4f9200c401397f3f9c752`.
- Canonical offline replay verified 64 identities. [Structured scientific export](website-publication.json).
