# Qwen3-4B-Instruct-2507: Dedicated LocalMaxxing speed benchmark

[View the public LocalMaxxing run](https://www.localmaxxing.com/en/models/bartowski/Qwen_Qwen3-4B-Instruct-2507-GGUF?run=cmxcibuc300pjqm01kec9nbuj) (`cmxcibuc300pjqm01kec9nbuj`). Service status: **APPROVED**; verified run: **yes**.

| Measurement | Value |
|---|---:|
| Native decode | 112.378 tok/s |
| Native prefill | 5,713.815 tok/s |
| Streaming TTFT | 44.503 ms |
| Client end-to-end | 9.144821 s |
| Native rendered prompt / emitted tokens | 208 / 1,024 |
| Native decode steps | 1,023 |
| Sampled run-wide peak VRAM | 6,904 MiB |

## Tested deployment

[Q8_0 GGUF](https://huggingface.co/bartowski/Qwen_Qwen3-4B-Instruct-2507-GGUF/blob/ae44f08e1392f39c0e474af10c3ff8355c8b6688/Qwen_Qwen3-4B-Instruct-2507-Q8_0.gguf), 4,280,405,216 bytes, SHA-256 `260b5b5b6ad73e44df81a43ea1f5c11c37007b6bac18eb3cd2016e8667c19662`. Apache-2.0 source attribution. NVIDIA GeForce RTX 5070 / CUDA, llama.cpp `b12556-50518b64c6f2191a116d2760042f106c4b3387d7`, 16,384 configured context, one slot, f16 KV, Flash Attention off; Standalone non-thinking post-trained checkpoint, NOT_CONFIGURABLE. Native template-file binding served the unmodified pinned publisher byte sequence (2,630 bytes, SHA-256 `64f85b198065d0fba2a81f37e10ed68161ce2c19a754c7100e67e0ca2ee9c326`). It does not use the converter’s generic embedded template.

## Measurement scope

Canonical `code-v1` with numbered cache-busting prefix; greedy, cache disabled, zero native cache hits, no speculation. Two completed warmups and five completed timed streams. Decode, prefill, TTFT and elapsed time all refer to the actual median-decode observation `timed-2`. TTFT describes the first qualifying streamed delta, not the first usable answer. Sampled peak VRAM is from the whole run. Not a scientific workload, readiness classification or recommendation.
