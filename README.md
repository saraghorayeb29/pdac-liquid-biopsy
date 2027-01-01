# pdac-liquid-biopsy

Cross-validated biomarker panel analysis combining circulating tumour DNA (ctDNA) and protein markers for early pancreatic cancer detection, built on public patient data from Cohen et al. (2017).

This repository implements an MEng research proposal from Imperial College London on a held-out split, comparing a combined ctDNA-and-protein panel against single-modality baselines.

## Method and scope

Feature selection runs strictly inside the training split and final evaluation runs on held-out patients to avoid leakage.

On the public cohort, the combined panel detects more pancreatic cancer cases than ctDNA or protein markers alone, though the margin over proteins is modest and requires a larger cohort to confirm. Because the control group consists of healthy donors rather than patients with benign conditions such as pancreatitis, clinical specificity remains untested.

Full experimental details, comparisons, and limitations live in [docs/STUDY.md](docs/STUDY.md).

## Run locally

```bash
pip install -e .
pdac-panel fetch    # downloads the public dataset
pdac-panel run      # runs the panel comparison (~1 min)
```

If automatic download fails, save Datasets S1 and S2 from the [PNAS paper](https://doi.org/10.1073/pnas.1704961114) into `data/raw/`.
