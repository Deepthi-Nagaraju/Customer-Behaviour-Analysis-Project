 ## 🛍️ Customer Behaviour Analysis Report

## 🎯 Objective
   * To study customer purchasing behaviour across product categories, age groups and subscription status,
    and to present the findings in an interactive dashboard.

## 🗂️ Dataset
  * The dataset has 3,900 records and 18 columns, with one record per customer ID. It covers demographics, product details, purchase amount, review rating,  subscription status, shipping, discounts, payment method and purchase frequency.

## 🛠️ Tools and workflow
   * Data cleaning - Python
   * Data analysis - MySQL
   * Visualisation -	Power BI

The raw file has 37 missing review ratings which were filled using each category's median rating, and no duplicate rows.

## 📊 Key figures
  * Customers - 3,900
  * Total revenue -	$233,081
  * Average purchase amount -	$59.76
  * Average review rating -	3.75 out of 5
  * Subscribers - 1,053 (27%)
    
## 🔍 Findings
|Category	| Purchases |	Revenue |	Share of revenue |
|---------|---------|---------|---------|
|Clothing	|1,737 |	$104,264 | 44.7%
|Accessories |	1,240	| $74,200	| 31.8%
|Footwear | 599	| $36,093	| 15.5%
|Outerwear |	324	| $18,524	| 7.9%

* Age groups: Young Adults contribute the most revenue, followed by Middle-aged customers. The gap between groups is small.
* Gender: Male customers account for 68% of records and $157,890 in revenue. Average spend is similar for male ($59.54) and female ($60.25) customers.
* Subscriptions: Subscribers and non-subscribers spend about the same per purchase ($59.49 and $59.87). No female customer in the data is a subscriber.
* Season: Fall has the highest revenue ($60,018) and Summer the lowest ($55,777).
* Discounts: Average spend is slightly lower with a discount ($59.28) than without one ($60.13). The discount and promo code columns are identical.

## 💡 Recommendations
* Prioritise stock and marketing for Clothing and Accessories, which bring in about 77% of revenue.
* Test subscriber benefits that encourage larger or more frequent purchases.
* Check why no female customers are subscribed, whether it is a data issue or an offer that does not reach them.
* Review discount spending, since discounted purchases are not larger on average.

## ✅ Conclusion
Revenue is concentrated in Clothing and Accessories, while average spend varies little by gender or subscription status. Growth is more likely to come from subscriptions and repeat purchases, which should be tested before wider rollout.

## 📊 Dashboard Preview

![Dashboard Snapshot 1](./Data_Analyst_Project/Dashboard_Snapshot%201.png)

## 📑 Project Presentation
* [View Project Presentation (PDF)](./Data_Analyst_Project/Customer-Behaviour-Analysis-%20PPT.pdf)
