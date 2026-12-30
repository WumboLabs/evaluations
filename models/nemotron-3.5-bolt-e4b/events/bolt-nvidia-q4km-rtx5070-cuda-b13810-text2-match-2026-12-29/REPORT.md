# Nemotron 3.5 Bolt E4B: NVIDIA Q4_K_M on RTX 5070

**HUMAN_ACCEPTED** · Text Core /2: 45/58 capabilities passed, 13 failed. Both performance workloads complete. Advanced Coding /2: 3/3. Native tool execution not qualified. Independent offline replay verified 63/63 identities, including failures.

## Scientific findings

Instruction following 14/15, reasoning 1/6, coding 4/5, structured output 2/2, reliability 14/20, Practical Context 8/8, textual tool proxies 2/2. Advanced Coding is separate. See the [paired comparison](https://wumbolabs.dev/evaluations/nemotron-3-5-bolt-e4b/#bolt-e4b-artemis-text-comparison-2026-12-29), [other deployment](https://wumbolabs.dev/evaluations/nemotron-3-5-bolt-e4b-artemis/#bolt-artemis-q3kxl-rtx5070-cuda-b13810-text2-match-2026-12-29) and [original November record](https://github.com/WumboLabs/evaluations/blob/d6aa6cecea86ed619d04927bc8017ae0ebded296/models/nemotron-3.5-bolt-e4b/events/nemotron35-bolt-e4b-rtx5070-cuda-off-2026-11-27/REPORT.md).

## Tested deployment

nvidia/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB; Nemotron-3.5-Bolt-E4B-Q4_K_M.gguf; revision 1db54d5b12533ff1bcaa8e42cf4c667988a1f1be; 6180446208 bytes; SHA-256 c8af2b8aea10a690a1d9491db744a9446660173cb38fc489612b556615a69612. Frozen profile `13d6b56a3623ee0d6726bc7823a3ebb9834d70eb06f8fcb862be9c96bdde241b`. RTX 5070 12 GB, driver 595.112.13, llama.cpp b13810 CUDA SM120a (`2bbde6cd123cb9e344cb7fe4f58746c7f28a204d`). One 16,384-position slot, 43/43 layers offloaded with host embedding mappings, FlashAttention, FP16 K/V, batch 512, microbatch 128, eight threads, no projector or speculative decoding. Native template, reasoning OFF, repeat penalty 1, presence penalty 0, top-k 0, top-p 0.95, min-p 0, temperature 1, seed 42. Same native warm-up, zero cached prompt tokens.

NVIDIA post-trained Google Gemma 4 E4B (Apache-2.0). Turing Intelligence Technology Limited (TurinTech AI) independently converted and quantized the NVIDIA model. [OpenMDW-1.1](https://openmdw.ai/license/1-1/) and [converter notice](https://huggingface.co/turintech/Nemotron-3.5-Bolt-E4B-Artemis-GGUF/blob/05bdadeeeab4678c065cf425ba7368c56f5dd224/NOTICE). Findings only, no model redistribution or endorsement.

## Practical Context — measured prompt geometry

The eight Practical Context prompts occupied 3,042 (twice), 4,054 (twice), 6,099, 8,111 (twice) and 8,161 positions. All passed. A 16,384-position configuration is not a demonstrated useful-context maximum.

## Deployment-specific limitations

WELP Stable v1.10.0 (`4a776a1fa9d60844a40da78dc31735af617b9dda`). Both deployments produced two same-function calls but reversed their result assignments. Swapping only result IDs left native input tokens unchanged. Ordinary Core /6 was not admitted or run. Each fresh `model-baseline-text/2` campaign instead measured 58 capabilities plus two performance workloads. Its two textual tool proxies are not native execution. Advanced Tool Use and Agentic were not applicable. Advanced Reasoning was not earned. Advanced Long Context was not run despite eligibility.

Results are specific to this artifact, configuration and seed. This is not a production recommendation. The companion comparison separates current measurements from historical scoring and publisher claims.

## Supplemental engineering measurements

| Workload | Deployment | Uncached input | Output | Client ms, in order | Median ms |
| --- | --- | --- | --- | --- | --- |
| perf-short | NVIDIA | 28 | 3 | 55.93, 53.93, 51.56 | 53.93 |
| perf-substantial | NVIDIA | 3628 | 3 | 488.99, 487.20, 487.83 | 487.83 |

Three output tokens per sample are insufficient to measure sustained speed. CUDA weights 3,023.05 MiB; sampled device maximum 3,588 MiB, not a continuous peak.

## Evidence

- Text Core /2 manifest: `88374d43e845d68720facc19f64598854f734203a9c3bfd6b66eb53ee0fd3acf`.
- Advanced Coding /2 manifest: `339ce81487de63df1108e7d0ede22ac158a795148e9fd3821847f11cb65946e6`.
- Structured public evidence: `website-publication.json` in this event directory. Only the two named sections were executed and accepted.
