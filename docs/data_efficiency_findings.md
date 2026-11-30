# Phase 6: Data Efficiency and Sample Complexity

## 1. Research Objective

Investigate the relationship between training dataset
size, classification performance, generalization,
and computational cost.

Compare the original CNN against the improved CNN
using controlled, nested training subsets.

## 2. Experimental Design

Two model configurations were evaluated:

Original CNN:
- Architecture: BaselineCNN
- Dropout: 0.3
- Parameters: 421,642
- Data augmentation: Disabled
- Batch normalization: Disabled

Improved CNN:
- Architecture: BatchNormCNN
- Dropout: 0.3
- Parameters: 421,834
- Data augmentation: Enabled
- Batch normalization: Enabled

Both configurations used Adam with a learning rate
of 0.001, batch size 64, maximum 30 epochs,
early stopping patience 6, and random seed 42.

## 3. Dataset Construction

Five nested, stratified training subsets were created.

| Fraction | Images | Images per class |
|---|---:|---:|
| 10% | 720 | 72 |
| 25% | 1,800 | 180 |
| 50% | 3,600 | 360 |
| 75% | 5,400 | 540 |
| 100% | 7,200 | 720 |

Each larger subset contained all samples from the
smaller subsets.

The validation dataset remained fixed at 800 images.

Subset indices were saved for reproducibility.

Eight new experiments were conducted, and two
existing full-dataset results were reused.

## 4. Classification Performance

| Fraction | Original CNN | Improved CNN | Gain (pp) |
|---|---:|---:|---:|
| 10% | 85.125% | 88.500% | 3.375 |
| 25% | 90.500% | 92.375% | 1.875 |
| 50% | 93.375% | 94.750% | 1.375 |
| 75% | 95.000% | 96.000% | 1.000 |
| 100% | 96.375% | 97.375% | 1.000 |

The improved CNN achieved higher validation accuracy
at every tested training dataset size.

The largest improvement occurred in the lowest-data
configuration, suggesting that combined regularization
is particularly beneficial when training data is limited.

Both models exhibited diminishing marginal accuracy
improvements as the training dataset increased.

## 5. Generalization Analysis

| Fraction | Original Gap (pp) | Improved Gap (pp) |
|---|---:|---:|
| 10% | 13.486 | 3.444 |
| 25% | 8.889 | 2.403 |
| 50% | 6.125 | 1.444 |
| 75% | 4.833 | 0.630 |
| 100% | 3.611 | 1.139 |

Combined regularization reduced the generalization
gap at every tested dataset size.

The largest relative reduction was approximately
86.97%, observed at the 75% training fraction.

The improved CNN exhibited less evidence of
overfitting under low-data conditions.

## 6. Validation Loss

| Fraction | Original CNN | Improved CNN |
|---|---:|---:|
| 10% | 0.578000 | 0.422108 |
| 25% | 0.354017 | 0.277345 |
| 50% | 0.258890 | 0.201693 |
| 75% | 0.164042 | 0.147686 |
| 100% | 0.174689 | 0.096529 |

The improved CNN achieved lower validation
cross-entropy loss at every dataset size.

## 7. Sample Efficiency

The improved CNN trained on 5,400 images achieved
96.000% validation accuracy.

The original CNN trained on 7,200 images achieved
96.375% validation accuracy.

The improved CNN therefore approached the full-data
baseline using 25% fewer original training images.

The remaining difference was 0.375 percentage points,
equivalent to three validation images.

The improved CNN did not fully match or exceed
the full-data baseline at the 75% training fraction.

## 8. Computational Trade-offs

| Fraction | Original Time (s) | Improved Time (s) |
|---|---:|---:|
| 10% | 2.42 | 15.86 |
| 25% | 6.31 | 35.67 |
| 50% | 5.24 | 53.84 |
| 75% | 8.28 | 112.54 |
| 100% | 12.90 | 175.50 |

Improved sample efficiency did not translate into
improved computational efficiency.

Online augmentation is a likely major contributor
to the additional training cost, although its cost
was not independently profiled.

Training times were not strictly monotonic for the
original CNN. Runtime variability and early stopping
may contribute to this observation.

## 9. Limitations

All experiments used one training seed and one
nested subset selection seed.

The maximum epoch budget was fixed, but the number
of gradient updates varied across dataset sizes.

Consequently, dataset size and optimization budget
were not independently controlled.

The improved CNN combined augmentation and batch
normalization, preventing isolation of their
individual effects within this phase.

Repeated validation-based model selection may
introduce selection bias.

Statistical significance and equivalence have not
been established.

No new test-set evaluation was performed.

## 10. Conclusion

The improved CNN demonstrated consistently higher
validation accuracy, lower validation loss, and
smaller generalization gaps across all tested
training dataset sizes.

The largest accuracy benefit occurred under
limited-data conditions.

These findings provide preliminary evidence that
combined regularization improves empirical sample
efficiency on Animal-MNIST, although it introduces
substantial additional training cost.