# Qwen3.5-4B: Q4_K_M Core and Advanced Coding

**HUMAN_ACCEPTED.** Ordinary WELP `model-baseline/4`: 48 PASS / 11 FAIL across 59 capability identities, with both separate performance workloads complete. Advanced `coding-advanced/2`: 3 PASS / 0 FAIL. Independent replay verified all 64 identities. These results describe this deployment and fixed tasks, not general coding readiness.

## Tested deployment

Unsloth's Apache-2.0 [Qwen3.5-4B GGUF](https://huggingface.co/unsloth/Qwen3.5-4B-GGUF/tree/e87f176479d0855a907a41277aca2f8ee7a09523) identifies Qwen's model as its base. `Qwen3.5-4B-Q4_K_M.gguf`, 2,740,937,888 bytes, SHA-256 `00fe7986ff5f6b463e62455821146049db6f9313603938a70800d1fb69ef11a4`. The exact source commit used by the converter is not attested; [Qwen's pinned source reference](https://huggingface.co/Qwen/Qwen3.5-4B/tree/851bf6e806efd8d0a36b00ddf55e13ccb7b8cd0a) is not claimed as the proven conversion input. RTX 5070; llama.cpp CUDA b12556, source `50518b64c6f2191a116d2760042f106c4b3387d7`; one 16,384-token slot, FP16 K/V, FA OFF, thinking OFF, full transformer residency. Sampling T=.7, top-p=.8, top-k=20, min-p=0, presence=1.5, repeat=1, seed=42. WELP Stable v1.7.3, `fb30da59427acf47d023d07b881ab52cf7edd5bb`.

## Outcomes and limitations

Core Coding **5/5**, practical context **8/8**, structured output **2/2**, native tools **2/3** and reasoning **2/6**. Tool-result recovery failed. The eight fixed context tasks do not establish useful capacity across the configured slot. Advanced Coding passed three prescribed tasks, not every coding workflow. Calibrated blinded AI-assisted adjudication is not independent human validation.

Both Core performance workloads retained three native observations. Medians: short prefill **578.326 tok/s**, decode **103.810 tok/s**, first generated delta **58.902 ms**, client elapsed **78.391 ms**; substantial prefill **5,432.636 tok/s**, decode **101.600 tok/s**, first generated delta **692.903 ms**, client elapsed **712.924 ms**. First generated delta is not time to a validated patch or successful tool call. Before/after memory samples are device-wide workload boundaries, not process memory or in-request peaks. Observations are deployment-specific; comparisons to other models or hardware do not isolate causal effects.

**Scope clarification (2026-12-17):** Each Core timing repeat generated three tokens. The decode rates do not establish sustained generation throughput. This adds measurement context without changing the recorded results; the original report remains available at commit `3c896886bb11b1ecb570ec0a74c7cb33e7822027`.

## Evidence

The [accepted structured export](website-publication.json) retains individual outcomes, timing observations and coverage. Frozen profile revision `72f63e9015ae39efbffcdb417248a37c3c467b5e4fc4daaa98905f686266187d`; Core manifest `49a274db7cfdeb3d04c35bb20a1efe7e005ac23874a5831d2b41424530358464`; Advanced Coding manifest `ef86bc601f0ba1c1d05227092b20805243439a0d9077ad2dd20d77e85a7e7203`.
