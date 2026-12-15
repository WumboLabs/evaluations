# Sage-Evolve-35B: Model/Core and Advanced Coding

HUMAN_ACCEPTED for this exact deployment and its recorded limitations.

## Tested deployment

- [bartowski/Sage-Evolve-35B-GGUF, exact release](https://huggingface.co/bartowski/Sage-Evolve-35B-GGUF/tree/440032e9cbe4f65a32bf8d000e265329254ab32b) (MIT); `Sage-Evolve-35B-Q4_K_M.gguf`, 21,621,065,440 bytes, SHA-256 `b416482542d4f8c6477869e5b9ed2c0647874826a33494481f81ff7cbaf0c974`. No weights or upstream model materials are redistributed.
- AMD Radeon AI PRO R9700 / Vulkan; retained llama.cpp b12556-50518b64c; 16,384 configured tokens, one slot. Reasoning ON, embedded MTP disabled, FlashAttention on, 42/42 layers reported offloaded.
- WELP v1.7.0 Core and v1.7.1 Coding; offline historical verification with Stable v1.7.2. Profile `sage-evolve-35b-r9700-vulkan-batch12-on-2026-12-13`.

## Model/Core /4 outcome

**54 PASS / 5 FAIL** across 59 applicable capabilities. The two performance workloads are separate; both completed. Original failures and limits are retained in the [structured result](website-publication.json).

## Deployment-specific limitations

Core Coding 5/5, Tool Use 3/3, Practical Context 8/8; Advanced Coding 3/3 PASS. Some exact and reliability checks failed. The historical original conversion-input revision was not independently attested. Host paging was observed mainly during Advanced startup; no speed effect was established.

Configured context is not a practical default, a useful maximum or production advice. Performance is specific to this deployment and workload; the separate LocalMaxxing benchmark is not a WELP result. Four blinded AI-assisted Core judgments were calibrated against 11 cases; the stateless reviewer route was recorded and the backing provider/model was not exposed. The owner accepted the scientific record, which does not turn those original judgments into independent human adjudication.
