# Qwen4-35B-A3B: stock Vulkan at configured 32K

**HUMAN_ACCEPTED — Model/Core only.** WELP `model-baseline/2`: **52 PASS / 7 FAIL** across 59 capability identities, with both performance workloads complete and separate from scoring. Retained independent offline replay verified **61/61** identities. Core manifest `7e41c1712e9d5a0467490bcce68fc64d17ec418efb0919a4500a190c9e78a5b3`.

## Exact deployment

Unsloth Qwen4-35B-A3B UD-IQ4_XS, conversion revision `0813a7b787906bca5b033be7a99fc952497374c5`. Two verified shards: 20,516,282,464 bytes (`513d029c8c267ee07c9d6742dd9958629bb73d4046604524ce3a6734b813120c`) and 11,520,258,240 bytes (`419b93856e79a6f2338160d98d3b6b75042c57786af92c3010405b7b808dc4b4`). Publisher [Apache-2.0 license](https://huggingface.co/Qwen/Qwen4-35B-A3B/blob/849378c8db0d4537b7c6731738147378729d8920/LICENSE); conversion-input checkpoint not attested.

Radeon AI PRO R9700, stock isolated llama.cpp Vulkan `b12969-74e7f44650e264c311e777cd894e24f9847dc050`; one 32,768-token slot, batch/ubatch 2,048/512, F16 primary and indexer cache, Flash Attention, native HIGH thinking, all 42 GPU layers offloaded with explicitly CPU-mapped per-layer embeddings, no MTP or speculative decoding. Frozen revision `854215c32b4f6df5335705cd48f64dd467c2cfdf3bd78f481cf1b4ddc1405b8a`. Separate from the [accepted 16K Batch 07 deployment](https://wumbolabs.dev/evaluations/qwen4-35b-a3b/#qwen4-35b-a3b-r9700-vulkan-b12969-batch07-2026-12-03).

## Practical Context — measured prompt geometry

Practical Context `practical-context/3`: **8/8**, actual 3,053–8,164 rendered input tokens with a 4,096-token output reserve. These checks do not validate useful operation at full 32K occupancy or a recommended serving default. Separate research probes are not part of the accepted Core scope.

## Deployment-specific limitations

Core retains all seven failures. An initial blinded reviewer scored 9/11 on calibration and no verdicts were imported; the replacement scored 11/11 and supplied six qualified judgments (four PASS, two FAIL). Offline reconstruction verifies the pinned rubric and original records, not interpreter provenance.

Advanced Coding was selected but **NOT_RUN**. The former startup guard stopped the server before readiness and before any Advanced request (92.60 MiB host swap-out through handback against the historical >64 MiB threshold). No specialist score or model failure is inferred and no restart was required for acceptance. This is not repeatable production startup qualification.

Separate [LocalMaxxing `cmxwhykp60001s301l6vnppqs`](https://www.localmaxxing.com/en/models/unsloth/Qwen4-35B-A3B-GGUF?run=cmxwhykp60001s301l6vnppqs): **95.097 decode tok/s**, approved and verified. A short-prompt run filled a fixed 1,024-token cap with reasoning rather than final coding answers. Not coding success, occupied-32K throughput, or a controlled comparison to DIO. WELP performance observations are separate and retain their original workload lengths, native timings and qualifications in the structured export.
