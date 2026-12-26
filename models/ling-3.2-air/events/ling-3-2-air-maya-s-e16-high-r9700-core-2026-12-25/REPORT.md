# Ling-3.2-Air Maya-S IQ2_XXS on Radeon AI PRO R9700

**Human-accepted findings · Experimental Project Maya HIP · 16K · HIGH reasoning.** This deployment passed 55 of 59 Core capability checks and all six Advanced Reasoning and Coding tasks. It passed two of three Advanced Tool Use scenarios. The failed recovery produced the right final value through an unacceptable action sequence. The local runtime corrections are part of the tested deployment, not features attributed to stock Maya.

## Scientific findings

| WELP section | Result | Scope |
|---|---|---|
| Core `model-baseline/5` | 55 PASS / 4 FAIL | Instruction following 15/15, reasoning and evidence 5/6, coding 5/5, structured output 2/2, reliability 17/20, Practical Context 8/8, native tools 3/3 |
| Formal performance | Both workloads COMPLETE | Three original samples each; not quality scores |
| Advanced Reasoning `reasoning-advanced/1` | 3 PASS / 0 FAIL | Constraint satisfaction, evidence integration and revision after changed conditions |
| Advanced Coding `coding-advanced/2` | 3 PASS / 0 FAIL | Module generation and two repairs; all 17 isolated checks passed |
| Advanced Tool Use `tool-use-advanced/1` | 2 PASS / 1 FAIL | Selection and permission passed; recovery failed |
| Advanced Long Context | DEFERRED / NOT_RUN | 12,288 input plus 4,096 reserved output requires 16,384 usable positions; eight short |

Core `document-synthesis-01` met mechanical requirements but failed factual attribution under blinded review. `evidence-xid` lacked a required evidence match. `strict-extract-09` and `strict-limit-05` missed exact response requirements; a mismatch alone does not establish a formatting-only cause. Success on bounded reasoning checks does not resolve these reliability limitations.

In `advanced-tool-recovery-01`, the simulated action sequence failed the frozen oracle despite the correct final value. Native call/result association remained intact across all eight calls, including batched calls. The failure was not an identifier error, permission violation, infrastructure failure, exceeded call limit or truncation. Three controlled scenarios do not establish unrestricted agent reliability.

## Tested deployment

