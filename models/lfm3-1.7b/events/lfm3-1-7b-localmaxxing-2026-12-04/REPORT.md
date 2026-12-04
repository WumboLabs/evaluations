## Dedicated LocalMaxxing speed benchmark

[View the public LocalMaxxing run](https://www.localmaxxing.com/en/models/LiquidAI/LFM3-1.7B-GGUF?run=cmx99xarf01fqmf0186x2zlsi) (`cmx99xarf01fqmf0186x2zlsi`). Service status: **APPROVED**; verified run: **yes**.

| Measurement | Value |
|---|---:|
| Native generation | 184.84 tok/s |
| Native prefill | 1329.80 tok/s |
| Client time to first token | 162.84 ms |
| Prompt / completion | 215 / 1024 tokens |
| Configured context capacity | 16,384 tokens |

### Tested deployment

- Accelerator: AMD Radeon AI PRO R9700; one benchmark GPU.
- Runtime: llama.cpp `b12556-50518b64c6f2191a116d2760042f106c4b3387d7`; native backend: HIP (LocalMaxxing enumeration: `rocm`). b12556 Release, GGML_HIP=ON, GGML_CUDA_FA=OFF, ROCm 7.1.1 (service backend: rocm; native backend: HIP).
- Model artifact: LiquidAI/LFM3-1.7B-GGUF; revision cd0c74c575b5c416f3011b5b4c298077f26ca8c2; GGUF Q8_0; sha256 8f6b24182258205e9e01e21f1f24a1f208c1e8115578825d202ce39976af20b6.
- Native reasoning: on (FlashAttention off; model-specific HIP candidate only).

### Measurement scope

LocalMaxxing canonical `code-v1`, temperature 0, one slot, two warmups and five timed requests. No prompt reuse was recorded; each request used a fresh nonce. Decode is the median timed observation; prefill and TTFT come from that same observation. Completion counts include native reasoning, with no separately measured reasoning-token breakdown. TTFT ends at the first streamed reasoning or content delta.

This is a **dedicated LocalMaxxing benchmark**, not a WELP performance observation, scientific score, context validation, or serving recommendation.
