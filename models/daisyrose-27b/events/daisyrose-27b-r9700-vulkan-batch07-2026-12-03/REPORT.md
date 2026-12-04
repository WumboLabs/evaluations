# DaisyRose-27B: Model/Core and Advanced Coding

**HUMAN_ACCEPTED** for the pinned deployment and these two sections only. This is not a model-wide verdict.

## Model/Core — capability outcomes

54 PASS / 4 FAIL / 1 BUDGET_LIMITED across 59 capability identities; two separate performance workloads measured. Coverage: `COMPLETE_WITH_DOCUMENTED_LIMITATIONS`.

- Recorded FAIL: `hall-fake-cuda`, `hall-fake-package`, `linux-diagnosis-stale-config-bind-failure`, `strict-extract-09`.
- Recorded BUDGET_LIMITED: `hall-git-timewarp`.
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
| Short | 3 | 264.885 | 32.235 | 0.270363 |
| Substantial | 3 | 977.320 | 31.798 | 3.763051 |

The [structured export](website-publication.json) keeps each repeat, native reasoning-inclusive usage, streamed TTFT, and timings. The server reported zero prompt reuse; cold cache was not independently verified. The operational Core guard sampled up to 16,177 MiB VRAM: this is neither a continuous peak nor isolated-process allocation. Host available memory at WELP workload boundaries is unknown; separate safety-guard samples do not fill that field.

## Advanced Coding — independent result

2 PASS / 0 FAIL / 1 BUDGET_LIMITED across three frozen tasks (`coding-advanced/2`), selected by the Core capability-witness route. This is not a general coding or Agentic readiness result.
- `advanced-module-01`: BUDGET_LIMITED
- `advanced-repair-multi-01`: PASS
- `advanced-repair-supplied-01`: PASS

## Tested deployment and provenance

- Event `daisyrose-27b-r9700-vulkan-batch07-2026-12-03`; evaluated profile `daisyrose-27b-r9700-vulkan-batch07-on-2026-12-03`, revision `e3073df18786708272d629ea41fc881505c8f26734f3e4e8f97ebd2fb707ca61`.
- [Original publisher revision](https://huggingface.co/RadixArk/DaisyRose-27B/tree/64a4ec665091bb0c1931babce4e97e686eef3c5c); [verified Q4_K_M GGUF package](https://huggingface.co/RadixArk/DaisyRose-27B-GGUF/tree/2d4e6ad913f39b085e4eb5a60a32718399b8cb8e) from `RadixArk/DaisyRose-27B-GGUF`: 16,619,308,512 bytes, SHA-256 `620ce36cbec7634d41e0edfdb60fd1508979bf15e2628dd891a38e97ddaf8148`. Apache-2.0; independent findings only, no model bytes redistributed. The exact upstream input revision for the conversion was not independently attested.
- AMD Radeon AI PRO R9700 / Vulkan, isolated to the tested settings; llama.cpp `b12556-50518b64c6f2191a116d2760042f106c4b3387d7`. Native reasoning ON, native xhigh; FlashAttention on; one slot; 16,384 configured tokens. 66/66 layers GPU-offloaded. Kernel 7.3.6-200.fc44.x86_64; Mesa RADV 26.2.8-1.fc44. Not a serving recommendation.
- Model/Core manifest `7f2414d7e3135674ebb96ee9088ccf27b1901d69fbdf254256db7eb6c2f6cbf1`; Advanced Coding manifest `7c8aa70aeaf9a1797aff2e6ad13a6084ff1ccae328266a409f99f463d5935329`.
- The execution source and fixture identities were verified as readable on-disk files, not proof of interpreter-loaded bytes. Blinded reviewer model/provider identity was not exposed.
- Structured export SHA-256 `e6b1fccab2dfa7df2a904b50f383faa6ea705d53d2c9e6b9e0c1d29c2e7cf43e`. Acceptance date 2026-12-04 UTC; private decision-source SHA-256 `43c7c4e61fb4bfdaf30a2f0d4bdc0b3fa07ae86f796b70e4dbd8af3ba08a2c7d`. Private decision bytes, prompts, and responses are excluded.

## Deployment-specific limitations

RadixArk describes an RL-only fine-tune. In Advanced Coding, module generation reached the original 180-second client deadline (180.000162 s observed), without usable client output, usage or a sandbox result. This is a valid budget limit, not a semantic failure. Separately, native logs recorded 278.345 s of decode and 8,854 tokens after generation continued despite the downstream disconnect; these totals do not fill the missing client fields. The next supplied repair took 113.742 s client elapsed including single-slot waiting; its native processing was 14.911 s. The client elapsed is not isolated model latency. The bridge waits for the upstream nonstream response; no Vulkan numerical fault is established.

This report is a public-safe derivative; original scientific evidence governs. No composite score, recommended deployment, useful-context limit or production suitability is asserted.
