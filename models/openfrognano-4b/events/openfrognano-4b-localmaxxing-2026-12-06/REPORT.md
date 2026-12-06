## Dedicated LocalMaxxing speed benchmark

[View the public LocalMaxxing run](https://www.localmaxxing.com/en/models/bartowski/Tiiny_OpenFrogNano-4B-GGUF?run=cmxbtwp4a006iqm01l5bnugay) (`cmxbtwp4a006iqm01l5bnugay`). Service status: **APPROVED**; verified run: **yes**.

| Measurement | Value |
|---|---:|
| Native generation | 66.970 tok/s |
| Native prefill | 1488.735 tok/s |
| Client time to first token | 149.623 ms |
| Prompt / completion | 218 / 1024 tokens |
| Sampled peak VRAM | 8,978 MiB |

### Tested deployment

- NVIDIA GeForce RTX 5070 / CUDA; llama.cpp `b12556-50518b64c6f2191a116d2760042f106c4b3387d7`. Native SM120a CUDA 12.8.1; NVIDIA driver 595.112.07; reasoning ON; FlashAttention off; FP16 KV; no speculative decoding; one slot; 16,384 configured context. Not a serving recommendation. 33/33 reported CUDA offload layers; CUDA model buffer 8,023.67 MiB; CPU-mapped model buffer 1,212.50 MiB, reported separately. FP16 KV 512 MiB and recurrent state 50.25 MiB.
- [Original publisher revision](https://huggingface.co/Tiiny/OpenFrogNano-4B/tree/0d7fd0232473f531ef072364648381d78109a257); [verified GGUF revision](https://huggingface.co/bartowski/Tiiny_OpenFrogNano-4B-GGUF/tree/fda227e0ccd4001a834356b3fa1503e922532ed0). Apache-2.0. No weights redistributed. bartowski/Tiiny_OpenFrogNano-4B-GGUF; revision fda227e0ccd4001a834356b3fa1503e922532ed0; GGUF BF16; 8424391072 bytes; SHA-256 37463acb7703d5c13e4d9df9310b25b90aa69627f5cdf85e85735f2b05e24bd9.

### Measurement scope

LocalMaxxing canonical `code-v1`, greedy, one slot, two warmups and five timed streams, `cache_prompt:false` and zero reported cache hits. Decode is the median timed observation (`timed-3`); prefill and client TTFT come from the same repeat. TTFT ends at the first streamed reasoning or content delta. Native emitted-token counts are inclusive.

Dedicated benchmark only, not WELP science, context validation, cold-start measurement, or a deployment recommendation.
