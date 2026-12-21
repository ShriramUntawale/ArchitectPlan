# 01 - AI Fundamentals for Software Developers

## Learning objectives

Understand the relationship between AI, machine learning, deep learning and generative AI. Explain how models learn, distinguish training from inference, and connect these concepts to application development.

## 1. What is artificial intelligence?

Artificial intelligence (AI) is the field of building systems that perform tasks associated with intelligence, such as planning, recognising patterns, understanding language and making decisions. AI does not always require learning. A chess engine that searches possible moves is an example of AI without necessarily using machine learning.

## 2. AI, ML, deep learning and generative AI

| Concept | Meaning | Example |
| --- | --- | --- |
| AI | Systems performing intelligent tasks | Chess search |
| Machine learning (ML) | Learning patterns from data | Fraud classification |
| Deep learning (DL) | ML using multilayer neural networks | Speech recognition |
| Generative AI | Models that generate new content | Text or image generation |
| Large language model (LLM) | Large model trained to model language | GPT-style model |

```text
Artificial intelligence
  +-- Rule-based systems and search
  +-- Machine learning
      +-- Decision trees, regression, clustering
      +-- Deep learning
          +-- Modern generative language models
          +-- Other neural networks
```

Generative AI describes a capability, not a strict architectural category. Generative models also exist outside deep learning. Not all language models are generative, and not all generative models process language.

## 3. Traditional programming versus machine learning

In traditional programming, developers explicitly encode decision rules. Consider a traffic monitoring service:

```java
if (requestsPerSecond > 5000 && errorRate > 0.10) {
    return TrafficStatus.ABNORMAL;
}
```

This rule is predictable but may miss abnormal traffic at lower request rates. With supervised ML, we provide examples of normal and abnormal traffic. The training algorithm learns a decision function from those examples.

```text
Traditional programming: data + rules -> output
Supervised training:     data + labels -> learned model
Inference:               new data + learned model -> prediction
```

ML does not eliminate software engineering. Developers still implement data pipelines, validation, authorization, monitoring and business rules. Use deterministic code when the requirement can be expressed reliably as explicit rules.

## 4. Types of machine learning

| Type | Learning signal | Example |
| --- | --- | --- |
| Supervised | Known target labels | Classify incidents by severity |
| Unsupervised | Patterns in unlabelled data | Cluster similar subscriber usage patterns |
| Self-supervised | Targets derived from the data | Predict the next token in text |
| Reinforcement learning | Rewards from actions | Learn a game-playing policy |

Self-supervised learning is central to pretraining many generative LLMs. It avoids the need to manually label every token. Reinforcement learning can also be used during post-training, but it is not required for every LLM.

## 5. Features, labels and datasets

Consider this synthetic dataset for traffic classification. These values are illustrative, not production measurements.

| RPS | CPU usage | P99 latency | Label |
| ---: | ---: | ---: | --- |
| 100 | 15% | 50 ms | Normal |
| 500 | 35% | 120 ms | Normal |
| 2000 | 75% | 800 ms | Abnormal |
| 8000 | 98% | 5000 ms | Abnormal |

A feature is an input variable. A label is the target output. A model is a mathematical function with learned parameters. A prediction is the output of that function.

Split data into training, validation and test sets. Train on the first, tune decisions using the second, and reserve the third for final evaluation. For time-series traffic, use chronological splits where appropriate to avoid leaking future information into training.

Overfitting occurs when a model performs well on training examples but poorly on unseen data. Underfitting occurs when the model fails to capture important patterns even in training data.

## 6. How a model learns

Suppose a synthetic service has a linear relationship between RPS and latency. We choose a linear model:

$$
\hat{y} = wx + b
$$

Here, $x$ is RPS, $\hat{y}$ is predicted latency, $w$ is the weight and $b$ is the bias. Training learns the parameters $w$ and $b$.

Assume the bias is fixed at zero for this exercise. Our examples are 100 RPS with 100 ms latency, 200 with 200 ms, 300 with 300 ms, and 400 with 400 ms.

| Weight | Prediction at 400 RPS | Mean squared error across all four examples |
| ---: | ---: | ---: |
| 0.5 | 200 ms | 18750 |
| 0.75 | 300 ms | 4687.5 |
| 1.0 | 400 ms | 0 |
| 1.25 | 500 ms | 4687.5 |

The mean squared error (MSE) measures prediction error:

$$
L = \frac{1}{n}\sum_{i=1}^{n}(\hat{y}_i-y_i)^2
$$

Gradient descent adjusts parameters in the direction that reduces loss:

$$
w_{new} = w_{old} - \eta\frac{\partial L}{\partial w}
$$

The learning rate $\eta$ controls the update size. A large learning rate can overshoot a useful solution. A small learning rate can make training slow. The learning rate is a hyperparameter, while the weight is a learned parameter.

Real service latency is often nonlinear near saturation. Zero training error in this toy example does not establish that the model generalizes to production traffic.

## 7. Neural networks and deep learning

A neuron computes a weighted combination of inputs, adds a bias and applies an activation function:

$$
a = f\left(\sum_i w_i x_i + b\right)
$$

An activation function introduces nonlinearity, allowing networks to represent more complex functions than a stack of linear transformations alone.

