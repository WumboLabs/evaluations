# IBM Granite 4.2 3B: Model/Core and Advanced Long Context

**HUMAN_ACCEPTED** for the exact measured deployment and named sections. No overall classification or serving recommendation.

## Model/Core — capability outcomes

50 PASS / 7 FAIL / 2 BUDGET_LIMITED over 59 capability identities. Two separate performance workloads completed. Coverage: `COMPLETE_WITH_DOCUMENTED_LIMITATIONS`.

Advanced scheduling was fixed prospectively: Long Context → Reasoning → Tool Use → Coding. A deferred or ineligible section has no scored Advanced result.

- `coding`: `DEFERRED`.
- `long-context`: `ADVANCE`.
- `reasoning`: `DEFERRED`.
- `tool-use`: `DEFERRED`.

## Practical Context — measured prompt geometry

8 PASS / 0 FAIL / 0 BUDGET_LIMITED across eight Practical Context tasks. 99.219–99.646% of task-specific targets; largest passing rendered prompt 8,163 tokens; largest attempted 8,163. Configured 16,384 is not a demonstrated maximum or useful-context frontier.

Occupancy compares the full native render with each frozen target. Marker depths use the controlled span for family A and the full render for Multi-Document.

| Unit | Target tokens | Rendered tokens | Occupancy | Marker depths (%) | Outcome |
|---|---:|---:|---:|---|---|
| `context-family-a-v3-3072-seed-314159` | 3,072 | 3,052 | 99.349% | 1.985, 25.008, 49.818, 74.826, 94.840 | PASS |
| `context-family-a-v3-3072-seed-42` | 3,072 | 3,052 | 99.349% | 2.018, 24.975, 49.917, 74.793, 94.773 | PASS |
| `context-family-a-v3-4096-seed-314159` | 4,096 | 4,076 | 99.512% | 2.001, 24.932, 49.864, 74.673, 94.663 | PASS |
| `context-family-a-v3-4096-seed-42` | 4,096 | 4,064 | 99.219% | 2.007, 24.981, 49.988, 74.895, 94.994 | PASS |
| `context-family-a-v3-8192-seed-314159` | 8,192 | 8,132 | 99.268% | 1.999, 24.991, 49.994, 74.948, 94.891 | PASS |
| `context-family-a-v3-8192-seed-42` | 8,192 | 8,134 | 99.292% | 1.999, 24.960, 49.895, 74.917, 94.867 | PASS |
| `context-multidocument-v3-6144-seed-42` | 6,144 | 6,099 | 99.268% | 6.050, 29.907, 43.942, 54.829, 67.946, 81.882, 92.966 | PASS |
| `context-multidocument-v3-8192-seed-42` | 8,192 | 8,163 | 99.646% | 5.954, 29.891, 43.673, 54.698, 67.598, 81.686, 92.613 | PASS |

## Performance — separate measurements

| Workload | Repeats | Median native prefill (tok/s) | Median native decode (tok/s) | Median streamed TTFT (s) |
|---|---:|---:|---:|---:|
| Short | 3 | 1,977.873 | 80.240 | 0.043802 |
| Substantial | 3 | 2,789.523 | 76.134 | 1.324968 |

The export retains native timings, inclusive token counts and cache observations. Zero prompt reuse does not establish cold start. WELP workload-boundary host memory is unmeasured. These are not LocalMaxxing observations.

## Advanced Long Context — independent result

1 PASS / 1 FAIL / 1 BUDGET_LIMITED over three witness-selected tasks (`long-context-advanced/1`).

- `advanced-lc-retention-01`: FAIL (10,370 rendered prompt tokens; 609 native completion tokens).
- `advanced-lc-retrieval-01`: BUDGET_LIMITED (6,929 rendered prompt tokens; 4,096 native completion tokens).
- `advanced-lc-synthesis-01`: PASS (6,983 rendered prompt tokens; 680 native completion tokens).

## Deployment-specific limitations

Core Coding 5/5, structured output 2/2, scored tool use 3/3. Advanced retrieval exhausted its 4,096-token completion allowance; no demonstrated retrieval error. Synthesis passed; retention failed.

41/41 reported CUDA offload layers; CUDA weight buffer 6,490.79 MiB; CPU-mapped model buffer 490.00 MiB, reported separately. FP16 KV 1,280 MiB.

Independent reviews assessed supplied projections; they did not inspect disk or replay originals. Canonical offline operator replay is separate.

## Tested deployment and provenance

- [Original publisher revision](https://huggingface.co/ibm-granite/granite-4.2-3b/tree/4e9c275e232f10211ec88644d106a1f6a1b60e06); [verified GGUF revision](https://huggingface.co/ibm-granite/granite-4.2-3b-GGUF/tree/c40945d71cd90f249a56985e8155551a9188dc30). Apache-2.0. No weights redistributed.
- ibm-granite/granite-4.2-3b-GGUF; revision c40945d71cd90f249a56985e8155551a9188dc30; GGUF BF16; 7323461152 bytes; SHA-256 8aad15f38ab5796190c9701b1913fd8f0bef01968a42cd16ffe469831564ef47.
- NVIDIA GeForce RTX 5070 / CUDA; llama.cpp `b12556-50518b64c6f2191a116d2760042f106c4b3387d7`. Native SM120a CUDA 12.8.1; NVIDIA driver 595.112.07; reasoning ON; FlashAttention off; FP16 KV; no speculative decoding; one slot; 16,384 configured context. Not a serving recommendation. 41/41 reported CUDA offload layers; CUDA weight buffer 6,490.79 MiB; CPU-mapped model buffer 490.00 MiB, reported separately. FP16 KV 1,280 MiB.
- Profile `granite-4.2-3b-rtx5070-cuda-batch10-on-2026-12-06`; revision `a950ce6e7024a4d48462180edfcc7a4cb62698f253f4aced6ad0a24a170c53e2`. [WELP v1.3.0](https://github.com/WumboLabs/welp/releases/tag/v1.3.0).
- `baseline` manifest SHA-256: `ffc85ab24b64cbad4e120cdc026e23835cdc40c4649057c82b6b57e72bf3b329`.
- `advanced-long-context` manifest SHA-256: `636cb9c975e83a0377dc89093a86277ab420525b2ec6d19495e2cd0e7baf34ac`.
- Canonical offline replay verified 64 identities. [Structured scientific export](website-publication.json).
