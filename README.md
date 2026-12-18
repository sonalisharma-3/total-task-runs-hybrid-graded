# Agent Health Record vs. Baseline GUI — Hybrid FHIR-Grounded Neon Judge (Live)

Blinded **Hybrid FHIR-Grounded `gemini-4-neon` Judge** (requires real EHR/FHIR execution from `changes.json` + upstream FHIR/pytest evidence, while grading semantically without `order_parsimony`, `draft`-readback, or inbox-closure penalties).
- **Health-CUA:** `1590 / 2,700` graded
- **PhysicianBench:** `0 / 1,800` graded

## Health-CUA (1590 / 2,700 graded) — Hybrid FHIR-Grounded Neon Judge

| Model | AHR Pass % | GUI Pass % | Delta | Completion (AHR vs GUI) | Paired Passed Avg Sec (AHR vs GUI) |
| --- | ---: | ---: | ---: | :---: | :---: |
| Claude Opus 5.5 | **100.0%** (88) | 97.8% (89) | +2.2 pp | 100.0% vs 98.9% | 142s vs 131s (n=86) |
| Claude Sonnet | **95.5%** (88) | 96.6% (89) | -1.2 pp | 97.5% vs 97.5% | 71s vs 99s (n=82) |
| Claude Fable 5.2 | **98.9%** (88) | 95.5% (88) | +3.4 pp | 99.1% vs 98.7% | 139s vs 124s (n=84) |
| GPT 6.2 Astra | **88.6%** (88) | 88.8% (89) | -0.1 pp | 95.0% vs 94.7% | 46s vs 106s (n=71) |
| GPT 6.2 Sol | **87.5%** (88) | 89.8% (88) | -2.3 pp | 93.6% vs 91.5% | 48s vs 92s (n=70) |
| GPT 6.2 Luna | **72.7%** (88) | 3.4% (88) | +69.3 pp | 85.0% vs 8.4% | 93s vs 74s (n=2) |
| Gemini 4 Neon | **97.8%** (89) | 27.0% (89) | +70.8 pp | 99.1% vs 63.3% | 183s vs 300s (n=23) |
| Gemini 4 Carbon | **43.8%** (89) | 3.4% (88) | +40.4 pp | 80.3% vs 39.8% | 494s vs 636s (n=2) |
| Gemini 4 Hydrogen | **80.7%** (88) | 36.4% (88) | +44.3 pp | 93.0% vs 69.1% | 134s vs 189s (n=26) |
| **Mean (9 models)** | **85.0%** | **59.8%** | **+25.2 pp** | **93.6% vs 73.5%** | — |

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
