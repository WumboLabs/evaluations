# Mistral 5 Nano Preview: R9700 Vulkan Core and Advanced Coding

**HUMAN_ACCEPTED** for this exact resident deployment. Core `model-baseline/4`: **58 PASS / 1 FAIL** across 59 capability identities, plus two complete performance workloads. Advanced `coding-advanced/2`: **3 PASS / 0 FAIL**. Independent offline replay verified 64/64 original identities. These are configuration-specific findings, not a model-level readiness classification.

## Tested deployment

- Mistral 5 Nano Preview (NemoChonk), [Unsloth GGUF revision `230bd63684ec5070de38c6feecec8ce2767de429`](https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF/tree/230bd63684ec5070de38c6feecec8ce2767de429), `NemoChonk-Nano-95B-A7B-Preview-UD-IQ2_XXS.gguf`, 26,760,020,512 bytes, SHA-256 `72a642e0b534291b6af359d08813d31d674d33cd0c5312ee035c0dc081b55839`. The observed [upstream Mistral/NVIDIA preview revision](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/tree/8b1fcd46eae2d962c3ccdab0d1dc929990ac2a07) is not an attested conversion-input commit.
- AMD Radeon AI PRO R9700, llama.cpp Vulkan `b4db4ebf88c515e9d525c4065748741e0912e829`; 41/41 GPU layers, one configured 16,384-token slot, FP16 K/V, Flash Attention on, batch/ubatch 512/128, native LOW reasoning. Text only; no vision, draft or speculative decoding. Frozen profile revision `e243e77a59bc73c98e7bc84524c6a7098b80644b8c82ebe5278936e64f9cda67`.

## Core and performance

Coding 5/5, reasoning 6/6, practical context 8/8, structured output 2/2, native tools 3/3, instruction following 15/15, and reliability 19/20. The reliability failure remains a scored negative. Seven blinded AI-assisted judgments were imported after 11/11 calibration; this was not human adjudication. The acceptance binds the original Core manifest `9641e3967c1818147ccababe5c219d11a01e7bc1892ed848b27488ed4e4f9db5`.

| Workload | Prompt / generated tokens | Native prefill tok/s | Native decode tok/s | Client TTFT | Client elapsed |
|---|---:|---:|---:|---:|---:|
| Short | 32 / 15 | 288.923 | 104.241 | 0.128 s | 0.250 s |
| Substantial | 3,692 / 25 | 974.409 | 106.026 | 3.813 s | 4.025 s |

Medians of three repeats per workload. Counts include reasoning; TTFT is first generated delta, not first usable answer. These short decode windows do not establish sustained throughput. Memory in the accompanying structured evidence is sampled at boundaries, not a true peak. Configured capacity is not useful context across the full slot or evidence for the publisher's maximum.

## Advanced Coding

Three fixed sandbox-scored tasks passed under the unchanged profile and 12,288-token generation reserve. They stopped normally after 165–895 reasoning-inclusive output tokens; native decode was 104.0–112.7 tok/s and nonstreaming client elapsed was 1.88–9.47 s. Three passes do not establish general coding readiness. Advanced Reasoning, Tool Use, and Long Context remained eligible but not run. The acceptance binds the original Coding manifest `b6298d4588acdecc0ec4f730a78d4624eaa1b0561f73a6bf22c361f676bd75c8`.

## Publication scope

The tested conversion declares the [Mistral 5 Ecosystem Open-Weight License](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/blob/8b1fcd46eae2d962c3ccdab0d1dc929990ac2a07/LICENSE.md), attribution 2026 Mistral. This report publishes evaluation findings, not model weights, model documentation or an inference endpoint. No model access is granted. WELP timing is not a LocalMaxxing measurement. LocalMaxxing was not measured; no eligible exact conversion catalog identity was established.
