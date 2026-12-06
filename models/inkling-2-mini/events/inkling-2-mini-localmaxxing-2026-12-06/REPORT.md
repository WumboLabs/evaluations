## Dedicated LocalMaxxing speed benchmark

[View the public LocalMaxxing run](https://www.localmaxxing.com/en/models/ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF?run=cmxcbo0zu00nbqm01wxj0k75s) (`cmxcbo0zu00nbqm01wxj0k75s`). Service status: **APPROVED**; verified run: **yes**.

| Measurement | Value |
|---|---:|
| Native generation | 107.778 tok/s |
| Native prefill | 777.642 tok/s |
| Streaming TTFT | 328.964 ms |
| Client end-to-end duration | 9.790 s |
| Native prompt / emitted tokens | 227 / 1,024 |
| Native decode steps | 1,023 |
| Sampled run-wide peak VRAM | 9,488 MiB |

### Tested deployment

NVIDIA GeForce RTX 5070 / CUDA; llama.cpp `b13024-2ed8d0971bdc7b488dd58d21fd6ce1a0dc2b5737`. Native SM120a CUDA; native high reasoning effort 0.9; Flash Attention on; compact f16 sliding-window KV; one slot; 16,384 configured context; no speculative decoding. Not a serving recommendation.

[GSQ-RCO Q2_K_XL artifact](https://huggingface.co/ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF/blob/f0da1097633dd7c2f5733e4077cff861be122245/Inkling-2-Mini-GSQ-RCO-Q2_K_XL.gguf); 9,792,516,224 bytes; SHA-256 `df264db473adf61660f1968726646a73599e295e882d6a120f675363bd8179e0`. Apache-2.0 with the [publisher Model Acceptable Use Policy](https://thinkingmachines.ai/model-acceptable-use-policy/). No weights redistributed.

### Measurement scope

Canonical `code-v1`; one slot, greedy sampling, two warmups and five timed streams; `cache_prompt:false` and zero native cache hits. Decode, prefill, TTFT and duration use the same representative median-decode repeat (`timed-3`). TTFT is measured at the first streamed reasoning or content delta, not the first usable final answer. Sampled VRAM is run-wide, not a per-repeat value. This is a dedicated performance benchmark, not part of WELP science, a model quality measure or a serving recommendation.
