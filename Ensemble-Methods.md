Ensemble methods are techniques that combine multiple machine learning models to achieve better performance and robustness than a single model. They leverage the wisdom of the crowd, exploiting the diversity of the individual models to reduce the overall error and improve generalization. The following are some common ensemble methods used in machine learning:

### Bagging (Bootstrap Aggregating)
Bagging is an ensemble method that aims to reduce the variance of the individual models by training them on different bootstrap samples of the dataset. A bootstrap sample is obtained by randomly sampling the dataset with replacement. The individual models are typically trained independently, and their predictions are combined through averaging (for regression tasks) or majority voting (for classification tasks). Bagging is particularly effective for reducing the overfitting of unstable models, like decision trees.

#### Random Forest
Random Forest is an extension of bagging that builds an ensemble of decision trees. In addition to using bootstrap samples of the dataset, Random Forest introduces additional randomness by selecting a random subset of features at each split in the tree. This randomness increases the diversity of the individual trees, further reducing the variance of the ensemble.

### Boosting
Boosting is an ensemble method that aims to reduce the bias of the individual models by training them sequentially, with each model focusing on the errors made by its predecessor. The final prediction is obtained by combining the individual models through a weighted sum (for regression tasks) or weighted voting (for classification tasks). Boosting is particularly effective for reducing the underfitting of weak models, like shallow decision trees.

#### AdaBoost (Adaptive Boosting)
AdaBoost is a popular boosting algorithm that trains an ensemble of weak classifiers, usually decision stumps (one-level decision trees). It updates the weights of the training examples after each iteration, increasing the weights of misclassified examples and decreasing the weights of correctly classified examples. This forces the subsequent classifiers to focus on the harder examples, reducing the overall bias of the ensemble.

#### Gradient Boosting Machines (GBMs)
Gradient Boosting Machines are a generalization of boosting that can optimize any differentiable loss function. They build an ensemble of weak models, typically shallow decision trees, by iteratively fitting them to the negative gradient of the loss function with respect to the current ensemble's predictions. This gradient serves as a proxy for the errors made by the ensemble, guiding the training of the subsequent models.

### Stacking
Stacking, also known as stacked generalization, is an ensemble method that combines the predictions of multiple base models using a meta-model. The base models are trained on the original dataset, and their predictions are used as input features for the meta-model. The meta-model is trained to make the final prediction, learning to leverage the strengths of the individual base models and compensate for their weaknesses.