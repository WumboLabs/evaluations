# Qwen4-35B-A3B: experimental CPU-staged DIO Vulkan at configured 32K

**HUMAN_ACCEPTED — Model/Core and Advanced Coding.** WELP `model-baseline/2`: **52 PASS / 7 FAIL** across 59 capability identities with both separate performance workloads complete. Advanced `coding-advanced/2`: **3 PASS / 0 FAIL**. Retained independent offline replay verified **64/64** original identities. Core manifest `c4c3338b77148b3b1c984a5b628d1a18dafac6a3a6b485c41286f009a952fb7e`; Coding manifest `38109a07d46973fceff0ed65189534e1d16ea8439a44490b244ce05fcb68be02`.

## Exact deployment

Unsloth Qwen4-35B-A3B UD-IQ4_XS, conversion revision `0813a7b787906bca5b033be7a99fc952497374c5`. Two verified shards: 20,516,282,464 bytes (`513d029c8c267ee07c9d6742dd9958629bb73d4046604524ce3a6734b813120c`) and 11,520,258,240 bytes (`419b93856e79a6f2338160d98d3b6b75042c57786af92c3010405b7b808dc4b4`). Publisher [Apache-2.0 license](https://huggingface.co/Qwen/Qwen4-35B-A3B/blob/849378c8db0d4537b7c6731738147378729d8920/LICENSE); conversion-input checkpoint not attested.

Radeon AI PRO R9700, llama.cpp Vulkan base `b13006-0379ee269bce6accf30c7f09a2eb81d1ecf21ddf` with **experimental CPU-staged aligned direct I/O**, not stock b13006. One 32,768-token slot, batch/ubatch 2,048/512, F16 primary and indexer cache, Flash Attention, native HIGH thinking, 42 GPU layers with CPU-mapped per-layer embeddings, no MTP, speculation or experimental gate fusion. Frozen revision `a02fd11a99e3c458084baf7bf1df9a4963646f935cc56f8c249e637a29a3d834`. Separate from stock 32K and the [accepted 16K Batch 07 deployment](https://wumbolabs.dev/evaluations/qwen4-35b-a3b/#qwen4-35b-a3b-r9700-vulkan-b12969-batch07-2026-12-03).

## Practical Context — measured prompt geometry

Practical Context `practical-context/3`: **8/8**, actual 3,053–8,164 rendered input tokens plus 4,096 reserved output. This does not establish useful operation at full 32K occupancy or a serving recommendation. Larger-context research used distinct conditions and does not enter this acceptance.

## Deployment-specific limitations

Core retains all seven failures. The blinded reviewer qualified at 11/11; the first import failed its frozen grading-digest binding and contributed nothing. The corrected package supplied six qualified judgments (four PASS, two FAIL). The observed Core and Coding startups completed without measured host swap-out; that does not establish repeatable startup or isolate a DIO effect. Three fixed sandbox-scored Coding successes are not general coding readiness. Offline replay reconstructs pinned outcomes, not a complete attestation of interpreter or runtime provenance.

Separate [LocalMaxxing `cmxwhyl4r0005s301hdro6916`](https://www.localmaxxing.com/en/models/unsloth/Qwen4-35B-A3B-GGUF?run=cmxwhyl4r0005s301hdro6916): **95.626 decode tok/s**, approved and verified. The short-prompt run filled a fixed 1,024-token cap with reasoning rather than final coding answers. Not coding success, occupied-32K throughput, or evidence of a causal or meaningful DIO improvement. WELP performance observations remain separate in the structured export.
