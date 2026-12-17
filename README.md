AI & ML Task 2 – Model Comparison

Project Overview

This project focuses on Enhanced House Price Prediction using the California Housing Dataset. It applies feature scaling and compares multiple machine learning regression models to identify the best-performing model.

Dataset

- Dataset: California Housing Dataset
- Total Records: 20,640
- Features: 8
- Target: House Price

Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

Implementation Steps

1. Import required libraries.
2. Load the California Housing Dataset.
3. Separate features and target.
4. Apply feature scaling using StandardScaler.
5. Split the dataset into training and testing sets.
6. Train three regression models:
   - Linear Regression
   - Ridge Regression
   - Decision Tree Regressor
7. Evaluate models using RMSE and R² score.
8. Visualize and compare model performance.

Model Performance

Model| RMSE| R² Score
Linear Regression| 0.745581| 0.575788
Ridge Regression| 0.745557| 0.575816
Decision Tree| 0.724234| 0.599732

Best Model

The Decision Tree Regressor achieved the best performance among the three models, with the lowest RMSE and highest R² score.

Conclusion

This project demonstrates feature scaling, model training, evaluation, and performance comparison. The results show that the Decision Tree Regressor performed better on this dataset.

Author

B. Nagasatya
B.Tech – Computer Science and Engineering
