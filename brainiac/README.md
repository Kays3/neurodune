# BrainIAC in Parkinson’s structural MRI

This pilot evaluated frozen BrainIAC features from 33 T1 scans in OpenNeuro ds005892. The target was mild cognitive impairment among participants with Parkinson’s disease. Fifteen had mild cognitive impairment and 18 were classified as cognitively normal.

| Predictors | Out-of-fold AUROC | Balanced accuracy |
| --- | ---: | ---: |
| Age and sex | 0.533 | 0.628 |
| BrainIAC MRI features | 0.659 | 0.606 |
| Age, sex and MRI features | 0.604 | 0.606 |

Each participant contributed one held-out prediction in stratified five-fold evaluation. The three MRI principal components, scaling and logistic regression were fitted within training folds. MRI-only AUROC varied from 0.500 to 0.667 across 50 partitions of the same participants. Registration and template masking left residual orbital tissue in some scans. External validation is needed before interpreting these scores as evidence of diagnostic performance. [Aggregate metrics](results/metrics.json) · [Partition sensitivity](results/auc-by-split.csv)

![Receiver operating characteristic curves for the three models](results/roc.png)

## Reproduce

Use Python 3.11 and the authors’ BrainIAC environment, including MONAI 1.3.2. The pilot additionally uses SimpleITK, Nilearn, nibabel, scikit-learn, pandas and matplotlib. Set BRAINIAC_SRC to the src directory of the pinned upstream checkout and BRAINIAC_CHECKPOINT to the downloaded BrainIAC.ckpt. The recorded weight SHA-256 is f22bdbcae26823a9d9e8aee883c6f24386ba4617339c12269848b6666cc62693. Run these commands from this directory.

```sh
python fetch.py
python prepare.py
PYTHONPATH="$BRAINIAC_SRC" python evaluate.py "$BRAINIAC_CHECKPOINT"
```

The fetcher downloads public scans into data/. Evaluation writes individual scores and an axial quality-review sheet locally. The reference dataset release is [OpenNeuro v1.0.0](https://doi.org/10.18112/openneuro.ds005892.v1.0.0). The fetcher reads the live OpenNeuro S3 mirror. Use the versioned dataset for a frozen input cohort.

[BrainIAC source, license and checkpoint instructions](https://github.com/AIM-KannLab/BrainIAC/tree/ba60f45bed832ee0e5683c678caeaeefe2072f0d) · [Original pilot](https://github.com/Kays3/geneformer-vs-brainiac/tree/40f3816d8381e0dab2c7194fc86cce1f4a71751f/parkinsons-mri-pilot)
