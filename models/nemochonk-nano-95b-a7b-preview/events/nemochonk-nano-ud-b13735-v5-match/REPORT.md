# Mistral 5 Nano Preview: Unsloth UD-IQ2_XXS on b13735 and matched comparison

**HUMAN_ACCEPTED** — Core 54 PASS / 5 FAIL across 59 capability identities, both performance workloads completed separately. Advanced Coding and Advanced Tool Use each passed 3/3. Independent reconstruction verified 67/67 identities.

## Matched comparison: GSQ-RCO versus Unsloth

**Keep Unsloth for ordinary interactive use and native tools.** [GSQ-RCO](https://wumbolabs.dev/evaluations/nemochonk-nano-gsq-rco/#nemochonk-nano-gsq-rco-r9700-vulkan-batch19) returned three correct coding answers in less total time, especially on supplied-file repair. It did not improve the overall capability count. Its extra 1,381,280,832 bytes may be worthwhile for similar coding workloads, not as a general upgrade.

This is a **DEPLOYMENT_STACK** comparison. Both runs used the same executable, GPU, Samsung 9100 PRO tier, slot, sampler and budgets. All 67 task dictionaries matched. Weights, embedded templates, implementation (WELP 1.9.2 versus 1.10.0), reviewer calibration (11 versus 15 cases), dates, response lengths and uncontrolled cache state differed. Neither a quantizer-only effect nor statistical equivalence follows. The [earlier Unsloth result](https://wumbolabs.dev/evaluations/nemochonk-nano-95b-a7b-preview/#nemochonk-nano-r9700-vulkan-ordinary) was 58/59 and Coding 3/3 on Core /4, WELP 1.7.3 and llama.cpp b4db4ebf; it is not the matched control.

| Measure | GSQ-RCO | Unsloth |
|---|---:|---:|
| Instruction following | 14/15 | 14/15 |
| Reasoning | 5/6 | 5/6 |
| Coding | 5/5 | 5/5 |
| Structured output | 2/2 | 2/2 |
| Reliability | 18/20 | 17/20 |
| Practical Context | 7/8 | 8/8 |
| Tool Use | 3/3 | 3/3 |
| Core capability | 54/59 | 54/59 |
| Performance completed | 2/2 | 2/2 |
| Advanced Coding | 3/3 | 3/3 |
| Advanced Tool Use | 3/3 | 3/3 |

Of 59 capability pairs, 52 passed both, three failed both and each stack alone passed two. Both missed required content under conflicting instructions, failed an exact extraction format and asserted unsupported chronology in a diagnosis. Unsloth also overstated causality. A reviewer-consistency study (ATT107) found different strictness on similar temporal claims in the older Unsloth and GSQ-RCO reviews. Both matched answers failed; no historical verdict changed.

GSQ-RCO alone missed an accepted-answer constraint and failed qualitative interpretation of absent information despite passing mechanical context checks. That judgment does not prove inferior retrieval. Unsloth alone missed two lexical reliability requirements; these misses do not independently establish fabrication or agreement with a false premise.

## Time to a completed response

All six Advanced tasks passed per deployment. Cells show generated tokens and client seconds. Coding excludes sandbox verification. Tool times sum native exchanges (3, 3 and 4 respectively), excluding external execution and orchestration. Both handled selection, permission and recovery after an error.

| Work | GSQ-RCO tokens / s elapsed | Unsloth tokens / s elapsed |
|---|---:|---:|
| Module | 514 / 6.8492 | 624 / 7.2294 |
| Supplied file | 366 / 3.2757 | 481 / 4.5046 |
| Multi-file | 212 / 2.0489 | 166 / 1.7991 |
| Selection | 108 / 4.4332 | 120 / 3.5567 |
| Permission | 146 / 2.0168 | 124 / 1.9018 |
| Recovery | 103 / 1.6604 | 135 / 1.9504 |

Coding totaled 12.174 versus 13.533 seconds; tools totaled 8.110 versus 7.409. Unsloth was faster on multi-file repair; GSQ-RCO was faster on recovery. These small samples mix generation length with throughput.

## Core performance and memory

Three uncached observations per row. Rates are median native tokens/s. Short prompts contained 32 tokens, substantial prompts 3,692. Output is tokens per repeat, not a sustained decode test. The faster short decode rate did not mean a faster completed response.

| Stack and workload | Prefill | Decode | Output | Client ms in order |
|---|---:|---:|---:|---|
| GSQ-RCO short | 343.52 | 120.31 | 30 | 382.83, 337.03, 320.66 |
| Unsloth short | 324.66 | 94.08 | 15 | 278.17, 250.82, 245.85 |
| GSQ-RCO substantial | 1152.43 | 117.03 | 16 | 3411.02, 3327.06, 3337.38 |
| Unsloth substantial | 1135.05 | 109.10 | 25 | 3698.28, 3475.14, 3477.94 |

| Core resource | GSQ-RCO | Unsloth |
|---|---:|---:|
| Logical bytes | 28,141,301,344 | 26,760,020,512 |
| Allocated file bytes | 28,141,309,952 | 26,760,028,160 |
| GPU weights MiB | 25,283.30 | 25,069.99 |
| CPU-mapped weights MiB | 1,536 | 432 |
| Sampled process RSS / HWM MiB | 26,384.83 / 26,419.62 | 25,735.88 / 25,735.88 |
| Sampled device maximum MiB | 25,696.36 | 25,479.27 |

The extra 213.31 MiB of GPU weights and roughly 217 MiB of sampled occupancy did not prevent either fit. CPU mappings are not resident RAM; device-wide samples include other allocations and are not physical peaks. Core listening times (55.253 versus 6.096 seconds) coincided with very different physical reads (about 22 versus 2.8 GB). Cache residency was uncontrolled, so startup is not an intrinsic speed comparison.

## Tested deployment and attribution

- [Pinned conversion](https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF/tree/230bd63684ec5070de38c6feecec8ce2767de429): unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF; NemoChonk-Nano-95B-A7B-Preview-UD-IQ2_XXS.gguf; revision 230bd63684ec5070de38c6feecec8ce2767de429; 26760020512 bytes; SHA-256 72a642e0b534291b6af359d08813d31d674d33cd0c5312ee035c0dc081b55839. The conversion revision identifies the tested file, not necessarily the exact upstream conversion input.
- [Mistral 5 Nano Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview), Mistral AI / NVIDIA. [Mistral 5 Ecosystem Open-Weight License](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/blob/8b1fcd46eae2d962c3ccdab0d1dc929990ac2a07/LICENSE.md), attribution 2026 - Mistral. Static findings only.
- AMD Radeon AI PRO R9700, llama.cpp Vulkan b13735 (fd36a77cf9f29abaabf0ab43dbd0667110077e15), 41/41 layers on GPU, one 16,384-token slot, FP16 K/V, FlashAttention, batch/microbatch 512/128. Native LOW, text only, no speculation. Temperature 1, top-p 1, top-k 40, min-p 0.005, seed 42.
- Event date 2026-12-29; accepted 2026-12-29. WELP 1.10.0: model-baseline/5, coding-advanced/2, tool-use-advanced/1. Frozen profile `9957dd1ed8957a032360b43aacea1cb0c39fc29ce312780f85a4e3b9cd0ea785`.
