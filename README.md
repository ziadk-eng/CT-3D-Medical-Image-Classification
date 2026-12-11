# Assignment 3: 3D Medical Image Classification

## Project files

- Assignment_3.ipynb contains the complete notebook.
- Assignment_3_solution.ipynb contains the task-focused solution notebook.
- Assignment_3_Report.pdf is the explanatory report; Assignment_3_Report.html is its editable source.
- models/ receives baseline, best, and experiment checkpoint weights.
- config/ receives model, preprocessing, threshold, and experiment metadata JSON files.
- results/figures/ receives exploration, architecture, history, threshold, evaluation, error, and feature-map figures.
- results/metrics/ receives validation comparisons, threshold scans, and final metrics.
- results/training_history/ receives per-experiment histories.

The notebook loads NoduleMNIST3D through the official MedMNIST API and keeps the official train, validation, and test splits unchanged. Model selection and threshold selection use validation data only; test evaluation happens after both are fixed.

## Run the notebook

1. Open Assignment_3.ipynb in Jupyter.
2. Run the setup cell. For GPU training, install the PyTorch build matching your machine using the [official PyTorch selector](https://pytorch.org/get-started/locally/).
3. Run all cells from top to bottom. The MedMNIST API downloads the official archive when needed.
4. Review the generated metrics and figures. The notebook saves the selected state dict as models/best_model.pth and the unweighted residual baseline experiment as models/baseline_model.pth.

The notebook does not contain preset performance numbers. It generates model files, threshold JSON, histories, metrics, and figures only after a real run.

## Execution status in this workspace

The machine has an NVIDIA GeForce RTX 3050, but the available Python environment did not have PyTorch or MedMNIST installed, the NoduleMNIST3D archive was absent, and package downloads were blocked by the environment's network policy. Training and evaluation were therefore not run here. No trained weights, selected threshold, or model metrics are claimed as completed results.

For dataset API and data details, see the [official MedMNIST repository](https://github.com/MedMNIST/MedMNIST) and [dataset website](https://medmnist.com/). This small, low-resolution benchmark is educational and is not a clinical diagnostic system.

