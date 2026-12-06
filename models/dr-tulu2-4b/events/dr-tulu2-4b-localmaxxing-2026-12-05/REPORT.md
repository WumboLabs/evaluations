## Dedicated LocalMaxxing speed benchmark

[View the public LocalMaxxing run](https://www.localmaxxing.com/en/models/bartowski/allenai_DR-Tulu2-4B-GGUF?run=cmxb94zz6000hnx01kxgc6kq8) (`cmxb94zz6000hnx01kxgc6kq8`). Service status: **APPROVED**; verified run: **yes**.

| Measurement | Value |
|---|---:|
| Native generation | 112.56 tok/s |
| Native prefill | 1968.04 tok/s |
| Client time to first token | 113.28 ms |
| Prompt / completion | 217 / 1024 tokens |
| Configured context capacity | 16,384 tokens |
| Sampled peak VRAM | 5,224 MiB |

### Tested deployment

- Accelerator: NVIDIA GeForce RTX 5070 / CUDA; one GPU.
- Runtime: llama.cpp `b12556-50518b64c6f2191a116d2760042f106c4b3387d7`; native SM120a, CUDA 12.8.1; NVIDIA driver 595.112.07.
- Model artifact: bartowski/allenai_DR-Tulu2-4B-GGUF; revision 71847f39f71b2c9efa2eb76676c599f008e8fd22; GGUF Q8_0; 4482401472 bytes; SHA-256 13720f2010b4ff1f4f113a5a76d94caf8dc8e2416a816591c60f5fe71da8d97b.
- Native reasoning: ON. FlashAttention off. No MTP or speculative decoding.

### Measurement scope

LocalMaxxing canonical `code-v1`, greedy, one slot, two warmups and five timed requests. No reported prompt reuse. Decode is the median timed observation (timed-4); prefill and TTFT are from that same observation, not separately selected medians. TTFT ends at the first streamed reasoning or content delta. Native token counts are inclusive.

This is a **dedicated LocalMaxxing benchmark**, not WELP science, context validation, or a deployment recommendation.
