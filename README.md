# Brain Tumor Detection Using YOLOv7 

## Overview
This project demonstrates an end-to-end object detection pipeline for **brain tumor localization** using **YOLOv7**.  
The goal is to explore the feasibility and challenges of applying real-time object detection models to **medical imaging data**.

This work is intended as a **baseline and educational study**, not a clinically deployable system.

---

## Key Features
- YOLO-format dataset preprocessing
- Dataset merging and label normalization
- Visualization of annotations and predictions
- YOLOv7 training, evaluation, and inference
- Qualitative and quantitative analysis

---

## Dataset Structure
The dataset follows the standard YOLO format:

dataset_combined/

├── images/

│ ├── train/

│ └── test/

├── labels/

│ ├── train/

│ └── test/

└── data.yaml

---

## Evaluation Results

| Class     | Precision | Recall | mAP@0.5 | mAP@0.5:0.95 |
|-----------|-----------|--------|---------|--------------|
| All       | 0.476     | 0.777  | 0.474   | 0.325        |
| Negative  | 0.591     | 0.749  | 0.560   | 0.383        |
| Positive  | 0.361     | 0.804  | 0.388   | 0.267        |

### Metric Interpretation
- **Recall** for the *Positive* (tumor) class is high, indicating that most tumor regions are successfully detected.
- **Precision** for the *Positive* class is relatively low, suggesting a higher false-positive rate.
- **mAP@0.5:0.95** indicates moderate localization accuracy, which is common in medical imaging tasks with ambiguous boundaries.

These results demonstrate the model’s effectiveness as a **baseline object detection system**, while also highlighting areas for improvement.

---

## Future Work
- Class balancing and advanced augmentation
- Higher-resolution training
- Transfer learning optimization
- Comparison with medical-specific detection models
