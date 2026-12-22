# Experiment 002 — Evidence-gated local inference optimization

**22 December 2026 | Accepted operating configuration | Single-node case study**

FletchAI is a private development and concept testbed for EXIOM, not the methodology itself. This case examines optimization of an existing system rather than a comparison of independent implementation methodologies. The question was not how large a model or context could run in isolation, but whether a useful local language model could coexist with a virtual machine and existing automation services on the hardware already available.

## 1. Outcome and constraints

The owner wanted one VM, a responsive local LLM, and existing automation services available together without buying hardware or making ordinary workloads suffer for hypothetical future use. The testbed used a 32 GB workstation with an integrated GPU, a Linux host, a Vulkan inference backend, Ollama 0.33.3, and a Qwen3.5 9B abliterated conversational model. A Linux VM with 8 GiB configured RAM was running during the controlled test. The automation service was running; a concurrent active automation workload was not benchmarked.

The initial long-context configuration was 192K. Rather than assume that more context was always better, the owner selected 64K as the ordinary operating window, retained manually selectable larger profiles, and asked whether attention-cache quantization could recover additional memory without materially degrading useful behavior. The existing model weights and hardware were retained.

## 2. Decision gates and controlled method

- Reuse the existing inference engine, qualification harness and admission policy. No new scheduler, framework, hardware, or inference engine was needed.
- Keep model selection, context length, cache precision and residency as separate decisions. The 64K server default applies to requests without a context override; explicit request/model settings and intentional specialist windows remain possible.
- Qualify 8-bit KV cache (Q8_0) at 65,536 tokens against the original 16-bit cache (F16), with pre-established acceptance criteria.
- Use an A–B–A sequence: F16 baseline, temporary Q8_0 trial, then restored F16. Hold model, window, batch size (512), temperature (0), single parallel slot and Vulkan backend constant. Observe allocation, latency, memory, GPU events and functionality. Restore F16 before deciding on production activation.
- Require at least 0.75 GiB active-memory savings, median short-test prefill and generation within 5% of baseline, correct retrieval, JSON output, tool call and conversation continuity, no observed GPU event, and restored baseline prefill within 5%.
- Require a separate owner approval for persistent activation; validate actual deployment and smoke-test the two active specialist model families.

## 3. Observed results

| Metric | F16 | Q8_0 | Difference |
|---|---:|---:|---:|
| Attention KV cache at 64K | 2048 MiB | 1088 MiB | −960 MiB (−46.9%) |
| Active memory (GTT + VRAM) | 8.74 GiB | 7.80 GiB | −0.94 GiB |
| Median prefill rate (3 repeats) | 319.7 tok/s | 313.9 tok/s | −1.8% |
| Median generation rate (3 repeats) | 13.45 tok/s | 13.42 tok/s | −0.2% |
| Cold-load probe | 3.23 s | 3.58 s | +0.35 s |
| Long-prompt prefill rate | 216.5 tok/s | 223.2 tok/s | +3.1% |
| Long-prompt generation rate | 10.23 tok/s | 11.18 tok/s | +9.3% |
| Long-prompt retrieval | 3/3 | 3/3 | No observed loss on fixture |
| Minimum available host memory during long run | 11.06 GiB | 12.06 GiB | +1.00 GiB |
| Peak GTT usage during long run | 6.88 GiB | 5.88 GiB | −1.00 GiB |

The long-prompt fixture used 57,984 evaluated input tokens and 36 output tokens in each phase. Structured JSON, a native tool call and three-turn conversation continuity passed in both configurations. Flash Attention and Vulkan offload were confirmed. No GPU events were reported by the qualification watcher. The restored F16 allocation returned to 2048 MiB, with median prefill within 0.1% of the first baseline.

Short-test rates (tok/s) for recalculation:

- F16 prefill: 319.7, 319.7, 320.1; generation: 13.45, 13.45, 13.44.
- Q8_0 prefill: 313.2, 314.0, 313.9; generation: 13.42, 13.44, 13.41.
- Restored F16 prefill: 318.9, 320.1, 320.0; generation: 13.44, 13.44, 13.45.

**Qualification decision: GO.** The measured memory benefit exceeded the gate and all specified correctness and throughput checks passed. The small differences in throughput are observed results, not evidence of a general speedup or statistical equivalence. The Q8 change applies to the attention cache, not the model weights.

## 4. Production acceptance

The owner separately approved Q8_0 deployment at the 64K default. Production verification confirmed the default model's 1088 MiB Q8_0 allocation, full GPU offload, resident model readiness and the running VM. At one post-activation observation, available host memory was approximately 11.3 GiB, and GTT usage was 6.71 of 14.61 GiB. The automation service and existing application services were active. No new hardware was purchased.

Two active specialist model families passed basic inference and structured-output smoke tests at their existing small context settings. The Qwen3.5 4B cache used Q8_0; the Gemma specialist retained F16 for some cache components. A global cache preference does not imply that every model architecture quantizes identically. Existing F16-based admission estimates were retained, rather than reduced based on incomplete measurements.

## 5. Rejected approaches and lessons

**Automatic unload after every workload.** An implementation was developed and tested but rejected when the owner reconsidered the value of immediate LLM readiness. Its explicit retention mechanism could not preserve the default model across ordinary requests. Rather than add another policy layer, the implementation was rolled back and archived. The accepted operating model keeps the default resident and retains explicit model selection and manual unloading. Idle electricity consumption was not measured; no energy-saving claim is made.

**Speculative 128K/192K Q8 benchmarking.** An extended test was scoped and then withdrawn before execution. The 64K target was already qualified; larger-context tests would not change today's operating decision. Historical F16 larger-window results were preserved. Under Q8_0, larger windows remain experimental.

**Non-hermetic tests.** Some tests inadvertently contacted production inference and unloaded the resident model twice. The issue was disclosed. Test isolation is a requirement, not a matter of labeling tests as offline.

**Audit integrity.** The owner accepted the runtime configuration and closed the related changes, including recording the rollback. Historical snapshot-chain gaps and a reported file-tree drift remained unresolved. Operational acceptance is not proof of a clean integrity audit. Historical evidence was not rewritten to remove findings.

## 6. What this demonstrates about EXIOM

This is an example of outcome-directed, evidence-gated AI engineering: define a useful target, reuse before rebuilding, isolate the relevant uncertainty, measure the actual system, preserve rejected evidence and stop when the decision is supported. The human retained ownership of intent, permission and acceptance; the AI proposed, implemented and measured under those boundaries.

The resulting system was not the maximum possible context window or the most elaborate resource manager. It was the configuration that satisfied the observed operating requirement with the available hardware and acceptable measured trade-offs.

## 7. Limitations and provenance

The figures are a sanitized summary of operator-provided qualification and production records. The private test harness, raw logs, application source, prompts, personal data, infrastructure identifiers and model weights are excluded. The numerical summaries allow readers to recalculate percentage differences, not to independently reproduce the original environment exactly.

The long-prompt comparison is one run per cache configuration; the short timing series has three repeats. The retrieval fixture and smoke tests do not establish broad model accuracy. Guest responsiveness under heavy load, active automation throughput, simultaneous VMs, all installed models, larger Q8 contexts, Q4 cache precision and energy consumption were not qualified. No comparative development economics or universal superiority of EXIOM is claimed.

See the repository [methodology](../../METHODOLOGY.md) for the research protocol and its distinction between measured evidence and owner acceptance.
