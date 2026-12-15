# Ministral 3 8B Instruct 2512: Model/Core

## Accepted findings

- Core: 37 PASS / 22 FAIL across 59 capabilities; whole-campaign replay 61/61.
- Performance coverage: PARTIALLY_COMPLETE. Six valid native timing observations, three each for perf-short and perf-substantial. Both workloads passed semantic sanity.
- Advanced Tool Use did not advance and was not run.

## Tested deployment

- mistralai/Ministral-3-8B-Instruct-2512-GGUF; revision 0102285ad796bd99af90f58de616092e5630e970; Ministral-3-8B-Instruct-2512-Q5_K_M.gguf; 6059268512 bytes; SHA-256 7a5454127ec772e2389f0e71a77fedb88b83d4366d8a69facd0cfd0898f04d35; Apache-2.0. Original publisher snapshot `d2ff65a33fc5f72d77a65a2bc366feefd44ca320`; exact conversion-input revision unattested.
- NVIDIA GeForce RTX 5070 / CUDA, llama.cpp b12556 (`50518b64c6f2191a116d2760042f106c4b3387d7`). One slot, 16,384 configured tokens; Standard, reasoning control not configurable; full 35/35 GPU layer residency.
- WELP Stable v1.7.2, `model-baseline/4`. Profile `ministral-3-8b-instruct-2512-rtx5070-cuda-batch13-not-configurable-2026-12-14`, revision `57528b71887c8adb5166a83a46cd0320ad37b1aabf6009094e699298d8c27ac3`; Core manifest `ef85d2c8779ab72ac187a0d2ee2fa41d0497c165cb638fafa51c9bce3e68919e`.

## Deployment-specific limitations

The frozen deployment profile did not configure a per-attempt memory observer. Neither workload has a per-attempt memory measurement; no memory value or complete performance coverage is inferred from campaign-wide telemetry or the separate LocalMaxxing benchmark. The calibrated blinded stateless reviewer is not human adjudication; backing provider and model are unknown.

The [structured export](website-publication.json) retains all six timing observations and all definitive negative results.
