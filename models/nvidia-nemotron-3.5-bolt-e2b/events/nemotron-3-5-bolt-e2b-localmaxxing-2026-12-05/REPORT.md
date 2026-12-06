## Dedicated LocalMaxxing speed benchmark

[View the public LocalMaxxing run](https://www.localmaxxing.com/en/models/nvidia/NVIDIA-Nemotron-3.5-Bolt-E2B-2GB?run=cmxbbt7pb003mnx01hhlb7rms) (`cmxbbt7pb003mnx01hhlb7rms`). Service status: **APPROVED**; verified run: **yes**.

| Measurement | Value |
|---|---:|
| Native generation | 171.32 tok/s |
| Native prefill | 9163.52 tok/s |
| Client time to first token | 46.20 ms |
| Prompt / completion | 226 / 1024 tokens |
| Configured context capacity | 16,384 tokens |
| Sampled peak VRAM | 1,954 MiB |

### Tested deployment

- Accelerator: NVIDIA GeForce RTX 5070 / CUDA; one GPU.
- Runtime: llama.cpp `b12556-50518b64c6f2191a116d2760042f106c4b3387d7`; native SM120a, CUDA 12.8.1; NVIDIA driver 595.112.07.
- Model artifact: nvidia/NVIDIA-Nemotron-3.5-Bolt-E2B-2GB; revision 2d9e14bfc11f514814d65fd3c1f7126ded6cc524; GGUF Q4_K_M; 4094252352 bytes; SHA-256 ca72b685d193c997f7a118aa00d95bf82b6ca69de7b91e540b4b602ac570c014.
- Native reasoning: ON. FlashAttention off. No MTP or speculative decoding.

### Measurement scope

LocalMaxxing canonical `code-v1`, greedy, one slot, two warmups and five timed requests. No reported prompt reuse. Decode is the median timed observation (timed-2); prefill and TTFT are from that same observation, not separately selected medians. TTFT ends at the first streamed reasoning or content delta. Native token counts are inclusive.

This is a **dedicated LocalMaxxing benchmark**, not WELP science, context validation, or a deployment recommendation.
