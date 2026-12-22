# iot-vision-ml

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ornobofficial/iot-vision-ml/blob/main/notebooks/01_yolov8n_coco_eval.ipynb)

Machine learning for computer vision on IoT robots. This repo is the vision module of an ESP32-S3 robot that also monitors air quality (see the companion repo iot-air-quality-ml). It currently holds a baseline evaluation of the pretrained YOLOv8n detector on 12 indoor object classes.

## Status
- Done: pretrained YOLOv8n evaluated on COCO val2017 (12 indoor classes).
- Not done yet (future work): fine-tuning on photos from the robot's own ESP32 camera, a tiny on-device model for the ESP32-S3, owner face recognition, a larger class set.

## Setup
- Model: YOLOv8n pretrained on COCO (Ultralytics 8.4.254, PyTorch 2.14.1, CPU)
- Data: COCO val2017, all 5,000 images, labels kept for 12 classes only (person, chair, bottle, laptop, cup, book, dining table, backpack, handbag, cell phone, potted plant, tv); crowd boxes excluded. "door" is not a COCO class, so it is not included.
- Evaluation: image size 640, confidence 0.001, IoU 0.7, batch 16. The official weights were trained on COCO train2017, so val2017 is held-out data.
- Library versions are in requirements.txt.

  
## Results
| Class | Precision | Recall | mAP50 | mAP50-95 |
|---|---|---|---|---|
| **Mean of 12** | 0.515 | 0.428 | 0.439 | 0.301 |
| person | 0.691 | 0.709 | 0.740 | 0.508 |
| backpack | 0.403 | 0.194 | 0.199 | 0.102 |
| handbag | 0.405 | 0.157 | 0.170 | 0.087 |
| bottle | 0.541 | 0.432 | 0.453 | 0.296 |
| cup | 0.518 | 0.478 | 0.486 | 0.348 |
| chair | 0.499 | 0.388 | 0.402 | 0.256 |
| potted plant | 0.439 | 0.412 | 0.385 | 0.226 |
| dining table | 0.470 | 0.482 | 0.435 | 0.290 |
| tv | 0.697 | 0.656 | 0.709 | 0.549 |
| laptop | 0.627 | 0.684 | 0.695 | 0.574 |
| cell phone | 0.484 | 0.374 | 0.396 | 0.279 |
| book | 0.411 | 0.165 | 0.199 | 0.097 |

Precision and recall are reported at the confidence that gives the best F1.

Speed on a Colab CPU (batch 16, 640 px): about 2.8 ms preprocessing, 184.5 ms inference and 3.1 ms post-processing per image. This is a rough proxy, not a measurement on robot hardware.

![Confusion matrix](results/02_confusion_matrix_12class.png)

What the results show: the pretrained model is strong on large objects (person, tv, laptop) and weak on small or cluttered ones (handbag, backpack, book, cell phone). Backpacks and handbags are often confused with each other.

## Repository layout
- notebooks/01_yolov8n_coco_eval.ipynb: the full evaluation
- results/: metric tables (.csv), plots, and Ultralytics validation outputs in results/val_pretrained/

## How to run
Click the Open in Colab badge and use Runtime > Run all (a CPU runtime is enough). The notebook downloads COCO val2017 (about 1 GB) itself.

## Limitations
- COCO photos are not from the robot's camera, so accuracy on the real robot will differ.
- The confusion matrix covers only the 12 classes (predictions of the other 68 are left out) and uses one confidence threshold.
- The CPU speed is from Colab, not from the target hardware.

## Data, models and credits
COCO 2017 dataset (Lin et al., 2014); see cocodataset.org for the terms of use. YOLOv8 by Ultralytics, which is licensed under AGPL-3.0, so check what that means before reusing or relicensing this code.
