# GPT-OSS-20B: Model/Core and Advanced Tool Use

## Accepted findings

- Model/Core: 49 PASS / 10 FAIL across 59 capability cases; both performance workloads completed.
- Advanced Tool Use: 3/3 PASS.
- Whole-campaign replay: 64/64. Scope: this tested deployment only.

## Tested deployment

- ggml-org/gpt-oss-20b-GGUF, gpt-oss-20b-MXFP4.gguf, 12109566624 bytes; revision `ef9b12f2ff56c69cf32153a02784e7a3c88bf524`, SHA-256 `27cd6c432c7672cb812a92f611cf3ba7bbc35928262bb1e1253ff4ee6ae35901`; Apache-2.0.
- AMD Radeon AI PRO R9700 / Vulkan, llama.cpp Vulkan b12556 (`50518b64c6f2191a116d2760042f106c4b3387d7`). One slot, 16,384 configured tokens; reasoning ON/medium, FlashAttention ON, compact SWA, full GPU layer residency.
- Profile `gpt-oss-20b-r9700-vulkan-batch13-on-2026-12-14`; revision `b5e9e30fd2319ab415d448b21457ef592efcc83ae46ad1ca9f794133e0a27047`. WELP Stable v1.7.2.
- advanced-tool-use: `tool-use-advanced/1`; manifest `8d2ed1fc011861e65087e4fcc9214574e74fc10f3888908377572534c17d4971`.
- baseline: `model-baseline/4`; manifest `3af3dc5e078d6c3056774aa71ff9b8c5baf4d4f98401c002b8a70e95458bb73d`.

## Deployment-specific limitations

The ordinary Model/Core and Tool Use results do not establish Agentic readiness. Tool Use applies to the tested Harmony configuration. Prior technical setup stops are not scored results. The verified stateless reviewer was calibrated and blinded; its backing provider and model are unknown. This was not human adjudication.

All valid failures are preserved in the [structured export](website-publication.json). LocalMaxxing is a separate benchmark, not WELP evidence.
