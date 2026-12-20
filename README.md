
# Small Object Detection Using YOLOv8
## Baseline vs Fine-Tuned Model on VisDrone

### 1. Project Overview
This project evaluates pretrained YOLOv8n and compares it with a fine-tuned
YOLOv8n model for small-object detection using the VisDrone2019 dataset.
## Kaggle Notebook

The complete implementation, dataset preparation, model training, evaluation, and visualization are available in the Kaggle notebook.

[Open YOLOv8 VisDrone Kaggle Notebook](https://www.kaggle.com/code/muhammedwaize/small-object-detection-ipynb)

The objective is to investigate whether fine-tuning improves object detection
in crowded aerial and traffic scenes.

### 2. Dataset
Dataset: VisDrone2019-DET

Dataset source:
https://www.kaggle.com/datasets/banuprasadb/visdrone-dataset

Splits used:
- Training: 6,471 images
- Validation: 548 images
- Test-dev: 1,610 images

The dataset contains 10 object classes:
pedestrian, people, bicycle, car, van, truck, tricycle,
awning-tricycle, bus, and motor.

The test-dev split was reserved for evaluation.

### 3. Model and Training Configuration
Architecture: YOLOv8n
Image size: 640 x 640
Epochs: 50
Batch size: 8
Optimizer: SGD
Initial learning rate: 0.01
Random seed: 42
Patience: 15
Hardware: NVIDIA Tesla T4 GPU

The pretrained YOLOv8n model was fine-tuned using the VisDrone training
split. The validation split was used for monitoring and checkpoint selection.

Best checkpoint: weights/best.pt

### 4. Evaluation

Both models were evaluated on the same 1,610-image test-dev split,
using image size 640 and batch size 8.

The following comparison uses class-agnostic evaluation
(single_cls=True), because the pretrained COCO model and VisDrone
use different class definitions.

| Metric | Baseline | Fine-tuned |
|---|---:|---:|
| Precision | 0.416 | 0.717 |
| Recall | 0.164 | 0.444 |
| mAP@0.5 | 0.160 | 0.495 |
| mAP@0.5:0.95 | 0.079 | 0.267 |

The fine-tuned model was also evaluated in normal 10-class mode:

- Precision: 0.3941
- Recall: 0.2906
- mAP@0.5: 0.2637
- mAP@0.5:0.95: 0.1483

These 10-class results should not be directly compared with the
class-agnostic baseline comparison above.

### 5. Inference Speed

Measured on 200 test images, batch size 1, on an NVIDIA T4 GPU,
after 10 warm-up images:

| Model | Average time/image | FPS |
|---|---:|---:|
| Baseline | 16.90 ms | 59.16 |
| Fine-tuned | 16.42 ms | 60.90 |

These are measured prediction timings; actual deployment speed can vary.

### 6. Training and Results
The results folder contains:
- Training and validation results
- Loss curves
- Precision and recall curves
- F1 and PR curves
- Confusion matrices
- Training sample visualizations
- Validation prediction visualizations

The comparison_images folder contains five test-image comparisons
showing ground truth, baseline predictions, and fine-tuned predictions.

The demo folder contains the processed traffic video demonstrating
the fine-tuned model.

### 7. Project Structure

- weights/: Best fine-tuned model
- results/: Training outputs, metrics, and graphs
- comparison_images/: Detection comparisons
- demo/: Processed video demonstration

### 8. Environment and Libraries
- Python 3.13.16
- PyTorch 2.11.0
- Ultralytics 8.4.250
- OpenCV
- NumPy
- Matplotlib
- Kaggle Notebook
- NVIDIA Tesla T4 GPU

### 9. Reproducibility
The training configuration is saved in results/args.yaml.
The training metrics are available in results/results.csv.
The best model checkpoint is available in weights/best.pt.

Random seed: 42

### 10. Limitations
The baseline model was pretrained on COCO, whose class definitions
differ from VisDrone. Class-agnostic evaluation was therefore used
for the direct baseline comparison. Fine-grained 10-class performance
is reported separately.

Small, occluded, and densely packed objects remain challenging.
