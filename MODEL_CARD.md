# Model Card: LungVision AI (V2)

> **Research prototype. Not a clinically validated diagnostic system.**

## Model details

- **Developer:** Solomon Salaton Saiyuah
- **Date:** December 2026
- **Architecture:** ImageNet-pretrained ResNet50; layer4 and a two-class head fine-tuned
- **Input:** chest radiograph, RGB, 224 x 224, ImageNet normalization
- **Output:** NORMAL or PNEUMONIA label with an uncalibrated score; Grad-CAM activation map
- **Weights:** not distributed in this repository

## Intended use

Research, education and exhibition demonstration with authorized, de-identified sample images.

## Out-of-scope use

- Diagnosis, screening, triage or treatment decisions
- Accepting real patient cases or offering clinical recommendations
- Replacing review by a qualified clinician
- Images that are not chest radiographs (the model has no reliable input detector)

## Training and evaluation data

Public Kaggle Chest X-Ray Images (Pneumonia) dataset (pediatric): 4,172 training, 1,044
validation and 624 test images. See [RESEARCH.md](RESEARCH.md).

## Performance (forced classification, threshold 0.50)

| Accuracy | Sensitivity | Specificity | Balanced accuracy |
|---|---|---|---|
| 87.18% | 98.21% | 68.80% | 83.50% |

73 false positives and 7 false negatives on 624 test images. The test set had been inspected
before V2 development, so these figures are exploratory. They do **not** describe the V3
abstention workflow.

## Limitations and ethical considerations

- About 31% of normal test images were labelled pneumonia.
- Patient-level independence between splits is unverified.
- No external or clinical validation; performance on adults, other populations or other
  equipment is unknown.
- Scores are not calibrated probabilities.
- Peripheral Grad-CAM activations suggest possible shortcut learning, which needs investigation.
- Subgroup performance and bias are not reported.
