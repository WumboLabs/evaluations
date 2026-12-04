## Dedicated LocalMaxxing speed benchmark

[View the public LocalMaxxing run](https://www.localmaxxing.com/en/models/XHToken/Spark-X2.6-4B-GGUF?run=cmx9dehk401gfmf017gup43v3) (`cmx9dehk401gfmf017gup43v3`). Service status: **APPROVED**; verified run: **yes**.

| Measurement | Value |
|---|---:|
| Native generation | 105.56 tok/s |
| Native prefill | 3703.99 tok/s |
| Client time to first token | 83.22 ms |
| Prompt / completion | 292 / 1024 tokens |
| Configured context capacity | 16,384 tokens |

### Tested deployment

- Accelerator: NVIDIA GeForce RTX 5070; one benchmark GPU.
- Runtime: llama.cpp `b12556-50518b64c6f2191a116d2760042f106c4b3387d7`; native backend: CUDA. CUDA 12.8.1, native SM120a Release, NVIDIA driver 595.112.07; b12556 candidate; FlashAttention off.
- Model artifact: XHToken/Spark-X2.6-4B-GGUF; revision 9d716770ac7477776de5f891f70cdf98b003a5cd; GGUF Q4_K_M; 3543441312 bytes; sha256 91cb2811aebb47ac916aa619d27d4cdd7f4143106b7917accb8ead4cd7f5cbd9.
- Native reasoning: on (high; FlashAttention off).

### Measurement scope

LocalMaxxing canonical `code-v1`, temperature 0, one slot, two warmups and five timed requests. No prompt reuse was recorded; each request used a fresh nonce. Decode is the median timed observation; prefill and TTFT come from that same observation. Completion counts include native reasoning, with no separately measured reasoning-token breakdown. TTFT ends at the first streamed reasoning or content delta.

This is a **dedicated LocalMaxxing benchmark**, not a WELP performance observation, scientific score, context validation, or serving recommendation. Spark’s accepted WELP Model/Core result remains **PARTIALLY_COMPLETE**: one of two WELP performance workloads was measured. The RTX 5070 was explicitly selected; the monitoring samples showed a secondary 90 MiB process allocation on the RTX 2060 SUPER at 0% sampled utilization.
