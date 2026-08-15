# Diabetic Retinopathy Detection

A deep learning-based approach for diabetic retinopathy detection with comparative analysis and explainability.

## Overview

This project presents a comparative analysis of ResNet18 and EfficientNetV2S for diabetic retinopathy detection. The models were evaluated using 3-fold stratified cross-validation with AdamW and SGDM optimizers to establish a recall-focused baseline.

A Convolutional Block Attention Module (CBAM) was integrated to enhance the models' attention mechanisms and improve the localization of clinically relevant retinal features.

## Explainable AI

To improve model interpretability, the project applies:

- Grad-CAM
- Occlusion Sensitivity
- GradientSHAP

These techniques help visualize and validate the retinal regions influencing the model's predictions.

## Dataset

- MESSIDOR dataset

## Technologies

- Python
- PyTorch
- Deep Learning
- Computer Vision
- Explainable AI (XAI)
- Grad-CAM
- GradientSHAP
- Occlusion Sensitivity

## Results

The CBAM-enhanced model improved:

- Recall: 0.426 → 0.795
- AUC: 0.775 → 0.899

## Project Focus

The project focuses on improving diabetic retinopathy detection while providing interpretable predictions that help identify clinically relevant retinal features.
