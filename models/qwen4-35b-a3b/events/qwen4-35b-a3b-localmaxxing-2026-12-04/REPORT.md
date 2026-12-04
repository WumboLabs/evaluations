## Dedicated LocalMaxxing speed benchmark

[View the public LocalMaxxing run](https://www.localmaxxing.com/en/models/unsloth/Qwen4-35B-A3B-GGUF?run=cmx992mqz01ebmf01vwpb92kh) (`cmx992mqz01ebmf01vwpb92kh`). Service status: **APPROVED**; verified run: **yes**.

| Measurement | Value |
|---|---:|
| Native generation | 95.62 tok/s |
| Native prefill | 1061.13 tok/s |
| Client time to first token | 226.37 ms |
| Prompt / completion | 239 / 1024 tokens |
| Configured context capacity | 16,384 tokens |

### Tested deployment

- Accelerator: AMD Radeon AI PRO R9700; one benchmark GPU.
- Runtime: llama.cpp `b12969-74e7f44650e264c311e777cd894e24f9847dc050`; native backend: Vulkan. Official b12969 Ubuntu x64 Vulkan release; isolated Qwen4; Mesa RADV 26.2.8.
- Model artifact: unsloth/Qwen4-35B-A3B-GGUF; revision 0813a7b787906bca5b033be7a99fc952497374c5; GGUF UD-IQ4_XS; 20,516,282,464 bytes, SHA-256 513d029c8c267ee07c9d6742dd9958629bb73d4046604524ce3a6734b813120c; 11,520,258,240 bytes, SHA-256 419b93856e79a6f2338160d98d3b6b75042c57786af92c3010405b7b808dc4b4.
- Native reasoning: on (high native default, thinking preserved; CPU-mapped n-gram table).

### Measurement scope

LocalMaxxing canonical `code-v1`, temperature 0, one slot, two warmups and five timed requests. No prompt reuse was recorded; each request used a fresh nonce. Decode is the median timed observation; prefill and TTFT come from that same observation. Completion counts include native reasoning, with no separately measured reasoning-token breakdown. TTFT ends at the first streamed reasoning or content delta.

This is a **dedicated LocalMaxxing benchmark**, not a WELP performance observation, scientific score, context validation, or serving recommendation.
