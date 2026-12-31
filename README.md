# Liquid biopsy panels for pancreatic cancer

In 2022, during my MEng at Imperial College London, I wrote a research proposal on finding pancreatic cancer early from a blood test. It was only a plan. This repository runs it on public data.

The idea was that combining tumour DNA with protein markers should detect the cancer better than either one alone.

## Approach

I used public data from patients with pancreatic cancer and healthy people (Cohen et al., 2017). I selected the markers on one part of the data and kept the rest aside for the final test, so the panel was evaluated on people it had not been fitted to. I then compared the combined panel with the best panels that use only DNA or only proteins.

## What I learned

The combined panel detected more patients than either type of marker alone, which supports the idea. The improvement over proteins was small and needs a larger group to confirm. The comparison is also with healthy people, whereas in the clinic the harder problem is to distinguish cancer from conditions such as pancreatitis.

## Run it

```bash
pip install -e .
pdac-panel fetch    # downloads the public data
pdac-panel run      # about one minute
```

If the download fails, get Datasets S1 and S2 from the [paper](https://doi.org/10.1073/pnas.1704961114) and put them in `data/raw/`.

[Methods, all the comparisons and the limits](docs/STUDY.md).
