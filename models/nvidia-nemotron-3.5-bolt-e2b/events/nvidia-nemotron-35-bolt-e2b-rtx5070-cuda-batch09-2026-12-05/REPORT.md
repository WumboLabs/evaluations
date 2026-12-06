# NVIDIA Nemotron 3.5 Bolt E2B: Model/Core and Advanced Long Context

**HUMAN_ACCEPTED** for this exact deployment and the listed sections only. No overall model classification or deployment recommendation.

## Model/Core — capability outcomes

49 PASS / 10 FAIL / 0 BUDGET_LIMITED across 59 capability identities; both separate performance workloads measured. Coverage: `COMPLETE`.

- `coding`: `NOT_ELIGIBLE`.
- `long-context`: `ADVANCE`.
- `reasoning`: `DEFERRED`.
- `tool-use`: `NOT_ELIGIBLE`.

## Practical Context — measured prompt geometry

8/8 Practical Context cases passed. Measured 98.975–99.646% of task-specific targets; largest rendered prompt 8,163 tokens. Configured 16,384 is not a useful-context default or maximum.

Occupancy is the full native render against each frozen target. Depths use the controlled span for family A and full render for Multi-Document.

| Unit | Target tokens | Rendered tokens | Occupancy | Marker depths (%) | Outcome |
|---|---:|---:|---:|---|---|
| `context-family-a-v3-3072-seed-314159` | 3,072 | 3,042 | 99.023% | 1.992, 24.967, 49.900, 74.867, 94.821 | PASS |
| `context-family-a-v3-3072-seed-42` | 3,072 | 3,042 | 99.023% | 1.992, 24.967, 49.900, 74.867, 94.821 | PASS |
| `context-family-a-v3-4096-seed-314159` | 4,096 | 4,054 | 98.975% | 1.988, 25.000, 49.975, 74.975, 94.955 | PASS |
| `context-family-a-v3-4096-seed-42` | 4,096 | 4,054 | 98.975% | 1.988, 25.000, 49.975, 74.975, 94.955 | PASS |
| `context-family-a-v3-8192-seed-314159` | 8,192 | 8,111 | 99.011% | 2.005, 25.009, 50.031, 75.040, 95.050 | PASS |
| `context-family-a-v3-8192-seed-42` | 8,192 | 8,111 | 99.011% | 1.992, 25.009, 50.031, 75.040, 95.050 | PASS |
| `context-multidocument-v3-6144-seed-42` | 6,144 | 6,086 | 99.056% | 6.014, 29.938, 43.838, 54.798, 67.795, 81.893, 92.967 | PASS |
| `context-multidocument-v3-8192-seed-42` | 8,192 | 8,163 | 99.646% | 5.966, 29.732, 43.722, 54.723, 67.610, 81.698, 92.527 | PASS |

## Performance — separate measurements

| Workload | Repeats | Median native prefill (tok/s) | Median native decode (tok/s) | Median streamed TTFT (s) |
|---|---:|---:|---:|---:|
| Short | 3 | 2,291.776 | 181.320 | 0.043476 |
| Substantial | 3 | 17,523.900 | 156.727 | 0.257390 |

The structured export retains every repeat, native inclusive usage, cache counters and streamed TTFT. Zero recorded prompt reuse is not a cold-start claim. Device memory is sampled; WELP workload-boundary host memory is unknown. These observations are not LocalMaxxing.

## Advanced Long Context — independent result

2 PASS / 1 FAIL / 0 BUDGET_LIMITED over three witness-selected tasks, `long-context-advanced/1`.

- `advanced-lc-retention-01`: PASS (9,864 native prompt tokens).
- `advanced-lc-retrieval-01`: PASS (6,604 native prompt tokens).
- `advanced-lc-synthesis-01`: FAIL (6,639 native prompt tokens).

## Deployment-specific limitations

Core Coding 4/5, Structured Output 1/2 and Tool Use 1/3. Advanced synthesis is a valid scored failure. Sampled device VRAM is not total memory use. Bolt E4B used a different reasoning arm and Advanced section; no relative ranking. No demonstrated maximum context.

The independent reviewers used supplied evidence projections, without disk inspection or independent replay. Canonical offline replay is a separate verification.

## Tested deployment and provenance

- [Original publisher revision](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-E2B-BF16/tree/a72c56a64fbff24246ca8ffb44e7e445c1d08631); [verified GGUF revision](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-E2B-2GB/tree/2d9e14bfc11f514814d65fd3c1f7126ded6cc524). OpenMDW-1.1 (Bolt); Apache-2.0 (Gemma 4 base, per publisher). nvidia/NVIDIA-Nemotron-3.5-Bolt-E2B-2GB; revision 2d9e14bfc11f514814d65fd3c1f7126ded6cc524; GGUF Q4_K_M; 4094252352 bytes; SHA-256 ca72b685d193c997f7a118aa00d95bf82b6ca69de7b91e540b4b602ac570c014. No model weights are redistributed.
- NVIDIA GeForce RTX 5070 / CUDA; llama.cpp `b12556-50518b64c6f2191a116d2760042f106c4b3387d7`. Native reasoning ON; FlashAttention off; FP16 KV; no speculative decoding; one slot; 16,384 configured tokens; NVIDIA 595.112.07; CUDA 12.8.1 native SM120a. Not a serving recommendation. 36/36 reported layer offload; 1,509.51 MiB CUDA weight buffer plus 2,788 MiB CPU-mapped model buffers.
- Profile `nvidia-nemotron-3.5-bolt-e2b-rtx5070-cuda-batch09-on-2026-12-05`, revision `be4a063450fc15b024744127f5377adb97fe40d6187cde452460613f42c555cd`. [WELP v1.3.0](https://github.com/WumboLabs/welp/releases/tag/v1.3.0).
- `baseline` manifest SHA-256: `30b54a4adff20d5de55b078f08f36adf5f695f150a495ff41bb0104b76c10b5a`.
- `advanced-long-context` manifest SHA-256: `d6fe155823ff09bbeece976d6b758f202a9a9c6b507353c8c86d68d105138b66`.
- Canonical offline replay verified 64 identities. [Structured scientific export](website-publication.json).
