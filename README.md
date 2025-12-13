💼 Churn Modelling: Customer Exit Prediction

This project focuses on predicting customer churn using multiple machine learning models, including Ensemble methods (Voting), Random Forest, and XGBoost, applied to the Churn_Modelling dataset. The goal is to predict whether a customer will exit the service (i.e., churn) based on their demographics and usage data.

📌 Dataset Overview

The dataset contains information about bank customers and their demographic details:

CustomerId: Unique identifier for each customer

Surname: Customer's surname (not used in the modeling process)

Gender: Customer's gender (Male/Female)

Geography: The country of the customer (France/Spain/Germany)

Age: Customer's age

Balance: Customer's account balance

Exited: Whether the customer exited (1) or stayed (0) (target variable)

🔧 Data Preprocessing & Feature Engineering

The following steps were performed on the dataset:

Dropping unnecessary columns:

Removed RowNumber, CustomerId, Surname, and Exited (target variable will be kept separate).

Encoding categorical features:

Gender: Mapped 'Male' to 0 and 'Female' to 1.

Geography: Mapped 'France' to 0, 'Spain' to 1, and 'Germany' to 2.

Handling missing values:

The dataset did not have missing values, so no imputation was necessary.

Feature scaling:

Used StandardScaler to normalize the features for better model performance.

📊 Exploratory Data Analysis (EDA)

Correlation Heatmap:

Displayed the correlation matrix between features to understand the relationships.

The heatmap helps identify how strongly the features are related to each other.

Survival Distribution:

Used a countplot to visualize the distribution of customers who exited (churned) vs those who stayed.

Gender Distribution:

Plotted the gender distribution of the customers to see the balance between males and females in the dataset.

Confusion Matrix:

After predicting churn (Exited), the Confusion Matrix was plotted to assess the classification performance.

🧠 Machine Learning Models

We applied the following models to predict customer churn:

Ensemble Voting Classifier: Combined multiple classifiers to improve performance.

Random Forest Classifier: A robust model using decision trees for classification.

XGBoost Classifier: Gradient boosting model known for high performance and speed.

These models were trained and evaluated using a 5-fold cross-validation to reduce overfitting and improve generalizability.

📈 Results & Model Evaluation

Confusion Matrix: The confusion matrix was used to assess the true positives, true negatives, false positives, and false negatives.

Visualizations: The results were visualized using confusion matrix plots to better understand the model performance.

🛠 Tools & Libraries Used

The following libraries were used for data manipulation, model training, and evaluation:

pandas – Data manipulation and feature engineering

numpy – Numerical computations

matplotlib & seaborn – Data visualization

scikit-learn – Modeling, scaling, cross-validation, and evaluation

XGBoost – Gradient boosting model
