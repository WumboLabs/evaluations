# IBM Granite 4.0-H-Tiny: Model/Core

**HUMAN_ACCEPTED** for the exact tested deployment. No performance or capability recommendation is made.

## Model/Core — capability outcomes

**40 PASS / 19 FAIL / 0 BUDGET_LIMITED across 59 capability identities.** Both scientific performance workloads completed; 61 Core identities were reconstructed. Coding 4/5, structured output 2/2, scored tools 1/3.

## Practical Context — measured prompt geometry

`practical-context/3`: **5/8 PASS**. Largest passing rendered prompt **8,132 tokens**; largest attempted **8,147**. Each reserved 4,096 output tokens. Configured capacity is not a demonstrated useful-context maximum.

| Workload and seed | Native rendered prompt tokens | Outcome |
|---|---:|---|
| family-a-v3-3072-seed-314159 | 3,050 | PASS |
| family-a-v3-3072-seed-42 | 3,050 | PASS |
| family-a-v3-4096-seed-314159 | 4,075 | PASS |
| family-a-v3-4096-seed-42 | 4,064 | PASS |
| family-a-v3-8192-seed-314159 | 8,132 | PASS |
| family-a-v3-8192-seed-42 | 8,133 | FAIL |
| multidocument-v3-6144-seed-42 | 6,093 | FAIL |
| multidocument-v3-8192-seed-42 | 8,147 | FAIL |

## Advanced coverage — outcomes

The scored recovery task passed; selection and permission failed. All four Advanced sections were NOT_ELIGIBLE and none was dispatched or scored. Prospective `capability-witness/2` priority: Long Context → Reasoning → Tool Use → Coding; at most one eligible section.

## Performance — separate measurements

| Scientific workload | Completed | Rendered / emitted tokens | Median native decode tok/s | Median native prefill tok/s | Median streaming TTFT ms | Median client end-to-end ms |
|---|---:|---:|---:|---:|---:|---:|
| Short | 3/3 | 47 / 2 | 154.488 | 442.199 | 109.577 | 116.178 |
| Substantial | 3/3 | 3,587 / 2 | 153.046 | 4,490.177 | 821.222 | 828.003 |

These workload measurements are distinct from the dedicated LocalMaxxing benchmark.

## Deployment-specific limitations

**Advanced disposition:** The scored recovery task passed; selection and permission failed. All four Advanced sections were NOT_ELIGIBLE and none was dispatched or scored.

| Scientific section | Generation exchanges completed / attempted | Median native decode / prefill tok/s | Non-stream first HTTP body byte / client end-to-end ms (n) | Stream TTFT / client end-to-end ms (n) |
|---|---:|---:|---:|---:|
| baseline | 70/70 | 218.450 / 446.591 | 286.242 / 286.258 (64) | 488.903 / 495.663 (6) |

No operational interruptions or zero-response deadlines were observed. Generation exchanges include repeats and multi-call tasks, not unique capability identities. Non-streaming first HTTP body byte is not TTFT. Time to first semantically usable answer or valid tool invocation was unavailable. Operational completion does not imply scientific correctness.

**Memory:** Publisher reports approximately 7B total and 1B active parameters. The native hybrid uses Mamba-2, grouped-query attention and sparse/shared experts. CUDA weights 7,044.55 MiB; CPU-mapped allocation 156.19 MiB; global f16 KV 128 MiB; recurrent state 55.37 MiB; CUDA compute 117.25 MiB; sampled scientific device peak 7,620 MiB. CPU-mapped bytes are not resident host memory. Measured buffers and sampled device peak are not complete memory requirements or per-token traffic. Full numerical parity with the original checkpoint was not established.

**Review:** 8 blinded judgments retained after 11/11 reviewer qualification. The independent scientific reviewer returned `PASS_WITH_LIMITATIONS` on supplied projections and did not independently inspect raw files or replay originals. Operator replay and owner acceptance are separate.

## Tested deployment and provenance

- [Pinned publisher source](https://huggingface.co/ibm-granite/granite-4.0-h-tiny/tree/791e0d3d28c86e106c9b6e0b4cecdee0375b6124); [exact evaluated GGUF](https://huggingface.co/ibm-granite/granite-4.0-h-tiny-GGUF/blob/240a43d5efe7bdcfa4205b0019bb95e4cc6e5315/granite-4.0-h-tiny-Q8_0.gguf), Q8_0, 7,390,331,744 bytes, SHA-256 `6d89e0698c7e88ebe26efcf59aa22786bf36b729705edbd76c6b118c8df9b297`. Apache-2.0 source attribution; no weights redistributed.
- NVIDIA GeForce RTX 5070 / CUDA; llama.cpp `b12556-50518b64c6f2191a116d2760042f106c4b3387d7`, 16,384 configured context, one slot, f16 KV, Flash Attention off, no speculative decoding. Ordinary native instruction checkpoint, no supported reasoning selector (NOT_CONFIGURABLE).
- Profile `granite-4.0-h-tiny-rtx5070-cuda-batch11-not-configurable-2026-12-06`, revision `c40d2b157c429e6d33ed44598325e746c049f278fe8f42513b94ea56bbbec5e3`. Original execution and canonical replay: [WELP v1.3.1](https://github.com/WumboLabs/welp/releases/tag/v1.3.1). Released public manifest SHA-256 `43348ec69ef4cb93e30007def3f73e6c923f3714bb576fab53f6dd2bde6cf899`.

- `baseline`: `2cdcf2146dc330e256e97b359bbeab1cf5ea68c035dbf3aee98071203c9c5c06`; 61 identities reconstructed.

[Structured scientific export](website-publication.json).
