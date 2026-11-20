# Fashion-MNIST Image Classifier with TensorFlow

A small fully connected neural network that classifies the 10 clothing categories of [Fashion-MNIST](https://github.com/zalandoresearch/fashion-mnist) (28×28 grayscale images).

**Pipeline:** TensorFlow Datasets loading → normalization to [0, 1] → batching (32) → `Flatten → Dense(64, ReLU) → Dense(10, softmax)` → Adam optimizer with sparse categorical cross-entropy.

**Result:** about **87 % test accuracy** after 5 epochs. A custom Keras callback stops training once training accuracy passes 90 %.

Open [`computer_vision_.ipynb`](computer_vision_.ipynb) to see the code and outputs. It runs top to bottom with `tensorflow` and `tensorflow-datasets` installed.
