# Brain Tumor MRI Dataset Overview

## Dataset Summary
* **Dataset Name:** Brain Tumor MRI Dataset (Multi-Class Classification)
* **Total Images:** 7,200 MRI scans
* **Number of Classes:** 4 (`glioma`, `meningioma`, `pituitary`, `notumor`)
* **Target Image Resolution:** $128 \times 128 \times 3$ (RGB)

## Dataset Split
| Split | Glioma | Meningioma | No Tumor | Pituitary | Total |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Training Set (80%)** | 1,120 | 1,120 | 1,120 | 1,120 | **4,480** |
| **Validation Set (20%)** | 280 | 280 | 280 | 280 | **1,120** |
| **Testing Set (Unseen)** | 400 | 400 | 400 | 400 | **1,600** |
| **Total** | **1,800** | **1,800** | **1,800** | **1,800** | **7,200** |

## Preprocessing & Augmentation
* **Resizing:** All scans resized to $128 \times 128$ pixels.
* **Normalization:** Pixel intensity scaled to $[0, 1]$ (`rescale = 1.0 / 255.0`).
* **Data Augmentation (Training Only):** Random rotation (`rotation_range = 20`) and brightness adjustment (`brightness_range = [0.8, 1.2]`).
* **Batch Size:** 20

## Source & Storage Links
* **Kaggle Source:** `[(https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset)]`
* **Google Drive (Dataset / Saved `.h5` Models):** `/content/drive/MyDrive/Brain_Tumor_Project/` (`[https://drive.google.com/drive/folders/13-6UUXc3kCtSRhgBzaFG9_nvNgipvKLK?usp=drive_link]`)

> **Note:** Full raw MRI image directories are not uploaded directly to GitHub to avoid repository size and upload limits. Please refer to the source/drive links above for full dataset access.
