# Agent Health Record vs. Baseline GUI — Hybrid FHIR-Grounded Neon Judge (Live)

Blinded **Hybrid FHIR-Grounded `gemini-4-neon` Judge** (requires real EHR/FHIR execution from `changes.json` + upstream FHIR/pytest evidence, while grading semantically without `order_parsimony`, `draft`-readback, or inbox-closure penalties).
- **Health-CUA:** `1830 / 2,700` graded
- **PhysicianBench:** `0 / 1,800` graded

## Health-CUA (1830 / 2,700 graded) — Hybrid FHIR-Grounded Neon Judge

| Model | AHR Pass % | GUI Pass % | Delta | Completion (AHR vs GUI) | Paired Passed Avg Sec (AHR vs GUI) |
| --- | ---: | ---: | ---: | :---: | :---: |
| Claude Opus 5.5 | **100.0%** (102) | 98.0% (102) | +2.0 pp | 100.0% vs 98.9% | 143s vs 134s (n=100) |
| Claude Sonnet | **96.0%** (101) | 97.1% (102) | -1.0 pp | 97.5% vs 97.7% | 72s vs 102s (n=95) |
| Claude Fable 5.2 | **99.0%** (102) | 96.1% (102) | +2.9 pp | 99.2% vs 98.7% | 137s vs 126s (n=98) |
| GPT 6.2 Astra | **89.2%** (102) | 89.2% (102) | +0.0 pp | 95.2% vs 94.7% | 46s vs 106s (n=83) |
| GPT 6.2 Sol | **88.1%** (101) | 89.2% (102) | -1.1 pp | 93.5% vs 91.7% | 48s vs 93s (n=81) |
| GPT 6.2 Luna | **71.3%** (101) | 2.9% (102) | +68.3 pp | 85.0% vs 7.8% | 93s vs 74s (n=2) |
| Gemini 4 Neon | **98.0%** (101) | 26.5% (102) | +71.5 pp | 99.2% vs 62.1% | 186s vs 312s (n=26) |
| Gemini 4 Carbon | **39.6%** (101) | 3.0% (101) | +36.6 pp | 77.2% vs 38.2% | 494s vs 636s (n=2) |
| Gemini 4 Hydrogen | **79.4%** (102) | 34.3% (102) | +45.1 pp | 92.0% vs 67.3% | 138s vs 200s (n=29) |
| **Mean (9 models)** | **84.5%** | **59.6%** | **+24.9 pp** | **93.2% vs 73.0%** | — |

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
