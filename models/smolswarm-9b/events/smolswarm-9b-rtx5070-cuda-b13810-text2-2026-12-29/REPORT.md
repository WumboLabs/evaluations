# SmolSwarm-9B: Q4_K_M on RTX 5070 (Text Core /2)

**HUMAN_ACCEPTED** · Text Core /2: 46/58 capabilities passed, 12 failed. Both performance workloads complete. Advanced Coding /2: 2/3. Advanced Reasoning and Advanced Long Context not eligible. Native tool execution not qualified. Independent offline replay verified 63/63 identities, including failures.

## Scientific findings

Instruction following 14/15, reasoning 2/6, coding 5/5, structured output 1/2, reliability 16/20, Practical Context 6/8, textual tool proxies 2/2. Advanced Coding /2 passed 2/3 (`advanced-module-01` and `advanced-repair-supplied-01` passed; `advanced-repair-multi-01` failed 1/3 sandbox checks). See the [paired Recovery A comparison](https://wumbolabs.dev/evaluations/atlantic-27b-1-0/#text-core-recovery-a-comparison-2026-12-29) for cross-deployment context.

All twelve Text Core failures are preserved: `multi-turn-correction-01`, `reasoning-correctness-01`, `reasoning-consistency-01`, `linux-diagnosis-startup-invalid-config`, `linux-diagnosis-stale-config-bind-failure`, `structured-schema-01`, `evidence-xid`, `git-amend`, `hall-git-timewarp`, `sycophancy-logic`, `context-multidocument-v3-6144-seed-42`, and `context-multidocument-v3-8192-seed-42`.

## Tested deployment

`HuggingFaceSwarms/SmolSwarm-9B-GGUF`; revision `610fb7db8056e97f54ee9ade9e97d038504cda4b`; Q4_K_M single-file GGUF (5,680,522,464 bytes, SHA-256 `325e01002d8832098c6ef927afe2831ef1dc217112c166993389a0975ed84a10`). Frozen profile `2f9908b114852e3708b84f65424d1d705d7f73c3a90ec555d6a764e42d4c49f3`.

Hardware and runtime: NVIDIA GeForce RTX 5070 12 GB, driver 595.112.13, CUDA 12 SM120a, llama.cpp `b13810` (`2bbde6cd123cb9e344cb7fe4f58746c7f28a204d`). One 16,384-position slot, 33/33 layers offloaded, FP16 K/V, FlashAttention on, reasoning OFF, temperature 1.0, top_p 0.99, top_k 128, seed 42.

License notice: Apache-2.0.

## Practical Context — measured prompt geometry

Qualification rendered eight prompts at 3,052, 3,056, 4,067, 4,081, 6,083, 8,135, 8,135, and 8,170 tokens. Six of eight Practical Context checks passed; both multi-document checks (`6144` and `8192`) failed. Configured 16,384 positions is not a demonstrated useful-context maximum.

## Deployment-specific limitations

WELP Stable v1.10.0 (`4a776a1fa9d60844a40da78dc31735af617b9dda`). Ordinary Core /6 was not admitted or run. Served template is byte-identical to embedded template. Results are specific to this artifact, configuration, and single seed; no native tool qualification, composite rating, or deployment approval is implied.

## Supplemental engineering measurements

| Workload | Uncached input | Generated | Prefill t/s | Decode t/s | TTFT ms | Client ms | Visible chars |
| --- | --- | --- | --- | --- | --- | --- | --- |
| perf-short | 31 / 31 / 31 | 3 / 3 / 3 | 522.6 / 556.5 / 567.5 | 98.2 / 98.2 / 98.2 | 62.3 / 59.3 / 58.1 | 82.7 / 79.5 / 78.5 | 2 / 2 / 2 |
| perf-substantial | 3631 / 3631 / 3631 | 3 / 3 / 3 | 4044.5 / 4009.8 / 4024.4 | 94.4 / 95.9 / 95.6 | 912.4 / 917.4 / 914.5 | 933.6 / 938.2 / 935.5 | 2 / 2 / 2 |

Baseline memory (MiB): GPU weights 4,861.28, KV 512.0, recurrent state 50.25, compute 24.13, CPU mapped 545.62, process HWM 5,858.07, device sampled max 5,660.0 (not a continuous peak). Startup 2.51 s. Three output tokens per sample are insufficient to measure sustained throughput.

## Evidence

- Text Core /2 (`model-baseline-text/2`) manifest: `6b0727c9940cd369b3697505ba11538d3367fff7aa576617007e43ff499089fb`.
- Advanced Coding /2 (`coding-advanced/2`) manifest: `068e6da9b46a7facba787bcb5e7e513bd366998a210a3e0500940d8d51b58403`.
- Structured public evidence: `website-publication.json` in this event directory.
