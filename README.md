# Intelligent Customer Segmentation System

An AI-powered customer segmentation engine built for SmartCart to transition from generic marketing to highly personalized, data-driven customer engagement strategies using unsupervised machine learning.

## 🏢 Business Context
SmartCart serves 2,240 customers across multiple countries. Operating on a one-size-fits-all marketing strategy creates critical business bottlenecks:
* **Inefficient Marketing Spend:** High acquisition costs with low conversion rates.
* **Missed Revenue Opportunities:** Failure to identify and upsell to high-value cohorts.
* **Customer Churn:** Delayed identification of at-risk users leading to preventable churn.

This project implements **unsupervised machine learning (clustering)** to group customers into distinct, actionable behavioral profiles based on demographics, spending habits, and platform activity.

---

## 📊 Dataset Architecture
The engine processes 2,240 core customer records mapped across 22 operational attributes, categorized into four core domains:

### 1. Customer Demographics
* `ID`: Unique customer identifier.
* `Year_Birth`: Birth year of the customer.
* `Education`: Highest education level achieved.
* `Marital_Status`: Current marital status.
* `Income`: Yearly household income.
* `Kidhome` / `Teenhome`: Number of small children / teenagers in the household.
* `Dt_Customer`: Date of enrollment with SmartCart.

### 2. Purchase Behavior (Value Spent)
* `MntWines`: Total spend on wine products.
* `MntFruits`: Total spend on fruit products.
* `MntMeatProducts`: Total spend on meat products.
* `MntFishProducts`: Total spend on fish products.
* `MntSweetProducts`: Total spend on sweet products.
* `MntGoldProds`: Total spend on luxury/gold items.

### 3. Purchase Behavior (Channel Frequency)
* `NumDealsPurchases`: Number of bargain purchases made using discounts.
* `NumWebPurchases`: Total orders processed through the website.
* `NumCatalogPurchases`: Total orders processed via physical/digital catalogs.
* `NumStorePurchases`: Total direct purchases made in physical partner stores.
* `NumWebVisitsMonth`: Web traffic activity (visits per month).

### 4. Customer Feedback & Metrics
* `Recency`: Number of days since the customer’s last purchase.
* `Complain`: Binary indicator of formal complaints lodged within the last 2 years (1 = Yes, 0 = No).

---

## ⚙️ Data Engineering & Pipeline Strategy

To prepare raw data for clustering, the system executes a mandatory preprocessing pipeline:

1. **Feature Engineering:** 
   * Convert `Year_Birth` to `Age`.
   * Convert `Dt_Customer` to `Tenure_Days` (loyalty indicator).
   * Aggregate `Mnt...` features into `Total_Spend`.
   * Combine `Kidhome` and `Teenhome` into `Total_Children`.
2. **Missing Data Handling:** Impute or remove missing values found in the `Income` attribute.
3. **Categorical Encoding:** Transform `Education` and `Marital_Status` using One-Hot or Ordinal Encoding.
4. **Outlier Mitigation:** Remove anomalous entries (e.g., extreme income/age outliers) that distort distance metrics.
5. **Feature Scaling:** Apply **StandardScaler** to normalize feature variances, ensuring distance calculations remain unbiased.

---

## 🤖 Machine Learning Modeling

The codebase explores and evaluates two primary clustering paradigms:
* **K-Means Clustering:** For clean, spherical, distance-based structural partitioning.
* **Agglomerative Hierarchical Clustering:** For identifying nested sub-clusters and demographic trees.

### Evaluation Metrics
Optimal cluster count ($K$) is determined using:
* **The Elbow Method:** Minimizing Within-Cluster Sum of Squares (WCSS).
* **Silhouette Analysis:** Maximizing cluster separation and internal cohesion.

---

## 🚀 Target Customer Segments (Expected Profiles)

The model targets the discovery of four core business personas:
* **VIP / Champions:** High `Total_Spend`, high frequency across catalogs and web, high `Income`.
* **Bargain Hunters:** High `NumDealsPurchases`, frequent web visits, low-to-medium overall spend.
* **At-Risk / Churn-Prone:** High `Recency` values, decreasing platform activity, potential unresolved `Complain` flags.
* **New / Low-Engagement Users:** Low tenure, low purchase frequency, high `NumWebVisitsMonth`.

---

## 🛠️ Tech Stack & Setup

### Core Tools
* **Language:** Python 3.10+
* **Data Libraries:** NumPy, Pandas
* **ML Foundations:** Scikit-Learn, SciPy
* **Visualization:** Matplotlib, Seaborn

### Quick Start Installation
```bash
# Clone the repository
git clone https://github.com
cd smartcart-segmentation

# Install dependencies
pip install -r requirements.txt

# Execute the pipeline
python main.py
```
