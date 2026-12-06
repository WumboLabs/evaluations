## Dedicated LocalMaxxing speed benchmark

[View the public LocalMaxxing run](https://www.localmaxxing.com/en/models/KRAFTON/Raon-1-nano-gguf?run=cmxbbtcl2003unx012q2hts3m) (`cmxbbtcl2003unx012q2hts3m`). Service status: **APPROVED**; verified run: **yes**.

| Measurement | Value |
|---|---:|
| Native generation | 179.96 tok/s |
| Native prefill | 4963.67 tok/s |
| Client time to first token | 45.03 ms |
| Prompt / completion | 179 / 1024 tokens |
| Configured context capacity | 16,384 tokens |
| Sampled peak VRAM | 2,310 MiB |

### Tested deployment

- Accelerator: NVIDIA GeForce RTX 5070 / CUDA; one GPU.
- Runtime: llama.cpp `b0-4d72ff0d45d5795aa4bd9655a77501269b52e1bc`; native SM120a, CUDA 12.8.1; NVIDIA driver 595.112.07.
- Model artifact: KRAFTON/Raon-1-nano-gguf; revision 680b8f82004a5de0a0726c8611739baeb20bea3a; GGUF Q8_0; 3391016320 bytes; SHA-256 5b4d73eaace1a96f872af4b7e7650bdc8a13389f7ac3da9eeebe06e146d22421.
- Native reasoning: ON. FlashAttention off. No MTP or speculative decoding.

### Measurement scope

LocalMaxxing canonical `code-v1`, greedy, one slot, two warmups and five timed requests. No reported prompt reuse. Decode is the median timed observation (timed-2); prefill and TTFT are from that same observation, not separately selected medians. TTFT ends at the first streamed reasoning or content delta. Native token counts are inclusive.

This is a **dedicated LocalMaxxing benchmark**, not WELP science, context validation, or a deployment recommendation.
