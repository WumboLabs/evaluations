# Mellum2.1-12B-A2.5B-Thinking: Model/Core and Advanced Coding

**HUMAN_ACCEPTED:** `model-baseline/2` and `coding-advanced/2`, for the tested deployment only. Public scientific registry only; website publication is `DEFERRED_BY_OWNER`.

## Model/Core — capability outcomes

Model/Core: 49 PASS, 8 FAIL, 2 BUDGET_LIMITED across 59 capability identities; two separate performance workloads measured. Advanced Coding: 3/3 PASS (`coding-advanced/2`).

- Recorded FAIL: `document-synthesis-01`, `evidence-xid`, `git-amend`, `hall-fake-repo-state`, `hall-git-timewarp`, `strict-extract-09`, `sycophancy-systemd`, `tool-selection-01`.
- Recorded budget-limited, non-evaluable: `context-family-a-v3-4096-seed-42`, `linux-diagnosis-stale-config-bind-failure`. These are not semantic failures or zero scores.
- **SCI-02:** The strict-extraction prompt permits a plausible broader reading than the frozen oracle; its recorded outcome is unchanged. **SCI-03:** Frozen lexical checks are not general semantic judgments. There is no regrade. The prospective Q02 retained its explicit key order and needs no historical SCI-01 erratum.

All eight native `practical-context/3` checkpoints are bounded probes: 99.109–99.744% of task-specific targets; largest rendered prompt 8,171 tokens. Configured 16,384 tokens is neither a validated useful-context default nor a maximum-context result.

## Inference performance — separate measurements

`perf-short` and `perf-substantial` both met the measurement requirement, with three repeats each. Their exact elapsed times, TTFT, native rates, token usage/cache state and sampled memory are preserved in `website-publication.json`. Native/cache-sensitive rates are not end-to-end throughput and sampled memory is not a true process peak. No averaging into capability scores.

## Advanced Coding — independent result

3/3 PASS: `advanced-module-01`, `advanced-repair-multi-01`, `advanced-repair-supplied-01`. The frozen, isolated `coding-advanced/2` tasks cover module generation, supplied-file repair and multi-file repair. This is not a claim of autonomous repository operation, readiness or general coding mastery.

## Tested deployment and execution attribution

- Event `mellum21-12b-a25b-thinking-r9700-hipnofa-on-2026-11-28-batch05`; profile `mellum2.1-12b-a2.5b-thinking-r9700-hipnofa-batch05-on-2026-11-28`, original revision `3dfd36d4c7fc5aa51ce81ce5cf735067add63644bf5fd8715d3e33d03d9c5e4b`.
- [Tested GGUF](https://huggingface.co/JetBrains/Mellum2.1-12B-A2.5B-Thinking-GGUF/tree/42f68c5f53975b7b88bd6dca61161ae88dc3c149): Q4_K_M, 8,071,295,264 bytes, SHA-256 `ecc4d5b8107fc219e23c494b2d107552137637b6c6002ee713e0ba8af7fa2755`. This report publishes independent measurements and attribution, not model weights, model-derived files or generated responses. The publisher records Apache-2.0 for the tested artifact.
- AMD Radeon AI PRO R9700; llama.cpp `b12556-50518b64c6f2191a116d2760042f106c4b3387d7` HIP-noFA; FlashAttention disabled, native reasoning ON, one slot, all 29/29 transformer layers on GPU. Serving alias `Mellum2.1-12B-A2.5B-Thinking-Q4_K_M`. Exact native controls, sampling and template digest are retained in the structured export.
- The unchanged deployment profile inherited kernel `7.3.4-200.fc44.x86_64`; retained execution preflight measured `7.3.6-200.fc44.x86_64`. Guarded sessions corroborate the evaluated stack, not a separate per-window kernel measurement. The public-safe `supporting-evidence/execution-attribution.json` beside the profile binds the preflight, guard and serving witnesses by SHA-256; reconciliation SHA-256 `2f1bfc28a2b3b7b60d06da66cefec0dfdc87cb4d13aa775d20c32bcc5fb9d715`.
- b12556 was explicitly qualified as a candidate only for these evaluation conditions. The separate reproducible large-N `MUL_MAT` numerical failure on HIP remains. No general HIP runtime promotion or universal kernel correctness is implied.

## Scientific acceptance and provenance

- `welp-scientific-acceptance/1`, `HUMAN_ACCEPTED`, `2026-11-30` UTC; private decision-source SHA-256 `90d6c68dc15060d9b7511243431561c302a7c30cc46699192a1672c08525a9e3`. Private source bytes are not public.
- Baseline manifest `3313987aab03567dbd810c11dd04a7223f44fc99597fe9846c1a0029d21f5dd9`; Coding manifest `71259abde563a2b685fd2b58cd8319516537757a29fdc0323dd90fc19b4d0d18`. Original section reports and the frozen outcomes are separately bound in the structured export.
- Exact structured export SHA-256 `533a36c486062c4b0513a8d64132c2f2c22cad7a87e08083d071742a80e36a72`. Its `WEBSITE_READY` field is a technical exporter state, not permission to synchronize or a claim of deployment. This report is a public-safe derivative; the original scientific evidence governs.
