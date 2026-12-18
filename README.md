# Agent Health Record vs. Baseline GUI — Hybrid FHIR-Grounded Neon Judge (Live)

Blinded **Hybrid FHIR-Grounded `gemini-4-neon` Judge** (requires real EHR/FHIR execution from `changes.json` + upstream FHIR/pytest evidence, while grading semantically without `order_parsimony`, `draft`-readback, or inbox-closure penalties).
- **Health-CUA:** `2700 / 2,700` graded
- **PhysicianBench:** `1140 / 1,800` graded

## Health-CUA (2700 / 2,700 graded) — Hybrid FHIR-Grounded Neon Judge

| Model | AHR Pass % | GUI Pass % | Delta | Completion (AHR vs GUI) | Paired Passed Avg Sec (AHR vs GUI) |
| --- | ---: | ---: | ---: | :---: | :---: |
| Claude Opus 5.5 | **98.7%** | 96.7% | +2.0 pp | 99.7% vs 98.8% | 152s vs 150s (n=145) |
| Claude Sonnet | **94.0%** | 94.0% | +0.0 pp | 96.8% vs 97.2% | 75s vs 111s (n=135) |
| Claude Fable 5.2 | **97.3%** | 95.3% | +2.0 pp | 99.0% vs 98.8% | 145s vs 136s (n=142) |
| GPT 6.2 Astra | **86.0%** | 84.0% | +2.0 pp | 94.1% vs 93.0% | 47s vs 110s (n=114) |
| GPT 6.2 Sol | **85.3%** | 84.0% | +1.3 pp | 92.9% vs 87.2% | 48s vs 98s (n=109) |
| GPT 6.2 Luna | **67.3%** | 2.7% | +64.7 pp | 84.2% vs 8.8% | 91s vs 80s (n=3) |
| Gemini 4 Neon | **94.0%** | 24.0% | +70.0 pp | 98.3% vs 59.0% | 196s vs 327s (n=35) |
| Gemini 4 Carbon | **30.7%** | 2.7% | +28.0 pp | 69.8% vs 34.0% | 494s vs 636s (n=2) |
| Gemini 4 Hydrogen | **74.0%** | 30.0% | +44.0 pp | 91.2% vs 61.5% | 138s vs 204s (n=32) |
| **Mean (9 models)** | **80.8%** | **57.0%** | **+23.8 pp** | **91.8% vs 70.9%** | — |

## PhysicianBench (1140 / 1,800 graded) — Hybrid FHIR-Grounded Neon Judge

| Model | AHR Pass % | GUI Pass % | Delta | Completion (AHR vs GUI) | Paired Passed Avg Sec (AHR vs GUI) |
| --- | ---: | ---: | ---: | :---: | :---: |
| Claude Opus 5.5 | **92.1%** (63) | 88.9% (63) | +3.2 pp | 95.3% vs 94.2% | 196s vs 362s (n=53) |
| Claude Sonnet | **61.9%** (63) | 59.4% (64) | +2.5 pp | 77.0% vs 76.8% | 65s vs 141s (n=24) |
| Claude Fable 5.2 | **89.1%** (64) | 92.2% (64) | -3.1 pp | 96.4% vs 95.5% | 187s vs 273s (n=53) |
| GPT 6.2 Astra | **69.8%** (63) | 59.4% (64) | +10.5 pp | 85.7% vs 80.4% | 136s vs 133s (n=29) |
| GPT 6.2 Sol | **66.7%** (63) | 46.0% (63) | +20.6 pp | 86.7% vs 70.8% | 108s vs 127s (n=24) |
| GPT 6.2 Luna | **52.4%** (63) | 7.9% (63) | +44.4 pp | 75.7% vs 25.2% | 82s vs 65s (n=4) |
| Gemini 4 Neon | **60.3%** (63) | 18.8% (64) | +41.6 pp | 80.5% vs 59.6% | 455s vs 335s (n=9) |
| Gemini 4 Carbon | **56.2%** (64) | 6.3% (63) | +49.9 pp | 65.8% vs 25.8% | 543s vs 529s (n=3) |
| Gemini 4 Hydrogen | **87.3%** (63) | 19.0% (63) | +68.3 pp | 94.5% vs 54.1% | 452s vs 371s (n=12) |
| **Mean (9 models)** | **70.6%** | **44.2%** | **+26.4 pp** | **84.2% vs 64.7%** | — |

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
