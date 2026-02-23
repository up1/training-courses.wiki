# Machine Learning for Developer by python
* 3 days

## Software requirements
* Python
* VS Code

## Day 1: The Foundation & The Pipeline
* Machine Learning Fundamentals for Developer
  * Types of Machine Learning
  * The ML Workflow: Data Collection → Preprocessing → Training → Evaluation → Deployment
  * Terminology: Features vs. Labels, Supervised vs. Unsupervised, Loss Functions
* The Python ML Stack
  * Using `Pandas` for data manipulation and `NumPy` for vectorization
  * Use `sklearn` with Machine Learning
* Data Engineering
  * Handling missing values and outliers
  * Feature Scaling (Standardization vs. Normalization)
  * Encoding categorical data (One-Hot Encoding)
* Workshop
  * Building a data cleaning pipeline for a sample dataset

## Day 2: Algorithms & Model Mechanics
* Supervised Learning
  * Regression: Linear Regression and predicting continuous values
  * Classification: Logistic Regression, Decision Trees, and Random Forests
* Unsupervised Learning
  * Clustering: K-Means for pattern recognition and segmentation
* Model Selection
  * Choosing the right tool: Scikit-learn’s algorithm cheat sheet
* Evaluation Metrics
  * Beyond "Accuracy"
    * Precision, Recall, F1-Score, and Mean Squared Error ($MSE$)
* Workshop
  * Build a Credit Card Fraud detector (Classification) and a Customer Segmenter (Clustering)


## Day 3: Tuning, Pitfalls, and Best Practices
* Addressing Common Challenges
  * Overfitting vs. Underfitting: The Bias-Variance Tradeoff
  * Regularization: Techniques like $L1$ and $L2$ to keep models simple
  * Data Bias: Identifying and mitigating skewed training data
* Hyperparameter Tuning
  * Grid Search and Random Search to find the "sweet spot"
* Developer Best Practices
  * Creating Scikit-learn Pipelines for maintainable, reusable code
  * Version control for data and models (Introduction to DVC or MLflow concepts)
* Workshop
  * End-to-end "Churn Prediction" model: Clean data, train a Random Forest, tune it, and evaluate performance