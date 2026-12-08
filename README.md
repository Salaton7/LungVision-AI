# LungVision-AI

**Offline, explainable deep learning for chest radiograph classification**

> **Research prototype. Not a clinically validated diagnostic system.**
> Do not use it to diagnose, screen, treat or make any decision about a patient.

**Author:** Solomon Salaton Saiyuah ([ORCID 0009-0009-7267-4796](https://orcid.org/0009-0009-7267-4796))

## Overview

A ResNet50 classifier that distinguishes NORMAL and PNEUMONIA labels in pediatric chest
radiographs, with Grad-CAM activation maps and a local Streamlit workstation.

| Test metric (V2) | Value |
|---|---|
| Accuracy | 87.18% |
| Sensitivity | 98.21% |
| Specificity | 68.80% |
| Balanced accuracy | 83.50% |

Exploratory results on 624 previously examined test images. Patient-level independence is
unverified and there is no external clinical validation.

## Publication

- Research publication: https://doi.org/10.5281/zenodo.24966944
- Research report: https://drive.google.com/file/d/1Pd9aESlDd8dKNVwa2Taa8viwSnvGuQul/view

## Repository status

This repository currently holds **documentation only**. The original Python source code
and the trained model are **not included**, so the application cannot be installed,
run or reproduced from this repository.

## Documentation

| File | Contents |
|---|---|
| [RESEARCH.md](RESEARCH.md) | Methodology, experimental results, limitations |
| [MODEL_CARD.md](MODEL_CARD.md) | Intended use, out-of-scope use, model details |
| [CITATION.cff](CITATION.cff) | Citation metadata |
