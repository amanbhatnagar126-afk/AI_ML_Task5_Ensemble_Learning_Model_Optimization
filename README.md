# AI_ML_Task5_Ensemble_Learning_Model_Optimization
Optimizing ensemble learning models for Customer Churn Prediction 

Customer Churn Prediction & Model Optimization
Course: Artificial Intelligence & Machine Learning (Task 5)

📌 Executive Summary
This project establishes an optimized, end-to-end Machine Learning classification pipeline designed to predict customer churn. In subscription-based industries, identifying customers at high risk of canceling their service enables businesses to proactively deploy targeted retention campaigns and sustain revenue.
The pipeline progresses from a baseline Logistic Regression model to advanced ensemble architectures (Random Forest and Gradient Boosting), ultimately yielding a highly stable, hyperparameter-optimized Random Forest model ready for production deployment.

📊 Dataset
 * Dataset: Synthesized Customer Churn Profile Dataset.
 * Size: 1,000 samples and 10 features.

⚙️ Pipeline Architecture & Methodology
The data science workflow was structured systematically to ensure clean execution and prevent data leakage:
 * Data Preprocessing & Scaling: Applied a StandardScaler to normalize feature values that had vastly different units (e.g., age in years vs. monthly charges in dollars). This ensured the linear baseline model converged quickly without magnitude bias.
 * Data Splitting: Split the dataset into an 80% training partition and a 20% testing partition. Stratified sampling (stratify=y) was used to strictly preserve the proportions of churned versus retained customers across both splits.

🧠 Model Selection & Optimization
Three primary algorithms were evaluated:
 * Logistic Regression: Used as a fast, highly interpretable linear baseline model.
 * Gradient Boosting: A boosting ensemble method that minimizes bias by sequentially building weak decision trees, where each new tree corrects the errors of previous ones.
 * Random Forest: A bagging ensemble method that decreases model variance and prevents overfitting by training multiple independent decision trees in parallel.
Hyperparameter Tuning
To optimize generalization on unseen data, a cross-validated grid search (GridSearchCV) was executed over key hyperparameters of the Random Forest model:
 * Cross-Validation: 3-fold CV was utilized to ensure stability and resistance to minor dataset variations.
 * n_estimators: Evaluated 50 and 100 trees to balance diagnostic performance with computational latency.
 * max_depth: Evaluated depths of 3, 5, and 7 to control structural complexity and prevent the model from memorizing noise in the training set.

📈 Evaluation Metrics
All models were evaluated on the isolated 20% testing set. The ensemble methods consistently outperformed the linear baseline.
| Model Configuration | Test Accuracy | Precision (Class 1) | Recall (Class 1) | F1-Score (Class 1) |
|---|---|---|---|---|
| Logistic Regression (Baseline) | ~86.5% | ~85.2% | ~88.0% | ~86.6% |
| Default Random Forest | ~90.5% | ~91.8% | ~89.0% | ~90.4% |
| Default Gradient Boosting | ~91.0% | ~90.4% | ~91.0% | ~90.7% |
| Optimized Random Forest | ~92.0% | ~92.5% | ~91.0% | ~91.7% |
(Note: Exact metrics may fluctuate by approximately ±1% depending on the local execution environment.)

🏆 Final Model Selection
The Optimized Random Forest was selected as the best model for deployment based on the following framework:
 * Performance Supremacy: It achieved the highest overall Accuracy (~92%) and F1-score (~91.7%), proving superior generalization capabilities.
 * Balanced Business Trade-off: It provides the ideal compromise between Precision (preventing the waste of expensive promo discounts on non-churners) and Recall (successfully capturing actual churners).
 * Outlier Immunity: The tree-based bagging architecture provides robust steady predictions by resisting non-linear patterns, collinear numeric attributes, and outliers.

💡 Key Business Insights & Feature Importance
By inspecting the feature_importances_ attribute of the final model, we extracted the primary drivers of churn:
 * Top Predictive Drivers: customer_service_calls, monthly_charges, and num_tech_tickets consistently ranked as the most important features.
 * Conclusion: Customer service friction (evidenced by high volumes of tech support tickets or service calls) combined with financial cost factors are the primary triggers causing customers to end their relationship with the business.
