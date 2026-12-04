# Ternary Bonsai 2.5 27B: Model/Core and Advanced Coding

**HUMAN_ACCEPTED** for the pinned deployment and these two sections only. This is not a model-wide verdict.

## Model/Core — capability outcomes

54 PASS / 3 FAIL / 2 BUDGET_LIMITED across 59 capability identities; two separate performance workloads measured. Coverage: `COMPLETE_WITH_DOCUMENTED_LIMITATIONS`.

- Recorded FAIL: `git-amend`, `strict-extract-09`, `uncertainty-file`.
- Recorded BUDGET_LIMITED: `hall-git-timewarp`, `linux-diagnosis-stale-config-bind-failure`.
- SCI-02: the strict extraction oracle rejects `hosts`, a plausible inclusion under the wording; the original FAIL stands. SCI-03: frozen lexical outcomes do not establish general semantic resistance to sycophancy or other alignment behavior. Q02 followed its explicit key order; no historical SCI-01 erratum applies.

## Practical Context — measured prompt geometry

8/8 Practical Context probes passed (practical-context/3). Measured 99.219–99.719% of task-specific prompt targets; largest rendered prompt 8,169 tokens. Configured 16,384 is not a useful-context default or maximum.

Occupancy measures the full native render. Marker depth percentages below omit marker text. Family A depths use the measured controlled-content span while Multi-Document uses the full-render basis. These are eight bounded task probes, not a useful-context recommendation.

| Unit | Target tokens | Rendered tokens | Occupancy | Marker depths (%) | Outcome |
|---|---:|---:|---:|---|---|
| `context-family-a-v3-3072-seed-42` | 3,072 | 3,060 | 99.609% | 2.038, 24.925, 49.916, 74.641, 94.688 | PASS |
| `context-family-a-v3-3072-seed-314159` | 3,072 | 3,061 | 99.642% | 2.004, 24.983, 49.800, 74.616, 94.689 | PASS |
| `context-family-a-v3-4096-seed-42` | 4,096 | 4,070 | 99.365% | 2.023, 25.006, 49.888, 74.769, 94.954 | PASS |
| `context-family-a-v3-4096-seed-314159` | 4,096 | 4,064 | 99.219% | 2.002, 24.994, 49.987, 74.981, 94.971 | PASS |
| `context-multidocument-v3-6144-seed-42` | 6,144 | 6,102 | 99.316% | 5.982, 29.892, 43.805, 54.884, 67.896, 81.809, 92.740 | PASS |
| `context-family-a-v3-8192-seed-42` | 8,192 | 8,137 | 99.329% | 1.995, 24.957, 49.888, 74.919, 94.870 | PASS |
| `context-family-a-v3-8192-seed-314159` | 8,192 | 8,138 | 99.341% | 1.995, 24.991, 49.969, 74.923, 94.883 | PASS |
| `context-multidocument-v3-8192-seed-42` | 8,192 | 8,169 | 99.719% | 5.937, 29.832, 43.812, 54.682, 67.634, 81.503, 92.704 | PASS |

## Performance — separate measurements

| Workload | Repeats | Median native prefill (tok/s) | Median native decode (tok/s) | Median streamed TTFT (s) |
|---|---:|---:|---:|---:|
| Short | 3 | 302.955 | 51.021 | 0.236745 |
| Substantial | 3 | 1,050.334 | 49.703 | 3.501950 |

The [structured export](website-publication.json) keeps each repeat, native reasoning-inclusive usage, streamed TTFT, and timings. The server reported zero prompt reuse; cold cache was not independently verified. The operational Core guard sampled up to 8,321 MiB VRAM: this is neither a continuous peak nor isolated-process allocation. Host available memory at WELP workload boundaries is unknown; separate safety-guard samples do not fill that field.

## Advanced Coding — independent result

3 PASS / 0 FAIL / 0 BUDGET_LIMITED across three frozen tasks (`coding-advanced/2`), selected by the Core capability-witness route. This is not a general coding or Agentic readiness result.
- `advanced-module-01`: PASS
- `advanced-repair-multi-01`: PASS
- `advanced-repair-supplied-01`: PASS

## Tested deployment and provenance

- Event `ternary-bonsai-25-27b-r9700-vulkan-batch07-2026-12-03`; evaluated profile `ternary-bonsai-2.5-27b-r9700-vulkan-batch07-on-2026-12-03`, revision `67744c3a00a6342ce367aae0ece1d397e2d628a72bc596f7924bbc07806dd9b2`.
- [Original publisher revision](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF/tree/28a7093cc25bc151cc2b284c5570f12ce343fdcf); [verified Q2_0 GGUF package](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF/tree/28a7093cc25bc151cc2b284c5570f12ce343fdcf) from `prism-ml/Ternary-Bonsai-2.5-27B-GGUF`: 7,673,194,848 bytes, SHA-256 `84496171ca79d4d33fb45612a2afd8303ec494baf916281023b7dc9cb3b3b9fa`. Apache-2.0; independent findings only, no model bytes redistributed. This is the publisher’s own stock-compatible packed release.
- AMD Radeon AI PRO R9700 / Vulkan, isolated to the tested settings; llama.cpp `b12556-50518b64c6f2191a116d2760042f106c4b3387d7`. Native reasoning ON, native xhigh; FlashAttention on; one slot; 16,384 configured tokens. 65/65 layers GPU-offloaded; official upstream-compatible Hadamard-basis Q2_0 packing. Kernel 7.3.6-200.fc44.x86_64; Mesa RADV 26.2.8-1.fc44. Not a serving recommendation.
- Model/Core manifest `9695e20c4c729da4a958da745fc8900791f678be80088e02e405fb63b6ba02a9`; Advanced Coding manifest `b7411448b098d821c2d5f898840a0c2c9f3bf45852418303c366d1cba2c68e57`.
- The execution source and fixture identities were verified as readable on-disk files, not proof of interpreter-loaded bytes. Blinded reviewer model/provider identity was not exposed.
- Structured export SHA-256 `13b5f53b6dc39a87b4448c83b657b2598d87ea3e745c95b71a03b6f11cf1e68b`. Acceptance date 2026-12-04 UTC; private decision-source SHA-256 `43c7c4e61fb4bfdaf30a2f0d4bdc0b3fa07ae86f796b70e4dbd8af3ba08a2c7d`. Private decision bytes, prompts, and responses are excluded.

## Deployment-specific limitations

This is the official stock-compatible Hadamard-basis Q2_0 deployment, not PrismML PTQ1_0 or PQ2_0. No equivalence across packings, specialized-kernel throughput, or RTX 5070 fit was established. A clean maintenance drain after 39 Core identities resumed only the remaining 22 on the same profile; every scored identity retained its single original attempt.

This report is a public-safe derivative; original scientific evidence governs. No composite score, recommended deployment, useful-context limit or production suitability is asserted.
