### Text Core Recovery A: four deployments under `model-baseline-text/2`

Four previously blocked Q4_K_M deployments were evaluated under explicit **WELP Text Core /2** (`model-baseline-text/2`) on WELP Stable v1.10.0 (`4a776a1fa9d60844a40da78dc31735af617b9dda`). All eleven finalized scientific sections and eight performance workloads were accepted with original failures and limitations retained. Independent offline replay verified all 261 identities (66 + 63 + 69 + 63).

- **RTX 5070 12 GB (CUDA b13810):** [Affine-I-9B](https://wumbolabs.dev/evaluations/affine-i-9b/#affine-i-9b-rtx5070-cuda-b13810-text2-2026-12-29) (reasoning ON) · [SmolSwarm-9B](https://wumbolabs.dev/evaluations/smolswarm-9b/#smolswarm-9b-rtx5070-cuda-b13810-text2-2026-12-29) (reasoning OFF)
- **Radeon AI PRO R9700 32 GB (Vulkan b13735):** [Atlantic 27B 1.0](https://wumbolabs.dev/evaluations/atlantic-27b-1-0/#atlantic-27b-1-0-q4km-r9700-vulkan-b13735-text2-2026-12-29-r2) (reasoning ON, `-r2`) · [Hermes 4 14B](https://wumbolabs.dev/evaluations/hermes-4-14b/#hermes-4-14b-q4km-r9700-vulkan-b13735-text2-2026-12-29) (reasoning OFF)

#### Accepted section outcomes

| Deployment | Hardware / runtime | Reasoning | IF /15 | Reason /6 | Code /5 | Schema /2 | Rel. /20 | Context /8 | Text proxies /2 | Text /58 | Advanced | Replay |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Affine-I-9B | RTX 5070 / CUDA b13810 | ON | 14 | 4 | 5 | 2 | 16 | 6 | 2 | 49 | Coding 2/3; Reasoning 3/3 | 66/66 |
| SmolSwarm-9B | RTX 5070 / CUDA b13810 | OFF | 14 | 2 | 5 | 1 | 16 | 6 | 2 | 46 | Coding 2/3 | 63/63 |
| Atlantic 27B 1.0 (`-r2`) | R9700 / Vulkan b13735 | ON | 15 | 6 | 5 | 2 | 17 | 8 | 2 | 55 | Coding 3/3; Reasoning 3/3; LC 2/3 | 69/69 |
| Hermes 4 14B | R9700 / Vulkan b13735 | OFF | 14 | 3 | 4 | 2 | 13 | 1 | 2 | 39 | Coding 3/3 | 63/63 |

#### Memory, latency, and practical scope

| Deployment | GPU weights MiB | KV MiB | RS MiB | Sampled device max MiB | Perf short client ms | Perf substantial client ms | Adv Coding client s |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Affine-I-9B | 5,096.67 | 512.0 | 50.25 | 5,896.0 | 272.2 | 1,188.9 | 9.80 |
| SmolSwarm-9B | 4,861.28 | 512.0 | 50.25 | 5,660.0 | 79.5 | 935.5 | 5.11 |
| Atlantic 27B 1.0 | 15,273.95 | 1,024.0 | 149.62 | 16,632.61 | 1,561.7 | 5,288.1 | 72.82 |
| Hermes 4 14B | 8,161.75 | 2,560.0 | — | 10,898.45 | 96.9 | 1,837.8 | 8.88 |

Atlantic 27B 1.0 delivered the strongest text result (55/58, passing all reasoning, context, coding, and instruction checks) but took 72.82 client seconds across three Advanced Coding responses and missed `advanced-lc-retention-01`. On the RTX 5070, Affine-I-9B was the only candidate to qualify for and pass Advanced Reasoning (3/3), while SmolSwarm-9B finished faster with weaker reasoning. Hermes 4 14B passed Advanced Coding 3/3 quickly (8.88 s) but missed 19/58 Text Core checks, including strict-form context responses and fictitious API/behavior claims.

#### Comparison conditions and claim boundaries

These are four separate hardware/runtime/sampler deployments, **not** a controlled ablation of reasoning mode or model size. Configured 16,384-position slots are not demonstrated useful-context maximums. Performance workloads emitted only two visible characters per response and are not sustained throughput benchmarks. Device-wide R9700 samples cannot isolate the process peak. Ordinary Core /6 and native tool execution were not qualified here. No composite ranking or deployment approval is implied.
