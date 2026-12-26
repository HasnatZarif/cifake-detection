# Fine-Tuning Pretrained CNNs for Detecting AI-Generated Images: A Comparative Study on CIFAKE

## Overview

This repository contains the implementation of our research study on detecting AI-generated images through transfer learning and fine-tuning pretrained Convolutional Neural Networks (CNNs).

The study investigates the effectiveness of different pretrained CNN architectures in distinguishing between real and AI-generated images using the CIFAKE dataset. It includes exploratory data analysis, image quality assessment, data cleaning, preprocessing, model training, and comparative evaluation.

## Models Evaluated

We evaluate five pretrained CNN architectures:

| Model | Architecture |
|---|---|
| EfficientNet-B0 | CNN |
| DenseNet-121 | CNN |
| ResNet-50 | CNN |
| ConvNeXt-Tiny | CNN |
| MobileNetV3-Large | CNN |

Additionally, a frozen ResNet-18 feature extractor combined with Logistic Regression is implemented as a baseline for comparison.

## Dataset

This study uses the CIFAKE dataset, consisting of real and AI-generated images.

The dataset is not included in this repository. Please obtain it from the original dataset source.

**Dataset source:** [Insert original dataset URL]

The expected directory structure is:

```text
data/
├── train/
│   ├── REAL/
│   └── FAKE/
└── test/
    ├── REAL/
    └── FAKE/
```

## Methodology

The experimental workflow consists of the following stages:

1. **Exploratory Data Analysis:** Examining class distributions, image dimensions, file formats, image statistics, and frequency-domain characteristics.
2. **Data Cleaning:** Identifying corrupted images, duplicate files, conflicting labels, and potential train-test data leakage.
3. **Preprocessing:** Splitting the original training data into training and validation subsets, resizing images to 224 × 224 pixels, and applying ImageNet normalization.
4. **Transfer Learning:** Fine-tuning five pretrained CNN architectures using the CIFAKE dataset.
5. **Baseline Evaluation:** Extracting frozen ResNet-18 features and training a Logistic Regression classifier.
6. **Comparative Evaluation:** Comparing model performance using accuracy, precision, recall, F1-score, and ROC-AUC.

## Experimental Configuration

The experiments use the following configuration:

| Parameter | Value |
|---|---|
| Random seed | 42 |
| Input image size | 224 × 224 |
| Batch size | 64 |
| Maximum epochs | 100 |
| Learning rate | 0.0001 |
| Optimizer | AdamW |
| Loss function | Cross Entropy Loss |
| Early stopping | Validation-loss based |
| Image normalization | ImageNet mean and standard deviation |

The best model checkpoint is selected based on validation loss. The test set is reserved for final evaluation.

## Repository Structure

```text
cifake/
├── notebooks/
│   └── cifake_detection.ipynb
├── src/
├── results/
│   └── figures/
├── docs/
├── README.md
├── requirements.txt
├── .gitignore
├── LICENSE
└── CITATION.cff
```

## Installation and Usage

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/cifake.git
cd cifake
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Prepare the dataset

Download the CIFAKE dataset from its original source and organize it according to the directory structure described in the Dataset section.

### 4. Run the experiments

Open the Jupyter notebook:

```bash
jupyter notebook notebooks/cifake_detection.ipynb
```

Configure the dataset and output paths according to your environment before executing the notebook.

A CUDA-enabled GPU is recommended for fine-tuning the CNN architectures.

## Results

The experiments compare the performance of all five fine-tuned CNN architectures and the ResNet-18 + Logistic Regression baseline.

The final quantitative results, model comparisons, and evaluation visualizations will be provided in the `results/` directory.

See the experimental notebook for the complete implementation and evaluation procedures.

## Research Paper

**Title:** Fine-Tuning Pretrained CNNs for Detecting AI-Generated Images: A Comparative Study on CIFAKE

**Authors:** Hasnat Zarif Shohom Karmaker Nabila Tabassum Khan


 

## Citation

If you use this repository in your research, please cite our associated research paper.

```text
[Insert the complete bibliographic citation here.]
```

## License

This project is distributed under the license specified in the `LICENSE` file.