## Dedicated LocalMaxxing speed benchmark

[View the public LocalMaxxing run](https://www.localmaxxing.com/en/models/AtomicChat/Aion-1.0-Instruct-2.3B-GGUF?run=cmxb9518n000pnx01xrt86400) (`cmxb9518n000pnx01xrt86400`). Service status: **APPROVED**; verified run: **yes**.

| Measurement | Value |
|---|---:|
| Native generation | 183.22 tok/s |
| Native prefill | 5016.79 tok/s |
| Client time to first token | 53.96 ms |
| Prompt / completion | 233 / 1024 tokens |
| Configured context capacity | 16,384 tokens |
| Sampled peak VRAM | 3,412 MiB |

### Tested deployment

- Accelerator: NVIDIA GeForce RTX 5070 / CUDA; one GPU.
- Runtime: llama.cpp `b0-bafa0420c1e57edf04d71587d32fe57d45df7b95-aion-atomic-port`; native SM120a, CUDA 12.8.1; NVIDIA driver 595.112.07.
- Model artifact: AtomicChat/Aion-1.0-Instruct-2.3B-GGUF; revision e6e2c239ebfcf3b3d6dd084ee104a965d5000e7e; GGUF Q8_0; 2440508512 bytes; SHA-256 09459ed53de5324681930fc49e62236a88ec12b17a51346c057d17bcca0dfacc.
- Native reasoning: NOT_CONFIGURABLE. FlashAttention off. No MTP or speculative decoding.

### Measurement scope

LocalMaxxing canonical `code-v1`, greedy, one slot, two warmups and five timed requests. No reported prompt reuse. Decode is the median timed observation (timed-4); prefill and TTFT are from that same observation, not separately selected medians. TTFT ends at the first streamed reasoning or content delta. Native token counts are inclusive.

This is a **dedicated LocalMaxxing benchmark**, not WELP science, context validation, or a deployment recommendation.
