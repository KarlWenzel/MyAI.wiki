Machine Learning is about building systems that can learn from data.  Learning means getting better at some task, given some performance measure.

### Regarding supervision
- Supervised Learning
  - Regression (e.g. Linear Regression, Decision Trees, Random Forests)
  - Classification
- Unsupervised Learning (e.g. clustering, visualization, dimensionality reduction, association rule learning)
- Semisupervised Learning
- Reinforcement Learning

### Regarding the training data stream
- Batch Learning (trains on full data set in one big step)
- Online Learning (takes incremental data)
  - Out-of-core learning - does not need to fit fully dataset in one machine

### Regarding how to generalize
- Instance-Based Learning (search for similarity to a prototype)
- Model-Based Learning (determine prediction)
  - Model parameters vs. hyperparameters
  - Minimize cost/error

### Training, Validation, Testing Data
- Test data is separated early, and is not to be used until the training model is developed
- Validation data is split off from the training data and used iteratively during training
  - [Cross-validation](https://en.wikipedia.org/wiki/Cross-validation_(statistics)) is a strategy where the training data is separated into groups and different training runs are made with rotating groups used for validation.

### ML Challenges
- Insufficient training data
- Nonrepresentative training data
- Poor quality training data
- Irrelevant features in training data
- Overfitting / Underfitting
