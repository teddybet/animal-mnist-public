# Final Research Conclusion

## Research Overview

This study investigated neural network architecture,
optimization, regularization, data efficiency,
generalization, robustness, and computational trade-offs
using the Animal-MNIST dataset.

The investigation extended the original course project
through 39 distinct training configurations,
38 robustness model-condition evaluations, and
10 final test evaluations.

## Principal Findings

1. Increasing architectural complexity did not
   necessarily improve classification accuracy.

2. Adam with a learning rate of 0.001 achieved the
   strongest validation accuracy among the tested
   optimizer configurations.

3. Combining batch normalization and data augmentation
   improved classification performance while maintaining
   nearly the same number of trainable parameters.

4. The improved CNN consistently outperformed the
   original CNN across all investigated training
   dataset sizes in the seed-42 experiments.

5. Improved clean classification accuracy did not
   guarantee improved robustness against every
   type of input corruption.

## Final Test Performance

Original CNN:
- Mean accuracy: 95.990%
- Mean macro precision: 96.0405%
- Mean macro recall: 95.990%
- Mean macro F1: 95.9888%
- Mean test loss: 0.143496
- Accuracy standard deviation: 0.4263 percentage points
- 95% confidence interval: [95.4607%, 96.5193%]

Improved CNN:
- Mean accuracy: 97.460%
- Mean macro precision: 97.5201%
- Mean macro recall: 97.460%
- Mean macro F1: 97.4698%
- Mean test loss: 0.084139
- Accuracy standard deviation: 0.3229 percentage points
- 95% confidence interval: [97.0591%, 97.8609%]

## Statistical Verification

The improved CNN outperformed the original CNN
across all five evaluated random seeds.

- Mean improvement: 1.470 percentage points
- Relative classification error reduction: 36.66%
- Paired improvement standard deviation: 0.1351 pp
- Paired 95% confidence interval: [1.3023, 1.6377] pp
- Paired t-statistic: 24.3316
- Degrees of freedom: 4
- Paired t-test p-value: 0.0000169275
- Exact sign-test p-value: 0.0625

The paired t-test provides evidence of improved
performance under the experimental conditions.
However, the exact sign test does not reach the
0.05 significance threshold.

The confidence intervals characterize variability
across training seeds on a fixed test dataset,
rather than uncertainty across independent datasets.

## Robustness Trade-offs

The improved CNN achieved greater robustness against
image rotation but substantially weaker robustness
against Gaussian noise.

Mean corrupted validation accuracy:

Gaussian noise:
- Original CNN: 81.34375%
- Improved CNN: 63.59375%

Rotation:
- Original CNN: 80.296875%
- Improved CNN: 87.171875%

Brightness:
- Original CNN: 74.4375%
- Improved CNN: 75.0000%

Equal-category overall corruption accuracy:
- Original CNN: 78.6927%
- Improved CNN: 75.2552%

These results demonstrate that improvements in clean
classification accuracy do not necessarily translate
into universal robustness improvements.

## Computational Trade-offs

The original CNN contains 421,642 trainable parameters,
while the improved CNN contains 421,834 parameters.

The improved model increases parameter count by
approximately 0.046%.

However, the combined training configuration required
substantially more training time in the seed-42
experiment. A complete inference benchmark comparison
of the final models remains outstanding.

## Research Limitations

- Only one dataset was investigated.
- Only five random seeds were used for final verification.
- All seeds used the same dataset partition.
- Most exploratory experiments used a single seed.
- Robustness experiments used seed-42 checkpoints.
- Gaussian noise evaluation used one realization.
- The overall corruption score depends on the selected
  corruption severities and category weighting.
- The test partition had been used in the original
  collaborative course project.
- The improved configuration was selected through
  validation-based exploratory experiments.
- Seed 42 was reused from the exploratory stage.
- Near-duplicate image detection was not completed.
- Historical baseline reporting discrepancies remain.
- Sample-level paired statistical inference remains
  incomplete.
- Interpretability and calibration were not investigated.
- The complete final-model inference benchmark remains
  outstanding.

## Future Research

Future investigations could examine:

- Noise-aware data augmentation.
- Alternative normalization techniques.
- Adversarial and corruption-aware training.
- Additional random seeds and independent datasets.
- Model calibration and uncertainty estimation.
- Explainable artificial intelligence techniques.
- Sample-level paired bootstrap and McNemar analysis.
- More comprehensive computational benchmarking.

## Final Conclusion

The investigation demonstrates that carefully selected
regularization and data augmentation techniques can
improve classification performance without substantially
increasing neural network parameter count.

The improved CNN achieved a mean test accuracy of
97.46%, compared with 95.99% for the original CNN,
representing a relative classification error reduction
of approximately 36.66%.

Nevertheless, improvements in classification accuracy
were accompanied by increased training costs and
reduced robustness against Gaussian noise.

These findings emphasize the importance of evaluating
machine learning models through multiple complementary
dimensions, including accuracy, generalization,
robustness, data efficiency, and computational cost.

The conclusions apply to the investigated dataset,
model configurations, and experimental protocol.