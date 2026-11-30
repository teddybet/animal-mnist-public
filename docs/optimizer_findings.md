
# Phase 4: Optimization Algorithms

## Objective

Investigate the influence of optimization algorithms
and learning rates on neural network convergence,
classification performance, and generalization.

## Experimental Conditions

- Architecture: BaselineCNN
- Trainable parameters: 421642
- Training samples: 7200
- Validation samples: 800
- Batch size: 64
- Maximum epochs: 30
- Early stopping patience: 6
- Dropout: 0.3
- Weight decay: 0
- SGD momentum: 0.9
- Random seed: 42
- GPU: Tesla T4

## Experimental Results

| Optimizer | Learning Rate | Validation Accuracy |
|---|---:|---:|
| Adam | 0.0001 | 91.750% |
| Adam | 0.001 | 96.375% |
| Adam | 0.01 | 92.500% |
| AdamW | 0.0001 | 91.750% |
| AdamW | 0.001 | 96.375% |
| AdamW | 0.01 | 92.500% |
| SGD | 0.001 | 88.250% |
| SGD | 0.01 | 95.250% |
| SGD | 0.1 | 93.500% |

## Finding 1: Learning Rate Sensitivity

The best tested learning rate for Adam and AdamW
was 0.001, whereas SGD performed best at 0.01.

Both smaller and larger learning rates reduced
validation accuracy relative to the best tested
configuration of each optimizer.

This demonstrates the importance of learning rate
selection within a fixed training budget.

## Finding 2: Adam and AdamW Equivalence

Adam and AdamW produced identical reported
classification metrics at corresponding learning rates.

This is consistent with their mathematical equivalence
when weight decay is disabled and other settings match.

Their differences will be investigated further
when weight decay is introduced.

## Finding 3: Adaptive Optimization versus SGD

Adam and AdamW demonstrated faster initial learning
than SGD in the selected configurations.

The best SGD configuration achieved 95.250%
validation accuracy, compared with 96.375%
for Adam and AdamW.

The difference was 1.125 percentage points,
corresponding to nine validation images.

## Finding 4: Generalization Gap

SGD with a learning rate of 0.001 achieved the
smallest generalization gap of 1.0417 percentage points.

However, it also achieved the lowest validation
accuracy of 88.250%.

This illustrates why the generalization gap must
be interpreted alongside training accuracy,
validation accuracy, and convergence behavior.

## Preliminary Conclusion

Adam with a learning rate of 0.001 is retained
as the reference optimizer for subsequent experiments.

AdamW achieved equivalent performance under
zero weight decay.

SGD remained competitive when an appropriate
learning rate was selected.

## Limitations

- All experiments used a single random seed.
- Only three learning rates per optimizer were tested.
- The maximum training budget was limited to 30 epochs.
- Optimizer-specific learning rate schedules were not tested.
- Statistical significance has not been established.
- Computational timing may be affected by runtime variability.
- No new test-set evaluation was performed.
