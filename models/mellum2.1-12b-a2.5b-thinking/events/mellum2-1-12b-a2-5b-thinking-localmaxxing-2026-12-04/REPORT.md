## Dedicated LocalMaxxing speed benchmark

[View the public LocalMaxxing run](https://www.localmaxxing.com/en/models/JetBrains/Mellum2.1-12B-A2.5B-Thinking-GGUF?run=cmx99w8y001fmmf01dwf6eplr) (`cmx99w8y001fmmf01dwf6eplr`). Service status: **APPROVED**; verified run: **yes**.

| Measurement | Value |
|---|---:|
| Native generation | 130.83 tok/s |
| Native prefill | 533.76 tok/s |
| Client time to first token | 444.52 ms |
| Prompt / completion | 228 / 1024 tokens |
| Configured context capacity | 16,384 tokens |

### Tested deployment

- Accelerator: AMD Radeon AI PRO R9700; one benchmark GPU.
- Runtime: llama.cpp `b12556-50518b64c6f2191a116d2760042f106c4b3387d7`; native backend: HIP (LocalMaxxing enumeration: `rocm`). b12556 Release, GGML_HIP=ON, GGML_CUDA_FA=OFF, ROCm 7.1.1 (service backend: rocm; native backend: HIP).
- Model artifact: JetBrains/Mellum2.1-12B-A2.5B-Thinking-GGUF; revision 42f68c5f53975b7b88bd6dca61161ae88dc3c149; GGUF Q4_K_M; sha256 ecc4d5b8107fc219e23c494b2d107552137637b6c6002ee713e0ba8af7fa2755.
- Native reasoning: on (FlashAttention off; model-specific HIP candidate only).

### Measurement scope

LocalMaxxing canonical `code-v1`, temperature 0, one slot, two warmups and five timed requests. No prompt reuse was recorded; each request used a fresh nonce. Decode is the median timed observation; prefill and TTFT come from that same observation. Completion counts include native reasoning, with no separately measured reasoning-token breakdown. TTFT ends at the first streamed reasoning or content delta.

This is a **dedicated LocalMaxxing benchmark**, not a WELP performance observation, scientific score, context validation, or serving recommendation.
