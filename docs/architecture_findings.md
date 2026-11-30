
# Phase 3: CNN Architecture Comparison

## Objective

Investigate how convolutional depth, global average
pooling, and residual connections influence classification
performance and computational efficiency on Animal-MNIST.

## Experimental Conditions

- Training samples: 7200
- Validation samples: 800
- Optimizer: Adam
- Learning rate: 0.001
- Batch size: 64
- Maximum epochs: 30
- Early stopping patience: 6
- Dropout: 0.3
- Random seed: 42
- GPU: Tesla T4

## Experimental Results

| Architecture | Parameters | Validation Accuracy |
|---|---:|---:|
| Baseline CNN | 421642 | 96.375% |
| Deeper CNN | 467818 | 96.250% |
| Compact GAP CNN | 28426 | 81.375% |
| Residual CNN | 467818 | 95.875% |

## Finding 1: Convolutional Depth

Increasing convolutional depth from two to four layers
increased parameter count by approximately 10.95%.
However, validation accuracy decreased by 0.125
percentage points in this trial.

Additional depth did not provide an observed accuracy
improvement under the selected experimental conditions.

## Finding 2: Global Average Pooling

Global average pooling reduced the parameter count
by approximately 93.26%.

However, validation accuracy decreased by 15 percentage
points compared with the baseline CNN.

The compact architecture achieved the highest measured
batch-64 inference throughput.

Its learning curve suggests that additional training
may be beneficial. Loss of spatial information and
reduced representational capacity are also possible
explanations for its lower accuracy.

## Finding 3: Residual Connections

The residual CNN and deeper CNN contained identical
numbers of trainable parameters.

The residual CNN reached 95% validation accuracy at
epoch 11, compared with epoch 15 for the deeper CNN.

However, its maximum validation accuracy was lower
by 0.375 percentage points.

Residual connections accelerated early learning in
this trial without improving peak validation accuracy.

## Finding 4: Computational Efficiency

Parameter count alone did not determine inference
latency, throughput, or activation memory requirements.

The compact CNN reduced parameter storage substantially,
but its throughput improvement was not proportional
to the parameter reduction.

The residual CNN required approximately twice the
additional batch-64 inference memory of the deeper CNN.

## Preliminary Conclusion

The baseline CNN achieved the highest validation
accuracy under the selected experimental conditions.

The compact GAP CNN demonstrated a substantial
accuracy-efficiency trade-off.

Residual connections improved early learning speed,
but did not improve peak validation accuracy.

## Limitations

- All experiments used a single random seed.
- Statistical significance has not been established.
- Architectures may require different optimal hyperparameters.
- The compact CNN may benefit from longer training.
- Computational benchmarks require repeated measurements.
- Architecture selection used validation data only.
- No new test-set evaluation was performed.
