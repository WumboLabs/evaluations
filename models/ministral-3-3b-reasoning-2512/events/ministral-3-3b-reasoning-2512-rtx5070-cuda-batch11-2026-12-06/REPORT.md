# Mistral Ministral 3 3B Reasoning 2512 — WELP evaluation

## Model/Core — capability outcomes

**`COMPLETE_WITH_DOCUMENTED_LIMITATIONS`.** All **59 applicable** capability identities are accounted for: **40 PASS, 12 FAIL, six BUDGET_LIMITED, and one indeterminate (`UNSCORABLE_ANSWER`)**. There were **52 definitively scored** identities (40 PASS and 12 FAIL), not 52 applicable identities. `multi-turn-correction-01` was attempted and `VALID`; task completion was `INCOMPLETE`, correctness `NOT_SCOREABLE`, limits `NONE`, and the outcome `NOT_EVALUABLE / UNSCORABLE_ANSWER`. It earns no capability credit and is not a failure or operational interruption.

Coding: 3/5. Structured output: 1/2. Scored tools: one PASS and two BUDGET_LIMITED. Native tool-result correlation qualified even though the template did not print a call identifier; that does not establish scored tool reliability. Both scientific performance workloads completed.

## Practical Context — measured prompt geometry

Six of eight tasks passed. Rendered prompts ranged from 3,055 to 8,159 tokens with a 4,096-token output reserve. Largest passing prompt: 8,136 rendered tokens. Largest attempted prompt: 8,159 rendered tokens. Both multi-document cases failed. The configured 16,384-token context is not a demonstrated maximum useful context.

## Advanced Reasoning — independent result

Sealed status: **`COMPLETED`**. All three identities executed. Constraint satisfaction: **PASS** (239 rendered prompt tokens, 1,832 emitted). Evidence: **`NOT_EVALUABLE / BUDGET_LIMITED`** (326 rendered, 4,096 emitted). Revision: **`NOT_EVALUABLE / UNSCORABLE_ANSWER`** (follow-up: 809 rendered, 449 emitted). Only one identity received a definitive capability result. Long Context was ineligible. Tool Use and Coding were eligible but deferred.

## Deployment-specific limitations

[Official BF16 text GGUF](https://huggingface.co/mistralai/Ministral-3-3B-Reasoning-2512-GGUF/blob/b432f0a2c144af8a1937b06e2ea7f75ebb4d0b31/Ministral-3-3B-Reasoning-2512-BF16.gguf), 6,866,743,968 bytes, SHA-256 `3fc883e16590a144c344ede199579f2d61877c36e44fdbe3bdc0069d6c61021a`, Apache-2.0. NVIDIA GeForce RTX 5070, native llama.cpp CUDA `b12556` (`50518b64c6f2191a116d2760042f106c4b3387d7`), one slot, f16 KV, Flash Attention off and no speculation. Native default reasoning was `NOT_CONFIGURABLE`; no alternate checkpoint or projector was used.

The artifact's official embedded template was 6,206 bytes, SHA-256 `39f03c383413f531fd302c06c7e982ad98c83f0657a8339ae25478ccb81fdcda`. The runtime served 6,205 bytes, SHA-256 `31b50c917746ef1c2611c2fef122d3ebee690aca5748ab37832734f9ad375da1`, after removing only the terminal newline. The newer divergent publisher template was not substituted.

Measured memory allocations: 6,540.62 MiB CUDA weights, 768 MiB CPU-mapped, 1,664 MiB global f16 KV and 275 MiB CUDA compute. Sampled scientific Core device peak: 8,786 MiB, not an unsampled peak or complete host/device requirement. Mapped bytes are not resident RAM. Profile revision: `848554a6f678e9accb76d47e0dca8a566ad5c21c3e66e9c10d98a7fa5b06f61f`.

## Operational reliability and scientific performance

**71/71 generation exchanges** completed without operational interruption or a zero-response deadline. Exchanges include multi-call work and performance repeats; they are not capability identities. Latency and throughput medians below summarize completed exchanges. Non-streaming first HTTP body byte is not streaming TTFT. Time to first semantically usable answer or actual valid tool invocation was unavailable.

| Section | Completed / attempted | Native decode / prefill tok/s | Non-streaming first body / end-to-end ms (n) | Streaming TTFT / end-to-end ms (n) |
|---|---:|---:|---:|---:|
| Core | 67/67 | 78.705 / 2,181.559 | 3,789.159 / 3,789.175 (61) | 653.741 / 3,043.738 (6) |
| Advanced Reasoning | 4/4 | 78.952 / 2,028.276 | 15,424.608 / 15,424.627 (4) | Unavailable (0) |

| Scientific performance workload | Completed | Rendered / emitted tokens | Native decode / prefill tok/s | Streaming TTFT / end-to-end ms |
|---|---:|---:|---:|---:|
| Short | 3/3 | 145 / 197 | 79.051 / 3,213.866 | 64.194 / 2,532.320 |
| Substantial | 3/3 | 3,985 / 176 | 75.333 / 3,299.620 | 1,242.978 / 3,554.513 |

The separate [approved and verified LocalMaxxing benchmark](https://www.localmaxxing.com/en/models/mistralai/Ministral-3-3B-Reasoning-2512-GGUF?run=cmxcibrva00peqm017d8i2tna) used greedy, cache-disabled requests and is not a WELP workload. Its [immutable benchmark report](https://github.com/WumboLabs/evaluations/blob/cd1e41a92b75aef4a664f98cb5397bf90f63826e/models/ministral-3-3b-reasoning-2512/events/ministral-3-3b-reasoning-2512-localmaxxing-2026-12-06/REPORT.md) predates this scientific publication; its original publication-status sentence is historical. The separate benchmark claim and measurements are unchanged.

## Review and immutable provenance

Scientific execution used [WELP v1.3.1](https://github.com/WumboLabs/welp/releases/tag/v1.3.1); scientific methodology and original evidence are unchanged. The separately released [WELP v1.4.0 exporter](https://github.com/WumboLabs/welp/releases/tag/v1.4.0) applied the documented-limitations publication policy to the original owner acceptance. Eight blinded judgments were imported following 11/11 reviewer calibration. Independent scientific review was `PASS_WITH_LIMITATIONS` on supplied projections only, not independent raw-file inspection or independent canonical replay. The operator separately replayed 61 Core and three Advanced identities, zero terminal technical NOT_RUN dispositions.

Original Core manifest SHA-256 `4cf3b4168ed8f6b367d6de7526a4117c774d5f8bcb7ca79c386f8aef1223671a`. Original Advanced Reasoning manifest SHA-256 `d7eaca49d74db222be2467a2eb8a17a2f6a61a4e121ea4055cb6b95959d6131b`. The companion structured export retains both manifest bindings and the scoped scientific acceptance receipt. No serving recommendation is inferred.
