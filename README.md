## Diamond-Price-Prediction
The Diamond Price Prediction project aims to build a machine learning model that accurately predicts the price of diamonds based on their physical and qualitative characteristics

## 💎 **Diamond Price Prediction**

## **📌Project Overview**

The Diamond Price Prediction project aims to build a machine learning model that accurately predicts the price of diamonds based on their physical and qualitative characteristics. Diamonds are priced based on multiple factors such as carat weight, cut quality, color, clarity, and dimensions, making price estimation a complex problem. 

This project demonstrates end-to-end machine learning workflow including data cleaning, EDA, feature engineering, and regression modeling.

This project applies data preprocessing, exploratory data analysis (EDA), feature engineering, and regression modeling techniques to understand price drivers and predict diamond prices effectively.

## **📂Dataset Description**

The dataset contains multiple records of diamonds with the following attributes:

- carat – Weight of the diamond

- cut – Quality of the cut (Fair, Good, Very Good, Premium, Ideal)

- color – Diamond color grade (D to J)

- clarity – Measurement of diamond clarity

- depth – Total depth percentage

- table – Width of the top of the diamond

- x, y, z – Physical dimensions (length, width, height)

- price – Price of the diamond (target variable)

## **🧹Data Cleaning & Preprocessing**

- Removed missing and invalid values

- Handled outliers in carat and price

- Encoded categorical variables (cut, color, clarity)

- Scaled numerical features where required

## **📊Exploratory Data Analysis (EDA)**

EDA was performed to understand relationships between features and diamond price. Key insights include:

- Strong positive correlation between carat and price

- Higher cut quality generally leads to higher prices

- Color and clarity significantly impact pricing

- Larger dimensions (x, y, z) contribute to increased diamond value

- Visualizations were created using Matplotlib and Seaborn to support these insights.

## 📊 Key Visual Insights

### Average Price by Diamond Cut

<img width="723" height="555" alt="image" src="https://github.com/user-attachments/assets/52374e9a-0c23-45e5-ada0-87dc9d97b28e" />

This bar chart shows how diamond price varies across different cut qualities. Premium and Ideal cuts tend to have higher average prices compared to lower-quality cuts.

---

### Price vs Depth

<img width="706" height="537" alt="image" src="https://github.com/user-attachments/assets/36e36db7-d817-421f-8183-edbf683e5ee8" />


The scatter plot illustrates the relationship between diamond price and depth. While depth alone does not strongly determine price, it plays a supporting role along with other features like carat and cut.

---

### Feature Correlation Heatmap

<img width="1291" height="647" alt="image" src="https://github.com/user-attachments/assets/9ec92760-7a57-4c04-bb55-87b822cfa2d7" />

The correlation heatmap highlights relationships between numerical features. Carat shows a strong positive correlation with price, while depth and table have relatively weaker influence.


## **🤖 Model Building & Evaluation**

- The following regression models were trained and evaluated:

- Random Forest Regressor

- Decision Tree Regressor

## **Evaluation Metrics**

- R² Score

- Mean Absolute Error (MAE)

- Root Mean Squared Error (RMSE)

The best-performing model was selected based on accuracy and error metrics.

## **📈 Results**

The final model demonstrated strong predictive performance, effectively estimating diamond prices based on input features. The Actual vs Predicted price plot shows a close alignment, indicating good model reliability.

## **💡 Business Use Case**

This model can assist:

- Jewelers in pricing diamonds competitively

- E-commerce platforms in automating price recommendations

- Customers in understanding fair diamond pricing

## **🛠 Tools & Technologies Used**

- Python

- Pandas, NumPy

- Matplotlib, Seaborn

- Scikit-learn

- Jupyter Notebook

## **🚀 Future Improvements**

- Hyperparameter tuning

- Feature selection optimization

- Deployment using Flask / Streamlit
