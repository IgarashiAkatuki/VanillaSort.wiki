# Paper results and figures

**English** | [简体中文](https://github.com/IgarashiAkatuki/VanillaSort/wiki/%E8%AE%BA%E6%96%87%E7%BB%93%E6%9E%9C%E4%B8%8E%E5%9B%BE%E8%A1%A8) · [Wiki home](https://github.com/IgarashiAkatuki/VanillaSort/wiki/English-Wiki)

Zishuo Feng and Feng Cao, **Spike Sorting with VanillaSort** (2026). [bioRxiv / DOI](https://doi.org/10.64898/2026.09.18.752552) · [arXiv HTML](https://arxiv.org/html/2609.22322v1) · [arXiv PDF](https://arxiv.org/pdf/2609.22322).

## Experimental setup

| Item | Paper setting |
| --- | --- |
| Training / validation | Six IBL mouse-cortex recordings for training, two for validation; 1,800 seconds per recording; Kilosort pseudo-labels. |
| Evaluation | Hybrid Janelia Static and Drift from SpikeForest; nine recordings in each subset. |
| Evaluated units | Ground-truth SNR ≥ 3. |
| Event matching | ±6 samples. |
| Hardware | NVIDIA RTX PRO 6000. |
| Hyperparameters | Selected on the IBL split; early stopping by validation AUPRC. |
| GMM size | Approximately estimated local unit count + 6. |
| Reporting | Mean ± standard error of the mean (SEM) across recordings. |

Accuracy = TP / (TP + FP + FN), recall = TP / (TP + FN), and precision = TP / (TP + FP). TP counts matched events, FP unmatched predictions, and FN missed ground-truth events.

## Figure 1 — Architecture

![Figure 1. VanillaSort architecture](https://raw.githubusercontent.com/wiki/IgarashiAkatuki/VanillaSort/assets/figure-1-architecture.png)

VanillaDet supplies event times and confidence scores. HuiduRep embeddings and relative-amplitude features feed the GMM, then template-guided reassignment refines neuronal assignments. [Architecture and methods](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Methods) describes each stage.

## Figure 2 — Training supervision

![Figure 2. VanillaDet training supervision](https://raw.githubusercontent.com/wiki/IgarashiAkatuki/VanillaSort/assets/figure-2-training-supervision.png)

The four-channel example shows positive, off-patch, and low-QC events. Gaussian targets span ±2 samples around positive events; the loss ignores ±4 samples around uncertain annotations.

## Table 1 — Detection

| Subset | Metric | Threshold | SimSort | VanillaDet |
| --- | --- | ---: | ---: | ---: |
| Static | Accuracy | 0.61 ± 0.03 | 0.72 ± 0.03 | **0.74 ± 0.02** |
| Static | Recall | 0.71 ± 0.02 | 0.84 ± 0.02 | **0.86 ± 0.02** |
| Static | Precision | 0.81 ± 0.02 | 0.82 ± 0.02 | **0.85 ± 0.01** |
| Drift | Accuracy | 0.60 ± 0.03 | 0.68 ± 0.03 | **0.71 ± 0.02** |
| Drift | Recall | 0.70 ± 0.03 | 0.82 ± 0.02 | **0.83 ± 0.02** |
| Drift | Precision | 0.80 ± 0.02 | 0.81 ± 0.02 | **0.84 ± 0.01** |

The threshold baseline uses the best threshold from a grid search. VanillaDet reaches accuracy 0.74 on Static and 0.71 on Drift, improving over SimSort by two and three percentage points, respectively. Bold values mark the best result in each row.

## Figure 3 — Detection example

![Figure 3. VanillaDet event scores and gating](https://raw.githubusercontent.com/wiki/IgarashiAkatuki/VanillaSort/assets/figure-3-detection-example.png)

This 50 ms example uses a candidate threshold of 0.04, direct acceptance at 0.25, strongest-channel SNR ≥ 3, and another-channel SNR ≥ 2. The upper panel shows raw traces; the lower panel shows sigmoid scores on a logarithmic scale and marks TP, FP, FN, and gate-rejected candidates. Current package profile values are listed in [Configuration](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Configuration).

## Table 2 — Complete sorting pipeline

### Hybrid Janelia Static

| Method | Accuracy | Recall | Precision |
| --- | ---: | ---: | ---: |
| HerdingSpikes2 | 0.35 ± 0.01 | 0.44 ± 0.02 | 0.53 ± 0.01 |
| IronClust | 0.57 ± 0.04 | **0.81 ± 0.01** | 0.60 ± 0.04 |
| JRClust | 0.47 ± 0.04 | 0.63 ± 0.02 | 0.59 ± 0.03 |
| KiloSort | 0.60 ± 0.02 | 0.65 ± 0.02 | 0.72 ± 0.02 |
| KiloSort2 | 0.39 ± 0.03 | 0.37 ± 0.03 | 0.51 ± 0.03 |
| KiloSort4 | 0.40 ± 0.03 | 0.45 ± 0.03 | 0.52 ± 0.05 |
| MountainSort4 | 0.59 ± 0.02 | 0.73 ± 0.01 | 0.74 ± 0.03 |
| MountainSort5 | 0.40 ± 0.06 | 0.50 ± 0.05 | 0.52 ± 0.08 |
| SpykingCircus | 0.57 ± 0.01 | 0.63 ± 0.01 | 0.75 ± 0.03 |
| Tridesclous | 0.54 ± 0.03 | 0.66 ± 0.02 | 0.59 ± 0.04 |
| SimSort | 0.62 ± 0.04 | 0.68 ± 0.04 | 0.77 ± 0.03 |
| **HuiduRep without DAE** | 0.69 ± 0.02 | 0.72 ± 0.02 | 0.87 ± 0.01 |
| ↳ + VanillaDet | 0.70 ± 0.02\* | 0.73 ± 0.02\* | 0.87 ± 0.01 |
| ↳ + Amplitude features | 0.71 ± 0.02\* | 0.74 ± 0.02\* | 0.87 ± 0.01 |
| ↳ **+ Guided reassignment (VanillaSort)** | **0.73 ± 0.02**\* | 0.76 ± 0.01\* | **0.88 ± 0.01**\* |
| **HuiduRep with DAE** | 0.70 ± 0.02 | 0.75 ± 0.02 | 0.85 ± 0.01 |
| ↳ + VanillaDet | 0.71 ± 0.02\* | 0.75 ± 0.01 | 0.86 ± 0.01 |
| ↳ + Amplitude features | 0.71 ± 0.02\* | 0.75 ± 0.02 | 0.86 ± 0.01\* |
| ↳ **+ Guided reassignment (VanillaSort)** | **0.73 ± 0.01**\* | 0.77 ± 0.01\* | 0.87 ± 0.01\* |

### Hybrid Janelia Drift

| Method | Accuracy | Recall | Precision |
| --- | ---: | ---: | ---: |
| HerdingSpikes2 | 0.29 ± 0.01 | 0.37 ± 0.02 | 0.48 ± 0.02 |
| IronClust | 0.54 ± 0.03 | **0.71 ± 0.02** | 0.65 ± 0.03 |
| JRClust | 0.35 ± 0.03 | 0.48 ± 0.03 | 0.57 ± 0.02 |
| KiloSort | 0.51 ± 0.02 | 0.62 ± 0.01 | 0.72 ± 0.03 |
| KiloSort2 | 0.30 ± 0.02 | 0.31 ± 0.02 | 0.57 ± 0.04 |
| KiloSort4 | 0.34 ± 0.02 | 0.35 ± 0.02 | 0.61 ± 0.03 |
| MountainSort4 | 0.36 ± 0.02 | 0.57 ± 0.02 | 0.61 ± 0.03 |
| MountainSort5 | 0.33 ± 0.04 | 0.40 ± 0.03 | 0.64 ± 0.05 |
| SpykingCircus | 0.48 ± 0.02 | 0.55 ± 0.02 | 0.68 ± 0.03 |
| Tridesclous | 0.37 ± 0.02 | 0.52 ± 0.03 | 0.55 ± 0.04 |
| SimSort | 0.56 ± 0.03 | 0.63 ± 0.03 | 0.69 ± 0.03 |
| **HuiduRep without DAE** | 0.56 ± 0.02 | 0.61 ± 0.02 | 0.83 ± 0.01 |
| ↳ + VanillaDet | 0.57 ± 0.02\* | 0.63 ± 0.02\* | 0.83 ± 0.02 |
| ↳ + Amplitude features | 0.59 ± 0.02\* | 0.63 ± 0.02\* | 0.84 ± 0.02\* |
| ↳ **+ Guided reassignment (VanillaSort)** | 0.61 ± 0.02\* | 0.65 ± 0.02\* | **0.85 ± 0.02**\* |
| **HuiduRep with DAE** | 0.60 ± 0.02 | 0.65 ± 0.02 | 0.83 ± 0.01 |
| ↳ + VanillaDet | 0.61 ± 0.02\* | 0.66 ± 0.01\* | 0.83 ± 0.02 |
| ↳ + Amplitude features | 0.62 ± 0.02\* | 0.66 ± 0.02\* | 0.83 ± 0.02 |
| ↳ **+ Guided reassignment (VanillaSort)** | **0.64 ± 0.02**\* | 0.68 ± 0.01\* | **0.85 ± 0.01**\* |

DAE means denoising autoencoder. Within each HuiduRep block, additions are cumulative: VanillaDet, amplitude features, then guided reassignment. An asterisk marks a significant improvement over the corresponding HuiduRep baseline using a paired Wilcoxon test on recording scores (*p* < 0.05). Bold values reproduce the paper's best-column markings. Other-sorter results come from SpikeForest or the original publications cited in the paper.

VanillaSort improves accuracy over the corresponding HuiduRep baselines by 3–4 percentage points on Static and 4–5 points on Drift. Guided reassignment contributes two percentage points in each subset for both DAE settings.

## Table 3 — VanillaDet ablations

| Factor | Setting | Accuracy | Recall | Precision |
| --- | --- | ---: | ---: | ---: |
| Bag loss weight | 0 | 0.716 ± 0.012 | 0.844 ± 0.013 | 0.824 ± 0.008 |
| Bag loss weight | **0.03**\* | 0.725 ± 0.012 | 0.843 ± 0.013 | 0.840 ± 0.008 |
| Bag loss weight | 0.06 | 0.719 ± 0.012 | 0.843 ± 0.013 | 0.830 ± 0.008 |
| Bag loss weight | 0.09 | 0.706 ± 0.013 | 0.842 ± 0.013 | 0.812 ± 0.009 |
| Uncertain mask | Off | 0.665 ± 0.011 | 0.843 ± 0.013 | 0.760 ± 0.008 |
| Uncertain mask | ±2 | 0.616 ± 0.008 | 0.853 ± 0.013 | 0.690 ± 0.008 |
| Uncertain mask | **±4**\* | 0.725 ± 0.012 | 0.843 ± 0.013 | 0.840 ± 0.008 |
| Uncertain mask | ±8 | 0.660 ± 0.010 | 0.842 ± 0.014 | 0.754 ± 0.008 |
| Gaussian label | Hard | 0.704 ± 0.013 | 0.844 ± 0.013 | 0.809 ± 0.009 |
| Gaussian label | ±1 | 0.688 ± 0.013 | 0.843 ± 0.013 | 0.788 ± 0.009 |
| Gaussian label | **±2**\* | 0.725 ± 0.012 | 0.843 ± 0.013 | 0.840 ± 0.008 |
| Gaussian label | ±4 | 0.623 ± 0.012 | 0.858 ± 0.011 | 0.693 ± 0.010 |

Each factor varies with the other settings held fixed. Asterisks identify the default settings in this table. `Hard` is a single-point label; `Off` disables the uncertainty mask. The default configuration uses bag-loss weight 0.03, mask radius four samples, and Gaussian-target radius two samples, yielding accuracy 0.725 ± 0.012 and precision 0.840 ± 0.008.

## Source material

Figures 1–3 and Tables 1–3 follow the paper. Figures are stored in the Wiki repository under `assets/`; tables retain the reported means, SEMs, cumulative stages, and significance marks. The [repository citation](https://github.com/IgarashiAkatuki/VanillaSort#citation) provides BibTeX. [Runtime measurements](https://github.com/IgarashiAkatuki/VanillaSort/wiki/Performance) document the package's CPU implementation work.
