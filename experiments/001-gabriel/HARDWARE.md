# Hardware and later operating snapshot

The following sanitized, owner-supplied hardware and model-residency snapshot was collected on 16 December 2026 after comparative work. It describes the development node, not a reconstructed record of every benchmark's contention or software state.

| Component | Reported specification |
|---|---|
| CPU | AMD Ryzen 7 7840HS, x86-64, 8 cores / 16 threads |
| RAM | 32 GiB installed, 2 × 16 GiB DDR5-4800; approximately 29 GiB usable |
| GPU | Integrated AMD Radeon 780M, amdgpu driver |
| GPU memory | 2 GiB reported VRAM; approximately 14.61 GiB GTT pool |
| OS | Fedora Linux 44 Server |
| Storage | NVMe SSD |
| Inference runtime | Ollama 0.33.3 |
| Resident LLM | huihui_ai/qwen3.5-abliterated:9b; reported 9.7B parameters, Q4_K_M |
| Active context | 196608 tokens (192K), advertised model limit 262144 |
| Model allocation | 12 GB reported, 100% GPU processor, retained indefinitely |

At observation: approximately 12 GiB host memory available, 16 GiB used as rounded by free, ~34.7 MiB zram swap used of 8 GiB. GPU VRAM use 2,123,710,464 of 2,147,483,648 bytes (98.9%); GTT use 11,858,292,736 of 15,690,584,064 bytes (~75.6%). GTT and host memory overlap; do not add them as independent pools. Recent memory and I/O pressure averages were 0.00%; five vmstat observations showed 98–100% CPU idle, negligible swap activity.

This is a resident-model snapshot, not a concurrent capture/inference timing trial. It establishes that the node can host the model at the reported context while the capture application is deployed. It does not demonstrate active simultaneous inference, conversational response latency, hardware causation, or that a RAM upgrade would improve token throughput. Inference performance remains a separate engineering question.
