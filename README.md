# CIFAR-10 Deep Learning Comparison

![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat) ![Keras](https://img.shields.io/badge/Keras-BD0000?style=flat) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat)

A TensorFlow/Keras comparison of a custom CNN, a compact AlexNet-inspired variant, and a small ResNet-style model on four CIFAR-10 classes.

[Workflow](#architecture-and-workflow) · [Run locally](#installation) · [Historical results](#historical-results)

## Problem

Architecture comparisons are easier to interpret when the class subset, preprocessing, and evaluation procedure are stated explicitly.

## Objectives

- Compare three image-classification architectures on a shared four-class task.
- Inspect predictions and intermediate feature maps through optional demos.

## Key features

- CNN baseline with two convolution and max-pooling stages.
- Compact AlexNet variant with three convolution stages and local response normalization.
- Small ResNet-style variant with batch normalization, residual shortcuts, and global average pooling.

## Technology stack

TensorFlow/Keras for training and model inspection, NumPy for filtering and label remapping, and Matplotlib for learning curves and feature maps.

## Methodology

The notebook loads CIFAR-10, keeps airplane, automobile, bird, and cat, remaps their labels, and scales pixel values to zero through one. Each model uses Adam and sparse categorical cross-entropy. Validation accuracy drives early stopping, and the same split is then used for the reported evaluation.

## Architecture and workflow

```mermaid
flowchart TD
    A["Keras CIFAR-10 train and test splits"] --> B["Keep four classes and scale pixels"]
    B --> C["Custom CNN"]
    B --> D["Compact AlexNet with local response normalization"]
    B --> E["Small ResNet with residual blocks"]
    C --> F["Early stopping on the filtered test split"]
    D --> F
    E --> F
    F --> G["Report accuracy on the same split"]
    G --> H["Optional Colab image demos"]
```

## Repository structure

| File | Purpose |
|---|---|
| [`cifar10_comparison.ipynb`](cifar10_comparison.ipynb) | Training, evaluation, and three Colab visualization demos. |
| [`requirements.txt`](requirements.txt) | Direct Python dependencies and Jupyter tooling. |
| [`.gitignore`](.gitignore) | Excludes local data, credentials, and generated artifacts. |

## Installation

From the repository root in PowerShell, create a virtual environment and install the [listed dependencies](requirements.txt).

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Dependency versions are unpinned. Runtime compatibility has yet to be verified.

## Usage

```powershell
.\.venv\Scripts\python.exe -m jupyter notebook cifar10_comparison.ipynb
```

Run the first cell for training and evaluation. The three optional image demos call `google.colab.files.upload()` and read the uploaded filename from the working directory. Skip those cells in local Jupyter. There is no hardcoded Google Drive path.

## Dataset and inputs

Keras acquires CIFAR-10 into its local cache when needed. The notebook uses only airplane, automobile, bird, and cat. No dataset files or uploaded images are bundled. [CIFAR-10 dataset](https://cave.cs.toronto.edu/kriz/cifar.html)

## Historical results

| Model | Historical accuracy on the filtered test split |
|---|---:|
| Custom CNN | 83.17% |
| Compact AlexNet with local response normalization | 85.30% |
| Small ResNet-style variant | 80.33% |

The original notebook printed these values. They have yet to be independently reproduced.

## Known limitations

- The filtered test split also served as validation for early stopping. The scores lack an independent holdout.
- The comparison covers four classes and one saved run. It does not establish a ranking on all ten classes or quantify run-to-run variability.

## Future improvements

- Use validation data drawn from the training split and reserve the test set for final evaluation.
- Repeat with controlled seeds, report per-class results, and add a local image-selection path.

## Acknowledgements and attribution

CIFAR-10 was created by Alex Krizhevsky, Vinod Nair, and Geoffrey Hinton. [Dataset attribution and citation guidance](https://cave.cs.toronto.edu/kriz/cifar.html)
