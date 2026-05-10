# iEnhancer-Hybrid

This repository contains the files associated with the manuscript:

**An Optimized Dual-Branch Method for DNA Enhancer Identification Based on Pretrained Models and Multi-Scale Local Regulatory Motif Extraction**

## Repository contents

```text
iEnhancer-Hybrid/
├── data/
├── transformer/
└── STREME-discovered motifs and their Tomtom matches against the JASPAR 2024 vertebrate CORE collection/
```

## Directory description

**data/**  
Contains the processed iEnhancer-2L benchmark files used in this study.

**transformer/**  
Contains the implementation of the iEnhancer-Hybrid model based on DNABERT-2 and the multi-scale dilated convolution module.

**STREME-discovered motifs and their Tomtom matches against the JASPAR 2024 vertebrate CORE collection/**  
Contains the supplementary motif-interpretation files, including STREME-discovered motifs and their Tomtom matches against the JASPAR 2024 vertebrate CORE collection.

## Dataset

The benchmark data used in this study were derived from the publicly available iEnhancer-2L dataset. The original training and independent test split was retained. Strong and weak enhancers were merged into a single positive class for the binary enhancer-identification task.

## Citation

If you use this repository, please cite the associated manuscript and the original iEnhancer-2L benchmark.
