## Dedicated LocalMaxxing speed benchmark

[View the public LocalMaxxing run](https://www.localmaxxing.com/en/models/unsloth/GLM-4.7-Flash-GGUF?run=cmx99ihyl01f5mf0193npy7j0) (`cmx99ihyl01f5mf0193npy7j0`). Service status: **APPROVED**; verified run: **yes**.

| Measurement | Value |
|---|---:|
| Native generation | 113.66 tok/s |
| Native prefill | 1498.76 tok/s |
| Client time to first token | 137.85 ms |
| Prompt / completion | 205 / 1024 tokens |
| Configured context capacity | 16,384 tokens |

### Tested deployment

- Accelerator: AMD Radeon AI PRO R9700; one benchmark GPU.
- Runtime: llama.cpp `b12556-50518b64c6f2191a116d2760042f106c4b3387d7`; native backend: Vulkan. b12556 Release, GGML_VULKAN=ON, Mesa RADV 26.2.8.
- Model artifact: unsloth/GLM-4.7-Flash-GGUF; revision 0d32489ecb9db6d2a4fc93bd27ef01519f95474d; GGUF Q4_K_M; 18312339808 bytes; sha256 29837ed2c0fc5f51981adf8ac8083fcf80743c598381f13e9f06cbad0498b174.
- Native reasoning: on.

### Measurement scope

LocalMaxxing canonical `code-v1`, temperature 0, one slot, two warmups and five timed requests. No prompt reuse was recorded; each request used a fresh nonce. Decode is the median timed observation; prefill and TTFT come from that same observation. Completion counts include native reasoning, with no separately measured reasoning-token breakdown. TTFT ends at the first streamed reasoning or content delta.

This is a **dedicated LocalMaxxing benchmark**, not a WELP performance observation, scientific score, context validation, or serving recommendation.
