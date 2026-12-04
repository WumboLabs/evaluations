## Dedicated LocalMaxxing speed benchmark

[View the public LocalMaxxing run](https://www.localmaxxing.com/en/models/unsloth/flint-v1.1-GGUF?run=cmx99grhd01f2mf01i3ajvhl7) (`cmx99grhd01f2mf01i3ajvhl7`). Service status: **APPROVED**; verified run: **yes**.

| Measurement | Value |
|---|---:|
| Native generation | 105.51 tok/s |
| Native prefill | 1207.21 tok/s |
| Client time to first token | 177.79 ms |
| Prompt / completion | 197 / 1024 tokens |
| Configured context capacity | 16,384 tokens |

### Tested deployment

- Accelerator: AMD Radeon AI PRO R9700; one benchmark GPU.
- Runtime: llama.cpp `b12556-50518b64c6f2191a116d2760042f106c4b3387d7`; native backend: Vulkan. b12556 Release, GGML_VULKAN=ON, Mesa RADV 26.2.8.
- Model artifact: unsloth/flint-v1.1-GGUF; revision 3a53d35c54c9cc25c24d535df4d262e10ab04b33; GGUF UD-Q4_K_XL; 25105479424 bytes; sha256 22053cd4ac82aeb5b2cef4254e0d729635e0e9741796633788fbb9a06e577d59.
- Native reasoning: available, not configurable.

### Measurement scope

LocalMaxxing canonical `code-v1`, temperature 0, one slot, two warmups and five timed requests. No prompt reuse was recorded; each request used a fresh nonce. Decode is the median timed observation; prefill and TTFT come from that same observation. Completion counts include native reasoning, with no separately measured reasoning-token breakdown. TTFT ends at the first streamed reasoning or content delta.

This is a **dedicated LocalMaxxing benchmark**, not a WELP performance observation, scientific score, context validation, or serving recommendation.
