# Measurement and reproducibility

## Synthetic benchmark

A transient candidate execution environment used CPU, memory and I/O accounting, separate slices, a CPU quota of 250% of one logical processor and a 1,500 MiB memory limit. Browser automation used Node.js, Playwright and headless Chromium with existing synthetic WAVs. Candidate cgroup CPU counter deltas measure CPU seconds; sampled memory approximately every 250 ms. Unit activation to first successful HTTP response measures startup; not time to recognized speech. Separate 60-second fresh idle and 30-second post-use idle observations (after a 100-second delay) measure residency.

## Live meter

External meter observed three pipeline accounting groups and a shared router, collecting CPU counters, process/thread counts, memory, selected disk, device and socket observations. Capture records associate duration, execution identity, phases, release, overhead, browser observations and numerical series.

- PRE: up to ten seconds before capture discovery.
- RUNTIME: discovery to observed finalization.
- POST: after finalization to release or timeout (720 seconds inspected default).
- Settlement: ten seconds of stable released state.
- Sampling: roughly 250 ms during capture and early POST; roughly one second for longer POST retention. Deeper file-descriptor observations on new capture or every eighth iteration.
- Release: observed model indicator and worker activity; EXIOM additionally requires no pipeline process. STANDARD can unload a model while its process retains memory.

Discovery can miss work before first sample. A supplementary execution CPU window includes final PRE and up to two seconds POST; the live results here use RUNTIME. Shared slice activity and overlapping windows are not automatically separable. Two initial overlap-test failures and 22 subsequent successful entries were recorded.

## Definitions

- CPU seconds per audio minute = 60 × runtime CPU seconds / audio seconds. Pooled rates use sums, not the mean of individual rates.
- Relative CPU reduction = 100 × (baseline CPU − candidate CPU) / baseline CPU.
- PSS apportions shared process memory; peak sampled PSS is the maximum of observed samples, not an instantaneous upper bound. RSS measures resident mappings and may double-count shared pages; cgroup accounting includes different charges. Do not sum or substitute these measurements.
- WER = (substitutions + deletions + insertions) / reference words. Reference must be defensible; matching transcript digests do not prove accuracy.
- Browser measurements include application first text, finalization, requests, approximate payloads, available JS heap and long tasks. Payloads are not complete wire traffic; response observation is not confirmed display paint or subjective perception.
- Meter overhead is separate; original observations reported meter CPU 0.960–7.846 seconds over differing, overlapping windows, meter RSS 24.1–26.0 MiB and browser instrumentation 0.8–7.2 ms. These cannot be summed per capture without double counting.

## Replication status

CSV files are derived from the local discovery report rather than original per-attempt files. Readers can recalculate reported ratios with the included data. This release does not contain original application source, instrumentation source, exact historical source revisions, model binaries, private capture records or synthetic fixtures. Exact independent reruns require corresponding executable/source versions, approved inputs, dependencies and equivalent environment conditions. Public release of portable measurement code and full attempt-level derivatives remains a possible later step, not a claim of completed reproducibility.
