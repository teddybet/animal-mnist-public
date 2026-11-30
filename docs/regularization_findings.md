# Phase 5: Regularization and Generalization

## 1. Objective

Investigate the effects of dropout, weight decay, data
augmentation, and batch normalization on classification
performance, generalization, and computational efficiency.

## 2. Experimental Protocol

- Dataset: Animal-MNIST
- Training samples: 7,200
- Validation samples: 800
- Reserved test samples: 2,000
- Random seed: 42
- Learning rate: 0.001
- Batch size: 64
- Maximum epochs: 30
- Early stopping patience: 6
- Model selection: highest validation accuracy
- Hardware: NVIDIA Tesla T4

Final training and validation metrics were calculated
using clean images in evaluation mode.

## 3. Framework Corrections

The original model factory did not pass the configured
dropout probability to the architecture constructor.

This issue was corrected before conducting the dropout
experiments. All 12 architecture-dropout configuration
checks passed.

The optimizer factory correctly applied all eight tested
Adam and AdamW weight decay configurations.

The data loading framework was modified to separate
augmented training images from clean training evaluation.

## 4. Dropout Findings

Dropout probabilities of 0.0, 0.3, and 0.5 were evaluated.

| Dropout | Validation Accuracy | Validation Loss | Gap (pp) |
|---|---:|---:|---:|
| 0.0 | 95.000% | 0.224478 | 5.000 |
| 0.3 | 96.375% | 0.174689 | 3.611 |
| 0.5 | 95.625% | 0.135728 | 4.167 |

Moderate dropout achieved the highest validation accuracy
and smallest generalization gap.

Stronger dropout achieved the lowest validation loss,
demonstrating that classification accuracy and
cross-entropy loss can favor different configurations.

## 5. Weight Decay Findings

Adam and AdamW were evaluated using weight decay values
of 0, 1e-5, 1e-4, and 1e-3.

Increasing conventional L2 regularization reduced
validation accuracy for Adam.

AdamW achieved higher validation accuracy than Adam
at every tested nonzero weight decay strength.

However, neither optimizer improved upon the baseline
validation accuracy through nonzero weight decay.

Zero weight decay was retained for subsequent experiments.

## 6. Data Augmentation Findings

Training-only augmentation included:

- Random rotation of up to 10 degrees
- Random translation of up to 10 percent
- Horizontal flipping with probability 0.5
- Random brightness adjustment of 10 percent
- Bilinear interpolation
- Zero-valued image padding

Data augmentation increased validation accuracy from
96.375% to 97.125%.

The generalization gap decreased from 3.611 to
0.667 percentage points, a relative reduction of
approximately 81.54%.

Validation classification errors decreased from 29 to 23.

Training time increased from 12.90 to 167.12 seconds.

Visual inspection revealed occasional clipping of
animal features near image boundaries.

## 7. Batch Normalization Findings

Batch normalization was introduced after each
convolutional layer and before ReLU activation.

The architecture introduced 192 additional trainable
parameters, increasing the total from 421,642 to 421,834.

Validation accuracy increased to 96.500%.

Validation loss decreased from 0.174689 to 0.120753.

The best validation accuracy was reached at epoch 13,
compared with epoch 29 for the baseline.

## 8. Combined Regularization

A 2 x 2 factorial comparison investigated the individual
and combined effects of augmentation and batch normalization.

| Configuration | Accuracy | Loss | Gap (pp) |
|---|---:|---:|---:|
| Baseline | 96.375% | 0.174689 | 3.611 |
| Augmentation | 97.125% | 0.097569 | 0.667 |
| BatchNorm | 96.500% | 0.120753 | 3.375 |
| Combined | 97.375% | 0.096529 | 1.139 |

The observed interaction effect was:

97.375 - 97.125 - 96.500 + 96.375 = 0.125 pp

The combined model achieved the highest validation
accuracy and macro F1 score.

Compared with the baseline, validation errors decreased
from 29 to 21, a relative reduction of 27.59%.

## 9. Computational Trade-offs

| Configuration | Training Time | Validation Accuracy |
|---|---:|---:|
| Baseline | 12.90 s | 96.375% |
| Augmentation | 167.12 s | 97.125% |
| BatchNorm | 10.23 s | 96.500% |
| Combined | 175.50 s | 97.375% |

Augmentation introduced substantial training overhead
without increasing model parameter count.

Batch normalization reached a slightly higher validation
accuracy in less total observed training time.

These timing comparisons are preliminary because
training duration varies and early stopping resulted
in different numbers of completed epochs.

## 10. Preliminary Improved Model

Selected experiment: REG-011

- Architecture: BatchNormCNN
- Optimizer: Adam
- Learning rate: 0.001
- Dropout: 0.3
- Weight decay: 0.0
- Data augmentation: Enabled
- Batch normalization: Enabled
- Parameters: 421,834
- Validation accuracy: 97.375%
- Macro F1: 97.3914%
- Validation loss: 0.096529
- Generalization gap: 1.1389 percentage points

## 11. Limitations

All regularization experiments were conducted using
a single random seed.

Repeated use of the validation dataset for configuration
selection may introduce validation selection bias.

Statistical significance has not yet been established.

The original project previously evaluated the test set.
No new test-set evaluation was performed in this phase.

The selected improved model remains provisional until
multi-seed verification and statistical analysis.

Weight decay plots use categorical horizontal spacing.

The factorial accuracy plot uses a truncated vertical axis.

## 12. Conclusion

Data augmentation produced the largest individual
improvement in validation accuracy and generalization.

Combining augmentation and batch normalization achieved
the highest observed validation accuracy of 97.375%.

The results demonstrate the importance of investigating
regularization, optimization, and computational cost
rather than classification accuracy alone.