## Dedicated LocalMaxxing speed benchmark

[View the public LocalMaxxing run](https://www.localmaxxing.com/en/models/bartowski/NousResearch_Arete-27B-GGUF?run=cmx99esw001eumf016732pysd) (`cmx99esw001eumf016732pysd`). Service status: **APPROVED**; verified run: **yes**.

| Measurement | Value |
|---|---:|
| Native generation | 30.96 tok/s |
| Native prefill | 535.71 tok/s |
| Client time to first token | 504.18 ms |
| Prompt / completion | 269 / 1024 tokens |
| Configured context capacity | 16,384 tokens |

### Tested deployment

- Accelerator: AMD Radeon AI PRO R9700; one benchmark GPU.
- Runtime: llama.cpp `b12556-50518b64c6f2191a116d2760042f106c4b3387d7`; native backend: Vulkan. b12556 Release, GGML_VULKAN=ON, Mesa RADV 26.2.8.
- Model artifact: bartowski/NousResearch_Arete-27B-GGUF; revision 9762c8502a79bd2b8634735d75f426b9febe092c; GGUF Q4_K_M; 17,203,416,064 bytes, SHA-256 6f186a1fe0c4f741acb3a35b5df96bc2fc7279651f48500246e56079418f091b.
- Native reasoning: on (xhigh).

### Measurement scope

LocalMaxxing canonical `code-v1`, temperature 0, one slot, two warmups and five timed requests. No prompt reuse was recorded; each request used a fresh nonce. Decode is the median timed observation; prefill and TTFT come from that same observation. Completion counts include native reasoning, with no separately measured reasoning-token breakdown. TTFT ends at the first streamed reasoning or content delta.

This is a **dedicated LocalMaxxing benchmark**, not a WELP performance observation, scientific score, context validation, or serving recommendation.
