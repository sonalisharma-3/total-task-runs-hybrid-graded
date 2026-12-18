# Agent Health Record vs. Baseline GUI — Hybrid FHIR-Grounded Neon Judge (Live)

Blinded **Hybrid FHIR-Grounded `gemini-4-neon` Judge** (requires real EHR/FHIR execution from `changes.json` + upstream FHIR/pytest evidence, while grading semantically without `order_parsimony`, `draft`-readback, or inbox-closure penalties).
- **Health-CUA:** `2010 / 2,700` graded
- **PhysicianBench:** `0 / 1,800` graded

## Health-CUA (2010 / 2,700 graded) — Hybrid FHIR-Grounded Neon Judge

| Model | AHR Pass % | GUI Pass % | Delta | Completion (AHR vs GUI) | Paired Passed Avg Sec (AHR vs GUI) |
| --- | ---: | ---: | ---: | :---: | :---: |
| Claude Opus 5.5 | **100.0%** (112) | 98.2% (112) | +1.8 pp | 100.0% vs 99.0% | 144s vs 136s (n=110) |
| Claude Sonnet | **96.4%** (112) | 96.4% (112) | +0.0 pp | 97.6% vs 97.4% | 72s vs 103s (n=105) |
| Claude Fable 5.2 | **99.1%** (111) | 96.4% (111) | +2.7 pp | 99.3% vs 98.8% | 139s vs 127s (n=107) |
| GPT 6.2 Astra | **88.4%** (112) | 89.2% (111) | -0.8 pp | 95.3% vs 94.8% | 47s vs 106s (n=90) |
| GPT 6.2 Sol | **87.4%** (111) | 89.3% (112) | -1.9 pp | 93.2% vs 91.7% | 48s vs 94s (n=88) |
| GPT 6.2 Luna | **71.4%** (112) | 2.7% (111) | +68.7 pp | 85.2% vs 8.3% | 93s vs 74s (n=2) |
| Gemini 4 Neon | **97.3%** (112) | 26.1% (111) | +71.2 pp | 98.9% vs 61.7% | 186s vs 314s (n=28) |
| Gemini 4 Carbon | **36.6%** (112) | 2.7% (112) | +33.9 pp | 74.9% vs 37.4% | 494s vs 636s (n=2) |
| Gemini 4 Hydrogen | **78.6%** (112) | 33.9% (112) | +44.6 pp | 91.7% vs 67.0% | 138s vs 203s (n=30) |
| **Mean (9 models)** | **83.9%** | **59.4%** | **+24.5 pp** | **92.9% vs 72.9%** | — |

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
