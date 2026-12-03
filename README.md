# 💳 Credit Card Customer Segmentation Using Unsupervised Learning

## 📌 Project Overview

This project focuses on segmenting credit card customers based on their financial behaviour, spending patterns, repayment habits, and credit utilization.

The main objective is to identify meaningful customer groups using unsupervised machine learning algorithms. These segments can help financial institutions understand customer behaviour, improve marketing strategies, provide personalized offers, and make better business decisions.

The project uses the **CC GENERAL Dataset** and implements three clustering algorithms: K-Means, Agglomerative Hierarchical Clustering, and DBSCAN.

## 🎯 Project Objectives

- Perform Exploratory Data Analysis (EDA).
- Understand customer spending and payment behaviour.
- Handle missing values and outliers.
- Create meaningful features from existing customer data.
- Apply different unsupervised learning algorithms.
- Compare clustering performance using evaluation metrics.
- Identify customer segments and derive business insights.

## 📂 Dataset Information

**Dataset:** CC GENERAL (Credit Card Customer Dataset)

- Total Records: 8,950 customers
- Total Columns: 18
- Type: Customer financial and behavioural data
- `CUST_ID` was removed because it is an identification column.

The dataset contains information about:
- Customer balance
- Purchases and one-off purchases
- Installment purchases
- Cash advances
- Credit limits
- Payments and minimum payments
- Customer tenure
- Purchase and payment frequency

## 🛠️ Technologies and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy

## ⚙️ Project Workflow

### 1. Data Cleaning and Preprocessing

- Removed the customer identification column.
- Handled missing values using median imputation.
- Checked and handled duplicate records.
- Detected and capped outliers using the IQR method.
- Applied logarithmic transformation using `log1p`.
- Standardized numerical features using StandardScaler.

### 2. Exploratory Data Analysis (EDA)

Performed visual analysis using:

- Histograms
- Boxplots
- Correlation heatmap
- Purchase-to-credit-limit analysis
- Cash advance analysis
- Customer purchase behaviour
- Pareto analysis of purchases

### 3. Feature Engineering

Created the following additional features:

| Feature | Description |
|---|---|
| Monthly_Avg_Purchase | Average monthly purchase amount |
| Monthly_Avg_Cash_Advance | Average monthly cash advance |
| Limit_Usage | Credit limit utilization |
| Payment_to_Minpayment_Ratio | Ratio of payments to minimum payments |

### 4. Clustering Algorithms

**K-Means Clustering**

- Tested different cluster values from k = 2 to k = 10.
- Used the Elbow Method and Silhouette Score.
- Selected k = 2 for the final model.

**Agglomerative Hierarchical Clustering**

- Used Ward, Complete, and Average linkage methods.
- Visualized hierarchical relationships using a dendrogram.
- Compared linkage methods using silhouette scores.

**DBSCAN Clustering**

- Used a k-nearest-neighbours distance plot to help select epsilon.
- Tested different epsilon and min_samples values.
- Identified clusters and noise points.

## 📊 Model Evaluation and Results

The clustering algorithms were compared using Silhouette Score, Davies-Bouldin Index, Calinski-Harabasz Index, and noise percentage.

### K-Means Results

| Metric | Result |
|---|---:|
| Optimal Clusters | 2 |
| Cluster 0 Customers | 5,527 |
| Cluster 1 Customers | 3,423 |
| Silhouette Score | 0.241872 |
| Davies-Bouldin Index | 1.595836 |
| Calinski-Harabasz Index | 2727.081489 |

### Agglomerative Clustering

Complete linkage achieved a high silhouette score, but its clusters were highly unbalanced, with 8,948 customers in one cluster and only 2 in the other. Therefore, its numerical score was not considered a reliable indicator of useful customer segmentation.

### DBSCAN Results

| Parameter | Selected Value |
|---|---:|
| Epsilon | 0.3 |
| Min Samples | 3 |
| Identified Clusters | 28 |
| Noise Percentage | 98.04% |

### Final Model Selection

K-Means was selected as the most practical primary model because it produced two reasonably sized customer groups without classifying customers as noise.

The silhouette score indicates that the separation between clusters can still be improved. Further cluster profiling and business validation are required before assigning specific customer personas.

## 💡 Business Applications

The customer segments can help financial institutions:

- Develop targeted marketing campaigns.
- Provide personalized credit card offers.
- Identify different spending patterns.
- Understand credit utilization behaviour.
- Improve customer retention strategies.
- Support data-driven banking decisions.

## 🚀 Future Improvements

- Include additional customer demographic and transaction information.
- Improve clustering quality through feature selection and hyperparameter tuning.
- Explore semi-supervised learning for better segment interpretation.
- Build an interactive customer segmentation dashboard.
- Deploy the final preprocessing and clustering pipeline through a real-time API.

## 📁 Project Structure

```text
Credit-Card-Customer-Segmentation/
│
├── CreditCardSegmentation_UnsupervisedLearning.ipynb
├── CC GENERAL.csv
├── summary_report.md
└── README.md
```

## ▶️ How to Run the Project

1. Clone this repository:

```bash
git clone https://github.com/Yakshrajsinh/Unsupervised-Exam-.git
```

2. Open the project folder:

```bash
cd Unsupervised-Exam-
```

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy jupyter
```

4. Place the dataset file `CC GENERAL.csv` in the project folder.

5. Open Jupyter Notebook:

```bash
jupyter notebook
```

6. Open `CreditCardSegmentation_UnsupervisedLearning.ipynb` and run the cells sequentially.

## 👨‍💻 Author

**Yakshrajsinh Gohil**

Data Science & AI Lear
