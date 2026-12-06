## Dedicated LocalMaxxing speed benchmark

[View the public LocalMaxxing run](https://www.localmaxxing.com/en/models/sensenova/SenseNova-Loop-9B-GGUF?run=cmxb952yb000xnx019pcawipf) (`cmxb952yb000xnx019pcawipf`). Service status: **APPROVED**; verified run: **yes**.

| Measurement | Value |
|---|---:|
| Native generation | 44.81 tok/s |
| Native prefill | 745.46 tok/s |
| Client time to first token | 295.48 ms |
| Prompt / completion | 218 / 1024 tokens |
| Configured context capacity | 16,384 tokens |
| Sampled peak VRAM | 6,938 MiB |

### Tested deployment

- Accelerator: NVIDIA GeForce RTX 5070 / CUDA; one GPU.
- Runtime: llama.cpp `b0-7258196bf3df9cd7d78e8a00111f5412cf8c55da-sensenova-pr32588`; native SM120a, CUDA 12.8.1; NVIDIA driver 595.112.07.
- Model artifact: sensenova/SenseNova-Loop-9B-GGUF; revision 921744aac9f0f2d4b55908b2e06def8056236867; GGUF Q5_K_M; 6668502016 bytes; SHA-256 515b9b32e61dcb1d894a9baf4abd602ba54acb503ccd6b4c44ea7028f3ff81a6.
- Native reasoning: ON. FlashAttention off. No MTP or speculative decoding.

### Measurement scope

LocalMaxxing canonical `code-v1`, greedy, one slot, two warmups and five timed requests. No reported prompt reuse. Decode is the median timed observation (timed-3); prefill and TTFT are from that same observation, not separately selected medians. TTFT ends at the first streamed reasoning or content delta. Native token counts are inclusive.

This is a **dedicated LocalMaxxing benchmark**, not WELP science, context validation, or a deployment recommendation.
