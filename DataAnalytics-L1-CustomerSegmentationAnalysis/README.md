# Customer Segmentation Analysis using Python

## 1. Project Overview

Customer Segmentation Analysis is a data analysis and machine learning project. The main purpose of this project is to divide customers into different groups based on their age, annual income and spending score.

In this project, I have analysed customer data and used the K-Means Clustering algorithm to identify different customer groups.

This analysis helps to understand customer behaviour, spending patterns and different types of customers.

## 2. Project Objective

The main objectives of this project are:

- To understand customer data through Exploratory Data Analysis (EDA).
- To analyse customer age, annual income and spending score.
- To identify different customer groups based on their behaviour.
- To use the Elbow Method to find the optimal number of clusters.
- To apply the K-Means Clustering algorithm.
- To visualise customer segments using different graphs.

## 3. Dataset Information

For this project, I have used the Mall Customers Dataset.

The dataset contains 200 customer records with the following columns:

| Column Name | Description |
|---|---|
| CustomerID | Unique ID of each customer |
| Gender | Gender of the customer |
| Age | Age of the customer |
| Annual Income | Annual income of the customer |
| Spending Score | Spending score given to the customer |

## 4. Technologies and Libraries Used

- **Python:** Programming language used for analysis.
- **Pandas:** Used for data cleaning and manipulation.
- **NumPy:** Used for numerical operations.
- **Matplotlib:** Used for data visualisation.
- **Seaborn:** Used for statistical visualisation.
- **Scikit-learn:** Used for implementing the K-Means Clustering algorithm.
- **Jupyter Notebook:** Used to write and execute Python code.

## 5. Project Steps

### Step 1: Importing Libraries
Imported the required Python libraries such as Pandas, NumPy, Matplotlib and Seaborn.

### Step 2: Loading the Dataset
Loaded the Mall Customers Dataset using Pandas.

### Step 3: Data Exploration
Checked the dataset information, statistical summary and missing values.

### Step 4: Data Visualisation
Created different graphs to understand the relationship between customer age, annual income and spending score.

### Step 5: Finding the Optimal Number of Clusters
Used the Elbow Method to identify a suitable number of clusters for K-Means.

### Step 6: Applying K-Means Clustering
Applied the K-Means Clustering algorithm using different combinations of features:

- Annual Income and Spending Score – 5 clusters.
- Age and Spending Score – 4 clusters.
- Age, Annual Income and Spending Score – 6 clusters.

### Step 7: Visualising Customer Segments
Created scatter plots and a 3D scatter plot to understand the different customer groups.

## 6. Key Observations

- Customers have different annual income levels and spending habits.
- Customers with similar income levels do not always have similar spending behaviour.
- Younger customers show different spending patterns.
- The Elbow Method helps identify a suitable number of clusters.
- K-Means Clustering divides customers into different groups based on selected features.
- The 3D visualisation helps to understand customer segments using three features together.

## 7. Final Conclusion

Through this project, I have learned how to analyse customer data and identify different customer groups using Python.

I have performed Exploratory Data Analysis, created different visualisations and applied the K-Means Clustering algorithm.

I have also understood how the Elbow Method helps in selecting the number of clusters.

Overall, this project helped me improve my understanding of Python, data analysis, data visualisation and basic machine learning concepts.

## 8. How to Run This Project

1. Download or clone this repository.
2. Make sure Python and Jupyter Notebook are installed.
3. Install the required libraries:

```bash
!pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

4. Keep the `Mall_Customers.csv` dataset in the same folder as the notebook.
5. Open Jupyter Notebook.
6. Run `Customer_Segmentation_Analysis.ipynb` cell by cell.

## 9. Project Files

```text
Customer-Segmentation-Analysis/
│
├── Customer_Segmentation_Analysis.ipynb
├── Mall_Customers.csv
├── Customer_Segmentation_Analysis.pdf
├── Visualization Folder
└── README.md
```

## 10. Skills Learned

- Python Programming
- Data Cleaning and Data Manipulation
- Exploratory Data Analysis (EDA)
- Data Visualisation
- K-Means Clustering
- Elbow Method
- Basic Machine Learning
- Customer Behaviour Analysis

