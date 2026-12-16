# EXIOM Engineering

**Version 0.1 — exploratory research | 16 December 2026**

EXIOM is an outcome-directed, language-agnostic AI software engineering methodology. It gives AI discretion over implementation choices while retaining human ownership of the desired outcome, permission boundaries and experiential acceptance. Implementations are judged by useful behavior and measured operating costs, not by a preferred programming language or the human readability of their source.

> Expensive to run is fine, but nothing should be resource expensive to exist.

This repository documents a research hypothesis and its first case study, not a universal performance claim, an agent framework or a production-ready application.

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

## First finding
In a historical 122.1-second synthetic voice-capture workload, the native EXIOM implementation consumed 40.777 server CPU seconds versus 82.920 for STANDARD and 53.250 for LIGHT AF (50.8% and 23.4% lower respectively). It also delivered first text later than both alternatives. These are observed differences in a specific comparison, not statistical or causal proof. The owner preferred EXIOM for capture; conversational performance and development economics remain unresolved.

The application and personal recordings are not included. This initial release is an auditable summary of a private, read-only evidence discovery; readers can recalculate published figures but cannot independently reconstruct the original application or repeat the experiment exactly.

## Rights
No reuse license is granted for the original research text or derived datasets at this time. Public visibility is not a license. Third-party work remains subject to its own terms. Gabriel application source, model weights, generated audio and private data are excluded.
