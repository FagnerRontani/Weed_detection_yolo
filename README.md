# Weed Detection – YOLO Validation Script

This repository contains a Python script for validating a trained YOLO model applied to weed detection using UAV (drone) imagery. The script evaluates model performance on a validation dataset and reports standard object detection metrics.

## Features

- Precision calculation
- Recall calculation
- F1-score computation
- mAP@0.5
- mAP@0.5:0.95

## Requirements

- Python 3.10 or higher
- Ultralytics YOLO

Install dependencies:

```bash
pip install ultralytics
