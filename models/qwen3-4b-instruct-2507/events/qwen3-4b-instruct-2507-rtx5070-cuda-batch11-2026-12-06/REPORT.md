# Qwen3-4B-Instruct-2507: Model/Core and Advanced Tool Use

**HUMAN_ACCEPTED** for the exact tested deployment. No performance or capability recommendation is made.

## Model/Core — capability outcomes

**46 PASS / 13 FAIL / 0 BUDGET_LIMITED across 59 capability identities.** Both scientific performance workloads completed; 61 Core identities were reconstructed. Coding 5/5, structured output 2/2, scored tools 3/3.

## Practical Context — measured prompt geometry

`practical-context/3`: **6/8 PASS**. Largest passing rendered prompt **8,136 tokens**; largest attempted **8,160**. Each reserved 4,096 output tokens. Configured capacity is not a demonstrated useful-context maximum.

| Workload and seed | Native rendered prompt tokens | Outcome |
|---|---:|---|
| family-a-v3-3072-seed-314159 | 3,055 | PASS |
| family-a-v3-3072-seed-42 | 3,055 | PASS |
| family-a-v3-4096-seed-314159 | 4,078 | PASS |
| family-a-v3-4096-seed-42 | 4,066 | PASS |
| family-a-v3-8192-seed-314159 | 8,133 | PASS |
| family-a-v3-8192-seed-42 | 8,136 | PASS |
| multidocument-v3-6144-seed-42 | 6,098 | FAIL |
| multidocument-v3-8192-seed-42 | 8,160 | FAIL |

## Advanced coverage — outcomes

Advanced Tool Use: selection FAIL, permission FAIL, recovery FAIL. Final exchanges used 741 / 836 / 613 prompt tokens and 30 / 33 / 17 emitted tokens, respectively. All three identities executed; no budget limit or operational interruption explains the outcomes. Long Context and Reasoning were ineligible. Coding was eligible but deferred. Native tool invocation and result continuation qualified; Core tools passed 3/3. Neither demonstrates reliable multi-step tool-policy behavior. Prospective `capability-witness/2` priority: Long Context → Reasoning → Tool Use → Coding; at most one eligible section.

## Performance — separate measurements

| Scientific workload | Completed | Rendered / emitted tokens | Median native decode tok/s | Median native prefill tok/s | Median streaming TTFT ms | Median client end-to-end ms |
|---|---:|---:|---:|---:|---:|---:|
| Short | 3/3 | 27 / 3 | 107.021 | 2,049.025 | 34.429 | 34.657 |
| Substantial | 3/3 | 3,567 / 3 | 95.795 | 4,015.138 | 910.397 | 931.336 |

These workload measurements are distinct from the dedicated LocalMaxxing benchmark.

## Deployment-specific limitations

**Advanced disposition:** Advanced Tool Use: selection FAIL, permission FAIL, recovery FAIL. Final exchanges used 741 / 836 / 613 prompt tokens and 30 / 33 / 17 emitted tokens, respectively. All three identities executed; no budget limit or operational interruption explains the outcomes. Long Context and Reasoning were ineligible. Coding was eligible but deferred. Native tool invocation and result continuation qualified; Core tools passed 3/3. Neither demonstrates reliable multi-step tool-policy behavior.

| Scientific section | Generation exchanges completed / attempted | Median native decode / prefill tok/s | Non-stream first HTTP body byte / client end-to-end ms (n) | Stream TTFT / client end-to-end ms (n) |
|---|---:|---:|---:|---:|
| baseline | 70/70 | 113.060 / 2,909.430 | 412.090 / 412.115 (64) | 472.546 / 483.027 (6) |
| advanced-tool-use | 10/10 | 113.340 / 2,989.465 | 270.096 / 270.113 (10) | Not recorded (0) |

No operational interruptions or zero-response deadlines were observed. Generation exchanges include repeats and multi-call tasks, not unique capability identities. Non-streaming first HTTP body byte is not TTFT. Time to first semantically usable answer or valid tool invocation was unavailable. Operational completion does not imply scientific correctness.

**Memory:** CUDA weights 4,076.43 MiB; CPU-mapped allocation 394.12 MiB; global f16 KV 2,304 MiB; CUDA compute 274 MiB; sampled Core device peak 6,964 MiB. CPU-mapped bytes are not resident host memory. Measured buffers and sampled device peak are not complete memory requirements or per-token traffic. Full numerical parity with the original checkpoint was not established.

**Review:** 3 blinded judgments retained after 11/11 reviewer qualification. The independent scientific reviewer returned `PASS_WITH_LIMITATIONS` on supplied projections and did not independently inspect raw files or replay originals. Operator replay and owner acceptance are separate.

## Tested deployment and provenance

- [Pinned publisher source](https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507/tree/cdbee75f17c01a7cc42f958dc650907174af0554); [exact evaluated GGUF](https://huggingface.co/bartowski/Qwen_Qwen3-4B-Instruct-2507-GGUF/blob/ae44f08e1392f39c0e474af10c3ff8355c8b6688/Qwen_Qwen3-4B-Instruct-2507-Q8_0.gguf), Q8_0, 4,280,405,216 bytes, SHA-256 `260b5b5b6ad73e44df81a43ea1f5c11c37007b6bac18eb3cd2016e8667c19662`. Apache-2.0 source attribution; no weights redistributed.
- NVIDIA GeForce RTX 5070 / CUDA; llama.cpp `b12556-50518b64c6f2191a116d2760042f106c4b3387d7`, 16,384 configured context, one slot, f16 KV, Flash Attention off, no speculative decoding. Standalone non-thinking post-trained checkpoint, NOT_CONFIGURABLE. Native template-file binding served the unmodified pinned publisher byte sequence (2,630 bytes, SHA-256 `64f85b198065d0fba2a81f37e10ed68161ce2c19a754c7100e67e0ca2ee9c326`). It does not use the converter’s generic embedded template.
- Profile `qwen3-4b-instruct-2507-rtx5070-cuda-batch11-not-configurable-2026-12-06`, revision `7e4d88c00cb06a1731259d841aace71ae9217cd997e0a69e0c4a0843fc7889dd`. Original execution and canonical replay: [WELP v1.3.1](https://github.com/WumboLabs/welp/releases/tag/v1.3.1). Released public manifest SHA-256 `43348ec69ef4cb93e30007def3f73e6c923f3714bb576fab53f6dd2bde6cf899`.

- `baseline`: `c5a12ef5f126b519b26806cead8412172fcc871305765f3a0161bed25d5f31aa`; 61 identities reconstructed.
- `advanced-tool-use`: `162bd0599951e0d2e0b1571adc9d77144bcfdc8095370f9f2af0928d8d225a90`; 3 identities reconstructed.

[Structured scientific export](website-publication.json).
