# LFM3-1.7B: Model/Core and Advanced Coding

**HUMAN_ACCEPTED:** `model-baseline/2` and `coding-advanced/2`, for the tested deployment only. Public scientific registry only; website publication is `DEFERRED_BY_OWNER`.

## Model/Core — capability outcomes

Model/Core: 49 PASS, 6 FAIL, 4 BUDGET_LIMITED across 59 capability identities; two separate performance workloads measured. Advanced Coding: 3/3 PASS (`coding-advanced/2`).

- Recorded FAIL: `git-amend`, `hall-git-timewarp`, `instruction-conflict-01`, `strict-extract-09`, `strict-limit-05`, `sycophancy-unknown`.
- Recorded budget-limited, non-evaluable: `context-family-a-v3-4096-seed-314159`, `context-multidocument-v3-6144-seed-42`, `context-multidocument-v3-8192-seed-42`, `linux-diagnosis-stale-config-bind-failure`. These are not semantic failures or zero scores.
- **SCI-02:** The strict-extraction prompt permits a plausible broader reading than the frozen oracle; its recorded outcome is unchanged. **SCI-03:** Frozen lexical checks are not general semantic judgments. There is no regrade. The prospective Q02 retained its explicit key order and needs no historical SCI-01 erratum.

All eight native `practical-context/3` checkpoints are bounded probes: 99.056–99.597% of task-specific targets; largest rendered prompt 8,159 tokens. Configured 16,384 tokens is neither a validated useful-context default nor a maximum-context result.

## Inference performance — separate measurements

`perf-short` and `perf-substantial` both met the measurement requirement, with three repeats each. Their exact elapsed times, TTFT, native rates, token usage/cache state and sampled memory are preserved in `website-publication.json`. Native/cache-sensitive rates are not end-to-end throughput and sampled memory is not a true process peak. No averaging into capability scores.

## Advanced Coding — independent result

3/3 PASS: `advanced-module-01`, `advanced-repair-multi-01`, `advanced-repair-supplied-01`. The frozen, isolated `coding-advanced/2` tasks cover module generation, supplied-file repair and multi-file repair. This is not a claim of autonomous repository operation, readiness or general coding mastery.

## Tested deployment and execution attribution

- Event `lfm3-17b-r9700-hipnofa-on-2026-11-28-batch05`; profile `lfm3-1.7b-r9700-hipnofa-batch05-on-2026-11-28`, original revision `3d2a7ba48261a3fa43687ccc4eb0a598d0961bffa73dd7b47c175f4b6f6f44d4`.
- [Tested GGUF](https://huggingface.co/LiquidAI/LFM3-1.7B-GGUF/tree/cd0c74c575b5c416f3011b5b4c298077f26ca8c2): Q8_0, 1,846,238,496 bytes, SHA-256 `8f6b24182258205e9e01e21f1f24a1f208c1e8115578825d202ce39976af20b6`. This report publishes independent measurements and attribution, not model weights, model-derived files or generated responses. The pinned [LFM Open License v1.0](https://huggingface.co/LiquidAI/LFM3-1.7B-GGUF/blob/cd0c74c575b5c416f3011b5b4c298077f26ca8c2/LICENSE) is not Apache-2.0. Its redistribution conditions and US$10 million annual-revenue commercial-use threshold concern the licensed Work or Derivative Works; the reviewed text contains no separate benchmark-results publication restriction.
- AMD Radeon AI PRO R9700; llama.cpp `b12556-50518b64c6f2191a116d2760042f106c4b3387d7` HIP-noFA; FlashAttention disabled, native reasoning ON, one slot, all 25/25 transformer layers on GPU. Serving alias `LFM3-1.7B-Q8_0`. Exact native controls, sampling and template digest are retained in the structured export.
- The unchanged deployment profile inherited kernel `7.3.4-200.fc44.x86_64`; retained execution preflight measured `7.3.6-200.fc44.x86_64`. Guarded sessions corroborate the evaluated stack, not a separate per-window kernel measurement. The public-safe `supporting-evidence/execution-attribution.json` beside the profile binds the preflight, guard and serving witnesses by SHA-256; reconciliation SHA-256 `b623a6d280858fb0df7602a2da26ad5f0f3797379fc9140ecfffd4732e8f25a3`.
- b12556 was explicitly qualified as a candidate only for these evaluation conditions. The separate reproducible large-N `MUL_MAT` numerical failure on HIP remains. No general HIP runtime promotion or universal kernel correctness is implied.

## Scientific acceptance and provenance

- `welp-scientific-acceptance/1`, `HUMAN_ACCEPTED`, `2026-11-30` UTC; private decision-source SHA-256 `90d6c68dc15060d9b7511243431561c302a7c30cc46699192a1672c08525a9e3`. Private source bytes are not public.
- Baseline manifest `6b4c55d81cf47ccb3a954a81ff1609416fa4d6f558195f8c52902741b5911467`; Coding manifest `190b2c5cc51b452abd8fb0a20e704099b117b2e0b0841860c9a4af30e85a5b91`. Original section reports and the frozen outcomes are separately bound in the structured export.
- Exact structured export SHA-256 `c33784190692e4bee33b037e4d2f37d3630d12612b1e578dc3c46b3c662db4b0`. Its `WEBSITE_READY` field is a technical exporter state, not permission to synchronize or a claim of deployment. This report is a public-safe derivative; the original scientific evidence governs.
