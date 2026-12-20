# NVIDIA Nemotron Cascade-3-30B-A3B: R9700 Vulkan Core and Advanced Coding

**HUMAN_ACCEPTED.** WELP Core (`model-baseline/4`): **48 PASS / 7 FAIL / 4 BUDGET_LIMITED** across 59 capabilities. Both performance workloads completed separately. Advanced Coding (`coding-advanced/2`): **3 PASS / 0 FAIL**. Independent replay verified **64/64** identities. Owner acceptance includes the negative outcomes. Blinded AI-assisted review was not human adjudication.

## Tested deployment

[NVIDIA source](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B/tree/69f8b672dd1512d2c3025183798d2276ef400c52), OpenMDW-1.1. [Community conversion by Jpluethe](https://huggingface.co/Jpluethe/Nemotron-Labs-Cascade-3-30B-A3B-GGUF/tree/9f05e941b64ea074ffef4bc4db71739ec5228a4d), revision `9f05e941b64ea074ffef4bc4db71739ec5228a4d`. Per the [converter notice](https://huggingface.co/Jpluethe/Nemotron-Labs-Cascade-3-30B-A3B-GGUF/blob/9f05e941b64ea074ffef4bc4db71739ec5228a4d/NOTICE), BF16 GGUF to Q4_K_M used llama.cpp `59b716523f1ba73be12a9f0f51eb4c072b7fa523` without additional training. `cascade-3-Q4_K_M.gguf`, 24,515,129,760 bytes, SHA-256 `bfd84c35ff27b8e539d92d7bc4af7541cf7aa506c1df13bf4ba03d75b930f7ec`.

AMD Radeon AI PRO R9700, llama.cpp Vulkan `b4db4ebf88c515e9d525c4065748741e0912e829`, native thinking enabled, one 16,384-token slot, FP16 K/V, full transformer-layer offload. Configured capacity is not a measured useful context maximum. Two multi-document checks failed at 6,144 and 8,192 tokens. Four Core checks reached budget limits: Q12, document synthesis, Python boolean facts and Linux stale-configuration diagnosis. They earned no pass credit and are not counted as failures.

## Advanced Coding

| Task | Result | Prompt / generated tokens | Native decode (tok/s) | Client elapsed (s) |
| --- | --- | --- | --- | --- |
| Module generation | PASS | 175 / 1,805 | 147.493 | 12.999 |
| Supplied-file repair | PASS | 268 / 1,274 | 157.682 | 8.285 |
| Multi-file interface-preserving repair | PASS | 285 / 1,996 | 157.770 | 12.863 |

Generated counts include reasoning, not just code. Each repair reused six prompt tokens. Client elapsed measures the nonstreaming response, not time to independently validated usable output. The sandbox checks established correctness separately. Three passes do not establish general coding readiness. LocalMaxxing: **NOT_MEASURED**; no exact catalog match established, no submission.

## Evidence

[Accepted structured export](website-publication.json). Frozen profile `615d1ff4d02cbcc002bf6d20af947c2c3cc427abb1f5c8ec5ae0f00997582047`; Core manifest `04b139dd1f894247bfecd1eea1f6e987857a4de28c5816b882f180e1da7ec379`; Advanced Coding manifest `43a825637b6b14b4c8415140de5ed8059087f69425e6b4aaff128f5d943ddeb6`.
