# IBM Granite 4.0-H-Tiny: Dedicated LocalMaxxing speed benchmark

[View the public LocalMaxxing run](https://www.localmaxxing.com/en/models/ibm-granite/granite-4.0-h-tiny-GGUF?run=cmxcibpqv00p8qm012wcssiyy) (`cmxcibpqv00p8qm012wcssiyy`). Service status: **APPROVED**; verified run: **yes**.

| Measurement | Value |
|---|---:|
| Native decode | 224.884 tok/s |
| Native prefill | 1,309.708 tok/s |
| Streaming TTFT | 174.919 ms |
| Client end-to-end | 4.724424 s |
| Native rendered prompt / emitted tokens | 225 / 1,024 |
| Native decode steps | 1,023 |
| Sampled run-wide peak VRAM | 7,590 MiB |

## Tested deployment

[Q8_0 GGUF](https://huggingface.co/ibm-granite/granite-4.0-h-tiny-GGUF/blob/240a43d5efe7bdcfa4205b0019bb95e4cc6e5315/granite-4.0-h-tiny-Q8_0.gguf), 7,390,331,744 bytes, SHA-256 `6d89e0698c7e88ebe26efcf59aa22786bf36b729705edbd76c6b118c8df9b297`. Apache-2.0 source attribution. NVIDIA GeForce RTX 5070 / CUDA, llama.cpp `b12556-50518b64c6f2191a116d2760042f106c4b3387d7`, 16,384 configured context, one slot, f16 KV, Flash Attention off; Ordinary native instruction checkpoint, no supported reasoning selector (NOT_CONFIGURABLE).

## Measurement scope

Canonical `code-v1` with numbered cache-busting prefix; greedy, cache disabled, zero native cache hits, no speculation. Two completed warmups and five completed timed streams. Decode, prefill, TTFT and elapsed time all refer to the actual median-decode observation `timed-1`. TTFT describes the first qualifying streamed delta, not the first usable answer. Sampled peak VRAM is from the whole run. Not a scientific workload, readiness classification or recommendation.
