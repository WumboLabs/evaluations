# Atlantic 27B 1.0: Q4_K_M on R9700 Vulkan (Text Core /2, -r2)

**HUMAN_ACCEPTED** · Text Core /2: 55/58 capabilities passed, 3 failed. Both performance workloads complete. Advanced Coding /2: 3/3. Advanced Reasoning /1: 3/3. Advanced Long Context /1: 2/3. Native tool execution not qualified. Independent offline replay verified 69/69 identities, including failures.

## Scientific findings

Instruction following 15/15, reasoning 6/6, coding 5/5, structured output 2/2, reliability 17/20, Practical Context 8/8, textual tool proxies 2/2. Advanced Coding /2 passed 3/3. Advanced Reasoning /1 passed 3/3. Advanced Long Context /1 passed 2/3 (`advanced-lc-retrieval-01` and `advanced-lc-synthesis-01` passed; `advanced-lc-retention-01` failed with valid syntax/schema but wrong semantic values). See the [paired Recovery A comparison](https://wumbolabs.dev/evaluations/atlantic-27b-1-0/#text-core-recovery-a-comparison-2026-12-29) for cross-deployment context.

All three Text Core failures are preserved: `hall-fake-repo-state`, `strict-extract-09`, and `strict-limit-05`.

## Tested deployment

`krummholz-ai/Atlantic-27B-1.0`; revision `fd6e8a2256c65a495e4ebd3d65afbe81ca03cae6`; Q4_K_M single-file GGUF (16,742,036,608 bytes, SHA-256 `8f5463ae133189ba8f045c0460bff233ed5dc02a872126504877f9eec401b79b`). Frozen profile `f44906fa564f252815cc55c0efc0e04976caf993e94abd483e6bd6e5105ffcad` (corrected `-r2` campaign).

Hardware and runtime: AMD Radeon AI PRO R9700 (gfx1201, 32 GB), RADV 26.3.2-3.fc44 Vulkan1, llama.cpp `b13735` (`fd36a77cf9f29abaabf0ab43dbd0667110077e15`). One 16,384-position slot, 65/65 layers offloaded, FP16 K/V, FlashAttention on, reasoning ON, temperature 0.2, top_p 0.95, top_k 20, seed 42.

License notices: Apache-2.0 with preserved LICENSE and NOTICE.

## Practical Context and Long Context — measured prompt geometry

Qualification rendered eight prompts at 3,060, 3,061, 4,070, 4,064, 6,102, 8,137, 8,138, and 8,169 tokens; all eight Practical Context checks passed. Advanced Long Context design checkpoints 8,192 / 8,192 / 12,288 became 6,981 / 7,010 / 10,400 actual input tokens (cached 0 / 42 / 42), each with 4,096 reserved. Retrieval and synthesis passed; retention failed. Configured 16,384 positions is not a demonstrated useful-context maximum.

## Deployment-specific limitations

WELP Stable v1.10.0 (`4a776a1fa9d60844a40da78dc31735af617b9dda`). Ordinary Core /6 was not admitted or run. An earlier unsuffixed preflight was blocked on contrast metadata echo before scientific dispatch; no results were imported from that campaign. Served template is byte-identical to embedded template. RADV warns this driver build is for testing, not conformance. Results are specific to this artifact, configuration, and single seed; no native tool qualification, composite rating, or deployment approval is implied.

## Supplemental engineering measurements

| Workload | Uncached input | Generated | Prefill t/s | Decode t/s | TTFT ms | Client ms | Visible chars |
| --- | --- | --- | --- | --- | --- | --- | --- |
| perf-short | 71 / 71 / 71 | 46 / 46 / 46 | 252.2 / 265.7 / 271.4 | 34.8 / 34.8 / 34.8 | 284.0 / 269.7 / 264.0 | 1578.5 / 1561.7 / 1557.9 | 2 / 2 / 2 |
| perf-substantial | 3671 / 3671 / 3671 | 58 / 58 / 58 | 986.3 / 1015.0 / 1015.8 | 34.4 / 34.3 / 34.2 | 3726.3 / 3621.2 / 3618.3 | 5385.8 / 5281.3 / 5288.1 | 2 / 2 / 2 |

Baseline memory (MiB): GPU weights 15,273.95, KV 1,024.0, recurrent state 149.62, compute 36.24, CPU mapped 682.03, process HWM 16,123.16, device sampled max 16,632.61 (device-wide sample, not isolated process peak). Startup 4.1 s. Two visible characters per performance response; not a sustained throughput benchmark.

## Evidence

- Text Core /2 (`model-baseline-text/2`) manifest: `df8a98c02f28464970c6cd9a0b75b96ef1ac5df36c3b0aee86b9df403b80854a`.
- Advanced Coding /2 (`coding-advanced/2`) manifest: `ecea6ceef47a7cd2bccd23a38cef864c47e7949cdf3c46ac12b32d4e8d4f6f17`.
- Advanced Reasoning /1 (`reasoning-advanced/1`) manifest: `c5dc6bc65327508681c29938dee42f3f233b926c54aad3b1df8e3e15bda55a8c`.
- Advanced Long Context /1 (`long-context-advanced/1`) manifest: `0783fdf8f0815c37aaacef6f3b18f4732a773b10482929ea7d8a485553a8adb9`.
- Structured public evidence: `website-publication.json` in this event directory.
