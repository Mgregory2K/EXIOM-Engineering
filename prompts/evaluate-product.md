# EXIOM prompt — demand evidence

Use after an agent claims it delivered a product. Copy the block and specify the accepted outcome and environment.

```text
Evaluate this product against the agreed outcome using EXIOM Engineering.

PRODUCT AND SCOPE: [Approved application or project location.]
EXPECTED BEHAVIOR: [Real tasks or acceptance criteria.]
EXISTING EVIDENCE: [Known test results, feedback and relevant measurements.]
CONSTRAINTS: [Allowed test environment, data, budget and permissions.]

Begin read-only: inventory existing evidence, identify the actual version and measurement boundary, and determine what is already demonstrated. Distinguish real user observation, executed tests, calculations, projections and unverified assertions. Do not rerun tests merely to reconfirm established facts.

Identify the smallest missing decision-changing checks. If new execution is necessary, propose the specific test, its cost and expected decision impact; obtain agreement before running it. Do not modify or optimize the product during evaluation.

For applicable metrics, assess functionality, fidelity, latency, reliability, startup, active CPU/memory, idle and release, and relevant total-system costs. Include browser or external services when material. Compare equivalent workloads and conditions; report confounding variables and uncertainty. Report exact evidence and failures, not just a pass count. Do not infer personal data or publish secrets or private logs.

Return a concise verdict: demonstrated value, limitations, unfavorable evidence, unknowns, owner acceptance still needed, and whether a further change can improve actual value. No invented statistics or claims of superiority without comparable evidence. Stop.
```
