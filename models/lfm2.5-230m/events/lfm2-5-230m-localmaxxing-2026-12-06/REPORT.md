## Dedicated LocalMaxxing speed benchmark

[View the public LocalMaxxing run](https://www.localmaxxing.com/en/models/LiquidAI/LFM2.5-230M-GGUF?run=cmxbtwpzm006nqm01me4qmdeo) (`cmxbtwpzm006nqm01me4qmdeo`). Service status: **APPROVED**; verified run: **yes**.

| Measurement | Value |
|---|---:|
| Native generation | 789.186 tok/s |
| Native prefill | 31736.788 tok/s |
| Client time to first token | 13.738 ms |
| Prompt / completion | 218 / 1024 tokens |
| Sampled peak VRAM | 1,010 MiB |

### Tested deployment

- NVIDIA GeForce RTX 5070 / CUDA; llama.cpp `b12556-50518b64c6f2191a116d2760042f106c4b3387d7`. Native SM120a CUDA 12.8.1; NVIDIA driver 595.112.07; reasoning not configurable (publisher template default); FlashAttention off; FP16 KV; no speculative decoding; one slot; 16,384 configured context. Not a serving recommendation.
- [Original publisher revision](https://huggingface.co/LiquidAI/LFM2.5-230M/tree/40cb2ad3b3044d5a41eee083a6103c8b523afa45); [verified GGUF revision](https://huggingface.co/LiquidAI/LFM2.5-230M-GGUF/tree/03502067c64ce32ac4fe87b0cec0310a1a13d3e9). LFM Open License v1.0. No weights redistributed. LiquidAI/LFM2.5-230M-GGUF; revision 03502067c64ce32ac4fe87b0cec0310a1a13d3e9; GGUF BF16; 461884256 bytes; SHA-256 9a47cffa8c86d071e4cdb2adf6861251fecd6191c226c88607a193a0d9cc5a38.

### Measurement scope

LocalMaxxing canonical `code-v1`, greedy, one slot, two warmups and five timed streams, `cache_prompt:false` and zero reported cache hits. Decode is the median timed observation (`timed-4`); prefill and client TTFT come from the same repeat. TTFT ends at the first streamed reasoning or content delta. Native emitted-token counts are inclusive.

Dedicated benchmark only, not WELP science, context validation, cold-start measurement, or a deployment recommendation.

Scientific evaluation incomplete and not accepted. This benchmark uses cache-disabled requests only; it does not establish cache-enabled operation, checkpoint restoration, cold-start performance, general capability, or production readiness.