```text
Input layer       Hidden layer       Output layer
RPS --------+----> Neuron 1 ----+
CPU --------+----> Neuron 2 ----+----> Anomaly score
Latency ----+----> Neuron 3 ----+
```

A deep neural network has multiple layers of learned transformations. Backpropagation uses the chain rule to calculate gradients through those layers. An optimizer uses those gradients to update parameters. Backpropagation and gradient descent are related but distinct operations.

An epoch is one complete pass through the training dataset. A batch is a subset of examples processed together for a training step.

## 8. Training versus inference

```text
Training:
  Examples -> Forward pass -> Loss -> Gradients -> Parameter update
                  ^                                  |
                  +----------------------------------+

Inference:
  New input -> Trained model -> Prediction
```

| Aspect | Training | Inference |
| --- | --- | --- |
| Purpose | Learn parameters | Use learned parameters |
| Weights | Updated | Normally fixed |
| Input | Training examples | Application input |
| Frequency | Training runs | Each prediction request |

An ordinary LLM API call performs inference. Conversation history can change the output by changing the input context without updating model weights. Fine-tuning is a separate training process.

## 9. Introduction to large language models

Modern generative LLMs commonly use transformer architectures. They learn to predict tokens from context during pretraining. A token is a unit of text represented by an integer ID. It may be a word, part of a word, punctuation or another text fragment.

```text
Input text -> Token IDs -> Embeddings -> Transformer layers
                                             |
                                             v
                                  Next-token distribution
                                             |
                                             v
                                  Select token and repeat
```

An embedding is a numerical vector representation. Transformer attention allows the model to combine information from relevant positions in the input. The output layer produces scores for possible next tokens. A decoding strategy selects a token, appends it and repeats until a stopping condition is reached.

For the input `The capital of India is`, a model may select `New` and then `Delhi`. The exact token boundaries and probabilities depend on the tokenizer and model. This example illustrates the process, not measured model output.

Temperature changes the sampling distribution. Lower temperature generally concentrates probability on higher-scoring tokens. It does not guarantee factual accuracy or deterministic output across deployments.

A context window limits the amount of information the model can process in a request. It is not the same as permanent memory. Model parameters encode learned statistical patterns, not a reliable database of verified facts.

## 10. What this means for application developers

```text
Client -> Spring Boot service -> Model API -> Generated output
                |                                  |
                +--- Authorization and validation-+
```

The application owns authentication, authorization, input validation, business rules, output validation, timeouts, cost limits and monitoring. Treat model output as untrusted input. Never allow a generated answer to bypass access control or execute arbitrary business operations.

Use an LLM for tasks involving ambiguous natural language, such as summarization, extraction and document question answering. Use conventional code for exact calculations, access decisions and contractual business rules. Combine both approaches where appropriate.

## 11. Common misconceptions

| Misconception | Reality |
| --- | --- |
| AI and ML are identical | ML is a subset of AI. |
| Every AI system uses neural networks | Search and rule-based systems can also be AI. |
| API requests train the model | Ordinary requests perform inference. |
| LLMs always search the internet | External retrieval requires additional capabilities. |
| A confident answer is correct | Models can generate plausible false claims. |
| Low temperature eliminates hallucinations | Sampling settings do not establish factual correctness. |
| More data guarantees better results | Quality, relevance, architecture and objectives matter. |

## 12. Presentation speaker notes

Start with a familiar Java rule for traffic classification. Ask the audience how they would maintain that rule if traffic patterns changed across regions. Introduce learning from examples as an alternative, not a replacement for deterministic programming.

Use the linear model to show how a parameter changes to reduce loss. Explain that neural networks extend this principle with many parameters and nonlinear transformations. Then distinguish training from inference and connect inference to an ordinary REST API call.

Close with the engineering boundary: the model generates predictions or content, while the application remains responsible for correctness, security and business decisions.

## 13. Self-assessment

1. Can AI exist without ML?
2. What is the difference between a feature and a label?
3. How does a parameter differ from a hyperparameter?
4. What is the difference between backpropagation and gradient descent?
5. Why does zero training loss not guarantee production accuracy?
6. Does adding conversation history update model weights?
7. Why should an application validate LLM output?
8. When should a developer prefer deterministic code over AI?

### Answer key

1. Yes. Search and rule-based AI are examples.
2. A feature is an input and a label is a training target.
3. Training learns parameters. Hyperparameters configure the learning process or model design.
4. Backpropagation computes gradients. Gradient descent uses gradients to update parameters.
5. The model may overfit or encounter a different production data distribution.
6. No. History changes the input context during ordinary inference.
7. Generated output can be incorrect, malformed or unsafe to execute.
8. Prefer deterministic code for exact rules, calculations and security decisions.

## 14. Learning resources

- [Selected beginner AI video](https://www.youtube.com/watch?v=D1eL1EnxXXQ)
- [Google Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course)
- [3Blue1Brown neural networks](https://www.3blue1brown.com/topics/neural-networks)
- [Andrej Karpathy: Intro to Large Language Models](https://www.youtube.com/watch?v=zjkBMFhNj_g)
- [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/)

These notes consolidate the fundamentals discussed in our learning session. They are not a verified transcript or chapter-by-chapter summary of the selected video.
