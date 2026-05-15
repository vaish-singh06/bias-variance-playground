1. Objective of the Failed Experiment

The objective of this experiment was to test whether increasing model complexity always improves performance.
A deep neural network (MLP) was trained on a small, noisy dataset to observe its generalization behavior.

2. Experiment Setup

Dataset

Synthetic regression dataset:

𝑦 = sin(𝑥) + noise


Number of samples: 40

Noise level: 0.7 (high noise)

Model

Model type: Neural Network (MLP)

Hidden layers: 5

Units per layer: 200

Learning rate: 0.01

Epochs: 2500

3. Observed Results
Metric	Value
Training Error	Low
Validation Error	High
Overfitting Detected	Yes

Observation

The training error was significantly lower than the validation error.

The model fit the training data extremely well but failed to generalize to unseen data.

This behavior was automatically detected by the system as overfitting.

4. Why the Experiment Failed

The experiment failed due to the following reasons:

Excessive Model Capacity
The neural network had too many parameters relative to the dataset size.

High Noise in Data
Noise dominated the true signal, making generalization difficult.

Insufficient Training Samples
With very few samples, the model memorized noise patterns instead of learning the underlying function.

This resulted in high variance, a classic overfitting scenario.

5. Corrective Actions and Fixes

The following corrective steps were identified and suggested by the system:

Reduce model complexity (fewer layers or neurons)

Increase dataset size

Apply regularization techniques

Use early stopping to prevent memorization

After reducing network size and noise, validation performance improved significantly.

6. Key Learning Outcome

This failure case demonstrates that:

Increasing model complexity does not always improve performance.

Complex models can severely overfit when data is noisy or insufficient.

Bias–variance tradeoff must be carefully balanced based on data quality.

This experiment reinforced the importance of selecting appropriate model complexity rather than maximizing capacity.

7. Conclusion

The failure experiment successfully highlighted an important real-world machine learning issue:
overfitting due to high variance.

By analyzing this failure, the system demonstrates not only prediction capability but also interpretability and decision support, aligning with the project’s learning objectives.