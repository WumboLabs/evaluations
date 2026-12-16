# Thinking Machines Lab Inkling 2 Mini: Batch 14

**HUMAN_ACCEPTED.** Core: 57 PASS / 1 FAIL / 1 BUDGET_LIMITED. Both performance workloads complete. Advanced Long Context: ADVANCE / NOT_RUN.

## Tested deployment

Thinking Machines Lab [reviewed source `fcd43a4241eb71e9f56f5f4d4bb125438cc613d9`](https://huggingface.co/thinkingmachines/Inkling-2-Mini/tree/fcd43a4241eb71e9f56f5f4d4bb125438cc613d9); [ggml-org GGUF `0bdc580634ceac4c4d921f452777bf44228de9af`](https://huggingface.co/ggml-org/Inkling-2-Mini-GGUF/tree/0bdc580634ceac4c4d921f452777bf44228de9af), `Inkling-2-Mini-IQ4_NL.gguf`, 17,627,940,768 bytes. Apache-2.0 and [publisher Model AUP](https://thinkingmachines.ai/model-acceptable-use-policy/). Exact conversion-input revision not attested. Artifact SHA-256 `cbdf3fa9dc50a4124977980f37da4f1fa764b0cfe800d275cd43d26ce2a81af4`. AMD Radeon AI PRO R9700, llama.cpp Vulkan `b13006-0379ee26`. One 16,384-token slot; native ON/high; FA ON; fully resident looped deployment, 24 physical layers and 48 logical cache slots.

## Scientific outcomes and limitations

Native tools 3/3 in Core. The Advanced Long Context witness advanced; the prescribed retention workload exceeded the frozen slot by 1,497 tokens including reserve. This is a deployment geometry limit, not a model failure; the section was not executed, scored or accepted. This result does not establish an isolated quantization or backend effect relative to the earlier Q2 evaluation.

All eight bounded Practical Context probes passed. Advanced retention required 17,881 tokens including reserve and did not run in the frozen 16,384-token slot. Both Core performance workloads retained all three observations. Native decode and prefill, first generated delta and end-to-end time are distinct. Memory samples are device-wide bounds, not process peaks.

Original blinded adjudication used a calibrated stateless AI route; the backing provider and model were not exposed. This was not independent human adjudication.

## Evidence

The [accepted structured export](website-publication.json) retains all original outcomes and measurement facets. Frozen profile `95bddc33901f7bb8153b63f864b9e8e561a6d23cf8369f9173ac66d119605502`; independent replay verified 61/61 identities.

- `baseline` manifest `5b34ac602e83b141e55b3a6d1b8e91e50ce2b335aa10626868154a63ee52dd21`; implementation inventory `99ff00160714779385885a22894100559db5937280779ed1851f3a5766d1d992`.

## Separate LocalMaxxing benchmark

[Approved and verified separate benchmark](https://www.localmaxxing.com/en/models/ggml-org/Inkling-2-Mini-GGUF?run=cmxqkx8vp0035qg01nx86flzx): 54.073 decode tok/s, 687.368 prefill tok/s, 396.315 ms TTFT from the submitted observation. Not a WELP performance result.
