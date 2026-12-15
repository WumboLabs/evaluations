# Qwen3-4B: Model/Core

HUMAN_ACCEPTED for this exact deployment and its recorded limitations.

## Tested deployment

- [Qwen/Qwen3-4B-GGUF, exact release](https://huggingface.co/Qwen/Qwen3-4B-GGUF/tree/bc640142c66e1fdd12af0bd68f40445458f3869b) (Apache-2.0); `Qwen3-4B-Q5_K_M.gguf`, 2,889,513,184 bytes, SHA-256 `aca596860e8cb40af6539e3f2ea40df305f42515deac56d49c08d39a02e6533f`. No weights or upstream model materials are redistributed.
- NVIDIA GeForce RTX 5070 / CUDA; retained llama.cpp b12556-50518b64c6f2191a116d2760042f106c4b3387d7; 16,384 configured tokens, one slot. Non-thinking arm of the original dual-mode model, FlashAttention off, 37/37 layers reported offloaded.
- WELP v1.7.1 Core; offline historical verification with Stable v1.7.2. Profile `qwen3-4b-rtx5070-cuda-batch12-cont-off-2026-12-14`.

## Model/Core /4 outcome

**45 PASS / 13 FAIL / 1 budget-limited** across 59 applicable capabilities. The two performance workloads are separate; both completed. Original failures and limits are retained in the [structured result](website-publication.json).

## Deployment-specific limitations

Instruction following 15/15 and structured output 2/2; Coding 3/5 and Practical Context 6/8. Native call qualification passed, but the scored tool-recovery witness was budget-limited. Advanced Tool Use was deferred and not run. This is not Instruct-2507.

Configured context is not a practical default, a useful maximum or production advice. Performance is specific to this deployment and workload; the separate LocalMaxxing benchmark is not a WELP result. Four blinded AI-assisted Core judgments were calibrated against 11 cases; the stateless reviewer route was recorded and the backing provider/model was not exposed. The owner accepted the scientific record, which does not turn those original judgments into independent human adjudication.
