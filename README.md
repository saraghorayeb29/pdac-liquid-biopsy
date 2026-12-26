# Liquid biopsy panels for pancreatic cancer

In 2022, during my MEng at Imperial College London, I wrote a research proposal on finding pancreatic cancer early from a blood test. It was only a plan. This repository runs it on public data.

The idea was that combining tumour DNA with protein markers should detect the cancer better than either one alone.

## Result

I used data from 221 patients and 182 healthy people (Cohen et al., 2017), and kept a third of them aside for the final test.

| Panel | Patients detected | Healthy people flagged | AUC |
|---|---|---|---|
| DNA and proteins (KRAS, CA19-9, CEA, HGF, OPN) | 63 of 74 | 3 of 61 | 0.94 |
| Best panel with proteins only | 52 of 74 | 3 of 61 | 0.91 |
| Best panel with DNA only | 30 of 74 | 1 of 61 | 0.75 |

The combined panel found the most patients, which supports the idea. The gain in AUC over proteins alone is small, and its 95% interval includes zero, so it needs a larger group to confirm. The comparison group is also healthy people, and telling cancer apart from pancreatitis or cysts would be harder.

## Run it

```bash
pip install -e .
pdac-panel fetch    # downloads the public data
pdac-panel run      # about one minute
```

If the download fails, get Datasets S1 and S2 from the [paper](https://doi.org/10.1073/pnas.1704961114) and put them in `data/raw/`.

[Methods, all the comparisons and the limits](docs/STUDY.md).
