## Dedicated LocalMaxxing speed benchmark

[View the public LocalMaxxing run](https://www.localmaxxing.com/en/models/prism-ml/Ternary-Bonsai-2.5-27B-GGUF?run=cmx999gql01enmf014ysn0u27) (`cmx999gql01enmf014ysn0u27`). Service status: **APPROVED**; verified run: **yes**.

| Measurement | Value |
|---|---:|
| Native generation | 51.08 tok/s |
| Native prefill | 575.83 tok/s |
| Client time to first token | 468.85 ms |
| Prompt / completion | 269 / 1024 tokens |
| Configured context capacity | 16,384 tokens |

### Tested deployment

- Accelerator: AMD Radeon AI PRO R9700; one benchmark GPU.
- Runtime: llama.cpp `b12556-50518b64c6f2191a116d2760042f106c4b3387d7`; native backend: Vulkan. b12556 Release, GGML_VULKAN=ON, Mesa RADV 26.2.8.
- Model artifact: prism-ml/Ternary-Bonsai-2.5-27B-GGUF; revision 28a7093cc25bc151cc2b284c5570f12ce343fdcf; GGUF Q2_0; 7,673,194,848 bytes, SHA-256 84496171ca79d4d33fb45612a2afd8303ec494baf916281023b7dc9cb3b3b9fa.
- Native reasoning: on (xhigh; upstream-compatible Hadamard-basis Q2_0, not PTQ1_0 or PQ2_0).

### Measurement scope

LocalMaxxing canonical `code-v1`, temperature 0, one slot, two warmups and five timed requests. No prompt reuse was recorded; each request used a fresh nonce. Decode is the median timed observation; prefill and TTFT come from that same observation. Completion counts include native reasoning, with no separately measured reasoning-token breakdown. TTFT ends at the first streamed reasoning or content delta.

This is a **dedicated LocalMaxxing benchmark**, not a WELP performance observation, scientific score, context validation, or serving recommendation.
