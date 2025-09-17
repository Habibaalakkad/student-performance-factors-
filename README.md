# student-performance-factors-
This project applies machine learning models to predict student exam performance based on multiple influencing factors (study habits, parental support, health, etc.). The dataset is preprocessed, trained on several models, and evaluated using regression metrics and grade-based classification analysis.

📂 Dataset

Source: StudentPerformanceFactors.csv

Target Variable: Exam_Score (continuous numerical score)

Features: Mixture of categorical (e.g., study method, parent support) and numerical (e.g., study hours, sleep hours) data.

🛠️ Workflow

Data Preprocessing – Handle missing values, separate categorical & numerical columns, apply StandardScaler for numeric features, and OneHotEncoder for categorical features.

Model Training – Linear Regression (baseline), Random Forest Regressor (with GridSearchCV hyperparameter tuning), and Gradient Boosting Regressor (optimized with 300 estimators).

Evaluation Metrics – Mean Absolute Error (MAE), Mean Squared Error (MSE), R² Score (Goodness of Fit), and cross-validation for Random Forest.

Classification (Grades A–F) – Convert continuous scores into letter grades and generate confusion matrix + heatmap.

Visualizations – Predicted vs Actual scores (scatter), residual distribution & residuals vs predicted, feature importance (Random Forest), grade confusion matrix & heatmap, KDE distribution of Actual vs Predicted scores, and R² comparison across models.

📊 Results

Linear Regression: Provides baseline performance.

Random Forest: Achieves the best accuracy after hyperparameter tuning.

Gradient Boosting: Competitive performance, interpretable residuals.

Cross-validation: Ensures generalization of the Random Forest model.

Visual Insights: Help understand prediction errors, feature impact, and grade-level prediction performance.

🚀 Key Learnings

Preprocessing pipelines make it easy to handle mixed data types.

Hyperparameter tuning significantly improves Random Forest accuracy.

Even regression problems can benefit from classification-style analysis (grades A–F).

Visualizations provide deeper insight into model performance beyond raw metrics.

📌 Technologies Used

Python 3

Pandas, NumPy (data processing)

Scikit-learn (ML models, pipelines, metrics, GridSearchCV)

Matplotlib, Seaborn (data visualization)

🔮 Next Steps

Try XGBoost / LightGBM for faster training and better accuracy.

Implement SHAP values for advanced feature interpretability.

Deploy as a web app with Streamlit to allow interactive predictions.
