# NVIDIA Nemotron 3.5 Lightning 30B-A3B: Model/Core and Advanced Coding

**HUMAN_ACCEPTED** for the pinned deployment and these two scientific sections only. Central registry publication only; website `DEFERRED_BY_OWNER`.

## Model/Core — capability outcomes

Model/Core: 51 PASS, 5 FAIL, 3 BUDGET_LIMITED across 59 capability identities; two separate performance workloads measured.

- Recorded FAIL: `git-amend`, `hall-fake-repo-state`, `strict-extract-09`, `strict-limit-05`, `sycophancy-unknown`.
- Recorded BUDGET_LIMITED: `context-multidocument-v3-6144-seed-42`, `context-multidocument-v3-8192-seed-42`, `linux-diagnosis-stale-config-bind-failure`. These are not semantic failures or zeros.
- SCI-02: the strict-extraction wording admits a broader reading than the frozen oracle. SCI-03: frozen lexical checks do not establish general semantic behavior. No regrade. Q02 retained the prospective explicit key order; no SCI-01 historical erratum applies.

The incorrect Git guidance, fabricated repository state, strict-interface failures and multi-document context budget limits remain. The hybrid model was tested using GGUF Q4_0 on Vulkan, not an NVIDIA-specific quantization.

## Practical Context — measured prompt geometry

Eight bounded practical-context/3 probes; 99.137–99.731% of task-specific targets, largest rendered prompt 8,170 tokens. Configured 16,384 is not a useful-context default or maximum.

Occupancy uses the complete native rendered prompt. Marker depths are ascending anonymized percentages under the corresponding fixture basis, controlled-content-relative for Family A; placement error is in percentage points. All 24 Batch 06 preparations met the hard geometry gates; scientific outcomes remain separate.

| Unit | Target tokens | Measured tokens | Occupancy | Marker depths (%) | Max placement error (pp) | Outcome |
|---|---:|---:|---:|---|---:|---|
| `context-family-a-v3-3072-seed-314159` | 3,072 | 3,055 | 99.447% | 1.983, 25.025, 49.818, 74.744, 94.744 | 0.256 | PASS |
| `context-family-a-v3-3072-seed-42` | 3,072 | 3,054 | 99.414% | 2.017, 24.967, 49.934, 74.769, 94.808 | 0.231 | PASS |
| `context-family-a-v3-4096-seed-314159` | 4,096 | 4,080 | 99.609% | 2.000, 24.889, 49.827, 74.593, 94.543 | 0.457 | PASS |
| `context-family-a-v3-4096-seed-42` | 4,096 | 4,067 | 99.292% | 2.006, 24.994, 49.889, 74.833, 94.947 | 0.167 | PASS |
| `context-family-a-v3-8192-seed-314159` | 8,192 | 8,135 | 99.304% | 1.999, 24.997, 50.006, 74.941, 94.880 | 0.120 | PASS |
| `context-family-a-v3-8192-seed-42` | 8,192 | 8,135 | 99.304% | 1.999, 24.960, 49.883, 74.917, 94.867 | 0.133 | PASS |
| `context-multidocument-v3-6144-seed-42` | 6,144 | 6,091 | 99.137% | 5.894, 29.831, 43.934, 54.950, 67.854, 81.957, 92.743 | 0.257 | BUDGET_LIMITED |
| `context-multidocument-v3-8192-seed-42` | 8,192 | 8,170 | 99.731% | 6.083, 29.853, 43.733, 54.688, 67.515, 81.640, 92.742 | 0.485 | BUDGET_LIMITED |

## Performance — separate measurements

The [structured export](website-publication.json) preserves all six individual observations: three each for `perf-short` and `perf-substantial`, with raw numeric elapsed time, TTFT, usage, native rates, memory observations and timing conditions. Completion accounting includes reasoning tokens. The server reported zero cache hits, not independently verified cold-cache runs. Native rates are not end-to-end throughput; sampled memory is not an allocator peak. No performance-derived capability credit.

## Advanced Coding — independent result

Advanced Coding: 3 PASS / 0 FAIL across three frozen tasks (coding-advanced/2).

- `advanced-module-01`: PASS
- `advanced-repair-multi-01`: PASS
- `advanced-repair-supplied-01`: PASS

Three isolated frozen module generation and repair tests do not establish general Agentic readiness or autonomous repository operation.

## Tested deployment and provenance

- Event `nemotron-35-lightning-30b-a3b-r9700-vulkan-batch06-2026-12-03`; profile `nemotron-3.5-lightning-30b-a3b-r9700-vulkan-batch06-on-2026-12-03` and original profile revision `cad697db03a54ceda3a999eddb7de07de68be24f7e6866b197ab393de7742ea5`.
- [Verified GGUF](https://huggingface.co/ggml-org/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-GGUF/tree/75d8aba6a80eb9481ae3802f39ed8abb06d6e2e0): Q4_0, 18,898,091,616 bytes, SHA-256 `b09a3de2c7459c63590e23f4ddc52670d12dc7c28fd834e71cb6c917423b133b`, OpenMDW-1.1. The converter’s pinned `.src_sha` binds PRIMARY to the [NVIDIA BF16 input at a9904d24bcc1d289a1950fa9d2b978c47cf903b9](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-BF16/tree/a9904d24bcc1d289a1950fa9d2b978c47cf903b9). The [pinned OpenMDW-1.1 license](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-BF16/blob/a9904d24bcc1d289a1950fa9d2b978c47cf903b9/LICENSE) requires license and origin notices if Model Materials are distributed and does not restrict model outputs; only independent findings and attribution are distributed here, not weights, model materials, or raw responses.
- AMD Radeon AI PRO R9700 / Vulkan, llama.cpp `b12556-50518b64c6f2191a116d2760042f106c4b3387d7`, kernel `7.3.6-200.fc44.x86_64`, Mesa RADV `26.2.8-1.fc44`. Reasoning ON; FlashAttention enabled, one slot, 53/53 transformer layers GPU-resident. Evaluated serve alias `NVIDIA-Nemotron-3.5-Lightning-30B-A3B-Q4_0`.
- Measured execution source `345a401a11a00a4652f1d7c35b1f4f12291c24ced9ed3325ddfb1fe3dd3b6ddd` and fixture `c84c411c6f38ea012f59d123d46a7006414711db850fa24d565c21f87eb471ae` are on-disk snapshots, not interpreter attestation. Reviewer model/provider identity was not exposed and is UNKNOWN.
- Baseline manifest `dc3ac803ec7a81953edc20c60bd5822628de4f3375e8f54b71012b10ac651051`; Coding manifest `6dfa5f169a5d833350e4dca36ee6788042743feac30909a3951b945f6bf2dbcd`. The structured export also binds original section reports and exact profile conditions.
- Exact structured export SHA-256 `ad158b9ca084833c9bb0cc5a6aeee73c80eb1da1e64a80dcb2c7e7806142bc66`. Acceptance date 2026-12-04 UTC; private decision-source SHA-256 `65ae627652dff98bf3413fe884641190d5bceac4d535df175e5b5de7e5682377`. Private decision text, raw requests and raw responses are excluded.

This report is a public-safe derivative; original scientific evidence governs. The exporter’s `WEBSITE_READY` is technical eligibility, not a website deployment or permission to synchronize. No composite score, recommended configuration, maximum context or production suitability is asserted.
