❤️ SHAP — The Heart of the Project
What is SHAP?

SHAP (SHapley Additive exPlanations) is an explainability technique based on Shapley values from game theory.

It explains how individual features contribute to a model's prediction.

Instead of:

❌ "The model says this customer will churn."

We can ask:

✅ "Why does the model think this customer will churn?"

🔥 Why SHAP?

SHAP allows us to understand:

                    MODEL PREDICTION
                          │
             ┌────────────┴────────────┐
             ▼                         ▼
       Features pushing          Features pushing
       toward CHURN               toward NO CHURN
             │                         │
             └────────────┬────────────┘
                          ▼
                   FINAL PREDICTION

This makes the Random Forest model more transparent and interpretable.

<details open> <summary><h2>📈 SHAP Global Explanation</h2></summary>

SHAP can identify which features have the greatest overall influence on the model.

The SHAP Summary Plot provides a global view of feature importance and feature impact across the dataset.

What does it tell us?

It helps answer:

Which features are most influential in predicting customer churn?
