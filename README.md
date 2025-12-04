# MSCS 634 - Lab 6: Association Rule Mining on Book-Crossing Dataset

## Purpose of the Lab

The goal of this lab is to explore association rule mining techniques, specifically **Apriori** and **FP-Growth**, on a real-world transactional dataset — the Book-Crossing dataset. The lab involves:

- Cleaning and preprocessing the dataset.  
- Identifying frequent itemsets of books purchased/rated by users.  
- Generating association rules to uncover hidden patterns in book ratings.  
- Visualizing insights using Seaborn to interpret frequent itemsets and association rules.  

This exercise demonstrates how data mining techniques can reveal relationships between items in large, sparse datasets.

---

## Key Insights

1. **Dataset Filtering**:  
   - The Book-Crossing dataset contains over **340,000 unique books** and **over 100,000 users**.  
   - To make mining feasible, we filtered for **popular books (rated at least 10 times)** and **top active users (top 3000)**, resulting in **2,185 books** and **4,3420 users**.

2. **Frequent Itemsets (FP-Growth)**:  
   - Using a low `min_support` of `0.0005`, FP-Growth successfully discovered frequent itemsets.  
   - Apriori was **unable to find frequent itemsets** due to the sparsity of the dataset.  

3. **Association Rules**:  
   - FP-Growth rules with a **confidence threshold of 0.3** revealed interesting patterns, e.g., books often rated together by the same users.  
   - Visualization of **confidence vs lift** highlighted strong associations between popular books.  

4. **Visualization**:  
   - Top frequent itemsets and association rules were visualized using **barplots** and **scatterplots** to better understand the relationships.

---

## Challenges and Decisions

1. **Dataset Sparsity**:  
   - The Book-Crossing dataset is extremely sparse, which caused **Apriori to fail** in finding frequent itemsets.  
   - FP-Growth is more memory-efficient and was used exclusively for the final analysis.

2. **Memory and Performance**:  
   - Converting the dataset into a full binary user-item matrix initially consumed too much memory.  
   - Solution: Filtered for top users and popular books, and used a boolean matrix for FP-Growth.

3. **Choosing Parameters**:  
   - Needed a very **low `min_support` (0.0005)** due to dataset sparsity.  
   - Only a subset of rules with confidence ≥ 0.3 was analyzed to focus on meaningful patterns.

4. **Visualization Warnings**:  
   - Replaced `applymap` with `.astype(bool)` to avoid Pandas deprecation warnings.  

---
**Conclusion:**  
This lab demonstrates how FP-Growth can uncover meaningful associations in large, sparse transactional datasets where Apriori fails. Filtering and careful parameter selection are key to efficient mining, and visualizations help interpret complex patterns effectively.
**Conclusion:**  
This lab demonstrates how FP-Growth can uncover meaningful associations in large, sparse transactional datasets where Apriori fails. Filtering and careful parameter selection are key to efficient mining, and visualizations help interpret complex patterns effectively.
