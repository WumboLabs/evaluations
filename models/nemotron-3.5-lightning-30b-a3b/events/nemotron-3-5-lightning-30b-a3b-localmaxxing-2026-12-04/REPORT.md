## Dedicated LocalMaxxing speed benchmark

[View the public LocalMaxxing run](https://www.localmaxxing.com/en/models/ggml-org/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-GGUF?run=cmx99v5ch01fcmf01fjb620vs) (`cmx99v5ch01fcmf01fjb620vs`). Service status: **APPROVED**; verified run: **yes**.

| Measurement | Value |
|---|---:|
| Native generation | 129.65 tok/s |
| Native prefill | 1418.08 tok/s |
| Client time to first token | 163.33 ms |
| Prompt / completion | 229 / 1024 tokens |
| Configured context capacity | 16,384 tokens |

### Tested deployment

- Accelerator: AMD Radeon AI PRO R9700; one benchmark GPU.
- Runtime: llama.cpp `b12556-50518b64c6f2191a116d2760042f106c4b3387d7`; native backend: Vulkan. b12556 Release, GGML_VULKAN=ON, Mesa RADV 26.2.8.
- Model artifact: ggml-org/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-GGUF; revision 75d8aba6a80eb9481ae3802f39ed8abb06d6e2e0; GGUF Q4_0; 18898091616 bytes; sha256 b09a3de2c7459c63590e23f4ddc52670d12dc7c28fd834e71cb6c917423b133b.
- Native reasoning: on.

### Measurement scope

LocalMaxxing canonical `code-v1`, temperature 0, one slot, two warmups and five timed requests. No prompt reuse was recorded; each request used a fresh nonce. Decode is the median timed observation; prefill and TTFT come from that same observation. Completion counts include native reasoning, with no separately measured reasoning-token breakdown. TTFT ends at the first streamed reasoning or content delta.

This is a **dedicated LocalMaxxing benchmark**, not a WELP performance observation, scientific score, context validation, or serving recommendation.
