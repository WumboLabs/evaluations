### Seven previously blocked local models evaluated through WELP Text Core

A tool-history incompatibility can block ordinary Core without telling us whether a model can repair code or follow a long document. These seven new text-only profiles used the same 58 capability definitions under `model-baseline-text/2`. Ordinary native-tool admission was not relaxed. The two text proxies do not establish tool use; native Advanced Tool Use and Agentic are not applicable.

**Seven deployments, 20 finalized sections, 406 baseline capability identities, 14 performance workloads and 459 independently replayed identities.** This is a comparison of accepted runs, not another evaluation or a composite rating.

| Deployment | Text Core | Advanced Coding | Advanced Reasoning | Advanced Long Context |
| --- | --- | --- | --- | --- |
| [Atlantic 27B 1.0](https://wumbolabs.dev/evaluations/atlantic-27b-1-0/#atlantic-27b-1-0-q4km-r9700-vulkan-b13735-text2-2026-12-29-r2) | 55/58 | 3/3 | 3/3 | 2/3 |
| [Loyal 6GB 27B](https://wumbolabs.dev/evaluations/loyal-6gb-ptq1-0/#loyal-6gb-ptq1-0-rtx5070-cuda-prism751851b-text2-2026-12-30) | 50/58 | 3/3 | Not eligible | 3/3 |
| [Affine-I-9B](https://wumbolabs.dev/evaluations/affine-i-9b/#affine-i-9b-rtx5070-cuda-b13810-text2-2026-12-29) | 49/58 | 2/3 | 3/3 | Not eligible |
| [Atlantic Lite 4B 1.0](https://wumbolabs.dev/evaluations/atlantic-lite-4b/#atlantic-lite-4b-rtx2060super-cuda-b13735-text2-2026-12-30) | 48/58 | 2/3 | 2/3 | 1/3 |
| [SmolSwarm-9B](https://wumbolabs.dev/evaluations/smolswarm-9b/#smolswarm-9b-rtx5070-cuda-b13810-text2-2026-12-29) | 46/58 | 2/3 | Not eligible | Not eligible |
| [Hermes 4 14B](https://wumbolabs.dev/evaluations/hermes-4-14b/#hermes-4-14b-q4km-r9700-vulkan-b13735-text2-2026-12-29) | 39/58 | 3/3 | Not eligible | Not eligible |
| [Mistral Small 3.2 24B Instruct 2506](https://wumbolabs.dev/evaluations/mistral-small-3-2-24b-instruct-2506/#mistral-small-3-2-24b-instruct-2506-q4km-r9700-vulkan-b13735-text2-2026-12-30) | 39/58 | 2/3 | Not eligible | Not eligible |

Not eligible means no run, not a failed section. Atlantic Lite recorded 48 passes, nine failures and one valid budget-limited non-answer. Advanced results use Coding /2, Reasoning /1 and Long Context /1. Each workload completed; replay counts identities, not generations.

#### What changes a deployment choice?

- **Atlantic 27B** passed every baseline reasoning and Practical Context check. It missed advanced retention and its three Advanced Coding responses took 72.82 seconds in total. **Loyal** passed all three advanced context checks and completed the coding set in 8.51 seconds, but struggled with factual reliability and reasoning. This is not a controlled compression comparison.
- **Affine** passed all advanced reasoning checks but failed the coding module. **SmolSwarm** responded quickly but failed multi-file repair and passed only 2/6 baseline reasoning checks. **Atlantic Lite** offers more baseline reasoning coverage on a small GPU, at the risk of spending the entire allowance without an answer.
- **Hermes** passed all advanced coding tasks but only one of eight Practical Context checks. **Mistral Small** passed six context checks but neither structured-output task. Their identical baseline totals hide ten wins unique to each.

#### Conditions that limit comparison

Recovery A used WELP v1.10.0 `4a776a1fa9d60844a40da78dc31735af617b9dda`: Q4_K_M throughout. Affine ON and SmolSwarm OFF ran on RTX 5070 CUDA b13810. Atlantic 27B ON and Hermes OFF used R9700 Vulkan b13735. Recovery B used v1.11.1 `ce7023942c2455751e07a302fead63dca6471490`: Loyal PTQ1_0 OFF on RTX 5070 Prism explicit-post CUDA, Atlantic Lite Q4_K_M ON on RTX 2060 SUPER SM75 CUDA b13735, and Mistral Small Q4_K_M with no configurable reasoning on R9700 Vulkan b13735. Both batches used independent blinded GPT-6.3 Astra review with separate 15-case calibration and preserved original judgments.

The 16,384-position slots do not demonstrate 16K useful context. Baseline context inputs spanned 3,052–8,170 rendered tokens across profiles. Different templates, models, quantizations, reasoning controls and hardware rule out a causal ranking. Client totals exclude validation. See the exact deployments above, [Recovery A](https://wumbolabs.dev/evaluations/atlantic-27b-1-0/#text-core-recovery-a-comparison-2026-12-29) and [Recovery B](https://wumbolabs.dev/evaluations/loyal-6gb-ptq1-0/#text-core-recovery-b-comparison-2026-12-30) for measured conditions.
