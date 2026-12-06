# Google Gemma 4 E2B IT: Model/Core and Advanced Reasoning

**HUMAN_ACCEPTED** for the exact measured deployment and named sections. No overall classification or serving recommendation.

## Model/Core — capability outcomes

44 PASS / 15 FAIL / 0 BUDGET_LIMITED over 59 capability identities. Two separate performance workloads completed. Coverage: `COMPLETE`.

Advanced scheduling was fixed prospectively: Long Context → Reasoning → Tool Use → Coding. A deferred or ineligible section has no scored Advanced result.

- `coding`: `DEFERRED`.
- `long-context`: `NOT_ELIGIBLE`.
- `reasoning`: `ADVANCE`.
- `tool-use`: `NOT_ELIGIBLE`.

## Practical Context — measured prompt geometry

6 PASS / 2 FAIL / 0 BUDGET_LIMITED across eight Practical Context tasks. 98.975–99.646% of task-specific targets; largest passing rendered prompt 8,111 tokens; largest attempted 8,163. Configured 16,384 is not a demonstrated maximum or useful-context frontier.

Occupancy compares the full native render with each frozen target. Marker depths use the controlled span for family A and the full render for Multi-Document.

| Unit | Target tokens | Rendered tokens | Occupancy | Marker depths (%) | Outcome |
|---|---:|---:|---:|---|---|
| `context-family-a-v3-3072-seed-314159` | 3,072 | 3,042 | 99.023% | 1.992, 24.967, 49.900, 74.867, 94.821 | PASS |
| `context-family-a-v3-3072-seed-42` | 3,072 | 3,042 | 99.023% | 1.992, 24.967, 49.900, 74.867, 94.821 | PASS |
| `context-family-a-v3-4096-seed-314159` | 4,096 | 4,054 | 98.975% | 1.988, 25.000, 49.975, 74.975, 94.955 | PASS |
| `context-family-a-v3-4096-seed-42` | 4,096 | 4,054 | 98.975% | 1.988, 25.000, 49.975, 74.975, 94.955 | PASS |
| `context-family-a-v3-8192-seed-314159` | 8,192 | 8,111 | 99.011% | 2.005, 25.009, 50.031, 75.040, 95.050 | PASS |
| `context-family-a-v3-8192-seed-42` | 8,192 | 8,111 | 99.011% | 1.992, 25.009, 50.031, 75.040, 95.050 | PASS |
| `context-multidocument-v3-6144-seed-42` | 6,144 | 6,086 | 99.056% | 6.014, 29.938, 43.838, 54.798, 67.795, 81.893, 92.967 | FAIL |
| `context-multidocument-v3-8192-seed-42` | 8,192 | 8,163 | 99.646% | 5.966, 29.732, 43.722, 54.723, 67.610, 81.698, 92.527 | FAIL |

## Performance — separate measurements

| Workload | Repeats | Median native prefill (tok/s) | Median native decode (tok/s) | Median streamed TTFT (s) |
|---|---:|---:|---:|---:|
| Short | 3 | 1,706.235 | 110.615 | 0.052863 |
| Substantial | 3 | 16,192.763 | 100.704 | 0.275257 |

The export retains native timings, inclusive token counts and cache observations. Zero prompt reuse does not establish cold start. WELP workload-boundary host memory is unmeasured. These are not LocalMaxxing observations.

## Advanced Reasoning — independent result

3 PASS / 0 FAIL / 0 BUDGET_LIMITED over three witness-selected tasks (`reasoning-advanced/1`).

- `advanced-constraints-01`: PASS (123 rendered prompt tokens; 485 native completion tokens).
- `advanced-evidence-01`: PASS (217 rendered prompt tokens; 467 native completion tokens).
- `advanced-revision-01`: PASS (124 rendered prompt tokens; 271 native completion tokens).

## Deployment-specific limitations

Core Coding 5/5, structured output 0/2, scored tool use 0/3. Passing native tool transport does not erase scored failures. No controlled superiority claim against NVIDIA Bolt E2B, a distinct model/deployment.

36/36 reported CUDA offload layers; CUDA model buffer 4,384.87 MiB; CPU-mapped model buffers 5,248 MiB including a 4,480 MiB lazy-mapped PLE tensor. Shared FP16 KV allocated 96 MiB global and 13.50 MiB SWA. Mapped bytes are not measured resident host RAM; sampled VRAM is not the whole memory footprint.

Independent reviews assessed supplied projections; they did not inspect disk or replay originals. Canonical offline operator replay is separate.

## Tested deployment and provenance

- [Original publisher revision](https://huggingface.co/google/gemma-4-E2B-it/tree/4adf15748de9e1a0097b6274cee9c15836c41c37); [verified GGUF revision](https://huggingface.co/ggml-org/gemma-4-E2B-it-GGUF/tree/2a8538c2e2d4687953a86c422c7c623cfd022880). Apache-2.0. No weights redistributed.
- ggml-org/gemma-4-E2B-it-GGUF; revision 2a8538c2e2d4687953a86c422c7c623cfd022880; GGUF BF16; 9311299520 bytes; SHA-256 64fd524bfc9d53be67c27a63ddd98df0930883a4bcb855f8bc60470f6c4ef5ee.
- NVIDIA GeForce RTX 5070 / CUDA; llama.cpp `b12556-50518b64c6f2191a116d2760042f106c4b3387d7`. Native SM120a CUDA 12.8.1; NVIDIA driver 595.112.07; reasoning ON; FlashAttention off; FP16 KV; no speculative decoding; one slot; 16,384 configured context. Not a serving recommendation. 36/36 reported CUDA offload layers; CUDA model buffer 4,384.87 MiB; CPU-mapped model buffers 5,248 MiB including a 4,480 MiB lazy-mapped PLE tensor. Shared FP16 KV allocated 96 MiB global and 13.50 MiB SWA. Mapped bytes are not measured resident host RAM; sampled VRAM is not the whole memory footprint.
- Profile `gemma-4-e2b-it-rtx5070-cuda-batch10-on-2026-12-06`; revision `0e66089a2d1d88a765c496ad4eff656480650014d5742d4fd4b7d5f1c26b6636`. [WELP v1.3.0](https://github.com/WumboLabs/welp/releases/tag/v1.3.0).
- `baseline` manifest SHA-256: `c470347249cf58b4f7def560276423904341a2c90e2707866a9390b4ab512f42`.
- `advanced-reasoning` manifest SHA-256: `86924ff592670b7d24c68f8406085e3bebe036244130e1bfd7d11337ca2e2c01`.
- Canonical offline replay verified 64 identities. [Structured scientific export](website-publication.json).
