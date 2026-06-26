# Breast Ultrasound Lesion Analysis — Classification & Segmentation

Applied AI in Biomedicine — Final Assignment (Politecnico di Milano).
Classification and segmentation of breast ultrasound lesions, comparing a
**classification-first** pipeline (classify → segment) against a
**segmentation-first** pipeline (segment → classify).

## Repository structure

### Per-task notebooks (model development & selection)
- **`1a_Classification_BreastUS_delivery.ipynb`** — Task 1a: 3-class image classification (Normal / Benign / Malignant) with a ResNet50 backbone.
- **`1a_KfoldCV_Classification_BreastUS.ipynb`** — Patient-aware K-fold cross-validation for the Task 1a model (robust generalization estimate).
- **`1b_Segmentation_BreastUS_delivery.ipynb`** — Task 1b: binary Benign/Malignant lesion segmentation with DeepLabV3+ (ResNet34).
- **`2a_Segmentation3Class_delivery.ipynb`** — Task 2a: 3-class semantic segmentation (background / benign / malignant) with UNet++ (ResNet34).
- **`2b_binary_Classification.ipynb`** — Task 2b: Benign/Malignant classification on the masked lesion crop, using a multimodal model (visual features + lesion area).

### `Final_models/` — final deliverable models
- **`Final_Training_and_Deployment_pp.ipynb`** — Refits the four selected models on all available data (with a shared patient-aware validation for early stopping) and runs both complete pipelines on an external test folder.
- **`final_1a_resnet50.pt`** — Trained weights, Task 1a classifier.
- **`final_1b_deeplab.pt`** — Trained weights, Task 1b segmenter.
- **`final_2a_unetpp.pt`** — Trained weights, Task 2a segmenter.
- **`final_2b_multimodal.pt`** — Trained weights, Task 2b multimodal classifier.

### `test_pipeline_e2e/` — end-to-end evaluation
- **`pipeline1_results.ipynb`** — End-to-end results of Pipeline 1 (classify → segment).
- **`pipeline2_results.ipynb`** — End-to-end results of Pipeline 2 (segment → classify).
