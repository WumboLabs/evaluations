### Recovery B: coding, context and response costs on three GPUs

[Loyal](https://wumbolabs.dev/evaluations/loyal-6gb-ptq1-0/#loyal-6gb-ptq1-0-rtx5070-cuda-prism751851b-text2-2026-12-30) passed 50/58 on the RTX 5070, [Atlantic Lite](https://wumbolabs.dev/evaluations/atlantic-lite-4b/#atlantic-lite-4b-rtx2060super-cuda-b13735-text2-2026-12-30) 48/58 on the RTX 2060 SUPER and [Mistral Small](https://wumbolabs.dev/evaluations/mistral-small-3-2-24b-instruct-2506/#mistral-small-3-2-24b-instruct-2506-q4km-r9700-vulkan-b13735-text2-2026-12-30) 39/58 on the R9700. All three passed technical admission at 16,384 positions with FP16 K/V. Nine sections, six completed performance workloads, 198/198 replayed identities. WELP v1.11.1 Text Core /2 only, not ordinary Core, native tools or Agentic. [Seven-model comparison](https://wumbolabs.dev/evaluations/atlantic-lite-4b/#seven-model-text-core-recovery-2026-12-30).

Loyal passed five common tasks that Atlantic Lite failed, while Lite passed four that Loyal failed; 44 joint passes, four joint failures and one unscored comparison. Lite’s Q12 exhausted 4,096 tokens after 42.42 seconds and 11,294 reasoning characters with no visible answer. This was a valid budget limit, not a semantic failure. Against Mistral, Loyal had 13 unique passes versus two. Different hardware and reasoning modes prevent attributing these differences to quantization.

#### Advanced results and response cost

| Deployment | Advanced Coding | Client total | Advanced Reasoning | Advanced Long Context |
| --- | --- | --- | --- | --- |
| Loyal | 3/3 | 8.51 s | Not eligible | 3/3 |
| Atlantic Lite | 2/3 | 29.91 s | 2/3 | 1/3 |
| Mistral Small | 2/3 | 14.90 s | Not eligible | Not eligible |

Only Loyal passed the supplied repair. The other two passed two of four executable checks. Client totals exclude sandbox and validation; time to verified correctness was not measured separately. Advanced retention, retrieval and synthesis used 10,360 / 6,941 / 6,970 rendered tokens for Loyal and 10,358 / 6,939 / 6,968 for Lite. Lite passed synthesis only.

#### All performance samples in dispatch order

Each cell lists the three original samples. First byte and first observed token (TTFT) are different observations, even when they round alike. First visible answer latency is unknown. All responses had two visible characters. No input tokens were cached. Native decode is not delivered visible throughput; three generated tokens do not measure sustained speed.

**Loyal 6GB 27B**

| Measurement | Short | Substantial |
| --- | --- | --- |
| Rendered tokens | 31 / 31 / 31 | 3631 / 3631 / 3631 |
| Generated tokens | 3 / 3 / 3 | 3 / 3 / 3 |
| Reasoning characters | 0 / 0 / 0 | 0 / 0 / 0 |
| Native prefill, tok/s | 211.81 / 250.72 / 279.22 | 1499.55 / 1497.07 / 1503.86 |
| Native decode, tok/s | 73.21 / 73.22 / 73.27 | 67.34 / 70.44 / 70.74 |
| First byte, ms | 149.96 / 126.67 / 114.82 | 2443.93 / 2447.57 / 2436.71 |
| TTFT, ms | 150.06 / 126.71 / 114.95 | 2444.04 / 2447.66 / 2436.78 |
| Complete, ms | 177.42 / 154.28 / 142.21 | 2473.91 / 2476.32 / 2465.12 |

**Atlantic Lite 4B 1.0**

| Measurement | Short | Substantial |
| --- | --- | --- |
| Rendered tokens | 29 / 29 / 29 | 3629 / 3629 / 3629 |
| Generated tokens | 122 / 122 / 122 | 70 / 70 / 70 |
| Reasoning characters | 397 / 397 / 397 | 180 / 180 / 180 |
| Native prefill, tok/s | 400.01 / 391.72 / 397.21 | 1931.24 / 1921.08 / 1922.14 |
| Native decode, tok/s | 99.77 / 99.57 / 99.55 | 93.79 / 93.88 / 93.85 |
| First byte, ms | 76.48 / 77.30 / 76.42 | 1892.90 / 1901.72 / 1900.30 |
| TTFT, ms | 76.59 / 77.36 / 76.51 | 1893.00 / 1901.81 / 1900.41 |
| Complete, ms | 1290.36 / 1294.04 / 1293.96 | 2629.20 / 2637.82 / 2636.20 |

**Mistral Small 3.2 24B Instruct 2506**

| Measurement | Short | Substantial |
| --- | --- | --- |
| Rendered tokens | 526 / 526 / 526 | 4366 / 4366 / 4366 |
| Generated tokens | 3 / 3 / 3 | 3 / 3 / 3 |
| Reasoning characters | 0 / 0 / 0 | 0 / 0 / 0 |
| Native prefill, tok/s | 1217.28 / 1216.58 / 1217.20 | 1288.86 / 1299.69 / 1304.27 |
| Native decode, tok/s | 41.02 / 40.72 / 40.79 | 39.02 / 39.03 / 39.13 |
| First byte, ms | 434.69 / 435.69 / 434.85 | 3392.14 / 3363.86 / 3351.67 |
| TTFT, ms | 434.82 / 435.77 / 434.97 | 3392.25 / 3363.97 / 3351.77 |
| Complete, ms | 483.59 / 485.00 / 483.98 | 3443.46 / 3415.25 / 3403.02 |

#### Attempt-bound memory

Before → after, MiB. These are workload boundaries, not continuous peaks. NVIDIA observations also identify the serving process. AMD process attribution was unavailable. Per-deployment reports separate buffers, CPU mappings, RSS and sampled device occupancy.

| Deployment | Workload | Device | Process |
| --- | --- | --- | --- |
| Loyal 6GB 27B | short | 8120.0 → 8120.0 | 8110.0 → 8110.0 |
| Loyal 6GB 27B | substantial | 8120.0 → 8120.0 | 8110.0 → 8110.0 |
| Atlantic Lite 4B 1.0 | short | 3484.0 → 3484.0 | 3480.0 → 3480.0 |
| Atlantic Lite 4B 1.0 | substantial | 3484.0 → 3484.0 | 3480.0 → 3480.0 |
| Mistral Small 3.2 24B Instruct 2506 | short | 16014.0 → 16016.0 | Unknown |
| Mistral Small 3.2 24B Instruct 2506 | substantial | 16016.0 → 16016.0 | Unknown |

Baseline device maxima were 8,120 / 3,484 / 16,037.39 MiB respectively. Lite reached 3,494 MiB in Advanced Long Context. It is a low-memory option, not a guarantee of concurrent Plex operation. All comparisons are deployment-specific.
