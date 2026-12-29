# Mistral 5 Nano Preview: GSQ-RCO IQ2_XXS on Vulkan b13735

**HUMAN_ACCEPTED** — Core 54 PASS / 5 FAIL across 59 capability identities, both performance workloads completed separately. Advanced Coding and Advanced Tool Use each passed 3/3. Independent reconstruction verified 67/67 identities.

## Where it helped

Instruction following 14/15, reasoning 5/6, coding 5/5, structured output 2/2, reliability 18/20, Practical Context 7/8 and Tool Use 3/3. Misses involved conflicting instructions, unsupported chronology, two strict answer contracts and context interpretation. The configured slot is not a useful-context guarantee.

Median native prefill/decode was 343.52/120.31 tokens/s for the short workload and 1,152.43/117.03 for the substantial one (three repeats, only 30 and 16 generated tokens respectively). These are not sustained rates. Coding responses took 12.174 seconds combined, excluding sandbox time. Tool exchanges took 8.110 seconds combined, excluding tool execution.

See the [paired Unsloth comparison](https://wumbolabs.dev/evaluations/nemochonk-nano-95b-a7b-preview/#nemochonk-nano-ud-b13735-v5-match) for the full measurements and limitations. GSQ-RCO was faster in aggregate on three correct coding responses, but heavier and no more accurate overall. This is an optional coding profile, not a replacement for the smaller deployment.

## Tested deployment and attribution

- [Pinned conversion](https://huggingface.co/ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF/tree/e91443894077fb5c48c426c242fe05e277bf9137): ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF; NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-IQ2_XXS.gguf; revision e91443894077fb5c48c426c242fe05e277bf9137; 28141301344 bytes; SHA-256 b989bc6f1353aae89e4678e8c46031fb3d699c4a245674e8d875a4c1f46b7906. The conversion revision identifies the tested file, not necessarily the exact upstream conversion input.
- [Mistral 5 Nano Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview), Mistral AI / NVIDIA. [Mistral 5 Ecosystem Open-Weight License](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/blob/8b1fcd46eae2d962c3ccdab0d1dc929990ac2a07/LICENSE.md), attribution 2026 - Mistral. Static findings only.
- AMD Radeon AI PRO R9700, llama.cpp Vulkan b13735 (fd36a77cf9f29abaabf0ab43dbd0667110077e15), 41/41 layers on GPU, one 16,384-token slot, FP16 K/V, FlashAttention, batch/microbatch 512/128. Native LOW, text only, no speculation. Temperature 1, top-p 1, top-k 40, min-p 0.005, seed 42.
- Event date 2026-12-27; accepted 2026-12-29. WELP 1.9.2: model-baseline/5, coding-advanced/2, tool-use-advanced/1. Frozen profile `f18f72c20b01652e669fb5d81dff2320aadae4180b4ff30b1b76eae98bfddde1`.
