# Finance_-_Accounting_Courses---Udemy-
Overview-
Analysis of **13,000+ Udemy Finance & Accounting courses**.
Goal: Understand course trends, pricing strategies, ratings, and apply ML to **predict course success/popularity**.

Dataset-
Source: Udemy Finance & Accounting Courses (CSV).
Key features:

Data Cleaning-
Removed duplicates & missing values.
Converted `Published_timestamp` → datetime.
Standardized `Content_duration` (hours).
Handled outliers in subscribers, reviews, and price.
Encoded categorical features (`Level`, `Subject`).
Derived features: `Reviews/Subscribers ratio`, `Log(Num_subscribers)`.

Exploratory Data Analysis (EDA)-
Distribution of free vs paid courses.
Popular levels → Beginner, Intermediate, Expert.
Top-rated and most subscribed courses.
Relation between **price & number of subscribers**.
Trends in **course publishing over years**.
Correlation among subscribers, reviews, and ratings.

Machine Learning Approach-
Problem Framing**: Predict course success (high subscribers / high rating).
   Target Variables**:
         Popularity class (High/Medium/Low subscribers).
         Course rating prediction.
  Models Tested**:
         Logistic Regression
         Random Forest
         XGBoost / Gradient Boosting
         Linear Regression (for rating/subscribers prediction)
  Pipeline**:
    1. Train-Test Split
    2. Feature Encoding & Scaling
    3. Model Training
    4. Model Evaluation (Accuracy, F1-score, RMSE)

Visualizations-
* Bar chart → Free vs Paid courses.
* Histogram → Subscribers distribution.
* Scatter plot → Price vs Subscribers.
* Line chart → Course publishing trend (yearly).
* Heatmap → Feature correlations.
* Top 10 courses by subscribers/reviews.

Key Insights-
Most courses are paid**, but free courses attract huge subscribers.
Beginner-level courses dominate the Finance & Accounting category.
High number of subscribers ≠ high rating (ratings stay clustered between 4.0–4.7).
Pricing has **weak correlation** with popularity.
Machine learning can classify courses into **popularity segments** with good accuracy.

Tech Stack-
Python : Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, XGBoost
Notebook : Jupyter
Optional Dashboard : Power BI 

Future Scope-
Build a course recommendation system.
Predict optimal pricing for new courses.
Apply NLP on course titles/descriptions for deeper insights.
Deploy interactive app with Streamlit/Flask.
