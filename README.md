# Brain Tumor Detection and Classification Using Deep Learning and Transfer Learning on MRI Images

**Developer:** Swarup Deb Nath Purno (ID: 0562220005101029)  
**Supervisor:** Razorshi Prozzwal Talukder  
**Department:** Computer Science and Engineering  

## Overview
This repository contains the files and documentation for our brain tumor MRI classification project across four classes: **Glioma**, **Meningioma**, **Pituitary**, and **No Tumor**. Starting from a **VGG16** baseline, we evaluated six transfer learning architectures on **7,200** MRI images resized to **$128 \times 128 \times 3$** (Training: 4,480 | Validation: 1,120 | Testing: 1,600) using Adam ($\text{lr}=0.0001$), batch size 20, and 5 epochs.

## Model Performance Summary (Test Set: 1,600 Images)
| Model | Test Accuracy | Precision | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: |
| **Xception** | **85.38%** | **86.03%** | **85.38%** | **85.26%** |
| **MobileNetV2** | 83.94% | 84.98% | 83.94% | 83.21% |
| **VGG16** | 81.50% | 81.67% | 81.50% | 80.94% |
| **InceptionV3** | 81.44% | 81.75% | 81.44% | 81.19% |
| **ResNet50** | 62.12% | 63.55% | 62.12% | 60.41% |
| **EfficientNetB0** | 25.00% | 6.25% | 25.00% | 10.00% |

## Repository Contents
* **Proposal:** Project proposal document
* **Dataset Info (`dataset/`):** Dataset structure, preprocessing details, and source/drive links
* **Source Code:** Google Colab notebook (`Brain_Tumor_Project.ipynb`) and scripts
* **Presentation:** Presentation slides (`.pptx` / `.pdf`)
* **Paper & Report:** LaTeX `.zip` file and project report

## External Links
* **Kaggle Dataset:** `[https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset]`
* **Google Drive (Dataset & `.h5` Models):** `[https://drive.google.com/drive/folders/13-6UUXc3kCtSRhgBzaFG9_nvNgipvKLK?usp=drive_link]`
