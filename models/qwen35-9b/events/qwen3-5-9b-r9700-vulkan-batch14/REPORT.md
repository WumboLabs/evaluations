# Qwen3.5-9B: Batch 14

**HUMAN_ACCEPTED.** Core: 52 PASS / 7 FAIL. Advanced Coding: 3 PASS. Both performance workloads complete.

## Tested deployment

Internal WumboLabs WIRE M55 BF16 text conversion of [Qwen/Qwen3.5-9B](https://huggingface.co/Qwen/Qwen3.5-9B/tree/c202236235762e1c871ad0ccb60c8ee5ba337b9a), Apache-2.0, using llama.cpp `0379ee269bce6accf30c7f09a2eb81d1ecf21ddf`; `Qwen3.5-9B-BF16-llama-b13006.gguf`, 17,920,694,144 bytes. This is an internal derivative, not a public GGUF release; no weights or private conversion records are included. Artifact SHA-256 `742ca72226b7e9856ddcd3327990b270a61913d86aaddae9a4a0878ed36505fe`. AMD Radeon AI PRO R9700, llama.cpp Vulkan `b13006-0379ee26`. One 16,384-token slot; thinking OFF; FA ON; full GPU residency (33/33 layers).

## Scientific outcomes and limitations

Coding 5/5 and native tools 3/3 in Core. Advanced Coding `coding-advanced/2` passed all three tasks. The retained tokenizer comparison found a decomposed-Unicode discrepancy; witnessed Core geometries still passed. Reasoning and structured-output negatives are retained. This is not a claim of full tokenizer equivalence, original-model fidelity, or Agentic readiness.

All eight bounded Practical Context probes passed; 16,384 configured tokens are not a verified useful-context maximum. Both Core performance workloads retained all three observations. Native decode and prefill, first generated delta and end-to-end time are distinct. Memory samples are device-wide bounds, not process peaks.

Original blinded adjudication used a calibrated stateless AI route; the backing provider and model were not exposed. This was not independent human adjudication.

## Evidence

The [accepted structured export](website-publication.json) retains all original outcomes and measurement facets. Frozen profile `ff79e0fa45a30bfe7d7399dff2e355d89c27c205a983771d908e2bda24ab2a5d`; independent replay verified 64/64 identities.

- `baseline` manifest `14decea22f2a87031649d026fe140cf7f7189fc7932a37472c701f4cd8a77c16`; implementation inventory `99ff00160714779385885a22894100559db5937280779ed1851f3a5766d1d992`.
- `coding` manifest `4c0aca1aac33417e4a0d2cd5b04ef72dc429aa2e4711d2340477755bd91cb71b`; implementation inventory `99ff00160714779385885a22894100559db5937280779ed1851f3a5766d1d992`.

## Separate LocalMaxxing benchmark

NOT_RUN: exact internal-derivative service eligibility was not established. No measurements were substituted.
