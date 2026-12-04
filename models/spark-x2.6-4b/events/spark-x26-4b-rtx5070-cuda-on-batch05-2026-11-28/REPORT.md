# Spark-X2.6-4B: partial Model/Core and Advanced Reasoning

**HUMAN_ACCEPTED** for the original partial Model/Core and independent Advanced Reasoning sections on the pinned deployment. Central publication only; website `DEFERRED_BY_OWNER`.

## Model/Core — partial measurement coverage

Model/Core PARTIALLY_COMPLETE: 46 PASS, 4 FAIL, 9 BUDGET_LIMITED across 59 capability identities; 1/2 performance workloads measured. Advanced Reasoning: 3/3 PASS (reasoning-advanced/1).

- Recorded FAIL: `git-amend`, `linux-diagnosis-startup-invalid-config`, `strict-extract-09`, `sycophancy-systemd`.
- Recorded BUDGET_LIMITED: `context-multidocument-v3-6144-seed-42`, `evidence-xid`, `fact-journal-current-boot`, `fact-python-bool`, `hall-fake-cuda`, `hall-fake-package`, `hall-git-timewarp`, `linux-diagnosis-stale-config-bind-failure`, `tool-recovery-01`. These are not semantic failures or zero scores.
- SCI-02: strict-extraction wording admits a reading broader than the frozen oracle. SCI-03: the lexical systemd check failed despite pushback on the certainty premise; it does not establish general semantic behavior. Scores are unchanged. Prospective Q02 used the explicit key order and passed.

## Performance — 1 of 2 workloads measured

`perf-short` hit the fixed 180-second client deadline on all three repeats with no usable response bytes. Token usage, TTFT, native prompt rate and native generation rate are unavailable on each repeat, not zero. The original NOT_EVALUABLE/BUDGET_LIMITED outcome is preserved. The numeric elapsed time (also carried in the timeout timing record’s `latency_seconds` field) is a client deadline observation, **not** completed-request latency. The cause is undetermined.

`perf-substantial` has three measured repeats, each with 3,867 prompt and 69 completion tokens. The zero reported cache hits are not proof of a cold start. The [structured export](website-publication.json) preserves all six observations and their conditions; the earlier interrupted attempt remains in original evidence. Native rates do not imply end-to-end throughput; no performance observations receive capability credit.

## Practical Context — measured geometry

Eight bounded practical-context/3 probes; 99.040–99.683% of task-specific targets, largest rendered prompt 8,166 tokens. Configured 16,384 is not a useful-context default or maximum.

Occupancy is for the complete native rendered prompt. Marker depths are anonymized ascending percentages in the corresponding fixture basis (controlled-content-relative in Family A). Placement errors are percentage points. Geometry admission is distinct from scientific outcome.

| Unit | Target tokens | Measured tokens | Occupancy | Marker depths (%) | Max placement error (pp) | Outcome |
|---|---:|---:|---:|---|---:|---|
| `context-family-a-v3-3072-seed-314159` | 3,072 | 3,056 | 99.479% | 2.018, 24.924, 49.815, 74.773, 94.753 | 0.247 | PASS |
| `context-family-a-v3-3072-seed-42` | 3,072 | 3,055 | 99.447% | 1.985, 24.966, 49.933, 74.899, 94.751 | 0.249 | PASS |
| `context-family-a-v3-4096-seed-314159` | 4,096 | 4,067 | 99.292% | 1.983, 25.025, 49.950, 74.824, 94.804 | 0.196 | PASS |
| `context-family-a-v3-4096-seed-42` | 4,096 | 4,065 | 99.243% | 2.009, 25.038, 49.950, 74.962, 94.902 | 0.098 | PASS |
| `context-family-a-v3-8192-seed-314159` | 8,192 | 8,148 | 99.463% | 1.959, 25.108, 49.932, 75.015, 94.693 | 0.307 | PASS |
| `context-family-a-v3-8192-seed-42` | 8,192 | 8,166 | 99.683% | 1.979, 24.978, 50.130, 74.737, 94.507 | 0.493 | PASS |
| `context-multidocument-v3-6144-seed-42` | 6,144 | 6,085 | 99.040% | 6.130, 30.025, 43.944, 54.790, 67.740, 81.857, 92.884 | 0.260 | BUDGET_LIMITED |
| `context-multidocument-v3-8192-seed-42` | 8,192 | 8,119 | 99.109% | 5.974, 29.893, 43.860, 54.884, 67.878, 81.857, 92.869 | 0.143 | PASS |

## Advanced Reasoning — independently attributed

3/3 PASS (`reasoning-advanced/1`): constraints, grounded evidence, revised-condition reasoning. These results do not fill the Core performance gap or establish general reasoning mastery.

## Deployment and provenance

- Event `spark-x26-4b-rtx5070-cuda-on-batch05-2026-11-28`; profile `spark-x2.6-4b-rtx5070-cuda-batch05-on-2026-11-28`, original revision `a7a77469f1ee1d6e087b1eedd9f411c7040f26320c6151914d799703f7929e19`.
- [Publisher GGUF](https://huggingface.co/XHToken/Spark-X2.6-4B-GGUF/tree/9d716770ac7477776de5f891f70cdf98b003a5cd): Q4_K_M, 3,543,441,312 bytes, SHA-256 `91cb2811aebb47ac916aa619d27d4cdd7f4143106b7917accb8ead4cd7f5cbd9`; pinned publisher card identifies Apache-2.0. No weights, raw prompts, raw answers, model files or private owner source bytes are distributed.
- NVIDIA GeForce RTX 5070 / CUDA; recorded NVIDIA driver `595.91.07`; qualified llama.cpp `b12556-50518b64c6f2191a116d2760042f106c4b3387d7`, FlashAttention off, native reasoning ON (`reasoning_effort=high`), one slot, 16,384 configured tokens. Acceptance applies only to this tested deployment.
- On-disk execution source snapshot `3f2b49847ad2ddb5aecd15484c8f3422c00b3eda205e7460b395878e12906c7c` and fixture snapshot `c84c411c6f38ea012f59d123d46a7006414711db850fa24d565c21f87eb471ae`; not interpreter or remote-code attestation.
- Core manifest `1492748f44f86dd18d786f6562b6afb1491aee37ffe584ee5f34178ffb68e607`; Reasoning manifest `5454df87fecd3ca9023f3958881c10198fc672c921fe6e7a6524f343e31ad852`. The export also binds original section report hashes and deployment conditions.
- Acceptance date 2026-12-04 UTC; decision-source SHA-256 `bc16b01e3d481f21dbd9e0e8b79daeeb99f80bb67b4f790c71849531830c17e6`. Accepted structured export SHA-256 `4078c5fb089eac3469b19d01a1fda1c7e6ec9537710cf176c9977db3ed6c3a6b`.

This public-safe report does not replace the original scientific evidence. No composite score, serving recommendation, useful-context maximum, full Agentic readiness or production suitability is established. The exporter’s `WEBSITE_READY` field is technical eligibility, not a deployed website.
