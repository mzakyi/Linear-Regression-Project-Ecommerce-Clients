# Linear Regression Project: E-commerce Client Spending


## 🎯 Project Purpose 
The main objective was to **predict annual customer spending** based on features such as session length, app usage, website usage, and membership length. This helps businesses make **data-driven decisions** on where to focus improvements (e.g., app vs website).

In this project, we will be using a **Linear Regression** to analyze the E-commerce data to derive insights for growth purposes and uncover other major findings.  

## Getting the data

In this project, we work with ['E-Commerce.csv'](https://www.kaggle.com/datasets/iyadavvaibhav/ecommerce-customer-device-usage) dataset. The data includes information about customers of an e-commerce website, including the following:
- Avg. Session Length: Average session of in-store style advice sessions.
- Time on App: Average time spent on App in minutes
- Time on Website: Average time spent on Website in minutes
- Length of Membership: How many years the customer has been a member. Note that all the personal information is not real.


---


---

## 📂 Project Structure
```
├── Linear_Regression_Project_Ecommerce_Clients.ipynb   # Main Jupyter Notebook
├── ecommerce                                           # Input dataset
├── README.md                                          # Documentation
```

---

## ⚙️ Requirements

Install the required Python libraries before running:

```bash
pip install pandas matplotlib seaborn scikit-learn jupyter
```

---

## 🚀 Steps in the Project

1. **Data Exploration**
   - Loaded the dataset and explored features such as:
     - Avg. Session Length
     - Time on App
     - Time on Website
     - Length of Membership
     - Yearly Amount Spent
   - Checked dataset info, types, and summary statistics.

2. **Data Visualization**
   - Used **Seaborn pairplots** and correlation heatmaps to identify relationships.
   - Visualized how app and website usage impact yearly spending.

3. **Model Building**
   - Split the dataset into **training and testing sets**.
   - Applied **Linear Regression** from scikit-learn.
   - Trained the model to predict `Yearly Amount Spent`.

4. **Model Evaluation**
   - Examined coefficients to measure feature importance.
   - Evaluated predictions using error metrics (MAE, MSE, RMSE).
   - Compared predicted vs actual spending.

---

## 📈 Results

- **Length of Membership** emerged as the **strongest predictor** of annual spending.  
- **Time on App** was found to be **~10% more impactful** than desktop/website usage.  
- The model showed a strong fit, with predictions closely aligned to actual spending values.  
- Visual analysis confirmed that customers with longer memberships and higher app engagement tend to spend more.  

---

## ✅ Conclusion

- The analysis highlights that **membership length** is the most critical driver of customer spending.  
- **Mobile app usage** plays a more significant role compared to website time, suggesting the business should continue investing in its mobile platform.  
- This project demonstrates how regression can uncover insights from customer data and guide marketing and product development strategies.  

---

## 📌 Example Usage

```python
from sklearn.linear_model import LinearRegression
from sklearn.model_selection import train_test_split

X = ecommerce[['Avg. Session Length', 'Time on App', 'Time on Website', 'Length of Membership']]
y = ecommerce['Yearly Amount Spent']

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3, random_state=101)

lm = LinearRegression()
lm.fit(X_train, y_train)

print("Coefficients:", lm.coef_)
print("Intercept:", lm.intercept_)
```

---
