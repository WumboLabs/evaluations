# Muse Glimmer 1.5-30B: R9700 Vulkan Core and Advanced Coding

**HUMAN_ACCEPTED.** Ordinary WELP Core (`model-baseline/4`): **53 PASS / 3 FAIL / 3 BUDGET_LIMITED** across 59 capability identities. Both performance workloads completed. Advanced Coding (`coding-advanced/2`): **3 PASS / 0 FAIL**. Independent replay verified all **64/64** planned identities, including both performance workloads. Independent blinded AI-assisted review is not human adjudication; human acceptance is a separate decision.

## Tested deployment

Meta Superintelligence Labs' [official Apache-2.0 INT4 Q4_K GGUF](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF/tree/916bf4e6737f6e99751310a7d4c569f21da516aa), `Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf`, 15,686,273,440 bytes, SHA-256 `ded20b3bb3e98b9872a53e6e4c59b4b2e4c77d793c9559ac5c534d415addeb91`. [Publisher usage policy](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF/blob/916bf4e6737f6e99751310a7d4c569f21da516aa/USAGE_POLICY.md); exact conversion-input commit was not attested. AMD Radeon AI PRO R9700, llama.cpp Vulkan `b4db4ebf88c515e9d525c4065748741e0912e829`, one 16,384-token slot, FP16 KV, Flash Attention on, native HIGH reasoning, no vision or drafter. All transformer layers were resident on the GPU; the runtime separately reported a 721.42 MiB CPU-mapped model buffer. Operational WELP Stable v1.7.3, `fb30da59427acf47d023d07b881ab52cf7edd5bb`.

## Outcomes and limitations

Core Coding **5/5**, native tool use **3/3**, structured output **2/2**, reasoning **5/6**. The eight practical-context checks yielded **5 PASS / 3 BUDGET_LIMITED**; the budget-limited cases earned no capability credit and are not failures. The 16,384-token setting is configured capacity, not a verified useful context default or maximum. All three Advanced Coding fixtures passed under the unchanged profile and budgets. These bounded observations do not establish general coding readiness.

| Core workload (median of 3 repeats) | Prompt / generated tokens | Native prefill (tok/s) | Native decode (tok/s) | First generated delta (s) | Client elapsed (s) |
| --- | --- | --- | --- | --- | --- |
| Short | 169 / 91 | 575.576 | 38.071 | 0.381 | 2.664 |
| Substantial | 3,769 / 234 | 1,073.144 | 37.688 | 3.608 | 9.710 |

First generated delta can include reasoning; it is not time to a usable answer or validated code. Memory observations are device-wide workload boundary samples, not in-request peaks or model-process allocations. The separate LocalMaxxing speed measurement is not part of this WELP record.

## Evidence

[Accepted structured export](website-publication.json). Frozen profile `c6861fbed59bfa4d3b2405778941917759545699c6a1f8bc392310eddf3c9558`; Core manifest `374e914841b09c33a33824ee984aa9fa17849c584886ff6db2f488bd063285c2`; Advanced Coding manifest `71ae515143b159571b0b2b7daf95b9768f18e8997110ce8d3809572790e940c5`.
