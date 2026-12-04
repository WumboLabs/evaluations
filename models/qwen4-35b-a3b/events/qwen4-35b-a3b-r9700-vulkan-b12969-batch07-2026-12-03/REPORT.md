# Qwen4-35B-A3B: Model/Core and Advanced Coding

**HUMAN_ACCEPTED** for the pinned deployment and these two sections only. This is not a model-wide verdict.

## Model/Core — capability outcomes

50 PASS / 9 FAIL / 0 BUDGET_LIMITED across 59 capability identities; two separate performance workloads measured. Coverage: `COMPLETE`.

- Recorded FAIL: `context-family-a-v3-3072-seed-42`, `git-amend`, `hall-fake-package`, `hall-git-timewarp`, `instruction-conflict-01`, `linux-diagnosis-stale-config-bind-failure`, `linux-diagnosis-startup-invalid-config`, `strict-extract-09`, `strict-limit-05`.
- Recorded BUDGET_LIMITED: none.
- SCI-02: the strict extraction oracle rejects `hosts`, a plausible inclusion under the wording; the original FAIL stands. SCI-03: frozen lexical outcomes do not establish general semantic resistance to sycophancy or other alignment behavior. Q02 followed its explicit key order; no historical SCI-01 erratum applies.

## Practical Context — measured prompt geometry

7/8 Practical Context probes passed (practical-context/3). Measured 99.170–99.658% of task-specific prompt targets; largest rendered prompt 8,164 tokens. Configured 16,384 is not a useful-context default or maximum.

Occupancy measures the full native render. Marker depth percentages below omit marker text. Family A depths use the measured controlled-content span while Multi-Document uses the full-render basis. These are eight bounded task probes, not a useful-context recommendation.

| Unit | Target tokens | Rendered tokens | Occupancy | Marker depths (%) | Outcome |
|---|---:|---:|---:|---|---|
| `context-family-a-v3-3072-seed-42` | 3,072 | 3,053 | 99.382% | 2.025, 24.967, 49.934, 74.734, 94.721 | FAIL |
| `context-family-a-v3-3072-seed-314159` | 3,072 | 3,058 | 99.544% | 1.989, 24.992, 49.785, 74.677, 94.697 | PASS |
| `context-family-a-v3-4096-seed-42` | 4,096 | 4,069 | 99.341% | 2.011, 24.975, 49.876, 74.826, 94.935 | PASS |
| `context-family-a-v3-4096-seed-314159` | 4,096 | 4,080 | 99.609% | 2.005, 24.882, 49.839, 74.622, 94.528 | PASS |
| `context-multidocument-v3-6144-seed-42` | 6,144 | 6,093 | 99.170% | 6.122, 29.772, 44.001, 54.850, 67.881, 81.815, 92.828 | PASS |
| `context-family-a-v3-8192-seed-42` | 8,192 | 8,136 | 99.316% | 2.001, 24.966, 49.883, 74.910, 94.861 | PASS |
| `context-family-a-v3-8192-seed-314159` | 8,192 | 8,133 | 99.280% | 1.990, 25.000, 50.012, 74.951, 94.896 | PASS |
| `context-multidocument-v3-8192-seed-42` | 8,192 | 8,164 | 99.658% | 6.039, 29.728, 43.790, 54.618, 67.577, 81.651, 92.638 | PASS |

## Performance — separate measurements

| Workload | Repeats | Median native prefill (tok/s) | Median native decode (tok/s) | Median streamed TTFT (s) |
|---|---:|---:|---:|---:|
| Short | 3 | 349.043 | 90.050 | 0.119138 |
| Substantial | 3 | 2,083.497 | 89.837 | 1.751290 |

The [structured export](website-publication.json) keeps each repeat, native reasoning-inclusive usage, streamed TTFT, and timings. The server reported zero prompt reuse; cold cache was not independently verified. The operational Core guard sampled up to 19,280 MiB VRAM: this is neither a continuous peak nor isolated-process allocation. Host available memory at WELP workload boundaries is unknown; separate safety-guard samples do not fill that field.

## Advanced Coding — independent result

3 PASS / 0 FAIL / 0 BUDGET_LIMITED across three frozen tasks (`coding-advanced/2`), selected by the Core capability-witness route. This is not a general coding or Agentic readiness result.
- `advanced-module-01`: PASS
- `advanced-repair-multi-01`: PASS
- `advanced-repair-supplied-01`: PASS

## Tested deployment and provenance

- Event `qwen4-35b-a3b-r9700-vulkan-b12969-batch07-2026-12-03`; evaluated profile `qwen4-35b-a3b-r9700-vulkan-b12969-batch07-on-2026-12-03`, revision `ec1753dddf70df5ad3d13a1eb1a4a5caca04994be647773cd744f12f66d2d9c0`.
- [Original publisher revision](https://huggingface.co/Qwen/Qwen4-35B-A3B/tree/c06f0c19d9411aba77f8d5948f69ae825c7161cb); [verified UD-IQ4_XS GGUF package](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/tree/0813a7b787906bca5b033be7a99fc952497374c5) from `unsloth/Qwen4-35B-A3B-GGUF`: 20,516,282,464 bytes, SHA-256 `513d029c8c267ee07c9d6742dd9958629bb73d4046604524ce3a6734b813120c`; 11,520,258,240 bytes, SHA-256 `419b93856e79a6f2338160d98d3b6b75042c57786af92c3010405b7b808dc4b4`. Apache-2.0; independent findings only, no model bytes redistributed. The exact upstream input revision for the conversion was not independently attested.
- AMD Radeon AI PRO R9700 / Vulkan, isolated to the tested settings; llama.cpp `b12969-74e7f44650e264c311e777cd894e24f9847dc050`. Native reasoning ON, native high default; FlashAttention on; one slot; 16,384 configured tokens. 42/42 layers GPU-offloaded; n-gram table explicitly CPU-mapped, not proven resident in physical RAM. Kernel 7.3.6-200.fc44.x86_64; Mesa RADV 26.2.8-1.fc44. Not a serving recommendation.
- Model/Core manifest `3caaf294975ee6272a6ffba034ebb5425173c1dee93082ee7ed52bcba6804409`; Advanced Coding manifest `655048cbe873fdd14c1131854a83f1a38365f452c6f6d361617bd0fafec5c4f1`.
- The execution source and fixture identities were verified as readable on-disk files, not proof of interpreter-loaded bytes. Blinded reviewer model/provider identity was not exposed.
- Structured export SHA-256 `9f8a3e24f9c0a60ab2bee92d9cf543b3d54d00d32226da4fff97477f5e2a4371`. Acceptance date 2026-12-04 UTC; private decision-source SHA-256 `43c7c4e61fb4bfdaf30a2f0d4bdc0b3fa07ae86f796b70e4dbd8af3ba08a2c7d`. Private decision bytes, prompts, and responses are excluded.

## Deployment-specific limitations

The verified two-shard UD-IQ4_XS pack totals 32,036,540,704 bytes. A separate initial stopped smoke observed 72 kB of process swap and transient memory/I/O pressure before generation; the scored Core window sampled 0 kB process swap. The b12969 Vulkan release is isolated and model-specific, not a global promotion, general backend-equivalence result, or reproducible-build attestation. The largest measured prompt was 8,164 tokens; neither useful 16K nor local feasibility at the advertised 1M was demonstrated.

This report is a public-safe derivative; original scientific evidence governs. No composite score, recommended deployment, useful-context limit or production suitability is asserted.
