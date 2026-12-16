# Derived numerical evidence

These are content-free derivatives of the 16 December 2026 read-only publication discovery report, not the raw records. No personal IDs, utterances or device fingerprints are included. Three files separate generations and observations:

- synthetic-principal.csv — historical independent-pipeline 122.1-second workload; all five configurations reported in the discovery.
- synthetic-workloads.csv — rounded summary for three principal pipelines over five workloads, plus supplied precise principal row. Cold/warm EXIOM aggregates include partial repeat; not individual attempts.
- live-six.csv — six short original real captures, generalized device categories, release status and reported metric values.
- live-aggregates.csv — later 26 heterogeneous captures and inventory reconciliation for all 35; repair checks included only in all-35 rows.
- historical.csv — earlier independent generation and consolidated Python generation, using original reported metric definitions.

Missing fields are blank, not zero. Superseded POST is not completed release. Units are in column names. Use grouping by generation and workload; never pool distinct generations as a single trial. Read [measurement](../MEASUREMENT.md) and [provenance](../PROVENANCE.md) before interpreting.

Recalculate principal CPU reductions using the exact CPU seconds, and pooled live CPU rates using 60 times summed CPU divided by summed audio duration. A published number may be rounded to the precision of the underlying report. No original attempt-level files or source code are included; a CSV is not proof of independent replication.
