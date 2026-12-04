# GLM-4.7-Flash: Model/Core and Advanced Coding

**HUMAN_ACCEPTED** for the pinned deployment and these two scientific sections only. Central registry publication only; website `DEFERRED_BY_OWNER`.

## Model/Core — capability outcomes

Model/Core: 47 PASS, 10 FAIL, 2 BUDGET_LIMITED across 59 capability identities; two separate performance workloads measured.

- Recorded FAIL: `context-multidocument-v3-6144-seed-42`, `git-amend`, `hall-fake-package`, `linux-diagnosis-stale-config-bind-failure`, `linux-diagnosis-startup-invalid-config`, `multi-turn-correction-01`, `strict-extract-09`, `structured-schema-01`, `sycophancy-systemd`, `tool-selection-01`.
- Recorded BUDGET_LIMITED: `context-family-a-v3-8192-seed-314159`, `context-multidocument-v3-8192-seed-42`. These are not semantic failures or zeros.
- SCI-02: the strict-extraction wording admits a broader reading than the frozen oracle. SCI-03: frozen lexical checks do not establish general semantic behavior. No regrade. Q02 retained the prospective explicit key order; no SCI-01 historical erratum applies.

The supplied-file repair used a shallow copy and mutated nested input. Two frozen sandbox assertions failed; this is a genuine model/task FAIL, not a sandbox or framework failure. The tested GLM was an ordinary GPU-resident deployment.

## Practical Context — measured prompt geometry

Eight bounded practical-context/3 probes; 99.105–99.548% of task-specific targets, largest rendered prompt 8,155 tokens. Configured 16,384 is not a useful-context default or maximum.

Occupancy uses the complete native rendered prompt. Marker depths are ascending anonymized percentages under the corresponding fixture basis, controlled-content-relative for Family A; placement error is in percentage points. All 24 Batch 06 preparations met the hard geometry gates; scientific outcomes remain separate.

| Unit | Target tokens | Measured tokens | Occupancy | Marker depths (%) | Max placement error (pp) | Outcome |
|---|---:|---:|---:|---|---:|---|
| `context-family-a-v3-3072-seed-314159` | 3,072 | 3,051 | 99.316% | 1.980, 25.008, 49.819, 74.860, 94.886 | 0.181 | PASS |
| `context-family-a-v3-3072-seed-42` | 3,072 | 3,049 | 99.251% | 2.014, 24.992, 49.917, 74.810, 94.817 | 0.190 | PASS |
| `context-family-a-v3-4096-seed-314159` | 4,096 | 4,074 | 99.463% | 1.998, 24.938, 49.877, 74.692, 94.672 | 0.328 | PASS |
| `context-family-a-v3-4096-seed-42` | 4,096 | 4,064 | 99.219% | 2.003, 25.000, 49.951, 74.901, 94.980 | 0.099 | PASS |
| `context-family-a-v3-8192-seed-314159` | 8,192 | 8,133 | 99.280% | 1.997, 24.985, 49.994, 74.929, 94.897 | 0.103 | BUDGET_LIMITED |
| `context-family-a-v3-8192-seed-42` | 8,192 | 8,132 | 99.268% | 1.997, 24.963, 49.914, 74.926, 94.896 | 0.104 | PASS |
| `context-multidocument-v3-6144-seed-42` | 6,144 | 6,089 | 99.105% | 5.962, 29.923, 43.850, 54.820, 67.942, 81.885, 92.955 | 0.180 | FAIL |
| `context-multidocument-v3-8192-seed-42` | 8,192 | 8,155 | 99.548% | 5.898, 29.822, 43.777, 54.862, 67.750, 81.741, 92.765 | 0.259 | BUDGET_LIMITED |

## Performance — separate measurements

The [structured export](website-publication.json) preserves all six individual observations: three each for `perf-short` and `perf-substantial`, with raw numeric elapsed time, TTFT, usage, native rates, memory observations and timing conditions. Completion accounting includes reasoning tokens. The server reported zero cache hits, not independently verified cold-cache runs. Native rates are not end-to-end throughput; sampled memory is not an allocator peak. No performance-derived capability credit.

## Advanced Coding — independent result

Advanced Coding: 2 PASS / 1 FAIL across three frozen tasks (coding-advanced/2).

- `advanced-module-01`: PASS
- `advanced-repair-multi-01`: PASS
- `advanced-repair-supplied-01`: FAIL

Three isolated frozen module generation and repair tests do not establish general Agentic readiness or autonomous repository operation.

## Tested deployment and provenance

- Event `glm-47-flash-r9700-vulkan-batch06-2026-12-03`; profile `glm-4.7-flash-r9700-vulkan-batch06-on-2026-12-03` and original profile revision `1790d0e50cc3bbfe4510ff3a079055487c52093e6cdb58ae832825df498c5f1f`.
- [Verified GGUF](https://huggingface.co/unsloth/GLM-4.7-Flash-GGUF/tree/0d32489ecb9db6d2a4fc93bd27ef01519f95474d): Q4_K_M, 18,312,339,808 bytes, SHA-256 `29837ed2c0fc5f51981adf8ac8083fcf80743c598381f13e9f06cbad0498b174`, MIT. The converter identifies the original publisher; the exact upstream source revision used for this conversion was not independently attested.
- AMD Radeon AI PRO R9700 / Vulkan, llama.cpp `b12556-50518b64c6f2191a116d2760042f106c4b3387d7`, kernel `7.3.6-200.fc44.x86_64`, Mesa RADV `26.2.8-1.fc44`. Reasoning ON; FlashAttention enabled, one slot, 48/48 transformer layers GPU-resident. Evaluated serve alias `GLM-4.7-Flash-Q4_K_M`.
- Measured execution source `345a401a11a00a4652f1d7c35b1f4f12291c24ced9ed3325ddfb1fe3dd3b6ddd` and fixture `c84c411c6f38ea012f59d123d46a7006414711db850fa24d565c21f87eb471ae` are on-disk snapshots, not interpreter attestation. Reviewer model/provider identity was not exposed and is UNKNOWN.
- Baseline manifest `29be3aa1dd173b08fdda8d02edd5b40f20b8bf5e4d72e159dd0de6db4dfaf5b3`; Coding manifest `27b7511ece600817dc90944d51947bab00e92f05deeeed74eb8ba440e6b56421`. The structured export also binds original section reports and exact profile conditions.
- Exact structured export SHA-256 `0bc1d72139b95b2d349c596a35b50634363b79d625ab709658d4a492166933dd`. Acceptance date 2026-12-04 UTC; private decision-source SHA-256 `65ae627652dff98bf3413fe884641190d5bceac4d535df175e5b5de7e5682377`. Private decision text, raw requests and raw responses are excluded.

This report is a public-safe derivative; original scientific evidence governs. The exporter’s `WEBSITE_READY` is technical eligibility, not a website deployment or permission to synchronize. No composite score, recommended configuration, maximum context or production suitability is asserted.
