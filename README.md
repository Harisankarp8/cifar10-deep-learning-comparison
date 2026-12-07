# CIFAR-10 Deep Learning Comparison

A TensorFlow/Keras comparison of a custom CNN, a compact AlexNet-inspired model, and a small ResNet-style model on four CIFAR-10 classes.

**GitHub topics:** `tensorflow`, `cifar10`, `image-classification`, `cnn`, `alexnet`, `resnet`

## Methodology

The notebook loads CIFAR-10 through Keras, normalizes pixels to the zero-to-one range, and remaps airplane, automobile, bird, and cat to four output classes. It trains the models with Adam and sparse categorical cross-entropy.

- The custom CNN uses two convolution and max-pooling stages followed by dense classification.
- The compact AlexNet variant has three convolution stages and local response normalization.
- The small ResNet variant uses residual blocks with batch normalization, projection shortcuts where dimensions change, and global average pooling.

## Installation

From the repository root in PowerShell, use a Python environment that supports the listed packages.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Versions are unpinned. Runtime and version compatibility have yet to be tested.

## Data and execution

Run `.\.venv\Scripts\python.exe -m jupyter notebook cifar10_comparison.ipynb` from the repository root. Run the first cell for training and evaluation. Keras downloads CIFAR-10 into its local cache when needed. No dataset files are bundled. CIFAR-10 was created by Alex Krizhevsky, Vinod Nair, and Geoffrey Hinton. [CIFAR dataset and attribution](https://cave.cs.toronto.edu/kriz/cifar.html)

The three optional image demos use `google.colab.files.upload()`. They run in Colab and reference the uploaded filename in its working directory. Skip those cells in local Jupyter. The notebook contains no hardcoded Colab Drive path. Uploaded images and saved demo outputs are excluded.

## Historical results and limitations

The original notebook printed the following accuracies for the four-class subset. These historical values were transcribed and have yet to be reproduced.

| Model | Reported accuracy |
|---|---:|
| Custom CNN | 83.17% |
| Compact AlexNet with local response normalization | 85.30% |
| Small ResNet | 80.33% |

The test split is also passed as validation data and drives early stopping, so the reported scores are not independent holdout estimates. The figures represent one saved run on four classes. The notebook supplies no repeated-run uncertainty.

## Follow-up work

Split validation from training and reserve the test set for final evaluation. Repeat with controlled seeds, report per-class metrics, and provide a local image-selection option for the visualization cells.
