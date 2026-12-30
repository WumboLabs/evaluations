### Bolt E4B: what did Artemis compression change?

**Artemis saved nearly a third of the file, not a third of the VRAM.** It passed two more capabilities, but uniquely recovered none of the original twelve reasoning and reliability misses. That distinction answers [Dorian Donaj Magasic’s question](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB/discussions/8). The smaller deployment is attractive when disk or host memory matters, not a demonstrated fix for those weaknesses.

[Fresh NVIDIA control](https://wumbolabs.dev/evaluations/nemotron-3-5-bolt-e4b/#bolt-nvidia-q4km-rtx5070-cuda-b13810-text2-match-2026-12-29) · [Artemis candidate](https://wumbolabs.dev/evaluations/nemotron-3-5-bolt-e4b-artemis/#bolt-artemis-q3kxl-rtx5070-cuda-b13810-text2-match-2026-12-29) · [November 27 evaluation](https://github.com/WumboLabs/evaluations/blob/d6aa6cecea86ed619d04927bc8017ae0ebded296/models/nemotron-3.5-bolt-e4b/events/nemotron35-bolt-e4b-rtx5070-cuda-off-2026-11-27/REPORT.md). This is a paired analysis of the two accepted runs, not a third test.

### What improved and what did not

| Capability | NVIDIA Q4_K_M | Artemis Q3_K_XL |
| --- | --- | --- |
| Instruction following | 14/15 | 15/15 |
| Reasoning | 1/6 | 2/6 |
| Coding | 4/5 | 4/5 |
| Structured output | 2/2 | 2/2 |
| Reliability | 14/20 | 14/20 |
| Practical Context | 8/8 | 8/8 |
| Textual tool proxies | 2/2 | 2/2 |
| Text Core total | 45/58 | 47/58 |
| Advanced Coding (separate) | 3/3 | 3/3 |

Of 58 pairs, 44 passed on both and 10 failed on both. Three passed only on Artemis and one only on NVIDIA: a net two passes (+3.45 percentage points). Artemis retained an instruction and met its response format, distinguished two event times more precisely in document synthesis, and met an uncertainty requirement. NVIDIA alone passed a repository-state case: both showed refusal cues, but Artemis missed an explicit qualification. A lexical mismatch does not establish fabrication or intent. The synthesis difference involved independent blinded review. Neither deployment fixed the same missed coding correction. Both passed all three isolated Advanced Coding checks (module, supplied-file repair, multi-file repair).

The earlier NVIDIA result was ordinary Core /2 on b12556: 46/59 overall, reasoning 2/6, reliability 12/20, coding 4/5 and separate Advanced Tool Use /1 3/3. It is history, not the current control. **All four earlier reasoning misses persisted on both**: two directly comparable correctness and consistency checks, and two diagnostic cases with matching tasks but changed review procedure. Of eight earlier reliability misses, both still missed four (evidence qualification, two unsupported-claim checks and exact extraction); both passed four (amendment advice, strict limits and two challenges to false premises). Reliability scoring changed its handling of refusals and assertions, so those historical comparisons are conditional. Neither arm gets exclusive credit for the four shared recoveries. No historical results were rescored.

### Where the bytes went

| Measurement | NVIDIA | Artemis | Reduction |
| --- | --- | --- | --- |
| Logical file, bytes | 6,180,446,208 | 4,218,776,576 | 31.74% |
| CUDA weights, MiB | 3,023.05 | 2,853.26 | 169.79 (5.62%) |
| Sampled device maximum, MiB | 3,588 | 3,420 | 168 (4.68%) |
| CPU weight mappings, MiB | 3,536 | 1,495 | 2,041 |
| Baseline process high-water mark, MiB | 6,375.94 | 4,504.73 | 1,871.21 |

File bytes, mapped ranges, resident process memory and GPU allocations measure different things. Device-wide samples are not continuous peaks. From matched tensor headers, two embeddings saved 2,041 MiB raw; the other 718 tensors grew by 170.21 MiB in total. **Inferred placement**, consistent with measured allocations: 1,701 MiB came from a host-only per-layer embedding (Q8_0 to IQ3_S). The tied token table (Q8_0 to IQ4_XS) saved 340 MiB and is represented on both host and GPU, not two unique file weights. The remaining growth offsets about half of that GPU saving. Mixed precision includes Q5_K and Q6_K; 36 Q1_0 projection weights are not cache precision. Runtime KV remained 286 MiB on both.

### Did either finish sooner?

| Workload | Deployment | Uncached input | Output | Client ms, in order | Median ms |
| --- | --- | --- | --- | --- | --- |
| perf-short | NVIDIA | 28 | 3 | 55.93, 53.93, 51.56 | 53.93 |
| perf-short | Artemis | 28 | 3 | 50.55, 51.27, 54.73 | 51.27 |
| perf-substantial | NVIDIA | 3628 | 3 | 488.99, 487.20, 487.83 | 487.83 |
| perf-substantial | Artemis | 3628 | 3 | 499.56, 510.95, 511.24 | 510.95 |

Both workloads completed. Three generated tokens per sample cannot establish sustained decode speed. On the three successful Advanced Coding responses, NVIDIA took 8.6305 client seconds for 761 generated tokens versus Artemis 9.0648 for 848. Artemis finished both repairs sooner but wrote a longer module. Validation and sandbox time are excluded. No consistent speed winner or measured time to verified correctness.

### Comparison conditions

RTX 5070 12 GB, driver 595.112.13, llama.cpp b13810 CUDA SM120a (`2bbde6cd123cb9e344cb7fe4f58746c7f28a204d`). One 16,384-position slot, 43/43 layers offloaded with host embedding mappings, FlashAttention, FP16 K/V, batch 512, microbatch 128, eight threads, no projector or speculative decoding. Native template, reasoning OFF, repeat penalty 1, presence penalty 0, top-k 0, top-p 0.95, min-p 0, temperature 1, seed 42. Same native warm-up, zero cached prompt tokens.

WELP Stable v1.10.0 (`4a776a1fa9d60844a40da78dc31735af617b9dda`). Both deployments produced two same-function calls but reversed their result assignments. Swapping only result IDs left native input tokens unchanged. Ordinary Core /6 was not admitted or run. Each fresh `model-baseline-text/2` campaign instead measured 58 capabilities plus two performance workloads. Its two textual tool proxies are not native execution. Advanced Tool Use and Agentic were not applicable. Advanced Reasoning was not earned. Advanced Long Context was not run despite eligibility.

The eight Practical Context prompts occupied 3,042 (twice), 4,054 (twice), 6,099, 8,111 (twice) and 8,161 positions. All passed. A 16,384-position configuration is not a demonstrated useful-context maximum.

- NVIDIA: nvidia/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB; Nemotron-3.5-Bolt-E4B-Q4_K_M.gguf; revision 1db54d5b12533ff1bcaa8e42cf4c667988a1f1be; 6180446208 bytes; SHA-256 c8af2b8aea10a690a1d9491db744a9446660173cb38fc489612b556615a69612.
- Artemis: turintech/Nemotron-3.5-Bolt-E4B-Artemis-GGUF; Nemotron-3.5-Bolt-E4B-Artemis-Q3_K_XL.gguf; revision 05bdadeeeab4678c065cf425ba7368c56f5dd224; 4218776576 bytes; SHA-256 2f6b97cae43c795d95b2047f1963f536cba332bf17a3ff384c994206aa0b4bd7.

NVIDIA post-trained Google Gemma 4 E4B (Apache-2.0). Turing Intelligence Technology Limited (TurinTech AI) independently converted and quantized the NVIDIA model. [OpenMDW-1.1](https://openmdw.ai/license/1-1/) and [converter notice](https://huggingface.co/turintech/Nemotron-3.5-Bolt-E4B-Artemis-GGUF/blob/05bdadeeeab4678c065cf425ba7368c56f5dd224/NOTICE). Findings only, no model redistribution or endorsement.

[TurinTech’s reported comparisons](https://huggingface.co/turintech/Nemotron-3.5-Bolt-E4B-Artemis-GGUF/blob/05bdadeeeab4678c065cf425ba7368c56f5dd224/RESULTS.md) with size-matched Unsloth and BF16 are separate. We did not test either reference or reproduce their benchmark, KL or RTX 5090 measurements. One seed, NVIDIA first, different sizes and precision mixes: this compares deployments, not an isolated quantization algorithm. No statistical equivalence, universal superiority, native tool readiness or production readiness follows.
