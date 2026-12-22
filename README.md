# NoduleBN — Cost-Sensitive Decision Agent for Lung Nodule Malignancy

[![Live demo](https://img.shields.io/badge/Live%20demo-nodulebn--demo.vercel.app-0e312e)](https://nodulebn-demo.vercel.app)
[![Dataset](https://img.shields.io/badge/Data-LIDC--IDRI-lightgrey)](https://www.cancerimagingarchive.net/collection/lidc-idri/)
[![License](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)

**BİL4111 Artificial Intelligence — Term Project**
Dokuz Eylül University, Faculty of Science, Department of Computer Science, İzmir, Turkey
Fall 2026 · Instructor: Prof. Dr. Sabri Erdem

**Team:** Bertuğ Taş, Emre Özdemir

> **Research prototype — not a clinical decision tool.** Costs are modelling assumptions; there is no external validation.

![Decision map from the interactive demo: probability of malignancy against the cost of a missed cancer](assets/demo-decision-map.png)

---

## Overview

NoduleBN is a utility-based agent (Russell & Norvig, *AIMA*) that decides what to do with a lung nodule on CT:

1. A **3D CNN** reads a 48×48×48 mm nodule-centred CT patch and predicts seven radiological findings (subtlety, calcification, sphericity, margin, lobulation, spiculation, texture) plus a malignancy score.
2. A **Bayesian network** turns these findings into a probability of malignancy *p*.
3. The agent picks the action with the **lowest expected loss**:
   - call it **benign**,
   - call it **malignant**,
   - **ask** for one more finding (value of information), or
   - **refer** to an expert.

Default costs: missed cancer c_FN = 10, false alarm c_FP = 1, referral c_h = 0.4, question c_q = 0.05. With these costs the rule is *p* < 0.04 → benign, *p* > 0.60 → malignant, otherwise refer.

The contribution is not the image model itself but the step from image-derived findings to a cost-aware decision, compared honestly against simple baselines.

---

## Agents

| Agent | Description |
|-------|-------------|
| A0 | Always refer (reference) |
| A1 | Simple reflex: threshold on CNN malignancy output |
| A2 | Model-based: CNN findings + Bayesian network, no questions |
| A3 | Utility-based: A2 + one-step value of information |
| A4 | Utility-based: A3 + expectimax over up to 3 questions |
| A5 | Bayesian network on the true (reader) findings — a reference, **not** an upper bound |
| A6 | Fixed size rule (< 6 mm benign, 6–8 mm refer, ≥ 8 mm malignant) |
| A7 | Diameter-only logistic regression |

---

## Key Results

Evaluation on LIDC-IDRI: 1,093 nodules, 582 patients, 3,394 leave-one-reader-out episodes; patient-level 5-fold cross-validation; patient-level bootstrap (1,000 resamples, seed 0). Label: mean of the other readers' malignancy > 3. Mean loss per episode, lower is better; default costs.

| Agent | Mean loss [95% CI] | FN | FP | Referral |
|-------|-------------------|----|----|----------|
| A0 Always refer | 0.4000 | 0 | 0 | 100.0% |
| A1 CNN threshold | 0.4425 [0.384–0.510] | 48 | 1022 | 0.0% |
| **A2 CNN + BN** | **0.3264 [0.314–0.340]** | **0** | **83** | **75.5%** |
| A3 One-step VOI | 0.3264 [0.314–0.340] | 0 | 83 | 75.5% |
| A4 3-step expectimax | 0.3264 [0.314–0.340] | 0 | 83 | 75.5% |
| A5 True findings (reference) | 0.2938 [0.266–0.330] | 16 | 188 | 47.8% |
| A6 Fixed size rule | 0.6662 [0.550–0.791] | 172 | 209 | 24.5% |
| A7 Diameter only | 0.3065 [0.287–0.329] | 3 | 173 | 61.7% |

What we showed and what we could not:

- A2 has clearly lower loss than the CNN threshold (A2 − A1 = −0.116) and the fixed size rule (A2 − A6 = −0.340).
- A2 is **not distinguishable** from the diameter-only model: A2 − A7 = +0.020 [−0.0004, +0.038].
- FN = 0 is a design consequence, not an achievement: at these costs A2 never says "benign" and refers 75.5% of cases.
- At the default question cost A3 and A4 almost never ask, so they equal A2. Asking helps only when questions are cheap (c_q = 0.01).
- Calibration of the A2 posterior (972 labelled nodules, 539 patients): AUC 0.893 [0.871–0.913], Brier 0.140, ECE 0.091.

---

## Interactive Demo

**Live:** [nodulebn-demo.vercel.app](https://nodulebn-demo.vercel.app) (interface in Turkish)

The demo is one self-contained page, `demo/index.html`, that also opens locally in any browser; internet is only used for web fonts. It shows recorded project outputs and does not run the model.

- **Decision map** — seven real cases placed by probability of malignancy; three cost sliders move the boundaries between *benign*, *refer* and *malignant*.
- **Case details** — value of asking each finding, "what if one finding changed", recorded agent decisions, and the true label on request.
- **Results** — agents A0–A7 and single-reader references, by mean loss and referral rate, with confidence intervals.
- **Referral trade-off and cost map** — how referral, FN and FP move with c_h and c_FN, and which agent has the lowest loss.
- **Sensor degradation** — simulated corruption of the CNN findings.
- **Limits** — what the project did and did not show.

![Mean loss with confidence intervals against referral rate, and the results table](assets/demo-results.png)

![Referral trade-off and lowest-loss agent by cost setting](assets/demo-costs.png)

---

## Repository Structure

```
NoduleBN/
├── demo/
│   ├── index.html      # Interactive results demo (single file)
│   └── og.png          # Link preview image
├── assets/             # Screenshots used in this README
├── LICENSE
└── README.md
```

> Training and evaluation code is not included in this repository.

---

## Data

Raw imaging data is **not** included. Obtain it from the original sources under their own terms:

- **LIDC-IDRI** (CC BY 3.0) — Armato III, S. G. et al. (2015). The Cancer Imaging Archive. [doi:10.7937/K9/TCIA.2015.LO9QL9SX](https://doi.org/10.7937/K9/TCIA.2015.LO9QL9SX)
- **LUNA16** (CC BY 4.0) — Setio, A. A. A. et al. (2017). *Medical Image Analysis*, 42, 1–13.

The data is de-identified by TCIA; no patient data was collected in this project.

---

## Limitations

- Diameter comes from human annotation (LUNA16 matching), so the A2–A7 comparison is not fully fair.
- 24 of 1,176 CT patches are entirely empty (−1000 HU; 19 nodules, 71 episodes, 11 patients). The cause is unverified and it was not fixed because results were frozen; excluding them does not change the ranking (A2 0.328, A7 0.305).
- Single dataset, no external validation. Costs are assumptions.

---

## License

Code and documentation: [MIT](LICENSE). Datasets remain under their original licenses.
