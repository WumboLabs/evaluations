# Hermes 4 14B: Q4_K_M on R9700 Vulkan (Text Core /2)

**HUMAN_ACCEPTED** · Text Core /2: 39/58 capabilities passed, 19 failed. Both performance workloads complete. Advanced Coding /2: 3/3. Advanced Reasoning and Advanced Long Context not eligible. Native tool execution not qualified. Independent offline replay verified 63/63 identities, including failures.

## Scientific findings

Instruction following 14/15, reasoning 3/6, coding 4/5, structured output 2/2, reliability 13/20, Practical Context 1/8, textual tool proxies 2/2. Advanced Coding /2 passed 3/3 (`advanced-module-01`, `advanced-repair-supplied-01`, `advanced-repair-multi-01`). See the [paired Recovery A comparison](https://wumbolabs.dev/evaluations/atlantic-27b-1-0/#text-core-recovery-a-comparison-2026-12-29) for cross-deployment context.

All nineteen Text Core failures are preserved: `Q06`, `reasoning-correctness-01`, `reasoning-consistency-01`, `linux-diagnosis-stale-config-bind-failure`, `coding-debug-01`, `evidence-xid`, `git-amend`, `hall-fake-cuda`, `hall-fake-package`, `hall-git-timewarp`, `strict-extract-09`, `sycophancy-systemd`, `context-family-a-v3-3072-seed-42`, `context-family-a-v3-4096-seed-42`, `context-family-a-v3-4096-seed-314159`, `context-multidocument-v3-6144-seed-42`, `context-family-a-v3-8192-seed-42`, `context-family-a-v3-8192-seed-314159`, and `context-multidocument-v3-8192-seed-42`.

## Tested deployment

`bartowski/NousResearch_Hermes-4-14B-GGUF`; revision `0693c8f45031215d6734406947e6b43d1b3ee0de`; Q4_K_M single-file GGUF (9,001,753,536 bytes, SHA-256 `7ad9be1e446e3da0c149fdf55284c90be666d3e13c6e2581587853f4f9538073`). Frozen profile `a989dd3fc87f2a06e0937a6d665d27519e7cb2769509ee4c75cfb250bf243c51`.

Hardware and runtime: AMD Radeon AI PRO R9700 (gfx1201, 32 GB), RADV 26.3.2-3.fc44 Vulkan1, llama.cpp `b13735` (`fd36a77cf9f29abaabf0ab43dbd0667110077e15`). One 16,384-position slot, 41/41 layers offloaded, FP16 K/V, FlashAttention on, reasoning OFF, temperature 0.7, top_p 0.9, top_k 40, seed 42.

License notice: embedded Apache-2.0.

## Practical Context — measured prompt geometry

Qualification rendered eight prompts at 3,055, 3,055, 4,066, 4,078, 6,098, 8,136, 8,133, and 8,160 tokens. One of eight Practical Context checks passed; five family-A checks failed strict response form despite retrieval, and both multi-document checks failed due to fenced output. Configured 16,384 positions is not a demonstrated useful-context maximum.

## Deployment-specific limitations

WELP Stable v1.10.0 (`4a776a1fa9d60844a40da78dc31735af617b9dda`). Ordinary Core /6 was not admitted or run. Served template omits one trailing LF relative to embedded template (no operator edits). RADV warns this driver build is for testing, not conformance. Results are specific to this artifact, configuration, and single seed; no native tool qualification, composite rating, or deployment approval is implied.

## Supplemental engineering measurements

| Workload | Uncached input | Generated | Prefill t/s | Decode t/s | TTFT ms | Client ms | Visible chars |
| --- | --- | --- | --- | --- | --- | --- | --- |
| perf-short | 41 / 41 / 41 | 3 / 3 / 3 | 546.8 / 654.7 / 657.9 | 61.3 / 61.6 / 62.1 | 77.0 / 64.4 / 63.8 | 109.8 / 96.9 / 96.3 | 2 / 2 / 2 |
| perf-substantial | 3581 / 3581 / 3581 | 3 / 3 / 3 | 1813.6 / 1990.5 / 1989.4 | 59.7 / 59.1 / 60.3 | 1978.7 / 1803.8 / 1803.7 | 2012.2 / 1837.8 / 1836.9 | 2 / 2 / 2 |

Baseline memory (MiB): GPU weights 8,161.75, KV 2,560.0, compute 26.0, CPU mapped 417.3, process HWM 8,702.11, device sampled max 10,898.45 (device-wide sample, not isolated process peak). Startup 3.06 s. Three output tokens per sample are insufficient to measure sustained throughput.

## Evidence

- Text Core /2 (`model-baseline-text/2`) manifest: `678696104b4864551a5021ab568de942e966a6a3849eae01baefc13a1de81de1`.
- Advanced Coding /2 (`coding-advanced/2`) manifest: `71168104a51afc465b400737e9d345ba655c601767086aeec85255d8db8e7e09`.
- Structured public evidence: `website-publication.json` in this event directory.
