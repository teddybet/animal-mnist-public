# Phase 7: Robustness Investigation

## 1. Research Objective

Investigate whether improvements in clean-image
classification accuracy translate into improved
robustness under input corruption.

## 2. Experimental Design

Two previously trained CNN models were evaluated:

Original CNN (BASE-001):
- Clean validation accuracy: 96.375%
- Parameters: 421,642

Improved CNN (REG-011):
- Clean validation accuracy: 97.375%
- Parameters: 421,834
- Batch normalization and training augmentation

Both models were restored from saved checkpoints.
Clean validation performance was verified before
conducting robustness experiments.

No additional training was performed.

Both models received identical corrupted validation
images, using the same 800 validation samples.

## 3. Gaussian Noise Robustness

| Noise standard deviation | Original CNN | Improved CNN |
|---|---:|---:|
| 0.00 | 96.375% | 97.375% |
| 0.05 | 95.875% | 95.125% |
| 0.10 | 94.500% | 81.125% |
| 0.15 | 85.000% | 50.125% |
| 0.20 | 50.000% | 28.000% |

The original CNN demonstrated greater robustness
at every nonzero Gaussian noise severity.

The largest accuracy difference was 34.875
percentage points at a noise standard deviation
of 0.15.

Mean accuracy across nonzero noise levels:
- Original CNN: 81.344%
- Improved CNN: 63.594%

Potential explanations include activation
distribution shifts, batch normalization
sensitivity, and the absence of Gaussian noise
during training augmentation.

These explanations remain unverified hypotheses.

## 4. Image Rotation Robustness

| Absolute angle | Original CNN | Improved CNN |
|---|---:|---:|
| 0 degrees | 96.375% | 97.375% |
| 5 degrees | 94.313% | 96.875% |
| 10 degrees | 91.125% | 96.875% |
| 15 degrees | 84.250% | 94.688% |
| 30 degrees | 51.500% | 60.250% |

Positive and negative rotation angles were
evaluated separately and averaged by absolute
rotation severity.

The improved CNN outperformed the original CNN
at every tested rotation angle.

Mean accuracy across nonzero rotation angles:
- Original CNN: 80.297%
- Improved CNN: 87.172%

The findings are consistent with the expected
benefits of geometric training augmentation.

However, both models remain vulnerable to
large rotations.

## 5. Brightness Robustness

| Brightness factor | Original CNN | Improved CNN |
|---|---:|---:|
| 0.50 | 22.250% | 21.500% |
| 0.75 | 87.250% | 89.375% |
| 1.00 | 96.375% | 97.375% |
| 1.25 | 95.500% | 96.125% |
| 1.50 | 92.750% | 93.000% |

Both models were highly vulnerable to severe
darkening.

Increasing brightness produced considerably
less accuracy degradation than decreasing
brightness.

Mean accuracy across non-clean brightness levels:
- Original CNN: 74.438%
- Improved CNN: 75.000%

At a brightness factor of 0.50, the improved CNN
produced substantially higher cross-entropy loss
despite similar classification accuracy.

## 6. Consolidated Robustness Results

| Corruption | Original CNN | Improved CNN |
|---|---:|---:|
| Gaussian noise | 81.344% | 63.594% |
| Rotation | 80.297% | 87.172% |
| Brightness | 74.438% | 75.000% |
| Equally weighted mean | 78.693% | 75.255% |

The overall robustness score assigns equal
weight to the three corruption categories.

Clean conditions are excluded from the
corruption averages.

The score depends on the selected corruption
types, severity levels, and weighting scheme.

## 7. Clean Accuracy and Robustness Trade-off

The improved CNN increased clean validation
accuracy by 1.000 percentage point.

However, its equally weighted mean corruption
accuracy decreased by approximately 3.438
percentage points.

The improved CNN demonstrated stronger rotation
robustness, comparable brightness robustness,
and substantially weaker Gaussian noise robustness.

These findings indicate that robustness is
transformation-dependent and that higher clean
classification accuracy does not necessarily
imply greater robustness.

## 8. Limitations

- One trained checkpoint per model was evaluated.
- One Gaussian noise realization was used.
- Synthetic corruptions do not represent every
  possible real-world distribution shift.
- Augmentation and batch normalization effects
  were not independently isolated in this phase.
- Statistical significance has not been established.
- Rotation and brightness transformations overlap
  with training augmentation.
- Repeated validation-based model selection may
  introduce selection bias.
- No new test-set evaluation was conducted.

## 9. Conclusion

The robustness experiments demonstrate the
importance of evaluating neural networks beyond
clean classification accuracy.

Combined regularization improved clean-image
classification and geometric robustness but
did not provide universal resistance to input
corruption.

Model evaluation should therefore consider
multiple performance dimensions, including
generalization, computational efficiency,
sample efficiency, and corruption robustness.