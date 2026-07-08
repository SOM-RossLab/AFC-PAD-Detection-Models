# Peripheral Arterial Disease Detection — XGBoost Model

This repository contains the trained model, hyperparameters, and validation results accompanying:

> **[Paper title]**  
> [Authors] — *[Journal]*, [Year]. DOI: [DOI]

---

## Overview

We developed an XGBoost-based model for detecting undiagnosed peripheral arterial disease (PAD) from structured electronic health record (EHR) data. The model identifies patients likely to have PAD using routine clinical data — demographics, comorbidities, laboratory values, and medication records — without requiring imaging or specialist referral.

The model was trained on a 1:1 case-control cohort drawn from the American Family Cohort (AFC; n = 37,846) and validated internally (AFC validation, n = 162,781; AUC = 0.82) and externally on an independent cohort from the University of California San Diego (n = 246,938; AUC = 0.79).

---

## Repository Contents

```
pad_ai/
├── model/
│   └── afc_xgboost_model.json        Trained model weights (XGBoost 2.x JSON format)
├── results/
│   ├── model_hyperparameters.csv     Optuna-optimised hyperparameters + search space
│   └── model_validation_performance.csv  AUROC and operating-point metrics
├── supplemental_tables.docx          Full supplementary tables from the paper
├── notebooks/
│   └── example_inference.ipynb       End-to-end inference demo with mock data
├── requirements.txt
└── LICENSE
```

---

## Quick Start

Requires **Python 3.9+**.

```bash
pip install -r requirements.txt
jupyter notebook notebooks/example_inference.ipynb
```

The notebook generates a representative synthetic dataset and runs the model end-to-end — no patient data required.

---

## Data Availability

The training and validation datasets contain protected health information (PHI) and cannot be shared publicly. For more details about the American Family Cohort database, see Balraj et al. (2023) and Nriagu et al. (2025) below. Researchers interested in the UCSD validation cohort should contact [corresponding author email].

---

## Cite As

If you use this model or code, please cite the paper describing this work:

```bibtex
@article{[citekey],
  title   = {[Paper title]},
  author  = {[Authors]},
  journal = {[Journal]},
  year    = {[Year]},
  doi     = {[DOI]}
}
```

**American Family Cohort references:**

```bibtex
@misc{balraj2023americanfamilycohortdata,
  title         = {American Family Cohort, a data resource description},
  author        = {Deepa Balraj and Ayin Vala and Shiying Hao and Melanie Philofsky and
                   Anna Tsvetkova and Elena Trach and Shravani Priya Narra and Oleg Zhuk and
                   Mary Shamkhorskaya and Jim Singer and Joseph Mesterhazy and Somalee Datta and
                   Isabella Chu and David Rehkopf},
  year          = {2023},
  eprint        = {2309.13175},
  archivePrefix = {arXiv},
  primaryClass  = {cs.IR},
  url           = {https://arxiv.org/abs/2309.13175}
}

@article{nriagu2025pad,
  author  = {Nriagu, VC and Hao, S and Kamdar, NS and Fukaya, E and Wang, X and
             Kallis, K and Rehkopf, DH and Ross, EG},
  title   = {Peripheral Artery Disease in US Primary Care Practices: A Retrospective
             EHR-Based Analysis from 2018 to 2022},
  journal = {Journal of General Internal Medicine},
  year    = {2025},
  doi     = {10.1007/s11606-025-10050-6},
  pmid    = {41361044}
}
```

---

## License

This code is released under the MIT License. See [LICENSE](LICENSE) for details.
