# RFM Customer Segmentation Analysis

## 📌 Project Overview
RFM (Recency, Frequency, Monetary) Analysis is a marketing analytics technique used to evaluate customer behavior and segment customers based on their purchasing patterns. This project applies RFM analysis on customer transaction data to identify valuable customer groups and generate insights that can support data-driven marketing strategies.

The goal of this project is to analyze customer purchase history and classify customers into different segments such as loyal customers, high-value customers, and potential churn customers.

---

## 📊 Project Description
This project performs customer segmentation using the RFM model, which evaluates three key factors of customer behavior:

- **Recency (R):** How recently a customer made a purchase  
- **Frequency (F):** How often a customer makes purchases  
- **Monetary (M):** How much money a customer spends  

By calculating these three metrics, customers are grouped into meaningful segments that help businesses understand their customer base and design targeted marketing strategies.

---

## 🧠 Methodology

### 1️⃣ Data Collection
The dataset containing customer transaction records is loaded and examined to understand its structure and key attributes.

### 2️⃣ Data Cleaning & Preprocessing
The dataset is cleaned and prepared for analysis. This includes:
- Handling missing values
- Converting data types
- Formatting transaction dates
- Removing inconsistent records

### 3️⃣ RFM Metric Calculation
For each customer, the following metrics are calculated:

- **Recency:** Days since the customer's last purchase
- **Frequency:** Total number of transactions
- **Monetary:** Total spending amount

### 4️⃣ RFM Scoring
Customers are scored based on quantiles of Recency, Frequency, and Monetary values to create RFM scores.

### 5️⃣ Customer Segmentation
Customers are grouped into different segments such as:

- High Value Customers
- Loyal Customers
- Potential Loyalists
- At Risk Customers
- Lost Customers

These segments help businesses focus on customer retention and targeted marketing campaigns.

---

## 🎯 Project Objectives
- Understand customer purchasing behavior
- Identify high-value and loyal customers
- Detect customers at risk of churn
- Support targeted marketing strategies
- Demonstrate practical application of customer segmentation techniques

---

## 🛠 Technologies Used
- **Python**
- **Pandas**
- **Jupyter Notebook / Google Colab**

---

## 📈 Key Insights
- Identification of valuable customer segments
- Understanding customer purchase frequency and spending behavior
- Data-driven insights for improving marketing and retention strategies

---

## 📂 Project Structure

```
RFM_Analysis
│
├── data
│   └── dataset.csv
│
├── notebooks
│   └── rfm_analysis.ipynb
│
├── images
│   └── visualizations
│
└── README.md
```

---

## ▶️ How to Run the Project

1. Clone the repository

```
git clone https://github.com/IftearRatul/RFM_Analysis.git
```

2. Navigate to the project folder

```
cd RFM_Analysis
```

3. Install required libraries

```
pip install pandas numpy matplotlib seaborn
```

4. Open the Jupyter Notebook or Google Colab file and run the analysis.

---

## 🚀 Future Improvements
- Build a customer churn prediction model
- Apply machine learning for advanced customer segmentation
- Create an interactive dashboard using Power BI or Tableau
- Deploy a web-based analytics dashboard
