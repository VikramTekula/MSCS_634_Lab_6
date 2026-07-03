# MSCS 634 - Lab 6: Association Rule Mining with Apriori and FP-Growth

## Overview

This repository contains the complete work for **Lab 6: Association Rule Mining with Apriori and FP-Growth**. The project analyzes the **RetailRocket** e-commerce dataset to discover hidden purchasing patterns using two popular association rule mining algorithms: **Apriori** and **FP-Growth**.

## Dataset

- **Dataset**: RetailRocket E-commerce Dataset (Kaggle)
- **Focus**: Transaction events only
- **Total Transactions**: 11,719
- **Unique Items**: 12,025
- **Key Characteristics**: Highly sparse transactional data

## Purpose of the Lab

The main objectives were to:
- Preprocess large transactional data for mining
- Identify frequent itemsets using Apriori and FP-Growth algorithms
- Generate and evaluate meaningful association rules using support, confidence, and lift
- Visualize results to extract business insights
- Compare the performance of both algorithms

## Key Insights

### Most Popular Items
The analysis revealed a highly skewed distribution of purchases. Item **461686** was by far the most frequently purchased item, followed by items **119736** and **213834**.

### Strongest Association Rules
Despite the sparse nature of the data, a very strong association was discovered between two items:

- **{213834} → {445351}**  
  Support: 0.003072 | Confidence: 0.450 | **Lift: 125.56**

- **{445351} → {213834}**  
  Support: 0.003072 | Confidence: 0.857 | **Lift: 125.56**

This exceptionally high lift indicates that these two items are strongly complementary. Customers who buy one are over 125 times more likely to buy the other compared to random chance. This insight is highly valuable for product bundling and recommendation engines.

### Algorithm Comparison
- Both algorithms produced **identical results**: 67 frequent itemsets and 2 association rules.
- **Apriori** was significantly faster (0.73s) than **FP-Growth** (3.84s) on this dataset.

## Challenges & Decisions

- **Sparsity**: The dataset had over 12,000 unique items with low transaction density.  
  **Solution**: Reduced minimum support to 0.001 and confidence to 0.1 to generate meaningful rules.

- **Scalability**: Large number of unique items made the one-hot encoded basket matrix very wide.  
  **Solution**: Focused only on transaction events and used efficient preprocessing.

- **Rule Generation**: Higher thresholds initially produced zero rules.  
  **Solution**: Iteratively lowered thresholds while maintaining interpretability.

## Repository Contents

- `Lab_6_Association_Rule_Mining_RetailRocket.ipynb` - Complete Jupyter Notebook
- `README.md` - Project documentation (this file)
- Generated plots and visualizations (embedded in notebook)

## Technologies Used

- Python 3
- pandas, numpy
- mlxtend (Apriori, FP-Growth, association rules)
- Seaborn & Matplotlib (visualizations)
- Jupyter Notebook

## How to Run

1. Clone the repository
2. Place the `events.csv` file in the working directory (or update the path)
3. Install dependencies:
   ```bash
   pip install pandas numpy mlxtend seaborn matplotlib
   ```
4. Open the Jupyter Notebook and run all cells

## Conclusion

This lab successfully demonstrated the application of association rule mining in an e-commerce context. The discovered strong item association provides actionable intelligence for improving product recommendations and cross-selling strategies.

---

**Author**: [Your Name]  
**Course**: MSCS 634  
**Date**: July 2026


