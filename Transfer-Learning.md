Transfer learning is a technique in which a pre-trained machine learning model, typically a deep neural network, is fine-tuned for a new but related task or domain. It leverages the knowledge learned from the original task to improve the performance and reduce the training time of the new task. Transfer learning is particularly useful when the new task has limited labeled data or when training a model from scratch is computationally expensive. The following are some common approaches to transfer learning:

### Feature Extraction
Feature extraction involves using a pre-trained model as a fixed feature extractor, removing the final output layer and using the activations of the previous layer as input features for a new model. The new model, often a simpler classifier like logistic regression or a support vector machine, is trained on the extracted features to make predictions for the new task. This approach assumes that the features learned by the pre-trained model are general enough to be useful for the new task.

### Fine-Tuning
Fine-tuning involves updating the weights of a pre-trained model to adapt it to the new task. Depending on the similarity between the original and new tasks, the following strategies can be employed:

1. Fine-tuning the entire model: If the new task is very similar to the original task, the entire model can be fine-tuned by training it on the new dataset with a lower learning rate to preserve the previously learned features.
2. Fine-tuning the last few layers: If the new task is moderately similar to the original task, the last few layers of the model can be fine-tuned while keeping the earlier layers fixed. This assumes that the early layers capture general features, while the later layers capture task-specific features.
3. Fine-tuning a new output layer: If the new task is significantly different from the original task, the final output layer can be replaced with a new layer tailored to the new task, and only this new layer is fine-tuned. The rest of the model serves as a fixed feature extractor.

### Domain Adaptation
Domain adaptation is a specific type of transfer learning that aims to adapt a model trained on a source domain to a new target domain, where the distributions of the input features and/or the relationships between the input features and the target variable are different. Domain adaptation techniques often involve aligning the feature distributions of the source and target domains, either by re-weighting the source examples or by learning domain-invariant features.