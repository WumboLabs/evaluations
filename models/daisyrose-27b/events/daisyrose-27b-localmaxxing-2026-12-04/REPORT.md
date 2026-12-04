## Dedicated LocalMaxxing speed benchmark

[View the public LocalMaxxing run](https://www.localmaxxing.com/en/models/RadixArk/DaisyRose-27B-GGUF?run=cmx9969p201ejmf01f15ysd5q) (`cmx9969p201ejmf01f15ysd5q`). Service status: **APPROVED**; verified run: **yes**.

| Measurement | Value |
|---|---:|
| Native generation | 32.22 tok/s |
| Native prefill | 567.22 tok/s |
| Client time to first token | 476.09 ms |
| Prompt / completion | 269 / 1024 tokens |
| Configured context capacity | 16,384 tokens |

### Tested deployment

- Accelerator: AMD Radeon AI PRO R9700; one benchmark GPU.
- Runtime: llama.cpp `b12556-50518b64c6f2191a116d2760042f106c4b3387d7`; native backend: Vulkan. b12556 Release, GGML_VULKAN=ON, Mesa RADV 26.2.8.
- Model artifact: RadixArk/DaisyRose-27B-GGUF; revision 2d4e6ad913f39b085e4eb5a60a32718399b8cb8e; GGUF Q4_K_M; 16,619,308,512 bytes, SHA-256 620ce36cbec7634d41e0edfdb60fd1508979bf15e2628dd891a38e97ddaf8148.
- Native reasoning: on (xhigh).

### Measurement scope

LocalMaxxing canonical `code-v1`, temperature 0, one slot, two warmups and five timed requests. No prompt reuse was recorded; each request used a fresh nonce. Decode is the median timed observation; prefill and TTFT come from that same observation. Completion counts include native reasoning, with no separately measured reasoning-token breakdown. TTFT ends at the first streamed reasoning or content delta.

This is a **dedicated LocalMaxxing benchmark**, not a WELP performance observation, scientific score, context validation, or serving recommendation.
