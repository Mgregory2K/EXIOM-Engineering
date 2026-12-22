# EXIOM Engineering

**Version 0.1 — exploratory research | 16 December 2026**

EXIOM is an outcome-directed, language-agnostic AI software engineering methodology. It gives AI discretion over implementation choices while retaining human ownership of the desired outcome, permission boundaries and experiential acceptance. Implementations are judged by useful behavior and measured operating costs, not by a preferred programming language or the human readability of their source.

> Expensive to run is fine, but nothing should be resource expensive to exist.

This repository documents a research hypothesis and case studies, not a universal performance claim, an agent framework or a production-ready application.

## Start here: use EXIOM today

No new framework, software installation or programming language to learn. Use the coding agent and hardware you already have.

- [Five-minute quickstart](START-HERE.md)
- [Practitioner guide](PRACTITIONER-GUIDE.md)
- Copy a prompt: [new product](prompts/new-product.md) · [existing product](prompts/existing-product.md) · [evaluate](prompts/evaluate-product.md) · [continuous improvement](prompts/continuous-improvement.md)
- [Worked example: personal expense tracker](examples/personal-expense-tracker.md)

The practitioner material is a proposed application of the research methodology, not an independently validated guarantee of results. The prompt templates are intended for pasting into your own AI coding assistant; no broader redistribution license is granted.

## Research
- [Methodology and research protocol](METHODOLOGY.md)
- [Prior art and differentiation](REFERENCES.md)
- [Experiment 001: Gabriel voice capture](experiments/001-gabriel/README.md)
- [Results and counterevidence](experiments/001-gabriel/RESULTS.md)
- [Measurement and reproducibility](experiments/001-gabriel/MEASUREMENT.md)
- [Hardware and subsequent model residency](experiments/001-gabriel/HARDWARE.md)
- [Provenance, failures and limitations](experiments/001-gabriel/PROVENANCE.md)
- [Numerical evidence](experiments/001-gabriel/evidence/README.md)
- [Experiment 002: Evidence-gated local inference optimization](experiments/002-local-inference/README.md)

## First finding
In a historical 122.1-second synthetic voice-capture workload, the native EXIOM implementation consumed 40.777 server CPU seconds versus 82.920 for STANDARD and 53.250 for LIGHT AF (50.8% and 23.4% lower respectively). It also delivered first text later than both alternatives. These are observed differences in a specific comparison, not statistical or causal proof. The owner preferred EXIOM for capture; conversational performance and development economics remain unresolved.

The application and personal recordings are not included. This initial release is an auditable summary of a private, read-only evidence discovery; readers can recalculate published figures but cannot independently reconstruct the original application or repeat the experiment exactly.

## Second finding: optimize for the operating requirement

A private local AI testbed achieved concurrent operation of a resident 9B language model and a running Linux VM without additional hardware. At a 64K context, an F16 → Q8_0 → F16 qualification reduced attention-cache allocation from 2048 to 1088 MiB and active memory by 0.94 GiB, with median prefill and generation reductions of 1.8% and 0.2%. A long-prompt retrieval fixture and structured output, tool-call and continuity checks passed. The owner accepted persistent readiness over automatic unloading and withdrew larger-context testing that would not change the decision.

[Read the case study, including rejected approaches, measurements and limitations.](experiments/002-local-inference/README.md) This is a single-node operating result, not a universal quality or performance claim. FletchAI is an application testbed; EXIOM is the engineering methodology.

## Rights
No reuse license is granted for the original research text or derived datasets at this time. Public visibility is not a license. Third-party work remains subject to its own terms. Gabriel application source, model weights, generated audio and private data are excluded.
