# Research

**LungVision AI: Offline, explainable deep learning for chest radiograph classification**
Solomon Salaton Saiyuah. Independent student innovation project, Kenya. December 2026.

> Research prototype only. Not a clinically validated diagnostic system.

- Publication: https://doi.org/10.5281/zenodo.24966944
- [Research report](https://drive.google.com/file/d/1Pd9aESlDd8dKNVwa2Taa8viwSnvGuQul/view)

This page summarizes the technical research report.

## Abstract

The project investigates whether transfer learning and partial fine-tuning can improve binary
classification (NORMAL / PNEUMONIA dataset labels) of pediatric chest radiographs, and whether
explainable inference can run on a local CPU. A pretrained ResNet50 baseline reached 79.01% test
accuracy; partial fine-tuning reached 87.18%. These results are exploratory.

## Objectives

1. Compare frozen-feature transfer learning with partial fine-tuning.
2. Evaluate sensitivity, specificity and balanced accuracy alongside accuracy.
3. Visualize class-specific activation with Grad-CAM.
4. Demonstrate local inference and design an experimental abstention workflow.

Pneumonia classification and Grad-CAM are established techniques; no algorithmic novelty is claimed.

## Methodology

### Data

Public [Chest X-Ray Images (Pneumonia)](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia)
dataset, accessed through Kaggle. The original training directory was split **at image level**
(stratified, seed 42). The original 16-image validation directory was excluded.

| Partition | Images | Notes |
|---|---|---|
| Original training | 5,216 | 1,341 normal; 3,875 pneumonia |
| Development training | 4,172 | 80% of original training |
| Development validation | 1,044 | 20% of original training |
| Original test | 624 | 234 normal; 390 pneumonia |

### Preprocessing and training

- RGB, resized to 224 x 224, ImageNet normalization (mean 0.485, 0.456, 0.406; std 0.229, 0.224, 0.225)
- Random rotation of up to 7 degrees; batch size 32
- Weighted cross-entropy (normal 1.9459; pneumonia 0.6730)
- Training on a Colab Tesla T4; local inference on CPU

| Setting | V1 (baseline) | V2 (fine-tuned) |
|---|---|---|
| Trainable layers | Linear head | Layer4 + head |
| Trainable parameters | 4,098 | 14,968,834 |
| Optimizer and learning rate | Adam, 0.001 | AdamW, 0.00001 / 0.0001 (weight decay 0.0001) |
| Epochs | 5 | 5 |
| Checkpoint selection | Validation accuracy | Balanced validation accuracy |

V2 was initialized from the best V1 checkpoint.

### Explainability

Grad-CAM uses gradients of the selected class with respect to the final layer4 block to produce a
coarse, normalized positive activation map, overlaid on the image. It is not a lesion segmentation,
a causal explanation or a calibrated disease probability.

## Experimental results

### V2 training log

| Epoch | Loss | Train acc. | Val. acc. | Balanced val. acc. |
|---|---|---|---|---|
| 1 | 0.1717 | 93.55% | 93.97% | 95.33% |
| 2 | 0.1187 | 95.47% | 95.02% | 96.16% |
| 3 | 0.0967 | 96.57% | 96.07% | 96.63% |
| **4 (selected)** | 0.0751 | 96.96% | 97.03% | **97.27%** |
| 5 | 0.0650 | 97.67% | 96.46% | 96.88% |

### Test set (624 images, previously examined)

| Metric | V1 | V2 |
|---|---|---|
| Accuracy | 79.01% | 87.18% |
| Sensitivity | 97.69% | 98.21% |
| Specificity | 47.86% | 68.80% |
| Balanced accuracy | 72.78% | 83.50% |
| False positives / false negatives | 122 / 9 | 73 / 7 |

V2 confusion matrix:

| Actual label | Predicted normal | Predicted pneumonia |
|---|---|---|
| Normal | 161 | 73 |
| Pneumonia | 7 | 383 |

### Threshold experiment

On V1 validation data, raising the pneumonia threshold from 0.50 to 0.95 reduced false positives
from 12 to 3 but increased missed pneumonia labels from 20 to 135. The 0.50 threshold was retained
for forced-classification comparisons.

## Deployment

A local Streamlit workstation demonstrated V2 inference and Grad-CAM visualization. One
demonstrated analysis took about 0.97 seconds; this is not a hardware benchmark.

V3 (exhibition edition) reuses the V2 checkpoint and adds an experimental abstention rule
(top score of at least 0.80 for either class), heuristic quality checks, viewer controls, report
export and a demonstration workflow. **Complete end-to-end V3 verification is pending**, and its
coverage and accepted-case error have not been measured.

## Limitations and next steps

| Limitation | Required next action |
|---|---|
| Patient-level overlap between splits unverified | Audit identifiers; rebuild grouped splits where possible |
| Test set inspected before V2 development | Evaluate on a fresh, authorized independent cohort |
| Pediatric dataset; domain shift | Assess representative populations and acquisition conditions |
| Uncalibrated scores and abstention | Measure calibration, coverage and selective error |
| Peripheral activations; unsuitable inputs | Test shortcut sensitivity; train a dedicated input detector |
| Privacy, licensing and deployment | Use authorized de-identified samples; verify redistribution rights and approvals |

There is no external clinical validation, and no independent replication was performed. The work
does not establish clinical need, cost savings or effectiveness in Kenyan hospitals.

## References

1. Chest X-Ray Images (Pneumonia), Kaggle dataset.
2. He et al. (2016). Deep Residual Learning for Image Recognition. CVPR.
3. Selvaraju et al. (2017). Grad-CAM: Visual Explanations from Deep Networks via Gradient-based Localization. ICCV.
