<p align="center">
  <img src="reports/banner.png" alt="Mall Customer Segmentation Analysis Banner" width="100%">
</p>

# 🛍️ Mall Customer Segmentation Analysis
# 🛍️ Mall Customer Segmentation Analysis

### 🎯 Project Overview
This project analyzes customer behavior for a shopping mall using clustering techniques to segment customers into distinct groups based on **Age**, **Annual Income**, and **Spending Score**.  
The goal is to help businesses better understand their customers and craft targeted marketing strategies.

---

## 🧩 Business Problem
Retail businesses often struggle to understand:
- Which customers spend the most
- Which ones respond well to premium offers
- How to tailor promotions for different customer types  

By segmenting customers into meaningful clusters, the business can:
- Improve customer retention
- Create targeted marketing campaigns
- Optimize product placement and offers

---

## 🧠 Objectives
1. Perform **Exploratory Data Analysis (EDA)** to understand demographics and spending behavior.  
2. Use **K-Means Clustering** to identify distinct customer groups.  
3. Provide **business insights** and actionable recommendations.

---

## 🗂️ Dataset Information
**Source:** [Mall Customer Segmentation Data (Kaggle)](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)  
**Rows:** 200  
**Columns:**  
- `CustomerID`: Unique identifier for each customer  
- `Gender`: Male/Female  
- `Age`: Customer’s age  
- `Annual Income (k$)`: Income in thousands  
- `Spending Score (1-100)`: Score assigned based on spending behavior  

---

## 🧭 Exploratory Data Analysis (EDA)

### 👩‍🦱 Gender Distribution
![Gender Distribution](reports/gender_distribution.png)

### 🎂 Age Distribution
![Age Distribution](reports/age_distribution.png)

### 💰 Annual Income Distribution
![Income Distribution](reports/income_distribution.png)

### 💳 Spending Score Distribution
![Spending Score](reports/spending_score_distribution.png)

### 💵 Income vs Spending
![Income vs Spending](reports/income_vs_spending.png)

---

## 🔍 K-Means Clustering

The **Elbow Method** was used to determine the optimal number of clusters.  
After testing `k = 1–10`, the “elbow” point was observed at **k = 5**.

### 📈 Elbow Method
Customers were grouped into 5 distinct segments using **K-Means Clustering**.

### 2D Cluster Visualization
![Customer Segments 2D](reports/customer_segments_2D.png)

### 3D Cluster Visualization
![Customer Segments 3D](reports/customer_segments_3D.png)

---

## 💡 Cluster Profiles & Insights

| Cluster | Age (avg) | Income (avg) | Spending (avg) | Segment Type | Description |
|----------|------------|---------------|----------------|---------------|--------------|
| 0 | 25 | High | High | **Premium Shoppers** | Young customers with high income and spending — ideal for loyalty programs |
| 1 | 40 | High | Low | **Budget Professionals** | Older customers with high income but low spending — could be targeted for new product lines |
| 2 | 23 | Low | High | **Value Seekers** | Young, low-income but high-spending customers — respond well to discounts |
| 3 | 45 | Low | Low | **Conservative Spenders** | Older, low-income customers — prefer budget-friendly offers |
| 4 | 32 | Medium | Medium | **Average Shoppers** | Balanced group — general marketing strategies work here |

---

## 🧩 Business Recommendations
- 🎯 **Target Premium Shoppers** with exclusive deals, memberships, and early product access.  
- 💡 **Convert Budget Professionals** through personalized campaigns and incentives.  
- 🛒 **Engage Value Seekers** with student offers and social media ads.  
- 💬 **Nurture Conservative Spenders** using affordable loyalty programs.  
- 📈 **Maintain Average Shoppers** with seasonal promotions to sustain steady sales.

---

## 🗃️ Project Folder Structure
Mall-Customer-Segmentation/
├── data/
│ └── Mall_Customers.csv
├── notebooks/
│ └── mall_customer_segmentation.ipynb
├── reports/
│ ├── gender_distribution.png
│ ├── age_distribution.png
│ ├── income_distribution.png
│ ├── spending_score_distribution.png
│ ├── income_vs_spending.png
│ ├── customer_segments_2D.png
│ └── customer_segments_3D.png
└── README.md


---

## 🛠️ Tools & Technologies Used
- **Python** 🐍  
- **Pandas**, **NumPy** – Data analysis  
- **Matplotlib**, **Seaborn**, **Plotly** – Visualization  
- **Scikit-learn** – Machine learning (K-Means Clustering)  
- **VS Code / Jupyter Notebook** – Development  

---

## 👤 Author & Contact

**Author:** Aishwarya John Pole (Business Analyst Trainee)  
📧 **Email:** aishwaryajohnpolemadhu@gmail.com 
🔗 **LinkedIn:** www.linkedin.com/in/aishwarya-john-pole-b23452236 
💻 **GitHub:** https://github.com/Aishwaryajohn97

---

### 🌟 Conclusion
This project demonstrates how **data-driven segmentation** can transform retail strategies by identifying unique customer groups.  
Through analysis and clustering, businesses can enhance marketing ROI, build stronger customer relationships, and increase profitability.
