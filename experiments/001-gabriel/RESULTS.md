# Results — qualified exploratory case study

## Principal synthetic comparison (122.1 seconds)

| Metric | STANDARD | LIGHT AF | EXIOM |
|---|---:|---:|---:|
| Server CPU seconds | 82.920 | 53.250 | 40.777 |
| CPU seconds/audio minute | 40.75 | 26.17 | 20.04 |
| Mean PSS MiB | 234.1 | 164.3 | 135.3 |
| Peak PSS MiB | 309.8 | 248.3 | 249.3 |
| Peak cgroup memory MiB | 288.6 | 225.0 | 227.3 |
| First text ms | 3446 | 4674 | 6260 |
| Finalization p50 ms | 1846 | 1070 | 1058 |
| Finalization p95 ms | 2246 | 1271 | 1459 |
| Provisional text updates | 40 | 36 | 21 |
| WER | 3.0% | 3.7% | 3.0% |

Calculated EXIOM CPU reduction: 50.8% vs STANDARD, 23.4% vs LIGHT AF. STANDARD was fastest to first text; LIGHT AF had lower peak memory and better finalization p95. EXIOM emitted fewer provisional updates, a plausible contributor to resource savings and a UX trade-off.

Two additional Python policies in the original five-configuration benchmark are included in [synthetic-principal.csv](evidence/synthetic-principal.csv). Python NORMAL/yolo had the lowest reported WER (2.0%). Neither Python policy is the independent native pipeline bearing the same historical label. On the 295-word synthetic reference, the three principal candidates recorded 9, 11 and 9 word errors respectively. There is no defensible spontaneous-speech WER ranking.

The full **three-candidate summarized workload matrix** is in [synthetic-workloads.csv](evidence/synthetic-workloads.csv); one initial attempt per cell, with partial EXIOM cold/warm repeats included in the reported aggregates. The underlying complete five-by-five attempt-level matrix is not included in this release because only the reviewed summary was available for publication preparation. Possible contention affected several STANDARD and LIGHT AF runs; no adjustment or statistical significance is claimed.

## Idle and release (synthetic)

| Metric | STANDARD | LIGHT AF | EXIOM |
|---|---:|---:|---:|
| Start to HTTP 200 ms | 198 | 14 | 26 |
| Fresh idle PSS MiB | 23.0 | 0.2 | 0.0 |
| Fresh idle CPU s over 60 s | 0.0078 | 0.0003 | 0 |
| Post-use idle PSS MiB | 229.6 | 1.0 | 0.0 |
| Post-use idle CPU s over 30 s | 0.0041 | 0.0002 | 0 |

Post-use observation began after 100 seconds. Zero is within the measured pipeline boundary, not the whole application, router, meter or OS.

## Real usage observations

Six original short recordings, desktop and mobile (two per pipeline), yielded pooled CPU seconds per audio minute of 40.705, 25.051 and 20.198 respectively; the EXIOM reduction vs STANDARD was approximately 50.4%. Recorded speech workloads were unequal; neither duration normalization nor matching word count proves equal recognition work.

The original STANDARD mobile release observation was initially incomplete. Completed evidence shows model release after 600.3 seconds with 219.3 MiB PSS still retained. LIGHT AF mobile released after 95.6 seconds and retained 0.5 MiB. EXIOM desktop/mobile released after 5.2/5.5 seconds, with zero measured pipeline PSS retained. Desktop STANDARD/LIGHT AF POST observations were superseded.

Subsequent separately spoken scripted desktop/mobile pairs yielded LIGHT AF / EXIOM 29.19 / 20.65 CPU seconds per audio minute and 255.95 / 226.30 MiB average peak PSS. LIGHT AF was faster on first text and stop-to-final. Distinct utterances and limited repeats prevent causal claims.

Two later unscripted mobile examples: LIGHT AF / EXIOM 28.76 / 22.10 CPU s/audio minute, 0.217 / 0.218 CPU s/transcribed word, 168.1 / 146.9 MiB mean PSS, 250.2 / 250.5 MiB peak PSS, 223.5 / 403.6 MiB peak cgroup memory, 3655 / 4715 ms first text, 1280 / 900 ms median segment finalization. These differed in content and speech density; no recognition accuracy inference.

## Expanded observational inventory

Read-only discovery counted 52 capture metadata records, 35 instrumented and 17 uninstrumented. 31 had completed release observations, four superseded POST; 25 had overlapping observation windows; 32 reported browser metrics. The 35 comprise six original comparative captures, three repair checks (excluded from main comparisons), and 26 subsequent heterogeneous observations.

| Metric (26 later captures) | STANDARD | LIGHT AF | EXIOM |
|---|---:|---:|---:|
| Count | 3 | 9 | 14 |
| Audio seconds | 82.5 | 262.7 | 269.7 |
| Runtime CPU seconds | 56.690 | 126.249 | 91.100 |
| CPU seconds/audio minute | 41.229 | 28.835 | 20.267 |
| Mean PSS range MiB | 232.8–330.4 | 150.1–178.9 | 116.7–154.9 |
| Peak PSS range MiB | 326.4–430.3 | 220.0–259.8 | 225.0–270.5 |
| Peak cgroup range MiB | 368.8–471.1 | 215.6–226.9 | 179.1–442.4 |
| Confirmed release range s | 600.0–600.5 | 90.8–95.7 | 5.1–5.6 |
| PSS after confirmed release MiB | 220.5–361.8 | 0.4–0.8 | 0.0 |

These aggregates are descriptive, not an independent trial, and contain different product development stages. LIGHT AF's maximum observed cgroup memory was substantially lower than EXIOM's. All observed pipeline GPU busy maxima and runtime disk-counter changes were zero in the 35 records; this does not establish zero physical storage activity or whole-system GPU costs.

## Earlier counterevidence and acceptance

Historical EXP003 CPU seconds were 91.1 / 54.0 / 58.7: LIGHT AF beat YOLO; network input also favored LIGHT AF. Earlier memory measurements are not directly interchangeable with sampled PSS. The intermediate consolidated Python policies had 62.1 / 54.5 / 54.2 CPU s/audio minute on 56.8 seconds of audio; these are not independent architectures.

Automated qualification records reported successful entries of 73/73, 45/45, 45/45 for STANDARD/LIGHT AF/YOLO and 56/56 for end-to-end entries; test inventories differed. Automated formatting tests preceded a failed human voice-command acceptance test. A simplified paragraph command was accepted with imperfect execution. Later owner acceptance established practical capture, library navigation, search, playback and clipboard use, while specific passage seeking and formatted output had limitations. No formal user study or long-term performance guarantee.

The owner selected EXIOM as the default capture pipeline. This is an application decision, not an overall methodology winner. Development economics, causal attribution, sustained conversational quality/latency and generalization remain unestablished.
