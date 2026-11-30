# Beyond Classification Accuracy: Animal-MNIST Research

An independent experimental investigation of neural network architecture, optimization, generalization, data efficiency, robustness, and computational efficiency.

**Author:** Tewodros Tadesse  
**Affiliation:** York University, Toronto, Canada  
**Status:** Independent research preprint

![Python](https://img.shields.io/badge/Python-3776AB)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C)
![Research](https://img.shields.io/badge/Research-Machine%20Learning-blue)
![Status](https://img.shields.io/badge/Status-Preprint-orange)

## Research Paper

The accompanying manuscript is an independent research preprint prepared using the ICML 2026 formatting template. It is not an accepted or peer-reviewed ICML publication.

The complete manuscript is preserved in the private research archive and is not currently distributed through this public repository.

## Experimental Implementation

[View the Experimental Notebook](notebooks/animal_mnist_experimental_study.ipynb)

The Jupyter notebook contains the experimental implementation and analysis supporting this research. Saved notebook outputs have been cleared for public distribution. Recorded experimental results and analytical figures are available separately.

## Research Overview

This study extends previous collaborative image classification research on the Animal-MNIST dataset. Rather than focusing exclusively on classification accuracy, it investigates the relationships between neural network design, training strategies, predictive performance, generalization, robustness, and computational cost.

## Research Objectives

- Investigate the effects of neural network architecture on classification performance.
- Evaluate optimization algorithms and learning rate sensitivity.
- Examine regularization techniques and their effects on generalization.
- Investigate data efficiency and sample complexity.
- Evaluate model robustness under image corruption.
- Analyze computational efficiency and performance trade-offs.
- Assess the statistical reliability of experimental improvements.

## Experimental Scope

| Experimental Component | Scope |
|---|---:|
| Training experiments | 39 |
| Robustness evaluations | 38 |
| Final test evaluations | 10 |
| CNN architectures | 4 |
| Optimization algorithms | 3 |
| Paired random seeds | 5 |
| Training dataset sizes | 5 |

## Key Findings

| Metric | Original CNN | Improved CNN |
|---|---:|---:|
| Mean test accuracy | 95.99% | 97.46% |
| Mean validation accuracy | 95.80% | 97.125% |
| Mean corruption accuracy | 78.693% | 75.255% |
| Mean training time | 11.60 s | 156.30 s |

The improved CNN achieved:

- A mean test accuracy improvement of 1.47 percentage points.
- A relative classification error reduction of 36.66%.
- A 95% paired confidence interval of [1.3023, 1.6377] percentage points for the mean test accuracy improvement.
- Improved data efficiency and generalization.
- Greater robustness to image rotation, but reduced robustness to Gaussian noise.

The improved model also required substantially more training time.

These results demonstrate that improvements in classification accuracy do not necessarily translate into improvements across all performance dimensions.

### Statistical Performance Comparison

![Statistical accuracy verification](figures/statistical_accuracy_verification.png)

### Robustness and Accuracy Trade-offs

![Robustness trade-off](figures/robustness_clean_accuracy_tradeoff.png)

### Data Efficiency

![Data efficiency comparison](figures/data_efficiency_sample_comparison.png)

## Research Areas

### 1. Neural Network Architecture

Comparative investigation of baseline, deeper, compact, and residual convolutional neural network architectures, considering classification performance, model complexity, and computational efficiency.

### 2. Optimization

Experimental comparison of Adam, AdamW, and stochastic gradient descent with momentum across different learning rates.

### 3. Regularization and Generalization

Investigation of dropout, weight decay, batch normalization, and data augmentation to evaluate their effects on overfitting and predictive performance.

### 4. Data Efficiency and Sample Complexity

Analysis of model performance across different training dataset sizes using nested, stratified subsets.

### 5. Robustness

Evaluation of model sensitivity to Gaussian noise, image rotation, and brightness transformations.

### 6. Statistical Validation

Evaluation of the original and improved CNN models across five paired random seeds, including confidence interval estimation and statistical hypothesis testing.

### 7. Computational Benchmarking

Investigation of model parameter counts, training time, inference latency, throughput, and memory requirements.

## Dataset

Animal-MNIST, Python package version 0.5.5:

- 10,000 grayscale animal images
- Image resolution: 28 x 28 pixels
- 10 balanced animal classes
- 1,000 images per class

### Dataset Partition

| Partition | Number of Images | Percentage |
|---|---:|---:|
| Training | 7,200 | 72% |
| Validation | 800 | 8% |
| Testing | 2,000 | 20% |
| Total | 10,000 | 100% |

### Animal Classes

Bear, Bird, Cat, Cow, Dog, Elephant, Giraffe, Horse, Sheep, and Zebra.

### Dataset Access

The original dataset can be obtained from the upstream Python package:

```bash
pip install animal-mnist==0.5.5
```

- [Official Animal-MNIST Repository](https://github.com/SinaSR-6/Animal-MNIST)
- [Dataset Attribution](docs/dataset_attribution.md)
- [Original Upstream License](docs/ANIMAL_MNIST_LICENSE.txt)

The original dataset and standalone sample-image visualizations are not distributed through this public repository.

## Repository Structure

| Directory | Description |
|---|---|
| configs/ | Experimental configurations |
| docs/ | Research methodology, findings, and dataset attribution |
| figures/ | Scientific visualizations and comparative analyses |
| notebooks/ | Experimental implementation and analysis |
| results/ | Recorded experimental results and evaluation metrics |

## Technologies and Research Tools

| Technology | Application |
|---|---|
| Python | Experimental implementation |
| PyTorch | Neural network development and training |
| NumPy | Numerical computation |
| Pandas | Experimental data analysis |
| Matplotlib | Scientific visualization |
| Jupyter Notebook | Experimental development |
| Google Colab | Experimental computing environment |
| NVIDIA Tesla T4 GPU | Accelerated model training |
| LaTeX | Scientific manuscript preparation |
| Git and GitHub | Version control and research documentation |

## Research Limitations

The experiments were conducted on a single dataset using fixed dataset partitions. Most exploratory experiments used a single random seed.

The test dataset had also been used in the preceding classification study and therefore does not constitute an independent external evaluation.

The robustness experiments examined selected synthetic image corruptions and do not represent all possible real-world distribution shifts.

Consequently, the findings should be interpreted within the scope of the experimental conditions.

## Reproducibility

The experimental implementation is available in the following Jupyter notebook:

[Animal-MNIST Experimental Study](notebooks/animal_mnist_experimental_study.ipynb)

The public repository includes:

- Experimental source code
- Model configurations
- Recorded experimental results
- Statistical analyses
- Research documentation
- Scientific visualizations

The experiments were conducted using Google Colab with an NVIDIA Tesla T4 GPU and PyTorch.

Some environment-specific paths and dependencies may require adjustment when running the notebook locally.

Trained model checkpoints and dataset files are not currently distributed through this repository.

Independent reproduction of the complete experimental workflow has not yet been verified.

## Future Research

Potential directions for further investigation include:

- Evaluation across additional image classification datasets.
- Investigation of more advanced neural network architectures.
- Improved robustness to noise and distribution shifts.
- Further analysis of computational efficiency.
- Evaluation using independent external test datasets.
- Expanded statistical validation across additional random seeds.

## Acknowledgments

This independent research extends an earlier collaborative Animal-MNIST classification project conducted by Jiyao Yin and Tewodros Tadesse at York University.

The preceding collaborative study provided the initial foundation for the experimental investigations presented in this repository.

The author also acknowledges the creators of Animal-MNIST:

- Sina Mohammadi
- Mohammad Samy Baladram
- Michael R. Zielewski

Their work, titled "Animal silhouette dataset extending the MNIST benchmark," provided the dataset used in this investigation.

## Licensing and Attribution

The upstream Animal-MNIST MIT license is preserved in the documentation directory. This upstream license should not be interpreted as a separate license for the independent research contributions in this repository.

See [Dataset Attribution](docs/dataset_attribution.md) for additional information.

## Research Status

This repository documents an independent research investigation. The accompanying manuscript is a preprint and has not undergone formal peer review.

This public repository provides the experimental implementation, recorded results, and research documentation. The complete original research archive is preserved separately.

## Contact

**Tewodros Tadesse**  
York University  
Toronto, Ontario, Canada

Email: teddybet@my.yorku.ca  
GitHub: [github.com/teddybet](https://github.com/teddybet)
