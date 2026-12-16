# Qwen3-8B: Batch 14

**HUMAN_ACCEPTED.** Core: 41 PASS / 18 FAIL. Advanced Tool Use: 2 PASS / 1 FAIL. Both performance workloads complete.

## Tested deployment

Qwen source [b968826d…](https://huggingface.co/Qwen/Qwen3-8B/tree/b968826d9c46dd6066d109eabc6255188de91218); [official Qwen GGUF `7c41481f57cb95916b40956ab2f0b139b296d974`](https://huggingface.co/Qwen/Qwen3-8B-GGUF/tree/7c41481f57cb95916b40956ab2f0b139b296d974), Apache-2.0; `Qwen3-8B-Q5_K_M.gguf`, 5,851,112,224 bytes. Exact conversion-input revision not attested. Artifact SHA-256 `068bae163faa96ad48032daf4e071a6a28fe67d8dcc95367609c2ff165e52738`. NVIDIA GeForce RTX 5070, llama.cpp CUDA `b12556-50518b64c`. One 16,384-token slot; thinking OFF; FA OFF; full GPU residency (37/37 layers).

## Scientific outcomes and limitations

Core native tools 3/3 and Coding 5/5. In Advanced Tool Use `tool-use-advanced/1`, selection and recovery passed. Permission failed because the model skipped the prescribed status/log calls and gave an ungrounded answer; no unauthorized call was observed. Eight live exchanges passed the native-fit guard and matched server prompt-token counts. The preserved pre-send interruption forwarded no generation and was not scored. Core used v1.7.2 and Advanced v1.7.3. Eight blinded cases were reviewed by a calibrated stateless AI route configured as OMP `completion:@advisor`, selector `xai-oauth/grok-4.7:medium`; independent serving telemetry was unavailable. This was not human adjudication; both rejected review responses were unused.

Practical Context 0/8 on the tested suite. The configured 16,384-token capacity is not a demonstrated useful-context maximum. Both Core performance workloads retained all three observations. Native decode and prefill, first generated delta and end-to-end time are distinct. Memory samples are device-wide bounds, not process peaks.



## Evidence

The [accepted structured export](website-publication.json) retains all original outcomes and measurement facets. Frozen profile `463ccde59bc371215f9f66304da8763c21db40f07c670ea55fb8c1067ff9372f`; independent replay verified 64/64 identities.

- `advanced-tool-use` manifest `a2bbd46125761ec746e490103124bf912a9539cbf1a97d1ee1638e622fe599fd`; implementation inventory `e6bf1f1bc96856c1c27cbc12c9b7184bd9203aefc62ff05a10c67786bf8e4073`.
- `baseline` manifest `f9715264125bb9338d8213f2275bb4606d4d973530df7a12c67642c4eba467a0`; implementation inventory `99ff00160714779385885a22894100559db5937280779ed1851f3a5766d1d992`.

## Separate LocalMaxxing benchmark

[Approved and verified separate benchmark](https://www.localmaxxing.com/en/models/Qwen/Qwen3-8B-GGUF?run=cmxqkx8vl0032qg01brsmo8xl): 94.073 decode tok/s, 3,941.522 prefill tok/s, 58.671 ms TTFT from the submitted observation. Not a WELP performance result.
