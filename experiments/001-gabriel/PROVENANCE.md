# Provenance, failures and limitations

## Evidence chain

Source: read-only local publication discovery, 16 December 2026; reviewed original research checkpoint, chronological implementation checkpoint, benchmark summary and attempt records, resource-meter definitions, historical comparisons and existing capture-linked measurement records. No new benchmarks were executed. Publication preparation uses the discovery report's sanitized numerical findings and owner-supplied subsequent hardware snapshot, not direct access to all original files.

The original evidence remains private and preserved. Selected SHA-256 values **reported by the discovery** for non-personal research artifacts are listed below. They are commitments to inspected originals, not hashes of this repository's derivatives and not independently verifiable without the original files.

| Original artifact (logical description only) | SHA-256 |
|---|---|
| Research checkpoint | 276f4679a2bc98d2bda7d1e4a61015f2ed0cdf93a952d6588046645c6d6973ff |
| Implementation checkpoint | 3ce3d66e7d248cca49a6ba377ce68ffea74f27a7431ac9ff515ecb8e5d831b98 |
| Independent benchmark report | 8cebd4b7d24b49ea70ba41a79903fa3b213cafb31cfdd373137590a4c1fd6a54 |
| Benchmark measurements summary | 067dd70879bdd9e5c5a567357f3d12f59a95e0bb3e2a65f8993f4f2d3e8a73b7 |
| External meter source | 4fa025de2a53a635899dd798e922b376b8755390f024317b6f6f97f39db0364f |
| Historical comparison | c79afbc54cdbf971db5e5f1ab28e2c2c7d4752c4dae057097e0728cad54a481a |

Transformation: transcribe reviewed numerical results into labeled CSV tables; omit private capture IDs, transcript fingerprints, content, exact device identities and operational details; preserve original generation labels and limitations. Git records the published file versions. No private logs, source paths, account details, recordings, dependency binaries or model weights are published.

## Failures and corrective lessons

- AI consolidated separate implementations without establishing that this fulfilled the research objective. Independence had to be restored.
- Human assumptions about the clarity of instructions and AI assumptions about authorization both produced rework.
- Seventeen early captures lacked required instrumentation; no retroactive numbers were fabricated.
- Meter attribution failed initial validation; corrections and overlap checks were recorded, but overlapping observations are not independent.
- Relocation broke the deployed application through stale paths; path corrections restored function without architectural redesign. Repair checks are not research benchmark results.
- Automated voice-command validation did not predict real-microphone acceptance. Scope was simplified and imperfect behavior accepted.
- Current installed code differs from benchmark-era code; exact historical source-to-result correspondence remains incomplete.
- The owner noted that spoken stumbles and word-order issues may originate with the human, not computation; independent audio adjudication is absent.

## Unmeasured and unresolved

No complete human labor, prompt, AI token, monetary development or lifecycle cost data; no statistical power, repeated balanced trials, cross-domain evidence, formal user study, full client resource/energy accounting, independently referenced spontaneous WER or all-day durability. Some POST observations were superseded. Some runs had contention. Historical versions and metric boundaries differ. No isolated causal effect of implementation freedom or language, no universal superiority, no proof of production readiness or acceptable real-time AI conversation. No additional experiments commissioned to fill these gaps for this release.

## Third-party provenance

Discovery recorded locally installed faster-whisper 1.2.1, CTranslate2 4.8.2, ONNX Runtime 1.32.0, NumPy 2.5.5, PyAV 14.0.1 and tokenizers 0.23.3. These are inspected installation versions, not guaranteed exact historical build locks. Silero VAD v6 and a faster-whisper-base model were present. An original native C++17 recognition binding links native inference libraries and refers to faster-whisper behavior; source provenance, model and generated fixture redistribution rights need review before any release. None of those third-party artifacts are redistributed here.

No license is granted for this repository's original research content at present. Third-party references do not imply permission to redistribute their work.
