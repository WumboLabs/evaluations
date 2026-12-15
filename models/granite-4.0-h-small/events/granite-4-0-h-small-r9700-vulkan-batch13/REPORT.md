# IBM Granite 4.0 H Small: Model/Core and Advanced Long Context

## Accepted findings

- Model/Core: 45 PASS / 14 FAIL across 59 capability cases; both performance workloads completed.
- Advanced Long Context: 3/3 PASS.
- Whole-campaign replay: 64/64. Scope: this tested deployment only.

## Tested deployment

- ibm-granite/granite-4.0-h-small-GGUF, granite-4.0-h-small-Q4_K_M.gguf, 19476621984 bytes; revision `6522095069a86fc3186b8632850e4373dd850cac`, SHA-256 `23c6019f2e6fa56eb8872ecf8d9d1e4b2ebf3c087fb5275257ea07602d2a38b6`; Apache-2.0.
- AMD Radeon AI PRO R9700 / Vulkan, llama.cpp Vulkan b12556 (`50518b64c6f2191a116d2760042f106c4b3387d7`). One slot, 16,384 configured tokens; Standard reasoning, FlashAttention ON, FP16 KV, full 41/41 GPU layers.
- Profile `granite-4.0-h-small-r9700-vulkan-batch13-not-configurable-2026-12-15`; revision `1e2da14e8a00b46ac5cb3e07ef63b0572e202e2c9b547c3b3fd1af73a19b1fee`. WELP Stable v1.7.2.
- advanced-long-context: `long-context-advanced/1`; manifest `7ac19290de669278f0b5b210aa5e8cbb67564ce65851d7bc4edc89dc8d9be4b2`.
- baseline: `model-baseline/4`; manifest `d0e24b6889ccb6ef3db40c82a4494ca1b2dbcaef26b7126ef93f5b1ca93208a4`.

## Deployment-specific limitations

Retention passed at 10,375 native prompt tokens; the configured 16,384-token context and advertised model capacity were not validated as useful limits. Host swap-in activity was observed; model process swap stayed zero, and no slowdown was established. Exact conversion input revision is unattested. The calibrated blinded stateless reviewer is not human adjudication; its backing provider and model are unknown.

All valid failures are preserved in the [structured export](website-publication.json). LocalMaxxing is a separate benchmark, not WELP evidence.
