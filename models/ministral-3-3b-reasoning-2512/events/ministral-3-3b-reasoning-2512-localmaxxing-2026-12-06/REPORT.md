# Mistral Ministral 3 3B Reasoning 2512: Dedicated LocalMaxxing speed benchmark

WELP science is not published; this separate benchmark makes no capability claim.

[View the public LocalMaxxing run](https://www.localmaxxing.com/en/models/mistralai/Ministral-3-3B-Reasoning-2512-GGUF?run=cmxcibrva00peqm017d8i2tna) (`cmxcibrva00peqm017d8i2tna`). Service status: **APPROVED**; verified run: **yes**.

| Measurement | Value |
|---|---:|
| Native decode | 78.901 tok/s |
| Native prefill | 4,041.938 tok/s |
| Streaming TTFT | 100.392 ms |
| Client end-to-end | 13.053337 s |
| Native rendered prompt / emitted tokens | 330 / 1,024 |
| Native decode steps | 1,023 |
| Sampled run-wide peak VRAM | 8,724 MiB |

## Tested deployment

[BF16 GGUF](https://huggingface.co/mistralai/Ministral-3-3B-Reasoning-2512-GGUF/blob/b432f0a2c144af8a1937b06e2ea7f75ebb4d0b31/Ministral-3-3B-Reasoning-2512-BF16.gguf), 6,866,743,968 bytes, SHA-256 `3fc883e16590a144c344ede199579f2d61877c36e44fdbe3bdc0069d6c61021a`. Apache-2.0 source attribution. NVIDIA GeForce RTX 5070 / CUDA, llama.cpp `b12556-50518b64c6f2191a116d2760042f106c4b3387d7`, 16,384 configured context, one slot, f16 KV, Flash Attention off; Native default reasoning, NOT_CONFIGURABLE. Official embedded 6,206-byte template served as 6,205 bytes after terminal-newline normalization; no substitution with the newer publisher template.

## Measurement scope

Canonical `code-v1` with numbered cache-busting prefix; greedy, cache disabled, zero native cache hits, no speculation. Two completed warmups and five completed timed streams. Decode, prefill, TTFT and elapsed time all refer to the actual median-decode observation `timed-5`. TTFT describes the first qualifying streamed delta, not the first usable answer. Sampled peak VRAM is from the whole run. Not a scientific workload, readiness classification or recommendation.
