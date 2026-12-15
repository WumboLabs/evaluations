# Recursive Flint: Model/Core and Advanced Coding

HUMAN_ACCEPTED for this exact deployment and its recorded limitations.

## Tested deployment

- [RecursiveSI/flint-int4-gguf, exact release](https://huggingface.co/RecursiveSI/flint-int4-gguf/tree/9c47151036bc2c34331142dda04488bceab2bc9f) (Apache-2.0); `flint-int4-q4_1.gguf`, 25,992,966,976 bytes, SHA-256 `43c07baccdba42eb7528a9630ee15699b1942c297291dc1b39a061f508ee1a4b`. No weights or upstream model materials are redistributed.
- AMD Radeon AI PRO R9700 / Vulkan; retained llama.cpp b12556-50518b64c; 16,384 configured tokens, one slot. Reasoning is not configurable; FlashAttention on, 50/50 layers resident, compact sliding-window attention.
- WELP v1.7.0 Core and Coding; offline historical verification with Stable v1.7.2. Profile `flint-r9700-vulkan-batch12-retry-not-configurable-2026-12-13`.

## Model/Core /4 outcome

**56 PASS / 2 FAIL / 1 budget-limited** across 59 applicable capabilities. The two performance workloads are separate; both completed. Original failures and limits are retained in the [structured result](website-publication.json).

## Deployment-specific limitations

Core Coding 5/5, Tool Use 3/3, Practical Context 8/8. Diagnosis overclaimed evidence once; an exact extraction failed; one factuality probe exhausted its budget. Advanced Coding 3/3 PASS. Largest measured prompt 8,148 tokens. An earlier startup stopped before scored dispatch on a local swap cutoff. During the accepted run, startup paging and light pressure around timing samples were recorded; no speed effect was established.

Configured context is not a practical default, a useful maximum or production advice. Performance is specific to this deployment and workload; the separate LocalMaxxing benchmark is not a WELP result. Four blinded AI-assisted Core judgments were calibrated against 11 cases; the stateless reviewer route was recorded and the backing provider/model was not exposed. The owner accepted the scientific record, which does not turn those original judgments into independent human adjudication.
