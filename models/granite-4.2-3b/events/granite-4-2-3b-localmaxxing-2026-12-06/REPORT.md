## Dedicated LocalMaxxing speed benchmark

[View the public LocalMaxxing run](https://www.localmaxxing.com/en/models/ibm-granite/granite-4.2-3b-GGUF?run=cmxbtwmx8006bqm01hjda02vj) (`cmxbtwmx8006bqm01hjda02vj`). Service status: **APPROVED**; verified run: **yes**.

| Measurement | Value |
|---|---:|
| Native generation | 79.401 tok/s |
| Native prefill | 3458.080 tok/s |
| Client time to first token | 67.940 ms |
| Prompt / completion | 225 / 1024 tokens |
| Sampled peak VRAM | 8,352 MiB |

### Tested deployment

- NVIDIA GeForce RTX 5070 / CUDA; llama.cpp `b12556-50518b64c6f2191a116d2760042f106c4b3387d7`. Native SM120a CUDA 12.8.1; NVIDIA driver 595.112.07; reasoning ON; FlashAttention off; FP16 KV; no speculative decoding; one slot; 16,384 configured context. Not a serving recommendation. 41/41 reported CUDA offload layers; CUDA weight buffer 6,490.79 MiB; CPU-mapped model buffer 490.00 MiB, reported separately. FP16 KV 1,280 MiB.
- [Original publisher revision](https://huggingface.co/ibm-granite/granite-4.2-3b/tree/4e9c275e232f10211ec88644d106a1f6a1b60e06); [verified GGUF revision](https://huggingface.co/ibm-granite/granite-4.2-3b-GGUF/tree/c40945d71cd90f249a56985e8155551a9188dc30). Apache-2.0. No weights redistributed. ibm-granite/granite-4.2-3b-GGUF; revision c40945d71cd90f249a56985e8155551a9188dc30; GGUF BF16; 7323461152 bytes; SHA-256 8aad15f38ab5796190c9701b1913fd8f0bef01968a42cd16ffe469831564ef47.

### Measurement scope

LocalMaxxing canonical `code-v1`, greedy, one slot, two warmups and five timed streams, `cache_prompt:false` and zero reported cache hits. Decode is the median timed observation (`timed-5`); prefill and client TTFT come from the same repeat. TTFT ends at the first streamed reasoning or content delta. Native emitted-token counts are inclusive.

Dedicated benchmark only, not WELP science, context validation, cold-start measurement, or a deployment recommendation.
