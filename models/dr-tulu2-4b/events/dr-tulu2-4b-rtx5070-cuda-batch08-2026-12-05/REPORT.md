# DR-Tulu2-4B: Model/Core and Advanced Reasoning

**HUMAN_ACCEPTED** for this exact deployment and the listed sections only. No overall model classification or deployment recommendation.

## Model/Core — capability outcomes

34 PASS / 0 FAIL / 25 BUDGET_LIMITED across 59 capability identities; both separate performance workloads measured. Coverage: `COMPLETE_WITH_DOCUMENTED_LIMITATIONS`.

- `coding`: `DEFERRED`.
- `long-context`: `DEFERRED`.
- `reasoning`: `ADVANCE`.
- `tool-use`: `DEFERRED`.

## Practical Context — measured prompt geometry

0/8 Practical Context cases passed. All eight were budget-limited; none is an ordinary scored failure. Measured 99.268–99.707% of task-specific targets; largest rendered prompt 8,168 tokens. Configured 16,384 is not a useful-context default or maximum.

Occupancy is the full native render against each frozen target. Depths use the controlled span for family A and full render for Multi-Document.

| Unit | Target tokens | Rendered tokens | Occupancy | Marker depths (%) | Outcome |
|---|---:|---:|---:|---|---|
| `context-family-a-v3-3072-seed-314159` | 3,072 | 3,055 | 99.447% | 1.983, 25.017, 49.802, 74.719, 94.746 | BUDGET_LIMITED |
| `context-family-a-v3-3072-seed-42` | 3,072 | 3,054 | 99.414% | 2.017, 24.959, 49.917, 74.744, 94.744 | BUDGET_LIMITED |
| `context-family-a-v3-4096-seed-314159` | 4,096 | 4,080 | 99.609% | 2.000, 24.907, 49.815, 74.599, 94.545 | BUDGET_LIMITED |
| `context-family-a-v3-4096-seed-42` | 4,096 | 4,067 | 99.292% | 2.006, 24.988, 49.901, 74.839, 94.948 | BUDGET_LIMITED |
| `context-family-a-v3-8192-seed-314159` | 8,192 | 8,134 | 99.292% | 1.999, 24.985, 49.994, 74.941, 94.880 | BUDGET_LIMITED |
| `context-family-a-v3-8192-seed-42` | 8,192 | 8,135 | 99.304% | 1.999, 24.957, 49.877, 74.907, 94.856 | BUDGET_LIMITED |
| `context-multidocument-v3-6144-seed-42` | 6,144 | 6,099 | 99.268% | 5.903, 29.890, 44.089, 54.829, 67.847, 81.768, 92.786 | BUDGET_LIMITED |
| `context-multidocument-v3-8192-seed-42` | 8,192 | 8,168 | 99.707% | 5.877, 29.811, 43.805, 54.652, 67.605, 81.721, 92.703 | BUDGET_LIMITED |

## Performance — separate measurements

| Workload | Repeats | Median native prefill (tok/s) | Median native decode (tok/s) | Median streamed TTFT (s) |
|---|---:|---:|---:|---:|
| Short | 3 | 531.398 | 113.625 | 0.057523 |
| Substantial | 3 | 5,554.348 | 110.135 | 0.674582 |

The structured export retains every repeat, native inclusive usage, cache counters and streamed TTFT. Zero recorded prompt reuse is not a cold-start claim. Device memory is sampled; WELP workload-boundary host memory is unknown. These observations are not LocalMaxxing.

## Advanced Reasoning — independent result

1 PASS / 0 FAIL / 2 BUDGET_LIMITED over three witness-selected tasks, `reasoning-advanced/1`.

- `advanced-constraints-01`: BUDGET_LIMITED.
- `advanced-evidence-01`: BUDGET_LIMITED.
- `advanced-revision-01`: PASS.

## Deployment-specific limitations

One Core tool-call-budget limit and 24 generation-limited Core checks are distinct from wrong answers. All eight Practical Context checks reached 4,096 generated tokens with no scorable answer. No live research, open-web tool execution, generalized tool use, or native maximum context was measured. The GGUF conversion declares the original model; the exact original source revision used to convert the pack was not independently attested.

Bounded independent scientific review inspected original evidence and the supplied replay receipts; it did not replay.

## Tested deployment and provenance

- [Original publisher revision](https://huggingface.co/allenai/DR-Tulu2-4B/tree/bde87918a2252548660c1ed7cdb46bc87fc341d9); [verified GGUF revision](https://huggingface.co/bartowski/allenai_DR-Tulu2-4B-GGUF/tree/71847f39f71b2c9efa2eb76676c599f008e8fd22). Apache-2.0. bartowski/allenai_DR-Tulu2-4B-GGUF; revision 71847f39f71b2c9efa2eb76676c599f008e8fd22; GGUF Q8_0; 4482401472 bytes; SHA-256 13720f2010b4ff1f4f113a5a76d94caf8dc8e2416a816591c60f5fe71da8d97b. No model weights are redistributed.
- NVIDIA GeForce RTX 5070 / CUDA; llama.cpp `b12556-50518b64c6f2191a116d2760042f106c4b3387d7`. Native reasoning ON; FlashAttention off; one slot; 16,384 configured tokens; NVIDIA 595.112.07; CUDA 12.8.1 native SM120a. Not a serving recommendation. 33/33 runtime layers offloaded.
- Profile `dr-tulu2-4b-rtx5070-cuda-batch08-on-2026-12-05`, revision `663e5af14d46bf9d61819ba0bb4416ad75c74fee2686725a8bc3ccc0dc542265`. [WELP v1.3.0](https://github.com/WumboLabs/welp/releases/tag/v1.3.0).
- `baseline` manifest SHA-256: `c817f8e3d1cfad9113b419a3afe5ea3610101bfea1049aa4ae2f449445e4655f`.
- `advanced-reasoning` manifest SHA-256: `6876944520e094e4da25c285a4a8e6cf1c081143bf675680d1d2b0f6a75786e5`.
- Canonical offline replay verified 64 identities. [Structured scientific export](website-publication.json).
