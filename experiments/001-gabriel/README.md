# Experiment 001 — Gabriel

Gabriel is a private browser-based voice capture system. The research objective was to compare conventional, explicitly low-overhead and unrestricted AI-directed implementations of the same user-facing capture capability. Capture was the first successful use case. Voice-command formatting and library retrieval were accepted best-effort by one owner, with known imperfections. Natural conversational AI is a distinct workload whose latency and usefulness remain unverified.

## Architecture of the principal comparison

One browser interface and router feed three independent processing paths. A separate meter observes resource consumption.

| | STANDARD (NORMAL) | LIGHT AF | EXIOM (YOLO) |
|---|---|---|---|
| Primary language | Python | C | C |
| Recognition interface | faster-whisper Python bindings | shared C++ native recognition binding | same native binding |
| Server lifecycle | Persistent | persistent lightweight server | socket activated, exits after idle |
| Recognition lifecycle | In-process model | reusable child worker | ephemeral decoder per utterance |

The implementation selected by EXIOM happened to be C. C is not a requirement of EXIOM. The comparison with LIGHT AF involves both lifecycle and processing-policy differences; it does not isolate a language effect. Components, workload, segmentation and provisional update frequency also affect costs.

## Research generations

1. Earlier independent exploratory implementations (historical EXP003), with different processing/transport and instrumentation.
2. Superseded consolidated Python implementation containing multiple policies. This was a research mistake because it removed architectural independence.
3. Restored independent Python/native pipelines; primary comparative evidence in this release.

Later product changes, relocation and conversation additions mean today's installed code cannot be assumed identical to the benchmark-era implementations. All three pipeline choices remain preserved; preference is EXIOM, LIGHT AF, STANDARD, manually selectable, not automatic failover.

[Results](RESULTS.md) · [Measurement](MEASUREMENT.md) · [Hardware](HARDWARE.md) · [Provenance](PROVENANCE.md) · [Data](evidence/README.md)
