# Agent Health Record vs. Baseline GUI — Hybrid FHIR-Grounded Neon Judge (Clean v2)

Blinded **Hybrid FHIR-Grounded `gemini-4-neon` Judge (v2)** — requires real EHR/FHIR execution from `changes.json` (Health-CUA) and executed EHR actions from `trace.jsonl` (PhysicianBench), while grading clinically and semantically without `order_parsimony`, `draft`-readback, `obligation_closed`, `documentation_content` regex, or brittle `pytest` string-match penalties.
- **Health-CUA:** `2,700 / 2,700` graded (includes `330` Dec 18 `dbe712c` Baseline GUI reruns; `216` Gemini GUI tasks — `116` Neon, `93` Hydrogen, `7` Carbon — remain pre-fix due to VM Gemini API `403`)
- **PhysicianBench:** `1,800 / 1,800` graded (includes `339` Dec 18 `dbe712c` Baseline GUI reruns incl. `35` Sol; `93` Neon GUI tasks remain pre-fix due to VM Gemini API `403`)
- **Internal 150:** `2,700 / 2,700` deterministic grader (including `cp04` ECG rhythm check)

## Health-CUA (2,700 / 2,700) — Hybrid FHIR-Grounded Neon Judge (v2)

| Model | AHR Pass % | GUI Pass % | Delta | Completion (AHR vs GUI) | Paired Passed Avg Sec (AHR vs GUI) |
| --- | ---: | ---: | ---: | :---: | :---: |
| Claude Opus 5.5 | **98.7%** | 96.7% | +2.0 pp | 99.7% vs 98.8% | 152s vs 150s (n=145) |
| Claude Sonnet | **95.3%** | 94.0% | +1.3 pp | 97.2% vs 97.0% | 75s vs 111s (n=137) |
| Claude Fable 5.2 | **97.3%** | 96.0% | +1.3 pp | 99.0% vs 98.9% | 145s vs 136s (n=143) |
| GPT 6.2 Astra | **98.0%** | 94.0% | +4.0 pp | 97.7% vs 96.8% | 48s vs 111s (n=140) |
| GPT 6.2 Sol | **94.0%** | 86.7% | +7.3 pp | 96.3% vs 89.7% | 48s vs 97s (n=122) |
| GPT 6.2 Luna | **72.0%** | 0.7% | +71.3 pp | 86.8% vs 2.3% | 129s vs 77s (n=1) |
| Gemini 4 Neon | **96.7%** | 33.3% | +63.3 pp | 99.0% vs 68.5% | 196s vs 324s (n=50) |
| Gemini 4 Carbon | **58.7%** | 53.3% | +5.3 pp | 78.7% vs 77.1% | 504s vs 565s (n=57) |
| Gemini 4 Hydrogen | **86.7%** | 52.7% | +34.0 pp | 94.2% vs 75.8% | 134s vs 185s (n=70) |
| **Mean (9 models)** | **88.6%** | **67.5%** | **+21.1 pp** | **94.3% vs 78.3%** | — |

## PhysicianBench (1,800 / 1,800) — Hybrid FHIR-Grounded Neon Judge (v2)

| Model | AHR Pass % | GUI Pass % | Delta | Completion (AHR vs GUI) | Paired Passed Avg Sec (AHR vs GUI) |
| --- | ---: | ---: | ---: | :---: | :---: |
| Claude Opus 5.5 | **98.0%** | 97.0% | +1.0 pp | 97.2% vs 96.2% | 201s vs 354s (n=95) |
| Claude Sonnet | **88.0%** | 78.0% | +10.0 pp | 90.4% vs 87.3% | 62s vs 133s (n=70) |
| Claude Fable 5.2 | **98.0%** | 98.0% | +0.0 pp | 98.7% vs 96.7% | 189s vs 269s (n=97) |
| GPT 6.2 Astra | **94.0%** | 87.0% | +7.0 pp | 94.7% vs 93.2% | 114s vs 152s (n=86) |
| GPT 6.2 Sol | **93.0%** | 86.0% | +7.0 pp | 94.7% vs 91.0% | 120s vs 155s (n=83) |
| GPT 6.2 Luna | **76.0%** | 1.0% | +75.0 pp | 86.5% vs 6.7% | 59s vs 85s (n=1) |
| Gemini 4 Neon | **74.0%** | 65.0% | +9.0 pp | 84.7% vs 84.8% | 455s vs 345s (n=48) |
| Gemini 4 Carbon | **70.0%** | 24.0% | +46.0 pp | 78.6% vs 54.0% | 515s vs 667s (n=20) |
| Gemini 4 Hydrogen | **93.0%** | 73.0% | +20.0 pp | 96.6% vs 88.0% | 377s vs 234s (n=69) |
| **Mean (9 models)** | **87.1%** | **67.7%** | **+19.4 pp** | **91.4% vs 77.5%** | — |

## Internal 150 (2,700 / 2,700) — Deterministic Grader

| Model | AHR Pass % | GUI Pass % | Delta | Completion (AHR vs GUI) | Paired Passed Avg Sec (AHR vs GUI) |
| --- | ---: | ---: | ---: | :---: | :---: |
| Claude Opus 5.5 | **94.0%** | 66.0% | +28.0 pp | 96.7% vs 77.4% | 24s vs 227s (n=99) |
| Claude Sonnet | **86.7%** | 62.0% | +24.7 pp | 93.6% vs 76.1% | 16s vs 189s (n=88) |
| Claude Fable 5.2 | **92.0%** | 71.3% | +20.7 pp | 96.2% vs 79.2% | 24s vs 250s (n=103) |
| GPT 6.2 Astra | **89.3%** | 54.7% | +34.7 pp | 95.0% vs 64.8% | 34s vs 182s (n=81) |
| GPT 6.2 Sol | **88.0%** | 60.0% | +28.0 pp | 94.6% vs 70.7% | 30s vs 102s (n=87) |
| GPT 6.2 Luna | **82.0%** | 25.3% | +56.7 pp | 92.2% vs 41.2% | 34s vs 151s (n=35) |
| Gemini 4 Neon | **94.0%** | 80.7% | +13.3 pp | 96.9% vs 88.6% | 95s vs 367s (n=121) |
| Gemini 4 Carbon | **89.3%** | 82.7% | +6.7 pp | 91.2% vs 84.3% | 209s vs 537s (n=121) |
| Gemini 4 Hydrogen | **92.0%** | 80.7% | +11.3 pp | 95.4% vs 90.2% | 71s vs 269s (n=118) |
| **Mean (9 models)** | **89.7%** | **64.8%** | **+24.9 pp** | **94.6% vs 74.7%** | — |
