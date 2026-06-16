
# 🛒 Shopper Spectrum: Customer Segmentation and Product Recommendation System

## 📌 Project Overview

Shopper Spectrum is an E-Commerce Analytics project that analyzes customer purchasing behavior using transaction data. The project applies RFM (Recency, Frequency, Monetary) Analysis and K-Means Clustering to segment customers into meaningful groups. Additionally, it implements an Item-Based Collaborative Filtering Recommendation System to suggest similar products to customers.

This project helps businesses improve customer engagement, personalize marketing campaigns, optimize inventory management, and increase sales through data-driven insights.

---

## 🎯 Problem Statement

The e-commerce industry generates massive amounts of transaction data daily. Understanding customer purchasing behavior is essential for delivering personalized experiences and improving business performance.

This project aims to:

* Analyze customer transaction behavior
* Segment customers using RFM analysis
* Identify high-value and at-risk customers
* Build a product recommendation system using collaborative filtering
* Provide business insights through data visualization

---

## 🚀 Business Use Cases

* Customer Segmentation for Targeted Marketing
* Personalized Product Recommendations
* Customer Retention Strategies
* Inventory Management
* Demand Forecasting
* Sales Optimization

---

## 📂 Dataset Information

The dataset contains online retail transaction records.

### Features

| Column Name | Description        |
| ----------- | ------------------ |
| InvoiceNo   | Transaction Number |
| StockCode   | Product Code       |
| Description | Product Name       |
| Quantity    | Quantity Purchased |
| InvoiceDate | Transaction Date   |
| UnitPrice   | Product Price      |
| CustomerID  | Unique Customer ID |
| Country     | Customer Country   |

---

## 🛠 Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* K-Means Clustering
* Cosine Similarity
* Streamlit
* Pickle

---

## 📊 Project Workflow

### Step 1: Data Collection

* Load Online Retail Dataset
* Understand Dataset Structure
* Check Data Types

### Step 2: Data Preprocessing

* Remove Missing Customer IDs
* Remove Cancelled Orders
* Remove Negative Quantities
* Remove Invalid Prices
* Remove Duplicate Records

### Step 3: Exploratory Data Analysis

* Country-wise Transaction Analysis
* Top Selling Products
* Monthly Sales Trends
* Customer Spending Distribution
* RFM Distribution Analysis

### Step 4: Feature Engineering

Created:

* Recency
* Frequency
* Monetary Value

RFM metrics help understand customer purchasing behavior.

### Step 5: Customer Segmentation

Applied:

* StandardScaler
* K-Means Clustering

Evaluation Methods:

* Elbow Method
* Silhouette Score

Customer Segments:

* High-Value Customers
* Regular Customers
* Occasional Customers
* At-Risk Customers

### Step 6: Product Recommendation System

Implemented:

* Item-Based Collaborative Filtering
* Cosine Similarity

The system recommends the Top 5 Similar Products based on purchase history.

---

## 📈 Visualizations

The project includes:

* Transaction Volume by Country
* Top Selling Products
* Monthly Sales Trends
* RFM Distributions
* Elbow Curve
* Customer Cluster Visualization
* Product Similarity Heatmap

---

## 🤖 Machine Learning Models

### Customer Segmentation

Algorithm:

* K-Means Clustering

Evaluation:

* Inertia Score
* Silhouette Score

### Recommendation System

Technique:

* Item-Based Collaborative Filtering

Similarity Metric:

* Cosine Similarity

---

## 💻 Streamlit Application Features

### Product Recommendation Module

Input:

* Product Name

Output:

* Top 5 Similar Products

### Customer Segmentation Module

Input:

* Recency
* Frequency
* Monetary

Output:

* Customer Segment Label

Examples:

* High-Value
* Regular
* Occasional
* At-Risk

---

## 📁 Project Structure

```text
Shopper_Spectrum/
│
├── online_retail.csv
├── Shopper_Spectrum.ipynb
├── app.py
├── kmeans_model.pkl
├── scaler.pkl
├── similarity.pkl
├── requirements.txt
└── README.md
```

## ⚙ Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/Shopper_Spectrum.git
```

### Navigate to Project Folder

```bash
cd Shopper_Spectrum
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

## ▶ Running the Streamlit App

```bash
streamlit run app.py
```

## 📊 Results

* Successfully segmented customers based on purchasing behavior.
* Identified high-value and at-risk customers.
* Generated personalized product recommendations.
* Achieved meaningful business insights through clustering and recommendation techniques.

## 📚 Learning Outcomes

* Data Cleaning
* Exploratory Data Analysis
* Feature Engineering
* RFM Analysis
* Customer Segmentation
* K-Means Clustering
* Recommendation Systems
* Streamlit Deployment
* Machine Learning Project Development

## 👨‍💻 Author

**Maneesh Chintakayala**
## 📂 Dataset Information

The dataset used for this project is the Online Retail Dataset.

### Download Dataset

Download the dataset from the following source:

https://archive.ics.uci.edu/ml/datasets/Online+Retail

or

https://www.kaggle.com/datasets/vijayuv/onlineretail

After downloading, place the dataset file in the project root directory and rename it as:

```text
online_retail.csv
```

### Dataset Features

| Column Name | Description        |
| ----------- | ------------------ |
| InvoiceNo   | Transaction Number |
| StockCode   | Product Code       |
| Description | Product Name       |
| Quantity    | Quantity Purchased |
| InvoiceDate | Transaction Date   |
| UnitPrice   | Product Price      |
| CustomerID  | Unique Customer ID |
| Country     | Customer Country   |

---

## 📁 Project Structure

```text
Shopper_Spectrum/
│
├── Shopper_Spectrum.ipynb
├── app.py
├── README.md
├── requirements.txt
├── kmeans_model.pkl
├── scaler.pkl
├── similarity.pkl
└── online_retail.csv (Download separately)
```

### Note

The dataset file is not included in this repository because GitHub's web upload size limit prevents uploading large datasets. Please download the dataset using the links above before running the project.


Machine Learning & Data Science Enthusiast

CodeAlpha Machine Learning Internship Project

## ⭐ Acknowledgements

Special thanks to CodeAlpha for providing the opportunity to work on this real-world Machine Learning project focused on Customer Analytics and Recommendation Systems.
