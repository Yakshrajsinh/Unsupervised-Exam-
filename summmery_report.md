# Credit Card Customer Segmentation – Summary Report

## 1. Business Problem and Dataset

The objective of this project is to segment credit-card customers based on their spending, repayment, balance, and cash-advance behaviour. Customer segmentation helps banks understand different customer groups and develop targeted marketing campaigns, personalized offers, and better customer relationship strategies.

The project uses the CC GENERAL dataset, containing 8,950 customer records and 18 columns. The `CUST_ID` column was removed because it is an identifier and does not contribute to customer behaviour analysis.

## 2. Feature Engineering and Preprocessing

During data preprocessing, missing values in `CREDIT_LIMIT` and `MINIMUM_PAYMENTS` were replaced with their respective median values. Exploratory Data Analysis was performed using histograms, boxplots, correlation heatmaps, and other visualizations to understand customer behaviour.

Four new features were created: `Monthly_Avg_Purchase`, `Monthly_Avg_Cash_Advance`, `Limit_Usage`, and `Payment_to_Minpayment_Ratio`. Outliers in selected monetary columns were capped using the IQR method. Monetary features were transformed using `log1p` to reduce skewness, and StandardScaler was applied to standardize the data. These steps helped prepare the dataset for distance-based clustering algorithms.

## 3. Model Performance and Algorithm Selection

Three clustering algorithms were implemented and compared: K-Means, Agglomerative Hierarchical Clustering, and DBSCAN.

K-Means was tested with different cluster values from 2 to 10. The selected value was k = 2, producing two clusters containing 5,527 and 3,423 customers. Its silhouette score was 0.241872, Davies-Bouldin Index was 1.595836, and Calinski-Harabasz Index was 2727.081489.

Agglomerative clustering with Complete linkage achieved the highest silhouette score of 0.883004. However, its clusters contained 8,948 and only 2 customers, making the result unsuitable for practical customer segmentation. Ward linkage produced a more balanced distribution.

DBSCAN selected eps = 0.3 and min_samples = 3, identifying 28 clusters. However, 98.04% of customers were classified as noise.

Although Agglomerative clustering achieved the highest numerical silhouette score, its extremely unbalanced clusters reduce its practical value. K-Means is therefore selected as the most practical primary segmentation model because it produced two reasonably sized groups without classifying customers as noise. Its silhouette score indicates that further improvement is possible.

## 4. Customer Segments and Business Interpretation

K-Means identified two customer segments:

- **Cluster 0:** Contains 5,527 customers.
- **Cluster 1:** Contains 3,423 customers.

These groups represent two different patterns in the transformed customer behaviour data. Their exact behavioural characteristics should be confirmed by comparing cluster-level averages for purchases, balances, cash advances, credit-limit usage, and payment behaviour before assigning specific customer personas.

## 5. Future Improvements

Future improvements could include adding customer demographics, income information, card types, and transaction categories if available. Semi-supervised learning could also be explored to improve segment interpretation. The final model and preprocessing pipeline can be integrated into a real-time scoring API to classify new customers and support personalized banking strategies. Regular model monitoring and business validation would help maintain segmentation quality over time.
