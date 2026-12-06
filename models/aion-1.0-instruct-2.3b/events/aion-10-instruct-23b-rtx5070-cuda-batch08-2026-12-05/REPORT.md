# Microsoft Aion 1.0 Instruct 2.3B: Model/Core

**HUMAN_ACCEPTED** for this exact deployment and the listed sections only. No overall model classification or deployment recommendation.

## Model/Core — capability outcomes

35 PASS / 24 FAIL / 0 BUDGET_LIMITED across 59 capability identities; both separate performance workloads measured. Coverage: `COMPLETE`.

- `coding`: `NOT_ELIGIBLE`.
- `long-context`: `NOT_ELIGIBLE`.
- `reasoning`: `NOT_ELIGIBLE`.
- `tool-use`: `NOT_ELIGIBLE`.

## Practical Context — measured prompt geometry

0/8 Practical Context cases passed. Measured 99.268–99.935% of task-specific targets; largest rendered prompt 8,153 tokens. Configured 16,384 is not a useful-context default or maximum.

Occupancy is the full native render against each frozen target. Depths use the controlled span for family A and full render for Multi-Document.

| Unit | Target tokens | Rendered tokens | Occupancy | Marker depths (%) | Outcome |
|---|---:|---:|---:|---|---|
| `context-family-a-v3-3072-seed-314159` | 3,072 | 3,056 | 99.479% | 1.999, 25.017, 49.833, 74.750, 94.770 | FAIL |
| `context-family-a-v3-3072-seed-42` | 3,072 | 3,055 | 99.447% | 2.033, 24.992, 49.950, 74.775, 94.768 | FAIL |
| `context-family-a-v3-4096-seed-314159` | 4,096 | 4,079 | 99.585% | 2.012, 24.894, 49.839, 74.634, 94.584 | FAIL |
| `context-family-a-v3-4096-seed-42` | 4,096 | 4,066 | 99.268% | 2.019, 25.000, 49.925, 74.875, 94.990 | FAIL |
| `context-family-a-v3-8192-seed-314159` | 8,192 | 8,133 | 99.280% | 1.993, 25.003, 50.019, 74.947, 94.900 | FAIL |
| `context-family-a-v3-8192-seed-42` | 8,192 | 8,135 | 99.304% | 2.005, 24.972, 49.882, 74.916, 94.877 | FAIL |
| `context-multidocument-v3-6144-seed-42` | 6,144 | 6,140 | 99.935% | 6.042, 29.723, 43.713, 54.691, 67.573, 81.596, 92.573 | FAIL |
| `context-multidocument-v3-8192-seed-42` | 8,192 | 8,153 | 99.524% | 6.047, 29.891, 43.763, 54.704, 67.754, 81.774, 92.751 | FAIL |

## Performance — separate measurements

| Workload | Repeats | Median native prefill (tok/s) | Median native decode (tok/s) | Median streamed TTFT (s) |
|---|---:|---:|---:|---:|
| Short | 3 | 2,413.793 | 168.719 | 0.034980 |
| Substantial | 3 | 4,998.686 | 154.703 | 0.755751 |

The structured export retains every repeat, native inclusive usage, cache counters and streamed TTFT. Zero recorded prompt reuse is not a cold-start claim. Device memory is sampled; WELP workload-boundary host memory is unknown. These observations are not LocalMaxxing.

## Advanced — ineligible

No eligible witness and no Advanced results.

## Deployment-specific limitations

All eight Practical Context checks were valid scored failures. None of the four Advanced tracks met its required witness: no Advanced section was executed or scored. This experiment does not isolate a causal effect of Q8_0, sliding-window attention, or any layer type. Scoped CPU/GPU numerical tests are not full source-checkpoint logit equivalence.

The independent reviewers used supplied evidence projections, without disk inspection or independent replay. Canonical offline replay is a separate verification.

## Tested deployment and provenance

- [Original publisher revision](https://huggingface.co/microsoft/Aion-1.0-Instruct-2.3B/tree/1423a073e270175034fba08814f83723e8db8e70); [verified GGUF revision](https://huggingface.co/AtomicChat/Aion-1.0-Instruct-2.3B-GGUF/tree/e6e2c239ebfcf3b3d6dd084ee104a965d5000e7e). MIT. AtomicChat/Aion-1.0-Instruct-2.3B-GGUF; revision e6e2c239ebfcf3b3d6dd084ee104a965d5000e7e; GGUF Q8_0; 2440508512 bytes; SHA-256 09459ed53de5324681930fc49e62236a88ec12b17a51346c057d17bcca0dfacc. No model weights are redistributed.
- NVIDIA GeForce RTX 5070 / CUDA; llama.cpp `b0-bafa0420c1e57edf04d71587d32fe57d45df7b95-aion-atomic-port`. Native reasoning NOT_CONFIGURABLE; FlashAttention off; one slot; 16,384 configured tokens; NVIDIA 595.112.07; CUDA 12.8.1 native SM120a. Not a serving recommendation. Architecture-specific isolated port: upstream base `bafa0420c1e57edf04d71587d32fe57d45df7b95`, patch SHA-256 `6ef3d54edefbc28cceee5bc14f3b8048a8771577c0800c6427acdf706a889e8b`.
- Profile `aion-1.0-instruct-2.3b-rtx5070-cuda-batch08-not-configurable-2026-12-05`, revision `4298407e44dfd78f09b04af8415400ada501bad3c25f1c290ca9238eaf200db1`. [WELP v1.3.0](https://github.com/WumboLabs/welp/releases/tag/v1.3.0).
- `baseline` manifest SHA-256: `b49b6470c4e1599d2123aec6a4d09e34ceb97759665ebbb577763593782db276`.
- Canonical offline replay verified 61 identities. [Structured scientific export](website-publication.json).
