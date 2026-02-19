🌊 Rising Waters - A Logistic Regression Model for Flood Occurrence Prediction

A Machine Learning classification project that predicts flood occurrence using Logistic Regression based on geographical, environmental, and disaster-related features.

📌 Project Overview

This project builds a binary classification model to predict whether a flood occurred (1) or not (0) using historical disaster data.

The workflow includes:

Data loading and inspection

Missing value handling

Categorical encoding

Train-test split (Stratified 80-20)

Feature scaling using StandardScaler

Logistic Regression model training

Model evaluation (Accuracy, Confusion Matrix, Classification Report)

Feature importance analysis

Visualization of results

📊 Dataset Information

Total Samples: 6,237

Total Features: 11 (after target separation)

Target Variable: occured

Class Distribution:

Flood (1): 67.21%

No Flood (0): 32.78%

Features Used

Disaster Type

Latitude

Longitude

Total Deaths

Total Affected

Duration

Time

Rainfall

Elevation

Slope

Distance

⚙️ Technologies Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

🧠 Model Details

Model: Logistic Regression
Solver: lbfgs
Regularization (C): 1.0
Max Iterations: 1000
Convergence: 11 iterations

📈 Model Performance

Accuracy: 100%

Precision: 1.00

Recall: 1.00

F1-Score: 1.00

Confusion Matrix
[[409   0]
 [  0 839]]


True Negatives: 409

True Positives: 839

False Positives: 0

False Negatives: 0

📊 Feature Importance (Top Influencers)
Feature	Impact
Disaster Type	Strongest impact
Rainfall	Positive influence
Total Affected	Positive influence
Longitude	Positive influence
Total Deaths	Moderate influence

Green coefficients increase flood probability.
Red coefficients decrease flood probability.

📂 Project Structure
├── data/
├── notebooks/
├── models/
├── src/
├── confusion_matrix.png
├── feature_coefficients.png
├── requirements.txt
└── README.md

🚀 How to Run

Clone the repository:

git clone https://github.com/Snigdha-Gayathri/Rising-Waters.git


Install dependencies:

pip install -r requirements.txt


Run the script:

python your_script_name.py

📌 Key Learning Outcomes

Preventing data leakage using proper train-test scaling

Handling class imbalance using stratified sampling

Understanding Logistic Regression coefficients

Interpreting confusion matrix correctly

Visualizing model performance

⚠️ Note

The model achieved 100% accuracy, which may indicate:

Highly separable dataset

Potential data leakage

Strong predictive features

Further validation with cross-validation is recommended for real-world deployment.

👩‍💻 Author

Snigdha Gayathri
Final Year CSE (AI & ML)
