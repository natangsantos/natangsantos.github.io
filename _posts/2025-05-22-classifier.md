---
title: Multi-layer Perceptron
date: 2025-02-10
categories: [Classifier]
tags: [ML, IDS, Classifier]
author: Natan Gil dos Santos
---

# Multi-Layer Perceptron (MLP): The Basics

A **Multi-Layer Perceptron (MLP)** is a foundational class of feedforward artificial neural network. It extends the single-layer perceptron by stacking multiple layers of interconnected nodes (neurons) with non-linear activation functions, allowing it to model complex, non-linear relationships in tabular, structured, or feature-engineered data.

---

## 1. Architecture

An MLP is organized into directed, acyclic layers:

1. **Input Layer:** Receives the raw feature vector $x \in \mathbb{R}^d$. Each node corresponds to one feature.
2. **Hidden Layers:** One or more intermediate layers where each neuron computes a weighted sum of the previous layer's outputs plus a bias, then applies a non-linear activation function.
3. **Output Layer:** Produces the final prediction $\hat{y}$. Its size and activation depend on the task:
   - **Regression:** 1 (or $k$) linear units.
   - **Binary classification:** 1 unit with a sigmoid activation.
   - **Multi-class classification:** $C$ units with a softmax activation.

In a **fully connected (dense)** MLP, every neuron in layer $l$ connects to every neuron in layer $l + 1$.

---

## 2. How a Single Neuron Works

For a neuron in layer $l$:

$$z^{(l)} = W^{(l)} a^{(l-1)} + b^{(l)}$$

$$a^{(l)} = \sigma\left(z^{(l)}\right)$$

- $a^{(l-1)}$: Activations from the previous layer (with $a^{(0)} = x$).
- $W^{(l)}$: Weight matrix connecting layer $l - 1$ to layer $l$.
- $b^{(l)}$: Bias vector.
- $\sigma(\cdot)$: Element-wise non-linear activation function.

---

## 3. Common Activation Functions

Without non-linear activations, stacking linear layers collapses into a single linear transformation—losing the main advantage of depth.

| Function | Formula | Typical Use / Notes |
| :--- | :--- | :--- |
| **ReLU** | $\max(0, z)$ | Default for hidden layers; fast, avoids vanishing gradients for $z > 0$, can suffer from "dying" neurons. |
| **GELU / SiLU (Swish)** | Smooth gated variants | Common in modern architectures; often slightly smoother optimization than ReLU. |
| **Leaky ReLU** | $\max(\alpha z, z)$ | Small slope $\alpha$ for $z < 0$ helps keep gradients alive. |
| **Tanh** | $\frac{e^z - e^{-z}}{e^z + e^{-z}}$ | Zero-centered output in $(-1, 1)$; can saturate in deep networks. |
| **Sigmoid** | $\frac{1}{1 + e^{-z}}$ | Output in $(0, 1)$; standard for binary classification outputs. |
| **Softmax** | $\frac{e^{z_i}}{\sum_j e^{z_j}}$ | Output layer for mutually exclusive multi-class probabilities. |

---

## 4. Training Process

Training an MLP means finding parameters $\theta = \{W^{(l)}, b^{(l)}\}$ that minimize a **loss function** $\mathcal{L}(y, \hat{y})$ (e.g., MSE for regression, cross-entropy for classification).

1. **Forward Pass:** Compute activations layer by layer from $x$ to $\hat{y}$ and evaluate $\mathcal{L}(y, \hat{y})$.
2. **Backpropagation:** Use the chain rule to compute gradients $\frac{\partial \mathcal{L}}{\partial W^{(l)}}$ and $\frac{\partial \mathcal{L}}{\partial b^{(l)}}$ from the output back to the input.
3. **Parameter Update:** Adjust weights and biases using an optimizer (e.g., SGD with momentum, Adam, AdamW) and a learning rate $\eta$:
   $$\theta \leftarrow \theta - \eta \nabla_\theta \mathcal{L}$$
4. **Iteration:** Repeat over mini-batches across multiple **epochs** until validation performance stabilizes.

---

## 5. Key Concepts & Practical Pitfalls

- **Universal Approximation (in theory):** A sufficiently wide MLP with non-linear activations can approximate continuous functions on compact domains, though depth and good inductive bias often matter more in practice.
- **Overfitting:** High capacity can memorize training data. Mitigate with train/validation splits, **weight decay (L2)**, **dropout**, **early stopping**, and more/cleaner data.
- **Feature Scaling:** Standardizing or normalizing inputs (e.g., zero mean, unit variance) makes gradient descent much more stable.
- **Initialization & Normalization:** Proper weight initialization (e.g., He/Kaiming for ReLU) and **BatchNorm / LayerNorm** help stabilize training.

---

## 6. Strengths and Limitations

**Strengths**
- Flexible function approximator for non-linear tabular and embedding-based tasks.
- Integrates naturally into end-to-end differentiable pipelines (and serves as the feed-forward block inside Transformers).

**Limitations**
- Lacks strong spatial or sequential inductive bias (CNNs and RNNs/attention are usually preferred for raw images, audio, or long sequences).
- Sensitive to hyperparameter choices, feature scaling, and class imbalance.
- On medium/small tabular datasets, gradient-boosted trees (e.g., XGBoost, LightGBM, CatBoost) often match or beat MLPs with less tuning.