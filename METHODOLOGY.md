# Methodology

## Research question

Can a human describe a product and its desired outcomes, remove predetermined implementation constraints, and receive useful, sufficiently useful or best-value software?

**Hypothesis:** human implementation control can be a bottleneck; allowing AI to select language, architecture, runtime, dependencies, testing and resource lifecycle may improve outcomes. This does not assume that AI is infallible or that the human is always the bottleneck.

## Candidates

| Candidate | Definition |
|---|---|
| STANDARD | Conventional AI-assisted engineering using familiar engineering practices; Python was Gabriel's baseline, not a universal requirement. |
| LIGHT AF | Deliberately hardware-conscious engineering, minimizing overhead and unnecessary dependencies, often through native code. C is a means, not an objective. |
| EXIOM (historical YOLO) | AI chooses and can combine implementation languages, architecture, tooling and runtime without a predetermined stack, within the product, permission, physical and preservation boundaries. Human code comprehension is not a mandatory design requirement. |

The human owns what value means; AI owns how to implement it. Implementation autonomy is not authorization to change requirements, erase evidence, deploy without permission, or compromise safety or privacy.

## Protocol

1. Specify the desired outcome, acceptance criteria and known operating environment; avoid prescribing implementation without a material reason.
2. Compare implementation methods against equivalent intended functionality. Keep genuinely independent execution paths where comparison requires them; shared interfaces are permitted.
3. Observe real human use and obtain acceptance. Measure functionality, fidelity, responsiveness, reliability and recovery together with startup, active use, idle residency, release, CPU, memory, GPU, storage, network, and browser overhead where practical.
4. Measure development and lifecycle economics separately: human interventions, time, rework, AI usage, maintenance and operating cost. Unknown measurements stay unknown.
5. Evaluate evidence and trade-offs; do not invent weights or optimize a proxy at the expense of actual utility.
6. Narrow candidates (3 → 2 → 1); admit materially different challengers where justified (2 + new → 3 → 2 → 1). Preserve rejected implementations and research evidence. The eventual winning methodology is intended to enter a feedback-driven CI/CD cycle; this is a research plan, not an already demonstrated capability.

Reuse before rebuild. Evidence before experiment. Test only a decision-changing uncertainty. Human input errors, ambiguous requirements, AI interpretation, implementation defects, recognition and infrastructure are separate sources of error. Attribute each only with evidence.

## Research integrity

Publish unfavorable results as well as favorable ones. Distinguish observed measurements, reported acceptance, derived calculations, projections and missing evidence. Compare workload and version boundaries. An application win does not imply universal methodological superiority; no overall methodology winner is declared by this release.
