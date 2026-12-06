# ESegment - Customer Segmentation System

An Unsupervised Machine Learning project that uses K-Means Clustering to segment e-commerce customers based on their income and total spending behaviour.

## Project Overview

This project applies K-Means Clustering to identify distinct customer segments based on selected customer attributes. The resulting clusters are analysed to discover behavioural patterns and derive actionable business insights.

## 🎯 Objectives

- Segment customers using Unsupervised Machine Learning.
- Identify meaningful customer groups based on income and spending patterns.
- Determine the optimal number of clusters.
- Visualise customer segments.
- Translate clustering results into potential business strategies.

## 🛠️ Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 🧠 Machine Learning Approach

**Algorithm:** K-Means Clustering

The Elbow Method and Silhouette Score were used to evaluate the appropriate number of clusters.

**Selected number of clusters:** 4

## 📊 Customer Segments

The analysis identified four customer segments:

| Cluster | Customer Segment | Suggested Business Strategy |
|---|---|---|
| Cluster 0 | Family Shoppers | Discounts and coupons |
| Cluster 1 | Premium Customers | Loyalty programmes |
| Cluster 2 | Digital Browsers | Sales-focused campaigns |
| Cluster 3 | High ROI | Premium services |

These segments were interpreted using cluster profiling and customer characteristics.

## 💡 Business Insights

The project demonstrates how customer segmentation can help businesses:

- Identify high-spending customer groups.
- Develop targeted marketing campaigns.
- Improve customer engagement.
- Design personalised offers.
- Identify opportunities to improve sales and retention.

## 📁 Project Structure

```text
E-Commerce-Customer-Segmentation/
│
├── Customer_Segmentation.ipynb
├── README.md
└── dataset.csv
```

## 🚀 How to Run

1. Clone this repository:

```bash
git clone YOUR_REPOSITORY_URL
```

2. Navigate to the project directory:

```bash
cd E-Commerce-Customer-Segmentation
```

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open the notebook and execute the cells.

## 📌 Key Learning Outcomes

- Understanding Unsupervised Machine Learning.
- Implementing K-Means Clustering.
- Applying the Elbow Method and Silhouette Score.
- Analysing and interpreting customer clusters.
- Visualising clustering results.
- Connecting Machine Learning outputs with business decisions.

---

**Project Type:** Minor Project 2 – Unsupervised Machine Learning

**Focus:** Customer Segmentation | K-Means Clustering | Business Analytics

