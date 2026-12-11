# Assignment 3: 3D Medical Image Classification

This project trains and evaluates a 3D convolutional neural network to classify NoduleMNIST3D volumes as benign (class 0) or malignant (class 1). It uses the official MedMNIST train, validation, and test splits without moving samples between them. The notebook implements the full workflow; the PDF report explains each task and now includes results from the completed Colab run.

## Files

- `Assignment_3.ipynb` is the complete notebook workflow.
- `Assignment_3_Report.pdf` is the report with task explanations, diagrams, and observed run results.
- `Assignment_3_Report_Project/main.tex` is the editable LaTeX source used to build the report.
- `Assignment_3_solution.ipynb` contains the task-focused solution notebook, where included.
- `Assignment_3_Report.html` is an earlier editable report export, where included.

The notebook creates model checkpoints, JSON configuration, metric tables, training histories, and figures under `models/`, `config/`, and `results/` when run. The recorded execution outputs were generated in the Colab runtime.

## Recorded Colab execution

All 33 notebook code cells completed without cell errors on CPU. The run used PyTorch 2.14.1+cpu and MedMNIST 3.0.2.

The official dataset contained 1,158 training, 165 validation, and 310 test volumes (1,633 total), each with shape 28 x 28 x 28. Split sizes matched the official metadata; duplicate checks and cross-split overlap checks passed. The images were uint8 in [0, 255] and were converted to float32 in [0, 1]. Class counts were:

| Split | Benign | Malignant | Malignant share |
| --- | ---: | ---: | ---: |
| Train | 863 | 295 | 25.47% |
| Validation | 123 | 42 | 25.45% |
| Test | 246 | 64 | 20.65% |

Two residual CNN experiments were trained. The unweighted baseline early-stopped at epoch 28; the class-weighted experiment early-stopped at epoch 15. The positive-class weight was 2.9254 and was computed from training labels only. The baseline was selected from validation metrics:

| Experiment | Validation ROC-AUC | Validation PR-AUC | Validation balanced accuracy |
| --- | ---: | ---: | ---: |
| Unweighted baseline | 0.8779 | 0.7838 | 0.7967 |
| Class weighted | 0.8351 | 0.7547 | 0.7549 |

The decision threshold 0.315 was selected on validation data by maximum balanced accuracy (0.8240), then held fixed for independent test evaluation. Test results:

| Metric | Test result |
| --- | ---: |
| Accuracy | 0.8484 |
| Precision | 0.5955 |
| Sensitivity / recall | 0.8281 |
| Specificity | 0.8537 |
| F1 | 0.6928 |
| Balanced accuracy | 0.8409 |
| ROC-AUC | 0.9203 |
| PR-AUC | 0.7555 |

Test confusion counts were TN=210, FP=36, FN=11, and TP=53. Model reload consistency was verified: the probability before and after reload was 0.5578946, with maximum absolute difference 0.0.

These values describe the recorded run and may vary if software, random seeds, or runtime settings change. NoduleMNIST3D is a small, low-resolution educational benchmark; this model is not a clinical diagnostic system.

## Run the notebook

1. Open `Assignment_3.ipynb` in Google Colab or Jupyter.
2. Run the setup cell. For GPU use, install the PyTorch build that matches the runtime using the [official PyTorch selector](https://pytorch.org/get-started/locally/).
3. Run all cells from top to bottom. MedMNIST downloads the official archive if needed.
4. Review the generated dataset, training, threshold, test evaluation, error-analysis, and feature-map outputs.

Model selection and threshold selection use validation data only. The test split is evaluated after these choices are fixed. For dataset details, see the [MedMNIST website](https://medmnist.com/) and [official repository](https://github.com/MedMNIST/MedMNIST).
