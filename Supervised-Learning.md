Supervised learning is the most common type of machine learning, where a model is trained on labeled data to make predictions. The following are some of the common algorithms used in supervised learning:

### Linear Regression
Linear regression is a simple algorithm used for predicting continuous numerical values. It assumes a linear relationship between the input features and the target variable. The algorithm estimates the coefficients of the linear equation that minimizes the sum of squared errors between the predicted and actual values.

### Logistic Regression
Logistic regression is used for binary classification tasks. It models the probability of a given data point belonging to a particular class using the logistic function, which outputs values between 0 and 1. The algorithm learns the weights of the input features to minimize the log loss between the predicted probabilities and the actual class labels.

### Decision Trees
Decision trees are non-linear, hierarchical models used for both regression and classification tasks. They recursively split the input data into subsets based on the feature values, with the goal of maximizing the homogeneity of the target variable in each subset. The splitting process continues until a predefined stopping criterion is met, such as a maximum tree depth or a minimum number of samples per leaf.

### Support Vector Machines (SVM)
Support vector machines are used for binary classification tasks. The algorithm aims to find the best hyperplane that separates the data points of different classes with the maximum margin. It can also handle non-linearly separable data by using the kernel trick, which transforms the input features into a higher-dimensional space.

### k-Nearest Neighbors (k-NN)
k-Nearest Neighbors is a non-parametric, instance-based algorithm used for classification and regression tasks. It predicts the target variable based on the majority class or average value of the k nearest data points in the feature space. The choice of k and distance metric can significantly influence the model's performance.

### Random Forest
Random Forest is an ensemble method that constructs multiple decision trees and combines their predictions through bagging (averaging for regression tasks, majority voting for classification tasks). It introduces randomness in the tree construction process, which makes the individual trees more diverse and reduces overfitting.

### Gradient Boosting Machines (GBM)
Gradient Boosting Machines are an ensemble method used for both regression and classification tasks. They iteratively build a sequence of decision trees, where each tree is trained to correct the errors made by the previous trees in the sequence. The final model is a weighted sum of these trees. GBM uses gradient descent to optimize the weights and minimize the overall loss.