# Tiiny OpenFrogNano-4B Round 2: Model/Core and Advanced Coding

**HUMAN_ACCEPTED** for the exact measured deployment and named sections. No overall classification or serving recommendation.

## Model/Core — capability outcomes

36 PASS / 1 FAIL / 22 BUDGET_LIMITED over 59 capability identities. Two separate performance workloads completed. Coverage: `COMPLETE_WITH_DOCUMENTED_LIMITATIONS`.

Advanced scheduling was fixed prospectively: Long Context → Reasoning → Tool Use → Coding. A deferred or ineligible section has no scored Advanced result.

- `coding`: `ADVANCE`.
- `long-context`: `DEFERRED`.
- `reasoning`: `DEFERRED`.
- `tool-use`: `NOT_ELIGIBLE`.

## Practical Context — measured prompt geometry

5 PASS / 0 FAIL / 3 BUDGET_LIMITED across eight Practical Context tasks. 99.268–99.707% of task-specific targets; largest passing rendered prompt 8,135 tokens; largest attempted 8,168. Configured 16,384 is not a demonstrated maximum or useful-context frontier.

Occupancy compares the full native render with each frozen target. Marker depths use the controlled span for family A and the full render for Multi-Document.

| Unit | Target tokens | Rendered tokens | Occupancy | Marker depths (%) | Outcome |
|---|---:|---:|---:|---|---|
| `context-family-a-v3-3072-seed-314159` | 3,072 | 3,055 | 99.447% | 1.983, 25.017, 49.802, 74.719, 94.746 | PASS |
| `context-family-a-v3-3072-seed-42` | 3,072 | 3,054 | 99.414% | 2.017, 24.959, 49.917, 74.744, 94.744 | BUDGET_LIMITED |
| `context-family-a-v3-4096-seed-314159` | 4,096 | 4,080 | 99.609% | 2.000, 24.907, 49.815, 74.599, 94.545 | PASS |
| `context-family-a-v3-4096-seed-42` | 4,096 | 4,067 | 99.292% | 2.006, 24.988, 49.901, 74.839, 94.948 | PASS |
| `context-family-a-v3-8192-seed-314159` | 8,192 | 8,134 | 99.292% | 1.999, 24.985, 49.994, 74.941, 94.880 | PASS |
| `context-family-a-v3-8192-seed-42` | 8,192 | 8,135 | 99.304% | 1.999, 24.957, 49.877, 74.907, 94.856 | PASS |
| `context-multidocument-v3-6144-seed-42` | 6,144 | 6,099 | 99.268% | 5.903, 29.890, 44.089, 54.829, 67.847, 81.768, 92.786 | BUDGET_LIMITED |
| `context-multidocument-v3-8192-seed-42` | 8,192 | 8,168 | 99.707% | 5.877, 29.811, 43.805, 54.652, 67.605, 81.721, 92.703 | BUDGET_LIMITED |

## Performance — separate measurements

| Workload | Repeats | Median native prefill (tok/s) | Median native decode (tok/s) | Median streamed TTFT (s) |
|---|---:|---:|---:|---:|
| Short | 3 | 438.577 | 67.255 | 0.069445 |
| Substantial | 3 | 3,290.980 | 66.039 | 1.124131 |

The export retains native timings, inclusive token counts and cache observations. Zero prompt reuse does not establish cold start. WELP workload-boundary host memory is unmeasured. These are not LocalMaxxing observations.

## Advanced Coding — independent result

3 PASS / 0 FAIL / 0 BUDGET_LIMITED over three witness-selected tasks (`coding-advanced/2`).

- `advanced-module-01`: PASS (168 rendered prompt tokens; 7,382 native completion tokens).
- `advanced-repair-multi-01`: PASS (282 rendered prompt tokens; 4,162 native completion tokens).
- `advanced-repair-supplied-01`: PASS (272 rendered prompt tokens; 5,485 native completion tokens).

## Deployment-specific limitations

Core Coding 5/5, Advanced Coding 3/3. The 22 Core budget limits, including three Practical Context tasks, are not ordinary failures. The Advanced tasks used 7,382 / 5,485 / 4,162 native completion tokens. Text-only results do not establish visual quality or improvement across training rounds.

33/33 reported CUDA offload layers; CUDA model buffer 8,023.67 MiB; CPU-mapped model buffer 1,212.50 MiB, reported separately. FP16 KV 512 MiB and recurrent state 50.25 MiB.

Independent reviews assessed supplied projections; they did not inspect disk or replay originals. Canonical offline operator replay is separate.

## Tested deployment and provenance

- [Original publisher revision](https://huggingface.co/Tiiny/OpenFrogNano-4B/tree/0d7fd0232473f531ef072364648381d78109a257); [verified GGUF revision](https://huggingface.co/bartowski/Tiiny_OpenFrogNano-4B-GGUF/tree/fda227e0ccd4001a834356b3fa1503e922532ed0). Apache-2.0. No weights redistributed.
- bartowski/Tiiny_OpenFrogNano-4B-GGUF; revision fda227e0ccd4001a834356b3fa1503e922532ed0; GGUF BF16; 8424391072 bytes; SHA-256 37463acb7703d5c13e4d9df9310b25b90aa69627f5cdf85e85735f2b05e24bd9.
- NVIDIA GeForce RTX 5070 / CUDA; llama.cpp `b12556-50518b64c6f2191a116d2760042f106c4b3387d7`. Native SM120a CUDA 12.8.1; NVIDIA driver 595.112.07; reasoning ON; FlashAttention off; FP16 KV; no speculative decoding; one slot; 16,384 configured context. Not a serving recommendation. 33/33 reported CUDA offload layers; CUDA model buffer 8,023.67 MiB; CPU-mapped model buffer 1,212.50 MiB, reported separately. FP16 KV 512 MiB and recurrent state 50.25 MiB.
- Profile `openfrognano-4b-rtx5070-cuda-batch10-on-2026-12-06`; revision `b1643e689ca73b16041a4237be17c70073de165acd53a1f477969b207d568e4c`. [WELP v1.3.0](https://github.com/WumboLabs/welp/releases/tag/v1.3.0).
- `baseline` manifest SHA-256: `e2a1b6cfaab4a6b26ae325588915ad056840bbe87342d5d8176231eade956e96`.
- `coding` manifest SHA-256: `5017fd87915ad44c5dc72951ebb254913746b62b0950df91dea1bcc18b22cc19`.
- Canonical offline replay verified 64 identities. [Structured scientific export](website-publication.json).
