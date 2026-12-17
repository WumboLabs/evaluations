# Nanbeige4.3-3B: RTX 2060 SUPER Core

**HUMAN_ACCEPTED.** Ordinary WELP `model-baseline/4`: 37 PASS / 22 FAIL across 59 capabilities. Both separate performance workloads completed; independent replay verified 61/61 identities. No Advanced section ran.

## Tested deployment

Nanbeige's [official Apache-2.0 GGUF](https://huggingface.co/Nanbeige/Nanbeige4.3-3B-GGUF/tree/fe50591c889c2beeb957f0bc39a9bec23783846f) quantizes the publisher's [Nanbeige4.3-3B base model](https://huggingface.co/Nanbeige/Nanbeige4.3-3B). The exact BF16 conversion-input revision is not attested in the GGUF card. Tested `Nanbeige4.3-3B-Q4_K_M.gguf` (2,793,675,360 bytes; SHA-256 `13e6af49c47760a4f05cb438ca6d0828ff351f937e9f3fd78ae87a54b23c67d8`). RTX 2060 SUPER; llama.cpp CUDA SM75 b13006, source `0379ee269bce6accf30c7f09a2eb81d1ecf21ddf`. One 16,384-token slot, FP16 K/V, FA OFF, thinking OFF, all transformer layers resident. WELP Stable v1.7.3, `fb30da59427acf47d023d07b881ab52cf7edd5bb`.

## Scientific outcomes and limitations

Native tools **1/3**, coding **4/5**, context **5/8**, reasoning **2/6**, structured output **1/2**. These results do not establish dependable tool recovery or a useful-context maximum. Calibrated blinded AI adjudication is distinct from the owner's scientific acceptance. Two interruptions left generation intents with unknown forwarding status. Supported recovery retained those records and did not repeat finalized outcomes.

Both Core workloads retained three valid native timing observations, with no prompt reuse reported. **Decode measurements cover three generated tokens per repeat, not sustained generation.** The four before/after memory observations are whole-device boundary readings, not process memory or in-request peaks. Media received priority; **simultaneous Plex coexistence was not tested**.

## Evidence

The [accepted structured export](website-publication.json) retains all outcomes and performance observations. Frozen profile SHA-256 `17ac24f986fb29a0501782ed9946e1d0373df750022c057ec494be667e3de1fc`; baseline manifest SHA-256 `9ffd5303d24d08a5d575f98bca46a2cff12cf9b78e9f84778f9e09b687fd484e`.
