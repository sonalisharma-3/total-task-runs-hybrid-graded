# Agent Health Record vs. Baseline GUI — Hybrid FHIR-Grounded Neon Judge (Live)

Blinded **Hybrid FHIR-Grounded `gemini-4-neon` Judge** (requires real EHR/FHIR execution from `changes.json` + upstream FHIR/pytest evidence, while grading semantically without `order_parsimony`, `draft`-readback, or inbox-closure penalties).
- **Health-CUA:** `2220 / 2,700` graded
- **PhysicianBench:** `0 / 1,800` graded

## Health-CUA (2220 / 2,700 graded) — Hybrid FHIR-Grounded Neon Judge

| Model | AHR Pass % | GUI Pass % | Delta | Completion (AHR vs GUI) | Paired Passed Avg Sec (AHR vs GUI) |
| --- | ---: | ---: | ---: | :---: | :---: |
| Claude Opus 5.5 | **100.0%** (123) | 97.6% (123) | +2.4 pp | 100.0% vs 98.9% | 145s vs 139s (n=120) |
| Claude Sonnet | **95.9%** (123) | 95.9% (123) | +0.0 pp | 97.5% vs 97.5% | 73s vs 103s (n=114) |
| Claude Fable 5.2 | **99.2%** (123) | 96.8% (124) | +2.4 pp | 99.3% vs 98.9% | 140s vs 128s (n=119) |
| GPT 6.2 Astra | **88.7%** (124) | 87.8% (123) | +0.9 pp | 95.1% vs 94.1% | 47s vs 106s (n=98) |
| GPT 6.2 Sol | **86.3%** (124) | 90.2% (123) | -4.0 pp | 93.3% vs 92.5% | 48s vs 96s (n=97) |
| GPT 6.2 Luna | **70.7%** (123) | 2.4% (123) | +68.3 pp | 84.9% vs 8.4% | 93s vs 74s (n=2) |
| Gemini 4 Neon | **96.7%** (123) | 25.8% (124) | +70.9 pp | 98.9% vs 61.2% | 187s vs 318s (n=31) |
| Gemini 4 Carbon | **34.1%** (123) | 2.4% (124) | +31.7 pp | 73.8% vs 37.3% | 494s vs 636s (n=2) |
| Gemini 4 Hydrogen | **75.6%** (123) | 34.7% (124) | +40.9 pp | 91.2% vs 66.9% | 139s vs 203s (n=31) |
| **Mean (9 models)** | **83.0%** | **59.3%** | **+23.7 pp** | **92.7% vs 72.9%** | — |

## PhysicianBench (0 / 1,800 graded) — Hybrid FHIR-Grounded Neon Judge

| Model | AHR Pass % | GUI Pass % | Delta | Completion (AHR vs GUI) | Paired Passed Avg Sec (AHR vs GUI) |
| --- | ---: | ---: | ---: | :---: | :---: |
| Claude Opus 5.5 | **0.0%** (0) | 0.0% (0) | +0.0 pp | 0.0% vs 0.0% | — |
| Claude Sonnet | **0.0%** (0) | 0.0% (0) | +0.0 pp | 0.0% vs 0.0% | — |
| Claude Fable 5.2 | **0.0%** (0) | 0.0% (0) | +0.0 pp | 0.0% vs 0.0% | — |
| GPT 6.2 Astra | **0.0%** (0) | 0.0% (0) | +0.0 pp | 0.0% vs 0.0% | — |
| GPT 6.2 Sol | **0.0%** (0) | 0.0% (0) | +0.0 pp | 0.0% vs 0.0% | — |
| GPT 6.2 Luna | **0.0%** (0) | 0.0% (0) | +0.0 pp | 0.0% vs 0.0% | — |
| Gemini 4 Neon | **0.0%** (0) | 0.0% (0) | +0.0 pp | 0.0% vs 0.0% | — |
| Gemini 4 Carbon | **0.0%** (0) | 0.0% (0) | +0.0 pp | 0.0% vs 0.0% | — |
| Gemini 4 Hydrogen | **0.0%** (0) | 0.0% (0) | +0.0 pp | 0.0% vs 0.0% | — |
| **Mean (9 models)** | **0.0%** | **0.0%** | **+0.0 pp** | **0.0% vs 0.0%** | — |

## Internal 150 (2,700 / 2,700) — Deterministic Grader

| Model | AHR Pass % | GUI Pass % | Delta | Completion (AHR vs GUI) | Paired Passed Avg Sec (AHR vs GUI) |
| --- | ---: | ---: | ---: | :---: | :---: |
| Claude Opus 5.5 | **94.0%** | 66.0% | +28.0 pp | 96.7% vs 77.4% | 24s vs 227s (n=99) |
| Claude Sonnet | **86.7%** | 62.0% | +24.7 pp | 93.6% vs 76.1% | 16s vs 189s (n=88) |
| Claude Fable 5.2 | **92.0%** | 71.3% | +20.7 pp | 96.2% vs 79.2% | 24s vs 250s (n=103) |
| GPT 6.2 Astra | **89.3%** | 54.7% | +34.7 pp | 95.0% vs 64.8% | 34s vs 182s (n=81) |
| GPT 6.2 Sol | **88.0%** | 60.0% | +28.0 pp | 94.6% vs 70.7% | 30s vs 102s (n=87) |
| GPT 6.2 Luna | **82.0%** | 25.3% | +56.7 pp | 92.1% vs 41.2% | 34s vs 151s (n=35) |
| Gemini 4 Neon | **94.0%** | 80.7% | +13.3 pp | 96.9% vs 88.6% | 95s vs 367s (n=121) |
| Gemini 4 Carbon | **89.3%** | 82.7% | +6.7 pp | 91.2% vs 84.3% | 209s vs 537s (n=121) |
| Gemini 4 Hydrogen | **92.0%** | 80.7% | +11.3 pp | 95.4% vs 90.2% | 71s vs 269s (n=118) |
| **Mean (9 models)** | **89.7%** | **64.8%** | **+24.9 pp** | **94.6% vs 74.7%** | — |
