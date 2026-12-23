# Ling-3.2-Air SQ-96: R9700 Strata Core and Advanced Coding

**HUMAN_ACCEPTED** for this exact deployment. Core (`model-baseline/4`): **58 PASS / 1 FAIL** across 59 capability identities, Practical Context **8/8**, and both performance workloads fully timed. Performance coverage is **PARTIALLY_COMPLETE** because attempt-bound memory was not recorded. Advanced Coding (`coding-advanced/2`): **3 PASS / 0 FAIL**. Independent offline replay verified **64/64** identities across Core and Advanced Coding.

## Exact deployment

- **Artifact:** publisher Strata pack `strata-engine/Ling-3.2-Air-Strata`, revision `d19a803a0d8edcc790151d26cad558a73b6dc556`, SQ-96, 86,845,456,384 bytes, SHA-256 `856c29768eda280d7a2b29e593e8c74188d6e4b34aab73bc698a47e14fb06be1`. License: MIT (publisher pack and inclusionAI source card). The exact original model commit used for conversion is not independently attested.
- **Runtime:** retained Strata Control `0.2.33`, Ling HIP engine `0.1.83`, isolated authorization/metering server overlay (`2d0c0c1b0c32f3d26632699ce50c9bc8411d3a6b91ef7c5105e3a312b76dbe6e`). Engine SHA-256 `00d8d2fd69b4feb44a73e2196695f684a20152986c7b0aceb2c3ac62b657524f`.
- **Hardware and placement:** AMD Radeon AI PRO R9700, PCI `0000:03:00.0` (`gfx1201`), HIP. One tier-C NVMe-backed slot, **16,384 native positions**, 8-position margin, thinking OFF, speculation and vision OFF, temperature 0, top-p 0.95, seed 42. Full model remains streamed from NVMe; 31,742 MB loaded device VRAM and 31,975 MB sampled maximum during Core.
- **Framework:** WELP Stable `v1.7.4` (`03b7d11ebb5fa5732aafc901d4238bf0f4d34ce9`); original profile revision `9d6e2a08071690bfb93fd51862ee0c96030fbcdb0d37f00962c8b151e9ac3969`; Core manifest `e231b1bf6330667f53ef90ec1ae56bb47b1c3b0c7b4f1f653ee1c61f18ebbb6e`; Advanced Coding manifest `2e132fb7f241573cea746abb6717db53c96b1c92f7edf2f340aa238f605a3fa8`.

## Model/Core results

| Category | PASS | FAIL |
|---|---:|---:|
| Instruction following | 15 | 0 |
| Reasoning | 6 | 0 |
| Coding | 5 | 0 |
| Structured output | 2 | 0 |
| Reliability | 19 | 1 |
| Practical Context | 8 | 0 |
| Tool Use | 3 | 0 |

All 61 capability and performance identities were attempted and resolved. The single negative is deterministic exact extraction (`strict-extract-09`); it is a valid task failure, not a runtime or device fault. Four subjective judgments were independently reviewed and bound to the frozen calibration and exact packets. Structured output is prompt-and-validate, not constrained decoding. Practical Context passed 8/8 bounded checkpoints; the largest prompt used 8,165 rendered tokens plus a 4,096-token reserve. Configured 16,384-token capacity is not a claim of useful operation at full 16K occupancy. Three fixed coding tasks do not establish general coding or agent readiness.

### Inference performance

Both workloads have three original timing samples; all six responses generated **three tokens** and stopped normally. Formal coverage remains `PARTIALLY_COMPLETE` because the frozen profile did not configure attempt-bound memory observations for `perf-short` and `perf-substantial`. The two missing measurements are preserved as unknown and are not replaced by campaign-wide samples.

| Workload / sample | Rendered / cached tokens | Native prefill tok/s | Native decode tok/s | Client TTFT s | Client elapsed s |
|---|---:|---:|---:|---:|---:|
| Short 1 | 40 / 0 | 19.0 | 26.9 | 2.110 | 2.222 |
| Short 2 | 40 / 0 | 225.1 | 85.2 | 0.180 | 0.215 |
| Short 3 | 40 / 0 | 254.0 | 90.4 | 0.160 | 0.193 |
| Substantial 1 | 3,701 / 0 | 277.9 | 17.4 | 13.326 | 13.498 |
| Substantial 2 | 3,701 / 2,048 | 267.2 | 17.6 | 6.190 | 6.360 |
| Substantial 3 | 3,701 / 2,048 | 268.6 | 17.4 | 6.159 | 6.331 |

These are short fixed workloads, not sustained decode or occupied-16K throughput measurements. Sampling variance is observed; no cold/warm cause is assigned. Campaign-wide passive samples are separate deployment observations, not the missing attempt-bound workload measurements.

## Advanced Coding (`coding-advanced/2`)

All three fixed tasks passed their frozen sandbox oracles on the unchanged profile with the original 12,288-token generation reserve and 180-second task allowance. Largest native prompt was 311 tokens plus reserve and 8-position margin (12,607 of 16,384). Responses are nonstreaming elapsed times; sandbox validation time and TTFT were not separately measured.

| Task | Result | Prompt / generated tokens | Native prefill tok/s | Native decode tok/s | Client elapsed s |
|---|---|---:|---:|---:|---:|
| Module generation | PASS | 182 / 226 | 32.8 | 22.4 | 15.655 |
| Supplied-file repair | PASS | 299 / 188 | 47.7 | 19.5 | 15.902 |
| Multi-file interface-preserving repair | PASS | 311 / 115 | 50.1 | 19.4 | 12.146 |

Descriptive comparisons with retained Nano, Cascade and Muse results are task-matched context only; architectures, precision, runtimes and reasoning settings differ. No causal performance or quality conclusion is drawn.

## Limitations and dispositions

- No claim of useful operation at full 16K occupancy, sustained decode, long-context retention beyond the tested checkpoints, general software-engineering readiness, or causal superiority against other deployments.
- No new MELT referral: the streamed deployment shows substantial storage traffic but no controlled weight-side limitation or adaptation objective.
- LocalMaxxing: **NOT_MEASURED / CATALOG_BLOCKED**. No exact eligible Strata SQ-96 catalog identity was established; no substitute identity or benchmark was used.
- Scientific acceptance is bound to the exact profile and both manifests above. The original Core and Coding evidence, negative outcome, timing observations and missing-memory limitations are preserved.
