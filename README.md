# CTMF-Net: Supplementary Materials

This repository contains the supplementary materials and experimental analysis resources for:

**CTMF-Net: Token-Preserving Fusion for Continuous Multimodal Activity Recognition**

## Repository Structure

- `supplementary/`: Official supplementary document.
- `source/`: LaTeX source files for the supplementary document.
- `data/`: Summary-level experimental results reported in the paper and supplementary material.
- `scripts/`: Utility scripts for statistical analysis and figure generation.
- `figures/`: Diagnostic figures generated from the reported experimental summaries.

## Supplementary Contents

The supplementary document provides additional information on:

1. Protocol and encoder selection.
2. Unimodal continuous validation.
3. Fusion configurations and component ablations.
4. Modality perturbation and missing-stream analysis.
5. Camera-holdout recording-level results.
6. Design comparison with related approaches.

## Data Description

The CSV files contain summary-level experimental results from the MMAct benchmark.

They include encoder benchmark results, validation splits, fusion ablations, modality combinations, robustness evaluations, and Camera 4 recording-level summaries.

These files do not contain raw participant recordings or reconstructed model predictions.

## Analysis Scripts

- `derive_metrics.py`: Computes descriptive statistics and configuration comparisons from the reported summary tables.
- `plot_diagnostics.py`: Generates the Camera 4 recording-level diagnostic figure.

## Reproducibility Scope

The provided scripts operate on reported summary-level data. They support statistical verification and visualization of the reported results.

They do not train CTMF-Net, reconstruct model predictions, or independently reproduce the original experiments.

## Citation

Please cite the associated paper when using this material.

**Paper:** CTMF-Net: Token-Preserving Fusion for Continuous Multimodal Activity Recognition.

**Authors:** Nguyen Quang Vinh, Nguyen Van Nhan, and Trung-Hieu Le.

## Contact

For questions regarding the supplementary material, please contact the corresponding author.