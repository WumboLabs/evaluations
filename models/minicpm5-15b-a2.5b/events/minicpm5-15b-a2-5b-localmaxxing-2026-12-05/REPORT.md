## Dedicated LocalMaxxing speed benchmark

[View the public LocalMaxxing run](https://www.localmaxxing.com/en/models/openbmb/MiniCPM5-15B-A2.5B-GGUF?run=cmxbbt3aq003enx0157ly6q0b) (`cmxbbt3aq003enx0157ly6q0b`). Service status: **APPROVED**; verified run: **yes**.

| Measurement | Value |
|---|---:|
| Native generation | 182.95 tok/s |
| Native prefill | 3491.75 tok/s |
| Client time to first token | 73.32 ms |
| Prompt / completion | 213 / 1024 tokens |
| Configured context capacity | 16,384 tokens |
| Sampled peak VRAM | 9,516 MiB |

### Tested deployment

- Accelerator: NVIDIA GeForce RTX 5070 / CUDA; one GPU.
- Runtime: llama.cpp `b0-7258196bf3df9cd7d78e8a00111f5412cf8c55da-sensenova-pr32588`; native SM120a, CUDA 12.8.1; NVIDIA driver 595.112.07.
- Model artifact: openbmb/MiniCPM5-15B-A2.5B-GGUF; revision 9f0e57b2c67d789c4d746ea10090653fa37886c9; GGUF Q4_K_M; 9115883936 bytes; SHA-256 658e7b698a9ad0a7bd061b9a676a48c5c6acc0cf8bb98e327d6b3c8b306cf523.
- Native reasoning: ON. FlashAttention off. No MTP or speculative decoding.

### Measurement scope

LocalMaxxing canonical `code-v1`, greedy, one slot, two warmups and five timed requests. No reported prompt reuse. Decode is the median timed observation (timed-1); prefill and TTFT are from that same observation, not separately selected medians. TTFT ends at the first streamed reasoning or content delta. Native token counts are inclusive.

This is a **dedicated LocalMaxxing benchmark**, not WELP science, context validation, or a deployment recommendation.
