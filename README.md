# Olist Marketplace Analytics

## Project Overview

This project analyzes a Brazilian e-commerce marketplace dataset from Olist to understand marketplace performance, customer behavior, product trends, and delivery performance.

The objective of this analysis is to identify key business insights related to revenue growth, customer retention, product performance, and logistics efficiency. The analysis combines data processing in Python with an interactive Tableau dashboard for visualization.

---

## Tools and Technologies

* Python
* Pandas
* Jupyter Notebook
* Tableau

---

## Dataset

The dataset contains transactional data from the Olist marketplace, including:

* Orders and order timestamps
* Customer information and locations
* Product categories and product attributes
* Payment information
* Delivery timelines
* Customer review scores

This dataset enables analysis of marketplace operations, customer experience, and revenue trends.

---

## Dashboard

An interactive dashboard was created using Tableau to visualize key marketplace metrics including:

* Total Revenue
* Number of Orders
* Average Order Value
* Revenue trends over time
* Product category performance
* Payment method distribution

The dashboard provides a high-level overview of marketplace performance and helps identify operational and product-related insights.

---

## Key Insights

* Late deliveries are associated with lower customer review scores, indicating that delivery performance significantly affects customer satisfaction.

* Most customers appear to make only one purchase, suggesting low customer retention and limited repeat purchasing behavior.

* Orders delivered to Rio de Janeiro experience the highest delivery delays, indicating potential logistical challenges in this region.

* A small group of customers contributes a large portion of the total marketplace revenue.

* The following product categories generate the highest revenue:

  * cama_mesa_banho
  * beleza_saude
  * informatica_acessorios
  * moveis_decoracao
  * relogios_presentes

* Marketplace revenue increased significantly between late 2017 and mid-2018 before declining afterwards.

* Credit cards are the most commonly used payment method and account for the majority of transactions.

---

## Recommendations

* Improve logistics and shipping coordination to reduce delivery delays and improve customer satisfaction.

* Introduce customer retention strategies such as loyalty programs, discount vouchers, or targeted promotions to encourage repeat purchases.

* Investigate logistical operations in regions with frequent delivery delays, particularly Rio de Janeiro, to improve delivery performance.

* Focus marketing and promotional efforts on the highest-performing product categories to maximize revenue growth.

* Identify and target high-value customers with personalized offers and loyalty incentives to increase customer lifetime value.

* Continue optimizing the credit card payment experience while also encouraging adoption of alternative payment methods.

---

## Project Structure

```
olist-marketplace-analysis
│
├── olist_analysis.ipynb        # Data cleaning and exploratory analysis
├── dashboard.png              # Dashboard preview image
└── README.md
```

---

## Conclusion

This analysis highlights several opportunities to improve marketplace performance through better logistics management, improved customer retention strategies, and targeted promotion of high-performing product categories. The insights from this project demonstrate how data analysis can support data-driven decision making in an e-commerce marketplace environment.
