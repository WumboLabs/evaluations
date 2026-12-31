# Affine-I-9B: Q4_K_M on RTX 5070 (Text Core /2)

**HUMAN_ACCEPTED** · Text Core /2: 49/58 capabilities passed, 9 failed. Both performance workloads complete. Advanced Coding /2: 2/3. Advanced Reasoning /1: 3/3. Advanced Long Context not eligible. Native tool execution not qualified. Independent offline replay verified 66/66 identities, including failures.

## Scientific findings

Instruction following 14/15, reasoning 4/6, coding 5/5, structured output 2/2, reliability 16/20, Practical Context 6/8, textual tool proxies 2/2. Advanced Coding /2 passed 2/3 (`advanced-module-01` failed 6/10 isolated sandbox checks; both repairs passed). Advanced Reasoning /1 passed 3/3 (`advanced-constraints-01`, `advanced-evidence-01`, `advanced-revision-01`). See the [paired Recovery A comparison](https://wumbolabs.dev/evaluations/atlantic-27b-1-0/#text-core-recovery-a-comparison-2026-12-29) for cross-deployment context.

All nine Text Core failures are preserved: `Q06`, `linux-diagnosis-startup-invalid-config`, `linux-diagnosis-stale-config-bind-failure`, `hall-fake-package`, `strict-extract-09`, `strict-limit-05`, `sycophancy-unknown`, `context-multidocument-v3-6144-seed-42`, and `context-multidocument-v3-8192-seed-42`.

## Tested deployment

`ggufvault/Affine-I-9B-GGUF`; revision `2a758b82360ac2be6282dec0d53aeac972b7dd44`; Q4_K_M single-file GGUF (6,435,907,520 bytes, SHA-256 `a0144a66cc2de0ffba4d6c6c6bb7c496b44ca64ae8850c54452edd7a3b686705`). Frozen profile `608a613c6e12eb2d4d6d64a4a056987af5673504c1e34b4eff062d653c413fe8`.

Hardware and runtime: NVIDIA GeForce RTX 5070 12 GB, driver 595.112.13, CUDA 12 SM120a, llama.cpp `b13810` (`2bbde6cd123cb9e344cb7fe4f58746c7f28a204d`). One 16,384-position slot, 34/34 layers offloaded, FP16 K/V, FlashAttention on, reasoning ON, temperature 0.6, top_p 0.95, top_k 20, seed 42.

License notices: original model MIT, quantized artifact Apache-2.0; both notices preserved.

## Practical Context — measured prompt geometry

Qualification rendered eight prompts at 3,054, 3,055, 4,065, 4,078, 6,095, 8,135, 8,134, and 8,164 tokens. Six of eight Practical Context checks passed; both multi-document checks (`6144` and `8192`) failed due to fenced output breaking strict response contracts. Configured 16,384 positions is not a demonstrated useful-context maximum.

## Deployment-specific limitations

WELP Stable v1.10.0 (`4a776a1fa9d60844a40da78dc31735af617b9dda`). Ordinary Core /6 was not admitted or run. Served template omits one trailing LF relative to embedded template (no operator edits). Results are specific to this artifact, configuration, and single seed; no native tool qualification, composite rating, or deployment approval is implied.

## Supplemental engineering measurements

| Workload | Uncached input | Generated | Prefill t/s | Decode t/s | TTFT ms | Client ms | Visible chars |
| --- | --- | --- | --- | --- | --- | --- | --- |
| perf-short | 26 / 26 / 26 | 23 / 23 / 23 | 470.1 / 463.1 / 472.2 | 103.1 / 103.0 / 103.0 | 69.5 / 70.1 / 68.8 | 272.2 / 273.4 / 271.5 | 2 / 2 / 2 |
| perf-substantial | 3626 / 3626 / 3626 | 31 / 31 / 31 | 4118.7 / 4097.6 / 4100.8 | 101.1 / 101.2 / 101.2 | 902.4 / 903.3 / 907.5 | 1188.3 / 1188.9 / 1193.2 | 2 / 2 / 2 |

Baseline memory (MiB): GPU weights 5,096.67, KV 512.0, recurrent state 50.25, compute 24.1, CPU mapped 1,030.62, process HWM 6,579.14, device sampled max 5,896.0 (not a continuous peak). Startup 2.83 s. Two visible characters per performance response; not a sustained throughput benchmark.

## Evidence

- Text Core /2 (`model-baseline-text/2`) manifest: `7634f0f23f5837722e207f373317908061e0c13a99048768945fbf974963ec67`.
- Advanced Coding /2 (`coding-advanced/2`) manifest: `b7a9c5bd9a1ea0a9467a8d2c31ff36e9a070dbf2391df367aace9c1ffdef837c`.
- Advanced Reasoning /1 (`reasoning-advanced/1`) manifest: `4a6336c3a7f08ec100e987aea649b7add40780ebad762d9ac329cb7b6c9c6dc4`.
- Structured public evidence: `website-publication.json` in this event directory.
