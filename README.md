# Bridge Defect Detection AI

> Computer vision system for detecting structural defects in bridges using a YOLOv3-based deep learning model.

---

## Overview

This project implements a deep learning-based computer vision system for detecting structural defects in bridge infrastructure.

The system is based on a custom implementation of the YOLOv3 architecture and is designed to identify defects such as cracks and structural damage from images.

The project covers the full pipeline: model architecture, weight loading, data processing, inference, and visualization.

---

## Key Features

- Custom implementation of YOLOv3 architecture  
- Object detection pipeline for defect localization  
- Loading pretrained weights into the model  
- Bounding box prediction and decoding  
- Non-Maximum Suppression (NMS)  
- Visualization of detected defects  

---

## Model Architecture

The model is built manually using TensorFlow / Keras and includes:

- Darknet-style convolutional blocks (DBL: Conv + BatchNorm + LeakyReLU)  
- Residual connections  
- Multi-scale detection heads  
- Three output layers for different object scales  

The architecture closely follows the original YOLOv3 design.

---

## Detection Pipeline

The system implements a full detection pipeline:

1. Image preprocessing and resizing  
2. Forward pass through YOLOv3 model  
3. Decoding network outputs  
4. Bounding box extraction  
5. Non-Maximum Suppression (NMS)  
6. Visualization of results  

---

## Dataset

- Images of bridge structures  
- Annotated bounding boxes for defect regions  
- Data stored and processed using JSON and NumPy  

Includes:

- normal structures  
- defective regions (cracks, damage)  

---

## Experiments

The project includes:

- inference testing on multiple images  
- evaluation of detection results  
- visualization of predicted bounding boxes  

---

## Tech Stack

- Python  
- TensorFlow / Keras  
- OpenCV  
- NumPy  
- Matplotlib  

---

## Applications

- Infrastructure inspection  
- Bridge monitoring systems  
- Smart city solutions  
- Preventive maintenance  

---

## Research Focus

This project explores:

- object detection in industrial environments  
- YOLO-based detection systems  
- defect localization in real-world images  
- full pipeline implementation of detection systems  

---

## Future Work

- Improve detection accuracy with fine-tuning  
- Train model on larger and more diverse datasets  
- Optimize inference speed  
- Deploy as a real-time inspection system  

---

## Author

Svetlana Rumyantseva  
AI Systems Engineer  
