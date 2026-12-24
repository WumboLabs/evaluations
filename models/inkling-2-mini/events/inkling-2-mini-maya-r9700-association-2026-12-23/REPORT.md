# Inkling-2-Mini Maya-L NVFP4: corrected Maya HIP on R9700

**HUMAN_ACCEPTED** for this exact deployment. Ordinary Core (`model-baseline/5`): **58 PASS / 1 FAIL** across 59 capabilities, both formal performance workloads complete. Practical Context 8/8, Coding 5/5, native Tool Use 3/3 in Core. `strict-extract-09` finished within budget but failed its exact-output check. Advanced Tool Use (`tool-use-advanced/1`) and Advanced Coding (`coding-advanced/2`) each passed **3/3**. Independent offline replay verified **67/67** original identities with zero failures. Advanced Reasoning and Long Context were eligible but not executed.

## Exact deployment

- [Thinking Machines Lab Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini/tree/5703cc202c340ac1bfcaa761345d5fd4cfc1d21c); [peasantsmith Maya-L NVFP4 GGUF conversion](https://huggingface.co/peasantsmith/Inkling-2-Mini-Maya-GGUF/tree/0943d7b43631a60fe5a6e6024155dfc545fc3730), 17,629,759,680 bytes, SHA-256 `1945d7b212601f429ef9dc4f6b8208062f3b9f22a1ebbdc1665373f412ebf54a`. Both publisher cards designate Apache-2.0.
- [Project Maya v1.2.36 by Peasant Smith](https://github.com/mw00/project-maya/tree/ef39d3636de6906bc87d37eaa21714412b3fb27d), with a **local WumboLabs frontend correction**, not stock upstream. Complete contiguous tool-result groups with unambiguous original IDs render in the preceding assistant call order; ambiguous groups are not guessed or reordered. Qualified patch SHA-256 `50d8bc25b9ea41ca9495dadbfe82792960d5d9a732498dfcd996fa2d6afff611`. Engine, model weights and native tokenizer template were unchanged. No code or model files are redistributed here.
- AMD Radeon AI PRO R9700, gfx1201 HIP, ROCm 10.1.0, one resident F16 KV slot, explicitly LOW native reasoning, greedy sampling (temperature 0, top-p 1, seed 42). 16,384 physical positions; 16,376 usable. WELP Stable v1.9.2 `d2c4247053770faf2dd56bc25a3ebd55261f8645`; frozen deployment `786313d47c5d1c29041baeaf6e58aea7b886214dc7a838ec978f2a223090e391`.

## Measured behavior

| Workload | Native prompt / generated tokens | Median native prefill / decode tok/s | Median first generated delta / full client response |
|---|---:|---:|---:|
| Core short (3 repeats) | 32 / 37 | 169.9 / 100.8 | 0.211 / 0.558 s |
| Core substantial (3 repeats) | 4,052 / 56 | 903.3 / 90.1 | 4.513 / 5.114 s |

Both Core workloads had complete attempt-bound AMD memory observations; the four boundary samples each reported 20,465,057,792 bytes device-wide, not process memory or a continuous peak. No prompt reuse on these repeats. Practical Context tested 3,048–8,175 rendered input tokens with 4,096 output tokens reserved, not useful operation at full configured occupancy.

| Advanced Coding task | Native prompt / generated tokens | Native prefill / decode tok/s | Full client response |
|---|---:|---:|---:|
| Module generation | 187 / 797 | 383.4 / 95.2 | 8.861 s |
| Supplied-file repair | 327 / 353 | 546.7 / 94.6 | 4.335 s |
| Multi-file repair | 337 / 318 | 545.0 / 95.6 | 3.948 s |

All three Coding sandbox oracles passed; response time excludes validation. Generated counts include reasoning; there is no independent reasoning token count. Coding had no prompt-cache hits. Advanced Tool Use passed selection, permission compliance and recovery; all 11 generation inputs matched native metering, including continuations. Continuation requests reused prompt cache, so continuation prefill is not full reprocessing. These narrow results do not establish general coding or tool-use reliability or an isolated performance advantage over other quantizations, engines or reasoning settings.

A prior corrected startup took 462 s. The subsequent Advanced launch took 13.438 s from a file with no resident pages detected before launch. The stall did not recur and no cause was isolated. LocalMaxxing was not measured; exact catalog/backend eligibility was not established. WELP timing is not a LocalMaxxing result.
