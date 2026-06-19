# Task 6: Customer Segmentation using K-Means Clustering

## 📌 Objective
The objective of this project is to group customers based on their behavior using K-Means clustering. Customer segmentation helps businesses identify different types of customers and develop targeted marketing strategies.

---

## 📂 Dataset
**Dataset:** Mall Customer Dataset

The dataset contains the following features:
- CustomerID
- Gender
- Age
- Annual Income (k$)
- Spending Score (1-100)

---

## 🛠 Technologies Used
- Python
- Pandas
- Matplotlib
- Scikit-learn

---

## 📋 Tasks Performed

### 1. Data Preprocessing
- Loaded the dataset.
- Checked for missing values.
- Converted categorical data into numerical format.
- Selected relevant features.
- Standardized the data using StandardScaler.

### 2. Determine Optimal Number of Clusters
- Applied the Elbow Method.
- Visualized WCSS values to find the optimal number of clusters.

### 3. Apply K-Means Clustering
- Used K-Means algorithm with 5 clusters.
- Assigned cluster labels to each customer.

### 4. Data Visualization
- Visualized customer segments using scatter plots.
- Displayed clusters based on Annual Income and Spending Score.

### 5. Cluster Analysis
- Calculated average Age, Annual Income, and Spending Score for each cluster.
- Identified different customer segments.

---

## 📊 Output
The customers were divided into five groups:

- Premium Customers (High Income, High Spending)
- Careful Customers (High Income, Low Spending)
- Target Customers (Low Income, High Spending)
- Budget Customers (Low Income, Low Spending)
- Regular Customers (Average Income, Average Spending)

---

## 📁 Project Structure

```
Task-6-Customer-Segmentation/
│
├── Mall_Customers.csv
├── customer_segmentation.py
└── README.md
```

---

## 🎯 Conclusion
K-Means clustering successfully grouped customers into different segments based on their age, annual income, and spending score. These segments can help businesses understand customer behavior and make better marketing decisions.

---

## 👩‍💻 Author

**Ayushi**
