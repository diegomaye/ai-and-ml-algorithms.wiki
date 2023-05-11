Feature engineering is the process of transforming raw data into meaningful features that can be used as input for machine learning models. Effective feature engineering can improve model performance and interpretability. The following are some common techniques used in feature engineering:

### Feature Scaling
Feature scaling is the process of standardizing the range of input features to prevent features with larger scales from dominating the model. Common methods include:

#### Min-Max Scaling
Min-Max scaling transforms features to a specific range, usually [0, 1], by subtracting the minimum value and dividing by the range (maximum value - minimum value). This scaling method is sensitive to outliers.

#### Standard Scaling (Z-score Normalization)
Standard scaling transforms features to have zero mean and unit variance by subtracting the mean and dividing by the standard deviation. This scaling method is less sensitive to outliers and is often more suitable for models that assume input features have a Gaussian distribution.

### Feature Transformation
Feature transformation involves applying mathematical functions to the input features to create new, potentially more informative features. Common methods include:

#### Log Transformation
Log transformation is used to reduce the effect of outliers and skewed distributions, as it compresses the range of large values while expanding the range of small values. It can help linearize relationships between input features and the target variable, making them more suitable for linear models.

#### Polynomial Transformation
Polynomial transformation creates interaction terms and higher-degree terms for input features. It can help capture non-linear relationships between features and the target variable, improving the performance of linear models on non-linear problems.

### Feature Encoding
Feature encoding is the process of converting non-numerical features, such as categorical or text data, into a numerical format that can be used by machine learning models. Common methods include:

#### One-Hot Encoding
One-hot encoding creates binary features for each category in a categorical feature, with a value of 1 indicating the presence of the category and 0 indicating its absence. This encoding method creates sparse feature vectors, which can increase the dimensionality of the dataset.

#### Label Encoding
Label encoding assigns each category in a categorical feature a unique integer value. It is suitable for ordinal data, where categories have a natural ordering. However, it can introduce artificial ordering in nominal data, potentially misleading the model.

#### Target Encoding
Target encoding replaces each category in a categorical feature with the mean of the target variable for that category. It can capture the relationship between the categorical feature and the target variable, but it may introduce leakage if not applied correctly, as it uses information from the target variable.

### Feature Selection
Feature selection is the process of identifying the most relevant features for the task at hand. It can help reduce overfitting, improve model interpretability, and decrease training time. Common methods include:

#### Filter Methods
Filter methods evaluate the relevance of each feature based on its relationship with the target variable, without considering the model. Examples include correlation coefficients, chi-squared test, and mutual information.

#### Wrapper Methods
Wrapper methods evaluate the relevance of each feature based on the performance of a specific model. They involve a search process, such as forward selection, backward elimination, or recursive feature elimination, to find the optimal subset of features.

#### Embedded Methods
Embedded methods incorporate feature selection as part of the model training process. Examples include LASSO regularization, which penalizes large coefficients in linear models, and feature importance scores provided by tree-based models like Random Forest and Gradient Boosting Machines.
