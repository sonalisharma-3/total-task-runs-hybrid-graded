# Agent Health Record vs. Baseline GUI — Hybrid FHIR-Grounded Neon Judge (Live)

Blinded **Hybrid FHIR-Grounded `gemini-4-neon` Judge** (requires real EHR/FHIR execution from `changes.json` + upstream FHIR/pytest evidence, while grading semantically without `order_parsimony`, `draft`-readback, or inbox-closure penalties).
- **Health-CUA:** `2580 / 2,700` graded
- **PhysicianBench:** `0 / 1,800` graded

## Health-CUA (2580 / 2,700 graded) — Hybrid FHIR-Grounded Neon Judge

| Model | AHR Pass % | GUI Pass % | Delta | Completion (AHR vs GUI) | Paired Passed Avg Sec (AHR vs GUI) |
| --- | ---: | ---: | ---: | :---: | :---: |
| Claude Opus 5.5 | **99.3%** (143) | 97.2% (143) | +2.1 pp | 99.8% vs 98.8% | 150s vs 147s (n=139) |
| Claude Sonnet | **94.4%** (143) | 95.1% (143) | -0.7 pp | 96.8% vs 97.3% | 75s vs 109s (n=130) |
| Claude Fable 5.2 | **97.9%** (143) | 95.1% (144) | +2.8 pp | 99.1% vs 98.7% | 143s vs 133s (n=136) |
| GPT 6.2 Astra | **87.4%** (143) | 84.0% (144) | +3.4 pp | 94.6% vs 92.8% | 47s vs 108s (n=110) |
| GPT 6.2 Sol | **85.3%** (143) | 86.0% (143) | -0.7 pp | 93.1% vs 88.9% | 48s vs 97s (n=107) |
| GPT 6.2 Luna | **69.2%** (143) | 2.8% (143) | +66.4 pp | 84.7% vs 8.6% | 91s vs 80s (n=3) |
| Gemini 4 Neon | **95.1%** (144) | 25.2% (143) | +70.0 pp | 98.5% vs 60.4% | 196s vs 327s (n=35) |
| Gemini 4 Carbon | **31.9%** (144) | 2.8% (144) | +29.2 pp | 71.0% vs 34.6% | 494s vs 636s (n=2) |
| Gemini 4 Hydrogen | **75.0%** (144) | 31.5% (143) | +43.5 pp | 91.4% vs 63.3% | 138s vs 204s (n=32) |
| **Mean (9 models)** | **81.7%** | **57.7%** | **+24.0 pp** | **92.1% vs 71.5%** | — |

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