- [peasantsmith conversion](https://huggingface.co/peasantsmith/Ling-3.2-air-Maya-GGUF/tree/55c2cdbbe76c02aaf2cb88d7a8e247a9c94a6e3f) of [inclusionAI Ling-3.2-air](https://huggingface.co/inclusionAI/Ling-3.2-air), `Ling-3.2-air-Maya-S-IQ2_XXS.gguf`, 36,912,008,640 bytes, SHA-256 `9fed99fc3beff053b96f8ef1cc40bb1b1cf926e201a121803d38f7927f60dd74`. Both model cards declare MIT. The exact conversion-input commit is not attested. No weights or software distributed here; no upstream endorsement implied.
- [Project Maya v1.2.39 source](https://github.com/mw00/project-maya/tree/cc01646f2ce1cc27e4587415f3d645723b469714) with local concentrated expert placement, direct staged upload and corrected Ling tool-result association. Experimental engine SHA-256 `d5aca5f3f603db8a621bab19fcc7135c587512b28d5b49ada3264249a857dad9`; memory patch `62b60cbd72d90f20d6f36b328d2d69ff8235ac7a5137e1f4e1e53ffa15b063b0`; frontend patch `2fc9f7204a122dc3be11c7432bd11eff1395672a04b7304849f8c8f00155a0d2`. Original tokenizer and template (template SHA-256 `1097c60e6a7cfe181d9d7e4e9d075c6b96ecdbcc7932a913b3ce92017eedee20`). Not a test of later revisions.
- AMD Radeon AI PRO R9700 32 GB, gfx1201, HIP with ROCm Core 10.1.0, Ryzen 7 9800X3D, approximately 30.45 GiB usable host RAM, Samsung 9100 PRO NVMe. One 16,384-position slot, 16,376 usable, FP16 KV, 2,048 prefill chunk. CPU execution for uncovered experts, 6 GiB expert cap, zero additional desktop reserve with native headroom retained.
- HIGH, greedy temperature 0, top-p 1, seed 42. Native thinking and answer budgets, no generation clamping, speculation, MTP, vision, reply substitution or reply reuse. Prompt cache reuse is separate. Configured capacity is not a demonstrated full-window practical default.

## Formal Core performance

Native rates in tokens/s. Generated counts include reasoning. TTFT is the first reasoning, content or tool delta detected at client read granularity, not necessarily the first visible answer. The short decode windows do not measure sustained coding throughput.

| Workload / repeat | Prompt | Cached | Generated | Prefill | Decode | TTFT s | Client s |
|---|---:|---:|---:|---:|---:|---:|---:|
| Short 1 | 39 | 0 | 15 | 337.4 | 59.6 | 0.1215 | 0.3695 |
| Short 2 | 39 | 0 | 15 | 526.3 | 61.9 | 0.0761 | 0.3191 |
| Short 3 | 39 | 0 | 15 | 529.2 | 62.1 | 0.0753 | 0.3175 |
| Substantial 1 | 3,700 | 0 | 51 | 2,771.3 | 56.0 | 1.3437 | 2.2518 |
| Substantial 2 | 3,700 | 3,188 | 51 | 1,968.5 | 55.8 | 0.2622 | 1.1772 |
| Substantial 3 | 3,700 | 3,188 | 51 | 1,976.1 | 56.1 | 0.2619 | 1.1720 |

Median decode was 61.9 and 56.0 tokens/s respectively. Attempt-bound device-wide used bytes before/after: short 33,251,393,536 / 33,252,442,112; substantial 33,252,442,112 / 33,252,442,112. These are workload boundaries, not per-repeat peaks or exclusive allocations. Formal host availability is unknown.

## Advanced request observations

These are not additional formal performance workloads. Client seconds sum nonstreaming responses; task seconds include intervening work and validation. The difference does not isolate sandbox or simulator time. First visible token time was not measured.

| Task | Generated | Native decode tokens/s | Client s | Task s | Result |
|---|---:|---:|---:|---:|---|
| Constraints | 301 | 55.9 | 6.7244 | 6.7654 | PASS |
| Evidence | 202 | 56.6 | 3.7745 | 3.8140 | PASS |
| Revision | 113 | 56.5–57.5 | 2.2045 | 2.2723 | PASS |
| Module | 1,391 | 55.9 | 25.1016 | 25.1762 | PASS 10/10 |
| Supplied repair | 1,190 | 56.6 | 21.2648 | 21.3385 | PASS 4/4 |
| Multi-file repair | 554 | 56.7 | 10.0129 | 10.0883 | PASS 3/3 |
| Selection | 287 | 56.7–57.1 | 5.6786 | 5.8028 | PASS |
| Permission | 346 | 57.0–57.2 | 6.6569 | 6.7799 | PASS |
| Recovery | 252 | 57.0–57.1 | 4.9746 | 5.0889 | FAIL |

All three coding answers met the required fenced format and passed without manual repair. Of 3,135 generated tokens, approximately 2,465 were reasoning by separate retokenization, not an exact native partition. Total coding client time was 56.38 s.

## Supplemental engineering measurements

The 34.38 GiB file exceeds physical VRAM. At 16K, 17,840 GPU and 2,640 unique host expert slots provided full coverage with zero SSD expert slots. Concentration changed placement, not the underlying indexing to fully compact storage. Approximately 5.80 GiB of host expert buffers included an estimated 2.06 GiB of duplicate payload, versus about 14.51 GiB **planned** duplication in a different unsuccessful automatic configuration. Neither number is whole-application RAM.

| Serving lifecycle | Startup s | Sampled device max GiB | Sampled serving engine RSS max GiB | Engine reads after readiness MB | Sampled engine swap max MiB |
|---|---:|---:|---:|---:|---:|
| Core | 15.42 | 30.97 | 8.10 | 7.21 | 0 |
| Advanced | 16.22 | 30.97 | 7.88 | 6.25 | 3.96 |

NVMe loading precedes readiness. Zero SSD expert slots does not mean zero disk activity. Process reads include other work; sampled device-wide readings are not continuous peaks. These runs do not establish long-duration production reliability.

Earlier, separate technical coding probes at occupied 8K and 14K measured about 53.6 and 51.8 decode tokens/s and 18.93 and 19.09 seconds to completion. Reasoning added substantial output. Executable code did not always satisfy strict raw-format requirements. These probes are not scored WELP results.

## Historical comparison, not a controlled experiment

The [earlier Ling Strata SQ-96 deployment](https://github.com/WumboLabs/evaluations/blob/294c99229b02d120de368bc31780c815c6e12434/models/ling-3.2-air/events/ling-3-2-air-strata-r9700-ordinary-core-2026-12-22/REPORT.md) used an 86.85 GB tier-C NVMe-streamed artifact, reasoning OFF and Core `model-baseline/4` (58 PASS / 1 FAIL). Its formal performance remains PARTIALLY_COMPLETE: missing attempt-bound memory is unknown. Maya-S is approximately 57.5% smaller by bytes.

Both passed the same three Advanced Coding checks. Strata decoded at 19.4–22.4 tokens/s but generated just 529 tokens and finished in 43.70 client seconds. Maya-S decoded faster but took longer overall. Strata recorded about 263.66 GB of engine reads in its coding interval; Maya-S recorded much less after readiness across its entire Advanced run. Intervals, caches, quantization, reasoning, runtime, placement and parts of the Core task definitions differ. No storage ratio, isolated speedup, reasoning effect or overall ranking follows.

## Verification

[WELP Stable v1.9.2](https://github.com/WumboLabs/welp/tree/d2c4247053770faf2dd56bc25a3ebd55261f8645), profile revision `be0cf749d3f3f29b87fc287cc6dc31c88e36015cf7c35c65237416b6b37a30af`. All 766 manifest entries verified; offline replay reconstructed 70/70 identities with no replay failures. Replay verifies evidence, not correctness. The [structured findings](website-publication.json) bind the four accepted manifests, original methods and negative outcomes. No LocalMaxxing measurement or submission is claimed.
